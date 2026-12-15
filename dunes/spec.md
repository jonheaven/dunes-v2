# Ðunes Technical Specification

**Status:** Active | **Inspired by:** Bitcoin Runes

---

## 1. Overview

Ðunes is a UTXO-native fungible token protocol for Dogecoin. Token balances are bound directly to transaction outputs (UTXOs). When a UTXO is spent, its associated Ðune balances are redistributed across the new transaction's outputs according to the protocol message encoded in the transaction's `OP_RETURN` output.

This specification is a working draft aligned with the Dogecoin implementation of Runes-style UTXO token binding. Requirements use RFC 2119 keywords: MUST, SHOULD, MAY.

---

## 2. Protocol Identification

A Ðunes protocol message (called a **Dunestone**) is an `OP_RETURN` output using the Dogecoin-native `0xD0` magic and version byte.

> **Normative implementations:** `dogex/src/dunes.rs` (`Dunestone::decipher`), `wow` `packages/wowweb/src/lib/dunestone.ts`.

Indexers MUST scan transaction outputs for:

```
OP_RETURN (0x6a)  <push 0xD0>  <push version>  [push payload...]
```

Version **`0x02`**: simple etch / mint / edict (flagships). Version **`0x03`**: compact ÐLaunch tags. Archive indexers MAY optionally parse OP_13; they MUST NOT treat wonky `"D"` (`0x44`) as Ðunes. Greenfield uses `0xD0` only.

---

## 3. Binary Encoding

### 3.1 Script Structure

```
OP_RETURN       (0x6A)
<push 0xD0>              <- Ðunes magic
<push version>           <- 0x02 simple · 0x03 compact launch-curve
<push payload>           <- LEB128-encoded tag/value stream (may be empty)
```

Dogecoin `OP_RETURN` size limits apply (≈83 bytes typical). Wallets MUST fail closed if the encoded dunestone exceeds the relay limit (cenotaph / non-standard risk).

Payload bytes are the concatenation of all pushdata following the magic and version pushes. Non-push opcodes in the payload region cause a **cenotaph** (flaw: Opcode).

### 3.2 Varint Encoding (LEB128 / little-endian base-128)

All integers in the payload use **unsigned LEB128** (same as Bitcoin Runes):

- Encode **least-significant** 7-bit group first
- Set high bit `0x80` on every byte **except the last**
- Decode: accumulate `(byte & 0x7f) << shift`, `shift += 7`, until high bit clear

**Encoding table:**

| Value | Encoded bytes |
| --- | --- |
| 0 | `0x00` |
| 1 | `0x01` |
| 127 | `0x7F` |
| 128 | `0x80 0x01` |
| 255 | `0xFF 0x01` |
| 256 | `0x80 0x02` |

```python
def encode_leb128(n: int) -> bytes:
    out = []
    while True:
        byte = n & 0x7F
        n >>= 7
        if n:
            out.append(byte | 0x80)
        else:
            out.append(byte)
            return bytes(out)

def decode_leb128(buf: bytes, pos: int = 0):
    value, shift = 0, 0
    while True:
        b = buf[pos]; pos += 1
        value |= (b & 0x7F) << shift
        if b < 0x80:
            return value, pos
        shift += 7
        if shift >= 128:
            raise ValueError("varint overflow")
```

Invalid varints → **cenotaph** (flaw: Varint).

### 3.3 Payload Structure

The payload is a flat sequence of LEB128 integers. It is parsed as `(tag, value)` pairs until the `Body` tag (0). After Body, remaining integers are **edicts in groups of four**.

```
payload = [tag, value, tag, value, …, Body(0),
           Δblock, Δtx, amount, output, …]
```

Duplicate tags: first occurrence wins; later values ignored.

### 3.4 Tag Reference (normative — dogex / wow)

Even-numbered tags are **must-understand** — unknown even tags → cenotaph. Odd tags are optional hints — unknown odds ignored.

