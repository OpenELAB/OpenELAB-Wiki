---
description: >-
  Dragino EC probe guide: compare DR-ECK1.0, DR-ECK10.0 and DR-EC200 ranges,
  K1/K10/four-electrode selection, default Modbus addresses 0x12/0x11/0x01,
  temperature compensation, calibration frames, insta
keywords:
  - Dragino DR-ECK1.0
  - Dragino DR-ECK10.0
  - Dragino DR-EC200
  - EC probe RS485 Modbus
  - DR-ECK1 Modbus address 0x12
  - DR-ECK10 Modbus address 0x11
  - DR-EC200 salinity 70 PSU
  - K1 K10 conductivity electrode
  - four electrode conductivity probe
  - EC probe calibration 1413
  - EC probe 12.88 mS/cm
  - Dragino WQS-LB EC
  - conductivity temperature coefficient 0.2
  - EC probe installation dead cavity
  - Dragino EC troubleshooting
---

# Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200: EC Probe Selection, Modbus, Calibration and Installation

{% hint style="info" %}
**Three RS485 conductivity electrodes covering fresh water to brine.** DR-ECK1.0 reads 0–2,000 µS/cm, DR-ECK10.0 reads 10–20,000 µS/cm and the four-electrode DR-EC200 reads 1–200,000 µS/cm with 0–70 PSU salinity. All run at 9600 8N1 from 7–30 V DC and connect to a WQS-LB/LS or another Modbus master; none contains a radio or battery.
{% endhint %}

### What Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes is — and what it is not

The DR-ECK1.0, DR-ECK10.0 and DR-EC200 are **RS485/Modbus conductivity electrodes**. Conductivity measures how easily a water sample carries electrical current, which makes it a practical proxy for dissolved ions: soft water sits at tens of µS/cm, potable water at hundreds, brackish water in the thousands, and seawater around 50 mS/cm. The three models deliberately split that span so that one probe does not have to resolve a few µS/cm while also surviving brine.

| Model      | Range           | Resolution | Electrode      | Intended span                                                                       |
| ---------- | --------------- | ---------- | -------------- | ----------------------------------------------------------------------------------- |
| DR-ECK1.0  | 0–2,000 µS/cm   | 1 µS/cm    | K = 1          | Fresh water, treated water, low-salinity process water                              |
| DR-ECK10.0 | 10–20,000 µS/cm | 10 µS/cm   | K = 10         | Brackish water, fertiliser/irrigation solution, industrial process water            |
| DR-EC200   | 1–200,000 µS/cm | 1 µS/cm    | Four-electrode | High-conductivity process water, seawater and brine; also reports 0–70 PSU salinity |

The probe is **not a LoRaWAN node**. It has no radio, antenna, battery or uplink payload. A WQS-LB/LS logger or a third-party Modbus master powers the probe and polls it. In a Dragino system the WQS-LB/LS supplies the radio link and FPort payloads; the EC probe is the replaceable electrode on the shared RS485 bus. The WQS host can read up to three water-quality probes, so an EC probe, pH probe and dissolved-oxygen probe can share one logger if their addresses are unique.

**Do not choose by price alone.** The ECK1.0 has the finest resolution but saturates at 2,000 µS/cm; the ECK10.0 extends the top end but starts at 10 µS/cm and reports in 10 µS/cm steps; the EC200 covers nearly the whole aqueous range but is the four-electrode, higher-priced model — where both are listed, the December workbook shows it at roughly twice the ECK1.0 price. For a seawater or brine line, the four-electrode EC200 is the only listed model that reaches 70 PSU salinity. For a low-conductivity loop, an ECK10.0 may have no usable value near zero, even though 0 appears somewhere on its display.

### Variant, probe and order-code matrix

The family has three electrical variants, each with its own default Modbus address. There are no regional radio suffixes: any band suffix belongs to the WQS-LB/LS host.

