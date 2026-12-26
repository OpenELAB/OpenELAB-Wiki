---
description: >-
  Milesight TS201 LoRaWAN probe sensor guide: Temperature and TH versions,
  DS18B20 or CMOSens probe, one 5-pin M12 connector, -40 to 125 C probe range,
  2700 mAh battery, EN12830, payload and history dec
keywords:
  - Milesight TS201
  - TS201 temperature sensor
  - TS201 TH
  - TS201 payload
  - TS201 user guide
  - TS201 datasheet
  - TS201 D2D
  - TS201 battery life
  - TS201 history data
  - TS201 downlink commands
  - TS201 M12 probe
  - cold chain temperature sensor
  - EN12830 temperature sensor
  - FPort 85
  - Milesight probe sensor
  - TS201 calibration
---

# Milesight TS201 LoRaWAN Temperature and Humidity Probe Sensor: Payload, D2D and Downlinks

{% hint style="info" %}
**The Milesight TS201 is a single-probe, EN12830 LoRaWAN temperature sensor in Temperature (DS18B20) and TH (CMOSens) versions, with one 5-pin M12 connector, a −40…125 °C probe range and a −30…55 °C device range. The 2700 mAh ER14505 gives about 8–10 years at SF7 or 2.7–3 years at SF10 in the 10-minute files. It adds 4000-entry storage, retransmission, D2D controller/agent mode and FUOTA; it is not a dual-channel device.**
{% endhint %}

### What the TS201 is — and what it is not

The Milesight **TS201** is a LoRaWAN probe sensor for cold-chain, refrigeration and industrial temperature monitoring. It consists of a compact IP67 transceiver with one **5-pin M12 A-coded male connector** and a detachable probe cable. Two versions are sold: the **TS201 Temperature** version uses a DS18B20 temperature probe and measures **−40…125 °C**; the **TS201 TH** version uses a CMOSens temperature/humidity probe and measures temperature over the same range plus **0…100 % RH**. Both versions report temperature, and the TH version adds humidity.

![Milesight TS201 case and probe](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts201/ts201-temperature-sensor-case.png)

_The TS201 transceiver with its detachable M12 probe cable. The probe is replaceable, which makes self-calibration or a damaged-cable swap practical. Image: Milesight product page._

![TS201 in cold-chain monitoring](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts201/ts201-temperature-sensor-cold-chain.png)

_The intended deployment is cold-chain storage and transport, pharmaceutical refrigeration and other temperature-controlled spaces where a probe can be placed in the measured medium. Image: Milesight product page._

**What it is not.**

* **Not a dual-channel sensor.** The retailer workbook calls TS201 a “dual-channel temperature sensor”, but the datasheet shows **one M12 connector and one probe per unit**. A TS201 Temperature unit measures temperature; a TS201 TH unit measures temperature and humidity from the same probe. It is not two independent temperature channels like the TS302. If two points need simultaneous measurement, order two TS201s or a TS30x TS302 with two probes.
* **Not a logger whose electronics can go where the probe goes.** The **probe** is rated to −40…125 °C, but the **TS201 device itself** is rated to **−30…55 °C**. The electronics stay outside the extreme zone; only the probe and cable enter it. Do not put the housing in an oven, autoclave, cryogenic freezer or steam line.
* **Not an ambient room sensor.** The probe is designed to be placed in the target medium — a refrigerator, cold room, pipe clamp, product simulator or thermal buffer. In free air it samples the air near the probe tip, but the housing should be mounted where its own −30…55 °C limit is respected.
* **Not a wired mains device.** It runs from one 2700 mAh ER14505 Li-SOCl₂ cell. There is no mains input and no USB power socket in operation.
* **Not a D2D-only device.** It supports LoRaWAN and Milesight D2D data transmission/controller functions. LoRaWAN is still needed for normal reporting, network management and firmware; D2D is an optional local control path.
* **Not a safety SIL-rated instrument.** EN12830 and IP67 suit food/pharma cold-chain monitoring, but the TS201 is not certified as a safety instrument for lethal temperatures, explosive atmospheres or medical device control.
* **Not a high-humidity condensing sensor.** The TH probe measures 0…100 % RH, while the **device** operating humidity is 0…95 % non-condensing. A condensing environment needs a protective probe arrangement and a site-specific evaluation.
* **Not a permanent immersion probe for every liquid.** IP67 protects the unit against temporary immersion and dust, but the datasheet does not list chemical compatibility for acids, solvents, saline, food fats or fuels. Confirm the wetted materials (316 or 304 stainless steel, TPE cable) before use, and do not submerge the transceiver.

### Versions, order codes and box contents

| Version           | Probe / sensing                               | Key difference                                                            | Retailer listing (18 Dec 2026)       |
| ----------------- | --------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------ |
| TS201 Temperature | DS18B20 temperature probe, 5-pin M12          | −40…125 °C; ±0.5 °C from −10…85 °C, ±2 °C outside; 0.1 °C resolution      | `MIL-TS201-868` **€64.14** incl. VAT |
| TS201 TH          | CMOSens temperature/humidity probe, 5-pin M12 | Temperature −40…125 °C; RH 0…100 %; ±2 % RH at 25 °C; 0.5 % RH resolution | Confirm SKU with seller              |

