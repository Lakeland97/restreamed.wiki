# Matchmaking

There are three routes into a map, and only one of them involves the appserver:

| route | entry | server needed | state |
|---|---|---|---|
| practice / challenge / tutorial | WELCOME modal → local `ClientTravel` | none | works, one-shot ([Offline](Offline)) |
| quickmatch | PLAY → FIND MATCH → `getOpenServer` → `connectToServer` | a game server at the returned `host:port` | reply correct, no server exists |
| join link | `-RunURL=streamline://join/game/…` → `processUrl` → `UJoinGame` → `connectToServer` | a game server at the returned `host:port` | reply correct, client crashes after delivery |

Matchmaking never returns a map name. The appserver's only address output is `host:port`; the map
comes from the game server.

## getOpenServer

Chain: `HomeMenu.onPlay → hn_play → hn_join → onQuickmatch → startQuickMatch` → sends
`getOpenServer(version, region)`.

Reply type: `Result.Success(OpenServerResponse.OSServer({host, port, party, playerSession,
gameSession}))`. `OSDisabled` and `OSNoFreeServers` are **success-carried variants**, not errors, so
a wrong constructor silently changes navigation rather than failing.

After a successful reply the client enters `JoiningGame`, sets the party, and calls
`connectToServer("<host>:<port>", "quickmatch")`. With `party=""` no party watcher starts. The mock
returns `127.0.0.1:7777`.

There is no entry-path `quickmatchDisabled` gate in the client: setting the handshake flags true
does not remove the button, and setting them false is not what enables it.

### Why the PLAY button is not enough

