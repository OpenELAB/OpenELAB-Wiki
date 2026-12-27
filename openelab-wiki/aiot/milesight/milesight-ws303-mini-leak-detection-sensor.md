---
description: >-
  Milesight WS303 mini leak detection sensor guide: 0.5 mm water detection on
  two probes, local buzzer, IP67 CR2450 puck, D2D valve shut-off with UC300 or
  UC100, LoRaWAN payloads and downlinks, battery
keywords:
  - Milesight WS303
  - WS303 mini leak detection sensor
  - MIL-WS303-868M
  - WS303 datasheet
  - WS303 user guide
  - LoRaWAN water leak sensor
  - 0.5 mm leak detection
  - D2D valve shut off
  - WS303 payload decoder
  - WS303 buzzer
  - ff3d stop buzzing
  - ff7e alarm reporting
  - CR2450 leak sensor
  - IP67 water leak detector
  - WS303 battery life
  - WS303 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS303 Mini Leak Detection Sensor: 0.5 mm Water Detection, Local Buzzer, D2D Valve Shut-Off

{% hint style="info" %}
**The Milesight WS303 is a battery-powered LoRaWAN water-leak sensor in a 63 × 63 × 14 mm IP67 puck. Two metal probes on its rear bridge when a conductive liquid reaches them — the datasheet quotes a 0.5 mm trigger level — and the device then sounds a built-in buzzer and sends a leakage alarm on port 85. It holds one replaceable 590 mAh CR2450 cell, is quoted at up to 5 years (about 5.7 years at one hour of leakage per week, 25 °C), and works either as a LoRaWAN end device or as a Milesight D2D controller that can command a valve controller directly with no gateway in the path.**
{% endhint %}

### What the WS303 is — and what it is not

The WS303 answers one question in one bit: _is there water here?_ Two rear probes form an open circuit; a conductive liquid that wets both closes it and the device switches its leakage status to `01`. Everything else the product does — the buzzer, the alarm report, the D2D command, the battery-level report — hangs off that single transition. It is a tripwire, not an instrument, and buying it expecting a measurement is the most common way to be disappointed.

Its natural job is the early warning before a leak becomes a repair: under a sink, behind a washing machine, beside a water heater, in a server-room drip tray, next to a water cooler, along a basement wall, in a restroom or in a cold store. Milesight's own materials place it in server rooms and data centres, smart restrooms, laboratories, libraries and archives, cold storage and residential spaces, and the product page states the design intent plainly: it should be small enough to sit discreetly next to sensitive instruments and samples.

| Not this                                       | Consequence                                                                                                                                                                                             |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A zone or cable leak detection system          | WS303 is **one spot** with two detection pins. The EM300-ZLD sensing cable and the EM300-MLD printed membrane cover an area; the WS303 covers a point, so long runs and large rooms need several units. |
| A water-depth or flood-level sensor            | The uplink carries a binary leakage status and a battery percentage — no depth, no volume, no rate of rise.                                                                                             |
| A chemical or fuel leak detector               | Milesight's installation guide limits liquid leakage detection to water, weak acid and weak base, and excludes hazardous chemicals, solvents, oil, fuel, strong acids and other corrosive liquids.      |
| A submersible probe                            | The safety instructions say the device is _not suitable for deep water use_ and that water ingress at the top will damage it. IP67 covers splashes and temporary immersion, not a flooded pit.          |
| A data logger                                  | There is no on-board history. The device reports its current status periodically and on change; the history lives in the network server or platform.                                                    |
| A device with a documented power-failure alarm | The product page carries a "Power Failure Alarm" feature tile; the V1.0 user guide and the datasheet do not describe such a feature. Treat it as unverified — see the conflicts below.                  |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) lists one row:

| Workbook row | SKU              | Listing                         | Price (snapshot) |
| ------------ | ---------------- | ------------------------------- | ---------------- |
| 116          | `MIL-WS303-868M` | WS303 LoRaWAN Water Leak Sensor | €60.57           |

The `-868M` suffix in this SKU names the EU868 band, unlike the bare `MIL-WS30x` codes used for the other WS pages in this batch. The datasheet's band list is wide — CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 to AS923-4 — so the workbook row is one variant of a multi-region product; confirm the band on the label and in ToolBox before joining it to a gateway.

The packing list in guide V1.0 is short: **1 × WS303 device, 1 × CR2450 battery, 2 × 3M tapes, 1 × quick guide, 1 × warranty card**. The cell is supplied loose, so the first installation step is to open the coin-cell cover with a coin, insert the CR2450 **positive side up**, and let the device power on by itself — it buzzes once when the cell makes contact.

