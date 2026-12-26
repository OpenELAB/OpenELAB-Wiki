---
description: >-
  Dragino DR-ORP1 ORP probe guide: redox range, platinum electrode care, Modbus
  address 0x13, 0x0000 register scaling, two-point 86/256 mV calibration, WQS-LB
  FPort 2 decoding, installation, retailer pr
keywords:
  - Dragino DR-ORP1
  - Dragino DR-OPR1
  - ORP probe RS485 Modbus
  - oxidation reduction potential sensor
  - DR-ORP1 Modbus address 0x13
  - ORP probe calibration 86 mV 256 mV
  - platinum ORP electrode cleaning
  - DR-ORP1 register 0x0000
  - ORP probe 3.3M KCl storage
  - ORP sensor WQS-LB
  - ORP mV disinfection control
  - Dragino ORP probe price
  - ORP probe 0.6 MPa IP68
  - ORP electrode passivation 0.1M HCl
  - Dragino ORP troubleshooting
---

# Dragino DR-ORP1 ORP Probe: RS485 Modbus, Two-Point Calibration, Platinum Care and Host Integration

{% hint style="info" %}
**A platinum-electrode oxidation-reduction potential probe with an integrated RS485 Modbus-RTU transmitter.** It reads −1,999 to +1,999 mV at 1 mV resolution with ±3 mV accuracy and ≤2 mV/24 h stability, runs from DC 7–30 V at 9600 8N1 from factory address 0x13, and is polled by a WQS-LB/LS logger or any Modbus master. It is a sensing electrode, not a LoRaWAN node.
{% endhint %}

### What Dragino DR-ORP1 oxidation-reduction potential (ORP) probe is — and what it is not

The DR-ORP1 is a **combination platinum ORP electrode with an integrated RS485 Modbus-RTU transmitter**. Oxidation-reduction potential, usually shortened to ORP or redox, is the measured tendency of a solution to accept or donate electrons, reported in millivolts against the probe's own reference electrode. A positive reading means the sample is oxidising — free chlorine, ozone, permanganate or dissolved oxygen push it positive; a negative reading means reducing conditions — sulphite, sulphide, ferrous iron or organic load pull it negative. That single number is the standard control signal for chlorine dosing in pools and cooling towers, for disinfection and aeration in wastewater plants, for aquaculture, and for rinse-water monitoring in metal finishing, because it reacts within seconds to a change in the oxidant balance.

| Property          | Official value                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Measuring range   | −1,999 … +1,999 mV                                                                                |
| Resolution        | 1 mV                                                                                              |
| Measurement error | ±3 mV                                                                                             |
| Stability         | ≤ 2 mV per 24 hours                                                                               |
| Electrode         | Platinum sheet (the maintenance text refers to the platinum sheet at the bottom of the electrode) |
| Interface         | RS485, 9600 baud, Modbus-RTU, 8-N-1, factory address 0x13                                         |

**ORP is not a concentration measurement.** The electrode responds to the _ratio_ of oxidised to reduced species, so the millivolt output moves with pH, temperature, ionic strength and the specific chemistry in the sample. A chlorine residual in mg/L cannot be read from the mV value without a site-specific calibration curve and a pH reading; what ORP gives you is a fast, drift-stable control variable that a dosing controller can hold at a setpoint. This is why an ORP probe is normally paired with a pH probe on the same WQS-LB/LS host rather than used alone: the same free-chlorine concentration produces a different ORP at pH 7.0 than at pH 8.0.

**It is a probe, not a radio node.** The DR-ORP1 has no antenna, no battery and no LoRaWAN join procedure. It is powered from an external DC 7–30 V supply and polled over RS485 by a host — normally a Dragino **WQS-LB/LS** water-quality logger, which accepts up to three water-quality probes (pH, ORP, EC, DO and turbidity among them) and publishes the ORP slot in its LoRaWAN FPort 2 real-time uplink and FPort 3 datalog. A third-party Modbus master, PLC or USB-RS485 adapter works equally well with the documented frames below.

**Two spellings exist in the supply chain.** The official Dragino Documentation Center article and the IoT-Shop SKU use **DR-ORP1**; the retailer comparison workbook also contains an EXP-Tech row typed **DR-OPR1** and describes it as the "ORP Redox sensor". The letters are transposed, and the price and product class match the same probe. Quote the official spelling `DR-ORP1` on the purchase order and carry the retailer's `DR-OPR1` text as an alias so that the invoice and the asset register can be reconciled.

### Variant, probe and order-code matrix

There is one DR-ORP1 electrode and no radio-band variants; the band suffix belongs to the WQS-LB or WQS-LS host that powers it. The family around the probe is therefore a small matrix of probe, host and accessory.

| Order code                        | Role                                 | Notes                                                                             |
| --------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------- |
| DR-ORP1                           | ORP electrode with RS485 transmitter | −1,999…+1,999 mV; 1 mV; ±3 mV; factory address 0x13; 5 m cable; 3/4-inch thread   |
| DR-OPR1                           | Retailer alias                       | Same probe, transposed letters in the workbook's EXP-Tech row                     |
| WQS-LB / WQS-LS                   | LoRaWAN water-quality logger (host)  | Supplies +12 V, polls 1–3 probes, publishes FPort 2 real time and FPort 3 datalog |
| DR-6P-YCX-5M / DR-6P-YCX-10M      | 6-pin extension cable                | Confirm connector and length for a longer cable run; the probe's own lead is 5 m  |
| DR-PH01                           | pH probe                             | Sits beside the ORP probe on the same host when the control logic needs pH        |
| DR-ECK1.0 / DR-ECK10.0 / DR-EC200 | Conductivity probes                  | Same family, same bus, same 9600 8N1 settings                                     |
| DR-DO1 / DR-DO2                   | Dissolved-oxygen probes              | Same family; DO2 is the seawater variant                                          |
| DR-TS1 / DR-TS200 / DR-TS4000     | Turbidity probes                     | Same family; TS01 uses a different address and register map                       |

