---
description: >-
  Milesight UC100 LoRaWAN Modbus controller guide: RS485 register mapping,
  32-channel payloads, downlinks, alarms, storage, D2D, commissioning and
  official sources.
keywords:
  - Milesight UC100
  - UC100
  - LoRaWAN Modbus controller
  - RS485 LoRaWAN
  - Modbus RTU gateway
  - UC100 payload
  - UC100 decoder
  - UC100 datasheet
  - UC100 user guide
  - UC100 Modbus registers
  - LoRaWAN Class C controller
  - Milesight D2D
  - remote IO controller
  - Modbus polling
  - Milesight LoRaWAN
  - OpenELAB wiki
---

# Milesight UC100 LoRaWAN Modbus Controller: RS485 Register Mapping, Payload Decoding, Downlinks and C

{% hint style="info" %}
**The Milesight UC100 is an indoor LoRaWAN Class C IoT controller that polls Modbus RTU devices over one RS485 port and returns up to 32 Modbus channels over FPort 85. It can also act as a Modbus-to-LoRaWAN transparent bridge, store 800 records locally, retransmit lost data, raise threshold and change alarms and run IF-THEN rules and Milesight D2D without a network. The decisive checks are the register map (address, type, byte order, signedness), the downlink channel numbering (01–20) versus the uplink ID (00–1f), the revision that added 32 channels and two-register values, and the internal-versus-external antenna variant.**
{% endhint %}

### What the UC100 is — and what it is not

The **Milesight UC100** is a small white desktop or wall-mount controller with one RS485 port, one USB Type-C port and a LoRaWAN radio. It polls Modbus RTU slave devices on the RS485 bus — meters, drives, PLCs, transmitters — and reports their registers to a network server as a compact channel/type/value payload. It can also pass Modbus frames through in both directions so that a server can talk to an RS485 device as if it were local. Around that core it adds a threshold alarm, a change alarm, local storage of up to 800 records, data retrievability, data retransmission, IF-THEN rules, a Milesight D2D controller and agent, and FUOTA.

It is a **protocol gateway and data concentrator**, not a PLC, not a Modbus master replacement for a safety function and not a power meter. It requests registers; it does not know what they mean. The engineering unit, the sign, the decimal point and the alarm threshold live in the Modbus map, and a wrong map produces a confident, plausible, wrong number. Likewise, "32 Modbus channels" is not "32 devices" — the datasheet claims both, but they are separate budgets: 32 configured channels and up to 32 Modbus devices on the bus, with the practical limit set by polling time, baud rate, retries and the reporting interval.

**What it is not.**

* **Not a cellular device.** The UC100 is LoRaWAN only; the 4G option in this controller family is the UC300-L0xx. If the site has no LoRaWAN coverage, plan a UC300 cellular variant or a gateway, not a UC100.
* **Not an outdoor or washdown unit.** IP30, plastic PC+ABS, −20 to 60 °C. It belongs in a dry cabinet or a control room, not on a pole.
* **Not a Class A device.** The datasheet states **Class C fixed**. The receiver is normally open, so downlinks do not have to wait for an uplink — but the device does need continuous power, which is a mains or 24 V cabinet decision.
* **Not a Modbus RTU slave.** On the bus the UC100 is a master (client). It cannot be polled by another master as a slave, and two masters on one RS485 segment will collide unless one is disabled.
* **Not an RS485 surge protector or isolator.** The supply terminal has surge and reverse-polarity protection; the RS485 port is not documented as isolated. In a plant with long bus runs, the site's surge protection is still the site's job.
* **Not a substitute for a PLC's determinism.** "Multiple trigger conditions and actions" and IF-THEN rules are convenience automation, not a safety-rated controller. Do not use them for interlocks that must fail safe.

### Order codes, box contents and the purchasing snapshot

| Item                    | Official or workbook detail                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| Models                  | **UC100** (internal antenna) and **UC100 (EA)** (external SMA antenna)                               |
| Radio                   | LoRaWAN Class C, OTAA/ABP; CN470/IN865/EU868/RU864/US915/AU915/KR920/AS923-1/2/3/4                   |
| Workbook row            | Row 70 in the OpenELAB Milesight comparison workbook captured 18 December 2026                       |
| Workbook SKU            | No IoT-Shop SKU is recorded for this row                                                             |
| Workbook price snapshot | €62.95 incl. VAT; dated snapshot only, not a quotation                                               |
| Packing list            | Controller, antenna, warranty card, quick guide (confirm the exact accessory set for the EA variant) |
| Configuration           | USB Type-C (power, configuration and console) or LoRaWAN downlink                                    |
| Power                   | DC 5–24 V on the 2-pin terminal block, or 5 V / 1 A over USB Type-C, < 0.5 W                         |
| Manufacturer resources  | UC100 product page, UC100 datasheet, UC100 user guide and the UC100 EA user guide (V2.0)             |

The workbook records no distributor SKU for the UC100 row, which usually means the reseller lists the part only on request or under a different code. Confirm the antenna variant (internal or EA), the band and the connector type in the quotation. When you receive a UC100 (EA), check that the SMA connector is the **female 50 Ω centre-pin** type the datasheet describes and that the supplied antenna matches the ordered band.

**Two guides, two feature sets.** Milesight publishes both a `uc100-user-guide-en` and a `uc100-ea-user-guide-en` (V2.0, 19 June 2025). The second is not merely a mechanical drawing: it documents two registers per channel, 64-bit integer and double register types, time zone and daylight-saving configuration, and IF-THEN rules that the first guide does not. Read the revision history before you decide which commands your firmware supports.

### Specifications that drive the design

