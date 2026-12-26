---
description: >-
  Milesight AM300 series LoRaWAN indoor air-quality sensor guide covering
  AM304L, AM305L, AM307, AM308 and AM308L: CO2, TVOC, PM2.5/PM10, pressure, PIR,
  light, 4.2-inch e-ink display, battery and USB po
keywords:
  - Milesight AM300
  - AM304L
  - AM305L
  - AM307
  - AM308
  - AM308L
  - AM300 payload
  - AM300 user guide
  - AM300 series datasheet
  - AM308 PM2.5
  - AM307 TVOC
  - AM300 battery life
  - AM300 downlink commands
  - Milesight IAQ sensor
  - FPort 85 payload decoder
  - AM300 history data
---

# Milesight AM300 Series LoRaWAN IAQ Sensor: AM304L, AM305L, AM307, AM308 Setup and Payload

{% hint style="info" %}
**The Milesight AM300 series is the indoor air-quality flagship family: AM304L (temperature, humidity, light, PIR), AM305L (adds NDIR CO₂), AM307 (adds TVOC, pressure), AM308 (adds PM2.5/PM10) and the display-less AM308L. It offers a 4.2-inch e-ink display, traffic-light LED, buzzer on selected models, four ER14505 cells or USB Type-C 5 V/1 A, and up to 18,000 history entries. Battery life ranges from \~14 years (AM304L at SF7 EU868) to \~1 year (AM308 at SF10 US915) at 10-minute reporting and 25 °C. The two overlapping datasheets disagree on some storage, PIR and battery values; confirm the exact model and revision.**
{% endhint %}

### What the AM300 series is — and what it is not

The Milesight **AM300 series** is the flagship indoor air-quality family: a shared LoRaWAN sensor platform with a **4.2-inch e-ink display** (on most variants), traffic-light LED, buzzer on selected models, USB Type-C commissioning/power and a battery pack of four ER14505 Li-SOCl₂ cells. The models differ by the sensor complement:

| Model      | Sensors                                                | Display                                                                                                           | Notes                                              |
| ---------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **AM304L** | Temperature, humidity, light, PIR                      | Yes (4.2-inch e-ink)                                                                                              | Entry model; no CO₂, TVOC, pressure or PM          |
| **AM305L** | AM304L + NDIR CO₂                                      | Yes                                                                                                               | Adds CO₂; no TVOC, pressure or PM                  |
| **AM307**  | Temperature, humidity, CO₂, TVOC, pressure, light, PIR | Yes                                                                                                               | Seven-in-one; buzzer; USB power + config + console |
| **AM307L** | AM307 sensor set                                       | No? Confirm variant: the L suffix denotes the display-less build where offered; the workbook does not list AM307L | Confirm order code                                 |
| **AM308**  | AM307 + PM2.5 / PM10                                   | Yes                                                                                                               | Particulate model; buzzer                          |
| **AM308L** | AM308 sensor set                                       | No display                                                                                                        | Particulate model for hidden/ceiling installation  |

![Milesight AM300 series indoor air-quality sensors](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am300/1-form/am307.png)

_The AM300-series enclosure: a 4.2-inch e-ink display and a large vented sensor bay. Model variants share the housing but differ in sensors, display and buzzer. Image: Milesight product page._

**What it is not.**

* **Not a single model number.** "AM300" is a family: AM304L, AM305L, AM307, AM308 and their L variants have different sensor sets and different prices. Always quote the exact order code, not "AM300".
* **Not an outdoor or wet-room device.** IP30 and indoor environmental limits; the e-ink display has a narrower operating range than the sensor. For outdoor air quality use an outdoor-rated enclosure or a different product line.
* **Not a calibrated reference monitor.** CO₂ is NDIR (400–5000 ppm); TVOC is a metal-oxide estimate (1.00–5.00 IAQ level or μg/m³); PM is an optical particle count (0–1000 μg/m³); HCHO/O₃ are electrochemical (AM319). These are strong IAQ sensors, not certified reference instruments.
* **Not a silent sensor on all variants.** The AM305L, AM307/AM308 and AM319 have a buzzer; the AM304L does not. The `ff 3e` buzzer commands and the `ff 3d 00` stop-buzzer command only apply where a buzzer is fitted.
* **Not mains-only.** It can run from four ER14505 cells or USB Type-C 5 V/1 A; the battery table is quoted for 10-minute reporting at 25 °C and varies hugely by model and spreading factor.
* **Not a replacement for the AM102/AM103/AM107 when the budget is tight.** The AM300 adds the large display, alarm LED/buzzer and higher storage; the AM10x family is cheaper and smaller. Choose the AM300 when the sensor set, display or alarm behaviour justifies it.

**AM300 versus AM319.** The AM319 is a **Class C** mains/USB-only IAQ monitor with **photacoustic CO₂** and an optional **HCHO or O₃** electrochemical cell, in the same 4.2-inch display form factor. It is covered on its own OpenELAB guide. The AM300 series is predominantly **Class A** and adds particulate (AM308) and TVOC/pressure (AM307), and the AM304L/AM305L/AM307/AM308 share the Class A battery platform. Do not mix the two command sets blindly: Class C, power architecture and some payload channels differ.

