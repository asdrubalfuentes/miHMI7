<div align="center">

# miHMI7

**7" touch HMI for deep-well pumping stations: ESP32-S3, 800×480 RGB panel, LVGL and Modbus TCP.**

![ESP32](https://img.shields.io/badge/ESP32-S3%20%C2%B7%2016MB%20%C2%B7%20PSRAM-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![LVGL](https://img.shields.io/badge/LVGL-8-343839) ![Modbus](https://img.shields.io/badge/Modbus-TCP-0A66C2) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/miHMI7?label=release)](https://github.com/asdrubalfuentes/miHMI7/releases/latest)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

## ✨ Highlights

- **7" edition of [miHMI](https://github.com/asdrubalfuentes/miHMI)** with the same application layer and the same Modbus contract (Map B).
- **Clean hardware port:** 800×480 parallel RGB565 display and GT911 capacitive touch on **LovyanGFX**, with a PSRAM sprite.
- **Custom dual-OTA partition table** for 16 MB flash and automatic updates from GitHub Releases.
- **"Ship first" strategy:** the 320×240 UI is scaled in hardware so the unit runs before the screens are redesigned.

## 🧩 Part of a complete system

This repository is one piece of **AYSAFI's well telemetry and control platform**: LoRa remote I/O, a Modbus gateway, a Siemens LOGO! 9 PLC, touch HMIs and a cloud bridge. Each piece lives in its own repo and all of them honour a single register contract.

```
 Campo / Field                      Planta / Plant                         Nube / Cloud
 ┌─────────────┐   LoRa 915 MHz   ┌───────────────┐  Modbus TCP  ┌──────────────┐
 │ nodeIO  ×8  │ ───────────────► │ nodeIO_master │ ◄──────────► │ LOGO! 9 PLC  │
 │ 4-20 mA, DI │                  │   (gateway)   │              │ / PLC-SIM    │
 │ relés/relays│                  └──────┬────────┘              └──────────────┘
 └─────────────┘                         │ Modbus TCP ──► miHMI / miHMI7
                                         └ MQTT/TLS  ──► broker ──► SCADA / apps
```

| Repo | Role |
|---|---|
| [nodeIO_Hardware](https://github.com/asdrubalfuentes/nodeIO_Hardware) | Remote node carrier board (PCB) |
| [nodeIO](https://github.com/asdrubalfuentes/nodeIO) | LoRa remote node firmware · 4 AI · 4 DI · 4 relays |
| [nodeIO_master](https://github.com/asdrubalfuentes/nodeIO_master) | LoRa ⇄ Modbus TCP/RTU gateway + MQTT bridge |
| [orchetra](https://github.com/asdrubalfuentes/orchetra) | Register contract, PLC logic and system documentation |
| [miHMI](https://github.com/asdrubalfuentes/miHMI) | 2.8" touch HMI (ESP32 CYD, LVGL) |
| [miHMI7](https://github.com/asdrubalfuentes/miHMI7) | 7" touch HMI (ESP32-S3, LVGL) **← this repo** |
| [modbusWEB](https://github.com/asdrubalfuentes/modbusWEB) | Modbus web tool + PLC simulator |

---

## 📘 Technical documentation

Deep-well pumping HMI — the **7"** edition of [`miHMI`](https://github.com/asdrubalfuentes/miHMI),
on the **Panlee ZX7D00CE01SV13** board (**WT32-S3-WROVER-N16R8** chip:
ESP32-S3, 16MB flash, 8MB octal PSRAM).

Same Modbus TCP contract ([`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md), Map B) and same
application layer as `miHMI`; what changes is the display/touch hardware
and the absence of microSD/RS485/LoRa on this board. See the full detail in
[`CHANGELOG.md`](CHANGELOG.md).

## Hardware

| | miHMI (CYD) | miHMI7 (this board) |
|---|---|---|
| MCU | ESP32 (no PSRAM) | ESP32-S3, 16MB flash, 8MB PSRAM |
| Display | ILI9341 320x240, SPI | 800x480 parallel RGB565 |
| Touch | XPT2046 resistive (SPI, with calibration) | GT911 capacitive (I2C, no calibration) |
| Graphics library | TFT_eSPI | LovyanGFX |
| microSD | Yes (config + history) | No — everything in NVS |
| RS485 / LoRa backup | Yes (dedicated UART) | No — Modbus TCP over WiFi only |

Panel pins and RGB bus timings: the manufacturer's official repo (internal board
"SC05" in its library), the only source consulted for the pinout:
https://github.com/smartpanle/PanelLan_esp32_arduino/blob/master/src/board/sc05/sc05_pin.h

## UI layout: scaled, not redesigned (yet)

LVGL still draws on a **320x240** logical canvas — the same size as
`miHMI` — and `hal/display.cpp` scales it 2.5x horizontally / 2.0x vertically to the
physical 800x480 panel (PSRAM sprite + `pushRotateZoom`). This is the
"fast first" option: the same screen code (`src/ui/*`) untouched, hardware
working sooner. The result looks larger but slightly more "blocky" than native
800x480 drawing — a redesign that uses the real space is left for a later phase.

## Structure

Same as `miHMI` except:
- `src/hal/lgfx_panel.h` — new: LovyanGFX definition of the RGB panel + GT911.
- `src/hal/display.*`, `src/hal/touch.*`, `src/hal/panic_screen.cpp`,
  `src/net/ota_hmi.cpp` — rewritten for LovyanGFX (previously TFT_eSPI/XPT2046).
- `src/data/hmi_config.cpp` — simplified to NVS-only (no microSD).
- `partitions_16mb_ota.csv` — custom dual-OTA partition table for 16MB flash.

## Build

```bash
pio run                        # build
pio run -t upload --upload-port COMx   # flash over USB
```

## OTA

Same mechanism as the rest of the Aysafi stack: a `vX.Y.Z` tag on `main`
triggers `.github/workflows/release.yml`, which publishes a GitHub Release
(`firmware.bin` + `version.txt` + `firmware.sha256`) that the unit checks
on its next boot / periodic check (`net/ota_hmi.cpp`).

## Still to be verified on real hardware

It could not be tested on the physical unit while this project was put together.
Before signing it off on the bench, check:
- RGB bus colour order (if red/blue come out swapped, see the note in
  `include/lv_conf.h` / `hal/display.cpp`).
- Orientation and axis mapping of the GT911 touch.
- That the brightness (`hal/display.cpp::display_backlight_pct`) responds well across
  the whole 0–100% range.

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
