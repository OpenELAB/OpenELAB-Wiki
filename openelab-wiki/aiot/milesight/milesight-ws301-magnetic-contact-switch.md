---
description: >-
  Milesight WS301 magnetic contact switch guide: door and window open/close
  detection within 20 mm, tamper alarm, LoRaWAN payloads and downlinks,
  Milesight D2D controller commands, ER14250 battery life,
keywords:
  - Milesight WS301
  - WS301 magnetic contact switch
  - MIL-WS301-868
  - WS301 datasheet
  - WS301 user guide
  - LoRaWAN door sensor
  - window contact sensor
  - tamper alarm
  - WS301 payload decoder
  - WS301 D2D controller
  - WS301 downlink ff03
  - ER14250 Li-SOCl2
  - 20 mm detection distance
  - door open close sensor
  - WS301 battery life
  - WS301 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS301 Magnetic Contact Switch: Door and Window Detection, Tamper Alarm, LoRaWAN Payloads,

{% hint style="info" %}
**The Milesight WS301 is a two-part LoRaWAN magnetic contact switch: a sensor body that fixes to the door frame and a separate magnet that fixes to the door leaf. The contact changes state when the magnet moves away from the sensor, with a documented detection distance of ≤20 mm; a tamper button reports removal of the sensor from its mounting. It runs as a LoRaWAN Class A end device and as a Milesight D2D controller, is configured over NFC in ToolBox, and is powered by one 1200 mAh ER14250 Li-SOCl₂ cell with a quoted 6.8 years at SF7 (EU868) on a 1080-minute interval and 30 triggers per day.**
{% endhint %}

### What the WS301 is — and what it is not

The WS301 is the simplest sensor in this batch and the one most often installed in large numbers: a reed-style contact that answers one question, _is this door, window, hatch or cabinet open?_ The sensor body carries the radio, the battery, the LED, an NFC area, a tamper button and the induction area; the magnet is a passive plastic block with its own mounting holes and induction area. When the two parts are close and aligned the switch reads **close**; when they separate the switch reads **open** and the device sends an alarm uplink. A tamper button underneath the body reports whether the unit is **installed** or **un-installed**, so lifting the sensor from the frame is itself an event.

The datasheet positions it for smart homes, offices and factories; the guide's installation rules — parallel faces, matching notched sides, 20 mm plane gap and less than 20 mm height difference — describe a product whose reliability depends almost entirely on mechanical alignment. This is a switch that will work for years when it is mounted square and will produce phantom "open" alarms for years when it is not.

| Not this                             | Consequence                                                                                                                                               |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A door lock or access-control reader | It detects contact state and tamper. It cannot identify a person, grant entry or act as a lock.                                                           |
| A counting device                    | Each open and each close is an event; there is no count, direction or duration in the payload.                                                            |
| A long-range gap sensor              | Detection distance is ≤20 mm. A magnet 30 mm away is simply "open", and an installation that rests near the limit will chatter.                           |
| An outdoor or wet-area contact       | IP20, −20 to +60 °C, ≤90 % RH non-condensing. Rain, condensation and wash-down are outside the rating.                                                    |
| A wired alarm-zone contact           | There is no wired loop to a panel; the event goes over LoRaWAN or as a Milesight D2D command to another Milesight device.                                 |
| A device with a power button         | The power button was deleted in guide V1.1. Power is applied by pulling the battery insulation sheet; later control is by NFC, reset button and downlink. |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) lists one WS301 product row:

| Workbook row | SKU             | Listing                                  | Price (snapshot) |
| ------------ | --------------- | ---------------------------------------- | ---------------- |
| 114          | `MIL-WS301-868` | WS301 LoRaWAN Door/Window Contact Sensor | €57.00           |

The box is deliberately sparse: **1 × WS301 device (sensor + magnet), 3 × mounting screws, 1 × quick guide card, 1 × warranty card**. There is no 3M tape in the WS301 packing list even though the datasheet names "screws or 3M tapes" as installation methods and the guide describes a 3M-tape procedure — tape is an installer-supplied consumable for this model. Two further workbook rows exist for a spare magnet and a related magnet accessory:

| Workbook row | SKU                | Status                                                                                                            |
| ------------ | ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| 50           | `MIL-WS301-MAGNET` | Spare/accessory magnet — not a documented product page in this wiki; the guide describes one magnet per WS301 box |
| 51           | `MIL-MN1605`       | Magnet accessory row — not covered by the WS301 user guide or datasheet                                           |

Treat rows 50 and 51 as accessories to confirm with the supplier rather than as WS301 variants. The guide's packing list has exactly one magnet per sensor, and the user guide does not document a separately orderable magnet part number; if a site needs a spare magnet (for a second door leaf on a double door, or as a replacement after damage), confirm the fit, polarity and gap with the supplier before ordering. Both rows are flagged in the conflict list at the end of this page.

| Item                   | Documented value                                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Detection              | Magnetic contact; detection distance ≤20 mm; plane distance ≤20 mm and height difference <20 mm                                     |
| Tamper                 | Tamper button reports installed (`00`) / un-installed (`01`)                                                                        |
| Reported values        | Magnet (open/close) status, tamper status, battery level; low-battery and status-change alarms                                      |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna; Milesight D2D controller                                                            |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923 (guide: select a channel plan for AS923)                                     |
| TX power / sensitivity | 16 dBm (868), 22 dBm (915), 19 dBm (470); −137 dBm at 300 bps                                                                       |
| Battery                | 1 × 1200 mAh ER14250 Li-SOCl₂ (alkaline not supported); quoted 6.8 y SF7 EU868, 4.2 y SF10 EU868, 6.8 y SF7 US915, 3.5 y SF10 US915 |
| Interval / triggers    | Quoted battery life assumes a 1080-minute interval and 30 triggers per day at 25 °C                                                 |
| Sensor body            | 50.5 × 31 × 18.5 mm; 27.9 g with battery; white                                                                                     |
| Magnet                 | 50.5 × 13.5 × 13 mm; 13.7 g                                                                                                         |
| Protection / climate   | IP20; −20 to +60 °C; ≤90 % RH non-condensing                                                                                        |
| Configuration          | NFC with Milesight ToolBox; downlink; default password `123456`                                                                     |
| Approvals              | CE, FCC, Telec, LoRaWAN Certified, ISED; RoHS                                                                                       |

### How the contact and tamper detection work

The contact is magnetic. The sensor's induction area and the magnet's induction area must face each other at close range; the notched side of the magnet must face the notched side of the sensor, and Milesight warns that otherwise the sensitivity of the open/close detection is affected. The states reported are binary: `00` = switch close, `01` = switch open. There is no analog distance, no "almost open" warning and no field-selectable sensitivity in ToolBox. The datasheet's single detection figure — **≤20 mm** — is therefore the whole mechanical specification, and the installation rules define it as _plane distance between sensor and magnet no more than 20 mm, height difference less than 20 mm_.

The tamper button is a separate small switch that reports `00` = device installed and `01` = device un-installed. It is pressed when the body is mounted against its surface and released when the body is lifted. That makes it a removal detector rather than an enclosure-opening detector: prying the front cover while the body stays on the wall does not change the tamper state. If the mounting surface is not flat and firm, the button can sit partially released and report un-installed permanently — check the tamper byte after mounting.

The LED gives local evidence for both mechanisms. A switch on/off event while the network is unregistered blinks red once and, when registered, blinks green once. A join request blinks red once; a successful join blinks green twice. Tamper un-installed blinks red once and installed blinks green once. Reboot (hold the internal reset button more than 3 seconds) blinks slowly; factory reset (hold more than 10 seconds) blinks quickly. The LED can be disabled in ToolBox for production, but the guide notes that the reset indicator cannot be disabled.

### Uplink payloads: basic information, periodic and alarm reports

