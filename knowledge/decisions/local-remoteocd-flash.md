---
type: Decision
title: Flash locally with remoteocd
description: Agents on the board flash sketches with the local, passwordless remoteocd pipeline instead of arduino-cli network upload, because network upload prompts for an SSH password and fails in non-interactive sessions.
tags: [decision, flash, remoteocd]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: claude-md
    resource: https://github.com/mikersays/agent-arduino/blob/main/CLAUDE.md
    title: CLAUDE.md (agent guide)
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: flash
    resource: https://github.com/mikersays/agent-arduino/blob/main/flash
    title: flash (CLI source)
    last_modified: "2026-07-07T01:08:03Z"
  - id: sketch-skill
    resource: https://github.com/mikersays/agent-arduino/blob/main/.claude/skills/unoq-sketch/SKILL.md
    title: unoq-sketch SKILL.md
    last_modified: "2026-07-07T00:41:42Z"
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
---

# Decision

An agent that runs on the UNO Q flashes sketches locally: it compiles with an explicit
`--build-path`, then runs `remoteocd upload` with the Zephyr firmware and the sketch binary. It
does not use `arduino-cli upload -p <ip>`.[^claude-md] The `./flash` CLI hard-codes this pipeline
and its source says not to substitute another.[^flash]

# Why

- `arduino-cli upload -p <ip>` prompts for the board's SSH password, so it fails in
  non-interactive sessions.[^claude-md]
- The `remoteocd` route needs no password. Its first argument is the Zephyr firmware, which is
  rewritten only when it changed; the second is the sketch binary.[^sketch-skill]

# Consequences

- Network upload stays the documented route from another machine, or when you know the board
  password (`-F password=<pw>`).[^sketch-skill]
- For people without AI tools, the README now leads with Arduino IDE 2 over USB. It notes that
  older agent notes describe the original board's network and local workflow.[^readme]
- Flashing replaces whatever sketch is running.[^claude-md]

See [The ./flash CLI](/tools/flash-cli.md).

[^claude-md]: CLAUDE.md (agent guide)
[^flash]: flash (CLI source)
[^sketch-skill]: unoq-sketch SKILL.md
[^readme]: README.md
