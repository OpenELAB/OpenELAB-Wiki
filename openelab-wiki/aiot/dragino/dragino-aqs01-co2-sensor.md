---
description: >-
  Dragino AQS01-L LoRaWAN indoor CO₂ guide: FPort 2 CO₂, temperature, humidity
  and pressure decoding, FPort 5 status, FPort 3 datalog, SHT41 temperature
  scaling, ABC and button calibration, alarms, AT c
keywords:
  - Dragino AQS01-L
  - AQS01-L CO2 sensor
  - Dragino indoor air quality sensor
  - LoRaWAN CO2 sensor
  - AQS01-L payload decoder
  - AQS01-L FPort 2
  - AQS01-L FPort 5
  - AQS01-L datalog
  - AQS01-L calibration
  - NDIR CO2 sensor LoRaWAN
  - Senseair Sunrise LoRaWAN
  - SHT41 temperature sensor
  - AQS01-L AT commands
  - AQS01-L battery life
  - Dragino air quality sensor
---

# Dragino AQS01-L LoRaWAN Indoor CO₂ Sensor: Payload, Calibration, Datalog and Alarms

{% hint style="info" %}
**Exact model naming.** This page covers the **Dragino AQS01-L LoRaWAN indoor CO₂ sensor**, order code `AQS01-L-XX`, where `XX` is `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865` or `CN470`. It measures **CO₂, temperature, relative humidity and air pressure** and is powered by a replaceable **4000 mAh ER18505 Li-SOCl₂** cell. It is **not** the mains-powered, E-Ink **CO2-LE**, not a cellular NB-IoT product, and not a particulate-matter sensor. Every AQS01-L is LoRaWAN 1.0.3 Class A with BLE 5.1 configuration and wireless OTA.
{% endhint %}

### What the AQS01-L is — and what it is not

The AQS01-L is a battery-backed **LoRaWAN 1.0.3 Class A indoor air-quality node**. Its carbon-dioxide channel is a **Senseair Sunrise 006-0-0008 non-dispersive infrared (NDIR)** sensor with pressure compensation; the same 11-byte **FPort 2** uplink carries battery voltage, temperature, relative humidity, air pressure, CO₂ and an alarm-flag byte. The normal interval is **20 minutes**. OTAA keys are pre-loaded, and the device can be configured through Bluetooth 5.1, a UART console or LoRaWAN downlinks. It stores readings in flash for later retrieval on **FPort 3** and reports identity, firmware and band on **FPort 5**.

The intended applications printed by Dragino are **smart buildings and industrial monitoring/control** — classrooms, offices, meeting rooms, workshops and occupied plant rooms. It is an indoor product: the manual specifies **−20 to 65 °C** operation and gives **no enclosure IP rating**, so it must not be treated as a weatherproof outdoor sensor. The CO₂ core is specified over **0–50 °C and 0–85 % RH non-condensing**, a narrower window than the electronics. Keep the vents clear and avoid condensation on the optical bench.

It is **not** a particulate-matter (PM1.0/PM2.5/PM10), VOC, formaldehyde or combustible-gas sensor. It has no relay, no display, no analogue output and no mains supply. The mains-powered **CO2-LE** is a different product with an E-Ink display, and the product identifier `CO2-LE-EU868` in one retailer row must not be ordered as an AQS01-L. Unlike a simple temperature logger, its CO₂ alarm and one-minute alarm polling are explicitly called out by Dragino as a major battery-life penalty.

### Variant and order-code matrix

| Order code     | Radio                       | Power                                           | Notes                                                                                                 |
| -------------- | --------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `AQS01-L-XX`   | LoRaWAN 1.0.3 Class A, OTAA | Built-in 4000 mAh ER18505 Li-SOCl₂, replaceable | Single indoor enclosure; bands `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865`, `CN470` |
| `CO2-LE-EU868` | LoRaWAN, different family   | Mains-powered model                             | E-Ink display; **not an AQS01-L** and not covered by this page                                        |

Band is set by **firmware**, not by a hardware switch (§2.6): update the node with the matching band image before deployment. The reviewed order list contains the eight bands above; the published status decoder additionally recognises `KZ865`, `RU864`, `AS923-1` to `AS923-3`, `MA869` and, in the v1.3 decoder, `AS923-4`. Confirm the band in writing on the invoice and in the device status frame before installing a large batch.

### Official specifications

