---
description: >-
  Milesight EM500-SMTC soil moisture, temperature and conductivity sensor guide
  covering wiring, installation, payload decoding, downlinks and field
  commissioning.
keywords:
  - Milesight EM500-SMTC
  - EM500-SMTC
  - LoRaWAN soil sensor
  - soil moisture sensor
  - soil temperature sensor
  - soil conductivity sensor
  - EM500-SMTC payload
  - EM500-SMTC decoder
  - EM500-SMTC datasheet
  - EM500-SMTC user guide
  - smart agriculture
  - irrigation monitoring
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - soil EC monitoring
---

# Milesight EM500-SMTC Soil Moisture, Temperature and Conductivity Sensor: Wiring, Payload and Field C

{% hint style="info" %}
**The Milesight EM500-SMTC pairs a two-prong soil probe with an IP67 LoRaWAN transceiver. It measures volumetric soil moisture from 0 to 100 %, temperature from −40 to +80 °C and electrical conductivity from 0 to 20,000 µS/cm over a 2 m cable. The soil probe is IP68, but the transceiver is not; the green probe wire is documented as non-functional and must be cut or insulated. The most important commissioning checks are probe seating, cable strain relief, the shared ten-byte history record and the fact that this is a soil-moisture/EC sensor rather than a laboratory TDR or SDI-12 instrument.**
{% endhint %}

### What the EM500-SMTC is — and what it is not

The **Milesight EM500-SMTC** is an outdoor soil-monitoring assembly. A resin-encapsulated, stainless-steel two-prong probe is buried in the root zone or a representative soil location; a 2 m cable connects it to an **IP67 EM500 transceiver** mounted on a pole, wall or DIN rail. The transceiver reports moisture, temperature and bulk electrical conductivity on FPort 85, with threshold alarms, local storage, retransmission, retrieval and Milesight D2D support.

The probe is designed for smart agriculture, horticulture, irrigation control, greenhouses and turf. It is a **frequency-domain soil sensor**, not a laboratory reference. Its readings depend strongly on soil texture, salinity, compaction, air gaps and how completely the prongs are inserted. The official range and accuracy figures describe the instrument's specified measurement capability; they do not remove the need to calibrate or validate against the soil and irrigation practice at the site.

**What it is not.**

* **Not an SDI-12 probe.** The connection to the EM500 is a proprietary three-active-wire sensor interface, not an SDI-12 bus. Do not connect it to an SDI-12 logger.
* **Not an IP68 radio.** The soil sensor is IP68; the transceiver is IP67. The cable gland, cover seal and screw caps must be closed correctly for the transceiver to retain its rating.
* **Not a laboratory EC meter.** Conductivity is reported as bulk soil conductivity in µS/cm with range-dependent accuracy. It is not a calibrated pore-water salinity measurement and requires soil-specific interpretation.
* **Not a three-channel device that must use every wire.** The green wire is not functional. Follow the guide: cut it off or insulate its end. Do not land it on an arbitrary terminal.
* **Not a soil-temperature-only logger.** Temperature, moisture and conductivity share one device and can be individually disabled, but they also share the same history frame and storage budget.
* **Not a maintenance-free installation.** Prongs can be disturbed by roots, tillage, animals or freezing; cables can be cut or pulled. The probe needs an accessible service route and a soil backfill that preserves natural bulk density.

### Ordering, box contents and purchasing snapshot

| Item                    | Documented detail                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                   | EM500-SMTC (LoRaWAN)                                                                                                                                                           |
| Workbook row            | Row 42 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                |
| Workbook SKU            | `MIL-EM500-SMTC-868M`                                                                                                                                                          |
| Workbook price snapshot | **€533.00 incl. VAT**                                                                                                                                                          |
| Packing list            | 1 × EM500 device with mounting bracket; 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN rail clip kit; 1 × quick guide; 1 × warranty card |
| Probe                   | Soil moisture/temperature/conductivity probe with 2 m cable and 50 mm prongs                                                                                                   |
| Configuration           | NFC with the ToolBox mobile app; internal USB Type-C with ToolBox PC software; downlink                                                                                        |
| Battery                 | 1 × ER34615, 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                  |
| Manufacturer resources  | EM500-SMTC product page, datasheet and user guide                                                                                                                              |

