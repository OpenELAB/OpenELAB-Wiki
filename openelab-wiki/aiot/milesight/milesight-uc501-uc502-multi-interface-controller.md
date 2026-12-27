---
description: >-
  Milesight UC501 and UC502 LoRaWAN multi-interface controller guide: GPIO,
  analog, SDI-12, RS485 Modbus, power variants, payloads, downlinks and official
  sources.
keywords:
  - Milesight UC501
  - UC501
  - Milesight UC502
  - UC502
  - LoRaWAN multi-interface controller
  - SDI-12 LoRaWAN
  - RS485 LoRaWAN controller
  - UC501 payload
  - UC502 decoder
  - UC50x datasheet
  - UC50x user guide
  - outdoor IoT controller
  - 4-20 mA LoRaWAN
  - GPIO pulse counter
  - Milesight LoRaWAN
  - OpenELAB wiki
---

# Milesight UC501 and UC502 LoRaWAN Multi-Interface Controllers: GPIO, Analog, SDI-12 and RS485 Modbus

{% hint style="info" %}
**The Milesight UC501 and UC502 are the same IP68 outdoor controller in two power profiles. Both bring 2 × GPIO, 2 × analog input (4–20 mA or 0–10 V by DIP switch), 1 × switchable RS232/RS485 port, 1 × SDI-12 V1.4 port and two switched power outputs through M12 connectors, and report over LoRaWAN on FPort 85. The UC501 is solar-powered, runs Class A and Class C and supports multicast; the UC502 runs on three 9000 mAh Li-SOCl₂ cells, is Class A only and has no multicast. Both store 600 records. Configuration is by NFC, by the internal USB Type-C port or by downlink.**
{% endhint %}

### What the UC50x is — and what it is not

The **Milesight UC50x series** is an outdoor, battery-and-solar multi-interface controller. It powers a field sensor from one of its switched outputs, reads it — a pulse or digital input on GPIO, a 4–20 mA or 0–10 V analog signal, an SDI-12 probe, or an RS485 Modbus RTU slave — and reports the values over LoRaWAN. It has no relay, no PT100 input and no mains-style terminals: the four data interfaces are M12 A-coded connectors, the box is sealed to IP68, and the whole assembly is meant to be strapped to a pole or fixed to a wall next to the sensor.

It is a **sensor interface and remote I/O node**, not a data logger with a screen, not a gateway and not a PLC. "Multi-interface" means one of each port type at the same time, not any number of each. The 600-entry history is a small buffer for a reporting gap, and the two analog inputs share one DIP-switch-selected range — you cannot set AI1 to 4–20 mA and AI2 to 0–10 V at the same time.

**What it is not.**

* **Not a class-flexible pair.** UC501 supports Class A and Class C. UC502 supports **Class A only** and does not support multicast.
* **Not a rechargeable unit in the UC502.** The UC502's three ER26500 Li-SOCl₂ cells are replaceable but **not rechargeable**; the guide is explicit that the DC input cannot charge the battery. Only the UC501 has the 6 V / 1.7 W solar panel and the two ICR18650 chargeable cells.
* **Not mains-powered.** The DC input accepts 5–24 V on the M12 connector, but the product is designed to run from its internal supply. A permanent DC supply on a UC502 is a load, not a charger.
* **Not a relay controller.** GPIO outputs are 3.3 V logic-level signals (max 20 mA) intended to drive a solid-state relay or a sensor enable, not a contactor.
* **Not an indoor-only device — but not submersible.** IP68 is defined as 1 m for 7 days in the datasheet; the user guide's introduction says IP67. Treat the lower of the two and do not plan a permanent immersion.
* **Not a Modbus gateway.** It is an RS485 master that polls up to 16 preconfigured channels; it does not do protocol conversion to Modbus TCP.

### Order codes, box contents and the purchasing snapshot

| Item                 | Official or workbook detail                                                                                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Models               | **UC501** (solar, rechargeable) and **UC502** (Li-SOCl₂) — each in internal-antenna and **EA** (external SMA) versions                                                              |
| Workbook row 73      | "UC501 LoRaWAN Multi-Interface Controller (External Antenna)", SKU `MIL-UC501-868M-EA`, €184.33 incl. VAT                                                                           |
| Workbook row 74      | "UC501 Multi-Interface Controller (Solar)", SKU `MIL-UC501-868M`, €171.24 incl. VAT                                                                                                 |
| Workbook row 75      | "UC502 Multi-Interface Controller (Internal Antenna)", no SKU recorded, €189.09 incl. VAT                                                                                           |
| Antenna              | Internal, or external via 1 × 50 Ω SMA female connector on the EA version                                                                                                           |
| Power                | UC501: embedded solar 6 V / 1.7 W, 2 × 2550 mAh ICR18650, DC 5–24 V M12. UC502: 3 × 9000 mAh ER26500 Li-SOCl₂, DC 5–24 V M12                                                        |
| Packing list (guide) | Device, 2 × data cable (30 cm), mounting bracket, 4 × wall mounting kit, 2 × hose clamp, fixing screw, quick guide, warranty card, antenna (EA version), solar panel kit (optional) |
| Enclosure            | 116 × 116 × 45.5 mm (connectors excluded), wall or pole mounting; IP68 (datasheet) / IP67 (guide text)                                                                              |
| Approvals            | CE, FCC, ISED; RoHS                                                                                                                                                                 |

