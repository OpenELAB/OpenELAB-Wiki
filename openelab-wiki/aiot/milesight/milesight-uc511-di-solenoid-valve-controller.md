---
description: >-
  Milesight UC511 LoRaWAN solenoid valve controller guide: solar power, Class C
  and D2D, valve payloads, local rules, pressure input, commissioning and
  official sources.
keywords:
  - Milesight UC511
  - UC511
  - LoRaWAN solenoid valve controller
  - irrigation valve controller
  - latching solenoid controller
  - UC511 payload
  - UC511 decoder
  - UC511 datasheet
  - UC511 user guide
  - Milesight D2D
  - water pressure sensor
  - local rules
  - Class C valve controller
  - NFC configuration
  - Milesight LoRaWAN
  - OpenELAB wiki
---

# Milesight UC511 LoRaWAN Solenoid Valve Controller: Valve Control, Local Rules, D2D, Pressure Input,

{% hint style="info" %}
**The Milesight UC511 is an IP68 LoRaWAN solenoid valve controller for irrigation: two 2-wire DC 12 V latching solenoid outputs, two GPIO inputs for flow or valve-position feedback and, on the AI variants, a 0–1600 kPa water-pressure input. It is the rechargeable half of the UC51x pair — embedded 6 V / 1.7 W solar panel, 2 × 2550 mAh ICR18650 cells and, on the EA variant, a DC 5–24 V input — and the only one of the pair with Milesight D2D and with Class A, B, C and C-to-B working modes. Configuration is by NFC only, through the Milesight ToolBox app; there is no display, no Bluetooth and no RS485 port. The decisive checks are whether the site needs Class C latency or D2D (UC511) or the longer Li-SOCl₂ life of the UC512, whether the pressure input is fitted (AI only), and the firmware revision before anyone promises local storage.**
{% endhint %}

### What the UC511 is — and what it is not

The **Milesight UC511** is a battery- and solar-powered field controller that opens and closes two DC latching solenoid valves and reports their state, two pulse counters or digital inputs and — on the AI versions — a water pressure to a LoRaWAN network server. It is meant to be strapped to a pole or fixed to a wall next to the valve manifold: the enclosure is sealed to IP68, the cable entries are M12 A-coded, and the radio sits in the same box as the valve driver, so nothing but the solenoid and sensor cables leaves the enclosure.

Around that core the UC511 adds a **rule engine that runs without a network** (time, water volume, every increase of water volume and D2D triggers; valve commands, interface status reports and custom messages as actions), **Milesight D2D** as both controller and agent, **multicast** groups for opening many valves with one downlink, a **water-pressure alarm** on the AI version, **timed switching of the LoRaWAN working mode** (aimed at demonstrations and commissioning) and **FUOTA**.

**What it is not.**

* **Not the UC512.** UC512 is the Li-SOCl₂ sibling: Class A and B only, no D2D, no solar panel, no DC power connector, −30 to 70 °C. They share the enclosure, the two solenoid outputs, the two GPIO inputs and — on AI versions — the pressure input, but the power, the class set and the radio features differ.
* **Not a 12 V DC coil driver and not a pump controller.** The outputs are documented for **2-wire DC 12 V latching solenoids**. A non-latching solenoid needs continuous current and will not work, and the controller does not interlock a pump.
* **Not an RS485 / Modbus device.** There is no RS485 port and no Modbus stack in the UC51x family. If the valve actuator or the flow meter speaks Modbus, this is the wrong product — look at the UC501 / UC502 instead.
* **Not a flow meter.** The GPIO inputs count pulses. Litres per pulse is a property of the meter and belongs in your register mapping, not in the decoder.
* **Not a data logger in current firmware.** V4.2 of the user guide removed data storage, retransmission and retrievability; the V4.3 guide still prints the 1,000-record chapter but labels it "only supported in versions prior to V1.4". Do not design a site around 1,000 local records without confirming the firmware.
* **Not mains-powered.** The UC511 charges from its own 6 V / 1.7 W solar panel; the EA version also accepts **DC 5–24 V** over an M12 connector. That is a DC supply, not a mains terminal.
* **Not a safety device.** Local rules are automation convenience. A valve that must never open while a pump is off needs a hard-wired interlock, not a LoRaWAN rule.

### Order codes, box contents and the purchasing snapshot

| Item                      | Official or workbook detail                                                                                                                                                                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Models                    | **UC511**, **UC511 (EA)**, **UC511 (AI)**, **UC511 (EA-AI)** — internal antenna, or `1 × 50 Ω SMA female` external antenna on the EA version; AI versions add the pressure interface and a PS02 / PS03 sensor                                                                                          |
| Workbook row 76           | "Milesight UC511-DI Solenoid Valve Controller (Class C)", SKU `MIL-UC511-DI-EA-868M`, €189.09 incl. VAT (snapshot of 18 December 2026)                                                                                                                                                                 |
| Reading the SKU           | `-EA` = external antenna, `-868M` = EU868 band. The workbook's `-DI` shorthand describes the plain digital-input unit; the AI (pressure) variant is not what this row prices. Confirm IA or EA and AI or non-AI in writing                                                                             |
| Radio                     | LoRaWAN and Milesight D2D; OTAA / ABP; Class A, B, C and C-to-B                                                                                                                                                                                                                                        |
| Power                     | Embedded solar 6 V / 1.7 W + 2 × 2550 mAh ICR18650 chargeable batteries; DC 5–24 V on the EA version only                                                                                                                                                                                              |
| Packing list (guide)      | 1 × UC51x device, 2 × 1.5 m M12 data cables, 1 × mounting bracket, 4 × wall mounting kits, 1 × fixing screw, 2 × hose clamps, 1 × warranty card, 1 × quick guide card. EA adds 1 × LoRaWAN magnetic antenna; UC511-EA adds 1 × solar panel kit and 1 × 30 cm M12 DC cable; AI adds 1 × pressure sensor |
| Pressure sensor (AI only) | PS02 (M12 A-coded female, 3 m cable, G 1/2″ process connection) or PS03 (unterminated cable)                                                                                                                                                                                                           |
| Solar accessories         | Workbook rows 57–58 list the pole and wall solar panel kits, `MIL-ACC-SOPAN-POLE` and `MIL-ACC-SOPAN-WALL`, €27.25 incl. VAT each. No UC51x-specific kit datasheet was found; confirm compatibility with the UC511-EA solar input                                                                      |
| Approvals                 | CE, FCC (regulatory); RoHS (environmental)                                                                                                                                                                                                                                                             |
| Documentation             | The workbook records "no standalone page found" and links the UC51x **V3** datasheet and the current user guide. A current `uc51x-series-datasheet-en.pdf` exists on the Milesight resource server (see the conflict list)                                                                             |

