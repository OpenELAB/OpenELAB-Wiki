---
description: >-
  Milesight EM300-DI LoRaWAN pulse counter guide: dry-contact GPIO wiring, pulse
  and digital modes, 1 m cable, 2,000 Hz input, pulse filtering and conversion,
  water flow/outage alarms, T/RH channels, pa
keywords:
  - Milesight EM300-DI
  - EM300-DI datasheet
  - EM300-DI user guide
  - EM300-DI payload
  - EM300-DI pulse counter
  - LoRaWAN pulse counter
  - dry contact LoRaWAN
  - water meter pulse sensor
  - EM300-DI downlink commands
  - EM300-DI battery life
  - EM300-DI GPIO wiring
  - EM300-DI water flow alarm
  - EM300-DI history data
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - smart water metering
---

# Milesight EM300-DI LoRaWAN Pulse Counter: GPIO Wiring, Payload, Downlinks and Water-Flow Alarms

{% hint style="info" %}
**The Milesight EM300-DI turns a passive reed-switch or dry-contact meter into a LoRaWAN counter. It has one 3.5 mm GPIO input on a 1 m cable, accepts pulses up to 2,000 Hz with a minimum width of 250 µs, and can operate in pulse-counter or digital-input mode. The same enclosure also carries temperature and humidity sensors, 1,000 local history records, D2D and water-flow/outage alarms. The user guide explicitly warns that its interface example can print seconds as minutes; the installer must treat that example as a conflict and verify every alarm timeout.**
{% endhint %}

### What the EM300-DI is — and what it is not

The **Milesight EM300-DI** is a battery-powered LoRaWAN interface for a **dry-contact pulse source**. Its single GPIO port can be configured as a **pulse counter** for a reed-switch water meter or another passive pulse meter, or as a **digital input** for a two-state contact. Milesight's own application story is water-meter retrofitting: the mechanical meter keeps measuring flow, while the DI counts its pulses, applies a pulse-to-volume conversion, and sends accumulated consumption and alarm state over LoRaWAN. The transceiver is IP67, uses a 4000 mAh ER18505 Li-SOCl₂ cell as standard, and exposes its configuration through NFC in the Milesight ToolBox app and through FPort 85 downlinks.

The DI is more than a bare counter. It includes **embedded temperature and humidity sensors**, a **1,000-entry local history**, retransmission, retrievability, temperature threshold alarms, a **water-flow/outage alarm engine**, and Milesight D2D. That makes it useful where a utility wants periodic consumption readings and a “meter stopped” or “unexpected continuous flow” alert from one device. Those features also make the documentation denser than a simple pulse node: the interface mode changes the payload, several channels change with firmware, and the water-flow alarm has four timeout/status bytes that are easy to edit incorrectly.

**What it is not.**

* **Not an energy meter.** It is a dry-contact pulse counter. A kWh meter with a pulse output can be counted, but the workbook price and Milesight documentation assume a water-meter use case. A Modbus/RS-485 energy meter needs a different gateway family.
* **Not a powered sensor interface.** The input is a dry contact. Do not feed mains, a 12/24 V loop, or an analogue voltage into the 3.5 mm port.
* **Not a high-speed flow computer.** The input is rated to **2,000 Hz** and a **minimum pulse width of 250 µs**. Very fast turbine outputs, noisy industrial encoders, or signals below the pulse-width threshold need external conditioning and a bench test.
* **Not a direct meter reader.** It does not optically read a mechanical dial. It counts a switch closure from the meter's own reed or pulse output.
* **Not a substitute for EM300-TH environmental accuracy.** It has temperature and humidity sensing, but it is a pulse interface first; its enclosure location, cable routing and mounting constraints are chosen for the meter, not for a calibrated room-air measurement.
* **Not always a 10-minute reporter.** The DI user guide states a **default reporting interval of 1,080 minutes** in its general settings. The shared EM300-series guide has a **10-minute** default for DI, so the two Milesight sources disagree. Check the installed firmware and ToolBox value instead of relying on either default.
* **Not a reversed installation tool.** The pulse polarity and debounce/filter behaviour depend on the meter contact. A meter that bounces or closes too briefly can over-count; a high-frequency meter can be missed if the filter is misused.

### Order codes, box contents and accessories

| Item                | Documented detail                                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Model               | Milesight EM300-DI pulse counter with embedded temperature and humidity                                                          |
| Retailer SKU        | `MIL-EM300-DI`; workbook price **€68.90 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                        |
| Frequency variants  | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; confirm the actual band on the label                      |
| Packing list        | 1 × EM300-DI device; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card                                  |
| Input cable         | 1 × GPIO lead, 1 m (customizable), terminating in a 3.5 mm connection at the device; confirm the free-end wiring before ordering |
| Input type          | One GPIO dry-contact channel; pulse counter or digital input                                                                     |
| Included meter      | None. The reed switch or passive pulse meter is supplied by the metering/utility contractor                                      |
| Configuration tools | NFC-capable Android or iOS phone with Milesight ToolBox; FPort 85 downlinks from the network server                              |
| Optional capacity   | 8000 mAh battery version is listed as an option; the retailer SKU does not state which capacity is fitted                        |
| Mounting            | Wall screw, 3M tape, or cable-tie mounting (the housing has mounting provisions)                                                 |

