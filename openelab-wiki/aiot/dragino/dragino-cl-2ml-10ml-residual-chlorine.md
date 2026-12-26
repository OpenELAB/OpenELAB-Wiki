---
description: >-
  Dragino DR-CL-2ML and DR-CL-10ML residual chlorine probe guide: Modbus frame
  01 03 00 00, deviation register 0x0112, flow-cell installation, maintenance,
  WQS-LB logging, prices and troubleshooting.
keywords:
  - Dragino DR-CL-2ML
  - Dragino DR-CL-10ML
  - residual chlorine RS485 probe
  - free chlorine Modbus sensor
  - DR-CL-10ML Modbus frame
  - residual chlorine 0x0112 extra
  - chlorine electrode 0-2 mg/L
  - chlorine probe 0-10 mg/L
  - WQS-LB chlorine decoding
  - flow cell residual chlorine
  - platinum ring chlorine electrode
  - residual chlorine calibration offset
  - Dragino chlorine probe price
  - residual chlorine sensor troubleshooting
---

# Dragino DR-CL-2ML and DR-CL-10ML Residual-Chlorine Probes: Modbus, Flow Cell and WQS Integration

{% hint style="info" %}
**RS485 Modbus-RTU residual-chlorine electrodes for continuous water monitoring.** DR-CL-2ML covers 0–2 mg/L and DR-CL-10ML covers 0–10 mg/L, both with 0.01 mg/L resolution. They require a 7–30 V DC rail and controlled 30–60 L/h flow in a flow cell; they are sensors, not LoRaWAN nodes.
{% endhint %}

### What Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes is — and what it is not

The DR-CL-2ML and DR-CL-10ML are **integrated residual-chlorine electrodes with an RS485 Modbus-RTU transmitter**. Dragino defines the measurement as residual chlorine concentration — the hypochlorous acid and hypochlorite-ion fraction in water — rather than free chlorine plus chloramines or total chlorine. That distinction matters when comparing the reading with a DPD colorimeter or a municipal chlorine residual specification: the handover record should state which chlorine fraction the reference method reports and whether pH and temperature were measured at the same time.

| Property              | Official value                                     |
| --------------------- | -------------------------------------------------- |
| Models                | **DR-CL-2ML**: 0–2 mg/L; **DR-CL-10ML**: 0–10 mg/L |
| Resolution            | 0.01 mg/L for both models                          |
| Accuracy              | ±5 % FS                                            |
| Power supply          | DC 7–30 V                                          |
| Power consumption     | 0.19 W                                             |
| Communication         | RS485, 9600 baud, Modbus-RTU                       |
| Operating environment | 0–50 °C; pH 4–9; flow 30–60 L/h in a flow tank     |
| Maximum pressure      | 0.6 MPa                                            |
| Protection            | IP68, except at the connector interface            |
| Cable                 | 5 m                                                |

The two model names describe the upper end of the measuring range, not a different interface or accuracy statement. At full scale, ±5 % FS means approximately **±0.10 mg/L for DR-CL-2ML** and **±0.50 mg/L for DR-CL-10ML**; those figures are arithmetic consequences of the published specification, not separately printed accuracy values. A 0.10 mg/L resolution at the low end is therefore finer than either full-scale accuracy band, so the resolution must not be mistaken for a guaranteed error.

**This is a sensing electrode, not a radio node.** It has no LoRaWAN stack, battery, enclosure display or join procedure. The normal radio host is a Dragino **WQS-LB/LS water-quality logger**, which supplies a sensor rail and publishes readings in its LoRaWAN payloads; a PLC, RTU or USB-RS485 adapter can also poll it if every frame and CRC is reproduced from the manual. The 18 December 2026 retailer workbook contains both models at Antratek at the same price; neither model appears at IoT-Shop or EXP-Tech in the reviewed workbook.

### Variant, probe and order-code matrix

