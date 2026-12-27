---
description: >-
  Milesight WS558 smart light controller guide: 8-circuit LoRaWAN lighting
  control in LN (with energy metering) and Switch (passive contacts) variants,
  10 A per output and 16 A LN total, bit-mask switch
keywords:
  - Milesight WS558
  - WS558 smart light controller
  - WS558-LN
  - WS558-Switch
  - MIL-WS558-868M-LN
  - MIL-WS558-868M-SWITCH
  - WS558 datasheet
  - WS558 user guide
  - LoRaWAN light controller
  - 8 channel lighting control
  - WS558 payload decoder
  - WS558 downlink 08
  - WS558 overcurrent protection
  - smart lighting control
  - LoRaWAN multicast lighting
  - D2D delay off
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS558 Smart Light Controller: 8-Circuit LoRaWAN Lighting Control, WS558-LN vs WS558-Switch

{% hint style="info" %}
**The Milesight WS558 is an 8-circuit LoRaWAN smart light controller in two wiring variants: the WS558-LN with eight active outputs, line-and-neutral supply and electrical measurement, and the WS558-Switch with eight passive dry-contact switches and no metering. Both run at 100–240 VAC, 50–60 Hz, have eight local switch buttons and eight status LEDs, a reset button, NFC configuration, a USB Type-C configuration/console port, multicast, one delay task, overcurrent features, a Milesight D2D Agent and a fixed Class C LoRaWAN radio with an internal antenna.**
{% endhint %}

### What the WS558 is — LN and Switch variants on one controller platform

The WS558 controls up to eight independent lighting circuits from one wall- or DIN-rail-mounted enclosure. It is intended for offices, schools, hotels, shopping malls, warehouses, factories, hospitals and parking areas where a group of circuits must be switched together or separately by schedule, dashboard, multicast or a nearby sensor. The eight buttons below the eight LEDs let an installer test each circuit locally after wiring, before the device is joined to a gateway.

The model name covers two electrically different products. The **WS558-LN** is an active-output controller: it is supplied with live and neutral, switches the live feed to eight outputs, and measures voltage, current, power factor, active power and energy. The **WS558-Switch** contains eight passive switch contacts for installations where the lighting loop already has its own supply or where a neutral is not available at the controller. It has no electrical measurement. Ordering the wrong variant is the first and most expensive mistake in a WS558 project, because the wiring, protection and data model differ.

| Not this                                            | Consequence                                                                                                                                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| One product with identical terminals on both models | LN has 8 active outputs and metering; Switch has 8 passive switches and no measurement. Use the correct wiring diagram.                                                                    |
| A dimmer or DALI controller                         | Outputs are on or off; the WS558 has no phase-cut dimming, 0–10 V, DALI or tunable-white control.                                                                                          |
| A lighting circuit breaker                          | The controller switches circuits; the installation still needs correctly sized overcurrent and residual-current protection.                                                                |
| A power meter on the Switch variant                 | Electrical parameters exist only for WS558-LN. Switch uplinks carry switch status only.                                                                                                    |
| A device that decides schedules by itself           | The single delay task is one-shot. Recurring time-of-day schedules, occupancy logic and scenes belong in the network server, Milesight IoT Cloud/Development Platform or a D2D controller. |
| A D2D controller                                    | The D2D role is Agent only: it receives commands from a controller and supports on, off or inverse actions.                                                                                |
| A device for wet, dusty or hazardous locations      | ABS enclosure, −20 to +60 °C, ≤95 % RH non-condensing. It is not rated for outdoor, wash-down, flammable or explosive areas.                                                               |
| A battery-backed lighting controller                | Mains powered, with the chosen power-restore state. There is no battery and no emergency-lighting function.                                                                                |
| A device to wire live                               | Installation and maintenance require a qualified electrician and isolation of the upstream breaker; the guide includes a specific LN polarity warning.                                     |

### Order codes, packing and the two workbook rows

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries two WS558 rows at the same price. They are two variants of one product family and are documented on this one page:

| Workbook row | SKU                     | Listing                                                                                    | Price (snapshot) |
| ------------ | ----------------------- | ------------------------------------------------------------------------------------------ | ---------------- |
| 121          | `MIL-WS558-868M-LN`     | Milesight WS558-LN Smart Light Controller LN-Type with 8 Active Power Outputs              | €149.82          |
| 122          | `MIL-WS558-868M-SWITCH` | Milesight WS558-Switch Smart Light Controller Switch-Type with 8 Passive Switching Outputs | €149.82          |

The datasheet ordering section does not print a separate PN table in the extracted text; the two model columns are `WS558-LN` and `WS558-Switch`, and the workbook's `-868M-` stem adds the 868 MHz band. Confirm the band suffix and variant on the supplier order, because the two rows have the same price and a line-item mix-up will not be obvious from the invoice total.

| Item                          | WS558-LN                                                          | WS558-Switch                                                       |
| ----------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------ |
| Circuit type                  | LN type, 8 active outputs                                         | Switch type, 8 passive switches                                    |
| Input voltage                 | 100–240 VAC, 50–60 Hz                                             | 100–240 VAC, 50–60 Hz                                              |
| Capacitive and inductive load | Maximum 5 A per output, total 16 A                                | Maximum 5 A per switch                                             |
| Resistive load                | Maximum 10 A per output, total 16 A                               | Maximum 10 A per switch                                            |
| Electrical measurement        | Voltage, current, power factor, active power, consumption         | None — datasheet shows `-----`                                     |
| Radio                         | LoRaWAN and Milesight D2D, internal antenna                       | LoRaWAN and Milesight D2D, internal antenna                        |
| Bands                         | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4    | Same                                                               |
| TX power / sensitivity        | 16 dBm at 868 MHz, 22 dBm at 915 MHz, 19 dBm at 470 MHz; −137 dBm | Same                                                               |
| Network mode                  | OTAA/ABP, fixed Class C                                           | OTAA/ABP, fixed Class C                                            |
| Local interface               | 1 reset button, 8 switch buttons, 1 power LED, 8 status LEDs      | Same                                                               |
| Configuration                 | NFC, USB Type-C or downlink                                       | Same                                                               |
| Advanced functions            | Multicast, delay switch, overcurrent protection/alarm, D2D Agent  | Same feature list; metering-dependent functions follow LN hardware |
| Enclosure                     | Creamy-white ABS, 145 × 90 × 40 mm                                | Same                                                               |
| Weight                        | 274 g                                                             | 261.3 g                                                            |
| Installation                  | Wall mounting or DIN rail                                         | Wall mounting or DIN rail                                          |
| Temperature / humidity        | −20 to +60 °C, ≤95 % RH non-condensing                            | Same                                                               |
| Approvals                     | CE, FCC; RoHS                                                     | CE, FCC; RoHS                                                      |

