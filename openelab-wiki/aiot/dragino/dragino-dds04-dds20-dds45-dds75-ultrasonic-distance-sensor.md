---
description: >-
  Dragino DDS04, DDS20, DDS45 and DDS75 LoRaWAN ultrasonic distance sensor
  guide: probe selection, the 4-channel FPort 2 frame, the 8-byte single-probe
  frame, FPort 5 status, FPort 3 datalog, delta dete
keywords:
  - Dragino DDS04
  - Dragino DDS20
  - Dragino DDS45
  - Dragino DDS75
  - LoRaWAN ultrasonic distance sensor
  - DDS04 payload decoder
  - DDS04-LB probes
  - A01A-15 ultrasonic probe
  - DDS20 liquid level sensor
  - through-container level measurement
  - DDS75 delta detect mode
  - DDS04 FPort 2
  - DDS04 FPort 3 datalog
  - DDS ultrasonic battery life
  - Dragino DDS troubleshooting
---

# Dragino DDS04, DDS20, DDS45 and DDS75 LoRaWAN Ultrasonic Distance Sensors: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the battery **DDS04-LB**, **DDS20-LB**, **DDS45-LB** and **DDS75-LB** and their solar **-LS** twins. The DDS04 is a four-channel converter for up to four separately ordered probes — `A01A-15`, `A02-15`, `A13-15`, `A16-15`; the DDS20 measures liquid level through the container wall, the DDS45 is the 4.5 m probe and the DDS75 the 7.5 m probe. Order codes are `DDS04-LB-XX` through `DDS75-LS-XX`, `XX` being EU868, US915, AU915, AS923, IN865, KR920, EU433 or CN470. The cellular **DDS04-NB**, **DDS20-NB**, **DDS75-CB**, **DDS75-NB** and **DDS75-NS** are excluded.
{% endhint %}

### What Dragino DDS ultrasonic distance sensors is — and what it is not

The DDS family is Dragino's ultrasonic distance line: one enclosure with an antenna, a battery or a solar cell, and one probe — or, on the DDS04, four probe sockets. All four models answer on the same LoRaWAN ports, which is why they share this page: **FPort 2** carries the measurement, **FPort 5** the device status and **FPort 3** the stored history.

**One converter, four probes.** The DDS04-LB/LS is delivered as a LoRaWAN converter with four probe sockets and no probes. You choose `A01A-15` (28–750 cm), `A02-15` (3–450 cm), `A13-15` (25–200 cm) or `A16-15` (50–1500 cm) and plug them in. That makes it the right part for a four-bin waste station or a four-bay parking sensor: one node, one uplink, four distances, and `AT+ENCHANNEL=1,1,0,0` to switch off the sockets you left empty.

**Three single-probe models.** The DDS20 measures liquid level _through the wall of the container_ from underneath — no hole, no contact — across 20–2000 mm. The DDS45 is the flat-object probe for 30–4500 mm with a 60° beam, and the DDS75 stretches that to 280–7500 mm with a 40° beam and, from firmware v1.3, a delta-detect mode.

**What it is not.** It is not radar: ultrasound is disturbed by wind, foam, condensation, soft targets and temperature, and the manuals state that condensation on the probe makes the reading zero. It is not a contact sensor — the DDS20 must be bonded to the outside of the tank wall with couplant to see anything. And the DDS04 is a converter only: with no probe attached it reports 0.

### Variant, probe and order-code matrix

The four model rows are the whole LoRaWAN family; each is ordered as `-LB-XX` (8500 mAh Li-SOCl₂) or `-LS-XX` (solar + 3000 mAh Li-ion).

| Model               | What it measures                        | Range           | Accuracy          | Beam            | Cable           | Enclosure                          |
| ------------------- | --------------------------------------- | --------------- | ----------------- | --------------- | --------------- | ---------------------------------- |
| DDS04-LB/LS + probe | 4 independent distances                 | probe dependent | probe dependent   | probe dependent | probe dependent | converter: not stated, probes IP67 |
| DDS20-LB/LS         | liquid level through the container wall | 20–2000 mm      | ±(5 mm + S·0.5 %) | not stated      | 25 cm           | IP66                               |
| DDS45-LB/LS         | flat object                             | 30–4500 mm      | ±(1 cm + S·0.3 %) | 60°             | 25 cm           | IP66                               |
| DDS75-LB/LS         | flat object                             | 280–7500 mm     | ±(1 cm + S·0.3 %) | 40°             | 25 cm           | IP66                               |

**Probes for the DDS04** (sold separately, §1.4.1; all IP67, 1.5 m cable, temperature compensated, blind spot from 0 to the minimum range):

| Probe   | Range      | Beam  | Notes                        |
| ------- | ---------- | ----- | ---------------------------- |
| A01A-15 | 28–750 cm  | \~40° | flat object, general purpose |
| A02-15  | 3–450 cm   | \~60° | flat object, rubbish bin     |
| A13-15  | 25–200 cm  | \~20° | narrow beam for bins         |
| A16-15  | 50–1500 cm | \~40° | long distance                |

`S` is the measured distance, so the error grows with range. Channel order in the FPort 2 frame follows the probe mapping in §2.2; DDS04 §1.4.5 also documents an `A13-16` probe that the order list does not offer. Excluded: `DDS04-NB`, `DDS20-NB`, `DDS75-CB`, `DDS75-NB` and `DDS75-NS` (NB-IoT / LTE-M).

