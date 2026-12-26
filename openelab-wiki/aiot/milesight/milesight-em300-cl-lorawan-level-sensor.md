---
description: >-
  Milesight EM300-CL LoRaWAN capacitive level sensor guide: non-contact
  hand-wash level detection, insulating-container limits, 2-plate electrode
  installation, full-liquid calibration, 1–1440 minute rep
keywords:
  - Milesight EM300-CL
  - EM300-CL datasheet
  - EM300-CL user guide
  - EM300-CL payload
  - EM300-CL calibration
  - capacitive level sensor
  - non-contact liquid level sensor
  - LoRaWAN level sensor
  - hand wash level sensor
  - EM300-CL downlink commands
  - EM300-CL battery life
  - EM300-CL installation
  - EM300-CL IP67
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - smart restroom sensor
---

# Milesight EM300-CL LoRaWAN Capacitive Level Sensor: Setup, Calibration, Payload and Battery

{% hint style="info" %}
**The Milesight EM300-CL is a non-contact capacitive liquid-level sensor for insulated hand-wash and chemical containers. A two-plate electrode pad sits outside the container, the transceiver is IP67, the electrode is IP30, and one 4000 mAh ER18505 cell is rated for more than ten years at three alarms per day. It is not a metal-tank or through-wall level transmitter: it works only on insulating non-metallic containers, and alarms do not work until a full-liquid calibration has been completed. The guide below reproduces the current V1.1 calibration workflow, `ff bf` calibration-value commands and the `83 ed` alarm packet.**
{% endhint %}

### What the EM300-CL is — and what it is not

The **Milesight EM300-CL** is a battery-powered LoRaWAN sensor for answering one narrow question: is there still enough liquid in an **insulating, non-metallic container**, or has the level fallen below the detection electrode? It uses a thin **two-plate capacitive electrode pad** attached to the outside of the container and a separate IP67 transceiver. The pad is connected by a 1 m lead, has a **56.8 × 25.5 × 0.2 mm** sensing area, and is rated **IP30** because it is an exposed electrode rather than a sealed probe. The transceiver measures **105.6 × 85.2 × 27 mm**, weighs about **110 g** with one cell, and reports over FPort 85 as a fixed Class A LoRaWAN device.

The commercial use case in Milesight's own material is **hand-wash or sanitizer replenishment in restrooms**. That framing matters. The output is a **level status and alarm**, not a continuous litres or percentage reading. A successful installation answers “full”, “empty”, “uncalibrated” or “sensor error”; it does not tell a dashboard that the bottle is 43 % full. If a site needs a continuous level or volume measurement, this is the wrong sensor.

**What it is not.**

* **Not a metal-tank transmitter.** Milesight explicitly limits it to **insulating non-metallic containers** such as plastic, glass and acrylic. Metal walls, conductive coatings and metal-backed containers shield the capacitive field. Absorbent or thick walls such as cement, untreated wood, ceramic tile or brick, and bagged liquid products, are also unsuitable.
* **Not a through-wall radar or ultrasonic gauge.** The electrode pad must be attached to the outer surface at the fill height to be detected. It reads a near-field capacitance change, not distance to the surface.
* **Not a temperature or humidity sensor.** The EM300-CL user guide does not define `03 67` or `04 68` measurement channels for this model. Do not run an EM300-TH decoder against its frames.
* **Not a leak detector.** It monitors the level in a container, not water on a floor. Use EM300-SLD, EM300-ZLD or EM300-MLD for conductive-liquid leak detection.
* **Not self-calibrating for every container.** The device performs one automatic calibration 20 minutes after power-on, but Milesight states that **alarm reporting will not work unless full-liquid calibration is completed**. Re-calibrate whenever the full-liquid height changes.
* **Not a replaceable-cell-only design for every revision.** The datasheet lists one 4000 mAh ER18505 Li-SOCl₂ cell extendable to two. Confirm the fitted capacity and hardware revision; never mix a fresh and a partly used cell.

### Order codes, box contents and accessories

| Item                  | Documented detail                                                                                                                        |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Model                 | Milesight EM300-CL capacitive level sensor                                                                                               |
| Retailer SKU          | `MIL-EM300-CL-868`; workbook price **€61.76 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                            |
| Frequency variants    | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; the `-868` SKU is a shop code, not proof of the exact sub-band    |
| Packing list          | 1 × EM300-CL device; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card; 1 × 3M double-sided tape; 1 × cable tie |
| Supplied sensing part | Two-plate electrode detection sheet on a 1 m lead                                                                                        |
| Required at site      | Non-metallic insulating container, clean flat mounting area, compatible mounting hardware, NFC-capable Android phone for ToolBox         |
| Configuration         | NFC via Milesight ToolBox and FPort 85 downlinks; internal LED and power/reset button                                                    |
| Accessories           | Replacement 4000 mAh ER18505 cell, wall kit, 3M tape and cable ties. A second cell is listed as an option, not as a standard box item    |

