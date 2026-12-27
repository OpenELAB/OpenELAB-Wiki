---
description: >-
  Milesight WS203 motion and temperature/humidity sensor guide: PIR with four
  lens covers, 6 m detection, ±0.2 °C and ±2 % RH, 1,000-record storage, D2D
  controller, LoRaWAN payloads and downlinks, ER185
keywords:
  - Milesight WS203
  - WS203 motion sensor
  - MIL-WS203-868
  - MIL-WS203-915
  - WS203 datasheet
  - WS203 user guide
  - LoRaWAN temperature humidity motion
  - PIR lens cover 38 degree
  - WS203 payload decoder
  - WS203 threshold alarm
  - WS203 D2D controller
  - ER18505 Li-SOCl2
  - 1000 records storage
  - room occupancy sensor
  - WS203 battery life
  - WS203 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS203 Motion and Temperature/Humidity Sensor: PIR Occupancy, Four Lens Covers, LoRaWAN Pay

{% hint style="info" %}
**The Milesight WS203 combines a passive infrared (PIR) motion detector with a temperature and humidity (TH) probe in one 73 × 73 × 26 mm battery-powered LoRaWAN Class A device. Four interchangeable PIR covers shape the detection field from a narrow 38° corridor to a 98° × 88.8° room view, with a documented maximum detection distance of 6 m and a recommended 5 m. It reports occupancy, temperature (typical ±0.2 °C between 0 and 60 °C) and humidity (typical ±2 % RH at 25 °C), stores 1,000 records, and can act as a Milesight D2D controller. One 4000 mAh ER18505 Li-SOCl₂ cell gives a quoted 10.7 years at SF7 (EU868) on a 30-minute interval with 64 triggers per day.**
{% endhint %}

### What the WS203 is — and what it is not

The WS203 is a room-level presence and comfort sensor. A PIR element behind a Fresnel lens watches for the change in infrared energy produced when a warm body crosses its segmented field; a separate digital probe measures air temperature and relative humidity. The link between them is the design idea Milesight sells: motion can trigger an immediate TH reading, so the environmental sample is taken when the room is actually occupied rather than only on a fixed schedule. Occupancy state plus two climate values, reported over LoRaWAN from a single battery, is a compact alternative to fitting a PIR sensor and an environmental sensor as two separate assets.

The datasheet's own words set the frame: a device that detects motion "within an 8-meter range" in the overview, but whose specification table, and every PIR-cover drawing in the guide, cap detection at a **maximum of 6 m**. The 6 m figure is the one to design to; the 8 m sentence is flagged again in the conflict list at the end of this page. Plan for the recommended distances (5 m) shown in the cover table, not the maxima.

| Not this                             | Consequence                                                                                                                                                           |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A people counter or direction sensor | Output is a single bit: Occupied (`01`) or Vacant (`00`). There is no count, no dwell time and no identification.                                                     |
| A radar or mmWave presence sensor    | PIR needs movement across the field. A person sitting perfectly still may drop to Vacant after the vacancy delay; breathing-level detection is not claimed.           |
| A thermostat or HVAC controller      | It measures and reports; it has no relay or valve output. Control is via D2D commands to another Milesight device, or via the network server and a separate actuator. |
| A certified reference thermometer    | Typical accuracy ±0.2 °C (0–60 °C) and ±2 % RH at 25 °C is indoor environmental monitoring grade, not laboratory metrology.                                           |
| An outdoor or wet-area sensor        | IP30, −20 to +60 °C and 0–95 % RH non-condensing. Steam rooms, walk-in freezers and external walls are outside the envelope.                                          |
| A camera                             | No image is captured or transmitted. Motion means only "something warm and moving crossed the field of view".                                                         |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries **two rows** for the WS203 — the same sensor offered in two regional variants at the same price:

| Workbook row | SKU             | Listing                                                 | Price (snapshot) |
| ------------ | --------------- | ------------------------------------------------------- | ---------------- |
| 112          | `MIL-WS203-868` | WS203 868 LoRaWAN Motion Sensor (Humidity, Temperature) | €55.81           |
| 113          | `MIL-WS203-915` | WS203 915 LoRaWAN Motion Sensor (Humidity, Temperature) | €55.81           |

One product page covers both rows because the model, firmware and payload are identical; only the radio band differs. Treat the SKU suffix as the band you must match to the gateway and network server plan. The packing list is fixed by the guide: **1 × WS203 sensor, 4 × PIR covers, 1 × 3M tape, 2 × wall mounting kits, 1 × quick guide, 1 × warranty card**. The four covers are not optional spares — they are the mechanism by which the same hardware serves a corridor, a doorway and a full room, and a missing cover set limits the detection shapes available.