### Official specifications

| Parameter              | Official figure                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Protocol               | LoRaWAN 1.0.3, OTAA, Class A (default)                                               |
| Bands                  | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; 862–1020 MHz                 |
| Radio                  | +22 dBm constant output, −139 dBm receiver sensitivity                               |
| Supply                 | built-in battery, 2.5–3.6 V                                                          |
| Operating temperature  | −40…85 °C (node); DDS45/DDS75 rated environment −15…60 °C                            |
| Battery (-LB)          | 8500 mAh Li-SOCl₂, self-discharge <1 %/year at 25 °C, 130 mA continuous, 2 A for 1 s |
| Battery (-LS)          | solar panel + 3000 mAh Li-ion                                                        |
| Consumption            | 5 µA sleep at 3.3 V; 125 mA at 20 dBm; 82 mA at 14 dBm                               |
| Configuration          | BLE v5.1, UART AT commands, LoRaWAN downlinks, wireless OTA                          |
| DDS20 probe            | 20–2000 mm, ±(5 mm + S·0.5 %), 25 cm cable, IP66 enclosure                           |
| DDS45 probe            | 30–4500 mm, ±(1 cm + S·0.3 %), 60° beam, IP66                                        |
| DDS75 probe            | 280–7500 mm, ±(1 cm + S·0.3 %), 40° beam, IP66                                       |
| DDS04 probe electrical | switched 3.3 V rail with programmable dwell (`AT+3V3T`), GPIO\_EXTI interrupt input  |

The DDS45 and DDS75 manuals add a rated-environment table of their own: storage −25…80 °C and operating −15…60 °C, with 65–80 % relative humidity and a note that humidity above 90 % is only allowed below 40 °C and non-condensing. Design the installation to the tighter set of numbers.

### Specifications the manual does not publish

The manuals leave several numbers out. There is **no energy figure per measurement**, so the battery arithmetic on this page cannot be closed for the ultrasonic front end, and **no measurement rate** for the DDS04 beyond the uplink interval — how long a probe beep takes is not stated. The DDS04 section **quotes no IP rating for the converter enclosure** (only the probes are IP67) and no supply current for an external probe. The **packing section leaves device size, weight, package size and weight blank** in all four manuals. There is **no MTBF**, no beam-width measurement beyond the nominal angle, no DDS20 maximum wall thickness beyond "2 8 mm metal, best 3–5 mm; non-metal <10 mm", and **no power budget for DDS75 delta mode** even though the manual warns it is too heavy for a battery.

### Retailer claims versus the official manual

The 18 December 2026 workbook holds 24 DDS rows across IoT-Shop (IoT), Antratek and EXP-Tech. Antratek shows the price with and without VAT; IoT-Shop and EXP-Tech show one figure.

| Retailer | SKU in the workbook                                  | Price as collected                            | Official reading                   | Assessment                          |
| -------- | ---------------------------------------------------- | --------------------------------------------- | ---------------------------------- | ----------------------------------- |
| IoT-Shop | `DG-A02-15`, `DG-A13-15`                             | €23.68 each                                   | 4.5 m and 2 m probes               | Probe only — the converter is extra |
| IoT-Shop | `DG-A01A-15`, `DG-A16-15`                            | €29.63 / €86.75                               | 7.5 m and 15 m probes              | A16-15 costs three times A01A-15    |
| IoT-Shop | `DG-DDS20-LB`                                        | €65.33                                        | DDS20-LB                           | **No band in the SKU** — confirm    |
| IoT-Shop | `DG-DDS45-LS`                                        | €74.85                                        | Solar DDS45                        | The only LS row at IoT-Shop         |
| IoT-Shop | `DDS75` (no code)                                    | €83.18                                        | DDS75                              | **No band, no LB/LS split**         |
| Antratek | `DDS20-LB-EU868` / `DDS20-LS-EU868`                  | €71.34 / €77.29 incl. (€59.95 / €64.95 excl.) | DDS20-LB / -LS                     | Solar premium €5 net                |
| Antratek | `DDS45-LB-EU868`                                     | €74.91 / €62.95                               | DDS45-LB                           | Same class as DDS20-LB              |
| Antratek | `DDS75-LB-EU868` / `DDS75-LS-EU868`                  | €80.86 / €86.81 incl. (€67.95 / €72.95 excl.) | DDS75-LB / -LS                     | Range costs about €6 over DDS45     |
| Antratek | "Ultrasonic Distance Sensor (2m) / (4.5m) for DDS04" | €23.80 / €20.00 each                          | likely A13-15 / A02-15             | **Range only, no probe code**       |
| Antratek | "Ultrasonic Distance Sensor (7.5m)"                  | €29.75 / €25.00                               | likely A01A-15                     | Ask before assuming                 |
| Antratek | "Ultrasonic Distance Sensor (15m)"                   | €94.61 / €79.50                               | likely A16-15                      | Priciest probe in the family        |
| EXP-Tech | `DDS04-LB-EU868` / `DDS04-LS-EU868`                  | €53.30 / €59.80                               | converter only                     | Cheapest way into the family        |
| EXP-Tech | `DDS20-LB-EU868` / `DDS20-LS-EU868`                  | €54.60 / €61.20                               | DDS20                              | About €20 below Antratek            |
| EXP-Tech | `DDS45-LB-EU868` / `DDS45-LS-EU868`                  | €56.60 / €63.10                               | DDS45                              | Same pattern                        |
| EXP-Tech | `DDS75-LB-EU868` / `DDS75-LS-EU868`                  | €64.90 / €67.10                               | DDS75                              | LS only €2.20 more here             |
| EXP-Tech | `A02-15`, `A13-15`, `A01A-15`, `A16-15`              | €14.21 / €15.46 / €20.00 / €64.25             | probes                             | Cheaper bought directly             |
| EXP-Tech | `EXP-R51-102`, `EXP-R51-105`                         | €20.00 / €64.25                               | internal codes for A01A-15, A16-15 | Internal SKUs — confirm             |

