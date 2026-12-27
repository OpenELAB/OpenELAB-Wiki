---
description: >-
  Milesight WT201 and WT211 LoRaWAN smart thermostat guide: 24 VAC HVAC
  controller for heat pumps and conventional systems, 4.2-inch display, seven
  schedule types with 16 periods, occupancy mode, dual t
keywords:
  - Milesight WT201
  - WT201 smart thermostat
  - WT211 thermostat
  - MIL-WT201-868M
  - LoRaWAN thermostat
  - 24VAC thermostat
  - WT201 datasheet
  - WT201 user guide
  - WT201 payload
  - WT201 downlink
  - heat pump thermostat
  - WT2x1
  - Milesight thermostat
  - HVAC controller
  - D2D thermostat
  - occupancy mode
  - thermostat schedule
  - BACnet thermostat
  - WT201 wiring
  - OpenELAB wiki
---

# Milesight WT201 and WT211 Smart Thermostat: 24 VAC HVAC Controller, 4.2-Inch Display, Schedules, Pay

{% hint style="info" %}
**The Milesight WT201 — and its higher-current sibling the WT211 — is a LoRaWAN thermostat and 24 VAC HVAC controller for heat pumps, air conditioners, boilers, furnaces, air-handling units and PTAC units. A 4.2-inch segment LCD shows temperature, humidity, mode, fan state and the active schedule; five buttons drive it locally, an NFC area and the ToolBox app configure it, and a dry-contact input reads a hotel room card. It is a fixed Class C end device on FPort 85 with OTAA or ABP join, supports conventional 2H/2C and heat-pump systems up to 4H/2C or 3H/2C plus one stage of auxiliary heat, holds seven schedule types with up to 16 periods each, and adds occupancy mode, dual target temperatures, D2D controller and agent roles, multicast, 1,000 local records and FUOTA.**
{% endhint %}

### What the WT2x1 is — and what it is not

The WT201 and WT211 share one datasheet, one user guide and one payload protocol — Milesight calls the pair the **WT2x1** — and they differ in one place only: how much relay current they can switch. The WT201 is the 24 VAC model with a 150 mA typical relay draw and a 1 A maximum; the WT211 is the same thermostat with a relay rated 1 A typical, 3 A per channel and 5 A total, a wire crimp cap in the box and a jumper between RC and RH instead of the WT201's DIP switch. Everything else on this page — the display, the terminal set, the schedules, the payloads and the downlinks — is common to both, so the order code is what decides which one a project needs: a single 24 VAC zone valve or a furnace control board is WT201 work, while a larger contactor, a fan coil or a second transformer needs the WT211.

The WT2x1 is not the radiator thermostat line: it needs 24 VAC, drives relays rather than a radiator pin, and its job is the HVAC system — compressor, fan, reversing valve, auxiliary heat, emergency heat. It is the thermostat a hotel floor puts on every room loop and a small office puts on a rooftop unit, where one device has to both schedule the plant and name the relay states to a building management system.

| Not this                                                       | Consequence                                                                                                                                                                                                                                       |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A high-voltage or millivolt thermostat                         | 24 VAC ±15 % only. If the old thermostat's wires are labelled L1 and L2 or carry 110 V, 120 V or 240 V markings, the guide says stop — the WT2x1 is not compatible and must not be installed.                                                     |
| A drop-in replacement where there is no C wire                 | The installation prerequisites require a C (common) wire. Without one, a C-Wire Power Extender Kit (PEK) is the documented route — the PEK is a wiring option in the wiring settings, and Milesight has to be contacted for it.                   |
| A battery thermostat                                           | It runs from the HVAC system's 24 VAC transformer, at under 1.2 W. The RTC holds the clock for 72 hours without power, which is long enough to survive an outage, not long enough to make the unit independent of mains.                          |
| A heat meter or an energy meter                                | It reports room temperature, humidity, setpoint, mode, fan state and relay bitmask — what it commanded, not how much heat or gas flowed. There is no flow input and no energy total.                                                              |
| A reference thermometer or hygrometer                          | ±0.5 °C from 0 to 60 °C and ±3 % RH from 40 to 85 % RH, and the guide states the device is not intended for use as a reference sensor. Calibration is a single temperature or humidity offset.                                                    |
| A thermostat whose schedule always owns the setpoint           | Control permission is either Thermostat, where the device schedules and the buttons own the setpoint, or Remote Control, where the platform drives each relay directly: in Remote Control there is no schedule in charge and local storage stops. |
| A thermostat that needs a gateway for every decision           | The D2D controller can send a 2-byte command to other Milesight devices when its schedule switches, with no gateway in the path; the D2D agent turns such a command into a system on/off or a schedule switch.                                    |
| A device that can be wired without reading its wiring settings | The WT2x1 is told which terminals are populated (`ff ca`) and reports its capability (`ff cb`). Until the wiring settings match the actual wires, the control stages, mode options and protections it offers are guesses.                         |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one WT201 row and no WT211 row:

| Workbook row | SKU              | Listing                                  | Price (snapshot) |
| ------------ | ---------------- | ---------------------------------------- | ---------------- |
| 126          | `MIL-WT201-868M` | Milesight WT201 LoRaWAN Smart Thermostat | €139.11          |

The SKU is URL-derived, the `-868` suffix is the EU868 band and the `M` suffix is Milesight's model suffix — read the exact band and order code on the label rather than inferring it from the listing. The datasheet lists **IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4**, with 16 dBm at 868 MHz and 22 dBm at 915 MHz. The price is a December 2026 retail snapshot of the thermostat alone: no gateway, no transformer and no wiring, and the packing list below is what is in the box.

| Packing list item      | Quantity | Notes                                                                                     |
| ---------------------- | -------- | ----------------------------------------------------------------------------------------- |
| Smart Thermostat       | 1        | Display, five buttons, NFC area, back USB-C port                                          |
| Wiring Backplate       | 1        | Terminal block for the HVAC wires; snaps onto the thermostat                              |
| Decorative Cover Plate | 1        | Covers the holes the old thermostat left in the wall and reduces draughts behind the unit |
| Wall Mount Kits        | 4        | Plugs and screws for the two mounting holes                                               |
| Fixing Screw           | 1        | Fixes the bottom of the thermostat to the backplate after it is seated                    |
| Wire Label Sticker     | 1        | For labelling the old wires before they are disconnected                                  |
| Warranty Card          | 1        | —                                                                                         |
| Quick Guide            | 1        | —                                                                                         |
| Wire Crimp Cap         | 1        | **WT211 only** — for the RC/RH jumper when a single transformer feeds the unit            |

**Three things in that list deserve a second look.** The decorative cover plate is not cosmetic: it covers the wall holes the old thermostat left and cuts the airflow from them that would otherwise reach the sensor sitting 21 mm off the wall. The fixing screw is the only thing that stops the front being pulled off the backplate. And the wire crimp cap is **WT211 only**, because the WT211 makes its single-transformer link with a crimped jumper while the WT201 uses a DIP switch.

| Property                            | WT201                           | WT211                                                              |
| ----------------------------------- | ------------------------------- | ------------------------------------------------------------------ |
| Relay rating                        | 24 VAC, 150 mA typical, 1 A max | 24 VAC, 1 A typical, 3 A max per channel, 5 A max total            |
| Power supply                        | 24 VAC ±15 %                    | 24 VAC ±15 %                                                       |
| Power consumption                   | Under 1.2 W                     | Under 1.2 W                                                        |
| Power jumper                        | DIP switch: RC\&RH or Only RC   | Jumper across RC–RH (kept for single transformer, removed for two) |
| In the box                          | Wall mount kits, fixing screw   | The same plus the wire crimp cap                                   |
| Display, terminals, radio, protocol | Identical                       | Identical                                                          |

