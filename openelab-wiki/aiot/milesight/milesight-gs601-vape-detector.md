---
description: >-
  Milesight GS601 LoRaWAN vape detector guide: mains-powered Class C operation,
  vape index 0-100, PM1.0/2.5/10, TVOC, temperature and humidity, tamper and
  buzzer alarms, single-byte payload decoding and
keywords:
  - Milesight GS601
  - GS601 vape detector
  - GS601 payload
  - GS601 user guide
  - GS601 datasheet
  - GS601 downlink commands
  - GS601 alarm code
  - GS601 PM2.5
  - GS601 TVOC
  - GS601 calibration
  - vape detector LoRaWAN
  - Class C LoRaWAN sensor
  - Milesight air quality sensor
  - FPort 85
  - GS601 tamper alarm
  - GS601 power supply
---

# Milesight GS601 LoRaWAN Vape Detector: Payload, Alarms, Calibration and Downlinks

{% hint style="info" %}
**The Milesight GS601 is a mains-powered, Class C LoRaWAN vape and indoor-air detector with a 0–100 vaping index, PM1.0/2.5/10, TVOC, temperature, humidity, tamper sensing, a 70 dB buzzer and NFC configuration. It runs from 5 V/1 A USB Type-C or an optional PoE splitter, uses FPort 85 and reports over a single-byte command scheme rather than the usual Milesight channel/type layout. It has no battery, no CN470 band and no D2D, and is not a certified fire or safety detector.**
{% endhint %}

### What the GS601 is — and what it is not

The Milesight **GS601** is a mains-powered LoRaWAN **vape detector** for washrooms, changing rooms, classrooms, stairwells, corridors and other enclosed spaces. It combines a **laser-scattering vape/particle channel**, a **metal-oxide TVOC sensor**, a **CMOSens temperature and humidity sensor**, an accelerometer-type tamper detector and a sounder into one ceiling-mounted unit. A **vaping index from 0 to 100**, three particulate fractions, TVOC, temperature and humidity are reported over LoRaWAN; threshold breaches and tampering raise a local red-light/buzzer alarm and an alarm uplink.

![Milesight GS601 vape detector](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/gs601/gs601-vape-detector-product-front-view-small.png)

_The GS601 is a ceiling-mounted vape and indoor-air detector with an integrated buzzer, status LED and NFC configuration area. Image: Milesight product page._

![GS601 in a school washroom setting](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/gs601/gs601-vape-detector-background-student-smoke.png)

_The intended use is event detection and ventilation/management response in spaces where vaping or smoking is prohibited. It is not a legal measuring instrument or a substitute for a fire-detection system. Image: Milesight product page._

**What it is not.**

* **Not a fire alarm or life-safety detector.** Smoke and vape are inferred from particle, TVOC and temperature patterns; the unit is not certified as a fire detector and must not replace an EN 54 / local-code fire alarm.
* **Not a battery sensor.** The GS601 has **no battery**. It is powered by **USB Type-C at 5 V/1 A**, or by an optional PoE splitter. If ceiling power is not available, the installation needs a power run before the sensor can be deployed.
* **Not an outdoor or wet-area device.** IP30, −5…45 °C operating and non-condensing humidity only. Steam-room, shower-jet, kitchen hood and rain-exposed locations are outside the specification. The unit claims anti-water-vapour interference, but that is an algorithm for false-alarm suppression, not an IP rating.
* **Not a Class A battery device.** The GS601 is fixed to **Class C**, so its receiver must be available for downlinks most of the time. It expects a network server and gateway that keep Class C scheduling correct.
* **Not a multi-byte Milesight payload sensor.** Most Milesight sensors use a channel/type/data structure with `01 75` for battery, `03 67` for temperature and so on. The GS601 uses a **single-byte command ID followed by its data** — for example `09 1c 01` for temperature — and the confirmed-mode reply starts with `ef`. A generic Milesight decoder that assumes the usual channel/type layout will emit nonsense.
* **Not a D2D controller or agent.** There is no Milesight D2D mode in the GS601 feature set. Control is through the network-server downlinks, NFC/ToolBox and local alarm logic.
* **Not a historical logger.** The documentation describes periodic and alarm reports, not the local history/retrieval commands used by the AM, EM and TS families. Do not promise an offline audit trail unless the network server stores every uplink.
* **Not only a vape counter.** The PM1.0/PM2.5/PM10, TVOC, humidity and temperature channels also make it an indoor air-quality monitor; the alarm logic is what gives it the vape-detector role.

### Order code, power, and what is in the box

| Item                  | Detail                                                                                                                            |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Product               | Milesight GS601 LoRaWAN vape detector                                                                                             |
| Retailer row          | `MIL-GS601`, **€235.50** (IoT-Shop, workbook snapshot 18 December 2026); confirm VAT and band with the seller                     |
| Box contents          | GS601 sensor, four ceiling mounting kits, 1.2 m Type-C cable and power adapter, quick guide, warranty card; optional PoE splitter |
| Power                 | 5 V / 1 A USB Type-C, or optional PoE splitter                                                                                    |
| Local interface       | External reset/reboot button, status/alarm LED, 70 dB buzzer at 1 m, vibration/tamper sensor, NFC                                 |
| Mounting              | Ceiling                                                                                                                           |
| Radio                 | LoRaWAN 1.0.2/1.0.3, OTAA/ABP, **fixed Class C**, FPort 85, AppEUI `24E124C0002A0001`                                             |
| Bands                 | RU864, IN865, EU868, US915, AU915, KR920 and AS923-1/2/3/4; **no CN470**                                                          |
| Transmit power        | 16 dBm at 868 MHz; 22 dBm at 915 MHz                                                                                              |
| Sensitivity           | −137 dBm at 300 bps                                                                                                               |
| Operating environment | −5…45 °C, 0…95 % RH non-condensing, **IP30**, indoor                                                                              |
| Mass / size           | 178.6 g; Ø128 × 40 mm                                                                                                             |
| Approvals             | CE, FCC, RoHS                                                                                                                     |
| Advanced software     | Threshold alarms, tamper alarms, calibration, buzzer hibernation/mute, FUOTA                                                      |

