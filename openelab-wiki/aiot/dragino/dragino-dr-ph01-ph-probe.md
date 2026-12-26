---
description: >-
  Dragino DR-PH01 pH probe guide: 0–14 pH range, RS485 Modbus address 0x10,
  register 0x0000 scaling, three-point 9.18/6.86/4.01 calibration, KCl storage,
  passivation cleaning, 3/4-inch installation, WQS
keywords:
  - Dragino DR-PH01
  - DR-PH01 pH probe
  - Dragino pH sensor RS485
  - DR-PH01 Modbus address 0x10
  - pH probe 0-14 RS485
  - DR-PH01 calibration 9.18 6.86 4.01
  - Dragino WQS-LB pH
  - pH electrode 3/4 inch thread
  - pH probe KCl storage
  - pH electrode passivation cleaning
  - Modbus RTU pH register 0x0000
  - Dragino water quality probe
  - DR-PH01 wiring
  - pH probe 7-30 VDC
  - DR-PH01 troubleshooting
---

# Dragino DR-PH01 pH Probe: RS485 Modbus Wiring, Calibration, Maintenance and Host Integration

{% hint style="info" %}
**An RS485/Modbus glass-bulb pH electrode for water, wastewater and process samples.** It measures 0–14.00 pH with 0.01 resolution and ±0.15 pH accuracy, draws under 0.5 W from a 7–30 V DC rail, and uses default Modbus address 0x10 at 9600 8N1. It has no radio or battery: a WQS-LB/LS or third-party Modbus master supplies power, polls it and forwards the result.
{% endhint %}

### What Dragino DR-PH01 water pH probe is — and what it is not

The DR-PH01 is a **glass-electrode pH probe with an integrated RS485 Modbus-RTU transmitter**. It measures acidity and alkalinity from 0 to 14.00 pH, resolves 0.01 pH, and quotes ±0.15 pH measurement error plus ±0.02 pH repeatability. It is built for immersion or pipeline mounting: the 3/4-inch thread on the top accepts a waterproof pipe or process fitting, the body claims IP68 except at the cable connector, and the standard lead is 5 m long.

The probe is **not a LoRaWAN device**. It contains no radio, antenna, battery, display or data logger. A Dragino WQS-LB/LS logger or a third-party Modbus master supplies 7–30 V DC, sends a Modbus-RTU request and turns the returned register into a pH value. In a Dragino system the WQS-LB owns the LoRaWAN identity, uplink ports and battery; the DR-PH01 is the replaceable sensing head on its RS485 bus.

pH is a logarithmic hydrogen-ion activity measurement, so a 1.00 pH change is a tenfold change in H⁺ concentration. That makes the electrode's reference junction, glass-bulb hydration, temperature and fouling materially important. The probe reports a temperature-related specification for manual compensation with a default 25 °C reference, but the RS485 command chapter does not print a separate temperature-register read; treat the temperature value and compensation method as project details to confirm with Dragino before relying on automatic compensation.

**What it is good for.** Cleaner water, surface water, aquaculture, wastewater consent monitoring, process rinse water and tank recirculation where a 3/4-inch immersion/flow fitting is acceptable and a Modbus master is already present. **What it is not.** It is not a laboratory meter, not a sterilisation-proof hygienic probe, and not a complete transmitter. A pH probe also does not measure chlorine, ORP, conductivity or dissolved oxygen; those are separate electrodes on the same WQS bus.

### Variant, probe and order-code matrix

The workbook contains two DR-PH01 rows with the same order code but different retailer descriptions: **“Dragino DR-PH01 water pH sensor”** and **“Dragino DR-PH01 Water Quality Probe (PH)”**. They are not two hardware versions; the second description is a retailer catalogue label. The official wiki has one DR-PH01 article and no sub-model table.

