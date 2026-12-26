---
description: >-
  Dragino AirFlow-LN LoRaWAN duct air velocity sensor guide: 4–20 mA FPort 2
  payload, probe-model codes 0301/0302/0303, DIP-switch ranges, FPort 5 status,
  FPort 3 datalog polling, FPort 7 current groups
keywords:
  - Dragino AirFlow-LN
  - AirFlow-LN LoRaWAN air velocity sensor
  - AirFlow-LN FPort 2 decoder
  - AirFlow-LN 4-20mA air velocity
  - AirFlow-LN probe model 0302
  - AirFlow-LN DIP switch range
  - AirFlow-LN FPort 5 status
  - AirFlow-LN FPort 3 datalog
  - AirFlow-LN AT+PROBE
  - AirFlow-LN downlink 0x31
  - AirFlow-LN ROC alarm
  - AirFlow-LN PS-LB-NA firmware
  - AirFlow-LN duct anemometer
  - AirFlow-LN troubleshooting
  - Dragino HVAC airflow sensor
---

# Dragino AirFlow-LN LoRaWAN Air Velocity Sensor: Payload, DIP Ranges, AT Commands and Datalog

{% hint style="info" %}
**A mains-powered LoRaWAN duct anemometer built around a fixed 4–20 mA thermal air-velocity transmitter.** The AirFlow-LN is LoRaWAN 1.0.3 Class A, uses a 12 V DC adapter and charging power board rather than a battery, and reports air velocity on **FPort 2** through a 4–20 mA reading that the _server-side decoder_ must convert using the same range selected by the internal DIP switch. Status is on **FPort 5**, the datalog on **FPort 3**, and the multi-sample current frame on **FPort 7**. Range, probe-model code and decoder scale must agree or every velocity is wrong.
{% endhint %}

### What Dragino AirFlow-LN LoRaWAN duct air velocity sensor is — and what it is not

The Dragino AirFlow-LN is a **mains-powered LoRaWAN 1.0.3 Class A air-velocity sensor for ducts, HVAC plant and ventilation systems**. Its sensing element is a thermal mass-flow anemometer integrated with a fixed 4–20 mA duct transmitter; the node digitises that current and sends it to the server, where the **payload decoder converts current to metres per second**. If the decoder range differs from the range selected on the device, the payload remains valid but every velocity is scaled wrongly.

**Why it shares the PS-LB-NA page.** §1.2 calls the AirFlow-LN a hardware variant of the PS-LB-NA analogue sensor: the same core firmware, a fixed onboard transmitter and purpose-built decoding for duct velocity. The generic pressure, pH and flow examples elsewhere in the inherited documentation do not turn this product into a general multi-sensor node. For an AirFlow-LN installation, the useful channel is the integrated transmitter and the range selected by DIP switch and probe code.

**What is and is not in the box.** The node is powered by a charging power board and 12 V DC adapter, with a 7–60 V input range quoted for the board. It has a button, LED, BLE 5.1 configuration, wireless OTA and inherited screw terminals. It is **not** a battery sensor and does not measure temperature, humidity or pressure itself. The installer must keep three settings aligned: the DIP-switch range, the probe-model word (`0301` 0–5, `0302` 0–10, `0303` 0–30 m/s) and the decoder scale. The manual also shows a 0–20 m/s DIP position without a matching probe code, a gap discussed later. Record all three before the duct is closed.

### Variant, probe and order-code matrix

The AirFlow-LN is one hardware family with a regional band suffix and a factory-selected velocity range. There is no battery variant and no separate probe SKU.

| Item                  | Order code and range         | What it is                                                                                       | Notes for ordering                                                                                            |
| --------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| AirFlow-LN            | `AirFlow-LN-XX-YY`           | LoRaWAN duct air-velocity sensor with fixed 4–20 mA transmitter, charging board and 12 V adapter | `XX` = AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470; `YY` = 0–5, 0–10 or 0–30 m/s                 |
| Factory range         | `YY`                         | Velocity range set before shipment                                                               | State it on the order; field changes require the internal DIP switch, `AT+PROBE` and decoder to move together |
| 0–20 m/s DIP position | no order suffix              | Internal DIP setting shown in §1.11                                                              | No probe-model code is listed for 0–20 m/s; confirm with Dragino before relying on it                         |
| 12 V DC adapter       | included in the architecture | Powers the charging board                                                                        | §8 does not print the plug type or a separate adapter SKU                                                     |
| Mounting hardware     | not itemised                 | Duct probe and housing                                                                           | No bracket SKU appears in the page                                                                            |

