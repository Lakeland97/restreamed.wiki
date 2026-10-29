# RuledOut

Hypotheses that were tested and failed, or claims that were made and later withdrawn. Each entry
records the evidence that killed it, so the same ground is not re-covered.

## Dedicated server

**Claim.** A dedicated server can be run from the shipped build (`-server`, `GIsClient=0`, a server
map), giving a real peer for matchmaking.

**Tests and results.**

| test | result |
|---|---|
| binary scan for a `-server` switch | no switch is parsed; this build ships no server mode |
| `GIsClient=0` / `GIsServer=1` forced boot | still enters `LoginGameMode` (a client login) |
| `GameDefaultMap` set to a server map | still `LoginGameMode` |
| Haxe server flow (`HAXE_SERVER_MODE.md`) | exists, but only the first map can reach it |
| real launch with an `IpNetDriver` override, `AWS_REGION`, `PUBLIC_IP`, `ServerDefaultMap`, `?game=` | did not bind 7777, produced no log |
| `-server` launch | behaves as a client login |

**Conclusion.** Closed, not pending. Re-open only if a UE 4.11.2 dedicated-server build appears.
The private-plane replies in the mock (`getServerOptions`, `hostedServerHeartbeat`, …) are correct
but unreachable from a listen host, which has no private proxy.

**Evidence.** `runtime/MP_SERVER_STATIC.md`, `runtime/DS_NO_BIND_STATIC.md`,
`runtime/HAXE_SERVER_MODE.md`, R953–R964.

## Console as an entry point

**Claim.** `challenge start` / `tutorial start` can be typed into the UE console, or `-ExecCmds=` can
issue them at boot.

**Tests and results.**

- The strings are **not** console commands. They are keys in a Haxe table
  (`sl.game.cheats.GameClientCheats`, `DAT_143bc7520`, built by `FUN_140d1b540`), each
  `{full-line key, help "cheat", closure}`. No `IConsoleManager` command and no `exec` UFUNCTION
  exists for them. A console cannot address a key containing a space.
- `-ExecCmds=` occurs **zero** times in the image, ASCII and UTF-16.
- `UConsole` itself ships (config `ConsoleClassName=/Script/Engine.Console`, `ConsoleKeys=Tilde`),
  but the toggle handler was never located; "press `~`" remains **[UNK]**.
- The handlers do work if reached: `FUN_140d1a320` / `FUN_140d1ac90` are one-line bodies that
  `call 0x1407A9D30` at `0x140D1A349` / `0x140D1ACB9`.

**Conclusion.** There is no non-UI route to a solo map on a launched client. One click on the WELCOME
modal is the only entry.

**Evidence.** `runtime/CONSOLE_REACHABILITY.md` §0–§4, R971, R973.

## Renamed executables fail the DRM gate

**Claim.** The FakeID/AuthError gate rejects a renamed copy of the executable, so patches must be
applied to the installed file.

**Tests and results.**

- A body scan of the eight DRM/login functions finds no module path, checksum read, image hash,
  `WinVerifyTrust`, appmanifest or registry access.
- The gate's real failures are `Could not verify Steam identity.` and
  `Could not find identity neither through Steam nor Twitch`; the "must be run online through Steam
  or Twitch Launcher" sentence is pak UI text, not the check's message.
- `FakeID` is never a detector output: the builder `FUN_140d170c0` is referenced only from the hxcpp
  class table, so it is reachable only by deserialisation — i.e. from the injected cave.
- R1006/R1007's host ran from `Streamline_ni6.exe` while the joining client logged
  `Using DRM: FakeID(restrea1)`. The copy worked.

**Conclusion.** The gate is **launcher identity**, file-blind. A copy passes whenever the process
carries an identity or the cave. "Patch in place with a backup" is good hygiene, not a requirement.

**Evidence.** `runtime/FAKEID_CHECK.md`, R1014, R1020.

## The PE checksum is the DRM gate

**Claim.** FakeID compares the stored PE checksum with the file; a stale checksum causes AuthError.

**Tests and results.**

- Empirically, patching without recomputing produced AuthError, and recomputing fixed it — the
  observation stands.
- But the **retail** exe's stored checksum is already `0x2a9c` below the content-derived value, so a
  `stored == computed` gate would reject retail itself.
- No code consumes the field; the only PE-header parsers are CRT `_ValidateImageBase` and startup.
- The R999 conclusion is therefore **confounded**, not reproducible from the binary.

**Conclusion.** Recompute the checksum as hygiene. Do not cite it as the gate's mechanism.

**Evidence.** R999, R1001, R1014 §5, R1020.

## Injecting a synthetic session context fixes the host

**Claim.** If the host cannot reach the appserver, a synthetic `LocalSessionService.m_context` (or a
`ModelEntity` injected into the datastore) lets it log in and spawn.

**Tests and results.**

- The context is not the gate. `isPlayerLoaded` tests that `playerIID` is non-null; the record is
  applied **downstream** of the context, and `setPlayer` (`FUN_140d367b0`) stores nothing (it assigns
  a random id to a field-less object).