| Parameter                | Official value from the reviewed Dragino manual                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN                  | 1.0.3, Class A, OTAA; default periodic uplink 20 minutes                                                                    |
| Regional bands           | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2, §7); decoder also lists KZ865, RU864, AS923-1 to -4 and MA869 |
| Radio                    | 862–1020 MHz; up to +22 dBm; receiver sensitivity down to −139 dBm                                                          |
| Power                    | 4000 mAh Li-SOCl₂, non-rechargeable, replaceable ER18505; 2.5–3.6 V; self-discharge <1 %/year at 25 °C                      |
| Consumption              | Sleep 6 µA at 3.3 V; transmit 125 mA at 20 dBm or 82 mA at 14 dBm                                                           |
| Operating temperature    | −20 to +65 °C                                                                                                               |
| CO₂ sensor               | Senseair Sunrise 006-0-0008, NDIR; 400–5000 ppm (extended 10000 ppm); 0–50 °C, 0–85 % RH non-condensing                     |
| CO₂ accuracy             | 400–1500 ppm: ±(30 ppm + 3 % of reading); 1501–2500 ppm: ±75 ppm; 2501–5000 ppm: ±(30 ppm + 3 %)                            |
| Temperature              | bme280: −20 to 65 °C, ±1.0 °C typical, 0.1 °C resolution; hardware v1.2+ SHT41: −40 to 125 °C, ±0.2 °C, 0.01 °C             |
| Relative humidity        | bme280: 0–99.9 % RH, ±3 % RH at 20–80 %, 0.1 % resolution; hardware v1.2+ SHT41: ±1.8 % RH                                  |
| Air pressure             | bme280: 300–1100 hPa, ±1.0 hPa, 0.18 Pa resolution, ±1.0 hPa/year stability; used for CO₂ pressure compensation             |
| Configuration and update | BLE 5.1, UART AT console, LoRaWAN downlinks, wireless OTA; BLE shuts down after 60 s idle                                   |
| Datalog                  | Flash records with Unix timestamp; FPort 3; poll window and interval downlink                                               |
| Alarms                   | High/low CO₂ and temperature thresholds; separate minimum alarm-packet interval                                             |

### Specifications the manual does not publish

Several design-critical values are left blank or unstated. §8 prints **Device Size**, **Device Weight**, **Package Size / pcs** and **Weight / pcs** with empty values, so carton and mounting data must come from the shipping label. There is **no IP rating, enclosure material or flammability rating**, no CE/FCC/RoHS declaration and no published EMC or safety certificate. There is no CO₂ **warm-up time**, no calibration certificate or traceability statement for the supplied optical module, and no service life for the NDIR emitter. The datalog section gives the record format and the polling rate, but **not the flash capacity**, so the number of days that can be buffered is unknown.

The alarm chapter does not define hysteresis, delay, latching or behaviour for negative temperature thresholds, even though temperature is sent as a signed value. The temperature-alarm limit is encoded in **one byte per threshold**; the manual does not state how negative limits are represented. The battery sections give only a broad life statement and a link to Dragino's calculator — no profile for alarm duty cycle, join retries, low temperature, self-discharge curve or end-of-life voltage. The page also has no LED timing table beyond the activation and calibration gestures, and no explanation of how the pressure-compensation algorithm behaves if the sensor is used above the published 1100 hPa ceiling.

### Retailer claims versus the official manual

The comparison workbook contains four EU868 rows across IoT-Shop, Antratek and EXP-Tech. Antratek prices are shown with and without VAT; no currency conversion or VAT normalisation is applied to the other rows.

| Retailer | SKU in the workbook | Price as collected              | Official reading                                                 | Assessment                                           |
| -------- | ------------------- | ------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------- |
| IoT-Shop | `DG-AQS01-L`        | €83.18                          | AQS01-L indoor CO₂ sensor                                        | VAT basis not stated; €11.68 above EXP at face value |
| Antratek | `AQS01-L-EU868`     | €95.14 incl. / €79.95 excl. VAT | AQS01-L, EU868                                                   | €8.45 net above EXP's AQS01-L row                    |
| EXP-Tech | `AQS01-L-EU868`     | €71.50                          | AQS01-L, EU868                                                   | Lowest AQS01-L row in the workbook                   |
| EXP-Tech | `CO2-LE-EU868`      | €87.90                          | **CO2-LE, a different mains-powered product with E-Ink display** | Do not substitute for AQS01-L on price alone         |

No non-EU band row and no accessory row appears in the workbook. Because the model carries only a replaceable cell and no mains lead, a low price does not turn it into a different hardware revision: check that the photograph shows the vented AQS01-L enclosure with the top button and that the SKU ends in `-EU868`, not `CO2-LE`.

### The official illustrations: what each figure shows

