---
description: >-
  Milesight EM300-MCS LoRaWAN door and window contact sensor guide: 20–30 mm
  magnet detection, two-part installation, temperature and humidity,
  2,800-record history, open/close alarms, payload examples,
keywords:
  - Milesight EM300-MCS
  - EM300-MCS datasheet
  - EM300-MCS user guide
  - EM300-MCS payload
  - LoRaWAN door sensor
  - LoRaWAN window sensor
  - magnetic contact sensor
  - door open close alarm
  - EM300-MCS downlink commands
  - EM300-MCS battery life
  - EM300-MCS installation
  - EM300-MCS history data
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - Milesight D2D
  - building monitoring sensor
---

# Milesight EM300-MCS LoRaWAN Contact Sensor: Magnet Installation, Payload, Downlinks and Battery Life

{% hint style="info" %}
**The Milesight EM300-MCS is a Class A LoRaWAN magnetic contact sensor with temperature and humidity sensing, a two-part zinc-alloy magnet assembly and an IP67 transceiver. The magnet parts must align within a 20–30 mm detection gap, the sensor stores 2,800 history records, and open/close events can be sent as immediate alarms, periodic state, D2D commands or queried history. The datasheet’s “1.5 m cable length” line conflicts with the user guide and packing list, which show a cable-less two-part magnet; verify the exact hardware revision before designing a concealed installation.**
{% endhint %}

### What the EM300-MCS is — and what it is not

The **Milesight EM300-MCS** answers whether a door, window, cabinet, hatch or other movable object is **open or closed**. It consists of an IP67 transceiver and a small two-part magnet assembly. One part is fixed to the moving leaf and the other to the frame; the transceiver reports the magnetic state as `00 = close` or `01 = open`. The transceiver also contains temperature and humidity sensors, a 4000 mAh ER18505 Li-SOCl₂ battery, NFC configuration, data storage, retransmission, retrievability and Milesight D2D.

This is a **state and event sensor**, not a door-position transmitter with a continuous distance output. It does not measure how far a door is open, which side of a double door moved, or whether the magnet is exactly centred within the gap. The 20–30 mm detection figure is the usable separation between matched parts in the documented orientation. A frame that is steel, a magnet placed beside iron hardware, or a moving assembly that swings through a different plane can change the magnetic circuit and produce false “closed” or false “open” indications.

The environmental channels make the device useful in plant rooms, cabinets, cold rooms and unheated stores where a contact event and a local temperature/humidity reading belong to the same asset. They do **not** turn the MCS into a calibrated room air sensor. The housing is mounted for magnetic alignment and radio coverage; temperature accuracy is stated for the sensor, not for an arbitrary enclosure or a door exposed to direct sunlight.

**What it is not.**

* **Not a security panel replacement.** It sends LoRaWAN or D2D events; it does not provide a certified intrusion loop, supervised wiring, siren drive or tamper loop.
* **Not a gate/door status sensor for long travel.** The two parts must stay aligned in the closed position. A roller shutter, sliding gate or swinging door whose magnet travels far from the receiver needs a different mounting arrangement or a roller-shutter sensor.
* **Not a cable-drawn probe.** The packing list shows two magnet parts, tape and screws. The datasheet’s “Cable Length 1.5 m” line appears copied from the probe models; the user guide’s magnet chapter describes two wireless-looking parts fixed separately with 3M tape or screws and no cable.
* **Not a raw magnet detector on ferrous metal.** Screws, steel door frames, reinforcing mesh and nearby motors distort the field. Use non-ferrous spacers and verify the state at both ends of travel.
* **Not a replacement for a temperature logger.** It reports temperature and humidity, but a threshold alarm is one comparison and the reported interval is chosen for contact monitoring.
* **Not an alarm with guaranteed uplink latency.** The radio is Class A. An open event normally triggers an uplink, but a command sent from the server waits for a receive window, and a poor RF path can delay any frame.

### Order codes, box contents and accessories

