---
description: >-
  Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor guide: FDR probe
  specification, 11-byte FPort 2 payload, FPort 5 configure info, datalog, AT
  commands and downlinks, battery, prices and tro
keywords:
  - Dragino LMS01-LB
  - Dragino LMS01-LS
  - Dragino LLMS01
  - LoRaWAN leaf moisture sensor
  - leaf wetness sensor LoRaWAN
  - LMS01-LB payload decoder
  - LMS01 leaf moisture FPort 2
  - LLMS01 payload decoder
  - LMS01-LB datalog
  - LMS01-LB AT commands
  - LMS01-LB downlink commands
  - LMS01-LB probe installation
  - leaf temperature FDR probe
  - LMS01-LB 8500 mAh battery
  - LMS01-LS solar panel
  - Dragino LMS01 price EU868
---

# Dragino LMS01-LB/LS and LLMS01 Leaf Moisture Sensors: Probe, Payload, Datalog and Setup

{% hint style="info" %}
**Three order codes, one probe.** This page covers the **LMS01-LB** (8500 mAh Li/SOCl2), the solar **LMS01-LS** (panel plus 3000 mAh Li-ion) and the earlier **LLMS01** (8500 mAh, no BLE, AT console on a 9600-baud UART). All three use the same leaf-shaped FDR probe on a 3.5 m cable and the same 11-byte FPort 2 frame, but the radio, the power source, the configuration route and the FPort 5 configure-info layout differ — 7 bytes on the LMS01, 11 bytes on the LLMS01. It is not a soil probe: the SE01 measures soil water content and the S31 air temperature and humidity; this one measures the surface of a leaf.
{% endhint %}

### What Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor is — and what it is not

The LMS01-LB/LS is a **LoRaWAN leaf moisture sensor**: a leaf-shaped probe that measures how much water is sitting on a leaf surface and how warm that surface is, plus a LoRaWAN end node that uplinks the two readings. Dragino describes it for "IoT of Agriculture", sending data to a platform "to analyze the leaf status such as: watering, moisturizing, dew, frozen" (§1.1). The probe works by **FDR** — frequency-domain reflectometry — sensing "the dielectric constant cause by liquid over the leaf surface" and converting that into a moisture percentage. It is moulded in a leaf shape "to best simulate the real leaf characterizes" and carries **15 leaf vein lines per centimetre**, which Dragino says lets it sense small droplets.

**What it reports.** The normal uplink is **11 bytes on FPort 2** (§2.3): battery voltage, an optional external DS18B20 temperature, leaf moisture, leaf temperature, a digital-interrupt flag, a reserved byte and a message-type byte that is always `0x01`. Leaf moisture covers 0–100 % at 0.1 % resolution, ±3 % from 0 to 50 % and ±6 % above 50 %; leaf temperature covers −50 to 80 °C at 0.1 °C, better than ±0.5 °C between −10 and 70 °C and ±1.0 °C outside that window. A second frame — the configure-info reply to downlink `0x26` — reports sensor model, firmware version, frequency band, sub-band and battery.

**Power and configuration.** The LMS01-LB runs from an 8500 mAh Li/SOCl2 pack; the LMS01-LS adds a solar panel and a 3000 mAh Li-ion cell; the older LLMS01 uses the same 8500 mAh pack and has no BLE. The LB and LS configure over BLE 5.1 — Dragino's recommended route — over a UART, or by LoRaWAN downlink, and both support wireless OTA firmware updates. The LLMS01 predates that: AT commands on a 9600-baud serial console, or downlinks.

**Datalog.** The LMS01-LB/LS stores each reading so a server can retrieve samples missed while the network was down. With `PNACKMD=1` set, every uplink is sent confirmed, non-acknowledged records are flagged and re-sent "at 10s interval" once a later ACK proves the link is back, and a `0x31` downlink with a start time, an end time and an interval replays any window (§2.6).

**What it is not.** It is not a soil probe — the SE01 measures volumetric water content in soil and the SPH01 soil pH; the LMS01 watches a leaf surface. It does not measure humidity, wind or rainfall, and the "leaf temperature" it reports is its own FDR element's temperature, whatever the leaf, air or sun is doing to it. It ships in deep sleep and stays there until activated.

### Variant, probe and order-code matrix

Three order codes, one probe, one payload; the differences are the power source, the radio generation and the configuration route.

| Model    | Order code            | Power                                 | Radio and configuration                             | Notes                                                                                  |
| -------- | --------------------- | ------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| LMS01-LB | `LMS01-LB-XX`         | 8500 mAh Li/SOCl2 (ER26500 + SPC1520) | BLE 5.1, OTA, datalog                               | workbook rows `LMS01-LB-EU868` at Antratek and EXP-Tech                                |
| LMS01-LS | `LMS01-LS-XX`         | solar panel + 3000 mAh Li-ion         | BLE 5.1, OTA, datalog                               | workbook rows `LMS01-LS-EU868` at Antratek and EXP-Tech, `DG-LMS01-LS-868` at IoT-Shop |
| LLMS01   | `LLMS01-XXX`          | 8500 mAh Li/SOCl2                     | no BLE; AT console via UART; no datalog section     | earlier revision, workbook row `DG-LLMS01-868` at IoT-Shop only                        |
| Probe    | included in all three | —                                     | FDR leaf probe, 3.5 m cable, IP67                   | same probe and same FPort 2 frame throughout                                           |
| DS18B20  | optional extra        | —                                     | external one-wire sensor on +3.3 V / one-wire / GND | second field of FPort 2; not in the box                                                |

