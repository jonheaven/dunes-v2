# Ðunes — UTXO-Native Fungible Token Standard (Hero)

**Status:** **Primary Era 2 fungible standard** | **Type:** Fungible Token Standard | **Storage:** OP_RETURN (UTXO model) | **Inspired by:** Bitcoin Runes

Ðunes is the **hero fungible protocol** for Dogenals Era 2. Balances live on UTXOs — transfers are normal Dogecoin spends with allocation rules, not two-step inscription transfers.

> **Dogenals forever. Doginals / classic DRC-20 are history** — migrate via wallets + ÐLaunch graduation. See [CORE_SUITE.md](../../docs/CORE_SUITE.md).

**v2 draft:** [V2.md](V2.md) — magic **0xÐ (0xD0)**, versioning, agents, native pool primitives. **0xÐ is fucking cool.**

---

## Protocol Summary

| Field | Value |
| --- | --- |
| **v1 magic** (production / wonky parity) | `OP_RETURN` + `OP_PUSHNUM_13` (`0x5d`) + LEB128 payload — [spec.md](spec.md) |
| **v2 magic** (Dogenals-native upgrade) | `OP_RETURN` + push **`0xD0`** + version `0x02` + LEB128 payload — [V2.md](V2.md) |
| Storage method | OP_RETURN payload, LEB128 tags |
| Operations | Etch, Mint, Edict · v2: agents, pools, burn-to-mint, soul, parent |
| Balance model | UTXO-native |
| Flagships | [FLAGSHIP_ETCHES.md](FLAGSHIP_ETCHES.md) · [docs/ETCH_READY.md](../../../docs/ETCH_READY.md) |
| Known implementations | **dogex**, **dojak** `dunestone.ts`, wonky-dogeord / dog (v1) |

> **Note:** Archaeology claiming magic `0x44` (`"D"`) is **non-conforming**. Live v1 is **OP_13** (Bitcoin Runes wire parity).

---

## Key Operations

### Etch (Deploy)

Creates a new Ðune with name, supply, divisibility, optional open mint.

### Mint

Claims units from open mint terms.

### Edict (Transfer)

Allocates balances across outputs. Malformed Dunestones are **cenotaphs** (burn).

---

## Documentation

| Document | Description |
| --- | --- |
| [spec.md](spec.md) | v1 wire format (OP_13 + LEB128) — production |
| **[V2.md](V2.md)** | **Ðunes v2** — 0xÐ, version, agents, pools |
| [FLAGSHIP_ETCHES.md](FLAGSHIP_ETCHES.md) | Dual flagship etch params (0xÐ) |
| [vectors/conformance.json](vectors/conformance.json) | Test vectors |

---

## Further Reading

- [Bitcoin Runes](https://docs.ordinals.com/runes.html)
- [CORE_SUITE.md](../../docs/CORE_SUITE.md)

---

*0xÐ forever. Much standards. Very Doge.*
