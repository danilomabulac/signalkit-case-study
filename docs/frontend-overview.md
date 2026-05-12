# Frontend Overview

SignalKit's frontend is a Next.js dashboard for managing notification infrastructure.

The dashboard exists to make the backend usable: a user can create an application, receive integration configuration, manage templates, inspect subscribers, and review generated notifications.

## Dashboard Workflows

| Area | Purpose |
| --- | --- |
| Login and sync | Authenticate dashboard user and connect identity to SignalKit |
| Applications | Create and list applications owned by the dashboard user |
| Integration config | Show generated application ID, API key, and environment-style config once |
| Templates | Create, edit, list, and delete event-based notification templates |
| Subscribers | Inspect or upsert client-app users |
| Notifications | Inspect generated in-app notifications for debugging |
| Settings | Hold future account, integration, and delivery settings |

## UX Goals

- make the first integration flow clear
- warn users that raw API keys are shown only once
- explain the difference between dashboard users and subscribers
- keep template creation practical and form-driven
- make notification inspection useful for debugging client apps
- keep the dashboard product-generic, not tied to one example app

## First Polished Flow

```text
User signs in
  ->
Creates application
  ->
Receives API key and config
  ->
Creates event template
  ->
Triggers event from a client app
  ->
Inspects created notification
```

That flow is the core developer experience for the MVP.