- `PlayerState.playerIID` has exactly one writer, `FUN_1407ea900`, called only from
  `FUN_140b82390` inside the entity-Ok branch of the appserver player load.
- The kick is the only hard IID gate; with P5 the host survives an empty IID, but
  `SetPlayerDefaults` warns `Setting player defaults with no playerIID` and skips team+cosmetics.
- A context-only or bypass variant produces `Setting player defaults with no playerIID` +
  `KickReason:ServerError`; a synthesised non-empty IID produces `<iid> not in the datastore` first.

**Conclusion.** The context can be faked; the *player record* is what matters, and only the entity
push creates one. The clean route is to make the host load a player (HNS_SHARED_KEY +
`loadPlayerFromSession`) or accept null identity.

**Evidence.** `runtime/HOST_CONTEXT_INJECT.md` §1–§5, `runtime/NULL_IDENTITY_HOST.md` §1–§4,
R987–R988.

## Fabricating entities and components

**Claim.** A hand-built entity, or a standalone component element, can populate the datastore.

**Tests and results.**

- Standalone component elements crash the push every time, with complete fields (R811, R814).
- Inline components inside the entity body are not read: the 7 values are name, templateID,
  StringMap, a guarded value, an event, a count, and the hash.
- Components come from the entity's **template** (`addComponent`), not the wire (R816).
- A template with no component definitions still crashes; a real template ID changes the failure
  mode (R819); the accepted shape is a non-matching hash plus the template's `autoConstruct`.
- The "second account entity" was never the right fix: `accounts` was a two-entry string-table shift
  in the serializer (R934 → R937).

**Conclusion.** One entity per element, real template ID, non-matching hash. No exceptions were
found.