| Item                   | Documented value                                                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Detection              | Conductive liquid; two metal probes on the rear of the enclosure                                                                           |
| Trigger condition      | "Once liquid level reaches 0.5 mm" (datasheet and product page); installation guide: water covers both probes with soaking length > 1.8 cm |
| Detection area         | 1 spot (two detection pins)                                                                                                                |
| Reported values        | Leakage status (0 = no leak, 1 = leaking), battery level (%)                                                                               |
| Local indication       | Buzzer (enable/disable), patterns for power-on, reboot, reset and leakage                                                                  |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna; Milesight D2D controller                                                                   |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4                                                        |
| TX power / sensitivity | 16 dBm (868), 20 dBm (915), 19 dBm (470); −137 dBm at 300 bps                                                                              |
| Battery                | 1 × 590 mAh CR2450 lithium coin cell, replaceable                                                                                          |
| Battery life           | Around 5.7 years (one hour of leakage per week, 25 °C), laboratory test, guideline only; feature text says "up to 5 years"                 |
| Enclosure / weight     | 63 × 63 × 14 mm; 36.4 g with battery, 29.8 g without; ABS + PC, white                                                                      |
| Protection / climate   | IP67; −10 to +60 °C; 0 to 100 % RH non-condensing                                                                                          |
| Installation           | 3M tape onto a wall or floor, or flat placement facing up                                                                                  |
| Configuration          | NFC with Milesight ToolBox; downlink on port 85; default password `123456`                                                                 |
| Approvals              | CE, FCC; RoHS                                                                                                                              |

### Leak detection: two probes, 0.5 mm and 1.8 cm

The sensing element is a pair of metal probes on the back of the enclosure, finished in gold plating with stainless-steel screws so that the contacts survive a damp environment. The detection principle is ordinary conductivity: water (or another conductive liquid) that touches both probes carries a small current between them, the device registers the circuit as complete, and it flags a leak. Nothing is measured in the water; the transition is what matters.

Two official numbers describe the trigger and they are not the same number:

* **0.5 mm** — the datasheet specification table and the product page say the trigger condition is met "once liquid level reaches 0.5 mm", and the product page sells this as "high-sensitivity detection down to 0.5 mm".
* **> 1.8 cm soaking length** — the Water Leakage Detection Sensor Installation Guide says that the WS303 has two leak detection probes behind the device and that "when the water covers both probes (soaking water length > 1.8 cm), the device will send leakage alarms".

The two figures describe different geometry. Depth is how far the water stands above the surface; soaking length is the span of wetted probe that must be bridged. A thin spread of water with a 0.5 mm depth can bridge probes that are close together; a patch that covers only one probe will not trigger at any depth. The safe engineering reading is to design to the **higher** of the two figures and to test the actual mounting position with a spoonful of water: pour a little at the spot you care about most and confirm the alarm arrives before you trust the install. Nothing on the datasheet is a calibrated threshold; both numbers are laboratory illustrations of the same binary event.

The EN300 series comparison on page 2 of the same installation guide makes the coverage trade-off explicit:

| Model     | Sensor type                               | Detection area        |
| --------- | ----------------------------------------- | --------------------- |
| WS303     | 2 detection pins (integral to the device) | 1 spot                |
| EM300-SLD | 2 detection pins                          | 1 spot                |
| EM300-ZLD | Sensing cable                             | 3 m × 6 mm cable area |
| EM300-MLD | Printed membrane                          | 400 mm × 400 mm area  |

In the same table, the WS303 and the EM300-SLD differ in mounting: the WS303 is the self-contained puck with tape or desktop placement, while the SLD is a separate probe on a lead for narrow spaces, drain pans, floor drains and pits. If the leak is likely in a 200 mm tray or a spot under a pump, the WS303 is sufficient; if the risk is a 3 m run along a pipe, one WS303 will catch one end of it at best.

Two physical cautions follow from the principle. First, the guide's EM300-SLD section warns against letting the metal pins touch metal objects because that creates a false alarm; the same short-circuit applies to any metal object bridging the WS303 probes, so keep the probes clear of brackets, conduits and hardware. Second, a persistent condensation film in a wet enclosure can hold the probes wet long after the leak is over, so the alarm may not clear until the surface dries — the status changes back to `00` only when the probes are dry again.

### The buzzer: power-on, reboot, reset and leakage patterns

The WS303 has no screen and no LED listed in its hardware overview; the audible indicator is the buzzer, and the guide gives four distinct patterns:

| Event                    | Action                                             | Buzzer                                                                 |
| ------------------------ | -------------------------------------------------- | ---------------------------------------------------------------------- |
| Turn on                  | Insert the battery                                 | Buzzes once                                                            |
| Reboot                   | Press and hold the button for more than 3 seconds  | Buzzes every second                                                    |
| Reset to factory default | Press and hold the button for more than 10 seconds | Buzzes every 0.5 second                                                |
| Leakage alarm            | Detect the leakage                                 | Buzzes 3 times, pauses for 1 minute, then repeats the sequence 5 times |