| Item                     | Documented detail                                                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                    | Milesight EM300-MCS magnet switch sensor with embedded temperature and humidity                                                                  |
| Retailer SKU             | `MIL-EM300-MCS`; workbook price **€74.85 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                                       |
| Frequency variants       | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; verify the label rather than assuming the EU price row is EU868           |
| Packing list             | 1 × EM300-MCS device; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card; 2 × 3M double-sided tapes; 4 × mounting screws |
| Magnet assembly          | Two magnet parts; zinc alloy, silver grey; each listed as **31 × 14 × 7.5 mm**                                                                   |
| Transceiver              | 105.6 × 85.3 × 27 mm; ABS + PC flame-retardant housing, white; IP67                                                                              |
| Installation hardware    | Transceiver: wall screws, 3M tape or cable ties. Magnet: wall screws or 3M tape                                                                  |
| Configuration            | NFC via Milesight ToolBox; FPort 85 downlinks from the network server                                                                            |
| Optional battery version | 8000 mAh version listed; the standard retailer row does not state which capacity is fitted                                                       |

The workbook row is a purchasing snapshot rather than a complete accessory bill of materials. Confirm the band, battery capacity, mounting surface and whether the installer needs extra non-ferrous spacers, security screws, cable ties or replacement 3M tape. The two magnet parts must come from the same matched assembly; do not mix a magnet from another kit and assume the 20–30 mm figure still applies.

### Specifications

| Parameter              | EM300-MCS figure                                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Wireless technology    | LoRaWAN 1.0.2 / 1.0.3 and Milesight D2D; internal antenna                                                                                   |
| LoRaWAN class          | Class A, OTAA or ABP; confirmed mode can retry once if no ACK                                                                               |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                                              |
| Tx power               | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                                                     |
| Receiver sensitivity   | −137 dBm at 300 bps                                                                                                                         |
| Magnet detection       | 20–30 mm between the matched parts in the documented orientation                                                                            |
| Magnet dimensions      | 31 × 14 × 7.5 mm; zinc alloy, silver grey                                                                                                   |
| Temperature            | −30…+70 °C; ±0.3 °C from 0…+70 °C, ±0.6 °C from −30…0 °C; 0.1 °C resolution                                                                 |
| Humidity               | 0–100 % RH; ±3 % RH from 10–90 %, ±5 % RH outside that span; 0.5 % RH resolution                                                            |
| Local storage          | **2,800 history entries**; data retransmission and retrievability supported                                                                 |
| Alarms                 | Temperature threshold; magnet open/dismiss when enabled; low battery                                                                        |
| D2D                    | Controller; default D2D key is the legacy Milesight ASCII key; event-driven two-byte command                                                |
| Power                  | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh option listed                                                                                       |
| Datasheet battery life | **>10 years at SF7**; **4.5 years at SF10 EU868**; **3.2 years at SF10 US915**, based on a 10-minute interval plus 48 triggers/day at 25 °C |
| Operating environment  | −30…+70 °C; 0–100 % RH non-condensing                                                                                                       |
| Enclosure              | IP67; ABS + PC flame-retardant housing, white                                                                                               |
| Dimensions / weight    | Transceiver 105.6 × 85.3 × 27 mm; not stated in the datasheet as a complete kit weight                                                      |
| Approvals              | CE, FCC, ISED, RCM, Telec, ICASA; RoHS                                                                                                      |

The battery table assumes 48 magnet events per day. A loading-dock door that cycles hundreds of times per shift will not see ten years, even at SF7. Use the report interval, spreading factor and real event count in the battery calculation; a conservative design should also account for alarm reporting times, retransmission, LinkCheck/rejoin traffic and cold temperature.

![Milesight EM300-MCS transceiver and two-part magnetic contact assembly](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-front-small.png)

_The EM300-MCS package uses a wall-mounted transceiver and two aligned magnet parts. The transceiver contains the radio, environmental sensors and battery; the magnet assembly only changes the magnetic state. Image: Milesight._

![EM300-MCS open detection and magnet alignment](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-open-detection.jpg)

_Opening the leaf separates the two magnet parts and changes the `06 00` status from close to open. The two parts must stay aligned in the closed position and within the documented 20–30 mm detection distance. Image: Milesight._

