---
description: >-
  Milesight EM500-SWL submersible water level sensor guide covering ranges,
  vented-gauge installation, payload decoding, downlinks and commissioning.
keywords:
  - Milesight EM500-SWL
  - EM500-SWL
  - LoRaWAN water level sensor
  - submersible level sensor
  - hydrostatic level sensor
  - tank level monitoring
  - EM500-SWL payload
  - EM500-SWL decoder
  - EM500-SWL datasheet
  - EM500-SWL user guide
  - water tank level
  - river level monitoring
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - vented gauge sensor
---

# Milesight EM500-SWL Submersible Water Level Sensor: Ranges, Installation, Payload and Commissioning

{% hint style="info" %}
**The Milesight EM500-SWL is a vented-gauge submersible level sensor for tanks, reservoirs, rivers and wastewater. It pairs a stainless-steel IP68 probe with an IP67 LoRaWAN transceiver and is offered in 0–3 m, 0–5 m and 0–10 m ranges, with custom spans up to 200 m. Accuracy is ±0.5 % of full scale and resolution is 0.01 m. The essentials are matching probe range and cable length to the water column, clearing the sensing holes, fixing the cable against water shock, keeping the probe above sediment, and treating the output as depth rather than a computed tank volume.**
{% endhint %}

### What the EM500-SWL is — and what it is not

The **EM500-SWL** is a **vented-gauge hydrostatic level sensor**. A stainless-steel probe sits in the liquid and senses the pressure head above it; the cable vents the reference side to atmosphere. The probe sends depth to an EM500 transceiver, which reports depth in centimetres on LoRaWAN FPort 85. The transceiver can store and retransmit records, answer historical queries, alarm on depth thresholds and optionally act as a Milesight D2D controller.

This architecture works in water tanks, water-resource monitoring, ISO tanks, wastewater tanks and oil-storage tanks. The datasheet's standard liquid is **H2O**, with other liquids available as a customisation. That sentence matters: a level reading in diesel, brine, slurry or another liquid cannot be converted to a volume or mass without confirming that the probe and the pressure-to-depth calibration suit that liquid's density and chemistry.

**What it is not.**

* **Not a radar or ultrasonic non-contact sensor.** The probe is immersed. It must be compatible with the liquid and must not be allowed to sit in sediment.
* **Not a tank-volume calculator.** It reports depth in centimetres. Volume requires the tank's geometry and a site-specific level-to-volume table.
* **Not an IP68 radio.** The probe is IP68; the transceiver is IP67. The transceiver must stay out of flooding and above the local waterline.
* **Not a multi-liquid instrument by default.** H2O is the standard supported liquid; confirm customisation before use with oil, chemicals or slurries.
* **Not a laboratory pressure standard.** Accuracy is ±0.5 % of full scale, with a long-term stability statement of ≤±0.3 % FS/year. A 10 m probe therefore has a larger absolute error than a 3 m probe, and annual drift must be considered.
* **Not a device that can be pulled out by its cable.** The cable both suspends the probe and carries the vent and signal conductors. Support it separately and do not use it as a lifting rope.

### Range selection, box contents and purchasing snapshot

Select the smallest standard range that safely covers the maximum water column. A 10 m probe used on a 3 m tank carries the larger absolute uncertainty of its full scale and may sit unnecessarily deep. Confirm the range code on the probe and the order code on the carton.

| Item                    | Documented detail                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                   | EM500-SWL (LoRaWAN)                                                                                                                                                            |
| Standard ranges         | 0–3 m, 0–5 m or 0–10 m; custom up to 200 m                                                                                                                                     |
| Workbook row            | Row 43 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                |
| Workbook SKU            | `MIL-EM500-SWL15`                                                                                                                                                              |
| Workbook price snapshot | **€285.48 incl. VAT**                                                                                                                                                          |
| Packing list            | 1 × EM500 device with mounting bracket; 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN rail clip kit; 1 × quick guide; 1 × warranty card |
| Probe                   | Stainless steel 304, 130 × Φ27 mm; cable at least 1–1.5 m longer than the measuring range                                                                                      |
| Configuration           | NFC with ToolBox mobile app; internal USB Type-C with ToolBox PC software; downlink                                                                                            |
| Battery                 | 1 × ER34615, 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                  |
| Manufacturer resources  | EM500-SWL product page, datasheet and user guide                                                                                                                               |