| Item                         | Detail                                                                                               |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| Connector                    | 1 × 5-pin M12 A-coded male connector                                                                 |
| Probe cable                  | Approximately 1.5 m; confirm the exact length and probe style with the order                         |
| Probe material               | Stainless steel 316 (temperature) and 304 (TH) variants; TPE cable                                   |
| Battery                      | 1 × 2700 mAh ER14505 Li-SOCl₂                                                                        |
| Device operating environment | −30…55 °C; 0…95 % RH non-condensing; IP67                                                            |
| Device dimensions / mass     | 58 × 65 × 25 mm; 70 g device, about 25–26.5 g probe/cable                                            |
| Local interface              | Status LED, external power button, NFC configuration                                                 |
| Radio                        | LoRaWAN 1.0.2/1.0.3, OTAA/ABP, Class A, FPort 85, AppEUI `24E124C0002A0001`                          |
| Bands                        | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4                                    |
| Transmit power               | 16 dBm at 868 MHz, 22 dBm at 915 MHz, 19 dBm at 470 MHz                                              |
| Advanced features            | 4000-entry storage, retransmission, retrievability, abrupt-change alarm, D2D controller/agent, FUOTA |
| Approvals                    | CE, FCC, EN12830, RoHS                                                                               |

The retailer's single row at **€64.14** is the EU868 TS201 Temperature listing. The TH version, probe length/style, spare probe and mounting accessories are separate purchasing decisions; confirm them in writing. There is no price for a second measurement channel because the TS201 does not have one.

### Specifications and accuracy

| Parameter                      | TS201 Temperature                                           | TS201 TH                                                   |
| ------------------------------ | ----------------------------------------------------------- | ---------------------------------------------------------- |
| Temperature principle          | DS18B20 digital                                             | CMOSens-MEMS                                               |
| Temperature range              | −40…125 °C                                                  | −40…125 °C                                                 |
| Temperature accuracy (typical) | ±0.5 °C from −10…85 °C; ±2 °C from −40…−10 °C and 85…125 °C | ±0.3 °C (−40…0 °C); ±0.2 °C (0…60 °C); ±0.5 °C (60…125 °C) |
| Temperature resolution         | 0.1 °C                                                      | 0.1 °C                                                     |
| Temperature drift              | DS18B20 package drift; confirm at the operating temperature | Typical <0.03 °C/year (datasheet)                          |
| Humidity range                 | —                                                           | 0…100 % RH                                                 |
| Humidity accuracy              | —                                                           | Typical ±2 % RH at 25 °C                                   |
| Humidity resolution            | —                                                           | 0.5 % RH                                                   |
| Humidity drift                 | —                                                           | Typical <0.2 % RH/year                                     |
| Probe                          | Stainless steel, food grade                                 | Stainless steel, food grade                                |
| Cable                          | TPE                                                         | TPE                                                        |
| Ingress protection             | IP67 (device and probe assembly as documented)              | Same                                                       |

**Read the temperature uncertainty by region.** The DS18B20 version is at its best only from −10 to 85 °C (±0.5 °C). Between −40 and −10 °C, and between 85 and 125 °C, accuracy degrades to ±2 °C. That matters for a −30 °C freezer: a −2 °C error is large relative to a tight cold-chain window. For deep-cold or narrow-tolerance work, use a calibrated TH probe or a different sensor with a specified cold accuracy and calibration certificate.

**Humidity is a typical 25 °C figure.** ±2 % RH at 25 °C does not mean ±2 % at every temperature and humidity. The datasheet notes temperature dependence. The 0.5 % resolution is finer than the accuracy; a 0.5 % step does not mean the true humidity is known to ±0.5 %. Keep the probe out of direct condensation and avoid long-term saturation, which ages polymer humidity sensors.

**Probe range is not housing range.** The 125 °C probe specification is useful when the probe is in a hot process and the transmitter is mounted outside the heat. The **transceiver stops at 55 °C and −30 °C**. A common design error is to mount the whole unit inside the refrigerated box or oven because the probe supports it. Plan a cable route through a sealed penetration or door gasket, and mount the transceiver in the ambient space.

### Hardware, M12 connector and probe care

The TS201 has a 5-pin M12 A-coded male connector on the transceiver, and the supplied probe cable mates to it. The connector is the mechanical and electrical weak point in a wash-down or vibration environment: seat it fully, hand-tighten the coupling, and provide strain relief so the cable weight does not hang from the pins. Do not pull the cable to disconnect it; unscrew the locking ring.

The status LED indicates power and alarm states. The external power button wakes the device and can trigger a collect/report depending on configuration; the button can be locked with `f9 69`. NFC is on the housing for ToolBox configuration. The battery compartment is designed for IP67; opening it in a wet or dusty area can introduce moisture. Replace the ER14505 with a fresh Li-SOCl₂ cell only and reseal carefully.

