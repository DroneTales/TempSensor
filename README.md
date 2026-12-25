# Temperature and Humidity Sensor for Apple Home

![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform: ESP32-C3](https://img.shields.io/badge/platform-ESP32--C3-informational)
![Connectivity: Wi-Fi](https://img.shields.io/badge/connectivity-Wi--Fi-informational)
![Sensor: DHT11](https://img.shields.io/badge/sensor-DHT11-informational)
![Firmware: HomeSpan](https://img.shields.io/badge/firmware-HomeSpan-success)
![OTA: enabled](https://img.shields.io/badge/OTA-enabled-success)
![Apple Home: HomeKit](https://img.shields.io/badge/Apple%20Home-HomeKit-success)

A small desk sensor: a DHT11 on the side, a 128×64 OLED on the front, an ESP32-C3 inside. Temperature and humidity go
to Apple Home, and the same numbers are shown on the screen — large enough to read from across the room.

<img width="1280" height="640" alt="Temp Sensor for Apple Home" src=".github/social-preview.png" />

What makes it different from a bare sensor: the display. It shows the readings when everything is fine, and switches to
clear status icons while the device is being set up — no guessing what a blinking LED means.

Files worth knowing about: [wiring/](wiring) — schematics and Fritzing source, [models/](models) — the printed body,
[dims/](dims) — a STEP model of the board and the display drawing. Questions are welcome in my
[Telegram channel](https://t.me/drone_tales).

**What it does**

- Temperature and humidity as two sensors in one HomeKit bridge.
- Big digits on the screen: degrees, percent, and a blinking dot.
- During setup the screen explains what is happening — Wi-Fi needed, connecting, pairing, config mode, reset.
- A printed case with a face plate for the display.

**Components used**

- DHT11 temperature and humidity sensor - 1 pc.
- OLED SSD1306 128×64, I2C - 1 pc.
- ESP32C3FN4 Super Mini - 1 pc.
- 10 kΩ resistor - 1 pc. — pull-up on the sensor data line
- Button - 1 pc. — the HomeSpan control button
- 5 V 1 A power supply - 1 pc.

**Arduino libraries used**

- esp32 by Espressif Systems - 3.3.12
- HomeSpan - 2.1.8
- Adafruit GFX Library - 2.0.0
- Adafruit SSD1306 - 2.5.18

**Arduino IDE settings**

- Board: ESP32C3 Dev Module
- USB CDC On Boot: Enabled
- CPU Frequency: 160MHz (WiFi)
- Core Debug Level: None
- Erase All Flash Before Sketch Upload: Disabled
- Flash frequency: 80Mhz
- Flash Mode: QIO
- Flash Size: 4MB (32Mb)
- JTAG Adapter: Disabled
- Partition Scheme: No FS 4MB (2MB APP x2)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

### Videos

1. [Apple Home: A DIY Temperature and Humidity Sensor](https://youtu.be/CxgiTkTlNZg) — the complete build: the printed case, the board, the wiring and the first power-up. Russian audio, no English subtitles.

## How it works

There is no DHT library in the project. The sensor answers with a train of pulses whose length encodes the bits, so the
data line is read with the **RMT peripheral**: the hardware captures the timings, the firmware turns them into six
bytes and checks the checksum. That is more reliable than bit-banging and costs nothing in CPU time.

Two tasks keep the device responsive:

- **Sensor task** — pulls the line low, releases it, waits for the start pulse and the 40 data bits, checks the
  checksum — once every 5 seconds;
- **UI task** — redraws the screen every 500 ms and is woken immediately when the HomeSpan status changes, so an icon
  appears the moment something happens rather than a fraction of a second later.

HomeSpan runs as a **bridge** with two accessories — a temperature sensor and a humidity sensor — so both appear in the
Home app under one device.

The DHT11 is a cheap sensor with a noticeable offset, so the sketch carries calibration values (`HUMIDITY_OFFSET = 14`,
`TEMPERATURE_OFFSET = -3`).

## Display

| When | What is on the screen |
|------|------------------------|
| Boot | the logo for two seconds |
| Paired or connected | temperature in °C and humidity in %, with a blinking dot |
| Not configured | a Wi-Fi icon |
| Connecting | a connecting animation |
| Not paired | a pairing icon |
| Button pressed | enter or exit config mode, launch access point, unpair, erase Wi-Fi, reset, reboot |

## Wiring

![Wiring diagram](wiring/Wiring.png)

A breadboard layout for a dev board is in `wiring/WiringDevBoard.png`, and the editable Fritzing source is
`wiring/wiring.fzz`.

| Signal | ESP32-C3 |
|--------|----------|
| DHT data | GPIO10, with a 10 kΩ pull-up to 3.3 V |
| OLED SDA | GPIO4 |
| OLED SCL | GPIO5 |
| Button | GPIO9 to GND |
| Status LED | GPIO8 — the LED already on the Super Mini board, nothing to wire |
| Power | 5 V and GND |

The OLED module and the sensor both run from 3.3 V; the I2C address of the display is `0x3C`.

## Case

Five models in [`models/`](models): `Box.stl` (the body), `TopPlateBox.stl` (the top plate), `OledFace.stl` (the front
panel), `OledCover.stl` (the bezel around the glass) and `OledLeg.stl` (the stand under the display). In `dims/` there
is a STEP model of the ESP32-C3 Super Mini and a drawing of the OLED, so the case can be adapted to another board.

<p align="center">
<img width="360" alt="The assembled sensor on its stand" src="https://github.com/user-attachments/assets/63f2d101-4d11-464f-bcc0-7a7e1381ae90" />
</p>

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. The screen shows the logo for two seconds, then a status icon.
3. On the first boot there are no Wi-Fi credentials. HomeSpan does **not** start the setup access point by itself.
   Start it in one of two ways:
   - type `A` in the serial console; or
   - press and hold the control button for about **3 seconds** to enter command mode, short-press twice to reach item
     3, then hold for about **3 seconds** to select it.

   Alternatively, type `W` in the serial console to enter the Wi-Fi credentials directly.
4. On your phone, join **`HomeSpan-Setup`**. Password: **`homespan`**; both are printed in the serial log when the
   access point starts. The setup page should open automatically; if it does not, open
   [http://192.168.4.1](http://192.168.4.1).
5. Select your **2.4 GHz** home network, enter its password, and leave the pairing code field blank to keep the
   compiled-in code. Save; the device reboots and joins your home Wi-Fi.
6. In the Home app, add the accessory and enter the setup code **629-05-821** (eight digits `62905821`, as set in the
   firmware).
7. After pairing, the device is shown as a bridge named **DroneTales Smart Bridge**, with two sensors —
   **DroneTales Temperature Sensor** and **DroneTales Humidity Sensor** — and the screen switches to the readings.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan control button: it is used for setup only. The screen shows what each press is
about to do. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the exact gestures.

## Firmware updates (OTA)

The sketch includes `SpanRollback.h` and calls `homeSpan.enableOTA()`. Build it with the **No FS 4MB (2MB APP x2)**
partition scheme: it has two application slots, so OTA writes the inactive one while the current firmware keeps
running. The first installation, and any change of the partition scheme, must be done over USB. A device still
running the old `Huge APP` build needs that USB step once; the old image has no second application slot and cannot
receive an OTA update.

The current firmware version is `1.0.4.0`; it is used by `FirmwareRevision` and `homeSpan.setSketchVersion()`. The
image uses about 1.5 MB (77 %) of the 2 MB application slot.

To update over Wi-Fi, power the device and make sure it is on the same network as the computer. In the Arduino IDE,
select the device's network port — it is advertised as **`TempSensor-<accessory ID>`**, with the mDNS hostname
`TempSensor-<accessory ID>.local` — and upload. The default OTA password is **`homespan-ota`**; change it with
`homeSpan.enableOTA("...")` or the HomeSpan CLI command `O`. Wi-Fi credentials and HomeKit pairing are preserved.

`MarkOtaValid()` is the polling callback; it calls `homeSpan.markSketchOK()` after the first poll. With
`SpanRollback.h`, an OTA image remains `PENDING_VERIFY` until then, and the bootloader rolls back to the previous
image if the new firmware crashes before validation. Once the image is marked valid, a later crash no longer rolls
back.

## Behaviour notes

- Readings are refreshed every **5 seconds**; the display redraws twice a second so the dot keeps blinking.
- The DHT11 is specified at ±2 °C and ±5 % RH. The offsets in the sketch are a calibration against a reference
  thermometer, not a way to make the sensor more accurate.
- If a read fails, the screen and HomeKit keep the last valid value; `--` appears only before the first successful
  read. The sketch does not reject readings outside an expected range.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("62905821")`).

## Troubleshooting

- **The screen stays dark** — check SDA/SCL (GPIO4/GPIO5), 3.3 V on the display, and that its address is `0x3C`.
- **The screen shows `--` instead of numbers** — no valid reading has arrived yet: check the 10 kΩ pull-up, the data
  wire on GPIO10 and that the sensor is powered. After the first valid read, a failed read keeps the previous value.
- **The numbers look wrong** — the DHT11 sits next to a heat source, or the calibration offsets do not fit your sensor.
  Compare with a reference and adjust the two defines.
- **No `HomeSpan-Setup` network appears** — HomeSpan does not start the access point by itself: type `A` in the
  serial console, or enter command mode (about 3 s hold), select item 3 (about 3 s hold), or type `W` to configure
  Wi-Fi directly.
- **The device never appears in the Home app** — check the setup code and that the phone is on a 2.4 GHz network. The
  screen tells you at which step it is stuck.
- **The device shows icons and does nothing** — it is not paired yet, or the saved Wi-Fi is not reachable. Hold the
  control button to reset and start again.

## License

GPL-3.0 — see [LICENSE](LICENSE).
