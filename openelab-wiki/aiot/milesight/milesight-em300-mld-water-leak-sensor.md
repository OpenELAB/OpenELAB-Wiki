---
description: >-
  Milesight EM300-MLD LoRaWAN membrane water-leak sensor guide: 400 × 400 mm
  printed detection film, 1.5 cm soaking trigger, cutting and reuse rules,
  1,000-record storage, payload examples, alarm and D2
keywords:
  - Milesight EM300-MLD
  - EM300-MLD datasheet
  - EM300-MLD user guide
  - EM300-MLD payload
  - membrane leak sensor
  - LoRaWAN water leak sensor
  - printed leak detection film
  - EM300-MLD installation
  - EM300-MLD downlink commands
  - EM300-MLD battery life
  - EM300-MLD history data
  - water leakage alarm
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - server room leak detection
  - Milesight D2D
---

# Milesight EM300-MLD LoRaWAN Membrane Leak Sensor: Film Installation, Payload, Alarms and Reuse

{% hint style="info" %}
**The Milesight EM300-MLD uses a flexible 400 × 400 × 0.25 mm printed membrane to detect conductive liquid across a floor area, drip tray, cabinet base or equipment surround. A leak is triggered when conductive water bridges the printed black paths over a soaking length greater than 1.5 cm. The device has no temperature or humidity channels, stores 1,000 history records, reports over FPort 85 and can switch a nearby Milesight D2D device. The membrane is reusable, but cutting the wrong way breaks the sensing path; this page reproduces the installation, payload, alarm and cleanup rules.**
{% endhint %}

### What the EM300-MLD is — and what it is not

The **Milesight EM300-MLD** is a battery-powered LoRaWAN leak sensor built around a **flexible printed membrane**, not a metal probe and not a sensing cable. The membrane is a 400 × 400 × 0.25 mm sheet with printed conductive paths and two connection tabs. One side carries the black sensing lines and must face the area where liquid can collect; the other side has 3M adhesive for fixing the sheet. When conductive liquid bridges the black tracks over a sufficient length—documented by Milesight as **soaking length > 1.5 cm**—the sensor reports `05 00 01` and can raise a LoRaWAN alarm or a D2D event.

The MLD is designed for **larger-area detection where the leak location does not need to be pinpointed**. Typical locations are under a refrigerator, washing machine, pump, water purifier or equipment cabinet; a server-room raised-floor boundary; a workshop bench; or a small sump where a probe might miss water spreading sideways. The membrane can be cut to the required shape, reused after drying, and mounted flat on a clean surface. It is an **area/zone detector**, not a linear distance-measuring cable and not a point probe.

The transceiver is the same 105.6 × 85.3 × 27 mm IP67 wall-mount family used elsewhere in the EM300 line. It weighs about **142 g with one battery**, uses a 4000 mAh ER18505 Li-SOCl₂ cell as standard, and contains no temperature or humidity sensor. A decoder that assumes every EM300 leak page carries `03 67` or `04 68` will find bytes that are not there; the MLD’s periodic frame is just `05 00` plus battery, alarm and history packets.

**What it is not.**

* **Not a point probe.** It can cover an area, but it cannot tell the server whether the liquid entered at the left or right edge. Use SLD for a point, ZLD for a route, and MLD for a flat area.
* **Not a roof-leak or condensation sensor.** It needs conductive liquid to bridge the printed tracks. Pure condensation, oil, fuel, paint and non-conductive chemicals may not trigger it, and Milesight does not publish a chemical-compatibility matrix.
* **Not a temperature or humidity logger.** The MLD has no `03 67` or `04 68` channels. Do not use a generic EM300-TH/SLD decoder without rejecting those keys.
* **Not a permanent immersion probe.** The membrane is a printed film; prolonged immersion, sharp debris and abrasive cleaning can shorten its life. It is intended to be dried and reused after a leak.
* **Not a positioning system.** It reports that liquid reached the membrane, not the exact point, area or volume.
* **Not a sacrificial fuse.** The printed lines can be damaged by scratching or rubbing. Clean gently and never scrape the detection side.

