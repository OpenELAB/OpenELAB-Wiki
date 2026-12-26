---
description: >-
  Milesight AM104 and AM107 LoRaWAN indoor ambience sensor guide: temperature,
  humidity, NDIR CO2 and light, plus PIR, TVOC and pressure on the AM107,
  2.13-inch e-ink display, NFC and USB Type-C configu
keywords:
  - Milesight AM104
  - Milesight AM107
  - AM107 payload
  - AM104 user guide
  - AM100 series datasheet
  - AM107 PIR TVOC pressure
  - AM107 CO2 sensor
  - AM107 battery life
  - AM107 downlink commands
  - Milesight ambience sensor
  - AM107 NFC configuration
  - AM107 e-ink display
  - AM100 history data
  - Milesight ToolBox app
  - FPort 85 payload decoder
  - AM104 vs AM107
---

# Milesight AM104 / AM107 LoRaWAN Indoor Ambience Sensor: Setup, Payload and Downlinks

{% hint style="info" %}
**The Milesight AM104 and AM107 are the four-in-one and seven-in-one indoor ambience sensors of the AM100 family. Both measure temperature, humidity, NDIR CO₂ and light; the AM107 adds PIR occupancy, MEMS TVOC and barometric pressure. They share a 2.13-inch e-ink display, NFC and USB Type-C configuration, FPort 85 and the `24E124C0002A0001` AppEUI. The AM104 is quoted at about 1.5 years and the AM107 at about 1 year on two AA cells; the AM107's extra sensors and the reporting interval drive the difference. The screen shows the current value while the uplink carries the interval average — a documented behaviour that catches integrations out.**
{% endhint %}

### What the AM104 and AM107 are — and what they are not

The Milesight AM104 and AM107 are the **indoor ambience sensors** of the AM100 series. Both measure **temperature, relative humidity, CO₂ and ambient light**; the **AM107 adds a PIR occupancy detector, a MEMS TVOC sensor and a barometric pressure sensor**, making it the seven-in-one model. Both use a **2.13-inch black-and-white e-ink display**, configuration by **NFC or USB Type-C**, and LoRaWAN on FPort 85. The AM104 is the four-in-one choice for a room where CO₂, light and comfort are enough; the AM107 is the choice when occupancy, volatile organic compounds and pressure are also required.

![Milesight AM104 / AM107 indoor ambience sensor front view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am107/milesight-7-in-1-iaq-sensor-front-small.png)

_The AM107 seven-in-one enclosure: the same 2.13-inch e-ink form factor as the AM104, with additional PIR, TVOC and pressure sensing. Image: Milesight product page._

**What these models are not.**

* **Not an outdoor or wet-room sensor.** The enclosure is **IP30** and specified for 0–45 °C. For outdoor temperature and humidity use the IP67 EM300-TH or EM320-TH; for a cold room use a probe sensor such as the TS201 or TS30x.
* **Not a particulate monitor.** Neither model reports PM1.0, PM2.5 or PM10. That requires the AM308/AM308L in the AM300 series. The AM107's TVOC channel is a total volatile organic compound estimate, not a particle count.
* **Not a reference-grade CO₂ analyser.** The NDIR CO₂ cell is the same comfort/HVAC grade as the AM103: 400–5000 ppm, 1 ppm resolution, ±(30 ppm + 3 % of reading) over 0–50 °C. It is suitable for demand-controlled ventilation and occupancy studies, not for a metrology lab.
* **Not a mains-only device.** The AM104 runs about **1.5 years** and the AM107 about **1 year** on two 1.5 V AA cells at the datasheet's assumptions, or from USB Type-C. The extra PIR, TVOC and pressure sensors are why the AM107's battery figure is lower.
* **Not a security camera or presence analytics platform.** The PIR channel is a motion/occupancy binary (0/1 and a raw count), not an image, identity or people-counting sensor. Use it for room-occupied/room-vacant logic, not for head-count analytics.
* **Not a direct replacement for the AM102/AM103.** The AM102 is temperature/humidity only and the AM103 is temperature/humidity/CO₂ with a traffic-light LED. The AM104/AM107 add light and (on the AM107) PIR, TVOC and pressure, but do not have the AM103's traffic-light indicator.
* **Not a TS201/TS30x probe logger.** There is no external probe connector. If the temperature must be measured inside a fridge, pipe, soil or stack, this is the wrong family.

