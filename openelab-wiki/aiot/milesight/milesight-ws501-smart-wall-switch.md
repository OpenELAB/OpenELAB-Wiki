---
description: >-
  Milesight WS501 smart wall switch guide: 1-gang LoRaWAN relay, 10 A resistive
  and 5 A inductive per gang, 1000 W, voltage, current, power and energy
  metering, 86 and 120 type formats, 3-wire neutral r
keywords:
  - Milesight WS501
  - WS501 smart wall switch
  - MIL-WS501-868-3W-W11-EU
  - WS501 datasheet
  - WS501 user guide
  - WS50x wall switch
  - LoRaWAN wall switch
  - smart light switch LoRaWAN
  - WS501 payload decoder
  - WS501 downlink
  - WS501 power measurement
  - WS501 3-wire neutral
  - Class C LoRaWAN switch
  - WS502 2-gang
  - WS50x 86 type
  - smart wall switch installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS501 Smart Wall Switch: 1-Gang LoRaWAN Relay Control, Power Measurement, Payloads and Ins

{% hint style="info" %}
**The Milesight WS501 is a 3-wire, 1-gang LoRaWAN wall switch that replaces an ordinary light switch and adds remote control, electrical measurement and local button operation. One SPST relay switches up to 10 A resistive (5 A inductive), 1000 W on the gang and 0–2000 W total; the device measures voltage, current, power factor, active power and energy to ±3 % typical and ±5 % maximum accuracy; and it is a fixed Class C LoRaWAN end device configured over NFC in Milesight ToolBox, with an internal antenna, an IP20 polycarbonate enclosure and a −20 to +60 °C rating for indoor wall mounting.**
{% endhint %}

### What the WS501 is — and what it is not

The WS501 is the 1-gang member of the Milesight WS50x smart wall switch family. It is shaped like a conventional wall switch — 86 × 86 mm in the 86 type, 118 × 72 mm in the 120 type — and is installed in the wall box in place of the existing switch, wired between the live feed, the neutral and the switched live to the lamp or appliance. Milesight positions it for homes, offices, hotels and museums: places where a light or a small appliance needs to be switched by hand and also by schedule, by a dashboard, by another Milesight sensor or by a second wall switch through Milesight D2D.

It is a relay with a radio, and the limits are as important as the features.

| Not this                               | Consequence                                                                                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A dimmer or a tunable-white controller | The output is a single SPST relay: on or off. There is no phase-cut dimming, 0–10 V or DALI control in the wiring or in the payload.                                     |
| A 2-wire switch that steals its supply | WS50x is 3-wire and neutral is required. Guide V1.1 added a 2-wire model and V1.2 (22 January 2025) removed it again, so a box without a neutral needs another solution. |
| A 16 A appliance switch                | 10 A resistive per gang, 5 A inductive per gang, total 10 A; rated load 1000 W per gang and 0–2000 W total.                                                              |
| An energy meter                        | ±3 % typical and ±5 % maximum accuracy is consumption awareness for dashboards and schedules, not a billing instrument.                                                  |
| A standalone device                    | It is a LoRaWAN end device needing a gateway and network server, or a Milesight D2D controller if gateway-free control is the requirement.                               |
| An outdoor or bathroom device          | IP20, indoor only, −20 to +60 °C, 0–95 % RH non-condensing: no protection against water jets, condensation or dust ingress.                                              |
| A 2-gang switch in the 120 type        | The 120 type is 1-gang only. The 2-gang model is the WS502, and it exists in the 86 mm format only.                                                                      |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one row for the WS501:

| Workbook row | SKU                       | Listing                                          | Price (snapshot) |
| ------------ | ------------------------- | ------------------------------------------------ | ---------------- |
| 117          | `MIL-WS501-868-3W-W11-EU` | Milesight WS501 LoRaWAN 1-Gang Smart Wall Switch | €64.14           |

The retailer SKU ends in the Milesight part number: `3W` for the three-wire (neutral-required) circuit, `W11-EU` for the 1-gang 86 mm square-pattress-box version. The official ordering table lists two WS501 part numbers — `WS501 3W-W11-EU` for the 86 mm square pattress box and `WS501 3W-W12-US` for the 118/120 square pattress box — and one 2-gang line, `WS502`, for the 86 mm box. Note that the datasheet's ordering table does not print a separate part number for the WS502 while the user guide's applicability table gives `WS502 (PN: 3W-W11-EU)`; confirm the exact part number with the supplier before ordering the 2-gang unit.

The packing list is fixed by the guide: **1 × WS50x wall switch, 2 × mounting screws, 1 × quick guide, 1 × warranty card**. There is no wall box, no wire and no external antenna in the box — the antenna is internal and the wall box is whatever the building already has.