### Order codes, box contents and accessories

| Item               | Documented detail                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| Model              | Milesight EM300-MLD membrane leakage detection sensor                                                                                |
| Retailer SKU       | `MIL-EM300-MLD-868M`; workbook price **€90.32 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                      |
| Frequency variants | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; the retailer suffix may identify EU868, but confirm the label |
| Packing list       | 1 × EM300-MLD device including the detection membrane; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card    |
| Membrane           | Printed flexible film, **400 × 400 × 0.25 mm**, customizable; two connection tabs; adhesive on the non-detection side                |
| Membrane lead      | **1000 mm** between the film/connector arrangement and the device; customizable                                                      |
| Transceiver        | 105.6 × 85.3 × 27 mm; ABS + PC flame-retardant white housing; IP67                                                                   |
| Weight             | 142 g with one battery                                                                                                               |
| Mounting           | Transceiver: wall screws, 3M tape or cable ties. Membrane: flat on the detection surface, with the integral 3M side                  |
| Configuration      | NFC via Milesight ToolBox; FPort 85 commands                                                                                         |
| Optional power     | 8000 mAh version listed; confirm the fitted capacity before writing a battery-life statement                                         |

The membrane is the sensing element, not an ordinary accessory. Check it for creases, punctures, missing black lines and damaged connector tabs on receipt. Keep the protective liner in place until the surface is prepared. The MLD packing list does not include a separate probe, cable ties for a pipe route, or a floor fixing kit; those must come from the installation contractor.

### Specifications

| Parameter               | EM300-MLD figure                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Wireless technology     | LoRaWAN 1.0.2 / 1.0.3 and Milesight D2D; internal antenna                                                                       |
| LoRaWAN class           | Class A, OTAA or ABP; confirmed mode may retry once if no ACK                                                                   |
| Frequency bands         | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                                  |
| Tx power                | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                                         |
| Receiver sensitivity    | −137 dBm at 300 bps                                                                                                             |
| Detection principle     | Conductive liquid bridging the printed black sensing tracks                                                                     |
| Trigger medium          | 400 × 400 × 0.25 mm printed leak-detection film; size customizable                                                              |
| Trigger condition       | **Soaking liquid length > 1.5 cm** across the printed sensing path                                                              |
| Liquid type             | Conductive liquid such as water, weak acid or weak base; compatibility with a specific chemical must be confirmed               |
| Local storage           | **1,000 history entries**; data retransmission and retrievability supported                                                     |
| Environmental telemetry | None. No temperature or humidity channels are listed for MLD                                                                    |
| Alarms                  | Water leakage; low battery; D2D controller event                                                                                |
| D2D                     | Controller; default key is the legacy Milesight ASCII key; leak (`03`) and no-leak (`04`) events                                |
| Power                   | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh version optional                                                                        |
| Datasheet battery life  | **Around 10 years at SF7**; **5.3 years at SF10 EU868**; **3.9 years at SF10 US915**, with one hour of leakage per day at 25 °C |
| Operating environment   | −30…+70 °C; 0–95 % RH non-condensing                                                                                            |
| Enclosure               | IP67 transmitter; printed membrane is not a sealed probe                                                                        |
| Approvals               | CE, FCC, ISED                                                                                                                   |
| Weight                  | 142 g with one battery                                                                                                          |

The battery table is tied to a low leak activity assumption and a 10-minute-style reporting plan. Leak alarms, D2D transmissions, alarm repeats, retransmission and a poor spreading factor reduce life. The MLD’s general report interval should be checked in ToolBox because the shared EM300-series guide and the MLD-specific manual do not present the same default in every place; the MLD user guide lists 1,080 minutes in its general setting while the family guide mentions 10 minutes for other models. Set `ff 03` explicitly and record the seconds value.