| Parameter         | Documented value                                                                                                                     | What it means in practice                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Wireless          | LoRaWAN + Milesight D2D                                                                                                              | 15 km line-of-sight claim; indoor cabinets do not behave like line of sight                       |
| Antenna           | Internal, or external SMA female on the EA variant                                                                                   | EA is for a cabinet with a metal door; keep the pigtail and antenna clear of the backplane        |
| Tx power          | 16 dBm @868, 22 dBm @915, 19 dBm @470 MHz                                                                                            | Regional limits still apply                                                                       |
| Sensitivity       | −137 dBm @300 bps                                                                                                                    | Link-budget input, not a promise                                                                  |
| Mode              | OTAA / ABP, **Class C fixed**                                                                                                        | Downlinks can arrive at any time; the device must stay powered                                    |
| Data port         | 1 × RS485, 2-pin 3.5 mm terminal block                                                                                               | One bus only; plan a repeater for a second branch                                                 |
| Terminal resistor | 1 × 120 Ω switch                                                                                                                     | On only at a physical end of the bus                                                              |
| Baud rate         | 1200–115200 bps                                                                                                                      | Must match every slave on the segment                                                             |
| Protocol          | Modbus RTU, Passthrough                                                                                                              | Transparent pass-through is a different mode from Modbus polling                                  |
| USB               | 1 × Type-C: power, configuration, console                                                                                            | 5 V / 1 A; not a permanent field supply                                                           |
| Reset             | 1 × internal reset button                                                                                                            | Not reachable with a fingernail through a closed lid; plan access                                 |
| LED               | 1 × system LED                                                                                                                       | The only local status indicator                                                                   |
| Power             | DC 5–24 V terminal, or 5 V Type-C; < 0.5 W                                                                                           | 24 V cabinet rail is the normal choice                                                            |
| Material          | PC + ABS, white                                                                                                                      | IP30; indoor, dry                                                                                 |
| Weight            | 32 g                                                                                                                                 | Light enough that a stiff RS485 cable can move it — fix the enclosure or strain-relieve the cable |
| Operating range   | −20 to 60 °C, 0–95 % RH non-condensing                                                                                               | Cabinet temperature, not room temperature                                                         |
| Dimensions        | 70 × 45 × 13 mm (connectors excluded)                                                                                                | Check terminal clearance inside a DIN enclosure                                                   |
| Installation      | Desktop, wall screw mounting                                                                                                         | No DIN clip is listed in the datasheet                                                            |
| Advanced          | Threshold alarm, change alarm, data storage (800 entries), retrievability, retransmission, D2D controller, D2D agent, IF-THEN, FUOTA | Each has its own switch; none is on by default                                                    |
| Approvals         | Not listed on the datasheet                                                                                                          | Ask Milesight before a project that requires a marked approval                                    |

**Revision history that changes behaviour.** Version 1.0 (27 May 2022) introduced the device; 1.1 (5 December 2022) followed; **1.2 (24 January 2024)** added data storage, retransmission, 32 Modbus channels and downlink channel configuration; **1.3 (7 January 2025)** added the power converter kit support, change alarm, and the class/TSL/reset report; **2.0 (19 June 2025)** added the EA version, 64-bit integer and double register types, two registers per channel, time zone and DST, and IF-THEN rules. If a feature is missing on your unit, check the firmware revision before you conclude the documentation is wrong.

### The Modbus channel table: 32 channels, registers and data types

The UC100 does not report raw Modbus requests. It reports **configured channels**: you tell it slave ID, register address, register type and quantity, and it publishes those values as numbered channels in your LoRaWAN payload. Three details of that table cause most of the field confusion.

**1. Channel numbering is different in uplinks and downlinks.** In an uplink payload the channel ID field is **00–1f** (0–31). In a downlink configuration command the channel ID is **01–20** (1–32). So channel `01` in `ff ef` is channel `00` in the payload; channel `20` in `ff ef` is channel `1f` in the payload. A rule or a decoder that compares the two without subtracting one will attribute a reading to the wrong sensor.

**2. A channel carries a data type, not a unit.** The `ff ef` configure command encodes the register type, and the uplink repeats it in the data-type byte, one of 42 codes. The list is long because Modbus devices disagree about byte order, and a float can arrive in four different word orders.

| Data type group           | Codes (hex)                                          | Meaning                                                 |
| ------------------------- | ---------------------------------------------------- | ------------------------------------------------------- |
| Bit types                 | `00` Coil, `01` Discrete                             | One-bit values; Boolean, not a number                   |
| Input registers, 16-bit   | `02` AB, `03` BA                                     | Word-swapped variants of one holding word               |
| Input registers, 32-bit   | `04`–`07` (ABCD, BADC, CDAB, DCBA), `08` AB, `09` CD | Two 16-bit registers read as a 32-bit integer           |
| Input float               | `0a`–`0d` (ABCD, BADC, CDAB, DCBA)                   | IEEE-754 float, 4 bytes, four word orders               |
| Holding registers, 16-bit | `0e` AB, `0f` BA                                     | The common case: a single register                      |
| Holding registers, 32-bit | `10`–`13` (ABCD…DCBA), `14` AB, `15` CD              | Two registers, one integer                              |
| Holding float             | `16`–`19` (ABCD…DCBA)                                | The usual temperature or energy value on a Modbus meter |
| Input double              | `1a`–`1d`                                            | 8-byte double, four byte orders                         |
| Input 64-bit integer      | `1e`–`21`                                            | 8-byte integer                                          |
| Holding double            | `22`–`25`                                            | 8-byte double in a holding register pair                |
| Holding 64-bit integer    | `26`–`29`                                            | 8-byte integer                                          |

**3. Quantity and sign are separate.** In the configure command the last byte packs "signed?" in bit 4 and the register count (1–2) in bits 3–0. Two registers exist only in the V2.0 guide and later firmware; a 32-bit value configured as one register will be reported as a truncated half.

The worked configure example in the V2.0 guide is `ffef 010101ffff0a01`: channel `01`, slave ID `01`, address `ffff`, type `0a` (Input\_float\_ABCD), quantity 1. Another example, `ffef 02 06 05 7465737436`, names channel 6 "test6". A delete command is `ff ef 00 <channel>`: only two bytes after the type.

