# Flagship Ðunes etch parameters (v2 / 0xÐ)

**Locked canon** — matches Wow presets + [docs/ETCH_READY.md](https://github.com/jonheaven/dogenals/blob/main/docs/ETCH_READY.md).  
Do **not** invent alternate premine/supply at etch time.

The flagship SHOULD use **magic 0xD0**. Simple etches use version **0x02**. New ÐLaunch txs use **0x03**.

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

## 2. Instant-market profile (any unique etch)

Full premine, open mint **OFF**, turbo **true**. The etcher seeds a DOGE pool so the coin can trade on day one.

The classic profile adds an open free-mint race. Do **not** use classic if you want a tradeable pool on day one (free mint undercuts the market).

---

## Etch order

1. DOGENALS•OVER•DOGINALS  
2. Soft-open `/come-home` Phase 1  

## Wow

Deploy presets load supply/mint terms; encoding SHOULD prefer **v2 0xD0** for new etches once wallet ships the flag.

## dogex

Index `0xD0` only by default. Query:

```text
GET /api/dunes/dune/DOGENALSOVERDOGINALS
```

**0xÐ forever.**