The workbook's documentation column notes a "manufacturer-hosted family page (alternate site)" for these three rows, reflecting that the UC50x pages are hosted in the Milesight IoT documentation set rather than as a single conventional product page. Use the datasheet and the user guide as the primary evidence; the prices above are a dated snapshot of **18 December 2026**, not a quotation. The workbook has no `-868M-EA` row for the UC502 and no SKU for row 75, so confirm the antenna version and the band in writing.

### UC501 or UC502: choosing the power and class profile

| Capability                 | UC501                                                                       | UC502                                                                     |
| -------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Power source               | Embedded solar 6 V / 1.7 W + 2 × 2550 mAh ICR18650 rechargeable + DC 5–24 V | 3 × 9000 mAh ER26500 Li-SOCl₂ (replaceable, not rechargeable) + DC 5–24 V |
| LoRaWAN class              | Class A **and** Class C (OTAA/ABP)                                          | Class A only (OTAA/ABP)                                                   |
| Multicast                  | Yes — up to 4 groups                                                        | No                                                                        |
| Operating temperature      | −20 to 60 °C                                                                | −30 to 70 °C                                                              |
| Storage and retransmission | 600 entries                                                                 | 600 entries                                                               |
| Best fit                   | Sites with sun and a need for Class C downlink latency or multicast         | Cold sites, shaded sites, or long-life deployments with no sun            |

The temperature split is the tell: the Li-SOCl₂ chemistry in the UC502 is the cold-weather choice, while the rechargeable ICR18650 cells in the UC501 must not be charged below freezing. Choose on the site, not on the price difference.

### Specifications that drive the design

| Interface      | Documented capability                                                                                                                                          | Design notes                                                                                                                       |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| GPIO           | 2 × GPIO on M12 interface 2, low 0–0.8 V / high 2.5–3.3 V, max 20 mA; digital input, digital output or pulse counter (software switchable); ≤4000 Hz suggested | 3.3 V logic, not a relay. A dry contact needs a wetting supply; a reed switch across the input with the pull-up enabled is typical |
| Analog input   | 2 × AI, 12-bit, 4–20 mA **or** 0–10 V — set for both inputs together by DIP switch                                                                             | Default is 4–20 mA. The same DIP switch block also sets the switched power output                                                  |
| Serial         | 1 × RS232 **or** RS485 (software switchable) on M12 interface 2, 1200–115200 bps; transparent; Modbus RTU on RS485                                             | RS232 is transmit/receive only, transmitted transparently and **not** on the reporting interval                                    |
| SDI-12         | 1 × SDI-12 V1.4, transparent, on pin 8 of interface 2                                                                                                          | Reports the first 36 characters of the sensor reply                                                                                |
| Power output   | 2 × 3.3 V (continuous) and 2 × 5 / 9 / 12 V switchable (0–10 min before collection)                                                                            | Interface 1's switched output powers analog devices; interface 2's powers serial and SDI-12 devices. Default 12 V                  |
| Modbus budget  | 16 RS485 Modbus channels (channel IDs `07`–`16`)                                                                                                               | Channel IDs are zero-based in the uplink                                                                                           |
| Radio          | LoRaWAN OTAA/ABP; 16 dBm @868, 20 dBm @915, 19 dBm @470; −137 dBm @300 bps                                                                                     | CN470/IN865/EU868/RU864/US915/AU915/KR920/AS923-1/2/3/4                                                                            |
| Battery report | `01 75` on join, then every 6 h (UC501) or every 12 h (UC502)                                                                                                  | Do not expect a battery byte in every periodic frame                                                                               |
| Life           | No battery-life table is printed for either model                                                                                                              | Run a site trial with the real reporting interval and sensor current                                                               |

### Installing the UC50x: M12 interfaces, DIP switches and power

| Interface 1 (analog + supply)  | Interface 2 (GPIO, serial, SDI-12)          |
| ------------------------------ | ------------------------------------------- |
| 1 — 5V/9V/12V OUT (switchable) | 1 — 5V/9V/12V OUT (switchable)              |
| 2 — 3.3V OUT                   | 2 — 3.3V OUT                                |
| 3 — GND                        | 3 — GND                                     |
| 4 — Analog Input 1             | 4 — GPIO1                                   |
| 5 — Analog Input 2             | 5 — GPIO2                                   |
| 6 — 5–24 V DC IN               | 6 — RS232 TXD / RS485 A (if RS485 selected) |
| 7 — 5–24 V DC IN               | 7 — RS232 RXD / RS485 B (if RS485 selected) |
| —                              | 8 — SDI-12                                  |

