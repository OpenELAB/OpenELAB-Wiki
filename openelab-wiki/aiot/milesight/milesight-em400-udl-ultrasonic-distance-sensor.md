---
description: >-
  Milesight EM400-UDL LoRaWAN ultrasonic distance sensor guide covering
  variants, installation, payload decoding, downlinks, troubleshooting and
  official sources.
keywords:
  - Milesight EM400-UDL
  - EM400-UDL
  - LoRaWAN ultrasonic sensor
  - ultrasonic level sensor
  - distance sensor
  - tank level monitoring
  - LoRaWAN tank level
  - EM400-UDL payload
  - EM400-UDL decoder
  - EM400-UDL datasheet
  - EM400-UDL user guide
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - IoT level monitoring
  - ultrasonic distance decoder
---

# Milesight EM400-UDL LoRaWAN Ultrasonic Distance Sensor: Probe Selection, Installation, Payload and C

{% hint style="info" %}
**The Milesight EM400-UDL is a non-contact ultrasonic distance and level sensor with a built-in NTC temperature sensor and three-axis accelerometer. It is available with C100, W050 and W100 probes spanning 25–1000 cm, runs up to a decade from two 9000 mAh ER26500 batteries and reports over LoRaWAN Class A or an NB-IoT/Cat-M variant. The most important design checks are probe range, water-surface behaviour, the 30 cm side-wall clearance, the 20° tilt switch and the difference between the datasheet's 25–800 cm accuracy footnote and its 1000 cm C100 range.**
{% endhint %}

### What the EM400-UDL is — and what it is not

The **Milesight EM400-UDL** measures the distance from a downward-facing ultrasonic transducer to a liquid or solid surface. A short pulse leaves the transducer, reflects from the target and returns; elapsed time and temperature compensation produce a millimetre-resolution distance. The unit also reports its internal NTC temperature and whether its three-axis accelerometer detects a horizontal offset of **20° or more**. That combination suits tank fill-level monitoring, flood or water-level observation, boiler-expansion checks and other non-contact ranging tasks in static or slow-moving water.

The EM400-UDL is deliberately simple. It reports raw distance in **millimetres**, not a calibrated tank volume, and it has no pressure transducer, flow channel, valve control or pump algorithm. If a site needs a percentage of tank capacity, the integration layer must know the vessel geometry and the sensor's reference plane. If the task is a sanitary liquid with foam, condensation or a narrow access throat, ultrasonic ranging may be unreliable; a 60 GHz radar sensor such as the EM410-RDL is a different tool for those conditions.

**What it is not.**

* **Not a contact level probe.** The sensor looks through air. Foam, mist, steam, strong wind, a floating obstruction or a rising influent stream can create a false echo.
* **Not a tank-volume calculator.** The payload is millimetres from the device face to the echo surface. Tank dimensions, dead volume, overflow geometry and density belong in the supervisory system.
* **Not a universal 10 m instrument.** The **C100** and **W100** reach 1000 cm, while **W050** stops at 500 cm and the **C100** begins at 25 cm. Select the probe from the actual near and far distances, not from one headline number.
* **Not a leak detector.** It can observe a rising water surface, but it cannot distinguish a leak from rain, process fill or a deliberately rising tank.
* **Not a flow meter.** Moving water can return a weak or unstable echo, especially when the surface is aerated. Milesight describes static or slow-flowing applications.
* **Not an intrinsically safe device just because it is battery powered.** The LoRaWAN datasheet lists CE and FCC, not an ATEX or IECEx rating. A hazardous-area installation needs the certification of the exact ordered variant.

### Order codes, box contents and the purchasing snapshot