The workbook has one clean EM300-CL row and no separate bundle. Buy the transceiver and confirm that the electrode sheet is included; the packing list says it is part of the device, but the electrode is the part most likely to be damaged during installation. Order a spare electrode if the container may be changed or if the lead will be routed through a tight bend.

### Specifications

| Parameter                      | EM300-CL documented value                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------ |
| Wireless technology            | LoRaWAN 1.0.2 / 1.0.3, OTAA or ABP, **Class A**                                                  |
| Frequency bands                | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                   |
| Tx power / sensitivity         | 16 dBm at 868 MHz; 20 dBm at 915 MHz; 19 dBm at 470 MHz; −137 dBm at 300 bps                     |
| Antenna                        | Internal                                                                                         |
| Sensing principle              | Capacitive level detection with a two-plate electrode pad                                        |
| Lead length                    | 1 m                                                                                              |
| Compatible containers          | Insulating non-metallic containers: plastic, glass, acrylic and similar rigid materials          |
| Reported states                | `00` uncalibrated, `01` full, `02` empty, `ff` sensor error or electrode not connected           |
| Configuration                  | NFC via mobile app; downlink commands on FPort 85                                                |
| Local interface                | Internal LED indicator and power/reset button                                                    |
| Power supply                   | 1 × 4000 mAh ER18505 Li-SOCl₂ cell; datasheet says extendable to 2 cells                         |
| Battery life                   | **>10 years** at three alarms per day and 25 °C (datasheet test condition)                       |
| Operating temperature          | −20 to +60 °C                                                                                    |
| Relative humidity              | 0–95 % RH, non-condensing                                                                        |
| Transceiver ingress protection | IP67                                                                                             |
| Electrode ingress protection   | IP30                                                                                             |
| Transceiver dimensions / mass  | 105.6 × 85.2 × 27 mm; 110 g with one battery                                                     |
| Electrode dimensions           | 56.8 × 25.5 × 0.2 mm                                                                             |
| Mounting                       | Transceiver: wall screws or 3M tape. Electrode: cable tie or 3M tape on the outer container wall |

The IP67 rating applies to the **transceiver**, not to the electrode. The electrode is intentionally thin and exposed; it can be wiped clean, but it is not a submersible probe and must not be immersed in the liquid. The device operating range of −20 to +60 °C is narrower than the −30 to +70 °C range of the leak and contact sensors in this batch, which matters for cold-store washrooms and hot utility rooms.

![Milesight EM300-CL capacitive level sensor transceiver and electrode pad](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-cl/em300-cl-capacitive-level-sensor1-small.png)

_The EM300-CL transceiver and two-plate electrode detection sheet. The transceiver is wall mounted; the thin electrode sheet is attached to the outside of an insulating container. Image: Milesight._

![EM300-CL non-contact capacitive sensing diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-cl/em300-cl-capacitive-level-sensor-non-contact-sensing.png)

_Milesight’s non-contact sensing principle: the electrode plates read the change in capacitance through the insulating container wall, so the liquid never touches the electronics. Image: Milesight._

![EM300-CL electrode and transceiver installation](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-cl/em300-cl-capacitive-level-sensor-installation1.png)

_Installation relationship between the wall-mounted transceiver and the electrode sheet. The sheet must align with the target fill height, and the 1 m lead must not be kinked or strained. Image: Milesight._

![EM300-CL NFC configuration in the ToolBox app](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-cl/em300-cl-capacitive-level-sensor-nfc-configuration1.png)

_NFC configuration and the full-liquid calibration button are exposed through Milesight ToolBox; the calibration result is returned as a 04 ee uplink. Image: Milesight._

![EM300-CL smart restroom application](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-cl/em300-cl-capacitive-level-sensor-smart-restroom-solution.jpg)

_The intended application is hand-wash replenishment in restrooms. The sensor reports a low-level alarm before the dispenser runs dry; it is not a continuous percentage level gauge. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The OpenELAB retailer workbook lists **`MIL-EM300-CL-868` at €61.76 incl. VAT** from IoT-Shop. That is a useful budget figure, but it needs four confirmations before purchase:

1. **Band.** The workbook row does not expose an AS923 sub-band, US915 or AU915 variant. Confirm the exact frequency plan in writing.
2. **Cell capacity.** The datasheet allows one or two ER18505 cells. The SKU does not say whether the second-cell option is fitted; the >10-year headline is a laboratory condition, not a guarantee for every cadence.
3. **Electrode length and container fit.** The standard lead is 1 m. A container with a deep jacket or a remote transceiver position may need a longer/custom lead, which is not a standard workbook line.
4. **Spare electrode.** Because the electrode is IP30 and mechanically delicate, a spare is cheap insurance against a damaged lead during cleaning or container replacement.

### Hardware, mounting and enclosure

The transceiver is an ABS/PC white enclosure with an internal antenna, LED and power button. Mount it on a wall or bracket within reach of the 1 m electrode lead, with the cable entering from a strain-relieved path. Milesight shows screw mounting and 3M tape for the transceiver; the electrode itself is held with a cable tie or 3M tape. The electrode must lie flat against the **outside** of the container, aligned with the liquid level at which the alarm should occur. A wrinkle, air gap or thick adhesive layer changes the capacitance and makes calibration unstable.

The container material is the first design decision. Plastic, glass and acrylic are the documented compatible group. Do not specify the EM300-CL for a stainless-steel tank, an aluminium jerrycan, a metal-lined carton, a ceramic sink, a concrete sump, wood, or a bag-in-box where the liquid is held in a flexible bag. The capacitive field must pass through a thin, insulating wall and return a stable difference when liquid fills the region behind the pad. If the wall is thick or absorbent, the change may be too small or may drift with ambient humidity.

Keep the electrode dry and clean on its **outer** face. Hand-wash residue, dust and condensation can create a parallel capacitance path; wipe with a damp cloth and dry before calibration. Do not use abrasives on the thin electrode. Route the lead away from mains cables, motors and switched-mode power supplies. Although the measurement is capacitive, a long lead running beside a mains cable can couple noise into the front end. Fix the lead at both ends so that cleaning staff do not pull on the electrode connection.

Two sensors should not be mounted closer than about **15 cm**, according to Milesight's calibration guidance, because their electrode fields can interact. If a dual-container cabinet needs two EM300-CL units, separate them horizontally or use a metallic partition only if the RF and sensing design has been checked; a metal partition can also block LoRaWAN. For a single container, test the top, middle and bottom of the usable fill range before accepting the installation.

### Configuration decisions

The EM300-CL has fewer settings than the temperature/humidity EM300 models, but the few it has are consequential.

| Decision                                            | Options in ToolBox                           | Recommended starting point                                        | Why it matters                                                                                                      |
| --------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Reporting interval                                  | 1–1440 minutes; factory **1440 minutes**     | 60 minutes in a pilot; 360–720 minutes once stable                | The default reports only once a day. A daily cadence is fine for a weekly refill cycle but slow for fault detection |
| Full-liquid calibration                             | Calibrate button or `ff 62 ff`               | Perform on the installed container at the true full level         | No alarm works until full-liquid calibration is done. Repeat after any fill-height or container change              |
| Alarm reporting                                     | Enable/disable; dismiss report optional      | Enable reporting and dismiss report                               | Without dismiss reporting, a dashboard cannot tell that the container was refilled                                  |
| Status detection interval                           | Must be **less than** the reporting interval | 1–5 minutes for a hand-wash dispenser                             | This is how often the device checks the electrode after an alarm; it must be shorter than the report cadence        |
| Alarm reporting times                               | 1–65535 depending on the command field       | 3–5 times, then rely on periodic reporting                        | Repeated alarm frames improve delivery odds without creating a permanent alarm storm                                |
| Report interval and detection interval relationship | `ff bb` interval < `ff 8e` interval          | Keep a clear margin, e.g. detect every 2 min, report every 60 min | A detection interval longer than the report interval is an invalid configuration                                    |
| Password                                            | Default `123456`                             | Change it and record in the secret manager                        | NFC write access is physical access; the password is not a network security control                                 |

A sensible pilot uses a one-minute report interval only during the **calibration and acceptance session**. Once the electrode values are stable, return the report interval to 60 minutes or the site's operational cadence. Leaving a one-minute interval in place is the most common way to turn a ten-year battery claim into a few months of service.

### Full-liquid calibration, step by step

