# Offline

Practice, challenge and tutorial travel locally at `<mapPath>?variant=solo`, with no appserver and no game server. The entry is UI-only and one-shot.

## The travel path

```
HomeMenu → WELCOME modal button → onTutorial/onChallenge
  → connectToServer(mapPath, "solo", cb)          FUN_1407a9b40
      kind == "solo" → SLHelpers.delay(1.0, …)    FUN_1407d18e0
  → buildConnectionURL(gi, mapPath, "solo")
    trace("connectToServer " + fullUrl)
    ClientTravel(pc, fullUrl, …)                 FUN_140bb97b0
```

URL: `<mapPath>?IsHost=true?TrackingSessionID=<id>?variant=solo`; no `?PlayerSessionID` or `?Version`. `StartPlay`'s `Solo` branch tests `NM_Standalone`, which the standalone travel satisfies, so this path needs no `StartPlay` patch ([ListenHost](ListenHost#the-startplay-gate)).

| map | pak size |
|---|---|
| `/Game/Maps/Tutorial/Part_1/Tutorial_PersistentLevel` | 221 MB |
| `/Game/Maps/Tutorial/Part_2/Tutorial_PersistentLevel_Part2` | 169 MB |

Tutorial `GameMode` is `ASLGameMode` with the Solo variant pinned. The `TutorialGameMode` CDO constructor `FUN_14080E320` calls `set_GameStateClass(hns.TutorialGameState)` (`0x1403D2C40`, size `0x5F8`) and sets `PlayerControllerClass = TutorialPlayerController`, `PlayerStateClass = SLPlayerState`, `DefaultPawnClass = /Game/Blueprints/Pawns/PlayerPawn`. `Tutorial_Design.umap` places 10 `TutorialPlayerStart` actors in one always-loaded streaming level; the name table's 12 includes the class name and `Default__TutorialPlayerStart`.

Native `0x1407FFD55` region: entry-55 cast guarded; entries 57/71 non-null on stock launch; `TutorialGameMode.hx` null-ref unreachable.

## The WELCOME modal

On a fresh profile HOME shows the tutorial panel `WELCOME`, the only non-map entry to a solo map.

- The panel is built unconditionally; the only gate is the persisted bool `PlayedTutorial` (`+0xca`). Mock data, reply fields and session flags are not consulted.
- `EnterTutorial` / `EnterChallenge` call the solo helper and travel without closing the modal.
- The two buttons cannot be reached from the keyboard: they are focusable by class default
  (`Button_C` CDO `bIsFocusable=1`), but nothing assigns focus when the popup is shown (the popup
  path only adds it to the viewport, and the focus setters have no caller), and no UI-accept key is
  bound. Activation needs a pointer or an in-process call into the tutorial handler.
- SKIP binds on `PlayedFirstQuickMatch` (`+0xc8`). Two writers set it, and **neither is a match end**:
  the home-UI builder sets and saves it when the profile already carries progression (either
  progression getter returns > 1.0 or > 0, `0x14067E0F4`-`0x14067E156`), and the `HomePlayMenu`
  quickmatch confirm sets it before it queues (`0x14062ED24`). No writer was found on any
  match-end, round-end, score or tutorial-completion path, so finishing a match does not bind SKIP
  by itself; any accumulated progress does, the next time the home UI is built.
- With the map entered, Part_1 loads and stays up past five minutes (~2.2 GB resident) in the
  current build; the travel path itself needs nothing from the backend (see above).

PLAY has no route: `HomePlayMenu` contains no `hn_play` widget (0 assets in 10,291 pak entries), so the
fallback lookup fails and the solo helper is not called.

The one-shot state clears itself once the profile has any progression, and that progression is **local**,
not served. The home-UI builder sets the persisted `PlayedFirstQuickMatch` when the flag is already true, or
when the local player's `AdvancementComponent` reports a level above 1 or XP above 0
(`0x14067E0F4`-`0x14067E156`; the operands are read through that component, `0x140BD2BA0`/`0x140BD2E10`), and
saves it. The session record's `lastPlayerLevel` / `lastXpIntoLevel` / `lastXpForNextLevel` are written *from*
that component (`cachePlayerLevel`, `0x1407D5300`), so a server cannot raise them into the flag: the direction
is client to server. The player **template** bag cannot change it either: the template store exposes no
insert or register API and the `player` bag carries no `xp`. The one route that can is an inline
`AdvancementComponent` instance in the served entity body — the component's name-keyed setter writes `xp`
straight into `+0x10` (`0x14108DC19`) when the entity graph is applied — but no server in this lab sends one
yet, and an invalid `levelEntries` value would fault where the flag reads it.