§1.3 lists eight bands and §2.5 says each band uses a different firmware image, so changing region means changing firmware, not only a server setting. The FPort 5 band byte is longer than the order list and adds KZ865, RU864, AS923-1/2/3 and MA869; read the actual status byte. Probe codes are `0301` = 0–5 m/s, `0302` = 0–10 m/s, `0303` = 0–30 m/s and `0000` = initial no-range state. There is no documented code for 0–15 or 0–20 m/s even though §1.11 shows DIP pictures for both. The generic PS-LB-NA terminals exist on the board, but §1.2 says the 4–20 mA input is pre-wired for the duct transmitter; do not plan a second analogue probe without written confirmation.

### Official specifications

Specifications from §1.3–§1.9, §2.1 and §2.5. Where the manual omits a value, the table says so rather than borrowing it from another PS-LB-NA variant.

| Parameter                          | Value                                                                  | Source            |
| ---------------------------------- | ---------------------------------------------------------------------- | ----------------- |
| Protocol                           | LoRaWAN 1.0.3, Class A, OTAA by default                                | §1.3, §2.1        |
| Bands                              | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865                 | §1.3, §7.1        |
| Frequency / radio                  | 862–1020 MHz; +22 dBm max; −139 dBm sensitivity                        | §1.4              |
| MCU / memory                       | 48 MHz ARM, 256 KB flash, 64 KB RAM                                    | §1.4              |
| Supply                             | Charging board 7–60 V; 12 V DC adapter; internal rail 2.5–3.6 V        | §1.4              |
| Current                            | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm               | §1.4              |
| Operating temperature              | −40…85 °C (electronics)                                                | §1.4              |
| Air velocity                       | Thermal anemometer, 4–20 mA transmitter                                | §1.3, §1.11       |
| Range options                      | 0–5, 0–10, 0–30 m/s in §1.3; 0–10/15/20/30 m/s in §1.1 and §1.11       | §1.1, §1.3, §1.11 |
| Probe codes                        | `0301` 0–5, `0302` 0–10, `0303` 0–30 m/s; no 0–20 code                 | §2.3.4            |
| Uplink interval                    | 20 min default; `AT+TDC` in milliseconds                               | §2.1, §3.3.1      |
| Status model byte                  | `0x16`                                                                 | §2.3.1            |
| Datalog                            | 11 bytes/record on FPort 3; US915 DR0 1, DR1 4, DR2 11, DR3 22 entries | §2.6.5            |
| BLE / OTA                          | Bluetooth v5.1; wireless OTA update                                    | §1.3, §1.9        |
| Enclosure IP / accuracy / response | not published on the AirFlow-LN page                                   | —                 |

The 12 V supply is external; 2.5–3.6 V is the internal rail. The charging board accepts 7–60 V and the supplied adapter is 12 V. The 4–20 mA scale gives 0.3125 m/s per mA at 0–5 m/s, 0.625 at 0–10 and 1.875 at 0–30. The page gives probe drawings but no numerical insertion depth, thread, duct diameter, IP rating, velocity accuracy or response time in the extracted text; those are procurement questions.

### Specifications the manual does not publish

The AirFlow-LN page omits air-velocity accuracy, repeatability, zero drift, response time, minimum duct diameter and straight-run requirement. It shows probe drawings but states no insertion depth, thread size, housing ingress protection or sensing-element temperature limit. On the electrical side there is no 12 V input current under load, no isolation or surge rating, and no explanation of what the FPort 5 millivolt field measures on a mains-only unit. The datalog capacity and retention across power loss are not printed. §1.2 says `AT+PROBE` is not supported while §2.3.4 and §3.3.4 use it, and the 0–20 m/s DIP position has no probe code. Confirm these with Dragino before a specification depends on them.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook has one AirFlow-LN row. Prices are snapshots and VAT treatment differs; confirm band, velocity range and adapter plug before comparing quotes.

| Item       | IoT-Shop (EUR incl. VAT) | Antratek (EUR) | EXP-Tech (EUR excl. VAT) |
| ---------- | ------------------------ | -------------- | ------------------------ |
| AirFlow-LN | —                        | €166.54        | —                        |

Only Antratek lists the part, at **€166.54**. The sheet does not identify the ordered range or band, and has no row for a spare 12 V adapter or mounting kit. Because the unit is ordered as `AirFlow-LN-XX-YY`, confirm both suffixes with the seller. The absence of IoT-Shop and EXP-Tech rows is a workbook coverage gap, not evidence that those sellers never stock it.

### The official illustrations: what each figure shows