| Item                     | Documented value                                                                                                                         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Circuit                  | 3-wire (neutral required), SPST relay, 1 gang                                                                                            |
| Input voltage            | 100–250 VAC, 50–60 Hz                                                                                                                    |
| Maximum current          | Inductive 5 A per gang (total 10 A); resistive 10 A per gang (total 10 A)                                                                |
| Rated load               | Maximum 1000 W per gang; total 0–2000 W                                                                                                  |
| Measurement              | Voltage (VAC), current (mA), power factor (%), active power (W), power consumption (kWh); ±3 % typical, ±5 % maximum (±1 % customizable) |
| Radio                    | LoRaWAN and Milesight D2D, internal antenna, OTAA/ABP, Class C fixed                                                                     |
| Frequency bands          | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4                                                      |
| TX power and sensitivity | 16 dBm (868 MHz), 22 dBm (915 MHz), 19 dBm (470 MHz); −137 dBm                                                                           |
| Configuration            | Mobile app via NFC or downlink; local press or remote control                                                                            |
| Advanced features        | Delay switch, switch lock, overcurrent protection, multicast, Milesight D2D Agent, Milesight D2D Controller                              |
| Indicator                | Ice-blue switch indicator built into the button                                                                                          |
| Enclosure and weight     | 86 type 86 × 86 × 40 mm, 94 g (1-gang); 120 type 118 × 72 × 46.9 mm, 100.4 g; polycarbonate UL94 V0, white                               |
| Protection and climate   | IP20; −20 to +60 °C; 0–95 % RH non-condensing; wall mounting                                                                             |
| Approvals                | CE, FCC; RoHS                                                                                                                            |

The band is a firmware setting matched to the radio hardware, not a menu you can change freely: confirm that the ordered 868 MHz unit, the label, the ToolBox reading, the gateway and the network server all agree on the same frequency plan before installation. The 868 MHz SKU in the workbook corresponds to an EU868-class unit; the datasheet band list is much wider than the single SKU sold.

### Relay output, local control and electrical measurement

Inside the WS501 is one relay and one measurement circuit. When the relay closes, the load is connected to the live feed through the switch; the same current path carries the shunt and divider that feed the metering. Everything the device reports about power comes from that path, which is why the measurement channels only make sense when the switch is on — and why the guides note that active power reads 0 W while the socket or relay is off.

**Local control.** Pressing the front button toggles the relay. The built-in ice-blue indicator lights the button so the switch can be found in a dark corridor, and its behaviour is a setting: `ff 2f 00` turns the indicator off, `01` lights it when the button is off (a locator lamp), and `02` lights it when the button is on (a state lamp). Disabling the indicator does not affect the blink pattern that confirms a factory reset. The indicator setting is a display preference, not a load control: changing it never changes the relay state.

**What is measured and how it is reported.** Five quantities travel in every periodic report: voltage on `03 74` (UINT16 ÷ 10, volts), active power on `04 80` (UINT32, watts), power factor on `05 81` (UINT8, per cent), accumulated power consumption on `06 83` (UINT32, Wh) and total current on `07 c9` (UINT16, milliamps). The consumption register is an accumulator, not an instantaneous value: it rises for as long as the load draws current and can be paused and cleared. Milesight states ±3 % typical and ±5 % maximum error with ±1 % available as a factory customisation, so the numbers are good enough to see that a lamp was left on for six hours and not good enough to invoice a tenant.

**Power consumption bookkeeping.** The accumulator has three controls: the `ff 26` setting or its ToolBox equivalent enables or disables recording, `ff 27 ff` resets the count to zero, and `ff 28 ff` requests an immediate electrical-status uplink. A reset does not switch the relay. Decide a policy before deployment — reset on the first of the month, keep the register as a lifetime counter, or record deltas at the platform — because a platform that sums the accumulator as if it were a per-interval value will over-count by orders of magnitude.

**The overcurrent feature on the WS50x is not a documented command.** The datasheet lists overcurrent protection among the advanced features, but the WS50x user guide's uplink and downlink tables contain no overcurrent threshold command — the `ff 24` alarm and `ff 30` protection commands exist in the WS51x and WS52x socket guides and the WS558 has its own automatic cutoff. For a WS501, design the circuit breaker and the load selection correctly rather than relying on a firmware threshold you cannot set through the documented interface; see the source-conflict notes at the end of this page.

### Uplink payloads: basic information, periodic report and switch change report

**Basic information** is sent whenever the device joins the network. The documented example is:

`ff0bff ff0101 ff090100 ff0a0101 ff166771c21070911328`

| Field            | Channel / type | Bytes | Example decoding               |
| ---------------- | -------------- | ----- | ------------------------------ |
| Power on         | `ff 0b`        | 1     | `ff` — the device is on        |
| Protocol version | `ff 01`        | 1     | `01` = V1                      |
| Hardware version | `ff 09`        | 2     | `0100` = V1.0                  |
| Software version | `ff 0a`        | 2     | `0101` = V1.1                  |
| Serial number    | `ff 16`        | 8     | `6771c21070911328` — 16 digits |

The WS50x basic-information packet has no device-type field: unlike the WS558, this guide does not list `ff 0f`, because Class C is the only mode the hardware offers.

**Periodic report** (default every 20 minutes, range 1–1080 minutes):

| Field             | Channel / type | Bytes | Encoding                                                            |
| ----------------- | -------------- | ----- | ------------------------------------------------------------------- |
| Voltage           | `03 74`        | 2     | UINT16 ÷ 10, V                                                      |
| Active power      | `04 80`        | 4     | UINT32, W                                                           |
| Power factor      | `05 81`        | 1     | UINT8, %                                                            |
| Power consumption | `06 83`        | 4     | UINT32, Wh                                                          |
| Total current     | `07 c9`        | 2     | UINT16, mA                                                          |
| Switch status     | `08 29`        | 1     | Bit 0 = L1 (0 off, 1 on); bit 1 = L2, WS502 only; bits 2–7 = 000000 |