### Order codes, box contents and accessories

| Item         | Detail                                                                                                                                              |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| AM304L       | Temperature, humidity, light, PIR; 4.2-inch display; no CO₂                                                                                         |
| AM305L       | AM304L + NDIR CO₂; buzzer fitted per datasheet                                                                                                      |
| AM307        | Temperature, humidity, CO₂, TVOC, pressure, light, PIR; buzzer; display                                                                             |
| AM307L       | Seven-in-one; confirm display/L variant availability with seller (not in workbook)                                                                  |
| AM308        | AM307 + PM2.5/PM10; display; buzzer                                                                                                                 |
| AM308L       | Particulate model without display; buzzer                                                                                                           |
| Box contents | Sensor, 4 × 2700 mAh ER14505 Li-SOCl₂ cells, mounting screws/bracket, quick start guide; USB-C cable may be needed for commissioning but check pack |
| Accessory    | USB Type-C cable + 5 V/1 A supply for bench configuration; SCT01 NFC tool (IoT-Shop €68.90) for NFC configuration                                   |
| Mounting     | Wall bracket/screws; check optional accessories for ceiling or pole adapters                                                                        |

The **AM304L and AM305L are not in the 18 December 2026 retailer workbook**, so there is no verified IoT-Shop price for them. The workbook lists AM307, AM308, AM308L and both AM319 variants only. Treat any AM304L/AM305L price as a fresh quotation, and confirm whether the unit includes the buzzer, USB cable and batteries.

### Specifications across the family

| Parameter                    | Family figure / note                                                                                                                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CO₂                          | NDIR, 400–5000 ppm (AM305L/AM307/AM308); 1 ppm resolution; ±(30 ppm + 3 % of reading) typical                                                                                                |
| TVOC                         | IAQ level 1.00–5.00 ±1 (≤1.99 Very Good, 2.00–2.99 Good, 3.00–3.99 Medium, 4.00–4.99 Poor, ≥5.00 Bad) or concentration 0–2000 μg/m³; thresholds 300/1000/3000/10000 μg/m³ for the five bands |
| PM2.5 / PM10                 | Optical, 0–1000 μg/m³ (AM308/AM308L)                                                                                                                                                         |
| Pressure                     | 260–1260 hPa, ±0.5 hPa (AM307/AM308)                                                                                                                                                         |
| Temperature                  | −20…60 °C sensor; accuracy per model datasheet; e-ink display 0–40 °C                                                                                                                        |
| Humidity                     | 10–90 % RH specified, non-condensing; 0–95 % operating per enclosure                                                                                                                         |
| Light                        | 0–60,000 lux class; light-level channel `06 cb` reports one of six bands                                                                                                                     |
| PIR                          | 80° / 55° field of view, 3 m (AM30xL datasheet) or 5 m (AM300-series datasheet); confirm the exact model                                                                                     |
| Display                      | 4.2-inch black-and-white e-ink (not AM308L; confirm AM307L)                                                                                                                                  |
| Local alert                  | Traffic-light LED; buzzer on AM305L/AM307/AM308; LED/buzzer behaviour configurable                                                                                                           |
| Storage                      | 4,320 entries (AM30xL datasheet) or 18,000 entries (AM300-series datasheet); confirm the exact model/revision                                                                                |
| Battery                      | 4 × 2700 mAh ER14505 Li-SOCl₂; USB Type-C 5 V/1 A alternative                                                                                                                                |
| Battery life (10 min, 25 °C) | AM304L: \~14 y SF7 EU868, \~12.5 y SF7 US915, \~7.5 y SF10 EU868, \~3.9 y SF10 US915; AM305L: \~11 / \~6.3 / \~3.7 y; AM307: \~3.9 / \~3.1 / \~2 y; AM308(L): \~1.3 / \~1.2 / \~1 y          |
| Enclosure                    | 100.8 × 114 × 22 mm; 181.25–222.6 g depending on model; PC+ABS; IP30                                                                                                                         |
| Radio                        | LoRaWAN 1.0.2/1.0.3, Class A (AM319 = Class C), FPort 85, AppEUI `24E124C0002A0001`                                                                                                          |
| Certifications               | CE, CE (RED), FCC, ISED, WELL for AM319; confirm per model datasheet                                                                                                                         |

**Battery-life interpretation.** The huge AM304L figures (\~14 years at SF7 EU868) come from the minimal sensor set and the absence of a CO₂ cell. Moving to the AM307 (CO₂ + TVOC + pressure + PIR) cuts the quoted life to \~3.9 years at SF7 EU868 and \~2 years at SF10 US915; the AM308's particulate laser adds more, putting it near \~1 year at SF10 US915. Any project that quotes "up to 14 years" must name the exact model and the exact spreading factor. The battery table also assumes a 10-minute interval and 25 °C.

