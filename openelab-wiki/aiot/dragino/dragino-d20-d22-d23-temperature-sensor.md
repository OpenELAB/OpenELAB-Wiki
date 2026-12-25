---
description: >-
  Dragino D20, D20S, D22 and D23-LB/LS LoRaWAN temperature sensor guide: DS18B20
  probe variants, FPort 2 and FPort 3 payload decoding, datalog, temperature
  alarms per probe, battery life, AT commands, d
keywords:
  - Dragino D20
  - D20S temperature sensor
  - D22 LoRaWAN sensor
  - D23 three probe sensor
  - D20-LB
  - D22-LS
  - DS18B20 LoRaWAN sensor
  - D20 payload decoder
  - D20 datalog
  - D20 temperature alarm
  - D2x-LB LS
  - D20 AT commands
  - D20 downlink
  - LoRaWAN soil temperature probe
  - Dragino D20 troubleshooting
---

# Dragino D20 / D20S / D22 / D23-LB/LS LoRaWAN Temperature Sensor: Specs, Payload and Setup

{% hint style="info" %}
**Exact model and probe naming.** This page covers the **Dragino D2x-LB/LS** LoRaWAN temperature sensor family: **D20-LB/LS** (one DS18B20 probe on a 2 m cable), **D20S-LB/LS** (one soil-burial probe with a TPE sheath, 2 m), **D22-LB/LS** (two probes, 1.5 m each) and **D23-LB/LS** (three probes, 1.5 m each). The order format is **D20-LB-XX / D20S-LB-XX / D22-LB-XX / D23-LB-XX**, or the same code with `-LS-` for the solar plus Li-ion version, where `XX` is the band (`EU868`, `US915`, `AU915`, `AS923`, `KR920`, `IN865`, `CN470` or `EU433`). The workbook also lists `D20-CB`, `D20S-CB`, `D22-CB`, `D20-NB`, `D20S-NB` (NB-IoT/LTE-M) and `D20-KS-GE` (LTE Cat-1) rows: those are cellular siblings with different radios and different manuals, not LoRaWAN options. One retailer writes the three-probe model as "D23 … Waterproof", which is the same D23 family described here. Confirm the exact suffix, probe count and band with the reseller before ordering.
{% endhint %}

### What the D2x family is — and what it is not

The D2x-LB/LS is a battery-powered **LoRaWAN 1.0.3 Class A temperature end node** built around **Dallas DS18B20** digital probes. Dragino's description is deliberately narrow: the device reads one to three temperature probes, converts the readings into a LoRaWAN payload and sends it on a periodic uplink; the manual states that the sensor measures **−55 to +125 °C** with an accuracy of **±0.5 °C** and a maximum error of ±2.0 °C. Each unit is pre-loaded with OTAA keys, joins after activation and then uplinks at a **20-minute default interval**. It also supports a temperature alarm, a datalog that stores readings while the network is unreachable, BLE configuration, AT commands and a wireless OTA firmware update.

The four model numbers in the family differ only in **how many probes the enclosure carries and how the probe is built**. D20 has one stainless-steel-tipped probe on a 2 m silicone cable. **D20S** has one probe whose sheath is **TPE**, described as suitable for burying in soil. D22 carries two probes and D23 three, each on a 1.5 m cable. The radio board, enclosure, battery, payload format and command set are the same, so a decoder written for one model reads the others; the missing probes simply appear as a fixed sentinel value.

It is **not** a temperature and humidity sensor (that is the LHT65N or S31), not a soil-moisture or EC probe, not a PT100 transmitter (that is the LTC1/LTC2) and not a gateway. It has no relay output and no display. The probe is specified for normal water, slightly acidic or alkaline water and vegetable oils; it is a **sealed metal-tube probe with an IP65 rating**, not an immersion sensor rated for pressure vessels, fuel, or clean-in-place chemical washes. The `CB`, `NB` and `KS` variants are cellular radios and cannot be commissioned with LoRaWAN keys.

### Variant and probe matrix