The workbook's `MIL-EM500-SWL15` suffix does **not** map cleanly to the documented 3 m, 5 m or 10 m standard ranges. Treat it as a retailer SKU to verify, not as proof that the product is a 15 m custom probe.

### Specifications that drive the installation

| Parameter               | Documented value                                                                            | Design implication                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Pressure type           | Vented gauge                                                                                | The cable vent must remain open to atmosphere; a blocked or water-filled vent causes drift |
| Standard range          | 0–3 m, 0–5 m or 0–10 m                                                                      | Choose the closest range above the maximum expected depth                                  |
| Custom range            | Up to 200 m                                                                                 | A custom order needs its own accuracy, cable and process review                            |
| Supported liquid        | H2O standard; custom for other liquids                                                      | Confirm compatibility and density before deployment                                        |
| Accuracy                | ±0.5 % FS                                                                                   | At 10 m FS, 0.5 % is 50 mm; range selection directly changes absolute error                |
| Resolution              | 0.01 m                                                                                      | Payload reports whole centimetres, consistent with 0.01 m resolution                       |
| Long-term stability     | ≤±0.3 % FS/year                                                                             | Include annual drift in the maintenance plan                                               |
| Probe ingress           | IP68                                                                                        | Probe can be submerged; cable exit and connector still need protection                     |
| Transceiver ingress     | IP67                                                                                        | Keep the radio enclosure out of standing water                                             |
| Probe temperature       | −20 to +70 °C                                                                               | Do not exceed the probe's process temperature                                              |
| Transceiver temperature | −30 to +70 °C                                                                               | Keep the electronics within their own range                                                |
| Probe dimensions        | 130 × Φ27 mm, stainless steel 304                                                           | There is no separate process thread in the standard description                            |
| Cable                   | At least 1–1.5 m longer than the range                                                      | A 3 m range needs at least about 4–4.5 m of cable; a 10 m range at least 11–11.5 m         |
| Weight                  | Transceiver 328 g with battery and bracket; probe weight varies with cable length           | Support the cable at the wellhead or tank rim                                              |
| Battery life            | 10 years EU868 SF7 and SF10; 10 years US915 SF7; around 9 years US915 SF10 at 10 min, 25 °C | Confirm the installed band and SF; the US915 SF10 case is shorter                          |
| Approvals               | CE, FCC, ICASA, ISED, Telec; RoHS                                                           | Verify the exact band and any site requirements                                            |

### Electrical assembly and the pressure reference

The probe connects to an internal terminal block inside the transceiver. The documented terminal assignments are:

| Terminal | Wire  | Function     |
| -------- | ----- | ------------ |
| 1        | White | GND          |
| 2        | Red   | AIN          |
| 3        | —     | Not assigned |
| 4        | —     | Not assigned |
| 5        | —     | Not assigned |
| 6        | Black | VOUT = 12 V  |

Pass the cable through the waterproof connector, land the three functional conductors, tighten the gland and refit the seal, screw caps and cover. The black conductor supplies 12 V excitation, the red conductor is the analogue input, and the white conductor is ground. Do not extend the probe cable with an arbitrary splice: the vent path and the IP68 sealing are part of the measurement and protection system.

The term **vented gauge** is operational, not marketing. The probe measures the liquid head relative to atmospheric pressure, so the reference vent must communicate with the atmosphere without admitting water or blocking the vent. If the cable is kinked, corroded, trapped under a gasket or submerged at its open end, the reading can drift or become temperature-dependent. A sealed tank, pressurised vessel or vacuum service is outside the simple vented-gauge setup and needs a different engineering design.

### Local configuration, storage and alarms

Configuration is by NFC in ToolBox, by internal USB Type-C in ToolBox PC software, or by downlink. The internal button controls power and factory reset. The reporting interval is 1–1080 minutes, default 10 minutes; the collect interval must be shorter than the report interval. Enable data storage before attempting a history test, and synchronise time before trusting timestamps. ToolBox can export at most the last 14 days of stored records to a phone.