**DIP switches are inside the case.** Turn the device off before opening the back cover, and use tweezers — the guide warns about damaging the waterproof film. The guide's table:

| Function                    | Switch setting     |
| --------------------------- | ------------------ |
| Power output 12 V (default) | 1 on, 2 off, 3 off |
| Power output 9 V            | 1 off, 2 on, 3 off |
| Power output 5 V            | 1 off, 2 off, 3 on |
| Analog 4–20 mA (default)    | 1 off, 2 on, 3 on  |
| Analog 0–10 V               | 1 on, 2 off, 3 off |
| RS485 120 Ω between A and B | 1 on, 2 off, 3 off |
| RS485 1 kΩ pull-up on A     | 1 off, 2 on, 3 off |
| RS485 1 kΩ pull-down on B   | 1 off, 2 off, 3 on |

**Closing the case is part of the installation.** Put the sealing ring in place free of dirt, seat the back cover in the correct orientation and tighten the four screws in a cross pattern to about 4.5–5 kgf, tightening each to 80–90 % first and then fully. A lid that is not sealed is how IP68 becomes a warranty argument.

* **Power on and off.** Press and hold the power button for more than 3 s to turn on or off; hold more than 10 s to reset (the LED blinks); a quick press shows whether the unit is on.
* **External DC.** Both the solar panel and a DC supply feed the controller on interface 1. Where both DC and the battery are present, the external supply is preferred. On the UC502 the DC input does not charge the batteries.
* **Switched power and the warm-up.** The 5/9/12 V output on both interfaces can switch on up to 10 minutes before a collection so the sensor is awake when it is read. The 3.3 V output is continuous.
* **Mounting.** Two hose clamps for a pole, or the bracket and four wall screws. Keep the antenna vertical and away from walls; the guide suggests more than 50 cm between antennas.
* **SDI-12.** The port is transparent V1.4. The uplink only carries the first 36 characters of the reply, so long multi-value strings must be parsed for the fields you need.

### NFC, USB Type-C and first boot

Configuration is by Milesight ToolBox over NFC (phone), by the internal USB Type-C port (PC), or by downlink. The default password is `123456` — change it. For NFC, hold the phone near the device with the case removed from the phone and read, edit, write, then read back.

**The tool exposes the device as one of four LoRaWAN classes/types** via `ff 0f`: `00` Class A, `01` Class B, `02` Class C. A UC501 in Class C mode reports `02`; a UC502 will not — it is a Class A device.

The device joins the network and sends a basic-information frame that includes an **analog type byte** (`ff 14`) whose low nibble is the AI mode (0 = 4–20 mA, 1 = 0–10 V) and whose high nibble says which AI is which mode (1 = AI1, 2 = AI2). It is the cheapest way to confirm the DIP switches you set.

`ff14 10` = AI1 in 4–20 mA; `ff14 21` = AI2 in 0–10 V. The official example basic frame is `ff0bff ff0201 ff1410 ff1421 ff090300 ff0a0105 ff0f02` — power on, protocol V1, AI1 4–20 mA, AI2 0–10 V, hardware V3.0, software V1.5, device type Class C.

### LoRaWAN identity, AppKey and payload framing

UC50x is LoRaWAN 1.0.2/1.0.3, OTAA or ABP, on FPort **85** by default. The JoinEUI (AppEUI) is `24E124C0002A0001`. The AppKey is the DevEUI repeated twice on units produced since Q4 2025 and the legacy `5572404C696E6B4C6F52613230313823` before that; ABP defaults use the legacy string for both session keys and the 5th–12th digits of the serial number as DevAddr. Replace them before production.

Uplinks use the Milesight channel/type/value grammar on FPort 85. On the UC50x the channels are: `01` battery, `03`/`04` GPIO1/GPIO2, `05`/`06` AI1/AI2, `08` SDI-12, `ff` for settings and status, and the `ff 0e` / `ff 15` / `80 0e` / `85`/`86 e2` frames for RS485.

| Frame                     | Layout                                                                |
| ------------------------- | --------------------------------------------------------------------- |
| Battery                   | `01 75` + UINT8 %                                                     |
| GPIO digital input        | `03`/`04` + `00` + 1 byte (`00` low, `01` high)                       |
| GPIO digital output       | `03`/`04` + `01` + 1 byte                                             |
| GPIO pulse counter        | `03`/`04` + `c8` + UINT32                                             |
| Analog input              | `05`/`06` + `e2` + 8 bytes: current, min, max, average (float16)      |
| SDI-12                    | `08` + `db` + channel byte + 36 ASCII bytes                           |
| RS485 Modbus record       | `ff 0e` + channel ID + ctrl (length << 3 \| type) + value             |
| Modbus collection failure | `ff 15` + channel ID                                                  |
| Analog alarm              | `85`/`86` + `e2` + 8 bytes + alarm type (`01` threshold, `02` change) |
| RS485 alarm               | `80 0e` + channel ID + ctrl + value + alarm type                      |

