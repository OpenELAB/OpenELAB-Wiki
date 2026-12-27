---
description: >-
  Milesight WS513 in-wall smart socket guide: 86-type LoRaWAN socket, 16 A Type
  F (EU) or Type E (FR) with safety door, voltage, current, power and energy
  measurement, overcurrent alarm and protection.
keywords:
  - Milesight WS513
  - WS513 smart socket
  - WS51x smart wall socket
  - MIL-WS513-868
  - WS513 datasheet
  - WS513 user guide
  - LoRaWAN wall socket
  - in-wall smart socket
  - WS513 16A-W11-EU
  - WS513 16A-W11-FR
  - Type F socket LoRaWAN
  - Type E socket LoRaWAN
  - WS513 payload decoder
  - WS513 downlink
  - overcurrent protection socket
  - smart socket power measurement
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS513 In-Wall Smart Socket: 16 A LoRaWAN Socket, Safety Door, Power Measurement, Payloads

{% hint style="info" %}
**The Milesight WS513 is the 86-type in-wall LoRaWAN socket of the WS51x family: a 100–250 VAC, 16 A socket outlet with a safety door that replaces an ordinary wall socket and adds remote switching, delay tasks, multicast and electrical measurement. It is ordered as `WS513 16A-W11-EU` (Type F, EU) or `WS513 16A-W11-FR` (Type E, FR), reports voltage, current, power factor, active power and accumulated consumption at ±3 % typical and ±5 % maximum accuracy, and joins LoRaWAN as a fixed Class C end device configured over NFC in Milesight ToolBox, with an internal antenna, an IP20 polycarbonate enclosure and a −20 to +60 °C rating for indoor installation.**
{% endhint %}

### What the WS513 is — and what it is not

The WS513 is the socket outlet of the Milesight WS51x family. Where the WS50x wall switch interrupts a lighting circuit, the WS51x is the receptacle itself: an 86 mm square faceplate that fits the standard wall box, is wired to the fixed installation in place of the existing socket, and then switches and measures whatever is plugged into it. Milesight's product page prints the series name as WS51x and the datasheet's ordering table prints the model as WS513, so the two names refer to the same device throughout this page. The target applications named in the guide are smart homes, smart offices, smart campuses and similar indoor sites: appliances, fans, heaters, chargers, vending equipment and anything else that a user wants to switch by hand and also by schedule, by a dashboard or by another Milesight sensor.

It is a socket with a radio, and the boundary between what it does and what it does not do matters more than the feature list.

| Not this                          | Consequence                                                                                                                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A plug-in socket or smart plug    | The WS513 is an in-wall device wired into the fixed installation. A plug-in LoRaWAN socket that needs no wiring is the WS523.                                                                         |
| A wall switch or a relay node     | One switched socket outlet, not a lighting circuit switch and not a multi-gang controller. The WS50x and WS502 cover in-wall switching.                                                               |
| A dimmer                          | The outlet is switched on or off; there is no phase-cut dimming, 0–10 V or DALI control in the wiring or in the payload.                                                                              |
| A universal socket                | The ordering table lists Type F (EU) and Type E (FR) only. The product page says other types can be discussed; they are not in the datasheet.                                                         |
| A 16 A socket for every appliance | One rating, 16 A maximum at 100–250 VAC — no separate inductive or capacitive figure, so motors and LED drivers need margin.                                                                          |
| An energy meter                   | ±3 % typical and ±5 % maximum accuracy is consumption awareness for dashboards, schedules and reports, not a billing instrument.                                                                      |
| A standalone device               | A LoRaWAN end device needing a gateway and network server, or a Milesight D2D agent listening for a D2D controller if gateway-free control is the requirement. It cannot initiate D2D control itself. |
| An outdoor or bathroom socket     | IP20, indoor only, −20 to +60 °C, 0–95 % RH non-condensing: no protection against water jets, condensation or dust ingress.                                                                           |
| A battery device                  | Mains powered from the circuit it sits on; there is no cell to replace and no mains-loss alert (the WS523 is the family member with a capacitor-backed power-outage alert).                           |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one row for the WS513:

| Workbook row | SKU             | Listing                                          | Price (snapshot) |
| ------------ | --------------- | ------------------------------------------------ | ---------------- |
| 119          | `MIL-WS513-868` | Milesight WS513 LoRaWAN 868 In-Wall Smart Socket | €90.32           |

The retailer SKU names the model and the 868 MHz band but carries neither the `16A-W11` part-number stem nor the socket-type suffix: the official ordering table distinguishes the two variants only by the last field, `-EU` for Type F and `-FR` for Type E. Confirm which socket type is being quoted before ordering; the two are not interchangeable and the price snapshot does not say which one it refers to. The same €90.32 appears against the WS523 portable socket in row 120, so the price cannot be used to infer the variant either.

| Model | Part number (PN) | Description                                                        |
| ----- | ---------------- | ------------------------------------------------------------------ |
| WS513 | `16A-W11-EU`     | Type F socket, EU standard, maximum current 16 A, with safety door |
| WS513 | `16A-W11-FR`     | Type E socket, FR standard, maximum current 16 A, with safety door |

The packing list is fixed by the guide: **1 × WS51x wall socket, 2 × mounting screws, 1 × quick guide, 1 × warranty card**. There is no wall box, no wire, no external antenna and no plug in the box — the antenna is internal and the wall box is whatever the building already has.