The standard packing list describes the EM500 kit and does not by itself prove the probe's cable length or regional variant in a third-party bundle. Check the box label and the probe cable marking. The workbook SKU carries an 868 MHz suffix; a different region needs the matching order code.

### Specifications that drive field design

| Parameter                   | Documented value                                                                                                 | Practical consequence                                                              |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Soil moisture range         | 0–100 %                                                                                                          | UINT16 ÷ 100 in the payload                                                        |
| Soil moisture accuracy      | ±2 % (0–50 %); ±3 % (50–100 %)                                                                                   | Accuracy depends on the moisture band and installation quality                     |
| Soil moisture resolution    | 0.01 %                                                                                                           | The percentage has two decimal places in the decoder                               |
| Soil temperature range      | −40 to +80 °C                                                                                                    | INT16 ÷ 10 in the payload                                                          |
| Soil temperature accuracy   | ±0.5 °C                                                                                                          | The probe, not the transceiver, is the temperature element                         |
| Soil temperature resolution | 0.1 °C                                                                                                           | One decimal place                                                                  |
| Conductivity range          | 0–20,000 µS/cm                                                                                                   | UINT16 in µS/cm                                                                    |
| Conductivity accuracy       | ±3 % (0–10,000 µS/cm); ±5 % (10,000–20,000 µS/cm)                                                                | High-salinity readings have wider uncertainty                                      |
| Conductivity resolution     | 10 µS/cm below 10,000; 50 µS/cm above                                                                            | The reported value is not a laboratory 1 µS/cm measurement                         |
| Probe ingress               | IP68                                                                                                             | Suitable for burial when the cable and connector are protected                     |
| Transceiver ingress         | IP67                                                                                                             | Keep the enclosure out of standing water and close the gland                       |
| Cable                       | 2 m                                                                                                              | Plan the burial depth and transceiver position; do not pull the probe by its cable |
| Probe dimensions            | 88 × 68 × 26 mm; 50 mm prongs                                                                                    | Space the prongs fully into undisturbed soil                                       |
| Probe weight                | 138 g with cable                                                                                                 | Cable mass and soil drag require strain relief                                     |
| Transceiver                 | ABS + PC, 328 g with battery and bracket, 105.4 × 71 × 69.5 mm                                                   | Mount away from metal and ponding                                                  |
| Operating temperature       | Transceiver −30 to +70 °C; probe −40 to +80 °C                                                                   | Keep the electronics outside flood and heat paths                                  |
| Battery                     | 1 × ER34615, 19,000 mAh                                                                                          | Published life depends on region, SF and interval                                  |
| Battery life                | Up to 10 years (EU868 SF7 and SF10); up to 10 years (US915 SF7); around 8 years (US915 SF10) at 10 min and 25 °C | The US915 SF10 figure is lower; calculate the real schedule                        |
| Approvals                   | CE, FCC, ISED, ICASA, Telec; RoHS                                                                                | Confirm the exact regional model                                                   |

### Assembling the probe and transceiver

The probe and transceiver are shipped as separate parts of the same measurement chain. Open the transceiver as instructed, pass the sensor wires through the waterproof connector, connect them to the terminal block, and refit the seal and cover before burying the probe. The documented terminal assignments are:

| Terminal | Wire   | Function     |
| -------- | ------ | ------------ |
| 1        | Black  | GND          |
| 2        | —      | Not assigned |
| 3        | —      | Not assigned |
| 4        | White  | B            |
| 5        | Yellow | A            |
| 6        | Red    | VOUT = 12 V  |

