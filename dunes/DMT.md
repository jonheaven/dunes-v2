# Ðunes-native DMT — block claims as ordinary Ðune UTXOs

**Status:** Normative (issuance path) · **Wire:** existing Ðunes `0xD0` + inscription sidecar  
**Flagship:** `DOGECOIN•BITS` (letters `DOGECOINBITS`, element `bits` / catalog id `11`)  
**Naming:** Bitcoin TAP called the bits-element token `$NAT`. Our ticker is `DOGECOIN•BITS` and our protocol is **ÐMT (Ðunes)**. `dmt-nat` already exists on Dogecoin as a **TAP DMT** token on Trac's TAP Protocol (deployed at block 5,120,874; see [../tap/](https://github.com/jonheaven/dogenals/blob/main/spec/protocols/tap/README.md)), on a separate ledger. Do not etch a `$NAT` Ðune.  
**Does not change:** etch, open-mint, edicts, launch-curve, burn-to-etch, or any non-DMT Ðune  
**Why this shape:** [WHY.md](WHY.md) — for Dunes and TAP implementers. Public copy: <https://doginals.lol/docs/reference/why-dunes-v2>

---

## 0. Why this exists

Bitcoin DMT (TAP `dmt-mint`) claims a block height; the amount is a function of a header field such as `bits`. Dogecoin already has a working **Ðunes** UTXO ledger. Issuance for field commodities therefore **mints into that ledger**. There is no second DRC-20-style balance sheet and no special transfer inscription.

Classic `p:"dmt"` (address ledger + `op:"transfer"`) is **legacy / unused for product**. Do not deploy new ticks on it.

---

## 1. Two pieces (do not mix them up)

| Piece | Where | What it does |
| --- | --- | --- |
| **Ðune** | `OP_RETURN` `0xD0` etch | Creates the asset (`DuneId`, unique name). Ordinary edicts move it. |
| **DMT sidecar** | Doginals JSON inscription | Marks that Ðune as DMT, then **claims** a block. Credits land on the claim UTXO as a normal Ðune balance. |

A JSON body with `"p":"dunes"` **never** etches, mints, or transfers a regular Ðune. Indexers MUST ignore `p:"dunes"` inscriptions unless `dmt === true` (bind) or `op === "dmt-claim"`.

---

## 2. Etch (unchanged Ðunes)

`DOGECOIN•BITS` is a unique-name etch. Letters `DOGECOINBITS` (12 — no name burn). No premine. No open-mint terms.

```
OP_RETURN  0xD0  0x02  [Flags=Etching] [Dune=DOGECOINBITS] [Spacers=DOGECOIN•BITS] [Divisibility=0] [Symbol optional]
```

Rules that already apply still apply: unique-name FCFS, burn-to-etch if `len < 12`, length unlock, cenotaph on unknown even tags / unknown flag bits.

**Do not** set a new flag bit or even tag on this etch. Unknown flags cenotaph on older indexers; we refuse to fork existing Ðunes.

After etch, `mintable()` is `Unmintable` (no terms). Supply is `0` until claims.

---

## 3. Bind — mark an etched Ðune as DMT

Inscribe (Doginals envelope, `application/json` or `text/plain`):

```json
{
  "p": "dunes",
  "op": "deploy",
  "tick": "DOGECOINBITS",
  "max": "0",
  "dec": "0",
  "dmt": true,
  "elem": "<element_inscription_id>"
}
```

| Field | Required | Rules |
| --- | --- | --- |
| `p` | yes | `"dunes"` |
| `op` | yes | `"deploy"` |
| `dmt` | yes | JSON `true` (boolean). Without this the inscription is ignored. |
| `tick` | yes | Letters of an **already etched** unique Ðune (case-insensitive; `•` ignored). `DOGECOIN•BITS` → `DOGECOINBITS`. |
| `elem` | yes | Inscription id of an accepted **element** (`p:"dmt" op:"element"`). |
| `max` | no | `"0"` or omit — supply is claim-determined. |
| `dec` | no | Informational; the Ðune’s divisibility is the etch’s. Prefer `"0"`. |
| `parent` | no | Parent inscription id. If present, that inscription MUST already be indexed. |
| `prv` | no | Opaque provenance string (ECDSA + salt). Stored; not required to validate a claim. |
| `redirect_to` | no | `miner` \| `none`. **`DOGECOINBITS` defaults to `miner`.** |
| `redirect_height` | if miner | Inclusive height where public claims stop and coinbase credits begin. Default for `DOGECOINBITS`: bind height + `678_830` (~15.7 months — calendar-equivalent of TAP `$NAT` public mint). |