The workbook carries only one UC511 row against three UC512 rows, so €189.09 is a single EU868 external-antenna data point, not a family price. The row title says "Class C", but Class C is a working mode you select, not a fixed property of the model — the same UC511 also runs Class A, B and C-to-B. Before ordering, settle four things in writing: **internal or external antenna**, **EU868 or another band**, **AI (pressure) or not**, and **whether the EA solar panel kit and DC cable are included**.

### UC511 or UC512: choosing the power, class and radio profile

| Capability                        | UC511                                                                        | UC512                                                         |
| --------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Radio                             | LoRaWAN + Milesight D2D                                                      | LoRaWAN only                                                  |
| LoRaWAN class                     | A, B, C, C-to-B                                                              | A, B                                                          |
| Power                             | Solar 6 V / 1.7 W + 2 × 2550 mAh ICR18650 (chargeable) + DC 5–24 V (EA only) | 3 × 9000 mAh ER26500 Li-SOCl₂ (replaceable, not rechargeable) |
| Battery life\*                    | A ≈8.4 yr (SF7) / 3.3 yr (SF10); B ≈1.1 yr; C ≈26 days                       | A >10 yr; B ≈6.2 yr (SF7) / 5.8 yr (SF10)                     |
| Operating temperature             | −20 to 60 °C                                                                 | −30 to 70 °C                                                  |
| Weight with batteries             | IA 425 g; EA 467 g                                                           | IA 479 g; EA 521 g                                            |
| Multicast                         | Yes                                                                          | Yes                                                           |
| Local rules, water-pressure alarm | Yes                                                                          | Yes                                                           |
| Best fit                          | Sun on the panel, and a need for Class C latency, D2D or a DC supply         | Shade, cold, and a decade of Class A                          |

\*Datasheet test conditions: 20-minute interval, valve operated four times per day, 25 °C, battery full and not charging.

The temperature split and the chemistry are the tell. Li-SOCl₂ in the UC512 is the cold-weather, long-life choice and cannot be recharged; ICR18650 cells in the UC511 must not be charged below freezing and depend on the panel. Class C on the UC511 is a battery decision — 26 days is the datasheet Class A-to-C comparison, not a typo. Choose on the site, not on the price difference.

### Specifications that drive the design

| Interface                | Documented capability                                                                                                                                 | Design notes                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Solenoid outputs         | 2 × 2-wire DC 12 V latching solenoids, 1.5 m cable by default, M12 A-coded male                                                                       | Confirm the coil is 12 V latching; record which cable is valve 1 and which valve 2                  |
| GPIO                     | 2 × digital input / pulse counter; low 0–0.8 V, high 2.5–3.3 V, max 20 mA; ≤4000 Hz suggested                                                         | 3.3 V logic. The V3 datasheet said "Dry Contact" — plan a wetting supply and verify the input state |
| Pressure input (AI only) | M12 A-coded male; PS02 / PS03; gauge 0–1600 kPa (16 bar); ±0.5 % FS; 1 kPa resolution; 200 % FS overload; ±0.3 % FS/year                              | Non-AI units never report pressure. Validate the sensor's output against a gauge at commissioning   |
| Radio                    | Tx 16 dBm @868 MHz / 20 dBm @915 MHz / 19 dBm @470 MHz; sensitivity −137 dBm @300 bps; CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1/2/3/4 | 15 km line-of-sight is a lab figure; plan for RSSI/SNR measured on site                             |
| Configuration            | Milesight ToolBox app over NFC only; internal Type-C for console; internal power / reset button                                                       | No display, no Bluetooth, no RS485                                                                  |
| Power                    | Solar 6 V / 1.7 W; 2 × 2550 mAh ICR18650; DC 5–24 V (EA only)                                                                                         | Size the panel against the interval you really intend to run                                        |
| Environment              | IP68 (1 m, 7 days); −20 to 60 °C; 0–95 % RH non-condensing                                                                                            | Wall or pole mounting; 116 × 116 × 45.5 mm excluding connectors                                     |

**The 4000 Hz figure is a pulse-counting limit, not a reporting rate.** GPIO counter inputs can accept pulses up to about 4000 Hz, but the counter value leaves the device at the reporting interval (360 minutes by default). A flow meter with a fast pulse output is fine; a "one-second logger" it is not.

### Installing the UC511: solenoid, GPIO, pressure and power wiring

The guide's connector tables are the authority; these are the pinouts it prints.

**Solenoid & pulse interface (M12 A-coded male, 6 pins)**

| Pin | Function                    |
| --- | --------------------------- |
| 1   | DC+ / OUT1 — solenoid valve |
| 2   | DC− / OUT2 — solenoid valve |
| 3   | GND                         |
| 4   | INSERT BOOT                 |
| 5   | GND                         |
| 6   | GPIO interface              |

**AI interface — AI version only (5 pins)**

| Pin | Function       |
| --- | -------------- |
| 1   | Reserved       |
| 2   | GND            |
| 3   | Reserved       |
| 4   | VCC OUT (12 V) |
| 5   | Analog input   |

**DC power connector — UC511-EA only (2 pins)**

| Pin | Function     |
| --- | ------------ |
| 1   | VCC (5–24 V) |
| 2   | GND          |