| Item                   | Documented value                                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Motion sensing         | Passive infrared with Fresnel lens; 120° horizontal × 100° vertical bare field; **max 6 m**                            |
| PIR covers             | 4 supplied: 120×50°, 38×50°, 38×100°, 120×100° (max angles); recommended 98×44.4°, 38×44.4°, 38×88.8°, 98×88.8° at 5 m |
| Temperature            | −20 to +60 °C; typ. ±0.3 °C (−20…0 °C), ±0.2 °C (0…60 °C); resolution 0.1 °C                                           |
| Humidity               | 0–100 % RH; typ. ±2 % RH at 25 °C; resolution 0.5 % RH                                                                 |
| Reported values        | PIR status, temperature, humidity, battery level; temperature-threshold alarms; 1,000 local records                    |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna; Milesight D2D controller                                               |
| Frequency bands        | CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4                                    |
| TX power / sensitivity | 16 dBm (868), 20 dBm (915), 19 dBm (470); −137 dBm                                                                     |
| Battery                | 1 × 4000 mAh ER18505 Li-SOCl₂; quoted 10.7 y SF7 EU868, 5.4 y SF10 EU868, 10.8 y SF7 US915, 5.2 y SF10 US915           |
| Enclosure / weight     | 73 × 73 × 26 mm without PIR cover; 89.6 g with battery; PC + ABS, UL94 V0 flame-retardant, white + grey                |
| Protection / climate   | IP30; −20 to +60 °C; 0–95 % RH non-condensing                                                                          |
| Configuration          | NFC with Milesight ToolBox; downlink; default password `123456`                                                        |
| Approvals              | CE, FCC; RoHS                                                                                                          |

### PIR optics and the four covers

The PIR element does not measure temperature; it measures change. A pyroelectric sensor behind a Fresnel lens array sees the room as a set of alternating sensitive and blind segments, and it produces a signal when a warm body moves from a blind segment into a sensitive one. That is why the guide insists motion must cross different shadow areas, and why a person walking directly toward the sensor can be less visible than one walking across it. The cover you clip on is therefore a first-class installation decision, not an accessory: it sets how many of those segments exist, where they point, and how tall and wide the sensitive volume is.

The cover clips over the PIR sensor with its grooves aligned; every groove is adjustable in 30° steps. The guide and datasheet tabulate the coverage for a wall mount at **2 m installation height** — the same condition the guide recommends — as both a maximum and a recommended figure:

| PIR cover (max H × V) | Maximum coverage    | Recommended coverage |
| --------------------- | ------------------- | -------------------- |
| 120° H × 50° V        | 120° H, 50° V, 6 m  | 98° H, 44.4° V, 5 m  |
| 38° H × 50° V         | 38° H, 50° V, 6 m   | 38° H, 44.4° V, 5 m  |
| 38° H × 100° V        | 38° H, 100° V, 6 m  | 38° H, 88.8° V, 5 m  |
| 120° H × 100° V       | 120° H, 100° V, 6 m | 98° H, 88.8° V, 5 m  |

Milesight adds that covers can be tailored as required. Read the two columns as a design envelope: the maximum angle and range describe the outer boundary of the pattern at its widest, while the recommended figures describe the volume in which detection is dependable. A designer who needs reliable presence in a 5 m room picks the cover whose _recommended_ pattern covers the room, and does not rely on the 6 m maximum.

Practical cover selection:

* **Corridor or along a wall** — use the narrow 38° horizontal cover (38×50° or 38×100°) so the field stretches down the walkway instead of into the rooms beside it.
* **Doorway or lobby** — the 120×50° cover gives a wide, shallow curtain that catches people entering while ignoring the ceiling.
* **Open office or meeting room** — the 120×100° cover with a 98° × 88.8° recommended field is the general-purpose room choice.
* **Tall spaces** — the 100° vertical covers project further down; the 50° vertical covers suit standard ceilings and reduce floor-level false triggers.

The guide's installation rules are optical rules. Do not point the device at moving objects such as swaying trees or fans; keep curtains and barriers out of the field; do not expose the device to direct infrared sources including sunlight; and avoid facing a transparent plate such as glass within 5 m, because PIR passes through it and will detect the warm bodies beyond. The recommended mounting position is 2 m up a wall with the **half PIR cover** fitted to keep room light from confusing the sensor.

### Temperature and humidity sensing

The TH side is a conventional digital temperature and humidity sensor with a quoted resolution fine enough (0.1 °C, 0.5 % RH) that the practical accuracy limit is the sensor's typical tolerance and its placement, not the number of decimal places in the payload. The datasheet lists typical accuracy as ±0.3 °C between −20 and 0 °C and ±0.2 °C between 0 and 60 °C, ±2 % RH at 25 °C, with footnoted curves for accuracy against temperature and for humidity accuracy against temperature. Those curves matter in a cold plant room, where RH accuracy degrades; the headline ±2 % figure is a 25 °C number.

The two sensors interact by configuration, not by hardware. "Built-in high-accurate TH sensor along with PIR sensor enabling communicative triggers" means the device can be asked to report temperature and humidity when motion is detected, and the temperature channel can be paired with a threshold alarm whose crossing triggers a D2D command (see the settings and D2D sections). The relative humidity is reported in half-percent steps: the uplink byte `7f` decodes to 127 × 0.5 = 63.5 % RH. Temperature is a signed 16-bit value in tenths of a degree: `d5 00` is 0x00d5 = 213 → 21.3 °C, and `0e 01` is 0x010e = 270 → 27 °C.

