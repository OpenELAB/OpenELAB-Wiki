---
description: >-
  Dragino S31 and S31B LoRaWAN temperature and humidity sensor guide: SHT31
  probe versions, FPort 2 and FPort 3 payload decoding, datalog, alarm
  thresholds, two-point calibration, battery life, AT comma
keywords:
  - Dragino S31
  - S31B temperature humidity sensor
  - S31-LB
  - S31B-LB
  - S31 payload decoder
  - S31 SHT31 probe
  - S31 datalog
  - S31 alarm settings
  - S31 two point calibration
  - S31 battery life
  - S31 AT commands
  - S31 downlink
  - S31B vs S31
  - LoRaWAN temperature humidity sensor
  - Dragino S31 troubleshooting
---

# Dragino S31 / S31B-LB/LS LoRaWAN Temperature and Humidity Sensor: Specs, Payload and Setup

{% hint style="info" %}
**Exact model and probe naming.** This page covers the **Dragino S31-LB/LS** (SHT31 probe on a 3 m cable) and **S31B-LB/LS** (the same SHT31 probe installed inside the device) LoRaWAN temperature and humidity sensor family, which Dragino also calls the **S31x-LB/LS** series. The order format is **S31-LB-XX / S31B-LB-XX** or **S31-LS-XX / S31B-LS-XX**, where `XX` is the regional band (`EU868`, `US915`, `AU915`, `AS923`, `KR920`, `IN865`, `CN470` or `EU433`) and `LB`/`LS` selects the lithium primary cell or the solar plus Li-ion version. Retailer strings differ for the same idea: Antratek lists `S31-LB-EU868` and `S31B-LB-EU868`, while EXP-Tech uses its own code `EXP-R51-204` for the solar S31-LS. The workbook also shows `S31-LB2`, `S31B-LE` (LoRaWAN with an E-Ink display), `S31-CB`, `S31-CB2`, `S31-CS`, `S31-NB`, `S31B-CB`, `S31B-FE`, `S31B-NB` (NB-IoT/LTE-M radios) and `S31-KS-GE` / `S31B-KS-GE` (LTE Cat-1). Those are sibling products with their own manuals and payloads, not options on this page. Confirm the exact suffix and band with the reseller before ordering.
{% endhint %}

### What the S31/S31B is — and what it is not

The S31/S31B is a battery-powered **LoRaWAN 1.0.3 Class A temperature and humidity end node**. Its sensing element is a Sensirion **SHT31**, which Dragino describes as fully calibrated, linearised and temperature compensated, fixed inside a waterproof anti-condensation casing. The enclosure carries a tri-colour status LED, an ACT button, a BLE 5.1 interface for configuration and a wireless OTA update path. Each unit ships pre-loaded with OTAA keys, joins automatically after activation and then uplinks on a 20-minute default interval. It is powered either by an 8500 mAh Li-SOCl₂ pack (LB) or by a solar panel with a 3000 mAh Li-ion cell (LS); Dragino designs both for long-term use of up to several years.

The distinction between the two letters is mechanical, not electrical. The **S31** puts the SHT31 on a **3-metre cable probe**, so the sensing element can sit in the air you care about while the radio stays where the signal is best. The **S31B** installs the **same probe inside the device**, which removes the cable, the gland and the risk of a cut lead, and is the simpler choice when the enclosure itself can be placed in representative air. Radio, payload layout, datalog, alarm behaviour and configuration commands are shared across both.

It is **not** a LoRaWAN gateway, a cellular sensor, a mains-powered instrument or a logger with a local display. It has no Wi-Fi backhaul, no Ethernet port and no relay output. The NB-IoT/LTE-M `CB`, `CB2`, `CS`, `NB` and `FE` variants and the LTE Cat-1 `KS-GE` variants use different radios and cannot be commissioned with LoRaWAN keys. The `S31B-LE` adds an E-Ink display and `S31-LB2` is a separately documented LoRaWAN variant; do not apply this page's payload decoder to either without checking the exact manual.

### Variant and probe matrix