![EM300-MCS integrated temperature and humidity sensors](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-built-in-sensors.jpg)

_The same enclosure reports temperature on `03 67` and relative humidity on `04 68`. These channels are useful for cabinet or plant-room context, but the mounting point is selected for magnet alignment and radio coverage. Image: Milesight._

![EM300-MCS stored history and retransmission](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-historical-data.jpg)

_When data storage is enabled, each 8-byte `20 ce` record carries a Unix timestamp, temperature, humidity and the contact state. History can be requested with `fd 6b` or `fd 6c`, subject to the 2,800-record buffer. Image: Milesight._

![EM300-MCS long-life battery claim and environmental ratings](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-10-years-battery-life.jpg)

_Milesight’s illustrative long-life claim is tied to a low event rate and good spreading factor. The user guide also uses “more than five years” wording, so the datasheet table is the more specific planning source. Image: Milesight._

![EM300-MCS NFC configuration with Milesight ToolBox](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-mcs/magnetic-contact-switch-nfc-configuration-a.png)

_NFC is used to set identity, radio parameters, reporting, alarm behaviour and calibration. After writing, read the device back and confirm the displayed values before closing the enclosure. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The OpenELAB workbook lists **`MIL-EM300-MCS` at €74.85 including VAT** on an IoT-Shop row. The match is marked as URL-derived, so the buyer should confirm the live listing, frequency band, battery option and exact kit contents. Milesight’s product page and the EM300-MCS user guide are the technical references; the retailer title may not mention the embedded T/RH channels, 2,800-record history or D2D support.

The packing list is specific about small parts: two wall kits, two screw caps, two pieces of 3M tape and four screws. If the magnet is mounted on a steel door, a non-ferrous spacer may be needed, but that spacer is not in the box. For a rented building where screw holes are not allowed, tape may be the only permitted fixing; clean the surface, allow the adhesive to cure and check that seasonal temperature change does not lift the magnet.

### Magnet placement, detection distance and installation reality

The magnet system has **two separate parts**. One is fixed to the moving leaf and one to the frame. The user guide says to align both parts, keep the holes facing outward and fasten them with 3M tape or screws. The working gap is **20–30 mm**. Test the installed “closed” and “open” positions before final tightening: a closed state must not flicker when the door is bumped, and an open state must appear as soon as the leaf leaves the frame.

**Choose the mounting location for the magnetic circuit first.** Steel doors, steel frames, hinges, gas struts, electromagnetic locks and nearby motors can bend or concentrate the field. Mount the parts on non-ferrous material or use a spacer so the magnet does not sit directly on iron. Do not place the two parts diagonally, rotate one by 90 degrees relative to the other without testing, or let the moving part pass within range of the transceiver in the open position. The “closed” zone should be stable, not a narrow spot that is reached only at the end of travel.

The transceiver is larger than the magnet and does not have to be on the door itself. It can be fixed to the adjacent wall or frame using wall screws, 3M tape or cable ties through its mounting holes. Keep it away from large metal surfaces and from the inside of a metal cabinet if an external antenna is not available: an internal antenna surrounded by metal will lose range. The cable tie should pass through the intended mounting holes, not around the lid gasket, and the lid must close evenly to preserve IP67.

**Resolve the cable-length conflict before writing the method statement.** The datasheet table contains a “Cable Length 1.5 m” row under Door Magnet, and the user guide’s approximate dimension drawing may show a lead or line depending on the revision. However, the same user guide’s installation steps describe two magnet parts fixed with 3M tape or screws and never describe threading or terminating a cable; the packing list also contains no probe or cable. The MCS is a magnetic contact, not a wired reed switch. If a supplied unit actually has a lead, photograph the label and connector and ask Milesight which revision it is; do not cut a cable based on a copy-pasted datasheet row.

**Commission the contact mechanically.** Open and close the leaf slowly while watching the ToolBox status; check the centre of the closed position, the first few millimetres of opening and the fully open position. Then close it firmly, tap the frame, and confirm the state does not toggle. If the door has a seal that compresses, measure the gap with the seal seated. On sliding windows, check both locked and vent positions. Record the magnet orientation, gap, spacer material and the state observed in ToolBox.