The reset button sits inside the device and is described as a way to reboot or reset the unit — the guide notes that users normally complete every step over NFC instead. The button is described as working "even if the battery is removed", which is how you recover a unit that has locked up in the field.

The leakage pattern — three short buzzes, a minute of quiet, five repeats — is designed to be noticed without being intolerable. It can be silenced in two ways: the alarm stops by itself when the device no longer detects a leak, or immediately on receipt of the `ff 3d ff` stop-buzzing downlink. The buzzer setting in ToolBox (`ff 3e`) disables the buzzer for leakage alarms, but the guide is explicit that disabling the buzzer there will **not** silence the sound produced by the "searching device" feature — that has its own stop command.

### Uplink payloads: basic information, periodic and alarm reports

Application port 85. All payloads follow the channel–type–data format with little-endian values. The WS303 serial number is the eight-byte `ff 16` form (16 digits), as on the WS201 and WS302 — not the six-byte `ff 08` form used by the WS202, WS203 and WS301.

**Basic information** is sent on every join: `ff0bff ff0101 ff166993c52763220003 ff090100 ff0a0101 ff0f00`

| Field            | Channel / type               | Value in the example                |
| ---------------- | ---------------------------- | ----------------------------------- |
| Power on         | `ff 0b` → `ff`               | Device is on                        |
| Protocol version | `ff 01` → `01`               | V1                                  |
| Serial number    | `ff 16` → `6993c52763220003` | 16-digit SN                         |
| Hardware version | `ff 09` → `0100`             | V1.0                                |
| Software version | `ff 0a` → `0101`             | Guide table captions `0102` as V1.1 |
| Device type      | `ff 0f` → `00`               | Class A                             |

**Periodic report** (default every 1080 minutes) carries the battery level and the current leakage status. The guide's example is `017563 030001`:

| Field          | Channel / type | Bytes | Meaning                           |
| -------------- | -------------- | ----- | --------------------------------- |
| Battery level  | `01 75`        | `63`  | 99 %                              |
| Leakage status | `03 00`        | `01`  | Leaking detected (`00` = no leak) |

**Alarm reports** are sent on change or on the alarm schedule. Two are documented:

* **Water leakage alarm or alarm dismiss** — `030001` — reported whenever the leakage status changes, that is both when the leak starts (`01`) and when it clears (`00`).
* **Low battery alarm** — `017501` — reported when the battery level drops to 1 %.

Note the asymmetry: the leakage status is the only sensor field, and both edge transitions of it are reported, so a decoder that only plots "alarm" will miss the return to normal. Also remember the default periodic interval of 1080 minutes is 18 hours — if the only way you would hear about a leak is the periodic report, you would hear about it up to 18 hours late. The alarm reporting interval (default 1 minute) is the setting that governs the repeat of alarms while the leak persists.

### Downlink commands: interval, buzzer, alarm schedule and D2D

| Command             | Channel / type | Bytes                                    | Notes                                                  |
| ------------------- | -------------- | ---------------------------------------- | ------------------------------------------------------ |
| Reboot              | `ff 10`        | 1 (`ff`)                                 | `ff10ff`                                               |
| Report interval     | `ff 03`        | 2: UINT16 seconds                        | `ff03b004` → 0x04b0 = 1200 s = 20 minutes              |
| Buzzer              | `ff 3e`        | 1: `00` disable, `01` enable             | `ff3e01` enables the buzzer for leakage alarm          |
| Stop buzzing        | `ff 3d`        | 1 (`ff`)                                 | `ff3dff` silences the current buzzer                   |
| Searching device    | `ff 7f`        | 1: `00` not search, `01` search          | The device buzzes for a set time to help you locate it |
| Searching buzz time | `ff 80`        | 2: UINT16 seconds                        | Range 60–64800, default 300 s                          |
| Alarm reporting     | `ff 7e`        | 5: enable (1) + interval (2) + times (2) | `ff7e 01 5802 0300` → enabled, 600 s, 3 times          |
| D2D function        | `ff 84`        | 1: `00` disable, `01` enable             | Enables the D2D controller                             |
| LoRa uplink         | `ff 81`        | 2: status + function                     | `ff81 01 03` → leak status, D2D and LoRaWAN uplink     |
| D2D command         | `ff 83`        | 3: status + 2-byte command               | `ff83 01 1001` → leak status, command `0110`           |

**The alarm schedule in `ff 7e`.** When a leak is detected, the device reports the alarm according to two settings: the alarm reporting interval (default 1 minute) and the number of times (default 2, range 2–1000). The downlink example `ff7e 01 5802 0300` enables this reporting, sets the interval to 600 s (10 minutes) and the count to 3. Note that this is a separate schedule from the main reporting interval in `ff 03` and from the ToolBox "Alarm Settings" page — the periodic report will continue at 1080 minutes regardless. A common commissioning mistake is to leave the alarm interval at the one-minute default, which means a persistent leak generates a burst of retransmissions (each with the confirmed-mode resend) before the count runs out.

