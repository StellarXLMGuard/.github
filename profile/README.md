<p align="center">
  <strong>Open-source payment links and escrowed invoices on Stellar.</strong>
</p>

<p align="center">
  PayLink helps merchants, freelancers, and communities create simple checkout links powered by Stellar assets and Soroban contracts.
</p>

<p align="center">
  <a href="https://github.com/paylinkx/paylink-contracts"><img src="https://img.shields.io/badge/Contracts-Rust-%23dea584?style=flat&logo=rust" /></a>
  <a href="https://github.com/paylinkx/paylink-api"><img src="https://img.shields.io/badge/Backend-NestJS-%23E0234E?style=flat&logo=nestjs" /></a>
  <a href="https://github.com/paylinkx/paylink-web"><img src="https://img.shields.io/badge/Frontend-Next.js-%23000000?style=flat&logo=next.js" /></a>
  <a href="https://github.com/paylinkx/paylink-docs"><img src="https://img.shields.io/badge/Docs-Markdown-%23000000?style=flat&logo=markdown" /></a>
</p>

---

## What is PayLink?

PayLink is an **open-source payment-link and invoice protocol** for Stellar, enabling:

- **Payment Links** — Create shareable checkout URLs for XLM or Stellar assets
- **Escrowed Invoices** — Hold funds in escrow until merchant confirms fulfillment
- **Invoice Lifecycle** — Track Created, Paid, Fulfilled, Refunded, Canceled, and Expired states
- **Webhooks** — Signed payment notifications for backend integration
- **Embeddable SDK** — Drop-in payment button for any website
- **Full Transparency** — Every invoice action recorded on-chain with event emissions

---

## Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [paylink-contracts](https://github.com/paylinkx/paylink-contracts) | Soroban invoice and escrow contracts | Rust, `soroban-sdk` |
| [paylink-api](https://github.com/paylinkx/paylink-api) | Invoice API, event indexer, database layer | NestJS, PostgreSQL |
| [paylink-web](https://github.com/paylinkx/paylink-web) | Merchant dashboard and checkout pages | Next.js, TypeScript, Tailwind |
| [paylink-docs](https://github.com/paylinkx/paylink-docs) | Documentation, issue trackers, ADRs | Markdown |

---

## Invoice Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid: pay_invoice()
    Created --> Canceled: cancel_invoice()
    Created --> Expired: expires_at passed
    Paid --> Fulfilled: mark_fulfilled()
    Paid --> Refunded: refund_invoice()
    Fulfilled --> [*]
    Refunded --> [*]
    Canceled --> [*]
    Expired --> [*]
```

---

## Architecture

```mermaid
graph TD
    Merchant((Merchant)) -->|Create Invoice| UI[Next.js Dashboard]
    Customer((Customer)) -->|Pay Invoice| Checkout[Checkout Page]

    subgraph Stellar Network
        UI -->|Invoke| Contracts[Invoice + Escrow Contracts]
        Checkout -->|Invoke| Contracts
        Contracts -->|Store| State[Invoice State]
        Contracts -->|Emit| Events[Invoice Events]
        SAC[Stellar Asset Contract] -->|Token| Contracts
    end

    subgraph Backend Services
        Indexer[Event Indexer] -->|Listen| Events
        Indexer -->|Store| DB[(PostgreSQL)]
        Webhooks[Webhook Service] -->|Notify| External[External Services]
    end

    subgraph API Layer
        DB -->|Serve| API[REST API]
        API -->|Data| UI
        API -->|Status| Checkout
    end
```

---

## Contributing

We welcome contributions! Each repo has its own `CONTRIBUTING.md`, but the general workflow is:

1. Pick an issue from the docs repo
2. Fork the relevant repo and create a feature branch
3. Submit a PR against `main`

All repos follow a shared [Code of Conduct](https://github.com/paylinkx/paylink-contracts/blob/main/CODE_OF_CONDUCT.md) and [Style Guide](https://github.com/paylinkx/paylink-contracts/blob/main/STYLE.md).

---

<p align="center">
  <sub>Built with ❤️ on Stellar</sub>
</p>
