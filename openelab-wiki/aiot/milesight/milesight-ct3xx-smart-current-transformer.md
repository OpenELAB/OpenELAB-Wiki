---
description: >-
  Milesight CT3xx three-phase current transformer guide (CT303, CT305, CT310):
  phase wiring, payload decoding, downlinks, alarms, commissioning and official
  documentation.
keywords:
  - Milesight CT3xx
  - CT303
  - CT305
  - CT310
  - LoRaWAN current transformer
  - three-phase current monitoring
  - 3-phase energy monitoring
  - CT303 payload
  - CT3xx decoder
  - CT3xx datasheet
  - CT3xx user guide
  - phase current sensor
  - ampere hour metering
  - Milesight LoRaWAN
  - clamp current transformer
---

# Milesight CT3xx LoRaWAN Three-Phase Smart Current Transformer: CT303, CT305 and CT310 Setup, Payload

{% hint style="info" %}
**The Milesight CT3xx is a three-clamp LoRaWAN current transformer for three-phase AC monitoring. CT303, CT305 and CT310 provide 300, 500 and 1000 A RMS per CT, with 3.3 kHz sampling, 1 mA display resolution and Class A LoRaWAN on FPort 85. The design-critical conditions are three separate phase conductors, a sufficiently large wire hole, and the requirement that the device be powered from the phase A conductor; low-current sites also need 5 V USB power. Phase current on CT3xx is divided by 10, unlike the CT10x's ÷100 scaling.**
{% endhint %}

### What the CT3xx is — and what it is not

The **Milesight CT3xx** is a three-phase current-monitoring kit comprising a small LoRaWAN transceiver and **three split-core CT clamps**, one per phase. Each clamp measures the RMS current through its own phase conductor. The transceiver reports phase A, B and C instantaneous currents, accumulated charge per phase, calculated cumulative energy per phase, optional conductor temperature from a USB-C NTC probe, and threshold/over-range alarms. The family covers CT303 (300 A RMS per CT), CT305 (500 A RMS per CT) and CT310 (1000 A RMS per CT), with a common 3.3 kHz sampling specification, stated ±1% accuracy and 1 mA resolution.

It is a monitoring and energy-insight instrument. It is not a protective relay, revenue meter, power-quality analyser, phase-sequence meter or automatic transfer controller. The energy value is derived from accumulated ampere-hours multiplied by the configured line voltage and power factor; the unit does not measure voltage or power factor through its own voltage leads. A site that needs certified billing, harmonics, sags, swells, flicker or protective earth-fault detection must use a suitably certified instrument for those functions. The CT3xx data is useful for sub-metering, load disaggregation, machine runtime and identifying an unbalanced phase when the installation and supply basis have been checked.

**What it is not.**

* **Not a single-clamp three-phase meter.** Three CTs are required; each clamp sits around one insulated phase conductor. The device cannot infer three phases from one conductor.
* **Not self-powered from any phase at random.** When powered from the monitored conductors, the official datasheet and guide require the **phase A** CT on the phase A wire. Otherwise the unit can power off.
* **Not a universal 1000 A device.** CT303 has the smallest clamp and lowest minimum current; CT310 has a much larger wire hole and a 1000 A rating, but its minimum reporting current is also higher.
* **Not independent of the panel's electrical rules.** Non-invasive clamp installation does not remove the need for a qualified electrical worker, permit, risk assessment, PPE and local code compliance.
* **Not a local historian.** No storage/retransmission or history-query section is documented. Network-server or gateway buffering is required for outage backfill.
* **Not an outdoor, wet-area or hazardous-area product.** IP30, indoor installation, CE/FCC/UL508 are stated; no ATEX or IECEx approval is listed.

### Order codes, box contents and the purchasing snapshot

| Item                    | Official or workbook detail                                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Models                  | **CT303** 300 A RMS per CT; **CT305** 500 A RMS per CT; **CT310** 1000 A RMS per CT                                                             |
| Number of clamps        | Three CT clamps per transceiver                                                                                                                 |
| Radio bands             | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                                           |
| Workbook rows           | 19–21 in the OpenELAB Milesight comparison workbook captured 18 December 2026                                                                   |
| Workbook SKUs           | `MIL-CT303-868M`, `MIL-CT305-868M`, `MIL-CT310-868M`                                                                                            |
| Workbook price snapshot | €146.25, €224.79 and €353.31 incl. VAT respectively; dated snapshot only                                                                        |
| Packing list            | Check the current Milesight guide/box label for the transceiver, three CT clamps, cable harness, antenna, NTC/accessory content and quick guide |
| Configuration           | USB Type-C through Milesight ToolBox, or LoRaWAN downlink                                                                                       |
| Power                   | Induced from the phase A conductor, or 5 V USB Type-C                                                                                           |
| Manufacturer resources  | CT3xx product page, CT3xx user guide and CT3xx datasheet                                                                                        |

The workbook's `868M` suffix is a retail/order-code fragment; the official model family is regional. Confirm the bands actually ordered, the three CT ratings (they must all match), whether the NTC lead is included, the antenna variant and the packing list in writing. The workbook price is a dated retail comparison snapshot, not an OpenELAB or Milesight quotation. A price for a three-phase transceiver is not comparable with a single CT10x price unless the number of clamps and accessories is the same.

