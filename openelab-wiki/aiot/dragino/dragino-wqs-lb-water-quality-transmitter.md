---
description: >-
  Dragino WQS-LB and WQS-LS LoRaWAN water quality transmitter guide: compatible
  pH, EC, ORP, DO, turbidity, chlorine and COD probes, FPort 2 dynamic sensor
  frame, FPort 5 status, FPort 3 datalog, calibr
keywords:
  - Dragino WQS
  - WQS-LB water quality sensor
  - WQS-LS LoRaWAN transmitter
  - LoRaWAN water quality sensor
  - Dragino DR-PH01
  - Dragino DR-EC200
  - Dragino DR-DO1
  - Dragino DR-ORP1
  - WQS FPort 2 decoder
  - WQS 1-to-3 splitter
  - Dragino turbidity sensor
  - DR-CL-2ML chlorine probe
  - WQS payload decoder
  - WQS external 3.3V power
  - Dragino WQS troubleshooting
---

# Dragino WQS-LB and WQS-LS LoRaWAN Water Quality Transmitter: Probes, Payloads and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **WQS-LB** and **WQS-LS**, ordered as `WQS-LB-XX` or `WQS-LS-XX` (`XX` = AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470). The WQS is a converter: pH, EC, ORP, dissolved oxygen, turbidity, chlorine or COD probes are ordered separately. The NB-IoT/LTE-M **WQS-NB** and **WQS-NS** are excluded, as are single-probe retail listings that are not the LoRaWAN main unit.
{% endhint %}

### What Dragino WQS water quality transmitter is — and what it is not

The WQS is Dragino's water-quality **converter**, not a single measured parameter. The enclosure holds a LoRaWAN radio, an MCU, an RS485 Modbus master, a real-time clock and a power controller; you connect one, two or three probes and the node polls them on the 20-minute schedule. The same main unit can report pH, electrical conductivity, oxidation-reduction potential, dissolved oxygen, turbidity, free chlorine or COD, depending on the probes and firmware.

**One main unit, several sensor profiles.** The FPort 2 frame is a dynamic list: a flag byte says which probes are present, then only those readings follow. That makes the decoder different from a fixed eight-byte distance frame. A WQS with pH, ORP and turbidity uses the manual's example `0CB4 0CCC 29 09CE 0002 02DE 0111`, which decodes to 3.252 V battery, no DS18B20, sensor bitmask `0x29`, turbidity 251, ORP 2 mV, pH 7.34 and pH temperature 27.3 °C.

**What it is not.** It is not a drinking-water certification or a calibrated analyser out of the box: each probe needs its own two- or three-point calibration and maintenance schedule. It is not an RS485 data logger for arbitrary sensors until `AT+RSWRITE` and the probe power rails have been validated. It is not rated for a probe head to be opened in the field, and it does not ship with calibration solutions. The cellular WQS-NB/NS is a different radio and is excluded.

### Variant, probe and order-code matrix

There are two LoRaWAN main units and one connector family.

| Main unit | Power                          | Order code  | FPort 5 model |
| --------- | ------------------------------ | ----------- | ------------- |
| WQS-LB    | 8500 mAh Li-SOCl₂ primary pack | `WQS-LB-XX` | `0x3C`        |
| WQS-LS    | solar panel + 3000 mAh Li-ion  | `WQS-LS-XX` | `0x3C`        |

`XX` is AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470. The main unit has one RS485 port and a supplied 1-to-3 splitter for up to three probes. Probe cable length is 5 m; optional `DR-6P-YCX-5M` and `DR-6P-YCX-10M` extensions add 5 m or 10 m.

