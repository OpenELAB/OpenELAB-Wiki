---
description: >-
  Dragino PS-LB/LS LoRaWAN pressure and liquid-level sensor guide: thread,
  immersion, food-safety and differential probe types, 0-20 mA and 0-30 V
  inputs, AT+PROBE scaling, FPort 2 and FPort 5 payload d
keywords:
  - Dragino PS-LB
  - Dragino PS-LS
  - LoRaWAN pressure sensor
  - PS-LB liquid level sensor
  - PS-LB payload decoder
  - PS-LB FPort 2
  - AT+PROBE
  - 4-20mA to LoRaWAN
  - PS-LB immersion probe
  - PS-LB-D differential pressure
  - PS-LB-NA analog node
  - PS-LB datalog
  - PS-LB battery life
  - PS-LB report on change
  - Dragino PS-LB troubleshooting
---

# Dragino PS-LB/LS LoRaWAN Pressure and Liquid Level Sensor: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the battery **PS-LB** and solar **PS-LS** pressure transmitters in four probe families: threaded **PS-LB/LS-Txx-YY** (TG2/TG4 threads), immersion **PS-LB/LS-Ixx-YY** (I2 to I30), food-safety threaded **PS-LB/LS-Fxx-YY** (FG2/FG4), differential **PS-LB/LS-Dxx-YY**, and the bare analog node **PS-LB-NA / PS-LS-NA**. Order codes are `PS-LB-XX-YY` or `PS-LS-XX-YY`, where `YY` is the band (EU433, CN470, EU868, IN865, KR920, AS923, AU915, US915). The cellular **-NB**, **-CB** and **-NS** variants are different products and are excluded here.
{% endhint %}

### What Dragino PS-LB/LS pressure sensor is — and what it is not

The Dragino PS-LB and PS-LS are **LoRaWAN pressure transmitters with a field-replaceable probe**. The enclosure does the LoRaWAN work — 8500 mAh Li-SOCl₂ cell on the PS-LB, solar panel plus a 3000 mAh Li-ion cell on the PS-LS, Bluetooth 5.1 for configuration, wireless OTA and a controllable 3.3 V, 5 V and 12 V sensor supply — and the probe supplies the physics.

The signal path is unusual and worth stating plainly: the probe is a **4–20 mA loop transmitter** and the node measures that current on its `IDC_IN` input, on a 0–20 mA range with 0.02 mA accuracy and 0.001 mA resolution. The manual's own example is `12 mA = 50 % of full scale`, so a 0–3 m immersion probe reads 1.5 m of water and a 0–1 MPa thread probe reads 0.5 MPa. The node has **no idea which probe is attached** until you tell it: `AT+PROBE=aabb` (downlink `08 aa bb`) writes a two-byte model code that the payload carries on every uplink, and the decoder uses that code to turn milliamps into metres or megapascals. Without it the server reports a raw current.

The family also carries a second, independent input: `VDC_IN`, a 0–30 V voltage channel (0.02 V accuracy), plus two digital inputs `IN1`/`IN2` and a separate interrupt pin that the firmware calls `EXTI`. Together they let one node report a loop-powered pressure, a 0–10 V level transducer and a tank-high switch at the same time. The **PS-LB-NA / PS-LS-NA** is the same board sold without a probe, for exactly that job.

What the family is **not**: not a 0–5 V ratiometric logger, not a class-licensed unit for a hazardous area, not a data logger with a display, and not cellular. The **-NB**, **-CB** and **-NS** rows are NB-IoT/LTE-M siblings with their own manuals. It is also not a substitute for a certified overfill system: the node reports one reading per interval and a radio link is not a safety interlock.

### Variant, probe and order-code matrix

The order code is `PS-LB/LS-<range code>-<band>` and the range code selects the probe.

| Code                    | Probe family              | Range and accuracy                                                           | Notes                                                                          |
| ----------------------- | ------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `-TG2-x`, `-TG4-x`      | Thread (gauge) type       | `-0.1 to 60 MPa` depending on letter; 0.2 % FS, overload 200 % FS, −20…60 °C | G1/2 or G1/4 thread, 316-type wetted parts, cable gland entry                  |
| `-Ixx`                  | Immersion (level) type    | 0 to _xx_ m, custom up to 100 m; 0.2 % FS, IP68, 316 stainless steel         | `xx` = cable length **and** depth range (I5 = 5 m cable, 0–5 m water), 0–50 °C |
| `-FG2-x`, `-FG4-x`      | Food-safety thread        | `−100 kPa to 100 MPa`; 316L, IP65, 4–20 mA, 24 V, compensating 10–70 °C      | Viscous media: milk, paints, pulp, cement, concrete pumps                      |
| `-Dxx`                  | Differential air pressure | `−100 Pa to 100 kPa` options; 0.5 % FS, 0.05 % resolution, overload 300 % FS | **Indoor only**, PU tube 8 mm OD × 5 mm ID, −20…60 °C                          |
| `PS-LB-NA` / `PS-LS-NA` | No probe (bare node)      | IDC 0–20 mA and VDC 0–30 V inputs                                            | Bought with an M12, M16 or M20 hole for your own cable gland                   |

