# Product Overview

SignalKit is a lightweight notification infrastructure service for existing applications.

The product is inspired by platforms like Novu, but the MVP is intentionally smaller: register an application, create subscribers, define templates, trigger events, store in-app notifications, and expose inbox endpoints.

## Problem

Applications often need notifications, but rebuilding notification logic per app creates repeated work.

Common notification events:

- application status changed
- payment received
- invoice overdue
- document expiring
- task assigned
- appointment confirmed
- order completed
- follow-up due

Common repeated infrastructure:

- notification tables
- read/unread state
- templates
- subscriber mapping
- inbox APIs
- delivery logs
- retry logic
- email or push integrations

SignalKit centralizes that foundation so client applications can focus on their own business workflows.

## MVP Scope

The MVP supports:

- client application registration
- API key generation and hashed storage
- subscriber registration and upsert
- notification template management
- event trigger endpoint
- template rendering
- in-app notification storage
- inbox listing
- unread count
- mark-read and read-all actions
- dashboard application ownership

## Future Direction

Future features can include:

- background workers
- email delivery
- SMS or push delivery
- notification preferences
- retry and delivery logs
- real-time inbox updates
- reusable React notification components
- usage analytics
- billing and team workspaces

The product should grow from a reliable in-app notification core instead of jumping straight into every delivery channel.