The workbook record is a purchasing snapshot, not a full accessory schedule. Before a project order, confirm the **frequency band**, the **battery capacity version**, the **GPIO lead termination** and whether the meter's reed switch is normally open or normally closed. The DI counts transitions, so a normally-closed contact and a normally-open contact can both work, but the idle state and the “digital low/high” interpretation must be recorded. If the meter has an open-collector output rather than a dry contact, confirm with Milesight that it meets the electrical input specification; do not assume the GPIO port is a universal industrial input.

### Specifications

| Parameter             | EM300-DI figure                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| Wireless technology   | LoRaWAN 1.0.2 / 1.0.3 and Milesight D2D; internal antenna                                                     |
| LoRaWAN class         | Class A, OTAA or ABP                                                                                          |
| Frequency bands       | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                |
| Tx power              | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                       |
| Receiver sensitivity  | −137 dBm at 300 bps                                                                                           |
| GPIO port             | 1 × dry-contact GPIO, 3.5 mm connector, 1 m cable (customizable)                                              |
| Work modes            | Pulse counter or digital input                                                                                |
| Input frequency       | ≤ 2,000 Hz                                                                                                    |
| Minimum pulse width   | 250 µs                                                                                                        |
| Applicable meters     | Reed-switch meters or other passive pulse meters                                                              |
| Temperature           | −30…+70 °C; ±0.3 °C from 0…+70 °C, ±0.6 °C from −30…0 °C; 0.1 °C resolution                                   |
| Humidity              | 0–100 % RH; ±3 % RH from 10–90 %, ±5 % RH below 10 % and above 90 %; 0.5 % RH resolution                      |
| Local storage         | 1,000 history entries; retransmission and retrievability supported                                            |
| Alarms                | Temperature threshold; DI state alarm; water flow timeout; water outage timeout; low battery                  |
| D2D                   | Controller; default D2D key is the legacy Milesight ASCII key; can send a two-byte command on selected states |
| Power                 | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh version optional                                                      |
| Battery life claim    | Datasheet: 5 years at 10-minute interval, 25 °C; user guide: more than 5 years with 4000 mAh                  |
| Operating environment | −30…+70 °C; ≤95 % RH non-condensing                                                                           |
| Enclosure             | IP67, ABS + PC flame-retardant housing, white                                                                 |
| Dimensions            | 105.6 × 85.2 × 27 mm (4.15 × 3.35 × 1.06 in)                                                                  |
| Weight                | 114.2 g with one battery and wire                                                                             |
| Approvals             | CE, FCC, ISED, RCM, Telec; RoHS                                                                               |

The battery figures are laboratory guidance, not a guarantee for a particular meter. The dominant loads are the reporting interval, spreading factor, retransmission after an outage, and how often the pulse input is active. Water flow alarms do not remove the need to check the radio path: a meter in a basement pit may have a poor uplink even when the pulse counting is correct.

![Milesight EM300-DI LoRaWAN pulse counter and 3.5 mm GPIO lead](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-di/lorawan-pulse-counter.png)

_The EM300-DI transceiver with its single 3.5 mm dry-contact GPIO input. The lead connects to a passive reed switch or pulse output; it must not be fed with mains or a powered loop. Image: Milesight._

![EM300-DI flexible configuration for pulse counting and flow alarms](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-di/4/flexible-lorawan-pulse-counter-configuration.png)

_Milesight’s configuration workflow separates the pulse interface, conversion, reporting and water-flow alarm rules. Each mode changes the application payload, so the network-server decoder must match the configured interface and firmware. Image: Milesight._

![EM300-DI integrated temperature and humidity sensing](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-di/4/embedded-temperature-and-humidity-sensor.png)

_The same enclosure carries temperature and humidity sensors in addition to the pulse input. They report on `03 67` and `04 68`, independently of the digital-input or pulse-counter channel. Image: Milesight._

![EM300-DI water-flow and usage-billing alarms](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-di/4/smart-alerts-and-usage-billing.png)

_The water-flow logic can identify an unexpected continuous flow or a stopped meter. The timeout fields are configured in seconds, despite one illustrative guide annotation that says minutes. Image: Milesight._

![EM300-DI IP67 enclosure for meter cabinets](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-di/4/ip67-rated-waterproof-performance.png)

_The IP67 housing is intended for damp meter rooms, but the rating applies to the closed enclosure—not to an unterminated GPIO lead, a cable gland left open or a sensor cable immersed in water. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The OpenELAB workbook lists one IoT-Shop row for the DI: **`MIL-EM300-DI` at €68.90 including VAT**. The workbook marks the retailer match as URL-derived and asks the buyer to verify the listing. The manufacturer's product page is `milesight.com/iot/product/lorawan-sensor/em300-di`, and the official documents are the EM300-DI datasheet and user guide. A retailer title may describe the device as a “LoRaWAN pulse counter” without mentioning the T/RH sensors, D2D or 1,000-entry history; all of those are in the official specifications and should be confirmed in the order acknowledgment.

The workbook does not list the meter or the cable/connector accessories as separate rows. Ask the seller to confirm what is in the box and whether the 3.5 mm lead is pre-terminated for the chosen meter. If the project needs the 8000 mAh option, treat it as a different battery configuration and confirm that the hardware revision can accept two cells; the user guide warns not to install two batteries in a 4000 mAh unit or one in an 8000 mAh unit because the power calculation will be wrong.

### GPIO wiring, hardware and installation reality