The shipped `HomePlayMenu` has no `hn_play` widget: `hn_play` has 0 assets in 10,291 pak entries,
and every `hn_*` / `gn_tutorial_*` binding name is absent from all 7,250 assets. PLAY's fallback
looks up `hn_play`, fails, and never calls the solo helper. FIND MATCH and NEW MATCH do exist on the
PLAY page. On a fresh profile the WELCOME modal is the working entry, and its buttons travel without
closing it ([Offline](Offline#the-welcome-modal)).

UI automation was tried and is unreliable: synthetic mouse events do not reach Slate (R1001), and
scheduled-task coordinates are not client-relative, so clicks land on the wrong widget (one attempt
opened the Quit Game confirmation). In-process native calls replaced UI automation
([Joining](Joining#native-travel-abi)).

## processUrl

`processUrl` is the join-link op. Request: **two** arguments — the client `hns-ver` string (from the
`hns-ver` command-line token, the same value `buildConnectionURL` emits as `?Version=`) and the text
after `-RunURL=`. Neither is read back, so the mock does not have to validate them. The reply must be

```
Result.Success(UrlAction.UJoinGame({host, port, party, playerSession, gameSession}))
```

Literal wire form (the mock's current output; `R6` is a back-reference to the earlier `Y0:`):

```
nwY12:model.ResultY7:Success:1wY23:appserver.api.UrlActionY9:UJoinGame:0oY4:hostY9:127.0.0.1Y4:porti7777Y5:partyY0:Y13:playerSessionY8:client-1Y11:gameSessionR6g
```

Requirements that are easy to get wrong:

- `port` must be a Haxe **Int** (`i7777`). `FUN_14055b750` unboxes ints/floats/bools and falls back
  to `0`.
- The other four fields must be **Strings**. A missing field does not throw: `getField` returns
  null, `Std.string(null)` is `"null"`, `Dynamic→Int(null)` is `0`, so a half-filled object travels
  to `null:0`.
- All five fields must be present even if unused; extra fields are ignored.
- `Result.Success` must wrap the enum. A bare `UrlAction` fails the `model.Result` cast.
- The wrapped value must be an `hx::EnumBase`. Passing a `DataStoreUpdateResponse` — what the mock's
  generic fallback returns for an unknown op — makes the dynamic cast return null and the next
  instruction (`MOVSXD RCX,[RAX+0x1c]` at `0x1406724c4`) dereferences `0x1c` → access violation. An
  unimplemented `processUrl` crashes the client rather than being ignored.
- Both `w` and `j` enum forms work; `j` additionally enforces arity, so it must declare `:1`.
- The repo's `haxe_ser.Unserializer` does not implement `w` (it reads captured requests), so
  round-tripping this reply through it raises `unknown token 'w'`. That is a tool gap, not a wire
  problem.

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

The travel kind is `"pvt_url"` when the `-RunURL=` value matched `^streamline:/+join/+game/+`,
otherwise `"url"`.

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

`?game=` and `?variant=` are only emitted by `switchServerMap`, i.e. the host/map travel path. A
joining client never produces them. No follow-up RPC follows: after `connectToServer` the next
network activity is the UE game-port connection. A failed connect logs
`Error connecting to server <host>:<port>` (`LoginGameMode.hx` line `0x312`) with no retry.

### The join-link crash

With the correct reply the client reaches `UJoinGame` case 0, sets the local player, and calls
`connectToServer`. It then dies:

- six captured runs: `processUrl` is sent **9.7–11.3 s** after `URL found`, versus 0.4–1.7 s for the
  same beacons on a normal login;
- the fatal lands 1.8–3.2 s after the delivered reply;
- the frame counter is frozen at 139 across `Response:` → banner → `gotoState Error` → fatal, so the
  fault is synchronous in the reply call stack, not a timer;
- the text is `Fatal error!` from `GErrorHist`, which `FWindowsErrorOutputDevice::HandleError`
  prints when no `UE_LOG(..., Fatal, …)` message was recorded — an unhandled native fault. Two WER
  reports: `c0000005`, `combase 0x2a46a0`.

The "10 s WaitingForURL timer" hypothesis is **false**: `SLHelpers.delay` has 16 call sites (1, 2, 4,
10, 15 s), but neither `checkForUrlRequest` (`0x140675530`) nor `gotoState` (`0x14067d2d0`) arms one;
the only 2 s timer is gated by state mask `0x1920`, which excludes `WaitingForURL`. The 10 s is a
delayed *send* on the join path only.

Ruled out as the cause: skipping `connectToServer` (file `0x671de4`), skipping
`gotoState(JoiningGame)` (file `0x67192d`), skipping the loading screen — all still fatal ~12 s after
`URL found`. The tag-0 body skip at file `0x672214` (published as `UJOINGAME_CRASH.md` §6.1) is
byte-valid; the more conservative equivalent target is `0x671e36`. Remaining candidates are the
`get_partyManager` derefs (`0x14067f4d2`, `0x14067f4d5`) and the `gotoState` beacon send
(`0x14067de73`, `0x14067de92`). A LocalDumps dump of that crash is still missing.

## Hosted / NoHost / Solo variants

The variant is `gameMode+0x1c`: `0=Hosted`, `1=NoHost`, `2=Solo`. It decides both the boot gate
([ListenHost](ListenHost#the-startplay-gate)) and the pre-login rules
([Joining](Joining#pre-login-checks-the-joiner-must-pass)).

| variant | host boot | join | notes |
|---|---|---|---|
| `Hosted` (0) | requires the `StartPlay` patch | accepted if a host player exists or the host-exists gate is patched | the variant a local listen host actually uses |
| `NoHost` (1) | `StartPlay` takes its second pass through the same dedicated gate | rejects `IsHost=true`, rejects when no host player exists, rejects a started match | the "no host" playlist; `?variant=nohost` |
| `Solo` (2) | compares against `NM_Standalone`, so a listen world still fails | n/a | used by the offline map paths, which travel standalone instead of hosting |

`?variant=` is a URL option read by `StartPlay`; `?game=` selects the mode (`Tag`, …). The four MP
aliases in the config are `?game=` values, not variant tags — the enum has only the three members
above.

## Dedicated-server registration replies

The private-plane contract is implemented but unreachable from a listen host (no private proxy).
For completeness, the shapes the mock serves:

```
getCurrentIP          → configured public IP
getServerOptions      → {gameKind: KNoHost(2), partyID:"", hostToken:"", gsess:"", urlVisibility:"public"}
hostedServerHeartbeat → success
onEndMatch            → success
hostHasJoined         → success
serverEnvironment     → "local" (default), GUL_SERVER_ENV overrides
```

They close the known GameLift-disabled failure path. They do not create a server: the build has no
server mode ([RuledOut](RuledOut#dedicated-server)).

## Evidence

`runtime/PROCESSURL_JOIN.md` §0–§6, `runtime/MATCHMAKING_TRACE.md`,
`runtime/PLAY_BUTTON_GATING.md`, `runtime/HOME_PLAY_BUTTON.md`, `runtime/WAITURL_CRASH.md`,
`runtime/DS_RPC_SCHEMAS.md`, `runtime/MP_SERVER_STATIC.md`,
`MODLOG.md` R947, R953–R957, R971, R992–R994, R1000, R1001, R1003–R1005.
