# Joining

A second client joins a local listen host through UE's own travel path. The Haxe `connectToServer`
wrapper is only reachable from UI this build no longer exposes, so the working method is a
**native `ClientTravel` call** made from inside the process. This page records the ABI, the URL, the
timeouts, and what the logs look like when it works.

## Two ways in

| path | caller | state |
|---|---|---|
| Haxe `connectToServer` | quickmatch (`startQuickMatch`), join link (`UJoinGame`) | needs a UI entry or a `-RunURL=`; the quickmatch UI is unreachable ([Matchmaking](Matchmaking#why-the-play-button-is-not-enough)) |
| native `ClientTravel` | in-process call issued on the game thread | works |

The Haxe path builds `host:port?IsHost=false?TrackingSessionID=…?Source=…?PlayerSessionID=…
?Version=…` and calls `FUN_140bb97b0` (the `ClientTravel` wrapper). A hand-built URL that omits the
options is accepted by the engine but fails the HNS pre-login checks unless the missing fields are
supplied another way; the working recipe passes only `?Version=` and relies on the host's
`serverEnvironment=local` plus the host patch set
([ListenHost](ListenHost#the-working-host-patch-set)).

## Native travel ABI

Resolved statically, then confirmed in process:

```
FUN_14148FA60(pc, const FString& URL, ETravelType, bool bSeamless, const FGuid&)
```

- It reads `Num` at `URL+8`, copies `Num*2` bytes, builds a `{FString, type, seamless, FGuid}` block,
  and dispatches through `[pc->vtable + 0x1A8]` after `FindFunctionChecked(pc->Class,
  DAT_143C167C8)`.
- `FString` is 16 bytes: `{TCHAR* Data; int32 Num; int32 Max}`. **`Num` must include the terminating
  NUL.** With `Num = len` the client sent `HNS-release.2.7.31<garbage>` and `PreLogin` failed with
  `Result:Version`; with `Num = len+1`, `Max = len+1` the version matches. This one detail accounted
  for the first failed joins.

Getting a `PlayerController*` in process:

| entry | identity | note |
|---|---|---|
| `FUN_1417CC620(world)` | `UWorld::GetFirstPlayerController` | reads the list at `world+0x1A8`, count `world+0x1B0`; `TWeakObjectPtr::Get` = `FUN_1413D0530` |
| `FUN_1416FA590(ctx, idx)` | `UGameplayStatics::GetPlayerController` | resolves the world through `GEngine` (`0x143C2BAA0`), so a `UWorld*` is also accepted |
| `FUN_1408C8740` | Haxe `GetFirstPlayerController` binding | calls `FUN_1417CC620`, **not** `FUN_1416FA590` |

Two ABI mistakes cost attempts:

- `FUN_1415FF720` is a **UFunction thunk**, not `ExecuteConsoleCommand`. It reads an `FFrame` at
  `RDX` (`Node +0x18`, `Code +0x20`, `Locals +0x80`) and steps parameters with `FUN_1413DFB10`.
  Calling it as `(world, &FString, pc)` put an `FString*` where an `FFrame*` belongs and faulted at
  `0x3e90000037a`.
- The callable console entry is `FUN_141A49C20(ctx, const FString* Cmd, pc|NULL)`, which dispatches
  through `[vtable+0xB28]` and frees its output with `GMalloc` (`DAT_143BD8FA8`). Its UFunction name
  behind `DAT_143C167C8` is still unknown.

Threading: `IsInGameThread` occurs 0 times ASCII and UTF-16 in the image while `Assertion failed:`
ships four times, so no assert guards these paths. Reads are safe off-thread; travel mutates engine
state consumed by the game thread, so the call is made on the game thread from a one-shot
`PeekMessageW` message hook (the ordering is inferred from what the call mutates; no engine check
enforces it).

## The working call

```
url = "127.0.0.1:7777?Version=HNS-release.2.7.31"
# FString{ Data = utf16(url + "\0"), Num = len(url)+1, Max = len(url)+1 }
# ClientTravel(pc, &fs, 0 /*TRAVEL_Absolute*/, False, &zero_guid)
```

Observed result, two processes:

```
host:   Login request: /Game/Maps/Entry?Version=HNS-release.2.7.31?Name=DevUser
        Join request: /Game/Maps/Entry?Version=HNS-release.2.7.31?Name=DevUser?SplitscreenCount=1
        Join succeeded: DevUser
        PC: SeekPlayerController_1, Owner: SeekPlayerController_1
        464 channels

client: Welcomed by server (Level: /Game/Maps/GameCon/GameCon_PersistentLevel,
                             Game: BP_TagGameMode_C)
        GamePhaseManager Received phase: WaitingForPlayers
        GamePhaseManager.BeginPlay() currentPhaseName: WaitingForPlayers
```

The host's own player is `SeekPlayerController_1` because the boot login already created controller
0; the joiner's is `SeekPlayerController_0`.

## Net timeouts

Default UE 4.11 `ConnectionTimeout` / `InitialConnectTimeout` is 60 s. A map load can exceed that, so
load produced client-side `Very long time between ticks` warnings up to 5.96 s and a host-side
`UNetConnection::Tick: Connection TIMED OUT` at exactly 60.00 s; the first two-client run dropped
there. Set both sections in both processes:

```
[/Script/OnlineSubsystemUtils.IpNetDriver]
ConnectionTimeout=600
InitialConnectTimeout=600
[/Script/Engine.NetDriver]
ConnectionTimeout=600
InitialConnectTimeout=600
```

With those, the join survived >2 minutes and the host logged `Join succeeded: DevUser` with no
`TIMED OUT`.

This is a performance problem, not a protocol one: the same run also showed a 6.5 s tick stall
during map load. The 600 s values buy time; they do not make the client fast.

## Pre-login checks the joiner must pass

In order, from `onPreLogin` and `onPlayerLogin`:

1. `Version` equality (`?Version=HNS-release.2.7.31`).
2. `PlayerSessionID` non-empty, or `serverEnvironment == "local"` **and** not PIE — otherwise
   `Result:AuthError: No game session ID was provided`.
3. The controller's `PlayerState` must be an `SLPlayerState` (`"Invalid PlayerState for controller"`).
4. Name dedupe: a name collision rewrites the new player to `"<name> (<n>)"`; a token collision
   returns `"… is already in the match!"`.
5. Variant bookkeeping: `NoHost` + host → `"Requesting host for a nohost server"`; a second host →
   `"There is already a host on the server!"`; a non-host with no logged-in player →
   `"The host has left"`.
6. Token gate: `SLPlayerState+0x50/+0x58` non-empty, else
   `Result:UnknownError: No token specified for controller`. The token becomes the
   `loggedInPlayers` map key.

The working recipe supplies `?PlayerSessionID=` on both sides for the host/joiner pair and patches
the pre-login "no session id" and "no host" branches (H7/H8). The host's `m_registered` must be
truthy or the joiner is rejected at gate 1 with "Server is initializing" (H9).

## What the joiner then does

1. Loads `GameCon`, receives `Welcomed by server` and the phase packet.
2. Logs `SLGameState.hx:405: Game Session ID is null` — a local Haxe field
   (`sl.config.SLLocalPlayer+0x78`) with no replication and no writer. **Diagnostic only**; no
   control flow depends on it ([ListenHost](ListenHost#phase-lifecycle)).
3. Enters `GamePhaseManager.BeginPlay` and, on an unpatched client, **stops there
   permanently**: no ticks, no 10 s Twitch checks, process alive, host connection held until the
   600 s timeout ([GC](GC)).
4. With the bounded-wait GC patch ([GC](GC)) it keeps running: `PC: SeekPlayerController_0` stays
   valid and the phase stays `WaitingForPlayers`. Frames in that VM take seconds, so network ticks
   arrive far apart.

The freeze is not in the network layer or the map: a `-nullrhi` joiner reaches the same point and
stops identically.

## Failure modes seen

| Symptom | Cause |
|---|---|
| `PreLogin` → `Result:Version`, client sent `HNS-release.2.7.31<garbage>` | `FString.Num = len` instead of `len+1` |
| `Server is initializing` on the joiner | `m_registered` inverted flag at `0x1407ba713` (H9 missing) |
| `No host is currently on the server.` | host `PlayerState+0x385` (`isHost`) not visible, or H8 missing |
| `No token specified for controller` | no `?PlayerSessionID=` |
| `Connection TIMED OUT` at 60 s | default net timeouts |
| Client alive but frozen after `BeginPlay` | hxcpp GC stop-the-world wait; see [GC](GC) |
| A launch appears to do nothing | a stale process still holds UDP 7777 |

## Reproducing a clean cycle

1. End every `Streamline*` process; confirm no UDP 7777 listener.
2. Start the patched host with the listen ini; wait for the bind line in its own log.
3. Start the client with the join ini; wait for HOME.
4. Issue `ClientTravel` inside the client with `Num = len+1`.
5. Watch the host log for `Join request` / `Join succeeded` and the client log for `Welcomed`.
6. Stop at the first verdict; do not poll after a fixed sleep.

## Verified joined match

Host = the full host patch set through S2+M2 plus the ≥2-player predicate (W1,
[ListenHost](ListenHost#waiting-for-a-second-player)); client = the bounded-wait GC patch at
3000 ms. The travel call is issued on the game thread and the injector detaches after the call; an
earlier variant that detached inside the message callback faulted.

Host:

```
22:25:59 gotoPhase(WaitingForPlayers) / Starting match 9F314DFE40A568AC2A0592AA64F66EBD
22:29:10 LogNet: Join succeeded: DevUser
22:29:10 gotoPhase(StartingRound)
22:29:16 gotoPhase(InRound)      22:29:16 gotoPhase(RoundEnding)
22:29:21 gotoPhase(AfterRound)   22:29:31 gotoPhase(EnteringFlashSale)
22:29:31 gotoPhase(flashSale)    22:29:31 gotoPhase(StartingRound)
22:29:37 gotoPhase(InRound)      22:29:37 gotoPhase(RoundEnding)
22:29:42 gotoPhase(AfterRound)
```

Client:

```
22:29:03 LogNet: Welcomed by server (Level: /Game/Maps/GameCon/GameCon_PersistentLevel,
         Game: /Game/Blueprints/Modes/BP_TagGameMode.BP_TagGameMode_C)
22:29:16 Received phase: InRound        Transition StartingRound -> InRound
22:29:17 Received phase: RoundEnding
22:29:21 Received phase: AfterRound
22:29:32 Received phase: StartingRound  Transition AfterRound -> StartingRound
22:29:40 Received phase: RoundEnding
22:29:43 Received phase: AfterRound
```

The client connection line names `SeekPlayerController_0`, so the joiner has a player controller.
No `Fatal` occurs on either side. Network ticks on the client arrive 6–7 s apart in that VM, but
phase messages still arrive.

First host error of the joined state, once per round transition:

```
DedicatedServerManager.hx:938: Player Player () was not on the contestants list!
DedicatedServerManager.hx:938: Player DevUser () was not on the contestants list!
```

The identity cave C4/C5 removes this; see [PatchIndex](PatchIndex#contestants--scoring) and
[ListenHost](ListenHost#the-working-host-patch-set).

Related: [ListenHost](ListenHost) · [GC](GC) · [Matchmaking](Matchmaking) · [OpenProblems](OpenProblems)
