# Architecture

The client is one process. There is no separate game server in the shipped build, so every
"server" in this project is either a Python process on the host (`mock_appserver.py`) or a second
instance of the same executable running as a listen host. This page describes the four layers the
work touches, and the seam where each was found.

```
Streamline.exe (UE 4.11.2, x64, monolithic, image base 0x140000000)
├── hxcpp runtime            Immix GC, hx::String, Dynamic, class tables, trace()
├── Haxe game logic          hns.* / sl.* / model.* compiled to native C++
│     ├── login state machine      LoginGameMode          [Login](Login)
│     ├── datastore + entities     SessionDataStore, ModelEntity   [Entities](Entities)
│     ├── phases                   GamePhaseManager, SeekGameMode  [ListenHost](ListenHost)
│     └── netcode glue             SLGameMode, DedicatedServerManager  [Joining](Joining)
├── UE 4.11 engine           UNetDriver, ClientTravel, GameMode::Login, AGameState
└── HTTP remoting            haxe.remoting over libcurl to {AppServerURL}/remoting*  [Protocol](Protocol)
```

## 1. The binary

| Property | Value | Source |
|---|---|---|
| Image | PE32+ x64, base `0x140000000`, 66 MB exe | PE headers |
| Engine | UE **4.11.2** (`Engine/Build/Build.version`) | install tree |
| Content | `hns-WindowsNoEditor.pak`, 5.2 GiB, UE4 v3, uncompressed, unencrypted | `tools/pakdump.py` |
| Build tag | `HNS-release.2.7.31` (`Generated/hns-ver-cooked.txt`, log line `HNS Version `) | exe + log |
| Steam | appid 252850, depot 252852, buildid 1705176, last touched 2017-03-20 | Steam console |
| `.text` | VMA `0x140001000`, raw `0x400` → `file = VA − 0xC00` | section table at file `0x298` |
| `.rdata` | VMA `0x142CC3000`, raw `0x2CC2200` → `file = VA − 0xE00` | section table, header at `0x2C0` |

The two deltas differ by `0x200`; using the `.text` delta on an `.rdata` string silently produces a
wrong address. `scripts/va2off.py` is section-aware and is the only sanctioned mapping.