| Model                                   | Number of probes | Probe construction                                      | Cable      | Typical use                                                                    |
| --------------------------------------- | ---------------- | ------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------ |
| `D20-LB/LS`                             | 1                | DS18B20, SS316 steel shell, silicone outer sheath, IP65 | 2 m        | Air, water tank, pipe or duct surface temperature                              |
| `D20S-LB/LS`                            | 1                | DS18B20, TPE sheath, described for burial in soil       | 2 m        | Soil temperature, road or runway sub-base, buried services                     |
| `D22-LB/LS`                             | 2                | Two DS18B20 probes, same construction as D20            | 1.5 m each | Two-point measurement: flow and return, inlet and outlet, two depths           |
| `D23-LB/LS`                             | 3                | Three DS18B20 probes                                    | 1.5 m each | Three-point profile: soil depth profile, tank gradient, three-phase comparison |
| `D20-CB`, `D20S-CB`, `D22-CB`, `D23-CB` | as above         | NB-IoT / LTE-M radios                                   | as above   | Cellular siblings; not LoRaWAN, different manual                               |
| `D20-NB`, `D20S-NB`, `D20-KS-GE`        | 1                | NB-IoT or LTE Cat-1 radios                              | 2 m        | Cellular siblings; not LoRaWAN                                                 |

The four LoRaWAN models share one manual, one decoder folder and one command set. When you write the asset record, record the model **and** the probe colour at each position, because the decoder relies on the colour order described below.

### Official specifications

| Parameter                        | Official value from the reviewed Dragino manual                                                                                    |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN protocol                 | LoRaWAN v1.0.3, Class A, OTAA; default uplink interval 20 minutes                                                                  |
| Regional bands                   | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; each band uses its own firmware image                                      |
| Frequency range and output       | 862–1020 MHz; up to +22 dBm constant RF output                                                                                     |
| Receiver sensitivity             | Down to −139 dBm                                                                                                                   |
| Temperature sensor               | Dallas DS18B20; range −55 to +125 °C; accuracy ±0.5 °C, max ±2.0 °C                                                                |
| Probe protection                 | IP65; silicone outer sheath; SS316 steel tip; suitable for normal water, slightly acidic or alkaline water and vegetable oils      |
| Supply and operating temperature | Built-in battery 2.5–3.6 V; operating temperature −40 to +85 °C                                                                    |
| Battery (LB)                     | 8500 mAh Li-SOCl₂ (non-rechargeable); self-discharge <1 %/year at 25 °C; max continuous current 130 mA; max boost 2 A for 1 second |
| Battery (LS)                     | Solar panel plus 3000 mAh rechargeable Li-ion battery                                                                              |
| Sleep and transmit current       | 5 µA at 3.3 V in sleep; 125 mA at 20 dBm and 82 mA at 14 dBm when transmitting                                                     |
| Configuration                    | BLE 5.1 (active after a button press or power-on, off after 60 s idle), AT commands, LoRaWAN downlinks, wireless OTA               |
| Packing data                     | The official packing section prints the unit labels only; size and weight fields are blank                                         |
| Probe length and weight          | Probe cable lengths are given per model; enclosure dimensions and total weight are not published                                   |

### Specifications the manual does not publish

| Item                                       | Status in the reviewed Dragino documentation                                                                           |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Enclosure dimensions, weight and IP rating | The packing section leaves the size and weight fields empty; no enclosure IP number is printed for the D2x-LB/LS body  |
| DS18B20 resolution and conversion time     | Not stated on the product page; the DS18B20 datasheet is the reference (the payload divides by ten, i.e. 0.1 °C steps) |
| Probe response time in air or water        | Not published; a stainless probe in air responds far more slowly than in a liquid                                      |
| Cable jacket temperature limit             | Not tabulated separately from the probe range                                                                          |
| Battery-life table per spreading factor    | Not printed; Dragino links a battery information and power-consumption analysis and a separate battery-life guide      |
| Datalog record capacity                    | The page describes the datalog but does not print a record count for the D2x family                                    |
| Firmware version at shipment               | Not guaranteed; read it with the `0x26 01` status request after commissioning                                          |

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 20 D20-family rows across IoT-Shop, Antratek and EXP-Tech. Roughly half are LoRaWAN and the rest are cellular siblings. The table below shows representative listings; Antratek publishes prices with and without VAT, EXP-Tech and IoT-Shop publish one price each. No currency conversion is applied.

