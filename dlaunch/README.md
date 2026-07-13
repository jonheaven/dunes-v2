# ÐLaunch

**Protocol Marker:** `p: "Ð:LAUNCH"` (alias `dlaunch`)  
**Display Name:** ÐLaunch  
**Version:** 0.3  
**Status:** Launch Draft

## Overview

ÐLaunch is the Dogenals **fair-launch machine** for Dogecoin L1: deterministic bonding curves, no premine, on-chain buy history, then graduation into a **token metaprotocol lane**.

### Treats-first + CA identity (v0.3)

New launches **default** to graduating into **ÐogeTreats** (`p:"dt"`). **Display tickers MAY collide** — canonical identity is **`launch_inscription_id`** (like a Solana CA). See [Treats IDENTITY](../treats/IDENTITY.md).

Lanes (see spec §7.1.1):

| `graduation_asset.lane` | Asset after graduate |
|-------------------------|----------------------|
| **`treats`** (default) | ÐogeTreats balances (`asset_id` = launch inscription id) |
| `dunes` | Ðunes |
| `drc-20` | Inscription DRC-20 (legacy / optional market) |

## Lifecycle

```text
launch  →  buy…  →  graduate  →  free market on chosen lane
```

During bonding, curve supply is keyed by **launch inscription id**, not ticker alone.

## Flagship example

`$NOIZ` / The Black Doge — see [examples/launch-noiz-treats.json](./examples/launch-noiz-treats.json).

## Spec

See [spec.md](./spec.md).

## Indexer

Reference: dogex `/api/dlaunch/*` — prefer `?id=<launch_inscription_id>` over ticker-only lookups.
