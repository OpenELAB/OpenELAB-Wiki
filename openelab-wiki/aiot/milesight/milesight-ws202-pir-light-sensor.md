---
description: >-
  Milesight WS202 PIR and light sensor guide: 120° × 100° motion detection to 8
  m, bright/dark light threshold 1–60,000 lux, blocking stickers, Milesight D2D
  controller commands, LoRaWAN payloads and do
keywords:
  - Milesight WS202
  - WS202 PIR light sensor
  - MIL-WS202-868
  - WS202 datasheet
  - WS202 user guide
  - PIR occupancy sensor LoRaWAN
  - ambient light threshold
  - blocking stickers PIR
  - Milesight D2D controller
  - WS202 payload decoder
  - WS202 downlink ff06
  - ER14335 Li-SOCl2
  - vacancy timeout
  - occupancy driven lighting
  - WS202 battery life
  - WS202 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS202 PIR and Light Sensor: LoRaWAN Occupancy Detection, Brightness Thresholds, D2D Contro

{% hint style="info" %}
**The Milesight WS202 combines a passive infrared (PIR) motion detector with an ambient-light sensor in a 50 × 50 × 23.8 mm battery-powered LoRaWAN node. PIR coverage is 120° horizontal by 100° vertical to about 8 m; the light sensor classifies a room as Bright or Dark against a 1–60,000 lux threshold. It reports occupancy and light state on port 85, can act as a Milesight D2D controller for gateway-free switching, is powered by one 1650 mAh ER14335 Li-SOCl₂ cell and is configured over NFC in ToolBox.**
{% endhint %}

### What the WS202 is — and what it is not

The WS202 answers two questions that facility systems ask constantly: _is someone in this space?_ and _is it light in here?_ A PIR sensor detects the change in infrared radiation as a warm body moves across its segmented lens; a light sensor measures illuminance. Used together, the pair supports occupancy-driven lighting, meeting-room utilisation counts, washroom and stairwell presence, and "is the light left on when nobody is here" checks. The D2D controller option lets the sensor trigger another Milesight device — a light controller, for example — without routing the decision through a gateway.

The practical limits are as important as the features.

| Not this                        | Consequence                                                                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| A people counter                | PIR reports Occupied or Vacant, not a count or direction. A person standing still inside one detection zone may not be seen at all.        |
| A camera or video sensor        | There is no image. Occupancy and light state are two status bits, with no identification or evidence.                                      |
| A continuous presence detector  | Detection requires movement through different shadow areas; the guide states this explicitly. Long, still presence may time out to Vacant. |
| A lux meter                     | The light sensor classifies Bright or Dark against a configured threshold; it is not a calibrated measurement in lux in the payload.       |
| A mains-powered room controller | It is a battery sensor that can send a two-byte D2D command; it is not a programmable building controller.                                 |
| An outdoor device               | IP30, 0–90 % RH and −20 to +60 °C describe protected indoor use.                                                                           |

### Order codes, packing and the model matrix

The retailer comparison workbook (18 December 2026 snapshot) lists one row:

| Workbook row | SKU             | Listing                             | Price (snapshot) |
| ------------ | --------------- | ----------------------------------- | ---------------- |
| 111          | `MIL-WS202-868` | WS202 PIR and Light Sensor, 868 MHz | €47.48           |

The packing list is **1 × WS202, 1 × 3M tape, 3 × blocking stickers, 2 × wall mounting kits, 1 × quick start guide**. The blocking stickers are part of the box because coverage shaping is expected, not an afterthought; a site that needs a narrower detection field should plan for them.

