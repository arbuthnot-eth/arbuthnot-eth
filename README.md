### Brandon Scott Arbuthnot — Web3 & Edge Systems Engineer

Building human-readable, privacy-preserving multichain wallets, **x402** agentic payment rails, and edge-native MPC infrastructure across **Cloudflare Workers**, **Chromium / Brave**, and **Bitcoin, Ethereum, Solana, Zcash, Cardano, Polkadot, Filecoin & Sui** (`C++` · `TypeScript` · `Python` · `Rust` · `Move`).

### Brave Wallet — current open work (as of 2026-12-12)

Public, reviewable work on **Brave Wallet** and Brave Pay:

- **Brave Pay RFCs** (tracked in [brave-browser#62625](https://github.com/brave/brave-browser/issues/62625)):
  - [RFC: Native x402 Stablecoin Payment Core & EIP-3009 Builder for Brave Wallet](https://gist.github.com/arbuthnot-eth/fa45139fa977f8ece5a83efbee2106ef)
  - [RFC: EIP-5564 Ephemeral Stealth Checkout Addresses for Brave Wallet](https://gist.github.com/arbuthnot-eth/cda930e5cf116f92b0f0c083cd0a6df1)
- **`brave/brave-core` Wallet PRs** (all four **open**, not merged, awaiting review; ENS multichain tracked in [brave-browser#61869](https://github.com/brave/brave-browser/issues/61869)):
  - [#41748](https://github.com/brave/brave-core/pull/41748): ENS multichain coin type and address record helpers
  - [#41825](https://github.com/brave/brave-core/pull/41825): `EnsGetAddr` for ENS multichain address lookups
  - [#41826](https://github.com/brave/brave-core/pull/41826): resolve ENS names for the send network's coin
  - [#42553](https://github.com/brave/brave-core/pull/42553): EIP-3668 CCIP-Read multi-gateway URL fallback
- **Merged upstream:** ENS [address-encoder#409](https://github.com/ensdomains/address-encoder/pull/409) · ENS [ens-app-v3#1045](https://github.com/ensdomains/ens-app-v3/pull/1045) · SuiNS [suins-contracts#356](https://github.com/MystenLabs/suins-contracts/pull/356)
- **Passki:** [passki.xyz](https://passki.xyz) · [github.com/arbuthnot-eth/passki](https://github.com/arbuthnot-eth/passki)

#### Open Source & Protocol Work
- **Brave Wallet (`brave/brave-core`, C++ / Mojo / TypeScript)**
  - Multichain ENS resolution (ENSIP-9/11/19/23, CCIP-Read across 7 coin families): [Issue #61869](https://github.com/brave/brave-browser/issues/61869) · [PR #41748](https://github.com/brave/brave-core/pull/41748) · [PR #41825](https://github.com/brave/brave-core/pull/41825) · [PR #41826](https://github.com/brave/brave-core/pull/41826)
  - EIP-3668 CCIP-Read multi-gateway HTTPS fallback (`5xx` retry, `4xx` abort, 5 unit tests): [PR #42553](https://github.com/brave/brave-core/pull/42553)
  - Brave Pay RFC & C++20 prototypes (`x402` EIP-3009 + EIP-5564 stealth checkout): [Issue #62625](https://github.com/brave/brave-browser/issues/62625) · [x402 RFC](https://gist.github.com/arbuthnot-eth/fa45139fa977f8ece5a83efbee2106ef) · [Stealth RFC](https://gist.github.com/arbuthnot-eth/cda930e5cf116f92b0f0c083cd0a6df1)
- **ENS (Merged)** — Sui (`SLIP-44 784`) encoding/decoding & ENS Manager App support: [address-encoder#409](https://github.com/ensdomains/address-encoder/pull/409) · [ens-app-v3#1045](https://github.com/ensdomains/ens-app-v3/pull/1045)
- **SuiNS (Merged)** — Parent-authorized expired subdomain pruning in Move: [suins-contracts#356](https://github.com/MystenLabs/suins-contracts/pull/356)

#### Edge Infrastructure, `x402` & Applied Cryptography
- **Passki ([passki.xyz](https://passki.xyz))** — GitHub-style repo sharing for keyless multichain wallets, Seal-encrypted Walrus state & AI agents on **Cloudflare Workers** (**19 SQLite-backed Durable Objects**, `CompiledWasm` IKA 2PC-MPC, `Smart Placement`, Rate Limiting, Observability, Cron Triggers, zkLogin MCP servers & `x402` gas-sponsored checkout): [arbuthnot-eth/passki](https://github.com/arbuthnot-eth/passki)
- **Agentic Payments (`x402`)** — Claude Code `x402` plugin ([x402-claude-plugin](https://github.com/arbuthnot-eth/x402-claude-plugin)) · Sui `x402` tooling ([x402-sui](https://github.com/arbuthnot-eth/x402-sui)) · Zero-fee Brave Sui USDC wallet + C++/Rust FFI core ([brave-sui-usdc](https://github.com/arbuthnot-eth/brave-sui-usdc))
- **Identity & On-Chain Infrastructure** — Cryptographic SuiNS identity proofs ([SUIAMI](https://github.com/arbuthnot-eth/SUIAMI)) · On-chain Move oracle ([Sibyl](https://github.com/arbuthnot-eth/Sibyl)) · Cloudflare Workers + remote MCP server ([Veritas](https://github.com/arbuthnot-eth/Veritas))

**Links:** [passki.xyz](https://passki.xyz) · [LinkedIn](https://www.linkedin.com/in/brandon-arbuthnot-19595231a) · [X @brando_sui](https://x.com/brando_sui)
