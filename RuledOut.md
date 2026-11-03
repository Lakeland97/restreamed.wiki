# RuledOut

Tested hypotheses and withdrawn claims, with the evidence that closed each.

## Dedicated server

**Claim.** A dedicated server can run from the shipped build (`-server`, `GIsClient=0`, a server map), giving a real peer for matchmaking.

**Result.** No `-server` switch is parsed. `GIsClient=0`/`GIsServer=1`, a server map as `GameDefaultMap`, and a launch with `IpNetDriver`, `AWS_REGION`, `PUBLIC_IP`, `ServerDefaultMap`, `?game=` all enter `LoginGameMode`; the launch did not bind 7777 and produced no log. A Haxe server flow exists but only the first map reaches it.

**Closed, with a caveat.** No launch switch reached the mode, and the launcher never bound 7777. That
does not mean the role is absent: the binary carries `DedicatedServerManager` (EC2 metadata, hosted-game
heartbeat, open-party checks), the `NM_DedicatedServer` net mode and a `requires DedicatedServer NetMode`
guard. The closed claim is "a stock launch reaches it", not "the build cannot act as a server";
[OpenProblems](OpenProblems#3-a-host-that-is-not-a-player) now tracks the long-term goal.

## Console as an entry point

**Claim.** `challenge start` / `tutorial start` can be typed into the UE console, or `-ExecCmds=` can issue them at boot.

**Result.** They are Haxe-table keys, not console commands; `-ExecCmds=` is absent. Details and addresses: [Offline](Offline#console-and-command-line).

**Closed.** No non-UI route to a solo map; the WELCOME modal is the only entry.

## Renamed executables fail the DRM gate

**Claim.** The FakeID/AuthError gate rejects a renamed copy, so patches must go into the installed file.

**Result.** A body scan of the eight DRM/login functions finds no module path, checksum read, image hash, `WinVerifyTrust`, appmanifest or registry access. The failure messages are in [Login](Login#drm). `FakeID` is never a detector output: its builder `FUN_140d170c0` is referenced only from the hxcpp class table, so only deserialisation from the injected cave reaches it. A renamed patched copy hosted a session; the joiner logged `Using DRM: FakeID(restrea1)`.

**Closed.** Launcher identity, file-blind. A copy passes with an identity or the cave; patching in place is hygiene.

## The PE checksum is the DRM gate

**Claim.** FakeID compares the stored PE checksum with the file; a stale checksum causes AuthError.

**Result.** Patching without recomputing produced AuthError; recomputing fixed it. Retail stores a checksum `0x2a9c` below the content-derived value, so a `stored == computed` gate would reject retail, and no code reads the field ([Login](Login#the-pe-checksum)).

**Closed.** Recompute as hygiene; it is not the gate.

## Injecting a synthetic session context fixes the host

**Claim.** A synthetic `LocalSessionService.m_context` (or a `ModelEntity` in the datastore) lets a host without appserver access log in and spawn.

**Result.** The context is not the gate: `isPlayerLoaded` tests that `playerIID` is non-null, and `setPlayer` (`FUN_140d367b0`) stores nothing. `PlayerState.playerIID` has one writer, `FUN_1407ea900`, called from `FUN_140b82390` in the entity-Ok branch. The kick is the only hard IID gate; with H5 the host survives an empty IID but `SetPlayerDefaults` warns `Setting player defaults with no playerIID` and skips team and cosmetics. A context-only or bypass variant gives that warning plus `KickReason:ServerError`; a synthesised non-empty IID gives `<iid> not in the datastore` first.

**Closed.** The context can be faked; only the entity push creates a player record. Load a player on the host (HNS_SHARED_KEY + `loadPlayerFromSession`) or accept null identity.

## Fabricating entities and components

**Claim.** A hand-built entity, or a standalone component element, can populate the datastore.

**Result.** Standalone component elements crash the push every time, with complete fields. Inline components are not read: the 7 values are name, templateID, StringMap, a guarded value, an event, a count, and the hash. Components come from the entity's template (`addComponent`), not the wire. A template with no component definitions still crashes; a real template ID changes the failure mode; the accepted shape is a non-matching hash plus the template's `autoConstruct`.

**Closed.** One entity per element, real template ID, non-matching hash ([Entities](Entities#components-are-not-pushable)).

## A bounded GC wait is a safe fix

**Claim.** Shortening the collector's `INFINITE` wait to a bound lets the client proceed.

**Result.** 100 ms then proceed: a unique `Fatal error` ~66 s later; the sweep ran while an unmarked live thread held objects — use-after-free. 500 ms with the abort-before-mark stub froze at the same `BeginPlay`; 50 ms produced no ticks within 60 s; 3000 ms survives with two 3 s waits per frame.

**Closed.** Proceeding without the peer's ack is unsound. Aborting before the mark is sound only when the wait reaches the peer's checkpoint; the cost is the handshake, not the abort ([GC](GC#attempts-in-order)).

## A liveness gate fixes the freeze

**Claim.** The freeze is a dead thread's stale `ThreadInfo`; skipping exited threads fixes it.

**Result.** P1/G5 (`tid == 0`) is safe and cannot skip a live thread, but the observed entry has tid 5804, never cleared. The full `OpenThread`/`GetExitCodeThread` gate (215-byte stub, hook `0x5334FB`) was installed and run: login, join, `WaitingForPlayers`, then froze at `BeginPlay` as before. Both events were unsignaled; the blocking peer (tid 1348) was live.

**Closed.** A live thread parked outside the GC checkpoints, not stale registration ([PatchIndex](PatchIndex#gc) G5–G6).

## Heap-size and heap-target patches can prevent the stall

**Claim.** `HXCPP_MINIMUM_WORKING_MEMORY` / `HXCPP_TARGET_FREE_SPACE` at 256 MB–1 GiB, or a large `[0x143AC1B30]`, make collections rare enough to avoid the freeze.

**Result.** A pristine client with both at 268,435,456 joined and stopped at `BeginPlay`; a 1 GiB in-place threshold did not prevent it. `HXCPP_TARGET_FREE_SPACE` is a percentage, consumed only in the post-sweep tail, which never runs while collections cannot complete; the target stays at its `.data` initial 40 KiB, so every allocation miss collects. `[0x143AC1B30]` holds until the next completed collection overwrites it from the default env values (~10 MiB).

**Closed.** The knob is never reached; patch the decision (G8), not the environment or the stored target ([PatchIndex](PatchIndex#gc)).

## The joined client blocks in the phase-begin path

**Claim.** `GamePhaseManager.BeginPlay` waits on session data (`Game Session ID`), so the freeze is a game-logic block.

**Result.** `BeginPlay` (`FUN_140612550`, `GamePhaseManager.hx:181`) is trace emit → native begin → null guard; it cannot block. The 405 branch only traces an `Error` and calls `SetRichPresence`. `gameSessionID` is `sl.config.SLLocalPlayer+0x78`, a plain Haxe field with no replication declaration or writer; `GamePhaseManager` replicates only `m_replicationPacket` and `m_remainingTimeRep`. The collector waits; the game thread is not in Haxe.

**Closed.** The line is diagnostic; the freeze is the GC handshake ([GC](GC#mechanism)).

## The "10 s WaitingForURL timer"

**Claim.** A 10 s timer inside `WaitingForURL` delays the join and then kills the client.

**Result.** `SLHelpers.delay` has 16 call sites (1, 2, 4, 10, 15 s); neither `checkForUrlRequest` nor `gotoState` arms one. The only 2 s timer is gated by state mask `0x1920` = tags {5, 8, 11, 12}, excluding `WaitingForURL` (10), `JoiningGame` (3) and `Error` (1). The 9.7–11.3 s is `processUrl`'s send delay; the fatal is 1.8–3.2 s after the delivered reply.

**Closed.** No such timer; the death is synchronous in the reply call stack.

## The client retries login continuously

**Claim.** 364 `startSession` calls in the mock log prove a retry loop.

The calls span many launches. The RECONNECT button produces the same counts without automatic retry, and no probe has pressed it except deliberately.

**Closed.** Not established; do not assume a retry mechanism.

## A settings or config value can choose the mod a match applies

**Claim.** Mod selection is data-driven, so an ini value, a pak asset or a served reply can steer which
catalogue mod a match applies.

**Result.** The vote path's picker is `activateRandomMod` (`0x140BAE1E0`): it expands the mode's group into
a weighted list (`createWeightedModList`, `0x140D49490`), takes a random index (`0x140865210`) bounded by
the list length, and applies that element (`0x1407BD200`). The index comes from the CRT's `rand()`, seeded
once from `(pid << 16) | pid` xored with `clock()` (`0x14084DB6C`-`0x14084DB8E`) — no map, mode, ini or
served value reaches the seed. The mode's group is chosen by an `FName` the game mode writes itself
(`mod_group_default` / `mod_group_tag` / `mod_group_bitball`, `0x142EAA0B8` / `0x142E98890` / `0x142E40290`),
and the group's contents resolve through the model registry, not from a reply.

**Closed.** No configuration lever chooses a mod. Repacking the group asset changes which mods are eligible
and with what weight, not which one is picked; choosing requires an in-process call, and `0x1407BD200` is
the shortest. This characterises the *vote* path only — the path an ordinary hosted match uses is still
unidentified ([StreamLayer](StreamLayer)).

## An in-game cheat command can apply a mod

**Claim.** The game ships cheat commands, so `modApply <id>` typed somewhere is a no-injection way to apply a
chosen mod.

**Result.** The catalogue exists and is populated. `utils.AppCheatManager` holds the command tree
(`utils._AppCheatManager.CommandTreeNode`) as `SLGameInstance+0x48`; `sl.game.cheats.GameServerCheats` binds
`modApply` (`0x140D25DAA`, handler `0x140D26CD0`, body `0x140D2BFA0`) beside `modEnable`, `modDisable`,
`modRemove`, `playerBroadcast`, `gameRoundNext` and scoring commands, each guarded by `Not in a match.`
(`0x142F79800`) or `Not a mod: ` (`0x142F79818`). But nothing invokes it: the console's only entry point
`AppCheatManager.exec` (bound at `0x140D35912` to `0x140D35360`) has **zero** callers, its `exec` literal has
four references all inside the two library dispatchers, no `ProcessConsoleExec` string exists in the image,
and the one UE-reachable cheat router (`sl.game.cheats.SLCheatManager.executeCheat`, `0x1408F1500`) carries a
fixed name set without `modApply`. `AllowCheats` (`0x142F00BF0`) is the native `AGameMode` virtual, an
error-string name reference inside a member thunk, not a configurable field.

**Closed.** The catalogue is a dead end for a normally launched client. Applying a chosen mod needs an
in-process call — `0x1407BD200` is the shortest hop — or a build where the console entry is wired up.

## Corrections

| claim | correction |
|---|---|
| `equipCosmeticItems` reply caused a restart | the body is never read; only the `Result` tag is checked |
| the `0x16ffc22` Login patch "did not work" | applied to `Streamline.exe` while the launcher started `Streamline_ls.exe` |
| `m_accounts` must be a separate account entity | the account record is a context field; the second entity masked a string-table shift |
| `isHost` is fixed by the 2-byte branch at `0x140b83406` | it reloads the same false `LoggedInPlayer+0x30`; writer `FUN_140d43140` (`0x140d431a5`) |
| `switchServerMap` is dedicated-only | both branches of `FUN_1407aec30` travel (`0x1407aee69`); the non-equal branch defers the same closure one tick to `UWorld::ServerTravel` |
| no `Calling players loaded callback` means gate 3 failed | line inside `if (*(this+0x28) != 0)` (`0x140719330`, `je 0x14071940a`), skipped without a callback; gate 5b (`IsPlayInEditor`) was the real blocker |
| UI automation can drive PLAY/WELCOME | synthetic mouse events missed Slate; coordinates were not client-relative; one attempt opened Quit Game |
| the wardrobe lookup key is the blocker | changing it to the templateID is memory-safe (`+0x28` is the entity's templateID) but the created entity still fails the component check |
| calling the `getSingleton` wrapper fixes the selection | ABI-correct (same args as `getSingletonCosmetic`) but the pick still exits |
| the empty `colorTheme` map is the problem | the game's own `getSingletonCosmetic` passes `{len 0, ptr 0}` on the pick |
| create-on-miss builds a usable item entity | the created singleton lacks the checked component and the game's `"Singleton for ..."` formatter faults |
| adding `?listen` to the picker's travel starts a host | no: the same URL builder still appends `?variant=solo` (`0x142EA73F0`) after `?IsHost=`, and `Solo` requires `NM_Standalone` while `?listen` yields `NM_ListenServer`, so `StartPlay` rejects it; the boot URL avoids this by carrying no variant. Changing the *mode argument* to `url` instead (so the builder emits `?Source=url` and no variant) is byte-designed but **[NOT RUN]** |
| the wardrobe equip is not recorded | it applies and persists to HOME; only the post-apply refresh shows the error dialog |
| faking the refresh Result removes the dialog | returning `Success([rbp+0x118])` at `0x1405F8A12` kills the client during TORSO navigation; the slot is not the entity the refresh expects, or its side effects are required |
| the singleton id is why the refresh misses | changing it to the template id (`0x140894CD5`) only changes the reported id to `item_cos_torso_1`; the container still has no entry |
| create-on-miss supplies the container entry | `createByID` + `addEntity` at the resolver miss path exits the client on the pick |
| the container push only needs the right field name | the container component deserializer accepts eighteen fields and none is `container_`; the id is set by the caller, and branch-B elements are entities |
| extending the template's starting items from the server fills the container | the client resolves `player` in its own asset registry; a reply declaring only an account component still yields the full inventory, so the pushed component set is not the source |
