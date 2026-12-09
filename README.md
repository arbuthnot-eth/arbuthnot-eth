### Brandon Scott Arbuthnot — Web3 Core Engineer

Building human-readable, privacy-preserving multichain wallet infrastructure across **Bitcoin, Ethereum, Solana, Zcash, Cardano, Polkadot, Filecoin, and Sui** (`C++` · `TypeScript` · `Python` · `Rust` · `Move`).

#### Open Source & Protocol Work
- **Brave Wallet (`brave/brave-core`, C++ / Mojo / TypeScript)**
  - Multichain ENS resolution (ENSIP-9/11/19/23, CCIP-Read across 7 coin families): [Issue #61869](https://github.com/brave/brave-browser/issues/61869) · [PR #41748](https://github.com/brave/brave-core/pull/41748) · [PR #41825](https://github.com/brave/brave-core/pull/41825) · [PR #41826](https://github.com/brave/brave-core/pull/41826)
  - EIP-3668 CCIP-Read multi-gateway HTTPS fallback (`5xx` retry, `4xx` abort, 5 unit tests): [PR #42553](https://github.com/brave/brave-core/pull/42553)
  - Brave Pay RFC & C++20 prototypes (`x402` EIP-3009 + EIP-5564 stealth checkout): [Issue #62625](https://github.com/brave/brave-browser/issues/62625) · [x402 RFC](https://gist.github.com/arbuthnot-eth/fa45139fa977f8ece5a83efbee2106ef) · [Stealth RFC](https://gist.github.com/arbuthnot-eth/cda930e5cf116f92b0f0c083cd0a6df1)
- **ENS (Merged)** — Sui (`SLIP-44 784`) encoding/decoding & ENS Manager App support: [address-encoder#409](https://github.com/ensdomains/address-encoder/pull/409) · [ens-app-v3#1045](https://github.com/ensdomains/ens-app-v3/pull/1045)
- **SuiNS (Merged)** — Parent-authorized expired subdomain pruning in Move: [suins-contracts#356](https://github.com/MystenLabs/suins-contracts/pull/356)
- **Passki ([passki.xyz](https://passki.xyz))** — Privacy-first mainnet wallet & identity stack: native BTC, SOL & ETH from one Sui account via IKA 2PC-MPC dWallets, WebAuthn Passkeys/PRF (Samsung Pass & Sui SIP-9), Seal threshold encryption on Walrus, Pedersen shielded transfers, and `x402` checkout ([repo](https://github.com/arbuthnot-eth/passki))

**Links:** [passki.xyz](https://passki.xyz) · [LinkedIn](https://www.linkedin.com/in/brandon-arbuthnot-19595231a) · [X @brando_sui](https://x.com/brando_sui)