**Who should buy which.** The AM104 suits offices, classrooms, museums and public buildings where the building management system wants temperature, humidity, CO₂ and daylight/light level. The AM107 suits the same rooms when the project also needs occupancy (to correlate CO₂ with people), TVOC (to spot cleaning-product or furnishing emissions) and pressure (for a building pressure/weather trend or an altimeter-like reference). Because both share the same enclosure and radio, a mixed deployment is easy to manage on one decoder and one dashboard.

### Order codes, box contents and accessories

| Item         | Detail                                                                                                   |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| AM104        | Temperature, humidity, CO₂, light; 2.13-inch e-ink; two AA cells or USB Type-C                           |
| AM107        | AM104 sensor set plus PIR, TVOC and pressure; 2.13-inch e-ink; two AA cells or USB Type-C                |
| Band         | Fixed at order; `-868M` denotes the EU868 variant. Confirm the exact suffix on every order line          |
| Box contents | Sensor, 2 × 1.5 V AA batteries (or documented pack variant), mounting screws/3M pad, quick start guide   |
| Wired access | **USB Type-C** for configuration/PC software and power; NFC for phone configuration                      |
| Accessory    | SCT01 NFC tool (IoT-Shop €68.90 in the 18 December 2026 workbook); USB Type-C cable for PC configuration |

The USB Type-C port is a genuine commissioning and power port on this family, unlike the AM102/AM103 which have no USB socket. Do not assume that USB power is a permanent installation option: the product is designed as a battery sensor, and the USB port is intended for configuration, firmware work and bench operation. A permanent USB supply also removes the battery-life question but must be documented as a non-standard installation.

### Specifications that drive the design

| Parameter                            | AM104                                                                     | AM107                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Temperature                          | MEMS, −20…70 °C, ±0.3 °C (0–70 °C), ±0.6 °C (−20–0 °C), resolution 0.1 °C | Same                                                                   |
| Humidity                             | 0–100 % RH, ±3 % (10–90 %), ±5 % outside that band, resolution 0.5 %      | Same                                                                   |
| CO₂                                  | NDIR, 400–5000 ppm, 1 ppm resolution, ±(30 ppm + 3 % of reading), 0–50 °C | Same                                                                   |
| Light                                | 0–60,000 lux, ±30 %, with visible+IR and IR channels in the payload       | Same                                                                   |
| PIR                                  | —                                                                         | 94° horizontal / 82° vertical field of view, 5 m range, 0–65,535 count |
| TVOC                                 | —                                                                         | MEMS, 0–60,000 ppb, ±15 %, 1 ppb resolution, drift 1.3 %/year          |
| Pressure                             | —                                                                         | 300–1100 hPa, ±1 hPa, 0.1 hPa resolution                               |
| Display                              | 2.13-inch black-and-white e-ink                                           | Same                                                                   |
| Configuration                        | NFC (ToolBox) or USB Type-C (PC software)                                 | Same                                                                   |
| Power                                | 2 × 1.5 V AA or USB Type-C                                                | Same                                                                   |
| Battery life (datasheet assumptions) | \~1.5 years                                                               | \~1 year                                                               |
| Operating environment                | 0–45 °C; 0–95 % RH non-condensing; IP30                                   | Same                                                                   |
| Dimensions / mass                    | 105 × 70.4 × 21.2 mm                                                      | Same housing                                                           |
| Radio / port                         | LoRaWAN 1.0.2/1.0.3, Class A, FPort 85, AppEUI `24E124C0002A0001`         | Same                                                                   |
| Transmit power                       | 16 / 20 / 19 dBm depending on band                                        | Same                                                                   |
| Certifications                       | CE, FCC, RoHS, LoRaWAN certified                                          | Same                                                                   |

**Payload nuance worth knowing before design.** The e-ink screen shows the **current value**, while the periodic LoRaWAN uplink carries the **average** for the reporting interval on this family (AM100 user guide, screen section). That is intentional: the dashboard gets a smoothed interval value, the person in the room sees the instantaneous reading. If an integration needs instantaneous values on every uplink, document that as a firmware/behaviour question and test it; do not silently compare the screen and the payload as if they must match at the instant of transmission.

![AM107 installation and NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am107/milesight-7-in-1-iaq-sensor-installation.png)

_Mounting and NFC commissioning of the AM10x ambience sensor. The NFC zone is used by the ToolBox app; USB Type-C is available for PC configuration. Image: Milesight product page._

### Retailer listings and procurement (18 December 2026)

The **Milesight retailer comparison workbook** captured on 18 December 2026 has **no IoT-Shop row for the AM104** and only one listing for the AM107: **`EXP-R58-042`** from **EXP-Tech**, titled **"AM107-868M"**, at **€165.00 excluding VAT**. That is a thin retail picture and three points follow.