### Specifications that drive the design

| Parameter                           | CT303                                             | CT305             | CT310                | Design consequence                                                        |
| ----------------------------------- | ------------------------------------------------- | ----------------- | -------------------- | ------------------------------------------------------------------------- |
| Rated primary current per CT        | 300 A RMS                                         | 500 A RMS         | 1000 A RMS           | Choose the lowest rating that covers the maximum continuous phase current |
| Rated secondary current             | 150 mA RMS                                        | 150 mA RMS        | 150 mA RMS           | Internal CT ratio, not a user setting                                     |
| Minimum reporting current at 1 min  | 3 A RMS                                           | 5 A RMS           | 10 A RMS             | Induced-power minimum; use 5 V USB for lower currents                     |
| Minimum reporting current at 10 min | 2.5 A RMS                                         | 4.5 A RMS         | 8.5 A RMS            | A longer interval modestly lowers the minimum                             |
| Sampling frequency                  | 3.3 kHz                                           | 3.3 kHz           | 3.3 kHz              | Not a guarantee of 1-second LoRaWAN reporting                             |
| Working frequency                   | 50–60 Hz                                          | 50–60 Hz          | 50–60 Hz             | Not a DC or wide-band power-quality analyser                              |
| Accuracy                            | ±1%                                               | ±1%               | ±1%                  | Confirm the manual's measurement basis and compare on site                |
| Resolution                          | 1 mA                                              | 1 mA              | 1 mA                 | Resolution is finer than accuracy                                         |
| CT clamp wire hole                  | Ø24.2 mm                                          | Ø36.5 mm          | Ø51 mm               | Measure the cable's outside diameter including insulation                 |
| CT clamp dimensions                 | 56.5 × 36.5 × 68.5 mm                             | 68 × 86 × 41.8 mm | 97.1 × 119 × 59.5 mm | Check panel depth and phase-to-phase spacing, not just the window         |
| CT clamp weight (approx.)           | 250 g                                             | 276.75 g          | 855.55 g             | Support the cable and clamp; CT310 is substantially heavier               |
| Transceiver dimensions / weight     | 38 × 34.5 × 16 mm / 13.05 g                       | Same              | Same                 | Cable-tie mounting                                                        |
| Insulation voltage                  | 3 kV RMS (1 mA/1 min)                             | Same              | Same                 | Device rating only; follow site electrical rules                          |
| Operating temperature               | Transceiver −20 to +70 °C; CT clamp −40 to +55 °C | Same              | Same                 | The clamp's limit can be the limiting factor near a hot busbar            |
| Storage temperature                 | Transceiver −25 to +80 °C; clamp −40 to +55 °C    | Same              | Same                 | Do not leave clamps in a hot vehicle or plant room                        |
| Ingress protection                  | IP30                                              | IP30              | IP30                 | Indoor, dry enclosure only                                                |
| Radio                               | Class A LoRaWAN, OTAA/ABP                         | Same              | Same                 | SMA female, 50 Ω external antenna                                         |
| Tx power                            | 16 dBm @868, 20 dBm @915, 19 dBm @470             | Same              | Same                 | Note the 20 dBm at 915 differs from CT10x's 22 dBm                        |
| Sensitivity                         | −137 dBm                                          | Same              | Same                 | Link budget must be verified in the installed panel                       |
| Optional NTC                        | 1 × NTC, −20 to +100 °C, ±1%                      | Same              | Same                 | One cable-temperature point, not three-phase temperature                  |
| Approvals                           | CE, FCC, UL508                                    | Same              | Same                 | No ATEX/IECEx statement is present                                        |

The physical dimensions are easy to underestimate. CT310's clamp is nearly 100 × 120 × 60 mm and weighs about 856 g, so three of them plus heavy phase cables need real panel depth, bending radius and support. CT303's Ø24.2 mm window is much smaller than CT305's Ø36.5 mm or CT310's Ø51 mm. Measure the actual cable insulation outside diameter and the available clearance around the terminal, not only the copper cross-section.

### Power from phase A and the three-phase wiring rule

The datasheet footnote says that when powered by the testing conductor, CT3xx **can only be powered by the phase A wire**. The installation chapter repeats that at least the phase A CT must be connected to the phase A wire, otherwise the device will be powered off. This is a more specific requirement than on a single-phase CT10x: the transceiver harvests energy from the defined phase A path.

The guide also says that the CTs can be connected to the transceiver connectors "without any specific order matching requirement". Those two statements must be read together carefully. The safest commissioning approach is to follow the printed harness identifiers and the guide's diagrams, keep a written phase-to-clamp/connector map, and verify which payload channel follows which physical phase with a safe known-load test. Do not assume that any permutation is harmless merely because the connectors fit. If the mapping is unclear for the exact hardware revision, ask Milesight to confirm the phase A lead and channel mapping before energising the panel.

Fit each clamp around one insulated phase conductor, never around phase and neutral together. Close each clip until a slight click confirms the latch is fully engaged. Put the transceiver where its cable-tie mounting holes can carry its weight, with the CT leads dressed away from live terminals and sharp edges. Do not pull the CT lead by the connector.