![Milesight EM300-MLD membrane leak detection sensor and transceiver](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-1-small.png)

_The EM300-MLD transceiver and its printed detection membrane. The flexible film is the sensing element; the transceiver contains the radio, battery and connector. Image: Milesight._

![EM300-MLD flexible printed detection membrane](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-membrane-customization.jpg)

_The membrane has printed black sensing lines, two connection tabs and a 3M adhesive side. It can be cut to shape only in a direction that keeps the black paths continuous. Image: Milesight._

![EM300-MLD membrane and transceiver installation](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-installation.png)

_Place the detection side flat against the leak-prone surface and fix the transceiver on an adjacent wall. The membrane should not be crimped, bridged by debris or folded back on itself. Image: Milesight._

![EM300-MLD under-appliance application example](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-application.jpg)

_Under-sink, appliance and equipment-cabinet areas are the intended applications. The film detects liquid that spreads across the covered area; it does not report the exact entry point. Image: Milesight._

![EM300-MLD stored data and retransmission](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-data-storage.jpg)

_With storage enabled, the device keeps up to 1,000 records. Each `20 ce` frame carries a timestamp and leak status, with the middle bytes fixed to `000000` because MLD has no temperature or humidity channels. Image: Milesight._

![EM300-MLD NFC configuration steps](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-mld/em300-mld-membrane-leakage-detection-sensor-nfc-confoguration-1.png)

_NFC configuration in Milesight ToolBox is used to set the radio profile, reporting interval, alarm behaviour and local storage. Read back every written value before closing the housing. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The OpenELAB workbook lists **`MIL-EM300-MLD-868M` at €90.32 including VAT**. The `868M` suffix suggests an EU868 variant, but the order must confirm the exact region because the model family spans CN470 through AS923 and the frequency band is not field-selectable by a normal downlink. Confirm that the membrane is the standard 400 × 400 mm sheet or a custom size, and ask whether the connector is the single-ended type shown in the user guide.

The MLD’s membrane can be cut into two pieces using its two tabs, and the user guide explicitly says one membrane supports two EM300-MLD devices when the cut follows the permitted direction. That is useful for a pair of adjacent cabinets, but it also means the buyer must plan the cut before installation: a badly cut membrane cannot donate a usable second tab. Keep at least one spare membrane for a critical site, because a torn film is a mechanical single point of failure even though the transceiver is robust.

### Membrane handling, cutting and installation

The membrane has two distinct sides. The side with the **black printed lines** is the detection side and must face the area where liquid can collect. The other side carries 3M adhesive and can be stuck to a clean, flat surface. Before installing, decide whether the film will lie freely on a floor/drip tray, be taped to a wall, or be placed detection-side-up under an appliance. The detection surface must contact the wet area; covering it with a thick mat or sealing it inside a waterproof pouch defeats the sensor.

**Cut only in the permitted direction.** The membrane has printed conductors running between the tabs and across the sheet. The user guide shows a cutting direction that keeps each tab connected to a continuous black path. A cut across the conductors can isolate part of the film or disconnect a tab. If the sheet is being split into two devices, cut along the marked safe line and test both halves with a wet cloth before installation. Do not cut through a black line, punch holes through the sensing area or trim a tab to make it fit.

**Prepare the surface.** Clean away dust, grit, oil, loose paint and adhesive residue. The mounting location should be flat and free of deep gaps, screw heads, sharp metal edges and objects that could puncture the film. Remove the protective liner from the detection side only when the sheet is in its final position. If the 3M side is used, press the film down evenly from the centre outward, avoiding wrinkles and air pockets. A crease changes the spacing between the printed lines and can cause a false leak or a dead spot.

**Connect the tab correctly.** Slide one tab into the connector on the EM300-MLD until the black lines meet the two metal contacts, then close the connector cover. The tab must be fully seated, not pulled sideways or bent at the connector mouth. Strain-relieve the 1000 mm lead so a person walking past cannot tug the film out of the connector. Keep the connector dry and above the likely water line; a wet connector can look like a permanent leak and corrode the contacts.