Application port 85, channel/type/value records, little-endian data. The WS301 serial number uses the six-byte `ff 08` form (12 digits), the same as the WS202 and WS203.

**Basic information** is sent on every join: `ff0bff ff0101 ff086538b2232131 ff090100 ff0a0102 ff0f00`

| Field            | Bytes                    | Value in the example    |
| ---------------- | ------------------------ | ----------------------- |
| Power on         | `ff 0b` → `ff`           | Device is on (reserved) |
| Protocol version | `ff 01` → `01`           | V1                      |
| Serial number    | `ff 08` → `6538b2232131` | 12-digit SN             |
| Hardware version | `ff 09` → `0100`         | V1.0                    |
| Software version | `ff 0a` → `0102`         | V1.2                    |
| Device type      | `ff 0f` → `00`           | Class A                 |

**Periodic data packet** is sent at the reporting interval (default 1080 minutes, range 1–1080 minutes) and carries three fields:

| Channel/type          | Byte                                            | Meaning             |
| --------------------- | ----------------------------------------------- | ------------------- |
| `01 75` battery       | UINT8, %                                        | `64` = 100 %        |
| `03 00` magnet status | `00` switch close, `01` switch open             | `00` = close        |
| `04 00` tamper status | `00` device installed, `01` device un-installed | `01` = un-installed |

Worked example: `01 75 64 03 00 00 04 00 01` → battery 100 %, switch close, device un-installed. Note that a tamper state of `01` in an example is not a demonstration that the sensor is faulty; it is simply the state used in the guide's illustration.

**Alarm reports.** Two alarm shapes are documented. The **low-battery alarm** is sent once when the battery level drops to 1 %: `017501`. The **magnet (open/close) alarm** and the **tamper alarm** are sent whenever magnet or tamper status changes, in the same three-field format as the periodic packet — the guide reuses `01 75 64 03 00 00 04 00 01` as the example for a status change. In practice, decode every state-change frame with the same three-field decoder and classify it by comparing with the previous state: a change in `03 00` is an open or close event, a change in `04 00` is a tamper event, and a `01 75` of `01` is a low-battery alert.

The WS301 guide documents no data storage, no retransmission, no threshold settings and no time-synchronisation section. Do not assume those features exist because sibling WS sensors offer them. It also reports no timestamp in its uplinks: the time of an event is the time the gateway received it. Where an exact event sequence matters (a door opened during a power cut, for example), the network server log is the only record.

### Downlink commands and Milesight D2D control

The WS301 downlink set is short — two general commands and the D2D configuration made in ToolBox.

| Command         | Channel/type | Bytes             | Notes                                     |
| --------------- | ------------ | ----------------- | ----------------------------------------- |
| Reboot          | `ff 10`      | 1 (`ff`)          | `ff10ff`                                  |
| Report interval | `ff 03`      | 2: UINT16 seconds | `ff03b004` → 0x04b0 = 1200 s = 20 minutes |

Note the contrast with the WS203, whose interval downlink is `ff 8e` with three bytes in minutes. The WS301 interval is `ff 03` in **seconds**, range 1–1080 minutes as a ToolBox setting. A command copied from a sibling model will either be rejected or set an unexpected value.

**Milesight D2D.** With D2D enabled the WS301 acts as a controller and sends a two-byte command directly to Milesight D2D agent devices with no gateway involved. The guide's steps: in ToolBox, open the Network tab and set the RX2 data rate and RX2 frequency to match the agent (change the defaults if many LoRaWAN devices are nearby); open D2D, enable the feature and set a unique D2D key identical to the agent's (default `5572404C696E6B4C6F52613230313823`); then enable a WS301 status and type the two-byte hexadecimal command that the agent expects. The documented example maps the open status to command `1510` and the close status to command `1686`. If LoRa Uplink is also enabled, a LoRaWAN uplink carrying the same alarm status follows the D2D packet; if it is not enabled, the alarm is not sent to the gateway at all, so a D2D-only configuration is invisible to the LoRaWAN platform by design.