1. **No AM104 price in the workbook.** Do not quote an AM104 price from this workbook. Ask IoT-Shop or EXP-Tech for a current quote and confirm whether the price includes VAT and which band/revision is supplied.
2. **The only AM107 listing is ex-VAT.** €165.00 excluding VAT is not comparable with the IoT-Shop incl.-VAT rows elsewhere in the workbook. Compare net prices, or add the destination VAT, before ranking sellers.
3. **Confirm the `-868M` naming.** The listing is titled "AM107-868M", not a Milesight order code in the usual `AM107-868M`/`AM107-915M` pattern. Ask the seller to confirm the Milesight part number and the band on the pro-forma invoice.

The workbook's coverage note records 35 verified SKUs, 76 URL-inferred SKUs and 20 unavailable SKUs across the Milesight catalogue; the AM104/AM107 gap is exactly the kind of row that should be re-checked with the seller before a project quotation.

### Hardware, controls and mounting

* **Front.** 2.13-inch e-ink display showing the selected readings; the AM107 has the same front layout with its additional sensors behind the vented areas.
* **Sensors.** Temperature/humidity and CO₂ behind the vented area; the AM107 adds the PIR lens window (front), the TVOC element and the pressure sensor. Do not block the PIR window with a label, and do not mount the unit behind glass or a grille that would absorb the PIR/motion signal.
* **Button.** Power/reset control on the top/side; short press refreshes the display, long press powers off/on. It is not a report trigger.
* **USB Type-C.** Used for PC configuration and bench power. The port is not a sensor interface for a host computer in normal operation; it is a configuration/power port.
* **NFC zone.** Near the display; ToolBox reads/writes the full configuration. Hold the phone still until the write completes and read the settings back.
* **Mounting.** Wall bracket/screws or 3M pad. Mount the AM107 at 2.0–2.5 m if the PIR is to cover a room; mount both models away from direct sun, windows, radiators and ventilation outlets for temperature/humidity/CO₂ accuracy. The PIR needs a clear line of sight and should not face a window with moving curtains or a doorway with frequent traffic unless that is the intended detection zone.
* **Battery.** Two 1.5 V AA cells on the rear. Use the specified chemistry; rechargeables have a different voltage curve and will make the battery percentage misleading.

### Configuration decisions before the first join

1. **Reporting interval.** The AM104/AM107 default is designed for the quoted 1.5-year/1-year life. A shorter interval is allowed but changes the battery forecast; a longer interval makes the PIR and TVOC data less useful for occupancy/air-quality logic. Decide collection and reporting intervals together.
2. **Channel enable/disable.** The `ff 18` command lets you enable or disable individual sensor channels: temperature (`01`), humidity (`02`), PIR (`03`), light (`04`), CO₂ (`05`), TVOC (`06`) and pressure (`07`). Disabling unused channels saves airtime and battery and simplifies the decoder payload. For the AM104, only the four fitted channels exist; do not enable TVOC/PIR/pressure on an AM104.
3. **Screen content and e-ink hibernation.** The display can be configured with `ff 2d`; `ff 2d 00` disables the e-ink. On a unit mounted where nobody reads the screen, disable it and gain battery life. The screen shows the current value while the uplink carries the interval average — document this in the user guide.
4. **CO₂ calibration.** `ff 1a` selects factory or manual CO₂ calibration. The AM100 guide documents the command; use a reference value only after the sensor has stabilised, and confirm whether automatic background calibration applies to the installed firmware revision.
5. **PIR and TVOC interpretation.** PIR reports occupancy/vacancy and a raw count; TVOC is in ppb with ±15 % accuracy and 1.3 %/year drift. Neither is a certified safety instrument. For a lab or a hygiene-critical environment, treat TVOC as a trend indicator and confirm with a reference method.
6. **Pressure units.** Pressure is reported in hPa with one decimal (`value / 10` in the payload). Confirm the dashboard unit before comparing with a weather station, which may report in Pa, mbar or inHg.

### LoRaWAN identity and channel plan

| Setting                      | Value                                                            |
| ---------------------------- | ---------------------------------------------------------------- |
| AppEUI                       | `24E124C0002A0001`                                               |
| FPort                        | **85**                                                           |
| Class                        | Class A                                                          |
| Join                         | OTAA recommended; ABP supported                                  |
| Default AppKey since Q4 2025 | DevEUI repeated twice                                            |
| Legacy default AppKey        | `5572404C696E6B4C6F52613230313823`                               |
| Default band example         | `-868M` = EU868                                                  |
| ToolBox password             | `123456`                                                         |
| Channel mask command         | `ff 05` (range index + bitmask), for example US915 channels 8–15 |