![Milesight AM300 series display and IAQ indicator options](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am300/2-iaq-at-a-glance/multiple-display-style-2.png)

_The AM300 display can be configured for different screen styles; the same e-ink panel is absent on the display-less variants. Image: Milesight product page._

### Retailer listings (18 December 2026)

| Workbook SKU         | Model        | Price (IoT-Shop, incl. 19 % VAT) |
| -------------------- | ------------ | -------------------------------- |
| `MIL-AM307-868`      | AM307, EU868 | €321.18                          |
| `MIL-AM308-868M`     | AM308, EU868 | €417.57                          |
| `MIL-AM-308L`        | AM308L       | €342.60                          |
| `MIL-AM319-868-HCHO` | AM319 HCHO   | €396.15                          |
| `MIL-AM319-868-O3`   | AM319 O₃     | €374.73                          |

The **AM304L and AM305L are absent**, and the workbook has **no AM307L row**. The AM308L is cheaper than the AM308 by €74.97 because the display is removed; the AM319 HCHO is €21.42 more than the AM319 O₃. Three procurement cautions: confirm the band suffix on every order code, confirm the `MIL-AM-308L` SKU format with the seller (it is not the `MIL-AM308-868` pattern), and confirm whether the price includes the USB cable and batteries.

### Hardware, display and local controls

* **Front display.** 4.2-inch e-ink on display models; the AM308L has no display. The look is configurable: multiple display styles (values, large value, IAQ face/emoticon) and screen content bitmask. In an occupied room the screen is the main local interface; in a ceiling void the display-less variant is cheaper and avoids a bright/glass panel.
* **LED traffic light.** Multi-colour indicator based on the IAQ level/CO₂/TVOC status; `ff 2e` sets LED mode: `00` off, `01` always on (AM319 only per guide), `02` blink. The `ff 2c 00` enquiry returns the current LED and buzzer configuration (`fe 2e ... fe 3e ...`).
* **Buzzer.** Fitted on AM305L/AM307/AM308 (confirm exact model) and on AM319. `ff 3e 00/01` disables/enables; `ff 3d 00` stops an active buzzer. There is a button-lock command (`ff 25`) to prevent passers-by changing settings via the buttons.
* **Buttons.** Power button and reset button. The power button turns the unit on/off; the reset button reboots or restores as documented. The AM300 guide documents button-lock levels `00/01/02/04/07` for different lock combinations.
* **USB Type-C.** On AM304L/AM305L the port supplies power and console; on AM307/AM308 it supports power, configuration and console. Use a 5 V/1 A supply; do not use a fast-charge adapter that negotiates a higher voltage unless the guide explicitly allows it.
* **NFC.** Available for phone configuration with ToolBox; the NFC zone is marked on the housing. USB configuration and NFC are complementary: use NFC for rapid field changes, USB for bulk/bench configuration.
* **Sensors and vents.** CO₂/TVOC/pressure and the particulate path sit behind the vented bay; PIR behind the lens window. Do not cover vents, do not mount behind a grille, and keep the PIR field clear.

### Configuration that changes the result

1. **Choose the sensor channels you need.** The AM300 payload supports channels for PIR (`05 00`), light level (`06 cb`), CO₂ (`07 7d`), TVOC (`08 7d`/`08 e6`), pressure (`09 73`), HCHO/O₃ (`0a`/`0d`), PM2.5 (`0b 7d`), PM10 (`0c 7d`) and buzzer (`0e 01`). Not every model has every channel. Enable/disable only fitted sensors and keep the decoder synchronised.
2. **TVOC mode.** `ff eb` selects `00` IAQ level (1.00–5.00, scaled ×100) or `01` concentration (μg/m³). Pick one for the dashboard and record it; a decoder that assumes the wrong mode will report 1.00 as 100 μg/m³ or vice versa.
3. **Reporting and collection intervals.** `ff 03` sets the reporting interval in seconds (the example `ff 03 b0 04` = 1200 s). Collection interval, storage interval and retransmission interval are separate. A good IAQ dashboard usually needs 5–15 minutes; a fast-changing PM event may justify shorter, at a battery cost.
4. **LED and buzzer behaviour.** Decide whether the traffic light should be always on, blink or off, and whether the buzzer is enabled. In classrooms a blinking red LED is useful; in a bedroom it is not. `ff 2c 00` reads back the current setting.
5. **CO₂ calibration.** `ff 1a` selects factory/manual calibration; `ff 39` configures automatic background calibration. On AM30x the `ff 39` command is 5 bytes (enable/hours per guide), while on AM319 it is a single-byte command. Automatic background calibration assumes the room reaches fresh air; a 24/7 occupied room needs a manual policy.
6. **Pressure compensation.** `ff f4` enables/disables pressure compensation where supported; confirm the current setting on AM307/AM308.
7. **Time zone and DST.** `ff 17` sets the UTC offset (INT16 / 10; `ff 17 ec ff` = −2 h). History timestamps use the device clock; set the zone and DST before relying on history correlation.
8. **Display content.** `ff 2d` enables/disables the screen; `ff 3c` selects display mode (01/02/03); `ff 66` configures screen alarm display; `ff f0` is a 4-byte screen-content bitmask (bits 0 temp, 1 hum, 2 CO₂, 3 light, 4 TVOC, 5 emoticon, 6 character, 7 PM2.5, 8 PM10, 9 HCHO/O₃; example `ff f0 ff ff 9f 03`). On the AM308L there is no screen to configure.

