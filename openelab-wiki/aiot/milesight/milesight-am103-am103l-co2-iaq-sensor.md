---
description: >-
  Milesight AM103 and AM103L LoRaWAN indoor air-quality sensor guide: NDIR CO2
  range and accuracy, temperature and humidity, 2.13-inch e-ink AM103 versus
  display-less AM103L, 640-entry history, NFC Tool
keywords:
  - Milesight AM103
  - Milesight AM103L
  - AM103 payload
  - AM103 user guide
  - AM103 datasheet
  - AM103 CO2 sensor
  - AM103 battery life
  - AM103 downlink commands
  - NDIR CO2 LoRaWAN sensor
  - Milesight IAQ sensor
  - AM103 NFC configuration
  - AM103 e-ink display
  - AM103 history data
  - Milesight ToolBox app
  - FPort 85 payload decoder
  - AM103 vs AM103L
---

# Milesight AM103 / AM103L LoRaWAN CO2 IAQ Sensor: Setup, Payload, Calibration and Battery

{% hint style="info" %}
**The Milesight AM103 and AM103L are the 3-in-1 indoor air-quality sensors of the AM10x family: an NDIR CO₂ cell (400–5000 ppm), temperature and humidity over LoRaWAN on FPort 85, with a traffic-light LED for at-a-glance room status. The AM103 adds a 2.13-inch e-ink screen; the AM103L removes it and is quoted at a longer battery life. Three things matter most: CO₂ accuracy is ±(30 ppm + 3 % of reading) and therefore concentration-dependent, automatic background calibration assumes the room reaches fresh air, and the 640-record history is only 9 bytes per record. The battery figures assume a 10-minute interval at 25 °C; the AM103 is quoted at >4.5 years at SF7 and \~2.3 years at SF10 US915, the AM103L \~5 years and \~2.5 years.**
{% endhint %}

### What the AM103 and AM103L are — and what they are not

The Milesight AM103 and AM103L are the **3-in-1 indoor air-quality sensors** in the AM10x family: they measure **temperature, relative humidity and carbon dioxide** and report the three values over LoRaWAN. The CO₂ channel is a real **non-dispersive infrared (NDIR)** measurement, not an estimated indoor-air-quality index, and the front of the AM103 carries a **traffic-light LED indicator** that turns the CO₂ reading into a red/amber/green signal without anyone opening a dashboard. The AM103 has a **2.13-inch black-and-white e-ink screen**; the **AM103L** is the same sensor without a display and is quoted at a longer battery life.

![Milesight AM103 3-in-1 IAQ sensor with traffic-light indoor air-quality indication](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am103-am103l/visuai-iaq-indicators-for-instant-understanding/visual-iaq-1-traffic-light.png)

_The AM103 combines an NDIR CO₂ cell with temperature and humidity sensing and a traffic-light LED indicator for at-a-glance room status. Image: Milesight product page._

**What the AM103 is not.**

* **Not a TVOC, particulate or pressure sensor.** The AM103 reports temperature, humidity and CO₂. TVOC, PIR, illuminance, pressure and PM2.5/PM10 belong to the AM107, AM308 and AM300-series pages. If the project needs a full IAQ profile, choose the seven-in-one AM107 or an AM300-series model instead of adding a second AM103.
* **Not a calibrated laboratory analyser.** The NDIR cell is specified as **±(30 ppm + 3 % of reading)** over 0–50 °C, with 1 ppm resolution and a 400–5000 ppm range. That is a good HVAC and demand-controlled-ventilation grade, not a reference instrument for a certification laboratory. For a metrology-grade CO₂ reference, use a calibrated reference analyser alongside the sensor.
* **Not an outdoor sensor.** The enclosure is rated **IP30**, for dry indoor rooms only. A bathroom, kitchen with grease-laden air, cold store or façade needs a different model and a different ingress rating.
* **Not a display-only device.** Every reading is available on LoRaWAN on FPort 85. The LED and the e-ink screen are local indicators; they do not replace the network integration.
* **Not the same battery life as the AM102.** Adding the NDIR CO₂ cell and the indicator LED costs energy. The datasheet quotes AM103 **\~4.5 years** at SF7 EU868 and US915, **\~3 years** at SF10 EU868 and **\~2.3 years** at SF10 US915, at a 10-minute interval and 25 °C; the AM103L is quoted at **\~5 years**, **\~3.3 years** and **\~2.5 years** for the same three cases.
* **Not a device with a "send now" button.** The single button is a power/reset control. Reporting is scheduled, alarm-driven or replayed after a join; the AM103 does not provide a user report trigger like the TS201/TS30x probe family.
* **Not a humidity-only logger.** The CO₂ cell is the reason to buy this model; if CO₂ is not required, the AM102 is cheaper and lasts longer.