**Evidence.** [Entities](Entities#components-are-not-pushable), R807–R819, R934–R937.

## A bounded GC wait is a safe fix

**Claim.** Shortening the collector's `INFINITE` wait to a bound lets the client proceed.

**Tests and results.**

- 100 ms then proceed: the freeze becomes a unique `Fatal error` ~66 s later. The sweep ran while an
  unmarked, live thread held objects — use-after-free.
- 500 ms with the abort-before-mark stub (F3): froze at the same `BeginPlay`.
- 50 ms: no ticks within 60 s.
- 3000 ms: survives; each frame pays 6 s.

**Conclusion.** Proceeding without the peer's ack is unsound. Aborting before the mark is sound but
only converts the stall into progress when the wait is long enough for the translated ack. The cost
is the handshake, not the abort.

**Evidence.** [GC](GC#attempts-in-order), R1020, R1028, R1030, `runtime/GC_ABORT_ON_TIMEOUT.md` §6.

## A liveness gate fixes the freeze

**Claim.** The freeze is caused by a dead thread's stale `ThreadInfo`; skipping entries whose thread
has exited fixes it.

**Tests and results.**

- P1 (`tid == 0`, 8 bytes) is safe and cannot skip a live thread — but the observed entry has a
  non-zero tid (5804) that was never cleared.
- The full `OpenThread`/`GetExitCodeThread` gate (215-byte stub, hook `0x5334FB`) was installed and
  run: the client logged in, joined, received `WaitingForPlayers`, and froze at `BeginPlay` exactly
  as before. In the frozen state **both** events were unsignaled, and the blocking peer (tid 1348)
  was live.

**Conclusion.** The primary defect is a live thread parked outside the GC checkpoints, not a stale
registration. Collector-side liveness checks cannot help.

**Evidence.** `runtime/GC_STALE_ENTRY.md` §6, `runtime/GC_LIVENESS_PATCH.md`, R1023, R1024.

## Heap-size environment variables can prevent the stall

**Claim.** `HXCPP_MINIMUM_WORKING_MEMORY` / `HXCPP_TARGET_FREE_SPACE` at 256 MB–1 GiB make
collections rare enough to avoid the freeze.

**Tests and results.**

- A pristine client with both at 268,435,456 joined and stopped at `BeginPlay` identically.
- A 1 GiB in-place threshold also did not prevent it.
- `HXCPP_TARGET_FREE_SPACE` is a **percentage**, and it is consumed only in the post-sweep tail,
  which never runs while collections cannot complete. The target stays at its `.data` initial value
  of 40 KiB, so every allocation miss collects.

**Conclusion.** The knob is never reached. Patch the decision, not the environment.

**Evidence.** `runtime/GC_HEAP_TARGET.md` §0–§2, R1029, R1031, R1032.

## The joined client blocks in the phase-begin path

**Claim.** `GamePhaseManager.BeginPlay` waits on session data (`Game Session ID`), so the freeze is a
game-logic block.

**Tests and results.**

- `BeginPlay` (`FUN_140612550`, `GamePhaseManager.hx:181`) is trace emit → native begin → null guard;
  it cannot block.
- The 405 branch has two side effects only (`Error` trace, `SetRichPresence`); no control flow
  depends on it.
- `gameSessionID` is `sl.config.SLLocalPlayer+0x78`, a plain Haxe field with no replication
  declaration and no writer. `GamePhaseManager` replicates only `m_replicationPacket` and
  `m_remainingTimeRep`.
- The dump shows the collector waiting, not the game thread in Haxe.

**Conclusion.** The line is diagnostic. The freeze is the GC handshake
([GC](GC#mechanism)).

**Evidence.** `runtime/PHASE_FREEZE.md`, `runtime/MATCH_START_GATES.md` §2–§3, R1009–R1016.

## "No `Calling players loaded callback` means gate 3 failed"

**Claim.** Because no host log contains that line, `checkAllPlayersLoaded` never returned true, so
the predicate force was not effective.

**Tests and results.**

- The line is inside `if (*(this+0x28) != 0)` (`cmpq $0x0,0x28(%rdi)` at `0x140719330`,
  `je 0x14071940a`). With no callback registered it is skipped even when every gate passes.
- The real silent blocker was gate 5b (`IsPlayInEditor`), which returns with no log at all.
- Once P5 was added, the lifecycle ran.

**Conclusion.** The inference is withdrawn; the absence proves nothing.

**Evidence.** `runtime/PHASE_ADVANCE_GATES.md` §0, R1033–R1034.

## `switchServerMap` only travels under `NM_DedicatedServer`

**Claim.** The host's map-travel helper is dedicated-only, so a listen host cannot change maps.

**Tests and results.** `FUN_1407aec30` compares the net mode at `0x1407aee69`; the equal branch calls
the travel closure directly, the non-equal branch opens a loading screen and defers the **same**
closure by one tick. Both travel; the closure reaches `UWorld::ServerTravel`.

**Conclusion.** Wrong; corrected in `LISTEN_SERVER_STATIC.md` §2. This matters because the host
travel path strips `IsHost`/`PlayerSessionID` (H11).

## The "10 s WaitingForURL timer"

**Claim.** A 10 s timer inside `WaitingForURL` delays the join and then kills the client.

**Tests and results.**

- `SLHelpers.delay` has 16 call sites (1, 2, 4, 10, 15 s), but neither `checkForUrlRequest` nor
  `gotoState` arms one.
- The only 2 s timer is gated by state mask `0x1920` = tags {5, 8, 11, 12}, which excludes
  `WaitingForURL` (10), `JoiningGame` (3) and `Error` (1).
- The 9.7–11.3 s is the **send** delay of `processUrl`; the fatal is 1.8–3.2 s after the delivered
  reply, with the frame counter frozen.

**Conclusion.** No such timer exists. The death is synchronous in the reply call stack.

**Evidence.** `runtime/WAITURL_CRASH.md`, R1000.

## Synthetic UI input reaches the game

**Claim.** The PLAY button or the WELCOME modal can be driven by scheduled-task mouse/keyboard
automation.

**Tests and results.**

- Synthetic mouse events never reach Slate; scheduled-task input lands in session 0, not the
  interactive desktop.
- Coordinates were not client-relative; the "verified" cursor positions were the clicker's own
  console, not the game. One attempt opened the Quit Game confirmation.
- A task that stays `Running` makes later `/Run` calls silent no-ops; `schtasks /End` does not kill
  the child it spawned.

**Conclusion.** UI automation is not a reliable instrument. Native in-process calls
(`ClientTravel`) replaced it, and the offline click remains unproven.

**Evidence.** R905–R917, `runtime/PROBE_PLAN.md`.

## The client retries login continuously

**Claim.** 364 `startSession` calls in the mock log prove a retry loop.

**Tests and results.** The calls span many separate launches. The login screen's own RECONNECT
button produces the same counts without any automatic retry, and no probe has pressed it except
deliberately. Nothing establishes a retry.

**Conclusion.** Not established; do not assume a retry mechanism.

**Evidence.** R900.

## Patching the heap-target `.data` dword is enough

**Claim.** Setting `[0x143AC1B30]` to a large value makes collections rare.

**Tests and results.** It works until the next completed collection, whose post-sweep tail
overwrites it from the (default) env values, i.e. back to ~10 MiB. It is only meaningful together
with the env knob, and then it is unbounded.

**Conclusion.** Patch the decision (G8), not the stored target.

**Evidence.** `runtime/GC_HEAP_TARGET.md` §3.6.

## Other corrections worth keeping

| claim | correction |
|---|---|
| `PlayerStart` count in the tutorial map is 12 | **10** placed actors; the name table's 12 includes the class name and `Default__TutorialPlayerStart` |
| `equipCosmeticItems` reply caused a restart | the reply body is never read; only the `Result` tag is checked. The 12:30:23 restart was a relaunch after a VM start |
| the `0x16ffc22` Login patch "did not work" | it was applied to `Streamline.exe` while the launcher started `Streamline_ls.exe`; the running image did not contain the edit |
| `m_accounts` must be a separate account entity | the account record is a field of the context; the second entity was compensating for a string-table shift |
| a 60 s disconnect is a protocol rejection | it is the default net timeout under a slow map load; 600 s removes it |
| the host's 15 min kick is an activity check | it is the `WaitingForPlayers` phase timer (900 s, set in `SLGameMode.__new`) |
| `isHost` can be fixed with the 2-byte branch at `0x140b83406` | it reloads the same false `LoggedInPlayer+0x30`; the writer is `FUN_140d43140` (`0x140d431a5`) |
