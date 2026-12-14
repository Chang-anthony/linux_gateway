# linux-gateway

An embedded Linux project built around a Raspberry Pi 5 and an STM32 coprocessor. It is a side project for working through the embedded Linux stack by hand: MCU firmware, a Linux kernel driver, a Buildroot (and later Yocto) system image, secure firmware updates, PCIe, and camera bring-up.

## Hardware

| Role | Hardware |
|---|---|
| Linux host | Raspberry Pi 5 |
| Sensor coprocessor | STM32F4VET6: reads an I2C IMU, sends data to the Pi 5 over SPI with a data-ready interrupt; UART for commands and firmware updates |
| Camera (later) | Raspberry Pi Camera Module v2 (IMX219) |

## Architecture

```
IMU ──I2C──▶ STM32F4VET6 ──SPI + data-ready IRQ──▶ SPI IIO driver ──▶ user space
                   ▲
                   └──UART (commands, signed firmware)── ota-tool

IMX219 ──MIPI CSI-2──▶ V4L2 / media controller (later)
System image: Buildroot (br2-external) first, then Yocto with RAUC A/B updates
```

Detailed diagrams (system, Pi 5 boot flow, Buildroot pipeline, SD card layout, UART allocation) are in [docs/architecture.md](docs/architecture.md).

## Repository layout

```
.
├── br2-external/          Buildroot external tree (defconfig, custom packages, overlays)
├── mcu/                   STM32 firmware and bootloader
├── linux/
│   ├── kernel-module/     SPI IIO driver for the STM32 link
│   └── ota-tool/          Signed firmware update tool for the STM32
├── docs/                  Hardware, protocol and architecture docs
├── notes/                 Learning notes on fundamental concepts (Traditional Chinese)
└── PLAN.md                Goals and milestones (in Traditional Chinese)
```

## Roadmap

See [PLAN.md](PLAN.md) for details.

- [ ] M0: Buildroot build environment, Pi 5 boots
- [ ] M1: STM32 firmware (I2C IMU, SPI slave) and protocol
- [ ] M2: SPI IIO kernel driver with data-ready interrupt
- [ ] M3: Secure OTA for the STM32 (signed firmware, rollback)
- [ ] M4: PCIe (NVMe boot, QEMU `edu` driver)
- [ ] M5: Port to Yocto with A/B image updates
- [ ] M6: Camera (V4L2, IMX219 bring-up)
- [ ] M7: RTOS from scratch or camera/IMU robotics (to be decided)

## Building

Not started yet. Build steps will be added once M0 is done.
