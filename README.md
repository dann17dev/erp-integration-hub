# ERP Integration Hub

> Status: planning and initial development. No production integration is implemented yet.

## Overview
A portfolio project for reliable financial data exchange between ERP systems and external applications, with a future Protheus adapter.

## MVP scope
- Receive financial titles through a REST API.
- Validate amounts, identifiers and due dates.
- Persist transactions and prevent duplicate processing.
- Track processing status and failures.
- Provide automated tests and reproducible local setup.

## Planned architecture
Python and FastAPI, PostgreSQL and pytest. Start with a modular monolith; introduce queues only when justified. Domain rules remain independent of HTTP and persistence.

```mermaid
flowchart LR
  ERP[Simulated ERP] --> API[REST API]
  API --> UC[Application use cases]
  UC --> D[Domain rules]
  UC --> R[Repository adapter]
  R --> DB[(PostgreSQL)]
```

## Roadmap
- [x] Define scope and architecture
- [ ] Financial title domain model and tests
- [ ] Persistence and API
- [ ] Simulated external integration and idempotency
- [ ] Logging, Docker and CI

## Português
Plataforma de integração financeira entre ERPs e aplicações externas. Projeto de portfólio em desenvolvimento, com dados fictícios e foco em validação, rastreabilidade e arquitetura.

## Español
Plataforma de integración financiera entre sistemas ERP y aplicaciones externas. Proyecto de portafolio en desarrollo, con datos ficticios y enfoque en validación, trazabilidad y arquitectura.

## Security
Never commit credentials, customer data or proprietary ERP source code.
