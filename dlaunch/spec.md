# ÐLaunch Protocol Specification

**Version:** 0.1  
**Status:** Launch Draft  
**Chain:** Dogecoin  
**Protocol Marker:** `p: "Ð:LAUNCH"` (indexers MUST also accept ASCII alias `p: "dlaunch"`)

---

## 1. Introduction

ÐLaunch is the Dogenals standard for **fair, native Dogecoin L1 token launches** using deterministic bonding curves. It eliminates the core failure modes of ad-hoc launches: insider premines, undisclosed team allocations, graduation manipulation, and cross-chain “Doge cosplay” launchpads.

A ÐLaunch project progresses through a bonding curve phase where every purchase is priced by a public mathematical formula inscribed at deploy time, then **graduates** into free-market trading on a chosen **token metaprotocol lane** (the graduated asset). The full lifecycle — deploy, buy, sell, graduate/migrate — is on-chain, auditable by any independent indexer, and requires no private coordination with any platform.

### 1.0 Bonding economics

Bonding DOGE does **not** all go to the creator. Each `buy` splits payment in the same reveal transaction:

| Destination | Share | Purpose |
| --- | --- | --- |
| `treasury_address` | `10000 - creator_fee_bps` | Curve reserve → seeds Ð𝕏Ð LP at graduation |
| `creator_address` | `creator_fee_bps` (default **100** = 1%, max **500**) | Creator reward during bonding |

`sell` pays the seller from the treasury (same-tx). At graduation, treasury DOGE migrates into a Ð𝕏Ð pool and LP is protocol-locked (burned/unclaimable). Creators continue to earn via `royalty_bps` (ÐMP) and optional DXD creator fee share — not by taking the full bonding vault.

**Custody:** `treasury_address` MUST differ from `creator_address`. Indexers never hold keys. Launchers SHOULD use multisig/cold for the treasury. Protocol enforcement is same-tx output verification (inscription-native).

### 1.1 Why multi-lane (Treats-first)

The Dogenals era prioritizes **ÐogeTreats** (`p:"dt"` OP_RETURN fungibles — the **Black Doge** metaprotocol) for new meme and utility tokens: atomic one-step transfers, compact wire, no inscription two-step mint UX, and a clean ticker namespace after Dogenals genesis.

ÐLaunch is therefore **not** “DRC-20 only.” It is the **fair-launch machine** for any supported Dogecoin fungible lane:

| Lane id | Graduated asset | Default for new launches |
| --- | --- | --- |
| `treats` | ÐogeTreats balances (`p:"dt"`) | **Yes (MUST for v0.2)** |
| `dunes` | Ðunes UTXO fungibles | Optional |
| `drc-20` | Inscription DRC-20 (legacy / optional market) | Optional — not the Dogenals-era default |

DRC-20 remains available for compatibility and a dedicated trading surface, but **new culture and launchpad product work targets Treats**.

ÐLaunch integrates with:

- **ÐogeTreats** — primary graduated ledger (Black Doge / `p:"dt"`).
- **Ðunes** — optional graduated UTXO fungibles.
- **DogeTokens (DRC-20)** — optional legacy graduated lane.
- **Ð𝕏** (Ðoge𝕏ID) for reputation-gated access control.
- **ÐMP** for post-graduation secondary market trading and collection metadata.
- **ÐMS** for project metadata, legal disclosures, and RWA attestations.
- **Ð𝕏Ð / AMM** product layer for free-market liquidity after graduation.

---

## 2. Status and Scope

- **Status:** Launch Draft (treasury curve + creator fees + sell + LP migrate)
- **In scope:** On-chain `launch`, `buy`, `sell`, `graduate` (with treasury→Ð𝕏Ð migrate), and `set_ticker_lock` operations; bonding curve price computation; graduation state transitions; Ð𝕏 reputation gating; post-graduation minting into a declared **asset lane**.
- **Out of scope:** Off-chain UI/UX, platform hot-wallet custody of treasury keys, cross-chain bridges, secondary market matching (ÐMP / full AMM product beyond Ð𝕏Ð Core Lite), post-graduation staking or governance beyond what ÐMP vote ops provide.
- **Compatibility:** Requires a Dogecoin inscription indexer that indexes ÐLaunch; for `lane: "treats"` also indexes ÐogeTreats v0.2 ([IDENTITY](../treats/IDENTITY.md)); for `lane: "dunes"` indexes Ðunes; for `lane: "drc-20"` indexes inscription DRC-20; optionally Ð𝕏 (reputation gating) and ÐMP (secondary).