Numerical depth calibration is a signed offset in centimetres. It is added to the measurement before reporting. Use it only after confirming the probe's zero and a second known level; record why the offset exists. If the probe is moved, its cable is shortened, or the vent is disturbed, repeat the check.

The depth threshold can be disabled or set below, over, within or below-or-over. Thresholds use UINT16 centimetres, with bytes 2–3 as the minimum and bytes 4–5 as the maximum; bytes 6–9 are zero. Alarm report count is UINT16 in `ff f2`, and dismiss reporting is enabled with `ff f5 01` or disabled with `ff f5 00`.

### Uplink payload and worked decodes

Messages use channel/type/value groups with little-endian multibyte values.

| Channel | Type | Length | Meaning                      |
| ------- | ---- | ------ | ---------------------------- |
| `ff`    | `0b` | 1      | Power-on                     |
| `ff`    | `01` | 1      | Protocol version             |
| `ff`    | `09` | 2      | Hardware version             |
| `ff`    | `0a` | 2      | Software version             |
| `ff`    | `0f` | 1      | Device class                 |
| `ff`    | `16` | 8      | Serial number                |
| `ff`    | `1b` | 5      | Measuring range              |
| `01`    | `75` | 1      | Battery, percent             |
| `03`    | `77` | 2      | Depth, UINT16 centimetres    |
| `20`    | `ce` | 6      | History: timestamp and depth |

Collection failure is reported as `ffff`; an out-of-range reading is `fffd`. Both are status values and must be separated from valid depth before averaging a tank level.

**Basic information with range.** `ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00 ff1b1a05000000` reports protocol V1, serial `6136c40091605408`, hardware V2.0, software V1.1 and Class A. The trailing `ff 1b 1a 05 00 00 00` is the measuring-range record: the maximum is `05 00` → **5 m**, and the minimum is `00 00` → **0 m**.

**Periodic depth.** `03770200` is channel `03`, type `77`, value `02 00` → `0x0002` = **2 cm** (0.02 m). This is a real low-end reading, not a failure; `ffff` would be failure.

**Battery.** `017564` = 100 %; `017501` = 1 %, the low-battery alarm.

**History.** `20ce 0d755b63 0200` decodes the timestamp `0d 75 5b 63` to `0x635b750d` = **1,666,938,125 s** and the depth `02 00` to **2 cm**.

**Threshold alarm.** `03770200` can also be a threshold alarm or dismiss report: it has the same shape as the periodic depth frame. The server must use alarm metadata or the surrounding event to tell a threshold report from a periodic report when both carry the same bytes.

### Downlinks, calibration and historical queries

The downlink port is 85. The general commands are:

| Action                  | Downlink                 | Decode                                               |
| ----------------------- | ------------------------ | ---------------------------------------------------- |
| Reboot                  | `ff10ff`                 | Channel `ff`, type `10`, value `ff`                  |
| Collect interval 20 min | `ff02b004`               | 1200 s                                               |
| Report interval 20 min  | `ff03b004`               | 1200 s                                               |
| UTC−2                   | `ff17ecff`               | Signed −20 ÷ 10                                      |
| Depth calibration −3 cm | `fff10601fdff`           | Select depth `06`, enable, `fd ff` = −3 cm           |
| Depth below 1 m         | `ff06496400000000000000` | `49` below; minimum `64 00` → 100 cm; bytes 6–9 zero |

The threshold mask uses byte 1 `08` disable, `49` below, `4a` over, `4b` within or `4c` below-or-over. Bytes 2–3 are the minimum UINT16 centimetres, bytes 4–5 the maximum, and bytes 6–9 are zero. The example `ff06496400000000000000` means "alarm when depth is below 100 cm", not "alarm when the tank volume is below 1 m³".

