---
description: >-
  Milesight WT30x smart fan coil thermostat guide: WT301 two-wire on/off valve
  and WT302 0-10 V proportional-integral valve, 95-240 VAC supply, three-speed
  fan relay, NTC10K sensor, 5+1+1 weekly schedul
keywords:
  - Milesight WT30x
  - WT30x fan coil thermostat
  - WT301 thermostat
  - WT302 thermostat
  - MIL-WT301
  - MIL-WT302
  - smart fan coil thermostat
  - FCU thermostat LoRaWAN
  - WT30x datasheet
  - WT30x user guide
  - WT30x payload
  - WT30x downlink
  - WT301 on/off valve
  - WT302 0-10V valve
  - LoRaWAN thermostat
  - fan coil controller
  - WT30x schedule
  - Class C LoRaWAN thermostat
  - Milesight thermostat
  - OpenELAB wiki
---

# Milesight WT30x Smart Fan Coil Thermostat: WT301 On/Off and WT302 0–10 V Models, LoRaWAN Payloads, S

{% hint style="info" %}
**The Milesight WT30x is a mains-powered LoRaWAN room thermostat for two-pipe fan coil units (FCUs). It replaces a conventional FCU room thermostat, drives a three-speed fan and either a two-wire on/off motorised valve (WT301) or a 0–10 V proportional-integral valve (WT302), measures room temperature with an NTC10K sensor to ±0.5 °C, and holds a 5+1+1 weekly program of six periods per day. It is a fixed Class C LoRaWAN end device on FPort 85 with OTAA or ABP join, a 95–240 VAC supply, an 88 × 88 × 41.8 mm panel fitting an 86 mm square or European 60 mm round box, and an IP20 indoor rating.**
{% endhint %}

### What the WT30x is — and what it is not

The WT30x is the Milesight fan coil thermostat family: a wall-mounted touch panel that sits where the old FCU thermostat was, wired to the same fan coil, and adds LoRaWAN reporting, remote setpoint control, a weekly schedule, a keycard input for hotel rooms and an optional external NTC sensor. It is used in hotels, schools, offices and anywhere a two-pipe fan coil with a three-speed fan is the heating or cooling terminal. Milesight publishes one datasheet and one user guide for the family, with two model columns inside: the **WT301** switches a two-wire on/off motorised valve and the **WT302** drives a 0–10 V proportional-integral valve. Everything else — the panel, the radio, the protocol, the schedule, the inputs — is shared.

It is a thermostat with a relay board, and the limits matter as much as the features.

| Not this                                             | Consequence                                                                                                                                                                                                                              |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A four-pipe changeover controller                    | The WT30x is documented for **two-pipe** fan coil units only. The unrelated WT303/WT304 models that appear elsewhere in Milesight's catalogue are the four-pipe family; they are not documented by the WT30x datasheet or guide.         |
| A 0–10 V controller on every model                   | Only the WT302 has the 0–10 V proportional-integral output. The WT301 is on/off: its valve is either driven open or left closed.                                                                                                         |
| A valve actuator that works out of the box           | The thermostat switches or modulates a valve; the valve body, and on a two-wire unit its own actuator, is part of the fan coil, not of the thermostat.                                                                                   |
| A room sensor for a BMS                              | It reports temperature, setpoint, mode, fan state and keycard state over LoRaWAN; BACnet is reachable only through a Milesight gateway or the Milesight decoder and is flagged on the product page as under development.                 |
| A wireless-only device                               | It is a LoRaWAN end device needing a gateway and a network server. There is no Wi-Fi and no Bluetooth commissioning path: settings are made on the five keys, and Milesight states that LoRaWAN parameters are not locally configurable. |
| A device for damp or outdoor locations               | IP20, 0–45 °C operating, 5–95 % RH non-condensing: indoor dry rooms only.                                                                                                                                                                |
| A mains switch for a fan coil with a large contactor | The fan relay is rated 5 A resistive / 3 A inductive per the datasheet and product page; the valve relay is where the two sources disagree (see the conflict notes).                                                                     |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one family row:

| Workbook row | SKU           | Listing                               | Price (snapshot) |
| ------------ | ------------- | ------------------------------------- | ---------------- |
| 123          | none recorded | Milesight WT30X Thermostat (Fan Coil) | €128.40          |

Three things in that row deserve a second look. First, **the SKU column is empty**: the row names the family, not a variant, so it does not say whether €128.40 buys the WT301 or the WT302, nor which radio band is inside. Second, **the listing text "WT30X" is the family name** as Milesight uses it in the product page title and the datasheet cover ("WT30x Datasheet", model columns WT301 and WT302); there is no separate WT30X order code in the documentation reviewed. Third, the price is a December 2026 retail snapshot, not a quotation. Ask the supplier to confirm the variant — `WT301` (on/off valve) or `WT302` (0–10 V valve) — and the band before ordering; the same family is offered in CN470, EU868, RU864, IN865, AU915, US915, KR920 and AS923-1/2/3/4.

| Variant | Valve output                       | Ordering read-across                                                                                                          |
| ------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| WT301   | Two-wire on/off motorised valve    | Fan relay 5 A resistive / 3 A inductive; valve relay 3 A resistive / 1 A inductive per datasheet (5 A / 3 A per product page) |
| WT302   | 0–10 V proportional-integral valve | Same fan relay; 0–10 V output instead of a switched valve relay; P and I parameters exposed in the advanced settings          |

The packing list is fixed by the guide and is short, because the thermostat is only the panel and the mounting plate: **1 × WT30x device, 2 × mounting screws, 1 × quick start guide, 1 × warranty card**. There is no wall box, no wire, no valve, no external sensor and no antenna in the box — the antenna is inside the panel and the wall box is the one already in the wall.