The **green wire is not functional** in the documented soil sensor. The guide explicitly says to cut it off or insulate it. Do not use it as a shield, ground or power conductor. Confirm the remaining five conductors against the terminal label, tighten each screw, and pull gently to check that the conductor—not the insulation—is clamped.

Refit the bottom cover with the red arrow facing the front of the transceiver. Install the rubber seal and the four rubber screw caps; these are part of the IP67 enclosure. A cable gland that is not tightened or a seal trapped under the cover is a common cause of a flooded transceiver.

### Local configuration, data collection and alarms

Commission by NFC with the ToolBox mobile app, by internal USB Type-C with ToolBox PC software, or by downlink. The internal button controls power and factory reset. Keep the ToolBox password out of shared documents, and record the firmware and configuration template version used for the batch.

The reporting interval is 1–1080 minutes, default 10 minutes. The collect interval must be shorter than the reporting interval. Data storage records periodic data locally; enable it before attempting a history query or a retransmission test. Time synchronisation is required for stored records to have correct timestamps. ToolBox can export at most the last 14 days of stored data to a phone.

The **Data Collection Settings** command selects whether each channel is enabled. The `ff 18` payload has a channel-select byte and a status byte. The guide's official examples are:

| Goal                          | Downlink   | Decode                                                                  |
| ----------------------------- | ---------- | ----------------------------------------------------------------------- |
| Disable temperature           | `ff180101` | Select temperature (`01`), disable (`00`)                               |
| Enable all except temperature | `ff180006` | Select all (`00`), bit mask `06` = temperature disabled, others enabled |

Use the mask form only after comparing it with the installed firmware; it is an officially documented example but is easy to misread as a channel selector.

Numerical calibration adds a signed offset to the reported value. Channel selectors in `ff f1` are `00` temperature, `01` soil moisture and `07` conductivity. Temperature and conductivity use the documented scaling; soil moisture uses INT16 ÷ 100 %. Calibration is an offset, not a two-point soil calibration curve. Record the reference method, the soil condition and the offset whenever it is changed.

Thresholds can be below, over, within or below-or-over. The alarm report repeats a configured number of times and can send a dismiss report when the reading returns inside the band. Temperature also has a mutation alarm: it compares two successive collections and flags an absolute change above the configured threshold. The threshold tables are:

| Channel              | Disable | Below | Over | Within | Below-or-over |
| -------------------- | ------- | ----- | ---- | ------ | ------------- |
| Temperature          | `10`    | `51`  | `52` | `53`   | `54`          |
| Soil moisture        | `20`    | `61`  | `62` | `63`   | `64`          |
| Conductivity         | `08`    | `49`  | `4a` | `4b`   | `4c`          |
| Temperature mutation | `1d`    | —     | —    | —      | enable `5d`   |

Temperature and conductivity thresholds use their normal signed/unsigned units; moisture thresholds are UINT16 ÷ 100 %. Bytes 2–3 are the minimum or mutation threshold, bytes 4–5 the maximum, and bytes 6–9 are zero.

### Uplink payload map and worked decodes

Messages use channel/type/value groups. Multibyte values are little-endian.

| Channel | Type | Length | Meaning                                                 |
| ------- | ---- | ------ | ------------------------------------------------------- |
| `ff`    | `0b` | 1      | Power-on                                                |
| `ff`    | `01` | 1      | Protocol version                                        |
| `ff`    | `09` | 2      | Hardware version                                        |
| `ff`    | `0a` | 2      | Software version                                        |
| `ff`    | `0f` | 1      | Device class; `00` = Class A                            |
| `ff`    | `16` | 8      | Serial number                                           |
| `01`    | `75` | 1      | Battery, percent                                        |
| `03`    | `67` | 2      | Temperature, INT16 ÷ 10 °C                              |
| `04`    | `ca` | 2      | Soil moisture, UINT16 ÷ 100 %                           |
| `05`    | `7f` | 2      | Conductivity, UINT16 µS/cm                              |
| `83`    | `d7` | 5      | Temperature mutation alarm                              |
| `20`    | `ce` | 10     | History: timestamp, conductivity, temperature, moisture |