The radio antenna is an external **SMA female, 50 Ω** part. Screw the supplied antenna on by hand, orient it vertically and keep it away from sheet-metal doors, busbars, cable trays and inverters. The optional magnetic antenna can help in a difficult cabinet, but the antenna connector must always be populated. The transceiver is IP30: mount it in a dry instrument compartment, not exposed to condensation or cleaning water.

The optional USB-C NTC is a single temperature sensor for one conductor or terminal area. Pass the sensor around the tested wire, position the sensing end close to the wire connector as instructed, tighten the buckle and route the 1 m lead with strain relief. The NTC reading is not a three-phase temperature map; if all three terminations need thermal monitoring, the CT3xx alone does not provide three independent temperature channels.

### Power-on, LED states and USB Type-C configuration

Configure the CT3xx locally with **Milesight ToolBox over USB Type-C**. NFC and Bluetooth are not documented for this family. Connect the device to a 5 V USB supply or computer port, choose the ToolBox **General** type and log in with the default password `123456`; change it immediately.

The LED table matches the CT10x pattern: green every 2 s for normal work, green every 13 s for a low-voltage mode indication, fast red for alarm or measuring-range/temperature alarm, and a quick RST press for reboot with a single green blink. The user-guide revision history again says the low-power operating mode was removed in V2.0 while the LED table and settings note still describe low-voltage behaviour. Confirm the installed firmware revision before treating an LED state as a firmware-independent diagnosis.

The CT3xx guide recommends changing the password on first configuration, saving a configuration template after a known-good setup and consulting Milesight technical support before upgrading firmware. A template is valid only for exactly the same model. Do not write a CT303 template into a CT310 or treat a single-phase CT10x template as interchangeable.

### LoRaWAN identity, AppKey and payload framing

CT3xx supports LoRaWAN 1.0.2 and 1.0.3, OTAA or ABP, fixed Class A and default FPort **85**. The shared AppEUI is `24E124C0002A0001`. The guide states the default OTAA AppKey is `Device EUI + Device EUI` on units produced since Q4 2025—example `24e124123456789024e1241234567890`—and the earlier default is `5572404C696E6B4C6F52613230313823`. ABP defaults use that legacy string for NwkSKey and AppSKey and the 5th–12th serial digits as DevAddr. Replace default ABP keys for any production use.

The basic-information packet uses `ff 16` with 8 bytes / 16 digits for the serial number, plus power-on, protocol, hardware, software and device-type fields. The periodic packet uses a different channel for each phase:

| Measurement                    | Channel/type      | Bytes | Scaling                                                     |
| ------------------------------ | ----------------- | ----- | ----------------------------------------------------------- |
| Phase A total current (charge) | `03 97`           | 4     | UINT32 ÷ 100, Ah                                            |
| Phase B total current          | `05 97`           | 4     | UINT32 ÷ 100, Ah                                            |
| Phase C total current          | `07 97`           | 4     | UINT32 ÷ 100, Ah                                            |
| Phase A RMS current            | `04 99`           | 2     | UINT16 ÷ 10, A; `FFFF` = collection failure                 |
| Phase B RMS current            | `06 99`           | 2     | UINT16 ÷ 10, A; `FFFF` = collection failure                 |
| Phase C RMS current            | `08 99`           | 2     | UINT16 ÷ 10, A; `FFFF` = collection failure                 |
| Phase A total energy           | `10 99`           | 4     | UINT32 ÷ 100, kWh                                           |
| Phase B total energy           | `11 99`           | 4     | UINT32 ÷ 100, kWh                                           |
| Phase C total energy           | `12 99`           | 4     | UINT32 ÷ 100, kWh                                           |
| Temperature                    | `09 67`           | 2     | INT16 ÷ 10 °C; `FFFD` over-range, `FFFF` collection failure |
| Phase A alarm                  | `84 99`           | 7     | Max/min/latest current and status                           |
| Phase B alarm                  | `86 99`           | 7     | Same layout, phase B                                        |
| Phase C alarm                  | `88 99`           | 7     | Same layout, phase C                                        |
| Temperature alarm              | `89 67`           | 4     | Temperature plus alarm status                               |
| Low-voltage alarm              | `13 73` per table | 1     | `01`; worked example shows `13 75 01`                       |

All values are little-endian. The total-current fields are accumulated **charge**, not instantaneous current. The instantaneous values use `UINT16 ÷ 10`, not the CT10x's `÷100`. This one difference is a common cause of readings ten times too high or low.

### Worked payload decodes

**Official periodic example:** `03 97 10 27 00 00 04 99 b8 0b 05 97 10 27 00 00 06 99 b8 0b 07 97 10 27 00 00 08 99 b8 0b 09 67 34 01`.

* `04 99 b8 0b`: `0x0bb8` = 3000, ÷10 = **300 A** on phase A.
* `06 99 b8 0b`: **300 A** on phase B.
* `08 99 b8 0b`: **300 A** on phase C.
* `09 67 34 01`: `0x0134` = 308, ÷10 = **30.8 °C**.
* `05 97 10 27 00 00`: `0x2710` = 10000, ÷100 = **100.00 Ah** on phase B.
* `07 97 10 27 00 00`: **100.00 Ah** on phase C.

