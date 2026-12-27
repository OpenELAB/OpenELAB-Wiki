---
description: >-
  Milesight WS201 smart fill level sensor guide: 1–55 cm time-of-flight ranging,
  1 mm resolution, tissue-box depth and remaining amount, two threshold alarms,
  hibernate, LoRaWAN payloads and downlinks,
keywords:
  - Milesight WS201
  - WS201 fill level sensor
  - MIL-WS201-868M
  - WS201 datasheet
  - WS201 user guide
  - time-of-flight fill level
  - tissue box sensor
  - LoRaWAN fill level
  - smart restroom consumables
  - WS201 payload decoder
  - WS201 threshold alarm
  - remaining amount percentage
  - hibernate mode WS201
  - CR2450 LoRaWAN sensor
  - WS201 battery life
  - WS201 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS201 Smart Fill Level Monitoring Sensor: Time-of-Flight Fill Level, LoRaWAN Payload, Batt

{% hint style="info" %}
**The Milesight WS201 is a battery-powered time-of-flight sensor that sits on top of a tissue box or small container and reports how full it is. A 1–55 cm range, ±1 cm accuracy, 1 mm resolution and 25° ±5° beam measure the distance down to the contents; the device converts that to a remaining amount with up to two alarm thresholds. It is a LoRaWAN Class A end device configured over NFC in Milesight ToolBox, powered by one 590 mAh CR2450 cell, and rated IP30 for protected indoor locations.**
{% endhint %}

### What the WS201 is — and what it is not

The WS201 addresses a narrow, practical problem: you cannot see the level of consumables inside a closed container, so you learn about it only when someone reports an empty box. Mounted face down on the top of a tissue box, dispenser or small bin, the sensor sends an optical pulse, times the reflection from the contents and reports the distance in millimetres together with a remaining amount in percent. Milesight positions it for airports, hotels, shopping malls and scenic spots — washroom and facility sites with many identical points and no staff to inspect them.

It is a close-range consumables sensor, and the limits matter as much as the features.

| Not this                                | Consequence                                                                                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A tank, silo or truck level gauge       | Working range is 1–55 cm from the sensor face to the contents with a 25° cone. It is not a radar for metres-deep tanks, and anything outside the beam is invisible. |
| A contact float or conductivity probe   | Measurement is optical time-of-flight. There is no probe in the product; the surface must be visible from above.                                                    |
| A LoRaWAN gateway or controller         | WS201 is an end device needing a gateway and network server. The guide documents no Milesight D2D setting for this model.                                           |
| A billing-grade or reference instrument | Milesight states that the device is not intended as a reference sensor. ±1 cm is a consumables indicator, not a metrology instrument.                               |
| An outdoor or wash-down device          | IP30 and −10 to +60 °C are for protected indoor sites. Water on the lens, condensation or a jet of cleaning fluid is outside the specification.                     |
| A general-purpose distance sensor       | The firmware and payload are built for fill level: tissue-box depth, remaining amount and threshold alarms, not arbitrary ranging.                                  |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one row for the WS201:

| Workbook row | SKU              | Listing                                           | Price (snapshot) |
| ------------ | ---------------- | ------------------------------------------------- | ---------------- |
| 110          | `MIL-WS201-868M` | WS201 Smart Fill Level Monitoring Sensor, 868 MHz | €55.81           |

The workbook name is a purchasing summary. The order code selects the radio band, and the box contents are fixed by the packing list: **1 × WS201, 1 × CR2450 battery, 1 × 3M tape, 1 × mirror cleaning cloth, 1 × quick start guide**, plus an **optional magnetic mounting kit** (added in user guide V1.1, 26 November 2025). The magnetic kit is not part of the standard packing list; order it separately or confirm it with the supplier. The guide lists no other accessory.

| Item                   | Documented value                                                                                |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| Measuring principle    | Time-of-flight (ToF) optical ranging, non-contact                                               |
| Measuring range        | 1–55 cm from the sensor face to the object                                                      |
| Accuracy / resolution  | ±1 cm / 1 mm                                                                                    |
| Field of view          | 25° ±5°                                                                                         |
| Reported values        | Distance (mm) and remaining amount (%), up to two alarm thresholds                              |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna                                                  |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4             |
| TX power / sensitivity | 16 dBm (868), 22 dBm (915), 19 dBm (470); −132 dBm at 300 bps                                   |
| Battery                | 1 × 590 mAh CR2450; quoted 3.6 y at SF7 (EU868/US915), 2.3 y at SF10 EU868, 2.7 y at SF10 US915 |
| Enclosure / weight     | 66 × 38 × 12 mm; 24.7 g with battery (18.1 g without); ABS + PC, flame-retardant white          |
| Protection / climate   | IP30; −10 to +60 °C; 0–95 % RH non-condensing                                                   |
| Configuration          | NFC with Milesight ToolBox; default password `123456`                                           |
| Approvals              | CE, FCC; RoHS                                                                                   |

