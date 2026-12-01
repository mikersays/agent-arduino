---
type: Decision
title: Make the sketches usable without AI tools
description: Since 2026-09-12 the repository serves beginners with free Arduino tools - a getting-started page and per-sketch guides generated from one JSON file - and keeps the agent skills optional.
tags: [decision, docs, github-pages, beginners]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: maintenance
    resource: https://github.com/mikersays/agent-arduino/blob/main/MAINTENANCE.md
    title: MAINTENANCE.md (prioritized backlog)
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: commit-document
    resource: https://github.com/mikersays/agent-arduino/commit/14ae027
    title: "Commit 14ae027: Document every UNO Q sketch for users without AI tools"
  - id: commit-publish
    resource: https://github.com/mikersays/agent-arduino/commit/4442856
    title: "Commit 4442856: Publish beginner setup and per-sketch guides on GitHub Pages"
---

# Decision

The repository's first audience is a person with an UNO Q and free Arduino tools. That person
needs no AI subscription, API key, coding assistant, or GitHub account. Beginners start with the
Arduino IDE; terminal users use `./flash`. The agent skills stay available as an
option.[^readme]

The work landed on 2026-09-12 in two commits: one documented every sketch for users without AI
tools,[^commit-document] and one published the beginner setup and per-sketch guides on GitHub
Pages.[^commit-publish] The P1 backlog item "Make standalone sketches accessible without AI" is
marked done.[^maintenance]

# How it is built

- `docs/getting-started.html` covers shared setup: the IDE path, the on-board terminal path,
  serial commands, a first code change, wiring, and troubleshooting.[^readme]
- `tools/sketch-guides.json` is the single source for per-sketch guidance.
  `tools/build-user-docs.py` generates the 30 sketch READMEs and `docs/sketches.html` from it. See
  [User-docs generator](/tools/user-docs-generator.md).[^readme]
- `docs/examples.html` explains the three extra teaching examples: `blink`, `matrix-heart`, and
  the `led-toggle` app-bridge example.[^readme]

# Honesty rule

The user docs say plainly what has been checked. They call the core 0.56.0 compile historical
evidence, not a hardware test, and say that typed serial input and most visual behavior still
need hardware verification.[^readme] See
[Verification status](/overview/verification-status.md).

[^readme]: README.md
[^maintenance]: MAINTENANCE.md (prioritized backlog)
[^commit-document]: Commit 14ae027: Document every UNO Q sketch for users without AI tools
[^commit-publish]: Commit 4442856: Publish beginner setup and per-sketch guides on GitHub Pages
