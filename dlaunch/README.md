# ÐLaunch

**Protocol Marker:** `p: "Ð:LAUNCH"`  
**Display Name:** ÐLaunch  
**Version:** 1.0  
**Status:** Launch Draft

## Overview

ÐLaunch is the definitive Dogecoin L1 launchpad standard that makes Solana-based "Doge cosplay" launchpads obsolete. It provides true native Dogecoin L1 functionality with permanent on-chain history, deterministic bonding curves, and seamless integration with the Dogenals ecosystem.

## Why ÐLaunch?

**The Problem:** Solana-based launchpads like Anoncoin.it create constant cross-chain confusion. They claim Dogecoin integration but operate entirely off-chain, leading to scams, rugs, and community backlash (PizzaPups disaster).

**The Solution:** ÐLaunch brings launchpad functionality directly to Dogecoin L1 with:
- Permanent on-chain bonding curve history
- True L1 DOGE payments (no cross-chain bridges)
- Ð𝕏 reputation gating (solves scam/drama issues)
- Integration with ÐMP marketplaces
- No cross-chain confusion ever

## Key Features

- **Bonding Curves:** Linear, exponential, and sigmoid curves
- **Graduation Mechanics:** Supply thresholds, time-based, or community governance
- **Ticker Protection:** FCFS with reputation-gated exclusivity
- **Creator Economics:** Fair revenue sharing with optional royalties
- **Reputation Gating:** Ð𝕏 integration for anti-scam protection

## Reference Implementation

**Drok** is the reference implementation for ÐLaunch, providing production-ready bonding curve calculations, graduation monitoring, and ecosystem integration.

## Quick Start

1. **For Creators:** Use Drok to launch your project with a bonding curve
2. **For Indexers:** Implement ÐLaunch validation rules
3. **For Wallets:** Add launchpad browsing and purchasing support

## Specification

See [spec.md](spec.md) for the complete normative specification.

## Integration

ÐLaunch integrates cleanly with:
- **DogeTokens:** Post-graduation token standard
- **ÐMP:** Marketplace listings for graduated tokens
- **Ð𝕏:** Reputation gating and identity verification
- **ÐMS:** Project metadata and disclosures

## Status

Launch draft ready for implementation. Reference implementation available in Drok.