---
description: >-
  Milesight WS502 smart wall switch guide: 2-gang LoRaWAN relay, two SPST
  outputs sharing a 10 A and 0–2000 W total, 10 A resistive or 5 A inductive per
  gang, voltage, current and power measurement, 86
keywords:
  - Milesight WS502
  - WS502 smart wall switch
  - WS502 2-gang
  - WS502 datasheet
  - WS502 user guide
  - WS50x wall switch
  - 2-gang LoRaWAN switch
  - Milesight WS502 868
  - WS502 payload decoder
  - WS502 downlink
  - WS502 10 A total
  - two gang relay LoRaWAN
  - WS501 1-gang
  - dual control wall switch
  - Class C LoRaWAN switch
  - smart wall switch installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS502 Smart Wall Switch: 2-Gang LoRaWAN Control, Shared 10 A Load Limit, Payloads and Inst

{% hint style="info" %}
**The Milesight WS502 is the 2-gang member of the WS50x family: an 86 mm, 3-wire LoRaWAN wall switch with two independent SPST relays, two buttons and a shared 10 A total load limit. Each gang carries 10 A resistive or 5 A inductive up to 1000 W, the pair is limited to 10 A and 0–2000 W in total, and the device measures voltage, current, power factor, active power and energy with the same ±3 % typical, ±5 % maximum accuracy as the 1-gang WS501. It is a fixed Class C LoRaWAN end device configured over NFC in Milesight ToolBox, with an internal antenna and an IP20 polycarbonate enclosure.**
{% endhint %}

### What the WS502 is — and what it is not

The WS502 is the two-gang companion of the WS501 in the Milesight WS50x family. It occupies the same 86 × 86 mm footprint and the same depth (40 mm), is wired the same way — live, neutral and two switched lives — and replaces a conventional two-gang light switch. Each of the two buttons controls its own relay, and both relays are reported separately in the payload: bit 0 for L1 and bit 1 for L2. The 2-gang model exists only in the 86 mm format; the 120 type is 1-gang.

Milesight positions the WS50x family for homes, offices, hotels and museums. The WS502 is the variant for the two-lamp wall plate: a room with ceiling and wall lighting, a corridor with two runs, or two appliances beside each other — provided the total stays inside the shared rating.

| Not this                                      | Consequence                                                                                                                                   |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Two independent 10 A circuits                 | The relays are separate but the 10 A total applies to the pair: 2 × 10 A is not a valid load even though each gang is rated 10 A on its own.  |
| A 4-wire switch from the load's point of view | There is one live feed and one neutral shared by both gangs: the two switched lives go to the two loads; there is no second feed.             |
| A dimmer, scene controller or curtain module  | Each gang is a single-pole single-throw relay: on or off. No dimming, no 0–10 V, no interlocks.                                               |
| A 2-wire switch                               | 3-wire with neutral required, as on the WS501; the 2-wire variant was removed in guide V1.2.                                                  |
| An energy meter                               | ±3 % / ±5 % is monitoring accuracy, not a billing device; the consumption register is one accumulator for the whole device, not one per gang. |
| A 120-type switch                             | The 2-gang model is 86 mm only. If the wall plate is a 120 type, only the 1-gang WS501 fits.                                                  |
| An outdoor or wet-location device             | IP20, indoor, −20 to +60 °C, 0–95 % RH non-condensing.                                                                                        |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one row for the WS502:

| Workbook row | SKU                       | Listing                                          | Price (snapshot) |
| ------------ | ------------------------- | ------------------------------------------------ | ---------------- |
| 118          | `MIL-WS502-868-3W-W11-EU` | Milesight WS502 LoRaWAN 2-Gang Smart Wall Switch | €64.14           |

The SKU is the 3-wire, 86 mm EU version of the 2-gang switch. The official ordering table for the series lists `WS501 3W-W12-US` (1-gang, 118/120 box), `WS501 3W-W11-EU` (1-gang, 86 mm box) and a WS502 line described as "2-Gang, suitable for 86mm square pattress box" without a printed part number; the user guide's applicability table gives `WS502 (PN: 3W-W11-EU)`. Since the two-gang and 1-gang 86 mm models share that part number in the guide, always confirm by the label and the model name on the unit.

Packing list (series-level, from the guide): **1 × WS50x wall switch, 2 × mounting screws, 1 × quick guide, 1 × warranty card**.