The WS203 supports **numerical calibration** of both values. Enter a calibration value in ToolBox and the device adds it to the raw reading before every upload, so the stored and transmitted value already includes the offset. Calibration is a one-off correction for a known sensor bias or for a specific mounting position; it is not a substitute for placing the sensor where air moves and out of direct sun, above a radiator or beside a door that opens to the outside. Record the offset that was applied, because the payload alone cannot tell a later reader that a correction is already baked in.

### Uplink payloads: basic information, periodic, alarm and history

All uplinks are channel/type/value records with little-endian data on application port 85. Decode against the WS203 tables; its serial number is the six-byte `ff 08` form (12 digits), not the eight-byte `ff 16` form used by the WS201, WS302 and WS303.

**Basic information** is sent on every join: `ff0bff ff0101 ff086538b2232131 ff090100 ff0a0101 ff0f00`

| Field            | Bytes                    | Value in the example |
| ---------------- | ------------------------ | -------------------- |
| Power on         | `ff 0b` → `ff`           | Device is on         |
| Protocol version | `ff 01` → `01`           | V1                   |
| Serial number    | `ff 08` → `6538b2232131` | 12-digit SN          |
| Hardware version | `ff 09` → `0100`         | V1.0                 |
| Software version | `ff 0a` → `0101`         | V1.1                 |
| Device type      | `ff 0f` → `00`           | Class A              |

**Periodic report** carries battery, temperature, humidity and PIR status once per reporting interval (30 minutes by default). Example: `017562 0367d500 04687f 050001`

| Channel/type        | Bytes   | Decoded                                   |
| ------------------- | ------- | ----------------------------------------- |
| `01 75` battery     | `62`    | 98 %                                      |
| `03 67` temperature | `d5 00` | 0x00d5 = 213 → 21.3 °C                    |
| `04 68` humidity    | `7f`    | 127 × 0.5 = 63.5 % RH                     |
| `05 00` PIR status  | `01`    | Occupied (`01` = occupied, `00` = vacant) |

**Alarm reports** come in three documented shapes. A temperature-threshold crossing or release is sent on channel `83 67` with three bytes (two-byte temperature, then `00` = alarm release or `01` = alarm), accompanied by the humidity: `83670e0101 04687a` → 0x010e = 270 → 27 °C, alarm `01`, humidity `7a` = 122 × 0.5 = 61 % RH. A **PIR trigger** is sent when the occupancy status changes and is simply the sensor block without the battery: `0367d500 04687f 050001` → 21.3 °C, 63.5 % RH, occupied. A **low-battery alarm** is sent when the battery falls to 1 %: `017501`.

Note the asymmetry: the PIR trigger packet does not carry the battery byte, the periodic packet does, and the temperature alarm carries humidity but not PIR status. A decoder that assumes every packet has the same field set will drop good data. Decode field by field on the channel/type keys present.

**Historical data** is sent as channel `20`, type `ce`, nine bytes when the device retransmits stored records or answers a history enquiry:

| Byte | Meaning                                                                                                                                            |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–4  | Unix timestamp in seconds (little-endian)                                                                                                          |
| 5    | Event: `00` temperature alarm released, `01` temperature alarm triggered, `02` PIR vacant trigger, `03` PIR occupied trigger, `04` periodic report |
| 6    | PIR status: `01` occupied, `00` vacant                                                                                                             |
| 7–8  | Temperature, INT16 × 0.1 °C                                                                                                                        |
| 9    | Humidity, UINT8 × 0.5 % RH                                                                                                                         |

Example: `20ce 4a7c5b63 0401 0e01 7b` → timestamp 0x635b7c4a = 1666939978 s (28 October 2022, 07:19:38 UTC), event `04` periodic report, PIR `01` occupied, temperature 0x010e = 270 → 27 °C, humidity `7b` = 123 × 0.5 = 61.5 % RH. These timestamped records are the format used for retransmission and for the history query answered below.

### Downlink commands: reporting, vacancy delay, storage and thresholds

Downlinks arrive on port 85 in the next receive window after an uplink. The WS203 guide's general and D2D command set is summarised here in its documented byte layout.

| Command                 | Channel/type | Bytes                                          | Notes                                                                          |
| ----------------------- | ------------ | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| Reboot                  | `ff 10`      | 1 (`ff`)                                       | `ff10ff`                                                                       |
| Report interval         | `ff 8e`      | 3: `00` + UINT16 minutes                       | `ff8e001400` = 0x0014 = 20 minutes                                             |
| Time to report vacancy  | `ff 95`      | 2: UINT16 seconds, 60–3600                     | Default 5 min (300 s)                                                          |
| LED indicator           | `ff 2f`      | 1: `00` disable, `01` enable                   | PIR status LED                                                                 |
| Data storage            | `ff 68`      | 1: `00` disable, `01` enable                   | 1,000 records locally                                                          |
| Data retransmission     | `ff 69`      | 1: `00` disable, `01` enable                   | Requires data storage on                                                       |
| Retransmission interval | `ff 6a`      | 3: `00` + UINT16 seconds, 30–1200, default 600 | Byte 1 = `01` sets the data-retrievability interval (default 60 s)             |
| D2D feature             | `ff 84`      | 1: `00`/`01`                                   | Enable controller mode                                                         |
| D2D settings            | `ff 96`      | 8 bytes                                        | Status, enable, LoRa uplink, 2-byte command, control time, control-time enable |
| Threshold alarm         | `ff 06`      | 9 bytes                                        | Bit field + min + max + four zero bytes                                        |