The same frame text prints `03 97 10 27 00 00`, but one table line decodes a different byte string, `73 02 00 00`, as 6.27 Ah. In the printed example, `10 27 00 00` is the same 100.00 Ah payload later decoded for phases B and C. The arithmetic for `73 02 00 00` is `0x273` = 627 → 6.27 Ah, but that byte string is not the one in the first assembled line. Do not treat the example as a substitute for the actual device frame; capture the raw hex, parse it positionally and verify against the current decoder.

**Phase A threshold-alarm example:** `84 99 b8 0b d0 07 c4 09 01`.

* Max: `b8 0b` = 3000 ÷10 = **300 A**.
* Min: `d0 07` = 2000 ÷10 = **200 A**.
* Latest: `c4 09` = 2500 ÷10 = **250 A**.
* Status `01` = threshold alarm.

An alarm frame carries maxima and minima since the previous report, not only the current value. Decode each phase alarm separately and preserve the phase label. If the site has not established which physical conductor feeds each channel, a phase A/B/C alarm can be attributed to the wrong cable.

**Threshold-setting example:** enable phase A current threshold alarm with a 60 A maximum threshold:

`ff 06 0a 00 00 3c 00 00 00 00 00`.

Byte 1 `0a` = `00001010`: low bits select over/maximum threshold, function bits select phase A current. Minimum `00 00` = 0; maximum `3c 00` = 60 A; bytes 6–9 are `00000000`. The CT3xx guide then separates alarm reporting times (`fff2 0a00` = 10 reports) and reporting interval (`ff 02`) from the threshold command. This differs from the CT10x example, where times and interval are embedded in `ff 06`. Confirm the exact model/firmware encoding before constructing a remote threshold change.

### Thresholds, alarms and downlink commands

All downlinks use FPort 85 and the little-endian channel/type/parameter format.

| Command                  | Function                          | Example / caution                                                                                            |
| ------------------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `ff 10 ff`               | Reboot                            | Safest first test; verify next uplink                                                                        |
| `ff 27 01`               | Clear phase A accumulated current | `01` selects phase A; `02` phase B, `03` phase C                                                             |
| `ff 27 02`               | Clear phase B accumulated current | Phase selector required on CT3xx                                                                             |
| `ff 27 03`               | Clear phase C accumulated current | Phase selector required on CT3xx                                                                             |
| `ff 28 ff`               | Query periodic report             | Reply follows at a receive opportunity                                                                       |
| `ff 8e` + UINT16 minutes | Reporting interval                | Guide's 20-minute example is `ff 8e 00 14 00`                                                                |
| `ff d0 00` / `ff d0 01`  | Cumulative data type              | `00` = kiloampere-hour, `01` = energy consumption                                                            |
| `ff ce` + UINT16/100 V   | Line voltage                      | Range 0–600 V; follow the little-endian byte order of the current PDF                                        |
| `ff cf` + UINT8/100 PF   | Power factor                      | Range 0–1                                                                                                    |
| `ff 06` + 9 bytes        | Threshold alarm                   | Byte 1 combines threshold direction and phase/current/temperature selection; bytes 6–9 zero in CT3xx example |
| `ff 02` + UINT16 minutes | Alarm reporting interval          | Range 1–1440 minutes                                                                                         |
| `ff f2` + UINT16         | Alarm reporting times             | Range 1–1000; e.g. `ff f2 0a 00` = 10                                                                        |

The threshold byte's low bits define the direction (`001` below, `010` over, `011` within, `100` below or over) and the next bits select phase A/B/C current or temperature. The CT3xx example leaves bytes 6–9 zero and uses the separate reporting-time commands. Read the full table for the exact current firmware before encoding a production downlink; a one-bit error could configure the temperature channel instead of a phase current.

Configure cumulative voltage and power factor for each phase before relying on kWh. The guide's relationship is `Energy Consumption = Kiloampere Hour × Voltage × Power Factor`. If the site supplies a balanced three-phase voltage, record whether the meter/engineering convention uses phase-neutral or phase-phase voltage and whether the same factor is intended for all phases. The CT measures current on each phase; it does not independently measure voltage, true power factor or frequency drift.

### Reporting schedule, history and installation acceptance

Set the reporting interval to 1–1440 minutes, default 10 minutes. The device reports at the configured interval; the "sampling rate up to 1 s" claim is about internal monitoring and alarm response, not a LoRaWAN uplink once per second. For an overload investigation, a shorter interval can help, but it increases airtime and raises the minimum current for induced power. For a long-term energy baseline, a 10–15 minute interval is often easier to maintain and compare.

No local history storage is documented for CT3xx. If the network path is unreliable, configure a store-and-forward gateway or network-server queue, and test the behavior with the gateway offline. Do not invent a history query. Also note that the transceiver has no documented user-accessible battery; its power comes from the phase A conductor or USB-C. A phase-A power loss can silence all three phase measurements even if phases B and C remain energised.

### Site acceptance checks