| Item                   | Documented value                                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- |
| Compatible fan coil    | Two pipes, three-speed fan, 95–240 VAC                                                                          |
| Fan relay rating       | Resistance 5 A, inductive 3 A                                                                                   |
| Fan modes              | Low, Medium, High, Auto                                                                                         |
| Valve output           | Two-wire on/off motorised valve (WT301) or 0–10 V proportional-integral valve (WT302)                           |
| Valve relay rating     | Resistance 3 A, inductive 1 A per datasheet; 5 A / 3 A per product page                                         |
| Temperature sensor     | NTC10K internal; one external NTC input; optional room-temperature data from downlink                           |
| Set temperature range  | 5–35 °C, accuracy ±0.5 °C                                                                                       |
| Inputs                 | 1 × keycard switch input (dry contact), 1 × NTC input for an external sensor                                    |
| Radio                  | LoRaWAN, OTAA/ABP, Class C fixed, sensitivity −137 dBm; 16 dBm at 868 MHz, 19 dBm at 470 MHz, 22 dBm at 915 MHz |
| Display                | LCD screen with four-colour LED, display range 5–99 °C; five capacitive touch keys                              |
| Supply                 | 95–240 VAC, 50/60 Hz, consumption below 1.5 W                                                                   |
| Climate and protection | Operating 0–45 °C; storage −5–45 °C; 5–95 % RH non-condensing; IP20                                             |
| Enclosure              | White flame-retardant PC + ABS, 88 × 88 × 41.8 mm; 86 × 86 mm square box or European 60 mm round box            |
| Terminals              | Wire 2 × 1.5 mm² or 1 × 2.5 mm²                                                                                 |
| Approvals              | CE, RoHS (confirm the current declaration with the supplier)                                                    |

### Hardware: the panel, the terminals and the two valve outputs

The WT30x is a single square panel that pushes onto a mounting plate carrying the terminals. In the guide's installation sequence the circuit is proved dead first, the wires are landed on the terminals, the LED screen assembly is popped off the mounting plate by pushing it, the plate is screwed to the wall box, and the screen is clipped back on. The electrical model behind those terminals is simple: the thermostat takes a 95–240 VAC feed, switches that feed to the fan at the speed it selects (or through its auto-speed logic), and either switches the valve (WT301) or supplies a 0–10 V control signal (WT302). A dry-contact input accepts a hotel keycard switch, and a second input accepts an external NTC sensor for rooms where the panel cannot sit in the right place for a representative reading.

The guide carries separate wiring diagrams for the WT301 and WT302, and they are not interchangeable: one shows a switched valve output, the other the 0–10 V signal pair. Read the diagram that matches the variant printed on the label rather than the family diagram. On the mains side the same warning applies as for any panel thermostat: isolate the fan coil circuit at the breaker, prove it dead, and land the protective conductor as well as the live and neutral conductors because the metal back box and the fan coil chassis are part of the same earthed installation.

Around the terminal block the firmware exposes two things a commissioning engineer will use constantly. The first is the **room temperature source** (advanced setting 19 on the WT301, 20 on the WT302): the internal or external NTC by default (`00`), or an external value delivered by downlink (`01`). The second is the **external NTC input**, which is a thermistor input rather than a 0–10 V analogue input: the panel expects NTC10K, so a 0–10 V temperature transmitter cannot be substituted. When an external sensor is wired, check the reading after a few minutes of operation: the internal sensor stays present in the data record (`05`) and the external server value has its own field (`09`), so a platform that reads only `05` will still see the panel temperature even after the device has been told to control on the external value.

### Uplink payloads: the `55 01` frame, typed records and worked examples

The WT30x family does not use the bare channel/type grammar of the WT10x radiator thermostats. Every record is a frame:

| Field       | Bytes   | Meaning                                                                  |
| ----------- | ------- | ------------------------------------------------------------------------ |
| Start       | 1       | Fixed `55`                                                               |
| ID          | 1       | `01` for data and control frames, `02` for the enquiry frame             |
| Data length | 2       | Big-endian count of the bytes that follow the length (type plus content) |
| Data        | 2 or 10 | Type ID (1 byte) plus content (1 byte, or 9 bytes for `0f`)              |
| Checksum    | 1       | Sum of all preceding bytes, modulo 256                                   |

The type IDs are shared between uplinks and downlinks, which is the useful part of the design: the record that reports system state is the record that sets it.

| Type | Item                        | Content                                                |
| ---- | --------------------------- | ------------------------------------------------------ |
| `01` | System on/off               | `00` off, `01` on                                      |
| `02` | Button lock                 | `01` enable, `00` disable                              |
| `03` | System mode                 | `00` cooling, `01` heating, `02` ventilation           |
| `04` | Fan mode                    | `00` auto, `01` high, `02` middle, `03` low            |
| `05` | Room temperature            | INT8 ÷ 2, °C                                           |
| `06` | Set temperature             | INT8 ÷ 2, °C                                           |
| `07` | Keycard status              | `00` disconnected, `01` connected                      |
| `08` | Configuration mode          | `00` programme, `01` manual                            |
| `09` | External server temperature | INT8 ÷ 2, °C                                           |
| `0f` | All data                    | Reports `01` to `09` in that order, nine content bytes |

**Worked example — periodic packet.** `55 01 000a 0f 01000001332a000034 02` decodes as: start `55`, ID `01`, length `00 0a` = 10 bytes (type `0f` plus nine values), then `01` on, `00` button lock disabled, `00` cooling, `01` high fan, `33` → 51 ÷ 2 = **25.5 °C** room temperature, `2a` → 42 ÷ 2 = **21.0 °C** set temperature, `00` keycard disconnected, `00` programme mode, `34` → 52 ÷ 2 = **26.0 °C** external server temperature, and checksum `02` = (0x55 + 0x01 + 0x0a + 0x0f + 0x01 + 0x33 + 0x2a + 0x34) mod 256. Note the signed-looking temperature bytes: the content field is an INT8 divided by two, so a value above `7f` is negative — a room at −2.0 °C reports `fc`, not a large positive number.

**Three details in that example are the ones that break bad decoders.** The length field counts the type byte as well as the content, so a frame with `000a` carries nine data bytes after the type. The room temperature and the external server temperature are two different records that can legitimately disagree — one is inside the panel, the other is a value pushed by downlink for the panel to control on. And `0f` is not a wildcard in an uplink: the device actually sends the nine values in the documented order, so a decoder should read them positionally and not search for type codes.

**Event-driven reports.** Besides the periodic report — sent every reporting interval (1 minute by default) and also when a button changes a setting — the device reports a fresh frame whenever the state changes. The guide's periodic example is also the reply to the "enquiry all data" command, so an integration can poll on demand and receive exactly the same record shape.

### Downlink commands, enquiry frames and checksum arithmetic

Downlinks are the same frame with ID `01`, a command length of **2 bytes or 8 bytes** (type plus 1 or 7 content bytes) and the same modulo-256 checksum. Port 85 is the application port for both directions.

| Type | Command                     | Content                                                                          |
| ---- | --------------------------- | -------------------------------------------------------------------------------- |
| `01` | System on/off               | `00` off, `01` on                                                                |
| `02` | Button lock                 | `01` enable, `00` disable                                                        |
| `03` | System mode                 | `00` cooling, `01` heating, `02` ventilation                                     |
| `04` | Fan mode                    | `00` auto, `01` high, `02` middle, `03` low                                      |
| `05` | Set temperature             | INT8 ÷ 2, °C                                                                     |
| `06` | Configuration mode          | `00` programme, `01` manual                                                      |
| `07` | External server temperature | INT8 ÷ 2, °C; takes effect only when the room-temperature-source setting is `01` |
| `0f` | All commands                | Sends `01` to `07` in that order, seven content bytes                            |

