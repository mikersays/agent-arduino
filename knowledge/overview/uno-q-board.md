---
type: Reference
title: Arduino UNO Q board
description: The hybrid board every sketch targets (Qualcomm QRB2210 Linux side plus STM32U585 MCU, FQBN arduino:zephyr:unoq) and the board facts that generic Arduino knowledge gets wrong.
tags: [hardware, uno-q, zephyr, led-matrix]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T15:15:32Z" }
status: draft
sources:
  - id: readme
    resource: https://github.com/mikersays/agent-arduino/blob/main/README.md
    title: README.md
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: claude-md
    resource: https://github.com/mikersays/agent-arduino/blob/main/CLAUDE.md
    title: CLAUDE.md (agent guide)
    last_modified: "2026-09-12T13:50:05-07:00"
  - id: board-ref
    resource: https://github.com/mikersays/agent-arduino/blob/main/.claude/skills/unoq-sketch/references/board.md
    title: unoq-sketch board reference
  - id: sketch-skill
    resource: https://github.com/mikersays/agent-arduino/blob/main/.claude/skills/unoq-sketch/SKILL.md
    title: unoq-sketch SKILL.md
    last_modified: "2026-07-07T00:41:42Z"
---

# Two processors

The UNO Q pairs a Linux processor with a microcontroller. The two sides talk over the
RouterBridge (`Arduino_RouterBridge`).[^readme]

| | Linux side (MPU) | Sketch side (MCU) |
|---|---|---|
| Chip | Qualcomm Dragonwing QRB2210 | STM32U585 |
| Cores | Quad Arm Cortex-A53 at up to 2.0 GHz, plus an Adreno GPU | Arm Cortex-M33 at up to 160 MHz |
| Memory | 2 GB LPDDR4, 16 GB eMMC | 2 MB flash, 786 KB SRAM |
| Runs | Debian Linux: Python apps, networking, and the coding agent | Arduino sketches on Zephyr |

The table comes from the `unoq-sketch` board reference.[^board-ref] The sketches in this
repository run on the MCU. `CLAUDE.md` assumes that the agent runs on the board's Linux
side.[^claude-md]

# Facts that differ from generic Arduino boards

- **FQBN:** `arduino:zephyr:unoq`. The `arduino:zephyr` core compiles each sketch as a Zephyr
  llext loadable extension, so Zephyr kernel APIs such as threads and mutexes are
  available.[^sketch-skill]
- **LED matrix:** 8 rows by 13 columns (104 blue LEDs), not 12 by 8. A frame buffer is exactly
  104 bytes, row-major (`y*13+x`). Brightness is 0 to 7 after
  `matrix.setGrayscaleBits(3)`.[^claude-md]
- **`LED_BUILTIN` is active-low:** `LOW` turns it on.[^claude-md]
- **RGB LEDs:** the board has four. LED3 and LED4 belong to the MCU (`LED3_R/G/B`,
  `LED4_R/G/B`). LED1 and LED2 belong to the Linux side and are reachable only through sysfs, not
  from sketches.[^board-ref]
- **Uploads do not use COM ports.** The board's IP address comes from DHCP and changes between
  sessions. Read it with `ip -brief addr show wlan0`; never reuse a remembered
  address.[^claude-md]
- **llext link quirks:** `strtok_r` does not link; libm functions that touch `errno` need an
  `__errno` stub; Arduino auto-prototypes appear before user `enum` and `struct` definitions; and
  names such as `LINE_MAX` collide with libc macros.[^sketch-skill]
- **Parallel compiles** clash on the shared build cache unless each one has its own
  `--build-path`.[^claude-md]

# Related

- [Upload a sketch](/playbooks/upload-a-sketch.md)
- [Flash locally with remoteocd](/decisions/local-remoteocd-flash.md)

[^readme]: README.md
[^claude-md]: CLAUDE.md (agent guide)
[^board-ref]: unoq-sketch board reference
[^sketch-skill]: unoq-sketch SKILL.md
