---
description: >-
  Dragino DR-DO1 and DR-DO2 dissolved-oxygen probe guide: 0x14 and 0x21 Modbus
  frames, DO2 float scaling, address 1–119 change, 4–20 mA impedance, wiring,
  WQS logging, maintenance, prices and troublesho
keywords:
  - Dragino DR-DO1
  - Dragino DR-DO2
  - dissolved oxygen probe RS485
  - DO probe Modbus 0x14
  - DO2 seawater dissolved oxygen
  - DR-DO1 4-20mA output
  - dissolved oxygen register 0x0014
  - DR-DO2 IEEE float 0x0000
  - dissolved oxygen 6 bar IP68
  - DO probe WQS-LB decoding
  - atmospheric pressure register 0x1022
  - DO zero-point calibration 0x1010
  - Dragino DO probe price
  - dissolved oxygen sensor troubleshooting
---

# Dragino DR-DO1 and DR-DO2 Dissolved-Oxygen Probes: Modbus Frames, Salinity and Integration

{% hint style="info" %}
**RS485 Modbus-RTU dissolved-oxygen electrodes for clean water (DR-DO1) and seawater (DR-DO2).** Both cover 0–50 °C and up to 6 bar, with 0.01 mg/L resolution and a 5–24 V DC supply. They are sensing electrodes, not LoRaWAN nodes; their address and frame differences must be checked before adding either one to a WQS-LB/LS or third-party Modbus master.
{% endhint %}

### What Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes is — and what it is not

The DR-DO1 and DR-DO2 are **dissolved-oxygen (DO) electrodes with an integrated Modbus-RTU transmitter**. Dissolved oxygen is the concentration of oxygen gas held in water, reported in milligrams per litre (mg/L); it is the basic health signal for aeration tanks, fish ponds and rivers, and a fast indicator of organic load, algal activity or a failing aerator. The probe provides a second reading in degrees Celsius, which lets a host compensate or alarm on temperature even though the article does not print the compensation equation.

| Property                   | Official value                                         |
| -------------------------- | ------------------------------------------------------ |
| Models                     | **DR-DO1** for ordinary water; **DR-DO2** for seawater |
| Measurement range          | 0–20 mg/L; 0–50 °C                                     |
| Accuracy                   | ±3 % and ±0.5 °C                                       |
| Resolution                 | 0.01 mg/L; 0.01 °C                                     |
| Maximum operating pressure | 6 bar                                                  |
| Output                     | A: 4–20 mA current loop; B: RS485 Modbus-RTU           |
| Supply                     | 5–24 V DC, ≤0.5 W                                      |
| Ambient temperature        | 0–60 °C                                                |
| Ingress protection         | IP68, except at the connector interface                |
| Cable                      | 5 m                                                    |

The distinction between the two models is the intended water chemistry, not a different measured range: the article says DO1 is for ordinary waters and DO2 is for seawater. In practical terms, a seawater installation needs the DO2 order code and the DO2 register map, because the official frame examples use a different address and a different three-float response. Do not assume that a DO1 bought for a brackish tank can be re-addressed to behave like a DO2, and do not set a third-party polling template from the DO1 example and point it at a DO2 without changing register and scaling.

**It is a probe, not a radio node.** Neither model contains LoRaWAN, a battery or a join procedure. Power comes from an external 5–24 V DC rail and the measured values are read over RS485. The normal host is a Dragino WQS-LB/LS water-quality logger, which can power and poll up to three probes and puts dissolved oxygen into its LoRaWAN FPort 2 real-time payload and FPort 3 datalog. A PLC, USB-RS485 adapter or industrial gateway is equally valid if it implements the frames printed on this page. The workbook currently contains a commercial row for DR-DO1 only; DR-DO2 is documented by Dragino but absent from the 18 December 2026 comparison file.

### Variant, probe and order-code matrix