The band list is the important sourcing detail. `868M` in the SKU identifies the EU868 (or related 868 MHz) variant; confirm which of the listed frequency plans the ordered unit is set to and that the gateway and network server use the same plan. The device's band is a firmware setting, not a label you can change by editing a menu without matching the radio hardware, so keep the order code, the label and the ToolBox reading consistent.

### Time-of-flight measurement: how the reading is produced

The sensor emits and times a short optical pulse; the round trip gives the distance to the reflecting surface. Three documented settings shape the result:

* **Tissue box depth** — the distance from the bottom of the container to the sensor, range 1.0–55.0 cm. This is the reference the device uses to calculate how full the container is.
* **Collecting interval** — how often the ToF sensor measures the distance, default 30 min, range 1–1080 min.
* **Reporting interval** — how often the device sends the measured data and battery level to the network server, default 1080 min, range 60–1080 min.

The remaining amount is calculated from the measured distance and the configured tissue-box depth. When the difference between the tissue-box depth and the measured distance becomes smaller than the remaining-amount alarm value, the device reports the threshold alarm instantly. The alarm value itself is set as a percentage: **remaining amount alarm value = tissue box depth × alarm threshold**, with a default threshold of 30 % and at most two alarm thresholds. A threshold of 30 % on a 20 cm deep box therefore alarms at 6 cm of remaining height.

Because the measurement is optical, the quality of the reflection matters. A tissue or paper surface is diffuse and stable; shiny foil sachets, transparent lids, curved surfaces, strong sunlight or an infrared source in the beam, glass and mirrors, dust and water droplets all degrade or deflect the reflection. The guide instructs the installer to avoid strong light and direct sunlight in the detection area, not to install close to glass or mirror, not to touch the lens, to clean it with the supplied mirror cleaning cloth if dusty, and to keep water away from the device. The internal damp-proof coating is there to help in humid washroom air, not to certify the unit for immersion.

The unit must be horizontal, placed on top of the object it measures, with a clear path to the contents. Tilting it angles the 25° beam and changes the distance geometry: the measured distance is then to whatever the beam strikes first, and the remaining-amount calculation no longer means what it says.

### Uplink payloads: basic information, periodic and alarm reports

Uplinks are hex records in little-endian order, consisting of channel, type and data bytes, on application port 85.

**Basic information** is sent on join. The documented example is:

```
ff0bff ff0101 ff166791d19604050005 ff090100 ff0a0101 ff0f00
```

| Field                      | Bytes | Example decoding               |
| -------------------------- | ----- | ------------------------------ |
| Power on (`ff 0b`)         | 1     | `ff` — device is on            |
| Protocol version (`ff 01`) | 1     | `01` = V1                      |
| Serial number (`ff 16`)    | 8     | `6791d19604050005` — 16 digits |
| Hardware version (`ff 09`) | 2     | `0100` = V1.0                  |
| Software version (`ff 0a`) | 2     | `0101` = V1.1                  |
| Device type (`ff 0f`)      | 1     | `00` = Class A                 |

**Periodic report** (default every 1080 minutes):

| Field            | Channel / type | Bytes | Encoding                                              |
| ---------------- | -------------- | ----- | ----------------------------------------------------- |
| Battery level    | `01 75`        | 1     | UINT8, %                                              |
| Distance         | `03 82`        | 2     | UINT16, mm                                            |
| Remaining amount | `04 d6`        | 1     | UINT8, %; `ff` when the threshold setting is disabled |

Worked example: `017562 03821b00 04d62e` decodes to battery `62` hex = 98 %, distance `1b 00` → `00 1b` = 27 mm, remaining amount `2e` = 46 %. **Alarm report** example: `03821800 04d614` decodes to distance `18 00` → 24 mm and remaining amount `14` = 20 %.

Two details in the format are easy to misread. First, the 16-digit serial number in `ff 16` is eight bytes, unlike the 12-digit (`ff 08`, six-byte) serial number on other WS models — a decoder that assumes six bytes will shift every following field. Second, a remaining amount of `ff` means the threshold is disabled, not 255 %; a decoder that prints 255 % will show an impossible value. The guide's reporting-interval description on the ToolBox page is a copy-paste from another product and refers to "people counting data". The WS201 does not count people; the interval applies to the fill-level data and battery level.

### Downlink commands: intervals, depth, hibernate and thresholds

