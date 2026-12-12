# linux-gateway

An embedded Linux IoT gateway built around a Raspberry Pi 5. This is a side project for working through the full embedded Linux stack by hand: MCU firmware, a Linux kernel driver, a userspace service, a Buildroot system image, and OTA updates.

## Hardware

| Role | Hardware |
|---|---|
| Gateway host | Raspberry Pi 5 |
| Wired sensor node | STM32F4VET6 (connected to the Pi 5 over UART) |
| Wireless sensor node | Nordic nRF54L15 DK (nRF Connect SDK, connected over BLE; later phase) |

## Architecture

```
[sensors] → STM32F4VET6 ──UART──▶ kernel module ──┐
                                                   ├─▶ gateway daemon ──MQTT──▶ broker / cloud
[sensors] → nRF54L15 DK ──BLE───▶ BlueZ ───────────┘
                          ota-tool: A/B image updates with rollback
                          br2-external: builds the whole system with Buildroot
```

Detailed diagrams (system, Pi 5 boot flow, Buildroot pipeline, SD card layout, UART allocation) are in [docs/architecture.md](docs/architecture.md).

## Repository layout

```
.
├── br2-external/          Buildroot external tree (defconfig, custom packages, overlays)
├── mcu/                   MCU firmware (STM32, nRF)
├── linux/
│   ├── kernel-module/     Kernel driver for the STM32 UART link
│   ├── daemon/            Gateway service: collects data, publishes to MQTT, sends commands
│   └── ota-tool/          OTA update tool
├── docs/                  Hardware, protocol and architecture docs
├── notes/                 Learning notes on fundamental concepts (Traditional Chinese)
└── PLAN.md                Goals and milestones (in Traditional Chinese)
```

## Roadmap

See [PLAN.md](PLAN.md) for details.

- [ ] M0: Buildroot build environment, Pi 5 boots
- [ ] M1: STM32 firmware and UART protocol
- [ ] M2: Kernel module
- [ ] M3: Gateway daemon
- [ ] M4: OTA updates
- [ ] M5: Hardening, CI and docs
- [ ] M6 (later): nRF54L15 DK BLE node

## Building

Not started yet. Build steps will be added once M0 is done.
