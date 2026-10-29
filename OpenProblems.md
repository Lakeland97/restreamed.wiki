# OpenProblems

Ranked by what blocks a playable two-client match. Each entry states what is known, what is missing,
and the next concrete step. Numbers are ordered by dependency, not difficulty.

## 1. The contestants list is empty

**State.** A joined two-client match runs and replicates phases (R1041), but at every round
transition the host logs

```
DedicatedServerManager.hx:938: Player Player () was not on the contestants list!
DedicatedServerManager.hx:938: Player DevUser () was not on the contestants list!
```

so scoring, round-win attribution and end-of-round awards never see either player.

**Evidence.** `runtime/live/join2_host.log` ticks `[334]`, `[836]`; the same message appears in the
ni11 host run immediately before `MatchOver`.

**Missing.** The producer of the contestants list inside `DedicatedServerManager` and why the
`SeekPlayerState` entries are not registered there. `Player Player ()` suggests the host's own entry
also carries an empty display name, so name resolution and list membership may be separate defects.

**Attempts.** Traced in `runtime/CONTESTANTS_LIST.md`: the only local producer is the
`WaitingForPlayers` rebuild, keyed by `LoggedInPlayer.playerIID`, and that field is null on a listen
host. Re-keying both sides by display name (R1044) made the message non-empty
(`Player DevUser (DevUser)`) but left the map empty, because the record builder also receives the
null id and registers nothing.

**Next step.** Populate the identity: a cave on the path that creates the listen host's
`LoggedInPlayer` (or inside `initializePlayerState`) that writes `playerIID` from the populated
`name`/`playerSessionID` and calls `FUN_1407EA900(playerState, iid)` so the UE property matches.
Design in `runtime/CONTESTANTS_FIX.md`.

**Partial result (R1046).** The cave is built and verified (`runtime/contestants/apply_contestants_fix.py`,
stub at `0x143AB8B60`). On a joined run the host's own key becomes `host-1` and its `hx:938` line
disappears; the joining client is still keyed empty and still logs, because its
`initializePlayerState` runs before the join fills the record. Fixing the timing is
`runtime/JOINER_IDENTITY.md`.

