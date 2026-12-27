---
description: >-
  Milesight UC512 LoRaWAN solenoid valve controller guide: Li-SOCl₂ battery
  life, Class A/B operation, valve payloads, local rules, pressure input and
  official sources.
keywords:
  - Milesight UC512
  - UC512
  - LoRaWAN solenoid valve controller
  - battery-powered valve controller
  - ER26500 valve controller
  - UC512 payload
  - UC512 decoder
  - UC512 datasheet
  - UC512 user guide
  - Class A valve controller
  - Class B valve controller
  - water pressure sensor
  - local rules
  - NFC configuration
  - Milesight LoRaWAN
  - OpenELAB wiki
---

# Milesight UC512 LoRaWAN Solenoid Valve Controller: Battery Life, Class A/B Operation, Valve Payloads

{% hint style="info" %}
**The Milesight UC512 is the long-life, battery-only half of the UC51x solenoid-controller pair: two 2-wire DC 12 V latching solenoid outputs, two GPIO inputs for flow or valve-position feedback and, on the AI variants, a 0–1600 kPa water-pressure input. It runs from 3 × 9000 mAh ER26500 Li-SOCl₂ cells and supports LoRaWAN Class A and Class B only. There is no solar panel, no DC input, no Class C and no Milesight D2D. Configuration is by NFC in the Milesight ToolBox app; there is no display, Bluetooth or RS485 port. The decisive checks are the pressure interface (AI only), the Class A/B choice, the battery replacement plan and the firmware revision before anyone promises local storage.**
{% endhint %}

### What the UC512 is — and what it is not

The **Milesight UC512** is an IP68 field controller for sites where a valve must be opened or closed reliably for years without a power cable or a solar panel. It drives two DC latching solenoids, counts pulses or reads two digital inputs and — on the AI versions — measures water pressure. The radio, valve driver and battery pack sit in one sealed enclosure; only the M12 solenoid, GPIO and optional pressure cables leave it.

Its distinction from the UC511 is deliberate. The UC512 trades solar charging, Class C latency and D2D for a larger primary-cell pack and a wider operating temperature range. It keeps the local rule engine, multicast reception, water-pressure alarm and FUOTA that make the family useful, but it is not a low-latency Class C controller and it does not talk directly to another Milesight D2D device.

**What it is not.**

* **Not the UC511.** The UC511 has an embedded 6 V / 1.7 W solar panel, 2 × 2550 mAh rechargeable ICR18650 cells, an optional DC 5–24 V input on the EA version, Class A/B/C/C-to-B and Milesight D2D. The UC512 has none of those; it is the Li-SOCl₂, Class A/B option.
* **Not a continuous-current valve driver.** The outputs are for **2-wire DC 12 V latching solenoids**. A non-latching solenoid or a valve that needs constant excitation is the wrong load.
* **Not a pump controller or a safety interlock.** It can open and close a valve; it does not start, stop or monitor a pump. If a valve must never open while a pump is off, wire that interlock in hardware.
* **Not an RS485 or Modbus device.** There is no RS485 port and no Modbus stack in the UC51x family. Use a UC501 or UC502 when the meter or actuator speaks Modbus.
* **Not a flow meter.** The GPIO inputs count pulses; litres per pulse belongs to the meter and to your register mapping, not to the decoder.
* **Not a Class C device.** Class C is not merely a configuration preference here: the datasheet and ToolBox list **Class A and Class B only**. If the application needs an always-open receive window, choose the UC511 or a mains-powered controller.
* **Not a solar-powered device.** There is no solar input and no DC connector. Do not plan a panel or a 5–24 V supply for a UC512.
* **Not a guaranteed local logger.** The guide still prints a 1,000-record storage chapter, but it is labelled "only supported in versions prior to V1.4", and V4.2 removed data storage, retransmission and retrievability. Confirm the installed firmware before designing around history.

### Order codes, box contents and the purchasing snapshot