**Why the AM103 exists.** The AM103 is aimed at classrooms, meeting rooms, offices, libraries, museums, clinics and public buildings where CO₂ is the accepted proxy for ventilation adequacy. The traffic-light LED is the practical feature: a teacher or facilities officer can see when a room needs air without a phone, while the building management system receives the actual ppm value and can trend it. The AM103L serves the same rooms where the display would be hidden behind a ceiling grille or in a plant room, and the reduced bill of materials buys roughly half a year of extra quoted battery life.

### Order codes, box contents and accessories

| Item                 | Detail                                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| AM103                | 2.13-inch e-ink display, traffic-light LED, temperature / humidity / NDIR CO₂                                                          |
| AM103L               | Display-less sibling, same sensor set and radio, longer quoted battery life                                                            |
| Regional band        | Fixed at order; the workbook lists `MIL-AM103-868` and `MIL-AM103L` without a band suffix on the L row, so confirm the band in writing |
| Typical box contents | Sensor, 2 × ER14505 Li-SOCl₂ cells (or pre-installed, see the revision conflict below), wall-mount screws or 3M pad, quick start guide |
| Useful accessory     | Milesight SCT01 NFC commissioning tool, listed by IoT-Shop at €68.90 in the 18 December 2026 workbook                                  |

The AM103 does **not** ship with a power supply, USB cable or licence for a cloud platform. Power comes from the two ER14505 cells; the radio is the only data interface. There is no wired sensor output, no RS485 port and no relay output. If the site requires a local alarm contact, that has to be implemented on the network server or with a separate controller, not on this sensor.

### Specifications that drive the design

| Parameter             | AM103 / AM103L figure                                                                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CO₂ measurement       | NDIR, 400–5000 ppm, resolution 1 ppm, accuracy ±(30 ppm + 3 % of reading), 0–50 °C                                                                               |
| Temperature           | −20 to +60 °C; accuracy and resolution per the AM10x datasheet (typical ±0.2 °C at 25 °C; confirm the revision)                                                  |
| Humidity              | 0–95 % RH non-condensing; typical ±2 % RH at 25 °C                                                                                                               |
| Display               | 2.13-inch black-and-white e-ink on AM103; none on AM103L; e-ink operating range narrower than the sensor (see below)                                             |
| Local indication      | Red / amber / green traffic-light LED on the AM103/AM103L front face; multi-level CO₂ alarm                                                                      |
| History storage       | **640 entries**; each history record carries timestamp, temperature, humidity and CO₂                                                                            |
| Reporting interval    | Default 10 minutes; configurable; reporting and collection intervals are separate settings on some revisions                                                     |
| Battery               | 2 × 2700 mAh ER14505 Li-SOCl₂, replaceable; AM103 >4.5 y SF7 EU868 & US915, \~3 y SF10 EU868, \~2.3 y SF10 US915 at 10 min/25 °C; AM103L \~5 y, \~3.3 y, \~2.5 y |
| Operating environment | −20 to +60 °C sensor; 0–95 % RH non-condensing; **IP30**; indoor only                                                                                            |
| Mass / dimensions     | 182.5 g; 68 × 65 × 20.5 mm class enclosure (confirm revision drawing)                                                                                            |
| Radio                 | LoRaWAN 1.0.2 / 1.0.3, Class A, OTAA or ABP, FPort 85, AppEUI `24E124C0002A0001`                                                                                 |
| Certifications        | CE, CE (RED), FCC, ISED per the AM103 datasheet; confirm current certificate list for the ordered band                                                           |