**Probe placement.** For air in a refrigerator, place the probe away from the evaporator and fan, in a representative position, and use a thermal buffer or product simulator where the validation requires product-like response. For a pipe, use a clamp or thermowell appropriate to the pipe diameter; do not strap the bare probe to an uninsulated pipe and expect the air temperature. For a liquid, confirm material compatibility and use a thermowell or protected probe; do not put the transceiver in the liquid. For a door or drawer, route the cable so the gasket does not crush it.

**Self-calibration.** The detachable probe is designed to be removed for calibration in a reference bath. Removing the probe reports a probe ID packet and can trigger an invalid/failure state; reconnecting a new probe also triggers an identification packet. Record the probe ID and calibration date. A TS201 temperature probe calibrated in a dry-block or bath has a known correction; apply the correction in the network server or the `ff ea` calibration offset, not twice in both places.

### Battery behaviour and deployment life

The TS201 uses one **2700 mAh ER14505 Li-SOCl₂** cell. At a **10-minute interval and 25 °C**, the datasheet estimates:

* **Temperature version:** about **8.2 years at SF7** on EU868 and US915; about **2.7 years at SF10** on EU868 and US915.
* **TH version:** about **9 years at SF7 EU868**, **2.8 years at SF10 EU868**, **10 years at SF7 US915**, and **3 years at SF10 US915**.

These are laboratory estimates with a standard battery. The TH version draws more sensor power yet has slightly longer quoted life in some configurations because the figures come from different duty-cycle assumptions; do not compare them as a guaranteed ordering. The big lever is spreading factor: SF10 cuts the headline by roughly a factor of three. The other levers are report interval, collection interval, retransmission after outages, D2D transmit activity and cold temperature.

ER14505 cells are designed for low-current, long-life applications, not high pulse loads. At −30 °C their internal resistance rises and the voltage sag can make the battery gauge drop or the radio fail a join. Keep the transceiver within its operating range, pre-warm a cold battery during commissioning, and avoid very frequent transmissions in a freezer. If the application requires continuous high-rate reporting at −30 °C, use an externally powered design rather than expecting the ER14505 to behave like a lithium-ion pack.

### Commissioning, NFC and the first join

The detailed commissioning sequence is shared with the other Milesight pages; the TS201-specific steps are:

1. **Identify the version and probe.** Check the label and probe model: Temperature (DS18B20) or TH (CMOSens). The same DevEUI/AppEUI process applies, but only the TH unit has a humidity channel. Record the probe ID from the join/basic-info frame.
2. **Connect the M12 probe before powering up.** Seat the connector, tighten the ring and check the probe ID. A probe that is disconnected or invalid reports `ff a0` with the failure pattern. Do not configure alarms until the probe is recognised.
3. **Set LoRaWAN parameters.** AppEUI `24E124C0002A0001`, FPort 85, correct band and channel mask, OTAA normally. Since Q4 2025 the default AppKey is **DevEUI + DevEUI**; earlier devices use `5572404C696E6B4C6F52613230313823`.
4. **Sync time and time zone.** History records carry the device timestamp. Sync ToolBox time, set `ff bd`, and confirm the decoded timestamp against a known report. A 23:00 UTC record shown as 23:00 local when the site is UTC+8 indicates a time-zone setup error.
5. **Set report/collection intervals and storage.** The report interval uses `ff 8e` in **minutes**; collection uses `ff 02` in seconds. Enable storage (`ff 68 01`) and retransmission (`f9 0d`) if outages must be backfilled. Do not confuse the report interval with the TC201's older `ff 03` seconds command — TS201 uses `ff 8e`.
6. **Configure thresholds and alarm policy.** Set temperature and humidity threshold conditions (`f9 0b`), shift/abrupt-change thresholds (`f9 0c`), alarm repeat count (`ff f2`) and dismiss report (`ff f5`). The TH version adds humidity conditions.
7. **Test the probe and alarms in controlled conditions.** Use a warm-hand or reference bath to raise the probe across the threshold; confirm the alarm type (`83 67` temperature or `84 68` humidity), the LED and the server state. Then lower it and confirm the dismiss report. Restore production values and read them back.
8. **Mount the housing outside the extreme environment.** Install the probe at the measurement point, strain-relieve the cable, and check RSSI/SNR at the transceiver's final location. A probe in a metal refrigerator with the radio inside the door is a very different RF problem from a radio mounted on the outside.

### Uplink payload: basic information and probe ID

The TS201 uses the standard Milesight Channel + Type + Data layout. Parameters are little-endian. FPort 85. A basic-information packet is sent on join, and a probe-ID packet is sent when the probe is removed or changed.

| Channel/type | Bytes | Meaning                                                          |
| ------------ | ----- | ---------------------------------------------------------------- |
| `ff 0b`      | 1     | Power-on indicator (`ff`)                                        |
| `ff 01`      | 1     | Protocol version, e.g. `01` = V1                                 |
| `ff 09`      | 2     | Hardware version                                                 |
| `ff 0a`      | 2     | Software version                                                 |
| `ff 0f`      | 1     | Device type: 00 Class A, 01 Class B, 02 Class C, 03 Class C-to-B |
| `ff 16`      | 8     | Serial number                                                    |
| `ff ff`      | 2     | TSL version                                                      |
| `ff fe`      | 1     | Reset report (`ff`)                                              |
| `ff a0`      | 9     | Probe ID                                                         |

