---
description: >-
  Dragino LCC01-LB LoRaWAN load cell converter guide: 4-wire load cell wiring,
  FPort 2 weight payload and scale factor, FPort 5 status, Load Cell Configure
  Tool calibration, AT commands, downlinks, batt
keywords:
  - Dragino LCC01-LB
  - LCC01-LB load cell converter
  - LoRaWAN load cell converter
  - LCC01-LB payload decoder
  - LCC01-LB wiring load cell
  - LCC01-LB calibration
  - Load Cell Configure Tool
  - LCC01-LB scale factor
  - LCC01-LB FPort 2 weight
  - LCC01-LB FPort 5 status
  - LCC01-LB AT commands
  - LCC01-LB downlink commands
  - LCC01-LB negative weight
  - LCC01-LB 8500 mAh battery
  - LCC01-LB firmware update
  - Dragino LCC01-LB price EU868
---

# Dragino LCC01-LB Load Cell Converter: 4-Wire Wiring, Weight Payload, Calibration and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **LCC01-LB**, a LoRaWAN 1.0.3 Class A converter that excites and reads a third-party 4-wire load cell and uplinks the weight on FPort 2, sold as `LCC01-LB-XX` for eight bands. **No load cell is included** — the 100 g to 10 T scale depends on the cell you wire to it. It is not the solar **LCC01-LS** that the retailer workbook also lists (there is no Dragino manual page for it), and it is not a weighing indicator: no display, no keypad, no relay. Calibration needs the Windows-only **Load Cell Configure Tool v1.1**, a USB-TTL adapter at 9600 baud and the 6-character AT PIN printed on the packaging label.
{% endhint %}

### What Dragino LCC01-LB LoRaWAN load cell converter is — and what it is not

The LCC01-LB is a **LoRaWAN load cell converter**: a battery-powered end node with a small load-cell transmitter board that excites a strain-gauge load cell, digitises its output and uplinks the weight over LoRaWAN. The manual lists truck scales, railway scales, supermarket scales, bench scales and heavy-duty scales as the intended applications (§1.1) and describes the range as **100 g to 10 T** — a span that comes from pairing a 3-byte weight reading with a programmable **Scale Factor**, not from one sensor. The load cell itself is not part of the product: §1.9 says the LCC01-LB "doesn't include load cell" and that you must find a suitable 4-wire cell yourself. The radio is LoRaWAN 1.0.3 Class A joined by OTAA, the pack is an 8500 mAh Li/SOCl2 ER26500 + SPC1520, and configuration is by BLE 5.1, AT commands over UART or LoRaWAN downlinks. Dragino quotes "up to 5 years" of use (§1.1) without publishing the interval behind that claim.

**What it reports.** Two uplink ports (§2.3):

* **FPort 5, device status (7 bytes)** — sensor model `0x32`, two-byte firmware version, frequency-band code, sub-band and battery in millivolts. The manual's TTN walkthrough shows it arriving after the join; downlink `0x2601` requests it again.
* **FPort 2, the weight frame** — 9 bytes in MOD 1 (`BAT` 2, `MOD` 1, `Weight Reading` 3, `Sensor State` 1, `Scale Factor` 2) and 10 bytes in MOD 2, which appends a one-byte **Weight Flag**. Weight in grams = Weight Reading × Scale Factor; Sensor State says whether the reading is positive (`0x00`) or negative (`0x01`).

**Two working modes.** MOD 1 "collects the current object weight regularly" and is the layout the default walkthrough produces. MOD 2 "collects the weight of objects all the time, and sends the current weight if it exceeds the set threshold" — it is paired with `AT+THRESHOLD=<weight>,<scale factor>`, and the Weight Flag reports whether the object "has been weighed".

**Calibration is part of commissioning.** A raw load cell is not a scale. §1.10 requires the Windows-only **Load Cell Configure Tool v1.1** on a USB-TTL adapter at 9600 baud, unlocked by the 6-character AT PIN on the packaging label: Zero Calibration with the scale empty, a Scale Factor chosen for the cell's range, then Weight Calibration against a known mass close to the cell's maximum.

**What it is not.** It is not a complete scale — no display, no keypad, no relay and no analogue input for a PLC; the load cell is the sensor and the weight is reported only over LoRaWAN. It is not the solar **LCC01-LS** that the workbook lists, and it is not a hobby breakout: it speaks Dragino's DLWS-005 AT command set, not SPI.

### Variant, probe and order-code matrix

One converter, eight band suffixes, one user-supplied load cell, and a calibration tool that is a download rather than a box item.

