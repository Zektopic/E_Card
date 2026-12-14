# E_Card

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![MCU](https://img.shields.io/badge/MCU-CH32V208%20(RISC--V)-informational.svg)](https://www.wch.cn/products/CH32V208.html)
[![Static Analysis](https://github.com/Zektopic/E_Card/actions/workflows/static-analysis.yml/badge.svg)](https://github.com/Zektopic/E_Card/actions/workflows/static-analysis.yml)

Open-source electronic conference badge (**E_Card**) firmware and hardware schematics based on the WCH **CH32V208** wireless RISC-V microcontroller.

基于沁恒微电子 RISC-V 无线型微控制器 **CH32V208** 的开源电子胸牌项目。

<p align="center">
  <img src="ecard.jpg" alt="E_Card Electronic Badge">
</p>

## Table of Contents

- [Overview / 简介](#overview--简介)
- [Features / 功能](#features--功能)
- [Hardware Specifications / 硬件特点](#hardware-specifications--硬件特点)
- [Repository Structure / 目录结构](#repository-structure--目录结构)
- [Development & Flashing / 软件开发与烧录](#development--flashing--软件开发与烧录)
  - [Building Firmware](#building-firmware)
  - [Updating External SPI Flash Assets](#updating-external-spi-flash-assets)
- [Security / 安全说明](#security--安全说明)
- [Contributing](#contributing)
- [License](#license)

---

## Overview / 简介

E_Card was originally distributed by WCH (Nanjing Qinheng Microelectronics) to attendees at the **RISC-V Summit China 2022 (Nanjing)**. It displays attendee information, conference agendas, and battery/clock status, and supports live interactive sessions (lucky draws, voting, and agenda notifications) over WCH's Lightweight Wireless Network Stack (**LWNS**).

在 RISC-V 中国峰会 2022 南京分会上，沁恒微电子给参会者发放了电子胸牌 "E_Card"，用于展示参会者基本信息、大会总议程、当前正在进行的议程等信息，并实现抽奖、投票等现场互动操作。

## Features / 功能

- **BLE Configuration**: Configure attendee name and font bitmap over Bluetooth Low Energy (e.g., via WeChat Mini Program) and persist to internal flash via TinyFlashDB (`Drivers/TFDB`) / 微信小程序配置用户信息。
- **RTC Synchronization**: Synchronize the on-chip real-time clock over BLE (`BLE_CONTROL_CMD_SYNC_TIME`) / 同步 RTC 时钟。
- **Touch Key Navigation**: Switch display pages using capacitive touch keys (`HAL/TOUCHKEY.c`) / 触摸按键切换页面。
- **Status Dashboard**: Home screen displays attendee name, date/time, and battery level (`Drivers/LCD/app_lcd.c`) / Home 页面展示用户姓名、时间、电池电量等信息。
- **QR Code Generation**: On-device QR code rendering (`Drivers/QRcode`) / 支持本地二维码生成。
- **LWNS Mesh Interaction**: Receive live agenda prompts, lucky draw notifications, and voting sessions via WCH LWNS paired with a gateway (`Drivers/BLE/lwns_name_tag.c`) / 通过轻量无线组网协议 LWNS 搭配网关实现议程提示、抽奖、投票等现场互动。
- **USB CDC Flash Updater**: Update external W25Q64 UI assets over onboard USB virtual COM port (`Drivers/USBCDC`, `Drivers/SPIFLASH/spi_flash.c`) / 支持板载 USB 虚拟串口更新外置 Flash 素材。

## Hardware Specifications / 硬件特点

1. **MCU**: WCH [CH32V208](https://www.wch.cn/products/CH32V208.html) wireless RISC-V microcontroller (QingKe V4C core, up to 144 MHz, 64 KB SRAM, 128 KB Flash).
2. **Display**: 2.0-inch 320×240 IPS LCD driven by ST7789V (`Drivers/LCD/lcd_st7789v.c`).
3. **External Storage**: W25Q64 SPI NOR Flash for UI assets (`Drivers/SPIFLASH/spi_flash.c`).
4. **Power**: 500 mAh rechargeable Li-ion battery.
5. **Schematics**: Full circuit schematic provided in [`hardware/e_Card.pdf`](hardware/e_Card.pdf).

## Repository Structure / 目录结构

```text
E_Card/
├── hardware/
│   └── e_Card.pdf                       # Hardware schematic (原理图)
├── software/
│   └── eCard/                           # MounRiver Studio project (eCard.wvproj)
│       ├── Src/                         # Application entry (main.c, interrupts, clock init)
│       ├── Drivers/
│       │   ├── BLE/                     # BLE peripheral, GATT profile, LWNS mesh & encryption
│       │   ├── Debug/                   # UART printf debug helper
│       │   ├── LCD/                     # ST7789V display driver, UI pages, fonts
│       │   ├── QRcode/                  # QR code encoder
│       │   ├── RTC/                     # Application RTC wrapper
│       │   ├── SPIFLASH/                # W25Q64 SPI flash driver & USB updater
│       │   ├── TFDB/                    # TinyFlashDB persistent key-value storage
│       │   └── USBCDC/                  # USB CDC virtual serial port stack
│       ├── HAL/                         # Board HAL (KEY, LED, MCU, RTC, SLEEP, TOUCHKEY)
│       ├── LIB/                         # Prebuilt WCH BLE (libwchble.a) & LWNS (LIBWCHLWNS.a) libs
│       ├── Soc/                         # RISC-V core files & linker script (Link.ld)
│       ├── Startup/                     # Startup assembly files (CH32V20x)
│       └── StdPeriphDriver/             # CH32V20x standard peripheral drivers
├── tools/
│   ├── README.md                        # External flash update instructions
│   └── flash板载串口更新工具/             # W25Qxx serial flasher utility (Windows)
├── SECURITY.md                          # Security policy & vulnerability reporting
├── LICENSE                              # Apache-2.0 license
└── ecard.jpg                            # Hardware photo
```

## Development & Flashing / 软件开发与烧录

### Building Firmware

1. Install [MounRiver Studio](http://www.mounriver.com/) (WCH RISC-V IDE).
2. Open the project in `software/eCard/` (`eCard.wvproj`).
3. Build the project to generate the `.hex` firmware image.
4. Flash the `.hex` file to the CH32V208 board using [WCHISPTool](https://www.wch.cn/downloads/WCHISPTool_Setup_exe.html).

本项目 IDE 采用 [MounRiver Studio](http://www.mounriver.com/) 进行开发，`software/eCard/` 目录下的工程可直接用 MounRiver 打开，编译出的 `.hex` 文件通过 [WCHISPTool](https://www.wch.cn/downloads/WCHISPTool_Setup_exe.html) 下载到板子上。

### Updating External SPI Flash Assets

See [`tools/README.md`](tools/README.md) for detailed instructions:

1. Connect the E_Card to your PC via USB.
2. Hold user button **S4** (`GPIOD4`) while powering on or resetting the board to enter **Flash Update Mode** (screen turns green and a USB CDC COM port enumerates).
3. Use `tools/flash板载串口更新工具/W25Qxx串口下载助手.exe` to upload UI assets to the W25Q64 external flash.
4. Do not reset the board during flashing; it resets automatically upon completion.

## Security / 安全说明

- **Vulnerability Reporting**: See [`SECURITY.md`](SECURITY.md) for supported versions and private vulnerability reporting. Do not open public issues for security vulnerabilities.
- **LWNS Encryption Key**: `software/eCard/Drivers/BLE/lwns_config.h` defaults to `LWNS_ENCRYPT_ENABLE 0`, and `software/eCard/Drivers/BLE/lwns_sec.c` contains a sample 16-byte key (`lwns_sec_key`). For production or untrusted environments, enable encryption and provision a unique key.

## Contributing

Issues and pull requests are welcome. Keep changes focused, run static analysis (`cppcheck`) on modified C files, and avoid committing build artifacts or secrets.

## License

This project is licensed under the **Apache-2.0** license — see [`LICENSE`](LICENSE) for details.
