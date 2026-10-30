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
item through the container and fails on the `__singleton__` instance id.

**Evidence.** `runtime/live/w5_torso.png` (open page), `w5_select.png` (model applied, entity error),
`w6_select.png` (create-on-miss variant), `runtime/COSMETIC_ENTITY.md`.

**Tried.** `__singleton__` is the instanceID `getSingleton` gives the cached entity; the re-resolve asks
the container for that literal. Changing the consumer to read the templateID is memory-safe, but the
client exits silently once the container returns an entity — whether that entity is created with
`createByID` or is the cached `getSingleton` one. Both are built with a zero colour-theme parameter, and
the consumer dereferences components the clothing template expects to be themed. The guard-only build
survives the same sequence.

**Next step.** Plumb the item's `colorTheme` into the entity the resolver returns (the UI holds it; the
container resolver does not see it). This is a multi-site change and larger than the remaining gap
justifies, so the wardrobe stays at the preview state: pages open, a pick applies the model, a handled
dialog reports the missing entity.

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

**State.** `processUrl` returns `Result.Success(UrlAction.UJoinGame(...))`, and a client started with
`-RunURL=streamline:/join/game/1` logs `URL found` then dies with an empty fatal banner. The banner
comes from `FWindowsErrorOutputDevice::HandleError`, reading `GErrorHist`, which still holds the PreInit
default `Fatal error!`: no fatal log or error-history writer ran.

**Finding.** The handler closure's first statement is a `Response:` trace. It is absent in every
`Success(...)` capture, including one with no payload, and present only in an `Error(...)` run that dies
later — so the reply dies before the closure body. The `UJoinGame` fields are total and cannot abort;
the first divergence from the working native travel is the `model.Result` tag, not a URL option.

**Next step.** Run the discriminator: a 5-byte skip of the closure's `Std.string`+trace prologue at
`0x14067227F`. If it survives, that block is the fault; if not, the closure is never invoked and the
fault is in the remoting dispatch/deserializer, which needs a dump or a response-consumer hook. All
handler-side patches are behind the fault and cannot help.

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