1. **Model and band:** CT303/CT305/CT310, band, DevEUI, serial, hardware/firmware and CT rating all match the order and label.
2. **Three clamps:** all three CTs fitted to one phase conductor each, latch clicked, phase labels and connector map recorded, and no phase-neutral pair inside a clamp.
3. **Phase A supply:** phase A CT on the phase A wire as required; confirm transceiver power and LED normal state before relying on readings.
4. **Mechanical fit:** wire hole, clamp mass, panel depth, cable bend radius, transceiver mounting and antenna clearance checked, especially for CT310.
5. **Electrical measurement:** independent clamp-meter reading compared with each decoded phase current where the site permit allows; units and scaling checked as 300 A, not 30 A or 3000 A.
6. **Cumulative configuration:** Ah/kWh type, voltage, power factor and phase basis recorded; derived energy compared against an independent meter over a known interval.
7. **Radio:** OTAA join accepted, FPort 85, antenna fitted, RSSI/SNR and frame loss adequate; no open SMA port.
8. **Alarm path:** safe threshold or NTC test, correct phase-channel mapping, alarm/dismiss statuses routed separately and operator escalation confirmed.
9. **Downlink/reboot:** queue `ff 10 ff`, confirm device returns, test one harmless setting readback and one phase-clear command only on a test register.
10. **Evidence:** final settings export, photos of all three clamps and phase labels, clamp-meter baseline, installer sign-off and date.

### Troubleshooting

| Symptom                                        | Likely cause                                                                                    | Check                                                                                               |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| No power or LED after connection               | Phase A CT not on phase A wire, current below minimum, open USB supply or faulty connector      | Check phase A mapping, conductor current, latch and 5 V USB-C supply                                |
| Joins but one phase reads zero or `FFFF`       | That CT not around a conductor, latch open, CT lead/connector fault or collection failure       | Inspect the clamp and lead; verify channel mapping with a safe known load                           |
| All three currents read ten times wrong        | CT10x ÷100 decoder applied to CT3xx ÷10 `04/06/08 99` values                                    | Correct decoder scaling and field mapping                                                           |
| Phase A/B/C labels disagree with panel         | Connector order assumed rather than verified; guide's "no specific order" wording misunderstood | Record harness identifiers and verify each channel against a known load; ask Milesight if uncertain |
| Energy does not match meter                    | Voltage/power factor default 1, wrong phase voltage basis, PF estimate or CT orientation        | Document inputs, use actual line voltage and PF and compare over a long interval                    |
| `03 97` value does not match displayed example | Printed example/text mismatch around `10 27 00 00` vs `73 02 00 00`                             | Trust actual captured frame and parse by offset; log the official conflict                          |
| Alarms name the wrong phase                    | Channel map error or alarm channel/type table copied from another family                        | Use `84/86/88 99`, verify physical phase and preserve raw frame                                     |
| Unit stops when one phase is switched off      | Phase A supply lost even though phases B/C remain live                                          | Move the supply CT according to the official phase-A requirement or fit 5 V USB power               |
| No downlink response                           | Class A window missed, FPort mismatch, command length wrong                                     | Queue before uplink, confirm FPort 85 and read back after the next frame                            |
| Temperature sensor reads nothing               | NTC not fitted, connector not seated or guide example `13 75`/`13 73` mismatch                  | Inspect NTC, use `09 67` for temperature and verify the low-voltage frame on a real unit            |
| No local history after outage                  | No history feature documented                                                                   | Use server/gateway buffering and test with the gateway disconnected                                 |

### Frequently asked questions

**Does CT3xx measure all three phases with one clamp?** No. It uses three CT clamps, one per phase. Each clamp has its own channel and phase label.

**Which phase powers the transceiver?** The official guide says the phase A CT must be connected to the phase A wire when powered from the monitored conductor; otherwise the device will be powered off. A 5 V USB-C supply can also power it.

**Why is the current scaling different from CT10x?** CT3xx uses `04/06/08 99` with UINT16 ÷10 for amps, while CT10x uses `04 98` with UINT16 ÷100. Use the exact model table and keep separate decoders.

**Are the CT connectors order-sensitive?** The guide says CTs can be connected to transceiver connectors without specific order-matching, but also requires phase A on the phase A wire for power. Because the two statements can confuse an installer, record the physical-to-channel map and verify each phase with a safe known-load test; ask Milesight for the exact hardware revision's mapping.

**Can CT3xx provide per-phase kWh?** It provides per-phase accumulated charge (`03/05/07 97`) and per-phase energy registers (`10/11/12 99`) when cumulative type, voltage and power factor are configured. It does not measure voltage or PF itself.

**What is the largest cable CT310 accepts?** The datasheet gives a Ø51 mm wire hole and a clamp of about 97 × 119 × 60 mm. Confirm actual cable diameter and panel clearance before ordering.

**Can I use three CT10x units instead?** Yes, as three single-phase measurements, but they occupy three LoRaWAN devices and provide no phase A power arrangement for the group. CT3xx is the three-clamp family; compare wiring, panel space, gateway capacity and the phase-level payload you need.

**Does CT3xx store history?** No local history feature is documented. Use gateway/network-server buffering.

**Is it outdoor or hazardous-area rated?** No. IP30 and indoor use only; CE/FCC/UL508 are listed, with no ATEX/IECEx statement.

![CT3xx accumulated ampere hour at one-second interval](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part3/efficient-energy-tracking-one-second-interval.png)

_Accumulated ampere-hours are tracked per phase at a one-second interval and reported on the configured schedule. Image: Milesight._ ![CT3xx current threshold alert diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part3/current-threshold-alert.png)

_A phase current threshold alert compares each phase against its configured maximum and minimum band. Image: Milesight._ ![CT3xx over-current alert diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part3/over-current-alert.png)