The absence of CN470 is a purchasing check, not a footnote: a Chinese-band deployment needs a different model or band verification from Milesight. Likewise, **do not budget a battery** for the GS601. The workbook price is for the powered sensor; add a PoE injector/splitter or a mains outlet and cable route if the ceiling has neither.

### Specifications and the meaning of each channel

| Channel       | Principle and range            | Accuracy / resolution                                            | Practical reading                                                                                                                  |
| ------------- | ------------------------------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Vaping index  | Laser scattering, 0–100        | ±10; resolution 1                                                | A firmware-derived event indicator, not a physical concentration. Use it to rank events and trigger an alert, not as a legal dose. |
| PM1.0         | Laser scattering, 0–1000 µg/m³ | 0–100: ±10 µg/m³; 100–1000: ±10 % of reading; 1 µg/m³ resolution | Fine-particle background. Vape aerosol raises PM1.0 and PM2.5 together.                                                            |
| PM2.5         | Laser scattering, 0–1000 µg/m³ | Same as PM1.0                                                    | The main event/ventilation metric in many dashboards.                                                                              |
| PM10          | Laser scattering, 0–1000 µg/m³ | 0–100: ±25 µg/m³; 100–1000: ±25 % of reading; 1 µg/m³ resolution | Coarser dust and aerosol fraction; less specific to vaping.                                                                        |
| TVOC          | MOX, 0–2000 µg/m³              | 20 µg/m³ ±15 % of reading (1–500 µg/m³); 1 µg/m³ resolution      | Broad volatile-compound signal; sensitive to cleaning products, perfume and cooking, so pair with PM and the vape index.           |
| Temperature   | CMOSens, −20…60 °C             | ±0.2 °C; 0.1 °C resolution                                       | Ambient temperature; not an IR thermometer and not a flame detector.                                                               |
| Humidity      | CMOSens, 0…100 % RH            | ±2 % RH; 0.5 % RH resolution                                     | Used for comfort and water-vapour context; no condensation.                                                                        |
| Tamper        | Vibration sensor               | 0 = normal, 1 = triggered                                        | Detects knocking, moving or forced handling; separate from the air sensors.                                                        |
| Buzzer status | Local output                   | 0 = silent, 1 = beeping                                          | Reports the current sounder state in periodic data and tamper alarms.                                                              |

**Read accuracy and resolution separately.** The vape index changes by one count, but its stated accuracy is ±10 counts. A move from 8 to 11 is therefore inside the measurement uncertainty; do not make disciplinary or enforcement decisions from such a difference. PM1.0/PM2.5 accuracy is a fixed ±10 µg/m³ under 100 µg/m³ and a percentage above it. TVOC is a MOX estimate with cross-sensitivity to many gases; the “anti-water-vapour and gas interference” feature reduces known false triggers but does not turn a MOX sensor into a specific gas analyser.

**The burning alarm needs a word of caution.** The alarm table defines a “burning alarm” when temperature exceeds 70 °C or changes by more than 15 °C in 15 seconds, while the temperature sensor's stated range is −20…60 °C. That is an alarm condition implemented beyond the normal measurement range, not a licence to use the GS601 for fire detection. Treat a burning alarm as an early-warning hint and route it to the fire/BMS procedure, never as a substitute for certified detection.

### Hardware layout, LED and reset behaviour

The GS601 is a circular ceiling unit. The front has the status/alarm LED and the buzzer grille; the reset button is external. Power and configuration are separate: USB-C supplies power, while NFC is used to read and write settings. The tamper sensing is internal and reacts to movement or vibration.

| Action on the external button  | LED response   | Effect                                         |
| ------------------------------ | -------------- | ---------------------------------------------- |
| Connect power                  | Green, steady  | Device boots and powers on                     |
| Disconnect power               | Off            | Device powers down                             |
| Hold reset >3 s                | Blinks slowly  | Reboots                                        |
| Hold reset >10 s               | Blinks quickly | Restores factory defaults                      |
| Threshold/tamper/burning event | Red, steady    | Local alarm; buzzer depending on configuration |

A reboot is not a factory reset. Use the short hold when the unit is unresponsive but the configuration should survive. A >10 s hold wipes network and alarm settings, so the DevEUI/AppKey, report interval and thresholds must be restored afterwards. Photograph the label before any reset and record the firmware version.

### First installation and NFC/network commissioning

The GS601 needs a permanent power source, a ceiling position that samples room air rather than a dead corner, and a network server that understands Class C. A practical order is:

1. **Survey the mounting point.** Keep it away from direct steam from showers, kitchen exhaust, open windows, air-conditioner outlets and strong sunlight. Ceiling-centre is best for room coverage. Check Wi-Fi/access-point mounting and sprinkler clearance as well as the 5 V or PoE cable route.
2. **Mount the ceiling kit and provide strain relief.** Use the four supplied mounting items. Leave enough service loop to remove the unit for cleaning or replacement, but do not hang it by the Type-C cable. The optional PoE splitter must be rated for the 5 V/1 A input.
3. **Read the device in Milesight ToolBox over NFC.** Confirm the label DevEUI, model, hardware/software version, band and current password. The default NFC password is `123456`; change it on commissioned units and store it in the site secrets record.
4. **Set LoRaWAN parameters.** Use OTAA unless the site explicitly requires ABP. Set AppEUI `24E124C0002A0001`, FPort 85 and the same regional plan/channel mask as the gateway. Units produced since Q4 2025 default to **DevEUI + DevEUI** as the AppKey; earlier units use `5572404C696E6B4C6F52613230313823`. Try the date-appropriate key before suspecting the hardware.
5. **Set the clock and alarm policy.** Sync the phone time and time zone. Choose the reporting interval (default 10 min; range 1–1440 min), then set vape-index, PM, TVOC and temperature thresholds, the number of alarm repeats and whether a dismiss report is sent. Configure the buzzer hibernate period before a noisy commissioning or cleaning window.
6. **Write, reread and verify.** NFC writes can be interrupted. Read the settings back in ToolBox and confirm the network parameters, interval, threshold enables and time zone. Then join with the gateway running and the decoder installed.
7. **Test the three alarm paths separately.** Use a harmless threshold temporarily (for example a low PM2.5 limit) to produce an alarm and a dismiss, gently tap the housing to test tamper, and check the buzzer/LED. Restore production thresholds and confirm the read-back. Do not generate real smoke or vapor in a live space just to test.

The NFC flow is local configuration; it does not replace the network-server configuration. A common failure is a successful join with every decoded value missing because the server expects the generic `01 75 / 03 67` format. The GS601 decoder must use the single-byte command IDs in this guide.

### Payload format and byte order

All GS601 messages are hexadecimal and multi-byte parameters are **little-endian**. There is no channel/type pairing: each command ID defines the following field. In confirmed downlink mode the device replies with:

`ef` + one result/length byte + the command ID echo and parameter.

The result nibble (bits 7–4) is **0 success, 5 parameter error, 7 execute error, 10 association error**; the low nibble is the command length. A reply beginning `ef05…` means a bad parameter, not a sensor reading. A decoder must route `ef` frames to command diagnostics.

#### Basic information report

The basic information frame is sent after joining and after a reset. Its fields are not arranged like a normal Milesight basic-info record:

| Command | Length | Meaning                                                          |
| ------- | ------ | ---------------------------------------------------------------- |
| `c8`    | 1      | Device status: 00 off, 01 on                                     |
| `df`    | 2      | TSL version, e.g. `01 02` = V1.2                                 |
| `ee`    | 0      | Device request/reset indicator                                   |
| `da`    | 8      | Hardware version 2 B + software version 2 B + `00000000`         |
| `d9`    | 2      | OEM ID                                                           |
| `cf 00` | 1      | Device type: 00 Class A, 01 Class B, 02 Class C, 03 Class C-to-B |
| `db`    | 8      | Serial number, 16 digits                                         |

Worked example: `df0100 ee db6850e23348820008 da0100010100000000 d90000 c801 cf0002`.

* `df 01 00` → TSL V1.0.
* `ee` → reset request.
* `db 68 50 e2 33 48 82 00 08` → serial `6850e23348820008`.
* `da 01 00 01 01 00 00 00 00` → hardware V1.0, software V1.1.
* `d9 00 00` → OEM ID 0000.
* `c8 01` → power on.
* `cf 00 02` → Class C.

Notice that `db` and `da` are fixed-length fields. A decoder that reads `da` as four bytes will lose byte alignment for every following field.

#### Periodic report

| Command | Bytes | Scaling                  | Range / unit            |
| ------- | ----- | ------------------------ | ----------------------- |
| `01`    | 1     | raw UINT8                | Vaping index 0–100      |
| `03`    | 2     | raw UINT16               | PM1.0, µg/m³            |
| `05`    | 2     | raw UINT16               | PM2.5, µg/m³            |
| `07`    | 2     | raw UINT16               | PM10, µg/m³             |
| `09`    | 2     | INT16 × 0.1              | Temperature, °C         |
| `0b`    | 2     | UINT16 × 0.1             | Relative humidity, % RH |
| `0d`    | 2     | raw UINT16               | TVOC, µg/m³             |
| `0f`    | 1     | 00 normal / 01 triggered | Tamper status           |
| `11`    | 1     | 00 silent / 01 beeping   | Buzzer                  |

Worked example: `0104 030f00 051000 071100 091c01 0b0702 0d0000 0f00 1100`.

| Bytes      | Decode             | Meaning        |
| ---------- | ------------------ | -------------- |
| `01 04`    | 4                  | Vaping index 4 |
| `03 0f 00` | 0x000f = 15        | PM1.0 15 µg/m³ |
| `05 10 00` | 0x0010 = 16        | PM2.5 16 µg/m³ |
| `07 11 00` | 0x0011 = 17        | PM10 17 µg/m³  |
| `09 1c 01` | 0x011c = 284 × 0.1 | 28.4 °C        |
| `0b 07 02` | 0x0207 = 519 × 0.1 | 51.9 % RH      |
| `0d 00 00` | 0                  | TVOC 0 µg/m³   |
| `0f 00`    | 0                  | Tamper normal  |
| `11 00`    | 0                  | Buzzer silent  |

The temperature and humidity fields are the usual pitfalls. `09` is **signed** INT16 and can carry a negative temperature; `0b` is unsigned and divided by 10. If a decoder shows 6553.5 % RH, it has treated the humidity as signed or skipped the divisor.