**The RS485 data type is in the low three bits of the control byte.** `000` Coil, `001` Discrete, `010` Input16, `011` Hold16, `100` Hold32, `101` Hold\_float, `110` Input32, `111` Input\_float. The high five bits are the data length: `ctrl = (length << 3) | type`.

### Worked payload decodes

**1. Basic frame — `ff0bff ff0201 ff1410 ff1421 ff090300 ff0a0105 ff0f02`.** Power on; protocol V1; AI1 = 4–20 mA; AI2 = 0–10 V; hardware V3.0; software V1.5; device type `02` = Class C.

**2. Digital input — `03 00 00`.** GPIO1, digital input, low.

**3. Digital output — `04 01 01`.** GPIO2, digital output, high.

**4. Pulse counter — `04 c8 78 05 00 00`.** GPIO2 counter, little-endian `0x00000578` = **1400**.

**5. Analog input — `05 e2 9a 4a 9a 4a 9a 4a 9a 4a`.** AI1; each float16 pair `9a 4a` → `0x4a9a` → **13.203 mA**. The same eight-byte block is current, minimum, maximum, average. In the current protocol the value is the float16 itself; older revisions scaled by 100 and then by 1000 — see the conflict notes and verify the scaling factor against a calibrator.

**6. SDI-12 — `08 db 00 41 2b 30 2e 30 2b 30 2b 32 35 2e 35 0d 0a …`.** Channel `00` = SDI-12 channel 1; ASCII `A+0.0+0+25.5\r\n` — a Standard SDI-12 `a±nn.n±nn` style response padded with zeros to the 36-byte field.

**7. RS485 regular uplink — `ff 0e 07 24 15 00 15 00`.** Channel ID `07` = RS485 channel 1; `24` = `0010 0100` → length bits `00100` = 4 bytes, type bits `100` = Hold32 → value `15 00 15 00`, little-endian → `0x00150015` = 1376277 as printed in the guide. The same guide's own byte-order table decodes the same register pair (0x0015 and 0x0020) as 1376288 for ABCD order — the printed example and the table disagree by one register value. Trust the frame your device sends and the byte order you configured.

**8. RS485 failure — `ff 15 08`.** Channel ID 8 (RS485 channel 2) failed: timeout, wrong slave, wrong register or a Modbus exception. Publish null with a reason.

**9. AI threshold alarm — `85 e2 9a4a 9a4a 9a4a 9a4a 01`.** AI1 at 13.203 mA with alarm type `01` = threshold alarm. Type `02` would be a change alarm.

**10. RS485 change alarm — `80 0e 07 13 0c 00 02`.** Channel ID 7 (RS485 channel 1); `13` = `0001 0011` → length `00010` = 2 bytes, type `011` = Hold16; value `0c 00` = 12; alarm type `02` = change alarm.

### Downlink commands

Downlinks are on FPort 85. The UC50x accepts the following (the device may be asleep in Class A — send after an uplink):

| Command                         | Function                | Detail                                          |
| ------------------------------- | ----------------------- | ----------------------------------------------- |
| `03 01 00 ff` / `03 00 00 ff`   | GPIO1 high / low        | Only when GPIO1 is configured as digital output |
| `04 01 00 ff` / `04 00 00 ff`   | GPIO2 high / low        | Only when GPIO2 is configured as digital output |
| `ff 02` + UINT16 s              | Collecting interval     | Must not exceed the reporting interval          |
| `ff 03` + UINT16 s              | Reporting interval      | `ff03b004` = 1200 s = 20 minutes                |
| `ff 10 ff`                      | Reboot                  |                                                 |
| `ff 17` + INT16/10              | UTC time zone           | `ff17ecff` = UTC−2                              |
| `ff 28 ff`                      | Get current data        | The reply is the next data frame                |
| `ff 68` + `00`/`01`             | Data storage            | 600 entries                                     |
| `ff 69` + `00`/`01`             | Data retransmission     | Needs storage enabled                           |
| `ff 6a` + 3 bytes               | Retransmission interval | Byte 1 `00`; interval 30–1200 s, default 600 s  |
| `fd 6b` + 4 bytes               | History at a time point | Unix timestamp                                  |
| `fd 6c` + 8 bytes               | History in a range      | Start and end Unix timestamps                   |
| `fd 6d ff`                      | Stop a history query    |                                                 |
| `ff 6a` + 3 bytes (byte 1 `01`) | History report interval | 30–1200 s, default 60 s                         |

