# CLAUDE.md

Working guidelines for this repository, shared by Anthony and every Claude session that works on it.

## Project

An embedded Linux project on a Raspberry Pi 5 with an STM32 coprocessor, built by hand end to end: MCU firmware, kernel driver, Buildroot (later Yocto) image, secure OTA, PCIe, and camera bring-up. It is a side project for learning.

- Overview and build steps: [README.md](README.md)
- Goals, milestones (M0–M7), and open decisions: [PLAN.md](PLAN.md)
- Detailed milestone plans and hardware notes: [docs/](docs/)
- Learning notes on fundamental concepts: [notes/](notes/)

| Role | Hardware |
|---|---|
| Gateway host | Raspberry Pi 5 |
| Sensor coprocessor | STM32F4VET6: I2C IMU; SPI slave + data-ready IRQ to Pi 5 SPI0 for data; UART to Pi 5 GPIO14/15 (`ttyAMA0`) for commands and OTA |
| Camera (M6) | Camera Module v2 (IMX219) |
| Pi 5 console | 3-pin debug UART (`ttyAMA10`, 115200 8N1) |

Keep GPIO14/15 free for the STM32 link. Do not put the console on it.

## Layout

```
br2-external/          Buildroot external tree: defconfig, board files, custom packages
buildroot/             Buildroot submodule, pinned; never edit upstream files here
mcu/stm32/             STM32 firmware and bootloader
linux/kernel-module/   SPI IIO driver for the STM32 link
linux/ota-tool/        signed firmware update tool for the STM32
docs/                  milestone plans, hardware, protocol, architecture
notes/                 learning notes by lesson (notes/m0/l1-…/), shared concepts in notes/common/
output/                build output, not committed
```

## Workflow

- **Teaching mode.** Anthony is learning as he goes: work one lesson at a time from the milestone guide (`docs/mN-guide.md`). Explain the concept first, give the commands, and let Anthony run them himself. **Every command comes with what it means and why we run it**: break it into its parts (options, paths, pipes) and say what each does, then why this step is needed now and what to look for in the output. Before starting a lesson, make sure its commands in the guide are explained this way; then read the output he pastes back and check it. Move on only after he answers the lesson's self-check questions, and record the lesson in `notes/` (see Learning notes).
- **Questions and corrections.** Anthony will ask side questions at any time; answer them fully (they are part of the lesson, not a detour) and record each one in the current lesson note's 課後提問 and in the question log in `notes/README.md`. Correctness matters more than agreement, in both directions: when Anthony's understanding is wrong or partly wrong, say so plainly and explain; when Claude finds its own earlier statement was wrong, flag it explicitly, fix it everywhere, and leave a correction note. Mark claims not yet verified as 待驗證. After an answer, ask Anthony back with two or three concrete ways he can verify it himself (a command to run, a file to read, a prediction to check), rather than asking him to take it on trust.
- **Plan first.** Before starting a milestone, write its detailed plan in `docs/` (for example `docs/m0-buildroot.md`), then link it from the matching PLAN.md section.
- **Branches.** Do milestone work on a `feat/<topic>` branch cut from `main` (for example `feat/boot` for M0). `main` holds plans, docs, and finished milestones.
- **Commits.** Commit locally in small, focused steps, with imperative English subject lines. **Never push** or open a PR unless Anthony asks.
- **Ask first** before installing host packages (`apt`, `pip`, …), starting a full Buildroot build or any other long job, writing to a block device (SD card flashing), or changing anything outside this repository.
- **Never** write to a disk without first confirming the target with `lsblk`. Flashing is Anthony's call.
- **Buildroot.** Change the config with `make menuconfig` and then `make savedefconfig`. Do not hand-edit `output/.config`. Put customizations in `br2-external/`, never in `buildroot/`.
- **Secrets.** Do not commit SSH keys, Wi-Fi passwords, credentials, or signing keys. Read them from the environment or from files outside the repo at build time.
- **Logs stay local.** Captured logs (serial console, build, debug output) are never committed or pushed; `.gitignore` covers `*.log`. Notes may quote short excerpts, with board serial numbers and MAC addresses masked.
- **Progress.** When a milestone is done, tick it in README.md and PLAN.md, and add the build or usage steps to README.