A documented basic-info example is `ff0bff ff0101 ffff0101 fffeff ff166809e08056200001 ff090100 ff0a0102 ff0f00 ffa0112883c2b50f000043`.

The `ff a0` probe-ID layout is 9 bytes after the type: byte 1 identifies the version/probe class; the remaining eight bytes carry the ID. The guide shows:

* Temperature version: `11 + DS18B20 probe ID`.
* TH version: `12 00 00 00 00 + probe ID` (the example prints the ID pattern in the manual; treat the exact insertion of the zero padding as firmware-specific and preserve all nine bytes).

The worked example `ff a0 11 28 4f a8 b5 0f 00 00 43` decodes to a DS18B20 probe ID. When the reported ID is all `ff` bytes, the guide states **acquisition failure** — the probe is disconnected, damaged or not recognised. In that case, publish `null`, raise a maintenance alert and do not use the temperature/humidity values.

### Periodic temperature and humidity decoding

The periodic frame reports battery, temperature and (on TH) humidity. Example Temperature version: `017564 03671101`.

| Bytes         | Decode             | Result        |
| ------------- | ------------------ | ------------- |
| `01 75 64`    | 0x64               | Battery 100 % |
| `03 67 11 01` | 0x0111 = 273 × 0.1 | **27.3 °C**   |

Example TH version: `017564 03671101 046850`.

* `03 67 11 01` → 27.3 °C, same as above.
* `04 68 50` → 0x50 = 80 × 0.5 = **40.0 % RH**.

**Three decoder traps:**

1. `03 67` is a **signed** INT16 divided by 10. A −6.7 °C reading is `0xffbd`; interpreting it as unsigned gives 6553.3 °C.
2. `04 68` is a **UINT8 divided by 0.5** (multiply by 0.5), not a 16-bit value and not /10. The one-byte humidity is a legacy layout from the family; a newer template that expects two bytes will consume the next channel.
3. The temperature scale is fixed in °C in the report even if ToolBox displays °F. The process value used for alarms and the value sent on the wire can therefore differ in unit; read the user guide's unit note before changing `ff eb`.

An over-range or collection failure is reported in the dedicated `b3`/`b4` alarm frames, not by inventing a temperature from an out-of-range sentinel. For the TH version, a value of `0xff` in the 8-bit humidity field is an error/over-range indicator; publish `null` and an error reason.

### Alarm frames

| Alarm                    | Frame                            | Example and decode                                                            |
| ------------------------ | -------------------------------- | ----------------------------------------------------------------------------- |
| Temperature abnormal     | `b3 67` + status                 | `b3 67 01` = temperature over-range report; `00` = abnormal collection report |
| Humidity abnormal        | `b4 68` + status                 | `b4 68 01` = humidity over-range; `00` = abnormal collection                  |
| Temperature threshold    | `83 67` + temp + status          | `83 67 34 01 01` → `0x0134 = 308 × 0.1 = 30.8 °C`, status `01` alarm          |
| Humidity threshold       | `84 68` + humidity + status      | `84 68 4e 01` → 0x4e = 78 × 0.5 = 39.0 % RH, status `01` alarm                |
| Temperature shift/change | `93 67` + temp + change + 02     | `93 67 fa 00 07 00 02` → 25.0 °C, change 0.7 °C, status 02                    |
| Humidity shift/change    | `94 68` + humidity + change + 02 | Same structure, humidity values ×0.5                                          |

The threshold status byte is `00` for dismiss and `01` for alarm. The shift alarm's final status is `02`. For the abnormal report, `00` means collection failure, not a valid zero; `01` means over-range. A server should route these to a diagnostic/error topic and set the value to `null`.

**Shift is a rate-of-change alarm, not a threshold crossing.** `93 67 fa 00 07 00 02` says 25.0 °C now and a 0.7 °C change; it does not say the absolute temperature is out of range. The guide's threshold table sets the shift threshold in °C (max 0.1–100 °C) and the alarm is triggered when the change exceeds it. A fast door opening can trigger this alarm even when the product is still cold enough. Use it for door/defrost/fault detection, not as a substitute for the absolute limit.

### Historical records and retrieval

The TS201 stores up to **4000 entries**. History and retransmission frames use `20 ce` with a **9-byte** record:

| Byte(s) | Meaning                                                                                    |
| ------- | ------------------------------------------------------------------------------------------ |
| 1–4     | Unix timestamp, UINT32, seconds                                                            |
| 5       | Sensor type: `01` temperature sensor, `02` TH sensor                                       |
| 6–7     | Temperature, INT16 × 0.1 °C                                                                |
| 8       | Relative humidity, UINT8 × 0.5 % RH (TH only)                                              |
| 9       | Status bits: lower nibble report type; bits 4–5 humidity state; bits 6–7 temperature state |