Worked example: `082903 058164 07c90200 0374b208 068301000000 048001000000`.

| Record  | Bytes         | Decoding                                                                                 |
| ------- | ------------- | ---------------------------------------------------------------------------------------- |
| `08 29` | `03`          | `0000 0011` → switch 1 and switch 2 on (a WS502; on a 1-gang WS501 bit 1 does not exist) |
| `05 81` | `64`          | power factor 100 %                                                                       |
| `07 c9` | `02 00`       | `00 02` = 2 mA                                                                           |
| `03 74` | `b2 08`       | `08 b2` = 2226 → 222.6 V                                                                 |
| `06 83` | `01 00 00 00` | `00 00 00 01` = 1 Wh = 0.001 kWh                                                         |

Note that the paragraph of this worked example omits the `04 80` active-power record even though the table lists it; the example from the WS51x and WS52x guides includes `048001000000` (1 W). Treat the table as the field list and the example as a byte-order illustration, not as a guarantee that an active-power record is absent.

**Switch change report.** The device sends a status packet immediately when a relay changes state:

| Field         | Channel / type | Bytes | Encoding                                                                                                                                            |
| ------------- | -------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Switch status | `08 29`        | 1     | Bit 0 = L1 state; bit 1 = L2 state (WS502 only); bits 2–3 reserved; bit 4 = changing status of L1; bit 5 = changing status of L2; bits 6–7 reserved |

The documented example is `082913`: `13` = `0001 0011` reads as L1 changes to on and L2 remains on. This is the record that tells a platform a change has just happened — a local button press, a downlink, a delay task or a D2D command all end in it — while the periodic report merely repeats the steady state.

### Downlink commands: switch control, intervals, tasks and locks

All downlink commands use application port 85. Relay control uses channel `08` with no type byte: two bytes, the command and `ff`.

| Purpose              | Command    | Bytes | Notes                                                                          |
| -------------------- | ---------- | ----- | ------------------------------------------------------------------------------ |
| Switch off L1        | `08 10 ff` | 2     | Example: `0810ff`                                                              |
| Switch on L1         | `08 11 ff` | 2     |                                                                                |
| Switch off L2        | `08 20 ff` | 2     | WS502 only                                                                     |
| Switch on L2         | `08 22 ff` | 2     | WS502 only; the guide prints `22`, not the `21` a symmetric code would suggest |
| Switch off L1 and L2 | `08 30 ff` | 2     | WS502 only                                                                     |
| Switch on L1 and L2  | `08 33 ff` | 2     | WS502 only                                                                     |

| Purpose                   | Command            | Bytes | Notes                                                         |
| ------------------------- | ------------------ | ----- | ------------------------------------------------------------- |
| Reboot                    | `ff 10 ff`         | 1     | Device restarts and rejoins                                   |
| Reporting interval        | `ff 03` + UINT16 s | 2     | `ff03b004` = `04b0` = 1200 s = 20 min                         |
| Button on/off lock        | `ff 25` + 2 bytes  | 2     | `0080` disables button on/off, `0000` enables it              |
| Power consumption record  | `ff 26` + 1 byte   | 1     | `00` disable, `01` enable                                     |
| Reset power consumption   | `ff 27 ff`         | 1     | Clears the accumulator                                        |
| Enquire electrical status | `ff 28 ff`         | 1     | Triggers an immediate electrical-status uplink                |
| LED indicator             | `ff 2f` + 1 byte   | 1     | `00` disable, `01` on when button off, `02` on when button on |
| Button reset lock         | `ff 5e` + 1 byte   | 1     | `00` enable reset via button, `01` disable reset via button   |

**Delay tasks.** One task at a time, added with `ff 22` and deleted with `ff 23 00ff`. The payload is five bytes in total: channel and type, a first data byte of `00`, a 16-bit delay in seconds (little-endian) and a final byte using the same switch codes as the `08` command (`10` off L1, `11` on L1, `20` off L2, `22` on L2, `30` off both, `33` on both). Adding a second task overwrites the first. The guide's worked example is "switch on L1 after 1 minute": the table gives `ff 22 00 3c 00 11`, while the prose line prints `0f22 003c0011` — a typographical error for `ff22`.

**Reading a switch-change packet as an audit trail.** A change report cannot by itself say what caused it. If the platform needs to distinguish a remote command from a wall press, log the downlink it sent with a timestamp and correlate: a change within a few seconds of a queued downlink is remote; a change with no command outstanding is local or a D2D peer; a change matching a delay task is the task. The WS50x `08 29` change report does not carry a "by button" or "by command" flag — that distinction exists only in the WS51x/WS52x socket status codes.

### LoRaWAN radio, network settings and the D2D role