### Configuration decisions before you join

1. **Set the report interval first.** The user guide’s general setting lists a default of **10 minutes** and a range of **1–1080 minutes**. A ten-minute periodic frame gives useful T/RH context but costs more battery than a one-hour report; choose the interval from the monitoring requirement, not from the factory default.
2. **Decide whether periodic state or event alarm drives the workflow.** A `06 00` channel in a periodic report is the current state. The short `06 00 01` frame is an alarm event and is controlled by Alarm Setting. If alarms are disabled, an open door will still appear at the next periodic report but will not generate the immediate alarm packet.
3. **Set alarm reporting interval and count.** Alarm Setting uses `ff 06` with byte 1 = `11` to enable, bytes 2–5 = zero, bytes 6–7 = interval in seconds, bytes 8–9 = number of repeats. The guide example is 60 s and 2 repeats. More repeats improve delivery probability but increase airtime and battery drain.
4. **Enable data storage before relying on history.** Storage is a separate switch (`ff 68 01`). Retransmission (`ff 69 01`) only works when storage is enabled. ToolBox can export at most the last 14 days, while the device itself holds up to 2,800 records.
5. **Synchronise time.** History and retransmission carry Unix timestamps. Use ToolBox to synchronise time and time zone during commissioning, or use LoRaWAN 1.0.3 `DeviceTimeReq` on a server that supports it. The network gives UTC; the time zone is configured separately.
6. **Select the magnet event mode for D2D.** The MCS can send a two-byte D2D command on open (`03`) or close (`04`) as well as on temperature-threshold trigger/release. Configure a site-unique D2D key and match it on the agent device; do not leave the public default key in a production building.
7. **Test the temperature threshold only if it has a purpose.** The temperature threshold service and the contact alarm service both use channel/type `ff 06`. The first byte range distinguishes them: `08`–`0c` selects temperature mode, while `10`–`11` selects alarm enable/disable. A server that assumes one meaning will misconfigure the other.

### Payload and worked decodes

All application data uses FPort 85. The payload is a walkable sequence of channel byte, type byte and value; a single uplink can contain only some channels.

| Measurement / event         | Channel | Type | Bytes                      | Decode                                                                          |
| --------------------------- | ------- | ---- | -------------------------- | ------------------------------------------------------------------------------- |
| Battery level               | `01`    | `75` | 1                          | UINT8 percent; guide example `64` = 100 %                                       |
| Temperature                 | `03`    | `67` | 2                          | INT16 / 10 °C, little-endian                                                    |
| Humidity                    | `04`    | `68` | 1                          | UINT8 / 2 %RH                                                                   |
| Magnet state                | `06`    | `00` | 1                          | `00` close; `01` open                                                           |
| Magnet alarm/dismiss        | `06`    | `00` | 1 in the short alarm frame | `01` open; when alarm mode allows a dismiss, the same event framing applies     |
| Temperature threshold alarm | `03`    | `67` | 2                          | Current temperature when threshold alarm is enabled                             |
| Low-battery alarm           | `01`    | `75` | 1                          | `01` = 1 %                                                                      |
| Historical record           | `20`    | `ce` | 8                          | Unix time UINT32; temperature INT16/10; humidity UINT8/2; `00/01` contact state |

**Periodic sensor frame.** `03671001046871060000` decodes as:

* `03 67 10 01`: raw `0x0110` = 272 → **27.2 °C**
* `04 68 71`: `0x71` = 113 → **56.5 %RH**
* `06 00 00`: magnet **closed**

**Battery frame.** `017564` is battery `0x64` = 100 %. The device reports battery when it joins and approximately every six hours. A low-battery alarm is the one-byte value `01` (`017501`).

**Magnet alarm.** `060001` is the short open alarm: channel `06`, type `00`, value `01`. A periodic `060000` is a normal closed state, not an alarm dismiss packet; keep state and event topics separate in the decoder.

**Temperature threshold alarm.** `03671001` is a temperature alarm frame carrying `27.2 °C`. It does not contain a humidity or magnet byte. The threshold check is configured separately with `ff 06 09/0a/0b/0c`.