The natural use is a door contact that commands a Milesight light controller or valve directly — open the door, the light comes on — with the LoRaWAN uplink kept on so the platform still records the event.

### LoRaWAN radio and network settings

The ToolBox LoRaWAN page exposes Device EUI, AppEUI (default `24E124C0002A0001`), application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A (fixed), confirmed mode (one resend when no ACK), OTAA or ABP, and for ABP the NwkSKey/AppSKey defaults (`5572404C696E6B4C6F52613230313823`) with a DevAddr taken from the 5th to 12th digits of the serial number. Since Q4 2025 the default AppKey is the Device EUI repeated twice; earlier devices use `5572404C696E6B4C6F52613230313823`, and random keys can be requested.

Guide V1.3 added the single-channel option, so the guide documents channel mode (standard or single-channel) alongside supported-frequency selection. For CN470, US915 or AU915 the channel index is entered as a list — `1, 40` enables channels 1 and 40, `1-40` a range, `1-40, 60` a range plus one, `All` everything and `Null` nothing — and for a Milesight gateway with default settings the channel index should be 8–15. For AS923 select the channel plan and enable frequencies as needed; for any other band enable frequencies as needed. ADR, spreading factor and TX power (when ADR is off), RX2 data rate and RX2 frequency are also configurable. Rejoin mode is OTAA-only: for intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every interval or every double interval; above 35 minutes every interval; the count sent is the configured count plus one.

One radio claim in the datasheet is marketing rather than a design number: "ultra-wide-distance transmission up to line of sight of 15 km". Treat it as a best-case free-space figure; in a building, the readback of signal quality at the final mounting position — door frames, metal doors and walls are hostile to 868/915 MHz — is the only useful range evidence.

### Power, battery life and environmental limits

One **ER14250 Li-SOCl₂** cell, 1200 mAh, user-replaceable behind the back cover with a flat screwdriver. Alkaline cells are explicitly not supported. The battery-life table is quoted for a **1080-minute reporting interval and 30 triggers per day at 25 °C**: **6.8 years at SF7 EU868, 4.2 years at SF10 EU868, 6.8 years at SF7 US915 and 3.5 years at SF10 US915**. The datasheet's prose says the device "can work up to almost 5 years" in the overview and "more than 5 years" in the feature list, while the table gives 6.8 years in the best case — three different statements in one document, noted in the conflict list. Use the table's scenario and adjust for the site: a door used fifty times a day is 50 triggers, not 30, and every open and close is an uplink.

The device is IP20 — no water protection — and is rated −20 to +60 °C and ≤90 % RH non-condensing. It is white and small: the sensor body is 50.5 × 31 × 18.5 mm and 27.9 g with battery, the magnet 50.5 × 13.5 × 13 mm and 13.7 g. Because it is typically mounted at door-handle height it is within reach of the public, which is exactly why the tamper button and the LoRaWAN Certified, Telec and ISED approvals matter for commercial installations.

### Settings and the guide revision history

The ToolBox general page for the WS301 has three settings: reporting interval (default 1080 min, range 1–1080 min) covering magnet, tamper and battery level; LED indicator enable/disable (reset indicator excluded); and the device password.

The revision history explains why two WS301 units from different purchase dates can behave differently:

| Guide version | Date            | Change                                                                                                          |
| ------------- | --------------- | --------------------------------------------------------------------------------------------------------------- |
| V1.0          | 13 April 2021   | Initial version                                                                                                 |
| V1.1          | 30 June 2021    | Deleted power-button features                                                                                   |
| V1.2          | 9 December 2021 | Added Milesight D2D controller; deleted low-power alarm interval (device uplinks once when battery reaches 1 %) |
| V1.3          | 13 January 2023 | Added single-channel mode; added Milesight D2D LoRa uplink feature                                              |
| V1.4          | 22 April 2026   | Magnet component optimisation                                                                                   |

