---
description: >-
  Milesight UC300 controller guide: LoRaWAN Class C and 4G variants, relays,
  PT100, analog I/O, RS485 Modbus, payloads, alarms, commissioning and official
  sources.
keywords:
  - Milesight UC300
  - UC300
  - IoT controller
  - 4G IoT controller
  - LoRaWAN IoT controller
  - UC300 payload
  - UC300 decoder
  - UC300 datasheet
  - UC300 user guide
  - PT100 controller
  - 4-20 mA controller
  - relay output controller
  - RS485 Modbus
  - Milesight D2D
  - Milesight LoRaWAN
  - OpenELAB wiki
---

# Milesight UC300 LoRaWAN and 4G IoT Controller: Relay Outputs, PT100 and Analog Inputs, RS485 Modbus,

{% hint style="info" %}
**The Milesight UC300 is an indoor, metal-cased IoT controller with 4 × opto-isolated digital inputs, 2 × SPDT relay outputs, 2 × PT100 RTD inputs, 2 × 4–20 mA and 2 × 0–10 V analog inputs, 1 × RS232 and 1 × RS485 (Modbus RTU) port, and a choice of LoRaWAN Class C radio or 4G LTE Cat 1 modem. The two radios are not feature-equivalent: the LoRaWAN model adds local data storage, retrievability, retransmission, a Milesight D2D controller and a D2D agent, while the cellular model documents only threshold alarm and IF-THEN command. On the LoRaWAN model only one downlink command can be sent per downlink, and the 32-channel Modbus uplink numbers channels 00–1f.**
{% endhint %}

### What the UC300 is — and what it is not

The **Milesight UC300** is a DIN-rail, wall or desktop controller for remote data acquisition and control in a cabinet. It reads wired plant signals — dry contacts, pulses, relay states, PT100 probes, 4–20 mA transmitters, 0–10 V sensors and RS485 Modbus RTU slaves — and publishes them over a LoRaWAN link or a cellular link. It also carries two relay outputs that a network server, an IF-THEN rule or a D2D command can switch. Around that core the LoRaWAN model adds a threshold alarm, local storage of historical records, retrievability, retransmission, IF-THEN rules and the Milesight D2D controller/agent pair.

It is a **controller and data concentrator**, not a PLC, not a safety device and not an energy meter. It reads registers and contact states; it does not know what they mean. A register value becomes a temperature only when the Modbus map, the data type and the scaling in the decoder are correct. "32 Modbus registers" and "32 Modbus devices" are both printed on the datasheet and are separate budgets: 32 configured registers, up to 32 slaves on the bus, with the practical ceiling set by baud rate, response timeouts, retries and the reporting interval.

**What it is not.**

* **Not a dual-radio device.** A UC300 is either a LoRaWAN model (`UC300-470M`, `UC300-868M`, `UC300-915M`) or a cellular model (`UC300-L0xx`). The radio is a factory variant; there is no LoRaWAN-to-4G failover inside one box.
* **Not an outdoor or washdown unit.** The datasheet calls the enclosure IP30 metal. It belongs in a cabinet or a control room, not on a pole or in a wash-down area.
* **Not a LoRaWAN Class A device.** The LoRaWAN model is **Class C**. The transmitter can only be told about a change at the next receive window.
* **Not a safety-rated controller.** Threshold alarms, IF-THEN rules and relays are convenience automation. Interlocks that must fail safe need safety-rated hardware and a documented risk assessment.
* **Not a Modbus RTU slave.** On RS485 the UC300 is the master (client); a second master on the same segment will collide unless one is disabled.
* **Not an isolator for the field wiring.** The power terminal is surge- and reverse-polarity-protected; the analog, RTD and serial terminals are not documented as galvanically isolated. The site's surge and earthing design is still the site's job.

### Order codes, box contents and the purchasing snapshot

| Item                   | Official or workbook detail                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| LoRaWAN models         | **UC300-470M / UC300-868M / UC300-915M** (band is in the model code)                                       |
| Cellular models        | **UC300-L0xx** (4G LTE Cat 1 / WCDMA / GSM, region-dependent)                                              |
| Workbook row 71        | "UC300 IoT Controller with 4G Cellular", SKU `MIL-UC300-L05EU`, €224.79 incl. VAT (snapshot)               |
| Workbook row 72        | "UC300 LoRaWAN IoT Controller", SKU `MIL-UC300-868M`, €149.82 incl. VAT (snapshot)                         |
| Antenna                | 1 × 50 Ω SMA female connector, centre pin; antenna type differs by band                                    |
| Power                  | 5–24 VDC on the 3.5 mm 2-pin terminal block (surge and reverse-polarity protected), or 5 V over USB Type-C |
| Configuration          | USB Type-C, or LoRaWAN downlink on the LoRaWAN model                                                       |
| Enclosure              | Black metal, 93 × 70 × 22 mm; 142.3 g (LoRaWAN) / 186 g (cellular); desktop, wall or DIN-rail mounting     |
| Manufacturer resources | UC300 datasheet, UC300 LoRaWAN user guide, UC300 LoRaWAN communication protocol, UC300 cellular user guide |

