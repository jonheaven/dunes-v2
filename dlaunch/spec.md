# Ðunes Launch-Curve Mode Specification

**Version:** 1.0
**Status:** Launch Draft  
**Chain:** Dogecoin  
**Native Encoding:** Ðunes `0xD0` Dunestone launch-curve tags

---

> **v1.1 (2026-12):** the normative launch text is now the public ÐLaunch spec (github.com/jonheaven/dlaunch-spec), sections 5–7. That text overrides anything below that disagrees. In short:
> - XYK is the only curve.
> - Vault DOGE flow is exact; the vault never pays a trade's miner fee.
> - Graduation (op 4) is a vault-signed transaction. It spends the whole unsold inventory, keeps the price-continuous seed at the vault and burns the rest via an OP_RETURN pointer.
> - The vault then trades as a locked 0.3% constant-product pool, with the creator royalty capped at 1% on buys and sells.
> - Vault operators attest with `OP_RETURN {"p":"vault","d":"<domain>"}` plus `/.well-known/dogecoin-vaults.json`.

## 1. Introduction

ÐLaunch is the product name for **Ðunes launch-curve mode**: fair, native Dogecoin L1 token launches using deterministic bonding curves. It eliminates the core failure modes of ad-hoc launches: fake pre-graduation balances, insider premines, undisclosed team allocations, graduation manipulation, and cross-chain "Doge cosplay" launchpads.

A Ðunes launch-curve project creates the real Ðune at launch, trades through a bonding curve phase where every purchase is priced by a public mathematical formula, then **graduates** by migrating the same Ðune into free-market liquidity. Buyer balances are real transferable Ðunes from the moment they are bought; graduation changes the canonical trading venue, not the token.

### 1.0 Bonding economics

Bonding DOGE does **not** all go to the creator. Each `buy` splits payment in the same reveal transaction:

| Destination | Share | Purpose |
| --- | --- | --- |
| `treasury_address` | `10000 - creator_fee_bps` | Curve reserve → seeds Ð𝕏Ð LP at graduation |
| `creator_address` | `creator_fee_bps` (default **100** = 1%, max **500**) | Creator reward during bonding |

`sell` pays the seller from the treasury (same-tx). At graduation, treasury DOGE migrates into a Ð𝕏Ð pool and LP is protocol-locked (burned/unclaimable). Creators continue to earn via `royalty_bps` (ÐMP) and optional DXD creator fee share — not by taking the full bonding vault.

**Custody:** `treasury_address` MUST differ from `creator_address`. Indexers never hold keys. Launchers SHOULD use multisig/cold for the treasury. Protocol enforcement is same-tx output verification **plus treasury co-sign** — Dogecoin has no CTV; this is a venue hot key + indexer rules, not a Core covenant.

### 1.1 Ðunes first, Treats trench second

Terminology: **Ðunes** is the `0xD0` product lane. `dunes` remains the stable JSON lane id and `DuneId` remains the indexer asset-id term. Wonky `"D"` and OP_13 are other dialects — not this protocol.

The metaprotocol launch profile prioritizes **Ðunes** for serious, long-lived launches: UTXO-native assets, ÐA-style launch identity, immediate bonding charts, launch-time asset creation, and no pretend token before graduation.

ÐLaunch is therefore **not** “DRC-20 only.” It is the **launch-curve mode of Ðunes**, with explicit compatibility lanes for other Dogecoin fungible surfaces:

| Lane id | Graduated asset | Default for new launches |
| --- | --- | --- |
| `dunes` | **Ðunes launch-native UTXO asset** | **Yes** |
| `treats` | ÐogeTreats balances (`p:"dt"`) | Explicit fast meme/trench lane |
| `drc-20` | Inscription DRC-20 (legacy / optional market) | Optional — not the Dogenals-era default |

DRC-20 remains available only as a legacy compatibility lane. New launchpad product work targets **Ðunes** by default, with **Treats** for cheaper, faster, messier meme experiments.

Ðunes launch-curve mode integrates with:

- **Ðunes** — primary launch-native UTXO asset lane.
- **ÐogeTreats** — explicit fast/trench lane (NOIZ / Black Doge Treats style).
- **DogeTokens (DRC-20)** — optional legacy graduated lane.
- **Ð𝕏** (Ðoge𝕏ID) for reputation-gated access control.
- **ÐMP** for post-graduation secondary market trading and collection metadata.
- **ÐMS** for project metadata, legal disclosures, and RWA attestations.
- **Ð𝕏Ð / AMM** product layer for free-market liquidity after graduation.

---

## 2. Status and Scope

- **Status:** Launch Draft (treasury curve + creator fees + sell + LP migrate)
- **In scope:** Native Ðunes `launch`, `buy`, `sell`, and `graduate` launch-curve operations; bonding curve price computation; same-asset graduation into locked liquidity; optional Ð𝕏 reputation gating.
- **Out of scope:** Off-chain UI/UX, platform hot-wallet custody of treasury keys, cross-chain bridges, secondary market matching (ÐMP / full AMM product beyond Ð𝕏Ð Core Lite), post-graduation staking or governance beyond what ÐMP vote ops provide.
- **Compatibility:** Requires a Dogecoin indexer that indexes Ðunes `0xD0` Dunestones and the launch-curve extension tags. Optional rich metadata MAY be attached through ÐMS or ordinary inscriptions, but launch economics do not depend on an inscription-carried metaprotocol.

---

## 3. Terminology

