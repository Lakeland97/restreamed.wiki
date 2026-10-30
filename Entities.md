# Entities

The client's data model is `model.entity.ModelEntity`: a named object with a template ID, a
property bag, and a component array. Entities reach the client only as **branch-B pushes** — the
`updatedEntities` elements of a `DataStoreUpdateResponse`. The session datastore then serves them by
key. This page covers the wire body, the template mechanism, and the component construction path.

## The seven-value body

`ModelEntity.hxUnserialize` (`FUN_1408953f0`) reads exactly **seven** top-level values:

| # | value | stored at | note |
|---:|---|---|---|
| 1 | `instanceID` (String) | `+0x10/+0x18` | inline String; the entity's name and datastore key |
| 2 | `templateID` (String) | `+0x28/+0x30` | e.g. `"player"`, `"account"` |
| 3 | StringMap | `+0x38` | property bag; `{}` is safe |
| 4 | value | `+0x78` | used only through a guarded virtual call for a length |
| 5 | `ModelEntityEvent` | `+0xA0/+0xA8` | walked list, null-guarded |
| 6 | count-like value | — | read, not obviously used |
| 7 | String | `+0x50/+0x58` | the entity's stored `componentHash` |

`+0x40` is a one-byte bool written by the awaken path; `+0x48` is the component `Array`, which is
**not** part of the wire body and is initialised empty.

Working body:

```
["devuser", "player", {}, null, null, null, ""]
```