**Signedness is decided twice.** `Quantity & Sign` bit 4 in the configure command sets signedness for integer register types, and the uplink data-type byte also carries a signed flag in bit 7. If the two disagree, decode what the uplink says and reconcile the configuration; do not "fix" a value by applying a negative sign in the dashboard.

### Installing the UC100: RS485 wiring, termination, power and mounting

* **Mounting.** The case is 70 × 45 × 13 mm with wall-screw fixing and desktop use. It has no DIN clip. If the site needs DIN rail, use an adapter and check that the 3.5 mm terminals and the USB-C port stay reachable with the lid on.
* **Power.** Land the DC 5–24 V supply on the 2-pin terminal: the datasheet says the connector is surge-protected and reverse-polarity protected, but a reversed supply is still a fault to investigate, not a habit. Keep the supply in the same 24 V cabinet rail as the devices you poll so that a power failure affects all of them together.
* **Bus cable.** Use twisted pair for A and B, daisy-chain rather than star, and keep stubs short. Note the A and B polarity at the UC100 terminal; many slaves use the opposite labelling.
* **Termination.** The 120 Ω switch belongs on only when the UC100 is at the end of the line. If both ends are already terminated on the slave side, add no third resistor.
* **Antenna.** With the internal-antenna version, position the box out of the metal cabinet's shadow — a controller bolted to the inside of a steel door will be heard only if a gateway is nearby. The EA version exists for that case: fit the SMA pigtail, keep the antenna outside the metal, and never leave the connector open while the radio transmits.
* **Temperature and humidity.** The 0–95 % RH non-condensing rating means a cold cabinet that reaches the dew point at night can condense on the board. Fit a thermostat heater or vent the cabinet if the site cycles through that point.
* **Label the ports.** One RS485 port and one USB-C port, both small. A one-line schematic on the inside of the cabinet door saves a site visit.

### Power-on, LED states and USB Type-C configuration

On power-up the UC100 sends a basic-information packet, which is the fastest way to confirm that the radio, the band and the join keys match your plan. The guide's basic parameters are:

| Field            | Channel/type | Content                                                  |
| ---------------- | ------------ | -------------------------------------------------------- |
| Power-on event   | `ff 0b ff`   | Sent when the device is powered on or rebooted           |
| Protocol version | `ff 01`      | `01` = protocol V1                                       |
| Hardware version | `ff 09`      | Two bytes, e.g. `0102`                                   |
| Software version | `ff 0a`      | Two bytes                                                |
| Device type      | `ff 0f`      | `00` A, `01` B, `02` C, `03` C-to-B                      |
| Serial number    | `ff 16`      | 8 bytes / 16 digits                                      |
| TSL version      | `ff ff`      | The Thing Specification Language version the unit claims |
| Reset event      | `ff fe`      | 1 byte, sent after a reset                               |

The device type byte is the one to check first on a UC100: it should report a Class C type. A unit that reports `01` (Class B) is not a UC100, or its firmware is not the one you read the documentation for.

**ToolBox over USB Type-C.** Connect at 5 V, open Milesight ToolBox, select the device and read it. Change the default password (`123456`) first. Then walk the settings in the documented order: general settings (report interval, data storage, retransmission, D2D key, time zone, DST), RS485 serial settings (baud rate, data bits, stop bits, parity), Modbus settings (execution interval, maximum response time, retry count, pass-through mode and port) and the Modbus channel table. Write, close, re-open and read back.

**Pass-through is a separate mode.** With pass-through disabled the UC100 pollers Modbus channels on its own schedule. With **active** or **two-way** pass-through enabled, the server can send Modbus frames through the device to a slave on the bus. Leave pass-through off unless you are using it; a controller that is simultaneously polling channels and forwarding arbitrary frames will produce overlapping requests, and the slave may answer only one of them.

### LoRaWAN identity, AppKey and payload framing

The UC100 is LoRaWAN 1.0.2/1.0.3, OTAA or ABP, **Class C**, on FPort **85** by default. The JoinEUI is `24E124C0002A0001`. AppKey is the DevEUI repeated twice on units made since Q4 2025 and the legacy `5572404C696E6B4C6F52613230313823` before that; ABP defaults use the legacy string for both session keys and the 5th–12th serial digits as DevAddr. Replace them before production.