#### Alarm reports and status codes

Alarm frames reuse the measurement ID with a different length: a **status byte first**, then the optional value. The status byte meanings are:

| Status | Meaning                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------ |
| `00`   | Collection failed                                                                                |
| `01`   | Under-range                                                                                      |
| `02`   | Over-range                                                                                       |
| `10`   | Threshold alarm dismissed                                                                        |
| `11`   | Threshold alarm active                                                                           |
| `20`   | Burning alarm dismissed (temperature) or water-vapour interference alarm dismissed (vape index)  |
| `21`   | Burning alarm (temperature) or water-vapour interference alarm (vape index)                      |
| `30`   | Humidity under/over-range context in the humidity alarm table — check the current guide revision |

The alarm frame IDs are `02` vaping index, `04` PM1.0, `06` PM2.5, `08` PM10, `0a` temperature, `0c` humidity, `0e` TVOC and `10` tamper. PM/TVOC/vape/temperature alarms carry status + value, so their lengths are 3, 3 or 2 depending on the channel; the rule is: **length 1 = status only, length 3 = status + 2-byte value**. Humidity alarm `0c` is length 1 by the table; do not force a value onto it.

Examples from the guide:

* Temperature alarm: `0a 11 20 01 11 00` → status `11` threshold alarm; temperature `0x0120 = 288 × 0.1 = 28.8 °C`; `11 00` = no beep.
* Tamper alarm: `10 21 11 01` → tamper status `21` active; buzzer `11 01` = beeping.

A decoder should emit an `alarm_state` field for status `10`/`11`/`20`/`21` and a `null` value for collection failure, under-range or over-range. Strip the status byte before scaling; otherwise the first byte of the value is shifted and the reading is wrong by a factor of 256.

### Downlink command reference

Downlinks use the same single-byte command IDs and are sent on FPort 85. In confirmed mode, check the `ef` reply. The table below covers the documented configuration and control commands.

#### General settings

| Function                | Command        | Example / notes                                                                                                                                        |
| ----------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Reporting interval      | `60` + 3 bytes | Byte 1 `00` seconds or `01` minutes; bytes 2–3 UINT16. `60 01 14 00` = 20 minutes. Range 10–64800 s or 1–1440 min.                                     |
| Temperature unit        | `61` + 1       | `00` °C, `01` °F. Report payload remains °C; ToolBox/screen changes and thresholds must be revisited.                                                  |
| LED enable              | `62` + 1       | `01` enable, `00` disable                                                                                                                              |
| Buzzer enable           | `63` + 1       | `01` enable, `00` disable                                                                                                                              |
| Buzzer hibernate period | `64` + 5       | Byte 1 `01` period 1 / `02` period 2; byte 2 enable; bytes 3–4 start minute (0–1440); bytes 5–6 end minute.                                            |
| Stop-buzzer control     | `67` + 1       | `01` enable, `00` disable. **The same command ID also appears as “Tampering Alarm” in the guide — see the conflict note below.**                       |
| Mute buzzer time        | `66` + 2       | UINT16 minutes, 1–1440; documented for the tamper alarm. `66 0a 00` = 10 min.                                                                          |
| Tampering alarm         | `67` + 1       | `01` enable, `00` disable — same ID as stop-buzzer; verify on the installed firmware.                                                                  |
| UTC time zone           | `c7` + 2       | INT16/60 min. `c7 10 ff` = −240/60 = UTC−4.                                                                                                            |
| DST                     | `c6` + 10      | Enable, bias in minutes, start month/encoded week+day/start minute, end month/encoded week+day/end minute. Example `c6 01 3c 03 27 48 03 0b 11 48 03`. |
| Reboot                  | `be`           | Control command                                                                                                                                        |
| Query periodic report   | `b9`           | Returns current report settings                                                                                                                        |
| Stop buzzer alarm       | `5f`           | Control command                                                                                                                                        |
| Rejoin network          | `0b`           | Control command                                                                                                                                        |

The decimal/hex trap in `60` is common: the example `60 01 14 00` has little-endian `0x0014 = 20`. Writing `14 00` as two separate intervals or sending minutes as seconds gives the wrong cadence.

A concrete DST example is `c6 01 3c 03 27 48 03 0b 11 48 03`: enable, +60 min, March, week/day byte `0x27` = second-week Sunday (`2` high nibble, `7` low nibble), `0x0348 = 840 min = 14:00`, November, `0x11` = first-week Monday, 14:00. The bit packing means a month/day/calendar library cannot simply be handed `27`; unpack week and weekday first.

#### Calibration

| Channel      | Command  | Parameter                                                |
| ------------ | -------- | -------------------------------------------------------- |
| Temperature  | `71` + 3 | Byte 1 enable; bytes 2–3 INT16 × 0.1 °C, range −80…80 °C |
| Humidity     | `72` + 3 | Byte 1 enable; bytes 2–3 INT16 × 0.1 %, range −100…100 % |
| Vaping index | `77` + 2 | Byte 1 enable; byte 2 INT8, −100…100                     |
| PM1.0        | `73` + 3 | Byte 1 enable; bytes 2–3 INT16, −1000…1000 µg/m³         |
| PM2.5        | `74` + 3 | Same                                                     |
| PM10         | `75` + 3 | Same                                                     |
| TVOC         | `76` + 3 | Byte 1 enable; bytes 2–3 INT16, −2000…2000 µg/m³         |

Calibration is an offset, not a repair for a dirty optical chamber or a poisoned MOX cell. Clean according to the maintenance instructions, let the unit stabilise, then apply a traceable reference correction and record the reference method and date.