| Item                     | Documented value                                                                                                                         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Circuit                  | 3-wire (neutral required), SPST relay, 2 gangs                                                                                           |
| Input voltage            | 100–250 VAC, 50–60 Hz                                                                                                                    |
| Maximum current          | Inductive 5 A per gang, total 10 A; resistive 10 A per gang, total 10 A                                                                  |
| Rated load               | Maximum 1000 W per gang; total 0–2000 W                                                                                                  |
| Measurement              | Voltage (VAC), current (mA), power factor (%), active power (W), power consumption (kWh); ±3 % typical, ±5 % maximum (±1 % customizable) |
| Radio                    | LoRaWAN and Milesight D2D, internal antenna, OTAA/ABP, Class C fixed                                                                     |
| Frequency bands          | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4                                                      |
| TX power and sensitivity | 16 dBm (868 MHz), 22 dBm (915 MHz), 19 dBm (470 MHz); −137 dBm                                                                           |
| Configuration            | Mobile app via NFC or downlink; local press or remote control                                                                            |
| Advanced features        | Delay switch, switch lock, overcurrent protection, multicast, Milesight D2D Agent, Milesight D2D Controller                              |
| Enclosure and weight     | 86 type 86 × 86 × 40 mm, 103 g (2-gang); polycarbonate UL94 V0, white                                                                    |
| Protection and climate   | IP20; −20 to +60 °C; 0–95 % RH non-condensing; wall mounting                                                                             |
| Approvals                | CE, FCC; RoHS                                                                                                                            |

### Two relays, two buttons: how the gangs are addressed

The WS502 is the WS50x with the second relay populated. That single change propagates through the whole documentation: the status byte gains bit 1, the downlink table gains four L2 codes, the change report gains a "changing L2" bit, and the load table keeps the same total because the terminals, the feed and the metering shunt are shared.

| Gang | Status bit in `08 29` | Change bit in `08 29` | Downlink code (off / on) |
| ---- | --------------------- | --------------------- | ------------------------ |
| L1   | bit 0                 | bit 4                 | `10` / `11`              |
| L2   | bit 1                 | bit 5                 | `20` / `22`              |

The bit numbering is the trap. In a periodic report `082903` means both gangs on, because `03` = `0000 0011` sets bits 0 and 1. In a change report `082913` means "L1 has just changed to on while L2 stays on", because `13` = `0001 0011` adds bit 4 — the change flag — to the same two state bits. The same byte, two meanings, decided by whether the packet is a periodic report or a change report.

**One button, one relay, one LED.** Each button toggles its own relay and the ice-blue indicator follows it. The `ff 2f` setting chooses whether the indicator is dark, lit when the button is off (a locator light) or lit when the button is on (a state light); it does not change relay state. **Button lock** (`ff 25` with `0080`) blocks all switch buttons — both gangs — from toggling the load or resetting the device; a separate `ff 5e` reset lock blocks only the factory reset. On a 2-gang plate both buttons are affected together; the guide does not document a per-gang lock.

**One accumulator for both gangs.** The power consumption register (`06 83`, Wh) accumulates the energy through the device's single metering path. There is no per-gang energy channel and no per-gang current or power channel either: the `03 74`, `04 80`, `05 81`, `06 83` and `07 c9` records describe the total at the switch terminals. If per-gang energy is required — for example to separate a tenant's lighting from their appliance circuit — a WS502 cannot do it; two 1-gang WS501 units on separate feeds can.

### Uplink payloads: basic information, periodic report and switch change report

**Basic information**, sent on join, is identical in shape to the 1-gang model:

`ff0bff ff0101 ff090100 ff0a0101 ff166771c21070911328`

| Field            | Channel / type | Bytes | Example decoding   |
| ---------------- | -------------- | ----- | ------------------ |
| Power on         | `ff 0b`        | 1     | `ff` — device on   |
| Protocol version | `ff 01`        | 1     | `01` = V1          |
| Hardware version | `ff 09`        | 2     | `0100` = V1.0      |
| Software version | `ff 0a`        | 2     | `0101` = V1.1      |
| Serial number    | `ff 16`        | 8     | `6771c21070911328` |

**Periodic report** (default 20-minute interval, range 1–1080 minutes):

| Field             | Channel / type | Bytes | Encoding                                                       |
| ----------------- | -------------- | ----- | -------------------------------------------------------------- |
| Voltage           | `03 74`        | 2     | UINT16 ÷ 10, V                                                 |
| Active power      | `04 80`        | 4     | UINT32, W                                                      |
| Power factor      | `05 81`        | 1     | UINT8, %                                                       |
| Power consumption | `06 83`        | 4     | UINT32, Wh                                                     |
| Total current     | `07 c9`        | 2     | UINT16, mA                                                     |
| Switch status     | `08 29`        | 1     | Bit 0 = L1 state, bit 1 = L2 state (WS502 only), bits 2–7 zero |