| Order / output choice | What the manual says                                                    | Practical meaning                                                               |
| --------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **DR-DO1**            | For ordinary waters; 0–20 mg/L, 0–50 °C; 5 m cable                      | Standard freshwater probe; the workbook lists this model at all three retailers |
| **DR-DO2**            | For seawater; same headline range and accuracy                          | Marine/seawater body; no retailer row in the reviewed workbook                  |
| Output A              | 4–20 mA current loop; external loop impedance depends on supply voltage | Use only with a current-input receiver whose burden matches the table below     |
| Output B              | RS485, standard Modbus-RTU, 9600 8N1                                    | Use with WQS-LB/LS or any compatible Modbus master                              |
| Reserved cable cores  | Orange and yellow are drawn as floating in the wiring figure            | Leave them insulated and unconnected; do not use them to carry the loop supply  |

The article presents output A and output B as signal options, not as separate order codes with published suffixes. Ask the supplier to confirm which output is fitted to the unit being quoted before designing an analogue input. The RS485 frames below apply to output B only. The current-loop table is included because the manual prints it, but it gives no current-to-DO scaling, so a 4–20 mA receiver cannot be commissioned from this page alone without Dragino's conversion table.

### Official specifications

| Parameter                         | DR-DO1 / DR-DO2 official specification                                                |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| Dissolved-oxygen range            | 0–20 mg/L                                                                             |
| Dissolved-oxygen resolution       | 0.01 mg/L                                                                             |
| Dissolved-oxygen accuracy         | ±3 % (as printed; the article does not add a reference unit or calibration condition) |
| Temperature range                 | 0–50 °C                                                                               |
| Temperature resolution / accuracy | 0.01 °C / ±0.5 °C                                                                     |
| Maximum operating pressure        | 6 bar                                                                                 |
| Power supply                      | 5–24 V DC                                                                             |
| Power consumption                 | ≤0.5 W                                                                                |
| Ambient temperature               | 0–60 °C                                                                               |
| Signal options                    | 4–20 mA current loop, or RS485 Modbus-RTU                                             |
| RS485 settings                    | 9600 baud, no parity, 8 data bits, 1 stop bit                                         |
| Isolation / protection            | IP68, except at the connector interface                                               |
| Cable length                      | 5 m                                                                                   |

**4–20 mA loop impedance table (as printed):** 9 V supply <250 Ω; 12 V <400 Ω; 20 V <500 Ω; 24 V <900 Ω. The table starts at 9 V even though the probe supply is specified from 5 V, so a 5–8 V current-loop installation has no published burden limit and should be checked with Dragino. For a 12 V loop, the receiver's total series burden — sense resistor, isolator and cable resistance — must remain below 400 Ω according to this table.

### Specifications the manual does not publish

The article does not publish the sensing principle (galvanic cell, polarographic cell or optical fluorescence), the response-time constants, the minimum flow, the salinity correction equation, the pressure-compensation equation, the DO calibration procedure beyond the single zero-point write, or the 4–20 mA value mapping. It also omits the Modbus address range except in the DO1 address-change example, where the range is stated as **1–119**, and it does not say whether the DO2 shares that limit. The manual prints one power figure for both signal options without stating the loop-side voltage drop. These omissions matter for tenders: request a calibration certificate, a response-time statement and a 4–20 mA scaling table directly from Dragino before accepting an analogue or regulatory installation.

The DO1 and DO2 command examples are also not fully symmetric. DO1 reads two holding registers with function `03` and scales the integer by 100; DO2 reads six registers at `0x0000` and returns three big-endian IEEE-754 floats. The examples show what works for the named model but do not explain whether DO2 also answers the DO1 holding registers `0x0014` and `0x0011`. Treat the two maps as model-specific until confirmed.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer comparison workbook contains **one** dissolved-oxygen row:

| Retailer | SKU       | Price in workbook                  | What the row means                 |
| -------- | --------- | ---------------------------------- | ---------------------------------- |
| IoT-Shop | DG-DR-DO1 | €341.41 incl. VAT                  | DR-DO1, normalised URL-derived SKU |
| Antratek | DR-DO1    | €391.51 incl. VAT / €329 excl. VAT | DR-DO1                             |
| EXP-Tech | DR-DO1    | €346.95 excl. VAT                  | DR-DO1                             |

There is **no DR-DO2 row** at any of the three retailers. The workbook therefore cannot be used to price the seawater variant, and the absence is not evidence that DO2 has been discontinued. Request a separate quotation by exact `DR-DO2` code. Prices are workbook snapshots, exclude or include VAT only as shown, and do not include the host logger, power supply, mounting hardware or installation labour. The workbook also marks the documentation scope as related host documentation rather than an accessory-specific manual; the live Dragino article reviewed for this page is the dedicated DR-DO1/DR-DO2 page.

