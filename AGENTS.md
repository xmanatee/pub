# Pub

Pub is a system for adaptive interfaces powered by AI agents: a web app, a CLI, relay infrastructure and an embedded live app.

- User workspaces and user-authored content belong to the user. Initialization and upgrades never silently overwrite local edits.
- The embedded live app is a starting point. Once materialized in a workspace it is user-owned source.
- Generated, vendored and primitive UI surfaces are read-only unless their owning workflow regenerates them.
- Live chat, canvas, tunnel and bridge each own their delivery path. Change delivery in the owning layer rather than routing around it.
- When public CLI or agent-facing behavior changes, update the shipped runtime guidance and release metadata in the same change.
- New creation, sharing, connection or deletion behavior keeps the product's privacy and cleanup invariants.

`cli/` and `packages/super-app/src/features/` have their own `AGENTS.md`. Frontend and testing details are in `docs/`.