**The two numbers people misread.** First, the battery table is a **10-minute, 25 °C** table at a stated spreading factor. At SF10, the AM103 falls from about 4.5 years to about 3 years in EU868 and to about 2.3 years in US915; the AM103L's advantage is real but not unlimited. Second, "±(30 ppm + 3 % of reading)" means the permissible error grows with concentration: at 1000 ppm the tolerance is about ±60 ppm (30 + 30), at 2000 ppm about ±90 ppm, and at 5000 ppm about ±180 ppm. A 50 ppm difference between two sensors at 1200 ppm is inside the stated band and is not by itself evidence of a faulty unit.

![AM103 display and visual IAQ indicators](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am103-am103l/visuai-iaq-indicators-for-instant-understanding/visual-iaq-3-data-display.png)

_The AM103 e-ink screen presents the current readings and status; the AM103L removes the screen but keeps the same LoRaWAN sensor set. Image: Milesight product page._

### Retailer listings and the procurement picture (18 December 2026)

The OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026 records two IoT-Shop listings for this family: **`MIL-AM103` at €203.37** and **`MIL-AM103L` at €181.95**, prices including 19 % VAT. That is a €21.42 premium for the display and a small discount for the display-less unit. The workbook also records the SCT01 NFC tool at €68.90.

Three procurement notes:

1. **The AM103L row has no band suffix.** `MIL-AM103L` is a shop SKU, not a Milesight order code, and the workbook shows no `-868` or `-915` suffix. Ask the seller to state the band on the invoice before a batch order; changing a band after delivery is not a configuration change, it is a different radio.
2. **Check the SKU verification field.** Rows whose SKU was confirmed on a product page are marked "Product page"; rows derived from a URL pattern are marked "URL-derived; verify". Treat the price as indicative until the seller confirms the exact order code and the revision.
3. **Price is not the only cost difference.** The AM103's screen is useful where installers and occupants need to see the reading, but it adds a glass panel and an e-ink driver to the BOM. In ceiling plenums or behind grilles, the AM103L is the rational choice.

### Hardware layout and installation

* **Front face.** The AM103 has the 2.13-inch e-ink display in the upper part and the traffic-light LED indicator below it. The AM103L has the same housing with a blank front panel; the LED indicator remains. Vent slots around the housing allow air to reach the CO₂ cell and the temperature/humidity element.
* **Button.** One button on the top/side. A short press refreshes the display on the display model; a long press powers the unit off or on. It is not a report trigger. The LED and button behaviour are documented in the AM103 user guide and vary slightly between hardware revisions.
* **NFC area.** On the front of the enclosure near the display. ToolBox reads and writes configuration over NFC; the phone must be within a few millimetres. Remove the case and hold the phone still until the app confirms the write.
* **Mounting.** Wall screws or the supplied 3M pad. Mount at breathing height (about 1.2–1.5 m in a room) away from windows, direct sunlight, radiators, door draughts and the exhale plume of a ventilation outlet. Do not mount inside a closed cabinet: the CO₂ reading will lag the room by many minutes.
* **Battery compartment.** On the rear. Fit both ER14505 cells with the polarity shown; do not substitute alkaline AA cells. The battery-percentage curve assumes Li-SOCl₂ chemistry.
* **Do not cover the vents.** Paint, labels, a decorative cover or a mounting bracket across the vent slots will bias both the CO₂ and humidity readings. Leave at least 50 mm of free air around the housing.

### First configuration: the settings that actually matter

Beyond the shared commissioning sequence later on this page, the AM103 has four settings that deserve a decision before the first join.