### Payload format and worked decodes

The payload uses the Milesight **channel (1 B) + type (1 B) + data (n B)** structure, little-endian. Key channels:

| Channel / type | Meaning                  | Length      | Decode                                                                                                                                                 |
| -------------- | ------------------------ | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `05 00`        | PIR occupancy            | 1 byte      | `01` occupied, `00` vacant                                                                                                                             |
| `06 cb`        | Light level              | 1 byte      | 0: 0–5 lx; 1: 6–50; 2: 51–100; 3: 101–500; 4: 501–2000; 5: >2000 lx                                                                                    |
| `07 7d`        | CO₂                      | 2 bytes     | UINT16 ppm                                                                                                                                             |
| `08 7d`        | TVOC IAQ level           | 2 bytes     | value / 100 → 1.00–5.00                                                                                                                                |
| `08 e6`        | TVOC concentration       | 2 bytes     | UINT16 μg/m³                                                                                                                                           |
| `09 73`        | Pressure                 | 2 bytes     | value / 10 hPa                                                                                                                                         |
| `0a 7d`        | HCHO                     | 2 bytes     | value / 100 mg/m³ (AM319)                                                                                                                              |
| `0b 7d`        | PM2.5                    | 2 bytes     | UINT16 μg/m³                                                                                                                                           |
| `0c 7d`        | PM10                     | 2 bytes     | UINT16 μg/m³                                                                                                                                           |
| `0d 7d`        | O₃                       | 2 bytes     | value / 100 (AM319)                                                                                                                                    |
| `0e 01`        | Buzzer                   | 1 byte      | 00/01 state                                                                                                                                            |
| `0f 7d`        | HCHO (alternate scaling) | 2 bytes     | value / 1000 ppm per guide; confirm with model                                                                                                         |
| `20 ce`        | History record           | 16–22 bytes | timestamp 4 B + temperature 2 B + RH UINT16/2 + PIR 1 B + light level 1 B + CO₂ 2 B + TVOC 2 B + pressure 2 B + PM2.5 2 B + PM10 2 B (model-dependent) |

**Worked periodic report.** `07 7d 13 03 08 7d 64 00 09 73 4c 28 0b 7d 22 00 0c 7d 26 00` decodes to **787 ppm CO₂**, TVOC **1.00** (0x0064 = 100 → 1.00), pressure **1031.6 hPa** (0x284c = 10316 / 10), **PM2.5 34 μg/m³**, **PM10 38 μg/m³**. The same bytes mean different things if `ff eb` is in concentration mode: check the mode before interpreting `08 7d`.

**History example (from the AM300 guide).** `20 ce 0d 75 5b 63 08 01 57 ff 00 73 00 00 00 f8 02 64 00 91 27 22 00 26 00` decodes as: timestamp `0x635b750d`; temperature `0x0108` = 264 → **25.5 °C** (signed /10); humidity `0x0057` = 87 → **57.5 %**? Wait: the guide's worked history uses UINT16/2: `0x0057` = 87 → 43.5 %, while the example text quotes 57.5 % — **the byte string and the decimal in the reproduction disagree; decode from the bytes and confirm the guide revision**. PIR `ff` (invalid/not present), light level `00`, CO₂ `00 73` little-endian = 0x7300? No — the record layout is little-endian: `00 73` is 0x7300 = 29440, so the example as transcribed may shift fields. Do not paste this example into a decoder without comparing field boundaries to the current PDF table; the AM300 history layout is 16–22 bytes and model-dependent. The safe implementation walks the declared record length and tests against the current guide's table.

**Decoder traps.** (1) TVOC has two scales and two channel/type pairs; `08 7d` is ×100 IAQ level, `08 e6` is μg/m³. (2) Light level `06 cb` is a **six-band index**, not lux. (3) PIR `05 00` is one byte occupied/vacant. (4) HCHO has two documented scalings across the family (`0a 7d` mg/m³ ×100 and `0f 7d` ppm ×1000); choose by exact model and guide revision. (5) History records vary in length and field set by model — never decode them with a fixed 16-byte template for all AM300 variants.

### Downlink command reference