Historical enquiry uses `fd 6b` with a 4-byte Unix timestamp for a point, `fd 6c` with start and end 4-byte timestamps for a range, and `fd 6d ff` to stop. The reply begins `fc 6b` or `fc 6c` and returns `00` success, `01` invalid time/range or `02` no data. Storage must be enabled and the device clock set. A range reply is limited to 300 records; a point query returns the record closest to the requested time within the reporting interval.

The guide's range example is `fd6c 64735b63 7c885b63`: start `0x635b7364` = 1,666,937,700 s and end `0x635b887c` = 1,666,943,100 s. The reply `fc6c00` reports success, followed by `20ce 0d755b63 0200`, which decodes to 2 cm at 1,666,938,125 s. Confirm timestamps are interpreted as UTC on the server and then converted for display.

### Probe installation in tanks, wells and open water

The probe must be installed vertically, close to the bottom of the tank or pond, with the sensing end below the minimum level to be measured and above the maximum expected sediment line. Before lowering it:

* Check that the maximum liquid pressure does not exceed the selected range.
* Keep the probe away from the liquid inlet and outlet, where pressure pulses and turbulence corrupt the head.
* If sediment is thick, suspend the probe above it rather than letting the probe bury itself.
* Keep the sensing holes clear; mud, biofilm, rags or debris block the pressure path.
* Wrap or clamp the cable around a pole or bracket so water shock and gravity cannot separate the probe from the transceiver.
* In outdoor installations, check lightning and surge protection for both the probe cable and the radio.

In a well, sump or other turbulent location, the guide recommends a straight protective pipe that is not bent, with several holes at different heights so water can flow in and hydrodynamic pressure can equalise. The cable should be supported at the wellhead and kept clear of the pipe edge. Do not close the transceiver in a sealed metal box or place it where water can collect; the guide also says to keep the transceiver away from metal obstacles and out of a closed environment.

Leave a service loop and a drip loop. Label the cable at the transceiver end with the probe range and installation depth. If the tank is cleaned, drained or altered, check that the zero has not shifted and that sediment has not entered the holes.

### Site acceptance, troubleshooting and FAQ

**Site acceptance.**

1. Record DevEUI, band, firmware, probe range code, cable length and the tank or well datum.
2. Confirm all three conductors, the gland, cover seal and cable support before lowering the probe.
3. Read the measuring-range frame and confirm that it matches the probe label.
4. Decode one depth frame; compare it with a dip tape or independent level reference and record any offset.
5. Raise and lower the level safely, or use a controlled test head, and confirm the direction and scale.
6. Set one threshold, trip it and clear it; confirm the alarm, dismiss and reporting-count behaviour.
7. Store and retrieve a historical record and confirm the timestamp.
8. Confirm radio link quality at the transceiver's final position with the probe submerged.

| Symptom                                    | Likely cause                                              | What to check                                                                       |
| ------------------------------------------ | --------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Depth reads near zero at all levels        | Vent blocked, probe buried, holes blocked or wiring fault | Check the vent, sensing holes, terminals and probe range                            |
| Reading drifts with temperature            | Vent or cable reference compromised                       | Check for water in the vent, a kink or a damaged cable                              |
| Reading follows tank mixing or pump pulses | Probe near inlet/outlet or turbulence                     | Move the probe, use a perforated straight stilling pipe and check the cable support |
| Depth reads `ffff`                         | Collection failure                                        | Check excitation, AIN, cable continuity and probe damage                            |
| Depth reads `fffd`                         | Probe over range or configured span mismatch              | Compare the label, range frame and actual water column                              |
| Level is correct but volume is wrong       | Tank geometry conversion                                  | Recalculate the level-to-volume table; the sensor reports depth only                |
| History timestamps are wrong               | Clock or time-zone handling                               | Sync the device and display timestamps consistently                                 |
| Query returns `02`                         | No stored record in the window                            | Enable storage, set the clock and widen the query                                   |
| Battery life is shorter than stated        | Short interval, US915 SF10, retries, cold                 | Review the schedule and radio plan                                                  |
| Water inside transceiver                   | Gland, seal or cover mis-assembly                         | Dry, reseal and check the cable entry                                               |

**Frequently asked questions.**

**What does the sensor report in the payload?** Depth in centimetres, not metres and not volume. The two-byte value is little-endian UINT16.

