# Awesome Bitcoin BLAKE [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Mind map](https://mindstr.org/badge.svg)](https://mindstr.org/?uri=https://bitcoin-blake.github.io/awesome-bitcoin-blake/mindstr/index.jsonld)

> A curated list of nodes, wallets, servers, explorers, pools, tools and docs for the Bitcoin BLAKE2b chain.

On 8 August 2026 Bitcoin Knots nodes enforcing BIP-110 (the Reduced Data Temporary Softfork, RDTS) parted from the SHA256d chain at block 961,632. That branch produced only eight blocks in three weeks. On 30 August 2026, at block **961,640**, it changed proof-of-work from SHA256d to BLAKE2b (Knots [PR #359](https://github.com/bitcoinknots/bitcoin/pull/359)). Block headers are now 164 bytes (header v2), so most existing wallets, Electrum servers and explorers need patches to follow the chain. This list tracks what works today.

Everything here is community maintained. **Verify releases and signatures yourself.** Listing is not an endorsement. Flags in *italics* mark experimental, testnet-only, closed-source or unmaintained entries.

**There is nothing to claim.** Coins you held in self-custody before block 961,632 already exist on the BLAKE2b chain under your existing keys. Any site, message or tool that asks for a seed phrase or private key to "claim", "redeem" or "unlock" fork coins is a scam. See [Beware of BIP110/Blake BTC scams](https://thebitcoinmanual.com/articles/beware-of-bip110-blake-btc-scams/).

## Contents

- [Chain parameters](#chain-parameters)
- [Nodes](#nodes)
- [Wallets](#wallets)
- [Electrum servers](#electrum-servers)
- [Explorers](#explorers)
- [Mining](#mining)
- [Node packaging](#node-packaging)
- [Hardware signers](#hardware-signers)
- [Libraries](#libraries)
- [Lightning](#lightning)
- [Cross-chain and replay](#cross-chain-and-replay)
- [Exchanges](#exchanges)
- [Specs and documentation](#specs-and-documentation)
- [Community and news](#community-and-news)
- [Contributing](#contributing)

## Chain parameters

Read from `src/kernel/chainparams.cpp`, `src/kernel/chainparamsbase.cpp` and `src/consensus/params.h` at Knots tag `v29.4.1.knots20260508`. PRs #357, #358, #359 and #385 are in the tag even though they still show as open on GitHub, so check the source, not the PR state.

| Parameter | Mainnet | Testnet4 |
|---|---|---|
| Proof-of-work | BLAKE2b-256, header v2 (164 bytes), target shift 22 | same, target shift 20 |
| Last shared block with SHA256d chain | 961,631 | |
| First RDTS-only block | 961,632 (8 August 2026) | |
| First BLAKE2b block | 961,640 (30 August 2026), hash `0000000000000050c1e5f69672f459293be14f46e5a494e7a8c8541396f18eeb` | 150,308 |
| Headline committed at the fork | `8-30 NYPost Deride And Conquer` | |
| RDTS block weight limit | 800 kWU from 961,640 until median time past 2027-09-01 00:00 UTC | until 2026-10-13 15:00 UTC |
| Replay protection | Opt-in `SIGHASH_UNIFIED` flag 0x20 per signature, so `SIGHASH_ALL` becomes 0x21. Knots [PR #357](https://github.com/bitcoinknots/bitcoin/pull/357), shipped in 29.4.1 | same |
| P2P magic | `f9 be b4 d9` (unchanged) | `1c 16 3f 28` |
| P2P / RPC ports | 8333 / 8332 (unchanged) | 48333 / 48332 |
| Address prefixes | unchanged (`1`, `3`, `bc1`) | unchanged (`tb1`) |
| DNS seeds marked as supporting the hardfork | `dnsseed.bitcoin.dashjr-list-of-p2p-nodes.us`, `seed.bitcoin.haf.ovh` (the other seven upstream seeds remain listed) | `seed.testnet-bitcoin.haf.ovh` |
| Reference implementation | Bitcoin Knots `v29.4.1.knots20260508` | same |

## Nodes

- [Bitcoin Knots](https://github.com/bitcoinknots/bitcoin) - Reference full node. Release `v29.4.1.knots20260508` carries the BLAKE2b hardfork, flag-day RDTS and the unified opt-in sighash. The built-in wallet works on the new chain and signs with the unified sighash.
- [Bitcoin Knots website](https://bitcoinknots.org/) - Binaries and signatures.
- [Knots release notes](https://github.com/bitcoinknots/bitcoin/blob/v29.4.1.knots20260508/doc/release-notes.md) - What changed in the hardfork release, including the new header fields exposed over RPC.
- [Knots Guix attestations](https://github.com/bitcoinknots/guix.sigs) - Reproducible build signatures for the release.
- [Bitcoin Peer Map](https://github.com/spyhunter493/Bitcoin-Peer-Map) - Self-hosted Docker dashboard for Bitcoin Knots that maps connected peers by location, network and service provider, provides peer management controls.
  
## Wallets

- [Sparrow (BLAKE2b build)](https://github.com/paulscode/sparrow/releases) - Paul Lamb's Sparrow 2.5.5 on the `blake2b` branch. Follows the BLAKE2b chain and signs with the unified opt-in sighash for replay protection. Needs electrs-pruned, which implements the header extension this build expects.
- [Shrike](https://github.com/privkeyio/shrike) - Sparrow fork that follows the BLAKE2b chain and signs with the unified opt-in sighash, with per-keystore replay-protection marking for hardware and watch-only signers. Continues the archived AcesHigh70 work. *Unaudited, binaries unsigned.*
- [Crossbill](https://github.com/crossbill-wallet/crossbill) - iPhone wallet, formerly Shrike for iPhone, that talks only to your own Knots node over Tor and signs with the unified sighash. Opens wallets you already use in Shrike with no rescan, keeps the seed in the Keychain behind Face ID, and can sign with Paperclip's BLAKE2b Krux. Apache-2.0. *New, unaudited, built yourself with Xcode.*
- [Bitcoin Knots wallet](https://github.com/bitcoinknots/bitcoin) - The node's own wallet. Supports `SIGHASH_UNIFIED` from the command line and GUI.
- [Electrum-XBT](https://github.com/bitcoin-blake/electrum-xbt) - Fork of Electrum 4.8 that follows the 164-byte header v2 chain, requires v2 at and above the fork height so it cannot drift onto the SHA256d chain, and signs every spend with the unified sighash. Knots PR 419 coinbase maturity, XBT units, Electrum's seeds, wallets and Qt GUI. Checked against Knots' own header and sighash vectors. *Testnet4 only as of 11 October 2026, with a public server in its default list. Mainnet code is complete and verified against real headers but switched off: no mainnet server exists and no mainnet spend has been made. Software wallets only: its hardware-wallet plugins don't pass the unified sighash, although patched firmware such as the [hardware signers](#hardware-signers) below can sign it.*
- [blake playground](https://github.com/play-grounds/blake) - The same wallet as blaketest switched to mainnet. [Live](https://play-grounds.github.io/blake/). *Experimental and unaudited, keys stored unencrypted in the browser, small amounts only.*
- [blaketest](https://github.com/bitcoin-blake/blaketest) - Client-side taproot web wallet for the chain's testnet4, signing with the unified sighash. Keys stay in the browser, API base overridable to point at your own node. [Live](https://bitcoin-blake.github.io/blaketest/). *Testnet4 only.*
- [Kilombino Bitcoin-Blake2b wallet](https://github.com/Kilombino/pyblock-watch) - Android wallet that watches any xpub across both chains side by side, or spends as a hot wallet whose seed is generated on the phone from physical dice and held behind Android Keystore biometrics. Apache-2.0, reproducible builds, no Google Play Services, and the BLAKE2b side can point at your own Electrum server. Published through [Zapstore](https://zapstore.dev/). *Spends are P2WPKH signed with plain `SIGHASH_ALL`, not the unified sighash, so spending a coin that predates the fork can be replayed onto the SHA256d chain. Watch-only mode holds no keys and has no such caveat.*
- [pyblock-blake2b](https://b.pyblock.xyz:8443/app.php) - Native self-custody wallet for the BLAKE2b chain on Android and iOS. Keys are generated and held on the device and transactions are signed locally with bdk-ffi. Shows spendable and replay-locked balances separately, with an unlock step for replay-locked coins, coin control, PayNym (BIP-47) and a Nostr community chat. Android [APK and source](https://gitlab.com/astrolexis-group1/pyblock-blake2b), iOS on the [App Store](https://apps.apple.com/mx/app/pyblock-blake2b/id6807077712) or [TestFlight](https://testflight.apple.com/join/dtAY8qcz). Apache-2.0, reproducible Android builds. *New, single vendor, unaudited. Optional Lightning purchases go through their server.*
- [Canary](https://github.com/privkeyio/canary) - Watch-only wallet monitor with transaction and balance notifications, patched to read the 164-byte header and its BLAKE2b block id. Needs a BLAKE2b-aware Electrum server. *Unaudited.*
- [Autarki](https://autarki.app/) - Self-custodial wallet and shop for XBT and BTC. You keep the 24 words. Lightning or on-chain. StartOS, Umbrel, or Ubuntu. [Releases and checksums](https://github.com/RouteHash-com/autarki). *Beta. Install packages are published; the wallet program source is not in that repository.*
- [Fortis Wallet](https://fortistechlabs.com) - Android wallet with on-chain and Lightning wallets for both XBT and BTC. Up to 10 named on-chain wallets, any mix of the two chains, from one recovery phrase, and a separate BTC and XBT Lightning wallet, each with its own phrase. Every XBT send is signed with the unified sighash, and a BTC send can optionally carry an OP_RETURN that makes it invalid on XBT. Keys are generated and encrypted on the phone and locked behind biometrics. Also atomic, non-custodial BTC to XBT swaps and Lightning addresses (`name@fortis.cash`), plus a browser version at [app.fortistechlabs.com](https://app.fortistechlabs.com/). MIT, direct APK download, Obtainium and [Zapstore](https://zapstore.dev/apps/com.fortistechlabs.wallet). [Source](https://github.com/fortistechlabs/fortis). *Unaudited. Lightning is beta and XBT Lightning is new. Small Lightning payments are held on a Fortis server balance, up to 50,000 sat each, until they move into your own channel.*
- [FxWallet](https://www.fxwallet.com/chains/bitcoin-blake2b) - Self-custody multi-chain wallet for iPhone and Android that receives, holds and sends XBT with replay protection, in a wallet created or imported with a mnemonic phrase, at Legacy addresses starting with `1`, the same address as the account's Legacy bitcoin address. *Closed source. Replay protection is claimed by the team but not described in the public docs; unverified.*
- [Kinglet](https://kingletwallet.com) - Self-custody iPhone wallet. Your keys never touch your phone. Your air-gapped signer signs, and Kinglet sends only transactions signed with the unified sighash. Needs your own BLAKE2b Electrum server. MIT or Apache-2.0. [Source](https://github.com/kingletwallet/kinglet-ios), [TestFlight](https://testflight.apple.com/join/Ggsg8W88). *Public beta, unaudited.*
- [RedWallet](https://github.com/romanmodin/RedWallet) - XBT wallet for iPhone and Android based on BlueWallet 8.0.1, signing with the unified sighash. Keys are held on the phone, or import a watch-only account and sign elsewhere. An independent community project, not an official BlueWallet release. MIT. [TestFlight](https://testflight.apple.com/join/UuExh5RP), [Android APK](https://github.com/romanmodin/RedWallet/releases). *Early beta, unaudited. The repository describes it as experimental and not for use with funds.*
- [Sentinel Node Wallet (BTCB2)](https://github.com/PeterJFrancoIII/Sentinel-Node-Wallet-XBT-BTCB2) - macOS 13+ (Apple Silicon) SwiftUI app bundling a local Bitcoin Knots daemon (`29.4.3.knots20260508`) for node operations, encrypted-descriptor wallet management and local network analytics. [Releases](https://github.com/PeterJFrancoIII/Sentinel-Node-Wallet-XBT-BTCB2/releases/tag/v1.0.0-build8) (`v1.0.0-build8`). *Experimental, unaudited: real-funds signing audit open, default broadcast restricted (`isBroadcastRestricted=true`), clean-Mac wallet/Keychain GUI acceptance incomplete; do not use with real funds.*

Electrum verifies headers itself, so a fork needs a BLAKE2b-aware client, not just a server. Electrum-XBT above is the one such fork as of 11 October 2026; it splits mixed-size header chunks by the version bit and needs no protocol extension. Treat anything else calling itself "Electrum for BLAKE2b" as unverified.

## Electrum servers

- [electrs-pruned](https://github.com/paulscode/electrs-pruned) - electrs for a pruned node that follows the header-v2 chain and serves the extension the Sparrow BLAKE2b build uses. *Author reports the mainnet run unverified as of late August; testnet4 verified.*
- [Shulcrum](https://github.com/Kilombino/Shulcrum) - Fulcrum fork that indexes and serves chains with 164-byte headers and BLAKE2b proof-of-work, via a `blockchain.pow_algorithms` protocol 1.7 extension. *Verified on testnet4 only per its docs; last push 24 August.*
- [privkeyio/Fulcrum](https://github.com/privkeyio/Fulcrum) - Fulcrum 2.1.2 fork that parses the 164-byte v2 header and uses its BLAKE2b hash as the block id, keyed off the header's top version bit. Keeps upstream's on-disk format, so an index built by stock Fulcrum is opened and continued with no rebuild. Release `2.1.2-blake-3`. *Unaudited.*
- [jasonsopko/electrs](https://github.com/jasonsopko/electrs) - romanz/electrs 0.10.10 plus 164-byte header v2 parsing, tag `v0.10.10-blake2b.1`. Needs Knots 29.4.1 or later. Ships a check script that verifies the 80 to 164 byte transition at 961,640. Mirrored at [bitcoin-blake/electrs](https://github.com/bitcoin-blake/electrs); a public testnet4 instance serves Electrum-XBT at `melvin.me:51002` (TLS) and `:51001`.
- [blake2b-light-clients](https://github.com/Kilombino/blake2b-light-clients) - Notes on what breaks in the Electrum protocol when headers stop being 80 bytes, and what it takes to fix.

## Explorers

- [mempool.guide](https://mempool.guide/) - Mempool explorer on the BLAKE2b chain with a full Esplora API, including 164-byte headers via `/api/block/<hash>/header`. Also serves the chain's [testnet4](https://mempool.guide/testnet4) since 4 September 2026.
- [mempool.kilombino.com](https://mempool.kilombino.com/) - Self-hosted mempool instance following the BLAKE2b chain, with daily pool tagging of BLAKE2b miners.
- [mempool.maveth.ca](https://mempool.maveth.ca/) - Self-hosted mempool instance following the BLAKE2b chain.
- [Retropex/mempool](https://github.com/Retropex/mempool) - The mempool.guide codebase: BLAKE2b header support and `SIGHASH_UNIFIED` display since 30 August. Self-hostable.
- [jasonsopko/mempool](https://github.com/jasonsopko/mempool) - Retropex mempool on a `knots-blake2b` branch with an operator note, fee thresholds scaled to the 800 kWU limit, and a chain-tips fix.
- [Kilombino/mempool-bip110](https://github.com/Kilombino/mempool-bip110) - Mempool fork (Retropex lineage, v3.4-dev) with RDTS "reduced data" violation detection and a node map. Self-hostable.
- [paulscode/mempool-pruned](https://github.com/paulscode/mempool-pruned) - Mempool v3.3.1 for a pruned node via electrs-pruned, handles 164-byte headers.
- [paulscode/mempool-bip110](https://github.com/paulscode/mempool-bip110) - Mempool v3.2.1 fork that visualises BIP-110 signalling and rule violations. Last updated 8 August 2026, before the BLAKE2b change. StartOS and Umbrel packaging in the same account.
- [Maveth/mempool-blake](https://github.com/Maveth/mempool-blake) - Thin deploy recipe for stock mempool on Knots BLAKE2b with the 800 kWU limit.
- [blakerunner (forever21.lol)](https://github.com/satoshipuzzles/blakerunner) - Synthwave block explorer plus Nostr lounge. Explorer data is proxied from mempool.guide. *Holds a Nostr key in the browser that doubles as a Bitcoin key and signs on-chain spends without `SIGHASH_UNIFIED`. Do not fund it.*
- [blockvase.com](https://blockvase.com/) - Live block viewer on the BLAKE2b chain, fed by Blockvase Knots nodes. Recent blocks, mempool, fees, and search by transaction id or block height.
- [2rdzy/btc-rpc-explorer](https://github.com/2rdzy/btc-rpc-explorer) - Self-hosted explorer fork of BTC RPC Explorer for the BLAKE2b chain, for your own Knots node. Address history is optional via Electrum servers such as Fulcrum. TypeScript, Docker image, MIT. Release v4.0.0.
- [PyBLOCK block explorer](https://b.pyblock.xyz:8443/blocks.php) - Blocks found by miners on the PyBLOCK pool, with details for each.

## Mining

Sia-family BLAKE2b ASICs mine this chain, or a CPU or GPU at trivial hashrate. SHA256d hardware cannot. Solo mining needs Knots 29.4.1 plus a DATUM Gateway that produces header-v2 work.

### Pools

Spread your hashrate. In early September 2026 one pool held over a third of the network and asked its own miners to leave, then capped itself at 30%. A chain this small is only as safe as its least concentrated hash. Every pool below pays from the coinbase; prefer the ones that let you run your own DATUM Gateway and choose your own transactions.

[DATUM Pools](https://xbt-pools.vercel.app/) ([source](https://github.com/Gaming32/xbt-pools)) compares estimated revenue across eight of the DATUM pools below for a given hashrate, from each pool's live API. Every pool here is also in [pools.jsonld](pools.jsonld), a machine-readable schema.org list with DATUM endpoints and payout schemes.

- [Lazarus Pool](https://pool.lazarus-xbt.xyz/) - TIDES pool paid in the coinbase. 0.5% if you run your own DATUM Gateway and pick the transactions, 1% on the public stratum with the pool's templates. Same payout window either way.
- [RATUM Prime](https://pool.iohzrd.tech/) - Non-custodial DATUM pool by the author of [ratum](https://github.com/iohzrd/ratum), the Rust DATUM reimplementation. Operator fee at most 1%, paid from the coinbase. *New.*
- [Tyger Pool](https://tygerpool.com/) - DATUM-only, non-custodial, paid to your address from the coinbase. 0% launch fee with a promise of 30 days' notice before it changes. One-click setup via its [Umbrel store](https://github.com/tygerpool/umbrel-store); stratum is paused. *New, site still being reworked, pool server source not published.*
- [RIPTIDE (tides-pool)](https://riptide.maveth.ca/) - DATUM Prime plus TIDES payouts. 0% coinbaser fee via your own gateway, a variable work fee, currently 1%, on the pool's stratum, half of which is paid back to live miners. Source at [Maveth/tides-pool](https://github.com/Maveth/tides-pool). *Experimental.*
- [CONVOY](https://convoy.xyz/) - Luke Dashjr's DATUM pool, founded 29 August 2026 after he left OCEAN. 1% fee, 2% when you fail over to their node. Its [gateway](https://github.com/CONVOYMining/datum_gateway) ships with the pool as default; solo miners must clear `pool_host` and set `pooled_mining_only` to false.
- [Xor Pool](https://xorpool.com/) - Non-custodial pool where each block's coinbase pays the rig that found it. 1.5% fee, `stratum.xorpool.com:23334`. Gateway source at [xorpool/datum-gateway](https://github.com/xorpool/datum-gateway).
- [gridpool-blake2b](https://github.com/gridlabs-science/gridpool-blake2b) - Decentralised reward-sharing protocol for sovereign miners without a custodial pool wallet, with a policy-bound DATUM template scheduler. StartOS and Umbrel packages in the same account. *Experimental, packages pin a release-candidate node.*
- [c2pool](https://github.com/frstrtr/c2pool) - P2Pool rebirth in C++ with a BIP-110 lane, BLAKE2b sharechain and share explorer. Live sharechain at [bip110.voidbind.com](https://bip110.voidbind.com/), 0.1% author donation. *Experimental.*
- [AlphaPool BLAKE2b](https://knots.alphapool.tech/) - The largest pool by hashrate, PPLNS, 2.5% fee, balances held until maturity. Enforces a 30% network-hashrate connection cap and asks miners to point elsewhere. *Closed-source pool software.*
- [Blockvase Pool](https://blockvase.com/#pool) - Non-custodial DATUM pool paid from the coinbase, with a public stratum and a rolling work window of 8x nethash. DATUM fee stays at 0% until the first pool block, then 0.21%; public stratum is 2.3%. Caps public hashrate. Source at [Blockvase/c_datum_prime](https://github.com/Blockvase/c_datum_prime).
- [Terminus Pool](https://terminuspool.xyz/) - DATUM-only, non-custodial RATUM Prime pool paid directly from the coinbase, with public telemetry and an Umbrel package. 0% DATUM operational fee through November 5, 2026, then 1%.
- [Sentinel BTCB2 Pool](https://pool.sentineldefensetechnologies.co.za/) - Accountless work-weighted PPLNS-8D pool with an adaptive dynamic fee (0% baseline; check site for live rate), hosted Stratum V1 at `datum.sentineldefensetechnologies.co.za:28915`, and native Sovereign DATUM V3 at `datum.sentineldefensetechnologies.co.za:28916`. *Early access / beta (independent third-party miner adoption in progress); pool server source not published.*
- [B2Pool](https://b2pool.io/) - TIDES over a window of 8x network difficulty, about 11% of network hashrate on 2 November 2026. Stratum V1, Stratum V2 with job declaration, DATUM and DATUM Prime, on six regional hosts. 1% fee from the subsidy; only the subsidy is shared, transaction fees stay with the pool. *Custodial: pays from the pool wallet after block maturity, minimum 10,000 sats.*
- [Omega Pool](https://omegapool.tech/) - RATUM Prime DATUM pool paid from the coinbase over an 8x window. 0.5% fee. DATUM at `omegapool.tech:28915`. *New.*
- [Paperclip Pool](https://pool.paperclip-xbt.xyz/overview/) - Live mainnet pool using DATUM and TIDES. Direct DATUM has a 0% pool fee at `pool.paperclip-xbt.xyz:28915`. The public Stratum V1 backup charges 3%, with two percentage points going to eligible DATUM miners and one to the operator.
- [PyBLOCK Pool](https://be.pyblock.xyz/) - Three DATUM pools paid from the coinbase, each mined through your own node and gateway: WAVICLES (TIDES, 0% fee, `b.pyblock.xyz:28915`), CHIRP (each block shared among the pool's regular miners, 0% fee, `b.pyblock.xyz:28917`) and CAROUSEL (solo, the finder keeps the block, 1% fee, `b.pyblock.xyz:28916`). No public stratum since 14 November 2026.
- [BCMonster](https://bcmonster.com/btcb2-mining-pool.html) - PPLNS pool paid from the coinbase over a window of 2x network difficulty, or solo where the finder's address gets the whole block. 1.5% fee taken in the same coinbase, no pool wallet. Own Knots node and DATUM gateways serving Stratum V1 to BLAKE2b ASICs: pool `bcmonster.com:2830` (`:2831` for 600 TH/s+ rigs and rentals), solo `:2828`/`:2829`, same ports on `eu.stratum.bcmonster.com` (Frankfurt). *Closed-source.*

### Gateways and miner software

- [CONVOY DATUM Gateway](https://github.com/CONVOYMining/datum_gateway) - The BLAKE2b and header-v2 DATUM Gateway recommended by btc-blake2b.org for mainnet solo mining. Fork of Luke Dashjr's gateway. Use commit `56c31f4` or later, earlier builds reported false block-found and high-hash errors.
- [luke-jr/datum_gateway](https://github.com/luke-jr/datum_gateway) - Upstream DATUM Gateway, which merged the `blake2b` branch and rebranded for CONVOY on 1 September. Hides the network target from BLAKE2b hashers.
- [ratum](https://github.com/iohzrd/ratum) - Rust reimplementation of DATUM. The gateway serves v2 headers to BLAKE2b hardware over the Siacoin dialect of Stratum v1, and RATUM Prime is a DATUM pool server with a stats page and an operator fee of at most 1%. *New.*
- [iohzrd/datum_gateway](https://github.com/iohzrd/datum_gateway) - C gateway fork on the `blake2b` branch that mines the BLAKE2b hardfork and nothing else, and enforces RDTS coinbase limits when the node reports `reduced_data`.
- [Maveth/datum_gateway](https://github.com/Maveth/datum_gateway/tree/bip110-pow-v2) - BLAKE2b-only gateway, solo by default, that tides-pool points at. Recent fix for high-hash rejections.
- [innerhat DATUM Gateway](https://github.com/innerhat-dev/datum_gateway) - Gateway fork with BLAKE2b and BLAKE2b-Sia miner support, parent of several packaged builds.
- [paulscode/datum_gateway](https://github.com/paulscode/datum_gateway) - innerhat fork with per-miner difficulty and BLAKE2b share-time fixes, used by the StartOS and Umbrel packages.
- [cpuminer-bip110](https://github.com/Antisys/cpuminer-bip110) - CPU miner for BLAKE2b v2 headers over Stratum v1 to a DATUM Gateway. Author reports it verified against the PR #359 test vectors.
- [Blake2bCudaMiner](https://github.com/tomek2150/Blake2bCudaMiner) - GPL-3.0 CUDA miner for the chain with a built-in Stratum v1 client and a solo stratum proxy. *New, hashrate claims unverified.*
- [blake2b-gpu-datum-lab](https://github.com/Maveth/blake2b-gpu-datum-lab) - CUDA lab notes for BLAKE2b pointed at DATUM and TIDES. Informational, not a product miner.
- [goldshell-config](https://github.com/Maveth/goldshell-config) - Control-plane notes for Goldshell BLAKE2b ASICs (SC Lite, HS Box): fans, temperature, auth, ports.
- [hashgg](https://github.com/paulscode/hashgg) - Expose a DATUM Gateway stratum port to the internet without port forwarding. The Companion variant pairs with the BLAKE2b gateway on StartOS.
- [pickhash](https://github.com/paulscode/pickhash) - Rent BLAKE2b Siacoin hashrate from MiningRigRentals and point it at your own gateway. Spends money through your MiningRigRentals API key. *Pre-1.0, experimental.*
- [c_datum_prime](https://github.com/Blockvase/c_datum_prime) - C port of RATUM Prime. DATUM pool server only: not a miner gateway and not a public Stratum server. AGPL-3.0 or later.
- [PyBLOCK browser miner](https://b.pyblock.xyz:8443/pyblockminer.php) - CPU miner for BLAKE2b that runs in the browser.
- [pyblock-miner](https://gitlab.com/astrolexis-group1/pyblock-miner) - Terminal (TUI) CPU and GPU miner. Mines through your own DATUM gateway to your own address, paid on-chain in the coinbase and shared by weight on the WAVICLES, CHIRP and CAROUSEL pools.

### Hashrate rental

- [MiningRigRentals BLAKE2b](https://www.miningrigrentals.com/rigs/blake2b) - Marketplace for renting Sia-family BLAKE2b rigs by the hour, priced per TH/s. Point a rental at your own DATUM Gateway's stratum port to mine the chain without owning hardware. *Commercial service, account and prepaid balance required.* The same market is what makes a low-hashrate chain cheap to attack, so treat rented hash as a test tool, not a security model.
- [RouteHash](https://routehash.com/) - Marketplace for listing and renting Blake2b hashrate. A miner takes the rental credit in spendable XBT or BTC. Listings stay priced in BTC per TH per day. The ASIC stays on stratum.routehash.com:23335. A rental hashes to the renter's own DATUM listen, or to RouteHash House Pool. *Commercial service, account required. Closed source.*

### Mining guides

- [Miners and DATUM](https://btc-blake2b.org/miners) - Why a Knots node plus DATUM Gateway is the mining setup, which hardware works (Antminer A3, Goldshell SC5 Pro and SC Lite and other Sia-style hashers), and the 800 kWU template limit.
- [Solo mining on mainnet](https://btc-blake2b.org/mining) - Knots 29.4.1 plus CONVOY DATUM Gateway walkthrough with a working config and the pitfalls of CONVOY's pooled defaults.
- [blake2bminer.com](https://blake2bminer.com/) - What it takes to mine the chain, with a running block log and a [blog](https://blog.blake2bminer.com/).
- [Knots BLAKE2b and DATUM on Umbrel](https://regenerous.github.io/bitcoin-blake2b-datum-umbrel-guide/) - One-page guide to running Knots with BLAKE2b on Umbrel and connecting a miner through a local DATUM gateway. [Source](https://github.com/regenerous/bitcoin-blake2b-datum-umbrel-guide).

## Node packaging

### StartOS

- [knots-blake2b-startos](https://github.com/paulscode/knots-blake2b-startos) - Companion Knots 29.4.1 (pruned) that follows mainnet BLAKE2b by default, with regtest and testnet4 selectable. The repo README lags the commits.
- [datum-blake2b-startos](https://github.com/paulscode/datum-blake2b-startos) - DATUM Gateway serving BLAKE2b work to Sia ASICs. Follows whichever chain the companion node is on. Solo only. *Experimental.*
- [Retropex/datum-gateway-startos](https://github.com/Retropex/datum-gateway-startos) - Léo Haf's BLAKE2b DATUM Gateway packaging, the base of the other StartOS gateway packages.
- [Maveth/datum-gateway-startos](https://github.com/Maveth/datum-gateway-startos) - Retropex packaging plus a multi-output coinbaser fix and mainnet coinbaser UI, sideload.
- [electrs-pruned-startos](https://github.com/paulscode/electrs-pruned-startos) - Electrum server that indexes from a pruned node and follows the header-v2 chain.
- [mempool-pruned-startos](https://github.com/paulscode/mempool-pruned-startos) - Mempool explorer for a pruned node, installs alongside official Mempool.
- [privkeyio/fulcrum-startos](https://github.com/privkeyio/fulcrum-startos) - The Fulcrum BLAKE2b fork packaged as a flavour of the StartOS `fulcrum` package, so it replaces the marketplace build in place and keeps its index. Universal package, x86_64 and aarch64.
- [privkeyio/canary-startos](https://github.com/privkeyio/canary-startos) - Canary packaged as a StartOS flavour. Switches in place with no resync and depends on the BLAKE2b Fulcrum flavour.
- [PyBLOCK StartOS registry](https://start9.pyblock.xyz/) - Community registry with BLAKE2b packages: DATUM gateways and fallback gateways, nodes, the PyBLOCK dashboard, a hashrate agent and Laguz. *Third-party packages, single vendor.*

Not yet on the chain: Start9's official Knots package and paulscode's knots-rdts and knots-prerdts packages ship Knots 29.4 without BLAKE2b and stall at block 961,639. Start9's registry has de-listed its Knots branch, so BLAKE2b Knots on StartOS is sideload only.

### Umbrel

- [Umbrel Bitcoin Node (Knots)](https://github.com/Retropex/umbrel-bitcoin) - The official Umbrel Bitcoin app, powered by Bitcoin Knots, updated to `v29.4.1.knots20260508` on 2 September.
- [PaulsCode community app store](https://github.com/paulscode/umbrel-store) - Knots (BLAKE2b) 29.4.1, DATUM (BLAKE2b), mempool-pruned and Pickhash for Umbrel.
- [Retropex/docker-electrs](https://github.com/Retropex/docker-electrs) - Umbrel-lineage electrs container switched to the jasonsopko BLAKE2b build.
- [PyBLOCK Umbrel store](https://github.com/PyBLOCK-Bitcoin/PyBLOCK-Umbrel-Store) - Community app store with the same set for Umbrel: gateways, nodes, dashboard, hashrate agent and Laguz. *Third-party apps, single vendor.*

### Docker and distributions

- [bitcoin-knots-docker](https://github.com/rerrl/bitcoin-knots-docker) - Knots 29.4.1, the Fulcrum BLAKE2b fork and Tor in one compose file, with GPG-verified downloads and an optional hidden service.
- [bitcoinknots/packaging](https://github.com/bitcoinknots/packaging) - Official Debian packaging, with the RDTS consent prompt updated for BLAKE2b.

## Hardware signers

All from the privkey.io team behind Shrike. Each signs inputs that declare hash type 0x21 with the fork's unified message and shows the hash type on the approval screen. *None are audited, and the firmware builds are signed with published development keys, so devices will warn.*

- [privkeyio/seedsigner](https://github.com/privkeyio/seedsigner) - SeedSigner with unified-sighash signing, multisig and taproot tests. OS image at [privkeyio/seedsigner-os](https://github.com/privkeyio/seedsigner-os).
- [privkeyio/cc-firmware](https://github.com/privkeyio/cc-firmware) - Coldcard firmware fork.
- [privkeyio/trezor-firmware](https://github.com/privkeyio/trezor-firmware) - Trezor firmware fork for all models, with a `unified_sighash` input field and capability flag.
- [privkeyio/lark](https://github.com/privkeyio/lark) - Sparrow's USB hardware-wallet library with the unified sighash on the Trezor path. Refuses the opt-in when the device cannot honour it.

## Libraries

- [paulscode/drongo](https://github.com/paulscode/drongo) - Sparrow's Java Bitcoin library, patched to read variable-length headers and to produce and verify the unified sighash.
- [privkeyio/drongo](https://github.com/privkeyio/drongo) - drongo with v2 header parsing, BLAKE2b proof-of-work verification and the unified sighash. The library under Shrike.
- [privkeyio/embit](https://github.com/privkeyio/embit) - embit with `sighash_unified()` on transactions and streaming PSBT views, plus hash-type negotiation in signing. Used by the SeedSigner build.
- [privkeyio/rust-bitcoin](https://github.com/privkeyio/rust-bitcoin) - rust-bitcoin with the 164-byte header and its BLAKE2b block id, keyed off the header's top version bit. Branch `0.32.xx` is what bdk and electrum-client pin; `master` carries the 0.33 line.
- [privkeyio/rust-electrum-client](https://github.com/privkeyio/rust-electrum-client) - electrum-client that splits a batch of concatenated headers by parsed length rather than a fixed 80-byte stride, so a mixed-width `blockchain.block.headers` response reads correctly.
- [Experimental XBT Ark Service Provider](https://github.com/connorslab/paperclip-asp) based on Bark by Second and the Bark contributors. This repository contains the server and its shared dependencies.

## Lightning

### Nodes

- [Lightning Fork](https://github.com/paulscode/lightning-fork) - paulscode's lnd fork for the BLAKE2b chain, following Bitcoin Knots 29.4.1 and later. Builds against paulscode/btcd-blake2b for the 164-byte header, and runs against a Knots node or as a neutrino light client.
- [privkeyio/lightning](https://github.com/privkeyio/lightning/tree/v26.06.7-blake2b) - Core Lightning that parses the 164-byte v2 header and computes the block id with BLAKE2b, so it keeps following the chain past the activation height. Without it lightningd cannot parse the activation block at all.
- [dln-node-knots](https://github.com/DarkWebDivingClub/dln-node-knots) - ldk-node Lightning node for the BLAKE2b chain, built on header-aware `rust-bitcoin-knots` and `rust-lightning-knots` crates behind a `blake2b` feature. *Regtest and end-to-end tests only so far.*

### Explorers

- [LNrank.com](https://lnrank.com) - Lightning explorer for Bitcoin (BIP-110, BLAKE2b, XBT), fed by its own lnd node every 10 minutes: graph and world map of public nodes and channels, node rankings and details, channel activity, and network statistics over time (capacity, fees, chance a payment gets through by size). Links funding transactions to mempool.guide. *Closed source.*
- [Nodex](https://nodex.kilombino.com) - Kilombino's Lightning node explorer for the BLAKE2b chain, built from the start10 LND graph via mempool.kilombino.com/lightning. *Source not published.*
- [Paperclip Lightning explorer](https://lightning.paperclip-xbt.xyz/network) - Paperclip's view of the BLAKE2b chain's public Lightning nodes and the channels connecting them, with a link to Paperclip's published status. *Source not published.*

## Cross-chain and replay

The two chains share history up to 961,631. A transaction signed the usual way is valid on both chains and can be replayed. Signing with `SIGHASH_UNIFIED` makes it invalid on the SHA256d chain.

**The safe way to split coins** is what the Knots release notes describe: send your coins to yourself on the BLAKE2b chain using a wallet that signs with `SIGHASH_UNIFIED` (Knots wallet, the Sparrow BLAKE2b build, or Shrike), wait for confirmation, and only then spend on the other chain.

**Be very wary of cross-chain swap tools.** Anything that takes your keys or funds to trade across the split with strangers deserves the same scrutiny as a new exchange. For example, bip110-splittor (single-author Taproot HTLC swaps over a Nostr orderbook) and shaswap (HTLC swaps through a coordinator) both exist, have no external review and no track record on mainnet, and are deliberately not listed. Use unified-sighash self-sends instead.

- [bip110-replay-checker](https://github.com/TIROBITCOIN/bip110-replay-checker) - Read-only web app: enter a SHA256d-chain txid and see whether it is observed in BLAKE2b-chain blocks or mempool. Not observed does not mean replay safe. *Unmaintained since 24 August, default explorer backend is dead, Korean-only README.*

## Exchanges

Listed because people ask, not as a recommendation. These are small custodial venues, so the usual rules apply twice over: keep only what you are trading there, and verify the deposit address on the exchange's own explorer before sending. The coin has no agreed ticker; venues use **XBT** or **BTCB2**, and XBT was an ordinary bitcoin ticker for years, so read the market's name, not just the symbol. A deposit signed the legacy way is a replayable transaction on both chains; split your coins with a unified-sighash self-send before trading. *All closed source and custodial.*

- [NonKYC](https://nonkyc.io/market/BTCB2_USDT) - BTCB2/USDT. The exchange's own asset record names it "XBT (BTCB2 / Blake2b fork)".
- [SafeTrade](https://safetrade.com/exchange/XBT-USDT?type=basic) - XBT/USDT. Listed alongside a separate BTC market, so check you are on XBT.
- [AltQuick](https://altquick.com/market/bitcoin-blake2b-bitcoin/) - BTC2B/BTC, a US exchange running since 2015 and the one BTC pair. Deposits use the same bech32 address for Bitcoin and BLAKE2b, so an unsplit send credits both; the exchange's own [asset page](https://altquick.com/) says so. Ticker BTC2B, not XBT.
- ⚠️ [NeoxEX](https://neoxa.exchange/trade/BTCB2_USDC) - XBT/USDC spot market, URL uses BTCB2. **Also the market for ECX: read the warning below before using it.**
- [PyBLOCK Exchange](https://exchange.pyblock.xyz/) - Swaps between XBT and SHA256d bitcoin over Lightning, with a price chart. *The site calls XBT "BTC" and the SHA256d coin "SPM", so read the labels carefully.*
- [Sentinel Exchange](https://exchange.sentineldefensetechnologies.co.za/) - Public simulated preview interface for a planned BTCB2/BTC exchange. *Coming soon; closed source, simulated/test-only preview, no real funds, deposits, or live trading.*

> [!CAUTION]
> **NeoxEX lists [ECX](https://neoxa.exchange/trade/ECX_USDT), a fork that moved coins without their owners' keys.** As of 3 November 2026 it is the first exchange and the only spot market on [ecash.com/buy](https://ecash.com/buy/).
>
> ECX's consensus rules carry [232 transactions whose inputs are not signature-checked](https://github.com/ecash-com/bitcoin/blob/ecash-v1.2.0-core32.1/src/repo_txns.h). Confirmed in ECX block 973,768, they moved **506,352 coins from 10,127 untouched 2009 coinbase outputs**, the coins commonly attributed to Satoshi, to 233 addresses that eCash says belong to its investors. No bitcoin moved; on ECX, the owner's key was not enough to keep them.
>
> **[Why this matters, and why we ask NeoxEX to delist ECX →](https://bitcoin-blake.github.io/awesome-bitcoin-blake/ecx.html)**

## Specs and documentation

- [Knots PR #359](https://github.com/bitcoinknots/bitcoin/pull/359) - The hardfork pull request: header v2, BLAKE2b PoW, test vectors. [PR #385](https://github.com/bitcoinknots/bitcoin/pull/385) sets the mainnet and testnet4 parameters, [PR #358](https://github.com/bitcoinknots/bitcoin/pull/358) activates RDTS at the fork, [PR #357](https://github.com/bitcoinknots/bitcoin/pull/357) is the unified sighash.
- [BIP-110: Reduced Data Temporary Softfork](https://bips.dev/110/) - The original RDTS proposal.
- [BIP110 code review for humans](https://bitcoinknots.org/learn/bip110-code-walkthrough) - Line-by-line walkthrough of the RDTS consensus code, 77 changed lines across five files, written for non-developers.
- [BKIP-0001: The BLAKE2b hardfork](https://github.com/DarkWebDivingClub/bkips) - Written spec of the v2 header and unified sighash, checked against the PR test vectors. Draft, and it says so: where Knots and the document disagree, Knots is correct.
- [btc-blake2b.org](https://btc-blake2b.org/) - Community site for the fork, also served as bitcoin-blake2b.org and reached via the bitcoinknots.org/learn/2026-blake2b link in the release notes. Pages for [getting started](https://btc-blake2b.org/getting-started), [how it works](https://btc-blake2b.org/how-it-works), [what you need to know](https://btc-blake2b.org/you-need-to-know), [node operators](https://btc-blake2b.org/nodes), [miners and DATUM](https://btc-blake2b.org/miners), [solo mining](https://btc-blake2b.org/mining), [developers](https://btc-blake2b.org/developers) and [FAQ](https://btc-blake2b.org/faq). Source at [innerhat-dev/bitcoin-blake2b.org](https://github.com/innerhat-dev/bitcoin-blake2b.org).
- [bitcoinbip110.org](https://github.com/Bitcoin-BIP110/bitcoinbip110.github.io) - Technical reference and network observatory that keeps BIP 110, the enforcement branch, and the BLAKE2b chain terminologically distinct. Cites primary sources.
- [The Bitcoin Manual: What is the BLAKE2b hard fork?](https://thebitcoinmanual.com/articles/blake2b-hard-fork/) - Plain-language explainer written 17 August 2026, before activation.

## Community and news

- [Bitcoin Knots Discord](https://discord.gg/3Ccegp9YrU) - Official Knots server linked from bitcoinknots.org. About 2,900 members.
- [Bitcoin Knots Telegram](https://t.me/Bitcoin_Knots) - Official Knots chat, reached from bitcoinknots.org through a [warning page](https://bitcoinknots.org/warning.html) worth reading first: direct messages are almost always scammers, and requests to install or update software are usually an attack.
- [Bitcoin Knots on X](https://x.com/BitcoinKnots) - Release announcements.
- [Bitcoin Development Mailing List](https://groups.google.com/g/bitcoin-devel) - Development list for the BLAKE2b chain, started November 2026, alongside the restored BIP repository. Draft BIPs such as SIGHASH_UNIFIED and BIP 110 updates are discussed there.
- [PaulsCode forum: Knots 29.4 BIP-110 blocks](https://paulscode.com/t/knots-29-4-8-05-2026-bip-110-blocks/1240) - Support thread, started 30 August, on the Start9 and Umbrel Knots packages across the fork.
- [Bitcoin BLAKE2b hard fork explained (CryptoDad Q&A)](https://www.youtube.com/watch?v=_dZQ-I2OEo4) - Pre-activation video Q&A from 29 August.
- [Joint statement of OCEAN and Luke Dashjr](https://www.prnewswire.com/news-releases/joint-statement-of-ocean-and-luke-dashjr-302864347.html) - Primary source on the OCEAN separation and CONVOY, 29 August.
- [PyBLOCK Telegram](https://t.me/pyblockpool) - Pool and wallet community, with bots that post new [blocks](https://t.me/pyblock_blocks_bot) and [releases](https://t.me/pyblock_releases_bot). The same bots post on Nostr: blocks `npub1j7jjmfue9p6c5audr8z38dn7lyyghpdyznq82zctap8wrlsqc73s7mt5ck`, releases `npub1zwlesfdpphrnwdwjkrpy98ypjkrh4cqj4f9gmcx5yc34hzksyy3qjpnnk8`.

## Contributing

Pull requests welcome. Keep it to one line per entry: `[Name](url) - What it does.` Add new entries to the end of the relevant section. A new pool also goes in [pools.jsonld](pools.jsonld), with what it publishes about payouts, fees and its DATUM endpoint.

Please include projects that:

- Actually follow the BLAKE2b chain today, or exist specifically to support it. Plain forks of upstream projects with no chain-specific work do not qualify.
- Are open source, or are a public service anyone can use. Closed-source services get an *italic* flag.

Mark anything experimental or testnet-only as such, and say when a project is unmaintained. Descriptions should come from the project's own README or commits, not from press.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). To the extent possible under law, the contributors have waived all copyright and related rights to this work.