The packing list for both variants is **1 × WS558 controller, 4 × wall mounting kits, 1 × quick guide and 1 × warranty card**. The DIN-rail clip uses a groove moulded into the back; no separate DIN rail is included. There is no USB cable or antenna in the list — the radio antenna is internal, and the installer supplies the USB Type-C cable for software configuration.

### Eight circuits, local buttons, LEDs and wiring

Every circuit has a switch button below its LED. The guide says all circuits and switches are **open with their LEDs off by default**. Pressing a button closes that circuit or switch and lights its LED; the connected lamp or load then has power. This local test is deliberately independent of LoRaWAN: after wiring, the electrician can prove each circuit before commissioning the radio, which makes it the first acceptance step.

The WS558-LN wiring diagram shows the incoming live and neutral, the eight switched outputs and the load returns. The guide adds a safety line specifically for this model: **do not reverse the Live (L) and Neutral (N) wires**. Reversing them is an electrical safety fault, not a configuration issue. The WS558-Switch wiring diagram shows eight passive contacts in the lighting loops, with no neutral supply to the controller outputs and no metering module. Use the wiring diagram for the exact variant and local colour code; do not infer terminal numbers from a generic eight-channel controller.

The front panel has a dedicated reset button alongside the eight switch buttons, with one power LED plus eight status LEDs. The LED beside a circuit shows whether that circuit is closed/energised. When the device is powered and joined, the status LEDs are also the quickest way to verify local switching without opening ToolBox. The reset button is separate from the switching buttons and is used for the more-than-10-second factory reset.

### Uplink payloads: basic information, switch status, metering and overcurrent alarm

The application port is 85 by default and multi-byte fields are little-endian. Basic information is sent when the device joins:

`ff0bff ff0101 ff166756c22186300001 ff090200 ff0a0101 ff0f02 ff2601`

| Field             | Channel / type | Bytes | Decoding                                                      |
| ----------------- | -------------- | ----- | ------------------------------------------------------------- |
| Power on          | `ff 0b`        | 1     | `ff` — device on                                              |
| Protocol version  | `ff 01`        | 1     | `01` = V1                                                     |
| Serial number     | `ff 16`        | 8     | `6756c22186300001` — 16 digits                                |
| Hardware version  | `ff 09`        | 2     | `0200` = V2.0                                                 |
| Software version  | `ff 0a`        | 2     | `0101` = V1.1                                                 |
| Device type       | `ff 0f`        | 1     | `02` = Class C; `00` Class A, `01` Class B, `03` Class C-to-B |
| Power consumption | `ff 26`        | 1     | `01` enabled, `00` disabled                                   |

The `ff 0f` device-type field is shared with some Milesight sensors but is absent from the WS50x, WS51x and WS52x basic-information tables in this batch. Include it in the WS558 decoder, mark it optional for the others, and do not treat `ff 0f 02` as a firmware-version field.

**Sensor Data Report.** The periodic interval is 20 minutes by default, range 1–1080 minutes. For the LN model the report contains the electrical block plus a two-byte switch status:

| Field             | Channel / type | Bytes | Encoding                                                         |
| ----------------- | -------------- | ----- | ---------------------------------------------------------------- |
| Voltage           | `03 74`        | 2     | UINT16 ÷ 10, V                                                   |
| Active power      | `04 80`        | 4     | UINT32, W                                                        |
| Power factor      | `05 81`        | 1     | UINT8, %                                                         |
| Power consumption | `06 83`        | 4     | UINT32, Wh                                                       |
| Total current     | `07 c9`        | 2     | UINT16, mA                                                       |
| Switch status     | `08 31`        | 2     | byte 1 always `00`; byte 2 is an 8-bit mask, 0 = close, 1 = open |

Worked LN periodic example:

`08310001 058164 07c90200 0374b208 068301000000 048001000000`

`08 31 00 01` reads byte 2 as `0000 0001`: **L1 open, L2–L8 close**. Remember that in this guide "close" means the circuit is closed/energised and "open" means the lamp is off. The remaining records decode as PF `64` = 100 %, current `02 00` = 2 mA, voltage `b2 08` = 222.6 V, consumption `01 00 00 00` = 1 Wh and active power `01 00 00 00` = 1 W.

**The WS558-Switch periodic report is only `08310001`.** It has no electrical records. A decoder that expects voltage or power records on every WS558 frame will either fail or invent zeros. Branch on the model or inspect which channel/type records are present.

**Status change report.** The device sends `08 31` when any switch changes. The guide's example `08310060` has byte 2 `60` = `0110 0000`, decoded as **L6 and L7 open, others close**. Because all eight bits are present in every report, the status record is a complete snapshot, not a delta. A platform can therefore replace its stored switch mask on each `08 31`, while keeping the frame event as the change trigger.

**Overcurrent alarm.** The guide states that when the LN model detects current above **13 A for more than 30 seconds**, all switches are reported close and an alarm package is uploaded. The example is:

`07c9413f 08310000`

`07 c9 41 3f` is `3f 41` = 16,193 mA = 16.193 A, and `08 31 00 00` has the switch mask `00` (all close). This text creates a safety-semantics conflict: elsewhere in the same guide `00` means close/energised, while a protection event would normally remove power. The threshold is also fixed in the guide with no documented configuration command. Until Milesight confirms the intended output action, treat the alarm frame as evidence that the controller saw overcurrent, do not rely on it to de-energise lighting, and keep circuit breakers as the protective device (see conflict notes).

### Downlink commands: bit-mask switching, general settings and the single delay task

**Switch control** uses channel `08` with two data bytes and no type byte:

| Byte   | Meaning                                                     |
| ------ | ----------------------------------------------------------- |
| Byte 1 | Per-switch control permission: 0 = not allowed, 1 = allowed |
| Byte 2 | Target state: 0 = close, 1 = open                           |

Worked examples:

| Command  | Decoding                                                                                        |
| -------- | ----------------------------------------------------------------------------------------------- |
| `082120` | byte 1 `21` = `0010 0001` → allow L1 and L6 only; byte 2 `20` = `0010 0000` → L1 close, L6 open |
| `08ff00` | byte 1 `ff` → all switches allowed; byte 2 `00` → all switches close                            |