The DI has one GPIO input, a 3.5 mm connection and a 1 m lead. The lead is part of the sensing path, not a generic antenna: keep it away from mains cables, VFDs and high-current switching, and strain-relieve it where it enters the meter cabinet. The input is intended for a passive contact, so the external circuit must not inject a voltage. On a reed-switch water meter, the two meter wires are normally connected to the GPIO lead; verify continuity with the meter turning and record the idle state.

The DI user guide is unusually misleading in its installation chapter. Its chapter 6 contains copy-pasted instructions for **SLD/ZLD probes, detection cable, MLD membrane and MCS magnets** before the DI's own hardware is described elsewhere. Those sections are inherited from a family manual and do not describe the DI's 3.5 mm GPIO lead. The DI is not supplied with a water probe, sensing cable, membrane or door magnet. Treat the DI's hardware section, packing list and datasheet as the controlling documents and flag the copied installation pages to the installer.

The transceiver itself is a wall-mount enclosure. Keep it above the likely water line, secure the cable, and do not place the housing behind metal panels. The battery is a replaceable ER18505 Li-SOCl₂ cell; the user guide warns against alkaline batteries and against mixing old and new cells. When the cover is opened, check the gasket and close it evenly so the IP67 rating is not lost. A meter cabinet can be a wet, dirty place; the IP67 rating is for the housing, not for an unterminated GPIO lead or a connector left lying in a puddle.

### Configuration decisions before you join

The DI has two fundamentally different operating personalities. Choose the mode first, then configure the rest of the page.

1. **Pulse counter mode** for a water meter or other pulse-emitting sensor. Set the interface type to Counter (`ff c3 02`), set a pulse filter if the contact bounces, set the initial count (`ff 92`), enable pulse conversion (`ff a2`) with the water conversion, pulse conversion and ASCII unit, and decide whether to use water-flow/outage alarms.
2. **Digital input mode** for a door contact, float switch, relay or other two-state sensor. Set the interface type to Digital (`ff c3 01`). The periodic report then contains `05 00` with `00 = low` or `01 = high`; a state change can produce `85 00` with a two-byte alarm/dismiss payload.
3. **Do not mix the two decoders.** A frame containing `05 e1` is a pulse/water-conversion frame, not a digital value; a frame containing `05 00` is a digital state. If a site changes the interface mode, version the decoder configuration and archive the old raw frames.
4. **Set the report interval deliberately.** The user guide lists a default of **1,080 minutes** for DI in its general setting, while the shared EM300 series guide says **10 minutes**. Two other batch-2 models (MLD) also default to 1,080 minutes. Confirm the live value in ToolBox before planning battery life or alarm latency, and use `ff 03` to set the interval in seconds.
5. **Set a collect interval below the report interval** if temperature threshold monitoring is used. A temperature alarm is evaluated only after its collect interval, so a 10-minute collect interval cannot promise a one-minute alarm response.
6. **Configure the water-flow alarm as a state machine, not a single threshold.** You must set the duration that defines “flow” versus “outage” (`ff a4`), the flow timeout (`ff a1` with B2 = `01`), and the outage timeout (`ff a1` with B2 = `02`). The output then reports either “flow timeout” or “outage timeout” and a dismiss event.

A sensible commissioning baseline is: pulse mode; no pulse filter unless the meter bounces; initial count set to the meter's current register; one pulse-to-litre conversion checked with a measured volume; report interval set to the site requirement; data storage enabled; temperature threshold disabled until the site has a reason for it; and water-flow alarms left off until a dry-run test confirms the timeout values. Record every decision in the asset record.

### Pulse filtering, conversion and count control

The pulse input has a minimum pulse width of **250 µs** and a maximum frequency of **2,000 Hz**. The pulse filter is a separate, switchable function (`ff a3 01 01` to enable, `ff a3 01 00` to disable). It is useful for a mechanical reed contact that bounces as the meter turns; it is not a substitute for a correctly sized meter output. The filter description says pulses with a rate of more than 250 µs can be counted when enabled, so enabling it on a very narrow pulse train can change what is counted. Bench-test the filter with the actual meter before trusting a long total.

The **pulse value conversion** (`ff a2`) contains four fields: enable, water conversion value (UINT16/10), pulse conversion value (UINT16/10), and a four-byte ASCII unit. Milesight's example `ffa2 01 0a00 6400 6d6c0000` sets `enabled`, water conversion 1.0 (`0a00` = 10/10), pulse conversion 10.0 (`6400` = 100/10), and unit `ml` (`6d 6c 00 00`). The user guide's accompanying sentence says “1 ml = 10 pulses”; the arithmetic shown in the table is the authoritative calculation:

* water conversion = 10/10 = **1**
* pulse conversion = 100/10 = **10**
* water consumption = water conversion / pulse conversion × pulse counter = **1/10 × pulse counter**
* if pulse value conversion is disabled, water consumption = pulse counter.

For a meter whose register is in litres and whose specification is 1 pulse per litre, the conversion should reflect the actual register units; do not blindly copy the example. Set the initial count (`ff 92` with B1 `01`, then a UINT32 count) to the meter's current value at the installation timestamp. If the conversion unit is changed later, clear or re-baseline the count so the historical series does not jump.

### Payload and worked decodes

