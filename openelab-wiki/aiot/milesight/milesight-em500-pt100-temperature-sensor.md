---
description: >-
  Milesight EM500-PT100 industrial PT100 temperature sensor guide covering probe
  variants, three-wire wiring, payload decoding, downlinks and commissioning.
keywords:
  - Milesight EM500-PT100
  - EM500-PT100
  - PT100 LoRaWAN sensor
  - industrial temperature sensor
  - three-wire PT100
  - EM500-PT100 payload
  - EM500-PT100 decoder
  - EM500-PT100 datasheet
  - EM500-PT100 user guide
  - T050 T200 T500 T800
  - probe temperature monitoring
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - industrial temperature monitoring
  - PT100 transmitter
---

# Milesight EM500-PT100 Industrial PT100 Temperature Sensor: Probes, Wiring, Payload and Commissioning

{% hint style="info" %}
**The Milesight EM500-PT100 is a LoRaWAN temperature transmitter for a three-wire PT100 probe. Four standard probe variants cover −200 to +50 °C, −50 to +200 °C, −50 to +500 °C and −50 to +800 °C, while custom ranges up to 800 °C are possible. The transceiver is IP67 and runs for about ten years from one ER34615 cell at a 10-minute interval and 25 °C. Design success depends on selecting the correct probe class, cable and ingress protection, landing the three wires on the right terminals, and keeping the probe's IP rating separate from the IP67 transceiver.**
{% endhint %}

### What the EM500-PT100 is — and what it is not

The **Milesight EM500-PT100** is not a self-contained temperature probe. It is an **EM500 LoRaWAN transceiver plus a cabled three-wire PT100 resistance thermometer**. The transceiver reads the platinum resistance, converts it to a temperature, optionally calibrates and thresholds it, and transmits the result on FPort 85. It can also store and retransmit records and act as a Milesight D2D controller.

The family is intended for industrial machines, ovens, pipes, boilers, chimneys, laboratories and other locations where a stainless-steel probe can be placed in contact with the process while the radio transceiver stays outside the hot or wet zone. That separation is useful, but it creates two independent rating decisions: the **transceiver is IP67** with an operating range of −30 to +70 °C, while the **probe and its cable** have the smaller range and, on three of the four standard probes, a much lower ingress rating.

**What it is not.**

* **Not a wireless probe.** A cable connects the PT100 probe to the transceiver's internal terminal block. The transceiver must be mounted where its enclosure, antenna and battery are serviceable.
* **Not a Type K thermocouple transmitter.** The input is a three-wire PT100 resistance sensor. Do not connect a thermocouple, a two-wire sensor or a powered 4–20 mA transmitter and expect it to work.
* **Not a high-temperature radio.** Even with the T800 probe, the transceiver itself is limited to −30 to +70 °C. Keep the enclosure and cable transition outside the hot zone.
* **Not IP67 at every probe variant.** T200 is listed at IP67; T050, T500 and T800 are listed at **IP30**. A hot oven or fibre-glass-cabled installation must not be sold as washdown- or submersion-rated without written confirmation.
* **Not a laboratory reference thermometer.** The ordering table gives class and **typical** accuracy that changes across the temperature span. It is not a calibrated reference instrument, and Milesight states that it is not intended to be used as a reference sensor.
* **Not a data logger with unlimited retrieval.** It stores up to 1,000 entries and answers time-point or time-range queries, with a documented 300-record per-range response limit.

### Order codes, probe selection and box contents

The EM500-PT100 is ordered as a transceiver plus a probe part number. The model on the carton and the order code on the probe label both matter.

| Probe code | Range          | Class | Documented typical accuracy                                                | Probe and cable                                                         | Probe ingress |
| ---------- | -------------- | ----- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------- |
| T050       | −200 to +50 °C | B     | ±0.5 °C (−40 to +40 °C); ±1 °C (−140 to +50 °C); ±1.5 °C (−200 to −140 °C) | 304 stainless steel, Φ4 × 30 mm; Teflon cable rated −200 to +290 °C     | IP30          |
| T200       | −50 to +200 °C | A     | ±0.6 °C (−50 to +200 °C)                                                   | 304 stainless steel, Φ4 × 30 mm; Teflon cable rated −200 to +290 °C     | IP67          |
| T500       | −50 to +500 °C | A     | ±0.5 °C (−50 to +170 °C); ±1.2 °C (+170 to +500 °C)                        | 304 stainless steel, Φ4 × 30 mm; fibre-glass cable rated −50 to +500 °C | IP30          |
| T800       | −50 to +800 °C | A     | ±0.5 °C (−50 to +170 °C); ±1 °C (+170 to +420 °C); ±2 °C (+420 to +800 °C) | 316 stainless steel, Φ5 × 50 mm; fibre-glass cable rated −50 to +800 °C | IP30          |