**Can I use it in oil or another liquid?** H2O is the standard supported liquid; other liquids are custom. Confirm material and density compatibility before ordering.

**Why must the cable be longer than the range?** The datasheet requires at least 1–1.5 m more cable than the measuring range so that the probe can be suspended and connected above the maximum level.

**Can I extend the probe cable myself?** Do not assume so. The cable carries the vent path and is part of the IP68 assembly; an arbitrary splice can invalidate both.

**Can the transceiver go under water?** No. The probe is IP68; the transceiver is IP67 and should stay out of standing water.

**Does it measure temperature?** No process-temperature channel is listed for this model. The transceiver has its own operating range, and the probe has a separate −20 to +70 °C range.

**Can it trigger a local device without a gateway?** The supplied datasheet and user guide do not list Milesight D2D support for EM500-SWL, unlike EM500-UDL, PT100 and SMTC. Do not assume D2D from the EM500 family name.

**How many records can I retrieve?** Up to 1,000 are stored; a range enquiry returns no more than 300 records.

![Milesight EM500-SWL submersible level sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-swl/em500-swl-submersible-water-level-sensor-1-small.png)

_The IP68 stainless-steel probe measures hydrostatic head and sends depth to the EM500 transceiver. Image: Milesight._ ![EM500-SWL customizable measurement range](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-swl/em500-swl-submersible-water-level-sensor-customizable-measurement-range-1.jpg)

_Select the 3 m, 5 m or 10 m range closest to the maximum water column; custom ranges up to 200 m exist. Image: Milesight._ ![EM500-SWL NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-swl/em500-swl-submersible-water-level-sensor-nfc-1.png)

_Configure the transceiver before lowering the probe and confirm the measuring-range frame after joining. Image: Milesight._ ![EM500-SWL wall mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-swl/em500-swl-submersible-water-level-sensor-wall-mounting.png)

_Support the cable at the tank or wellhead and keep the transceiver outside standing water. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| EM500-SWL product page      | https://www.milesight.com/iot/product/lorawan-sensor/em500-swl                    |
| EM500-SWL datasheet         | https://resource.milesight.com/milesight/iot/document/em500-swl-datasheet-en.pdf  |
| EM500-SWL user guide        | https://resource.milesight.com/milesight/iot/document/em500-swl-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                   |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                          |
| Milesight support portal    | https://support.milesight-iot.com                                                 |

**Documented conflicts and gaps.**

1. **Probe naming.** The user guide's hardware diagram calls the submersible element a "Pipe Sensor", while the datasheet and product description call it a Level Sensor. The terminal block in the same guide has three functional wires.
2. **Workbook SKU versus standard ranges.** `MIL-EM500-SWL15` does not correspond to the documented 3 m, 5 m or 10 m ranges. Verify the actual range code and cable length before ordering.
3. **Absolute accuracy depends on full scale.** ±0.5 % FS is 15 mm at 3 m, 25 mm at 5 m and 50 mm at 10 m. A single "±0.5 %" statement can hide the range in a purchasing comparison.
4. **Battery life depends on region and SF.** The US915 SF10 case is around nine years, not ten, at the same nominal interval and temperature.
5. **Frequency list history.** The datasheet lists AS923-1/2/3/4, while the user-guide revision note records later addition of AS923-2/3/4. Confirm the actual regional variant.
6. **No D2D claim.** Unlike several other EM500 models, EM500-SWL is not listed with Milesight D2D in the supplied official documents.

### LoRaWAN network-server settings that matter

EM500-SWL uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-SWL user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM500-SWL reports depth in centimetres from an immersed vented-gauge probe; level, volume and freeboard are site calculations rather than payload fields. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The EM500-SWL is a vented-gauge probe: its cable reference must remain open to atmosphere, and standard support is for H2O. Select the smallest range above the maximum water column because the accuracy is ±0.5 % of full scale.

### Commissioning the EM500-SWL without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-UDL](milesight-em500-udl-ultrasonic-distance-sensor.md) · [EM500-PP](milesight-em500-pp-pressure-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
