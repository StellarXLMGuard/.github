# Security Policy

## Reporting a Vulnerability

Report security vulnerabilities to the repository maintainers directly. Do not open public issues.

## Scope

- paylink-contracts: Soroban smart contract security
- paylink-api: API, authentication, webhook signing
- paylink-web: Client-side wallet interactions
- paylink-sdk: SDK security

## Non-Custodial Architecture

PayLink is non-custodial. The contract manages on-chain invoice state and escrow. The API never holds private keys. All transactions require explicit wallet authorization.