Custom probe ranges are offered from −200 to +800 °C, and the standard cable length is 1.5 m with custom lengths available. Those are order-code options, not settings that can be changed in ToolBox. Confirm the exact probe PN, cable length, sheath material and process compatibility on the quotation.

| Item                    | Documented detail                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                   | EM500-PT100 (LoRaWAN)                                                                                                                                                          |
| Workbook row            | Row 41 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                |
| Workbook SKU            | Not present in the captured listing                                                                                                                                            |
| Workbook price snapshot | **€267.63 incl. VAT**                                                                                                                                                          |
| Standard packing list   | 1 × EM500 device with mounting bracket; 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN rail clip kit; 1 × quick guide; 1 × warranty card |
| Probe                   | Ordered by T050/T200/T500/T800 or custom specification; 1.5 m cable standard                                                                                                   |
| Configuration           | NFC with the ToolBox mobile app; internal USB Type-C with ToolBox PC software; downlink                                                                                        |
| Battery                 | 1 × ER34615, 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                  |
| Manufacturer resources  | EM500-PT100 product page, datasheet and user guide                                                                                                                             |

The packing list describes the EM500 kit. It does not prove that a particular probe or cable length is inside a third-party bundle: check the supplier's line item and the physical probe label.

### Specifications that drive the design

| Parameter                         | Documented value                                 | Design implication                                                                        |
| --------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Transceiver enclosure             | ABS + PC, grey, IP67, 105.4 × 71 × 69.5 mm       | Water- and dust-protected housing; the cable gland and cover seal are part of that rating |
| Transceiver weight                | 362.7 g with battery, mounting bracket and probe | Weight varies with probe length and cable                                                 |
| Transceiver operating temperature | −30 to +70 °C                                    | Do not infer the radio's rating from a high-temperature probe                             |
| Relative humidity                 | 0–100 %, non-condensing                          | Condensation inside the enclosure is not covered by the IP rating                         |
| Battery                           | 1 × 19000 mAh ER34615 Li-SOCl₂                   | Published ten-year life is 10-minute reporting at 25 °C                                   |
| Connection                        | Three-wire PT100                                 | Use the supplied three-wire arrangement; do not short or bridge unused terminals          |
| Resolution                        | 0.1 °C                                           | Payload temperature is signed 16-bit, divide by 10                                        |
| Storage                           | 1,000 entries                                    | Export or retrieve before wrapping the ring buffer                                        |
| Reporting interval                | 1–1080 min, default 10 min                       | Shorter reports, retries, storage and alarms reduce battery life                          |
| Mounting                          | Pole, wall or DIN rail for the transceiver       | The probe is a separate contact-mounted part                                              |
| Approvals                         | CE, FCC, ISED, ICASA, Telec; RoHS                | Confirm the exact band model and any site-specific certification before installation      |

The probe ordering table is the authoritative accuracy table. The headline "0.1 °C resolution" is not an accuracy claim. At the ends of the T050 range, for example, the stated typical tolerance is ±1.5 °C even though the display and payload still resolve 0.1 °C.

### Wiring the three-wire PT100

The terminal block is inside the transceiver. Remove the mounting bracket, loosen the screws and open the bottom cover as instructed, route the cable through the waterproof gland, and land the conductors on the numbered terminals. The documented assignments are:

| Terminal | Wire  | Function     |
| -------- | ----- | ------------ |
| 1        | White | GND          |
| 2        | —     | Not assigned |
| 3        | —     | Not assigned |
| 4        | Red   | PT1          |
| 5        | Red   | PT1          |
| 6        | —     | Not assigned |