| Item                     | Documented value                                                                                     |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| Socket                   | Type F (EU, `16A-W11-EU`) or Type E (FR, `16A-W11-FR`), with safety door                             |
| Input voltage            | 100–250 VAC, 50–60 Hz                                                                                |
| Rated current            | 16 A maximum                                                                                         |
| Measurement              | Voltage (VAC), current (mA), power factor (%), active power (W), power consumption (kWh)             |
| Measurement accuracy     | ±3 % typical, ±5 % maximum (±1 % customizable)                                                       |
| Radio                    | LoRaWAN and Milesight D2D, internal antenna, OTAA/ABP, Class C fixed                                 |
| Frequency bands          | IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4 (no CN470)              |
| TX power and sensitivity | 16 dBm (868 MHz), 22 dBm (915 MHz); −137 dBm                                                         |
| Configuration            | Mobile app via NFC or downlink; local press button or remote control                                 |
| Advanced features        | Delay switch, button lock, overcurrent protection/alarm, multicast, Milesight D2D Agent              |
| Indicator and button     | 1 × network/power status LED; 1 × button for power supply on/off or reset                            |
| Enclosure and weight     | 86.3 × 86.3 × 45.8 mm (Type F), 86.3 × 86.3 × 43.3 mm (Type E); 98.8 g; polycarbonate UL94 V0, white |
| Protection and climate   | IP20; −20 to +60 °C; 0–95 % RH non-condensing; in-wall mounting                                      |
| Approvals                | CE; RoHS, WEEE                                                                                       |

### Socket outlet, safety door, local control and electrical measurement

Behind the face plate is one switched socket outlet and the circuit that measures it. Everything the device reports about power comes from that path, which is why the measurement channels only make sense while the socket is open and supplying power — and why the guides note that active power reads 0 W when the socket is off.

**The safety door.** Both variants ship with a safety door: a shutter over the contact openings that the plug pins push aside. It is mechanical protection against a child or tool reaching a live contact — not an RCD, not a substitute for a correctly rated breaker, and not a licence to work on a live circuit. Type F is the recessed round Schuko socket (two pins, side earth clips); Type E is the French socket (two pins, projecting earth pin). Different faceplates, different mating plugs — hence the order code.

**Local control.** Pressing the power button once switches the socket: the LED goes from off to on when the socket opens to supply power and from on to off when it closes. The same button is the factory reset: hold it for more than 10 seconds until the LED blinks quickly. The button also drives the network indication — a single blink while a join request is being sent, two blinks on a successful join — and that indication appears only while the LED indicator is enabled and the socket is on. After 32 failed join requests the LED stops blinking. Reset still works when the button lock is enabled or the LED indicator is disabled, so a locked unit in a locked cabinet can always be recovered by someone with physical access.

**What is measured and how it is reported.** Five quantities travel in every periodic report: voltage on `03 74` (UINT16 ÷ 10, volts), active power on `04 80` (UINT32, watts), power factor on `05 81` (UINT8, per cent), accumulated power consumption on `06 83` (UINT32, Wh) and total current on `07 c9` (UINT16, milliamps). A sixth record, `08 70`, carries the socket state as one byte: `00` closed and `01` open. Milesight states ±3 % typical, ±5 % maximum and ±1 % by factory customisation: enough to see a heater left on for six hours, not enough to invoice a tenant.

**Power consumption bookkeeping.** The accumulator has three controls: `ff 26` enables or disables recording (disabling stops the value updating, it does not clear it), `ff 27 ff` resets the count to zero without switching the socket, and `ff 28 ff` requests an immediate electrical-status uplink. Decide the policy before deployment — monthly reset, lifetime counter or deltas at the platform — because a platform that sums the accumulator as a per-interval value will over-count by orders of magnitude.

**The overcurrent features are documented on this model.** Unlike the WS50x, the WS51x guide carries both threshold commands: `ff 24` sets the alarm (send socket status and electrical parameters at the threshold) and `ff 30` sets the protection (stop supplying power at the threshold). Independently of both, the guide states that even with alarm and protection disabled the device stops supplying power when current exceeds the rated current by 30 % — 20.8 A for a 16 A socket — and sends an alarm packet. A 16 A socket is not a licence to plug in a 20 A load and rely on the firmware to refuse it.

### Uplink payloads: basic information, periodic report and socket change report

**Basic information** is sent whenever the device joins the network. The documented example is:

`ff0bff ff0101 ff166762d21130962038 ff090100 ff0a0108 ffff0100 ff240000 ff30010a ff250000 ff2601`

| Field                  | Channel / type | Bytes | Example decoding                                                  |
| ---------------------- | -------------- | ----- | ----------------------------------------------------------------- |
| Power on               | `ff 0b`        | 1     | `ff` — the device is on                                           |
| Protocol version       | `ff 01`        | 1     | `01` = V1                                                         |
| Serial number          | `ff 16`        | 8     | `6762d21130962038` — 16 digits                                    |
| Hardware version       | `ff 09`        | 2     | `0100` = V1.0                                                     |
| Software version       | `ff 0a`        | 2     | `0108` = V1.8                                                     |
| TSL version            | `ff ff`        | 2     | `0100` = V1.0                                                     |
| Overcurrent alarm      | `ff 24`        | 2     | `00 00` — byte 1: 00 disabled, 01 enabled; byte 2: threshold in A |
| Overcurrent protection | `ff 30`        | 2     | `01 0a` — enabled, 10 A                                           |
| Button lock            | `ff 25`        | 2     | `00 00` = disabled, `00 80` = enabled                             |
| Power consumption      | `ff 26`        | 1     | `01` = enabled, `00` = disabled                                   |

