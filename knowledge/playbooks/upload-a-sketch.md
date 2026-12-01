---
type: Playbook
title: Upload a sketch
description: How to compile and upload a root sketch to the UNO Q - with the free Arduino IDE 2 over USB, with ./flash on the board, or with arduino-cli from another machine - and how to open its serial monitor.
tags: [build, upload, arduino-ide, arduino-cli]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: getting-started
    resource: https://github.com/mikersays/agent-arduino/blob/main/docs/getting-started.html
    title: docs/getting-started.html
    last_modified: "2026-09-12T13:50:08-07:00"
  - id: sketch-skill
    resource: https://github.com/mikersays/agent-arduino/blob/main/.claude/skills/unoq-sketch/SKILL.md
    title: unoq-sketch SKILL.md
    last_modified: "2026-07-07T00:41:42Z"
---

# Before you start

Uploading replaces the sketch that runs on the microcontroller. Stop any running App Lab app
first; otherwise the app can replace your sketch.[^readme]

# Option A: Arduino IDE 2 over USB (no AI tools)

1. Complete Arduino's UNO Q setup with Arduino App Lab, then install the free Arduino IDE 2.
2. Download the repository with **Code → Download ZIP** and extract it.
3. In Boards Manager, search for **UNO Q** and install its Zephyr core. In Library Manager,
   install **Arduino_RouterBridge** and **ArduinoGraphics**.
4. Connect the UNO Q with a USB-C data cable. Select **Arduino UNO Q** and its port.
5. Open `<name>/<name>.ino`, for example `matrix-light-show/matrix-light-show.ino`. Click
   **Verify**, then **Upload**.[^readme]

Current IDE versions upload over USB through the board's Linux side. A network connection may ask
for the board's Linux password.[^getting-started]

# Option B: ./flash on the board

Run this in the UNO Q Linux terminal, from the repository root:

```bash
./flash <name>                 # or: python3 flash <name>
./flash <name> --compile-only  # compile without uploading
```

See [The ./flash CLI](/tools/flash-cli.md).[^readme]

# Option C: arduino-cli from another machine

```bash
arduino-cli compile -b arduino:zephyr:unoq ./<folder>
arduino-cli upload  -b arduino:zephyr:unoq -p <board-ip> ./<folder>
```

The folder name must match the `.ino` name. A network upload prompts for the board's SSH password
and fails in non-interactive sessions unless you pass `-F password=<pw>`.[^sketch-skill] Before
the first compile, install the real bridge library with
`arduino-cli lib install Arduino_RouterBridge`.[^sketch-skill]

# Talk to a serial sketch

```bash
arduino-cli monitor -p <board-ip> -b arduino:zephyr:unoq -c baudrate=115200
```

Use 115200 baud, a newline line ending, and one command per line.[^getting-started] Serial input
has not yet been verified end to end; see [Verification status](/overview/verification-status.md).

[^readme]: README.md
[^getting-started]: docs/getting-started.html
[^sketch-skill]: unoq-sketch SKILL.md