| Retailer | SKU in the workbook                                  | Price as collected              | Official reading      | Assessment                                      |
| -------- | ---------------------------------------------------- | ------------------------------- | --------------------- | ----------------------------------------------- |
| Antratek | `D20-LB-EU868`                                       | €59.44 incl. / €49.95 excl. VAT | D20-LB, one 2 m probe | Base LoRaWAN unit; consistent                   |
| EXP-Tech | `D20-LB-EU868`                                       | €42.60 excl. VAT                | D20-LB                | Same product, lower net price than Antratek     |
| Antratek | `D20-LS-EU868`                                       | €65.39 incl. / €54.95 excl. VAT | D20-LS solar          | Consistent                                      |
| EXP-Tech | `D20-LS-EU868`                                       | €48 excl. VAT                   | D20-LS solar          | Consistent                                      |
| Antratek | `D20S-LB-EU868`                                      | €65.39 incl. / €54.95 excl. VAT | D20S-LB soil probe    | TPE soil probe costs more than the standard D20 |
| EXP-Tech | `D20S-LB-EU868`                                      | €45.60 excl. VAT                | D20S-LB               | Consistent                                      |
| Antratek | `D20S-LS-EU868`                                      | €71.34 incl. / €59.95 excl. VAT | D20S-LS               | Consistent                                      |
| EXP-Tech | `D20S-LS-EU868`                                      | €50.60 excl. VAT                | D20S-LS               | Consistent                                      |
| EXP-Tech | `D22-LB-EU868`                                       | €48.60 excl. VAT                | D22-LB, two probes    | Two-probe model at a small premium over D20-LB  |
| EXP-Tech | `D22-LS-EU868`                                       | €53.90 excl. VAT                | D22-LS                | Consistent                                      |
| EXP-Tech | `D23-LB-EU868`                                       | €52.60 excl. VAT                | D23-LB, three probes  | Three-probe model                               |
| EXP-Tech | `D23-LS-EU868`                                       | €58.50 excl. VAT                | D23-LS                | Consistent                                      |
| IoT-Shop | "Dragino D20 temperature sensor node outside"        | €61.76                          | D20, no SKU printed   | Ask whether it is LB or LS and which band       |
| IoT-Shop | "Dragino D20S … (for Soil Measurement)"              | €59.38                          | D20S, no SKU printed  | Same caveat; soil probe confirmed by the title  |
| IoT-Shop | "Dragino D22 Temperature Sensor (2 probes, outdoor)" | €70.09                          | D22                   | Highest list price among the LoRaWAN rows       |
| IoT-Shop | "Dragino D23 Waterproof Outdoor … 3 Probes"          | €62.95                          | D23                   | Consistent                                      |
| Antratek | `D20-CB-GE`                                          | €80.86 incl. / €67.95 excl. VAT | NB-IoT/LTE-M sibling  | Not LoRaWAN                                     |
| Antratek | `D20-NB-GE`                                          | €68.96 incl. / €57.95 excl. VAT | NB-IoT sibling        | Not LoRaWAN                                     |
| EXP-Tech | `D20-KS-GE`                                          | €68.60 excl. VAT                | LTE Cat-1 sibling     | Not LoRaWAN; solar Cat-1                        |

Two patterns matter for purchasing. First, the LoRaWAN LB rows sit between about €42 and €62 depending on retailer and probe count, and the cellular rows overlap that band, so the suffix (`LB`, `LS`, `CB`, `NB`, `KS`) is what identifies the radio. Second, IoT-Shop's D22 row is priced above the EXP-Tech D23 row, which is a reminder that the probe count is not the only price driver — regional stock and VAT treatment differ between the three shops.

### The official illustrations: what each figure shows