| Model or bundle                         | Sensing element                   | Power                                      | Notes for ordering                                                                 |
| --------------------------------------- | --------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------- |
| `S31-LB`                                | SHT31 on a 3 m cable probe        | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520 pack) | The probe is external, so the radio can be mounted away from the measurement point |
| `S31B-LB`                               | SHT31 installed inside the device | 8500 mAh Li-SOCl₂                          | Best when the enclosure can sit in representative air; no cable to protect         |
| `S31-LS`                                | SHT31 on a 3 m cable probe        | Solar panel + 3000 mAh Li-ion              | Outdoor long-life variant; needs light, not shade                                  |
| `S31B-LS`                               | SHT31 installed inside the device | Solar panel + 3000 mAh Li-ion              | Solar version of the flat-mounted sensor                                           |
| `S31B-LE`                               | SHT31 with an E-Ink display       | Separate product                           | LoRaWAN, but a different manual and display payload                                |
| `S31-LB2`                               | Temperature and humidity          | Separate product                           | Different LoRaWAN variant listed by Antratek; confirm its manual                   |
| `S31-CB`, `S31-CB2`, `S31-CS`, `S31-NB` | Temperature and humidity          | NB-IoT / LTE-M                             | Cellular; not LoRaWAN, not covered by this page                                    |
| `S31B-CB`, `S31B-FE`, `S31B-NB`         | Temperature and humidity          | NB-IoT / LTE-M                             | Cellular siblings, `FE` with a display                                             |
| `S31-KS-GE`, `S31B-KS-GE`               | Temperature and humidity          | LTE Cat-1, solar                           | Different radio again; not LoRaWAN                                                 |

### Official specifications

| Parameter                        | Official value from the reviewed Dragino manual                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN protocol                 | LoRaWAN v1.0.3, Class A, OTAA by default; default uplink interval 20 minutes                                              |
| Regional bands                   | CN470, EU433, KR920, US915, EU868, AS923, AU915 and IN865; each band uses its own firmware image                          |
| LoRa output and sensitivity      | Up to +22 dBm; receiver sensitivity down to −139 dBm                                                                      |
| Temperature range                | −40 to +80 °C; resolution 0.1 °C; long-term drift <0.03 °C/year                                                           |
| Temperature accuracy             | ±0.2 °C, quoted as "0–90 °C" even though the stated range stops at 80 °C                                                  |
| Humidity range                   | 0 to 99.9 %RH; resolution 0.01 %RH; accuracy ±2 %RH (0–100 %RH); drift <0.25 %RH/year                                     |
| Sensing element                  | Sensirion SHT31 in a waterproof anti-condensation casing                                                                  |
| Supply and operating temperature | Built-in battery 2.5–3.6 V; operating temperature −40 to 85 °C                                                            |
| Battery (LB)                     | 8500 mAh Li-SOCl₂; self-discharge <1 % per year at 25 °C; max continuous current 130 mA; max boost 2 A for 1 second       |
| Battery (LS)                     | Solar panel plus 3000 mAh rechargeable Li-ion cell                                                                        |
| Sleep and transmit current       | 5 µA at 3.3 V in sleep; 125 mA at 20 dBm and 82 mA at 14 dBm when transmitting                                            |
| Configuration                    | BLE 5.1 (active only after a button press or power-on, off after 60 s idle), AT commands, LoRaWAN downlinks, wireless OTA |
| Packing data                     | The official packing section prints the unit labels but leaves the size and weight fields blank                           |
| Enclosure                        | Features list loops, connector and probe details are shown as figures; the page does not print a numeric IP rating        |

### Specifications the manual does not publish

| Item                                                 | Status in the reviewed Dragino documentation                                                                                          |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Enclosure IP rating and material                     | Not stated numerically on the S31x page; the probe is described as a waterproof anti-condensation casing, not a rated immersion probe |
| Device and package dimensions, weight                | The packing section prints "Device Size: cm", "Weight: g" and "Package Size: cm" with no values                                       |
| Battery-life table per spreading factor              | Not printed on the product page; Dragino links a separate battery-life guide and test-report folder                                   |
| Response time and self-heating of the SHT31          | Not published on this page; the SHT31 datasheet is the place to look                                                                  |
| Cable and connector specifications for the 3 m probe | Not tabulated; the probe is shown in the mechanical figure only                                                                       |
| Firmware version installed at shipment               | Not guaranteed by the manual; read it with the status downlink after commissioning                                                    |
| Static PDF datasheet URL                             | The Documentation Center has a per-page PDF print action; there is no stable static PDF link to cite                                  |

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 23 S31/S31B rows across IoT-Shop, Antratek and EXP-Tech. Only a minority are LoRaWAN sensors; the rest are cellular siblings. The table below shows representative listings, not every regional SKU. Antratek publishes both included and excluded VAT; EXP-Tech and IoT-Shop each publish one price in the workbook. No currency conversion is applied.