- **Launch:** A Ðunes etching transaction with `LaunchCurveOp=launch`. Canonical identity is the etched `DuneId` plus etching txid.
- **Ticker:** A 1–8 character uppercase Latin **display symbol** (MAY collide across launches, including Ðunes launches). When `graduation_asset.lane` is `treats`, the ticker MUST also satisfy ÐogeTreats ticker rules after normalization (1–8 alphanumeric lowercase on the Treats wire). For Ðunes, ticker is display metadata only; canonical identity is the launch ÐA / DuneId.
- **Bonding Curve:** A deterministic price function `price(supply)` locked on-chain at deploy time.
- **Bonding Curve Phase:** The period from launch through graduation trigger, during which buys/sells use the launch curve as the canonical market venue. The launch-native Ðune exists at launch; buyers receive ordinary transferable Ðune balances immediately.
- **Graduation:** The transition from bonding curve phase to free-market trading. Triggered when graduation conditions inscribed in the `launch` operation are met.
- **Graduation Trigger:** The on-chain condition that, when met, causes a graduation. Defined in the `launch` inscription and immutable thereafter.
- **Graduation asset / lane:** The metaprotocol that receives graduated balances (`dunes` | `treats` | `drc-20`).
- **Graduated Supply:** The same bought Ðune supply that already exists in holder UTXOs; graduation migrates remaining curve inventory and treasury DOGE into locked liquidity.
- **Creator Address:** The Dogecoin address that receives the **creator fee** slice of each `buy` (not the full bonding proceeds).
- **Treasury Address:** The Dogecoin address that receives the bonding-curve reserve (majority of each `buy`). Used for `sell` payouts and Ð𝕏Ð LP seeding at graduation. MUST differ from `creator_address`.
- **Creator fee bps:** Basis points of each buy paid to `creator_address` (default 100 = 1%, max 500).
- **Indexer:** Software that parses chain data and applies the validation rules in this spec.
- **ÐA / Dogecoin asset address:** The launch-native Ðune identity, displayed as the etching txid or `DuneId` (`block:tx`). This is the Dogecoin-native contract-address equivalent that distinguishes two launches with the same name or ticker. JSON APIs MAY also expose `ca` / `contract_address` aliases for developer familiarity.

---

## 4. Design Goals

### Goals

- Deterministic price computation from on-chain parameters only.
- **Unique launch identity** via native Ðune etching txid / DuneId (Solana CA-style, Dogecoin ÐA); display tickers MAY collide.
- No hidden creator premine, no undisclosed team allocation. In the Ðunes lane, the real asset exists at launch with `max_supply` assigned to curve inventory UTXOs; distribution remains governed by curve buys, normal Ðune transfers, and locked LP migration.
- Reputation gating via Ð𝕏 without requiring off-chain oracle.
- Post-graduation compatibility with existing DogeTokens ecosystem.
- Independent verifiability by any indexer from chain data alone.

### Non-Goals

- Platform custody of treasury private keys (launchers control `treasury_address`).
- Smart contract / PDA execution (Dogecoin has no EVM; enforcement is same-tx output verification).
- Cross-chain bridges or wrapped assets.
- Governance beyond ÐMP vote ops on graduated tokens.
- Guaranteed price appreciation; the bonding curve defines price, not value.

---

## 5. Native Ðunes Encoding

ÐLaunch operations are native Ðunes `0xD0` Dunestones. They are not a separate inscription JSON protocol. The launch transaction etches the real Ðune and includes launch-curve tags in the same `OP_RETURN`.

Canonical script shape:

```text
OP_RETURN <0xD0> <0x03> <LEB128 compact launch-curve payload>
```

Version **`0x03`** is required for **new** ÐLaunch txs (Dogecoin `OP_RETURN` is 83 bytes). Compact tags:

| Tag | Name | Meaning |
| --- | --- | --- |
| 46 | LaunchPacked | Bitfield: op, curve_type, fee_bps, output, creator_out, treasury_out — [V2.md](../dunes/V2.md) §2.3 |
| 48 | LaunchTarget | Repeated twice: `DuneId` block, tx; absent on launch etch |
| 50 | LaunchAmount | launch: base_price · buy: doge_in · sell: token_amount |
| 52 | LaunchAux | launch: slope · buy: min_tokens_out · sell: min_doge_out |
| 54 | LaunchGraduation | launch graduation supply (default = premine) |

`max_supply` is the etching **premine**. Creator/treasury outputs default to **1** and **2**.

Verbose tags 46–76 still **decode** on header version `0x02` only (already-broadcast txs). Wallets MUST encode compact `0x03`.

Rich project metadata SHOULD live in ÐMS or ordinary inscriptions. Product APIs MAY accept JSON request bodies to **build** these transactions; consensus launch state is the native Dunestone, not a JSON launch inscription.

**Co-sign trust:** Dogecoin has no CTV. Treasury is a hot key + indexer rules. Invalid curve txs are not credited; the key can still spend inventory as ordinary Ðunes if it ignores the venue. Graduation locks remaining inventory + reserve into DXD LP.

---

## 6. Ticker format (display symbol)

### 6.1 Ticker format

A valid ticker:

- MUST be 1–8 characters in length.
- MUST consist only of uppercase letters (A–Z) and digits (0–9).
- **No reserved tickers** at protocol level (pump.fun / Solana-style); UIs disambiguate with ÐA and labels (e.g. native DOGE vs Treats `$DOGE`).
- **MAY duplicate** other launches’ tickers. Colliding symbols are disambiguated by **ÐA / DuneId**.
- Ðunes launches MUST NOT reject a launch because another launch already uses the same `ticker` or display `name`. For example, two unrelated `MONKCOOL` launches are both valid; market adoption decides which ÐA trades.

