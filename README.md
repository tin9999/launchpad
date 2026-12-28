# MOCHIWA — Ammora launchpad starter

MOCHIWA targets **GIWA Sepolia (chain ID 91342)** and pins the exact SDK requested:

```bash
npm install --save-exact @ammora-protocol/sdk@0.4.3
```

The project also pins `viem@2.55.18`. Use Node 22 or 24.

## Important integration status

This is a security-first frontend starter, not a claim that transactions have been validated. The app:
- loads `giwaSepoliaAutoRouteDeployment` from the installed SDK package (no copied contract addresses);
- checks chain ID, V4 protocol version, and live factory/registry bytecode;
- connects an EIP-1193 wallet and switches/adds GIWA Sepolia;
- presents token-creation, trade and graduation screens;
- keeps all actions in preview and never sends a transaction by default;
- refuses to invent fee presets or expected fees.

This project pins SDK 0.4.3 to match the launchpad guide. The transaction adapter remains a fail-closed integration gate until its exact API signatures are verified against the installed package declarations. Complete `src/lib/launch-adapter.ts` against the installed 0.4.3 `.d.ts` declarations before enabling wallet requests. This avoids guessing constructor parameters, fee fields, quote-token decimals, or builder return types.

## Local setup

```bash
# Node 22 or 24
npm install
cp .env.example .env
npm run dev
```

Open the Vite URL printed in the terminal. No private key is required. The app reads the SDK catalog and checks contract bytecode over GIWA Sepolia RPC.

To verify the exact dependency:
```bash
npm ls @ammora-protocol/sdk viem
```
Expected direct versions: `@ammora-protocol/sdk@0.4.3` and `viem@2.55.18`.

## Testnet walkthrough

1. Install MetaMask or another EIP-1193 wallet.
2. Fund a throwaway GIWA Sepolia account with test ETH from https://faucet.giwa.io/.
3. Open MOCHIWA and connect. Confirm the wallet is on chain 91342.
4. Wait for the read-only catalog check to pass. If the SDK export, chain, registry/factory bytecode, or RPC check fails, stop.
5. Create or select a **confirmed, enabled** launch Config. The Config defines supply, curve segments, quote token, creation fee, graduation threshold, liquidity allocation and recipients. Config registration is a separate operator workflow; do not reuse a sample Config without reading it at the current block.
6. Enter the Config ID and token metadata. The V4 factory records the wallet that calls launch creation as Creator.
7. After wiring the SDK adapter, preview the unsigned launch transaction and verify the Config ID/hash, factory, token details, creation value, gas, and caller. Confirm explicitly in the wallet only after review.
8. Save token and curve addresses from the canonical `LaunchCreated` receipt. Never predict addresses.
9. For a buy or sell, read curve state and quote at one confirmed block. Use raw `bigint` amounts, show output/minimum output, price impact, approval target/amount, transaction value, gas estimate, deadline and exact fee split. Simulate with the connected wallet before asking for a signature.
10. For the terminal buy, classify the fill and reject zero-output/terminal-dust cases. A final fill can move the curve to `ReadyToMigrate`; migration is a **separate** transaction.
11. Read and preview migration. After confirmation, parse the migration receipt and verify the canonical graduated pool before enabling post-graduation trading.

## Fee preference: 1.5%

`preferredOwnerFeePercent: 1.5` is stored as a UI preference only. It is not a protocol entitlement or permission. The launch config must use only fee values/presets actually exposed and accepted by the selected deployment/config builder. If 1.5% is absent, expose the SDK's supported presets and require the operator to choose one. If the catalog does not publish supported presets, block fee selection and do not fabricate options.

## Required adapter work before enabling writes

Use the installed package's declarations as the source of truth:
```bash
node -e "import('@ammora-protocol/sdk').then(m => console.log(Object.keys(m).sort().join('\\n')))"
```
Then inspect `node_modules/@ammora-protocol/sdk/**/*.d.ts` and implement:
- `buildCreateAmmoraV4Config` + `parseAmmoraV4ConfigCreatedReceipt` for Config preview/registration;
- `buildCreateAmmoraV4Launch` + `parseAmmoraV4LaunchCreatedReceipt` for token creation;
- `AmmoraV4LaunchCurveClient.getStateAtBlock`, `quoteExactInputAtBlock`, `planSwapExactInput`;
- `AmmoraV4LaunchCurveClient.planMigrateAtBlock` + `parseAmmoraV4MigratedReceipt`;
- `classifyAmmoraV4ExactInputFill` for the graduation-boundary case.

Do not enable the signature button until each adapter returns a typed unsigned transaction, the app simulates that exact `to/data/value` with the connected wallet, estimates gas, and renders the complete plan and fee breakdown. The signature request must use the exact previewed transaction. Re-preview if the account, chain, block, amounts, fee configuration, or deadline changes.

## Security boundaries

- Never put private keys in frontend code, `.env` files exposed by Vite, logs, or source control.
- Never hard-code deployment addresses from examples. Use the SDK's pinned catalog and verify live code.
- Never assume Config ownership grants fee claims or administrative rights.
- Never label a token live until its creation receipt is canonical and parsed.
- Never treat `ReadyToMigrate` as migrated. Verify the separate migration receipt and canonical pool.
- Keep the app testnet-only. SDK beta software is unaudited; do not use real funds.