Report types in the lower nibble: `0001` periodic, `0010` temperature alarm, `0011` temperature alarm dismiss, `0100` humidity alarm, `0101` humidity alarm dismiss, `0110` collect-and-report immediately. Status bits: `00` normal, `01` humidity collection abnormal, `10` humidity over-range; `01` temperature collection abnormal, `10` temperature over-range in the respective high bits.

Worked TH history example: `20 ce 0d 75 5b 63 02 bd ff 2e 01`.

| Bytes         | Decode                           |
| ------------- | -------------------------------- |
| `0d 75 5b 63` | Unix `0x635b750d = 1666938125 s` |
| `02`          | TH sensor record                 |
| `bd ff`       | 0xffbd = −67 × 0.1 = **−6.7 °C** |
| `2e`          | 46 × 0.5 = **23.0 % RH**         |
| `01`          | Normal + periodic report         |

For a temperature-version record the sensor type is `01`; byte 8 may be absent or unused depending on firmware/record construction. The guide's fixed 9-byte record is safer to parse by position only after checking the sensor type and firmware; never assume a TH/ temperature record has the same length if the decoder is shared with another sensor family. Use the raw record length and the sensor type to validate.

**History enquiry.** `fd 6b` takes a 4-byte time point, `fd 6c` an 8-byte start/end range, and `fd 6d ff` stops a query. The reply is `fc 6b`/`fc 6c` with `00` success, `01` invalid time/range, `02` no data. A successful query uploads records at the retrievability interval, at most **300 per range**. The point query returns the closest record within the reporting interval, not necessarily an exact timestamp.

### Downlink command reference

All commands are on FPort 85. The TS201 uses `ff` for general settings, `f9` for newer sensor/D2D/query functions, and `fd`/`fc` for history.

#### General settings

| Function                      | Command                        | Format / example                                                                           |
| ----------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------ |
| Reboot                        | `ff 10 ff`                     | Reboots; configuration retained                                                            |
| Collect interval              | `ff 02` + 2 B                  | UINT16 seconds                                                                             |
| Report interval               | `ff 8e` + 3 B                  | Byte 1 `00`; bytes 2–3 UINT16 **minutes**. `ff 8e 00 14 00` = 20 min.                      |
| Data storage                  | `ff 68` + 1                    | `00` disable, `01` enable                                                                  |
| Retransmission                | `f9 0d` + 3 B                  | Byte 1 enable; bytes 2–3 interval seconds, 30–1200, default 600. `f9 0d 01 64 00` = 100 s. |
| UTC time zone                 | `ff bd` + 2 B                  | INT16/60 min. `ff bd 10 ff` = −240/60 = UTC−4.                                             |
| Temperature unit              | `ff eb` + 1                    | `00` °C, `01` °F (display/configuration; report remains °C)                                |
| Button lock                   | `f9 69` + 1                    | `00` disable; `01` turn-off lock; `02` collect/report lock; `03` both                      |
| Probe ID enquiry              | `f9 31 00`                     | Returns `ff a0` probe ID                                                                   |
| ACK resend times              | `f9 32` + 3 B                  | Bytes 1–2 `0000`; byte 3 0–10, default 1                                                   |
| Alarm reporting times         | `ff f2` + 2 B                  | UINT16, 1–1000                                                                             |
| Alarm dismiss report          | `ff f5` + 1                    | `01` enable, `00` disable                                                                  |
| LED threshold alarm indicator | `f9 6a` + 1                    | `01` enable, `00` disable                                                                  |
| Configuration enquiry         | `f9 6f` + index                | See table below                                                                            |
| History point/range/stop      | `fd 6b` / `fd 6c` / `fd 6d ff` | Same history format as other Milesight sensors                                             |
| Retrievability interval       | `ff 6a` + 3 B                  | Byte 1 `01`; UINT16 seconds, 30–1200, default 60                                           |

The TS201's `ff 8e` report interval is **minutes** while collection `ff 02` is **seconds**. That is a classic cross-family mistake: earlier AM/EM pages use `ff 8e` as minutes too, but other commands (`ff 03`, `ff 6a`) are seconds. Verify the example: `ff8e001400` → `0x0014 = 20`, so 20 minutes.

#### Calibration

`ff ea` is 3 bytes: byte 1 selects temperature or humidity and enable/disable; bytes 2–3 are the calibration value.

* `80` = temperature enable, `00` = temperature disable; value INT16 × 0.1 °C, range −200…1000.
* `81` = humidity enable, `01` = humidity disable; value INT16 × 0.5 % RH, range −100…100.

Example: `ff ea 80 64 00` → enable temperature calibration, `0x0064 = 100 × 0.1 = +10.0 °C`. That is a large offset; use a traceable reference and record why. For humidity, `ff ea 81 14 00` would apply `0x0014 = 20 × 0.5 = +10 % RH` under the guide's rounding; verify the current firmware's scale before writing a non-zero value.

#### Thresholds and shift alarms

**Threshold alarm `f9 0b`** — 7 bytes:

`type (01 temp / 03 humidity) + condition (01 below, 02 over, 03 within, 04 below-or-over) + max (2 B) + min (2 B) + enable (1 B)`