**Reporting interval and vacancy delay work together.** The reporting interval (default 30 min, range 1–1440 min) sets when PIR status, temperature, humidity and battery are reported. When the device detects motion it sends the PIR "Occupied" trigger packet immediately and restarts the reporting interval from that moment. "Time to report vacancy" (default 5 min, range 1–60 min) says how long with no motion before the device sends a "Vacant" trigger packet; that event also restarts the reporting interval. Tune the vacancy delay to the room: a corridor with people passing needs a short delay so the state clears promptly, while a meeting room with seated occupants needs a longer delay so the state does not flap to Vacant during quiet discussion.

**Threshold alarm format.** `ff 06` takes nine bytes. Byte 1 is a bit field: bits 0–2 select the condition — `000` disable, `001` below minimum, `010` above maximum, `011` within the range, `100` below or above — and bits 3–7 are the fixed pattern `11001`. Bytes 2–3 are the minimum value and bytes 4–5 the maximum, both INT16 × 0.1 °C, followed by four zero bytes. The worked example `ff06 cc 9600 2c01 00000000` sets below-or-above: `cc` = `11001100` (bits 0–2 = `100`), minimum 0x0096 = 150 → 15 °C, maximum 0x012c = 300 → 30 °C, so the alarm fires when the temperature leaves the 15–30 °C band. Per the guide, the threshold packet is uploaded once when the threshold is triggered, and only after the alarm is dismissed and re-triggered will it be sent again; do not expect a repeating alarm for a sustained excursion.

**History enquiry.** Three commands retrieve records stored in the device (data storage must be enabled and the clock must be right): `fd 6b` with a four-byte Unix timestamp asks for the record at a time point; `fd 6c` with eight bytes (start, end) asks for a range; `fd 6d ff` stops a query. The device acknowledges on `fc 6b` / `fc 6c` with one status byte — `00` success, `01` time point or range invalid, `02` no data — then streams `20 ce` records at the data-retrievability interval (default 60 s, set by `ff 6a` with byte 1 = `01`). Limits worth remembering: no more than 300 records per range enquiry, and a point enquiry returns the record closest to the requested time within the reporting interval — with a 10-minute interval, asking for 17:00 searches 16:50–17:10 and returns the nearest stored record. Worked example: `fd6c 64735b63 7c885b63` → start 0x635b7364 = 1666937700 s, end 0x635b887c = 1666943100 s; reply `fc6c00` then `20ce 4a7c5b63 0401 0e01 7b`.

### LoRaWAN radio, network settings and Milesight D2D

The WS203 exposes the common Milesight LoRaWAN parameter set in ToolBox: Device EUI, AppEUI (default `24E124C0002A0001`), application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A (fixed), confirmed mode (one resend if no ACK), OTAA or ABP, and, for ABP, the NwkSKey/AppSKey defaults and a DevAddr taken from the 5th to 12th digits of the serial number. The default AppKey is the Device EUI repeated twice for units shipped since Q4 2025 (for example `24e124123456789024e1241234567890`); earlier devices use `5572404C696E6B4C6F52613230313823`, and random AppKeys can be requested from sales.

Beyond the basics the guide documents channel mode (standard or single-channel), supported-frequency selection with channel-index lists for CN470/AU915/US915 (set channels 8–15 for US915/AU915 when using default Milesight gateway settings), ADR, spreading factor and TX power when ADR is off, RX2 data rate and RX2 frequency for downlinks and D2D. Rejoin mode is OTAA-only: at reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval, and above 35 minutes every reporting interval; if there is no response it rejoins. The number of packets actually sent is the configured count plus one. Only OTAA supports rejoin.

**Milesight D2D.** With D2D enabled the WS203 acts as a controller that sends a two-byte command straight to Milesight D2D agent devices without a gateway. Step one is to set the RX2 data rate and RX2 frequency so controller and agent match — the guide suggests changing the defaults where many LoRaWAN devices are nearby. Step two is to enable D2D and set a unique key identical to the agent's (default `5572404C696E6B4C6F52613230313823`). Step three is to choose which WS203 status sends a command and enter the two-byte hex command the agent expects. The status selector in the `ff 96` downlink is the definitive list: `00` all threshold conditions, `01` occupancy and temperature threshold triggered, `02` occupied, `03` vacant, `04` temperature threshold triggered, `05` temperature threshold lifted.

The worked downlink `ff96 01 01 01 04e0 0500 01` sets: status `01` (occupancy and temperature threshold), enabled (`01`), LoRa uplink enabled (`01`), control command bytes `04 e0` (the guide reads this little-endian as command `e0 04`), control time 0x0005 = 5 minutes, and control time enabled (`01`). Two notes from the guide: the threshold alarm must be enabled for temperature-threshold D2D to fire; and if LoRa Uplink is enabled a LoRaWAN uplink carrying the corresponding alarm status follows the D2D packet, whereas without it the alarm never reaches the gateway. Milesight also notes that the control-time behaviour is still being developed on agent devices, so test it with the actual agent before relying on it.

