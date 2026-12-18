# USDT P2P Next.js Frontend Starter

Mobile-first UI with Home, Buy USDT, My Team, Sell USDT and Mine pages. Includes demo API routes for UI preview.

## Requirements
- Node.js 20 or newer
- npm

## Run locally
1. Extract this ZIP.
2. Open the project folder in VS Code.
3. Open Terminal in the folder containing `package.json`.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open http://localhost:3000.

## Production build
Run `npm run build`, then `npm start`.

## Important security / backend note
This archive is a frontend and demo API starter, not a live exchange or production-ready P2P payment system. Demo API responses do not create real orders, wallet addresses, payouts, or balances. Do not send USDT to any address displayed by a demo. Before launch, implement authentication, database persistence, server-side validation, unique deposit-address allocation, blockchain confirmation checks, withdrawal approval, ledger accounting, rate limits, audit logs, and secrets in environment variables. Never credit balances based only on screenshots or client-submitted transaction hashes.