| Item                   | Documented value                                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| PIR detection          | 120° H × 100° V; maximum 8 m (6–8 m overview range); requires movement across different shadow areas                                |
| Light sensor           | Bright / Dark classification; threshold 1–60,000 lux                                                                                |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna                                                                                      |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923                                                                              |
| TX power / sensitivity | 16 dBm (868), 22 dBm (915), 19 dBm (470); −137 dBm at 300 bps                                                                       |
| Battery                | 1 × 1650 mAh ER14335 Li-SOCl₂ (alkaline not supported); quoted 4.2 y SF7 EU868, 2.4 y SF10 EU868, 3.9 y SF7 US915, 2.0 y SF10 US915 |
| Reporting / vacancy    | Reporting interval default 30 min (1–1080 min); time to report vacant default 120 s                                                 |
| Mechanical             | 50 × 50 × 23.8 mm, lens Ø17.2 mm, 40 g                                                                                              |
| Protection / climate   | IP30; −20 to +60 °C; 0–90 % RH                                                                                                      |
| Configuration          | NFC with Milesight ToolBox; default password `123456`                                                                               |
| Approvals              | CE, FCC, RoHS, LoRaWAN certified, EN 62368-1                                                                                        |

### How the PIR and light detection actually work

The PIR element sees the room through a Fresnel-style lens that splits the field of view into zones. A body crossing several zones produces a sequence of infrared changes, which the sensor's logic interprets as a motion event. The guide's own wording is that **only when someone passes through different shadow areas does the device detect the status as Occupied**. A person sitting still at a desk may therefore be "vacant" after the vacancy timeout, even though they are present. The correct design response is to set the _time to report vacancy_ to a value that reflects the activity in the room (up to the documented range) and to place the sensor so that the path to the workspace crosses detection zones.

The light sensor adds the second bit of state. When illuminance collection is enabled, the user defines what counts as Bright or Dark by setting a threshold between 1 and 60,000 lux. When the PIR is triggered and the light status meets the threshold, the WS202 sends an alarm immediately; otherwise it does not send data right away. That is the mechanism behind "turn on the light when someone enters a dark room" — the PIR event alone is not enough, the light condition must also match.

The vertical and horizontal coverage figures assume the documented mounting height of 1.5–2.5 m from the floor. Higher mounting stretches the coverage pattern and reduces sensitivity at the edge; a lower mount narrows the field. The detection area should not contain moving objects such as waving trees or fans, and should not be blocked by curtains or barriers.

### Shaping the coverage with blocking stickers

Three blocking stickers are supplied. They are pasted along the bottom of the PIR lens to shield the range below the sensor — the guide's example is a workstation where people walking past must not trigger the device. Each sticker covers roughly a 180° span. When the stickers are applied along the bottom of the lens and wrapped 360° around the sensor, the detection area becomes **70° horizontal by 60° vertical**. The guide warns that manual placement can introduce errors, so treat the coverage graphics as a planning aid and verify the result by walking the actual path.

For a desk-level application, the workable pattern is: mount at the recommended height above the area to be watched, stick one or two strips along the lower edge of the lens to blank the floor in front, then test by approaching from the side, from below and from behind. Log which sticker positions were used; a later cleaning technician will not know why they are there.

### Uplink payloads: basic information, periodic and alarm reports

All payloads are hex on application port 85, channel/type/data, little-endian.

**Basic information** (sent on join):

```
ff0bff ff0101 ff086538b2232131 ff090100 ff0a0101 ff0f00
```

| Field                      | Bytes | Example                    |
| -------------------------- | ----- | -------------------------- |
| Power on (`ff 0b`)         | 1     | `ff`                       |
| Protocol version (`ff 01`) | 1     | `01` = V1                  |
| Serial number (`ff 08`)    | 6     | `6538b2232131` — 12 digits |
| Hardware version (`ff 09`) | 2     | `0100` = V1.0              |
| Software version (`ff 0a`) | 2     | `0101` = V1.1              |
| Device type (`ff 0f`)      | 1     | `00` = Class A             |

**Periodic report** fields and the worked example `017562 030001 040001`:

| Field         | Channel / type | Bytes | Encoding                   | Example         |
| ------------- | -------------- | ----- | -------------------------- | --------------- |
| Battery level | `01 75`        | 1     | UINT8, %                   | `62` = 98 %     |
| PIR status    | `03 00`        | 1     | `01` occupied, `00` vacant | `01` = occupied |
| Light status  | `04 00`        | 1     | `01` bright, `00` dark     | `01` = bright   |