When collection fails, the device reports the value as all `ff`. The decoder must distinguish a failure sentinel from 100 % moisture or a valid maximum conductivity.

**Basic information.** `ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00` reports power-on, protocol V1, serial `6136c40091605408`, hardware V2.0, software V1.1 and Class A.

**Periodic measurement.** `03671001 04cad804 057ff000` contains three records:

* `03 67 10 01`: `10 01` → `0x0110` = 272 → **27.2 °C**.
* `04 ca d8 04`: `d8 04` → `0x04d8` = 1240 → **12.40 %** moisture.
* `05 7f f0 00`: `f0 00` → `0x00f0` = 240 → **240 µS/cm** conductivity.

**Battery.** `017564` = 100 %; `017501` = 1 %, the documented low-battery alarm.

**Mutation alarm.** `83d722010c0002` is `22 01` = 290 → **29.0 °C**, `0c 00` = 12 → **1.2 °C**, and `02` mutation alarm.

**Historical record.** `20ce 0d755b63 f0000101d804` is ten bytes after `20ce`:

* Timestamp `0d 75 5b 63` → `0x635b750d` = **1,666,938,125 s**.
* Conductivity `f0 00` → 240 µS/cm.
* Temperature `01 01` → 257 → **25.7 °C**. The guide's worked line prints "`0101=>101=257/10`" (missing one zero in the intermediate form); the decoded value is still 257 and 25.7 °C.
* Moisture `d8 04` → 1240 → **12.40 %**.

### Downlinks, calibration, D2D and history

The downlink port is 85. The general commands follow the same EM500 format:

| Action                                | Downlink                 | Decode                                                                   |
| ------------------------------------- | ------------------------ | ------------------------------------------------------------------------ |
| Reboot                                | `ff10ff`                 | Channel `ff`, type `10`, value `ff`                                      |
| Collect interval 20 min               | `ff02b004`               | 1200 s                                                                   |
| Report interval 20 min                | `ff03b004`               | 1200 s                                                                   |
| UTC−2                                 | `ff17ecff`               | Signed −20 ÷ 10                                                          |
| Temperature calibration −0.3 °C       | `fff10001fdff`           | Select `00`, enable, −3 ÷ 10                                             |
| Soil-moisture calibration −0.03 %     | `fff10101fdff`           | Select `01`, enable, −3 ÷ 100                                            |
| Temperature below 15 °C or over 30 °C | `ff065496002c0100000000` | `54` below-or-over; min `96 00` = 150 → 15 °C; max `2c 01` = 300 → 30 °C |
| Soil moisture over 80 %               | `ff06620000401f00000000` | `62` over; min `00 00`; max `40 1f` = 8000 → 80.00 %                     |

The conductivity calibration selector is `07` and its calibration value is a signed 16-bit value in µS/cm. Do not reuse the moisture divisor for conductivity or temperature.

Milesight D2D sends a two-byte command to another Milesight D2D agent without a gateway. Configure RX2, enable the relevant threshold, define a shared D2D key and enable one of the seven documented statuses: `01` temperature threshold triggered, `02` temperature released, `03` temperature mutation, `04` conductivity triggered, `05` conductivity released, `06` soil moisture triggered and `07` soil moisture released. The default key is `5572404C696E6B4C6F52613230313823`. `ff 35` writes the first 16 hexadecimal digits and fixes the rest to zero. `ff 96` contains the status, enable, LoRa-uplink enable, two-byte D2D command and three zero bytes. The guide's `ff960101001001000000` example enables the temperature-triggered status, enables D2D, disables the LoRa uplink and sends command `10 01`.

