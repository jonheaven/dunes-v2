# Flagship Ðunes etch parameters (v2 / 0xÐ)

**Locked canon** — matches Dojak presets + [docs/ETCH_READY.md](../../../docs/ETCH_READY.md).  
Do **not** invent alternate premine/supply at etch time.

Both flagships SHOULD use **magic 0xD0** + **version 0x02**.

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
| Purpose | Standards culture — “Dogenals forever” |

---

## 2. THE•WHITE•DOGE (liquidity + come-home)

| Field | Value |
| --- | --- |
| Spaced name | `THE•WHITE•DOGE` |
| Letters | `THEWHITEDOGE` |
| Spacers | **132** (bits 2 + 7) |
| Name u128 | filled by encoder |
| Magic | **0xD0** |
| Version | **0x02** |
| Symbol | `🐕` |
| Divisibility | **0** |
| Premine | **42_069_000** (~10% — LP + come-home + treasury) |
| Mint amount | **420** |
| Mint cap | **901_479** → open mint ≈ 378.6M |
| ≈ Max supply | **420_690_180** (meme number) |
| Turbo | **true** |
| First pool | DOGE / THE•WHITE•DOGE |
| Purpose | Liquidity magnet + come-home rewards |

**UI:** Enable **both** Premine and Open mint (independent toggles) for direct etch. Native Ðunes launch-curve mode etches the asset inside the launch transaction instead.

---

## Etch order

1. DOGENALS•OVER•DOGINALS  
2. THE•WHITE•DOGE
3. Seed DOGE / THE•WHITE•DOGE pool
4. Soft-open `/come-home` Phase 1  

## Dojak

Deploy presets load supply/mint terms; encoding SHOULD prefer **v2 0xD0** for new etches once wallet ships the flag.

## dogex

Index both OP_13 (v1) and 0xD0 (v2). Query:

```text
GET /api/dunes/dune/DOGENALSOVERDOGINALS
GET /api/dunes/dune/THEWHITEDOGE
```

**0xÐ forever.**
