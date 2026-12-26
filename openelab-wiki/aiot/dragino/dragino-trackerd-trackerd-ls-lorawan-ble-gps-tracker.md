---
description: >-
  Dragino TrackerD and TrackerD-LS LoRaWAN GPS/BLE tracker guide: GNSS and
  iBeacon positioning, FPort 2/3/4/5/6/7/9 payloads, AT commands, downlinks,
  motion and transport mode, alarm button, battery and
keywords:
  - Dragino TrackerD
  - TrackerD-LS
  - TrackerD LoRaWAN GPS tracker
  - TrackerD-LS solar tracker
  - TrackerD FPort 2 payload
  - TrackerD FPort 5 status
  - TrackerD AT commands
  - TrackerD downlink 0x01
  - TrackerD BLE iBeacon
  - TrackerD-LS battery solar
  - Dragino GPS tracker setup
  - TrackerD alarm mode
  - TrackerD transport mode
  - TrackerD TTN decoder
  - LoRaWAN asset tracker troubleshooting
---

# Dragino TrackerD and TrackerD-LS LoRaWAN GPS/BLE Trackers: Payload, AT Commands and Setup

{% hint style="info" %}
**Two tracker models on one page.** The **TrackerD** is the 1000 mAh USB-C rechargeable GPS/BLE tracker; the **TrackerD-LS** is the larger IP65 solar + 3000 mAh model with the same ESP32-PICO-D4, SX1276/78, GNSS and iBeacon architecture. Both are LoRaWAN 1.0.3 Class A and open source, but they are **different order codes** (`TrackerD-XXX` vs `TrackerD-LS-XXX`) with different batteries, enclosures, buttons and packing lists. TrackerD adds FPort 4 history and FPort 6/9 BLE frames; confirm which manual matches the unit you hold.
{% endhint %}

### What Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker is — and what it is not

The TrackerD family is Dragino's **open-source LoRaWAN asset tracker**: an ESP32-PICO-D4 microcontroller, a Semtech SX1276/78 LoRa transceiver, a GNSS receiver, a Bluetooth 4.2/BLE radio, a LIS3DH accelerometer, a GXHT3X temperature/humidity sensor and a piezoelectric buzzer. It targets logistics, vehicle, personnel and asset tracking where a LoRaWAN network already exists; the firmware rebuilds in the Arduino IDE and Dragino publishes source code and band-specific binaries.

**Two products, not two names for one box.** The **TrackerD** has a 1000 mAh Li-ion cell, a USB-C port for charging, configuration and firmware, a reset button and a separate red alarm button; it is 85 × 48 × 15 mm and about 50 g. The **TrackerD-LS** has a 3000 mAh cell plus an integrated solar panel, an IP65 enclosure, a single-button gesture set and a solar charging/programming cable. Both run LoRaWAN 1.0.3 Class A with OTAA, but their electrical, mechanical and packing details are not interchangeable.

**Positioning modes.** `SMOD` selects GPS only (factory default), BLE only, or GPS/BLE hybrid. In GPS mode the tracker fixes latitude and longitude as 32-bit signed integers divided by one million and sends battery, alarm, movement and optional temperature/humidity flags. In BLE mode it scans Apple iBeacon advertisements, optionally filters UUIDs with `BLEMASK`, and reports the strongest beacon (FPort 6) or up to 40 beacons (FPort 9, firmware 1.4.7+). Hybrid mode tries BLE first and falls back to GNSS.

**Alarm and transport behaviour.** Holding the red button for more than 5 seconds on TrackerD enters SOS/alarm mode: buzzer, an immediate packet and a GPS packet, then 60 packets at one-minute intervals with the alarm flag set. Exit by downlink `02 01` or ten fast presses. Transport mode (`AT+INTWK=1`) reports every 5 minutes while the accelerometer detects motion and every 20 minutes when stationary; `PT` sets the threshold; `AT+PM=1` adds step counting and `AT+FD=1` fall detection.

**What it is not.** Neither model is a certified personal emergency device, a cellular tracker, a Wi-Fi positioning tag or a vehicle telematics unit. There is no display, no local geofencing, no gateway and no guaranteed indoor GNSS fix. The BLE scanner reads iBeacon advertisements, not generic BLE sensors; the internal temperature/humidity readings are reference values that Dragino says read 1–2 °C high while charging and 5–20 % low in humidity. The alarm button and buzzer are local aids, not a monitored rescue service.

### Variant, probe and order-code matrix

| Variant                    | Order code                                                                      | Power                           | Enclosure / mounting                                  | Distinctive features                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------- | ------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| TrackerD                   | `TrackerD-EU433`, `-EU868`, `-IN865`, `-KR920`, `-AS923`, `-AU915`, `-US915`    | 1000 mAh Li-ion, USB-C charging | 85 × 48 × 15 mm, 50 g, handheld; no IP rating printed | Red alarm button, reset button, buzzer, FPort 4 history, FPort 6/9 BLE frames                                           |
| TrackerD-LS                | `TrackerD-LS-EU433`, `-EU868`, `-IN865`, `-KR920`, `-AS923`, `-AU915`, `-US915` | 3000 mAh Li-ion + solar panel   | IP65; solar charging and programming cable            | Motion/transport focus, solar panel, single-button wake/reset, external 4-pin charging/program port since hardware v1.4 |
| TrackerD-LS hardware v1.4+ | same order code                                                                 | solar + 3000 mAh                | added external 4-pin port; internal USB-C retained    | **Never connect the external 4-pin port and USB-C at the same time** — Dragino warns the board can be damaged           |