### Hardware: the 4.2-inch display, five buttons, the backplate and the DIP switch

| Element             | Documented behaviour                                                                                                                                                                           |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Display             | 4.2-inch LCD segment code screen with white backlight; shows time, child lock, network status, humidity, temperature, schedule plan, temperature control mode, target temperature and fan mode |
| Button 1            | Turns the temperature control system on or off; also the first button of the reboot and reset combinations                                                                                     |
| Button 2 / Button 3 | Raise / lower the target temperature by 0.5 or 1 °C according to the resolution setting — when control permission is Thermostat                                                                |
| Button 4            | Switches the fan mode — when control permission is Thermostat                                                                                                                                  |
| Button 5            | Switches the temperature control mode — when control permission is Thermostat                                                                                                                  |
| NFC area            | Front face; contact point for the Milesight ToolBox app and for adding D2D sensors                                                                                                             |
| USB Type-C port     | On the back; power supply during configuration and a device console                                                                                                                            |
| DIP switch          | WT201 only, on the back plate: RC\&RH for a two-transformer system, Only RC for a single-transformer system                                                                                    |
| Sensors             | MEMS (CMOSens) temperature −20 to 60 °C, humidity 0 to 100 % RH                                                                                                                                |
| Body                | 113 × 110 × 21 mm, 172 g, PC + ABS (UL94 V0), white; IP30                                                                                                                                      |

**The screen is the field engineer's first diagnostic.** The network icon blinks when the device is de-activated, stays static when it is activated and blinks twice as an uplink is sent; the child-lock icon is static when every button is locked and appears only when a locked button is pressed when the lock is partial; and the schedule plan field names the schedule that is running. Check all three before connecting a laptop: a thermostat that has not joined and an empty schedule look identical in a dashboard.

**The two-button reset combinations are the only way back from a lost password or a bad template.** Holding Button 1 and Button 5 together for more than 3 s reboots the device — the screen blinks slowly; holding the same pair for more than 10 s resets it to factory defaults — the screen blinks quickly. On a WT2x1 the reset matters more than on a radiator thermostat: the NFC password, the wiring settings and the schedule are all device state, so the wiring settings must be restored before the thermostat can control the system again.

**The backplate hides one decision that has to be made before the wires go in.** The DIP switch on the WT201 (or the RC–RH jumper on the WT211) tells the thermostat whether heating and cooling come from one transformer or two; the guide warns that a mismatch "may cause the thermostat to malfunction or even become damaged". Photograph the switch position, then photograph the wires, then wire.

### Uplink payloads: the channel/type grammar, the basic information frame and the periodic frame

Every WT2x1 message on FPort 85 is a sequence of channel/type pairs followed by their data bytes: a channel byte, a type byte, then N data bytes — except for a handful of one-byte system records where the channel is `ff`. Multi-byte integers are little-endian, temperatures are INT16 ÷ 10, humidity is UINT8 ÷ 2. There is no frame header and no checksum: a decoder that has lost its place in the byte stream has no way to find it again, so parse the whole frame from the first byte and reject the frame if the pairs do not consume it exactly.

**Basic information packet.** Reported after joining and after a reset. It is the device's own statement of what it is.

| Channel | Type | Bytes | Meaning                                                                |
| ------- | ---- | ----- | ---------------------------------------------------------------------- |
| `ff`    | `01` | 1     | Protocol version, e.g. `01` = V1                                       |
| `ff`    | `09` | 2     | Hardware version, e.g. `02 10` → V2.1                                  |
| `ff`    | `0a` | 2     | Firmware version, e.g. `01 01` → V1.1                                  |
| `ff`    | `0b` | 1     | Device status, `ff` = power on                                         |
| `ff`    | `0f` | 1     | Work mode: `00` Class A, `01` Class B, `02` Class C, `03` Class C to B |
| `ff`    | `16` | 8     | Serial number, 16 digits                                               |
| `ff`    | `fe` | 1     | Reset event, `ff`; reported only after a reset                         |
| `ff`    | `ff` | 2     | TSL version, e.g. `01 00` → V1.0                                       |
| `ff`    | `ca` | 3     | Wiring settings — see below                                            |
| `ff`    | `cb` | 3     | Supported modes and stages — see below                                 |

**The wiring record is three bitfields, and it is the one to check first.** Byte 1 carries W1 (bits 7–6), O/B (5–4), G/GH (3–2) and Y1 (1–0); byte 2 carries W2/AUX (7–6, where `00` is disabled, `01` is W2 and `10` is AUX), PEK (5–4), DI (3–2) and E (1–0); byte 3 is `00` disabled, `01` Y2 or `02` GL. The worked example in the protocol, `05 04 01`, therefore reads as G/GH and Y1 enabled, DI enabled and Y2 enabled.

**The supported-mode record is the device's capability statement.** Byte 1 is a bit field — bit 3 Auto, bit 2 Cool, bit 1 EM Heat, bit 0 Heat; byte 2 the heating stages (`00` none, `01` stage 1, `03` stage 2, `07` stage 3, `0f` stage 4, `1f` stage 5); byte 3 the cooling stages (`00` none, `01` stage 1, `03` stage 2, `07` stage 3). The protocol's example `04 00 03` reports Cool only, no heating stage and up to two cooling stages — what a cooling-only wiring should produce, and a quick way to catch a wire never enabled in software.

Milesight's basic-information example, `ff0bff ff0101 ff166791d19604050005 ff090210 ff0a0101 ff0f02 ffff0100 ffcb040003 ffca050401`, decodes as power on, protocol V1, serial `6791d19604050005`, hardware `02 10` → V2.1, firmware `01 01` → V1.1, work mode `02` → **Class C**, TSL `01 00` → V1.0, supported mode `04 00 03` (Cool, no heat, up to stage-2 cooling) and wiring `05 04 01` (G/GH, Y1, DI, Y2).

**Periodic data packet.** Reported every reporting interval (default 10 minutes) and immediately when a parameter that the protocol lists as a trigger changes: target temperature, temperature control mode, fan mode, system status, relay status under Remote Control permission, or relay status under thermostat control when the relay change report is enabled.

