# Protocol

The appserver speaks **haxe.remoting** over HTTP. The outer stream is the Haxe standard serializer;
entity payloads carried inside it use **hxInflate**, a fork of that serializer. Everything on this
page was either read out of the client's own reader functions or accepted by them at least once;
the acceptance signal is the client's next error line.

Tags: **[OBS]**, **[DER]**, **[VER]**, **[INF]**, **[UNK]**.

## Transport

| Item | Value | Source |
|---|---|---|
| Request | `POST {AppServerURL}/remoting/<conn>/<op>` | captured traffic |
| Body | `application/x-www-form-urlencoded`, single field `__x` | captured |
| `__x` value | `na` + serialized argument array + `h` | captured |
| Headers | `x-haxe-remoting: 1`, `x-hns-clientversion: HNS-release.2.7.31`, `Accept: */*`, UA `game=hns, engine=UE4, version=4.11.2-0+UE4` | captured |
| Private plane | `/remoting-pvt/<conn>/<op>` + `X-HNS-Auth: Shared-256: <hmac>`; needs `HNS_SHARED_KEY` | `FUN_14056e100`; single `getenv` |
| Reply | `hxr` + serialized body, `text/plain` | captured |
| Compression | none by default; body is pass-through. Optional `zlib`/`deflate` framings exist in the mock (`GUL_COMPRESS`) and were not required | mock option; no accepted reply used it |

A captured call with one named argument:

```
POST /remoting/appserver/startSession
__x=naoy17%3AtrackingSessionIDy32%3A107F70544DC5B2029BAE59B8F38F17BFy3%3Adrmjy25%3Amodel.service.drm.DRMType%3A3%3A1y8%3Arestrea1y11%3AcountryCodey0%3Agh
```

Decoded: `na` (null + array-open), one anonymous object `o…g` with keys `trackingSessionID`, `drm`
(an enum instance), `countryCode`, then `h` (array-close). A no-argument call is the 7-byte body
`__x=nah`.

The path segment after `remoting` is the connection name (`appserver`, `appserver-pvt`,
`appserver-config`); the last segment is the op. The client does not sign or checksum the body on
the public plane.

## Reply envelope: two values

A remoting reply carries **two serialized values**: an echo value and the result.

```
hxr <value 1> <value 2>
```

- The first value is `n` (null) in every accepted reply. The client reads it and discards it. A `V`
  type declaration is also accepted here on the handshake path (it pre-fills the session type
  table).
- The second value is a `model.Result`: `w…model.Result…Success:1<value>` or `…Error:1<value>`
  (both constructors take the payload).

A minimal accepted reply (the `doHandshake` result):

```
nwY12:model.ResultY7:Success:1VY42:appserver.remoting.DataStoreUpdateResponse:i-1:i0:i0:3:Y15:updatedEntitiesY14:entityTypeInfoY9:returnVal:ahY0:oY9:sessionIDY2:s1gg
```

Broken out:

```
n                                  value 1: null echo
w Y12:model.Result Y7:Success :1   value 2: enum instance, ctor Success, 1 arg
  V Y42:appserver.remoting.DataStoreUpdateResponse
    : i-1 : i0 : i0 : 3 :          base=-1, version=0, custom=0, 3 fields
    Y15:updatedEntities
    Y14:entityTypeInfo
    Y9:returnVal :
    a h                            updatedEntities = empty array  → branch A
    Y0:                            entityTypeInfo = ""
    o Y9:sessionID Y2:s1 g g       returnVal = the context object
```

