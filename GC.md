# GC

A joined client does not crash: it stops. The game thread parks inside the hxcpp Immix collector's
stop-the-world handshake and does not return in any run that lacks a patch. A bounded-wait patch
gets the client past the stall, at a cost of seconds per frame.

## What was observed

```
Welcomed by server (Level: GameCon, Game: BP_TagGameMode_C)
SLGameState.hx:405: Game Session ID is null
Received phase: WaitingForPlayers
GamePhaseManager.BeginPlay() currentPhaseName: WaitingForPlayers
<log stops; process alive; no ticks, no 10 s Twitch checks>
```

- The log stops at the same point every time, and the process stays alive.
- The host holds the connection until the 600 s net timeout.
- A `-nullrhi` client stops identically, so it is not rendering.
- One full thread dump shows all threads parked, no fault, no dialog. Eight of the 24 sampled return
  addresses form one coherent hxcpp GC stack rather than engine frames.
- With the bounded-wait patch (3000 ms, below) the client keeps running: its controller
  (`SeekPlayerController_0`) stays valid, the phase stays `WaitingForPlayers`, and one frame takes
  about 6 s.

The mechanism below explains the observed behaviour; which instruction blocks and why is still
open.

## Reading the thread dump

Two corrections from that dump are worth keeping. The four "Haxe threads" in it are **UE task-graph
workers** parked INFINITE on their work event (normal idle), not Haxe threads. And two of the
originally supplied "anchors" are not return addresses at all: `0x2e9190` is an 8-byte accessor body
and `0x141cf40` is a function entry used as a callback argument. Treating those as frames is what
made the early chains look inconsistent.

## Mechanism

The mechanism below is **inferred**: it is read from the collector's code in the shipped image and
from one frozen dump, and it explains what the run did. It is not observed end to end.

`FUN_140533fe0` is the collector. It is a **thread-driven rendezvous**, not a suspension:

```
140533fe0  …
1405340fb  cmp  rcx,r15                 ; per-entry loop
140534100  cmp  byte [rcx+0x184],dil    ; stop flag: 0 = still running
140534107  jnz  140534119               ; 1 = parked/retired → skip
140534109  mov  rcx,[rcx+0x190]         ; the entry's stop event
140534110  or   edx,-1                  ; INFINITE
140534113  call [142CC3688]             ; WaitForSingleObject
140534119  inc  esi
```

Before the loop it takes the GC latch (`CMPXCHG [0x143BC2530],-1` at `0x140534003`) and the global
GC critical section `gc+8` (`0x1405340D6`), and it holds `gc+8` across the waits and across the
marker barrier (`0x140534150`). Latch clear precedes the resume broadcast (`SetEvent(+0x198)` at
`0x140534310..0x140534342`); `LeaveCriticalSection` at `0x140534354`. Root scanning is unconditional
— `FUN_140535F20` scans every entry with `+0x38 != 0` regardless of `+0x184`.

There are exactly four ways a thread signals its stop event, and all four are **checkpoints**, not
exits:

| path | function | signal site |
|---|---|---|
| enter free zone | `FUN_1405343F0` | `0x140534454` |
| park | `FUN_140536790` | `0x1405367E2` |
| `SetTopOfStack` teardown | `FUN_140537590` | `0x14053762A` |
| thread destructor | `FUN_1405335E0` | `0x14053362F` |

Park entry points are only: the Immix allocation slow path (`0x140533E31`), explicit checkpoints
(`FUN_140539600`, `FUN_140536800`), and the collector's own re-entrant branch. A thread blocked
anywhere else can never be collected.

All 26 hxcpp blocking primitives (file/`fflush`, `Sys.sleep`, sockets, mutex, deque, thread join) are
wrapped in `hx::EnterGCFreeZone`, so those cannot wedge the collector. What remains is ordinary
native work between Haxe calls — most importantly **a pooled worker going idle after its Haxe
callback returned** (inferred).

Registration is permanent for the OS thread:

```
FUN_14012C720 (157 call sites, all Haxe glue) → FUN_14013EB90 → FUN_1404CBEF0 thunk
  → FUN_140537670 → FUN_140536C10 → FUN_140533450 (append to gc+0xf0)
```

Nothing in that path deregisters a bridge-attached thread when it returns to native code. So an
idle worker is a permanent participant whose stop event nobody will signal (inferred). **No
two-blocker deadlock is required**; a registered thread that simply stops touching Haxe is
unstoppable by this handshake.

### ThreadInfo

416 bytes (`0x1a0`), constructed by `FUN_140533450`. The field map was read from the frozen dump and
checked against the constructor:

| offset | size | field |
|---|---|---:|
| `+0x000` | 8 | vptr (`LocalAllocator::vftable`; `ImmixAllocator::vftable` after teardown) |
| `+0x008` | 4 | Immix **bump pointer** (page position) — not a thread handle |
| `+0x00c` | 4 | page end |
| `+0x010` | 8 | mark-bitmap base |
| `+0x018` | 8 | block header base |
| `+0x038` | 8 | stack **high** bound (GC root range end) |
| `+0x040` | 8 | stack **low** / last SP (root range start) |
| `+0x180` | 4 | zeroed at init and attach |
| `+0x184` | 1 | **STOP FLAG**: 0 = participating, 1 = parked/retired |
| `+0x188` | 4 | `SetTopOfStack` nesting |
| `+0x18c` | 4 | `GetCurrentThreadId()`, cleared only by the exit path |
| `+0x190` | 8 | stop event (auto-reset) — what the collector waits on |
| `+0x198` | 8 | resume event (auto-reset) |

No thread handle, exit code or liveness marker is stored. `+0x18c` is written once at attach and
**never read by the collector**. An earlier reading of `+0x08` as a thread handle was wrong; it is
the allocator's bump pointer, so the values `0x7fd0`/`0x15c` are page offsets.

### Which entry blocked

From the one frozen dump:

- The table has two entries. Entry 1 carries tid **5804**, a thread that no longer exists and whose
  tid was never cleared — a **stale** entry with `+0x184 == 0`.
- Entry 0 is tid **468**, the collector itself (RIP `ntdll!0x16f1a4`, stack
  `0x534119 < 0x537765 < 0x535324 < 0x533eb1 < 0x7ce099 < 0x77bbcb …`, i.e. entered from Haxe
  string allocation in game code).
- A live thread, tid **1348**, also never acknowledged its stop event.
- A liveness test that removed the dead 5804 entry still left the client frozen at `BeginPlay`,
  because 1348 is live. So the blocked entry is live: on this reading the problem is a missing
  safepoint, not only a stale registration (inferred).

## Attempts, in order

| # | test | result |
|---|---|---|
| 1 | change the polling delay / timer | no effect; the wait is `INFINITE`, not time-based |
| 2 | bound the wait to 100 ms and proceed anyway (`83 ca ff` → `6a 64 5a`) | freeze replaced by a unique `Fatal error` ~66 s later — sweeping without the thread's roots is a use-after-free (inferred) |
| 3 | skip entries with `tid == 0` (8 bytes, in place) | **safe, insufficient** — the observed dead entry has tid 5804 |
| 4 | liveness test via `OpenThread`/`GetExitCodeThread` (215-byte stub at `.rdata` `0x3AB7CFC`, hook `0x5334FB`) | **does not fix it** — both remaining events are unsignalled and 1348 is live |
| 5 | bounded wait + **abort before the mark**, 3000 ms | **works in the VM**: join survives, client keeps `PC: SeekPlayerController_0`, no fatal |
| 6 | same patch at 500 ms | froze at the same `BeginPlay` point |
| 7 | same patch at 50 ms | no ticks within 60 s |
| 8 | `HXCPP_MINIMUM_WORKING_MEMORY=268435456` + `HXCPP_TARGET_FREE_SPACE=268435456` | identical freeze |
| 9 | 1 GiB heap threshold | identical freeze; the decision is never reached |
| 10 | patch A (fixed threshold), B (never collect from the target test), D (drop the second collection) | byte-verified on copies, **never run** |

Why the liveness test cannot work in the live case: the collector's only guard is `+0x184`, and a
live thread at a non-checkpoint has `+0x184 == 0` with an unsignalled event. Skipping it would let
the mark run while it mutates its stack. Forcing `+0x184 = 1` on attach is the same data race.
Making `FUN_14013EB90` a no-op removes the allocator/root registration and corrupts the heap.
Removing an entry inside the loop invalidates `ESI`/`R14`/`[RBX+0xEC]` (swap-with-last).

## The bounded-wait patch

Hook the blocking pair at `0x140534110` and replace it with a 5-byte `JMP` + 4 NOPs into a 25-byte
stub in the `.rdata` tail padding.

```
VA 140534110   file 0x533510
old  83 CA FF FF 15 6F F5 78 02        (OR EDX,-1 / CALL [WaitForSingleObject])
new  E9 D2 4A 58 03 90 90 90 90        (jmp 143AB8BE7)

VA 143AB8BE7   file 0x3AB7DE7          stub, 25 bytes
     BA B8 0B 00 00          mov  edx,3000
     FF 15 96 AA 20 FF       call [142CC3688]        ; WaitForSingleObject
     85 C0                   test eax,eax            ; WAIT_OBJECT_0 == 0
     75 05                   jnz  .abort
     E9 1E B5 A7 FC          jmp  140534119         ; INC ESI / ADD R14,8 / CMP / JL
     E9 F0 B6 A7 FC          jmp  1405342F0         ; latch clear + resume + leave gc+8
```