| Channel | Type        | Bytes | Meaning                                                                                                                                                   |
| ------- | ----------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `03`    | `67`        | 2     | Ambient temperature, INT16 ÷ 10, °C                                                                                                                       |
| `04`    | `67`        | 2     | Target temperature — or heating target in dual-target mode                                                                                                |
| `0b`    | `67`        | 2     | Cooling target temperature (dual target)                                                                                                                  |
| `05`    | `e7`        | 1     | Temperature control status and mode                                                                                                                       |
| `06`    | `e8`        | 1     | Fan status and mode                                                                                                                                       |
| `07`    | `bc`        | 1     | Schedule plan: `00` not executed, `01` Wake, `02` Away, `03` Home, `04` Sleep, `05` Occupied, `06` Unoccupied, `07` ECO                                   |
| `07`    | `e9`        | 1     | Data source: `01` Embedded, `02` LoRa, `03` D2D                                                                                                           |
| `08`    | `8e`        | 1     | System status: `00` off, `01` on                                                                                                                          |
| `09`    | `68`        | 1     | Humidity, UINT8 ÷ 2, % RH                                                                                                                                 |
| `0a`    | `6e`        | 1     | Relay status bitmask: bit 6 O/B, 5 G/GH, 4 E, 3 W2/AUX, 2 W1, 1 Y2/GL, 0 Y1                                                                               |
| `b3`    | `67`        | 1     | Temperature exception: `01` read failed, `02` out of range                                                                                                |
| `b9`    | `68`        | 1     | Humidity exception: `01` read failed, `02` out of range                                                                                                   |
| `ff`    | `fa`        | 3     | Target temperature with mode — byte 1 `00` Heat, `01` EM Heat, `02` Cool, `03` Auto, `04` Auto-Heat, `05` Auto-Cool; bytes 2–3 target INT16 ÷ 10, 5–35 °C |
| `f9`    | `64` – `69` | 2     | Occupancy targets: `64` cooling / `65` heating when Occupied, `66` / `67` when Unoccupied, `68` / `69` when Occupancy is Off                              |

**The status byte packs two fields that decoders routinely confuse.** High nibble: `0` standby, `1`–`4` stage 1–4 heat, `5` EM heat, `6` stage 1 cool, `7` stage 2 cool, `8` stage 5 heat, `9` stage 3 cool. Low nibble: `00` Heat, `01` EM Heat, `10` Cool, `11` Auto. The fan byte splits the same way: bits 3–2 are `00` standby, `01` high speed, `10` low speed, `11` on; bits 1–0 are `00` Auto, `01` On, `10` Circulate, `11` disabled.

**Worked example, control permission Thermostat.** `03 67 11 01 04 67 fa 00 05 e7 72 06 e8 06 07 bc 00 08 8e 01 09 68 44 07 e9 01 f9 68 fa 00` reads as: ambient `11 01` → 0x0111 = 273 → 27.3 °C; target `fa 00` → 0x00fa = 250 → 25.0 °C; `72` → high nibble 7 = stage-2 cool, low nibble 2 = Cool; `06` → high nibble 0 = fan standby, low nibble 2 = Circulate; schedule `00` not executed; system on; humidity `44` = 68 ÷ 2 = 34 % RH; data source Embedded; occupancy-Off cooling target `fa 00` = 25.0 °C.

**Worked example, control permission Remote Control.** `03 67 11 01 08 8e 01 09 68 44 0a 6e 00` carries the temperature, system status, humidity and the relay bitmask `00` — every relay disconnected, because in Remote Control the platform, not the thermostat, decides which relays close.

**Alarm packets.** `83 67` carries three bytes — the temperature INT16 ÷ 10 and an alarm type: `01` emergency heating timeout, `02` auxiliary heating timeout, `03` persistent low temperature, `04` release, `05` persistent high temperature, `06` release, `07` freeze protection, `08` release, `09` temperature threshold, `0a` release. The threshold example `83 67 14 01 09` is 0x0114 = 276 → 27.6 °C with alarm type `09`. `f9 40` is a seven-byte target-temperature-range alarm (mode, target, minimum, maximum) and `87 e9` a two-byte data-source alarm (`87 e9 01 01` = Embedded, status 1).

**Status-change packets.** A change of control permission reports `ff f6` (`00` Thermostat, `01` Remote Control); a wiring change re-reports `ff cb` and `ff ca`; a relay change reports `0a 6e`; and a periodic report follows any target, mode, fan or system change.

**Historical data packet.** Retransmission uses a different frame: `20 ce` plus 13 bytes — a 4-byte Unix timestamp, a 2-byte mode-and-status word, the target (or cooling target), the heating target (`ffff` when there is none), the ambient temperature and the humidity. `20 ce e0 f6 2c 65 41 00 15 01 ff ff f6 00 4e` is timestamp 1697445600 s, mode and status `41 00` → 0x0041 = standby, Cool, fan off, fan Auto, system on; target 0x0115 = 277 → 27.7 °C; no heating target; ambient 0x00f6 = 246 → 24.6 °C; humidity 0x4e = 78 ÷ 2 = 39 % RH.

### Downlink commands: reply codes, the write families and the schedule sequence

A command that asks for confirmation is answered on the same port by the same channel and type followed by a return code — `00` success, `01` not allowed, `02` out of range. In practice `01` is nearly always an authority refusal: the `f9` thermostat commands apply only while control permission is Thermostat, and after `ff f6 01` (Remote Control) the device accepts the relay instruction `ff f7` and the offline rule `ff f8` instead. Send `ff f6 00` to hand control back to the schedule and the buttons.

| Purpose                              | Command          | Bytes | Worked example                                             |
| ------------------------------------ | ---------------- | ----- | ---------------------------------------------------------- |
| Control permission                   | `ff f6`          | 1     | `ff f6 01` Remote Control; `ff f6 00` Thermostat           |
| System on or off                     | `ff c5`          | 1     | `ff c5 01` on                                              |
| System, mode and target in one write | `f9 45`          | 4     | `f9 45 01 02 fa 00` → on, Cool, 25.0 °C                    |
| Mode and target                      | `ff b7`          | 2     | `ff b7 02 19` → Cool, 25 °C                                |
| Target only                          | `ff fa`          | 3     | `ff fa 02 d8 00` → Cool, 21.6 °C                           |
| Fan mode                             | `ff b6`          | 1     | `ff b6 01` On; `00` Auto, `02` Circulate                   |
| Enabled modes                        | `f9 5d`          | 1     | `f9 5d 0d` → Heat, Cool and Auto                           |
| Wiring settings                      | `ff ca`          | 3     | `ff ca 55 00 01` → W1, O/B, G/GH, Y1 enabled, Y2 wired     |
| Freeze protection                    | `ff b0`          | 3     | `ff b0 01 0a 00` → enabled at 1.0 °C                       |
| Reporting interval                   | `ff 8e`          | 3     | `ff 8e 00 14 00` → 20 minutes                              |
| Temperature unit                     | `ff eb`          | 1     | `ff eb 00` °C (factory default °F)                         |
| Schedule switch                      | `ff c2`          | 1     | `ff c2 02` → Home                                          |
| Schedule content, single target      | `f9 5e`          | 7     | `f9 5e 00 03 01 e6 00 0a 14` → Wake, Auto, fan On, 23.0 °C |
| Schedule time                        | `ff c9`          | 6     | `ff c9 00 00 01 3e 86 01` → Wake period 0, Mon–Fri, 06:30  |
| Time zone                            | `ff bd`          | 2     | `ff bd 10 ff` → UTC−4                                      |
| Data storage, retransmission         | `ff 68`, `ff 69` | 1     | `ff 68 01`, `ff 69 01`                                     |
| Temperature threshold                | `ff 06`          | 9     | `ff 06 01 64 00 00 00 00 00 00` → alarm below 10.0 °C      |
| Query the periodic packet            | `ff 28`          | 1     | `ff 28 01`                                                 |
| Query a history range                | `fd 6c`          | 8     | `fd 6c 88 f4 2c 65 e0 f6 2c 65` → 1697445000–1697445600 s  |
| Room card behaviour                  | `ff c1`          | 4     | `ff c1 01 01 01 00` → enabled, insert Wake, remove Away    |
| D2D agent enable                     | `ff c7`          | 1     | `ff c7 22` → agent on                                      |

