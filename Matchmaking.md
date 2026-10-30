# Matchmaking

Covers the three routes into a map, the `getOpenServer` and `processUrl` reply shapes, the connection
URL and the join-link fault.

| route | entry | server needed | state |
|---|---|---|---|
| practice / challenge / tutorial | WELCOME modal → local `ClientTravel` | none | works, one-shot ([Offline](Offline)) |
| quickmatch | PLAY → FIND MATCH → `getOpenServer` → `connectToServer` | a game server at the returned `host:port` | reply correct, no server exists |
| join link | `-RunURL=streamline://join/game/…` → `processUrl` → `UJoinGame` → `connectToServer` | a game server at the returned `host:port` | reply correct, client crashes after delivery |

No reply returns a map name: the appserver's only address output is `host:port`; the map comes from the
game server.

## getOpenServer

Chain: `HomeMenu.onPlay → hn_play → hn_join → onQuickmatch → startQuickMatch` → sends
`getOpenServer(version, region)`.

Reply type: `Result.Success(OpenServerResponse.OSServer({host, port, party, playerSession,
gameSession}))`. `OSDisabled` and `OSNoFreeServers` are **success-carried variants**, not errors, so a
wrong constructor changes navigation without failing.

On success the client enters `JoiningGame`, sets the party, and calls
`connectToServer("<host>:<port>", "quickmatch")`. With `party=""` no party watcher starts. The
appserver returns `127.0.0.1:7777`.

There is no entry-path `quickmatchDisabled` gate: the handshake flags neither remove nor enable it.

### Why the PLAY button is not enough

