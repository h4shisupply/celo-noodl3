# MEGU Blockchain / Celo / MiniPay

Architecture decision (2026-12-08): celo-noodl3 is the historical Celo-native loyalty implementation and a first adapter for MEGU's blockchain layer, not a competing club platform. Keep repository history, deployed contracts, IDs, ABI and routes. MEGU ID remains the product identity; a wallet address is not proof of MEGU membership or account ownership. CLUBS owns loyalty product experience; optional Celo settlement/attestation is an integration. Other products can consume a verified blockchain adapter as their use cases mature.

## Current implementation reviewed
- Next.js + viem and ethers; contracts/Noodl3Loyalty.sol, Sepolia and Celo deployment scripts.
- Program creation, static/dynamic visit QR, manual stamps and non-transferable reward claims. These are not transferable points tokens or NFTs.
- lib/wallet.ts checks injected provider and MiniPay network, and uses signWalletMessage. The live QR workflow relies on a merchant signature. Existing deployment addresses and on-chain state are not verified in this review.
- Shared design tokens: neutral control dimensions, outline/focus and motion; existing palette and local fonts preserved for this first pass. Do not duplicate desktop marketing chrome inside the MiniPay container.

## MiniPay acceptance gates
- https://docs.minipay.xyz/getting-started/wallet-connection.html : injected provider, automatic connection in MiniPay, no manual connect CTA in that context, no message-signature authentication. Wallet detection is not server-side identity proof.
- https://docs.minipay.xyz/getting-started/ui-and-container.html : single-column mobile viewport at least 360x640, 44px targets, 16px body, accessible contrast, no new-tab assumptions.
- https://docs.minipay.xyz/getting-started/test-in-minipay.html : Developer Mode, Load test page, Celo Sepolia (11142220). Test with fake funds before mainnet.
- Validate static QR, transaction confirmation/cancellation, wrong network, account changes, duplicate stamp prevention, reward claim and merchant redemption. Verify dynamic QR signing support explicitly; if unsupported, retain existing browser flow and disable that capability in MiniPay until a reviewed alternative exists. Do not silently downgrade replay protection.
- Do not store seed phrases/private keys, personal data or identity profile material on-chain; existing on-chain profile fields require privacy review before additional use. Link MEGU ID to wallet only through a verified user-authorized flow. Reconcile off-chain and on-chain events idempotently; avoid duplicate rewards. No automatic money movement.
- Submit only after tests: https://developer.minipay.to/mini-app-listing . Listing/approval has not been requested or confirmed. No new contract deployment or payment feature is authorized by this design review.

## Design Core
The canonical foundations are mirrored from tokyo/src/design/megu-foundations.css. Use a MiniPay-specific header/widget variant, native transaction confirmation and clear pending/success/error states. A Web portal footer and a MiniPay container footer are different contexts; do not obstruct wallet approval screens. All future adapters must document provenance, access model, chain and contract version.