| Item that is ordered or specified | Meaning                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| DR-PH01                           | pH electrode with RS485 Modbus transmitter, 5 m cable, 3/4-inch mounting thread                                     |
| WQS-LB/LS                         | Optional Dragino LoRaWAN logger that powers and polls up to three water-quality probes; it is a separate product    |
| DR-6P-YCX-5M / DR-6P-YCX-10M      | Optional extension cable for 6-pin Dragino water-quality sensors; confirm the connector of the exact probe supplied |
| Retailer SKU variants             | IoT-Shop has no SKU in the captured pH row; EXP-Tech lists `DR-PH01`; Antratek had no DR-PH01 row in the workbook   |
| Probe chemistry                   | Three-point calibration standards: 9.18, 6.86 and 4.01 pH buffers                                                   |

No regional radio suffix exists because the DR-PH01 has no radio. If a reseller offers “PH probe with LoRaWAN”, check whether the quotation includes a WQS-LB/LS host. The probe's 5 m cable is part of the assembly; do not assume it can be shortened without disturbing the sealed connector.

### Official specifications

The following table quotes the official article's §1.1 values. Values not printed are marked “not published” rather than inferred.

| Parameter                                  | Official DR-PH01 value                                            |
| ------------------------------------------ | ----------------------------------------------------------------- |
| Power input                                | DC 7–30 V                                                         |
| Power consumption                          | < 0.5 W                                                           |
| Interface                                  | RS485, 9600 baud                                                  |
| Protocol                                   | Standard Modbus-RTU; 8 data bits, no parity, 1 stop bit           |
| Default slave address                      | 0x10 (decimal 16)                                                 |
| pH range / resolution                      | 0.00–14.00 pH / 0.01 pH                                           |
| pH measurement error                       | ±0.15 pH                                                          |
| Repeatability error                        | ±0.02 pH                                                          |
| Temperature measurement range / resolution | 0–60 °C / 0.1 °C; manual temperature compensation, default 25 °C  |
| Temperature error                          | ±0.5 °C                                                           |
| Working ambient temperature                | 0–60 °C                                                           |
| Ingress rating                             | IP68, except at the connector interface                           |
| Maximum pressure                           | 0.6 MPa                                                           |
| Cable length                               | 5 m                                                               |
| Mounting thread                            | 3/4 inch at the top of the body for submerged or pipeline fitting |

**Reading the numbers correctly.** “±0.15 pH” is the manual's own measurement-error claim, not a laboratory uncertainty budget. It cannot be added to “±0.02 pH” to claim a better number: the first describes accuracy against a reference, the second describes agreement between repeated readings. At pH 7, ±0.15 pH corresponds to a hydrogen-ion activity range of roughly 10⁻⁷·¹⁵ to 10⁻⁶·⁸⁵, but in a real water sample the electrode also responds to ionic strength, junction potential and temperature. A 0.1 °C temperature resolution is finer than a typical 0.5 °C accuracy claim and does not mean the sample temperature is known to 0.1 °C.

**Protocol detail the page omits.** The manual gives the pH register as `0x0000`, an intercept register at `0x0010`, a broadcast address query using “quantity 0” and an address-change register at `0x0050`. The same page states default address `0x10` and shows some example frames with address 1. Do not copy the address-1 examples verbatim to a factory-fresh probe: substitute `0x10`, recompute CRC16, and read back the result.

### Specifications the manual does not publish

The manual is a product sheet plus a short command note, not a metrological datasheet. It does not publish the electrode type in detail, the glass membrane composition, the reference element, the liquid-junction design, the minimum immersion depth, the response time to 90 % of a step (t90), the allowable flow velocity, the maximum suspended-solids level, the cable jacket or conductor material, the connector pinout table in text, or a process-temperature-pressure derating curve. It gives no temperature-register address or temperature-compensation command even though a temperature range and “manual temperature compensation” are listed. It also gives no firmware-update method, no serial-number query, no factory-reset command, no orderable spare-part numbers beyond the probe itself, and no package mass or packing list.