#### Thresholds and alarm policy

| Channel               | Command | Bytes | Notes                                                                                                                                             |
| --------------------- | ------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Temperature           | `69`    | 6     | Enable byte; condition byte (`00` disable, `01` below, `02` over, `03` within, `04` below-or-over); min and max INT16 × 0.1 °C.                   |
| Vaping index          | `6e`    | 4     | Enable; condition; min UINT8; max UINT8. `6e 01 02 00 02` = enable, over, min 0, max 2.                                                           |
| PM1.0                 | `6a`    | 6     | Enable; condition; min and max INT16 × 0.1 µg/m³ in the guide's table; verify scaling against firmware because PM values are integers in reports. |
| PM2.5                 | `6b`    | 6     | Same layout                                                                                                                                       |
| PM10                  | `6c`    | 6     | Same layout                                                                                                                                       |
| TVOC                  | `6d`    | 6     | Enable; condition; min/max INT16 in µg/m³                                                                                                         |
| Alarm reporting times | `6f`    | 2     | UINT16, 1–1000; number of repeats after a threshold event                                                                                         |
| Alarm dismiss report  | `70`    | 1     | `01` enable, `00` disable                                                                                                                         |

The dismiss logic differs by channel. The guide says the vape-index dismiss report fires when the value has been below threshold for **1 minute**; other channels need **three consecutive below-threshold collections**. That matters for dashboards: a momentarily low PM2.5 sample is not necessarily a dismiss. Test one threshold at a time and record the state transitions.

**Command-ID conflict to watch:** the general-settings table uses `67` for “Stop Buzzer” with 01/00 enable/disable, and the same table uses `67` for “Tampering Alarm” with 01/00 enable/disable. The byte formats are identical but the meaning cannot be both. The current guide does not resolve the collision. Confirm on the installed firmware via ToolBox/read-back or Milesight support before relying on `67`; if tamper enablement must be audited, verify the returned status with a controlled tap test. Likewise, there are both `5f` (stop buzzer alarm) and `67` (stop buzzer) entries; treat the control command as the safe emergency silence and verify the other.

### Anti-water-vapour logic, tamper and buzzer behaviour

The GS601 is aimed at spaces where steam and aerosol can look alike. Its vape-index alarm status includes two special states, `20` (water-vapour interference dismissed) and `21` (water-vapour interference alarm), so the device can tell the server that a rise was classified as water vapour rather than vaping. This is useful, but it is an inference: a hot shower, humidifier, hair dryer or kettle can still create PM. Use the temperature/RH context, the time pattern and the site's ventilation schedule when tuning thresholds.

Tamper detection is separate from air sensing. After enabling tamper alarms, forced movement triggers the red LED and, unless muted, the buzzer. The **mute-buzzer time** command (`66`) is documented specifically for tamper: during the first 15 minutes after power-on, tampering can be made silent while the alarm packet and steady red light still occur. This is intended to avoid a maintenance-time nuisance, not to hide an intrusion.

The buzzer has three trigger sources: vaping-index threshold, tamper, and burning alarm. It is **70 dB at 1 m**, loud enough for a washroom but not a safe substitute for a fire sounder in a large or acoustically divided space. Hibernate periods (`64`) suppress the vape-threshold beep within a scheduled window while leaving the uplink logic active. “Stop Buzzer” (`67`/`5f`) silences the current sounder, not the alarm record. Decide in advance whether the site wants local sound, remote notification only, or both; and never let a remote dashboard alarm be the only warning in a high-risk area.

### Power, mounting, radio range and installation checks

The GS601 has a **5 V/1 A Type-C** input. With the supplied adapter, a standard USB power outlet is enough; with the optional PoE splitter, one Ethernet run carries power. It is Class C, so the gateway must be configured for Class C downlinks. A Class A-only network profile will make the detector miss downlink commands or receive them only after an uplink.

**Ceiling placement.** Mount near the centre of the room, not directly above a shower head or at an air extract grille. Avoid ceiling fans and beams that create stratification. Keep the USB/PoE connector accessible. The detector needs representative air; a corner above a door may miss a vape event near the windows.

**Radio.** The internal antenna is adequate for a normal floor, but reinforced-concrete ceilings, metal ceilings and risers attenuate 868/915 MHz. Check RSSI/SNR at the actual ceiling position with the gateway running; −137 dBm sensitivity is a best-case LoRa figure, not a link budget guarantee. If the site uses US915/AU915 default Milesight gateways, configure channels 8–15 as directed by the guide.

**Acceptance checklist.**

* [ ] Label DevEUI, model, band, hardware/software version and NFC password recorded.
* [ ] Power source stable; USB-C or PoE splitter delivers 5 V/1 A; cable strain-relieved.
* [ ] Mounted on the ceiling in representative air, away from steam jets and diffusers.
* [ ] OTAA/ABP, AppEUI, AppKey, FPort 85 and channel mask match the server.
* [ ] Server formatter uses the single-byte GS601 decoder and routes `ef` replies to diagnostics.
* [ ] Report interval, time zone/DST, thresholds, repeat count and dismiss report read back correctly.
* [ ] Vape index, PM1.0/2.5/10, TVOC, temperature, humidity, tamper and buzzer fields all decode.
* [ ] One harmless threshold alarm, one dismiss and one vibration/tamper alarm tested and cleared.
* [ ] Buzzer volume/hibernate policy agreed with the site; LED visible from the floor.
* [ ] Firmware and calibration records stored; FUOTA window and rollback plan documented.

### Battery, service life and maintenance