`XX` is the default frequency band. §1.2 lists the eight bands — CN470, EU433, KR920, US915, EU868, AS923, AU915 and IN865 — and §7's order list matches them, so there is no band-omission conflict on LMS01. The LLMS01 manual lists the same eight across a three-character suffix (`LLMS01-XXX`, §8). Each band uses different firmware, so changing region means loading the matching image (§2.7, §5); the LLMS01's §6.1 answers the same question by telling you to choose the right image file.

The LB and LS share the enclosure and differ only in power: §1.9.1 and §1.9.2 carry a separate mechanical drawing for each. The LB's pack is a primary lithium cell and cannot be recharged; the LS's solar panel covers a Li-ion cell and brings a battery-protection quirk described in §6.2.

### Official specifications

| Parameter                    | Value                                                                      |
| ---------------------------- | -------------------------------------------------------------------------- |
| LoRaWAN                      | 1.0.3 Class A, OTAA                                                        |
| Bands                        | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865                     |
| Frequency range              | 862–1020 MHz (high band), 410–528 MHz (low band)                           |
| Transmit power / sensitivity | +22 dBm constant; down to −139 dBm                                         |
| Supply                       | built-in battery, 2.5–3.6 V                                                |
| Operating temperature        | −40 to 85 °C                                                               |
| Sleep current                | 5 µA at 3.3 V                                                              |
| Transmit current             | 125 mA at 20 dBm; 82 mA at 14 dBm                                          |
| Battery, LMS01-LB and LLMS01 | 8500 mAh Li/SOCl2 (ER26500 + SPC1520), <1 % self-discharge a year at 25 °C |
| Battery, LMS01-LS            | solar panel + 3000 mAh rechargeable Li-ion                                 |
| Current limits               | 130 mA continuous; 2 A for 1 s boost                                       |
| Enclosure / probe            | IP66 enclosure, IP67 probe (§1.2)                                          |
| Leaf moisture                | 0–100 %, 0.1 % resolution, ±3 % (0–50 %), ±6 % (>50 %)                     |
| Leaf temperature             | −50 to 80 °C, 0.1 °C, <±0.5 °C (−10 to 70 °C), <±1.0 °C elsewhere          |
| Probe                        | FDR, leaf-shaped, 15 vein lines/cm, 3.5 m cable, IP67                      |
| Configuration                | BLE 5.1 (LMS01), AT commands over UART, LoRaWAN downlinks                  |
| Firmware                     | wireless OTA; UART TTL alternative (§5)                                    |
| Datalog                      | LMS01-LB/LS only (§2.6): ACK-checked records, 0x31 poll                    |

The radio figures are the manual's own (§1.3) — "+22 dBm constant RF output", "RX sensitivity: down to −139 dBm" — and are where the link-budget arithmetic comes from. The probe specification is identical in §1.3 of both manuals. The battery figures do not appear in the LLMS01 manual at all: it says only "8500 mAh Battery for long term use" (§1.2).

### Specifications the manual does not publish

The manual leaves several numbers out, and they matter for a deployment plan.

* **Size and weight.** §8's packing block prints "Device Size: cm", "Device Weight: g", "Package Size / pcs: cm" and "Weight / pcs: g" with no numbers, for both LMS01 and LLMS01. The mechanical sections are drawings only (§1.9.1, §1.9.2).
* **Probe excitation current and sampling time.** Sleep and radio currents are published; the current the FDR probe draws while it is measuring is not, so the "up to 5 years" sentence cannot be checked.
* **Datalog capacity.** §2.6 describes how records are kept but gives no record count, so the longest outage the node can bridge is unknown.
* **The FPort of the 0x26 reply.** The downlink table says FPort "Any"; the decoder only reads the reply on FPort 5. If your server filters uplinks by port, expect the configure-info frame on 5.
* **Antenna and mounting.** No antenna type or gain, no cable option for the radio box and no mounting bracket are specified. The IP66 enclosure claim (§1.2) has no test statement behind it.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer comparison workbook lists three leaf-moisture rows, all flagged **Model / shared family** for both the product link and the documentation link — the retailer page is a family page, not a SKU page, so confirm the band suffix before ordering.

