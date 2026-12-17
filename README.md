<div align="center">

# miHMI7

**HMI táctil de 7" para estaciones de bombeo de pozos profundos: ESP32-S3, panel RGB 800×480, LVGL y Modbus TCP.**

![ESP32](https://img.shields.io/badge/ESP32-S3%20%C2%B7%2016MB%20%C2%B7%20PSRAM-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![LVGL](https://img.shields.io/badge/LVGL-8-343839) ![Modbus](https://img.shields.io/badge/Modbus-TCP-0A66C2) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/miHMI7?label=release)](https://github.com/asdrubalfuentes/miHMI7/releases/latest)

🇪🇸 **Español** · [🇬🇧 English](README.en.md)

</div>

## ✨ Lo más destacado

- **Versión de 7" de [miHMI](https://github.com/asdrubalfuentes/miHMI)** con la misma capa de aplicación y el mismo contrato Modbus (Mapa B).
- **Port de hardware limpio:** pantalla RGB565 paralela 800×480 y táctil capacitivo GT911 sobre **LovyanGFX**, con sprite en PSRAM.
- **Particionado dual-OTA propio** para 16 MB de flash y actualización automática desde GitHub Releases.
- **Estrategia «rápido primero»:** la UI de 320×240 se escala por hardware para tener el equipo operando antes de rediseñar las pantallas.

## 🧩 Parte de un sistema completo

Este repositorio es una pieza de la **plataforma de telemetría y control de pozos de AYSAFI**: E/S remotas por LoRa, pasarela Modbus, PLC Siemens LOGO! 9, HMI táctil y puente a la nube. Cada pieza vive en su propio repo y todas cumplen un mismo contrato de registros.

```
 Campo / Field                      Planta / Plant                         Nube / Cloud
 ┌─────────────┐   LoRa 915 MHz   ┌───────────────┐  Modbus TCP  ┌──────────────┐
 │ nodeIO  ×8  │ ───────────────► │ nodeIO_master │ ◄──────────► │ LOGO! 9 PLC  │
 │ 4-20 mA, DI │                  │   (gateway)   │              │ / PLC-SIM    │
 │ relés/relays│                  └──────┬────────┘              └──────────────┘
 └─────────────┘                         │ Modbus TCP ──► miHMI / miHMI7
                                         └ MQTT/TLS  ──► broker ──► SCADA / apps
```

| Repo | Rol |
|---|---|
| [nodeIO_Hardware](https://github.com/asdrubalfuentes/nodeIO_Hardware) | Placa electrónica (PCB) del nodo remoto |
| [nodeIO](https://github.com/asdrubalfuentes/nodeIO) | Firmware del nodo remoto LoRa · 4 AI · 4 DI · 4 relés |
| [nodeIO_master](https://github.com/asdrubalfuentes/nodeIO_master) | Pasarela LoRa ⇄ Modbus TCP/RTU + puente MQTT |
| [orchetra](https://github.com/asdrubalfuentes/orchetra) | Contrato de registros, lógica del PLC y documentación del sistema |
| [miHMI](https://github.com/asdrubalfuentes/miHMI) | HMI táctil 2,8" (ESP32 CYD, LVGL) |
| [miHMI7](https://github.com/asdrubalfuentes/miHMI7) | HMI táctil 7" (ESP32-S3, LVGL) **← este repo** |
| [modbusWEB](https://github.com/asdrubalfuentes/modbusWEB) | Herramienta web Modbus + simulador del PLC |

---

## 📘 Documentación técnica

HMI de captación de pozos profundos — versión de **7"** de [`miHMI`](https://github.com/asdrubalfuentes/miHMI),
sobre la placa **Panlee ZX7D00CE01SV13** (chip **WT32-S3-WROVER-N16R8**:
ESP32-S3, 16MB flash, 8MB PSRAM octal).

Mismo contrato Modbus TCP ([`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.md), Mapa B) y misma
capa de aplicación que `miHMI`; lo que cambia es el hardware de pantalla/táctil
y la ausencia de microSD/RS485/LoRa en esta placa. Ver el detalle completo en
[`CHANGELOG.md`](CHANGELOG.md).

## Hardware

| | miHMI (CYD) | miHMI7 (esta placa) |
|---|---|---|
| MCU | ESP32 (sin PSRAM) | ESP32-S3, 16MB flash, 8MB PSRAM |
| Pantalla | ILI9341 320x240, SPI | RGB565 paralelo 800x480 |
| Táctil | XPT2046 resistivo (SPI, con calibración) | GT911 capacitivo (I2C, sin calibración) |
| Librería gráfica | TFT_eSPI | LovyanGFX |
| microSD | Sí (config + histórico) | No — todo en NVS |
| RS485 / LoRa backup | Sí (UART dedicado) | No — solo Modbus TCP por WiFi |

Pines del panel y timings del bus RGB: repo oficial del fabricante (placa
interna "SC05" en su librería), único origen consultado para el pinout:
https://github.com/smartpanle/PanelLan_esp32_arduino/blob/master/src/board/sc05/sc05_pin.h

## Layout de la UI: escalado, no rediseñado (todavía)

LVGL sigue dibujando en un lienzo lógico de **320x240** — el mismo tamaño que
`miHMI` — y `hal/display.cpp` lo escala 2.5x horizontal / 2.0x vertical al
panel físico de 800x480 (sprite en PSRAM + `pushRotateZoom`). Es la opción
"rápido primero": mismo código de pantallas (`src/ui/*`) sin tocar, hardware
funcionando antes. El resultado se ve más grande pero un poco más "en
bloques" que un dibujo nativo a 800x480 — un rediseño que aproveche el
espacio real queda para una fase posterior.

## Estructura

Igual que `miHMI` salvo:
- `src/hal/lgfx_panel.h` — nuevo: definición LovyanGFX del panel RGB + GT911.
- `src/hal/display.*`, `src/hal/touch.*`, `src/hal/panic_screen.cpp`,
  `src/net/ota_hmi.cpp` — reescritos para LovyanGFX (antes TFT_eSPI/XPT2046).
- `src/data/hmi_config.cpp` — simplificado a NVS-only (sin microSD).
- `partitions_16mb_ota.csv` — partición dual-OTA propia para 16MB de flash.

## Build

```bash
pio run                        # compilar
pio run -t upload --upload-port COMx   # flashear por USB
```

## OTA

Igual mecanismo que el resto del stack Aysafi: un tag `vX.Y.Z` sobre `main`
dispara `.github/workflows/release.yml`, que publica un GitHub Release
(`firmware.bin` + `version.txt` + `firmware.sha256`) que el equipo consulta
en el próximo arranque / chequeo periódico (`net/ota_hmi.cpp`).

## Pendiente de verificar en hardware real

No se pudo probar en el equipo físico durante el armado de este proyecto.
Antes de darlo por bueno en banco, revisar:
- Orden de color del bus RGB (si sale con rojo/azul invertido, ver la nota en
  `include/lv_conf.h` / `hal/display.cpp`).
- Orientación y mapeo de ejes del táctil GT911.
- Que el brillo (`hal/display.cpp::display_backlight_pct`) responda bien en
  todo el rango 0–100%.

---

## 👤 Autor

**Asdrúbal José Fuentes** — fundador de **[AYSAFI · Ingeniería y Tecnología](https://aysafi.com)**, Coquimbo, Chile.

Ingeniería de punta a punta: diseño electrónico, firmware embebido, comunicaciones industriales (Modbus, LoRa, MQTT) y software web para automatización, telemetría e IoT. Tecnología desarrollada desde regiones, con foco en soluciones eficientes y sustentables.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [Más proyectos](https://github.com/asdrubalfuentes)

> ¿Necesitas algo parecido para tu planta, condominio o proyecto? Escríbeme.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
