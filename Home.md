# Restreamed — Streamline revival

Streamline (Proletariat, 2016) is a 16-player arena shooter published on Steam (appid 252850,
depot 252852, buildid 1705176, last touched 2017-03-20). Its servers were switched off on
2018-04-26; the client is a monolithic UE 4.11.2 x64 build with its game logic compiled from Haxe
through hxcpp. This project reconstructs the backend it expects — the HTTP appserver, the entity
data model, the matchmaking replies — and documents the client patches needed to run a host and a
joining client locally.

Nothing here ships game files or decompiled code. The lab keeps the game, the Ghidra project and
the runtime logs outside the published tree; published artifacts are `mock_appserver.py`,
`tools/*.py` and `tests/*.py`.

## Status

| Area | State | Where |
|---|---|---|
| DRM / launcher identity | **Works** — injected `FakeID(restrea1)` cave; `Using DRM: FakeID(restrea1)` in the log | [Login](Login) |
| Appserver handshake + login state machine | **Works** — `Handshaking → CheckingAuth → StartingAppServerSession → … → LoggedIn` | [Login](Login) |
| Session context + player entity (branch B) | **Works** — `startSession` carries a `ZVER3` type cache and a 7-value `ModelEntity` | [Protocol](Protocol), [Entities](Entities) |
| HOME menu | **Works** — `DevUser`, PLAY, STREAM SETUP, INVENTORY; tutorial popup suppressed by ini | [Login](Login), [Offline](Offline) |
| Offline map entry | **Partial** — the travel path and both maps are traced; the load itself has never been run. `-GameUserSettingsINI` + `PlayedTutorial=True` suppresses the WELCOME panel, `False` restores it | [Offline](Offline) |
| Matchmaking reply shapes (`getOpenServer`, `processUrl`) | **Partial** — `getOpenServer` returns a typed `OSServer`; `processUrl` returns `UJoinGame` but the client dies after delivering it | [Matchmaking](Matchmaking) |
| Client-hosted listen server | **Works** — binds UDP 7777 on `GameCon` after one 2-byte `StartPlay` patch | [ListenHost](ListenHost) |
| Second client joins | **Works** — native `ClientTravel`, `Join succeeded: DevUser`, `Welcomed … BP_TagGameMode_C` | [Joining](Joining) |
| Joined client keeps running | **Partial** — only with the F3 GC patch (3000 ms); ~0.16 fps | [GC](GC) |
| Match lifecycle | **Works** — `WaitingForPlayers → StartingRound → InRound → RoundEnding → AfterRound → flashSale → StartingRound`, repeating | [ListenHost](ListenHost) |
| MatchOver → awards | **Works** with S2+M2; the host parks at the awards screen, no fatal | [ListenHost](ListenHost) |
| Post-match loop | **Partial** — the cave re-enters `WaitingForPlayers`, then faults ~1.6 s later | [OpenProblems](OpenProblems) |
| Match that waits for a second player | **Works** — variant-B predicate (`0x7b67c8`) holds `WaitingForPlayers` until a second `SeekPlayerState` exists | [ListenHost](ListenHost) |
| Joined two-client match | **Works** — host + F3 client run multiple rounds with phase replication; no fatal on either side | [Joining](Joining) |
| Player identity in a match | **Works** — cave populates `playerIID`; keys are `host-1` and `DevUser` | [OpenProblems](OpenProblems) |
| Score / round win registration | **Works** — both contestants register; `hx:938` no longer fires | [OpenProblems](OpenProblems) |
| Pawn spawn in a match | **Blocked** — the host has no appserver login, so its datastore is empty and `SLGameMode.hx:558 … not in the datastore` precedes any spawn | [OpenProblems](OpenProblems) |
| Playable frame rate | **Blocked** — hxcpp Immix stop-the-world handshake costs 3 s per collection under x86 translation | [GC](GC) |
| Dedicated server | **Blocked/closed** — this build ships no server mode | [RuledOut](RuledOut) |
| Console / non-UI entry to a map | **Blocked** — no `-ExecCmds`, no registered command, cheats are a Haxe table keyed by strings with spaces | [RuledOut](RuledOut) |
| Streamote (party/wager/poll) backend | **Partial** — archived web only; the client's own legs are implemented generically | [Archives](Archives) |