The documented example `082903 058164 07c90200 0374b208 068301000000 048001000000` decodes exactly as the guide's table: `03` = both switches on, power factor `64` = 100 %, current `02 00` → `00 02` = 2 mA, voltage `b2 08` → `08 b2` = 2226 → 222.6 V, consumption `01 00 00 00` → `00 00 00 01` = 1 Wh = 0.001 kWh. The example is written for the 2-gang case — `03` is the only status value that proves both relays exist — but as in the WS501 page, the text omits the `04 80` active-power record while the table lists it.

**Switch change report.** Sent immediately when either relay changes:

| Field         | Channel / type | Bytes | Encoding                                                                                                                               |
| ------------- | -------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Switch status | `08 29`        | 1     | Bit 0 = L1 state; bit 1 = L2 state; bits 2–3 reserved; bit 4 = changing status of L1; bit 5 = changing status of L2; bits 6–7 reserved |

`082913` = `0001 0011` → L1 changes to on, L2 remains on. Note that only one change bit is set in this example: the report marks which gang moved, not that both were "changed". A change of both gangs at once (for example `08 33 ff` from a downlink) would be `082933` — bits 0, 1, 4 and 5 — read as "both change to on".

### Downlink commands: two-gang switch control, tasks and locks

Relay control is channel `08`, two bytes, no type byte:

| Purpose              | Command    | Notes                                                       |
| -------------------- | ---------- | ----------------------------------------------------------- |
| Switch off L1        | `08 10 ff` | `0810ff` — guide example                                    |
| Switch on L1         | `08 11 ff` |                                                             |
| Switch off L2        | `08 20 ff` |                                                             |
| Switch on L2         | `08 22 ff` | the guide prints `22`; the symmetric `21` is not documented |
| Switch off L1 and L2 | `08 30 ff` |                                                             |
| Switch on L1 and L2  | `08 33 ff` |                                                             |

| Purpose                   | Command            | Bytes | Notes                                                     |
| ------------------------- | ------------------ | ----- | --------------------------------------------------------- |
| Reboot                    | `ff 10 ff`         | 1     | Restarts and rejoins                                      |
| Reporting interval        | `ff 03` + UINT16 s | 2     | `ff03b004` = 1200 s = 20 min                              |
| Button on/off lock        | `ff 25` + 2 bytes  | 2     | `0080` disable, `0000` enable                             |
| Power consumption record  | `ff 26` + 1 byte   | 1     | `00` disable, `01` enable                                 |
| Reset power consumption   | `ff 27 ff`         | 1     | Clears the accumulator                                    |
| Enquire electrical status | `ff 28 ff`         | 1     | Immediate electrical-status uplink                        |
| LED indicator             | `ff 2f` + 1 byte   | 1     | `00` off, `01` on when button off, `02` on when button on |
| Button reset lock         | `ff 5e` + 1 byte   | 1     | `00` enable reset via button, `01` disable                |

**Delay tasks** (`ff 22` to add, `ff 23 00ff` to delete) accept any of the six switch codes in their last byte — `10`/`11` for L1, `20`/`22` for L2, `30`/`33` for both. `ff22 003c0011` switches L1 on after 60 seconds; `ff22 003c0022` would switch L2 on after 60 seconds. Only **one** task exists per device, on either gang: adding a task for L2 replaces a pending task for L1. That is the constraint to design around when a schedule needs two staggered switch-offs — use the network server's own scheduling or two devices.

**Patterns for a 2-gang installation.** A "scene" built from two commands — for example `0830ff` then `0811ff` — leaves a moment when the other gang is off; for a coordinated change of both gangs use the combined codes `0830ff` (both off) and `0833ff` (both on). Multicast commands reach every member of the group at once, which is the way to change many switches in a single downlink.

### LoRaWAN radio, network settings and the D2D dual-control example