Milesight's calibration process exists because two containers of the same nominal size can have different wall thickness, dielectric properties and fill geometry. The automatic calibration 20 minutes after power-on gives the radio a baseline, but the alarm thresholds need a **full-liquid reference**. Use the procedure below and record every number in the asset record.

1. **Set the reporting interval to 1 minute** in ToolBox so the current values refresh quickly. Keep the container upright and at its normal operating position.
2. **Fill the container to the intended full level** so the liquid surface is in the middle of the two electrode plates. If the liquid is thick or leaves residue on the inside wall, wait for it to settle before reading.
3. **Wait more than one minute**, then read the device and record the current capacitance difference **ΔC1**. In ToolBox this is the current value shown under Calibration Settings.
4. **Add liquid to the true full line** and wait more than one minute. Record **ΔC2**.
5. **Calculate the full-liquid judgement value** as `|ΔC2 − ΔC1|`. Milesight's worked example uses ΔC1 = −89 and ΔC2 = −58, giving **31**.
6. **Write that result to Full Liquid Judgement Value.** The corresponding downlink is `ff bf 03` followed by the value as UINT16/100 in little-endian, followed by zero padding. For a 0.8 judgement, for example, use `ffbf03500000000000000000` (0x0050 = 80 → 0.80).
7. **Verify both ends of the range.** Lower the level below the electrode and wait; the status should become empty and, if alarm reporting is enabled, an `83 ed` alarm should arrive. Refill above the electrode and confirm the status returns to full and a dismiss packet is reported if enabled.
8. **Return the report interval** to the operational value (for example 60 minutes) and read the configuration back.

If the status remains `ff` (sensor error / not connected), first check that the container is insulating and non-metallic, that the electrode is flat against the wall, that the lead is seated, and that the container is within the documented temperature range. If the state flips erratically, use the enquiry command `ff be 00`, `01` or `02` to inspect the calibration values and current capacitance before editing judgement thresholds. A reading that is plausible but wrong usually means the electrode is too high or too low, not that the radio is faulty.

### Payload and worked decodes

The EM300-CL payload follows the Milesight channel/type grammar on **FPort 85**. The current V1.1 user guide defines battery, liquid-level status, calibration status and liquid-level alarm. It does **not** define temperature, humidity or local history records; a decoder should reject those channels rather than inventing values.

| Channel / type                                            | Meaning                   | Length           | Decode                                                                                                 |
| --------------------------------------------------------- | ------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------ |
| `01 75`                                                   | Battery level             | 1 byte           | UINT8, direct %. `64` = 100 %, `01` = 1 % low-battery report                                           |
| `03 ed`                                                   | Liquid level status       | 1 byte           | `00` uncalibrated, `01` full, `02` empty, `ff` sensor error or electrode not connected                 |
| `04 ee`                                                   | Calibration status        | 1 byte           | `00` failure, `01` success                                                                             |
| `83 ed`                                                   | Liquid level alarm        | 2 bytes          | Byte 1: `00` uncalibrated, `01` full, `02` empty, `ff` error. Byte 2: `01` alarm, `00` alarm dismissed |
| `ff 0b` / `ff 01` / `ff 09` / `ff 0a` / `ff 0f` / `ff 16` | Basic information         | 1–8 bytes        | Power-on, protocol, hardware, software, class and 16-digit serial number                               |
| `fe be`                                                   | Calibration enquiry reply | 1 + 6 or 8 bytes | Reply to `ff be 00/01/02`; values are UINT16/100 in little-endian                                      |

**Worked example 1 — periodic status.** `017564 03ed01` decodes as `01 75 64` → battery **100 %**; `03 ed 01` → **full**. This is the normal periodic frame when the container is refilled and the report interval has elapsed.

**Worked example 2 — alarm packet.** The user guide prints `83ed00` and annotates the liquid status as `01=empty`. That annotation is inconsistent: the defined byte-1 values make `00` **uncalibrated**, while `02` is **empty**. Read the byte literally (`00` = uncalibrated) and verify the actual frame on a live device before building an alarm rule. An empty-level alarm should carry byte 1 `02` and byte 2 `01`, i.e. `83ed0201` by the table definition.

**Worked example 3 — low battery.** `017501` decodes as battery **1 %**. This is an alarm-class frame, not a normal periodic percentage.

**Worked example 4 — calibration enquiry.** Request `ffbe00` asks for the capacitance calibration values. The reply `febe 00 2015 cd15 ad00` decodes as:

* `20 15` → little-endian `0x1520` = 5408 → **54.08** (C1′)
* `cd 15` → little-endian `0x15cd` = 5581 → **55.81** (C2′)
* `ad 00` → little-endian `0x00ad` = 173 → **1.73** (ΔC′)

If the decoder receives an unknown `03` or `04` channel, log it as an unsupported model channel rather than emitting a temperature. The CL is a level-only device; a mixed decoder keyed only on channel numbers will silently produce nonsense on this page's frames.

### Downlink command reference

All commands use FPort 85 and are sent as `channel + type + parameter`. Class A means the device must transmit before it can hear a downlink; queue the command and wait for the next report or press the button to wake the radio.

| Function                         | Command                          | Length | Definition and example                                                                                                                                          |
| -------------------------------- | -------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reboot                           | `ff 10 ff`                       | 1      | Reboots the device; safe first downlink test                                                                                                                    |
| Reporting interval               | `ff 8e 00 + UINT16 minutes`      | 3      | Range 1–1440 min. `ff8e001400` = 20 min (`14 00` → 0x0014)                                                                                                      |
| Status detection interval        | `ff bb 00 + UINT16 minutes`      | 3      | Must be less than the reporting interval; `ffbb001400` = 20 min                                                                                                 |
| Alarm reporting control          | `ff 7eCTRL 00 00 + UINT16 times` | 5      | CTRL `00` disable, `01` alarm only, `81` alarm + dismiss. `ff7e8100000500` = alarm and dismiss enabled, 5 reports                                               |
| Full-liquid calibration          | `ff 62 ff`                       | 1      | Starts the full-liquid calibration after the container is at the full line                                                                                      |
| Change capacitance / judgement   | `ff bf` + 8 parameter bytes      | 9      | Byte 1 selects `00/02/04/06` calibration values or `01/03/05/07/09` judgement values; UINT16/100. `ffbf03500000000000000000` sets full-liquid judgement to 0.80 |
| Enquire calibration value        | `ff be 00`, `01` or `02`         | 1      | `00` calibration values, `01` current values, `02` judgement values; reply is `fe be`                                                                           |
| Stop / ignore malformed commands | —                                | —      | Reject an opcode that is not in the table above; the device does not document a generic “set level” command                                                     |

**Calibration value byte layout.** For `ff bf`, when Byte 1 is `00` (all calibration values), Bytes 2–3 are C1′, Bytes 4–5 are C2′, and Bytes 6–7 are ΔC′, with Bytes 8–9 zero. When Byte 1 is `03` (full-liquid judgement), Bytes 2–3 carry the judgement and the rest are zero. The exact fields are reproduced in the downlink table above because a shifted byte is the most common reason a calibration write appears to succeed but changes nothing.

### History, retention and outages

The EM300-CL **user guide does not document local data storage, retransmission or historical inquiry commands**. That is a deliberate difference from the EM300-MCS, EM300-SLD and EM300-ZLD, which expose `20 ce` history and `fd 6b`/`fd 6c` enquiries. The CL communicates the current level, calibration status and alarm state; if the network is down when an alarm occurs, the packet may be lost unless the server/gateway path provides its own buffering.

For a hand-wash refill workflow this limitation is usually acceptable: the alarm is a replenishment reminder, not a regulatory log. If the site requires an auditable history of every level change or outage, pair the CL with a gateway that has reliable backhaul and a network server that records all uplinks, or select a sensor family that documents local history. Do not assume that a recorded `03 ed` stream is a history log.

There is also no documented battery percentage trend channel beyond the periodic `01 75` report and the 1 % low-battery alarm. Trend analysis needs the server-side time series of those frames, not a device history query.

### Battery, installation scenarios and deployment

A single ER18505 Li-SOCl₂ cell gives the >10-year laboratory figure at **three alarms per day and 25 °C**. The actual life depends on report interval, spreading factor, temperature, alarm frequency and whether the optional second cell is fitted. At a 60-minute periodic report the battery budget is much worse than at the default 1440 minutes, even though the sensor has no display. Use the calculator supplied by the network-server or a conservative measured current profile; do not quote ten years for a one-minute pilot.

The classic deployment is a **restroom consumables cabinet** with a 500 ml–5 L plastic hand-wash bottle. The electrode is taped or cable-tied at the refill threshold, the transceiver is mounted 10–30 cm away on the wall, and the alarm is routed to facilities or a cleaning task system. A second scenario is a **plastic chemical drum** in a commercial laundry or cleaning room, where the sensor warns that a drum is nearly empty. A third is a **glass or acrylic laboratory reservoir** where the liquid is compatible with the container and maintenance staff can access the electrode.

