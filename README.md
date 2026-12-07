# dunes-v2

Ðunes v2/v3: the `0xD0` binary-code fungible token protocol for Dogecoin, plus ÐMT claims and ÐLaunch
bonding curves. This is our version of Dunes, not the original Dunes protocol (the `"D"` push, live since
block 5,084,000).

Moved out of [jonheaven/dogenals](https://github.com/jonheaven/dogenals) (`spec/protocols/dunes` and
`spec/protocols/dlaunch`) with its git history on 2026-11-20. The protocol content is unchanged; only links
that pointed elsewhere in dogenals now point there by URL.

| Path | What |
| --- | --- |
| [dunes/WHY.md](dunes/WHY.md) | Why this is not original Dunes and not a TAP port (send this to other indexers) |
| [dunes/README.md](dunes/README.md) | Overview |
| [dunes/spec.md](dunes/spec.md) | Normative wire format (`0xD0`) |
| [dunes/V2.md](dunes/V2.md) | Versions `0x02`/`0x03`, compact curve, tag freeze, burn-to-etch |
| [dunes/DMT.md](dunes/DMT.md) | ÐMT claims (`$BITS`) |
| [dunes/FLAGSHIP_ETCHES.md](dunes/FLAGSHIP_ETCHES.md) | Flagship etch parameters |
| [dunes/vectors/](dunes/vectors/), [dunes/schemas/](dunes/schemas/), [dunes/examples/](dunes/examples/) | Vectors, schemas, examples |
| [dlaunch/spec.md](dlaunch/spec.md) | ÐLaunch bonding curves on Ðunes |
| [dlaunch/vectors/](dlaunch/vectors/), [dlaunch/schemas/](dlaunch/schemas/), [dlaunch/examples/](dlaunch/examples/) | Vectors, schemas, examples |

The protocol code `0xD0` is registered in [jonheaven/protocol-codes](https://github.com/jonheaven/protocol-codes).
The reference indexer is dogex (`src/dunes.rs`, `src/dlaunch.rs`, `src/indexer/updater/dune_dmt.rs`).

Local checkout: `C:\Users\jheav\dogestack\specs\dunes-v2`. Private for now.

## License

[CC0 1.0](LICENSE): dedicated to the public domain. Anyone may implement, copy or adapt this spec without asking.
