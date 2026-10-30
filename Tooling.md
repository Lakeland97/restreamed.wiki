# Tooling

The reproducible surface is small: a mock appserver that speaks the client's wire protocol, a pair
of wire-format libraries, a set of pak and PE utilities, and the offline tests. All are Python 3,
standard library only. The tests drive the mock; none of them starts the game.

## mock_appserver.py

One file, `ThreadingHTTPServer`. It speaks haxe.remoting (`__x` in, `hxr` + serialized out), logs
every request raw and decoded, and answers the non-remoting JSON legs. Start it with:

```
python3 mock_appserver.py 8096
```

It binds `127.0.0.1` unless `GUL_BIND` says otherwise.

Structure:

- `HANDSHAKE` — the `doHandshake` config, including `m_drm` as an `HxEnum`.
- `SESSION_CTX` — the session context and its account record (plus `pgsToken`); merged from
  `GUL_CTX_EXTRA`, reduced by `GUL_CTX_MINIMAL`, fields dropped by `GUL_CTX_DROP`.
- `PGS_PARTY` — the generic party blob.
- `OP_REPLIES` — 18 named ops with a reply shape. Anything else hits `UNKNOWN_OP` and receives
  `handshake_result_dsur(None)`, i.e. a generic success. That is deliberate: an unimplemented op
  must not stall the client.
- `_dsur(payload)` — branch A by default, branch B when `GUL_DSUR_B` is set or the current op is in
  `GUL_DSUR_B_OPS`.
- `do_POST` — routes `/remoting/<conn>/<op>`, the JSON legs, and the `{}` catch-all.

Every knob exists so a shape change is a restart, not an edit. The complete set is the `GUL_*`
reads in the file; the ones that change a reply are:

| group | variables |
|---|---|
| transport | `GUL_BASE`, `GUL_BIND`, `GUL_COMPRESS` (`none`/`zlib`/`raw`/`raw4`), `GUL_LOG_REQ` |
| handshake | `GUL_M_DRM`, `GUL_M_DRM_ARG`, `GUL_SERVER_ENV`, `GUL_COOLDOWN` |
| session | `GUL_CTX_MINIMAL`, `GUL_CTX_EXTRA`, `GUL_CTX_DROP`, `GUL_CTX_PROVIDER_ENUM`, `GUL_CTX_PROVIDER_IDX`, `GUL_RCONF` |
| branch B | `GUL_DSUR_B`, `GUL_DSUR_B_OPS`, `GUL_DSUR_DIRECT`, `GUL_DSUR_DIRECT_OPS`, `GUL_DSUR_DIRECT_VALUE` |
| entities | `GUL_DSUR_ENTITIES`, `GUL_DSUR_ENTITIES_STR`, `GUL_DSUR_ENTITIES_RAW`, `GUL_IID`, `GUL_IID_TEMPLATE`, `GUL_DSUR_BLOB_JSON`, `GUL_DSUR_BLOB_RAW`, `GUL_DSUR_BLOB_INTMAP` |
| PGS | `GUL_HEARTBEAT_SEC`, `GUL_USER_WATCH_STAMP`, `GUL_USER_WATCH_HOLD`, `GUL_PGS_ACCOUNTS` |
| replay | `GUL_TRACK_PUSH_PLAYER`, `GUL_TRACK_DELAY` |

The `_RAW` knobs take **wire text**, not JSON. Passing `["x"]` emits literal brackets, which the
client rejects with `Invalid char [` at position 140.

## tools/haxe_ser.py

Serializer and deserializer for the game's wire format, plus the reply builders.

- Tokens: `n t f z i d k m p y R o g a h u r x b h` — enough for observed traffic.
- `Serializer.value()` handles dict → anonymous object or StringMap, list → array with `u<n>` null
  runs, `str` → `y<len>:`, `HxEnum` → `w…`, `HxClass`/`HxInstance` → declarations + `T<idx>:`.
- `RawFragment` splices verbatim wire text. It is a `str` subclass, so its check must precede the
  String branch — a bug that once silently emitted `["x"]` instead of `x`.
- `handshake_response(config)` — `[V decl][Result.Success(T0 instance)]` (the older,
  one-value-first form).
- `handshake_result_dsur(config)` — `[n][Result.Success(DSUR)]`, the universal accepted form.
- `dsur_branch_b(config, entities, blob, extra_classes)` — `[n][Result.Success(DSUR)]` with a
  non-empty `updatedEntities`, emitting the enum prefix first so the string table cannot shift.
- `result_success(value)` — `[n][Result.Success(value)]` with no DSUR wrapper, for ops whose
  consumer reads the payload directly.

Limitations: the `Unserializer` does not implement `w` (it reads captured requests), so a reply
built here cannot be round-tripped, and `r` object references are not emitted.

## tools/hxinflate.py

The hxInflate writer (`Deflater.hx` grammar) plus a host-side mirror of the reader (`Inflater.hx`)
so payloads can be validated offline. `Decl` describes a class (`name, base, version, custom,
fields`); `Raw` injects verbatim text. The writer and reader are exercised by
`tests/test_hxinflate.py`.