This two-byte permission/state design is unusual. A command cannot change a channel whose bit is 0 in byte 1, even if the corresponding byte-2 bit requests a new state. To switch one circuit, set both the permission bit and the target-state bit for that circuit; to switch all eight, use `ff` in byte 1. The guide does not define a "toggle" command over LoRaWAN; inverse actions are described for D2D.

**General settings** use channel `ff`:

| Function                  | Channel / type | Bytes | Value                     |
| ------------------------- | -------------- | ----- | ------------------------- |
| Reboot                    | `ff 10`        | 1     | `ff`                      |
| Report interval           | `ff 03`        | 2     | UINT16, seconds           |
| Power consumption         | `ff 26`        | 1     | `00` disable, `01` enable |
| Reset power consumption   | `ff 27`        | 1     | `ff`                      |
| Enquire electrical status | `ff 28`        | 1     | `ff`                      |

Examples from the guide: `ff10ff` reboots, `ff03b004` sets 1200 s (20 minutes), `ff2600` disables collection/upload of consumption, and `ff27ff` resets the accumulator. The protocol table contains no overcurrent-threshold command, no LED command and no button-lock command, although the datasheet lists overcurrent protection/alarm as an advanced feature.

**Task settings.** `ff 32` adds a delay task and takes five data bytes: byte 1 `00`; bytes 2–3 delay in seconds, little-endian; byte 4 the per-switch control/permission mask; byte 5 the target-state mask. Only one task can be stored, and a later add overwrites it. `ff 23 00ff` deletes it.

| Command          | Meaning                                                                    |
| ---------------- | -------------------------------------------------------------------------- |
| `ff32003c002000` | after 60 s, close L6 (`20` in byte 4 permits L6; `00` in byte 5 closes it) |
| `ff2300ff`       | delete the delay task                                                      |

The delay-task type is `ff 32` on the WS558, not `ff 22` as on the wall switches and sockets. Reusing a family decoder without checking the model will silently send the wrong command.

### LoRaWAN radio, D2D agent, multicast and the delay-off use case

The WS558 is a fixed Class C end device with OTAA or ABP, default AppEUI `24E124C0002A0001`, port 85 and LoRaWAN 1.0.2/1.0.3. In Class C the RX2 window stays open between transmissions, so downlinks do not wait for an uplink. The basic-information `ff 0f 02` confirms Class C. The radio supports CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4, with 16 dBm at 868 MHz, 22 dBm at 915 MHz and 19 dBm at 470 MHz.

The supported-frequency input accepts channel indices on CN470, AU915 and US915: `1,40` for two channels, `1-40` for a range, `1-40,60` for a range plus one and `All`/`Null` for all/none. On US915 or AU915 with a Milesight gateway on default settings, the guide uses channel index 8–15. ADR, spreading factor, TX power and RX2 parameters complete the radio page; RX2 is also where the D2D agent listens.

**D2D Agent only.** Configure RX2 data rate and frequency, enable D2D, set the D2D key (default `5572404C696E6B4C6F52613230313823`) and define up to **16 command rules**. Each command is two bytes, `0x0000`–`0xffff`, with an action to turn outputs on, off or inverse. The guide's example is receiving `0001` and opening Output channel 2. The product page illustrates delay-off lighting: a WS202 PIR detects a person and sends a D2D command to the WS558 to close a lighting circuit, and the WS558's delay task turns it off after the interval. The D2D controller is the sensor or switch, not the WS558.

**Multicast.** The controller supports four multicast groups with the same default key stem as the other WS models (`…23` to `…26` for groups 1–4). Add the group on the network server with the same address and keys, ensure all members use the same application port, and send the switch-control bytes to the group. Multicast is one-way; the individual `08 31` uplinks remain the state feedback path. Use multicast for floor-wide or facade-wide scenes, not for per-room control where unicast confirmation matters.

### Electrical limits, overcurrent protection and the mains boundary

The two variants have different load rules. For the **WS558-LN**, each output is rated 10 A resistive or 5 A capacitive/inductive, with a **16 A total** limit for the controller. For the **WS558-Switch**, each passive switch is rated 10 A resistive or 5 A capacitive/inductive, with no total current figure printed in the datasheet. A dedicated circuit or group of circuits must stay inside both the per-channel and the variant total. The product page illustrates the resistive figure as approximately 2300 W and the capacitive/inductive figure as approximately 1150 W at 230 V; those are examples, not extra ratings.

Milesight's product page highlights overcurrent protection that shuts a circuit before damage, but the protocol guide gives one specific LN behaviour: current above 13 A for over 30 seconds triggers an alarm package with all switch bits at `00`. No threshold command is listed. Because `00` is defined as close/energised in the payload table, the alarm wording conflicts with the safety description. Treat the documented 13 A/30 s frame as an alarm indication and confirm the actual switching action with Milesight or a bench test before relying on the controller as a protective device. Keep a certified breaker upstream.

The LN model must be supplied with the correct live and neutral polarity; the guide's warning not to reverse L and N is a mandatory installation check. The Switch model's passive contacts still sit on mains wiring and require the same isolation, enclosure and electrician competence. Work with the upstream breaker off and locked, prove dead at every terminal, and re-energise only with the enclosure closed.

### Settings, power-restore behaviour and configuration choices

The general-settings page is short: reporting interval (default 20 minutes, range 1–1080 minutes), "The device returns to the power supply state" (all switches/outputs follow this choice when power returns), and change password. The protocol also exposes `ff 26` for consumption recording and `ff 27` to reset it. The guide does not put LED, button lock or overcurrent threshold in the general-settings table, so read the actual ToolBox pages for the installed firmware rather than assuming every datasheet feature has a visible toggle.

| Decision                    | Options                                       | What to record                                                          |
| --------------------------- | --------------------------------------------- | ----------------------------------------------------------------------- |
| Reporting interval          | 20 min default; 1–1080 min                    | Periodic interval and the reason for any change                         |
| Power-restore state         | Configured on or off for all switches/outputs | Intended state per circuit after an outage; prove with a planned outage |
| Power-consumption recording | Enable or disable via `ff 26`                 | Whether energy history is required and when it was reset                |
| D2D                         | Enable, RX2 settings, key, up to 16 rules     | Controller model, command map and rule owner                            |
| Multicast                   | Up to four groups                             | Group address, keys, port and scene purpose                             |
| Delay task                  | One slot; seconds plus permission/state masks | The single active task and its expiry                                   |
| Password                    | Change from `123456`                          | Who owns the credential                                                 |