Three points about this packet are specific to the WS51x. First, it is the only model in this batch that reports the **TSL version** on `ff ff`, a field the V1.1 guide (30 July 2024) added and one that is absent from the WS52x and WS558 payload tables. Second, it has **no device-type field**: unlike the WS558, this guide does not list `ff 0f`, because Class C is the only mode the hardware offers. Third, the button-lock value is the unusual two-byte `00 80` rather than a plain 00/01, so a decoder that reads the byte as a boolean has to look at the low byte of the little-endian word, not the first byte it finds.

**Periodic report** (default every 20 minutes, range 1–1080 minutes):

| Field             | Channel / type | Bytes | Encoding                              |
| ----------------- | -------------- | ----- | ------------------------------------- |
| Voltage           | `03 74`        | 2     | UINT16 ÷ 10, V                        |
| Active power      | `04 80`        | 4     | UINT32, W — 0 while the socket is off |
| Power factor      | `05 81`        | 1     | UINT8, %                              |
| Power consumption | `06 83`        | 4     | UINT32, Wh                            |
| Total current     | `07 c9`        | 2     | UINT16, mA                            |
| Socket status     | `08 70`        | 1     | `00` = close, `01` = open             |

Worked example: `087001 058164 07c90200 0374b208 068301000000 048001000000`.

| Record  | Bytes         | Decoding                         |
| ------- | ------------- | -------------------------------- |
| `08 70` | `01`          | socket open (supplying power)    |
| `05 81` | `64`          | power factor 100 %               |
| `07 c9` | `02 00`       | `00 02` = 2 mA                   |
| `03 74` | `b2 08`       | `08 b2` = 2226 → 222.6 V         |
| `06 83` | `01 00 00 00` | `00 00 00 01` = 1 Wh = 0.001 kWh |
| `04 80` | `01 00 00 00` | `00 00 00 01` = 1 W              |

Unlike the WS50x worked example, this one does include the active-power record, so it can be used as the byte-order reference for all six records. The scaling traps are the same across the family: the voltage is tenths of a volt, the power factor is whole per cent (so `64` is 100 %, not 0.64), the consumption is watt-hours and the current is milliamps.

**Socket change report.** The device sends a status packet immediately when the socket changes state:

| Channel / type | Byte | Meaning           |
| -------------- | ---- | ----------------- |
| `08 70`        | `00` | closed by command |
| `08 70`        | `10` | closed by button  |
| `08 70`        | `01` | opened by command |
| `08 70`        | `11` | opened by button  |

The example is `087011`, decoded in the guide as "open by button". The four codes carry provenance: the same physical state arrives with a different byte depending on who caused it, so a platform that records only `00`/`01` cannot tell a remote command from a local press. Decode the whole byte — bits 0–3 give the state, bit 4 says it was a button.

### Downlink commands: socket control, intervals, tasks and locks

The downlink application port is 85. **Socket control** is a three-byte record on channel `08`:

| Function              | Channel | Type | Bytes | Value                                       |
| --------------------- | ------- | ---- | ----- | ------------------------------------------- |
| Socket status         | `08`    | —    | 3     | `0000ff` socket close, `0100ff` socket open |
| Socket status reverse | `ff a5` | —    | 1     | `01`                                        |

The worked example `080100ff` opens the socket: channel `08`, then `01 00 ff` = open. Note that this record carries no type byte — the channel byte is followed directly by the three data bytes — so a parser built around the channel/type/data pattern of the sensor uplinks has to special-case it. The second row, `ff a5` with value `01`, is documented only as "Socket Status Reverse"; the guide prints no explanation of what it reverses, and the WS52x guide does not contain the row at all. Treat it as an undocumented/reserved command and do not build a workflow on it (see the conflict notes).

**General settings** are the classic `ff` channel commands:

| Function                  | Channel / type | Bytes | Value                                                 |
| ------------------------- | -------------- | ----- | ----------------------------------------------------- |
| Reboot                    | `ff 10`        | 1     | `ff`                                                  |
| Report interval           | `ff 03`        | 2     | UINT16, seconds                                       |
| Overcurrent alarm         | `ff 24`        | 2     | byte 1: 00 disable, 01 enable; byte 2: threshold in A |
| Button lock               | `ff 25`        | 2     | `0000` disable, `0080` enable                         |
| Power consumption         | `ff 26`        | 1     | `00` disable, `01` enable                             |
| Reset power consumption   | `ff 27`        | 1     | `ff`                                                  |
| Enquire electrical status | `ff 28`        | 1     | `ff`                                                  |
| LED indicator             | `ff 2f`        | 1     | `00` disable, `01` enable                             |
| Overcurrent protection    | `ff 30`        | 2     | byte 1: 00 disable, 01 enable; byte 2: threshold in A |

Worked examples from the guide:

| Command             | Meaning                                                        |
| ------------------- | -------------------------------------------------------------- |
| `ff10ff`            | reboot the device                                              |
| `ff03b004`          | report interval `04 b0` = 1200 s = 20 minutes                  |
| `ff24010a ff30010a` | enable overcurrent alarm and protection, threshold 10 A (`0a`) |
| `ff2f00`            | disable the LED indicator                                      |

**Task settings** give a one-shot delayed switch. `ff 22` takes four bytes — byte 1 `00`, bytes 2–3 the delay in seconds (little-endian), byte 4 the action with `10` for close and `11` for open. The device supports adding only one task; a later command covers the previous one. `ff 23 00ff` deletes the task.