There is no battery to calculate. The service items are the optical particle chamber, the MOX TVOC cell, the humidity sensor and the buzzer. Dust and aerosol eventually coat the laser-scattering chamber; the guide's maintenance instructions should be followed rather than blowing compressed air into the optics. Clean the grille gently, do not use solvents on the lens, and re-zero against a clean-air reference before trusting a low-level reading after service.

The MOX TVOC sensor ages and can be affected by silicone vapours, paint, cleaning agents and heavy cooking. Its cross-sensitivity is inherent. Record the install date, firmware and any calibration offsets. The PM sensor's laser and fan are the likely first wear items; keep a spare unit or service plan if the device is in a continuously occupied space. A failed PM channel may show collection failure (`00` status) or an implausible frozen reading — check both the raw status and the value trend.

### Deployment patterns that suit the GS601

**School and university washrooms.** Ceiling-mount one unit per room or group of stalls, set a vape-index threshold above normal humidity noise, use PM2.5 and TVOC as corroborating signals, and send alarms to the facilities/BMS dashboard. A buzzer in a washroom may simply be ignored or vandalised; a remote alert plus a discreet LED is often more useful. The unit is IP30, so it belongs inside the room, not in a service duct.

**Changing rooms and gyms.** Humidity and aerosol rise together. Use the water-vapour interference status and a higher vape threshold during shower periods; monitor RH and temperature to distinguish a humid period from a vape event. Mount away from shower heads and direct steam.

**Corridors and stairwells.** These are transitional spaces where a single ceiling unit can cover a landing. Keep it out of the air stream from an open window and away from direct sunlight. A tamper alarm is valuable here because the unit is reachable.

**Ventilation control.** The PM and TVOC channels can drive demand-controlled ventilation, but the GS601 is a detector, not a calibrated demand controller. Use a slow rolling average and a deadband; do not command a VFD from a single one-second PM spike. The vape-index output is event-oriented and the PM channels are the more stable continuous signal.

**Not suitable:** commercial kitchens with grease aerosol, steam rooms, saunas, enclosed showers, outdoor smoking shelters, warehouses with forklift exhaust, or any area requiring certified fire detection.

### Troubleshooting table

| Symptom                                            | Likely cause                                                             | Check / fix                                                                                                                                         |
| -------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| No basic-info frame after join                     | Decoder or FPort mismatch                                                | Confirm FPort 85 and that the server formatter expects GS601 single-byte IDs. Check the join log separately from payload parsing.                   |
| Values look like 0/6553/32385                      | Generic Milesight channel/type decoder used                              | Replace it with the GS601 command-ID decoder; `09` is signed/10 and `0b` is unsigned/10.                                                            |
| PM or TVOC frozen at zero                          | Optical/MOX fault, contamination, or alarm status not parsed             | Check periodic frame raw bytes; a fault may appear as status `00` in an alarm. Clean/service and compare with a reference.                          |
| Constant false vape alarms                         | Steam, cleaning spray, cooking, perfume, high humidity                   | Raise the vape threshold, use hibernate periods, enable dismiss report, reposition away from steam. Do not disable PM/TVOC entirely without a plan. |
| Buzzer will not stop                               | Stop-buzzer command ambiguity, hibernate disabled, or tamper active      | Read the guide revision; test `5f` and the documented `67` on a bench unit; verify with ToolBox. Check tamper state and mute time.                  |
| Tamper alarms during cleaning                      | Vibration from cleaning or ceiling work                                  | Use mute-buzzer time, schedule maintenance in the dashboard, or temporarily disable tamper with a documented change record.                         |
| Downlinks never arrive                             | Device is Class C but server/gateway configured Class A                  | Set the device and network profile to Class C; check RX2 and gateway Class C capability.                                                            |
| Temperature unit changed but thresholds look wrong | Thresholds are stored in the selected unit while report payload stays °C | Re-enter thresholds after changing `61`; compare against the current unit in ToolBox.                                                               |
| Device does not power on                           | USB source below 5 V/1 A, poor cable, PoE splitter not rated             | Try the supplied adapter, measure the Type-C source, check the splitter output.                                                                     |
| Basic info fields after `da` misaligned            | `da` treated as 4 bytes instead of 8                                     | Parse hardware 2 B, software 2 B, then four reserved bytes `00000000`.                                                                              |
| No CN470 option                                    | Band not supported by GS601                                              | Confirm the destination band; do not force an EU868 unit onto CN470.                                                                                |

### Frequently asked questions

**Does the GS601 need a gateway for local alarms?** No. Threshold, tamper and burning alarms operate locally through the LED and buzzer. LoRaWAN is needed for remote reporting and downlink configuration.

**Can I use it in a bathroom with showers?** Only as an indoor IP30 device outside direct water spray and condensation. It has anti-water-vapour logic, but steam will still affect PM and RH. Mount away from the shower and tune the vape threshold.

**Does it detect cigarettes as well as vapes?** Milesight positions it as a vape/smoke detector and the particle/TVOC response is not compound-specific. It can react to smoking aerosol, but do not claim a certified cigarette or fire-detection function.

**How many years does the battery last?** There is no battery. It is a 5 V/1 A mains/USB or PoE device.

**Is there local history?** Not in the documented command set. Store uplinks in the network server or Milesight Development Platform; plan retention there.

**Can it control a fan directly by D2D?** No D2D is documented for GS601. Use the network server/Milesight platform rule engine and a separate LoRaWAN controller or relay.

