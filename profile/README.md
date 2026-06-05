<p align="center">
  <img src="https://raw.githubusercontent.com/StellarXLMGuard/.github/main/profile/banner.svg" alt="StellarGuard" width="600" />
</p>

<p align="center">
  <strong>Trustless treasury management for teams, DAOs, and community organizations — built on Stellar Soroban.</strong>
</p>

<p align="center">
  <a href="https://github.com/StellarXLMGuard/stellarguard-smartcontract"><img src="https://img.shields.io/badge/Contracts-Rust-%23dea584?style=flat&logo=rust" /></a>
  <a href="https://github.com/StellarXLMGuard/stellarguard-backend"><img src="https://img.shields.io/badge/Backend-NestJS-%23E0234E?style=flat&logo=nestjs" /></a>
  <a href="https://github.com/StellarXLMGuard/stellarguard-frontend"><img src="https://img.shields.io/badge/Frontend-Next.js-%23000000?style=flat&logo=next.js" /></a>
  <a href="https://github.com/StellarXLMGuard/stellarguard-docs"><img src="https://img.shields.io/badge/Docs-Markdown-%23000000?style=flat&logo=markdown" /></a>
</p>

---

## What is StellarGuard?

StellarGuard is a **sovereign, on-chain treasury management protocol** enabling:

- **Multi-Sig Fund Management** — Configurable approval thresholds (e.g., 3-of-5 signers)
- **DAO Governance** — Proposals, voting, and on-chain policy changes
- **Token Vesting** — Time-based token lock schedules
- **Role-Based Access** — Owner, Admin, Member, and Viewer tiers
- **Full Transparency** — Every action recorded on-chain with event emissions

---

## Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [stellarguard-smartcontract](https://github.com/StellarXLMGuard/stellarguard-smartcontract) | Soroban smart contracts — treasury, governance, vault, ACL | Rust, `soroban-sdk` |
| [stellarguard-backend](https://github.com/StellarXLMGuard/stellarguard-backend) | API server, event indexer, database layer | NestJS, PostgreSQL |
| [stellarguard-frontend](https://github.com/StellarXLMGuard/stellarguard-frontend) | Next.js dashboard with Freighter wallet | Next.js, TypeScript, Tailwind |
| [stellarguard-docs](https://github.com/StellarXLMGuard/stellarguard-docs) | Documentation, issue trackers, ADRs | Markdown |

---

## Architecture

```mermaid
graph TD
    User((Team Member)) -->|Connect Wallet| UI[Next.js Dashboard]
    UI -->|Invoke| Treasury[Treasury Contract]
    UI -->|Invoke| Governance[Governance Contract]

    subgraph Stellar Network
        Treasury -->|Store| Funds[On-Chain Balances]
        Treasury -->|Emit| TxEvents[Transaction Events]
        Governance -->|Store| Proposals[Proposal State]
        Governance -->|Emit| VoteEvents[Vote Events]
        ACL[Access Control] -->|Guard| Treasury
        ACL -->|Guard| Governance
        Vault[Token Vault] -->|Lock| Vesting[Vesting Schedules]
    end

    subgraph Backend Services
        Indexer[Event Indexer] -->|Listen| TxEvents
        Indexer -->|Listen| VoteEvents
        Indexer -->|Store| DB[(PostgreSQL)]
    end

    subgraph API Layer
        DB -->|Serve| API[REST API]
        API -->|Analytics| UI
    end
```

---

## Contributing

We welcome contributions! Each repo has its own `CONTRIBUTING.md`, but the general workflow is:

1. Pick an issue from the docs repo
2. Fork the relevant repo and create a feature branch
3. Submit a PR against `main`

All repos follow a shared [Code of Conduct](https://github.com/StellarXLMGuard/stellarguard-smartcontract/blob/main/CODE_OF_CONDUCT.md) and [Style Guide](https://github.com/StellarXLMGuard/stellarguard-smartcontract/blob/main/STYLE.md).

---

<p align="center">
  <sub>Built with ❤️ on Stellar</sub>
</p>