| Command        | Meaning                                                 |
| -------------- | ------------------------------------------------------- |
| `ff22003c0011` | after `3c 00` = 60 s = 1 minute, open the socket (`11`) |
| `ff2300ff`     | delete the delay task                                   |

A delay task is the documented way to automate a simple sequence — a heater on a one-hour timer, a charger that must be cut after a fixed time — without a platform. It is a single slot, though: two automations that both write a task will overwrite each other, so keep scheduling logic in the network server when more than one rule applies to the same socket.

### LoRaWAN radio, network settings and the D2D agent role

The WS51x is a fixed Class C LoRaWAN end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and a choice of LoRaWAN 1.0.2 or 1.0.3. In Class C the receive window stays open between transmissions, which is what makes a socket that answers a downlink promptly possible; the price is continuous listening current, which is why the device is mains-fed. Confirmed uplinks are acknowledged by the network server and resent once when no ACK arrives, so duplicate payloads are normal.

**Network settings specific to this guide.** The WS51x adds a **Channel Mode** setting the WS50x lacks: Standard-Channel uses the band's full channel plan, Single-Channel sends uplinks on one selectable channel only — a diagnostic or fallback for a server that cannot set the standard mask, not a way to reduce interference in production. The supported-frequency field takes channel indices: `1,40` two channels, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel, `Null` none. On US915 or AU915 with a default Milesight gateway, use 8–15. ADR, spreading factor, TX power and the RX2 data rate and frequency complete the page; RX2 is also the channel the device listens on for D2D.

**The band list has no CN470.** The WS51x datasheet and guide list IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 to AS923-4 only, with TX-power figures for 868 and 915 MHz; the WS523 and WS558 listings in this batch add CN470 and 19 dBm at 470 MHz. Do not assume all Milesight WS models share one band list.

**The D2D role is Agent only.** The WS513 listens for Milesight D2D commands from a controller — a WS50x switch, a WS202 sensor and others — and acts on them. Enable D2D Agent, set the D2D key to the controller's (default `5572404C696E6B4C6F52613230313823`), match the RX2 data rate and frequency, and add up to 16 two-byte rules; the guide's example turns the socket on when it receives `1510`. The WS513 cannot initiate a D2D transmission.

**Multicast.** Up to four groups, each with a multicast address and McNetSkey/McAppSkey pair (defaults `…23` to `…26` for groups 1–4). Add the matching group on the network server, keep all application ports the same, then send the socket control command to the group. Multicast is one-way: the feedback path stays the periodic uplinks and unicast change reports.

### Mains power, load ratings and environmental limits

The WS513 sits on a 100–250 VAC, 50–60 Hz circuit and is rated 16 A maximum. The datasheet gives one current rating with no separate resistive/inductive split, unlike the WS50x wall switch (10 A resistive, 5 A inductive per gang) and the WS558 light controller (10 A resistive, 5 A capacitive/inductive). Two consequences follow. At 230 V, 16 A is about 3680 W; at 120 V it is 1920 W — the circuit breaker and the cable, not the socket's label, set the real limit. And because there is no published inductive derating, a motor, a compressor or a large LED driver should be sized with margin and, where the appliance has a high inrush, treated as a load that may trip the protection on start-up.

| Limit                            | Value                                                                                                             |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Input voltage                    | 100–250 VAC, 50–60 Hz                                                                                             |
| Rated current                    | 16 A maximum                                                                                                      |
| Overcurrent protection threshold | Set by `ff 30`, byte 2 in amps (example 10 A)                                                                     |
| Overcurrent alarm threshold      | Set by `ff 24`, byte 2 in amps (example 10 A)                                                                     |
| Automatic cutoff                 | Current exceeding the rated current by 30 % (20.8 A for a 16 A socket), even if alarm and protection are disabled |
| Isolation                        | Switch the breaker off, lock or tag it and prove dead before wiring                                               |

**Isolation before anything else.** Milesight's safety instructions require a qualified service person, local electrical safety regulations, the breaker powered out during installation, no object left inside the socket box and no modification of the device. Switch the breaker off, lock or tag it, prove dead at the terminals and work one conductor at a time; re-energise only after the faceplate is back on. A LoRaWAN socket is still a mains accessory.

**Environment.** IP20, indoor, −20 to +60 °C, 0–95 % RH non-condensing, polycarbonate UL94 V0 in white, 98.8 g. Do not install where condensation can form, near flames or heat sources, in dust or where the device will face shocks or strong vibration. A 16 A load will warm the terminals; that is normal, but a discoloured faceplate or a hot plug is not — stop, isolate and check the termination.

### Settings, thresholds and power-restore behaviour

The WS51x general settings page gathers the parameters that are not part of the LoRaWAN block:

| Setting                | Documented behaviour                                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Reporting interval     | Period for the periodic report; default 20 minutes, range 1–1080 minutes                                               |
| LED indicator          | Enables or disables the light indicating; does not affect the blink when the button is held to reset                   |
| Power consumption      | Enables recording of the consumption accumulator; disabling stops the value updating                                   |
| When power is restored | The state the socket takes when the supply returns after an interruption: switch on or off according to this parameter |
| Button lock            | When enabled, the power button is not allowed to turn the socket on or off                                             |
| Overcurrent alarm      | When current reaches the threshold, the device sends the socket status and the electrical parameters                   |
| Overcurrent protection | When current reaches the threshold, the device stops supplying power                                                   |
| Change password        | Changes the ToolBox password used to write this device                                                                 |