**Searching for a unit.** `ff 7f 01` makes the device buzz so that an installer can find it in a ceiling void or under a floor; the buzz length is set with `ff 80` (60 to 64800 seconds, default 300), it can be stopped with `ff 7f 00` or from ToolBox, and — as noted above — the general buzzer-disable setting does not stop it.

### Milesight D2D: valve shut-off without a gateway

The WS303 is one of the WS devices in this batch that can act as a **Milesight D2D controller**. D2D is Milesight's own direct device-to-device link; the sensor transmits a short command on the RX2 parameters it shares with a Milesight "agent" device (for example a UC300 or UC100 IoT controller), which can then drive a relay or an RS485 valve actuator. Milesight's product page describes the application directly: when a leak is detected, the WS303 sends a D2D command to a UC300 or UC100, which shuts the valve.

Setting it up in ToolBox, per guide V1.0:

1. Configure the **RX2 data rate and RX2 frequency**. The guide suggests changing the defaults if there are many LoRaWAN devices around, because D2D shares that receive window.
2. Enable the D2D feature and set a **D2D key** that matches the agent device. The default key is `5572404C696E6B4C6F52613230313823`.
3. Enable the leak status and enter a **2-byte hexadecimal command** — the command that the agent device is pre-programmed to recognise. When the status occurs, the WS303 sends it.

The guide adds a note that answers the most common question about D2D: **if "LoRa Uplink" is enabled, a LoRaWAN uplink carrying the alarm status is also sent after the D2D packet; otherwise the alarm is not sent to the gateway at all.** In other words D2D does not replace the uplink unless you tell it to, but if you disable LoRa Uplink the cloud will never see the leak. Choose deliberately: D2D-only for a local valve shut-off with no platform involvement, or D2D + LoRaWAN when the platform should also raise an alarm.

There is a conflict between the two illustrations of the same feature in the guide. The text example says that when the WS303 detects leak it will send the command `1234`, while the hex example `ff83 01 1001` sets the leak command to `0110` (the two bytes `10 01` read little-endian give `01 10`). The command is whatever you configure and whatever the agent expects, so the number matters less than the pairing; but treat `0110` as the value in the worked example and `1234` as prose only.

### LoRaWAN radio and network settings