**Worked example — switch on.** `55 01 0002 0101 5a` is start `55`, ID `01`, length 2, type `01` (system), content `01` (on), checksum `5a` (0x55 + 0x01 + 0x02 + 0x01 + 0x01 = 0x5a). **Worked example — set everything.** `55 01 0008 0f 010000012a0034 cd` is length 8 (type `0f` plus seven values): on, button lock disabled, cooling, high fan, `2a` = 21.0 °C set temperature, programme mode, `34` = 26.0 °C external server temperature, checksum `cd`.

**Enquiry frames.** A poll uses ID `02` and a fixed length of one byte: `55 02 0001 <type> <checksum>`, where the checksum is the fixed value for that type — `01`→`59`, `02`→`5a`, `03`→`5b`, `04`→`5c`, `05`→`5d`, `06`→`5e`, `07`→`5f`, `08`→`60`, `09`→`61`, `0f`→`67`. Asking for the room temperature is `55 02 0001 05 5d`, and a healthy reply is `55 01 0002 05 33 90`, which decodes as 51 ÷ 2 = 25.5 °C. Asking for everything is `55 02 0001 0f 67`, and the reply is the periodic frame above.

**Rules for building these by hand.** Compute the checksum over everything from the start byte up to but not including the checksum; do not include it. Length is always two bytes and always counts the type byte. A frame whose checksum is wrong is discarded without a reply, so a silent device is more often an arithmetic error than a radio problem. And because the WT30x is fixed Class C, the downlink does not have to wait for an uplink — but the network server's RX2 data rate and frequency must match the values in the device's appendix table, or the frame will be transmitted and never heard.

### LoRaWAN radio, Class C, RX2 and the D2D role

The WT30x is a mains-powered Class C device: it keeps its receive window open when it is not transmitting, so a command can be delivered at any moment. That is the reason the family can be used as a thermostat rather than as a monitor — a setpoint change arrives when the building operator sends it, not at the next scheduled report. The cost is continuous listening current, which the 95–240 VAC supply pays for.

| LoRaWAN parameter         | Documented value                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Join                      | OTAA (default) or ABP                                                                                                                                 |
| AppEUI                    | `24E124C0002A0001`                                                                                                                                    |
| Application port          | 85                                                                                                                                                    |
| AppKey (OTAA)             | WT301: `5572404C696E6B4C6F526132` + last 8 digits of the Device EUI; WT302: `5572404C696E6B4C6F52613230313823`                                        |
| ABP                       | DevAddr = last 8 digits of the Device EUI; NwkSKey and AppSKey are printed in the guide but left blank in the table reviewed — confirm with Milesight |
| LoRaWAN version           | 1.0.3                                                                                                                                                 |
| Work mode                 | Class C, fixed                                                                                                                                        |
| RX2 data rate / frequency | Per the appendix table of the guide; must match the network server                                                                                    |
| Confirmed mode            | Off; when enabled the device resends once if no ACK is received                                                                                       |
| ADR                       | On; when disabled the device sends at the chosen spread factor                                                                                        |
| TX power                  | 16 dBm (868 MHz) / 19 dBm (470 MHz) / 22 dBm (915 MHz)                                                                                                |

**The LoRaWAN settings gap is the family's most important caveat.** Section 5.3 of the user guide states plainly that the WT30x "does not support to configure LoRaWAN information" and that Milesight must be contacted to customise LoRaWAN settings before purchase. The same section then prints a full parameter table with defaults — AppEUI, port 85, OTAA, per-variant AppKeys, DevAddr rule, LoRaWAN 1.0.3, Class C, confirmed mode off, ADR on. The two statements sit on the same page and they cannot both be complete: either the device is pre-provisioned at the factory with the defaults printed in the table, or a customisation is needed before the order ships. Treat the table as what a factory-default unit carries, and treat any change of AppEUI, AppKey, band or sub-band as a pre-purchase item to confirm in writing.

**No Milesight D2D and no multicast on this family.** Unlike the WS switches and the WT2x1 thermostat, the WT30x guide documents no Milesight D2D controller or agent role and no multicast group configuration. Gateway-free peer control is therefore not part of this family's documented feature set: a WT30x needs a LoRaWAN gateway and network server, or a Milesight gateway acting as a BACnet bridge. If a specification requires D2D in a fan-coil room, the WT2x1 is the documented route.

**BACnet.** The guide carries a BACnet control point list for integration through a Milesight gateway or the Milesight default decoder and encoder: `thermostat_status` (binary value), `btn_lock_enable` (binary value), `mode` (multistate, 1 cool / 2 heat / 3 fan), `fan_speed` (multistate, 1 auto / 2 high / 3 middle / 4 low), `temperature` (analog input), `target_temperature` (analog value), `card_mode` (multistate, 1 disconnected / 2 connected), `control_mode` (multistate, 1 programme / 2 manual) and `server_temperature` (analog value), each with a matching `query_*` object for polling. The product page meanwhile carries the footnote that integration with BACnet "is under development and will be available soon". Both statements are live; confirm the firmware and gateway version that deliver the point list before promising a BMS integration.

### Mains power, relay ratings and environmental limits

The WT30x has no battery and no energy budget to manage: it runs from the fan coil's 95–240 VAC supply at under 1.5 W. What has to be sized instead is the load behind the relays. The datasheet gives the fan relay as 5 A resistive and 3 A inductive and the valve relay as 3 A resistive and 1 A inductive; the product page's specification table prints both relays as 5 A resistive and 3 A inductive. The difference matters on paper for a valve circuit, and it matters in practice for an inductive load such as a small motorised valve or a fan motor: an inductive rating is lower than a resistive rating because of the inrush and the arc at break. Work to the lower figure — 3 A resistive / 1 A inductive on the valve — until the supplier confirms which table is current, and use the thermostat to switch a contactor for anything larger.

| Limit                        | Value                                                               |
| ---------------------------- | ------------------------------------------------------------------- |
| Supply voltage and frequency | 95–240 VAC, 50/60 Hz                                                |
| Power consumption            | Below 1.5 W                                                         |
| Fan relay                    | 5 A resistive, 3 A inductive                                        |
| Valve relay                  | 3 A resistive / 1 A inductive (datasheet); 5 A / 3 A (product page) |
| Operating temperature        | 0–45 °C                                                             |
| Storage temperature          | −5–45 °C                                                            |
| Relative humidity            | 5–95 %, non-condensing                                              |
| Ingress protection           | IP20                                                                |
| Terminal capacity            | 2 × 1.5 mm² or 1 × 2.5 mm²                                          |
| Display range                | 5–99 °C                                                             |