Downlinks are sent on port 85. The guide documents these commands:

| Purpose             | Command             | Bytes | Notes                                                                                                                |
| ------------------- | ------------------- | ----- | -------------------------------------------------------------------------------------------------------------------- |
| Reboot              | `ff 10 ff`          | 1     | Device restarts and rejoins                                                                                          |
| Collecting interval | `ff 02` + UINT16 s  | 2     | How often the ToF measures                                                                                           |
| Reporting interval  | `ff 03` + UINT16 s  | 2     | `ff03b004` = `04b0` = 1200 s = 20 min; `ff036810` = `1068` = 4200 s = 70 min                                         |
| Tissue box depth    | `ff 76` + UINT16 mm | 2     | `ff76f401` = `01f4` = 500 mm. The table prints "Unit: min" — an error; the example and the parameter are millimetres |
| Hibernate period    | `ff 75` + 6 bytes   | 6     | e.g. `ff75 01 e001 ec04 ff` = enable, 08:00–21:00, Monday to Sunday                                                  |
| Threshold alarm     | `ff 06` + 9 bytes   | 9     | See below                                                                                                            |

The threshold command packs the selector and the value into one message: byte 1 bits 0–2 select threshold 1 (`001`) or 2 (`010`), bit 6 enables the threshold and bit 7 enables the alarm-dismiss report; bytes 4–5 hold the maximum value (the threshold percentage, little-endian). The worked example `ff06 c8 0000 3200 00000000` has byte 1 `c8` = `11 001 000` — dismiss report enabled, threshold enabled, threshold 1 — and value `32 00` → `00 32` = 50 %. When the remaining amount leaves the threshold band, the device reports an alarm-dismiss packet if that bit is set.

The hibernate command stops detecting and reporting during the configured period. Its six bytes are: byte 1 enables (`01`) or disables (`00`), bytes 2–3 are the start time in minutes from midnight, bytes 4–5 the end time in minutes, and byte 6 is a weekday mask where bit 0 and bits 1–7 cover the days (`ff` = all days). The example's `e001` = 480 minutes = 08:00 and `ec04` = 1260 minutes = 21:00.

### LoRaWAN radio, network settings and the D2D gap

The WS201 is a Class A LoRaWAN device with an internal antenna. ToolBox exposes the standard settings: Device EUI from the label, AppEUI `24E124C0002A0001`, application port 85, LoRaWAN 1.0.2 or 1.0.3, OTAA or ABP, and the AppKey rule (Device EUI twice since Q4 2025; the earlier default is `5572404C696E6B4C6F52613230313823`). ABP uses the same legacy string for NwkSKey and AppSKey and derives DevAddr from digits 5–12 of the serial number.

Supported frequency plans are CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 through AS923-4 — note this is a longer list than some other WS models, which list AS923 only. When US915 or AU915 is used with the default settings of a Milesight gateway, set the channel index to 8–15. With ADR enabled the network server manages spreading factor and TX power; with ADR disabled the device transmits at the configured SF. Rejoin mode (OTAA only) uses LinkCheckReq at the reporting interval or every second interval to validate connectivity and rejoins when there is no response. The radio transmits at 16 dBm (868 MHz), 22 dBm (915 MHz) or 19 dBm (470 MHz) with −132 dBm sensitivity at 300 bps.

There is no Milesight D2D entry in the WS201 guide. Unlike the WS202, WS203, WS301 and WS303, this model is not documented as a D2D controller, so a design that relies on gateway-free direct control should use one of those models or route the alarm through the network server instead.

### Power, battery life and environmental limits

Power is one 590 mAh CR2450 coin cell. The quoted life figures are:

| Scenario (60-min report interval, lack-of-paper twice a day, 13 working hours a day, 25 °C) | Quoted life |
| ------------------------------------------------------------------------------------------- | ----------- |
| SF7, EU868                                                                                  | \~3.6 years |
| SF7, US915                                                                                  | \~3.6 years |
| SF10, EU868                                                                                 | \~2.3 years |
| SF10, US915                                                                                 | \~2.7 years |

The scenario is specific and the difference between the top and bottom rows is the spreading factor, which is the single largest lever the network has over battery life. Two short reports a day in the "lack of paper" example represent the alarm traffic; a site with far more threshold crossings must expect proportionally shorter life. The default reporting interval is 1080 minutes (18 hours), the longest the device allows, and that default is chosen for battery life. Shortening it for a pilot and forgetting to restore it is a common way to halve the useful life of a fleet.

