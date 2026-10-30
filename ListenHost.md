# ListenHost

The shipped build never ran a listen server. A client-hosted world is rejected by one explicit
variant check in `SLGameMode.StartPlay`, then by a chain of session and registration gates. This
page covers the working host: the patches with their offsets, the configuration, the resulting phase
lifecycle, and the crashes that were removed.

## The StartPlay gate

`SLGameMode.StartPlay` is `FUN_1407b21e0` (`0x1407b21e0`–`0x1407b3052`). Variant resolution:

```
?variant=nohost → NoHost   (tag 1, DAT_143bc7180)
?variant=solo   → Solo     (tag 2, DAT_143bc7188)
otherwise       → the game-mode getter (Hosted = 0)
```

`Solo` compares the net mode against `NM_Standalone` (`0x1407b2665`); every other tag compares
against `NM_DedicatedServer` (`0x1407b2a0d`). The compare helper returns 0 on equality
(`0x1407b2a29` → `0x14107fe90`), so `je 0x1407b2d98` at `0x1407b2a30` is the **success** path. A
listen world is `NM_ListenServer`, so `al = 1`, the `je` is not taken, and the "requires
DedicatedServer NetMode" builder at `0x1407b2a36`–`0x1407b2d92` runs.

The resulting `Fatal` is a *log*, not a throw: the literal `"Fatal"` (`0x142e3cf90`) is upper-cased
by `FUN_140541f20` (`toupper`), matched against `"FATAL"` (`0x142ec8da8`), and routed to
`FUN_14135c3e0(L"Fatal error:", …)`. Whether that terminal handler exits in this Shipping build was
never executed; the patch makes the success branch explicit either way.

| id | VA | file | original | patch | effect |
|---|---|---|---|---|---|
| **H1** | `0x1407b2a2e` | `0x7b1e2e` | `84 c0` (`test al,al`) | `31 c0` (`xor eax,eax`) | `je` becomes unconditional; `eax` is dead at `0x1407b2d98` |

With H1 plus a listen config, the engine does what it is told:

```
Browse: /Game/Maps/GameCon/GameCon_PersistentLevel?Name=Player?game=Tag?listen
GameNetDriver IpNetDriver_0 IpNetDriver listening on port 7777
```

`switchServerMap` (`FUN_1407aec30`) is **not** dedicated-only: both its branches invoke the same
travel closure (`FUN_1408c9890` → `UWorld::ServerTravel`). That matters because it is the host's only
map-travel path, and it strips `IsHost`/`PlayerSessionID` from the destination URL (see H11).

## Host bootstrap: why it fails before it spawns

`UGameEngine::LoadMap` (`FUN_141a05360`) calls the local player's `SpawnPlayActor` vtable entry at
`0x141a06aa8` (`CALL [RDI+0x200]`). A false return selects the Fatal at `0x141a06b1b`
(`"Couldn't spawn player: %s"`, line 9830); the message body is the static empty `FString` at
`0x142cea8b0`, which is why the log shows an empty error.

`ULocalPlayer::SpawnPlayActor` (`FUN_1419bff10`) assigns `FUN_1419c0270`'s return to
`ULocalPlayer+0x30` (the `PlayerController`) and returns `param_1[6] != 0`. `FUN_1419c0270` gets the
controller from the GameMode `Login` entry at `+0x6e8`. Two independent things null it:

1. **`AGameMode::Login` discards it.** The HNS path spawns the controller, then a stage-3 hook error
   takes `JG 0x1417007b9` (`xor eax,eax; jmp epilogue`), so `Login` returns null. The controller is
   spawned and thrown away.
2. **`onPlayerLogin` kicks the player.** `DedicatedServerManager.onPlayerLogin` (`FUN_140b83030`)
   checks `record+0x30` (`isHost`); when it is 0 and `loggedInPlayers` has no entry, it takes
   `"The host has left"` (`0x142f2d4c8`, loaded at `0x140b83459`). The observed
   `onPlayerLogout unregistered player: Player` is cleanup after that failed login, not an earlier
   event.