Treat the two red conductors as a pair on terminals 4 and 5, and the white conductor as the return on terminal 1. Keep the cable shield or unused conductors isolated unless the probe's own instructions say otherwise. After terminating, pull each conductor gently to check that the screw has clamped the metal, not the insulation. Refit the cover with the seal and screw caps in place; a loose gland or pinched gasket can turn an IP67 transceiver into a water trap.

Record the probe PN, cable type, installed length and terminal assignment before closing the enclosure. For a three-wire PT100, a high or unstable reading is often a bad terminal, a broken strand or moisture in the probe head rather than a radio problem. Measure the probe with a suitable meter only under the site's electrical safety rules, and do not apply external power to the PT100 element.

### Local configuration, calibration and threshold logic

The EM500-PT100 can be configured by NFC using the ToolBox mobile app, through the internal USB Type-C port using ToolBox PC software, or by downlink. The internal button is for power and factory reset; it is not a field operator control.

The reporting interval is set in minutes, from 1 to 1080, with a default of 10 minutes. The **collect interval** is separate and must be shorter than the reporting interval. Data storage must be enabled before the device will keep periodic records, and time synchronisation is required for those records to have meaningful timestamps. Data retransmission sends records that were lost while the network was unavailable; it increases uplink traffic and therefore battery consumption. ToolBox can export at most the last 14 days of stored data from the app.

Calibration is a **numerical offset**: the device adds the configured value to the measurement before displaying and reporting it. It does not change the probe class or turn this into a calibrated reference instrument. Keep the offset, the reason for it and the reference used in the commissioning record. If a replacement probe is fitted, repeat the comparison and decide whether the old offset still belongs to the installation.

Threshold alarms can be set below a minimum, above a maximum, within a band, or below-or-over a band. The alarm report repeats a documented number of times, and the dismiss report can send a current value when the condition clears. The **temperature mutation alarm** compares the current collection with the previous collection and reports when the absolute change exceeds the configured threshold. That is a rate-of-change alarm in °C, not a °C/min rate; the guide does not define it as a rate over time.

### Uplink payload map and worked decodes

All messages use channel/type/value groups in hexadecimal, with multibyte values little-endian. The documented measurement records are:

| Channel | Type | Length | Meaning                                                 |
| ------- | ---- | ------ | ------------------------------------------------------- |
| `ff`    | `0b` | 1      | Power-on notification                                   |
| `ff`    | `01` | 1      | Protocol version, e.g. `01` = V1                        |
| `ff`    | `09` | 2      | Hardware version, e.g. `0200` = V2.0                    |
| `ff`    | `0a` | 2      | Software version, e.g. `0101` = V1.1                    |
| `ff`    | `0f` | 1      | Device class; `00` = Class A                            |
| `ff`    | `16` | 8      | 16-digit serial number                                  |
| `ff`    | `1b` | 5      | Measuring range: marker plus maximum and minimum range  |
| `01`    | `75` | 1      | Battery level, UINT8, percent                           |
| `03`    | `67` | 2      | Temperature, INT16 ÷ 10, °C                             |
| `83`    | `d7` | 5      | Temperature mutation alarm: temperature, mutation, `02` |
| `20`    | `ce` | 6      | Historical record: Unix timestamp and temperature       |

When collection fails, the value is reported as `ffff`; when the measured value is outside the configured measuring range, it is reported as `fffd`. Those sentinels must be handled before a dashboard averages or thresholds the numeric field.

**Basic information.** `ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00` reports power-on `ff`, protocol V1, serial number `6136c40091605408`, hardware V2.0, software V1.1 and Class A.

**Periodic temperature.** `03671001` is channel `03`, type `67`, value bytes `10 01`. Little-endian `0x0110` is 272; 272 ÷ 10 = **27.2 °C**.

**Battery.** `017564` is channel `01`, type `75`, value `64` hexadecimal = **100 %**. `017501` is **1 %**, the documented low-battery alarm.

**Mutation alarm.** `83d722010c0002` is channel `83`, type `d7`, then `22 01` = little-endian `0x0122` = 290 → **29.0 °C**, `0c 00` = `0x000c` = 12 → **1.2 °C**, and `02` = mutation alarm.

