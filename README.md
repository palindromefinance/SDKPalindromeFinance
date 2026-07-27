# PalindromePay SDK

[![npm version](https://img.shields.io/npm/v/@palindromepay/sdk.svg)](https://www.npmjs.com/package/@palindromepay/sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Documentation](https://img.shields.io/badge/docs-palindromepay.com%2Fsdk-blue)](https://www.palindromepay.com/sdk)

TypeScript SDK for **[Palindrome Pay](https://www.palindromepay.com)**, an open-source, non-custodial escrow protocol for EVM networks. Escrows are held by immutable smart contracts and settled by the transaction parties themselves through an outcome-bound 2-of-3 signature scheme (buyer, seller, arbiter). The SDK wraps the full contract and subgraph surface: escrow lifecycle, EIP-712 signature flows, dispute handling, token helpers, and typed error handling — built on [viem](https://viem.sh).

## Installation

```bash
npm install @palindromepay/sdk
```

`viem` is installed as a dependency. Subgraph queries require the peer dependency `@apollo/client` (v3.6+ or v4).

## Quickstart

```ts
import { createPublicClient, createWalletClient, http, parseUnits } from "viem";
import { baseSepolia } from "viem/chains";
import { ApolloClient, HttpLink, InMemoryCache } from "@apollo/client/core";
import { PalindromePaySDK } from "@palindromepay/sdk";

const sdk = new PalindromePaySDK({
  publicClient: createPublicClient({ chain: baseSepolia, transport: http() }),
  apolloClient: new ApolloClient({ link: new HttpLink({ uri: SUBGRAPH_URL }), cache: new InMemoryCache() }),
  testnet: true, // Base Sepolia deployment; omit for Base mainnet
});

// Buyer opens an escrow and funds it in one call
const { escrowId } = await sdk.createEscrowAndDeposit(buyerWalletClient, {
  token: USDT_ADDRESS,
  seller: SELLER_ADDRESS,
  amount: parseUnits("100", 6),
  title: "Invoice #1042",
});

// Buyer confirms delivery — funds become withdrawable by the seller
await sdk.confirmDelivery(buyerWalletClient, escrowId);
```

See the [full documentation](https://www.palindromepay.com/sdk) for disputes, arbiter decisions, cancellations, timeout paths, and subgraph queries.

## Signature model

All authorizations are EIP-712 typed and **outcome-bound**: a signature approves one specific payout outcome (release, refund, or cancel). A signature authorizing a release to the seller can never be replayed to authorize a refund, and vice versa. Nonces are tracked on-chain per wallet.

## Compatibility

| SDK | Escrow contract | Network |
|---|---|---|
| 3.x | `0x84786faacb03eb2972c691af6c7ec78d0d75b439` | Base Sepolia (testnet) |
| 3.x | Mainnet: not yet deployed, gated on an external security audit | — |

Deployment records (transaction hashes, start blocks, build commits) live in the [contracts repository](https://github.com/palindromepay/PalindromePay).

## Security

The contracts are **unaudited**; an external audit is planned before any mainnet deployment. Until then, use testnet deployments only and do not escrow real value. Palindrome Pay holds no keys and has no privileged role in the contracts — see the contracts repository for the full custody and control model.

Report security issues to **hello@palindromepay.com**.

## Development

```bash
npm install
npm run build   # tsc → dist/
npm test        # core + security suites; requires a local Hardhat node with the contracts deployed
```

## License

[MIT](LICENSE) — © Palindrome Pay

Support: [GitHub Issues](https://github.com/palindromepay/SDKPalindromePay/issues) · [Documentation](https://www.palindromepay.com/sdk)