_An over-current event is raised when a phase current exceeds the configured threshold, alongside the measured value. Image: Milesight._ ![CT3xx low-voltage alert diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part3/low-voltage-alert.png)

_A falling current curve crossing the minimum threshold: the low-voltage alert is configurable and separate from the over-current band. Image: Milesight._ ![CT3xx transceiver mounting and antenna clearance](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part3/multiple-antenna-types.png)

_The transceiver is shown fitted on a metal panel, with an inset magnifying the unit: keep the antenna clear of surrounding metal. Image: Milesight._ ![CT3xx phase-level ampere hour tracking](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part5/phase-level-current-ampere-hour-tracking.png)

_Phase-level ampere-hour tracking: switchboard-style analog panel meters illustrate the metering context for the three-clamp CT3xx. Image: Milesight._ ![CT3xx non-intrusive installation in a distribution box](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct3xx/new/part5/non-intrusive-current-sensor-installation-electrical-distribution-boxes.png)

_Non-intrusive installation: the clamps close around existing phase conductors in a distribution box without breaking the circuit. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                          |
| --------------------------- | ----------------------------------------------------------------------------- |
| CT3xx product page          | https://www.milesight.com/iot/product/lorawan-sensor/ct3xx                    |
| CT3xx datasheet             | https://resource.milesight.com/milesight/iot/document/ct3xx-datasheet-en.pdf  |
| CT3xx user guide            | https://resource.milesight.com/milesight/iot/document/ct3xx-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                               |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                      |
| Milesight support portal    | https://support.milesight-iot.com                                             |

**Documented conflicts and gaps.**

1. **Phase A power versus connector order.** The guide says any CT can be connected to any transceiver connector without order matching, yet also says the phase A CT must be on the phase A wire or the device powers off. Verify the exact mapping on the hardware and with Milesight before energising a production panel.
2. **Periodic example bytes.** The assembled example starts `03 97 10 27 00 00`, while one explanatory line decodes `73 02 00 00` as 6.27 Ah; the same `10 27 00 00` is decoded as 100 Ah for phases B/C. Trust the actual captured frame, not the narrative arithmetic.
3. **Low-voltage channel/type.** The alarm table says `13 73`; the worked example says `13 75 01`. Capture and verify.
4. **Threshold command layout.** The CT3xx example uses bytes 6–9 zero and separate `ff 02`/`ff f2`; do not reuse the CT10x example where times/interval are embedded in `ff 06`.
5. **Low-power mode wording.** The revision history says the low-power operating mode was removed, while LED/settings text still describes a low-voltage state. Treat as firmware-dependent.
6. **No local history.** No history storage or `20 ce` query is documented. Do not infer from another Milesight model.
7. **No hazardous-area approval listed.** CE, FCC and UL508 are shown; no ATEX/IECEx approval is stated.

### LoRaWAN identity, keys and network-server profile

CT3xx is a **Class A LoRaWAN application endpoint** on **FPort 85**. The radio sleeps between uplinks; a downlink is delivered only in a receive window that follows an uplink. That single fact changes how a remote configuration change should be scheduled: queue it before a periodic battery/current report or press the button, then read the result back. Do not treat a command as applied simply because the network server accepted it into a downlink queue.

| Setting                | Documented value                                                              | What to verify                                                                                                                          |
| ---------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN version        | 1.0.2 and 1.0.3                                                               | Match the installed firmware and network-server profile; do not mix regional assumptions inside one gateway                             |
| Activation             | OTAA preferred; ABP supported                                                 | OTAA gives a unique key and replay protection. ABP is a controlled migration tool, not the recommended new-site default                 |
| JoinEUI / AppEUI       | `24E124C0002A0001`                                                            | Shared by the family; it is not the DevEUI                                                                                              |
| Application port       | `85` by default                                                               | Keep uplinks and downlinks on the same configured port; record any deliberate change                                                    |
| AppKey rule            | DevEUI + DevEUI on units produced since Q4 2025                               | Example: `24e1241234567890` twice. Earlier units used `5572404C696E6B4C6F52613230313823`; confirm the exact hardware revision           |
| ABP defaults           | NwkSKey and AppSKey use the legacy AppKey string                              | The default DevAddr is the 5th–12th digits of the serial number. Replace default session keys before production use                     |
| Regional variants      | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4, as ordered | The radio band is a factory variant, not a software afterthought. Check the product label and gateway plan                              |
| Maximum transmit power | 16 dBm @868 MHz, 20 dBm @915 MHz, 19 dBm @470 MHz                             | Regional duty-cycle and dwell-time limits still apply; an antenna or placement fault is not repaired by raising power                   |
| Receiver sensitivity   | −137 dBm at 300 bps                                                           | Use as a link-budget input, then confirm RSSI/SNR and frame error rate on site                                                          |
| Antenna                | Internal antenna for WS101/WS156; external SMA for CT10x/CT3xx                | Never operate a CT transmitter with its SMA port open; fit the supplied stubby or approved magnetic antenna and leave a strain-free run |

**Channel selection matters.** On CN470, US915 and AU915, a Milesight gateway normally uses the eight-channel block indexed **8–15**. Enable the gateway's actual channel plan on the network server instead of publishing random channels. If the gateway log shows a join request but the server does not answer, inspect JoinEUI, AppKey, band, channel mask and replay counters. If there is no join request at the gateway, start with power, antenna connection, antenna orientation and coverage.

