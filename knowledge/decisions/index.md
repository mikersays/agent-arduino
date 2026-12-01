# Decision

* [Flash locally with remoteocd](local-remoteocd-flash.md) - Agents on the board flash sketches with the local, passwordless remoteocd pipeline instead of arduino-cli network upload, because network upload prompts for an SSH password and fails in non-interactive sessions.
* [Keep each sketch self-contained](self-contained-sketches.md) - Each sketch carries its own LCG, setPixel, and serial line reader on purpose, as a self-contained teaching sketch; the plan is to bless canonical snippets, not to extract a shared library.
* [Make the sketches usable without AI tools](usable-without-ai.md) - Since 2026-09-12 the repository serves beginners with free Arduino tools - a getting-started page and per-sketch guides generated from one JSON file - and keeps the agent skills optional.
* [Merge the remote setup guide into this repository](merge-remote-setup-guide.md) - On 2026-09-27 the separate uno-q-setup repository was merged as a git subtree into docs/remote-setup/, and its repo scaffolding (CLAUDE.md, README.md, .nojekyll) was dropped from the published tree.