| Tag | Name | Description |
| --- | --- | --- |
| 0 | Body | End of fields; edicts follow |
| 1 | Divisibility | Decimal places (0–38) |
| 2 | Flags | Operation flags (§3.5) |
| 3 | Spacers | Bitmask of `•` positions in name |
| 4 | Dune | Name as base-26 u128 (§3.6) |
| 5 | Symbol | Unicode code point |
| 6 | Premine | Amount allocated on etch |
| 7 | Turbo | (alt path; prefer Flags bit) |
| 8 | Cap | Max number of mints |
| 10 | Amount | Units per open mint |
| 12 | HeightStart | Absolute mint start height |
| 14 | HeightEnd | Absolute mint end height |
| 16 | OffsetStart | Mint start offset from etch height |
| 18 | OffsetEnd | Mint end offset from etch height |
| 20 | Mint | **Repeated twice**: block, then tx of Dune ID to mint |
| 22 | Pointer | Default output for unallocated balances |
| 24 | Version | Echo of header version |
| 34 | Parent | Parent DuneId — two consecutive values: block, tx |
| 46 | LaunchPacked (`≥ 0x03`) / LaunchCurveOp (`0x02`) | See [V2.md](V2.md) §2.3–2.4 |
| 48 | LaunchTarget | Repeated twice: DuneId block, tx (omit on launch etch) |
| 50 | LaunchAmount (`≥ 0x03`) | launch: base_price · buy: doge_in · sell: token_amount |
| 52 | LaunchAux (`≥ 0x03`) | launch: slope · buy: min_tokens_out · sell: min_doge_out |
| 54 | LaunchGraduation (`≥ 0x03`) | launch graduation supply (default = premine) |
| 46–76 | Verbose launch-curve | **`version == 2` decode only** — do not encode on new txs |
| 126 | Cenotaph | Forces burn treatment |
| 127 | Nop | Ignored |

Tags **26, 28, 30, 32, 36, 38, 40, 42, 44** are **not** whitelisted. Presence → cenotaph. Pools are DXD; programmable is Ðalkanes.

### 3.4.1 Unique-name burn-to-etch

Unique FCFS etches (no launch-curve packed/op) MUST include same-tx OP_RETURN value ≥ `(12 - letter_len)² × 10 DOGE` when `letter_len < 12` (0 otherwise). Launch-curve etches skip this. See [V2.md](V2.md) §3.

### 3.5 Flags Field

Flags tag (2) bitmask:

| Bit | Value | Name | Meaning |
| --- | --- | --- | --- |
| 0 | 1 | Etching | Creates a new Dune |
| 1 | 2 | Terms | Open mint terms present |
| 2 | 4 | Turbo | Opt into future protocol upgrades |

Unrecognized flag bits remaining after known bits → **cenotaph**.

### 3.6 Dune Name Encoding

Names: uppercase A–Z only (spacers separate). Encoded as u128 base-26 bijective:

```python
def encode_dune_name(name: str) -> int:
    x = 0
    for i, c in enumerate(name):
        if i > 0:
            x += 1
        x = x * 26 + (ord(c) - ord('A'))
    return x
```

| Name | u128 (approx) |
| --- | --- |
| `A` | 0 |
| `Z` | 25 |
| `AA` | 26 |
| `THEHAPPYDOGE` | 74565057815963654 |

**Spacers:** Tag 3 bitmask — bit *N* set → `•` after character index *N*.  
Example: `THE•HAPPY•DOGE` → letters `THEHAPPYDOGE`, spacers bits **2** and **7** (`0b10000100` = 132).

**Difficulty schedule (mainnet):** from Dune genesis height `5_084_000`, minimum name length ramps from 12 → 1 character (~17 280 blocks per step). At Doginals genesis (`6_142_069`) all lengths are unlocked. Unique etches then pay **burn-to-etch** instead of a length lock. See dogex `Dune::minimum_at_height` and `unique_etch_burn_koinu`.

### 3.7 Dune ID

A Dune ID is `(block_height, tx_index)` of the etching transaction.

**Text form:** `"block:tx"` (e.g. `"6142100:3"`).

Mint ops encode two consecutive Tag 20 values: `block`, then `tx`.

### 3.8 Edict Encoding (Body Section)

After Body (0), edicts are **four-tuples** (Bitcoin Runes parity):

```
Body(0), Δblock₀, Δtx₀, amount₀, output₀, Δblock₁, Δtx₁, amount₁, output₁, …
```

Edicts MUST be sorted by `(block, tx)` before encoding. Deltas:

- `Δblock` = current.block − previous.block  
- `Δtx` = current.tx − previous.tx if same block, else absolute `current.tx`  
- First edict: previous = `(0, 0)`

```python
prev_block, prev_tx = 0, 0
for e in sorted_edicts:
    d_block = e.block - prev_block
    d_tx = (e.tx - prev_tx) if d_block == 0 else e.tx
    encode_leb128(d_block); encode_leb128(d_tx)
    encode_leb128(e.amount); encode_leb128(e.output)
    prev_block, prev_tx = e.block, e.tx
```