The 0–45 °C operating range and the IP20 rating are the two limits that most often disqualify a site. A plant room in summer will exceed 45 °C; a bathroom or a kitchen wall will see condensation. The WT30x belongs in a dry conditioned room on the inside face of a wall, about 1.5 m above the floor, in the room's normal air circulation — and specifically not near a hot or cold source, not in direct sun, not behind a door or in a corner dead spot, not on a wall with a concealed chimney or pipe, not next to metal work that shadows the antenna, and not where vibration or electromagnetic interference is present.

### Settings, thresholds and the 5+1+1 weekly schedule

Every setting on the WT30x is reached from the five keys: POWER, MODE, FAN, UP and DOWN. At the top level POWER turns the thermostat on and off; MODE cycles system mode through HEATING, COOLING and VENTILATION (in ventilation the valve is off but the fan runs); FAN cycles fan speed through AUTO, HIGH, MED and LOW; holding MODE enters the manual/programme selection and the clock and schedule editors; holding UP and DOWN together for three seconds toggles the button lock.

The **advanced settings menu** is entered from off: press POWER to turn the thermostat off, then hold MODE and FAN together for five seconds. Press MODE to confirm and exit, or wait and the device saves and leaves on its own. The menu is numbered, and the numbering differs by variant.

| Code  | Function                                                                                                                                                                                                                                                                      | Options                                                                        | Default |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------- |
| 1     | Temperature compensation (calibration)                                                                                                                                                                                                                                        | −9 to +9 °C added to the room temperature                                      | −3 °C   |
| 2     | Fan control                                                                                                                                                                                                                                                                   | `00` fan off when the setpoint is reached; `01` fan keeps running at low speed | `00`    |
| 3     | Button lock                                                                                                                                                                                                                                                                   | `00` half lock (all but POWER); `01` full lock                                 | `01`    |
| 4     | System mode selection                                                                                                                                                                                                                                                         | `00` cooling/ventilation; `01` cooling/heating/ventilation                     | `01`    |
| 5     | Minimum set temperature                                                                                                                                                                                                                                                       | 5–15 °C                                                                        | 5 °C    |
| 6     | Maximum set temperature                                                                                                                                                                                                                                                       | 15–35 °C                                                                       | 35 °C   |
| 7     | Time mode                                                                                                                                                                                                                                                                     | `00` 12-hour; `01` 24-hour                                                     | `01`    |
| 8     | Display mode                                                                                                                                                                                                                                                                  | `00` set and room temperature; `01` set temperature only                       | `00`    |
| 9     | Keycard function (no keycard connected)                                                                                                                                                                                                                                       | `00` energy-saving (ECO) temperature; `01` standby — fan and valve relays off  | `00`    |
| 10    | Keycard heating energy-saving temperature                                                                                                                                                                                                                                     | 10–30 °C                                                                       | 20 °C   |
| 11    | Keycard cooling energy-saving temperature                                                                                                                                                                                                                                     | 10–30 °C                                                                       | 26 °C   |
| 12    | Daytime brightness                                                                                                                                                                                                                                                            | 0–8                                                                            | 3       |
| 13    | Night brightness                                                                                                                                                                                                                                                              | 0–8                                                                            | 1       |
| 14–20 | **WT301 only:** dead zone 1–5 °C (1 °C); report interval 1–60 min (1 min); LoRaWAN mode `00` SerialNet / `01` AT; keycard function `00` on / `01` off (default `01`); time zone 0–24 where `12` is UTC+0 (12); room temperature sensor `00` NTC / `01` downlink (00); version | —                                                                              | —       |
| 14–21 | **WT302 only:** report interval 1–60 min (1 min); P value 1–10 (2); I value 1–60 s (40 s); LoRaWAN mode, keycard function, time zone and room temperature sensor as above; version                                                                                            | —                                                                              | —       |

**The default temperature compensation is −3 °C, and it is not a mistake.** Milesight ships the panel reading three degrees above the temperature it is asked to control, and the fitter is expected to trim the offset on site (or to trust it, if the panel is mounted where the air is warmer than the room). Two panels in the same corridor fitted by two engineers will therefore disagree unless the offset is recorded. Write the offset into the asset record and check it at the start of each heating season.

**The WT301 dead zone is a deadband, not a delay.** With the dead zone at its default of 1 °C the valve begins to cool when the room rises above setpoint plus the dead zone and begins to heat when the room falls below setpoint minus the dead zone. It is the classic on/off band; widen it to stop short-cycling a slow coil, narrow it for tighter control.

**The WT302's P and I values are the proportional band and the integral time.** The guide explains the proportional band as the change in ambient temperature needed for the output to travel from 0 to 100 %: with P = 2, a 5 °C error opens the valve about 10 %, and with P = 4 the same error opens it about 20 %. The integral time (default 40 s, range 1–60 s) sets how fast the integral term drives the remaining error to zero; too short and the loop oscillates, too long and it is sluggish. These two numbers are the whole reason to choose a WT302 over a WT301: the 0–10 V output plus a PI loop is what lets a fan coil modulate its chilled or hot water flow instead of cycling it.

**The 5+1+1 schedule.** Weekday, Saturday and Sunday each have six periods — effectively five weekday periods plus one weekday, Saturday and Sunday. The defaults are a reasonable office pattern: on weekdays 06:00 at 20 °C, 08:00 at 15 °C, 11:30 at 15 °C, 13:30 at 15 °C, 17:00 at 22 °C and 22:00 at 15 °C; on Saturday and Sunday 06:00 to 17:00 at 20 °C and 22:00 at 15 °C. In programme mode the UP and DOWN keys do not change the setpoint — the schedule owns it — which is the correct behaviour for a hotel or a school and a common source of "the buttons do not work" calls.

### Commissioning by keypad, and the boundary of what can be set locally

Everything above is set on the panel. There is no app, no NFC field and no USB port on the WT30x, and the guide is explicit that the LoRaWAN parameters cannot be configured on the device. That makes the commissioning sequence unusually important, because the settings that must be right are physical and local:

1. **Bench-check the variant.** Confirm from the label and the terminal layout whether the unit is a WT301 (switched valve) or a WT302 (0–10 V). A WT302 wired to a two-wire valve, or a WT301 driving a 0–10 V input, will not control anything however good the radio is.
2. **Land the wires and read the wiring diagram for that variant.** Isolate the fan coil at the breaker first, prove dead, connect fan speeds, valve, mains and any keycard or external NTC input, then fit the plate and clip the panel on.
3. **Set the clock, the weekday and the schedule.** Hold MODE to reach the clock editor (minutes, then hours, then weekday) and the schedule editor (six periods per day group).
4. **Set the time zone.** It is a numbered advanced setting, not a menu of city names: `0` to `24` maps to UTC−12 to UTC+12 and `12` means UTC+0. Set it to the site's offset, and decide whether the site observes daylight saving — the WT30x has no DST register, so a site that shifts its clocks must either accept a one-hour offset for part of the year or have its network server's scheduler compensate.
5. **Trim the calibration.** Measure the room with a reference thermometer after the unit has been powered for an hour, then set the compensation so the panel agrees.
6. **Set the minimum and maximum setpoints, the button lock mode and the display mode** for the user group. A hotel corridor wants full lock and setpoint limits; an office wants half lock.
7. **Choose the keycard behaviour.** With a keycard input wired, setting 9 decides what happens when the card is removed: an ECO temperature (20 °C heating / 26 °C cooling by default) or full standby with fan and valve relays off. Setting 17 (WT301) or 18 (WT302) enables or disables the function.
8. **Set the report interval.** One minute by default — sane for a room thermostat on mains power, and the reason a large site should be planned around the resulting uplink volume: 1,440 frames per device per day at the default.
9. **Confirm the join and the payload.** Only after the LoRaWAN parameters are known to be provisioned correctly from the factory: watch the network-status icon on the display (blinking = deactivated, static = activated) and confirm that the periodic frame decodes to the values on the screen.

### Deployment, installation and site layout

The WT30x installs in a standard 86 mm square pattress box or a European 60 mm round box — the two box standards Milesight explicitly lists — and fits either with the same panel. That makes it a candidate for a refurbishment where the wiring is already in the wall: pull the old FCU thermostat, photograph the wires, land them on the WT30x plate, and the room is back in service in an hour. Two cautions come with that convenience. First, an existing FCU thermostat may be a 24 VAC device while the WT30x is a 95–240 VAC device: confirm the control voltage at the coil before connecting anything. Second, an old installation may have only three or four wires (fan, valve, live, neutral) where the WT30x's features assume a keycard input or an external NTC — do not assume the wires in the wall are enough for the feature list.

For layout across a building, plan the LoRaWAN coverage around the panel's environment: a metal back box, a wall of foil-backed plasterboard and a corridor of concrete will each take their toll on a 16 dBm 868 MHz link, and the panel is a fixed Class C device that must be reachable at will. Use the radio survey to decide how many gateways a floor needs, and check the signal of the worst-served room, not the average. Plan the addressing convention before installation: one application per building, a Device EUI-to-room table in the asset register, and a naming rule in the network server that makes a frame tell you which room it came from.

### Maintenance, firmware and reset

There is no battery and nothing to clean but the panel face. The maintenance cycle is therefore a settings audit, an actuator test and a season check:

* **At the start of each heating and cooling season**, verify the schedule still matches the building's hours, the time zone and clock are correct, the setpoint limits have not been edited, and the calibration offset is the one recorded at commissioning.
* **Annually**, exercise the fan through all three speeds and the AUTO mode from the panel, and (WT301) command the valve open and closed, or (WT302) command a 0 % and a 100 % opening, confirming the coil responds. A valve that has sat closed all summer can be stuck by the autumn; finding that in September is cheaper than finding it in January.
* **When firmware is updated**, record the version before and after, re-test one panel, and confirm the payload layout and the BACnet point list are unchanged for the gateway that consumes them.

The guide does not give a factory-reset key sequence for the WT30x — the reset path documented for this family is the ToolBox route used on other Milesight devices, and the guide has no maintenance chapter for it. Treat a factory reset as a manufacturer-support action and confirm the procedure in writing before performing one on an installed unit, because a reset returns the panel to the default AppKey and the LoRaWAN provisioning that cannot be re-entered locally.

### Frequently asked questions

**Does the WT30x need a gateway?** Yes. It is a LoRaWAN end device; it needs a gateway and a network server (or a Milesight gateway bridging into a platform).

**WT301 or WT302?** Look at the valve. A two-wire on/off motorised valve takes the WT301. A 0–10 V proportional-integral valve takes the WT302, which also gives you the P and I parameters.

**Can I change the LoRaWAN settings myself?** No. The guide says the device does not support local LoRaWAN configuration and that Milesight must be asked to customise it before purchase. Make that request with the order.

**Is it Class A, B or C?** Class C, fixed. It listens continuously and must be mains powered.

**Why is the default temperature compensation −3 °C?** Because the panel warms up inside its own enclosure; Milesight ships a −3 °C offset so that an uncalibrated panel reads the room rather than the wall. Trim it on site and record the value you leave behind.

**Can it work with a keycard switch?** Yes — one dry-contact input. Setting 9 decides whether removing the card drops the room to an ECO temperature or switches the fan and valve off altogether.

**What does the external NTC input do?** It accepts a wired NTC10K sensor in place of the internal one (setting 19 on the WT301 / 20 on the WT302, option `00`). A control value can also be sent from the network as a downlink (option `01`), which is the way to use a room sensor from another system.

**Can it control a four-pipe fan coil?** Not per the WT30x documentation: the datasheet and guide describe a two-pipe, three-speed fan coil unit only. Milesight lists WT303/WT304 separately.

**Does it work with Milesight D2D?** No D2D role is documented for WT30x. Use the WT2x1 if gateway-free peer control is required.

**What is the display showing when the buttons go dark?** The screen sleeps after three seconds without a press; press any key to wake it. The network icon is the quick health check: blinking means the network is deactivated, static means activated.

**Is BACnet available?** The guide has a BACnet control point list for integration via a Milesight gateway; the product page still marks BACnet as under development. Confirm the firmware and gateway that deliver it.

### LoRaWAN heating and cooling control: architecture, authority and the data model

**WT30x is the fan coil thermostat family: one panel, two valve outputs.** The WT301 switches a two-wire on/off motorised valve; the WT302 produces a 0–10 V proportional-integral signal for a modulating valve. Both are two-pipe, three-speed fan coil controllers on a 95–240 VAC supply, and both share the same panel, the same `55 01` payload grammar, the same 5+1+1 schedule and the same 5–35 °C setpoint range.