### Alarms, IF-THEN rules and history retrieval

**Threshold and change alarms.** The UC50x raises an alarm on an analog value or an RS485 Modbus channel: threshold (above, below, or within a range) or change (current value minus last value exceeds a limit). Analog alarms arrive as `85 e2` / `86 e2` with a ninth alarm-type byte; RS485 alarms as `80 0e` with the alarm type appended. Alarm frames carry the same value block as the periodic frame — decode the value and then the alarm type; never read an alarm frame as a new reading.

**IF-THEN rules.** The guide describes IF-THEN commands to set and send alarms. The rule can also drive a GPIO output. Rules run in the device, so they still work when the network is away.

**History retrieval.** Enable storage, make sure the clock is right, then send `fd 6b` or `fd 6c`. The reply is `fc 6b` / `fc 6c` with `00` success, `01` invalid time, `02` no data. Records follow:

* **`20 dc` — basic historical data.** Timestamp (4 bytes) + GPIO1 type (1) + GPIO1 data (4) + GPIO2 type (1) + GPIO2 data (4) + AI1 current (4) + AI2 current (4). GPIO type: `00` DI, `01` DO, `02` counter.
* **`20 dd` — Modbus channel historical data.** Timestamp (4) + Modbus mask (2 bytes, bit 0 = channel 1 … bit 15 = channel 16) + data: type byte (`(length << 3) | type`) + value (4 bytes).
* **`20 e0` — SDI-12 historical data.** Timestamp (4) + SDI-12 mask (2 bytes) + 36 ASCII bytes per configured channel.

A range query returns **at most 300 records**; a time-point query returns the record nearest the requested time within one reporting interval. The guide's own worked range example (`fd6c 2475a764 7c77a764`, 7 July 2023 10:15 to 10:25) returns `20 dc`, `20 dd` and `20 e0` records for the same timestamp 10:15:41 — a compact way to check a decoder.

**The AI bytes in the history example use the 0.001 scaling.** `d0 07 00 00` → 2000 → "AI1 = 2000 × 0.001 = 2.000". The live uplink example uses the float16 form. Keep the two paths in separate decoder branches.

### Reporting schedule, storage and site-planning limits

* **Reporting interval.** The protocol says 10 minutes by default; the user guide's ToolBox description says `Default: 1200s` (20 minutes). Both are in the official documents — set it explicitly and read it back.
* **Collecting interval.** It must not exceed the reporting interval.
* **Battery report.** On join, then every 6 h (UC501) or 12 h (UC502). A missing battery byte is normal.
* **Rejoin mode.** Reporting interval ≤ 35 min: LinkCheckReq packets are sent every reporting interval or 2 × reporting interval; > 35 min: every reporting interval. Only OTAA supports rejoin mode; the actual number of LinkCheckReq packets is the setting + 1.
* **Multicast (UC501 only).** Up to four groups with default keys ending in `…1823`, `…1824`, `…1825`, `…1826`. Multicast is how a whole irrigated block can be switched at once.
* **Class C (UC501 only).** In Class C the receiver is open between transmissions, so a downlink can be sent at any time — at the cost of battery life.
* **Storage.** 600 entries. At a 20-minute reporting interval that is a little over eight days of one-record-per-interval history.
* **Airtime.** The periodic frame with two GPIO, two AI, an SDI-12 string and a few Modbus channels is long. Budget duty cycle before you promise a short reporting interval.

### Site acceptance checks

1. **Label and hardware.** Model (UC501 or UC502), band, EA or internal antenna, hardware and software version, and the DIP switch positions you set.
2. **Confirmation frame.** Check the `ff 14` analog type byte: it must match the DIP switches. Check `ff 0f` — Class C (`02`) only on a UC501.
3. **Each input.** Toggle GPIO1 and GPIO2 in input mode; drive a sawtooth on an analog input and check current, min, max and average; poll one SDI-12 sensor and check the 36-character field; poll one Modbus register and compare with the slave.
4. **Power outputs.** Measure the switched output with a meter at 12 V (default) and confirm the warm-up window.
5. **Output.** In GPIO output mode, switch high and low from a downlink and confirm the state packet and the voltage at the terminal.
6. **Failure path.** Disconnect a Modbus slave and confirm the `ff 15` exception instead of a zero.
7. **Storage.** Enable storage, wait several intervals, run a `fd 6c` range query and check the `20 dc` / `20 dd` / `20 e0` records.
8. **Sealing.** Confirm the sealing ring, the cross-pattern screw torque and that the cable glands are tight.

### Troubleshooting

