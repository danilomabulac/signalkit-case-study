# Backend Overview

SignalKit's backend is a FastAPI service organized around notification infrastructure modules.

The backend handles application registration, API key authentication, subscriber management, template management, event triggering, notification rendering, and inbox access.

## Main Responsibilities

| Responsibility | Backend role |
| --- | --- |
| Applications | Register client applications and generate integration credentials |
| API key auth | Authenticate client-app operations using hashed API keys |
| Subscribers | Map client-app users to SignalKit subscribers through external user IDs |
| Templates | Store event-based notification templates per application |
| Events | Accept business events and render matching templates |
| Notifications | Store generated in-app notifications |
| Inbox | Expose list, unread count, mark-read, and read-all behavior |
| Ownership | Scope dashboard application access to the signed-in dashboard user |

## Module Shape

The private backend follows a modular FastAPI structure:

```text
app/
  core/
  modules/
    applications/
    subscribers/
    templates/
    events/
    inbox/
  providers/
```

The case study documents the module responsibilities, not the private implementation code.

## Design Goals

- keep the API easy for existing applications to integrate
- keep notification triggers event-based
- avoid exposing raw API keys after creation
- separate dashboard-user identity from client-app subscriber identity
- support simple polling-based inbox integration first
- leave room for workers and real-time delivery later