These omissions affect engineering. A 0–60 °C range and 0.6 MPa pressure rating do not make the probe suitable for steam, hygienic clean-in-place, strong hydrofluoric acid or a continuously abrasive slurry. The IP68 claim explicitly excludes the connector, so a submerged cable joint needs its own enclosure. The three-point calibration buffers are named in the manual, but buffer lot certification, shelf life and temperature tables are supplied by the buffer manufacturer, not by Dragino. For those properties, ask the manufacturer or run a site-specific evaluation; the absence of a published value is not evidence that any value is acceptable.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook records the pH probe in two rows; one is priced at IoT-Shop and the other at EXP-Tech. Missing cells mean no offer was captured, not that the product is unavailable.

| Retailer     | Workbook listing                 | Price in captured row  | SKU / note                                               |
| ------------ | -------------------------------- | ---------------------- | -------------------------------------------------------- |
| IoT-Shop     | DR-PH01 Water Quality Probe (PH) | €178.38 incl. 19 % VAT | No SKU recorded in that pH row                           |
| EXP-Tech     | Dragino DR-PH01 water pH sensor  | €180.70 excl. VAT      | SKU `DR-PH01`                                            |
| Antratek     | No DR-PH01 row captured          | —                      | Not evidence of no stock                                 |
| Other pH row | Dragino DR-PH01 water pH sensor  | No price captured      | Confirm whether this is a duplicate or a procurement row |

**Price context.** The probe is in the same order band as a complete low-cost IoT sensor, so the bill of materials must include a host or Modbus logger, a power supply, mounting hardware and calibration buffers. A WQS-LB/LS is not included at the probe price. Retailers also use the phrase “water quality probe” without saying “pH” in the short title; verify the SKU rather than a product photo. The workbook contains no evidence that the two rows are different revisions, and no teardown or performance test was available to validate the retailer descriptions.

### The official illustrations: what each figure shows

