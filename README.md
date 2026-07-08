# ae-sandbox

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

OS-isolated sandbox runtime for coding agents.

> Each agent digs its own contained space. Coding work happens in sandboxes, not on the host.

Sandbox spins up many sandboxed workspaces in parallel, runs *any* CLI-based coding agent inside them, persists run state, streams events, and gives the user a CLI to steer running agents and observe what they're doing. The host stays clean: no language toolchains polluting `~`, no half-installed deps, no risky agent commands escaping to the user's filesystem.

local-first and single-user, with `bwrap` (Linux) and `sandbox-exec` (macOS) as the sandbox primitives — no Docker, no daemon. 
Remote providers are a post-V1 implementation, not a rewrite.