The **power-restore setting** deserves a decision rather than a default: a heater or a charger that restarts by itself after an outage is usually not wanted, while a fridge or a network device may be. The guide prints the parameter and its effect but not the option names in the text, so read the choices in ToolBox, write down the choice in the asset record and confirm the behaviour with one planned power cut.

**Overcurrent is three things at once.** The alarm reports socket status and electrical parameters for the platform to log; the protection cuts the supply and latches the socket closed; the 130 % rule cuts the supply regardless of settings. Set the alarm below the protection threshold, keep both below what the wiring can carry, and remember a trip leaves the socket off until someone clears the condition. Thresholds are one byte of amps, so 1 A granularity.

### Network commissioning with NFC ToolBox

1. Download and install **Milesight ToolBox** from Google Play or the App Store on an NFC-capable phone, enable NFC, and select NFC as the default mode.
2. Hold the phone's NFC area to the socket, tap Read, and confirm that the device information, data and settings load. Take the phone case off and move the phone away and back if the read fails. Configure the unit before it is screwed into the wall box where practical.
3. In **Network**, choose OTAA (mandatory for Milesight IoT Cloud) or ABP, the frequency band of the gateway, and — for US915 or AU915 on a Milesight gateway — the channel index `8-15`. Choose Standard-Channel or Single-Channel mode, and keep the RX2 data rate and frequency consistent with the network server and with any D2D controller.
4. In **General**, set the reporting interval, LED indicator, power consumption recording, the state when power is restored, the button lock, the overcurrent alarm and protection thresholds, and change the password from `123456`.
5. Write, then read the device again to confirm the values took. Firmware upgrade and template operations are also in ToolBox; only the Android version supports the upgrade.
6. Complete the wiring with the breaker off, refit the faceplate, re-energise, and confirm the basic-information packet and a socket-change report on the network server.

With 4 multicast groups, up to 16 D2D agent rules and one delay task, the settings page has more state than a first commissioning needs. Commission the network and the general settings first, prove a join and a `0870` report, then add the advanced features one at a time so that an unexpected behaviour has a single possible cause.

### Deployment, installation and site layout

The guide's installation steps are short: make sure the circuit is off and the old socket removed; open the faceplate of the WS51x; loosen the screws next to the holes and connect the corresponding wires; fix the socket into the socket box with the two mounting screws and refit the faceplate.

* **The box.** The guide requires the socket box to be wider than 40 mm, the conductors to be no more than 2.5 mm² in cross-section and the screw heads no wider than 9 mm; do not dig screw holes in the enclosure, which breaks it; leave no object inside the box. The Type F body is 45.8 mm deep and the Type E body 43.3 mm deep before the folded wires, so check the box depth and the cable slack before ordering the faceplate out of the wall.
* **The box's socket type.** Order `-EU` for Type F or `-FR` for Type E to match the wall box and the plugs that will be used. The two use different faceplates and different mating plugs.
* **Radio placement.** Keep the socket away from metal and obstacles and within range of a gateway. A steel back box, metal consumer unit or steel stud wall is the classic way to lose range; a plastic box and a nearby gateway solve most cases.
* **Load check.** Add up what will be plugged in against the 16 A rating and the breaker: a 3000 W heater on 230 V draws about 13 A, so two on a splitter are over the rating before any measurement is consulted.
* **The right device for the room.** IP20 and indoor only: a kitchen worktop or a bathroom basin is a wet or steamy location, and the WS513 is not intended for either.
* **Site checklist.** Record the circuit, room, socket type, load and rating, box type, first-uplink RSSI/SNR, reporting interval, overcurrent thresholds, button-lock state, power-restore choice and multicast membership.

### Maintenance, firmware and reset

**Firmware upgrade** is via the ToolBox app: download the firmware from Milesight's site, read the device and tap Upgrade to upload the file. The device cannot be operated during the upgrade and only the Android ToolBox supports it. **Backup and restore** work between devices of the same model and frequency band: read a configured unit, save it as a template from Set Template, then write that template from Device > Template to other units; templates can be exported as JSON and deleted. **Reset to factory defaults** is either a hardware reset — hold the power button for more than 10 seconds until the LED blinks quickly — or ToolBox's Reset button. A factory reset discards the join and the configuration, so re-commission and re-join afterwards.

There is no battery and no consumable. The annual check: press the button and confirm the socket switches and a change report arrives; compare reported voltage and current with a clamp meter; look for discolouration at socket or plug; confirm interval and thresholds; re-read in ToolBox and archive the template. Keep the ToolBox password, AppKey and template JSON as credentials, not in a shared folder.

### Frequently asked questions

**Which socket types does the WS513 exist in?** Two in the official ordering table: Type F (EU) as `WS513 16A-W11-EU`, and Type E (FR) as `WS513 16A-W11-FR`, both with a safety door. Milesight's product page says other socket types can be discussed with the company.

**What is the rated current?** 16 A maximum at 100–250 VAC, 50–60 Hz.

**What is the difference between the WS513 and the WS523?** The WS513 is an in-wall socket wired into the fixed installation; the WS523 is a plug-in portable socket with several international plug standards, a power-outage alert and CN470 in its band list. The WS513 is the one to choose for a new in-wall fitting.

**Can the WS513 control other devices as a D2D controller?** No. The datasheet lists Milesight D2D Agent only: the socket receives D2D commands from a controller device.

