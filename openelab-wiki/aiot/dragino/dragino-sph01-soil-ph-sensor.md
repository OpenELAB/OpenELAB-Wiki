---
description: >-
  Dragino SPH01-LB/LS LoRaWAN soil pH sensor guide: FPort 2 payload decoding, pH
  and soil temperature fields, optional DS18B20 input, pH calibration with 0x13
  and 0x14, FPort 3 datalog polling, AT comma
keywords:
  - Dragino SPH01
  - SPH01-LB
  - SPH01-LS
  - SPH01 soil pH sensor
  - LoRaWAN soil pH sensor
  - SPH01 payload decoder
  - SPH01 AT commands
  - SPH01 calibration
  - soil pH and temperature
  - pH sensor LoRaWAN
  - SPH01 datalog
  - DS18B20 soil temperature
  - Dragino agriculture sensor
  - SPH01 FPort 3
  - soil acidity monitoring
---

# Dragino SPH01-LB/LS LoRaWAN Soil pH Sensor: FPort 2 Payload, pH Calibration and Datalog

{% hint style="info" %}
**Exact model naming.** This page covers the **Dragino SPH01-LB and SPH01-LS LoRaWAN soil pH sensor**, published as one manual: _SPH01-LB/LS_. Order codes are `SPH01-LB-XX` (8500 mAh Li-SOCl₂ battery) and `SPH01-LS-XX` (solar panel plus 3000 mAh Li-ion cell), where `XX` is the band: `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865` or `CN470`. The probe is part of the unit — **IP66 enclosure, IP68 probe, 3.5 m cable** — and measures **soil pH with temperature compensation plus soil temperature**. Not this family: the cellular **SPH01-NB** (NB-IoT, a separate NB-IoT article), the **LSPH01** soil sensor, and the moisture/EC probes of the **SE01 / LSE01 / SE02** line.
{% endhint %}

### What the SPH01-LB/LS is — and what it is not

The SPH01-LB/LS is Dragino's **LoRaWAN 1.0.3 Class A soil pH and soil temperature sensor**. Its probe couples a **solid AgCl reference electrode** with a **pure-metal pH-sensitive electrode**; the pH reading is **temperature-compensated between 0 and 50 °C** using the soil-temperature channel that travels in the same frame. Every reading leaves the node as an **11-byte uplink on FPort 2** — battery, an optional DS18B20 temperature, soil pH, soil temperature, a digital-interrupt flag, a reserve byte and a message-type byte. OTAA keys are pre-loaded, the default uplink interval is **20 minutes**, and the node is configured over **BLE 5.1**, a UART AT console or LoRaWAN downlinks, with wireless OTA firmware updates. A datalog keeps samples while the network is down, and pH can be calibrated in the field against 4.00, 6.86 and 9.18 buffers. The LB version runs on an **8500 mAh Li-SOCl₂** pack; the LS version is **solar panel plus 3000 mAh Li-ion**; Dragino sizes both for "long term use up to 5 years".

The number that decides whether it fits is accuracy: **±2 % under 0–50 °C**, with the manual warning that accuracy is poor below 0 °C "due to frozen" soil. That is a screening-grade agricultural measurement — suitable for acidity trends, liming decisions and irrigation scheduling — not a laboratory potentiometric pH determination, and the manual publishes no certification, no buffer traceability and no calibration interval. Treat the reading as an index that must be compared against a reference method before it is used for anything contractual.

It is **not** a moisture or EC probe (the SE01 family measures volumetric water content and conductivity), not the NB-IoT SPH01-NB, not a water-quality pH controller, and it has no relay, no display and no analogue output. The probe is fragile: the manual devotes two paragraphs to not hitting the glass and reference electrode.

### Variant and order-code matrix

| Order code    | Power                                                        | Radio                                                           | Notes                                                                      |
| ------------- | ------------------------------------------------------------ | --------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `SPH01-LB-XX` | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520 pack), non-rechargeable | LoRaWAN 1.0.3 Class A                                           | Wall-mount enclosure; §1.9.1 drawing scales to 127.8 × 55.6 × 47 mm        |
| `SPH01-LS-XX` | Solar panel + 3000 mAh Li-ion, rechargeable                  | LoRaWAN 1.0.3 Class A                                           | Solar housing; §1.9.2 drawing scales to 189 × 102 × 40 mm; needs light     |
| `XX` band     | —                                                            | `AS923` `AU915` `EU433` `EU868` `KR920` `US915` `IN865` `CN470` | Each band uses a different firmware image (§2.8)                           |
| `SPH01-NB`    | NB-IoT, cellular                                             | —                                                               | A different product on a different wiki article; it has no LoRaWAN payload |

