# ADR 0001 — Modular monolith

Status: accepted for MVP.

Context: a single developer needs a testable financial integration platform without distributed infrastructure overhead.

Decision: separate domain, application, infrastructure and presentation in one deployable Python application. Domain must not depend on frameworks.

Consequences: simpler deployment and testing; independent scaling is deferred. Revisit when measured throughput or isolation requirements justify it.