The WS50x radio is a fixed Class C LoRaWAN end device: no Class A mode, no Class B mode, no duty-cycled sleep. It joins by OTAA or ABP (OTAA is required for Milesight IoT Cloud and the Milesight Development Platform), uses the default AppEUI `24E124C0002A0001` and application port 85, and offers LoRaWAN 1.0.2 or 1.0.3. The default AppKey for OTAA is the Device EUI repeated twice — for example `24e124123456789024e1241234567890` — on units shipped since Q4 2025; earlier units default to `5572404C696E6B4C6F52613230313823`, which is also the default NwkSKey and AppSKey in ABP, with the DevAddr taken from digits 5–12 of the serial number. Rejoin mode exists in OTAA only: with a reporting interval of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval and rejoins if there is no answer; above 35 minutes it checks every reporting interval. The number of packets actually sent is the configured value plus one.

Channel selection matters on the 470/915 plans: for CN470, US915 and AU915 the guide asks for a comma-separated channel index list (`1,40`; `1-40`; `1-40,60`; `All`; `Null`), and on a Milesight gateway with default settings the US915 and AU915 channel index should be `8-15`. ADR lets the network server choose spreading factor, bandwidth and TX power; with ADR off the device transmits at the spreading factor you set. RX2 data rate and RX2 frequency are the receive channel for downlinks and for D2D — keep them aligned with the network server and, if D2D is used, with the peer device.

**Multicast.** The device joins up to four multicast groups for bulk control. The guide's default group keys are `5572404C696E6B4C6F52613230313823`, `…1824`, `…1825` and `…1826` for groups 1–4, with an 8-digit multicast address per group. On a Milesight gateway the group is created under Network Server > Multicast Groups and the command is sent from the Packets page to the group address; every member's application port must match. Multicast is the right tool for "all corridor lights off at 22:00" — one downlink to many switches — whereas a per-device command is the right tool for individual control.

**Milesight D2D: this model is both controller and agent.** That is a difference from the WS51x, WS52x and WS558 of this batch, which are agents only. As a controller, a WS501 can send a 2-byte hexadecimal command (0x0000–0xffff) to other Milesight D2D devices when its button is pressed, using the RX2 data rate and frequency and the shared D2D key (default `5572404C696E6B4C6F52613230313823`). Two options change what happens next: enabling Button Status includes the button state in the D2D packet (the documented basis for dual-control wiring), and enabling LoRa Uplink also sends a LoRaWAN uplink after the D2D packet. Milesight warns against pressing the button rapidly, because the button is sampled before the D2D packet has finished transmitting. As an agent, the WS501 accepts up to 16 control commands, each mapped to an action such as on, off or inverse. The dual-control example in guide V1.3 is a WS50x pair: switch 1 as controller, switch 2 as agent on the same command with the action set to inverse, both on the same RX2 settings and D2D key.

### Mains power, load ratings and environmental limits

The WS501 is fed from the circuit it switches. It requires a neutral conductor in the wall box — 3-wire wiring: live in, neutral, switched live to the load — and it does not work on a two-wire (live and switched live only) loop, a topology that is common in older lighting circuits. Guide V1.1 briefly listed a 2-wire variant; V1.2 removed it, so any supplier listing that still describes a 2-wire WS50x is describing a discontinued configuration.

| Load type                                                 | Per gang         | Total          |
| --------------------------------------------------------- | ---------------- | -------------- |
| Resistive (incandescent, heaters)                         | 10 A, max 1000 W | 10 A, 0–2000 W |
| Inductive or capacitive (LED drivers, motors, contactors) | 5 A              | 10 A           |

The total is the second constraint and the one that surprises: on a 1-gang WS501 the per-gang and total ratings coincide, but the same relay is inside the 2-gang WS502 where the two gangs share the 10 A total. On any WS50x, an inductive load is limited to 5 A per gang even though 10 A is printed on the front of the datasheet. Milesight does not publish a relay endurance figure (mechanical or electrical cycle life) in the WS50x datasheet — if the duty cycle matters, for example a circuit switched many times an hour by a schedule, ask Milesight before committing.

**Environment.** IP20, indoor, −20 to +60 °C, 0–95 % RH non-condensing, polycarbonate rated UL94 V0 in white. Do not install where condensation can form, near naked flames or heat sources, in a dusty environment, or where the device will be subject to physical shocks or strong vibration. The guide adds that the device must not be modified, the circuit breaker must be off during installation and no object may be left inside the switch box.

### Settings, thresholds and power-restore behaviour

The WS50x general settings page gathers the parameters that are not part of the LoRaWAN block:

| Setting                | Documented behaviour                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| Reporting interval     | Period for the periodic report; default 20 minutes, range 1–1080 minutes                                   |
| LED indicator          | Enables or disables the light in the switch button; does not affect the reset blink                        |
| Power consumption      | Enables recording of the consumption accumulator; disabling stops the value updating                       |
| When power is restored | The state the output takes when the supply returns after an interruption                                   |
| Button lock            | When enabled, all switch buttons are blocked from turning the load on or off and from resetting the device |
| Change password        | Changes the ToolBox password used to write this device                                                     |

The **power-restore setting** deserves a decision rather than a default. A corridor light that returns to "on" after an outage is usually wanted; a heater or a machine that restarts by itself is not. The guide describes the parameter but does not print the option names in the text, so read the choices in ToolBox and confirm the behaviour with a planned power cut. Note also that the guide's button lock wording says all switch buttons are blocked from turning on/off **and** from factory reset when the lock is enabled — the separate `ff 5e` reset lock gives finer control through downlink.

### Network commissioning with NFC ToolBox