History enquiry is identical in structure to the other EM500 sensors: `fd 6b` with a point timestamp, `fd 6c` with a start and end timestamp, and `fd 6d ff` to stop. The reply `fc 6b`/`fc 6c` uses `00` success, `01` invalid time or range, and `02` no data. Enable storage and set the clock first. A range reply contains at most 300 records; a point query returns the record closest to the requested time within the reporting interval.

### Installation and soil measurement quality

Probe placement matters more than a small change in report interval. Choose a representative area with the major soil type, typical terrain and average yield. Keep the probe away from the field edge to avoid edge effects, and do not install it beside large metal objects. In a deep-rooting crop, use two or more sensors at different depths if the irrigation decision depends on the root-zone profile. In a lightning-prone field, provide the site's normal lightning and surge protection.

The probe can be installed horizontally or vertically:

1. **Horizontal.** Excavate a trench a few centimetres deeper than the target depth. At the target depth, shave the vertical face to expose undisturbed soil. Insert the prongs fully into that face, then backfill and pack the soil to natural bulk density without damaging the overmoulding or cable.
2. **Vertical.** Drill a hole to the target depth. Insert the sensor into undisturbed soil at the bottom of the hole, using a hand or a guide if needed. Backfill and pack to natural bulk density.

In both cases, the prongs must be completely in soil. Exposed prongs, air gaps, loose backfill or excessive compaction produce abnormal readings. Wet or loosen the soil if insertion is difficult; do not force the prongs sideways in dense soil, because they can break. Remove roots, sticks or bark from between the prongs. When removing the probe, never pull it out by the cable: that can break the internal connections.

Leave enough cable for a service loop and clamp it mechanically before it reaches the gland. Water can run down a cable, so form a drip loop. Keep the transceiver above expected ponding and away from metal obstacles. The probe is IP68, but an exposed cable jacket, a damaged gland or a flooded enclosure is still a failure.

### Acceptance checks, troubleshooting and FAQ

**Site acceptance.**

1. Record DevEUI, band, hardware and firmware, probe serial or lot, cable length and soil location.
2. Verify the five functional wires and isolate the green wire; confirm the gland, seal and caps.
3. Decode one full periodic frame and confirm all three channels and units.
4. Compare temperature and moisture with an independent field measurement; record the soil condition and depth.
5. Trip one threshold in a safe way and confirm the alarm and dismiss packets.
6. Store and retrieve a record; confirm the ten-byte history layout and timestamp.
7. Confirm the radio link at the final transceiver position with the probe buried and the enclosure closed.
8. Photograph the finished installation and record the backfill condition.

| Symptom                                   | Likely cause                                          | What to check                                                        |
| ----------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------- |
| Moisture reads 100 % or 0 %               | Probe in air, air gap or failed collection            | Check prong seating, soil contact, sensor wiring and `ffff` handling |
| Moisture drifts after rain or irrigation  | Soil settling, air pockets or salinity                | Check backfill, probe position and whether EC changed                |
| Conductivity is much higher than expected | Fertiliser, salinity or soil texture                  | Compare a field sample; the sensor is not a pore-water EC meter      |
| Temperature reads −40 °C                  | Probe disconnected or soil frozen                     | Check terminals, cable and the `ffff` failure sentinel               |
| Values are unstable                       | Loose terminal, cable strain or roots between prongs  | Re-terminate, add strain relief and inspect the probe                |
| No history records                        | Storage disabled or clock not set                     | Enable `ff 68`, sync time and retry a short query                    |
| Alarm repeats or never clears             | Reporting count, dismiss setting or threshold band    | Read back `ff 06`, `ff f2` and `ff f5`                               |
| Battery drains quickly                    | Short interval, retransmission, US915 SF10, cold soil | Review schedule, SF and temperature                                  |
| Transceiver has water inside              | Gland, seal, screw cap or cover orientation           | Dry it, replace seals and re-check the red arrow alignment           |

**Frequently asked questions.**

**Is the green wire a shield or ground?** No. The guide says it is not functional; cut it off or insulate it.