---

## 3. Terminology

- **Launch:** A ÐLaunch project inscription created by a `launch` operation. Canonical id = **`launch_inscription_id`**.
- **Ticker:** A 1–8 character uppercase Latin **display symbol** (MAY collide across launches). When `graduation_asset.lane` is `treats`, the ticker MUST also satisfy ÐogeTreats ticker rules after normalization (1–8 alphanumeric lowercase on the Treats wire). When `lane` is `dunes`, ticker MUST be 2–8 uppercase A–Z only.
- **Bonding Curve:** A deterministic price function `price(supply)` locked on-chain at deploy time.
- **Bonding Curve Phase:** The period from launch inscription through graduation trigger, during which all purchases follow the bonding curve formula. **No free mint** on the graduated lane is allowed for that ticker during this phase (see §7.3.1).
- **Graduation:** The transition from bonding curve phase to free-market trading. Triggered when graduation conditions inscribed in the `launch` operation are met.
- **Graduation Trigger:** The on-chain condition that, when met, causes a graduation. Defined in the `launch` inscription and immutable thereafter.
- **Graduation asset / lane:** The metaprotocol that receives graduated balances (`treats` | `dunes` | `drc-20`).
- **Graduated Supply:** The total tokens credited during the bonding curve phase, which become balances on the graduated lane at graduation.
- **Creator Address:** The Dogecoin address that receives the **creator fee** slice of each `buy` (not the full bonding proceeds).
- **Treasury Address:** The Dogecoin address that receives the bonding-curve reserve (majority of each `buy`). Used for `sell` payouts and Ð𝕏Ð LP seeding at graduation. MUST differ from `creator_address`.
- **Creator fee bps:** Basis points of each buy paid to `creator_address` (default 100 = 1%, max 500).
- **Indexer:** Software that parses chain data and applies the validation rules in this spec.
- **FCFS:** First-come-first-served; determined by inscription number (lower = earlier). Applies to **launch inscription ordering**, not global ticker exclusivity.

---

## 4. Design Goals

### Goals

- Deterministic price computation from on-chain parameters only.
- **Unique launch identity** via inscription id (Solana CA-style); display tickers MAY collide.
- No premine, no team allocation, no undisclosed supply.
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

## 5. Inscription Envelope

All ÐLaunch operations MUST use the standard Dogecoin inscription envelope. Content type MUST be `application/json` or `text/plain`. The inscription body MUST be valid JSON containing at minimum `p`, `op`, and `ticker`.

```json
{
  "p": "Ð:LAUNCH",
  "op": "<operation>",
  "ticker": "<TICKER>",
  ...operation-specific fields...
}
```

Indexers MUST reject inscriptions where:

- `p` is not `"Ð:LAUNCH"` and not the alias `"dlaunch"`.
- `op` is not a defined operation name.
- `ticker` is missing, empty, or fails the ticker format check (Section 6.1).
- Required operation-specific fields are absent or of the wrong type.

Unknown additional fields MUST be ignored.

### 5.1 Protocol marker normalization

- Canonical on-wire value: **`"Ð:LAUNCH"`**.
- Indexers MUST accept `"dlaunch"` (ASCII) as equivalent and normalize stored marker to `"Ð:LAUNCH"`.

---

## 6. Ticker format (display symbol)

### 6.1 Ticker format

A valid ticker:

- MUST be 1–8 characters in length (2–8 when `graduation_asset.lane` is `dunes`).
- MUST consist only of uppercase letters (A–Z) and digits (0–9) (`dunes` lane: A–Z only).
- **No reserved tickers** at protocol level (pump.fun / Solana-style); UIs disambiguate with CA and labels (e.g. native DOGE vs Treats `$DOGE`).
- **MAY duplicate** other launches’ tickers. Colliding symbols are disambiguated by **`launch_inscription_id`** (CA).

Tickers are case-normalized to uppercase for display. A `launch` inscription with ticker `moon` is shown as `MOON`.

### 6.2 Launch identity (canonical)

