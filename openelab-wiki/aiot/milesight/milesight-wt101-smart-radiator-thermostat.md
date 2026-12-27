---
description: >-
  Milesight WT101 LoRaWAN smart radiator thermostat guide: stepped motor valve
  drive, NFC ToolBox configuration, one heating date period with 16 heating
  events, open-window detection, freeze protection,
keywords:
  - Milesight WT101
  - WT101 radiator thermostat
  - MIL-WT101-868
  - LoRaWAN TRV
  - smart radiator thermostat
  - WT101 datasheet
  - WT101 user guide
  - WT101 payload
  - WT101 downlink
  - WT101 heating schedule
  - TRV LoRaWAN
  - radiator valve controller
  - Milesight thermostat
  - WT10x
  - open window detection
  - NFC thermostat
  - ToolBox WT101
  - Class A LoRaWAN thermostat
  - valve adapter M30
  - OpenELAB wiki
---

# Milesight WT101 Smart Radiator Thermostat: LoRaWAN TRV, 16-Event Heating Schedule, Payloads, Downlin

{% hint style="info" %}
**The Milesight WT101 is a LoRaWAN radiator thermostat that replaces a manual thermostatic radiator valve head. A stepping motor drives the valve pin, an internal NTC measures room temperature to ±0.5 °C, and a single control knob plus a white LED display replace the numbered dial. It is a fixed Class A end device on FPort 85 with OTAA or ABP join, runs for up to eight years on two Li-FeS2 AA cells at SF7 in EU868, stores one heating date period with up to 16 heating events, and supports open-window detection, freeze protection, a child lock, a tamper report, an effective-stroke limit, NFC configuration through the Milesight ToolBox app and firmware update over the air.**
{% endhint %}

### What the WT101 is — and what it is not

The WT101 is the battery-powered half of a Milesight heating installation. It screws onto an M30 × 1.5 mm radiator valve — or onto a Danfoss, Giacomini or M28 adapter — and does what the old wax head did, with three additions: it holds a schedule, it reports what it is doing over LoRaWAN, and it can be told what to do from a network server. It is the device a housing association fits to a hundred flats so that the heating season is a spreadsheet rather than a site visit.

It is also the simplest device in this batch, and the limits that matter are physical rather than digital.

| Not this                                            | Consequence                                                                                                                                                                                                    |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A heat meter or an energy meter                     | The WT101 reports room temperature, target temperature, valve opening and motor position — it does not measure flow or energy. It proves that a valve was driven, not how much heat passed.                    |
| A mains-powered fan coil thermostat                 | The WT101 drives a radiator valve with a stepping motor. It has no relay, no fan output and no 0–10 V output; that is the WT30x family.                                                                        |
| A room thermostat with a hourly schedule            | The schedule has 16 events in total within one heating date period, not sixteen periods per day. Each event is enabled or disabled, has a start time in minutes after midnight and its own repeat-day bitmask. |
| A controller that is always reachable               | Class A, fixed: the device opens its receive windows after an uplink. A downlink sent at an arbitrary moment waits until the next report — ten minutes by default — or until the next event.                   |
| A plug-in product                                   | Two AA cells, IP30, indoor only. There is no USB, no external power and no harvesting; a WT102 is the energy-harvesting model.                                                                                 |
| A thermostat for a cooling system                   | No cooling mode anywhere in the guide: the schedule is a heating schedule, freeze protection opens the valve on cold, and open-window detection stops heating.                                                 |
| A reference thermometer                             | ±0.5 °C from 0 to 50 °C, and Milesight states the device is not intended as a reference sensor. Calibration is a one-value offset, not a certificate.                                                          |
| A device whose valve has been calibrated in the box | The motor has to learn the stroke of the valve it is fitted to. Until the stroke calibration has succeeded, the percentage it reports is a guess and control is refused.                                       |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one WT101 row:

| Workbook row | SKU             | Listing                                               | Price (snapshot) |
| ------------ | --------------- | ----------------------------------------------------- | ---------------- |
| 124          | `MIL-WT101-868` | Milesight WT101-868 LoRaWAN Smart Radiator Thermostat | €85.56           |

The SKU's `-868` suffix is the EU868 band. The datasheet lists the offered bands as **IN865, RU864 and EU868** — set against the eight-band lists on the WT30x and WT2x1 datasheets, the radiator thermostat is a narrower portfolio, so confirm the band on the label rather than assuming the family covers the region. The price is a December 2026 retail snapshot of the thermostat only: it does not include a gateway, and the packing list below is what is actually in the box.

| Packing list item                   | Quantity | Notes                                                                                 |
| ----------------------------------- | -------- | ------------------------------------------------------------------------------------- |
| WT101 device                        | 1        | Motor, LED display, control knob, internal calibration/tamper button and reset button |
| Li-FeS2 AA batteries                | 2        | 1.5 V, 3000 mAh in total; also accepts alkaline, never Li-SOCl₂                       |
| Hex socket cap                      | 1        | Fixes the head to the base plate after the head is rotated home                       |
| Screw cap                           | 1        | Covers the fixing screw                                                               |
| Theft-deterring kit                 | 1        | Collar for the base plate (an optional anti-vandal cover is a separate accessory)     |
| Valve adapter kit                   | 1        | Danfoss RA, RAV, RAVL, Giacomini, M28 (Comap, Herz, TA)                               |
| Quick start guide and warranty card | 1 each   | —                                                                                     |

**Three things in the box deserve a second look.** First, the adapter kit is packed as a kit: a valve that is already M30 × 1.5 mm needs none of it, and the spare adapters should not be thrown away with the box before the other radiators in the building have been checked. Second, the hex socket cap and the screw cap are structural — the cap is what stops the head being lifted off the plate. Third, the batteries in the box are Li-FeS2, and that chemistry is not a preference: the guide explicitly excludes Li-SOCl₂.

### Hardware: the knob, the LED display and the valve interface