* **Connecting an M12 cable.** Unscrew the waterproof protective cap, align and insert the cable, tighten the external connector, then land the bare wires on the target's terminals. Insulate unused wires and waterproof any bare-wire joint used outdoors.
* **Valve wiring.** The two solenoid cores go to pin 1 (DC+ / OUT1) and pin 2 (DC− / OUT2) of the solenoid & pulse interface. Verify with a meter before you connect a coil, and label both ends "valve 1" or "valve 2". A latching coil is pulsed to change state and then draws nothing: a missed pulse leaves the valve where it was, with no error.
* **GPIO wiring.** Use the GPIO input (pin 6 of the solenoid & pulse interface) for a valve-position switch or a pulse flow meter, and set each GPIO's working mode (digital input or water volume counter) in ToolBox. The logic thresholds are 0–0.8 V low and 2.5–3.3 V high, max 20 mA; an open-collector sensor and a dry contact need different wiring.
* **Pressure sensor (AI versions).** Fit the G 1/2″ sensor to the irrigation line, connect its M12 A-coded plug (PS02) to the AI interface and enable pressure collection in ToolBox. The port supplies 12 V on pin 4.
* **Antenna (EA version).** Screw the magnetic antenna into the SMA connector and hand-tighten it, magnetically fix the base to a metal surface and orient it vertically. Keep at least 50 cm between antennas and mount as high as practical, clear of walls. A cable through a metal gland box needs a planned path.
* **Back cover.** Check the sealing ring is seated and clean, orient the cover, and tighten the four screws in a crisscross pattern, first to 80–90 % of the final torque (4.5–5 kgf·cm) and then fully, then fit the screw caps. The IP68 rating depends on this step.
* **Mounting.** Wall: wall plugs, bracket, device on the bracket, fixing screw at the bottom. Pole: thread the hose clamp through the rectangular rings of the bracket, wrap and tighten around the pole, then as for wall mounting. A fixing screw secures the bottom of the device to the bracket.
* **Solar panel.** Keep the panel clear of shade and clean dust, sand and bird droppings on schedule; a dirty panel is the usual cause of a UC511 that "suddenly" cannot charge.
* **Power on.** The power button is internal, behind the cover: long press 3 s turns the device on or off (LED on/off), a short press checks the state, a 10 s long press resets it (LED blinks).

### NFC, ToolBox and first boot

The UC51x is configured **only by NFC** through the **Milesight ToolBox** app (Google Play or App Store). There is no external display, no Bluetooth and no PC configuration path in the current revision; the internal Type-C port is a console.

1. Enable NFC on the phone (remove the phone case) and open ToolBox → select **NFC** → **Enter** (subsequently: **Maintenance → NFC**).
2. Hold the phone's NFC area near the device's NFC antenna. On success the homepage shows **Detection Status** for **Valve 1** and **Valve 2**; the app also offers **Basic Information** (including time sync), **Setting** and **Template**.
3. **Change the device password.** The default is `123456`. A new password is 6 characters, letters, digits and underscore only.
4. **Control a valve locally.** In the homepage detection status, toggle **Off / On** for Valve 1 or Valve 2 and tap the phone to the device.
5. **Synchronise time.** Tap the sync icon in Basic Information, or enable LNS time sync: set the LoRaWAN version to **V1.0.3** and, after joining, the device sends `DeviceTimeReq`; it repeats every 5 days since the last sync. Time sync alone does **not** set the time zone — configure that separately in ToolBox or with `ff 17`.
6. **Configure the LoRaWAN parameters.** Join type (OTAA or ABP), keys, supported frequency and channel index, AppEUI `24E124C0002A0001`, application port 85, LoRaWAN version V1.0.2 or V1.0.3, work mode (UC511: A / B / C / C-to-B), confirmed mode, ADR, spreading factor, Tx power, RX2 data rate and frequency, multicast groups.
7. **Configure the device parameters.** Report interval, collecting interval, response time, device password, GPIO working mode, pressure collection and calibration (AI), the rule engine and D2D.
8. **Upgrade locally** from Maintenance → Upgrade: put the firmware on the phone, upload, tap the device for several minutes and do not operate ToolBox during the upgrade. **FUOTA** is supported from V4.2.
9. **Template backup.** Save the configuration as a template and write it to other devices of the same model; the backup does **not** include rule settings — export the rule engine separately. Export/delete templates as needed.
10. **Reset.** Maintenance → Reset resets through NFC; if ToolBox cannot read or write, perform a hardware reset with a 10 s power-button press.

### LoRaWAN identity, AppKey and payload framing

The UC511 is LoRaWAN 1.0.2 / 1.0.3, OTAA or ABP, on FPort **85** by default. The JoinEUI is `24E124C0002A0001`. The default AppKey is **DevEUI + DevEUI** on units since Q4 2025 (`24e124123456789024e1241234567890` for DevEUI `24e1241234567890`) and the legacy `5572404C696E6B4C6F52613230313823` before that; ABP defaults use the legacy string for both session keys and the 5th–12th serial digits as DevAddr. Replace them before production.

**Rejoin mode.** With the interval ≤35 minutes the device sends the configured number of LinkCheckReq MAC packets at each reporting interval or every other interval; above 35 minutes it sends them at each reporting interval and re-joins the network if none is answered. The number actually sent is the configured number **+1**.

