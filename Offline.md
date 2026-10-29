# Offline

Practice, challenge and tutorial are local: they call `ClientTravel` at a map path with
`?variant=solo`, do not contact the appserver, and do not need a game server. What blocks them is
UI, not data — the shipped menu has no working entry, and the one entry that exists is gated by a
persisted boolean and is one-shot.

## The travel path

```
HomeMenu → WELCOME modal button → onTutorial/onChallenge
  → connectToServer(mapPath, "solo", cb)          FUN_1407a9b40
      kind == "solo" → SLHelpers.delay(1.0, …)    FUN_1407d18e0
  → closure: buildConnectionURL(gi, mapPath, "solo")
             trace("connectToServer " + fullUrl)
             ClientTravel(pc, fullUrl, …)         FUN_140bb97b0
```

URL shape for the solo kind: `<mapPath>?variant=solo` (no `?IsHost`, no `?PlayerSessionID`,
no `?Version`). `StartPlay`'s `Solo` branch compares the net mode against `NM_Standalone`, which a
standalone travel satisfies — that is why this path needs no `StartPlay` patch, unlike a listen
host.

Map targets, both present in the pak:

| map | pak size |
|---|---|
| `/Game/Maps/Tutorial/Part_1/Tutorial_PersistentLevel` | 221 MB |
| `/Game/Maps/Tutorial/Part_2/Tutorial_PersistentLevel_Part2` | 169 MB |

The tutorial's `GameMode` is `ASLGameMode` with the Solo variant pinned, and its `GameState` is
wired from Haxe: the `TutorialGameMode` CDO constructor (`FUN_14080E320`) calls
`set_GameStateClass` with `hns.TutorialGameState` (`0x1403D2C40`, size `0x5F8`), and also sets
`PlayerControllerClass = TutorialPlayerController`, `PlayerStateClass = SLPlayerState`,
`DefaultPawnClass = /Game/Blueprints/Pawns/PlayerPawn`. `Tutorial_Design.umap` places **10**
`TutorialPlayerStart` actors (not twelve; the name table's 12 includes the class name and
`Default__TutorialPlayerStart`), in one always-loaded streaming level.

R985's offline-path trace cleared the three native slots that an earlier report suspected
(`0x1407FFD55`-region helpers): slot 55's cast is guarded, slots 57/71 receive non-null objects on a
stock launch, and `TutorialGameMode.hx`'s null-ref is unreachable with the shipped classes. The
mission content is shipped; no mock payload participates.

## The WELCOME modal

On a fresh profile the HOME screen shows the tutorial panel (`WELCOME`). It is the **only**
non-map entry to a solo map:

- Built unconditionally on a fresh profile; the only gate is the persisted bool `PlayedTutorial`
  (`+0xca`). Mock data cannot move it; neither reply field nor session flag is consulted.
- Its `EnterTutorial` / `EnterChallenge` buttons call the solo helper directly and travel **without
  closing the modal**.
- SKIP is inert on a fresh profile (it depends on `PlayedFirstQuickMatch` binding).

The PLAY page is a dead end. `HomePlayMenu` has no `hn_play` widget — 0 assets in 10,291 pak entries
— so PLAY's fallback lookup fails and the solo helper is never called. The only other in-map entry
is the COMPLETED page, which dies with the map.

Suppression, when a clean HOME is wanted:

```
C:\Users\Public\launch_ns.bat  (modified; backup launch_ns.gul.bak)
-GameUserSettingsINI=C:\Users\Public\tutorial_ini\GameUserSettings.ini
```

```ini
[/Script/hns.SLUserSettings]
FirstMatchData=(PlayedFirstQuickMatch=True,SeenGhost=False,PlayedTutorial=True)
```

This suppresses the panel; the stale `Connecting to service...` label remains (it is the
`Handshaking` status widget and is cleared by Escape after `LoggedIn`).

## One-shot behaviour

Once `PlayedTutorial` is true:

- the WELCOME window is **never built** (`0x140624CD5`);
- PLAY's fallback looks up `hn_play` and fails;
- the play page has no buttons;
- every `hn_*` / `gn_tutorial_*` binding name is absent from all 7,250 assets
  (`gn_tutorial` = 0 bytes in the pak);
- the COMPLETED page exists only inside the map.