| Probe      | Measurement          | Range / accuracy                    | Notes                                          |
| ---------- | -------------------- | ----------------------------------- | ---------------------------------------------- |
| DR-PH01    | pH                   | 0–14 pH, ±0.15 pH, 0.01 resolution  | double salt bridge, IP68                       |
| DR-ECK1.0  | conductivity, K=1    | 0–2000 µS/cm, 1 µS/cm               | 0–60 °C compensation                           |
| DR-ECK10.0 | conductivity, K=10   | 10–20000 µS/cm, 10 µS/cm            | higher ionic strength                          |
| DR-EC200   | high EC and salinity | 1–200000 µS/cm; 0–70 PSU            | seawater / brackish water                      |
| DR-ORP1    | redox potential      | −1999…1999 mV, ±3 mV, 1 mV          | platinum electrode                             |
| DR-DO1     | dissolved oxygen     | 0–20 mg/L, ±3 %, 0.01 mg/L          | seawater-proof cable, 0–50 °C                  |
| DR-TS1     | turbidity            | 0–1000 NTU, ±5 % FS                 | no temperature channel                         |
| DR-TS200   | turbidity            | 0–200 NTU, ±5 % FS                  | 0.1 NTU resolution                             |
| DR-TS4000  | turbidity            | 0–4000 NTU, ±5 % FS                 | 1 NTU resolution                               |
| DR-CL-2ML  | free chlorine        | 0–2 mg/L, ±5 % FS                   | 0.01 mg/L resolution                           |
| DR-CL-10ML | free chlorine        | 0–10 mg/L, ±5 % FS                  | 0.01 mg/L resolution                           |
| DR-COD     | COD and turbidity    | COD 0–500 mg/L, turbidity 0–200 NTU | documented in §4.7 but absent from order table |

The probes are not interchangeable by connector alone: the firmware's sensor identifier, calibration command and warm-up time differ. Confirm the probe order code and take the matching Dragino decoder before cutting the 5 m cable.

### Official specifications

| Parameter             | Official figure                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                     |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865, RU864, MA869                             |
| Radio                 | +22 dBm constant, −139 dBm sensitivity                                                           |
| Supply                | built-in 2.5–3.6 V; -LB 8500 mAh Li-SOCl₂; -LS solar + 3000 mAh Li-ion                           |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm; 130 mA continuous, 2 A pulse           |
| I/O                   | RS485 Modbus, UART, I²C, 1-Wire, interrupt/digital in, battery switched output, +12 V probe rail |
| Probe count           | 1–3 through the supplied 1-to-3 splitter                                                         |
| Probe cable           | 5 m standard; 5 m / 10 m extensions available                                                    |
| Operating temperature | −40…85 °C node; probe limits vary, e.g. pH 0–60 °C and DO 0–50 °C                                |
| Water protection      | pH and EC probes IP68; pH pressure rating 0.6 MPa                                                |
| External power        | 3.3 V, 2 A recommended for multiple probes or depleted battery                                   |

The main unit's −40…85 °C rating is not the probe range. A pH glass bulb, an optical turbidity window or a chlorine membrane has its own temperature, pressure and fouling limits; design to the more restrictive one. The 12 V rail is switched under firmware control and is intended for Dragino probes, not an unrestricted 12 V supply for third-party instruments.

### Specifications the manual does not publish

The manual does not publish **energy per probe reading**, probe warm-up time (only a general settling instruction), or a maximum RS485 cable run. **No flash capacity, log retention or maximum records** is given, and the datalog table and text disagree on entry length. **No carton dimensions or weight** are supplied. The order table omits **DR-COD**, although §4.7 documents the probe and its 18-month self-cleaning seal service. There is **no stated wireless range** beyond the radio's receiver sensitivity, no IP rating for the converter enclosure, and no statement of which third-party Modbus probes are supported. No accuracy figure is given for the WQS as a system — only per-probe figures.

### Retailer claims versus the official manual

The main-unit price is only part of the system: most listings are for a single probe, and a three-parameter installation needs three probes plus cabling.