**What happens to the socket after a power cut?** It returns to the state selected by "When Power is Restored". Confirm the choice in ToolBox and test it with a planned outage.

**Why did the socket switch off at about 20.8 A?** Because the device cuts the supply when the current exceeds the rated current by 30 %, even with the overcurrent alarm and protection disabled. That is 20.8 A for a 16 A socket.

**Is the Button Lock a reset lock too?** No. The button lock stops the button switching the socket; reset still works when the button lock is enabled or the LED indicator is disabled.

**What does the `ff a5` downlink do?** The guide prints only "Socket Status Reverse" with value `01` and no explanation; the WS52x guide omits the row. Treat it as reserved.

### LoRaWAN Class C end-device architecture, mains switching and the data model

**WS513 is the 86-type socket of the WS51x family.** Milesight prints the series as WS51x and the model as WS513; the two names are the same device. Ordered as `WS513 16A-W11-EU` (Type F) or `WS513 16A-W11-FR` (Type E), 16 A, with a safety door, one button, one LED, an internal antenna and 86.3 × 86.3 × 45.8 or 43.3 mm of polycarbonate, 98.8 g. Workbook row 119 lists `MIL-WS513-868` with no type suffix.

**A LoRaWAN switch is a relay with a radio, not a meter that happens to switch.** A sensor wakes, samples, decides and sleeps; a mains switch does the opposite. It is powered continuously, listens continuously (Class C) and switches a relay or solid-state output on command from a button, a downlink, a multicast group or a peer device. The measurements it reports — voltage, current, power factor, active power, consumed energy — are a by-product of the switching circuit, taken at the load terminals. Treat the product as a remotely operated relay with monitoring: size it by contact rating, wiring and duty cycle, and treat the numbers it reports as consumption awareness rather than as a certified billing meter.

**A socket has provenance in its status byte.** `08 70` gives `00` closed by command, `10` closed by button, `01` opened by command and `11` opened by button — bits 0–3 are the state, bit 4 says a button did it, so `087011` is “open by button”. That flag exists on this model and not on the WS50x. The metered block is the batch standard (`03 74`, `04 80`, `05 81`, `06 83`, `07 c9`) and reads 0 W while the socket is closed.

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

**The join packet is WS51x-specific.** `ff0bff ff0101 ff166762d21130962038 ff090100 ff0a0108 ffff0100 ff240000 ff30010a ff250000 ff2601` adds a TSL version on `ff ff` (`0100` = V1.0) that the WS52x and WS558 tables do not list, plus the overcurrent alarm `ff 24`, protection `ff 30`, button lock `ff 25` (two bytes, `0080` = enabled) and power consumption `ff 26`. There is no `ff 0f` device-type field. The periodic example `087001 058164 07c90200 0374b208 068301000000 048001000000` is the byte-order reference for all six records.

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

**16 A with no resistive/inductive split.** The datasheet gives one current rating — 16 A maximum — so at 230 V that is about 3680 W and at 120 V about 1920 W. The breaker and the cable set the real limit, not the label. Overcurrent alarm `ff 24` sends the electrical block at its threshold; overcurrent protection `ff 30` cuts supply at its threshold; and a hard cutoff applies above rated current by 30 % (20.8 A on a 16 A socket) even with both disabled.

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

**Set the thresholds below the wiring, not at the socket maximum.** `ff24010a ff30010a` enables alarm and protection at 10 A (`0a`). Because the 130 % cutoff is fixed and not configurable, a 16 A socket on a 16 A radial circuit has no margin left: choose a threshold that trips before the cable warms. There is no battery, no standby figure and no mains-loss alert on this model — a silent socket is either a dead supply or a radio fault.

**Envelope.** 86.3 × 86.3 mm faceplate, 45.8 mm deep in Type F and 43.3 mm in Type E, 98.8 g, polycarbonate UL94 V0, white, IP20, −20 to +60 °C, 0–95 % RH non-condensing, in-wall mounting. Packing list: 1 × WS51x wall socket, 2 × mounting screws, 1 × quick guide, 1 × warranty card. A 16 A load warms the terminals in normal service; leave the box depth for the conductors.

**Isolation before anything else.** Milesight's safety instructions require installation and maintenance by a qualified service person in line with local electrical safety regulations, the breaker to be powered out during installation, no objects left inside the switch box and the device never modified. Switch the breaker off, lock or tag it, prove dead with a tester at the terminals you are about to touch, and work one conductor at a time. Re-energise only after the front panel is back on. A LoRaWAN switch is still a mains accessory: the radio does not reduce the voltage, the neutral requirement, the need for an earthed enclosure or the local rules on who may connect it.

### Commissioning: ToolBox over NFC (and USB on the WS558), LoRaWAN join and LED behaviour