**History.** `20ce 0d755b63 0101` decodes the timestamp `0d 75 5b 63` as little-endian `0x635b750d` = **1,666,938,125 s**, and `01 01` as `0x0101` = 257 → **25.7 °C**. The guide prints the intermediate nibble order as `01 01`; the result is 25.7 °C.

### Calibration and threshold downlinks

The downlink application port is 85. Examples below are the official command forms; confirm them against the installed firmware before sending anything to a production device.

| Action                                  | Downlink                 | Decode                                                                           |
| --------------------------------------- | ------------------------ | -------------------------------------------------------------------------------- |
| Reboot                                  | `ff10ff`                 | Channel `ff`, type `10`, value `ff`                                              |
| Collect interval 20 min                 | `ff02b004`               | `b0 04` → `0x04b0` = 1200 s                                                      |
| Report interval 20 min                  | `ff03b004`               | `b0 04` → 1200 s                                                                 |
| Time zone UTC−2                         | `ff17ecff`               | `ec ff` → signed −20 ÷ 10 = −2                                                   |
| Enable temperature calibration, −0.3 °C | `fff10001fdff`           | Select temperature, enable, `fd ff` = −3 ÷ 10                                    |
| Below 15 °C or above 30 °C              | `ff064c96002c0100000000` | `4c` below-or-over; minimum `96 00` = 150 → 15 °C; maximum `2c 01` = 300 → 30 °C |

The threshold table uses a nine-byte `ff 06` payload. Byte 1 is `08` disable, `49` below, `4a` over, `4b` within, or `4c` below-or-over. Bytes 2–3 are the minimum INT16 ÷ 10, bytes 4–5 the maximum INT16 ÷ 10, and bytes 6–9 are `00 00 00 00`. The mutation-alarm form uses byte 1 `15` disable or `55` enable, bytes 2–3 `0000`, bytes 4–5 the mutation threshold INT16 ÷ 10, and bytes 6–9 zero.

Alarm report count is set by `ff f2` with a UINT16 count. Alarm dismiss is `ff f5 00` to disable or `ff f5 01` to enable.

### Milesight D2D and history retrieval

Milesight D2D is a gateway-free local control path. Configure the RX2 data rate and frequency, enable and configure the threshold, enable D2D with a unique key shared by the agent devices, then enable one or more alarm statuses and a two-byte D2D command. The default D2D key is `5572404C696E6B4C6F52613230313823`. The `ff 35` downlink writes the first 16 hexadecimal digits of a key and fixes the final 16 digits to zero.

The `ff 96` D2D setting has byte 1 as status, byte 2 enable/disable, byte 3 LoRa uplink enable/disable, bytes 4–5 the D2D command, and bytes 6–8 zero. Status codes are `01` temperature threshold triggered, `02` temperature threshold released, and `03` temperature mutation threshold. The guide's example `ff960101001001000000` enables status `01`, enables D2D, disables the LoRa uplink, and sends D2D command `1001` (written `0110` in the guide's two-byte presentation). If LoRa uplink is disabled, the sensor does not send the matching alarm to the LoRaWAN gateway.

Historical data enquiry uses `fd 6b` with a 4-byte Unix timestamp for a point, `fd 6c` with start and end 4-byte timestamps for a range, and `fd 6d ff` to stop. The reply begins `fc 6b` or `fc 6c`; `00` means success, `01` invalid time/range and `02` no data. Enable storage, set the clock and expect no more than 300 stored records in a range response. Point queries return the record closest to the requested time within the reporting interval.

### Installation, deployment and acceptance

Mount the transceiver on a wall, pole or DIN rail with a clear radio path and keep it away from large metal surfaces. Route the probe cable through the intended gland and make a drip loop so that condensation or cleaning water runs away from the enclosure. Secure the cable mechanically near the probe so that vibration does not pull on the terminal block. Respect the probe's bend radius, sheath temperature and chemical compatibility; the datasheet temperature span is not a corrosion certificate for every medium.

Use the probe in contact with the intended surface. For a pipe, clamp the probe to the pipe in the specified contact arrangement and insulate the assembly so that the probe measures the process rather than the room. For an oven or boiler, keep the transceiver and battery outside the thermal envelope and verify that the cable's temperature rating covers the whole route. Never install a probe where a hot surface can ignite the sheath or where moisture can enter an IP30 probe.