All uplinks and downlinks use **FPort 85**. The payload follows the Milesight channel/type grammar: channel, type, little-endian data. The DI's channel table changes with firmware: `05 c8` and `20 ce` are explicitly limited to **firmware 1.2 or earlier**; the current pulse frame is `05 e1` and the current history frame is `21 ce`.

| Item                   | Channel | Type                               | Bytes        | Meaning                                                                                            |
| ---------------------- | ------- | ---------------------------------- | ------------ | -------------------------------------------------------------------------------------------------- |
| Power/identity         | `ff`    | `0b`, `01`, `09`, `0a`, `0f`, `16` | variable     | Power-on, protocol, hardware, software, class, serial                                              |
| Battery                | `01`    | `75`                               | 1            | UINT8 percent                                                                                      |
| Temperature            | `03`    | `67`                               | 2            | INT16/10 °C                                                                                        |
| Humidity               | `04`    | `68`                               | 1            | UINT8/2 %RH                                                                                        |
| Digital input          | `05`    | `00`                               | 1            | `00` low, `01` high                                                                                |
| Digital input alarm    | `85`    | `00`                               | 2            | Byte 1 state; byte 2 `00` dismiss, `01` alarm                                                      |
| Pulse counter legacy   | `05`    | `c8`                               | 4            | UINT32; firmware ≤ 1.2                                                                             |
| Pulse/water conversion | `05`    | `e1`                               | 8            | water conv UINT16/10, pulse conv UINT16/10, float32 consumption                                    |
| Pulse alarm            | `85`    | `e1`                               | 9            | same first 8 bytes plus alarm code: `01` outage, `02` outage dismiss, `03` flow, `04` flow dismiss |
| History legacy         | `20`    | `ce`                               | 13           | timestamp, T, RH, interface, counter, digital state; firmware ≤ 1.2                                |
| History current        | `21`    | `ce`                               | 18 per table | timestamp, T, RH, alarm, interface, digital, water conv, pulse conv, consumption                   |

**Periodic digital report.** `03671001 046871 050000` decodes as:

* `03 67 10 01`: temperature raw `0x0110` = 272 → **27.2 °C**
* `04 68 71`: humidity `0x71` = 113 → **56.5 %RH**
* `05 00 00`: digital input **low**

**Periodic pulse report.** `03671001 046871 05e10a000a0000005b43` decodes as:

* temperature **27.2 °C**, humidity **56.5 %RH**
* `05 e1 0a00 0a00 00005b43`: water conversion `0x000a` = 10/10 = **1**, pulse conversion `0x000a` = 10/10 = **1**, and `0x435b0000` as a float32 = **219.0** water consumption. The page's worked arithmetic uses the conversion values literally; confirm the endian/float interpretation in your decoder with a known counter value.

**Digital alarm.** `85000101` decodes as `85 00 01 01`: high state, alarm. A dismiss frame would have byte 2 = `00`. The alarm event is separate from the periodic `05 00` state.

**Pulse alarm.** `85e10a000a0000005b4301` decodes as the same conversion/consumption fields followed by alarm code `01 = water outage timeout alarm`. `02` dismisses outage, `03` is flow timeout, `04` is flow dismiss.

**History.** The current example in the user guide is `21ce 0d755b63 0801 57 00 02 00 0a00 6400 3333af41`. Its field table says the record is 18 bytes, but the worked example's hex is **24 bytes**. The example decodes as: timestamp `0x635b750d` = **1666938125** (28 October 2022, 06:22:05 UTC), temperature `0x0108` = 264/10 = **26.4 °C**, humidity `0x57` = 87/2 = **43.5 %RH**, alarm type `00 = none`, interface type `02 = counter`, digital status `00`, water conversion `0x000a` = **1.0**, pulse conversion `0x0064` = **10.0**, and float32 `0x41af3333` = **21.9**. Add the byte positions `0d755b63` (timestamp), `0801` (temp), `57` (RH), `00` (alarm), `02` (interface), `00` (digital), `0a00` (water), `6400` (pulse), `3333af41` (float) and you can see the example is internally inconsistent with a nominal 18-byte table. A production decoder should accept the documented field sequence and flag the length/version conflict rather than silently truncating.

The **legacy 13-byte history** (`20 ce`) exists only on firmware ≤ 1.2 and stores timestamp, temperature, humidity, interface type, pulse counter and digital status. If an older unit is in the field, keep the legacy decoder alongside the current one; do not assume the `21 ce` layout can be read from a `20 ce` frame.

### Downlink command reference

All commands use FPort 85. The most useful general commands are:

| Function                    | Command                       | Notes                                                                                                    |
| --------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------- |
| Reboot                      | `ff10ff`                      | A reboot loses unsent state; do it before a scheduled report                                             |
| Collect interval            | `ff02b004`                    | `b004` = 1200 s = 20 min; UINT16 seconds                                                                 |
| Report interval             | `ff03b004`                    | Same byte order; range in the user guide is 1–1080 min for the general setting                           |
| Data storage                | `ff68 01`                     | Enable (`00` disable)                                                                                    |
| Data retransmission         | `ff69 01`                     | Enable; requires storage                                                                                 |
| Retransmission interval     | `ff6a 00 e803`                | `00` + UINT16 seconds, 30–1200, default 600; the interval command's first byte is `00`                   |
| Retrievability interval     | `ff6a 01 3c00`                | First byte `01`, UINT16 seconds, default 60                                                              |
| Time zone                   | `ff17 ecff`                   | Signed little-endian INT16 scaled by 10; `ff ec` = −20, so this is **UTC−2 h** in the user-guide example |
| Interface type              | `ffc3 01` or `ffc3 02`        | `01` digital, `02` counter                                                                               |
| Pulse filter                | `ffa3 0100` / `ffa3 0101`     | Disable / enable                                                                                         |
| Modify count                | `ff92 01 00000000`            | 1-byte flag then UINT32 initial count                                                                    |
| Pulse conversion            | `ffa2 01 0a00 6400 6d6c0000`  | Enable, water conv, pulse conv, ASCII unit                                                               |
| Pulse counter control       | `ff4e 0100` / `0101` / `0102` | Clear / stop / start                                                                                     |
| Flow determination duration | `ffa4 3c00`                   | UINT16 seconds (60 s shown schematically)                                                                |
| Flow/outage alarm           | `ffa1 01 0201 0a000000`       | Byte 1 = 01, byte 2 = `02` outage, byte 3 = enable, bytes 4–7 timeout                                    |
| D2D key                     | `ff35 1234567812345678`       | First 16 hex digits; last 16 fixed as zero                                                               |
| D2D event                   | `ff79 01 01 1001`             | Event, mode, two-byte command; see table below                                                           |
| Temperature threshold       | `ff06 0c 9600 2c01 00000000`  | Disable/alert mode, min/max °C, padding                                                                  |
| History point query         | `fd6b <4-byte timestamp>`     | Closest stored record within the reporting interval                                                      |
| History range query         | `fd6c <start><end>`           | Maximum 300 records per range request                                                                    |
| Stop history query          | `fd6d ff`                     | Stops an active upload                                                                                   |

The **water-flow alarm** deserves a separate reading. The command `ff a1` is seven bytes: byte 1 = `01`, byte 2 = `00` flow threshold, `01` flow timeout, or `02` outage timeout; byte 3 = `00/01` disable/enable; bytes 4–7 = timeout in seconds. The guide's example prints `ffa1 01 0001 00000000 ffa1 01 0201 0a000000` and then annotates `0a000000` as “10 minutes”, while the table defines bytes 4–7 as **seconds**. The correct reading of the field is **10 seconds**, not 10 minutes. Treat the annotation as a documentation error and test the resulting alarm interval with a stopwatch.

The **D2D command** (`ff79`) has four bytes after channel/type: byte 1 selects the event (`01` outage timeout, `02` outage release, `03` flow timeout, `04` flow release, `05` DI low→high, `06` DI high→low), byte 2 is `00` disable, `01` only D2D, or `03` D2D + LoRa uplink, and bytes 3–4 are the two-byte D2D command. The guide's example `ff79 01 01 1001` sends command `1001` when the water-outage timeout occurs; the prose says `0110` in one place, so verify the byte order of the command you intend to send. The default D2D key is the legacy ASCII key; change it to a site-unique value and keep it out of public tickets.

### History, retransmission and the 1,000-record envelope

Enable storage with `ff68 01` before expecting any historical records. The DI stores **1,000 entries**, which is a capacity limit, not an infinite logger. The user guide says the ToolBox app can export only the **last 14 days** of data, and range queries return no more than **300 records per enquiry**. That means a 1,000-entry buffer can hold more history than a single query returns; script a paging loop if you need a full export.

Time synchronization matters because every stored record carries a Unix timestamp. Sync through ToolBox while commissioning, or use a LoRaWAN 1.0.3 network server that supports `DeviceTimeReq`; the device asks for time after joining and repeats the request every five days since the last sync. The time zone is separate and must be set separately. If the device loses time after a battery change, old history remains readable but new records may be misplaced. Set the clock before enabling storage, then verify one record's timestamp against a known UTC time.

Retransmission is triggered by the rejoin mechanism when the device detects that the network is deactivated. It records a lost-time point and replays the missing frames after reconnecting, using a timestamped history format rather than the ordinary periodic `05 e1` frame. The default retransmission interval is **600 s** and the range is **30–1200 s**. Retransmission is useful for a basement meter, but it increases uplink count and shortens battery life. On a site with a reliable gateway, leave it off; on a site with intermittent coverage, enable it and include the replay cadence in the power budget.

A history query is a downlink, so it must be sent when the Class A device is listening. Send `fd6b` with a 4-byte Unix timestamp for a point query, or `fd6c` with two 4-byte timestamps for a range. The reply starts with `fc6b`/`fc6c` and a result byte (`00` success, `01` invalid time, `02` no data), followed by records spaced at the retrievability interval. A point query returns the stored record nearest the requested time within the reporting interval, not necessarily an exact timestamp match.

### Battery, power budget and deployment

The datasheet's headline is **5 years at a 10-minute interval, 25 °C**; the user guide says the unit works **more than 5 years** with the 4000 mAh battery. Those are not the same statement, and neither is a universal site figure. The user guide's battery calculation is a useful structure even when its example numbers do not match this page: start with the radio current and a 3.6 V battery, calculate the uplink airtime from spreading factor and payload length, add receive-window time, then add sensor, storage, retransmission and alarm loads. The resulting years should be checked against the conservative (“up to five years” / “more than five years”) statement rather than used as a warranty.

The largest controllable variables are:

* **Spreading factor / ADR.** SF10 and SF12 are much slower and cost more energy than SF7. Use ADR where the network supports it and keep the gateway path stable.
* **Report interval.** A 1-minute interval is for commissioning and leak/flow tests, not a production default. The DI's real water-meter use case is usually 15–60 minutes or longer.
* **Retransmission.** Each replayed record is an extra uplink. A marginal gateway that constantly drops links can erase the battery-life benefit of a good radio.
* **Pulse frequency.** A high-rate pulse input is active more often; it does not change the radio budget as much as the interval, but it matters for the input circuit and filtering.
* **Temperature.** At −30 °C the cell capacity is lower and the “25 °C” table no longer applies. A basement or outdoor meter pit needs a cold-temperature check.
* **D2D and alarms.** D2D is a second radio transmission on top of LoRaWAN if both are enabled. Alarm repeats multiply that traffic.

For a water-meter retrofit, mount the transceiver above the meter's possible flood line, keep the 1 m GPIO lead away from mains and sharp edges, and secure the meter cover so the reed switch cannot be knocked out of alignment. Photograph the meter register at installation and record the initial count. If the meter is a pulse-output turbine or a reed switch, confirm the pulse-per-litre value from the meter nameplate or a measured bucket test; do not infer it from the retailer listing. For a digital-input use case, use the same enclosure but label the input as a contact state, not a consumption total.

A sensible deployment sequence is: connect the meter and verify dry-contact closure with a meter; set the interface type and conversion; join; set the report interval and storage; send one known volume of water and compare the decoded total with the mechanical register; trigger a flow timeout and an outage timeout with a stopwatch; verify the alarm and dismiss frames; query history; then hand over. Record the exact firmware, conversion, initial count, report interval and alarm timeout in the asset record.

### Troubleshooting

| Symptom                                          | Likely cause                                                                              | Check and fix                                                                                              |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Count never increases                            | Interface type is Digital, meter contact is open, wrong GPIO lead, or pulse is too narrow | Set `ffc3 02`; measure contact closure; confirm ≤2,000 Hz and ≥250 µs; bench-test with a known reed switch |
| Count increases too fast                         | Contact bounce, pulse filter off, electrical noise, or multiple edges per revolution      | Enable `ffa3 0101`; inspect cable routing; compare a known volume with the mechanical register             |
| Water consumption is wrong by 10× or 100×        | Water conversion and pulse conversion values are swapped or only one is scaled            | Recompute `water conv / pulse conv × counter`; use the `ffa2` table, not the example sentence              |
| No flow/outage alarm                             | Timeout disabled, flow duration longer than timeout, or device in Digital mode            | Enable the selected `ffa1` timeout; verify `ffa4`; switch to Counter mode; test with a stopwatch           |
| Alarm says 10 minutes but fires in 10 seconds    | The guide's `0a000000` annotation conflicts with the seconds field                        | Treat bytes 4–7 as seconds; choose the timeout explicitly in the downlink                                  |
| History query returns `fc6c02`                   | Storage disabled, time wrong, or requested range has no records                           | Enable `ff68 01`; sync time; widen the range; remember 300 records per query                               |
| `21ce` history decodes badly                     | Firmware is ≤1.2 and emits `20ce`, or the example length is being treated as fixed        | Read software version from `ff0a`; use the legacy decoder for `20ce`; do not assume 18 bytes               |
| DI downlink appears ignored                      | Class A receive window missed, invalid length, or channel not supported by firmware       | Queue before an uplink; recheck byte count and command table; confirm the installed firmware               |
| Join fails                                       | Wrong band, AppKey legacy/Q4-2025 rule, or channel mask                                   | Confirm the label band, try both default AppKeys, set the US915/AU915 channel block 8–15                   |
| Ambient readings look wrong                      | Housing is in a meter pit or exposed to sun/water                                         | Relocate or shade; T/RH is secondary in the DI and the cable/meter location governs                        |
| Battery dies early                               | Short interval, high SF, retransmission storms, cold, or enabled D2D                      | Check report interval, ADR/SF, retransmission and battery version; inspect the cell and gasket             |
| No NFC connection                                | Phone case, wrong NFC area, dead battery or changed password                              | Remove the case, align the phone over the NFC mark, replace the cell, reset password through ToolBox       |
| The installation chapter shows a probe or magnet | The DI user guide contains copy-pasted SLD/ZLD/MLD/MCS installation pages                 | Ignore that chapter for DI hardware; use the datasheet, packing list and GPIO section                      |

### Frequently asked questions

**Can the DI count a 24 V industrial pulse output?** No. The documented input is a dry contact. Use an isolated contact closure or an appropriate interface converter, and confirm the electrical limits with Milesight before connecting anything.

**Does it count both edges or one edge?** The documentation describes counting pulses from a reed-switch/passive meter and a minimum pulse width; it does not promise a configurable edge mode. Test the actual meter and choose the filter/conversion so one meter revolution gives the expected count.

**What is the difference between the `05 c8` and `05 e1` frames?** `05 c8` is a four-byte legacy pulse counter, explicitly documented for firmware 1.2 or earlier. `05 e1` is the current eight-byte frame with water conversion, pulse conversion and float32 consumption. Inspect firmware before selecting the decoder.

**How many history records are stored?** 1,000 entries. A range query returns at most 300 records, so plan multiple queries for a full export.

**Can I use the temperature/humidity data for room monitoring?** It is an embedded sensor in a meter transceiver. It can report ambient T/RH, but the enclosure and cable location are selected for the meter; do not use it as a calibrated room sensor without a comparison.