1. Download and install **Milesight ToolBox** from Google Play or the App Store on an NFC-capable phone, enable NFC, and select NFC as the default mode.
2. Hold the phone's NFC area to the switch, tap Read, and confirm that the device information, data and settings load. Take the phone case off and move the phone away and back if the read fails.
3. In **Network**, choose OTAA (mandatory for Milesight IoT Cloud) or ABP, the frequency band of the gateway, and — for US915 or AU915 on a Milesight gateway — the channel index `8-15`.
4. In **General**, set the reporting interval, LED indicator, power consumption recording, power-restore state and button lock, and change the password from `123456`.
5. Write, then read the device again to confirm the values took. Firmware upgrade and template operations are also in ToolBox; only the Android version supports the upgrade.
6. Complete the wiring with the breaker off, refit the front panel, re-energise, and confirm the basic-information packet and a switch-change report on the network server.

### Deployment, installation and site layout

The guide's installation steps are short: shut the circuit off and remove the old switch; open the front panel of the WS50x; connect the corresponding wires; fix the switch to the box with the mounting screws; fix the front panel back on the device.

* **Neutral in the box.** Confirm a neutral conductor is present before ordering. A lighting box with only live and switched live cannot power a 3-wire WS50x.
* **Box size and depth.** The 86 × 86 × 40 mm body needs a standard 86 mm square pattress box with enough depth for the device plus the folded conductors; the 120 type fits the 118/120 square box.
* **Radio placement.** Keep the switch away from metal objects and obstacles, and within range of a LoRaWAN gateway. A metal back box, a metal consumer unit or a steel stud can cost more range than distance does.
* **Load check.** Add up the load per gang in the correct column: resistive or inductive/capacitive, and within the total. LED lamps on a dimmer-less switch are an inductive/capacitive load.
* **Site checklist.** Record the circuit, the room, the lamp or appliance, the load type and rating, the box type, the RSSI/SNR of the first uplink, and the power-restore choice.

### Maintenance, firmware and reset

**Firmware upgrade** is via the ToolBox app: download the firmware from Milesight's site, read the device, tap Upgrade and upload the file. The device cannot be operated during the upgrade and only the Android ToolBox supports it. **Backup and restore** work between devices of the same model and frequency band: read a configured unit, save it as a template from Set Template, then write that template from Device > Template to other units; templates can be exported as JSON and deleted. **Reset to factory defaults** is either a hardware reset — hold any button for more than 10 seconds until the LED blinks quickly — or ToolBox's Reset button. A factory reset discards the join and the configuration, so re-commission and re-join afterwards.

There is no battery and no consumable. The routine annual check is: press the button and confirm the relay clicks and a change report arrives; compare the reported voltage and current with a clamp meter; look for discolouration at the terminals; confirm the reporting interval and thresholds are as recorded; re-read the device in ToolBox and archive the template. Keep the ToolBox password, the AppKey and the template JSON as credentials, not as a text file in a shared folder.

### Frequently asked questions

**Does the WS501 need a neutral wire?** Yes. It is a 3-wire device and neutral is required.

**Can the WS501 dim a lamp?** No. It is a single-pole single-throw relay: on or off only.

**What is the maximum load?** 10 A resistive or 5 A inductive per gang, with a total of 10 A; 1000 W per gang and 0–2000 W total.

**Can it tell me how much energy the load used?** It reports voltage, current, power factor, active power and an accumulating consumption register (Wh) to ±3 % typical / ±5 % maximum; treat it as monitoring rather than metering.

**Does it work without a gateway?** Not as a LoRaWAN device. It needs a gateway and network server; gateway-free control is possible only through Milesight D2D with a paired D2D controller.

**What happens after a power cut?** The output follows the "When power is restored" setting; confirm the choice in ToolBox and test it.

**Is there a 2-wire version?** There was in guide V1.1; guide V1.2 (22 January 2025) removed it.

**Can I control it from another wall switch?** Yes, with a second Milesight D2D device: WS50x can act as D2D controller or agent, including the dual-control example in guide V1.3.

### LoRaWAN Class C end-device architecture, mains switching and the data model

**WS501 is the 1-gang WS50x wall switch.** The order code carries the circuit and the plate format: `WS501 3W-W11-EU` is the 86 mm one-gang unit and `WS501 3W-W12-US` the 118 × 72 mm 120 type, which Milesight offers in one gang only; workbook row 117 lists `MIL-WS501-868-3W-W11-EU`. One button, one SPST relay, one ice-blue indicator, an internal antenna and 100–250 VAC terminals behind a 40 mm-deep plate.

**A LoRaWAN switch is a relay with a radio, not a meter that happens to switch.** A sensor wakes, samples, decides and sleeps; a mains switch does the opposite. It is powered continuously, listens continuously (Class C) and switches a relay or solid-state output on command from a button, a downlink, a multicast group or a peer device. The measurements it reports — voltage, current, power factor, active power, consumed energy — are a by-product of the switching circuit, taken at the load terminals. Treat the product as a remotely operated relay with monitoring: size it by contact rating, wiring and duty cycle, and treat the numbers it reports as consumption awareness rather than as a certified billing meter.