**ToolBox over NFC.** Read, edit, write, read back — and take the phone case off if the first read fails. The WS51x fields are the family list plus three socket-specific ones: overcurrent alarm threshold, overcurrent protection threshold and the button lock (`ff 25`, `0080` to enable). Set them together with the reporting interval (default 20 minutes), power-consumption recording, power-restore state and the password change from `123456`.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC and choose NFC as the mode. Hold the phone's antenna area against the device's NFC position, tap Read, and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit to a switch on 230 V wiring. Configure the unit before it is screwed into the wall box where practical, and verify the write after the front panel is back on.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template) and write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade runs from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during the evening lighting schedule, and never interrupt the phone's NFC link while a write or an upgrade is in progress.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Select the frequency band that matches the gateway, and on US915 or AU915 use channel indices 8–15 if the gateway is a Milesight gateway on its default settings. Check the channel index syntax if you type it by hand: `1,40` enables channels 1 and 40, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel and `Null` none (which would silence the device). With ADR enabled the network server sets spreading factor, bandwidth and TX power; with ADR disabled the device sends at the spreading factor you choose and the TX power is defined by the LoRa Alliance. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**WS51x adds Channel Mode.** Standard-Channel uses the band's full channel plan; Single-Channel transmits on one selectable channel only, for diagnostics or a network server that cannot set the standard mask. The band list is IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 to AS923-4 — there is no CN470 for the WS513 — and the channel index syntax `1,40`, `1-40`, `1-40,60`, `All`, `Null` applies on CN470, AU915 and US915, with 8–15 for a Milesight gateway on default settings.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet, and remember that a Class C device that has lost its join is still powered and listening, so a silent switch usually means a join or band problem rather than a flat battery.

**Button, LED and factory reset.**

**LED, button and reset.** One network/power status LED (`ff 2f` `00` disable, `01` enable) and one button that switches the socket and resets the device. The button lock blocks the button from toggling the socket, but a reset is still possible unless `ff 5e` is set. A factory reset discards the join and the thresholds, which matters more here than on a light switch: re-commission and re-join before the socket goes back into service.

**After power is restored.** A mains switch has one setting a battery sensor never needs: what the relays do when the supply comes back. The guide calls this "When Power is Restored" on the WS50x, WS51x and WS52x and "The device returns to the power supply state" on the WS558; in each case the outputs follow the configured choice rather than an assumed default. Decide the choice per site before deployment — a circuit that comes back on after an outage is expected for lighting but not for a heater or a machine — write the decision into the commissioning record, and prove it with one planned power cut while someone watches the load.

### Downlink control, Milesight D2D and platform integration

**Socket control is `08` with three data bytes and no type byte.** `080000ff` closes the socket, `080100ff` opens it. General commands are `ff 10 ff` reboot, `ff 03` plus UINT16 seconds for the interval, `ff 24` alarm, `ff 25` button lock, `ff 26` consumption recording, `ff 27 ff` reset, `ff 28 ff` enquire electrical status, `ff 2f` LED and `ff 30` overcurrent protection. A row printed only in this guide is `ff a5`, “Socket Status Reverse”, documented with no explanation of what it reverses — do not build logic on it.

**A Class C downlink does not wait for an uplink.** Unlike the battery sensors in earlier batches, this family keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a queued command without waiting for the next report. Two conditions still have to be met. The network server must know the device is Class C, or it will hold the command back until the next uplink; and the RX2 data rate and RX2 frequency in ToolBox must match the server's receive parameters for the region, because a Class C device listens on RX2 only. When a command appears to do nothing, check in this order: the device is joined and reporting, the server has the device class as C, the RX2 settings agree, the application port is 85, and the command length matches the table exactly. After a configuration downlink, read the device back in ToolBox, or watch the next uplink for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model, except the relay control commands, which use channel `08` with no type byte at all (WS50x, WS51x and WS52x) or with a two-byte payload after the channel (WS558). Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time it was sent and the observed result.

**One delay task, one slot.** `ff 22` takes four data bytes: `00`, a UINT16 delay in seconds, then `10` to close or `11` to open. `ff22003c0011` opens the socket after 60 s and `ff 2300ff` deletes the task; a second add overwrites the first. Recurring schedules belong in the network server. Multicast covers up to four groups with the default key stem and an 8-digit address per group; the socket does not report on the multicast session.

**Decoding and platform integration.** **D2D agent only.** Enable D2D Agent, match RX2 data rate and frequency to the controller and set the shared key, then add up to 16 two-byte command rules — the guide's example is receiving `1510` to turn the socket on. The WS513 cannot initiate a D2D packet, unlike the WS50x wall switches. Decode `08 70` whole (state plus the button bit), treat `ff 24`/`ff 30` as two-byte settings and keep `ff ff` optional so a shared WS-family decoder does not shift on it.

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

**Acceptance: a real load and a known threshold.** After wiring and joining, plug in a lamp and confirm `087001` on a button press; send `080100ff` and `080000ff` from the server and check that `01`/`00` come back with the button bit clear. Set `ff24010a ff30010a`, read the values back in ToolBox, then confirm the power-restore choice with a planned breaker trip. Record the socket type, threshold, interval, lock state and RSSI/SNR.

**Maintenance is inspection, firmware and the evidence trail.** There is no battery to replace in this batch, so the routine check is physical and electrical: confirm the load still switches from the button and from a downlink, compare the reported voltage and current against a clamp meter, look for discolouration or a warm terminal, check that the front panel and the wall box are secure, and confirm the reporting interval is still what the record says. Re-read the device in ToolBox once a year and archive the template. When firmware changes, record the version before and after, retest one unit, and note in the asset record that the payload layout was re-verified.