**Can the probe be buried horizontally and vertically?** Yes. Both methods are documented, provided the prongs are fully in undisturbed soil and the hole is backfilled to natural bulk density.

**Is the sensor IP68?** The soil probe is IP68. The transceiver is IP67.

**How long is the cable?** 2 m is the standard documented length. A longer run should be treated as an application-specific or custom item.

**Does it measure salinity directly?** It measures bulk soil electrical conductivity from 0 to 20,000 µS/cm. Converting EC to salinity requires a soil-specific interpretation.

**Can I disable temperature?** Yes, with `ff 18`. The guide gives `ff180101` and a mask example `ff180006`. Data collection settings do not change the history record layout.

**Why does the history record have four fields?** It carries timestamp, conductivity, temperature and moisture in one ten-byte record. Decode all four or the offsets will be wrong.

**Can I retrieve every stored record at once?** No. Storage holds up to 1,000 entries, but a range enquiry returns no more than 300 records per request.

![Milesight EM500-SMTC soil sensor](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-smtc/1-em500-smtc-1-small.png)

_The IP68 two-prong probe connects by a 2 m cable to the IP67 EM500 transceiver. Image: Milesight._ ![EM500-SMTC agriculture kit](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-smtc/5-agriculture-kit.png)

_A representative installation uses the probe fully inserted in undisturbed soil with the cable strain-relieved. Image: Milesight._ ![EM500-SMTC NFC configuration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-smtc/11-nfc-configuration-1.png)

_NFC commissioning is separate from the buried probe wiring and should be completed before backfilling. Image: Milesight._ ![EM500-SMTC wall mounting](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-smtc/14-wall-mounting.png)

_Keep the transceiver out of ponding and away from metal obstacles while leaving a service loop in the probe cable. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                               |
| --------------------------- | ---------------------------------------------------------------------------------- |
| EM500-SMTC product page     | https://www.milesight.com/iot/product/lorawan-sensor/em500-smtc                    |
| EM500-SMTC datasheet        | https://resource.milesight.com/milesight/iot/document/em500-smtc-datasheet-en.pdf  |
| EM500-SMTC user guide       | https://resource.milesight.com/milesight/iot/document/em500-smtc-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                    |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                           |
| Milesight support portal    | https://support.milesight-iot.com                                                  |

**Documented conflicts and gaps.**

1. **Green wire instruction.** The user guide states that the green wire is not functional and must be cut or insulated. A wiring diagram that shows a green conductor can therefore mislead an installer.
2. **History example arithmetic.** The guide's printed intermediate value for `01 01` is `101` rather than 257, although the displayed result, 25.7 °C, corresponds to 257. The bytes are consistent with a ten-byte history frame.
3. **Probe versus transceiver rating.** The probe is IP68 and the transceiver is IP67; a headline that calls the whole assembly IP68 would overstate the radio enclosure.
4. **Battery life is SF-dependent.** The datasheet gives about eight years for US915 SF10, while the headline says up to ten years. The US915 SF7 and EU868 SF7/SF10 cases remain ten years.
5. **Frequency list history.** The datasheet lists AS923-1/2/3/4, while the user-guide revision note records later addition of AS923-2/3/4. Confirm the actual regional variant.
6. **Not an SDI-12 interface.** No SDI-12 protocol is documented for the probe/transceiver connection.

### LoRaWAN network-server settings that matter

EM500-SMTC uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-SMTC user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM500-SMTC combines three soil measurements in one ten-byte history record and requires careful probe seating, backfill and cable strain relief. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The soil sensor's green wire is not functional: cut it off or insulate it. The probe is IP68, but the transceiver is IP67, and the fifty-millimetre prongs must be fully inserted into undisturbed soil.

### Commissioning the EM500-SMTC without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-CO2](milesight-em500-co2-sensor.md) · [EM500-SWL](milesight-em500-swl-submersible-level-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