**Addresses must be chosen as a set.** On one WQS-LB/LS the probes share a single RS485 pair, so every fitted probe needs a different address. The factory addresses published on the individual articles are DR-ORP1 `0x13`, DR-PH01 `0x10`, DR-ECK1.0 `0x12`, DR-ECK10.0 `0x11`, DR-EC200 `0x01` and the turbidity probes in the 0x15–0x20 range. In practice the factory values already differ on a single model set, but a probe taken from a previous project may have been re-addressed; read every address before wiring the bus.

**What the family does not contain.** There is no "ORP2", no high-temperature ORP variant, no wireless ORP node and no temperature output on this article. Where a project needs both ORP and temperature in the LoRaWAN payload, the WQS host provides the temperature slot, not the ORP probe.

### Official specifications

The table below quotes §1.1 of the official article verbatim in substance; where the article prints no value, the cell says so rather than borrowing a figure from a sibling product.

| Parameter                   | DR-ORP1                                                 |
| --------------------------- | ------------------------------------------------------- |
| Power input                 | DC 7–30 V                                               |
| Power consumption           | Not printed on this article                             |
| Interface                   | RS485, 9600 baud                                        |
| Protocol                    | Modbus-RTU, no parity, 8 data bits, 1 stop bit (8-N-1)  |
| Measuring range             | −1,999 … +1,999 mV                                      |
| Resolution                  | 1 mV                                                    |
| Measurement error           | ±3 mV                                                   |
| Stability                   | ≤ 2 mV / 24 hours                                       |
| Working ambient temperature | 0–60 °C                                                 |
| Ingress protection          | IP68, except at the connector interface                 |
| Maximum pressure            | 0.6 MPa                                                 |
| Cable length                | 5 m                                                     |
| Factory Modbus address      | 0x13                                                    |
| Temperature output          | Not printed — the article shows no temperature register |

**Reading the accuracy figure.** ±3 mV is an absolute error, not a percentage of the reading, and the stability line (≤ 2 mV per 24 h) is a separate drift budget. Together they mean that an ORP-based dosing setpoint is typically trusted within a band of a few tens of millivolts across a day, which is why controllers use a hysteresis band and a dose-rate limit rather than a knife-edge threshold. The article does not state the reference temperature or whether either figure includes the reference-electrode potential; a stable process reading is usually more valuable than an absolute value traceable to a millivolt standard.

**What the pressure and ingress numbers mean.** IP68 applies to the probe body but explicitly excludes the connector interface, so the cable entry must be above the waterline or inside a sealed junction. The 0.6 MPa maximum is a static pressure limit (about 6 bar), not a rating for steam, pulsing pump heads or a closed pipe with water hammer. The 0–60 °C ambient figure is the working range of the instrument; the article does not print a sample-temperature range for the electrode or a temperature-compensation coefficient for ORP.

### Specifications the manual does not publish

The article is a product sheet plus a command note, and it omits several parameters a plant specification will ask for. It does not publish a power-consumption figure, a response time (t90), a minimum immersion depth, a maximum flow velocity, a suspended-solids limit, a wetted-materials list, the reference-electrode chemistry or electrolyte, a service life, a cable-jacket material, a packed mass or dimensions in text (the mechanical drawing is an image). It also prints no temperature register, no temperature-compensation coefficient and no firmware or serial-number read command.

**Why the omissions matter for procurement.** A buyer comparing ORP probes on a datasheet would normally want the reference type (Ag/AgCl or calomel), the junction type, the electrolyte-replenishment interval and the electrode's expected life in the target water. None of these appears on the Dragino article. They should be requested from Dragino or the reseller in writing for a regulated installation; what the article does establish is the electrical interface, the measurement range, the ±3 mV error, the stability figure, the IP68/0.6 MPa mechanical envelope and the exact Modbus frames.

**Not published, but checkable on the bench.** Supply current, warm-up drift from dry storage and the time to settle after a cleaning cycle are all measurable in a few minutes with a series meter and a stirred standard. Record them on the asset record rather than at the end of a troubleshooting session.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook lists the probe in two rows, under two spellings and from two retailers. Neither row is a quoted price from Dragino; both carry the workbook note "Single listing / match not confirmed", and no Antratek row exists.

| Workbook row                         | Retailer | SKU          | Price             | Notes                               |
| ------------------------------------ | -------- | ------------ | ----------------- | ----------------------------------- |
| Dragino DR-OPR1 ORP Redox sensor     | EXP-Tech | `DR-OPR1`    | €98 excl. VAT     | Transposed spelling; single listing |
| Dragino DR-ORP1 Water Quality Sensor | IoT-Shop | `DG-DR-ORP1` | €148.63 incl. VAT | IoT-Shop price includes VAT         |

