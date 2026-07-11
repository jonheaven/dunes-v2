# ÐLaunch

**Protocol Marker:** `p: "Ð:LAUNCH"` (alias `dlaunch`)  
**Display Name:** ÐLaunch  
**Version:** 0.2  
**Status:** Launch Draft

## Overview

ÐLaunch is the Dogenals **fair-launch machine** for Dogecoin L1: deterministic bonding curves, no premine, on-chain buy history, then graduation into a **token metaprotocol lane**.

### Treats-first (Black Doge era)

New launches **default** to graduating into **ÐogeTreats** (`p:"dt"`) — atomic OP_RETURN fungibles, not the old two-step inscription DRC-20 UX. That is intentional: DRC-20 memecoins on Dogecoin were sniped, hard to trade, and bad UX. ÐLaunch + Treats is the path for healthy meme and utility launches.

Lanes (see spec §7.1.1):

| `graduation_asset.lane` | Asset after graduate |
|-------------------------|----------------------|
| **`treats`** (default) | ÐogeTreats balances |
| `dunes` | Ðunes |
| `drc-20` | Inscription DRC-20 (legacy / optional market) |

## Lifecycle

```text
launch  →  buy…  →  graduate  →  free market on chosen lane
```

During bonding, Treats free-mint for that ticker is **locked** so the curve is the only supply path.

## Flagship example

`$NOIZ` / The Black Doge — see [examples/launch-noiz-treats.json](./examples/launch-noiz-treats.json).

## Spec

See [spec.md](./spec.md).

## Indexer

dogex: implement `Ð:LAUNCH` updater + APIs; Treats CF already exists for post-grad balances.

## Product

dogenals.com `/launch` — creator form → launch inscription + buy UI (Treats lane default).