Mechanically the unit is 66 × 38 × 12 mm, 24.7 g with the battery, 18.1 g without. Its flame-retardant ABS + PC housing is IP30, so it is protected from fingers and dust ingress is not the main risk but water is entirely out of scope. Operating temperature is −10 to +60 °C and relative humidity 0–95 % non-condensing. Both have a direct effect on the optical path: condensation, frost or a dirty window will end the measurement before the radio or battery fails.

### Settings, thresholds and time synchronisation

The ToolBox settings page for this model covers: reporting interval (60–1080 min, default 1080), collecting interval (1–1080 min, default 30), tissue box depth (1.0–55.0 cm), up to two alarm thresholds (default 30 %, integer 0–100), alarm dismiss report, hibernate mode and period, LED, and the device password. A threshold alarm is evaluated from the tissue-box depth and the measured distance, so a wrong depth setting produces a wrong alarm point even though every readout looks plausible.

Time is used for scheduling and for the alarm-dismiss record. Two synchronisation routes are documented: from the phone in ToolBox (which sets the time and the time zone), or over the air from a network server that supports device time synchronisation — the Milesight gateway embedded network server is the example. The network route requires LoRaWAN 1.0.3; the device sends a DeviceTimeReq MAC command after joining and repeats it every five days. Network sync conveys the time but not the time zone, which must be set in ToolBox.

### Network commissioning with NFC ToolBox

Commissioning is done entirely over NFC:

1. Install Milesight ToolBox from Google Play or the App Store, enable NFC and select NFC mode.
2. Hold the phone's NFC area to the sensor and tap Read. Confirm the Device EUI and serial number match the label.
3. Open the network settings, choose OTAA or ABP, select the frequency plan that matches the gateway, and (for US915 or AU915 with a Milesight gateway) set the channel index 8–15.
4. Set the reporting interval, collecting interval, tissue-box depth and thresholds; change the password from `123456`.
5. Tap Write, then read again to confirm the values were stored.

The reset button is inside the cover and is normally not needed. Holding it for more than 3 seconds reboots the device (LED blinks slowly); holding it for more than 10 seconds restores factory defaults (LED blinks quickly). A quick press shows the status: light on means the device is on, off means it is off. Because the button is internal, the guide recommends doing everything in ToolBox over NFC.

### Deployment, installation and site layout

Installation is two steps and one orientation rule: the device must lie horizontally on top of the object with a clear optical path, and it must be fixed so that it stays there.

* **3M tape**: paste the tape on the back of the device, remove the protective layer, place it on the flat surface, then remove the remaining protective film from the sensor window.
* **Optional magnetic mounting kit**: attach the hard magnet to the back of the device and the soft magnet to the mounting surface; after both are fitted the unit holds magnetically.
* **Site rules**: stay within gateway range, avoid placing the unit inside a metal enclosure; avoid strong light, direct sunlight or an IR LED in the detection area; do not install close to glass or mirror; do not touch the lens; keep dust off the window and clean it with the mirror cleaning cloth; keep water away.

Typical positions are the top of a wall-mounted tissue dispenser in a washroom, a box on a housekeeping trolley, a dispenser in a hotel corridor or a bin in a terminal. The sensor reads a level from the top of the container, so the container opening must be directly below the lens and the contents must not press against the sensor. A box that is overfilled or a protruding tissue close to the lens will read as a very small distance, i.e. nearly full, until the gap reappears.

### Maintenance and battery replacement

Slide the back cover off (insert a fingernail or a tool in the centre groove), lift out the CR2450 cell and fit a new one with the positive face up; the device powers on automatically when the battery is inserted. Refit the cover aligning the holes. After a replacement, confirm the device has rejoined — the basic-information packet on the network server is the quickest confirmation — and check that the time is still correct, because a battery removal resets or disturbs the clock.

Cleaning is the other routine task: inspect the window for dust, cobwebs and condensation and wipe with the mirror cleaning cloth. In a washroom, a cleaning spray aimed at the sensor is more damaging than dust; schedule cleaning of the surrounding surface around the device rather than over it. Check that the tape or magnetic mount has not shifted the horizontal alignment.

| Symptom                             | Likely cause                                                           | Check                                                                        |
| ----------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| No uplinks at all                   | No join; wrong band or channel plan; flat cell                         | Basic information packet on the server, band setting, battery voltage        |
| Distance stuck at 1 cm or 55 cm     | Obstruction within 1 cm, or no reflective surface within range         | Beam path, container depth, whether the box is open below the lens           |
| Reading jumps or drifts             | Surface changed (foil, plastic), sunlight or IR source, dirty window   | Test with a stable paper target, shade the sensor, clean the lens            |
| Alarm fires at the wrong fill level | Tissue-box depth or threshold set incorrectly                          | Depth in cm, threshold %, remaining-amount field in the last periodic report |
| Remaining amount shows 255 %        | The field is `ff`, threshold disabled                                  | Enable at least one threshold in ToolBox                                     |
| Battery percentage drops fast       | Short report or collecting interval; cold site; poor link with retries | Restore intervals, check SF/ADR and signal at the mount point                |
| Values stop during the evening      | Hibernate period configured                                            | Check the hibernate schedule and disable if unintended                       |