Omitting the first value is a hard failure: `LoginGameMode.hx:403: Invalid char` — the client's
second read steps past the end of the body. Every op that once used a bare `DataStoreUpdateResponse`
as the whole reply (`startSession`, `checkVersion`, `clientHeartbeat`, `getConfig`, `getOpenServer`,
`getServerIp`) had this defect and was fixed by wrapping ([Login](Login#handshake-shapes)).

## Result and DSUR

`model.Result` is a class:

| field | offset | meaning |
|---|---|---|
| vtable | `+0x00` | `Result_obj` |
| name | `+0x08` / `+0x10` | inline String (`Error` / `Success`) |
| index | `+0x18` | written by `Error` as an 8-byte store, which also clears `+0x1c` |
| tag | `+0x1c` | `0` = `Error`, `1` = `Success` |
| payload | `+0x20` | the wrapped value (`r+0x20` is what every consumer reads) |

`FUN_1408ebde0` (`Error`) writes an 8-byte store at `+0x18` that clears `+0x1c`;
`FUN_1408ebf00` (`Success`) sets `+0x1c = 1`. A consumer reads `[rcx+0x1c]`, `test edx,edx`,
`jz error`, `dec edx`, `jnz …` — so both the null payload and tag 0 land on the error path. The
constructors are easy to read in the opposite order; this is the consumer side of the convention
described in [Architecture](Architecture#2-hxcpp-layer).

`appserver.remoting.DataStoreUpdateResponse` has three fields, in order: `updatedEntities`,
`entityTypeInfo`, `returnVal`. The branch-B consumer is `FUN_1411f7750`:

```
1411f7817  MOV RAX,[RDX+0x10]   ; callback array → elements
1411f781b  MOV RAX,[RAX]        ; element[0]
1411f781e  MOV RCX,[RAX+0x8]    ; element's first field
1411f7822  CMP [RCX+0x8],0      ; that field's length
1411f7825  JLE 1411f7a91        ; length < 1 → branch A
1411f7844  MOV ECX,[RAX+0x10]   ; element +0x10 = String length
1411f7852  MOV RCX,[RAX+0x18]   ; element +0x18 = String pointer
1411f7862  CALL 0x14120e490     ; StringInflateStream(text, offset 0, len -1, skipHeader=1, …)
```

| branch | condition | behaviour |
|---|---|---|
| **A** | `updatedEntities.length < 1` | deliver `Success(returnVal)` unchanged; `entityTypeInfo` is not read |
| **B** | non-empty | element `[0]`'s inline String (`+0x10/+0x18`) is inflated; entities are pushed into `SessionDataStore`; `returnVal` is **not** delivered |

Two consequences that each cost several attempts:

1. The two branches are mutually exclusive. Op-level selection is therefore required: the mock's
   `GUL_DSUR_B_OPS` list decides per op whether to send a context (A) or entities (B).
2. The element's **first field** is an array whose length selects the branch, and the stream is that
   same element's **inline String at `+0x10/+0x18`**. The element is not an arbitrary string, and
   the stream is not the outer `entityTypeInfo`.

### Why the element must be a class

Anonymous objects (`o…g`) are hash-laid-out in hxcpp, so a positional reader at `+0x10` cannot see
their fields. Early probes sent elements of the wrong shape: `[{}]` produced `Invalid char {`, `[1]`
produced `Invalid char 1`, and `["ZVER3qh"]` produced `version was 0` — in each case the branch
test and the string read landed on something other than an inflated stream. The element must be a
declared class instance (`V…` + `T<idx>:…g`) whose first field is an array and whose string sits at
+0x10/+0x18.

## Type declarations

A declaration fills the per-response type table:

```
V <name-as-serialized-value> : <base> : <version> : <custom> :
  [if custom == 0] <fieldCount as RAW DIGITS> : <field name> … :
```

- `base` is serialized as a value (`i-1` = integer −1). **`base = -1` is the base-walk exit
  sentinel.** `base = 0` on the first entry of a fresh table makes the reader walk itself forever —
  the silent CPU-spinning hang every early `V` body produced. `FUN_141036c60` walks
  `typeTable[base]` while `type+0x40 == 0 && type+0x48 == 0` ([Login](Login#handshake-shapes)).
- `version` is a zero (`i0` or `z`; the accepted DSUR declaration uses `i0`, the ModelEntity cache
  uses `z`); `custom` is `z`/`i0`/`t`. A class with `hxSerialize`/`hxUnserialize` is
  `custom = true` and carries **no** field list; the instance body is then whatever `hxUnserialize`
  reads, terminated by `g`.
- `fieldCount` is raw digits, not a serialized int: `3:`, not `i3`. The reader loops digits and then
  requires `:`, else `Invalid type format (fields)`.
- A non-custom class's declared field count *is* its body arity, so those bodies need no measuring.
- Instances are `T<idx>:<values>g`, where `idx` is the declaration's position in the response's
  table (0-based, in emission order).

## String table

Strings are `y<len>:<urlencoded>` with `-_.!~*'()` safe (Haxe `urlEncode`). The first occurrence
enters the response's string table; later occurrences are `R<idx>` back-references in **wire order**.

This is load-bearing. The mock once serialized the context payload before the `model.Result`/
`Success` enum prefix, so the client's table was shifted by two entries: the context's `playerIID`,
emitted as `R15`, resolved to the literal `accounts`. That produced `accounts not in the datastore`
and a fabricated second "account entity" to compensate. The fix is ordering: serialize the enum
prefix first, then declarations, then the payload. Both `dsur_branch_b` and `handshake_result_dsur`
do this now, and the offline assertion checks that the delivered context's `playerIID` is `devuser`.

## hxInflate

The format is `proletariatgames/hxinflate` (haxelib `hxInflate`), a fork of the Haxe std serializer.
The client's reader matches `Inflater.hx` line for line, including the version check:

```c
if (getField(options,"skipHeader")) version = 3;
else { read 4 bytes; if == "ZVER" version = readDigits(); else { seek back; version = 0; } }
if (typeInflater != null && typeInflater.version != version) throw 'Type inflater version was …';
```

| Stream | Role | Header |
|---|---|---|
| `entityTypeInfo` | external **type cache** — type-info tokens, in practice the declarations the elements reference | must start `ZVER3` |
| `updatedEntities[i]` | one independently serialized object | read with `skipHeader = true`, **no** `ZVER` |

Both streams carry a **purpose** value immediately after the header (or at offset 0 when the header
is skipped). The mock sends `purpose = "game"` (`GUL_DSUR_HX_PURPOSE`); `n` (null) is tolerated.

Token alphabet (writer side, from `Deflater.hx`):

```
values     n null          t/f bool        z 0            i<int>        d<float>
           k/m/p NaN/-inf/+inf             y<len>:<url> string         R<idx> ref
           a…h array (u<n> null runs)      o…g object     q…h IntMap (raw digit keys)
           b…h StringMap                   l…h list       r<idx> obj ref
           s bytes   v date   w/j enum     x exception
typeinfo   V final type    W base type     T<idx>: cached ref     | enum info
           = enum value info               _<idx>: cached enum    Y raw string
           R<idx> ref         S field skipped (v3)
decl       V name : base : version : custom : count : fields : 
body       one value per field (or hxUnserialize's own reads), then g
```

A type cache therefore looks like:

```
ZVER3 y4:game V y24:model.entity.ModelEntity i-1 z t :
```

— header, then the **purpose as a serialized value** (`y4:game`, or `n` for null; the mock's
default reply is `ZVER3n…`), then `V`, which declares `ModelEntity` as `custom = true` with no field
list.

Documented reader errors and their causes:

| Client error | Cause |
|---|---|
| `Type inflater version was 0, but ours is 3` | cache stream has no `ZVER3` header |
| `unexpected code in typeinfo` | outer-dialect token (e.g. `T`) inside the type cache |
| `Invalid type format (cls)` | declaration name length wrong or missing `:` |
| `Invalid type format (fields)` | field count not raw digits, or missing `:` |
| `Invalid type format (fields end)` | too few field names |
| `Invalid IntMap format` | `q` payload not raw-digit keys |
| `Invalid char g at position N` | body ended early; N is the byte the reader choked on |
| `Invalid class data for instance of X at pos N` | body had **more** values than `hxUnserialize` reads; N is the count |
| `accounts not in the datastore` | datastore lookup miss (name comes from `returnVal.playerIID`) |

The last two were used as measurement instruments: fill the body with empty strings, read the
position, subtract known values. That is how `ModelEntity`'s seven-value body was established
without another launch ([Entities](Entities#the-seven-value-body)).

## Enum wire encoding

Two accepted forms, both reaching the same constructor-by-name reader (`FUN_140e709e0`):

| form | shape | validation |
|---|---|---|
| `w` | `w<class><ctor>:<argc><args…>` | none beyond parse |
| `j` | `j<class>:<idx>:<argc><args…>` | declares arity; mismatch throws |

The numeric index of the `j` form is **not** validated for `UrlAction` or `model.Result`;
constructor resolution is by **name**. The digits after the constructor name are the argument count
(`Success:1` = one argument), and the discriminator the client switches on lives in the instance at
`+0x1c`, written by that constructor's factory.

`UrlAction` tags (written by each factory, not by declaration order):

| tag | constructor | args | behaviour |
|---:|---|---:|---|
| 0 | `UJoinGame` | 1 (object) | travel to `host:port` |
| 1 | `UNoGame` | 0 | "no game" banner |
| 2 | `UHostConnected` | 1 (String) | party-join UI |
| 3 | `UAccessDenied` | 0 | error banner |
| 4 | `UGameForbidden` | 0 | error banner |
| 5 | `UExternalNotAllowed` | 0 | error banner |
| 6 | `UProcessed` | 1 (`{title,message}`) | info dialog |

`UJoinGame`'s factory writes its arity with a **qword** store at `+0x18`, which zeroes `+0x1c` —
that is why its tag is 0 rather than a value it sets.

## How the format was established

The format was recovered from the client's own error strings, one wrong shape at a time. Each row
below is a claim that was falsified, and the error text it produced:

- Two reply envelopes exist; a bare `DataStoreUpdateResponse` is wrong, and `startSession` needs
  `[null][Result]` — client error `Invalid char`.
- `entityTypeInfo` is a typeinfo stream: `V` name, then `:`, then base/version/custom/fields —
  established by sequential throws.
- The inner alphabet is the hxInflate dialect and needs a header — `unexpected code in typeinfo`.
- The header is `ZVER3`; the payload is a value/IntMap at that stage — `version was 0` cleared,
  then `Invalid IntMap`.
- Anonymous objects are hash-laid-out, so the element must be a class — the `+0x10/+0x18` reads
  missed.
- The pushed value is a stream of `ModelEntity`, not an id→blob map — the `ArrayIterator` cast in
  `FUN_1411f73a0`.
- Component field names come from the hxcpp name tables — `AccountComponent`, `PlayerComponent`.
- `ModelEntity`'s layout was read at the offsets in `FUN_14088e370`, after declared-class support was
  added to the serializer.
- The element **is** the stream text — `["ZVER3qh"]` behaved differently from `["AAAAqh"]`.
- Every carrier candidate was falsified before the typed disassembly showed the element is
  DSUR-shaped: the stream sits at `+0x10/+0x18` and both flags are 1.
- The format was then identified as hxInflate by matching the client's constructor against the
  library source, which explained the error texts.
- A spec-correct writer was accepted; a spec-correct writer also exposed an overwrite bug in the
  mock, whose fix removed `unexpected code in typeinfo`.
- Body arity is 7, measured by filler — `Invalid class data … at pos 69`.
- Branch B then worked end to end, and the blocker became content:
  `accounts not in the datastore`.

One early inference — that the element is "stringified" — was wrong: the position-0 character was
the element's own content. The corrected model, read from the disassembly, is the one in the table
above.

## Minimal correct replies

| op | value 2 |
|---|---|
| `doHandshake` | `Result.Success(HandshakeResponse)` — 25 named fields; `m_drm` must be a `DRMType` instance, `pgsServer`/`pgsFrontend` must be URL prefixes ending in `/` |
| `startSession` | branch B: non-empty `updatedEntities` + `ZVER3` cache; or branch A with `returnVal` = the eight-field context ([Login](Login#session-context)) |
| `postTrackingInfo` | `Result.Success({})`; body is fire-and-forget |
| `getOpenServer` | `Result.Success(OpenServerResponse.OSServer({host,port,party,playerSession,gameSession}))` |
| `processUrl` | `Result.Success(UrlAction.UJoinGame({host,port,party,playerSession,gameSession}))` — all five fields present |
| any unmodelled op | `Result.Success(empty DSUR)`; the client continues |

`mock_appserver.py` models 19 ops in `OP_REPLIES`; every other name reaches `UNKNOWN_OP` and gets
the generic success. That is deliberate: a shape gap only matters when the client reads a field of
the reply.

## Evidence

The wire shapes above were captured from the client or accepted by its reader; the token alphabet
and the version rule come from the client's `Inflater.hx`/`Deflater.hx` counterparts, mirrored in
the published `tools/haxe_ser.py` and `tools/hxinflate.py`. Addresses are given as VAs in the
shipped image (see [Architecture](Architecture#1-the-binary) for the file-offset rule).