One probe, one box: §8 lists the package as "SPH01-LB or SPH01-LS LoRaWAN Soil Ph Sensor × 1", and the probe is wired to the enclosure on its **3.5 m cable** — there is no probe-only order code and no separate probe option list in the manual. The measurement chain is therefore fixed: you lengthen the cable only by re-terminating it, and the probe's IP68 rating, not the enclosure's IP66, is what lets the sensing end live in wet soil.

### Official specifications

| Parameter                        | Official value from the reviewed Dragino manual                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN                          | 1.0.3, Class A, OTAA; default uplink interval 20 minutes                                                                     |
| Regional bands                   | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2); the status decoder adds KZ865, RU864, AS923-1 to -3 and MA869 |
| Frequency range and output       | 862–1020 MHz; max +22 dBm constant RF output; RX sensitivity down to −139 dBm                                                |
| Soil pH                          | Range **3–10 pH** (§1.3; §2.3.3 prints 0–14), resolution **0.01 pH**, accuracy **±2 %** under 0–50 °C                        |
| Temperature compensation         | 0–50 °C                                                                                                                      |
| Soil temperature                 | −40 to 85 °C, resolution 0.1 °C, ±0.5 °C (−10 to 40 °C), ±0.8 °C elsewhere                                                   |
| Probe construction               | Solid AgCl reference electrode and pure-metal pH-sensitive electrode; **IP68**; 3.5 m cable                                  |
| Enclosure                        | **IP66** waterproof enclosure (§1.2)                                                                                         |
| Optional input                   | External DS18B20 on the +3.3 V, 1-wire and GND pins; interrupt input on PA8                                                  |
| Supply and operating temperature | Built-in battery, 2.5–3.6 V; −40 to +85 °C                                                                                   |
| Battery (LB)                     | 8500 mAh Li-SOCl₂, non-rechargeable; self-discharge <1 %/year at 25 °C; 130 mA max continuous, 2 A boost for 1 s             |
| Battery (LS)                     | Solar panel plus 3000 mAh rechargeable Li-ion battery                                                                        |
| Power consumption                | Sleep 5 µA at 3.3 V; TX 125 mA at 20 dBm, 82 mA at 14 dBm                                                                    |
| Configuration                    | BLE v5.1, AT commands over UART, LoRaWAN downlinks; wireless OTA update                                                      |
| Packing data                     | §8 prints device size, weight, package size and package weight with no values filled in                                      |

### Specifications the manual does not publish

| Item                                | Status in the reviewed Dragino documentation                                                                         |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Device dimensions and weight        | §8 has the labels but no values; the only numbers are the §1.9 outline drawings reproduced below                     |
| Stated battery life                 | §1.1 says "designed for long term use up to 5 years"; no uplink count, curve or test condition is given              |
| Calibration interval and drift      | No revisit period, no drift rate, no certificate; only the ±2 % accuracy figure                                      |
| Probe response time                 | Not printed; the manual only says a new, clean electrode "might need max 24 hours to be stable" in buffer            |
| Datalog depth                       | §2.5 gives the record format and polling rules but no record count or memory size for the SPH01                      |
| Interrupt wiring detail             | §2.3.5 links to a separate "hardware and software set up" page; the pin is named PA8 but no schematic is on the page |
| AT console password and baud rate   | Not printed on this page; the general UART/BLE configuration pages hold the defaults                                 |
| FPort for the 0x02 and 0x03 replies | The message-type table names the payloads, but no port number is printed for them                                    |

### Retailer claims versus the official manual

The 18 December 2026 workbook holds three SPH01 parts across IoT-Shop, Antratek and EXP-Tech. Antratek prices are shown with and without VAT; no currency conversion is applied.