The radio block is the WS50x family block: fixed **Class C**, OTAA or ABP (OTAA required for Milesight IoT Cloud and the Development Platform), default AppEUI `24E124C0002A0001`, application port 85, LoRaWAN 1.0.2 or 1.0.3. The default OTAA AppKey is the Device EUI twice (for example `24e124123456789024e1241234567890`) for units shipped since Q4 2025, and `5572404C696E6B4C6F52613230313823` on earlier units and for the ABP session keys; the ABP DevAddr is digits 5–12 of the serial number. Rejoin mode is OTAA-only and works with the LinkCheckReq rules described for the family: 35-minute reporting intervals or less get a check every interval or every double interval, above 35 minutes every interval, and the count actually sent is the configured number plus one. For CN470, US915 and AU915 the channel index is a comma list (`1,40`, `1-40`, `1-40,60`, `All`, `Null`); on a default Milesight gateway in the US915/AU915 plans use `8-15`. ADR, spreading factor, TX power and the RX2 data rate and frequency (the receive channel for downlinks and D2D) are set in the same LoRaWAN page. Four multicast groups are available, with default keys `…1823` to `…1826`.

**D2D controller with two buttons.** Because the WS502 has two buttons, it can send two different 2-byte commands — one per button — to the same or different D2D agents. As with the WS501, enabling **Button Status** adds the button state to the D2D packet and enabling **LoRa Uplink** also sends a LoRaWAN uplink after the D2D packet. As an **agent**, the WS502 accepts up to 16 control commands with their actions (on, off, inverse).

**The documented dual-control example.** Guide V1.3 (23 April 2025) added the Milesight D2D Controller feature together with a dual-control switch example. The example uses two switches to control one terminal: switch 1 is configured as the D2D controller on the shared RX2 data rate, RX2 frequency and D2D key, with one button mapped to a 2-byte control command; switch 2 is configured as the D2D agent on the same command with the action set to **inverse**. The guide's rule is that the RX2 data rate, RX2 frequency and D2D key must match on both devices. The same guide advises choosing the RX2 data rate between SF7 and SF10 and changing the default RX2 frequency to avoid conflicts with other devices.

### Mains power, load ratings and environmental limits

The WS502 is fed from the circuit it switches: one live, one neutral, two switched lives. The 3-wire requirement is absolute — a two-wire lighting loop cannot power a WS50x family device.

| Load                    | Per gang                  | Both gangs together  |
| ----------------------- | ------------------------- | -------------------- |
| Resistive               | 10 A, max 1000 W per gang | 10 A total, 0–2000 W |
| Inductive or capacitive | 5 A per gang              | 10 A total           |

The shared total is the defining constraint of the 2-gang model. Two 6 A resistive lighting circuits — 12 A in all — are within the per-gang figure and outside the total. Two 3 A LED circuits with inrush — 6 A in all — are inside the inductive total. Milesight does not publish a relay endurance figure in the WS50x datasheet; ask the supplier if the circuit is switched many times an hour. The device is IP20, indoor only, −20 to +60 °C, 0–95 % RH non-condensing, in a white polycarbonate UL94 V0 enclosure of 86 × 86 × 40 mm and 103 g. The guide repeats its cautions for the whole series: no modification, breaker off during installation, no object left inside the switch box, no naked flame, heat source or extreme temperature change, no shock or vibration.

### Settings, thresholds and power-restore behaviour

| Setting                | Documented behaviour                                                 |
| ---------------------- | -------------------------------------------------------------------- |
| Reporting interval     | Default 20 minutes, range 1–1080 minutes                             |
| LED indicator          | Light in the switch button; does not affect the reset blink          |
| Power consumption      | Enables recording of the consumption accumulator                     |
| When power is restored | State the outputs take when the supply returns after an interruption |
| Button lock            | Blocks all switch buttons from turning on/off or factory reset       |
| Change password        | Changes the ToolBox password for this device                         |

The **power-restore** choice matters most on a 2-gang plate, because the two gang states stored before the outage may be different. The guide states only that the device "will change according to this parameter" and does not enumerate the options in the text; read them in ToolBox, decide per circuit, record the decision, and test it with a planned power cut. The button lock's wording — that an enabled lock blocks the buttons from toggling and from resetting — is worth re-reading: the finer-grained reset lock is the `ff 5e` downlink.

### Network commissioning with NFC ToolBox

1. Install **Milesight ToolBox** (Google Play or App Store) on an NFC phone, enable NFC and select NFC mode.
2. Hold the phone to the switch, tap Read, and confirm the device information, data and settings appear.
3. In **Network**, select OTAA or ABP (OTAA is mandatory for Milesight IoT Cloud), the band matching the gateway, and the channel index for US915/AU915 (`8-15` on a default Milesight gateway).
4. In **General**, set the reporting interval, the indicator, power-consumption recording, the power-restore state and the button lock; change the password from `123456`.
5. Write and read again to verify; then connect the two gangs with the breaker off, refit the front panel and re-energise.
6. On the network server, confirm the basic-information packet and send a test downlink for each gang (`0811ff`, `0822ff`) while watching the `08 29` change report.

