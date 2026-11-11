# Archives

Streamote (`streamote.tv`) was Streamline's separate Twitch web product: parties, wagers, polls, bingo, flash sales, rules, points, cosmetics. Game servers stopped 2018-04-26 (last play day 2018-04-19); `api.streamote.tv` is NXDOMAIN. Only Wayback captures of the site and JS bundles survive.

## Recovered sources

| id | source | establishes |
|---|---|---|
| S1 | `20160530062419 streamote.tv` | `apiRoot = https://api.streamote.tv/v1/`; socket endpoint (raw EC2 host + `?pgs=<JWT HS256 {purpose:"socket",version:2}>`); SSR store state |
| S2 | `main-798ee7d98d5f1bedb088.js` (2016-09-18) | config (`PGS_API_ROOT`, `PGS_FRONTEND_URL`, `PGS_PARTY_SIZE_MAX=15`, `PGS_IS_ONLINE_TIMELIMIT=60`); REST helper (`Authorization: Bearer`, JSON); party/wager/poll endpoints; analytics |
| S3 | `main-3613b09655280e820bd0.js` (2017-06-03) | `browserApiRoot`, `streamoteAppID=custom_tools`, broadcaster whitelist; role/impersonate/currency routes; `/socket/start` |
| S4 | `home-d3337d0cf1da1d3a1656.js` | party `{members, max_members, state ∈ {invite_only, open_subs, open}, owner, id, invites[].party_id}`; member `{id, display_name, source:"streamote"}` |
| S5–S11 | Streamline wiki | viewer flow, point values, bingo, packs, 25 `icon_game_mod_*` rules, party cap 15, spectate |
| S16 | exe strings | the same endpoint literals as the routes below |

## Recovered API surface

```
apiRoot   https://api.streamote.tv/v1/
auth      GET auth/twitch?redirect=<url>&ptid=<id>
envelope  {<plural(model)>: [{id, …}]}; Authorization: Bearer <access token>
config    partySizeMax 15, isOnlineTimeLimit 60, streamoteAppID custom_tools
economy   10000 start; points online 4 / offline 1; subscriber 100 / non-subscriber 25;
          follower 20 / 5; follow bonus 2000; subscribe bonus 50000
catalogue 69 game_data {id, name, group, type: mod|badge}
socket    <ec2-host>?pgs=<JWT {purpose:"socket",version:2}>
routes    parties/{id}[/join|/leave|/delete|/state|/max_size|/kick|/invites/decline]
          wagers/create, wagers/{id}/options/add, /betting/close, /score, /close, wagers/bets;
          polls/create, polls/updates, /close?cooldown=, /cancel; flash_sales/create, /update;
          bingos/create, bingos/{id}, scoreboards/create, scoreboards/{id}/update
```

No `api.streamote.tv` response was captured; body shapes come from JavaScript field access. Every route also occurs as an executable literal (S16).

## Cosmetics

Streamote payloads carry no cosmetic ids. Packs resolve client-side: `pack_list` and `getAllCosmeticsInPack` are in the executable; item ids (`item_cos_*`) are assets.

No commerce or entitlement backend is modelled. The official store is gone, so cosmetics are treated
as owned: the client applies whatever the entity data names, with no purchase check and no store
round-trip.

The HOME character is dressed by the patch set's `home-model` profile. Without it the cosmetics block
dresses the `head` component and the per-slot sync immediately clears it (`SetSkeletalMesh(null)` at
`0x1405E7BBF`), leaving 32 `No SkeletalMesh` warnings and no body.

The wardrobe list is `awardable ∪ inventory-owned`: 48 inventory entries out of 240 cosmetic ids in
the asset. The pack-reward walk (`pack_list` → `treasure` → reward → item) reaches 19 cosmetic ids, but
10 of those are already starting items and the other 9 are taunts, and the per-item test requires a
`CosmeticItemComponent` that the shipped item templates never carry (the components they do carry, such
as `ClothingComponent` and `TauntAnimationComponent`, derive from it, but the lookup matches the exact
class), so the reward branch adds nothing. The unpatched wardrobe is therefore the inventory's 48.
`all-cosmetics` swaps the inventory getter (file `0xA83E47`) so the list and the owned flag see all 240,
and includes the null-id guard so the slot pages open.

The asset carries 241 `item_cos_*` templates; the game's own list has 240, because one creator-promo item
(`item_cos_feet_24`, "OMGitsfirefoxx's Boots", with its own male/female meshes) is not in it. The patched
wardrobe therefore shows the listed 240, not 241.

Selecting an item used to crash: the click handler checks the clothing index against the list length
and then fetches the item without re-checking, so a stale or out-of-range index null-dereferences at
`+0x58`. `all-cosmetics-equip` installs two caves — the pick returns the game's own "nothing changed"
Result instead of faulting, and a listed item applies the entity the UI already holds.

The caves stop the crash, not the data gap. Opening CHARACTER -> TORSO on the unpatched client, or on a
build without the guard, produced a handled `getSingleton cannot get a null templateID` dialog. The empty id belongs to an unequipped slot that the preview apply visits without a non-empty
check; the `cosmetic_nullid` cave routes it to the game's own no-template path. With it the page opens
and lists its items.

The selection applies and persists: on the shipped build a pick changes the model and the choice
follows back through CHARACTER/INVENTORY to HOME. The dialog is the **post-apply refresh**: the applied
item is looked up again through the player's container by its instance id. A template singleton's
instance id is the fixed `__singleton__`, while the container holds the 48 starting items keyed by item
id, so the lookup misses and reports `Entity __singleton__ does not exist in collection`; the client
stays up.

