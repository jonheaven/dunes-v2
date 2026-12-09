# Ðunes — UTXO-Native Fungible Token Standard (Hero)

**Status:** **Primary fungible standard** | **Type:** Fungible Token Standard | **Storage:** OP_RETURN (UTXO model) | **Inspired by:** Bitcoin Runes

Ðunes is the **hero fungible metaprotocol** on Dogecoin. Balances live on UTXOs — transfers are normal Dogecoin spends with allocation rules, not two-step inscription transfers.

> **Classic DRC-20 is legacy** — hold existing bags as-is; there is no wrap program. See [CORE_SUITE.md](https://github.com/jonheaven/dogenals/blob/main/spec/docs/CORE_SUITE.md). Doginals are inscriptions; Ðunes is the open fungible lane.

**Product path:** magic **0xÐ (0xD0)** + version. **0xÐ is fucking cool.** Three-dialect truth: [WHY_GET_THE_D.md](https://github.com/jonheaven/dogenals/blob/main/docs/WHY_GET_THE_D.md).

---

## Protocol Summary

| Field | Value |
| --- | --- |
| **Wonky Dunes** (own lane, `/api/dunes-v1`) | `OP_RETURN` + push **`"D"` (`0x44`)** · 3-tuple edicts · different tag map |
| **OP_13** (Runes parity; dogex archive only) | `OP_RETURN` + `OP_PUSHNUM_13` (`0x5d`) — `DOGEX_DUNES_V2_ONLY=0` |
| **Ðunes** (product) | `OP_RETURN` + push **`0xD0`** + version **`0x02`** / **`0x03`** + LEB128 — [spec.md](spec.md) · [V2.md](V2.md) |
| Storage method | OP_RETURN payload, LEB128 tags (Dogecoin relay **83** bytes) |
| Operations | Etch, Mint, Edict · compact launch-curve (`0x03`) · optional parent · **DMT claims** (sidecar, [DMT.md](DMT.md)) |
| Balance model | UTXO-native |
| Flagships | [FLAGSHIP_ETCHES.md](FLAGSHIP_ETCHES.md) · [docs/ETCH_READY.md](https://github.com/jonheaven/dogenals/blob/main/docs/ETCH_READY.md) |
| Known implementations | **dogex**, **wow** `dunestone.ts` |

Wonky `"D"` is a **different protocol**, not a misspelled Ðunes. dogex indexes it on its own lane (`/api/dunes-v1/*`, `standard: "dunes"`) and never applies Ðunes rules to those UTXOs. See [WHY.md](WHY.md).

---

## Key Operations

### Etch (Deploy)

Creates a new Ðune with name, supply, divisibility, optional open mint.

**Two identity lanes (same `0xD0`):**

| Unique etch (`0x02`) | ÐLaunch (`0x03`) |
| --- | --- |
| One-of-one FCFS letters + unique DuneId. Short names pay a same-tx DOGE burn. **THE•WHITE•DOGE** is this lane (`6324238:6`) — not a curve. | Display ticker MAY collide. You look up by **ÐA** (`DuneId` / etch txid). No uniqueness burn. |

Maximalists get immutable tickers. Pioneers get any ticker from a generic address. Same UTXO asset either way.

### Mint

Claims units from open mint terms.

### Edict (Transfer)

Allocates balances across outputs. Malformed Dunestones are **cenotaphs** (burn).

### DMT claim (sidecar — does not change the wire)

`$BITS` and other field commodities **etch as ordinary Ðunes**, then inscribe `p:"dunes" op:"dmt-claim"`. Amount = header field (for `$BITS`, `nBits`). The credit is a normal UTXO balance; later sends are edicts. JSON `p:"dunes"` never etches or transfers a regular Ðune. Spec: [DMT.md](DMT.md).

### Launch-curve (ÐLaunch venue)

Compact tags on version `0x03`. Real inventory UTXOs + treasury co-sign. Graduation seeds **DXD**, not a second AMM inside the Dunestone.

---

## Documentation

| Document | Description |
| --- | --- |
| [spec.md](spec.md) | Normative Ðunes wire (`0xD0`) |
| **[V2.md](V2.md)** | Freeze notes — versions, compact curve, dropped stub tags |
| **[DMT.md](DMT.md)** | Ðunes-native DMT claims (`$BITS`) — no new even tags |
| [FLAGSHIP_ETCHES.md](FLAGSHIP_ETCHES.md) | Dual flagship etch params (`0xÐ`) |
| [vectors/conformance.json](vectors/conformance.json) | Test vectors |
| [WHY_GET_THE_D.md](https://github.com/jonheaven/dogenals/blob/main/docs/WHY_GET_THE_D.md) | Public checklist vs wonky / OP_13 |

---

## Further Reading

- [Bitcoin Runes](https://docs.ordinals.com/runes.html)
- [CORE_SUITE.md](https://github.com/jonheaven/dogenals/blob/main/spec/docs/CORE_SUITE.md)

---

*0xÐ forever. Much standards. Very Doge.*