Thread-letter decoding for the `-T` series is not printed in the manual: the workbook rows show `-TG2-A` = 0–0.6 MPa, `-TG2-B` = 0–1 MPa, `-TG4-B` = 0–1 MPa, `-TG4-G` = 0–60 MPa, `-TG4-H` = −0.1–0 MPa, `-TG4-I` = −0.1–0.1 MPa and `-TG2-C` = 0–1 MPa, while the firmware's letter list runs `A→01` to `L→0C`. Band codes `YY`: EU433, CN470, EU868, IN865, KR920, AS923, AU915, US915 — band is firmware, not a switch, so flash the right image (§6.3). The differential sensor has its own order line `PS-LB-Dxx-YY` / `PS-LS-Dxx-YY`.

### Official specifications

| Parameter                    | PS-LB / PS-LS                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| LoRaWAN                      | 1.0.3 Class A, OTAA                                                                               |
| Frequency                    | Band 1 862–1020 MHz; Band 2 410–528 MHz                                                           |
| Transmit power / sensitivity | +22 dBm constant / down to −139 dBm                                                               |
| Supply                       | PS-LB: 8500 mAh Li-SOCl₂ (ER26500 + SPC1520), 2.5–3.6 V. PS-LS: solar + 3000 mAh Li-ion           |
| Consumption                  | Sleep 5 µA @3.3 V; TX 125 mA @20 dBm, 82 mA @14 dBm; max continuous 130 mA; boost 2 A for 1 s     |
| Battery self-discharge       | `<1 %/year` at 25 °C                                                                              |
| Configuration                | Bluetooth 5.1, AT commands, LoRaWAN downlinks, wireless OTA                                       |
| Current input                | 0–20 mA, accuracy 0.02 mA, resolution 0.001 mA                                                    |
| Voltage input                | 0–30 V, accuracy 0.02 V, resolution 0.001 V                                                       |
| Digital inputs               | IN1, IN2 and one interrupt pin (EXTI)                                                             |
| Switched outputs             | 3.3 V, 5 V and 12 V, timer controlled by `AT+3V3T` / `AT+5VT` / `AT+12VT`                         |
| Operating temperature        | −40…85 °C (node); probe limits are tighter — 0–50 °C immersion, −20–60 °C thread and differential |
| MCU                          | 48 MHz ARM, 256 KB flash, 64 KB RAM                                                               |
| Storage                      | Datalog from v1.1 with timestamp; 416 pages of flash print via `AT+PDTA`                          |

The two probe-side numbers to design around are the **loop compliance** and the **warm-up window**. The node switches 3.3 V, 5 V or 12 V onto the probe terminal for a programmable dwell, so a two-wire 4–20 mA probe needs a supply that can reach its minimum excitation voltage at 20 mA plus loop drop, and the dwell must be long enough for the probe's electronics to settle. Neither figure is in the manual: measure them.

### Specifications the manual does not publish

The manual does not publish several numbers a designer needs. There is **no battery-life table or current budget for the probe rail**: the battery page is a separate document, and the 5 µA / 125 mA figures exclude the loop. There is **no table mapping thread letters to pressure ranges** — the firmware's `AT+PROBE` list (`A` to `L`) and the retailer SKUs diverge, and only the order table and the workbook rows identify which letter is 0–1 MPa. The **packing section leaves package size and weight blank**. There is **no stated accuracy for the 4–20 mA conversion** as a system (probe 0.2 % FS plus ADC 0.02 mA), no **long-term drift figure for the food-safety probe** (it prints `≤0.2 %FS/°C`, a temperature coefficient, where the other sections give per-year stability), and no **cable-length limit** for the 12 V rail. The **maximum `AT+PROBE` code** is not stated beyond `0x0C`. There is no error code for a probe that is open-circuit: it reads as a current below 4 mA.

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 28 PS-LB/LS rows across IoT-Shop (IoT), Antratek and EXP-Tech. Antratek lists the price with and without VAT; IQT and EXP-Tech publish one figure.

