# SignalKit Case Study

SignalKit is a private notification infrastructure service for existing applications. It lets client apps register, create subscribers, define event-based templates, trigger notifications through an API, and expose in-app notifications through inbox endpoints.

This public repository is an engineering case study. It documents the product thinking, backend architecture, dashboard workflow, API model, data ownership, deployment direction, and engineering tradeoffs without publishing private source code, secrets, real API keys, private URLs, or sensitive implementation details.

## What This Case Study Shows

- How I designed a reusable notification service instead of embedding notification logic in every app
- Why the product is event-based rather than only message-based
- How client applications, subscribers, templates, events, and inbox notifications fit together
- How API key authentication and hashed key storage support client-app integration
- How dashboard users own applications while client-app subscribers remain separate identities
- How a FastAPI backend and Next.js dashboard work together
- How the MVP can grow into workers, email delivery, real-time updates, preferences, and analytics

## Tech Stack

| Area | Technology |
| --- | --- |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM/migrations | SQLAlchemy, Alembic |
| Validation | Pydantic |
| Template rendering | Jinja2 |
| Dashboard | Next.js App Router, React, TypeScript |
| Styling | Tailwind CSS |
| Auth | Clerk for dashboard identity |
| Future delivery | Redis, Celery, email provider, SSE/WebSockets |

## Repository Guide

| Path | Purpose |
| --- | --- |
| [docs/product-overview.md](docs/product-overview.md) | Product problem, MVP scope, and future direction |
| [docs/backend-overview.md](docs/backend-overview.md) | Backend modules and responsibilities |
| [docs/frontend-overview.md](docs/frontend-overview.md) | Dashboard workflows and UX goals |
| [docs/architecture.md](docs/architecture.md) | System architecture and integration boundaries |
| [docs/api-overview.md](docs/api-overview.md) | Public-safe API capability overview |
| [docs/data-model.md](docs/data-model.md) | Application, subscriber, template, event, and inbox concepts |
| [docs/auth-and-ownership.md](docs/auth-and-ownership.md) | Dashboard ownership, API keys, and subscriber identity |
| [docs/integration-model.md](docs/integration-model.md) | How existing apps integrate with SignalKit |
| [docs/deployment.md](docs/deployment.md) | Deployment and operational direction |
| [docs/security-and-public-safety.md](docs/security-and-public-safety.md) | What is safe to publish and what stays private |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Practical engineering lessons and tradeoffs |
| [diagrams/README.md](diagrams/README.md) | Planned public-safe diagrams |
| [screenshots/README.md](screenshots/README.md) | Planned sanitized screenshots |
| [demo/demo-video-link.md](demo/demo-video-link.md) | Planned public demo outline |

## Product Context

Most applications eventually need notifications: task assigned, invoice overdue, order completed, payment received, document expiring, appointment confirmed, follow-up due, comment added, or status changed.

Without shared infrastructure, every app tends to rebuild the same pieces: notification tables, templates, read/unread state, inbox endpoints, delivery logs, retry logic, and eventually email or real-time delivery.

SignalKit explores a reusable notification layer that existing applications can call through events. The MVP focuses on in-app notifications first because that proves the core model before adding email, SMS, push, workers, preferences, and analytics.

## Public Boundary

This repo does not include private source code, real API keys, database credentials, environment files, production URLs, private repo links, real subscriber data, or sensitive client-app integration values.
