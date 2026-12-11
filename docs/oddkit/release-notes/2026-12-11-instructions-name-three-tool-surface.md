---
uri: klappy://docs/oddkit/release-notes/2026-12-11-instructions-name-three-tool-surface
title: "Release Notes — Instructions Name oddkit's Three-Tool Surface"
audience: docs
exposure: nav
tier: 3
voice: neutral
stability: semi_stable
tags: ["release-notes", "oddkit", "tool-surface", "s1", "migration"]
date: 2026-12-11
---

# Instructions Name oddkit's Three-Tool Surface

> Canon 0.46.0. Every instruction that told an agent to call an `oddkit_*` tool now names the call on oddkit's three-tool surface: `docs`, `execute {action}` and `telemetry {action}`.

## What changes for you

- **Starting a turn:** the clock is `oddkit execute{action:time}` (pass the prior `server_time` as `reference`, as before).
- **Searching, fetching, gating, validating:** `oddkit execute{action:search}`, `{action:get}`, `{action:gate}`, `{action:validate}` and so on take the same arguments the old tools took.
- **Telemetry:** `oddkit telemetry{action:public}` and `{action:policy}`.
- **Not sure what an action takes:** `docs {}` lists every capability; `docs {capability: "search"}` returns one schema.

## What doesn't change yet

The old names keep answering for one release: oddkit rewrites them to the new call and adds a one-line deprecation pointer to the response. Clients that only call listed tools (Claude.ai and most MCP hosts) will not see the old names once oddkit main is promoted, which is why the instructions move now.

## Before this ships

- klappy/oddkit#241 must land first: on oddkit main the clock has no route (`oddkit_time` is hidden and `execute` has no `time` action yet).
- Personal client instructions outside canon (for example Claude.ai preferences that say "Run oddkit_time") need the same edit by hand.