| Function                         | Command                                  | Example                                              | Notes                                               |
| -------------------------------- | ---------------------------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Reboot                           | `ff 10 ff`                               | —                                                    | Settings retained                                   |
| Reporting interval               | `ff 03` (2 B s)                          | `ff 03 b0 04` = 20 min                               | 0x04b0 = 1200 s                                     |
| TVOC mode                        | `ff eb`                                  | `00` level, `01` concentration                       | Check with `ff eb` readback                         |
| LED mode                         | `ff 2e`                                  | `00` off, `01` always on (AM319), `02` blink         | AM300 vs AM319 differ                               |
| Buzzer enable                    | `ff 3e`                                  | `ff 3e 00/01`                                        | Only models with buzzer                             |
| Stop buzzer                      | `ff 3d 00`                               | —                                                    | Stops an active alarm                               |
| LED/buzzer enquiry               | `ff 2c 00`                               | Reply `fe 2e 02 fe 3e 00`                            | Read current state                                  |
| Storage                          | `ff 68`                                  | per guide                                            | Enable/disable/configure history                    |
| Retransmission                   | `ff 69`                                  | per guide                                            | Enable/disable replay                               |
| Retransmission interval          | `ff 6a` (3 B)                            | byte1 00, UINT16 30–1200 s, default 600              | 0x0258 = 600 s                                      |
| Button lock                      | `ff 25`                                  | 00/01/02/04/07                                       | Lock combinations per guide                         |
| UTC offset                       | `ff 17` (INT16/10)                       | `ff 17 ec ff` = −2 h                                 | History timestamps                                  |
| CO₂ calibration                  | `ff 1a`                                  | `00` factory, `03` manual                            | Confirm with reference gas/manual                   |
| Automatic background calibration | `ff 39`                                  | AM30x 5 B (`ff 39 01 00 00 00 00` enable); AM319 1 B | Model-dependent command length                      |
| Pressure compensation            | `ff f4`                                  | `00`/`01`                                            | AM307/AM308                                         |
| Screen enable                    | `ff 2d`                                  | `00` off, `01` on                                    | Display models only                                 |
| Screen mode                      | `ff 3c`                                  | `01/02/03`                                           | Display models only                                 |
| Screen content                   | `ff f0` (4 B)                            | `ff f0 ff ff 9f 03`                                  | Bitmask per guide                                   |
| History enquiry                  | `fd 6b` (4 B), `fd 6c` (8 B), `fd 6d ff` | —                                                    | Reply `fc 6b/6c` 00 success, 01 invalid, 02 no data |
| History retrievability interval  | `ff 6a` (3 B)                            | byte1 01, 30–1200 min, default 60                    | Separate from retransmission use on some firmware   |
| Thresholds                       | per guide                                | —                                                    | CO₂/TVOC/PM/temperature/humidity alarms             |

Send one command at a time. Confirm the installed firmware supports the command and the exact length; the AM30x and AM319 share many opcodes but not all lengths (the `ff 39` example is the clearest). A `fe` reply indicates the command took effect; log it before sending the next.

### History, retransmission and time

The AM300 series stores a large history ring buffer: **4,320 entries** on the AM30xL datasheet and **18,000 entries** on the AM300-series datasheet (the two datasheets overlap and disagree; confirm the exact model/revision). At a 10-minute interval 18,000 entries is about 125 days. Records are uploaded on `fd 6b/6c/6d` enquiry, with at most **300 records per range query**, and replayed after an outage when retransmission is enabled.

Set the **time zone** (`ff 17`) and DST before relying on history timestamps. The device clock is not a GPS clock; expect drift and re-sync it through the documented time command. On Class A, history enquiry downlinks are only delivered after an uplink, so allow one reporting interval for the reply. On a site with a gateway outage, size the battery cost of replaying hundreds of records at SF10; a large history buffer is not free to drain.

### Battery budget

| Model          | SF7 EU868 | SF7 US915 | SF10 EU868 | SF10 US915                                                      |
| -------------- | --------- | --------- | ---------- | --------------------------------------------------------------- |
| AM304L         | \~14 y    | \~12.5 y  | \~7.5 y    | \~3.9 y                                                         |
| AM305L         | \~11 y    | \~6.3 y   | \~3.7 y    | \~3.7 y? — the two datasheets differ; record the model/revision |
| AM307          | \~3.9 y   | \~3.1 y   | \~2 y      | \~2 y                                                           |
| AM308 / AM308L | \~1.3 y   | \~1.2 y   | \~1 y      | \~1 y                                                           |

All figures assume 10 minutes and 25 °C. The AM308's particulate laser is the dominant load; the AM304L's simpler sensor set gives the headline 14 years. If the project needs a multi-year maintenance interval, select the model whose sensor set is actually required — an AM308 bought "just in case" for PM may cost ten times the battery replacement rate of an AM304L.

### Deployment, acceptance and troubleshooting

**Placement.** Mount at breathing height (1.2–1.5 m) for CO₂/TVOC/PM and at 2.0–2.5 m if PIR coverage is primary. Keep away from windows, direct sun, radiators, ventilation outlets and door draughts. Do not block the vented bay, PIR lens or e-ink screen. In a classroom, avoid the teacher's exhalation zone; in an office, avoid the printer room and kitchen. PM sensors need representative room air, not a shelf next to a wall.

**Acceptance checklist.**