| Item                       | Documented detail                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Models                     | EM400-UDL with **C100**, **W050** or **W100** ultrasonic probe                                                          |
| Radio variants             | LoRaWAN and NB-IoT/Cat-M versions; this guide focuses on the LoRaWAN version                                            |
| LoRaWAN bands              | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                   |
| Workbook row               | Row 35 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                         |
| Workbook SKU               | `MIL-EM400-UDL-868M-C050`                                                                                               |
| Workbook price snapshot    | **€278.34 incl. VAT**, for the listed retailer configuration                                                            |
| Packing list               | 1 × EM400-UDL device; 2 × mounting kits; 1 × warranty card; 1 × quick guide                                             |
| Typical accessories needed | Two M4 mounting screws and wall plugs for the documented flat-surface mounting method                                   |
| Configuration              | NFC through Milesight ToolBox; LoRaWAN downlinks; USB is not documented for this model                                  |
| Battery                    | 2 × 9000 mAh ER26500 Li-SOCl₂, replaceable                                                                              |
| Manufacturer resources     | [EM400-UDL product page](https://www.milesight.com/iot/product/lorawan-sensor/em400-udl), user guide V1.1 and datasheet |

The workbook order code includes `C050`, but the official datasheet names the ultrasonic probes **C100**, **W050** and **W100**. Confirm the delivered probe code, beam width, range, housing colour and frequency band in writing before purchase. The price is a dated retail snapshot, not a quotation from OpenELAB or Milesight, and it does not establish that the selected probe matches a particular vessel.

### Specifications that drive the design

| Parameter             | Documented value                                                                 | Design implication                                                                                                         |
| --------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Ultrasonic probe C100 | 25–1000 cm; **±(1 + 0.3% × S) cm**, S = distance, for 25–800 cm and −15 to 60 °C | The accuracy footnote stops at 800 cm although the range reaches 1000 cm; treat 800–1000 cm as an unstated-accuracy region |
| Ultrasonic probe W050 | 30–500 cm; ±1% FS; −30 to 65 °C                                                  | Short-range weather-resistant variant                                                                                      |
| Ultrasonic probe W100 | 50–1000 cm; ±1% FS; −30 to 65 °C                                                 | Long-range weather-resistant variant                                                                                       |
| Resolution            | 1 mm                                                                             | Raw payload is an integer in millimetres                                                                                   |
| NTC temperature       | −40 to 125 °C; 0.1 °C resolution                                                 | Used for the device temperature channel and abrupt-change alarm; it is not a separate process-temperature probe            |
| Tilt status           | Normal below 20°; Tilt at ≥20° horizontal offset                                 | Enable **Tilt & Distance Switch** when a fallen or displaced sensor must stop producing a misleading level                 |
| LoRaWAN mode          | OTAA or ABP, Class A                                                             | Queue downlinks before a scheduled uplink                                                                                  |
| Radio performance     | 16 dBm at 868 MHz / 20 dBm at 915 MHz / 19 dBm at 470 MHz; −137 dBm at 300 bps   | Band-specific power and link budget                                                                                        |
| Battery               | 2 × 9000 mAh ER26500 Li-SOCl₂                                                    | Datasheet life is more than 10 years at a 10-minute interval and 25 °C                                                     |
| Operating environment | −30 to 70 °C; ≤95% RH non-condensing; IP67                                       | Outdoor enclosure, but not a rating for every chemical atmosphere                                                          |
| Mechanical            | 118 × 65 × 80 mm; C100 252.7 g; W050/W100 246.6 g including batteries            | Confirm the mounting surface can carry the weight and vibration load                                                       |
| Housing               | ABS + PC, UL94 V0; C100 black-grey, W050/W100 grey                               | UV and installation orientation still matter                                                                               |
| Approvals             | CE, FCC; RoHS                                                                    | No hazardous-area certification is listed for this version                                                                 |

The datasheet's beam-pattern drawings show why mounting location matters. Ultrasonic energy is not a laser-thin cylinder: the cone widens with distance and can pick up a wall, ladder, pipe, bracket or foam layer before the intended surface. The C100, W050 and W100 have different beam behaviour, so a location that works with one probe cannot be copied blindly to another.

### How the measurement behaves in a real vessel

An ultrasonic sensor measures the first usable echo, not an abstract “water level.” A smooth, still water surface returns a strong signal. A rough, foaming or aerated surface scatters energy. Condensation on the transducer face delays or weakens the echo. A ladder or inlet pipe inside the beam can become the apparent target. Temperature affects the speed of sound, which is why the unit carries an NTC sensor, but temperature compensation cannot repair a geometrically obstructed path.

For a tank, define three distances before installing:

1. **Reference distance (Dref).** The distance from the transducer face to the chosen zero level, usually the tank bottom or a defined datum.
2. **Maximum process level.** The highest liquid surface the vessel can safely reach. It must remain beyond the probe's minimum range (25 cm for C100, 30 cm for W050, 50 cm for W100).
3. **Minimum process level.** The lowest surface to be measured. It must stay below the probe's maximum range and within the region where accuracy is stated.

The calculated level is normally `Dref − distance`, and the fill percentage is `(level − dead level) / (working depth) × 100`. Store those constants beside the device, because the payload itself does not know them.

The **Tilt & Distance Switch** is a useful commissioning safeguard. When enabled, an offset of 20° or more turns the distance sensor off, preventing a fallen sensor from reporting a plausible but meaningless range. It does not fix a bracket that moves by 10–15°; the mechanical mount still has to hold the transducer horizontal.

### Mounting the sensor correctly

Milesight's installation sequence is compact but consequential. Drill two holes in the mounting surface to match the enclosure, pass the fasteners through from the opposite side where accessible, and use the supplied mounting hardware or two M4 screws with wall plugs. The transducer must face the target with no obstruction in its beam.

The guide gives four placement rules that should be treated as acceptance criteria:

* Keep the device **at least 30 cm from a side wall** without an obstruction in the ultrasonic path. If side mounting is unavoidable, point the ultrasonic horn away from the wall.
* Mount the device **horizontally above the detected object** with a clear path to its surface.
* Do **not mount over the influent stream**. The sensor should see the tank surface, not an incoming waterfall or jet.
* Keep the transceiver away from metal objects and obstacles that can attenuate LoRaWAN.

For a tank cover, check the underside for ribs, brackets, floats, dip pipes, ladders and foam. A sensor centred in a small hatch may look neat but can illuminate the hatch wall. A position offset from the wall is often better. If access is limited, use a temporary cable or ladder test to compare readings at two candidate locations before drilling.

The enclosure is IP67 and the datasheet describes a damp-proof interior coating, but the cable gland and cover must be closed correctly. Do not direct a pressure washer at the seals, and do not open the housing while condensation or rain is entering. For outdoor tanks, add mechanical protection against impact and a drip loop or shield if water can run down the mounting surface.

### Power-on, NFC and local configuration

The EM400-UDL can be switched on or off through NFC or the internal button. The button also resets the device: hold it for more than 3 seconds to toggle power, or more than 10 seconds to reset. The LED is internal, so the cover may need to be opened during bench work.

Milesight ToolBox reads and writes the device over NFC. Remove a thick phone case, align the phone's NFC area with the marked enclosure area, read the device, then write the change. Milesight also supports a dedicated NFC reader. If the first read fails, move the phone away, wait briefly and try again rather than repeatedly overwriting an unidentified device.

Before leaving the bench, record:

* DevEUI, serial number, hardware version and software version;
* probe code, full-scale range and installed frequency band;
* reporting interval, tilt switch state, temperature/distance thresholds and calibration;
* LoRaWAN version, join type and channel mask;
* the exact ToolBox password assigned to the unit.

Change the default ToolBox password (`123456`) and store it in a controlled location. The report interval is 10 minutes by default and can be set from **1 to 1080 minutes** on the LoRaWAN version. The NB-IoT/Cat-M version uses a different default and range (30 minutes, 1–1440 minutes), so do not copy configuration between radio variants.

### LoRaWAN identity, AppKey and payload framing

The factory AppEUI is `24E124C0002A0001`, the application port is **85**, and LoRaWAN 1.0.2 and 1.0.3 are supported. Join type can be OTAA or ABP; the mode is fixed Class A. The EM400-UDL V1.1 guide prints the default AppKey `5572404C696E6B4C6F52613230313823` and uses the same value for the default ABP session keys. For ABP, the default DevAddr is the 5th–12th digits of the serial number.

This guide revision predates Milesight's current wording on EM500 pages, where new units use `DevEUI + DevEUI` and older units use the shared legacy key. Because the EM400-UDL guide still shows only the legacy key, verify the correct key for the exact hardware revision with Milesight or the supplier before writing it to production. Never leave a shared default key in a public deployment.

The uplink grammar is a sequence of `channel + type + little-endian value` groups. FPort 85 carries uplinks and downlinks. A basic-information packet is sent after joining and contains channel `ff` records for protocol, hardware, software, power-on, device type and serial number. A periodic measurement frame contains battery, temperature, distance and position. Keep channel `ff` diagnostics separate from numeric telemetry but retain them for troubleshooting.

| Measurement       | Channel/type | Length  | Decode                                            |
| ----------------- | ------------ | ------- | ------------------------------------------------- |
| Battery           | `01 75`      | 1 byte  | UINT8 percent; `64` = 100%                        |
| Temperature       | `03 67`      | 2 bytes | Signed INT16 ÷ 10 °C                              |
| Distance          | `04 82`      | 2 bytes | INT16 millimetres                                 |
| Device position   | `05 00`      | 1 byte  | `00` normal, `01` tilt at ≥20°                    |
| Temperature alarm | `83 67`      | 3 bytes | Temperature (2 bytes) + `00` dismiss / `01` alarm |
| Distance alarm    | `84 82`      | 3 bytes | Distance (2 bytes) + `00` dismiss / `01` alarm    |
| Low battery       | `01 75`      | 1 byte  | `01` = 1% low-battery alarm                       |

### Worked payload decodes

**Join information.** The guide's example begins:

`ff0bff ff0101 ff166329c42903640033 ff090100 ff0a0101 ff0f00`

It reports power-on, protocol version 1, a 16-digit serial-number field, hardware version 1.0, software version 1.1 and Class A (`ff 0f 00`). The exact serial number is an identity field, not a measurement. Save the raw frame with the asset record so future support can compare it with the label.

**Periodic measurement.**

`017564 0367f800 04820101 050001`

* `01 75 64` → battery `0x64` = **100%**.
* `03 67 f8 00` → little-endian `0x00f8` = 248; **24.8 °C**.
* `04 82 01 01` → little-endian `0x0101` = **257 mm = 0.257 m**.
* `05 00 01` → **Tilt**. The horizontal offset is at least 20°, so the distance must not be used as a level measurement without investigating the mount.

This example is also a decoder test for unit handling: 257 is millimetres, not centimetres or a percentage. Temperature must be parsed as signed; `f8 ff` would be −8, or −0.8 °C.

**Distance threshold alarm.**

`8482330701`

* `84 82 33 07` → little-endian `0x0733` = **1843 mm = 1.843 m**.
* final byte `01` → **alarm active**.

The alarm frame carries the current distance and an alarm state, not the threshold that was configured. Keep the configured threshold in the device record if the dashboard needs to explain why the event occurred.

**Temperature-change alarm.**

`8367220101`

* `83 67 22 01` → little-endian `0x0122` = 290; **29.0 °C**.
* final byte `01` → **alarm active**.

The user guide describes this as an abrupt temperature change greater than 5 °C. It is a change alarm, not proof of fire; confirm the configured behaviour and avoid treating it as a certified fire detector.

**NB-IoT/Cat-M location.** The cellular variant adds GNSS and a location uplink documented as channel `06`, type `88`. It also supports TCP/UDP/MQTT/AWS and cumulative reporting. Its SIM is Micro SIM (3FF), 1.8 V. Do not apply its cellular uplinks, power profile or intervals to the LoRaWAN decoder.

### Calibration and threshold settings

The EM400-UDL supports two distance calibration approaches in ToolBox:

* **Numerical calibration** adds a fixed correction to every distance measurement. Use it only when the reference plane has a known, stable offset.
* **Measure Outlier Calibration** compares a new reading with the previous value and triggers a re-measurement when the difference exceeds the configured range or value. It is a filtering aid, not a licence to hide real fast level changes.

The threshold downlink uses channel `ff`, type `06`, followed by a one-byte control field, minimum and maximum distance in millimetres, and four reserved zero bytes. In the control byte, the low bits select disabled, below, above, within, or below-or-above; the upper bits include the threshold-dismiss-report enable.

The documented example:

`ff06 8c e803 b80b 00000000`

sets a **below 1 m or above 3 m** alarm:

* control `8c` = below-or-above mode with threshold dismiss enabled;
* minimum `e8 03` → `0x03e8` = 1000 mm;
* maximum `b8 0b` → `0x0bb8` = 3000 mm;
* `00000000` fills the fixed-length command.

Other useful commands:

| Purpose                | Command                            | Notes                                     |
| ---------------------- | ---------------------------------- | ----------------------------------------- |
| Reboot                 | `ff10ff`                           | Schedule outside a critical report window |
| Set report interval    | `ff03b004`                         | `b0 04` → 1200 s = 20 minutes             |
| Enable tilt switch     | `ff3e01`                           | `00` disables; `01` enables               |
| Disable tilt switch    | `ff3e00`                           | Requires a later report to read back      |
| Set distance threshold | `ff06 <CTRL> <min> <max> 00000000` | Distances in mm                           |

The device is Class A, so a downlink is delivered in a receive window after an uplink. Trigger a report or wait for the next interval, then read the setting back in ToolBox or through the network server. A downlink queued while the device is asleep can appear “accepted” at the server yet remain unsent.

### History, battery and schedule planning

The EM400-UDL user guide does not document a local history file or the `fd 6b`/`fd 6c` query commands used by EM500 and EM410-RDL pages. Do not promise outage backfill from documentation that does not state it. If historical continuity is mandatory, use the network server's queue, an NB-IoT/Cat-M data plan that supports the required retry behaviour, or a gateway with proven buffering.

The two ER26500 cells give a datasheet estimate of **more than 10 years at a 10-minute reporting interval and 25 °C** for the LoRaWAN version. That is a laboratory guideline. Shorter intervals, low temperature, poor signal and frequent joins reduce life. The 3-axis accelerometer and NTC temperature sensor are part of the normal measurement cycle; enabling tilt shutdown can reduce wasted ranging when the device is displaced but is not a substitute for a secure bracket.

The NB-IoT/Cat-M version has a different energy model. Milesight quotes around 10 years for TCP/UDP and around 5 years for MQTT/AWS at four reports per day, with 12 packages per report at a 30-minute collection interval and 25 °C. PSM is required for the SIM and cellular coverage is site-dependent.

### Site acceptance checks

1. **Probe and distance window.** Confirm the delivered probe code, near limit and far limit against the vessel drawing. Demonstrate a known distance with a tape or fixed target before filling.
2. **Mount geometry.** Verify at least 30 cm clearance from the side wall, a clear ultrasonic cone and no inlet stream. Photograph the underside of the cover with the sensor in place.
3. **Temperature and tilt.** Confirm the NTC reads ambient temperature realistically and that the accelerometer reports Normal on a spirit level. Tilt the bracket by more than 20° and confirm the state changes.
4. **Radio and decoder.** Verify DevEUI, join-accept, FPort 85, periodic battery/temperature/distance/position and at least one alarm frame. Decode a negative temperature and a millimetre value > 32767 if the range permits.
5. **Downlink.** Set a harmless threshold or report interval and read it back. Confirm the command arrived after an uplink.
6. **Recovery.** Power-cycle the unit, confirm it rejoins and check that the network server rejects duplicate FCnt values rather than silently accepting replay.
7. **Enclosure.** Check gasket, screws and cable entries. Confirm IP67 assembly and mechanical security before leaving the site.

### Troubleshooting

| Symptom                                 | Likely cause                                                                 | Check                                                                                                               |
| --------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Does not join                           | Wrong band, AppKey, JoinEUI or channel plan                                  | Read the label and compare the join-request time with the gateway log; confirm the exact hardware revision's AppKey |
| Joins but no decoded values             | Wrong port, missing decoder or channel-offset assumption                     | Confirm FPort 85, raw uplink hex and channel/type parser                                                            |
| Distance stuck near one value           | Tilt switch disabled ranging, target in near blind zone or obstructed cone   | Check `05 00` state, wall clearance and object in beam                                                              |
| Distance jumps between two values       | Wall, ladder, pipe or foam returning a second echo                           | Move the sensor, narrow the installation or compare a radar alternative                                             |
| Reading drifts after temperature change | Condensation or uncompensated installation geometry                          | Clean the face, allow stabilisation and re-test; do not mask with calibration                                       |
| Temperature warning but no fire         | Threshold was set as a change alarm and ambient air changed rapidly          | Distinguish change alarm from absolute high-temperature alarm                                                       |
| No downlink response                    | Device was asleep or command queued after its receive window                 | Wake the device, send before the next uplink and read back                                                          |
| Battery falls faster than expected      | Short interval, weak link, repeated rejoin or cold installation              | Check RSSI/SNR, SF, rejoin counters and site temperature                                                            |
| LoRaWAN range is poor                   | Metal obstruction, low antenna, dense building or wrong gateway channel mask | Relocate the transceiver; do not rely on maximum Tx power                                                           |

### Frequently asked questions

**Can the EM400-UDL report litres or percent?** No. It reports millimetres. The server or PLC must convert distance to level and volume using the tank drawing and reference plane.

**Which probe should I order for a 9 m tank?** Only C100 or W100 reaches 1000 cm. Choose from the medium, temperature and required accuracy; W050 stops at 500 cm.

**Does the NTC measure the liquid temperature?** No. It is an internal NTC in the device. It compensates ranging and reports device temperature; it is not a submerged process probe.

**Is the 1000 cm C100 guaranteed to the stated accuracy all the way to 10 m?** The datasheet footnote restricts the ±(1 + 0.3% × S) cm accuracy statement to 25–800 cm. Ask Milesight to confirm performance from 800 to 1000 cm.

**Does the tilt switch stop the distance reading?** It disables the distance measurement when the horizontal offset reaches 20°, so the device may stop reporting a usable distance. The tilt state remains visible.

**Can I use it over a sewer or moving stream?** Milesight describes static or slow-flowing water. A rough, fast or aerated stream is outside that description; consider radar or a guided-wave alternative.

**Does it store history during a network outage?** No local storage or history-query feature is documented in the EM400-UDL guide. Use server/gateway buffering if backfill is required.

**Can the LoRaWAN and NB-IoT/Cat-M versions share a configuration?** No. Radio, intervals, SIM, GNSS, payload options and power budget differ.

![Milesight EM400-UDL variant lineup](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em400-udl/em400-udl-multiple-versions.png)

_The EM400-UDL family offers several probe and radio variants; confirm the exact order code and range. Image: Milesight._ ![EM400-UDL temperature and tilt monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em400-udl/em400-udl-temperature--tilt-monitoring.png)

_The same outdoor transceiver platform can support distance, temperature and tilt monitoring depending on the model. Image: Milesight._ ![EM400-UDL tank fill-level application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em400-udl/em400-udl--tank-fill-level-monitoring.png)

_The sensor reports distance from its acoustic face and is mounted above the target with a clear ultrasonic path. Image: Milesight._ ![EM400-UDL flood monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em400-udl/em400-udl-flood-monitoring.png)

_Outdoor placement needs surge protection, a secure bracket and protection from direct flooding. Image: Milesight._ ![EM400-UDL mounting arrangement](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em400-udl/em400-udl-installation.png)

_A vertical, unobstructed mounting position is essential for a repeatable ultrasonic echo. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| EM400-UDL product page      | https://www.milesight.com/iot/product/lorawan-sensor/em400-udl                    |
| EM400-UDL datasheet         | https://resource.milesight.com/milesight/iot/document/em400-udl-datasheet-en.pdf  |
| EM400-UDL user guide V1.1   | https://resource.milesight.com/milesight/iot/document/em400-udl-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                   |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                          |
| Milesight support portal    | https://support.milesight-iot.com                                                 |

**Documented conflicts and gaps.**

1. **Accuracy versus range.** The C100 range is 25–1000 cm, but the datasheet accuracy note says the ±(1 + 0.3% × S) cm formula applies to 25–800 cm. The page does not silently extend the accuracy claim.
2. **Probe naming versus workbook SKU.** The workbook row says `C050`; the official datasheet identifies C100, W050 and W100. Confirm the ordered probe code.
3. **AppKey generation.** The V1.1 guide prints the legacy shared AppKey, while current EM500 guides describe `DevEUI + DevEUI` for units since Q4 2025. Verify the exact hardware revision.
4. **No local history section.** The guide documents uplinks, downlinks and alarms, but no local data storage or historical-data query. Do not infer it from another EM-series model.
5. **No hazardous-area approval in the datasheet.** CE and FCC are listed; ATEX/IECEx is not. A hazardous-area claim needs a certificate for the exact variant.

### LoRaWAN network-server settings that matter

EM400-UDL uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM400-UDL user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM400-UDL is the outdoor two-cell sibling of the EM500-UDL: both measure ultrasonic distance, but their battery, enclosure and variant tables differ. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The EM400-UDL uses two ER26500 cells, not the single ER34615 used by most EM500 sensors. Its outdoor enclosure, battery replacement and mounting rules must therefore be planned separately from the EM500 family.

### Commissioning the EM400-UDL without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM410-RDL](milesight-em410-rdl-radar-distance-sensor.md) · [EM500-UDL](milesight-em500-udl-ultrasonic-distance-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
