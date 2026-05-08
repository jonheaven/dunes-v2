# Dunes — UTXO-Native Fungible Token Standard

**Type:** Fungible Token Standard | **Storage:** OP_RETURN (UTXO model) | **Inspired by:** Bitcoin Runes

Dunes is a UTXO-native fungible token protocol for Dogecoin, modeled after Bitcoin's Runes protocol. Unlike inscription-based standards (DRC-20) that track balances in an indexer's database, Dunes binds token balances directly to Dogecoin UTXOs, making token ownership intrinsic to the UTXO itself.

---

## Position in the Dogenals Ecosystem

Dunes is one of the token standards under the [Dogenals umbrella](../../README.md). It represents the most "native" approach to fungible tokens on Dogecoin — rather than layering an off-chain balance sheet on top of the chain (as DRC-20 does), Dunes makes token balances a first-class property of UTXOs.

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
| Protocol marker | `"p": "dunes"` in OP_RETURN |
| Storage method | OP_RETURN output with integer-encoded fields |
| Operations | Etch (deploy), Mint, Edict (transfer) |
| Balance model | UTXO-native |
| Known implementations | Open-Dunes and compatible indexers |

---

## Key Operations

### Etch (Deploy)

Creates ("etches") a new Dune with a name, supply, and divisibility.

```
OP_RETURN [DUNE protocol message: etch operation]
```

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

---

## Documentation

| Document | Description |
| --- | --- |
| [spec.md](spec.md) | Full technical specification |

---

## Further Reading

- [Bitcoin Runes Specification](https://docs.ordinals.com/runes.html) — The protocol Dunes is based on
- [../../comparisons/dogenals-protocols-comparison.md](../../comparisons/dogenals-protocols-comparison.md) — All Dogenals protocols compared

---

*Dunes is a sub-protocol of the [Dogenals](../../README.md) ecosystem.*
