# SuiPayroll

**Pay your whole team on Sui in one transaction.**

Live app: https://suipayroll.vercel.app

SuiPayroll is a web app for running crypto payroll on the Sui blockchain. An employer sets up a payroll batch (employees, wallet addresses, amounts and a payday), funds it from their wallet, and pays everyone at once. Each employee receives an on-chain payslip.

## Features

- **Batch payroll** in SUI or USDC: one transaction pays every employee in the batch.
- **Scheduled payday:** pick a date; the dashboard counts down and shows what's pending vs paid.
- **CSV import** for large teams, plus saved **templates** for repeat payrolls.
- **Payslips:** employees connect their wallet and see their payslip NFTs.
- **History** of past batches, with links to each transaction and object on Suiscan.
- Works with any Sui wallet through `@mysten/dapp-kit`; mobile-friendly layout.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Framer Motion |
| Sui | `@mysten/dapp-kit`, `@mysten/sui` (transaction building, owned-object queries) |
| Data | TanStack Query (polling balances and batches), PapaParse (CSV) |

The app calls a Move module with three entry functions: `create_batch`, `execute_payroll` and `cancel_batch`.

## Run locally

```bash
npm install
cp .env.example .env   # set VITE_PACKAGE_ID to your published Move package
npm run dev
```

| Variable | Default | Meaning |
|---|---|---|
| `VITE_PACKAGE_ID` | `0x0` | Published `suipayroll` Move package ID |
| `VITE_MODULE_NAME` | `suipayroll` | Module name inside the package |
| `VITE_SUI_NETWORK` | `testnet` | `testnet`, `mainnet` or `devnet` |
| `VITE_SUI_RPC_URL` | Sui public testnet node | Optional custom RPC |

## Project structure

```
src/
  pages/       Landing, Dashboard, CreatePayroll, BatchDetail, History, Payslips
  components/  Navbar, BatchCard, DatePicker, shared UI
  hooks/       useSuiData (balances, batches, payslips), useTransactions (create/execute/cancel)
  utils/       contract config, helpers, CSV templates, demo data
```