Payloads follow the Milesight channel/type/value grammar on FPort 85:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)`

On the UC100 family the _channel_ is `f9` for a Modbus channel record, `ff` for a setting or status, and `21` for stored history. The _type_ is the data-type code. Three frame shapes carry a Modbus value:

| Frame                 | Layout                                                                                  | Example                 |
| --------------------- | --------------------------------------------------------------------------------------- | ----------------------- |
| Periodic channel data | `f9 73` + `(bit7 signed, bits6-5 register index, bits4-0 data type)` + 2–10 value bytes | `f9 73 45 0040 21c5`    |
| Alarm                 | `f9 73` + `(bits7-6 alarm type, bits5-0 channel ID)` + data-type byte + value           | `f9 73 4f 85 0040 21c5` |
| Change value          | `f9 74` + `(bits7-6 register index, bits5-0 channel ID)` + 8-byte double                | `f9 74 43 …`            |

Alarm types in bits 7–6 are **`01` threshold alarm, `10` threshold alarm release, `11` change alarm**. Note that the same type byte `73` therefore means "channel data" in a periodic frame and "alarm with a channel" in an alarm frame; a decoder has to read the top bits before it decides.

**Collection failures.** The guide's failure report is `ff 15 00`: a Modbus poll that timed out or returned a Modbus exception is reported as an exception rather than as a value. Publish null with a reason and keep the raw bytes. A decoder that turns the missing channel into zero will hide a dead meter indefinitely.

### Worked payload decodes

**1. Channel 16 reaches a threshold — `f9 73 4f 85 0040 21c5`.**

* `f9 73` — a Modbus channel alarm.
* `4f` = `0100 1111`: alarm type `01` = threshold alarm, channel `001111` = **15 zero-based, i.e. channel 16**.
* `85` = `1000 0101`: signed, first register, data type `00101` = **Hold\_float**.
* `0040 21c5` → little-endian `c5 21 40 00` → IEEE-754 float **−2580.0**.

**2. Channel 32 threshold alarm released — `f9 73 9f 8f 66666666c687c3c0`.**

* `9f` = `1001 1111`: alarm type `10` = threshold alarm release, channel `011111` = **31 zero-based, i.e. channel 32**.
* `8f` = `1000 1111`: signed, first register, data type `01111` = **Input\_double**.
* Eight value bytes `66666666c687c3c0` → little-endian `c0 c3 87 c6 66 66 66 66` → double **−9999.55**.

**3. Channel 1 change alarm — `f9 74 43 00000000008040c0`.**

* `f9 74` — a change-value record. `43` = `01 000011`: register index `01` = second register, channel `000011` = channel 4 zero-based. The guide's own text labels this example "channel 1" and decodes the change value as 10 from bytes `…24 40`. The printed bytes `00000000008040c0` are, read as a little-endian double, **−33.0**. Treat this example as internally inconsistent, trust the real frame on your unit, and log both readings; the rule is that the eight value bytes are an IEEE-754 double and must be decoded with a double parser, not with the float parser used for `f9 73`.

**4. History record — `21ce 0d755b63 01 8085 1400000000000000 ddff000000000000`.**

* `21 ce` — stored Modbus channel data, 23 bytes.
* Timestamp `0d 75 5b 63` → little-endian `63 5b 75 0d` = **1666938125** s.
* Channel `01` → channel 2 zero-based.
* `80 85` → little-endian `0x8580` = `1000 0101 1000 0000`: bit 15 = 1 (signed), bits 14–9 = `000010` = data type `02` (Input16\_AB), bit 8 = 1 (fetch success), bits 7–6 = `10` (two registers), bits 5–4 = `00` (normal data).
* Value 1 `14 00 …` = **20**; value 2 `dd ff …` = **−35**.

**5. History custom message — `21cd 97e46568 74657374`.**

Timestamp `97 e4 65 68` → `68 65 e4 97` = **1751508119** s; the remaining bytes `74 65 73 74` are ASCII **"test"**. A decoder must not attempt a numeric parse on `21 cd`.

### Modbus channel and RS485 downlink commands

Every downlink is on FPort 85. The guide warns that commands whose total length exceeds 53 bytes must be sent separately, or the RX2 data rate raised so that a longer downlink fits. Queued back-to-back, a long rule then a channel add is the classic way to lose the second command.

| Command              | Function                        | Detail                                                                                                           |
| -------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ff 03` + UINT16 s   | Report interval                 | e.g. `ff03b004` = 1200 s = 20 minutes; ToolBox range 1–1080 minutes, default 20                                  |
| `ff 10 ff`           | Reboot                          | Safest first downlink; watch for a new `ff 0b ff` power-on packet                                                |
| `ff 68` + `00`/`01`  | Data storage                    | 800 records; still stores while the network is de-activated                                                      |
| `ff 69` + `00`/`01`  | Data retransmission             | Only effective when storage is enabled                                                                           |
| `f9 0d` + UINT16 s   | Retransmission interval         | 30–1200 s, default 600                                                                                           |
| `ff bd` + INT16/60   | UTC time zone                   | e.g. `ffbd10ff` → `ff 10` = −240 → UTC−4                                                                         |
| `ff 4a 00`           | Sync time with the LNS          | Uses DeviceTimeReq                                                                                               |
| `f9 72` + 9 bytes    | Daylight saving time            | `f972bc03573c000a573c00` = on, bias 60 min, last Sunday of March to last Sunday of October at 01:00              |
| `ff 28 ff`           | Enquire periodic report         | Reply is the next periodic frame                                                                                 |
| `ff 04 ff`           | Rejoin the network              | Forces a new join                                                                                                |
| `f9 78` + 7 bytes    | RS485 serial settings           | `f97880250000080100` = 9600 bps, 8 data bits, 1 stop, no parity                                                  |
| `f9 79` + 7 bytes    | Modbus settings                 | `f979320060ea031005` = 50 ms poll interval, 60 000 ms response timeout, 3 retries, active pass-through on port 5 |
| `f9 7a` + `00`/`01`  | Enquire RS485 settings          | `f97a00` serial, `f97a01` Modbus; reply `f8 7a 00 00 …`                                                          |
| `ff ef` + 7 bytes    | Add/configure a Modbus channel  | `01 + channel + slave + address(2) + type + quantity/sign`                                                       |
| `ff ef` + 2 bytes    | Delete a Modbus channel         | `00 + channel`                                                                                                   |
| `ff ef` + 4–19 bytes | Name a Modbus channel           | `02 + channel + length + ASCII name`                                                                             |
| `f9 76` + 3 bytes    | Rule status                     | Byte 1–2 selects a rule per bit; byte 3: `01` enable, `02` disable, `03` delete                                  |
| `f9 77` + rule ID    | Enquire a rule                  | 1–16                                                                                                             |
| `f9 7d` + payload    | Rule condition                  | Time, channel threshold, change, RS485 command or D2D                                                            |
| `fd 6b` + 4 bytes    | Enquire history at a time point | Unix timestamp, seconds                                                                                          |
| `fd 6c` + 8 bytes    | Enquire history in a range      | Start and end timestamp                                                                                          |
| `fd 6d ff`           | Stop a history query            |                                                                                                                  |
| `f9 0e` + UINT16 s   | Retrievability interval         | 30–1200 s, default 60                                                                                            |

**Reading the reply.** `f9 7a` replies with `f8 7a <what> <result> <settings>`; `f9 7d` replies `f8 7d` with an error code where `00` is success and the remaining codes distinguish "channel not exist", "device not exist", "parameter error" and similar failures. `fd 6b/6c` first replies `fc 6b/6c xx` where `00` is success, `01` is invalid time and `02` is no data — then the records themselves arrive as `21 ce` frames at the retrievability interval. A range query returns at most **300 records**, so a long outage needs several windows.