Before opening a process connection, isolate, depressurise and drain the equipment and follow the site's permit-to-work and lockout rules. PT100 resistance is low and a loose connection can read as an open circuit or a temperature excursion. Check terminal torque, shield handling and the condition of the probe head before blaming the decoder.

**Site acceptance checklist.**

1. Photograph the label and record DevEUI, model, band, hardware version, firmware version, probe PN and cable length.
2. Verify the three-wire landings: white on terminal 1 and the two reds on terminals 4 and 5.
3. Join on FPort 85 and decode the basic-information frame, temperature frame and battery frame.
4. Compare the reported temperature with a traceable reference at one safe operating point and record any calibration offset.
5. Exercise a threshold and a mutation alarm in a controlled way and confirm the dismiss report.
6. Store a record, sync the clock and retrieve one point or one short range.
7. Confirm RSSI, SNR and the network-server channel plan; do not rely on a single successful join.
8. Check the cover, gland, drip loop, strain relief and probe contact after the enclosure is closed.

### Troubleshooting

| Symptom                                              | Likely cause                                                               | What to check                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Temperature reads `ffff`                             | Collection failure, open circuit or disconnected probe                     | Check terminal 1, 4 and 5, probe continuity and probe PN                               |
| Temperature reads `fffd`                             | Probe outside its configured range or wrong probe variant                  | Compare the label and order code with the configured range                             |
| Temperature is shifted by a fixed amount             | Calibration offset left enabled                                            | Read the `ff f1` calibration selection and compare a second reference point            |
| Reading jumps between normal and open-circuit values | Loose terminal or broken strand                                            | Re-terminate, test cable continuity and check strain relief                            |
| Alarm never fires                                    | Threshold disabled, wrong band, wrong channel or collect interval too long | Read back `ff 06`, `ff f2` and the general settings                                    |
| Alarm repeats too often                              | Alarm reporting count or retry policy                                      | Reduce count and check network-level repeats                                           |
| History timestamps are wrong                         | Clock or UTC offset not set                                                | Sync via ToolBox/LNS and set `ff 17`                                                   |
| History query returns `02`                           | Storage disabled or no record in the requested window                      | Enable storage, check `ff 68`, and widen the range                                     |
| Device unreachable over NFC                          | Phone position or low battery                                              | Use the marked NFC point and check the internal power button/LED                       |
| Battery life is far below ten years                  | Short reporting interval, high SF, retransmission, cold                    | Review the schedule and temperature; ten years is a 10-minute, 25 °C laboratory figure |

### Frequently asked questions

**Can I connect a different three-wire PT100 probe?** Only if its resistance characteristic and range match the configured PT100 input and the probe's cable and environment are suitable. Milesight sells defined probe variants; a third-party probe should be treated as an unverified change and tested.

**What is the difference between T050 and T200?** T050 covers −200 to +50 °C with class B accuracy and an IP30 probe; T200 covers −50 to +200 °C with class A accuracy and an IP67 probe. The transceiver is IP67 in both cases.

**Does the IP67 transceiver make the probe IP67?** No. The probe has its own rating. T050, T500 and T800 are listed at IP30.

**Is the 0.1 °C display the accuracy?** No. It is the resolution. The ordering table gives typical accuracy that varies with probe type and temperature.

**How is a calibration offset applied?** The device adds the configured signed value to the measurement before displaying and reporting it. `fff10001fdff` selects temperature calibration, enables it, and sets −0.3 °C.

**Can the device report out of range?** It reports `fffd` when the sensor reading is outside the measuring range and `ffff` when collection fails. Both must be handled as status values.

**Can the EM500-PT100 trigger another Milesight device without a gateway?** Yes, with Milesight D2D enabled on both ends. The D2D key must match, RX2 settings must be compatible and the chosen alarm status must be enabled.

**Does it have local history?** Yes, 1,000 entries, with data retrieval, retransmission and point or range queries. The guide limits a range reply to 300 records.

**Are high-temperature probes certified for a hazardous area?** No hazardous-area approval is listed in the supplied documentation. CE, FCC, ISED, ICASA, Telec and RoHS are listed; an ATEX or IECEx claim must not be inferred.

![Milesight EM500-PT100 transceiver and probe](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pt100/em500-pt100-platinum-temperature-sensor-1-small.png)

