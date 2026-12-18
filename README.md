# Intellact × PayZoll

### AI-native commerce CRM with a PayZoll cross-border payments layer, integrated with Paytm for INR collection and payout

> Intellact is the merchant workspace for audience intelligence, campaigns, customer conversations, landing pages, and payment analysis. **PayZoll** is the dual-rail (stablecoin + fiat) cross-border payments platform behind it: international payers settle in USDC/USDT or fiat, and PayZoll converts and settles into INR with remittance documentation. **Paytm** is the domestic INR rail: checkout, payment links, payouts, and webhooks.

## What is in this repository

| Product surface | Responsibility | Source of truth |
|---|---|---|
| **Intellact Command Center** | Merchant operations, campaigns, creative, landing pages, analytics | Intellact services + Supabase when configured |
| **Commerce CRM** | Revenue call queue, payment risk, recovery opportunity, response SLA | Intellact workspace (`/commerce`) |
| **Operator** | Typed, Zod-validated research, campaign, landing, analytics, and commerce tools | Intellact service layer |
| **PayZoll Cross-Border** | Stablecoin/fiat intake, FX conversion, INR settlement, remittance docs (FIRA) | PayZoll platform (separate app, `localhost:3001/app`) |
| **Paytm Rail** | INR checkout, payment links, payouts, status webhooks, audit trail | Paytm Payment Gateway (Staging) + Intellact payment policy |

## PayZoll architecture (dual rail)

```mermaid
flowchart LR
    Payer[Overseas client / employer] -->|USDC / USDT| SR
    Payer -->|USD / EUR / AED etc.| FR

    subgraph PZ[PayZoll · localhost:3001/app]
        direction TB
        subgraph SR[Stablecoin rail]
            Addr[Deposit address]
            Stellar[Stellar: path payments, fee-bump batches, SEP-24 / SEP-12 anchors]
            Addr --> Stellar
        end
        subgraph FR[Fiat rail]
            VBAN[Virtual bank account · VBAN]
        end
        Conv[Conversion & routing · FX]
        Comp[Compliance: KYC, remittance docs / FIRA]
        Ledger[(Event log + reconciliation)]
        SR --> Conv
        FR --> Conv
        Conv --> Comp
        Comp --> Ledger
    end

    subgraph I[Intellact · localhost:3000]
        CRM[Commerce CRM]
        OP[Operator]
        PI[Payment intelligence]
        Pol[Deterministic payment policy + audit ledger]
        CRM --> PI
        OP --> PI
        PI --> Pol
    end

    subgraph PT[Paytm · INR rail]
        PG[Payment Gateway: checkout, links]
        Pay[Payouts: bank / UPI]
        WH[Status webhooks / callbacks]
    end

    Comp -->|settlement instruction · INR| Pol
    Pol -->|approved| Pay
    Pol -->|collect domestic INR| PG
    Pay --> Bank[Recipient bank / UPI]
    PG --> WH
    Pay --> WH
    WH -->|checksum-verified| Pol
    I --> Supabase[(Supabase)]
```

### The ownership rule

**Intellact owns customer context and commerce outcomes. PayZoll owns cross-border intake, conversion, and compliance documents. Paytm owns the final INR movement.** The three systems do not share a database, browser session, or credentials. PayZoll sends a *settlement instruction*; Intellact's deterministic policy validates and approves it; only then is a Paytm call made. Every state change is confirmed by a checksum-verified Paytm webhook and appended to the audit ledger.

## Cross-border flow, end to end

```mermaid
sequenceDiagram
    participant C as Overseas client
    participant Z as PayZoll
    participant I as Intellact
    participant P as Paytm
    participant B as Recipient bank / UPI

    C->>Z: Pay invoice (USDC/USDT to address, or fiat to VBAN)
    Z->>Z: Confirm receipt, convert to INR, run KYC / compliance checks
    Z-->>I: Settlement instruction (amount, beneficiary, reference)
    I->>I: Policy check (limits, beneficiary, duplicate / idempotency)
    I->>P: Initiate INR payout (checksum-signed)
    P->>B: Credit bank account / UPI
    P-->>I: Webhook: success / failure / pending
    I->>I: Append audit event, update intelligence
    I-->>Z: Settlement status
    Z-->>C: Remittance documentation (FIRA) available for download
```

## Where Paytm plugs in

| Use case | Paytm component | Direction |
|---|---|---|
| Domestic INR checkout on landing pages | Payment Gateway (JS Checkout) | Collect |
| Customer payment-link outreach | Payment links | Collect |
| Settling converted funds to recipient | Payouts (bank / UPI) | Disburse |
| Payment state confirmation | Webhooks + transaction status API | Verify |
| Refunds | Refund API | Disburse |