| Item                      | Official or workbook detail                                                                                                                                                                                                                                                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Models                    | **UC512**, **UC512 (EA)**, **UC512 (AI)**, **UC512 (EA-AI)** — internal antenna, or `1 × 50 Ω SMA female` external antenna on the EA version; AI versions add the pressure input and a PS02 / PS03 sensor                                                                                                                                   |
| Workbook row 77           | "Milesight UC512 Solenoid Valve Controller (Class A)", SKU `MIL-UC512-DI-868M`, €181.95 incl. VAT (snapshot of 18 December 2026)                                                                                                                                                                                                            |
| Workbook row 78           | "Milesight UC512 solenoid valve control (Class A) – old housing", SKU `MIL-UC512-DI-ALT`, €117.81 incl. VAT. The SKU is URL-derived and no current Milesight document describes an "old housing" variant; treat this as a legacy listing and confirm the enclosure, battery pack, antenna and documentation with the supplier before buying |
| Workbook row 79           | "Milesight UC512-DI LoRaWAN Solenoid Valve Controller with External Antenna Connector (Class A)", SKU `MIL-UC512-DI-868M-EA`, €223.60 incl. VAT                                                                                                                                                                                             |
| Reading the SKU           | `-EA` = external antenna, `-868M` = EU868 band. `-DI` is the workbook's digital-interface shorthand, not a statement that the pressure input is fitted. Order `AI` explicitly when pressure is required                                                                                                                                     |
| Radio                     | LoRaWAN; OTAA or ABP; Class A and Class B only; no D2D                                                                                                                                                                                                                                                                                      |
| Power                     | 3 × 9000 mAh ER26500 Li-SOCl₂ replaceable batteries. No solar panel and no DC input                                                                                                                                                                                                                                                         |
| Packing list (guide)      | 1 × UC51x device, 2 × 1.5 m M12 data cables, 1 × mounting bracket, 4 × wall mounting kits, 1 × fixing screw, 2 × hose clamps, 1 × warranty card and 1 × quick guide card. EA adds 1 × LoRaWAN magnetic antenna; AI adds 1 × pressure sensor                                                                                                 |
| Pressure sensor (AI only) | PS02 (M12 A-coded female, 3 m cable, G 1/2″ process connection) or PS03 (unterminated cable)                                                                                                                                                                                                                                                |
| Approvals                 | CE, FCC (regulatory); RoHS (environmental)                                                                                                                                                                                                                                                                                                  |
| Documentation             | The workbook records "no standalone page found" and links the UC51x **V3** datasheet. A current `uc51x-series-datasheet-en.pdf`, user guide V4.3 and protocol V4.1 exist on the Milesight resource server (see the conflict list)                                                                                                           |

The three workbook rows are not three equivalent catalogue options. They describe the current internal-antenna unit, an external-antenna unit and a lower-priced "old housing" listing with no matching current document. Before ordering, settle five things in writing: **internal or external antenna**, **EU868 or another band**, **AI (pressure) or non-AI**, **battery pack and enclosure revision**, and **whether the quoted item is current or legacy stock**.

### UC512 or UC511: choosing the power, class and radio profile

| Capability                     | UC512                                                                          | UC511                                                                                 |
| ------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Radio                          | LoRaWAN only                                                                   | LoRaWAN + Milesight D2D                                                               |
| LoRaWAN class                  | A and B                                                                        | A, B, C and C-to-B                                                                    |
| Power                          | 3 × 9000 mAh ER26500 Li-SOCl₂, replaceable, not rechargeable                   | Embedded solar 6 V / 1.7 W + 2 × 2550 mAh ICR18650 rechargeable; DC 5–24 V on EA only |
| Battery life\*                 | Class A >10 years; Class B ≈6.2 years (SF7) / ≈5.8 years (SF10)                | Class A ≈8.4 years (SF7) / ≈3.3 years (SF10); Class B ≈1.1 year; Class C ≈26 days     |
| Operating temperature          | −30 to 70 °C                                                                   | −20 to 60 °C                                                                          |
| Weight with batteries          | IA 479 g; EA 521 g                                                             | IA 425 g; EA 467 g                                                                    |
| Multicast                      | Yes, in Class B                                                                | Yes, in Class B or C                                                                  |
| Local rules and pressure alarm | Yes                                                                            | Yes                                                                                   |
| Best fit                       | Shade, cold, remote or hard-to-service sites with a decade-long Class A/B duty | A site with reliable sun that needs Class C latency, D2D or a DC supply               |

\*Datasheet test conditions: 20-minute reporting interval, the valve operated four times per day, 25 °C, batteries full and not charging. The figures are planning baselines, not a warranty. A shorter report interval, frequent valve operations, Class B ping slots or link-check traffic all reduce them.

The chemistry is the first decision. Li-SOCl₂ is a primary cell: it is not rechargeable, must not be connected to a charger, and must be replaced as a set when the pack is exhausted. The UC511's ICR18650 cells need sunlight and cannot safely be charged below freezing. The temperature rating follows the same design choice: the UC512 is rated to −30 °C and 70 °C, while the UC511 is rated −20 °C to 60 °C. If the panel is shaded for months, the UC512 is usually the honest answer; if the application needs a command acknowledged in seconds, the UC511's Class C mode is the relevant feature.

### Specifications that drive the design

| Interface                | Documented capability                                                                                                                                 | Design notes                                                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Solenoid outputs         | 2 × 2-wire DC 12 V latching solenoids, 1.5 m cable by default, M12 A-coded male                                                                       | Confirm the coil is 12 V latching. Record which cable is valve 1 and which is valve 2                                           |
| GPIO                     | 2 × digital input or pulse counter; low 0–0.8 V, high 2.5–3.3 V, maximum 20 mA; input frequency suggested ≤4000 Hz                                    | 3.3 V logic. Confirm whether the meter's output is a dry contact or an active logic signal and supply wetting current if needed |
| Pressure input (AI only) | M12 A-coded male; PS02 / PS03; gauge 0–1600 kPa (16 bar); ±0.5 % FS; 1 kPa resolution; 200 % FS overload; ±0.3 % FS/year                              | Non-AI units never report pressure. Compare the reading with a gauge at commissioning                                           |
| Radio                    | Tx 16 dBm @868 MHz / 20 dBm @915 MHz / 19 dBm @470 MHz; sensitivity −137 dBm @300 bps; CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1/2/3/4 | Fifteen kilometres is a line-of-sight laboratory figure; plan from measured RSSI and SNR                                        |
| Configuration            | Milesight ToolBox app over NFC only; internal Type-C for console; internal power/reset button                                                         | No display, no Bluetooth and no RS485                                                                                           |
| Power                    | 3 × 9000 mAh ER26500 Li-SOCl₂ replaceable cells                                                                                                       | Replace all three together, observe polarity and never fit alkaline cells                                                       |
| Environment              | IP68 (1 m underwater for 7 days); −30 to 70 °C; 0–95 % RH non-condensing                                                                              | Dimensions 116 × 116 × 45.5 mm excluding connectors; wall or pole mounting                                                      |

