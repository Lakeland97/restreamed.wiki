# Restreamed

Streamline (Proletariat, 2016): Steam appid 252850, depot 252852, buildid 1705176, last touched
2017-03-20, servers off 2018-04-26. Monolithic UE 4.11.2 x64, Haxe logic via hxcpp. The project
reconstructs the HTTP appserver, entity model and matchmaking replies, and documents patches for a
local host and joining client.

## Status

| Area | Status | State | Page |
|---|---|---|---|
| DRM / launcher identity | Yes | Injected `FakeID(restrea1)` cave; client logs `Using DRM: FakeID(restrea1)` | [Login](Login) |
| Login, session, entity | Yes | `Handshaking → … → LoggedIn`; branch-B `startSession` carries the `ZVER3` type cache and a 7-value `ModelEntity` | [Login](Login) |
| HOME menu | Yes | per-session player name, PLAY, STREAM SETUP, INVENTORY; the tutorial popup is suppressed by the played flag | [Login](Login) |
| HOME player model | Yes | dressed with the default cosmetic set (`home-model`). With `all-cosmetics-equip` the wardrobe pages open, a selection applies and persists (it follows to HOME); an item the player owns applies silently, and an item outside the starting set applies, persists to HOME, and reports the missing container entry in a handled dialog | [Archives](Archives) |
| Practice, challenge, tutorial | Yes | Local `ClientTravel ?variant=solo` from the WELCOME panel; the Part_1 map loads and stays up past five minutes. the entry is one-shot (the WELCOME panel appears on a fresh profile), and the only writer of `PlayedTutorial` is the challenge end widget — so completing a tutorial run does not set it | [Offline](Offline) |
| Matchmaking replies | Partial | `getOpenServer` returns a typed `OSServer`; a server-sent join URL now reaches the handler and travels to the returned host, given the public-plane `DataStoreUpdateResponse` envelope | [Matchmaking](Matchmaking) |
| Hosting from NEW MATCH | No | The click reaches only the map picker. The engine travel call takes an hxcpp string handle (the wrapper decodes it at `handle+0x18`), built from a byte length and UTF-8 bytes; a stub that performs that call has been built and checked byte-for-byte against a copy of the binary, but the travel has not been run | [Matchmaking](Matchmaking) |
| Listen server | Yes | Binds UDP 7777 on `GameCon` and holds `WaitingForPlayers` until a second player exists | [ListenHost](ListenHost) |
| Second client joins | Yes | `Join succeeded`, `Welcomed … BP_TagGameMode_C`, both peers get a pawn; the `play` profile removes the loading widget so the client renders the live match (Tag intro, HUD, timer) with no overlay | [Joining](Joining#leaving-the-loading-screen) |
| Round phases | Yes | `WaitingForPlayers → StartingRound → InRound → RoundEnding → AfterRound → flashSale`, replicated to the client | [ListenHost](ListenHost) |
| Round timer | Yes | `RoundDuration=180` from `DefaultGame.ini`; the phase latch it sets is wired to `gotoPhase(RoundEnding)`, so a two-player round ends on the clock | [ListenHost](ListenHost#what-ends-a-tag-round) |
| Player identity, contestants | Yes | The identity cave fills `playerIID`; both contestants register and `hx:938` stops | [PatchIndex](PatchIndex#contestants--scoring) |
| Scoring, round wins | Yes | A finished round records exactly one `didWin` and the payload carries `nPoints` from the player state; a passive match generates no score events, so points stay 0 | [ListenHost](ListenHost#the-matchover-fatal) |
| MatchOver → awards | Yes | The host reaches the awards UI without a fatal | [ListenHost](ListenHost) |
| Restart after a match | Yes | The phase clock hands `MatchOver` back to `WaitingForPlayers`; both peers reset and the next round starts | [ListenHost](ListenHost#the-matchover-fatal) |
| Host appserver session | No | The host never logs in, so its entity lookups miss; the visible effect is cosmetic | [ListenHost](ListenHost) |
| Dedicated server | No | no stock launch reaches a server role; the role itself is present in the client (`DedicatedServerManager`, `NM_DedicatedServer`) — see [Roadmap](Roadmap) | [RuledOut](RuledOut#dedicated-server) |
| Console map entry | No | No `-ExecCmds`, no registered command, and cheats are a Haxe table keyed by strings with spaces | [RuledOut](RuledOut) |
| Streamote / PGS service | Partial | the client's PGS public legs are served locally (active user, resource watchers, channels, polls, the mod rotation and `stream/profile`); the layer cannot be started from a client build, whose entry operation sits on a private service the client never calls | [StreamLayer](StreamLayer#the-broadcaster-gate-and-what-it-costs) |

## Conventions

[Running](Running) · [Architecture](Architecture) · [Protocol](Protocol) · [Tooling](Tooling) · [StreamLayer](StreamLayer) · [Roadmap](Roadmap)

Tags: [OBS] observed, [DER] derived, [INF] inferred, [UNK] not established, [NOT RUN] unexecuted.
Tables use status words instead — applied, verified, proposed, refuted — with the same meaning: a row's
state is what was tested, not what the page hopes. Addresses are VAs (base `0x140000000`); file offsets
and image hash in [Architecture](Architecture#image).