### Frequently asked questions

**Does the WS201 need a gateway?** Yes. It is a LoRaWAN end device; it needs a gateway and a network server (or Milesight IoT Cloud / the Milesight Development Platform through a gateway). There is no D2D mode in its guide.

**Can it measure a liquid in a tank?** Not as specified. The range is 1–55 cm to the surface, the beam is 25°, and the guide's warnings about water, condensation and reflective surfaces make a washroom consumables box its intended use. A tank application needs a different sensor family.

**How do I know how full the box is?** The periodic report gives the distance in millimetres and the remaining amount in percent, calculated from the tissue-box depth you configured. The percentage is only as good as that depth setting.

**What is the maximum alarm count?** Two thresholds, with an optional alarm-dismiss report when the remaining amount leaves the threshold band, plus a low-battery alarm at 1 %.

**Why does the guide mention "people counting data"?** It is a copy-paste error from another product in the reporting-interval description. The WS201 reports fill-level data and battery level only.

**Which battery?** One CR2450 coin cell, 590 mAh. Use a fresh cell of the same type; the guide does not support alternatives.

**How long does the battery really last?** Quoted 2.3–3.6 years depending on spreading factor, for a 60-minute report interval, two lack-of-paper events a day and 13 working hours a day at 25 °C. Your interval, trigger rate, temperature and radio condition will change it.

### LoRaWAN end-device architecture, sensing chain and data model

**WS201 is a consumables indicator built on one time-of-flight distance.** The order code selects the band (the workbook row is `MIL-WS201-868M`), not the function: every WS201 is a 1–55 cm, ±1 cm, 1 mm-resolution optical ranger with a 25° ±5° cone, plus firmware that subtracts the measured distance from a configured tissue-box depth to give a remaining amount in percent. Record the depth in centimetres, the threshold percentages and the label serial number in the asset register, because the same hardware behaves differently with a different depth.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS201 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**The measuring chain has three settings before the radio.** The sensor wakes on the collecting interval (1–1080 min, default 30), fires an optical pulse at the contents and reads the round trip as a distance in millimetres. The tissue-box depth (1.0–55.0 cm) is then subtracted to give the remaining amount, and up to two percentage thresholds (default 30 %) decide whether an alarm packet is produced. Because the alarm is computed, not measured, a wrong depth produces a plausible percentage and a wrong alarm point. Dust, condensation, direct sunlight or an IR emitter in the field corrupt the distance directly.

| Layer                | What to verify                                                            | Why it changes the result                                                                                                     |
| -------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Sensing element      | Technology, range, accuracy, resolution, field of view or response band   | A ±1 cm ToF reading and a ±0.2 °C temperature probe fail in different ways and cannot be substituted for one another          |
| Sample cycle         | Collecting or measuring interval, averaging window, dwell time            | A fast report interval does not shorten the collecting interval; the sample is only as fresh as the wake schedule             |
| Local decision       | Thresholds, alarm enable, dismiss report, hysteresis, LED or buzzer       | An alarm only exists if it is enabled, armed and reported; the default configuration is intentionally conservative            |
| Uplink payload       | Channel/type pairs, byte order, scaling, units, flags                     | A wrong divisor gives a plausible but wrong number; a decoder that assumes one model's serial-number length breaks on another |
| Downlink control     | Command bytes, lengths, ordering, Class A receive timing                  | A short or over-long command is rejected or truncated; a downlink sent while the device sleeps waits for the next uplink      |
| Network and platform | Gateway channel plan, Spread Factor, ADR, region band, decoder, retention | Registration is not delivery: the proof is a decoded payload with the right timestamp at the destination                      |

**The WS family shares one LoRaWAN dialect.** Every sensor in this batch is a Class A end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and selectable LoRaWAN 1.0.2 or 1.0.3. Confirmed uplinks are acknowledged by the server; when no ACK arrives the device resends once, so duplicate payloads at the receiver are expected behaviour, not a fault. The device-type field `ff 0f` reports `00` for Class A. There is no Class B or Class C option and therefore no schedule for downlinks: a command waits for the next uplink-triggered receive window.