- Each valid `launch` inscription creates a **distinct project** keyed by **`launch_inscription_id`**.
- Multiple `launch` inscriptions with the same normalized ticker MUST be accepted.
- Indexers MUST NOT ignore later launches solely because the ticker matches an earlier launch.
- APIs and UIs MUST show **CA** (`launch_inscription_id`) alongside ticker on every coin page, chart, and pool.

### 6.3 Optional `set_ticker_lock` (deprecated)

`set_ticker_lock` is **deprecated** (ticker squatting is no longer a protocol concern). Indexers MAY ignore lock inscriptions. New product work SHOULD NOT rely on locks.

---

## 7. Operations

### 7.1 `launch`

Creates a new ÐLaunch project and locks the bonding curve parameters on-chain.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` (or alias `"dlaunch"`) |
| `op` | string | MUST be `"launch"` |
| `ticker` | string | 1–8 chars (2–8 for `dunes`); A–Z, 0–9; display symbol (collisions allowed) |
| `name` | string | 1–64 chars |
| `max_supply` | integer | MUST be ≥ 1,000 and ≤ 1,000,000,000,000 |
| `curve_type` | string | MUST be `"linear"`, `"exponential"`, or `"sigmoid"` |
| `curve_params` | object | See Section 8 |
| `graduation_trigger` | object | See Section 9 |
| `creator_address` | string | Valid Dogecoin address |
| `treasury_address` | string | Valid Dogecoin address; MUST ≠ `creator_address` (**required**) |

**Optional Fields:**

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `creator_fee_bps` | integer | 100 | Share of each buy paid to creator (koinu); MUST be 0–500 |
| `graduation_asset` | object | `{ "lane": "treats" }` | Graduated metaprotocol; see §7.1.1 |
| `royalty_bps` | integer | 0 | Post-graduation secondary royalty in basis points; MUST be 0–500 |
| `description` | string | — | Project description; max 512 chars |
| `website` | string | — | Project website URL |
| `social_links` | object | — | Map of platform name → URL |
| `reputation_gate` | string | `"none"` | Minimum Ð𝕏 tier to buy; `"none"`, `"bronze"`, `"silver"`, `"gold"`, `"platinum"` |
| `dms_inscription_id` | string | — | Inscription ID of a linked ÐMS metadata record |

#### 7.1.1 `graduation_asset` (multi-lane)

```json
{
  "lane": "treats",
  "treats_deploy_txid": null
}
```

| Field | Type | Rules |
| --- | --- | --- |
| `lane` | string | MUST be `"treats"`, `"dunes"`, or `"drc-20"`. **Default if absent: `"treats"`.** |
| `treats_deploy_txid` | string \| null | Optional 64-hex txid of an existing ÐogeTreats deploy for this ticker. If null and `lane` is `treats`, indexers MUST **virtually deploy** Treats at graduation (or at first buy — implementation MUST document one policy and stick to it). Recommended production policy: **virtual deploy at first valid `buy`** so free `m` ops cannot race. |

When `lane` is `treats`:

- Ticker normalized for Treats wire MUST be lowercase alphanumeric **length 1–8** (same as direct ÐogeTreats deploy).
- During `bonding`, indexers MUST NOT credit free Treats `m` against this launch’s virtual asset before `graduate` (see §7.3.1).
- At graduation, holders receive Treats balances; free-market transfers use Treats `t` / burns `b`.

When `lane` is `dunes` or `drc-20`, lane-specific deploy rules from those specs apply at graduation; indexers that do not implement a lane MUST reject `launch` inscriptions that select it.

**Example (Treats-first / Black Doge era — flagship style):**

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
  "website": "https://dogenals.com/noiz",
  "reputation_gate": "none"
}
```

**Validation:**

1. Ticker MUST pass format checks (Section 6.1).
2. `max_supply` MUST be within the allowed range.
3. `curve_type` MUST be one of the three defined values.
4. `curve_params` MUST contain all required fields for the stated `curve_type` (Section 8).
5. `graduation_trigger` MUST be a valid trigger object (Section 9).
6. `creator_address` MUST be a valid Dogecoin address.
7. `treasury_address` MUST be a valid Dogecoin address and MUST NOT equal `creator_address` (case-insensitive).
8. `creator_fee_bps`, if present, MUST be 0–500; if absent, treat as **100**.
9. `royalty_bps`, if present, MUST be 0–500.
10. `reputation_gate`, if present, MUST be one of the allowed tier strings.
11. `graduation_asset.lane`, if present, MUST be a supported lane; if absent, treat as `"treats"`.
12. If lane is `treats`, ticker length MUST be 1–8 after Treats normalization.