**Test after installation.** Set the report interval to one minute, wet a clean cloth and touch it across the printed sensing area for more than one minute. Confirm the status changes to **Leaked**. Remove the cloth, dry the detection side gently with a soft cloth and confirm the status returns to **No leak** after another minute. Do not rub the black lines; the guide warns that abrasion reduces sensitivity or disables detection. Restore the operational interval and record the result.

**Maintenance and reuse.** After a real leak, isolate the equipment, remove the membrane from the wet area, dry both sides and inspect the black paths for damage. The membrane can be reused if the tracks are intact and the connector tab is clean. Clean with a soft damp cloth; do not use a wire brush, solvent that attacks the film, or a high-pressure washer. Hang the film flat to dry rather than folding it. If the sheet has been cut into two pieces, label which piece belongs to which device.

### Configuration decisions before you join

1. **Set the report interval deliberately.** The MLD user guide’s general settings list a default of **1080 minutes** (18 hours); the shared EM300 family guide lists 10 minutes for other models. Check the live ToolBox value and send `ff 03` explicitly. A leak alarm is normally immediate, but periodic state and battery reports follow this interval.
2. **Choose whether leak alarms repeat.** Alarm Setting is `ff 06` with byte 1 `11` to enable; bytes 6–7 are the reporting interval in seconds and bytes 8–9 the number of repeats. The guide example is 60 s and 2 reports. Only after the alarm is dismissed and re-triggered will it be sent again.
3. **Enable local storage before relying on history.** `ff 68 01` turns storage on. Retransmission (`ff 69 01`) only works with storage enabled. The MLD stores up to 1,000 records, less than the 2,800 records of SLD, ZLD and MCS.
4. **Synchronise time and set the time zone.** History frames carry Unix timestamps. ToolBox can set the clock and time zone; LoRaWAN 1.0.3 `DeviceTimeReq` can obtain UTC but not the local time zone. Confirm a sample record against a known clock.
5. **Decide on D2D.** The MLD can send a two-byte command on leak (`03`) or no-leak (`04`). Set a site-unique D2D key shared with the agent device and test the receive window. Leaving the default key is acceptable only for a bench test.
6. **Do not enable channels the model does not have.** There is no temperature threshold setting, no humidity calibration and no `03 67`/`04 68` telemetry on MLD. A configuration template copied from SLD or ZLD should be checked for unsupported commands before it is written.

### Payload and worked decodes

MLD application data uses FPort 85. The payload is a sequence of channel/type/value groups; the relevant MLD keys are battery, leak state and historical data.

| Item                | Channel | Type | Bytes      | Decode                                                             |
| ------------------- | ------- | ---- | ---------- | ------------------------------------------------------------------ |
| Battery level       | `01`    | `75` | 1          | UINT8 percent; example `64` = 100 %                                |
| Water leakage state | `05`    | `00` | 1          | `00` no leak; `01` leaked                                          |
| Low-battery alarm   | `01`    | `75` | 1 in alarm | `01` = 1 %                                                         |
| Historical record   | `20`    | `ce` | 8          | Unix timestamp UINT32; bytes 5–7 fixed `000000`; byte 8 leak state |

**Periodic no-leak frame.** `050000` is channel `05`, type `00`, value `00` = **no leak**.

**Leak alarm frame.** `050001` is the short **leaked** event. It contains no temperature, humidity or timestamp.

**Battery frame.** `017564` is battery `0x64` = 100 %. The device reports battery on join and about every six hours. `017501` is the low-battery alarm at 1 %.

**Historical record.** `20ce0d755b6300000000` decodes as:

* `20 ce`: history channel/type
* `0d 75 5b 63` → little-endian `0x635b750d` = **1666938125 s** (28 October 2022 06:22:05 UTC)
* bytes 5–7 `00 00 00`: no T/RH values on MLD
* byte 8 `00`: **no leak** at that sample