**One relay, one status bit and five electrical records.** Load state is a single byte on `08 29` — bit 0 for L1, bit 4 the “changing” flag the device sets in a change report — so `082913` means “L1 changes to on”, not a steady state; bit 1 and its flag belong to the 2-gang WS502 that shares the table. The metered block reuses the batch unit codes: voltage `03 74`, active power `04 80`, power factor `05 81`, consumption `06 83` and current `07 c9`. Active power reads 0 W while the relay is open, so a zero in a periodic frame is the consequence of “off”, not a fault.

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

**Two worked frames cover the WS501.** The join packet `ff0bff ff0101 ff090100 ff0a0101 ff166771c21070911328` decodes as protocol V1, hardware V1.0, software V1.1 and serial 6771c21070911328 — the 8-byte `ff 16` form, 16 digits. The periodic example `082903 058164 07c90200 0374b208 068301000000 048001000000` gives PF 100 %, 2 mA, 222.6 V, 1 Wh and 1 W. Note that the guide's own paragraph prints that string without the `04 80` record although its table lists active power, and that the WS50x basic packet carries neither a `ff 0f` device-type field nor the WS51x `ff ff` TSL field.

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

**WS501 carries one 10 A gang.** Resistive loads 10 A and 1000 W; inductive or capacitive loads 5 A, the figure that applies to LED drivers, motors and contactors even though the datasheet's summary line says 10 A; total 10 A and 0–2000 W, which coincide with the per-gang figure on a 1-gang unit. Input is 100–250 VAC, 50–60 Hz, 3-wire with neutral: a box holding only live and switched live cannot power it. The upstream breaker protects the cable; the relay rating protects the switch.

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

**No battery budget, and Milesight publishes no standby draw.** The device is fed from the circuit it switches, so the only budget for the commissioning record is the load: amps per gang, resistive or inductive class, watts where the lamp is known, and the 10 A total. Its own electronics draw a small quiescent current from the same circuit, so the switch must be on a permanent live, never downstream of a switched spur. The ±3 % typical, ±5 % maximum measurement error envelope sizes dashboards, not the cable.

**Envelope and mounting.** 86 type: 86 × 86 × 40 mm, 94 g, for a standard 86 mm pattress box with room for the folded conductors; 120 type: 118 × 72 × 46.9 mm, 100.4 g, for the 118/120 box. Polycarbonate UL94 V0, white, IP20, −20 to +60 °C, 0–95 % RH non-condensing, wall mounting. Nothing but the switch ships in the box: 1 × WS50x wall switch, 2 × mounting screws, 1 × quick guide, 1 × warranty card.

**Isolation before anything else.** Milesight's safety instructions require installation and maintenance by a qualified service person in line with local electrical safety regulations, the breaker to be powered out during installation, no objects left inside the switch box and the device never modified. Switch the breaker off, lock or tag it, prove dead with a tester at the terminals you are about to touch, and work one conductor at a time. Re-energise only after the front panel is back on. A LoRaWAN switch is still a mains accessory: the radio does not reduce the voltage, the neutral requirement, the need for an earthed enclosure or the local rules on who may connect it.

### Commissioning: ToolBox over NFC (and USB on the WS558), LoRaWAN join and LED behaviour

**ToolBox over NFC only.** The WS501 has no USB port and no display, so commissioning is the phone app: hold it to the NFC position, Read, edit, Write, read back. For a wall switch the fields that matter are the reporting interval (default 20 minutes), the LED indicator, power-consumption recording, the power-restore state and the button lock. Configure the bare switch on a bench before it goes into the box: after fitting, the antenna sits behind the plate and the phone has to reach through it.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC and choose NFC as the mode. Hold the phone's antenna area against the device's NFC position, tap Read, and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit to a switch on 230 V wiring. Configure the unit before it is screwed into the wall box where practical, and verify the write after the front panel is back on.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template) and write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade runs from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during the evening lighting schedule, and never interrupt the phone's NFC link while a write or an upgrade is in progress.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Select the frequency band that matches the gateway, and on US915 or AU915 use channel indices 8–15 if the gateway is a Milesight gateway on its default settings. Check the channel index syntax if you type it by hand: `1,40` enables channels 1 and 40, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel and `Null` none (which would silence the device). With ADR enabled the network server sets spreading factor, bandwidth and TX power; with ADR disabled the device sends at the spreading factor you choose and the TX power is defined by the LoRa Alliance. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Class C with no alternative.** The WS50x guide exposes no device-class selection — Class C is the only mode — with port 85, LoRaWAN 1.0.2 or 1.0.3 and AppEUI `24E124C0002A0001`. The model uses the full WS-family band list (CN470 through AS923-4) and the US915/AU915 channel index 8–15 on a Milesight gateway, but it does not have the WS51x Channel Mode setting. It is the only model in this batch that can act as D2D controller, so the RX2 data rate and frequency entered here are also the channel a peer listens on.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet, and remember that a Class C device that has lost its join is still powered and listening, so a silent switch usually means a join or band problem rather than a flat battery.

**Button, LED and factory reset.**

**One ice-blue indicator in the button.** `ff 2f` sets its behaviour: `00` off, `01` lit when the button is off (a locator lamp), `02` lit when the button is on (a state lamp). Turning it off does not stop the fast blink that confirms a factory reset. The guide prints no separate network LED, so this lamp is the only local evidence that the device is alive: leave it enabled while commissioning. Hold any button for more than 10 seconds for a hardware reset.