**Interval arithmetic is in seconds on the wire and minutes in ToolBox.** The ToolBox field says 1–1080 minutes with a default of 20; the `ff 03` command carries seconds. `ff03b004` is 1200 s — 20 minutes. A helpdesk that reads "1200" out of the command and types 1200 minutes into the dashboard will report that the controller has stopped.

### Alarms, IF-THEN rules, D2D and history retrieval

**Threshold alarm.** `f9 7d` with a channel condition configures a threshold per channel: threshold mode (below, above, within), continue mode (less than / more than), continue time and lock time in milliseconds, and a minimum and maximum threshold as float32. A threshold alarm is reported as `f9 73` with alarm type `01`; the release is `10`. The difference between "continue time" and "lock time" is the difference between "how long must the value stay out of range before alarming" and "how long after an alarm before it can alarm again". Both default to nothing until you set them.

**Change alarm.** The change-alarm condition (byte 4 = `06` without a timer, `07` with a timer interval) fires when the value changes; the alarm frame is a `f9 73` with alarm type `11`, optionally accompanied by the `f9 74` change-value record. A change alarm on a noisy register will fire constantly — use the timer interval.

**IF-THEN rules.** Rules 1–16 can trigger on a time schedule (weekly or monthly), a channel threshold, a change, the arrival of an RS485 command, or a D2D message, and can act on channels or D2D devices. Each rule is enabled per bit by `f9 76`, can be inspected with `f9 77`, and is written with `f9 7d`. Check one rule end to end before writing sixteen: the reply code `f8 7d` tells you whether the device accepted the rule.

**D2D.** The UC100 is both a **D2D controller** and a **D2D agent**. The default D2D key is `5572404C696E6B4C6F52613230313823`; set a unique one shared with the peer devices, and remember that D2D works without a gateway but also generates no network-server record unless the corresponding uplink is enabled.

**History retrieval.** Before a query, sync the clock (`ff 4a 00` with an LNS that supports it, or the ToolBox "sync time with network server" path) and enable data storage (`ff 68 01`). `fd 6c <start> <end>` asks for a range; the device answers `fc 6c 00` and then sends `21 ce` records at the retrievability interval (`f9 0e`, default 60 s). A time-point query (`fd 6b`) returns the record closest to that time inside one reporting interval. Stop a long stream with `fd 6d ff`.

### Reporting schedule, storage and site-planning limits

The report interval is where the whole budget lands: it sets how often the UC100 sends the whole channel table, and it interacts with the Modbus poll interval, the number of channels and the retry count. If the execution interval is 50 ms and there are 32 channels, a full scan can take a second or two even when every slave answers; any slave that times out adds the maximum response time and the retry count. Do the arithmetic before you promise a 1-minute cadence:

`scan time ≈ Σ over channels (poll interval + response time × (1 + retries))`

Then confirm the interval you configure is longer than a full scan, and always longer than the worst case with one dead slave. Scale the number of channels rather than the retries: a slave with 3 retries and a 60 s response timeout can stall a TSL for three minutes on its own.

**Storage and retransmission.** With storage enabled the UC100 keeps up to **800 records** locally, and the guide notes that it **still stores data when the network status is de-activated**. Retransmission works only when storage is enabled; when the device detects the outage through Rejoin Mode it records the lost point and re-sends after reconnection, at the retransmission interval (default 600 s). The guide says a reboot in the middle of retransmission causes the whole batch to be sent again, and that a second outage during retransmission retransmits only the latest disconnected data. Retransmitted frames carry timestamps and look different from periodic frames — they are `21 ce` records, not `f9 73` records.

**Rejoin Mode.** The rejoin threshold is **35 minutes**: when the reporting interval is 35 minutes or less the device sends LinkCheckReq MAC packets every interval (or every double interval) to validate the link; with no answer it re-joins. An interval of 36 minutes or more leaves you with no periodic link check. Keep the interval at or below the threshold if you want automatic rejoin behaviour, and test a real gateway outage rather than assuming it.

**The 800-record ceiling is a clock.** At one record a minute the storage is about 13 hours; at 20 minutes it is 11 days. Record the interval on the asset record and derive the retention explicitly, because "it stores data" does not mean "it survives a week".

### Site acceptance checks

1. **Identity:** model, band, DevEUI, serial number, hardware and firmware revision, antenna variant (internal or EA) and installed guide revision recorded.
2. **Power:** supply voltage measured at the terminal block, polarity confirmed, and voltage reported stable; USB-C only where a permanent 5 V source is intended.
3. **RS485:** A and B polarity correct, termination only at the ends, cable type and length recorded, shield earthed at one end.
4. **Serial settings:** baud rate, data bits, stop bits and parity match the slaves and are recorded; a bench capture of one request/response pair exists.
5. **Channel table:** every configured channel has a documented slave ID, address, data type, quantity, signedness, unit and expected range.
6. **Radio:** join accepted, FPort 85, RSSI/SNR and packet loss within the site's planning target; the EA antenna is outside the metal door.
7. **Payload:** basic-information packet matches the label; one periodic frame decodes to the same values the slaves show; alarms and history are routed to separate streams.
8. **Downlink and recovery:** `ff 10 ff` reboots and returns; one setting is changed and read back; a storage/retransmission outage is tested end to end.
9. **Interval arithmetic:** configured report interval is larger than a worst-case full Modbus scan, and the seconds-versus-minutes difference is recorded.
10. **Handover:** settings export, channel table, wiring photos, terminal list, decoder version and acceptance date filed.

### Troubleshooting