**The schedule is written in three movements, and the day bitmask is what goes wrong.** `ff c9` sets the time: byte 1 the schedule type (00 Wake … 06 ECO), byte 2 the period ID (0–15), byte 3 the enable flag, byte 4 the repeat-day bitmask, bytes 5–6 the start time in minutes after midnight. The protocol numbers bit 0 as Monday, so `3e` = 0011 1110 is Monday–Friday and `86` = 1000 0110 is Saturday and Sunday; no two periods in one schedule may share a start time. `f9 5e` then sets what that schedule type does — mode, fan mode, target and two tolerances — with `f9 59` as the nine-byte dual-target form for Auto. Only after both writes does `ff c2` make it the running plan.

**A query is answered with two frames.** `ff 28 01` returns the periodic packet on demand. `fd 6b` (one timestamp) or `fd 6c` (a range) starts a history export, which needs data storage enabled and the clock synced: the device replies `fc 6b` or `fc 6c` with a result code — `00` success, `01` time invalid, `02` no data — and then sends the stored records as `20 ce` frames at the interval set by `ff 6a 01 <seconds>`, which is a different command from the retransmission interval `ff 6a 00 <seconds>`. `fd 6d ff` stops the export.

### LoRaWAN radio: fixed Class C, the join rule and the two D2D roles

The joining material is the table above: AppEUI `24E124C0002A0001`, FPort 85, OTAA or ABP, LoRaWAN 1.0.2 or 1.0.3. Since Q4 2025 the default AppKey is the Device EUI written twice; earlier units use `5572404C696E6B4C6F52613230313823`, which is also the default for both ABP session keys, with the DevAddr taken from the 5th to 12th digit of the serial number. Rejoin Mode makes the device send a LinkCheckReq and increment its counter each time; confirmed mode resends a packet once if no acknowledgement arrives.

**The class is fixed at C and that is the defining fact about this radio.** A heat-pump thermostat has mains power, so it listens whenever it is not transmitting: a setpoint, a mode or a relay instruction lands at once rather than waiting for the next report. The network server therefore has to use the RX2 data rate and frequency the guide lists per band: a downlink that works on a Class A test device will not necessarily reach this one until RX2 matches. For US915 and AU915 the channel index is set per sub-band (1–40, All, or Null, 8–15 being the usual gateway default). Multicast groups 1–4 are enabled with the bitfield in `ff 82`, `f5` opening groups 1 and 3 for control; a Class C receiver is always listening, so multicast needs no ping-slot scheduling.

**Two device-to-device roles sit beside the network path.** As a _D2D data receiving_ device the WT2x1 can read up to five Milesight sensors listed by EUI (`f9 3e`, bytes 1–9 for index 0–4, all zeros to delete one) and use their averaged values as its temperature source. As a _D2D controller_ (`ff c7 11`) it sends a two-byte command when a chosen schedule type begins — `ff 96` takes the schedule type, enable, whether to also send a LoRa uplink, and the two command bytes — and as a _D2D agent_ (`ff c7 22`) it holds up to sixteen rules that turn a received command into system off, system on or one of the seven schedule types (`ff 83`, command ID 0–15, enable, two command bytes, action). All of it runs on the default D2D key `…1823`, and both radios must share the same RX2 setting. D2D is also one of the three data sources: Embedded, LoRa (values pushed from the network server with `03 64 00 ff`) or D2D.

**Time is the one thing the radio can carry for free on 1.0.3.** `ff 4a ff` asks the device to sync from the network server, which it also does on its own every five days; only the clock syncs, not the time zone. A deployment that never sends `ff bd`, `f9 2f` or `ff ba` will run its schedule on the offset the installer last wrote — and the factory default for the temperature unit is Fahrenheit, so the first order of business on a new unit is `ff eb 00` before anyone reads a setpoint.

### Power, relay ratings and environmental limits

The WT2x1 is powered by the HVAC transformer at 24 VAC ±15 % and draws under 1.2 W, which includes the display, the radio and the relays at rest. What it can switch is the WT201's boundary: 24 VAC, 150 mA typical, 1 A maximum. The WT211 raises the same relay to 1 A typical, 3 A per channel and 5 A total. Neither model switches line voltage, and the guide's installation rule is explicit: if the wires are labelled L1 and L2 or carry 110, 120 or 240 V markings, stop.

| Quantity            | Documented value                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Ambient temperature | MEMS sensor, −20 to 60 °C, ±0.5 °C from 0 to 60 °C and ±1 °C from −20 to 0 °C; reported at 0.1 °C, displayed at 0.5 °C |
| Relative humidity   | 0 to 100 % RH, ±3 % RH from 40 to 85 % RH and ±5 % RH elsewhere; reported at 0.5 % RH, displayed at 1 % RH             |
| Digital input       | One dry contact on `DI` with `GND` — room card, keycard or magnet; it is the input the room card function reads        |
| Clock               | Real-time clock retained for 72 hours without power                                                                    |
| Local storage       | 1,000 records; storage stops while control permission is Remote Control                                                |
| Environment         | −20 to 60 °C, 0 to 95 % RH non-condensing, IP30, indoor                                                                |
| Enclosure           | PC + ABS, UL94 V0, white, 172 g, 113 × 110 × 21 mm                                                                     |

The temperature and humidity accuracies are the reason the "Not this" table refuses the word reference: ±0.5 °C and ±3 % RH are control-grade figures, not instrument-grade, and Milesight states the device is not intended for use as a reference sensor. The 0.1 °C report and the 0.5 °C display are different resolutions of the same reading, and a decoder that compares the screen to the payload will find them disagree by up to a quarter of a degree. Calibration is a single offset per quantity — `ff ab` for temperature (±60 °C, INT16 ÷ 10, `ff ab 01 fd ff` = −0.3 °C) and `ff f9` for humidity (±100 % RH) — and both apply only while the data source is Embedded.

### Settings, thresholds and the seven schedule types

**Seven schedule types, sixteen periods each.** The WT2x1 runs Wake, Away, Home, Sleep, Occupied, Unoccupied and ECO, and each type holds up to 16 timed periods with its own mode, fan mode and target. It is a different shape from the WT10x radiator thermostat, whose sixteen events share one heating period. Occupancy Mode (`f9 27`: `01` off by default, `02` Occupied, `03` Unoccupied) narrows the schedule to the Occupied and Unoccupied types, and the Occupied Delay (`f9 28`, 1–60 minutes, `ff` disables) is how long the device waits before dropping from Occupied to Unoccupied by itself. Targets and tolerances are separate registers for the two states — `f9 64`/`f9 65` cooling and heating targets when Occupied, `f9 66`/`f9 67` when Unoccupied, with tolerances `f9 6a`–`f9 6d` (default 1 °C occupied, 2 °C unoccupied) and a Deadband `f9 32` (1–10 °C, default 5 °C; `f9 32 14` sets 2 °C) that keeps a dual-target Auto installation from heating and cooling against itself.

