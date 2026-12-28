# Elecrow CrowPanel Advanced 5.0-inch ESP32-P4

Board file: `packages/boards/elecrow-p4-5.yaml`  
Catalog key: `elecrowp45-p4`  
Status: **experimental**

A 5.0-inch 800 x 480 IPS RGB touch screen with an **ESP32-P4** application processor and an **ESP32-C6**
Wi-Fi/BLE co-processor, sold by Elecrow as the *CrowPanel Advanced 5.0-inch ESP32-P4 HMI AI Display*.

## What is configured

- 800 x 480 RGB panel driven with ESPHome's `mipi_rgb` platform, 16 MHz pixel clock, RGB colour order,
  and the init sequence from Elecrow's own ESPHome example (`0x01`, `0x3A 0x66`).
- Capacitive touch with a **GT911** on I2C bus `touch_bus` (SDA GPIO45, SCL GPIO46), reset GPIO36,
  interrupt GPIO42.
- Wi-Fi through the hosted ESP32-C6 over SDIO on Elecrow's pins:
  reset GPIO32, cmd GPIO54, clk GPIO53, d0 GPIO52, d1 GPIO51, d2 GPIO50, d3 GPIO49.
- Backlight dimmed over the same I2C bus: the controller at address `0x2F` takes a 0–100 value in
  register `0x20`.
- 16 MB flash, 32 MB PSRAM, chip revision detection, and the same PSRAM/FreeRTOS/esp_hosted options
  the other ESP32-P4 boards use.
- LDO3 at 2.5 V and LDO4 at 3.3 V, matching Elecrow's factory source.

## What is not configured yet

- **Audio.** Elecrow's marketing mentions speakers and microphones, but the published ESPHome example
  only lists the I2S speaker pins (LRCK GPIO21, BCLK GPIO22, DOUT GPIO23). Microphone/PDM pins are not
  documented there, so the board file does not include `features/audio.yaml`. If you find the microphone
  wiring, add it in `packages/boards/elecrow-p4-5.yaml` and set the audio settings in `boards.yaml`.

## How to build from a checkout

```bash
cd checkout
cp secrets.example.yaml secrets.yaml
# edit secrets.yaml with your Wi-Fi and keys
esphome run elecrowp45-p4.yaml
```

## How to install from Tessera Screen Manager

In the app, add a new screen and pick **Elecrow CrowPanel Advanced 5.0 ESP32-P4** from the list.
The firmware builds from `packages/elecrowp45-p4.yaml` in this repository.

## ESP32-S3 variant

There is also an ESP32-S3-based 5.0-inch CrowPanel Advanced board (SKU `DIS02050A` / `DIS02050A001`).
It uses the catalog key `elecrowp45` and the board file `packages/boards/elecrow-s3-5.yaml`.
The S3 board file adds a PDM microphone (clock GPIO19, data GPIO20) and an I2S amplifier
(BCLK GPIO5, LRCLK GPIO6, data GPIO4), so audio plugins such as the voice assistant are offered.
The amplifier is muted and unmuted through the same I2C controller at address `0x30` that dims the backlight,
using commands 248/249 from Elecrow's own Arduino example. See the board file comments for the full pinout.

## Hardware variant note

There are several Elecrow 5-inch HMI boards. This file targets the **ESP32-P4** model from Elecrow's
repository `-CrowPanel-Advanced-5inch-ESP32-P4-HMI-AI-Display-800x480-IPS-Touch-Screen` and follows the
*V2.0* ESPHome example. If your board is the ESP32-S3 5-inch Elecrow, use the `elecrowp45` board
instead.