| Retailer | SKU in the workbook                                  | Price as collected              | Official reading                  | Assessment                                                                 |
| -------- | ---------------------------------------------------- | ------------------------------- | --------------------------------- | -------------------------------------------------------------------------- |
| EXP-Tech | `S31-LB-EU868`                                       | €45.8 excl. VAT                 | S31-LB, external 3 m probe        | Base LoRaWAN unit; consistent with the order code                          |
| Antratek | `S31-LB`                                             | €63.01 incl. / €52.95 excl. VAT | S31-LB                            | Same product, higher listed price than EXP-Tech                            |
| EXP-Tech | `EXP-R51-204` (S31-LS-EU868)                         | €52.1 excl. VAT                 | S31-LS solar, external probe      | Retailer code, not a Dragino part number; still the LoRaWAN LS unit        |
| Antratek | `S31-LS-EU868`                                       | €68.96 incl. / €57.95 excl. VAT | S31-LS                            | Consistent; confirm the solar panel is in the box                          |
| Antratek | `S31B-LB-EU868`                                      | €61.82 incl. / €51.95 excl. VAT | S31B-LB                           | Consistent; the S31B variant                                               |
| EXP-Tech | `S31B-LB-EU868`                                      | €45.8 excl. VAT                 | S31B-LB                           | Same price as the S31-LB at this retailer                                  |
| EXP-Tech | `S31B-LS-EU868`                                      | €51.3 excl. VAT                 | S31B-LS                           | Solar S31B                                                                 |
| Antratek | `S31-LB2-EU868`                                      | €71.34 incl. / €59.95 excl. VAT | `S31-LB2`                         | A different LoRaWAN variant; check its manual before assuming S31 payloads |
| Antratek | `S31B-LE-EU868`                                      | €83.24 incl. / €69.95 excl. VAT | `S31B-LE` with display            | Display version; separate manual                                           |
| IoT-Shop | "Dragino S31 Temperature & Humidity Outdoor"         | €59.38 incl. VAT                | S31, no SKU printed               | Ask the reseller whether this is the LB or LS unit and which band          |
| IoT-Shop | "Dragino S31B Outdoor Temperature & Humidity Sensor" | €59.38 incl. VAT                | S31B, no SKU printed              | Same caveat; the S31B has the probe inside the enclosure                   |
| Antratek | `S31-CB-GE`                                          | €84.43 incl. / €70.95 excl. VAT | NB-IoT/LTE-M sibling              | Not LoRaWAN; do not order it for a LoRaWAN network                         |
| Antratek | `S31-CS-GE`                                          | €90.38 incl. / €75.95 excl. VAT | Solar NB-IoT/LTE-M sibling        | Not LoRaWAN                                                                |
| Antratek | `S31-NB-GE`                                          | €72.53 incl. / €60.95 excl. VAT | NB-IoT sibling                    | Not LoRaWAN                                                                |
| Antratek | `S31B-FE-GE`                                         | €95.14 incl. / €79.95 excl. VAT | NB-IoT/LTE-M sibling with display | Not LoRaWAN                                                                |
| EXP-Tech | `S31-KS-GE`                                          | €74.9 excl. VAT                 | LTE Cat-1 sibling                 | Not LoRaWAN; solar LTE Cat-1                                               |
| EXP-Tech | `S31B-KS-GE`                                         | €73.3 excl. VAT                 | LTE Cat-1 sibling                 | Not LoRaWAN                                                                |

The pattern in the workbook is that the LoRaWAN `-LB` and `-LS` rows sit in the €45–€70 range while the cellular `CB`, `CS`, `NB`, `FE` and `KS` rows overlap that range and sometimes undercut it. Price alone therefore cannot tell you which radio is inside; read the suffix. Where a retailer gives no manufacturer SKU, treat the listing as a bundle until the reseller confirms the order code, band and power option.

### The official illustrations: what each figure shows