Tickers are case-normalized to uppercase for display. A `launch` inscription with ticker `moon` is shown as `MOON`.

### 6.2 Launch identity (canonical)

- Each valid native launch Dunestone creates a **distinct project** keyed by **DuneId** and etching txid.
- Multiple launches with the same normalized ticker MUST be accepted.
- Indexers MUST NOT ignore later launches solely because the ticker matches an earlier launch.
- APIs and UIs MUST show **ÐA** (`DuneId`, plus etching txid when available) alongside ticker on every coin page, chart, and pool.

### 6.3 Optional `set_ticker_lock` (deprecated)

`set_ticker_lock` is **deprecated** (ticker squatting is no longer a protocol concern). Indexers MAY ignore lock inscriptions. New product work SHOULD NOT rely on locks.

---

## 7. Operations

### 7.1 `launch`

Creates a new ÐLaunch project and locks the bonding curve parameters on-chain.

**Required native fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `Etching` | Dunestone etch | Creates the real Ðune in this transaction |
| `Premine` / `LaunchCurveMaxSupply` | integer | MUST be equal; total supply assigned to curve inventory |
| `LaunchCurveOp` | integer | MUST be `1` |
| `LaunchCurveType` | integer | MUST be `1`, `2`, or `3` |
| `LaunchCurveBasePrice` | integer | Base price in koinu |
| `LaunchCurveGraduationSupply` | integer | Bought supply threshold |
| `LaunchCurveCreatorOutput` | integer | Output whose address receives creator fees |
| `LaunchCurveTreasuryOutput` | integer | Output whose address controls curve treasury/inventory |
| Edict body | edict list | Self-reference edict `(0:0)` assigns full premine to curve inventory output |

**Optional Fields:**

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `LaunchCurveCreatorFeeBps` | integer | 100 | Share of each buy paid to creator (koinu); MUST be 0–500 |
| `LaunchCurveSlope` | integer | 0 | Curve slope/coefficient |
| `LaunchCurveMetadata` | integer | — | Compact pointer/hash to display metadata |
| `display_ticker` | metadata | derived | 1–8 chars; collisions allowed |
| `display_name` | metadata | derived | Display name; collisions allowed |

#### 7.1.1 `graduation_asset` (multi-lane)

```json
{
  "lane": "dunes",
  "dune_name": "Monkeys Are Cool"
}
```

| Field | Type | Rules |
| --- | --- | --- |
| `lane` | string | Product-request JSON MUST be `"treats"` or `"drc-20"`. **Default if absent: `"treats"`.** Native Ðunes launches do not use JSON launch inscriptions. |
| `dune_name` | string \| null | Deprecated product-request hint. Native Ðunes display metadata lives in the 0xD0 Dunestone launch etch. |
| `dunes_etch_txid` | string \| null | Deprecated product-request hint. Canonical Ðunes identity is the launch etching txid / DuneId. |
| `treats_deploy_txid` | string \| null | Optional 64-hex txid of an existing ÐogeTreats deploy for this ticker. If null and `lane` is `treats`, indexers MUST **virtually deploy** Treats at graduation (or at first buy — implementation MUST document one policy and stick to it). Recommended production policy: **virtual deploy at first valid `buy`** so free `m` ops cannot race. |

When the native 0xD0 launch-curve lane is Ðunes:

- The display `ticker` and `dune_name` MAY collide with other launches.
- The launch ÐA (etching txid / DuneId) is the canonical Dogecoin contract-address equivalent.
- At launch time, the transaction MUST etch a Ðunes launch-native asset in launch-curve mode with:
  - `protocol_version = 2`
  - `max_supply` assigned to curve inventory UTXOs
  - no open mint terms
  - launch-curve metadata linking the DuneId to display ticker/name
  - duplicate-friendly `display_ticker` and `display_name` metadata
- This curve inventory is not a creator/team allocation. During bonding, buys transfer real Ðunes out of curve inventory to buyers; sells spend real Ðunes back into the curve reserve.
- The internal Ðunes asset name/id MUST NOT rely on the user-facing ticker when that would create global ticker squatting. ÐA / DuneId is the trading identity.

When `lane` is `treats`:

- Ticker normalized for Treats wire MUST be lowercase alphanumeric **length 1–8** (same as direct ÐogeTreats deploy).
- During `bonding`, indexers MUST NOT credit free Treats `m` against this launch’s virtual asset before `graduate` (see §7.3.1).
- At graduation, holders receive Treats balances; free-market transfers use Treats `t` / burns `b`.

When `lane` is `drc-20`, lane-specific deploy rules from that legacy spec apply at graduation; indexers that do not implement a lane MUST reject `launch` inscriptions that select it.

**Example (native Ðunes launch / duplicate ticker allowed):**

```text
0xD0 Dunestone
  Etching:
    display_ticker = MONKCOOL
    display_name   = Monkeys Are Cool
    premine        = 1000000000
    terms          = none
    turbo          = true
  LaunchCurveOp                = Launch
  LaunchCurveMaxSupply         = 1000000000
  LaunchCurveType              = Linear
  LaunchCurveBasePrice         = 1000
  LaunchCurveSlope             = 1
  LaunchCurveGraduationSupply  = 800000000
  LaunchCurveCreatorFeeBps     = 100
  LaunchCurveCreatorOutput     = <creator fee output index>
  LaunchCurveTreasuryOutput    = <curve treasury / inventory output index>
  Edict:
    (0:0, amount=1000000000, output=<curve inventory output>)

Canonical identity is the launch etching txid / DuneId (ÐA), not `MONKCOOL`.
Another creator may launch a different ÐA with the same display ticker.
```

