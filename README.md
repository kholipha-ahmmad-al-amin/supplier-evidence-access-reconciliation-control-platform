# Supplier Evidence Access Reconciliation Control Platform

## The Problem

Supplier evidence access records can diverge across source registers, access logs, and evidence repositories. Without one controlled record for variance review, authority decisions, correction, and closure, organisations cannot demonstrate that discrepancies were resolved in a traceable manner.

## The Solution

This service governs reconciliation cases from registration through variance review, authority decision, correction, and assurance closure. Each transition is role-gated, state-ordered, audit-recorded, and atomically persisted.

## Live Demo and Tech Stack

Start the service and visit `http://localhost:64600/health` to confirm readiness. The stack uses Node.js 22, Express 5, ESM JavaScript, atomic JSON persistence, Vitest, and GitHub Actions.

| Layer | Implementation | Responsibility |
| --- | --- | --- |
| HTTP API | Express 5 | Reconciliation lifecycle routes and errors |
| Control domain | ESM JavaScript | Role gates, state progression, and audits |
| Persistence | Node file system | Temporary snapshot and atomic rename |
| Verification | Vitest and GitHub Actions | Tests and continuous integration |

## Local Setup and Run Instructions

```bash
git clone https://github.com/kholipha-ahmmad-al-amin/supplier-evidence-access-reconciliation-control-platform.git
cd supplier-evidence-access-reconciliation-control-platform
npm install
npm test
npm start
```

The service binds to `0.0.0.0:64600` for approved local area network use.

## System Documentation

### System Architecture Diagram
```mermaid
flowchart LR
  Analyst[Reconciliation Analyst] --> API[Express REST API]
  Reviewer[Variance Reviewer] --> API
  Authority[Reconciliation Authority] --> API
  Owner[Correction Owner] --> API
  Assurance --> API
  API --> Domain[ReconciliationControlService]
  Domain --> Store[AtomicJsonStore]
  Store --> File[(reconciliations.json)]
```

### Entity-Relationship Diagram
```mermaid
erDiagram
  RECONCILIATION_CASE ||--o{ AUDIT_EVENT : records
  RECONCILIATION_CASE { string id PK string supplier string sourceReference string varianceDescription string reconciliationPeriod string status }
  AUDIT_EVENT { string id PK string type string actorId string occurredAt }
```

### Data Flow Diagram
```mermaid
flowchart TD
  A[Reconciliation registration] --> B[Variance review]
  B --> C[Authority decision]
  C --> D[Correction confirmation]
  D --> E[Assurance closure]
  E --> F[Atomic case snapshot]
```

### Use Case Diagram
```mermaid
flowchart LR
  Analyst --> Register[Register reconciliation]
  Reviewer --> Review[Review variance]
  Authority --> Decide[Record decision]
  Owner --> Correct[Confirm correction]
  Assurance --> Close[Close reconciliation]
```

### Sequence Diagram
```mermaid
sequenceDiagram
  participant A as Analyst
  participant R as Reviewer
  participant U as Authority
  participant O as Owner
  participant Q as Assurance
  participant API as API
  participant Store as Atomic Store
  A->>API: Register variance
  R->>API: Review records
  U->>API: Record decision
  O->>API: Confirm correction
  Q->>API: Close case
  API->>Store: Persist audit snapshot
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