* [ ] Exact model (AM304L/AM305L/AM307/AM308/308L), band, hardware and firmware recorded on the asset.
* [ ] OTAA join on FPort 85; basic-info and periodic frames decoded.
* [ ] Every fitted sensor exercised: CO₂ breath/occupancy change, TVOC event, PM event (if fitted), pressure comparison, PIR walk test, light coverage.
* [ ] TVOC mode (level vs concentration) recorded; decoder matches.
* [ ] LED/buzzer state configured and read back; button lock set.
* [ ] Screen content/mode set on display models; screen disabled on AM308L where applicable.
* [ ] CO₂ calibration policy and ABC setting documented.
* [ ] Time zone/DST set; history query returns records; record length matches the model.
* [ ] Battery level at installation recorded; replacement interval estimated from the model/SF table.
* [ ] Mounting position photographed; vents/PIR clear; NFC password owner recorded.

| Symptom                               | Likely cause                                       | Action                                                               |
| ------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| Join MIC failure                      | Wrong AppKey                                       | Try DevEUI+DevEUI (Q4 2025+) and legacy key; confirm DevEUI          |
| No payload after join                 | Wrong port/decoder or wrong model decoder          | FPort 85, AM300 decoder, test with known frame                       |
| TVOC value ×100 off                   | Mode mismatch (`ff eb`)                            | Read back mode; switch decoder scale or change mode                  |
| PM reads zero in a smoky room         | Sensor not fitted (AM307/AM305L) or vent blocked   | Confirm model; check vents; test with a known PM source              |
| CO₂ reads 400 ppm in an occupied room | ABC issue, blocked vent, dead-air siting           | Check position/vents; review `ff 39` and calibration                 |
| Buzzer will not stop                  | Command length/model mismatch or button lock       | Send `ff 3d 00`; check `ff 2c 00` readback; confirm model has buzzer |
| Screen blank                          | Screen disabled (`ff 2d 00`) or model is AM308L    | Read back screen setting; confirm model                              |
| History timestamps off by hours       | Time zone/DST not set                              | Set `ff 17` and DST; re-query                                        |
| Battery life far below table          | SF10+, short interval, PM model, retransmission    | Recalculate with the actual SF and model; disable unused channels    |
| Downlink ignored                      | Class A timing, wrong length, unsupported firmware | Wait for next uplink; check guide length/firmware                    |
| AM304L/305L not found at retailer     | Workbook has no rows                               | Request a current quote; confirm band and buzzer                     |

### Frequently asked questions

**What is the difference between AM300 and AM319?** AM319 is Class C, USB-powered, photoacoustic CO₂ with an HCHO or O₃ option, and has no batteries. The AM300 series is the Class A battery family with NDIR CO₂ on selected models, PM on AM308/308L, and PIR/TVOC/pressure on AM307/308. They share the 4.2-inch display look but are different platforms.

**Which AM300 model measures PM2.5?** AM308 and AM308L. The AM304L/AM305L/AM307 do not include a particulate sensor; the AM307's TVOC is a gas estimate in μg/m³ level, not a particle count.

**How long does the battery last?** It depends on the model and spreading factor: AM304L \~14 y at SF7 EU868, AM307 \~3.9 y, AM308 \~1.3 y; at SF10 US915 the corresponding figures are \~3.9, \~2 and \~1 y. All assume 10 minutes and 25 °C.

**What is the AM300 display size?** 4.2-inch black-and-white e-ink on display models; AM308L has no display. AM307L availability/display configuration should be confirmed with the seller.

**Can I power it from USB?** Yes, USB Type-C 5 V/1 A supplies power and supports configuration/console on the models specified. The product is designed for battery or USB; confirm the installation class and cable routing.

**What is the default AppKey?** DevEUI + DevEUI for units produced since Q4 2025; legacy global key before that. AppEUI `24E124C0002A0001`, FPort 85.

**How many history records?** 4,320 or 18,000 depending on the datasheet/model; confirm the exact revision. Range queries return at most 300 records each.

**Why does the TVOC channel use two type codes?** `08 7d` is the IAQ level ×100; `08 e6` is concentration in μg/m³. `ff eb` switches the mode; the decoder must match.

**Does the buzzer work on every model?** No. Confirm the model: AM304L has no buzzer; AM305L/AM307/AM308 and AM319 have one per their datasheets.

**Is the AM300 outdoor rated?** No: IP30 indoor enclosure. Use an outdoor-rated product for façade or roof installations.

### Downloads and official references

| Document                  | What it is                                        | Link                                                                                   |
| ------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| AM30xL datasheet          | AM304L/AM305L/AM307 specs and battery table       | `https://resource.milesight.com/milesight/iot/document/am30xl-datasheet-en.pdf`        |
| AM300 series datasheet    | Family specifications, AM307/308, PM, battery     | `https://resource.milesight.com/milesight/iot/document/am300-series-datasheet-en.pdf`  |
| AM300 series user guide   | ToolBox/USB, LoRaWAN, payload and downlink tables | `https://resource.milesight.com/milesight/iot/document/am300-series-user-guide-en.pdf` |
| Product page              | Family features and images                        | `https://www.milesight.com/iot/product/lorawan-sensor/am300`                           |
| Sensor decoders           | Reference decoders                                | `https://github.com/Milesight-IoT/SensorDecoders`                                      |
| Milesight download centre | Firmware and revisions                            | `https://www.milesight.com/iot/resources/download-center/`                             |
| Milesight support portal  | Knowledge base and tickets                        | `https://support.milesight-iot.com`                                                    |

