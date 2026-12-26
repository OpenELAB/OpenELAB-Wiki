---
description: >-
  Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converter guide: TC01 vs TC11
  hardware variants, B/E/J/K/N/R/S/T thermocouple types, 10-byte FPort 2 payload
  decoding, FPort 5 status, FPort 3 datalog,
keywords:
  - Dragino TC01-LB
  - TC01-LB thermocouple converter
  - Dragino TC11-LB
  - TC11-LB K type thermocouple
  - LoRaWAN thermocouple converter
  - TC01-LB payload decoder
  - TC01-LB FPort 2
  - TC01-LB FPort 5
  - TC01-LB FPort 3 datalog
  - TC01-LB AT commands
  - AT+TCTYPE thermocouple type
  - AT+ARTEMP temperature alarm
  - TC01-LB downlink commands
  - TC01-LB battery life
  - RS485-BL v2.1 motherboard
  - TC01-LB temperature inaccurate
---

# Dragino TC01-LB and TC11-LB LoRaWAN Thermocouple Converters: Types, Payload, Alarm and Setup

{% hint style="info" %}
**One radio platform, two probe options.** The **TC01-LB** and **TC11-LB** are LoRaWAN 1.0.3 Class A thermocouple converters that share firmware, payloads and commands: the TC01-LB ends in two bare flying leads (white negative, green positive) for a third-party B/E/J/K/N/R/S/T thermocouple, while the TC11-LB ships with a 2 m K-type probe quoted at −50…200 °C. The main uplink is a **10-byte FPort 2** frame; **FPort 5** returns a 7-byte status (model `0x34`); **FPort 3** returns 11-byte datalog records. Check the motherboard version (§6.1) before trusting a reading, and read the divisor conflict in the review notes.
{% endhint %}

### What Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters is — and what it is not

Dragino's **TC01-LB** and **TC11-LB** are LoRaWAN thermocouple converters: battery-powered LoRaWAN 1.0.3 Class A end nodes that read one thermocouple, linearise it for the selected type and upload the temperature. Dragino positions them for "industrial environment temperature" measurement (§1.1).

The two order codes are one electronics platform with two probe options (§1.4). **TC01-LB** ends in two bare flying leads — white negative, green positive — so a third-party B, E, J, K, N, R, S or T thermocouple can be soldered on; two solder-seal sleeves are supplied. **TC11-LB** ships with a K-type probe on a 2 m lead, quoted from −50 to 200 °C. Neither reads a PT100/PT1000 RTD or an NTC bead, and there is one thermocouple channel only.

Beyond the periodic reading the node adds three features that decide the design. A **temperature alarm** with separate high and low limits (`AT+ARTEMP`) whose TEMPH/TEMPL flags travel inside the normal FPort 2 frame. A **datalog** that stores every sample while the network is down and returns 11-byte records on FPort 3. And **BLE 5.1 configuration** plus wireless OTA firmware update, so the enclosure does not have to be opened. A digital input on the terminal block (GPIO\_EXTI, PA8) can also request an uplink when it changes state.

There is no display, no relay, no second channel and no mains supply. The manual also quotes no accuracy figure, no cold-junction specification and no input range for the TC01-LB, so the pair is best understood as a LoRaWAN thermocouple front end rather than a calibrated reference thermometer — and one whose readings should be checked against the §6.1 motherboard note before deployment.

### Variant, probe and order-code matrix

Two probe options, eight regional builds and eight thermocouple types.

| Item                | Order code or setting                                         | Notes                                                                                                           |
| ------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| TC01-LB, bare leads | `TC01-LB-XX`                                                  | two flying leads (white −, green +); no thermocouple in the box; two solder-seal sleeves supplied (§1.4, §1.10) |
| TC11-LB, K probe    | `TC11-LB-XX`                                                  | K-type thermocouple, −50…200 °C, 2 m lead (§1.4)                                                                |
| Frequency band      | `XX` = AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 | eight suffixes (§7); each band is a separate firmware build                                                     |
| Thermocouple type   | `AT+TCTYPE=0…7` or downlink `0A` + 1 byte                     | 0 B, 1 E, 2 J, 3 K (default), 4 N, 5 R, 6 S, 7 T (§2.3.2, §3.3.3)                                               |
| Alarm limits        | `AT+ARTEMP=min,max` or downlink `0B` + 4 bytes                | high only, low only, or both (§3.3.4)                                                                           |
| Interrupt input     | GPIO\_EXTI (PA8) on the terminal block                        | `AT+INTMOD` or downlink `06` (§3.3.6)                                                                           |

The thermocouple type is a **firmware setting, not auto-detected**. Out of the box the node reports type `3` (K), which suits the TC11-LB probe and any type-K lead wired to a TC01-LB. If you solder a J, T, E, N, R, S or B sensor to a TC01-LB you must set the matching code with `AT+TCTYPE` over BLE or send downlink `0A0n`; otherwise the linearisation and cold-junction compensation will be wrong even though the payload still looks plausible.