Example `f9 0b 01 02 72 01 00 00 01`: temperature, over, max 0x0172 = 370 × 0.1 = **37.0 °C**, min 0, enabled. To set a below alarm, change the condition byte to `01`. To set a band, use `03` within or `04` outside and fill both min and max; an unfilled bound means 0, which is an unintended alarm or disable depending on firmware. Set both bounds explicitly and read back.

**Shift threshold `f9 0c`** — 4 bytes:

`type (02 temperature / 04 humidity) + max (2 B) + enable (1 B)`

Temperature max is INT16 × 0.1 °C, range 0.1–100 °C; humidity max is UINT8 × 0.5 % RH. Example temperature shift of 2.0 °C: `f9 0c 02 14 00 01`. The guide's table says humidity is UINT8 × 0.5; verify whether byte 3 is the only humidity byte or part of a 16-bit value on your firmware, and test with a bench change.

#### Configuration enquiry (`f9 6f`)

The TS201 can report its current settings by index. The documented indices are: `01` temperature unit, `02` button lock, `03` D2D data, `04` D2D controller, `05`–`0a` D2D controller conditions, `0b`/`0c` temperature/humidity calibration, `0d`–`10` thresholds and shifts, `11` LED indicator, `12` collect interval, `13` report interval, `14` dismiss report, `15` alarm times, `16` retransmission, `17` storage, `18` retrievability, `19` ACK resend. Use this after a batch configuration to verify values without opening the housing.

### D2D data transmission and controller mode

Milesight D2D lets one LoRaWAN device send a short command directly to another Milesight D2D agent without a gateway in the path. The TS201 can be a **D2D data sender** and a **D2D controller**. This is useful for a local relay, fan or alarm beacon that must react even if the network server is temporarily unavailable.

| Setting                  | Command       | Notes                                                                                                                                                                                                         |
| ------------------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D2D data transmission    | `f9 63` + 4 B | Byte 1 enable; byte 2 LoRa uplink enable; byte 3 data select (01 temperature, 02 humidity, 03 both per current guide — verify the 03 description, which is printed inconsistently)                            |
| D2D controller enable    | `f9 66` + 1   | `01` enable, `00` disable                                                                                                                                                                                     |
| D2D key                  | `ff 35` + 8 B | First 16 hex digits; last 16 digits are fixed `0`. `ff 35 12 34 56 78 12 34 56 78`                                                                                                                            |
| D2D controller condition | `ff 96` + 8 B | Byte 1 condition (01 temp threshold, 02 temp dismiss, 03 temp shift, 04 humidity threshold, 05 humidity dismiss, 06 humidity shift); byte 2 enable; byte 3 LoRa uplink; bytes 4–5 command; bytes 6–8 `000000` |

Example from the guide: `ff 35 12 34 56 78 12 34 56 78` sets key `12345678123456780000000000000000`. `ff 96 01 01 01 01 00 00 00 00` enables temperature-threshold trigger, LoRa uplink and D2D command `0001`.

**Security and coexistence.** The D2D key must match the receiving agent, but it is separate from the LoRaWAN AppKey. Do not reuse the LoRaWAN key as the D2D key. D2D messages are local radio traffic; a jammed or busy channel fails just as a LoRaWAN uplink does. Keep LoRaWAN reporting enabled if the dashboard needs a record of every event. The guide warns that D2D activity increases uplink traffic and shortens battery life. In a cold-chain cabinet, the D2D receiver must still be in range and powered; do not assume D2D replaces a gateway for remote monitoring.

### Installation and deployment scenarios

**Pharmacy refrigerator.** Place the probe in a thermal buffer or representative product position, route the cable through the door gasket without crushing it, and mount the TS201 housing outside the cold space or at the top where the device stays within −30…55 °C. Set a temperature threshold at the pharmacy's validated range and a shift threshold for door/defrost events. Use the TH version only if humidity is part of the validation; otherwise the DS18B20 version is the simpler choice.

**Cold room and walk-in freezer.** The device housing can sit just outside or inside the room depending on temperature. At −30 °C the housing is at its limit; at −40 °C it is out of specification even though the probe supports −40. If the room is −40 °C, keep the TS201 in a warmer vestibule and run the probe cable through a sealed penetration, or use a sensor with a lower device rating.

**Refrigerated transport.** Secure the housing and strain-relieve the cable against vibration. The probe should be in a product simulator, not touching the bare evaporator. Check cellular/gateway coverage on the route; the TS201 is LoRaWAN, not cellular, so a truck may need a mobile gateway or a different connectivity product. Do not expose the transceiver to wash-down or condensation.

**Server room, laboratory and HVAC.** The TS201 is a probe sensor, not a room display. It can monitor a pipe, duct, bath or equipment surface with an appropriate probe arrangement. For room temperature/humidity, the EM/AM families are better suited. For high-temperature equipment, keep the transceiver outside the heat and choose a probe rated for the process.

**Two-point monitoring.** Because the TS201 has one connector, a two-point installation needs two devices. The TS302 is the two-channel alternative where both probes are supported by that family's probe range and its IP65/LCD design suits the site; this TS201 page does not treat a single TS201 as dual-channel.

### Acceptance-test checklist