**Maintenance.** Press the button, compare reported volts, amps and watts with a clamp meter at the socket, check the faceplate and terminals for heat or discolouration, confirm the overcurrent thresholds and the power-restore setting, and re-read the unit in ToolBox. Keep the template archived: slots of identical sockets are best cloned from one verified template. Firmware upgrades run from the Android ToolBox app with the file downloaded from Milesight.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys, multicast keys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Physical access matters as much as the keys: the button lock stops a passer-by from toggling the load or factory-resetting the device, and the reset lock stops accidental resets, but neither is a substitute for putting the device in a locked enclosure. Keep ToolBox and the firmware under a change process, download firmware only from Milesight, and avoid posting screenshots that show device EUIs, keys or live occupancy data in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result and the configuration screenshot will be resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port, command length, button lock, overcurrent threshold, RX2 settings, power-restore state — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the numbers.** State the model, the full part number with its `-EU` or `-FR` suffix, hardware and software versions, the `ff ff` TSL value, DevEUI, gateway, network server, the hex sent, the `08 70` byte received, the load and the configured thresholds. Milesight lists `iot.support@milesight.com`, support.milesight-iot.com and a resource download centre. Confirm the socket type and the CN470 omission before promising a deployment.

**A handover record for the asset register.** Record the site and room, the circuit the device controls and its load type and rating, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, overcurrent alarm and protection thresholds, button lock and reset lock state, the power-restore setting, the RX2 and D2D settings if used, the mounting position, the installation date, the commissioning date, who owns the ToolBox password, the electrician who certified the wiring, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS513 in-wall smart socket, front view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-1-small.png)

_The WS513 is an 86 mm square in-wall socket, 86.3 × 86.3 × 45.8 mm in the Type F version and 43.3 mm deep in Type E, 98.8 g. Image: Milesight._ ![Milesight WS513 in-wall smart socket, angled view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-2-small.png)

_The face carries the socket with its safety door, one power button and one network or power status LED. Image: Milesight._ ![WS513 back view with terminals](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-back-view.png)

_The rear carries the live, neutral and earth terminals for 100–250 VAC. Installation is in-wall, in the box the old socket came out of. Image: Milesight._ ![WS513 Type E socket for the FR standard](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-type-e.png)

_Type E is order code `WS513 16A-W11-FR`. The workbook SKU `MIL-WS513-868` does not carry the suffix, so the socket type has to be confirmed before quoting. Image: Milesight._ ![WS513 Type F socket for the EU standard](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-type-f.png)

_Type F is order code `WS513 16A-W11-EU`. The two variants differ only in the last field of the part number and are not interchangeable. Image: Milesight._ ![WS513 electrical measurement illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-measurement.png)

_Voltage `03 74`, active power `04 80`, power factor `05 81`, consumption `06 83` and current `07 c9` are reported at ±3 % typical, ±5 % maximum accuracy. Image: Milesight._ ![WS513 safety door design](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-safety-design.png)

_The safety door covers the contacts when nothing is plugged in. It is a mechanical guard only: the overcurrent protection is configured separately. Image: Milesight._ ![WS513 installation, step 1](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-installation-1.png)

_With the breaker off and proved dead, the existing socket is removed and the WS513 is wired in its place. Image: Milesight._ ![WS513 NFC configuration, step 1](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-nfc-1.png)

_ToolBox over NFC reads, writes and re-reads the socket: network, interval, button lock, overcurrent alarm and protection, power-restore state and password. Image: Milesight._ ![WS513 multicast group control](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ws51x/ws51x-smart-wall-socket-multicast.png)

_Up to four multicast groups can be configured so one downlink switches many sockets. The individual `08 70` change report remains the feedback path. Image: Milesight._

### Official downloads and reference conflicts

| Official source                       | Link                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| WS51x product page                    | https://www.milesight.com/iot/product/lorawan-sensor/ws51x                    |
| WS51x datasheet                       | https://resource.milesight.com/milesight/iot/document/ws51x-datasheet-en.pdf  |
| WS51x user guide (V1.1, 30 July 2024) | https://resource.milesight.com/milesight/iot/document/ws51x-user-guide-en.pdf |
| Milesight SensorDecoders              | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Two names for one device.** Milesight's product page and the guide text use "WS51x" while the datasheet ordering table and the workbook use the model "WS513". There is no separate WS51x SKU; the ordering table has `16A-W11-EU` and `16A-W11-FR` under WS513.
2. **The workbook SKU has no socket-type suffix.** Row 119 lists `MIL-WS513-868` at €90.32 without the `16A-W11-EU`/`-FR` stem, so the workbook does not say whether the quoted unit is Type F or Type E; confirm with the supplier.
3. **No CN470 band.** The WS51x datasheet and guide list IN865/RU864/EU868/US915/AU915/KR920/AS923-1…4 and print no 470 MHz TX power, unlike the WS52x and WS558 listings in this batch.
4. **`ff a5` is unique to the WS51x guide.** The "Socket Status Reverse" row appears in the WS51x downlink table only, with no explanation; the WS52x guide omits it. Do not rely on it.
5. **The TSL version field is WS51x-only.** `ff ff` appears in the WS51x basic-information table (added in V1.1, 30 July 2024) and not in the WS52x or WS558 tables in this batch, so a shared decoder must treat it as optional.
6. **No applicability table.** The guide is titled WS51x and its text says the appearance differs by socket type, but it contains no model/PN applicability table the way the WS50x guide does; the type-to-PN mapping is in the datasheet's ordering table.
7. **The 130 % cutoff is not configurable.** The guide's note says the device stops supplying power above rated current plus 30 % even when alarm and protection are disabled, but no command or setting changes that limit.
8. **"Socket status reverse" has no stated semantics.** Whether `ff a5 01` inverts the reported status, the relay action or something else is not defined anywhere in the guide.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS501 1-gang wall switch](milesight-ws501-smart-wall-switch.md) · [WS502 2-gang wall switch](milesight-ws502-smart-wall-switch.md) · [WS523 smart portable socket](milesight-ws523-portable-socket.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