**Uplink packets are typed hex records.** Each record is a channel byte, a type byte and N data bytes, with multi-byte values little-endian. Channel `ff` is device management: `ff 0b` power-on, `ff 01` protocol version, `ff 16` or `ff 08` serial number (the length differs by model), `ff 09` hardware version, `ff 0a` software version and `ff 0f` device type. A basic-information packet carrying these fields is sent on every join. Sensor data uses channel/type pairs that differ by model, so always decode against the table for the specific product and firmware.

**The data model is two sensor records plus battery.** Distance is `03 82` (UINT16, mm) and remaining amount is `04 d6` (UINT8, %). The value `ff` in the remaining-amount byte means the threshold setting is disabled, not 255 %. The serial number is the eight-byte `ff 16` form (16 digits) — the WS201 is one of the three WS models in this batch that use it — so a generic decoder written for the six-byte `ff 08` field of the WS202, WS203 and WS301 will shift every byte after the serial number. The guide's reporting-interval text mentions “people counting data”: a copy-paste artefact, since this sensor counts nothing.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**One 590 mAh CR2450 coin cell and no alternative.** The cell is replaceable behind the sliding back cover, the device powers on automatically when it is inserted, and the quoted life in this batch ranges from about 2.3 to 3.6 years depending on the spreading factor: the datasheet scenario is a 60-minute report interval, two lack-of-paper events a day, 13 working hours a day and 25 °C.

**The cells are primary lithium, not rechargeables.** These sensors are designed around lithium thionyl chloride (Li-SOCl₂) ER cylindrical cells or a lithium coin cell (CR2450). Milesight states explicitly that alkaline cells are not supported on the models that use ER cells: alkaline voltage and internal resistance give a misleading state-of-charge reading and a much shorter life. Fit the exact cell type in the guide, with the polarity marked in the battery compartment, from a fresh batch, and record the batch date. A partly used cell already in a drawer will shorten the interval to the next replacement and can corrupt the battery percentage the platform relies on.

**Battery-life claims are scenario arithmetic, not a warranty.** Each headline figure is quoted for a stated reporting interval, trigger count, temperature and indicator setting. The practical approach is to take the datasheet's scenario as a baseline and adjust for the site: a shorter report interval, a higher spreading factor, more frequent triggers, an enabled LED or buzzer, extra processing such as fast time weighting, cold conditions and a marginal radio link all consume finite energy. The table lists the levers in rough order of impact.

| Factor                   | Effect on the published figure                                          | How to control it                                                                               |
| ------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Reporting interval       | Dominant: every uplink carries a wake, a measure and a transmit         | Use the longest interval the workflow tolerates and shorten it only for a pilot                 |
| Spreading factor and ADR | Each SF step roughly doubles airtime, so battery life falls             | Leave ADR on for stationary units and confirm the SF the server actually assigned               |
| Trigger or alarm rate    | Every PIR trigger, threshold crossing or alarm burst is an extra uplink | Choose thresholds that are meaningful; use the vacancy delay or collecting interval to debounce |
| LED indicator            | Each blink is a visible current draw                                    | Disable the LED for production; keep it on only during commissioning                            |
| Extra processing         | Fast time weighting or frequent sampling adds active time               | Enable only where the measurement needs it and re-check the quoted life                         |
| Temperature              | Cold reduces usable capacity, especially near the lower limit           | Site indoors within the rated range; avoid unheated plant rooms                                 |
| Radio retries            | Confirmed mode resends once and rejoin attempts cost airtime            | Verify coverage at the mounting point and keep the gateway margin comfortable                   |
| Hibernate and standby    | Sleep states remove whole classes of wake-up                            | Use hibernate or low-power periods where the guide provides them                                |

**What shortens the quoted figure.** The collecting interval is the hidden cost: at the default 30 minutes the ToF engine fires 48 times a day and reports twice a day at most, and every threshold crossing adds an alarm packet. A shorter reporting or collecting interval, a higher spreading factor, a disabled ADR, cold washroom temperatures or a marginal link that triggers retries and rejoins all consume the same finite energy. Hibernate mode, which silences detecting and reporting for a configured window, is the documented lever for a closed building at night.

