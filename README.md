<div align="center">

# DecentraCommerce

### Blockchain-Powered Decentralized E-Commerce Platform

**CC Token Ecosystem · Multi-Chain Marketplace · Escrow Payments · Web3 Rewards**

<br />

[![Version](https://img.shields.io/badge/version-2.0-blue?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/status-In%20Development-orange?style=for-the-badge)]()
[![Network](https://img.shields.io/badge/network-BSC%20%7C%20Polygon-yellow?style=for-the-badge&logo=binance)]()
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)]()
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?style=for-the-badge&logo=solidity)]()
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)]()
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite)]()

<br />

[Executive Summary](#executive-summary) ·
[Roadmap](#roadmap) ·
[Architecture](#architecture) ·
[Tech Stack](#tech-stack) ·
[Requirements](#requirements) ·
[Timeline](#timeline) ·
[Team](#team)

<br />



</div>

---

## Table of Contents

<details open>
<summary><strong>Click to expand / collapse</strong></summary>

- [Executive Summary](#executive-summary)
- [Vision & Mission](#vision--mission)
- [Platform at a Glance](#platform-at-a-glance)
- [Current State](#current-state)
- [Business Model](#business-model)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Token Economy](#token-economy)
- [Blockchain Networks](#blockchain-networks)
- [Wallets & Payments](#wallets--payments)
- [User Portals](#user-portals)
- [Core Modules](#core-modules)
- [Smart Contracts](#smart-contracts)
- [Backend & Infrastructure](#backend--infrastructure)
- [Security](#security)
- [Roadmap](#roadmap)
- [Timeline](#timeline)
- [Requirements Matrix](#requirements-matrix)
- [Design System](#design-system)
- [Testing & Acceptance](#testing--acceptance)
- [Risk Management](#risk-management)
- [Team & Hiring](#team--hiring)
- [Developer Quick Start](#developer-quick-start)
- [Appendix](#appendix)

</details>

---

## Executive Summary

**DecentraCommerce** is a Web3 e-commerce platform built on the **$CC Token** ecosystem. Starting from the *Effortless Order Foods* rewards concept, the project evolves into a full **decentralized marketplace** where users shop with crypto, earn token rewards, and transact through on-chain escrow.

| Metric | Target |
|--------|--------|
| **MVP → Launch** | ~31 weeks (~8 months) |
| **First Working Marketplace** | ~20 weeks (~5 months) |
| **Primary Chain** | BSC Mainnet |
| **Secondary Chain** | Polygon PoS |
| **Total CC Supply** | 1,000,000,000 (fixed) |
| **Marketplace Fee** | 1–2% |
| **Functional Requirements** | 62 FR + 12 NFR |

### What Exists Today

The current codebase is an **ICO / presale frontend** with token launch modules (presale, swap, NFT, staking UI). Full e-commerce (marketplace, cart, checkout, seller portal) is **planned — not yet built**.

### What We Are Building

```
┌─────────────────────────────────────────────────────────────────┐
│                     DecentraCommerce Platform                   │
├──────────────┬──────────────────┬───────────────────────────────┤
│ Token Layer  │  Marketplace     │  Admin & Config               │
│ CC Token     │  Product Catalog │  Network / Token / Wallet     │
│ Presale      │  Cart & Checkout │  Seller & User Management     │
│ Staking      │  Escrow Payments │  Reports & Backups            │
│ Rewards      │  Seller Portal   │  Dispute Resolution           │
└──────────────┴──────────────────┴───────────────────────────────┘
```

---

## Vision & Mission

### Mission

Build a **transparent, low-fee, reward-driven shopping ecosystem** that replaces traditional e-commerce intermediaries with smart contracts and wallet-native identity.

### Problems We Solve

| Problem | Traditional E-Commerce | DecentraCommerce |
|---------|------------------------|------------------|
| High fees | 15–30% platform cut | 1–2% smart contract fee |
| Payment fraud | Chargebacks | Escrow + on-chain proof |
| Data control | Centralized profiles | SIWE wallet identity |
| Loyalty | Low-value points | $CC token rewards |
| Payments | Card / fiat only | Multi-chain + multi-token |

### Three Pillars

| Pillar | Description |
|--------|-------------|
| **Token Economy** | Presale, staking, order rewards, checkout discounts |
| **Marketplace** | Escrow-protected commerce, buyer & seller dashboards |
| **Admin Control** | Configurable networks, tokens, wallets, and fees |

### Target Users

| Segment | Role |
|---------|------|
| **Buyers** | Shop with crypto, earn $CC rewards |
| **Sellers** | List products, fulfill orders, withdraw earnings |
| **Investors** | Presale, staking, ecosystem participation |
| **Admins** | Platform config, moderation, dispute resolution |

---

## Platform at a Glance

### Token Allocation

| Allocation | Share | Amount (CC) |
|------------|-------|-------------|
| Staking Pool | 25% | 250,000,000 |
| Ecosystem Rewards | 20% | 200,000,000 |
| CEX Reserve | 15% | 150,000,000 |
| Team & Advisors | 10% | 100,000,000 |
| Presale | 10% | 100,000,000 |
| DEX Liquidity | 10% | 100,000,000 |
| Customer Rewards | 5% | 50,000,000 |
| Airdrop | 5% | 50,000,000 |

### CC Payment Incentives

| Payment Method | Buyer Reward | Checkout Discount |
|----------------|--------------|-------------------|
| $CC Token | 10% CC back | 5% off |
| Stablecoin (USDT/USDC) | 5% CC back | — |
| Native (BNB/ETH/MATIC) | 3% CC back | — |

### Revenue Model

- **1–2%** marketplace transaction fee
- Premium seller subscriptions
- **2.5%** NFT marketplace commission
- Featured listings & advertising

---

## Current State

### Module Status

| Module | Status | Notes |
|--------|--------|-------|
| CC Token Contract | ✅ Done | Solidity 0.8.20, BSC testnet |
| Presale Contract | ✅ Done | State machine complete |
| Presale Frontend | ✅ Done | Addresses hardcoded |
| Landing Page | ✅ Done | Needs refresh |
| Wallet Connection | ✅ Done | MetaMask + WC v1 |
| Swap (1inch) | 🟡 Partial | Legacy Moralis API |
| NFT Mint / Gallery | 🟡 Partial | Rinkeby deprecated |
| Staking UI | 🟡 Partial | No contract integration |
| Moralis Integration | 🟡 Partial | v1 API deprecated |
| Marketplace | ❌ Planned | Not started |
| Cart / Checkout | ❌ Planned | Not started |
| Seller Dashboard | ❌ Planned | Not started |
| Admin Panel | ❌ Planned | Not started |
| Backend API | ❌ Planned | Not started |

### Critical Technical Debt

> [!WARNING]
> These items block production readiness and must be resolved in **Phase 0**.

| # | Issue | Priority | Phase |
|---|-------|----------|-------|
| 1 | ethers.js v5 API used with v6 package | 🔴 Critical | 0 |
| 2 | WalletConnect v1 deprecated | 🔴 Critical | 0 |
| 3 | react-moralis v1 incompatible with Moralis v2 | 🔴 Critical | 0 |
| 4 | Contract addresses hardcoded in source | 🟠 High | 0 |
| 5 | Deprecated testnets (Ropsten, Rinkeby) | 🟠 High | 0 |
| 6 | Truffle MetaCoin unrelated to CC contracts | 🟡 Medium | 0 |
| 7 | Unused deps: mdbreact, firebase, moment | 🟡 Medium | 0 |

---

## Business Model

```mermaid
flowchart LR
    A[User Orders] --> B[Earns CC Rewards]
    B --> C[Stake or Spend]
    C --> D[Volume Increases]
    D --> E[Token Value Grows]
    E --> F[More Sellers Join]
    F --> G[Ecosystem Expands]
    G --> A
```

---

## Architecture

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

---

## Tech Stack

### Frontend

| Technology | Version | Purpose | Action |
|------------|---------|---------|--------|
| React | 19 | UI framework | Keep |
| Vite | 7 | Build tool | Keep |
| MUI | 7 | Component library | Keep |
| React Router | 7 | Routing | Keep |
| **wagmi** | v2 | Web3 React hooks | Add |
| **viem** | latest | Ethereum client | Add |
| **RainbowKit** | latest | Wallet connect UI | Add |
| Zustand | latest | Cart / global state | Add |
| React Hook Form + Zod | latest | Forms & validation | Add |
| Framer Motion | latest | Animations | Add |
| Recharts | latest | Dashboard charts | Add |
| i18next | latest | TR / EN / DE / ES / FR / RU / AR / CN localization | Add |
| ethers.js | 6 | Blockchain calls | Fix API usage |

### Backend

| Technology | Purpose |
|------------|---------|
| Node.js + Express + TypeScript | REST API |
| Prisma + PostgreSQL | Primary database |
| Redis + BullMQ | Cache & job queue |
| Socket.io | Real-time notifications |
| JWT + SIWE | Authentication |
| IPFS + Pinata | Product images / metadata |
| Cloudflare R2 | Static assets & backups |

### Blockchain Services

| Service | Purpose |
|---------|---------|
| Alchemy | RPC + webhooks |
| The Graph | On-chain indexing |
| Chainlink | Price oracles |
| Hardhat | Contract development & testing |

### Remove / Replace

| Package | Reason |
|---------|--------|
| react-moralis | Deprecated |
| @web3-react | Replace with wagmi |
| mdbreact | Unused |
| firebase | Unused |
| moment | Replace with date-fns |
| WalletConnect v1 | Deprecated |

---

## Token Economy

### Contracts (Planned Map)

| Contract | Status | Purpose |
|----------|--------|---------|
| `CCToken.sol` | ✅ Done | ERC-20, 1B fixed supply |
| `CCPresale.sol` | ✅ Done | ETH-denominated presale |
| `CCMarketplace.sol` | 🔜 Phase 3 | Product listing & purchase |
| `CCEscrow.sol` | 🔜 Phase 3 | Payment lock & release |
| `CCRewards.sol` | 🔜 Phase 4 | Order reward distribution |
| `CCStaking.sol` | 🔜 Phase 1 | Staking pool |
| `CCDispute.sol` | 🔜 Phase 5 | Dispute resolution |
| `CCGovernance.sol` | 📅 Future | DAO governance |

---

## Blockchain Networks

### Production Strategy

| Tier | Network | Chain ID | Role | E-Commerce Fit |
|------|---------|----------|------|----------------|
| **1** | BSC | 56 | Primary | ⭐⭐⭐⭐⭐ Excellent |
| **1** | Polygon | 137 | Secondary | ⭐⭐⭐⭐⭐ Excellent |
| **2** | Arbitrum | 42161 | Expansion | ⭐⭐⭐⭐ Very Good |
| **2** | Base | 8453 | Expansion | ⭐⭐⭐⭐ Very Good |
| **3** | Ethereum | 1 | High-value TX | ⭐⭐⭐ Good (high gas) |

### Testnet Mapping

| Mainnet | Testnet | Chain ID |
|---------|---------|----------|
| BSC | BSC Testnet | 97 |
| Ethereum | Sepolia | 11155111 |
| Polygon | Amoy | 80002 |
| Arbitrum | Arbitrum Sepolia | 421614 |

### RPC Providers

| Provider | Use Case |
|----------|----------|
| Alchemy | Primary RPC |
| Infura | Fallback RPC |
| Ankr | Secondary fallback |

> Admin panel must support **multiple RPC URLs per network** with automatic failover.

---

## Wallets & Payments

### Supported Wallets

#### MVP (Launch)

| Wallet | Method | Desktop | Mobile |
|--------|--------|---------|--------|
| MetaMask | Injected | ✅ | ✅ (via WC) |
| WalletConnect v2 | Protocol | ✅ | ✅ |
| Coinbase Wallet | SDK | ✅ | ✅ |
| Trust Wallet | WC v2 | — | ✅ |

#### Post-Launch (Auto via WC v2)

Rainbow · 1inch · Zerion · TokenPocket · imToken · OKX · Brave

#### Future

Safe (multisig) · Argent · Biconomy (Account Abstraction / gasless checkout)

### Admin-Controlled Configuration

```
Admin enables network  →  Admin adds tokens per network  →  Admin enables wallets
         ↓                           ↓                              ↓
   Checkout shows only        Payment methods with           Connect modal shows
   active networks            balances & discounts            active providers
```

### Default Token Registry

<details>
<summary><strong>BSC Mainnet (56)</strong></summary>

| Token | Address | Type | Default |
|-------|---------|------|---------|
| BNB | Native | Gas + Payment | Active |
| $CC | TBD post-deploy | Platform | Active |
| USDT | `0x55d398326f99059fF775485246999027B3197955` | Stablecoin | Active |
| USDC | `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` | Stablecoin | Active |
| BUSD | `0xe9e7CEA3DedcA5984780Bafc599bD69ADd087D56` | Stablecoin | Inactive |

</details>

<details>
<summary><strong>Polygon Mainnet (137)</strong></summary>

| Token | Address | Type | Default |
|-------|---------|------|---------|
| MATIC | Native | Gas + Payment | Active |
| $CC | TBD post-deploy | Platform | Active |
| USDT | `0xc2132D05D31c914a87C6611C10748AEb04B58e8F` | Stablecoin | Active |
| USDC | `0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174` | Stablecoin | Active |

</details>

---

## User Portals

### Route Map

```
Public
├── /                    Home
├── /about               About
├── /marketplace         Product catalog
├── /marketplace/product/[slug]
├── /pre-sale            Token presale
├── /swap                Token swap
├── /stake               Staking
├── /gallery             NFT gallery
└── /mint                NFT mint

Buyer (auth required)
├── /account             Dashboard
├── /account/orders      Order history
├── /account/wallet      Wallet & balances
├── /account/rewards     CC rewards
├── /cart                Shopping cart
└── /checkout            5-step payment wizard

Seller
├── /seller              Seller dashboard
├── /seller/products     Product management
├── /seller/orders       Order fulfillment
├── /seller/analytics    Sales analytics
└── /seller/wallet       Earnings & withdrawal

Admin
├── /admin               Admin dashboard
├── /admin/networks      Network config
├── /admin/payments      Token & payment config
├── /admin/wallets       Wallet provider config
├── /admin/users         User management
├── /admin/sellers       Seller management
├── /admin/orders        Orders & disputes
├── /admin/reports       Analytics & exports
├── /admin/settings      System settings
└── /admin/backup        Backup & restore
```

### Checkout Wizard (5 Steps)

| Step | Screen | Key Fields |
|------|--------|------------|
| 1 | **Delivery** | Name, phone, address, save as default |
| 2 | **Shipping** | Standard / Express / Free threshold |
| 3 | **Payment** | Network → Token → Wallet balance check |
| 4 | **Review** | Full summary + escrow info + T&C |
| 5 | **Transaction** | Wallet sign → TX hash → confirmation |

### Seller Onboarding

1. User clicks **Become a Seller** in account menu
2. Submit store name, category, payout wallet
3. Admin approval (or auto-approve toggle)
4. **Seller Panel** menu item appears (green accent badge)
5. Seller accesses `/seller` — separate dashboard layout

---

## Core Modules

### Landing Page Sections

| # | Section | Content |
|---|---------|---------|
| 1 | Navbar | Logo, nav links, Connect Wallet, network indicator |
| 2 | Hero | "Effortless Order Foods with $CC Rewards" + CTAs |
| 3 | Stats band | Volume, users, live CC price, rewards distributed |
| 4 | Partners | Partner logos |
| 5 | Features | Crypto pay, CC rewards, escrow, multi-chain |
| 6 | How it works | Connect → Shop → Earn |
| 7 | Featured products | 6–8 marketplace preview cards |
| 8 | Tokenomics | Allocation chart |
| 9 | Roadmap | Phase timeline |
| 10 | Footer | Links, social, contract addresses |

### User Dashboard Widgets

| Widget | Data |
|--------|------|
| Total spent | Lifetime purchase value |
| CC earned | Reward balance |
| Active orders | In-progress count |
| Wallet balance | Multi-token view |
| Recent orders | Last 5 orders |
| Reward chart | 30-day bar chart |

### Admin Panel Modules

| Module | Capabilities |
|--------|-------------|
| **Dashboard** | Live metrics, volume charts, quick actions |
| **Users** | Search, ban, manual CC rewards |
| **Sellers** | Approve/reject applications, commission override |
| **Products** | Moderation, feature, bulk actions |
| **Orders** | Full order view, dispute resolution |
| **Categories** | Tree view, drag-drop ordering |
| **Networks** | Add/edit/toggle chains, RPC failover |
| **Tokens** | Per-network token registry, price feeds |
| **Wallets** | Enable/disable providers, sort order |
| **Reports** | Financial, user, product, blockchain exports |
| **Settings** | Maintenance mode, SEO, notification templates |
| **Backup** | Auto DB/IPFS backup, one-click restore |

---

## Smart Contracts

### Escrow State Machine

```
PENDING → ACTIVE → SUCCESS / FAILED
                      ↓
              claimTokens() / claimRefund()
```

### Security Checklist

- [x] ReentrancyGuard on all payment functions
- [ ] Chainlink price oracle integration
- [ ] Pausable emergency stop
- [ ] Timelock on admin functions
- [ ] Multisig admin (Safe 2/3)
- [ ] Pre-launch audit (Certik / Hacken)

---

## Backend & Infrastructure

### API Endpoints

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

### Environments

| Environment | Target |
|-------------|--------|
| Development | localhost (Hardhat) |
| Staging | BSC Testnet |
| Production | BSC + Polygon Mainnet |

### DevOps

| Tool | Purpose |
|------|---------|
| Docker + Compose | Containerization |
| GitHub Actions | CI/CD |
| Vercel | Frontend hosting |
| Railway / Fly.io | Backend hosting |
| Cloudflare | CDN + SSL |
| Sentry | Error monitoring |

---

## Security

| Layer | Controls |
|-------|----------|
| **Frontend** | CSP headers, DOMPurify, TX preview before sign, address verification |
| **Backend** | Rate limiting, input sanitization, Prisma parameterized queries, admin audit log |
| **Contracts** | ReentrancyGuard, Solidity 0.8+, timelock, multisig, emergency pause, external audit |

### Non-Functional Targets

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-001 | Page load (LCP) | < 2.5s |
| NFR-002 | API response (p95) | < 500ms |
| NFR-003 | TX confirmation display | < 30s (BSC/Polygon) |
| NFR-004 | Uptime | 99.5% |
| NFR-005 | Responsive range | 320px – 2560px |
| NFR-006 | Languages | TR + EN |
| NFR-007 | DB backup | Daily automated |

---

## Roadmap

### Phase Overview

```mermaid
gantt
    title DecentraCommerce Delivery Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Phase 0
    Technical Cleanup           :p0, 2026-06-18, 2w

    section Phase 1
    Token & Presale             :p1, after p0, 3w

    section Phase 2
    User Infrastructure         :p2, after p1, 5w

    section Phase 3
    Marketplace Core            :p3, after p2, 6w

    section Phase 4
    Cart & Payments             :p4, after p3, 4w

    section Phase 5
    Seller Ecosystem            :p5, after p4, 5w

    section Phase 6
    Admin Panel                 :p6, after p5, 3w

    section Phase 7
    Test & Launch               :p7, after p6, 3w
```

### Phase Details

<details>
<summary><strong>Phase 0 — Technical Cleanup · 2 weeks</strong></summary>

| Task | Duration | Priority |
|------|----------|----------|
| ethers.js v5 → v6 API migration | 2 days | Critical |
| WalletConnect v1 → wagmi + RainbowKit | 3 days | Critical |
| Replace react-moralis with Alchemy | 2 days | Critical |
| Move contract addresses to `.env` | 0.5 days | High |
| Remove unused packages | 0.5 days | Medium |
| Clean deprecated testnet refs | 0.5 days | High |
| Truffle → Hardhat migration | 1 day | Medium |
| BSC Testnet stabilization | 1 day | High |

</details>

<details>
<summary><strong>Phase 1 — Token & Presale · 3 weeks</strong></summary>

| Task | Duration |
|------|----------|
| CC Token BSC Mainnet deploy | 3 days |
| CCPresale BSC Mainnet deploy | 3 days |
| CCStaking.sol + frontend integration | 1.5 weeks |
| NFT Mint → BSC/Polygon migration | 2 days |
| 1inch swap wagmi update | 1 day |

</details>

<details>
<summary><strong>Phase 2 — User Infrastructure · 5 weeks</strong></summary>

| Task | Duration |
|------|----------|
| Backend API (Express + Prisma + PostgreSQL) | 2 weeks |
| SIWE authentication | 2 days |
| User profile & dashboard | 1.5 weeks |
| Admin panel: network, token, wallet config | 1 week |

</details>

<details>
<summary><strong>Phase 3 — Marketplace Core · 6 weeks</strong></summary>

| Task | Duration |
|------|----------|
| CCMarketplace.sol + CCEscrow.sol | 2.5 weeks |
| Smart contract audit | 1 week |
| Product catalog & seller listing UI | 1.5 weeks |
| Categories + search/filter | 1 week |

</details>

<details>
<summary><strong>Phase 4 — Cart & Payments · 4 weeks</strong></summary>

| Task | Duration |
|------|----------|
| Cart module (Zustand) | 3 days |
| 5-step checkout wizard | 1 week |
| Multi-token payment + escrow TX | 1 week |
| Polygon support + CCRewards.sol | 1 week |

</details>

<details>
<summary><strong>Phase 5 — Seller Ecosystem · 5 weeks</strong></summary>

| Task | Duration |
|------|----------|
| Seller application & approval | 3 days |
| Seller dashboard (all pages) | 2 weeks |
| Dispute system (CCDispute.sol + UI) | 1 week |
| Analytics + earnings withdrawal | 1 week |

</details>

<details>
<summary><strong>Phase 6 — Admin Panel · 3 weeks</strong></summary>

| Task | Duration |
|------|----------|
| Full CRUD modules | 1 week |
| Reporting & charts | 4 days |
| Backup system | 2 days |
| Notifications + i18n (TR/EN) | 5 days |

</details>

<details>
<summary><strong>Phase 7 — Test & Launch · 3 weeks</strong></summary>

| Task | Duration |
|------|----------|
| E2E tests (Playwright) | 1 week |
| Penetration test + performance | 5 days |
| Mainnet deployment | 2 days |
| Soft launch (beta users) | 3 days |

</details>

<details>
<summary><strong>Phase 8 — Future (Post-Launch)</strong></summary>

| Feature | Duration |
|---------|----------|
| React Native mobile app | 10 weeks |
| Arbitrum + Base support | 2 weeks |
| ML recommendation engine | 5 weeks |
| DAO governance module | 5 weeks |
| Cross-chain bridge | 8 weeks |
| Live auction system | 4 weeks |

</details>

---

## Timeline

### Milestones

| Milestone | Week | Target Date |
|-----------|------|-------------|
| Technical debt cleared | 2 | July 2026 |
| Token ecosystem live | 5 | August 2026 |
| Backend + auth operational | 10 | October 2026 |
| First product listable | 16 | December 2026 |
| Checkout wizard working | 20 | January 2027 |
| Seller dashboard complete | 25 | March 2027 |
| Admin panel complete | 28 | April 2027 |
| **MVP Launch** | **31** | **May 2027** |

### Sprint Structure

| Parameter | Value |
|-----------|-------|
| Sprint length | 2 weeks |
| Total sprints | ~16 |
| Team (assumed) | 1 Solidity, 1 backend, 1–2 frontend, 1 UI/UX |

```
Week  1-2   Phase 0   Technical cleanup
Week  3-5   Phase 1   Token / Presale / Staking
Week  6-10  Phase 2   User infrastructure
Week 11-16  Phase 3   Marketplace core
Week 17-20  Phase 4   Cart & payments
Week 21-25  Phase 5   Seller ecosystem
Week 26-28  Phase 6   Admin panel
Week 29-31  Phase 7   Test & launch
─────────────────────────────────────────
Total MVP → Launch:      ~31 weeks (~8 months)
First working marketplace: ~20 weeks (~5 months)
```

---

## Requirements Matrix

### Functional Requirements Summary

<details>
<summary><strong>A. Token & Blockchain (FR-001 – FR-010)</strong></summary>

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR-001 | Connect wallet via MetaMask, WC v2, Coinbase | Critical | 0 |
| FR-002 | Admin toggle networks on/off | Critical | 2 |
| FR-003 | Admin add token addresses as payment methods | Critical | 2 |
| FR-004 | Auto-fetch token symbol/decimals/logo | High | 2 |
| FR-005 | Checkout shows only admin-enabled networks/tokens | Critical | 4 |
| FR-006 | CC payment discount + reward | High | 4 |
| FR-007 | Multi-chain: BSC, Polygon, Ethereum | High | 4 |
| FR-008 | Live price feeds (Chainlink + CoinGecko) | High | 2 |
| FR-009 | Gas estimate before payment | Medium | 4 |
| FR-010 | TX hash explorer link after confirmation | Critical | 4 |

</details>

<details>
<summary><strong>B. User & Auth (FR-011 – FR-018)</strong></summary>

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR-011 | SIWE wallet login | Critical | 2 |
| FR-012 | Optional email for notifications | Medium | 2 |
| FR-013 | User profile + shipping addresses | High | 2 |
| FR-014 | User dashboard (orders, wallet, rewards) | Critical | 2 |
| FR-015 | "Seller Panel" menu for approved sellers | Critical | 5 |
| FR-016 | "Become a Seller" for non-sellers | High | 5 |
| FR-017 | Wishlist | Medium | 2 |
| FR-018 | Notification center | Medium | 6 |

</details>

<details>
<summary><strong>C. Marketplace (FR-019 – FR-025)</strong></summary>

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR-019 | Product listing with filter/sort/search | Critical | 3 |
| FR-020 | Product detail with token selector | Critical | 3 |
| FR-021 | Admin-managed category tree | High | 3 |
| FR-022 | IPFS product image upload | High | 3 |
| FR-023 | Reviews & ratings | Medium | 5 |
| FR-024 | Similar product recommendations | Low | 5 |
| FR-025 | NFT product support (ERC-721) | Medium | 3 |

</details>

<details>
<summary><strong>D. Cart & Checkout (FR-026 – FR-036)</strong></summary>

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR-026 | Cart add/remove/update quantity | Critical | 4 |
| FR-027 | Cart LocalStorage + wallet sync | High | 4 |
| FR-028 | 5-step payment wizard | Critical | 4 |
| FR-029 | Saved delivery addresses | Critical | 4 |
| FR-030 | Shipping method selection | High | 4 |
| FR-031 | Network + token + wallet selection | Critical | 4 |
| FR-032 | Order review with escrow info | Critical | 4 |
| FR-033 | Live TX status tracking | Critical | 4 |
| FR-034 | Escrow lock → release on delivery | Critical | 3 |
| FR-035 | Auto-release after 7 days | High | 3 |
| FR-036 | Dispute open + admin resolution | Medium | 5 |

</details>

<details>
<summary><strong>E. Seller (FR-037 – FR-044) · F. Admin (FR-045 – FR-057) · G. Token Ecosystem (FR-058 – FR-062)</strong></summary>

See full requirement IDs in project tracking. Total: **62 functional + 12 non-functional requirements**.

</details>

### Launch Acceptance Criteria

| # | Criterion | Verification |
|---|-----------|--------------|
| AC-01 | User can buy with USDT on BSC | E2E pass |
| AC-02 | Escrow releases funds after delivery confirm | Contract test |
| AC-03 | Admin-added token appears in checkout | E2E pass |
| AC-04 | Seller can list product and receive order | E2E pass |
| AC-05 | CC payer receives reward | Contract + E2E |
| AC-06 | Dispute resolved by admin | E2E pass |
| AC-07 | Backup & restore works | Manual test |
| AC-08 | Mobile responsive on all pages | Lighthouse |
| AC-09 | Security audit: zero critical findings | External audit |
| AC-10 | 100+ successful BSC mainnet TXs | Soft launch metric |

---

## Design System

| Element | Specification |
|---------|---------------|
| **UI Framework** | MUI v7 + Tailwind CSS utilities |
| **Style** | Glassmorphism cards, dark mode support |
| **Primary Color** | `#1cac1d` (CC green) |
| **Secondary Color** | `#0d6efd` (blue) |
| **Typography** | Poppins (UI) · JetBrains Mono (addresses/code) |
| **Animation** | Framer Motion micro-interactions |
| **Charts** | Recharts (dashboards) |
| **Product Gallery** | Swiper.js |
| **Breakpoints** | 320 / 768 / 1024 / 1440 px |
| **Seller Theme** | Green accent sidebar |
| **Admin Theme** | Dark sidebar `#1a1a2e` + light content |

---

## Testing & Acceptance

| Layer | Tool | Phase |
|-------|------|-------|
| Unit | Jest + Vitest | 0+ |
| Integration | Jest + Supertest | 2+ |
| Smart Contract | Hardhat + Chai | 1+ |
| E2E | Playwright | 7 |
| Security | Slither + Mythril + external pentest | 3, 7 |
| Performance | Lighthouse + k6 | 7 |

---

## Risk Management

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Smart contract exploit | Medium | Critical | Audit + bug bounty + timelock |
| RPC outage | High | Medium | Multi-RPC failover |
| Token price manipulation | Medium | High | Chainlink oracle + limits |
| Gas spike (Ethereum) | High | Medium | BSC/Polygon primary |
| Wallet phishing | Medium | High | Address verification UI |
| Escrow fund lock | Low | Critical | Admin emergency + multisig |
| Low CC liquidity | Medium | Medium | DEX pool + CEX listing |

### Legal Considerations

| Topic | Action | Phase |
|-------|--------|-------|
| KYC/AML | Optional module (Sumsub) | 8 |
| GDPR/KVKK | Privacy policy + account deletion | 2 |
| Consumer rights | Return policy + checkout consent | 4 |
| Token regulation | Legal counsel review | Pre-1 |
| Escrow licensing | Legal counsel review | Pre-3 |

---

## Team & Hiring

### Current Team

| Name | Role | Phase Contribution |
|------|------|-------------------|
| Kevin Smith | CEO / Co-founder | All phases — leadership |
| Derek Smith | Dev & Test Lead | Phases 0–7 — technical lead |
| Ajay Jain | Web Dev Manager | Phases 2–6 — frontend |
| Vladimir Urosevic | Restaurant Support Manager | Phases 3–5 — domain expertise |
| Bhumish Shaw | Server Admin Manager | Phase 2+ — DevOps |
| Gow Patel | Mobile Dev Manager | Phase 8 — mobile app |

### Priority Hires

| Role | Needed By | Priority |
|------|-----------|----------|
| Solidity Developer | Before Phase 3 | 🔴 Critical |
| Backend Developer (Node/TS) | Before Phase 2 | 🔴 Critical |
| UI/UX Designer | Before Phase 3 | 🟠 High |

---

## Developer Quick Start

```bash
# Prerequisites: Node.js 22+ (24 recommended)
git clone https://github.com/your-org/decentracommerce.git
cd decentracommerce
npm install
cp .env.default .env
npm run start:live-test    # BSC Testnet mode
# → http://localhost:5173
```

### Environment Variables

```env
VITE_NETWORK=0x61
VITE_CONTRACT_ADDRESS=0xBb569C738f56348B21a84D520f679fe41Fd01cc5
VITE_TOKEN_ADDRESS=0xeAfD5b2DCd03f54b12128405D30aC15F89906399
VITE_ALCHEMY_API_KEY=your-key
VITE_BASE_URL=/
```

### Scripts

| Command | Description |
|---------|-------------|
| `npm run start` | Dev server |
| `npm run start:live-test` | BSC Testnet mode |
| `npm run build` | Production build |
| `npm run devchain` | Local Ganache (port 7545) |
| `npm run deploy` | Deploy contracts |

---

## Appendix

### Related Documents

| Document | Description |
|----------|-------------|
| [README.md](../README.md) | Project setup guide |
| [is-plani-crypto-eticaret-20260618.md](./is-plani-crypto-eticaret-20260618.md) | Turkish full business plan |
| [live-test-ortami-kurulum-20250617.md](./live-test-ortami-kurulum-20250617.md) | Live test environment guide |
| [kurulum-yavaslik-analizi-20250617.md](./kurulum-yavaslik-analizi-20250617.md) | Install performance analysis |

### Admin: Add Payment Method (Quick Reference)

```
1. /admin/networks     → Enable network (BSC, Polygon, …)
2. /admin/payments     → Select network → Add token address → Auto-fetch metadata → Toggle active
3. /admin/wallets      → Enable wallet providers → Set sort order
4. Verify in /checkout → Only active networks, tokens, wallets appear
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

---

<div align="center">

<br />

**DecentraCommerce** — Shop with crypto. Earn with $CC.

<br />

| | |
|---|---|
| **Version** | 2.0 (Extended) |
| **Last Updated** | June 18, 2026 |
| **Requirements** | 62 FR + 12 NFR |
| **MVP Timeline** | ~31 weeks (~8 months) |
| **First Marketplace** | ~20 weeks (~5 months) |

<br />

*This is a living business plan. Updated as each phase completes.*

</div>