Two practical consequences. First, units built before V1.1 had a power button that later firmware and documentation do not describe; a unit with a battery insulation sheet and no button is current design, not a missing part. Second, V1.4's "magnet component optimisation" means the magnet supplied with newer stock may differ from older stock or from photographs in older documents — after any magnet replacement, re-check the 20 mm plane gap and the 20 mm height-difference limit rather than assuming the same mounting position still works.

### Commissioning with NFC ToolBox

The device ships with its battery installed. Pull out the battery insulation sheet to power it on and confirm the indicator turns green and stays on for three seconds. Then, in Milesight ToolBox over NFC: hold the phone to the NFC detection area, read, adjust, write, and read again to verify. The default password is `123456` and should be changed. For the network, choose OTAA or ABP (OTAA is required for Milesight IoT Cloud), choose the supported frequency matching the gateway, set channels 8–15 for US915/AU915 on default Milesight gateways, write, and confirm the green double-blink that signals a successful join.

Templates can be saved from one unit and written to others of the same model — useful when fitting thirty doors — and exported as JSON. Firmware upgrades go through ToolBox (Maintenance > Upgrade), and ToolBox must not be used during the upgrade; Milesight recommends consulting support before upgrading. A hardware reset is available when NFC read/write fails: hold the internal reset button for more than 10 seconds until the LED blinks quickly.

### Deployment, installation and site layout

The guide's installation requirements are short and each one is a failure mode:

* **Magnet on the moving part, sensor on the fixed part.** Put the magnet inside the door (the portable part) and the sensor inside the door frame (the fixed part). For double doors, put one part on each door leaf so the pair spans the meeting edge.
* **Notched side to notched side.** The notched side of the magnet must face the notched side of the sensor; wrong orientation reduces on/off detection sensitivity.
* **Gap limits.** Plane distance between sensor and magnet no more than 20 mm; height difference less than 20 mm.

**Screw mounting** needs the wall screw mounting kits, screw caps, an electric drill and a flat screwdriver. Gently prise open the back covers of both the main unit and the magnetic part with the flat screwdriver; screw the covers to the mounting positions; clip the devices back on. Screws are the right choice for timber frames, metal door frames (with the right fixings) and anywhere the surface is not smooth enough for adhesive.

**3M tape mounting** (tape supplied by the installer, not in the box) has strict surface requirements: dry, smooth, firm, free of oil, dust and dirt; not rough, damp, dusty, greasy, or covered with soft material such as wallpaper or fabric; clean with alcohol and do not touch the adhesive side; apply at 20–40 °C, pre-warming the tape to about 30 °C in the cold; press firmly for at least 30 seconds; allow 24 hours curing before use. If the surface is unsuitable or long-term low temperature is expected, use screws.

Whichever method is used, close and open the door several times after mounting and watch the LED: green once per event when registered, and a tamper state of installed (`00`) in the next periodic uplink. Confirm that the closed door gives a stable "close" reading when the leaf moves a millimetre or two in its frame — a marginal gap will produce spurious open events on every slam.

### Maintenance and battery replacement

Replace the cell with a fresh ER14250 Li-SOCl₂ (never alkaline), in the correct orientation, after removing the back cover with a flat screwdriver and reattaching it afterwards. Always fit a new cell — a part-used cell reduces remaining life and gives an inaccurate percentage — and remove the battery if the device is to be stored unused for a long period. The guide notes the device sends its low-battery alarm once, at 1 %, and (since V1.2) no longer repeats it on an interval, so a missed low-battery packet means the next sign of a flat cell is silence.

On a maintenance visit, check the alignment and gap after any door adjustment or painting, press-test the tamper button by lifting the body slightly and confirming the state change, wipe dust from both induction faces, and verify the next periodic report. Re-pairing is not needed after a battery change: the join parameters persist, but confirm the device rejoins (green double blink) and that the first report carries a sensible battery percentage.

### Frequently asked questions

**What is the detection distance?** ≤20 mm, with the plane distance between the two parts no more than 20 mm and their height difference less than 20 mm. There is no adjustable sensitivity.

