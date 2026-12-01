---
type: Playbook
title: Add a sketch
description: The process CLAUDE.md sets for adding a new root sketch - house style, compile-fix loop, adversarial self-review, and every index (README, docs/index.html SKETCHES array, sketch-guides.json) that must list it.
tags: [process, sketches, house-style]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: claude-md
    resource: https://github.com/mikersays/agent-arduino/blob/main/CLAUDE.md
    title: CLAUDE.md (agent guide)
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: catalog
    resource: https://github.com/mikersays/agent-arduino/blob/main/docs/index.html
    title: docs/index.html (catalog)
    last_modified: "2026-09-12T13:50:08-07:00"
---

# Steps

1. Read the matching project skill first (`unoq-sketch` for a standalone sketch). Then copy the
   closest of the 30 existing sketches. Put the sketch at `<name>/<name>.ino`; the folder name must
   match the `.ino` name.[^claude-md]
2. Compile on the board until the build is clean:
   `arduino-cli compile -b arduino:zephyr:unoq ./<name>`. Note the flash and RAM figures from the
   output. Never deliver a sketch that does not compile.[^claude-md]
3. Review your own work adversarially. Trace the core update loop or state machine by hand. Look
   for `uint8_t` underflow, signed and unsigned traps, off-by-one errors at x=12 and y=7,
   `millis()`/`micros()` rollover, out-of-bounds frame writes, double counting on pause and
   resume, and parser overflow. This tracing found real bugs in about 1 of every 3
   sketches.[^claude-md]
4. List the sketch everywhere it must appear:[^claude-md]
   - a row in the correct section of the `README.md` table;
   - one entry in the `SKETCHES` array in `docs/index.html`, the Pages catalog;[^catalog]
   - user guidance in `tools/sketch-guides.json`, then run `python3 tools/build-user-docs.py` and
     `python3 tools/build-user-docs.py --check` (see [User-docs generator](/tools/user-docs-generator.md)).
5. Run `./flash --list` and check that the sketch's description reads well. If it does not, fix
   the first header-comment line. `./flash` needs no registration.[^claude-md]
6. Update `docs/getting-started.html` when setup or upload requirements change.[^claude-md]
7. Before you ship, compile every sketch folder again.[^claude-md]

# House style

- **Header comment:** what the sketch does, the hardware it needs (or "no external hardware
  needed"), and the exact compile and upload commands. The first line is the `./flash`
  description, so lead with what the sketch does, not the file or board name.[^claude-md]
- **Timing:** a non-blocking `loop()` paced by `now - last >= interval` (unsigned subtraction, safe
  across rollover). No long `delay()` calls unless a library forces one; document it if so.[^claude-md]
- **Code:** a deterministic LCG for randomness, named constants instead of magic numbers,
  bounds-checked `setPixel` helpers, and brightness clamped to 7 or less.[^claude-md]
- **Serial sketches:** `Serial.begin(115200)`, a help banner in `setup()`, a non-blocking line
  reader (handles `\r` and `\n`, safe on overflow, case-insensitive commands), and sensible
  behavior with no input at all.[^claude-md]

For why each sketch carries its own helpers, see
[Keep each sketch self-contained](/decisions/self-contained-sketches.md).

# New skills

When you add a skill, update the README skills table. If the skill matters to users, mention it on
the Pages site.[^claude-md]

[^claude-md]: CLAUDE.md (agent guide)
[^catalog]: docs/index.html (catalog)
