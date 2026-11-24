# Why Ðunes v2, and why DMT on it is not a TAP port

**Who this is for:** anyone who already indexes Doginals, original Dunes (`OP_RETURN "D"`), or TAP DMT (doginals.store, The Doginals Explorer, a Trac-style indexer) and wants to know what dogex is doing.

**Same page on the site:** <https://doginals.lol/docs/reference/why-dunes-v2>

**Short version:** we did not replace original Dunes, and we did not ask TAP collections to move. Ðunes v2 is a separate UTXO ledger (`OP_RETURN` `0xD0`) so new rules cannot cenotaph or desync the Dunes wallets that already shipped. DMT art stays on TAP, in the same JSON those sites already mint. The fungible header token, `DOGECOIN•BITS`, is a Ðune, because a miner payout should move like DOGE.

Wire for this repo: [spec.md](spec.md), [V2.md](V2.md), [DMT.md](DMT.md).

## Four ledgers, four jobs

People say "Dunes" and "DMT" for all of these. They do not share balances. A name can exist on more than one. Nothing bridges between them.

| Ledger | How you see it | What it is for |
| --- | --- | --- |
| **Dunes** | `OP_RETURN` then `"D"` (`0x44`). Badge **Dunes**. `standard: "dunes"`. API `/api/dunes-v1/*` | The Dunes standard other wallets already speak. dogex indexes it. We do not add rules to it. |
| **Ðunes v2** | `OP_RETURN` then `0xD0`, then a version byte. Badge **Ðunes v2**. `standard: "dunes-v2"`. API `/api/dunes/*` | Doginals' own UTXO tokens: one-step sends, unique names, launch curves, instant markets. |
| **DMT · TAP** | Inscription JSON `"p":"tap"`, `"op":"dmt-mint"`. Badge **DMT · TAP**. `standard: "tap-dmt"` | Pattern collections. Moon Dogs, Natdogs, and the TAP token `dmt-nat` (live since Dogecoin block 5,120,874). Same body doginals.store inscribes. |
| **DMT · Ðunes** | A Ðunes v2 etch (`0xD0`), then a Doginals sidecar `dmt: true`, then `dmt-claim`. Badge **DMT · Ðunes**. `standard: "dunes-dmt"`. Not an original `"D"` Dune. | Fungible tokens whose amount comes from a block header. Flagship: `DOGECOIN•BITS`. |

Taproot is none of these. Taproot is a Bitcoin consensus upgrade. Dogecoin does not need it for any row in that table.

Classic `p:"dmt"` (an address balance plus `op:"transfer"`) is an old experiment. Do not deploy a new tick on it.

## Why this is not "just use regular Dunes"

Original Dunes is a finished wire. Other indexers agree on it. Two facts make it the wrong place to hang new features:

- Its tag numbers are not Runes' tag numbers. A field that means "premine" on one dialect means something else on the other.
- An unknown even tag, or an unknown flag bit, is a **cenotaph**. The inputs' tokens burn. An odd tag is ignored, so a new indexer can credit a balance the old indexer never saw. That is a silent fork, which is worse than a burn.

ÐMT needs a bind, a per-block claim, and a later coinbase credit. Putting those on `"D"` means every existing Dunes indexer either upgrades in lockstep or destroys bags. A new magic byte is the compatible choice: a parser that only knows `"D"` or `OP_13` skips the output. No burn, no fake mint, no forked balance on the ledger those wallets already show.

`0xD0` is the byte we picked (it is the Ð). The split would still be required with a boring byte. The version after it (`0x02` unique etch, `0x03` launch curve) is how this ledger can grow without a second magic.

So when someone asks "why didn't you add it to regular Dunes?": regular Dunes stays regular Dunes. dogex indexes it on its own lane. Ðunes v2 does not spend those UTXOs and does not list those balances as its own. Holders of original Dunes do not have to migrate.

Field-by-field, including the tag-number table: <https://doginals.lol/docs/reference/dunes-vs-dunes-v2>. Three diffs people ask about by name:

- **Mint is a tag, not a claim bit.** On `"D"`, a mint is an edict with bit 48 set on the id (`1 << 48`). The minter writes the amount (capped by the per-mint limit) and the output. Amount 0 takes the whole limit, the same rule as a transfer. Tag 20 on that dialect already means Cap, so a Mint tag there is read as the cap. On `0xD0`, tag 20 only names the dune (block, then tx). The etch's terms fix the amount. Those units then follow a normal edict. v2 edicts are deltas (`Δblock`, `Δtx`, amount, output), so bit 48 of an edict is not an id.
- **The integer codec.** `"D"` uses the old ord prefix varint, which saturates: an integer that does not fit becomes the maximum and still decodes. LEB128 that does not fit is a cenotaph, same as Bitcoin Runes. Changing the `"D"` codec would re-read every stone already broadcast.
- **The version byte.** `0x02` is a unique etch. `0x03` is the compact launch curve. Tags 46–76 still decode on `0x02` so stones already broadcast stay valid. A new flag bit on a version already in the wild would cenotaph older Ðunes indexers.

