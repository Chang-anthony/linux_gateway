# CLAUDE.md

Working guidelines for this repository, shared by Anthony and every Claude session that works on it.

## Project

An embedded Linux IoT gateway on a Raspberry Pi 5, built by hand end to end: MCU firmware, kernel driver, userspace daemon, Buildroot image, and OTA updates. It is a side project for learning.

- Overview and build steps: [README.md](README.md)
- Goals, milestones (M0–M6), and open decisions: [PLAN.md](PLAN.md)
- Detailed milestone plans and hardware notes: [docs/](docs/)
- Learning notes on fundamental concepts: [notes/](notes/)

| Role | Hardware |
|---|---|
| Gateway host | Raspberry Pi 5 |
| Wired node | STM32F4VET6, UART to Pi 5 GPIO14/15 (`ttyAMA0`) |
| Wireless node | Nordic nRF54L15 DK, nRF Connect SDK, BLE (deferred to M6) |
| Pi 5 console | 3-pin debug UART (`ttyAMA10`, 115200 8N1) |

Keep GPIO14/15 free for the STM32 link. Do not put the console on it.

## Layout

```
br2-external/          Buildroot external tree: defconfig, board files, custom packages
buildroot/             Buildroot submodule, pinned; never edit upstream files here
mcu/stm32/, mcu/nrf/   MCU firmware
linux/kernel-module/   serdev driver for the STM32 link
linux/daemon/          gateway daemon
linux/ota-tool/        OTA update tool
docs/                  milestone plans, hardware, protocol, architecture
notes/                 learning notes by topic: one fundamental concept per file, with the why
output/                build output, not committed
```

## Workflow

- **Plan first.** Before starting a milestone, write its detailed plan in `docs/` (for example `docs/m0-buildroot.md`), then link it from the matching PLAN.md section.
- **Branches.** Do milestone work on a `feat/<topic>` branch cut from `main` (for example `feat/boot` for M0). `main` holds plans, docs, and finished milestones.
- **Commits.** Commit locally in small, focused steps, with imperative English subject lines. **Never push** or open a PR unless Anthony asks.
- **Ask first** before installing host packages (`apt`, `pip`, …), starting a full Buildroot build or any other long job, writing to a block device (SD card flashing), or changing anything outside this repository.
- **Never** write to a disk without first confirming the target with `lsblk`. Flashing is Anthony's call.
- **Buildroot.** Change the config with `make menuconfig` and then `make savedefconfig`. Do not hand-edit `output/.config`. Put customizations in `br2-external/`, never in `buildroot/`.
- **Secrets.** Do not commit SSH keys, Wi-Fi passwords, MQTT credentials, or signing keys. Read them from the environment or from files outside the repo at build time.
- **Progress.** When a milestone is done, tick it in README.md and PLAN.md, and add the build or usage steps to README.

## Learning notes

This is a learning project, so every working session also records the fundamental concepts it touches in `notes/`.

- **When.** Whenever a step relies on a concept worth understanding (how the boot chain works, why a device gets a given name, why Buildroot does X), write or update a note in the same session. Do not wait to be asked.
- **One concept per file, grouped by topic.** `notes/<topic>/<concept>.md`, both in kebab-case (for example `notes/boot-and-storage/pi5-boot-chain.md`). Reuse an existing topic folder when one fits. If a note on the concept exists, extend it instead of starting a new one.
- **Format** (template in [notes/_template.md](notes/_template.md)):
  - **重點**: 3–5 concise bullets, enough to recall the whole idea at a glance.
  - **為什麼**: a detailed explanation of *why* it works this way: what problem the design solves, what breaks without it, and the trade-offs. Add a minimal example or command output when it helps.
  - Where it came up (milestone and step) and the date; links to related docs.
- **Concepts, not procedures.** Step-by-step instructions belong in `docs/`; notes explain the reasoning behind them. Link between the two.
- **Index.** Add each new note to the index table in `notes/README.md`, under its topic.
- **Commit** notes with the work that produced them, or as their own small commit.

## Language

- Code, comments, commit messages, and `README.md`: English.
- `PLAN.md` and the `docs/` plans: Traditional Chinese for now.
- `notes/`: Traditional Chinese; keep commands, paths, and technical terms in their original form.
- Talk to Anthony in Traditional Chinese.

## Defaults until decided otherwise

These are in PLAN.md and the milestone plans. Follow them unless Anthony changes them.

- Buildroot 2026.02.x as a submodule, based on `raspberrypi5_defconfig`; out-of-tree build into `output/`
- Init: systemd (confirmed 2026-12-09); console on the Pi 5 debug UART via a Raspberry Pi Debug Probe
- Boot: Pi 5 native firmware; no U-Boot until M4 decides the A/B scheme
- Upstream: MQTT (local Mosquitto); daemon in C; OTA with RAUC or SWUpdate