| Retailer | Listing                                    | Listed price                     | What it is                               |
| -------- | ------------------------------------------ | -------------------------------- | ---------------------------------------- |
| Antratek | WQS-LB-EU868                               | €71.34 incl. / €59.95 excl. VAT  | LoRaWAN main unit                        |
| Antratek | WQS-LS-EU868                               | €77.29 / €64.95                  | solar LoRaWAN main unit                  |
| Antratek | WQS-NB-GE                                  | €77.29 / €64.95                  | NB-IoT, excluded                         |
| Antratek | WQS-NS-GE                                  | €83.24 / €69.95                  | solar NB-IoT, excluded                   |
| EXP-Tech | WQS-LB-EU868                               | €50.90                           | LoRaWAN main unit                        |
| EXP-Tech | WQS-NB-GE                                  | €56.00                           | NB-IoT, excluded                         |
| IoT-Shop | Dragino WQS Water Quality Sensor Converter | €72.47                           | converter listing; confirm radio variant |
| IoT-Shop | DG-DR-DO1                                  | €341.41                          | dissolved oxygen probe                   |
| IoT-Shop | DG-DR-ECK1-0 / DG-DR-ECK10-0               | €142.68 each                     | EC probes                                |
| IoT-Shop | DG-DR-ORP1                                 | €148.63                          | ORP probe                                |
| IoT-Shop | DG-DR-TS200                                | €224.79                          | 0–200 NTU turbidity probe                |
| IoT-Shop | DG-CL-2ML / DG-CL-10ML                     | €341.41 each                     | chlorine probes                          |
| IoT-Shop | DR-PH01 listing                            | €178.38                          | pH probe                                 |
| Antratek | DR-PH01 / DR-DO1                           | €355.81/€299.00; €391.51/€329.00 | pH; DO probe                             |
| Antratek | DR-ORP1 / DR-ECK1.0                        | €165.41/€139.00; check listing   | ORP; EC K1                               |
| Antratek | DR-CL-2ML / DR-CL-10ML                     | €355.81/€299.00 each             | free chlorine probes                     |
| EXP-Tech | DR-PH01 / DR-DO1                           | €180.70 / €346.95                | pH; DO                                   |
| EXP-Tech | DR-ECK1.0 / DR-ECK10.0                     | €116.00 / €98.00                 | EC K1 and K10                            |
| EXP-Tech | DR-TS1                                     | €239.00                          | turbidity 0–1000 NTU                     |

Prices are snapshots, not quotations, and VAT/shipping treatment differs by retailer. IoT-Shop lists a number of probes but not the main LoRaWAN unit; Antratek quotes both VAT-inclusive and exclusive figures; EXP-Tech lists a single price. No DR-TS4000 or DR-COD retail row was found. A bare converter cannot measure water without probes, and an NB-IoT probe kit is not a substitute for a LoRaWAN main unit.

### The official illustrations: what each figure shows