### Power, battery life and environmental limits

Power comes from one **ER18505 Li-SOCl₂** cell, 4000 mAh. The guide is explicit: no alkaline batteries. The battery life table is quoted for a 30-minute reporting interval, 64 triggers per day, LED disabled and 25 °C: **10.7 years at SF7 EU868, 5.4 years at SF10 EU868, 10.8 years at SF7 US915 and 5.2 years at SF10 US915**. The jump between SF7 and SF10 — roughly half the life — is the single biggest lever an installer controls after the reporting interval, which is why ADR should be left on for fixed units and the spreading factor the server actually assigns should be checked.

The 64-triggers-per-day assumption is generous for a seldom-used room and optimistic for a busy corridor with a one-minute vacancy delay, where every pass produces an occupied packet and a later vacant packet. Each trigger is a full uplink, so a busy circulation route is the scenario most likely to beat the quoted numbers. The LED is also a visible current draw and the guide's own battery figures assume it is off.

Mechanically the WS203 is 73 × 73 × 26 mm without the PIR cover and 89.6 g with the battery, in white and grey PC + ABS rated UL94 V0 flame-retardant. It is IP30: protected against solid objects above 2.5 mm and no water ingress rating at all, so it belongs on dry indoor walls, not in plant rooms with condensation, not in kitchens, and not where it can be washed. Operating range is −20 to +60 °C and 0 to 95 % RH non-condensing; storage and transport should also respect the cell's limits. A CR-type lithium coin cell is far less temperature-tolerant than this ER cell, which is one reason the WS203 ships with an industrial ER18505.

### Settings, calibration and time synchronisation

The ToolBox general page for the WS203 covers temperature unit (the display unit on the status page), reporting interval, time to report vacancy, LED, data storage, data retransmission and the device password. Two settings deserve special care because their defaults surprise people.

**Data storage and retransmission.** With data storage on, the device writes each periodic report to its 1,000-record local memory, which can be exported from ToolBox as a CSV **for the last 14 days at most**. Storage continues even when the network is deactivated, but the stored timestamps are only meaningful if the device clock has been synchronised. Retransmission builds on storage: when rejoin mode reports the network deactivated, the device records the lost time point and re-sends the missing data after it reconnects, stamped as `20 ce` records rather than plain periodic frames. The guide's small print is worth reading before enabling it: retransmission only works with storage on; a reboot mid-retransmission restarts the whole backlog; a second disconnection discards all but the latest gap; the retransmission interval defaults to 600 s and is changed by downlink; and retransmission increases uplink frequency and shortens battery life.