![Dragino DR-PH01 pH probe](https://wiki.dragino.com/assets/images/DR-PH01-949f7c2ab994e9558e62ee07b2115a21.jpg)

_DR-PH01 glass-bulb pH probe with RS485 transmitter, threaded body and 5 m lead. Source: Dragino DR-PH01 §1._

![DR-PH01 wiring](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Wiring illustration for the DR-PH01: DC supply and RS485 A/B; confirm pin order before power. Source: Dragino DR-PH01 §1.2._

![DR-PH01 mechanical drawing](https://wiki.dragino.com/assets/images/image-20240714174241-2-cce844df8cb803110e5a9e6372376630.png)

_Mechanical drawing of the threaded pH probe body; use it for orientation, not as a fabrication tolerance. Source: Dragino DR-PH01 §1.3._

![DR-PH01 submerged installation](https://wiki.dragino.com/assets/images/image-20240718191348-6-eda77a722a1173775104e33c53740e1c.png)

_Submerged installation: the lead passes through a waterproof pipe and the 3/4-inch thread seals to it. Source: Dragino DR-PH01 §1.4._

![DR-PH01 pipeline installation](https://wiki.dragino.com/assets/images/image-20240718191336-5-65dd159518a11c43e9b1f5c8a536cc33.png)

_Pipeline installation through the 3/4-inch thread shown in the official installation notice. Source: Dragino DR-PH01 §1.4._

![WQS-LB FPort 2 real-time sensor table](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_WQS-LB/LS FPort 2 real-time sensor layout, where the pH slot is decoded alongside the other fitted probes. Source: Dragino WQS-LB/LS §2.2.2._

### What is in the box, what must be ordered separately, and what the manual does not list

The official page has no numbered packing list. It does show the probe with a **protective bottle containing soaking solution** at the front end, a 5 m lead and the threaded body. Treat those as part of the supplied probe assembly, but verify the bottle, connector and cable length on the reseller's dispatch note: the workbook price rows do not state a box contents list.

| Item                                            | Supplied with the DR-PH01? | Notes                                                                             |
| ----------------------------------------------- | -------------------------- | --------------------------------------------------------------------------------- |
| DR-PH01 probe body and 5 m cable                | Yes, as the product        | The cable length is printed in §1.1                                               |
| Protective storage bottle and soaking solution  | Shown in the manual        | Keep the glass bulb wet during storage                                            |
| 3/4-inch waterproof pipe / process fitting      | **No**                     | The manual describes fitting it to a customer-supplied threaded pipe or tank port |
| WQS-LB/LS or Modbus master                      | **No**                     | Required to power, poll and (for LoRaWAN) uplink the reading                      |
| 7–30 V DC power supply                          | **No**                     | A 12 V regulated rail is typical                                                  |
| Calibration buffers 9.18, 6.86, 4.01 and KCl    | **No**                     | Consumables for commissioning and maintenance                                     |
| Mounting bracket, junction box, extension cable | **No** as standard         | Buy only if the installation needs them                                           |

Do not discard the protective bottle: the glass electrode must stay hydrated, and a dry bulb can take hours to recover. Before first use, loosen the cap, remove the probe, rinse the bulb with pure water and inspect for cracks or salt deposits. Keep the original box and serial label for the asset record.

### Modbus frames, register scaling and worked payload decoding

The DR-PH01 uses standard Modbus-RTU function code `03` (read holding registers) and function `06` (write one register). The factory bus settings are **9600 baud, 8-N-1**. The pH value is register **`0x0000`**, a 16-bit unsigned reading scaled by 100. A documented example uses slave address `0x10`:

| Direction      | Hexadecimal frame           | Meaning                                                              |
| -------------- | --------------------------- | -------------------------------------------------------------------- |
| Master → probe | `10 03 00 00 00 01 87 4B`   | Read one register at 0x0000 from address 0x10                        |
| Probe → master | `10 03 02 02 AE C4 9B`      | Address 0x10, function 03, two data bytes, value 0x02AE, CRC `C4 9B` |
| Conversion     | `0x02AE = 686`; `686 / 100` | **6.86 pH**                                                          |

The reply bytes `02 AE` are big-endian: the high byte comes first. Do not read them as a little-endian `AE 02` (44,546), and do not divide by 1,000 or 10. The example is a useful bench test because 6.86 pH is also the middle buffer. If the probe is fresh, the actual reply will not necessarily be 6.86; the frame shows only the format and scale.

The CRCs in the manual are worth checking before use. A Modbus CRC-16 is calculated over the address through the last data byte, low byte transmitted first. When a frame is copied into a different address (for example, changing address 1 in a sample to address 0x10), the CRC changes; a generic “same frame with only the first byte changed” will be rejected. Use a Modbus tool's CRC function or a small script, and compare both low and high bytes.

**Address query and change.** The manual's broadcast query is `FE 03 00 50 00 00 51 D4`, sent with only one slave connected. The reply is described as a four-byte payload containing the actual address and version (the printed table's byte-count cell is malformed). To change an address, the sample writes `00 02` to register `0x0050` with function `06`: `01 06 00 50 00 02 08 1A`. For a factory DR-PH01, use its actual current address (`0x10`) as the first byte rather than copying `01`. The pH article prints no valid address range; the sibling DO1/DO2 article gives 1–119, so confirm before assigning an address above 119.

**Intercept.** Register `0x0010` is the “modify intercept” register. The example `10 06 00 10 00 64 8A A5` writes decimal 100 (`0x0064`) at address 0x10; the text describes changing an intercept of 1 with a ×100 scale. The prose and the table's “default is 0” wording are not a complete calibration formula. Record the factory value before writing it, and use the three-point calibration registers rather than trying to trim a pH offset by guesswork. The page does not publish a separate temperature register, so the WQS host's temperature field is not a documented DR-PH01 Modbus read.

**Three-point calibration registers.** With the electrode stable in the named buffer, function `06` writes `0xFFFF` to the calibration register: `10 06 00 20 FF FF 8A F1` for 9.18 pH, `10 06 00 21 FF FF DB 31` for 6.86 pH, and `10 06 00 22 FF FF 2B 31` for 4.01 pH (the manual calls the last one 4.00 in one sentence). The fixed payload `FF FF` is a trigger, not the buffer value. Rinse in distilled water between buffers, shake off bubbles and allow each reading to stabilise before triggering.

### Configuring the address, intercept and three-point pH calibration

There is no vendor configuration app for the DR-PH01; configuration is a Modbus session over the RS485 pair. Work from a known address, one probe on the bus, and a notebook that records the raw reply. The manual's own examples use both address 1 and address 0x10, so substitute the actual address and re-check the CRC rather than copying a frame blindly.

**A safe bench sequence.** (1) Power the probe from a current-limited 12 V supply within its 7–30 V range. (2) Set the USB-RS485 adapter to 9600 8N1 and read register `0x0000` at `0x10`. (3) If it does not answer, connect only this probe, send `FE 03 00 50 00 00 51 D4`, and parse the reply's address byte. (4) Decide a unique site address and write it to `0x0050` with function `06`; stay inside the 1–119 range printed on the sibling DO1/DO2 article, because the pH article itself prints none. (5) Re-query at the new address and write the address on the asset sheet and cable tag.

**Buffer calibration.** Use fresh pH 9.18, 6.86 and 4.01 standards at the same temperature as the sample, with the electrode rinsed in distilled water and gently blotted — never wiped, because the glass bulb scratches. Put the bulb in the first standard, wait for a stable reading, write `0xFFFF` to `0x0020`; rinse, repeat at 6.86 and write `0x0021`; rinse, repeat at 4.01 and write `0x0022`. The order is the manual's order, but the underlying aim is a low, neutral and high anchor across the range. Do not reuse buffer: contamination is a common reason a calibration appears to “undo itself”. After the sequence, read a check buffer or a reference sample that was not used for calibration.

**Intercept and maintenance limits.** The manual lists an intercept register at `0x0010` and an example writing `0x0064`, but gives no complete offset equation; do not treat an arbitrary write as equivalent to calibration. The official maintenance text recommends calibration before use and every three months in long service, with frequency adjusted for fouling and chemical deposition. Replace the electrode when ageing, slow response or slope loss persists after cleaning. Record both the calibration date and the next due date.

### Downloads and technical documents

| Document or resource                       | What it contains                                                                      | Where to get it                                                                                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| DR-PH01 wiki article                       | Specification, wiring, installation photos, maintenance, RS485 frames and calibration | [Dragino Documentation Center](https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-ph01-water-ph-sensor)          |
| Water Quality Sensor Transmitter Datasheet | The page's linked product datasheet entry                                             | The official article's “Water Quality Sensor Datasheet” section                                                                   |
| WQS-LB/LS manual                           | Host power, Modbus polling, FPort 2/3 payloads and host calibration commands          | [Dragino WQS-LB/LS documentation](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/) |
| Dragino end-node decoder                   | Payload decoders for Dragino LoRaWAN hosts, including the WQS family                  | [dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder/tree/main/)                                        |
| Modbus command references                  | Base Modbus-RTU framing and CRC-16 specification                                      | Modbus Organization specification; CRC is not supplied by Dragino as source code                                                  |
| Calibration buffers                        | pH 4.01, 6.86 and 9.18 certified standards with temperature tables                    | A certified buffer supplier; not included in the probe box                                                                        |

No PDF firmware, PC configuration utility, CAD model or STEP file is linked from the DR-PH01 article. The mechanical drawing is an illustration, not a dimensioned manufacturing drawing. If a procurement package needs a CAD model or a certified calibration certificate, request it from the supplier and record the answer; do not convert pixels from a web image into fabrication dimensions.

### Frequently asked questions

**Is the DR-PH01 LoRaWAN?** No. It is an RS485 Modbus electrode. A WQS-LB/LS or another Modbus logger is required for LoRaWAN. The WQS host has the LoRa radio and network keys; the probe has neither.

**What address does it ship with?** The manual prints default address **`0x10`**. Some command examples use address 1. Query with the broadcast `FE` sequence while only one probe is connected and use the returned address rather than trusting a copied example.

**Can I read pH directly from the two data bytes?** Yes: read register `0x0000`, combine the high and low bytes as a big-endian 16-bit unsigned integer, then divide by 100. `02 AE` is 686, so 6.86 pH. Always verify the CRC first.

**Why does the probe give a stable but wrong pH?** Check calibration and temperature first, then the reference junction and glass bulb. A dry bulb, bubble, protein film or blocked junction shifts the reading. Soak/clean by the manual's method, re-rinse in distilled water and recalibrate with fresh 6.86/4.01/9.18 buffers.

**Do I need to calibrate every month?** The manual recommends calibration before use and every three months for long-term service, adjusted for the application's dirt and chemical load. Many sites calibrate after cleaning or when a check standard shows drift; the three-month figure is a recommendation, not a guarantee.

**Can it be submerged continuously?** The body claims IP68 except at the connector and a maximum pressure of 0.6 MPa. The manual shows submerged and pipeline installations with a 3/4-inch thread and a waterproof pipe for the lead. Keep the connector out of water and ensure the cable entry is sealed; an IP68 probe with a wet connector is not protected.

**Does it measure temperature too?** The specification lists a 0–60 °C temperature range and a 0.1 °C resolution, but the RS485 command pages printed here provide only pH and calibration/intercept registers. Confirm the temperature-register map with Dragino before designing a temperature-compensated loop.

**Which cleaning chemicals are allowed?** For passivation the manual gives 0.1 M HCl for 24 h, then 3.3 M KCl for 24 h; for severe passivation it mentions 4 % HF for only 3–5 seconds, followed by pure water and KCl. HF is hazardous and must be handled by trained staff. Do not use abrasive cleaning on the glass bulb.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino DR-PH01 water pH probe is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality probes, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino DR-PH01 water pH probe is **`0x10`**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: DC 7–30 V, less than 0.5 W. A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino DR-PH01 water pH probe is:

`10 03 00 00 00 01 87 4B`

The documented reply is:

`10 03 02 02 AE C4 9B`

For this reply, `0x02AE` = 686, and dividing by 100 gives **6.86 pH**. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

The DR-PH01 uses a three-point calibration at pH **9.18, 6.86 and 4.01**, triggered by writing `0xFFFF` to registers `0x0020`, `0x0021` and `0x0022` at the probe address. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. For pH, shake air bubbles from the glass bulb, immerse it fully, stir gently and then let the sample stand before recording the value. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino DR-PH01 water pH probe draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. At the manual's worst-case figure of **0.5 W**, a 12 V rail supplies `42 mA` per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

At 12 V a single DR-PH01's `< 0.5 W` limit is `0.5 / 12 = 0.0417 A`, about **42 mA**. Three DR-PH01 probes would therefore draw roughly `3 × 42 = 126 mA`, or **1.5 W**, before the WQS-LB/LS host's own radio and logging load. A 12 V, 0.5 A supply leaves 158 mA of nominal headroom for the host and start-up; a 1 A supply is a more comfortable bench choice. At 24 V the same 0.5 W is about 21 mA per probe, but the minimum 7 V requirement on a long cable still needs measuring at the probe, not at the PSU.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

The WQS manual describes a controllable +12 V output on the logger and an 8500 mAh Li-SOCl₂ LB battery rated for the logger's low-power duty cycle; it does not publish a continuous current rating sufficient to assume three 42 mA probes can run from the LB cell indefinitely. A 12 V, 1 A mains or solar-fed regulator is the safer probe rail. If a solar installation must run probes at night, calculate the 12 V load separately: 126 mA × 12 h = 1,512 mAh per night for three probes, already a substantial fraction of an 8500 mAh primary cell before logger overhead and derating. Primary Li-SOCl₂ cells are not designed for recharge; do not wire a solar charger directly to an LB pack.

The DR-PH01 has no battery. The WQS-LB's 8500 mAh Li-SOCl₂ cell is a primary cell for the logger; the LS variant adds a solar-charged Li-ion battery. Never connect a 12 V probe directly to a battery terminal, and never substitute a higher voltage because a supply is “only used for the probe”. Reserve the logger's battery budget for the radio, and power the electrodes from a regulated supply sized for their continuous current.

#### Worked example 3 — voltage drop on a long extension

The supplied cable is 5 m. Adding a Dragino extension increases both conductor resistance and the chance of noise pickup. For a two-wire DC feed, the loop resistance is twice the one-way conductor resistance; the drop is `V_drop = 2 × L × I × r`, where `r` is ohms per metre for the conductor size. Even a 1 V drop matters at the low end of a 7–30 V probe: measure the voltage **at the probe terminals**, not at the power supply. If the terminal voltage falls below the model's minimum, use a shorter cable, a larger conductor or a higher regulated rail within the allowed range.

### Acceptance testing and performance baseline

A water-quality electrode is accepted on a Modbus bus and then on the host's uplink. There is no join, activation or network-server step on the probe page; those belong to the WQS-LB/LS host. Record the raw reply and the reference value at every stage.

| Check                | How to verify                                                            | Pass criterion / record                                                     |
| -------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| Supply at the probe  | Measure DC voltage and current at the probe terminals, not at the PSU    | Inside the printed supply range; stable when the pump or host transmits     |
| Bus continuity       | Confirm A/B polarity and unique address; query with the documented frame | Exact reply length, valid CRC, expected address                             |
| Protocol settings    | Confirm 9600 baud, 8N1, Modbus-RTU                                       | Matches the manual; no parity or stop-bit mismatch                          |
| Register scaling     | Decode the raw register pair using the formula on this page              | Reproduces the manual's worked example before installation                  |
| Stability            | Leave the probe in a settled sample and log raw values                   | Reading settles within the manual's stated response behaviour               |
| Reference comparison | Compare with a recently calibrated meter or prepared standard            | Agreement consistent with the quoted accuracy and the reference uncertainty |
| Temperature check    | Read the temperature register and compare with a thermometer             | Within the quoted temperature accuracy; note the compensation setting       |
| Host uplink          | Read FPort 2 (real time) and, if enabled, FPort 3 (datalog)              | The slot for this probe is present and decoded in engineering units         |
| Installation         | Inspect immersion, flow, air bubbles, cable gland and strain relief      | No dead cavity; sensing face fully wetted; connector protected              |

### Maintenance and inspection

The manual's maintenance rules are more specific than “clean it occasionally”. Store the glass bulb in a protective bottle with pH 4.00 buffer/KCl soaking solution (25 g analytical-grade KCl in 100 mL pure water is the stated 3.3 M preparation). Rinse with deionised water before and after measurement, shake bubbles off the bulb, and never let the bulb strike a hard object. For organic or particulate film, clean according to the contaminant; for passivation, soak in 0.1 M HCl for 24 h and then 3.3 M KCl for 24 h. A 4 % HF dip of 3–5 s is an extreme, hazardous fallback, not routine cleaning. Calibrate before use, every three months in long service, and replace the electrode when response or slope does not recover.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Clean-water tank or aquaculture loop.** Mount the probe in the 3/4-inch side-wall fitting with the sensing end fully wetted, power it from a regulated 12 V rail, and poll with a WQS-LB. Record pH every 15–60 min; the logger's FPort 2 pH slot is enough, with FPort 3 datalog enabled only when an audit trail is required. A second probe at the opposite tank wall is a cheap check on stratification.
* **Pipeline sampling.** Use the pipeline-thread installation on the page. Keep a flow-through sampling cup or bypass so the electrode can be removed and calibrated without draining the line. Do not install on the dead leg of a tee; the manual's installation photos show a through-flow arrangement.
* **Municipal or industrial consent monitoring.** Put the probe downstream of a sample pump and upstream of any chlorination point if the process allows. Compare with a grab sample at commissioning and after each calibration. Because pH is logarithmic and the manual quotes ±0.15 pH, a 0.1 pH operational alarm is tighter than the probe's own accuracy claim and should be justified by a site uncertainty study.
* **Temporary survey.** For a short campaign, a battery-powered WQS-LB and a portable 12 V pack can run a single probe; keep the connector above water and log the pack voltage. Do not leave the glass bulb dry between sites: carry it in the KCl bottle.

### Troubleshooting

| Symptom                                               | Likely cause                                                           | Fix                                                                                                              |
| ----------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| No reply at all                                       | No supply, reversed A/B, wrong address or wrong port settings          | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                              |
| Reply is garbled or CRC fails                         | Baud/parity mismatch, ground reference missing, long unshielded branch | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch                         |
| Reading is exactly a boundary value                   | Probe disconnected or register not populated                           | Check wiring and the host sentinel; do not treat a sentinel as a measurement                                     |
| Reading is plausible but wrong                        | Wrong scaling, temperature-compensation setting or calibration         | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration                |
| Reading drifts quickly                                | Fouling, bubbles, low flow, old standard or electrode ageing           | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                            |
| Reading jumps with a pump                             | Electrical noise or supply sag                                         | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage            |
| Host shows no probe slot                              | Host probe list/address or decoder does not match the fitted model     | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again                    |
| Reading stuck near 7.00 or changing very slowly       | Dry glass bulb, bubble under the bulb, or blocked junction             | Rehydrate in KCl, shake bubbles off, clean the junction by the manual's contaminant-specific method, recalibrate |
| Calibration succeeds in one buffer and fails the next | Dirty electrode, contaminated buffer, or wrong buffer order            | Rinse with distilled water between buffers; use fresh 9.18/6.86/4.01; check the frame's address and CRC          |
| Reading drifts upward/downward after a few weeks      | Biofilm or mineral scale; reference junction ageing                    | Inspect and clean; compare a check buffer; schedule replacement if slope does not recover                        |
| Host pH slot is `0` or a sentinel                     | Host probe list does not include the pH model or the probe is absent   | Confirm the probe address on the bus, configure the WQS probe set, then read FPort 2 again                       |

### References and validation

This page was written from the Dragino Documentation Center article for DR-PH01 -- Water PH Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino DR-PH01 water pH probe was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-ph01-water-ph-sensor

* **Address examples are inconsistent.** The manual states default address `0x10` and shows a pH read at `0x10`, but the address-query/change and calibration sections show address `0X01` and the broadcast example response table is malformed. Use `0x10` for a factory unit and recompute CRC after any address change.
* **Buffer name and intercept wording drift.** The third buffer is called 9.18/6.86/4.01 in the calibration steps and “4.00” in one sentence; the intercept example says “intercept 1” while the frame writes `0x0064` (100) and the text mentions a ×100 factor. Neither is a complete calibration equation, so record the factory value before writing.
* **IP68 is qualified.** Every IP68 mention on the page adds “except at the connector interface”; the 5 m cable and the 3/4-inch thread do not make the connector submersible by themselves.
* **Typographical issues are visible.** “Mechinical Drawing”, “PH” capitalisation, duplicated paragraphs and several inconsistent table byte-count cells appear on the reviewed page. They are documentation-quality defects, not extra specifications.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-ECK EC probes](dragino-eck-ec-probes.md) · [DR-ORP1 ORP probe](dragino-dr-orp1-orp-probe.md) · [DR-DO1/DO2 dissolved oxygen](dragino-do1-do2-dissolved-oxygen.md) · [DR-CL residual chlorine](dragino-cl-2ml-10ml-residual-chlorine.md) · [DR-TS turbidity probes](dragino-ts-turbidity-probes.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
