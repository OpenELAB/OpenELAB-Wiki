---
description: >-
  Milesight EM500-UDL ultrasonic distance and level sensor guide covering
  variants, installation, payload decoding, downlinks, alarms and commissioning.
keywords:
  - Milesight EM500-UDL
  - EM500-UDL
  - LoRaWAN ultrasonic sensor
  - ultrasonic distance sensor
  - non-contact level sensor
  - tank level monitoring
  - EM500-UDL payload
  - EM500-UDL decoder
  - EM500-UDL datasheet
  - EM500-UDL user guide
  - W050 W100 C050 C100
  - ultrasonic level monitoring
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - distance shift alarm
---

# Milesight EM500-UDL Ultrasonic Distance and Level Sensor: Variants, Installation, Payload and Commis

{% hint style="info" %}
**The Milesight EM500-UDL is a non-contact ultrasonic distance sensor for tanks, sumps, channels and outdoor level monitoring. Four variants cover 0.25–5 m or 0.25–10 m in the C-series and 0.3–5 m or 0.5–10 m in the W-series, with 1 mm resolution. The enclosure is IP67 and the battery life figure is ten years at a 10-minute interval and 25 °C. The design-critical points are the difference between distance and computed level, a clear vertical acoustic path, the C-versus-W temperature and accuracy specifications, and a documented alarm example whose millimetre values lie outside the 10 m maximum range.**
{% endhint %}

### What the EM500-UDL is — and what it is not

The **Milesight EM500-UDL** measures the distance from its ultrasonic face to an object or liquid surface. It is mounted above the target and transmits the distance on LoRaWAN FPort 85. In a tank, the sensor reports **distance from the sensor to the surface**; a full or empty level is a derived quantity that needs the mounting datum, the tank geometry and the desired zero point.

The sensor is intended for object-distance and liquid-level monitoring in harsh outdoor environments. It is non-contact, so it suits dirty, corrosive or awkward liquids better than an immersed probe, provided the acoustic path is clear and the target surface returns an echo. It is not a radar: dust, foam, steam, winds, condensation on the transducer and the shape of the vessel can all degrade the echo.

**What it is not.**

* **Not a tank-volume meter.** It reports distance in millimetres. Volume requires a level-to-volume conversion for the actual tank.
* **Not a level sensor with a fixed orientation.** It must sit vertically on top of the target with a clear path. A tilted sensor measures a diagonal distance.
* **Not a single specification across four variants.** C050, C100, W050 and W100 differ in range, temperature range, colour, weight and accuracy.
* **Not suitable for every vapour or foam.** Condensation, heavy steam, foam, floating debris and very absorbent or angled surfaces can attenuate or scatter the echo. The guide does not certify the sensor for a particular chemical or vapour.
* **Not an IP67 immersion device.** The electronics enclosure is IP67, but it is mounted above the liquid and is not intended to be submerged.
* **Not a substitute for a safety instrumented system.** A single ultrasonic reading is not a certified overfill protection loop. Independent high-level protection may be required by the site's risk assessment.
* **Not a guaranteed 10-year battery for every schedule.** Ten years is the published 10-minute, 25 °C laboratory case; short intervals, retries, temperature and radio conditions change it.

### Variants, order codes and box contents

| Variant | Range     | Accuracy                                 | Operating temperature | Colour / weight                              |
| ------- | --------- | ---------------------------------------- | --------------------- | -------------------------------------------- |
| W050    | 0.3–5 m   | ±1 % FS                                  | −30 to +65 °C         | Grey, 370.4 g with battery and bracket       |
| W100    | 0.5–10 m  | ±1 % FS                                  | −30 to +65 °C         | Grey, 370.4 g with battery and bracket       |
| C050    | 0.25–5 m  | ±(1 + 0.3 % × S) cm, where S is distance | −15 to +60 °C         | Black grey, 362.7 g with battery and bracket |
| C100    | 0.25–10 m | ±(1 + 0.3 % × S) cm, where S is distance | −15 to +60 °C         | Black grey, 362.7 g with battery and bracket |

The C-series therefore offers a shorter minimum range and a distance-dependent accuracy figure, but a narrower temperature window and a lower maximum temperature. The W-series gives a simple percentage-of-full-scale figure and a wider temperature span. Do not use one variant's accuracy or temperature figure for another.