| Item                          | Order code       | Notes                                                                     |
| ----------------------------- | ---------------- | ------------------------------------------------------------------------- |
| LCC01-LB, EU868               | `LCC01-LB-EU868` | the row Antratek and EXP-Tech both list in the workbook                   |
| LCC01-LB, other bands         | `LCC01-LB-XX`    | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§7)               |
| Load cell                     | user-supplied    | §1.9: the LCC01-LB "doesn't include load cell" — any standard 4-wire cell |
| Load Cell Configure Tool v1.1 | Windows download | §1.10.1–1.10.2: required to calibrate; Windows only                       |
| USB-TTL adapter               | not in the box   | §1.10.2: needed for the PC tool and the AT console                        |
| Load cell transmitter board   | pre-fitted       | §1.9.1: wired to the motherboard by default                               |
| Solder-seal sleeves           | × 4 in the box   | §1.9.2: for joining the load cell's four wires                            |
| LCC01-LS                      | `LCC01-LS-EU868` | solar sibling in the workbook only — no reviewed manual page              |

`XX` is the default frequency band. §1.2's feature list names all eight bands and matches §7's order list and the §2.3.1 band codes, so there is no band-omission conflict to reconcile on this product. The weighing range is a cell-and-firmware property rather than an order code: the same `LCC01-LB-EU868` covers a 0–50 kg bench cell and a 10 t truck cell, and the difference is the Scale Factor and calibration you write in §1.10.3 and §3.3.6.

Two hardware revisions exist and are drawn separately in §1.9.1 and §1.9.2: the earlier board exposes an **8-pin** header (EXT\_, GND, 3.3 V, +5 V out, S+, E−, E+, S−), the newer one a **4-wire** header (S+, E−, E+, S−). Order code and band do not tell you which you have — look at the board.

### Official specifications

| Parameter             | Official figure                                                            |
| --------------------- | -------------------------------------------------------------------------- |
| Protocol              | LoRaWAN v1.0.3 Class A, OTAA by default (§1.2, §2.1)                       |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2, §7)          |
| Radio                 | max +22 dBm constant output, RX sensitivity down to −139 dBm (§1.3)        |
| Frequency range       | 862–1020 MHz (§1.3)                                                        |
| Supply                | built-in battery, 2.5–3.6 V                                                |
| Battery               | 8500 mAh Li/SOCl2, non-rechargeable (ER26500 + SPC1520, §4)                |
| Battery limits        | self-discharge <1 %/year @ 25 °C; max continuous 130 mA; boost 2 A for 1 s |
| Sleep current         | 5 µA @ 3.3 V                                                               |
| Transmit current      | 125 mA @ 20 dBm, 82 mA @ 14 dBm                                            |
| Operating temperature | −40…85 °C                                                                  |
| Load cell interface   | standard 4-wire interface to a third-party load cell (§1.2)                |
| Weighing range        | "scale from 100 g to 10 T" (§1.2), via the Scale Factor                    |
| Weight reading        | 3 bytes, 0–16 777 215 counts; Scale Factor 2 bytes                         |
| Sensor model code     | `0x32` (FPort 5 byte 0)                                                    |
| Configuration         | BLE 5.1 (60 s timeout), AT commands over UART, LoRaWAN downlinks           |
| Uplink interval       | 20 min default (§2.1)                                                      |
| Uplinks               | FPort 5 status 7 B; FPort 2 weight 9 B (MOD 1) or 10 B (MOD 2)             |
| Interrupt input       | one EXT\_ pin, `AT+INTMOD` / downlink `0x06`                               |
| Order code            | `LCC01-LB-XX`, XX = band                                                   |
| Enclosure, dimensions | §1.8 is drawings only — no text figures published                          |

The 862–1020 MHz line is the manual's own frequency-range wording for band 1 (HF) and covers every order-code band. Dimensions, weight, ingress rating and antenna type are absent from the text, so the table stops where the manual stops.

### Specifications the manual does not publish

The manual does not publish a battery-life calculation, an excitation current for the load cell, a sampling time or a conversion rate; §4 only links the Dragino battery information page, and the "up to 5 years" sentence in §1.1 has no interval beside it. It gives no accuracy, resolution, linearity, drift or temperature coefficient for the weighing chain — none of the numbers a scale engineer would quote — so the 100 g to 10 T phrase is a range claim, not a performance claim. There is no specification for the +5 V output or the 3.3 V pin, no enclosure rating or dimension in text (§1.8 is drawings), no antenna connector type, no flash or datalog section, no internal temperature reading and no firmware changelog inside the page. §6 is an empty **FAQ** heading, so every question in the FAQ below is answered from other sections or from the decoder. Finally, the manual never says how the hex strings in `AT+ZEROCAL=AA00A9ABA8`, `AT+TARE=AB00AAACAD` or `AT+GETVALUE=A300A2A4A5` are formed — they are printed once and must be copied exactly.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook lists the LCC01-LB at two retailers and a solar sibling at one. Prices are snapshots: Antratek shows both VAT-inclusive and exclusive figures, EXP-Tech excludes VAT, and IoT-Shop (which shows VAT-inclusive prices) has no LCC01 row.