| Symptom                                  | Likely cause                                                                                          | Check                                                                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| No join request at the gateway           | No supply, wrong band, antenna disconnected (EA), wrong JoinEUI/AppKey                                | Measure supply at the terminal; check the label band; check the SMA connector and the key rule                    |
| Join request seen, no accept             | Wrong AppKey revision, replay counters, channel mask, server profile                                  | Try the other key rule; compare the server log with the gateway log                                               |
| Device joins but no Modbus values        | Channel table empty, pass-through enabled instead of polling, wrong slave ID or address               | Read the channel table in ToolBox; confirm the poll mode; check the slave's own display                           |
| All channels read as failures `ff 15 00` | A/B swapped, no termination or too much termination, baud mismatch, dead slave, wrong parity          | Listen with a USB-RS485 analyser; move the 120 Ω switch; compare settings with the slave                          |
| Some channels fail intermittently        | Scan time longer than the report interval, retry count too low, response timeout too short            | Extend the interval, raise the timeout well above the slave's real response time, reduce the channel count        |
| Values are offset or wrong by a factor   | Wrong data type (AB versus BA, float versus 32-bit integer), missing sign, unit not in the map        | Decode with the exact type code in the payload byte; compare with the slave's register table                      |
| Value attributed to the wrong sensor     | Downlink channel 01–20 used as if it were the uplink ID 00–1f                                         | Subtract one; relabel the map from the payload ID                                                                 |
| Alarm fires constantly                   | Change alarm without a timer interval, threshold continue time zero, noisy register                   | Set the change timer; lengthen the continue time; filter at the source                                            |
| Downlink accepted but nothing changes    | Command longer than 53 bytes sent with others, wrong FPort, wrong rule ID, `f8 7d` error code ignored | Send one command; check FPort 85; read the reply code; read the setting back                                      |
| History query returns `fc 6c 02`         | No data in that range, storage disabled, or clock not synced                                          | Enable `ff 68`, sync time, confirm the range is inside the retention window                                       |
| Records repeat after a reboot            | Retransmission restarted after an interrupted batch (documented behaviour)                            | Let it finish; do not reboot during retransmission; expect duplicates by timestamp and de-duplicate on the server |
| Device drops off after a while           | Retries exhausted by a dead slave blocking the scan; supply brown-out; gateway coverage               | Count channels and timeouts; check the 24 V rail; check RSSI and gateway logs                                     |

### Frequently asked questions

**How many Modbus devices can a UC100 read?** The datasheet says up to 32 Modbus devices and 32 registers/channels. In practice the polling time sets the limit: each channel costs a poll interval plus a response time per attempt, so 32 channels with a slow slave may not fit a short report interval.

**Is the UC100 Class A or Class C?** Class C fixed. The receiver is open between uplinks, so downlinks are delivered promptly; the price is continuous power.

**What is the difference between channel 01 and channel 00?** Downlink configuration (`ff ef`) numbers channels 01–20; uplink payloads number them 00–1f. Subtract one when comparing.

**Which guide do I follow?** The `uc100-ea-user-guide-en` V2.0 (19 June 2025) is the current document for both antenna versions and contains the two-register, 64-bit, double, time zone, DST and IF-THEN features. The older `uc100-user-guide-en` does not.

**Does the UC100 store data without a network?** Yes: the guide says the device still stores data even when the network status is de-activated, up to 800 entries, provided data storage is enabled and the time is synced.

**How long does 800 records last?** 800 × the report interval. At 20 minutes that is about 11 days; at one minute, about 13 hours. Add the retransmission queue on top.

**Do I need a gateway?** For LoRaWAN, yes. For D2D, no — the UC100 can command a nearby Milesight D2D device directly, but that exchange is invisible to the network server.

**Can the UC100 power my 4–20 mA sensor?** No. Its supply outputs are the 5–24 V terminal block and the 5 V USB port; it does not document a loop supply for transmitters. Power the loop separately.

**Does it work with a Modbus TCP device?** No. The port is RS485 Modbus RTU. Use a Modbus RTU-to-TCP converter only if you understand who is master and where the timeouts land.

**Why do my floats read as nonsense?** Because the word order is wrong. A holding float can be ABCD, BADC, CDAB or DCBA (`16`–`19`); set the one your meter uses in the channel's data type and check the decoded value against the meter.

**Is there a 4G version?** Not of the UC100. The cellular controller in this family is the UC300-L0xx.

**Can I use the UC100 for a safety interlock?** No. Threshold alarms, IF-THEN rules and relays are convenience automation; safety functions need safety-rated hardware and a documented risk assessment.

![Milesight UC100 controller with internal or external antenna option](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/uc100-internal-external-antenna-small.png)

_The UC100 is a compact indoor LoRaWAN controller with one RS485 port; the EA variant brings the radio out to an external SMA antenna. Image: Milesight._ ![UC100 RS485 interface in an automation panel](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/5-rs485-1.png)

_The RS485 port is intended for Modbus RTU meters, drives and transmitters; A/B polarity, termination and the register map matter more than the radio setting. Image: Milesight._ ![UC100 RS485 connection in a building-control cabinet](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/5-rs485-2.png)

_A building-control example: the controller sits beside the equipment it polls and carries the values to a LoRaWAN gateway. Image: Milesight._ ![UC100 polling RS485 devices in an electrical cabinet](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/5-rs485-3.png)

_An electrical cabinet with multiple RS485 slaves: daisy-chain the bus, terminate at the physical ends and budget the worst-case poll time. Image: Milesight._ ![UC100 local data storage and retrievability](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/uc100-iot-controller-data-integrity-guaranteed-1.png)

_The UC100 can store up to 800 records locally and retrieve them after a network outage; storage and retransmission are separate settings. Image: Milesight._ ![UC100 automatic operation in an office environment](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/8-automatic-operation.png)

_An indoor automatic-operation example: local rules and alarms can run without a network, while the uplink path remains a separate design decision. Image: Milesight._ ![UC100 as a Milesight D2D controller](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/9-milesight-d2d-controller.png)

_In the D2D controller role the UC100 sends a local command to a nearby Milesight D2D device without a gateway; the network server does not see that exchange. Image: Milesight._ ![UC100 wall-mounting line drawing](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc100/uc100-wall-mounting.png)