### The official illustrations: what each figure shows

![Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes](https://wiki.dragino.com/assets/images/DR-DO1_DO2-a363b77b3ed1f31a24fe5812f728fed5.png)

_DR-DO1 and DR-DO2 bodies with their coiled 5 m leads; DO2 is the seawater version. Source: Dragino DR-DO1/DO2 §1._

![DR-DO1 and DR-DO2 six-pin wiring](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Six-pin wiring: red +12 V, black GND, white RS485-A and green RS485-B; orange and yellow are floating. Source: Dragino DR-DO1/DO2 §1.2._

![DR-DO1 outline drawing](https://wiki.dragino.com/assets/images/image-20240719155308-1-8df207e79e280e33e9b2529f0050bd18.png)

_DR-DO1 mechanical outline, showing the 151.1 mm body and 24 mm diameter. Source: Dragino DR-DO1/DO2 §1.4._

![DR-DO2 seawater outline drawing](https://wiki.dragino.com/assets/images/3962b482-57fd-4c94-8910-0cf2c81b2927-fc11e0a5292009666e2b991f7e809883.png)

_DR-DO2 mechanical outline: 144 mm body, 30 mm diameter and NPT 3/4 thread; confirm the drawing before cutting a tank port. Source: Dragino DR-DO1/DO2 §1.4._

![WQS-LB manual extension reference](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_Small official screenshot of the WQS manual reference from the same Documentation Center section; it is an index cue, not an additional sensor specification. Source: Dragino DR-DO1/DO2 §2._

### What ships in the box and what the workbook does not show

Dragino's article is a technical manual page rather than a commercial packing list. It shows the probe body, the attached **5 m cable** and a six-pin connector, and the specification confirms the 5 m wire length. No separate power supply, USB-RS485 adapter, calibration solution, flow cell or mounting gland is listed on the article, so none should be assumed to be in the box. Ask the reseller to confirm the connector mating part and whether a protective cap is included if the probe will be stored dry.

For procurement, put the exact model, output option and cable length on the order: **DR-DO1** for ordinary water or **DR-DO2** for seawater, with **A (4–20 mA)** or **B (RS485)** stated explicitly. The workbook lists only DR-DO1 and does not name the output option. Record the serial number and the retailer SKU as well as the Dragino model, because the workbook's three DR-DO1 rows use different SKUs (including DG-DR-DO1 at IoT-Shop). Keep the six-pin connector dry and capped during storage; the IP68 claim explicitly excludes the connector interface.

### Modbus payloads: addresses, function codes and two different value layouts

The following frames are quoted from the official RS485 section for **RS485 output B**. All bytes are hexadecimal in transmission order, CRC low byte first as printed. The article's two models do not share one simple register block, so the model must be recorded in the polling template.

#### DR-DO1: 16-bit integer registers, scale by 100

| Quantity                  | Request                   | Reply                        | Decode                                                       |
| ------------------------- | ------------------------- | ---------------------------- | ------------------------------------------------------------ |
| Dissolved oxygen          | `14 03 00 14 00 01 C6 CB` | `14 03 02 03 78 B5 55`       | `0x0378` = 888 → **8.88 mg/L**                               |
| Temperature               | `14 03 00 11 00 01 D6 CA` | `14 03 02 09 A4 B2 6C`       | `0x09A4` = 2468 → **24.68 °C**                               |
| Address query (broadcast) | `FF 03 00 0A 00 02 F1 D7` | `FF 03 04 00 01 00 00 B4 3C` | first register = address `0x0001`; second = version `0x0000` |

These DO1 examples use slave address **0x14** in both requests and replies. The reply's broadcast address remains `0xFF`, which is unusual for a normal unicast query but is exactly what the table prints. Decode the first data register as the address and the second as the version before changing anything.

#### DR-DO2: six registers read as three big-endian floats

The DO2 example sends `21 03 00 00 00 06 C2 A8` to slave `0x21` and receives:

`21 03 0C 3F6AEB52 40E248B0 41E585C5 C5 87`

The byte count is `0x0C` (12 data bytes), followed by three IEEE-754 big-endian floats and the CRC. In the manual's worked decode:

* `3F 6A EB 52` = 0.917653 → **91.8 % oxygen saturation**
* `40 E2 48 B0` = 7.071373 → **7.07 mg/L dissolved oxygen**
* `41 E5 85 C5` = 28.690317 → **28.7 °C**

The DO2 example therefore returns saturation, concentration and temperature in one six-register read, whereas the DO1 examples are separate single-register reads. Confirm endianness in the master: many Modbus tools default to word-swapped floats and will turn these values into nonsense.

#### DO2 support registers

| Action                                | Frame                                                                             | Interpretation                                                                                                          |
| ------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Write atmospheric pressure 101.35 kPa | `21 06 10 22 27 97 70 3E`                                                         | Write `0x2797` = 10,135 to register `0x1022`; the example describes this as 101.35 kPa, implying 0.01 kPa per count     |
| Zero-point calibration                | `21 06 10 10 00 01 4A 6F`                                                         | After stabilisation in oxygen-free water, write `0x0001` to `0x1010`                                                    |
| Address query / change family         | `FE 03 00 50 00 00 51 D4` and `01 06 00 50 00 02 08 1A` in the shared WQS section | The DO article itself states address range 1–119 and uses `0x000A` for address change; do not mix the two register maps |

The atmospheric-pressure write in the table uses address `0x21` while its prose says "device with address 1", another inconsistency to check in the field. Always set the actual address byte and recalculate CRC before sending a write.

### Configuration, wiring and installation decisions that change the reading

**Choose the model and output first.** DO1 is the freshwater electrode and DO2 is the seawater electrode. The wiring figure shows six cores: red to +12 V, black to GND, white to RS485-A, green to RS485-B, and orange/yellow left floating. A 5–24 V DC supply is allowed; 12 V is a convenient common rail and is the voltage used in the wiring drawing. Do not connect the probe to a live cable; the manual's installation notice and the general water-quality practice require wiring with the supply off, then checking polarity and voltage before the master is connected.

**Address recovery and change.** Section 1.1 prints default address `01`, while section 1.6 prints `0x14`; the worked DO1 queries use `0x14`. Treat the example address as the safest bench default and confirm it by reading the address registers. The DO1 section gives a broadcast address query at `FF 03 00 0A 00 02 F1 D7` and says to connect only one slave when broadcasting. Its address-change frame is `01 10 00 0A 00 02 04 00 02 00 00 D2 10`, changing address 1 to 2; the text states the permitted address range is **1–119**. Write the new address once, power-cycle or re-query, and update the polling template and asset label.

**Installation and flow.** The maintenance section says the probe can be placed directly in water without a protective tube and that complex water needs frequent wiping of the sensing face. It does not publish a flow-speed range, a minimum immersion depth or a preferred orientation. Fit the 3/4-inch threaded body into a suitable port or bracket, keep the sensing end fully wetted and free of trapped air, and route the lead through a dry gland. The connector is excluded from IP68, so the cable entry must sit above the waterline or inside a sealed junction box. The mechanical drawings give the DO1 and DO2 outlines; use them for clearance checks, not as machining tolerances.

**Host integration.** On a WQS-LB/LS, set the host's probe list and address to match the DO model, then confirm that the FPort 2 real-time payload contains a plausible DO value and that the host's decoder uses the right scaling. The WQS manual's FPort 2 real-time layout contains slots for dissolved oxygen alongside the other water-quality probes; a missing probe can appear as a sentinel and must not be read as 0 mg/L. If a third-party Modbus master is used, poll the documented holding registers at a rate appropriate to the site and keep the CRC check enabled. The probe has no LoRaWAN identity of its own.

**Calibration and pressure.** The only written calibration action on this page is the DO2 zero-point write to `0x1010` after the reading stabilises in oxygen-free water. There is no published span-calibration command, and no calibration solution recipe, so a site that needs a traceable span should ask Dragino or use a calibrated reference meter in the same sample. The DO2 atmospheric-pressure register accepts a pressure in 0.01 kPa counts according to the example; set it to the local barometric pressure if the installation is at altitude or in a pressurised vessel. Do not assume that the DO1 accepts the same `0x1022` register until the model's register map is confirmed.

**Safety and maintenance.** The body is IP68 and rated to 6 bar, but the connector is not. Inspect the sensing face for biofilm, mineral scale and trapped bubbles; wipe as the article directs when the water is complex. Do not open the body or attempt to replace an electrode cell; the article gives no field-service procedure. Keep the probe in water or in the protective cap during storage as the supplier instructs, and record every cleaning and calibration in the asset file.

### Downloads and technical documents

| Item                                       | Where it is published                                                                   | Use                                                                               |
| ------------------------------------------ | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| DR-DO1/DR-DO2 product article              | Documentation Center, `https://docs.dragino.com/.../dr-do1-do2-dissolved-oxygen-sensor` | Specifications, wiring, dimensions, commands and maintenance                      |
| Water Quality Sensor Transmitter Datasheet | Linked from the article's §2                                                            | Datasheet summary for the family; check that the revision matches the probe model |
| Wiring and outline images                  | Inline figures in §1.2 and §1.4                                                         | Installation and connector/pin verification                                       |
| WQS-LB/LS host manual                      | Separate Dragino Documentation Center page                                              | Host power, FPort 2/FPort 3 payload and decoder                                   |
| Retailer comparison workbook               | 18 December 2026 workbook                                                               | DR-DO1 price rows only; no DO2 row                                                |

No firmware, PC configuration tool, CAD model, calibration certificate template or 4–20 mA scaling table is attached to the article. Request those from Dragino or the reseller if the project needs them.

### Frequently asked questions

**Is DR-DO1 a LoRaWAN sensor?** No. It is a wired RS485 or 4–20 mA dissolved-oxygen electrode. A WQS-LB/LS or other host owns the radio and the LoRaWAN uplink.

**What is the difference between DO1 and DO2?** The article says DO1 is for ordinary waters and DO2 is for seawater. Their headline range, accuracy and supply are the same, but their example frames and registers differ; order the seawater model for saline water rather than rewiring a freshwater unit.

**Which address ships by default?** The article is inconsistent: §1.1 says `01`, §1.6 says `0x14`, and the DO1 examples use `0x14`. Confirm with a single-slave address query. The DO1 address-change example allows addresses **1–119**.

**How is DO1 decoded?** Read register `0x0014` for oxygen and `0x0011` for temperature; each unsigned 16-bit value is divided by 100. The example `0x0378` is 8.88 mg/L and `0x09A4` is 24.68 °C.

**How is DO2 decoded?** Read six registers from `0x0000`; the reply contains three big-endian 32-bit IEEE floats: saturation (%), concentration (mg/L) and temperature (°C). The example returns 91.8 %, 7.07 mg/L and 28.7 °C.

**Can I use the 4–20 mA output with a 12 V supply?** The printed burden limit at 12 V is <400 Ω. You also need Dragino's current-to-DO scaling, which the article does not provide; do not invent a linear 0–20 mg/L mapping without confirmation.

**How do I calibrate it?** The article prints only the DO2 zero-point write `0x0001` to register `0x1010` after stabilisation in oxygen-free water, plus an atmospheric-pressure write to `0x1022`. No span-calibration procedure or standard recipe is published.

**How often should it be cleaned?** The article says the probe can be left in water without a protective tube, but complex water needs frequent wiping of the sensing face. Inspect for biofilm and bubbles, and keep the connector dry.

**Why does my DO2 reading look like a huge number?** Check word order and float interpretation. A Modbus tool that swaps the two 16-bit words of each IEEE float will not show 91.8 %, 7.07 mg/L and 28.7 °C.

**Does the workbook quote DO2?** No. The workbook has DR-DO1 rows only; DO2 needs a separate quote.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality probes, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes is **printed as `0x01` in §1.1 and `0x14` in §1.6 — the DO1 examples use `0x14`; confirm it on the unit**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: DC 5–24 V, ≤0.5 W. A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes is:

`DO1 oxygen:` 14 03 00 14 00 01 C6 CB`; DO1 temperature:` 14 03 00 11 00 01 D6 CA`; DO2 block:` 21 03 00 00 00 06 C2 A8\`\`

The documented reply is:

`DO1 oxygen:` 14 03 02 03 78 B5 55`; DO1 temperature:` 14 03 02 09 A4 B2 6C`; DO2:` 21 03 0C 3F6AEB52 40E248B0 41E585C5 C5 87\`\`

For DO1, `0x0378` is 888 → **8.88 mg/L** and `0x09A4` is 2468 → **24.68 °C**. For DO2, the three big-endian floats are **91.8 % saturation**, **7.07 mg/L** and **28.7 °C**. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

The article prints only a DO2 zero-point calibration: after stabilisation in oxygen-free water, write `0x0001` to register `0x1010` (`21 06 10 10 00 01 4A 6F`). For DO2 atmospheric pressure, write `0x2797` (10,135) to `0x1022` (`21 06 10 22 27 97 70 3E`) for the illustrated 101.35 kPa. No span calibration or standard recipe is printed; use an independent calibrated meter and ask Dragino for the missing procedure. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. The manual says to wipe the sensing face frequently in complex water and to let the probe stabilise before the zero-point write. Allow temperature and oxygen exchange to settle, remove bubbles from the membrane or sensing face, and compare the live reading with a grab sample before enabling periodic uplinks. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. The DO1/DO2 article prints **≤0.5 W** for the probe. On a 12 V rail that gives at most `0.5 / 12 = 41.7 mA`, rounded here to **≤42 mA** before cable drop and any start-up transient. If a 4–20 mA output is fitted, the current-loop receiver is an additional load and its burden must obey the printed supply-voltage table. On a 12 V rail that works out at **≤42 mA** per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

A single probe at the printed worst case draws about 42 mA on 12 V. A WQS-LB/LS carrying three such probes has a 12 V probe rail budget of about `3 × 42 = 126 mA`, or 1.5 W, plus the logger itself. A 12 V, 0.5 A regulated supply leaves roughly 374 mA of headroom at that nominal figure, but the logger’s own current and cable drop must be added. Measure the actual load because the article covers both outputs with one power figure and does not state the DO2 float mode current separately.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

The probe supply lower limit is 5 V, which is unusual for an industrial electrode; do not assume that a long 5 m lead or a 4–20 mA loop will still work at the bottom of the range. Keep the 4–20 mA receiver burden within the printed table (<250 Ω at 9 V, <400 Ω at 12 V, <500 Ω at 20 V, <900 Ω at 24 V). For a DO2 in a pressurised line, the electrical budget does not change with pressure, but the 6 bar limit applies to the body and not to the connector.

Neither probe contains a battery. The WQS-LB 8500 mAh Li-SOCl₂ cell is a logger battery and the WQS-LS solar battery is sized for periodic uplinks; an oxygen electrode left powered continuously needs its own rail. Do not connect the probe directly to a battery terminal or to an unregulated solar panel. Fuse the probe supply and separate the return from pumps and aerators, whose switching noise can corrupt RS485 frames.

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

The manual says the probe may be placed directly in water without a protective tube and that complex water requires frequent wiping of the sensing face. Check for biofilm, scale and trapped bubbles, keep the six-pin connector out of water, and do not open the sealed body. The article does not give a cleaning chemical, electrode replacement interval or membrane replacement procedure; follow Dragino’s support advice rather than abrasive cleaning.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Aeration basin monitoring.** Fit DO1 in a well-mixed zone below the surface, away from the diffuser plume, and read both oxygen and temperature. Compare with a handheld meter at commissioning; a sharp drop with a rise in temperature can indicate an aeration fault before a grab sample shows it.
* **Aquaculture pond or recirculating tank.** A DO2 or DO1 installation, chosen for salinity, gives a continuous low-level alarm signal. Protect the connector in a dry junction box and place the probe where fish and nets cannot strike the cable.
* **Coastal or seawater treatment.** Use DR-DO2 for the seawater application named in the manual and configure the master for the six-register float block. Verify the address `0x21` example and the atmospheric-pressure register before connecting to a WQS host.
* **Portable spot checking.** A 5 m cable and 5–24 V supply make the probe usable on a bench or service cart with a USB-RS485 adapter. Power it from a regulated bench supply, take one DO1 or DO2 frame at a time, and record the raw bytes alongside the lab reference.

### Troubleshooting

| Symptom                                      | Likely cause                                                                   | Fix                                                                                                   |
| -------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| No reply at all                              | No supply, reversed A/B, wrong address or wrong port settings                  | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                   |
| Reply is garbled or CRC fails                | Baud/parity mismatch, ground reference missing, long unshielded branch         | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch              |
| Reading is exactly a boundary value          | Probe disconnected or register not populated                                   | Check wiring and the host sentinel; do not treat a sentinel as a measurement                          |
| Reading is plausible but wrong               | Wrong scaling, temperature-compensation setting or calibration                 | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration     |
| Reading drifts quickly                       | Fouling, bubbles, low flow, old standard or electrode ageing                   | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                 |
| Reading jumps with a pump                    | Electrical noise or supply sag                                                 | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage |
| Host shows no probe slot                     | Host probe list/address or decoder does not match the fitted model             | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again         |
| No reply                                     | Address conflict, no 5–24 V supply, reversed A/B or wrong output option fitted | Measure supply at the probe; confirm RS485 output B; try one-slave address query; swap A/B            |
| DO1 returns plausible but wrong scale        | Raw register not divided by 100                                                | Decode `0x0014` as unsigned integer and divide by 100; verify with the 8.88 mg/L example              |
| DO2 floats are nonsense                      | Word-swapped float, wrong byte order or wrong start register                   | Read six registers from `0x0000`; set big-endian 32-bit float; verify 91.8 / 7.07 / 28.7              |
| Address read gives 1 while examples use 0x14 | Article default-address conflict                                               | Confirm with the actual unit; record the address and update the polling template                      |
| 4–20 mA loop saturates                       | Receiver burden too high for the supply                                        | Reduce burden below the table (e.g. <400 Ω at 12 V) or raise the supply within 24 V                   |
| DO reading falls after a few days            | Biofilm, bubbles, flow stagnation or connector water                           | Wipe the sensing face; check immersion and venting; keep connector dry; compare with a reference      |
| Temperature reads but DO does not            | Probe register map differs between DO1 and DO2                                 | Use the model-specific request and decode; do not reuse the DO1 register for DO2                      |
| Writing the address gives no reply           | Broadcast address or CRC wrong; multiple slaves connected                      | Disconnect other slaves; recalculate CRC; change address one device at a time and re-query            |

### References and validation

This page was written from the Dragino Documentation Center article for DR-DO1, DR-DO2 -- Dissolved Oxygen Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino DR-DO1 and DR-DO2 dissolved-oxygen probes was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-do1-do2-dissolved-oxygen-sensor

* **The default address disagrees within the article.** §1.1 says address `01`, §1.6 says `0x14`, and every DO1 example uses `0x14`; the DO2 example uses `0x21`. Confirm the address on the actual unit rather than copying one statement.
* **Broadcast semantics are unusual.** The address-query example sends `0xFF` and prints a response with address `0xFF` plus two data registers (address and version); the prose also mentions `0xFE`. The shared water-quality pages use `0xFE` and register `0x0050`, so do not copy that shared address-change frame onto a DO1 without confirming the register map.
* **The 4–20 mA mapping is missing.** The manual includes a loop-impedance table but no formula for converting 4–20 mA to mg/L and no statement of which output option a given order code contains. An analogue installation needs that information from Dragino.
* **The DO2 pressure example uses address `0x21` while its text says address 1.** The register is `0x1022` and the value is `0x2797` for 101.35 kPa, but the address byte must match the actual sensor.
* **The temperature prose contains a copy-paste error.** It says `03 78` is the temperature value in one sentence, immediately after showing `09 A4`; the return frame and the 24.68 °C worked result show that `09 A4` is the correct temperature register.
* **Only DR-DO1 is priceable from the workbook.** DR-DO2 appears in the official article and on the same product-family page but has no IoT-Shop, Antratek or EXP-Tech row in the 18 December 2026 retailer workbook.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-PH01 pH probe](dragino-dr-ph01-ph-probe.md) · [DR-ECK EC probes](dragino-eck-ec-probes.md) · [DR-ORP1 ORP probe](dragino-dr-orp1-orp-probe.md) · [DR-TS turbidity probes](dragino-ts-turbidity-probes.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