* [ ] Version and probe type recorded (Temperature DS18B20 vs TH CMOSens).
* [ ] Probe ID decoded; all-F failure rule understood and tested by disconnecting/reconnecting on the bench.
* [ ] DevEUI, AppEUI, AppKey, FPort 85 and band match the network server.
* [ ] Report interval `ff 8e` in minutes and collect interval `ff 02` in seconds read back.
* [ ] Storage/retransmission enabled and query limits (300 records) documented.
* [ ] Temperature threshold, shift threshold and TH humidity threshold tested with a reference change.
* [ ] Alarm dismiss, status codes, LED and server alert cleared.
* [ ] Probe located in representative medium; transceiver outside −30…55 °C extremes.
* [ ] M12 connector locked and cable strain-relieved; gasket not crushed.
* [ ] RSSI/SNR at final mounting; battery and firmware recorded; calibration traceability filed.

### Troubleshooting table

| Symptom                                                | Likely cause                                               | Check / fix                                                                                |
| ------------------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Temperature reads about 6553 °C                        | Unsigned decode of negative INT16                          | Use signed `03 67` /10; test with `bd ff` = −6.7 °C.                                       |
| Humidity is 10× too high or missing                    | `04 68` decoded as /10 or 16-bit                           | It is one byte × 0.5. Check the TH version and firmware record.                            |
| Probe ID all `ff`                                      | Disconnected, damaged or incompatible probe                | Reseat M12, inspect pins/cable, replace probe; publish null.                               |
| No humidity channel                                    | Temperature version or TH probe not recognised             | Confirm the label and `ff a0`; the Temperature version cannot report RH.                   |
| Alarm repeated only once                               | Threshold alarm sends on event, dismiss is separate        | Check `ff f2` repeat count and `ff f5` dismiss enable; test state transitions.             |
| Temperature offset appears twice                       | Calibration applied in sensor and server                   | Use one correction path; record the offset and reference.                                  |
| History timestamps wrong                               | Clock/time zone not synced                                 | Sync ToolBox, set `ff bd`, compare UTC decode; remember time zone is INT16/60.             |
| Report interval set to 20 but reports every 20 seconds | Sent `ff 8e` as seconds or used old `ff 03`                | TS201 `ff 8e` is minutes and byte 1 is `00`; example `ff 8e 00 14 00`.                     |
| Retransmission interval ignored                        | Wrong subcommand byte or storage off                       | `f9 0d` byte 1 `01`, bytes 2–3 seconds; `ff 68 01` storage first.                          |
| D2D does not fire                                      | Key mismatch, receiver not in range, or condition disabled | Match D2D key with agent; verify `f9 66`, `ff 96`, battery of receiver.                    |
| Battery drains quickly in freezer                      | SF10, frequent reports, D2D, cold ER14505                  | Reduce traffic, improve RF, keep transceiver within range; consider external power.        |
| Housing damaged by heat                                | Device operating limit exceeded                            | Move electronics outside the hot zone; the probe may go to 125 °C but the housing may not. |
| Two sensors show different temperatures                | Probe placement, calibration and response time             | Compare in a stirred reference bath, document offsets, and check thermal contact.          |

### Frequently asked questions

**Is the TS201 dual-channel?** No. The workbook phrase is a naming error: there is one 5-pin M12 connector and one probe. The TS201 TH adds humidity on the same probe; it does not add a second temperature channel.

**What is the difference between the Temperature and TH versions?** The Temperature version uses a DS18B20 probe with ±0.5 °C from −10…85 °C and ±2 °C outside. The TH version uses a CMOSens probe with a narrower mid-range accuracy and adds 0…100 % RH, ±2 % RH at 25 °C. Choose based on the required temperature accuracy and whether humidity is part of the measurement.

**Can I put the TS201 in a −40 °C freezer?** The probe is rated to −40 °C, but the device is only rated to −30…55 °C. Keep the transceiver in a warmer location and route the probe cable; otherwise the electronics are outside specification.

**Can the probe go to 125 °C while the housing is at room temperature?** Yes, that is the intended arrangement, provided the cable and probe are rated for the process and the housing stays within −30…55 °C. Do not mount the housing inside the oven.

**Is it EN12830 certified?** The datasheet lists EN12830 regulatory approval for the TS201 family. That supports cold-chain use, but it is not a substitute for site validation and calibration. Confirm the certificate applies to the exact version and probe.

**How many history records?** 4000. A history query returns at most 300 records per range. Use `fd 6b`/`fd 6c`; `fc` replies report success, invalid range or no data.

**Does it support FUOTA?** Yes, the feature list includes FUOTA. Confirm the gateway Class A scheduling and battery condition before an update, and revalidate the probe ID and calibration after reboot.

**Can it control a relay without a gateway?** The TS201 supports D2D controller and data transmission. Configure the same D2D key, the condition and the 2-byte command, and use a compatible D2D agent. D2D is local and short-range, not a replacement for the LoRaWAN dashboard.

**What is the default AppKey?** DevEUI + DevEUI since Q4 2025; earlier devices use `5572404C696E6B4C6F52613230313823`. AppEUI is `24E124C0002A0001`, FPort 85.