For the LN variant, reset consumption after a known baseline and note the timestamp; `06 83` is an accumulator in Wh, not a per-interval delta. For the Switch variant, do not build electrical dashboards from fields the hardware never reports.

### Commissioning over NFC or USB Type-C

**NFC path.** Install Milesight ToolBox App on an NFC-capable phone, enable NFC, select NFC mode and hold the phone to the device. Read, edit, write, then read back. Change the password from `123456`, select OTAA or ABP, choose the band and channel index, set the reporting interval and power-restore state, and save. The WS558 draws its power from the lighting supply during commissioning, so isolate the lighting circuits or use the approved bench setup; the guide's USB warning makes the shock risk explicit.

**USB Type-C path.** Download ToolBox software from Milesight, connect the WS558 through the Type-C port and open ToolBox. Choose **General** as the device type and **USB** as the serial port, then enter the password. The guide warns: **do not touch the power interface, switches and other wiring while the USB port is connected, to avoid electric shock**. Use this path for bulk configuration, firmware upgrade or recovery when NFC is inconvenient. The Type-C port is for configuration and console, not for powering the controller.

Before joining, press the eight local buttons and confirm each LED and lamp follows. Then join the LoRaWAN network and verify the basic-information uplink, the `ff 0f 02` device type and a `08 31` status report. If the model is LN, verify voltage, current, power factor, active power and consumption against a clamp meter; if Switch, confirm that only `08 31` appears. Test one unicast switch command, one local button change, the power-restore state and, where used, one D2D rule and one multicast command. A factory reset is a more-than-10-second press of the reset button, or the reset action in ToolBox App/Software.

### Installation, deployment and case studies

The enclosure is 145 × 90 × 40 mm, creamy-white ABS, 274 g for LN and 261.3 g for Switch. It mounts on a wall with the four supplied wall mounting kits, or clips to a DIN rail using the groove on the back. Keep it away from large metal objects and electrical enclosures that shadow the internal antenna. The guide's installation chapter gives only the wall and DIN methods plus the general instruction to stay in gateway range and avoid metal; follow the local enclosure, cable gland and separation rules for mains wiring.

The product page names offices, schools, hospitals, shopping malls, warehouses, factories, hotels and parking garages. In an office or school, the WS558 fits a lighting distribution point where eight circuits serve zones, corridors or rooms; the LN variant adds circuit-level energy visibility, while the Switch variant fits existing switched loops. In hotels and public buildings, multicast and schedules handle floor-wide scenes, while local buttons remain available for maintenance. For heritage or retrofit sites, the passive Switch variant avoids changing the lighting circuit topology.

Milesight's published case studies give realistic scales rather than laboratory claims:

| Project                               | Documented use                                                                                                                                       |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dubai office buildings                | WS558, WS202 PIR/light sensors and UG56 gateways; lighting energy cut by 25 % within one month and 11,000 lighting hours saved per month             |
| Milesight headquarters green building | 352 sensors and 126 AI cameras; WS202 sends D2D to WS558 to switch stairway lights within 1 second, contributing to up to 45 % annual energy savings |
| Spain health centres                  | More than 100 LoRaWAN devices in a pilot; WS558 controls shared-area lighting and WS202 provides presence-based D2D activation                       |
| Swiss residential retrofit            | WT401, WS558 and UG65 control multiple independent underfloor heating loops without major renovation                                                 |

These are vendor-reported outcomes with different sensors, gateways, schedules and baseline assumptions. Use them to frame a pilot, not to guarantee a saving. Measure the existing load and hours, install one controller with a defined control policy, and compare like-for-like.

### Maintenance, firmware, backup and reset

Firmware upgrade is supported through ToolBox App and through ToolBox Software over USB. In the App only the Android version supports upgrade. Download firmware only from Milesight, keep the upstream breaker closed only when the procedure requires powered configuration, record the hardware/software version before and after, and retest all eight circuits.

Backup and restore are allowed only between the same model and frequency band. In the App, read the device, save the configuration as a template with Set Template, then go to Device > Template and write it to another unit; templates can be exported as JSON and deleted. In the Software, use Maintenance > Upgrade to export a template from one device and import it on the target. Keep templates as credentials because they contain keys, thresholds and D2D rules.

Factory reset is a press and hold of the reset button for more than 10 seconds until the LED blinks quickly, or the reset control in ToolBox App/Software. A reset removes join and configuration, so re-commission and re-join. The routine annual service is: press each circuit button, confirm each LED and lamp; send one unicast command; check the enclosure for heat or discolouration; compare LN readings with a clamp meter; verify the reporting interval, power-restore setting and delay task; and archive a fresh template. There is no battery or filter.

### Frequently asked questions

**How many lights can it control?** Up to eight independent circuits. Multiple bulbs can share a circuit if the total load stays inside the per-output and total limits. The product page's approximate figures are 2300 W resistive and 1150 W capacitive/inductive per output at 230 V, with 16 A total on the LN variant.

**What is the difference between WS558-LN and WS558-Switch?** LN has eight active outputs, needs live and neutral and measures electrical parameters. Switch has eight passive contacts and no measurement. The LN guide warns not to reverse live and neutral.

**Does the WS558-Switch report voltage or power?** No. Its periodic uplink is only `08 31` switch status.

**Can I use one WS558 to control all eight circuits from one command?** Yes. `08 ff 00` permits all eight and closes all; set the permission and state bits individually for partial control. Multicast can send the same command to many controllers.

**Does the WS558 act as a D2D controller?** No, D2D Agent only. It receives up to 16 two-byte commands from a controller and can map each to on, off or inverse.

**Can it run a schedule by itself?** It has one one-shot delay task (`ff 32`), not a recurring calendar. Recurring schedules and occupancy logic belong in the platform or controller.

**What happens after a power cut?** All outputs follow the configured "returns to the power supply state" choice. There is no battery and no emergency-lighting function.

**Why does the guide say all switches close on overcurrent?** That is the literal wording and the example ends in `08310000`, whose mask is all close/energised. This conflicts with the product page's "shuts the circuit" wording and is flagged below; confirm the action before relying on it.

**How do I configure without NFC?** Connect USB Type-C, use ToolBox Software, select General and the USB serial port, log in and configure. The guide warns not to touch live wiring while USB is connected.