The ToolBox LoRaWAN page exposes the Device EUI (printed on the label), the AppEUI/join EUI (default `24E124C0002A0001`), application port 85, LoRaWAN 1.0.2 or 1.0.3, a work mode fixed to **Class A**, confirmed mode (the device resends once if no ACK arrives), and OTAA or ABP join. OTAA is required for Milesight IoT Cloud or the Milesight Development Platform. For ABP the NwkSKey and AppSKey default to `5572404C696E6B4C6F52613230313823`, and the DevAddr is taken from the 5th to 12th digits of the serial number. Since Q4 2025 the default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`); earlier units use `5572404C696E6B4C6F52613230313823`, and random AppKeys can be requested from sales before purchase.

Rejoin mode (OTAA only) sends a configured number of LinkCheckReq MAC packets to validate connectivity — every reporting interval or every double interval when the reporting interval is 35 minutes or less, every reporting interval when it is longer — and the device rejoins if there is no response; the number of packets actually sent is the configured number plus one.

**Channel mode** (Standard-Channel or Single-Channel) is present in this guide, unlike the WS302's: in single-channel mode only one channel is used for uplinks. Supported frequencies are enabled or disabled per band, entered as channel indexes for CN470, AU915 and US915 (`1, 40`, `1-40`, `1-40, 60`, `All`, `Null`), and the quick-start page repeats the rule that channels 8–15 should be set for US915 or AU915 when the gateway uses default Milesight settings. ADR, spreading factor and TX power (when ADR is off) and RX2 data rate and frequency are all editable; RX2 is also what D2D uses to send its commands.

There is no Class B or Class C option and no time-synchronisation or data-retransmission section in the WS303 guide.

### Power, battery life and environmental limits

One **590 mAh CR2450** lithium coin cell, replaceable behind the coin-slot cover, and the only power source. The datasheet's battery-life figure is "around 5.7 years (one hour of leakage per week, 25 °C)" with the standard footnote that it was tested under laboratory conditions and is a guideline only; the feature list and the product page round this to "up to 5 years", and the guide's overview repeats "up to 5 years". The scenario matters: the 5.7-year figure assumes a single 1080-minute reporting interval, no alarm storms, and one hour of leakage per week. Polling less often extends life; enabling D2D, lowering the reporting interval or leaving the buzzer running for hours of repeated alarms shortens it.

Because the device's job is a rare event, the battery is usually consumed by the periodic report. At the default 1080-minute interval an uplink every 18 hours is about two transmissions a day; each confirmed uplink is at least one packet plus an ACK. If the deployment demands 10-minute reporting, expect a proportionally shorter life and plan a replacement cycle — the WS303 cannot report its own battery until it uplinks, so a smoke-test style schedule of reading the battery at each maintenance visit is the practical approach.

Environmentally the WS303 is rated for **−10 to +60 °C** and **0 to 100 % RH non-condensing**, inside an **IP67** ABS + PC enclosure. That window is indoor-grade: it covers a cold room, a plant room and a bathroom but not a freezing outdoor pipe or a steam line. The non-condensing humidity rating is the one to notice in a bathroom or cold-store application — a device that spends its life at the dew point will fog its probes and eventually corrode or false-trigger. Also respect the installation guide's exclusion list (no solvents, oil, fuel, strong acids, hazardous chemicals or other corrosive liquids) and the safety instruction that the device must not be submerged in deep water.

### Settings and commissioning with NFC ToolBox

Commissioning is entirely over NFC: install Milesight ToolBox on an NFC phone (Android or iOS), select NFC mode, hold the phone's NFC area against the device (remove the case, and if reading fails, move the phone away and try again), read, edit and write, then read back to confirm. The default password is `123456` and the guide's safety instructions tell you to change it at first configuration.

The general settings page holds the **reporting interval** — range 10 to 1080 minutes, default 1080 — and the **buzzer** enable/disable for leakage alarms. The alarm settings page holds the **alarm reporting interval** (default 1 minute) and **alarm reporting times** (2–1000, default 2). The D2D page holds RX2 data rate and frequency, the D2D key, the enabled status and the 2-byte command, plus the LoRa Uplink switch described above.

Two housekeeping features make fleet work practical. **Backup and restore** stores the current configuration as a template in the ToolBox app, which can then be written to other devices of the same model and frequency band, exported as a JSON file or deleted — the fastest way to commission twenty units. **Firmware upgrade** needs the firmware file downloaded from Milesight to the phone; only the Android version of ToolBox supports the upgrade, and the app must not be used elsewhere during the process. **Factory reset** is available from ToolBox (Reset, then attach the phone) or by holding the internal button for more than 10 seconds until the indicator blinks quickly.

### Deployment and installation

The guide gives two placement methods, both simple:

**3M tape on a wall or floor near the detection area.** Paste the tape onto the back cover, peel the liner, and press the device onto the wall or floor close to where the leak will appear — "please make sure the two leak detection probes are straight down", so the probes face the floor and will be reached by standing water. The alternative wording in the installation guide says to ensure the two leak detection probes are facing the detection area. The tape rules are the standard ones: do not install on rough, damp, crumbling, greasy or wallpapered walls; wipe the wall clean and dry first; press firmly after adhering; allow 24 hours for the best adhesion; and choose another method if the wall is unsuitable.

**Flat placement.** Place the sensor facing up and horizontally in the detection area — a drip tray, a floor sump, the base of a cabinet, beneath a sink. The probes are then on the underside, and water pooling on the surface will reach them.

Whichever method is used, pick the location where water will reach first or is easiest to accumulate, and remember that one WS303 is one spot: the guide recommends installing multiple devices to cover the potential leakage locations. Keep the device in the open, away from metal objects and obstacles that would attenuate the LoRaWAN signal — a metal plant room or a concrete riser will cost more range than the datasheet's generic "2 km urban / 15 km rural" claim suggests.

If the placement decision is between the WS303 and its siblings: choose the WS303 for a spot that is easy to reach and near where the water will first appear; choose the EM300-SLD probe where space is too tight for the puck; choose the ZLD cable or MLD membrane for a run or a room-sized area.

### Maintenance and battery replacement

There is little to maintain but the cell. Open the coin-slot cover with a coin or a flat tool, lift out the CR2450, fit a new one positive side up, and the device powers on with a single buzz. Note the date and cell batch in the asset record. Before closing, wipe the probes and the rear face with a dry or barely damp cloth — mineral scale, dust and lint between the probes reduce sensitivity — and confirm that the probes are straight and undamaged.

A sensible annual check reads the battery level through ToolBox or from the last uplink, inspects the tape for lifting, cleans the probes, and — the only test that really counts — puts a wet finger or a spoonful of water across both probes and confirms that the buzzer sounds and the alarm arrives at the platform. Because the device keeps no history, export the alarm log from the network server before clearing it, and record which probe locations were tested and when.

### Frequently asked questions

**What liquid will it detect?** Conductive liquids. Milesight's installation guide limits it to water, weak acid and weak base and excludes solvents, oil, fuel, strong acids, hazardous chemicals and other corrosive liquids. The product-page FAQ adds vinegar, liquid metal and molten salts as conductive examples; the datasheet only says "conductive liquid".

**Does a 0.5 mm film of water really trigger it?** The datasheet and product page quote 0.5 mm as a trigger level, but the installation guide requires water covering both probes with a soaking length above 1.8 cm. Test the actual spot; do not design to the smallest number.

**Will it stop the water on its own?** No. It can send a D2D command to a valve controller (UC300, UC100) that closes a valve, but the WS303 itself has no actuator.

**Can it work without a LoRaWAN gateway?** As a D2D controller, yes — the command goes straight to the agent device. For the alarm to reach a platform, keep LoRa Uplink enabled; the guide warns the alarm is not sent to the gateway otherwise.

**Why did the buzzer keep repeating after the water was mopped up?** The pattern of three buzzes with one-minute pauses repeats five times, and the buzzer also sounds until the probes are dry. Send `ff 3d ff` or use the stop-buzzing option.

**How long does the battery last?** Around 5.7 years in the datasheet's scenario (one hour of leakage per week, 25 °C), rounded to "up to 5 years" in the feature list. Shortening the reporting interval, enabling D2D and repeated alarms all shorten it.

**Is it waterproof enough for a bathroom or a cold store?** IP67, −10 to +60 °C and 0–100 % RH are quoted, but remember the non-condensing qualifier and the "not suitable for deep water; water ingress at the top will damage the device" instruction.

**Does it store readings?** No. The uplink carries the current leakage status and battery level only; the history is whatever the network server keeps.

**What is the difference between the 6-byte and 8-byte serial number?** The WS303 uses the eight-byte `ff 16` field with a 16-digit serial number, so a decoder written for the WS202/WS203/WS301 `ff 08` six-byte field will misparse its basic-information packet.

### LoRaWAN end-device architecture, sensing chain and data model

**WS303 is one bit of sensing on a very small radio.** Two gold-plated probes on the rear report `03 00` = 01 when a conductive liquid bridges them and 00 when dry; the battery record is `01 75`. The workbook row is `MIL-WS303-868M` at €60.57 — the only WS row in this batch whose SKU carries a band suffix. The datasheet trigger is 0.5 mm, the installation guide asks for a soaking length above 1.8 cm, and the detection area is a single spot: the WS303 is the point detector in a family that also includes the EM300-SLD probe, the EM300-ZLD cable and the EM300-MLD membrane.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS303 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**The loop is event-driven with a slow heartbeat.** Between events the device sleeps and offers no sampling at all; a leak closes the probe circuit and immediately raises the status, sounds the buzzer (3 buzzes, 1-minute pause, 5 repeats) and sends an alarm on the alarm-reporting schedule (default 1-minute interval, 2 times), while the periodic report defaults to 1080 minutes. The alarm also clears on change: a return to dry is reported as a dismiss. Any design that relies on the periodic packet alone must accept an 18-hour worst-case notification delay unless the interval is shortened.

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

**The serial number is the eight-byte form.** `ff 16` carries 16 digits, unlike the six-byte `ff 08` of the WS202, WS203 and WS301. Channel `03 00` is leakage status and `01 75` battery percentage; the low-battery alarm is `017501`. The guide's basic information example shows software version `0101` while the table describes `0102` as V1.1 — a small internal inconsistency to note when writing acceptance tests against the documented vectors.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**One 590 mAh CR2450 coin cell, replaceable behind a coin-slot cover.** Insert it positive side up and the device powers on with a single buzz. The specification table gives around 5.7 years at one hour of leakage per week and 25 °C; the feature list and overview round that to "up to 5 years"; the datasheet footnote says the figure was tested under laboratory conditions and is a guideline only.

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

**What moves the number.** The 5.7 years assumes the default 1080-minute report interval and a rare alarm. A shorter reporting interval, an alarm schedule left at a one-minute interval with a high repeat count, the buzzer running through its full pattern for hours of standing water, D2D transmissions and a high spreading factor all draw on the same cell. A device that only reports when something happens cannot report its own decline either, so read the battery at each maintenance visit and replace on a schedule rather than on the low-battery alarm.

**Envelope: IP67 indoors.** 63 × 63 × 14 mm, 36.4 g with the cell and 29.8 g without, ABS + PC white, IP67, −10 to +60 °C and 0 to 100 % RH non-condensing. That is a wider humidity rating than its siblings, but the non-condensing qualifier still applies, and the safety instructions state the device is not suitable for deep water and that water ingress at the top will damage it. It is at home under a sink or in a plant room, not in a flooded sump.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**NFC ToolBox, no screws to open for configuration.** Install ToolBox on an NFC phone, select NFC mode and hold the phone to the device; remove the case and retry if the read fails. General settings hold the reporting interval (10–1080 min, default 1080), the buzzer enable for leakage alarms and the password (default `123456`). The alarm settings page holds the alarm reporting interval (default 1 min) and times (2–1000, default 2); the D2D page holds RX2 data rate and frequency, the D2D key, the status and the 2-byte command plus the LoRa Uplink switch.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Radio defaults.** AppEUI `24E124C0002A0001`, port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed, confirmed mode, OTAA (required for Milesight IoT Cloud) or ABP with the legacy NwkSKey/AppSKey `5572404C696E6B4C6F52613230313823` and DevAddr from digits 5–12 of the serial number. The AppKey default is the Device EUI twice from Q4 2025; earlier devices use the legacy string; random keys can be requested from sales. Channel Mode (standard or single channel) is present in this guide, with channel indexes for CN470/AU915/US915 and 8–15 recommended for US915/AU915 on Milesight gateways; select the AS923 plan before enabling frequencies.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**Buzzer patterns double as the only local interface.** Turn-on (cell inserted) buzzes once; reboot (>3 s hold) buzzes every second; factory reset (>10 s hold) buzzes every 0.5 s; a leakage alarm buzzes three times, pauses one minute and repeats the sequence five times. The internal reset button works even with the cell removed; the guide adds that the buzzer setting in ToolBox does not silence the "searching device" buzz.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**The general set covers interval, buzzer and search.** `ff 10 ff` reboots; `ff 03` plus UINT16 seconds sets the reporting interval (`ff03b004` = 1200 s); `ff 3e` 00/01 disables or enables the buzzer; `ff 3d ff` stops the current buzzing; `ff 7f` 00/01 starts or stops the searching-device buzz and `ff 80` with two bytes sets its duration (60–64800 s, default 300). The alarm schedule is `ff 7e` with five bytes — enable, UINT16 interval in seconds, UINT16 times: `ff7e 01 5802 0300` is enabled, 600 s, 3 times.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**D2D: three commands and one caveat.** `ff 84` 00/01 enables the D2D controller. `ff 81` takes a status byte (00 no leak, 01 leak) and a function byte (00 LoRaWAN only, 01 D2D only, 03 D2D and LoRaWAN) — `ff81 01 03` sets leak status with both. `ff 83` takes the status and a two-byte command — `ff83 01 1001` sets the leak command to `0110`. The guide's prose example says the leak command is `1234`, a conflict. Caveat: the LoRa uplink only follows the D2D packet if it is enabled; otherwise the alarm never reaches the gateway.

**Decoding and platform integration.** **Decoding is two records and a state machine.** Handle `01 75` (battery %) and `03 00` (leak 01 / dry 00), and treat both edges — `030001` for the leak and the same record with `00` for the dismiss — as events. Preserve raw hex, de-duplicate confirmed retransmissions, and unit-test against the documented examples (`017563 030001`, `ff83 01 1001`). Milesight publishes decoders in the SensorDecoders repository and lists ChirpStack, The Things Network and AWS IoT as common platforms on the product page.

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

**Acceptance: a spoonful of water.** After joining, confirm the serial number in the basic-information packet, then wet both probes with a drop or a spoonful of water and confirm the buzzer sounds and `030001` arrives; dry the probes and confirm the dismiss. Record the probe position, mount method, reporting interval, alarm interval and count, buzzer state, D2D mapping and the band SKU `MIL-WS303-868M`. Test in the actual mounting position — a closed cabinet or a metal tray changes the radio, not the probe.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance.** Open the coin cover with a coin, fit a fresh CR2450 positive side up (single buzz confirms), and record the date and batch. Wipe scale, dust and lint from the probes and rear face with a dry cloth; check the tape has not lifted and that the probes point at the detection area. Export the alarm log before clearing it. Remember the buzzer pattern continues for five cycles and until the probes are dry, so a complaint of "still beeping after mopping" is usually wet probes, not a fault.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate and record.** State the model and SKU, guide revision (V1.0, 29 March 2023), firmware and hardware versions, DevEUI, gateway and network server, the last raw hex, the D2D configuration and whether LoRa Uplink is enabled. Milesight support: `iot.support@milesight.com`, support.milesight-iot.com, resource download centre. Workbook note: one row (116) at €60.57, no accessory rows; the product page's power-failure alarm tile is not in the guide or datasheet and is flagged on this page.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![WS303 minimum 0.5 mm water-level detection illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/high-sensitivity-detection.png)

_The datasheet quotes a trigger level of 0.5 mm on the product page; the installation guide asks for water covering both probes with a soaking length above 1.8 cm. Test the actual spot. Image: Milesight._ ![WS303 immediate leak-alert illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/immediate-alerts.png)

_A leak produces a local buzzer pattern and a LoRaWAN alarm uplink. The buzzer can be disabled, and stops on its own when the leak clears or on the ff3dff downlink. Image: Milesight._ ![WS303 D2D automatic valve shut-off illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/d2d-enabled-automatic-valve-shutoff.png)

_As a Milesight D2D controller the WS303 can command a UC300 or UC100 controller to close a valve without a gateway in the path; enable LoRa Uplink to keep the cloud informed. Image: Milesight._ ![WS303 LoRaWAN transmission illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/lorawan-wireless-transmission.png)

_In LoRaWAN mode the leakage status and battery level are reported on port 85. Milesight's generic range claim is up to 2 km urban and 15 km rural. Image: Milesight._ ![WS303 battery-life illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/up-to-5-years-operation.png)

_One 590 mAh CR2450 coin cell: around 5.7 years at one hour of leakage per week and 25 °C, rounded to "up to 5 years" in the feature list. Image: Milesight._ ![Milesight WS303 mini leak detector](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/compact-aesthetic-design.png)

_The 63 × 63 × 14 mm puck weighs 36.4 g with the cell. It sits flat on a surface or is taped to a wall or floor with the two probes facing the detection area. Image: Milesight._ ![WS303 IP67 protection illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/ip67-protection.png)

_IP67 covers the enclosure; the safety instructions still say the device is not suitable for deep water and that water ingress at the top will damage it. Image: Milesight._ ![WS303 gold-plated probe and stainless-steel screw detail](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part1/corrosion-resistant-structure.png)

_Gold-plated probes and stainless screws resist corrosion, but the installation guide excludes solvents, oils, fuels, strong acids and other corrosive liquids. Image: Milesight._ ![WS303 server-room and data-centre leak detection](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part2/server-room-data-center-water-leak-detection.png)

_Server rooms, data centres and equipment cabinets are the first application Milesight names: a leak needs to be caught before it reaches IT infrastructure. Image: Milesight._ ![WS303 restroom leak detection](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part2/water-leak-detection-for-smart-restroom.png)

_Smart restrooms use the IP67 body under sinks and cisterns. The device is one spot per unit, so several leakage points need several sensors. Image: Milesight._ ![WS303 broad platform compatibility diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws303/part4/broad-platform-compatibility.png)

_Milesight's integration graphic lists mainstream LoRaWAN network servers such as ChirpStack, The Things Network and AWS IoT; a payload decoder is published in the SensorDecoders repository. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                   | Link                                                                                              |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| WS303 product page                                | https://www.milesight.com/iot/product/lorawan-sensor/ws303                                        |
| WS303 datasheet                                   | https://resource.milesight.com/milesight/iot/document/ws303-datasheet-en.pdf                      |
| WS303 user guide (V1.0, 29 March 2023)            | https://resource.milesight.com/milesight/iot/document/ws303-user-guide-en.pdf                     |
| Water Leakage Detection Sensor Installation Guide | https://resource.milesight.com/milesight/iot/document/water-leakage-sensor-installation-guide.pdf |
| Milesight SensorDecoders                          | https://github.com/Milesight-IoT/SensorDecoders                                                   |

**Documented conflicts and gaps.**

1. **0.5 mm versus 1.8 cm.** The datasheet and product page state a trigger level of 0.5 mm; the installation guide states that water must cover both probes with a soaking length greater than 1.8 cm. The figures measure different geometry (depth versus wetted probe span) but a buyer should plan and test to the larger.
2. **Power-failure alarm claimed only on the product page.** The product page's feature tile "Power Failure Alarm — Built-in capacitor storage enables a power failure alarm, ensuring uninterrupted LoRaWAN leak detection even during unexpected outages" appears in neither the V1.0 user guide nor the datasheet. Do not specify the WS303 for that function without written confirmation from Milesight.
3. **D2D leak command, `1234` versus `0110`.** The guide's prose example says the device sends command `1234` on leak; its hex example `ff83 01 1001` sets the command to `0110`. Always decode the little-endian pair you actually write.
4. **"Up to 5 years" versus 5.7 years.** The feature list and overview round the life to 5 years; the specification table gives around 5.7 years for one hour of leakage per week at 25 °C, a laboratory estimate.
5. **One guide revision only.** The user guide is V1.0 dated 29 March 2023, with no later revision listed. Features added to the website since then have no guide text behind them.
6. **Buzzer disable scope.** The ToolBox buzzer setting disables the leakage alarm buzzer but, per the guide note, does not stop the buzzer of the "searching device" feature.
7. **Detectable liquids differ by source.** The installation guide limits the sensor to water, weak acid and weak base and excludes solvents, oils, fuels, strong acids and hazardous chemicals; the product-page FAQ describes it more broadly as detecting any conductive liquid. Site approvals should follow the narrower list.
8. **Serial number length.** WS303 uses the eight-byte `ff 16` serial number field (16 digits); the WS202, WS203 and WS301 use the six-byte `ff 08` field.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS201 fill level sensor](milesight-ws201-smart-fill-level-sensor.md) · [WS301 magnetic contact switch](milesight-ws301-magnetic-contact-switch.md) · [WS302 sound level sensor](milesight-ws302-sound-level-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
