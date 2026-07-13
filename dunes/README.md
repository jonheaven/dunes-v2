# Ðunes — UTXO-Native Fungible Token Standard (Hero)

**Status:** **Primary Era 2 fungible standard** | **Type:** Fungible Token Standard | **Storage:** OP_RETURN (UTXO model) | **Inspired by:** Bitcoin Runes

Ðunes is the **hero fungible protocol** for Dogenals Era 2. Balances live on UTXOs — transfers are normal Dogecoin spends with allocation rules, not two-step inscription transfers.

> **Dogenals forever. Doginals / classic DRC-20 are history** — migrate via wallets + ÐLaunch graduation. See [CORE_SUITE.md](../../docs/CORE_SUITE.md).

**v2 is live as draft:** [V2.md](V2.md) — magic **0xÐ (0xD0)**, versioning, agents, native pool primitives. 0xÐ is fucking cool.

---

## Core Concept: Tokens Bound to UTXOs

In DRC-20 and Universal DRC-20, token balances are tracked in a separate indexer database. The Dogecoin blockchain only stores the operation JSON — the indexer computes who has what balance.

In Dunes, **token balances live in UTXOs**. Spending a UTXO that holds Dunes tokens transfers those tokens as part of the transaction. The protocol message (in OP_RETURN) specifies how tokens are allocated across outputs.

This has significant implications:

| Aspect | DRC-20 (Classic) | Dunes |
| --- | --- | --- |
| Balance location | Indexer database | UTXOs |
| Transfer mechanism | Two-step inscription send | UTXO spend with allocation rules |
| Accidental loss risk | High (transfer inscription can be burned) | Lower (tokens follow UTXOs) |
| Dust creation | UTXO created per inscription | Token UTXO amounts controllable |
| Protocol message | Full JSON per op | Compact encoded integer fields |

---

## Protocol Summary

| Field | Value |
| --- | --- |
| Protocol marker (v1) | `0x44` ("D") |
| Protocol marker (v2) | **`0xD0` (Ð)** + version |
| Storage method | OP_RETURN output with integer-encoded fields |
| Operations | Etch (deploy), Mint, Edict (transfer) + v2 agents/pools |
| Balance model | UTXO-native |
| Known implementations | Open-Dunes, dogex, and compatible indexers |

---

## Key Operations

### Etch (Deploy)

Creates ("etches") a new Dune with a name, supply, and divisibility.

Key parameters:
- **Name:** The Dune's identifier (uses a base-26 encoding, not arbitrary strings)
- **Symbol:** A Unicode code point for the token symbol
- **Divisibility:** How many decimal places (0–38)
- **Supply cap:** Maximum number of Dune units
- **Mint terms:** Optional open mint parameters

### Mint

Claims a portion of the Dune's mint allowance. Subject to the mint terms defined at etch time.

### Edict (Transfer)

Allocates Dune balances across transaction outputs. An edict specifies which output receives how many units of which Dune.

---

## Comparison with Bitcoin Runes

Dunes is directly inspired by Casey Rodarmor's Runes protocol on Bitcoin. The core concepts (UTXO binding, edicts, etching) are the same. Differences are primarily in:

- Protocol encoding (Dunes adapts for Dogecoin's OP_RETURN limit and transaction structure)
- Naming conventions and activation rules
- Dogecoin-specific parameters (block times, fee model)
- **v2**: Magic 0xÐ, agents, native pools, Dogecoin superpowers

---

## Documentation

| Document | Description |
| --- | --- |
| [spec.md](spec.md) | Full technical specification (v1 + base) |
| **[V2.md](V2.md)** | **Ðunes v2 draft** — 0xÐ magic, versioning, agents, pools |

---

## Further Reading

- [Bitcoin Runes Specification](https://docs.ordinals.com/runes.html) — The protocol Dunes is based on
- [../../comparisons/dogenals-protocols-comparison.md](../../comparisons/dogenals-protocols-comparison.md) — All Dogenals protocols compared

---

*Dunes is a sub-protocol of the [Dogenals](../../README.md) ecosystem. 0xÐ forever.*