### LoRaWAN Class C end-device architecture, mains switching and the data model

**One controller, two variants.** `WS558-868M-LN` (workbook row 121) has eight powered outputs and metering; `WS558-868M-SWITCH` (row 122) has eight passive switching contacts and no metering. Both share one datasheet and one V2.0 guide (July 2022), the same 145 × 90 × 40 mm ABS enclosure (274 g LN, 261.3 g Switch), eight buttons and eight LEDs. Both rows are covered by this single page.

**A LoRaWAN switch is a relay with a radio, not a meter that happens to switch.** A sensor wakes, samples, decides and sleeps; a mains switch does the opposite. It is powered continuously, listens continuously (Class C) and switches a relay or solid-state output on command from a button, a downlink, a multicast group or a peer device. The measurements it reports — voltage, current, power factor, active power, consumed energy — are a by-product of the switching circuit, taken at the load terminals. Treat the product as a remotely operated relay with monitoring: size it by contact rating, wiring and duty cycle, and treat the numbers it reports as consumption awareness rather than as a certified billing meter.

**`08 31` is a two-byte mask, not a code.** Byte 1 is always `00`; byte 2 is an 8-bit mask where 0 = close (energised) and 1 = open (off), so `08310001` is L1 open with L2–L8 close and `08310060` is L6 and L7 open. Every report is a complete snapshot. The LN adds the electrical block (`03 74`, `04 80`, `05 81`, `06 83`, `07 c9`); the Switch periodic report is `08310001` alone, so a decoder that expects watts on every frame will invent zeros.

| Layer             | What to verify                                                                       | Why it changes the result                                                                |
| ----------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Switching element | Relay type, number of gangs, SPST contacts, resistive and inductive rating           | A 10 A resistive rating is not 10 A of LED-driver inrush, and gang totals are shared     |
| Measurement       | Voltage, current, power factor, active power, consumption; typical and maximum error | ±3 % typical and ±5 % maximum is energy awareness, not a reference instrument            |
| Local control     | Button action, LED indicator, button lock, reset lock, delay task                    | A local press changes the load without the network; the status report is the only record |
| Uplink payload    | Channel/type pairs, bit masks for each gang or output, byte order                    | The status record differs by model: `08 29`, `08 70` or `08 31`                          |
| Downlink control  | Command bytes, fixed lengths, allowed-control mask, Class C receive timing           | A short or over-long command is ignored; a masked bit is not switched                    |
| Mains boundary    | Neutral requirement, wire cross-section, back box, breaker, overcurrent threshold    | The device sits on 100–250 VAC wiring; a wiring error is a shock and fire risk           |

**The WS mains family shares one LoRaWAN dialect.** Every model in this batch is a fixed Class C end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and selectable LoRaWAN 1.0.2 or 1.0.3. Confirmed uplinks are acknowledged by the network server and resent once when no ACK arrives, so duplicate payloads at the receiver are normal. Class C is the important difference from a battery sensor: the device keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a downlink without waiting for an uplink-triggered window. The price is continuous listening current, which is why the family is mains-fed. The RX2 data rate and RX2 frequency set in ToolBox must match what the network server uses for downlinks; they are also the channel a Milesight D2D receiver listens on. The WS558 additionally reports its device type as `ff 0f` with value `02` for Class C; the other models in this batch do not include that field in their basic-information table.

**Uplink packets are typed hex records.** Each record is a channel byte, a type byte and N data bytes, with multi-byte integers little-endian. Channel `ff` carries device management: `ff 0b` power-on, `ff 01` protocol version, `ff 09` hardware version, `ff 0a` software version and `ff 16` serial number (8 bytes, 16 digits); the WS51x adds `ff ff` for the TSL version and the WS558 adds `ff 0f` for the device type. Load state is reported on its own channel/type pair — `08 29` on the WS50x wall switch, `08 70` on the WS51x and WS52x sockets, and `08 31` on the WS558 — and the bit layout differs by model. The electrical values use the same pairs across all four families: `03 74` voltage, `04 80` active power, `05 81` power factor, `06 83` power consumption and `07 c9` total current. A shared decoder can therefore cover the measurement block of every model in this batch, but not the status byte.

**Basic information is the only packet with `ff 0f`.** `ff0bff ff0101 ff166756c22186300001 ff090200 ff0a0101 ff0f02 ff2601` decodes as hardware V2.0, software V1.1, serial 6756c22186300001, device type `ff 0f` = `02` (Class C) and power consumption `01`. The LN periodic example `08310001 058164 07c90200 0374b208 068301000000 048001000000` gives L1 open, PF 100 %, 2 mA, 222.6 V, 1 Wh and 1 W.

**Decode from bytes, not from names or assumptions.** The measurement block is uniform, so it is tempting to write one parser for everything. Do not extend that assumption to the status field. On the WS50x the status byte is a two-bit mask whose bit 1 exists only on the 2-gang WS502; on the WS51x and WS52x a single byte encodes four distinct events (close or open, by command or by button); on the WS558 the state is carried in the second byte of a two-byte record with the first byte always `00`. A decoder that reads the WS50x status as a boolean will silently miss the second gang, and one that reads the WS558 record as one byte will read the always-zero byte as "all off".

| Field             | Channel/type              | Encoding                   | Pitfall                                                                                         |
| ----------------- | ------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
| Voltage           | `03 74`                   | UINT16 ÷ 10, V             | `b2 08` is `08 b2` = 2226 → 222.6 V                                                             |
| Active power      | `04 80`                   | UINT32, W                  | listed in the table but omitted from some worked examples; do not assume the packet contains it |
| Power factor      | `05 81`                   | UINT8, %                   | `64` = 100 %, so the unit is one percent, not 0.1 %                                             |
| Power consumption | `06 83`                   | UINT32, Wh                 | `01 00 00 00` = 1 Wh = 0.001 kWh                                                                |
| Total current     | `07 c9`                   | UINT16, mA                 | `02 00` = 2 mA; the WS558 alarm example decodes `41 3f` as 16.193 A                             |
| Load status       | `08 29`, `08 70`, `08 31` | 1 or 2 bytes, mask or code | not interchangeable; use the per-model table on this page                                       |

**Status arrives in two shapes and both should be decoded.** A periodic report embeds the current state in the measurement packet; a status-change report is sent immediately when a button, a downlink, a task or the relay changes state, and on the WS50x it carries extra "changing" bits that mark which gang moved. A platform that decodes only the periodic packet shows the state up to one reporting interval late. Decode both, key the event on the status bytes, and de-duplicate the periodic copy against the change event that preceded it.