## Learning notes

This is a learning project, so every working session also records the fundamental concepts it touches in `notes/`, organized by lesson. See [notes/README.md](notes/README.md) for the index and full rules.

- **When.** Whenever a step relies on a concept worth understanding (how the boot chain works, why a device gets a given name, why Buildroot does X), write or update a note in the same session. Do not wait to be asked.
- **Lesson notes.** Each lesson of a milestone guide (for example `docs/m0-guide.md` L0–L7) gets a folder `notes/<milestone>/<lN-topic>/` (for example `notes/m0/l1-pin-buildroot/`). Its `README.md` follows [notes/_lesson-template.md](notes/_lesson-template.md): what was done, key points, the concepts used, and Anthony's self-check answers recorded as given, with corrections.
- **Concept notes.** One concept per file, kebab-case, following [notes/_template.md](notes/_template.md):
  - **重點**: 3–5 concise bullets, enough to recall the whole idea at a glance.
  - **為什麼**: a detailed explanation of *why* it works this way: what problem the design solves, what breaks without it, and the trade-offs. Add a minimal example or command output when it helps.
  - **相關**: the lessons that use it, related concepts, docs.
- **Where concept notes go.** Used by one lesson only: in that lesson's folder. Used by two or more lessons: in `notes/common/`. When a lesson-local concept is needed by a second lesson, move it to `common/` and update every link. If a note on the concept exists, extend it instead of starting a new one.
- **Cross-links.** Lesson notes link to the concepts they use; concept notes list the lessons that use them; lesson notes link to the previous and next lesson; each lesson in the milestone guide links to its lesson note.
- **Diagrams and text together (圖文並茂).** Every note, concept or lesson, has both: at least one Mermaid (or ASCII) diagram of the flow, layers, or relationships, followed by a one-line takeaway; and a detailed text explanation of the why that walks through the parts of the diagram. Neither replaces the other. No screenshots: paste terminal output as text blocks.
- **Concepts, not procedures.** Step-by-step instructions belong in `docs/`; notes explain the reasoning behind them.
- **Index.** Update the lesson table and the common-concepts table in `notes/README.md`.
- **Commit** notes with the work that produced them, or as their own small commit.

## Scope of this repository

This repository holds only technical content and the side project's architecture: code, build files, technical plans, docs, and learning notes. Do not add job search, career, resume, or other personal content to any file here.

## Language

- Code, comments, commit messages, and `README.md`: English.
- `PLAN.md` and the `docs/` plans: Traditional Chinese for now.
- `notes/`: Traditional Chinese; keep commands, paths, and technical terms in their original form.
- Talk to Anthony in Traditional Chinese.

## Defaults until decided otherwise

These are in PLAN.md and the milestone plans. Follow them unless Anthony changes them.

- Buildroot 2026.02.x as a submodule (pinned at 2026.02.3), based on `raspberrypi5_defconfig`; out-of-tree build into `output/`
- Toolchain: external Bootlin toolchain (aarch64, glibc, stable), as in the upstream defconfig (confirmed 2026-12-12)
- Init: systemd (confirmed 2026-12-09); console on the Pi 5 debug UART via a Raspberry Pi Debug Probe
- Boot: Pi 5 native firmware; no U-Boot until M5 (Yocto) decides the A/B scheme
- Data path: IMU over I2C to STM32, STM32 as SPI slave with a data-ready IRQ to Pi 5 SPI0, SPI IIO driver on the Pi; UART for commands and STM32 OTA
- OTA: signed STM32 firmware in M3; Pi A/B image with RAUC or SWUpdate in M5
- Out of the main line for now: MQTT/cloud upload, nRF54L15 BLE node