**The control loop has more knobs than the buttons show.** Target Temperature Resolution `f9 41` chooses 0.5 or 1 °C; Regulation Range `f9 42` bounds the target per mode (five bytes: mode, minimum INT16 ÷ 10, maximum INT16 ÷ 10, with a maximum at least 1 °C above the minimum — `f9 42 02 96 00 2c 01` is Cool 15.0–30.0 °C); `f9 58` switches between single and dual target; `ff b8` sets the single-target tolerance pair and `f9 5a` the dual-target heating or cooling tolerance; `f9 2b` makes the tolerance unilateral. For multi-stage equipment the stage thresholds are ΔT1 and ΔT2 (`f9 43`, `f9 23`, `f9 24`; default 3 °C and 5 °C, ΔT2 greater than ΔT1), the stage-up switch (`ff b9`) decides how long a temperature must sit still before a higher stage engages, and Setforward/Setback (`f9 1b`) enables both offsets. The fan has its own set: `ff b6` for Auto, On or Circulate; `f9 06` for the circulate period (5–55 min/h, default 30); `f9 44` or `f9 20`/`f9 21` for the fan delay under Auto (1–3,600 s, default 60); `f9 07` for humidity regulation, which only acts in fan Auto; and `f9 0a` for its tolerance against the range in `f9 09`.

**Alarms and thresholds are one nine-byte register.** `ff 06` takes a mode — `00` disable, `01` below, `02` above, `03` within, `04` below or above — then a minimum and a maximum in INT16 ÷ 10 °C from −20 to 60 °C: `ff 06 01 64 00 00 00 00 00 00` alarms below 10 °C. Two persistent forms replace the thresholds: `09` for persistent low temperature and `12 00 00` for persistent high, each with a difference of 1–10 °C and a duration in seconds up to 3,600 (`ff 06 09 0a 00 00 00 00 00 58 02` is a 1 °C difference held for 600 s). The alarm packet `83 67` names which one fired. Beside these sit the equipment protections — Freeze Protection (`ff b0`, enabled below 1–5 °C, default 3 °C, working from emergency heat or heat even with the system off) and System Protection (`f9 47`, minimum running duration 1–60 minutes, default 5, which does not apply to GL/GH fan outputs).

**Local tamper resistance is a bitmask.** Child Lock Setting `ff 25` chooses which of six functions the lock covers — bit 5 reset and reboot, bit 4 mode, bit 3 fan, bit 2 temperature −, bit 1 temperature +, bit 0 on/off; `ff 25 06` locks the two temperature keys — and `f9 31` turns the lock on. Temporary Unlock `f9 5c` requires at least two of the five buttons pressed together and an unlock time of 1–3,600 s (default 30): `f9 5c 03 58 02` is buttons 1 and 2 for 600 s. A keycard installation can add an offline unlock driven by a heartbeat (`f9 2a`) with a timeout in minutes (`f9 29`, default disabled). The display is configurable — `f9 08` hides the plan or everything, `f9 91` the clock, `f9 2c` the 12- or 24-hour mode — and the time zone can be written as an index `f9 2f` (1 = UTC−12, 15 = UTC, 37 = UTC+14), as an offset `f9 30` or as a DST rule `ff ba`; the offset and the DST rule are mutually exclusive.

### Commissioning through ToolBox, NFC and the console

Configuration happens in Milesight ToolBox over NFC at the marked area on the front or over the internal USB Type-C port, and the same tool reads and writes every register on this page. ToolBox asks for a password: the default is `123456`, the guide requires a six-character password of letters, digits or underscores, and it should be changed on first configuration. A unit that has been configured before will refuse the default.

The commissioning order is dictated by the templates. **Wiring first** — `ff ca` must describe the wires that actually landed on the terminals, because the supported-mode report `ff cb`, the stages on offer and the protections all derive from it; a unit told it has Y2 and W1 will offer two heat stages whether or not a wire is present. **Then the equipment**: reversing valve `ff b5` (O/B energise on cool or on heat), fan control during heating `f9 62` (thermostat or furnace/boiler), `f9 3b` for the Y2/W2 auxiliary mode, `f9 46` for compressor and auxiliary heat linkage, and, if the standard staging is wrong for the plant, the custom stage table `f9 80`–`f9 89`, which must be written from stage 1 upward. **Then the radio** — join mode, frequency band and channel, AppKey, RX2 — and confirm the network icon: static means joined, blinking means deactivated, and a double blink is a packet leaving. **Then the clock** — time zone, DST, time sync. **Then the schedule** — `f9 5e`, `ff c9`, `ff c2`. **Then the verification pass**: read the device back, decode the periodic packet against the worked example above, and change a setpoint from the network to watch it appear on the next report. Save a template from a configured unit so the next of the same model can be cloned.

### Installation: the backplate, the terminal map and 24 VAC wiring

The WT2x1 mounts on a wall at 1.2 to 1.5 m above the floor, on an inside wall away from ducts, direct sun, draughts, doors, corners and metal. The order of work is: photograph and label the old wires, remove the old thermostat, fix the backplate with the wall mount kits, land the wires on the terminal block (AWG 24–18, stripped 6.5 mm), clip the thermostat onto the backplate, fit the decorative cover plate, and tighten the fixing screw. The cover plate is the draught barrier over the wall penetration and the fixing screw is what stops the front being pulled off.