The executable is a single image with no server target. The Steam depot contains one binary; there
is no `StreamlineServer.exe`, no `-server` switch and no `GIsServer` boot path that reaches gameplay
(see [RuledOut](RuledOut#dedicated-server)).

## 2. hxcpp / Haxe layer

Game logic is Haxe compiled ahead of time to C++ by hxcpp. Consequences that shape all analysis:

- **Class names are literals.** `model.entity.ModelEntity`, `model.component.player.AccountComponent`,
  `sl.config.SLLocalPlayer`, `appserver.remoting.DataStoreUpdateResponse` all exist as `.rdata`
  strings. A class descriptor carries its name, and the hxcpp *name table* next to it lists the
  class's field and method names in declaration order. That is how field lists in
  [Entities](Entities) were recovered without symbols.
- **Trace lines carry source locations.** `GamePhaseManager.hx:181`, `LoginGameMode.hx:403`,
  `MatchOverPhase.hx:69` are compiled-in `fileName`/`methodName`/`lineNumber` records. Client error
  text is therefore a precise oracle: a failed parse names the Haxe file and line that threw.
- **Objects have fixed offsets.** `Dynamic` is 16 bytes (value + type); a class instance stores
  fields positionally after the vtable. `ModelEntity`'s name sits at `+0x10/+0x18` as an inline
  `hx::String` (`{int length; char* ptr}` in two 8-byte slots). Anonymous objects (`o…g` on the
  wire) are **hash-laid-out**, so a positional read cannot see their fields — this is why every
  branch-B entity has to be a declared class instance ([Protocol](Protocol#why-the-element-must-be-a-class)).
- **`Result` is a class, not an enum tag alone.** `model.Result` stores `Error = 0`, `Success = 1`
  at `+0x1c`; `FUN_1408ebde0` (Error) writes an 8-byte store at `+0x18` that clears `+0x1c`, and
  `FUN_1408ebf00` (Success) sets `+0x1c = 1` explicitly. **[OBS]** Several early reports inverted
  this; `LISTEN_JOIN_STATIC.md` §3.1 is the corrected reading.
- **The GC is a participant registry, not a tracing stop.** Every thread that enters the Haxe bridge
  is registered permanently and must reach an hxcpp checkpoint to acknowledge a collection. That
  design is the freeze documented in [GC](GC).

## 3. Remoting layer

`AppServerManager.initialize` (`FUN_14056e100`) builds up to three HTTP clients from the
`doHandshake` reply:

| Mount | Connection name | Auth | Used for |
|---|---|---|---|
| `/remoting` | `appserver` | none | `doHandshake`, `postTrackingInfo`, `startSession`, `getOpenServer`, `processUrl`, … |
| `/remoting-pvt` | `appserver-pvt` | `X-HNS-Auth: Shared-256: <hmac>` | server-side ops (`getCurrentIP`, `getServerOptions`, `loadPlayerFromSession`, …) |
| `/remoting-config` | `appserver-config` | none | `getConfig` |

The private client exists only when `HNS_SHARED_KEY` is set in the environment — a lone `getenv`
(R989) — and `initialize` creates `manager+0x28` (private) and `manager+0x30` (public) proxies only
inside `if (netmode == dedicated)` (`FUN_14056e100`, store at `+0x28` guarded by `param_3`). A
listen host therefore has **no private proxy**, which is why a private-plane RPC from the host
dereferences null instead of sending a request ([ListenHost](ListenHost#the-matchover-fatal)).

Transport details are in [Protocol](Protocol#transport). The mock answers an unimplemented op with a
generic `Result.Success(empty DataStoreUpdateResponse)` rather than an error, so an unknown op
degrades to "client continues and uses defaults".

## 4. Data store and entities

`model.db.SessionDataStore` is a **named blob store**, not an ORM:

- API: `getBlob`, `hasBlob`, `createBlob`, `setBlob`, `listenForChanges`, over `m_cache`
  (a `StringMap`). Names come from the hxcpp name table beside the `SessionDataStore` literal.
- A lookup miss produces `<key> not in the datastore` (`FUN_140c10400`; the message is the key
  concatenated with a literal that carries a leading space).
- Blobs are created by the **branch-B entity push** (`updatedEntities` + `entityTypeInfo`), not by
  any local factory. `createBlob`/`setBlob` only store caller objects and reject duplicates/nulls.
- `LocalSessionService` holds the session context at `service+0x10` (`createContext`
  `FUN_140d36830`, nine fields), and `getPlayer` resolves `getLoadedPlayerByIID(playerIID)`.

The entity model above it is `model.entity.ModelEntity` plus components and templates; see
[Entities](Entities).

## 5. Netcode

The game uses stock UE 4.11 replication over `UNetDriver`. Facts that matter:

- The host is a **listen server** (`NM_ListenServer`), which the HNS `StartPlay` gate rejects by
  design — the shipped product only ever ran dedicated. One 2-byte branch makes it accept.
- `GamePhaseManager` replicates exactly two properties: `m_replicationPacket` and
  `m_remainingTimeRep`. Everything else the client displays about a match is either local or comes
  from those packets. `SLLocalPlayer.gameSessionID` (`+0x78`) has **no** replication declaration and
  no writer, so `Game Session ID is null` is a diagnostic line, not a gate.
- Travel is UE's own: `UWorld::ClientTravel` reaches `FUN_14148FA60(pc, const FString&, ETravelType,
  bool bSeamless, const FGuid&)`. The Haxe wrapper is `FUN_140bb97b0`.
- `IpNetDriver` replaces the Steam driver in both processes (`-NOSTEAM` leaves no Steam socket
  backend); the port is 7777.
- Default net timeouts (60 s) are shorter than a map load under x86 translation, so both processes
  need `ConnectionTimeout=600` / `InitialConnectTimeout=600` in `IpNetDriver` **and**
  `Engine.NetDriver`.

## 6. Process topology in the lab

```
macOS host                            Windows 11 ARM VM (UTM, x86 translation)
├── mock_appserver.py :8096  ←HTTP—   Streamline.exe  (host, listen 7777)
├── Frida :27042             ←TCP—    Streamline.exe  (client, ClientTravel 127.0.0.1:7777)
└── runtime/*.log                    C:\Users\Public\game.log, watchdog.log
```

- The guest is reached with `utmctl exec`, SSH, or the guest agent; when SSH is down and `utmctl
  exec` returns no stdout, guest-side work is blocked (recorded 2026-10-30).
- Probes are muted (`tools/mute_guest.ps1`), event-watched (`scripts/probe_watch.sh`), and hold
  `runtime/rig.lockdir` — one writer at a time.
- The client's DRM path needs the executable it starts to carry an identity; the lab injects a
  `FakeID` cave and recomputes the PE checksum out of hygiene. The check is file-blind
  ([Login](Login#drm)).

## 7. Where the seam is

Two independent problems remain, and they are in different layers:

1. **Frame rate** — the hxcpp Immix collector, not the network or the game logic. A joined client
   survives only if a collection's stop-the-world wait is long enough (3000 ms) for a translated
   thread to reach its checkpoint, and the allocator runs two collections per failed allocation, so
   a frame costs ~6 s. [GC](GC)
2. **Match start** — a phase predicate (`checkAllPlayersLoaded`) that is vacuous on an empty player
   array, behind four other gates, one of which is a PIE-only test. [ListenHost](ListenHost#phase-lifecycle)

Everything else on the join path — version handshake, token gate, PlayerState cast, map load,
replication of the phase packet — has been observed working at least once.

## Evidence

`MODDING_PLAN.md` (build identity), `API_SURFACE.md` (mounts, headers, class inventories),
`RESEARCH.md` (GameLift/Streamote topology), `runtime/LISTEN_SERVER_STATIC.md` §1,
`runtime/MATCH_START_GATES.md` §2, `runtime/GC_STALE_ENTRY.md` §1, `runtime/GC_LIVE_THREAD.md` §2,
`runtime/POST_LOGIN_MENU.md`, `runtime/MOCK_OP_COVERAGE.md` §1–§4.