_Wall-mounting detail for the UC100 enclosure. Leave access to the RS485 terminal, USB Type-C port and antenna connector. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                             |
| --------------------------- | -------------------------------------------------------------------------------- |
| UC100 product page          | https://www.milesight.com/iot/product/iot-controller/uc100                       |
| UC100 datasheet             | https://resource.milesight.com/milesight/iot/document/uc100-datasheet-en.pdf     |
| UC100 user guide            | https://resource.milesight.com/milesight/iot/document/uc100-user-guide-en.pdf    |
| UC100 EA user guide (V2.0)  | https://resource.milesight.com/milesight/iot/document/uc100-ea-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                  |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                         |
| Milesight support portal    | https://support.milesight-iot.com                                                |

**Documented conflicts and gaps.**

1. **History channel number.** The V2.0 guide's uplink table prints history as `21 ce` (23 bytes) and the custom message as `21 cd`, while its own downlink/reply table prints `20 ce` and `20 cd` for the same records. The worked examples use `21 ce`/`21 cd`. Read the actual frame type and accept either.
2. **Change-alarm example.** `f9 74 43 00000000008040c0` is labelled "channel 1" and decoded as a change value of 10 from different bytes; the printed bytes decode to −33.0 as a little-endian double, and `43` encodes register 2 / channel 4. Treat the example as illustrative only.
3. **Retrievability interval command changed.** The older guide used `ff 6a` with a 3-byte payload for the retrievability interval; the V2.0 guide uses `f9 0e` with a UINT16 in seconds. Confirm the firmware.
4. **Report interval units.** ToolBox shows minutes (1–1080, default 20) while the `ff 03` downlink carries seconds. Both are correct; a dashboard that copies the raw number is not.
5. **Channel count history.** 32 channels and downlink channel configuration arrive in guide revision 1.2 (January 2024); earlier units were documented with fewer. Check the firmware before a 32-channel design.
6. **Approvals.** The datasheet does not list CE/FCC or other approvals for the UC100. Ask Milesight before a project that needs a marked certificate.
7. **Packing list.** The datasheet does not print a packing list; confirm the antenna and accessories for the exact SKU in the quotation.

### LoRaWAN identity, keys and network-server profile

**The UC100 is a fixed LoRaWAN Class C controller.** The receiver is open whenever the radio is not transmitting, so a downlink does not have to wait for an uplink; the price is continuous mains or 24 V cabinet power. It is not a Class A or battery device.

| Setting                | Documented value                                                              | What to verify                                                                                                                                             |
| ---------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN version        | 1.0.2 and 1.0.3                                                               | Match the installed firmware and the network-server profile; do not mix regional assumptions inside one gateway                                            |
| Activation             | OTAA preferred; ABP supported                                                 | OTAA gives a unique key and replay protection. ABP is a controlled migration tool, not the recommended new-site default                                    |
| JoinEUI / AppEUI       | `24E124C0002A0001`                                                            | Shared by the family; it is not the DevEUI                                                                                                                 |
| Application port       | `85` by default                                                               | Uplinks and downlinks share the port. Record any deliberate change and make the decoder follow it                                                          |
| AppKey rule            | DevEUI + DevEUI on units produced since Q4 2025                               | Example: `24e1241234567890` twice. Earlier units used `5572404C696E6B4C6F52613230313823`; confirm the exact hardware revision before you blame the gateway |
| ABP defaults           | NwkSKey and AppSKey use the legacy AppKey string                              | The default DevAddr is the 5th–12th digits of the serial number. Replace the default session keys before production use                                    |
| Regional variants      | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4, as ordered | The radio band is a factory variant, not a software afterthought. Check the product label and the gateway channel plan                                     |
| Maximum transmit power | 16 dBm @868 MHz, 20 dBm @915 MHz, 19 dBm @470 MHz                             | Regional duty-cycle and dwell-time limits still apply; an antenna or placement fault is not repaired by raising power                                      |
| Receiver sensitivity   | −137 dBm at 300 bps                                                           | Use it as a link-budget input, then confirm RSSI/SNR and frame error rate on site                                                                          |
| Antenna                | Internal, or 1 × 50 Ω SMA female on the EA version                            | Mechanical clearance matters more than the datasheet gain; a cable through a metal gland box needs a planned path                                          |

**Channel selection matters.** On CN470, US915 and AU915 a Milesight gateway normally uses the eight-channel block indexed **8–15**. Enable the gateway's actual channel plan on the network server instead of publishing random channels. If the gateway log shows a join request but the server does not answer, inspect JoinEUI, AppKey, band, channel mask and replay counters. If there is no join request at the gateway, start with power, antenna connection, antenna orientation and coverage.

**Store identity before joining.** Photograph the label and transcribe DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band into the asset record. A batch spreadsheet is useful, but the secret-bearing columns must be restricted and the join keys must not be shared in chat or committed to source control. Change the default ToolBox password from `123456` to a unique value and record that change in the site's secret store.

**Rejoin mode.** With a reporting interval of 35 minutes or less, the device sends the configured number of LinkCheckReq MAC packets at each reporting interval or every other interval; above 35 minutes it sends them at each interval and re-joins when none is answered. Only OTAA supports rejoin mode, and the number actually sent is the configured number **+1**. This is a battery and airtime cost, not a free link-health check.

### RS485 wiring, termination and power

UC100 is a **wired-field-bus controller with a radio backhaul**, not an RS485 surge protector or an intrinsically safe barrier. Treat the RS485 pair as part of the building's electrical installation: use twisted-pair cable of the right characteristic impedance, keep the A/B polarity consistent at every device, and land the drain wire at one point only. The 2-pin 3.5 mm terminal block is small; a stray strand bridging A and B will make the whole bus unreliable, and a loose terminal will produce intermittent "no response" events that look exactly like a radio problem.