**What the price difference is and is not.** The two figures are not directly comparable: the EXP-Tech number is ex-VAT and the IoT-Shop number is inc-VAT. If the German VAT rate of 19 % were applied to €98, the tax-inclusive figure would be about €116.62, still below the IoT-Shop listing; if the IoT-Shop price were stripped of tax it would be close to €125. A 10–30 % spread between two resellers for a low-volume import probe is ordinary, and neither row is a price from the manufacturer. Ask both for a current quotation, delivery time and whether the 5 m cable version is in stock.

**Position in the water-quality family.** Using the same workbook, the pH probe sits around €178 incl. VAT (IoT-Shop) and €180.70 excl. VAT (EXP-Tech), a dissolved-oxygen probe around €341–392, and an ECK1.0 around €117–165. The ORP probe is therefore a mid-priced member of the family, sensibly cheaper than DO and turbidity and comparable to pH. An ORP-and-pH pair for a chlorinated loop is two probes, one WQS-LB/LS host, one 12 V supply and one two-point set of ORP standards; the workbook does not price the WQS host, so request it separately with the probes.

**Buying checklist.** Confirm the order code `DR-ORP1`, the 5 m cable and the 3/4-inch thread, ask the reseller to confirm that the supplied unit answers at address 0x13, and buy at least one 86 mV and one 256 mV standard from the same supplier so that the two-point calibration in the manual can actually be performed. A spare protective bottle cap and a few grams of KCl are cheap insurance for a probe that may be cleaned in the field.

### The official illustrations: what each figure shows