**Time synchronisation.** Two routes exist. In ToolBox, after reading the device, sync the clock and time zone from the phone. Through the network, set the device to LoRaWAN 1.0.3 and use a network server that supports the device time request (Milesight's gateway-embedded network server is the documented example): after joining, the device sends a DeviceTimeReq MAC command, receives the time, and repeats the request every 5 days. The network route delivers time but not time zone — the time zone must still be set from ToolBox or a downlink. Without an accurate clock, the stored records and their timestamps, the retransmission stamps and the history enquiry window will all be wrong even though the sensor itself is working.

**Calibration** is a numerical offset for temperature and humidity as described above. **Threshold settings** enable the temperature (and humidity) threshold that drives both the `83 67` alarm packet and the D2D threshold triggers; without an enabled threshold, the corresponding D2D status has nothing to fire on.

### Commissioning with NFC ToolBox

The WS203 has no external button; the power/reset button is internal, reached by taking off the front cover. Insert a fresh ER18505 with the polarity shown, then press and hold the power button for more than 3 seconds. The LED sequence is short and specific: power on is off → green on; power off is on → off; a quick press shows the state (green on = on, light off = off); a factory reset is a hold of more than 10 seconds until the LED blinks quickly green. PIR status is signalled separately — vacant → occupied gives two red blinks, occupied → vacant gives two green blinks.

Configuration is over NFC with the Milesight ToolBox app. Hold the phone's NFC area to the sensor, read, edit, write, then read again to confirm. The default password is `123456` and should be changed at first configuration. For the network, pick OTAA or ABP (OTAA is required for Milesight IoT Cloud), pick the supported frequency that matches the gateway, set channels 8–15 for US915/AU915 on default Milesight gateways, write the settings, and confirm the device joins. The datasheet also notes NFC card-emulation support; the guide's configuration route is the NFC read/write workflow in ToolBox. Templates can be saved and written to other units of the same model and band, exported as JSON and deleted when obsolete; firmware is upgraded through ToolBox (Android only for the upgrade function), during which the device must not be touched.

### Deployment, installation and site layout

The guide's installation preparation is short but every line corresponds to a real failure mode:

1. **Choose the direction first.** Adjust the mounting orientation, and the groove angle of the chosen cover (30° steps), to the detection area you need.
2. **Remove movement from the field.** Waving trees, fans and curtains inside the field produce phantom occupancy; keep them out or narrow the cover.
3. **Keep the field clear.** Curtains or barriers block the lens.
4. **Avoid infrared sources.** Direct sunlight and strong light interfere with PIR detection.
5. **Mount at 2 m on the wall with the half cover.** This is the recommended position, and the half cover is what keeps room light out.
6. **Do not face glass within 5 m.** PIR detects through glass, so the sensor would be watching the space beyond.

That last point is the one most often missed in meeting rooms with glass partitions: a WS203 facing the glazing will report the corridor or the adjoining office. Rotate the unit 90° or move it along the wall rather than lowering the sensitivity (there is no sensitivity setting in the guide).

Two fixing methods are supported. **3M tape:** fix to a dry, smooth, sturdy, grease-free surface; do not use on rough, damp, crumbling, greasy or wallpapered walls; wipe the wall first; press firmly and allow 24 hours for the adhesive to reach full strength. The guide warns that the supplied tape is very sticky — to remove the device later, prise it off with a screwdriver, and if easy future removal is wanted, cut the tape into several pieces and stick the device only by one piece. **Wall mounting kits:** remove the front cover, fix the wall plugs to a flat surface at the mounting holes, screw the device to the plugs, and refit the front cover; make sure the wall is strong enough and that no electrical wiring or water pipes run where you drill.

Access to the battery is from the back cover. For a tall-ceilinged room, remember that the cover table is quoted for a 2 m mounting height; raising the sensor changes the floor footprint of the pattern.

### Maintenance and battery replacement

Replace the battery when the reported level gets low (the device sends `017501` at 1 %) or when the platform shows a sustained downward trend that cannot be explained by a shorter interval. Remove the battery cover on the back, insert the cell in the correct direction, and press and hold the power button for 3 seconds after insertion to turn the device on. Three cautions from the guide: only ER18505 Li-SOCl₂, never alkaline; never reverse the cell; use the newest cells available, because a part-used cell shortens life and distorts the battery percentage; and remove the battery if the device is to be stored unused for an extended period.

As part of the same visit, wipe the PIR window and the cover grooves with a dry lint-free cloth (dust in the grooves narrows the field), confirm the cover is seated and unclipped, check the 3M tape or screws are still holding, and confirm the device rejoins and its next periodic report arrives with a sensible temperature and humidity. Record the replacement date and the battery batch.

### Frequently asked questions

**Why does the data sheet say 8 m when the table says 6 m?** The overview paragraph on the datasheet, repeated in the user guide, speaks of an 8-metre range; the specification table, the PIR area drawings and all four cover rows give a maximum of 6 m and a recommended 5 m. Design to 6 m and treat 8 m as marketing copy. The conflict is recorded at the end of this page.

**Is it a people counter?** No. The payload carries one bit of occupancy. Counting would need a different class of sensor, and the guide makes no count claim.

**Will it detect someone sitting still at a desk?** Not reliably. PIR responds to movement across segments. The vacancy delay (default 5 minutes) is what keeps the state Occupied between small movements; extend it for seated rooms.

**Which cover should I use?** Pick the cover whose recommended field covers the room: 38×100° for corridors, 120×50° for doorways, 120×100° for a general room. Fit the half cover when the sensor could see room light, as the installation section recommends.

**Can I set a different temperature threshold?** Yes. Two thresholds (minimum and maximum) are set in ToolBox or by the `ff 06` threshold-alarm command, with five condition modes: disabled, below, above, within, below-or-above. The alarm fires once per crossing and re-arms only after release.

**Can it switch a light directly?** Only through Milesight D2D to a compatible Milesight agent device, with no gateway in the path. Without an agent, the network server or platform must do the switching.

**What happens to the data if the network is down?** With data storage on, periodic records are kept (1,000 records, last 14 days exportable by ToolBox) and, with retransmission on, sent later with timestamps. Both settings shorten battery life indirectly through retransmission traffic.

**Does it report on a schedule or on motion?** Both. Periodic reports follow the reporting interval; motion produces an immediate PIR trigger and a vacancy trigger after the configured delay, and each restarts the interval.

### LoRaWAN end-device architecture, sensing chain and data model

**WS203 is a room sensor with three measurements and one trigger link.** The PIR state (Occupied or Vacant) is the event; temperature (−20 to +60 °C, typ. ±0.2 °C from 0 to 60 °C, ±0.3 °C below zero, 0.1 °C resolution) and relative humidity (0–100 % RH, typ. ±2 % RH at 25 °C, 0.5 % RH resolution) are the climate values. The two workbook rows 112 (`MIL-WS203-868`) and 113 (`MIL-WS203-915`) are the same sensor in two bands at €55.81 each; one page covers both.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS203 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**The lens cover is a specification, not an accessory.** Four covers are supplied — 120 × 50°, 38 × 50°, 38 × 100° and 120 × 100° maximum — and the guide tabulates the maximum and recommended coverage at a 2 m wall mount: up to 6 m, recommended 5 m. The datasheet overview says 8 m; the specification table and every coverage drawing say 6 m, so plan for 5 m. Motion must cross different shadow areas, a person sitting still can time out to Vacant, and the device also stores 1,000 records locally for retransmission.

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

**The payload carries occupancy, climate and battery.** PIR status uses the `03 00` record (01 occupied, 00 vacant), temperature is a signed INT16 × 0.1 °C on its own channel/type record and humidity a UINT8 × 0.5 % RH. Threshold alarms, an alarm-dismiss report, a history record set and the low-battery alarm at `017501` are documented. The serial number is the six-byte `ff 08` form (12 digits), as on the WS202 and WS301, not the eight-byte `ff 16` of the WS201, WS302 and WS303 — check the decoder before switching models in a fleet.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**One 4000 mAh ER18505 Li-SOCl₂ cell — the largest cell in this batch.** The quoted life is 10.7 years at SF7 EU868, 5.4 years at SF10 EU868, 10.8 years at SF7 US915 and 5.2 years at SF10 US915, for a 30-minute reporting interval and 64 triggers a day at 25 °C. The factor-of-two spread is again the spreading factor: leave ADR on and check the SF the server assigns before quoting a life to a customer.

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

**The cost drivers are triggers and storage.** Sixty-four triggers a day is modest for a corridor and low for a meeting room with a flapping vacancy timer; each trigger adds airtime, and each stored record is written to flash. Shortening the reporting interval, enabling frequent threshold alarms, disabling the LED only after commissioning (or leaving it on) and cold sites near −20 °C all move the answer. The cell is replaceable behind the rear cover; alkaline cells are not supported.

**Mechanical and environmental envelope.** 73 × 73 × 26 mm without the PIR cover, 89.6 g with the battery, PC + ABS in UL94 V0 flame-retardant white and grey, IP30, −20 to +60 °C, 0–95 % RH non-condensing. The device is wall-mounted at about 2 m. Steam rooms, walk-in freezers, outdoor walls and wash-down areas are outside its rating; for those, a different sensor family is the correct answer.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**ToolBox over NFC, as with the rest of the family.** Read the device, confirm the DevEUI and serial number against the label, then set the reporting interval (default 30 min), the vacancy delay, the temperature and humidity collecting settings, the thresholds, the storage and retransmission options, the time and time zone, the LED and the password (default `123456`). Write, then read back. Fit the chosen PIR cover before the final walk test, because the cover changes the coverage.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Radio defaults.** AppEUI `24E124C0002A0001`, application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed, OTAA (required for Milesight IoT Cloud and the Milesight Development Platform) or ABP with the legacy NwkSKey/AppSKey `5572404C696E6B4C6F52613230313823` and DevAddr from digits 5–12 of the serial number. The AppKey default is the Device EUI twice for units from Q4 2025. Channel Mode (standard or single channel), the channel index list for CN470/AU915/US915 (8–15 for US915/AU915 with Milesight gateways), ADR, SF, TX power and RX2 settings are exposed.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**Time, rejoin and reset.** Time is set from the phone in ToolBox or over the air with LoRaWAN 1.0.3 on a server that supports device time synchronisation (DeviceTimeReq after join, repeated every five days); network sync conveys time but not the time zone. Rejoin mode is OTAA only, sending LinkCheckReq at the reporting interval or every second interval for intervals up to 35 minutes. The internal button reboots (hold >3 s) or factory-resets (hold >10 s) the device, with the LED blinking slowly or quickly respectively.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**Downlinks cover reporting, vacancy, storage and threshold alarms.** The guide documents `ff 10 ff` reboot, `ff 03` plus UINT16 seconds for the reporting interval, the `ff 02` collecting interval, the vacancy delay, the record-storage and retransmission controls and the `ff 06` threshold-alarm command, which packs the selector, enable bits and threshold value into one nine-byte message. The worked examples in the guide include a temperature threshold setting; read the table for your firmware before writing the bytes.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**D2D controller.** Configure RX2 data rate and frequency, enable D2D with a key matching the agent (default `5572404C696E6B4C6F52613230313823`), enable the status to act on — occupied is the natural trigger for ventilation or lighting — and enter the two-byte hex command the agent expects. With LoRa Uplink enabled a LoRaWAN alarm uplink follows the D2D packet; without it the event stays local to the D2D link. Keep the RX2 settings and key identical across the controller and agent fleet and change them from the defaults.

**Decoding and platform integration.** **Decoding notes.** Temperature is signed INT16 × 0.1 °C, humidity UINT8 × 0.5 % RH, PIR status a single byte in `03 00`; a value of 0x7FFF or similar sentinel marks an invalid reading if the probe fails. Handle the 1,000-record history packets separately from live readings and stamp them with the device clock. Preserve raw hex for replay; the guide's examples are the reference vectors for the decoder's unit tests.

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

**Acceptance: cover, walk test, climate check.** Clip the chosen cover, walk the intended path and confirm the occupancy uplink, then hold a hand near the sensor to see the temperature rise by a degree or two and confirm the humidity and temperature records decode. Record the cover type, mounting height, reporting interval, vacancy delay, thresholds and band. Note that the two workbook rows are one product; the asset register should key them by SKU band.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance.** Wipe the lens and the vented temperature/humidity opening with a soft dry cloth — a painted-over or dusty opening biases the climate reading. Check that the cover is still clipped and the tape has not sagged. The ER18505 cell is replaced behind the rear cover; after a change confirm a new basic-information packet and check the clock, since a battery removal disturbs the time. Export the stored records before clearing them.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with data.** State the model and band SKU, firmware and hardware versions, DevEUI, gateway and network server, the last raw hex for occupancy, temperature and humidity, and the configuration (cover, height, interval, vacancy delay, thresholds). Milesight support: `iot.support@milesight.com`, support.milesight-iot.com, resource download centre. Workbook note: rows 112 and 113 are the same WS203 page; no accessory rows apply.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS203 motion, temperature and humidity sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-image-1.png)