### 7.2 `buy`

Purchases tokens during the bonding curve phase. The buyer pays DOGE; the indexer credits tokens according to the current price formula.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` (or alias `"dlaunch"`) |
| `op` | string | MUST be `"buy"` |
| `ticker` | string | MUST match an existing launch in `bonding` state |
| `amount_doge` | integer | Amount in koinu (1 DOGE = 100,000,000 koinu); MUST be > 0 |

**Validation:**

1. A `launch` inscription with the given ticker MUST exist and MUST be in `bonding` state.
2. The buyer address MUST meet the `reputation_gate` tier of the launch (if not `"none"`). The buyer is the address that receives the inscription UTXO.
3. **Payment:** Let `fee = floor(amount_doge * creator_fee_bps / 10000)` and `to_treasury = amount_doge - fee`. The inscription transaction MUST include DOGE outputs of at least `fee` koinu to `creator_address` **and** at least `to_treasury` koinu to `treasury_address`.
4. `amount_doge` MUST be ≥ the minimum price for one token unit at current supply (computed by the curve formula — indexer MUST reject dust buys below minimum unit price).
5. The computed token amount (floor of `amount_doge / current_unit_price`) MUST be ≥ 1.
6. The total sold supply after this buy MUST NOT exceed `max_supply`.

**Token credit:** Indexers credit the buyer address with `floor(amount_doge / current_unit_price)` tokens. The `current_unit_price` is computed at the supply level at the START of this transaction (pre-buy supply). Partial koinu refunds are not protocol-enforced; buyers should size orders to avoid overpayment. Indexers MUST add `to_treasury` to `treasury_raised_koinu` and `fee` to `creator_fees_koinu`.

**Example:**

```json
{
  "p": "Ð:LAUNCH",
  "op": "buy",
  "ticker": "MOON",
  "amount_doge": 50000000
}
```

### 7.2.1 `sell`

Sells bonding-curve tokens back into the treasury reserve during the bonding phase.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` |
| `op` | string | MUST be `"sell"` |
| `ticker` | string | Launch in `bonding` |
| `amount_tokens` | integer | Tokens to sell; MUST be ≥ 1 and ≤ seller balance |

**Validation:**

1. Launch MUST be in `bonding`.
2. Seller (inscription recipient) MUST hold ≥ `amount_tokens`.
3. Let `unit = unit_price(supply_before_sell)` and `doge_out = amount_tokens * unit` (saturating). `doge_out` MUST NOT exceed remaining `treasury_raised_koinu` accounting (indexer-tracked).
4. The inscription transaction MUST include a DOGE output from the economic flow of at least `doge_out` koinu to the seller address (typically funded by spending treasury UTXOs in the same reveal tx).
5. Indexers MUST debit seller balance, reduce `sold_supply` by `amount_tokens`, and subtract `doge_out` from `treasury_raised_koinu`.

**Example:**

```json
{
  "p": "Ð:LAUNCH",
  "op": "sell",
  "ticker": "MOON",
  "amount_tokens": 1000,
  "launch_inscription_id": "<optional CA>"
}
```

### 7.3 `graduate`

