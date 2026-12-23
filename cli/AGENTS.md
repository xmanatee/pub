# CLI

The CLI owns local setup, validation, daemon lifecycle, bridge coordination and tunnel startup.

- The published CLI runs standalone. Do not assume a development checkout exists at runtime.
- Commands reach the daemon through the runtime abstractions, not its internals.
- Provider selection and runtime capability detection are configuration-driven.