| Retailer | SKU in the workbook | Price as collected                | Official reading                   | Assessment                                                                                        |
| -------- | ------------------- | --------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| EXP-Tech | `SPH01-LB-EU868`    | €113.10 excl. VAT                 | SPH01-LB, 8500 mAh Li-SOCl₂, EU868 | Cheapest LB row in the set                                                                        |
| Antratek | `SPH01-LB-EU868`    | €142.74 incl. / €119.95 excl. VAT | Same model                         | €6.85 net above EXP-Tech                                                                          |
| EXP-Tech | `SPH01-LS-EU868`    | €119.60 excl. VAT                 | SPH01-LS, solar + 3000 mAh Li-ion  | Cheapest LS row; only €6.50 above the LB at the same shop                                         |
| IoT-Shop | `DG-SPH01-LS`       | €141.49                           | SPH01-LS with solar panel          | €21.89 above EXP-Tech for the same model; the only LS row outside EXP-Tech                        |
| Antratek | `SPH01-NB-GE`       | €166.54 incl. / €139.95 excl. VAT | **SPH01-NB — NB-IoT, not LoRaWAN** | Different product: cellular modem, SIM and NB-IoT coverage, documented in the NB-IoT wiki section |

Not in the table: no LB row at IoT-Shop, no LS row at Antratek, no non-EU band rows and no probe-only spare. Every row is the complete unit with probe and cable, so the price comparison is like for like — but confirm the band suffix before ordering, because the band is fixed by firmware and a US915 unit will not join an EU868 gateway.

### The official illustrations: what each figure shows