Header edits are required to make the cave executable: `.rdata` `VirtualSize` `0xDF5AFC` →
`0xDF5C00` (file `0x2C8`) and `Characteristics` `0x40000040` → `0x60000040` (file `0x2E4`). Then
recompute the PE checksum ([Login](Login#the-pe-checksum)). Verified on a copy: 37 bytes differ, 0
outside the intended ranges; an independent decode of the stub resolves all three targets. The abort
target is **`0x1405342F0`**, not `0x1405342F7` — `0x2F7` is inside the latch clear.

Composition: if the liveness patch is co-resident, keep its header edits and zero only
`0x3AB7DE7..0x3AB7DFF`; do not re-apply attempt 3.

The same edits are listed as G1–G4 and G11 in [PatchIndex](PatchIndex#gc).

## Cost

With the 3000 ms patch and a joined client: `DeltaTime 6.00, Realtime 6.02` per frame, with 50 ms
stalls. The 6 s is **two collections per failed allocation**,
not two waits inside one:

```
1405352cc  cmp  byte [143AC1B28],0     ; "use heap target"
1405352d4  movsxd rax,[rbx+0x7C]       ; pages
1405352dc  cmp  rax,[143AC1B30]        ; heap bytes vs target
1405352e3  jae  140535308              ; reached → collect
14053531f  call FUN_140533FE0          ; COLLECTION #1
140535358  call FUN_140533FE0          ; COLLECTION #2, same failed allocation
```

The stub returns on the **first** timed-out peer, so one collection costs at most one 3000 ms wait.
2 × 3 s = 6 s per frame, which matches the measurement.

Inference from 3000 ms vs 500 ms: because 3000 ms survives and 500 ms does not, the 3 s is probably
**not** an abort. The peer thread appears to take seconds to reach its checkpoint, and the wait is
long enough to let it. If that is right, the abort branch never fires and the cost is the real
handshake latency — which would mean the fix direction is *fewer collections*, not a cleverer abort.

## Levers

| id | VA | file | edit | expected effect | risk |
|---|---|---|---|---|---|
| **A** | `0x1405352D4` | `0x5346D4` | 17 bytes: replace the target load with `cmp rax,0x40000000` (1 GiB) | collections become a knee, not a periodic stall | unbounded growth up to the 2 GiB page cap |
| **B** | `0x1405352E3` | `0x5346E3` | `73 23` → `90 90` | never collect from the target test | same, plus OOM — **run: no change** |
| **D** | `0x140535358` | `0x534758` | `E8 83 EC FF FF` → `E9 12 00 00 00` | halves the per-frame cost to 3 s | keeps one real collection — **run: no change** |
| **F1** | — | — | deregister at the end of the worker's Haxe work (`CALL 0x140537AD0` from a 5-byte cave hook) | removes the root cause | needs a cave; re-registration must be idempotent |
| **F2** | — | — | wrap the pool idle wait in `FUN_1405343F0` … `FUN_140539530` | removes the root cause | site identification unfinished |

Heap arithmetic: pages are 32 KiB; the allocator refuses beyond 65,501 pages ≈ **2.00 GiB**. A
bounded large target is safe; "never collect" is not.

`HXCPP_TARGET_FREE_SPACE` is a **percentage**, not bytes, and is consumed only in the collector's
post-sweep tail (`0x140534218..0x14053429F`), which recomputes the heap target `[0x143AC1B30]`. On a
client that never completes a collection, that tail never runs, the target stays at its `.data`
initial value of **40 KiB**, and every allocation miss collects. That is why 256 MB and 1 GiB
settings change nothing. Patching `[0x143AC1B30]` alone also fails, because the next completed
collection overwrites it from the env values.

## What would settle the remaining question

Cheapest first:

1. Count collector entries per frame. D and B were both run on top of the bounded wait and neither
   changes the ~6 s, so the two-collection model as written does not explain the cost; the next
   question is which entry pays it.
2. Run the bounded-wait patch + `HXCPP_TARGET_FREE_SPACE` (never tested together). If the 6 s
   disappears after one collection and RSS climbs, the post-sweep tail runs and the env works; if it
   persists unchanged, either the abort is always taken or the collections come from `0x140535AD3`
   (`FUN_140535A60`, unconditional) / `0x140533925` (explicit collect).
4. Unwind tid 1348 from entry 0's stack bounds while frozen. The top frame decides idle-in-pool vs
   lock-blocked and names the callback, which selects F1 or F2.

Related: [Joining](Joining#what-the-joiner-then-does) · [ListenHost](ListenHost) ·
[PatchIndex](PatchIndex#gc)
