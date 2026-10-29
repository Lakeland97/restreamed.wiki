# Archives

Streamline's social layer was **Streamote** (`streamote.tv`), a separate web product by the same
studio. It is gone: the game's servers were switched off 2018-04-26, the last play day was
2018-04-19, and `api.streamote.tv` is NXDOMAIN. What survives is the Wayback Machine's capture of the
website and its JavaScript bundles. This page separates what was recovered from what was
reconstructed, and records why the cosmetic layer turned out not to block the HOME screen.

## What Streamote was

A Twitch-integrated viewer layer: parties, wagers, polls, bingo, flash sales, rules, points and
cosmetics. The studio described it in 2019 as "a backend and website" — a product distinct from
Streamline, not the game's appserver. Players joined a broadcaster's party from the web or from an
in-game preview strip, bet points on rounds, voted on rules, and earned packs.

## Recovered sources

| # | source | establishes | tag |
|---|---|---|---|
| S1 | `web.archive.org/web/20160530062419id_/http://streamote.tv/` | `apiRoot = https://api.streamote.tv/v1/`; socket endpoint (raw EC2 host + `?pgs=<JWT HS256 {purpose:"socket",version:2}>`); SSR store state | W |
| S2 | `cdn.streamote.tv/dist/main-798ee7d98d5f1bedb088.js` (2016-09-18) | config schema (`PGS_API_ROOT`, `PGS_FRONTEND_URL`, `PGS_PARTY_SIZE_MAX=15`, `PGS_IS_ONLINE_TIMELIMIT=60`); REST helper (`apiRoot` + path, `Authorization: Bearer <token>`, JSON); party/wager/poll action endpoints; analytics calls | W |
| S3 | `main-3613b09655280e820bd0.js` (2017-06-03) | later config (`browserApiRoot`, `streamoteAppID=custom_tools`, broadcaster whitelist); party role/impersonate/currency routes; `/socket/start` | W |
| S4 | `home-d3337d0cf1da1d3a1656.js` | party model usage: `members`, `max_members`, `state ∈ {invite_only, open_subs, open}`, `owner`, `id`, `invites[].party_id`; member `{id, display_name, source:"streamote"}` | W |
| S5–S11 | Streamline wiki pages (`Streamote.tv`, mini-games, Packs, Cosmetic Items, Rules, Exclusive Items, Join a Game) | viewer flow, point values, bingo, pack economy, 25 rules with `icon_game_mod_*` ids, party cap 15, spectate | W |
| S12 | alistdaily, 2016-09-08 | "the game uses TwitchID as its primary identification system" | W |
| S13 | prnewswire, 2019-11-19 | Streamote described as a backend + website by the studio | W |
| S14 | delistedgames, 2021-03-25 | shutdown dates | W |
| S15 | CDX query for `api.streamote.tv*` | **no captures** — no sample JSON responses exist publicly | W |
| S16 | exe strings | endpoint literals: `parties/create`, `wagers/create`, `wagers/betting/close`, `wagers/close`, `wagers/bets`, `polls/create`, `polls/close`, `polls/updates`, `bingos/create`, `flash_sales/create`, `/active_party/`, `users/`, `channels/`, `games/` | B |
| S17 | exe strings | `CosmeticSlot` constructors: AnimatedHat, Beard, Eyewear, Face, Feet, Hair, Hands, Hat, HatHair, Legs, None, Torso; `rarity_common`, `rarity_uncommon`, `rarity_rare`; `pack_list`, `getAllCosmeticsInPack`, `item_cos_*` ids | B |
| S18 | `templates.tplc` decode | `player` template's `defaultCosmetics` (9 ids) and `requiredSlots` (9 values) | B |
| S19 | `FUN_140632090` | HOME widget takes the **local pawn**; on null logs `No player pawn!` and skips; else binds `ActorRotator+0x18 = pawn` | B |
| S20 | `runtime/POST_LOGIN_MENU.md` | `showHomeUI` reads the session entity for `AdvancementComponent` only; errors discarded | B |
| S21 | exe strings | `CustomizationComponent`, `applyCosmeticsForPlayer`, `cosmeticRepData`, `skinToneRepTID`; pawn `/Game/Blueprints/Pawns/PlayerPawn` | B |
| S22 | `runtime/EQUIP_COSMETIC_SCHEMA.md` | `equipCosmeticItems` reply is discarded (only the tag is read) | B |