**Decoding and scaling rules.** The worked examples on this page are the unit tests for any decoder: feed the hex in and compare the decoded volts, watts, milliamps and watt-hours field by field. Handle unknown channel/type pairs by preserving the raw frame and logging it rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should decode identically on Milesight IoT Cloud, a third-party network server and a local decoder. Where a value is scaled, apply the divisor after assembling the little-endian integer, never to the individual bytes.

### Mains power, load ratings, protection and enclosure envelope

**Rating differs by variant.** LN: 10 A resistive or 5 A capacitive/inductive per output with a 16 A total for the controller. Switch: 10 A resistive or 5 A capacitive/inductive per switch, with no total printed in the datasheet — so treat each circuit as its own limit and do not extrapolate a total. The LN must be supplied with correct live and neutral polarity: the guide's warning not to reverse L and N is a mandatory installation check.

**The load is the specification.** A smart switch is bought for what it can carry, not for its radio. Milesight quotes separate resistive and inductive/capacitive ratings because the relay contact and the inrush behave differently: an incandescent or heater load is resistive, while LED drivers, drivers with capacitor input, motors, contactors and electronically ballasted luminaires present inrush current many times their steady value. The family also caps the total across gangs, so two 10 A circuits on one 2-gang switch are not allowed just because each gang alone would pass.

| Load question                  | What the official documents state                                                                                                                                                           | What it means on site                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Resistive rating               | WS50x 10 A per gang, total 10 A, max 1000 W per gang and 0–2000 W total; WS558 10 A per output (LN) or per switch (Switch type), total 16 A for the LN                                      | Sum the connected loads per gang and against the shared total                    |
| Inductive or capacitive rating | WS50x 5 A per gang, total 10 A; WS558 5 A per output (LN, total 16 A) or per switch                                                                                                         | LED fittings and motors belong in this column, not in the resistive column       |
| Socket rating                  | WS51x 16 A maximum (Type F or Type E, with safety door); WS52x by plug type from 10 A to 16 A                                                                                               | Never exceed the plug or socket type fitted, not the highest rating in the table |
| Neutral                        | WS50x is 3-wire, neutral required: the 2-wire variant listed in V1.1 of the guide was removed in V1.2 (January 2025)                                                                        | A switch box without a neutral cannot take a WS50x; check before ordering        |
| Overcurrent alarm              | WS51x and WS52x: `ff 24` enables an alarm and sets a current threshold in amps; WS558-LN closes all outputs and reports an alarm when current stays above 13 A for more than 30 s           | Set the threshold below the wiring's rating, not at the device maximum           |
| Overcurrent protection         | WS51x and WS52x: `ff 30` enables cutoff at a configured threshold; the guides add that even with the setting disabled the device cuts supply above rated current by 30 % and sends an alarm | Treat the hard cutoff as the last line of defence, not as the design limit       |

**No battery, but a mains-loss blind spot.** None of the wired models in this batch has an energy store, so none can report that mains has failed: when the supply goes, the device simply stops transmitting, and its silence looks identical to a radio or gateway fault. Of the five models only the WS523 has a documented power-outage alert (`ff 3f ff`, generated from a capacitor), and its guide restricts the feature to hardware version 1.2 and later. Plan mains-failure detection separately — on the gateway, on a UPS-backed controller, or on a sensor with its own battery — and do not read "last seen" as proof that the load is still energised.

**Thermal, enclosure and derating limits are indoor limits.** Every model in this batch is rated IP20 and indoor only, −20 to +60 °C with non-condensing humidity (0–95 % for the wall devices, 10–90 % for the WS523). Polycarbonate rated UL94 V0 is used for the WS50x, WS51x and WS52x enclosures; the WS558 uses creamy-white ABS. A relay dissipating heat inside a closed wall box runs hotter than the datasheet's ambient figure suggests, so do not fill a box with switches, keep the wires tidy and leave the ventilation the box was designed for. Mount away from metal objects and obstacles: the internal antenna sits behind the plastic, and a metal back box or a metal consumer unit will cost range.

**Overcurrent is an alarm, not a configured cutoff.** The guide states that when the LN detects current above 13 A for more than 30 seconds it reports all switches close and uploads `07c9413f 08310000` (16.193 A, mask `00`). No threshold command exists, and `00` elsewhere means close/energised, so the wording conflicts with the safety intent: treat the frame as an alarm and verify the output state on site. The protocol table has no overcurrent command for the Switch variant.

**Envelope.** 145 × 90 × 40 mm ABS enclosure, creamy white, IP20-class indoor equipment, wall mounting with four supplied kits or DIN rail on the rear groove. Keep it away from large metal objects and from the electrical enclosures that shadow its internal antenna. It is not a battery device: no mains-loss report exists, and the LN measures consumption but not a certified billing quantity.

**Isolation before anything else.** Milesight's safety instructions require installation and maintenance by a qualified service person in line with local electrical safety regulations, the breaker to be powered out during installation, no objects left inside the switch box and the device never modified. Switch the breaker off, lock or tag it, prove dead with a tester at the terminals you are about to touch, and work one conductor at a time. Re-energise only after the front panel is back on. A LoRaWAN switch is still a mains accessory: the radio does not reduce the voltage, the neutral requirement, the need for an earthed enclosure or the local rules on who may connect it.

### Commissioning: ToolBox over NFC (and USB on the WS558), LoRaWAN join and LED behaviour

