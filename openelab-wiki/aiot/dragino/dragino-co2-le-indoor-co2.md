---
description: >-
  Dragino CO2-LE indoor CO2 sensor guide: Senseair Sunrise NDIR 400-10000 ppm,
  SHT41 temperature/humidity, SPA06-003 pressure, FPort 2 and FPort 5 payload
  decoding, FPort 3 datalog at 11 bytes per entry
keywords:
  - Dragino CO2-LE
  - CO2-LE LoRaWAN CO2 sensor
  - Dragino indoor air quality sensor
  - CO2-LE payload decoder
  - CO2-LE FPort 2
  - CO2-LE calibration
  - Senseair Sunrise CO2
  - CO2-LE e-ink display
  - CO2-LE datalog
  - CO2-LE AT commands
  - CO2-LE downlink
  - CO2-LE battery life
  - Dragino NDIR CO2 sensor
  - CO2-LE troubleshooting
  - CO2-LE order code
  - Dragino CO2 alarm threshold
---

# Dragino CO2-LE Indoor CO₂ Sensor: NDIR CO₂, FPort 2 Decode, Calibration, Datalog and E-Ink Display

{% hint style="info" %}
**An indoor LoRaWAN air-quality monitor that reports CO₂, temperature, humidity and barometric pressure on a 25-bar e-ink trend screen.** It uses a Senseair Sunrise NDIR cell (400–10000 ppm), an SHT41 for temperature and humidity and an SPA06-003 for pressure, runs LoRaWAN 1.0.3 Class A on two ER18505 cells, and **must be calibrated before first use** — factory reset or a battery change loses the calibration and it must be repeated.
{% endhint %}

### What the Dragino CO2-LE is — and what it is not

The **Dragino CO2-LE** is an indoor LoRaWAN air-quality sensor that measures carbon dioxide, air temperature, relative humidity and barometric pressure and uploads them to a LoRaWAN network server. Its CO₂ channel is a genuine **non-dispersive infrared (NDIR)** measurement built around a **Senseair Sunrise** module (article number 006-1-0100), not a calculated estimate and not an equivalent-CO₂ gas sensor. Dragino rates it over **400–10000 ppm** with an accuracy of **±(50 ppm + 3 % of reading)**.

The device is a self-contained battery node: two ER18505 lithium-thionyl-chloride cells, a LoRa transceiver rated to **+22 dBm** with **−139 dBm** sensitivity, a Bluetooth 5.4 radio for configuration, and a reflective **e-ink screen** that draws a 25-bar CO₂ history, the current readings, an RSSI icon, a battery icon and a face that changes with the CO₂ level. It is LoRaWAN **1.0.3 Class A** and ships with OTAA keys on a label.

**What it is not.** It is not an outdoor or industrial-transmitter product: the housing is an indoor enclosure with no published IP rating, and the CO₂ cell's own operating window is **0–50 °C and 0–85 % RH non-condensing** while the device's stated operating temperature is −20 to 65 °C. It is not a relay controller: there is no relay, no 0–10 V output and no buzzer; "CO₂ alarm" and "temperature alarm" mean flag bits in the uplink payload plus the option to send an extra alarm uplink. It is not a certified reference instrument: a ±(50 ppm + 3 %) NDIR sensor is a good ventilation and indoor-air-quality (IAQ) indicator, not a calibration standard.

It is also **not the AQS01-L**. OpenELAB already documents the AQS01-L indoor CO₂ sensor separately. Both report CO₂, temperature, humidity and pressure, but they are different products with different sensor sets, payloads, command sets and enclosures. Read the model on the label, not the family name in a reseller catalogue.

Finally, the CO2-LE is not a "set and forget" device. Dragino is explicit: because the measurement is NDIR, **the sensor must be calibrated before first use**, and the calibration values are lost when the device is factory-reset or the battery is replaced. A CO2-LE deployed without a calibration plan will show a plausible but systematically offset number.

### Variant and order-code matrix

The order code is **`CO2-LE-XX`**, where `XX` is the default LoRaWAN frequency band. Dragino prints eight suffixes in §8:

| Order code     | Band          | Commissioning note                                                                               |
| -------------- | ------------- | ------------------------------------------------------------------------------------------------ |
| `CO2-LE-AS923` | LoRaWAN AS923 | Confirm the national AS923 sub-band; the status uplink reports AS923 separately from AS923-1/2/3 |
| `CO2-LE-AU915` | LoRaWAN AU915 | Match the gateway sub-band (0–8 are reported on FPort 5)                                         |
| `CO2-LE-EU433` | LoRaWAN EU433 | Separate RF plan from EU868; do not assume the same antenna                                      |
| `CO2-LE-EU868` | LoRaWAN EU868 | The variant most European retailers stock; check duty-cycle assumptions                          |
| `CO2-LE-KR920` | LoRaWAN KR920 | Regional channel plan must match the gateway                                                     |
| `CO2-LE-US915` | LoRaWAN US915 | Confirm sub-band and gateway channel plan                                                        |
| `CO2-LE-IN865` | LoRaWAN IN865 | Confirm local regulatory requirements                                                            |
| `CO2-LE-CN470` | LoRaWAN CN470 | Sub-band is reported as 0x0B–0x0C on FPort 5                                                     |

There is **one hardware revision** described in the article, no solar or external-supply variant, and no NC/NO relay option. Two details in the manual tell you that the band code and the reported band can disagree if the firmware is wrong: the FPort 5 band table lists **more** values than the eight order codes (it also covers KZ865 0x05, RU864 0x06, AS923-1 0x08, AS923-2 0x09, AS923-3 0x0a and MA869 0x0e), and §2.7 says each band uses different firmware that the user loads for their country. If a unit is flashed for another region the label will not save it — check the band byte in the FPort 5 status frame before you trust a join.

The 18 December 2026 retailer comparison workbook lists the CO2-LE in row 80: **EXP-Tech** sells `CO2-LE-EU868` at **€87.90 excluding VAT**. Neither IoT-Shop nor Antratek has a CO2-LE row in that capture, and the workbook marks the match as "single listing / match not confirmed". Treat the price as a dated, VAT-exclusive snapshot, not a quotation.

### Official specifications

The following table reproduces Dragino's §1.3 specification block. Where the article contradicts itself the conflict is called out in the row and analysed further below.