| Model / choice | Official statement                                                           | What it means in an installation                                                                          |
| -------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **DR-CL-2ML**  | Range 0–2 mg/L; 0.01 mg/L resolution; ±5 % FS                                | Choose for low-level potable, rinse or lightly chlorinated water where 2 mg/L covers the process envelope |
| **DR-CL-10ML** | Range 0–10 mg/L; 0.01 mg/L resolution; ±5 % FS                               | Choose for higher-dose or shock-chlorination duty where a 2 mg/L cell would saturate                      |
| Output         | RS485 Modbus-RTU only in the reviewed article; no current-loop output stated | Do not order a 4–20 mA receiver for this probe unless the supplier explicitly confirms a variant          |
| Cable          | 5 m cable with a locking plug                                                | The drawing carries an NPT 3/4 thread at the sensing end; leave room for the flow cell and cable bend     |
| Process medium | pH 4–9, 0–50 °C, flow 30–60 L/h, maximum 0.6 MPa                             | A sample outside any one of those bounds is outside the published operating envelope                      |
| Supply         | DC 7–30 V, 0.19 W                                                            | A 12 V rail is inside the range; confirm voltage at the probe terminals under load                        |

The page prints the two range variants but does not define a separate ordering suffix beyond the model name. It also does not show a flow cell as a package item or give a flow-cell part number, so the installer must confirm whether the “matching flow slot” is a separate order and whether its fittings match the site's sample line. The shared WQS-LB/LS manual is the authority for how the logger exposes chlorine on LoRaWAN; this electrode's page is the authority for the measuring cell and wiring.

### Official specifications

| Parameter           | DR-CL-2ML / DR-CL-10ML official specification                            |
| ------------------- | ------------------------------------------------------------------------ |
| Measurement         | Residual chlorine concentration (hypochlorous acid and hypochlorite ion) |
| DR-CL-2ML range     | 0–2 mg/L                                                                 |
| DR-CL-10ML range    | 0–10 mg/L                                                                |
| Resolution          | 0.01 mg/L                                                                |
| Accuracy            | ±5 % FS                                                                  |
| Supply voltage      | DC 7–30 V                                                                |
| Power consumption   | 0.19 W                                                                   |
| Communication       | RS485, 9600 baud, standard Modbus-RTU protocol                           |
| Serial format       | No parity, 8 data bits, 1 stop bit                                       |
| Ambient temperature | 0–50 °C                                                                  |
| pH range            | 4–9                                                                      |
| Flow rate           | 30–60 L/h, specified for flow-tank installation                          |
| Maximum pressure    | 0.6 MPa                                                                  |
| Ingress protection  | IP68, except at the connector interface                                  |
| Cable length        | 5 m                                                                      |
| Electrode life      | About one year according to the maintenance section                      |

The article identifies a **platinum induction ring** in its cleaning instructions, but it does not name the electrochemical measuring principle, the chemical reagent (if any), the polarisation voltage or the response time. The platinum ring is explicitly delicate and attached to glass, so the cleaning procedure in §1.5 must be followed literally: no arbitrary acid soak, abrasive pad or ultrasonic bath is authorised by the manual.

### Specifications the manual does not publish

Several implementation facts that a chlorination control loop normally needs are absent from the article: the sensing principle and electrolyte arrangement, response time, warm-up time, zero and span calibration method, storage solution, pH/temperature compensation equation, temperature influence, cross-sensitivity to chlorine dioxide, ozone, bromine, chloramines or monochloramine, and the effect of flow below 30 L/h or above 60 L/h. The article also omits a chemical compatibility list for wetted parts, an ordering code for the flow cell, and a permitted Modbus address range or address-change command for this specific sensor.

The manual gives one correction mechanism — a floating-point **deviation value** at registers `0x0112–0x0113` — but does not explain whether the deviation is added to the displayed concentration, is already expressed in mg/L, or is a raw-count correction. Its worked text is arithmetically garbled. Confirm the convention on a bench sample and record the write/readback before using the register for compliance data. Finally, the page does not state how the option temperature and chlorine measurement is presented to the WQS-LB/LS host beyond the generic water-quality payload table; the host manual and its current decoder remain the authority.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer comparison workbook has **two chlorine rows**, one for each range. Both are single-retailer, single-listing matches:

| Retailer | Model      | SKU        | Price in workbook                      | Note                                                              |
| -------- | ---------- | ---------- | -------------------------------------- | ----------------------------------------------------------------- |
| Antratek | DR-CL-2ML  | DR-CL-2ML  | **€355.81 incl. VAT / €299 excl. VAT** | Single listing; match not independently confirmed                 |
| Antratek | DR-CL-10ML | DR-CL-10ML | **€355.81 incl. VAT / €299 excl. VAT** | Single listing; match not independently confirmed                 |
| IoT-Shop | —          | —          | No row                                 | Do not infer availability from other Dragino water-quality probes |
| EXP-Tech | —          | —          | No row                                 | Do not infer a price from the DR-CL article alone                 |

Both prices include the probe only as listed; the workbook does not prove that a flow cell, power supply, calibration reagent or mounting hardware is included. Ask the reseller to quote those items separately, and quote the exact model because the two ranges are sold at the same listed price in this snapshot.

### The official illustrations: what each figure shows

![Dragino DR-CL-2ML and DR-CL-10ML residual chlorine probe with coiled 5 m cable and locking connector](https://wiki.dragino.com/assets/images/DR-CL-2ML_10ML-cbde9672278da822a60b3225505c26bb.png)

_Official product view of the DR-CL-2ML / DR-CL-10ML family, showing the cylindrical sensing body, attached cable and locking plug Source: Dragino DR-CL-2ML / DR-CL-10ML article §1.2–1.3._

![Six-pin DR-CL residual chlorine wiring diagram: red +12 V, black GND, white RS485-A, green RS485-B, orange and yellow floating](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Official wiring diagram: red to +12 V, black to GND, white to RS485-A, green to RS485-B; orange and yellow are marked floating. The diagram labels +12 V while the specification permits 7–30 V DC Source: Dragino DR-CL-2ML / DR-CL-10ML article §1.2._

![DR-CL residual chlorine probe mechanical drawing, 266 mm overall, 30 mm diameter, NPT 3/4 thread](https://wiki.dragino.com/assets/images/6.3%20DR-CL%20Drawing1-471bdf871c0ab69cd63f118b5107499e.png)

_Official mechanical drawing: 266 mm overall length, Ø30 mm body and NPT 3/4 process thread as dimensioned in the figure Source: Dragino DR-CL-2ML / DR-CL-10ML article §1.3._

![DR-CL residual chlorine probe installed in a flow-through cell with horizontal sample connections](https://wiki.dragino.com/assets/images/1752573643879-991-5f02c56fd650035cfdaa16db5b66d958.png)

_Official flow-through installation arrangement: the sensing end is fully immersed in the flow cell and the sample enters and leaves through the side connections Source: Dragino DR-CL-2ML / DR-CL-10ML article §1.4._

![Official water-quality transmitter payload reference table reproduced below the chlorine sensor specification](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_Small official water-quality transmitter table reproduced under “Water Quality Sensor Datasheet”; it is a host-side reference, not a second chlorine-probe wiring diagram Source: Dragino DR-CL-2ML / DR-CL-10ML article §2._

### What ships in the box and what the workbook does not show

The reviewed article is a technical sensor page, not a commercial packing list. It shows the probe, its **5 m cable** and locking plug, and §1.3 gives the mechanical drawing. It does **not** list a flow cell, 12 V or 24 V power supply, USB-RS485 adapter, calibration standard, chlorine reference reagent or junction box in the package, and the retailer workbook contains only the two probe price rows. Those items must be quoted explicitly. The probe's IP68 rating stops at the connector interface, so the mating connector also needs a dry enclosure or a correctly sealed gland.

Before ordering, put four identifiers on the purchase order: the exact range model (**DR-CL-2ML** or **DR-CL-10ML**), the probe-only SKU, the cable length (5 m as standard), and the flow-cell arrangement required by the site. Ask whether the “matching flow slot” is supplied as a separate accessory and whether its pipe connections are NPT, metric or hose tail. For spares, note that §1.5 gives an approximate one-year electrode life; a replacement plan is more defensible than assuming the platinum ring can be reconditioned indefinitely.

### Modbus payloads: measurement frame, scaling and deviation write

All frames below are reproduced in transmission order in hexadecimal. The page uses standard Modbus-RTU at **9600 baud, no parity, 8 data bits, 1 stop bit** and shows slave address `0x01` for its sole worked example. CRC bytes are printed low byte first.

#### Read residual chlorine — address 01

| Element | Bytes                              | Meaning                                                            |
| ------- | ---------------------------------- | ------------------------------------------------------------------ |
| Request | `01 03 00 00 00 01 84 0A`          | Slave 01; function 03; start `0x0000`; quantity 1                  |
| Reply   | `01 03 02 03 16 39 7A`             | Slave 01; function 03; two data bytes; value `0x0316`; CRC `39 7A` |
| Decode  | `0x0316 = 790`; `790 / 100 = 7.90` | The article calls the result **7.90 mg/L**                         |

The raw register is unsigned 16-bit and is scaled by **100** in the worked example. A response must be exactly seven bytes long for this read; a different byte count or CRC means the frame should be discarded. The example reading of 7.90 mg/L is above the DR-CL-2ML's 0–2 mg/L upper limit and can only represent a DR-CL-10ML reading, even though the page does not attach a model name to the example. Do not use that number to justify operating a 2ML probe above 2 mg/L.

#### Write a deviation value — registers 0x0112–0x0113

| Element     | Bytes                                    | Meaning                                                                                                      |
| ----------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Request     | `01 10 01 12 00 02 04 41 20 00 00 08 1A` | Slave 01; function `0x10`; start `0x0112`; two registers; four data bytes; IEEE-754 bit pattern `0x41200000` |
| Reply       | `01 10 01 12 00 02 E5 0D`                | Echo of slave, function, start and quantity                                                                  |
| Float value | `0x41200000`                             | Big-endian IEEE-754 **10.0**, not 0.10                                                                       |

The prose example starts with a displayed value of **7.90 mg/L** and says it should be corrected to **8.00 mg/L**, a difference of **0.10 mg/L**. The printed arithmetic is garbled (`8.00-7.90-0.100.1*100=10`) and then selects the float bit pattern for **10.0**. Two interpretations are possible: the register may expect a scaled offset of `10` counts for 0.10 mg/L, or the writer intended the IEEE-754 value `0.10`, whose pattern would be `0x3DCCCCCD`. The article does not resolve the ambiguity. Read the registers back after any write and verify the displayed change with a reference sample before relying on it.

#### Address handling

This article shows only address `01` and does not print an address-query or address-change frame. The shared Dragino water-quality articles use broadcast `FE 03 00 50 00 00 51 D4` for an address query and `01 06 00 50 00 02 08 1A` to change address 1 to 2, but that register map is not repeated in the DR-CL article. Treat those as family patterns to confirm with Dragino, not as a guaranteed DR-CL command. On a multi-drop bus, connect one probe at a time and record the actual address before assigning the final poll plan.

### Configuration, flow-cell installation and reading quality

**Wiring.** §1.2 labels the six cores as red → +12 V, black → GND, white → RS485-A, green → RS485-B, with orange and yellow floating. The wiring figure uses +12 V, while §1.1 gives a DC 7–30 V range; 12 V is therefore the illustrated nominal rail, not the only permitted voltage. Wire with the supply off, verify polarity and terminal voltage with a meter, and leave the two floating cores insulated. The cable plug must be locked before the connector is allowed near water — §1.5 explicitly warns against putting the plug part in water before the cable plug and device plug are locked.

**Install the probe in flow, not in a stagnant cup.** §1.4 prescribes a matching flow slot with the device and slot tightly assembled, the measuring end fully immersed, and a steady bubble-free flow of **30–60 L/h**. That is a narrow band: 30 L/h is 0.5 L/min and 60 L/h is 1.0 L/min. A sample line that drops to a trickle when a pump cycles, or surges well above 1 L/min, puts the installation outside the tested condition. Use a needle valve and rotameter or a constant-head bypass to set the flow, and route the outlet so gas cannot collect on the platinum ring.

**Pressure and chemistry.** The published limit is 0.6 MPa, about 6 bar at sea level, and the sample pH must remain between 4 and 9. Do not install the electrode downstream of a positive-displacement dose pump without a pulsation damper and a sample point far enough downstream for mixing. The electrode is described as a platinum ring connected to glass; pressure shocks, steam cleaning and aggressive acid cleans are outside the manual's instructions.

**Zero/span calibration is not documented.** The article gives only the deviation write at `0x0112–0x0113`. A defensible commissioning procedure is therefore: read the raw frame, compare it with a freshly measured reference at the same sample point, and, if a correction is justified, write the smallest correction the process can tolerate and record the readback. Do not invent a two-point calibration routine from another Dragino water-quality probe; the pH, ORP, EC and turbidity pages have different register maps.

**Host integration.** On a WQS-LB/LS, the chlorine probe is one of the water-quality electrodes sharing the logger's RS485 bus. The host manual's generic FPort 2 and FPort 3 layouts include chlorine slots; check the installed host firmware and decoder rather than reusing a decoder written for a different batch of probes. If the logger is battery powered, remember that the electrode rail is an additional load and that 0.19 W is the probe's own consumption, not the supply's input power after conversion losses.

### Downloads and technical documents

The article's §2 footer points to a **Water Quality Sensor Transmitter Datasheet** and reproduces a small host payload table. The page itself carries the complete local specification, wiring, mechanical drawing, installation instructions, maintenance procedure and two Modbus exchanges. Useful downloads to keep with the asset record are: the current article PDF or saved HTML, the DR-CL-2ML/DR-CL-10ML wiring figure, the mechanical drawing showing the NPT 3/4 thread, the WQS-LB/LS manual revision fitted to the site, and the exact host payload decoder version. If the site uses a third-party Modbus master, export its register list with function code, address, quantity, data type and byte order. Dragino's official support address is support@dragino.com; the article directs users not to open the sealed device and to contact support when a fault appears.

### Frequently asked questions

**Does the probe measure free chlorine or total chlorine?** The article defines residual chlorine as hypochlorous acid and hypochlorite ion, which is the free available chlorine fraction. It does not claim to measure combined chloramines or total chlorine.

**Which model do I need for drinking water?** Use the process range, not the example: choose DR-CL-2ML where 0–2 mg/L covers the maximum expected residual; choose DR-CL-10ML for higher dose or shock conditions. The 7.90 mg/L worked example cannot represent a valid DR-CL-2ML reading.

**Can I put it straight into a tank?** The article's installation section is a flow-through procedure and gives a 30–60 L/h flow requirement. A static tank does not reproduce that condition; use the matching flow cell and sample line.

**Why does the manual say both ±5 % FS and 0.01 mg/L?** They are different statements: ±5 % FS is the accuracy band and 0.01 mg/L is the display/register resolution. A reading can change in 0.01 mg/L steps while still carrying a much wider uncertainty band.

**Can I use it with a 24 V supply?** Yes, the specification permits DC 7–30 V. The wiring diagram uses +12 V as the example; 24 V is within the range but must be measured at the probe after cable drop.

**What happens after about a year?** The maintenance section states an approximate one-year electrode life and says to replace an aged electrode. Performance depends on water chemistry and cleaning; plan a reference check before the end of that period.

**How do I clean the platinum ring?** Follow §1.5 exactly: inorganic fouling − 0.1 mol/L dilute hydrochloric acid for 15 minutes, gentle cotton swab and tap-water rinse; organic or oil fouling − water with a small amount of detergent, gentle swab and rinse; oxide film − toothpaste or 1000-grit fine paper with caution because the ring is attached to glass. The article says not to open the probe.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality electrodes including residual chlorine according to the fitted host configuration, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes is **01 in the worked read and deviation-write examples; no separate address-query command is printed on this article**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: **DC 7–30 V**, with 0.19 W consumption and 12 V used in the official wiring figure. A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes is:

`01 03 00 00 00 01 84 0A`

The documented reply is:

`01 03 02 03 16 39 7A`

The reply carries `0x0316` = 790, which the manual scales by 100 to **7.90 mg/L**. The worked value is valid only for the 0–10 mg/L DR-CL-10ML range even though the page does not label the example model. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

The DR-CL article does not publish a zero or span calibration procedure. It publishes only a floating-point deviation write at `0x0112–0x0113`, and the worked arithmetic for that write is ambiguous. Use a fresh reference measurement at the installed sample point, write the smallest justified deviation, read it back, and record both the before and after values. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. The manual gives no warm-up or T90 response time. Let flow settle at 30–60 L/h with no bubbles, observe the raw value over a period long enough to expose drift, and compare it with a grab sample before accepting the reading. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. The only printed consumption is **0.19 W**; the article does not separately state a current at minimum or maximum supply voltage. On a 12 V rail that works out at **15.83 mA** per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

#### Worked example 1 — one chlorine probe on a 12 V rail

At the printed 0.19 W, a 12 V supply delivers `I = P / V = 0.19 / 12 = 0.01583 A`, or **15.83 mA** to the electrode on a lossless basis. The probe itself is not the whole installation: a flow pump, a WQS-LB/LS logger and any RS485 isolator have separate loads. At the bottom of the supply range, 7 V, the same power corresponds to `0.19 / 7 = 27.1 mA`; at 30 V it is only `6.3 mA`. Those currents are arithmetic checks for supply sizing, not measurements. Use a regulated supply rated for at least the sum of connected devices plus margin rather than a voltage divider or an unregulated solar panel.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

A flow cell plus pump can dominate the site power budget even though it is not part of the probe. If the installation is off-grid, measure the complete 12 V branch — probe, logger, isolator and valve/pump duty — rather than multiplying the probe's 0.19 W alone. The WQS-LB's Li-SOCl₂ cell is intended for low-duty LoRaWAN logging; continuously powering a chlorine electrode from it without an external supply will collapse the budget.

**Battery caution:** the DR-CL probe has no internal battery. The WQS-LB/LS is the LoRaWAN node and its battery or solar supply does not make a continuously powered 7–30 V electrode self-sufficient. Size the electrode rail separately and protect it against reverse polarity and surges.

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

The maintenance section begins with “generally no daily maintenance”, then requires the electrode head to be rinsed with clean water and covered after use, the measuring face to stay immersed in uniform bubble-free flow, and the platinum ring to remain clean and bright. It gives three specific cleaning routes: **inorganic fouling** — soak in 0.1 mol/L dilute hydrochloric acid for 15 minutes, gently wipe the platinum ring with a cotton swab and rinse with tap water; **organic or oil fouling** — soak in tap water with a small amount of detergent such as dishwashing liquid, thoroughly clean the sensing surface, gently wipe the ring and rinse; **oxide film** — polish carefully with toothpaste or 1000-grit fine paper and rinse, remembering that the ring is attached to glass. Replace the electrode after its approximately one-year service life when ageing is apparent. Never open the device; contact Dragino support for an obvious internal fault.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Potable-water residual monitoring.** Use DR-CL-2ML on a sample line after chlorination and before storage, with a flow cell set inside 30–60 L/h. Compare the probe with a DPD reference at the same tap and record the reference method, because free and total chlorine are not interchangeable.
* **Rinse-water or food-processing loop.** A DR-CL-2ML installation can show a dose failure quickly, but the article's pH 4–9 and 0–50 °C envelope must be checked against the wash chemistry before installing the probe.
* **Higher-dose or shock-chlorination test rig.** DR-CL-10ML is the only model whose 0–10 mg/L range contains the manual's 7.90 mg/L example. Use a bench flow cell and avoid exposing the platinum ring to undiluted hypochlorite.
* **Retrofit to a WQS-LB/LS.** Add the probe only after the host's configured electrode list and decoder are confirmed. The probe's reading is one slot in the logger's FPort 2 and FPort 3 payload; the logger is what joins LoRaWAN.
* **Fault finding during a pump cycle.** A reading that drops when the sample pump stops is usually loss of flow or a bubble, not an RS485 fault. Keep the flow cell supplied continuously or alarm on flow before trusting the chlorine value.

### Troubleshooting

| Symptom                                                     | Likely cause                                                                            | Fix                                                                                                                          |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| No reply at all                                             | No supply, reversed A/B, wrong address or wrong port settings                           | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                                          |
| Reply is garbled or CRC fails                               | Baud/parity mismatch, ground reference missing, long unshielded branch                  | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch                                     |
| Reading is exactly a boundary value                         | Probe disconnected or register not populated                                            | Check wiring and the host sentinel; do not treat a sentinel as a measurement                                                 |
| Reading is plausible but wrong                              | Wrong scaling, temperature-compensation setting or calibration                          | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration                            |
| Reading drifts quickly                                      | Fouling, bubbles, low flow, old standard or electrode ageing                            | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                                        |
| Reading jumps with a pump                                   | Electrical noise or supply sag                                                          | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage                        |
| Host shows no probe slot                                    | Host probe list/address or decoder does not match the fitted model                      | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again                                |
| Chlorine reading stays at zero                              | No flow, air on the platinum ring, probe at address 01 not polled, or probe still dry   | Confirm 30–60 L/h bubble-free flow; inspect ring and immersion; read the raw frame; wet the electrode as directed by support |
| Reading is always above 2 mg/L on DR-CL-2ML                 | Probe is exposed above its range or the model in the field is DR-CL-10ML                | Confirm the label and serial; do not treat a 7.90 mg/L example as a 2ML measurement without checking                         |
| Deviation write changes reading in the wrong direction      | The manual's float/scale example is ambiguous                                           | Read back `0x0112–0x0113`, compare with raw counts, and bench-test the sign and scale before writing again                   |
| Reading drifts slowly downward                              | Biofilm, scale or oxide film on the platinum ring                                       | Follow the model-specific cleaning method in §1.5; rinse well and re-check against a reference                               |
| Reading oscillates with the dose pump                       | Sample flow pulsation or a chlorine slug reaching the cell                              | Add a sample bypass/damper and lengthen the sample line; keep sample flow steady and bubble-free                             |
| Modbus reply is missing or CRC-invalid                      | Wrong baud/parity, A/B reversal, supply below 7 V, or more than one slave at address 01 | Confirm 9600 8N1; swap A/B; measure supply at the probe; isolate one sensor at a time                                        |
| Reply interprets the float as `10.0` when 0.10 was intended | IEEE-754 bit pattern `0x41200000` is 10.0, not 0.1                                      | Do not write blind; confirm the register's expected unit with Dragino and check the readback                                 |
| Connector is wet or corroded                                | IP68 excludes the connector interface                                                   | Dry and reseal the plug; fit a dry junction box; replace damaged cable/connector before re-energising                        |

### References and validation

This page was written from the Dragino Documentation Center article for DR-CL-2ML, DR-CL-10ML -- Integrated Residual Chlorine Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino DR-CL-2ML and DR-CL-10ML residual-chlorine probes was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-cl-2ml-10ml-integrated-residual-chlorine-sensor

* **The deviation example mixes 0.10 mg/L with the IEEE-754 value 10.0.** The prose garbles `8.00-7.90-0.10 = 0.1`, says `0.1*100=10`, and writes `0x41200000`, which is 10.0. Either the register expects a count-scaled value or the correct float for 0.10 (`0x3DCCCCCD`) was intended; the manual does not say which. Verify on the unit and record readback.
* **The 7.90 mg/L worked read exceeds the DR-CL-2ML range.** The page does not state which model the example represents. It is consistent with DR-CL-10ML; a 2ML probe cannot legitimately report 7.90 mg/L inside its published 0–2 mg/L range.
* **No address-change or address-query frame is printed on this page.** Only address 01 is shown. The shared water-quality `0x0050` broadcast frame should not be assumed to work on a DR-CL without confirmation.
* **The wiring diagram labels +12 V while the specification permits 7–30 V.** Twelve volts is a valid nominal example, but the diagram alone understates the allowed supply envelope.
* **The probe's life is described as about one year without a quantified drift limit.** Plan reference checks and spares; do not treat one year as a warranty statement.
* **Both models are quoted at the same workbook price by Antratek, with no IoT-Shop or EXP-Tech row.** The workbook is a retailer snapshot, not evidence about stock or package contents.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-PH01 pH probe](dragino-dr-ph01-ph-probe.md) · [DR-ECK EC probes](dragino-eck-ec-probes.md) · [DR-ORP1 ORP probe](dragino-dr-orp1-orp-probe.md) · [DR-DO1/DO2 dissolved oxygen](dragino-do1-do2-dissolved-oxygen.md) · [DR-TS turbidity probes](dragino-ts-turbidity-probes.md)