## What is actually proven

Observations, not plans:

- A patched client talks to `mock_appserver.py` and reaches a live `LoggedIn` player with a rendered
  HOME screen. Current mock configuration is recorded in [Login](Login#working-configuration).
- A patched client hosts a listen world on 7777; a second client joins it with the stock UE travel
  path, and the host logs `Join succeeded: DevUser` while the client logs
  `Welcomed by server (Level: /Game/Maps/GameCon/GameCon_PersistentLevel, Game: BP_TagGameMode_C)`.
- The host runs a complete Tag round and survives `MatchOver` into the awards UI.
- Every entity, session and template shape in this wiki was accepted by the client's own parser at
  least once; the acceptance criterion is the client's next error message, quoted on the relevant
  page.

## How to help

Useful work, in the order it unblocks things:

1. **Make collections rare or the handshake cheap.** The GC stall is the frame-rate limiter and
   gates every timing-sensitive test. Byte-verified but unrun: patch A (fixed heap threshold) and
   patch D (drop the second collection). See [GC](GC#levers-that-remain-unrun).
2. **Give the round a two-player predicate.** P3 forces `checkAllPlayersLoaded` true, which starts
   the round immediately. A predicate that requires a second `SeekPlayerState` is designed but not
   built. See [OpenProblems](OpenProblems#1-the-round-does-not-wait-for-a-second-player).
3. **Find the `processUrl` crash site.** The reply shape is correct and the client reaches
   `UJoinGame` case 0; the fault is synchronous in the reply call stack. See
   [Matchmaking](Matchmaking#the-join-link-crash).
4. **Re-run the offline map probe.** It is a one-click test that has never been executed; the
   authority and the click method are the only gaps. See [Offline](Offline#the-unrun-probe).
5. **Model the remaining PGS JSON** (`parties`, `wagers`, `polls`) only if a match server exists —
   the client tolerates the generic blob today.

## Page index

[Architecture](Architecture) · [Protocol](Protocol) · [Login](Login) · [Entities](Entities) ·
[Matchmaking](Matchmaking) · [ListenHost](ListenHost) · [Joining](Joining) · [GC](GC) ·
[Offline](Offline) · [Archives](Archives) · [Tooling](Tooling) · [PatchIndex](PatchIndex) ·
[OpenProblems](OpenProblems) · [RuledOut](RuledOut)

## Conventions used in this wiki

Tags follow the lab's: **[OBS]** read from an instruction, byte, string, log line or captured
request; **[DER]** derived from several observations; **[VER]** asserted mechanically by a script
on a copy; **[INF]** inference with a stated basis; **[UNK]** not established; **[NOT RUN]** designed
and byte-verified but never executed.

Addresses are virtual addresses in the shipped image (base `0x140000000`, SHA-256
`5b548cd1b6b0c803b043db467df8c8a4c03b3022a2edece97c07f782396c9a422`; the Ghidra project was
imported from a copy with md5 `a556961774a5fd7173e2162ebfe429a5`). File offsets use the section
deltas in [PatchIndex](PatchIndex#offset-rules): `.text` `file = VA − 0xC00`, `.rdata`
`file = VA − 0xE00`.

## Source gaps

- `runtime/WAIT_FOR_TWO.md` is cited by `LAB_BACKLOG.md` and does not exist on disk. The two-player
  predicate is therefore documented here only from the backlog summary and
  `PHASE_ADVANCE_GATES.md` §8.
- Several rounds collided on numbers (979, 982, 985, 986, 1014, 1020, 1021, 1022, 1034). Offline-path
  rounds keep a suffix; this wiki cites round numbers only where the content is unambiguous.
- No `api.streamote.tv` capture exists anywhere; every Streamote request/response shape is
  reconstructed from archived JavaScript, not observed.