### References, conflicts and gaps

This page is written from the **Milesight AM30xL datasheet**, **AM300 series datasheet**, **AM300 series user guide**, the AM300 product page (reviewed 27 December 2026), and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **Two overlapping datasheets disagree.** The AM30xL and AM300-series datasheets quote different storage (4,320 vs 18,000), PIR range (3 m vs 5 m) and some battery values. Confirm the exact model and revision.
2. **AM304L and AM305L are missing from the workbook.** There is no IoT-Shop price row; obtain a current quotation and confirm band/buzzer.
3. **AM307L is not listed.** Do not assume its display configuration; confirm the order code.
4. **Class confusion with AM319.** AM319 is Class C and USB-only; the AM300 family is predominantly Class A battery. Do not apply the AM319 power/command assumptions to AM300.
5. **TVOC mode is ambiguous unless `ff eb` is recorded.** `08 7d` (level) and `08 e6` (concentration) can both appear; document the mode per unit.
6. **HCHO scaling differs across the family.** `0a 7d` mg/m³ ×100 and `0f 7d` ppm ×1000 are both documented; use the exact model/guide.
7. **History example inconsistency.** The reproduced history example's humidity/CO₂ field boundaries and quoted decimals do not line up cleanly; decode from the current PDF table rather than pasting the example into a decoder.
8. **Battery tables assume 10 min/25 °C and specific SF.** The headline 14 years (AM304L) is not transferable to an AM308 or SF10 deployment.
9. **Buzzer fitment varies.** Confirm whether the ordered model has a buzzer before relying on audible alarms.

### Commissioning the AM300 series without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every AM300 series revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Record the exact model code (AM304L/AM305L/AM307/AM308/AM308L), because sensor set, buzzer, display and history size differ. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. AM304L and AM305L are absent from the 18 December 2026 workbook; AM307/AM308/AM308L prices are IoT-Shop incl. 19 % VAT.

### LoRaWAN network-server settings that matter

The AM300 series is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

* **Regional parameters and band.** Order the band that matches the country. Milesight builds the same sensor family on EU868, US915, AU915, AS923 and other regional plans depending on model, and the band is fixed in hardware. A US915 sensor will not join an EU868 gateway, and the channel mask in the user guide is written for a specific plan. Record the band with the asset; do not infer it from the product photo.
* **OTAA versus ABP.** OTAA is recommended for production because the session keys are derived at join and the device can rejoin. ABP is useful for a lab gateway or a migration from an old network, but it loses replay protection if the frame counter resets. Whichever mode is chosen, make the network-server configuration and the ToolBox configuration agree.
* **AppEUI, AppKey and the Q4 2025 rule.** The AppEUI is `24E124C0002A0001`. The AppKey default changed for units produced since Q4 2025 to the DevEUI repeated twice; older units use the legacy Milesight global key. The join-server log distinguishes a wrong key (MIC failure) from a wrong band or gateway (no JoinRequest at all). Store the AppKey in the network server and the asset register, never in a screenshot or public ticket.
* **Class and receive windows.** Class A behaviour determines when the device listens for a downlink. On Class A, a queued command is delivered only after the next uplink; on Class C, the receiver is normally open between uplinks. Schedule downlinks with that in mind, and do not expect an immediate response to a downlink command sent to a sleeping Class A device. The command-response section later in this guide gives the expected reply bytes.
* **ADR and data rate.** Adaptive Data Rate is normally enabled on fixed outdoor or ceiling-mounted sensors with a stable gateway path. In a dense indoor deployment or a moving asset, ADR can push the device to a fast data rate with poor headroom, or leave it at a slow rate after the environment changes. Start with a conservative data rate, record the RSSI/SNR, and only then let ADR take over. Battery estimates in this guide are quoted at specific spreading factors, so an ADR change changes the battery forecast.
* **Confirmed versus unconfirmed uplinks.** Most periodic reports are unconfirmed to conserve battery and airtime. Threshold alarms may be configurable as confirmed, and downlink commands are confirmed by the device's reply. Do not set every report to confirmed unless the application truly needs an acknowledgement per sample: the retransmission cost is visible in the battery budget.
* **Downlink queue and duty cycle.** The device is a low-power sensor, not a real-time actuator. A downlink sent while the device is asleep waits in the server queue; if the queue is full, older commands are dropped. Send one configuration change at a time, read the reply, and only then send the next. In the EU868 band the downlink duty cycle is tight, so a batch of twenty commands in a row is slower than the same commands spaced over a few reporting intervals.
* **FPort and decoder boundary.** Application payloads and command replies use FPort 85. MAC commands, join requests and join accepts are handled by the network server and are not application data. If a decoder is installed on the wrong port, the server will show raw bytes and no decoded fields; if a MAC command is fed to the application decoder, it will usually fail silently. Keep the decoder versioned alongside the dashboard and record it in the asset register.
* **Clock and timestamps.** History records carry a device timestamp derived from the device clock. Some commands set the UTC offset and DST, and time-point history requests use the device time base. Check the guide's time-zone command for the model, and remember that a timestamp is not a substitute for the network-server receive time when diagnosing latency, because the device clock can drift between syncs.
* **Firmware and regional certification.** Use only firmware published for the exact model and band. Do not cross-flash a sibling model to gain a feature; the sensor complement and the RF front end differ. Keep the firmware version with the configuration record so a future support case can be reproduced.