Do not deploy the CL on a metal tank, a bag-in-box, a ceramic sink, a concrete sump, a dark opaque container where the electrode cannot be inspected, or a container whose wall is thick enough to make the capacitance change unreadable. Do not mount the electrode over a label, air gap or double-wall jacket. If the container is routinely washed down with a hose, protect the IP30 electrode from direct jets and dry it before recalibration.

Commissioning acceptance should include: a stable full reading for at least three report cycles; an empty reading after the liquid is drawn below the electrode; an alarm frame with byte 2 = `01`; a dismiss frame after refill if enabled; a successful `ff be` enquiry; and a documented return to the operational report interval. Photograph the electrode position and record the container type, wall thickness, full/empty calibration values and final report interval.

### Troubleshooting

| Symptom                                       | Likely cause                                                                                 | Check and fix                                                                                                   |
| --------------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Status always `00` (uncalibrated)             | Full-liquid calibration not done                                                             | Run the calibration procedure and confirm a `04 ee 01` success packet                                           |
| Alarm never fires                             | Alarm reporting disabled, or calibration absent                                              | Enable alarm reporting in ToolBox or via `ff 7e`; verify the container actually reaches the empty state         |
| Status `ff`                                   | Electrode not connected, lead damaged, wrong container material or out of range              | Check the 1 m lead, connector, flat mounting and non-metallic container; inspect for moisture or a broken trace |
| Status flips full/empty with no liquid change | Electrode air gap, wall flex, nearby metal, second sensor too close                          | Reattach flat, move mounts at least 15 cm apart, remove metal objects and recalibrate                           |
| Alarm repeats too often                       | Alarm times or detection interval too aggressive                                             | Reduce alarm reporting times, keep detection interval below report interval, and allow a dismiss state          |
| Periodic report arrives daily only            | Factory reporting interval is 1440 min                                                       | Set `ff 8e` to the required minutes and read back                                                               |
| Decoder shows strange temperature             | An EM300-TH decoder is being used                                                            | Use the CL map on this page: `03 ed` is level status, not temperature                                           |
| Downlink ignored                              | Device is Class A and asleep, command was sent outside a receive window, or interval invalid | Queue before the next uplink, check the receive window and confirm detection interval < report interval         |
| NFC cannot write                              | Phone case, NFC position, low battery or wrong password                                      | Remove the case, move the phone over the marked area, check the cell and reset the ToolBox password             |

### Frequently asked questions

**Can EM300-CL measure a metal container?** No. Milesight limits it to insulating non-metallic containers. Use a different sensing technology for metal tanks.

**Does it report a percentage full?** No. It reports uncalibrated, full, empty or sensor error, plus an alarm/dismiss bit. A dashboard can display a binary state, not a continuous level.

**Why is the default reporting interval 1440 minutes?** It is a battery-life default for a slow refill cycle. Change it for the site requirement and recalculate battery life.

**Can I calibrate with water only?** Calibrate with the **actual liquid and actual container** at the real full level. Viscosity, residue and wall wetting affect the capacitance; the user guide specifically advises waiting for thick liquid to settle.

**What is the `ff bf` judgement value?** It is the difference `|ΔC2 − ΔC1|` measured during calibration, stored as UINT16/100. A larger value is not automatically better; it must match the actual container.

**Does it store history when the gateway is down?** The CL user guide does not document local storage or retransmission. Plan gateway/server buffering or choose a different family if audit history is required.

**Can two sensors share one container?** Only with care. Two electrode fields can interfere; keep them at least 15 cm apart and verify both readings before relying on them.

**Is the electrode waterproof?** The transceiver is IP67, but the electrode sheet is IP30. It is an exposed sensing surface and must not be immersed.

### Downloads and official references

| Document                  | What it is                                                  | Link                                                                               |
| ------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| EM300-CL datasheet        | Specification, packing, dimensions, battery condition       | `https://resource.milesight.com/milesight/iot/document/em300-cl-datasheet-en.pdf`  |
| EM300-CL user guide       | V1.1 (15 Nov 2024): NFC, calibration, payload and downlinks | `https://resource.milesight.com/milesight/iot/document/em300-cl-user-guide-en.pdf` |
| EM300-CL product page     | Images and feature summary                                  | `https://www.milesight.com/iot/product/lorawan-sensor/em300-cl`                    |
| Milesight SensorDecoders  | Reference decoders for review and testing                   | `https://github.com/Milesight-IoT/SensorDecoders`                                  |
| Milesight download centre | Firmware and current document revisions                     | `https://www.milesight.com/iot/resources/download-center/`                         |
| Milesight support         | Knowledge base and tickets                                  | `https://support.milesight-iot.com`                                                |