**A thermostat is a controller with a clock, not a thermometer that happens to have a relay.** A room sensor measures and reports; a thermostat measures, decides and then drives something — a motorised valve, a fan relay, a compressor contactor or an auxiliary heater. The decision comes from a control loop, and the loop needs three things the sensor never needs: a setpoint, a schedule and an authority rule that says who is allowed to change the setpoint right now. Everything a benchmark asks of a heating installation — comfort, energy, frost safety, auditable setpoints — is a property of that loop, not of the radio.

This is why a thermostat page has to be read as three separate documents in one: the **wiring** that decides whether the actuator can move, the **control logic** that decides when it should, and the **payload** that lets a platform see what happened. A project can get all three right and still fail if the install puts the unit on a surface warmer than the room air, or if the schedule runs on a clock that has drifted an hour at the change of season.

**The loop is deliberately simple on the WT301 and tunable on the WT302.** A WT301 compares the room temperature with the setpoint across a dead zone (1–5 °C, default 1 °C) and energises the valve when the room leaves the band; the WT302 instead modulates a 0–10 V output from a proportional band (P, 1–10, default 2) and an integral time (I, 1–60 s, default 40 s). Milesight's own worked example is the clearest statement of what P means: with P = 2 a 5 °C error opens the valve about 10 %, with P = 4 the same error opens it about 20 %.

| Layer                | What to verify                                                                                     | Why it changes the result                                                                                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sensor and placement | Internal sensor type, accuracy, the 1.2–1.5 m mounting height, drafts and sun                      | A thermostat on a warm wall reads high and closes the valve early; the calibration offset exists for a reason and is not a substitute for siting                               |
| Control loop         | On/off deadband, proportional band and integral time, or a fixed valve opening                     | On/off with a 1 °C deadband is not the same equipment behaviour as a 0–10 V proportional loop; the same setpoint gives different average temperatures and different valve wear |
| Schedule and clock   | Periods per day, weekday/Saturday/Sunday split, date period, time zone and DST                     | A sixteen-event schedule is only right if the time base is right; a DST setting left behind is a one-hour offset for half the year                                             |
| Authority            | Which party can change the setpoint — local buttons, schedule, downlink, remote control permission | Two authorities writing the same setpoint produce a device that appears to ignore commands; the status packet names which one is active                                        |
| Actuator             | Valve stroke calibration, valve opening percentage, motor position, freeze protection              | Control is refused or wrong until the motor stroke has been calibrated on a TRV; a partially open valve is a silent under-heat                                                 |
| Radio and payload    | Class of operation, FPort 85, the record grammar, the byte order                                   | Class A reaches a thermostat only after an uplink; a decoder that reads the wrong byte order reports a plausible but wrong temperature                                         |

**Three authorities can move the setpoint, and the device says which one is in charge.** In programme mode the weekly schedule owns the setpoint and the UP/DOWN keys do nothing; in manual mode the keys own it; over the network a downlink (`55 01 0002 0501 5a`-style frames) can write it at any time because the panel is fixed Class C. A keycard switch adds a fourth: the card state in record `07` can drop the room to an ECO temperature or switch the fan and valve off.

**Two payload grammars run through this batch.** The WT30x fan-coil family wraps every record in a frame — start byte `55`, an ID byte, a two-byte length, the command or data block and a single checksum byte that is the sum of all preceding bytes modulo 256 — so a reader can validate a frame before trusting it. The WT10x radiator thermostats and the WT2x1 room thermostat use bare channel/type pairs: a channel byte, a type byte and then N data bytes, with multi-byte integers in little-endian order. In both families the periodic report repeats the same pairs every interval, the event packets (open window, freeze protection, tamper, calibration) arrive on their own pairs and on their own timing, and the downlinks reuse the same type codes as the uplinks they mirror. A decoder must therefore be written per model: a type code that means "motor position" on one radiator thermostat can be a fan record on another, and the same channel `03` carries temperature in one family and something else entirely in the next.

**Decode defensively and keep the raw frame.** Preserve the original hex string beside the decoded fields, decode only the pairs that the document for that exact model and firmware defines, and mark anything absent as missing rather than zero. A temperature of `0.0 °C` from a reset record and a temperature of `0.0 °C` from an actually frozen room are the same two bytes; the only thing that separates them is the record type and the context. Unit-test the decoder against the worked examples on this page — the periodic packet, the alarm packet and the calibration packet — before it meets a live device, and record the firmware version the test was run against. When a value is scaled (÷10 for a temperature, ÷2 for a humidity, ÷100 for a concentration) state the scaling next to the field in the code, because the most common production defect in a thermostat integration is not a missing field but a field divided by the wrong number.

### LoRaWAN identity, join, class of operation and downlink delivery

**The WT30x table is the most prescriptive in this batch and the least configurable.** The guide prints AppEUI `24E124C0002A0001`, port 85, OTAA, LoRaWAN 1.0.3, Class C and a per-variant AppKey — `5572404C696E6B4C6F526132` plus the last 8 digits of the Device EUI on the WT301, and the fixed string `5572404C696E6B4C6F52613230313823` on the WT302 — and then states that LoRaWAN information cannot be configured on the device. For ABP the guide gives DevAddr as the last 8 digits of the Device EUI but leaves the NwkSKey and AppSKey rows blank.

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

**No D2D and no multicast.** The WT30x guide documents neither a Milesight D2D controller/agent role nor multicast group configuration. Gateway-free peer control is a WT2x1 feature, not a WT30x feature. The documented integration paths are a standard LoRaWAN gateway and network server, Milesight IoT Cloud, MQTT platforms, and BACnet through a Milesight gateway using the point list in the guide's chapter 7.

**Class C is what makes this a thermostat rather than a monitor.** Because the receive window is open when the device is not transmitting, a setpoint change or a mode change arrives without waiting for an uplink. The network server still has to use the RX2 data rate and frequency printed in the guide's appendix, and those values differ by band — the appendix is the authority, not a default.

### Commissioning: ToolBox, the first join, calibration and the verification pass

**The WT30x has no app, no NFC and no USB: the panel is the configuration tool.** Basic settings are the five keys — POWER for on/off, MODE for HEATING/COOLING/VENTILATION, FAN for AUTO/HIGH/MED/LOW, a hold on MODE for the manual/programme choice, the clock and the 5+1+1 schedule, and a three-second hold on UP+DOWN for the button lock. The advanced menu is entered by switching the thermostat off with POWER and then holding MODE and FAN together for five seconds.