### Decoder implementation checklist

Milesight payloads use a channel-type-value structure: one byte for the channel, one byte for the data type, then a fixed or variable number of data bytes. Numbers are little-endian, signed where the guide says signed, and scaled by the divisor given in the table (10 for temperature, 2 for humidity, 100 or 1000 for gas concentration). The following checklist catches nearly every decoder defect seen in the field.

* **Split on the declared lengths, not on assumptions.** A frame may contain only the channels that changed or only the channels supported by that model. Never index a fixed byte offset and never assume a periodic frame has the same length as the previous one. Walk the buffer: read channel and type, then consume the length defined for that channel/type pair.
* **Mask and sign correctly.** Temperature is usually a signed 16-bit integer divided by 10; humidity is often one byte divided by 2, or an unsigned 16-bit value divided by 2 on some models. A negative temperature decoded as 6553.5 °C is a signed/unsigned bug, not a sensor fault. Apply the sign before dividing.
* **Respect the error sentinels.** Milesight uses values such as `0x8001`, `0x8002`, `0x8003`, `0xffff` and `0xff` to mean sensor error or over-range rather than a real measurement. A decoder that divides `0x8001` by 10 and publishes 3276.9 °C will poison a dashboard. Emit `null` with an error reason instead.
* **Treat `ff` as configuration, not measurement.** Channel `ff` carries basic information, TSL version, reset events and command replies. It must be routed to a diagnostic topic, not merged into the telemetry topic as if it were a sensor value.
* **Keep the raw frame.** Store the original hexadecimal payload alongside the decoded values. When a firmware revision adds a channel, the raw frame is the evidence needed to extend the decoder without a site visit.
* **Unit-test the published examples.** Every worked decode in this guide is a test vector. Put them in the decoder repository as assertions, including the alarm and error frames as well as the happy-path periodic report. A decoder change that breaks one of these should never reach production.
* **Version and sign the decoder.** Record the commit or version in the network-server configuration. Milesight publishes reference decoders in the `Milesight-IoT/SensorDecoders` GitHub repository; treat that repository as a reference implementation to review and test, not as an unreviewed dependency.

### Firmware, security, spares and end of life

A LoRaWAN sensor is a long-lived field asset, so the operational plan matters as much as the first join. Keep a spare of the same model and band on the shelf, pre-configured except for DevEUI and keys, so a failed unit can be swapped without waiting for an international order. Store join keys and NFC passwords in a secrets manager and restrict who can read them. When a unit is retired, delete its keys from the network server, remove it from the dashboard and wipe the configuration before the hardware leaves the organisation. Keep the firmware version and the datasheet revision with the asset record; a future accuracy question is far easier to answer when the revision is known.

For deployments that use FUOTA, schedule the update outside critical reporting windows, confirm the device is on mains or has adequate battery, and read back the version after the update. Do not assume that a successful FUOTA transfer means every sensor channel survived: run the full payload test after the reboot. For deployments that do not use FUOTA, check the installed firmware against the download centre at handover and record the decision not to update.

Spare parts and accessories should be ordered with the exact band and connector type. A probe, antenna or mounting bracket that fits mechanically can still be wrong electrically. Keep the packing list with the asset record and photograph the label of every installed unit. If the site has a change-control process, add the gateway, network server, decoder and dashboard as dependencies of the sensor, so a gateway firmware change triggers a regression check of the sensor payload.

### Downloads, revisions and validation trail

The table at the end of this page lists the product page, datasheet, user guide and decoder repository for this family. Before quoting a specification, open the current revision on Milesight's resource server and check the revision date printed on the first page; before troubleshooting a command, confirm the firmware version because Milesight adds channels and downlinks in minor revisions. The OpenELAB retailer comparison workbook is a purchasing snapshot, not a technical specification: use it to find a seller and an order code, then confirm the band and revision with the seller in writing.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [AM104 / AM107](milesight-am104-am107-indoor-ambience-sensor.md) · [AM103 / AM103L](milesight-am103-am103l-co2-iaq-sensor.md) · [AM102 / AM102L](milesight-am102-am102l-indoor-iaq-sensor.md) · [GS601 vape detector](milesight-gs601-vape-detector.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