The seventh value controls template resolution (below). It must be a String, not null, because it
goes through the `StringData` extractor `FUN_14053d960`; the empty string is the safe filler. Values
appended after the seventh (the appserver's `GUL_DSUR_HX_TAIL`) cannot supply the hash — use
`TAIL=0`.

The arity was measured, not guessed: append a generous filler of empty strings and the client
reports `Invalid class data for instance of model.entity.ModelEntity at pos N` instead of `Invalid
char g`; N minus the known values gives the count. Seven, then `g`
([Protocol](Protocol#hxinflate)).

## Store semantics

`model.db.SessionDataStore` is a named blob store (`getBlob`, `hasBlob`, `createBlob`, `setBlob`,
`listenForChanges` over `m_cache`). Facts that constrain payload design:

- There is **no local entity factory**. `createBlob` (`FUN_140c105b0`) and `setBlob`
  (`FUN_140c10700`) only store caller objects and reject duplicates/nulls; the read path is a map
  lookup. Only the branch-B push creates a `ModelEntity`.
- A miss is reported as `<key> not in the datastore` (`FUN_140c10400` builds the message from the
  key; the literal has a leading space, so the phrase is never one literal in `.rdata`).
- The key for the player is its `playerIID`, and the client asks for it **after** `accounts`:
  the observable progression was `accounts not in the datastore` → `devuser not in the datastore`,
  which is a clean confirmation that the first lookup succeeded.
- `accounts` was never a literal blob key requirement; it was an artefact of a two-entry
  string-table shift in an early reply ([Protocol](Protocol#string-table)).

## Templates

Templates are client assets, not server data. `Generated/templates.tplc` decodes through the file's
shared type cache; the decoder finds 1,439 template IDs.

| template | file offset | length | `componentHash` | definitions |
|---|---:|---:|---|---|
| `account` | `0x3059D` (198,045) | 36 | `ab4939221e37ec0a4fc6c99fbde9012b529fa951` | `AccountComponent` (autoConstruct, empty `templateData`) |
| `player` | `0x305C1` (198,081) | 4,296 | `328fadb2c851af2a4118350bb22021f0756a5a8c` | five components (below) |

The hashes are **radix strings**, not literal bytes: the payload references node 4040, whose chain is
`4039:"3"` → `4040:"28fadb2c851af2a4118350bb22021f0756a5a8c"`. A byte search for the hash text
finds nothing, so a decoder that searches for the literal string will miss it.

`player`'s five `autoConstruct` definitions:

| component | `templateData` |
|---|---|
| `model.component.player.PlayerComponent` | empty array |
| `model.component.player.PlayerUpgradeComponent` | empty array |
| `model.component.player.PlayerCosmeticsComponent` | 2 `ComponentPropertyDefinition` |
| `model.component.inventory.InventoryComponent` | 7 definitions |
| `model.component.advancement.AdvancementComponent` | 2 definitions |

No template in the asset declares a `ContainerComponent`, and there is no fake-player template; the
`account` template is the only account-shaped one.

### Template resolution

`FUN_140896730` fetches the template by the entity's `templateID` (`entity+0x28/+0x30`) and compares
the entity's stored hash (`entity+0x50/+0x58`) with the template's `componentHash`
(`template+0x28/+0x30`):

- **Equal** → the return block at `0x140896d08`: return the `Success` constant `DAT_143bc57e0` and
  **skip component creation**. The entity carries no components.
- **Different or empty** → construct every `autoConstruct` definition from the template and add it
  to the entity.

Therefore a usable player entity needs either the exact hash plus inline components (which the wire
body cannot carry) or a **non-matching** hash so the template builds the five components. The empty
seventh value is the simplest non-match.

`account`'s template declares only `AccountComponent` with empty `templateData`, so an account
entity is equally a template matter — push **[DER]** `["<iid>", "account", {}, null, null, null, ""]`
and the template constructs the component. No login path observed so far needs a separate account
push: the accounts the client reads during `startSession` arrive in the session context
([Login](Login#session-context)).

### Component construction

`FUN_1408938f0` resolves one definition: it looks up the class by name, reads the definition's
`templateData`, and returns a component instance. If the class, definition or `templateData` is
missing it logs `Type template data not found`, returns **null**, and `FUN_140896730` immediately
pushes that null and calls its vtable entry `+0x128` — an access violation at address 0 with no named
error. That is the "Null Function Pointer" crash: a content error, not a transport error, and it is
cleared by using a template ID that exists. An earlier reading blamed the transport layer for it and
was retracted.

`FUN_1410583a0` applies a definition's properties:

1. always sets `component+0x8 = entity`;
2. reads the property count at `templateData+8` and does nothing for an empty array;
3. per property, reads `ComponentPropertyDefinition` (`property`, `value`, plus hash/serialize
   helpers) and resolves `TemplateParameter` values against `entity+0x38`;
4. calls `FUN_140870250` → the component's `__SetField` (vtable `+0x80`) with `(name, value, 2)`.

An unknown property name falls through to `FUN_14053ab40`, which throws a C++ exception with
`Invalid field:<name>`. A wrong-shaped `templateData` crashes earlier inside `FUN_1410583a0` with no
named error.

Property → field mapping (from the `__SetField` overrides):

| component | property | field |
|---|---|---|
| `PlayerComponent` | `gender` | `+0x10` enum |
| | `skinTone` | `+0x18` string |
| | `redeemedBundles` | `+0x28` `EnumValueMap` |
| | `playerID` | `+0x30` string |
| | `accountProvider` | `+0x40` `AccountProvider` |
| `PlayerUpgradeComponent` | `version` | `+0x10` int |
| `PlayerCosmeticsComponent` | `defaultCosmetics` | `+0x10` StringMap (9 ids) |
| | `requiredSlots` | `+0x18` Array (9 `CosmeticSlot`) |
| | `equippedCosmetics` | `+0x20` `EnumValueMap` |
| `InventoryComponent` | `startingItemEntries` | `+0xA0` (48 `StartingItemEntry`) |
| | `steamItemEntries` | `+0xA8` (`252850`, `531810`) |
| | `twitchItemEntries` | `+0xB0` |
| | `maxEntities` | `+0xB8` = 100001 |
| | `inventoryTypes` / `maxSizeByType` / soft limits | `+0xC0…+0xD8` |
| `AdvancementComponent` | `xp` | `+0x10` |
| | `levelEntries` | `+0x18` (50 levels) |
| | `maxLevel` | `+0x20` = 50 |

`PlayerComponent` and `PlayerUpgradeComponent` get no template properties; the constructor defaults
(`gender`, `skinTone`, `redeemedBundles`, RNG, `version = 3`) stand. Only `playerID` and
`accountProvider` stay null, and the construction/awaken hooks do not dereference them.

## Components are not pushable

`updatedEntities[i]` is one serialized object, and every element is inflated independently. That
does **not** make a component a valid element:

- A standalone `AccountComponent` element crashed the push every time, with complete fields.
- The reason is structural: the consumer's element shape is a DSUR-shaped object whose first field
  is an array and whose string sits at `+0x10/+0x18`; and `ModelEntity` takes its components from
  the template, not from the wire ([Protocol](Protocol#reply-envelope-two-values)).
- Inline component instances inside the entity body are also not read: body values 3–7 are the
  StringMap, the guarded value, the event, a count and the hash.

So the supported shape is: one entity per element, a real template ID, a non-matching hash, and the
template builds the components.

## AccountComponent

Six fields, from the hxcpp name table beside the class literal:

```
icons  pgsToken  renamedTo  linkedAccount  isSecondaryAccount  overriddenPlayerIID
```

`inventorySize` from an earlier note belongs to a different class. The client validates declared
field names against the real class, so a declaration with the wrong set fails immediately. `pgsToken`
and `overriddenPlayerIID` line up with the session fields the appserver already serves, which is why
an account entity was the first content attempt.

## How the model was established

The order matters, because each step's failure is what identified the next owner:

1. A branch-B push was accepted end to end; the first observable was
   `accounts not in the datastore`.
2. The datastore was identified as a named blob store, and `AccountComponent`'s field set was read
   from the hxcpp name table.
3. Standalone component elements crashed the push; components were then traced to the entity's
   template (`addComponent`), not to the wire.
4. A real template ID changed the failure. Pushed templates turned out to be the mechanism, and the
   field names were corrected against the nested property body.
5. Construction then reached "Null Function Pointer"; the templated path was accepted once the
   stale default was replaced by a template ID that exists.
6. `templates.tplc` decoded, giving the hash early-return and the two template extents in the table
   above.
7. A string-table fix let the five components construct and the login reach `LoggedIn`.

## Reply knobs of the appserver

`mock_appserver.py` exposes one setting per shape, so a shape change is a restart rather than an
edit. The ones this page depends on:

| variable | effect |
|---|---|
| `GUL_DSUR_B_OPS` | ops that answer branch B |
| `GUL_DSUR_ENTITIES` | what `updatedEntities` holds (only its length selects the branch) |
| `GUL_DSUR_HX` | generate branch B from the hxInflate writer |
| `GUL_DSUR_HX_CLASSES` | JSON list of `{class, custom, fields, body}` declarations/instances |
| `GUL_DSUR_HX_TEMPLATE` | emit the player-template entity |
| `GUL_DSUR_HX_PURPOSE` | purpose token (`game`) |
| `GUL_DSUR_HX_TAIL` | extra trailing values (must be 0 for the hash path) |
| `GUL_IID`, `GUL_IID_TEMPLATE`, `GUL_IID_TEMPLATE_BLOB` | entity name / template / blob name |
| `GUL_DSUR_HX_BAGS` | per-component property bags |
| `GUL_DSUR_HX_COMPONENT`, `…_CDEF_FIELDS`, `…_CDEF_VALUES` | inline component / definition shapes |
| `GUL_BLOB_*`, `GUL_TPL_*` | store and template overrides |

## What is observed and what is inferred

The seven-value arity, every offset in the tables, the template extents and hashes, and the failure
strings are read from the image or from the decoded asset. The `account` entity body is **[DER]**
from the `account` template; the `player` body and the five-component construction are observed —
they end in a `LoggedIn` player with a rendered menu. No pushed entity is needed for accounts on
the observed login path; the session context supplies them
([Login](Login#session-context)).