| Item                    | Documented detail                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                   | EM500-UDL (LoRaWAN)                                                                                                                                                            |
| Workbook row            | Row 44 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                |
| Workbook SKU            | Not present in the captured listing                                                                                                                                            |
| Workbook price snapshot | **€289.05 incl. VAT**                                                                                                                                                          |
| Packing list            | 1 × EM500 device with mounting bracket; 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN rail clip kit; 1 × quick guide; 1 × warranty card |
| Configuration           | NFC with ToolBox mobile app; internal USB Type-C with ToolBox PC software; downlink                                                                                            |
| Battery                 | 1 × ER34615, 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                  |
| Manufacturer resources  | EM500-UDL product page, datasheet and user guide                                                                                                                               |

The workbook captures a generic EM500-UDL listing and does not prove which of the four variants is supplied. Confirm the suffix, band and cable-free mounting accessories on the order.

### Specifications that drive the design

| Parameter             | Documented value                                                                    | Practical consequence                                          |
| --------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Measurement principle | Ultrasonic, non-contact                                                             | Clear air path and a suitable target surface are essential     |
| Resolution            | 1 mm                                                                                | Payload distance is UINT16 millimetres                         |
| Enclosure             | ABS + PC, IP67, 156.1 × 71 × 69.5 mm                                                | Protected electronics; not an immersion sensor                 |
| Humidity              | 0–80 %, non-condensing                                                              | Condensation on the transducer can prevent an echo             |
| Battery               | 1 × ER34615, 19,000 mAh                                                             | Ten-year figure is 10 min, 25 °C                               |
| Reporting interval    | 1–1080 min, default 10 min                                                          | Shorter reporting reduces battery life                         |
| Storage               | 1,000 entries                                                                       | History query returns no more than 300 records per range       |
| Alarms                | Threshold, change/shift alarm                                                       | The change alarm uses a distance-shift value, not a percentage |
| Local control         | Milesight D2D controller                                                            | Default D2D key `5572404C696E6B4C6F52613230313823`             |
| Approvals             | CE, FCC, ISED, Telec, LoRaWAN Certified; EMC, EMS, radio and safety standards; RoHS | Confirm the regional model and site EMC environment            |
| Mounting              | Wall, pole or DIN rail for the transceiver                                          | The acoustic face must point perpendicularly at the target     |

The device dimensions include the transducer face and mounting bracket. Keep the face clear of the enclosure, bracket, wall and any lip that could reflect an early echo. The beam patterns in the datasheet are typical patterns for a 30 cm target; they are not a guarantee for every surface or vessel.

### Installing for a reliable echo

Mount the device vertically above the target with a clear acoustic path. The user guide gives four placement rules:

1. Keep the sensor more than 30 cm from the side wall, with no internal obstruction that blocks the ultrasonic signal (Position 1).
2. Position 2 is the guide's ideal location.
3. Do not place it in the centre of an arched or circular tank top, because multiple echoes can result (Position 3).
4. Do not place it above the container inlet orifice (Position 4).

The sensor also needs to be above the maximum fill level by at least the documented minimum measuring distance for the chosen variant: 0.25 m for C050/C100, 0.3 m for W050 or 0.5 m for W100. Check the actual maximum level plus foam or wave allowance. A sensor mounted at exactly 0.25 m above the full surface may be at the edge of its specified range when a wave rises.

Keep the transceiver away from metal objects and obstacles, and mount it where it will not be flooded or spray-washed. A metal bracket directly in front of the transducer or a tight metal enclosure can create echoes and detune the radio. The document's 30 cm side-wall rule applies to the acoustic path, not just to radio reception.

For an open channel or river, the sensor needs a stable mounting bridge and a clear view of the water surface. Wind, floating weed, foam and heavy rain can interrupt the echo. For a tank with an agitator, consider a stilling well or a quieter location away from the inlet and impeller. Do not install the acoustic face where condensation drips across it.

### Local configuration, storage and alarms

Configure through NFC in ToolBox, through the internal USB Type-C port in ToolBox PC software, or by downlink. The internal button controls power and factory reset. Set the reporting interval in minutes, from 1 to 1080, with a default of 10. Keep the collect interval shorter than the report interval. Before a history test, enable data storage and synchronise the device time. ToolBox can export at most the last 14 days of stored data to a phone.