The reader is also how a type-info stream is walked by hand: a payload is valid when it decodes to
exactly its declared length. That is the check behind the `account` template's 36-byte extent and
the `player` template's 4,296-byte extent.

## Pak tools

`tools/pakdump.py` — UE4 v3 pak reader: index listing and extraction.

```
python3 tools/pakdump.py <pak> info
python3 tools/pakdump.py <pak> list [--filter TEXT]
python3 tools/pakdump.py <pak> extract <path> --out <dir>
```

`tools/pak_patch_url.py` — same-length in-place URL patcher. Layout it relies on:

```
footer 44 B at EOF-44: magic 0x5A6F12E1, version, index_offset, index_size, sha1
index: FString mount, u32 count, then per entry
       FString path, u64 offset, u64 size, u64 csize, u16 method, u16 flags, sha1, 5 zero bytes
on-disk per-file header 53 B at entry.offset: same fields
compression none (v3), no encryption
```

It patches every occurrence of OLD with NEW (equal length required), refreshes the affected
entries' sha1 in both the index and the on-disk header, and refreshes the footer index sha1. Fully
reversible: run again with the arguments swapped.

Documented use:

```
python3 tools/pak_patch_url.py ".../hns-WindowsNoEditor.pak" \
    'https://api.playstreamline.com' 'http://127.0.0.1:8096/////////'
```

The trailing slashes pad the replacement to the original length; the client's URL join supplies the
rest.

## Binary utilities

| tool | purpose |
|---|---|
| `tools/fix_pe_checksum.py` | MS checksum: zero `PE+0x58`, 16-bit LE sum with carry fold, add file length once. `--check` prints stored/computed/delta and exits non-zero on mismatch; without it the field is rewritten |
| `tools/u16scan.py` | UTF-16LE printable-run extraction, filtered by endpoint/keyword patterns |
| `tools/unwind.py`, `tools/stackscan.py`, `tools/throwscan.py` | unwind metadata, stack-frame scanning, and throw-site scanning over the shipped binary or a minidump |

VA ↔ file offset uses the section table on [PatchIndex](PatchIndex#offset-rules) (`.text` −0xC00,
`.rdata` −0xE00). A 32-bit address in a listing is an RVA; the image base is `0x140000000`.

## Tests

Entry point:

```
python3 tests/run_all.py
```

The runner needs no pytest and no game files. It discovers `unittest` classes and module-level
`test_*` functions, drives `mock_appserver.py` on ephemeral ports, and reports a single total. The
current suite reports 53 checks (38 unittest + 15 module-level), 0 failed.

| test | covers |
|---|---|
| `test_haxe_ser_decode` | captured request bodies, token coverage |
| `test_hxinflate` | writer/reader symmetry, header, IntMap, null runs (15 module-level tests) |
| `test_mock_branch_b` | branch A/B envelopes, entity-only contract, template negative control |
| `test_tpl_entity_payload` | the `player` template entity body, offline |
| `test_login_gate_contract` | the session context, `playerIID`, the seven-value body (tolerating the eight-value trailer) |
| `test_tracking_reply` | the `postTrackingInfo` reply shape |
| `test_unknown_op` | generic-success fallback |
| `test_process_url` | the `processUrl` reply literal and its `UrlAction` variant |
| `test_user_watch_pacing` | the user-watch long poll and its stamp behaviour |

A useful test pins a property — a token, a shape, an invariant — not a count measured against a log
that grows with every run.

## Analysis method

Static work starts from a literal or an observed behaviour, not from a decompiler's guess:

1. Find the string or the call site in a disassembler of your choice (Ghidra, IDA, objdump) on your
   own copy.
2. Convert the VA to a file offset with the [offset rules](PatchIndex#offset-rules), then read the
   original bytes at that offset (`xxd`, `python3 -c`, or the tool's own check).
3. Record the original bytes before editing. A patch is *verified* only when the bytes at the site
   match the table; it is *applied* only after a run shows different behaviour.
4. After editing the executable, recompute the PE checksum (`tools/fix_pe_checksum.py`). After
   editing the pak, refresh its hashes (`tools/pak_patch_url.py` does this itself).

Dynamic work treats the client's own log as the oracle. Send the smallest reply that could satisfy
the next state, then read the next error line; change one field per run. The acceptance criterion is
never "the mock returned 200" — it is the client's next message. This is how the reply shapes in
[Protocol](Protocol) and [Entities](Entities) were established, and why every shape there was
accepted by the client's parser at least once.

Claims in this wiki use the tags defined on [Home](Home#conventions-used-in-this-wiki): **[OBS]**
read from an instruction, byte, string, log line or captured request; **[DER]** derived from several
observations; **[VER]** asserted mechanically on a copy; **[INF]** inference with a stated basis;
**[UNK]** not established; **[NOT RUN]** designed and byte-verified but never executed.
