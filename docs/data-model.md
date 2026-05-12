# Data Model

SignalKit's data model is centered on client applications, subscribers, templates, events, and notifications.

This document describes the model conceptually. It does not include private migrations, credentials, production data, or raw API keys.

## Core Entities

| Entity | Purpose |
| --- | --- |
| Application | A client app that integrates with SignalKit |
| API key | Secret credential used by a client app, stored as a hash |
| Subscriber | A user from a client app, identified by that app's external user ID |
| Template | Event-based message definition for a channel |
| Event trigger | Request from a client app saying a business event happened |
| Notification | Rendered message stored for a subscriber |
| Inbox | Read model for listing and marking notifications |

## Identity Separation

SignalKit has two important identities:

| Identity | Meaning |
| --- | --- |
| Dashboard user | Person who owns and manages applications in SignalKit |
| Subscriber | End user from a client application who receives notifications |

These should not be confused. A dashboard user can own one or more applications. Each application can have many subscribers.

## Ownership Model

Applications should be scoped to the dashboard user's external identity. This prevents a dashboard from listing all registered applications globally.

Templates, subscribers, events, and notifications are scoped through the client application context.

## Data Integrity Concerns

- API keys should be hashed at rest.
- Raw API keys should only be shown once.
- Event names should match active templates.
- Subscriber lookup should use external user IDs from the client app.
- Notification read state should be scoped to the correct application and subscriber.