The `XXX` suffix sets the band (EU433, EU868, IN865, KR920, AS923, AU915, US915) and the radio image must match it. The status frame's band list is longer than the order table — it also carries KZ865, RU864 and AS923-1/-2/-3 — so treat the status byte as authoritative for the loaded image. Firmware is model-specific: do not cross-flash, the partition layout changed above v1.4.1 and a four-file upgrade is required. No mains-powered, cellular or IP67 variant exists, and there is no external probe connector. Both models are separate rows in the 18 December 2026 retail workbook; do not substitute the LS for a handheld TrackerD without checking that the IP65 housing, single button and solar behaviour suit the installation.

### Official specifications

| Subsystem             | TrackerD                                                                          | TrackerD-LS                                                                               |
| --------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| MCU                   | Espressif ESP32-PICO-D4, 32 MHz                                                   | Espressif ESP32-PICO-D4, 32 MHz                                                           |
| Flash / RAM           | 4 MB SPI flash, 448 KB RAM, 520 KB EEPROM (manual wording)                        | 4 MB SPI flash, 448 KB RAM, 520 KB EEPROM                                                 |
| Radio                 | SX1276/78, 862–1020 MHz HF band, LoRaWAN 1.0.3                                    | SX1276/78, 862–1020 MHz HF band, LoRaWAN 1.0.3                                            |
| RF                    | +20 dBm max, +14 dBm high-efficiency PA, −148 dBm sensitivity, 168 dB link budget | same                                                                                      |
| Bluetooth             | Bluetooth 4.2 BR/EDR and BLE                                                      | same                                                                                      |
| GNSS                  | GPS/GNSS receiver, `FTIME` default 150 s, `PDOP` default 2.0                      | same                                                                                      |
| Sensors               | LIS3DH accelerometer, GXHT3X temperature/humidity, buzzer                         | accelerometer and motion detection; internal T/H sensor not listed in the LS feature list |
| Supply                | 5 V USB or internal 1000 mAh Li-ion                                               | 2.5–3.6 V system, 3000 mAh Li-ion + solar panel                                           |
| Sleep / TX current    | 200 µA sleep; 125 mA @ +20 dBm, 44 mA @ +14 dBm; tracking max 38 mA               | 60 µA sleep; 125 mA @ +20 dBm, 44 mA @ +14 dBm; tracking max 38 mA                        |
| Operating temperature | −40…+60 °C                                                                        | −15…+60 °C                                                                                |
| Dimensions / weight   | 85 × 48 × 15 mm, 50 g                                                             | not printed in §1.2/§9 (dimensions and weight fields are blank)                           |
| Ingress rating        | not stated                                                                        | IP65                                                                                      |
| Configuration         | USB-C serial at 115200 baud, AT commands, LoRaWAN downlinks                       | USB-C or external 4-pin serial, AT commands, LoRaWAN downlinks                            |

**Radio and GNSS caveats.** The “168 dB link budget” is the SX1276 datasheet sum of +20 dBm output and −148 dBm sensitivity, not a measured link through a building. The 862–1020 MHz range is the chip range; the firmware image is band-specific. The GNSS receiver runs only during a positioning attempt unless `AT+FTIME=0` keeps it powered (up to 50 mA, unsuitable for battery-only use). Below about 2.84 V the location field is filled with `0x0FFFFFFF`. The accelerometer threshold is an arbitrary register value, so choose `PT` experimentally.

### Specifications the manual does not publish

The manuals leave design quantities unstated: no measured GNSS cold/hot-start time, no average current for a fix-and-uplink cycle, no LIS3DH full-scale range for the motion threshold, no buzzer sound-pressure level, no IP rating for the standard TrackerD, no battery-life table beyond Dragino's calculator, and no BLE sensitivity, antenna gain or scan duty cycle. TrackerD-LS §1.1 calls the battery “3000 mA”; it is almost certainly 3000 mAh.

The TrackerD-LS packing section prints empty “Device Size: mm” and “Weight: g” fields, and neither manual states the solar panel's wattage, charging current or whether it charges through the external port; §2.14 only says the 4-pin port includes charging and must not be used with USB-C at the same time. No battery-life estimate is given for the alarm mode's 60 one-minute packets, and no minimum satellite count is stated for a valid fix. Confirm these values with Dragino before committing to a battery-life or outdoor specification.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook lists both trackers at EU868 prices. Prices are snapshots and retailer VAT treatment differs; confirm the band suffix and included cable before comparing.

| Retailer | TrackerD | TrackerD-LS | Notes                                                                  |
| -------- | -------- | ----------- | ---------------------------------------------------------------------- |
| IoT-Shop | €59.38   | €60.57      | EU868 listings; prices shown VAT-inclusive                             |
| Antratek | €58.91   | €71.34      | EU868; check whether the LS solar-charging/program cable is in the box |
| EXP-Tech | €40.00   | €44.10      | EU868; prices exclude VAT                                              |

The workbook has no rows for spare batteries, solar panels, mounting straps or the 4-pin cable. Neither tracker is a gateway. A low street price for the standard TrackerD should be checked against the 1000 mAh cell and USB-C port — the TrackerD-LS has a larger solar housing and a different single-button workflow, so the two listings are not substitutes.

### The official illustrations: what each figure shows