**The pulse-frequency limit is not a reporting rate.** The GPIO input can follow pulses up to about 4000 Hz, but the counter value is transmitted on the configured reporting interval (360 minutes by default). A fast meter output is acceptable; a one-second data log is not what the uplink cadence provides.

**AI does not mean a generic 4–20 mA input.** The AI variant is documented for the Milesight PS02 or PS03 pressure sensor. If the site already has a 4–20 mA transmitter, the UC512 is not a drop-in replacement for a PLC analog card.

### Installing the UC512: batteries, solenoid, GPIO, pressure and mounting

The enclosure and connector tables are shared with the UC511, but the power section is not. The UC512 has **no solar panel, no DC input and no EA solar-panel kit**. Its power source is the factory-fitted pack of three ER26500 cells.

**Battery replacement.**

1. Open the enclosure only with the sealing ring clean and undamaged, and only after recording the device identity and configuration.
2. Fit **ER26500 Li-SOCl₂** cells only. The guide is explicit: not alkaline batteries. Match the polarity printed in the battery holder; reverse fitting can damage the device.
3. Replace all three cells together with new cells of the same type. Mixed ages cause early low-battery reports and make the remaining-life estimate unreliable.
4. Re-seat the cover, orient it correctly and tighten the four screws in a crisscross pattern: first to 80–90 % of the final torque, then to **4.5–5 kgf·cm**, and refit the screw caps. A pinched seal turns an IP68 enclosure into a water leak.
5. Record the installation date, cell type and battery percentage in ToolBox. The battery is a consumable; schedule replacement from the record, not from a failed irrigation cycle.

**Solenoid and GPIO connectors.** The M12 pinouts printed in the guide are the same for the family:

| Interface            | Pin | Function     |
| -------------------- | --- | ------------ |
| Solenoid / pulse M12 | 1   | DC+ / OUT1   |
|                      | 2   | DC− / OUT2   |
|                      | 3   | GND          |
|                      | 4   | INSERT BOOT  |
|                      | 5   | GND          |
|                      | 6   | GPIO         |
| Pressure AI M12      | 1   | Reserved     |
|                      | 2   | GND          |
|                      | 3   | Reserved     |
|                      | 4   | VCC OUT 12 V |
|                      | 5   | Analog input |

Use the supplied 1.5 m M12 data cables, tighten the external waterproof connector and insulate every unused wire. A wire strand bridging a solenoid output or a GPIO input can damage the driver; a loose connector produces the intermittent "valve did not move" symptom that looks like a radio fault.

**Antenna and placement.** On the EA version, screw the magnetic antenna onto the 50 Ω SMA female connector by hand, secure the magnetic base to a metal surface and orient the antenna vertically. Keep at least **50 cm** between multiple antennas. The internal-antenna version still needs a clear mounting position: a metal cabinet or a valve pit lid directly over the enclosure will cost more range than any network-server setting can recover.

**Pressure installation (AI only).** Fit the PS02 or PS03 according to the sensor's process range and thread. Check the joint for leaks before covering the pipe, confirm the unit reads zero with the line isolated, then compare it with a gauge at a known pressure. Record whether the sensor is PS02 or PS03 and the calibration value.

**Mounting.** Wall mounting uses the bracket, wall plugs and fixing screw; pole mounting uses the bracket, two hose clamps and the fixing screw. Position the unit so that the cable glands point down or sideways and water cannot run along the cable into the connector. The device is IP68, but the bare-wire joints at the other end of the cable are not; make those joints waterproof.

### NFC, ToolBox and first boot

The UC512 is configured **only by NFC** with the **Milesight ToolBox** app. The internal Type-C port is a console, not the ordinary configuration route, and there is no display or Bluetooth.

1. Enable NFC on the phone, remove a thick phone case and open ToolBox → **NFC** → **Enter** (later: **Maintenance → NFC**).
2. Hold the phone's NFC area near the device's NFC antenna. The homepage shows **Detection Status** for Valve 1 and Valve 2, plus **Basic Information**, **Setting** and **Template**.
3. Change the default device password `123456`. The new password is six characters: letters, digits and underscore only.
4. Test each valve from the homepage by toggling **Off / On** and tapping the phone to the device. Confirm that valve 1 opens the valve you expect and valve 2 the other.
5. Synchronise time in **Basic Information**, or enable LNS time synchronisation: select LoRaWAN V1.0.3, join, and the device sends `DeviceTimeReq` and repeats it every five days after the last sync. Time synchronisation does **not** set the time zone; configure that separately, including after a DST change.
6. Configure LoRaWAN: join type, keys, supported frequency, channel index, AppEUI `24E124C0002A0001`, application port 85, LoRaWAN V1.0.2 or V1.0.3, work mode **Class A or Class B**, confirmed mode, ADR, spreading factor, Tx power, RX2 data rate and frequency, and multicast groups.
7. Configure the device: report interval, collecting interval, Class A response time, device password, GPIO mode, pressure collection and calibration (AI) and the local rules.
8. Upgrade locally from **Maintenance → Upgrade** if required: place the firmware on the phone, upload it, hold the phone at the NFC area for several minutes and do not move it. FUOTA is supported from V4.2.
9. Save the configuration as a template for other UC512 units. A template does **not** include rules; export or document those separately.
10. For reset, use Maintenance → Reset through NFC. If ToolBox cannot read or write, press and hold the internal power button for 10 s. After any reset, re-check time, keys, work mode and rules.