1. **CO₂ alarm thresholds.** The traffic-light LED and the alarm uplink are driven by configurable "bad" and "polluted" thresholds. The workbook/guide examples use **1500 ppm** for bad and **1000 ppm** for polluted; typical demand-controlled ventilation targets are lower (for example 800 ppm "good", 1000 ppm "polluted", 1500 ppm "bad"). Choose thresholds from the building's ventilation strategy, not from the factory example, and write them into the site record. Both thresholds are downlink-configurable with `ff 54`.
2. **Reporting interval.** Ten minutes is the battery-table assumption and is sensible for a classroom CO₂ sensor. A five-minute interval gives faster ventilation feedback but shortens battery life; a thirty-minute interval is too slow to see a lesson's CO₂ build-up. For a displayed unit, the screen refresh interval is separate from the network report interval on some firmware.
3. **CO₂ calibration mode.** The NDIR cell supports automatic background calibration (ABC) and manual zero/span calibration. Automatic background calibration assumes the room reaches fresh-air CO₂ (about 400 ppm) at some point in the calibration window; a continuously occupied 24-hour room can drift if ABC is left on. The downlink examples below show the `ff 39` auto-calibration window and `ff 1a` manual calibration commands. For a 24/7 occupied space, either disable ABC and schedule a periodic manual calibration with a reference gas, or confirm that the building genuinely reaches ambient CO₂ each day.
4. **Screen behaviour.** On the AM103, the e-ink display can be hibernated and its content selected. The screen is reflective and has a narrower operating temperature range than the sensor; below 0 °C or above +40 °C, do not rely on the screen as the only readout. On the AM103L there is nothing to configure.

### LoRaWAN identity and join behaviour

| Setting                              | Value / rule                                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| AppEUI                               | `24E124C0002A0001`                                                                                                   |
| FPort                                | **85**                                                                                                               |
| LoRaWAN version                      | 1.0.2 / 1.0.3 (confirm in ToolBox)                                                                                   |
| Class                                | **Class A**                                                                                                          |
| Join mode                            | OTAA recommended; ABP supported                                                                                      |
| Default AppKey (units since Q4 2025) | DeviceEUI repeated twice                                                                                             |
| Legacy default AppKey                | `5572404C696E6B4C6F52613230313823` (use only for older stock)                                                        |
| Default ABP DevAddr                  | Derived from the 5th–12th digits of the serial number; NwkSKey and AppSKey are the same ASCII hex per the user guide |
| Rejoin behaviour                     | OTAA only; link-check interval depends on whether the reporting interval is ≤35 min or >35 min (see guide)           |
| ToolBox default password             | `123456`                                                                                                             |

The AM103's join behaviour is standard Milesight: on OTAA, the device sends a JoinRequest, receives a JoinAccept and then sends a basic-information frame on the application port. The default AppKey changed for units produced since **Q4 2025** (DevEUI repeated twice) and older units use the legacy global key. Mixed stock from a distributor is common: keep both keys in the join-server test list for the first batch, then record the correct one per unit. If the join server reports a MIC failure, the key is wrong; if the gateway sees no JoinRequest, the problem is band, antenna, power or distance.

**Rejoin and link checks.** The AM103 user guide documents a rejoin mode (OTAA only) and link-check behaviour that changes with the reporting interval: at ≤35 minutes, the device sends LinkCheckReq every reporting interval or every double interval to validate connectivity; above 35 minutes, it sends link checks every reporting interval. This is a diagnostic feature, not a reason to shorten the report interval. If the network server does not answer link-check requests, the device may behave as if the link is lost, so confirm that the server supports the MAC command before enabling aggressive rejoin.

### Payload format and worked decodes

The AM103 payload uses the Milesight **channel (1 byte) + type (1 byte) + data (n bytes)** structure, little-endian. The channels on this model are: basic information (`01` battery, `02` temperature, `03` humidity, `04` CO₂, `05` alarm, `06` etc. per the current guide), plus `07 7d` for CO₂ in the periodic report and `20 ce` history records. The channel `ff` is reserved for settings, status and command replies.

| Channel / type | Meaning                        | Length            | Decode                                                           |
| -------------- | ------------------------------ | ----------------- | ---------------------------------------------------------------- |
| `01 75`        | Battery level                  | 1 byte            | `value` = % (0–100); `01 75 64` = 100 %                          |
| `03 67`        | Temperature                    | 2 bytes, signed   | `INT16 / 10` °C; `03 67 10 01` = 27.2 °C                         |
| `04 68`        | Humidity                       | 1 byte            | `value / 2` % RH; `04 68 71` = 56.5 %                            |
| `07 7d`        | CO₂ concentration              | 2 bytes, unsigned | `UINT16` ppm; `07 7d 13 03` = 787 ppm                            |
| `20 ce`        | History record                 | 9 bytes           | timestamp (4 B) + temperature (2 B) + humidity (1 B) + CO₂ (2 B) |
| `ff ...`       | Basic info / settings / status | variable          | Decode per guide; not a measurement                              |