![Dragino DR-ORP1 ORP probe](https://wiki.dragino.com/assets/images/DR-ORP1-cad3f5118561330e332de9a06ed58cf0.jpg)

_DR-ORP1 platinum ORP electrode with RS485 transmitter body, 3/4-inch thread and 5 m lead. Source: Dragino DR-ORP1 §1._

![DR-ORP1 wiring](https://wiki.dragino.com/assets/images/image-20241129142314-1-eddfca88aada0d0d5ebf34b54fa9d7b2.png)

_Wiring illustration for the DR-ORP1: DC supply and RS485 A/B; confirm the pin order before applying power. Source: Dragino DR-ORP1 §1.2._

![DR-ORP1 mechanical drawing](https://wiki.dragino.com/assets/images/image-20240714174241-2-cce844df8cb803110e5a9e6372376630.png)

_Mechanical drawing of the ORP probe body; use it for orientation and thread fit, not as a fabrication tolerance. Source: Dragino DR-ORP1 §1.3._

![DR-ORP1 submerged installation](https://wiki.dragino.com/assets/images/image-20240718191348-6-eda77a722a1173775104e33c53740e1c.png)

_Submerged installation: the lead passes through a waterproof pipe and the 3/4-inch thread seals to it. Source: Dragino DR-ORP1 §1.4._

![DR-ORP1 pipeline installation](https://wiki.dragino.com/assets/images/image-20240718191336-5-65dd159518a11c43e9b1f5c8a536cc33.png)

_Pipeline installation through the 3/4-inch thread shown in the official installation notice. Source: Dragino DR-ORP1 §1.4._

![WQS-LB FPort 2 real-time sensor table](https://wiki.dragino.com/assets/images/1751878076682-610-f19639f3b3f673d43df1aea5fa2576c7.png)

_WQS-LB/LS FPort 2 real-time layout, where the ORP slot is decoded alongside the other fitted probes. Source: Dragino WQS-LB/LS §2.2.2._

### What is in the box, what must be ordered separately and what to check at receipt

The article has no numbered packing list, so the table below separates what the page shows or describes as part of the probe from what a working installation needs and must be ordered in addition.

| Item                                          | Supplied with a DR-ORP1? | Comment                                                                                                                                     |
| --------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| ORP electrode, transmitter body and 5 m lead  | Yes                      | The only cable length printed in §1.1                                                                                                       |
| Protective bottle with soaking solution       | Yes                      | The maintenance text says the bottle at the front of the electrode holds soaking solution that keeps the platinum sheet and junction active |
| 3/4-inch mounting thread                      | Part of the body         | The mating pipe fitting, flange or gland is a site item                                                                                     |
| WQS-LB/LS host or another Modbus master       | **No**                   | Required for power, polling and any LoRaWAN uplink                                                                                          |
| DC 7–30 V supply                              | **No**                   | A regulated 12 V rail is convenient; measure at the probe                                                                                   |
| 86 mV and 256 mV ORP standard solutions       | **No**                   | Needed for the manual's two-point calibration                                                                                               |
| 3.3 M KCl storage solution                    | **No**                   | Prepared by the user: 25 g analytical-grade KCl in 100 mL of pure water                                                                     |
| Flow-through cell, pipe fitting, junction box | **No**                   | Select for the submerged or pipeline installation the page shows                                                                            |
| Calibration certificate                       | **No**                   | Not mentioned on the article; request one if the project requires traceability                                                              |

At receipt, keep the protective bottle upright and do not let the platinum tip dry out. Inspect the platinum sheet for scratches or deposits, check that the cable gland is undamaged, confirm the model label reads DR-ORP1 and record the serial number before the probe enters service. If the probe has been stored dry, the maintenance text says its performance is restored by soaking — see the care section below.

### Modbus frames, register scaling, address change and two-point calibration

The DR-ORP1 speaks standard Modbus-RTU at 9600 baud, 8 data bits, no parity and 1 stop bit, from factory address **0x13**. Function `03` reads holding registers and function `06` writes a single register. Every frame below is copied from §1.6 of the official article, and the CRC-16 (Modbus, low byte first) of each printed frame was recomputed during this review and matches.

**Read the ORP value.** Query register `0x0000`, quantity 1:

* Request: `13 03 00 00 00 01 87 78`
* Reply: `13 03 02 02 AE 80 9B`
* Decode: `0x02AE` = 686 → **686 mV**

The register is a 16-bit signed value in millivolts. The article's worked example is positive; for a reducing sample the same register is read as two's complement (for example `0xFC18` would be −1,000 mV). Confirm the sign convention by dipping the probe in a reducing standard or a sulphite solution before trusting an alarm on a negative value.

**Address query.** With only one probe on the bus, broadcast:

* Request: `FE 03 00 50 00 00 51 D4`
* Reply (as printed): `01 03 00 20 F0`

The article's note explains that with broadcast address `0xFE` the host can connect to only one slave and the reply still carries the original address, which is how an unknown address is recovered. The printed response row is copied across the water-quality family and its "data length 00" cell is not a literal byte count; read the address byte and confirm by re-querying that address directly.

**Change the address.** The worked example changes address 1 to 2 through register `0x0050`:

* `01 06 00 50 00 02 08 1A` → the new address is `00 02`, the frame echoes back on success

Substitute the probe's actual address in the first byte and recompute the CRC when you choose a different value. The article does not print a valid address range for this model; the sibling DO1/DO2 article gives 1–119, so keep new addresses inside that window.

**Intercept register.** §1.6.3 offers a "modify intercept" write to register `0x0010`:

* Frame printed: `13 06 00 10 00 64 8A 96` (writes `0x0064`, decimal 100)
* Sentence printed: "Change the intercept of the sensor with address 1 to 10 (default 0), which is 0X000A in the command."

The sentence and the frame disagree on the value (10 versus 100), the sentence refers to address 1 while the frame uses 0x13, and the printed "response" table repeats the request frame byte for byte instead of a normal echo with a CRC. Treat this register as undocumented, read its factory value first if you ever need it, and prefer the two-point calibration below for traceable adjustment.

**Two-point calibration.** §1.6.5 defines a two-point calibration at **86 mV** and **256 mV**. In each step the electrode is rinsed in distilled water, placed in the standard, and the command below is sent once the reading is stable. The payload `FF FF` is a fixed trigger, not the standard's value:

| Step | Standard | Frame (address 0x13)      | Register |
| ---- | -------- | ------------------------- | -------- |
| 1    | 86 mV    | `13 06 00 24 FF FF CB 03` | `0x0024` |
| 2    | 256 mV   | `13 06 00 25 FF FF 9A C3` | `0x0025` |

After the second step, read `0x0000` again in each standard to confirm that the reported millivolts track the buffer values. The article does not print the order in which the two points may be applied beyond the numbering shown, so follow the printed order 86 mV first, then 256 mV.

### Bench commissioning, two-point calibration and platinum-electrode care

**There is no vendor configuration app for the DR-ORP1.** Configuration is a Modbus session over the RS485 pair. Work with one probe on the bus, a current-limited 12 V supply and a USB-RS485 adapter at 9600 8N1, and record every raw request and reply in a notebook or log file.

**A safe bench sequence.** (1) Power the probe inside its 7–30 V range, with the connector dry and the protective bottle removed only after the probe is ready to be immersed. (2) Send `13 03 00 00 00 01 87 78`; a reply of `13 03 02 02 AE 80 9B` confirms the address and wiring. (3) If there is no reply, connect only this probe and send `FE 03 00 50 00 00 51 D4` to recover the address. (4) Decide a unique site address, write it to `0x0050` with function `06` and re-query at the new address. (5) Only then wire the probe onto the shared WQS-LB/LS bus.

**Before you calibrate, decide whether you need to.** §1.5 says ORP electrodes generally do not need calibration and can be used directly; when there is doubt about the electrode or the results, check the potential in an ORP standard solution and recalibrate or replace the electrode if it fails. The same maintenance section also carries the family sentence about calibrating before each use and every three months for long-term service. The consistent reading is: check against a standard at commissioning and at the site's review interval, calibrate when the check is outside tolerance, and treat the three-month line as the maximum interval for a dirty application rather than an instruction to re-calibrate a probe that passes its check.

**Two-point calibration, step by step.** Rinse the electrode in distilled water and place it in the 86 mV standard. Stir gently, let it stand and wait for a stable reading. Send `13 06 00 24 FF FF CB 03`. Rinse again, place the probe in the 256 mV standard, wait for a stable reading and send `13 06 00 25 FF FF 9A C3`. Read `0x0000` in both standards to verify; record the standard lot numbers, the temperature and the before/after millivolt values. If either frame's CRC is wrong, fix it in the Modbus tool rather than editing the frame by hand.

**Storage and reactivation.** The protective bottle holds a soaking solution that keeps the platinum sheet and the liquid junction active; loosen the cap, pull out the electrode and rinse with pure water before use. The article's recipe for the soaking solution is **25 g of analytical-grade potassium chloride dissolved in 100 mL of pure water**, a 3.3 M KCl solution. Probes in frequent use can be kept in this solution; a probe stored dry should be soaked before use.

**Cleaning and passivation recovery.** Rinse in deionised water before and after every measurement. For general contamination, clean with a solution chosen for the contaminant. If the platinum is heavily coated with an oxide film, the article suggests applying toothpaste to the platinum surface and gently scrubbing to restore its lustre. For long-term passivation — reduced slope, slow response, inaccurate readings — soak the platinum sheet in **0.1 M hydrochloric acid for 24 hours** (9 mL of hydrochloric acid diluted to 1,000 mL with distilled water), then in **3.3 M KCl for a further 24 hours**. Do not open the body; if the probe cannot be restored, replace it.

**Installation notes from §1.4.** Do not power the probe while connecting cables and double-check the wiring before power-on. For submerged use the cable passes through a waterproof pipe and the 3/4-inch thread on top of the probe joins the 3/4-inch thread of that pipe with raw tape; the top of the probe and the cable must not be flooded. For pipeline use the probe connects through the same thread. Shake bubbles from the tip before measuring, stir in the sample to speed the response and then let it stand.

### Downloads and technical documents

| Resource                                   | What it contains                                                                                                               | Where to get it                                                                                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| DR-ORP1 official article                   | Specification, wiring, mechanical drawing, installation notice, maintenance, RS485 frames and the two-point calibration method | [Dragino Documentation Center](https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-orp1-oxidation-reduction-potential-sensor) |
| Water Quality Sensor Transmitter Datasheet | The datasheet linked from §2 of the article                                                                                    | The article's "Water Quality Sensor Datasheet" section                                                                                        |
| WQS-LB/LS manual                           | Host ports, FPort 2 real-time and FPort 3 datalog layouts, host calibration commands such as `AT+CALORP=86` / `AT+CALORP=256`  | [Dragino WQS-LB/LS](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/)                           |
| Dragino end-node decoder                   | Decoder source for host payloads, including the WQS FPort 2 and FPort 3 layouts                                                | [dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder/tree/main/)                                                    |
| ORP standards (86 mV, 256 mV)              | Certified redox buffers with temperature tables                                                                                | A certified laboratory supplier; not in the probe box                                                                                         |
| 3.3 M KCl soaking solution                 | 25 g analytical-grade KCl in 100 mL pure water                                                                                 | Prepared by the user from the article's recipe                                                                                                |

No firmware image, PC utility, CAD file or calibration certificate template is published on the article. The mechanical drawing is an image rather than a dimensioned CAD part. For a validation package, ask Dragino for a calibration certificate, a wetted-materials declaration and a reference-electrode statement, and record the answer against the asset.

### Frequently asked questions

**Is the DR-ORP1 a LoRaWAN device?** No. It is an RS485 Modbus electrode. A WQS-LB/LS or another Modbus master powers and polls it, and the host owns the LoRaWAN uplink. The ORP value appears in the host's FPort 2 real-time payload and, if datalogging is enabled, in the FPort 3 entries.

**What is the difference between ORP and pH?** pH measures hydrogen-ion activity; ORP measures the electron balance. They are related in a chlorinated or aerated sample — the same chlorine residual reads differently at different pH — so chlorinated-water control usually fits both probes on one host.

**What address does it ship at?** Address `0x13` with 9600 baud, 8-N-1. Confirm by reading `0x0000`; if the probe has been used before, use the broadcast address `0xFE` query to recover the current address.

**What do the raw registers mean?** Register `0x0000` is a signed 16-bit millivolt value: the manual's example `0x02AE` is 686 mV. There is no decimal scaling to apply.

**How do I calibrate it?** Two points at 86 mV and 256 mV, by writing `0xFFFF` to registers `0x0024` and `0x0025` with function `06`. Many sites only check against a standard and calibrate when the check drifts.

**Do I need to calibrate it at all?** The maintenance section says ORP electrodes generally do not need calibration, while the same page also recommends calibration before use and every three months for long-term service. Check against a standard and calibrate when the check is outside tolerance, or when the site's quality system requires a documented calibration.

**How should it be stored?** In the protective bottle with 3.3 M KCl soaking solution (25 g analytical-grade KCl in 100 mL pure water), or in this solution when not in use. Rinse in pure water before measuring.

**The reading is slow after cleaning. What can I do?** Restore the surface as the manual describes: 0.1 M HCl for 24 h followed by 3.3 M KCl for 24 h for passivation; toothpaste and a gentle scrub for an oxide film. If the probe remains sluggish, replace it.

**Can it be submerged?** Yes, the body is IP68 and rated to 0.6 MPa, but the connector interface is excluded from the IP68 claim — route the cable through a waterproof pipe and keep its top above water.

**Does it output temperature?** No temperature register is printed on the article. Where a LoRaWAN payload needs temperature, the WQS host supplies it.

**What is the difference between DR-ORP1 and DR-OPR1?** A transposed spelling of the same probe, used in one retailer workbook row. Order the official `DR-ORP1` code.

### Step-by-step: power, address and read the probe from a Modbus host

Dragino DR-ORP1 oxidation-reduction potential (ORP) probe is an **RS485/Modbus RTU sensing electrode, not a LoRaWAN end node**. It has no radio, no LoRaWAN join procedure and no network identity. The radio belongs to the host — normally a Dragino **WQS-LB/LS**, which accepts up to three water-quality probes, or a third-party Modbus master. This distinction controls the whole commissioning sequence: first prove the electrode on a bench with a Modbus tool, then add it to the host and confirm the host's uplink decoding.

#### Step 1 — Plan the bus, addresses and power before connecting anything

List every probe that will share the RS485 pair: model, Modbus address, supply range, current draw and cable length. The factory address for Dragino DR-ORP1 oxidation-reduction potential (ORP) probe is **`0x13`**. The address-change example printed across the water-quality articles uses address 1 → 2 at register `0x0050`; the DO1/DO2 article is the only one that states a permitted range (**1–119**), so treat that as the family reference and confirm with Dragino where an individual page is silent. Give each probe a unique address before it joins a multi-drop bus, and write the assigned address on the asset record rather than on the cable alone.

Every probe has its own DC supply input: DC 7–30 V (the article prints no power-consumption figure, so measure the current). A 12 V regulated rail is the usual choice because it sits inside every listed range, but confirm the actual model's limit before applying power. The WQS-LB/LS provides a controllable +12 V output and can read up to **three** water-quality probes on one RS485 bus. Its battery powers the logger, not an unlimited sensor load. Size the external supply for the sum of the probe currents and the host, with margin for start-up; do not wire a probe to the host's battery terminal.

#### Step 2 — Wire power and RS485 with the supply off

Identify VCC, GND, RS485-A and RS485-B from the official wiring figure on this page. Connect A to A and B to B at the host, power the probe from the stated DC range, and do not apply power while making connections — the installation notices explicitly warn against wiring live. Use the supplied **5 m** cable, or the correct Dragino extension, and keep the cable gland or 3/4-inch thread sealed so the connector area — the one part not covered by the IP68 claim — cannot stand in water. A reversed A/B pair is the most common reason a healthy probe returns nothing; swap the pair once and retry.

For a two-wire RS485 bus, daisy-chain from probe to probe rather than star-wiring long branches. Keep the screen earthed at one end, separate the bus from switched inductive loads, and record the polarity at each junction. If the probe is installed in a pipe, use the flow-through or immersion arrangement on this page: trapped air, a dead cavity or a dry electrode all produce plausible-looking but wrong numbers.

#### Step 3 — Confirm 9600 baud, 8N1 and a Modbus-RTU master

The communication settings printed in the manual are **9600 baud, no parity, 8 data bits, 1 stop bit**, standard Modbus-RTU. Use a USB-RS485 adapter and a serial terminal or Modbus poll utility for the bench check. Send one read at a time and capture both the request and the exact reply in hexadecimal. The documented request for Dragino DR-ORP1 oxidation-reduction potential (ORP) probe is:

`13 03 00 00 00 01 87 78`

The documented reply is:

`13 03 02 02 AE 80 9B`

Here `0x02AE` = 686, so the reply reports **686 mV**; the register is a signed 16-bit value, so a reducing sample reads below zero in two’s complement. The frame is the authority for scaling: a displayed number is only correct when address, function code, byte count, register order and CRC all match the manual. A response whose CRC is wrong should be discarded rather than rounded into a reading.

#### Step 4 — Recover or change an address one probe at a time

If the address is unknown, use broadcast address `0xFE` with function `03`, start register `0x0050` and quantity 0, as printed in the address-query example: `FE 03 00 50 00 00 51 D4`. Connect only one slave while broadcasting, because several devices would answer together. The reply reports the probe's actual address and version. To change an address, write the new value to register `0x0050` with function `06`; the manual's example `01 06 00 50 00 02 08 1A` changes address 1 to 2. Power-cycle or re-query afterwards and update every polling template that used the old address.

#### Step 5 — Add the probe to the WQS-LB/LS host

The WQS-LB/LS identifies itself with Sensor Model **0x3C** in its FPort 5 device-status frame. Its FPort 2 real-time uplink carries a flag byte followed by turbidity, dissolved oxygen, ORP, ECK10, ECK1 and pH slots; a probe that is not fitted may appear as a sentinel — for example, the manual's temperature field shows `0x0CCC` (`327.6 °C`) when the optional DS18B20 is absent. Do not “fix” a sentinel by inventing a temperature. Its FPort 3 datalog entry carries turbidity, DO, ORP, ECK10, ECK1, pH and a four-byte Unix timestamp; datalogging requires `SYNCMOD=1` and `PNACKMD=1`.

Add the electrode to the host's configured probe set, confirm the address and model agree, then read one FPort 2 frame. If the host supports the WQS family calibration shortcuts, the manual's `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALZD2/4` and `AT+CALNTU` commands are host convenience commands; direct Modbus writes on this page remain the model-specific procedure. For a third-party master, poll the register named below at the chosen interval instead of relying on the host payload layout.

#### Step 6 — Calibrate in the conditions the probe will actually see

The DR-ORP1 uses a **two-point calibration** at **86 mV** and **256 mV**, triggered by writing `0xFFFF` to register `0x0024` (86 mV, `13 06 00 24 FF FF CB 03`) and register `0x0025` (256 mV, `13 06 00 25 FF FF 9A C3`). Check against a standard first: the maintenance text says ORP electrodes generally need no calibration unless the check shows drift. Let the electrode and the standard solutions reach a stable temperature, rinse between solutions with distilled or deionised water, shake off the glass-bulb bubble on a pH/ORP probe, and record the standard's lot and temperature. Do not calibrate in a flowing sample or in a dirty cup. A calibration that is not written to the sensor — or that is overwritten by a later host command — is indistinguishable from drift, so read the register back after the write and store the before/after values.

#### Step 7 — Wet-test the installed probe, then enable periodic reporting

Fit the probe in the mount shown on this page, immerse the sensing end fully, remove trapped air and allow the response to settle. For ORP, shake bubbles from the tip, stir in the sample and then let it stand; a platinum surface that has been stored dry or recently cleaned can take several minutes to settle, so record the value only after it is stable. Compare the host's local reading with a grab sample or independent meter. Only then enable the normal reporting interval. If the reading jumps when a pump starts, separate the probe supply return from the pump circuit and check the 4–20 mA/RS485 wiring; if it drifts slowly, review cleaning, fouling and calibration rather than changing the Modbus scaling.

#### Step 8 — Record the probe as an instrument, not just a cable

Record the model, order code, serial number, factory and assigned Modbus address, supply voltage, cable length, installation position, calibration date, standards used, raw query/reply and host uplink values. Keep the manual's installation drawing and the wiring photo with that record. When a probe is replaced, restore the same address and compare the first reply with the retired unit's last reply before closing the job.

### Power, host budget and cable worked examples

Dragino DR-ORP1 oxidation-reduction potential (ORP) probe draws from an external DC supply; it does not contain a battery and does not join LoRaWAN. The ORP1 article gives the supply range (DC 7–30 V) but prints **no power-consumption figure**; the `< 0.5 W` rating of the sibling pH and EC probes is used here only as a reference class for the estimate. On a 12 V rail that works out at **≈42 mA** per probe (`I = P/V`), before cable drop and any start-up transient. The WQS-LB/LS host is a separate load, and its 8500 mAh Li-SOCl₂ LB cell or solar-charged LS battery is sized for the logger, not for a continuously powered electrode. A site that needs mains-free operation must budget the electrode rail separately.

A single DR-ORP1, taken at the sibling probes' `< 0.5 W` reference class, draws about `0.5 / 12 = 42 mA` on a 12 V rail. Because the ORP1 article does not publish its own consumption, treat 42 mA as a design placeholder and confirm it with a series meter before sizing a solar or battery system. A WQS-LB/LS carrying an ORP, a pH and a DO probe would then be about `3 × 42 = 126 mA` on the 12 V rail (roughly 1.5 W) plus the logger. A 12 V, 0.5 A regulated supply covers one to three probes with margin; a 1 A supply leaves room for a heated or pumped accessory.

#### Worked example 2 — one logger, three probes, one 12 V rail

Assume three probes of the family are connected to a WQS-LB, each at its printed worst case, plus the host. The arithmetic is deliberately simple: `P_probes = 3 × P_probe`, `I_probes = P_probes / 12`. A 12 V, 1 A regulated supply gives 12 W of nominal capacity; the probe sum plus the host's own draw must stay below that with margin for temperature and ageing. Do not infer the host's +12 V output current limit from the battery capacity — the manual gives no such continuous-current rating here, and a battery-backed logger that browns out when a heater or pump starts is a supply-design fault, not a sensor fault.

Because the ORP probe's consumption is unstated, a mains-free site should budget from a measurement rather than from this estimate. The 0.6 MPa pressure rating and the 5 m cable do not change the electrical budget, but cable length does: an extension adds loop resistance and drop, and the ORP probe's 7 V minimum is the same as its siblings'. If the site also runs a solenoid dosing pump from the same rail, separate the pump's return from the instrument supply.

The DR-ORP1 has no battery. The WQS-LB's 8500 mAh Li-SOCl₂ cell is a primary cell for the logger, not a supply for a continuously powered electrode; the LS variant's solar-charged Li-ion cell is likewise sized for periodic uplinks. Do not power the probe rail from a battery terminal, and do not connect a solar panel without a charge controller and regulator. The 7–30 V input is a DC supply input, not a battery-charging port.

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

Store the probe in its protective bottle with 3.3 M KCl (25 g KCl in 100 mL pure water), rinse in deionised water before and after measurement, shake bubbles from the tip and keep the glass/platinum tip away from hard objects. For passivated electrodes the article prescribes 0.1 M HCl for 24 h followed by 3.3 M KCl for 24 h; for an oxide film, toothpaste and a gentle scrub. Do not open the body; replace the electrode if cleaning does not restore it. The article also says to calibrate before each use and every three months for long-term service, and to replace aged electrodes promptly.

| Interval                              | Task                                                                                                             |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| At installation                       | Photograph the wiring, record the address, calibration date and first raw reply, and mark the cable at both ends |
| First week                            | Compare the reading with a grab sample; check for bubbles, fouling and cable movement                            |
| Monthly                               | Inspect the sensing face, flow path and connector; clean only by the method the manual permits                   |
| Quarterly (or per site risk)          | Re-check against a fresh standard or reference and recalibrate when the drift exceeds the project's tolerance    |
| After cleaning, calibration or repair | Re-read one raw frame and record the before/after value before returning the loop to service                     |
| Annually                              | Review electrode ageing, cable condition, supply loading and spares holding                                      |

### Deployment scenarios

* **Municipal wastewater disinfection.** Fit the ORP probe in a flow-through or submerged mount after the chlorine contact point and stream the millivolt value to a dosing controller. Use the WQS-LB/LS FPort 2 payload for the LoRaWAN record and keep a pH probe on the same host, because the ORP setpoint for a given disinfectant residual shifts with pH. Clean the platinum weekly in a sewage plant and check the standard monthly.
* **Aquaculture and recirculating tanks.** An ORP probe tracks the balance between feeding load and aeration; a falling trend alongside unchanged DO often precedes a filter problem. Mount it so that air bubbles from the aeration diffuser cannot reach the platinum tip, and protect the cable entry above the waterline.
* **Cooling tower or pool chlorine control.** ORP responds to free chlorine within seconds and is the classic dosing control variable. Pair it with a pH probe; keep a 86 mV/256 mV standard set on site for checks and enter the calibration date in the asset record.
* **Metal-finishing rinse tank.** A pH/ORP pair follows the rinse-water chemistry after pickling or plating. The probe's 0.6 MPa and IP68 ratings suit a submerged dip mount; the connector still needs a dry junction box, and the platinum tip needs a rinse after every shift.

### Troubleshooting

| Symptom                                             | Likely cause                                                           | Fix                                                                                                   |
| --------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| No reply at all                                     | No supply, reversed A/B, wrong address or wrong port settings          | Measure at the probe; swap A/B; use broadcast `FE` with one slave; confirm 9600 8N1                   |
| Reply is garbled or CRC fails                       | Baud/parity mismatch, ground reference missing, long unshielded branch | Use the documented 9600 8N1 settings; check common ground and screen; shorten the branch              |
| Reading is exactly a boundary value                 | Probe disconnected or register not populated                           | Check wiring and the host sentinel; do not treat a sentinel as a measurement                          |
| Reading is plausible but wrong                      | Wrong scaling, temperature-compensation setting or calibration         | Re-decode the raw two bytes; read the temperature register; re-run the model-specific calibration     |
| Reading drifts quickly                              | Fouling, bubbles, low flow, old standard or electrode ageing           | Clean per manual; wet the sensing face; use fresh standard; replace an aged electrode                 |
| Reading jumps with a pump                           | Electrical noise or supply sag                                         | Separate the probe return from the pump; add decoupling or a dedicated supply; check terminal voltage |
| Host shows no probe slot                            | Host probe list/address or decoder does not match the fitted model     | Confirm the address on the bus; update the host configuration and decoder; read FPort 2 again         |
| No reply to the query                               | Wrong address, no supply, or A/B reversed                              | Measure 7–30 V at the probe; broadcast `FE 03 00 50 00 00 51 D4` with one slave; swap A/B             |
| Reply CRC invalid                                   | Baud or parity mismatch, missing ground, long branch                   | Set 9600 8N1; add common ground; shorten the branch                                                   |
| Reading near 0 mV in a strongly oxidising sample    | Probe dry, fouled, or wired to the wrong input                         | Soak in 3.3 M KCl; clean per the manual; check the tip and the wiring                                 |
| Reading drifts slowly downward                      | Passivated platinum, biofilm or reference depletion                    | 0.1 M HCl 24 h then 3.3 M KCl 24 h; replace if not restored                                           |
| Reading slow to respond after cleaning              | Residual oxide film on the platinum                                    | Toothpaste and a gentle scrub; rinse in deionised water and retest                                    |
| Reading follows the pump, not the chemistry         | Electrical noise or a dosing pulse in the sample                       | Separate the probe return from the pump; sample a well-mixed point; add a settling delay              |
| Reading differs from a handheld meter by tens of mV | Reference-electrode differences and calibration state                  | Check both in the same standard at the same temperature; calibration is probe-specific                |
| Negative value alarms unexpectedly                  | Signed decoding not applied by the host                                | Decode `0x0000` as a signed 16-bit integer before alarm logic                                         |

### References and validation

This page was written from the Dragino Documentation Center article for DR-ORP1 -- Oxidation-Reduction Potential Sensor at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its specification, wiring, installation, maintenance and RS485-command sections, together with the WQS-LB/LS host manual where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No Dragino DR-ORP1 oxidation-reduction potential (ORP) probe was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/Non-Wireless-Sensors/water-quality/dr-orp1-oxidation-reduction-potential-sensor

* **The intercept example contradicts itself.** §1.6.3 says "change the intercept … to 10 … 0X000A", but the frame `13 06 00 10 00 64 8A 96` writes `0x0064` (decimal 100), and the sentence refers to a sensor at address 1 while the frame uses address 0x13. The printed "response" is the request repeated byte for byte. Treat register `0x0010` as undocumented and use the two-point calibration instead.
* **Address-query response row is malformed.** The reply to `FE 03 00 50 00 00 51 D4` is printed as `01 03 00 20 F0` — the byte-count cell reads `00` although the frame then carries two data bytes. The same table appears across the water-quality family; read the address byte and confirm with a direct query.
* **"No calibration needed" and "calibrate every 3 months" coexist.** §1.5 item 2 says ORP electrodes generally do not need calibration; item 9 says calibrate before each use and every three months in long-term service. Treat the check-with-a-standard rule as primary and the three-month line as the maximum interval.
* **The supplier spelling is transposed.** The workbook's EXP-Tech row is typed `DR-OPR1`; the official article and IoT-Shop SKU are `DR-ORP1`. Carry both spellings for reconciliation but order the official one.
* **Power consumption is not published.** Unlike the sibling pH and EC articles (which print < 0.5 W), the ORP1 article prints only the 7–30 V supply range. Any current budget for this probe is therefore an estimate until measured.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [DR-PH01 pH probe](dragino-dr-ph01-ph-probe.md) · [DR-ECK EC probes](dragino-eck-ec-probes.md) · [DR-DO1/DO2 dissolved oxygen](dragino-do1-do2-dissolved-oxygen.md) · [DR-TS turbidity probes](dragino-ts-turbidity-probes.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