_The WS203 combines a PIR motion detector, a temperature and humidity probe and a LoRaWAN radio in a 73 × 73 × 26 mm housing. Image: Milesight._ ![WS203 three-quarter view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-image-3.png)

_The four supplied PIR covers clip over the lens in 30° groove steps. The cover sets the detection shape, from a 38° corridor to a full room. Image: Milesight._ ![WS203 PIR coverage with the 98-degree cover](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-sensitive-motion-detection-1.png)

_Milesight's coverage drawing for the wide cover at the 2 m installation height: maximum 6 m, recommended 5 m. Image: Milesight._ ![WS203 PIR coverage with the 88-degree cover](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-sensitive-motion-detection-2.png)

_A narrower horizontal field for a doorway or a short corridor. The recommended coverage is smaller than the maximum — design to the recommended figure. Image: Milesight._ ![WS203 PIR coverage with the 38-degree horizontal cover](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-sensitive-motion-detection-3.png)

_The narrow horizontal cover serves a long corridor. Confirm the mounting height and the walking path before fixing the tape. Image: Milesight._ ![WS203 PIR coverage with the 38-by-100-degree cover](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-sensitive-motion-detection-4.png)

_A tall, narrow field for stairwells and doorways; the vertical spread reaches the floor from a 2 m mount. Image: Milesight._ ![WS203 PIR coverage with the 120-by-100-degree cover](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-sensitive-motion-detection-5.png)