| Workbook row | Retailer SKU               | Price                             |
| ------------ | -------------------------- | --------------------------------- |
| LMS01-LB     | Antratek `LMS01-LB-EU868`  | €118.94 incl. VAT / €99.95 excl.  |
| LMS01-LB     | EXP-Tech `LMS01-LB-EU868`  | €89.40 excl. VAT                  |
| LMS01-LS     | IoT-Shop `DG-LMS01-LS-868` | €111.74 incl. VAT                 |
| LMS01-LS     | Antratek `LMS01-LS-EU868`  | €124.89 incl. VAT / €104.95 excl. |
| LMS01-LS     | EXP-Tech `LMS01-LS-EU868`  | €94.70 excl. VAT                  |
| LLMS01       | IoT-Shop `DG-LLMS01-868`   | €93.89 incl. VAT                  |

Three things follow from the table. First, **EXP-Tech is the cheapest of the three listings for both LMS01 variants** — €89.40 against Antratek's €99.95 excluding VAT for the LB, and €94.70 against €104.95 for the LS —. Second, the solar LS costs roughly €5–€10 more than the LB at the same retailer, which is the premium for the panel and the rechargeable cell. Third, the **LLMS01 row is not a cheaper substitute**: it is a single IoT-Shop listing whose SKU the workbook marks as URL-derived and whose match is unconfirmed, and the earlier LLMS01 has no BLE, no datalog section and a different configure-info frame. The workbook records no Antratek or EXP-Tech row for the LLMS01 at all.

### The official illustrations: what each figure shows