Negative results worth keeping: no GitHub repo or gist implements Streamote; `api.streamote.tv` was
never archived; the current `streamote.tv` (2025–2026) is an unrelated Vietnamese gambling SEO
domain and must not be used.

## Recovered API surface

From the archived SSR state and bundles:

```
apiRoot        https://api.streamote.tv/v1/
auth           GET  auth/twitch?redirect=<url>&ptid=<id>
envelope       {<plural(model)>: [{id, …}]}
               Authorization: Bearer <access token>
config         partySizeMax 15, isOnlineTimeLimit 60, streamoteAppID custom_tools
economy        starting_balance 10000
               viewer points: online 4 / offline 1
               subscriber 100 / non-subscriber 25
               follower 20 / 5, follow bonus 2000, subscribe bonus 50000
catalogue      69 game_data entries {id, name, description, group, type: mod|badge}
socket         <ec2-host>?pgs=<JWT {purpose:"socket",version:2}>
routes         parties/{id}[/join|/leave|/delete|/state|/max_size|/kick|/invites/decline]
               wagers/create, wagers/{id}/options/add, /betting/close, /score, /close
               wagers/bets?per_page=…
               polls/create, polls/updates, /close?cooldown=, /cancel
               flash_sales/create, /update
               bingos/create, bingos/{id}, scoreboards/create, scoreboards/{id}/update
```

Every one of those paths also exists as a literal in the executable (S16), which is what ties the
archived web client to the shipped game.

**No request/response JSON for `api.streamote.tv` exists anywhere.** Every body shape in this
section is reconstructed from JavaScript field access, not observed. That distinction matters: the
mock's party/wager/poll replies are a single generic blob precisely because the real shapes are
unknown.

## Cosmetics are not a Streamote problem

Streamote payloads contain no cosmetic item ids. Packs resolve **client-side**: `pack_list` and
`getAllCosmeticsInPack` are in the executable, and item ids (`item_cos_*`) are assets. The cosmetic
domain the client recognises:

| domain | values |
|---|---|
| slots | 12 `CosmeticSlot` constructors (AnimatedHat, Beard, Eyewear, Face, Feet, Hair, Hands, Hat, HatHair, Legs, None, Torso) |
| rarities | `rarity_common`, `rarity_uncommon`, `rarity_rare` |
| player storage | `PlayerCosmeticsComponent.equippedCosmetics` (`EnumValueMap`, `+0x20`), `defaultCosmetics` (`+0x10`), `requiredSlots` (`+0x18`) |
| inventory | `InventoryComponent` with item entries and 7 template properties ([Entities](Entities#component-construction)) |

So adding a cosmetics REST endpoint, a catalogue entity or a speculative `refreshPlayer` payload is
not supported by evidence. The HOME screen does not need any of it.

## The HOME model

The home-screen model is the **local pawn**, not a server-side render:

```
HomeScreenPersistent.NativeConstruct  FUN_140632090
  pawn = GetOwningPlayerPawn()        FUN_14087e250
  if (pawn == null) → Error("No player pawn!") (HomeScreenPersistent.hx:33), return
  rotator = child "ActorRotator" dyn-cast to sl.ui.customization.ActorRotator
  rotator+0x18 = pawn
```

`UI_HomePersistent` imports only `Component_Actor_Rotator` + `Component_Home_PlayerInfo`, and the
latter is text-only (name, level, currency, level icon). The pawn comes from content: `Entry.umap`
names `MainMenuGameMode`, a placed `CustomizationPawn2` (`CustomizationPawn_C`) with
`AutoPossessPlayer`, and **no** `PlayerStart`; `MainMenuGameMode` sets
`DefaultPawnClass = CustomizationPawn_C`.

Appearance is applied by the pawn's `CustomizationComponent`:

```
FUN_14079cf30  get component (FUN_1405dfff0) + native gate +0x81c (FUN_1402cf610)
               → FUN_1405e5110
FUN_1405e5110  PlayerComponent.skinTone  (+0x18)
               PlayerCosmeticsComponent.equippedCosmetics (+0x20), per CosmeticSlot
               PlayerComponent.gender    (+0x10) → male_head01/female_head01 + AnimGraph
```

Callers of the apply path: `SetPlayerDefaults` (`0x1407b14c5`, entity by IID),
`LoginGameMode.onPlayerDataUpdated` (`0x14067ad19`, pushed entity), and
`onPlayerDataReceivedFromAppServer` (`0x140b828b6`). Equipped ids resolve through the player's own
`InventoryComponent`; an empty slot yields `Success(null)`, an unresolvable id aborts the whole
apply.

The observed symptom is a timing gap, not missing data: `applyCosmetics` runs **once** from
`startAppServerSessionForDRM` before HOME exists, its `GetPawn() == null` branch is silent and is
never retried, and the HOME log carries 32× `LogSkinnedMeshComp:Warning: GetSocketByName(): No
SkeletalMesh for CharacterMesh0`. The seven-value entity already carries enough for a default body
(`skinTone` + gender via the constructor defaults, empty `equippedCosmetics`).

Three mock levers exist for a re-push, all opt-in:

| knob | effect |
|---|---|
| `GUL_TRACK_PUSH_PLAYER=1` | re-push the player entity once, on the first post-`LoggedIn` tracking reply (branch-B update; `GUL_DSUR_B_OPS` must include `postTrackingInfo`) |
| `GUL_USER_WATCH_STAMP=echo` | answer with the requested stamp, so no update is delivered |
| `GUL_USER_WATCH_HOLD=<secs>` | hold each watch poll |

R998: the re-push fires too early — the client makes exactly four `postTrackingInfo` calls per login
(Handshaking, CheckingAuth ×2, …) and there is no later call, so the first post-`LoggedIn` tracking
reply is the last opportunity.

## What the mock serves today

| leg | reply | evidence |
|---|---|---|
| `/auth/check` | JSON with a `body` JWT + account records | **O** |
| `/games/streamline/active_user` | `{"interval_sec": 30}` | **O** |
| `/users/<id>/updates/<n>` | one user object, advancing `update_stamp`, `active_party: ""` | **O** |
| `/channels` | `{"live_channels": []}` | **O** |
| `/parties`, `/wagers`, `/polls`, `/games/*` | one generic `PGS_PARTY` blob | **O** path, **U** shape |
| `/remoting-config` | session context only with `GUL_RCONF` | **O** |
| `/auth/twitch?…&redirect=…/dashboard` | no handler → `{}` catch-all; this is the **onboarding** leg opened in the system browser, so its reply is inert | **O** |
| `/_/callback?token=…` | no handler; link-account popup leg, click-only | **O** |

The Twitch onboarding URL is a `ShellExecuteW` browser launch with no result; the link-account popup
uses `/_/callback?token=…`. Neither is needed for login or HOME.

## Open unknowns

1. Whether Streamote's party `state` machine (`invite_only`, `open_subs`, `open`) has to be modelled
   for the client's party watcher. The watcher only starts when `active_party` is non-empty, which
   the mock never sends.
2. Whether a lost/timed-out challenge sets `PlayedTutorial` (derived from the type-2 branch, not
   observed) ([Offline](Offline#one-shot-behaviour)).
3. Whether the re-push actually restores the mesh; the guest was unreachable for the confirming run.
4. The real shapes of the wager/poll/bingo JSON. No capture exists; they can only be reconstructed
   from JavaScript, and nothing in the current client flow exercises them.

## Evidence

`runtime/ARCHIVE_RESEARCH.md` §1–§9, `runtime/HOME_MODEL_TRACE.md`,
`runtime/EQUIP_COSMETIC_SCHEMA.md`, `runtime/TWITCH_AUTH_LEG.md`,
`runtime/PGS_WATCHER_SCHEMAS.md`, `MODLOG.md` R995–R998.