**NFC from a phone, USB Type-C from a PC.** The phone path is ToolBox: Read, edit, Write, read back. The USB path uses the Windows ToolBox with the device type General and the serial port set to USB. The guide warns: do not touch the power interface, the switches or other wiring while the USB port is connected, to avoid electric shock. Set the reporting interval (default 20 minutes, 1–1080), the power-restore state and the password.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC and choose NFC as the mode. Hold the phone's antenna area against the device's NFC position, tap Read, and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit to a switch on 230 V wiring. Configure the unit before it is screwed into the wall box where practical, and verify the write after the front panel is back on.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template) and write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade runs from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during the evening lighting schedule, and never interrupt the phone's NFC link while a write or an upgrade is in progress.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Select the frequency band that matches the gateway, and on US915 or AU915 use channel indices 8–15 if the gateway is a Milesight gateway on its default settings. Check the channel index syntax if you type it by hand: `1,40` enables channels 1 and 40, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel and `Null` none (which would silence the device). With ADR enabled the network server sets spreading factor, bandwidth and TX power; with ADR disabled the device sends at the spreading factor you choose and the TX power is defined by the LoRa Alliance. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Radio and channel index.** Class C only, port 85, LoRaWAN 1.0.2 or 1.0.3, AppEUI `24E124C0002A0001`, bands CN470 through AS923-4 with 16/22/19 dBm at 868/915/470 MHz. Channel indices on CN470, AU915 and US915 take `1,40`, `1-40`, `1-40,60`, `All` and `Null`; a Milesight gateway on defaults uses 8–15. RX2 settings are also where the D2D agent listens, so set them before wiring the peer.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet, and remember that a Class C device that has lost its join is still powered and listening, so a silent switch usually means a join or band problem rather than a flat battery.

**Button, LED and factory reset.**

**Buttons, LEDs and reset.** Eight local buttons and eight LEDs let you prove every circuit before the controller is joined: press each button and watch the LED and the lamp. The general-settings page lists only the reporting interval, the power-restore state and the password — the guide does not put LED, button lock or overcurrent threshold there, so do not promise a site those controls.

**After power is restored.** A mains switch has one setting a battery sensor never needs: what the relays do when the supply comes back. The guide calls this "When Power is Restored" on the WS50x, WS51x and WS52x and "The device returns to the power supply state" on the WS558; in each case the outputs follow the configured choice rather than an assumed default. Decide the choice per site before deployment — a circuit that comes back on after an outage is expected for lighting but not for a heater or a machine — write the decision into the commissioning record, and prove it with one planned power cut while someone watches the load.

### Downlink control, Milesight D2D and platform integration

**Switch control is two bytes on channel `08`: permission then state.** Byte 1 allows the switch (bit set = allowed), byte 2 is the target (0 = close, 1 = open). `082120` allows L1 and L6 only and closes L1 while opening L6; `08ff00` allows all eight and closes them. A channel whose permission bit is 0 cannot change even if the state bit requests it. There is no documented toggle command.

**A Class C downlink does not wait for an uplink.** Unlike the battery sensors in earlier batches, this family keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a queued command without waiting for the next report. Two conditions still have to be met. The network server must know the device is Class C, or it will hold the command back until the next uplink; and the RX2 data rate and RX2 frequency in ToolBox must match the server's receive parameters for the region, because a Class C device listens on RX2 only. When a command appears to do nothing, check in this order: the device is joined and reporting, the server has the device class as C, the RX2 settings agree, the application port is 85, and the command length matches the table exactly. After a configuration downlink, read the device back in ToolBox, or watch the next uplink for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model, except the relay control commands, which use channel `08` with no type byte at all (WS50x, WS51x and WS52x) or with a two-byte payload after the channel (WS558). Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time it was sent and the observed result.

**General settings are small.** `ff 10 ff` reboot, `ff 03` plus UINT16 seconds for the interval (`ff03b004` = 1200 s), `ff 26` consumption recording, `ff 27 ff` reset the accumulator, `ff 28 ff` enquire electrical status. There is no LED, button-lock or overcurrent command in the table. The single delay task is `ff 32` — not the `ff 22` of the wall switches — `ff32003c002000` closes L6 after 60 s and `ff 23 00ff` deletes it.

**Decoding and platform integration.** **D2D agent, multicast, decode.** Enable D2D, match the key and RX2 settings, then map up to 16 two-byte commands — the guide's example is `0001` opening output 2, and the product page shows delay-off lighting driven by a WS202 PIR. Multicast takes four groups with the shared key stem. Decode `08 31` as a full snapshot, gate the electrical records on the LN variant, and treat `ff 0f 02` as device type rather than firmware.

| Integration decision | Recommended practice                                                            | Failure mode if skipped                                                     |
| -------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Device identity      | Key records by DevEUI or serial number, never by a mutable name                 | Duplicated or merged assets after a rename                                  |
| Port and payload     | Accept port 85 and decode by channel/type for the exact model and firmware      | Silent mis-scaling, for example a current read in amps instead of milliamps |
| Boot and join events | Treat basic information separately from load state                              | A rejoin counted as a switch event                                          |
| Retransmission       | De-duplicate on timestamp plus field set when confirmed uplinks repeat          | Inflated histories and false switch counts                                  |
| State model          | Store the command, the button press and the resulting status as separate events | An audit trail that cannot tell a remote command from a local press         |
| Retention and export | Keep raw hex alongside decoded values; define retention                         | Inability to replay a decoder fix over past data                            |
| Clock and time zone  | Normalise to UTC at ingest and display local time explicitly                    | Duty schedules and event logs that move by an hour at the clock change      |

**Decode defensively.** Preserve the raw frame, decode only fields present in the document for that model, and mark missing fields as missing rather than zero. Some values carry meaning only in combination: on the WS51x and WS52x a socket status of `11` means "open by button", not "open by command", and on the WS50x the change report sets a "changing" bit alongside the new state so that one event can report both gangs. A platform that flattens these bytes into a single on/off will lose the difference between a scheduled command and somebody pressing the wall button — the very difference most building audits ask for. Unit-test the decoder against the worked examples on this page before it meets a live device.

### Acceptance, maintenance, security and field support

**Acceptance: eight circuits, one at a time.** With the enclosure closed and the supply on, press each of the eight buttons and confirm the LED and the lamp; join the network and check `ff 0f 02`, the serial and the `08 31` report. Then send `082120` and `08ff00` and confirm the mask that comes back. On the LN, compare voltage, current and power against a clamp meter; on the Switch, confirm that only `08 31` arrives. Test one delay task and one planned breaker trip.

**Maintenance is inspection, firmware and the evidence trail.** There is no battery to replace in this batch, so the routine check is physical and electrical: confirm the load still switches from the button and from a downlink, compare the reported voltage and current against a clamp meter, look for discolouration or a warm terminal, check that the front panel and the wall box are secure, and confirm the reporting interval is still what the record says. Re-read the device in ToolBox once a year and archive the template. When firmware changes, record the version before and after, retest one unit, and note in the asset record that the payload layout was re-verified.

