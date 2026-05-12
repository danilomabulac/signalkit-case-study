# Auth And Ownership

SignalKit separates dashboard identity from client-application subscriber identity.

This separation is central to the product model.

## Dashboard Identity

Dashboard users sign in to manage their SignalKit applications.

Dashboard-scoped responsibilities:

- create applications
- list owned applications
- view integration config
- manage templates
- inspect subscribers and notifications for their apps

Application ownership should be tied to the signed-in dashboard user's stable external ID.

## Client Application API Keys

Client applications use API keys for server-to-server integration.

API key practices:

- generate the key during application creation
- show the raw key only once
- store only a hash server-side
- require the key for app-scoped operations
- tell users to keep the key server-side in their own application

## Subscriber Identity

Subscribers are users from the client application.

The subscriber external ID should come from the client app's own identity system, such as a database user ID, Clerk user ID, Supabase Auth user ID, or another stable app user identifier.

This keeps SignalKit product-generic. SignalKit should not assume every client application uses the same auth provider.

## Important Boundary

A dashboard user is not automatically the same thing as a subscriber.

Example:

```text
Dashboard user:
  owns and configures an application in SignalKit

Subscriber:
  receives notifications inside that client application
```

Keeping this boundary clear avoids confusing admin ownership with recipient identity.