Prices are a dated purchasing snapshot from the OpenELAB Milesight retailer comparison workbook of **18 December 2026**; they are not a quotation. The workbook has no separate row for the `-470M` or `-915M` LoRaWAN bands, so confirm the band on the quotation against the radio plan for the site. The cellular SKU `MIL-UC300-L05EU` implies the EU `L05` region variant; check the modem's band support and the SIM form factor (Micro SIM, 3FF, 1.8 V / 3 V) before ordering.

**One name, two documents.** Milesight publishes a `uc300-lora-user-guide-en` and a `uc300-cellular-user-guide-en`, plus a single shared datasheet. The advanced-feature table in that datasheet is split by column: LoRaWAN = Threshold Alarm, Data Storage, Data Retrievability, Data Retransmission, D2D Controller, D2D Agent, IF-THEN Command; cellular = Threshold Alarm, IF-THEN Command **only**. Read the column that matches the order code, and do not assume that a feature described in the LoRaWAN protocol applies to a `-L0xx` unit.

### Specifications that drive the design

| Interface              | Documented capability                                                          | Design notes                                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Digital input          | 4 × DI, opto-isolated, 3–24 VDC; digital input or pulse counter; ≤4000 Hz      | Wet-contact only: the input needs a voltage across it. A bare dry contact needs a supply in the loop                        |
| Digital output         | 2 × DO, SPDT relay contacts, max 3 A @ DC 30 V or AC 250 V                     | A contact rating, not a load size: derate for inductive coils, add flyback/snubber and check the load's inrush              |
| Serial                 | 1 × RS232 (transparent) + 1 × RS485 (transparent, Modbus RTU), 1200–115200 bps | RS232 data bypasses the channel/type grammar and is not sent on the reporting interval                                      |
| Analog input           | 2 × 4–20 mA (±5 %) + 2 × 0–10 V (±1 %), 12-bit                                 | Accuracy is a percentage of the range, so a 4–20 mA loop is ±0.8 mA — between 6 % and 20 % of a 4 mA span at the bottom end |
| RTD input              | 2 × PT100, 2- or 3-wire, 12-bit, −200 to 800 °C                                | Use 3-wire to cancel lead resistance; a 2-wire reading carries the cable's error                                            |
| Modbus budget          | 32 Modbus registers; up to 32 Modbus devices                                   | Both are printed; the polling cycle is the real limit                                                                       |
| LoRaWAN radio          | OTAA/ABP, Class C, CN470/IN865/EU868/RU864/US915/AU915/KR920/AS923-1/2/3/4     | 16 dBm @868 MHz, 20 dBm @915 MHz, 19 dBm @470 MHz; −137 dBm @300 bps; SMA female                                            |
| Cellular radio         | 4G LTE Cat 1 / WCDMA / GSM; TCP, UDP, MQTT, AWS, Milesight IoT Cloud, SMS      | Micro SIM 3FF; region-dependent bands                                                                                       |
| Supply and environment | 5–24 VDC terminal or 5 V Type-C; −20 to 60 °C; 0–95 % RH non-condensing        | A 24 V cabinet rail and a 5 V USB bench supply are both valid commissioning supplies                                        |
| Status                 | 1 × system LED, 1 × ACT LED; internal reset button; internal power button      | The reset button is inside the case; plan a way to reach it                                                                 |

The 12-bit analog front end is adequate for a temperature transmitter or a level probe, but not for a laboratory measurement. The RTD range (−200 to 800 °C) is the PT100 standard range, not a claim about the probe you will attach: choose a probe and cable rated for the process and for the ambient at the terminal.

### LoRaWAN or cellular: two products under one name

| Capability                                   | UC300 LoRaWAN (`-470M` / `-868M` / `-915M`)    | UC300 cellular (`-L0xx`)                           |
| -------------------------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| Radio                                        | LoRaWAN Class C, OTAA/ABP                      | 4G LTE Cat 1 / WCDMA / GSM                         |
| Transport to the platform                    | LoRaWAN network server on FPort 85             | TCP / UDP / MQTT / AWS / Milesight IoT Cloud / SMS |
| Threshold alarm                              | Yes                                            | Yes                                                |
| IF-THEN command                              | Yes                                            | Yes                                                |
| Data storage, retrievability, retransmission | Yes                                            | Not documented                                     |
| Milesight D2D controller / agent             | Yes                                            | Not documented                                     |
| Downlink commands from this manual           | FPort 85 command set                           | Cellular user guide command set                    |
| Power and mounting                           | Same 5–24 VDC, same 93 × 70 × 22 mm metal case | Same, 186 g vs 142.3 g                             |

The consequence is simple: if the design depends on historical records being stored during an outage, or on D2D working without a gateway, choose the LoRaWAN model. If the site has no LoRaWAN coverage but does have cellular coverage, choose `-L0xx` and design the data path around MQTT or TCP — not around the LoRaWAN command tables in this page.

### Installing the UC300: relays, inputs, RS485 and power