| Retailer            | SKU in the workbook                                                | Price as collected              | Official reading                      | Assessment                                                   |
| ------------------- | ------------------------------------------------------------------ | ------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| IoT-Shop            | `DG-PS-LB-TG2-C-EU868`                                             | €114.12                         | PS-LB, G1/2 thread, 0–1 MPa           | Cheapest threaded PS-LB row                                  |
| IoT-Shop            | `DG-PS-LB-TG2-A-EU868`                                             | €126.02                         | PS-LB, G1/2, 0–0.6 MPa                | Range is not visible in the name — confirm before ordering   |
| IoT-Shop            | `DG-PS-LB-I2-EU868`                                                | €118.88                         | PS-LB, immersion, 0–2 m               | Entry-level level probe                                      |
| IoT-Shop            | `PS-LB-TG4` (no band)                                              | €111.74                         | PS-LB, G1/4 thread                    | **Band and range missing from the row**                      |
| Antratek            | `PS-LB-TG2-A-EU868`                                                | €153.51 incl. / €129.00 excl.   | PS-LB, G1/2, 0–0.6 MPa                | Consistent with the thread range                             |
| Antratek            | `PS-LB-TG2-B-EU868`                                                | €153.51 / €129.00               | PS-LB, G1/2, 0–1 MPa                  | Same price as the 0–0.6 MPa part                             |
| Antratek            | `PS-LB-TG4-B`, `-G`, `-H`, `-I`                                    | €153.51 / €129.00 each          | G1/4: 0–1, 0–60, −0.1–0, −0.1–0.1 MPa | Four ranges at one price — order by range code               |
| Antratek / EXP-Tech | `PS-LB-I5-EU868`                                                   | €153.51 / €129.00 · EXP €97.80  | Immersion, 0–5 m                      | EXP-Tech is €31 below Antratek net                           |
| Antratek / EXP-Tech | `PS-LB-I10-EU868`                                                  | €177.31 / €149.00 · EXP €110.30 | Immersion, 0–10 m                     | Price rises with cable length                                |
| Antratek / EXP-Tech | `PS-LB-I20-EU868`                                                  | €224.91 / €189.00 · EXP €139.90 | Immersion, 0–20 m                     | Same pattern                                                 |
| EXP-Tech            | `PS-LB-I15-EU868`, `-I30-EU868`                                    | €138.00, €166.90                | Immersion, 0–15 m, 0–30 m             | Only EXP-Tech stocks these lengths                           |
| Antratek            | `PS-LB-FG2-K`, `FG4-K`                                             | €224.91 / €189.00               | Food-safety thread, 0–50 kPa          | `-FG2-K` = G1/2, `-FG4-K` = G1/4                             |
| Antratek            | `PS-LB-D10`, `PS-LB-D-04`                                          | €153.51 / €129.00               | Differential: −100–100 Pa; 0–1 kPa    | The `-D-04` spelling is a retailer form                      |
| Antratek / EXP-Tech | `PS-LB-NA-EU868-M12`                                               | €65.39 / €54.95 · EXP €42.80    | Bare analog node, M12 hole            | Cheapest way into the family                                 |
| Antratek            | `PS-LB-NA-EU868-M20`, EXP `EXP-R51-244`                            | €54.95 net / €42.80             | M20 hole                              | The EXP SKU is an internal code — confirm it is the M20 unit |
| Antratek            | `PS-LS-I5` … `PS-LS-I30`, `PS-LS-TG2-B`, `PS-LS-FG2-L`, `PS-LS-NA` | €165.41 to €284.41 incl.        | Solar PS-LS equivalents               | The solar version costs about €12 more than the battery unit |
| Antratek            | `PS-LS-TG2-B-EU868`                                                | €165.41 / €139.00               | PS-LS, G1/2, 0–1 MPa                  | Consistent with PS-LB pricing plus the solar premium         |

Retailer naming omits the range for most rows: `PS-LB-TG2-A` and `PS-LB-TG2-B` differ only by one letter yet are 0–0.6 MPa and 0–1 MPa. Ask the seller to confirm the letter-to-range mapping in writing. Excluded from this page: all `-NB`, `-CB` and `-NS` cellular rows, and the `WSS-22` to `WSS-27` RS485 probes that belong to the WQS and WSC2 pages.

### The official illustrations: what each figure shows