### LoRaWAN identity, AppKey and the Class A/B decision

The UC512 is LoRaWAN 1.0.2 / 1.0.3, OTAA or ABP, on application port **85** by default. The JoinEUI is `24E124C0002A0001`. On units produced since Q4 2025 the default AppKey is **DevEUI + DevEUI**; earlier units use `5572404C696E6B4C6F52613230313823`. ABP defaults use the legacy string for both session keys and the 5th–12th serial digits as DevAddr. Replace default keys before production.

**Class A** is the battery-life choice. The device opens a receive window only after an uplink. If the application must poll for a command, set the Class A response time (`ff 1e`, 0–64800 s): at the configured interval the device sends a blank packet to open a receive window. `0` disables this; a short interval improves command latency and shortens battery life.

**Class B** adds scheduled receive windows locked to gateway beacons. It is the compromise for a site that needs commands at predictable times without Class C's continuous receiver. The guide states that if the device does not receive beacons for more than **120 minutes**, it switches to **Class A automatically** — useful resilience, but it means a lost gateway beacon changes the latency and battery profile. Class B ping slots and beacon reception also cost energy; the datasheet's ≈6.2-year SF7 figure is the planning baseline, not a promise.

**Multicast is supported in Class B.** Up to four groups can be configured in ToolBox. Enable a group, match the application port, multicast address, McNetSKey, McAppSKey, ping-slot periodicity, data rate and frequency on the network server, then add the devices to the group. Every device in a group shares the key: remove a valve from the fleet and rotate the group key. Multicast cannot be received in Class A because the receiver is asleep between uplinks.

**D2D is not available on the UC512.** The protocol document contains family commands such as `ff 35` and `ff 84`, but the UC512 datasheet lists only LoRaWAN and its work-mode options are Class A and Class B. Do not plan a D2D rule or a direct valve-to-valve trigger on a UC512; use the gateway or the local rule engine instead.

**Rejoin mode.** With a reporting interval of 35 minutes or less, the device sends the configured number of LinkCheckReq MAC packets at each interval or every other interval; above 35 minutes it sends them at each interval and re-joins if none is answered. The number actually sent is the configured number **+1**. This traffic belongs in the battery budget.

### LoRaWAN payloads on FPort 85