**Special values:**
- `amount = 0`: all remaining of this Dune to `output`
- `output == n_outputs`: split across every non-`OP_RETURN` output, in output order. With `amount = 0` the remaining balance is divided evenly and the remainder goes one unit each to the first outputs. With an amount, each output receives that amount until the balance runs out. (Before block 6,510,000: see [§7.1](#71-runes-parity-from-block-6510000).)
- `output > n_outputs`: cenotaph (flaw `EdictOutput`)
- Remaining unallocated after edicts → the default output ([§7](#7-edicts-transfers), `EDICT-003`); **a cenotaph burns all**

### 3.9 Launch-Curve Mode

Launch-curve mode is ÐLaunch inside Ðunes. A launch transaction MUST:

- etch the real Ðune in the same Dunestone,
- set `LaunchCurveOp = 1`,
- set `Premine = LaunchCurveMaxSupply`,
- allocate that premine to curve inventory outputs using normal edict/pointer rules,
- declare creator and treasury outputs so full nodes can verify later payment splits,
- omit open mint terms unless a future version explicitly defines locked/open hybrid launches.

During bonding, buys and sells are native Ðunes transactions against the curve venue. A buy declares `LaunchCurveDogeIn`, pays the creator/treasury split, spends enough real Ðune inputs from the curve inventory owner, and includes an edict moving those Ðunes to the buyer output. A sell declares `LaunchCurveTokenAmount`, spends real seller-owned Ðune inputs, pays the seller from treasury reserve inputs, and includes an edict moving sold Ðunes back to treasury/inventory. Bought units are ordinary transferable Ðune UTXO balances immediately. Graduation (`LaunchCurveOp = 4`) closes curve buy/sell and migrates remaining treasury DOGE plus unsold inventory into locked DOGE/Ðune liquidity. It does not create a new token and does not unlock previously fake balances.

Because curve inventory and reserve funds are real UTXOs, public buys and sells are normally co-signed PSBT/jobs: user wallet inputs plus treasury/launchpad inputs in one final transaction. Indexers update chart state only after the fully signed transaction lands and passes the owner/payment/edict checks.

Display tickers and display names MAY collide. Canonical identity is the ÐA: the etching txid and/or DuneId (`block:tx`).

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

Ðunes has **two identity lanes** on the same `0xD0` magic. Every etch receives a DuneId; that unique address does **not** make a unique-name etch a ÐLaunch ÐA.

| Unique etch (`0x02`) | ÐLaunch curve (`0x03`) |
| --- | --- |
| Letters are one-of-one FCFS. Lookup by name. DuneId is the unique address of that **named** asset (**THE•WHITE•DOGE** = `6324238:6`). | Letters are display and MAY collide. Lookup by **ÐA** (`DuneId` / etch txid). |
| Second unique etch of the same letters is invalid | Two launches with the same display name are two assets |

**THE•WHITE•DOGE MUST NOT be treated as a collidable ÐLaunch.** Instant market is unique etch + DXD.

Dune names use a base-26 encoding system:

- Characters: A–Z
- Separator: Bullet character `•` (allowed between words for readability)
- Minimum length: Enforced by an unlock schedule (shorter names unlock over time)
- Examples: `UNCOMMON•GOODS`, `DOGECOIN•MEME`, `WOW`

For ordinary non-launch etches, the name uniqueness check MUST strip separators before comparison. `WOW`, `W•OW`, and `WO•W` are all the same name.

For launch-curve etches (`LaunchCurveOp=1`), the name and ticker are duplicate-friendly display metadata. They MAY collide with other launches. The canonical identity is the ÐA / DuneId, so two separate `MONKCOOL` launches are distinct assets and markets even if their display labels match.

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

- `ETCH-001`: For unique-name etches (no `LaunchCurveOp=launch`), the normalized name MUST be unique. If a unique-name Dune with the same letters already exists, the etch is invalid. Launch-curve etches are exempt; their identity is the ÐA.
- `ETCH-002`: The minimum name length for a given block height is enforced by a difficulty schedule. Names shorter than the allowed minimum for the current block MUST be rejected.
- `ETCH-003`: Premine amounts, if specified, are allocated to the outputs of the etching transaction according to the edicts in the same transaction.
- `ETCH-004`: A Dune without mint terms and without a premine has zero supply and is effectively unspendable.
- `ETCH-005`: Unique-name etches with letter length < 12 MUST attach a same-tx OP_RETURN DOGE burn per [V2.md](V2.md) §3. Launch-curve etches MUST NOT be required to burn.

---

## 6. Minting

Minting claims units from a Dune's open mint allowance.

A mint transaction includes a `mint` field in the protocol message referencing the Dune ID to mint.

### MUST rules

- `MINT-001`: The referenced Dune MUST have open mint terms.
- `MINT-002`: The mint MUST occur within the block height range specified by terms (if any).
- `MINT-003`: The total number of mints MUST NOT exceed the `cap`.
- `MINT-004`: The minted amount joins the transaction's unallocated balance, so edicts can route it; whatever they leave goes to the default output (`EDICT-003`: the pointer, else the first non-`OP_RETURN` output).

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
- `EDICT-002`: Edicts apply in order. An edict whose `amount` exceeds the Dune balance still unallocated is reduced to that balance; it is not invalid, and later edicts for the same Dune receive nothing once the balance is exhausted.
- `EDICT-003`: Unallocated Dune balance (input balance plus mints and premine, minus edict allocations) goes to the **default output**: the `Pointer` (tag 22) output if it is set and below `n_outputs`, otherwise the **first output that is not an `OP_RETURN`**. It is burned only when that output is an `OP_RETURN` (a pointer may name one on purpose), or when the transaction has no non-`OP_RETURN` output. A pointer at or beyond `n_outputs` makes the dunestone a **cenotaph** (flaw `UnrecognizedEvenTag`, as in Runes). Before block 6,510,000 such a pointer was ignored; see [§7.1](#71-runes-parity-from-block-6510000).
- `EDICT-003a`: An edict that names an `OP_RETURN` output burns its amount.
- `EDICT-003b`: A transaction that spends Dune balances and carries no dunestone moves all of them to its first non-`OP_RETURN` output (burned if there is none). This is what makes a plain wallet send safe.
- `EDICT-004`: An `amount` of 0 in an edict means "send all remaining balance of this Dune."
- `EDICT-005`: Edicts referencing the same output index are cumulative.

### 7.1 Runes parity from block 6,510,000

Ðunes follows Bitcoin Runes as ord implements it (`ordinals/ord` 0.29, `runestone.rs` and `rune_updater.rs`). Five rules differed until mainnet block **6,510,000**. From that block they follow ord. Below it the earlier results stand, so no balance that was already indexed changes. Regtest and testnet use ord's rules from block 0.

| Case | From 6,510,000 (ord) | Before 6,510,000 |
| --- | --- | --- |
| Pointer ≥ `n_outputs` | Cenotaph | Ignored; remainder to the first non-`OP_RETURN` output |
| Cenotaph that carries a mint | The mint counts against the cap; its amount burns | The mint was skipped |
| Split edict, `amount = 0` | Even shares; the remainder one unit each to the first outputs | Even shares; the remainder stayed unallocated (`EDICT-003`) |
| Split edict, `amount > 0` | Each output gets `amount` until the balance runs out | Each share capped at balance ÷ outputs |
| Cenotaph that carries an etching | Reserves the name only if it is unlocked at that height and any unique-name burn is paid | Reserved any unclaimed name |

An indexer that replays this ledger MUST switch at that height.

---

## 8. Cenotaphs (Invalid Transactions)

A Cenotaph is a Dunes protocol message that is malformed or contains invalid fields. When a cenotaph is encountered:

- All Dune balances in the transaction's inputs are **burned**
- An etching in it reserves the name, with no supply and no terms, if a valid etch could have claimed it (unlocked, burn paid)
- A mint in it counts against the Dune's cap and its amount is burned (from block 6,510,000, [§7.1](#71-runes-parity-from-block-6510000))

This is a safety mechanism: rather than attempting to partially apply an ambiguous message, the protocol burns the associated balances. This makes the consequences of errors clear and deterministic.

---

## 9. Balance Model

### Input Balances

The Dune balances available in a transaction are the sum of all Dune balances held by the transaction's inputs (UTXOs being spent).

### Output Allocation

After processing edicts, each output has a balance assignment. The UTXO created by that output carries those balances.

### Burned Balances

Input Dune balance is burned (removed from supply permanently) only when it is sent to an `OP_RETURN` output by an edict or by the pointer, when the transaction has no non-`OP_RETURN` output, or when the dunestone is a cenotaph. Anything else that edicts leave unassigned goes to the default output (`EDICT-003`).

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

Unassigned balance is not burned: it goes to the default output (`EDICT-003`), which is the first non-`OP_RETURN` output unless a pointer says otherwise. That output is often the person being paid, so a wallet that omits edicts can hand someone every Dune on the inputs. Wallets MUST either cover every input balance with edicts or set the pointer to a change output they control, and MUST warn before an edict or pointer names an `OP_RETURN` output (that burns).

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
- [ ] Enforce unique-name FCFS (and skip uniqueness for launch-curve ÐA etches) plus difficulty / burn-to-etch
- [ ] Enforce mint terms (cap, height range)
- [ ] Apply edicts to redirect balances to outputs
- [ ] Send unallocated balances to the pointer output, else the first non-`OP_RETURN` output; burn only as `EDICT-003` says
- [ ] Treat malformed messages as cenotaphs and burn all input balances
- [ ] Handle reorganizations by rolling back UTXO balance state

---

*See also: [README.md](README.md) | [../../comparisons/dogenals-protocols-comparison.md](https://github.com/jonheaven/dogenals/blob/main/spec/comparisons/dogenals-protocols-comparison.md)*