Distance calibration is a signed offset in millimetres. The device adds it before reporting. Use a known target distance and, where a level is computed, write down the mounting datum and the sign convention. A clean reference is more useful than an arbitrary offset applied to make a dashboard look right.

The **distance threshold alarm** is disabled or set below, over, within or below-or-over, using UINT16 millimetres. The **distance shifts alarm** detects a change in distance between collections; it uses a separate command selector and is not the same as a simple high/low threshold. The alarm report count and dismiss report can be configured. If an alarm repeats, check whether the repetition is the configured count, a retransmission, or a new threshold crossing.

### Uplink payload and worked decodes

Messages use channel/type/value groups. Multibyte values are little-endian.

| Channel | Type | Length | Meaning                         |
| ------- | ---- | ------ | ------------------------------- |
| `ff`    | `0b` | 1      | Power-on                        |
| `ff`    | `01` | 1      | Protocol version                |
| `ff`    | `09` | 2      | Hardware version                |
| `ff`    | `0a` | 2      | Software version                |
| `ff`    | `0f` | 1      | Device class; `00` = Class A    |
| `ff`    | `16` | 8      | Serial number                   |
| `ff`    | `1b` | 5      | Measuring range                 |
| `01`    | `75` | 1      | Battery, percent                |
| `03`    | `82` | 2      | Distance, UINT16 millimetres    |
| `83`    | `e9` | 5      | Distance-shift alarm            |
| `20`    | `ce` | 6      | History: timestamp and distance |

Collection failure is `ffff`; an out-of-range value is `fffd`. Neither is a valid distance. Use them to set a quality flag before a dashboard computes level or volume.

**Basic information.** `ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00` reports power-on, protocol V1, serial `6136c40091605408`, hardware V2.0, software V1.1 and Class A. If a range record `ff 1b` is present, it contains a marker plus the maximum and minimum range in the model-specific units.

**Periodic distance.** `0382f401` is channel `03`, type `82`, value `f4 01` → `0x01f4` = **500 mm** (0.50 m).

**Battery.** `017564` = 100 %; `017501` = 1 %, the low-battery alarm.

**History.** `20ce 0d755b63 f401` decodes the timestamp `0d 75 5b 63` to `0x635b750d` = **1,666,938,125 s** and `f4 01` to **500 mm**.

**Distance-shift alarm.** The guide's example is `83e9467d206c02`:

* `83 e9` is the alarm channel and type.
* `46 7d` → little-endian `0x7d46` = **32,070 mm**.
* `20 6c` → little-endian `0x6c20` = **27,680 mm**.
* `02` is the mutation-alarm marker.

The documented worked line prints the second conversion as `20 6c => 2c 60 => 27680mm`, which is an internal byte-order typo: `0x6c20` is 27,680, while `0x2c60` would be 11,360. More importantly, **both values are above the 10 m maximum range of any standard EM500-UDL variant**. This is therefore a documentation example that cannot describe a normal in-range measurement; verify decoder handling and the firmware's range behaviour before using it as an acceptance vector. The correct safe interpretation is to flag the example as an official-source inconsistency, not to copy it into a production test.

### Downlinks, thresholds, D2D and history

The downlink port is 85. The general commands are:

| Action                     | Downlink                 | Decode                                                |
| -------------------------- | ------------------------ | ----------------------------------------------------- |
| Reboot                     | `ff10ff`                 | Channel `ff`, type `10`, value `ff`                   |
| Collect interval 20 min    | `ff02b004`               | 1200 s                                                |
| Report interval 20 min     | `ff03b004`               | 1200 s                                                |
| UTC−2                      | `ff17ecff`               | Signed −20 ÷ 10                                       |
| Distance calibration −3 mm | `fff10201fdff`           | Select distance `02`, enable, `fd ff` = −3 mm         |
| Distance below 1 m         | `ff0649e803000000000000` | `49` below; minimum `e8 03` → 1000 mm; bytes 6–9 zero |

The distance-threshold table uses byte 1 `08` disable, `49` below, `4a` over, `4b` within and `4c` below-or-over. Bytes 2–3 are the minimum UINT16 millimetres, bytes 4–5 the maximum, and bytes 6–9 are zero.

The distance-shifts alarm uses a different `ff 06` layout: byte 1 is `15` disable or `55` enable, bytes 2–3 are `0000`, bytes 4–5 are the mutation threshold in UINT16 millimetres, and bytes 6–9 are zero. It is a real change alarm, not a second high/low threshold.