**Maintenance.** Operate every button, check terminals for heat or discolouration, confirm the reporting interval and power-restore choice, re-read the controller over NFC or USB, and archive the template. Reset the consumption accumulator after recording its baseline: `06 83` is an accumulator in Wh, not a per-interval delta. Keep the USB cable and the ToolBox password under the same change control as the controller itself.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys, multicast keys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Physical access matters as much as the keys: the button lock stops a passer-by from toggling the load or factory-resetting the device, and the reset lock stops accidental resets, but neither is a substitute for putting the device in a locked enclosure. Keep ToolBox and the firmware under a change process, download firmware only from Milesight, and avoid posting screenshots that show device EUIs, keys or live occupancy data in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result and the configuration screenshot will be resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port, command length, button lock, overcurrent threshold, RX2 settings, power-restore state — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the variant.** State the model and which order code it is — LN or Switch — hardware V2.0, firmware, serial, DevEUI, gateway, network server, the hex sent and the `08 31` bytes received, the load per circuit and the alarm frame if one arrived. Milesight lists `iot.support@milesight.com`, support.milesight-iot.com and a resource download centre. Record the variant in the asset register: a replacement of the wrong one changes which records exist.

**A handover record for the asset register.** Record the site and room, the circuit the device controls and its load type and rating, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, overcurrent alarm and protection thresholds, button lock and reset lock state, the power-restore setting, the RX2 and D2D settings if used, the mounting position, the installation date, the commissioning date, who owns the ToolBox password, the electrician who certified the wiring, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS558-LN smart light controller, LN type](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/smart-light-controller-ln.png)

_The WS558-LN has eight powered outputs and measures voltage, current, power factor, active power and energy. 145 × 90 × 40 mm, 274 g, creamy-white ABS. Image: Milesight._ ![Milesight WS558-Switch smart light controller, switch type](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/smart-light-controller-switch.png)

_The WS558-Switch exposes eight passive switching contacts and reports only the `08 31` switch mask — no electrical records. 261.3 g. Image: Milesight._ ![WS558 eight buttons and eight LED indicators](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/8-buttons-8-led-indicators.png)

_Each of the eight circuits has its own button and LED on the front panel, so the controller can be commissioned without a phone or a network. Image: Milesight._ ![WS558 wall mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/flexible-mounting-options-1.png)

_Wall mounting uses the four supplied mounting kits. Keep the enclosure clear of large metal objects: the antenna is internal. Image: Milesight._ ![WS558 DIN rail mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/flexible-mounting-options-2.png)

_The groove on the back clips to a DIN rail. The guide gives both the wall and the DIN method and no others. Image: Milesight._ ![WS558 NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part4/nfc-configuration.png)

_ToolBox over NFC reads and writes the controller; the USB Type-C port with the Windows ToolBox adds bulk configuration, firmware upgrade and recovery. Image: Milesight._ ![WS558 overcurrent protection](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part1/overcurrent-protection.png)

_The guide documents an LN alarm when current stays above 13 A for more than 30 seconds: `07c9413f 08310000`. There is no threshold command. Image: Milesight._ ![WS558 multicast group control](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part1/multicast-group-control.png)

_Four multicast groups can be configured so one downlink switches many controllers for a scene. The unicast `08 31` reports remain the state feedback. Image: Milesight._ ![WS558 delay-off control with Milesight D2D](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part1/delay-off-control-milesight-d2d.png)

_As a D2D agent the controller takes up to 16 two-byte command rules — for example a WS202 PIR sending a command that switches a circuit and a second that starts the delay-off. Image: Milesight._ ![WS558-LN lighting energy measurement](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part2/measure-lighting-energy-consumption-greater-visibility.png)

_Only the LN variant reports `03 74`, `04 80`, `05 81`, `06 83` and `07 c9`; the Switch variant's periodic report is just `08310001`. Image: Milesight._ ![WS558 smart lighting control in Dubai office buildings](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws558/part6/smart-lighting-control-dubai-office-buildings.png)

_Milesight's published case studies show the controller at lighting distribution points in offices, schools and hotels. Image: Milesight._ ![Milesight WS558 smart light controller](https://www.milesight.com/static/og/en/iot/product/lorawan-sensor/lorawan-smart-light-controller-ws558.png)

_One model, two order codes: `WS558-868M-LN` and `WS558-868M-SWITCH` in the workbook snapshot, rows 121 and 122. Image: Milesight._

### Official downloads and reference conflicts

| Official source                       | Link                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| WS558 product page                    | https://www.milesight.com/iot/product/lorawan-sensor/ws558                    |
| WS558 datasheet (LN and Switch)       | https://resource.milesight.com/milesight/iot/document/ws558-datasheet-en.pdf  |
| WS558 user guide (V2.0, 20 July 2022) | https://resource.milesight.com/milesight/iot/document/ws558-user-guide-en.pdf |
| Milesight SensorDecoders              | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Two workbook rows, one page.** Rows 121 and 122 are the LN and Switch variants of the same WS558 family, at the same price; the datasheet covers both in one document.
2. **Overcurrent wording conflicts with the bit definition.** The guide says an LN overcurrent event closes all switches and the example byte is `00`; elsewhere `00` means close/energised. The product page says overcurrent shuts the circuit. Confirm the actual output state before treating this as protection.
3. **Overcurrent threshold is not in the protocol.** The guide gives 13 A for more than 30 seconds but lists no configurable threshold or enable/disable downlink, unlike the WS51x and WS52x.
4. **General settings omit several advertised controls.** The datasheet lists overcurrent protection/alarm and eight LEDs/buttons, but the General Settings table documents only reporting interval, power-restore behaviour and password; `ff 26` exists in the downlink table. Inspect the installed firmware's ToolBox page.
5. **Only one guide revision exists.** The user guide is V2.0 dated 20 July 2022; features, wording and firmware may have moved since. Verify the installed firmware and current product page.
6. **No dated PN suffix in the datasheet extract.** The workbook uses `MIL-WS558-868M-LN` and `-SWITCH`; the datasheet columns are `WS558-LN` and `WS558-Switch`. Confirm the exact regional order code with Milesight.
7. **Power-consumption reset description is sparse.** `ff 27 ff` is described as "Reserved" in the value column even though the function title says reset power consumption. Use the function title and verify the result.
8. **WS558-LN needs live/neutral polarity.** The guide warns not to reverse L and N; this is a safety requirement, not a preference.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS501 1-gang wall switch](milesight-ws501-smart-wall-switch.md) · [WS523 smart portable socket](milesight-ws523-portable-socket.md) · [WS513 in-wall smart socket](milesight-ws513-in-wall-smart-socket.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
