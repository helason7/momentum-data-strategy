# Integration Flow (Segment → PostHog → Customer.io)

## Architecture
```
Frontend (Web/App)
↓
Segment (CDP)
├──→ PostHog (Behavioral Analytics)
└──→ Customer.io (Lifecycle Messaging)
```

## Data Routing Rules
- **Segment** collects all tracking data from frontend.
- **PostHog** receives all events for analytics and funnels.
- **Customer.io** receives user traits and lifecycle triggers only.
- **PII Restriction:** Only `email` and `country` go to Customer.io.

## Instrumentation Notes
- Use Segment SDK for all tracking (`analytics.track()`, `analytics.identify()`).
- Configure destinations in Segment workspace:
  - Destination 1: PostHog (analytics)
  - Destination 2: Customer.io (marketing)
- Ensure consistent user_id mapping across systems.