### References, conflicts and gaps

This page was written from the **EM300-CL datasheet**, the **EM300-CL user guide V1.1 dated 15 November 2024** (which added the calibration settings), the live Milesight product page and the OpenELAB retailer workbook captured on 18 December 2026.

1. **Alarm example annotation conflict.** The user guide prints `83ed00` and labels the first data byte “01=empty”. The definition table says `00=uncalibrated`, `01=full`, `02=empty`; the example is internally inconsistent. Decode byte-for-byte and confirm on firmware before using it as a test vector.
2. **Container limits are strict.** The datasheet says insulating non-metallic containers (plastic, glass, acrylic). Absorbent or thick materials (cement, wood, ceramic tile, brick) and bagged liquids are excluded; a metal tank is unsuitable.
3. **IP rating split.** Transceiver IP67; electrode sheet IP30. Marketing images can imply the whole assembly is waterproof; the electrode is not.
4. **Two-cell option.** The datasheet says one 4000 mAh cell is extendable to two. The retailer SKU does not state the fitted capacity. The >10-year claim is for three alarms per day at 25 °C, not every report interval.
5. **No local history documented.** Unlike the MCS/SLD/ZLD/MLD pages, the CL guide has no `20 ce` storage or `fd 6b`/`fd 6c` inquiry chapter. Do not assume it exists.
6. **Workbook band abstraction.** `MIL-EM300-CL-868` is a retailer SKU; the exact EU868/AS923/etc. variant and current stock must be confirmed.
7. **No hardware testing.** All values here are from the documents. A pilot should repeat the full/empty calibration and confirm the alarm byte semantics on the installed firmware.

### LoRaWAN network-server settings that matter

EM300-CL belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-CL user guide and datasheet; they are not assumptions from another manufacturer's device.

| Setting               | Value to use                                                   | Practical consequence                                                                                                                              |
| --------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification | 1.0.2 and 1.0.3                                                | Select the matching MAC version in the server if it offers a choice; keep the same version for the whole site                                      |
| Activation            | OTAA preferred; ABP supported                                  | OTAA is easier to rotate and audit. Use ABP only on a controlled test bench or legacy server, and replace the factory session keys                 |
| Device class          | Class A, fixed                                                 | The sensor opens receive windows only after an uplink. Queue configuration downlinks before a scheduled report or trigger a report with the button |
| AppEUI / JoinEUI      | `24E124C0002A0001`                                             | Shared by the family; it does not identify an individual sensor                                                                                    |
| Application port      | FPort 85                                                       | Both uplinks and downlinks use port 85. A decoder listening on another port will appear to receive nothing                                         |
| Default AppKey        | Device EUI repeated twice for units produced since Q4 2025     | Example: `24e1241234567890` + `24e1241234567890`. Older units use `5572404C696E6B4C6F52613230313823`                                               |
| ABP defaults          | NwkSKey and AppSKey use the legacy ASCII string above          | The default DevAddr is derived from the 5th–12th serial-number digits. Re-key before production                                                    |
| Frequency plans       | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 | Order the exact band variant. The region cannot be changed reliably in the field by a downlink                                                     |
| Maximum Tx power      | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz        | Regional duty-cycle and legal limits still apply; do not raise power to hide a poor installation                                                   |
| Receiver sensitivity  | −137 dBm at 300 bps                                            | A good link budget is not a substitute for antenna height and a clear Fresnel zone                                                                 |
| Antenna               | Internal                                                       | Do not wrap the housing in metal, mount it inside a metal cabinet, or place it directly on foil-faced insulation                                   |

Milesight documents the usual channel-mask rule for its gateways: on CN470, US915 and AU915 the end device should use the gateway's 8-channel block, commonly channel indices 8–15. Confirm that the gateway and the network-server channel plan agree before blaming the sensor for a join failure. A join request that reaches the gateway but receives no accept is usually a key, AppEUI/JoinEUI or channel-plan mismatch; a join request that never reaches the gateway is an RF, band or gateway problem first.

For this model the important channels are battery `01 75`, liquid-level status `03 ed`, calibration result `04 ee` and the two-byte level alarm `83 ed`; the V1.1 calibration enquiry reply uses `fe be`. The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