**Store identity before joining.** Photograph the label and transcribe DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band into the asset record. A batch spreadsheet is useful, but the secret-bearing columns must be restricted and the join keys must not be shared in chat or committed to source control. Change the default ToolBox password from `123456` to a unique value and record that change in the site's secret store.

### Electrical installation, power and measurement boundaries

CT3xx is an **indoor, non-invasive CT clamp assembly** intended for a single insulated phase conductor unless a three-phase CT3xx kit is being installed. The clamp is not a substitute for a certified energy meter, a protective relay, a disconnect device or an arc-flash boundary. Installation and maintenance must be completed by a qualified electrical worker under the site's energised-work permit, risk assessment, PPE, insulated-tool and local electrical-code rules. If the site procedure does not permit work on an energised conductor, de-energise and prove dead before fitting the clamp; the product's non-invasive design does not override that procedure.

**Phase A is the power source.** The datasheet states that the CT3xx can only be powered from the phase A wire, and the installation chapter requires at least the phase A CT to be on the phase A conductor, otherwise the device will be powered off. The guide separately says that the CT leads can be connected to the transceiver connectors without a specific order-matching requirement. Read both statements together: identify the phase A clamp from the printed harness marking, keep a written clamp-to-connector-to-phase map, and confirm which payload channel follows which physical phase with a safe known-load test before energising the panel for real. Do not assume a random permutation is harmless just because the connector fits.

The transceiver is rated **IP30**, so keep it indoors in a dry cabinet, distribution room or equipment enclosure that does not expose it to water, condensation or dust ingress. The CT clamp orientation arrow, if printed, and the closed-latch click must be checked before recording a baseline. Put only one phase conductor through each CT window; do not pass phase and neutral together, and do not force a cable that exceeds the stated wire-hole diameter. Support the transceiver with its cable-tie holes or integrated mounting feature so that the weight of the CT lead and antenna does not pull on a terminal or connector.

**Sampling rate is not reporting rate.** The 3.3 kHz sampling figure describes how each CT waveform is reduced to an RMS current; it is not a one-second LoRaWAN logger. Uplinks follow the configured reporting interval (`ff 8e`, 1–1440 minutes), and a 1-minute interval raises the minimum reporting current to CT303 3 A, CT305 5 A and CT310 10 A (2.5 A, 4.5 A and 8.5 A at 10 minutes). Below that, use 5 V USB power or choose a smaller CT range, and record the supply arrangement in the asset register.

Use the USB Type-C port for **5 V power** when the conductor current is below the published minimum reporting current. Confirm the supply is a clean regulated 5 V source and that the cable cannot be confused with the optional USB-C NTC sensor. When an NTC sensor is fitted, route the 1 m lead clear of sharp edges and hot terminals, strap its sensing end close to the conductor termination as instructed, and protect the cable from being used as a pull cord. NTC range is −20 to +100 °C with ±1% stated accuracy; the reading is wire temperature, not a substitute for a certified thermal-inspection programme.

The clamp's electrical insulation rating is a device specification, not permission to exceed the conductor voltage, current, frequency or pollution-degree limits of the enclosure. Check the label, the CT primary rating, the wire diameter and the conductor's actual RMS load. The induced-current supply is taken from the monitored phase; it does not make the primary circuit de-energised or touch-safe. Use a calibrated clamp meter or revenue-meter reference to check steady-state current after installation, while clearly separating that independent reading from the device's own decoded output.

### Commissioning a wired CT without guesswork

1. **Plan the electrical job first.** Confirm phase labelling, panel drawings, isolation/permit requirements, CT primary rating, wire diameter, available space, antenna position and USB-C accessibility. Decide whether the CT must be detached from the transceiver and whether a 1 m extension cable is required.
2. **Record the identity before fitting.** Photograph the product label and record DevEUI, serial number, model, hardware and firmware revision, frequency band and ToolBox password policy. Do not alter the CT wiring while the network server or decoder is unknown.
3. **Configure on the bench over USB Type-C.** Use Milesight ToolBox with the device type selected as General, connect at 5 V, read first, change the password, and write the LoRaWAN, reporting interval, cumulative-data, voltage, power-factor and threshold settings as one controlled block. Save a template named with model, band, date and firmware.
4. **Decide the cumulative quantity.** Kiloampere-hours report accumulated charge; energy consumption is calculated as `Ah × voltage × power factor`. If the site expects kWh, enter the actual line voltage and load power factor, or publish the default-1 calculation as an explicitly labelled estimate. Do not compare default kWh with a revenue meter without checking those inputs.
5. **Set the reporting cadence against the minimum current.** A 1-minute interval has a higher minimum reporting current than a 10-minute interval. If the load is lower, connect USB power or choose a larger CT. Log the selected interval and the expected uplink cadence before leaving the bench.
6. **Fit the CT and antenna, then verify induced power.** Close the latch fully, route the antenna clear of metal, and confirm the LED reaches the normal state after the conductor is energised. Fast red blinking indicates alarm/over-range and needs a reading; the low-voltage LED state means the harness or USB supply needs investigation.
7. **Join through a known-good gateway with the frame log open.** Compare the first basic-information packet with the label, confirm FPort 85, FCnt, RSSI/SNR, serial number, model-specific fields and the first periodic frame. Trigger a safe electrical test only where the site permit allows it; do not create a deliberate over-current event on a live system.
8. **Exercise the recovery and configuration paths.** Queue a harmless reboot (`ff 10 ff`), a query-periodic-report command and one readback after the next uplink. Check that the network server recognises the reboot, the report interval readback matches the intended value and alarms are routed to a separate stream.
9. **Hand over evidence.** Photograph the CT window, latch, phase label, transceiver mounting, antenna, NTC and USB cable dressing. Record the final settings and the independent clamp-meter baseline. Re-check the panel schedule and remove temporary test tags.