Payloads follow the Milesight channel / type / value grammar on FPort 85:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)`, little-endian

| Frame             | Channel / type                                                            | Layout                                                                                                           |
| ----------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Basic information | `ff 0b ff`, `ff 01`, `ff ff`, `ff 16`, `ff 09`, `ff 0a`, `ff 0f`, `ff fe` | Power on, protocol version, TSL version, 8-byte SN, hardware version, firmware version, device type, reset event |
| Periodic data     | `01 75`, `03 01`, `04 c8`, `05 01`, `06 c8`, `07 01`, `08 01`, `09 7b`    | Battery %, valve 1 and 2 state, GPIO counters (UINT32), GPIO digital inputs, pressure (UINT16 kPa, AI only)      |
| Alarms            | Same channel / type set, plus `0b f5` (9 B), `b9 7b`, `ff 12`             | State-change alarm packets, pressure alarm, collection error and 1–8 ASCII characters of custom message          |
| History           | `20 ce` (9 B), `21 ce` (6 B, AI only)                                     | Timestamp + interface status + counter, or timestamp + pressure                                                  |

Decoder code is published in the [Milesight SensorDecoders repository](https://github.com/Milesight-IoT/SensorDecoders); never decode from the type byte alone — read the channel and the model.

### Worked payload decodes

**1. Basic information — `ff0bff ff0101 ffff0401 ff166415a51585070020 ff090100 ff0a0101 ff0f00`.**

* `ff 0b ff` — power-on indication; `ff 01 01` — protocol V1; `ff ff 04 01` → TSL version 04.01 = **V4.1**.
* `ff 16 6415a51585070020` — serial number; `ff 09 0100` → **hardware V1.0**; `ff 0a 0101` → **firmware V1.1**.
* `ff 0f 00` — device type `00` = **Class A**. Note the protocol's own annotation on this example says "02 = Class A" while the device-type table says `00` = Class A, `01` B, `02` C, `03` C-to-B — trust the table and the frame on your unit.

**2. Periodic data — `030101 04c84f000000 050100 080100`.**

* `03 01 01` — valve 1 open (`01`); `04 c8 4f000000` → little-endian `0x4f` = **79** pulses on GPIO1 counter.
* `05 01 00` — valve 2 closed; `08 01 00` — GPIO2 digital input closed (valve position, by your DI definition).

**3. Battery — `01 75 5a`.** `0x5a` = **90 %**. The battery is reported on join, every **6 hours** on a UC511 (12 hours on a UC512) and once when it drops below 10 %.

**4. Pressure alarm — `0bf5000300006400110001`.** `0b f5` pressure alarm, 9 bytes: condition `00` (change), threshold `03` (within), min `0000` = 0 kPa, max `6400` → `0x0064` = **100 kPa**, pressure `1100` → `0x0011` = **17 kPa**, status `01` = triggered. `b9 7b 01` would be a collection error.

**5. Custom alarm message — `ff12 616c61726d`.** ASCII `61 6c 61 72 6d` = **"alarm"**. A rule's custom message is a different frame (action type `03 03`); do not merge the two.

**6. History record — `20ce 3fa10964 0098000000`.** Timestamp `3f a1 09 64` → `0x6409a13f` = 1678352703 → **2023-03-09 17:05:00**; status `00` (valve 1 closed); counter `98 00 00 00` = **152**. A second record `20ce 3fa10964 1700000000` has status `0x17` = `1 0111`: valve 2 open, GPIO2 DI open.

**7. Pressure history — `21ce` + 4-byte timestamp + 2-byte pressure (kPa).** AI version only; the same timestamp convention.

### Downlink commands

All downlinks go on FPort 85. The table lists the commands documented for the UC51x series; the full parameter detail is in the guide and the communication protocol.

| Command                       | Bytes                                                                    | Meaning                                                                                                         |
| ----------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Collecting interval           | `ff 02` + UINT16 s (10–64800)                                            | Sensor polling interval                                                                                         |
| Reporting interval            | `ff 03` + UINT16 s (10–64800)                                            | Uplink interval; `ff03b004` = 1200 s = 20 min                                                                   |
| Reboot                        | `ff 10 ff`                                                               | Restart the controller                                                                                          |
| UTC time zone                 | `ff 17` + INT16 ÷ 10                                                     | `ff17ecff` → `0xffec` = −20 ÷ 10 = **UTC−2**                                                                    |
| Sync time with LNS            | `ff 4a ff`                                                               | Requires LoRaWAN 1.0.3 or later on both sides                                                                   |
| Enquire current data          | `ff 28 ff`                                                               | Ask for a data report now                                                                                       |
| Data storage / retransmission | `ff 68`, `ff 69` (00 disable / 01 enable)                                | **Only in versions prior to V1.4**                                                                              |
| Retransmission interval       | `ff 6a` 3 B: byte 1 `00`, bytes 2–3 s (30–1200, default 600)             | Only in versions prior to V1.4                                                                                  |
| Auto-confirmed mechanism      | `ff f3` 00 / 01                                                          | Confirmed uplinks                                                                                               |
| Response time of Class A      | `ff 1e` + UINT32 s (0–64800, 0 = disable)                                | Blank packet to open a downlink window                                                                          |
| Timed work-mode switch        | `f9 a4` + 8 B: start ts (4), duration min (2, 1–1440), mode byte, `00`   | mode `00` A / `01` B / `02` C / `03` C-to-B / `ff` cancel; reply `f8 4a` + status                               |
| Valve control                 | `ff 1d` + control byte + sequence + optional time (3 B) and flow (4 B)   | See below                                                                                                       |
| Valve status enquiry          | `f9 a5` + `00` (valve 1) / `01` (valve 2)                                | Reply `f8 a5` + result, then `0e af` / `0f af`                                                                  |
| Counter reset / initial value | `ff 4e 0100` (GPIO1) or `0200` (GPIO2); `ff 92` + GPIO + UINT32          | Counter maintenance                                                                                             |
| Jitter delay / pulse filter   | `ff 46` + UINT8 s; `ff 52` + `0002` + UINT16 ms                          | GPIO debounce and pulse filtering                                                                               |
| Pressure collection (AI)      | `f9 a8` 7 B: valve, enable, non-irrigation s, irrigation s, delay min    | e.g. `f9a801013c000a0005` = valve 1 enabled, 60 s / 10 s, 5 min delay                                           |
| Pressure calibration (AI)     | `ff ab` 3 B: enable, INT16 kPa                                           | `ffab010100` = enable, +1 kPa in the guide example                                                              |
| D2D key / feature             | `ff 35` 8 B (first 16 digits, rest zero); `ff 84` 00 / 01                | Default key `5572404C696E6B4C6F52613230313823`                                                                  |
| Rule set / enquire / status   | `ff 55`; `ff 53` + rule ID → reply `fe 53`; `ff 4b`                      | See the rules section                                                                                           |
| History query                 | `fd 6b` (time point, 4 B), `fd 6c` (start + end, 8 B), `fd 6d ff` (stop) | Reply `fc 6b/6c` + `20 ce` records; `ff 6a` with byte 1 `01` sets the report interval (30–1200 s, default 60 s) |

**Valve control `ff 1d` in detail.** Control byte: bit 7 time control, bit 6 flow control, bit 5 open (1) / close (0), bits 1–0 valve (`00` valve 1, `01` valve 2). The sequence byte runs 01–ff, must increment on every command you send, and invalidates a wrong or repeated value; restart at 01 after ff. If the command takes effect the device reports the interface status packet; if it fails it reports nothing.

* `ff1d2100` — control `0x21` = `0010 0001`: open **valve 2** immediately (no time or flow limit). Sequence `00` here follows the guide's short form; use an incrementing sequence in production.
* `ff1da0003c0000` — `0xa0` = `1010 0000`: open **valve 1** for **60 s** (`0x3c`).
* `ff1d610010000000` — `0x61` = `0110 0001`: open **valve 2** until its counter increases by **16** pulses (`0x10`).
* `ff1de0003c000006000000` — `0xe0` = `1110 0000`: open **valve 1** for 60 s **or** 6 pulses, whichever comes first.
* Rain special control (second format, V4.2): `ff1d 17 00 060000 d897f968` → control `0x17`: bits 4–3 `10` = enable rain special control, bit 5 = 0 close, bits 2–0 `111` = all valves; duration 6 min; start timestamp `0xd897f968`-little-endian = 2025-10-23 10:50.

**Timed mode switch** `f9a4 10796868 0a00 02 00`: start `0x68687910` = 2025-07-05 09:00:00, duration `0x000a` = 10 minutes, mode `02` = Class C. The reply `f8 4a` returns the same 8 bytes plus a status: `00` success, `01` invalid parameter, `02` start time invalid (before 2000 and not zero), `16` duration 0, `17` duration over the maximum, `18` instruction expired.

**Valve status enquiry** `f9 a5 00` → `f8 a5 00 00 0e af 030000`: result `00` success; the `0e af` record is 3 bytes — task source (`00` free, `01` local rule, `02` local rule with highest priority, `03` rain special control, `04` time or flow control), state (`00` closed / `01` open), command (`00` on / `01` off). `0f af` is the same for valve 2. Result codes: `01` invalid parameter, `02` valve index out of range.

### Local rules, D2D and multicast

Rules are stored on the device and run without a network. The guide says a device supports up to **16 rules**; the protocol's rule-ID column prints `01~10 (1~16)` — confirm the count on the firmware. Each rule is written with `ff 55` + rule ID + enable + a 13-byte condition field + a 13-byte action field.

| Condition (byte 1)                  | Remaining 12 bytes                                                                                                                                                                                                    |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `01` Time                           | Bytes 2–5 start timestamp, 6–9 end timestamp, 10 loop enable (00/01), 11 loop period (`00` month, `01` day, `02` week), 12–13 interval; for a weekly loop byte 12 is a weekday bitmap (bit 0 Sunday … bit 6 Saturday) |
| `02` Receive D2D command            | Bytes 2–3 D2D command, bytes 4–13 zero                                                                                                                                                                                |
| `03` Water volume                   | Byte 2 GPIO (`01` GPIO1 / `02` GPIO2), bytes 3–4 period in minutes, bytes 5–8 threshold pulses, 9–13 zero                                                                                                             |
| `04` Every increase of water volume | Byte 2 GPIO, bytes 3–6 threshold pulses, 7–13 zero                                                                                                                                                                    |

| Action (byte 1)       | Remaining 12 bytes                                                                                                                                                            |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `02` Valve            | Byte 2 `01` valve 1 / `02` valve 2, byte 3 `00` close / `01` open, byte 4 time control (00/01), bytes 5–8 duration s, byte 9 flow control, bytes 10–13 water volume in pulses |
| `03` Report / message | Byte 2 `01` interface 1 status, `02` interface 2 status, `03` custom message; bytes 3–10 the 1–8 ASCII characters, 11–13 zero                                                 |

**Worked rule — time schedule.** `ff55 0101 0100aae065003ed36601010200 020101012c0100000000000000`

* `ff 55`, rule `01`, enable `01`.
* Condition `01` (time): start `00 aae065` → `0x65e0aa00` = 1709222400 = **2024-03-01 00:00:00**; end `003ed366` → `0x66d33e00` = 1725120000 = **2024-09-01 00:00:00**; loop `01` enabled; period `01` = day; interval `0200` = **every 2 days**.
* Action `02` (valve): valve `01`, `01` open, time control `01` enabled, `2c 01 00 00` = **300 s**, flow control `00`, rest zero.

So this rule opens valve 1 for 300 s every two days between 1 March and 1 September 2024. Further guide examples: `ff55 0a01 020100…0000 010201012c…` (rule 10, on D2D command `0001` open valve 2 for 300 s — note the example's action byte 1 is printed `01` where the action table says `02`); `ff55 0500 03020200140000000000000000 0303616c61726d000000000000` (rule 5 disabled: GPIO2, 20 pulses in 2 minutes → custom message "alarm"); `ff55 0600 04021400000000000000000000 0303616c61726d000000000000` (rule 6: every 20 pulses on GPIO2 → "alarm").

**Rule read-back and status.** `ff 53` + rule ID returns `fe 53` + the same fields. `ff 4b` manages the enable bitmap: `00` get (reply `fe 4b` + 16-bit value), `01` set all (e.g. `ff4b010200` → only rule 2 enabled), `02` delete a set (e.g. `ff4b02fffd` deletes rule 10), `03` set one rule, `04` delete one rule. The guide's worked reply `ff4b000000` → `fe4b000200` reads "only rule 2 is enabled".

**Conflicting rules.** The guide's Rule Engine chapter says the rule with the **front Rule ID** wins; the protocol document says the device executes the one whose **item number is largest**. D2D rules are stated to have higher priority than the other types. Test the behaviour on the firmware you ship with; do not rely on undocumented ordering for anything that matters.

**Milesight D2D (UC511 only).** D2D is a direct device-to-device exchange without a gateway. To receive D2D, set the work mode to **Class C**, match the RX2 data rate and frequency to the D2D controller, enable D2D, and set a shared key (`ff 35`, default `5572404C696E6B4C6F52613230313823` — change it). Then write a rule with condition `02`: the D2D command received triggers the action. The controller role is configured in ToolBox on the sending device. A D2D exchange is invisible to the network server; if the platform must also see it, enable the LoRaWAN uplink path and test it separately.

**Multicast.** Up to four groups (default keys `…323`, `…324`, `…325`, `…326` for McNetSKey and McAppSKey). The prerequisite is a work mode of Class C, Class B or Class C-to-B, and every device in the group must share the App Port, the multicast address, the keys, the ping-slot periodicity, the data rate and the frequency. Multicast is a shared secret: rotate the group key when a valve leaves the fleet. One downlink can then open many valves at once; the same sequence-number rules apply.

### Reporting schedule, storage and site-planning limits

* **Default reporting interval: 360 minutes** in the guide's example and the protocol. ToolBox shows minutes (1–1080); the `ff 03` downlink carries seconds (10–64800). Set both from the same decision.
* **Battery reporting** happens on join, every **6 hours** on a UC511 (12 hours on a UC512), and once when the level drops below 10 %. The `01 75` value is a percentage, not a voltage — pair it with a measured cell voltage at commissioning.
* **Battery-life arithmetic.** The datasheet's figures assume a 20-minute interval and four valve operations a day at 25 °C, full and not charging. Ten operations a day is not the same product; rejoin-mode LinkCheck traffic, a shorter interval and Class B/C windows all draw from the same budget.
* **Solar sizing.** A 6 V / 1.7 W panel has to recover the daily budget in the worst month, not the best. Record the battery percentage at install, after one day, after one week and after the first cold month.
* **Local storage is firmware-dependent.** Up to 1,000 records are documented for versions **prior to V1.4**; V4.2 of the guide removed storage, retransmission and retrievability. Range queries return at most **300 records**; a time-point query returns the record closest to the requested time inside the reporting interval; the ToolBox export window is 14 days per selection.
* **Rule count.** The guide says 16 rules; the `ff 55` table prints `01~10 (1~16)`. Confirm before writing rule 11.
* **`ff 6a` has two meanings.** With byte 1 `00` it sets the retransmission interval (30–1200 s, default 600 s); with byte 1 `01` it sets the history report interval (30–1200 s, default 60 s). Always send all three bytes.

### Site acceptance checks

1. **Identity:** model (UC511 vs UC512), IA or EA, AI or non-AI, band, DevEUI, SN, hardware and firmware revision and guide revision recorded.
2. **Wiring:** valve 1 / valve 2 mapping recorded and confirmed by a burst test; GPIO mode (DI or pulse counter) and DI definition recorded; unused wires insulated.
3. **Power:** battery voltage measured; solar panel connected, oriented and clear; DC supply (EA) polarity and voltage confirmed; battery % read back after the first day.
4. **Pressure (AI):** sensor installed with a leak-free joint; reading compared with a gauge; collection interval and first-collection delay set; calibration value recorded.
5. **Radio:** join accepted on FPort 85, RSSI/SNR and packet loss within target; EA antenna vertical and clear of metal.
6. **Payload:** basic information matches the label; one periodic frame decodes to the state you see; a valve state change produces its interface report.
7. **Rules and time:** clock synchronised and time zone set; each rule tested by triggering it locally, and again with the gateway powered off.
8. **Downlink and recovery:** `ff 10 ff` reboots and returns; one valve command and one setting change read back; sequence numbers recorded.
9. **Handover:** template export, rule list, wiring photos, decoder version, acceptance date and the firmware version filed.

### Troubleshooting

| Symptom                            | Likely cause                                                                                                       | Check                                                                                                                   |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| No join request at the gateway     | Battery flat or device off, wrong band, wrong JoinEUI/AppKey, antenna (EA) disconnected                            | Press the power button briefly to check the LED; measure the battery; confirm band and keys; check the SMA and antenna  |
| Join request seen, no accept       | AppKey revision, replay counters, channel mask, server profile                                                     | Try the other AppKey rule; compare gateway and server logs; set channel index 8–15 for a Milesight gateway              |
| Valve does not move                | Solenoid not 12 V latching, no pulse because the sequence byte is wrong, time or flow limit reached, empty battery | Read back the valve state with `f9 a5`; vary the sequence byte; test the coil on the bench; check `0e af` task source   |
| Valve state reported, no water     | Main valve closed, air lock, pilot valve blocked, pressure below the pilot's minimum                               | Check hydraulics with a gauge; the controller cannot see flow unless a pulse meter is fitted                            |
| Flow counter does not count        | GPIO in DI mode, wetting supply missing, pulse filter set too high, meter reed contact bouncing                    | Set the working mode to water volume counter; check the level thresholds; lower the filter; confirm with a manual pulse |
| Pressure reads zero or nonsense    | Non-AI unit, sensor not connected, collection disabled, calibration off, unit setting                              | Confirm the AI connector and the sensor part; enable pressure collection (`f9 a8`); check the calibration value         |
| Pressure alarm fires constantly    | Thresholds set around normal line pressure, change condition too sensitive, first-collection delay too short       | Widen the band; set the delay; re-test with the pump running                                                            |
| Rules do not run                   | Clock wrong or time zone not set, rule disabled, rule IDs conflict, wrong condition type                           | Sync the time; check the `ff 4b` bitmap; read the rule back with `ff 53`; re-test one rule at a time                    |
| D2D does nothing                   | Work mode not Class C, RX2 data rate/frequency mismatch, different D2D key                                         | Match all three; confirm the sender is a D2D controller; watch that the LoRaWAN uplink path is tested separately        |
| Downlink accepted, no report       | Control sequence byte not incrementing, wrong FPort, wrong valve index, command after a timeout                    | Send one command at a time on FPort 85; increment the sequence; keep a command log                                      |
| History query returns `fc 6c 02`   | No data in the range, storage disabled, firmware ≥ V1.4                                                            | Enable storage only if the firmware is pre-V1.4; confirm the time range and clock                                       |
| Battery drops faster than expected | Short interval, many valve operations, frequent LinkCheck, panel shaded or dirty, cold weather                     | Count operations; lengthen the interval; clean the panel; record battery % over a week                                  |

### Frequently asked questions

**What is the difference between the UC511 and UC512?** The UC511 is solar/rechargeable with D2D and Class A/B/C/C-to-B. The UC512 is 3 × 9000 mAh Li-SOCl₂, Class A/B only, no D2D, no DC connector, and is rated to −30 to 70 °C.

**Is the UC511 Class C?** It can be. Class A, B, C and C-to-B are all selectable; the workbook's "Class C" title is a description of the use case. Class C costs battery (about 26 days at the datasheet test conditions).

**How many valves does it control?** Two 2-wire DC 12 V latching solenoids, plus two GPIO inputs for flow or valve-position feedback.

**Can it read a 4–20 mA pressure transmitter?** No. The AI input accepts the Milesight PS02 / PS03 pressure sensor only as documented; it is not a general-purpose analog input.

**Is there an RS485 or Modbus port?** No. The UC51x family has no RS485 interface. For Modbus use the UC100 (indoor, RS485 Modbus) or the UC501 / UC502 (outdoor multi-interface).

**Does it store data offline?** Up to 1,000 records in versions prior to V1.4. V4.2 of the guide removes storage, retransmission and retrievability — check the firmware.

**Can it work without a gateway?** Yes, the local rules run without a network and D2D works direct to another Milesight D2D device. Neither is a LoRaWAN uplink, so the server sees nothing unless the uplink is also enabled.

**How do I open a valve from the gateway?** Send `ff 1d` with the control byte, sequence, optional time and flow. If it takes effect the device reports the interface status; if not, it reports nothing — so confirm with `f9 a5`.

**What antenna does the EA version take?** A magnetic antenna on a 50 Ω SMA female connector; internal on the IA version.

**Is it IP68?** Yes — IP68 (1 m underwater for 7 days) in the current datasheet. The V3 datasheet says IP67.

**Can I use it with a pump?** It can open and close a valve; it does not control, monitor or interlock a pump. Wire any pump interlock in hardware.

![Milesight UC511 LoRaWAN solenoid valve controller](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/1-uc511-small.png)

_The UC511 drives two DC latching solenoids and adds solar charging, Class C, C-to-B and Milesight D2D. Image: Milesight._ ![UC511 solar and rechargeable battery arrangement](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/new/5-1.jpg)

_The UC511 uses an embedded 6 V / 1.7 W solar panel and two 2550 mAh ICR18650 rechargeable cells; the EA version also accepts 5–24 V DC. Image: Milesight._ ![UC51x IP68 and UV-resistant enclosure](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/ip68.png)

_The sealed IP68 enclosure and M12 connectors protect the valve driver and radio in an outdoor irrigation installation. Image: Milesight._ ![UC51x autonomous field operation](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/7-automous-operation.png)

_An autonomous irrigation scene: local rules and D2D can act without the network, while remote commands still depend on LoRaWAN coverage. Image: Milesight._ ![UC51x wall-mounting line drawing](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/16-wall-mounting.png)

_Wall-mounting arrangement for the UC51x enclosure; check the seal and torque the cover screws in a crisscross pattern. Image: Milesight._ ![UC51x pole-mounting line drawing](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/16-pole-mounting.png)

_Pole mounting with the bracket and hose clamps. Leave the antenna vertical and clear of metalwork. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                               | Link                                                                                             |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| UC51x series product page                                     | https://www.milesight.com/iot/product/iot-controller/uc51x                                       |
| UC51x series datasheet (current)                              | https://resource.milesight.com/milesight/iot/document/uc51x-series-datasheet-en.pdf              |
| UC51x series user guide (V4.3)                                | https://resource.milesight.com/milesight/iot/document/uc51x-series-user-guide-en.pdf             |
| UC51x series communication protocol (V4.1)                    | https://resource.milesight.com/milesight/iot/document/uc51x-series-communication-protocol-en.pdf |
| UC51x V3 datasheet (legacy — linked from the retail workbook) | https://resource.milesight.com/milesight/iot/document/uc51x-v3-series-datasheet-en.pdf           |
| UC51x V3 user guide (legacy)                                  | https://resource.milesight.com/milesight/iot/document/uc51x-v3-series-user-guide-en.pdf          |
| Milesight decoder reference                                   | https://github.com/Milesight-IoT/SensorDecoders                                                  |
| Milesight download centre                                     | https://www.milesight.com/iot/resources/download-center/                                         |
| Milesight support portal                                      | https://support.milesight-iot.com                                                                |

**Documented conflicts and gaps.**

1. **Device-type annotation.** The protocol's basic-information example annotates `ff 0f 02` as "Class A" while its device-type table defines `00` Class A, `01` Class B, `02` Class C, `03` Class C-to-B. Trust the table.
2. **Storage removed but still printed.** V4.2 of the user guide removed data storage, retransmission and retrievability, and the V4.3 storage and history chapters say "only supported in versions prior to V1.4"; yet the same guide still prints the 1,000-record text, the `20 ce` history example and the `fd 6b`/`fd 6c` history query. Confirm the firmware before promising local records.
3. **Alarm message vs rule message.** `ff 12` is the alarm packet's custom message; a rule's custom message is sent by the action type `03 03`. They are different frames.
4. **Current datasheet exists.** The workbook records "no standalone page found" and links the V3 PDF, but `uc51x-series-datasheet-en.pdf` (and `uc51x-v3-series-datasheet-en.pdf`) are both served from the Milesight resource server. Use the current datasheet.
5. **V3 vs current datasheet.** V3: IP67, 1,000 local records, PC software configuration over USB Type-C, 5/9/12 V switchable solenoid supply and a "Dry Contact" GPIO. Current: IP68, NFC-only configuration, DC 12 V latching solenoids and logic-level GPIO thresholds. Battery life also changed (Class A \~3 years → \~8.4 years).
6. **Class C is a mode, not the model.** Workbook row 76 titles the SKU "Class C"; the model supports A, B, C and C-to-B.
7. **Rule ID range.** `ff 55` prints `01~10 (1~16)`; the guide's rule-engine text says a maximum of 16 rules. Also the rule-priority wording differs: the guide says the front (lowest) rule ID wins, the protocol says the largest item number wins.
8. **`ff 55` D2D example action byte.** The worked D2D rule prints action byte 1 as `01`, while the action field table defines `02` for a valve action. Decode against the frame you observe.
9. **Pressure calibration enable byte.** The `ff ab` table says byte 1 `00` disable / `02` enable; the worked example `ffab010100` uses `01` for enable.
10. **`ff 6a` serves two purposes.** Byte 1 `00` = retransmission interval (default 600 s); byte 1 `01` = history report interval (default 60 s).
11. **AI pressure only on AI versions.** PS02 / PS03 only; a non-AI unit never sends `09 7b`, `0b f5`, `b9 7b` or `21 ce`.
12. **No RS485, no PT100, no display, NFC-only configuration.** Do not apply UC100 or UC50x interface text to the UC51x family.
13. **Battery-report interval differs by model.** Every 6 hours on the UC511 and 12 hours on the UC512 — the guide's own example.

### LoRaWAN identity, keys and network-server profile

**The UC511 supports Class A, Class B, Class C and Class C-to-B.** Class C is the low-latency choice and is also the prerequisite for receiving Milesight D2D. Class B adds scheduled receive windows but falls back to A if beacons disappear; Class C-to-B balances both. Every class choice is a battery choice.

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

### Solenoid valve wiring and hydraulic safety

The UC51x drives **2-wire DC 12 V latching solenoids** over two solenoid ports, each with a stated **1.5 m cable** by default, and two GPIO inputs for flow or valve-status monitoring. Latching means the coil is pulsed to change state and then draws nothing: that is why the battery life figures are credible, and it also means a missed pulse leaves the valve in its previous state with no error indication. Design the installation so the confirmed state can be observed.

* **Coil compatibility.** The datasheet says "compatible with standard DC latching solenoids" and specifies 12 V. Do not substitute a solenoid with a different voltage, a 3-wire or a non-latching type; the driver's pulse will not hold it, and the controller's current-limited output is not a DC coil driver.
* **Polarity and port mapping.** Record which cable goes to solenoid 1 and which to solenoid 2, and which GPIO is the flow sensor and which is the valve-position switch, before the cables disappear into the ground. The uplink reports valve 1 on `03 01`, valve 2 on `05 01`, counters on `04 c8` and `06 c8`, and GPIO on `07 01` and `08 01`.
* **Hydraulic reality.** The controller opens and closes a pilot valve; it does not detect a broken diaphragm, a stuck solenoid, an air lock or a main-line pressure surge. If the site cannot tolerate a valve opened while the pump is off, implement that interlock in the local rules _and_ in the field wiring — never in the cloud alone.
* **Local rules are the safety layer.** The device claims **local rules that work without the network** and a **water-pressure alarm** on the AI version. An irrigation program that relies on a cloud schedule will stop when the network stops; put the time and volume logic in the local rules as well, and confirm that the rule fires when the gateway is powered down.
* **Manual intervention.** The guide documents local OPEN/CLOSE from the mobile app over NFC and a power/reset button. Every site should have a written manual valve procedure that does not depend on the radio, and the field technician should have confirmed it on site.
* **Frost and pressure.** A valve that is commanded closed is not a drained valve. Do not add valve automation to an irrigation system that has no frost plan and expect the controller to fix it.

### NFC-only configuration, local rules and D2D

UC51x is configured **only by NFC** through the Milesight ToolBox app (plus a Type-C console port for logs, and the internal power/reset button). There is no external display, no Bluetooth and no RS485 port on this family. That makes the phone the only local interface.

* **The NFC read is the configuration record.** After every write, close and re-open the page and read back. A phone case, a metal enclosure lid or a low battery are the usual reasons a write silently fails.
* **Local rules are programmed by command.** Rule configuration is written with `ff 55` (rule ID 01–10, enable flag, 13-byte condition, 13-byte action), read back with `ff 53` (reply `fe 53`) and inspected or cleared with `ff 4b`. The worked example `ff55 0101 0100aae065003ed36601010200 020101012c0100000000000000` sets a time rule that opens valve 1 for 300 s from 2024-03-01 to 2024-09-01 every two days.
* **D2D only exists on UC511.** It can act as a D2D agent for start/stop of the valve (and as a controller to other Milesight devices), with the default key `5572404C696E6B4C6F52613230313823` — change it. D2D is a local radio exchange; it is not a LoRaWAN uplink, and an action taken via D2D leaves no network-server record unless the uplink is also enabled.
* **Multicast is not a broadcast.** UC511 and UC512 support multicast groups 1–4 (default keys `...323`, `...324`, `...325`, `...326`). Multicast lets one downlink open many valves at once, but the group keys are shared secrets: if one valve leaves the fleet, rotate the group key.
* **Class C is a battery decision.** UC511 supports Class A, B, C and C-to-B; UC512 supports Class A and B. On UC511 the datasheet figures are **around 8.4 years at SF7 / 3.3 years at SF10 in Class A, 1.1 year in Class B and 26 days in Class C** (20-minute interval, four valve operations a day, 25 °C, full battery, no charging). Choose Class C only if mains or abundant charging is certain.
* **Time and timezone.** Time-based rules depend on the clock, so sync it: `ff 4a ff` (with a network server that supports it), or the documented UTC setting. Check a rule before and after a daylight-saving change, and store the timezone with the schedule.

### Battery life, solar charging and valve duty planning

The headline figures are test conditions, not forecasts.

* **UC511** uses an embedded **6 V / 1.7 W solar panel** and **2 × 2550 mAh chargeable ICR18650** cells; the EA version also accepts **DC 5–24 V** over an M12 connector. In a cloudy week the panel is the limit — plan for a week of autonomy after a full charge, and record the battery voltage (`01 75`) at commissioning and after the first cold month.
* **UC512** uses **3 × 9000 mAh replaceable ER26500 Li-SOCl₂** cells and has no solar panel; the datasheet life figures are **>10 years in Class A and around 6.2 years at SF7 / 5.8 years at SF10 in Class B**. Those numbers assume 20-minute intervals and four valve operations per day at 25 °C. A valve operated 40 times a day is a different product.
* **Each valve operation is a pulse of real energy.** Ten operations a day is not "the same as" four; count the actual openings, including the manual ones, and add the flow counter's pulse rate. If the site needs both high count and long life, the answer is a smaller number of operations or a switched supply, not a longer datasheet figure.
* **Temperature derating.** UC511 is rated −20 to 60 °C, UC512 −30 to 70 °C. Li-SOCl₂ is the cold-weather choice and it cannot be recharged; an ICR18650 that is asked to charge below freezing will be damaged.
* **Store the date, not the promise.** The battery is a consumable. Record the installation date, the cell type and the measured voltage so that "replace the batteries" can be scheduled from evidence rather than from a failed irrigation cycle.

### Decoder checklist for valve, counter, GPIO and water-pressure records

* **Valve state is a state, not a command.** `03 01` (valve 1) and `05 01` (valve 2) report `00` closed or `01` open. Publish the reported state and the time of the report; never assume a queued downlink has changed it.
* **Counters are 32-bit and wrap.** `04 c8` and `06 c8` are UINT32 pulse counters. Keep the raw count and compute volume from the meter factor in the register, not in the decoder.
* **GPIO mode matters.** `07 01` and `08 01` are digital-input states in input mode and `07 c8` / `08 c8` are counters in pulse mode; an absent channel means the interface is disabled in configuration, not zero.
* **The history record is packed.** `20 ce` is 9 bytes: a 4-byte Unix timestamp, one status byte and a 4-byte pulse counter. In the status byte bit 4 is the valve 1/2 indication, bit 3 the DI state, bit 2 the mode (0 counter, 1 digital input) and bits 1–0 the valve state. The worked example `20ce 3fa10964 0098000000` reads 17:05 with valve 1 closed and a counter of 152; `20ce 3fa10964 1700000000` has valve 2 open and DI open.
* **Water pressure is an AI record, and it is only on the AI variants.** The AI version accepts the **PS02 / PS03** pressure sensor over an M12 A-coded connector: G 1/2″ process connection, 3 m cable, gauge pressure **0–1600 kPa (16 bar)**, accuracy ±0.5 % FS, resolution 1 kPa, 200 % FS overload, ±0.3 % FS/year. The pressure alarm threshold (and the current pressure) travel as the AI record; a non-AI unit will never send one.
* **Alarm message and rule message are different frames.** `ff 12` carries 1–8 ASCII characters of an alarm message; a rule's custom message is sent by the action type `03 03`. Do not merge the two into one "alarm text" field.
* **Timestamps are device time.** `20 ce` and the other history records use the device's Unix timestamp. Confirm the device clock after a timezone or DST change before you trust a rule that runs at 06:00.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [UC512](milesight-uc512-di-solenoid-valve-controller.md) · [UC501/UC502](milesight-uc501-uc502-multi-interface-controller.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