_The widest cover gives the room view. It is also the most likely to see movement outside the area of interest. Image: Milesight._ ![WS203 room-monitoring application](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-high-precision-th.png)

_Milesight's example is a room where motion triggers an immediate temperature and humidity sample, so the climate reading is taken while the room is in use. Image: Milesight._ ![WS203 LoRaWAN deployment illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws203/ws203-lorawan.png)

_The sensor reports over a gateway to a network server. D2D control of an actuator is optional and independent of the LoRaWAN uplink. Image: Milesight._

### Official downloads and reference conflicts

| Official source          | Link                                                                          |
| ------------------------ | ----------------------------------------------------------------------------- |
| WS203 product page       | https://www.milesight.com/iot/product/lorawan-sensor/ws203                    |
| WS203 datasheet          | https://resource.milesight.com/milesight/iot/document/ws203-datasheet-en.pdf  |
| WS203 user guide         | https://resource.milesight.com/milesight/iot/document/ws203-user-guide-en.pdf |
| Milesight SensorDecoders | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **8 m versus 6 m PIR range.** The datasheet overview (and the user-guide overview) states motion detection within an 8-metre range, while the specification table, the PIR area drawings and every cover row state a maximum of 6 m and a recommended 5 m. Treat 6 m as the design limit.
2. **Maximum versus recommended cover coverage.** Each cover lists a wider maximum angle and a narrower recommended angle at 5 m (for example 120×100° maximum versus 98×88.8° recommended). The two columns are different claims; plan with the recommended pattern.
3. **Two workbook rows, one page.** Rows 112 (`MIL-WS203-868`) and 113 (`MIL-WS203-915`) are the 868 MHz and 915 MHz variants of the same device. The band is a firmware and hardware variant; match it to the gateway plan.
4. **Single guide revision.** The user guide is V1.0 dated 3 August 2023 — there is no later revision listed in the document. Features such as the D2D control-time behaviour are noted in the guide as still under development on agent devices.
5. **Serial-number length differs across the family.** The WS203 reports a six-byte `ff 08` serial number (12 digits), unlike the eight-byte `ff 16` form on the WS201, WS302 and WS303. Decoders must be model-aware.
6. **Battery figures are scenario values.** The quoted 10.7–5.2 years assume a 30-minute report interval, 64 triggers per day, LED off and 25 °C, tested under laboratory conditions — not a guarantee, and a busy corridor will use more triggers.
7. **History enquiry limits.** A range enquiry returns at most 300 records; a point enquiry returns the nearest record within the reporting interval, so it is not an exact-time lookup.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS201 fill level sensor](milesight-ws201-smart-fill-level-sensor.md) · [WS202 PIR and light sensor](milesight-ws202-pir-light-sensor.md) · [WS301 magnetic contact switch](milesight-ws301-magnetic-contact-switch.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
