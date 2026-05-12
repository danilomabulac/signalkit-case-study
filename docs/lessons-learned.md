# Lessons Learned

SignalKit is useful as both a product idea and an infrastructure design exercise. It shows how reusable platform features can be extracted from repeated needs across applications.

## Event-Based Design Is More Flexible

Applications think in events:

- order completed
- invoice overdue
- task assigned
- follow-up due
- document expiring

Designing around events makes SignalKit more reusable than an endpoint that only sends one hardcoded message shape.

## Start With In-App Notifications

Email, SMS, push, and real-time delivery are valuable, but they add operational complexity.

In-app notifications are a strong MVP starting point because they validate:

- applications
- subscribers
- templates
- event triggers
- rendered notifications
- inbox state

Those concepts remain useful even after more channels are added.

## Identity Boundaries Matter

The dashboard user, client application, and subscriber are different concepts.

Keeping them separate prevents a common platform mistake: confusing the person who configures notifications with the end user who receives them.

## API Keys Need Care

API keys are developer-facing credentials. The product needs clear behavior:

- show raw keys only once
- hash keys at rest
- make generated config easy to copy
- explain where keys belong in a client application
- avoid exposing keys in screenshots, demos, or browser-only state

## Product-Generic Beats Example-Specific

SignalKit can use example apps to explain integration, but the product should stay generic. It should not become tied to one client system.

## Future Improvements

- add delivery workers and retries
- add email delivery
- add notification preferences
- add real-time inbox updates
- add reusable frontend notification components
- add usage analytics
- add clearer integration quickstart docs
- add automated tests around ownership and API-key scoping
