# OpenProblems

Ranked by what blocks a playable two-client match. Each entry gives state, evidence, what is missing, and the next step.

## 1. A wardrobe selection ends in the missing singleton entity

**State.** A client on `all-cosmetics-equip` opens CHARACTER and a slot: the grid lists 18 items per
page (page 1/4 for TORSO) with previews and the model on the right. Picking a torso applies the new
model at once (a skin torso; the neck gap closes), then a handled dialog reports
`Entity __singleton__ does not exist in collection`. The client stays up; there is no fatal. Before the
guard, the page itself failed with `getSingleton cannot get a null templateID`.

**Why the page failed.** The preview apply looks up every equipped slot, including the one whose id is
empty (`[id] == 0`). `FUN_1405E9A50` lacks the non-empty guard its sibling paths have, so the empty id
reaches `getSingleton`, which builds an error. The `cosmetic_nullid` cave takes the game's own
no-template path at `0x1405FD47E` for an empty id; it does not fabricate a result.

**What remains.** The selected item's entity is not in the player's container. `equip_own_hook` applies
the entity the UI holds, which is why the model changes, but the cosmetics component re-resolves the
item through the container and fails. Create-on-miss in `FUN_141084C80` only changes the message to
`No serialized type info`: the id requested there is the `__singleton__` reference, not an item id.

**Evidence.** `runtime/live/w5_torso.png` (open page), `w5_select.png` (model applied, entity error),
`w6_select.png` (create-on-miss variant), `runtime/COSMETIC_ENTITY.md`.

**Tried.** `__singleton__` is the instanceID `getSingleton` gives the cached entity, and the apply stores
it in the slot→id map; the re-resolve then asks the container for that literal. Create-on-miss alone is
safe but cannot satisfy the literal. Changing the click-path consumer (and the other two) to read the
templateID is memory-safe — `+0x28` is always the entity's templateID — yet the client exits silently
without a fatal line once the corrected key makes the container return the entity the cave created.
That points at the newly-reached creation path (an entity built with null params), not the load. The
guard-only build survives the same sequence.

**Next step.** Return the game's own per-template `getSingleton` entity on a container miss (cached, and
the one whose components the UI already applied) instead of inserting an entity built with null params;
that keeps the consumer working without a half-built object. Design under review.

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