**Does it report a door left open?** It reports the open event and the state at each periodic report. There is no "left open too long" timer in the WS301 guide; that logic belongs to the platform, which can compare the state and the elapsed time.

**What does the tamper alarm detect?** Removal of the sensor body from its mounting (button released = un-installed). It does not detect opening of the enclosure while the body stays mounted.

**Is there a power button?** No. The power button was removed in guide V1.1 (30 June 2021). Power on by pulling the battery insulation sheet; the internal reset button provides reboot (more than 3 s) and factory reset (more than 10 s).

**Can it trigger a light without a gateway?** Yes — as a Milesight D2D controller, sending the configured two-byte command to a Milesight D2D agent (the guide's example uses `1510` for open and `1686` for close). Keep LoRa uplink enabled if the platform should also see the event.

**Does it store data or retransmit after an outage?** No. The WS301 guide documents neither data storage nor retransmission nor time synchronisation; events are reported live.

**Which battery?** One ER14250 Li-SOCl₂, 1200 mAh. Alkaline is not supported.

**How long does the battery last?** Quoted 6.8 years at SF7 EU868 with a 1080-minute interval and 30 triggers per day at 25 °C; 4.2 years at SF10 EU868 and 3.5 years at SF10 US915. A busy door reports more triggers and will exhaust the cell sooner.

### LoRaWAN end-device architecture, sensing chain and data model

**WS301 is a two-bit sensor and the bits are the product.** `03 00` carries the magnet state (00 switch close, 01 switch open) and `04 00` carries the tamper state (00 device installed, 01 device un-installed). The sensing element is a magnetic contact with a detection distance of ≤20 mm and the guide's mechanical rules are exact: the plane distance between body and magnet no more than 20 mm, height difference less than 20 mm, notched sides facing. The workbook row is `MIL-WS301-868` at €57.00.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS301 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**There is no analog side to the measurement.** No distance, no "almost open", no field sensitivity setting: a gap beyond 20 mm is simply open, and an installation resting near the limit will chatter. The tamper button under the body is a removal detector rather than an enclosure-opening detector. The guide documents no storage, no retransmission, no thresholds and no time synchronisation for this model, and the uplinks carry no timestamp — the event time is the gateway receive time.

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

**Payloads are three fields plus battery.** `01 75` is battery level (UINT8, %), `03 00` the contact and `04 00` the tamper state; the periodic packet at the reporting interval (default 1080 min) posts all three, and alarm packets reuse the same records on a state change: an open event is a change in `03 00`, a tamper event a change in `04 00`, and `017501` is the low-battery alarm at 1 %. The serial number is the six-byte `ff 08` form (12 digits), the same as the WS202 and WS203.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**One 1200 mAh ER14250 Li-SOCl₂ cell; alkaline is not supported.** The quoted life in the datasheet table is 6.8 years at SF7 EU868, 4.2 years at SF10 EU868, 6.8 years at SF7 US915 and 3.5 years at SF10 US915, for a 1080-minute interval and 30 triggers a day at 25 °C. Three different statements appear in that document — "almost 5 years" in the overview, "more than 5 years" in the feature list and 6.8 years in the table — so use the scenario, not the headline, and adjust for the door's real traffic.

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

**A door is not a lab scenario.** Every open and every close is an uplink; a fire door used fifty times a day is 100 triggers, not 30, and a door with a misaligned magnet that chatters at the 20 mm limit is worse. The LED is a visible draw, and a marginal radio link behind a metal frame triggers retries and rejoins. Shortening the reporting interval for a pilot and forgetting to restore it is the other common cause of a cell that dies in months.

**Mechanically it is small and unprotected.** Sensor body 50.5 × 31 × 18.5 mm at 27.9 g with the cell; magnet 50.5 × 13.5 × 13 mm at 13.7 g; white; IP20; −20 to +60 °C; ≤90 % RH non-condensing. Because it typically sits at door-handle height within reach of the public, the tamper button matters as much as the contact. IP20 excludes rain, condensation and wash-down, so external doors need a sheltered position.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**ToolBox over NFC is the configuration route.** The cell ships installed: pull the battery insulation sheet and the indicator turns green for three seconds. In ToolBox the general page has three settings — reporting interval (1–1080 min, default 1080) covering magnet, tamper and battery level, LED indicator enable/disable (the reset indicator cannot be disabled) and the password (default `123456`). The D2D page and the network page hold the rest.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Radio defaults and channel mode.** AppEUI `24E124C0002A0001`, port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed, OTAA or ABP with the legacy session keys `5572404C696E6B4C6F52613230313823` and DevAddr from digits 5–12 of the serial number; the AppKey default is the Device EUI twice from Q4 2025. Guide V1.3 added the single-channel option, and the channel index list for CN470/US915/AU915 uses `1, 40`, `1-40`, `All`, `Null` forms with 8–15 recommended for US915/AU915 on Milesight gateways. For AS923 select the channel plan, then enable frequencies.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**LED patterns, reset and rejoin.** A switch event blinks red once when unregistered, green once when registered. A join request blinks red once and a successful join green twice. Tamper un-installed blinks red once; installed blinks green once. Holding the internal reset button more than 3 seconds reboots (slow blink) and more than 10 seconds factory-resets (quick blink). Rejoin mode is OTAA only and uses LinkCheckReq at the reporting interval or every second interval up to 35 minutes.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**Two general commands only.** `ff 10 ff` reboots and `ff 03` plus UINT16 seconds sets the reporting interval — `ff03b004` is 1200 s = 20 minutes. Note the contrast with the WS203, whose interval command is `ff 8e` with three bytes in minutes: the WS301 `ff 03` is in seconds, and a command copied from a sibling model will be rejected or set an unexpected value. Everything else is a ToolBox setting.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**D2D controller, with two example commands.** In ToolBox, set the RX2 data rate and RX2 frequency to match the agent, enable D2D and set a key identical to the agent's (default `5572404C696E6B4C6F52613230313823`), then enable the status and enter the two-byte hex command. The guide's example maps the open status to `1510` and the close status to `1686`; the agent device must expect those values. Guide V1.3 added the D2D LoRa uplink option: when enabled, a LoRaWAN uplink carrying the same alarm status follows the D2D packet; when it is not, the alarm never reaches the gateway.

**Decoding and platform integration.** **Decode on state changes.** The same three-field frame `01 75 64 03 00 00 04 00 01` (battery, magnet, tamper) is used for periodic data and status-change alarms, so the platform must compare with the previous state to classify an event. Preserve raw hex, key by DevEUI or serial number, and remember the guide documents no timestamps in the payloads — use the gateway receive time and keep the server log for event ordering.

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

**Acceptance: the gap gauge.** After joining, confirm the label serial number against the basic-information packet, verify the wired state in the first periodic report, then open and close the door slowly and confirm both transitions, and lift the body off its mount to confirm the tamper alarm. With a steel rule or a spacer, record that the plane gap is well under 20 mm and the height difference under 20 mm — this is the single number that predicts reliability.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance.** Wipe the body and magnet, check for paint or sealant that has moved the gap, confirm the tamper button is fully pressed (state `00`) after any rework, and record any magnet change — guide V1.4 (22 April 2026) records a magnet component optimisation, so a replacement magnet may differ from older stock and the mounting position should be re-checked. Replace the ER14250 cell with a fresh Li-SOCl₂ one behind the back cover with a flat screwdriver, then confirm a new join.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate and record.** State the model and order code, guide revision, firmware and hardware versions, DevEUI, gateway and network server, last raw hex for magnet and tamper, and the measured gap. Milesight support is `iot.support@milesight.com`, support.milesight-iot.com and the resource download centre. Workbook note: accessory rows 50 (`MIL-WS301-MAGNET`) and 51 (`MIL-MN1605`) are not covered by the WS301 datasheet or guide — confirm fit, polarity and gap with the supplier before ordering spares.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS301 magnetic contact switch with magnet, front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-1.png)