A leak-state history record would end in `01`; for example, the same timestamp and placeholders with `01` means the membrane was wet at that stored sample. Do not decode the middle `000000` as 0.0 °C or 0 %RH. Those are absent channels, not measurements.

### Downlink command reference

Every MLD command uses FPort 85 and little-endian values.

| Function                | Command / field                    | Notes                                                                                               |
| ----------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------- |
| Reboot                  | `ff10ff`                           | Use during a maintenance window; unsent data may be lost                                            |
| Collect interval        | `ff02b004`                         | UINT16 seconds; `b004` = 1200 s                                                                     |
| Report interval         | `ff03b004`                         | UINT16 seconds; set explicitly rather than trusting the default                                     |
| Data storage            | `ff6801`                           | `00` disable, `01` enable                                                                           |
| Data retransmission     | `ff6901`                           | Requires storage                                                                                    |
| Retransmission interval | `ff6a00e803`                       | Byte 1 `00`; 30–1200 s, default 600                                                                 |
| Retrievability interval | `ff6a013c00`                       | Byte 1 `01`; default 60 s                                                                           |
| Alarm setting           | `ff0611000000003c000200`           | Byte 1 `11` enable; 60 s interval; 2 reports                                                        |
| D2D leak                | `ff7901031001`                     | Event `03` leak; mode `01` D2D only; command bytes `10 01` (annotated as value `0110` in the guide) |
| D2D no leak             | `ff790401xxxx`                     | Event `04`; select mode `00/01/03`; two-byte command                                                |
| History at a time       | `fd6b` + 4-byte Unix time          | Returns `fc6b00/01/02` and records                                                                  |
| History in a range      | `fd6c` + start UINT32 + end UINT32 | At most 300 records per range query                                                                 |
| Stop history query      | `fd6dff`                           | Stops the report stream                                                                             |

The **D2D example** deserves byte-order care. The guide prints `ff7901031001`, then says the D2D command is `10 01 => 0110`. The literal bytes are `10 01`; when documenting an agent action, record the exact two bytes as sent and confirm the receiving device's command table. Do not silently reverse them.

The MLD has **no calibration command** in its downlink chapter. There is no temperature or humidity offset to set and no `ff ea` block. Sending a borrowed SLD command that happens to fit the same nine-byte length is not a valid MLD configuration.

### History, retransmission and the 1,000-record envelope

The MLD stores up to **1,000 records**. Each record is the eight-byte `20 ce` layout with the three middle bytes fixed to zero. At a 1080-minute (18-hour) report interval, 1,000 records covers more than two years; at 10 minutes it covers only about seven days. A leak event, repeated alarm, D2D transmission or network outage can add activity, so do not use the maximum interval as a reason to assume unlimited history.

Data retransmission is designed for a network outage: the device records a lost-data time point and, after reconnection, sends stored records. The report format includes timestamps and differs from the periodic `05 00` frame. If the device is rebooted during retransmission, it may restart the replay; if the network drops again, the guide notes that it only sends the latest disconnected data. The retransmission interval defaults to 600 s and is adjustable from 30 to 1200 s.

Retrievability lets the server query stored data directly. `fd 6b` requests the record nearest a time point, within one reporting interval; `fd 6c` requests a range. The reply `fc 6b/6c` uses `00` success, `01` invalid time/range, `02` no data. A range can return at most 300 records. Synchronise time before enabling storage, and keep the time zone separate from UTC.

### Battery, installation scenarios and deployment

The datasheet gives **around 10 years at SF7**, **5.3 years at SF10 EU868**, and **3.9 years at SF10 US915** with one hour of leakage per day at 25 °C. The user guide repeats the 10-year claim and warns that laboratory figures are a guide only. A site with a 10-minute report interval, frequent alarm repeats, D2D commands or poor RF will consume more energy. If the membrane is used in a cold room, check the cell temperature rating and the effect of cold on usable capacity.