`isHost` has one real writer: `FUN_140d43140` reads the `IsHost` login option (`0x142eaa2f0`, read
at `0x140d43178`) and stores it at `+0x30` (`0x140d431a5`, `88 43 30`). The other writer,
`0x140b83429`–`0x140b8342f`, is gated on `UWorld::IsPlayInEditor` and is **dead** in a non-PIE build.
`GetGameLoginOptions: {}` is `SLLocalPlayer.extraLoginOptions` (`+0xa0`), a different map: the boot
URL is the only channel that reaches the login options on a direct listen boot.

## The working host patch set

All rows re-read from the PE; `.text` file = VA − `0xC00`. Recompute the PE checksum after any edit
([Login](Login#the-pe-checksum)). The H rows are repeated in [PatchIndex](PatchIndex#host-bootstrap);
the W/R rows are under [Match start](PatchIndex#match-start) and the C rows under
[Contestants](PatchIndex#contestants--scoring).

| id | purpose | VA | file | original | patch | status |
|---|---|---|---|---|---|---|
| **H1** | `StartPlay` accepts `Hosted` off-dedicated | `0x1407b2a2e` | `0x7b1e2e` | `84 c0` | `31 c0` | applied |
| **H2** | `Login` retention — return the controller it spawned | `0x141700822` | `0x16ffc22` | `7f 95` | `90 90` | applied |
| **H3** | skip `LoggedInPlayer.startLogin` (no appserver load) | `0x140d48650` | `0xd47a50` | `40` | `c3` | applied |
| **H4** | NOP the inner `loadPlayerFromAppServer` call (only if H3 is reverted) | `0x140d487a4` | `0xd47ba4` | `e8 c7 e8 ff ff` | `90`×5 | applied in earlier compositions |
| **H5** | skip the empty-IID kick branch in `SetPlayerDefaults` | `0x1407b0ee3` | `0x7b02e3` | `84 c0` | `31 c0` | applied |
| **H6** | ret `activateServer` — cut the registration completion | `0x140b7e4f0` | `0xb7d8f0` | `48 89 5c 24 10` | `c3` | applied |
| **H7** | `PreLogin` skips "No game session ID was provided" | `0x1407bb52d` | `0x7ba92d` | `84 c0 0f 84 28 03 00 00` | `31 c0` | applied |
| **H8** | `PreLogin` skips `NoHost` "No host is currently on the server." | `0x1407bbdc9` | `0x7bb1c9` | `84 c0 0f 84 28 03 00 00` | `31 c0` | applied |
| **H9** | force `m_registered` (the "Server is initializing" gate) | `0x1407ba713` | `0x7b9b13` | `0f 94 c3` | `30 db 90` | applied |
| **H10** | (alternative to H6) skip `registerServer` entirely | `0x1407b2daf` | `0x7b21af` | `84 c0` | `0c 01` | refuted for two clients |
| **H11** | never travel from the host login (`Level` present) | `0x140b834fa` | `0xb828fa` | `e8 31 b7 c2 ff` | `90`×5 | proposed |
| **H12** | semantic `isHost` for every login (host-only, broad) | `0x140d431a0` | `0xd425a0` | `e8 cb 8e b5 ff` | `b0 01 90 90 90` | host-only; not with a joiner |
| **H13** | disable the 900 s inactivity kick | `0x140cc61c0` | `0xcc55c0` | `40 55 41 56` | `c3` | applied |
| **H14** | extend the phase timer instead (900 → 86400) | `0x140739aa6` | `0x738ea7` | `84 03 00 00` | `80 51 01 00` | proposed |

| id | purpose | VA | file | original | patch | status |
|---|---|---|---|---|---|---|
| **W1** | `checkAllPlayersLoaded` ≡ `playerArray.length >= 2` (waits for a joiner) | `0x1407b73c8` | `0x7b67c8` | 24 bytes, see [below](#waiting-for-a-second-player) | in-place rewrite | applied |
| **R1** | `canRestartPlayer` drops only the appserver-data branch | `0x1407d5833` | `0x7d4c33` | `75 14` | `90 90` | applied |
| **C1** | rebuild the contestants map at `StartingRound` | `0x140b80e9b` (disp `0x140b80e9e`) | `0xb8029e` | `26 51 04 03` | `56 51 04 03` | applied |
| **C4** | identity cave: `playerIID` from `playerSessionID`, name fallback | `0x140d46e30` | `0xd46a35` | `48 89 5c 24 10` | `E9 2B 1D D7 02` + 125-byte stub at `0x143ab8b60` | applied |
| **C5** | joiner: length test instead of pointer test in that stub | `0x143ab8d79`, `0x143ab8d85` | `0x3ab7d79`, `0x3ab7d85` | `4D 85 C9` | `85 C0 90` | applied |

A working composition is H1, H2, H3, H5, H6, H7, H8, H9, H13, S2, M2, W1, R1, C1, C4, C5.

Note on H9: the VA is sometimes printed as `0x140ba713`; that is a typo. The byte-verified site is
`0x1407ba713` (`cmp byte [manager+8],0` / `sete bl`, then `bl==1` means *not registered*), file
`0x7b9b13`.

Interactions that decide which rows to keep:

- **H10 vs H6.** H10 leaves `m_registered = 0`, so a joiner gets `PreLogin:Initializing` / "Server
  is initializing". H6 keeps registration state and still cuts the `getOurURL`/`checkVersion` chain
  that produced the registration fatal. **Use H6, not H10, for a two-client test.**
- **H12 is host-only.** It sets `isHost=1` for every login, so the joiner also becomes a host and
  `onPreLogin` rejects with `"There is already a host on the server"`. Use the `?IsHost=true` URL
  option instead.
- **H11 only matters if `Level` is present.** `onPlayerLogin` calls `switchServerMap` when
  `record+0x38` (Level) is non-empty (`0x140b834fa`), and the travel URL carries no
  `IsHost`/`PlayerSessionID`, which re-enters the "host has left" path.
- **H2 is not semantic.** It makes `SpawnPlayActor` return success; later Haxe code may still
  self-kick or fail its first data read.
- **H3 is global.** Both host and joiner skip `startLogin`, so neither sets `LoggedInPlayer+8` and
  both take the `"finishLogin for player "` continuation. That is what makes a null-identity join
  possible at all.

Configuration (not code):

```
[/Script/EngineSettings.GameMapsSettings]
GameDefaultMap=/Game/Maps/GameCon/GameCon_PersistentLevel
LocalMapOptions=?game=Tag?listen?IsHost=true?PlayerSessionID=host-1

[/Script/OnlineSubsystemUtils.IpNetDriver]
ConnectionTimeout=600
InitialConnectTimeout=600

[/Script/Engine.NetDriver]
ConnectionTimeout=600
InitialConnectTimeout=600
```

The `?IsHost=true` option must survive into the login options object. One captured browse line had
only `?game=Tag?listen`, so that run did not carry it; whether the ini or the parser dropped it is
unresolved. The observed host request later shows
`Login request: /Game/Maps/Entry?Version=HNS-release.2.7.31?Name=DevUser`, i.e. the engine built its
own URL and the option list came from somewhere other than the browse line.

## Compositions that were run

Each row is the previous row plus the listed patches. Set composition matters because several rows
are only safe in a host-only run.

| composition | result |
|---|---|
| H1, H2, H3, H5–H9 (base host set) | listen world binds UDP 7777 on `GameCon`; the 900 s inactivity kick still ends the phase |
| + H13 | `onTimeout` returns immediately; the phase idles in `WaitingForPlayers` |
| + P3 | the phase predicate is forced, so the match starts without a joiner |
| + P5 | full lifecycle `WaitingForPlayers → StartingRound → InRound → RoundEnding → MatchOver` |
| + M1 | still fatal at `MatchOver` |
| + S2 + M2 | survives `MatchOver`, parks at the awards screen |
| + W1, R1, C1, C4, C5, with a joined client | multiple rounds with phase replication, no fatal on either side ([Joining](Joining)) |

`?game=Tag?listen` selects the mode.

## PreLogin gates (joiner side)

`SLGameMode.onPreLogin` (`FUN_1407ba520`) returns `""` to accept or a tag string. Ordered:

| # | condition | tag / message |
|---:|---|---|
| 1 | `!IsPlayInEditor() && gameMode+8 == 0` | `PreLogin:Initializing` |
| 2 | `dsm.isRestarting()` | `PreLogin:Restarting` |
| 3 | `options.Version != buildVersion` | `Result:Version` + build mismatch |
| 4 | empty `PlayerSessionID` **and** `serverEnvironment != "local"` **and** not PIE | `Result:AuthError` + "No game session ID was provided" |
| 5a | `Hosted`, not host, no host player | `PreLogin:NoHost` + "No host is currently on the server." |
| 5b | `Hosted`, party id mismatch | `PreLogin:NotInParty` |
| 5c | `Hosted`, `IsHost=true` and a host exists | `PreLogin:ExistingHost` + host name |
| 5d | `Hosted`, players ≥ max (default 16) | `PreLogin:GameFull` |
| 6a | `NoHost`, `IsHost=true` | `PreLogin:HostInNoHostGame` |
| 6b | `NoHost`, no host player | `PreLogin:Initializing` + "Server is initializing" |
| 6c | `NoHost`, started and no late join | `PreLogin:GameInProgress` |

Returning `""` does not admit the client. `FUN_1407b9c00` then reads `?PlayerSessionID=`, calls the
GameLift `playerConnected` log, and calls `DedicatedServerManager.onPlayerLogin`. Its gate 5 is the
hard one: `initializePlayerState` (`FUN_140d46e30`) copies `record+0xb8/+0xc0` into
`SLPlayerState+0x50/+0x58`, and `FUN_140b7f0a0` returns
`Result:UnknownError: No token specified for controller` (`0x142f2d880`) when that is empty. The
token also becomes the `loggedInPlayers` map key (`FUN_140b837ca`). **Supply `?PlayerSessionID=`;
do not patch the token gate** — an empty token makes both players register under the empty key and
the second login overwrites the first.

`serverEnvironment == "local"` is the mock appserver's default and is what makes gate 4 pass on the
host.

## Phase lifecycle

`SeekGameMode`'s advance path is `0x1407192b0` (`SeekGameMode.hx:170`), reached from the phase
manager tick. It has five gates:

| gate | test | state on a listen host |
|---:|---|---|
| 1 | `0x1407b3060` (phase clock tick); **result never tested** (`0x1407192c7`) | cannot block; returns immediately on Hosted |
| 2 | `(*(native+0x3f0))+0x330 == "WaitingForPlayers"` | passes; the host wrote that name through `gotoPhase` |
| 3 | `call 0x1407b7320` at `0x140719323` (`checkAllPlayersLoaded`) | vacuous on an empty player array (returns true) but forced anyway |
| 4 | — | not a gate |
| 5a | `*(native+0x3e0) == 2` (Solo) | false (Hosted) |
| 5b | the `+0x230` vtable entry points at `0x14071fa90` → `world.IsPlayInEditor` → `*(byte*)(world+0x880) == 3` | **false on a standalone host**, and it returns with **no log line** |

Gate 5b is the silent killer. Two length-neutral patches open the path:

| id | VA | file | original | patch | effect |
|---|---|---|---|---|---|
| **P3** | `0x1407b7320` | `0x7b6720` | `40 53 55 56` | `b0 01 c3 90` | `checkAllPlayersLoaded` ≡ true |
| **P5** | `0x140719440` | `0x718840` | `74 1b` | `90 90` | gate 5b can never reject; falls through to `gotoPhase("StartingRound")` at `0x140719458` |
| P5b | `0x14071fa90` | `0x71ee90` | `48 83 ec 38` | `b0 01 c3 90` | the `+0x230` entry ≡ true (semantic, but that entry appears in four vtables) |

Prefer P5 over P5b: P5 is scoped to the one call site; P5b changes every dispatch through that entry
(`0x142e40128`, `0x142e86450`, `0x142e8a798`, `0x142e987c8`).

Why an earlier "gate 3 never passed" inference was wrong: the log line
`Calling players loaded callback` sits inside `if (*(this+0x28) != 0)` (`cmpq $0x0,0x28(%rdi)` at
`0x140719330`, `je 0x14071940a`). With no callback registered the line is skipped even when every
gate passes, so its absence proves nothing. Gate 1 cannot block either — `0x1407192c7` calls the
clock but discards the result.

Observed with P3+P5 (host, no client):

```
21:17:57 gotoPhase(WaitingForPlayers) / Starting match BBA4…
21:17:58 gotoPhase(StartingRound)     / Starting round 0 for match BBA4…
21:18:04 gotoPhase(InRound)
21:18:04 gotoPhase(RoundEnding)
21:18:09 gotoPhase(MatchOver)
21:18:09 AppServerManager.hx:49 Initializing … -> unnamed Fatal
```

The round lasts ~11 s. Because P3 is unconditional, the host does not wait for a joiner; by the time
a freshly launched client reaches HOME and travels, the round is over.

## The MatchOver fatal

Chain, all bytes from the shipped image:

```
gotoPhase(MatchOver) → phase event on 0x143bc53d0 (vtable +0xe8)
  MatchOverPhase.onStartPhase 0x140cbf340        "sending match rewards to clients" (MatchOverPhase.hx:48)
    sets m_timeLimitReached at 0xcbfda5
  completion routine 0x140cbfde0 → call *0x280 at 0x140cc0172
  SeekGameMode table 0x142e8a568, entry +0x280 = 0x14071f010 (giveEndOfMatchRewards)
    0x14071f5a5  call 0x1407aa180 (getAppServerManager)
                → FUN_14056e100 initialize (hx:49 log)
    0x14071f5b9  mov 0x28(%rcx),%rcx   ; XIAppServerPrivate — NULL on a listen host
    0x14071f5bd  call 0x1408f29e0
                 mov 0x8(%rcx),%r14    ; read of VA 0x8 → AV → unnamed "Fatal error!"
```

`FUN_14056e100` stores `manager+0x28` only inside `if (param_3)`, and `param_3` is
`netmode == dedicated`, which is false for `NM_ListenServer`. The private proxy never exists on a
host, so the request is never built and a mock reply cannot help.

| id | VA | file | original | patch | effect |
|---|---|---|---|---|---|
| **M1** | `0x14071f5b9` | `0x71e9b9` | `48 8b 49 28` | `48 8b 49 20` (operand byte at `0x71e9bc`) | rewards report uses the public proxy that exists |
| **M2** | `0x140cc01be` | `0xcbf5be` | `0f 84 d9 05 00 00` | `90`×6 | drop the `rewardsComplete` early-exit in the MatchOver tick |
| **S1** | `0x14071f5a5` | `0x71e9a5` | `e8 d6 ab 08 00` | `e9 18 00 00 00` | skip `getAppServerManager` + the proxy call |
| **S2** | `0x140cc0172` | `0xcbf572` | `ff 90 80 02 00 00` | `90`×6 | skip the whole `giveEndOfMatchRewards` call |

Measurements:

- **M1 alone does not work.** The public proxy at `+0x20` is also unusable here (or the receiver null
  test fails earlier); the same fatal appears.
- **S1/S2 alone are not enough.** They leave the flag M2 tests at 0, and the phase can never leave
  `MatchOver`. With M2 the phase completes.
- **Flag labels.** `MatchOverPhase`'s own `__GetField`/`__SetField` tables show `+0x30` =
  `rewardsComplete` and `+0x31` = `m_timeLimitReached`, the reverse of the earlier naming. S2 kills
  the `m_timeLimitReached` writer and M2 hides exactly that test, so the remaining gate is
  `rewardsComplete` at `0x140cc01c8`.
- **S2 + M2 works.** Host log after M2:

```
MatchOver → Showing Awards UI → AppServerManager Initializing …
```

and the process stays alive 35 s after MatchOver with no Fatal (the `AppServerManager Initializing`
line still appears — only the crash is gone). It parks at the awards screen; there is no return to
`WaitingForPlayers`.

A phase-loop patch is a code cave, not a byte edit, and the natural completion is a server shutdown
(`0x140b96e00` `shutdownServer` `"The host left"`, or `0x1407bd890` `NoHostComplete`).

## Inactivity kick

`WaitingForPlayersPhase` is constructed with a duration from `SLGameMode+0x3A4`; `SLGameMode.__new`
(`FUN_140739a80`) writes `900` at `0x140739aa6` (`BA 84 03 00 00`). On timeout,
`onTimeout` `0x140cc61c0` (vtable entry `+0x108`, `.rdata 0x142f67b60`) only does:

```
if (mgr.getHostPlayer() != null)
    Warning: WaitingForPlayersPhase.hx:114: Kicking host due to inactivity.
    AGameSession::KickPlayer(hostPC, "KickReason:Inactivity")
```

No input, RPC or connection test is involved. A join does not reset the timer: `timeRemaining` has
one writer (`startPhase`, once per `gotoPhase`). Host logs show the kick at phase start +902 s with
a join at +96 s, and +900.6 s without one. H13 (`ret`) leaves the phase idling in
`WaitingForPlayers`; H14 extends it.

## Waiting for a second player

By default the phase predicate starts the match immediately once forced. To make the host wait for
a joiner, the predicate (`FUN_1407b7320`) can be rewritten to `return playerArray.length >= 2`
without the IID loop:

- file `0x7b67c8`, original 24 bytes
  `85 c0 0f 8e 10 01 00 00 48 8b 5c 24 78 48 8b 7c 24 78 66 0f 1f 44 00 00`
  -> `83 f8 02 0f 8c 25 01 00 00 e9 0a 01 00 00` + 10 × `90`
  (`cmp eax,2; jl 0x1407b74f6; jmp 0x1407b74e0`).
- no cave or section-header edit; do not apply the P3 entry force at the same time.

Observed: a standalone host logs `gotoPhase(WaitingForPlayers)` / `Starting match <guid>` and stays
there instead of advancing to `StartingRound`. The joined two-player run that uses it is in
[Joining](Joining#verified-joined-match).

## The host has no appserver session

The working host patch set short-circuits the login state machine, so the listen process boots
straight into `GameCon?listen?IsHost=true&PlayerSessionID=host-1` without a handshake. Its own log
contains no `Handshaking`, no `LoggedIn`, and no `startSession`, and the mock appserver never sees a
request from it.

Consequences:

- the process-wide `SessionDataStore` is empty, so `SLGameMode.SetPlayerDefaults` cannot fetch a
  player entity (`SLGameMode.hx:558 … not in the datastore`), and mock-side entity payloads cannot
  reach the host;
- contestant registration still works, because it is built from `LoggedInPlayer`, not the datastore
  ([PatchIndex](PatchIndex#contestants--scoring)).

Related: [Joining](Joining) · [GC](GC) · [Login](Login) · [Matchmaking](Matchmaking) ·
[PatchIndex](PatchIndex)
