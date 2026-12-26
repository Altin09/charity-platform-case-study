# Charity Platform — Engineering Case Study

A technical overview of my work as a volunteer full-stack developer and technical advisor for **[Abi Charity](https://abicharity.no)**, a Norwegian charitable organisation (2026 – present).

## Context

The organisation needed a reliable digital platform for collecting donations and supporting its daily administrative and accounting operations. Beyond a public-facing donation site, staff and board members needed internal tools for donor management, payment reconciliation, automated receipts, and tax deduction reporting.

## High-Level Architecture

```mermaid
flowchart LR
    U[Donors & Visitors] --> FE[Next.js Public & Admin UI]
    S[Board & Staff] --> FE
    FE --> RP[Caddy Reverse Proxy / TLS]
    RP --> API[ASP.NET Core API<br/>RBAC · Rate Limiting]
    API --> DB[(PostgreSQL)]
    API --> AL[Hash-Chained Audit Log]
    API <--> VP[Vipps Payment Integration]
```

The solution separates presentation, business logic, and persistence, running on a self-managed Linux server with dedicated database infrastructure.

## Key Engineering Contributions

- **Payments & Accounting Workflows:** Built an administration and accounting system in daily use featuring a donor registry, **Vipps** payment integration, automated receipts, payment reconciliation, and tax deduction reporting.
- **Security & Access Control:** Secured **49 API endpoints** with role-based access control (RBAC), introduced rate limiting, and implemented encryption key rotation.
- **Verifiable Audit Trail:** Implemented a **hash-chained audit log** so financial transactions remain tamper-evident and verifiable.
- **System Isolation & Migration:** Migrated a shared backend into two independent systems with dedicated databases on a dedicated Linux server, verifying data integrity throughout the transition.
- **Stakeholder Collaboration:** Work directly with the organisation's board to translate operational and accounting requirements into maintainable technical solutions.

## Technology Stack

- **Frontend:** Next.js, React, TypeScript
- **Backend:** ASP.NET Core, C#, Entity Framework, REST APIs
- **Database & Infrastructure:** PostgreSQL, Linux, Caddy
- **Testing & Verification:** Automated unit/integration tests and pre-deployment migration checks

## Engineering Priorities

| Priority | Why it matters |
| --- | --- |
| **Reliable payment processing** | Donation and reconciliation records must be accurate, idempotent, and traceable. |
| **Security & access control** | Administrative and financial endpoints must enforce strict role boundaries. |
| **Auditability & data integrity** | Financial records require tamper-evident logging and verified migrations. |
| **Maintainability** | New features and operational fixes must not break existing accounting workflows. |
| **Usability** | Non-technical staff and board members need clear, dependable daily tools. |

## What This Project Demonstrates

- Delivering and operating full-stack software for a real organisation with live users and financial workflows.
- Working directly with non-technical stakeholders rather than fixed classroom specifications.
- Owning the full software lifecycle: requirements, architecture, security, testing, migration, deployment, and operations.

## Scope & Confidentiality

The live website is public at [abicharity.no](https://abicharity.no). Production source code, user data, internal configuration, infrastructure details, and financial figures are intentionally omitted from this case study.