Three deployment patterns fit the MLD well:

* **Under an appliance or cabinet.** Place the film on a clean, flat tray or floor under a washing machine, water heater, refrigerator, pump or water purifier. The film covers the puddle area; fix the transceiver above the splash zone on an adjacent wall. Keep the connector outside the puddle.
* **Equipment-room perimeter.** Lay strips or sheets along the edge of a raised floor, around a sump or under a rack where water would collect. The MLD detects the area covered by the printed film, not every point in the room. Multiple sheets can cover a larger area if each is assigned to its own device and labelled.
* **Bench or drip tray.** Use a whole or cut membrane in a shallow tray under a laboratory or workshop apparatus. Avoid solvents and sharp tools. Clean and dry the sheet after each test and record whether the black lines remain continuous.

Do not install MLD on a roof, inside a pressurised pipe, under a heavy rolling load or where the membrane will sit in standing water for weeks. Do not use it as the only safeguard for a high-value server room; combine it with a water leak detection system, a floor drain, an isolation valve and periodic maintenance. A printed film can be punctured by debris, and a wet sock or dust mat can hold enough water to trigger an alarm without a pipe failure.

Acceptance should include: a dry baseline; a controlled wet-cloth test that produces `05 00 01`; a dry-out return to `05 00 00`; a battery report; one alarm repeat cycle; one history query; and a D2D test if used. Photograph the membrane orientation, cut line, connector seating and transceiver height. Record the report interval, alarm interval, alarm count, storage state and time source.

### Troubleshooting

| Symptom                                       | Likely cause                                                                                                              | Check and fix                                                                                                                           |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Always reports no leak when wet               | Black lines not facing water, protective film still on, membrane creased, connector tab not seated, non-conductive liquid | Flip/remount detection side, remove liner, flatten film, reseat tab until black lines touch both contacts, use a conductive test liquid |
| Always reports leaked after drying            | Wet connector, trapped water in a fold, contaminated film, condensation bridge                                            | Dry connector and film with a soft cloth, lift film from the surface, inspect for a bridge between tracks, clean gently                 |
| No alarm packet but periodic leak state is 01 | Alarm reporting disabled or alarm times set to zero                                                                       | Enable Alarm Setting with `ff 06 11…` and set interval/repeats                                                                          |
| No history records                            | Storage disabled, time not set, or report interval not reached                                                            | Enable `ff 68 01`, sync time, wait for a report, query with `fd 6b`                                                                     |
| Decoder reports 0 °C / 0 %RH                  | A generic EM300 decoder treated the fixed `000000` bytes as T/RH                                                          | Use the MLD decoder; those bytes are placeholders, not measurements                                                                     |
| Membrane torn after cutting                   | Cut across a conductor or tab, rough blade, fold along a track                                                            | Stop cutting across black lines; use a new sheet and follow the safe cutting direction                                                  |
| Leak alarm repeats endlessly                  | Film remains wet, connector is wet, or D2D/LoRa uplink mode keeps firing                                                  | Dry the film, keep connector above water, reduce alarm times, confirm dismiss/no-leak event                                             |
| Battery drains quickly                        | Short report interval, repeated alarms, many D2D transmissions, poor RF/rejoin                                            | Increase interval, reduce alarm repeats, improve gateway path, check SF and rejoin logs                                                 |
| Signal weak                                   | Transceiver inside a metal cabinet, membrane lead pulling connector, wrong band                                           | Move transceiver outside metal, strain-relieve lead, verify region and channel plan                                                     |

### Frequently asked questions

**What triggers the MLD?** Conductive liquid bridging the black printed sensing paths over a soaking length greater than **1.5 cm**. A few drops on a single track may not be enough.

**Can the membrane be cut?** Yes, in the direction shown in the user guide, provided the black lines and at least one tab remain continuous. One sheet has two tabs and can be split into two pieces for two devices when cut correctly.

