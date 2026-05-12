# Deployment

SignalKit can be deployed as a FastAPI backend with a separate Next.js dashboard.

This public case study describes the deployment direction without publishing production URLs, credentials, database connection strings, provider project IDs, or private infrastructure details.

## Backend Deployment

The backend deployment should support:

- FastAPI application hosting
- PostgreSQL connection
- Alembic migration workflow
- environment-based configuration
- API key hashing secret or signing configuration
- CORS configuration for dashboard and client apps
- operational logging

## Dashboard Deployment

The dashboard deployment should support:

- Next.js App Router
- environment-driven backend API base URL
- Clerk or equivalent dashboard authentication
- secure handling of generated API keys
- clear separation between public browser config and server-only secrets

## Local Development

The local development model can run:

```text
FastAPI backend
PostgreSQL database
Next.js dashboard
```

The public repo should avoid documenting real local secrets or private database URLs.

## Future Operations

As SignalKit grows, deployment may need:

- Redis
- background workers
- scheduled jobs
- email provider credentials
- delivery retry queues
- monitoring and delivery logs
- rate limiting
- usage and billing infrastructure

Those should be added when the MVP notification core proves useful.