Both models report sensor model `0x34` on FPort 5, so a network server or dashboard cannot tell a TC01-LB from a TC11-LB (§2.3.1). Record the variant in the asset name yourself. The §7 order table and §1.4 table list only these two models; §4 and §6.1 also refer to a "TC01-LB/LS" solar variant, but no LS order code, solar panel or battery-protection section exists in this manual.

### Official specifications

| Parameter               | Official figure                                                                                |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| Protocol                | LoRaWAN 1.0.3 Class A, OTAA by default (§1.1, §2.1)                                            |
| Order-code bands        | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§1.2, §7)                              |
| Frequency range         | 862–1020 MHz (§1.3)                                                                            |
| RF output               | +22 dBm constant (§1.3)                                                                        |
| RX sensitivity          | down to −139 dBm (§1.3)                                                                        |
| Thermocouple types      | B, E, J, K (default), N, R, S, T (§2.3.2, §3.3.3)                                              |
| TC11-LB probe           | K type, −50…200 °C, 2 m lead (§1.4)                                                            |
| TC01-LB input           | two open leads for a third-party thermocouple (§1.4)                                           |
| Reported resolution     | 0.1 °C — temperature is sent in tenths on FPort 3 and, per the manual's text, FPort 2 (§2.3.2) |
| Supply                  | built-in battery, 2.5–3.6 V (§1.3)                                                             |
| Battery                 | 8500 mAh Li/SOCl2, ER26500 + SPC1520 pack, un-chargeable (§1.3, §4)                            |
| Self-discharge          | <1 % per year at 25 °C (§1.3)                                                                  |
| Current limits          | 130 mA continuous; 2 A boost for 1 s (§1.3)                                                    |
| Sleep current           | 5 µA at 3.3 V (§1.3)                                                                           |
| Transmit current        | 125 mA at 20 dBm; 82 mA at 14 dBm (§1.3)                                                       |
| Operating temperature   | −40…85 °C (§1.3)                                                                               |
| Default uplink interval | 20 minutes (§2.1)                                                                              |
| Datalog                 | 11-byte records, retrieved on FPort 3 (§2.5.4)                                                 |
| Configuration           | BLE 5.1, UART, LoRaWAN downlink (§1.7, §3.1)                                                   |
| Order code              | `TC01-LB-XX` or `TC11-LB-XX` (§7)                                                              |

The radio figures above are printed by the manual, but the specification table gives no accuracy, no cold-junction compensation method, no measurement range for the TC01-LB converter, no sampling time, no ingress-protection rating and no weight; §8 supplies only package size and packed weight.

### Specifications the manual does not publish

Several numbers an integrator needs are missing. There is no **temperature accuracy** (only a note that the v1.0 firmware reads inaccurately and that v1.2 or later fixes it), no **cold-junction compensation** description or cold-junction error, no **TC01-LB measurement range** — the −50…200 °C limit belongs to the TC11-LB K-type probe, not to the converter — no **input impedance, excitation or sampling time**, and no **resolution in bits**. The 0.1 °C reporting step in the payload is not an accuracy claim.

On the enclosure side there is no **IP rating**, **IK rating** or **humidity range**, no **device dimensions** or **weight** (only the packed carton), no **antenna gain or connector** in the text, and no **EMC or isolation** statement for the thermocouple input. For the **datalog** there is no record capacity, no flash endurance figure, no statement about record order beyond the example, and no description of what happens when flash fills. The **firmware changelog** is a download link rather than text, and v1.3 is named only in §6.1. For **BLE** there is no service UUID or PIN. §3.2 defers to the shared DLWS-005 page for interval, ADR, data rate, transmit power and the `PNACKMD`/`SYNCMOD` commands, so this page cannot print their exact downlink codes. Also missing: a battery-level threshold table, a full LED state table (only the ACT gestures of §1.6) and any mechanical drawing.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook contains three TC01-LB listings and no TC11-LB row. Prices are snapshots, and none of them includes a thermocouple for the TC01-LB.

| Retailer | Listing         | Price                           | Match basis                                      |
| -------- | --------------- | ------------------------------- | ------------------------------------------------ |
| IoT-Shop | `DG-TC01-LB`    | €53.43 incl. VAT                | SKU derived from the listing URL; no band suffix |
| Antratek | `TC01-LB-EU868` | €59.44 incl. / €49.95 excl. VAT | product page; normalised SKU                     |
| EXP-Tech | `TC01-LB-EU868` | €46.80 excl. VAT                | product page; normalised SKU                     |

The two ex-VAT figures differ by about 6 %, and the IoT-Shop line cannot be compared directly because it carries no ex-VAT price and no band suffix. All three are EU868 references. Nothing in the workbook confirms that a thermocouple, battery or antenna is bundled beyond what §8 lists, and a TC11-LB has to be quoted separately because no retailer row covers it.

### The official illustrations: what each figure shows