| Symptom                          | Likely cause and what to check                                                                                                |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Device does not answer NFC       | Phone case, NFC area misplaced, or the device is off. Try a different phone or the dedicated NFC reader                       |
| Analog reads 0 or full-scale     | DIP switch set for the other range (4–20 mA vs 0–10 V); sensor supply not wired to the switched output; loop missing a supply |
| Analog value is 1000× off        | Scaling revision: the float16 path versus the ÷100 / ÷1000 path in older firmware                                             |
| GPIO input always low            | Dry contact with no wetting; input not enabled; wrong pin (interface 2 pins 4 and 5)                                          |
| Pulse counter stuck              | Counter mode not enabled, or the pulse rate exceeds 4000 Hz                                                                   |
| RS485 reads nothing              | RS485 not selected in ToolBox (RS232 default?), A/B reversed, no 120 Ω termination, wrong baud rate                           |
| SDI-12 string is truncated       | Only the first 36 characters are carried; parse the fields you need                                                           |
| Timeouts on downlinks            | Device in Class A: send the downlink right after an uplink                                                                    |
| UC502 does not do multicast      | Expected: multicast is UC501 only                                                                                             |
| UC502 does not charge            | Expected: the DC input cannot charge the Li-SOCl₂ cells                                                                       |
| History query returns `fc 6c 02` | Storage not enabled, wrong range, or a wrong device clock                                                                     |
| Water in the case                | Sealing ring dirty, cover not seated, screws not torqued in the cross pattern                                                 |

### Frequently asked questions

**What is the difference between the UC501 and UC502?** Power and class. UC501 is solar plus two rechargeable 18650 cells, supports Class A and C and multicast. UC502 is three 9000 mAh Li-SOCl₂ cells, Class A only, no multicast, wider temperature range.

**Can the UC502 be powered from a DC supply?** Yes, 5–24 V on the M12 DC pins — but the input does not charge the Li-SOCl₂ cells.

**How many analog inputs does it have?** Two, both 4–20 mA and both 0–10 V by DIP switch (not independently switchable).

**Does it do PT100?** No. That is the UC300's RTD input. The UC50x analog input is 4–20 mA or 0–10 V.

**How many Modbus channels?** Up to 16 preconfigured RS485 channels (channel IDs `07`–`16`).

**Can it send an SMS?** No. That is a cellular device. UC50x is LoRaWAN only.

**How much history does it keep?** 600 entries.

**What antenna is supplied?** Internal by default; the EA version has an SMA female connector and a magnetic antenna.

**Is it IP67 or IP68?** The datasheet says IP68 (1 m, 7 days); the user guide introduction says IP67. Treat the lower rating as the installable promise and confirm with Milesight for a formal project.

![UC50x analog input application](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/rich-industrial-interfaces/1-ai.png)

_The UC50x analog inputs are DIP-switch selectable for 4–20 mA or 0–10 V; the two channels share one range choice. Image: Milesight._ ![UC50x GPIO and pulse-counting application](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/rich-industrial-interfaces/2-gpio.png)

_Two GPIO channels can be digital inputs or pulse counters, suitable for valve feedback, flow pulses or status contacts. Image: Milesight._ ![UC50x switchable RS232/RS485 interface](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/rich-industrial-interfaces/3-rs232.png)

_One M12 port is switchable between RS232 and RS485; it is not two simultaneous serial ports. Image: Milesight._ ![UC50x IP68 enclosure for outdoor installation](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/4-ip68.png)

_The IP68 enclosure and waterproof M12 connectors are intended for outdoor cabinets, poles and process installations. Image: Milesight._ ![UC50x Modbus sensor integration](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/8-modebus-converter.png)

_A Modbus RTU sensor or converter on the RS485 port is polled by the controller and returned in the FPort 85 payload. Image: Milesight._ ![UC50x wall-mounting arrangement](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc50x/wall-mounting.png)

_Wall mounting with the bracket and four screws; keep the M12 cables dressed so water cannot run into a connector. Image: Milesight._

### Official downloads and reference conflicts

| Official source                     | Link                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------ |
| UC50x series datasheet              | https://resource.milesight.com/milesight/iot/document/uc50x-series-datasheet-en.pdf              |
| UC50x series user guide             | https://resource.milesight.com/milesight/iot/document/uc50x-series-user-guide-en.pdf             |
| UC50x series communication protocol | https://resource.milesight.com/milesight/iot/document/uc50x-series-communication-protocol-en.pdf |
| UC50x cellular datasheet            | https://resource.milesight.com/milesight/iot/document/uc50x-cellular-datasheet-en.pdf            |
| UC50x cellular user guide           | https://resource.milesight.com/milesight/iot/document/uc50x-cellular-series-user-guide-en.pdf    |
| Milesight decoder reference         | https://github.com/Milesight-IoT/SensorDecoders                                                  |
| Milesight download centre           | https://www.milesight.com/iot/resources/download-center/                                         |
| Milesight support portal            | https://support.milesight-iot.com                                                                |

**Documented conflicts and gaps.**