All Paytm requests are signed with the merchant key (checksum). Webhook payloads are verified before any state changes.

## Preventing agent / system clashes

| Risk | Guardrail |
|---|---|
| Duplicate settlement | Idempotency key per PayZoll settlement instruction, used as Paytm order/payout reference. |
| Wrong execution order | Payzoll workflow canvas builds topological execution groups; downstream nodes wait for inbound edges. |
| Concurrent independent work | Only dependency-free nodes share a parallel group. |
| Unapproved money movement | Agents return `approval_required` / prepared outputs. Intellact policy + Paytm flow + audit ledger are the financial authority. |
| Hidden data coupling | No shared database or credentials between Intellact, PayZoll, and Paytm. |
| Duplicate agent identities | Commerce agents use a dedicated `paytm-*` / `payzoll-*` ID namespace. |

## Payzoll commerce agents

| Agent | Purpose | Output state |
|---|---|---|
| Payment Health Monitor | Analyze payment success, failure, and recovery context | `ready` |
| Cross-Border Invoice Creator | Build an invoice / order proposal (INR + source currency) | `approval_required` |
| Payment Link Launcher | Prepare customer Paytm payment-link outreach | `approval_required` |
| Payout Preparer | Validate beneficiary and prepare a Paytm INR payout | `approval_required` |
| Refund Operations | Validate a refund request and reason | `approval_required` |
| Settlement & FIRA Reconciler | Match PayZoll settlements, Paytm payouts, and remittance docs | `ready` |

These agents prepare governed outputs. They do **not** call Paytm, move funds, or contact customers autonomously.

## Local development

Run the two apps in separate terminals.

```powershell
# Terminal 1 — Intellact
cd C:\Users\HP\Desktop\Razorpay-AI-Builder-main
npm install
npm run dev
# http://localhost:3000
```

```powershell
# Terminal 2 — PayZoll / workflow canvas
cd C:\Users\HP\Desktop\FlowMon-main\FlowMon
npm install
npm run dev
# http://localhost:3001/app
```

The hand-off target can be overridden with `NEXT_PUBLIC_PAYZOLL_URL` (default `http://localhost:3001/app`).

Server-side only environment variables:

```env
# Paytm (Staging)
PAYTM_MID=
PAYTM_MERCHANT_KEY=
PAYTM_WEBSITE=WEBSTAGING
PAYTM_ENV=staging

# PayZoll
PAYZOLL_API_URL=
PAYZOLL_WEBHOOK_SECRET=
```

## Core Intellact capabilities

- Audience intelligence from research providers, synthesized into personas, pain points, opportunities, and cited sources.
- Campaign briefs, channel allocation, creative generation, landing-page creation, A/B testing, and performance intelligence.
- Public landing pages with lead capture, UTM attribution, page-view tracking, and Paytm Checkout.
- Commerce CRM for payment-risk visibility, customer-call prioritization, and revenue-recovery planning.
- Cross-border settlement visibility: PayZoll intake → INR conversion → Paytm payout, with remittance documents linked to each transaction.
- Deterministic policy checks and append-only audit events.
- A typed AI Operator that uses the same underlying services as the manual product surfaces.

## Code map

```text
src/
  app/(dashboard)/        Intellact product routes, including commerce/
  app/api/                checkout, commerce, webhooks (paytm, payzoll), research, operator APIs
  app/lp/[slug]/          public deployed landing pages
  components/             UI, CRM, analytics, operator, and landing-page surfaces
  lib/agent/              typed Operator runtime and tool registry
  lib/payments/           policy, Paytm client, checksum, payzoll settlement intake, catalog, audit
  lib/research/           provider registry, orchestration, analysis
  lib/services/           campaign, creative, landing, and analytics contracts
  lib/nav.ts              Intellact navigation and PayZoll hand-off
Docs/                     architecture, ecosystem boundary, runbook, and module docs
```

## Documentation

| Document | Contents |
|---|---|
| [Architecture](Docs/architecture.md) | System boundaries, data flow, and safety controls |
| [Ecosystem & orchestration](Docs/ecosystem.md) | Intellact ↔ PayZoll ↔ Paytm hand-off, agent contract, clash prevention |
| [Payments](Docs/payments.md) | Paytm integration and money-action policy |
| [Operator tools](Docs/operator-tools.md) | Typed tool catalog and execution loop |
| [Landing pages](Docs/landing-pages.md) | Deployment, testing, lead capture, and Checkout surfaces |
| [Runbook](Docs/runbook.md) | Local setup, two-app startup, verification, and deployment notes |

## Verification

```powershell
npm run typecheck
npm run build
```

Built with Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn, Motion, Recharts, Supabase, Azure AI Foundry, Paytm Payment Gateway (Staging), and PayZoll.
