# OpenProblems

Ranked by what blocks a playable two-client match. Each entry gives state, evidence, what is missing, and the next step.

## 1. A wardrobe selection cannot be recorded

**State.** A client on `all-cosmetics-equip` opens CHARACTER and a slot: the grid lists 18 items per
page (page 1/4 for TORSO) with previews and the model on the right. Picking a torso applies the new model
at once, then the shipped build reports `Entity __singleton__ does not exist in collection` in a handled
dialog; the client stays up and the pick is not recorded. Before the null-id guard the page itself failed
with `getSingleton cannot get a null templateID`.

**Why the page failed.** The preview apply looks up every equipped slot, including one whose id is empty.
`FUN_1405E9A50` lacks the non-empty guard its sibling paths have, so the empty id reaches `getSingleton`,
which builds an error. The `cosmetic_nullid` cave takes the game's own no-template path at
`0x1405FD47E` for an empty id; it does not fabricate a result.

**Where the experimental fixes stop.** With confirmed navigation and a lean probe, the pick was captured
as `click → getSingletonCosmetic (Success ×2) → FUN_140600500 → access violation`. `FUN_140600500` is the
**error reporter** (its entry formats a Haxe String), and the fault address is inside the game's
`"Singleton for <id> does not have component <name>"` message. Hooks on the component check
(`0x140894530` called from `getSingleton`'s check) and on the named fetch never fired: the singleton
created for the resolver is missing the component the check wants, and the error formatter then faults
while building the message. Changing the lookup key, calling the wrapper, supplying a theme map (even
with a non-null empty-string pointer) and create-on-miss were all one layer too early.

**Next step.** Complete the entity model: the resolver needs an entity that actually carries the checked
cosmetic component (the creation/params/template path), not another key or wrapper change. That is a
larger change than the preview gap justifies, so the preview state stands: pages open, a pick applies
the model, and the error path follows.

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

## 3. A dedicated game server does not exist for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only peer is a second instance running as a listen host, reached by native `ClientTravel` rather than either appserver reply.

**Evidence.** [Matchmaking](Matchmaking); the build ships no server mode ([RuledOut](RuledOut#dedicated-server)).

**Next step.** None until the client stall is resolved; a dedicated server is closed.

## Resolved

| item | result | evidence |
|---|---|---|
| The join-link reply crashed the client | the mock now returns the public-plane `DataStoreUpdateResponse` envelope; the handler prints `Response: Success(UJoinGame(...))` and the client travels to the returned host, whose Join case sends its own map (`ClientTravel(server LastURL/current package)`) while the URL's map token is never read | [Matchmaking](Matchmaking#the-join-link-crash), `runtime/live/url_dsur6.log` |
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