The AM104/AM107 follow the same Milesight join and rejoin rules as the AM102/AM103: AppEUI `24E124C0002A0001`, FPort 85, LoRaWAN 1.0.2/1.0.3, OTAA/ABP, and the Q4 2025 AppKey change. The user guide documents a full `ff 05` channel-mask procedure: byte 1 selects the range index (01 = channels 0–15, 02 = 16–31, 03 = 32–47, 04 = 48–63, 05 = 64–79), bytes 2–3 are the bitmask. The US915 example `ff 05 01 ff 00`, `ff 05 02 00 00`, `ff 05 03 00 00`, `ff 05 04 00 00`, `ff 05 05 00 00` enables channels 8–15. Use the channel plan your network server and national regulation allow; do not copy the US915 example onto an EU868 device.

### Payload format and worked decodes

The payload is the Milesight channel/type/value structure, little-endian. The AM100 guide documents these measurement channels:

| Channel / type | Meaning      | Length             | Decode                                                                   |
| -------------- | ------------ | ------------------ | ------------------------------------------------------------------------ |
| `05 6a`        | PIR activity | 2 bytes? per guide | occupancy bit + count; `05 6a 89 00` → occupied/count 137 in the example |
| `06 65`        | Illumination | 6 bytes            | lux (2 B), visible+IR (2 B), IR (2 B), little-endian                     |
| `07 7d`        | CO₂          | 2 bytes, unsigned  | ppm                                                                      |
| `08 7d`        | TVOC         | 2 bytes, unsigned  | ppb                                                                      |
| `09 73`        | Pressure     | 2 bytes, unsigned  | `value / 10` hPa                                                         |
| `01 75`        | Battery      | 1 byte             | %                                                                        |
| `03 67`        | Temperature  | 2 bytes, signed    | `INT16 / 10` °C                                                          |
| `04 68`        | Humidity     | 1 byte             | `value / 2` % RH                                                         |

**Worked example from the AM100 guide.** The frame `03 67 29 01 04 68 61 06 65 1c 00 79 00 14 00 05 6a 89 00 07 7d 67 04 08 7d bd 00 09 73 4c 27` decodes as:

* `03 67 29 01` → `0x0129` = 297 → **29.7 °C**
* `04 68 61` → 97 / 2 = **48.5 % RH**
* `06 65 1c 00 79 00 14 00` → **28 lux** total, **121** visible+IR, **20** IR (three UINT16 values)
* `05 6a 89 00` → PIR occupied, raw count **137**
* `07 7d 67 04` → `0x0467` = **1127 ppm CO₂**
* `08 7d bd 00` → `0x00bd` = **189 ppb TVOC**
* `09 73 4c 27` → `0x274c` = 10060 / 10 = **1004.6 hPa** (the guide's example prints 1004.4; the decimal depends on the exact rounding/source revision — compute from the bytes)

Two decoder cautions. **Illumination is three 16-bit values**, not one: total lux, visible+IR, IR. A decoder that reads only two bytes will misalign every following channel. **PIR `05 6a` is not a simple one-byte boolean**: the example carries `89 00`, so check the current guide for the exact count/occupancy encoding and preserve the raw bytes. **Pressure is one decimal**, not a whole hPa: `0x274c` / 10 = 1004.6, not 1004 or 10046.

### Downlink commands that matter

| Function                      | Command                    | Example                                       | Notes                                                           |
| ----------------------------- | -------------------------- | --------------------------------------------- | --------------------------------------------------------------- |
| Reporting interval            | `ff 03` (2 bytes, seconds) | `ff 03 b0 04` = 20 min                        | `0x04b0` = 1200 s                                               |
| Channel mask                  | `ff 05` (3 bytes)          | see US915 example above                       | Range index + 16-bit mask                                       |
| Reboot                        | `ff 10 ff`                 | —                                             | Settings retained                                               |
| Enable/disable sensor channel | `ff 18`                    | byte 1 channel 01–07, byte 2 00/01            | 01 temp, 02 hum, 03 PIR, 04 light, 05 CO₂, 06 TVOC, 07 pressure |
| CO₂ calibration               | `ff 1a`                    | `00` factory, `03` manual                     | Confirm calibration mode in guide                               |
| Screen mode                   | `ff 2d`                    | `ff 2d 00` disables e-ink; `ff 2d 01` enables | Display units only                                              |
| UTC/time-zone settings        | per guide                  | —                                             | Confirm the AM100 time-zone command before logging timestamps   |

Send one command at a time on FPort 85 and wait for the device reply. On Class A the device only receives after an uplink, so a mass configuration script should space commands over reporting intervals. A downlink with the wrong length will be received but ignored; a reply with an error result means the parameter or the firmware revision rejected it.

### History, storage and retransmission

The AM100 series supports **data storage, data retrievability and retransmission** in the current user guide (these features were added in later firmware revisions; check the installed version). History records use the `20 ce` channel for periodic samples, with a record layout specific to the AM100 family, plus alarm and status records. The general Milesight enquiry commands apply:

* `fd 6b` + 4-byte timestamp → time-point history query.
* `fd 6c` + 8-byte start/end range → range query.
* `fd 6d ff` → all stored records.
* Reply `fc 6b`/`fc 6c` + status: `00` success, `01` invalid, `02` no data. A range returns at most **300 records per request**.

Storage is a ring buffer; size it against the reporting interval and the outage you must survive. Retransmission after an outage consumes battery and airtime, especially at SF10–SF12. For a mixed AM104/AM107 estate, test history retrieval on both models: the AM107's longer payload (PIR/TVOC/pressure) means its history record layout and size differ from the AM104's, and a decoder that assumes one generic record can misread the other.

### Battery budget: the one-year question

The datasheet quotes about **1.5 years for the AM104** and about **1 year for the AM107** on two 1.5 V AA cells. The AM107's extra sensors and processing explain the gap. These figures are not a promise for every installation:

* At a shorter reporting interval, or at SF10–SF12, the radio cost rises. Plan the budget at the SF the site actually uses, not at the best-case SF7 number.
* The e-ink screen can be disabled with `ff 2d 00`; disabling it on hidden units recovers battery.
* The PIR, TVOC and pressure channels can be disabled on the AM107 if the application does not need them (`ff 18`), reducing measurement/processing cost and airtime.
* USB Type-C power is possible, but it changes the installation class from battery sensor to wired device. Document it as such.
* Temperature extremes, confirmed uplinks and retransmission after gateway outages all reduce the real interval between battery changes. Keep a spare set of the specified AA cells and record the installation date.

For a multi-year estate, use the datasheet's 1.5-year/1-year figures as the planning baseline, then apply the site's interval and SF. If the project requires five years without a battery change, this is not the right family: look at the AM300-series battery table or a mains-powered model.

### Deployment, acceptance and troubleshooting

**Placement.** Mount at 1.2–1.5 m for temperature/humidity/CO₂ and at 2.0–2.5 m for PIR coverage. Avoid direct sun, windows, radiators, ventilation outlets and door draughts. Do not cover the vents, the PIR lens or the e-ink screen. In a classroom, avoid the teacher's desk exhalation zone; in an office, avoid the ceiling plenum and printer room. For the AM107, check that the PIR's 94°/82° cone covers the intended area and is not blocked by furniture.

**Acceptance checklist.**

* [ ] DevEUI, AppEUI, band, firmware and model (AM104 vs AM107) recorded.
* [ ] OTAA join and first FPort 85 uplink decoded; all fitted channels present.
* [ ] AM107 only: PIR triggered by a walk test; TVOC and pressure change plausibly; AM104 has no PIR/TVOC/pressure channels enabled.
* [ ] Screen content configured; e-ink disabled where nobody reads it.
* [ ] CO₂ calibration policy agreed; manual calibration done with a reference if required.
* [ ] Channel mask and reporting interval written and read back.
* [ ] History query returns records; record size/layout verified for the fitted model.
* [ ] Battery level at installation recorded; replacement date estimated.
* [ ] Mounting position, NFC password owner and network-server decoder version documented.

| Symptom                                | Likely cause                                                     | Action                                                                                   |
| -------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Join fails with MIC error              | Wrong AppKey for production date                                 | Try DevEUI+DevEUI (Q4 2025+) and legacy `5572404C696E6B4C6F52613230313823`; check DevEUI |
| Join accepted, no decoded values       | Decoder missing/wrong port; channel list mismatch                | Confirm FPort 85, install AM104/AM107 decoder, test with the worked example above        |
| AM107 shows no PIR/TVOC/pressure       | Channel disabled (`ff 18`), wrong model or wrong decoder         | Read back the channel enable mask; confirm the label says AM107; check decoder           |
| Values after PIR channel are wrong     | Decoder treats `05 6a` as one byte, misaligning the frame        | Use the guide length for `05 6a`; log raw frames and compare                             |
| CO₂ unaffected by occupancy            | Vents blocked, sensor in dead-air pocket, ABC issue              | Check siting and vents; review calibration policy                                        |
| Light always low                       | Unit mounted in a dark recess or behind a grille                 | Relocate or accept; do not use a linear offset to hide it                                |
| PIR triggers constantly                | Facing a window with moving curtains, a doorway or a heat source | Adjust field of view or mount higher/rotated                                             |
| TVOC offset drifts                     | MEMS drift (1.3 %/year), cleaning products or new furnishings    | Treat as trend; recalibrate/replace per site policy                                      |
| Pressure reads 10046 instead of 1004.6 | Not dividing by 10                                               | Apply the /10 scale from the guide                                                       |
| Battery shorter than 1 year (AM107)    | Short interval, SF10+, all channels enabled, e-ink on            | Extend interval, disable unused channels/screen, review SF and retransmission            |
| History returns `02`                   | Empty range or wrong device clock/time zone                      | Check time-zone setting, widen range, query `fd 6c` correctly                            |
| Downlink ignored                       | Class A receive window missed, wrong length, old firmware        | Wait for next uplink, verify command length/firmware                                     |

### Frequently asked questions

**What is the difference between AM104 and AM107?** The AM104 measures temperature, humidity, CO₂ and light. The AM107 adds PIR occupancy, TVOC and barometric pressure. The enclosure, display, radio and FPort are shared; the AM107 is the seven-in-one model.

**Does either model measure PM2.5?** No. Particulate matter requires the AM308/AM308L. The AM107's TVOC is a gas/VOC estimate in ppb, not a particle count.

**Can I power it from USB Type-C permanently?** The port supports USB power and PC configuration, but the product is designed as a battery sensor. A permanent USB supply is a non-standard installation and should be documented; the battery figures assume two AA cells.

**Why does the screen differ from the payload?** The AM100 guide states the screen shows the current value while the uplink carries the average for the reporting interval. Compare trends, not the instant of transmission.

**How accurate is the CO₂ channel?** NDIR, 400–5000 ppm, ±(30 ppm + 3 % of reading) over 0–50 °C, 1 ppm resolution. It is HVAC/IAQ grade, not a reference analyser.

**How long do the batteries last?** About 1.5 years (AM104) and about 1 year (AM107) under the datasheet's assumptions. Shorter intervals, SF10+ and all channels enabled reduce this.

**What is the default AppKey?** DevEUI + DevEUI for units produced since Q4 2025; the legacy global key for older units. The AppEUI is `24E124C0002A0001`, FPort 85.

**Does it work with TTN/ChirpStack?** Yes, as a standard LoRaWAN 1.0.2/1.0.3 Class A device on FPort 85. Any compliant network server and gateway on the correct band works; the decoder is the only Milesight-specific part.

**Is the PIR suitable for people counting?** No. It reports occupancy/vacancy and a raw count; it is not a people-counting or identity sensor. Use it for room-occupied logic.

**Can I disable the e-ink screen?** Yes, `ff 2d 00` disables the e-ink display on this family. Read back the setting to confirm.

**What is the difference from AM103?** The AM103 is temperature/humidity/CO₂ with a traffic-light LED; the AM104/AM107 replace the traffic light with light sensing and (AM107) PIR/TVOC/pressure. Choose by the required sensor list, not by price alone.

### Downloads and official references

| Document                  | What it is                                              | Link                                                                                   |
| ------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| AM100 series datasheet    | AM104/AM107 ranges, accuracy, battery, certifications   | `https://resource.milesight.com/milesight/iot/document/am100-series-datasheet-en.pdf`  |
| AM100 series user guide   | ToolBox/USB steps, LoRaWAN, payload and downlink tables | `https://resource.milesight.com/milesight/iot/document/am100-series-user-guide-en.pdf` |
| AM107 product page        | Features, images, related products                      | `https://www.milesight.com/iot/product/lorawan-sensor/am107`                           |
| Sensor decoders (GitHub)  | Reference decoders                                      | `https://github.com/Milesight-IoT/SensorDecoders`                                      |
| Milesight download centre | Firmware and current revisions                          | `https://www.milesight.com/iot/resources/download-center/`                             |
| Milesight support portal  | Tickets and knowledge base                              | `https://support.milesight-iot.com`                                                    |

### References, conflicts and gaps

This page is written from the **Milesight AM100 series datasheet** and **AM100 series user guide** (English revisions on the Milesight resource server, reviewed 27 December 2026), the AM107 product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **No AM104 listing and only one AM107 listing in the workbook.** The AM107 appears only as EXP-Tech `EXP-R58-042`, €165.00 excluding VAT. The AM104 has no row; do not quote it from this workbook.
2. **Naming mismatch on the only AM107 SKU.** The listing says "AM107-868M", while a Milesight order code is normally `AM107-868M`/`-915M`; confirm the part number on the invoice.
3. **Screen vs uplink average.** The guide says the e-ink screen shows the current value and the uplink carries the interval average. This is a documented behaviour, not a decoder bug, but it must be explained to users.
4. **USB Type-C is a configuration/power port, not a permanent installation feature.** The datasheet battery figures assume AA cells; a permanent USB supply is a different installation class.
5. **AM107 TVOC is not a PM sensor and is not a safety instrument.** ±15 % and 1.3 %/year drift make it a trend/IAQ indicator; particulate monitoring needs the AM308 family.
6. **PIR count vs occupancy.** The guide's `05 6a` example is `89 00`; decoders that treat PIR as a single byte will misalign subsequent channels. Use the current guide's length and preserve raw frames.
7. **Pressure example rounding.** The guide's worked pressure example shows a decimal that does not exactly match a direct `0x274c/10` computation; always compute from the bytes and note the source revision.
8. **Battery life is a datasheet assumption.** 1.5 years (AM104) and 1 year (AM107) depend on interval, SF, temperature and enabled channels. Confirm the site budget with the actual values.

### Commissioning the AM104 / AM107 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every AM104 / AM107 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Record whether the unit is the four-in-one AM104 or the seven-in-one AM107; the channel set and payload differ. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The only AM107 retailer row is EXP-Tech at €165.00 excluding VAT; there is no AM104 row in the workbook.

### LoRaWAN network-server settings that matter

The AM104 / AM107 is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

* **Regional parameters and band.** Order the band that matches the country. Milesight builds the same sensor family on EU868, US915, AU915, AS923 and other regional plans depending on model, and the band is fixed in hardware. A US915 sensor will not join an EU868 gateway, and the channel mask in the user guide is written for a specific plan. Record the band with the asset; do not infer it from the product photo.
* **OTAA versus ABP.** OTAA is recommended for production because the session keys are derived at join and the device can rejoin. ABP is useful for a lab gateway or a migration from an old network, but it loses replay protection if the frame counter resets. Whichever mode is chosen, make the network-server configuration and the ToolBox configuration agree.
* **AppEUI, AppKey and the Q4 2025 rule.** The AppEUI is `24E124C0002A0001`. The AppKey default changed for units produced since Q4 2025 to the DevEUI repeated twice; older units use the legacy Milesight global key. The join-server log distinguishes a wrong key (MIC failure) from a wrong band or gateway (no JoinRequest at all). Store the AppKey in the network server and the asset register, never in a screenshot or public ticket.
* **Class and receive windows.** Class A behaviour determines when the device listens for a downlink. On Class A, a queued command is delivered only after the next uplink; on Class C, the receiver is normally open between uplinks. Schedule downlinks with that in mind, and do not expect an immediate response to a downlink command sent to a sleeping Class A device. The command-response section later in this guide gives the expected reply bytes.
* **ADR and data rate.** Adaptive Data Rate is normally enabled on fixed outdoor or ceiling-mounted sensors with a stable gateway path. In a dense indoor deployment or a moving asset, ADR can push the device to a fast data rate with poor headroom, or leave it at a slow rate after the environment changes. Start with a conservative data rate, record the RSSI/SNR, and only then let ADR take over. Battery estimates in this guide are quoted at specific spreading factors, so an ADR change changes the battery forecast.
* **Confirmed versus unconfirmed uplinks.** Most periodic reports are unconfirmed to conserve battery and airtime. Threshold alarms may be configurable as confirmed, and downlink commands are confirmed by the device's reply. Do not set every report to confirmed unless the application truly needs an acknowledgement per sample: the retransmission cost is visible in the battery budget.
* **Downlink queue and duty cycle.** The device is a low-power sensor, not a real-time actuator. A downlink sent while the device is asleep waits in the server queue; if the queue is full, older commands are dropped. Send one configuration change at a time, read the reply, and only then send the next. In the EU868 band the downlink duty cycle is tight, so a batch of twenty commands in a row is slower than the same commands spaced over a few reporting intervals.
* **FPort and decoder boundary.** Application payloads and command replies use FPort 85. MAC commands, join requests and join accepts are handled by the network server and are not application data. If a decoder is installed on the wrong port, the server will show raw bytes and no decoded fields; if a MAC command is fed to the application decoder, it will usually fail silently. Keep the decoder versioned alongside the dashboard and record it in the asset register.
* **Clock and timestamps.** History records carry a device timestamp derived from the device clock. Some commands set the UTC offset and DST, and time-point history requests use the device time base. Check the guide's time-zone command for the model, and remember that a timestamp is not a substitute for the network-server receive time when diagnosing latency, because the device clock can drift between syncs.
* **Firmware and regional certification.** Use only firmware published for the exact model and band. Do not cross-flash a sibling model to gain a feature; the sensor complement and the RF front end differ. Keep the firmware version with the configuration record so a future support case can be reproduced.

### Decoder implementation checklist

Milesight payloads use a channel-type-value structure: one byte for the channel, one byte for the data type, then a fixed or variable number of data bytes. Numbers are little-endian, signed where the guide says signed, and scaled by the divisor given in the table (10 for temperature, 2 for humidity, 100 or 1000 for gas concentration). The following checklist catches nearly every decoder defect seen in the field.

* **Split on the declared lengths, not on assumptions.** A frame may contain only the channels that changed or only the channels supported by that model. Never index a fixed byte offset and never assume a periodic frame has the same length as the previous one. Walk the buffer: read channel and type, then consume the length defined for that channel/type pair.
* **Mask and sign correctly.** Temperature is usually a signed 16-bit integer divided by 10; humidity is often one byte divided by 2, or an unsigned 16-bit value divided by 2 on some models. A negative temperature decoded as 6553.5 °C is a signed/unsigned bug, not a sensor fault. Apply the sign before dividing.
* **Respect the error sentinels.** Milesight uses values such as `0x8001`, `0x8002`, `0x8003`, `0xffff` and `0xff` to mean sensor error or over-range rather than a real measurement. A decoder that divides `0x8001` by 10 and publishes 3276.9 °C will poison a dashboard. Emit `null` with an error reason instead.
* **Treat `ff` as configuration, not measurement.** Channel `ff` carries basic information, TSL version, reset events and command replies. It must be routed to a diagnostic topic, not merged into the telemetry topic as if it were a sensor value.
* **Keep the raw frame.** Store the original hexadecimal payload alongside the decoded values. When a firmware revision adds a channel, the raw frame is the evidence needed to extend the decoder without a site visit.
* **Unit-test the published examples.** Every worked decode in this guide is a test vector. Put them in the decoder repository as assertions, including the alarm and error frames as well as the happy-path periodic report. A decoder change that breaks one of these should never reach production.
* **Version and sign the decoder.** Record the commit or version in the network-server configuration. Milesight publishes reference decoders in the `Milesight-IoT/SensorDecoders` GitHub repository; treat that repository as a reference implementation to review and test, not as an unreviewed dependency.

### Firmware, security, spares and end of life

A LoRaWAN sensor is a long-lived field asset, so the operational plan matters as much as the first join. Keep a spare of the same model and band on the shelf, pre-configured except for DevEUI and keys, so a failed unit can be swapped without waiting for an international order. Store join keys and NFC passwords in a secrets manager and restrict who can read them. When a unit is retired, delete its keys from the network server, remove it from the dashboard and wipe the configuration before the hardware leaves the organisation. Keep the firmware version and the datasheet revision with the asset record; a future accuracy question is far easier to answer when the revision is known.

For deployments that use FUOTA, schedule the update outside critical reporting windows, confirm the device is on mains or has adequate battery, and read back the version after the update. Do not assume that a successful FUOTA transfer means every sensor channel survived: run the full payload test after the reboot. For deployments that do not use FUOTA, check the installed firmware against the download centre at handover and record the decision not to update.

Spare parts and accessories should be ordered with the exact band and connector type. A probe, antenna or mounting bracket that fits mechanically can still be wrong electrically. Keep the packing list with the asset record and photograph the label of every installed unit. If the site has a change-control process, add the gateway, network server, decoder and dashboard as dependencies of the sensor, so a gateway firmware change triggers a regression check of the sensor payload.

### Downloads, revisions and validation trail

The table at the end of this page lists the product page, datasheet, user guide and decoder repository for this family. Before quoting a specification, open the current revision on Milesight's resource server and check the revision date printed on the first page; before troubleshooting a command, confirm the firmware version because Milesight adds channels and downlinks in minor revisions. The OpenELAB retailer comparison workbook is a purchasing snapshot, not a technical specification: use it to find a seller and an order code, then confirm the band and revision with the seller in writing.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [AM102 / AM102L](milesight-am102-am102l-indoor-iaq-sensor.md) · [AM103 / AM103L](milesight-am103-am103l-co2-iaq-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
