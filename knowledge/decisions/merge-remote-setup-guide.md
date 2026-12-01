---
type: Decision
title: Merge the remote setup guide into this repository
description: On 2026-09-27 the separate uno-q-setup repository was merged as a git subtree into docs/remote-setup/, and its repo scaffolding (CLAUDE.md, README.md, .nojekyll) was dropped from the published tree.
tags: [decision, docs, github-pages, history]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: subtree-merge
    resource: https://github.com/mikersays/agent-arduino/commit/0cc61eada1243bf9db3991f9432276025d959065
    title: "Commit 0cc61ea: Merge uno-q-setup (1b4fb6f) into docs/remote-setup"
  - id: drop-scaffolding
    resource: https://github.com/mikersays/agent-arduino/commit/239b74e9e62666507f1f30f4aa909a0d49c69f57
    title: "Commit 239b74e: Drop uno-q-setup repo scaffolding from the published tree"
  - id: pr-1
    resource: https://github.com/mikersays/agent-arduino/pull/1
    title: "Pull request #1 (mikersays/consolidate)"
  - id: remote-setup
    resource: https://github.com/mikersays/agent-arduino/blob/main/docs/remote-setup/index.html
    title: docs/remote-setup/index.html
    last_modified: "2026-09-27T14:29:46-07:00"
---

# Decision

The "Arduino Uno Q — Full Setup Guide" used to live in its own `uno-q-setup` repository. On
2026-09-27 it was merged into this repository at `docs/remote-setup/` as a git subtree
(`git-subtree-split: 1b4fb6f`).[^subtree-merge] A follow-up commit deleted
`docs/remote-setup/.nojekyll`, `docs/remote-setup/CLAUDE.md`, and `docs/remote-setup/README.md`,
so that only the page is published.[^drop-scaffolding] Both changes came in through pull request
#1 from the `consolidate` branch.[^pr-1]

# What the guide covers

The page walks through: setting up the board with App Lab, rebooting to finish the update, SSH
from anywhere with Tailscale, installing Claude Code with a `cc` alias, going public with a
Cloudflare Tunnel, and how the parts connect.[^remote-setup]

# Consequences

- The guide is served by the same GitHub Pages site, under `docs/remote-setup/`.
- The repository's git history now includes the guide's commits from 2026-06-25, before this
  repository's own initial commit on 2026-06-28.

[^subtree-merge]: Commit 0cc61ea: Merge uno-q-setup (1b4fb6f) into docs/remote-setup
[^drop-scaffolding]: Commit 239b74e: Drop uno-q-setup repo scaffolding from the published tree
[^pr-1]: Pull request #1 (mikersays/consolidate)
[^remote-setup]: docs/remote-setup/index.html