**Can I leave the probe connected while calibrating?** The probe is detachable; remove it at the M12 connector, calibrate in a reference bath, then reconnect. Record the probe ID and apply a single offset either in the server or with `ff ea`, not both.

### Downloads and official references

| Resource             | Purpose                                                 | Link                                                                            |
| -------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| TS201 datasheet      | Version differences, accuracy, battery life, dimensions | `https://resource.milesight.com/milesight/iot/document/ts201-datasheet-en.pdf`  |
| TS201 user guide     | NFC, LoRaWAN, payload, downlinks, D2D, history          | `https://resource.milesight.com/milesight/iot/document/ts201-user-guide-en.pdf` |
| Product page         | Features, images, probe options                         | `https://www.milesight.com/iot/product/lorawan-sensor/ts201`                    |
| Sensor decoders      | Reference decoders (validate against vectors here)      | `https://github.com/Milesight-IoT/SensorDecoders`                               |
| Download centre      | Firmware and current revisions                          | `https://www.milesight.com/iot/resources/download-center/`                      |
| Documentation centre | Datasheets and manuals                                  | `https://www.milesight.com/products/docs/en/`                                   |
| Support portal       | Technical support                                       | `https://support.milesight-iot.com`                                             |

### Source notes and conflicts

This page was written from the **TS201 datasheet**, **TS201 user guide**, the Milesight product page and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026. No TS201 hardware was tested.

1. **Workbook “dual-channel” error.** The datasheet has one M12 connector and one probe per TS201. It is not a two-channel temperature sensor.
2. **Probe vs device temperature range.** Probe −40…125 °C; transceiver −30…55 °C. Do not mount the electronics in the extreme zone.
3. **Accuracy changes outside −10…85 °C.** The DS18B20 version is ±0.5 °C in the middle band and ±2 °C at the extremes; this matters in deep-cold freezers.
4. **Humidity accuracy is typical at 25 °C.** ±2 % RH is not a guarantee across the full temperature range; condensation and saturation age the probe.
5. **`ff 8e` minutes versus `ff 02` seconds.** Report interval and collection interval use different units; a copied AM/EM command can be ten or sixty times wrong.
6. **Humidity frame is 1 byte × 0.5.** Do not decode `04 68` as 16-bit or /10.
7. **History record is 9 bytes.** Sensor type byte 5 determines whether the record is temperature or TH; keep timestamps and status bits rather than treating history as a plain value stream.
8. **D2D data-select wording.** The `f9 63` byte-3 table prints `03` as both “temperature and humidity disable” and presumably enable; verify with the current guide/firmware before relying on the combined option.
9. **Retailer has one row.** `MIL-TS201-868` €64.14; TH version, probe length, spare probe and calibration certificate are separate purchasing items.
10. **No hardware testing.** All examples are from the official documentation and should be verified against the installed firmware and network-server decoder.

### Commissioning the TS201 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every TS201 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. The TS201 uses one M12 probe, not two channels; the probe may reach 125 C while the transceiver is limited to -30 to 55 C. Its report interval ff 8e is in minutes while collect interval ff 02 is in seconds. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook lists MIL-TS201-868 at EUR 64.14 and calls it dual-channel; the datasheet contradicts that label. Confirm the Temperature vs TH version, probe style, accuracy at the operating temperature and calibration certificate.

### LoRaWAN network-server settings that matter

The TS201 is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

* **Regional parameters and band.** Order the band that matches the country. Milesight builds the same sensor family on EU868, US915, AU915, AS923 and other regional plans depending on model, and the band is fixed in hardware. A US915 sensor will not join an EU868 gateway, and the channel mask in the user guide is written for a specific plan. Record the band with the asset; do not infer it from the product photo.
* **OTAA versus ABP.** OTAA is recommended for production because the session keys are derived at join and the device can rejoin. ABP is useful for a lab gateway or a migration from an old network, but it loses replay protection if the frame counter resets. Whichever mode is chosen, make the network-server configuration and the ToolBox configuration agree.
* **AppEUI, AppKey and the Q4 2025 rule.** The AppEUI is `24E124C0002A0001`. The AppKey default changed for units produced since Q4 2025 to the DevEUI repeated twice; older units use the legacy Milesight global key. The join-server log distinguishes a wrong key (MIC failure) from a wrong band or gateway (no JoinRequest at all). Store the AppKey in the network server and the asset register, never in a screenshot or public ticket.
* **Class and receive windows.** Class A behaviour determines when the device listens for a downlink. On Class A, a queued command is delivered only after the next uplink; on Class C, the receiver is normally open between uplinks. Schedule downlinks with that in mind, and do not expect an immediate response to a downlink command sent to a sleeping Class A device. The command-response section later in this guide gives the expected reply bytes.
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

**Related OpenELAB guides:** [Milesight hub](./) · [TS101 insertion probe](milesight-ts101-insertion-temperature-sensor.md) · [TS301 / TS302](milesight-ts301-ts302-temperature-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [GS301 odor detector](milesight-gs301-bathroom-odor-detector.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
