# Stellar Complaint and Issue Reporting DApp

A modern React + Vite frontend for a Soroban smart contract that manages complaint lifecycles on Stellar testnet.

This app lets users connect a wallet, file complaints, assign handlers, resolve issues, escalate urgent cases, and query complaint records from on-chain data.

## Live UI Preview

### 1. Modern Complaint Management Interface
![UI Preview 1](public/ui%201.jpeg)

### 2. Alternate Interface Snapshot
![UI Preview 2](public/ui%202.jpeg)

### 3. Contract Presence on Stellar Expert
![Stellar Expert Contract View](public/wallet.jpeg)

## Wallet and Contract Link

- Stellar Expert (Testnet): https://stellar.expert/explorer/testnet/contract/CCOWUFPBKFQCIYKJ3LAVRQVTH5ZIJH4WLNFA2RPUO7PT6TBKIMHBZ447

## Highlights

- Wallet connect flow for Stellar users
- File complaint with metadata (ID, reporter, category, severity)
- Assign complaint handlers/admins
- Resolve and escalate complaint actions
- Query actions: get single complaint, list all, and count records
- Responsive interface for desktop and mobile

## Tech Stack

- React 19
- Vite 8
- Soroban/Stellar client integration
- Custom CSS UI system

## Project Structure

```
src/
	App.jsx
	App.css
	main.jsx
lib/
	stellar.js
contract/
	contracts/hello-world/
```

## Getting Started

1. Install dependencies

```bash
npm install
```

2. Run in development

```bash
npm run dev
```

3. Build for production

```bash
npm run build
```

## Notes

- This repository targets Stellar testnet.
- Ensure your wallet extension is connected to the correct network when testing contract interactions.

## Author

Shuvam Dutta