![S31/S31B ACT button and LED indicator locations](https://wiki.dragino.com/assets/images/image-20250416143859-1-b3c9824e8356512944b9f193085713f1.jpeg)

_Button and LED layout. The tri-colour LED reports the ACT gestures: 1–3 s sends a test uplink with a blue blink and wakes BLE; more than 3 s activates and starts OTAA with five fast green blinks; five presses deactivate with a red LED. Source: Dragino Documentation Center, S31x-LB/LS §1.5._

![S31B-LB/LS hardware variant with the SHT31 probe installed inside the enclosure](https://wiki.dragino.com/assets/images/image-20240104165338-9-5221cb2536ff8393f01f9ee7d7cbc6c9.png)

_Hardware variants. Dragino's own table lists the S31-LB/LS as "1 x SHT31 probe, cable length 3 metres" and the S31B-LB/LS as "1 x SHT31 probe installed in device". Everything except this mechanical arrangement is shared. Source: Dragino Documentation Center, S31x-LB/LS §1.8._

![Mechanical drawing for the S31 LB enclosure](https://wiki.dragino.com/assets/images/image-20250409174350-1-e6e56b78bcb05075557071467f960d2e.jpeg)

_Mechanical drawing of the LB enclosure. The figure gives the mounting and gland arrangement, but the packing section leaves the size and weight fields blank, so do not quote a dimension from the drawing without checking the current revision. Source: Dragino Documentation Center, S31x-LB/LS §1.9.1._

![Unix timestamp field used by the S31 uplink payload](https://wiki.dragino.com/assets/images/image-20250328173339-5-822947aeec7dea2a3dfd099fb9edabf5.jpeg)

_The payload carries a four-byte Unix timestamp between the battery word and the flag byte. That timestamp is only meaningful once the node has received a valid DeviceTimeAns from a LoRaWAN 1.0.3 network server; otherwise the node falls back to its internal clock. Source: Dragino Documentation Center, S31x-LB/LS §2.5.3._

![S31/S31B temperature and humidity alarm workflow](https://wiki.dragino.com/assets/images/image-20230524110125-3-d4f2365d251ab5ae75dae19f8b25437d.png)

_Alarm workflow. When the alarm mode is enabled, the node samples at its alarm-check interval and sends an uplink when a threshold is crossed; the alarm flag in the flag byte tells the decoder that the frame is an alarm message rather than a periodic reading. Source: Dragino Documentation Center, S31x-LB/LS §2.6._

### Package contents, packing and the ACT button

The official packing list names one S31x-LB or S31x-LS LoRaWAN temperature and humidity sensor; for the S31 variants the 3 m SHT31 probe is part of the assembly. The packing section prints the labels "Device Size: cm", "Device Weight: g", "Package Size / pcs: cm" and "Weight / pcs: g" with no numbers behind them, so this page cannot quote a shipping weight. Check the box for the correct band label and, on an LS unit, the solar panel.

The button and LED behaviour is the commissioning contract:

| ACT action         | What the manual says happens                   | What to expect                                                                                                                                             |
| ------------------ | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–3 s press        | Send an uplink if the sensor is already joined | Blue LED blinks once; the BLE module is active at the same time and can be connected                                                                       |
| Hold more than 3 s | Activate the device                            | Green LED fast-blinks five times, the node enters OTA mode for 3 seconds and then starts joining; green LED is solid for 5 seconds after a successful join |
| Five presses       | Deactivate the device                          | Red LED solid for 5 seconds; the node returns to deep sleep mode                                                                                           |

The shipping state is deep sleep. A new node that shows no join traffic has usually not been activated rather than failed: hold ACT for more than 3 s and watch for the green pattern. BLE is only active after a button press, an activation or a power-on, and it shuts down again after 60 seconds without a connection, so plan the configuration session rather than leaving the phone searching.

### Uplink payload: FPort 2 and worked decoding

The normal sensor payload is **11 bytes on FPort 2**. Unlike the LHT65N family, the S31 puts a four-byte Unix timestamp immediately after the battery word, so the flag byte, temperature and humidity are shifted four bytes later. Decoders written for the LHT65N will therefore decode an S31 frame into nonsense unless the byte map is changed.

| Offset | Length  | Field                         | Decode                                                                                                                     |
| ------ | ------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2 bytes | Battery                       | Unsigned 16-bit big-endian millivolts; the manual's examples are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV                 |
| 2–5    | 4 bytes | Unix timestamp                | Unsigned 32-bit seconds since 1970-01-01 UTC, filled from the last successful time synchronisation                         |
| 6      | 1 byte  | Alarm flag, MOD and PA8 level | bit0 = alarm message; bit7 = level of the PA8 pin; bits 2–6 hold MOD, where `0x31` marks a reply to an alarm-settings poll |
| 7–8    | 2 bytes | Temperature                   | Signed 16-bit big-endian, divide by 10, in °C; `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C                                     |
| 9–10   | 2 bytes | Humidity                      | Unsigned 16-bit big-endian, divide by 10, in %RH; `0x0197` = 40.7 %RH                                                      |

**Worked decode.** The manual gives the field examples separately rather than one complete frame, so take the documented values and assemble them: battery `0B 45`, timestamp `66 79 8E 20`, flags `00`, temperature `01 05`, humidity `01 97`. The battery word `0x0B45` is 2885 mV. The timestamp `0x66798E20` is 1719242272, which is 24 June 2024 15:17:52 UTC. The flag byte `0x00` has bit0 clear, so this is a normal periodic uplink and not an alarm; bit7 is clear and bits 2–6 are zero, so MOD is 1, a sampling uplink. The temperature `0x0105` is 261, divided by 10 gives 26.1 °C, and the humidity `0x0197` is 407, divided by 10 gives 40.7 %RH. Negative temperatures are two's-complement: `0xFF3F` is −193, so −19.3 °C.

**Status and datalog ports.** A downlink of `0x26 01` makes the node answer on **FPort 5** with a six-byte status frame: sensor model `0x0A` for the S31x family, a two-byte firmware version, a band code (`0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869), a sub-band byte (`0x00`–`0x08` for US915/AU915, `0x0B`–`0x0C` for CN470, `0x00` otherwise) and the battery voltage. Stored records come back on **FPort 3** as 11-byte entries: two ignored bytes, humidity, temperature, a flag byte, then the timestamp. The manual's example entry `00 00 02 36 01 10 40 64 6D 84 E1` decodes to humidity `0x0236` = 566 → 56.6 %RH, temperature `0x0110` = 272 → 27.2 °C, flag `0x40` (poll reply), and timestamp `0x646D84E1` = 1684899041 → 24 May 2023 03:30:41 UTC.

### Configuration, datalog and alarm features

The node is configured over BLE with AT commands, or remotely with LoRaWAN downlinks. The general Dragino commands cover the transmit interval and radio settings; the S31-specific commands are listed below. Downlink payloads are hex strings sent on FPort 1 unless a port is noted.

| Setting               | AT command                                     | Downlink form                                             | Practical note                                                                                            |
| --------------------- | ---------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Transmit interval     | `AT+TDC=...` (milliseconds)                    | Command `0x01` plus 3-byte seconds                        | Default is 20 minutes; `0100003C` sets 60 s                                                               |
| Temperature alarm     | `AT+SHTEMP=min,max` (0.1 °C units)             | `0x0C 01 lo hi`                                           | Minimum 0 means only the high limit is active, maximum 0 only the low limit; `0C 01 00 1E` is 0 and 30 °C |
| Humidity alarm        | `AT+SHHUM=min,max` (0.1 %RH units)             | `0x0C 02 lo hi`                                           | `0C 02 46 00` is 70 %RH with no low limit                                                                 |
| Alarm interval        | `AT+ATDC=...` (minutes)                        | `0x0D 00 1E` for 30 minutes                               | Shortest time between two alarm packets                                                                   |
| Read alarm settings   | `AT+...=?` queries                             | `0x0E 01`                                                 | Reply carries MOD `0x31`, which is how the decoder recognises an alarm-settings reply                     |
| Interrupt mode on PA8 | `AT+INTMOD=...`                                | `0x06` plus 3 bytes                                       | 0 off, 1 rising and falling, 2 falling, 3 rising                                                          |
| 5 V / PA8 output test | `AT+5VT=...`                                   | `0x07` plus 2 bytes                                       | `0701F4` sets 500; use it to check the auxiliary output, not as a sensor setting                          |
| Datalog poll          | `AT+PDTA=start,end`, `AT+PLDTA=n`, `AT+CLRDTA` | `0x31` + start(4) + stop(4) + interval(1)                 | `SYNCMOD=1` and `PNACKMD=1` are needed for reliable retrieval; clear test records afterwards              |
| Two-point calibration | `AT+2PCATEMP=R1,S1,R2,S2`, `AT+2PCALHUM=...`   | `0x0F 01 ...` for temperature, `0x0F 02 ...` for humidity | Four 16-bit values in 0.1 units; a query returns `0,0,0,0` when no correction is stored                   |
| Device status         | —                                              | `0x26 01`                                                 | Replies on FPort 5 with model, firmware, band, sub-band and battery                                       |

**Two-point calibration.** The S31 lets you correct the SHT31 reading with two reference points. `AT+2PCATEMP=R1,S1,R2,S2` takes the raw and reference values in 0.1 °C, for example `AT+2PCATEMP=0,5,500,498`, and its downlink is `0x0F 01` followed by the four values as big-endian 16-bit words. Humidity uses `AT+2PCALHUM=200,205,800,795` and `0x0F 02`. The manual's rules are worth respecting: the two reference values must not both be zero and must differ from each other, and a query (for example `AT+2PCATEMP=?`) returns `0,0,0,0` when no calibration is stored. Calibrate against a traceable reference in the same air stream, and record the values in the asset record.

**Datalog.** The S31x page describes the datalog mechanism but does not print a record count for this model; the sibling LHT65N manual quotes **3,328 records** for the same storage architecture, so treat that number as an indication rather than an S31 specification. The mechanism is to store the sample, mark it non-ACK when the network does not confirm it, and later resend the marked records once an ACK proves the link is back. Retrieval is the `0x31` poll with a start timestamp, stop timestamp and interval; the node answers on FPort 3 with as many 11-byte entries as the current data rate allows. In US915 the manual's example is one entry at DR0 (11 bytes), four at DR1 (44 bytes), eleven at DR2 and twenty-two at DR3. A poll that matches no records returns eleven zero bytes, which is not an error. Records only carry a valid timestamp after the DeviceTimeReq/DeviceTimeAns exchange has worked, so a LoRaWAN 1.0.3-or-newer server is a prerequisite.

**Alarm.** Temperature and humidity thresholds are stored in the node, together with a check interval and a minimum interval between alarm packets. When a reading crosses a threshold the node sends an uplink with bit0 of the flag byte set. Use the device alarm as a change detector and keep the server-side threshold as the authoritative record; confirm that recovery is reported, because an alarm flag describes the sample that was sent, not a latched state.

### Downloads and technical documents

| Resource                           | Link                                                                                                                                                                                                                       | Purpose                                                               |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Official S31x-LB/LS documentation  | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/s31-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/s31-lb/)                                                 | The source manual for every specification and command on this page    |
| Dragino payload decoder repository | [https://github.com/dragino/dragino-end-node-decoder/tree/main/S31-LB%26S31B-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/S31-LB%26S31B-LB)                                                           | Reference JavaScript decoder for the S31/S31B FPort 2, 3 and 5 frames |
| Dragino end-node decoder index     | [https://github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                                                                                 | Compare S31 with sibling products before selecting a decoder          |
| Dragino test-report folder         | [https://www.dropbox.com/sh/fis3g6nmhv0eokg/AAC6BcCZaX4BdqZkduUvZ3jIa?dl=0](https://www.dropbox.com/sh/fis3g6nmhv0eokg/AAC6BcCZaX4BdqZkduUvZ3jIa?dl=0)                                                                     | Manufacturer's frequency, power and test material                     |
| Battery-life guide                 | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/Battery_Analyze/DRAGINO_Battery_Life_Guide.pdf) | Dragino's own load model and battery assumptions                      |
| Dragino firmware/download area     | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                                                   | Current firmware and utilities; a browser User-Agent is required      |
| Dragino Documentation Center       | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                                                     | Product index and related end-node manuals                            |

The Documentation Center exposes a **Download PDF** print action on the article, but it does not publish a permanent static PDF URL. The official article is the citation target on this page. Several manual links point to Dropbox folders or GitHub trees rather than a single file; download the folder as a package and record the retrieval date with the asset.

### Frequently asked questions

**Should I order the S31 or the S31B?** The S31 if the air you must measure is not where the radio can be mounted — the 3 m cable lets the probe sit in the duct, chamber or canopy while the enclosure stays on a wall with good LoRaWAN coverage. The S31B if the enclosure itself can live in the measured air; it removes the cable from the design.

**What is the S31-LB2, and is it the same sensor?** No. `S31-LB2` is a separate LoRaWAN variant listed in the retailer workbook; the S31x page reviewed here documents the S31 and S31B only. Ask the reseller for the exact manual and payload before you write a decoder for it.

**Is the S31B-LE the same as the S31B?** No. The `-LE` adds an E-Ink display and has its own documentation. If a dashboard shows display fields, the node is probably an LE, not the S31B described here.

**Can the S31 probe be used in soil or water?** Dragino describes the SHT31 as fixed in a waterproof anti-condensation casing for long-term use, but the page does not publish an IP rating or an immersion depth. Treat it as an air probe in humid or condensing atmospheres; for soil or immersion use a probe specified for that medium.

**Why is the timestamp in the FPort 2 payload wrong after a bench test?** Because the four-byte timestamp comes from the node's clock, which is only set after a successful DeviceTimeReq/DeviceTimeAns exchange with a LoRaWAN 1.0.3-or-newer server. A node that has joined but never received the answer falls back to its internal clock. Check `SYNCMOD` and the server's support for the MAC command.

**The humidity value looks wrong in the manual's own example — which number is right?** The manual prints "0x(0197)=412" and then "407 / 10 = 40.7". The hex value `0x0197` is 407 decimal, so 40.7 %RH is correct and the "412" is a typographical error. The decoder should divide the integer value by ten.

**How long does the battery last?** Dragino designs the LB unit for long-term use of up to several years and publishes a separate battery-life guide. The first-order arithmetic on this page, with a 0.3 s transmit allowance per 20-minute cycle, suggests the current draw alone would allow much longer; self-discharge, temperature, ageing, join attempts and alarm polling are what bring the realistic life back to the manufacturer's figure. Use the vendor guide rather than a single internet number.

**Do I need the two-point calibration?** Only if the SHT31's factory accuracy (±0.2 °C and ±2 %RH) is not enough for your application or the probe sits in a position where you can prove a bias. The correction is stored in the node, so document the reference points and re-check after any firmware update.

**Why does an LS unit not respond to the button?** Dragino's FAQ for the solar models attributes a dead-looking button to the battery protection state. Expose the solar panel to direct sunlight so the cell recovers, then press ACT again. Do not try to charge the LB lithium-thionyl-chloride cell: it is a non-rechargeable primary battery.

**Can I read the datalog over BLE?** The datalog is retrieved with downlink commands or by AT commands over the BLE/UART path (`AT+PDTA`, `AT+PLDTA`, `AT+CLRDTA`). Over LoRaWAN the poll is the `0x31` command and the answer arrives on FPort 3. In either case, the timestamps depend on a working time synchronisation.

### Step-by-step: register and commission on a LoRaWAN network server

S31/S31B is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a S31/S31B the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `s31-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/S31-LB%26S31B-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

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

Assume an 8500 mAh Li-SOCl₂ pack (an ER26500 cell with an SPC1520 supercapacitor), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states up to 5 years of use, subject to the battery-life guide and the actual traffic profile; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The S31 shares the same radio figures as the rest of the Dragino 1.0.3 end-node family, so the 22 dB arithmetic budget is optimistic for a node lying flat inside a cold-room wall or clipped to a steel column. The S31B puts the radio in the same small enclosure as the sensing element and has no external antenna connector; plan its position for RF first and air exposure second, and keep a 3 m probe S31 for the case where those two places are not the same.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the S31/S31B; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Cold-room and refrigerated display monitoring

Pick the S31 with the 3 m cable when the display case or chamber is not a good place for a radio: tape the probe in the return-air path and keep the enclosure outside the insulated panel. A node that shows a 2 °C reading on the bench and a −18 °C reading in a freezer is working; check that the battery voltage is still inside the manual's range when cold, because Li-SOCl₂ voltage falls under load at low temperature and a cold join can fail even though the pack is healthy. Do not let the probe touch the evaporator, and drain or route the cable so that condensate does not run into the gland.

#### Vineyard, orchard and open-field canopy

The S31 is an air sensor, not a leaf-wetness or soil sensor, but it is the usual choice for canopy temperature and humidity in a vineyard, orchard or greenhouse. Fit the probe under a small radiation shield with free air movement, at the canopy height you actually care about, and keep the cable off the ground. With the LS solar version, check that the panel faces the low winter sun and is not shaded by the row itself. Humidity near saturation at dawn is normal; use a threshold pair that tolerates it instead of one that alarms every night.

#### Warehouse and cold-chain dock ambient logging

A loading dock door opening several times an hour produces fast humidity swings. The SHT31 responds quickly and the S31's default 20-minute interval may miss the peaks; shorten the interval only with the battery arithmetic in mind, or rely on the datalog for a short test campaign. Combine the FPort 2 reading with the FPort 3 poll when you need a history without extra radio traffic. Keep the node away from forklift traffic and from the door track, where ice and washdown water collect.

#### Cleanroom, laboratory and drying-room monitoring

Where the humidity is controlled artificially, mount the S31B inside the controlled space and keep the probe version out of the airstream of the humidifier or dehumidifier outlet. The two-point calibration exists for a reason: compare the node with the room's reference instrument over the working range, store the correction with the asset record and re-check after a firmware update. For a drying room above 80 °C, do not use this sensor; the stated temperature range ends at +80 °C.

#### Pilot with a datalog backfill after a coverage gap

For a store room that is only visited weekly, turn on datalog and the alarm mode for the periods that matter, and poll the records with the `0x31` command when someone is in range. Remember that the timestamps only become meaningful after a successful DeviceTimeReq exchange, so use a LoRaWAN 1.0.3-or-newer network server and confirm the first poll before trusting a backfilled history in a report.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for S31/S31B. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                        | Likely cause                                                                                                  | Fix                                                                                                                                 |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Temperature or humidity reads a fixed value                    | SHT31 probe not seated, cable cut, or the decoder is using the LHT65N byte map                                | Check the decoder selects the S31 layout (timestamp before flags); inspect the probe and connector                                  |
| Every frame decodes as nonsense after switching from an LHT65N | LHT65N has no timestamp word; the S31 frame is 11 bytes with a 4-byte Unix time at offset 2                   | Use the S31-LB & S31B-LB decoder folder, or rebuild the parser from the field table                                                 |
| Timestamp is 1970 or a constant that never advances            | The node has never received DeviceTimeAns; server is LoRaWAN 1.0.2 or the time request is not answered        | Use a LoRaWAN 1.0.3+ server (TTN v3, ChirpStack, LORIOT), enable `SYNCMOD`, and check `AT+SYNCTDC`                                  |
| Datalog poll returns eleven zero bytes                         | No stored records inside the requested start/stop window, or the interval filter excluded them                | Confirm the stored timestamps, widen the start/stop range, and check the poll interval byte                                         |
| Alarm never fires although the room drifted                    | Alarm mode not enabled, threshold in the wrong unit (0.1 °C vs 1 °C), or minimum interval suppressing repeats | Check `AT+SHTEMP`/`AT+SHHUM` units, `AT+ATDC`, then read the settings back with `0x0E 01` and look for MOD `0x31`                   |
| Two-point calibration is rejected or reads back `0,0,0,0`      | The two reference values are both zero, equal, or the command was sent for the wrong quantity                 | Supply two distinct points in 0.1 units, use `0x0F 01` for temperature and `0x0F 02` for humidity, then query with `=?`             |
| No uplink and no gateway traffic                               | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                 | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light |
| Join Requests visible but no Join Accept                       | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                      | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                |
| Joined, but no sensor payload                                  | Wrong FPort filter, decoder not attached, or device still in a configuration mode                             | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                          |
| Payload decodes to zero or impossible values                   | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                         | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                               |
| Battery reading falls quickly                                  | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                      | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                  |
| Downlink never arrives                                         | Server queued it outside a Class A window, wrong port or malformed payload                                    | Wait for the next uplink; confirm the port and command length; send one read-only command first                                     |
| Reading is plausible but drifts                                | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                  | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails            |
| Configuration lost after reboot                                | Command not saved, wrong downlink format, or firmware update reset defaults                                   | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                   |
| Water ingress or condensation                                  | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                   | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                       |
| Device will not respond to ACT                                 | Battery protection (LS), depleted battery, or button gesture not held long enough                             | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                  |

### References and validation

This page was written from the Dragino Documentation Center article **S31/S31B-LB/LS LoRaWAN Temperature & Humidity Sensor** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/s31-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No S31/S31B was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Several source details on the S31x page should be read with care rather than quoted at face value. The battery is described in the specification table as 8500 mAh Li-SOCl₂ while the feature list names an "ER26500 + SPC1520" pack; those are consistent (an ER26500 cell with an SPC1520 supercapacitor for pulse current), but neither figure is the same as the 2400 mAh cell used in the LHT65N. The temperature accuracy is printed as "±0.2 °C" with a parenthetical "@0–90 °C" even though the stated range stops at −40…+80 °C, and the humidity example prints "0x(0197)=412" followed by "407 / 10 = 40.7", where `0x0197` is 407 in decimal and the "412" is a typo. The packing section prints the size and weight labels with no numbers, the feature list describes the probe as fitted "for S31-LB" only although the variant table lists both S31 and S31B probes, and the status band list includes KZ865, RU864 and MA869 codes that are absent from the regional band list and order codes on the same page. Finally, the FPort 5 model byte `0x0A` is also used by the LHT65N family, so do not attempt to identify an S31 from that byte alone — the 11-byte frame layout is the reliable discriminator.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino DLOS8N gateway](dragino-dlos8n-outdoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