![Dragino WQS-LB/LS water quality converter with probes](https://wiki.dragino.com/assets/images/image-20241126162133-3-39f5a583d092e1aaa7797435e098087c.png)

_The WQS main unit with the 1-to-3 splitter and three water-quality probes; the main unit is ordered separately from the probes. Source: Dragino WQS-LB/LS §1.1._

![WQS motherboard pin and power definitions](https://wiki.dragino.com/assets/images/image-20250424133634-1-8a76d438bd7c6f2cb71d86823a70a0aa.jpeg)

_The WQS board: battery and +12 V terminals, UART and SW2 level jumper, ISP/RUN/RESET, one-wire, I²C and the +3.3 V output. Source: Dragino WQS-LB/LS §1.8._

![WQS FPort 5 device status](https://wiki.dragino.com/assets/images/image-20240726164903-3-e84e9bf2f08dbb587de9ee14d39d5a4a.png)

_A TTN live-data status frame: model 0x3C, firmware v1.0.0, EU868 and battery 3.528 V. Source: Dragino WQS-LB/LS §2.2.1._

![WQS FPort 2 dynamic sensor frame](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_The TTN decode of `0CB4 0CCC 29 09CE 0002 02DE 0111`: 3.252 V, turbidity 251, ORP 2 mV, pH 7.34 and pH temperature 27.3 °C. Source: Dragino WQS-LB/LS §2.2.2._

![WQS FPort 3 datalog reading](https://wiki.dragino.com/assets/images/image-20250314110142-1-37627ce4e460e92e1fa3209589f3b490.png)

_The console log showing a stored datalog entry: DO 11.63 mg/L, ECK1 318 µS/cm, pH 9.04 and timestamp 2025-03-14 02:38:17. Source: Dragino WQS-LB/LS §2.3.4._

![External 3.3 V, 2 A power supply](https://wiki.dragino.com/assets/images/1750239222397-509-0d209f1ad2c0c034283beeb573fb06d2.png)

_The §8.1 recommendation for two or three probes: a regulated 3.3 V, 2 A supply with a 5.5×2.5 mm connector. Source: Dragino WQS-LB/LS §8.1._

### Package contents, packing and the ACT button

The WQS carton contains the converter, antenna, the 1-to-3 probe splitter cable, a quick-start leaflet and the registration label. The -LB version carries the ER26500 + SPC1520 primary battery; the -LS carries the solar panel and 3000 mAh Li-ion cell. **Probes are ordered separately** and arrive with their own 5 m cable and protective cap. No carton dimensions or weight are published, and calibration liquids are not included because Dragino cannot ship them by air.

The ACT button has three behaviours: 1–3 seconds sends an uplink and enables BLE for 60 seconds; more than 3 seconds activates the node, enters OTA for three seconds and starts OTAA join; five presses enters deep sleep. After connecting or changing a probe, the manual says to restart the node — hold ACT for five seconds — so the firmware re-identifies it. Record the probe model and serial before submerging it; a wet connector that is not fully tightened will ruin the measurement long before the radio fails.

### Uplink payload: bytes, sentinels and worked decodes

The WQS has a status port, a variable measurement port and a log port. The live frame is the one most projects get wrong because only the probes present are inserted, in a fixed order.

**FPort 5 — device status (7 bytes).** Byte 0 model `0x3C`; bytes 1–2 firmware; byte 3 band; byte 4 sub-band; bytes 5–6 battery in mV. Sent after join and every 12 hours, or on demand with `26 01`. The example `3C 01 00 01 00 0D C8` is model `0x3C`, v1.0.0, EU868, sub-band 0 and **3.528 V**.

**FPort 2 — live water quality.** The documented layout for firmware before the two-byte flag extension is:

| Offset | Bytes  | Field                                                                                                                        |
| ------ | ------ | ---------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2      | battery, mV                                                                                                                  |
| 2–3    | 2      | external DS18B20; `0x0CCC` when absent                                                                                       |
| 4      | 1      | flag and sensor identifier (two bytes from v1.3.1)                                                                           |
| next   | 2 each | turbidity, DO, ORP, ECK10, ECK10 temperature, ECK1, ECK1 temperature, pH, pH temperature — only connected probes are present |

The flag byte's low six bits are turbidity, DO, ORP, ECK10, ECK1 and pH in that order; bit 7 is the interrupt identifier. The manual's example `0CB4 0CCC 29 09CE 0002 02DE 0111` has `0x29` = `101001` in the six sensor bits: turbidity, ORP and pH. Battery `0x0CB4 ÷ 1000 = 3.252 V`; turbidity `0x09CE ÷ 10 = 251`; ORP `0x0002 = 2 mV`; pH `0x02DE ÷ 100 = 7.34`; pH temperature `0x0111 ÷ 10 = 27.3 °C`. The DS18B20 slot is `0x0CCC`, which the manual prints as 327.6 °C; treat it as absent, not as a real temperature.

**What each probe adds.** In order, if connected: pH then pH temperature (`/100`, `/10`), ECK1 then ECK1 temperature, ECK10 then ECK10 temperature, ORP in mV, DO in mg/L with `/100`, and turbidity with `/10`. EC200 uses the EC path but has its own calibration and possibly a two-byte flag/firmware variant; do not assume the ECK10 scaling without checking the decoder version. The chlorine and COD probes use their own raw values and are covered by newer decoder versions; confirm the exact model against the decoder's `models` mapping.

**FPort 3 — datalog.** The table is ordered `turbidity(2) | DO(2) | ORP(2) | ECK10(2) | ECK1(2) | pH(2) | timestamp(4)` for connected probes, a variable record. The example `048B 013E 0388 67D39699` is DO `0x048B ÷ 100 = 11.63 mg/L`, ECK1 `0x013E = 318 µS/cm`, pH `0x0388 ÷ 100 = 9.04`, timestamp `0x67D39699` = 2025-03-14 02:38:17. That is 10 bytes, matching the "11 bytes" claim only loosely; with all six probes plus a flag byte a record can be much longer. §2.3.4 says each entry is 11 bytes and also that an empty window is 11 zero bytes; use the decoder for the firmware actually installed.

**Polling.** Send `31 <start:4> <end:4> <interval:1>` with Unix start/end and an interval of 5–255 s. US915 limits are DR0 one entry, DR1 four, DR2 eleven and DR3 twenty-two. An empty answer is eleven zero bytes. Confirm the clock first: without a valid time the window may contain nothing even though the flash is full.

### Configuration: AT commands and downlinks

The WQS uses the common DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus water-quality controls.

| Task                              | AT command                                                 | Downlink                                               |
| --------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| Transmit interval                 | `AT+TDC=<ms>`                                              | `01` + 3 bytes (`0100003C` = 60 s)                     |
| Interrupt mode                    | `AT+INTMOD=0…3` (0 off, 1 both edges, 2 falling, 3 rising) | `06` + 3 bytes (`06000003` = rising)                   |
| 12 V rail dwell                   | `AT+5VT=<ms>` (0 always on)                                | `07` + 2 bytes (`0701F4` = 500 ms)                     |
| Calibrate pH                      | `AT+CALPH=4`, `6` or `9`                                   | `FB 04`, `FB 06`, `FB 09`                              |
| Calibrate ORP                     | `AT+CALORP=86` or `256`                                    | `FC 56` / `FC 00 01`                                   |
| Calibrate EC K1/K10               | `AT+CALEC=1` or `10`                                       | `FD 01` / `FD 0A`                                      |
| Calibrate turbidity (TS200)       | \`AT+CALZD2=0                                              | 1`,` AT+CALZD4=0                                       |
| Calibrate turbidity (multi-point) | `AT+CALNTU=0…10`                                           | `FE 00` … `FE 0A`                                      |
| Send raw Modbus                   | `AT+RSWRITE=<hex>` (≤10 bytes)                             | `E2` + same bytes                                      |
| Set clock                         | `AT+TIMESTAMP=<unix>`                                      | `30 60 13 7A FD 00`                                    |
| Status / history poll             | —                                                          | `26 01` → FPort 5; `31 <start:4> <end:4> <interval:1>` |

**Interval, interrupt and probe power.** `AT+TDC` accepts milliseconds; the downlink carries seconds in three bytes. `AT+INTMOD` maps the external interrupt input exactly as on other Dragino nodes. `AT+5VT` controls how long the probe power rail stays on, which matters more here than on a radio-only sensor: `0` leaves it on continuously, `7001F4` sets 500 ms. Keep the dwell long enough for the slowest fitted probe to answer, but not so long that sleep current dominates.

**Calibration is probe-specific.** pH uses three buffers (4.01, 6.86 and 9.18) and `AT+CALPH=4|6|9`; every buffer is prepared locally because Dragino cannot ship liquids. ECK1 uses 1413 µS/cm with `AT+CALEC=1`; ECK10 uses 12.88 mS/cm with `AT+CALEC=10`. ORP uses the 86 mV and 256 mV commands shown in §4.3. Turbidity has both a zero/span method (`AT+CALZD2` / `AT+CALZD4`) and a multi-point `AT+CALNTU`. The DR-EC200 needs a long raw Modbus calibration sequence with `AT+RSWRITE`, not the simple `AT+CALEC` commands. Read the probe's own section before sending a calibration downlink.

**Raw Modbus and third-party probes.** `AT+RSWRITE=0103000001840A` sends a read request and returns the Modbus answer; the LoRaWAN equivalent is `E2` followed by the same hex. This is a diagnostic and advanced path, not a guarantee that an arbitrary RS485 sensor is supported. Check its voltage, baud rate, register map and address against the WQS `SW2` UART-level jumper and the 12 V rail before connecting. The manual's `AT+RSWRITE` limit is ten bytes.

**Datalog and time.** `AT+PNACKMD=1` stores missed uplinks and replays them after the next ACK; `AT+SYNCMOD=1` sends a LoRaWAN 1.0.3 `DeviceTimeReq` and needs `DeviceTimeAns` from TTN v3, ChirpStack or Loriot. `AT+SYNCTDC` defaults to ten days. Set the clock with `AT+TIMESTAMP=<unix>` or `30` plus four bytes, e.g. `AT+TIMESTAMP=1611889405`.

**External power and restart.** §8.1: disconnect the battery, then connect a regulated **3.3 V, 2 A** supply to the battery terminals for two or three probes or a low battery. The supplied 1-to-3 splitter is for Dragino probes only. After fitting a new probe, hold ACT for five seconds to restart; otherwise the node may keep the old probe mask. Pressing 1–3 seconds sends an uplink and opens BLE for 60 seconds; five presses puts the node into deep sleep.

### Downloads and technical documents

| Resource                    | Link                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------- |
| WQS decoder folder          | https://github.com/dragino/dragino-end-node-decoder/tree/main/WQS-LB                           |
| Full decoder repository     | https://github.com/dragino/dragino-end-node-decoder                                            |
| WQS-LB/LS manual            | https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/ |
| pH probe manual             | Dragino WQS §4.1 (DR-PH01)                                                                     |
| EC probe manuals            | Dragino WQS §4.2 (DR-ECK1.0, DR-ECK10.0, DR-EC200)                                             |
| ORP and DO probe manuals    | Dragino WQS §4.3 and §4.4 (DR-ORP1, DR-DO1)                                                    |
| Turbidity, chlorine and COD | Dragino WQS §4.5–§4.7 (DR-TS1/200/4000, DR-CL, DR-COD)                                         |
| Firmware and OTA tools      | https://www.dragino.com/downloads/                                                             |
| Calibration solutions       | Source locally; Dragino cannot ship liquids by air (§8.4)                                      |
| Dragino support             | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                           |

The decoder repository is the authority for the exact probe mask and scaling of the firmware you have. The manual's FPort 3 section contradicts itself on record length, and the two-byte flag was added in v1.3.1; do not copy an older single-byte decoder without checking the live frame.

### Frequently asked questions

**Why do only some fields appear in FPort 2?** Because the flag byte lists only connected probes. A WQS with pH, ORP and turbidity has a short frame with three identifiers set and no EC/DO/temperature words. The TTN decoder must branch on the flag; fixed-offset parsers produce plausible nonsense.

**Why does the DS18B20 field read 327.6 °C?** `0x0CCC` is the manual's "no sensor" value and divides to 327.6. Treat it as null. Fit a DS18B20 on the one-wire terminals if water temperature is needed; many probes already report their own temperature.

**Why does FPort 3 show 10 bytes when the manual says 11?** The entry is built from only the readings present plus a four-byte timestamp; with three probes it is ten bytes, with all six probes and a flag byte far longer. §2.3.4's 11-byte sentence is a copy from another product. Rely on the decoder version and the flag.

**Can I connect a third-party RS485 water sensor?** Only after checking voltage, baud rate, Modbus register map, address and warm-up current. `AT+RSWRITE` can read and write raw Modbus, but Dragino only documents the listed probes. A probe that draws more than the 12 V rail allows can reset the node; use external 3.3 V power and verify the rail.

**How do I power three probes reliably?** Use the supplied 1-to-3 splitter, but follow §8.1: disconnect the battery and apply a regulated 3.3 V, 2 A supply to the battery terminals. The battery pack alone is sized for one probe and a long radio life, not three continuously powered optical sensors.

**Why is the pH reading outside 0–14 or drifting?** The electrode is probably dry, coated or in the wrong buffer. Keep the bulb in the protective soaking solution, rinse with deionised water, remove bubbles, calibrate with fresh local buffers at 4.01/6.86/9.18, and check the probe's 0–60 °C range. A pH glass bulb is the wear item, not the LoRa radio.

**Why is there no LED after storage on a WQS-LS?** The Li-ion protection circuit may have tripped. Expose the solar panel to direct sunlight, then press ACT for 3 seconds. If the battery is genuinely depleted, §8.1 allows a 3.3 V supply at the battery terminals.

**What is the difference between WQS and WQS-NB?** WQS-LB/LS is LoRaWAN; WQS-NB/NS is NB-IoT/LTE-M and cannot join a LoRaWAN gateway. Order the `-LB` or `-LS` main unit for LoRaWAN, regardless of which probe is fitted.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino WQS water quality transmitter is a LoRaWAN 1.0.3 Class A water-quality converter that polls one to three RS485 Modbus probes and reports them on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino WQS water quality transmitter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `wqs-water-quality-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The WQS joins with OTAA and runs Class A: a configuration, calibration or poll downlink waits for the next uplink, because the radio is asleep between cycles. Register it on LoRaWAN 1.0.3 with the matching frequency plan, enter the DevEUI, JoinEUI and AppKey from the label, then let the first FPort 5 status frame confirm the model and band.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/WQS-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live water-quality frame, **FPort 5** is the seven-byte device status sent after join and every 12 hours, and **FPort 3** is the stored record set replayed after an outage. The FPort 2 frame changes length with the number of probes connected, so decode it by the flag byte rather than assuming one fixed array. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes by default, stated in §1 and §2.2.2 and changed with `AT+TDC` or downlink `01` plus three bytes; a water-quality probe that is thermally slow should not be sampled faster than it can stabilise. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB unit uses an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel with a **3000 mAh Li-ion** cell. Published figures are **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), 130 mA continuous and 2 A for one second. For one 20-minute uplink per day cycle (72 per day) and 0.3 s of radio airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` transmitting.

The radio-plus-sleep result is `0.87 mAh/day`, or about `26.8 years` on 8500 mAh if nothing else drew current. That is deliberately a **floor**. A pH, DO or turbidity probe draws far more than the MCU; the manual gives no acquisition energy and recommends external power for two or three probes. Measure one complete sample with a supply meter before promising years.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio budget is the familiar Dragino +22 dBm / −139 dBm pair, but the WQS is not a single low-power sensor: each probe is powered from the board's 12 V rail and draws current while it warms up and answers Modbus. Dragino itself recommends an external 3.3 V, 2 A supply for two or three probes or a long deployment, so size the supply around the probes, not around the radio. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A water plant puts the WQS in a wet well, a sump or an aeration tank, often inside a metal control cabinet. Keep the LoRa antenna outside the cabinet and vertical; 55.8 dB of free-space margin is quickly lost through steel and water. Route the RS485 probe cables away from motor and pump wiring, and keep the cable gland below the waterline.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

§8.1 is the practical power instruction: use the supplied 1-to-3 splitter, but move to a **3.3 V, 2 A DC supply** connected to the battery terminals when the battery is depleted, when two or three sensors run together, or for an extended campaign. Disconnect the battery wires first. The adapter shown uses a 5.5×2.5 mm barrel; verify polarity before connecting. The +12 V probe rail and the switched battery output are separate rails, so do not assume a 5 V USB supply will run an EC or turbidity probe.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino WQS water quality transmitter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A pulse limits. The -LS Li-ion pack may enter protection after storage; place the solar panel in direct sun to wake it before judging the unit dead. When a depleted battery is replaced or external power is fitted, keep the battery connection and the 3.3 V rail polarity correct. Calibration liquids are not supplied in the carton because they cannot be shipped by air.

### Deployment scenarios

#### A pH and turbidity monitor in a treatment sump

A WQS-LB with two probes: DR-PH01 and DR-TS1 on the 1-to-3 splitter. Mount the converter above the flood line with the antenna outside the steel cabinet, and leave a service loop so the probes can be lifted for cleaning. The 5 m standard cable suits a bench or a small sump; add only one extension if required, because each connector is an ingress point.

**What to verify**: FPort 2 flag `0x?` shows pH and turbidity bits; DS18B20 is either a real reading or `0x0CCC`; pH settles before the 20-minute uplink. Calibrate pH at 4.01/6.86/9.18 and turbidity against local standards. Check that the 12 V rail dwell is long enough for both probes, and that FPort 5 battery voltage is healthy after a week.

#### A three-probe aquaculture or seawater station

For EC, DO and pH, use DR-EC200, DR-DO1 and DR-PH01. This is a three-probe load: Dragino recommends external **3.3 V, 2 A** power at the battery terminals. The DO probe's 0–20 mg/L range and seawater-proof cable suit a cage, but the EC200 needs its two-stage calibration, which cannot use the simple `AT+CALEC=1`.

**What to verify**: the three sensor bits are present in the flag; DO reads in mg/L, EC200 in µS/cm and pH in pH units after the matching decoder; probe temperatures are plausible; the 3.3 V supply holds voltage during a simultaneous read. Log the first 24 hours and compare against a handheld meter before trusting an alarm.

#### A free-chlorine and pH check in a small plant room

DR-CL-2ML or DR-CL-10ML with DR-PH01 is a two-probe installation. The chlorine probe measures free residual chlorine, not total or combined chlorine, and has a ±5 % FS accuracy rather than a trace-level laboratory limit of detection. Keep the probe wet, protect it from sunlight, and follow its cleaning schedule; the pH reading is needed to interpret chlorine effectiveness.

**What to verify**: the chlorine range matches the dosing setpoint (2 mg/L or 10 mg/L), the probe fits the flow cell rather than a stagnant bucket, and the pH and chlorine readings track a portable comparator. Confirm the decoder version understands the CL probe; do not decode a chlorine raw value with the turbidity scale.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino WQS water quality transmitter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                             | Likely cause                                                                             | Fix                                                                                                                                                                                             |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FPort 2 fields are shifted or missing               | Parser assumes a fixed frame; only connected probes are present                          | Branch on the flag bits and use the matching decoder version                                                                                                                                    |
| DS18B20 shows 327.6 °C                              | `0x0CCC` is the no-sensor sentinel                                                       | Treat as null or fit a DS18B20                                                                                                                                                                  |
| New probe is not detected                           | Node has not re-identified it                                                            | Restart: hold ACT for five seconds (FAQ 8.3)                                                                                                                                                    |
| Readings reset or the node browns out with 3 probes | Battery cannot supply probe current                                                      | Use external 3.3 V, 2 A supply on the battery terminals (§8.1)                                                                                                                                  |
| pH will not calibrate                               | Dry bulb, coating, bubbles or wrong buffer                                               | Soak in KCl, rinse, remove bubbles, use local 4.01/6.86/9.18 buffers                                                                                                                            |
| EC reading wrong after `AT+CALEC`                   | ECK1 uses 1413 µS/cm calibration, ECK10 12.88 mS/cm; EC200 needs raw Modbus sequence     | Match command to probe and read §4.2                                                                                                                                                            |
| Turbidity unstable                                  | Air bubbles, fouling, sunlight or wrong NTU range                                        | Clean window, de-aerate, shade, calibrate with `AT+CALZD` or `AT+CALNTU`                                                                                                                        |
| FPort 3 poll returns 11 zero bytes                  | No records in window or clock not set                                                    | Enable PNACKMD, sync time or `AT+TIMESTAMP`, poll a known window                                                                                                                                |
| FPort 5 does not say `0x3C`                         | Wrong radio variant or wrong decoder                                                     | Check label for WQS-LB/LS; WQS-NB/NS is cellular and excluded                                                                                                                                   |
| -LS LED dead after storage                          | Li-ion protection tripped                                                                | Expose solar panel to sun, then press ACT                                                                                                                                                       |
| No uplink and no gateway traffic                    | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                             |
| Join Requests visible but no Join Accept            | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                            |
| Joined, but no sensor payload                       | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x3C`, firmware, band, sub-band and battery (for example `0x0DC8` = 3.528 V) |
| Payload decodes to zero or impossible values        | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                           |
| Battery reading falls quickly                       | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                              |
| Downlink never arrives                              | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                 |
| Reading is plausible but drifts                     | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                        |
| Configuration lost after reboot                     | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                               |
| Water ingress or condensation                       | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                   |
| Device will not respond to ACT                      | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                              |

### References and validation

This page was written from the Dragino Documentation Center article **WQS-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino WQS water quality transmitter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Six manual details need care.** First, the FPort 3 datalog table lists six optional 2-byte readings plus a 4-byte timestamp — 16 bytes when all are fitted — while the surrounding text says each entry is 11 bytes and the example is 10 bytes for three probes. Entries are variable and only the connected probes appear. Second, the FPort 2 flag is described as one byte in the table but as two bytes from version 1.3.1; check the actual frame against firmware. Third, the manual calls the unconnected DS18B20 value `0CCC` — 327.6 °C when divided by ten — instead of a null sentinel, so a decoder must reject it. Fourth, the probe list orders only eleven sensors, yet §4.7 documents a **DR-COD** probe not present in §9.2. Fifth, §1.2 lists an I²C interface and several I/O options that are not all exposed through the documented probe order codes; do not promise third-party probe compatibility without testing. Sixth, the DR-EC200 calibration procedure uses long raw Modbus writes and a second 111310 µS/cm solution, unlike the simple one-point `AT+CALEC` values for ECK1/ECK10; those are not interchangeable.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino PS-LB pressure sensors](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino SW3L flow sensors](dragino-sw3l-flow-sensor.md) · [Dragino DDS ultrasonic sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