_The EM500-PT100 is an IP67 transceiver plus a cabled three-wire PT100 probe. Image: Milesight._ ![EM500-PT100 stable measurement illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pt100/em500-pt100-platinum-temperature-sensor-stable-measurement.png)

_Probe contact, insulation and cable routing determine whether the reported temperature represents the process. Image: Milesight._ ![EM500-PT100 NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pt100/em500-pt100-platinum-temperature-sensor-nfc-1.png)

_NFC is used to read and write the transceiver configuration before the probe is placed in service. Image: Milesight._ ![EM500-PT100 wall mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pt100/em500-pt100-platinum-temperature-sensor-wall-mounting.png)

_Mount the transceiver outside the hot or wet process zone and provide cable strain relief. Image: Milesight._ ![EM500-PT100 installation overview](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pt100/em500-pt100-platinum-temperature-sensor-installation-1.png)

_Keep the probe's IP rating and temperature range separate from the transceiver's IP67 rating. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                                |
| --------------------------- | ----------------------------------------------------------------------------------- |
| EM500-PT100 product page    | https://www.milesight.com/iot/product/lorawan-sensor/em500-pt100                    |
| EM500-PT100 datasheet       | https://resource.milesight.com/milesight/iot/document/em500-pt100-datasheet-en.pdf  |
| EM500-PT100 user guide      | https://resource.milesight.com/milesight/iot/document/em500-pt100-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                     |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                            |
| Milesight support portal    | https://support.milesight-iot.com                                                   |

**Documented conflicts and gaps.**

1. **Probe ingress protection differs by variant.** T200 is IP67, while T050, T500 and T800 are IP30. A generic "IP67 sensor" headline must not be applied to the complete probe assembly.
2. **Accuracy is typical and range-dependent.** The ordering table gives class and typical accuracy with a footnote; there is no single accuracy for the product family.
3. **Frequency list changes across revisions.** The datasheet lists AS923-1/2/3/4, while the user-guide revision note records later addition of AS923-2/3/4. Confirm the exact order code's band.
4. **Cable temperature is not transceiver temperature.** The probe and cable can have a different temperature span from the −30 to +70 °C transceiver.
5. **Resolution versus accuracy.** The 0.1 °C payload resolution is often mistaken for 0.1 °C accuracy.
6. **D2D byte presentation.** The guide prints the example command as `1001` in one place and `0110` in the worked byte order; the actual two bytes in the downlink are `10 01`, which is the command payload transmitted after `ff 96`.

### LoRaWAN network-server settings that matter

EM500-PT100 uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-PT100 user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

| Setting                | Value to use                                                                                       | Practical consequence                                                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification  | 1.0.2 and 1.0.3 supported                                                                          | Select the version the installed firmware and server both support; keep it consistent across the site                                                          |
| Activation             | OTAA preferred; ABP supported                                                                      | OTAA gives the server and installer an auditable identity. Use ABP only for a controlled migration and replace every factory session key                       |
| Device class           | Class A, fixed                                                                                     | The radio receives only after an uplink. Queue configuration before a scheduled report, or wake/report locally when a fast writeback is needed                 |
| AppEUI / JoinEUI       | `24E124C0002A0001`                                                                                 | This is shared by the family and is not a unique device identifier                                                                                             |
| Application port       | FPort 85                                                                                           | Keep uplinks, downlinks, history replies and alarm traffic on port 85 unless a deliberate gateway-side re-porting rule is documented                           |
| Default AppKey         | Device EUI repeated twice on units produced since Q4 2025                                          | Example: `24e1241234567890` twice. Older EM500 units use `5572404C696E6B4C6F52613230313823`; the EM400-UDL guide still prints only that legacy value           |
| ABP defaults           | NwkSKey and AppSKey use the legacy AppKey value                                                    | The default DevAddr is the 5th–12th digits of the serial number. These defaults are lab conveniences, not production security                                  |
| Frequency plans        | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923 regional variants as stated on the label | Order the exact band version; changing region with a downlink is not a supported substitute for the correct radio build                                        |
| Maximum transmit power | 19 dBm at 470 MHz, 16 dBm at 868 MHz, 20 dBm at 915 MHz                                            | Regional regulation and duty cycle still apply. Raising power is not a cure for a blocked antenna or a poor mounting position                                  |
| Receiver sensitivity   | −137 dBm at 300 bps                                                                                | Treat the link budget as a planning check, not proof that the installed path is clear                                                                          |
| Antenna                | Internal on these models unless the exact variant is external                                      | Keep the transceiver away from metal enclosures and dense obstacles. For external-antenna variants, follow the model-specific cable and connector instructions |