**Example (Treats explicit / Black Doge trench style):**

```json
{
  "p": "Ð:LAUNCH",
  "op": "launch",
  "ticker": "NOIZ",
  "name": "The Black Doge",
  "max_supply": 1000000000,
  "curve_type": "linear",
  "curve_params": {
    "base_price": 1000,
    "slope": 1
  },
  "graduation_trigger": {
    "type": "supply_threshold",
    "value": 800000000
  },
  "graduation_asset": {
    "lane": "treats"
  },
  "creator_address": "DCreatorAddressHere1234567890abcdef",
  "treasury_address": "DTreasuryMultisigHere1234567890abcde",
  "creator_fee_bps": 100,
  "royalty_bps": 0,
  "description": "Flagship ÐogeTreat fair-launched via ÐLaunch bonding curve. No premine.",
  "website": "https://doginals.lol/noiz",
  "reputation_gate": "none"
}
```

**Validation:**

1. Ticker MUST pass format checks (Section 6.1).
2. `max_supply` MUST be within the allowed range.
3. `curve_type` MUST be one of the defined values (`xyk`, `linear`, `exponential`, `sigmoid`).
4. `curve_params` MUST contain all required fields for the stated `curve_type` (Section 8).
5. `graduation_trigger` MUST be a valid trigger object (Section 9).
6. `creator_address` MUST be a valid Dogecoin address.
7. `treasury_address` MUST be a valid Dogecoin address and MUST NOT equal `creator_address` (case-insensitive).
8. `creator_fee_bps`, if present, MUST be 0–500; if absent, treat as **100**.
9. `royalty_bps`, if present, MUST be 0–500.
10. `reputation_gate`, if present, MUST be one of the allowed tier strings.
11. `graduation_asset.lane`, if present, MUST be a supported lane; if absent, treat as `"dunes"`.
12. If lane is `treats`, ticker length MUST be 1–8 after Treats normalization.

### 7.2 `buy`

Purchases tokens during the bonding curve phase. The buyer pays DOGE in the same transaction, and the Dunestone edict transfers real Ðunes from curve inventory to the buyer output.

**Required native fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `LaunchCurveOp` | integer | MUST be `2` |
| `LaunchCurveTarget` | DuneId | Target launch ÐA / DuneId |
| `LaunchCurveDogeIn` | integer | Amount in koinu; MUST be > 0 |
| `LaunchCurveOutput` | integer | Buyer output index |
| `LaunchCurveMinTokensOut` | integer | Optional slippage guard |
| Edict body | edict list | MUST transfer the target Ðune amount to `LaunchCurveOutput` |

**Validation:**

1. A launch selected by `LaunchCurveTarget` MUST exist and MUST be in `bonding` state.
2. The buyer address is the address of `LaunchCurveOutput`; it MUST meet the `reputation_gate` tier if a gate is active.
3. **Payment:** Let `fee = floor(LaunchCurveDogeIn * creator_fee_bps / 10000)` and `to_treasury = LaunchCurveDogeIn - fee`. The transaction MUST include DOGE outputs of at least `fee` koinu to `creator_address` and at least `to_treasury` koinu to `treasury_address`.
4. `LaunchCurveDogeIn` MUST be ≥ the minimum price for one token unit at current supply (computed by the curve formula; indexer MUST reject dust buys below minimum unit price).
5. The computed token amount (floor of `LaunchCurveDogeIn / current_unit_price`) MUST be ≥ 1.
6. The total sold supply after this buy MUST NOT exceed `max_supply`.
7. The transaction MUST include an edict transferring at least the computed token amount of `LaunchCurveTarget` to `LaunchCurveOutput`. `amount=0` means "all remaining" under normal Ðunes edict rules and is valid only if it covers the computed amount.
8. The transaction MUST spend enough real `LaunchCurveTarget` Ðune inputs from the current curve inventory owner (`treasury_address`) to cover the computed token amount. Indexers MUST reject buy accounting if the input-side Ðune balance or owner cannot be verified, even when the edict claims the amount.

**Token credit:** The token transfer is the ordinary Ðunes UTXO result of spending treasury inventory input(s) and assigning the buyer output by edict. Indexers additionally record curve accounting/chart state: `sold_supply`, buyer curve balance, `treasury_raised_koinu`, `creator_fees_koinu`, and trade events. The `current_unit_price` is computed at the supply level at the START of this transaction (pre-buy supply). Partial koinu refunds are not protocol-enforced; buyers should size orders to avoid overpayment.

**Wallet flow:** A public buy is normally a co-signed PSBT/job: the buyer signs DOGE funding inputs, and the treasury/launchpad signs the curve-inventory Ðune input. The final transaction is broadcast only after the payment split, owner check, and edict rules are all satisfied. Wallets MUST NOT show chart fills or curve balances from unsigned quotes.

**Native tag sketch:**

```text
LaunchCurveOp=2
LaunchCurveTarget=<block>, <tx>
LaunchCurveDogeIn=50000000
LaunchCurveOutput=<buyer_vout>
Body: <target delta>, <target tx>, <tokens_out>, <buyer_vout>
```

### 7.2.1 `sell`

Sells real Ðunes back into the curve treasury during the bonding phase.