**After power is restored.** A mains switch has one setting a battery sensor never needs: what the relays do when the supply comes back. The guide calls this "When Power is Restored" on the WS50x, WS51x and WS52x and "The device returns to the power supply state" on the WS558; in each case the outputs follow the configured choice rather than an assumed default. Decide the choice per site before deployment — a circuit that comes back on after an outage is expected for lighting but not for a heater or a machine — write the decision into the commissioning record, and prove it with one planned power cut while someone watches the load.

### Downlink control, Milesight D2D and platform integration

**Three command families.** Relay control is `08 10 ff` (L1 off) and `08 11 ff` (L1 on), with no type byte. General commands are `ff 10 ff` reboot, `ff 03` plus UINT16 seconds for the interval (`ff03b004` = 1200 s), `ff 25` plus `0080`/`0000` button lock, `ff 26` for consumption recording, `ff 27 ff` to reset the accumulator, `ff 28 ff` to enquire electrical status, `ff 2f` for the indicator and `ff 5e` for the reset lock. The one-shot delay task is `ff 22` + `00` + UINT16 seconds + switch code, deleted by `ff 23 00ff`; `ff22003c0011` switches L1 on after 60 s. The guide's prose prints `0f22` for that example: read it as `ff 22`.

**A Class C downlink does not wait for an uplink.** Unlike the battery sensors in earlier batches, this family keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a queued command without waiting for the next report. Two conditions still have to be met. The network server must know the device is Class C, or it will hold the command back until the next uplink; and the RX2 data rate and RX2 frequency in ToolBox must match the server's receive parameters for the region, because a Class C device listens on RX2 only. When a command appears to do nothing, check in this order: the device is joined and reporting, the server has the device class as C, the RX2 settings agree, the application port is 85, and the command length matches the table exactly. After a configuration downlink, read the device back in ToolBox, or watch the next uplink for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model, except the relay control commands, which use channel `08` with no type byte at all (WS50x, WS51x and WS52x) or with a two-byte payload after the channel (WS558). Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time it was sent and the observed result.

**WS501 is both D2D controller and agent** — the only model in this batch that can initiate. As controller it sends a 2-byte command (0x0000–0xffff) when its button is pressed, on the shared D2D key and the RX2 settings; enabling Button Status puts the button state in the packet and enabling LoRa Uplink also sends a LoRaWAN uplink afterwards. As agent it accepts up to 16 command rules mapped to on, off or inverse. The guide's dual-control example pairs two WS50x units: switch 1 as controller, switch 2 as agent on the same command set to inverse.

**Decoding and platform integration.** **Decode WS501 from the WS50x tables, not the socket tables.** Only `08 29` applies, with bit 0 for L1 and bits 4–5 as changing flags; `08 70` and `08 31` belong to the sockets and the light controller. This model carries no “by button” or “by command” provenance code, so correlate the change report with the downlink log and the delay task to say who caused it. Handle the `ff 09`/`ff 0a` version pairs and the 8-byte `ff 16` serial, and preserve raw hex for unknown records; Milesight's SensorDecoders repository holds the reference decoders.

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

**Acceptance before the plate goes on.** With the breaker off, confirm the neutral and the polarity of live and switched live; re-energise and press the button — the relay should click, the lamp should follow and a `08 29` change report should arrive. Join the network, confirm the basic-information packet and its serial, set the interval and power-restore state, then send `0811ff` and `0810ff` from the server and watch the two change reports. Prove the power-restore choice with a planned breaker trip and record the RSSI/SNR of the first uplink.

**Maintenance is inspection, firmware and the evidence trail.** There is no battery to replace in this batch, so the routine check is physical and electrical: confirm the load still switches from the button and from a downlink, compare the reported voltage and current against a clamp meter, look for discolouration or a warm terminal, check that the front panel and the wall box are secure, and confirm the reporting interval is still what the record says. Re-read the device in ToolBox once a year and archive the template. When firmware changes, record the version before and after, retest one unit, and note in the asset record that the payload layout was re-verified.

**Annual inspection, no consumable.** Press the button and confirm the relay and the change report; compare reported volts and amps with a clamp meter; look for discolouration or a warm terminal at the plate; confirm the reporting interval, button lock and power-restore setting match the record; re-read the device in ToolBox and archive its template. Firmware and templates travel through the Android ToolBox app only: download the file from Milesight, read the unit, upgrade, then re-verify one payload by hand. A factory reset discards the join, so re-commission afterwards.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys, multicast keys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Physical access matters as much as the keys: the button lock stops a passer-by from toggling the load or factory-resetting the device, and the reset lock stops accidental resets, but neither is a substitute for putting the device in a locked enclosure. Keep ToolBox and the firmware under a change process, download firmware only from Milesight, and avoid posting screenshots that show device EUIs, keys or live occupancy data in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result and the configuration screenshot will be resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port, command length, button lock, overcurrent threshold, RX2 settings, power-restore state — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the frame.** Provide the model and order code (`WS501 3W-W11-EU`), the hardware and software versions from the join packet, DevEUI, gateway, network server, the exact downlink hex and the change report it produced, the load type and rating, and the configuration screenshot. Milesight lists `iot.support@milesight.com`, support.milesight-iot.com and a resource download centre at the end of the guide. Before writing, rule out the documented causes: no neutral, an inductive load over 5 A, a locked button, a Class A server profile, and a `ff 22` task that was silently overwritten.

