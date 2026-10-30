# OpenProblems

Ranked by what blocks a playable two-client match. Each entry gives state, evidence, what is missing, and the next step.

## 1. A joined client stays on the loading screen

**State.** The client connects (`Welcomed`), receives phases (`InRound`, `RoundEnding`), and keeps
ticking (frames advance, ~1 fps), but the window stays on `LOADING...`. The match logic runs behind a
loading UI that is never dismissed, so a joined match is not playable even though the network side
works.

**Evidence.** Client logs with `GamePhaseManager.BeginPlay()` and later phase receipts while the screen
stays on `LOADING`; `runtime/LOADING_SCREEN.md`.

**What was found.** The widget is created on travel and its close routine (`FUN_1407D9E60`) is simply
never called: the only success trigger is a dedicated-server map-loaded branch or a `connectToServer`
callback, and a native-travel join runs neither. Calling the close directly dismisses the screen and
the live match renders (`Round 1/3`, HUD, character in world).

**Remaining problem.** In this environment the close is followed by a `RenderingThread.cpp:682` fatal
within a minute, whether it is called at 15 s or 60 s. The loading screen masks a render thread that
never becomes ready here; the same failure class as the collector stall. Whether a native machine
behaves differently is unmeasured.

**Solved (overlay).** The missing notification is `setMapLoaded` (`FUN_1407DA770`). Arming it 8 s after
the widget appears lets the game's tick call `closeLoadingScreen`; the joined client then renders the
live match (`Round 2/3`, scoreboard, HUD, no fatal). Calling the close routine directly instead crashes
the render thread, and the dedicated-only branch in the map-loaded handler is not reached for a
`Browse` join.

**Remaining.** A game-side equivalent (a cave at a site that runs on every client, e.g. the phase-receive
function at `0x140618266`) would make the fix overlay-independent. Long-run stability on native hardware
is still unmeasured.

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

## 5. Equipping a non-default cosmetic fails

**State.** The wardrobe lists all 240 cosmetic ids (`all-cosmetics`), the HOME model is dressed with the
defaults, but choosing an item that is not in the inventory stops at `Trying to equip unowned item`
(`0x1405F7CE9`). The equip path resolves the id to an item entity from the inventory array, so skipping
the check alone would equip a null entity.

**Evidence.** `runtime/ALL_COSMETICS.md` §4; `runtime/HOME_MODEL_COSMETICS.md`.

**Why the payload cannot fix it.** `startingItemEntries` is a
`ComponentPropertyDefinition` array, but component data comes from the client's own template store, the
entity body has no component-data slot, and nothing consumes the property. More fundamentally, no
cosmetic template carries the `ItemComponent.inventoryType` the owned enumerator filters on, so an
inserted cosmetic entity would not be enumerated as owned at all.

**Next step.** A cave that creates the item entity (`FUN_1408937C0`) *and* supplies an `ItemComponent`
with the right inventory type, or a separate owned-set the enumerator consults. The first cheap check
is the writer of `DAT_143bc6888` (which type the enumerator asks for).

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
| Score reaches the payload | `updateMatchData` copies `playerState+0x398` into `nPoints` before the payload is built | [ListenHost](ListenHost#the-matchover-fatal) |