| Element                       | Documented behaviour                                                                                                        |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Display                       | LED display with white light; the digits rotate to suit a horizontal or vertical mounting orientation                       |
| Control knob                  | Turn to change the target temperature (or the valve opening in valve-opening mode, in 5 % steps); press to wake the display |
| Calibration and tamper button | Internal; pressed when the head is rotated onto the base plate, released when the head is removed                           |
| Reset button                  | Internal; quick press for status, hold more than 3 s to reboot, hold more than 10 s to reset to factory defaults            |
| Motor                         | Stepping motor pushing the valve pin; stroke learned by calibration and reported in raw counts                              |
| Temperature sensor            | Internal NTC, −20 to +60 °C range, ±0.5 °C from 0 to 50 °C, 0.1 °C resolution                                               |
| Body                          | Φ52 × 90 mm, 170 g with batteries, stainless steel and ABS, white; IP30                                                     |

The button and LED vocabulary is short enough to memorise, and it is the only diagnostics available without a phone: a quick press of the reset button or a turn of the knob lights the display, showing whether the device is on; a slow blink means reboot, a fast blink means factory reset, a circle of flashes followed by two blinks means a stroke calibration has completed, and a one-second light is the tamper report when the head is lifted off the plate.

**The mounting orientation setting is not cosmetic.** The guide offers horizontal and vertical display orientation; set it to how the device is actually installed or the seven-segment digits will be read sideways and tolerated the wrong way round. Likewise the ambient-temperature display option: enabled, the display shows room temperature for a while after a knob turn and then returns to the target temperature — a configurable convenience that callers routinely interpret as the device "forgetting" the setpoint.

**The valve interface is the part that fails first in the field.** The base plate fits any valve with an M30 × 1.5 mm thread. Everything else needs an adapter — Danfoss RA, RAVL or RAV, Giacomini, and the M28 group (Comap, Herz, TA) — and the adapter has a direction arrow that must line up with the display. An adapter seated off the pin thread is the classic "motor runs but the radiator stays cold" report: the motor is working, the stroke calibration "succeeded" against the adapter's own play, and the pin never moves.

### Uplink payloads: the channel/type record grammar and worked examples

The WT101 does not wrap its records in a frame. Every report is a sequence of **channel–type–value** triples on FPort 85: one byte of channel, one byte of type, then a value whose length and encoding depend on the pair. Two-byte integers are little-endian; signed values are two's complement. A decoder that assumes big-endian will report a plausible but wrong temperature.

**Basic information packet.** Sent whenever the device joins, including after a rejoin.

| Channel | Type | Value                                                 |
| ------- | ---- | ----------------------------------------------------- |
| `ff`    | `0b` | Power-on, `ff`                                        |
| `ff`    | `01` | Protocol version, `01` = V1                           |
| `ff`    | `16` | 8-byte serial number, 16 digits                       |
| `ff`    | `09` | Hardware version                                      |
| `ff`    | `0a` | Software version                                      |
| `ff`    | `0f` | Device type: `00` Class A, `01` Class B, `02` Class C |
| `ff`    | `ff` | TSL version                                           |

`ff0bff ff0101 ffff0100 ff166791d19604050005 ff090100 ff0a0101 ff0f00` is Milesight's worked example: power-on, protocol V1, TSL V1.0, serial `6791d19604050005`, hardware V1.0, software V1.1, device type `00` (Class A).

**Periodic and event records.** The sensor-data table is the contract for every decoder:

| Channel | Type | Item                     | Encoding                                                                                                                 |
| ------- | ---- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `01`    | `75` | Battery level            | UINT8, % — low-battery packet at 10 %                                                                                    |
| `03`    | `67` | Current temperature      | INT16 ÷ 10, °C                                                                                                           |
| `04`    | `67` | Target temperature       | INT16 ÷ 10, °C                                                                                                           |
| `05`    | `92` | Valve opening percentage | UINT8, %                                                                                                                 |
| `06`    | `00` | Tamper status            | `00` installed, `01` uninstalled                                                                                         |
| `07`    | `00` | Open-window detection    | `00` normal, `01` open                                                                                                   |
| `08`    | `e5` | Motor calibration result | `00` success, `01` fail out of range, `02` fail uninstalled, `03` calibration cleared, `04` temperature control disabled |
| `09`    | `90` | Motor stroke             | UINT16, raw counts                                                                                                       |
| `0a`    | `00` | Freeze protection        | `00` back to normal, `01` triggered                                                                                      |
| `0b`    | `90` | Motor position           | UINT16, raw counts                                                                                                       |

**Worked example — automatic temperature control, periodic.** `017564 0467e600 03670701 0b903a02 09903a02` decodes as battery `64` = 100 %; target `e6 00` = 230 ÷ 10 = 23.0 °C; current `07 01` = 263 ÷ 10 = 26.3 °C; motor position `3a 02` = 0x023a = 570; motor stroke `3a 02` = 570. Position equals stroke, which the guide defines as **fully closed**: the room is 3.3 °C above the target and the valve has shut.

**Worked example — valve-opening control, periodic.** `017564 03670f01 05925f 0b901c00 09904002` is battery 100 %, current temperature `0f 01` = 271 ÷ 10 = 27.1 °C, valve opening `5f` = 95 %, motor position `1c 00` = 28, motor stroke `40 02` = 576. Position 28 against a stroke of 576 is a valve that is nearly fully open — the inverse of the numbering a reader expects, because zero is open and the stroke value is closed.

**Worked example — motor calibration.** `08e500 09903a02` reports `08 e5` result `00` (success) and `09 90` stroke 570. **Worked example — open window.** `070001 03679600` reports window `01` open at `96 00` = 150 ÷ 10 = 15.0 °C. **Worked example — freeze protection.** `0a0001 03671500 05925f` reports trigger `01`, temperature `15 00` = 21 ÷ 10 = 2.1 °C and valve opening 95 %. **Worked example — tamper.** `060001 08e503` reports `06 00` uninstalled and `08 e5` `03` calibration cleared, which is the device saying both "I have been removed" and "the stroke I learned no longer applies".