So after one tutorial session there is no UI route to another map. The settings flag is the only
lever; `tools/set_tutorial_false.ps1` clears it (a settings reset).

Which event writes the flag matters for a reset strategy:

```
FUN_1405bb830  TutorialChallengeEndWidget.applyAndSaveTimeBonus
  0x1405BB9B6  call 0x140A51850      ; set the flag (unconditional)
  0x1405BB9CE  call 0x1405D5920      ; save
```

No win/score test — merely reaching this widget sets it. The widget is created only when
`ChallengeGameState.completed` (`+0x50`) is set (`0x140802D6F`, popup at `0x140802E7D`; set by the
mission-type-2 branch `0x140817402`), i.e. at the end of a **challenge** run. `TutorialGameState`
and `ChallengeGameState` are siblings under `SLGameState`, and the COMPLETED page needs
`TutorialGameState` while the flag write needs `ChallengeGameState`, so the two cannot happen in the
same map.

The alternate route (earn XP so `PlayedFirstQuickMatch` binds SKIP, then `onSkipTutorial` writes the
flag) depends on the COMPLETED page being page-2-only, which is **[UNK]**.

## Console and command line

There is no non-UI way to start a solo map.

- `challenge start` / `tutorial start` are keys in a **Haxe-side table** owned by
  `sl.game.cheats.GameClientCheats` (`DAT_143bc7520`, built by `FUN_140d1b540`), each entry
  `{full-line key, help "cheat", closure}`. There is no `IConsoleManager` command, no `exec`
  UFUNCTION, and no single-token name for either. a console cannot address a key containing a space.
- The handlers are real: `FUN_140d1a320` (challenge) and `FUN_140d1ac90` (tutorial) are one-line
  bodies that load the map literal and `call 0x1407A9D30` — byte-verified at `0x140D1A349` and
  `0x140D1ACB9`. The code path works; its entry does not exist.
- `-ExecCmds=` is **not compiled** into this build: the token occurs zero times, ASCII and UTF-16.
  (`ConsoleKeys`, `ConsoleClass`, `Tilde`, `ConsoleHistory` all do occur.)
- `UConsole` itself ships (`ConsoleClassName=/Script/Engine.Console`, `ConsoleKeys=Tilde`), but the
  toggle handler was not located, so "press `~`" is **[UNK]** — and irrelevant, since no command
  exists to type.

Ranking: one click on the WELCOME button remains the best route; the console fallback is unverified
and not worth a launch of its own. `runtime/CONSOLE_REACHABILITY.md` §5 has the probe recipe if a
launch is already happening.

## The unrun probe

The offline map load has **never been executed**. `runtime/PROBE_PLAN.md` holds the plan; the
blockers are not technical:

- It needs operator authority — one muted, event-watched, rig-locked launch. The hourly "continue
  the backlog" message from `scripts/autopilot.sh` is explicitly **not** authority.
- Preconditions: the WELCOME modal must appear (`tools/set_tutorial_false.ps1`), and no past click
  method has a recorded success. Two methods exist (client-relative widget automation and a native
  call); both are unproven on this UI.
- As of 2026-10-30 the guest is also unreachable (SSH refused, `utmctl exec` returns no stdout), so
  the mute/reset/launch steps cannot be driven from the host.

Stop conditions and completion signals are in the plan; the expected first failure is a load-time
crash or a `No player pawn!` line, not a network error.

## What "works" means here

The README states offline play works. The basis is static: both maps exist in the pak, both travel
targets are built by shipped code, the Solo variant is accepted without a patch, and the tutorial's
game mode and game state are wired by shipped Haxe. What is **not** established by observation is
that a solo map loads and stays up with the current mock; that is the probe above. Treat "offline
play works" as derived, not measured.

## Evidence

`runtime/OFFLINE_MAP_DEPENDENCIES.md`, `runtime/OFFLINE_VS_MP_STATIC.md`,
`runtime/PLAY_BUTTON_GATING.md`, `runtime/CONSOLE_REACHABILITY.md`,
`runtime/TUTORIAL_GAMESTATE.md`, `runtime/POST_TUTORIAL_ENTRY.md`,
`OVERNIGHT_RESULTS.md` (tutorial suppression), `MODLOG.md` R948–R952, R969, R971–R973,
R985–R986 (offline path), R991, R993.
