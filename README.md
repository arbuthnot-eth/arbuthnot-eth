### Brandon Scott Arbuthnot: Web3 & Edge Systems Engineer

I build passkey wallets, private payments and identity across **Sui, Ethereum, Solana and Bitcoin**, on **Cloudflare Workers** and in **Chromium / Brave**. I write `C++`, `TypeScript`, `Python`, `Rust` and `Move`.

**Open to full-time and contract roles (remote).** [LinkedIn](https://www.linkedin.com/in/brandon-arbuthnot-19595231a) · [X @brando_sui](https://x.com/brando_sui) · [passki.xyz](https://passki.xyz)

#### Brave Wallet (`brave/brave-core`, C++ / TypeScript, in review)
- ENS multichain address resolution (ENSIP-9/11/19), as a three-PR stack: record helpers [#41748](https://github.com/brave/brave-core/pull/41748) · `EnsGetAddr` [#41825](https://github.com/brave/brave-core/pull/41825) · send screen [#41826](https://github.com/brave/brave-core/pull/41826)
- EIP-3668 CCIP-Read multi-gateway fallback: [#42553](https://github.com/brave/brave-core/pull/42553)
- Brave Pay RFC (x402 stablecoin payments + EIP-5564 stealth checkout): [brave-browser#62625](https://github.com/brave/brave-browser/issues/62625)

#### Merged upstream
- **ENS:** Sui (SLIP-44 `784`) address encoding and decoding: [address-encoder#409](https://github.com/ensdomains/address-encoder/pull/409). Sui as a supported chain in the ENS Manager App: [ens-app-v3#1045](https://github.com/ensdomains/ens-app-v3/pull/1045).
- **SuiNS (Mysten Labs):** pruning expired subdomains by parent authority, in Move: [suins-contracts#356](https://github.com/MystenLabs/suins-contracts/pull/356).

#### Also in review
- **WorkOS AuthKit (Next.js):** token expiry that survives client clock skew, sleep and clock changes: [authkit-nextjs#542](https://github.com/workos/authkit-nextjs/pull/542).
- **Helius MCP:** `auditWalletExposure`, a one-call Solana drain check (live token delegates joined to the approvals that created them, plus an unsigned revoke): [core-ai#274](https://github.com/helius-labs/core-ai/pull/274).
- **SuiNS:** `SubnameCap`, delegated subdomain creation with use, duration and expiry limits: [suins-contracts#364](https://github.com/MystenLabs/suins-contracts/pull/364).

#### Building
- **[Passki](https://github.com/arbuthnot-eth/passki)** ([passki.xyz](https://passki.xyz)): a passkey wallet with one free name across Sui, Ethereum, Base, Solana, Bitcoin and TRON. No seed phrase. Post-quantum ML-DSA-65 signing on Sui mainnet, private receiving, and Sign in with Passki.
- **x402 agentic payments:** [x402-claude-plugin](https://github.com/arbuthnot-eth/x402-claude-plugin) (paywalled endpoints, paying agents and paid MCP tools on Cloudflare Workers).
- **Identity:** [SUIAMI](https://github.com/arbuthnot-eth/SUIAMI), a cryptographic proof that someone owns a SuiNS name.