* **Mounting.** Desktop, wall or DIN rail — three documented options on the same 93 × 70 × 22 mm metal case. Leave clearance for the 3.5 mm terminals, the SMA connector and the USB Type-C port.
* **Power.** 5–24 VDC on the 2-pin 3.5 mm terminal, or 5 V on Type-C. The terminal is surge and reverse-polarity protected, but a reversed supply is still a fault to find, not a habit. Keep the controller on the same 24 V cabinet rail as the devices it polls so a power loss affects them together.
* **Relay outputs.** The two outputs are SPDT contacts rated 3 A at DC 30 V or AC 250 V. Driving a contactor coil, a solenoid valve or a motor starter demands a flyback diode (DC coil) or an RC snubber (AC coil) at the coil, and a check of inrush against the 3 A rating. Never use a relay output for a circuit that must be switched in a defined safe state on power loss — DC latching valves and safety circuits need a different solution.
* **Digital inputs.** Opto-isolated, 3–24 VDC. A dry contact needs a wetting supply in the loop; a sensor with an open-collector output needs to sink enough current to turn the opto-coupler on. Document which is which.
* **Pulse inputs.** Up to 4000 Hz. Enable the digital filter in ToolBox when the pulse period exceeds 250 µs (i.e. below about 4 kHz), and click **Start** — the guide warns that the counter will report a constant value until the counting is started.
* **Analog inputs.** Two 4–20 mA current loops (two-wire transmitters need a loop supply), two 0–10 V voltage inputs. Shield the cable, earth the shield at one end, and keep the analog pair away from relay wiring.
* **PT100.** 2- or 3-wire. With 3-wire compensation the lead resistance cancels; with 2-wire it does not. Record which wiring you used.
* **RS485.** Twisted pair, daisy chain rather than star, short stubs, A/B polarity consistent at every device. Terminate (120 Ω) at the two physical ends only. Match baud rate, parity and stop bits to the slowest slave; set a response timeout longer than the slave's worst-case reply time.
* **RS232.** Transparent only. Data from an RS232 device is forwarded as-is and does not follow the reporting interval, so a chatty RS232 device can dominate the airtime.

### Power-on, LED states and USB Type-C configuration

On power-up the UC300 sends a basic-information packet, which is the fastest way to confirm that the radio, the band and the join keys match your plan.

| Field                | Channel / type | Content                                        |
| -------------------- | -------------- | ---------------------------------------------- |
| Power-on event       | `ff 0b ff`     | Sent when the device is powered on or rebooted |
| Protocol version     | `ff 01`        | `01` = protocol V1                             |
| Hardware version     | `ff 09`        | Two bytes, e.g. `0100` = V1.0                  |
| Software version     | `ff 0a`        | Two bytes, e.g. `0101` = V1.1                  |
| Device serial number | `ff 16`        | 8 bytes / 16 digits, e.g. `6445b43411300001`   |
| Device type          | `ff 0f`        | `00` A, `01` B, `02` C, `03` C-to-B            |

The full official example is `ff0bff ff0101 ff166445b43411300001 ff090100 ff0a0101` — a power-on event, protocol V1, serial `6445b43411300001`, hardware V1.0 and software V1.1. A UC300 LoRaWAN should report device type `02` (Class C). A unit that reports `01` is not a UC300 or is not running the firmware this page describes.

Connect the USB Type-C cable to a PC, open Milesight ToolBox, select **General** and log in with the default password `123456`, then change it. ToolBox is where the reporting interval (default 20 minutes, range 1–1080 minutes), the data storage switch, the D2D key and the per-interface settings live.

### LoRaWAN identity, AppKey and payload framing

The UC300 LoRaWAN is LoRaWAN 1.0.2/1.0.3, OTAA or ABP, **Class C**, on FPort **85** by default. The JoinEUI (AppEUI) is `24E124C0002A0001`. The AppKey is the DevEUI repeated twice on units produced since Q4 2025 and the legacy `5572404C696E6B4C6F52613230313823` before that; ABP defaults use the legacy string for both session keys and the 5th–12th digits of the serial number as DevAddr. Replace them before production.