**Alarm reports** are sent when status changes rather than only on schedule. The documented examples are `030001` for a PIR state change to occupied and `017501` for a low-battery alarm at 1 %. Note the channel/type pair `03 00` — the same pair carries PIR state in the periodic report and in the alarm.

A design note on PIR reporting: the guide states the device will also report "Occupied" immediately when it detects motion, and that a "Vacant" status is reported once the PIR has not detected motion for the configured idle time (default 120 s). Plan the platform logic around transitions, not around a periodic snapshot; otherwise a room occupied for an hour may appear vacant between reports.

### Downlink commands

| Purpose            | Command            | Bytes | Notes                                                                                                 |
| ------------------ | ------------------ | ----- | ----------------------------------------------------------------------------------------------------- |
| Reboot             | `ff 10 ff`         | 1     |                                                                                                       |
| Reporting interval | `ff 03` + UINT16 s | 2     | `ff03b004` = 1200 s = 20 min                                                                          |
| Threshold setting  | `ff 06` + 9 bytes  | 9     | Byte 1 `4c`; bytes 2–3 minimum light value (lux); bytes 4–5 maximum light value (lux); bytes 6–9 zero |

The threshold command on this model sets the light band used for the Bright/Dark classification, not an occupancy threshold. The `4c` byte is fixed in the guide's table; do not change it. The two light limits are little-endian UINT16 values in lux.

### LoRaWAN settings and the D2D controller mode

ToolBox exposes the standard LoRaWAN parameters: Device EUI, AppEUI `24E124C0002A0001`, application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A (fixed), OTAA or ABP, the AppKey rule (Device EUI twice since Q4 2025; legacy `5572404C696E6B4C6F52613230313823` earlier), ABP NwkSKey/AppSKey default legacy string and DevAddr from digits 5–12 of the serial number. Unlike the WS201, this model also exposes **Channel Mode** (Standard-Channel or Single-Channel) and a channel list for CN470/AU915/US915 expressed as indices, e.g. `1, 40`, `1-40`, `1-40, 60`, `All`, or `Null` to disable. For US915/AU915 with Milesight gateways set the channel index to 8–15.

**Milesight D2D** turns the WS202 into a controller that sends a two-byte command directly to D2D agent devices without a gateway in the path. The documented setup is:

1. Configure the RX2 data rate and RX2 frequency. The guide suggests changing the defaults if there are many LoRaWAN devices around.
2. Enable the D2D feature and set a unique D2D key that matches the agent devices (default `5572404C696E6B4C6F52613230313823`).
3. Enable the status that should trigger the command (PIR occupied) and enter the two-byte hex command that the agent device expects — the worked example is `0002`.
4. Optionally enable LoRa Uplink: when it is enabled, a LoRaWAN uplink carrying the corresponding alarm status is sent after the D2D packet; when it is not, the alarm is not sent to the gateway.

Two consequences follow. First, a D2D-only configuration means the network server has no record of the event — if the site also needs history or alarms, enable LoRa Uplink. Second, the D2D key is a shared secret: anyone who knows it and can transmit in range could command the agent, so change it from the default and keep the RX2 settings consistent across the controller and agent fleet.

### Power, battery life and environment

One 1650 mAh ER14335 Li-SOCl₂ cell powers the WS202; Milesight specifies that alkaline batteries are not supported. The quoted life assumes a 30-minute reporting interval, 30 PIR triggers a day and 25 °C:

| Scenario    | Quoted life |
| ----------- | ----------- |
| SF7, EU868  | \~4.2 years |
| SF10, EU868 | \~2.4 years |
| SF7, US915  | \~3.9 years |
| SF10, US915 | \~2.0 years |

A building with a busy corridor will generate far more than 30 triggers a day; a room with a 120-second vacancy timeout that flaps between occupied and vacant will generate transitions all evening. The battery lasts as long as the trigger rate allows. Turn the LED off outside commissioning — the LED costs current on every trigger.