Milesight's low-power devices expect the gateway and server to agree on channel masks. On CN470, US915 and AU915, use the gateway's approved eight-channel block rather than enabling random channels. A join request visible at the gateway with no accept normally points to a key, JoinEUI, channel-plan or replay-window mismatch. A join request absent from the gateway log points first to band, antenna, power or gateway coverage.

The EM500-PT100 family is defined by the probe variant as much as by the radio: range, class, accuracy, sheath and ingress protection all change with the order code. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The transceiver is IP67, but the standard T050, T500 and T800 probes are IP30; only T200 is listed at IP67. Confirm the probe PN, class, cable and process compatibility before installation.

### Commissioning the EM500-PT100 without guesswork

Commission locally, record what was written, then join with the frame log open. The order matters: if the device joins before the server profile, decoder and payload topic are ready, the first frames are easy to misclassify and difficult to reproduce later.

1. **Record the identity before changing anything.** Photograph the label and transcribe the DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band. Confirm that the serial-number characters used for an ABP DevAddr are copied exactly.
2. **Open the correct local path.** EM500 models expose NFC and an internal USB Type-C port for ToolBox. EM400-UDL documents NFC configuration. Remove a thick phone case, hold the NFC antenna over the marked area, read first, then write. The default ToolBox password is `123456`; change it and retain the new value in the site secret store.
3. **Write identity and radio settings as one controlled block.** Use OTAA, the correct JoinEUI, the regional plan, the approved channel mask and FPort 85. Try the Q4-2025-or-later `DevEUI + DevEUI` AppKey rule for a new EM500 first; for a legacy unit, check the delivery documentation before trying the older shared key. For EM400-UDL, verify the key rule with Milesight because its current user guide prints the legacy key.
4. **Configure the physical measurement before enabling alarms.** Enter the right probe range or scenario, units, mounting orientation and tilt switch. A correct temperature or distance reading from the wrong range or scenario can still be wrong as a level measurement.
5. **Set cadence, storage and retransmission together.** Collection interval, reporting interval, alarm repeat count, local storage and retransmission each consume energy. Record the values, write them, read them back and save a ToolBox template labelled with the date and firmware.
6. **Join on a known-good gateway.** Confirm the join-accept in the server, then inspect the first basic-information frame and one periodic frame. Check DevEUI, port, FCnt, RSSI/SNR, battery, units and timestamps before the sensor leaves the bench.
7. **Exercise every output normally used by the site.** Raise and clear a threshold if safe, issue a harmless configuration readback, retrieve one history record and block the gateway long enough to prove that the documented storage/retransmission behaviour occurs. Do not assume an alarm byte works because a periodic value decodes.
8. **Seal and hand over with evidence.** Reassemble seals, cable glands and antenna connectors exactly as shown in the installation chapter. Photograph the finished mounting, cable strain relief, cable route, ground/lightning protection and configuration summary.

The most common commissioning error is not a radio failure. It is a server configured for the previous model's parser, units or reporting interval. Keep a model-specific decoder profile and a versioned configuration record.

### Decoder implementation checklist

A production decoder should be deterministic, reject impossible lengths and never turn a diagnostic byte into a measurement. Review these points against each model's uplink table.

