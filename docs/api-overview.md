# API Overview

SignalKit exposes API capabilities for application registration, subscriber management, template management, event triggering, and inbox access.

This document intentionally stays at a public-safe capability level. It does not publish real API keys, real client-app values, private environment values, or full private implementation details.

## Capability Map

| Area | Representative capabilities |
| --- | --- |
| Applications | Register application, list owned applications, fetch application details |
| Subscribers | Create subscriber, upsert subscriber, look up subscriber by external user ID |
| Templates | Create, list, update, delete, and activate event templates |
| Events | Trigger event, render matching template, create notification |
| Inbox | List notifications, unread count, mark one read, mark all read |

## API Access Styles

SignalKit uses different access styles for different responsibilities.

| Access style | Purpose |
| --- | --- |
| Dashboard user scope | Application creation and listing should be scoped to the signed-in dashboard user |
| API key | Client-app operations such as templates, subscribers, and event triggers |
| Application and subscriber headers | Inbox endpoints for a specific client application user |

## Event Trigger Flow

```text
Client application detects business event
    |
    v
Client application calls SignalKit event trigger endpoint
    |
    v
SignalKit validates application credentials
    |
    v
SignalKit finds or resolves subscriber
    |
    v
SignalKit finds matching active template
    |
    v
SignalKit renders title/body using event payload
    |
    v
SignalKit stores notification
    |
    v
Client application reads notifications through inbox API
```

## Contract Notes

- API keys are shown once and should be stored securely by the client application.
- Templates are tied to event names and channels.
- Subscriber identity should come from the client application's own user identifier.
- Inbox access should use application and subscriber context.
- Dashboard application lists must not be globally public.