| Item                  | Value                            |
| --------------------- | -------------------------------- |
| Dimensions            | 50 × 50 × 23.8 mm; lens Ø17.2 mm |
| Weight                | 40 g                             |
| Housing               | IP30                             |
| Operating temperature | −20 to +60 °C                    |
| Humidity              | 0–90 % RH                        |
| Battery               | 1 × ER14335 Li-SOCl₂, 1650 mAh   |

### Settings and commissioning

The General Settings page in ToolBox covers the reporting interval (1–1080 min, default 30), the time to report vacancy (default 120 s), the LED indicator and the device password. The threshold page sets the light band for the Bright/Dark decision. Time is synchronised from the phone in ToolBox or over the air with a LoRaWAN 1.0.3 network server that supports DeviceTimeReq (repeated every five days); network sync supplies the time, not the time zone. The reporting-interval description on this page again copies the "people counting data" wording from another product — WS202 reports PIR and light status, not counts.

Commissioning over NFC:

1. Open Milesight ToolBox, enable NFC, choose NFC mode and tap Read with the phone against the sensor.
2. Confirm Device EUI and serial number against the label.
3. Network settings: OTAA or ABP, frequency plan, channel index 8–15 for US915/AU915 with Milesight gateways.
4. General settings: reporting interval, vacancy time, LED; threshold settings: enable illuminance collection, set the Bright/Dark band.
5. D2D settings if required: RX2 data rate and frequency, enable, key, status and two-byte command, LoRa Uplink.
6. Tap Write, then read again to confirm.

**LED and button.** A PIR trigger flashes the LED red once when the device is unregistered and green once when registered; a join request flashes red once and a successful join green twice. A reboot (button held more than 3 s) blinks slowly; a factory reset (more than 10 s) blinks quickly. Power-on shows green for 3 seconds when the battery insulating sheet is pulled. The LED can be disabled in settings.

### Deployment, installation and site layout

**Mounting.** The device can be mounted on a wall or ceiling; the guide recommends 1.5–2.5 m from the floor. Fix it with the supplied 3M tape or the two wall mounting kits (screws and plugs). For 3M tape the surface must be dry, smooth, sturdy and grease-free — not rough, damp, crumbling, greasy or wallpapered; clean it first, press firmly and allow 24 hours for full adhesion. Where the wall does not qualify, use the screw fixings.

**Siting.** Aim the sensor across the path people walk, not down a corridor they walk towards; the PIR needs movement across zones. Keep the detection area free of waving trees, fans and other moving objects, and clear of curtains or barriers. Do not aim it at a window where sunlight and heat sources cause false triggers, or at a radiator, air-conditioning vent or moving machinery.

**Typical applications.** Meeting-room occupancy for utilisation studies (combine PIR with the vacancy timeout); washroom presence for lighting or cleaning dispatch; stairwell and corridor lighting with D2D or a gateway rule; "lights left on" checks by combining occupancy with the light bit; and desk-level detection with blocking stickers to prevent corridor traffic from triggering.

### Maintenance and battery replacement

The sensor is opened from the back: use a screwdriver to remove the back cover and insert the battery. After insertion the indicator lights green for 3 seconds. Only an ER14335 Li-SOCl₂ cell is supported; check the polarity and fit a fresh cell, because a partly used one shortens life and distorts the battery percentage. Remove the battery if the device is stored unused for a long period.

Keep the PIR lens free of dust and paint: wipe with a soft dry cloth. Check that blocking stickers have not peeled, that the 3M tape has not sagged, and that nothing has been stacked in front of the lens. In a painted room, confirm the lens was masked.

