# Ðunes Launch-Curve Mode

Public rules (the text other indexers should follow): <https://github.com/jonheaven/dlaunch-spec>. This folder is the private working copy.

**Native Encoding:** Ðunes `0xD0` compact launch-curve tags (version `0x03`)
**Display Name:** ÐLaunch  
**Version:** 1.0
**Status:** Launch Draft

## Overview

ÐLaunch is the product name for the Doginals **fair-launch mode inside Ðunes**: deterministic bonding curves, treasury reserve, live buy/sell history, ÐA identity, then graduation into locked free-market liquidity.

### Ðunes default + ÐA identity

Terminology: **Ðunes** is the `0xD0` product lane. Product copy says Ðunes; wire/indexer fields keep the stable `dunes` lane id and `DuneId` naming.

New launches **default** to **Ðunes**. The real Ðune exists at `launch` time with `max_supply` assigned to curve inventory UTXOs, no open mint, and display metadata. Bought Ðunes are transferable immediately. **Display tickers and names MAY collide** — canonical identity is the etching txid / DuneId, the Dogecoin-native **ÐA** (like a Solana/pump.fun CA).

This is **not** how unique-name etches work. **THE•WHITE•DOGE** is an `0x02` unique etch (`6324238:6`): one-of-one letters, unique address, DXD pool — not a curve, not a collidable ÐA.

Every launch **requires** a `treasury_address` (≠ `creator_address`) for bonding reserve, sell-back payouts, and Ð𝕏Ð LP seed at graduation.

Because the curve inventory and reserve are real UTXOs, buys and sells are normally co-signed PSBT jobs. A buy combines buyer DOGE inputs with treasury-owned Ðune inventory inputs; a sell combines seller-owned Ðune inputs with treasury DOGE payout inputs. dogex updates live chart/accounting only after the final signed transaction lands and passes native 0xD0 validation.

**Honest trust model:** Dogecoin has no covenants (no CTV). The treasury is a **hot key + indexer rules**. Indexers will not credit invalid curve txs; the key holder *can* spend inventory UTXOs as ordinary Ðunes if they ignore the venue. Graduation LP is protocol-locked in DXD. This is the L1-maxi design, not a fake PDA.

Lanes (see spec §7.1.1). **Product default is `dunes`.** Treats / DRC-20 remain in the spec for compatibility; they are not marketed as peer launchpads.

| `graduation_asset.lane` | Asset after graduate |
|-------------------------|----------------------|
| **`dunes`** (default) | Ðunes launch-native asset (`DuneId` derived from ÐA) |
| `treats` | ÐogeTreats balances (`asset_id` = launch-derived id) |
| `drc-20` | Inscription DRC-20 (legacy / optional market) |

## Lifecycle

```text
launch  →  buy / sell…  →  graduate  →  free market on chosen lane
```

During bonding, buyers trade against the launch curve and receive real Ðune balances keyed by **ÐA**, not ticker alone. If two people launch `MONKCOOL`, both are valid; the ÐA decides which market a buy/sell targets. Quotes are just quotes; balances and chart candles come from confirmed native curve transactions.

## Flagship example

`$NOIZ` / The Black Doge — see [examples/launch-noiz-treats.json](./examples/launch-noiz-treats.json).

## Spec

See [spec.md](./spec.md).

## Indexer

Reference: dogex `/api/dlaunch/*`; native wallets should build Ðunes launch-curve Dunestones and route by ÐA / DuneId over ticker-only lookups.