**Historical record.** `20ce0d755b6308015700` decodes as:

* timestamp `0d 75 5b 63` → little-endian `0x635b750d` = **1666938125 s**, 28 October 2022 06:22:05 UTC
* temperature `08 01` → `0x0108` = 264 → **26.4 °C**
* humidity `57` → 87 / 2 = **43.5 %RH**
* contact state `00` = **closed**

A history record is a past sample with its own timestamp. It should never overwrite the current state without comparing timestamps, and a replay after an outage is not proof that the door is open now.

### Downlink command reference

Every command below uses FPort 85. Values are little-endian.

| Function                | Command / field                    | Notes                                                                                                                                   |
| ----------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Reboot                  | `ff10ff`                           | Reboot before a maintenance window; unsent state can be lost                                                                            |
| Collect interval        | `ff02b004`                         | UINT16 seconds; `b004` = 1200 s = 20 min                                                                                                |
| Report interval         | `ff03b004`                         | UINT16 seconds; ToolBox range 1–1080 min; the downlink field is in seconds                                                              |
| Data storage            | `ff6801`                           | `00` disable, `01` enable                                                                                                               |
| Data retransmission     | `ff6901`                           | Requires storage enabled                                                                                                                |
| Retransmission interval | `ff6a00e803`                       | Byte 1 `00`; UINT16 seconds, range 30–1200, default 600                                                                                 |
| Retrievability interval | `ff6a013c00`                       | Byte 1 `01`; UINT16 seconds, default 60                                                                                                 |
| Calibration             | table: `ff ea 80 fd ff`            | Enable temperature calibration, −0.3 °C. The guide’s printed example starts `ff ab`, which conflicts with its own `ff ea` table         |
| Temperature threshold   | `ff060c96002c0100000000`           | Mode `0c` = below or over; min 15.0 °C, max 30.0 °C; bytes 6–9 zero                                                                     |
| Alarm setting           | `ff0611000000003c000200`           | Mode `11` enable; 60 s reporting interval; 2 reports. Same `ff 06` channel as temperature threshold                                     |
| D2D event               | `ff7901011001`                     | Event `01` temperature threshold; mode `01` D2D only; command `1001` (the table example annotates `0110` because of byte-order wording) |
| D2D open                | `ff790301xxxx`                     | Event `03`; mode `00/01/03`; two-byte command                                                                                           |
| D2D close               | `ff790401xxxx`                     | Event `04`; mode `00/01/03`; two-byte command                                                                                           |
| History at a time       | `fd6b` + 4-byte Unix time          | Replies `fc6b00/01/02`                                                                                                                  |
| History range           | `fd6c` + start UINT32 + end UINT32 | At most 300 records per range query                                                                                                     |
| Stop history query      | `fd6dff`                           | Stops the report stream                                                                                                                 |

The **`ff 06` dual use** is one of the most error-prone parts of the MCS manual. Temperature threshold and alarm reporting are both listed under the same channel/type. Byte 1 separates the modes: `08` disable threshold, `09` below, `0a` over, `0b` within, `0c` below or over; `10` disable alarm, `11` enable alarm. A robust downlink builder should require the operator to choose the function, not just paste a nine-byte `ff06` string.

The **calibration typo** is also visible: the table defines channel `ff`, type `ea`, yet the printed example begins `ff ab`. The arithmetic in the example describes `80 fd ff`, which is temperature calibration enabled with a −0.3 °C offset. If calibration matters, read the calibration value back after writing and verify the observed temperature shift.

### History, retransmission and the 2,800-record envelope

The MCS can store **2,800 records**. The stored record format is the eight-byte `20 ce` history frame: four bytes of Unix timestamp, two bytes of signed temperature, one byte of humidity and one byte of contact state. When the gateway is unavailable, the sensor can keep collecting samples; when retransmission is enabled and the network recovers, it sends stored records as timestamped frames. The retransmission interval defaults to 600 s and can be set from 30 to 1200 s.