![Dragino TC01-LB LoRaWAN thermocouple converter](https://wiki.dragino.com/assets/images/TC01-LB-0ee2b3ea7012026455e7188635304a44.png)

_The TC01-LB: a LoRaWAN 1.0.3 Class A thermocouple converter with an 8500 mAh Li/SOCl2 pack and a two-lead flying input. Source: Dragino TC01-LB §1.1._

![TC01-LB with two open wires](https://wiki.dragino.com/assets/images/11-368fa7c6545d1d538ccc99e34619be07.png)

_TC01-LB in its bare-lead form: the two wires are labelled white negative and green positive and end in crimp ferrules for a third-party thermocouple. Source: Dragino TC01-LB §1.4._

![TC11-LB with K-type probe](https://wiki.dragino.com/assets/images/12-05f610d5b52539aa9689b5f54a184901.png)

_TC11-LB: the same converter with a K-type thermocouple on a 2 m green lead, quoted from −50 to 200 °C. Source: Dragino TC01-LB §1.4._

![TC01-LB board pin definitions (RS485-BL v2.1)](https://wiki.dragino.com/assets/images/image-20250218135322-1-b0060c08ff10ccaae1d366f7517e39c8.jpeg)

_The RS485-BL v2.1 board pinout: the screw terminal lists VBAT\_OUT, +5V, A, B, BOARD\_RX, BOARD\_TX, GPIO\_EXTI, SCL, SDA, ONE\_WIRE and GND, with UART and SWD headers on the right. Source: Dragino TC01-LB §1.8._

![Solder-seal sleeve instructions](https://wiki.dragino.com/assets/images/image-20240310210434-1-dcdee7552f341bb1fec23de0be0fef59.png)

_Wiring a thermocouple to the TC01-LB leads: strip, insert into the solder-seal sleeve, centre the joint and heat — the sleeve is the strain relief and the seal. Source: Dragino TC01-LB §1.10._

![Registration key label with DevEUI, AppEUI and AppKey](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_The registration-key label: DevEUI, AppEUI, AppKey, serial number and QR code. Photograph it before the enclosure is mounted. Source: Dragino TC01-LB §2.2._

![FPort 5 device status decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20240226144941-3-a2955f2d415957b03f60e272a2555a57.png)

_The FPort 5 status frame decoded in TTN: payload 34 01 00 01 FF 0C C0 gives firmware 1.0.0, EU868, sub-band NULL and 3.264 V — and sensor model TC11-LB for the shared 0x34 byte. Source: Dragino TC01-LB §2.3.1._

![FPort 2 sensor data decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20240226145757-4-89cd8045e299dd458c6362bd42b83fdc.png)

_The FPort 2 measurement frame in TTN: battery 3.276 V, type 3, temperature, interrupt and alarm flags and a data timestamp. The screenshot divides the temperature by 100, not 10. Source: Dragino TC01-LB §2.3.2._

![FPort 3 datalog flag byte definition](https://wiki.dragino.com/assets/images/image-20230524114302-1-ec6241bbaa1fc90777efb46c8db14b7f.png)

_The datalog flag byte: bit 7 no-ACK message, bit 6 poll message flag, bits 5:2 reserved, bit 1 PA8 level, bit 0 alarm flag. Source: Dragino TC01-LB §2.5.4._

![FPort 3 datalog records decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20240620150506-1-b65de76286c58d426a8c88e690dfbe9a.png)

_A poll reply in TTN: the decoder prints each 11-byte record as \[type, temperature, PA8 level, alarm flag, timestamp], here 35.3 °C, 31.5 °C and 22.7 °C. Source: Dragino TC01-LB §2.5.4._

![Temperature alarm work flow](https://wiki.dragino.com/assets/images/1753927620434-255-d04322acd445326ae1c8b560d254e3a2.png)

_The alarm flow chart: after each uplink the node sleeps until the TDC timeout, measures the thermocouple every minute, and sends an alarm packet when the value crosses the threshold and the AT+ATDC interval has elapsed. Source: Dragino TC01-LB §2.6._

![Original LSN50 v3.3 motherboard](https://wiki.dragino.com/assets/images/image-20230610163213-1-38ebb3d1857aa8fc6072de625cfa4edd.png)

_The earlier motherboard Dragino used before 13 November 2024: the LSN50 v3.3 layout with its own terminal pin names (VDD, PA4, PC13, PB9, PB8, PA8, PB15). Source: Dragino TC01-LB §6.1._

![Thermocouple module wired to the RS485-BL v2.1 motherboard](https://wiki.dragino.com/assets/images/1772524710484-483-6a52772c9ad579f600cd06c1f6a9df26.jpg)

_The current wiring: thermocouple acquisition module to RS485-BL v2.1 — red 5 V, yellow BOARD\_RX, brown BOARD\_TX, black GND, blue unconnected — as §6.1 requires for the fix. Source: Dragino TC01-LB §6.1._

### Package contents, packing and the ACT button

§8 lists one line: **TC01-LB or TC11-LB LoRaWAN Thermocouple Converter × 1**. Packed size and weight are given per variant:

| Variant | Package size      | Weight per piece |
| ------- | ----------------- | ---------------- |
| TC01-LB | 145 × 105 × 50 mm | 260 g            |
| TC11-LB | 145 × 105 × 50 mm | 300 g            |

The TC01-LB box does **not** contain a thermocouple: §1.10 is explicit that the unit "only have two wires and doesn't have any Thermocouple" and that the user must solder one to the leads, with two solder-seal sleeves supplied for the joint. The TC11-LB carries its K-type probe on a 2 m lead. The 8500 mAh ER26500 + SPC1520 pack is factory-fitted; no USB adapter, mounting bracket or antenna is listed.

**ACT button** (§1.6): a press of **1–3 s** sends an uplink and wakes BLE (blue LED blinks once); **more than 3 s** activates the device (green LED fast-blinks five times, 3 s of OTA mode, then join, green solid for 5 s on success); **five presses** deactivate it (red LED solid for 5 s) and return it to deep sleep. BLE stays up for 60 s after activation or power-up (§1.7).

### Uplink payload: bytes, sentinels and worked decodes

All multi-byte integers are big-endian. Check **FPort and length** before decoding: FPort 2 is one 10-byte measurement, FPort 5 a 7-byte status reply and FPort 3 a chain of 11-byte records (§2.3, §2.5.4).

**FPort 5 — device status, 7 bytes** (§2.3.1; requested with downlink `0x26 01`):

| Byte | Field            | Encoding                                                                                                                                                                              |
| ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x34` = TC01/TC11-LB                                                                                                                                                                 |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4    | Sub-band         | `0x00`–`0x08` for AU915/US915; `0x0B`–`0x0C` for CN470; `0x00` otherwise (`0xFF` prints as NULL)                                                                                      |
| 5–6  | Battery          | millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                    |

The manual's TTN screenshot shows `34 01 00 01 FF 0C C0` → firmware 1.0.0, EU868, sub-band NULL, battery 3.264 V. Note the model byte is the same for both variants.

**FPort 2 — sensor data, 10 bytes** (§2.3.2):

| Byte | Field             | Encoding                                                                            |
| ---- | ----------------- | ----------------------------------------------------------------------------------- |
| 0–1  | Battery           | millivolts; `0x0B45` = 2885 mV                                                      |
| 2    | Thermocouple type | `0x00` B, `0x01` E, `0x02` J, `0x03` K, `0x04` N, `0x05` R, `0x06` S, `0x07` T      |
| 3–4  | Temperature       | signed tenths of °C; `0x0105` = 26.1 °C, `0xFF3F` = (65343 − 65536) / 10 = −19.3 °C |
| 5    | Flags             | bit 0 interrupt uplink, bit 1 PA8 level, bit 2 TEMPH, bit 3 TEMPL                   |
| 6–9  | Unix timestamp    | `0x67CF92A7` = 1741656743                                                           |

Worked frame: `0B45 03 0105 00 67CF92A7` → battery 2885 mV, type K, 26.1 °C, normal scheduled uplink with PA8 low and no alarm flag, timestamp 11 March 2025 01:32:23 UTC. Flags are per-bit: `0x01` = the packet was generated by the interrupt input, `0x02` = PA8 is high, `0x04` = temperature is above the high limit (TEMPH), `0x08` = below the low limit (TEMPL). The decoder prints them as separate booleans (`Interrupt_flag`, `Interrupt_level`, `TEMPH_flag`, `TEMPL_flag`).

**FPort 3 — datalog retrieval, n × 11 bytes** (§2.5.4). Each record is fixed length:

| Offset | Field             | Encoding                                                                                    |
| ------ | ----------------- | ------------------------------------------------------------------------------------------- |
| 0–2    | ignored           | printed `FF FF FF` in every example                                                         |
| 3      | Thermocouple type | same codes as FPort 2; `0x03` = K                                                           |
| 4–5    | Temperature       | signed tenths of °C                                                                         |
| 6      | Flags             | bit 7 no-ACK record, bit 6 poll reply, bits 5:2 reserved, bit 1 PA8 level, bit 0 alarm flag |
| 7–10   | Unix timestamp    | seconds since 1970-01-01                                                                    |

Worked record: `FF FF FF 03 01 61 40 66 72 81 76` → type K, `0x0161` = 35.3 °C, flags `0x40` = a poll reply, timestamp `0x66728176` = 1718780278 = 19 June 2024 06:57:58 UTC. The manual's complete example is thirteen such records covering 1718780278 to 1718782343 (06:57:58 → 07:32:23 UTC).

Retrieve records with downlink `31` + 4-byte start time + 4-byte stop time + `05` — the documented example is `31667281766672898705`. If nothing was stored in the window the node uploads **11 zero bytes**. Record count per uplink depends on the data rate: DR0 → 1 record (11 B), DR1 → 4 records (44 B of a 53-byte limit), DR2 → 11 records, DR3 → 22 records. The manual does not explain the trailing `05`.

### Configuration: AT commands and downlinks

The TC01/TC11-LB is configured by **BLE** (recommended), by **UART**, or by **LoRaWAN downlinks** (§3.1). Interval, join, ADR, data-rate and transmit-power commands are the shared Dragino DLWS-005 set (§3.2).

| Task                  | AT command                | Downlink                                                         |
| --------------------- | ------------------------- | ---------------------------------------------------------------- |
| Uplink interval       | `AT+TDC=60000` (ms)       | `01` + 3 bytes of seconds (`0100001E` = 30 s, `0100003C` = 60 s) |
| Read device status    | —                         | `2601` → reply on FPort 5                                        |
| Thermocouple type     | `AT+TCTYPE=3` (0–7)       | `0A` + 1 byte (`0A03` = K)                                       |
| Alarm range           | `AT+ARTEMP=-50,200`       | `0B` + 2-byte low + 2-byte high (`0B FFCE 00C8` = −50…200)       |
| Alarm interval        | `AT+ATDC=30` (minutes)    | `0C` + 2 bytes (`0C 1E` = 30 min)                                |
| Interrupt mode on PA8 | `AT+INTMOD=2`             | `06` + 3 bytes (`06000000` off, `06000003` rising edge)          |
| Set the clock         | `AT+TIMESTAMP=1611889405` | `30` + 4 bytes (`30 60137AFD` → 29 Jan 2021 03:03:25)            |
| Poll the datalog      | —                         | `31` + start + stop + `05`                                       |

**Interval.** `AT+TDC` takes milliseconds; the downlink takes seconds. `AT+TDC=?` replies `30000 OK`, which is the stack's example value, while §2.1 states the default uplink interval is 20 minutes — set the interval you want explicitly rather than assuming the reply is the factory setting.

**Thermocouple type.** `AT+TCTYPE=0…7` selects B, E, J, K (default), N, R, S or T; `AT+TCTYPE=?` returns `3 (default) OK`. The downlink is one byte: `0A00` = B, `0A03` = K. Change the type before comparing readings; a type mismatch shifts the result by tens of degrees.

**Alarm limits.** `AT+ARTEMP=<min>,<max>`: `min=0` and `max≠0` alarms above max only; `min≠0` and `max=0` alarms below min only; both non-zero alarms on either side. The documented example is `AT+ARTEMP=-50,200` (the line below it in the manual mistakenly says `AT+SHTEMP`). Downlink `0B` carries two-byte signed limits, low first: `0B FFCE 00C8` = −50 and 200; `0B 0001 003C` = 1 and 60. `AT+ATDC` then sets the minimum number of minutes between two alarm packets (`AT+ATDC=30`, downlink `0C 1E`).

**Interrupt input.** `AT+INTMOD` sets the behaviour of PA8, brought out as `GPIO_EXTI` on the terminal block. Mode `0` disables the interrupt and uses the pin as a plain digital input; the example downlink `06000003` selects rising-edge trigger. The AT table in §3.3.6 collapses four mode descriptions into a single row, so confirm the mode number in the reply before relying on an edge setting.

**Datalog prerequisites.** The manual requires `SYNCMOD=1` (default) and `PNACKMD=1`. After each join the node asks the server for the time with a `DeviceTimeReq` MAC command; `AT+SYNCTDC` sets how often it asks (default 10 days). A server that does not implement LoRaWAN 1.0.3 MAC commands drops that uplink — §2.5.2 explicitly excludes TTN v2 and names TTN v3, ChirpStack and LORIOT as supported.

### Downloads and technical documents

| Resource                          | Link                                                                                           |
| --------------------------------- | ---------------------------------------------------------------------------------------------- |
| TC01-LB documentation article     | https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/tc01-lb/           |
| Decoder repository                | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                 |
| TC01/TC11 firmware and changelog  | https://www.dropbox.com/scl/fo/m2u45ojhxj2kr286m8k42/h?rlkey=qz0jurgao6kl565rsx8k20f9v\&dl=0   |
| AT command and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/              |
| OTA firmware update guide         | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                |
| Battery life calculation          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                   |
| Dragino support                   | support@dragino.cc (TC01 manual §9); also support@dragino.com, Monday–Friday 09:00–18:00 GMT+8 |

§5 lists the two update routes — LoRaWAN OTA (recommended) and UART — and says the firmware may be changed to a different frequency band, to add features or to fix bugs. §6.1 makes firmware **v1.3** part of the fix for the temperature and battery-drain complaint described in the FAQ.

### Frequently asked questions

**Should I order TC01-LB or TC11-LB?** Order **TC11-LB** if a K-type thermocouple on a 2 m lead, rated −50…200 °C, is enough and you want a sealed probe out of the box. Order **TC01-LB** if you already have a thermocouple of another type or need a longer or custom probe; you then solder it to the two flying leads (white −, green +) and set the matching type code. Neither variant includes a thermocouple with the TC01-LB.

**The temperature reads ten times too high. Why?** There is a real conflict in the source material. §2.3.2's worked examples divide the raw temperature by 10 (`0x0105` → 26.1 °C; `0xFF3F` → −19.3 °C), the §2.5.4 datalog example also divides by 10 (`0x0161` → 35.3 °C) and the repository decoder divides by 10 — but the §2.3.2 TTN screenshot shows payload `0C D2 03 08 6C 02 65 DC 35 CC` decoded as **21.56 °C**, which is 2156 ÷ 100. Put the node in a known-temperature bath or beside a reference thermometer, read the raw hex, and pick the divisor that matches before you publish a dashboard.

**Why is the temperature wrong and the battery draining quickly?** §6.1 describes a production change: after **13 November 2024** the motherboard moved from **LSN50 v3.3** to **RS485-BL v2.1**, and firmware **v1.3** was released to match the new board and fix excessive power consumption. Dragino's recommendation is to replace an LSN50 v3.3 board with the RS485-BL v2.1 board **and** update to v1.3 firmware at the same time. The §1.8 pin photograph shows the new board, marked RS485-BL v2.1, with its own pin names.

**How do I change the thermocouple type in the field?** Send downlink `0A0n` (`0A03` for type K, `0A02` for J). Over BLE, use `AT+TCTYPE=n`. Confirm with `AT+TCTYPE=?`, which answers `3 (default) OK` for type K.

**How do I retrieve readings recorded during a gateway outage?** Enable the datalog (`SYNCMOD=1`, `PNACKMD=1`), then send downlink `31` + start time + stop time + `05`. Records arrive on **FPort 3** in 11-byte entries; a single uplink carries 1, 4, 11 or 22 records depending on the data rate. An empty window returns 11 zero bytes.

**What is GPIO\_EXTI (PA8) for?** It is a digital interrupt input. `AT+INTMOD` chooses the trigger (`06000003` = rising edge). When it fires, the next FPort 2 frame carries the interrupt flag (bit 0) and the pin level (bit 1); the datalog entry records the same information in bit 0 (alarm flag) and bit 1 (PA8 level).

### Step-by-step: register and commission on a LoRaWAN network server

Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters is a LoRaWAN 1.0.3 Class A thermocouple converter whose main uplink is a 10-byte FPort 2 frame — battery, thermocouple type, temperature, alarm and interrupt flags and a Unix timestamp — with a 7-byte device-status frame on FPort 5 and 11-byte datalog records on FPort 3. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `dragino-tc01`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The TC01/TC11-LB joins by OTAA and runs Class A. Register it as LoRaWAN 1.0.3 with the DevEUI, AppEUI and AppKey from the registration-key label, set the thermocouple type to match the sensor, then press the button for about 5 s: the green LED fast-blinks five times, the node spends 3 s in OTA mode, joins, and lights green solid for 5 s on success. The main measurement port is **FPort 2**, the status reply is **FPort 5** and datalog retrieval is **FPort 3**.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Port and length must be checked together: **FPort 2** is a single 10-byte measurement, **FPort 5** is the 7-byte status reply to downlink `2601`, and **FPort 3** is a chain of 11-byte datalog records whose count depends on the data rate. The published decoder returns `undefined` — shown as "Unsupported fPort" — for any FPort 2 frame that is not exactly 10 bytes. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default (§2.1) — changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of **seconds** (`0100001E` = 30 s, `0100003C` = 60 s); §3.3.1's `AT+TDC=?` reply of 30000 ms is the shared DLWS-005 example, not this product's factory setting. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The manual gives only three electrical anchors: **5 µA** sleep at 3.3 V, **125 mA** transmitting at 20 dBm (**82 mA** at 14 dBm) and an **8500 mAh** Li/SOCl2 pack with **<1 % a year** self-discharge at 25 °C (§1.3). There is no battery-life example on the TC01-LB page, so the arithmetic below is an explicit sketch with stated assumptions, not a Dragino specification.

At the default 20-minute interval there are **72 uplinks a day**. Suppose one 10-byte FPort 2 uplink plus its receive windows costs 0.2 s of active radio at 125 mA: `0.2 × 125 = 25 mAs = 0.0069 mAh` per uplink, so `0.0069 × 72 = 0.50 mAh` a day, or **0.18 Ah a year**. Sleep at 5 µA adds `0.005 × 8760 = 43.8 mAh` a year. Self-discharge at the quoted <1 % of 8500 mAh adds up to **85 mAh a year**. The total, `180 + 44 + 85 = 309 mAh`, is about **3.6 % of nameplate a year** — consistent with "up to several years" (§1.1) while the interval stays at 20 minutes and nothing else draws current.

Two caveats dominate that number. First, the alarm feature adds uplinks: the §2.6 flow chart shows the node measuring the thermocouple every minute and sending an alarm packet when the value leaves the threshold, limited only by `AT+ATDC`. Second, the **130 mA maximum continuous current** is the real ceiling: the 2 A / 1 s boost belongs to short transmit pulses, so the 8500 mAh nameplate is not an energy budget for an external load on `VBAT_OUT` or `+5V`. Shortening `AT+TDC` to 5 minutes multiplies the radio term by four and still leaves self-discharge as the largest single item.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes **5 µA** sleep at 3.3 V, **125 mA** transmitting at 20 dBm (**82 mA** at 14 dBm), an **8500 mAh** Li/SOCl2 ER26500 + SPC1520 pack, a **130 mA** maximum continuous current, a **2 A / 1 s** boost limit and self-discharge **<1 % a year at 25 °C** (§1.3, §4). It says only "up to several years" (§1.1) and publishes no worked calculation, so the arithmetic below is an explicit sketch, not a Dragino specification. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A thermocouple is a millivolt source: treat the two flying leads as a signal pair, keep the solder joints dry and strain-relieved, and route the probe cable away from mains, contactors and VFD leads. The manual quotes **+22 dBm** constant output, **−139 dBm** sensitivity and a **862–1020 MHz** range (§1.3), which is where the link budget below comes from; it publishes no antenna gain, connector type or ingress rating. The §1.8 photograph of the RS485-BL v2.1 board shows an SMA bulkhead on the enclosure and a u.FL socket on the radio module, plus extra terminals (`+5V`, `A`, `B`, `SCL`, `SDA`, `ONE_WIRE`) that this manual never describes — leave them unconnected.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The TC01/TC11-LB is powered by an **ER26500 + SPC1520** pack: a bobbin-type Li/SOCl2 C-size cell matched with a pulse-assist element to meet the 2 A / 1 s boost limit (§1.3, §4). §4 links to Dragino's battery-information page for the pack details and replacement procedure, and describes no charging path — the 2.5–3.6 V supply range is the cell's own voltage window, not a charger input.

There is no barrel jack and no solar input on this model. The terminal block in the §1.8 photograph exposes `VBAT_OUT`, `+5V`, `A`, `B`, `BOARD_RX`, `BOARD_TX`, `GPIO_EXTI`, `SCL`, `SDA`, `ONE_WIRE` and `GND`, and the board is marked **RS485-BL v2.1**; only `GPIO_EXTI` is described for the product (§2.3.2, §3.3.6). §1.8 prints the photograph without a pin table, so treat the other terminals as factory test and module-interconnect points and treat any wiring beyond the two thermocouple leads as undocumented.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The 8500 mAh **Li/SOCl2** cell is **un-chargeable** (§1.3): never connect a charger or solar panel to any terminal. Li/SOCl2 cells passivate in long storage and dislike soldering heat, so replace the pack only through the documented battery procedure, keep the enclosure inside −40…85 °C, and dispose of the cell through a battery-collection scheme. Stay within the 130 mA continuous and 2 A / 1 s boost limits.

### Deployment scenarios

#### Kiln or flue monitoring with a type-K probe on TC01-LB

Bolt a type-K probe into the duct, keep the lead away from the burner cabling, and solder it to the TC01-LB's white (−) and green (+) leads inside one of the supplied solder-seal sleeves. Leave the type at the default `3` (K), set `AT+TDC` to the interval your duty cycle allows (for example `AT+TDC=300000` for 5 minutes), and set `AT+ARTEMP=0,300` to alarm only above 300 °C. **Verify**: the FPort 2 frame is 10 bytes, the type byte is `03`, and the temperature tracks a reference thermocouple at the same depth.

#### Cold-room or pasteuriser probe with TC11-LB

The TC11-LB's sealed K-type probe suits a cold room, a chiller sump or a pasteuriser jacket where the −50…200 °C range is enough. Set an alarm window with `AT+ARTEMP=-5,8` and a minimum alarm spacing of 30 minutes (`AT+ATDC=30`, downlink `0C1E`), then leave `AT+INTMOD` at its default. **Verify**: the TEMPH or TEMPL bit appears in FPort 2 only after the reading leaves the window, and the next alarm uplink is at least 30 minutes later.

#### Retrofitting an existing type-J thermocouple by downlink

A plant with existing type-J leads can use a TC01-LB without touching the enclosure: send downlink `0A02` (or `AT+TCTYPE=2` over BLE) before logging starts. **Verify**: the type byte in FPort 2 changes to `02`, and readings now agree with the plant's own indicator. Remember that the alarm limits and the datalog type field both follow the selected type.

#### Datalog backfill after a weekend outage

With `SYNCMOD=1` and `PNACKMD=1`, the node keeps sampling and marks records it could not deliver as no-ACK. When the gateway returns, a poll (`31` + start + stop + `05`) returns FPort 3 records at 11 bytes each — up to 22 per uplink at DR3. **Verify**: the FPort 3 flag byte shows bit 6 set on poll replies and bit 7 set on records that originally went unacknowledged, and the timestamps (Unix seconds) fall inside the requested window.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                                   | Fix                                                                                                                                                                                                                                                        |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No join and no gateway traffic               | Wrong band firmware, keys mistyped, or the node still in deep sleep                            | Check the `TC01-LB-XX`/`TC11-LB-XX` suffix against the gateway plan; press the button >3 s and watch for five green flashes                                                                                                                                |
| Temperature about 10× or 100× off            | Thermocouple type not set, or the ÷10 vs ÷100 conflict described in the review notes           | Set `AT+TCTYPE` to match the real sensor; read the raw hex and compare against a reference thermometer before choosing the divisor                                                                                                                         |
| Reading wanders or reads very high           | Open thermocouple, wrong polarity (white is −, green is +), or a dry solder joint              | Re-make the joint in a solder-seal sleeve, check polarity, and confirm the type byte in FPort 2                                                                                                                                                            |
| Temperature wrong and battery drains fast    | Motherboard is the older LSN50 v3.3, or firmware older than v1.3 (§6.1)                        | Replace the board with RS485-BL v2.1 and update to firmware v1.3 together                                                                                                                                                                                  |
| FPort 2 payload shows "Unsupported fPort"    | Frame length is not exactly 10 bytes, or the wrong decoder is attached                         | Confirm the payload is 10 bytes and the port is 2; use the TC01-LB decoder from the Dragino repository                                                                                                                                                     |
| FPort 5 status has no sensor model           | Model byte is not `0x34`, or the decoder returned `undefined`                                  | Check the payload starts with `34`; the decoder only labels `0x34` and does so as "TC01-LB" even on a TC11-LB                                                                                                                                              |
| Alarm flag never sets                        | Limits set to `0,0`, wrong type, or the value never crosses the threshold                      | Set `AT+ARTEMP=min,max` with at least one non-zero bound; watch TEMPH/TEMPL bits in FPort 2                                                                                                                                                                |
| Datalog poll returns 11 zero bytes           | Nothing stored in the time window, or datalog not enabled                                      | Enable `SYNCMOD=1` and `PNACKMD=1`; widen the start/stop window; check the node has joined and received a time sync                                                                                                                                        |
| Uplinks disappear after joining              | Server does not support LoRaWAN 1.0.3 MAC commands and drops the DeviceTimeReq uplink (§2.5.2) | Use TTN v3, ChirpStack or LORIOT; TTN v2 discards the packet                                                                                                                                                                                               |
| No LED response to the button                | The manual's solar-panel FAQ (§6.2) does not apply to this model                               | Confirm the battery voltage on FPort 5; if the pack is exhausted, follow the battery-info page for replacement                                                                                                                                             |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                  | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                        |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                       | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                       |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode              | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — byte 0 is `0x34` for both TC01-LB and TC11-LB, bytes 1–2 the firmware, byte 3 the band and bytes 5–6 the battery in millivolts |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode          | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                      |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell       | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                         |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload                     | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                            |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing                   | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                   |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults                    | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                          |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                    | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                              |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough              | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                         |

### References and validation

This page was written from the Dragino Documentation Center article **TC01-LB (Thermocouple Converter)** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/tc01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino TC01-LB and TC11-LB LoRaWAN thermocouple converters was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Findings from comparing the manual with the published decoder and with itself. First the **temperature divisor**: §2.3.2's worked examples divide by 10 (`0x0105` → 26.1 °C, `0xFF3F` → −19.3 °C), the §2.5.4 datalog example divides by 10 (`0x0161` → 35.3 °C) and the repository decoder divides by 10, yet the §2.3.2 TTN screenshot shows `0C D2 03 08 6C 02 65 DC 35 CC` decoded as **21.56 °C** — which is `0x086C` (2156) ÷ 100, not the 215.6 °C that ÷10 would give. Confirm the divisor on a real unit.

Second, the decoder's FPort 5 branch hard-codes `sensor = "TC01-LB"` for model `0x34`, while the manual's own TTN screenshot of the same model byte displays **TC11-LB**; and the variable is never assigned for any other model byte, so `SENSOR_MODEL` comes back `undefined`. Its band table adds `0x0F` = AS923\_4, which the manual's list (ending at `0x0E` MA869) does not contain. Third, FPort 2 only returns a value `if (bytes.length == 10)`; any other length falls through to `undefined`, which the wrapper reports as "Unsupported fPort: 2" even though the port is supported. Fourth, the FPort 3 parser reports only the PA8 level (bit 1) and bit 0, never decodes the TEMPH/TEMPL bits, and reads `PNACKMD` from the first record's byte 6 alone.

Fifth, naming: §3.3.4's command is `AT+ARTEMP=min,max` but its own example and both downlink comments say `AT+SHTEMP`; §3.3.3's response text reads "8030=B Type" where the table and §2.5.4 use 8033; §3.3.6's AT+INTMOD table collapses four mode descriptions into one row. Sixth, §2.5.4's prose gives the first record's flag byte as `0x42` ("PA8 is high level") while the payload printed directly above it carries `0x40` in all thirteen records. Seventh, the DR table gives byte limits only for DR0 and DR1 (11 B, 53 B) and entry counts only for DR2 and DR3 (11 and 22 records, i.e. 121 B and 242 B). Finally, §4 and §6.1 refer to a "TC01-LB/LS" solar variant and §6.2 answers a solar-panel LED question for a product this manual does not document.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino T68DL temperature sensor](dragino-t68dl-temperature-sensor.md) · [Dragino LCC01 load cell converter](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino LMS01 leaf moisture sensor](dragino-lms01-llms01-leaf-moisture-sensor.md) · [Dragino DS20L distance detector](dragino-ds20l-smart-distance-detector.md) · [Dragino AIS01-LB AI camera node](dragino-ais01-lb-ai-image-recognition-node.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