**Read, change, write, read again.** Every configuration step in this batch follows the same loop in Milesight ToolBox: read the device, change only the fields the site requires, write, then read a second time and compare against the written values. The default ToolBox password is `123456`, and the password used to write the device should be changed as soon as the unit is installed. NFC needs no cable or battery access but needs the phone's antenna in the right place — on a radiator thermostat it is the front face around the display, on the WT30x it is the panel, on the WT2x1 it is the marked area beside the screen. The WT2x1 and the WTS Hub also expose a USB-C port for a console, which is the fallback when NFC is blocked by a metal enclosure or a deep box.

**Nothing about the radio is set here.** There is no register on the panel for AppEUI, AppKey, band or sub-band, so commissioning has to begin earlier: with the purchase order, where the variant (WT301 or WT302), the band and any custom LoRaWAN parameters are specified to Milesight. On site the checks are the wiring, the clock, the time zone (numbered 0–24, where 12 is UTC+0), the temperature compensation (factory −3 °C), the setpoint limits, the button-lock mode, the keycard behaviour and the reporting interval (1 minute by default).

**Read the clock before the schedule.** The schedule only executes against the panel's own clock and weekday, and the WT30x has no daylight-saving register: a site that shifts its clocks will need the schedule re-based, or the network server's automation to carry the shift instead. After the join, confirm the network icon on the display is static (blinking means deactivated) and that the periodic frame decodes to the values the panel is showing.

**Calibration before control.** A radiator thermostat's motor has to learn the stroke of the valve it is fitted to — the distance from fully open to fully closed — and until it has, the percentage it reports is a guess. Each of the WT101 and WT102 guides describes when the stroke is recalibrated: on installation, on power-up or restart, after the valve has been removed and refitted, and whenever the device is told to re-enable temperature control. The calibration result is reported back as its own record, including the failure modes. On a fan-coil thermostat the matching step is the valve type and the deadband or proportional band rather than a stroke: the loop has to be tuned to the actuator (on/off or 0–10 V) and to the coil, and the default is deliberately conservative.

**The verification pass is a scripted sequence, not a look at a dashboard.** Confirm the device joined (network status icon solid, an uplink visible at the server), confirm one periodic report decodes exactly as the worked example on this page, send one read-back command and confirm the reply, change one setpoint and confirm that the change is reported and visible on the display, exercise the local button or knob and confirm the change is reported, then confirm the schedule executes at the next boundary. Record the Device EUI, the firmware version, the AppKey source, the reporting interval and a screenshot of the settings. A unit that has passed that sequence is commissioned; a unit that has only appeared in a dashboard is not.

### Acceptance, maintenance, security and field support

**Acceptance is a thirty-minute script per panel.** Confirm the variant and its wiring against the coil, confirm the join, decode one periodic frame against the worked example, change the mode and the fan speed from the keys and confirm both appear on the next report, send one enquiry (`55 02 0001 05 5d`) and compare the reply with the display, command one setpoint change over the network, remove and re-insert the keycard and confirm record `07`, then verify the schedule executes at the next period boundary. Photograph the wiring and record the calibration offset.

**Maintenance follows the season, not the calendar.** Before the heating season starts, check every thermostat in the building for the year's drifts: the calibration offset set last year, the DST rule, the reporting interval, the schedule that the tenant edited, and — on a radiator thermostat — whether the valve pin is free and whether the battery or energy-harvesting source still holds the charge it should. Mid-season, investigate reports of "the radiator is cold" in this order: is the valve actually being driven (motor position and valve opening percentage), is the setpoint the one you think it is, is the window sensor or the open-window detector holding the valve shut, is the room card or the occupancy input reporting away, and only then is it a mechanical fault in the valve body. After the season ends and heating is stopped, confirm the device's non-heating behaviour is what the document says and that the schedule does not keep calling for heat.

**Maintenance is seasonal and mechanical.** At the start of each season check the offset, the clock, the time zone, the setpoint limits and the schedule; exercise the fan through all speeds and the valve from fully closed to fully open so a stuck valve is found before it matters. Clean the panel with a dry cloth — it is IP20 — and check the plate is tight to the wall. Because the device is mains powered, any work inside the plate is a breaker-off job.

**Security and data protection.** Change the default ToolBox password on every unit and keep the new password in the site record. Treat AppKeys, NwkSKeys, AppSKeys, multicast keys and template files as credentials: the default AppKey rule and the default ABP session keys in this batch are printed in every public guide, so a device left on defaults is a device anyone nearby can understand. Rotate keys through a documented step, revoke a retired device on the network server, and remove its template from shared phones. In an occupied building the room data is people data — occupancy, room-card state, whether a room is heated and therefore occupied — so keep project dashboards behind authenticated accounts and export only the fields the building needs. Physical security matters too: the anti-theft collar and lock ring on a radiator thermostat and the wall screws on a room thermostat are the only things preventing a casual removal, and the tamper record is the evidence trail when it happens.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, Device EUI, gateway and network server, the exact uplink or downlink hex, the observed and the expected result, and the configuration screenshot is resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port 85, the AppKey rule, the class of operation and reporting interval, the authority setting that decides who may change the setpoint, valve calibration and the motor, and DST. Record what was already tried. Milesight lists a technical support mailbox, an online support portal and a download centre at the end of each user guide, and the SensorDecoders repository carries the official decoder and encoder examples for the payloads reproduced on this page.

**The warranty and support path runs through the order record.** Keep the variant, the band, the Device EUI, the AppKey source and the firmware version beside the order. The WT30x guide carries no firmware download page of its own: firmware and the decoder come from the Milesight document centre and the SensorDecoders repository, and a firmware change on a live installation should be rehearsed on one panel and its payload and BACnet objects re-verified before a rollout.

**Handover.** Record the room and fan coil served; the variant and order code; the Device EUI and firmware version; the gateway and network server; the band and channel plan; the time zone and whether DST applies; the schedule and setpoint limits; the calibration offset; the button-lock mode; the keycard behaviour; whether an external NTC is wired and where; and the last verified payload.

**A handover record for the asset register.** Record the site, the room and the heating or cooling system the device serves; the model and order code; the Device EUI, serial number and firmware version; the radio band, channel plan, network server and application; the join mode and where the AppKey came from; the class of operation and reporting interval; the time zone and DST rule; the schedule and who is allowed to edit it; the setpoint range and any calibration offset; the valve type, adapter or relay rating; the room-card or occupancy input if fitted; the mounting position and height; the installation and commissioning dates; who owns the ToolBox password; and the last verified payload. That record is what makes a heating installation reproducible when the installer has moved on and the next batch of identical units arrives.

![Milesight WT30x smart fan coil thermostat front panel with LCD and five capacitive touch keys](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/fan-coil-thermostat-front.png)