_The WS301 is delivered as two parts: a sensor body with the radio, cell, LED, NFC area and tamper button, and a passive magnet. Image: Milesight._ ![Milesight WS301 three-quarter view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-2.png)

_Both parts are 50.5 mm long. The notched sides must face each other and the plane gap must stay within 20 mm. Image: Milesight._ ![Milesight WS301 rear view and tamper button](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-3.png)

_The tamper button is pressed by the mounting surface and reports installed (00) or un-installed (01) when the body is lifted. Image: Milesight._ ![WS301 door and window contact application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-safety.png)

_Milesight positions the contact for doors, windows, hatches and cabinets in homes, offices and factories. One magnet is supplied per sensor. Image: Milesight._ ![WS301 tamper-detection application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-temper-detection.png)

_Lifting the body releases the tamper button and sends a tamper alarm; prying the front cover while the body stays fixed does not. Image: Milesight._ ![WS301 dimensions illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-size.png)

_Sensor body 50.5 × 31 × 18.5 mm, 27.9 g with cell; magnet 50.5 × 13.5 × 13 mm, 13.7 g. The dimensions set the 20 mm gap and height tolerance. Image: Milesight._ ![WS301 ToolBox/NFC configuration illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws301/ws301-magnetic-contact-switch-nfc-configuration-2.png)