![Dragino PS-LB/LS LoRaWAN pressure sensor with immersion probe](https://wiki.dragino.com/assets/images/1776129578952-286-1f619618913a4d49ff17a88a01a9d62d.png)

_The PS-LB/LS enclosure and probe: an IP67 housing with the antenna on top and the probe cable entering through a gland. The same board is sold as the solar PS-LS and with thread, food-safety or differential probes. Source: Dragino PS-LB/LS §1.1._

![PS-LB/LS pin definitions](https://wiki.dragino.com/assets/images/1675072568006-274-dc4739db81de4d6b5a6c43ce2d887c96.png)

_The terminal map of the PS-LB/LS board: the 4–20 mA loop input (`IDC_IN`), the 0–30 V input (`VDC_IN`), the IN1 and IN2 digital inputs, the separate interrupt terminal (EXTI) and the switched 3.3 V, 5 V and 12 V outputs. Wiring follows this drawing, not a generic RS485 pinout. Source: Dragino PS-LB/LS §1.8._

![PS-LB/LS FPort 5 device status payload](https://wiki.dragino.com/assets/images/1675144504430-490-bea4eed564d38772744a07c461f3ecf9.png)

_The 7-byte FPort 5 status frame: sensor model `0x16`, firmware, frequency band, sub-band and the 2-byte battery voltage. The server sends downlink `26 01` to ask for it again after the join. Source: Dragino PS-LB/LS §2.3.1._

![PS-LB/LS FPort 2 sensor value payload](https://wiki.dragino.com/assets/images/1675144608950-310-5d02838f8693bc682b7e403d5a18b00d.png)

_The 9-byte FPort 2 measurement frame: battery, probe model, the 0–20 mA value, the 0–30 V value and the IN1/IN2/interrupt flag byte. The probe model in bytes 2–3 is what tells the decoder whether the current is a depth in metres or a pressure. Source: Dragino PS-LB/LS §2.3.2._

![PS-LB/LS datalog uplink payload on FPort 3](https://wiki.dragino.com/assets/images/image-20250117104837-3-61e1431a0a71c4d9f7356861547b3775.png)

_The 11-byte per-entry datalog record: probe model, VDC in millivolts, IDC in microamps, the IN1/IN2/exti flag byte and a 4-byte Unix timestamp. An empty poll window answers with eleven zero bytes. Source: Dragino PS-LB/LS §2.6.5._

![Measuring the depth of liquids other than water](https://wiki.dragino.com/assets/images/image-20240329175044-1-fec3fa2ec4f01da488ab0559439e1f67.png)

_FAQ 6.4's calibration method: take the current at two known depths, derive milliamps per metre, and replace the water assumption in the decoder. The worked example uses 2.04 m and 0.51 m. Source: Dragino PS-LB/LS §6.4._

### Package contents, packing and the ACT button

Packing is short and the manual leaves the logistics fields empty.

| Item                                                                                                | Quantity                             |
| --------------------------------------------------------------------------------------------------- | ------------------------------------ |
| PS-LB/LS-Txx or -Ixx pressure/level sensor, or -Dxx differential sensor, or -Fxx food-safety sensor | 1                                    |
| External antenna                                                                                    | 1                                    |
| Package size / weight                                                                               | **Not published** in the manual (§8) |

No probe is included with the **PS-LB-NA / PS-LS-NA** analog node, no cable gland is itemised for the `-NA` variants beyond the hole option you order (M12, M16, M20), and the differential-pressure kit adds a **PU air tube** and **two white plastic mounting parts**. For the `-Dxx`, the tube is 8 mm outer diameter with a 5 mm inner bore and the manual says to cut it to length on site and to **warm the ends** to seat them on the spigots.

**Buttons and LEDs.** One ACT button and one LED, as on the other Dragino sensors: a **1–3 s press** sends an uplink and opens the BLE module for 60 s (blue blink once); a **press longer than 3 s** activates the device (green fast blink five times, three seconds of OTA mode, then the OTAA join, solid green for five seconds on success) and also opens BLE regardless of whether the join succeeded; **five presses** put it into deep sleep (red solid five seconds). A brand-new node in deep sleep answers nothing — the long press is what wakes it.

### Uplink payload: bytes, sentinels and worked decodes

Four uplink shapes plus two modes share the same FPort 2 header. Read the port before you decode.

**FPort 5 — device status (7 bytes).** Sent after join and again on downlink `26 01`.

| Offset | Bytes | Field          | Decode                                                                                                                                                                                |
| ------ | ----- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | Sensor model   | `0x16` for PS-LB/LS                                                                                                                                                                   |
| 1–2    | 2     | Firmware       | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3      | 1     | Frequency band | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4      | 1     | Sub-band       | `0x00`–`0x08` on US915/AU915, `0x0B`–`0x0C` on CN470, `0x00` elsewhere                                                                                                                |
| 5–6    | 2     | Battery        | Millivolts: `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                    |

Worked status frame: `16 01 00 01 00 0B 45` → PS-LB, v1.0.0, EU868, sub-band `0x00`, 2.885 V.

**FPort 2 — the 9-byte measurement frame.**

| Offset | Bytes | Field                    | Decode                                                                |
| ------ | ----- | ------------------------ | --------------------------------------------------------------------- |
| 0–1    | 2     | Battery                  | Millivolts, e.g. `0x0B45` = 2885 mV                                   |
| 2–3    | 2     | Probe model              | `AT+PROBE` code, e.g. `0x0003` = 3 m water depth                      |
| 4–5    | 2     | 0–20 mA value (`IDC_IN`) | `0x27AE` = 10158 → 10.158 mA                                          |
| 6–7    | 2     | 0–30 V value (`VDC_IN`)  | `0x138E` = 5006 → 5.006 V                                             |
| 8      | 1     | IN1 & IN2 & interrupt    | bit 3 IN1 level, bit 2 IN2 level, bit 1 exti level, bit 0 exti status |

Worked decode of `0B 45 00 03 27 AE 13 8E 09`: battery 2885 mV; probe model `0x0003`; `IDC = 10.158 mA`; `VDC = 5.006 V`; flag byte `0x09 = 0b00001001` → IN1 **high**, IN2 **low**, interrupt pin level **low**, exti status **1 → this is an interrupt-triggered uplink**. Applying the probe scale `(I − 4) ÷ 16 × range` to the 3 m probe gives `(10.158 − 4) ÷ 16 × 3 = 1.155 m` of water.

**The probe-model code is the decoder's key.** `AT+PROBE=aabb` — `aa = 00` water depth in metres (`0003` = 3 m, `000A` = 10 m, `0064` = 100 m); `aa = 01` pressure type `A`→`01` … `L`→`0C` (`0101` = type A); `aa = 02` differential: `01` 0–100 Pa, `02` 0–200 Pa, `03` 0–300 Pa, `04` 0–1 kPa, `05` 0–2 kPa, `06` 0–3 kPa, `07` 0–4 kPa, `08` 0–5 kPa, `09` 0–10 kPa, `0A` −100–100 Pa, `0B` −200–200 Pa, `0C` −1–1 kPa. `0000` is the shipped "no probe set" state and decodes as a raw current.

**FPort 7 — multi-collect (v1.1+).** With `AT+STDC=aa,bb,cc` enabled (mode 1 = VDC only, 2 = IDC only, 3 = both since v1.2.4, `bb` interval 1–65535 s, `cc` count 1–120) the frame is `BAT (2)` followed by _n_ × 2-byte voltages, newest last, e.g. `AE 01 02 58 12` sets `AT+STDC=1,600,18` (18 samples, 600 s apart). Mode 3 puts the VDC block first and the IDC block second. The setting only takes effect after `ATZ`.

**FPort 3 — datalog replay (11 bytes per entry).** `Probe_mod (2) | VDC (2, mV) | IDC (2, µA) | flags (1) | Unix timestamp (4)`. Worked entry `0000 0D10 0000 40 6788DB63` → probe `0x0000`, `VDC = 0x0D10 ÷ 1000 = 3.344 V`, `IDC = 0`, flags `0x40` → IN1 low, IN2 low, exti low, status false; timestamp `0x6788DB63 = 1737022307` = 2025-01-16 10:11:47 (the manual's local print). The same flag byte carries **bit 7 = no-ACK record** and **bit 6 = poll reply**. To fetch a window send `31 <start:4> <end:4> <interval:1>` — the manual's example `31 6788D9BF 6788DB63 05` asks for 10:04:47 to 10:11:47 at one frame every 5 s. An empty window returns **11 zero bytes**. Payload per frame follows the data rate: US915 DR0 1 entry, DR1 4, DR2 11, DR3 22.

**FPort 8 — `AT+MULTDCDATA` history.** `AT+MULTDCDATA=1,b` (IDC) or `2,b` (VDC) with `b` TDC periods, downlink `A7 01 02`; the manual's example returns the current 9.976 mA, the previous 9.977 mA and 7.688 mA from two periods ago on FPort 8.

**Report on change (v1.2+).** With `AT+ROC` active the FPort 2 frame is unchanged in length but the flag byte becomes the ROC byte: bit 7 IDC falling, bit 6 IDC rising, bit 5 VDC falling, bit 4 VDC rising, bit 3 IN1, bit 2 IN2, bit 1 exti level, bit 0 exti status. `0x80` therefore means "IDC dropped past the threshold".

### Configuration: AT commands and downlinks

Every setting can be written as an AT command over BLE or UART, or as a LoRaWAN downlink. The general `DLWS-005` commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`) are shared across Dragino sensors; the table below is the PS-LB/LS set.

| Task                            | AT command                                                 | Downlink                                                     |
| ------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| Transmit interval               | `AT+TDC=<ms>`                                              | `01` + 3 bytes (`0100003C` = 60 s)                           |
| Interrupt mode on GPIO\_EXTI    | `AT+INTMOD=0…3` (0 off, 1 both edges, 2 falling, 3 rising) | `06` + 3 bytes (`06000003` = rising)                         |
| Pulse-counting edge (v1.2.1+)   | `AT+INTMOD=4,0` falling / `4,1` rising                     | `06 00 00 04 aa`                                             |
| 3.3 V / 5 V / 12 V dwell        | `AT+3V3T=`, `AT+5VT=`, `AT+12VT=` (ms)                     | `07 01 …` / `07 02 …` / `07 03 …` (`070101F4` = 3V3T 500 ms) |
| Probe model                     | `AT+PROBE=aabb`                                            | `08 aa bb` (`080003`, `080101`)                              |
| Multi-collect into one uplink   | `AT+STDC=aa,bb,cc` (needs `ATZ`)                           | `AE aa bb cc` (`AE 01 02 58 12`)                             |
| Flash print by page             | `AT+PDTA=start,end` (max 416 pages)                        | none                                                         |
| Last _n_ stored entries         | `AT+PLDTA=n`                                               | none                                                         |
| Clear flash log                 | `AT+CLRDTA`                                                | `A3 01`                                                      |
| Linear calibration ratio        | `AT+CALIBRATION=a,b` (value ÷ 1000)                        | `0C aa bb cc dd` (`0C03ED03F0` = 1.005 / 1.008)              |
| Two-point calibration (v1.2.8+) | `AT+2PCALIDC=R1,S1,R2,S2`, `AT+2PCALVDC=…`                 | `0D 01 …` (IDC) / `0D 02 …` (VDC), 10 bytes                  |
| Historical data per TDC         | `AT+MULTDCDATA=a,b`                                        | `A7 aa bb`                                                   |
| Save pulse count over reset     | `AT+CNTSAVE=0/1`                                           | `AB 00` / `AB 01`                                            |
| Pulse counting mode             | `AT+COUNTMOD=0/1`                                          | `0B aa`                                                      |
| Set or clear pulse count        | `AT+SETCNT=n`                                              | `A6 aa bb cc dd`                                             |
| Report on change                | `AT+ROC=…` (modes below)                                   | `09 aa bb cc dd …`                                           |
| Status query / datalog poll     | —                                                          | `26 01` → FPort 5; `31 <start:4> <end:4> <interval:1>`       |

**Report on change is four modes, not one.** `AT+ROC=1,b,c,d` is wave mode: every `b` seconds compare IDC (threshold `c`, µA) and VDC (threshold `d`, mV) against the last comparison value and uplink when either moves. Mode 2 is the same but additionally refreshes the comparison value at every TDC or ACT uplink. Mode 3 is over-threshold: `AT+ROC=3,a,b,c,d,e` with `b`/`d` = 0 for "alarm below" or 1 for "alarm above". Mode 4 (v1.2.7+) is a range alarm: `AT+ROC=4,a,b,c,d,e` with lower and upper limits for both channels. The downlink forms follow the same order, e.g. `09 01 00 3C 0B B8 01 F4` = mode 1, 60 s, 3000 µA, 500 mV.

**Calibration has three layers.** `AT+CALIBRATION=a,b` applies a single linear gain (a ÷ 1000 for IDC, b ÷ 1000 for VDC). `AT+2PCALIDC` and `AT+2PCALVDC` (v1.2.8+) take two reference points as `R1,S1,R2,S2` in µA or mV, rejecting a pair where `S1 = S2` or both are zero. The third layer is the probe model itself, which converts current to engineering units. For another liquid, the manual's FAQ 6.4 replaces the water scale with a measured one.

**Datalog and time.** `AT+PNACKMD=1` enables the log: each uplink is sent confirmed, an uplink that gets no ACK is stored as a no-ACK record, and on the next ACK the node replays the backlog about every 10 s. `AT+SYNCMOD=1` (default) makes the node send `DeviceTimeReq` after join; the server must answer with `DeviceTimeAns` (LoRaWAN 1.0.3 or later — TTN v3, ChirpStack and Loriot do). Timestamps are Unix seconds. `AT+SYNCTDC` sets how often the time is re-requested (default 10 days). Set the clock by hand with `AT+TIMESTAMP=<unix>`.

### Downloads and technical documents

| Resource                            | Link                                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| PS-LB decoder folder                | https://github.com/dragino/dragino-end-node-decoder/tree/main/PS-LB                      |
| Full decoder repository             | https://github.com/dragino/dragino-end-node-decoder                                      |
| PS-LB/LS manual                     | https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/ps-lb-ps-ls/ |
| Firmware images and flash loader    | https://www.dragino.com/downloads/                                                       |
| Battery information and replacement | Dragino "Battery Info & Power Consumption Analyze" (linked from §4 of the manual)        |
| Dragino support                     | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                     |

The decoder ships as a TTN v3 JavaScript decoder; it reads the probe-model code and applies the matching scale. Firmware is band-specific and the manual links its own firmware folder from §2.9; flash the image for the band on the label.

### Frequently asked questions

**What does 12 mA mean?** It is 50 % of the 4–20 mA span. On a 3 m immersion probe that is 1.5 m of water; on a 0–1 MPa thread probe it is 0.5 MPa. The probe-model code in the payload tells the decoder which scale to apply.

**How do I measure a liquid other than water?** Calibrate the level against current with two points, as FAQ 6.4 does: 2.04 m reads 7.888 mA and 0.51 m reads 5.035 mA, giving a scale of `(7.888 − 5.035) ÷ (2.04 − 0.51) = 1.8647 mA/m`. The depth at 6.918 mA is then `(6.918 − 5.035) ÷ 1.8647 + 0.51 = 1.5198 m` — 0.0098 m from the 1.5 m test point. Deep water and dense liquids also shift the zero point, so take both points in the real medium.

**The depth always reads zero — what is wrong?** FAQ 6.7: confirm the input mode is mode 1, set `AT+PROBE` to match the probe, then check the wiring. A decoder that never received a probe model reports the raw current, which a level widget displays as zero.

**Can I immerse the probe in solvents or acids?** The immersion probe is 316 stainless steel with a polyurethane jacket: fine for water, seawater and mild chemicals, but strong acids, chlorides at high temperature and solvents such as acetone attack it (FAQ 6.5). The differential sensor is **indoor only**.

**No LED when I press the button on the PS-LS.** The Li-ion cell has tripped protection. Expose the solar panel to direct light to wake it; the manual treats this as normal, not a fault.

**How is the differential sensor plumbed?** The kit includes a PU tube (8 mm OD × 5 mm ID) and two plastic fittings; cut the tube to suit and warm the ends to grip the spigots (FAQ 6.6). Keep both ports clear and the enclosure indoors.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino PS-LB/LS pressure sensor is a LoRaWAN 1.0.3 Class A pressure transmitter that converts the 4–20 mA output of a bolt-on pressure, immersion level or differential-pressure probe into an engineering value on the network server. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino PS-LB/LS pressure sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant on both the PS-LB and the PS-LS; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `pslb-pressure-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The PS-LB/LS joins with OTAA and runs Class A: it opens its receive windows only after an uplink. On TTN choose LoRaWAN 1.0.3 and the matching frequency plan, and enter the DevEUI, AppEUI and AppKey from the label. The 20-minute default interval, the interrupt input and the report-on-change modes all assume a Class A server — there is no always-listening receiver, so a downlink waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/PS-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

On this family the measurement frame is **FPort 2** (9 bytes: battery, probe model, current, voltage, interrupt flags), the device-status frame is **FPort 5** and answers downlink `26 01`, the stored-data log is replayed on **FPort 3**, the multi-collect trace is **FPort 7** and the `AT+MULTDCDATA` history goes out on **FPort 8**. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes, stated twice in the manual (§2.1 and §2.4) and set with `AT+TDC` or downlink `01` plus three bytes; the manual's own `AT+TDC=?` transcript nevertheless returns `30000 OK`, i.e. 30 s, so read the current value back rather than assuming the shipped default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The battery-powered PS-LB is specified with an **8500 mAh Li-SOCl₂** cell (the PS-LS replaces the primary cell with a solar panel and a 3000 mAh Li-ion cell). Published consumption is **5 µA** in sleep at 3.3 V and **125 mA** at +20 dBm transmit (82 mA at +14 dBm) with a 130 mA continuous ceiling and a 2 A, 1-second boost allowance. Assume one uplink every 20 minutes — 72 cycles a day — and 0.3 s of transmit airtime per cycle:

`5 µA × 24 h = 0.12 mAh/day` of sleep charge.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` of transmit charge.

That is `0.87 mAh/day` before the probe, which divides into 8500 mAh as roughly `9,770 days`, or about `26.8 years`. The number is **a floor, not a forecast**. The manual gives no per-sample measurement energy, and the 4–20 mA loop is supplied from the node: a probe drawing the full 20 mA for a 1-second warm-up window costs `20 mA × 72 × 1 s ÷ 3600 = 0.4 mAh/day`, and a 12 V probe behind the switched 12 V rail draws that current through a boost converter, so its real cost is higher again. Add self-discharge (`<1 %/year` at 25 °C), the join, the ADR experiments and cold-temperature derating before quoting a service life.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant on both the PS-LB and the PS-LS maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

Both the PS-LB and the PS-LS are +22 dBm parts with a −139 dBm receiver, the same radio budget as the other Dragino LoRaWAN sensors; the probe does not change the radio but it does change the energy bill, because a 4–20 mA loop is the largest load the node switches. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The radio figure is the easy half. A pressure transmitter mounted on a tank or a borehole is usually inside a metal cabinet or below a concrete slab, and the antenna is a short whip supplied with the unit; that is where the 55.8 dB of free-space margin disappears. The immersion probe cable is part of the sensor, not an antenna: keep it away from the antenna feed and do not coil the spare cable around the enclosure.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

For this family the dominant term is the switched probe supply. `AT+3V3T`, `AT+5VT` and `AT+12VT` keep the rail energised for the configured number of milliseconds after each sample, so the probe's warm-up current is paid on every cycle whether or not the reading changed. Measure one complete cycle (sleep, rail on, ADC, transmit, receive windows) with a current probe and scale it; the manual's 5 µA and 125 mA figures cover the node only.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino PS-LB/LS pressure sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The PS-LB contains a non-rechargeable Li-SOCl₂ cell; the PS-LS contains a Li-ion cell behind a solar charge controller. Do not attempt to recharge a primary cell, do not fit an alkaline substitute in a sealed IP67 housing, and do not short the pack. On the PS-LS a unit that has tripped battery protection does not answer the button — expose the panel to light and let the cell recover before diagnosing a radio fault.

### Deployment scenarios

#### Tank level on a storage tank with no power

A single `PS-LB-I10` on a 6 m tank reports every 20 minutes for years without mains: the immersion probe hangs on its 10 m cable, the enclosure sits on the top rail and the antenna points at the gateway. Set `AT+PROBE=000A` so the decoder reports metres, set the 3.3 V dwell to comfortably exceed the probe's warm-up, and use `AT+ROC=3,...` to alarm on a low level rather than polling the dashboard. The same node also reads a 0–10 V radar or ultrasonic sensor on `VDC_IN` if you want a second opinion.

**What it cannot do**: the 4–20 mA loop is the energy cost, and a probe that needs 1 s of warm-up every 20 minutes runs the battery down faster than the transmit budget suggests. Measure one cycle before promising five years.

#### Differential pressure across a filter bank

The `PS-LB-D10` (−100…+100 Pa) is built for indoor air handling: two pressure taps either side of a filter, tubing warmed onto the spigots, enclosure indoors. A rise in the differential means the filter is loading, so the right tool is the report-on-change mode: `AT+ROC=1,60,3000,0` with a threshold that ignores wind noise. The probe model `0A` (the "−100 to 100 Pa" code) must be written with `AT+PROBE=020A` or the decoder cannot convert the milliamps.

**Watch the range code**: `PS-LB-D-04` is a 0–1 kPa part (`0204`), not the ±100 Pa one — a factor of ten between two SKUs that differ by one character in a retailer list.

#### A 0–10 V level sensor and a float switch on one node

The `PS-LB-NA` with an M12 gland is the cheapest route to a mixed point: a 0–10 V submersible level transducer on `VDC_IN`, a float switch on `IN1`, and the interrupt pin waking the node on a rising edge (`AT+INTMOD=3`). The uplink is still FPort 2, with the voltage in bytes 6–7 and the switch state in the flag byte, so a single decoder covers both. Set `AT+PROBE=0000` and read the volts directly.

**What to verify**: the 0–30 V input is referenced to the node's ground, so a sensor with its own supply needs a common ground and its output must not exceed 30 V.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino PS-LB/LS pressure sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                            | Likely cause                                                                               | Fix                                                                                                                                                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Depth reads 0 while the current reads normally     | Probe model not written, or the decoder ignores the probe-code field                       | Send `AT+PROBE` for the exact probe (e.g. `080003` for 3 m) and re-check FPort 2 bytes 2–3                                                                                                                                              |
| Current reads 0 or below 4 mA                      | Probe not powered with the right dwell, supply missing, loop open, or polarity reversed    | Extend `AT+5VT`/`AT+12VT`, check the terminal map in §1.8, measure loop voltage at 20 mA                                                                                                                                                |
| Reading is 20 mA (or pinned) in both directions    | Loop short, probe over-range (overload beyond 200 % FS), or the wrong range letter ordered | Check against a reference gauge; confirm the `-T` letter maps to the range you ordered                                                                                                                                                  |
| Differential reading is noisy or pegged            | Tubing swapped, leaks at the warmed joints, or the unit is outdoors                        | Swap the taps, reseat the tube, move indoors — the `-Dxx` is specified for indoor use only                                                                                                                                              |
| Water depth reads high in a dense liquid           | The 4–20 mA scale assumes water (1 m = 1 m)                                                | Calibrate with two points per FAQ 6.4 and apply the measured scale                                                                                                                                                                      |
| Level jumps when another pump starts               | Common-mode noise on the 4–20 mA loop or a shared ground                                   | Separate the loop supply, screen the cable, average with `AT+STDC` multi-collect                                                                                                                                                        |
| 12 V probe does not start                          | 12 V rail dwell too short or current above the boost ceiling                               | Increase `AT+12VT` (360 s maximum from v1.2.7) and measure the inrush current                                                                                                                                                           |
| PS-LS dead, no LED                                 | Li-ion protection tripped by a flat cell                                                   | Expose the solar panel to light, then retry — the manual says this is expected behaviour                                                                                                                                                |
| Interrupt uplink never arrives                     | `AT+INTMOD=0`, or the EXT I pin is not wired to the terminal                               | Set `AT+INTMOD=3` (rising) and confirm bit 0 of the flag byte is set in the next frame                                                                                                                                                  |
| Pressure drifts slowly from the commissioned value | Zero drift specified at 0.03 % FS/°C (≤100 kPa) and 0.02 % FS/°C above                     | Re-zero at the working temperature; check the compensation range (−20…60 °C thread, 0–50 °C immersion)                                                                                                                                  |
| No uplink and no gateway traffic                   | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna              | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                     |
| Join Requests visible but no Join Accept           | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                   | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                    |
| Joined, but no sensor payload                      | Wrong FPort filter, decoder not attached, or device still in a configuration mode          | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send downlink `26 01` and confirm the FPort 5 status frame shows sensor model `0x16`, the firmware version, the band, the sub-band and the battery voltage |
| Payload decodes to zero or impossible values       | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode      | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                   |
| Battery reading falls quickly                      | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell   | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                      |
| Downlink never arrives                             | Server queued it outside a Class A window, wrong port or malformed payload                 | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                         |
| Reading is plausible but drifts                    | Probe contamination, wrong calibration medium, cable damage or sensor ageing               | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                |
| Configuration lost after reboot                    | Command not saved, wrong downlink format, or firmware update reset defaults                | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                       |
| Water ingress or condensation                      | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                           |
| Device will not respond to ACT                     | Battery protection (LS), depleted battery, or button gesture not held long enough          | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                      |

### References and validation

This page was written from the Dragino Documentation Center article **PS-LB/LS (Dragino Documentation Center)** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/ps-lb-ps-ls/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino PS-LB/LS pressure sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Five source details need handling. **The default interval is stated two ways**: §2.1 and §2.4 say 20 minutes, while the §3.3.1 `AT+TDC=?` transcript answers `30000 OK` (30 s); read the value back before trusting either. **The 3V3 rail polarity is inverted relative to the 5 V rail**: `AT+3V3T=0` is described as _normally open_ and `65535` as _normally closed_, whereas `AT+5VT=0` is _normally closed_ and `65535` is _normally open_ — check the printed table before writing a downlink. **The maximum output time changed twice**: 65,535 ms before v1.2, 180 s from v1.2, and 360 s from v1.2.7, and above 65,535 ms the downlink grows to five bytes. **The probe-model list is open-ended**: the `0x01` pressure table stops at `L→0x0C` while the order list quotes ranges to 60 MPa, so confirm the `AT+PROBE` code for a high-range thread probe. Finally the **packing section leaves package size and weight blank**, and the packet-length note for US915 is inconsistent (DR0 = 11 bytes, DR1 = 53 bytes).

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino WQS-LB water quality transmitter](dragino-wqs-lb-water-quality-transmitter.md) · [Dragino DDS ultrasonic distance sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [Dragino MDS radar level sensors](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
