# GC

A joined client does not crash: it stops. The game thread parks inside the hxcpp Immix collector's
stop-the-world handshake and never returns. Everything downstream — frame rate, match timing, any
test that needs a ticking client — is gated by this. This page is the evidence, the attempts in
order, and the current best build with its measured cost.

## Symptom

```
Welcomed by server (Level: GameCon, Game: BP_TagGameMode_C)
SLGameState.hx:405: Game Session ID is null
Received phase: WaitingForPlayers
GamePhaseManager.BeginPlay() currentPhaseName: WaitingForPlayers
<log stops; process alive; no ticks, no 10 s Twitch checks>
```

The host holds the connection until the 600 s net timeout. A `-nullrhi` client freezes identically,
so it is not rendering. A full thread dump shows all threads parked, no fault, no dialog.

## Evidence chain

| Round | Finding |
|---|---|
| R1014 | wait-hook sampler on the joined client; anchors collected |
| R1015 | full thread dump of the frozen joiner, 24 return-address anchors |
| R1016 | all 24 anchors symbolised: 8 are one coherent hxcpp GC stack, not engine frames |
| R1017 | identified as a stop-the-world wait; poll delay was the first suspect (wrong) |
| R1020 | a shortened wait turns the freeze into a unique `Fatal error` ~66 s later |
| R1021–R1022 | `ThreadInfo` field map from the live dump; layout verified against the constructor |
| R1023 | a liveness gate for dead entries does **not** fix it (measured) |
| R1024 | the blocked entry is **live**; registration outlives the Haxe call |
| R1025 | live unwind names the collector thread and the stale peer |
| R1027 | F3 abort-on-timeout makes the join survive |
| R1028–R1030 | 3000 ms survives at 0.16 fps; 500/50 ms do not; the abort is not what helps |
| R1031–R1032 | heap-target env knobs never reach the decision; 1 GiB threshold does not help |

`FREEZE_ANCHORS.md` corrections worth keeping: the four "Haxe threads" in the dump are **UE
task-graph workers** parked INFINITE on their work event (normal idle), and two supplied "anchors"
are not return addresses at all — `0x2e9190` is an 8-byte accessor body and `0x141cf40` is a function
entry used as a callback argument. Treating those as frames is what made the early chains look
inconsistent.

## Mechanism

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
marker barrier (`0x140534150`). Latch clear precedes the resume broadcast
(`SetEvent(+0x198)` at `0x140534310..0x140534342`); `LeaveCriticalSection` at `0x140534354`. Root
scanning is unconditional — `FUN_140535F20` scans every entry with `+0x38 != 0` regardless of
`+0x184`.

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
callback returned**.

Registration is permanent for the OS thread:

```
FUN_14012C720 (157 call sites, all Haxe glue) → FUN_14013EB90 → FUN_1404CBEF0 thunk
  → FUN_140537670 → FUN_140536C10 → FUN_140533450 (append to gc+0xf0)
```

Nothing deregisters a bridge-attached thread when it returns to native code. So an idle worker is a
permanent participant whose stop event nobody will signal. **No two-blocker deadlock is required**;
a registered thread that simply stops touching Haxe is unstoppable.

### ThreadInfo

416 bytes (`0x1a0`), constructed by `FUN_140533450`:

| offset | size | field |
|---|---:|---|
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
**never read by the collector**. R1021's reading of `+0x08` as a thread handle was wrong; it is the
allocator's bump pointer, so the values `0x7fd0`/`0x15c` are page offsets.

### Which entry blocks

- The frozen table has two entries. Entry 1 carries tid **5804**, a thread that no longer exists and
  whose tid was never cleared → a **stale** entry with `+0x184 == 0`.
- Entry 0 is tid **468**, the collector itself (RIP `ntdll!0x16f1a4`, stack
  `0x534119 < 0x537765 < 0x535324 < 0x533eb1 < 0x7ce099 < 0x77bbcb …`, i.e. entered from Haxe
  string allocation in game code).
- A second live entry (tid **1348**) also never acks.
- R1023's liveness gate removed the dead 5804 and the client still froze at `BeginPlay`, because
  1348 is live. **The blocked entry is live**, so this is a safepoint problem, not only a stale
  registration.

## Attempts, in order

| # | attempt | result |
|---|---|---|
| 1 | polling delay / timer change (R1017) | no effect; the wait is `INFINITE`, not time-based |
| 2 | bounded 100 ms wait, proceed anyway (`83 ca ff` → `6a 64 5a`, R1020) | freeze replaced by a unique `Fatal error` ~66 s later — sweeping without the thread's roots is use-after-free |
| 3 | P1: skip entries with `tid == 0` (8 bytes, in place) | **safe, insufficient** — the observed dead entry has tid 5804 |
| 4 | liveness gate via `OpenThread`/`GetExitCodeThread` (215-byte stub at `.rdata` `0x3AB7CFC`, hook `0x5334FB`, checksum `0x3ef7444`, R1023) | **does not fix it** — both remaining events are unsignaled and 1348 is live |
| 5 | F3: bounded wait + **abort before the mark**, 3000 ms (R1027) | **works**: join survives, client keeps `PC: SeekPlayerController_0`, no fatal |
| 6 | F3 at 500 ms (R1030) | froze at the same `BeginPlay` point |
| 7 | F3 at 50 ms (R1028) | no ticks within 60 s |
| 8 | `HXCPP_MINIMUM_WORKING_MEMORY=268435456` + `HXCPP_TARGET_FREE_SPACE=268435456` (R1029) | identical freeze |
| 9 | 1 GiB heap threshold (R1032) | identical freeze; the decision is never reached |
| 10 | patch A (fixed threshold), B (never collect from the target test), D (drop the second collection) | byte-verified on copies, **never run** |

