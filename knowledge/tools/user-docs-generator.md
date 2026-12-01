---
type: CLI Tool
title: User-docs generator
description: tools/build-user-docs.py, which builds the 30 per-sketch README.md files and docs/sketches.html from tools/sketch-guides.json, and its --check mode.
resource: https://github.com/mikersays/agent-arduino/blob/main/tools/build-user-docs.py
tags: [docs, generator, github-pages]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: generator
    resource: https://github.com/mikersays/agent-arduino/blob/main/tools/build-user-docs.py
    title: tools/build-user-docs.py
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: guides
    resource: https://github.com/mikersays/agent-arduino/blob/main/tools/sketch-guides.json
    title: tools/sketch-guides.json
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
---

# Run it

```bash
python3 tools/build-user-docs.py           # write the generated files
python3 tools/build-user-docs.py --check   # report stale files; write nothing
```

The script has no dependencies.[^generator] With `--check`, it lists stale files and exits 1;
otherwise it exits 0.[^generator]

# Input

`tools/sketch-guides.json` is a list of 30 entries, one per root sketch. Each entry has the keys
`id`, `level`, `expected`, `try_it`, `hardware`, `commands`, and `notes`.[^guides] Edit this file
when a sketch's behavior, wiring, or controls change.[^readme]

The script stops with an error unless the guide IDs match every root sketch
(`<name>/<name>.ino`) exactly once.[^generator]

# Output

- `<name>/README.md` for each sketch. Each file starts with a comment that says not to edit it
  by hand.[^generator]
- `docs/sketches.html`, the instructions page for all sketches.[^generator]

The script adds `Arduino_RouterBridge` to each sketch's library list, plus `ArduinoGraphics` when
the sketch source mentions it.[^generator] Sketches with `commands` get a "Send commands" section
that says serial input still needs end-to-end verification.[^generator]

# What it does not cover

The catalog in `docs/index.html` still uses a hand-kept `SKETCHES` array, and
`docs/getting-started.html` is edited by hand.[^readme] See
[Add a sketch](/playbooks/add-a-sketch.md).

[^generator]: tools/build-user-docs.py
[^guides]: tools/sketch-guides.json
[^readme]: README.md