**Required native fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `LaunchCurveOp` | integer | MUST be `3` |
| `LaunchCurveTarget` | DuneId | Target launch ÐA / DuneId |
| `LaunchCurveTokenAmount` | integer | Tokens to sell; MUST be ≥ 1 |
| `LaunchCurveOutput` | integer | Seller DOGE payout output |
| `LaunchCurveTreasuryOutput` | integer | Output receiving returned Ðunes |
| `LaunchCurveMinDogeOut` | integer | Optional slippage guard |
| Edict body | edict list | MUST move sold Ðunes back to treasury/inventory output |

**Validation:**

1. Launch MUST be in `bonding`.
2. The transaction MUST spend enough real Ðune inputs for `LaunchCurveTarget` from the seller address implied by `LaunchCurveOutput` to cover `LaunchCurveTokenAmount`.
3. Let `unit = unit_price(supply_before_sell)` and `doge_out = LaunchCurveTokenAmount * unit` (saturating). `doge_out` MUST NOT exceed remaining `treasury_raised_koinu` accounting.
4. The transaction MUST include a DOGE output of at least `doge_out` koinu to the seller payout output.
5. The transaction MUST include an edict returning at least `LaunchCurveTokenAmount` of `LaunchCurveTarget` to `LaunchCurveTreasuryOutput`.
6. Indexers MUST reduce `sold_supply` by `LaunchCurveTokenAmount`, subtract `doge_out` from `treasury_raised_koinu`, and update chart/holder accounting.

**Wallet flow:** A public sell is normally a co-signed PSBT/job: the seller signs the Ðune input being sold, and the treasury/launchpad signs DOGE reserve input(s) for the payout. The final transaction is accepted only when the seller-owned Ðune spend, treasury return edict, and same-transaction DOGE payout are all valid.

**Native tag sketch:**

```text
LaunchCurveOp=3
LaunchCurveTarget=<block>, <tx>
LaunchCurveTokenAmount=1000
LaunchCurveOutput=<seller_doge_payout_vout>
LaunchCurveTreasuryOutput=<curve_inventory_vout>
Body: <target delta>, <target tx>, 1000, <curve_inventory_vout>
```

### 7.3 `graduate`

Triggers graduation of a launch that has met its graduation conditions. Any address MAY publish a native `graduate` Dunestone once conditions are met; the first valid one wins.

**Required native fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `LaunchCurveOp` | integer | MUST be `4` |
| `LaunchCurveTarget` | DuneId | Target launch ÐA / DuneId |
| Edict body | edict list | SHOULD move unsold inventory to the locked LP/pool output |

**Validation:**

1. Launch MUST exist and be in `bonding` state.
2. The graduation trigger condition (Section 9) MUST be satisfied at the inscription block height.
3. A launch MUST NOT be graduated more than once.

**Effect:** On a valid native `graduate` Dunestone, indexers MUST:

1. Move the launch to `graduated` state.
2. **Migrate the launch’s market venue**, preserving the same asset identity:
   - **`treats`:** Materialize a **virtual ÐogeTreats deploy** with `asset_id` = the launch-derived id, `origin` = `dlaunch`, and `deploy_txid` = launch transaction id. Credit Treats balances to curve holders keyed by `asset_id`. See [Treats IDENTITY](https://github.com/jonheaven/dogenals/blob/main/spec/protocols/treats/IDENTITY.md).
   - **`dunes`:** The Ðunes launch-native asset MUST already exist from the `launch` operation. It has `max_supply` assigned to curve inventory UTXOs, no open mint terms, and ÐA/display metadata. Bought tokens are already normal transferable Ðune balances. Graduation closes curve buy/sell and uses the unsold inventory plus treasury DOGE for locked DOGE/asset LP. Duplicate display tickers/names remain allowed; the asset is selected by ÐA / DuneId, not by ticker.
   - **`drc-20`:** Mint inscription-lane DRC-20 balances under the same ticker (legacy).
3. Record the final bonding curve price as the graduation price.
4. Make the ticker available for free-market product layers (ÐMP listings where applicable; Treats transfers; Ðunes transfers; Ð𝕏Ð pools).
5. **Graduate migrate:** Register (or update) a Ð𝕏Ð DOGE/asset pool for this launch. Seed DOGE reserve from `treasury_raised_koinu`. For Ðunes, seed token reserve from unsold curve inventory (`max_supply - sold_supply`) unless the launch declares a stricter seed fraction. Mark LP as **protocol-locked** (`lp_locked=true`) — shares MUST NOT be claimable/removable by the creator as a dump vector. Prefer burning LP in the index sense (Uniswap-v2 MINIMUM_LIQUIDITY style lock of the migrate mint).

**Two-layer truth:** The asset is real and transferable from launch. Bonding is the first market venue; graduation closes that curve venue and opens locked free-market liquidity for the same ÐA / DuneId. See `docs/DLAUNCH_TWO_LAYER_TRUTH.md`.

**Migration signing:** The `graduate` Dunestone is the permissionless venue-close marker once the trigger is met. Actual DOGE/Ðune pool seeding spends treasury DOGE and unsold curve inventory, so production migration is also a treasury-signed PSBT/job. Indexers MUST keep the ÐA / DuneId unchanged and MUST NOT mint a second copy of bought supply at graduation.

#### 7.3.1 Bonding phase (Ðunes lane)

While a launch with `graduation_asset.lane == "dunes"` is in `bonding`:

| Rule | Requirement |
| --- | --- |
| `DL-DUNES-001` | Display ticker/name collisions MUST be accepted. |
| `DL-DUNES-002` | The launch ÐA (etching txid / DuneId) is the canonical Dogecoin contract-address equivalent. |
| `DL-DUNES-003` | The Ðunes asset MUST exist at launch with `max_supply` assigned to curve inventory UTXOs and no open mint. |
| `DL-DUNES-004` | Buys transfer real Ðune UTXO balances to buyers immediately; sells spend real Ðune inputs back through the curve. |

#### 7.3.2 Bonding phase (Treats lane)

While a launch with `graduation_asset.lane == "treats"` is in `bonding`:

| Rule | Requirement |
| --- | --- |
| `DL-TREATS-001` | Curve supply for **this launch id** is authoritative; unrelated direct Treats deploys with the same display ticker are **allowed** (different `asset_id`). |
| `DL-TREATS-002` | Indexers MUST NOT credit free Treats `m` ops against this launch’s virtual asset before `graduate`. |
| `DL-TREATS-003` | After `graduated`, Treats transfers (`t`) and burns (`b`) MUST use the launch-derived `asset_id`; include `i` wire prefix when ticker is ambiguous. Recommended: no free mint remaining after graduation (supply fully from curve). |

### 7.4 `set_ticker_lock` (deprecated)

**Status:** Deprecated. Ticker squatting is obsolete under ÐA identity. Indexers MAY ignore these inscriptions.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` (or alias `"dlaunch"`) |
| `op` | string | MUST be `"set_ticker_lock"` |
| `ticker` | string | MUST pass format check |
| `lock_blocks` | integer | Number of blocks to hold the reservation; MUST be 1–52,560 (~365 days at ~1 min/block) |

**Validation:**

1. Ticker MUST pass format checks.
2. Indexers MAY store the lock as advisory metadata.
3. Indexers MUST NOT reject a later `launch` solely because a ticker lock exists.

**Effect:** None at consensus level. Ticker squatting is obsolete under ÐA identity.

---

## 8. Bonding Curve Formulas

All prices are in koinu (1 DOGE = 100,000,000 koinu). All supply values are integer token units.

### 8.1 Linear Curve

```text
curve_type: "linear"
```

Required `curve_params`:

| Field | Type | Constraints |
| --- | --- | --- |
| `base_price` | integer | Price per token at supply 0, in koinu; MUST be ≥ 1 |
| `slope` | integer | Koinu per token of additional price per unit of supply sold; MUST be ≥ 0 |

**Price formula:**

```text
unit_price(supply) = base_price + (supply * slope)
```

Where `supply` is the number of tokens already sold before this purchase.

### 8.2 Exponential Curve

```text
curve_type: "exponential"
```

Required `curve_params`:

| Field | Type | Constraints |
| --- | --- | --- |
| `base_price` | integer | Price per token at supply 0, in koinu; MUST be ≥ 1 |
| `growth_factor_ppm` | integer | Growth factor in parts-per-million above 1,000,000 baseline; e.g. 1,001,000 = 0.1% growth per token; MUST be > 1,000,000 |

**Price formula:**

```text
unit_price(supply) = floor(base_price * (growth_factor_ppm / 1_000_000) ^ supply)
```

Indexers MUST use integer arithmetic with at least 128-bit precision for exponentiation to prevent overflow at high supply values.

### 8.3 Sigmoid Curve

```text
curve_type: "sigmoid"
```

Required `curve_params`:

| Field | Type | Constraints |
| --- | --- | --- |
| `min_price` | integer | Price per token at supply 0, in koinu; MUST be ≥ 1 |
| `max_price` | integer | Price per token at full supply, in koinu; MUST be > `min_price` |
| `midpoint` | integer | Supply value at which price = (min_price + max_price) / 2; MUST be > 0 and < max_supply |
| `steepness_ppm` | integer | Steepness factor in parts-per-million; MUST be ≥ 1 |

**Price formula (integer approximation):**

```text
x = supply - midpoint
sigmoid_ppm = 1_000_000_000_000 / (1_000_000 + exp_approx(-steepness_ppm * x))
unit_price(supply) = min_price + floor((max_price - min_price) * sigmoid_ppm / 1_000_000_000_000)
```

Indexers MUST use an integer Taylor-series approximation for `exp_approx` with precision sufficient to agree with the reference implementation to within 1 koinu per unit. A reference implementation will be provided in `implementations/dlaunch/` when the spec reaches Candidate status.

### 8.4 XYK (constant-product) — default for native Ðunes

```text
curve_type: "xyk"
```

Native 0xÐ wire id is `4`. JSON product launches use `"xyk"`.

Required `curve_params`:

| Field | Type | Constraints |
| --- | --- | --- |
| `virtual_doge_koinu` | integer | Initial virtual DOGE reserve (koinu); MUST be ≥ 1 |
| `virtual_token` | integer | Virtual token reserve; MUST equal `max_supply` at launch |

**Reserves:** Let `vd0 = virtual_doge_koinu`, `vt0 = virtual_token`, `k = vd0 * vt0`. After treasury buys `sold` tokens:

```text
vt = vt0 - sold
vd = floor(k / vt)
```

**Buy** (after creator fee is skimmed; `doge_in` is treasury koinu):

```text
tokens_out = vt - floor(k / (vd + doge_in))
```

**Sell:**

```text
doge_out = vd - floor(k / (vt + tokens_in))
```

`doge_out` MUST NOT exceed `treasury_raised_koinu`. Solo buy then sell-all recovers treasury DOGE (not the creator-fee skim).

**Studio presets** (1M supply, ~25% leftover at graduation):

| Preset | Virtual DOGE | Raise → DXD |
| --- | --- | --- |
| Starter (default) | 14,020 Ð | 42,069 Ð |
| Pump-weight | 35,135 Ð | 100,000 Ð |

On the native etch, `base_price` carries `virtual_doge_koinu` and `graduation_supply` carries the raise target in **koinu**.

---

## 9. Graduation Triggers

The `graduation_trigger` field is an object with a mandatory `type` field and type-specific parameters.

### 9.1 `supply_threshold`

```json
{
  "type": "supply_threshold",
  "value": 800000
}
```

Graduation fires when total sold supply ≥ `value` tokens. `value` MUST be ≤ `max_supply`.

### 9.2 `block_height`

```json
{
  "type": "block_height",
  "value": 6200000
}
```

Graduation fires at or after block height `value`. Any `graduate` Dunestone at height ≥ `value` is valid. `value` MUST be greater than the launch block height.

### 9.3 `market_cap_doge`

```json
{
  "type": "market_cap_doge",
  "value": 1000000
}
```

Graduation fires when implied market cap (current unit price × total sold supply, in DOGE) ≥ `value` DOGE. Indexers MUST compute market cap using the price at the most recent valid `buy`.

### 9.4 `doge_raised`

```json
{
  "type": "doge_raised",
  "value": 4206900000000
}
```

Graduation fires when `treasury_raised_koinu` ≥ `value` (koinu). Native XYK etches encode this as `graduation_supply`. Aliases `treasury_raised` and `doge_raised_koinu` are accepted.

This is the default trigger for `curve_type: "xyk"`. Linear / exponential / sigmoid launches typically use `supply_threshold`.

### 9.5 `governance_vote`

```json
{
  "type": "governance_vote",
  "quorum_pct": 51
}
```

Graduation fires when ÐMP vote operations linked to the launch ÐA reach `quorum_pct` percent approval from current token holders. Indexers MUST compute holder weights from current Ðune ownership and launch-curve accounting. `quorum_pct` MUST be 51–100.

---

## 10. Launch Lifecycle State Machine

```text
[none]
  │
  │ launch Dunestone (valid)
  ▼
[bonding]  ◄──── buy / sell Dunestones (zero or more)
  │
  │ graduate Dunestone (trigger satisfied)
  ▼
[graduated]
  │
  └──► curve closed; locked DOGE/Ðune liquidity active


Ticker locks are advisory/deprecated and are not part of the consensus lifecycle.
```

**State definitions:**

| State | Description |
| --- | --- |
| `bonding` | Launch active; buys and sells accepted; graduation not yet triggered |
| `graduated` | Graduation trigger fired; curve buy/sell closed; free-market liquidity active |
| `locked` | Deprecated/advisory only; MUST NOT block duplicate display tickers |

A launch in `graduated` state MUST NOT accept further curve `buy` or `sell` Dunestones. A `graduate` Dunestone against a `graduated` launch MUST be ignored.

---

## 11. Reputation Gating

When launch metadata sets `reputation_gate` to a non-`"none"` value, indexers MUST check the buyer's Ð𝕏 tier before accepting any curve `buy`.

| Gate Value | Required Ð𝕏 Tier | Min Score |
| --- | --- | --- |
| `"none"` | No requirement | 0 |
| `"bronze"` | Bronze or higher | 1 |
| `"silver"` | Silver or higher | 100 |
| `"gold"` | Gold or higher | 500 |
| `"platinum"` | Platinum | 2,000 |

The buyer address is the address of the Ðune output declared by `LaunchCurveOutput`.

If the buyer does not meet the tier requirement, the `buy` MUST be ignored. No DOGE is refunded by the protocol; wallets and UIs MUST check eligibility before submitting a buy.

---

## 12. Graduation / LP Migration

On a valid native `graduate` Dunestone for the default Ðunes lane, indexers MUST:

1. Mark the launch as `graduated`.
2. Preserve the same ÐA / DuneId. No new token is created.
3. Stop accepting curve `buy` and `sell` operations.
4. Register or update the DOGE/Ðune free-market pool.
5. Seed DOGE reserve from `treasury_raised_koinu`.
6. Seed token reserve from unsold curve inventory (`max_supply - sold_supply`) unless launch terms declare a stricter migration rule.
7. Mark LP as protocol-locked.

Bought Ðunes already sit in holder UTXOs before graduation; indexers MUST NOT mint or credit a second copy at graduation. Compatibility lanes MAY materialize Treats or DRC-20 balances at graduation only when a launch explicitly selects that lane.

If `royalty_bps` > 0, the royalty is applied to ÐMP secondary sales of the graduated token using the same mechanism as DogeRelics collection royalties.

---

## 13. Reorg Behavior

- On reorg, indexers MUST reprocess all native `launch`, `buy`, `sell`, and `graduate` Dunestones in the affected blocks.
- Ðunes launch-native asset ids MUST be recomputed from etching block/tx index after reorg. A reorg may remove or replace a launch ÐA, but it MUST NOT create global ticker winners.
- `buy` or `sell` operations that become invalid due to reorg MUST be reverted from curve accounting and ordinary Ðune UTXO balance state.
- Graduation MUST be re-evaluated at the reorg boundary.
- Indexers SHOULD maintain a reorg buffer of at least 12 blocks before finalizing ÐLaunch state.

---

## 14. Indexer Requirements

Indexers implementing ÐLaunch MUST:

1. Maintain per-launch-ÐA state: `bonding` or `graduated`.
2. Track cumulative sold supply per ÐA / DuneId, updated on every valid `buy` and `sell`.
3. Compute current unit price from the bonding curve formula at each block, using the pre-buy supply.
4. Validate buyer Ð𝕏 tier against the launch's `reputation_gate` before accepting a `buy`.
5. Monitor graduation trigger conditions after every block.
6. Index the real Ðune UTXO balances and locked pool migration as described in Section 12.
7. Treat `set_ticker_lock` as advisory/deprecated metadata only.
8. Process reorgs as described in Section 13.

Indexers SHOULD expose:

- `GET /dlaunch/launches` — list of all active launches with current price, supply, and tier.
- `GET /dlaunch/launch?id=<DUNE_ID_OR_DA>` — full state of a single launch (canonical).
- `GET /dlaunch/launch?ticker=<TICKER>` — list or disambiguate launches sharing a display ticker (MAY return multiple).
- `GET /dlaunch/balance?id=<DUNE_ID_OR_DA>&address=<address>` — curve/accounting balance for an address.

---

## 15. Security Considerations

### 15.1 Graduation Front-Running

Because `graduate` can be published by anyone once conditions are met, no single party can block or delay graduation. The first valid `graduate` Dunestone wins. Indexers MUST NOT allow a second `graduate` to override the first.

### 15.2 Bonding Curve Manipulation

All curve parameters are locked on-chain at `launch` time and MUST NOT be modifiable. Indexers MUST reject any `launch` operation that attempts to reference or modify existing curve parameters. Price is deterministic from chain state; there is no manipulation surface beyond buying or not buying.

### 15.3 Rug Prevention

ÐLaunch has no hidden creator/team allocation. In the Ðunes lane, the asset exists at launch under the ÐA, but supply is assigned to curve inventory UTXOs rather than paid to the creator as a claimable allocation. Creator-claimable distribution still comes only from explicit bonding buys and locked LP migration rules. The creator earns only `creator_fee_bps` of each buy (default 1%) plus post-grad `royalty_bps` / DXD creator fee share — **not** the bonding treasury. The treasury seeds permanent Ð𝕏Ð liquidity (`lp_locked`). Launchers who set `treasury_address` to a key they unilaterally control can still mis-spend UTXOs outside the protocol; honest deployments use multisig/cold and only sign protocol-valid sell/migrate PSBTs. Indexers MUST reject buys/sells that fail same-tx payment rules.

### 15.4 Reputation Sybil Attacks

Ð𝕏 reputation tiers require sustained on-chain participation (time, ÐFund contributions, successful launches) that is costly to fake at scale. Indexers MUST evaluate tier from the authoritative Ð𝕏 state at the time of the `buy`, not at launch time.

### 15.5 Ticker Squatting

Ticker squatting is not a consensus problem in ÐLaunch v1. Display tickers and names MAY collide. The launch ÐA / DuneId identifies the coin, so a later `MONKCOOL` launch does not steal an earlier `MONKCOOL`; it creates a different market competing for attention.

### 15.6 Integer Overflow

All price computations MUST use 128-bit integer arithmetic minimum. Exponential curves with high supply can produce very large numbers. Indexers MUST validate that `unit_price` fits in a 64-bit unsigned integer before accepting a `buy`. If price overflows, the launch is effectively at maximum price and no buys are valid.

Full threat model: [docs/security/threat-model.md](https://github.com/jonheaven/dogenals/blob/main/spec/docs/security/threat-model.md).

---

## 16. Examples

Canonical product request examples live in [`examples/`](examples/). Native conformance vectors SHOULD be preferred by wallets and indexers:

- [`launch-valid.json`](examples/launch-valid.json) — valid linear curve launch (treasury required)
- [`buy-valid.json`](examples/buy-valid.json) — valid buy during bonding phase
- [`sell-valid.json`](examples/sell-valid.json) — valid sell during bonding phase
- [`graduate-valid.json`](examples/graduate-valid.json) — valid graduation
- [`set_ticker_lock-valid.json`](examples/set_ticker_lock-valid.json) — deprecated advisory ticker lock

Conformance vectors: [`vectors/conformance.json`](vectors/conformance.json).

---

## 17. Product Request Schemas

Machine-readable JSON schemas in [`schemas/`](schemas/) describe product/API request bodies that can build native Dunestones. They are not the consensus wire format.

- [`launch.json`](schemas/launch.json)
- [`buy.json`](schemas/buy.json)
- [`sell.json`](schemas/sell.json)
- [`graduate.json`](schemas/graduate.json)
- [`set_ticker_lock.json`](schemas/set_ticker_lock.json)

---

## 18. Integration Reference

| Protocol | How ÐLaunch integrates |
| --- | --- |
| **Ðunes** | Default launch-native UTXO asset; real asset exists at launch with curve inventory and ÐA/display metadata |
| **ÐogeTreats** | Explicit trench lane; asset id = launch-derived id |
| **DogeTokens (DRC-20)** | Legacy graduated supply may be minted under the same display ticker |
| **Ð𝕏** | Reputation tiers may gate `buy` access |
| **ÐMP** | Graduated tokens are tradeable via ÐMP; `royalty_bps` applies to secondary sales |
| **Ð𝕏Ð** | Graduate migrates treasury DOGE into a locked DOGE/asset pool |
| **ÐMS** | `dms_inscription_id` links project metadata, legal disclosures, and RWA attestations |

---