_Configuration is over NFC with Milesight ToolBox, or by downlink: reporting interval, LED, password, network settings and the D2D controller page. Image: Milesight._

### Official downloads and reference conflicts

| Official source          | Link                                                                          |
| ------------------------ | ----------------------------------------------------------------------------- |
| WS301 product page       | https://www.milesight.com/iot/product/lorawan-sensor/ws301                    |
| WS301 datasheet          | https://resource.milesight.com/milesight/iot/document/ws301-datasheet-en.pdf  |
| WS301 user guide         | https://resource.milesight.com/milesight/iot/document/ws301-user-guide-en.pdf |
| Milesight SensorDecoders | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Three battery-life statements.** The overview says "almost 5 years", the feature list says "more than 5 years", and the specification table quotes 6.8 years at SF7 EU868 (4.2 y SF10 EU868, 6.8 y SF7 US915, 3.5 y SF10 US915) for a 1080-minute interval and 30 triggers per day. Use the table, then discount for trigger rate.
2. **Accessory rows not covered by a product page.** Workbook rows 50 (`MIL-WS301-MAGNET`) and 51 (`MIL-MN1605`) are magnet accessories with no dedicated documentation in the WS301 user guide or datasheet. The guide's packing list contains one magnet per device. Confirm part numbers, fit and gap with the supplier.
3. **Magnet revised in V1.4.** Guide V1.4 (22 April 2026) records a "magnet component optimisation". Older photographs, drawings and spare magnets may not match current stock; re-check the gap after any replacement.
4. **Power button removed in V1.1.** Guide V1.1 (30 June 2021) deleted the power-button features. A current unit has no power button; any older documentation or photo showing one is out of date.
5. **Approval and band wording.** The datasheet lists "CE, FCC, Telec, LoRaWAN Certified, ISED" and the band list as "AS923" without sub-band numbers, while the guide tells the installer to select a channel plan for AS923. Confirm the ordered band variant against the label.
6. **Downlink interval format differs from sibling models.** The WS301 uses `ff 03` with two bytes in seconds; the WS203 uses `ff 8e` with three bytes in minutes. Do not copy downlinks between models.
7. **No storage, retransmission, time sync or threshold features documented.** Absence from the WS301 guide is not proof of absence in firmware, but do not plan a deployment that assumes them.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS201 fill level sensor](milesight-ws201-smart-fill-level-sensor.md) · [WS202 PIR and light sensor](milesight-ws202-pir-light-sensor.md) · [WS203 motion and TH sensor](milesight-ws203-motion-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