* **Topology.** RS485 is a party-line bus, not a star. Daisy-chain from device to device with short stubs. If the site has several branches, use a repeater or split the bus into separately addressed ports rather than pulling six cables back to one terminal.
* **Termination.** The 120 Ω switch on the controller should be **on** only when it sits at a physical end of the bus. If the bus already has a terminator at both ends, adding this controller as a third termination loads the line and reduces the signal swing.
* **Biasing and grounding.** If no device on the bus provides fail-safe bias, add a bias network at one end and check the idle differential voltage. Ground the shield at one end to avoid a circulating current. Do not connect RS485 A/B to a power pair by mistake; the 5–24 V supply terminal is adjacent on the same connector family.
* **Baud rate and framing.** The port covers **1200–115200 bps**. Every device on one bus must agree on baud rate, data bits, parity and stop bits. A single 9600-8-N-1 meter mixed with 19200 devices will give timeouts that look random.
* **Power.** Feed the unit from the **DC 5–24 V terminal block** (surge and reverse-polarity protected) or from **5 V / 1 A over USB Type-C**. The whole device draws under **0.5 W**. 24 V is the convenient choice where a cabinet already has a 24 V rail; 5 V Type-C is convenient on the bench but is not a permanent field supply unless the cabinet is protected.
* **Distance and cable hygiene.** Run the bus away from motor drives and 230 V switching conductors wherever practical, use a cross-section that keeps the loop resistance low, and check that the shield is not used as the return path. Screen cable is not a substitute for a properly routed earth reference.

If the RS485 network is the plant's existing Modbus segment that also serves a PLC or a SCADA poller, adding a controller that polls the same slaves doubles the request rate. Confirm that the slave devices can serve two masters at that rate, or place the controller on its own bus, before installation.

### Commissioning a Modbus-to-LoRaWAN controller without guesswork

1. **Plan the register map before powering anything.** Write down the slave address, function code, register address, data type, byte order and engineering unit for every value that must be reported. Decide which of the **32 Modbus channels** needs one register and which needs two, and note the channel IDs you assign.
2. **Record identity.** Photograph the label; record DevEUI, serial number, model, band, hardware and firmware revision and the ToolBox password policy. Note whether the unit is the internal-antenna or external-antenna (EA) variant.
3. **Wire and bench-test the bus.** With a short known-good cable, connect one slave; confirm the bus voltage with a meter and then read it over the USB Type-C console. Use a termination that matches the bench arrangement. Do not energise a plant bus to test a controller.
4. **Configure on the bench in ToolBox.** Open the Modbus channel table, add each channel with its slave address, register, function and data type, then confirm the same mapping is written into the LoRaWAN uplink preview. Set the reporting interval and (if needed) the alarm settings in the same session.
5. **Join through a known-good gateway.** Confirm FPort 85, FCnt, RSSI/SNR and the first basic-information packet: the two-byte protocol version, hardware version, software version, device type and eight-byte serial number must match the label.
6. **Prove the channel table end to end.** Change a slave value deliberately (a setpoint register or a test bench register is safer than process data), confirm the next periodic uplink carries it with the expected channel/type, and confirm the decoder's scaling against the slave's own display.
7. **Test one downlink and one rejoin path.** Send `ff 10 ff` and watch for the new uplink. Then change a harmless setting over downlink, read it back, and later test a rejoin by power-cycling or waiting for the rejoin threshold.
8. **Leave with evidence.** Export the channel table and the settings template, photograph the terminal connections, log the RS485 parameters, and record the Modbus slave addresses so the next engineer does not re-poll the wrong device.

### Decoder checklist specific to Modbus register records

A Modbus-to-LoRaWAN decoder is a register-map translator, and the failure modes are mapping errors rather than arithmetic ones.

* **Key by channel ID and register index.** In the periodic record `f9 73` and the alarm record `f9 73` the same type byte is used differently; the alarm form carries an alarm type in the upper bits and a channel in the lower bits. Walk the frame bit by bit instead of using a fixed offset from the end.
* **Remember which register the byte describes.** Bits 6–5 of the data-type byte say whether the value belongs to the first or the second register of a two-register channel. A Hold\_float spread over two registers is reported as two values with a register index, not as one 4-byte word.
* **Respect the signed flag.** Bit 7 is a signed marker. Reading a temperature or a negative power as unsigned gives a value near 65 000 instead of −25; keep the raw bytes and publish the sign.
* **Do not confuse the downlink and uplink channel numbering.** Downlink channel addresses run **01–20** while the uplink channel IDs reported in the payload are **00–1f**. Subtract one when you compare a configured channel with a received one; a decoder that does not will blame the wrong sensor.
* **Treat `ff 15 00` as an exception, not a zero.** A Modbus poll can fail with a timeout or an exception. Publish null with a reason, keep the timestamp and raise an operational alert; a silent zero looks like a real measurement.
* **Alias the names in one place.** Register-level names live in the slave's map, not in the LoRaWAN decoder. Keep a firmware-independent "channel → (slave, register, unit)" table and generate the friendly names from it; a spreadsheet that spans the floor will not survive a firmware change.
* **Keep the double-precision alarm values intact.** Change alarms (`f9 74`) and the 8-byte float channels use IEEE-754 doubles. Decode them with a real double parser and never round to one decimal place before storage.
* **Timestamp the history records.** `21 ce` carries a 4-byte Unix timestamp and two 8-byte values with a control word that includes the register count and the data type. Reuse the same control-word bit parser as the live record, or the history will be decoded with the wrong layout.
* **Handle both history channel types.** `21 cd` is a custom ASCII message, not a Modbus channel. A decoder must route it by type or it will try to parse text as a float.
* **Read back the TSL version.** The device-type and TSL bytes (`ff 0f`, `ff ff`) tell you which table the unit is claiming to speak. Store them with the device record and compare with the decoder version you deployed.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [UC300](milesight-uc300-iot-controller-4g-lorawan.md) · [UC501/UC502](milesight-uc501-uc502-multi-interface-controller.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
