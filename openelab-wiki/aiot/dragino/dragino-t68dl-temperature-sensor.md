---
description: >-
  Dragino T68DL LoRaWAN temperature sensor guide: TMP117 accuracy, 9-byte FPort
  2 payload decoding, FPort 5 status, FPort 3 datalog polling, alarm modes,
  downlink commands, battery life, packing, retail
keywords:
  - Dragino T68DL
  - T68DL temperature sensor
  - T68DL LoRaWAN
  - T68DL payload decoder
  - T68DL FPort 2
  - T68DL FPort 5
  - T68DL datalog
  - T68DL downlink commands
  - TMP117 temperature sensor
  - T68DL AT commands
  - T68DL alarm mode
  - AT+WMOD alarm
  - T68DL battery life
  - T68DL temperature inaccurate
---

# Dragino T68DL LoRaWAN Temperature Sensor: TMP117 Payload, Datalog, Alarm and Setup

{% hint style="info" %}
**Downlink-only configuration, one internal sensor.** The **T68DL** is a LoRaWAN 1.0.3 Class A temperature sensor built around a TMP117 (0.01 °C resolution, ±0.3 °C typical) in a sealed two-ear housing with a 2400 mAh non-replaceable Li-MnO₂ cell. Its periodic uplink is a **9-byte FPort 2 frame** (battery, temperature, TEMPH/TEMPL flags, Unix time); **FPort 5** returns a 7-byte status with the shared model byte `0x34`; **FPort 3** returns 11-byte datalog records. There is no UART, no BLE and no working AT console — every setting is a downlink — and the temperature-divisor conflict must be read before trusting a value.
{% endhint %}

### What Dragino T68DL LoRaWAN temperature sensor is — and what it is not

The Dragino **T68DL** is a battery-powered LoRaWAN 1.0.3 Class A temperature sensor: a small sealed transmitter with a built-in TMP117 digital temperature sensor, a tri-colour LED and a single ACT button. It sends one reading per interval — 20 minutes by default — and stores every reading in flash (up to 3,328 records) so a gateway outage does not lose data. Dragino positions it for cold chain, warehouse, building and equipment monitoring.

Three design choices define it. First, **the sensor is inside the housing**: there is no probe, no lead and no external connector, so the T68DL measures the temperature of the enclosure itself. Second, **configuration is downlink-only**: §3.1 is explicit that the device "does not support AT command configuration" and that the AT command formats printed in the manual are illustrative only. There is no USB port, no UART and no BLE, so every setting is a LoRaWAN downlink. Third, **the radio is optimised for airtime**: `AT+HDR=1`, the factory default, restricts the node to the two highest data rates, which is why the §4.2 battery table claims roughly nine years at 15-minute intervals in EU868.

The TMP117 is quoted at 0.01 °C resolution, ±0.3 °C typical accuracy and under 0.02 °C/year drift over −40…85 °C. That is the sensor chip's specification, not a system accuracy: the enclosure's thermal mass, the radio's self-heating and the mounting surface all add error the manual does not quantify. There is no display, no relay output, no humidity channel and no solar option, and the 2400 mAh CR17450 Li-MnO₂ cell is neither rechargeable nor replaceable.

### Variant, probe and order-code matrix

One hardware model, one internal sensor and eight regional order codes.

| Item            | Order code or setting                                         | Notes                                                               |
| --------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| T68DL           | `T68DL-XX`                                                    | single internal TMP117; 2400 mAh CR17450; no probe connector        |
| Frequency band  | `XX` = AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 | eight suffixes in §7; each band is a separate firmware build        |
| Uplink interval | downlink `01` + 3 bytes (seconds)                             | default 20 minutes (§2.1, §2.4.2)                                   |
| High data rate  | downlink `A1 01` / `A1 00`                                    | `AT+HDR=1` enabled by default; restricts the node to DR4–DR5 (§3.8) |
| Alarm behaviour | downlink `A5` variants                                        | modes 0–3: off, threshold, fluctuation, multi-sample (§2.7, §3.9)   |

**There is no second variant.** No LS solar model, no external-probe version and no enclosure or sensor option is listed, and §1.4 prints a single mechanical drawing. Everything on this page therefore applies to the whole family; the only per-unit choices are the band suffix on the label and the downlink configuration stored in flash.

Note two inconsistencies in the band list. §1.2's feature list names seven bands — CN470, EU433, KR920, US915, EU868, AS923, AU915 — and omits **IN865**, while §7's order table and the §2.4.1 FPort 5 band table both include it (`0x03` = IN865). Order the suffix you need rather than assuming the feature list is complete.

### Official specifications