| Symptom                | Likely cause                                                                            | Check                                                      |
| ---------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| No motion detection    | Mounted above the recommended height; person stays in one zone; sticker covers too much | Mounting height, walk test across zones, sticker placement |
| False triggers         | Sunlight on the lens, fans, curtains, HVAC vents                                        | Re-aim, shade the window, remove moving objects            |
| Always Vacant          | Light threshold excludes the room state; vacancy timeout too short                      | Threshold band, time to report vacancy                     |
| Occupied never clears  | Vacancy time set too long; motion in the field                                          | Reduce the vacancy time, widen the field of view           |
| No join                | Wrong band or channel plan; battery                                                     | Basic info packet, channel index 8–15, cell voltage        |
| D2D command ignored    | Key mismatch, RX2 data rate or frequency mismatch, status not enabled                   | Compare controller and agent D2D settings                  |
| Battery drains quickly | Frequent triggers, LED enabled, short report interval, weak signal                      | LED off, longer reporting interval, check SF/ADR           |

### Frequently asked questions

**Can the WS202 count people?** No. It reports Occupied or Vacant. The "people counting data" phrase in the reporting-interval description is a copy-paste from another product.

**What is the PIR range?** 120° horizontal by 100° vertical, maximum 8 m; the guide describes a 6–8 m overview range. Detection needs movement across different shadow areas.

**What does the light sensor report?** A single Bright/Dark state, classified against a threshold you set between 1 and 60,000 lux. It is not a lux measurement in the payload.

**Does it work without a gateway?** Only for D2D control of Milesight agent devices. For LoRaWAN reporting, and for any history or alarm, it needs a gateway.

**Which battery, and how long does it last?** One ER14335 Li-SOCl₂ (not alkaline), 1650 mAh; quoted 4.2 years at SF7 EU868 or 2.0 years at SF10 US915 for 30 reports a day and 30 triggers a day at 25 °C.

**Can I narrow the detection angle?** Yes — use the supplied blocking stickers along the bottom of the lens; each covers about 180°, and wrapping 360° gives 70° H × 60° V.

### LoRaWAN end-device architecture, sensing chain and data model

**WS202 is two binary sensors on one radio.** The PIR side answers “is someone moving here?” with Occupied (`01`) or Vacant (`00`); the light side answers “is it bright?” with Bright (`01`) or Dark (`00`) against a user threshold of 1–60,000 lux. The workbook row is `MIL-WS202-868` at €47.48 (18 December 2026 snapshot); the SKU suffix is the band. There is no count, no lux number, no image and no D2D agent mode — the device is a controller only.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS202 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**The detection chain has more settings than the datasheet suggests.** The PIR needs motion across different shadow areas, so a person sitting still can time out to Vacant after the configured vacancy delay (default 120 s, “time to report vacant”). The reporting interval (default 30 min, range 1–1080) governs the periodic packet. The light threshold decides Bright or Dark, and the documented alarm logic sends an immediate packet when the PIR triggers and the light status meets the configured band. Coverage is 120° × 100° to a maximum of 8 m (6–8 m in the overview) at 1.5–2.5 m mounting height; the three supplied blocking stickers narrow it.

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

**The payload is four records plus battery.** Battery level is `01 75` (UINT8, %), PIR status is `03 00` (01 occupied, 00 vacant) and light status is `04 00` (01 bright, 00 dark); an alarm report uses the same `03 00` record on a status change, and the low-battery alarm is `017501` at 1 %. The serial number is the six-byte `ff 08` form (12 digits) here, unlike the eight-byte `ff 16` of the WS201, WS302 and WS303. The guide's reporting-interval text refers to “people counting data” — a copy-paste error; plan platform logic on state transitions, not on a periodic snapshot.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**One 1650 mAh ER14335 Li-SOCl₂ cell, and alkaline is not supported.** The datasheet scenario is a 30-minute reporting interval, 30 PIR triggers a day and 25 °C, giving about 4.2 years at SF7 EU868, 2.4 years at SF10 EU868, 3.9 years at SF7 US915 and 2.0 years at SF10 US915. The spread between the top and bottom row is the spreading factor, which ADR controls on a stationary installation.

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

**Trigger rate is the real variable.** Every PIR transition is an uplink, and a busy corridor or a room whose occupants keep the vacancy timer flapping will generate far more than thirty a day. The LED is a visible current draw on every trigger, so disable it after commissioning, and remember that D2D transmissions add airtime on top of the LoRaWAN uplink unless LoRa Uplink is turned off on purpose. A partly used cell in a drawer shortens the interval to the next replacement and distorts the battery percentage the platform reports.