**Can one membrane serve two MLD devices?** Yes, according to the user guide, if it is cut along the safe line so each tab retains a complete printed path. Test each half before installation.

**Does the MLD measure temperature or humidity?** No. Its uplink table contains battery, leak state and history only. The `000000` middle bytes in a history record are padding.

**How many records does it store?** **1,000**. A range query returns at most 300 records at a time.

**What happens after the leak is cleaned?** Dry the detection side with a soft cloth, let the membrane and connector dry, and confirm the state returns to `No leak`. The membrane can be reused if the printed tracks are undamaged.

**Can the MLD control a valve or pump directly?** Not directly. It can send a two-byte Milesight D2D command to a compatible Milesight D2D agent, or the network application can act on the LoRaWAN alarm.

**Is the membrane IP67?** The transceiver is IP67. The flexible printed membrane is a sensing film and should not be treated as a permanently immersible IP67 probe. Protect the connector from standing water.

### Downloads and official references

1. Milesight **EM300-MLD Datasheet** — membrane dimensions, trigger condition, battery table, approvals and physical data.
2. Milesight **EM300-MLD User Guide V1.0 (31 Oct 2023)** — membrane preparation, cutting, quick leak test, NFC settings, uplink examples, downlink commands and history query.
3. Milesight product page: `milesight.com/iot/product/lorawan-sensor/em300-mld` — current product imagery and document links.
4. Milesight decoder repository: `github.com/Milesight-IoT/SensorDecoders` — reference decoders; compare with the MLD-only examples here.
5. Milesight Download Center: `milesight.com/iot/resources/download-center/` — latest datasheets, user guides, firmware and release notes.
6. OpenELAB retailer workbook — IoT-Shop price snapshot, not a technical specification.

### References, conflicts and gaps

1. **No T/RH channels.** The MLD datasheet and uplink table do not include temperature or humidity, although other EM300 leak models do. The history placeholder `000000` must not be decoded as sensor values.
2. **Report interval default.** The MLD user guide lists 1,080 minutes in the general setting; the shared EM300-series guide mentions 10 minutes for the family. Verify the installed value and set `ff 03` explicitly.
3. **Trigger wording.** The datasheet calls the trigger medium a “printed leakage-detecting film” and specifies soaking length >1.5 cm; it does not define a liquid depth in millimetres. Installation must ensure water can actually bridge two printed paths.
4. **Membrane cutting.** One sheet can yield two device connections only if cut in the permitted direction. The manual warns that cutting through a black line disconnects the sensing path.
5. **No chemical matrix.** Milesight lists water, weak acid and weak base as conductive liquids but does not provide a compatibility table for solvents, oils or strong chemicals. Confirm the liquid before deploying.
6. **No hardware test.** All values here are documentary; perform the one-minute wet/dry test on the actual unit and membrane before handover.

### LoRaWAN network-server settings that matter

EM300-MLD belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-MLD user guide and datasheet; they are not assumptions from another manufacturer's device.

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

For EM300-MLD the important channels are battery `01 75`, leakage state `05 00`, and the eight-byte history `20 ce`, whose middle bytes are fixed to `000000` and whose final byte is the leak state. There are no `03 67` or `04 68` channels in the MLD uplink table. The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

EM300-MLD is the only model in this batch with **no temperature or humidity uplinks**. Its table lists battery `01 75`, leakage state `05 00` and history `20 ce` with zero/placeholder bytes in positions 5–7. A generic EM300 leak decoder that insists on T/RH will reject valid MLD frames or invent values from the padding.

### Commissioning the EM300-MLD without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-MLD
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

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-SLD spot leak](milesight-em300-sld-water-leak-sensor.md) · [EM300-ZLD zone leak](milesight-em300-zld-zone-leakage-detection-sensor.md) · [EM300-DI pulse counter](milesight-em300-di-lorawan-pulse-counter.md) · [EM300-MCS contact sensor](milesight-em300-mcs-door-window-contact-sensor.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