| Terminal       | Function                                               | Note                                                                                                                                                 |
| -------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RC`, `RH`     | 24 VAC power from the cooling and heating transformers | WT201: DIP switch `RC&RH` for one transformer or `Only RC` for two. WT211: keep the RC–RH jumper for one transformer and crimp it; remove it for two |
| `C`            | Common                                                 | Required. Without a C wire the PEK option applies, and Milesight has to be contacted for it                                                          |
| `W1`, `W2/AUX` | Heat stages — W2 or auxiliary heat                     | W2/AUX is selected per wiring settings; auxiliary heat is enabled per `f9 3b`                                                                        |
| `E`            | Emergency heat                                         | Works with EM Heat mode; emergency heating duration is configurable                                                                                  |
| `Y1`, `Y2/GL`  | Compressor stage 1, stage 2 or fan low                 | The third wiring byte chooses Y2 or GL                                                                                                               |
| `G/GH`         | Fan                                                    | Fan control during heating is thermostat or furnace/boiler                                                                                           |
| `O/B`          | Reversing valve                                        | Energise on cool (default) or energise on heat                                                                                                       |
| `PEK`          | Power extender kit input                               | For installations with no C wire                                                                                                                     |
| `DI`, `GND`    | Dry-contact digital input                              | Room card or keycard read by the room card function                                                                                                  |

**Two wiring mistakes dominate the service calls.** One is a single transformer on both RC and RH with the WT201 DIP switch left on `Only RC`, or two transformers with it left on `RC&RH`; the symptom is a thermostat that reboots when the other load switches. The other is a heat pump wired for conventional equipment because `ff ca` was never changed: the display offers Heat, Cool and Auto but no EM Heat, and the auxiliary stage never closes.

### Maintenance, firmware and reset

There is no battery and nothing to replace. The schedule is a settings audit: at the season change confirm the time zone and DST rule, the schedule content and times (`ff 28 00` reads them back), the setpoint ranges, the freeze protection limit and the calibration offsets. Annually, exercise the fan through Auto, On and Circulate, step the system through heat, cool and emergency heat, and confirm each relay in `0a 6e`. On the bench, firmware is upgraded locally through ToolBox from the file published on the Milesight document centre; over the air it is a FUOTA job driven by the network server, and both should be rehearsed on one unit before a hotel floor is touched. Back up a template from the unit first — templates are model-specific.

The reset paths are on the device: hold Button 1 and Button 5 together for more than three seconds to reboot (the display blinks slowly), and hold them for more than ten seconds to reset (it blinks quickly). ToolBox also carries a reset under Maintenance. A reset returns the unit to its default AppKey and all wiring settings, so on an installed unit it is a recommissioning rather than a repair. Support is `iot.support@milesight.com` and https://support.milesight-iot.com; the document centre is the only place to confirm a firmware revision and its release note.

### Frequently asked questions

**Does it need a gateway?** Yes — it is a LoRaWAN end device. It can still control another Milesight device without one through D2D.

**WT201 or WT211?** Look at what the relay must switch. A zone valve or a furnace board is WT201 territory at 1 A maximum; a contractor, a fan coil or a heavier load needs the WT211 at 3 A per channel and 5 A total.

**Class A, B or C?** Class C, fixed: it listens continuously on 24 VAC.

**Why is my setpoint write rejected with `01`?** Control permission is Remote Control. Send `ff f6 00`.

**What temperature does freeze protection hold?** A limit of 1 to 5 °C, 3 °C from the factory, configured by `ff b0`; it can act from emergency heat or heat even when the system is off.

**Is BACnet supported?** Milesight publishes a WT2x1 BACnet object list for integration through a Milesight gateway, and the product page points to a thermostat compatibility checker; confirm the gateway, firmware and object list revision with the supplier.

**What happens when the network is down?** The network icon blinks when the network is deactivated and is static when joined; records accumulate in the 1,000-entry store and are retransmitted when the link returns.

### LoRaWAN heating and cooling control: architecture, authority and the data model

**The WT2x1 is the HVAC thermostat of the batch: 24 VAC powered, relay driven, and built around the plant rather than a single radiator.** The WT201 is the 1 A model and the WT211 the higher-current one; they share one datasheet, one user guide, one payload protocol and one firmware. What it controls is decided by the wires it is told it has: conventional 2H/2C, or a heat pump at 4H/2C or 3H/2C plus auxiliary heat, with a reversing valve and an emergency heat stage.

**A thermostat is a controller with a clock, not a thermometer that happens to have a relay.** A room sensor measures and reports; a thermostat measures, decides and then drives something — a motorised valve, a fan relay, a compressor contactor or an auxiliary heater. The decision comes from a control loop, and the loop needs three things the sensor never needs: a setpoint, a schedule and an authority rule that says who is allowed to change the setpoint right now. Everything a benchmark asks of a heating installation — comfort, energy, frost safety, auditable setpoints — is a property of that loop, not of the radio.

This is why a thermostat page has to be read as three separate documents in one: the **wiring** that decides whether the actuator can move, the **control logic** that decides when it should, and the **payload** that lets a platform see what happened. A project can get all three right and still fail if the install puts the unit on a surface warmer than the room air, or if the schedule runs on a clock that has drifted an hour at the change of season.

**Its control model is the richest in the batch.** Seven schedule types with up to 16 periods each, an occupancy mode that narrows the active schedule to Occupied and Unoccupied, dual heating and cooling targets with their own tolerances and deadband, staging thresholds ΔT1 and ΔT2, a stage-up timer, setforward/setback, fan circulation and delay, humidity regulation and a threshold alarm register. The same registers are also the trap: two authorities — Thermostat and Remote Control — mean a command can be accepted by the radio and refused by the authority rule.

| Layer                | What to verify                                                                                     | Why it changes the result                                                                                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sensor and placement | Internal sensor type, accuracy, the 1.2–1.5 m mounting height, drafts and sun                      | A thermostat on a warm wall reads high and closes the valve early; the calibration offset exists for a reason and is not a substitute for siting                               |
| Control loop         | On/off deadband, proportional band and integral time, or a fixed valve opening                     | On/off with a 1 °C deadband is not the same equipment behaviour as a 0–10 V proportional loop; the same setpoint gives different average temperatures and different valve wear |
| Schedule and clock   | Periods per day, weekday/Saturday/Sunday split, date period, time zone and DST                     | A sixteen-event schedule is only right if the time base is right; a DST setting left behind is a one-hour offset for half the year                                             |
| Authority            | Which party can change the setpoint — local buttons, schedule, downlink, remote control permission | Two authorities writing the same setpoint produce a device that appears to ignore commands; the status packet names which one is active                                        |
| Actuator             | Valve stroke calibration, valve opening percentage, motor position, freeze protection              | Control is refused or wrong until the motor stroke has been calibrated on a TRV; a partially open valve is a silent under-heat                                                 |
| Radio and payload    | Class of operation, FPort 85, the record grammar, the byte order                                   | Class A reaches a thermostat only after an uplink; a decoder that reads the wrong byte order reports a plausible but wrong temperature                                         |

**Three things distinguish it from the rest of the batch on the network side**: control permission `ff f6`, which hands every relay to the platform or back to the schedule; the D2D controller and agent roles, which let one WT2x1 drive another Milesight device; and multicast, which a fixed Class C receiver can hear at any time without ping slots.

**Two payload grammars run through this batch.** The WT30x fan-coil family wraps every record in a frame — start byte `55`, an ID byte, a two-byte length, the command or data block and a single checksum byte that is the sum of all preceding bytes modulo 256 — so a reader can validate a frame before trusting it. The WT10x radiator thermostats and the WT2x1 room thermostat use bare channel/type pairs: a channel byte, a type byte and then N data bytes, with multi-byte integers in little-endian order. In both families the periodic report repeats the same pairs every interval, the event packets (open window, freeze protection, tamper, calibration) arrive on their own pairs and on their own timing, and the downlinks reuse the same type codes as the uplinks they mirror. A decoder must therefore be written per model: a type code that means "motor position" on one radiator thermostat can be a fan record on another, and the same channel `03` carries temperature in one family and something else entirely in the next.

**Decode defensively and keep the raw frame.** Preserve the original hex string beside the decoded fields, decode only the pairs that the document for that exact model and firmware defines, and mark anything absent as missing rather than zero. A temperature of `0.0 °C` from a reset record and a temperature of `0.0 °C` from an actually frozen room are the same two bytes; the only thing that separates them is the record type and the context. Unit-test the decoder against the worked examples on this page — the periodic packet, the alarm packet and the calibration packet — before it meets a live device, and record the firmware version the test was run against. When a value is scaled (÷10 for a temperature, ÷2 for a humidity, ÷100 for a concentration) state the scaling next to the field in the code, because the most common production defect in a thermostat integration is not a missing field but a field divided by the wrong number.

### LoRaWAN identity, join, class of operation and downlink delivery

**Fixed Class C is what makes the WT2x1 commandable at will.** The receive window is open whenever the device is not transmitting, so a setpoint, a mode or a relay instruction lands immediately; the price is that the network server must use the RX2 data rate and frequency the guide lists for the band, and that US915/AU915 installations must pick a channel index (1–40, All, or Null, with 8–15 the usual gateway default).

| Parameter         | Documented value and behaviour                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Join mode         | OTAA (default) or ABP; both are offered in ToolBox                                                                             |
| AppEUI (join EUI) | `24E124C0002A0001` for every model in this batch                                                                               |
| Application port  | `85` for both uplinks and downlinks                                                                                            |
| AppKey rule       | Since Q4 2025 the default OTAA AppKey is the Device EUI written twice; earlier devices used `5572404C696E6B4C6F52613230313823` |
| ABP credentials   | NwkSKey and AppSKey default to `5572404C696E6B4C6F52613230313823`; DevAddr is the 5th to 12th digit of the serial number       |
| LoRaWAN version   | 1.0.2 and 1.0.3 selectable on the WT10x and WT2x1; 1.0.3 on the WT30x                                                          |
| TX power          | 16 dBm at 868 MHz, 19 dBm at 470 MHz, 22 dBm at 915 MHz; sensitivity −137 dBm                                                  |
| Confirmed mode    | Off by default — if enabled, the device resends once when no ACK arrives                                                       |
| ADR               | On by default; if disabled the device transmits at the chosen spread factor                                                    |

**The AppKey rule is the single most common commissioning failure in this batch.** A device manufactured or shipped after Q4 2025 expects an AppKey equal to its own Device EUI concatenated with itself, so the key on the label is not the historic Milesight string. Older units in the same carton, and units documented in older revisions of the same guide, expect `5572404C696E6B4C6F52613230313823`. Read the Device EUI in ToolBox, try the EUI-derived key first for a recently supplied unit, and if the join is refused fall back to the old value before concluding the device is faulty. Milesight's guides also state that a list of device EUIs can be supplied and that random AppKeys can be requested before purchase — which is the cleanest option for a fleet, because it removes the shared default entirely.

**The class of operation decides when a downlink can arrive.** A Class A thermostat opens its receive windows only after an uplink, so a command sent at an arbitrary moment waits until the next report — which on a default interval can be ten minutes or more. A Class B thermostat listens on scheduled ping slots and negotiates the period, which shortens the wait without mains power. A Class C device keeps its receive window open almost continuously, which is why the mains-powered families can be commanded at any instant but also why they consume power continuously. The WT30x is fixed Class C, the WT101 is fixed Class A, the WT102 can be Class A or Class B with multicast requiring Class B, and the WT2x1 is fixed Class C. If a test downlink appears to do nothing, check the class and the reporting interval before rewriting the payload.

**Time is a payload in its own right.** The radiator thermostats hold a schedule that only executes when the clock is right; they accept a time zone and a daylight-saving rule, and on LoRaWAN 1.0.3 they can ask the network server for the time. The WT2x1 keeps its real-time clock for 72 hours without power. Set the time zone explicitly during commissioning — the register is a count of quarter-hours around UTC and a default of `12` means UTC+0 on the WT30x — then set the DST rule once and verify it at the changeover instead of re-issuing setpoints by hand.

**Everything else follows the batch rule**: AppEUI `24E124C0002A0001`, FPort 85, OTAA or ABP, LoRaWAN 1.0.2 or 1.0.3, AppKey equal to the Device EUI twice since Q4 2025 and `5572404C696E6B4C6F52613230313823` before that. Two roles sit beside the network path: D2D data receiving for up to five sensors listed by EUI, and D2D controller or agent for gateway-free peer control on the default D2D key, with both radios on the same RX2 setting.

### Commissioning: ToolBox, the first join, calibration and the verification pass

**ToolBox over NFC or the internal USB-C console is the configuration path**, with a default password of `123456` that the guide requires to be replaced by a six-character password on first configuration. Nothing on the panel sets the radio; the panel is for the occupant — power, mode, fan and the two temperature keys.

**Read, change, write, read again.** Every configuration step in this batch follows the same loop in Milesight ToolBox: read the device, change only the fields the site requires, write, then read a second time and compare against the written values. The default ToolBox password is `123456`, and the password used to write the device should be changed as soon as the unit is installed. NFC needs no cable or battery access but needs the phone's antenna in the right place — on a radiator thermostat it is the front face around the display, on the WT30x it is the panel, on the WT2x1 it is the marked area beside the screen. The WT2x1 and the WTS Hub also expose a USB-C port for a console, which is the fallback when NFC is blocked by a metal enclosure or a deep box.

**Write the wiring settings first.** `ff ca` tells the device which terminals are populated and `ff cb` reports back the modes and stages that follow from them; the control stages, the mode options and the protections all derive from that, so a unit told it has W1 and Y2 will offer stages that have no wire. Then set the equipment options — reversing valve, fan control during heating, auxiliary mode, staging — then join the network, then set the clock and time zone, then the schedule, then verify one periodic report against the worked example.

**Calibration before control.** A radiator thermostat's motor has to learn the stroke of the valve it is fitted to — the distance from fully open to fully closed — and until it has, the percentage it reports is a guess. Each of the WT101 and WT102 guides describes when the stroke is recalibrated: on installation, on power-up or restart, after the valve has been removed and refitted, and whenever the device is told to re-enable temperature control. The calibration result is reported back as its own record, including the failure modes. On a fan-coil thermostat the matching step is the valve type and the deadband or proportional band rather than a stroke: the loop has to be tuned to the actuator (on/off or 0–10 V) and to the coil, and the default is deliberately conservative.

**The verification pass is a scripted sequence, not a look at a dashboard.** Confirm the device joined (network status icon solid, an uplink visible at the server), confirm one periodic report decodes exactly as the worked example on this page, send one read-back command and confirm the reply, change one setpoint and confirm that the change is reported and visible on the display, exercise the local button or knob and confirm the change is reported, then confirm the schedule executes at the next boundary. Record the Device EUI, the firmware version, the AppKey source, the reporting interval and a screenshot of the settings. A unit that has passed that sequence is commissioned; a unit that has only appeared in a dashboard is not.

### Acceptance, maintenance, security and field support

**Accept the unit against a script.** Confirm the join, decode the basic information frame and one periodic packet, read the wiring and supported-mode reports back against the terminals, change a setpoint from the network and watch it report, press each button, force an alarm condition and confirm `83 67`, then let one schedule boundary pass. Record the Device EUI, hardware and firmware version, AppKey source and relay model.

**Maintenance follows the season, not the calendar.** Before the heating season starts, check every thermostat in the building for the year's drifts: the calibration offset set last year, the DST rule, the reporting interval, the schedule that the tenant edited, and — on a radiator thermostat — whether the valve pin is free and whether the battery or energy-harvesting source still holds the charge it should. Mid-season, investigate reports of "the radiator is cold" in this order: is the valve actually being driven (motor position and valve opening percentage), is the setpoint the one you think it is, is the window sensor or the open-window detector holding the valve shut, is the room card or the occupancy input reporting away, and only then is it a mechanical fault in the valve body. After the season ends and heating is stopped, confirm the device's non-heating behaviour is what the document says and that the schedule does not keep calling for heat.

**Maintenance is seasonal and electrical.** At the season change confirm the time zone and DST rule, the schedule content and times with `ff 28 00`, the setpoint ranges, the freeze protection limit and the calibration offsets; exercise the fan and each relay through `0a 6e`. Firmware goes on locally through ToolBox or over the air as a FUOTA job from the network server, and a reset — Button 1 and Button 5 held for more than ten seconds — returns the AppKey and the wiring settings with it.

**Security and data protection.** Change the default ToolBox password on every unit and keep the new password in the site record. Treat AppKeys, NwkSKeys, AppSKeys, multicast keys and template files as credentials: the default AppKey rule and the default ABP session keys in this batch are printed in every public guide, so a device left on defaults is a device anyone nearby can understand. Rotate keys through a documented step, revoke a retired device on the network server, and remove its template from shared phones. In an occupied building the room data is people data — occupancy, room-card state, whether a room is heated and therefore occupied — so keep project dashboards behind authenticated accounts and export only the fields the building needs. Physical security matters too: the anti-theft collar and lock ring on a radiator thermostat and the wall screws on a room thermostat are the only things preventing a casual removal, and the tamper record is the evidence trail when it happens.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, Device EUI, gateway and network server, the exact uplink or downlink hex, the observed and the expected result, and the configuration screenshot is resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port 85, the AppKey rule, the class of operation and reporting interval, the authority setting that decides who may change the setpoint, valve calibration and the motor, and DST. Record what was already tried. Milesight lists a technical support mailbox, an online support portal and a download centre at the end of each user guide, and the SensorDecoders repository carries the official decoder and encoder examples for the payloads reproduced on this page.

**Handover.** Record the room and the plant served, the model (WT201 or WT211) and the relay rating, the band, the Device EUI and firmware, the gateway and network server, the thermostat or remote control permission, the wiring settings table, the schedule and setpoint ranges, the freeze protection limit, whether a room card is wired, and the last verified payload.

**A handover record for the asset register.** Record the site, the room and the heating or cooling system the device serves; the model and order code; the Device EUI, serial number and firmware version; the radio band, channel plan, network server and application; the join mode and where the AppKey came from; the class of operation and reporting interval; the time zone and DST rule; the schedule and who is allowed to edit it; the setpoint range and any calibration offset; the valve type, adapter or relay rating; the room-card or occupancy input if fitted; the mounting position and height; the installation and commissioning dates; who owns the ToolBox password; and the last verified payload. That record is what makes a heating installation reproducible when the installer has moved on and the next batch of identical units arrives.

![Milesight WT201 smart thermostat front panel with 4.2-inch LCD](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/wt201-banner-bg.png)

_The WT201 front: a 4.2-inch segment LCD with white backlight, five buttons (power, mode, fan, temperature up and down), an NFC area and a backplate that carries the 24 VAC terminals. Image: Milesight._ ![Milesight WT211 high-current smart thermostat for higher-load HVAC systems](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/wt211-banner-bg.png)

_The WT211 is the same thermostat with a relay rated 1 A typical, 3 A per channel and 5 A total, an RC–RH jumper and a wire crimp cap in the box; the firmware and the payload are identical. Image: Milesight._ ![Milesight WT2x1 adaptive temperature control modes: Heat, EM Heat, Cool and Auto](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/part2/wt2x1-adaptive-control-modes.png)

_Heat, EM Heat, Cool and Auto are enabled by the wiring the device is told it has; the supported-mode report `ff cb` states what the current wiring settings allow. Image: Milesight._ ![Milesight WT2x1 intelligent scheduling with working modes and up to 16 schedules per mode](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/part2/wt2x1-intelligent-scheduling.png)

_Seven schedule types — Wake, Away, Home, Sleep, Occupied, Unoccupied and ECO — each with up to 16 timed periods holding their own mode, fan mode and target. Image: Milesight._ ![Milesight WT2x1 proactive temperature alerts and alarms](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/part2/wt2x1-proactive-alerts.png)

_The `ff 06` threshold register alarms below, above, within or outside a band, and adds persistent low and high temperature alarms with their own difference and duration. Image: Milesight._ ![Milesight WT2x1 Milesight D2D device-to-device control](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/wt2x1-milesight-d2d.png)

_A D2D controller sends a two-byte command when its schedule switches; a D2D agent turns a received command into system on or off or a schedule type — up to sixteen rules, with no gateway in the path. Image: Milesight._ ![Milesight WT2x1 LoRaWAN connectivity to gateway and platform](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/wt2x1-lorawan-connectivity-bg.png)

_Fixed Class C on FPort 85: the WT2x1 listens whenever it is not transmitting, so a setpoint or relay instruction lands at once and the network server only has to match the RX2 data rate and frequency. Image: Milesight._ ![Milesight WT211 thermostat for legacy building HVAC retrofits](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt201/wt211-legacy-building-retrofits.png)

_The decorative cover plate and the wall mount kit are what make the WT2x1 a retrofit: the plate covers the old thermostat's holes and blocks the draught from the wall penetration behind the sensor. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                                                                | Link                                                                                                                    |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| WT201 product page                                                                             | https://www.milesight.com/iot/product/lorawan-sensor/wt201                                                              |
| Thermostat compatibility checker                                                               | https://www.milesight.com/iot/product/lorawan-sensor/thermostat-compatibility                                           |
| WT201 datasheet                                                                                | https://resource.milesight.com/milesight/iot/document/wt201-datasheet-en.pdf                                            |
| WT201 / WT211 user guide                                                                       | https://resource.milesight.com/milesight/iot/document/wt201-user-guide-en.pdf                                           |
| WT2x1 payload protocol: overview, uplink data, downlink commands and the five command chapters | https://www.milesight.com/docs/en/wt2x1/overview.html · …/protocol/uplink-data.html · …/protocol/downlink-commands.html |
| WT2x1 BACnet object list                                                                       | https://resource.milesight.com/milesight/iot/document/wt2x1-bacnet-object-list-en.pdf                                   |
| WT2x1 JSON payload protocol                                                                    | https://resource.milesight.com/milesight/iot/document/wt2x1-payload-protocol-json-en.pdf                                |
| Milesight document centre                                                                      | https://www.milesight.com/products/docs/en/                                                                             |
| Milesight SensorDecoders                                                                       | https://github.com/Milesight-IoT/SensorDecoders                                                                         |

**Documented conflicts and gaps.**

1. **The guide and the protocol are on different revision counters.** The user guide reviewed is V2.1 dated 31 May 2026 while the payload protocol is V2.2 of the same date — one generation of features, two numbering schemes. The V2.1 addendum lists custom temperature control stages, occupancy mode, unilateral tolerance, the time zone offset, offline unlock and revised system and freeze protection; a V2.0 guide does not mention them.
2. **The `f9 40` example does not decode to its own caption.** The protocol prints target `24 00`, which at INT16 ÷ 10 is 3.6 °C, and captions it 24.00; the range beside it is 5–35 °C. Read the caption's intent, not the bytes.
3. **The factory temperature unit is Fahrenheit.** `ff eb` defaults to `01` (°F) while the datasheet, the guide and the target ranges are written in °C. Send `ff eb 00` before reading a setpoint.
4. **Display resolution and report resolution differ**: 0.5 °C and 1 % RH on screen, 0.1 °C and 0.5 % RH in the payload. Neither is wrong; a dashboard that shows the screen value should round it.
5. **"Seven working modes" is seven schedule types**, each with up to 16 periods, and Occupancy Mode removes five of the seven from the rotation.
6. **Two different meanings share the channel/type `ff 6a`.** Byte 1 `00` is the retransmission interval (30–1200 s, default 600) and byte 1 `01` is the query report interval (default 60 s). A server that writes three bytes without checking byte 1 will change the wrong one.
7. **The older V1 user guide is still reachable and differs**: hardware v1.x, a fixed default AppKey of `5572404C696E6B4C6F52613230313823` and its own downlink bit meanings. Match the guide revision to the hardware in the basic information frame (hardware `02 10` → V2.1) before copying a command.
8. **The datasheet's BACnet sentence needs a gateway.** "Compatible with BACnet via Milesight LoRaWAN gateways" is not BACnet on the device itself; the object list is published separately and the product page defers to a compatibility checker.
9. **The workbook row is a snapshot.** `MIL-WT201-868M` at €139.11 on 18 December 2026, a URL-derived SKU; the WT211 is on the product page but not in the workbook, and no transformer, gateway or wire is included.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WT30x fan coil thermostat](milesight-wt30x-thermostat.md) · [WT101 smart radiator thermostat](milesight-wt101-smart-radiator-thermostat.md) · [WT102 self-powered radiator thermostat](milesight-wt102-radiator-thermostat-energy-harvesting.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