| Parameter                 | Official figure                                                    |
| ------------------------- | ------------------------------------------------------------------ |
| Protocol                  | LoRaWAN 1.0.3 Class A, OTAA by default (§1.1, §2.1)                |
| Order-code bands          | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§7)        |
| Built-in sensor           | TMP117 (§2.4.2)                                                    |
| Resolution                | 0.01 °C (§1.3)                                                     |
| Accuracy                  | ±0.3 °C typical (§1.3)                                             |
| Long-term drift           | <0.02 °C/year (§1.3)                                               |
| Sensor operating range    | −40…85 °C (§1.3)                                                   |
| Default uplink interval   | 20 minutes (§2.1, §2.4.2)                                          |
| Periodic payload          | FPort 2, 9 bytes (§2.4.2)                                          |
| Status payload            | FPort 5, 7 bytes, model byte `0x34` (§2.4.1)                       |
| Datalog                   | 3,328 records; 11 bytes per record on FPort 3 (§1.2, §2.6.5)       |
| Battery                   | CR17450, 2400 mAh Li-MnO₂, non-rechargeable, non-changeable (§4.1) |
| Idle current              | 3 µA (§4.1)                                                        |
| Sampling current          | 5,304.47 µA (§4.1)                                                 |
| Energy per transmit cycle | max 14.28 µAh (§4.1)                                               |
| High data rate mode       | `AT+HDR=1` default; limits operation to DR4–DR5 (§3.8)             |
| Configuration             | LoRaWAN downlink only — no AT console, no BLE (§3.1)               |
| Indicators                | tri-colour LED and one ACT button (§1.2, §2.2)                     |
| Firmware update           | OTA over LoRaWAN (§5)                                              |
| Package / weight          | 100 × 45 × 30 mm, 75 g (§8)                                        |
| Order code                | `T68DL-XX` (§7)                                                    |

**Radio figures are not published for the T68DL.** §1.3 contains only the TMP117 block — no transmit power, no sensitivity and no frequency range (MHz). The +22 dBm / −139 dBm pair used on this page is an SX1262-class **planning figure** from sibling Dragino sensors, not a T68DL specification, and is labelled as such wherever it appears.

### Specifications the manual does not publish

Several things an integrator would normally look for are absent. There is no **IP or IK rating** — the retailer workbook calls the T68DL "IP68", but the manual never prints an ingress-protection figure — and no **humidity range**, **enclosure material** or **condensation** statement. §1.4 supplies a mechanical drawing (41 mm × 61.5 mm body, 85.5 mm including the mounting ears, 21.5 mm deep) but no device weight; the 75 g in §8 is the packed parcel.

On the metrology side there is no **system accuracy** for the complete device, no **thermal time constant** or response curve, no **self-heating** figure, no **calibration certificate** and no statement of where the TMP117 sits inside the housing beyond the front-cover window. There is no **battery-level threshold table** (what voltage triggers a low-battery warning), no **battery replacement** procedure, and no **flash endurance** or "flash full" behaviour for the 3,328-record datalog. §2.5's Datacake walkthrough is screenshots only.

For the radio, §2.4.1's sub-band ranges and §4.2's battery table are the only regional detail; §3.1 defers the common interval, ADR, data-rate and transmit-power commands to the shared DLWS-005 page without printing their codes. There is no **firmware changelog text** (a download link only), no **LED state table** beyond the three ACT gestures, and no **join-backoff** or **downlink-retry** description.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook lists the T68DL in three EU868 versions. All three are snapshots and none states which band's firmware is flashed beyond the SKU.

| Retailer | Listing        | Price                           | Match basis                                       |
| -------- | -------------- | ------------------------------- | ------------------------------------------------- |
| IoT-Shop | `DG-T68DL-868` | €28.44 incl. VAT                | SKU derived from the listing URL; no ex-VAT price |
| Antratek | `T68DL-EU868`  | €35.64 incl. / €29.95 excl. VAT | product page; normalised SKU                      |
| EXP-Tech | `T68DL-EU868`  | €20.80 excl. VAT                | product page; normalised SKU                      |

The two ex-VAT figures are about 44 % apart (€29.95 versus €20.80), so the rows are not interchangeable quotes. The workbook's own title describes the product as an **"IP68 LoRaWAN Temperature Sensor"**; that IP68 claim comes from the retail listing, not from the Dragino manual, which publishes no ingress-protection rating (§1.3, §8). No listing mentions a battery, bracket or antenna beyond the single sensor in the box.

### The official illustrations: what each figure shows

