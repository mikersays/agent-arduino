# Reference

* [Arduino UNO Q board](uno-q-board.md) - The hybrid board every sketch targets (Qualcomm QRB2210 Linux side plus STM32U585 MCU, FQBN arduino:zephyr:unoq) and the board facts that generic Arduino knowledge gets wrong.
* [Repository layout](repository-layout.md) - The parts of the agent-arduino repository (30 root sketches, the ./flash CLI, three project skills, the docs/ Pages site, and tools/) and where each one lives.
* [Verification status](verification-status.md) - What has and has not been checked on hardware - all 30 sketches compiled with arduino:zephyr core 0.56.0, but serial input, most visual behavior, the I2C bus, and the app bridge still need a hardware check.
