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

## 2. THE•BLACK•DOGE (liquidity + come-home)

| Field | Value |
| --- | --- |
| Spaced name | `THE•BLACK•DOGE` |
| Letters | `THEBLACKDOGE` |
| Spacers | **132** (bits 2 + 7) |
| Name u128 | `74563888408895942` |
| Magic | **0xD0** |
| Version | **0x02** |
| Symbol | `🐕` |
| Divisibility | **0** |
| Premine | **42_069_000** (~10% — LP + come-home + treasury) |
| Mint amount | **420** |
| Mint cap | **901_479** → open mint ≈ 378.6M |
| ≈ Max supply | **~420_690_000** (meme number) |
| Turbo | **true** |
| First pool | DOGE / THE•BLACK•DOGE |
| Purpose | Liquidity magnet + come-home rewards |

**UI:** Enable **both** Premine and Open mint (independent toggles). See [DLAUNCH_VS_ETCH.md](../../../docs/DLAUNCH_VS_ETCH.md) — **etch before hype**; DLaunch is optional and does not replace etching for name claim.

---

## Etch order

1. DOGENALS•OVER•DOGINALS  
2. THE•BLACK•DOGE  
3. Seed DOGE / THE•BLACK•DOGE pool  
4. Soft-open `/come-home` Phase 1  

## Dojak

Deploy presets load supply/mint terms; encoding SHOULD prefer **v2 0xD0** for new etches once wallet ships the flag.

## dogex

Index both OP_13 (v1) and 0xD0 (v2). Query:

```text
GET /api/dunes/dune/DOGENALSOVERDOGINALS
GET /api/dunes/dune/THEBLACKDOGE
```

**0xÐ forever.**
