# Flagship Ðunes etch parameters (v2 / 0xÐ)

**Locked canon** — matches Dig presets + [docs/ETCH_READY.md](https://github.com/jonheaven/dogenals/blob/main/docs/ETCH_READY.md).  
Do **not** invent alternate premine/supply at etch time.

Both flagships SHOULD use **magic 0xD0**. Simple etches use version **0x02** (WHITE already on chain). New ÐLaunch txs use **0x03**.

---

## 1. DOGENALS•OVER•DOGINALS (manifesto)

| Field | Value |
| --- | --- |
| Spaced name | `DOGENALS•OVER•DOGINALS` |
| Letters | `DOGENALSOVERDOGINALS` |
| Spacers | bits **7** and **11** |
| Magic | **0xD0** |
| Version | **0x02** |
| Symbol | `Ð` |
| Divisibility | **0** |
| Premine | **10_000_000** (1%) |
| Mint amount | **1_000** |
| Mint cap | **990_000** |
| Max supply | **1_000_000_000** |
| Turbo | false |
| Purpose | Standards culture — “Doginals forever” |

---

## 2. THE•WHITE•DOGE (liquidity + come-home)

### Instant market (recommended — day-1 chart)

| Field | Value |
| --- | --- |
| Spaced name | `THE•WHITE•DOGE` |
| Letters | `THEWHITEDOGE` |
| Spacers | **132** (bits 2 + 7) |
| Magic | **0xD0** |
| Version | **0x02** |
| Identity | **Unique-name lane** — one-of-one letters. **Not** ÐLaunch. **Not** collidable. |
| DuneId | **`6324238:6`** — unique address for this named etch (not a bonding-launch ÐA) |
| Symbol | `🐕` |
| Divisibility | **0** |
| Premine | **420_690_180** (full supply) |
| Open mint | **OFF** |
| Turbo | **true** |
| First pool | DOGE / THE•WHITE•DOGE |
| Purpose | Liquidity magnet + come-home + **instant chart** |

Operator runbook: [docs/WHITE_DOGE_INSTANT_MARKET.md](https://github.com/jonheaven/dogenals/blob/main/docs/WHITE_DOGE_INSTANT_MARKET.md).

### Classic free-mint race (optional)

| Premine | **42_069_000** (~10%) |
| Mint amount | **420** |
| Mint cap | **901_479** |
| ≈ Max supply | **420_690_180** |

Do **not** use classic if you want a tradeable pool on day one (free mint undercuts the market).

---

## Etch order

1. DOGENALS•OVER•DOGINALS  
2. THE•WHITE•DOGE
3. Seed DOGE / THE•WHITE•DOGE pool
4. Soft-open `/come-home` Phase 1  

## Dig

Deploy presets load supply/mint terms; encoding SHOULD prefer **v2 0xD0** for new etches once wallet ships the flag.

## dogex

Index `0xD0` only by default. Query:

```text
GET /api/dunes/dune/DOGENALSOVERDOGINALS
GET /api/dunes/dune/THEWHITEDOGE
```

**0xÐ forever.**