Triggers graduation of a launch that has met its graduation conditions. Any address MAY inscribe a `graduate` operation once conditions are met; the first valid one wins.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` (or alias `"dlaunch"`) |
| `op` | string | MUST be `"graduate"` |
| `ticker` | string | MUST match a launch in `bonding` state whose graduation trigger is satisfied |

**Validation:**

1. Launch MUST exist and be in `bonding` state.
2. The graduation trigger condition (Section 9) MUST be satisfied at the inscription block height.
3. A launch MUST NOT be graduated more than once.

**Effect:** On a valid `graduate` inscription, indexers MUST:

1. Move the launch to `graduated` state.
2. **Credit graduated supply on the launch’s `graduation_asset.lane`**, distributed to holder addresses proportional to their bonding curve purchases:
   - **`treats`:** Materialize a **virtual ÐogeTreats deploy** with `asset_id` = **`launch_inscription_id`**, `origin` = `dlaunch`, and `deploy_txid` = launch reveal txid. Credit Treats balances to curve holders keyed by `asset_id`. See [Treats IDENTITY](../treats/IDENTITY.md).
   - **`dunes`:** Materialize a Dune for the ticker (A–Z name only). **Default policy:** **virtual etch** at first valid `graduate` with `premine = sold_supply` and **no open mint terms**, then credit address balances to curve holders. Optional `graduation_asset.dunes_etch_txid` links a real Dunestone etch; if the name is already etched, reuse that `DuneId` and credit holders only. Virtual ids SHOULD set the high bit of `tx` (`0x8000_0000`) so explorers can distinguish DLaunch-materialized dunes. **DL-DUNES-001:** During bonding, free-market Dune balances for this ticker MUST NOT be credited from open mints of a colliding name while the project is in `bonding`.
   - **`drc-20`:** Mint inscription-lane DRC-20 balances under the same ticker (legacy).
3. Record the final bonding curve price as the graduation price.
4. Make the ticker available for free-market product layers (ÐMP listings where applicable; Treats transfers; Ðunes transfers; Ð𝕏Ð pools).
5. **Graduate migrate:** Register (or update) a Ð𝕏Ð DOGE/asset pool for this launch. Seed DOGE reserve from `treasury_raised_koinu` and token reserve from graduated supply (or documented seed fraction). Mark LP as **protocol-locked** (`lp_locked=true`) — shares MUST NOT be claimable/removable by the creator as a dump vector. Prefer burning LP in the index sense (Uniswap-v2 MINIMUM_LIQUIDITY style lock of the migrate mint).

**Two-layer truth:** Bonding balances are ÐLaunch inscription state (plus DOGE payments on buy/sell reveals). Free-market lane assets exist only after graduation materialization. See `docs/DLAUNCH_TWO_LAYER_TRUTH.md`.

#### 7.3.1 Bonding phase (Treats lane)

While a launch with `graduation_asset.lane == "treats"` is in `bonding`:

| Rule | Requirement |
| --- | --- |
| `DL-TREATS-001` | Curve supply for **this `launch_inscription_id`** is authoritative; unrelated direct Treats deploys with the same display ticker are **allowed** (different `asset_id`). |
| `DL-TREATS-002` | Indexers MUST NOT credit free Treats `m` ops against this launch’s virtual asset before `graduate`. |
| `DL-TREATS-003` | After `graduated`, Treats transfers (`t`) and burns (`b`) MUST use `asset_id` = launch inscription id; include `i` wire prefix when ticker is ambiguous. Recommended: no free mint remaining after graduation (supply fully from curve). |

### 7.4 `set_ticker_lock` (deprecated)

**Status:** Deprecated. Ticker squatting is obsolete under CA identity. Indexers MAY ignore these inscriptions.

**Required Fields:**

| Field | Type | Constraints |
| --- | --- | --- |
| `p` | string | MUST be `"Ð:LAUNCH"` (or alias `"dlaunch"`) |
| `op` | string | MUST be `"set_ticker_lock"` |
| `ticker` | string | MUST pass format check; MUST NOT be in active use |
| `lock_blocks` | integer | Number of blocks to hold the reservation; MUST be 1–52,560 (~365 days at ~1 min/block) |

**Validation:**

1. Ticker MUST pass format checks.
2. Ticker MUST NOT be in `bonding`, `graduated`, or `locked` state.
3. The inscription address MUST have at least a Silver Ð𝕏 tier (to prevent trivial squatting of many tickers).

**Effect:** The ticker enters `locked` state for `lock_blocks` blocks from the inscription block. After expiry, it reverts to available. The lock holder MAY convert the lock to a live launch by inscribing a `launch` with the same ticker before expiry.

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

Graduation fires at or after block height `value`. Any `graduate` inscription at height ≥ `value` is valid. `value` MUST be greater than the launch inscription block height.

### 9.3 `market_cap_doge`

```json
{
  "type": "market_cap_doge",
  "value": 1000000
}
```

Graduation fires when implied market cap (current unit price × total sold supply, in DOGE) ≥ `value` DOGE. Indexers MUST compute market cap using the price at the most recent `buy` inscription.

### 9.4 `governance_vote`

```json
{
  "type": "governance_vote",
  "quorum_pct": 51
}
```

Graduation fires when ÐMP vote operations on the launch inscription reach `quorum_pct` percent approval from current token holders. Indexers MUST compute holder weights from the current bonding curve distribution. `quorum_pct` MUST be 51–100.

---

## 10. Launch Lifecycle State Machine

```text
[none]
  │
  │ launch inscription (valid)
  ▼
