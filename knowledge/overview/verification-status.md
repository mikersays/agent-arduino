---
type: Reference
title: Verification status
description: What has and has not been checked on hardware - all 30 sketches compiled with arduino:zephyr core 0.56.0, but serial input, most visual behavior, the I2C bus, and the app bridge still need a hardware check.
tags: [verification, hardware, backlog]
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
  - id: sketch-skill
    resource: https://github.com/mikersays/agent-arduino/blob/main/.claude/skills/unoq-sketch/SKILL.md
    title: unoq-sketch SKILL.md
    last_modified: "2026-07-07T00:41:42Z"
---

# What is verified

- The suite was compiled on the original board with `arduino:zephyr` core 0.56.0. The README calls
  this historical compile evidence, not a hardware test of every sketch.[^readme]
- GitHub Pages serves `main` `/docs` at https://mikersays.github.io/agent-arduino/. This was
  confirmed through the GitHub API on 2026-09-12.[^maintenance]
- Only `matrix-light-show` and `matrix-marquee` have run on the matrix.[^maintenance]

# What still needs a hardware check

These are open items in `MAINTENANCE.md`:[^maintenance]

| Priority | Item |
|---|---|
| P1 | Confirm the I2C bus. `i2c-scanner` uses `Wire`; current Arduino documentation assigns Qwiic to `Wire1`. Do not claim that it scans both buses. |
| P1 | Confirm that typed serial input reaches `Serial.read()` through the bridge monitor, for the 9 application sketches. Test with `matrix-marquee`. |
| P1 | Add a one-command compile sweep (`./flash --sweep`), 32 compiles: 30 sketches plus 2 skill examples. |
| P2 | Generate the catalog from sketch headers instead of syncing it by hand; try a CI compile check. |
| P3 | Confirm LED3/LED4 polarity. `rgb-status-cycle` and `zephyr-threads-demo` assume active-low. |
| P3 | Run the `led-toggle` app-bridge example once (`arduino-app-cli app start`). |

# Known stale text in the repository

The `unoq-sketch` skill still says the repository holds 21 compile-verified sketches at
`/home/arduino/agent-arduino/`.[^sketch-skill] The README lists 30 root sketches.[^readme]

[^readme]: README.md
[^maintenance]: MAINTENANCE.md (prioritized backlog)
[^sketch-skill]: unoq-sketch SKILL.md