| Order code       | Electrode             | Default address                           | Main distinction                                                        |
| ---------------- | --------------------- | ----------------------------------------- | ----------------------------------------------------------------------- |
| DR-ECK1.0        | K = 1 cell            | `0x12`                                    | 0–2,000 µS/cm; 1 µS/cm resolution; 1413 µS/cm calibration point         |
| DR-ECK10.0       | K = 10 cell           | `0x11`                                    | 10–20,000 µS/cm; 10 µS/cm resolution; 12.88 mS/cm calibration point     |
| DR-EC200         | Four-electrode        | `0x01` (as used in the manual's examples) | 1–200,000 µS/cm; salinity 0–70 PSU; two-point calibration registers     |
| WQS-LB/LS        | LoRaWAN logger        | n/a                                       | Separate host that powers and polls up to three probe-family electrodes |
| DR-6P-YCX-5M/10M | 6-pin extension cable | n/a                                       | WQS-family accessory; confirm connector compatibility and cable length  |
| DR-CAP-SE        | Capacitive soil probe | n/a                                       | Different product; it is not an EC electrode for water                  |

**Why K matters.** The cell constant K is the ratio of the electrode plate spacing to area. A K = 1 cell concentrates the current for low-conductivity samples; a K = 10 cell reduces the loading for higher-conductivity samples; a four-electrode cell uses separate current and voltage electrodes to reduce polarisation error at high salt. The Modbus scale changes with the model: the same raw `02 AE` (686) is 686 µS/cm on the ECK1.0 but 6,860 µS/cm on the ECK10.0. **Never use the ECK1.0 divisor on an ECK10.0 reply without confirming the model.**

### Official specifications

The official table is consolidated below. Where a row is shared by several models, that is stated explicitly.

| Parameter                            | DR-ECK1.0                 | DR-ECK10.0                | DR-EC200                     |
| ------------------------------------ | ------------------------- | ------------------------- | ---------------------------- |
| Supply                               | DC 7–30 V                 | DC 7–30 V                 | DC 7–30 V                    |
| Consumption                          | < 0.5 W                   | < 0.5 W                   | < 0.5 W                      |
| Interface                            | RS485, 9600 baud          | RS485, 9600 baud          | RS485, 9600 baud             |
| Protocol                             | Modbus-RTU, 8-N-1         | Modbus-RTU, 8-N-1         | Modbus-RTU, 8-N-1            |
| Conductivity range                   | 0–2,000 µS/cm             | 10–20,000 µS/cm           | 1–200,000 µS/cm              |
| Resolution                           | 1 µS/cm                   | 10 µS/cm                  | 1 µS/cm                      |
| Electrode                            | K = 1                     | K = 10                    | Four-electrode               |
| EC accuracy                          | ±1 % FS                   | ±1 % FS                   | ±1 % FS                      |
| Salinity                             | Not published             | Not published             | 0–70 PSU, 0.1 PSU resolution |
| Temperature range                    | −20…+60 °C                | −20…+60 °C                | −5…+80 °C                    |
| Temperature accuracy                 | ±0.5 °C                   | ±0.5 °C                   | ±0.5 °C                      |
| Temperature resolution               | 0.1 °C                    | 0.1 °C                    | 0.1 °C                       |
| Temperature compensation range       | 0–60 °C                   | 0–60 °C                   | −5…+80 °C                    |
| Default compensation temperature     | 25 °C                     | 25 °C                     | 25 °C                        |
| Default temperature coefficient      | 0.2                       | 0.2                       | 0.2                          |
| Working ambient                      | 0–60 °C                   | 0–60 °C                   | 0–60 °C                      |
| Ingress rating                       | IP68, except at connector | IP68, except at connector | IP68, except at connector    |
| Maximum pressure                     | 0.6 MPa                   | 0.6 MPa                   | 0.6 MPa                      |
| Cable length                         | 5 m                       | 5 m                       | 5 m                          |
| Modbus address (factory; as printed) | 0x12 (default)            | 0x11 (default)            | 0x01 (examples)              |

**“±1 % FS” is not ±1 % of reading.** Full scale for the ECK1.0 is 2,000 µS/cm, so 1 % FS is 20 µS/cm at any point in its range. For the ECK10.0, 1 % FS is 200 µS/cm of the 20,000 µS/cm range. That is why an ECK10.0 is a poor choice for a 100 µS/cm sample even though the probe can physically respond. The EC200's full scale is 200,000 µS/cm, so 1 % FS becomes 2,000 µS/cm; check whether that uncertainty is acceptable near the low end of the range. The manual does not publish an accuracy statement relative to reading, a repeatability, or calibration drift rate.

**Temperature matters twice.** Conductivity increases with temperature, so the probe applies compensation with a default coefficient of 0.2 and a 25 °C reference. The coefficient is not a universal constant: natural waters, acids, bases and brines have different values. The manual prints one default, not a sample-specific coefficient table. If the application needs a bespoke compensation, confirm with Dragino which register or host parameter changes it; do not assume a Modbus write from another product.

### Specifications the manual does not publish

The page does not publish a cell-constant tolerance, a factory calibration certificate number, the electrode material for each plate, the response time to 90 % of a step, the minimum immersion depth, the maximum flow velocity or a suspended-solids limit. It gives no Modbus register for the temperature-compensation coefficient, no serial-number register, no explicit firmware-version read in the EC chapter, no packed mass and no dimensions in text. The EC200's salinity formula or calculation is not printed; only the example register value and its stated PSU scale appear.

The installation section is qualitative: it shows six correct mounting forms (side wall, top flange, two pipeline-bend examples, flow-through and submerged), plus incorrect examples where a long electrode joint creates a dead cavity or where air accumulates at a high point. There are no installation-dimension tables, no torque values and no published pressure derating at elevated temperature. The IP68 rating excludes the connector, and the 0.6 MPa limit is a maximum, not a working recommendation for a pressure vessel. These are gaps to resolve against the full datasheet or a factory quotation, not parameters to extrapolate from the product photo.

### Retailer claims versus the official manual

The workbook captures different resellers for the three models, which makes a like-for-like comparison incomplete. Missing cells are missing offers, not proof of no stock.

| Product      | IoT-Shop                        | Antratek excl. / incl. VAT | EXP-Tech excl. VAT        |
| ------------ | ------------------------------- | -------------------------- | ------------------------- |
| DR-ECK1.0    | €142.68 incl. VAT               | €139 / €165.41             | €116                      |
| DR-ECK10.0   | €142.68 incl. VAT               | No row captured            | €98                       |
| DR-EC200     | No row captured                 | €299 / €355.81             | No row captured           |
| SKU examples | `DG-DR-ECK1-0`, `DG-DR-ECK10-0` | `DR-ECK1.0`, `DR-EC200`    | `DR-ECK1.0`, `DR-ECK10.0` |

**Procurement reading.** An ECK10.0 is cheaper than the ECK1.0 at EXP-Tech, which is normal for a lower-resolution K = 10 cell; it is not a defect. The EC200's higher Antratek price buys the four-electrode construction and salinity range, not a WQS logger. If a quotation compares an ECK1.0 with “a WQS kit”, ask whether a WQS-LB/LS, power supply, cable glands and calibration solution are in the price. The workbook also records a retailer SKU typed `DG-DR-ECK1-0`; that spelling must be carried into a purchase order to avoid a catalogue mismatch.

### The official illustrations: what each figure shows

![Dragino DR-ECK EC probes](https://wiki.dragino.com/assets/images/DR-ECK1.0_10.0_EC200-c23b45b35133e3a86bcac2f3d305a7a1.jpg)

_DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity electrodes and their cable assemblies. Source: Dragino DR-ECK family §1._

![EC range application diagram](https://wiki.dragino.com/assets/images/image-20240714173018-1-8f11db4781883868e7825b947017e5cf.png)

_Application ranges for the three EC models: low-range K1, mid-range K10 and high-range EC200. Source: Dragino DR-ECK family §1.2._

![DR-ECK wiring](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Wiring diagram for the EC probe family: DC supply and RS485 A/B; verify the pin order before power. Source: Dragino DR-ECK family §1.3._

![DR-ECK mechanical drawing](https://wiki.dragino.com/assets/images/image-20240714174241-2-cce844df8cb803110e5a9e6372376630.png)

_Mechanical drawing of the EC probe body and mounting thread. Source: Dragino DR-ECK family §1.4._

![DR-EC drawing](https://wiki.dragino.com/assets/images/1.4%20DR-EC%20Drawing1-0f28b5ed9c0183e24e0e2bf0e8a6a5b0.png)

_Second mechanical drawing for the EC family; the page provides separate outlines for ECK and EC200 bodies. Source: Dragino DR-ECK family §1.4._

![Submerged installation](https://wiki.dragino.com/assets/images/image-20240718190121-1-bde057a7f9dd69626d8a99a6eb39d852.png)

_One of the six correct mounting forms: the probe fully submerged with the sensing end exposed to the sample. Source: Dragino DR-ECK family §1.5._

![Incorrect installation examples](https://wiki.dragino.com/assets/images/image-20240718190204-2-4344832af4cd28215ea7e23a45989e9a.png)

_Incorrect EC mounting examples, including dead cavities and air accumulation that bias the reading. Source: Dragino DR-ECK family §1.5._

![Electrode joint too long](https://wiki.dragino.com/assets/images/image-20240718190221-3-682409892240ddc47b7519bfdeb36de4.png)

_Detail of a long electrode joint forming a dead cavity, one of the page’s explicitly wrong installations. Source: Dragino DR-ECK family §1.5._

![Correct installation methods](https://wiki.dragino.com/assets/images/image-20240718190249-4-4fc56330b09923f91ce122271d38be32.png)

_Correct installation patterns for EC electrodes: side wall, top flange, pipe bend, flow-through and submerged. Source: Dragino DR-ECK family §1.5._

![WQS-LB FPort 2 real-time sensor table](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_WQS-LB/LS FPort 2 decoder table showing the ECK1, ECK10 and other water-quality slots. Source: Dragino WQS-LB/LS §2.2.2._

### Box contents, separate items and what must be verified at receipt

The wiki provides no packing-list table. From the product photograph and specification the probe is supplied as an integrated electrode and cable assembly; it is not a complete measuring system. Order the host, power supply and calibration fluid separately.

| Item                                          | Included with a DR-ECK probe? | Comment                                                                    |
| --------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------- |
| EC electrode, transmitter body and 5 m cable  | Yes                           | 5 m is the only length printed in §1.1                                     |
| 3/4-inch mounting thread                      | Part of the probe body        | A mating pipe or flange is a site item                                     |
| WQS-LB/LS or other Modbus master              | **No**                        | Required for power, polling and any LoRaWAN uplink                         |
| DC 7–30 V supply                              | **No**                        | 12 V is convenient but confirm the full system range                       |
| Calibration standard                          | **No**                        | 1413 µS/cm for ECK1.0, 12.88 mS/cm for ECK10.0, 1413 µS/cm point for EC200 |
| Flow-through cell, pipe fitting, junction box | **No** as standard            | Select for the installation class shown on this page                       |
| DS18B20 temperature lead                      | **No**                        | A WQS host option; the EC probe already reports its own temperature        |

At receipt, inspect the platinum-black electrode surface through its protective cap. Do not wipe it; the manual warns that wiping damages the coating. Check that the cable gland is undamaged, that the model label matches the order code and that the serial number is recorded before the probe goes into service.

### Modbus registers, conversions and calibration frames for all three EC models

All three probes use Modbus-RTU at 9600 8N1. Function `03` reads holding registers; function `06` writes one register; function `10` writes a block. The exact model changes the register layout and scaling, especially between ECK1.0/ECK10.0 and EC200.

**ECK1.0 and ECK10.0: two registers, different scaling.** Read register `0x0000` and `0x0001`. The first is conductivity and the second temperature ×10. The ECK10.0 at factory address `0x11` uses:

* Request: `11 03 00 00 00 02 C6 9B`
* Reply: `11 03 04 02 AE 01 64 8B D0`
* Decode: `0x02AE` = 686; because K = 10, conductivity is `686 × 10 = 6,860 µS/cm`. `0x0164` = 356; temperature is `35.6 °C`.

The ECK1.0 at `0x12` uses `12 03 00 00 00 02 C6 A8` and receives `12 03 04 02 AE 01 64 B8 D0` in the manual's example. Here the same `0x02AE` means `686 × 1 = 686 µS/cm`, and `0x0164` still means 35.6 °C. The common mistake is to reuse the ECK10.0 ×10 rule on the ECK1.0 reply (or vice versa). Put the divisor in the load's asset profile, not in the operator's memory.

**EC200: four registers, salinity included.** At address `0x01`, query `01 03 00 00 00 04 C5 C8`. The manual's response is `01 03 08 00 00 1E EF 01 14 00 2B 42 59`. Its eight data bytes are four big-endian 16-bit registers: `0x0000`, `0x1EEF`, `0x0114`, `0x002B`. The text decodes `0x1EEF` = 7,919 as conductivity in µS/cm, `0x0114` = 276 as `27.6 °C`, and `0x002B` = 43 as `4.3 PSU`. The first register in that example is not explained in prose; do not assume it is always zero or use it as a calibrated quantity.

**Address and intercept.** The family's unified address-query frame is `FE 03 00 50 00 00 51 D4`, sent with only one slave present. Address change is written to `0x0050` with function `06`; `01 06 00 50 00 02 08 1A` changes address 1 to 2. The EC article prints no valid address range; the sibling DO1/DO2 article gives 1–119, so confirm with Dragino before assigning an address above 119. The “modify intercept” register is `0x0023`; the manual's example `01 06 00 23 00 01 F8 07` writes 1, while its sentence says “change the intercept … to 10 … 0X000A”. Treat the sentence and the frame as inconsistent and read the factory value before touching it.

**Calibration math.** ECK1.0/ECK10.0 use one point. Write two registers at `0x0026` with function `10`: the standard concentration ×10 as a 32-bit big-endian value. For ECK1.0 with 1413 µS/cm, `1413 × 10 = 14,130 = 0x3732`, so the data is `00 00 37 32` in `12 10 00 26 00 02 04 00 00 37 32 BD FC`. For ECK10.0 with 12.88 mS/cm = 12,880 µS/cm, `12,880 × 10 = 128,800 = 0x0001F720`, in frame `11 10 00 26 00 02 04 00 01 F7 20 33 75`.

EC200 uses two points through registers `0x0120–0x0122`. The first frame `01 10 01 20 00 03 06 00 01 00 00 05 85 1C 25` writes point 1, a zero high word and `0x0585` = 1413; the sentence “1413 converted hexadecimal to 585” means `0x0585`, not decimal 585. The second frame `01 10 01 20 00 03 06 00 02 00 01 B2 CE 3E 22` writes point 2 with `0x0001B2CE` = 111,310. The manual's second point prose says “111310”; use the standard's certified value and confirm the exact allowable range with Dragino before calibrating a seawater loop.

### Choosing the electrode, setting the address and calibrating EC

**Selection is a range decision before it is a wiring decision.** For water below about 2,000 µS/cm, start with the ECK1.0. For brackish or fertiliser solution between 10 and 20,000 µS/cm, the ECK10.0 gives a 10 µS/cm step and a K = 10 cell. For seawater, brine or a process stream above 20,000 µS/cm, the four-electrode EC200 is the only listed model that covers the range and reports salinity. Where an installation spans both low and high values, specify the probe for the highest normal value and accept the coarser accuracy; a second probe on another WQS port is usually better than over-ranging one.

**Commissioning on the bus.** Wire the probe to a 12 V supply within its 7–30 V range and to a USB-RS485 adapter. Set 9600 8N1. Read two registers at the factory address for the exact model: ECK1.0 `0x12`, ECK10.0 `0x11`, EC200 `0x01`. Confirm that the returned temperature is plausible before judging conductivity: a reading of 35.6 °C in a 15 °C tank means the probe is not in the water, is influenced by self-heating, or is returning an example/sentinel. Then choose a unique address and write `0x0050`. The EC article prints no address range; the DO1/DO2 article's 1–119 is the only range stated in this family, so stay inside it.

**One-point calibration for ECK1.0 and ECK10.0.** Rinse the electrode in distilled water and place it in the standard solution named for the model: 1413 µS/cm for K = 1, 12.88 mS/cm for K = 10. Wait for the reading to stabilise at a known temperature, then send the function-`10` frame to `0x0026`. The standard value is written ×10 in a 32-bit word. A 1413 µS/cm standard near 25 °C is a practical check; a 12.88 mS/cm standard is deliberately at the upper end of the K = 10 cell. Record the buffer temperature and lot. One point calibrates the cell constant, but it cannot prove linearity at the opposite end of the range; run an independent check solution.

**Two-point calibration for EC200.** The EC200 uses a two-point sequence at `0x0120–0x0122`, point index 1 at the low standard and point index 2 at the high standard. The manual's worked low point is 1413 µS/cm and its high point is 111,310 µS/cm. Keep the electrode clean between points, rinse with distilled water, and allow temperature stability; a four-electrode cell must be fully immersed so the current and voltage electrodes both see the solution. If the standard is outside the range or the frame's CRC is wrong, the probe may accept nothing or store a wrong point without an obvious alarm.

**Temperature compensation.** The default reference is 25 °C and the default coefficient is 0.2. The ECK1.0/ECK10.0 compensation range is 0–60 °C, and the EC200's is −5…+80 °C, although the ambient working range for all three is 0–60 °C. For a sample outside the compensation range, do not present a compensated value as if it were valid. Report the measured temperature alongside the conductivity and state whether the value is temperature-compensated; this prevents a 0.2 coefficient from hiding a process change.

### Downloads and technical documents

| Resource                                           | Contents                                                                                       | Location                                                                                                                                                |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DR-ECK1.0 / DR-ECK10.0 / DR-EC200 official article | Specifications, six installation drawings, maintenance, Modbus examples and calibration frames | [Dragino Documentation Center](https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-eck1.0-dr-eck10.0-ec200-ec-digital-electrode-sensor) |
| Water Quality Sensor Transmitter Datasheet         | The datasheet entry linked from the article                                                    | The article's“Water Quality Sensor Datasheet” section                                                                                                   |
| WQS-LB/LS manual                                   | Host ports, FPort 2 real-time and FPort 3 datalog layouts, host calibration commands           | [Dragino WQS-LB/LS](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/)                                     |
| Dragino end-node decoder repository                | Decoder source for the WQS host's payloads                                                     | [dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder/tree/main/)                                                              |
| Calibration solutions                              | 1413 µS/cm and 12.88 mS/cm certified standards with temperature tables                         | A certified supplier; not in the probe box                                                                                                              |

No firmware image, PC utility, CAD file or certificate template is published on the article. The mechanical drawings are images, not dimensioned CAD. For a municipal or food-grade validation package, request a calibration certificate and material declaration from the supplier and record the answer; do not infer wetted materials from a photograph.

### Frequently asked questions

**Which EC probe should I order for drinking water?** DR-ECK1.0 covers 0–2,000 µS/cm with 1 µS/cm resolution. The ECK10.0 starts at 10 µS/cm and resolves in 10 µS/cm steps, so it is usually the wrong instrument for low-conductivity water.

**Which one for seawater or brine?** DR-EC200. It is the only model listed to 200,000 µS/cm and has a 0–70 PSU salinity range. A K = 10 ECK10.0 stops at 20,000 µS/cm, which is below full-strength seawater.

**What are the factory Modbus addresses?** ECK1.0 = `0x12`, ECK10.0 = `0x11`, EC200 = `0x01`. Confirm with a one-probe broadcast query if the unit has been used before; do not assume the default survived a previous project.

**Why does the same hex value mean a different conductivity?** The raw register is scaled by the cell constant. `0x02AE` is 686 µS/cm on the K = 1 ECK1.0 and 6,860 µS/cm on the K = 10 ECK10.0. Read the model label and load the matching divisor.

**How often should I calibrate?** The manual recommends calibration before use and every three months in long-term service, adjusted for dirt and deposits. After any cleaning that changes the electrode surface, recalibrate; if a check standard drifts outside the project's tolerance, replace rather than repeatedly re-zeroing an aged cell.

**Can I clean the electrode with a cloth?** No. The manual says organic deposits can be cleaned with warm detergent solution or alcohol, and calcium/magnesium scale with 10 % citric acid, but the plate must be cleaned chemically or by shaking — wiping damages the platinum-black coating. Rinse with distilled water afterwards.

**Does the probe report salinity?** Only the EC200's article publishes a 0–70 PSU salinity range and a 0.1 PSU resolution. The ECK1.0 and ECK10.0 pages list no salinity register.

**What does IP68 exclude?** The connector interface. A submerged probe with a wetted connector is outside the stated rating. Use the 3/4-inch thread and a sealed cable entry; keep the plug above any standing water unless a separate enclosure is rated for it.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality probes, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes is **0x12 for DR-ECK1.0, 0x11 for DR-ECK10.0 and 0x01 for DR-EC200**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: DC 7–30 V, less than 0.5 W for each model. A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes is:

`12 03 00 00 00 02 C6 A8`

The documented reply is:

`12 03 04 02 AE 01 64 B8 D0`

This ECK1.0 reply decodes `0x02AE` = 686 as **686 µS/cm** and `0x0164` = 356 as **35.6 °C**. An ECK10.0 example with the same electrical value is decoded ×10 instead. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

ECK1.0 uses one point at 1413 µS/cm and ECK10.0 one point at 12.88 mS/cm, each written ×10 to register `0x0026`; EC200 uses a two-point sequence at `0x0120–0x0122`. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. Allow the cell and standard to reach the same temperature, ensure the electrode faces are fully wetted and free of bubbles, and stir gently before taking the reading. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. At the manual's worst-case figure of **0.5 W**, a 12 V rail supplies `42 mA` per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

At 12 V, one EC probe at the `< 0.5 W` limit draws about `0.5 / 12 = 42 mA`. If a WQS-LB/LS carries an ECK1.0, an ECK10.0 and an EC200, the probe rail must supply `3 × 42 = 126 mA` (about 1.5 W) plus the logger. In practice a site normally fits one EC probe per water stream, so one 42 mA electrode plus a pH and DO probe totals roughly 126 mA too. A 12 V, 0.5 A regulated supply is a reasonable bench minimum; size permanent supplies for the continuous sum and for the probes' full-scale range rather than a typical 0.1 W average.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

A WQS-LB's primary Li-SOCl₂ cell and a WQS-LS's solar-charged Li-ion cell are sized for the logger's periodic LoRaWAN uplink, not for a 126 mA continuous electrode load. If probes run continuously, the external 12 V source is the energy source and the logger battery only covers the radio. A solar design must account for the probe load separately: at 126 mA for 12 h the nightly consumption is 1,512 mAh, and a 12 V deep-cycle or LiFePO₄ pack, charge controller and fuse are needed. The WQS manual's +12 V output is controllable; confirm its current limit and thermal behaviour before powering three probes from the logger's rail for long periods.

None of the three EC probes contains a battery. Do not attach the probe rail to a WQS-LB primary cell or to a solar panel without a charge controller and regulator. The probe's 7–30 V input is a DC supply input, not a battery-charging port; reverse polarity or 24 V on a miswired 12 V sensor is a common field failure. Measure polarity and voltage at the probe before connecting the RS485 pair.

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

Keep the EC electrode wet or in distilled water when not in use; if it has been stored dry, soak it in distilled water for several hours before use. Organic film may be cleaned with warm water and mild detergent or alcohol; calcium and magnesium scale with 10 % citric acid. **Never wipe the platinum-black surface** — the page warns that wiping removes the coating. Clean by chemical soaking and gentle shaking, rinse with distilled water, and calibrate after any cleaning that changes the electrode. For long service, calibrate about every three months and increase frequency where fouling is heavy. The manual also warns not to open the body or attempt a repair; replace the electrode when cleaning no longer restores the reading.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Drinking-water works.** Fit an ECK1.0 in a side-wall or flow-through chamber and read two registers on the WQS-LB. Use 1413 µS/cm for the one-point check and keep a second check solution at the low end. Alarm on temperature as well as conductivity: a 5 °C shift can move a compensated reading by more than the probe's 1 % FS budget.
* **Hydroponic or irrigation nutrient loop.** The ECK10.0's 10–20,000 µS/cm range suits a concentrated fertiliser stock; its 10 µS/cm resolution is too coarse for pure make-up water. Install it in a flow-through cell after the injector, with a dead cavity avoided; air bubbles from the dosing pump are a common source of apparent EC spikes.
* **Seawater intake or desalination.** Use the EC200 and report salinity in PSU. Install it on a side-wall or top-flange port with the sensing end clear of the intake strainer. The four-electrode cell is easier to calibrate but not immune to fouling; marine growth needs a scheduled cleaning procedure and a spare probe. Confirm the high calibration standard and target PSU range with Dragino before acceptance.
* **Temporary process survey.** A portable 12 V supply, a WQS-LB and a single ECK10.0 can log a day of conductivity. Protect the connector, keep the electrode in a wet cup between samples and label the calibration standard used. For a second site, re-check the one-point calibration rather than assuming the cell constant is unchanged.

### Troubleshooting

| Symptom                                                 | Likely cause                                                           | Fix                                                                                                   |
| ------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| No reply at all                                         | No supply, reversed A/B, wrong address or wrong port settings          | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                   |
| Reply is garbled or CRC fails                           | Baud/parity mismatch, ground reference missing, long unshielded branch | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch              |
| Reading is exactly a boundary value                     | Probe disconnected or register not populated                           | Check wiring and the host sentinel; do not treat a sentinel as a measurement                          |
| Reading is plausible but wrong                          | Wrong scaling, temperature-compensation setting or calibration         | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration     |
| Reading drifts quickly                                  | Fouling, bubbles, low flow, old standard or electrode ageing           | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                 |
| Reading jumps with a pump                               | Electrical noise or supply sag                                         | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage |
| Host shows no probe slot                                | Host probe list/address or decoder does not match the fitted model     | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again         |
| EC reads zero or near zero in a known salty solution    | Wrong model range (ECK1.0 on brine or ECK10.0 on pure water)           | Match the electrode to the range in the variant table; move to the correct K value                    |
| EC value moves with temperature but temperature reads 0 | Wrong register order, missing probe or incorrect model scaling         | Read two registers at 0x0000/0x0001; confirm the model's default address; check the response length   |
| Calibration write has no effect                         | Wrong register address, wrong function code, or a CRC error            | Use 0x0026 for ECK1/ECK10 and 0x0120–0x0122 for EC200; verify function 10 and CRC; read back          |
| EC200 salinity is present but conductivity looks wrong  | Using a K=1 or K=10 decoder on the four-register EC200 reply           | Use the EC200 four-register layout and its separate scaling                                           |
| Reading changes when a pump starts                      | Air bubbles or electrical noise on the shared supply                   | Vent the flow cell, separate the probe return from the pump, inspect the screen and terminal voltage  |
| Dark coating or scale forms quickly                     | Biofilm, iron/manganese or calcium deposit                             | Clean with the manual's detergent/citric-acid method; do not wipe; recalibrate                        |

### References and validation

This page was written from the Dragino Documentation Center article for DR-ECK1.0, DR-ECK10.0, DR-EC200 -- EC Digital Electrode Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino DR-ECK1.0, DR-ECK10.0 and DR-EC200 conductivity probes was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-eck1.0-dr-eck10.0-ec200-ec-digital-electrode-sensor

* **EC200 calibration response table is misprinted.** The request writes registers `0x0120–0x0122`, but the printed response row has starting address `01 02` rather than `01 20`, and the table columns are incomplete. The request frames' CRCs still verify, so treat the response layout as a documentation error and confirm with the actual reply.
* **EC200 second calibration point wording is awkward.** The manual says “111310 is converted into hexadecimal 1b2ce” and then places `0002 0001 b2ce`; `0x0001B2CE` equals 111,310, so the bytes agree with the sentence, but the unstated range and temperature for that standard should be confirmed before use.
* **Intercept prose contradicts its frame.** §1.7.3 says “change the intercept … to 10 … 0X000A”, but the command frame writes `0x0001` to `0x0023`, and the response row is structurally malformed. Read the factory value and do not copy the example as a calibration.
* **The family article merges three manuals.** The address-query response table, ambient range and several headers are shared across ECK1.0, ECK10.0 and EC200, although their temperature ranges, electrode types and calibration layouts differ. Read the model-specific subsection rather than relying on a family-wide sentence.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-PH01 pH probe](dragino-dr-ph01-ph-probe.md) · [DR-ORP1 ORP probe](dragino-dr-orp1-orp-probe.md) · [DR-DO1/DO2 dissolved oxygen](dragino-do1-do2-dissolved-oxygen.md) · [DR-TS turbidity probes](dragino-ts-turbidity-probes.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
