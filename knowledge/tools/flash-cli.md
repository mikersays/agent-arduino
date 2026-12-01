---
type: CLI Tool
title: The ./flash CLI
description: The repository's Python 3 stdlib-only CLI that discovers root sketches, compiles one with arduino-cli, and flashes it to the STM32U585 with remoteocd from the board's Linux side.
resource: https://github.com/mikersays/agent-arduino/blob/main/flash
tags: [cli, flash, arduino-cli, remoteocd]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: flash
    resource: https://github.com/mikersays/agent-arduino/blob/main/flash
    title: flash (CLI source)
    last_modified: "2026-07-07T01:08:03Z"
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
---

# Usage

```bash
./flash                    # interactive picker (curses, arrow or j/k keys, / to filter)
./flash matrix-snake       # flash that sketch, after a confirmation prompt
./flash --list             # aligned name and description table (-l)
./flash --compile-only     # compile the chosen sketch; skip the flash step
./flash --yes              # skip the confirmation prompt (-y)
./flash --help             # help (-h)
```

The tool uses only the Python 3 standard library.[^flash] Run it on the UNO Q's Linux side,
from the repository root. From another machine, use
`arduino-cli upload -b arduino:zephyr:unoq -p <board-ip> ./<folder>` instead.[^readme]

# Sketch discovery

Every root folder `<name>` that holds `<name>/<name>.ino` is a sketch. The tool skips folders
whose names start with `.` and the `docs` folder. New sketches need no registration
step.[^flash]

The description comes from the sketch's header comment. The tool strips the `<name>.ino` token,
bare "Arduino UNO Q (STM32U585 ...)" banner lines, section labels, and rule lines, then takes the
first descriptive sentence.[^flash] Because of this, the first header-comment line of a sketch
must say what the sketch does.

The picker lists only root sketches. It does not list the `blink` and `matrix-heart` examples
inside `.claude/skills/unoq-sketch/examples/`.[^readme]

# Pipeline

1. Compile: `arduino-cli compile -b arduino:zephyr:unoq --build-path <cache> ./<name>`. The cache
   is `~/.cache/unoq-flash/<name>`, one per sketch. On success the tool prints the flash and RAM
   usage lines.[^flash]
2. Flash: `remoteocd upload -f <platform>/variants/arduino_uno_q_stm32u585xx/flash_sketch.cfg
   <platform>/firmwares/zephyr-arduino_uno_q_stm32u585xx.elf <cache>/<name>.ino.elf-zsk.bin`.
   The tool finds the highest installed `remoteocd` under
   `~/.arduino15/packages/arduino/tools/remoteocd/*/`.[^flash]
3. Success requires exit code 0 and the text `shutdown command invoked` in the output. The message
   "verify failed in bank" is expected and not fatal.[^flash]
4. The tool reads the `wlan0` IP address and prints the serial-monitor command:
   `arduino-cli monitor -p <ip> -b arduino:zephyr:unoq -c baudrate=115200`.[^flash]

Preflight checks stop the tool when `arduino-cli` is not on `PATH`, or when `remoteocd` or the
platform files are missing.[^flash] The reason for this pipeline is in
[Flash locally with remoteocd](/decisions/local-remoteocd-flash.md).

[^flash]: flash (CLI source)
[^readme]: README.md