Milesight D2D lets the sensor send a two-byte command to an agent device without a gateway. Configure RX2, enable the threshold, set a shared key and enable a status. The `ff 96` status codes are `01` distance threshold triggered, `02` distance threshold released and `03` distance shift threshold. The key downlink `ff 35` writes the first 16 hex digits and fixes the last 16 digits to zero; the guide's key example is `12345678123456780000000000000000`. The example `ff960101001001000000` enables status `01`, enables D2D, disables the LoRa uplink and sends D2D command `10 01` (shown as `0110` in the two-byte convention). If the LoRa uplink is disabled, the gateway does not receive the matching alarm.

History enquiry uses `fd 6b` with a 4-byte point timestamp, `fd 6c` with start and end timestamps, and `fd 6d ff` to stop. `fc 6b` or `fc 6c` replies with `00` success, `01` invalid time/range or `02` no data. Enable storage and set the clock first. A range returns at most 300 records; a point query finds the record closest to the requested time within the reporting interval.

### Computing level without confusing it with distance

The sensor measures the distance from its acoustic datum to the target. A tank level is a separate calculation. Define the datum before ordering:

* **Distance to surface:** the direct `03 82` value.
* **Level from a bottom datum:** the vertical distance from the sensor face to the bottom, minus the reported distance to the surface. Check the physical zero and the sensor's minimum blind distance.
* **Volume:** apply the tank's level-to-volume table. A vertical cylinder, horizontal cylinder and irregular tank each need their own geometry; the sensor does not know the shape.
* **Freeboard:** distance from the sensor datum to the maximum permitted level, often more useful for overfill alarms than a raw level.

Put the mounting datum, units, sign convention and tank geometry in the asset record and on the dashboard. A common commissioning failure is a correct 500 mm distance shown as "0.5 m level" when the tank is nearly full. Label the raw point as **distance** and the computed point as **level**, with the formula visible in the data pipeline.

### Site acceptance, troubleshooting and FAQ

**Site acceptance.**

1. Record DevEUI, band, hardware and firmware, variant suffix, mounting height and target datum.
2. Confirm the target is within the variant's minimum and maximum range, including foam and wave allowance.
3. Confirm the vertical alignment, side-wall clearance, absence of inlet disturbance and clear transducer face.
4. Decode a periodic frame and compare the millimetre distance with a tape, ruler or independent level reference.
5. Verify the level formula and volume conversion against a known fill.
6. Exercise a threshold and, if used, a distance-shift alarm; verify the dismiss and report-count behaviour.
7. Store and retrieve a record; confirm the timestamp and distance offset.
8. Check RSSI and SNR at the final mounting point, then repeat after the cover and gland are closed.

| Symptom                                | Likely cause                                                        | What to check                                                                       |
| -------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| No echo or `ffff`                      | Condensation, foam, obstruction, target outside range or bad wiring | Clean the face, check alignment, clear the beam and verify the battery and mounting |
| Reading jumps between two distances    | Multiple echoes from tank walls, arches or inlet                    | Move away from the wall and arched centre; check the 30 cm side clearance           |
| Reading is consistently short or long  | Wrong datum, target surface or calibration offset                   | Measure with a tape and check the mounting height and offset sign                   |
| Reading changes with wind or agitation | Unstable surface                                                    | Use a stilling well or a quieter location and increase filtering                    |
| Level is inverted in the dashboard     | Distance and level were confused                                    | Recompute with the sensor-to-bottom datum minus distance                            |
| Distance-shift alarm keeps firing      | Threshold too small, ripples or repeated echo changes               | Review the shift threshold and surface stability                                    |
| D2D agent does not respond             | Key, RX2, status, command or LoRa-uplink setting mismatch           | Read back `ff 35`, `ff 84`, `ff 96` and the agent configuration                     |
| History query returns `02`             | Storage off or no record in the window                              | Enable storage, sync time and widen the query                                       |
| Battery life is below ten years        | Short report interval, retries, cold temperature or poor link       | Review reporting, radio plan and battery temperature                                |

**Frequently asked questions.**

**What does the 03 82 value mean?** It is the measured distance to the target in millimetres, UINT16 little-endian. It is not automatically tank level.