![Dragino D20/D20S/D22/D23-LB/LS LoRaWAN temperature sensor family](https://wiki.dragino.com/assets/images/image-20240104115255-13-3f4b079fc0413262c18fe3ac7e81294d.png)

_The D2x-LB/LS family overview. All four models share the same enclosure, radio board and battery; only the number and type of DS18B20 probes change. Source: Dragino Documentation Center, D20/D22/D23-LB/LS §1.1._

![Hardware variants — D20, D20S, D22 and D23 probe configurations](https://wiki.dragino.com/assets/images/image-20240104140318-14-22e07c839279076fd87c80b0aed68de7.png)

_Hardware variants. The manual's table lists D20-LB/LS with one DS18B20 probe (2 m cable), D20S-LB/LS with a single soil-burial DS18B20 probe in a TPE sheath (2 m), D22-LB/LS with two probes (1.5 m each) and D23-LB/LS with three probes (1.5 m each). Source: Dragino Documentation Center, D20/D22/D23-LB/LS §1.8._

![Mechanical drawing of the D2x-LB enclosure](https://wiki.dragino.com/assets/images/image-20250416095532-2-885784dc2902b3f6f6aae3e4e72ed5e6.jpeg)

_LB enclosure mechanical drawing. The gland and strain-relief arrangement is what keeps the probe cable entry sealed; the packing section prints the size and weight labels with no values, so do not quote dimensions from this drawing without checking the current revision. Source: Dragino Documentation Center, D20/D22/D23-LB/LS §1.9.1._

![FPort 2 payload layout for the D20, D22 and D23 models](https://wiki.dragino.com/assets/images/image-20220916152530-2-683c629a2dc157e98d3af87361f0ca91.png)

_The FPort 2 byte map. The second field is "Temp\_Red or Temp\_White" because the same slot carries the D20 Red probe and the D22/D23 White probe; the last two words are the White probe (Red on D22/D23) and the Black probe (D23 only), with unused slots set to `0x7FFF`. Source: Dragino Documentation Center, D20/D22/D23-LB/LS §2.3.2._

![Datalog poll reply flags for the D2x-LB/LS](https://wiki.dragino.com/assets/images/image-20230524160709-3-e134a1054e74b5029f26dde007f95e46.png)

_Datalog poll reply. Byte 6 of every FPort 3 record is the same flag byte as the live payload: bit0 is the alarm, bit7 the PA8 level and bits 2–6 hold MOD, where `0x31` marks a reply to an alarm-settings poll. Source: Dragino Documentation Center, D20/D22/D23-LB/LS §2.5.5._

### Package contents, packing and the ACT button

The official packing list is a single line: one **D2x-LB or D2x-LS LoRaWAN temperature sensor** with its probe or probes. The packing section then prints "Device Size: cm", "Device Weight: g", "Package Size / pcs: cm" and "Weight / pcs: g" with **no numbers**, so this page cannot quote a shipping weight or box size. Check that the box label matches the number of probes you ordered, and on an LS unit that the solar panel is present.

| ACT action         | What the manual says happens     | What to expect                                                                                                                                                                                          |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–3 s press        | Send an uplink if already joined | Blue LED blinks once; BLE is activated and can be connected                                                                                                                                             |
| Hold more than 3 s | Activate the device              | Green LED fast-blinks five times, the node enters OTA mode for 3 seconds and then joins; green LED is solid for 5 seconds after a successful join. BLE stays available whether or not the join succeeds |
| Five presses       | Deactivate the device            | Red LED solid for 5 seconds; the node returns to deep sleep                                                                                                                                             |

Shipping state is deep sleep. BLE is only active after a button press, an activation or a power-on, and it shuts down after 60 seconds without a connection. On a solar LS unit a dead-looking button usually means the Li-ion cell is in protection: expose the panel to direct sunlight and wait before diagnosing a fault.

### Uplink payload: FPort 2 and worked decoding

The normal sensor payload is **11 bytes on FPort 2**, whatever the model. Unused probe slots are filled with **`0x7FFF`**, which decodes to 327.67 °C — a sentinel, not a temperature.

| Offset | Length  | Field                         | Decode                                                                                                                                |
| ------ | ------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2 bytes | Battery                       | Unsigned 16-bit big-endian millivolts; the manual's examples are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV                            |
| 2–3    | 2 bytes | Temp\_Red or Temp\_White      | Signed 16-bit, divide by 10: on **D20** this is the Red probe (C1); on **D22/D23** it is the White probe (C1)                         |
| 4–5    | 2 bytes | ignore                        | Reserved; do not decode it as a temperature                                                                                           |
| 6      | 1 byte  | Alarm flag, MOD and PA8 level | bit0 = alarm; bit7 = level of PA8 (1 = low); bits 2–6 = MOD, `0x00` for a sampling uplink and `0x31` for an alarm-settings poll reply |
| 7–8    | 2 bytes | Temp\_White                   | Signed 16-bit ÷10: the **Red** probe on D22/D23 (C2); `0x7FFF` on D20                                                                 |
| 9–10   | 2 bytes | Temp\_Black                   | Signed 16-bit ÷10: the **Black** probe on D23 (C3); `0x7FFF` on D20 and D22                                                           |

The manual's sign rule: if the high bit is set (`value & 0x8000`), the temperature is `(value − 65536) / 10`. So `0x0105` is 26.1 °C and `0xFF3F` is −19.3 °C. The probe-colour map is the part that catches people out: **D20 Red = C1; D22 White = C1, Red = C2; D23 White = C1, Red = C2, Black = C3.**

**Worked decode (D23).** Take the first datalog record the manual prints, `01 08 01 05 01 08 40 64 6D BA A7`, whose layout is the FPort 3 record. Its three temperature words are `0x0108` = 26.4, `0x0105` = 26.1 and `0x0108` = 26.4; the manual assigns them to Temp\_Black = 26.4 °C, Temp\_White = 26.1 °C and Temp\_Red/White = 26.4 °C. The flag byte `0x40` is a poll reply (MOD `0x31 >> 2` pattern: `0x40 >> 2 = 0x10`, and bit7 is clear so PA8 is high), and the timestamp `0x646DBAA7` = 1684912807 s = 23 May 2024 07:20:07 UTC. On a live FPort 2 frame the same three words sit in a different order — Red/White first at offset 2, then the ignored word, then the flag byte, then White and Black — so a decoder must not be shared between FPort 2 and FPort 3 without swapping the field order.

**Status (FPort 5).** A downlink of `0x26 01` makes the node answer on **FPort 5** with a six-byte status frame: sensor model **`0x19`**, a two-byte firmware version (for example `0x0100` = v1.0.0), a band byte (`0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869), a sub-band byte (`0x00`–`0x08` for US915/AU915, `0x0B`–`0x0C` for CN470, otherwise `0x00`) and the battery voltage.

**Datalog (FPort 3).** Each record is 11 bytes: Temp\_Black(2) | Temp\_White(2) | Temp\_Red or Temp\_White(2) | flag(1) | Unix timestamp(4). Retrieval is the `0x31` poll with a start timestamp, a stop timestamp and an interval byte; the manual's example is `31 646DBAA0 646DBB54 05`. In the US915 example the node sends one entry at DR0, four at DR1, eleven at DR2 and twenty-two at DR3, and a poll that matches nothing returns eleven zero bytes.

### Configuration, datalog and alarm features

| Feature                   | AT command                                         | Downlink form                     | Practical note                                                                                                                         |
| ------------------------- | -------------------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Transmit interval         | `AT+TDC=...` (ms)                                  | `0x01` + 3 bytes seconds          | Default 20 minutes; `0100003C` sets 60 s, `0100001E` sets 30 s                                                                         |
| Read device status        | —                                                  | `0x26 01`                         | Reply on FPort 5: model, firmware, band, sub-band, battery                                                                             |
| Temperature alarm         | `AT+18ALARM=min,max` or `AT+18ALARM=min,max,index` | `0x0B lo hi [index]`              | index 1 = Red, 2 = White, 3 = Black; `0B F6 1E` = −10 / +30 °C for all probes; `0B F6 1E 01` only Red; a zero limit disables that side |
| Alarm interval            | `AT+ATDC=...` (minutes)                            | `0x0D 00 1E` = 30 min             | Shortest gap between two alarm packets                                                                                                 |
| Read alarm settings       | —                                                  | `0x0E 01`                         | Reply carries MOD `0x31`, which the decoder uses to recognise the settings frame                                                       |
| Interrupt mode on PA8     | `AT+INTMOD=0..3`                                   | `0x06` + 3 bytes                  | 0 off, 1 both edges, 2 falling, 3 rising; `06000003` = rising edge                                                                     |
| 5 V / PA8 output duration | `AT+5VT=...` (ms)                                  | `0x07` + 2 bytes                  | `0701F4` = 500 ms; powers an external sensor before sampling                                                                           |
| Sync mode and datalog     | `AT+SYNCMOD`, `AT+PNACKMD`, `AT+SYNCTDC`           | see the general AT command page   | `SYNCMOD=1` (default) sends DeviceTimeReq; `PNACKMD=1` enables the datalog                                                             |
| Set device time           | `AT+TIMESTAMP=...`                                 | `0x30` + 4 bytes (`3060137AFD00`) | `1611889405` = 29 January 2021 03:03:25 UTC                                                                                            |

**Alarm rules.** `AT+18ALARM=min,max` with `min=0` alarms only above `max`, with `max=0` alarms only below `min`, and with both non-zero alarms outside the band. Negative values are two's-complement bytes: `0xF6` is −10. An index applies the threshold to one probe only. The reply to `0x0E 01` is recognised by MOD `0x31` in the flag byte, so the decoder must look at the flag byte before it interprets the temperature words as a reading.

**Datalog rules.** `D2x-LB/LS` waits for an ACK on every uplink; when no network is present it marks the frame as non-ACK and stores the reading, then resends the stored frames at 10-second intervals once a later uplink is acknowledged. `SYNCMOD=1` (default) and `PNACKMD=1` must both be enabled. If the server does not support DeviceTimeReq (LoRaWAN 1.0.3 or later: TTN v3, ChirpStack and LORIOT do; older TTN v2 does not), the node falls back to its internal clock and the stored timestamps will be wrong.

### Downloads and technical documents

| Resource                                    | Link                                                                                                                                                                                                                       | Purpose                                                                          |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Official D20/D22/D23-LB/LS documentation    | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/d20-d22-d23-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/d20-d22-d23-lb/)                                 | The source manual for every specification and command on this page               |
| Dragino payload decoder                     | [https://github.com/dragino/dragino-end-node-decoder/tree/main/D20-LB%26D20S-LB%26D22-LB%26D23-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/D20-LB%26D20S-LB%26D22-LB%26D23-LB)                       | Reference JavaScript decoder for the D20/D20S/D22/D23 LP FPort 2, 3 and 5 frames |
| Dragino end-node decoder index              | [https://github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                                                                                 | Compare with the LHT65N and S31 decoders before choosing one                     |
| Firmware, changelog and test reports        | [https://www.dropbox.com/sh/tcpq06yl7rxrgcz/AACpAC7cy-tnGPqn6T6SUDEaa?dl=0](https://www.dropbox.com/sh/tcpq06yl7rxrgcz/AACpAC7cy-tnGPqn6T6SUDEaa?dl=0)                                                                     | Dragino's firmware folder for the D2x-LB/LS                                      |
| Battery-life guide                          | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/Battery_Analyze/DRAGINO_Battery_Life_Guide.pdf) | Dragino's own load model and battery assumptions                                 |
| Battery info and power-consumption analysis | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                                                   | Linked from §4 of the manual; look under the LoRaWAN end-node downloads          |
| Dragino Documentation Center                | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                                                     | Product index and related end-node manuals                                       |

The Documentation Center exposes a **Download PDF** print action on the article but no permanent static PDF URL, so the official article is the citation target here. Dropbox folders should be downloaded as a package and the retrieval date recorded with the asset.

### Frequently asked questions

**Should I choose D20, D20S, D22 or D23?** Count the points you need to measure and decide whether the probe goes into soil. D20 for one point in air, water or on a pipe; D20S when the probe is buried in soil; D22 for two points; D23 for three. The radio and battery are identical, so the price difference is for probes.

**Is the D20S probe different from the D20 probe?** Yes — the manual lists the D20S probe with a **TPE** sheath and describes it as suitable for burying in soil, while the D20 probe uses a silicone sheath with an SS316 tip. The temperature range and accuracy are the same.

**Why does my D20 show 327.67 °C on two channels?** Because those slots are not populated. D20 leaves the White and Black slots at `0x7FFF`; D22 leaves the Black slot at `0x7FFF`. A decoder should hide the sentinel rather than plot it.

**The colour order confuses me — which probe is C1?** On D20 the Red probe is C1. On D22, White is C1 and Red is C2. On D23, White is C1, Red is C2 and Black is C3. Tape the label to the cable at the enclosure so the channel number on the dashboard can be traced to a physical probe.

**Can the probe be used in drinking water or a fuel tank?** The manual lists normal water, slightly acidic or alkaline water and vegetable oils as suitable liquids. Do not assume compatibility with fuels, solvents or pressurised systems, and do not exceed the probe's temperature range even briefly.

**What is the difference between the LB and LS version?** LB is an 8500 mAh non-rechargeable Li-SOCl₂ pack; LS is a 3000 mAh Li-ion cell charged by a solar panel. The LS needs light — a shaded position will drain the cell and the button may appear dead because the battery is in protection.

**Can I set a different alarm threshold for each probe?** Yes. `AT+18ALARM=min,max,index` takes index 1 for Red, 2 for White and 3 for Black; without an index the same threshold applies to all probes. The downlink is `0x0B` followed by the two threshold bytes and, optionally, the index byte.

**How do I read the stored datalog?** Enable `SYNCMOD=1` and `PNACKMD=1`, wait for records to accumulate, then send the `0x31` poll with a start and stop timestamp and an interval. The reply arrives on FPort 3 and carries as many 11-byte records as the current data rate allows.

**Does the manual's `AT+TDC=?` example mean the default interval is 30 seconds?** No. The manual states in §2.2 that the default uplink interval is 20 minutes; the `30000` in the command example is an example response, not the factory value. Read the value with `AT+TDC=?` on your own unit.

**Can I use the D2x with a PT100 probe?** No. The D2x family uses digital DS18B20 probes. For PT100 sensors, order the LTC1/LTC2 transmitter, which is a different device with its own payload and probe list.

### Step-by-step: register and commission on a LoRaWAN network server

D20/D20S/D22/D23 is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a D20/D20S/D22/D23 the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `d20-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/D20-LB%26D20S-LB%26D22-LB%26D23-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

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

Assume an 8500 mAh Li-SOCl₂ pack (the manual also describes it as an ER26500 cell with an SPC1520 supercapacitor), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states up to 5 years of use, subject to the battery-life guide and the actual traffic profile; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The D2x enclosure is small and has no external antenna connector, so the radio usually sits wherever the cable can reach. If the mounting point is inside a steel tank jacket or below a metal hatch, budget the extra loss explicitly or bring the probe cable out to a better position for the enclosure, because the probes are the only part that has to be at the measurement point.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the D20/D20S/D22/D23; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Soil temperature profile at three depths

Use the D23 with the three probes at 10, 30 and 60 cm in the same auger hole, backfilled in order and tamped as the manual describes for buried probes. The answers to "is the seed zone cold" and "has the frost front gone" come from the gradient between channels, so label the probes White = shallow, Red = middle, Black = deep and keep that mapping in the dashboard. Do not pull the cable taut across the surface where a mower or a boot can catch it; leave a service loop at the enclosure.

#### Tank, silo or pit temperature stratification

A water tank, slurry store or grain silo develops a temperature gradient that a single sensor cannot see. Suspend the D23 probes on a weighted line at the top, middle and bottom of the working depth and lead the cable out through the top hatch to the enclosure fixed on the outside. Check that the probe sheath material is acceptable for the stored liquid, and remember that the enclosure itself is not rated for immersion in the tank.

#### Flow and return pipe pair on a heating or cooling loop

The D22 with two probes strapped to the flow and return pipes gives the delta-T that a building-management system needs to see the loop running. Fix both probes with the same method (clip plus insulation, or a thermal compound pocket), because a difference in contact quality looks exactly like a difference in temperature. Place the enclosure away from the pipe heat and from any metal lagging jacket that would shield the antenna.

#### Cold-room and freezer trending with an external probe

Because the D20 probe is on a 2 m cable, the electronics can live outside the insulated door panel and only the steel tip goes inside. This keeps the radio at normal temperature, which protects the Li-SOCl₂ cell from the cold and keeps the antenna outside the metal-lined box. Watch the cable path through the door seal: a cable pinched in the gasket will eventually fail, so route it through a proper feedthrough sleeve.

#### Road, pavement and buried-service monitoring

Dragino's order information describes the D20S as designed for use in soil or road. Install the probe in a small diameter hole under the surface layer, backfill with the original material and record the depth, because the measured peak is a function of depth as much as of the weather. A solar LS unit under a road has no light; use the LB version for sub-surface positions and put the enclosure in a reachable chamber.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for D20/D20S/D22/D23. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                                  | Likely cause                                                                                                                                                                | Fix                                                                                                                                            |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Two channels always read 327.67 °C                                       | Those probe slots are not fitted: D20 leaves White and Black at `0x7FFF`, D22 leaves Black at `0x7FFF`                                                                      | Hide sentinel slots in the decoder or map them to "not fitted"; do not plot them as temperatures                                               |
| D23 shows three values but the channels do not match the physical probes | The colour map was not followed: on D23 White = C1, Red = C2, Black = C3; on D20 Red = C1                                                                                   | Label the cables at the enclosure and re-map the decoder to the documented order                                                               |
| Temperature is off by a factor of ten or reads 6553 °C                   | A signed 16-bit value was treated as unsigned, or the decimal point was misplaced                                                                                           | Use the manual rule: if `value & 0x8000` then `(value − 65536) / 10`, otherwise `value / 10`                                                   |
| `AT+18ALARM` is accepted but no alarm uplink arrives                     | Threshold given in whole degrees instead of the 0.1 °C-style byte, the alarm interval `AT+ATDC` is suppressing repeats, or the alarm is armed on a probe that is not fitted | Send `0B F6 1E` for −10 / +30 °C, check `AT+ATDC`, and read the settings back with `0x0E 01` to confirm the index byte                         |
| Datalog timestamps are wrong or clamp to 2021                            | DeviceTimeReq was never answered, or the node was manually set with `AT+TIMESTAMP` and then drifted                                                                         | Use a LoRaWAN 1.0.3+ server, keep `SYNCMOD=1`, and re-check the first poll before trusting a backfill                                          |
| Probe reads a constant high or low value after installation              | Cable crushed at the gland, probe pulled out of the medium, or water in the TPE/sheath joint                                                                                | Inspect the cable at the gland, reseat the probe, and check the reading in a known medium such as an ice-water bath before replacing the probe |
| No uplink and no gateway traffic                                         | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                                                                               | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light            |
| Join Requests visible but no Join Accept                                 | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                                                                                    | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                           |
| Joined, but no sensor payload                                            | Wrong FPort filter, decoder not attached, or device still in a configuration mode                                                                                           | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                                     |
| Payload decodes to zero or impossible values                             | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                                                                                       | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                          |
| Battery reading falls quickly                                            | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                                                                                    | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                             |
| Downlink never arrives                                                   | Server queued it outside a Class A window, wrong port or malformed payload                                                                                                  | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                |
| Reading is plausible but drifts                                          | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                                                                                | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                       |
| Configuration lost after reboot                                          | Command not saved, wrong downlink format, or firmware update reset defaults                                                                                                 | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                              |
| Water ingress or condensation                                            | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                                                                                 | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                  |
| Device will not respond to ACT                                           | Battery protection (LS), depleted battery, or button gesture not held long enough                                                                                           | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                             |

### References and validation

This page was written from the Dragino Documentation Center article **D20/D20S/D22/D23-LB/LS LoRaWAN Temperature Sensor** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/d20-d22-d23-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No D20/D20S/D22/D23 was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

The D2x manual contains several copy-over and typographical artefacts that should not be quoted as facts. In §2.5.1(b) the datalog description is written around the S31x family ("S31x-LB/LS won't re-transmit the packet") although the surrounding text is about the D2x; the intended behaviour is the one stated in the same paragraph for D2x. The order-information line for the three-probe model prints "D23-LB-XX or D20-LS-XX", where the second code is clearly meant to be D23-LS-XX. The specification table gives 8500 mAh Li-SOCl₂ while §4 names an "ER26500 + SPC1520" pack, which is the same battery described by cell and by capacity. The packing section prints the size and weight labels with no numbers, the `AT+TDC=?` command example returns 30000 ms although §2.2 states the default interval is 20 minutes, and the parameter name for the soil probe ("D20S … designed for used in Soil or Road") is grammatically the manufacturer's wording rather than a standard designation. None of these change the payload map, which is consistent across the four models.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [S31/S31B temperature and humidity sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino DLOS8N gateway](dragino-dlos8n-outdoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