_The WT30x panel: an LCD with four-colour LED backlight, five capacitive touch keys (POWER, MODE, FAN, UP, DOWN) and an internal antenna. The same panel is the WT301 and the WT302; only the valve output behind the mounting plate differs. Image: Milesight._ ![Milesight WT30x fan coil thermostat rear mounting plate and terminals](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/fan-coil-thermostat-back.png)

_The mounting plate carries the mains, fan, valve, keycard and external NTC terminals and clips into an 86 mm square or European 60 mm round box. The screen assembly is pushed off the plate for wiring. Image: Milesight._ ![Milesight WT30x fan coil thermostat installation into an 86 mm square or European 60 mm round box](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-installation.png)

_Milesight's installation sequence: isolate the fan coil, land the wires, pop the LED screen assembly off the mounting plate, screw the plate to the box and clip the screen back on. Image: Milesight._ ![Milesight WT30x fan coil thermostat product family overview](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-lorawan-wt30x.jpg)

_The WT30x family is documented by one datasheet and one user guide with WT301 and WT302 columns: two-pipe, three-speed fan coil, 95–240 VAC, 88 × 88 × 41.8 mm, IP20. Image: Milesight._ ![Milesight WT30x fan coil thermostat system and fan mode selection](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-lorawan-mode.jpg)

_System mode cycles through HEATING, COOLING and VENTILATION from the MODE key; in ventilation the valve stays closed and only the fan runs. Fan speed cycles AUTO, HIGH, MED and LOW. Image: Milesight._ ![Milesight WT30x fan coil thermostat energy-saving schedule and comfort/economy periods](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-lorawan-energy-saving.jpg)

_The 5+1+1 program holds six periods for weekdays, six for Saturday and six for Sunday. The default weekday pattern is 20 °C at 06:00, 15 °C at 08:00, 11:30 and 13:30, 22 °C at 17:00 and 15 °C at 22:00. Image: Milesight._ ![Milesight WT30x fan coil thermostat connected to a hotel room keycard switch](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-lorawan-keycard.jpg)

_A dry-contact keycard input drives the room card function: with the card removed the panel either drops to an ECO temperature (20 °C heating, 26 °C cooling) or opens the fan and valve relays in standby. Image: Milesight._ ![Milesight WT30x fan coil thermostat deployed in a hotel guest room](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/milesight-fan-coil-thermostat-lorawan.jpg)

_In a hotel room the thermostat is both the guest's local control and the building's LoRaWAN reporting point: room temperature, setpoint, mode, fan state and keycard state are all in the same 55 01 frame. Image: Milesight._ ![Milesight WT30x fan coil thermostat LoRaWAN wireless connectivity diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/fan-coil-thermostat-lorawan.png)

_One gateway per floor is usually enough for a WT30x installation: the panel is fixed Class C on FPort 85 with OTAA or ABP join and an internal antenna. Image: Milesight._ ![Milesight WT30x fan coil thermostat integrated with BACnet via a Milesight gateway](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/fan-coil-thermostat-bacnet.png)

_The guide lists BACnet objects such as thermostat\_status, mode, fan\_speed, temperature and target\_temperature for integration through a Milesight gateway; the product page still marks BACnet as under development. Image: Milesight._ ![Milesight WT30x fan coil thermostat MQTT platform integration diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt30x/fan-coil-thermostat-mqtt.png)

_Uplinks are the same 55 01 frames whether the consumer is an MQTT platform, the Milesight IoT Cloud or a BACnet gateway; the decoder has to be written for this family, not borrowed from the WT10x or WT2x1 thermostats. Image: Milesight._

### Official downloads and reference conflicts

| Official source                    | Link                                                                          |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| WT30x (WT301/WT302) product page   | https://www.milesight.com/iot/product/lorawan-sensor/wt30x                    |
| WT30x datasheet                    | https://resource.milesight.com/milesight/iot/document/wt30x-datasheet-en.pdf  |
| WT30x user guide (WT301 and WT302) | https://resource.milesight.com/milesight/iot/document/wt30x-user-guide-en.pdf |
| Milesight document centre          | https://www.milesight.com/products/docs/en/                                   |
| Milesight SensorDecoders           | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **The valve relay rating disagrees inside Milesight's own material.** The datasheet prints "Valve Relay Amps: Resistance 3 A, Inductive 1 A"; the product page specification table prints 5 A and 3 A for the valve relay on both models. Design to the lower rating and ask the supplier which is current.
2. **"With a 12 cm ultra-thin embedded panel"** appears in the datasheet's feature list next to a dimension table that gives the panel as 88 × 88 × 41.8 mm. 12 cm is the visible width of an 86 mm wall plate with its bezel; 41.8 mm is the depth that has to fit the box. Read the dimension table, not the adjective.
3. **The TX power row of the LoRaWAN settings table prints `SF9`.** That is a value from the spread-factor row, not a transmit power; the datasheet gives 16 dBm at 868 MHz, 19 dBm at 470 MHz and 22 dBm at 915 MHz.
4. **LoRaWAN settings are documented as both fixed and tabled.** Section 5.3 tells the buyer to contact Milesight before purchase because LoRaWAN information cannot be configured, then prints a parameter table of defaults that includes per-variant AppKeys and an ABP DevAddr rule.
5. **The ABP session keys are left blank in the table reviewed.** NwkSKey and AppSKey rows are printed with no default value, unlike the WT10x guides which print the shared string. Confirm the ABP credentials before choosing ABP.
6. **BACnet is documented and undeclared at the same time.** The guide carries a full BACnet control point list; the product page says BACnet integration is under development.
7. **"WT30X" is a family name, not an order code.** The workbook row 123 has no SKU and names the family; the ordered variant (WT301 or WT302) and band have to be confirmed. The same row's €128.40 is a snapshot price.
8. **The product page is served from an alternate host.** The WT30x page is reachable at `www.milesight.com/iot/product/lorawan-sensor/wt30x`, but the captured copy was served from `comtest.milesight.com` with a certificate that no longer validates. Use the main-domain page and re-check any figure quoted from it.
9. **WT303/WT304 are advertised in the site navigation** as a separate "Smart Fan Coil Thermostat" family (a four-pipe model) with no datasheet or guide referenced from the WT30x downloads. They are not covered by this page.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WT301 smart fan coil thermostat](milesight-wt301-smart-fan-coil-thermostat.md) · [WT302 smart fan coil thermostat](milesight-wt302-smart-fan-coil-thermostat.md) · [WT201 smart thermostat](milesight-wt201-smart-thermostat.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