Why the liveness gate cannot work in the live case: the collector's only guard is `+0x184`, and a
live thread at a non-checkpoint has `+0x184 == 0` with an unsignalled event. Skipping it would let
the mark run while it mutates its stack. Forcing `+0x184 = 1` on attach is the same data race.
Making `FUN_14013EB90` a no-op removes the allocator/root registration and corrupts the heap.
Removing an entry inside the loop invalidates `ESI`/`R14`/`[RBX+0xEC]` (swap-with-last).

## F3, the current best build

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
recompute the PE checksum. Verified on a copy: 37 bytes differ, 0 outside the intended ranges;
independent decode of the stub resolves all three targets. The abort target is **`0x1405342F0`**, not
`0x1405342F7` — `0x2F7` is inside the latch clear.

Composition: if the liveness patch is co-resident, keep its header edits and zero only
`0x3AB7DE7..0x3AB7DFF`; do not re-apply step 3.

### Cost

Measured with F3 at 3000 ms and a joined client: `DeltaTime 6.00, Realtime 6.02` per frame, i.e.
**~0.16 fps**, with 50 ms stalls. The 6 s is **two collections per failed allocation**, not two waits
inside one:

```
1405352cc  cmp  byte [143AC1B28],0     ; "use heap target"
1405352d4  movsxd rax,[rbx+0x7C]       ; pages
1405352dc  cmp  rax,[143AC1B30]        ; heap bytes vs target
1405352e3  jae  140535308              ; reached → collect
14053531f  call FUN_140533FE0          ; COLLECTION #1
140535358  call FUN_140533FE0          ; COLLECTION #2, same failed allocation
```

The F3 stub returns on the **first** timed-out peer, so one collection costs at most one 3000 ms
wait. 2 × 3 s = 6 s = 0.167 fps, which matches the measurement.

R1030's inference: because 3000 ms survives and 500 ms does not, the 3 s is probably **not** an
abort — the translated thread takes seconds to reach its ack and the wait is long enough to let it.
If that is right, the abort branch never fires and the cost is the real handshake latency of this
environment. That also means the fix direction is *fewer collections*, not a cleverer abort.

## Levers that remain unrun

| id | VA | file | edit | expected effect | risk |
|---|---|---|---|---|---|
| **A** | `0x1405352D4` | `0x5346D4` | 17 bytes: replace the target load with `cmp rax,0x40000000` (1 GiB) | collections become a knee, not a periodic stall | unbounded growth up to the 2 GiB page cap |
| **B** | `0x1405352E3` | `0x5346E3` | `73 23` → `90 90` | never collect from the target test | same, plus OOM |
| **D** | `0x140535358` | `0x534758` | `E8 83 EC FF FF` → `E9 12 00 00 00` | halves the per-frame cost to 3 s | keeps one real collection |
| **F1** | — | — | deregister at the end of the worker's Haxe work (`CALL 0x140537AD0` from a 5-byte cave hook) | removes the root cause | needs a cave; re-registration must be idempotent |
| **F2** | — | — | wrap the pool idle wait in `FUN_1405343F0` … `FUN_140539530` | removes the root cause | site identification unfinished |

Heap arithmetic: pages are 32 KiB; the allocator refuses beyond 65,501 pages ≈ **2.00 GiB**, and the
guest has 4 GiB shared with Windows and UE. A bounded large target is safe; "never collect" is not.

`HXCPP_TARGET_FREE_SPACE` is a **percentage**, not bytes, and is consumed only in the collector's
post-sweep tail (`0x140534218..0x14053429F`), which recomputes the heap target `[0x143AC1B30]`. On a
client that never completes a collection, that tail never runs, the target stays at its `.data`
initial value of **40 KiB**, and every allocation miss collects. That is why 256 MB and 1 GiB
settings change nothing. Patching `[0x143AC1B30]` alone also fails, because the next completed
collection overwrites it from the env values.

## What would settle the remaining question

Cheapest first:

1. Run patch D on top of F3. If a frame drops to ~3 s, the two-collection model is confirmed and
   the cost is halved without touching the handshake.
2. Run F3 + `HXCPP_TARGET_FREE_SPACE` (never tested together). If the 6 s disappears after one
   collection and RSS climbs, the post-sweep tail runs and the env works; if it persists unchanged,
   either the abort is always taken or the collections come from `0x140535AD3`
   (`FUN_140535A60`, unconditional) / `0x140533925` (explicit collect).
3. Unwind tid 1348 from entry 0's stack bounds while frozen. The top frame decides idle-in-pool vs
   lock-blocked and names the callback, which selects F1 or F2.

## Evidence

`runtime/FREEZE_ANCHORS.md` §0–§6, `runtime/GC_STALE_ENTRY.md` §1–§7,
`runtime/GC_LIVENESS_PATCH.md` §1–§10, `runtime/GC_ABORT_ON_TIMEOUT.md` §0–§9,
`runtime/GC_LIVE_THREAD.md` §0–§8, `runtime/GC_HEAP_TARGET.md` §0–§5,
`MODLOG.md` R1014–R1032.