### Deployment, installation and site layout

The guide's installation steps are those of the family: breaker off and old switch removed; open the WS50x front panel; connect the wires; fix the switch to the box with the mounting screws; refit the front panel.

* **Neutral and two switched lives.** Confirm a neutral in the box and two load conductors. Label L1 and L2 on the plate so the platform's bit names match the lamps.
* **Box and depth.** A standard 86 mm square pattress box, deep enough for the 40 mm body and the folded conductors.
* **Radio.** Keep the switch away from metal enclosures and obstacles; the antenna is internal.
* **Load sum.** Add both gangs in the correct column and against the 10 A total.
* **Records.** Record room, circuit, lamp or appliance per gang, load type and rating, the band and server, the reporting interval, the power-restore choice, and the first decoded `08 29` value as proof of both relays.

### Maintenance, firmware and reset

Firmware upgrade is through the ToolBox app (Android only; the device is inoperable during the upgrade): download the firmware from Milesight, read the device, tap Upgrade and upload. Backup and restore are allowed only between devices of the same model and frequency band; use Set Template, then Device > Template, export to JSON, delete when obsolete. Factory reset: hold any button for more than 10 seconds until the LED blinks quickly, or use ToolBox Reset. After a reset, re-commission and re-join. There is no battery; the annual check is a button press on each gang with a confirming change report, a clamp-meter comparison on voltage and current, a look at the terminals, and a re-read of the settings in ToolBox.

### Frequently asked questions

**Do both gangs have independent control?** Yes — two relays, two buttons and separate state bits — but they share one 10 A total and one metering path.

**What is the total load limit?** 10 A and 0–2000 W for the pair, with 1000 W per gang; inductive loads are limited to 5 A per gang and 10 A in total.

**Can I see the energy of each gang separately?** No. The measurement records are total for the switch; use two WS501 on separate feeds for per-gang energy.

**Can I set a delay for L2?** Yes, via `ff 22` with code `20` or `22` — but only one delay task exists in the device at a time, so a second task replaces the first.

**Is the `22` code for "switch on L2" correct?** It is what the official table prints, alongside `11` for L1 and `20` for L2 off. Verify on a live unit and see the conflict notes.

**Can the WS502 work with a second wall switch?** Yes: it is both Milesight D2D controller and agent, and the V1.3 guide documents a dual-control example with one switch as controller and one as agent on the inverse action.

**What happens after a power cut?** The outputs follow the "When power is restored" setting; choose it deliberately and test it.

**Does it exist in the 120 type?** No, the 120 type is 1-gang only.

### LoRaWAN Class C end-device architecture, mains switching and the data model

**WS502 is the 2-gang WS50x wall switch, in the 86 mm format only.** Two buttons, two independent SPST relays and one shared 10 A total behind the same 86 × 86 × 40 mm plate as the WS501. The datasheet's ordering table prints a WS502 line with no part number, while the guide's applicability table gives `WS502 (PN: 3W-W11-EU)` — confirm the code with the supplier. Workbook row 118 lists `MIL-WS502-868-3W-W11-EU`.

**A LoRaWAN switch is a relay with a radio, not a meter that happens to switch.** A sensor wakes, samples, decides and sleeps; a mains switch does the opposite. It is powered continuously, listens continuously (Class C) and switches a relay or solid-state output on command from a button, a downlink, a multicast group or a peer device. The measurements it reports — voltage, current, power factor, active power, consumed energy — are a by-product of the switching circuit, taken at the load terminals. Treat the product as a remotely operated relay with monitoring: size it by contact rating, wiring and duty cycle, and treat the numbers it reports as consumption awareness rather than as a certified billing meter.

**Two relays, one byte, four changing flags.** Load state is `08 29`: bit 0 for L1 and bit 1 for L2, bits 4 and 5 the changing flags for L1 and L2, bits 2–3 and 6–7 reserved. `082903` is the steady-state reading (L1 and L2 on) and `082913` the change report “L1 changes to on, L2 remains on”. Every trigger ends in the same record — a button press, a downlink, a delay task or a D2D command — and the byte does not say which, so keep a command log if provenance matters.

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

**One electrical block for the pair.** Voltage `03 74`, active power `04 80`, power factor `05 81`, consumption `06 83` and total current `07 c9` are measured for the two gangs together: there is no per-gang watt or kWh field in the WS50x protocol. The periodic example `082903 058164 07c90200 0374b208 068301000000 048001000000` decodes to PF 100 %, 2 mA, 222.6 V, 1 Wh and 1 W; the guide's paragraph omits the `04 80` record, so treat the table as the field list and the string as a byte-order illustration.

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