**Periodic report example.** `01 75 64 03 67 10 01 04 68 71 07 7d 13 03` decodes as:

* `01 75 64` → battery **100 %**
* `03 67 10 01` → little-endian `0x0110` = 272 → **27.2 °C**
* `04 68 71` → `0x71` = 113 → **56.5 % RH**
* `07 7d 13 03` → `0x0313` = 787 → **787 ppm CO₂**

**Alarm report example.** `07 7d 0a 06` → `0x060a` = 1546 ppm. This is an alarm/notification frame: the presence of the CO₂ channel with the alarm context is what the server should route to an alert rule, not the absolute value alone. The alarm thresholds are configurable (`ff 54`), so a 1546 ppm frame is only "bad" if the configured threshold is below 1546 ppm.

**History record example.** `20 ce d3 02 ...` — the CO₂ field `d3 02` is `0x02d3` = **723 ppm**. A complete 9-byte record is: timestamp (4 B, little-endian seconds), temperature (2 B signed /10), humidity (1 B /2), CO₂ (2 B unsigned). Do not assume the record order from a different Milesight model: the AM103's history format is 9 bytes and includes CO₂, whereas the AM102's shorter record does not.

**A sign/scaling trap.** Temperature is signed; a negative reading like −2.5 °C is `0xFFE7` and decodes to −25/10. If your decoder shows 6553.5 °C, you are reading the signed field as unsigned. Humidity is one byte divided by two: 113 → 56.5 %, not 113 %. CO₂ is an unsigned 16-bit integer; 787 ppm is `0x0313`, not `0x1303` (that would be 4867 ppm).

### Downlink commands for the AM103

Downlinks are sent on FPort 85 and are acknowledged by the device's reply. The commands most often used on this model are listed below; the full table is in the AM103 user guide, and the exact payload length matters — a truncated command can be accepted by the network server and ignored by the device.

| Function                         | Command                    | Example                                             | Notes                                                                                     |
| -------------------------------- | -------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| CO₂ calibration                  | `ff 1a`                    | `ff 1a 03` = manual calibration                     | `00` factory calibration, `03` manual; confirm the mode in the guide before use           |
| Automatic background calibration | `ff 39` (5 bytes)          | `ff 39 a8 00` → 168 h                               | Window is a 16-bit value in hours; the example sets 168 h (7 days)                        |
| CO₂ reference value              | `ff 87` (3 bytes)          | `ff 87 90 01` → 400 ppm                             | `0x0190` = 400 ppm; use only after the room has stabilised at the reference concentration |
| Screen content                   | `ff f0` (4 bytes)          | `ff f0 07 00` → bitmask `0x0007`                    | Selects which values are shown on the e-ink display; confirm bits in the guide            |
| Bad / polluted thresholds        | `ff 54` (5 bytes)          | `dc 05` = 1500 ppm bad; `e8 03` = 1000 ppm polluted | Two UINT16 ppm thresholds; the example encodes 1500 and 1000                              |
| Reporting interval               | `ff 03` (2 bytes, seconds) | `ff 03 b0 04` = 1200 s (20 min)                     | `0x04b0` = 1200; use the current guide's interval command for the exact model             |
| Reboot                           | `ff 10 ff`                 | `ff 10 ff`                                          | Reboots the device; settings are retained                                                 |
| LED control                      | `ff 2f`                    | `ff 2f 00` = off; `ff 2f 01` = on                   | Useful in bedrooms and wards where a blinking indicator is unwelcome                      |

**Reading a reply.** When a command takes effect, the device replies with a status frame (typically channel `fe` plus the command type and result). Do not treat a downlink as successful until the reply has been received and logged. A reply with an error code means the parameter was rejected — usually out of range, wrong length, or not supported by the installed firmware. If no reply arrives, check Class A timing: the device only listens after an uplink, so allow at least one reporting interval.