Retrievability is a separate mechanism: the server sends `fd 6b` for one time point or `fd 6c` for a range, and the device answers with a progress/result code and then emits stored records. The guide caps a range query at **300 records**. A 10-minute report interval creates 144 records/day, so 2,800 records covers about 19.4 days if no other events fill the buffer; turning on alarms, retransmission and multiple triggers shortens that. If the buffer wraps, do not assume the oldest records remain.

Time is essential. Synchronise through ToolBox at commissioning. On LoRaWAN 1.0.3, the device can send `DeviceTimeReq` after joining and repeats the request about every five days since the last sync, but the network supplies UTC and not the local time zone. Set the time zone separately. After a battery replacement or a factory reset, check the clock before trusting new history.

### Battery, installation scenarios and deployment

The datasheet table gives **more than 10 years at SF7**, **about 4.5 years at SF10 EU868**, and **about 3.2 years at SF10 US915** for a 10-minute interval plus **48 triggers per day** at 25 °C. The user guide’s feature text says “more than 5 years” for the 4000 mAh cell, so the two sources use different assumptions. For a realistic design, take the worst credible combination of SF, event rate, alarm repeats and temperature, and add margin for retransmission.

Typical deployments include a plant-room door that should close automatically, a medicine or chemical cabinet, a cold-room hatch, a storage container, a facility maintenance room and a rooftop access door. The magnet should be on the moving part and the transceiver on the frame or adjacent wall; do not put the transceiver inside a metal enclosure. If the door is exposed to weather, mount both parts under cover if possible and keep the cable gland/lid clean. IP67 protects the closed housing from dust and water jets, not from permanent immersion or a corroded magnet screw.

Acceptance testing should cover: closed state stable for at least three reports; open state and alarm within the expected time; return-to-close/dismiss if used; temperature and humidity plausible against a reference; one history query with a known timestamp; one network outage and replay; one downlink readback; and a battery-level report. Photograph the final magnet gap and the transceiver mounting, and record the magnet orientation, spacer material, report interval, alarm interval, alarm count and D2D key owner.

### Troubleshooting

| Symptom                                          | Likely cause                                                                                      | Check and fix                                                                                          |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Always reports closed                            | Magnet not on moving part, wrong orientation, missing matched half, gap too small or steel bridge | Check the two parts, replace the non-ferrous spacer, test the gap at closed and partly open positions  |
| Always reports open                              | Gap exceeds 20–30 mm, parts misaligned, field distorted by iron or the magnet fell off            | Re-align with the holes outward, measure the gap, use a tested non-ferrous mount                       |
| State flickers                                   | Door flex, loose magnet, hinge play or nearby motor                                               | Tighten the screws/tape, move the transceiver away from moving steel, move the magnet to a stable zone |
| Open event is delayed until next periodic report | Alarm reporting disabled or event was not configured                                              | Enable Alarm Setting and confirm `06 00 01` appears in the live log                                    |
| No history query response                        | Storage disabled, time unsynchronised or wrong `fd6b`/`fd6c` length                               | Enable `ff 68 01`, sync time, send a valid timestamp and check `fc 6b/6c` reply                        |
| Temperature alarm behaves oddly                  | `ff 06` was sent with the wrong first byte, or the threshold mode is not enabled                  | Separate threshold (`08`–`0c`) from alarm enable (`10`/`11`); read back the setting                    |
| D2D does not trigger                             | Different D2D key, RX2 mismatch or event mode disabled                                            | Match the key and RX2 settings on both devices; enable the chosen event                                |
| RF range poor                                    | Internal antenna inside metal, transceiver against a steel door, wrong band                       | Move the transceiver to a non-metal surface, check gateway channels and regional band                  |
| Battery life shorter than table                  | Frequent openings, SF10, many alarm repeats, repeated rejoin attempts                             | Reduce reports/repeats, improve RF, use ADR and record the actual event rate                           |

### Frequently asked questions

**What is the maximum magnet gap?** The datasheet states **20–30 mm**. A shorter gap is not automatically better on steel; test the complete assembly.

**Does the MCS have a wired reed switch?** The packing list and installation chapter show two magnet parts and no cable. The datasheet’s “1.5 m cable length” line conflicts with that evidence and should be verified with the seller.