**What is the vape index?** A 0–100 device-derived indicator with ±10 accuracy and resolution 1. It is not a concentration in ppm or µg/m³. Use it as an event score, with PM/TVOC as corroboration.

**Can I update firmware remotely?** FUOTA is listed as supported. Schedule it outside occupied hours, confirm Class C power and gateway availability, and recheck calibration/thresholds after reboot.

**Does it work with US915?** Yes, but transmit power and channel plan change, and CN470 is not available. Configure the correct frequency and channels for the destination.

### Downloads and official references

| Resource             | Purpose                                                                             | Link                                                                            |
| -------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| GS601 datasheet      | Sensors, accuracy, power, dimensions, approvals                                     | `https://resource.milesight.com/milesight/iot/document/gs601-datasheet-en.pdf`  |
| GS601 user guide     | NFC setup, alarms, payload, downlink commands                                       | `https://resource.milesight.com/milesight/iot/document/gs601-user-guide-en.pdf` |
| Product page         | Features, images, current variant list                                              | `https://www.milesight.com/iot/product/lorawan-sensor/gs601`                    |
| Sensor decoders      | Reference code (verify the GS601 implementation rather than assuming compatibility) | `https://github.com/Milesight-IoT/SensorDecoders`                               |
| Download centre      | Firmware, current revisions                                                         | `https://www.milesight.com/iot/resources/download-center/`                      |
| Documentation centre | Datasheets and manuals                                                              | `https://www.milesight.com/products/docs/en/`                                   |
| Support portal       | Knowledge base and tickets                                                          | `https://support.milesight-iot.com`                                             |

### Source notes, conflicts and gaps

This guide is based on the **GS601 datasheet**, **GS601 user guide V1.0 (30 September 2024)**, the Milesight product page and the OpenELAB retailer comparison workbook captured on 18 December 2026. No GS601 hardware was tested.

1. **Single-byte payload scheme.** The GS601 is not compatible with the AM/EM channel/type decoder pattern. The `ef` reply and fixed-length fields (`da` 8 B, `db` 8 B) need explicit parsers.
2. **`67` command collision.** The guide lists `67` as both Stop Buzzer and Tampering Alarm (both 01/00). Verify on firmware/ToolBox/support before using it for a safety-relevant audit.
3. **PM threshold scaling.** The periodic PM values are integer µg/m³, while the threshold table prints `INT16*0.1`. Confirm the threshold encoding against the installed firmware and a read-back; do not assume the report scaling.
4. **Burning alarm beyond the stated temperature range.** Alarm logic references >70 °C and a 15 °C/15 s rise while the temperature measurement range is −20…60 °C. Treat it as an early hint, not certified fire detection.
5. **Water-vapour interference is algorithmic.** It reports states `20`/`21` and suppresses some false alarms, but steam remains a real environmental confounder and IP30 is not water protection.
6. **No CN470.** Supported bands are RU864, IN865, EU868, US915, AU915, KR920 and AS923-1…4.
7. **No battery and no documented local history.** Power and data-retention plans must be built around mains power and the network server.
8. **Retailer row is minimal.** `MIL-GS601` €235.50 in the 18 December 2026 workbook; confirm band, VAT, PoE splitter and replacement/repair terms with the seller.
9. **Accuracy is not a legal metrology claim.** The vape index is a relative event indicator; PM/TVOC are environmental estimates. Do not use individual readings to accuse or penalise a person.

### Commissioning the GS601 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every GS601 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. The GS601 uses single-byte command IDs and confirmed replies beginning ef; the guide uses 67 for both stop-buzzer and tamper-enable, so verify that command on the installed firmware. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook lists MIL-GS601 at EUR 235.50; no CN470, no battery and no built-in history are documented. Add a PoE splitter or mains/USB power route to the bill of materials.

### LoRaWAN network-server settings that matter

The GS601 is a LoRaWAN end device on **FPort 85** and is **Class C**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

* **Regional parameters and band.** Order the band that matches the country. Milesight builds the same sensor family on EU868, US915, AU915, AS923 and other regional plans depending on model, and the band is fixed in hardware. A US915 sensor will not join an EU868 gateway, and the channel mask in the user guide is written for a specific plan. Record the band with the asset; do not infer it from the product photo.
* **OTAA versus ABP.** OTAA is recommended for production because the session keys are derived at join and the device can rejoin. ABP is useful for a lab gateway or a migration from an old network, but it loses replay protection if the frame counter resets. Whichever mode is chosen, make the network-server configuration and the ToolBox configuration agree.
* **AppEUI, AppKey and the Q4 2025 rule.** The AppEUI is `24E124C0002A0001`. The AppKey default changed for units produced since Q4 2025 to the DevEUI repeated twice; older units use the legacy Milesight global key. The join-server log distinguishes a wrong key (MIC failure) from a wrong band or gateway (no JoinRequest at all). Store the AppKey in the network server and the asset register, never in a screenshot or public ticket.
* **Class and receive windows.** Class C behaviour determines when the device listens for a downlink. On Class A, a queued command is delivered only after the next uplink; on Class C, the receiver is normally open between uplinks. Schedule downlinks with that in mind, and do not expect an immediate response to a downlink command sent to a sleeping Class A device. The command-response section later in this guide gives the expected reply bytes.
* **ADR and data rate.** Adaptive Data Rate is normally enabled on fixed outdoor or ceiling-mounted sensors with a stable gateway path. In a dense indoor deployment or a moving asset, ADR can push the device to a fast data rate with poor headroom, or leave it at a slow rate after the environment changes. Start with a conservative data rate, record the RSSI/SNR, and only then let ADR take over. Battery estimates in this guide are quoted at specific spreading factors, so an ADR change changes the battery forecast.
* **Confirmed versus unconfirmed uplinks.** Most periodic reports are unconfirmed to conserve battery and airtime. Threshold alarms may be configurable as confirmed, and downlink commands are confirmed by the device's reply. Do not set every report to confirmed unless the application truly needs an acknowledgement per sample: the retransmission cost is visible in the battery budget.
* **Downlink queue and duty cycle.** The device is a low-power sensor, not a real-time actuator. A downlink sent while the device is asleep waits in the server queue; if the queue is full, older commands are dropped. Send one configuration change at a time, read the reply, and only then send the next. In the EU868 band the downlink duty cycle is tight, so a batch of twenty commands in a row is slower than the same commands spaced over a few reporting intervals.
* **FPort and decoder boundary.** Application payloads and command replies use FPort 85. MAC commands, join requests and join accepts are handled by the network server and are not application data. If a decoder is installed on the wrong port, the server will show raw bytes and no decoded fields; if a MAC command is fed to the application decoder, it will usually fail silently. Keep the decoder versioned alongside the dashboard and record it in the asset register.
* **Clock and timestamps.** History records carry a device timestamp derived from the device clock. Some commands set the UTC offset and DST, and time-point history requests use the device time base. Check the guide's time-zone command for the model, and remember that a timestamp is not a substitute for the network-server receive time when diagnosing latency, because the device clock can drift between syncs.
* **Firmware and regional certification.** Use only firmware published for the exact model and band. Do not cross-flash a sibling model to gain a feature; the sensor complement and the RF front end differ. Keep the firmware version with the configuration record so a future support case can be reproduced.

