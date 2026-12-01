---
type: Decision
title: Keep each sketch self-contained
description: Each sketch carries its own LCG, setPixel, and serial line reader on purpose, as a self-contained teaching sketch; the plan is to bless canonical snippets, not to extract a shared library.
tags: [decision, sketches, house-style]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: maintenance
    resource: https://github.com/mikersays/agent-arduino/blob/main/MAINTENANCE.md
    title: MAINTENANCE.md (prioritized backlog)
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: claude-md
    resource: https://github.com/mikersays/agent-arduino/blob/main/CLAUDE.md
    title: CLAUDE.md (agent guide)
    last_modified: "2026-09-12T13:50:05-07:00"
---

# Decision

The duplicated helpers are deliberate. 15 sketches carry the same LCG, 11 a `setPixel`, and 9 a
serial line reader. Each sketch is a self-contained teaching sketch, so do not extract a shared
library retroactively.[^maintenance]

# Planned follow-up

The P3 backlog item adds `references/snippets.md` to the `unoq-sketch` skill, with the one
approved version of each helper, so that future sketches copy consistent code. Its acceptance
criteria: the skill reference exists, and the house-style section of `CLAUDE.md` points to
it.[^maintenance] The item is still open.

# Related

- The house style in `CLAUDE.md` asks for these same helpers: a deterministic LCG,
  bounds-checked `setPixel`, and a non-blocking line reader.[^claude-md] See
  [Add a sketch](/playbooks/add-a-sketch.md).

[^maintenance]: MAINTENANCE.md (prioritized backlog)
[^claude-md]: CLAUDE.md (agent guide)