### History, storage and retransmission

The AM103 stores **640 records** in its local history ring buffer. At a 10-minute reporting interval that is about **4.4 days** of data; at 5 minutes about 2.2 days. The buffer is a ring: the oldest record is overwritten when it is full. Records are uploaded on history enquiry and can be replayed after a network outage depending on the retransmission settings.

**History enquiry.** Send `fd 6b` (time-point query, 4-byte timestamp), `fd 6c` (time-range query, 8 bytes: start and end) or `fd 6d ff` (all stored records). The device replies with `fc 6b` or `fc 6c` and a status byte: `00` = success, `01` = invalid parameter, `02` = no data. A range query returns at most **300 records per request**; for a longer outage, page through the range with successive start/end times. The device's timestamp is local to its configured time zone/DST setting — confirm the time-zone command before correlating history with server logs.

**Retransmission.** After a join or a network outage, the device can retransmit stored records. The retransmission policy is configured separately from the report interval, and the battery cost of replaying hundreds of records is real. For a site with unreliable coverage, size the battery budget for the retransmission and set the storage policy so the sensor does not spend days replaying old data after a gateway outage.

### Battery budget and the 10-minute assumption

The datasheet's AM103 battery figures assume a **10-minute reporting interval at 25 °C** and a stated spreading factor. A simple planning table:

| Scenario    | AM103 quoted | AM103L quoted |
| ----------- | ------------ | ------------- |
| SF7, EU868  | >4.5 years   | \~5 years     |
| SF7, US915  | >4.5 years   | \~5 years     |
| SF10, EU868 | \~3 years    | \~3.3 years   |
| SF10, US915 | \~2.3 years  | \~2.5 years   |

The CO₂ cell is a continuous measurement, so the AM103's battery life is lower than the AM102's even before the screen is considered. The traffic-light LED and the display add to the budget. If the project needs a five-year maintenance interval at SF10 in US915, the AM103L is the only model in this family with a chance of meeting it, and even then the quoted 2.5 years assumes the 10-minute interval and 25 °C. Derive the site budget from the actual interval, spreading factor and temperature; do not quote the headline "5 years" without the qualifiers.

### Deployment and acceptance checklist

**Where to mount.** At breathing height, on an interior wall away from direct sun, windows, doors, ventilation outlets, radiators and occupant exhalation. In a classroom, avoid the teacher's desk zone and the window wall; in an office, avoid the ceiling plenum and the printer room. A CO₂ sensor responds to the room's mixed air, so a position that samples one person's breath will read high and a position behind a curtain will read low.

**Commissioning acceptance checklist.**

* [ ] DevEUI, AppEUI, band and firmware version recorded; label photographed.
* [ ] OTAA join observed at the gateway and the network server; AppKey rule (Q4 2025 vs legacy) documented.
* [ ] First application uplink on FPort 85 decoded to battery, temperature, humidity and CO₂.
* [ ] Two consecutive periodic reports at the configured interval, with the values changing plausibly (breath test near the vent raises CO₂ within a minute or two).
* [ ] CO₂ alarm threshold and traffic-light behaviour tested with a known reference (a calibrated gas or a reference sensor), and the alarm uplink observed.
* [ ] History enquiry `fd 6c` returns records; at least one history record decodes to the same values as the live report.
* [ ] Screen content and hibernation set on the AM103; screen off/hidden on the AM103L; LED behaviour confirmed.
* [ ] Battery level at installation recorded and replacement date estimated from the interval/SF table.
* [ ] Mounting position documented, vents unobstructed, device within gateway coverage with margin.

### Troubleshooting