**The envelope is indoor and optical.** 66 × 38 × 12 mm, 24.7 g with the cell (18.1 g without), flame-retardant white ABS + PC, IP30, −10 to +60 °C and 0–95 % RH non-condensing. IP30 excludes water and condensation, and the optical window is the first thing to fail: a cleaning spray aimed at the sensor, a dusty shelf or a steamed mirror ends the measurement before the radio or the battery does. The guide supplies a mirror cleaning cloth in the box for exactly this reason.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**ToolBox over NFC is the only configuration route.** Install Milesight ToolBox (Google Play or App Store) on an NFC phone, choose NFC mode, hold the phone to the sensor and tap Read; the basic information, data and settings appear. Edit the reporting interval (60–1080 min, default 1080), the collecting interval (1–1080 min, default 30), the tissue-box depth, the two thresholds, the alarm-dismiss report, the LED, the hibernate period and the password, then tap Write and read again to verify. The default password is `123456`.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Network parameters follow the family defaults.** Device EUI from the label, AppEUI `24E124C0002A0001`, application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed, OTAA or ABP. The default AppKey is the Device EUI repeated twice for units shipped since Q4 2025 and `5572404C696E6B4C6F52613230313823` on earlier devices; ABP uses that legacy string for NwkSKey and AppSKey and digits 5–12 of the serial number as DevAddr. The WS201 guide does not list a Channel Mode setting, unlike the WS202, WS203, WS301 and WS303. For US915 or AU915 on a Milesight gateway, set the channel index to 8–15.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**LED and the internal button.** A quick press of the internal button shows status — light on means the device is on, light off means it is off. Holding it more than 3 seconds reboots the device with a slow LED blink; holding it more than 10 seconds restores factory defaults with a quick blink. The button sits under the cover, so the guide recommends using NFC for everything routine. Time can be set from the phone in ToolBox (time and time zone) or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation, over the air via DeviceTimeReq, repeated every five days.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**Six documented commands on port 85.** `ff 10 ff` reboots; `ff 02` plus UINT16 seconds sets the collecting interval; `ff 03` plus UINT16 seconds sets the reporting interval (`ff03b004` = 1200 s); `ff 76` plus UINT16 millimetres sets the tissue-box depth (`ff76f401` = 500 mm) — the guide's table prints “Unit: min”, an error, since the example and the parameter are millimetres; `ff 75` with six bytes sets hibernate; and `ff 06` with nine bytes sets a threshold alarm.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**The threshold command is bit-packed.** Byte 1 of `ff 06` carries the selector in bits 0–2 (threshold 1 = `001`, threshold 2 = `010`), bit 6 to enable the threshold and bit 7 to enable the alarm-dismiss report; bytes 4–5 hold the maximum value as a little-endian percentage. The worked example `ff06 c8 0000 3200 00000000` has byte 1 `c8` = `11 001 000` (dismiss on, threshold on, threshold 1) and a value of 50 %. The hibernate block is enable, start minutes from midnight, end minutes, and a weekday mask; `ff75 01 e001 ec04 ff` is 08:00–21:00 every day.

**Decoding and platform integration.** **No Milesight D2D on this model.** Unlike the WS202, WS203, WS301 and WS303, the WS201 guide contains no D2D settings page and no `ff 81`/`ff 83`-style commands, so a design that needs gateway-free control should choose another model or route the alarm through the network server. For decoding, Milesight publishes decoder examples in the SensorDecoders repository; the two records to handle are `03 82` (distance, mm) and `04 d6` (remaining amount, %), remembering the `ff` = threshold-disabled case and the eight-byte serial number.

| Integration decision | Recommended practice                                                       | Failure mode if skipped                                          |
| -------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Device identity      | Key records by DevEUI or serial number, never by a mutable name            | Duplicated or merged assets after a rename                       |
| Port and payload     | Accept port 85 and decode by channel/type for the exact model and firmware | Silent mis-scaling, for example a temperature ten times too high |
| Boot and join events | Treat basic information separately from sensor data                        | Alarm dashboards counting a rejoin as a measurement              |
| Retransmission       | De-duplicate on timestamp plus field set when confirmed uplinks repeat     | Inflated histories and false alarm counts                        |
| Alarm state          | Store alarm, release and dismiss as separate events                        | Latched alarms that never clear or that clear silently           |
| Retention and export | Keep raw hex alongside decoded values; define retention                    | Inability to replay a decoder fix over past data                 |
| Time zone            | Normalise to UTC at ingest and display local time explicitly               | Records that move by an hour at the daylight-saving change       |

**Decode defensively.** Preserve the raw frame, decode only fields present in the document for that model, and mark missing fields as missing rather than zero. Some bytes carry meaning only in combination: a remaining-amount value of `ff` means the threshold is disabled, not 255 %, and an alarm byte with value `00` means release. A platform that cannot represent "disabled" or "released" will create phantom alarms. Where a value is signed or scaled (temperature is INT16 × 0.1 °C on the WS203, humidity UINT8 × 0.5 %RH, sound levels INT16 ÷ 10 dB on the WS302), apply the factor after assembling the little-endian integer, and unit-test the decoder against the worked examples on this page.

### Acceptance, maintenance, security and field support