1. **IP rating.** Datasheet: IP68 (1 m, 7 days). User guide introduction and features: IP67. Quote the lower figure.
2. **Reporting interval default.** Protocol: 10 minutes. User guide ToolBox: default 1200 s (20 minutes).
3. **Analog scaling changed twice.** Protocol revision V2.0 changed the analog decimal place from 2 to 3 (÷100 → ÷1000) and added RS485 byte order; V3.0 was a hardware 3.x update. Read the revision on the first page and match the firmware.
4. **RS485 worked example vs byte-order table.** `ff 0e 07 24 15001500` is annotated 1376277 while the byte-order table decodes the same registers as 1376288. The example is one register off; trust the configured byte order and the frame on the wire.
5. **`ff 0e` ctrl-byte layout differs by document version.** The protocol table gives `Data Length (bit 7-3) + Data Type (bit 2-0)` with the type codes `000`–`111`. Older tables list a different code set — check the revision.
6. **AI vs GPIO channel numbering.** `05`/`06` are AI1/AI2 and `03`/`04` are GPIO1/GPIO2 — the same numbers as the UC300's DI channels 3–6 but different meaning.
7. **Cellular variants exist.** `uc50x-cellular-*` documents (4G versions) exist as a separate line; the workbook rows here are the LoRaWAN variants. Do not apply cellular features to a LoRaWAN unit.
8. **No battery-life table.** Neither the datasheet nor the guide gives a life figure for UC501 or UC502. Run a trial.

### LoRaWAN identity, keys and network-server profile

**The two models do not share a class profile.** The UC501 supports Class A and Class C; the UC502 supports **Class A only**. Select Class C on a UC501 when low-latency downlinks or multicast are required, and remember that Class C is a battery decision on a solar-powered unit.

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

### Power, solar and battery planning for an outdoor controller

The two models are powered differently, and that difference is the main purchasing decision. **UC501** has **2 × 2550 mAh chargeable ICR18650** cells plus an **embedded 6 V / 1.7 W solar panel** and a **DC 5–24 V M12** input; **UC502** has **3 × 9000 mAh replaceable ER26500 Li-SOCl₂** cells and the same M12 input. Neither is a generic "solar sensor": a controller that wakes to poll RS485 and SDI-12 sensors draws far more than a temperature logger, so the panel and the battery have to be sized against the reporting interval you actually intend to run.

* **Solar, tilt and shading.** A 6 V / 1.7 W panel at a northern European latitude on a pole facing the wrong way will not recover a daily poll of three SDI-12 probes. Plan the mounting for the sun season, not for the install date, and inspect for shade from the pole, the enclosure itself and new vegetation at the first maintenance visit.
* **The M12 power input is a real option.** DC 5–24 V over the M12 connector lets the unit run from a mains adaptor, a DIN supply or a larger off-grid battery. It is the right architecture when the site has power but the panel would be shaded.
* **Cold weather.** UC501 is rated **−20 to 60 °C**, UC502 **−30 to 70 °C**. A Li-SOCl₂ pack tolerates a cold store; an ICR18650 pack charges poorly below freezing, and a charger that pushes current into a cold Li-ion cell shortens its life. If the site expects −25 °C, the UC502 is the documented variant.
* **Interval drives the budget.** The longer the collecting interval and the reporting interval, the lower the average current. Set the interval so the panel recovers the charge in the worst month, not the average month. Use the measured battery voltage uplink (`01 75`) as the leading indicator, and schedule a check after the first full winter month rather than after the first sunny week.
* **Never rely on "it has not gone flat yet".** Record the battery voltage at installation, after one day, after one week and after the first cold month. A controller that drops out during a busy irrigation week is a fault you could have predicted from one week of data.

### Outdoor installation: IP68, M12 connectors and antenna placement

The enclosure is **IP68 (1 m underwater for 7 days)** with **M12 A-coded** interfaces, and that rating is only maintained when the connectors are fully mated and sealed.

* **Use the correct mating connector.** A field-wireable M12 male body that is not tightened to its seal, or a cable gland that compresses the wrong part of the sheath, converts an IP68 enclosure into a water trap. Fit the protective caps on unused ports and orient the enclosure so water cannot pool in the connector shrouds.
* **Route the cables with a drip loop.** Water follows a cable; let it fall away before it reaches the connector.
* **Antenna.** The internal-antenna version is the simpler installation. The **EA version** brings an **SMA female** connector, usually mounted at the base of the enclosure: keep the antenna vertical, clear of the pole and of any metal cabinet, and do not run an RF cable through a metal enclosure without the matching bulkhead. **Never leave an SMA port open while the radio is powered.** A pole is not a barrier: a second enclosure or a lightning-protection path is the site's decision, not something the IP68 rating supplies.
* **Mounting.** Wall or pole. A pole-mounted box should be at a height that keeps spraying irrigation water and animals off the connectors, but not so high that nobody can read the label. A wall mount on a south-facing metal sheet will pick up heat; a shaded north wall will not receive useful sun for the panel.
* **Condensation.** A sealed IP68 enclosure can still accumulate moisture from the air it closed with. Check the desiccant, if fitted, and the seal condition at the first service. Do not open the enclosure in humid conditions unless you can refit the seal cleanly.