**Three details in the record grammar that break bad decoders.** The calibration result is a single byte with five documented values and no default for anything else — treat unknown codes as unknown, not as success. The motor position and motor stroke are raw counts with no unit, so a dashboard that plots "valve %" from them is plotting the wrong field; use `05 92` for the percentage and keep `09 90` and `0b 90` for diagnostics. And the low-battery packet is a report on `01 75`, not a separate alarm type: a battery level of 10 % arrives as a normal-looking record.

### Downlink commands, calibration and schedule frames

Downlinks use the same channel–type grammar on port 85. A command that requests confirmation is answered with a reply frame; the guide's examples show the command and its decomposition.

| Item                                | Channel | Type | Bytes | Content                                                           |
| ----------------------------------- | ------- | ---- | ----- | ----------------------------------------------------------------- |
| Reboot                              | `ff`    | `10` | 1     | `ff`                                                              |
| Reporting interval                  | `ff`    | `8e` | 3     | `00` then UINT16 minutes                                          |
| Ambient temperature display         | `f9`    | `36` | 1     | `00` disable, `01` enable                                         |
| Temperature control                 | `ff`    | `b3` | 1     | `00` disable, `01` enable                                         |
| Temperature control mode            | `ff`    | `ae` | 1     | `00` automatic, `01` valve opening                                |
| Target temperature                  | `ff`    | `b1` | 3     | INT8 °C then UINT16 ÷ 10 tolerance                                |
| Target temperature regulation range | `f9`    | `35` | 2     | min 5–15 °C, max 16–35 °C                                         |
| Open-window detection               | `ff`    | `af` | 4     | enable, INT8 ÷ 10 °C/min cooling rate, UINT16 minutes             |
| Release open-window status          | `ff`    | `57` | 1     | `ff`                                                              |
| Open-window valve strategy          | `f9`    | `37` | 1     | `00` keep, `01` close valve                                       |
| Valve opening percentage            | `ff`    | `b4` | 1     | UINT8 %                                                           |
| Freeze protection                   | `ff`    | `b0` | 3     | enable, INT16 ÷ 10 °C threshold                                   |
| Child lock                          | `ff`    | `25` | 1     | `00` disable, `01` enable                                         |
| UTC time zone                       | `ff`    | `bd` | 1     | INT16 ÷ 60 hours                                                  |
| Daylight saving time                | `ff`    | `ba` | 10    | enable, bias in minutes, start and end (month, week/day, minutes) |
| Change report                       | `f9`    | `3a` | 1     | `01` report on target or valve change                             |
| Offline control mode                | `ff`    | `f8` | 1     | `00` keep valve, `01` automatic control, `02` disable control     |

**Worked commands.** Reboot is `ff10ff`. A two-minute reporting interval is `ff8e000200` (the guide prints it with a space, `ff8e 00 0200`, and the interval is `00 02` little-endian). The time zone UTC−4 is `ffbd10ff`, because `ff 10` read little-endian is −240 and −240 ÷ 60 = −4 hours. Daylight saving for Europe — start last Sunday of March at 01:00, end last Sunday of October at 01:00, bias 60 minutes — is `ffba 01 3c 0a177800 04177800`. A 25 °C target with 0.1 °C tolerance is `ffb1190100`: `19` = 25 °C and `01 00` = 1 ÷ 10. A knob range of 5–30 °C is `f935051e`. Open-window detection enabled at 3 °C/min with a 60-minute stop is `ffaf011e3c00`. A 50 % valve opening is `ffb432`. Freeze protection at 3 °C is `ffb0011e00`.

**Calibration commands.** Stroke calibration is `ffadff`; a temperature calibration of −0.3 °C is `ffab01fdff` (the value is `fd ff` = −3, INT16 ÷ 10); the effective-stroke limit is `f9 38` with two bytes, enable then the maximum percentage.

**Heat schedule frames.** A heating date is `f9 33` with seven bytes — enable, non-heating reporting interval, start month, start day, end month, end day. October 27 to March 31 with a 1440-minute non-heating interval is `f933 01 a005 0a1b 031f`. A heating event is `f9 34` with nine bytes — event ID 0–15, enable, mode (`00` automatic, `01` valve opening), target temperature or opening, reporting interval, start minute of day, and the repeat-day bitmask where bit 0 is Monday and bit 6 is Sunday. The guide's example, `f934 00 01 00 14 0a00 3804 c0`, is event ID `00`, enabled, automatic control at 20 °C (`14` = 20), a 10-minute reporting interval, an 18:00 start (`38 04` = 1080 minutes) and `c0` = `1100 0000`, i.e. Saturday and Sunday. The query command is `ff28 01` for the heating date and `ff28 02` for the heating events, and the device answers with all 16 event records even when most are blank.

**External sensor mode.** `ff c4` takes two bytes — enable and a timeout in minutes — and once enabled the device accepts a temperature on `03 64` as three bytes (INT16 ÷ 10, then `00`). `ffc4013c` enables it with a 60-minute timeout and `03640000` pushes 10.0 °C. The same `ff f8` offline-control command changes meaning in this mode: `01` becomes "switch to internal temperature sensor" instead of "switch to automatic control". If the external temperature does not arrive within the timeout, the device stops controlling.

### LoRaWAN radio: Class A, join and the AppKey rule