**A handover record for the asset register.** Record the site and room, the circuit the device controls and its load type and rating, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, overcurrent alarm and protection thresholds, button lock and reset lock state, the power-restore setting, the RX2 and D2D settings if used, the mounting position, the installation date, the commissioning date, who owns the ToolBox password, the electrician who certified the wiring, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS501 1-gang smart wall switch in the EU 86 mm format](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws501-eu-smart-wall-switch-small.png)

_The WS501 is a conventional single-gang wall plate with one button: 86 × 86 × 40 mm in the 86 type, 94 g, polycarbonate UL94 V0 and IP20 for indoor boxes. Image: Milesight._ ![Milesight WS501 1-gang smart wall switch, 120 type](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws501-us--smart-wall-switch-small.png)

_The 120 type is 118 × 72 × 46.9 mm and 100.4 g and is offered in one gang only; it takes part number `WS501 3W-W12-US`. Image: Milesight._ ![WS50x three-wire wiring requirement](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-3-wire.png)

_Milesight's wiring diagram shows live in, neutral and switched live to the lamp. The WS50x family is 3-wire: a box without a neutral cannot power it. Image: Milesight._ ![WS50x smart wall switch controlling a room light](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-light-off.jpg)

_The relay is single-pole single-throw, so the load is switched on or off. There is no dimming path in the wiring or in the payload. Image: Milesight._ ![WS50x power measurement in Milesight IoT Cloud](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-power-measurement.jpg)

_Voltage, current, power factor, active power and accumulated consumption are reported on `03 74`, `07 c9`, `05 81`, `04 80` and `06 83`. Image: Milesight._ ![WS50x dashboard in Milesight IoT Cloud](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-milesight-iot-cloud.jpg)

_In Milesight IoT Cloud the switch state and the metered block appear on one dashboard. The device joins by OTAA or ABP and reports every 20 minutes by default. Image: Milesight._ ![WS50x installation, step 1](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-installation-1.png)

_With the breaker off and proved dead, the old switch is removed and the WS50x front panel is opened to reach the terminals. Image: Milesight._ ![WS50x NFC configuration with ToolBox, step 1](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-nfc-configuration-1.png)

_Commissioning is the ToolBox phone app over NFC: Read, edit the settings, Write, then read again to confirm. The default password is `123456`. Image: Milesight._ ![WS50x wall switch beside a phone running ToolBox](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-phone-off.png)

_The app is the only configuration surface on the WS50x — there is no USB port and no display. Firmware upgrade is supported in the Android version only. Image: Milesight._ ![Milesight WS50x smart wall switch family](https://www.milesight.com/static/og/en/iot/product/lorawan-sensor/lorawan-smart-wall-switch-ws50x.png)

_The family covers the 1-gang WS501 in 86 and 120 types and the 2-gang WS502 in the 86 type, sharing one datasheet and one user guide. Image: Milesight._

### Official downloads and reference conflicts

| Official source                        | Link                                                                          |
| -------------------------------------- | ----------------------------------------------------------------------------- |
| WS50x product page (WS501 and WS502)   | https://www.milesight.com/iot/product/lorawan-sensor/ws50x                    |
| WS50x datasheet                        | https://resource.milesight.com/milesight/iot/document/ws50x-datasheet-en.pdf  |
| WS50x user guide (V1.3, 23 April 2025) | https://resource.milesight.com/milesight/iot/document/ws50x-user-guide-en.pdf |
| Milesight SensorDecoders               | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **No dedicated WS501 page.** Milesight documents the WS501 and WS502 together on the WS50x family page and in the shared `ws50x` datasheet and user guide; there is no separate `/ws501` product URL.
2. **"Switch on L2" is printed `22`.** The downlink table lists `20` for switch off L2 but `22` for switch on L2, where symmetry with `11` would suggest `21`. The guide is the only source; verify against a live unit before hard-coding it.
3. **Delay-task example typo.** The prose prints `0f22 003c0011` for the one-minute delayed switch-on, while the table below it and the command list both give `ff 22`. Read it as `ff22 003c0011`.
4. **WS502 part number.** The datasheet ordering table lists the two WS501 part numbers and a WS502 line without a part number, while the guide applicability table gives `WS502 (PN: 3W-W11-EU)`.
5. **2-wire variant removed.** Guide V1.1 (26 October 2022) added a 2-wire model and V1.2 (22 January 2025) removed it; older search results still describe it.
6. **Overcurrent protection has no documented command.** The datasheet lists overcurrent protection as an advanced feature, but the WS50x guide contains no `ff 24`/`ff 30`-style threshold command (those exist for the WS51x, WS52x and WS558).
7. **Active power missing from the worked example.** The periodic report table lists `04 80` active power but the WS50x example string omits it; the WS51x/WS52x examples include `048001000000`.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS502 2-gang wall switch](milesight-ws502-smart-wall-switch.md) · [WS513 in-wall smart socket](milesight-ws513-in-wall-smart-socket.md) · [WS523 smart portable socket](milesight-ws523-portable-socket.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
