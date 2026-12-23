# Feature Modules

A feature is a self-contained slice of the live app; adding one follows its neighbours and is additive.

- Feature-specific UI, server access, browser-only integrations, credentials and daemon-routed commands stay inside the feature.
- Do not import across sibling features. Promote behavior to a shared layer only when a second feature needs it.
- User credentials go through the app's configuration flow, never process environment.
- Expose a feature through the existing routing and navigation; add no central plumbing for it.
