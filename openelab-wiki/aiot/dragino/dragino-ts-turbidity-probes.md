---
description: >-
  Dragino TS01, TS200 and TS4000 turbidity sensor guide: 0x15, 0x19 and 0x20
  Modbus addresses, NTU scaling, 0x1010 calibration, temperature registers, WQS
  logging, installation, prices and troubleshooti
keywords:
  - Dragino TS01 turbidity sensor
  - Dragino TS200 turbidity probe
  - Dragino TS4000 turbidity probe
  - turbidity probe RS485 Modbus
  - TS01 address 0x15
  - TS200 register 0x0000
  - turbidity 90 degree scattering
  - NTU probe scaling
  - TS200 temperature 0x0001
  - turbidity two point calibration 0x1010
  - WQS-LB turbidity decoding
  - turbidity sensor 0-4000 NTU
  - Dragino turbidity probe price
  - turbidity sensor troubleshooting
---

# Dragino TS01, TS200 and TS4000 Turbidity Probes: Modbus, Register Maps and WQS Integration

{% hint style="info" %}
**RS485 Modbus-RTU 90° light-scattering turbidity electrodes for 0–1,000, 0–200 and 0–4,000 NTU duties.** TS01 has no temperature channel; TS200 and TS4000 add temperature and a more elaborate register map. All three are probes, not LoRaWAN nodes, and need a 10–30 V DC supply and a compatible Modbus host.
{% endhint %}

### What Dragino TS01, TS200 and TS4000 turbidity probes is — and what it is not

The Dragino TS01, TS200 and TS4000 are **turbidity electrodes with integrated RS485 Modbus-RTU transmitters**. Turbidity is an optical measure of suspended particles that scatter light, reported in nephelometric turbidity units (NTU). Dragino specifies a **90° light-scattering** principle for the family. That geometry is relevant when comparing readings with a different nephelometer: particle size, colour and instrument geometry can change the relationship between NTU and suspended-solids concentration, so NTU is not a universal mg/L substitute.

| Property              | Official value                                                            |
| --------------------- | ------------------------------------------------------------------------- |
| Models and ranges     | **TS01**: 0–1,000 NTU; **TS200**: 0–200 NTU; **TS4000**: 0–4,000 NTU      |
| Temperature channel   | **TS01 has none**; TS200 and TS4000 publish temperature registers         |
| Accuracy              | ±5 % FS at 25 °C; temperature ±0.5 °C                                     |
| Resolution            | Turbidity 0.1 NTU / 1 NTU (model mapping not printed); temperature 0.1 °C |
| Operating temperature | 0–40 °C                                                                   |
| Supply / consumption  | DC 10–30 V; 0.2 W                                                         |
| Interface             | RS485, Modbus-RTU, default 9600 baud                                      |
| Ingress protection    | IP68 except at the connector interface                                    |
| Cable                 | 5 m by default; corrosion-resistant plastic casing                        |
| Lifespan              | 1 year under normal use                                                   |

The accuracy statement is a **full-scale** band at 25 °C, not a percentage of reading. Arithmetically, ±5 % FS is about **±10 NTU at 200 NTU**, **±50 NTU at 1,000 NTU** and **±200 NTU at 4,000 NTU**. That makes range selection a real engineering decision: the widest-range model is not automatically the most useful at low turbidity. The page prints a resolution pair of “0.1 NTU / 1 NTU” but does not map each resolution to a model, so a buyer needing a hard low-level specification should obtain that mapping from Dragino.

**This is a probe, not a LoRaWAN node.** There is no LoRaWAN identity, battery or join procedure. A Dragino **WQS-LB/LS water-quality logger** can host the electrode as one of its RS485 sensors and encode turbidity in its LoRaWAN payload; a PLC or USB-RS485 master can also poll the documented registers. The 18 December 2026 retailer workbook lists a **DR-TS1** at EXP-Tech and a **DR-TS200** at IoT-Shop, with no TS4000 row. The workbook's DR-TS1 name does not exactly match the article's TS01 designation and should be verified before ordering.

### Variant, probe and order-code matrix