**How do I get a ten-minute timeout?** The `ffa1` timeout field is in seconds. Use `0x0258` (600 s) for ten minutes, not `0x0000000a`; the user guide's illustrative annotation is wrong.

**Does the DI support D2D?** Yes, as a controller with a default key and a configurable two-byte command. It is not a replacement for the LoRaWAN uplink unless you explicitly choose “Only D2D”; if you need both, use mode `03`.

**Can the DI be powered from USB?** No. The current hardware is battery-powered and uses NFC for configuration; the user guide mentions a power/reset button, not a USB configuration port.

### Downloads and official references

| Document                  | What it is                                                | Link                                                                               |
| ------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| EM300-DI datasheet        | GPIO, battery, T/RH, approvals, dimensions                | `https://resource.milesight.com/milesight/iot/document/em300-di-datasheet-en.pdf`  |
| EM300-DI user guide       | NFC, GPIO mode, conversion, alarms, payload and downlinks | `https://resource.milesight.com/milesight/iot/document/em300-di-user-guide-en.pdf` |
| EM300-DI product page     | Features and official diagrams                            | `https://www.milesight.com/iot/product/lorawan-sensor/em300-di`                    |
| Milesight SensorDecoders  | Reference decoders and examples                           | `https://github.com/Milesight-IoT/SensorDecoders`                                  |
| Milesight download centre | Firmware and current revisions                            | `https://www.milesight.com/iot/resources/download-center/`                         |
| Milesight support         | Knowledge base and tickets                                | `https://support.milesight-iot.com`                                                |

### References, conflicts and gaps

This page was written from the **EM300-DI datasheet**, the **EM300-DI user guide**, the EM300-series user guide where it covers shared family settings, the live Milesight product page and the OpenELAB retailer workbook captured on 18 December 2026.

1. **Default report interval conflict.** The DI user guide gives **1,080 minutes** (range 1–1,080) in its general setting; the shared EM300-series guide lists **10 minutes** for DI. Verify the installed value in ToolBox and set `ff03` explicitly.
2. **Water-flow timeout units conflict.** The `ffa1` table defines bytes 4–7 as seconds, but the worked example annotates `0a000000` as “10 minutes”. The field arithmetic is 10 seconds; do not copy the prose annotation.
3. **History length conflict.** The `21 ce` table calls the record 18 bytes, while the worked example `21ce 0d755b63 0801 57 00 02 00 0a00 6400 3333af41` is 24 bytes. Use the field sequence and test the actual firmware.
4. **Legacy and current channels coexist.** `05 c8` and `20 ce` are explicitly “firmware 1.2 or before”; current frames use `05 e1` and `21 ce`. A single fixed decoder cannot safely handle both.
5. **Copy-pasted installation chapter.** Chapter 6 of the DI guide contains SLD/ZLD/MLD/MCS probe, membrane and magnet instructions that do not apply to the GPIO-only DI. Use the datasheet and packing list.
6. **Battery wording.** The datasheet says 5 years at 10 min/25 °C; the guide says “more than 5 years”. Neither is a guarantee for a field installation with retransmission or a high spreading factor.
7. **Retailer matching.** The workbook marks the DI listing as URL-derived and asks for verification. Confirm band, battery version and lead termination before ordering.
8. **No hardware testing.** All values here are documentary. Repeat the pulse, conversion, alarm and history tests on the actual meter and firmware before handover.

### LoRaWAN network-server settings that matter

EM300-DI belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-DI user guide and datasheet; they are not assumptions from another manufacturer's device.

| Setting               | Value to use                                                   | Practical consequence                                                                                                                              |
| --------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification | 1.0.2 and 1.0.3                                                | Select the matching MAC version in the server if it offers a choice; keep the same version for the whole site                                      |
| Activation            | OTAA preferred; ABP supported                                  | OTAA is easier to rotate and audit. Use ABP only on a controlled test bench or legacy server, and replace the factory session keys                 |
| Device class          | Class A, fixed                                                 | The sensor opens receive windows only after an uplink. Queue configuration downlinks before a scheduled report or trigger a report with the button |
| AppEUI / JoinEUI      | `24E124C0002A0001`                                             | Shared by the family; it does not identify an individual sensor                                                                                    |
| Application port      | FPort 85                                                       | Both uplinks and downlinks use port 85. A decoder listening on another port will appear to receive nothing                                         |
| Default AppKey        | Device EUI repeated twice for units produced since Q4 2025     | Example: `24e1241234567890` + `24e1241234567890`. Older units use `5572404C696E6B4C6F52613230313823`                                               |
| ABP defaults          | NwkSKey and AppSKey use the legacy ASCII string above          | The default DevAddr is derived from the 5th–12th serial-number digits. Re-key before production                                                    |
| Frequency plans       | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 | Order the exact band variant. The region cannot be changed reliably in the field by a downlink                                                     |
| Maximum Tx power      | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz        | Regional duty-cycle and legal limits still apply; do not raise power to hide a poor installation                                                   |
| Receiver sensitivity  | −137 dBm at 300 bps                                            | A good link budget is not a substitute for antenna height and a clear Fresnel zone                                                                 |
| Antenna               | Internal                                                       | Do not wrap the housing in metal, mount it inside a metal cabinet, or place it directly on foil-faced insulation                                   |