![Dragino AQS01-L indoor LoRaWAN CO₂ sensor enclosure with top button and vent grille](https://wiki.dragino.com/assets/images/image-20240124134538-1-4aff6bd41b79a0cbeb63d2ce7f4d8c1b.png)

_The AQS01-L indoor enclosure: a vented wall/ceiling-mount housing with the registration label on top, a single button and status LED, and no external probe. The CO₂, temperature, humidity and pressure sensors are internal. Source: Dragino AQS01-L §1.1._

![AQS01-L in a LoRaWAN network with an LPS8v2 gateway, The Things Network and a dashboard](https://wiki.dragino.com/assets/images/image-20240124150425-1-4565024569d822d7db4580d8a2f972b7.png)

_The reference network: AQS01-L → LoRaWAN → LPS8v2 gateway → Internet → TTN → dashboard. This is the topology used in the OTAA walkthrough; any LoRaWAN 1.0.3 network server can take TTN's place. Source: Dragino AQS01-L §2.2._

![AQS01-L registration label with DevEUI, AppEUI, AppKey and serial number](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_The registration sticker prints DevEUI, AppEUI/JoinEUI, AppKey and SN beneath the warning "Registration Key, Please keep it safely". The photographed example is partly blurred; record the value from your own unit before mounting it. Source: Dragino AQS01-L §2.2._

![TTN v3 live data showing the AQS01-L FPort 5 device-status decode](https://wiki.dragino.com/assets/images/image-20240112094511-1-7b824f665f739e082f26cf9db8773c13.png)

_TTN v3 live data for an AQS01-L: the FPort 5 frame on DevAddr `26 0B 1C E9` decodes `BAT 3.576`, `FIRMWARE_VERSION 1.0.0`, `FREQUENCY_BAND EU868`, `SENSOR_MODEL AQS01-L` and `SUB_BAND NULL`, while the adjacent FPort 2 frame reports 544 ppm, 40.2 % RH, 1013.9 hPa and 24.8 °C. Source: Dragino AQS01-L §2.3.1._

![TTN v3 live data showing FPort 2 CO₂, temperature, humidity and alarm flags](https://wiki.dragino.com/assets/images/image-20240112094817-2-9548763309d3962e1c0464150902a54f.png)

_The FPort 2 decode on the same node: 560 ppm, 37.4 % RH, 1013.6 hPa and 25.4 °C, with `CO2H_flag`, `CO2L_flag`, `TEMPH_flag` and `TEMPL_flag` all false. The raw payload also exposes the 11-byte layout used by the decoder. Source: Dragino AQS01-L §2.3.2._

![Serial console list of ten AQS01-L datalog records with timestamps](https://wiki.dragino.com/assets/images/image-20240112095403-4-0692c4b4a47c9c13543656585bccdc2a.png)

_The flash log on a serial console after a read: ten records numbered 0001–0010, showing CO₂ rising to 994 ppm and falling again, with timestamps and battery voltage. Two rows show `1970/1/1` because the node had not yet received a valid network time; this is the failure mode to check before polling a datalog window. Source: Dragino AQS01-L §2.5.4._

### Package contents, packing and the ACT button

§8 lists a single item: **AQS01-L LoRaWAN Indoor CO₂ Sensor × 1**. Size and weight fields are blank. The replaceable ER18505 cell and the internal sensors are inside the sealed housing; no external probe, antenna kit, SIM or power supply is listed. The vents are part of the measurement path and must not be painted, taped or filled.

| Button gesture                                   | Documented behaviour                                 | What to expect                                                                                                                           |
| ------------------------------------------------ | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Press and hold 5 s                               | Activate the node                                    | Green LED fast-blinks five times; the node spends 3 s in OTA mode and then starts OTAA join; green solid for 5 s after a successful join |
| Press button                                     | Send an uplink; BLE becomes active                   | BLE closes after 60 s without a connection                                                                                               |
| Five quick presses                               | Put the node to sleep for CO₂ background calibration | Red LED solid for 5 s; no LoRaWAN activity                                                                                               |
| Three quick presses after a few minutes outdoors | Complete the button background calibration           | Blue LED solid for 5 s                                                                                                                   |
| Press and hold until green flashes               | Reset the device after calibration                   | Green flash confirms the reset                                                                                                           |

Shipping state is deep sleep with no LoRaWAN activity. §2.2 makes the 5-second activation explicit; it does **not** publish the 1–3-second short-press behaviour stated on some other Dragino pages. Do not press repeatedly while a join is in progress: a new activation restarts the join rather than accelerating it. Keep the button sequence and the LED colour in the commissioning record so a later service visit can distinguish an activation from a calibration.

### Uplink payload: FPort 2 sensor frames and FPort 5 device status

**Device status, FPort 5, 7 bytes.** Send downlink `0x26 01`; the node answers on FPort 5.

| Offset | Bytes | Field          | Decode                                                                                                                                                                                                                  |
| ------ | ----- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | Sensor model   | `0x37` for AQS01-L                                                                                                                                                                                                      |
| 1–2    | 2     | Firmware       | `0x0100` = v1.0.0; decoder prints `(byte1 & 0x0F).(byte2 >> 4).(byte2 & 0x0F)`                                                                                                                                          |
| 3      | 1     | Frequency band | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869; v1.3 decoder adds `0x0F` AS923-4 |
| 4      | 1     | Sub-band       | AU915/US915 `0x00`–`0x08`, CN470 `0x0B`–`0x0C`, other bands `0x00`; decoder prints `NULL` for `0xFF`                                                                                                                    |
| 5–6    | 2     | Battery        | Millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV; decoder converts to volts                                                                                                                                           |

**Sensor frame, FPort 2, 11 bytes.**

| Offset | Bytes | Field                 | Decode                                                  |
| ------ | ----- | --------------------- | ------------------------------------------------------- |
| 0–1    | 2     | Battery               | Millivolts; `0x0B45` = 2885 mV                          |
| 2–3    | 2     | Temperature           | Signed 16-bit; bme280 divide by 10, SHT41 divide by 100 |
| 4–5    | 2     | Humidity              | Unsigned, divide by 10; `0x018F` = 399 → 39.9 %         |
| 6–7    | 2     | Pressure              | Unsigned, divide by 10; `0x279B` = 10139 → 1013.9 hPa   |
| 8–9    | 2     | CO₂                   | Unsigned integer; `0x01FD` = 509 ppm                    |
| 10     | 1     | Alarm and sensor flag | See the bit map below                                   |

**Temperature test vectors.** Before hardware v1.2 the bme280 field is signed ÷10: `0x0105` → **26.1 °C**, `0xFF3F` → **−19.3 °C**. From hardware v1.2 the SHT41 field is signed ÷100: `0x0A32` → **26.10 °C**, `0xF876` → **−19.30 °C**. The scale is selected by **bit 4 of the flag byte**, not by payload length. A v1.0 TTN decoder divides every FPort 2 temperature by 10; use the v1.3 decoder (or patch the function) for a v1.2+ unit or the reading will be ten times too large.

**Flag byte, offset 10.** Bits 7–5 are reserved; **bit 4 = `SHT41_sensor`** (1 on hardware v1.2 and later); bit 3 = `TEMPL_flag`; bit 2 = `TEMPH_flag`; bit 1 = `CO2L_flag`; bit 0 = `CO2H_flag`. `TEMPL` means temperature below the low limit, `TEMPH` above the high limit, and the CO₂ bits follow the same convention. The manual's worked cases: with `AT+TEMPALARM=25,60`, a 23.1 °C reading sets `TEMPL_flag`; with `AT+CO2ALARM=400,2000`, a 2368 ppm reading sets `CO2H_flag`.

### Datalog: FPort 3 records, timestamps and the 0x31 poll

The datalog is intended to recover samples when the LoRaWAN link is down. Every sample is stored, and the node requests an ACK for each upload. If no ACK arrives it marks the record **NONE-ACK** and keeps it; after a later uplink is acknowledged, it resends stored records at **10-second intervals**. It sends in CONFIRMED mode but, per §2.5.1(b), **does not retransmit an unacknowledged packet** — it waits for network recovery and backfills.

Two settings enable the feature: **`SYNCMOD=1`** (default) and **`PNACKMD=1`**. With time sync enabled the node sends `DeviceTimeReq` after joining and expects `DeviceTimeAns`; the server must support LoRaWAN 1.0.3 MAC or later. TTN v3, ChirpStack and LORIOT support it; TTN v2 drops the uplink carrying the request. If no answer arrives, the node runs on its internal clock and retries every **`AT+SYNCTDC` period, default 10 days**. Time can be set with `AT+TIMESTAMP=1611889405` or downlink `30 60 13 7A FD 00`; both mean **29 January 2021 03:03:25**.

**Record format, 11 bytes per record:** CO₂ (2) | Humidity (2) | Temperature (2) | Poll-message flag (1) | Unix timestamp (4). Note that CO₂ comes **first**, unlike FPort 2. `Poll message flag` uses **bit 7 = No-ACK message**, **bit 6 = poll reply**, bits 5–0 reserved. The first record of the manual's example, `01 E4 01 A4 00 F1 40 65 A0 11 2E`, decodes as **484 ppm, 42.0 % RH, 24.1 °C, flag `0x40` (poll reply), Unix time 1704888040 = 11 January 2024 16:02:54 UTC**.

**Polling.** Downlink `0x31` + start timestamp (4 bytes, big-endian) + end timestamp (4) + reply interval (1 byte, **5–255 s**). The example `31 65 A0 10 F8 65 A0 15 E4 05` requests 11 January 2024 16:02:00 to 16:23:00 at 5-second intervals. A reply carries as many records as fit the current data rate and band: on US915, **DR0 = 1 record**, **DR1 = 4**, **DR2 = 11**, **DR3 = 22**. An empty window returns **11 zero bytes**, which is not a valid record: filter it before writing to a time-series database.

### Configuration: AT commands, downlinks and the serial console

BLE via the Dragino app is the recommended configuration route; UART and LoRaWAN downlinks use the same AT vocabulary. The general DLWS-005 commands are documented on Dragino's shared page, and the AQS01-L-specific commands are below.

| Setting                | AT command and example                                               | LoRaWAN downlink                         | Notes                                                                                                                   |
| ---------------------- | -------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Transmit interval      | `AT+TDC=1200` (1200 s = 20 min); `AT+TDC=?`                          | `01 00 04 B0`                            | `0x01` + 3 bytes in seconds. The manual's `AT+TDC=?` example returns 30000 ms (30 s) while the stated default is 20 min |
| Get device status      | —                                                                    | `26 01`                                  | Reply on FPort 5                                                                                                        |
| Temperature alarm      | `AT+TEMPALARM=min,max`; `AT+TEMPALARM=100,30`                        | `0C 01 64 1E`                            | `100` = threshold not set; 1 byte low, 1 byte high. Example alerts above 30 °C                                          |
| CO₂ alarm              | `AT+CO2ALARM=min,max`; `AT+CO2ALARM=400,0`                           | `0C 02 01 90 00 00`                      | `0` = threshold not set; low and high are 2 bytes each. Example alerts below 400 ppm; CO₂ is checked every minute       |
| Minimum alarm interval | `AT+ATDC=20`                                                         | `0D 14`                                  | Minutes between alarm packets; `0x14` = 20 min                                                                          |
| Time sync              | `AT+SYNCMOD=1`; `AT+SYNCMOD=1,8`; `AT+SYNCMOD=1,-12`; `AT+SYNCMOD=0` | `28 01`; `28 01 08`; `28 01 F4`; `28 00` | `SYNCMOD=1` uses LoRaWAN `DeviceTimeReq`; optional signed time-zone byte (8 = UTC+8, `0xF4` = −12). Default zone is UTC |
| Datalog ACK/backfill   | `AT+PNACKMD=1` / `0`                                                 | `34 01` / `34 00`                        | Must be 1 for the datalog store-and-forward behaviour                                                                   |

The CO₂ alarm is not a free feature: §3.3.4 says the sensor checks CO₂ **once every minute**. For a battery node on a 20-minute interval, that is 20 extra measurements per scheduled uplink and explains Dragino's warning that alarms reduce battery life "a lot". Set both thresholds only when an alarm is genuinely needed; use `AT+ATDC` to cap the uplink rate of alarm packets. The temperature alarm compares against the same signed temperature value that is reported in FPort 2.

### Calibration, installation and maintenance

The manual contains a real internal contradiction. **§6.1 says NDIR CO₂ measurement needs no calibration**, while **§3.4 opens with "If the device is not calibrated for the first time, there will be a certain degree of drift"** and then supplies five calibration commands. The sensible reading is that the factory optical calibration is sufficient for general indoor monitoring, but long-term baseline drift, contaminated air or a controlled-atmosphere installation may justify a baseline check. Do not calibrate indoors with people present.

| Method                 | Command                                                    | When it is appropriate                                                                                    |
| ---------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Factory restore        | `AT+CALCMD=0` / `0F 00`                                    | Return to the stored factory calibration after a bad experiment                                           |
| Forced ABC             | `AT+CALCMD=1` / `0F 01`                                    | Run an automatic-baseline cycle before the 180 h period has elapsed                                       |
| Target calibration     | `AT+CALCMD=2,400` / `0F 02 01 90`; `2,500` / `0F 02 01 F4` | Sensor in a known concentration, such as fresh outdoor air at 400 ppm                                     |
| Background calibration | `AT+CALCMD=3` / `0F 03`                                    | Clean outdoor/fresh-air baseline, default target 400 ppm                                                  |
| Zero calibration       | `AT+CALCMD=4` / `0F 04`                                    | Nitrogen-purged or soda-lime-scrubbed zero-ppm air; the most demanding routine                            |
| ABC mode               | `AT+CALMOD=1` / `0E 01` (default); `AT+CALMOD=0` / `0E 00` | ABC works only where the sensor regularly sees true fresh air; disable it in a greenhouse or sealed space |

The automatic baseline correction (ABC) algorithm looks for the lowest stable CO₂-equivalent signal over a default **180-hour** period and slowly pulls the baseline toward it. If the location never sees outdoor air, ABC can learn an occupied room as "fresh" and under-read. Disable ABC there and use target calibration with a known reference. **Button background calibration:** five quick presses (red 5 s, sleep), take the unit outdoors away from combustion sources and people for a few minutes, press three times (blue 5 s), then hold until the green LED flashes to reset. The entire sequence is equivalent to `AT+CALCMD=3`.

For installation, mount the vented enclosure where room air reaches it, away from direct solar gain, heaters, kitchen exhaust and the discharge of an air purifier. The manual does not state a mounting height; for occupied-space CO₂, breathing-zone height and a location representative of the room are the usual choices, not the ceiling above a doorway. Leave at least a few centimetres of free air around the vents. Because there is no published IP rating, keep it out of rain, washdown and condensing atmospheres. The internal pressure sensor compensates the CO₂ reading, but the manual publishes no user altitude setting and no calibration procedure for the pressure channel.

### Downloads and technical documents

| Document                              | Link                                                                                                                                                                                               | What it is for                                                                         |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Official AQS01-L article              | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/aqs01-l/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/aqs01-l/) | Source for the specifications, payload tables and command set                          |
| TTN/ChirpStack decoders               | [https://github.com/dragino/dragino-end-node-decoder/tree/main/AQS01-L](https://github.com/dragino/dragino-end-node-decoder/tree/main/AQS01-L)                                                     | v1.0 and v1.3 TTN decoders plus ChirpStack v4 folders; v1.3 adds the SHT41 ÷100 branch |
| Firmware and change log               | [https://www.dropbox.com/scl/fo/o5v6j7qewlks12eso98kl/h?rlkey=v1ian3hmva65924j4h4n0yfz8\&dl=0](https://www.dropbox.com/scl/fo/o5v6j7qewlks12eso98kl/h?rlkey=v1ian3hmva65924j4h4n0yfz8\&dl=0)       | Band images and release notes                                                          |
| OTA firmware update                   | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/)                                 | Wireless update                                                                        |
| UART TTL firmware update              | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/)                                       | Cabled recovery                                                                        |
| BLE configuration                     | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/)                                   | Recommended AT-command route                                                           |
| General AT commands and downlinks     | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/)                             | Shared DLWS-005 command reference                                                      |
| Battery info and consumption analysis | [https://wiki.dragino.com/docs/FAQs/battery-life-calculation/](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/)                                                                       | Dragino's battery-life model                                                           |

### Frequently asked questions

**What is the CO₂ measurement range and accuracy?** The official measurement range is **400–5000 ppm**, extendable to **10000 ppm**; accuracy is ±(30 ppm + 3 %) from 400–1500 ppm and 2501–5000 ppm, and ±75 ppm from 1501–2500 ppm. The CO₂ core is specified for 0–50 °C and 0–85 % RH non-condensing. Readings above 5000 ppm should be treated as outside the accuracy table.

**Does the temperature resolution change with hardware revision?** Yes. Hardware before v1.2 uses a **bme280** with 0.1 °C resolution and reports bit 4 = 0; hardware v1.2 and later uses an **SHT41** with 0.01 °C resolution and bit 4 = 1. The v1.3 decoder branches on bit 4 and divides by 100 when set. The older v1.0 decoder always divides by 10.

**Do I need to calibrate the CO₂ reading?** §6.1 says no for NDIR; §3.4 warns of drift without calibration and provides ABC, target, background and zero routines. For ordinary indoor monitoring, leave ABC enabled and give the sensor regular access to fresh air. For a greenhouse, sealed room or known-concentration test, disable ABC and perform a target or background calibration. Record the method and date.

**Why does the datalog contain `1970/1/1` timestamps?** The node has not yet received a valid `DeviceTimeAns` or manual timestamp, so it is using its internal epoch. Confirm `SYNCMOD=1`, a LoRaWAN 1.0.3 server and a successful join, or set the clock with `AT+TIMESTAMP`/`30` downlink before polling. Discard records with epoch timestamps before importing them into a dashboard.

**How much does the CO₂ alarm shorten battery life?** Dragino does not give a number, only says it "will decrease a lot the battery life" and that CO₂ is checked **every minute** while the alarm function is active. Enable only the threshold you need, set `AT+ATDC` to cap alarm packets, and never use alarm polling as a replacement for the periodic 20-minute interval without a power budget.

**Can it be mounted outdoors?** No IP rating is published. The CO₂ sensor is specified only to 0–85 % RH non-condensing and 0–50 °C, and the enclosure is vented. Use it indoors or in a dry, ventilated enclosure; for outdoor air quality choose a product with a published ingress rating.

### Step-by-step: register and commission on a LoRaWAN network server

AQS01-L is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a AQS01-L the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `aqs01-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/AQS01-L); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

The manual documents FPort **2** for normal sensor data, FPort **5** for device status, and FPort **3** for datalog records where the model supports datalog. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, device-status and datalog frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes (factory default). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

#### Worked example 1 — a first-order battery-current estimate

Assume a 4000 mAh non-rechargeable ER18505 Li-SOCl2 cell (self-discharge <1 %/year at 25 °C), replaceable in the field, an uplink every 20 minutes (factory default), sleep current 6 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`6 µA × 24 h = 0.14 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.89 mAh/day`. Dividing the nominal capacity by that current gives `4,474 days`, or about `12.3 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states “more than 2 years” in §1.1, or 2–8 years depending on signal environment in a 20-minute uplink situation in §4.1, with CO₂ and temperature alarms reducing it a lot; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The AQS01-L is an indoor node, so concrete floors and columns, plasterboard partitions, metal ducting, lift shafts, kitchen equipment and metal cabinets all consume link margin. Mount it where room air can reach the vents and where the antenna is not enclosed by metal; in a large building, place the gateway in the same fire compartment or on the same floor before assuming a coverage failure is a node fault. Measure RSSI and SNR at the intended position, not at the commissioning bench, and remember that a CO₂ reading is only representative if air actually circulates around the enclosure.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                             |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                        |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                          |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode                |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, temperature, humidity/soil/CO₂ and status fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty               |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                          |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored               |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature           |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                      |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry             |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                         |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe installed in soil, food or a duct, record the insertion depth and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the AQS01-L; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Classroom demand-controlled ventilation

A classroom is one of the strongest cases for a 20-minute CO₂ trend: occupancy changes on the lesson timetable and the room can go from 450 ppm to well above 1500 ppm within a period. Put the AQS01-L at breathing height, away from the door draught and the window solar gain, and keep the vents unobstructed. Use the FPort 2 trend to schedule ventilation rather than treating an alarm as a fire alarm; the alarm is a threshold flag, not a certified safety function. Check the battery field through the heating season, because cold fresh-air intake and long alarm duty cycles both shorten cell life.

#### Office meeting room with datalog backfill

Meeting rooms have intermittent occupancy and sometimes weak gateway coverage behind a service riser. Enable `PNACKMD=1` with `SYNCMOD=1`, let the node receive a valid time after joining, and keep the 20-minute interval. If a gateway outage creates a gap, poll the missing window on FPort 3 in short spans and respect the data-rate record limit: US915 DR0 returns one 11-byte record per frame. Cross-check the first recovered record against the server’s last FPort 2 sample before importing the batch. Leave ABC enabled only if the room regularly sees fresh outdoor air; otherwise use a target calibration plan.

#### Workshop or light-industrial monitoring

A workshop may combine welding, forklifts, paint solvents and diesel exhaust with CO₂ that is not the primary hazard. The AQS01-L measures CO₂, temperature, humidity and pressure only — it is not a combustible-gas, VOC or particulate monitor. Mount it away from direct exhaust blasts and metal dust that could clog the vent, and keep the enclosure dry. If the process generates condensation or oil mist, choose a different sensor with a published IP rating. Use the temperature alarm only within the signed range the one-byte encodings can represent, and verify the interpretation in the AT console before relying on it.

#### Controlled CO₂ enrichment or calibration bench

Greenhouses, growth chambers, breweries and pilot labs can hold CO₂ above ambient for a deliberate reason. In those spaces ABC must be disabled (`AT+CALMOD=0`), because the algorithm assumes a periodic return to fresh air and will otherwise learn the enriched baseline as clean. Calibrate against a known target or a certified reference gas, record the command and date, and keep the unit within 0–50 °C and 0–85 % RH non-condensing. A sealed chamber can also trap condensation; the lack of a published IP rating is a real limitation, not a formality.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for AQS01-L. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                   | Likely cause                                                                                                           | Fix                                                                                                                                 |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| CO₂ stays near 400 ppm while the room is clearly occupied | ABC has no fresh-air period, the sensor is behind a curtain or cabinet, or the unit is in a permanently enriched space | Confirm air reaches the vents, expose it to genuine fresh air for ABC, or disable ABC and perform target calibration                |
| Temperature reads ten times too high or low               | A v1.0 decoder was used on hardware v1.2+ with the SHT41 sensor                                                        | Use the v1.3 decoder or branch on flag bit 4 and divide SHT41 temperature by 100                                                    |
| Status frame shows `SUB_BAND NULL`                        | EU868 firmware sent `0xFF` in the sub-band byte even though §2.3.1 says other bands use `0x00`                         | Treat `0xFF` as not applicable for a non-sub-banded region; do not reject the frame                                                 |
| FPort 3 datalog temperature differs from FPort 2          | The v1.3 decoder selects ÷100 using bit 0 of the poll flag, a bit the manual marks reserved                            | Compare raw temperature with the FPort 2 record and patch the datalog decoder if the scale is wrong                                 |
| `1970/1/1` appears in the serial datalog list             | No valid `DeviceTimeAns` or manual timestamp was accepted                                                              | Confirm `SYNCMOD=1`, LoRaWAN 1.0.3 server support and join success, or set `AT+TIMESTAMP` before polling                            |
| Battery drains much faster than expected                  | CO₂ alarm polling runs once per minute, uplink interval is short, or the cell is cold or aged                          | Restore the 20-minute interval, disable unused alarms, check `AT+ATDC`, and replace with the specified ER18505                      |
| CO₂ alarm fires but the payload flag is false             | Thresholds were set as `min,max` with the wrong zero/100 sentinel, or the alarm interval suppressed the packet         | Re-read §3.3.3–3.3.5; use `0` for an unset CO₂ limit and `100` for an unset temperature limit, and confirm FPort 2 flags            |
| Calibration makes the reading worse                       | ABC was run in an occupied or enriched room, or a target concentration was entered incorrectly                         | Restore `AT+CALCMD=0`, then repeat background/target calibration in a genuinely clean or known-concentration environment            |
| No uplink and no gateway traffic                          | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                          | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light |
| Join Requests visible but no Join Accept                  | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                               | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                |
| Joined, but no sensor payload                             | Wrong FPort filter, decoder not attached, or device still in a configuration mode                                      | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                          |
| Payload decodes to zero or impossible values              | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                                  | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                               |
| Battery reading falls quickly                             | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                               | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                  |
| Downlink never arrives                                    | Server queued it outside a Class A window, wrong port or malformed payload                                             | Wait for the next uplink; confirm the port and command length; send one read-only command first                                     |
| Reading is plausible but drifts                           | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                           | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails            |
| Configuration lost after reboot                           | Command not saved, wrong downlink format, or firmware update reset defaults                                            | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                   |
| Water ingress or condensation                             | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                            | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                       |
| Device will not respond to ACT                            | Battery protection (LS), depleted battery, or button gesture not held long enough                                      | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                  |

### References and validation

This page was written from the Dragino Documentation Center article **AQS01-L** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/aqs01-l/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No AQS01-L was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

The source has several material inconsistencies. §1.1 says the battery lasts “more than 2 years”, while §4.1 gives **2–8 years depending on signal environment** for a 20-minute uplink; neither gives the load or test conditions. §6.1 says NDIR CO₂ “no need Calibration”, yet §3.4 begins by warning of drift without calibration and documents five calibration commands. The §3.3.4 example text reads “Alarm when humidity lower than 400” although the command is `AT+CO2ALARM=400,0`; the context and payload are CO₂, not humidity. §3.3.2 says the `0x26 01` downlink asks the device to send “Alarm settings”, but the table and decoder show a seven-byte device-status frame on FPort 5. `AT+TDC=?` returns `30000 OK` (30 s) while §2.1 states a 20-minute default. In §2.3.1 other bands are said to use sub-band `0x00`, but the EU868 TTN screenshot carries `0xFF` and decodes `SUB_BAND NULL`. The §1.2 and §7 band lists omit KZ865, RU864, AS923-1 to -3 and MA869, which the status decoder recognises; v1.3 also adds AS923-4. The v1.3 TTN datalog helper selects a ÷100 temperature scale from bit 0 of the poll flag, whereas §2.5.4 marks bits 5–0 reserved; verify raw samples against FPort 2. Finally, §8 leaves every size and weight value blank, and no IP rating is published anywhere on the page.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino S31/S31B temperature and humidity sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [Dragino D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino SE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino SPH01 soil pH sensor](dragino-sph01-soil-ph-sensor.md)