![Dragino T68DL LoRaWAN temperature sensor](https://wiki.dragino.com/assets/images/image-20241205103955-1-12c8e65f19f266ef8a94bbfd756374cb.jpeg)

_The T68DL: a sealed two-ear housing with the TMP117 behind the round front window, an LED and an ACT button, a printed DevEUI and the FCC ID ZHZT68DL. Source: Dragino T68DL §1.1._

![T68DL mechanical drawing](https://wiki.dragino.com/assets/images/1756457259314-536-f8667e4ad4e0f71641ccf616e0275c46.png)

_Mechanical drawing: 41 mm wide, 61.5 mm tall (85.5 mm over the mounting ears) and 21.5 mm deep, with moulded ears top and bottom. Source: Dragino T68DL §1.4._

![T68DL front face: LED, ACT button and temperature sensor](https://wiki.dragino.com/assets/images/image-20241120092829-3-897eacb95806eda4205f788fb9e68385.png)

_The front face annotated: LED and ACT button in the upper half, the temperature sensor behind the lower round window, and the QR code, DevEUI and serial number on the label. Source: Dragino T68DL §2.2._

![Registration key label with DevEUI, AppEUI and AppKey](https://wiki.dragino.com/assets/images/image-20230426083319-1-2d08515ad171ffeaa78fda6161717b08.png)

_The registration-key sticker: DevEUI, AppEUI, AppKey, serial number and QR code. Photograph it before mounting the unit. Source: Dragino T68DL §2.3._

![Registering the T68DL in The Things Network](https://wiki.dragino.com/assets/images/image-20241025090709-5-4df380c0b967c5f96dfb9fe30f6726b7.png)

_TTN "Register end device": enter end device specifics manually, frequency plan Europe 863–870 MHz (SF12 for RX2), LoRaWAN 1.0.3, RP001 Regional Parameters 1.0.3 revision A, then the JoinEUI. Source: Dragino T68DL §2.3._

![TTN custom JavaScript payload formatter for the T68DL](https://wiki.dragino.com/assets/images/image-20241025101057-9-bd9f550871aebf6a44e9145684e5c2c5.png)

_The TTN payload formatter with the T68DL JavaScript decoder pasted in and a test frame 0C BD 0A D7 00 67 1A FA 98 on FPort 2 decoding to 3.261 V, 27.75 °C and both flags False. Source: Dragino T68DL §2.3._

![FPort 5 device status decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20241025101800-10-e9fea18a62d45e1ea028aa0ca6d25a75.png)

_The status exchange in the TTN live log: downlink 26 01 on FPort 1 produces 34 01 00 01 FF 0C D5 on FPort 5 — model T68DL, firmware 1.0.0, EU868, sub-band NULL, 3.285 V. Source: Dragino T68DL §2.4.1._

![FPort 2 temperature frames decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20241025103329-11-56b2a2bcfb19acd47fcf332432995db1.png)

_The periodic FPort 2 frames in TTN: 0C BF 0A FE 00 67 1A FF 48 decodes as 3.263 V, 28.14 °C, TEMPH and TEMPL both False — the screenshot that confirms the ÷100 divisor. Source: Dragino T68DL §2.4.2._

![T68DL device page in Datacake](https://wiki.dragino.com/assets/images/image-20241028113331-3-126590173a5c5e694f51496bb6efceec.png)

_Datacake after the TTN integration: the T68DL device exists but has "no dashboard, yet" until edit mode is enabled — note also the fleet breadcrumb still reading LWL04. Source: Dragino T68DL §2.5._

![Cold-chain datalog use case diagram](https://wiki.dragino.com/assets/images/image-20241127092254-2-0ca96517c77eb3c08cab48c6c0ee7d47.png)

_The cold-chain diagram: a van with no LoRaWAN coverage stores readings, then uploads the backlog automatically when it reaches coverage at the distribution centre or shop. Source: Dragino T68DL §2.6.2._

![DeviceTimeAns payload format](https://wiki.dragino.com/assets/images/image-20220523001219-11-2a2e27f916ac54aecb6cd963025cc844.png)

_DeviceTimeAns: four bytes of 32-bit unsigned seconds since the epoch plus one byte of fractional second in 1/256 s steps — the server reply that sets the T68DL clock. Source: Dragino T68DL §2.6.3._

![Epoch converter and decimal-to-hex conversion for the timestamp](https://wiki.dragino.com/assets/images/image-20220523001219-12-fd5ea080b889dbb5d051d428ca7c3bc1.png)

_Converting a Unix time by hand: EpochConverter for the decimal value and a decimal-to-hex tool for the four bytes to put after downlink 30. Source: Dragino T68DL §2.6.3._

![FPort 3 datalog poll reply decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20241025162743-14-1e0d9219858a6c96948562bee006ab4a.png)

_A datalog poll answered on FPort 3: three uplinks of four 11-byte records each, decoded as \[28.8, 2024-10-22 20:35:14], \[28.82, 20:55:14], \[28.85, 21:15:14] and so on, PNACKMD False. Source: Dragino T68DL §2.6.5._

### Package contents, packing and the ACT button

§8 lists one line: **T68DL Temperature Sensor × 1**, packed at **100 × 45 × 30 mm** and **75 g**. Nothing else is in the box — no bracket, no screw, no desiccant pack, no USB adapter. The two mounting ears visible in the §1.4 drawing are moulded into the housing.

The battery is a **CR17450, 2400 mAh Li-MnO₂** cell, factory-fitted, **not rechargeable and not changeable** (§4.1). The "up to 10 years" headline in §1.1 is asterisked to the battery-analyzer chapter, and §4.2's own table is quoted for a 15-minute interval, not for the 20-minute default.

**ACT button** (§2.2): a press of **1–3 s** sends a test uplink — the blue LED blinks once if the node is already joined; **more than 3 s** activates the device — the green LED fast-blinks five times, the node joins the network, and the green LED stays solid for 5 s on success; **five presses** deactivate it — the red LED stays on for 5 s and the node returns to deep sleep. The unit ships in deep sleep, so a new T68DL will not join until it is activated.

### Uplink payload: bytes, sentinels and worked decodes

All multi-byte integers are big-endian. Check **FPort and length** first: FPort 2 is one 9-byte reading, FPort 5 a 7-byte status reply and FPort 3 a chain of 11-byte datalog records.

**FPort 5 — device status, 7 bytes** (§2.4.1; requested with downlink `26 01` on **FPort 1**):

| Byte | Field            | Encoding                                                                                                                                                                              |
| ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x34` = T68DL                                                                                                                                                                        |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4    | Sub-band         | `0x00`–`0x08` for AU915/US915, `0x0B`–`0x0C` for CN470, `0x00` otherwise (`0xFF` prints as NULL)                                                                                      |
| 5–6  | Battery          | millivolts; `0x0CD5` = 3285 mV, `0x0B49` = 2889 mV                                                                                                                                    |

The §2.4.1 TTN log shows `34 01 00 01 FF 0C D5` → model T68DL, firmware 1.0.0, EU868, sub-band NULL, 3.285 V.

**FPort 2 — real-time temperature, 9 bytes** (§2.4.2):

| Byte | Field                | Encoding                                                                           |
| ---- | -------------------- | ---------------------------------------------------------------------------------- |
| 0–1  | Battery              | millivolts; `0x0CBF` = 3263 mV                                                     |
| 2–3  | Temperature (TMP117) | signed 16-bit, **÷100 °C**; `0x0AFE` = 2814 → 28.14 °C; `0xFF3F` = −193 → −1.93 °C |
| 4    | Flags                | bit 0 TEMPH, bit 1 TEMPL                                                           |
| 5–8  | Data\_time           | Unix seconds; `0x671F024A` = 1730085450 = 2024-10-28 03:17:30 UTC                  |

**The temperature divisor is wrong in the manual.** §2.4.2's positive example (`0x0AFE` → 28.14 °C) needs ÷100, but its negative example (`0xFF3F` → −19.3 °C) needs ÷10. The datalog example, multi-sample example, repository decoder and both TTN screenshots all use **÷100**; decode at ÷100 and verify against a reference thermometer.

**FPort 3 — datalog records, 11 bytes each** (§2.6.5):

| Byte | Field            | Encoding                                                         |
| ---- | ---------------- | ---------------------------------------------------------------- |
| 0–3  | Reserved         | `FF FF FF FF` in every published example                         |
| 4–5  | TMP117\_Temp     | signed 16-bit, ÷100 °C; `0x0B40` = 28.80 °C                      |
| 6    | ACK message flag | bit 7 no-ACK message, bit 6 poll message flag, bits 5:0 reserved |
| 7–10 | Unix timestamp   | `0x67180C82` = 1729629314 = 2024-10-22 20:35:14 UTC              |

The worked reply is `FFFFFFFF 0B40 40 67180C82` → 28.8 °C, poll reply (bit 6 set), timestamp 2024-10-22 20:35:14. A poll returns as many records as the current data rate allows: **DR0** one record (11 bytes), **DR1** four records (44 bytes within the 53 allowed), **DR2** eleven records, **DR3** twenty-two records. If the window is empty the node uplinks 11 zero bytes.

**Decoder behaviour.** The published T68DL decoder switches on the port. FPort 2 divides by 100, reports `BatV` in volts, both flag booleans and a local-time `Data_time`, sets `Node_type`, and — importantly — returns a result **only when `bytes.length == 9`**; any other length falls out of the switch with an undefined decode. FPort 3 reads only the first record's flag byte into `PNACKMD` (`bytes[6] >> 7`), so the bit-6 poll flag is never surfaced, and concatenates each record as `[temp,time],`.

### Configuration: AT commands and downlinks

**There are no working AT commands on this device.** §3.1 states that the T68DL "can only be configured via Downlink commands and does not support AT command configuration"; the `AT+…` lines in §2.7 and §3 are printed "solely for easier understanding of command functions" and are not accepted by the unit. Everything below is sent as a payload on **FPort 1** — the port used by the TTN logs — delivered in a Class A downlink window after an uplink.

| Function                 | Downlink                        | Manual example                                           |
| ------------------------ | ------------------------------- | -------------------------------------------------------- |
| Set transmit interval    | `01` + 3 bytes, seconds         | `0100003C` = 60 s; `0100001E` = 30 s (§3.2)              |
| Set system time          | `30` + 4 bytes Unix             | `30671F024A` = 1730085450 → 2024-10-28 03:17:30 (§2.6.3) |
| Time sync mode           | `28 01` enable, `28 00` disable | SYNCMOD, default 1; reboot needed (§3.4)                 |
| Time sync interval       | `29` + 1 byte, days             | `290A` = 10 days, the default; reboot needed (§3.5)      |
| Clear flash records      | `A3 01`                         | same as AT+CLRDTA (§3.6)                                 |
| Auto-send no-ACK         | `34 01`                         | PNACKMD=1; factory default 0 (§3.7)                      |
| High data rate           | `A1 01` / `A1 00`               | HDR, factory default 1 (§3.8)                            |
| Alarm configuration      | `A5 …`                          | mode `00`–`03` (§2.7, §3.9)                              |
| Read alarm configuration | `A5 FF`                         | answer arrives on FPort 8 (§3.9)                         |
| Request device status    | `26 01`                         | answer is the 7-byte FPort 5 frame (§2.4.1)              |
| Poll datalog             | `31` + start + stop + interval  | `31 67180C82 671836B2 05` (§2.6.4)                       |

**Interval.** `01` plus three big-endian seconds bytes: `0100003C` = 60 s. §3.2's 30000 ms `AT+TDC=?` example is the shared DLWS-005 demonstration; the default is **20 minutes**.

**Time.** With SYNCMOD=1 (default), the node sends `DeviceTimeReq` after joining and receives `DeviceTimeAns` (32-bit seconds plus a 1/256 s fraction). `30` sets the clock manually (use SYNCMOD=0); `29` sets the re-sync interval, default 10 days. Reboot with `04 FF` or a power-cycle for SYNCMOD/SYNCTDC changes.

**Datalog prerequisites.** Set `SYNCMOD=1` and **`PNACKMD=1`** (`3401`; factory 0). The node then requires an ACK, marks missed readings and re-sends the backlog every 10 s after one arrives. Poll with `31` + start + stop + interval; `31 67180C82 671836B2 05` covers 2024-10-22 20:35:14–23:35:14 and spaces replies 5 s apart (5–255 s).

**Alarms.** `A5` selects a mode; `A5 00` cancels. Mode 1 is a threshold window: `A5 01 0A 1194 2904` → `AT+WMOD=1,10,45,105` (10 s sampling; signed limits ÷100, low first). Mode 2 is a fluctuation alarm: `A5 02 0A 02` → `AT+WMOD=2,10,2` (±2 °C from the last uplink). Mode 3 batches repeated samples: `A5 03 003C 14 FFF0 0020 01` → `AT+WMOD=3,60,20,-16,32,1` (60 s, 20 readings, −16…32 °C, enabled). Mode 3's sampling interval is two bytes; modes 1–2 use one. `A5 FF` reads the configuration on **FPort 8**. Alarm mode adds consumption; lengthen the normal interval.

**High data rate.** `AT+HDR=1` (default) restricts operation to DR4–DR5; `A1 00` restores DR0–DR5. At 15 minutes, §4.2 claims 9 years (EU868) and 7 years (US915) with HDR on, versus 1.2 and 3.8 years off. §3.1 defers ADR, data-rate and transmit-power commands to the shared DLWS-005 article.

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T68DL documentation article       | https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/t68dl/                                                                                        |
| Decoder repository                | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                                                                                            |
| T68DL firmware and changelog      | https://www.dropbox.com/scl/fo/ztlw35a9xbkomu71u31im/AHWC467h4jcFvS5-q1p7wkk/LoRaWAN%20End%20Node/T68DL?rlkey=ojjcsw927eaow01dgooldq3nu\&subfolder\_nav\_tracking=1\&dl=0 |
| AT command and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/                                                                                         |
| OTA firmware update guide         | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                                                                                           |
| Battery life calculation          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                                                                                              |
| Dragino support                   | Support@dragino.cc (T68DL manual §9); also support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                                                           |

§5 lists one update route — OTA over LoRaWAN — and says the firmware may be changed to move to another frequency band, to add features or to fix bugs. The firmware folder holds the images and the changelog; neither is reproduced in the article text.

### Frequently asked questions

**Which sensor is inside the T68DL, and what accuracy should I expect?** A **TMP117** rated 0.01 °C resolution, ±0.3 °C typical, <0.02 °C/year and −40…85 °C (§1.3). That is the chip, not the system: the sealed housing adds thermal lag, radio self-heating and mounting error. Compare against a reference thermometer at the installation position before setting alarm thresholds.

**How do I change the uplink interval when there are no AT commands?** Send a downlink on FPort 1: `01` plus three seconds bytes — `0100003C` = 60 s, `0100001E` = 30 s (§3.2). The factory default is 20 minutes (§2.1).

**The temperature reads about ten times too high. Why?** §2.4.2 contradicts itself: `0x0AFE` → 28.14 °C needs ÷100, while `0xFF3F` → −19.3 °C needs ÷10. The decoder, datalog example and TTN screenshots use **÷100**; decode at ÷100 and confirm against a reference thermometer.

**How do I get the readings stored while the gateway was down?** Set `SYNCMOD=1` and `PNACKMD=1` (`3401`), verify the server answers `DeviceTimeReq` (TTN v3, ChirpStack and LORIOT do; TTN v2 does not), then poll with `31` + start + stop + interval — for example `31 67180C82 671836B2 05`. FPort 3 returns 11-byte records, 1, 4, 11 or 22 per uplink at DR0–DR3; an empty window returns 11 zero bytes.

**What do the three alarm modes do?** Mode 1 compares the reading with a low/high window, mode 2 alarms on a ±N °C change from the last uplink, and mode 3 sends a batch of repeated samples in one uplink. `A5 FF` reads the configuration on **FPort 8**; alarm mode adds consumption, so lengthen the normal interval.

**How long will the battery last, and can it be replaced?** The 2400 mAh CR17450 Li-MnO₂ cell is neither rechargeable nor replaceable. §4.2 claims about 9 years (EU868) and 7 years (US915) at 15 minutes with HDR on, 1.2 / 3.8 years with HDR off; the 20-minute default gives roughly 6 years on the 14.28 µAh worst-case cycle.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino T68DL LoRaWAN temperature sensor is a LoRaWAN 1.0.3 Class A temperature sensor whose periodic measurement is a 9-byte FPort 2 frame — battery, TMP117 temperature, high/low alarm flags and a Unix timestamp — with a 7-byte device-status frame on FPort 5 and 11-byte datalog records on FPort 3. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino T68DL LoRaWAN temperature sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm (SX1262-class planning figure; not printed in this manual); that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `dragino-t68dl`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The T68DL leaves the factory in deep sleep and joins by OTAA only once it is activated. Register it as LoRaWAN 1.0.3 with the DevEUI, AppEUI and AppKey from the label, then hold the ACT button for more than 3 s: the green LED fast-blinks five times, the node joins the network, and the green LED stays solid for 5 s on success. There is no serial port, no BLE console and no working AT interpreter — every setting below is a downlink. The measurement port is **FPort 2**, the status reply is **FPort 5**, datalog retrieval is **FPort 3** and the alarm-configuration readback answers on **FPort 8**.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Port and length must be checked together. Send the status request `2601` (on FPort 1) and read the reply on **FPort 5**; the periodic reading is **FPort 2** at exactly 9 bytes — the published decoder returns an object only when `bytes.length == 9`; datalog replies arrive on **FPort 3** as a chain of 11-byte records; the alarm-configuration readback `A5FF` answers on **FPort 8**. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default (§2.1, §2.4.2), changed with downlink `01` plus three bytes of **seconds** (`0100003C` = 60 s); §3.2's `AT+TDC=?` reply of 30000 ms is the shared DLWS-005 example, not this product's factory setting, and §4.2's battery table is quoted at 15 minutes. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The §4.1 figures allow a rough ceiling. At the **20-minute default** the node sends **72 uplinks a day**. The manual's "power per transmit cycle: max 14.28 µAh" gives `72 × 14.28 = 1,028 µAh/day`, i.e. `1.03 mAh/day` — about **6.4 years** from a 2400 mAh cell before anything else is counted.

Add the **3 µA** idle floor: `3 µA × 24 h = 72 µAh/day` (0.07 mAh/day). Add sampling: the manual quotes a **5,304.47 µA** sampling current but no sampling duration, so assume 1 s per cycle as an illustration — `5.3 mA × 1 s = 1.47 µAh` per sample, `72 × 1.47 = 106 µAh/day`. The total is about **1.21 mAh/day**, or roughly **5.4 years** at 20 minutes.

Now shorten the interval to **5 minutes** (288 uplinks/day): the radio term alone is `288 × 14.28 = 4,112 µAh/day` (4.11 mAh/day) and the total is about **4.6 mAh/day — 1.4 years**. Four times the uplink rate costs roughly four times the energy; the payload does not compress.

These are upper bounds: §4.2's own table claims about **9 years** at 15 minutes in EU868 with `AT+HDR=1`, which is only possible if the average cycle uses far less than the 14.28 µAh maximum. Use the arithmetic to compare interval choices and Dragino's battery analyzer for absolute figures.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm (SX1262-class planning figure; not printed in this manual) maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

**The T68DL manual prints no radio figures at all** — no transmit power, no receiver sensitivity and no frequency range in MHz — so the +22 dBm and −139 dBm used above are SX1262-class planning values borrowed from sibling Dragino sensors with the same radio class, not T68DL specifications. Replace them with measured or manufacturer-confirmed numbers before relying on the margin. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A temperature sensor in a sealed housing measures the housing. The TMP117 sits behind the round window on the front cover (§1.4, §2.2), so the enclosure's thermal mass low-passes every change and the radio's own dissipation adds an offset that only sampling frequency can change. Mount the T68DL in shade or a radiation shield, away from motors, warm walls and pipework, and let it settle after handling or a datalog burst before comparing it with a reference thermometer.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The T68DL is powered by a **CR17450 Li-MnO₂** cell of 2400 mAh (§4.1) that is fitted at the factory: "None-Rechargable, None-Changeable". There is no charging input, no solar connector and no battery door, so the node is a consumable — when the cell is flat the unit is replaced. Li-MnO₂ capacity falls in the cold: a −20 °C freezer or cold room will not see the 25 °C nameplate, and the manual publishes no discharge curve.

Two configuration choices dominate life. The first is the uplink interval — every halving of it doubles the radio energy. The second is `AT+HDR`, which the factory sets to 1 and which restricts the node to DR4–DR5: §4.2 shows 9 years versus 1.2 years (EU868) and 7 versus 3.8 years (US915) at a 15-minute interval. Because there is no console, both are set with downlinks — `01…` for the interval, `A101`/`A100` for the data-rate mode.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino T68DL LoRaWAN temperature sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The 2400 mAh **CR17450 Li-MnO₂** cell is **non-rechargeable and not replaceable** (§4.1): never connect a charger or solar panel, never open the housing to reach the cell, and do not expose the unit to temperatures outside the −40…85 °C operating range — a lithium cell that is heated or crushed can vent. Dispose of the whole unit under local battery-waste rules.

### Deployment scenarios

#### Cold-chain van and pallet monitoring with the datalog enabled

A T68DL riding in a refrigerated van loses the gateway for most of its route, which is exactly what the datalog is for. Send `3401` to enable PNACKMD, keep `SYNCMOD=1`, set the interval to 5 minutes (`0100012C`, expecting the battery cost shown above), and poll with `31` + start + stop + `05` whenever the van returns. **Verify**: FPort 3 records come back 11 bytes each, with bit 6 set on poll replies and bit 7 set on records that originally went unacknowledged

#### Warehouse or plant-room ambient monitoring at the default 20 minutes

Leave the interval, HDR mode and factory profile alone, register it as LoRaWAN 1.0.3 OTAA, and mount the unit away from the loading door and from direct sun. Set the threshold alarm with `A5 01 0A 1194 2904` (45.00 / 105.00 °C — values chosen for a plant room) or a more realistic pair decoded from the same format. **Verify**: FPort 2 arrives every 20 minutes with a 9-byte payload and the battery voltage declines by roughly 1–2 mV a month.

#### Moving an alarm window from the desk

You cannot walk up to the device with a laptop: use `A5` downlinks. Threshold: `A5 01 0A 1194 2904`. Fluctuation: `A5 02 0A 02`. Multi-sample: `A5 03 003C 14 FFF0 0020 01`. After sending, read the configuration back with `A5 FF` and check the FPort 8 reply matches. **Verify**: the readback bytes and the FPort 8 decode agree with the limits you intended, and the next FPort 2 alarm flag sets when a limit is crossed.

#### Extending life on a mains-adjacent site with a weak cell edge

If the site sits at the edge of coverage, `AT+HDR=1` (DR4–DR5 only) can prevent the node reaching the gateway at a usable data rate. Send `A1 00` to allow the full DR range, at the cost shown in §4.2 (about 1.2 years instead of 9 in EU868 at 15 minutes), and lengthen the interval to recover the budget. **Verify**: the network server's data-rate log shows the node moving to lower DRs and the join margin improves.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino T68DL LoRaWAN temperature sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No join and no gateway traffic               | Node still in deep sleep, wrong band firmware or mistyped keys                           | Hold ACT for more than 3 s until the green LED fast-blinks five times; check the `-XX` suffix against the gateway plan                                                                                                                                                                                 |
| Device does not respond to AT commands       | By design: the T68DL is downlink-only (§3.1)                                             | Send the `AT+…` equivalent as the FPort 1 downlink in the configuration table                                                                                                                                                                                                                          |
| Temperature reads \~10× or \~100× off        | The ÷10 versus ÷100 contradiction in §2.4.2                                              | Decode at ÷100 (`0x0AFE` → 28.14 °C) and check against a reference thermometer                                                                                                                                                                                                                         |
| Temperature reads a few degrees high         | Enclosure in sun, near a wall, motor or heat source, or self-heating after activity      | Shade or shield the housing, move it from heat sources, wait several minutes before comparing                                                                                                                                                                                                          |
| FPort 2 returns no decode                    | Frame length is not 9 bytes, or the wrong port                                           | Confirm 9 bytes on FPort 2; the decoder has no length guard and returns nothing for other lengths                                                                                                                                                                                                      |
| FPort 5 shows no sensor model                | Model byte is not `0x34`                                                                 | Check the payload begins with `34`; `0x34` is shared with the TC01-LB family                                                                                                                                                                                                                           |
| Datalog poll returns 11 zero bytes           | Nothing stored in the window, `PNACKMD` still 0, or time never synced                    | Send `3401`, confirm SYNCMOD=1 and a working DeviceTimeReq, widen the window                                                                                                                                                                                                                           |
| Datalog records look incomplete              | Only the first record's no-ACK bit is parsed; a multi-record uplink is one array         | Count 11 bytes per record; read the array in FPort 3 rather than a single value                                                                                                                                                                                                                        |
| Interval change or time set has no effect    | Downlink queued outside a Class A window, or SYNCMOD/SYNCTDC not rebooted                | Wait for the next uplink; after `2801` or `290A` send `04FF` to reboot                                                                                                                                                                                                                                 |
| Uplinks stop after SYNCMOD is enabled        | Server does not implement the 1.0.3 DeviceTimeReq and drops the frame                    | Use TTN v3, ChirpStack or LORIOT; §2.6.2 excludes TTN v2                                                                                                                                                                                                                                               |
| Battery falls faster than expected           | HDR disabled, short interval, alarm mode active or cold environment                      | Confirm `AT+HDR=1` (`A101`), restore 20 minutes, lengthen the interval when alarms are on                                                                                                                                                                                                              |
| Alarm never fires                            | WMOD left in mode 0, limits outside the sensor range, or alarm disabled in mode 3        | Re-send the `A5` payload; read it back with `A5 FF` on FPort 8                                                                                                                                                                                                                                         |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                                    |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                                                   |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — `0x34` is the T68DL model byte (shared with the TC01-LB family), bytes 1–2 give the firmware, byte 3 the band, byte 4 the sub-band and bytes 5–6 the battery in millivolts |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                                                  |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                                     |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                                        |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                                               |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                                      |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                                          |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                                     |

### References and validation

This page was written from the Dragino Documentation Center article **T68DL -- LoRaWAN Temperature Sensor** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/t68dl/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino T68DL LoRaWAN temperature sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Findings from comparing the manual with itself, with the published decoder and with the retailer workbook.

First the **temperature divisor**. §2.4.2 gives `0x0AFE` → "0AFEH/10 = 28.14 degree" and `0xFF3F` → "(FF3FH − 65536)/10 = −19.3 degrees" in the same paragraph. `0x0AFE` is 2814, so ÷10 gives 281.4 °C and only ÷100 gives 28.14 °C; `0xFF3F` is −193, so ÷10 gives −19.3 °C and ÷100 gives −1.93 °C. The two worked examples cannot both be right. The §2.6.5 datalog example (`0x0B40 / 100 = 28.8 °C`), §2.7.3 (`0x0992 // 24.50 °C`), the repository decoder and both TTN screenshots use **÷100**; decode at ÷100.

Second, the **mode-3 example**. §2.7.3's AT line is `AT+WMOD=3,60,20,-16,32,1`, but the decode printed under its downlink `A50301003C14FFF0002001` says "Total number of acquisitions = 14" and "TEMPhigh=0020=20(°C)": `0x14` is 20 and `0x0020` is 32, so the prose has taken the two fields in the wrong order. §3.9 also describes the same command as five parameters (calling parameter 3 the sample count and parameters 4–5 the range) and omits the enable flag that the `A5 03` downlink clearly carries. Third, §2.7.3's multi-sample uplink `0BEA 01 0992 0A41 09C4` captions the temperature as **`TEMP=DS18B20`** — the T68DL has a TMP117 and no DS18B20; the payload also begins with the battery voltage `0BEA`.

Fourth, **activation**. §2.2 says the T68DL is in deep sleep by default and that the ACT button switches modes, yet §2.3 step 3 says "Power on T68DL and it will auto join". It will not: it has to be activated. Fifth, **AT commands**. §1.2's feature list advertises "AT Commands to change parameters", while §3.1 states the device cannot be configured by AT commands and that the printed formats are illustrative — and §2.7 and §3 use AT syntax throughout with no note that it is illustrative. Sixth, **bands**: §1.2 lists seven and omits IN865, which §2.4.1 and §7 include as `0x03`.

Seventh, **§3.3's timestamp downlink** reads `0x306007806000`. The value it is said to encode, 1611104352, is `0x60078060`, so the command should be `30 60078060`; the printed string has an extra trailing byte. §2.6.3's `30671F024A` is correct and matches §3.3's own "0x(6007806000)" text.

Eighth, **wording**: §1.1 "T68FL is full compatible" (T68DL); the §3 heading "The DMT01 supports the following configuration method"; §4.1 "None-Rechargable, None-Changeable"; §3.9 promises "internal and external temperature sensor alarms" for a device with one internal sensor; §2.6.5 "fromn Uplink" and "Uplink Internal =5s"; §3.9's decode text ("AT+WMOD = second byte, third byte, fourth and fifth bytes divided by 100…") does not match the byte layout of its own example.

Ninth, **the decoder**: FPort 2 returns a value only `if (bytes.length == 9)`, otherwise the switch falls through with no error; FPort 3 reads `PNACKMD` from `bytes[6]` only — the first record — and never exposes the bit-6 poll flag; FPort 5 names the model only for `0x34`. Tenth, **§4.2's battery table** is quoted at a 15-minute interval, not the 20-minute default, and §1.1's "up to 10 years" carries an asterisk; §2.5's Datacake screenshot shows the fleet breadcrumb "LWL04", another model's name.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino TC01-LB thermocouple converter](dragino-tc01-lb-lb-thermocouple-converter.md) · [Dragino LWL02 water leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino DS20L distance detector](dragino-ds20l-smart-distance-detector.md) · [Dragino PB01/PB05 button](dragino-pb01-lorawan-button.md) · [Dragino LMS01 leaf moisture sensor](dragino-lms01-llms01-leaf-moisture-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