### Commissioning with NFC or the internal USB-C port

UC50x is configured by **NFC** through the Milesight ToolBox app, by **USB Type-C** (internal, console and configuration) or by **downlink**. There is no external keyboard or display, so the phone and the laptop are both part of the kit.

1. **Set up the identity record.** Photograph the label and store the DevEUI, serial number, model, band, hardware and firmware revision. Note whether the unit is internal-antenna or EA.
2. **Prepare the network.** Create the OTAA profile with FPort 85, the correct regional plan, the decoder and the AppKey rule. Confirm the gateway is online.
3. **Configure over NFC on the bench.** Change the password, set the class (UC501 supports **Class A and Class C**; UC502 is **Class A** only), the channel mask, the interval, the GPIO modes, the analogue input type (4–20 mA or 0–10 V) and the RS232/RS485 switch. Write, then close and re-open the page to read back.
4. **Decide the collect-versus-report grammar.** The _collecting interval_ (`ff 02`) governs how often the controller reads its sensors; the _reporting interval_ (`ff 03`) governs how often it uplinks. A short collect interval with a long report interval still reads the sensors, but only the latest values leave the enclosure.
5. **Switch the switched power outputs on the right schedule.** The two 3.3 V outputs are continuous; the two **5/9/12 V** outputs switch **0–10 minutes before collection**. A sensor that needs 30 s to start after power will read as a fault if the pre-power window is set to zero.
6. **Prove one of each interface.** A GPIO short and a pulse count, an analogue loop at a known value, an SDI-12 probe (`08 db`), a Modbus register and the battery voltage (`01 75`). Check that a failed read (`ff 15`) appears as a fault, not as zero.
7. **Test the history and retransmission path.** Disconnect the gateway briefy or bring it out of coverage, let one report lapse, reconnect, and confirm the stored record arrives (`20 dc`, `20 dd` or `20 e0` by interface).
8. **Hand over.** Photograph the mounting, the connectors and the antenna; export the settings; record the collect and report intervals, the power-output timing and the decoder version.

### Decoder checklist for GPIO, analog, SDI-12 and Modbus records

* **GPIO mode changes the meaning of the same channel.** `03 00` / `04 00` are digital-input states (`00` low, `01` high) in digital mode, and a 4-byte counter (`03 c8` / `04 c8`, UINT32) in counter mode. Decode by the declared mode, not by the length alone.
* **Analogue input scaling changed between protocol versions.** Version V3.0 states the value is divided by 1000; earlier versions documented ÷100. A reading of `9a 4a` decodes as 13.203 mA under the current document. Put the protocol version on the device record and pin the decoder to it.
* **The two analogue channels share one record format with an alarm flag.** `05 e2` / `06 e2` in a periodic frame is 8 bytes (current, minimum, maximum, average as float16); in an alarm frame `85 e2` / `86 e2` it is 9 bytes with an alarm type appended. Length, not hope, should decide which parser runs.
* **SDI-12 is text.** `08 db` carries a channel byte plus a 36-byte ASCII payload. Strip the padding, keep the ASCII, and do not attempt a numeric decode — an SDI-12 sensor can return several numbers in its own ASCII grammar.
* **RS485 channel IDs start at 07.** In the `ff 0e` record the channel range is **07–16**, unlike the 00–1f convention of the UC100 family. A decoder copied from the UC100 will map the first register to the wrong channel.
* **The control byte packs length and type.** `ctrl = length << 3 | type`, with `000` Coil, `001` Discrete input, `010` Input register 16-bit, `011` Holding register 16-bit, `100` Holding register 32-bit, `101` Holding float, `110` Input 32-bit, `111` Input float. The example `ff 0e 07 24 15001500` is channel 1, length 4, holding-register-32-bit, value 1376288.
* **History frames differ per interface.** `20 dc` (basic I/O), `20 dd` (Modbus) and `20 e0` (SDI-12) are separate channels with separate layouts. Up to **300 records** are stored, and only some masks are documented — publish unknown bits rather than discarding the record.
* **Alarm types are not the same byte as the UC100.** Here `01` means threshold alarm and `02` means change alarm. Do not carry the UC100 alarm-type table across.
* **Battery `01 75` is a percentage, and it is not the charge state of the cell.** UC501 reports battery every 6 h and UC502 every 12 h; the number is a percentage, so pair it with the measured voltage from the same record before you call a site healthy.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [UC100](milesight-uc100-lorawan-modbus-controller.md) · [UC300](milesight-uc300-iot-controller-4g-lorawan.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