[bonding]  ◄──── buy / sell inscriptions (zero or more)
  │
  │ graduate inscription (trigger satisfied)
  ▼
[graduated]
  │
  └──► DogeTokens minted; ÐMP trading available


[none]
  │
  │ set_ticker_lock (valid)
  ▼
[locked]
  │
  │ launch inscription (from lock holder, before expiry)
  ▼
[bonding]
  │
  │ lock expiry (no launch)
  ▼
[none]  (ticker available again)
```

**State definitions:**

| State | Description |
| --- | --- |
| `bonding` | Launch active; buys and sells accepted; graduation not yet triggered |
| `graduated` | Graduation trigger fired; DogeTokens minted; no more buys |
| `locked` | Ticker reserved by `set_ticker_lock`; no buys; lock can convert to `bonding` |

A launch in `graduated` state MUST NOT accept further `buy` inscriptions. A `graduate` inscription against a `graduated` launch MUST be ignored.

---

## 11. Reputation Gating

When a `launch` sets `reputation_gate` to a non-`"none"` value, indexers MUST check the buyer's Ð𝕏 tier before crediting any `buy` inscription.

| Gate Value | Required Ð𝕏 Tier | Min Score |
| --- | --- | --- |
| `"none"` | No requirement | 0 |
| `"bronze"` | Bronze or higher | 1 |
| `"silver"` | Silver or higher | 100 |
| `"gold"` | Gold or higher | 500 |
| `"platinum"` | Platinum | 2,000 |

The buyer address is the address that controls the UTXO receiving the `buy` inscription output.

If the buyer does not meet the tier requirement, the `buy` inscription MUST be ignored. No DOGE is refunded by the protocol; wallets and UIs MUST check eligibility before submitting a buy.

---

## 12. Post-Graduation Token Minting

On a valid `graduate` inscription, indexers MUST:

1. Compute the final distribution: for each address that made valid `buy` inscriptions, their proportional share of sold supply.
2. Mint DogeTokens (DRC-20 compatible) under the `ticker`. The deploy inscription is implicitly the `launch` inscription; total minted supply equals total sold during the bonding curve phase (not `max_supply`).
3. Credit each buyer address with their token balance.
4. Mark the launch as `graduated`.

DogeTokens minted at graduation MUST follow DRC-20 transfer semantics as defined in the DogeTokens spec. No premine or creator allocation is permitted beyond what was explicitly purchased via `buy` inscriptions.

If `royalty_bps` > 0, the royalty is applied to ÐMP secondary sales of the graduated token using the same mechanism as DogeRelics collection royalties.

---

## 13. Reorg Behavior

- On reorg, indexers MUST reprocess all `launch`, `buy`, `graduate`, and `set_ticker_lock` inscriptions in the affected blocks.
- FCFS ticker ordering MUST be recomputed from inscription numbers. A reorg that changes the inscription number of a `launch` may change which launch wins a contested ticker.
- `buy` inscriptions that become invalid due to reorg (e.g. launch no longer exists, buyer no longer meets tier) MUST be reverted from the token balance.
- Graduation MUST be re-evaluated at the reorg boundary.
- Indexers SHOULD maintain a reorg buffer of at least 12 blocks before finalizing ÐLaunch state.

---

## 14. Indexer Requirements

Indexers implementing ÐLaunch MUST:

1. Maintain per-ticker state: `bonding`, `graduated`, `locked`, or `none`.
2. Track cumulative sold supply per ticker, updated on every valid `buy`.
3. Compute current unit price from the bonding curve formula at each block, using the pre-buy supply.
4. Validate buyer Ð𝕏 tier against the launch's `reputation_gate` before crediting a `buy`.
5. Monitor graduation trigger conditions after every block.
6. Mint DogeTokens on graduation as described in Section 12.
7. Handle lock expiry: revert ticker to `none` state after `lock_blocks` blocks.
8. Process reorgs as described in Section 13.

Indexers SHOULD expose:

- `GET /dlaunch/launches` — list of all active launches with current price, supply, and tier.
- `GET /dlaunch/launch?id=<LAUNCH_INSCRIPTION_ID>` — full state of a single launch (canonical).
- `GET /dlaunch/launch?ticker=<TICKER>` — list or disambiguate launches sharing a display ticker (MAY return multiple).
- `GET /dlaunch/balance?id=<LAUNCH_INSCRIPTION_ID>&address=<address>` — bonding curve token balance for an address.

---

## 15. Security Considerations

### 15.1 Graduation Front-Running

Because `graduate` can be inscribed by anyone once conditions are met, no single party can block or delay graduation. The first valid `graduate` inscription wins. Indexers MUST NOT allow a second `graduate` to override the first.

### 15.2 Bonding Curve Manipulation

All curve parameters are locked on-chain at `launch` time and MUST NOT be modifiable. Indexers MUST reject any `launch` operation that attempts to reference or modify existing curve parameters. Price is deterministic from chain state; there is no manipulation surface beyond buying or not buying.

### 15.3 Rug Prevention

There is no premine. There is no creator token allocation. The creator earns only `creator_fee_bps` of each buy (default 1%) plus post-grad `royalty_bps` / DXD creator fee share — **not** the bonding treasury. The treasury seeds permanent Ð𝕏Ð liquidity (`lp_locked`). Launchers who set `treasury_address` to a key they unilaterally control can still mis-spend UTXOs outside the protocol; honest deployments use multisig/cold and only sign protocol-valid sell/migrate PSBTs. Indexers MUST reject buys/sells that fail same-tx payment rules.

### 15.4 Reputation Sybil Attacks

Ð𝕏 reputation tiers require sustained on-chain participation (time, ÐFund contributions, successful launches) that is costly to fake at scale. Indexers MUST evaluate tier from the authoritative Ð𝕏 state at the time of the `buy` inscription, not at launch time.

### 15.5 Ticker Squatting

`set_ticker_lock` requires Silver tier and a maximum reservation of ~365 days. This prevents low-cost mass squatting while allowing legitimate project preparation. Expired locks automatically release the ticker.

### 15.6 Integer Overflow

All price computations MUST use 128-bit integer arithmetic minimum. Exponential curves with high supply can produce very large numbers. Indexers MUST validate that `unit_price` fits in a 64-bit unsigned integer before accepting a `buy`. If price overflows, the launch is effectively at maximum price and no buys are valid.

Full threat model: [docs/security/threat-model.md](../../docs/security/threat-model.md).

---

## 16. Examples

Canonical examples live in [`examples/`](examples/):

- [`launch-valid.json`](examples/launch-valid.json) — valid linear curve launch (treasury required)
- [`buy-valid.json`](examples/buy-valid.json) — valid buy during bonding phase
- [`sell-valid.json`](examples/sell-valid.json) — valid sell during bonding phase
- [`graduate-valid.json`](examples/graduate-valid.json) — valid graduation
- [`set_ticker_lock-valid.json`](examples/set_ticker_lock-valid.json) — valid ticker lock

Conformance vectors: [`vectors/conformance.json`](vectors/conformance.json).

---

## 17. JSON Schemas

Machine-readable schemas: [`schemas/`](schemas/)

- [`launch.json`](schemas/launch.json)
- [`buy.json`](schemas/buy.json)
- [`sell.json`](schemas/sell.json)
- [`graduate.json`](schemas/graduate.json)
- [`set_ticker_lock.json`](schemas/set_ticker_lock.json)

---

## 18. Integration Reference

| Protocol | How ÐLaunch integrates |
| --- | --- |
| **DogeTokens (DRC-20)** | Graduated supply is minted as DRC-20 tokens under the same ticker |
| **Ð𝕏** | Reputation tiers gate `buy` access and `set_ticker_lock` eligibility |
| **ÐMP** | Graduated tokens are tradeable via ÐMP; `royalty_bps` applies to secondary sales |
| **Ð𝕏Ð** | Graduate migrates treasury DOGE into a locked DOGE/asset pool |
| **ÐMS** | `dms_inscription_id` links project metadata, legal disclosures, and RWA attestations |

---