The EM300-CL is unusual in this batch: it has no temperature/humidity channel, no D2D controller and no documented local history. Its decoder should therefore accept the battery, level, calibration and `83 ed` alarm channels only, and reject temperature/contact/leak channels as unsupported for this model.

### Commissioning the EM300-CL without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-CL
8. **Finish with a negative test and a sealed handover.** Block one report or place the device out of range for one interval, confirm storage/retransmission or alarm behaviour, restore the link and verify replay. Then close the enclosure, strain-relieve any cable, photograph the final mounting and attach the configuration record to the asset.

### Decoder implementation checklist

A decoder for this batch should be small, boring and testable. The subtle bugs are almost always in framing, scaling or treating diagnostics as measurements. Before a decoder reaches a dashboard, review each item below against the real frame stream.

* **Walk the buffer; do not index fixed offsets.** An uplink contains only the channels present in that report. A periodic frame, an alarm frame, a low-battery frame and a history record have different lengths. Read channel and type, look up the length for that pair and continue until the buffer is exhausted.
* **Use little-endian and signed types correctly.** Temperature is a signed INT16 divided by 10; humidity is an unsigned byte divided by 2 on the models that carry it. A negative temperature that appears as 6553.5 °C is an unsigned-conversion defect.
* **Handle the error sentinels.** Milesight uses values such as `ff`, `8001`, `8002`, `8003` and `ffff` for invalid, disconnected or over-range readings. Publish `null` with a reason instead of a plausible but false number.
* **Separate state from alarm.** A periodic leak/contact/level value is current state; an `83 ed`, `85 00`, `85 e1`, `05 00` or `06 00` alarm frame has its own event semantics. Do not turn every state byte into a new alarm.
* **Decode history as records, not as live telemetry.** History frames carry their own Unix timestamp and often omit or zero fields not fitted to that model. Keep the timestamp from the payload, not the arrival time.
* **Distinguish firmware-dependent channels.** Older pulse-counter firmware uses different uplink and history lengths. Inspect the firmware version in the basic-information packet and select the matching path; reject the wrong length rather than truncating it.
* **Keep the raw frame and version the decoder.** Store the original hex alongside decoded output and record the decoder commit in the network-server configuration. Milesight's `Milesight-IoT/SensorDecoders` repository is a reference to review and test, not an unreviewed dependency.
* **Unit-test the page examples.** Every worked decode below is a regression vector. Include normal, alarm, low-battery, history and malformed lengths. A decoder change that breaks one vector should never be promoted.

### Firmware, security, spares and end of life

Treat the sensor as a long-lived field asset rather than a disposable radio. Keep one spare of the exact model and band on the shelf, pre-configured except for its DevEUI and keys, so a water-damaged or failed unit can be replaced without an international order. Store join keys, ABP session keys and the ToolBox NFC password in a secret manager. Restrict who may read them, rotate them when a contractor leaves, and never paste them into a public work order.

Record the installed firmware and the user-guide revision with the asset. A later accuracy or command question is much easier to answer when the revision is known. If FUOTA is used, schedule the transfer outside critical reporting windows, verify battery condition, and run the full payload regression after reboot; a successful transfer does not prove every channel survived. If FUOTA is not used, record that decision at handover.

Retire a device deliberately: delete its identity and keys from the network server, remove it from dashboards and alarms, wipe the configuration before the hardware leaves the organisation, and keep the final firmware/configuration record for the retention period. For spares and accessories, match band, connector, membrane/cable length and mounting hardware exactly. A cable that fits mechanically can still be the wrong sensing element.

### Downloads, revisions and validation trail

The documents below are the primary sources for this page: the current product datasheet, the model-specific user guide, the product page from which the diagrams were taken, and Milesight's decoder repository. Check the revision date printed on the first page before quoting a specification, and check the installed firmware before assuming that a downlink or history format exists. The retailer workbook is a purchasing snapshot, not a technical specification: use it to find an order code and price, then confirm the exact band, revision and included accessories with the seller in writing.

OpenELAB writes these guides to make the official documentation usable, not to replace it. Where two official sources disagree, both are reproduced and the conflict is flagged in the relevant section. No hardware was tested for this page, so every value is documentary and every deployment should repeat the bench checks above.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-DI pulse counter](milesight-em300-di-lorawan-pulse-counter.md) · [EM300-MCS contact sensor](milesight-em300-mcs-door-window-contact-sensor.md) · [EM300-MLD membrane leak sensor](milesight-em300-mld-water-leak-sensor.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