![Dragino TrackerD LoRaWAN GPS and BLE tracker](https://wiki.dragino.com/assets/images/image-20230213110119-1-034b2f5c9035d080b71dc6bd6cec41bf.png)

_The TrackerD handheld tracker: ESP32-PICO-D4, SX1276/78 LoRa radio, GNSS, BLE, accelerometer, temperature/humidity sensor, buzzer and red alarm button in an 85 × 48 × 15 mm enclosure. Source: Dragino TrackerD §1.1._

![TrackerD OTAA keys and label](https://wiki.dragino.com/assets/images/image-20230213110214-2-034b2f5c9035d080b71dc6bd6cec41bf.png)

_The label sticker with the DevEUI, AppEUI and AppKey is the source of truth for OTAA registration; photograph it before installation. Source: Dragino TrackerD §2.2._

![TrackerD network architecture with gateway and TTN](https://wiki.dragino.com/assets/images/image-20230426085815-1-2d08515ad171ffeaa78fda6161717b08.png)

_The reference architecture uses an LPS8N gateway to carry TrackerD uplinks to TTN v3; the gateway is a separate product. Source: Dragino TrackerD §2.2._

![TrackerD activation button by the USB-C port](https://wiki.dragino.com/assets/images/1664502835802-546-60480cde2f5dc4824b1268bb33665600.png)

_Pushing the reset button wakes the tracker and starts the OTAA join; the status frame then reports model 0x13 and the loaded band. Source: Dragino TrackerD §2.2._

![TrackerD FPort 5 device status frame](https://wiki.dragino.com/assets/images/1665301570342-765-2435827ec2ac5e5fb1dfff84739a7b0c.png)

_FPort 5 status: sensor model, firmware, band, sub-band, battery, SMOD and status flags (manual example 13014001FF0FA24002). Source: Dragino TrackerD §2.4.1._

![TrackerD FPort 2 GNSS temperature and humidity layout](https://wiki.dragino.com/assets/images/1665301636888-168-a47e857da4b2e5786cb617560b80610f.png)

_The 15-byte FPort 2 frame and the 23-byte layout introduced for firmware 1.5.4, including speed and course. Source: Dragino TrackerD §2.4.2._

![TrackerD latitude and longitude signed example](https://wiki.dragino.com/assets/images/1664502116362-706-cf9ae288939b52f0df7e12914c8d24ec.png)

_Worked coordinate example: 0x02863D68 = 42.351976°, 0xFAC29BAF = −87.909457° after the signed 32-bit division by 1,000,000. Source: Dragino TrackerD §2.4.2._

![TrackerD FPort 4 history payload](https://wiki.dragino.com/assets/images/1665301687277-443-10a7d9105320fef600b02c91008fc028.png)

_The 15-byte history frame stores latitude, longitude and a year/month/day/hour/minute/second timestamp for later resend. Source: Dragino TrackerD §2.4.4._

![TrackerD strongest iBeacon FPort 6 payload](https://wiki.dragino.com/assets/images/image-20221009160309-2-46ab79fd5a84b911c03dada8f4d4fee4.png)

_FPort 6 reports UUID, major, minor, measured power, RSSI, alarm/battery and flag from the strongest iBeacon. Source: Dragino TrackerD §2.4.5._

![TrackerD alarm status frame](https://wiki.dragino.com/assets/images/1664502425687-834-188ce6ea75788dfac5e979eae89373ce.png)

_The FPort 7 alarm frame introduced in firmware 1.4.4 sets the alarm bit and reports battery, mode and LED state in three bytes. Source: Dragino TrackerD §2.4.6._

![TrackerD multiple iBeacon FPort 9 payload](https://wiki.dragino.com/assets/images/image-20230302145315-1-d3fc8afa97c0e8b34cefc17700629e30.png)

_FPort 9 carries up to 40 major/minor/RSSI groups followed by battery and flag; the decoder must use the payload length. Source: Dragino TrackerD §2.4.7._

![TrackerD button functions](https://wiki.dragino.com/assets/images/1664502649601-895-a9f6849fa15d9d12b4de543521f0fd14.png)

_The red button enters alarm mode, exits alarm on ten fast presses, and the reset button wakes the unit; deep sleep is shipped from the factory. Source: Dragino TrackerD §2.12._

![TrackerD USB-C serial console at 115200 baud](https://wiki.dragino.com/assets/images/image-20230213110506-3-2a03e04e2a98b05e14171492827436a9.png)

_The USB-C port exposes the AT command console at 115200 baud and is also used for charging and firmware upload. Source: Dragino TrackerD §3.1._

![TrackerD-LS solar tracker and charging cable](https://wiki.dragino.com/assets/images/1664503022490-662-3768fdf573831f9e425b9381294e09be.png)

_The TrackerD-LS adds a 3000 mAh Li-ion cell, solar panel and IP65 housing; hardware v1.4 adds an external 4-pin charging/program port. Source: Dragino TrackerD-LS §1.5._

### Package contents, power, buttons and wake-up

**TrackerD package:** one tracker, one USB recharge/program cable, and the printed label carrying DevEUI, AppEUI/JoinEUI and AppKey. **TrackerD-LS package:** one tracker and one solar charging/program cable; dimensions and weight are left blank in the manual. No gateway, antenna pigtail, mounting strap or SIM card is included. Both units ship in deep sleep to prevent accidental button presses in transit.

**TrackerD buttons (§2.11–§2.12).** **RESET** (beside USB-C) reboots the unit, exits alarm mode and triggers a re-join. **RED** handles alarm and sleep: hold it for more than 5 seconds to send an SOS, press it 10 times quickly to exit alarm, or hold it for 10 seconds then press three times for deep sleep (CPU and peripherals off, no LoRa activity; RESET wakes it). `AT+SLEEP` is also available. LED: fast green blink is a join request, steady green for 5 s is join success, blue flashes while fixing, two green or red blinks mean a fix succeeded or failed. `AT+LON` controls most LEDs and `AT+BEEP` disables the buzzer on v1.4.6+.

**TrackerD-LS buttons and charging (§2.11–§2.14).** One button: hold it for more than 5 seconds to restart or wake the unit, or press it five times quickly for deep sleep. Hardware v1.4 adds an external 4-pin charging and serial port alongside the internal USB-C port. **Do not connect the external 4-pin cable and the USB-C cable at the same time** — the board may be damaged. If the LS LED does not respond when a button is pressed, §7.9 says the battery may be in protection mode: expose the solar panel to direct sunlight, then retry.

**First power-on.** Charge the unit, register the OTAA keys in the network server, then wake the tracker near a gateway. The first uplink is FPort 5 status, followed by the periodic position frame; status repeats every 12 hours. If the unit does not join, check the band suffix and firmware image before disturbing the keys.

### Uplink payloads: each FPort, byte layout and worked decodes

The payload is **not one universal frame**. Decode on FPort first, then on length. The examples below are the manual's hexadecimal examples, re-parsed field by field so a decoder or dashboard can be checked against them.

### FPort 5 — device status (first uplink, then every 12 hours; request with `23 01`)

| Bytes | 1            | 2        | 1    | 1        | 2       | 1      | 1      |
| ----- | ------------ | -------- | ---- | -------- | ------- | ------ | ------ |
| Field | Sensor model | Firmware | Band | Sub-band | Battery | `SMOD` | Status |

The manual's example `13 01 40 01 FF 0F A2 40 02` decodes as model `0x13` (TrackerD), firmware `0x0140` = v1.4.0, band `0x01` = EU868, sub-band `0xFF` (unused outside US915/AU915), battery `0x0FA2` = 4002 mV, `SMOD = 0x40`, status `0x02`. Band codes run from `01` EU868 to `08`–`0A` AS923-1/2/3 and include KZ865 and RU864. `SMOD` packs the mode, GPS and BLE bits; the status byte packs `PNACKMD`, LED (`LON`) and transport-mode flags.

### FPort 3 — default real-time GNSS frame (11 bytes)

| Bytes | 4        | 4         | 2               | 1    |
| ----- | -------- | --------- | --------------- | ---- |
| Field | Latitude | Longitude | Alarm & battery | Flag |

Latitude and longitude are signed 32-bit big-endian integers divided by 1,000,000. The manual's FPort 2 example `02 86 3D 68 FA C2 9B AF 4B 45 60 02 02 01 1A` starts with latitude `0x02863D68` = 42.351976° and longitude `0xFAC29BAF` = −87.909457° (sign bit set). The 16-bit alarm/battery word `0x4B45` has bit 14 as the alarm, `(0x4B45 & 0x4000) >> 14 = 1`, and the lower 14 bits `0x0B45` = 2885 mV. Below about 2.84 V both coordinates become `0x0FFFFFFF`, a sentinel and not a location; if no fix is obtained within `FTIME` they are all zero.

### FPort 2 — GNSS plus temperature and humidity (15 bytes; 23 bytes from firmware 1.5.4)

The 15-byte layout is latitude (4), longitude (4), alarm & battery (2), flag (1), humidity (2), temperature (2). Firmware 1.5.4 adds speed (4) and course (4) before the alarm word, giving 23 bytes; the manual calls the frame 15 bytes in one paragraph and 23 in the next, so confirm the firmware before writing a fixed-length parser. `AT+SMOD=1,0,0` enables the on-board T/H values. Worked words: temperature `0x0202` = +5.14 °C, `0xF11A` = −38.14 °C; humidity `0x0230 / 10 = 56 %`.

### FPort 4 — stored history GNSS (15 bytes; TrackerD)

With `PNACKMD=1` the tracker waits for an ACK, marks non-acknowledged records and, after network recovery, sends stored payloads at 10-second intervals. The frame is latitude (4), longitude (4), year, month, day, hour, minute and second (1 each) — not a Unix timestamp. US915/AU915 DR0 accepts only 11-byte payloads, so a 15-byte history frame can appear as NULL until ADR raises the data rate. There are 273 datalog entries by default.

### FPort 6 / FPort 9 — BLE iBeacon frames (TrackerD)

FPort 6 carries the strongest beacon: UUID (16), major (4), minor (4), measured power (4), RSSI (2), alarm & battery (2) and flag (1). FPort 9 (firmware 1.4.7+) carries up to 40 groups of major (2), minor (2) and RSSI (1), then alarm & battery (2) and flag (1); the count is variable, so the manual gives no fixed decoder, and the field widths differ from FPort 6. `BLEMASK` filters beacons by a 6–10-byte UUID substring.

### FPort 7 — alarm status (firmware 1.4.4+)

The three-byte frame is alarm & battery (2) plus `MOD`/`LON` (1). The decoder takes `(bytes[0] & 0x40)` for alarm, `((bytes[0] & 0x3f) << 8 | bytes[1]) / 1000` for volts, `bytes[2] & 0xC0` for mode and `bytes[2] & 0x20` for the LED flag — a different bit arrangement from the FPort 2 word, so do not reuse one parser for both.

### Decoder warnings

Use the Dragino decoder repository as the baseline with the matching firmware folder, keep raw hex and FPort in the server log, and never let one FPort's decoder consume another FPort's bytes. Signed coordinates, the 14-bit battery mask, the 2.84 V cutoff and the all-zero/all-`0F` sentinels most often produce a plausible-looking wrong result: reject a latitude of 0.000000 or `0x0FFFFFFF` in the uplink rule rather than plotting it at the equator or at 268°.

### Configuration: AT commands, downlinks and the two configuration paths

Configuration is available over the USB-C (TrackerD) or USB-C/external 4-pin (TrackerD-LS) serial console at **115200 baud** with the §3 AT command set, or remotely through LoRaWAN downlinks. The AT commands are the same family on both models except where the LS manual omits a function. A downlink is delivered only after the next Class A uplink.

| Function                      | AT command                | Downlink payload           | Notes                                                               |
| ----------------------------- | ------------------------- | -------------------------- | ------------------------------------------------------------------- |
| Periodic interval             | `AT+TDC=300000`           | `01 00 01 2C`              | milliseconds; 300000 = 5 min                                        |
| Alarm packet interval         | `AT+ATDC=60000`           | `B1 00 00 3C`              | default 60 s; 60 alarm packets ≈ one hour                           |
| Transport-mode interval       | `AT+MTDC=300000`          | `03 00 01 2C`              | interval while motion is detected                                   |
| Exit alarm                    | no AT command             | `02 01`                    | server-side exit; ten red-button presses also exit                  |
| LEDs / buzzer                 | `AT+LON=0/1`, `AT+BEEP=1` | `AE 00` / `AE 01`, `B9 01` | buzzer on v1.4.6+                                                   |
| Transport mode                | `AT+INTWK=0/1`            | `AF 01`                    | default off                                                         |
| Positioning mode              | `AT+SMOD=aa,bb,cc`        | `A5 aa bb cc`              | `aa` 1 GPS / 2 BLE / 3 hybrid; `bb` T/H enable; `cc` BLE frame type |
| Max GNSS fix time             | `AT+FTIME=150`            | `AA 00 96`                 | seconds; 0 keeps GPS always powered                                 |
| PDOP threshold                | `AT+PDOP=2.5`             | `AD 00 19`                 | tenths: 25 decimal = 0x19                                           |
| Confirmed mode                | `AT+CFM=0/1`              | `05 01`                    | confirmed uplinks when enabled                                      |
| Poll non-ACK records          | `AT+PNACKMD=1`            | `34 01`                    | enables datalog/history recovery                                    |
| BLE UUID mask                 | `AT+BLEMASK=123456`       | `B2 …`                     | 6–10 byte mask; `0` disables                                        |
| Motion threshold              | `AT+PT=14` or `41`        | `B4 14` / `B4 29`          | smaller = more sensitive; 14 car, 41 walk                           |
| AT window / channel mode      | `AT+ATST=15`, `AT+CHE=1`  | `B5 0F`, `24 01`           | console seconds; US915/AU915 LMIC mode                              |
| Step counter / fall detection | `AT+PM=1`, `AT+FD=1`      | `B6 01`, `B7 01`           | v1.4.5+; high power; recommended `PT` 50–70                         |
| Alarm long-press time         | `AT+EAT=2`                | `BA 02`                    | seconds, 0–10 s, v1.4.6+                                            |

**Reading the command set.** `AT+TDC` and `AT+MTDC` take milliseconds, `AT+FTIME` is seconds, and `AT+PDOP` and `AT+EAT` are tenths (`0x19` = 25 → 2.5). `SMOD` has three comma-separated values in the AT form but one packed byte in the status frame, and `AT+SMOD=1,0,0` is described both as “GPS+ BAT+ State+Tem\&Hum” and as enabling the on-board T/H values — `bb = 0` enables T/H, the opposite of a naive “0 disables” reading.

**Downlink ports.** The tracker accepts downlinks on any FPort. LS §7.10 recommends avoiding the uplink ports and suggests FPort 1, 4, 6 or above 7; because FPort 4 is the history uplink on the standard TrackerD, pick one downlink port and document it. There is no dedicated acknowledgement unless the server sends a confirmed downlink.

**Alarm and transport procedure.** To test the alarm, hold the red button for more than 5 seconds, watch the LED and buzzer, let one or two one-minute packets arrive, then send `02 01`. For transport mode set `TDC` to the stationary interval (20 min default), `MTDC` to 5 min, a `PT` that does not trip on vibration, enable `INTWK=1` and observe both states. On firmware before v1.4.1, enabling transport mode with TDC < MTDC set `TDC` to `4294947296`; upgrade or keep TDC above MTDC.

**Firmware and band.** Download the band-specific binary, set the Arduino compile environment and use the ESP32 Flash Download Tool. Upgrading above v1.4.1 requires all four partition files; a missing one can cause a boot loop, an always-green LED or `flash read err`. If the keys read `ff ff ff ff`, run `AT+FDR`, restore `DEUI`, `APPEUI` and `APPKEY` from the label, then set `PDOP` and `FTIME` again. `AT+CFG` shows the configuration.

### Downloads and technical documents

| Resource                          | Link                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------ |
| TrackerD documentation            | https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/trackerd/    |
| TrackerD-LS documentation         | https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/trackerd-ls/ |
| Decoder repository                | https://github.com/dragino/dragino-end-node-decoder/tree/main/                       |
| Dragino downloads / firmware      | https://www.dragino.com/downloads/                                                   |
| Battery-life calculation          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                         |
| LoRaWAN OTA / image upgrade guide | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/      |
| Firmware and hardware source      | see the “Firmware in Bin format” and “Hardware Source” links in each manual §11      |

The manuals link to the decoder repository at its root; open the TrackerD or TrackerD-LS folder rather than assuming one generic file. Firmware is band-specific and the TrackerD-LS partition layout differs from the standard TrackerD. Keep the four-file ESP32 upgrade set with the release notes; a one-file “firmware.bin” update is not the documented full upgrade.

### Frequently asked questions

**Why does the tracker show no uplinks after power-on?** It ships in deep sleep. Wake TrackerD with its RESET button, or hold the TrackerD-LS button for more than 5 seconds (five fast presses enter sleep). Register the OTAA keys before waking it near the gateway.

**How do I join TTN v3?** Create an application, add the end device manually with LoRaWAN 1.0.3, OTAA and the correct frequency plan, paste the label keys, attach the decoder, then wake the tracker. The first frame on FPort 5 is status; position frames follow on schedule.

**Which FPort should I decode?** FPort 5 status, FPort 3 the default 11-byte GNSS frame, FPort 2 GNSS plus temperature/humidity, FPort 4 stored history, FPort 6 the strongest iBeacon, FPort 7 alarm status, FPort 9 multiple beacons. Decode by FPort and length, not by length alone.

**Why is my latitude 268.435455 or 0?** `0x0FFFFFFF` is the low-battery sentinel (below 2.84 V) and all-zero coordinates mean the fix timed out after `FTIME`. Check battery voltage, antenna sky view, `FTIME` and `PDOP`; these are not valid positions.

**What is the default interval and how do I change it?** `TDC` defaults to 20 minutes (1200000 ms). Set a new period with `AT+TDC=…` or downlink `01` plus a 4-byte value in ms. `MTDC` (default 5 minutes) applies while transport mode sees motion.

**How do I exit alarm mode?** Send downlink `02 01`, or press the red button quickly ten times. The alarm sends an immediate packet and then 60 one-minute packets; the flag remains set until exit. `AT+BEEP=0` silences the buzzer without ending the alarm.

**What does `PNACKMD=1` do?** The tracker waits for an ACK, stores non-acknowledged messages, resends them after network recovery and enables the 273-entry history. On US915/AU915 DR0 a 15-byte frame may be rejected; raise the data rate first.

**Why does the LED stay green after an upgrade?** A missing partition above v1.4.1 is the documented cause. Flash all four files, erase the correct regions and run `AT+FDR`; if the keys become `ff…`, restore them from the label.

**Which model do I have?** The FPort 5 model byte is `0x13`. TrackerD: red alarm button, reset button, 1000 mAh cell, USB-C. TrackerD-LS: solar panel, IP65 housing, 3000 mAh cell and a single main button.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker is a LoRaWAN 1.0.3 **Class A** tracker. It transmits GNSS or iBeacon position frames and opens its receive windows only after an uplink, so every downlink command must wait for the next periodic transmission.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker the receiver sensitivity is quoted down to 148 dBm and the maximum LoRa transmit power is +20 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `trackerd-gps`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Both models ship in deep sleep. Press the reset button once (TrackerD) or hold the button for more than 5 seconds (TrackerD-LS) to wake the tracker before joining; the exact gesture is a common cause of "no join".

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

TrackerD uses FPort 5 for status, FPort 3 for the default 11-byte GPS frame, FPort 2 for GNSS + temperature/humidity, FPort 4 for stored history (TrackerD), FPort 6 for the strongest iBeacon, FPort 7 for alarm status and FPort 9 for multiple iBeacons. The decoder must branch on FPort and length. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default periodic interval is 20 minutes (`TDC = 1200000 ms`); transport mode drops to 5 minutes while motion is detected. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

Alarm thresholds and datalog settings are separate from the periodic interval. Set thresholds from the actual process requirement and the sensor accuracy, not from a round number. For example, a soil-moisture alarm set at 30 % should account for the probe's stated accuracy and for the difference between mineral soil and the calibration medium. Datalog is useful when coverage is intermittent, but it only records when the feature is enabled and synchronised; the device cannot recover samples from a period when it was asleep without a time reference. The manual's datalog section explains the `SYNCMOD`, `PNACKMD`, timestamp and poll commands for each model.

#### Step 6 — Queue one downlink and confirm the return path

Class A downlinks are delivered after an uplink. Queue a harmless read-only request first — for example a request for device status or the current transmit interval — and watch the next uplink in the server's gateway or device log. Do not begin with a factory-reset or calibration command. If the request is accepted, the device replies on the documented port with the configured format. This proves both the downlink path and the server-side scheduling before you change anything that affects measurements.

For a first write test, change the interval to a temporary bench value, wait for the response, then restore the intended value. Record the exact payload you sent. If nothing arrives, check that the network server is scheduling the downlink in a Class A receive window and that the device is actually uplinking; a queued downlink is not transmitted by the gateway until the node's receive window opens.

#### Step 7 — Move to the installation site and repeat the acceptance check

After the bench join, move the node to its service location with the antenna orientation and probe depth intended for production. Trigger a manual uplink if the model supports it or wait for the scheduled one. Compare RSSI and SNR with the bench values, confirm the join survives the move (or that the gateway sees the new uplink), and verify that the payload still decodes. If the node is outside coverage, fix the antenna height, gateway placement or external antenna before changing the sensor configuration. A calibration or alarm change cannot repair a weak RF link.

#### Step 8 — Archive the asset record

Record the model, order code, band, DevEUI, join mode, frequency plan, firmware version, install date, gateway, antenna type, probe serial or type, calibration date, uplink interval, alarm thresholds, datalog status and battery type. Attach the commissioning payload and the photos of the label and enclosure. This record is what makes a later replacement possible without rebuilding the network registration from memory.

### Power, airtime and link-budget worked examples

The figures in this section are **worked engineering examples**, not manufacturer measurements. They show how to use the published numbers and where a design decision depends on assumptions the manual does not supply. The official battery-life guide is linked under **Downloads and technical documents**; use it for the manufacturer's own load model.

#### Worked example 1 — power and energy sanity check

The **TrackerD** has a 1000 mAh Li-ion cell and the **TrackerD-LS** a 3000 mAh Li-ion cell plus a solar panel. Dragino quotes sleep currents of 200 µA (TrackerD) and 60 µA (LS), transmit currents of 125 mA at +20 dBm or 44 mA at +14 dBm, and “tracking max 38 mA”. At 20-minute intervals there are 72 transmissions per day. If each transmission plus receive-window activity averages 100 mA for 2 s, that is `72 × 2 s × 100 mA = 4,000 mA·s = 1.11 mAh/day`; at 44 mA and 1.5 s it is about 0.37 mAh/day. The sleep load at 200 µA is `0.2 mA × 24 h = 4.8 mAh/day`, so sleeping dominates the budget before GNSS is added. A 60-second GPS fix at 38 mA adds `38 × 60 / 3600 = 0.63 mAh`; 72 such fixes would add about 45 mAh/day, which is why `FTIME` and motion-triggered reporting matter.

The LS solar panel's wattage is not printed. Do not multiply an assumed panel rating by peak sun hours and call it a battery-life guarantee: check the actual panel, latitude, shading, angle and the §7.9 protection behaviour. For the standard TrackerD, a 1000 mAh cell at a 5 mAh/day sleep budget is nominally hundreds of days only with no GNSS and no alarm; a realistic logistics duty cycle is much shorter. The Dragino battery-life calculator is the place to run the manufacturer's load model.

An alarm event is 60 one-minute packets. At 44 mA and 1.5 s that is `60 × 1.5 s × 44 mA = 3,960 mA·s = 1.1 mAh` plus GPS attempts and sleep; a multi-day SOS costs both radio energy and repeated fixes. Record the actual current in a bench test if the deployment depends on it.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +20 dBm maximum output and a receiver sensitivity of `148 dBm`. The arithmetic link budget is therefore:

`20 dBm − (148 dBm) = 168 dB` where the sensitivity figure is treated as a negative number.

These are SX1276/78 datasheet figures. The real end-to-end budget also depends on the antenna fitted, the ground plane of the small enclosure, the GNSS antenna sky view and the selected spreading factor; LoRaWAN ADR will usually choose a lower power than +20 dBm once a stable link exists. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `168 − 105.2 = 62.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The GNSS receiver is a separate consumer: a fix can take tens of seconds and tens of milliamps before the LoRa frame is sent. A tracker with excellent RF margin can still drain its battery by searching for satellites under a roof, so set `FTIME`, `PDOP` and the transport-mode thresholds for the actual mounting location.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The strongest battery levers are `TDC`/`MTDC`, `FTIME`, `PDOP`, `SMOD`, `BEEP`, `LON` and `PNACKMD`. Shorter intervals and BLE scans increase activity; a lower PDOP or longer `FTIME` increases GNSS time; `FTIME=0` keeps the GPS powered and is called high-consumption (up to 50 mA). Transport mode saves energy only after a trustworthy `PT` threshold is found. The LS solar panel is a power source, not a promise of indefinite operation: a shaded or dirty panel, a flat battery, a cold night or an alarm storm can leave the unit below the 2.84 V GPS cutoff. Clean the panel and verify it can recover from protection mode before relying on the LS outdoors.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                         |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                           |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 3 (default GPS), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                           |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                           |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                            |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                       |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                              |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                          |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The standard TrackerD uses a **1000 mAh Li-ion** cell charged through USB-C; the TrackerD-LS uses a **3000 mAh Li-ion** cell plus a solar panel. Do not open the enclosure or substitute a cell without the correct connector, protection circuit and charging current; LS §7.9 says a flat battery can enter protection mode and must be reactivated by exposing the solar panel to direct sunlight. Never connect the LS external 4-pin cable and USB-C simultaneously. Charge and store Li-ion packs within the manufacturer's temperature limits and dispose of them at a local battery-recycling point.

### Deployment scenarios

#### Vehicle or trailer tracking with transport mode

Fit the tracker where the GNSS antenna sees the sky and the accelerometer is rigidly coupled to the chassis. Register it as OTAA Class A, leave `TDC` at 20 minutes, set `MTDC` to 5 minutes and set `PT` so a parked vehicle does not trip motion but a moving one does. Use `FTIME=150` and `PDOP=7` for a fast open-sky fix. **Verify:** motion produces 5-minute frames, stationary periods return to 20 minutes, battery stays above 2.84 V, and the server rejects `0x0FFFFFFF`.

#### Indoor BLE positioning with iBeacons

Set `SMOD=2,0,1` (BLE only, strongest beacon) and `BLEMASK` to the 6–10 byte UUID fragment shared by the site's beacons. Map major/minor to rooms or zones, keep measured power consistent and record RSSI. The tracker reports UUID, major, minor, measured power, RSSI and battery; it does not solve a position by itself. Use FPort 9 only on firmware 1.4.7+ and keep the beacon count below 40 groups. **Verify:** the strongest UUID matches the mask, major/minor changes between zones, and lost beacons fall back to GNSS in hybrid mode.

#### SOS alarm for a lone worker

Hold the red button for more than 5 seconds, confirm the buzzer and LED, and let two alarm frames arrive. The tracker sends 60 one-minute packets unless the server exits with `02 01` or the user presses the button ten times. Treat it as a local alert: the server must raise a real alarm on the alarm bit, and the 60-packet cost belongs in the battery budget. **Verify:** the first packet has the alarm bit set, `02 01` clears it, and buzzer/LED behaviour matches §2.11–§2.12. Do not test on a live asset without notifying the responder.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                | Likely cause                                                                                                             | Fix                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tracker shows no LED or uplinks                        | Shipped in deep sleep, battery flat, or LS battery in protection mode                                                    | Wake with RESET (TrackerD) or long press (LS); charge; expose LS solar panel to direct sun per §7.9                                                                                                                                                                                  |
| OTAA join never completes                              | Wrong band image, unregistered keys, gateway region mismatch, or unit still in sleep                                     | Check FPort 5 band byte, re-enter label keys, verify gateway frequency plan, wake and reset                                                                                                                                                                                          |
| FPort 5 status appears but no position frames          | GPS indoors or obstructed, `FTIME` too short, PDOP too strict, battery below 2.84 V                                      | Move to open sky, set `FTIME=150` and `PDOP=7`, charge the battery, check for `0x0FFFFFFF` sentinel                                                                                                                                                                                  |
| Latitude/longitude look absurd                         | `0x0FFFFFFF` sentinel, all-zero timeout, signed 32-bit division missing, or speed/course example copied into coordinates | Reject sentinel values, decode signed 32-bit and divide by 1,000,000, use the FPort 3/2 table                                                                                                                                                                                        |
| TDC reads 4294947296                                   | Pre-v1.4.1 transport-mode bug when TDC < MTDC                                                                            | Upgrade firmware to v1.4.1 or later; keep TDC greater than MTDC                                                                                                                                                                                                                      |
| Alarm will not stop                                    | Downlink not delivered in a Class A window or wrong payload length                                                       | Wait for the next uplink, send `02 01`, or quickly press the red button ten times                                                                                                                                                                                                    |
| BLE frames show wrong beacons                          | UUID mask shorter than 6 bytes or mismatched, wrong `SMOD` cc value, decoder expecting the wrong count                   | Set a 6–10 byte `BLEMASK`, choose `SMOD=2,0,1` for strongest or `2,0,3` for multiple, use the matching decoder                                                                                                                                                                       |
| After firmware upgrade device loops or LED stays green | Missing partition file above v1.4.1; keys erased to `ff`                                                                 | Flash all four files, erase, run `AT+FDR`, restore label DevEUI/AppEUI/AppKey and recheck `PDOP`/`FTIME`                                                                                                                                                                             |
| TrackerD-LS does not charge or respond on serial       | External 4-pin cable and USB-C connected together, or battery protection                                                 | Disconnect one interface immediately; use only one charging path; expose solar panel to sunlight and retry                                                                                                                                                                           |
| No uplink and no gateway traffic                       | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                  |
| Join Requests visible but no Join Accept               | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                                 |
| Joined, but no sensor payload                          | Wrong FPort filter, decoder not attached, or device still in a configuration mode                                        | Allow the first scheduled uplink; check FPort 3 (default GPS), with status on 5; attach the product decoder; request status with downlink `23 01`, which returns the 8-byte FPort 5 frame; a fresh unit reports model `0x13`, firmware, band, sub-band, battery and positioning mode |
| Payload decodes to zero or impossible values           | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                                    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                                |
| Battery reading falls quickly                          | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                                 | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                   |
| Downlink never arrives                                 | Server queued it outside a Class A window, wrong port or malformed payload                                               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                      |
| Reading is plausible but drifts                        | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                             |
| Configuration lost after reboot                        | Command not saved, wrong downlink format, or firmware update reset defaults                                              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                    |
| Water ingress or condensation                          | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                        |
| Device will not respond to ACT                         | Battery protection (LS), depleted battery, or button gesture not held long enough                                        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                   |

### References and validation

This page was written from the Dragino Documentation Center article **TrackerD and TrackerD-LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/trackerd/ and https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/trackerd-ls/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino TrackerD / TrackerD-LS LoRaWAN GPS and BLE tracker was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

The reviewed manuals contain inconsistencies that matter for commissioning and decoder work. §1.2 calls the batteries “1000mA”/“3000mA Li-on” although the same sections say 1000 mAh and 3000 mAh; use mAh and confirm with Dragino. TrackerD §1.2 lists “EEPROM: 520 KB”, not a typical ESP32-PICO-D4 size — treat it as a copied spec. The FPort 2 discussion gives a 15-byte layout then a 23-byte layout “since 1.5.4”, while the screenshot and §2.4.2 heading still say 15 bytes. The humidity example writes `0x0230 / 10 = 560 ⇒ 56 %`; the word is 560 before scaling, so check the raw value. The speed and course examples label `0x000003D68` as 15750 m/s and `0x00000023` as 35°, neither of them plausible for a vehicle. The FPort 6 table gives major, minor and measured power as 4 bytes each, while FPort 9 gives major 2 bytes, minor 2 bytes and RSSI 1 byte. §2.12 calls the button RESET but some text and the alarm procedure refer to an “ACT” button. The FPort 5 `SMOD` bit layout and the three-argument `AT+SMOD` are described separately and the T/H polarity (`bb=0` enables) is easy to invert. US915/AU915 DR0 cannot carry the 15- or 23-byte FPort 2 frame; the manual itself says the server shows NULL. TrackerD-LS §1.2 lists 2.5–3.6 V and −15…+60 °C while the standard TrackerD lists 5 V USB and −40…+60 °C; do not apply one model's spec to the other.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
