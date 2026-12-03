# Temperature and Humidity Sensor for Apple Home

<p align="center">
<img width="615" height="938" alt="491916310_10160586494331126_5455367516919331053_n" src="https://github.com/user-attachments/assets/63f2d101-4d11-464f-bcc0-7a7e1381ae90" />
</p>

A small desk sensor: a DHT11 on the side, a 128×64 OLED on the front, an ESP32-C3 inside. Temperature and humidity go
to Apple Home, and the same numbers are shown on the screen — large enough to read from across the room.

What makes it different from a bare sensor: the display. It shows the readings when everything is fine, and switches to
clear status icons while the device is being set up — no guessing what a blinking LED means.

Files worth knowing about: [wiring/](wiring) — schematics and Fritzing source, [models/](models) — the printed body,
[dims/](dims) — a STEP model of the board and the display drawing. Questions are welcome in my
[Telegram channel](https://t.me/drone_tales).

**What it does**

- Temperature and humidity as two sensors in one HomeKit bridge.
- Big digits on the screen: degrees, percent, and a blinking dot while the data is fresh.
- During setup the screen explains what is happening — Wi-Fi needed, connecting, pairing, config mode, reset.
- A printed case with a face plate for the display.

**Components used**

- DHT11 temperature and humidity sensor - 1 pc. — DHT22 also supported, see below
- OLED SSD1306 128×64, I2C - 1 pc.
- ESP32C3FN4 Super Mini - 1 pc.
- 10 kΩ resistor - 1 pc. — pull-up on the sensor data line
- Button - 1 pc. — the HomeSpan control button
- 5 V 1 A power supply - 1 pc.

**Arduino libraries used**

- esp32 by Espressif Systems - 3.3.7
- HomeSpan - 2.1.7
- Adafruit GFX Library - 1.12.4
- Adafruit SSD1306 - 2.5.16

**Arduino IDE settings**

- Board: ESP32C3 Dev Module
- ESP CDC On Boot: Enabled
- CPU Frequency: 160MHz (WiFi)
- Core Debug Level: None
- Erase All Flash Before Sketch Upload: Disabled
- Flash frequency: 80Mhz
- Flash Mode: QIO
- Flash Size: 4MB (32Mb)
- JTAG Adapter: Disabled
- Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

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
`TEMPERATURE_OFFSET = -3`). For a DHT22 uncomment `#define DHT22`: the value is then decoded as a 16-bit number in
tenths, and the DHT11 offsets are simply not compiled in.

## Display

| When | What is on the screen |
|------|------------------------|
| Boot | the logo for two seconds |
| Paired | temperature in °C and humidity in %, with a blinking dot |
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
| DHT data | GPIO10, with a 10 kΩ pull-up to 5 V |
| OLED SDA | GPIO4 |
| OLED SCL | GPIO5 |
| Button | GPIO9 to GND |
| Status LED | GPIO8 — the LED already on the Super Mini board, nothing to wire |
| Power | 5 V and GND |

The OLED module and the sensor both run from 5 V; the I2C address of the display is `0x3C`.

## Case

Five models in [`models/`](models): `Box.stl` (the body), `TopPlateBox.stl` (the top plate), `OledFace.stl` (the front
panel), `OledCover.stl` (the bezel around the glass) and `OledLeg.stl` (the stand under the display). In `dims/` there
is a STEP model of the ESP32-C3 Super Mini and a drawing of the OLED, so the case can be adapted to another board.

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. The screen shows the logo for two seconds, then a status icon.
3. On the first boot HomeSpan opens its own Wi-Fi access point for setup; the name and password are printed on the
   serial console.
4. Join that network from your phone and add the accessory in the Home app with the setup code **629-05-821**
   (eight digits `62905821`, as set in the firmware).
5. After pairing the device joins your home Wi-Fi, the screen switches to the readings, and two sensors — temperature
   and humidity — appear in the Home app.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan control button: it is used for setup only. The screen shows what each press is
about to do. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the exact gestures.

## Behaviour notes

- Readings are refreshed every **5 seconds**; the display redraws twice a second so the dot keeps blinking.
- The DHT11 is specified at ±2 °C and ±5 % RH. The offsets in the sketch are a calibration against a reference
  thermometer, not a way to make the sensor more accurate.
- Readings outside the expected range are treated as invalid and shown as `--`.
- There is **no OTA**: the partition scheme is `Huge APP`, so updates are done over USB.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("62905821")`).

## Troubleshooting

- **The screen stays dark** — check SDA/SCL (GPIO4/GPIO5), 5 V on the display, and that its address is `0x3C`.
- **The screen shows `--` instead of numbers** — the sensor is not answering: check the 10 kΩ pull-up, the data wire on
  GPIO10 and that the sensor is powered.
- **The numbers look wrong** — the DHT11 sits next to a heat source, or the calibration offsets do not fit your sensor.
  Compare with a reference and adjust the two defines.
- **The device never appears in the Home app** — check the setup code and that the phone is on a 2.4 GHz network. The
  screen tells you at which step it is stuck.
- **The device shows icons and does nothing** — it is not paired yet, or the saved Wi-Fi is not reachable. Hold the
  control button to reset and start again.

## License

GPL-3.0 — see [LICENSE](LICENSE).
