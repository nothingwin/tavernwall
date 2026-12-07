# TavernWall

An on-chain message wall with a tip jar, built with [Gno](https://docs.gno.land)
for the Gnome Tavern Hackathon (Gno.land @ DoraHacks).

**▶ Live on the Onyx testnet:** https://onyx.testnets.gno.land/r/nym-tavernwall001/tavernwall
(realm `gno.land/r/nym-tavernwall001/tavernwall`, pure package `gno.land/p/nym-tavernwall001/tavernfmt` — deployment txs and details in the Status section below)

Pin one note (max 280 chars) to the wall — posting again replaces it.
Tip any patron's note with ugnot: coins sent with the `Tip` call are
forwarded **in full** to the note's author, and the wall keeps score
(per-note tips + a tipper leaderboard), rendered directly on gnoweb.
No backend, no separate frontend.

## Layout

```
gnowork.toml
gno.land/
  p/tavernwall/tavernfmt/   pure package: note validation, GNOT formatting
  r/tavernwall/             the realm: wall state, PostNote, Tip, Render
    tavernwall.gno          core logic
    render.gno              gnoweb rendering ("", "top", "u/<addr>")
    tavernwall_test.gno     unit tests
    z_0..z_4_filetest.gno   golden filetests (incl. abort/guard cases)
```

## Realm API

| Function | Description |
|---|---|
| `PostNote(text string)` | Pin/replace your note. One post per block per address (anti-spam), max 280 chars. |
| `Tip(author address) int64` | Forward the ugnot sent with the call to `author`; returns the tipped amount. Self-tips and tips to note-less addresses abort. |
| `Render(path string)` | `""` = wall + leaderboard · `"top"` = leaderboard · `"u/<addr>"` = one patron's note |

## Develop & test

Toolchain: prebuilt `gno`/`gnokey`/`gnodev` **v1.8.0** (GitHub Releases,
checksums verified). The binaries need a source checkout of the same
version as `GNOROOT`:

```sh
export PATH=$HOME/workspace/tools/gno/bin:$PATH
export GNOROOT=$HOME/workspace/tools/gno-src   # gnolang/gno @ v1.8.0
gno lint ./...
gno test ./...        # unit tests + filetests, all passing
gnodev                # local devnet + gnoweb on :8888 → /r/tavernwall
```

## Deploy to Onyx testnet (chain `onyx-1`)

1. Fund the deployer with test GNOT from the Faucet Hub
   (https://faucet.gno.land → Onyx Faucet; captcha-gated in the web UI).
2. Deploy the pure package, then the realm:

```sh
gnokey maketx addpkg -pkgpath gno.land/p/tavernwall/tavernfmt \
  -pkgdir ./gno.land/p/tavernwall/tavernfmt -deposit 100000ugnot \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -remote https://rpc.onyx.testnets.gno.land:443 -chainid onyx-1 \
  -broadcast tavernwall-deployer

gnokey maketx addpkg -pkgpath gno.land/r/tavernwall \
  -pkgdir ./gno.land/r/tavernwall -deposit 100000ugnot \
  -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -remote https://rpc.onyx.testnets.gno.land:443 -chainid onyx-1 \
  -broadcast tavernwall-deployer
```

3. Use it:

```sh
gnokey maketx call -pkgpath gno.land/r/tavernwall -func PostNote \
  -args "gm tavern" -gas-fee 100000ugnot -gas-wanted 2000000 \
  -remote https://rpc.onyx.testnets.gno.land:443 -chainid onyx-1 \
  -broadcast <your-key>

gnokey maketx call -pkgpath gno.land/r/tavernwall -func Tip \
  -args <author-address> -send 1500000ugnot \
  -gas-fee 100000ugnot -gas-wanted 2000000 \
  -remote https://rpc.onyx.testnets.gno.land:443 -chainid onyx-1 \
  -broadcast <your-key>
```

## Status (2026-12-05)

- ✅ Toolchain v1.8.0 installed & checksum-verified; lint clean.
- ✅ All tests pass (`gno test ./...`): 4 unit tests in the pure package,
  4 unit tests + 5 golden filetests in the realm (incl. anti-spam,
  no-coin tip, self-tip and empty-note abort cases).
- ✅ gnodev smoke test: realm deploys on a local devnet and
  `Render` serves the wall on gnoweb (HTTP 200).
- ✅ **DEPLOYED to Onyx testnet (2026-12-05)**: the chain's namespace
  verifier (`r/sys/names`) rejects arbitrary namespaces, so the deployer
  registered the name **`nym-tavernwall001`** (free, via
  `gno.land/r/sys/namereg/v0`) and deployed under it:
  - Package: `gno.land/p/nym-tavernwall001/tavernfmt`
    (tx 1d2cc396a6d60ef2d729fef9a91869a34b9cb3d6eec4dfac8f15d53f8f2cda4f)
  - Realm: `gno.land/r/nym-tavernwall001/tavernwall`
    (tx b97f070dc4b0e3f1f2cf8c18c59a043c6a37a0a3a4b9cdd87bae7730b6777cf3)
  - Live on gnoweb: https://onyx.testnets.gno.land/r/nym-tavernwall001/tavernwall
  - First note pinned by the deployer at block 1646827
    (tx ce65d64c58b632c430ea99dc4041d5d3a342761f66716e701b84e4b482dd0d5e).
  - Deployer funded with 50 test GNOT via the official agent faucet
    (faucet-agent.onyx.testnets.gno.land, no captcha); 38.16 GNOT remains.
  - Deploy notes: gnokey v1.8.0 uses `-max-deposit` (no `-deposit`);
    use large `-gas-wanted` (100M/200M) — namereg registration and
    addpkg read large state and run out of gas at README-scale values,
    while the paid fee stays the flat `-gas-fee`.