Milesight documents the usual channel-mask rule for its gateways: on CN470, US915 and AU915 the end device should use the gateway's 8-channel block, commonly channel indices 8–15. Confirm that the gateway and the network-server channel plan agree before blaming the sensor for a join failure. A join request that reaches the gateway but receives no accept is usually a key, AppEUI/JoinEUI or channel-plan mismatch; a join request that never reaches the gateway is an RF, band or gateway problem first.

For EM300-DI the important channels are battery `01 75`, temperature `03 67`, humidity `04 68`, digital input `05 00`, pulse counter `05 c8` (legacy firmware) or `05 e1` (current firmware), DI alarm `85 00`, pulse/flow alarm `85 e1`, and stored history `20 ce` (legacy) or `21 ce` (current). The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

For EM300-DI the interface mode decides the application: digital input uses `05 00` and `85 00`; pulse counting uses the firmware-dependent `05 c8`/`05 e1` frames and the `85 e1` water-flow/outage alarm. The same wire can therefore produce completely different payloads after a configuration change. Decode by the configured interface type and firmware version, not merely by frame length.

### Commissioning the EM300-DI without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-DI
8. **Finish with a negative test and a sealed handover.** Block one report or place the device out of range for one interval, confirm storage/retransmission or alarm behaviour, restore the link and verify replay. Then close the enclosure, strain-relieve any cable, photograph the final mounting and attach the configuration record to the asset.

### Decoder implementation checklist

A decoder for this batch should be small, boring and testable. The subtle bugs are almost always in framing, scaling or treating diagnostics as measurements. Before a decoder reaches a dashboard, review each item below against the real frame stream.

* **Walk the buffer; do not index fixed offsets.** An uplink contains only the channels present in that report. A periodic frame, an alarm frame, a low-battery frame and a history record have different lengths. Read channel and type, look up the length for that pair and continue until the buffer is exhausted.
* **Use little-endian and signed types correctly.** Temperature is a signed INT16 divided by 10; humidity is an unsigned byte divided by 2 on the models that carry it. A negative temperature that appears as 6553.5 °C is an unsigned-conversion defect.
* **Handle the error sentinels.** Milesight uses values such as `ff`, `8001`, `8002`, `8003` and `ffff` for invalid, disconnected or over-range readings. Publish `null` with a reason instead of a plausible but false number.
* **Separate state from alarm.** A periodic leak/contact/level value is current state; an `83 ed`, `85 00`, `85 e1`, `05 00` or `06 00` alarm frame has its own event semantics. Do not turn every state byte into a new alarm.
* **Decode history as records, not as live telemetry.** History frames carry their own Unix timestamp and often omit or zero fields not fitted to that model. Keep the timestamp from the payload, not the arrival time.
* **Distinguish firmware-dependent channels.** Older pulse-counter firmware uses different uplink and history lengths. Inspect the firmware version in the basic-information packet and select the matching path; reject the wrong length rather than truncating it.
* **Keep the raw frame and version the decoder.** Store the original hex alongside decoded output and record the decoder commit in the network-server configuration. Milesight's `Milesight-IoT/SensorDecoders` repository is a reference to review and test, not an unreviewed dependency.
* **Unit-test the page examples.** Every worked decode below is a regression vector. Include normal, alarm, low-battery, history and malformed lengths. A decoder change that breaks one vector should never be promoted.

### Firmware, security, spares and end of life

Treat the sensor as a long-lived field asset rather than a disposable radio. Keep one spare of the exact model and band on the shelf, pre-configured except for its DevEUI and keys, so a water-damaged or failed unit can be replaced without an international order. Store join keys, ABP session keys and the ToolBox NFC password in a secret manager. Restrict who may read them, rotate them when a contractor leaves, and never paste them into a public work order.

Record the installed firmware and the user-guide revision with the asset. A later accuracy or command question is much easier to answer when the revision is known. If FUOTA is used, schedule the transfer outside critical reporting windows, verify battery condition, and run the full payload regression after reboot; a successful transfer does not prove every channel survived. If FUOTA is not used, record that decision at handover.

Retire a device deliberately: delete its identity and keys from the network server, remove it from dashboards and alarms, wipe the configuration before the hardware leaves the organisation, and keep the final firmware/configuration record for the retention period. For spares and accessories, match band, connector, membrane/cable length and mounting hardware exactly. A cable that fits mechanically can still be the wrong sensing element.

### Downloads, revisions and validation trail

The documents below are the primary sources for this page: the current product datasheet, the model-specific user guide, the product page from which the diagrams were taken, and Milesight's decoder repository. Check the revision date printed on the first page before quoting a specification, and check the installed firmware before assuming that a downlink or history format exists. The retailer workbook is a purchasing snapshot, not a technical specification: use it to find an order code and price, then confirm the exact band, revision and included accessories with the seller in writing.

OpenELAB writes these guides to make the official documentation usable, not to replace it. Where two official sources disagree, both are reproduced and the conflict is flagged in the relevant section. No hardware was tested for this page, so every value is documentary and every deployment should repeat the bench checks above.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-CL capacitive level](milesight-em300-cl-lorawan-level-sensor.md) · [EM300-MCS contact sensor](milesight-em300-mcs-door-window-contact-sensor.md) · [EM300-MLD membrane leak](milesight-em300-mld-water-leak-sensor.md) · [EM300-SLD spot leak](milesight-em300-sld-water-leak-sensor.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