A one-byte change makes a singleton's instance id its template id (`0x140894CD5`). With it, a catalogue
item the player does not own reports `Entity item_cos_torso_1 does not exist in collection`, while a
starting item — one of the 48 the player already owns — applies with **no dialog at all**. The lookup is
right; only those 48 items exist in the container. Creating the missing entry on the resolver's miss path
(`createByID` + `addEntity`, `0x141084D44`) exits the client on the pick, and the container's contents
come from the game's own `player` template asset rather than from the appserver reply, so the catalogue
cannot be added from the server.

The neck gap itself is content: the body skin around the neck comes from the torso item, and the default
`item_cos_torso_2` (punk vest) has none. The only skin torso, `item_cos_torso_1`, is a bare chest, so
making it the default changes the outfit rather than adding a neck to the vest. The resolver returns the
default map value verbatim (no ownership gate), so a swap is technically possible but not a fix; it is
deferred as a cosmetic-only change.

Selecting an item then applies the new model — a skin torso closes the neck gap — and the shipped
`all-cosmetics-equip` profile includes W6, so an owned item resolves and an unowned one reports itself.
The container is still the 48 starting items; extending it would mean changing the game's template asset
or creating the missing entities in the client, and the one creation site tried exits the client.

| domain | values |
|---|---|
| slots | `CosmeticSlot`, constructor order at `.rdata 0x3AF03A0`: None, Face, Hair, Hat, HatHair, Beard, Eyewear, Torso, Legs, Hands, Feet, Weapon, Boost, Taunt, AnimatedHat. Slot index 1 (Face) is the component tagged `head` |
| rarities | `rarity_common`, `rarity_uncommon`, `rarity_rare` |
| player storage | `PlayerCosmeticsComponent.equippedCosmetics` (`EnumValueMap`, `+0x20`), `defaultCosmetics` (`+0x10`), `requiredSlots` (`+0x18`) |
| inventory | `InventoryComponent`, 7 template properties ([Entities](Entities#component-construction)); `player` template `defaultCosmetics`/`requiredSlots` (9 each) |
| strings | `CustomizationComponent`, `applyCosmeticsForPlayer`, `cosmeticRepData`, `skinToneRepTID`; `equipCosmeticItems` reply discarded |

## The HOME model

```
HomeScreenPersistent.NativeConstruct  FUN_140632090
  pawn = GetOwningPlayerPawn()        FUN_14087e250
  if (pawn == null) → Error("No player pawn!") (HomeScreenPersistent.hx:33), return
  rotator = "ActorRotator" → sl.ui.customization.ActorRotator; rotator+0x18 = pawn
```

`Entry.umap` places `CustomizationPawn2` (`CustomizationPawn_C`, `AutoPossessPlayer`) with no `PlayerStart`; `MainMenuGameMode` sets it as `DefaultPawnClass`.

Appearance: `FUN_14079cf30` gets the component (`FUN_1405dfff0`) behind native gate `+0x81c` (`FUN_1402cf610`) → `FUN_1405e5110`: `skinTone` (`+0x18`), `equippedCosmetics` (`+0x20`) per `CosmeticSlot`, `gender` (`+0x10`) → `male_head01`/`female_head01` + AnimGraph. Callers: `SetPlayerDefaults` (`0x1407b14c5`), `onPlayerDataUpdated` (`0x14067ad19`), `onPlayerDataReceivedFromAppServer` (`0x140b828b6`). Ids resolve through `InventoryComponent`; empty slot → `Success(null)`; unresolvable id aborts the apply. `showHomeUI` reads `AdvancementComponent` only.

`applyCosmetics` runs once from `startAppServerSessionForDRM` before HOME exists; `GetPawn() == null` is silent, never retried. HOME logs 32× `LogSkinnedMeshComp:Warning: GetSocketByName(): No SkeletalMesh for CharacterMesh0`. The seven-value entity already carries a default body (`skinTone` + gender defaults, empty `equippedCosmetics`).

Levers: `GUL_TRACK_PUSH_PLAYER=1` re-pushes the entity once on the first post-`LoggedIn` tracking reply (`GUL_DSUR_B_OPS` needs `postTrackingInfo`); `GUL_USER_WATCH_STAMP=echo` delivers no update; `GUL_USER_WATCH_HOLD=<secs>` holds each poll. Four `postTrackingInfo` calls occur per login; that first reply is the last.

## What the mock serves today

| leg | reply | evidence |
|---|---|---|
| `/auth/check` | `body` JWT + account records | **O** |
| `/games/streamline/active_user` | `{"interval_sec": 30}` | **O** |
| `/users/<id>/updates/<n>` | user object, advancing `update_stamp`, `active_party: ""` | **O** |
| `/channels` | `{"live_channels": []}` | **O** |
| `/parties`, `/wagers`, `/games/*` | one generic `PGS_PARTY` blob | **O** path, **U** shape |
| `polls/create`, `channels/<c>/poll`, `/vote` | a real poll with options and a tally | **O** |
| `channels/<c>/mods`, `channels/<c>/mods/current`, `stream/profile` | the vote-free rotation, the current slot, and the profile | **O** |
| `/remoting-config` | session context instead of `{}` only with `GUL_RCONF=1` | **O** |
| `/auth/twitch`, `/_/callback` | no handler → `{}`; onboarding and link-account legs | **O** |

The stream routes answer regardless of `GUL_STREAM`; `GUL_STREAM=1` only adds the simulated live channel to the
`/channels` list the home menu renders.

## Open unknowns

1. Whether the party `state` machine (`invite_only`, `open_subs`, `open`) must be modelled for the client's party watcher, which starts only when `active_party` is non-empty (never sent by the mock).
2. Whether the re-push restores the mesh; no confirming run exists.
3. Real wager/poll/bingo JSON shapes; only JavaScript reconstruction exists, and no current flow exercises them.