**Mechanically it is a small indoor puck.** 50 × 50 × 23.8 mm, 40 g, lens diameter 17.2 mm, IP30, −20 to +60 °C, 0–90 % RH. Gases, dust and condensation are outside the rating, so kitchens, steam rooms and unheated plant rooms need a different product. Fixings are 3M tape on a clean, smooth, dry surface or the two supplied wall mounting kits where the wall is rough, damp or crumbling; leave access to the rear cover for the cell, and confirm the LED lights green for three seconds after insertion.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**Commissioning runs over NFC in ToolBox.** Install Milesight ToolBox, enable NFC, choose NFC mode, hold the phone to the device and tap Read. In General Settings set the reporting interval (default 30 min), the time to report vacancy (default 120 s), the light collection and threshold, the LED and the password; change the default `123456`. Register the D2D page only if the sensor will command an agent device. Tap Write, then read again to confirm.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Network defaults are the WS family standard.** AppEUI `24E124C0002A0001`, port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed with one resend if no ACK arrives, OTAA (required for Milesight IoT Cloud) or ABP with the legacy session keys `5572404C696E6B4C6F52613230313823` and DevAddr from digits 5–12 of the serial number. The default AppKey is the Device EUI twice since Q4 2025. This model exposes Channel Mode (standard or single channel) and a channel-index list for CN470, AU915 and US915 — `1, 40`, `1-40`, `All`, `Null` — with 8–15 recommended for US915/AU915 on Milesight gateways. ADR, SF, TX power and RX2 data rate and frequency are editable.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**Rejoin, reset and the LED.** Rejoin mode is OTAA only and sends LinkCheckReq MAC packets at the reporting interval or every second interval (≤35 min) to test connectivity, rejoining if there is no response. After insertion the indicator lights green for three seconds. The LED can be disabled for production in ToolBox; it is the main local evidence that a trigger or join has happened, blinking with the occupancy, join and reset events described in the guide.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**Three commands cover the remote settings.** `ff 10 ff` reboots; `ff 03` plus UINT16 seconds sets the reporting interval (`ff03b004` = 1200 s = 20 minutes); `ff 06` with nine bytes sets the light threshold band applied to the Bright/Dark classification. The `ff 06` format is byte 1 `4c` (fixed in the guide), bytes 2–3 the minimum light value in lux, bytes 4–5 the maximum light value in lux, and bytes 6–9 zero. It is a light band, not an occupancy threshold; the vacancy delay is configured in ToolBox, not in this command.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**D2D controller mode is the headline feature.** Configure RX2 data rate and frequency, enable D2D and set a key matching the agent devices (default `5572404C696E6B4C6F52613230313823`), enable the PIR occupied status and enter the two-byte hex command the agent expects — the guide's worked example is `0002`. If LoRa Uplink is enabled, a LoRaWAN uplink carrying the same alarm status follows the D2D packet; if it is not, the alarm never reaches the gateway. The D2D key is a shared secret: change it from the default and keep RX2 settings identical across the controller and agent fleet.

**Decoding and platform integration.** **Decoding is small but easy to get wrong.** Records are `01 75` battery (%), `03 00` PIR state (01 occupied, 00 vacant) and `04 00` light state (01 bright, 00 dark), with low battery at `017501`. The six-byte `ff 08` serial number is the other trap — a decoder built for the WS201's `ff 16` will misparse every field after it. Keep raw hex in the platform so a decoder fix can be replayed, and de-duplicate the confirmed-mode resend by timestamp.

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

