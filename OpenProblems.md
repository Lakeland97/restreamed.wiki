# OpenProblems

Ranked by what still blocks a playable two-client match. Each entry states what is known, what is
missing, and the next concrete step. Numbers are ordered by dependency, not difficulty.

Resolved items are listed at the end, so this page stays about what is open.

## 1. The joined client runs at ~0.16 fps

**State.** F3 (3000 ms bounded wait, abort before the mark) keeps a joined client alive; each frame
pays two collections × 3 s. 500 ms freezes; 50 ms produces no ticks. Heap env knobs and a 1 GiB
threshold do nothing because the target decision is never reached.

**Evidence.** [GC](GC#cost), `runtime/GC_ABORT_ON_TIMEOUT.md` §7,
`runtime/GC_HEAP_TARGET.md` §2–§4, R1027–R1032.

**Missing.** Either fewer collections or a cheaper handshake. Three byte-verified edits exist and
none has been run: G8 (fixed 1 GiB threshold), G9 (never collect from the target test), G10 (drop the
second collection).

**Next step.** G10 on top of F3. It is one 5-byte edit, keeps one real collection, and halves the
per-frame cost if the two-collection model is right. If a frame drops to ~3 s, the model is
confirmed; then G8 extends the fast window.

**Risk.** G8/G9 trade stall for heap growth; pages are 32 KiB and the allocator refuses past 65,501
pages ≈ 2.00 GiB in a 4 GiB guest.

## 2. The post-match loop faults ~1.6 s after re-entry

**State.** The loop cave (`0x140cc01c8` → `0x143ab8afc`) re-enters `WaitingForPlayers` with the
correct `currentPhaseName` and a fresh `Starting match`, then the host dies with an empty
`Critical error` 1.6 s later (R1051). Without it the host parks at the awards screen.

**Evidence.** `runtime/POST_MATCH_LOOP.md`, `runtime/POST_MATCH_LOOP2.md`,
`runtime/live/ni17_host.log`, [PatchIndex](PatchIndex#post-match-loop).

**Missing.** The faulting access in the transition window. Candidates: the epilogue using the
`MatchOverPhase` instance that `gotoPhase` replaces, or work the skipped MatchOver tail would have
done (match-data send, awards UI, shutdown timer).

**Next step.** Defer the `gotoPhase` to the end of the tick (flag + call from the phase manager
update) so the `MatchOverPhase` frame is gone before the phase object is replaced; exact hook/cave in
`runtime/POST_MATCH_LOOP2.md`.

## 3. The host has no appserver session

**State.** The listen process boots straight into `GameCon?listen?IsHost=true?PlayerSessionID=host-1`
without a handshake or `startSession` (R1050), so its process-wide `SessionDataStore` is empty. Entity
lookups miss and the host logs `SLGameMode.hx:558 … not in the datastore`, which `HOST_DATASTORE.md`
shows is **cosmetic only**: the pawn is spawned and possessed on both peers (R1053).

**Evidence.** `runtime/live/host17_full.log`, `runtime/HOST_DATASTORE.md`, `runtime/live/ni16_host.log`.

**Missing.** A decision: let the host log in (revert the login-skip patches and host from HOME), seed
the datastore in-process, or accept the cosmetic gap.

**Next step.** None for playability. Treat as cosmetic until scoring or team roles read the entity.
Option C (skip the cosmetic use, file `0x7B084F`, `12 05` → `77 09`) removes the log line only.

## 4. The join-link reply crashes the client after delivery

**State.** `processUrl` returns a correct `Result.Success(UrlAction.UJoinGame(...))`; the client
reaches case 0, sets `SLLocalPlayer`, calls `connectToServer`, and dies with an unhandled native
fault (`Fatal error!`, WER `c0000005`, combase `0x2a46a0`). Six runs: reply delivered 9.7–11.3 s
after `URL found`, fatal 1.8–3.2 s later, frame counter frozen at 139 across the reply call stack.

Native `ClientTravel` reaches the same listen server without this path, so it is not on the critical
path for local testing.

**Evidence.** [Matchmaking](Matchmaking#the-join-link-crash), `runtime/PROCESSURL_JOIN.md` §5–§6,
`runtime/WAITURL_CRASH.md`, R993–R1000.

**Missing.** The faulting instruction. Candidates: `get_partyManager` derefs at `0x14067f4d2` /
`0x14067f4d5`, or the `gotoState` beacon send at `0x14067de73` / `0x14067de92`.

**Next step.** Capture a LocalDumps dump of the crash and read the faulting frame. Every static
substitution (`connectToServer` skip, `gotoState` skip, loading-screen skip, tag-0 redirect) has been
tried and none removes the fault.

## 5. HOME model has no body (cosmetics applied too early)

**State.** `applyCosmetics` runs once from `startAppServerSessionForDRM`, before HOME exists; its
`GetPawn() == null` branch is silent and never retried. The HOME log shows 32×
`GetSocketByName(): No SkeletalMesh for CharacterMesh0`. The entity already carries enough for a
default body.

**Evidence.** [Archives](Archives#the-home-model), `runtime/HOME_MODEL_TRACE.md`, R995–R998.

**Missing.** A delivery point after the pawn exists. The client makes exactly four
`postTrackingInfo` calls per login and the last is before HOME, so the existing re-push fires too
early.

**Next step.** Either find a later per-frame hook that re-applies cosmetics, or push the entity on an
op the client calls after `LoggedIn` (the menu itself makes no appserver request).

## 6. The offline map load has never been run

**State.** Practice/challenge/tutorial travel is local and needs no server, but the WELCOME modal is
the only entry, its flag is one-shot, and no click method has a recorded success.

**Evidence.** [Offline](Offline#the-unrun-probe), `runtime/PROBE_PLAN.md`.

**Next step.** One authorised, muted, event-watched launch with `PlayedTutorial` cleared. Completion
signal: the travel line and either a live map or a named failure.

## 7. No game server exists for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only
peer that exists is a second instance running as a listen host, reached by native `ClientTravel`
rather than by either appserver reply.

**Evidence.** [Matchmaking](Matchmaking), `runtime/MP_SERVER_STATIC.md`, R953–R964.

**Next step.** None until the client frame-rate problem is resolved; a dedicated server is closed
([RuledOut](RuledOut#dedicated-server)).

## Resolved

| item | result | evidence |
|---|---|---|
| Round did not wait for a second player | variant-B predicate, `playerArray.length >= 2` at file `0x7b67c8` | [ListenHost](ListenHost#waiting-for-a-second-player), R1040 |
| Host died at `MatchOver` | S2 + M2 (`0xcbf572`, `0xcbf5be`) — host survives to the awards UI | R1038 |
| Joiner never received a started round | phases replicate: `Received phase: InRound / RoundEnding / AfterRound / StartingRound`, multiple rounds, no fatal | [Joining](Joining#verified-joined-match), R1041 |
| `playerIID` empty; contestants list empty | identity cave (`0x140d46e30` → `0x143ab8b60`) + rebuild at `StartingRound`; keys `host-1`, `DevUser`; `hx:938` gone | [PatchIndex](PatchIndex#contestants--scoring), R1048 |
| No pawn / no possession | both peers have a non-null pawn (`pc+0x2F8`) after the join; `RestartPlayer` log is level 6, `Possess` logs nothing | R1053 |
| `Game Session ID is null` | diagnostic only, gates nothing | [ListenHost](ListenHost#phase-lifecycle) |

## Evidence

`LAB_BACKLOG.md` (current blocker), `runtime/MP_STATUS.md` (hand-off summary), `MODLOG.md`
R1016–R1053, and the per-problem reports cited above.
