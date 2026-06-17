<div align="center">

# DecentraCommerce — Developer Proposal

### Engineering Scope, Architecture & Delivery Plan

[![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)](./crypto-ecommerce-developer-proposal-20260618.md)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)](#delivery-phases)
[![Stack](https://img.shields.io/badge/Stack-React%20%7C%20Node%20%7C%20Solidity-61DAFB?style=for-the-badge&logo=react)](./crypto-ecommerce-developer-proposal-20260618.md#tech-stack)

**Derived from:** [Full Business Plan](./crypto-ecommerce-business-plan-20260618.md) · **Date:** June 18, 2026

[Scope](#1-scope-summary) · [Architecture](#2-architecture) · [Stack](#3-tech-stack) · [Contracts](#4-smart-contracts) · [API](#5-backend-api) · [Phases](#delivery-phases) · [Requirements](#6-requirements) · [Quick Start](#developer-quick-start)

</div>

---

## Document Information

| Field | Value |
|-------|-------|
| **Version** | 1.0 |
| **Audience** | Developers, Dev Lead, contractors |
| **MVP Estimate** | ~31 weeks (~8 months) |
| **First Working Marketplace** | ~20 weeks (~5 months) |
| **Requirements** | 62 FR + 12 NFR |

---

## 1. Scope Summary

**DecentraCommerce** evolves an existing ICO/presale frontend into a **multi-chain crypto marketplace** with on-chain escrow, $CC token rewards, and admin-configurable networks/tokens/wallets.

### What Exists (Codebase Today)

| Module | Status | Notes |
|--------|--------|-------|
| CC Token Contract | ✅ Done | Solidity 0.8.20, BSC testnet |
| Presale Contract + UI | ✅ Done | Addresses hardcoded |
| Landing Page | ✅ Done | Needs refresh |
| Wallet Connection | ✅ Done | MetaMask + WC v1 |
| Swap (1inch) | 🟡 Partial | Legacy Moralis API |
| NFT Mint / Gallery | 🟡 Partial | Rinkeby deprecated |
| Staking UI | 🟡 Partial | No contract integration |
| Marketplace / Cart / Checkout | ❌ Planned | Not started |
| Seller + Admin Panel | ❌ Planned | Not started |
| Backend API | ❌ Planned | Not started |

### What We Build (MVP)

```
┌─────────────────────────────────────────────────────────────────┐
│                     DecentraCommerce Platform                   │
├──────────────┬──────────────────┬───────────────────────────────┤
│ Token Layer  │  Marketplace     │  Admin & Config               │
│ CC / Presale │  Catalog + Search│  Networks / Tokens / Wallets  │
│ Staking      │  Cart + Checkout   │  Users / Sellers / Disputes   │
│ Rewards      │  Escrow Payments   │  Reports / Backups            │
└──────────────┴──────────────────┴───────────────────────────────┘
```

### Phase 0 Blockers (Must Fix First)

| # | Issue | Priority |
|---|-------|----------|
| 1 | ethers.js v5 API used with v6 package | 🔴 Critical |
| 2 | WalletConnect v1 deprecated | 🔴 Critical |
| 3 | react-moralis v1 incompatible with Moralis v2 | 🔴 Critical |
| 4 | Contract addresses hardcoded in source | 🟠 High |
| 5 | Deprecated testnets (Ropsten, Rinkeby) | 🟠 High |
| 6 | Truffle MetaCoin unrelated to CC contracts | 🟡 Medium |
| 7 | Unused deps: mdbreact, firebase, moment | 🟡 Medium |

---

## 2. Architecture

### System Overview

```mermaid
flowchart TB
    subgraph Client["Frontend (React + Vite)"]
        LP[Landing / Marketplace]
        UD[User Dashboard]
        SD[Seller Dashboard]
        AP[Admin Panel]
        CW[Checkout Wizard]
    end

    subgraph Web3["Web3 Layer"]
        RK[RainbowKit + wagmi]
        ETH[ethers / viem]
        SC[Smart Contracts]
    end

    subgraph Backend["Backend (Node.js)"]
        API[REST API]
        DB[(PostgreSQL)]
        RD[(Redis)]
        EL[Event Listener]
    end

    subgraph Chain["Blockchain"]
        BSC[BSC Mainnet]
        POL[Polygon]
        ESC[Escrow Contract]
    end

    LP & UD & SD & AP & CW --> RK
    RK --> ETH --> SC
    API --> DB
    API --> RD
    EL --> SC
    SC --> BSC & POL
    ESC --> BSC & POL
```

### Module Dependency Chain

```mermaid
flowchart TD
    P0[Phase 0: wagmi + ethers v6] --> P2A[Phase 2: SIWE Auth]
    P2B[Phase 2: Admin Network/Token Config] --> P4[Phase 4: Multi-token Payment]
    P3A[Phase 3: Escrow Contract] --> P4
    P4 --> P5[Phase 5: Seller Order Management]
    P2A --> P4
    P0 --> P7[Phase 7: Launch]
    P4 --> P7
```

### Escrow Payment Flow

```mermaid
sequenceDiagram
    participant B as Buyer
    participant E as Escrow Contract
    participant S as Seller
    participant A as Admin

    B->>E: Pay (lock funds)
    S->>E: Mark shipped + tracking
    B->>E: Confirm delivery
    E->>S: Release funds
    Note over B,A: If dispute within 7 days
    B->>A: Open dispute
    A->>E: Resolve (buyer or seller wins)
```

### Route Map

```
Public          Buyer (auth)       Seller              Admin
/               /account           /seller             /admin
/marketplace    /account/orders    /seller/products    /admin/networks
/pre-sale       /cart              /seller/orders      /admin/payments
/swap           /checkout          /seller/analytics   /admin/wallets
/stake          /account/wallet    /seller/wallet      /admin/users …
```

**Checkout wizard:** Delivery → Shipping → Payment (network/token) → Review → Transaction sign

---

## 3. Tech Stack

### Frontend

| Technology | Version | Purpose | Action |
|------------|---------|---------|--------|
| React | 19 | UI framework | Keep |
| Vite | 7 | Build tool | Keep |
| MUI | 7 | Components | Keep |
| **wagmi** | v2 | Web3 hooks | Add |
| **viem** | latest | Ethereum client | Add |
| **RainbowKit** | latest | Wallet UI | Add |
| Zustand | latest | Cart / global state | Add |
| React Hook Form + Zod | latest | Forms | Add |
| ethers.js | 6 | Blockchain calls | Fix API usage |
| i18next | latest | TR / EN (+ more) | Add |

### Backend & Infrastructure

| Technology | Purpose |
|------------|---------|
| Node.js + Express + TypeScript | REST API |
| Prisma + PostgreSQL | Primary database |
| Redis + BullMQ | Cache & jobs |
| Socket.io | Real-time notifications |
| JWT + SIWE | Authentication |
| IPFS + Pinata | Product images |
| Cloudflare R2 | Static assets & backups |
| Docker + GitHub Actions | DevOps |
| Vercel / Railway | Hosting |

### Blockchain

| Service | Purpose |
|---------|---------|
| Alchemy | RPC + webhooks |
| The Graph | On-chain indexing |
| Chainlink | Price oracles |
| Hardhat | Contract dev & test |

### Remove / Replace

`react-moralis` · `@web3-react` · WalletConnect v1 · `mdbreact` · `firebase` · `moment`

### Networks (MVP)

| Tier | Network | Chain ID | Role |
|------|---------|----------|------|
| 1 | BSC | 56 | Primary |
| 1 | Polygon | 137 | Secondary |
| 2 | Arbitrum / Base | 42161 / 8453 | Post-MVP |

**Testnets:** BSC Testnet (97), Sepolia (11155111), Polygon Amoy (80002)

### Wallets (MVP)

MetaMask · WalletConnect v2 · Coinbase Wallet · Trust Wallet (mobile via WC)

Admin flow: enable network → add tokens per network → enable wallet providers → checkout reflects config only.

---

## 4. Smart Contracts

| Contract | Status | Purpose |
|----------|--------|---------|
| `CCToken.sol` | ✅ Done | ERC-20, 1B fixed supply |
| `CCPresale.sol` | ✅ Done | ETH-denominated presale |
| `CCMarketplace.sol` | Phase 3 | Product listing & purchase |
| `CCEscrow.sol` | Phase 3 | Payment lock & release |
| `CCRewards.sol` | Phase 4 | Order reward distribution |
| `CCStaking.sol` | Phase 1 | Staking pool |
| `CCDispute.sol` | Phase 5 | Dispute resolution |
| `CCGovernance.sol` | Future | DAO |

**Escrow states:** `PENDING → ACTIVE → SUCCESS / FAILED` → `claimTokens()` / `claimRefund()`

**Security (pre-launch):** ReentrancyGuard ✅ · Chainlink oracle · Pausable · Timelock · Multisig (Safe 2/3) · External audit

---

## 5. Backend API

```
/api/v1/auth/           SIWE authentication
/api/v1/users/          User CRUD
/api/v1/products/       Product catalog
/api/v1/categories/     Category tree
/api/v1/orders/         Order management
/api/v1/cart/           Cart sync
/api/v1/sellers/        Seller operations
/api/v1/admin/          Admin operations
/api/v1/webhooks/       Blockchain events
/api/v1/prices/         Token prices
/api/v1/notifications/  User notifications
```

### Product Data Model

```typescript
interface Product {
  id: string;
  sellerId: string;
  title: string;
  slug: string;
  description: string;
  categoryId: string;
  images: string[];          // IPFS URLs
  pricing: {
    basePrice: number;
    currency: 'CC' | 'USDT' | 'BNB' | 'ETH' | 'MATIC';
    discountPct: number;
  };
  inventory: { stock: number; sku: string; weight: number };
  shipping: { methods: string[]; freeAbove: number; regions: string[] };
  status: 'DRAFT' | 'ACTIVE' | 'PAUSED' | 'SOLD_OUT';
}
```

### Environments

| Environment | Target |
|-------------|--------|
| Development | localhost (Hardhat) |
| Staging | BSC Testnet |
| Production | BSC + Polygon Mainnet |

---

## Delivery Phases

| Phase | Duration | Focus |
|-------|----------|-------|
| **0** | 2 wk | ethers v6, wagmi + RainbowKit, env-based addresses, Hardhat |
| **1** | 3 wk | Mainnet token/presale, CCStaking, NFT migration |
| **2** | 5 wk | Backend API, SIWE, user dashboard, admin network/token config |
| **3** | 6 wk | CCMarketplace + CCEscrow, audit, catalog UI |
| **4** | 4 wk | Cart, 5-step checkout, multi-token escrow, CCRewards |
| **5** | 5 wk | Seller portal, disputes, analytics, withdrawal |
| **6** | 3 wk | Full admin CRUD, reports, backup, i18n |
| **7** | 3 wk | E2E tests, pentest, mainnet deploy, soft launch |

### Milestones

| Milestone | Week | Target |
|-----------|------|--------|
| Technical debt cleared | 2 | Jul 2026 |
| Token ecosystem live | 5 | Aug 2026 |
| Backend + auth | 10 | Oct 2026 |
| First product listable | 16 | Dec 2026 |
| Checkout working | 20 | Jan 2027 |
| Seller dashboard | 25 | Mar 2027 |
| **MVP Launch** | **31** | **May 2027** |

**Sprint:** 2 weeks · ~16 sprints · Team: 1 Solidity, 1 backend, 1–2 frontend, 1 UI/UX

---

## 6. Requirements

### Functional (Summary by Area)

| Area | IDs | Critical Items |
|------|-----|----------------|
| Token & Blockchain | FR-001–010 | Wallet connect, admin network/token config, checkout filters, TX explorer |
| User & Auth | FR-011–018 | SIWE, profile, dashboard, seller menu |
| Marketplace | FR-019–025 | Catalog, search, categories, IPFS images |
| Cart & Checkout | FR-026–036 | Cart sync, 5-step wizard, escrow lock/release, disputes |
| Seller | FR-037–044 | Onboarding, listings, fulfillment, earnings |
| Admin | FR-045–057 | Users, sellers, orders, networks, tokens, reports |
| Token Ecosystem | FR-058–062 | Presale, staking, rewards, swap |

Full matrix: 62 FR — see project tracking / business plan appendix.

### Non-Functional Targets

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-001 | LCP | < 2.5s |
| NFR-002 | API p95 | < 500ms |
| NFR-003 | TX confirmation UI | < 30s (BSC/Polygon) |
| NFR-004 | Uptime | 99.5% |
| NFR-005 | Responsive | 320px – 2560px |
| NFR-006 | Languages | TR + EN (MVP) |
| NFR-007 | DB backup | Daily automated |

### Launch Acceptance Criteria

| # | Criterion | Verification |
|---|-----------|--------------|
| AC-01 | Buy with USDT on BSC | E2E |
| AC-02 | Escrow releases after delivery confirm | Contract test |
| AC-03 | Admin-added token in checkout | E2E |
| AC-04 | Seller lists product, receives order | E2E |
| AC-05 | CC payer receives reward | Contract + E2E |
| AC-06 | Admin resolves dispute | E2E |
| AC-07 | Backup & restore | Manual |
| AC-08 | Mobile responsive | Lighthouse |
| AC-09 | Audit: zero critical findings | External |
| AC-10 | 100+ BSC mainnet TXs | Soft launch |

---

## Security & Testing

| Layer | Controls |
|-------|----------|
| Frontend | CSP, DOMPurify, TX preview, address verification |
| Backend | Rate limit, sanitization, Prisma queries, audit log |
| Contracts | ReentrancyGuard, timelock, multisig, pause, audit |

| Layer | Tool | Phase |
|-------|------|-------|
| Unit | Jest + Vitest | 0+ |
| Integration | Jest + Supertest | 2+ |
| Contracts | Hardhat + Chai | 1+ |
| E2E | Playwright | 7 |
| Security | Slither + external pentest | 3, 7 |

### Design System (UI)

MUI v7 + Tailwind · Primary `#1cac1d` · Poppins / JetBrains Mono · Breakpoints 320 / 768 / 1024 / 1440 px

---

## Developer Quick Start

```bash
# Prerequisites: Node.js 22+ (24 recommended)
git clone https://github.com/your-org/decentracommerce.git
cd decentracommerce
npm install
cp .env.default .env
npm run start:live-test    # BSC Testnet → http://localhost:5173
```

```env
VITE_NETWORK=0x61
VITE_CONTRACT_ADDRESS=0xBb569C738f56348B21a84D520f679fe41Fd01cc5
VITE_TOKEN_ADDRESS=0xeAfD5b2DCd03f54b12128405D30aC15F89906399
VITE_ALCHEMY_API_KEY=your-key
VITE_BASE_URL=/
```

| Command | Description |
|---------|-------------|
| `npm run start` | Dev server |
| `npm run start:live-test` | BSC Testnet mode |
| `npm run build` | Production build |
| `npm run devchain` | Local Ganache (7545) |
| `npm run deploy` | Deploy contracts |

---

## Immediate Engineering Priorities

1. Run `npm run start:live-test` and verify wallet + presale flow
2. Migrate ethers v5 → v6 API usage
3. Replace WalletConnect v1 with wagmi + RainbowKit
4. Move contract addresses to `.env`
5. Schedule BSC Mainnet deploy for token + presale

---

## Related Documents

| Document | Description |
|----------|-------------|
| [crypto-ecommerce-business-plan-20260618.md](./crypto-ecommerce-business-plan-20260618.md) | Full business plan (strategy, team, legal) |
| [is-plani-crypto-eticaret-20260618.md](./is-plani-crypto-eticaret-20260618.md) | Turkish full plan |
| [README.md](../README.md) | Project setup |

---

<div align="center">

**DecentraCommerce Developer Proposal v1.0** · June 18, 2026  

*Living document — update per phase completion.*

</div>