**Which variant should I choose, C or W?** Choose by range, minimum distance, temperature and accuracy. C has a shorter minimum range and a formula-based accuracy, while W has a wider temperature span and a percentage-of-FS accuracy. Verify the actual liquid and ambient conditions.

**Can it measure through steam or heavy foam?** That is not guaranteed. Steam, foam, condensation and very irregular surfaces can attenuate or scatter ultrasound; the guide's installation rules exist to protect the acoustic path.

**Can I mount it on a metal tank roof?** Mount it on a suitable bracket with a clear vertical view; keep it away from side walls, obstructions and the centre of an arched top. Confirm radio coverage separately.

**Is the 10-year life guaranteed?** No. It is a laboratory estimate at a 10-minute interval and 25 °C. Reporting frequency, retransmission, temperature and radio conditions change it.

**Can it trigger a local actuator?** Yes, as a Milesight D2D controller when configured with a matching agent and key. It is not a hard-wired safety output.

**Why does the guide's distance-shift example exceed 10 m?** The example reports 32,070 mm and 27,680 mm, both outside the maximum standard range. Treat it as a source inconsistency and validate the decoder and firmware separately.

**Can I retrieve more than 300 records in one query?** No. Storage holds 1,000 entries, but a range reply is limited to 300 records.

![Milesight EM500-UDL ultrasonic distance sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-udl/em500-udl-ultra-distance-level-sensor-1-small.png)

_The EM500-UDL measures distance from its acoustic face and reports millimetres on FPort 85. Image: Milesight._ ![EM500-UDL application scenario](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-udl/em500-udl-ultra-distance-level-sensor-application-scenario-3.jpg)

_A clear vertical path and a suitable target surface are more important than a high transmit setting. Image: Milesight._ ![EM500-UDL configuration illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-udl/em500-udl-ultra-distance-level-sensor-configuration-1.png)

_Commission the variant, reporting interval, calibration and alarm thresholds before final mounting. Image: Milesight._ ![EM500-UDL wall mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-udl/em500-udl-ultra-distance-level-sensor-installation-wall.png)

_Keep the face perpendicular to the target, at least 30 cm from side walls and clear of inlet turbulence. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| EM500-UDL product page      | https://www.milesight.com/iot/product/lorawan-sensor/em500-udl                    |
| EM500-UDL datasheet         | https://resource.milesight.com/milesight/iot/document/em500-udl-datasheet-en.pdf  |
| EM500-UDL user guide        | https://resource.milesight.com/milesight/iot/document/em500-udl-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                   |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                          |
| Milesight support portal    | https://support.milesight-iot.com                                                 |

**Documented conflicts and gaps.**

1. **Distance-shift example typo and range error.** `20 6c` is printed as `2c 60` in the conversion line, while the stated 27,680 mm is the correct little-endian value of `0x6c20`. The two reported distances, 32,070 mm and 27,680 mm, are both above the 10 m maximum range of the standard variants.
2. **C versus W specifications.** Range, accuracy, temperature and weight differ by variant. A single product-level accuracy claim is not sufficient for a quotation.
3. **Minimum range depends on variant.** C050/C100 start at 0.25 m, W050 at 0.3 m and W100 at 0.5 m. Mounting clearance must use the selected variant.
4. **Frequency list history.** The datasheet lists AS923-1/2/3/4, while the user-guide revision note records later addition of AS923-2/3/4. Confirm the exact regional build.
5. **D2D byte presentation.** The guide writes the example D2D command as `0110` in the two-byte presentation, while the actual bytes in the downlink are `10 01`. Decode by position and length, not by visual hex order.
6. **Distance is not level.** The official payload field is distance. Any level, depth, volume or freeboard is a site calculation.

### LoRaWAN network-server settings that matter

EM500-UDL uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-UDL user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM500-UDL is a non-contact ultrasonic distance sensor whose reading becomes level only after applying a documented tank datum and geometry. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The payload field is distance in millimetres, not tank level or volume. Check the selected C050/C100/W050/W100 variant: minimum range, accuracy and operating temperature differ, and the guide's distance-shift example exceeds the standard 10 m maximum.

### Commissioning the EM500-UDL without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM400-UDL](milesight-em400-udl-ultrasonic-distance-sensor.md) · [EM410-RDL](milesight-em410-rdl-radar-distance-sensor.md) · [EM500-SWL](milesight-em500-swl-submersible-level-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