The payload follows the standard Milesight channel / type / value grammar:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)`, little-endian

| Frame                   | Channel / type                                                            | Layout                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Basic information       | `ff 0b ff`, `ff 01`, `ff ff`, `ff 16`, `ff 09`, `ff 0a`, `ff 0f`, `ff fe` | Power on, protocol version, TSL version, 8-byte serial number, hardware version, firmware version, device type and reset event |
| Periodic data           | `01 75`, `03 01`, `04 c8`, `05 01`, `06 c8`, `07 01`, `08 01`, `09 7b`    | Battery %, valve 1 and valve 2 state, GPIO 1 and GPIO 2 counters (UINT32), GPIO digital inputs, pressure (UINT16 kPa, AI only) |
| Alarms                  | Same channel/type set, plus `0b f5` (9 B), `b9 7b`, `ff 12`               | State-change alarm, pressure alarm, pressure collection error and 1–8 ASCII characters of custom alarm text                    |
| History (pre-V1.4 only) | `20 ce` (9 B), `21 ce` (6 B, AI only)                                     | Timestamp + interface status + pulse counter, or timestamp + pressure                                                          |

The decoder reference is in the [Milesight SensorDecoders repository](https://github.com/Milesight-IoT/SensorDecoders). Decode by **model + channel + type**, not by the type byte alone: `04 c8` is a UINT32 counter, while `04` on a different Milesight device may mean something else.

### Worked payload decodes

**1. Basic information — `ff0bff ff0101 ffff0401 ff166415a51585070020 ff090100 ff0a0101 ff0f00`.**

* `ff 0b ff` — power-on indication; `ff 01 01` — protocol V1; `ff ff 04 01` → TSL version 4.1.
* `ff 16 6415a51585070020` — serial number; `ff 09 0100` → hardware V1.0; `ff 0a 0101` → firmware V1.1.
* `ff 0f 00` — device type `00` = Class A. The protocol's own annotation on this example says "02 = Class A", but its device-type table defines `00` A, `01` B, `02` C and `03` C-to-B. Trust the table and inspect the actual frame.

**2. Battery and periodic interface data — `01755a 030101 04c84f000000 050100 080100`.**

* `01 75 5a` — battery 90 % (`0x5a`).
* `03 01 01` — valve 1 open; `04 c8 4f000000` — GPIO 1 counter 79; `05 01 00` — valve 2 closed.
* `08 01 00` — GPIO 2 digital input low/open. A channel that is absent is disabled in configuration, not necessarily zero.

**3. Pressure reading (AI) — `097b1100`.**

* `09 7b 11 00` — channel `09`, type `7b`, UINT16 little-endian `0x0011` = **17 kPa**. The unit is kPa; a 16-bar sensor spans 0–1600 kPa. Do not convert to bar in the decoder without recording the unit convention.

**4. Pressure alarm — `0bf5 00 030000 6400110001`.**

* `0b f5` — pressure alarm; `00` — condition change; `03 00 00` — threshold min 0 kPa (little-endian, three bytes); `64 00` — max 100 kPa; `11 00` — current 17 kPa; `01` — threshold triggered. The same record can be sent when the threshold clears, with the final flag changed.

**5. Pressure collection error — `b97b01`.**

* `b9 7b 01` — pressure acquisition error. Check that the sensor is an AI accessory, the M12 connector is seated and the sensor supply is present before blaming the LoRaWAN link.

**6. Valve status query reply — `f8a500 000e af 030000`.**

* `f8 a5` — valve status response; `00` — task source (free / local rule / highest-priority local rule / rain special / time or flow control, per the protocol table); `0e af` — encoded command/status fields; `03 00 00` — remaining time or count, depending on the active control.
* A second valve is returned with `0f af`. Record the reported state; a queued downlink is not proof that the valve moved.

**7. History record (pre-V1.4 firmware) — `20ce 3fa10964 0098000000`.**

* `20 ce` — history; `3f a1 09 64` — Unix timestamp, 2023-03-09 17:05 (UTC as stored); `00` — status byte; `98 00 00 00` — pulse counter 152.
* In the status byte, bit 4 identifies valve 1 or 2, bit 3 is the DI state, bit 2 is the mode (0 counter, 1 digital input) and bits 1–0 are the valve state. The example `20ce 3fa10964 1700000000` means valve 2 open and GPIO2 DI open.

### Downlink commands that matter on a UC512

All examples are hex on FPort 85. Confirm the firmware before using a command that is documented only in the pre-V1.4 section.

**Valve control — `ff 1d`.** Format: channel `ff`, type `1d`, control byte, sequence byte, optional 3-byte time and optional 4-byte flow. In the control byte, bit 7 enables time control, bit 6 enables flow control, bit 5 is 1 for open / 0 for close, and bits 1–0 select valve 1 (`00`) or valve 2 (`01`). The sequence byte is `01`–`ff` and must increment after each successful command; wrap from `ff` to `01`.

* Open valve 2 immediately: `ff1d2100` (`21` = open, valve 2; sequence `00` is shown in the protocol's worked example; in production use the incrementing sequence).
* Open valve 1 for 60 s: `ff1da0003c0000`.
* Open valve 2 until GPIO2 gains 16 pulses: `ff1d610010000000`.
* Open valve 1 for 60 s **or** 6 pulses, whichever comes first: `ff1de0003c000006000000`.
* Rain-special command in the V4.2 protocol: `ff1d1700060000d897f968` (verify the field interpretation against the installed firmware before relying on it).

If the command takes effect, the device reports the corresponding interface status; if it fails, it reports nothing. Confirm with the status query rather than assuming the absence of an error means success.

**Read and set GPIO mode — `ff 03` / `ff 09` / `ff 0a`.** Use the documented channel for GPIO 1 or GPIO 2. Set the mode to digital input or pulse counter to match the physical wiring, then re-check that the uplink uses `07 01`/`08 01` for DI or `07 c8`/`08 c8` for a counter.

**Response time in Class A — `ff 1e`.** Value in seconds, range 0–64800; 0 disables the blank-packet poll. This is the main command-latency control on a UC512.

**Report interval — `ff 03`.** Value in seconds, range 10–64800; ToolBox displays minutes (1–1080). The default is 360 minutes. The same decision must be applied in both places.

**Collecting interval and pressure — `ff 02`, `f9 a8`, `ff ab`.** `ff 02` sets the collecting interval; `f9 a8` configures the pressure alarm with a 7-byte payload such as `f9a801013c000a0005`; `ff ab` configures calibration. The protocol table says enable is `02`, while the worked example uses `01`; confirm the byte on the installed firmware.

**Counter reset and initial value — `ff 4e`, `ff 92`.** `ff4e0100` resets counter 1 and `ff4e0200` resets counter 2. `ff 92` sets the initial counter value. Reset only with the meter isolated and the register value recorded.

**Other maintenance commands.** `ff 03` is the reporting interval; `ff 10 ff` reboots; `ff 17` sets UTC ×10 (time-zone offset); `ff 4a ff` synchronises device time with the network server (V1.0.3+); `ff 28 ff` requests device information; `ff f3` enables automatic confirmed uplinks; `ff 46` sets a jitter delay; `ff 52` sets a pulse filter; `ff 68`/`ff 69` are storage and retransmission commands from the pre-V1.4 era; `ff 6a` has two meanings — byte 1 `00` sets retransmission interval (30–1200 s, default 600) and byte 1 `01` sets history report interval (30–1200 s, default 60). The guide's V4.2 revision history says storage, retransmission and retrievability were removed.

**Work-mode switch.** The family has a timed work-mode switch command (`f9 a4`), but the UC512's legal modes are Class A and Class B. Restrict any scheduled switch to A/B and confirm it on the installed firmware; do not send a Class C mode to a UC512.

### Local rules, multicast and water-pressure alarm

The UC512 keeps the local rule engine: rules run when the network is unavailable. Each rule has a rule ID, an enable flag, a 13-byte condition and a 13-byte action. Condition types in the protocol are time (`01`), D2D (`02`), water volume (`03`) and every increase of water volume (`04`); action types are valve (`02`), interface status report (`03 01`), message (`03 03`) and custom text. The guide states that a D2D condition is a high-priority rule, but **the UC512 has no D2D radio**, so a D2D rule is not a usable trigger on this model.

**Write and read rules.** `ff 55` sets a rule: `ff 55` + rule ID + enable + 13-byte condition + 13-byte action. A worked schedule rule is `ff55 0101 0100aae065003ed36601010200 020101012c0100000000000000`; a D2D rule example is printed as `ff55 0a01 020100…0000 010201012c…`; a GPIO2 pulse-count rule is `ff55 0500 03020200140000000000000000 0303616c61726d000000000000`. `ff 53` + rule ID returns `fe 53` + the same fields. `ff 4b` manages the enable bitmap: `00` get, `01` set all, `02` delete a set, `03` set one rule and `04` delete one. The guide's `ff4b000000` → `fe4b000200` example means only rule 2 is enabled.

**Two documented ambiguities.** The `ff 55` table prints `01~10 (1~16)` while the guide says up to 16 rules; confirm before using rule 11. The guide's Rule Engine chapter says the rule with the front Rule ID wins, while the protocol says the rule whose item number is largest wins. Do not depend on the ordering of conflicting rules; test the actual firmware.

**Multicast in Class B.** Configure the group in ToolBox, then match it on the network server. The default group keys are `5572404C696E6B4C6F52613230313823` through `…326`; replace them. All group members must share App Port, address, keys, ping-slot periodicity, data rate and frequency. A multicast downlink opens many valves at once, but the group key is a shared secret and must be rotated when a device leaves.

**Water-pressure alarm (AI only).** The AI unit can report a pressure reading, a threshold alarm and a collection error. The alarm record is `0b f5`; the pressure record is `09 7b`; the error is `b9 7b`. A non-AI UC512 will never send these frames. Configure the collecting interval and alarm thresholds against the actual pipe operating range, then test with a gauge and a controlled pressure change.

### Reporting schedule, battery life and storage

* **Default reporting interval: 360 minutes.** ToolBox shows 1–1080 minutes; the `ff 03` downlink carries seconds (10–64800). Set both from the same decision.
* **Battery reporting:** on join, every **12 hours** on a UC512 (6 hours on a UC511), and once when the battery drops below 10 %. The `01 75 5a` value is a percentage, not a voltage; pair it with a measured pack voltage at commissioning.
* **Battery-life arithmetic:** the datasheet assumes a 20-minute interval and four valve operations a day at 25 °C, batteries full and not charging. Class A is >10 years; Class B is about 6.2 years at SF7 and 5.8 years at SF10. Ten operations a day, a five-minute interval, frequent link checks or Class B beacon loss all change the estimate.
* **Class B fallback:** if beacons are absent for more than 120 minutes, the device switches to Class A. That saves battery but means a server that expects scheduled receive windows must re-check the device state after beacon loss.
* **Local storage is firmware-dependent:** up to 1,000 records were documented before V1.4; V4.2 removed storage, retransmission and retrievability, while the V4.3 guide still prints the old chapter. Range queries return at most 300 records; a time-point query returns the nearest record within the reporting interval; the ToolBox export window is 14 days per selection.
* **Rule count and storage are different from payload history.** A local rule can run with the gateway off, but its result is not a record unless the firmware supports storage and the rule/action is configured to report it.

### Site acceptance checks

1. **Identity:** model UC512 vs UC511, IA or EA, AI or non-AI, band, DevEUI, serial number, hardware revision, firmware revision and guide revision recorded.
2. **Batteries:** all three cells are ER26500 Li-SOCl₂, polarity correct, holder clean, battery percentage and pack voltage recorded, replacement date scheduled.
3. **Wiring:** valve 1 and valve 2 mapping confirmed by a burst test; GPIO mode (DI or pulse counter) and DI definition recorded; unused wires insulated; bare-wire joints waterproofed.
4. **Pressure (AI):** sensor installed leak-free, reading compared with a gauge, collecting interval and calibration recorded.
5. **Radio:** join accepted on FPort 85, RSSI/SNR and packet loss within target; EA antenna vertical and at least 50 cm from other antennas.
6. **Work mode:** Class A or Class B selected and recorded; Class B beacon reception confirmed at the gateway; multicast group membership checked if used.
7. **Payload:** basic information matches the label; one periodic frame decodes to the observed valve and GPIO state; a valve change produces its interface report.
8. **Rules and time:** clock synchronised and time zone set; each rule triggered locally and again with the gateway powered off. Do not use D2D rules on this model.
9. **Storage:** if history is required, confirm the installed firmware version and test one range query; otherwise state in the handover that the design does not rely on local history.
10. **Recovery:** reset through ToolBox and with the internal button, then verify that keys, time, mode and rules are restored or reconfigured.

### Troubleshooting

| Symptom                                         | Likely cause and check                                                                                                                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Device does not join                            | Wrong band or channel plan, wrong AppKey/JoinEUI, antenna disconnected or no gateway coverage. Check the gateway log for a join request before changing server settings                                 |
| Joined, but no uplinks after a while            | Report interval longer than expected; check ToolBox and `ff 03`. On Class B, check that the gateway is sending beacons; after 120 minutes without beacons the device falls back to Class A              |
| Valve does not move                             | Solenoid is not a 12 V latching type; reversed or loose M12 pins; sequence byte reused; command failed. Test the coil and check the reported interface status                                           |
| Valve reports the wrong state                   | Solenoid wired to the wrong port or valve mapping reversed in the asset record. Burst-test both outputs and record the mapping                                                                          |
| GPIO counter does not count                     | Input configured as digital input, wrong wetting supply, pulse amplitude outside 0–0.8 / 2.5–3.3 V, or pulse frequency above the suggested 4000 Hz. Check the mode and the meter's output specification |
| Pressure reading is absent                      | Non-AI model, PS02/PS03 not fitted, M12 connector not seated or sensor supply missing. A collection error is `b9 7b`                                                                                    |
| Pressure reads zero or wrong                    | Sensor isolated, calibration wrong, wrong process unit, air in the line or sensor outside its range. Compare with a gauge                                                                               |
| Battery life is much shorter than the datasheet | Short report interval, frequent valve operations, frequent link checks, Class B ping slots, cold temperature or a failing cell. Log the interval and operation count                                    |
| Battery percentage jumps                        | Mixed old/new cells, alkaline cells fitted or a cell with high internal resistance. Replace all three with fresh ER26500 Li-SOCl₂ cells                                                                 |
| Rules do not fire                               | Rule disabled, time not synced, condition bytes wrong, a higher-priority rule wins, or the firmware does not support the rule type. Test with the gateway off and read the rule back                    |
| Multicast command does nothing                  | Device is in Class A, group parameters differ from the server, or the device is not a member. Put the UC512 in Class B and match keys, address, periodicity, data rate and frequency                    |
| History query fails                             | Firmware is V1.4 or later and storage was removed, or the query time is outside the stored interval. Check the revision before promising history                                                        |
| Device is unreachable by NFC                    | Phone case, NFC disabled, flat battery or a frozen ToolBox session. Remove the case, enable NFC, try another phone, then use the 10 s button reset                                                      |
| After reset, the device behaves differently     | Reset cleared time, mode or rule settings, or the template was restored without rules. Re-check every field and re-apply the site configuration                                                         |

### Frequently asked questions

**What is the practical difference between UC512 and UC511?** The UC512 uses 3 × 9000 mAh ER26500 Li-SOCl₂ cells and supports Class A/B only, with no D2D and no DC input. The UC511 adds solar and rechargeable batteries, a DC 5–24 V input on EA, Class A/B/C/C-to-B and Milesight D2D. Choose the UC512 for shade, cold and long primary-cell life; choose the UC511 for Class C latency, D2D or a solar/DC site.

**Can I use a solar panel with the UC512?** No. There is no solar input and no DC power connector. The cells are primary Li-SOCl₂ and must not be charged.

**Can I use alkaline batteries?** No. The guide explicitly requires ER26500 Li-SOCl₂ cells and warns against alkaline cells.

**Does the UC512 support Class C?** No. The datasheet and ToolBox list Class A and Class B only. Use the UC511 for Class C.

**Does the UC512 support D2D?** No. The datasheet lists LoRaWAN only. Family protocol documents contain D2D settings, but they do not make a UC512 a D2D device.

**Does it support multicast?** Yes, in Class B. Configure up to four groups and match the server parameters.

**What happens if the Class B beacon disappears?** After more than 120 minutes without beacons, the device switches to Class A automatically. Commands then wait for the Class A response-time schedule rather than a ping slot.

**What is the Class A response time?** `ff 1e`, range 0–64800 s. A shorter value opens the receive window more often and shortens battery life; 0 disables the blank-packet poll.

**Does the AI version read a 4–20 mA transmitter?** No. It is documented for the Milesight PS02 or PS03 pressure sensor, not as a general-purpose analog input.

**Does the UC512 have RS485 or Modbus?** No. Use a UC501 or UC502 for Modbus and multi-interface sensors.

**Does it store data offline?** Up to 1,000 records in versions prior to V1.4. V4.2 removed storage, retransmission and retrievability; the V4.3 guide still prints the old chapter. Confirm the installed firmware before relying on it.

**Can the UC512 work without a gateway?** Local rules can run without the network, but they are not D2D and cannot control another device directly. A gateway or network server is still required for remote commands and uplinks.

**Can I open a valve with one downlink?** Yes: send `ff 1d` with the control byte and sequence, optionally with time and flow limits. Confirm the valve state with a status query because a failed command produces no report.

**What antenna does the EA version use?** A magnetic antenna on a 50 Ω SMA female connector. The internal-antenna version has no external connector.

**Is it IP68?** Yes, IP68 (1 m underwater for 7 days) in the current datasheet. The older V3 datasheet says IP67, which is one reason to confirm the exact hardware revision.

**Can it control a pump?** It controls two solenoid valves and two GPIO inputs; it does not control, monitor or interlock a pump. Any safety interlock must be hard-wired.

![Milesight UC512 LoRaWAN solenoid valve controller](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/new/2-uc512-small.png)

_The UC512 drives two DC latching solenoids from a three-cell ER26500 Li-SOCl₂ pack and supports Class A and Class B. Image: Milesight._ ![UC512 replaceable Li-SOCl₂ battery arrangement](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/new/5-2.jpg)

_The UC512 uses three 9000 mAh ER26500 Li-SOCl₂ cells. They are replaceable primary cells: never fit alkaline cells and never attempt to recharge them. Image: Milesight._ ![UC51x IP68 and UV-resistant enclosure](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/ip68.png)

_The IP68 enclosure and M12 connectors protect the valve driver and radio in an outdoor or buried-valve installation. Image: Milesight._ ![UC51x autonomous field operation](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/7-automous-operation.png)

_An autonomous irrigation scene: the UC512's local rules run without the network, while remote commands are received in Class A or Class B. Image: Milesight._ ![UC51x wall-mounting line drawing](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/16-wall-mounting.png)

_Wall-mounting arrangement for the UC51x enclosure; keep the sealing ring clean and torque the cover screws in a crisscross pattern. Image: Milesight._ ![UC51x pole-mounting line drawing](https://www.milesight.com/static/pc/en/iot/product/iot-controller/uc51x/16-pole-mounting.png)

_Pole mounting with the bracket and hose clamps. Fit the EA antenna vertically and clear of metalwork. Image: Milesight._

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

1. **Device-type annotation.** The protocol's basic-information example annotates `ff 0f 02` as "Class A", while the device-type table defines `00` Class A, `01` Class B, `02` Class C and `03` Class C-to-B. Trust the table and inspect the frame.
2. **Storage removed but still printed.** V4.2 of the user guide removed data storage, retransmission and retrievability; the V4.3 history chapter still prints the 1,000-record text and `20 ce` example. Confirm the installed firmware before promising local records.
3. **Alarm message vs rule message.** `ff 12` is the alarm packet's custom message; a rule's custom message is action type `03 03`. They are different frames.
4. **The workbook points at V3.** The workbook records "no standalone page found" and links `uc51x-v3-series-datasheet-en.pdf`, but the current `uc51x-series-datasheet-en.pdf` is served from the same resource host. Use the current datasheet.
5. **V3 vs current datasheet.** V3 lists IP67, 1,000 local records, PC software over USB Type-C and a "Dry Contact" GPIO; the current document lists IP68, NFC-only configuration, logic-level GPIO and current battery figures.
6. **Class A/B only on UC512.** The protocol document contains Class C, C-to-B and D2D commands for the family, but the UC512 datasheet and ToolBox options are Class A and Class B. Do not infer UC511 features from the shared protocol.
7. **"Old housing" row has no current document.** Workbook row 78, SKU `MIL-UC512-DI-ALT`, is described as old housing, but no current Milesight document identifies that enclosure or its battery/connector differences. Verify the hardware revision in writing.
8. **AI variants only.** PS02 / PS03, `09 7b`, `0b f5` and `b9 7b` are AI-version features. A non-AI unit never reports pressure.
9. **Rule ID range and priority.** `ff 55` prints `01~10 (1~16)` while the guide says up to 16 rules. The guide says the lowest/front rule ID wins; the protocol says the largest item number wins. Test the actual firmware.
10. **`ff 55` D2D example action byte.** The worked D2D rule prints action byte 1 as `01`, while the action table defines `02` for a valve action. Decode the observed frame, and remember D2D is not available on UC512.
11. **Pressure calibration enable byte.** The `ff ab` table says byte 1 `00` disable / `02` enable; the worked example `ffab010100` uses `01` for enable. Confirm on the installed firmware.
12. **`ff 6a` serves two purposes.** Byte 1 `00` sets retransmission interval (default 600 s); byte 1 `01` sets history report interval (default 60 s).
13. **Battery-report interval differs by model.** The guide states 6 hours on the UC511 and 12 hours on the UC512. The uplink example's `01 75` percentage is not a voltage, and the pack is three cells, not one.
14. **Current hardware says no D2D on UC512.** The shared protocol's D2D section is not a model-specific entitlement. Check the datasheet and ToolBox options on the actual unit.

### LoRaWAN identity, keys and network-server profile

**The UC512 supports LoRaWAN Class A and Class B only.** There is no Class C and no Milesight D2D. Class A maximises battery life; Class B adds scheduled ping slots for predictable downlinks and automatically falls back to Class A after more than 120 minutes without beacons.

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

**Related OpenELAB guides:** [Milesight hub](./) · [UC511](milesight-uc511-di-solenoid-valve-controller.md) · [UC501/UC502](milesight-uc501-uc502-multi-interface-controller.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