* **Parse by channel and type, not fixed offset.** A periodic frame can contain battery, primary measurement, secondary measurements and alarm flags. Basic-information, alarm and history records have different shapes. Walk the buffer until it is exhausted and fail cleanly on unknown or truncated fields.
* **Apply the stated signedness and divisor.** Temperature is typically signed INT16 divided by 10. Pressure, distance, depth and level use the specific signed or unsigned type and scale in the model table. A negative reading rendered near 65,000 is an unsigned-conversion bug.
* **Treat invalid sensor codes as data quality, not numbers.** Milesight uses all-`ff` fields or special values to indicate collection failure or out-of-range data. Publish `null` plus a reason, and expose the raw hexadecimal string.
* **Keep alarms separate from periodic measurements.** A periodic measurement, a threshold frame, an alarm-dismiss frame, a low-battery byte and a retransmitted history record have different operational meanings even when they reuse a channel/type pair.
* **Preserve payload time.** History records begin with a Unix timestamp. Use that timestamp for the sample, keep receive time separately, and show the configured time zone because the payload timestamp itself is UTC-based.
* **Scope downlinks to the model.** Commands such as pressure calibration, light calibration, CO2 background calibration and radar scenario selection are not interchangeable. Validate the command length and read back the result.
* **Version the decoder with the firmware.** Record a commit or configuration version in the network server. Store regression vectors for periodic, alarm, low-battery and history frames, including negative values and malformed lengths.
* **Review Milesight's public decoder repository, then test it.** `Milesight-IoT/SensorDecoders` is useful evidence for field names and known firmware variants, but it is not a substitute for testing the exact payload examples on this page.

### Installation, enclosure and electrical practice

These sensors are outdoor-rated, but their ratings are conditional. An IP67 transceiver is not a licence to submerge it unless the model says so; EM410-RDL alone specifies IP68 at 1 m for 48 hours. Respect the separate rating of every probe, cable and light head.

Mount the transceiver where the radio path is clear. Metal cabinets, foil-faced insulation, concrete pockets, equipment rooms and direct mounting against a steel pipe can reduce range or detune the antenna. Use the supplied wall, pole or DIN bracket as intended, keep fasteners and screw caps sealed, and leave a service loop rather than pulling a cable tight.

For wired probes, isolate or depressurise the process before opening a pipe or tank. Follow site permit-to-work, lockout/tagout, hot-work, pressure and chemical procedures. Check that the probe material, temperature range, cable jacket and process connection are compatible with the actual medium; a datasheet range is not a material compatibility certificate for every chemical. Route cables through the documented gland, tighten only to the instructed torque and make a drip loop where liquid can run down the lead.

For outdoor units, consider surge and lightning exposure, UV, frost, flooding and maintenance access. A radio cable, pressure transducer or submersible level probe can be destroyed by a surge even when the transceiver survives. Follow local electrical code and the site's grounding design; do not improvise a safety earth through a signal wire.

### Battery, storage, firmware and lifecycle

The long-life estimates are laboratory figures for a stated interval and temperature, not a warranty for an arbitrary schedule. Increasing report frequency, collection frequency, retries, alarm repeats, storage, retransmission and scanning all reduce life. Cold temperature also reduces usable capacity. Calculate a site budget from the actual uplink length, spreading factor, interval and retry policy, then add margin.

Replace only with the specified ER34615 Li-SOCl₂ cell where the model uses one, or the two ER26500 cells specified for EM400-UDL. Alkaline cells are explicitly unsupported. Replace batteries in a dry, ESD-safe work area, preserve seals and dispose of cells under local rules. A low-battery uplink means plan replacement, not merely silence the alarm.

Local storage and retransmission are recovery features, not a guarantee of unlimited outage buffering. Check the documented record count, enable storage and retransmission only after time synchronisation, and confirm that the server recognises duplicate retransmitted frames. Do not rely on a history query to retrieve more than the documented per-range limit.

Keep join keys, ABP session keys and the ToolBox password in a secret manager. Record the installed firmware and guide revision with the asset. If FUOTA or local upgrade is used, schedule it outside a critical reporting window, confirm battery state and repeat the payload regression afterwards. At decommissioning, remove the device from the network server, delete dashboards and alarms, wipe local configuration and retain the final configuration and firmware record for the required retention period.

### Downloads, revisions and validation trail

Use the official pages below as primary sources. Check the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command or limit as current. The OpenELAB retailer comparison workbook is a purchasing snapshot only: it helps identify the packet and price to investigate, not the radio band, probe length or firmware behaviour. Confirm those in writing before purchase.

This page aims to make the official documentation usable and auditable, not to replace it. Where two official sources disagree, both statements are shown in the product's source-conflict section. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-SMTC](milesight-em500-smtc-soil-moisture-sensor.md) · [EM500-PP](milesight-em500-pp-pressure-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