`HomePlayMenu` has no `hn_play` widget: `hn_play` has 0 assets in 10,291 pak entries, and
every `hn_*` / `gn_tutorial_*` binding name is absent from all 7,250 assets. PLAY's fallback looks up
`hn_play`, fails, and never calls the solo helper; FIND MATCH and NEW MATCH exist on the PLAY page. On a
fresh profile the WELCOME modal is the working entry, and its buttons travel without closing it
([Offline](Offline#the-welcome-modal)). Synthetic input does not reach Slate
([RuledOut](RuledOut#corrections)); the working entry is an in-process native
call ([Joining](Joining#native-travel-abi)).

## The region list

The quick-match dialog is filled from the handshake's `availableRegions` array (`SLGameInstance+0x60`),
one combo row per entry. The row text is `Locale.get(int)`, where the int comes from the client-side
`RegionMapComponent.regions` map keyed by the region string; the reply carries ids only, never labels.

Selecting a row stores the region id in `SLUserSettings` and `startQuickMatch` sends it as
`getOpenServer(version, region)`. The mock's `OSServer` reply supplies `host:port`, and the client then
connects with `connectToServer("host:port", "quickmatch")`.

So the mock controls which rows exist and what each one resolves to, but not their text: with the
shipped ids (`eu-west-1`, `us-east-1`, `us-west-2`) the labels stay the localized region names.
Arbitrary labels need a small patch to the label lookup (`0x14062F0DB`) and the two row-match sites
(`0x14062EEE1`, `0x14062EF00`).

## NEW MATCH does not contact the backend

`hn_host` → `onHost` (`0x140630E50`) runs two local predicates — the role list containing
`broadcaster`, and `SLGameInstance+0x138` identity — and then either creates the onboarding widget or
navigates to the map picker. No `createParty`, `getRegions`, `hostHasJoined`, `getOpenServer`,
`ServerTravel` or `connectToServer` call appears in it.

The Streamote sign-in page that appears on a profile without the role is a widget whose browser leg
never returns, so the modal waits indefinitely by design: no request, no error. Supplying
`roles: ["broadcaster"]` in the session data skips it and lands on the map picker.

Hosting itself is a boot URL (`GameDefaultMap` plus `LocalMapOptions=?game=Tag?listen?IsHost=true`);
the Haxe `connectToServer` builder cannot emit `?listen`, and `switchServerMap` appends only
`?game=`/`?variant=`.

## processUrl

Request: **two** arguments — the client `hns-ver` string (from the `hns-ver` command-line token, the
same value `buildConnectionURL` emits as `?Version=`) and the text after `-RunURL=`. Neither is read
back. The reply must be

```
Result.Success(UrlAction.UJoinGame({host, port, party, playerSession, gameSession}))
```

Literal wire form (`R6` is the back-reference token for the earlier empty `Y0:` string):

```
nwY12:model.ResultY7:Success:1wY23:appserver.api.UrlActionY9:UJoinGame:0oY4:hostY9:127.0.0.1Y4:porti7777Y5:partyY0:Y13:playerSessionY8:client-1Y11:gameSessionR6g
```

- `port` must be a Haxe **Int** (`i7777`). `FUN_14055b750` unboxes ints/floats/bools and falls back to
  `0`.
- The other four fields must be **Strings**. A missing field does not throw: `getField` returns null,
  `Std.string(null)` is `"null"`, `Dynamic→Int(null)` is `0`, so a half-filled object travels to
  `null:0`.
- All five fields must be present even if unused; extra fields are ignored.
- `Result.Success` must wrap the enum; a bare `UrlAction` fails the `model.Result` cast.
- The wrapped value must be an `hx::EnumBase`. A `DataStoreUpdateResponse` — the generic fallback for
  an unknown op — makes the dynamic cast return null and the next instruction
  (`MOVSXD RCX,[RAX+0x1c]` at `0x1406724c4`) dereferences `0x1c`: access violation. An unimplemented
  `processUrl` crashes the client rather than being ignored.
- Both `w` and `j` enum forms work; `j` enforces arity, so it must declare `:1`.
  `haxe_ser.Unserializer` does not implement `w`, so round-tripping this reply through it raises
  `unknown token 'w'`.

### UrlAction dispatch

`FUN_140672250` switches on `action+0x1c` (jump table `0x140672e14`):

| tag | ctor | behaviour |
|---:|---|---|
| 0 | `UJoinGame` | sets `SLLocalPlayer` (`party`, `playerSession`, `gameSession`, `isHost=false`), then `connectToServer("<host>:<port>", kind, cb)` |
| 1 | `UNoGame` | error banner, `Result:ServerError` |
| 2 | `UHostConnected` | PGS party-join UI, no travel |
| 3 | `UAccessDenied` | error banner |
| 4 | `UGameForbidden` | error banner |
| 5 | `UExternalNotAllowed` | error banner |
| 6 | `UProcessed` | info dialog |

The travel kind is `"pvt_url"` when the `-RunURL=` value matched `^streamline:/+join/+game/+`, otherwise
`"url"`.

### The URL the client builds

`buildConnectionURL` (`FUN_1407a95b0`) appends, in order:

```
?IsHost=<bool>            (forced false by UJoinGame)
?TrackingSessionID=<id>
?Source=<kind>            (or ?variant=solo when kind=="solo")
?PlayerSessionID=<id>     (omitted when empty)
?Version=<build>          (omitted when empty)
?PartyID=<id>             (omitted when empty)
```

`?game=` and `?variant=` are emitted only by `switchServerMap`, the host/map travel path; a joining
client never produces them. No follow-up RPC follows; the next network activity is the UE game-port
connection. A failed connect logs `Error connecting to server <host>:<port>`
(`LoginGameMode.hx` line `0x312`) with no retry.

### The join-link crash

The correct reply reaches `UJoinGame` case 0, sets the local player and calls `connectToServer`, then
dies:

- the frame counter is frozen across `Response:` → banner → `gotoState Error` → fatal, so the fault is
  synchronous in the reply call stack, not a timer;
- the text is `Fatal error!` from `GErrorHist`, which `FWindowsErrorOutputDevice::HandleError` prints
  when no `UE_LOG(..., Fatal, …)` message was recorded — an unhandled native fault. Two Windows crash
  reports give exception `c0000005` with the fault in `combase` at `0x2a46a0`.

No `WaitingForURL` timer exists ([RuledOut](RuledOut#the-10-s-waitingforurl-timer)). Ruled out: skipping
`connectToServer` (file `0x671de4`), `gotoState(JoiningGame)` (file `0x67192d`) or the loading screen.
The tag-0 body skip at file `0x672214` is byte-valid; the more conservative equivalent target is
`0x671e36`. Remaining candidates are the `get_partyManager` derefs (`0x14067f4d2`, `0x14067f4d5`) and the
`gotoState` beacon send (`0x14067de73`, `0x14067de92`). The faulting instruction is **[UNK]**: the fault
has not been captured under a debugger.

A native `ClientTravel` call joins the same listen host without `processUrl`, `UJoinGame` or
`connectToServer` ([Joining](Joining#native-travel-abi)).

## Hosted / NoHost / Solo variants

The variant is `gameMode+0x1c`: `0=Hosted`, `1=NoHost`, `2=Solo`. It decides both the boot gate
([ListenHost](ListenHost#the-startplay-gate)) and the pre-login rules
([Joining](Joining#pre-login-checks-the-joiner-must-pass)).

| variant | host boot | join | notes |
|---|---|---|---|
| `Hosted` (0) | requires the `StartPlay` patch | accepted if a host player exists or the host-exists gate is patched | the variant a local listen host uses |
| `NoHost` (1) | `StartPlay` takes its second pass through the same dedicated gate | rejects `IsHost=true`, rejects when no host player exists, rejects a started match | the "no host" playlist; `?variant=nohost` |
| `Solo` (2) | compares against `NM_Standalone`, so a listen world still fails | n/a | offline map paths travel standalone instead of hosting |

`?variant=` is a URL option read by `StartPlay`; `?game=` selects the mode (`Tag`, …). The four MP
aliases in the config are `?game=` values, not variant tags — the enum has only the three members
above.

## Dedicated-server registration replies

Private-plane only: unreachable from a listen host (no private proxy,
[Architecture](Architecture#remoting-mounts)). The shapes served:

```
getCurrentIP          → configured public IP
getServerOptions      → {gameKind: KNoHost(2), partyID:"", hostToken:"", gsess:"", urlVisibility:"public"}
hostedServerHeartbeat → success
onEndMatch            → success
hostHasJoined         → success
serverEnvironment     → "local" (default), GUL_SERVER_ENV overrides
```

They close the GameLift-disabled path but create no server: the build has no server mode
([RuledOut](RuledOut#dedicated-server)).
