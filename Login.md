# Login

Login is solved. A patched client plus an appserver that answers the handshake reaches a live
`LoggedIn` player and a rendered HOME screen. This page records the state machine, the two reply
shapes that cause the most dead ends, the DRM gate, the session context, and the exact working
configuration.

## State machine

`LoginGameMode` is a Haxe class with a `LoginState` enum. The enum instances are interned: each is
held in a static, and the eight addresses below are those statics in the image (consecutive
8-byte entries, one per state). That each static is filled at class initialisation is **inferred**
from the layout; the addresses themselves are read from the image.

| state | static |
|---|---|
| `CheckingAuth` | `0x143bc6a70` |
| `Handshaking` | `0x143bc6a80` |
| `JoiningGame` | `0x143bc6a88` |
| `LoggedIn` | `0x143bc6a90` |
| `StartingAppServerSession` | `0x143bc6ab0` |
| `WaitingForAuth` | `0x143bc6ab8` |
| `WaitingForHost` | `0x143bc6ac0` |
| `WaitingForURL` | `0x143bc6ac8` |

`gotoState` (`FUN_14067d2d0`) writes the state to `lgm+0x418`, logs, runs the party-owner check and
posts a `login_state` beacon to `postTrackingInfo`. The beacon is why the appserver sees
`Handshaking`/`CheckingAuth` several times per attempt: they are state transitions, not retries.

Observed sequence with the working replies:

```
gotoState Handshaking            → POST doHandshake
gotoState CheckingAuth           → POST postTrackingInfo (login_status beacon)
gotoState StartingAppServerSession → POST startSession
                                 → LoginGameMode.hx:937: Using DRM: FakeID(restrea1).
                                 → gotoState LoggedIn
                                 → POST /games/streamline/active_user
                                 → GET /channels, GET /users/devuser/updates/N (long-poll)
```

`LoggedIn → menu` is unconditional: `setState(LoggedIn)` calls the heartbeat, `checkForUrlRequest`
and `showHomeUI`; no reply field and no saved config is consulted. `showHomeUI` reads the session
player's `AdvancementComponent` and **discards** a failure, so a missing advancement record cannot
block the menu.

## Handshake shapes

`doHandshake` returns a 25-field config object. Fields that mattered:

| field | requirement |
|---|---|
| `api`, `privateApi`, `configApi` | base URLs used for the three mounts |
| `privateApiKey` | `community-key` in the working configuration |
| `pgsServer`, `pgsFrontend` | **URL prefixes** — must end in `/`; the client appends `auth/check?state=…` without inserting a separator. A bare `host:port` builds `…:8096auth/check`, libcurl never connects, and the client parks in `checking credentials` with nothing on the wire |
| `m_drm` | a `DRMType` **enum instance**, not a bool: `0=Steam`, `1=Twitch`, `2=PGSDev`, `3=FakeID`. `FakeID` declares **one** argument (`restrea1`) |
| `serverEnvironment` | `local` in the working configuration; also bypasses the "No game session ID was provided" pre-login check |
| `availableRegions` | `["us-east-1"]`; `[]` and a single string were both tested and neither is the gate |
| `quickmatchDisabled`, `disableQuickmatch` | both false in the working config |

Two reply-shape failures account for most of the dead ends:

1. **Bare `DataStoreUpdateResponse` as value 2.** The reply must be `[null][Result]`; a bare DSUR
   makes the client's second read step past the body and report `LoginGameMode.hx:403: Invalid
   char`. Several ops carried this defect at once ([Protocol](Protocol#reply-envelope-two-values)).
2. **A `V` declaration with `base = 0`.** `FUN_141036c60` walks the base chain while
   `type+0x40 == 0 && type+0x48 == 0`; a base of 0 on a fresh table walks the declaration itself
   for ever. The symptom is a silent CPU spin with no log line and no request. `base = -1` is the
   walk's exit sentinel and is what every accepted reply uses (`i-1`).

The enum argument order in validation messages is reversed relative to the source expression:
"expected 0, got 1" meant *we sent 0 args and the class declares 1*. That inversion is the usual
wrong reading of the `DRMType.FakeID` failure ([Protocol](Protocol#enum-wire-encoding)).

## DRM

`getDRM` (`FUN_1407a9ec0`, log line `h:615`) has exactly two failure strings:

- `Could not verify Steam identity.` (`0x142ea7ea8`)
- `Could not find identity neither through Steam nor Twitch` (`0x142ea7ed8`)

Both are wrapped `Result:AuthError`; the login banner (`h:472`) renders **any** AuthError as
"Streamline must be run online through Steam or Twitch Launcher". That sentence does not exist in
the executable (0 ASCII, 0 UTF-16) and occurs 13 times in the pak — it is UI string-table text, not
the check's message.

What `getDRM` reads: a cached value at `this+0x138`, then the `"Steam"` subsystem →
`GetIdentityInterface` → `GetAuthToken` → Steam `DRMType`; otherwise `twitch::TwitchManager` whose
`+0x78` Fuel session must parse → Twitch `DRMType`. `-NOFUEL` skips the Twitch leg, which is why an
unpatched client always lands on `h:615`.

`FakeID` is never a detector output. `h:937` (`FUN_14067e510`, `Using DRM: ` @ `0x142e6a9c0`) prints
only for a `DRMType` with ctor ≠ 0/1; the FakeID builder `FUN_140d170c0` (ctor 3) is referenced only
from the hxcpp class table, i.e. reachable by deserialisation. The working patch therefore places a
code cave in unused padding at the end of `.text` (VA `0x142cc2d95`) that calls `FUN_140d170c0` with
the token `restrea1`, wraps the result in `Result.Success` (`FUN_1408ebf00`) and jumps to `getDRM`'s
success epilogue at `0x1407aa06e`; three entry points (`0x1407aa002`, `0x1407aa07e`, `0x1407aa09b`)
are redirected into it with a 5-byte jump. The constructor's argument is the literal `restrea1`,
which is why the accepted log line reads `Using DRM: FakeID(restrea1)`.

### The PE checksum

Empirically: patching the installed executable without recomputing its optional-header checksum
produced `AuthError: Streamline must be run online through Steam or Twitch Launcher`; recomputing it
made the **identical bytes** log `Using DRM: FakeID(restrea1)`. The checksum is the MS algorithm:
zero `PE+0x58`, 16-bit LE sum with carry fold, add the file length once.

That causal claim is **confounded** and should not be repeated as fact:

- The retail executable's own stored checksum is `0x03ef67ae`, which is `0x2a9c` **below** the
  content-derived `0x03ef924a`. A `stored == computed` gate would reject retail itself.
- No code consumes the field: the only PE-header parsers in the image are CRT `_ValidateImageBase`
  (`0x1428cf430`) and startup (`0x1428ce96c`); the user-mode loader does not check it.
- A body scan of the eight DRM/login functions finds no module path, checksum read, image hash,
  `WinVerifyTrust`, appmanifest or registry access.

So the gate is **launcher identity, file-blind**: a renamed copy passes whenever the process carries
a Steam token, a Fuel session, or the FakeID cave, and an unidentified executable fails regardless of
its name. "Patch in place with a backup, then recompute the checksum" remains good hygiene (one
canonical build, easy restore), not a gate requirement. The one unresolved question is whether the
server-supplied `m_drm` can reach `h:937` despite the cache/refresh flag.

## Session context

`startSession` must satisfy two lookups: `accounts` and then the player by `playerIID`. The context
that does it is the **eight** fields the client's own builder `FUN_140d36830` names, stored at
`service+0x10`:

```
m_accounts        array of account records
sessionID
m_providerString
timeOffset
playerIID
accountID
displayName
trackingID
```

(`pgsToken` appears in the same builder's field set and in earlier lists as a ninth field; the
working payload carries a JWT there and the listen path does not read it.)

Accessors: `getContext` `FUN_140d36590` (`+0x10`), `isPlayerLoaded` `FUN_140d36620` (`+0x20`,
context present **and** `playerIID` non-null), `getPlayer` `FUN_140d36680` (`+0x28`,
`getLoadedPlayerByIID(playerIID)`), `setPlayer` `FUN_140d367b0` (`+0x30`) — which assigns a random id
to a field-less object and **stores nothing**.

Rules recovered by observing which context the client accepts:

- **Send no more than the eight.** A context that also carried the player record's fields
  (`appAccountID`, `appProvider`, `pgsPlayerID`, `pgsPlayerToken`, `playerSessionID`,
  `gameSessionID`, `isHost`, `hideHUD`, `pgsExternalMode`, `extraLoginOptions`, level fields) made
  the client desynchronise by one token and report `Enum not found t1` — the reported name slid with
  whatever the stream put next. The minimal eight cleared it (`GUL_CTX_MINIMAL`).
  The transition is a clean discriminator: minimal context changed `accounts not in the datastore`
  into `devuser not in the datastore`, i.e. the account lookup was satisfied and the client moved to
  the next blob.
- **`provider` must be an `AccountProvider` enum instance.** The recovered constructor set is
  `{Fake, Twitch}`; sending the string `"twitch"` fails the cast and the client throws natively
  later. The working config sets `GUL_CTX_PROVIDER_ENUM=1` with `GUL_CTX_PROVIDER_IDX=2`; the
  appserver's own comment maps `0=Fake, 1=Steam, 2=Twitch` while the recovered set has no `Steam`
  member, so the index table is **not settled** — only the accepted behaviour is.
- **Emit `i0` for zero, not `z`.** The serializer's `z` token inside an object the client parses
  shifted its read by one. Every previously working reply used `i0` (the DSUR's hardcoded
  `i-1:i0:i0:`). `GUL_SER_Z=1` restores the old form for A/B tests.
- **String back-references are order-sensitive.** See [Protocol](Protocol#string-table); the
  `accounts` key was a two-entry table shift, not a key.

## The last native throw

With components constructed and the context accepted, one native fault remained:
`Result:UnknownError: …` ending in a Haxe-generated throw on `LoggedInPlayer.accountProvider` being
null. The fix was the provider **enum** above. `accountProvider` is the one hard null gate; other
null `PlayerComponent` fields are not menu gates.

## Working configuration

These are reply-shape settings of `mock_appserver.py`:

```
GUL_DSUR_B_OPS=startSession
GUL_DSUR_HX=1
GUL_DSUR_HX_TEMPLATE=1
GUL_DSUR_HX_PURPOSE=game
GUL_DSUR_HX_TAIL=0
GUL_IID=devuser
GUL_IID_TEMPLATE=player
GUL_IID_TEMPLATE_BLOB=player
GUL_CTX_PROVIDER_ENUM=1
GUL_CTX_PROVIDER_IDX=2
GUL_USER_POLL_DELAY=10
GUL_M_DRM=3
```

Entity body served to the client:

```
["devuser", "player", {}, null, null, null, ""]
```

The seventh value empty forces construction of the five components the `player` template declares;
a non-matching `componentHash` takes the construction path
([Entities](Entities#template-resolution)). The user watcher must return a non-empty `users[0]` with
`update_stamp` and `active_party`; an empty list is an error loop.

## Post-login behaviour

- `checkForUrlRequest` (`LoginGameMode.hx:712/722`) logs `Checking for autojoin request...` and
  `No SL URL command line entries found.`; it enters `WaitingForURL` only when a `-RunURL=` exists.
- The menu is a passive view. The automatic network set is: `active_user` heartbeat, the user
  long-poll, `channels`, the `postTrackingInfo` beacon, and the external Twitch check.
- `Requesting...` is never emitted after `LoggedIn`; those states belong to user actions.
- The stale `Connecting to service...` label is the `Handshaking` status widget. Pressing Escape
  after `LoggedIn` clears it; it is not a service failure.
- The optional party watcher starts only if the user-update object carries a non-empty
  `active_party`. The appserver sends `""`, so it never starts.

## Failure catalogue

| Symptom | Cause | Resolution |
|---|---|---|
| `Invalid char`, `LoginGameMode.hx:403` | reply is a bare DSUR, or the second envelope value is missing | `[null][Result]` envelope |
| silent CPU spin, no request | `V` declaration with `base = 0` | `i-1` base sentinel |
| `Invalid enum format` / `Invalid char` at the decl boundary | wrong field count or length prefix | raw-digit count, correct `Y<len>:` |
| `accounts not in the datastore` | datastore lookup miss; often a string-table shift, not a missing blob | fix emission order ([Protocol](Protocol#string-table)) |
| `Enum not found t1` | extra context fields desynchronise the parse | minimal eight-field context |
| `AuthError` banner | no launcher identity or no DRM cave | inject FakeID, keep one canonical build |
| parks at `checking credentials`, no request | `pgsServer` lacks a trailing `/` | serve a URL prefix |
| user watcher restarts every 10 s | empty `users` array | non-empty `users[0]` with advancing `update_stamp` |
| `PGSManager.hx:257 … malformed response` | `active_user` reply lacks numeric `interval_sec > 0` | `{"interval_sec": 30}` |

## How this was established

The state machine, the statics, the `getDRM` branches and the session accessors are read from the
shipped image at the addresses named above. Every reply requirement here was accepted by the
client's own parser at least once; the acceptance evidence is the quoted log line or the request on
the wire, and each failure row names the client message it replaces. Open question: whether the
handshake `m_drm` field can reach `h:937`.