### Decoder implementation checklist

Milesight payloads use a channel-type-value structure: one byte for the channel, one byte for the data type, then a fixed or variable number of data bytes. Numbers are little-endian, signed where the guide says signed, and scaled by the divisor given in the table (10 for temperature, 2 for humidity, 100 or 1000 for gas concentration). The following checklist catches nearly every decoder defect seen in the field.

* **Split on the declared lengths, not on assumptions.** A frame may contain only the channels that changed or only the channels supported by that model. Never index a fixed byte offset and never assume a periodic frame has the same length as the previous one. Walk the buffer: read channel and type, then consume the length defined for that channel/type pair.
* **Mask and sign correctly.** Temperature is usually a signed 16-bit integer divided by 10; humidity is often one byte divided by 2, or an unsigned 16-bit value divided by 2 on some models. A negative temperature decoded as 6553.5 °C is a signed/unsigned bug, not a sensor fault. Apply the sign before dividing.
* **Respect the error sentinels.** Milesight uses values such as `0x8001`, `0x8002`, `0x8003`, `0xffff` and `0xff` to mean sensor error or over-range rather than a real measurement. A decoder that divides `0x8001` by 10 and publishes 3276.9 °C will poison a dashboard. Emit `null` with an error reason instead.
* **Treat `ff` as configuration, not measurement.** Channel `ff` carries basic information, TSL version, reset events and command replies. It must be routed to a diagnostic topic, not merged into the telemetry topic as if it were a sensor value.
* **Keep the raw frame.** Store the original hexadecimal payload alongside the decoded values. When a firmware revision adds a channel, the raw frame is the evidence needed to extend the decoder without a site visit.
* **Unit-test the published examples.** Every worked decode in this guide is a test vector. Put them in the decoder repository as assertions, including the alarm and error frames as well as the happy-path periodic report. A decoder change that breaks one of these should never reach production.
* **Version and sign the decoder.** Record the commit or version in the network-server configuration. Milesight publishes reference decoders in the `Milesight-IoT/SensorDecoders` GitHub repository; treat that repository as a reference implementation to review and test, not as an unreviewed dependency.

### Firmware, security, spares and end of life

A LoRaWAN sensor is a long-lived field asset, so the operational plan matters as much as the first join. Keep a spare of the same model and band on the shelf, pre-configured except for DevEUI and keys, so a failed unit can be swapped without waiting for an international order. Store join keys and NFC passwords in a secrets manager and restrict who can read them. When a unit is retired, delete its keys from the network server, remove it from the dashboard and wipe the configuration before the hardware leaves the organisation. Keep the firmware version and the datasheet revision with the asset record; a future accuracy question is far easier to answer when the revision is known.

For deployments that use FUOTA, schedule the update outside critical reporting windows, confirm the device is on mains or has adequate battery, and read back the version after the update. Do not assume that a successful FUOTA transfer means every sensor channel survived: run the full payload test after the reboot. For deployments that do not use FUOTA, check the installed firmware against the download centre at handover and record the decision not to update.

Spare parts and accessories should be ordered with the exact band and connector type. A probe, antenna or mounting bracket that fits mechanically can still be wrong electrically. Keep the packing list with the asset record and photograph the label of every installed unit. If the site has a change-control process, add the gateway, network server, decoder and dashboard as dependencies of the sensor, so a gateway firmware change triggers a regression check of the sensor payload.

### Downloads, revisions and validation trail

The table at the end of this page lists the product page, datasheet, user guide and decoder repository for this family. Before quoting a specification, open the current revision on Milesight's resource server and check the revision date printed on the first page; before troubleshooting a command, confirm the firmware version because Milesight adds channels and downlinks in minor revisions. The OpenELAB retailer comparison workbook is a purchasing snapshot, not a technical specification: use it to find a seller and an order code, then confirm the band and revision with the seller in writing.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [GS301 odor detector](milesight-gs301-bathroom-odor-detector.md) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