| Parameter        | Documented value                                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| Join             | OTAA or ABP                                                                                                     |
| AppEUI           | `24E124C0002A0001`                                                                                              |
| Application port | 85                                                                                                              |
| AppKey (OTAA)    | Device EUI twice since Q4 2025; earlier devices `5572404C696E6B4C6F52613230313823`                              |
| ABP session keys | NwkSKey and AppSKey `5572404C696E6B4C6F52613230313823`; DevAddr = 5th to 12th digit of the serial number        |
| LoRaWAN version  | 1.0.2 or 1.0.3                                                                                                  |
| Work mode        | Class A, fixed                                                                                                  |
| TX power         | 16 dBm at 868 MHz; sensitivity −137 dBm                                                                         |
| ADR              | On by default; if disabled the device transmits at the chosen spread factor                                     |
| Rejoin mode      | OTAA only; LinkCheckReq probes at the reporting interval (or double it when the interval is 35 minutes or less) |
| Confirmed mode   | Off; the device resends once if no ACK arrives                                                                  |

**The AppKey is the first thing to get wrong.** The guide documents the change: since the fourth quarter of 2025 the default OTAA AppKey is the Device EUI concatenated with itself, and the old shared string is what earlier devices — and older revisions of the same manual — expected. Read the Device EUI in ToolBox, try the EUI-derived key first on a recent unit, and fall back to the historic string before declaring a join failure. Milesight will also supply a device EUI list and random pre-purchase AppKeys, which is the right answer for a fleet of a hundred flats: with a shared default, every device in the building is readable by anyone who has read the manual.

**Class A decides when a command arrives.** The WT101 opens its receive windows only after it has transmitted. A setpoint change or a mode change sent at an arbitrary time sits on the network server until the next uplink — the reporting interval (ten minutes by default) or the next schedule event that causes a report. Integrators who expect a Class C behaviour conclude the device is broken. It is not: it is a battery-powered radiator thermostat behaving as the class requires. The one shortcut is `f9 3a` change reports, which make the device transmit when the target or the opening changes; and LoRaWAN 1.0.3, which lets the device request time from the network server instead of relying on the phone.

**Rejoin mode is a battery decision.** With rejoin enabled the device spends airtime on LinkCheckReq packets to validate the link and rejoins if nobody answers. It is only available in OTAA. On a well-covered site it costs little; on the edge of a gateway's range it is the difference between a silent device for weeks and a device that comes back.

### Power: two Li-FeS2 AA cells and the battery budget

| Limit                 | Value                                                                                                                       |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Supply                | 2 × 1.5 V AA, Li-FeS2 recommended, 3000 mAh in total                                                                        |
| Also accepts          | Alkaline (guide) — but battery life is much shorter                                                                         |
| Never                 | Li-SOCl₂                                                                                                                    |
| Suggested cell        | Maximum output current above 750 mA                                                                                         |
| Battery life          | Around 8 years at SF7 EU868, around 5 years at SF10 EU868 (10-minute interval, control once, 5-month heating season, 25 °C) |
| Operating temperature | −20 to +60 °C                                                                                                               |
| Storage temperature   | −40 to +70 °C, without batteries                                                                                            |
| Humidity              | 0 to 95 %, non-condensing                                                                                                   |
| Ingress protection    | IP30                                                                                                                        |
| Weight and size       | 170 g with batteries, Φ52 × 90 mm                                                                                           |

**Two cells, and a chemistry warning that is easy to miss.** The guide excludes Li-SOCl₂ and recommends a cell capable of more than 750 mA: the stepping motor draws a short pulse that a lithium thionyl chloride cell cannot deliver without a separate capacitor, and a weak alkaline cell will drop the supply during a stroke. Fit the two cells new together; the guide warns that mixing an old cell with a new one shortens life and miscalculates the level.

**The first hour is a lie.** After the batteries go in, the device reports 100 % battery regardless of what the cells actually hold; the first calculated level appears an hour later. A commissioning report taken in the first ten minutes is not a battery measurement.

**The eight-year figure is a laboratory result.** Milesight states it is tested under laboratory conditions and for guidance: 10-minute interval, control once, a five-month season at 25 °C, SF7 or SF10 in EU868. Raising the reporting interval, enabling change reports, leaving rejoin mode on, or fitting the device where the room is cold all move it. The real budget question is not the cell life but whether a hundred devices can be visited at all; plan the annual check so that a cell swap is a planned visit, not an emergency.

### Settings, thresholds and the 16-event heat schedule

| Group    | Setting                                                             | Range and default                                                                     |
| -------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Report   | Reporting interval                                                  | 1–1440 min, default 10                                                                |
| Display  | Temperature unit; mounting orientation; ambient temperature display | °C or °F; horizontal or vertical; enable or disable                                   |
| Control  | Temperature control                                                 | Enable or disable (enabling triggers a motor calibration)                             |
| Control  | Control mode                                                        | Automatic temperature control or valve opening control                                |
| Control  | Target temperature; tolerance; regulation range                     | 5–35 °C; tolerance in 0.1 °C; knob range default 10–28 °C (max 16–35, min 5–15)       |
| Control  | Open-window detection                                               | Cooling rate threshold; stop control for 1–1440 minutes; valve strategy               |
| Control  | Freeze protection                                                   | Threshold temperature; valve opened every 10 minutes to the threshold ± tolerance     |
| Safety   | Child lock                                                          | Locks the knob; ToolBox and downlink only                                             |
| Time     | Time zone; daylight saving time                                     | Quarter-hour offset; DST bias and start/end dates                                     |
| Schedule | Heating date                                                        | One enabled date period with start and end day, plus a non-heating reporting interval |
| Schedule | Heating events                                                      | Up to 16 events: enable, mode, target, interval, start minute, repeat day             |
| Advanced | Motor stroke calibration; effective stroke; temperature calibration | Calibration command; maximum opening %; offset in °C                                  |

**Automatic temperature control is a tolerance band, not a PID.** The device compares current and target temperature every ten minutes and drives the valve when the gap exceeds the tolerance; there is no proportional band on this model (that is the WT102's integrated control and the WT302's P/I). Factory tolerances are small and the knob range is bounded: by default the user can move the setpoint only between 10 and 28 °C.

