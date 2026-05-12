# Integration Model

SignalKit is designed for existing applications that need notification infrastructure.

The ideal integration should be simple enough that a developer can create an application, copy the generated configuration, create a template, trigger an event, and read notifications from an inbox endpoint.

## Integration Flow

```text
Developer signs in to SignalKit
    |
    v
Creates client application
    |
    v
Receives application ID and API key
    |
    v
Creates event templates
    |
    v
Client app triggers business events
    |
    v
SignalKit creates notifications
    |
    v
Client app displays inbox or notification bell
```

## Client Application Responsibilities

The integrating application should:

- store API keys securely
- trigger events from trusted backend code
- provide stable external user IDs for subscribers
- send event payloads that match template variables
- display inbox notifications in its own UI

## SignalKit Responsibilities

SignalKit should:

- authenticate the application
- find or create subscribers when supported
- match events to templates
- render notification content
- store notification records
- expose inbox state
- keep ownership and subscriber scoping clear

## Example App Categories

SignalKit can support many application types:

- job hunting tools
- water refilling operations systems
- invoice systems
- clinic systems
- HR systems
- CRM systems
- document expiry systems
- internal admin dashboards

The case study should keep SignalKit product-generic, using example apps only to explain integration patterns.