| Parameter                | Official value                                                  | Note                                                          |
| ------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------- |
| LoRaWAN                  | 1.0.3, Class A, OTAA                                            | Confirmed in §1.2                                             |
| Bands                    | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865          | Eight order suffixes in §8                                    |
| CO₂ sensor               | Senseair Sunrise, article 006-1-0100, NDIR                      | Operating range 0–50 °C, 0–85 % RH non-condensing             |
| CO₂ range                | 400–10000 ppm                                                   | Accuracy ±(50 ppm + 3 % of reading), pressure compensation on |
| Temperature              | SHT41, −40…125 °C, ±0.2 °C, 0.01 °C resolution                  | Sensor range, not the device's rated range (−20…65 °C)        |
| Humidity                 | SHT41, 0–99.9 % RH, ±1.8 % RH, 0.1 % RH resolution              |                                                               |
| Pressure                 | SPA06-003, 300–1100 hPa, ±0.3 hPa (0–65 °C), 0.06 Pa resolution | Long-term stability ±1.0 hPa/yr                               |
| Supply                   | Built-in 8000 mAh Li-SOCl₂ battery, 2.5–3.6 V                   | §1.1 says "two ER18505 4000 mAh"; §1.3 says "4000 mAh × 2"    |
| Battery self-discharge   | < 1 % per year at 25 °C                                         |                                                               |
| Sleep current            | 9 µA at 3.3 V                                                   |                                                               |
| Sampling + e-ink refresh | ≈ 13 µAh per cycle                                              | The screen refresh is the dominant fixed cost                 |
| TX current               | 125 mA at 20 dBm, 82 mA at 14 dBm                               |                                                               |
| LoRa frequency range     | 862–1020 MHz                                                    | Max +22 dBm, RX down to −139 dBm                              |
| Operating temperature    | −20…65 °C (device)                                              | CO₂ cell is rated 0–50 °C                                     |
| Bluetooth                | Bluetooth 5.4, BLE configuration                                | Interface shuts down 60 s after activity                      |
| Uplink                   | Periodic; default every 20 minutes (§2.1)                       | §3.3.1 shows `AT+TDC=?` answering 30000 ms — a conflict       |
| Features                 | CO₂ alarm, temperature alarm, datalog, OTA, BLE configure       | Alarms "decrease the battery life a lot"                      |

#### Specifications the manual does not publish

There is no IP rating for the enclosure, no weight or dimension in the specification block (only a package size in §9), no fasteners or wall-mount description in text, no absolute CO₂ accuracy at low concentration beyond the ±(50 ppm + 3 %) formula, no response-time (T90) figure, no altitude-correction procedure and no stated BLE transmit power or range. The article also does not publish an absolute maximum for the alarm uplink rate beyond the `AT+ATDC` default, and it does not give a capacity figure for the datalog flash beyond what the poll window can hold.

Those omissions matter for procurement. If an installation needs a stated IP rating, an ingress-protected outdoor location, an alarm relay output or a formal calibration certificate, the CO2-LE article does not support the claim; ask Dragino for the current datasheet and confirm in writing.

### Retailer claims versus the official manual

The workbook row is short and consistent with the manual on the essentials: a LoRaWAN indoor CO₂ sensor with temperature, humidity and pressure, an e-ink display, and an EU868 variant at €87.90 ex-VAT from EXP-Tech. Two retailer-level details are worth checking before ordering:

* **Band suffix.** The workbook SKU is `CO2-LE-EU868`. Reseller listings that show only "CO2-LE" may ship a different band, and the band is fixed in firmware.
* **Battery wording.** Listings that say "8000 mAh" are repeating the §1.3 wording; the physical cells are two ER18505 4000 mAh cells (8000 mAh nominal in series voltage, not parallel capacity — the series pair adds voltage, not amp-hours, so "8000 mAh" should be read as Dragino's editorial shorthand for two 4000 mAh cells).

No reseller in the 18 December 2026 workbook offers a calibration gas or a calibration service with the CO2-LE. Budget separately for fresh-air reference access (a background calibration), a 400 ppm calibration gas if a target calibration is required, or a nitrogen purge for a zero calibration.

### The official illustrations: what each figure shows

![Dragino CO2-LE indoor CO2 sensor with the e-ink display showing 489 ppm, a 25-bar trend chart and the Dragino logo](https://wiki.dragino.com/assets/images/aa9ca8b6-1f45-4a36-b42f-d7a12bc64aa6-69b8948ff0299495fea284d221ab947e.png)

_The product photograph shows the white indoor enclosure with its e-ink panel: the current CO₂ value in large digits, a 25-bar history chart with 400 / 1250 / 2100 ppm scale marks, temperature and humidity, pressure, the RSSI icon and the battery icon. The two side lugs are the wall-mount points._

![CO2-LE system diagram: sensor to LPS8v2 LoRaWAN gateway, TTN LoRaWAN server and a dashboard](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/QQ20260610-103538.jpg)

_The §2.2 network diagram is the whole deployment in one frame: CO2-LE → LoRaWAN radio → LPS8v2 gateway → Internet → TTN → dashboard. There is no gateway-specific pairing; any standards-compliant LoRaWAN 1.0.3 gateway and network server will do._

![CO2-LE e-ink screen in deep-sleep mode showing a sleeping cat and the prompt to press the ACT button for 5 seconds](https://wiki.dragino.com/assets/images/f4525dfdc0bce1ad5ab5214a4d709f28-4f0a6f9a1d3d0d68b8b727297358cb32.jpg)

_The deep-sleep screen of §2.3.1: the sleeping-cat icon and the line "Pressing ACT button 5s to activate". This is what a shelf-stored unit shows and it is the state you must enter before the button CO₂ calibration._

![CO2-LE e-ink screen after a CO2 calibration has completed](https://wiki.dragino.com/assets/images/86e4b346615b4b79698c5015b11e28aa-0bd0674809bb3750db89684797ee7f8e.png)

_The calibration-completed screen of §2.3.1. The article lists three mode icons (deep sleep, joining, calibration complete); this is the third, and it is the only confirmation the button calibration succeeded._

![CO2-LE e-ink screen showing the joining-LoRaWAN-network screen](https://wiki.dragino.com/assets/images/71ab317369162d63c85fb28ce41f8308-d9bb58c5ae4c185b4019e26e79deda1c.png)

_The joining screen. §2.3.1 says to hold the button until this appears "to reset the device" after a calibration — the same reset also arms the join procedure._

![TTN v3 device status uplink decode for CO2-LE on FPort 5](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/1780457081021-983.png)

_The §2.4.1 worked example: the FPort 5 status frame parsed in a LoRaWAN console, showing sensor model, firmware version, frequency band, sub-band and battery voltage from a single 7-byte payload._

![CO2-LE FPort 2 alarm and flag byte breakdown](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/1780457159884-624.png)

_§2.4.2 defines the last byte of the FPort 2 payload: bits 7:6 reserved, bit 5 the pressure-unit flag, bit 4 the SHT41 indicator, bit 3 TEMPL, bit 2 TEMPH, bit 1 CO2L, bit 0 CO2H._

![CO2-LE e-ink display example showing 1606 ppm, 26.6 °C, 44.7 % and 963 hPa with a 25-bar history chart](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/QQ20260604-175158.jpg)

_The §2.4.2 display figure annotates every field on the screen. The bar chart holds the previous **25** CO₂ groups excluding the current value; the leftmost bar is the oldest and the rightmost is the newest._

![CO2-LE e-ink screen with the display disabled, showing only the Dragino logo](https://wiki.dragino.com/assets/images/displayscreenoff-551f0e13acf52adb9dc39c39d92941a1.png)

_With `AT+DISPLAY=1` (downlink `1F 01`) the screen stops showing data and keeps only the logo, which cuts the 13 µAh-per-cycle refresh cost but removes the local readout._

![CO2-LE FPort 3 datalog poll-message flag layout](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/image-20240112095124-3.png)

_§2.6.3 defines the single flag byte in a datalog entry: one bit marks a record that never received an ACK, the other marks a poll reply._

![CO2-LE datalog example: stored records in flash and the uplinked FPort 3 entries](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/image-20240112095403-4.png)

_The §2.6.4 datalog example lists the readings held in flash and then the single downlink `31 65A010F8 65A015E4` used to ask for the 16:02–16:23 window._

![CO2-LE FPort 3 datalog response payload with the first 11-byte entry annotated](https://wiki.dragino.com/docs-assets/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/image/image-20240112101407-1.png)

_The poll answer: each datalog entry is **11 bytes** — CO₂ (2), humidity (2), temperature (2), poll flag (1), Unix timestamp (4). The first entry `01E4 01A4 00F1 40 65A0112E` decodes to 484 ppm, 42.0 % RH, 24.1 °C at 1704888040 (11 Jan 2024 16:02:54)._

### Commissioning: from power-on to first uplink

Dragino's §2.2 quick guide is written for TTN v3, but the sequence is the same for ChirpStack or any LoRaWAN 1.0.3 server.

#### Step 1 — Record the OTAA identity

Each CO2-LE ships with a sticker carrying its **DevEUI** and **AppKey** (and, on the TTN screenshots in §2.2, an AppEUI for the join server). Photograph the label before the device goes on a wall; the sticker is the only copy in the box and Dragino does not key the device to any particular network server.

#### Step 2 — Create the device on the server

Create an application, then add the device with "Enter end device specifics manually": LoRaWAN version 1.0.3, regional parameters matching the band suffix, and the DevEUI/AppEUI/AppKey from the label. §2.2's TTN screenshots show exactly this path (application → add device → enter specifics manually → add DevEUI and AppKey).

#### Step 3 — Add the decoder

Dragino publishes a decoder in the `dragino-end-node-decoder` GitHub repository under `CO2-LE`. Attach it as the payload formatter for the device (TTN: Applications → Payload formatters → Custom → decoder). Without it the console shows only hex; the raw bytes are still readable with the tables in the next section.

#### Step 4 — Activate and join

Press the CO2-LE button for **5 seconds**. In the default state the device wakes from deep sleep and starts the OTAA join. The e-ink screen shows the "joining LoRaWAN network" icon (see the figure above) and the first uplink follows when the join accept is received. Held presses are also how the device is reset; §2.3.1 uses "press and hold the button until the display shows the Joining interface" as the reset gesture.

#### Step 5 — Check the first FPort 2 uplink

The first useful frames are the FPort 2 sensor payload (temperature, humidity, pressure, CO₂, flags). Send the downlink `26 01` to get the FPort 5 status frame: it confirms the model byte (0x37), firmware version, band, sub-band and the battery voltage. If the band byte does not match your region, stop — the unit is running the wrong band firmware.

#### Step 6 — Calibrate before you trust the CO₂ number

See the calibration section below. §2.3 is unambiguous: calibration is required before first use, and again after a factory reset or battery replacement. Do it while the device is on the bench where you can still press the button, not after it is glued to a wall.

#### Step 7 — Set the interval, alarm thresholds and display policy

The default uplink interval is 20 minutes (§2.1). Use `AT+TDC` over BLE/UART, or downlink `01 xx xx xx`, to change it. Alarm thresholds default to "not set" (100 for temperature, 0 for CO₂ on the `AT+...ALARM` commands), so no alarm flags fire until you configure them.

#### Step 8 — Optional: enable datalog

To use FPort 3 datalog, both `SYNCMOD=1` (the default) and `PNACKMD=1` (off by default) must be set. Without a time source the datalog timestamps are the internal clock, which the server corrects with `DeviceTimeReq` once time sync is enabled.

### Uplink payload decoding: FPort 5, FPort 2 and FPort 3

The CO2-LE uses three uplink ports. The field-by-field layout below is the §2.4–§2.6 text, restated as decimals so that a decoder can be written without arithmetic errors.

#### FPort 5 — device status (7 bytes)

| Offset | Size | Field            | Notes                                                    |
| ------ | ---- | ---------------- | -------------------------------------------------------- |
| 0      | 1    | Sensor model     | **0x37** for CO2-LE                                      |
| 1      | 2    | Firmware version | Big-endian; 0x0110 = v1.1.0                              |
| 3      | 1    | Frequency band   | See table below                                          |
| 4      | 1    | Sub-band         | US915/AU915 0x00–0x08; CN470 0x0B–0x0C; other bands 0x00 |
| 5      | 2    | Battery          | Millivolts; 0x0B45 = 2885 mV                             |

Band byte: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0a` AS923-3, `0x0b` CN470, `0x0c` EU433, `0x0d` KR920, `0x0e` MA869. Request it at any time with downlink **`26 01`**.

#### FPort 2 — sensor data (11 bytes)

| Offset | Size | Field       | Scale                                                          |
| ------ | ---- | ----------- | -------------------------------------------------------------- |
| 0      | 2    | Battery     | mV (0x0D32 = 3378 mV)                                          |
| 2      | 2    | Temperature | Signed 16-bit, ×0.01 °C; 0x0A32 = 26.10 °C, 0xF876 = −19.30 °C |
| 4      | 2    | Humidity    | ×0.1 % RH; 0x018F = 39.9 %                                     |
| 6      | 2    | Pressure    | ×0.1 hPa; 0x279B = 1013.9 hPa                                  |
| 8      | 2    | CO₂         | ppm, unsigned; 0x01FD = 509 ppm                                |
| 10     | 1    | Flag byte   | See below                                                      |

The temperature field is a **signed** 16-bit integer: test bit 15 (`value & 0x8000`) and subtract 65536 before dividing by 100. The pressure field in the sensor payload is always in **0.1 hPa** units regardless of the `PRESSACC` display resolution setting: `PRESSACC` changes the _uplink resolution flag_ (10 Pa when the flag is 0, 1 Pa when it is 1) and the reported value is still hPa/10 for the whole number part unless your decoder applies the flag.

Flag byte, most significant bit first:

| Bit | Name          | Meaning                                                |
| --- | ------------- | ------------------------------------------------------ |
| 7:6 | Reserved      | Ignore                                                 |
| 5   | Pressure unit | 0 → 10 Pa resolution, 1 → 1 Pa resolution              |
| 4   | SHT41\_sensor | Indicates the SHT41 is the temperature/humidity source |
| 3   | TEMPL         | Temperature **below** the low alarm threshold          |
| 2   | TEMPH         | Temperature **above** the high alarm threshold         |
| 1   | CO2L          | CO₂ **below** the low alarm threshold                  |
| 0   | CO2H          | CO₂ **above** the high alarm threshold                 |

Worked check from §3.3.3–3.3.4: with `AT+TEMPALARM=25,60`, a reading of 23.1 °C sets **TEMPL** and clears TEMPH; with `AT+CO2ALARM=400,2000`, a reading of 2368 ppm sets **CO2H** and clears CO2L. A threshold that is set to its "unset" value (100 for temperature, 0 for CO₂) can never trip its flag.

#### FPort 3 — datalog entry (11 bytes per record)

| Offset | Size | Field                          |
| ------ | ---- | ------------------------------ |
| 0      | 2    | CO₂ (ppm)                      |
| 2      | 2    | Humidity (×0.1 % RH)           |
| 4      | 2    | Temperature (signed, ×0.01 °C) |
| 6      | 1    | Poll-message flag              |
| 7      | 4    | Unix timestamp (big-endian)    |

The flag byte marks **0x40** for a poll reply and (per the §2.6.3 bitmap) one bit for a record that never received an ACK before being stored. Device-to-server packing is driven by the data rate: in US915 the article gives DR0 = 11 bytes (one entry), DR1 = 53 bytes (four entries, 44 bytes), DR2 = eleven entries and DR3 = 22 entries. A poll with no data in the window returns **11 zero bytes** rather than an empty frame.

The poll is a single downlink on FPort 3-ish form: `31` + 4-byte start time + 4-byte stop time, as Unix seconds. The article's example, `3165A010F865A015E4`, asks for `0x65A010F8` (11 Jan 2024 16:02:00) to `0x65A015E4` (11 Jan 2024 16:23:00) and the device answers with packed entries:

`01E401A400F14065A0112E 01CE01A500F14065A0114F ...`

First entry: CO₂ 0x01E4 = 484 ppm, humidity 0x01A4 / 10 = 42.0 %, temperature 0x00F1 / 10 = 24.1 °C, flag 0x40 (poll reply), timestamp 0x65A0112E = 1704888040 = 11 Jan 2024 16:02:54.

#### Decoder behaviour worth reproducing

1. Big-endian everywhere; no floats on the wire.
2. Clamp CO₂ to 0–10000 ppm when displaying; a sensor in fault can emit values outside the rated range.
3. Show the flag byte as named booleans rather than a raw number — the alarm bits are the only signal that a threshold was crossed.
4. Treat FPort 5 as configuration evidence, not telemetry: log band and sub-band on join so mis-flashed units are caught early.

### CO₂ calibration: ABC, target, background and zero

NDIR measurement drifts because the optical path, the source and the detector age. Dragino's calibration model is the Senseair one, exposed through `AT+CALCMD` and `AT+CALMOD`.

| Method                             | Command             | Downlink                                           | What it assumes                                                                         |
| ---------------------------------- | ------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Restore factory calibration        | `AT+CALCMD=0`       | `0F 00`                                            | Throw away the user calibration and return to the factory coefficients                  |
| Forced ABC                         | `AT+CALCMD=1`       | `0F 01`                                            | Run an automatic baseline correction now instead of waiting for the 180-hour ABC period |
| Target calibration                 | `AT+CALCMD=2[,ppm]` | `0F 02 01 90` (400 ppm) or `0F 02 01 F4` (500 ppm) | The sensor is in a known concentration, e.g. 400 ppm fresh air or a calibration gas     |
| Background (fresh-air) calibration | `AT+CALCMD=3`       | `0F 03`                                            | The sensor is at a fresh-air baseline of 400 ppm at sea-level pressure                  |
| Zero calibration                   | `AT+CALCMD=4`       | `0F 04`                                            | The cell is flooded with nitrogen (0 ppm) or scrubbed air                               |

**ABC on or off.** `AT+CALMOD=1` (the default) enables Automatic Baseline Correction: the sensor tracks the lowest stable CO₂-equivalent signal over a period that defaults to **180 hours** and uses it as the fresh-air reference (400 ppm). `AT+CALMOD=0` disables it. Dragino's own guidance is to disable ABC in a greenhouse or other enclosed environment where 400 ppm never occurs, and use a target calibration instead. ABC also assumes the sensor sees fresh air regularly; in a continuously occupied room it will slowly drag the baseline.

**The button procedure = background calibration.** §2.3.1 spells out the on-device sequence, which is exactly `AT+CALCMD=3`:

1. Enter sleep mode: quickly press the button **five times**. The screen shows the sleep interface (the sleeping-cat figure above).
2. Take the unit to a fresh-air environment — outdoors or anywhere without combustion sources or people — and let it sit for a few minutes.
3. Quickly press the **three times**. When the calibration completes the screen shows the calibration-completed face (blue light on the LED for 5 s in the §3.5.3 wording).
4. Reset: press and hold the button until the display shows the joining screen.

**What invalidates the calibration.** Dragino states that calibration values are lost after a factory reset (`AT+FDR`) or a battery change, and that recalibration is then required. Plan the battery replacement as a calibration event: change cells, close the enclosure, then run the button background calibration outdoors before re-mounting.

**Practical accuracy note.** ±(50 ppm + 3 % of reading) at 1000 ppm is ±80 ppm. An alarm threshold set at 800 ppm with a 1000 ppm typical reading is inside the sensor's own uncertainty band; pick thresholds with margin (or fix the ventilation) rather than treating the flag as a lab result.

### Configuration commands and downlinks

Configuration is available three ways (§3.1): **BLE** (recommended by Dragino), **UART** at TTL level, and **LoRaWAN downlinks**. The general command set (`AT+TDC`, `AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+FDR`, `AT+CFM`, `AT+ADR`, `AT+DR`, `AT+CLASS`, `AT+CFS`, `AT+RX2DR`, `AT+RX2FQ`, `AT+TXP`, etc.) is the shared DLWS-005 stack documented on the Dragino "AT Commands" wiki page; the CO2-LE-specific commands are §3.3.

| Feature               | AT command             | Downlink            | Notes                                                           |
| --------------------- | ---------------------- | ------------------- | --------------------------------------------------------------- |
| Set transmit interval | `AT+TDC`               | `01` + 3-byte ms    | `0100003C` = 60 s; `0100001E` = 30 s                            |
| Read device status    | —                      | `26 01`             | Triggers an FPort 5 uplink                                      |
| Temperature alarm     | `AT+TEMPALARM=min,max` | `0C 01 lo hi`       | 100 = unset; e.g. `0C 01 64 1E` = high alarm at 30 °C           |
| CO₂ alarm             | `AT+CO2ALARM=min,max`  | `0C 02 lo_hi lo_hi` | 0 = unset; `0C 02 01 90 00 00` = low alarm below 400 ppm        |
| Alarm interval        | `AT+ATDC=n`            | `0D nn`             | Minutes between alarm uplinks (`0D 14` = 20 min)                |
| Pressure resolution   | `AT+PRESSACC=1/0`      | `10 01` / `10 00`   | 1 → 10 Pa, 0 → 1 Pa                                             |
| Time sync mode        | `AT+SYNCMOD=1[,tz]`    | `28 01 [tz]`        | Default 1 (per §3.3.7); `28 01 08` = UTC+8, `28 01 F4` = UTC−12 |
| Confirm-ACK mode      | `AT+PNACKMD=1/0`       | `34 01` / `34 00`   | Required for datalog (`1`)                                      |
| Calibration command   | `AT+CALCMD=0..4`       | `0F 0n`             | See calibration table                                           |
| ABC mode              | `AT+CALMOD=1/0`        | `0E 01` / `0E 00`   | Default 1                                                       |
| Display on/off        | `AT+DISPLAY=0/1`       | `1F 00` / `1F 01`   | 0 = show data (default), 1 = logo only                          |
| Temperature unit      | `AT+TEMPMODE=0/1`      | `08 00` / `08 01`   | 0 = °C, 1 = °F                                                  |
| Datalog poll          | —                      | `31` + start + stop | 4-byte Unix seconds each                                        |
| Set timestamp         | `AT+TIMESTAMP=<unix>`  | `30 60 <4 bytes>`   | `AT+TIMESTAMP=1611889405` ≡ `3060137afd00`                      |

Three details are easy to get wrong. First, the _alarm interval_ `AT+ATDC` is in **minutes** while `AT+TDC` is in **milliseconds**. Second, the CO₂ alarm threshold fields are **two bytes each** in the downlink but a single decimal number in the AT command, while the temperature alarm uses **one byte** per limit. Third, `AT+DISPLAY=0` means _display on_ — the opposite of most enable flags — and the downlink `1F 00` turns the screen on.

Dragino warns that the CO₂ alarm function **checks once per minute**, so enabling it "consumes more power": §1.1 says the CO₂ and temperature alarms "will decrease a lot the battery life". Use the alarm flags as a server-side evaluation of the periodic payload where possible, and reserve the on-device alarm for cases that genuinely need sub-interval detection.

### E-ink display: what the screen is telling you

The screen is a local diagnostic instrument even when nobody reads it remotely. Its fields, decoded from §2.4 and §4:

| Element      | Reading                                               | Source                                                  |
| ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| Large number | Current CO₂ in ppm                                    | FPort 2 CO₂ field (e.g. 1606 ppm in the §2.4.2 example) |
| Temperature  | °C or °F per `AT+TEMPMODE`                            | 26.6 °C in the example                                  |
| Humidity     | % RH                                                  | 44.7 % in the example                                   |
| Pressure     | hPa                                                   | 963 hPa in the example                                  |
| Bar chart    | 25 previous CO₂ groups, left = oldest, right = newest | Screen history, not the FPort 3 datalog                 |
| Emoji face   | 400–600 ppm, 601–1000 ppm, 1001–1500 ppm, > 1500 ppm  | §4 tiers                                                |
| RSSI icon    | > −55, −75…−55, −90…−75, ≤ −90 dBm                    | §4 tiers                                                |
| Battery icon | > 75 %, 50–75 %, 25–50 %, ≤ 25 %                      | §4 tiers                                                |
| Mode icon    | Deep sleep, joining, calibration complete             | §4 device-mode icons                                    |

The 25-bar chart is a **screen-side ring buffer**. It is not the same data as the FPort 3 datalog and is not readable remotely. If an audit trail is needed, enable datalog (SYNCMOD + PNACKMD) rather than photographing the screen.

`AT+DISPLAY=0` (default) shows the data screen; `AT+DISPLAY=1` shows only the Dragino logo and is the low-energy setting (each refresh costs roughly 13 µAh). On a unit at the default 20-minute interval, one refresh per uplink is 72 refreshes a day, or about 0.94 mAh/day of e-ink cost alone — small against an 8000 mAh pack but not zero.

### Battery, power budget and replacement

The CO2-LE is powered by **two ER18505 4000 mAh Li-SOCl₂ cells** in series (2.5–3.6 V rail, "8000 mAh" in Dragino's editorial shorthand), with self-discharge below 1 % a year at 25 °C. Two sections quote different lives:

* §1.1: "The battery can last more than 5 years and is easy to change."
* §5.1: "In a normal 20 minutes uplink situation, the battery life can last from 2 \~ 8 years depends on signal environment. The Alarm feature will reduce the battery life a lot."

The 2–8 year range is the operational figure: it is the one conditioned on the 20-minute interval and the radio environment. Dragino links its battery-life calculator for the full arithmetic.

A first-order budget for 20-minute uplinks (72 per day):

| Term                     | Per day                                              | Notes                                         |
| ------------------------ | ---------------------------------------------------- | --------------------------------------------- |
| Sleep                    | 9 µA × 24 h ≈ 0.22 mAh                               | 9 µA at 3.3 V, idle between cycles            |
| Sampling + e-ink refresh | 72 × 13 µAh ≈ 0.94 mAh                               | §1.3 figure, per sampling-refresh cycle       |
| LoRa TX                  | 72 × (125 mA at 20 dBm for \~0.1–0.3 s + RX windows) | Dominated by time-on-air and RX1/RX2          |
| Join / re-join overhead  | occasional                                           | ADR and re-joins change the energy per uplink |

Against a 4000 mAh series capacity the sleep and display terms are negligible; the radio term, the join behaviour and the alarm polling are what move a unit from the 8-year end of the range toward the 2-year end. Measure the real time-on-air from the network server's uplink metadata rather than guessing: SF12 in EU868 is orders of magnitude more expensive per uplink than SF7.

**Replacement (§5.2).** The CO2-LE takes an ER18505 cell. Dragino's instruction is short: "purchase an ER18505 battery and replace. Make sure don't mess the + & - position." Three practical additions: replace both cells together, do not insert a rechargeable or a different chemistry (the 2.5–3.6 V window and the current pulses assume Li-SOCl₂), and remember that the calibration values are lost — recalibrate after the battery change.

### Firmware update

Dragino lists three reasons to change firmware (§6): change frequency band/region, add features, fix bugs. Two update paths are offered:

* **LoRaWAN OTA** — the recommended path. It is a standard LoRaWAN FUOTA-style transfer, so the network server must support the OTA mechanism Dragino uses; the article links to its LoRaWAN OTA firmware page for the procedure.
* **UART TTL** — a wired update through the device's serial pads, documented in the UART connection instruction the article links to.

Firmware and the change log are published from a Dragino download link (quoted in the Downloads table below). Nothing in the article gives a firmware file name, a checksum, a version pin or a rollback path: record the version from the FPort 5 status frame (`0x0110` = v1.1.0) before and after any change, and keep the previous image.

**Band changes are the riskiest use of OTA.** Because each band runs different firmware (§2.7) and the FPort 5 band byte is the proof of what is running, a band change must be confirmed by reading that byte afterwards. A unit flashed to the wrong band will usually fail to join (or join wrongly), and the screen gives no band symbol to catch it.

### Worked examples

#### Example 1 — decode an FPort 2 frame by hand

Payload (11 bytes): `0D 32 0A 32 01 8F 27 9B 01 FD 00`.

| Bytes  | Field       | Arithmetic                            | Result     |
| ------ | ----------- | ------------------------------------- | ---------- |
| `0D32` | Battery     | 0x0D32 = 3378                         | 3378 mV    |
| `0A32` | Temperature | 0x0A32 = 2610, bit15 clear            | 26.10 °C   |
| `018F` | Humidity    | 0x018F = 399                          | 39.9 % RH  |
| `279B` | Pressure    | 0x279B = 10139                        | 1013.9 hPa |
| `01FD` | CO₂         | 0x01FD = 509                          | 509 ppm    |
| `00`   | Flags       | all alarm bits clear, pressure unit 0 | no alarm   |

If the flag byte had been `0x41` the same reading would mean CO2H = 1 with everything else clear: 509 ppm is above the configured high CO₂ threshold (e.g. 400 ppm).

#### Example 2 — set a CO₂ high alarm at 1200 ppm and a low alarm at 400 ppm

Downlink: `0C 02 01 90 04 B0`. `0C 02` selects the CO₂ alarm, `01 90` = 400 (low), `04 B0` = 1200 (high). Equivalent AT command: `AT+CO2ALARM=400,1200`. From then on the CO₂H bit (bit 0 of the FPort 2 flag byte) is set whenever a sampling finds CO₂ above 1200 ppm.

#### Example 3 — poll 20 minutes of datalog

Downlink: `31 65A010F8 65A015E4`. The device returns as many 11-byte entries as the current data rate allows (1 at US915 DR0, 4 at DR1, 11 at DR2, 22 at DR3) and returns 11 zero bytes if the window is empty. Each entry carries its own Unix timestamp, so entries can be ordered even if LoRaWAN retries reorder frames.

#### Example 4 — estimate the e-ink cost of a 5-minute interval

72 uplinks/day → 288 uplinks/day at 5 minutes. 288 × 13 µAh ≈ 3.7 mAh/day for the screen alone (≈ 1.4 Ah/year), before radio. That is why Dragino conditions the 2–8 year life on the 20-minute interval: shortening the interval multiplies both the display and the radio terms.

### Acceptance testing and performance baseline

A CO2-LE accepted into a building system should be tested on the bench before it is mounted, and the record kept with the asset.

1. **Identity.** Label DevEUI matches the server record; FPort 5 reports model 0x37 and the expected band byte (e.g. 0x01 for EU868) and sub-band.
2. **Join and first uplink.** Button press for 5 s produces the joining screen and a successful join; the first FPort 2 arrives.
3. **Decoder.** TTN/ChirpStack decodes FPort 2 into CO₂, temperature, humidity and pressure that agree with the screen.
4. **Calibration.** Perform the button background calibration outdoors; the calibration-complete screen appears and the CO₂ reading settles near 400–450 ppm.
5. **Alarm path.** Set a CO₂ high alarm below ambient (e.g. `AT+CO2ALARM=0,450`) and confirm the CO2H bit sets in the next FPort 2 and clears after restoring the threshold.
6. **Datalog.** `AT+PNACKMD=1`, wait one interval, poll with `31 start stop`, and confirm the returned entries match the FPort 2 values and timestamps.
7. **Pressure.** Compare the hPa value with a nearby weather station (allow ±0.3 hPa sensor accuracy plus altitude difference; the device does not auto-correct for altitude).
8. **Battery.** FPort 5 battery is a fresh-cell voltage (typically > 3.4 V for a new pair); note that Li-SOCl₂ cells hold a flat 3.5–3.6 V plateau for most of their life, so voltage is a weak state-of-charge indicator.
9. **Display.** `AT+DISPLAY=1` → logo only; `AT+DISPLAY=0` → data screen; `AT+TEMPMODE=1` → °F.

Do not accept a CO2-LE "as calibrated" without a fresh-air check: an uncalibrated NDIR cell can read several hundred ppm high after storage.

### Maintenance and lifecycle

* **Recalibrate on every battery change or factory reset.** §3.4: "After the FDR is restored to factory settings or the device battery is replaced, the original calibration values will be lost and recalibration will be required."
* **Recalibrate on a schedule.** Dragino does not print a fixed interval; the ABC algorithm (180 h period) is the continuous correction and a target/background calibration is the manual correction. A sensible indoor-AIAQ practice is a fresh-air background check once or twice a year, and after any relocation.
* **Clean the enclosure without solvents.** The CO₂ cell samples through the vents; dust loading slows response. Wipe with a dry or lightly damp cloth; do not spray into the vents.
* **Check the e-ink screen for the calibration and mode icons.** The screen is the only local state indicator.
* **Watch for impossible values.** A CO₂ reading of 0 or > 10000 ppm, or a pressure at the edge of 300–1100 hPa, means the sensor is in fault or the decoder is wrong; do not report it to occupants as an IAQ measurement.
* **Keep the battery out of the calculation as a "charge".** Li-SOCl₂ is a primary chemistry; when the voltage finally falls, replace both cells rather than trying to recharge.
* **Firmware.** Record the version; only update for a band change or a documented fix.

### Deployment scenarios

* **Classroom or meeting-room ventilation indicator.** Mount the CO2-LE on a wall at breathing height (1.2–1.5 m), away from direct air supply vents and windows (where fresh air would bias it low). Set a high CO₂ alarm at 1000–1200 ppm for a "ventilate now" flag; use the server to raise a notification rather than relying on the screen.
* **Office occupied-zone monitoring.** One device per 30–50 m² zone in a normal ceiling height; enable the 20-minute interval and datalog if a trend audit is required. Without ABC, an office with a night-time purge can still drift; if the building never reaches 400 ppm, disable ABC and run a target calibration.
* **Greenhouse / indoor farm.** CO₂ enrichment often runs at 800–1200 ppm and never returns to 400 ppm. This is Dragino's own example of an environment where ABC should be turned off (`AT+CALMOD=0`) and target calibration used.
* **Baseline reference for HVAC control.** CO2-LE is a good indicator but not a control-grade transmitter: ±(50 ppm + 3 %) and no certified calibration make it a monitoring device. Use it for demand-controlled ventilation input with a dead band, not for closed-loop control with tight limits.
* **Multi-room retrofit.** LoRaWAN's star topology is a good fit: one gateway covers a floor. Keep the devices at least a metre apart so the BLE configuration sessions and the e-ink refresh timing do not collide.

### Troubleshooting

| Symptom                                      | Likely cause                                                                                       | Fix                                                                                               |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Device never joins                           | Band firmware does not match the gateway; OTAA keys mistyped; no coverage                          | Read FPort 5 band byte; confirm DevEUI/AppEUI/AppKey; press 5 s to rejoin; check gateway sub-band |
| Joins but no FPort 2 data                    | Only the status frame requested, or the interval is longer than expected                           | Send `26 01` for status; check `AT+TDC`; wait one interval                                        |
| CO₂ reads high on a new unit and drifts      | Not calibrated after shipping/storage                                                              | Run the button background calibration outdoors (§2.3.1) or `AT+CALCMD=2,400`                      |
| CO₂ reading slowly drifts upward over months | ABC disabled; sensor never sees fresh air                                                          | `AT+CALMOD=1` if fresh air is reachable; otherwise periodic target calibration                    |
| CO₂ alarm flags never set                    | Threshold not configured (0 = unset) or the interval is 20 min while the alarm polls once a minute | `AT+CO2ALARM=lo,hi`; check FPort 2 flag bits in the decoder                                       |
| Temperature alarm fires at the wrong end     | Limits swapped, or 100 used as a real limit                                                        | `AT+TEMPALARM=min,max`; 100 means "unset"                                                         |
| Datalog poll returns zeros                   | Window empty, or `PNACKMD=0` (datalog disabled)                                                    | Set `AT+PNACKMD=1`, sync time, re-poll the correct window                                         |
| Datalog timestamps wrong                     | No time sync (`SYNCMOD=0`) or server without v1.0.3 `DeviceTimeReq`                                | `AT+SYNCMOD=1`, use TTN v3/ChirpStack; or set the time with `AT+TIMESTAMP`                        |
| Screen stays on the logo                     | `AT+DISPLAY=1` left set                                                                            | `AT+DISPLAY=0` / downlink `1F 00`                                                                 |
| Screen blank after handling                  | Deep sleep after 5 rapid presses                                                                   | Press and hold the button until the joining screen                                                |
| Battery voltage falling fast                 | Short interval, alarm polling every minute, poor RF                                                | Raise `AT+TDC`, disable CO₂ alarm polling, check SF/ADR and gateway distance                      |
| Decoder shows negative or absurd temperature | Sign bit not handled                                                                               | Treat temperature as signed int16 (bit 15 = 1 → value − 65536)                                    |
| Pressure reads 10× too large or too small    | Using the pressure-unit flag incorrectly                                                           | `PRESSACC` flag is 0 → 10 Pa, 1 → 1 Pa; the FPort 2 field is 0.1 hPa per count                    |
| BLE configuration drops                      | BLE shuts down 60 s after the triggering activity                                                  | Press the button to wake BLE and reconnect                                                        |

### Frequently asked questions

**Do I have to calibrate the CO2-LE?** Yes. Dragino's FAQ answers this directly: the device "must be calibrated before its first use", and again after a factory reset or battery replacement.

**What is the accuracy in real terms?** ±(50 ppm + 3 % of reading): about ±62 ppm at 400 ppm, ±80 ppm at 1000 ppm and ±140 ppm at 3000 ppm. That is typical of a good indoor NDIR cell; it is not a reference-grade analyser.

**How many devices can report to one gateway?** LoRaWAN star capacity is a gateway/network-server question, not a product limit. At a 20-minute interval a CO2-LE is a very light LoRaWAN citizen; the limiting factor is usually gateway airtime and duty cycle.

**Can I read the CO2-LE from a phone?** Only for configuration: BLE is enabled for 60 s after a button press, a join or a power-on, and carries AT commands, not a mobile app dashboard. Data goes to the network server.

**Does the display need light to be readable?** No — it is a reflective e-ink panel that holds an image with no power; it is readable in ambient light and needs no backlight.

**How long do the batteries last?** Dragino quotes "more than 5 years" in §1.1 and "2 \~ 8 years" in §5.1 at a 20-minute uplink interval depending on signal. Alarms reduce it.

**What is the difference from the AQS01-L?** They are separate products: different sensor set, payload layout, command set and enclosure. Do not reuse the AQS01-L decoder on a CO2-LE.

**Does it work in a cold store or outdoors?** The device is rated −20…65 °C but the CO₂ cell only 0–50 °C at 0–85 % RH non-condensing, and there is no IP rating. Do not deploy it outdoors or in condensing environments.

**Can it switch a fan directly?** No. There is no relay or output; use the uplink alarm flag in a network-server integration to drive a separate actuator.

**What happens if the network is down?** With `PNACKMD=1` the device stores unacked readings and re-sends them (at \~10 s spacing) once an ACK is received again; `PNACKMD=0` means the readings are simply lost.

### Downloads and technical documents

| Resource                        | Link                                                                                                                                                                                     | Purpose                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Dragino CO2-LE documentation    | [wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/co2-le/) | Official article this guide is based on (§1–§10)                            |
| Dragino CO2-LE product page     | [dragino.com/products/water-air-quality-sensor/item/391-co2-le.html](https://www.dragino.com/products/water-air-quality-sensor/item/391-co2-le.html)                                     | Manufacturer product summary and updates                                    |
| CO2-LE payload decoder          | [github.com/dragino/dragino-end-node-decoder/tree/main/CO2-LE](https://github.com/dragino/dragino-end-node-decoder/tree/main/CO2-LE)                                                     | Official TTN/ChirpStack decoder                                             |
| CO2-LE firmware download        | [Dropbox firmware folder linked in §2.8](https://www.dropbox.com/scl/fo/o5v6j7qewlks12eso98kl/h?rlkey=v1ian3hmva65924j4h4n0yfz8\&dl=0)                                                   | Firmware images and change log                                              |
| Dragino AT commands (DLWS-005)  | [wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands/)                                                                       | General command reference shared by DLWS-005 nodes                          |
| Dragino battery-life calculator | [wiki.dragino.com/docs/lorawan-battery-life/](https://wiki.dragino.com/docs/lorawan-battery-life/)                                                                                       | Power-consumption analysis referenced by §5.1                               |
| Dragino OTA firmware guide      | [wiki.dragino.com/docs/lorawan-ota-firmware/](https://wiki.dragino.com/docs/lorawan-ota-firmware/)                                                                                       | LoRaWAN OTA update procedure                                                |
| Dragino downloads               | [dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                             | Datasheets, firmware and tools                                              |
| Dragino support                 | [support@dragino.com](mailto:support@dragino.com)                                                                                                                                        | Confirm calibration, band and firmware questions, Mon–Fri 09:00–18:00 GMT+8 |

### References and validation

* **Battery capacity wording conflicts.** §1.1 says "two ER18505 4000 mAh" batteries give "more than 5 years"; §1.3 lists "8000 mAh Li-SOCl₂ battery" and "Capacity: 4000 mAh × 2". Read the pack as two 4000 mAh cells in series; the "8000 mAh" wording is editorial, not parallel capacity.
* **Battery-life statements conflict.** §1.1 quotes "more than 5 years", §5.1 quotes "2 \~ 8 years depending on signal environment" at a 20-minute interval. The §5.1 figure is the operational one; treat the §1.1 claim as a best case.
* **Default uplink interval conflict.** §2.1 says the default is 20 minutes; the §3.3.1 `AT+TDC=?` example answers `30000 OK` (30 s). Read the live value from the device before planning airtime.
* **Time-sync default conflict.** §3.3.7's heading text says SYNCMOD is "set to 1 by default" while the §3.3.8 datalog section says `SYNCMOD=1 (Default)` is required — consistent — but the §3.3.7 command table also shows `AT+SYNCMOD=1` with "the default is zero time zone", which is a timezone statement, not a mode. Confirm with `AT+SYNCMOD=?` on the unit.
* **Band table wider than the order codes.** FPort 5 documents 14 band codes (adding KZ865, RU864, AS923-1/2/3, MA869) while §8 sells eight suffixes. The extra codes are firmware build identifiers, not orderable models.
* **Alarm example wording error.** §3.3.4's example comment reads "AT+CO2ALARM=400,0 // Alarm when humidity lower than 400" — "humidity" is a typo for CO₂. The command sets a low CO₂ alarm at 400 ppm.
* **Datalog flag legend is thin.** §2.6.3 labels both the "no ACK" record and the "poll reply" as "Poll Message Flag: 1"; the worked example uses `0x40` for a poll reply. Decode the flag as a bit field, not a single boolean.
* **No IP rating, no T90 response time, no calibration interval.** The article publishes none of these; do not infer them from the indoor enclosure.
* **Price coverage.** The 18 December 2026 workbook has one CO2-LE row (EXP-Tech, €87.90 ex-VAT, `CO2-LE-EU868`); IoT-Shop and Antratek rows are empty and the match is "single listing / not confirmed".

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino AQS01-L indoor CO₂ sensor](dragino-aqs01-co2-sensor.md) · [Dragino LHT65N temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [Dragino PB05-L push button](dragino-pb05-l-push-button.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
