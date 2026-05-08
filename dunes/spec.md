# Dunes Technical Specification

**Status:** Active | **Inspired by:** Bitcoin Runes

---

## 1. Overview

Dunes is a UTXO-native fungible token protocol for Dogecoin. Token balances are bound directly to transaction outputs (UTXOs). When a UTXO is spent, its associated Dune balances are redistributed across the new transaction's outputs according to the protocol message encoded in the transaction's `OP_RETURN` output.

This specification is a working draft aligned with the Dogecoin implementation of Runes-style UTXO token binding. Requirements use RFC 2119 keywords: MUST, SHOULD, MAY.

---

## 2. Protocol Identification

A Dunes protocol message (called a **Dunestone**) is an `OP_RETURN` output whose first push is the single byte `0x44` (`b"D"`). This is the Dunes magic number.

Indexers MUST scan all transaction outputs for the magic byte pattern. The **first** output matching `OP_RETURN <push: 0x44> ...` in a transaction is the Dunestone. Any subsequent matching outputs in the same transaction are ignored.

Transactions with no matching output MUST be ignored by the Dunes indexer.

---

## 3. Binary Encoding

### 3.1 Script Structure

A Dunestone is encoded as an OP_RETURN script:

```
OP_RETURN  (0x6A)
<push 0x44>          ← magic byte "D" — identifies this as a Dunestone
<push payload_0>     ← payload chunk 0
<push payload_1>     ← payload chunk 1 (if payload > 520 bytes)
...
```

The payload is the concatenation of all push data following the magic byte. Each push can be up to 520 bytes (MAX_SCRIPT_ELEMENT_SIZE). Pushes are concatenated in order to form the full payload byte stream.

### 3.2 Varint Encoding

All integer values in Dunes are encoded with a **big-endian base-128 varint** (distinct from standard LEB128 which is little-endian).

**Algorithm:**
- Encode the most significant 7-bit group first
- Set the high bit (`0x80`) on every byte **except the last**
- The last byte has no high bit set and represents the least significant group

**Encoding table (from source):**

| Value | Encoded bytes |
| --- | --- |
| 0 | `0x00` |
| 1 | `0x01` |
| 127 | `0x7F` |
| 128 | `0x80 0x00` |
| 255 | `0x80 0x7F` |
| 256 | `0x81 0x00` |
| 16383 | `0xFE 0x7F` |
| 16384 | `0xFF 0x00` |
| 65535 | `0x82 0xFE 0x7F` |
| 2^32 | `0x8E 0xFE 0xFE 0xFF 0x00` |

**Decoding algorithm:**

```python
def decode_varint(buf, pos=0):
    n = 0
    while True:
        b = buf[pos]; pos += 1
        n *= 128
        if b < 128:          # final byte
            return n + b, pos
        n += (b - 127)       # continuation: contribute (b & 0x7F) + 1
```

**Encoding algorithm:**

```python
def encode_varint(n):
    out = []
    while True:
        byte = n & 0x7F          # low 7 bits
        if out:                  # not the first byte added → this is a less-significant group
            byte |= 0x80         # set continuation bit
        out.append(byte)
        if n < 128:
            break
        n = n // 128 - 1
    return bytes(reversed(out))  # most significant first
```

### 3.3 Payload Structure

The payload is a flat sequence of varint-encoded integers. It is parsed as a stream of `(tag, value)` pairs until the `Body` tag (0) is encountered, after which the remaining integers are interpreted as edict triples.

```
payload = [tag, value, tag, value, ..., Body(0), edict_id_delta, edict_amount, edict_output, ...]
```

Duplicate tags: only the first occurrence is used; subsequent duplicates are ignored.

### 3.4 Tag Reference

All tags are encoded as varint integers. Even-numbered tags are **protocol tags** — unknown even tags cause the transaction to be treated as a Cenotaph. Odd-numbered tags are **optional hints** — unknown odd tags are silently ignored.

| Tag value | Name | Description |
| --- | --- | --- |
| 0 | Body | Marks end of field section; edicts follow |
| 1 | Divisibility | Number of decimal places (0–38) |
| 2 | Flags | Bitmask of operation flags (see §3.5) |
| 3 | Spacers | Bitmask of `•` separator positions in name |
| 4 | Dune | Dune name encoded as u128 (see §3.6) |
| 5 | Symbol | Unicode code point for display symbol |
| 6 | Limit | Per-mint amount (open mint) |
| 8 | OffsetEnd | Block offset from etch height at which minting ends |
| 12 | Pointer | Default output index for unallocated balances |
| 14 | HeightStart | Absolute block height at which minting begins |
| 16 | OffsetStart | Block offset from etch height at which minting begins |
| 18 | HeightEnd | Absolute block height at which minting ends |
| 20 | Cap | Maximum number of mint transactions |
| 22 | Premine | Amount allocated to the etching transaction |
| 254 | Cenotaph | Forces all inputs to burn (reserved) |
| 255 | Nop | No-op (ignored) |