**The shared 10 A total is the WS502's defining limit.** Each gang carries 10 A resistive or 5 A inductive up to 1000 W, and the two gangs together may not exceed 10 A and 0–2000 W. Two 10 A circuits on one plate are therefore not allowed just because each gang passes on its own: a 6 A kettle plus a 6 A heater is a 12 A total. Size the breaker and the cable for the shared rating and count LED drivers in the inductive column.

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

**No battery, no standby figure, no mains-loss report.** The WS502 is powered from the circuit it switches and Milesight publishes no quiescent current. What goes in the record is the load budget: per-gang amps and class, the shared total, and the pair of loads actually connected. Because there is no energy store, the switch cannot report that the supply has failed — silence is indistinguishable from a radio fault, so monitor mains on the gateway or a UPS-backed controller instead.

**Envelope.** 86 × 86 × 40 mm, polycarbonate UL94 V0 in white, IP20, −20 to +60 °C, 0–95 % RH non-condensing, wall mounting in a standard 86 mm pattress box. The 120 type does not exist in two gangs. Packing list: 1 × WS50x wall switch, 2 × mounting screws, 1 × quick guide, 1 × warranty card. The 2-gang body carries two more switched conductors than a WS501, so check the box depth before ordering.

**Isolation before anything else.** Milesight's safety instructions require installation and maintenance by a qualified service person in line with local electrical safety regulations, the breaker to be powered out during installation, no objects left inside the switch box and the device never modified. Switch the breaker off, lock or tag it, prove dead with a tester at the terminals you are about to touch, and work one conductor at a time. Re-energise only after the front panel is back on. A LoRaWAN switch is still a mains accessory: the radio does not reduce the voltage, the neutral requirement, the need for an earthed enclosure or the local rules on who may connect it.

### Commissioning: ToolBox over NFC (and USB on the WS558), LoRaWAN join and LED behaviour

**Configure both gangs in one NFC session.** ToolBox over NFC is the only surface on the WS50x: Read, edit, Write, read back. There is no per-gang setting to write for basic switching — both relays follow the same reporting interval (default 20 minutes), LED, power-consumption recording, power-restore state and button lock — so the gang-level work is confirming that buttons 1 and 2 toggle L1 and L2 and produce the right bits in `08 29`.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC and choose NFC as the mode. Hold the phone's antenna area against the device's NFC position, tap Read, and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit to a switch on 230 V wiring. Configure the unit before it is screwed into the wall box where practical, and verify the write after the front panel is back on.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template) and write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade runs from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during the evening lighting schedule, and never interrupt the phone's NFC link while a write or an upgrade is in progress.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Select the frequency band that matches the gateway, and on US915 or AU915 use channel indices 8–15 if the gateway is a Milesight gateway on its default settings. Check the channel index syntax if you type it by hand: `1,40` enables channels 1 and 40, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel and `Null` none (which would silence the device). With ADR enabled the network server sets spreading factor, bandwidth and TX power; with ADR disabled the device sends at the spreading factor you choose and the TX power is defined by the LoRa Alliance. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Radio settings are family settings.** Class C only, port 85, LoRaWAN 1.0.2 or 1.0.3, AppEUI `24E124C0002A0001`, the full WS-family band list and the US915/AU915 channel index 8–15 on a Milesight gateway. There is no Channel Mode setting as on the WS51x. If the WS502 will command a D2D peer, set the RX2 data rate and frequency and the shared D2D key here first: the controller role is driven by the button, and Button Status adds the button state to the packet.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet, and remember that a Class C device that has lost its join is still powered and listening, so a silent switch usually means a join or band problem rather than a flat battery.

**Button, LED and factory reset.**

**Indicator and reset.** One ice-blue indicator per button; `ff 2f` sets the behaviour of the indicator (off, on when the button is off, on when the button is on) and does not affect the reset blink. Hold any button more than 10 seconds for the hardware reset; `ff 5e` disables reset via the button over downlink. The button lock (`ff 25` with `0080`) blocks both buttons from switching the load.

**After power is restored.** A mains switch has one setting a battery sensor never needs: what the relays do when the supply comes back. The guide calls this "When Power is Restored" on the WS50x, WS51x and WS52x and "The device returns to the power supply state" on the WS558; in each case the outputs follow the configured choice rather than an assumed default. Decide the choice per site before deployment — a circuit that comes back on after an outage is expected for lighting but not for a heater or a machine — write the decision into the commissioning record, and prove it with one planned power cut while someone watches the load.

