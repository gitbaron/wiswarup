# 0001 · Build Vishwaroop fresh, don't fork World Monitor or God's Eye View

Status: proposed, waiting on Sharad
Date: 2026-12-09

## Context

Two existing projects overlap with Vishwaroop:

- **World Monitor** (`gitbaron/worldmonitor`, fork of koala73/worldmonitor, AGPL-3.0): news aggregation and analysis dashboard, very large TypeScript monorepo, heavy dependence on the upstream maintainer's servers by default. Has a Media Perspective feature close to Vishwaroop's core idea.
- **God's Eye View** (`gitbaron/gods-eye-view`, fork of Bilawal Sidhu's project, MIT): local-first cinematic Cesium globe with live sensor layers, Director Mode tours and a voice agent. Little news or analysis.

## Decision

Start a new codebase. Borrow ideas and public data lists from both, don't fork either.

## Why

- Vishwaroop's core loop (start from interests, widen gradually) isn't in either project. Forking means spending most of the effort removing things.
- World Monitor is AGPL, so a hosted fork must publish its source, and it's too big to bend into a different product. Its outbound calls to upstream infra would also have to be ripped out, which clashes with the local-first principle.
- God's Eye View is MIT and could be reused more freely, but its centre of gravity is real-time spectacle, not understanding.

## Consequences

- Slower first demo than forking.
- Free to choose a small, simple stack.
- If we later want a specific God's Eye View component (MIT), we can lift it with attribution. World Monitor ideas get reimplemented, not copied.