![Dragino AirFlow-LN duct air velocity sensor](https://wiki.dragino.com/assets/images/AirFlow-LN-c4573cb463047bca9992049dc6762d97.png)

_The AirFlow-LN duct probe and electronics housing, with the integrated thermal air-velocity transmitter. Source: Dragino AirFlow-LN §1.1._

![AirFlow-LN ACT button and LED behaviour](https://wiki.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18-df7048146f1bde6c8aa0e45cd4961a18.png)

_The ACT button table: 1–3 s sends an uplink and wakes BLE, >3 s activates and joins, and five presses deactivate the node. Source: Dragino AirFlow-LN §1.7._

![AirFlow-LN pin mapping](https://wiki.dragino.com/assets/images/1675072568006-274-dc4739db81de4d6b5a6c43ce2d887c96-dc4739db81de4d6b5a6c43ce2d887c96.png)

_Terminal map for the shared PS-LB-NA board, including IDC\_IN, VDC\_IN, IN1/IN2, interrupt and the switched 3.3 V, 5 V and 12 V outputs. Source: Dragino AirFlow-LN §1.8._

![AirFlow-LN probe mechanical drawing](https://wiki.dragino.com/assets/images/image-20250415140019-2-d77eac87989b7ec385eb78955e5397dd-d77eac87989b7ec385eb78955e5397dd.jpeg)

_Mechanical drawing of the duct probe; use it to plan the insertion depth and duct penetration. Source: Dragino AirFlow-LN §1.10._

![AirFlow-LN probe dimensions](https://wiki.dragino.com/assets/images/airflow-ln_probe_size-c71ff230f5f8debe8bc925655ae32f8a.png)

_The probe-side dimension drawing for the AirFlow-LN. Source: Dragino AirFlow-LN §1.10._

![AirFlow-LN DIP switch range selection](https://wiki.dragino.com/assets/images/airflow-bdace308f15aa377a3ddb66a1134a4de.png)

_The internal DIP switch positions for the 0–20, 0–30, 0–15 and 0–10 m/s ranges. Source: Dragino AirFlow-LN §1.11._

![AirFlow-LN network example with an LPS8v2 gateway](https://wiki.dragino.com/assets/images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20260804090606_15_16-510da231981f15d587356b78831b3957.png)

_The manual’s OTAA example uses an LPS8v2 LoRaWAN gateway connected to TTN v3. Source: Dragino AirFlow-LN §2.2._

![AirFlow-LN DevEUI label](https://wiki.dragino.com/assets/images/image-20230426083226-1-2d08515ad171ffeaa78fda6161717b08-2d08515ad171ffeaa78fda6161717b08.png)

_Each AirFlow-LN ships with a sticker carrying the default DevEUI and registration information. Source: Dragino AirFlow-LN §2.2._

![Creating the TTN application for AirFlow-LN](https://wiki.dragino.com/assets/images/1759972135260-919-96a6c682b59d37b1f618691e981bd080-96a6c682b59d37b1f618691e981bd080.png)

_Step 1 of the manual’s TTN v3 walk-through: create an application for the node. Source: Dragino AirFlow-LN §2.2._

![Configuring the AirFlow-LN application in TTN](https://wiki.dragino.com/assets/images/1759972210269-921-e6c9ce16c4038c4a56abc20b700f92f4-e6c9ce16c4038c4a56abc20b700f92f4.png)

_The application settings screen used by the manual’s OTAA example. Source: Dragino AirFlow-LN §2.2._

![Adding the AirFlow-LN end device in TTN](https://wiki.dragino.com/assets/images/1759972386236-999-7fdf89ec91bc06ffe2ac017b1bc64436-7fdf89ec91bc06ffe2ac017b1bc64436.png)

_Step 2: add the device to the application before entering the OTAA keys. Source: Dragino AirFlow-LN §2.2._

![Entering AirFlow-LN OTAA keys manually](https://wiki.dragino.com/assets/images/1759972420679-853-1f748c322aa82f1c3d9d28fd8e490a6a-1f748c322aa82f1c3d9d28fd8e490a6a.png)

_Step 3: choose manual end-device entry and paste the DevEUI, AppEUI and AppKey from the label. Source: Dragino AirFlow-LN §2.2._

### Packing list, range selection and installation

The reviewed §8 packing list contains the **AirFlow-LN LoRaWAN Analogue Sensor**. Package dimensions and weight are printed as blank fields (`mm` and `g`), so no shipping weight is available. The 12 V DC adapter and charging board are named as part of the power architecture, but the packing list does not itemise them or state the mains plug type; ask the distributor to confirm the regional adapter before dispatch.

**Range selection.** §1.11 says the unit can ship with a customer-specified range when requested at order time. Factory selection avoids opening the duct housing and keeps label, probe code and decoder aligned. To change range in the field, remove the four screws on the duct housing, select the DIP position for 0–20, 0–30, 0–15 or 0–10 m/s, reassemble carefully and then change `AT+PROBE` and the decoder to match. There is no 0–20 m/s probe code, so confirm that position with Dragino before using it.

**Installation.** Mount the probe through the duct wall with the sensing head in a representative airflow, clear of elbows, dampers and fan discharge; the manual does not publish a straight-run distance, so follow the site’s HVAC commissioning standard. Keep the cable away from variable-speed drive output cables, earth the housing as local code requires and leave the enclosure accessible for service. Connect the charging board and 12 V adapter, have an electrician make the AC connection, then check LED behaviour and FPort 5. Press ACT for 1–3 s to send an uplink and wake BLE, >3 s to activate and join, or five times to deactivate. Do not treat 5 µA sleep current as a battery-life rating for a mains-powered product.

### LoRaWAN payloads: FPort 2, 3, 5 and 7

The AirFlow-LN has four uplink ports with different layouts: **FPort 2** is the live 9-byte reading, **FPort 5** status, **FPort 3** an 11-byte datalog record and **FPort 7** a battery-plus-current-group frame. The live velocity is not a float: the payload carries a 4–20 mA current word and the decoder converts it using the active range.

### FPort 5 — device status (8 bytes, after join and on request)

| Bytes | 1            | 2                | 1              | 1        | 2            |
| ----- | ------------ | ---------------- | -------------- | -------- | ------------ |
| Field | Sensor model | Firmware version | Frequency band | Sub-band | Battery (mV) |

The model byte is `0x16` (same as PS-LB-NA), firmware `0x0100` means v1.0.0. Band codes are `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920 and `0x0E` MA869. Sub-band is `0x00–0x08` on AU915/US915, `0x0B–0x0C` on CN470 and `0x00` elsewhere. The last word is big-endian millivolts: `0x0B45` = 2885 mV. Request it with downlink `26 01`.

### FPort 2 — sensor value (9 bytes, every 20 min by default)

| Bytes | 2            | 2           | 2                              | 2                              | 1                           |
| ----- | ------------ | ----------- | ------------------------------ | ------------------------------ | --------------------------- |
| Field | Battery (mV) | Probe model | Current on IDC\_IN (mA × 1000) | Voltage on VDC\_IN (mV × 1000) | IN1 / IN2 / interrupt flags |

The current word is big-endian microamps: `0FA3` = 4003 → **4.003 mA**; the voltage word is millivolts: `138E` = 5006 → **5.006 V**. The probe word is `0301`, `0302` or `0303`. The flag byte carries IN1 bit 3, IN2 bit 2, interrupt level bit 1 and interrupt-packet status bit 0; the digital inputs tolerate at most 3.6 V. Convert velocity as `(mA − 4) × full_scale / 16`, clamped at zero: 12 mA gives 2.5 m/s on 0–5, 5.0 on 0–10 and 15.0 on 0–30. The manual prints a 0–10 m/s example but calls the span 30.0 m/s; the arithmetic above is the consistent one.

### FPort 7 — multi-current frame

A battery word followed by successive 2-byte current values. This comes from the inherited `AT+STDC` multiple-acquisition feature: several IDC samples are stored and sent together. On the fixed duct transmitter the live value is FPort 2; FPort 7 appears when `AT+STDC` is enabled. Decode the battery, then take the remaining words in pairs and apply the same current-to-velocity formula.

### FPort 3 — datalog record (11 bytes/entry)

| Bytes | 2           | 2              | 2                     | 1                     | 4              |
| ----- | ----------- | -------------- | --------------------- | --------------------- | -------------- |
| Field | Probe model | VDC input (mV) | IDC input (mA × 1000) | pin / interrupt flags | Unix timestamp |

The field order differs from FPort 2: **probe model first**, then voltage, current, flags and timestamp. The node packs as many entries as the data rate allows: in US915 DR0 = 1, DR1 = 4, DR2 = 11 and DR3 = 22. Poll with `31` + start + end + interval (5–255 s), for example `31 6788D9BF 6788DB63 05`; an empty window returns 11 zero bytes. Enable `SYNCMOD=1` and `PNACKMD=1` for the datalog. The flags byte also carries no-ACK and poll-reply indications; preserve raw hex because `0 m/s` can mean a real zero, a missing current loop, a wrong range or an empty poll.

### Configuration: AT commands, downlinks and ROC alarms

Configuration uses the shared PS-LB-NA UART command method, BLE 5.1 or LoRaWAN downlinks. The page does not repeat a dedicated USB-C procedure for AirFlow-LN. The main commands from §3 are:

| Function               | AT command                                | Downlink                  | Notes                                                             |
| ---------------------- | ----------------------------------------- | ------------------------- | ----------------------------------------------------------------- |
| Uplink interval        | `AT+TDC=60000`                            | `01` + 4-byte ms          | Default 20 min = 1,200,000 ms                                     |
| Reboot / factory reset | `ATZ` / `AT+FDR`                          | `04 FF` / `04 FE`         | Reboot keeps settings; FDR restores defaults                      |
| Probe model / range    | `AT+PROBE=0302`                           | `08 03 02`                | 0301 0–5, 0302 0–10, 0303 0–30 m/s                                |
| Interrupt mode         | `AT+INTMOD=2`                             | `06 02`                   | 0 off, 1 rising/falling, 2 falling, 3 rising                      |
| 3.3 V output           | `AT+3V3T=1000`                            | `07 …`                    | 0 normally open, 65535 normally closed; 0–360 s                   |
| Multi-sample uplink    | `AT+STDC=1,10,18`                         | `AE 01 02 58 12`          | Mode 1 VDC, 2 IDC, 3 both; applies after ATZ                      |
| Report-on-change       | `AT+ROC=1,60,3000,500`                    | `09 01 00 3C 0B B8 01 F4` | Mode 1 wave alarm; current µA, voltage mV                         |
| Threshold alarm        | `AT+ROC=3,60,0,3000,0,5000`               | `09 03 …`                 | Mode 3 below/above IDC/VDC                                        |
| INTMOD ROC mapping     | `AT+ROC=4,…`; `AT+MAPPING=1`              | `09 04 …`                 | Mode 4 since v1.2.7; mapping 0 off, 1 high enables, 2 low enables |
| Datalog print / clear  | `AT+PDTA=1,1`; `AT+PLDTA=10`; `AT+CLRDTA` | `A3 01`                   | Pages 1–416, last N records or clear                              |
| Calibration            | `AT+CALIBRATION=1005,1008`                | `0C …`                    | 1000 = 1.000 IDC/VDC trim                                         |
| Multi-TDC history      | `AT+MULTDCDATA=1,5`                       | `A7 …`                    | Upload IDC or VDC history for several periods                     |

**Datalog.** §2.6 requires `SYNCMOD=1` (default) and `PNACKMD=1`. The node sends confirmed uplinks, but when no ACK arrives it marks the record `NONE-ACK` rather than retransmitting immediately; after a later ACK it resends stored records at 10-second intervals. Set `AT+TIMESTAMP` where supported and check `AT+PDTA=?` before trusting a poll. Poll with `31` + 4-byte start + 4-byte end + 1-byte interval: `316788D9BF6788DB6305` covers 2025-01-16 10:04:47–10:11:47 at 5 s. Empty windows return 11 zeros. `AT+PDTA`/`AT+PLDTA` inspect records locally; `AT+CLRDTA` or `A3 01` clears flash.

**Alarm and calibration.** `AT+PROBE` and the DIP switch must agree. `AT+CALIBRATION` is a proportional trim, not a range change; ROC thresholds are microamps for IDC (`3000` = 3 mA) and millivolts for VDC (`500` = 500 mV). The ROC examples reuse generic IDC/VDC wording and mode 4’s parameter text is garbled, so test any alarm on the bench. `AT+ADR=0` is required before changing DR/TXP, and deferred settings need `ATZ`. Read back `AT+CFG` after configuration and compare FPort 5 model, firmware and band with the installed unit.

### Downloads and technical documents

| Resource                                           | Link                                                                              |
| -------------------------------------------------- | --------------------------------------------------------------------------------- |
| AirFlow-LN documentation                           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/airflow-ln/       |
| AirFlow-LN decoder                                 | https://github.com/dragino/dragino-end-node-decoder/tree/main/                    |
| PS-LB-NA / AirFlow shared AT and downlink commands | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/ |
| Dragino firmware and downloads                     | https://www.dragino.com/downloads/                                                |
| LoRaWAN OTA firmware update guide                  | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/   |
| Datalog and battery FAQ                            | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                      |

The AirFlow-LN shares the PS-LB-NA firmware and command set, so read the AirFlow page’s §1.2, §2.3.4 and §3.3.4 together with the linked decoder folder. The firmware and changelog are downloaded from the Dragino portal; §5 lists wireless OTA as the recommended update method and UART TTL as the wired alternative. The product is mains-powered, so the battery-life calculator is relevant to inherited PS-LB-NA applications rather than to a 12 V duct installation. Check that the decoder version matches the firmware because ROC, `AT+STDC` mode 3 and `AT+MAPPING` were added in successive 1.2.x releases.

### Frequently asked questions

**What does the AirFlow-LN measure?** A fixed 4–20 mA thermal air-velocity transmitter integrated into the duct probe. The payload carries current; the decoder converts it to metres per second using the active range.

**Which range should I order?** Choose 0–5 m/s for low-speed ventilation, 0–10 for general HVAC and 0–30 for high-velocity ducts, leaving headroom above normal velocity. The range is the `YY` order suffix and can be changed by internal DIP switch, but the manual gives no probe code for 0–20 m/s.

**Why is the speed scaled wrongly?** Decoder range, `AT+PROBE` and DIP switch disagree. `0301` = 0–5, `0302` = 0–10, `0303` = 0–30. Change all three together and test at a known current. The scale is `(mA − 4) × full_scale / 16`.

**What is the default interval?** 20 minutes (`AT+TDC=1200000`). Change it with `AT+TDC=<ms>` or downlink `01` plus four milliseconds; `AT+TDC=60000` is useful for commissioning.

**Which FPort should I decode?** FPort 2 is the live 9-byte frame, FPort 5 status, FPort 3 datalog and FPort 7 multiple-current groups. Branch on FPort: FPort 3 starts with probe model, not battery.

**How do I read a value on the bench?** Send an uplink with a 1–3 s ACT press, capture FPort 2 and divide the IDC word by 1000 to get mA before applying the range formula. Confirm power at the 12 V adapter and charging board first.

**Why does a mains unit report a battery field?** The PS-LB-NA status layout includes a millivolt word. §4 says no battery calculation is needed because the AirFlow-LN runs from 12 V. Treat the field as board/legacy status unless Dragino says what it samples.

**How do I poll the datalog?** Enable `SYNCMOD=1` and `PNACKMD=1`, send `31` + start + end + interval (5–255 s), and decode FPort 3 at 11 bytes per entry. Eleven zero bytes mean no records.

**Can I use `AT+PROBE`?** Use the AirFlow-LN codes `0301`, `0302` and `0303`; the inherited PS-LB-NA probe list does not apply. §1.2’s claim that the command is unsupported conflicts with §2.3.4 and §3.3.4.

**What power does it need?** A 12 V DC adapter through the charging board (7–60 V input). The 2.5–3.6 V rail and 5 µA sleep current are internal figures, not a battery-life claim.

**Can it measure temperature or humidity?** No. The integrated measurement is air velocity; the generic analogue examples in the shared PS-LB-NA pages are not additional AirFlow-LN sensor features.

**Why is the LED dark?** Check the 12 V supply first. Press ACT 1–3 s for an uplink and BLE, >3 s to activate and join, or five times to deactivate. The solar-panel FAQ paragraph is inherited from another model.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino AirFlow-LN LoRaWAN duct air velocity sensor is a LoRaWAN 1.0.3 **Class A** duct air-velocity sensor. It samples and uplinks on its configured interval and opens its receive windows only after a transmission, so a downlink-based configuration change waits for the next uplink.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino AirFlow-LN LoRaWAN duct air velocity sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `airflow-ln-hvac`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The AirFlow-LN is a mains-powered product: connect the supplied 12 V DC adapter (or a 7–60 V supply to the charging power board) before expecting any LED or radio response. It is not a battery node, and the manual does not describe a battery-pack option.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

AirFlow-LN uses FPort 5 for device status, FPort 2 for the 9-byte sensor-value frame, FPort 3 for each 11-byte datalog record and FPort 7 for a battery-plus-multiple-current frame. The decoder must branch on FPort: the same two-byte current word is a live reading on FPort 2 and a stored record on FPort 3. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default period for each uplink is 20 minutes (`AT+TDC=1200000` ms); the manual’s AT examples also show `AT+TDC=60000` for a 60-second test interval. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The AirFlow-LN is **not a battery node**. §4 states plainly that because it runs from an external 12 V DC supply through a charging power board, there is no battery-life calculation to perform: while 12 V is present, the node operates. The power data still matters for the installer: sleep current is 5 µA at 3.3 V, transmit current is 125 mA at +20 dBm or 82 mA at +14 dBm, the internal rail is 2.5–3.6 V and the charging board accepts 7–60 V. For a 20-minute uplink interval there are 72 transmissions a day; at one second per transmission and 125 mA the radio would draw about `72 × 1 × 125 / 3600 = 2.5 mAh/day`, which is negligible at the 12 V adapter and irrelevant to a run-time estimate. The real design question is whether the 12 V supply is backed up, not how large a cell would be.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The +22 dBm and −139 dBm figures are Dragino’s published radio specifications for the AirFlow-LN. The node is powered from the 12 V DC adapter and charging power board, so the usual coin-cell or Li-SOCl₂ battery arithmetic does not govern run time: availability is set by mains power, adapter polarity and the state of the charging board. The 2.5–3.6 V and 5 µA figures describe the internal low-voltage rail and sleep state, not a user-replaceable cell. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Because AirFlow-LN is a Class A radio on mains power, the practical link question is not battery life but installation RF: the duct housing, metal HVAC plenum and nearby VSD cabling all affect the antenna. Keep the unit outside a fully screened metal enclosure or fit an external antenna where the model provides one, and confirm the regional band loaded in FPort 5 before blaming the network server.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

Use a regulated 12 V DC adapter with the correct polarity and current headroom for the charging board and transmitter. Keep the 7–60 V charger input isolated from the low-voltage terminals, protect the cable entry from strain and moisture, and earth the duct housing as local code requires. The node is Class A and needs no battery; if a site needs ride-through during mains loss, add an external UPS on the 12 V adapter rather than a cell across the internal rail. Measure the 12 V input current on site because the manual does not publish the transmitter loop or heater draw separately. Confirm the adapter plug type and pigtail length with the distributor.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                                                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 (air velocity, current and voltage), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                                                 |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                                      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                                                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                                      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                                                  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                                             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                                                    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                                                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino AirFlow-LN LoRaWAN duct air velocity sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The AirFlow-LN is mains-powered and does **not** use a user battery in normal operation. Connect only the specified 12 V DC adapter or a 7–60 V supply to the charging power board, observe polarity and keep the 12 V wiring separated from the low-voltage 3.3 V/5 V terminals. Do not fit a coin cell or Li-ion pack to the internal rail, and do not assume the FPort 5 millivolt field means the unit is designed to run from a battery. If the building has no backed-up supply, use an external UPS on the adapter and label it as part of the installation. Isolate mains before working on the adapter and have the final AC connection made by a competent electrician.

### Deployment scenarios

#### HVAC supply-air monitoring in a commercial building

Mount the probe in a straight section of supply duct, connect the 12 V adapter and charging board, and select the range that keeps normal operation in the middle of 4–20 mA. Register the unit as OTAA Class A, send downlink `26 01` for status, and decode FPort 2 current with the range stored in the asset record. **Verify:** the probe-model word matches `AT+PROBE`, the decoder uses the same full scale, and a handheld vane reading at the same insertion point agrees within the site’s commissioning tolerance.

#### Fan or damper feedback using report-on-change

Use `AT+ROC=1,60,3000,500` to check the current every 60 seconds and send an ROC uplink when the 4–20 mA signal changes by more than 3 mA. Keep the periodic 20-minute uplink as the heartbeat and route the ROC flag to a fan-running or damper-open indication rather than to a velocity trend. **Verify:** forcing the fan off drops the current below 4 mA and produces the expected alarm/ROC uplink, and the regular uplink resumes when the fan returns.

#### Datalog backfill after a gateway outage

Enable `SYNCMOD=1` and `PNACKMD=1`; while the gateway is down the node marks unacknowledged records and stores them. When the network returns, poll the outage window on FPort 3 and check the first bytes are probe model, not battery. **Verify:** a polled entry matches the live FPort 2 reading at the same timestamp, the batch size follows the data rate, and an empty window is rejected as all zeros.

#### Calibration bench check before duct installation

Before closing the duct, put the probe in a known flow bench, read FPort 2 at several currents, and compare the decoded velocity against the reference. Use `AT+CALIBRATION` only after confirming that the error is in the analogue path rather than the decoder range. **Verify:** 4 mA decodes to 0 m/s, 12 mA to half scale and 20 mA to full scale, with the probe code and decoder version recorded for the test.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino AirFlow-LN LoRaWAN duct air velocity sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                       | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                                                               |
| --------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No LED or uplink after power-up               | No 12 V supply, adapter not seated, charging board not powered                           | Check 12 V at the adapter and charging board; press ACT >3 s to activate; confirm the band image                                                                                                                                                                                                  |
| Join requests but no Join Accept              | Wrong band suffix or keys; gateway on another frequency plan                             | Read the label and FPort 5 band byte; re-enter DevEUI/AppEUI/AppKey; confirm gateway region                                                                                                                                                                                                       |
| Air velocity reads 0 m/s with a valid current | 4 mA offset, probe blocked, or decoder range missing                                     | Check FPort 2 current word; clean the probe; confirm `AT+PROBE` and decoder full scale                                                                                                                                                                                                            |
| Velocity is a constant multiple of expected   | Decoder assumes a different range from `AT+PROBE`/DIP                                    | Match 0301/0302/0303 and the DIP position; recalculate 0.3125/0.625/1.875 m/s per mA                                                                                                                                                                                                              |
| `AT+PROBE=0302` rejected                      | Firmware older than the AirFlow-LN probe-code feature or inherited PS-LB-NA command path | Confirm firmware via FPort 5; upgrade from the Dragino portal; check §3.3.4                                                                                                                                                                                                                       |
| Datalog poll returns 11 zero bytes            | Empty time window or timestamps not in Unix seconds                                      | Widen the window; confirm start/end encoding; treat all-zero as no record                                                                                                                                                                                                                         |
| Datalog count empty                           | `SYNCMOD` or `PNACKMD` off; no confirmed uplink yet                                      | Set `SYNCMOD=1`, `PNACKMD=1`, join and complete a confirmed exchange                                                                                                                                                                                                                              |
| ROC alarm never fires                         | `AT+ROC` mode or units wrong; deferred setting not rebooted                              | Re-check µA/mV thresholds; send `ATZ`; test with `AT+ROC=?`                                                                                                                                                                                                                                       |
| FPort 5 battery field looks low               | Status layout inherited from PS-LB-NA; unit is mains-powered                             | Confirm 12 V supply; ask Dragino what the field samples before treating it as a cell                                                                                                                                                                                                              |
| Cannot modify DR/TXP                          | ADR is enabled                                                                           | Set `AT+ADR=0` first, then `AT+DR` and `AT+TXP`                                                                                                                                                                                                                                                   |
| No uplink and no gateway traffic              | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                               |
| Join Requests visible but no Join Accept      | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                                              |
| Joined, but no sensor payload                 | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2 (air velocity, current and voltage), with status on 5; attach the product decoder; request status with downlink `26 01`, which returns the 8-byte FPort 5 frame; the AirFlow-LN sensor model byte is `0x16`, the same model code used by PS-LB-NA |
| Payload decodes to zero or impossible values  | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                                             |
| Battery reading falls quickly                 | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                                |
| Downlink never arrives                        | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                                   |
| Reading is plausible but drifts               | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                                          |
| Configuration lost after reboot               | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                                 |
| Water ingress or condensation                 | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                                     |
| Device will not respond to ACT                | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                                |

### References and validation

This page was written from the Dragino Documentation Center article **AirFlow-LN** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/airflow-ln/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino AirFlow-LN LoRaWAN duct air velocity sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the AirFlow-LN manual.** These are reproduced inconsistencies; where a setting is affected, the safer reading is given.

* **`AT+PROBE` contradiction.** §1.2 says the AirFlow-LN “does not support user-selectable probe types via AT+PROBE”, yet §2.3.4 and §3.3.4 define `AT+PROBE=0301/0302/0303` for range selection. Treat the range codes as valid and test the command on the actual firmware.
* **Range list mismatch.** §1.1 says 0–10/15/20/30 m/s, §1.3 lists 0–5/0–10/0–30, §1.11 shows DIP positions for 0–10/15/20/30 and §2.3.4 defines codes only for 5/10/30. There is no documented 0–15 or 0–20 probe code.
* **Span typo.** §2.3.5’s worked 0–10 m/s example calls the span “30.0 m/s”. The correct span is 10 m/s, giving 0.625 m/s per mA.
* **Interrupt pin name.** §2.3.7 says the old board uses `INT` and SIB V1.3 uses `GPIO_EXTI`, while the heading mixes `IN1&IN2&INT`. Confirm the terminal on the board revision.
* **Datalog example mismatch.** §2.6.5 prints entries unspaced and its prose adds a `water_deep` field absent from the AirFlow-LN table. Decode by byte offsets, not the prose list.
* **Packing list blanks.** §8 leaves dimensions and weight as bare `mm` and `g`, and does not list the 12 V adapter even though the power section says it is part of the product.
* **Solar-panel FAQ.** §6.1 asks about a solar-panel model and battery protection; AirFlow-LN is mains-powered and has neither. The paragraph is inherited.
* **External-sensor chapter.** §1.5 lists pressure, pH and other probes, but §1.2 says the 4–20 mA input is pre-wired for the duct transmitter. Do not plan an arbitrary probe without written confirmation.

The page also omits IP rating, velocity accuracy, response time, probe thread/insertion dimensions in text and an explanation of the FPort 5 battery field on a mains-only unit; these are procurement questions, not contradictions.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