**Acceptance is a bowl and a torch.** On receipt, confirm the label and order code, read the device in ToolBox, check that the serial number in the basic-information packet matches the label, set the depth and thresholds, and then move the contents inside a real box: the remaining-amount percentage should fall as the surface rises and the alarm should fire at the threshold. Record the distance in millimetres at a known fill level; that one number is the best later evidence that the sensor is still working.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance is a wipe and a cell.** Slide off the back cover, fit a fresh CR2450 with the positive face up (the device powers on itself), refit the cover aligned to the holes, and confirm a new basic-information packet on the server — a battery change disturbs the clock, so check the time as well. Wipe the window with the supplied cloth, look for cobwebs, condensation and a shifted mount, and confirm the tape or magnet has not moved the alignment. In washrooms, clean around the device rather than spraying it.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the numbers.** State the model and order code, firmware and hardware versions from the basic-information packet, the DevEUI, gateway and network server, the last raw uplink hex, the configured depth, thresholds and intervals, and the observed versus expected distance. Milesight lists `iot.support@milesight.com`, the support portal at support.milesight-iot.com and a resource download centre at the end of the guide. For the asset record keep the site, container, depth, thresholds, intervals, hibernate schedule, band, network server, firmware, battery date and last verified payload.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS201 smart fill level sensor, front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-front.png)

_The WS201 is a 66 × 38 × 12 mm time-of-flight sensor that lies horizontally on top of a tissue box or small container and looks down at the contents. Image: Milesight._ ![Milesight WS201 left-side view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-left.png)

_The slim profile keeps the optical window close to the top of the container. The guide rates the enclosure IP30 for protected indoor positions only. Image: Milesight._ ![Milesight WS201 rear view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-right.png)

_The rear face takes the 3M tape or the optional magnetic mounting kit. The 590 mAh CR2450 cell sits behind the sliding back cover. Image: Milesight._ ![WS201 tissue-box monitoring in an airport](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-applacation.png)

_Milesight's example application is a washroom tissue-box point in a high-traffic terminal, where a remaining-amount threshold tells housekeeping when to restock. Image: Milesight._ ![WS201 tissue-box monitoring in a supermarket](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-applacation-2.png)

_In retail sites the sensor is placed on a dispenser in a customer washroom. One point is measured per device — a washroom with two dispensers needs two units. Image: Milesight._ ![WS201 tissue-box monitoring in a warehouse](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-applacation-3.png)

_Warehouse and facility sites use the same unit on consumable dispensers. Confirm the box opening is directly below the 25° beam before choosing the mounting height. Image: Milesight._ ![WS201 flexible deployment illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws201/ws201-smart-fill-level-monitoring-sensor-flexible-deployment.png)

_The deployment graphic shows the sensor above the fill surface with a clear optical path. Foil, plastic film, direct sunlight and an obstructed window are the documented risks. Image: Milesight._

### Official downloads and reference conflicts

| Official source          | Link                                                                          |
| ------------------------ | ----------------------------------------------------------------------------- |
| WS201 product page       | https://www.milesight.com/iot/product/lorawan-sensor/ws201                    |
| WS201 datasheet          | https://resource.milesight.com/milesight/iot/document/ws201-datasheet-en.pdf  |
| WS201 user guide         | https://resource.milesight.com/milesight/iot/document/ws201-user-guide-en.pdf |
| Milesight SensorDecoders | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Tissue-box depth unit.** The downlink table for `ff 76` prints "Unit: min" while the parameter is a distance and the worked example `ff76f401` decodes to 500 mm. Treat the table unit as an error.
2. **Reporting-interval description.** The ToolBox description says the interval applies to "people counting data"; the WS201 has no people counter. The interval applies to fill-level data and battery level.
3. **Serial-number length.** WS201 uses `ff 16` with an eight-byte, 16-digit serial number; other WS models use `ff 08` with six bytes. Decoders must be model-aware.
4. **Battery-life figures are scenario values.** Quoted for a 60-minute report interval, two lack-of-paper events per day, 13 working hours and 25 °C — not a guarantee.
5. **Optional magnetic kit.** Added in user guide V1.1 (26 November 2025) and listed as optional; the standard packing list does not include it.
6. **AS923 variants.** The WS201 frequency list includes AS923-1 to AS923-4, which is broader than the AS923-only lists on some sibling models. Confirm the ordered band against the label.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS202 PIR and light sensor](milesight-ws202-pir-light-sensor.md) · [WS203 motion and TH sensor](milesight-ws203-motion-temperature-humidity-sensor.md) · [WS301 magnetic contact switch](milesight-ws301-magnetic-contact-switch.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
