# OpenProblems

Ranked by what blocks a playable two-client match. Each entry gives state, evidence, what is missing, and the next step.

## 1. The wardrobe cannot open a slot for a cosmetic the client holds no entity for

**State.** Opening CHARACTER and then a slot (TORSO) gives a handled error dialog:
`Result:UnknownError: getSingleton cannot get a null templateID`. The client keeps running. The same
failure occurs on the unpatched `client` build and on a slot whose item is equipped, so it is not
caused by `cosmetics_all` or by the selection caves: the slot page resolves each item to a template and
entity, and this server supplies neither for the wardrobe.

**Evidence.** `MenuBase.hx:318` warning in the client log at the moment TORSO is opened, with the error
dialog on screen and the client alive; `runtime/COSMETIC_ENTITY.md`.

**Cause.** The page calls `getSingleton` with an item's `templateID`; the value is null because the item
entity/template was never supplied to this client. `cosmetics_all` (file `0xA83E47`) widens the listed
set but is not the cause. This is a data problem, not a bounds problem: an out-of-range pick is already
handled by `equip_oob_hook`, and an owned-but-variationless pick by `equip_own_hook`.

**Next step.** Create the entity on a container miss (`templateID` = the id) in the lookup chain
`FUN_140a85030 -> FUN_140abb820 -> FUN_141084c80`, or push entity instances for every cosmetic id from
the appserver. The cave route needs a site outside the existing `.rdata` caves; the appserver route needs
the entity body and component shape the client accepts.

## 2. The host has no appserver session

**State.** The listen host skips login, so its `SessionDataStore` is empty and entity lookups miss;
`SLGameMode.hx:558` reports it and the visible effect is cosmetic. Contestants come from
`LoggedInPlayer`, not the datastore, so scoring is unaffected.

**Why logging in is not the fix.** Three patches sit on the login data path
(`startLogin` `0xD47A50`, `activateServer` `0xB7D8F0`, `SetPlayerDefaults` `0x7B02E3`). Dropping them
lets the host log in but breaks the identity fix: the identity cave skips records that carry an
accountID, so a logged-in host leaves both records at the process-global `devuser` and the contestants
map collapses to one key. `sendMatchData`'s POST would still fault, because `manager+0x28` is created
only when the netmode is dedicated, not when a session exists.

**Next step.** None for playability. A host that both logs in and keeps distinct identities needs the
identity cave extended to logged-in records, plus the appserver POST path; that is a larger change
than the remaining gap justifies.

## 3. The join-link reply crashes the client after delivery

**State.** `processUrl` returns `Result.Success(UrlAction.UJoinGame(...))`, and a client started with `-RunURL=streamline:/join/game/1` logs `URL found` and then `Fatal error!` about 12 s later. The failure is not an unhandled access violation: a first-chance exception handler sees only `KERNELBASE!RaiseException` (thread-name and C++ EH), and neither `procdump` nor WER LocalDumps produces a dump. The game detects the failure itself and enters its fatal path with an empty message.

**Evidence.** [Matchmaking](Matchmaking#the-join-link-crash); J1–J3 on [PatchIndex](PatchIndex#join-link-crash); the fatal log pair `=== Critical error: ===` / `Fatal error!`.

**Missing.** Where the fatal is raised: the printer, the `FErrorHist` buffer, and the caller that fires with an empty message.

**Next step.** Hook the fatal printer (or read `FErrorHist` at the hook) with a backtrace. Connect-to-server skip, `gotoState` skip, loading-screen skip and tag-0 redirect all fail to remove the fault.

## 4. No game server exists for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only peer is a second instance running as a listen host, reached by native `ClientTravel` rather than either appserver reply.

**Evidence.** [Matchmaking](Matchmaking); the build ships no server mode ([RuledOut](RuledOut#dedicated-server)).

**Next step.** None until the client stall is resolved; a dedicated server is closed.

## Resolved

| item | result | evidence |
|---|---|---|
| A joined client stayed on the loading screen | the client build returns from `openLocalLoadingScreen` (file `0x7D9B80`, `40` -> `C3`, the `play` profile), so no widget is created; the joined client renders the Tag intro, `Round 1/3 02:32`, the scoreboard and the HUD with no fatal and no overlay. For an unpatched client the overlay arms the map-loaded latch instead. Calling the close routine directly crashes the render thread | [Joining](Joining#leaving-the-loading-screen), [Overlay](Overlay) |
| Round did not wait for a second player | variant-B predicate, `playerArray.length >= 2` at file `0x7b67c8` | [ListenHost](ListenHost#waiting-for-a-second-player) |
| Host died at `MatchOver` | S2 + M2 (`0xcbf572`, `0xcbf5be`); host survives to the awards UI | [PatchIndex](PatchIndex#matchover) |
| Joiner never received a started round | phases replicate: `Received phase: InRound / RoundEnding / AfterRound / StartingRound`, multiple rounds, no fatal | [Joining](Joining#verified-joined-match) |
| `playerIID` empty; contestants list empty | identity cave (`0x140d46e30` → `0x143ab8b60`) + rebuild at `StartingRound`; keys `host-1`, `DevUser`; `hx:938` gone | [PatchIndex](PatchIndex#contestants--scoring) |
| No pawn / no possession | both peers hold a non-null pawn at `pc+0x2F8` after the join; `RestartPlayer` logs at level 6, `Possess` logs nothing | [PatchIndex](PatchIndex#pawn--restart) |
| `Game Session ID is null` | diagnostic only, gates nothing | [ListenHost](ListenHost#phase-lifecycle) |
| Restart after a match | the phase clock returns `MatchOver` to `WaitingForPlayers`; the next round starts | [ListenHost](ListenHost#the-matchover-fatal) |
| Round winner recorded | `sendMatchData` marks the winning contestant `didWin` in the logged payload | [ListenHost](ListenHost#the-matchover-fatal) |
| Score reaches the payload | `updateMatchData` copies `playerState+0x398` into `nPoints` before the payload is built | [ListenHost](ListenHost#the-matchover-fatal) |