**The heating date period is the master switch.** The guide's schedule model is one enabled date period per year (for example October 27 to March 31) with a non-heating reporting interval — 1440 minutes in the example, i.e. once a day. Temperature control stops outside the period, and the 16 events only execute inside it: an event whose repeat day is not selected fires once on the next occurrence. This is why the schedule must be written against a synced clock: sync through the ToolBox app, and on LoRaWAN 1.0.3 the device can ask the network server for the time as well.

**Open-window detection is a cooling-rate test.** When the room temperature falls faster than the configured rate (3 °C/min in the guide's example), the device stops temperature control, reports the window open and optionally closes the valve; it resumes when the temperature has been rising for ten minutes or reaches the target, or when the stop-control interval (1–1440 minutes, default 30) expires. A radiator in a cold room with a draughty window will trigger it; so will an opening door in winter. Choose the rate with the building's air changes in mind, not just the example.

**Freeze protection is a separate loop that keeps the valve exercised.** Below the threshold the device opens the valve and reports trigger; it runs the valve every ten minutes toward the threshold temperature ± tolerance and returns to normal when the room is warm again. It is what protects an empty flat in a cold snap — provided the batteries are in.

### Commissioning: NFC ToolBox, stroke calibration and the verification pass

There is no display menu and no cable: the WT101 is configured with the **Milesight ToolBox app over NFC**, with the phone's NFC antenna against the front of the device. The default ToolBox password is `123456`; change it at commissioning and record the new one.

1. **Fit the head and let it calibrate.** Rotating the head onto the base plate presses the calibration and tamper button and starts the stroke calibration. The LED flashes in a circle and then blinks twice when it is done, and the device sends its calibration packet (`08 e5 …`).
2. **Read the device over NFC and sync the clock and time zone.** Time zone matters twice: the schedule runs on the local time it implies, and DST is a rule you either enable or leave off.
3. **Set the heating date period and the events.** Date period first, then the 16 events. Export the configuration as a schedule file and import it to the next device — the guide's Save Schedule and Select Schedule are the bulk commissioning path.
4. **Set the temperature control mode and its parameters.** Automatic (target, tolerance, knob range), valve opening (percentage), open-window detection, freeze protection, child lock.
5. **Set the reporting interval for the site.** Ten minutes is the default. Remember the budget: battery life is quoted at that interval.
6. **Calibrate the temperature offset** against a reference thermometer after the device has been in place for a while; the value is added to the measured temperature and reported.
7. **Verify.** Confirm the join (basic-info packet), confirm one periodic report decodes exactly as the worked examples, turn the knob and confirm the target moves, send a downlink and confirm the change, remove the head and confirm the tamper record, put it back and confirm the calibration result.

**The order matters for one reason: control is refused until the stroke is calibrated.** In the guide's own words, motor stroke calibration must be performed to ensure temperature control — the device calibrates on power-up or restart, when temperature control is re-enabled, at the start of the heating period, and when a non-calibrated device is touched. If the calibration failed, the result record says why: out of range, uninstalled, cleared, or temperature control disabled.

### Installation, valve adapters and anti-theft

1. **Check the valve thread.** M30 × 1.5 mm goes straight on; anything else gets its adapter (Danfoss RA/RAV/RAVL, Giacomini, M28 for Comap, Herz, TA), with the base-plate arrow aligned to the display direction.
2. **Screw the base plate to the valve** and check the pin moves freely before the head goes on. A pin that is stuck open is not a thermostat problem, and a pin that is stuck shut will look like a failed calibration.
3. **Rotate the head clockwise** until it seats, then fit the hex socket cap and cover it with the screw cap.
4. **Fit the theft-deterring collar** to the base plate with its screw and nut; the optional anti-vandal cover encloses the whole head and is secured with a screw.
5. **Fit the head where the room air is**, not behind a curtain or above a radiator's own hot rising plume. The internal sensor is the control sensor in the default configuration.
6. **Commission**, then record: valve type and adapter, room, target, schedule file name, calibration offset, effective-stroke limit, battery date, Device EUI and ToolBox password owner.

**The tamper switch is the removal detector.** Removing the head releases the calibration and tamper button, and the device reports `06 00` uninstalled together with `08 e5` `03` calibration cleared. That is both an anti-theft alarm and a note that the stroke no longer applies.

### Maintenance, firmware and reset

* **Stroke calibration** — automatic on installation, power-up, reset, re-enabling of temperature control, at the start of a heating period, and on first user action for an uncalibrated device. Otherwise trigger it from ToolBox (`ffadff`) after any valve or adapter work.
* **Effective stroke** — enable and set a percentage to limit the maximum valve opening. Use it for hydraulic balancing where a radiator is over-fed; the guide's own wording is to limit the maximum heat dissipation to the radiator.
* **Templates and backup** — save the configuration as a template in ToolBox; export the JSON template file and write it to the next device of the same model and band.
* **Firmware** — FUOTA is supported, and the guide's upgrade section also covers the ToolBox path. Treat a firmware change as a project: one device first, payload and calibration re-verified.
* **Reset** — hold the reset button more than 3 s to reboot or more than 10 s to reset to factory defaults. Both are internal buttons: the device has to come off the plate.
* **Seasonal check** — at the start of the heating season check the offset, the clock, the DST rule, the heating date period, the reported valve opening and the battery; at the end, confirm the device is reporting the non-heating state.

### Frequently asked questions

**Does the WT101 need a gateway?** Yes. It is a LoRaWAN end device: gateway, network server and an application to receive its records.

**Which valve thread does it fit?** M30 × 1.5 mm directly; Danfoss RA, RAV, RAVL, Giacomini and M28 (Comap, Herz, TA) through adapters.

**Can it cool?** No. Heating only — the schedule is a heating schedule and there is no cooling control mode.

**Why does the valve read 99 % when it is fully open?** In valve-opening mode the display shows 99 when the setpoint is 100 %; the guide notes 100 % reads 99 on the seven-segment display.

**Why does the reported position go up as the valve closes?** Position counts toward the calibrated stroke: position = stroke means fully closed and 0 means fully open.

**Can the knob be locked?** Yes, child lock (`ff25`); once enabled only ToolBox or downlink can move the valve.

**How do I change the target when the schedule is running?** With the event executing, the knob changes the target for the current control mode; the schedule's next event overwrites it.

**Can I use my own room sensor?** Yes — the external sensor mode disables the internal NTC and accepts a temperature by downlink (`03 64`), with a timeout after which control stops. Note that `ff f8` then means "switch to internal sensor" instead of "automatic control".

**Does it report if someone takes it off the radiator?** Yes: the tamper record (`06 00 01`) plus the calibration-cleared status.

**Is BACnet supported?** The guide carries a BACnet control point list for integration via a Milesight gateway and default decoder; there is no native BACnet interface.

### LoRaWAN heating and cooling control: architecture, authority and the data model

**The WT101 is the battery-powered end of Milesight's radiator line.** A stepping motor drives the valve pin, an internal NTC reads room temperature to ±0.5 °C, and one knob with a white LED display replaces the numbered dial. It is fixed Class A, OTAA or ABP on FPort 85, and it runs for up to eight years on two Li-FeS2 AA cells in the datasheet's laboratory condition — SF7 and SF10 in EU868, a ten-minute reporting interval, one control cycle and a five-month heating season at 25 °C.

**A thermostat is a controller with a clock, not a thermometer that happens to have a relay.** A room sensor measures and reports; a thermostat measures, decides and then drives something — a motorised valve, a fan relay, a compressor contactor or an auxiliary heater. The decision comes from a control loop, and the loop needs three things the sensor never needs: a setpoint, a schedule and an authority rule that says who is allowed to change the setpoint right now. Everything a benchmark asks of a heating installation — comfort, energy, frost safety, auditable setpoints — is a property of that loop, not of the radio.

This is why a thermostat page has to be read as three separate documents in one: the **wiring** that decides whether the actuator can move, the **control logic** that decides when it should, and the **payload** that lets a platform see what happened. A project can get all three right and still fail if the install puts the unit on a surface warmer than the room air, or if the schedule runs on a clock that has drifted an hour at the change of season.

**The schedule is one heating date period with up to 16 heating events**, not 16 periods per day: each event carries a start time, a repeat-day bitmask and a target, and the whole set is bounded by the heating date. The applied temperature is the target plus the schedule's limit check; the room reading is ±0.5 °C, and the device is explicitly not a reference thermometer.

| Layer                | What to verify                                                                                     | Why it changes the result                                                                                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sensor and placement | Internal sensor type, accuracy, the 1.2–1.5 m mounting height, drafts and sun                      | A thermostat on a warm wall reads high and closes the valve early; the calibration offset exists for a reason and is not a substitute for siting                               |
| Control loop         | On/off deadband, proportional band and integral time, or a fixed valve opening                     | On/off with a 1 °C deadband is not the same equipment behaviour as a 0–10 V proportional loop; the same setpoint gives different average temperatures and different valve wear |
| Schedule and clock   | Periods per day, weekday/Saturday/Sunday split, date period, time zone and DST                     | A sixteen-event schedule is only right if the time base is right; a DST setting left behind is a one-hour offset for half the year                                             |
| Authority            | Which party can change the setpoint — local buttons, schedule, downlink, remote control permission | Two authorities writing the same setpoint produce a device that appears to ignore commands; the status packet names which one is active                                        |
| Actuator             | Valve stroke calibration, valve opening percentage, motor position, freeze protection              | Control is refused or wrong until the motor stroke has been calibrated on a TRV; a partially open valve is a silent under-heat                                                 |
| Radio and payload    | Class of operation, FPort 85, the record grammar, the byte order                                   | Class A reaches a thermostat only after an uplink; a decoder that reads the wrong byte order reports a plausible but wrong temperature                                         |

**The authority is simpler than on a WT2x1, but it is still split.** The schedule owns the target while a period is running, the knob owns it outside the schedule, and a downlink can write a target or a schedule event at any time — subject to Class A, which delivers that command only after the next uplink. The thermostat also protects itself: open-window detection closes the valve on a measured cooling rate, and freeze protection opens it below the configured room temperature.

**Two payload grammars run through this batch.** The WT30x fan-coil family wraps every record in a frame — start byte `55`, an ID byte, a two-byte length, the command or data block and a single checksum byte that is the sum of all preceding bytes modulo 256 — so a reader can validate a frame before trusting it. The WT10x radiator thermostats and the WT2x1 room thermostat use bare channel/type pairs: a channel byte, a type byte and then N data bytes, with multi-byte integers in little-endian order. In both families the periodic report repeats the same pairs every interval, the event packets (open window, freeze protection, tamper, calibration) arrive on their own pairs and on their own timing, and the downlinks reuse the same type codes as the uplinks they mirror. A decoder must therefore be written per model: a type code that means "motor position" on one radiator thermostat can be a fan record on another, and the same channel `03` carries temperature in one family and something else entirely in the next.

**Decode defensively and keep the raw frame.** Preserve the original hex string beside the decoded fields, decode only the pairs that the document for that exact model and firmware defines, and mark anything absent as missing rather than zero. A temperature of `0.0 °C` from a reset record and a temperature of `0.0 °C` from an actually frozen room are the same two bytes; the only thing that separates them is the record type and the context. Unit-test the decoder against the worked examples on this page — the periodic packet, the alarm packet and the calibration packet — before it meets a live device, and record the firmware version the test was run against. When a value is scaled (÷10 for a temperature, ÷2 for a humidity, ÷100 for a concentration) state the scaling next to the field in the code, because the most common production defect in a thermostat integration is not a missing field but a field divided by the wrong number.

### LoRaWAN identity, join, class of operation and downlink delivery

**Class A is the single most important row in the WT101 table.** The device opens its receive windows after an uplink, so a query or a setpoint change sent at an arbitrary moment waits for the ten-minute report or for the next schedule event that triggers one. Enabling change reports (`f9 3a`) makes the device transmit when the target or the opening changes, which shortens the wait; LoRaWAN 1.0.3 lets it request the time from the network server.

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

**The AppKey rule applies here as everywhere else in the batch.** Since Q4 2025 the default is the Device EUI written twice; earlier units use `5572404C696E6B4C6F52613230313823`. Rejoin mode is available in OTAA only and costs airtime in LinkCheckReq probes, and the supported bands are narrower than the rest of the family — the WT101 datasheet lists IN865, RU864 and EU868 only.

### Commissioning: ToolBox, the first join, calibration and the verification pass

**NFC is the configuration path.** The ToolBox app reads and writes the WT101 with the phone held to the front of the head; there is no USB port. The order that works is: insert the cells, attach the head to the adapter, run the stroke calibration, set the time and the schedule, join the network, then verify one periodic report against the worked example.

**Read, change, write, read again.** Every configuration step in this batch follows the same loop in Milesight ToolBox: read the device, change only the fields the site requires, write, then read a second time and compare against the written values. The default ToolBox password is `123456`, and the password used to write the device should be changed as soon as the unit is installed. NFC needs no cable or battery access but needs the phone's antenna in the right place — on a radiator thermostat it is the front face around the display, on the WT30x it is the panel, on the WT2x1 it is the marked area beside the screen. The WT2x1 and the WTS Hub also expose a USB-C port for a console, which is the fallback when NFC is blocked by a metal enclosure or a deep box.

**Stroke calibration must run before anything else.** The motor has to learn the travel of the valve it is fitted to; until it has, the opening percentage is a guess and temperature control is refused. Calibrate on installation, after every power-up and after any removal or refit of the head, and re-calibrate if the valve body changes adapter. The calibration result is reported as its own record.

**Calibration before control.** A radiator thermostat's motor has to learn the stroke of the valve it is fitted to — the distance from fully open to fully closed — and until it has, the percentage it reports is a guess. Each of the WT101 and WT102 guides describes when the stroke is recalibrated: on installation, on power-up or restart, after the valve has been removed and refitted, and whenever the device is told to re-enable temperature control. The calibration result is reported back as its own record, including the failure modes. On a fan-coil thermostat the matching step is the valve type and the deadband or proportional band rather than a stroke: the loop has to be tuned to the actuator (on/off or 0–10 V) and to the coil, and the default is deliberately conservative.

**The verification pass is a scripted sequence, not a look at a dashboard.** Confirm the device joined (network status icon solid, an uplink visible at the server), confirm one periodic report decodes exactly as the worked example on this page, send one read-back command and confirm the reply, change one setpoint and confirm that the change is reported and visible on the display, exercise the local button or knob and confirm the change is reported, then confirm the schedule executes at the next boundary. Record the Device EUI, the firmware version, the AppKey source, the reporting interval and a screenshot of the settings. A unit that has passed that sequence is commissioned; a unit that has only appeared in a dashboard is not.

### Acceptance, maintenance, security and field support

**Accept the unit against a script, not a dashboard.** Confirm the join, decode one periodic report against the worked example, read back the schedule with the documented query, change a target from the network and see it reported, turn the knob and confirm the change is reported, force an open-window event and confirm the valve closes and reports, then let one schedule boundary pass. Record the Device EUI, firmware version, AppKey source, adapter type and calibration result.

**Maintenance follows the season, not the calendar.** Before the heating season starts, check every thermostat in the building for the year's drifts: the calibration offset set last year, the DST rule, the reporting interval, the schedule that the tenant edited, and — on a radiator thermostat — whether the valve pin is free and whether the battery or energy-harvesting source still holds the charge it should. Mid-season, investigate reports of "the radiator is cold" in this order: is the valve actually being driven (motor position and valve opening percentage), is the setpoint the one you think it is, is the window sensor or the open-window detector holding the valve shut, is the room card or the occupancy input reporting away, and only then is it a mechanical fault in the valve body. After the season ends and heating is stopped, confirm the device's non-heating behaviour is what the document says and that the schedule does not keep calling for heat.

**Maintenance is a battery and adapter check once a season.** Inspect the cells and the terminals, confirm the head is finger-tight on the adapter, check the valve pin moves freely and re-run the calibration if it does not, and confirm the schedule and the time zone after the clocks change. The device is IP30 and indoor only: dust it, do not wash it.

**Security and data protection.** Change the default ToolBox password on every unit and keep the new password in the site record. Treat AppKeys, NwkSKeys, AppSKeys, multicast keys and template files as credentials: the default AppKey rule and the default ABP session keys in this batch are printed in every public guide, so a device left on defaults is a device anyone nearby can understand. Rotate keys through a documented step, revoke a retired device on the network server, and remove its template from shared phones. In an occupied building the room data is people data — occupancy, room-card state, whether a room is heated and therefore occupied — so keep project dashboards behind authenticated accounts and export only the fields the building needs. Physical security matters too: the anti-theft collar and lock ring on a radiator thermostat and the wall screws on a room thermostat are the only things preventing a casual removal, and the tamper record is the evidence trail when it happens.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, Device EUI, gateway and network server, the exact uplink or downlink hex, the observed and the expected result, and the configuration screenshot is resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port 85, the AppKey rule, the class of operation and reporting interval, the authority setting that decides who may change the setpoint, valve calibration and the motor, and DST. Record what was already tried. Milesight lists a technical support mailbox, an online support portal and a download centre at the end of each user guide, and the SensorDecoders repository carries the official decoder and encoder examples for the payloads reproduced on this page.

**Handover.** Record the room, the valve body and adapter, the Device EUI and firmware, the band and network server, the time zone, the heating date, the event table, the open-window and freeze limits, and the battery chemistry fitted.

**A handover record for the asset register.** Record the site, the room and the heating or cooling system the device serves; the model and order code; the Device EUI, serial number and firmware version; the radio band, channel plan, network server and application; the join mode and where the AppKey came from; the class of operation and reporting interval; the time zone and DST rule; the schedule and who is allowed to edit it; the setpoint range and any calibration offset; the valve type, adapter or relay rating; the room-card or occupancy input if fitted; the mounting position and height; the installation and commissioning dates; who owns the ToolBox password; and the last verified payload. That record is what makes a heating installation reproducible when the installer has moved on and the next batch of identical units arrives.

![Milesight WT101 smart radiator thermostat front view with LCD display](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/wt101.png)

_The WT101 head: a stepper motor under the white cover drives the valve pin, an internal NTC reads the room and a small LED display with one knob replaces the numbered wax-head dial. Image: Milesight._ ![Milesight WT10x smart radiator thermostat family banner](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/wt10x-smart-radiator-thermostat-banner.png)

_Milesight documents WT101 and WT102 in one WT10x family; the WT101 is the AA-cell model and the WT102 the harvesting one. Both fit an M30 × 1.5 mm valve through adapter rings. Image: Milesight._ ![Milesight WT10x weekly heating schedule and time period planning](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-plans.png)

_The WT101 holds one heating date period with up to 16 heating events; each event has a start time in minutes after midnight, its own repeat-day bitmask and a target temperature. Image: Milesight._ ![Milesight WT10x open-window detection feature](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-window-detection.png)

_Open-window detection watches for the sharp fall in room temperature that a draught causes and closes the valve for a configurable time so the radiator does not heat the street. Image: Milesight._ ![Milesight WT10x freeze protection feature](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-freeze-protection.png)

_Freeze protection opens the valve when the room falls below the configured limit, independently of the schedule and of the on/off state. Image: Milesight._ ![Milesight WT10x NFC one-touch configuration with the ToolBox app](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-nfc.png)

_NFC is the configuration path for the WT101: the ToolBox app reads and writes the settings with the phone held against the head, with no cable and no battery access. Image: Milesight._ ![Milesight WT10x LCD screen and front control](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-led-screen.png)

_The display shows the target temperature, the room temperature, the heating state and the network icon; the single knob turns the target up or down and the small buttons behind the head hold calibration and reset. Image: Milesight._ ![Milesight WT10x valve adapters for M30, Danfoss, Giacomini and M28 radiator valves](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-valve-adapaters.png)

_The box carries the adapter set for the common radiator valve threads — M30 × 1.5 mm directly, plus Danfoss, Giacomini and M28 rings — and the valve has to be calibrated after any change of adapter. Image: Milesight._ ![Milesight WT10x radiator thermostat system topology with gateway and platform](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/ecosystem/wt10x-solution-topology.png)

_One LoRaWAN gateway serves a floor of WT101 heads through a network server; the device is a fixed Class A endpoint, so a downlink waits for the next uplink or schedule report. Image: Milesight._ ![Milesight WT10x firmware update over the air support](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-fuota.png)

_Firmware is updated over the air as a FUOTA job driven by the network server, with the file from the Milesight document centre; the device must be joined and reporting to receive it. Image: Milesight._

### Official downloads and reference conflicts

| Official source                         | Link                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| WT10x product page (WT101/WT102 family) | https://www.milesight.com/iot/product/lorawan-sensor/wt10x                    |
| WT101 datasheet                         | https://resource.milesight.com/milesight/iot/document/wt101-datasheet-en.pdf  |
| WT101 user guide                        | https://resource.milesight.com/milesight/iot/document/wt101-user-guide-en.pdf |
| Milesight document centre               | https://www.milesight.com/products/docs/en/                                   |
| Milesight SensorDecoders                | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **The worked schedule example does not match its own labels.** The guide says "Set heating event 1" but sends `f934 00 …` — event ID `00`, not `01`; the event ID field is documented as 0–15 and the text uses one-based naming. Read the byte, not the heading.
2. **The `ff f8` offline-control command is documented twice with different option meanings.** In general settings, `01` means "switch to automatic temperature control mode"; in external-sensor mode it means "switch to internal temperature sensor". The mode decides which table applies, and a server that writes `01` generically will do the wrong thing on a unit with external sensor mode enabled.
3. **Battery chemistry is "Li-FeS2" on the datasheet but "Li-FeS2 or alkaline" in the guide**, and the guide separately warns that alkaline life is very short and that the cell must deliver more than 750 mA. Treat Li-FeS2 as the requirement.
4. **Battery life is quoted for a specific laboratory condition** (SF7/SF10 EU868, 10-minute interval, control once, five-month season, 25 °C) and is explicitly "for guideline purposes only". It is not a warranty.
5. **The AppKey default is revision-dependent.** Since Q4 2025 the default is Device EUI twice; earlier devices use `5572404C696E6B4C6F52613230313823`. Two units from the same order can differ.
6. **Supported bands are narrower than the rest of the family.** The WT101 datasheet lists IN865, RU864 and EU868 only, while the WT30x and WT2x1 list eight band groups; do not assume a US915 or AU915 WT101 exists because the family page exists.
7. **The datasheet lists one "control knob" but the guide's button table also references an internal calibration and tamper button and an internal reset button** — three physical controls, only one of them accessible without removing the head.
8. **The display's orientation is a manual setting, not an automatic one.** The datasheet calls the display "direction adjustment"; the guide makes clear the installer chooses horizontal or vertical.
9. **The workbook row is a snapshot.** SKU `MIL-WT101-868` at €85.56 on 18 December 2026 does not state which adapter kit is included with that particular listing or whether batteries ship; confirm with the supplier.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WT102 self-powered radiator thermostat](milesight-wt102-radiator-thermostat-energy-harvesting.md) · [WT30x fan coil thermostat](milesight-wt30x-thermostat.md) · [WT201 smart thermostat](milesight-wt201-smart-thermostat.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
