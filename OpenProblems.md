# OpenProblems

Ranked by what blocks a playable two-client match. Each entry gives state, evidence, what is missing, and the next step.

## 1. Round points are never recorded

**State.** A finished round does pick a `winningPlayer` and `sendMatchData` marks that contestant
`didWin => true`; the payload is built and logged. `nPoints`, `nGoals` and `nAssists` are always 0
because no host-path writer copies the Tag score onto the contestant record, and posting the payload
faults on the null private appserver proxy.

**Evidence.** [ListenHost](ListenHost#the-matchover-fatal); the `sending match data` line carries the
whole payload, e.g. `didWin => true, playerIID => host-1, nPoints => 0, nGoals => 0`.

**Next step.** Find the native Tag score field (`SeekPlayerState`/`SeekGameState` `+0x398`) and add
the copy into `FUN_140B7F560`'s record, or accept the payload as the record of the result.

## 2. The joined client stalls in the GC handshake

**State.** A 3000 ms bounded wait with an abort before the mark keeps a joined client alive at seconds per frame; 500 ms freezes and 50 ms produces no ticks within 60 s. Heap environment knobs and a 1 GiB threshold do nothing because the target decision is never reached. G9 (never collect from the target test) and G10 (drop the second collection) were both run and change nothing: the cost stays at ~6 s per frame ([GC](GC#mechanism)).

**Evidence.** The collector's per-entry loop sets `INFINITE` at `0x140534110` before `WaitForSingleObject`; G1–G2 on [PatchIndex](PatchIndex#gc); the 3000 ms immediate is `B8 0B 00 00` at file `0x3AB7DE8`.

**Missing.** Which collector entry pays the cost. G9 and G10 are ruled out; G8 (fixed 1 GiB threshold) is untested.

**Next step.** Hook `0x140534110` and count entries per frame, then choose a cheaper handshake or a different allocation policy. G8 changes when a collection starts, not its cost.

**Risk.** G8/G9 trade stall for heap growth; pages are 32 KiB and the allocator refuses past 65,501 pages ≈ 2.00 GiB.

## 3. The host has no appserver session

**State.** The listen process boots straight into `GameCon?listen?IsHost=true?PlayerSessionID=host-1` without a handshake or `startSession`, so its process-wide `SessionDataStore` is empty. Entity lookups miss and the host logs `SLGameMode.hx:558 … not in the datastore`. This is cosmetic: the pawn still spawns and is possessed on both peers.

**Evidence.** [ListenHost](ListenHost#the-host-has-no-appserver-session); the `:558` line; R1 on [PatchIndex](PatchIndex#pawn--restart) exposes the entity fetch.

**Missing.** A decision: let the host log in (revert the login-skip patches, host from HOME), seed the datastore in-process, or accept the gap.

**Next step.** None for playability. Skipping the cosmetic use (file `0x7B084F`, `12 05` → `77 09`) removes the log line only.

The login option is confirmed to populate the player, not only the store. After a `ClientTravel` into
the tutorial map the new world logs `setting loggedInPlayer …`, `startLogin …`,
`starting to load player from app server,` with an empty tail, `Setting player ID …`, then
`Login complete`; a direct `?listen` boot instead ends in
`Could not log in player … Missing session context`. A listen world entered after login therefore
carries the session context and the record identity.

## 4. The join-link reply crashes the client after delivery

**State.** `processUrl` returns `Result.Success(UrlAction.UJoinGame(...))`; the client reaches case 0, sets `SLLocalPlayer`, calls `connectToServer`, and dies with an unhandled native fault (`Fatal error!`, WER `c0000005`, combase `0x2a46a0`). Six runs: reply delivered 9.7–11.3 s after `URL found`, fatal 1.8–3.2 s later, frame counter frozen at 139 across the reply call stack.

Native `ClientTravel` reaches the same listen server without this path, so the crash is not on the local-testing critical path ([Joining](Joining#native-travel-abi)).

**Evidence.** [Matchmaking](Matchmaking#the-join-link-crash); J1–J3 on [PatchIndex](PatchIndex#join-link-crash); none removes the fault.

**Missing.** The faulting instruction. Candidates: `get_partyManager` derefs at `0x14067f4d2`/`0x14067f4d5`, or the `gotoState` beacon send at `0x14067de73`/`0x14067de92`.

**Next step.** Capture a LocalDumps dump and read the faulting frame. Connect-to-server skip, `gotoState` skip, loading-screen skip and tag-0 redirect all fail to remove it.

## 5. No game server exists for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only peer is a second instance running as a listen host, reached by native `ClientTravel` rather than either appserver reply.

**Evidence.** [Matchmaking](Matchmaking); the build ships no server mode ([RuledOut](RuledOut#dedicated-server)).

**Next step.** None until the client stall is resolved; a dedicated server is closed.

## Resolved

| item | result | evidence |
|---|---|---|
| Round did not wait for a second player | variant-B predicate, `playerArray.length >= 2` at file `0x7b67c8` | [ListenHost](ListenHost#waiting-for-a-second-player) |
| Host died at `MatchOver` | S2 + M2 (`0xcbf572`, `0xcbf5be`); host survives to the awards UI | [PatchIndex](PatchIndex#matchover) |
| Joiner never received a started round | phases replicate: `Received phase: InRound / RoundEnding / AfterRound / StartingRound`, multiple rounds, no fatal | [Joining](Joining#verified-joined-match) |
| `playerIID` empty; contestants list empty | identity cave (`0x140d46e30` → `0x143ab8b60`) + rebuild at `StartingRound`; keys `host-1`, `DevUser`; `hx:938` gone | [PatchIndex](PatchIndex#contestants--scoring) |
| No pawn / no possession | both peers hold a non-null pawn at `pc+0x2F8` after the join; `RestartPlayer` logs at level 6, `Possess` logs nothing | [PatchIndex](PatchIndex#pawn--restart) |
| `Game Session ID is null` | diagnostic only, gates nothing | [ListenHost](ListenHost#phase-lifecycle) |
| Restart after a match | the phase clock returns `MatchOver` to `WaitingForPlayers`; the next round starts | [ListenHost](ListenHost#the-matchover-fatal) |
| Round winner recorded | `sendMatchData` marks the winning contestant `didWin` in the logged payload | [ListenHost](ListenHost#the-matchover-fatal) |