Payloads follow the Milesight channel/type/value grammar on FPort 85:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)`

On the UC300 the _channel_ is the interface: `03`–`06` for DI1–DI4, `07`–`08` for DO1–DO2, `09`–`0a` for PT100 1–2, `0b`–`0e` for the four analog inputs, `ff 19` for an RS485 (Modbus) record, `ff 15` for a failed Modbus collection and `ff` for settings and status. RS232 data has no channel or type at all.

| Frame                       | Layout                                                                                              |
| --------------------------- | --------------------------------------------------------------------------------------------------- |
| Digital input state         | `03`–`06` + `00` + 1 byte (`00` low, `01` high)                                                     |
| Pulse counter               | `03`–`06` + `c8` + UINT32 (4 bytes)                                                                 |
| Digital output state        | `07`–`08` + `01` + 1 byte (`00` low, `01` high)                                                     |
| PT100 temperature           | `09`–`0a` + `67` + INT16 ÷ 10 °C                                                                    |
| Analog, float block         | `0b`–`0e` + `e2` + 8 bytes: current, min, max, average, each float16 (mA for 4–20 mA, V for 0–10 V) |
| Analog, integer             | `0b`–`0e` + `02` + UINT32 ÷ 100 (mA or V)                                                           |
| Modbus record               | `ff 19` + channel ID (`00`–`1f`) + data size + data type + value                                    |
| Modbus collection exception | `ff 15` + channel ID of the failed collection                                                       |

**A change packet is a shorter frame.** When a DI or DO changes state, the device sends the single channel/type/value triple — for example `08 01 01` for DO2 high — rather than the full periodic block. A decoder must treat a single-triple uplink as a legitimate frame.

### Worked payload decodes

**1. The power-on packet — `ff0bff ff0101 ff166445b43411300001 ff090100 ff0a0101`.**

* `ff 0b ff` — power-on event.
* `ff 01 01` — protocol V1. `ff 16 6445b43411300001` — serial number `6445b43411300001`.
* `ff 09 0100` — hardware V1.0. `ff 0a 0101` — software V1.1.

**2. The periodic packet — `03c8 16000000 0400 00 0500 00 0600 01 0701 00 0801 01`.**

* `03 c8 16 00 00 00` → DI1 pulse counter `0x00000016` = **22**.
* `04 00 00` → DI2 low; `05 00 00` → DI3 low; `06 00 01` → DI4 high.
* `07 01 00` → DO1 low; `08 01 01` → DO2 high.
* The trailing change record `08 01 01` is the same DO2 value as a single triple.

**3. A 4–20 mA channel at 13.203 mA — `0b e2 ...`**

The type `e2` block is eight bytes: four float16 values for current, minimum, maximum and average. The channel byte selects the input: `0b` 4–20 mA no. 1, `0c` 4–20 mA no. 2, `0d` 0–10 V no. 1, `0e` 0–10 V no. 2. Decode each pair as a float16 and label the unit from the channel, not from the value.

**4. A Modbus register read — `ff 19 07 02 03 15 00`.**

* `ff 19` — RS485 Modbus record. `07` → channel ID 7, the eighth channel (channel IDs are zero-based in the uplink).
* `02` — data size, two bytes. `03` — data type `Hold16`.
* `15 00` → little-endian `0x0015` = **21**.

**5. A Modbus collection failure — `ff 15 08`.**

Channel ID 8 failed to answer: timeout, wrong slave address, wrong register, or a Modbus exception. Publish null with a reason and keep the raw bytes; a decoder that turns a missing channel into zero hides a dead meter indefinitely.

**6. A PT100 reading — `09 67 7b 00`.**

`09` PT100 no. 1, `67` temperature, `7b 00` → `0x007b` = 123 → **12.3 °C**.

**7. RS232 transparent data.** RS232 payloads have no channel or type; they arrive as raw bytes and do not follow the reporting interval. Do not run them through the channel/type parser.

### Downlink commands

Every downlink is on FPort 85, and the protocol note is explicit: **only one downlink command can be sent each time.** Queue two commands back to back and the second may be lost.

| Command                         | Function                | Detail                                                                                                           |
| ------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `07 01 ff` / `07 00 ff`         | DO1 open / close        | Takes effect only when DO1 is enabled in ToolBox                                                                 |
| `08 01 ff` / `08 00 ff`         | DO2 open / close        | Takes effect only when DO2 is enabled                                                                            |
| `ff 03` + UINT16 s              | Reporting interval      | `ff03b004` = 1200 s = 20 minutes; ToolBox shows minutes                                                          |
| `ff 10 ff`                      | Reboot                  | Safest first downlink; watch for a new `ff 0b ff` packet                                                         |
| `ff 17` + INT16/10              | UTC time zone           | `ff17ecff` → `0xffec` = −20 → UTC−2                                                                              |
| `ff 68` + `00`/`01`             | Data storage            | Enable local record storage before a history query                                                               |
| `ff 69` + `00`/`01`             | Data retransmission     | Only meaningful when storage is enabled                                                                          |
| `ff 6a` + 3 bytes               | Retransmission interval | Byte 1 `00`; bytes 2–3 interval in seconds, 30–1200 s, default 600 s                                             |
| `ff 91` + 5 bytes               | DI/DO debounce time     | Byte 1: `00` all, `01`–`04` DI1–DI4, `05` DO1, `06` DO2; bytes 2–5 debounce in ms, 0–6000                        |
| `ff 93` + 6 bytes               | DO duration control     | Byte 1: `01` DO1, `02` DO2; byte 2: `00` close, `01` open; bytes 3–6 duration in ms, 0–86400000, `0` = permanent |
| `ff 94 ff`                      | Enquire current data    | The reply is the next periodic-style frame                                                                       |
| `fd 6b` + 4 bytes               | History at a time point | Unix timestamp in seconds                                                                                        |
| `fd 6c` + 8 bytes               | History in a range      | Start and end Unix timestamps                                                                                    |
| `fd 6d ff`                      | Stop a history query    |                                                                                                                  |
| `ff 6a` + 3 bytes (byte 1 `01`) | History report interval | 30–1200 s, **default 60 s**                                                                                      |

**A worked DO pulse — `ff93 02 01 70170000`.** `ff 93` = DO duration control; `02` = DO2; `01` = open; `70170000` → little-endian `0x00001770` = 6000 ms = **6 s**. The relay opens for six seconds and closes by itself. This is the correct way to pulse a gate opener or a latching valve coil; it is not a way to hold a load on indefinitely.

**Interval arithmetic.** ToolBox shows the reporting interval in minutes (default 20, range 1–1080); the `ff 03` command carries seconds. `ff03b004` is 1200 s — 20 minutes. A helpdesk that reads "1200" from the command and types 1200 minutes into a dashboard will conclude the controller has stopped reporting.

### Alarms, IF-THEN rules, D2D and history retrieval

**Threshold alarm.** A threshold condition compares an interface value (DI state, PT100 temperature, analog value or a Modbus register) with a limit. The alarm and its release are reported as an alarm frame; the exact alarm channel and type are in the LoRaWAN protocol document for your firmware version — read the frame the device actually sends and log both.

**IF-THEN command.** A rule pairs a trigger (an interval, a DI edge, a threshold or a change) with an action (switch a DO, send a downlink, a D2D command). On both the LoRaWAN and the cellular models IF-THEN is documented; on the cellular model it is one of only two advanced features.

**Milesight D2D (LoRaWAN model).** The D2D key defaults to `5572404C696E6B4C6F52613230313823` and must match the controller or agent it talks to. D2D is a direct device-to-device radio link: a D2D uplink produces no network-server record. If the platform must also see the event, enable the LoRaWAN uplink for that D2D action and test both paths separately.

**History retrieval.** Enable data storage (`ff 68 01`), make sure the device clock is correct (time zone via `ff 17`, sync via the network server where supported), then ask for a time point (`fd 6b`) or a range (`fd 6c`). The first reply is `fc 6b` / `fc 6c` with `00` = success, `01` = invalid time or range, `02` = no data. Records then arrive as:

* **`20 dc` — basic historical data.** Timestamp (4 bytes) + interface mask (2 bytes) + data. Mask bits 0–7 map to DI1, DI2, DI3, DI4, DO1, DO2, PT100\_1, PT100\_2; bits 8–15 map to 4–20 mA\_1, 4–20 mA\_2, 0–10 V\_1, 0–10 V\_2, custom message and the remaining reserved bits.
* **`20 dd` — Modbus channel historical data.** Timestamp (4 bytes) + Modbus mask (4 bytes, bit 0 = channel 1 … bit 31 = channel 32) + data type (1 byte) + value (4 bytes).

Each record's DI payload is a type byte (`00` digital input, `01` pulse counter) followed by a 1- or 4-byte value. The PT100/analog payload is four 16-bit values: current, minimum, maximum, average. A range query returns **at most 300 records**, so a long outage needs several windows. A time-point query returns the record closest to the requested time within one reporting interval.

**The protocol's history example is wrong.** The UC300 protocol document reproduces the UC51x valve example — `20ce 3fa10964 0098000000 … "Valve 1 close"` — under its own `20 dc`/`20 dd` reply description. The UC300 has no valve interface and does not emit `20 ce`. Decode by the frame-type bytes you actually receive.

### Reporting schedule, storage and site-planning limits

* **Reporting interval.** Default 20 minutes, 1–1080 minutes. On the LoRaWAN model the first downlink is `ff 03` with seconds; read it back with `ff 94 ff`.
* **Collection interval.** The controller polls its inputs and Modbus channels on its own schedule; the reporting interval only decides how often the assembled values are sent. A Modbus slave that answers once every 30 s cannot be polled every second just because the report interval is one minute.
* **Rejoin mode.** On the LoRaWAN model, rejoin mode is documented with a **30-minute** threshold: at a reporting interval ≤ 30 min the device sends LinkCheckReq packets only when more than 25–35 minutes have passed, and at a reporting interval > 30 min it sends them every reporting interval. Set the number of LinkCheckReq packets; the actual number sent is the setting + 1. Only OTAA supports rejoin mode.
* **Storage and retransmission.** Enable storage first, then retransmission; the retransmission interval is 30–1200 s, default 600 s.
* **Airtime and the downlink budget.** Class C means the receiver is open whenever it is not transmitting, so downlinks do not have to wait for an uplink — but the 53-byte downlink limit of the region still applies to long commands.
* **Duty cycle.** At a 1-minute reporting interval with four DI, two DO, two PT100 and four analog channels enabled, the periodic frame can exceed 100 bytes before any Modbus record is added. Budget airtime before promising one-minute reporting.

### Site acceptance checks

1. **Record the label.** Model, band, serial, hardware and software version, and the antenna type. Photograph the terminal wiring before the cover goes on.
2. **Confirm the radio variant.** `ff 0b ff` power-on packet with device type `02` on a LoRaWAN unit; on a cellular unit confirm the SIM is registered and the data path reaches the platform.
3. **Exercise each input.** Short a DI and watch the change packet; turn a PT100 simulator through three points; loop a 4–20 mA calibrator through 4, 12 and 20 mA; apply 0, 5 and 10 V to a voltage input.
4. **Exercise the relays** into the real load, with the snubber or flyback fitted, and confirm the DO state uplink after each change.
5. **Poll one Modbus register** and compare it with the slave's own display. Then unplug the slave and confirm the `ff 15` exception appears instead of a zero.
6. **Send one downlink at a time.** Reboot (`ff 10 ff`), set a 60 s reporting interval (`ff 03 3c 00`), read the device clock and confirm the time zone.
7. **Store and retrieve.** Enable storage, wait for a few records, then run a `fd 6b` time-point query and check the `20 dc` / `20 dd` records.
8. **Test the failure path.** Remove the antenna (on the bench, into a dummy load), remove power, and confirm the platform shows a stale value rather than a zero.

### Troubleshooting

| Symptom                                  | Likely cause and what to check                                                                                                          |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| No uplink after power-on                 | No LoRaWAN join: check JoinEUI `24E124C0002A0001`, AppKey rule, band and channel plan. Check the antenna is fitted to the SMA connector |
| Device joins then drops                  | Rejoin mode or link check: confirm the 30-minute threshold behaviour and the LinkCheckReq count. Check RSSI/SNR                         |
| DI always reads 0                        | Dry contact without a wetting supply, or the input is not enabled in ToolBox. Measure the voltage across the input terminals            |
| Pulse counter never changes              | Counting not started in ToolBox; filter disabled on a noisy signal; pulse rate above 4000 Hz                                            |
| Relay clicks but the load does not start | Contact rating versus inrush; missing snubber or flyback; the DO is not enabled in ToolBox                                              |
| PT100 reads far off                      | 2-wire instead of 3-wire, wrong probe type (PT100 vs PT1000), or a broken lead                                                          |
| 4–20 mA reads 4 mA or 0                  | Loop supply missing from the two-wire transmitter, or the channel type is set to voltage                                                |
| Modbus values missing                    | Wrong slave ID, register or data type; response timeout too short; the `ff 15` exception names the channel                              |
| A second downlink is ignored             | Only one command per downlink is accepted; send them one at a time, spaced by a confirmed uplink                                        |
| History query returns `fc 6c 02`         | No data: storage was off, the time range is wrong, or the device clock is wrong                                                         |
| Cellular unit has no storage             | Expected: storage, retrievability, retransmission and D2D are LoRaWAN-model features only                                               |
| Decoded value is ten times off           | Scaling: PT100 is ÷10; analog integer is ÷100; a float16 block is not a UINT32                                                          |

### Frequently asked questions

**Is the UC300 the same as the UC100?** No. The UC100 is a LoRaWAN-only Modbus concentrator with one RS485 port. The UC300 adds relays, DI, PT100, analog inputs, an RS232 port and a cellular option in a metal case.

**Does the cellular UC300 also do LoRaWAN?** No. Choose the `-470M`, `-868M` or `-915M` model for LoRaWAN, or the `-L0xx` model for cellular. They are different order codes with different feature sets.

**Can I store data on the cellular model?** The datasheet lists only threshold alarm and IF-THEN in the cellular column. Design the cellular data path for continuous connectivity, or confirm the feature in writing with Milesight.

**How many Modbus devices can it poll?** Up to 32 devices and 32 registers are documented. In practice the polling cycle is the limit: baud rate, response timeout, retries and the number of registers per device all add up.

**Why does the device type byte matter?** It tells you what the unit thinks it is. A UC300 LoRaWAN reports `02` (Class C). A different value means a different product or firmware.

**Can the relay output switch a 230 V pump?** The contact is rated 3 A at AC 250 V. That is a resistive rating; a pump motor's inrush and power factor need a contactor. Use the relay to drive the contactor coil, with a snubber.

**What is the downlink limit?** One command per downlink on FPort 85. The usable payload length also depends on the region's maximum application payload for the data rate in use.

**Does the UC300 work without a network?** Its IF-THEN rules and (on the LoRaWAN model) D2D actions run locally. Data storage continues while the device is not joined; retransmission follows once it is.

![Milesight UC300 LoRaWAN and cellular topology](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part1/topology.png)

_The UC300 family reaches the management platform either through LoRaWAN gateways or through its 4G LTE cellular modem; the radio choice changes the feature set. Image: Milesight._ ![Milesight UC300 indoor controller](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part2/uc300.png)

_The UC300 is a metal-cased indoor controller with relays, RTD and analog inputs, RS232 and RS485. Image: Milesight._ ![UC300 building-automation application](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part6/building.png)

_Building automation is a natural fit for the UC300's relay, analog and temperature interfaces, provided the cellular and LoRaWAN feature differences are respected. Image: Milesight._ ![UC300 irrigation and agriculture application](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part6/farm.png)

_An outdoor irrigation example: remote I/O can gather pressure, flow and status signals where a mains-powered panel is available. Image: Milesight._ ![UC300 pressure and process measurement context](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part6/meter.png)

_The analog inputs accept 4–20 mA or 0–10 V sensors; a pressure transmitter is a typical process input, but the scaling and excitation must be checked. Image: Milesight._ ![UC300 hospital and critical-facility application](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc300/part6/hospital.png)

_A critical-facility example: alarm delivery and fail-safe relay state must be tested locally, not assumed from the cloud dashboard. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                           | Link                                                                                           |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| UC300 product page                                        | https://www.milesight.com/iot/product/iot-controller/uc300                                     |
| UC300 series datasheet                                    | https://resource.milesight.com/milesight/iot/document/uc300-datasheet-en.pdf                   |
| UC300 LoRaWAN user guide                                  | https://resource.milesight.com/milesight/iot/document/uc300-lora-user-guide-en.pdf             |
| UC300 LoRaWAN communication protocol (V2.0, 30 June 2023) | https://resource.milesight.com/milesight/iot/document/uc300-lora-communication-protocol-en.pdf |
| UC300 cellular user guide                                 | https://resource.milesight.com/milesight/iot/document/uc300-cellular-user-guide-en.pdf         |
| Milesight decoder reference                               | https://github.com/Milesight-IoT/SensorDecoders                                                |
| Milesight download centre                                 | https://www.milesight.com/iot/resources/download-center/                                       |
| Milesight support portal                                  | https://support.milesight-iot.com                                                              |

**Documented conflicts and gaps.**

1. **History examples are copied from the UC51x.** The UC300 LoRaWAN protocol's historical-data reply section shows `20ce 3fa10964 0098000000` and `20ce 3fa10964 1700000000` with valve and pulse-counter annotations — frames the UC300 cannot produce. The reply types are `20 dc` (basic) and `20 dd` (Modbus); decode by the bytes you receive.
2. **Two `ff 6a` meanings.** In the downlink table `ff 6a` is the data retransmission interval (byte 1 `00`, default 600 s). In the history section the same channel/type is the history report interval (byte 1 `01`, default 60 s). Byte 1 selects the function.
3. **Rejoin threshold.** The UC300 LoRaWAN guide uses a **30-minute** reporting-interval threshold for rejoin mode; other Milesight LoRaWAN guides in this series use 35 minutes. Follow the guide for the model you have.
4. **Feature split by radio.** The datasheet's advanced-feature table gives storage, retrievability, retransmission and D2D to the LoRaWAN column only. Confirm before designing a cellular deployment around them.
5. **"32 registers" vs "32 devices".** Both features are printed; they are separate budgets and neither is a guarantee of polling speed.
6. **Analog accuracy and 12-bit resolution.** ±5 % on 4–20 mA is ±0.8 mA over a 16 mA span. If the measurement matters at the low end, calibrate the loop.
7. **Weight and enclosure.** 142.3 g (LoRaWAN) versus 186 g (cellular), same 93 × 70 × 22 mm metal case; the datasheet calls the enclosure IP30. Do not install outdoors.
8. **Antenna and approvals.** The datasheet lists a 50 Ω SMA female connector and no CE/FCC marking for the UC300 — ask Milesight for the current certificate before a project that requires one.

### LoRaWAN identity, keys and network-server profile

**The UC300 LoRaWAN model is fixed Class C; the 4G model is not a LoRaWAN device.** Class C keeps the receive window open between uplinks, so a downlink arrives without waiting for the next report. The two radio variants also differ in storage, retransmission, D2D and alarm features — check the model on the label.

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
| Antenna                | 1 × 50 Ω SMA female connector, centre pin; antenna type differs by band       | Mechanical clearance matters more than the datasheet gain; a cable through a metal gland box needs a planned path                                          |

**Channel selection matters.** On CN470, US915 and AU915 a Milesight gateway normally uses the eight-channel block indexed **8–15**. Enable the gateway's actual channel plan on the network server instead of publishing random channels. If the gateway log shows a join request but the server does not answer, inspect JoinEUI, AppKey, band, channel mask and replay counters. If there is no join request at the gateway, start with power, antenna connection, antenna orientation and coverage.

**Store identity before joining.** Photograph the label and transcribe DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band into the asset record. A batch spreadsheet is useful, but the secret-bearing columns must be restricted and the join keys must not be shared in chat or committed to source control. Change the default ToolBox password from `123456` to a unique value and record that change in the site's secret store.

**Rejoin mode.** On the UC300 LoRaWAN model the documented threshold is **30 minutes**: at a reporting interval of 30 minutes or less the device sends LinkCheckReq packets when approximately 25–35 minutes have passed, and above 30 minutes it sends them every reporting interval. Only OTAA supports rejoin mode, and the number actually sent is the configured number **+1**.

### Wiring I/O, relay outputs and RTD probes safely

UC300 mixes **24 V-class digital inputs, mains-rated relay outputs and analogue instrumentation** on one 3.5 mm terminal block. That single fact should shape the whole installation. Keep low-voltage analogue wiring, 24 V digital wiring and the relay load wiring in separate bundles, use ferrules on every conductor, and label each terminal against the printed pinout before the first conductor goes in. The relay contacts are rated **max 3 A at DC 30 V or AC 250 V**; they are a signalling contact for a contactor coil or a small load, not a device that switches a motor directly.

* **Digital inputs.** Four **opto-isolated** inputs accept **3–24 VDC** and can be configured as digital input or pulse counter up to **4000 Hz**. They need a defined potential — an open-collector NPN sensor and a dry contact need different wiring, and a floating input will read randomly. Keep the cable run short on pulse inputs; 4000 Hz on unscreened 50 m of wire will not arrive intact.
* **Relay outputs.** Two **SPDT** relays. Fit a catch diode across a DC coil and an RC snubber across an AC coil, otherwise the inductive kick will shorten contact life and can disturb the controller. Never switch the same load from both the relay and a series safety circuit in a way that defeats the safety function.
* **Analogue inputs.** **2 × 4–20 mA** (accuracy ±5 %) and **2 × 0–10 V** (accuracy ±1 %), 12-bit. Confirm the loop is powered by the right side: a 4–20 mA transmitter may need the controller's loop supply or a separate one; a 0–10 V transmitter needs a common reference. Check the loop resistance if the transmitter's compliance voltage is marginal.
* **PT100 probes.** Two **2- or 3-wire PT100** channels, 12-bit, range **−200 to 800 °C**. Use 3-wire for long runs; 2-wire adds the lead resistance to the reading and will be wrong by whole degrees on a 50 m cable. Neither wire may share a bundle with relay switching conductors.
* **Isolation is not a licence.** The inputs are opto-isolated and the relays isolated, but a shared 24 V supply and a shared cable tray can still couple a fault from one channel into another. Check the site's earth-fault and surge-protection design; the terminal block has surge and reverse-polarity protection on the supply, not on the I/O.
* **RS232 is transparent only.** One RS232 port (transparent) and one RS485 port (transparent + Modbus RTU) at **1200–115200 bps**. RS232 is point-to-point and a few metres; do not extend it to a second cabinet.

### LoRaWAN or cellular: two different products under one model name

The datasheet lists two radios under the UC300 name, and the choice changes the feature list, the antenna, the provisioning and the failure modes.

* **UC300-470M / 868M / 915M (LoRaWAN).** Class C LoRaWAN with the full advanced feature set: threshold alarm, data storage, data retrievability, retransmission, D2D controller and agent, and IF-THEN commands. This is the variant covered by the LoRaWAN user guide and the LoRaWAN communication protocol document.
* **UC300-L0xx (cellular).** 4G LTE Cat 1 with WCDMA/GSM fallback, a **Micro SIM (3FF)**, and application modes **TCP, UDP, MQTT, AWS, Milesight IoT Cloud and SMS**. Its advanced feature list is shorter: **threshold alarm and IF-THEN command only** — no local data storage, retrievability, retransmission or D2D. It is configured from the cellular user guide, not from the LoRaWAN protocol document.

So the first question at the quotation stage is not "LoRaWAN or 4G?" in the abstract but "does this site need local history and D2D?" If yes, the LoRaWAN variant is the documented route. If the site needs an IP path independent of LoRaWAN coverage, the cellular variant is the documented route — but then do not write a specification that assumes `ff 68` storage or `ff 69` retransmission will work, because the cellular feature table does not list them. Both variants offer the same I/O count, the same Modbus capability (32 registers, 32 devices on RS485) and the same physical case.

### Commissioning an I/O controller without guesswork

1. **Draw the I/O schedule first.** For each DI, DO, AI, PT100 and RS485 channel, write the tag, the signal type, the range, the intended channel ID, the alarm thresholds and the required state after a reboot. The schedule, not the wiring, is what the commissioning record will be checked against.
2. **Record identity.** Photograph the label; record DevEUI or the cellular IMEI/ICCID, serial number, model, band, hardware and firmware revisions. Note whether the unit is the LoRaWAN or the cellular model, because the rest of the procedure differs.
3. **Wire with the power off.** Land the supply on the 2-pin terminal, the I/O on their terminals and the antenna on the SMA. Confirm the relay contacts with a meter before connecting any load.
4. **Configure over USB Type-C.** Power the unit from 5 V Type-C, set the password, and write the DI mode (digital or counter), the DO pulse/duration settings, the AI type (4–20 mA or 0–10 V), the PT100 wiring and the RS485 parameters as a single controlled block. Read the settings back before disconnecting.
5. **Join (LoRaWAN) or connect (cellular).** For the LoRaWAN variant, confirm FPort 85, FCnt, RSSI/SNR and the basic-information packet. For the cellular variant, confirm the SIM, antenna, APN, signal level and the data path to the configured endpoint before you start an I/O test.
6. **Exercise every input with a known signal.** Short a DI, feed a known pulse train and check the counter, drive the AI with 12 mA and 6 V, and put the PT100 in a known-temperature bath or compare it with a reference meter. Check that an open loop reads a fault and not a plausible number.
7. **Exercise every output.** Pulse a relay and confirm the click and the continuity; test a DO duration and confirm the relay returns. Do this with the load isolated first.
8. **Test one downlink, one alarm and one recovery path.** Reboot with `ff 10 ff`, read the current data with `ff 94 ff`, fire a threshold alarm with a safe simulated signal, and verify that the device rejoins after a power cycle.
9. **Leave the site with a record.** Export the settings, photograph the terminals, store the I/O schedule and the decoder version, and record which thresholds were proven on site and which were only configured.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [UC100](milesight-uc100-lorawan-modbus-controller.md) · [UC501/UC502](milesight-uc501-uc502-multi-interface-controller.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