Suppress the panel with a settings file and launch argument:

```
-GameUserSettingsINI=<dir>\GameUserSettings.ini
```

```ini
[/Script/hns.SLUserSettings]
FirstMatchData=(PlayedFirstQuickMatch=True,SeenGhost=False,PlayedTutorial=True)
```

## Maps that ship in the pak

The pak carries nine map locations plus two small utility maps (`Loading`, `Entry`):

| Directory | Entries |
|---|---|
| `Tutorial` | 4 files, in two maps — `Part_1` and `Part_2` |
| `Terminus_4`, `The_Yard`, `WestSide_2`, `GameCon`, `Overpass` | 2 each (persistent level + design/variants) |
| `Highrise`, `LongWharf`, `Offshore` | 1 each |
| `Nuketown` | a single `Nuketown.umap` directly under `Maps/` |

Two consequences worth knowing before planning offline play:

- the tutorial is **two maps**, and only `Part_1` has been exercised in this lab; `Part_2` is present and is
  the natural continuation;
- the challenge mode has **no maps of its own**. It selects `variant=challenge` (`0x142E5E9D3`) on an ordinary
  map, so any map a session can load is a candidate — which is why the same map works for practice and for a
  challenge run.

## One-shot behaviour

Once `PlayedTutorial` is true:

- the WELCOME window is never built (`0x140624CD5`);
- PLAY's `hn_play` fallback fails and the page has no buttons;
- every `hn_*` / `gn_tutorial_*` binding name is absent from all 7,250 assets (`gn_tutorial` = 0 bytes in the pak);
- the COMPLETED page exists only inside the map.

The flag writer:

```
FUN_1405bb830  TutorialChallengeEndWidget.applyAndSaveTimeBonus
  0x1405BB9B6  call 0x140A51850      ; set flag
  0x1405BB9CE  call 0x1405D5920      ; save
```

There is no win/score test: reaching the widget sets the flag. The widget is created only when `ChallengeGameState.completed` (`+0x50`) is set (`0x140802D6F`, popup `0x140802E7D`; set by the mission-type-2 branch `0x140817402`), at the end of a challenge run. `TutorialGameState` and `ChallengeGameState` are siblings under `SLGameState`; the COMPLETED page needs the former and the write needs the latter, so both cannot occur in one map. Whether a lost or timed-out challenge sets the flag is **[UNK]**.

The alternate route — earn XP so `PlayedFirstQuickMatch` binds SKIP, then `onSkipTutorial` writes the flag — depends on the COMPLETED page being page-2-only, which is **[UNK]**.

## Console and command line

No non-UI way to start a solo map exists.

- `challenge start` / `tutorial start` are keys in a Haxe table owned by `sl.game.cheats.GameClientCheats` (`DAT_143bc7520`, built by `FUN_140d1b540`), each `{full-line key, help "cheat", closure}`. There is no `IConsoleManager` command, no `exec` UFUNCTION, and no single-token name. A console cannot address a key containing a space.
- The handlers are real: `FUN_140d1a320` (challenge) and `FUN_140d1ac90` (tutorial) load the map literal and `call 0x1407A9D30`, byte-verified at `0x140D1A349` and `0x140D1ACB9`.
- `-ExecCmds=` is not compiled in: zero occurrences, ASCII and UTF-16. `ConsoleKeys`, `ConsoleClass`, `Tilde` and `ConsoleHistory` do occur.
- `UConsole` ships (`ConsoleClassName=/Script/Engine.Console`, `ConsoleKeys=Tilde`); the toggle handler is not located, so `~` is **[UNK]**, and no command exists to type.

## Running a solo map

Open WELCOME from HOME and pick practice, challenge or tutorial. The map loads locally with no
server involved. The tutorial behaves as one-shot in practice, but which code sets `PlayedTutorial`
(`+0xca`) is **[UNK]**: the writer this analysis located sits in `TutorialChallengeEndWidget`
(`ChallengeGameState`), while the COMPLETED page needs `TutorialGameState`, so the two cannot occur in one
map. Until that is traced, treat the flag's writer as unknown and the "one-shot" behaviour as observed,
not explained. WELCOME is also the only entry: there is no console command and no command-line route.
