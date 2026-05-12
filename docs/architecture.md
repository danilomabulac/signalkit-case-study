# Architecture

SignalKit is split into a FastAPI backend and a Next.js dashboard.

The backend is the notification infrastructure service. The dashboard is the management interface for application owners.

## MVP Architecture

```text
Existing application
    |
    | event trigger with API key
    v
SignalKit FastAPI backend
    |
    | SQLAlchemy / Alembic
    v
PostgreSQL
    |
    v
Inbox API
    |
    v
Client app notification bell or inbox UI
```

## Dashboard Architecture

```text
Dashboard user
    |
    v
Next.js dashboard
    |
    | authenticated API calls
    v
SignalKit API
    |
    v
Applications, templates, subscribers, notifications
```

## Future Architecture

```text
SignalKit API
    |
    v
PostgreSQL
    |
    v
Queue / worker
    |
    v
Email, SMS, push, webhook, or real-time delivery
```

The MVP keeps delivery simple with in-app notifications and polling. Workers and real-time delivery should be added when reliability, retry behavior, and delivery volume require them.

## Integration Boundary

Client applications should think in business events, not raw notification messages.

Instead of designing around "send this message", SignalKit is designed around "this event happened". The service then looks up the template, renders content, stores the notification, and exposes it through inbox endpoints.
