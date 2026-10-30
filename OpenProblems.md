# OpenProblems

Ranked by what still blocks a playable two-client match. Each entry states what is known, what is
missing, and the next concrete step. Numbers are ordered by dependency, not difficulty.

Resolved items are listed at the end, so this page stays about what is open.

## 1. The joined client stalls in the GC handshake

**State.** A 3000 ms bounded wait with an abort before the mark keeps a joined client alive, at
seconds per frame. A 500 ms bound freezes and 50 ms produces no ticks within 60 s. Heap environment
knobs and a 1 GiB threshold do nothing because the target decision is never reached. Dropping the
second collection and never collecting from the target test were both run and change nothing: the
cost stays at ~6 s per frame ([GC](GC#mechanism)).

**Evidence.** The collector's per-entry loop sets an `INFINITE` timeout at `0x140534110` before
`WaitForSingleObject`; the bounded-wait rows are G1–G2 on [PatchIndex](PatchIndex#gc), and the
3000 ms immediate is `B8 0B 00 00` at file `0x3AB7DE8`.

**Missing.** Which collector entry actually pays the cost. Two of the three static levers are now
ruled out (G9, G10); the untested one is G8 (fixed 1 GiB threshold).

**Next step.** Count collector entries per frame with a hook on `0x140534110`, then decide between a
cheaper handshake and a different allocation policy. G8 alone only changes when a collection starts,
not what it costs.

**Risk.** G8/G9 trade stall for heap growth; pages are 32 KiB and the allocator refuses past 65,501
pages ≈ 2.00 GiB.

## 2. The post-match loop faults ~1.6 s after re-entry

**State.** The loop cave (`0x140cc01c8` → `0x143ab8afc`) re-enters `WaitingForPlayers` with the
correct `currentPhaseName` and a fresh `Starting match`, then the host dies with an empty
`Critical error` 1.6 s later. Without it the host parks at the awards screen.

**Evidence.** The host log shows `MatchOver → WaitingForPlayers`, a new `Starting match`, then
`LogWindows:Error: === Critical error: ===` with an empty message. The cave bytes and the `.rdata`
header are rows L1–L2 on [PatchIndex](PatchIndex#post-match-loop).

**Missing.** The faulting access in the transition window. Candidates: the epilogue using the
`MatchOverPhase` instance that `gotoPhase` replaces, or work the skipped MatchOver tail would have
done (match-data send, awards UI, shutdown timer).

**Next step.** Defer the `gotoPhase` to the end of the tick (flag + call from the phase manager
update) so the `MatchOverPhase` frame is gone before the phase object is replaced.

## 3. The host has no appserver session

**State.** The listen process boots straight into
`GameCon?listen?IsHost=true?PlayerSessionID=host-1` without a handshake or `startSession`, so its
process-wide `SessionDataStore` is empty. Entity lookups miss and the host logs
`SLGameMode.hx:558 … not in the datastore`, which is **cosmetic only**: the pawn is spawned and
possessed on both peers. Both peers have a non-null pawn at `pc+0x2F8` after the join.

**Evidence.** [ListenHost](ListenHost#the-host-has-no-appserver-session) and the `:558` line above;
[PatchIndex](PatchIndex#pawn--restart) row R1 exposes the entity fetch.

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
path for local testing ([Joining](Joining#native-travel-abi)).

**Evidence.** [Matchmaking](Matchmaking#the-join-link-crash); the static substitutions are rows
J1–J3 on [PatchIndex](PatchIndex#join-link-crash), and none removes the fault.

**Missing.** The faulting instruction. Candidates: `get_partyManager` derefs at `0x14067f4d2` /
`0x14067f4d5`, or the `gotoState` beacon send at `0x14067de73` / `0x14067de92`.

**Next step.** Capture a LocalDumps dump of the crash and read the faulting frame. Every static
substitution (connect-to-server skip, `gotoState` skip, loading-screen skip, tag-0 redirect) has
been tried and none removes the fault.

## 5. HOME model has no body (cosmetics applied too early)

**State.** `applyCosmetics` runs once from `startAppServerSessionForDRM`, before HOME exists; its
`GetPawn() == null` branch is silent and never retried. The HOME log shows 32×
`GetSocketByName(): No SkeletalMesh for CharacterMesh0`. The entity already carries enough for a
default body.

**Evidence.** [Archives](Archives#the-home-model) has the call sites
(`SetPlayerDefaults` `0x1407b14c5`, `onPlayerDataUpdated` `0x14067ad19`,
`onPlayerDataReceivedFromAppServer` `0x140b828b6`) and the three re-push knobs.

**Missing.** A delivery point after the pawn exists. The client makes exactly four
`postTrackingInfo` calls per login and the last is before HOME, so the existing re-push fires too
early.

**Next step.** Either find a later per-frame hook that re-applies cosmetics, or push the entity on an
op the client calls after `LoggedIn` (the menu itself makes no appserver request).

## 6. The offline map load has never been run

**State.** Practice/challenge/tutorial travel is local and needs no server, but the WELCOME modal is
the only entry, its flag is one-shot, and no click method has a recorded success.

**Evidence.** [Offline](Offline#the-unrun-probe) has the travel path, the `PlayedTutorial` gate at
`+0xca`, and the two unproven click methods.

**Next step.** One event-watched launch with `PlayedTutorial` cleared. Completion signal: the travel
line and either a live map or a named failure.

## 7. No game server exists for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only
peer that exists is a second instance running as a listen host, reached by native `ClientTravel`
rather than by either appserver reply.

**Evidence.** [Matchmaking](Matchmaking) has both reply paths; the build ships no server mode
([RuledOut](RuledOut#dedicated-server)).

**Next step.** None until the client stall is resolved; a dedicated server is closed.

## Resolved

| item | result | evidence |
|---|---|---|
| Round did not wait for a second player | variant-B predicate, `playerArray.length >= 2` at file `0x7b67c8` | [ListenHost](ListenHost#waiting-for-a-second-player) |
| Host died at `MatchOver` | S2 + M2 (`0xcbf572`, `0xcbf5be`) — host survives to the awards UI | [PatchIndex](PatchIndex#matchover) |
| Joiner never received a started round | phases replicate: `Received phase: InRound / RoundEnding / AfterRound / StartingRound`, multiple rounds, no fatal | [Joining](Joining#verified-joined-match) |
| `playerIID` empty; contestants list empty | identity cave (`0x140d46e30` → `0x143ab8b60`) + rebuild at `StartingRound`; keys `host-1`, `DevUser`; `hx:938` gone | [PatchIndex](PatchIndex#contestants--scoring) |
| No pawn / no possession | both peers have a non-null pawn (`pc+0x2F8`) after the join; `RestartPlayer` log is level 6, `Possess` logs nothing | [PatchIndex](PatchIndex#pawn--restart) |
| `Game Session ID is null` | diagnostic only, gates nothing | [ListenHost](ListenHost#phase-lifecycle) |
