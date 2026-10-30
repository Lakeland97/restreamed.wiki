# Restreamed — Streamline revival

Streamline (Proletariat, 2016) is a 16-player arena shooter published on Steam (appid 252850,
depot 252852, buildid 1705176, last touched 2017-03-20). Its servers were switched off on
2018-04-26; the client is a monolithic UE 4.11.2 x64 build with its game logic compiled from Haxe
through hxcpp. This project reconstructs the backend it expects — the HTTP appserver, the entity
data model, the matchmaking replies — and documents the client patches needed to run a host and a
joining client locally.

Nothing here ships game files or decompiled code. The published artifacts are
`mock_appserver.py`, `tools/*.py` and `tests/*.py`.

## Status

| Area | State | Where |
|---|---|---|
| DRM / launcher identity | **Works** — injected `FakeID(restrea1)` cave; `Using DRM: FakeID(restrea1)` in the log | [Login](Login) |
| Login handshake, session context, player entity | **Works** — `Handshaking → CheckingAuth → StartingAppServerSession → … → LoggedIn`; the branch-B `startSession` carries a `ZVER3` type cache and a 7-value `ModelEntity` | [Login](Login), [Protocol](Protocol), [Entities](Entities) |
| HOME menu | **Works** — `DevUser`, PLAY, STREAM SETUP, INVENTORY; the tutorial popup is suppressed by ini | [Login](Login), [Offline](Offline) |
| Offline modes | **Does not work** — the travel path and both maps are traced, but the map load stops before a playable world | [Offline](Offline) |
| Matchmaking replies | **Partial** — `getOpenServer` returns a typed `OSServer`; a server-sent join URL crashes the client after delivery, while native travel works | [Matchmaking](Matchmaking) |
| Client-hosted listen server | **Works** — binds UDP 7777 on `GameCon`, waits for a second player | [ListenHost](ListenHost) |
| Second client joins | **Works** — `Join succeeded: DevUser`, `Welcomed … BP_TagGameMode_C`, both peers end up with a pawn | [Joining](Joining) |
| Round phases on both peers | **Works** — `WaitingForPlayers → StartingRound → InRound → RoundEnding → AfterRound → flashSale`, repeating, replicated to the client | [ListenHost](ListenHost) |
| Player identity and contestants | **Works** — `playerIID` is populated, both contestants register, `hx:938` no longer fires | [PatchIndex](PatchIndex#contestants--scoring) |
| Scoring and round wins | **Does not work** — a round ends without a score or a recorded winner | [OpenProblems](OpenProblems) |
| MatchOver → awards | **Works** — the host reaches the awards UI without a fatal | [ListenHost](ListenHost) |
| Restart after a match | **Does not work** — the re-entry into `WaitingForPlayers` faults the host | [OpenProblems](OpenProblems) |
| Joined client frame rate | **Does not work** — the client stalls at the collector handshake; a bounded-wait patch gets through but it stays too slow to play | [GC](GC) |
| Host appserver session | **Absent** — the host never logs in, so entity lookups miss; only cosmetic effects are visible | [ListenHost](ListenHost) |
| Dedicated server | **Closed** — this build ships no server mode | [RuledOut](RuledOut) |
| Console / non-UI entry to a map | **Closed** — no `-ExecCmds`, no registered command, and cheats are a Haxe table keyed by strings with spaces | [RuledOut](RuledOut) |
| Streamote (party/wager/poll) backend | **Partial** — archived web only; the client's own legs are implemented generically | [Archives](Archives) |

## What is proven

- A patched client talks to `mock_appserver.py` and reaches the `LoggedIn` state and the HOME UI.
- A patched client hosts a listen world on 7777; a second client joins it with the stock UE travel
  path, and the host logs `Join succeeded: DevUser` while the client logs
  `Welcomed by server (Level: /Game/Maps/GameCon/GameCon_PersistentLevel, Game: BP_TagGameMode_C)`.
- Both peers hold a non-null pawn after the join, and the round phases replicate to the client.
- The host runs a complete Tag round and survives `MatchOver` into the awards UI.
- The entity, session and template shapes documented here were accepted by the client's own parser
  at least once; the acceptance criterion is the client's next error line, quoted on the relevant
  page.

## How to help

In the order that unblocks the most:

1. **Make round results reach the score.** Contestants are registered but a finished round records
   no winner. See [PatchIndex](PatchIndex#contestants--scoring).
2. **Stabilise the restart after a match.** The re-entry into `WaitingForPlayers` faults the host;
   the phase transition itself is correct, so the fault is in what follows it.
3. **Find the `processUrl` crash site.** The reply shape is correct and the client reaches
   `UJoinGame` case 0; the fault is synchronous in the reply call stack. See
   [Matchmaking](Matchmaking#the-join-link-crash).
4. **Make the offline map load work.** The travel path is known; the load stops before a world.
   See [Offline](Offline).
5. **Reduce the collector cost.** The joined client stalls at the hxcpp collector handshake; the
   bounded-wait patch trades the stall for a very low frame rate. See [GC](GC).
6. **Model the remaining PGS JSON** (`parties`, `wagers`, `polls`) only if a match server exists —
   the client tolerates the generic blob today.

## Page index

[Architecture](Architecture) · [Protocol](Protocol) · [Login](Login) · [Entities](Entities) ·
[Matchmaking](Matchmaking) · [ListenHost](ListenHost) · [Joining](Joining) · [GC](GC) ·
[Offline](Offline) · [Archives](Archives) · [Tooling](Tooling) · [PatchIndex](PatchIndex) ·
[OpenProblems](OpenProblems) · [RuledOut](RuledOut)

## Conventions

Tags: **[OBS]** read from an instruction, byte, string, log line or captured request; **[DER]**
derived from several observations; **[VER]** asserted mechanically by a script on a copy; **[INF]**
inference with a stated basis; **[UNK]** not established; **[NOT RUN]** designed and byte-verified
but never executed.

Addresses are virtual addresses in the shipped image (base `0x140000000`, SHA-256
`5b548cd1b6b0c803b043db467df8c8a4c03b3022a2edece97c07f782396c9a422`). File offsets use the
section deltas in [PatchIndex](PatchIndex#offset-rules): `.text` `file = VA − 0xC00`, `.rdata`
`file = VA − 0xE00`.

## Known gap

No captured `api.streamote.tv` traffic was available; every Streamote request/response shape is
reconstructed from archived JavaScript, not observed.