![Dragino SPH01-LB and SPH01-LS LoRaWAN soil pH sensors with probe and cable](https://wiki.dragino.com/assets/images/image-20240105101400-2-04ef87cc4ef602a0a28aecfe5acd9387.png)

_The SPH01-LB (left) in its wall-mount enclosure with antenna and registration label, and the SPH01-LS (right) in the solar-panel housing; each ships with the coiled 3.5 m probe cable and the pH probe in its protective cap. Source: Dragino SPH01-LB/LS §1.1._

![Dragino SPH01 registration label showing DevEUI, AppEUI, AppKey and serial number](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_The registration label on every unit: DevEUI, AppEUI, AppKey and SN beside a QR code, headed "Registration Key, Please keep it safely". The example values are blurred; photograph the real label before the node is buried. Source: Dragino SPH01-LB/LS §2.2._

![TTN v3 live data for an SPH01-LB with the FPort 2 payload decoded](https://wiki.dragino.com/assets/images/1654592721645-318-2820098cde3a853f6c5610fea3438bbc.png)

_The TTN v3 live-data view: an FPort 2 frame on DevAddr 26 08 2E E4 at RSSI −89 dBm and SNR 6.5 is decoded into `Bat`, `Interrupt_flag`, `Message_type`, `PH_Soil`, `TEMP_Soil` and `Temp_DS18B20`. Source: Dragino SPH01-LB/LS §2.3._

![Serial console log of datalog records stored in the SPH01 flash](https://wiki.dragino.com/assets/images/image-20230606170132-1-b458ee1bf2615da0f70748983116d2cd.png)

_The flash record as printed on the serial console, one line per minute: `ds_temp=327.6 ph=0.00 temp_soil=283.60` and neighbouring samples. `327.6` is the DS18B20 sentinel when no external probe is fitted; the pH and soil-temperature numbers are the stored raw values of a bench unit whose probe was not in soil. Source: Dragino SPH01-LB/LS §2.5.4._

![Mechanical drawing of the SPH01-LB enclosure with dimensions](https://wiki.dragino.com/assets/images/image-20250329151657-1-88f2c9f5e89ce7957e5e0fd7af8ade76.jpeg)

_The §1.9.1 drawing for the LB version: 127.80 mm long, 55.60 mm wide and 47 mm high, a 74 mm bolt pitch with 53.00 and 51.50 mm hole offsets, R5 corners and φ4.4/φ4.8 mounting holes. Source: Dragino SPH01-LB/LS §1.9.1._

![Soil measurement illustration for the SPH01 probe with a stone circled and the Chinese note to avoid stones](https://wiki.dragino.com/assets/images/image-20250329152402-9-3725e6afd3af4495d99e64da5ce9c0d2.jpeg)

_The §2.6.2 soil-measurement illustration: the probe is pushed into a prepared soil face while the dotted circle marks a stone and the Chinese caption reads "avoid stones" (避开石块) — the manual's instruction to remove rocks and hard objects before inserting the probe. Source: Dragino SPH01-LB/LS §2.6.2._

### Package contents, packing and the ACT button

§8 lists one line: **SPH01-LB or SPH01-LS LoRaWAN Soil Ph Sensor × 1** — the enclosure, antenna, 3.5 m cable and probe, as shown in the product photo. Device size, device weight, package size and package weight are printed as empty labels, so carton data must come from the shipping label. Check the band in the order code against the gateway before deployment, and keep the probe's protective cap on until the electrode has been soaked.

| ACT action         | What the manual says happens     | What to expect                                                                                                                       |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1–3 s press        | Send an uplink if already joined | Blue LED blinks once; the BLE module becomes active for configuration                                                                |
| Hold more than 3 s | Activate the device              | Green LED fast-blinks five times, the node spends 3 s in OTA mode and then joins; green LED is solid for 5 s after a successful join |
| Five presses       | Deactivate the device            | Red LED solid for 5 s; the node returns to deep sleep                                                                                |

Shipping state is deep sleep, "sensor doesn't have any LoRaWAN activate". Between samples the node sits in IDLE, which the manual says has the same consumption as deep sleep. BLE is offered only after a button press, after an activation or at power-on and reset, and shuts down after 60 seconds without a connection; AT commands are available over that BLE link (the recommended route), over UART, or as LoRaWAN downlinks.

### Uplink payload: FPort 2 normal frames, config replies and the calibration reply

**Normal uplink, 11 bytes on FPort 2** (message type `0x01`):

| Offset | Bytes | Field                          | Decode                                                                      |
| ------ | ----- | ------------------------------ | --------------------------------------------------------------------------- |
| 0–1    | 2     | BAT                            | Battery in millivolts, 14-bit mask: `0x0B45` = 2885 mV, `0x0B49` = 2889 mV  |
| 2–3    | 2     | Temperature (optional DS18B20) | Signed 16-bit, divide by 10: `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C        |
| 4–5    | 2     | Soil pH                        | Unsigned, divide by 100: `0x02B7` = 695 = 6.95 pH                           |
| 6–7    | 2     | Soil temperature               | Same signed divide-by-10 encoding as the DS18B20 field                      |
| 8      | 1     | Digital interrupt              | `0x00` normal uplink, `0x01` an uplink generated by the interrupt pin (PA8) |
| 9      | 1     | Reserve                        | Ignore                                                                      |
| 10     | 1     | Message type                   | Always `0x01` on a normal uplink                                            |

**Worked decode.** The manual's own examples are the test vectors: battery `0x0B45` → 2885 mV = 2.885 V; pH `0x02B7` → 695 ÷ 100 = **6.95 pH**; temperature `0x0105` → 261 ÷ 10 = **26.1 °C** and `0xFF3F` → 65343 − 65536 = −193 → **−19.3 °C**. Note the asymmetry: pH is scaled by 100 while both temperature fields are scaled by 10, and only the temperature fields are signed.

**Message types.** Only `0x01` is a sensor reading. The other two codes are replies: `0x02` is the reply to a configure-info request, `0x03` is the reply sent when a calibration command is accepted.

| Message type | Description            | Payload                        |
| ------------ | ---------------------- | ------------------------------ |
| `0x01`       | Normal Uplink          | The 11-byte sensor frame above |
| `0x02`       | Reply configures info  | Configure Info Payload         |
| `0x03`       | Reply Calibration Info | Calibration Payload            |

**Configure-info payload (message type `0x02`), 7 bytes:**

| Offset | Bytes | Field                        | Decode                                                                                                               |
| ------ | ----- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | Sensor model / software type | Always `0x2C` for the SPH01-LB/LS                                                                                    |
| 1–2    | 2     | Firmware version             | `0x0100` = v1.0.0; the Dragino decoder reads `(byte1 & 0x0F).(byte2 >> 4).(byte2 & 0x0F)`                            |
| 3      | 1     | Frequency band               | See the band table below                                                                                             |
| 4      | 1     | Sub-band                     | AU915 and US915: `0x00`–`0x08`; CN470: `0x0B`–`0x0C`; other bands: `0x00` (`0xFF` is printed as NULL by the decoder) |
| 5–6    | 2     | BAT                          | Battery voltage in millivolts, same 14-bit mask                                                                      |

Band codes as decoded by the published TTN decoder: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869. In the TTN decoder the configure-info branch is wired to **FPort 5**, and the datalog branch to **FPort 3**; the manual prints no port for either reply.

**Calibration payload (message type `0x03`), 11 bytes**, sent as an uplink after a successful `AT+PHCAL` or `0x13` calibration:

| Offset | Bytes | Field                       |
| ------ | ----- | --------------------------- |
| 0      | 1     | PH4 calibration value       |
| 1      | 1     | PH6.86 calibration value    |
| 2      | 1     | PH9.18 calibration value    |
| 3–9    | 7     | Reserve                     |
| 10     | 1     | Message type, always `0x03` |

### Datalog: FPort 3 records, timestamps and the 0x31 poll

The datalog exists "to ensure IoT Server can get all sampling data from Sensor even if the LoRaWAN network is down". Each sampling stores the reading, and the node waits for an ACK for every uplink: with no network it marks the record NONE-ACK and keeps it, then — once a later uplink is acknowledged — resends the stored frames at **10-second intervals**. Two settings must be on: **`SYNCMOD=1`** (default) for time sync by LoRaWAN MAC command and **`PNACKMD=1`** for the datalog itself. The manual also warns that the node sends in CONFIRMED mode but does not re-transmit an unacknowledged packet.

**Time.** After joining, the node sends `DeviceTimeReq` and expects `DeviceTimeAns`; the server must be LoRaWAN 1.0.3 (MAC 1.0.3) or later — TTN v3, ChirpStack and LORIOT support it, and TTN v2 will throw away the uplink that carries the request. Without an answer the node falls back to its internal clock and retries every **`AT+SYNCTDC` period, default 10 days**. The clock can also be written directly: `AT+TIMESTAMP=1611889405` or the downlink `30 60 13 7A FD 00` set **2021-Jan-29 03:03:25** (the manual's Friday example).

**Record format on FPort 3, 11 bytes per record:** PH (2) | Temperature (2) | DS18B20\_Temperature (2) | Level of PA8 (1) | Unix timestamp (4).

**Polling.** Downlink `0x31` + timestamp start (4) + timestamp end (4) + uplink interval (1) returns every record in the window, one packet every _interval_ seconds, **5–255 s**. The manual's example `31 64 6D 84 E1 64 6D 85 6C 05` asks for 23 May 2024 03:30:41 to 03:33:00 at a 5 s interval. Records per reply follow the data rate: on US915, **DR0 = 1 record** (11 bytes), **DR1 = 4 records** (44 bytes of a 53-byte maximum), **DR2 = 11 records**, **DR3 = 22 records**. A poll that finds nothing returns **11 zero bytes**. A second, later example on the same page describes a 2021/11/12 12:00:00–15:00:00 window — the timestamps are illustrative, not a fixed date.

### Configuration: AT commands, downlinks and the serial console

Dragino splits the command set: **general commands** shared by every device on the DLWS-005 LoRaWAN stack (join, ADR, region, confirmed mode) on the general AT-commands wiki page, and the **SPH01-specific commands** below. BLE is the recommended configuration route; the UART console needs the usual crossover adapter and a line ending — FAQ 6.1 exists because some serial tools do not send ENTER with the Send button.

| Command          | Function                                                                                             | Downlink format and examples                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `AT+TDC`         | Uplink interval; `AT+TDC=?` answers `30000 OK` (30 s), `AT+TDC=60000` sets 60 s                      | `0x01` + 3 bytes seconds: `0100001E` = 30 s, `0100003C` = 60 s                     |
| `AT+INTMOD`      | Interrupt mode on GPIO\_EXTI: 0 digital input (default), 1 both edges, 2 falling edge, 3 rising edge | `0x06` + 3 bytes: `06000000` off, `06000003` rising edge                           |
| `AT+PHCAL`       | Calibrate against a buffer: `4`, `6` or `9`; `15` restores factory default                           | `0x13` + 1 byte: `1304`, `1306`, `1309`, `1315`; reply carries message type `0x03` |
| `AT+PHCAL=?`     | Read back the calibration values, e.g. `41,61,91` or `151`                                           | No downlink                                                                        |
| poll calibration | Ask for the current calibration payload                                                              | `0x14` + 1 byte: `1401` confirmed, `1400` unconfirmed                              |
| firmware version | Ask for the configure-info payload                                                                   | `0x26` + 1 byte: `2601` confirmed, `2600` unconfirmed                              |
| `AT+TIMESTAMP`   | Set the clock: `AT+TIMESTAMP=1611889405`                                                             | `0x30` + 4 bytes: `3060137AFD00`                                                   |
| poll datalog     | Read the datalog window                                                                              | `0x31` + start (4) + end (4) + interval (1)                                        |

### Calibration, installation and maintenance

**Calibration** is a three-step bench or field procedure and the manual allows exactly three buffers: **4.00, 6.86 and 9.18 pH**. (1) Clean the electrode — high-grade sandpaper or a few minutes in 5 % hydrochloric acid, then rinse in pure water. (2) Immerse the probe in the buffer and wait for a stable value; a new, clean electrode "might need max 24 hours to be stable". (3) Send the matching command: `AT+PHCAL=4`, `6` or `9`, or the downlink `0x13` with the same code. **Only one buffer needs to be calibrated**, and the manual notes the reading "does not need to be the same as the pH marked by the pH buffer" — it must merely be stable. After calibration the readout in that buffer should agree with the command used: after `AT+PHCAL=9` in 9.18 buffer the sensor should read pH 9. `AT+PHCAL=15` restores the factory coefficients, and `0x14` retrieves the stored calibration payload so it can be archived per probe.

**Before measurement**, if the node has been unused for more than 7 days or the probe has just been cleaned, soak the probe in pure water for more than 24 hours (or in soil for more than 24 hours) to reactivate the electrode. **Measuring the surface**: split the soil to the depth of interest, add pure or rain water until it is moist mud, remove rocks and hard objects, insert the probe slowly without shaking, then pack soil back over it. **Measuring in the soil**: dig a hole with a diameter greater than 20 cm and insert the probe as above.

**Maintenance.** The pH electrode and the reference electrode are both fragile — no force, no impacts. After long use (3–6 months) polish the electrode with high-grade sandpaper or stand it in 5 % HCl for a few minutes and rinse with pure water. Keep the reference electrode wet while the probe is not in use, avoid oily matter (the manual says it causes accuracy problems), and remember the probe itself is IP68 and can be left in water. For the LS model, FAQ 6.2: no LED response usually means the Li-ion battery has entered protection — expose the solar panel to direct sunlight.

### Downloads and technical documents

| Document                                    | Link                                                                                                                                                                   | What it is for                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Official SPH01-LB/LS article                | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/sph01-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/sph01-lb/) | The source for every table on this page                            |
| TTN and ChirpStack payload decoders         | [https://github.com/dragino/dragino-end-node-decoder/tree/main/SPH01-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/SPH01-LB)                       | `SPH01-LB TTN_Decoder.txt` and `SPH01-LB ChirpstackV4_Decoder.txt` |
| Firmware and changelog folder               | [https://www.dropbox.com/sh/p1tiy43naiyy75u/AACzHWEGlYNeHDjMe2bkxotUa?dl=0](https://www.dropbox.com/sh/p1tiy43naiyy75u/AACzHWEGlYNeHDjMe2bkxotUa?dl=0)                 | Dragino's firmware downloads for the SPH01                         |
| OTA firmware update guide                   | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/)     | The recommended wireless update route                              |
| UART TTL firmware update guide              | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/)           | The cabled fallback                                                |
| BLE configuration                           | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/)       | The recommended AT-command route                                   |
| General AT commands and downlinks           | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/) | The shared DLWS-005 command set                                    |
| Battery info and power-consumption analysis | [https://wiki.dragino.com/docs/FAQs/battery-life-calculation/](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/)                                           | Dragino's battery model for LB and LS nodes                        |

### Frequently asked questions

**What pH range does the SPH01 actually measure?** The specifications in §1.3 say **3–10 pH**, and the features list repeats it; the payload chapter (§2.3.3) instead prints "Range: 0 \~ 14 pH" for the two-byte field, which can hold 0.00–655.35. Read the 3–10 figure as the accuracy-valid range and the 0–14 as the field's arithmetic range, and treat readings outside 3–10 with suspicion.

**Do I have to calibrate it, and how many buffers?** The manual's calibration chapter permits 4.00, 6.86 and 9.18 buffers but states that **only one buffer needs to be calibrated**. Use the buffer closest to the soil you will measure, wait for a stable reading, send `AT+PHCAL` with the matching code, then archive the calibration payload returned by `0x14`.

**What does the DS18B20 field read when nothing is connected?** The TTN example in §2.3 decodes `Temp_DS18B20` as `0.00`, and the serial datalog log prints the sentinel `ds_temp=327.6`. Both appear in the manual; range-check the field (or ignore it unless you have fitted the optional probe) before charting it.

**Why does the pH read 0.00 or 0.62?** A probe that has dried out, is in air, or has not been soaked reports near-zero — the datalog log reproduced above shows `ph=0.00` on a bench unit. Soak in pure water for more than 24 hours, then check in a buffer before blaming the node.

**How often should it be cleaned and recalibrated?** The manual asks for electrode cleaning every **3–6 months** and gives no calibration interval; a sensible schedule is to check in buffer at each cleaning and recalibrate when the reading drifts outside your tolerance.

**The LS unit shows no LED when I press the button.** FAQ 6.2: the Li-ion battery has entered protection. Expose the solar panel to direct sunlight until the cell recovers, then repeat the ACT gesture.

### Step-by-step: register and commission on a LoRaWAN network server

SPH01-LB/LS is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a SPH01-LB/LS the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `sph01-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/SPH01-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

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

Assume an 8500 mAh non-rechargeable Li-SOCl₂ pack (self-discharge <1 %/year at 25 °C, 130 mA maximum continuous current, 2 A boost for 1 s), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states up to 5 years of design life (§1.1), with no uplink count, discharge curve or test condition attached; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A soil probe is buried but the SPH01 itself must not be: the antenna sits on the enclosure and the manual keeps the electronics above ground while only the IP68 probe goes into the soil. Wet soil, a dense crop canopy, a ridge or a polytunnel frame all sit in the Fresnel zone of a node mounted at knee height, so raise the enclosure on a post at the plot edge, keep the 3.5 m probe cable from forming a loop around the antenna, and measure the received signal at the intended height before the post is set in concrete.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the SPH01-LB/LS; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Orchard or vineyard acidity grid

Sample the same depth at every point of the grid — the manual's surface method splits the soil to the depth of interest and works it into moist mud first. One SPH01 per block row is usually enough for a trend; the LB version, with its 8500 mAh Li-SOCl₂ cell, suits a plot with no power and a 20-minute interval that can stay at the default. Move the probe between campaigns rather than leaving it in one hole, and record the soak time, because a probe that has been in a drawer for a week needs more than 24 hours in water before its readings mean anything.

#### Paddy rice with an LS solar node

A paddy combines standing water, an alternating wet and dry cycle and a fast-growing canopy. Only the IP68 probe should see the water; the IP66 enclosure stays on a post above the high-water mark with the solar panel facing the sun. The pH electrode tolerates water but not oily contamination, so keep fertiliser and spray drift off the housing. Use the LS's 3000 mAh Li-ion cell with the default 20-minute interval and check the battery voltage after the first cloudy week, because a panel shaded by rice at the end of the season stops recharging exactly when the island of dry days begins.

#### Greenhouse drip-fertigation trend

Fertigation moves the root-zone pH by tenths of a unit over hours. Two probes — one at the dripper zone, one at the edge of the wetting bulb — will show the gradient better than one probe moved daily. The RH in a greenhouse is high: keep the enclosure clear of condensation, route the 3.5 m cable so water cannot run down it into the gland, and calibrate in the buffer nearest the working range (typically 6.86) with the reading declared stable rather than forced to the buffer's marked value.

#### Liming trial with datalog backfill

Where the gateway link is intermittent, enable the datalog (`PNACKMD=1` with `SYNCMOD=1`), let the node join once so it receives `DeviceTimeAns`, and poll the missing window later with `0x31` + start + end + interval. Because the flash record is 11 bytes per sample and the reply size is capped by data rate, retrieve in short windows at a low data rate (DR0 returns one record per frame) rather than asking for a season in one poll. Cross-check the polled record against the FPort 2 decode before publishing: the TTN decoder scales pH differently in the two branches.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for SPH01-LB/LS. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                             | Likely cause                                                                                                    | Fix                                                                                                                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| pH reads 0.00 or 0.62                                               | Probe is dry, in air, newly cleaned, or has not been soaked                                                     | Soak in pure water for more than 24 h (or in soil), then check in 4.00/6.86/9.18 buffer; the §2.5.4 serial log shows `ph=0.00` on a bench unit        |
| pH drifts, or a buffer reads far from its label                     | Electrode coated, reference electrode dried out, or the wrong reagent-code sent with `AT+PHCAL`                 | Polish with high-grade sandpaper or 5 % HCl, rinse in pure water, wait for stability (up to 24 h for a new electrode), then re-send the matching code |
| The same sample reads ten times larger in `DATALOG` than on FPort 2 | The TTN decoder's datalog branch divides the pH field by 10 while the FPort 2 branch divides by 100             | Confirm in the published decoder (`decodeUplink`), correct the scale in your chart or fork the decoder, then re-poll the window                       |
| `Temp_DS18B20` reads 0.00 and the console prints `ds_temp=327.6`    | No optional DS18B20 is fitted — both are the absent-probe value                                                 | Fit a DS18B20 to the +3.3 V, 1-wire and GND pins, or mask the field; do not chart it as a soil temperature                                            |
| A datalog poll answers with 11 zero bytes                           | `PNACKMD` is still 0, the window falls outside stored samples, or the `0x31` frame lacks start, end or interval | Enable `PNACKMD=1` with `SYNCMOD=1`, confirm the clock with `0x14`/`AT+TIMESTAMP`, and send `31` + start (4) + end (4) + interval (1)                 |
| No uplink and no gateway traffic                                    | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                   | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                   |
| Join Requests visible but no Join Accept                            | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                        | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                  |
| Joined, but no sensor payload                                       | Wrong FPort filter, decoder not attached, or device still in a configuration mode                               | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                                            |
| Payload decodes to zero or impossible values                        | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                           | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                 |
| Battery reading falls quickly                                       | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                        | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                    |
| Downlink never arrives                                              | Server queued it outside a Class A window, wrong port or malformed payload                                      | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                       |
| Reading is plausible but drifts                                     | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                    | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                              |
| Configuration lost after reboot                                     | Command not saved, wrong downlink format, or firmware update reset defaults                                     | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                     |
| Water ingress or condensation                                       | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                     | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                         |
| Device will not respond to ACT                                      | Battery protection (LS), depleted battery, or button gesture not held long enough                               | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                    |

### References and validation

This page was written from the Dragino Documentation Center article **SPH01-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/sph01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No SPH01-LB/LS was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Several source inconsistencies are worth knowing. §1.2 and §1.3 give the soil-pH range as **3–10 pH**, while §2.3.3 heads the two-byte field "Range: 0 \~ 14 pH"; treat 3–10 as the accuracy-valid span. §2.5.1(b) still reads "S31x-LB/LS won't re-transmit the packet" inside the SPH01 page (the rest of the paragraph says SPH01), §2.5 carries two consecutive "2.5.2" headings and no 2.5.3, and §2.5.5's table is titled "poll Open/Close status (0x31)" although it polls pH records. `AT+TDC=?` answers `30000 OK` (30 s) while §2.4 states a 20-minute default; §2.2 prints two steps numbered "Step 2"; the §3.3.2 `AT+INTMOD=2` row prints four descriptions on one line; §2.7 calls the calibration command `AT+PH=9` where the table says `AT+PHCAL`; and §2.5.4's poll example uses 23 May 2024 timestamps while §2.5.5 illustrates with 2021/11/12. The §2.3 TTN screenshot shows a MAC payload `66 18 21 93 7E 92 08 94 8F A6 DC` that does not decode to the JSON printed beside it (`Bat 3.368 V`, `PH_Soil 0.62`, `TEMP_Soil 25.60`), so use the documented example values as test vectors; and §7's order list omits the KZ865, RU864, AS923-1 to -3 and MA869 bands that the status decoder names.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino SE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino AQS01-L CO₂ sensor](dragino-aqs01-co2-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