| Retailer | Listing          | Price                        | What it is                                                                    |
| -------- | ---------------- | ---------------------------- | ----------------------------------------------------------------------------- |
| Antratek | `LCC01-LB-EU868` | €95.14 incl. / €79.95 excl.  | the converter, EU868 — product page verified                                  |
| EXP-Tech | `LCC01-LB-EU868` | €75.50 excl.                 | the same converter, EU868                                                     |
| Antratek | `LCC01-LS-EU868` | €101.09 incl. / €84.95 excl. | "solar powered" sibling — single listing, match not confirmed, no manual page |

Two things matter for a buyer. First, the LCC01-LB is quoted at €75.50 to €79.95 excluding VAT — a 6 % spread — and that price buys the **converter only**: the load cell, the USB-TTL adapter and the Windows calibration tool are not included, and a 1 t platform cell will cost more than the node. Second, the `LCC01-LS` row is a solar variant that the reviewed manual does not document at all: there is no `LCC01-LS` order-code entry in §7, no payload or charger description, and the workbook itself flags the listing as a single source whose match is not confirmed. Treat it as a separate product to verify with Dragino before ordering.

### The official illustrations: what each figure shows

![Dragino LCC01-LB LoRaWAN load cell converter](https://wiki.dragino.com/assets/images/image-20240124140905-2-31f70c96a90f8b66d42bcb73f60b6c3e.png)

_The LCC01-LB: a LoRaWAN load cell converter that excites a third-party 4-wire load cell and uplinks the weight. Source: Dragino LCC01-LB §1.1._

![LCC01-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250401161453-1-e6e56b78bcb05075557071467f960d2e.jpeg)

_The §1.8 mechanical section is a drawing only — the manual publishes no dimension, weight, ingress rating or antenna specification in text. Source: Dragino LCC01-LB §1.8._

![LCC01-LB old-version 8-pin load cell wiring map](https://wiki.dragino.com/assets/images/image-20240119112612-1-470537511795472a267bf1e0627ee991.png)

_Old-version wiring: an 8-wire header where only S+, S−, E+ and E− go to the load cell and pins 1–4 (EXT_, GND, 3.3 V, +5 V out) are spare. Source: Dragino LCC01-LB §1.9.2.\_

![LCC01-LB new-version 4-wire load cell wiring map](https://wiki.dragino.com/assets/images/LCC01_1.9.2-2b0b14cbaf28561002e35ef2eea497f7.png)

_New-version wiring: four wires only — yellow S+, blue E−, red E+, green S−. Source: Dragino LCC01-LB §1.9.2._

![Four solder-seal sleeves for the load cell wires](https://wiki.dragino.com/assets/images/image-20240110231958-1-aa32a03f83c3fd490594e4eb10de5d3c.png)

_The four solder-seal sleeves in the box: the documented way to join the load cell's four wires to the LCC01-LB leads. Source: Dragino LCC01-LB §1.9.2._

![Load Cell Configure Tool v1.1 interface breakdown](https://wiki.dragino.com/assets/images/image-20240115181015-3-07c7ff4cf5fe28c626b6b9493fe61f10.png)

_The utility window explained: COM port and baud rate, the 6-character AT PIN, the AT command box, weight readout, filter selectors, Scale Factor and the ZEROCAL and TARE buttons. Source: Dragino LCC01-LB §1.10.2._

![Load Cell Configure Tool default settings](https://wiki.dragino.com/assets/images/1754640747829-506-f17033159cfe0cc67b2a8b61fb67a2d3.png)

_The default screen: with a single USB-to-TTL adapter attached the COM port and 9600 baud settings can be used as they stand. Source: Dragino LCC01-LB §1.10.2._

![Zero calibration step in the Load Cell Configure Tool](https://wiki.dragino.com/assets/images/1754641703431-505-f673919146e22a832d886ddc65ab0d67.png)

_Calibration step 1: with the scale empty, click ZEROCAL to set the zero point. Source: Dragino LCC01-LB §1.10.3._

![Scale factor selection for a 0–500 kg load cell](https://wiki.dragino.com/assets/images/1754640970627-443-0b8869ab2bb2750ff768d7585b48f2d9.png)

_Calibration step 2: a 0–500 kg load cell uses Scale Factor 10, which lifts the reading range to weight reading × 10 = up to 655.35 kg. Source: Dragino LCC01-LB §1.10.3._

![Weight calibration with a known weight](https://wiki.dragino.com/assets/images/1754641793673-140-551cc818921af791b6aec530cf0e638b.png)

_Calibration step 3: place a known weight on the scale, enter its value and click WEIGHTCAL — Dragino advises a weight close to the load cell maximum. Source: Dragino LCC01-LB §1.10.3._

![FPort 5 device status decoded in TTN v3](https://wiki.dragino.com/assets/images/1704766955231-196-d94ca9b6ab12afb19e5a9b400c046591.png)

_The FPort 5 device-status frame as TTN v3 decodes it: sensor model, firmware version, frequency band, sub-band and battery. Source: Dragino LCC01-LB §2.3.1._

![FPort 2 weight frame decoded in TTN v3](https://wiki.dragino.com/assets/images/1704780311677-598-f6c795632edbdc92a297af5d3635bbad.png)

_The FPort 2 weight frame decoded: battery, MOD, weight reading, sensor state and scale factor. Source: Dragino LCC01-LB §2.3.2._

![Scale factor worked examples for the weight reading](https://wiki.dragino.com/assets/images/1704770093136-213-b5f760b18acc4eff78ef79bb103ebcbe.png)

_The manual's scale-factor table: a reading of 8994 means 8.994 kg at factor 1, 89.94 kg at 10 and 2.29347 t at 255. Source: Dragino LCC01-LB §2.3.2._

### Package contents, packing and the ACT button

§8 names one item: **LCC01-LB LoRaWAN Load Cell Converter × 1**. The dimension and weight lines of the packing table are printed as empty placeholders ("Device Size: cm", "Device Weight: g", "Package Size / pcs: cm", "Weight / pcs: g"), so no shipping figure is available from the manual.

Two items the manual mentions in the body are part of what you receive. First, §1.9.2: "The package box of LCC01-LB has four Solder Seal Sleeves" for joining the load cell's four wires to the converter's leads — shown in the figure above. Second, the load-cell transmitter board: §1.9.1 states that one end of the electronic scale transmission module is connected to the LCC01-LB motherboard and the other end to the load sensor, and that the transmitter and motherboard "are connected by default, and users do not need to manually connect them". The board arrives wired; you only connect the load cell.

Not in the box, by the manual's own account: the **load cell** (§1.9), the **USB-TTL adapter** and the **Load Cell Configure Tool v1.1** (§1.10.2, a Windows-only download), and anything to hold or mount the converter. The factory state is deep sleep (§1.5), so the first action on unpacking is a button gesture, not a screwdriver: more than 3 s on ACT joins, a 1–3 s press sends an uplink and opens BLE, five presses return the node to deep sleep with a red LED for 5 s.

### Uplink payload: bytes, sentinels and worked decodes

Two uplink ports and two weight layouts (§2.3). Multi-byte fields are big-endian.

**FPort 5 — device status, 7 bytes** (§2.3.1):

| Byte | Field            | Encoding                                                                                                                                                                              |
| ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x32` = LCC01-LB                                                                                                                                                                     |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4    | Sub-band         | `0x00`–`0x08` for AU915/US915; `0x0B`–`0x0C` for CN470; `0x00` otherwise                                                                                                              |
| 5–6  | Battery          | millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                    |

**FPort 2, MOD = 1 — the weight frame, 9 bytes** (§2.3.2):

| Byte | Field          | Encoding                          |
| ---- | -------------- | --------------------------------- |
| 0–1  | Battery        | millivolts; `0x0E10` = 3600 mV    |
| 2    | MOD            | `0x01`                            |
| 3–5  | Weight Reading | 3 bytes; `0x002322` = 8994        |
| 6    | Sensor State   | `0x00` positive, `0x01` negative  |
| 7–8  | Scale Factor   | 2 bytes; `0x0001` = 1 g per count |

**FPort 2, MOD = 2 — the same frame plus the Weight Flag, 10 bytes**: bytes 0–8 as above, then byte 9 `Weight Flag` — `0x00` the object "is not weighed repeatedly", `0x01` it "has been weighed". This is the layout that goes with `AT+THRESHOLD=<weight>,<scale factor>`.

The manual's worked example is the reading `0x002322` = **8994** with three scale factors: × 1 → 8994 g = 8.994 kg; × 10 → 89 940 g = 89.94 kg; × 255 → 2 293 470 g = 2293.47 kg = 2.29347 t. **Weight in grams = Weight Reading × Scale Factor**, and a negative result is signalled in Sensor State rather than by a two's-complement reading.

**Worked frames.** MOD 1: `0E10 01 002322 00 0001` → battery 3600 mV, MOD 1, reading 8994, state `00` (positive), factor 1 → 8.994 kg. The same reading with state `01` is −8.994 kg. MOD 2: `0B45 02 002322 00 000A 01` → battery 2885 mV, MOD 2, reading 8994, factor 10 → 89.94 kg, Weight Flag `01` (object weighed). A status frame such as `32 0100 01 00 0B45` reads model `0x32`, firmware v1.0.0, EU868, sub-band 0, 2885 mV.

**Decoder behaviour.** The published decoder reads FPort 2 as `batV` (mV ÷ 1000), `mod`, `weight_reading`, `weight_state`, `scale_factor` and `weight_g = reading × factor`, returning `Weight_flag` only when `mod == 2`; FPort 5 returns `BatV`, `SENSOR_MODEL`, `FIRMWARE_VERSION`, `FREQUENCY_BAND` and `SUB_BAND`. Anything else returns an `Unsupported fPort` error — see the conflicts section for two defects in the FPort 5 branch.

### Configuration: AT commands and downlinks

Configuration is BLE 5.1 (the recommended route), AT commands over a UART TTL adapter, or LoRaWAN downlinks (§3.1). The general commands — interval, join mode, confirmed uplinks, ADR/DR/TXP — are the shared DLWS-005 set; the LCC01-specific ones are below (§3.3).

| Task                           | AT command               | LoRaWAN downlink                        |
| ------------------------------ | ------------------------ | --------------------------------------- |
| Uplink interval                | `AT+TDC=60000` (ms)      | `01` + 3 bytes of seconds               |
| Device status request          | —                        | `2601`                                  |
| Interrupt mode (EXT\_ pin)     | `AT+INTMOD=0…3`          | `06` + 3 bytes (`06000003` rising edge) |
| Read the current weight        | `AT+GETVALUE=A300A2A4A5` | —                                       |
| Zero calibration               | `AT+ZEROCAL=AA00A9ABA8`  | —                                       |
| Weight calibration             | `AT+WEIGHCAL=1000,1`     | —                                       |
| Median / average filter        | `AT+FILTER=03,03`        | —                                       |
| Tare                           | `AT+TARE=AB00AAACAD`     | —                                       |
| Threshold (send when exceeded) | `AT+THRESHOLD=1000,1`    | —                                       |

**Reading the weight over AT.** `AT+GETVALUE=A300A2A4A5` answers with a 9-byte hex string, e.g. `AA A3 00 00 23 22 00 E8 FF`. Bytes 3–5 are the reading — `0x002322` = `0*65535 + 23*256 + 22` = 8994 — byte 6 is the sign (`0x00` positive, `0x01` negative), and the output prints `Weight Reading= 8994; Scale Factor= 1` and `Actual Weight= 8994(g)`. A negative reading with the object on the scale means the zero point is not calibrated, or the signal leads are reversed.

**Calibration steps (§1.10.3).** Connect the node to a PC with a USB-TTL adapter, open the Load Cell Configure Tool v1.1, choose the COM port and **9600 baud**, and enter the **6-character AT PIN** from the packaging label — the other buttons stay disabled until the password and port are entered. Then: (1) **ZEROCAL** with the platform empty; (2) set the **Scale Factor** for the cell's range — the manual's examples are factor 1 for a 0–50 kg cell and factor 10 for a 0–500 kg cell, which lifts the range to 0–655 350 g (655.35 kg); (3) **WEIGHTCAL** with a known mass on the platform, ideally close to the cell's maximum — the tool answers "Calibrate the weight Reading to XXXXg OK"; (4) verify with **Read the weight once** and a second known weight. The same window offers continuous reading, a median filter (1, 3, 5, 7, 9), an average filter (1–50; Dragino warns against values under 3 s) and the TARE and threshold buttons.

**Interrupt, filter and threshold.** `AT+INTMOD` sets the EXT\_ pin: 0 off (plain digital input), 1 both edges, 2 falling, 3 rising; downlink `06` takes three bytes (`06000000` off, `06000003` rising). `AT+FILTER=a,b` writes the median (1/3/5/7/9) and average (1–50) filter lengths. `AT+THRESHOLD=<weight>,<scale factor>` makes the node send immediately when the weighing exceeds the value — the MOD 2 companion command.

**General commands.** Interval, join mode, confirmed uplinks, retransmissions, ADR, data rate and transmit power are the shared DLWS-005 commands documented on Dragino's AT command page (§3.2); `AT+TDC=?` reads the interval back in milliseconds, and `AT+CFM`, `AT+NJM` and `AT+ADR` behave as on other Dragino nodes. None of them is LCC01-specific, which is why the table above lists only the commands that are.

**BLE and UART.** BLE is active after an uplink press, an activation or a power-on/reset and shuts down after 60 s without a connection (§1.7). Firmware is updated over the air (§5) or through the UART.

### Downloads and technical documents

| Resource                                     | Link                                                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Decoder repository (LCC01-LB folder)         | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                    |
| Current LCC01-LB manual                      | https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/lcc01-lb/             |
| Load Cell Configure Tool v1.1 (Windows)      | https://www.dropbox.com/scl/fo/qy2ghw6ytl8yoyp2n1xdc/h?rlkey=6sr4kdn5y7y6yn5xe9n7q8a4f\&dl=0      |
| Firmware (§5)                                | https://www.dropbox.com/scl/fo/3p5c6x13o0z23q3bupf88/h?rlkey=gvrvpf4x51lwng0ih13kn6wfl\&dl=0      |
| AT command and downlink reference (DLWS-005) | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/                 |
| OTA firmware update guide                    | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                   |
| Battery life calculation                     | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                      |
| Dragino support                              | support@dragino.cc (the LCC01-LB manual §9); support@dragino.com, Monday–Friday 09:00–18:00 GMT+8 |

§1.10.1 states the calibration utility is **Windows OS only**; §5 lists firmware for band changes, features and bug fixes, with a changelog in the same download. §6 of the manual is an empty FAQ heading, so the questions below are answered from the sections cited.

### Frequently asked questions

**Do I need to buy a load cell too?** Yes. §1.9: the LCC01-LB "doesn't include load cell" — it has a standard 4-wire interface for any third-party strain-gauge cell, and the 100 g to 10 T range is the converter's, set by the Scale Factor.

**How do I wire the load cell?** New-version boards: yellow S+, blue E−, red E+, green S−. Old-version 8-pin boards add EXT\_, GND, 3.3 V and +5 V out on pins 1–4, with S+ on 5, E− on 6, E+ on 7 and S− on 8. Four solder-seal sleeves are in the box.

**How do I calibrate it?** With the Windows-only Load Cell Configure Tool v1.1, a USB-TTL adapter at 9600 baud and the 6-character AT PIN on the label: ZEROCAL empty, set the Scale Factor, then WEIGHTCAL with a known weight near the cell's maximum (§1.10.3).

**What Scale Factor should I use?** The reading is 0–65535 g per the manual's wording: factor 1 for a 0–50 kg cell, 10 for a 0–500 kg cell (range 0–655.35 kg). Reading × factor = weight in grams — 8994 at factor 255 is 2.29347 t.

**What is the difference between MOD 1 and MOD 2?** MOD 1 uplinks the current weight on the schedule in 9 bytes; MOD 2 watches the weight "all the time", sends when `AT+THRESHOLD` is exceeded, and adds a 10th byte, the Weight Flag (`01` = object weighed).

**The weight reads negative — why?** The zero point is not calibrated (run ZEROCAL with the platform empty) or the signal wires are reversed; the manual adds that a reading that flips sign after calibration points to a mis-wired or mis-mounted cell.

**Which downlinks does it accept?** `01` + 3 bytes for the interval, `060000xx` for the interrupt mode and `2601` for the device status; everything else in §3.3 is AT-command only in the manual (calibration, filter, tare, threshold, interval).

**How do I get the device status frame?** Send downlink `0x26 01`; the node answers on FPort 5 with model `0x32`, firmware, band, sub-band and battery.

**Can I read the weight without sending a downlink?** Yes — `AT+GETVALUE=A300A2A4A5` over BLE or UART answers with the 9-byte hex string and prints `Weight Reading` and `Actual Weight`; the decoder in the repository covers the uplinks, not this console reply.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LCC01-LB LoRaWAN load cell converter is a LoRaWAN 1.0.3 Class A load cell converter that digitises a third-party 4-wire load cell and uplinks the weight, sensor state and scale factor on FPort 2, with a device-status frame on FPort 5. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LCC01-LB LoRaWAN load cell converter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lcc01-load-cell`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LCC01-LB joins by OTAA and runs Class A. The weight frame is on **FPort 2**, with the 7-byte device status on **FPort 5** — model `0x32`, firmware, band, sub-band and battery — which the manual's TTN walkthrough shows arriving after the join and which you can request again with downlink `0x2601`. Register it as LoRaWAN 1.0.3 OTAA with the DevEUI, AppEUI and AppKey on the sticker, then hold the ACT button for more than 3 s: the green LED fast-blinks five times, the node spends 3 s in OTA mode and joins. A 1–3 s press sends an uplink and opens BLE for 60 s.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Two uplinks must be decoded separately: **FPort 5** carries the 7-byte device status sent on join and on request (downlink `0x2601`), **FPort 2** the weight frame — 9 bytes in MOD 1 and 10 bytes in MOD 2, which adds the Weight Flag byte. A decoder that assumes FPort 2 for everything will read the status frame as a weight of 0x32…, so filter by port. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default (§2.1) — changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of **seconds** (the manual's examples `0100001E` = 30 s and `0100003C` = 60 s); §3.3.1's `AT+TDC=?` reply of 30000 ms is the generic stack example, not the product default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The LCC01-LB runs on an **8500 mAh Li/SOCl2** pack and the manual publishes sleep **5 µA** at 3.3 V and LoRa transmit **125 mA at 20 dBm** (§1.3), but no life in years: §4 only links the battery information page and §1.1's "up to 5 years" has no interval beside it.

A sanity check of your own is still useful. At the default 20-minute interval the node sends **72 uplinks a day**. A 9-byte frame at SF10 costs roughly 0.4 s of airtime at 125 mA, i.e. 50 mAs per uplink, or `72 × 50 = 3 600 mAs = 1 mAh` a day — about 0.36 Ah a year. Sleep at 5 µA adds `0.005 × 8760 = 44 mAh` a year. That radio-plus-sleep stack is **0.4 Ah a year**, an arithmetic upper bound near twenty years of nameplate capacity before self-discharge (<1 % a year at 25 °C) and before the load cell is counted.

The term that decides the answer is the one the manual omits: the current used to excite the load cell. A strain-gauge bridge is a low-resistance Wheatstone bridge and excitation is normally the largest current in such a design; if the converter samples only around an uplink the average is small, and if MOD 2 samples "all the time" (§2.3.2) it is not. Until Dragino publishes that number, treat the 5-year sentence as marketing and size the pack for a shorter life, or measure the bench current in both modes yourself.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes a sleep current of **5 µA** at 3.3 V, a LoRa transmit current of **125 mA at 20 dBm** (82 mA at 14 dBm), an 8500 mAh Li/SOCl2 pack with self-discharge below 1 % a year at 25 °C, a 130 mA continuous limit and a 2 A, 1 s boost (§1.3, §4). It does not publish the current the converter draws to excite the load cell, nor the sampling time, so any battery-life figure is an estimate: the load-cell bridge, not the radio, is the term the manual leaves out. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The LCC01-LB sits beside the load cell it measures, and a strain-gauge bridge is a millivolt source among motor drives, contactors and switching loads, so keep the four load-cell leads short, twisted and away from mains cabling, and earth the scale frame at one point only. The manual publishes no enclosure rating, antenna type or cable option for the converter, so treat the installation as indoor or in a cabinet unless Dragino confirms otherwise. The cited applications — truck scales, railway scales, bench and supermarket scales — are all places where a weighing platform is a metal structure that shadows the antenna: mount the node clear of the deck.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The old-version 8-pin board exposes a +5 V output, a 3.3 V pin and one interrupt input (EXT\_) besides the four load-cell wires (§1.9.2) — enough to power a small external circuit or take a digital trigger, at a current cost the manual does not quantify. The levers it does quantify are the interval (`AT+TDC`, downlink `01`) and the filter settings (`AT+FILTER`), which change how much the converter works per reading. For a long deployment, keep MOD 1 and a 20-minute or longer interval, and avoid MOD 2 ("collect the weight all the time") where battery life matters.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LCC01-LB LoRaWAN load cell converter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The LCC01-LB is powered by an **8500 mAh Li/SOCl2 ER26500 + SPC1520 pack** (§4): a primary, non-rechargeable lithium cell with a 2.5–3.6 V working range, a maximum continuous current of 130 mA and a 2 A, 1 s boost limit (§1.3). Do not attempt to recharge it or substitute a rechargeable cell of a different voltage. §4 links Dragino's battery information and replacement page rather than describing a battery door, so treat replacement as a service job. Spent Li/SOCl2 cells must go to a battery collection point under local rules.

### Deployment scenarios

#### A bench scale on a packing line

Wire a 0–50 kg 4-wire cell on a new-version board (yellow S+, blue E−, red E+, green S−), calibrate with Scale Factor 1 and a weight near 50 kg, and leave MOD 1 at the default interval so each 9-byte FPort 2 frame carries battery, reading, sign and factor. Add `AT+FILTER=03,03` if conveyor vibration shows in the readings.

**What to verify**: the FPort 5 frame shows `0x32` and the firmware, the FPort 2 reading times the Scale Factor matches a known test weight, and the Sensor State byte stays `00` with the platform loaded.

#### A 1 t platform with a 0–500 kg cell and Scale Factor 10

The same node covers a bigger cell: set Scale Factor 10, so a reading of 8994 becomes 89.94 kg and the 16-bit range reaches 655.35 kg. Do the WEIGHTCAL with a load close to the cell's maximum — Dragino's own advice — rather than with a 5 kg test weight.

**What to verify**: the Scale Factor bytes in FPort 2 read `000A`, `Weight_Reading × 10` equals the calibrated load, and the raw reading does not wrap at 65 535 before the platform is fully loaded.

#### Send-on-threshold for a fill station (MOD 2)

Where the server should hear only when a vessel is loaded, put the node in MOD 2 and write `AT+THRESHOLD=<weight>,<scale factor>`. The uplink grows to 10 bytes and the Weight Flag `01` says the object has been weighed; the flag is `00` on the plain readings.

**What to verify**: the FPort 2 frame is 10 bytes, the Weight Flag changes only on the threshold event, and the reading at the moment of the event equals the threshold weight times the factor.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LCC01-LB LoRaWAN load cell converter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                          | Likely cause                                                                             | Fix                                                                                                                                                                                                |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Calibration tool buttons stay disabled                           | USB-TTL port not selected, or the 6-character AT PIN not entered                         | Choose the COM port at 9600 baud and enter the PIN from the packaging label (§1.10.2)                                                                                                              |
| The weight reads 0 or a tiny value                               | Wrong Scale Factor for the cell, or no calibration has been run                          | Set the factor for the cell's range and repeat ZEROCAL and WEIGHTCAL (§1.10.3)                                                                                                                     |
| The weight reads negative                                        | Zero point not calibrated, or the signal leads (S+/S−) are reversed                      | Run ZEROCAL with the platform empty; check the wiring order for your board revision (§3.3.4)                                                                                                       |
| Weight reading is noisy or jumps                                 | Average filter set too low, vibration on the platform, or a floating cable shield        | Write `AT+FILTER=03,03`; the manual advises against average filter values under 3 s                                                                                                                |
| Readings stop at about 65535                                     | The manual's stated reading range is 0–65535 g, though the field is 3 bytes              | Raise the Scale Factor so the full-scale load fits the stated range                                                                                                                                |
| A downlink does not change the interval                          | Payload must be `01` plus 3 bytes of seconds                                             | Send `0100003C` for 60 s and wait for the next uplink; confirm in `AT+TDC=?`                                                                                                                       |
| Weight is right but with the object removed it reads a few grams | Zero has drifted after the tare was set                                                  | Click TARE or repeat ZEROCAL on the empty platform; the tare is described as temporary                                                                                                             |
| Downlink `2601` gives no reply                                   | Server queued it outside a Class A window, or sent the wrong port                        | Queue it on the downlink port the server uses for commands and wait for the next uplink                                                                                                            |
| No uplink and no gateway traffic                                 | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                |
| Join Requests visible but no Join Accept                         | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                               |
| Joined, but no sensor payload                                    | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — byte 0 is `0x32` for LCC01-LB, bytes 1–2 the firmware, byte 3 the band |
| Payload decodes to zero or impossible values                     | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                              |
| Battery reading falls quickly                                    | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                 |
| Downlink never arrives                                           | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                    |
| Reading is plausible but drifts                                  | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                           |
| Configuration lost after reboot                                  | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                  |
| Water ingress or condensation                                    | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                      |
| Device will not respond to ACT                                   | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                 |

### References and validation

This page was written from the Dragino Documentation Center article **LCC01-LB** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/lcc01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LCC01-LB LoRaWAN load cell converter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual and decoder inconsistencies found during this review. First, the published decoder's FPort 5 branch returns `SMODE: sensor` although the variable `sensor` is never assigned anywhere in the file — the model string is stored in `sensor_mode` — so the decoded status frame carries an `undefined` field. Second, the decoder has no `else` branch for ports other than 2 and 5: `Decoder()` returns `undefined` and `decodeUplink()` reports `Unsupported fPort`, which is the correct behaviour but leaves every other port undescribed. Third, the manual's `AT+GETVALUE` arithmetic reads "Weight=0&#x30;_&#x36;5535+2&#x33;_&#x32;56+22", using 65535 where a 16-bit byte shift is 65536 — harmless while the top byte is `00`, wrong the moment it is not. Fourth, §3.3.3 is titled "Set Interrupt Mode" but its response column calls the same command "Set Transmit Interval", and the option list is printed inside the example row. Fifth, §3.3.5 and §3.3.8 print `AT+ZEROCAL=AA00A9ABA8` and `AT+TARE=AB00AAACAD` as if they were argument strings; the manual never explains what those hex values are, so they must be copied verbatim. Sixth, the stated weigh range (100 g to 10 T) sits against a manual that describes the reading as 0–65535 g and stops its own scale-factor table at 255; reaching 10 t needs a factor of about 655. Seventh, §2.2 tells the reader to "press the button for 5 seconds to activate", while §1.6 defines 1–3 s as an uplink and more than 3 s as activation. Eighth, §3.3.1's `AT+TDC=?` example returns 30000 ms (30 s) although §2.1 states the default uplink interval is 20 minutes. Ninth, the old and new board revisions map the load cell to different pin numbers (5–8 versus 1–4) with no revision marking in the order code.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino AIS01-LB AI camera node](dragino-ais01-lb-ai-image-recognition-node.md) · [Dragino PB01 button](dragino-pb01-lorawan-button.md) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LMS01 leaf moisture sensor](dragino-lms01-llms01-leaf-moisture-sensor.md) · [Dragino DS20L distance detector](dragino-ds20l-smart-distance-detector.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