## Why the fungible DMT token is not a TAP port

TAP DMT is the right tool for what doginals.store already does well.

A Moon Dogs mint is an inscription. The JSON names the block, the renderer is on-chain, and the picture is the collectible. doginals.lol mints that in the same envelope (`text/plain;charset=utf8`, keys `p`, `op`, `dep`, `tick`, `blk`) so Trac, doginals.store, and The Doginals Explorer read the same claim. We are not asking those collections to re-mint on Ðunes. `dmt-nat` on TAP is the same story: it already exists, on its own ledger, and we do not etch a Ðune named NAT beside it.

A fungible "second subsidy" is a different object. Bitcoin left `$NAT` on TAP because that was the token people had already minted. The account sheet that came with it is a poor fit for how Dogecoin is actually paid out:

- A TAP transfer is another inscription. Every send pays for an envelope. Dogecoin blocks are one minute and fees are cheap, and users still should not need a second transaction type to move a balance.
- The balance lives on an address, not on the coin. Spending the DOGE does not move the token. Bitcoin pools sat on NAT for months until someone integrated a new send path. A few pools now pay it through. Most of the miner-era supply just sits.
- Bitcoin's own follow-up was a miner-address shield, because junk inscriptions stuck to pool coinbases and jammed the wallet. That problem is the account model. It is not a reason to copy the account model.
- The NATpaper shows an `op:"reward"` inscription. On Bitcoin that was a one-time social signal. From block 885,588 the indexers ignore `dmt-mint` for `nat` and credit the coinbase themselves. Pools do not inscribe a reward on every block. Copying that JSON into a Dogecoin spec does not create the payout.

`DOGECOIN•BITS` is the same idea — amount equals the header `nBits` integer, no team formula, no premine — on the ledger Dogecoin spends already use.

1. Etch a normal Ðune (`0xD0`, no open mint). The etch does not grow a new flag bit, so old Ðunes indexers do not cenotaph.
2. A Doginals JSON sidecar binds that name to element `bits`.
3. Anyone claims a past block with `dmt-claim`. The units land on the reveal output as a normal Ðune. Missed heights stay open. There is no expiry.
4. After a public window the length of Bitcoin's (bind height + 678,830 Dogecoin blocks, about 15.7 months), new blocks credit the coinbase in proportion to DOGE. `OP_RETURN` and unknown scripts burn their share. P2PKH, P2SH, and bare P2PK (as the pubkey's hash160) receive one.
5. If the pool spends that output with no dunestone, the token splits across the new outputs by DOGE value, once. The next send is an ordinary Ðune send. A dunestone, if they write one, does whatever the edicts say.

Dogecoin's block subsidy does not fall toward zero. The Bitcoin essay about "NAT replaces the subsidy" does not transfer. What does transfer is simpler: the amount is already in the header, the miner already receives the coinbase, and the token should ride that payment instead of waiting for a new wallet integration. Merged mining does not remove `nBits`. AuxPoW is beside the header, not instead of it.

## What we want from another indexer

If you run doginals.store or a Dunes indexer, you do not have to adopt Ðunes v2 to stay compatible with us.

- **TAP collections.** Keep minting `dmt-mint` as you do now. dogex is built to agree with that wire. A second TAP tick such as `dnat` would sit beside `dmt-nat` and split one idea across two names.
- **Original Dunes.** Keep `"D"`. Point your users at `standard: "dunes"` and `/api/dunes-v1/*`. If a balance only shows under `dunes-v2`, it is a different token that happens to share letters.
- **The fungible header token.** Read [DMT.md](DMT.md). Claims are `p:"dunes"`, `op:"dmt-claim"`, on the Ðune `DOGECOINBITS`. Preview of a miner-era coinbase split: `/api/dunes/dune/DOGECOINBITS/subsidy-preview`.

None of this is a Dogecoin Core change. No soft fork, no new script version, no datadir flag. It is a metaprotocol on inscriptions and `OP_RETURN`, which is the same family Doginals and Dunes already are. The difference is that the fungible path is shaped for Dogecoin payouts, not pasted from a Bitcoin account protocol whose own miners had to learn a second wallet.