**Acceptance is a walk test and a torch.** After joining, walk across the field of view in both directions and watch for the occupied uplink; cover the lens to confirm the vacant timeout; change the light level with a torch or a shade to confirm the Bright/Dark bit. Confirm the label serial number against the basic-information packet and record the mounting height, sticker position, reporting interval, vacancy time and light threshold in the asset register.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance is lens, tape and cell.** Wipe the PIR lens and the light sensor with a soft dry cloth — paint, dust and cobwebs are the common causes of a blind sensor — check that the blocking stickers have not peeled and that nothing has been stacked in front of the lens. Open the rear cover to replace the ER14335 cell with a fresh Li-SOCl₂ one; the indicator lights green for three seconds after insertion. Re-run the walk test after a cell change and confirm the first periodic report arrives.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the evidence.** Give the model (`MIL-WS202-868`), firmware and hardware versions from the basic-information packet, DevEUI, gateway and network server, the last raw hex, and the settings (reporting interval, vacancy time, light band, D2D key and RX2 parameters) with the observed result. Milesight support is listed at `iot.support@milesight.com`, support.milesight-iot.com and the resource download centre. Note for the record: the workbook has no accessory rows for the WS202, and the blocking stickers are supplied in the box.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS202 PIR and light sensor, front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-1.png)

_The WS202 houses a PIR lens and a light sensor behind a 50 × 50 × 23.8 mm face. The lens is 17.2 mm in diameter and the face carries the LED and NFC area. Image: Milesight._ ![Milesight WS202 three-quarter view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-2.png)

_The unit is designed for wall or ceiling mounting at 1.5–2.5 m. Its IP30 housing is for protected indoor rooms only. Image: Milesight._ ![Milesight WS202 rear view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-3.png)

_The back takes 3M tape or the two supplied wall mounting kits. The ER14335 Li-SOCl₂ cell sits behind the screwed rear cover. Image: Milesight._ ![WS202 PIR human-presence detection illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-human-presence.png)

_Milesight shows the PIR field as a set of zones. Detection needs a warm body moving across different shadow areas, not simply standing inside the cone. Image: Milesight._ ![WS202 PIR and ambient-light detection illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-light-detection.png)

_The light sensor classifies the room as bright or dark against a threshold between 1 and 60,000 lux. The payload carries the state, not a lux value. Image: Milesight._ ![WS202 remote-control integration illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-remote-control.png)

_The D2D controller function can command a Milesight agent device such as a light controller with a two-byte command, without a gateway in the path. Image: Milesight._ ![WS202 LoRaWAN network illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws202/ws202-pir-light-sensor-lorawan.png)

_In LoRaWAN mode the occupancy and light states travel through a gateway to a network server. D2D is optional; LoRa Uplink decides whether the alarm also reaches the cloud. Image: Milesight._

### Official downloads and reference conflicts

| Official source          | Link                                                                          |
| ------------------------ | ----------------------------------------------------------------------------- |
| WS202 product page       | https://www.milesight.com/iot/product/lorawan-sensor/ws202                    |
| WS202 datasheet          | https://resource.milesight.com/milesight/iot/document/ws202-datasheet-en.pdf  |
| WS202 user guide         | https://resource.milesight.com/milesight/iot/document/ws202-user-guide-en.pdf |
| Milesight SensorDecoders | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Reporting interval wording.** The ToolBox description refers to "people counting data"; the WS202 reports PIR status and light status only.
2. **PIR range.** The overview quotes 6–8 m; the datasheet and guide describe a maximum of 8 m. Confirm against the installed height and the coverage graphic.
3. **Blocking sticker coverage is approximate.** The guide says manual placement can introduce errors; treat the 70° × 60° result as a guide, not a guarantee.
4. **Battery-life figures are scenario values** (30-minute interval, 30 triggers a day, 25 °C), not a guarantee.
5. **D2D is controller-only.** The WS202 sends commands to D2D agent devices; it is not an agent, and the D2D alarm is not sent to LoRaWAN unless LoRa Uplink is enabled.
6. **Frequency list.** Datasheet and guide list AS923 only for WS202, while some sibling models list AS923-1 to AS923-4. Confirm the ordered band.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS201 fill level sensor](milesight-ws201-smart-fill-level-sensor.md) · [WS203 motion and TH sensor](milesight-ws203-motion-temperature-humidity-sensor.md) · [WS301 magnetic contact switch](milesight-ws301-magnetic-contact-switch.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