Two retailer traps: a DDS04 row is a converter without probes, and the Antratek probe rows name a range rather than a model code. Excluded as cellular: `DDS20-NB` (Antratek €83.24), `DDS75-CB` (€98.71), `DDS75-NB` (€86.81), `DDS75-NS` (€92.76) and `DDS04-NB` (IoT-Shop €77.23).

### The official illustrations: what each figure shows

![Dragino DDS04-LB/LS four-channel ultrasonic distance converter](https://wiki.dragino.com/assets/images/image-20240106103059-2-ffef31ce7f51f1e646517cfc180a956c.png)

_The DDS04 converter: one enclosure that accepts four ultrasonic probes, with the antenna on top and the registration label on the side. Source: Dragino DDS04-LB/LS §1.1._

![DDS04 probe comparison table](https://wiki.dragino.com/assets/images/image-20250411105813-2-ab46c33273b95b11f858f771e43e4078.jpeg)

_§1.4.1's probe comparison: the four probes with range, blind spot, accuracy, beam angle, cable length and IP67 rating. Source: Dragino DDS04-LB/LS §1.4.1._

![DDS04 probe socket mapping](https://wiki.dragino.com/assets/images/image-20250411133441-28-92e9293f0068ab55778a90907495c943.jpeg)

_The §2.2 probe mapping: which terminal block each probe lands on, and the order the four distances appear in FPort 2. Source: Dragino DDS04-LB/LS §2.2._

![DDS04 FPort 5 device status payload](https://wiki.dragino.com/assets/images/image-20230805170720-3-94900633d58102d23d6b18cbec36dd68.png)

_The 7-byte FPort 5 status frame in the TTN console: sensor model 0x23, firmware, band, sub-band and battery. Source: Dragino DDS04-LB/LS §2.4.1._

![DDS04 FPort 2 four-channel uplink payload](https://wiki.dragino.com/assets/images/image-20230805170701-2-55db9b14e8132f58f08847f2e6161792.png)

_The 11-byte FPort 2 frame: battery with interrupt flag and level in the top two bits, four 2-byte distances, message type. Source: Dragino DDS04-LB/LS §2.4.2._

![DDS04 FPort 3 historical distance poll](https://wiki.dragino.com/assets/images/image-20230805173511-4-0bb8eaa4d911f918407f8c3fb532d004.png)

_A datalog poll answer: five 11-byte entries with flags, three distances and a Unix timestamp. Poll: 0x31 64CCC69E 64CCC770 05. Source: Dragino DDS04-LB/LS §2.4.3._

![Dragino DDS20-LB/LS through-container liquid level sensor](https://wiki.dragino.com/assets/images/image-20240106085949-2-fb90a78de28beaf0ace71e5c26c0493d.png)

_The DDS20: a 25 cm cable, an IP66 enclosure and a probe bonded to the outside bottom of a tank. Source: Dragino DDS20-LB/LS §1.1._

![DDS20 installation steps](https://wiki.dragino.com/assets/images/image-20250411144551-2-7d31187151c466ec9a1b6fc4dd15f9cd.jpeg)

_§1.5's installation sequence: bottom-centre mounting, polishing, the coupling-paste test with the blue LED, then AB epoxy. Source: Dragino DDS20-LB/LS §1.5._

![DDS20 ACT button and LED behaviour](https://wiki.dragino.com/assets/images/image-20250411150348-4-b3c9824e8356512944b9f193085713f1.jpeg)

_The ACT button table: 1–3 s for an uplink and BLE, longer than 3 s to activate and join, five presses for deep sleep. Source: Dragino DDS20-LB/LS §1.9._

![DDS20 FPort 5 device status payload](https://wiki.dragino.com/assets/images/DDS20-446af08e158a953cdd32a27330d945ef.png)

_The 7-byte FPort 5 status frame with sensor model 0x29 for the DDS20. Source: Dragino DDS20-LB/LS §2.3.1._

![DDS20 payload decoded in The Things Stack](https://wiki.dragino.com/assets/images/image-20250411151332-12-5b4ee18915dbbb3e33543c318957a395.jpeg)

_The TTN v3 formatter output for the DDS20: battery, distance, interrupt, DS18B20 temperature and sensor flag. Source: Dragino DDS20-LB/LS §2.3.7._

![DDS20 Unix timestamp example](https://wiki.dragino.com/assets/images/image-20250411151504-14-cb3bc431221012f8c0a3ad05c40796b2.jpeg)

_The epoch-converter example the manual uses to set the clock with AT+TIMESTAMP or downlink 0x30. Source: Dragino DDS20-LB/LS §2.6.3._

![Dragino DDS45-LB/LS ultrasonic distance sensor](https://wiki.dragino.com/assets/images/image-20240105170413-2-9ec76527c41c4664128af3677cee6077.png)

_The DDS45: 30–4500 mm flat-object range, 60° beam, 25 cm cable and IP66 enclosure. Source: Dragino DDS45-LB/LS §1.1._

![DDS45 effective measurement range and beam pattern](https://wiki.dragino.com/assets/images/image-20250410153832-2-6540e44c8997ce01db2e18784ddd73d3.jpeg)

_The §1.5 beam pattern chart, drawn against the manual's PVC tube and cardboard-box targets. Source: Dragino DDS45-LB/LS §1.5._

![DDS45 ACT button and LED behaviour](https://wiki.dragino.com/assets/images/image-20250410153912-4-b3c9824e8356512944b9f193085713f1.jpeg)

_The button table repeated for the DDS45, including the LED colour sequence for activation and deep sleep. Source: Dragino DDS45-LB/LS §1.8._

![DDS45 FPort 5 device status payload](https://wiki.dragino.com/assets/images/DDS45-0e72e32a99bded583d49815c5c13bda8.png)

_The FPort 5 status frame with sensor model 0x28 for the DDS45. Source: Dragino DDS45-LB/LS §2.3.1._

![DDS45 payload decoded in The Things Stack](https://wiki.dragino.com/assets/images/image-20250410154615-13-5b4ee18915dbbb3e33543c318957a395.jpeg)

_The DDS45 decoder output in TTN v3. Source: Dragino DDS45-LB/LS §2.3.7._

![DDS45 debug-mode sample burst](https://wiki.dragino.com/assets/images/image-20230113135125-2-3601501b86eb87e891a7b78a7ff609ab.png)

_§6.6 debug output: AT+DDEBUG=1 or F1 01 makes the node send 20 raw distance samples. Source: Dragino DDS45-LB/LS §6.6._

![Dragino DDS75-LB/LS long-range ultrasonic distance sensor](https://wiki.dragino.com/assets/images/image-20240105151610-2-0bd06ba1a632da4ffa4985973bc2ea2d.png)

_The DDS75: 280–7500 mm range, 40° beam, 25 cm cable, IP66, and from v1.3 a delta-detect mode. Source: Dragino DDS75-LB/LS §1.1._

![DDS75 effective measurement range and beam pattern](https://wiki.dragino.com/assets/images/image-20250410091128-2-6540e44c8997ce01db2e18784ddd73d3.jpeg)

_The DDS75 beam pattern in §1.5, measured against the same two reference targets. Source: Dragino DDS75-LB/LS §1.5._

![DDS75-LB mechanical drawing](https://wiki.dragino.com/assets/images/DDS75%20size-f1726551338c3d67860cc86e67acf563.jpeg)

_The LB mechanical drawing: enclosure dimensions and the 25 cm probe cable. Source: Dragino DDS75-LB/LS §1.11.1._

![DDS75 FPort 5 device status payload](https://wiki.dragino.com/assets/images/DDS75-29f62db2bdcfce367f9e1d7b71340c18.png)

_The FPort 5 status frame with sensor model 0x27 for the DDS75. Source: Dragino DDS75-LB/LS §2.3.1._

![DDS75 payload decoded in The Things Stack](https://wiki.dragino.com/assets/images/1654850829385-439-a9f6849fa15d9d12b4de543521f0fd14.png)

_The DDS75 decoder output in TTN v3. Source: Dragino DDS75-LB/LS §2.3.7._

### Package contents, packing and the ACT button

| Item                                                                                          | Included                                                                      |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| DDS04-LB/LS "4-Channels Distance Detection Sensor" converter, or DDS20 / DDS45 / DDS75 sensor | 1                                                                             |
| External antenna                                                                              | 1                                                                             |
| Ultrasonic probe                                                                              | **not included** with the DDS04 — ordered separately from the four-probe list |
| Ultrasonic coupling paste and AB epoxy                                                        | **not included** with the DDS20 — restricted for shipping, bought locally     |
| Package size / weight                                                                         | **Not published** in the manual (§8 leaves the fields blank)                  |

The DDS20 installation is a two-stage glue job: coupling paste first to find and prove the spot, then epoxy to fix it. Remove the couplant before the epoxy and hold the sensor for the 3–5 minutes the epoxy needs to set.

**Buttons and LEDs.** One ACT button and one LED, as on the other Dragino sensors: a **1–3 s press** sends an uplink and opens the BLE module for 60 s (blue blink once); a **press longer than 3 s** activates the device (green fast blink five times, three seconds of OTA mode, then the OTAA join, solid green for five seconds on success); **five presses** put it into deep sleep (red solid for five seconds).

**The DDS20 boot LED is an installation tester.** In the first 30 seconds after power-up the blue LED reports the spot: **slowly blinking** means the sensor sees the liquid level and the spot is good; **solid on** means it is powered but sees no liquid — the installation point is wrong; the LED then goes off to save battery. Fast-blinking the onboard LED four times at power-up means the sensor was detected.

### Uplink payload: bytes, sentinels and worked decodes

The DDS04 and the single-probe models do not share a payload layout, so read the model code on FPort 5 first and attach the matching decoder. Multi-byte fields are big-endian.

**FPort 5 — device status (7 bytes, all models).**

| Offset | Bytes | Field          | Decode                                                                                                                                                                                |
| ------ | ----- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | Sensor model   | `0x23` DDS04, `0x29` DDS20, `0x28` DDS45, `0x27` DDS75                                                                                                                                |
| 1–2    | 2     | Firmware       | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3      | 1     | Frequency band | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4      | 1     | Sub-band       | `0x00`–`0x08` on US915/AU915, `0x0B`–`0x0C` on CN470, `0x00` elsewhere                                                                                                                |
| 5–6    | 2     | Battery        | millivolts: `0x0B45` = 2885 mV                                                                                                                                                        |

**FPort 2 — DDS04 four-channel frame (11 bytes).**

| Offset | Bytes | Field                                    | Decode                                                                                                                                                                                             |
| ------ | ----- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2     | Battery, interrupt flag, interrupt level | `& 0x3FFF` = millivolts (e.g. `0x0B45` = 2885 mV); `(w & 0x4000) >> 14` = interrupt flag (1 = this uplink was triggered by the GPIO\_EXTI interrupt); `(w & 0x8000) >> 15` = the level on that pin |
| 2–3    | 2     | Distance, channel 1                      | millimetres                                                                                                                                                                                        |
| 4–5    | 2     | Distance, channel 2                      | millimetres                                                                                                                                                                                        |
| 6–7    | 2     | Distance, channel 3                      | millimetres                                                                                                                                                                                        |
| 8–9    | 2     | Distance, channel 4                      | millimetres                                                                                                                                                                                        |
| 10     | 1     | Message type                             | `0x01` normal uplink, `0x02` reply to a configuration downlink                                                                                                                                     |

Worked decode of the manual's frame `0D 4A 03 16 03 18 03 1A 03 15 01`: the battery word `0x0D4A` = 3402 mV with both top bits 0 — a normal uplink, EXTI pin low; channel 1 `0x0316` = 790 → 79.0 cm; channel 2 `0x0318` = 792 → 79.2 cm; channel 3 `0x031A` = 794 → 79.4 cm; channel 4 `0x0315` = 789 → 78.9 cm; message type `0x01`. The manual labels the field cm but divides the raw value by ten, so the wire unit is mm: 790, 792, 794 and 789 mm.

**FPort 2 — DDS20, DDS45, DDS75 single-probe frame (8 bytes).**

| Offset | Bytes | Field               | Decode                                                                                                                                |
| ------ | ----- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2     | Battery             | millivolts: `0x0B45` = 2885 mV                                                                                                        |
| 2–3    | 2     | Distance            | millimetres, unsigned                                                                                                                 |
| 4      | 1     | Digital interrupt   | `0x00` normal uplink, `0x01` interrupt uplink                                                                                         |
| 5–6    | 2     | DS18B20 temperature | °C × 10, two's complement: `0x0105` = 26.1 °C; `0xFF3F` = −19.3 °C; `0x0CCC` = no DS18B20 fitted (the manual prints that as 327.6 °C) |
| 7      | 1     | Sensor flag         | `0x01` ultrasonic sensor detected, `0x00` not detected                                                                                |

The distance field is the one to read with care. On **DDS20**, `0x0605` = 1541 mm; a value of `0x0000` means the board does not detect an ultrasonic sensor at all, and anything below `0x0014` (20 mm) is invalid. On **DDS45**, `0x0B05` = 2821 mm; a value below `0x001E` (30 mm) is returned as `0x00`. On **DDS75** the same `0x0B05` decodes to 2821 mm over a 280–7500 mm range. An optional DS18B20 wired to +3.3 V, 1-wire and GND fills bytes 5–6; without it the field reads `0x0CCC`.

**FPort 3 — stored history (DDS04 only, 11 bytes per entry).**

| Offset | Bytes | Field                                                                                                        |
| ------ | ----- | ------------------------------------------------------------------------------------------------------------ |
| 0      | 1     | flags: bit 7 no-ACK record, bit 6 poll reply, bits 5–2 reserved, bit 1 interrupt level, bit 0 interrupt flag |
| 1–2    | 2     | distance, channel 1 (mm)                                                                                     |
| 3–4    | 2     | distance, channel 2 (mm)                                                                                     |
| 5–6    | 2     | distance, channel 3 (mm)                                                                                     |
| 7–10   | 4     | Unix timestamp                                                                                               |

Only three channels are stored ("due to the byte limit"). Poll the window with `31 <start:4> <end:4> <interval:1>` — the manual's `31 64 CC C6 9E 64 CC C7 70 05` asks for 09:35:58 to 09:39:44 on 2023-08-04 at one record every 5 s. The first entry of the answer, `43 01 BB 0B ED 0B FE 64 CC C6 A4`, decodes as flags `0x43` (poll reply, interrupt level high, interrupt flag set), 44.3 cm, 305.3 cm, 307.0 cm and timestamp 1691141796 = 09:36:36 — the manual's `[44.3, 305.3, 307, High, True, 2023-08-04 09:36:36]`. An empty window answers with **eleven zero bytes**. One frame carries as many entries as the data rate allows: US915 DR0 1 entry, DR1 4, DR2 11, DR3 22.

### Configuration: AT commands and downlinks

The general `DLWS-005` commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`) are shared across Dragino sensors; the table below is the DDS set.

| Task                                          | AT command                                                 | Downlink                                    |
| --------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------- |
| Transmit interval                             | `AT+TDC=<ms>`                                              | `01` + 3 bytes (`0100003C` = 60 s)          |
| Interrupt mode on GPIO\_EXTI                  | `AT+INTMOD=0…3` (0 off, 1 both edges, 2 falling, 3 rising) | `06` + 3 bytes (`06000003` = rising)        |
| 3.3 V output dwell (DDS04 only)               | `AT+3V3T=<ms>` (0 always on, 65535 always off)             | `07 01` + 2 bytes (`070101F4` = 500 ms)     |
| Enable or disable probe channels (DDS04 only) | `AT+ENCHANNEL=a,b,c,d`                                     | `08` + 4 bytes (`08010100` = channel 4 off) |
| Delta detect (DDS75, v1.3+)                   | `AT+MOD=a,b,c,d`                                           | `FB` + 6 bytes (`FB 02 0001 001E 0A`)       |
| Debug burst (DDS45, DDS75)                    | `AT+DDEBUG=1`                                              | `F1 01`                                     |
| Set the clock                                 | `AT+TIMESTAMP=<unix>`                                      | `30 60 13 7A FD 00` (2021-01-29 03:03:25)   |
| Status query                                  | —                                                          | `26 01` → FPort 5                           |
| Datalog poll                                  | —                                                          | `31 <start:4> <end:4> <interval:1>`         |

**Interval and interrupt.** `AT+TDC` takes milliseconds but the downlink carries seconds in three bytes: `0100001E` = 30 s, `0100003C` = 60 s. `AT+INTMOD` maps GPIO\_EXTI: 0 disables the interrupt and turns the pin into a plain digital input, 1 triggers on both edges, 2 on the falling edge, 3 on the rising edge. The DDS04 §3.3.2 table is misprinted — it puts `AT+INTMOD=2` beside a list of all four options and its `AT+INTMOD=?` line answers `0 OK` — while the DDS45 manual prints the four modes properly. Take the mapping from the DDS45 text and confirm the stored value with `AT+INTMOD=?`.

**Channel mask saves battery.** A DDS04 carrying two probes still fires the empty sockets unless you mask them: `AT+ENCHANNEL=1,1,1,1` is the default, `AT+ENCHANNEL=1,1,0,0` disables channels 3 and 4, and the downlink is the same four flags after command `08`. The disabled channel still occupies its two bytes in the FPort 2 frame, so a masked channel reads as zero rather than disappearing.

**DDS75 delta detect (v1.3+).** `AT+MOD=a,b,c,d`: `a=1` normal, `a=2` delta detect; `b` sampling interval in seconds; `c` threshold in centimetres — a burst is armed when the absolute change since the last sample is at least the threshold; `d` how many samples to send after the trigger (5–20). `AT+MOD=?` answers `1,0,0,0` in the default mode and `AT+MOD=2,1,30,10` is the manual's example, written as `FB 02 0001 001E 0A`. The manual warns twice that **consumption in this mode is high and the device is not suitable to be battery powered**. While a burst is running the node ignores new triggers and returns to idle sampling when it has sent.

**Datalog and time.** `AT+PNACKMD=1` enables the log: uplinks go out confirmed, an uplink with no ACK is stored as a no-ACK record, and after the next ACK the node replays the backlog about every 10 s. `AT+SYNCMOD=1` (default) makes the node send `DeviceTimeReq` after joining, so the server must answer with `DeviceTimeAns`: LoRaWAN 1.0.3 or later — TTN v3, ChirpStack and Loriot qualify, a v1.0.2 server silently drops the frame. `AT+SYNCTDC` sets how often time is re-requested (10 days by default); set the clock by hand with `AT+TIMESTAMP=<unix>`.

**DDS45/DDS75 debug burst.** FAQ 6.6: if readings jump or disagree with a tape measure, check for condensation or oil on the probe, then send `AT+DDEBUG=1` or downlink `F1 01`. The node answers with 20 raw samples in one long frame to return to Dragino for analysis.

### Downloads and technical documents

| Resource                              | Link                                                                                           |
| ------------------------------------- | ---------------------------------------------------------------------------------------------- |
| DDS04 decoder folder                  | https://github.com/dragino/dragino-end-node-decoder/tree/main/DDS04-LB                         |
| DDS20 / DDS45 / DDS75 decoder folders | https://github.com/dragino/dragino-end-node-decoder/tree/main/DDS20-LB · /DDS45-LB · /DDS75-LB |
| Full decoder repository               | https://github.com/dragino/dragino-end-node-decoder                                            |
| DDS04 manual                          | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/dds04-lb/              |
| DDS20 manual                          | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/dds20-lb/              |
| DDS45 manual                          | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/dds45-lb/              |
| DDS75 manual                          | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/dds75-lb/              |
| Firmware images and flash loader      | https://www.dragino.com/downloads/                                                             |
| Battery information and replacement   | Dragino "Battery Info & Power Consumption Analyze" (linked from §4 of each manual)             |
| Dragino support                       | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                           |

There is one decoder per model because the FPort 2 layouts differ: the DDS04 function reads the interrupt bits out of the battery word, the other three assume the 8-byte frame.

### Frequently asked questions

**Why does the distance read 0 or "no sensor"?** FAQ 6.5 on all four manuals: the target is inside the blind spot, the probe wiring is disconnected, or the server runs the wrong decoder. On the DDS04 the blind spot is 0–28 cm for the A01A-15 and 0–50 cm for the A16-15. On the DDS20 a reading stuck at `0x0000` is almost always the installation — §1.5: polish the paint off, use couplant, mount at the bottom centre.

**Can I use a DDS in a condensing environment?** No. FAQ 6.2 on the DDS20, DDS45 and DDS75: condensation on the probe distorts the reading and the device will always return 0. A wet bin or a cold tank in a humid room is the wrong application for ultrasound.

**Can I run delta detect on a DDS75-LB?** The manual says no: consumption in delta mode is high and the device is not suitable to be battery powered. Use a DDS75-LS, or feed the node externally, and keep `b` as long as the application tolerates.

**The AT command input does nothing over UART.** FAQ 6.4: the console shows output but not your typing because the terminal is not appending ENTER. Enable line termination — or use BLE, Dragino's recommended route.

**No LED on the solar model when I press the button.** The Li-ion cell has tripped its protection circuit: expose the solar panel to direct sunlight to wake it (FAQ 6.5 on the DDS04, 6.7 on the DDS45 and DDS75).

**Why can't I join TTN v3 in US915 or AU915?** Channel mapping — the sub-band on the server must match the node (FAQ 6.2 on the DDS04, 6.3 elsewhere).

### Step-by-step: register and commission on a LoRaWAN network server

Dragino DDS ultrasonic distance sensors is a LoRaWAN 1.0.3 Class A ultrasonic distance sensor family that measures the gap between a probe face and a target and reports the result on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino DDS ultrasonic distance sensors the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant on all four models; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `dds-ultrasonic-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The DDS family joins with OTAA and runs Class A: it opens its receive windows only after an uplink. On TTN choose LoRaWAN 1.0.3 and the matching frequency plan, then enter the DevEUI, JoinEUI and AppKey from the label. A downlink — an interval change, a channel mask, a delta-mode command or a datalog poll — waits for the next uplink, because there is no always-listening receiver.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/DDS04-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

On this family the measurement frame is **FPort 2** (11 bytes for the four-channel DDS04, 8 bytes for the single-probe DDS20, DDS45 and DDS75), the device-status frame is **FPort 5** and answers downlink `26 01`, and the stored history is replayed on **FPort 3**. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes, stated in §2.1 of all four manuals and set with `AT+TDC` or downlink `01` plus three bytes; every manual's own `AT+TDC=?` transcript nevertheless answers `30000 OK`, i.e. 30 s, so read the value back on the unit you received. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The battery-powered -LB models ship with an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS replaces the primary cell with a solar panel and a 3000 mAh Li-ion cell. Published consumption is **5 µA** in sleep at 3.3 V, **125 mA** at +20 dBm transmit (82 mA at +14 dBm), a 130 mA continuous ceiling and a 2 A, 1-second boost allowance. Assume one uplink every 20 minutes — 72 cycles a day — and 0.3 s of transmit airtime per cycle:

`5 µA × 24 h = 0.12 mAh/day` of sleep charge.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` of transmit charge.

That is `0.87 mAh/day`, which divides into 8500 mAh as roughly `9,770 days`, or about `26.8 years`. The number is **a floor, not a forecast**: no manual publishes energy per ultrasonic measurement, and a DDS04 fires up to four probes per cycle, so measure one cycle with a coulomb counter before promising "up to 5 years".

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant on all four models maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

All four models are +22 dBm parts with a −139 dBm receiver, the same radio budget as the other Dragino LoRaWAN sensors; the probe does not change the radio, but the measurement does change the energy bill — and on a DDS04 it changes it four times per cycle. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The radio figure is the easy half. These sensors look down into a bin, a tank, a shaft or a sewer, and the enclosure is usually clamped to steel or bolted in a concrete chamber with a short whip antenna on the lid. That is where the 55.8 dB of free-space margin disappears. Keep the antenna vertical and clear of the probe cable, and do not hide the enclosure behind metal sheeting.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The DDS04 also switches a 3.3 V rail onto its terminal block (`AT+3V3T`, downlink `07 01 …`) that is turned on before each sampling window and switched off afterwards; `AT+3V3T=0`, the default, leaves it permanently on and `65535` turns it off. The single-probe models wire their probe to the board directly and do not document this command.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode       |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino DDS ultrasonic distance sensors; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The Li-SOCl₂ pack is **not rechargeable**: never connect a charger or a solar panel to a -LB unit. Self-discharge is `<1 % per year at 25 °C`, and the 2 A boost allowance is the SPC1520 pulse capacitor, not the cell. On a -LS a flat Li-ion cell drops into protection mode and the LEDs stay dark — expose the solar panel to light to wake it.

### Deployment scenarios

#### Four bins, one node: a DDS04 in a waste station

A roofed refuse point with four bins under one DDS04: `A02-15` probes over three narrow openings and an `A16-15` over the deep one. Mount every probe perpendicular to the surface it looks at — ultrasound measures the shortest path, so a tilted probe reads long and the fill level is wrong. Set `AT+TDC` to 30 minutes for a bin that fills slowly, and wire the door switch to GPIO\_EXTI with `AT+INTMOD=3` so an opened lid brings an immediate uplink.

**What to verify**: the §2.2 probe map against the wiring — a probe on the wrong socket reads the wrong bin. Wave a hand under each probe after commissioning and watch the right field of the FPort 2 frame move.

#### Through-container level on a sealed steel tank: the DDS20

§1.5 is a procedure, and skipping a step is the usual reason a DDS20 reports zero. Put the sensor at the **bottom centre** of the tank, label and LED facing outward, flat face against the steel. Painted tank? Take the paint off with coarse paper, then polish the metal until it shines — not on bare metal or non-metal. Power it and read the blue LED: a slow blink means the spot sees liquid, solid means it does not. With couplant in place it should keep blinking; only then remove the couplant, bond it with AB epoxy and hold it for the three to five minutes the glue needs.

**What to verify**: wall thickness against §1.4 — 2–8 mm for pure metal with 3–5 mm the best zone, under 10 mm for non-metal, container regular and smooth, liquid without irregular deposit, no condensation.

#### A sump or a silo, and delta detect: the DDS75

A 6 m sump with a 40° beam: the DDS75 covers 280–7500 mm, but at 3 m its cone already spans about 2 m, so a narrow shaft needs the probe centred to avoid the walls. If the job is not "read the level every 20 minutes" but "tell me what happened while the hatch was open", turn on delta detect (`AT+MOD=2,1,30,10`): sample every second, fire a burst of ten samples when the distance moves 30 cm or more, and send them in one uplink.

**What to verify**: the power warning is in the manual twice — this mode samples continuously and the -LB cell will not last. Plan external power or a -LS, and remember the node answers no new trigger until the burst has been sent.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino DDS ultrasonic distance sensors. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                        |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All four DDS04 channels read 0               | Probes not seated in the sockets, or the channels are masked                             | Check the §2.2 probe map and `AT+ENCHANNEL=?`                                                                                                                                                                                                              |
| One channel is 0 while three are fine        | That probe is unplugged, masked or looking at nothing                                    | Swap it to a known-good socket; keep the target outside the blind spot                                                                                                                                                                                     |
| Reading jumps between two values             | Wind, foam or a soft target such as cardboard or cloth                                   | Aim at a hard flat target, average on the server, look at `AT+DDEBUG` samples                                                                                                                                                                              |
| Distance reads long by a fixed amount        | The measurement starts at the probe face, not at the tank rim                            | Subtract the standoff in the decoder or mount the probe at the rim                                                                                                                                                                                         |
| DDS20 always returns `0x0000`                | No couplant, paint not polished, sensor not at the bottom centre, or condensation        | Re-run the blue-LED test: slow blink is good, solid is a bad spot                                                                                                                                                                                          |
| DDS20 reading drifts with temperature        | Wall thickness, liquid temperature and container material shift the speed of sound       | Re-check at the working temperature; §1.7 notes blind zone and limit height differ by container                                                                                                                                                            |
| DDS45 or DDS75 gives wild numbers            | Condensation or oil film on the face, or a temperature change                            | Clean the face, run `AT+DDEBUG=1`, send the 20 raw samples to Dragino (FAQ 6.6)                                                                                                                                                                            |
| DDS75 delta mode flattens the battery        | It samples every second by design                                                        | Move to external power or a -LS, or lengthen `b`                                                                                                                                                                                                           |
| History poll answers eleven zero bytes       | No records in the window, or `AT+PNACKMD=0`                                              | Enable the log, check the window uses Unix seconds and covers the records                                                                                                                                                                                  |
| No LED on an -LS unit                        | Li-ion protection circuit tripped in a flat cell                                         | Expose the solar panel to direct sunlight and retry                                                                                                                                                                                                        |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                        |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                       |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send downlink `26 01` and confirm the FPort 5 frame shows the model code — `0x23` DDS04, `0x29` DDS20, `0x28` DDS45, `0x27` DDS75 — plus firmware, band, sub-band and battery |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                      |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                         |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                            |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                   |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                          |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                              |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                         |

### References and validation

This page was written from the Dragino Documentation Center article **DDS04-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/dds04-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino DDS ultrasonic distance sensors was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Six source details need handling. **The default interval** is called 20 minutes in §2.1 of every manual while §3.3.1's own `AT+TDC=?` transcript returns `30000` — 30 s — so the shipped value must be read back. **The DDS04 distance unit** is described as centimetres in §2.4.2, yet the worked example divides `0x0316` (790) by ten to print 79 cm, so the wire value is millimetres; the DDS20, DDS45 and DDS75 manuals say mm outright. **An A13-16 probe** is documented in DDS04 §1.4.5 but appears in no order list (§7.2 offers four probes) and in no retailer row. **The rated environment** in DDS45 and DDS75 §1.4 is −15…60 °C operating and −25…80 °C storage, against the −40…85 °C that §1.3 states for the node; the DDS20 gives no such table. **The DDS20 range wording** calls 20–2000 mm the valid level range while §2.3.3 invalidates anything below `0x0014` (20 mm), and the thickness line is printed as "2 8mm" for metal. **Packing size and weight** are blank in all four manuals.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino PS-LB/LS pressure and level](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino LDS LiDAR sensors](dragino-lds12-lds25-lds40-lidar-distance-sensor.md) · [Dragino MDS radar level sensors](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