| Model as printed | Published range | Temperature               | Default Modbus address | Best fit and caveat                                                                                |
| ---------------- | --------------- | ------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------- |
| **TS01**         | 0–1,000 NTU     | No temperature parameters | `0x15`                 | Mid-range probe; the workbook row is written **DR-TS1**, not TS01, so confirm the exact order code |
| **TS200**        | 0–200 NTU       | Temperature included      | `0x19`                 | Lower-range probe for cleaner water; the retailer match is single-source and not confirmed         |
| **TS4000**       | 0–4,000 NTU     | Temperature included      | `0x20`                 | Wide-range probe for high-solids duty; no row in the workbook, so quote directly                   |

The article's title names only DR-TS200 and DR-TS4000, while its specification and command sections also include TS01. There is also a “50 NTU range” clause in the TS200/TS4000 register table; the page does not explain which model or sub-range it represents. Treat the 50 NTU multiplier as a conditional register rule, not a fourth order code. A purchase order should state the exact model, range, cable length and the host interface, and ask the supplier to confirm whether the product label uses `TS01` or `DR-TS1`.

### Official specifications

| Parameter             | TS01                                                   | TS200                      | TS4000                     |
| --------------------- | ------------------------------------------------------ | -------------------------- | -------------------------- |
| Turbidity range       | 0–1,000 NTU                                            | 0–200 NTU                  | 0–4,000 NTU                |
| Accuracy              | ±5 % FS at 25 °C                                       | ±5 % FS at 25 °C           | ±5 % FS at 25 °C           |
| Turbidity resolution  | 0.1 / 1 NTU as printed; not mapped to a specific model | Same                       | Same                       |
| Temperature           | Not provided                                           | ±0.5 °C; 0.1 °C resolution | ±0.5 °C; 0.1 °C resolution |
| Operating temperature | 0–40 °C                                                | 0–40 °C                    | 0–40 °C                    |
| Supply                | DC 10–30 V                                             | DC 10–30 V                 | DC 10–30 V                 |
| Power                 | 0.2 W                                                  | 0.2 W                      | 0.2 W                      |
| Interface             | RS485 Modbus-RTU                                       | RS485 Modbus-RTU           | RS485 Modbus-RTU           |
| Default baud / format | 9600, 8N1                                              | 9600, 8N1                  | 9600, 8N1                  |
| Configurable baud     | 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200    | Same                       | Same                       |
| Principle             | 90° light scattering                                   | 90° light scattering       | 90° light scattering       |
| Life                  | 1 year under normal use                                | 1 year under normal use    | 1 year under normal use    |
| Protection / cable    | IP68 except connector; 5 m                             | Same                       | Same                       |
| Casing                | Corrosion-resistant plastic                            | Same                       | Same                       |

The article says the probes can be placed directly in water without a protective tube and that complex water requires frequent wiping. It does not publish a pressure rating, a minimum immersion depth, a response time, a fouling-correction formula, a storage temperature or the material used for the optical window. Those omissions should be resolved before use in a pressurised pipe or a hygienic process.

### Specifications the manual does not publish

The manual does not map the 0.1 / 1 NTU resolution pair to individual models, does not publish a response time or settling distance, and does not state whether the quoted ±5 % FS accuracy applies before or after fouling and calibration. It gives no sampling-volume requirement, pressure limit, minimum flow, window material, cleaning chemical, storage temperature or zero/span verification procedure for TS01. It also says the sensor can go directly into water, but does not say whether the optical window must be protected in a pipe, tank wall or high-velocity flow.

The register documentation in §1.6.4 is incomplete and visually misaligned. Rows mix temperature with turbidity deviation, `0x0050` has no description, and `0x07D1` is assigned to both address change and baud rate. The page also prints an “impedance requirements for current signals” table even though its only stated interface is RS485. Those points require direct confirmation from Dragino before writing a third-party driver or a multi-drop address plan. The `FE` address-query response is also only five bytes long and cannot be a normal function-03 response as printed.

### Retailer claims versus the official manual

The 18 December 2026 workbook contains **two turbidity rows** and no TS4000 row:

| Retailer                       | Workbook name                 | SKU         | Price                 | Match quality                                                                        |
| ------------------------------ | ----------------------------- | ----------- | --------------------- | ------------------------------------------------------------------------------------ |
| IoT-Shop                       | DG-DR-TS200                   | DG-DR-TS200 | **€224.79 incl. VAT** | Single listing; SKU is URL-derived and match is not confirmed                        |
| EXP-Tech                       | DR-TS1 water turbidity sensor | DR-TS1      | **€239 excl. VAT**    | Single listing; article uses **TS01**, so exact model equivalence needs confirmation |
| IoT-Shop / Antratek / EXP-Tech | TS4000                        | —           | No row                | Not visible in this workbook snapshot                                                |

Do not silently treat the EXP-Tech **DR-TS1** row as equivalent to the article's **TS01** without checking the order code and specification. Likewise, the workbook does not show whether the listed prices include the probe's 5 m cable, a protective cap, a USB adapter or a calibration standard; those are separate items to quote.

### The official illustrations: what each figure shows

![Dragino TS200 and TS4000 turbidity probes with 5 m cables and locking connectors](https://wiki.dragino.com/assets/images/DR-TS200%26TS4000-edfc8085bfacba89431a359520430fb3.jpg)

_Official family photograph of the TS200 / TS4000 turbidity probes and their attached cables and locking connectors Source: Dragino TS200 / TS4000 article §1.1–1.2._

![Six-pin turbidity probe wiring diagram with red +12 V, black GND, white RS485-A, green RS485-B and two floating cores](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Official wiring diagram: red to +12 V, black to GND, white to RS485-A and green to RS485-B; orange and yellow are marked floating. The wiring uses +12 V while the supply specification is 10–30 V DC Source: Dragino TS200 / TS4000 article §1.2._

![TS200 and TS4000 mechanical drawing, 177 mm overall, 32 mm diameter, 3/4 process connection](https://wiki.dragino.com/assets/images/image-20240718195058-7-22648ad5bc4ec3f9956886986b6c5adc.png)

_Official TS200 / TS4000 mechanical drawing: 177 mm overall length, Ø32 mm body and a 3/4 process connection as dimensioned Source: Dragino TS200 / TS4000 article §1.4._

![TS01 mechanical drawing, 134 mm overall, 30 mm diameter, NPT 3/4 process connection](https://wiki.dragino.com/assets/images/1769483134323-937-cc0772c1cdee39414e268b08fa1559ac.png)

_Official TS01 mechanical drawing: 134 mm overall length, Ø30 mm body and NPT 3/4 process connection as dimensioned Source: Dragino TS200 / TS4000 article §1.4._

![Official water-quality transmitter table reproduced below the turbidity sensor specification](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_Small official water-quality transmitter table reproduced under “Water Quality Sensor Datasheet”; it is a host-side reference rather than a separate turbidity wiring diagram Source: Dragino TS200 / TS4000 article §2._

### What ships in the box and what the workbook does not show

The article shows the probe with its attached **5 m cable** and locking connector, and the specification confirms the 5 m default. It does not print a packing list. No power supply, USB-RS485 adapter, flow-through fitting, wiper, calibration standard, protective cap, mounting clamp or junction box is explicitly included. The article says the probe may be placed directly in water without a protective tube, but that is an installation statement, not proof that a tube or clamp is supplied.

Record the exact model and the label code on the order: **TS01** (potentially sold as DR-TS1), **TS200** or **TS4000**. Confirm cable length, whether the 3/4 process connection is supplied with a mating fitting, and whether the supplier can provide a calibration certificate. The workbook's TS200 and TS1 rows are single-listing matches; the TS200 SKU is URL-derived and the TS1-to-TS01 correspondence is not proved by the workbook.

### Modbus payloads: default addresses, TS01 read and TS200/TS4000 registers

All frames are hexadecimal in wire order with CRC low byte first. The default baud rate is **9600**, no parity, 8 data bits and 1 stop bit. The article gives three factory addresses: **TS01 `0x15`**, **TS200 `0x19`** and **TS4000 `0x20`**.

#### TS01 worked read

| Element | Bytes                     | Decode                                                  |
| ------- | ------------------------- | ------------------------------------------------------- |
| Request | `15 03 00 00 00 01 87 1E` | Address `0x15`; read one holding register from `0x0000` |
| Reply   | `15 03 02 02 9A 09 4C`    | Address `0x15`; two data bytes `02 9A`; CRC `09 4C`     |
| Value   | `0x029A = 666`            | `666 / 10 = 66.6 NTU`                                   |

The TS01 example does not include temperature in the reply. Do not append a temperature register to a TS01 poll and assume the sensor will answer it; the article explicitly says TS01 has no temperature-related parameters.

#### TS200 / TS4000 register map as printed and reconstructed

The printed table is misaligned, so the following separates what the page literally states from the likely intent. Confirm each row against Dragino firmware before deploying it.

| Address             | Printed function codes | What the page says                                                                                                                                            | Implementation note                                                                                           |
| ------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `0x0000`            | `03/04`                | Turbidity, NTU; unsigned 16-bit; ×10; “50 NTU range ×100”                                                                                                     | Read one register and apply the model/range multiplier                                                        |
| `0x0001`            | `03/04`                | Temperature, signed ×10, **and** turbidity deviation in the same cell                                                                                         | The row mixes two quantities; do not parse `0x0001` as both without a vendor answer                           |
| `0x0050`            | `03/04/06/10`          | Description cell blank                                                                                                                                        | The section's address-query/change examples use `0x0050`; likely address handling, but blank in the table     |
| `0x0051`            | `03/04/06/10`          | Temperature deviation, signed ×10                                                                                                                             | Separate temperature correction register                                                                      |
| `0x1010` / `0x1011` | `10`                   | Two-point turbidity calibration: zero = write `0x0001` to `0x1010` and `0x0000` to `0x1011`; full scale = write `0x0002` to `0x1010` and `0x0001` to `0x1011` | These are register values in the procedure, not complete RTU frames; construct function-10 frames and confirm |
| `0x07D1`            | `03/04/06/10`          | First row says modify address 1–254, factory default 1; second row assigns baud-rate index                                                                    | Duplicate address in the table; likely misalignment. Confirm which register is which                          |

#### Baud-rate index

The printed index mapping is: `0 = 2400`, `1 = 4800`, `2 = 9600`, `3 = 19200`, `4 = 38400`, `5 = 57600`, `6 = 115200`, `7 = 1200`. The introduction's list also includes 1200, 2400, 4800, 9600, 19200, 38400, 57600 and 115200. The unusual placement of 1200 at index 7 is faithful to the page and should be checked in a bench test.

#### Address query and change

The article's shared examples are:

* Broadcast query request: `FE 03 00 50 00 00 51 D4`.
* Printed query response: `01 03 00 20 F0`. This is only five bytes and does not fit a normal Modbus function-03 response (which needs address, function, byte count, data and two CRC bytes), so treat it as an incomplete illustration and capture the real reply.
* Change address 1 → 2: `01 06 00 50 00 02 08 1A`. The article says a correct write is echoed along the original path. Connect one slave while using `FE` and change one device at a time.

#### Temperature deviation and calibration

`0x0051` is described as a signed 16-bit temperature deviation magnified ten times. The manual gives no worked frame for reading or writing it. The turbidity calibration procedure names `0x1010/0x1011` but gives no request frame, no wait time and no statement of which sample is required at zero and full scale. Build those frames only after checking the exact write sequence, then read them back and verify the change against a reference.

### Wiring, installation, cleaning and host integration decisions

**Power and wiring.** §1.2 uses a six-pin cable and labels red → +12 V, black → GND, white → RS485-A, green → RS485-B, with orange and yellow floating. The specification permits **DC 10–30 V**, so the wiring drawing's +12 V is an example rather than the only valid rail. Measure at the probe terminals after the 5 m cable run. Wire with the supply off, connect A to A and B to B, and keep the two floating cores insulated. The IP68 claim excludes the connector interface, so the connector needs a dry gland or junction box.

**Immersion.** §1.5 says the sensor may be placed directly in water without a protective tube and that complex water needs frequent wiping. It does not publish a pressure limit or a minimum immersion depth. For a tank, mount the sensing face clear of the floor and wall, away from the fill stream and air bubbles, and where the cable cannot be pulled. For a pipe, use a properly sealed fitting matching the drawing's 3/4 connection and confirm the pressure rating with Dragino before relying on it.

**Do not use the stray current-loop table.** §1.3 prints supply/impedance limits of 9 V `<250 Ω`, 12 V `<400 Ω`, 20 V `<500 Ω`, 24 V `<900 Ω` under “Impedance requirements for current signals”. This is a block copied from a 4–20 mA product: the TS family's specification lists only RS485 and the wiring figure has A/B data lines, not a current loop. The table should not be used to size a burden resistor for a TS01/TS200/TS4000.

**Calibration.** The manual names a two-point turbidity calibration at `0x1010/0x1011`: zero uses `0x0001` in `0x1010` and `0x0000` in `0x1011`; full scale uses `0x0002` in `0x1010` and `0x0001` in `0x1011`. It does not state the standards to use, the wait time or how temperature affects the result. Use a fresh reference of known NTU appropriate to the model range, keep the optical window clean, and record the raw before/after values.

**Host polling.** A WQS-LB/LS host identifies itself as Sensor Model `0x3C` on FPort 5 and carries turbidity in its FPort 2 real-time and FPort 3 datalog layouts. Check the firmware and decoder installed on that host; do not assume that a decoder for a pH or chlorine slot can be reused for turbidity. If a third-party master supports only function 03, prefer the documented `03/04` read rows and leave calibration until the register layout is confirmed.

### Downloads and technical documents

The article ends with a link labelled **Water Quality Sensor Transmitter Datasheet** and reproduces a small host payload table. Save the current article, the wiring figure, both mechanical drawings (TS01 and TS200/TS4000), the WQS-LB/LS manual revision used on site, and the exact decoder configuration. Because the register table is visibly misaligned, retain a scan of the original page with the firmware revision and ask Dragino support to confirm the `0x0001`, `0x0050` and `0x07D1` rows in writing before writing a custom driver. The manufacturer's support address is support@dragino.com.

### Frequently asked questions

**Which probe should I use for low turbidity?** Compare the full-scale accuracy band first. At 200 NTU, ±5 % FS is about ±10 NTU, versus about ±50 NTU on TS01 and ±200 NTU on TS4000. The narrower-range TS200 is the appropriate candidate when the expected readings sit well below 200 NTU.

**Does the TS01 measure temperature?** No. The specification says TS01 has no temperature-related parameters; only TS200 and TS4000 publish a temperature channel.

**Can I read the probe directly with a USB-RS485 adapter?** Yes, at 9600 baud, 8N1, using the documented function-03 read. The article gives the TS01 frame in full; TS200/TS4000 register rows are less consistent and should be bench-tested.

**Can I put it directly in a tank or stream?** The manual says it can be placed directly in water without a protective tube. It does not state a pressure rating, depth limit or flow limit, so a pressurised pipe or high-velocity channel needs vendor confirmation.

**What does 90° light scattering mean?** The sensor measures light scattered at roughly a right angle to the incident beam. Readings from a different optical geometry are not automatically interchangeable; compare against a reference of the same type.

**Why is there a current-loop impedance table on an RS485 probe page?** It appears to be a copy-paste error. The article's feature list, wiring figure and command section are all RS485; do not wire the probe as a 4–20 mA device.

**How do I obtain the 0–4,000 NTU model?** TS4000 is in the official article but has no row in the 18 December 2026 workbook. Ask Dragino or a reseller for a direct quote with the exact model and cable length.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino TS01, TS200 and TS4000 turbidity probes is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality electrodes including a turbidity probe according to the fitted host configuration, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino TS01, TS200 and TS4000 turbidity probes is **TS01 `0x15`, TS200 `0x19`, TS4000 `0x20` in the official command section, while the change-address example uses address 1**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: **DC 10–30 V**, with 0.2 W consumption and +12 V used in the official wiring figure. A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino TS01, TS200 and TS4000 turbidity probes is:

`15 03 00 00 00 01 87 1E`

The documented reply is:

`15 03 02 02 9A 09 4C`

The TS01 reply carries `0x029A` = 666, which the manual divides by 10 to give **66.6 NTU**. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

The manual gives a two-point turbidity calibration only for the TS200/TS4000 register family, at `0x1010/0x1011`: zero uses `0x0001` + `0x0000`, and full scale uses `0x0002` + `0x0001`. It gives no complete frame, standard concentration, settling time or verification method. TS01 calibration is not documented. Clean the optical face, use a freshly prepared reference appropriate to the range, and record the register readback. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. The article gives no warm-up or response time. Allow the probe to reach the sample temperature, keep the optical face wet and bubble-free, and watch the raw NTU value for drift before comparing with a reference. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino TS01, TS200 and TS4000 turbidity probes draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. The article states **0.2 W** and does not break the figure down by model or separate sleep/active states; these probes have no radio sleep mode. On a 12 V rail that works out at **16.67 mA** per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

#### Worked example 1 — one turbidity probe on a 12 V rail

At 0.2 W, a 12 V rail supplies `I = 0.2 / 12 = 0.01667 A`, or **16.67 mA** on a lossless basis. At the minimum 10 V the same power implies **20.0 mA**; at 30 V it implies about **6.67 mA**. Those are arithmetic estimates from the single printed power figure, not measured inrush data. A 12 V regulated rail inside the 10–30 V range and with margin above the probe current is the simplest bench supply.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

If three probes share a WQS-LB/LS installation, `3 × 0.2 W = 0.6 W` at the sensors, or `0.6 / 12 = 50 mA` at 12 V before cable and supply losses. The host's own consumption is separate. Keep the probes' DC return away from pump/valve switching currents and measure the terminal voltage while the logger transmits so a sag is not mistaken for an optical fault.

**Battery caution:** the TS probes have no internal battery and no LoRaWAN radio. A WQS-LB/LS battery powers a low-duty logger; it does not make a continuously powered turbidity electrode free of supply-budget calculations. Use an appropriately sized external rail and protect against reverse polarity.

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

The article's maintenance instruction is deliberately brief: the probe can be immersed without a protective tube, and if water conditions are complex the probe should be wiped frequently. It gives no cleaning agent, no wiper mechanism, no replacement window and no pressure/abrasion limits. Keep the 90° optical faces clean and free of biofilm, silt and trapped air; rinse with clean water and use only a soft, non-scratching wipe unless Dragino support approves a chemical. The stated normal-use life is one year. Do not open the sealed body; the connector is excluded from the IP68 claim.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Clean-water outlet monitoring.** Use TS200 in the 0–200 NTU range where low-level changes matter, and record a grab-sample or portable-nephelometer comparison at the same point. Check whether the reference instrument uses the same 90° geometry.
* **River, channel or retention-basin monitoring.** TS01 spans 0–1,000 NTU and omits temperature. It suits a supervised site where a worker can wipe the optical face after storms; fix the probe away from the sediment bed and fluctuating surface.
* **High-solids process or storm-water surge.** TS4000 covers up to 4,000 NTU, but its ±5 % FS accuracy is about ±200 NTU. Use it to detect large changes or dilution events, not as a substitute for a low-level compliance instrument at 10 NTU.
* **WQS-LB/LS field station.** Fit the turbidity electrode as one of the logger's water-quality inputs and check FPort 2/FPort 3 decoding. The logger, not the probe, performs the LoRaWAN join and battery management.
* **Bench validation before installation.** Power the probe from a 12 V supply, query the default address, confirm the reply length and CRC, then move the probe between clear water and a prepared reference to verify the sign and scaling of the NTU reading.

### Troubleshooting

| Symptom                                  | Likely cause                                                           | Fix                                                                                                                                        |
| ---------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| No reply at all                          | No supply, reversed A/B, wrong address or wrong port settings          | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                                                        |
| Reply is garbled or CRC fails            | Baud/parity mismatch, ground reference missing, long unshielded branch | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch                                                   |
| Reading is exactly a boundary value      | Probe disconnected or register not populated                           | Check wiring and the host sentinel; do not treat a sentinel as a measurement                                                               |
| Reading is plausible but wrong           | Wrong scaling, temperature-compensation setting or calibration         | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration                                          |
| Reading drifts quickly                   | Fouling, bubbles, low flow, old standard or electrode ageing           | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                                                      |
| Reading jumps with a pump                | Electrical noise or supply sag                                         | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage                                      |
| Host shows no probe slot                 | Host probe list/address or decoder does not match the fitted model     | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again                                              |
| No reply from a new probe                | Wrong default address or baud rate, no 10–30 V supply, reversed A/B    | Try the model's default address (TS01 0x15, TS200 0x19, TS4000 0x20) at 9600 8N1; measure at the probe; swap A/B once                      |
| TS01 returns no temperature field        | TS01 has no temperature channel                                        | Do not poll a temperature register for TS01; use a separate thermometer or a TS200/TS4000 if temperature is required                       |
| NTU value is ten times too high or low   | Register not divided by 10, or the 50 NTU sub-range rule was ignored   | Apply the worked TS01 scaling first; for TS200/TS4000 confirm the model/range multiplier and the misaligned `0x0001` row                   |
| Two-point calibration has no effect      | Calibration write sequence or register values were not accepted        | Confirm `0x1010/0x1011` with function 10, read back, clean the window, and compare with a reference; obtain the missing delay from Dragino |
| Reading drifts after rain or in algae    | Biofilm, silt or bubbles on the optical face                           | Wipe frequently as the manual requires; remount away from bubbles and sediment; compare before and after wiping                            |
| Reading changes when pump starts         | Supply sag, electrical noise or suspended bubbles                      | Use a dedicated/regulated supply, separate the return from the pump, and move the inlet away from entrained air                            |
| Address query returns an odd/short frame | The printed `01 03 00 20 F0` example is incomplete                     | Treat the printed reply as illustrative only; capture the real bytes with a serial tool and confirm the address register with Dragino      |
| Reading is too noisy for low-NTU work    | Model range is too wide for the application                            | Compare the ±5 % FS band across TS200, TS01 and TS4000; choose the narrowest range that covers the process maximum                         |

### References and validation

This page was written from the Dragino Documentation Center article for DR-TS200, DR-TS4000 -- Water Turbidity Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino TS01, TS200 and TS4000 turbidity probes was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-ts200-dr-ts4000-water-turbidity-sensor

* **The TS200/TS4000 register table is visibly misaligned.** `0x0001` mixes temperature and turbidity deviation, `0x0050` has a blank description, and `0x07D1` is assigned both to address change (1–254) and to baud-rate index. The table cannot be implemented literally; obtain a corrected register map from Dragino.
* **The address-query reply `01 03 00 20 F0` is only five bytes.** A normal Modbus function-03 response needs address, function, byte count, data and two CRC bytes. Capture a real reply before building a parser.
* **A current-loop impedance table appears on an RS485-only article.** The table (9 V/<250 Ω, 12 V/<400 Ω, 20 V/<500 Ω, 24 V/<900 Ω) does not belong to the stated interface and should not be used to wire a 4–20 mA loop.
* **The model naming differs between the manual and the workbook.** The article uses TS01, TS200 and TS4000; the workbook has DR-TS1 and DR-TS200 rows with no TS4000. Confirm that DR-TS1 is the TS01 and that the SKU denotes the same probe.
* **The resolution statement does not map 0.1 NTU versus 1 NTU to models.** Buyers needing a low-level resolution guarantee should ask Dragino which model has each resolution.
* **Only DR-TS1 and DR-TS200 are visible in the workbook, each from one retailer, and neither match is confirmed.** No TS4000 retailer row exists in the 18 December 2026 snapshot.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-PH01 pH probe](dragino-dr-ph01-ph-probe.md) · [DR-ECK EC probes](dragino-eck-ec-probes.md) · [DR-ORP1 ORP probe](dragino-dr-orp1-orp-probe.md) · [DR-DO1/DO2 dissolved oxygen](dragino-do1-do2-dissolved-oxygen.md) · [DR-CL residual chlorine probes](dragino-cl-2ml-10ml-residual-chlorine.md)