| Rule | Requirement |
| --- | --- |
| `DUNE-DMT-BIND-001` | First valid bind for a Ðune wins. Later binds are ignored. |
| `DUNE-DMT-BIND-002` | `tick` MUST resolve to an etched unique-name Ðune at index time (same-tx etch is allowed: dunes run first, then the sidecar). |
| `DUNE-DMT-BIND-003` | `elem` MUST be an accepted element. |
| `DUNE-DMT-BIND-004` | Bind is rejected if the Ðune already has `mints > 0` from open-mint terms (would mix issuance models). Premine already on UTXOs is left alone. |
| `DUNE-DMT-BIND-005` | Bind does not mint. |
| `DUNE-DMT-BIND-006` | After bind, `DuneEntry.mintable` is **Unmintable**. Regular Tag-20 mints produce zero. Transfers stay edicts. |

Element registration is unchanged:

```json
{
  "p": "dmt",
  "op": "element",
  "id": "11",
  "name": "bits",
  "field": "bits",
  "desc": "Dogecoin block header bits (compact difficulty target)"
}
```

First valid `element` for a given `id` wins (`DMT-ELEM-001`).

---

## 4. Claim — `dmt-claim`

```json
{
  "p": "dunes",
  "op": "dmt-claim",
  "tick": "DOGECOINBITS",
  "blk": "6124069",
  "dep": "<element_inscription_id>"
}
```

| Field | Required | Rules |
| --- | --- | --- |
| `p` | yes | `"dunes"` |
| `op` | yes | `"dmt-claim"` |
| `tick` | yes | MUST match a DMT-bound Ðune (normalize as bind). |
| `blk` | yes | Decimal integer **string** — Dogecoin height being claimed. |
| `dep` | recommended | Element inscription id. If present, MUST equal the bound `elem`. |
| `parent` | no | If present, parent inscription MUST exist. |
| `prv` | no | Stored on the claim record. |

| Rule | Requirement |
| --- | --- |
| `DUNE-DMT-CLAIM-001` | `tick` MUST be a bound DMT Ðune (`dmt: true`). Otherwise **zero tokens**, slot **not** occupied. |
| `DUNE-DMT-CLAIM-002` | Pair `(tick, blk)` MAY be claimed **once**. First **valid** claim wins. Later claims for that pair are ignored. |
| `DUNE-DMT-CLAIM-003` | `blk` MUST be ≤ the claim inscription’s block height (no future blocks). |
| `DUNE-DMT-CLAIM-003b` | Heights **`< redirect_height`** (or all heights if `redirect_to` is `none`) may be claimed at any later time until first-valid-wins. Missed public-era blocks stay open forever. |
| `DUNE-DMT-CLAIM-003c` | If `redirect_to` is `miner` and `blk >= redirect_height`, the claim is **invalid** (zero tokens, slot not occupied by the public claim). That height belongs to the coinbase path. |
| `DUNE-DMT-CLAIM-004` | Amount = `amount_for(element, blk)` (§5). Indexer MUST read the header of `blk` from chain data. |
| `DUNE-DMT-CLAIM-005` | Credit that exact amount to the **first non-`OP_RETURN` output** of the claim transaction as a normal Ðune UTXO balance (same `CF_OUTPOINT_DUNE` / address bag as edicts). |
| `DUNE-DMT-CLAIM-006` | Invalid claims (bad tick, unbound dune, future `blk`, missing header, `dep` mismatch, missing parent) produce **zero tokens** and **do not** occupy `(tick, blk)`. |
| `DUNE-DMT-CLAIM-007` | A valid claim whose computed amount is `0` still occupies the slot. |
| `DUNE-DMT-CLAIM-008` | After credit, the balance is a normal Ðune. Splits / sends use existing edict + pointer rules. No `op:"transfer"` inscription. |

---

## 4.1 Miner redirect (the work is the issuance)

This is the Satoshi loop: **the past is a commons; new work is paid.**

Casey-shaped: still UTXO bags, no extra transfer inscription, first-valid-wins, independently verifiable from the header + coinbase.

When bind has `redirect_to: "miner"` and the indexer is at height `h >= redirect_height`:

| Rule | Requirement |
| --- | --- |
| `DUNE-DMT-RED-001` | At index of block `h`, amount = `amount_for(element, h)` (same formula as a public claim). |
| `DUNE-DMT-RED-002` | Split that amount across **coinbase outputs** in proportion to each output’s DOGE value (koinu). |
| `DUNE-DMT-RED-003` | Denominator = sum of **all** coinbase output values, including `OP_RETURN`. |
| `DUNE-DMT-RED-004` | P2PKH, P2SH, and bare P2PK receive a share. P2PK is credited to the pubkey’s hash160 (the P2PKH address of that key) and the coins stay on the P2PK output. `OP_RETURN` and any other script receive no credit; their share is **burned** (`DuneEntry.burned`). |
| `DUNE-DMT-RED-005` | Each credited share is written to that coinbase **UTXO** as a normal Ðune balance, with the dune id marked miner-subsidy on the outpoint row. |
| `DUNE-DMT-RED-006` | Mark `(tick, h)` claimed (`to: "miner"`). Do not backfill blocks already indexed before the bind. |
| `DUNE-DMT-RED-007` | Dogecoin’s permanent subsidy is unchanged. This is extra miner-aligned issuance from the same header field the public just claimed. |
| `DUNE-DMT-RED-008` | A spend of a subsidy-marked outpoint **with no dunestone** splits each marked dune across outputs by DOGE value (koinu). `OP_RETURN`’s share burns. Unmarked dunes on the same inputs still use the first non-`OP_RETURN` remainder. |
| `DUNE-DMT-RED-009` | A dunestone on that spend (edicts or a cenotaph) consumes the mark. Edicts move the units. A cenotaph burns them. The mark is **not** copied onto the new outputs. One unaware hop, then normal Ðune sends. |

`DOGECOIN•BITS` tokenomics follow TAP `$NAT`, not a 2-week sprint. On Bitcoin, `dmt-nat` stayed publicly mintable from DMT support (`817705`) until miner rewards (`885588`) — `67_883` BTC blocks (~15.7 months). Then regular NAT mints are ignored and bits go to coinbase. We keep **Ðunes** as the ledger, **`DOGECOIN•BITS` as the ticker** (Bitcoin’s name for this token was `$NAT`; we do not etch a `$NAT` Ðune — TAP's `dmt-nat` has existed on Dogecoin since block 5,120,874 on Trac's own ledger), and the same **calendar length**: bind height + `678_830` Dogecoin blocks, then miner era.

`DOGECOINBITS` flagship bind (product default):

```json
{
  "p": "dunes",
  "op": "deploy",
  "tick": "DOGECOINBITS",
  "max": "0",
  "dec": "0",
  "dmt": true,
  "elem": "<element_inscription_id>",
  "redirect_to": "miner",
  "redirect_height": "<bind_height + 678830>"
}
```

Other ticks default to `redirect_to: "none"` unless they opt in.

## 5. Amount calculation (`DOGECOIN•BITS`)

Let `H` be the Dogecoin block header at height `blk`.

| Element `field` + `dt` | Amount (base units) |
| --- | --- |
| `bits` + `n` (flagship) | `H.nBits` as **u32** (same bit pattern as consensus compact target). No extra scale. |
| `nonce` + `n` | `H.nNonce` as u32 |
| `height` + `n` | `blk` as integer |

`DOGECOIN•BITS` uses element `id:"11"` / `field:"bits"` / `dt:"n"`:

```
amount(DOGECOINBITS, blk) = nBits(blk)     // e.g. 0x1e0ffff0 → 504365040
```

Indexers MUST NOT invent difficulty formulas. Read `bits` from the header (AuxPoW does not remove `nBits`).

---

## 6. First-valid-wins

1. **Name:** first successful unique etch of `DOGECOINBITS` owns the letters.  
2. **Element id:** first valid `p:"dmt" op:"element"` for `id:"11"`.  
3. **Bind:** first valid `dmt:true` deploy for that Ðune.  
4. **Claim:** first valid `dmt-claim` for `(DOGECOINBITS, blk)` while `blk < redirect_height`.  
5. **Miner slot:** first (and only) credit for `(DOGECOINBITS, h)` when `h` is indexed and `h >= redirect_height`.

Reorgs roll bind / claim / UTXO credit back with the rest of the Ðune index.

---

## 7. What we deliberately do not do

- No new even Dunestone tags or flag bits (would cenotaph or fork existing Ðunes).  
- No `p:"dunes"` JSON etch/mint/transfer for ordinary tokens.  
- No premine / team allocation on `DOGECOIN•BITS`.  
- No classic DRC-20 two-step transfer for DMT balances.  
- No merge of `DOGECOIN•BITS` into Rare Koinu ranges.

---

## 8. Indexer checklist

- [x] Existing `apply_dunestone` etch / mint / edict unchanged  
- [x] Optional `DuneEntry` fields (`dmt`, `dmt_elem`, `dmt_minted`, …) with serde defaults  
- [x] `p:"dunes"` bind + `dmt-claim` **after** the dune updater (merge into the claim UTXO)  
- [x] `(tick, blk)` uniqueness  
- [x] Header `nBits` amount
- [x] HTTP: dune detail, claims, unclaimed, supply, coinbase subsidy preview
- [x] Miner-subsidy mark on the coinbase outpoint; no-stone spend splits by DOGE (`DUNE-DMT-RED-008`)

Reference: `dogex/src/indexer/updater/dune_dmt.rs`.