### Downlink control, Milesight D2D and platform integration

**Per-gang relay control is a two-byte command with no type byte.** `08 10 ff` off L1, `08 11 ff` on L1, `08 20 ff` off L2, `08 22 ff` on L2, `08 30 ff` off both and `08 33 ff` on both. The guide prints `22` where symmetry with `11` suggests `21` — verify on a unit before hard-coding it. General commands, locks, the consumption accumulator and the LED work exactly as on the WS501: `ff 10 ff`, `ff 03`, `ff 25`, `ff 26`, `ff 27 ff`, `ff 28 ff`, `ff 2f`, `ff 5e`.

**A Class C downlink does not wait for an uplink.** Unlike the battery sensors in earlier batches, this family keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a queued command without waiting for the next report. Two conditions still have to be met. The network server must know the device is Class C, or it will hold the command back until the next uplink; and the RX2 data rate and RX2 frequency in ToolBox must match the server's receive parameters for the region, because a Class C device listens on RX2 only. When a command appears to do nothing, check in this order: the device is joined and reporting, the server has the device class as C, the RX2 settings agree, the application port is 85, and the command length matches the table exactly. After a configuration downlink, read the device back in ToolBox, or watch the next uplink for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model, except the relay control commands, which use channel `08` with no type byte at all (WS50x, WS51x and WS52x) or with a two-byte payload after the channel (WS558). Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time it was sent and the observed result.

**One delay task, addressed per gang.** `ff 22` + `00` + UINT16 seconds + switch code, with the switch codes of the `08` table: `10` off L1, `11` on L1, `20` off L2, `22` on L2, `30` off both, `33` on both. `ff22003c0011` switches L1 on after 60 s; the guide's prose prints `0f22` for it. Adding a second task overwrites the first, and `ff 23 00ff` deletes the task, so a schedule that needs two timed actions per gang belongs in the network server.

**Decoding and platform integration.** **D2D dual-control is documented for this model.** WS502 is controller and agent: as controller its button sends a 2-byte command (0x0000–0xffff) on the shared key and RX2 settings, with Button Status and LoRa Uplink as options; as agent it takes up to 16 command rules with on, off or inverse actions. The guide's worked pair is two WS50x wall switches, switch 1 controlling and switch 2 on the same command set to inverse — a two-way lighting circuit without extra wiring.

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

**Acceptance: prove both gangs and the shared total.** With the breaker off, confirm the neutral and both switched lives; re-energise and press each button, watching for the click and for the right bit in `08 29`. Then `0811ff`, `0822ff`, `0830ff` and `0833ff` from the server, each followed by the expected change report, plus one delay task and one planned breaker trip for the power-restore state. Record the loads per gang so the 10 A total is written down, not assumed.

**Maintenance is inspection, firmware and the evidence trail.** There is no battery to replace in this batch, so the routine check is physical and electrical: confirm the load still switches from the button and from a downlink, compare the reported voltage and current against a clamp meter, look for discolouration or a warm terminal, check that the front panel and the wall box are secure, and confirm the reporting interval is still what the record says. Re-read the device in ToolBox once a year and archive the template. When firmware changes, record the version before and after, retest one unit, and note in the asset record that the payload layout was re-verified.

**Maintenance.** Press both buttons, compare the shared voltage, current and power against a clamp meter, look for a warm or discoloured terminal, confirm the reported interval and lock state, and re-read the device in ToolBox. Because the two relays share one enclosure, a fault that trips one gang is worth checking on the other: a load over the shared total shows up as heat at the plate, not as a payload error. Archive the template after every firmware change.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys, multicast keys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Physical access matters as much as the keys: the button lock stops a passer-by from toggling the load or factory-resetting the device, and the reset lock stops accidental resets, but neither is a substitute for putting the device in a locked enclosure. Keep ToolBox and the firmware under a change process, download firmware only from Milesight, and avoid posting screenshots that show device EUIs, keys or live occupancy data in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result and the configuration screenshot will be resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port, command length, button lock, overcurrent threshold, RX2 settings, power-restore state — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the byte.** Give the model (`WS502`), the part number as quoted, hardware and software versions, DevEUI, gateway, network server, the hex sent, the change report received and the loads connected. Milesight lists `iot.support@milesight.com`, support.milesight-iot.com and a resource download centre. For the asset record: circuit per gang, load per gang, the shared total, band, interval, button-lock and power-restore state, D2D role and command map, and the template owner.