![Dragino LMS01-LB/LS LoRaWAN leaf moisture sensor](https://wiki.dragino.com/assets/images/image-20240105141518-2-42f3b1dccab2370ecdf14d275fa69d5d.png)

_The LMS01-LB/LS: a leaf-shaped FDR probe on a 3.5 m cable, measuring leaf moisture and leaf temperature for LoRaWAN. Source: Dragino LMS01-LB/LS §1.1._

![LMS01-LB/LS ACT button and LED states](https://wiki.dragino.com/assets/images/image-20250417091351-2-b3c9824e8356512944b9f193085713f1.jpeg)

_The §1.6 button table: 1–3 s sends an uplink and opens BLE, more than 3 s activates and joins, five presses deactivates to deep sleep. Source: Dragino LMS01-LB/LS §1.6._

![LMS01-LB/LS pin definitions](https://wiki.dragino.com/assets/images/image-20250218142033-2-b0060c08ff10ccaae1d366f7517e39c8.jpeg)

_The pin definitions page: the +3.3 V, one-wire and GND pins that take the optional DS18B20, and the interface used for UART access. Source: Dragino LMS01-LB/LS §1.8._

![LMS01-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250329155814-1-88f2c9f5e89ce7957e5e0fd7af8ade76.jpeg)

_The LB version mechanical drawing — the enclosure and probe outline; the manual publishes no dimensions in text. Source: Dragino LMS01-LB/LS §1.9.1._

![LMS01-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250329155831-2-c57b9093f9bf20a64df85ea4127cfee7.jpeg)

_The LS version drawing: the same node with the solar panel and the rechargeable Li-ion cell inside. Source: Dragino LMS01-LB/LS §1.9.2._

![LMS01-LB/LS LoRaWAN network structure with the LPS8v2 gateway](https://wiki.dragino.com/assets/images/image-20250417091309-1-0dd8a69985100a0dd99911bf26172bba.png)

_The §2.2 network structure: an LMS01-LB/LS through an LPS8v2 gateway to The Things Network v3. Source: Dragino LMS01-LB/LS §2.2._

![LMS01-LB/LS device EUI sticker](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_The sticker each node ships with: DevEUI, AppEUI and AppKey to paste into the network server, entered manually in TTN v3. Source: Dragino LMS01-LB/LS §2.2._

![LMS01-LB/LS 11-byte uplink payload format](https://wiki.dragino.com/assets/images/1654649531303-864-f7bdfdbe16f32f4f826fa2442587e080.png)

_The FPort 2 payload table: battery, optional DS18B20 temperature, leaf moisture, leaf temperature, digital interrupt, reserve and message type. Source: Dragino LMS01-LB/LS §2.3._

![LMS01-LB/LS payload decoded in TTN v3](https://wiki.dragino.com/assets/images/1654592762713-715-a9f6849fa15d9d12b4de543521f0fd14.png)

_The payload decoded in The Things Network: battery in volts, DS18B20 temperature, leaf moisture, leaf temperature, interrupt flag and message type. Source: Dragino LMS01-LB/LS §2.3.7._

![LMS01-LB/LS data shown through the DataCake integration](https://wiki.dragino.com/assets/images/image-20250329160321-15-b220f7a9036702eea8760c7ea63c9ad8.jpeg)

_DataCake attached to the TTN application: the same FPort 2 fields rendered in a dashboard. Source: Dragino LMS01-LB/LS §2.5._

![LMS01-LB/LS Unix timestamp conversion example](https://wiki.dragino.com/assets/images/image-20250329160340-16-822947aeec7dea2a3dfd099fb9edabf5.jpeg)

_The epoch-converter example the manual uses to build the timestamps for AT+TIMESTAMP and the 0x31 datalog poll. Source: Dragino LMS01-LB/LS §2.6.3._

![LMS01-LB/LS timestamp downlink command](https://wiki.dragino.com/assets/images/image-20250329160351-17-f2c2145466dd731d0582be57acbf8d1f.jpeg)

_The 0x30 downlink with four bytes of Unix time, the downlink equivalent of AT+TIMESTAMP. Source: Dragino LMS01-LB/LS §2.6.3._

![LMS01-LB/LS probe installation — the sense side](https://wiki.dragino.com/assets/images/image-20230715094850-4-98b8e93cc3e9d52be578cd0e8878bd19.png)

_The installation note: the probe has two sides and the side without words is the sense side that must face the leaf. Source: Dragino LMS01-LB/LS §2.8._

### Package contents, packing and the ACT button

§8 of the LMS01 manual and §9 of the LLMS01 manual list one item each: "LMS01-LB or LMS01-LS LoRaWAN Leaf Moisture Sensor" and "LLMS01 LoRaWAN Leaf Moisture Sensor x 1". Everything else in the packing block — device size, device weight, package size, weight per piece — is printed with the unit and no value.

**In the box**: the end node with its cabled 3.5 m probe, the internal battery fitted, and the label carrying the DevEUI, AppEUI and AppKey. **Not in the box**: the optional DS18B20 (§2.3.2 tells you to wire it to the +3.3 V, one-wire and GND pins), a USB-TTL adapter for the AT console or the UART firmware route, and any mounting hardware. §4 does not describe a battery door, so treat cell replacement as a service task.

**The ACT button (LMS01-LB/LS, §1.6)**:

| Gesture   | Result                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| 1–3 s     | sends an uplink (blue LED blinks once) and opens BLE for 60 s                                              |
| > 3 s     | activates: green LED fast-blinks five times, 3 s of OTA mode, then JOIN; green solid for 5 s after joining |
| 5 presses | deactivates: red LED solid for 5 s, then deep sleep                                                        |

The LLMS01 has no button states in its manual. It powers on when the JP2 jumper is fitted with the switch in the FLASH position, and its internal LED flashes four times quickly when the probe is detected and blinks once per transmitted packet (§2.8). On the LS, a dead LED usually means the battery's protection circuit has tripped — §6.2 says to expose the solar panel to direct sunlight to reactivate it.

### Uplink payload: bytes, sentinels and worked decodes

The normal uplink is **11 bytes on FPort 2** (§2.3). Both the LMS01 and the LLMS01 manual print the same table.

| Bytes | Field                  | Encoding                                                                            |
| ----- | ---------------------- | ----------------------------------------------------------------------------------- |
| 0–1   | BAT                    | battery in mV (decoder masks with `0x3FFF`); `0x0B45` = 2885 mV, `0x0B49` = 2889 mV |
| 2–3   | Temperature (optional) | external DS18B20 on +3.3 V / one-wire / GND; signed 16-bit, ÷10                     |
| 4–5   | Leaf Moisture          | unsigned, ÷10 → %; `0x0015` = 21 → 2.1 %                                            |
| 6–7   | Leaf Temperature       | signed 16-bit, ÷10                                                                  |
| 8     | Digital Interrupt      | `0x00` normal uplink, `0x01` this packet was generated by the interrupt             |
| 9     | Reserve                | `0x00`                                                                              |
| 10    | Message Type           | `0x01` normal uplink; `0x02` = configure-info reply                                 |

**Signed temperatures.** The manual gives the rule explicitly: "If payload is 0105H: (0105 & FC00 == 0), temp = 0105H / 10 = 26.1 degree. If payload is FF3FH: (FF3F & FC00 == 1), temp = (FF3F − 65536) / 10 = −19.3 degrees" (§2.3.2, repeated for leaf temperature in §2.3.4).

**Worked frame.** `0B45 0105 0015 0105 00 00 01` → battery 2885 mV, DS18B20 26.1 °C, leaf moisture 2.1 %, leaf temperature 26.1 °C, interrupt `00` (normal uplink), reserve `00`, message type `01`. With the manual's negative example and an interrupt: `0B49 FF3F 0015 FF3F 01 00 01` → 2889 mV, DS18B20 −19.3 °C, leaf moisture 2.1 %, leaf temperature −19.3 °C, interrupt `01` (interrupt uplink).

**What the decoder returns.** For FPort 2 the LMS01 decoder returns `Node_type: "LMS01-LB"`, `Bat` in volts (mV ÷ 1000), `TempC_DS18B20`, `Leaf_Moisture`, `Leaf_Temperature`, `Interrupt_flag` and `Message_type`. It does not read the reserve byte and does not branch on the message-type byte.

**FPort 3, the datalog reply.** Records are 11 bytes each — the same size as a live frame. The decoder walks the payload in 11-byte steps and reads bytes 0–1, 2–3 and 4–5 as three ÷10 values, bytes 7–10 as a Unix timestamp, and the no-ACK flag from bit 7 of byte 6 of the first record; `PNACKMD` is reported as `True` or `False`. The manual never prints the record layout, so the field order has to be taken from the decoder.

**FPort 5, the configure-info reply.** Asked for with downlink `0x26`, answered in 7 bytes on the LMS01: sensor model (`0x2D` always), firmware (2 bytes, e.g. `0x0100` = v1.0.0), frequency-band code, sub-band and battery in mV. The LLMS01 answers in 11 bytes with software type `0x03`, band, sub-band, firmware, a sensor-type code and a reserved block; the band and sensor-type tables are in the configuration section. Both frames end in message type `0x02`.

### Configuration: AT commands and downlinks

Configuration is BLE 5.1 (recommended), AT commands over a UART TTL adapter, or LoRaWAN downlinks (§3.1). The general commands — interval, join mode, confirmed uplinks, ADR, data rate, transmit power — are the shared DLWS-005 set (§3.2). The leaf-moisture specific ones are below (§3.3).

| Task                        | AT command                | LoRaWAN downlink                                 |
| --------------------------- | ------------------------- | ------------------------------------------------ |
| Uplink interval             | `AT+TDC=60000` (ms)       | `01` + 3 bytes of seconds                        |
| Interrupt mode (GPIO\_EXTI) | `AT+INTMOD=0…3`           | `06` + 3 bytes (`06000003` rising edge)          |
| Firmware / configure info   | —                         | `2601` (confirmed reply) or `2600` (unconfirmed) |
| Set the clock               | `AT+TIMESTAMP=1611889405` | `30` + 4 bytes (`3060137afd00`)                  |
| Poll the datalog            | —                         | `31` + start (4) + end (4) + interval (1)        |

**Interval.** §2.4: "by default uplink the sensor data every 20 minutes". `AT+TDC=60000` sets 60 s; downlink `0100001E` sets 30 s and `0100003C` 60 s. The `AT+TDC=?` answer of 30000 ms is the generic example, not the default.

**Interrupt.** `AT+INTMOD` sets the GPIO\_EXTI pin that produces the "^interrupt uplink^" flag in byte 8. Mode 0 makes the pin a plain digital input, 1 triggers on both edges, 2 on the falling edge and 3 on the rising edge; downlink `06 000000` turns interrupt mode off and `06 000003` selects rising edge.

**Configure info (`0x26`).** Send `2601` for a confirmed reply or `2600` for unconfirmed; the node uplinks the frame described in the payload section. On the LMS01, byte 3 is the band: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0a` AS923-1 to AS923-3, `0x0b` CN470, `0x0c` EU433, `0x0d` KR920, `0x0e` MA869. Sub-band is 0x00–0x08 on AU915 and US915, 0x0B–0x0C on CN470 and 0x00 elsewhere. The LLMS01 uses the same band numbers in its own 11-byte layout, adds a sensor-type code (`0x01` LSE01, `0x02` LDDS75, `0x03` LDDS20, `0x04` LLMS01, `0x05` LSPH01, `0x06` LSNPK01, `0x07` LDDS45, `0x08` LSLP01, `0x18` LMDS120) and reports sub-band 0x00–0x08 on every band.

**Datalog (§2.6, LMS01 only).** Two settings must be on: `SYNCMOD=1` (the default) so the node takes its clock from the LoRaWAN MAC command DeviceTimeReq, and `PNACKMD=1` (not the default) to enable record keeping. After joining the node sends DeviceTimeReq and the server answers DeviceTimeAns; failing that it keeps its internal clock and asks again after `AT+SYNCTDC` (default 10 days).

**Reading the datalog.** Every uplink is sent confirmed but not re-transmitted if the ACK is missing; the record is flagged NONE-ACK instead, and "in a future uplink" that gets an ACK the node re-sends all NONE-ACK records, "10s interval". To pull a window send `31` with start and end Unix timestamps and a 1-byte interval (5–255 s, the replay spacing). `AT+TIMESTAMP=1611889405`, or downlink `3060137afd00`, sets 2021-01-29 03:03:25 — the manual's worked example.

**LLMS01 serial console (§5.1).** USB-TTL GND to GND, TXD to UART\_RXD, RXD to UART\_TXD, **9600 baud**; the node prints its system information at power-on. §7.1 warns that AT commands need the ENTER character and §7.2 lists three silent-node causes: battery below 2.8 V, jumper, switch at ISP. BLE stays open for 60 s after an uplink press, an activation or a power-on/reset (§1.7).

### Downloads and technical documents

| Resource                                         | Link                                                                                             |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Decoder repository (LMS01-LB and LLMS01 folders) | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                   |
| Current LMS01-LB/LS manual                       | https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/lms01-lb/                |
| LLMS01 manual                                    | https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/llms01/                  |
| LMS01-LB/LS firmware (§5)                        | https://www.dropbox.com/sh/9ntqv4c79o98mmh/AADymEaHkXRojrJsz5Dl5sr8a?dl=0                        |
| LLMS01 firmware and change log (§2.9)            | https://www.dropbox.com/sh/0elufwppq5i6tfu/AAAMZklxDl-WdeT4xrAGXxCma?dl=0                        |
| LLMS01 decoders (§2.5)                           | https://www.dropbox.com/sh/53ga86dnhmr6cl8/AACP8ocyOf8k6\_10NGAqnNk\_a?dl=0                      |
| AT command and downlink reference                | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/                |
| Frequency band plans                             | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/frequency-band/                      |
| OTA firmware update guide                        | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                  |
| Battery life calculation                         | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                     |
| Dragino support                                  | support@dragino.cc (LMS01 §9); support@dragino.com (LLMS01 §10); Monday–Friday 09:00–18:00 GMT+8 |

§5 lists firmware for band changes, new features and bug fixes with a change log in the same download; §1.10 of the manual is not this page's numbering — the calibration-style walkthroughs do not exist on this product, so the table above is the full document list. The LLMS01 manual's §2.9 change log points at its Dropbox folder; the LMS01 manual states its firmware link only in §5.

### Frequently asked questions

**Should I buy the LMS01-LB, the LMS01-LS or the older LLMS01?** The LB and LS are the current pair and share the payload, the decoder and the 20-minute default; the LS trades the primary cell for a solar panel and a 3000 mAh Li-ion pack. The LLMS01 has the same probe and FPort 2 frame but no BLE, no datalog section in its manual and a different configure-info layout — at €93.89 incl. VAT at IoT-Shop it is not a cheaper LMS01-LB.

**Which side of the probe faces the leaf?** The side without words — §2.8 says "the side without words are the sense side". Clamp or tie it so that face lies flat against, or a few millimetres above, the leaf surface.

**Do I need the DS18B20?** No. §2.3.2 calls it optional: wire an external DS18B20 to the +3.3 V, one-wire and GND pins and bytes 2–3 report its temperature; without one the field still occupies two bytes.

**How is a negative temperature encoded?** Two's complement: `0xFF3F` → (0xFF3F − 65536)/10 = −19.3 °C, while `0x0105` → 0x0105/10 = 26.1 °C for both the DS18B20 field and leaf temperature.

**How do I read firmware version, band and battery?** Send downlink `2601` (confirmed) or `2600` (unconfirmed) and decode the FPort 5 reply: byte 0 is the model (`0x2D` for the LB/LS, `0x03` for the LLMS01), then firmware, band, sub-band and battery.

**The solar model's LED does not light — is it dead?** §6.2: the battery has probably entered protection mode; expose the solar panel to direct sunlight to reactivate it. A node that never left deep sleep also shows no LED until it is activated.

**How do I recover readings lost during a network outage?** Enable `PNACKMD=1` (and leave `SYNCMOD=1`), let the node take its clock from DeviceTimeReq, then poll with `31` plus the start and end timestamps and an interval of 5–255 s. §2.6 notes the records are only kept with both settings on.

**Can the LLMS01 be configured over Bluetooth?** No — BLE 5.1 is an LMS01-LB/LS feature. The LLMS01 is configured by AT commands on a 9600-baud USB-TTL console or by LoRaWAN downlinks.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor is a LoRaWAN 1.0.3 Class A leaf moisture and leaf temperature sensor whose leaf-shaped FDR probe measures the dielectric change caused by water on a leaf surface, and whose 11-byte FPort 2 frame carries battery, an optional DS18B20 temperature, leaf moisture, leaf temperature, an interrupt flag and the message type. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lms01-leaf-moisture`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The manual's TTN walkthrough registers the node as LoRaWAN 1.0.3 OTAA and the payload section numbers the normal uplink **FPort 2**; the configure-info reply arrives on **FPort 5**. On an LMS01-LB or LMS01-LS hold ACT for more than 3 s: the green LED fast-blinks five times, the node spends 3 s in OTA mode and joins, then holds the green LED solid for 5 s. A 1–3 s press sends an uplink and opens BLE for 60 s (BLE 5.1; there is none on the LLMS01). On an LLMS01 fit the **JP2** jumper with the switch in the FLASH position instead: its internal LED flashes four times when the probe is detected and blinks once per transmission.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** carries the 11-byte normal uplink whose final message-type byte is `0x01`; **FPort 5** carries the configure-info reply to downlink `0x26` — 7 bytes for the LMS01-LB/LS and 11 bytes for the LLMS01, ending in `0x02`; **FPort 3** carries the datalog reply to a `0x31` poll. The two configure-info frames have different lengths and layouts, so no single decoder reads both without a length or model test. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default (§2.1, §2.4) — changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of **seconds** (the manual's examples `0100001E` = 30 s and `0100003C` = 60 s); §3.3.1's `AT+TDC=?` answer of 30000 ms is the generic stack example, not the product default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

Do the arithmetic in the open, because Dragino does not. At the default 20-minute interval the node sends **72 uplinks a day**. An 11-byte frame at SF10 costs roughly 0.4 s of airtime at 125 mA, about 50 mAs per uplink, so `72 × 50 = 3 600 mAs = 1 mAh` a day, or about 0.36 Ah a year. Sleep at 5 µA adds `0.005 × 8760 = 44 mAh` a year. The radio plus sleep stack is therefore **0.4 Ah a year** — an arithmetic ceiling near twenty years on the 8500 mAh nameplate before self-discharge (<1 % a year at 25 °C) and before the probe is counted.

The term that decides the answer is the one the manual omits: the current the FDR probe draws while it is measuring, and how long each measurement takes. A leaf-shaped FDR electrode pair is driven with a high-frequency signal, and whether that happens only around an uplink or continuously is a firmware detail Dragino does not publish. Until it does, treat "up to 5 years" (§1.1) as marketing and either size for a shorter life or measure the bench current against the ACT-scheduled interval you intend to use. For the LS, the panel has to cover the same per-day budget plus the rechargeable cell's self-discharge and any shading.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes a sleep current of **5 µA** at 3.3 V, a transmit current of **125 mA at 20 dBm** (82 mA at 14 dBm), an 8500 mAh Li/SOCl2 ER26500 + SPC1520 pack with self-discharge below 1 % a year at 25 °C, a 130 mA continuous limit and a 2 A, 1 s boost (§1.3, §4). It quotes "up to 5 years" (§1.1) without naming an interval or a duty cycle, and the excitation current of the FDR probe is not published, so any battery-life figure is an estimate. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The probe hangs on a 3.5 m cable and has to lie flat against, or just over, the leaf it is watching: §2.8 warns that the **side without words is the sense side**. Fix it where spray and rain reach but where it does not sit in standing water, and route the cable clear of pruning tools and knapsack sprayers. The radio can live under the canopy, so a foliage-blocked antenna and a wet leaf surface both add loss; 868 MHz at ground level through a crop row is a harsher channel than the open-field budget above. The manual claims an IP66 enclosure and an IP67 probe but publishes no antenna, cable or mounting specification for the radio box.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The levers the manual does quantify are the interval (`AT+TDC`, downlink `01`), the interrupt mode (`AT+INTMOD`, downlink `06`) and the datalog settings. An interrupt mode other than 0 turns the GPIO\_EXTI pin into a wake-up source, so each edge adds an uplink outside the schedule; that is useful for an event but it is extra airtime. The DS18B20 is powered from the node's +3.3 V pin, so the external probe current also comes out of the same pack. Keep `PNACKMD=0` when a node is on the default schedule and the network is reliable — every uplink is confirmed while datalog is enabled.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The LMS01-LB and LLMS01 are powered by an **8500 mAh Li/SOCl2 ER26500 + SPC1520 pack** (§4): a primary, non-rechargeable lithium cell with a 2.5–3.6 V working range, a 130 mA continuous limit and a 2 A, 1 s boost (§1.3). Do not attempt to recharge it or fit a rechargeable cell of a different chemistry. The LMS01-LS is the opposite case — solar panel plus a **3000 mAh rechargeable Li-ion cell**, whose protection circuit is what §6.2 blames when the LED stays dark. §4 links Dragino's battery information and replacement page rather than describing a battery door, so treat replacement as a service job, and send spent cells to a battery collection point.

### Deployment scenarios

#### A vineyard row watching for downy mildew

Fix a probe flat on a mid-canopy leaf with the unprinted side towards the surface, leave the interval at the 20-minute default, and have the server compute **leaf wetness duration** — the number of consecutive frames with leaf moisture above a chosen threshold.

**What to verify**: that FPort 2 frames are 11 bytes with message type `01`, that leaf moisture moves after rain or dew and falls back below the threshold as the leaf dries.

#### A greenhouse checking dew-point closeness

In a closed greenhouse, condensation arrives when the leaf is at or below the dew point of the surrounding air. The FPort 2 frame gives leaf temperature (bytes 6–7) and, with a DS18B20 fitted, the nearby air temperature (bytes 2–3); a separate humidity sensor supplies the dew point. Alert on leaf temperature minus dew point falling below about 1 °C while leaf moisture is already high.

**What to verify**: the two temperature fields agree with a handheld thermometer within the ±0.5 °C accuracy window from −10 to 70 °C, and that leaf moisture rises before the temperature gap closes at dusk.

#### An orchard frost night, with the interrupt pin

Leaf temperature reaches −19.3 °C in the manual's example, well inside the −50 to 80 °C range. Use the 20-minute schedule as the baseline, and wire GPIO\_EXTI and configure `AT+INTMOD` for a rising edge (`06000003`) to get an extra uplink when the external trigger fires: the frame's byte 8 is `01` on an interrupt uplink and `00` otherwise.

**What to verify**: that interrupt frames are flagged `01`, that the extra uplinks are expected in the airtime budget, and that the leaf temperature reported on a sub-zero night falls below 0 °C while the DS18B20 air temperature stays above it.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                            | Likely cause                                                                                      | Fix                                                                                                                                                                                                              |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Console shows output but ignores typed AT commands | the serial tool does not append ENTER                                                             | add the ENTER character to the command string (§6.1; LLMS01 §7.1)                                                                                                                                                |
| No LED response on the LS solar model              | the Li-ion battery protection circuit has tripped                                                 | expose the solar panel to direct sunlight to reactivate (§6.2)                                                                                                                                                   |
| LLMS01 stays silent at power-on                    | battery below 2.8 V, JP2 jumper not fitted, or the switch left at ISP                             | check the voltage; fit the jumper with the switch at FLASH; set the switch to RUN (LLMS01 §7.2)                                                                                                                  |
| Pressing ACT does nothing                          | the node is still in shipping deep sleep and was only briefly pressed                             | hold ACT for more than 3 s until the green LED fast-blinks five times (§1.6)                                                                                                                                     |
| Leaf moisture reads a flat 0.0 %                   | probe is dry, or mounted with the printed side outwards                                           | remount with the side without words against the leaf (§2.8) and check the 3.5 m cable                                                                                                                            |
| Poll `0x31` returns nothing                        | `PNACKMD` is still at its shipped value, or the window contains no records                        | set `PNACKMD=1` and `SYNCMOD=1`, wait for an uplink, confirm the clock, then poll again (§2.6.2)                                                                                                                 |
| Uplink appears to vanish on an older TTN instance  | `SYNCMOD=1` adds DeviceTimeReq and a server without the 1.0.3 MAC command set discards the packet | use a server that supports the 1.0.3 MAC command set, or set `SYNCMOD=0` (§2.6.2)                                                                                                                                |
| Bluetooth cannot see an LLMS01                     | the LLMS01 has no BLE radio                                                                       | use the 9600-baud UART console or downlinks (§5.1)                                                                                                                                                               |
| No uplink and no gateway traffic                   | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                     | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                              |
| Join Requests visible but no Join Accept           | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                          | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                             |
| Joined, but no sensor payload                      | Wrong FPort filter, decoder not attached, or device still in a configuration mode                 | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 reply confirms firmware, band, sub-band and battery — `0x2D` in byte 0 means LMS01-LB/LS, `0x03` in byte 0 means LLMS01 |
| Payload decodes to zero or impossible values       | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode             | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                            |
| Battery reading falls quickly                      | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell          | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                               |
| Downlink never arrives                             | Server queued it outside a Class A window, wrong port or malformed payload                        | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                  |
| Reading is plausible but drifts                    | Probe contamination, wrong calibration medium, cable damage or sensor ageing                      | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                         |
| Configuration lost after reboot                    | Command not saved, wrong downlink format, or firmware update reset defaults                       | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                |
| Water ingress or condensation                      | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                       | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                    |
| Device will not respond to ACT                     | Battery protection (LS), depleted battery, or button gesture not held long enough                 | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                               |

### References and validation

This page was written from the Dragino Documentation Center article **LMS01-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/lms01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LMS01-LB/LS and LLMS01 LoRaWAN leaf moisture sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

* **The LMS01 decoder is 0.1 °C off on negative temperatures.** The manual computes `(0xFF3F − 65536)/10 = −19.3`; the decoder computes `(value − 0xFFFF)/10 = −19.2`. Positive values are unaffected. Patch the decoder or accept a tenth of a degree.
* **The LMS01 decoder ignores the message type on FPort 2.** It returns `Message_type` but never tests it, so a configure-info frame that somehow arrived on FPort 2 would be decoded as moisture and temperature.
* **`SENSOR_MODEL` is undefined for any value but `0x2D`.** The LMS01 FPort 5 branch sets the model name only when byte 0 is `0x2D` and has no `else`, and there is no fall-through branch for unexpected ports — the wrapper reports only `Unsupported fPort`.
* **Two configure-info layouts, two decoders.** LMS01 answers `0x26` in 7 bytes; LLMS01 answers in 11. The LLMS01 decoder rejects any FPort 2 or FPort 5 frame that is not 11 bytes, so it cannot read an LMS01 status frame, and the LMS01 decoder cannot read an LLMS01 one — label each device with its model.
* **The LLMS01 band table has a typo.** §3.3.3 prints the AS923-3 code as `0xa0`; the decoder uses `0x0a` and extends the table with `0x0f` (AS923\_4) that the manual does not list. The LMS01 table stops at `0x0e` (MA869), and the LMS01 decoder follows it.
* **Datalog records are 11 bytes, the manual never prints their layout.** §2.6.4's table is headed "Downlink Command to poll Open/Close status (0x31)" — wording left over from a door sensor. The decoder reads three ÷10 values and a timestamp per record and drops the flag byte, so a replayed record is not the same object as a live frame.
* **The LLMS01 manual has no datalog section at all** — no `SYNCMOD`, no `PNACKMD`, no `0x31`. Whether the hardware supports it is not stated; the LMS01 manual's §2.6 is the only description.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LCC01 load cell converter](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino DS20L distance detector](dragino-ds20l-smart-distance-detector.md) · [Dragino TC01-LB thermocouple converter](dragino-tc01-lb-lb-thermocouple-converter.md) · [Dragino T68DL temperature sensor](dragino-t68dl-temperature-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