**Does it report a percentage open?** No. It reports only open or closed and does not measure travel distance.

**Can it send an alert when the door opens?** Yes, when alarm reporting is enabled. The short event frame is `06 00 01`; configure alarm interval and repeat count with the `ff 06 11…` command.

**What does `20 ce` contain?** An eight-byte history record: Unix timestamp, temperature, humidity and contact state. It is not a second live uplink format.

**Can the MCS control another Milesight device without a gateway?** Yes, it supports D2D as a controller on temperature threshold, open and close events. Both ends must share the same D2D key, RX2 settings and commanded action.

**Does it store data when the gateway is down?** Yes, if data storage is enabled. The device can later retransmit or serve the records through `fd 6b/6c`.

**Can it be used outdoors?** The enclosure is IP67 and rated from −30 to +70 °C, but the magnet and screws should be protected from continuous immersion, salt spray and physical damage. Check the radio path and mounting substrate.

### Downloads and official references

1. Milesight **EM300-MCS Datasheet** — door magnet detection, T/RH, battery table, dimensions and approvals.
2. Milesight **EM300-MCS User Guide V2.3 (26 Dec 2024)** — installation, NFC settings, alarm logic, uplink examples, downlink commands and history queries.
3. Milesight product page: `milesight.com/iot/product/lorawan-sensor/em300-mcs` — product imagery and current revision links.
4. Milesight decoder repository: `github.com/Milesight-IoT/SensorDecoders` — reference decoder implementations; test against the worked examples in this page.
5. Milesight Download Center: `milesight.com/iot/resources/download-center/` — latest PDFs, firmware and release notes.
6. OpenELAB retailer workbook — IoT-Shop price snapshot, not a substitute for the official specification.

### References, conflicts and gaps

1. **Magnet cable length.** The datasheet lists `Cable Length 1.5 m` under the magnet, while the user guide shows two separate magnet parts with tape/screw fixing and no cable, and the packing list contains no cable or probe. Treat the cable line as likely copied from another model and verify the physical kit.
2. **Battery life wording.** The datasheet table gives >10 years at SF7, 4.5 years at SF10 EU and 3.2 years at SF10 US with 48 triggers/day; the user guide feature text says “more than 5 years” for the 4000 mAh battery. Use the table for planning and state the assumptions.
3. **Calibration command typo.** The table defines `ff ea` with `80 fd ff`, but the printed example starts `ff ab`. The `ff ea` table is the coherent reading of the field sequence.
4. **`ff 06` dual meaning.** Temperature threshold and Alarm Setting share the same channel/type. Byte 1 distinguishes the two; a server must not parse every nine-byte `ff06` frame as a threshold.
5. **D2D byte-order wording.** One example prints `0110` while its command bytes are `10 01`; the manual’s own examples elsewhere show the two-byte value in network order. Record the exact bytes read back from ToolBox.
6. **No hardware test.** All statements in this page are documentary and should be confirmed on a bench unit before deployment.

### LoRaWAN network-server settings that matter

EM300-MCS belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-MCS user guide and datasheet; they are not assumptions from another manufacturer's device.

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

For EM300-MCS the important channels are battery `01 75`, temperature `03 67`, humidity `04 68`, magnet state `06 00`, and the eight-byte history record `20 ce`. Channel `ff` carries identity and command diagnostics. The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

The EM300-MCS is a state sensor rather than a pulse meter. Its application channels are battery `01 75`, temperature `03 67`, humidity `04 68`, magnet status `06 00` and the short `06 00 01` alarm frame. A periodic report can be normal while a separate open-event alarm arrives outside the interval; dashboards should preserve both the current state and the event stream.

### Commissioning the EM300-MCS without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-MCS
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

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-CL capacitive level](milesight-em300-cl-lorawan-level-sensor.md) · [EM300-DI pulse counter](milesight-em300-di-lorawan-pulse-counter.md) · [EM300-SLD spot leak](milesight-em300-sld-water-leak-sensor.md) · [EM300-ZLD zone leak](milesight-em300-zld-zone-leakage-detection-sensor.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