| Symptom                                                 | Likely cause                                                                               | What to do                                                                                                                                  |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| No JoinRequest at gateway                               | Wrong band, dead battery, device powered off, antenna orientation                          | Confirm the band suffix, check both cells and polarity, press-and-hold power to wake, move within 10 m of the gateway                       |
| JoinRequest seen, JoinAccept not accepted (MIC failure) | Wrong AppKey                                                                               | Try the Q4 2025 DevEUI+DevEUI key and the legacy key; confirm DevEUI in the server is not typo'd                                            |
| Join accepted but no decoded payload                    | Decoder on the wrong port, missing formatter, wrong decoder                                | Confirm FPort 85, install the AM103 decoder, test with `01756403671001046871077d1303`                                                       |
| CO₂ reads 400 ppm permanently in an occupied room       | ABC enabled in a 24/7 occupied room, obstructed vents, sensor mounted in a dead air pocket | Check vents and position, review `ff 39` ABC and `ff 1a` calibration policy                                                                 |
| CO₂ jumps by hundreds of ppm after calibration          | Manual calibration done before the sensor stabilised                                       | Leave the sensor powered for the warm-up period, use a known reference, repeat calibration                                                  |
| Temperature reads high                                  | Direct sunlight, near a radiator or on a south wall                                        | Relocate; do not apply a software offset to hide a siting error                                                                             |
| Humidity stuck at 95 % or 0 %                           | Condensation or a saturated element                                                        | Dry the room, check for water ingress, replace the unit if the element has been contaminated                                                |
| Battery drains faster than the table                    | SF10 or worse, short report interval, confirmed uplinks, retransmission after outages      | Adjust ADR and interval, count retries in the server, recalculate the budget                                                                |
| LED always red                                          | Threshold set too low, ABC not settled, or a real high-CO₂ room                            | Read the ppm trend and the alarm threshold; do not disable the alarm to hide a ventilation problem                                          |
| History query returns `02`                              | No stored records in the requested range, or the timestamp/time-zone is wrong              | Check the device clock and time zone, widen the range, query `fd 6c` with a valid 8-byte range                                              |
| Downlink ignored                                        | Class A timing, wrong length, unsupported firmware                                         | Wait for the next uplink; re-check the command length against the guide; update firmware if the command is newer than the installed version |

### Frequently asked questions

**What is the difference between AM103 and AM103L?** The AM103 has a 2.13-inch e-ink screen and the AM103L does not. The sensor set (temperature, humidity, NDIR CO₂), radio, LED indicator logic and payload are the same. The AM103L is quoted at roughly half a year more battery life because the display is removed.

**Is the CO₂ value a true measurement or an index?** It is a true NDIR measurement in ppm, with a specified accuracy of ±(30 ppm + 3 % of reading) from 0–50 °C. It is not a laboratory analyser, but it is a real CO₂ channel, unlike an estimated IAQ index.

**What does the traffic-light LED mean?** The LED maps the CO₂ reading to configurable "good / polluted / bad" bands. The default/example thresholds in the guide are 1000 ppm and 1500 ppm, but the thresholds are downlink-configurable with `ff 54`; confirm what is configured on the unit.

**How many records does the AM103 store?** 640 entries, 9 bytes each, including temperature, humidity and CO₂. At 10 minutes that is about 4.4 days of history.

**Can I use the AM103 outdoors?** No. IP30 and an indoor sensor. Use the EM300-TH or EM320-TH for outdoor temperature and humidity; there is no IP67 CO₂ model in this family.

**How long does the battery last?** Quoted at 10 minutes and 25 °C: AM103 >4.5 y at SF7 EU868/US915, \~3 y at SF10 EU868, \~2.3 y at SF10 US915; AM103L \~5 y, \~3.3 y, \~2.5 y. Any change in interval, SF or temperature changes the answer.

**What is the default AppKey?** Units produced since Q4 2025 use DevEUI + DevEUI; older units use the legacy global default. The AppEUI is `24E124C0002A0001` and the data port is 85.

**Can I calibrate the CO₂ sensor?** Yes, with caveats. The guide provides factory/manual calibration (`ff 1a`), automatic background calibration (`ff 39`, with a 168 h example) and a CO₂ reference value (`ff 87`, with a 400 ppm example). Automatic background calibration assumes the room reaches fresh air; in a continuously occupied room, review the policy with a calibrated reference.

**Does the AM103 have a buzzer?** No. The local indication is the traffic-light LED and the e-ink screen (AM103 only). A buzzer is a feature of other Milesight products, such as the GS301/GS601 and the AM300-series models that are specified with one.