### 3.5 Flags Field

The Flags tag (2) carries a bitmask. Known flag bits:

| Bit | Value | Name | Meaning |
| --- | --- | --- | --- |
| 0 | 1 | Etching | This transaction creates a new Dune |
| 1 | 2 | Terms | The Dune has open mint terms |
| 2 | 4 | Turbo | Opts into future protocol upgrades |
| 127 | 2^127 | Cenotaph | Forces cenotaph treatment |

If the Flags field, after all known bits are consumed, has any remaining bits set, the transaction MUST be treated as a Cenotaph.

### 3.6 Dune Name Encoding

Dune names are uppercase Latin letters A–Z only. The name is encoded as a u128 using **base-26 bijective numeration**:

```
"A"  = 0
"B"  = 1
...
"Z"  = 25
"AA" = 26
"AB" = 27
...
```

**Encoding algorithm:**

```python
def encode_dune_name(name):
    # name must be uppercase A-Z only, no separators
    x = 0
    for i, c in enumerate(name):
        if i > 0:
            x += 1
        x = x * 26 + (ord(c) - ord('A'))
    return x
```

**Examples:**

| Name | u128 value |
| --- | --- |
| `A` | 0 |
| `Z` | 25 |
| `AA` | 26 |
| `WOW` | (W=22, O=14, W=22) → 22 + 23×26 + 15×676 = 10786 |
| `DOGECOIN` | large u128 value |

**Spacers:** The `•` separator character is not stored in the name. Instead, the Spacers tag (3) carries a bitmask where bit N being set indicates a `•` after the Nth character of the name.

Example: `DOG•ECOIN` → name `DOGECOIN`, spacers = `0b00000100` (bit 2 set = spacer after index 2).

### 3.7 Dune ID Encoding

A Dune ID is a `(block_height, tx_index)` pair encoded as a single u128:

```
id = (height as u128) << 16 | (index as u16 as u128)
```

**Text representation:** `"height:index"` (e.g., `"5058400:0"`)

The Claim Bit pattern (`id & 0x80000000 != 0`) is reserved for special mint operations.

### 3.8 Edict Encoding (Body Section)

After the Body tag (0), edicts are encoded as a flat sequence of `(id_delta, amount, output)` triples, each value varint-encoded:

```
Body(0), id_delta_0, amount_0, output_0, id_delta_1, amount_1, output_1, ...
```

**ID delta compression:** Edicts MUST be sorted by Dune ID before encoding. The `id_delta` field is the difference between consecutive Dune IDs (not the absolute ID). The first edict's `id_delta` is its absolute ID.

```python
# Encoding edicts
edicts.sort(key=lambda e: e.id)
prev_id = 0
for edict in edicts:
    encode_varint(edict.id - prev_id)   # delta
    encode_varint(edict.amount)
    encode_varint(edict.output)
    prev_id = edict.id
```

**Special values:**
- `amount = 0`: Send all remaining balance of this Dune to the specified output
- `output = tx.output.len()`: Send to the Pointer output (or burn if no Pointer)

---

## 3. Key Terms

| Term | Definition |
| --- | --- |
| **Dune** | A fungible token created under the Dunes protocol |
| **Etch** | The operation that creates a new Dune (analogous to deploy) |
| **Edict** | An instruction that allocates Dune balances to outputs |
| **Mint** | Claiming units from an open mint |
| **Runestone** | The encoded protocol message in OP_RETURN (term from Runes, preserved here) |
| **UTXO balance** | The amount of a specific Dune held by a UTXO |

---

## 4. Dune Names

Dune names use a base-26 encoding system:

- Characters: A–Z
- Separator: Bullet character `•` (allowed between words for readability)
- Minimum length: Enforced by an unlock schedule (shorter names unlock over time)
- Examples: `UNCOMMON•GOODS`, `DOGECOIN•MEME`, `WOW`

The name uniqueness check MUST strip separators before comparison. `WOW`, `W•OW`, and `WO•W` are all the same name.

---

## 5. Etching (Deploy)

Etching creates a new Dune. The etch operation is encoded in the protocol message.

### Etch Fields

| Field | Required | Description |
| --- | --- | --- |
| Name | Yes | Base-26 encoded Dune name |
| Divisibility | No | Decimal places (0–38, default 0) |
| Symbol | No | Unicode code point for display symbol |
| Premine | No | Amount to allocate to the etching transaction's outputs |
| Terms | No | Open mint configuration (see below) |
| Spacers | No | Bitmask for `•` separator positions in name |
| Turbo | No | Boolean flag opting into future protocol upgrades |

### Mint Terms

If a Dune has open mint terms, anyone can mint it:

| Field | Description |
| --- | --- |
| `amount` | Units per mint transaction |
| `cap` | Maximum number of mints |
| `height` | Optional block height range for minting |
| `offset` | Optional block offset from etch height |

### MUST rules

- `ETCH-001`: The name MUST be unique. If a Dune with the same normalized name already exists, the etch is invalid.
- `ETCH-002`: The minimum name length for a given block height is enforced by a difficulty schedule. Names shorter than the allowed minimum for the current block MUST be rejected.
- `ETCH-003`: Premine amounts, if specified, are allocated to the outputs of the etching transaction according to the edicts in the same transaction.
- `ETCH-004`: A Dune without mint terms and without a premine has zero supply and is effectively unspendable.

---

## 6. Minting

Minting claims units from a Dune's open mint allowance.

A mint transaction includes a `mint` field in the protocol message referencing the Dune ID to mint.

### MUST rules

- `MINT-001`: The referenced Dune MUST have open mint terms.
- `MINT-002`: The mint MUST occur within the block height range specified by terms (if any).
- `MINT-003`: The total number of mints MUST NOT exceed the `cap`.
- `MINT-004`: The minted amount is allocated to the first non-OP_RETURN output, unless overridden by an edict.

---

## 7. Edicts (Transfers)

Edicts are the core transfer mechanism. A protocol message can contain zero or more edicts. Each edict specifies:

```
(dune_id, amount, output_index)
```

- `dune_id`: The ID of the Dune to allocate
- `amount`: The number of units to send (0 means "all remaining")
- `output_index`: Which output receives this allocation

### MUST rules

- `EDICT-001`: Edict allocations MUST come from the total Dune balance of all inputs being spent.
- `EDICT-002`: If the sum of edict allocations for a Dune exceeds the available input balance, all edicts for that Dune in the transaction are invalid.
- `EDICT-003`: Unallocated Dune balance (input balance minus edict allocations) is sent to the **default output**. If no default output is specified, unallocated balance is burned.
- `EDICT-004`: An `amount` of 0 in an edict means "send all remaining balance of this Dune."
- `EDICT-005`: Edicts referencing the same output index are cumulative.

---

## 8. Cenotaphs (Invalid Transactions)

A Cenotaph is a Dunes protocol message that is malformed or contains invalid fields. When a cenotaph is encountered:

- All Dune balances in the transaction's inputs are **burned**
- No new Dunes are etched
- No mints are processed

This is a safety mechanism: rather than attempting to partially apply an ambiguous message, the protocol burns the associated balances. This makes the consequences of errors clear and deterministic.

---

## 9. Balance Model

### Input Balances

The Dune balances available in a transaction are the sum of all Dune balances held by the transaction's inputs (UTXOs being spent).

### Output Allocation

After processing edicts, each output has a balance assignment. The UTXO created by that output carries those balances.

### Burned Balances

Any input Dune balance not assigned to an output via edict or default output is burned (removed from supply permanently).

---

## 10. Indexing Rules

- `INDEX-001`: Process transactions in block height → tx index order.
- `INDEX-002`: For each transaction, check all OP_RETURN outputs for Dunes protocol messages.
- `INDEX-003`: Build a UTXO balance map: for each UTXO in the UTXO set, track its Dune balances.
- `INDEX-004`: When a UTXO is spent, remove its balances from the map and apply them as inputs.
- `INDEX-005`: After applying edicts, update the UTXO balance map with the new outputs.

---

## 11. Security Considerations

### Unintentional Burns

Because unallocated balance is burned, users who construct transactions without complete edict coverage will permanently lose tokens. Wallets MUST validate that all input Dune balances are covered by edicts before signing.

### Cenotaph Burns

Any malformed protocol message causes all input balances to burn. Builders MUST thoroughly validate protocol messages before broadcasting.

### UTXO Consolidation Risk

Consolidating UTXOs (combining many inputs into one) is a standard Bitcoin/Dogecoin practice but has special implications for Dunes: it merges Dune balances across inputs. This is usually fine but must be understood.

---

## 12. Conformance Checklist

A compliant Dunes indexer MUST:

- [ ] Detect Dunes protocol messages via magic number in OP_RETURN
- [ ] Maintain a UTXO → Dune balance map
- [ ] Process etch, mint, and edict operations in canonical order
- [ ] Enforce Dune name uniqueness and difficulty schedule
- [ ] Enforce mint terms (cap, height range)
- [ ] Apply edicts to redirect balances to outputs
- [ ] Burn unallocated balances (not assign to default unless specified)
- [ ] Treat malformed messages as cenotaphs and burn all input balances
- [ ] Handle reorganizations by rolling back UTXO balance state

---

*See also: [README.md](README.md) | [../../comparisons/dogenals-protocols-comparison.md](../../comparisons/dogenals-protocols-comparison.md)*