The most common mistake is to commission the radio before the electrical measurement is understood. A device that joins perfectly can still report a small fraction of the real current, the wrong cumulative unit or an alarm state caused by a latch that was not fully closed. Treat electrical acceptance and radio acceptance as two separate sign-offs.

### Decoder checklist specific to current, energy and alarm records

A current-transformer decoder must preserve semantics as well as numbers. Read the exact model table and keep the raw frame; the same channel/type number is not a global standard.

* **Use model-specific scaling.** CT10x reports RMS current on `04 98` as UINT16 ÷ 100 A and total current on `03 97` as UINT32 ÷ 100 Ah. CT3xx reports phase current on `04/06/08 99` as UINT16 ÷ 10 A, with total charge on `03/05/07 97`. A decoder copied between families will be wrong by a factor of ten or by a channel mismatch.
* **Keep phase labels explicit.** On CT3xx, `03 97`, `04 99`, `10 99` are phase A; `05 97`, `06 99`, `11 99` are phase B; `07 97`, `08 99`, `12 99` are phase C. Never sum channels until you have confirmed which CT was physically placed on which phase.
* **Reject sentinel values.** `FFFF` and `FFFFFFFF` can mean collection failure or saturation behaviour depending on the field; follow the guide. `FFFD` in temperature means over-range, not −0.3 °C. Publish null plus a reason and retain the raw hexadecimal bytes.
* **Separate totalised charge from instantaneous current.** `03 97` is accumulated ampere-hours, not amps. Energy `10 99` is kWh only when voltage and power factor are configured. Do not name a dashboard field `energy` before those inputs are verified.
* **Decode alarms as events.** A 7-byte current alarm carries maximum, minimum, latest current and a status byte; a status of `01`, `02`, `04`, `08`, `05` or `0a` means different things. Do not fold an alarm frame into the periodic series as if it were another sample.
* **Assert lengths.** Basic information, periodic data, threshold alarms, temperature alarms and low-voltage alarms have different lengths. Reject a truncated frame rather than guessing the last field.
* **Record firmware and guide revision.** The CT10x worked example itself prints `84 99` where the alarm table says `84 98`; a production decoder must resolve that discrepancy against the actual firmware and frame before mapping the value. Keep a regression vector for each field and document the resolution.
* **Never invent local history.** No `20 ce` storage section is documented for CT10x or CT3xx. If outage backfill is required, use gateway/network-server buffering, a store-and-forward gateway or an external data logger. Do not query `ff 68` merely because a different Milesight sensor supports it.
* **Preserve time semantics.** The device uplinks carry no documented per-sample Unix timestamp in these frames. Tag the server receive time, UTC offset, gateway and network metadata, and do not claim that a received time is a device timestamp.
* **Check rounding at the boundaries.** Displays should show at least one decimal for amps and two decimals for Ah/kWh where useful, while retaining the raw integer. A 1 mA resolution does not imply ±0.001 A accuracy.

### Power, firmware, lifecycle and records

CT10x and CT3xx are **self-powered from the monitored conductor** or from **5 V USB Type-C**. There is no replaceable battery and no published battery-life estimate. The practical power budget therefore starts with minimum current: CT101 needs 1.5 A at a 1-minute report interval and 1.4 A at 10 minutes; CT103 needs 3 A / 2.8 A; CT105 needs 5 A / 4.7 A. CT303 needs 3 A / 2.5 A; CT305 5 A / 4.5 A; CT310 10 A / 8.5 A. If the load can fall below those figures, use USB power or a smaller CT range and record the supply arrangement.

The revision history says the low-power operating mode was removed in V2.0, while the LED table and settings notes still describe a low-voltage mode. Treat this as firmware/revision-dependent: do not use LED colour alone to diagnose a revenue-metering problem. If the LED indicates low voltage, inspect the primary conductor current, latch closure, phase-A supply on CT3xx, USB cable and PSU before changing alarm thresholds.

Upgrade locally with ToolBox over USB Type-C where the guide provides the procedure, and by FUOTA when the deployed firmware and network server support it. Do not interrupt an upgrade, confirm power stability first and repeat the payload regression after the upgrade. Keep the installed firmware revision, guide revision, decoder commit and configuration template in the asset record. At decommissioning, remove the device and its keys from the network server, export the final configuration, erase site secrets and retain the inventory/evidence required by the site's retention policy.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [CT10x](milesight-ct10x-smart-current-transformer.md) · [WS156](milesight-ws156-ws136-smart-scene-panel.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