**A handover record for the asset register.** Record the site and room, the circuit the device controls and its load type and rating, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, overcurrent alarm and protection thresholds, button lock and reset lock state, the power-restore setting, the RX2 and D2D settings if used, the mounting position, the installation date, the commissioning date, who owns the ToolBox password, the electrician who certified the wiring, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS502 2-gang smart wall switch](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws502-smart-wall-switch-small.png)

_The WS502 is the 2-gang member of the WS50x family: two buttons, two SPST relays and the same 86 × 86 × 40 mm plate as the WS501. Image: Milesight._ ![WS50x three-wire wiring requirement](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-3-wire.png)

_Both gangs sit on the same 3-wire feed: live, neutral and two switched lives. The two relays share one 10 A total. Image: Milesight._ ![WS50x smart wall switch controlling a room light](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-light-off.jpg)

_Each button toggles its own relay. L1 is reported on bit 0 of `08 29`, L2 on bit 1, and each gang has its own changing flag. Image: Milesight._ ![WS50x power measurement in Milesight IoT Cloud](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-power-measurement.jpg)

_The metered block is taken at the switch terminals and covers both gangs together — there is no per-gang energy reading. Image: Milesight._ ![WS50x dashboard in Milesight IoT Cloud](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-milesight-iot-cloud.jpg)

_Milesight IoT Cloud shows the two relay states and the shared electrical values on one dashboard; a platform can also split them from the `08 29` bit mask. Image: Milesight._ ![WS50x installation, step 2](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-installation-2.png)

_The plate fixes to the pattress box with the two supplied screws. The 2-gang model is offered in the 86 mm format only, not the 120 type. Image: Milesight._ ![WS50x NFC configuration with ToolBox, step 2](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-nfc-configuration-2.png)

_After writing, read the device again to prove the settings took. Both gangs are configured from the same ToolBox session. Image: Milesight._ ![WS50x wall switch beside a phone running ToolBox](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws50x/ws50x-smart-wall-switch-phone-off.png)

_WS501 and WS502 share the WS50x guide, so the ToolBox screens and the downlink table are the same; only the gang bits and the total current differ. Image: Milesight._ ![Milesight WS50x smart wall switch family](https://www.milesight.com/static/og/en/iot/product/lorawan-sensor/lorawan-smart-wall-switch-ws50x.png)

_The family matrix: WS501 in 86 type (`3W-W11-EU`) and 120 type (`3W-W12-US`), WS502 2-gang in 86 type. Image: Milesight._

### Official downloads and reference conflicts

| Official source                        | Link                                                                          |
| -------------------------------------- | ----------------------------------------------------------------------------- |
| WS50x product page (WS501 and WS502)   | https://www.milesight.com/iot/product/lorawan-sensor/ws50x                    |
| WS50x datasheet                        | https://resource.milesight.com/milesight/iot/document/ws50x-datasheet-en.pdf  |
| WS50x user guide (V1.3, 23 April 2025) | https://resource.milesight.com/milesight/iot/document/ws50x-user-guide-en.pdf |
| Milesight SensorDecoders               | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **No dedicated WS502 page.** WS501 and WS502 share the WS50x family page, datasheet and guide; there is no `/ws502` product URL.
2. **WS502 part number.** The datasheet ordering table prints no part number on the WS502 line; the guide's applicability table gives `WS502 (PN: 3W-W11-EU)`.
3. **`22` for "switch on L2".** The downlink table lists `20` for L2 off and `22` for L2 on; symmetry with `11` would suggest `21`. Confirm on hardware.
4. **Typo in the delay-task example.** Prose prints `0f22 003c0011`; table and command list give `ff 22`.
5. **Active power missing from the worked example.** `04 80` is listed but absent from the WS50x example string.
6. **Overcurrent protection without a documented command.** The datasheet lists it; the WS50x guide has no threshold command. The `ff 24`/`ff 30` commands belong to the WS51x/WS52x guides.
7. **2-wire variant removed** in guide V1.2 (22 January 2025); V1.1 had listed it.
8. **Indicator wording.** The `ff 2f` values read "indicator on when button is off" and "on when button is on" — interpreted as locator versus state indication; confirm the effect visually.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS501 1-gang wall switch](milesight-ws501-smart-wall-switch.md) · [WS513 in-wall smart socket](milesight-ws513-in-wall-smart-socket.md) · [WS523 smart portable socket](milesight-ws523-portable-socket.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