**Note.** The earlier blocker in this slot — the round not waiting for a second player — is fixed
by the variant-B predicate (R1040, [ListenHost](ListenHost#waiting-for-a-second-player)).

## 2. No pawn: the player entity is missing from the datastore

**State.** With the restart gate opened (R1, `0x7d4c33`), `SLPlayerController.hx:115` disappears
entirely, and the host instead logs, once per player at the join:

```
SLGameMode.hx:558: Failed to get entity for player Player: Result:UnknownError:  not in the datastore
SLGameMode.hx:558: Failed to get entity for player DevUser: Result:UnknownError:  not in the datastore
```

No pawn spawns, so no `Possess` and no `ClientRestart` follow on either side. `not in the datastore`
is the `getBlob` key-miss signature, and the key is the player identity — which is empty on a listen
host (OpenProblems §1). The two blockers are probably one.

**Evidence.** `runtime/MATCH_PAWN.md` §1–§4, `runtime/live/ni14_host2.log`, `ACCOUNT_PLAYER_FIELDS.md`
§1, [PatchIndex](PatchIndex#pawn--restart).

**Next step.** Populate `playerIID` (OpenProblems §1, `runtime/CONTESTANTS_FIX.md`), then re-run the
same cycle and check for `Possess` / `ClientRestart` on the client and a spawn line on the host.

**Partial result (R1046).** With the identity cave, the host's lookup key becomes `host-1` and the
joining client's is still empty — so one of the two `:558` lines now carries a real key. Both still
miss the mock datastore; whether that is the session-id keying (`host-1` is a harness value) or the
empty joiner key is open.

## 2. The joined client runs at ~0.16 fps

**State.** F3 (3000 ms bounded wait, abort before the mark) keeps a joined client alive; each frame
pays two collections × 3 s. 500 ms freezes; 50 ms produces no ticks. Heap env knobs and a 1 GiB
threshold do nothing because the target decision is never reached.

**Evidence.** [GC](GC#cost), `runtime/GC_ABORT_ON_TIMEOUT.md` §7,
`runtime/GC_HEAP_TARGET.md` §2–§4, R1027–R1032.

**Missing.** Either fewer collections or a cheaper handshake. Three byte-verified edits exist and
none has been run: G8 (fixed 1 GiB threshold), G9 (never collect from the target test), G10 (drop the
second collection).

**Next step.** G10 on top of F3. It is one 5-byte edit, keeps one real collection, and halves the
per-frame cost if the two-collection model is right. If a frame drops to ~3 s, the model is
confirmed; then G8 extends the fast window.

**Risk.** G8/G9 trade stall for heap growth; pages are 32 KiB and the allocator refuses past 65,501
pages ≈ 2.00 GiB in a 4 GiB guest.

## 3. The join-link reply crashes the client after delivery

**State.** `processUrl` returns a correct `Result.Success(UrlAction.UJoinGame(...))`; the client
reaches case 0, sets `SLLocalPlayer`, calls `connectToServer`, and dies with an unhandled native
fault (`Fatal error!`, WER `c0000005`, combase `0x2a46a0`). Six runs: reply delivered 9.7–11.3 s
after `URL found`, fatal 1.8–3.2 s later, frame counter frozen at 139 across the reply call stack.

**Evidence.** [Matchmaking](Matchmaking#the-join-link-crash), `runtime/PROCESSURL_JOIN.md` §5–§6,
`runtime/WAITURL_CRASH.md`, R993–R1000.

**Missing.** The faulting instruction. Candidates: `get_partyManager` derefs at `0x14067f4d2` /
`0x14067f4d5`, or the `gotoState` beacon send at `0x14067de73` / `0x14067de92`.

**Next step.** Capture a LocalDumps dump of the crash and read the faulting frame. This is the one
missing artifact; every static substitution (`connectToServer` skip, `gotoState` skip, loading-screen
skip, tag-0 redirect) has been tried and none removes the fault.

**Risk.** The delay before the reply suggests a second problem (a stalled send on the join path) that
will remain after the crash is fixed.

## 4. Whether the joiner receives the started round is unverified

**State.** The host replicates exactly two phase properties (`m_replicationPacket`,
`m_remainingTimeRep`). With P3+P5 the host starts and ends a round; every run so far either had no
client connected or had the client frozen at `BeginPlay`. No captured log shows a client receiving
`Received phase: StartingRound`.

**Evidence.** `runtime/MATCH_START_GATES.md` §2.2 (replication surface),
`runtime/PHASE_ADVANCE_GATES.md` §4.2 (expected observables).

**Missing.** One run with the ni11 host and the F3 client, where the round starts **after** the
client is in `WaitingForPlayers`.

**Next step.** Depends on problem 1. Once the round waits, the completion signal is the client log
line `Received phase: StartingRound` plus a replicated `m_remainingTimeRep` countdown.

## 5. Host and joiner have empty `playerIID` — match data is fictitious

**State.** `PlayerState.playerIID` has one writer, `FUN_1407ea900`, called only from
`FUN_140b82390` inside the entity-Ok branch of the appserver player load. A listen host has no
private proxy (`manager+0x28` is created only when `netmode == dedicated`), so the push never
happens. Consequences:

- `SetPlayerDefaults` logs `Setting player defaults with no playerIID` and skips team + cosmetics
  (H5 exists to stop the resulting kick);
- `checkAllPlayersLoaded` is vacuous on an empty array;
- match results and rewards are fictitious, and team role (`model.game.seek.TeamRole`) is one of the
  gates that a real two-player Tag match would then hit.

**Evidence.** `runtime/NULL_IDENTITY_HOST.md` §1–§3, `runtime/HOST_CONTEXT_INJECT.md` §3,
`runtime/MATCH_START_GATES.md` §4.2, `MODLOG.md` R987–R988.

**Missing.** A way to deliver a `ModelEntity` for the host's IID, or a decision to accept fictitious
identity for local testing.

**Next step.** Two candidate routes, both static-first: (a) set `HNS_SHARED_KEY` and force the
dedicated flag only for `getAppServerManager` so `+0x28`/`+0x30` are created and
`loadPlayerFromSession` becomes reachable; (b) accept the null-identity path and patch the two
remaining consumers (team role, channel token). (a) is the only route that makes the host look like a
real client to its own game code.

**Risk.** `HNS_SHARED_KEY` is a lone `getenv`; whether a missing key is fatal, and whether an entity
push lands in the same store `getLoadedPlayerByIID` reads, are both unresolved.

## 6. HOME model has no body (cosmetics applied too early)

**State.** `applyCosmetics` runs once from `startAppServerSessionForDRM`, before HOME exists; its
`GetPawn() == null` branch is silent and never retried. The HOME log shows 32×
`GetSocketByName(): No SkeletalMesh for CharacterMesh0`. The entity already carries enough for a
default body.

**Evidence.** [Archives](Archives#the-home-model), `runtime/HOME_MODEL_TRACE.md`,
R995–R998.

**Missing.** A delivery point after the pawn exists. The client makes exactly four
`postTrackingInfo` calls per login and the last is before HOME, so the existing re-push fires too
early.

**Next step.** Either find a later per-frame hook that re-applies cosmetics, or push the entity on an
op the client calls after `LoggedIn` (the menu itself makes no appserver request). A single probe
whose signal is the presence or absence of `No player pawn!` separates "pawn missing" from
"cosmetics missing".

## 7. The offline map load has never been run

**State.** Practice/challenge/tutorial travel is local and needs no server, but the WELCOME modal is
the only entry, its flag is one-shot, and no click method has a recorded success.

**Evidence.** [Offline](Offline#the-unrun-probe), `runtime/PROBE_PLAN.md`.

**Next step.** One authorised, muted, event-watched launch with `PlayedTutorial` cleared. Completion
signal: the travel line and either a live map or a named failure.

**Risk.** Guest access is currently down (SSH refused, `utmctl exec` silent), so the probe cannot be
driven at all until that is restored.

## 8. No game server exists for the matchmaking paths

**State.** `getOpenServer` and `processUrl` both end in a UE client connect to `host:port`. The only
peer that exists is a second instance running as a listen host, reached by native `ClientTravel`
rather than by either appserver reply.

**Evidence.** [Matchmaking](Matchmaking), `runtime/MP_SERVER_STATIC.md`, R953–R964.

**Next step.** None until problems 1–2 are resolved; a dedicated server is closed
([RuledOut](RuledOut#dedicated-server)).

## 9. Two operational blockers

| blocker | effect | next step |
|---|---|---|
| guest access down | no mute, no settings reset, no launch, no file pull | restore sshd or the guest agent; do not schedule guest-side work until then |
| the 900 s phase kick | a waiting host self-kicks ~15 min after phase start | H13 (`ret` `onTimeout`) or H14 (extend to 86400 s); both verified, H13 applied in `ni7` |

## Not on this list

- Login, menu, session context and entity push are done; further work there is cosmetic.
- The `Game Session ID is null` line is diagnostic and cannot be fixed from the host
  ([ListenHost](ListenHost#phase-lifecycle)); L2 hides it if log clarity matters.
- Streamote party/wager/poll shapes are unknown but nothing in the current flow reads them
  ([Archives](Archives#open-unknowns)).

## Evidence

`LAB_BACKLOG.md` (current blocker), `runtime/MP_STATUS.md` (hand-off summary),
`runtime/NIGHT_REPORT.md`, and the per-problem reports cited above.