**Which gateway and network server?** Any LoRaWAN 1.0.2/1.0.3 gateway and network server that supports the band and FPort 85: Milesight UG6x gateways with the Milesight Development Platform, TTN, ChirpStack, Helium, ThingsBoard or a custom LNS. The AM103 is not tied to a Milesight cloud.

**What is the reporting interval range?** The AM103 guide documents a default 10-minute report and the `ff 03` interval command with examples such as 20 minutes (`ff 03 b0 04`). Confirm the exact range and the separate collection interval in the current user guide; the battery table assumes 10 minutes.

### Downloads and official references

| Document                  | What it is                                                       | Link                                                                                     |
| ------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| AM103 & AM103L datasheet  | Ranges, accuracy, battery table, certifications                  | `https://resource.milesight.com/milesight/iot/document/am103%26am103l-datasheet-en.pdf`  |
| AM103 & AM103L user guide | ToolBox steps, LoRaWAN chapter, full payload and downlink tables | `https://resource.milesight.com/milesight/iot/document/am103%26am103l-user-guide-en.pdf` |
| Product page              | Features, images, related products                               | `https://www.milesight.com/iot/product/lorawan-sensor/am103-am103l`                      |
| Sensor decoders (GitHub)  | Reference JavaScript decoders                                    | `https://github.com/Milesight-IoT/SensorDecoders`                                        |
| Milesight download centre | Current firmware and document revisions                          | `https://www.milesight.com/iot/resources/download-center/`                               |
| Milesight support portal  | Tickets and knowledge base                                       | `https://support.milesight-iot.com`                                                      |

### References, conflicts and gaps in the sources

This page is written from the **Milesight AM103/AM103L datasheet** and **AM103/AM103L user guide** (English revisions on the Milesight resource server, reviewed 27 December 2026), the Milesight AM103 product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026. Every numeric figure is quoted from those sources or explicitly labelled as a planning estimate.

1. **Battery pre-installation and pack contents vary by revision.** The current user guide and older stock differ on whether the ER14505 cells are pre-installed or packed loose. Check the guide revision and the physical unit before writing an incoming-inspection step.
2. **The AM103L retailer SKU has no band suffix.** `MIL-AM103L` in the 18 December 2026 workbook is a shop SKU without `-868`/`-915`; confirm the band in writing. The AM103 row is `MIL-AM103-868`.
3. **AppKey default depends on production date.** Units since Q4 2025 use DevEUI + DevEUI; older units use the legacy global key. Mixed distributor stock needs both keys during commissioning.
4. **The e-ink operating range is narrower than the sensor.** The sensor is specified to −20…+60 °C, but the e-ink display has a narrower range; the datasheet does not fully define what the screen shows outside it. The AM103L has no display, so it avoids this limitation.
5. **CO₂ accuracy is concentration-dependent.** "±(30 ppm + 3 % of reading)" is not ±30 ppm at all concentrations; at 2000 ppm the tolerance is about ±90 ppm. This is a specification, not a fault.
6. **Automatic background calibration can be wrong for 24/7 rooms.** The guide provides ABC, but ABC assumes a periodic return to fresh air. A continuously occupied room needs a manual calibration policy and a reference measurement.
7. **The traffic-light thresholds in the examples are not universal standards.** 1000/1500 ppm are example values, not a building code. Set thresholds from the room's ventilation target and record them.
8. **The user guide is the authority for downlink lengths.** Commands such as `ff 54` and `ff f0` are easy to send with the wrong length. Check the current guide and the installed firmware before scripting mass downlinks.

### Commissioning the AM103 / AM103L without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every AM103 / AM103L revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. The AM103L is the display-less variant: record that in the asset register and do not apply AM103 screen settings to it. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook prices are IoT-Shop listings including 19 % VAT on 18 December 2026; confirm the exact band before ordering.

### LoRaWAN network-server settings that matter

The AM103 / AM103L is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [AM102 / AM102L](milesight-am102-am102l-indoor-iaq-sensor.md) · [AM104 / AM107](milesight-am104-am107-indoor-ambience-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
