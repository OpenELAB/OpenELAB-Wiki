---
description: >-
  Milesight WS302 sound level sensor guide: 30–120 dBA or 35–120 dBC, ±3 dB, 0.1
  dB resolution, SPL, Leq and Lmax per uplink, A/C weighting, fast time
  weighting, threshold alarm, LoRaWAN payloads and do
keywords:
  - Milesight WS302
  - WS302 sound level sensor
  - MIL-WS302
  - WS302 datasheet
  - WS302 user guide
  - LoRaWAN noise sensor
  - dBA dBC weighting
  - SPL Leq Lmax
  - fast time weighting
  - WS302 payload decoder
  - WS302 threshold alarm
  - decibel sensor
  - ER14505 Li-SOCl2
  - classroom noise monitoring
  - WS302 battery life
  - WS302 installation
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS302 Sound Level Sensor: A and C Weighting, SPL, Leq and Lmax, LoRaWAN Payloads, Threshol

{% hint style="info" %}
**The Milesight WS302 is a LoRaWAN sound-level sensor with an integrated microphone. It measures 30–120 dBA or 35–120 dBC with ±3 dB accuracy between 0 and 45 °C, 0.1 dB resolution and a 30 Hz–8 kHz frequency range, and reports three values per uplink — the current sound pressure level (SPL), the equivalent continuous level (Leq) and the maximum level (Lmax) — on A or C frequency weighting with optional fast time weighting. It is configured over NFC in ToolBox or by downlink, is powered by two 2700 mAh ER14505 Li-SOCl₂ cells and is rated IP30 for indoor use.**
{% endhint %}

### What the WS302 is — and what it is not

The WS302 turns sound into numbers on a LoRaWAN network. A microphone behind the front face feeds a level detector that, during each reporting period, tracks the instantaneous sound pressure level (SPL), the energy-averaged equivalent continuous level (Leq) and the highest level seen (Lmax). Three values rather than one matter because they answer three different questions: _how loud is it right now_, _how much noise exposure has accumulated over the interval_ and _was there a short loud event_. A single peak reading cannot tell a quiet library from a library with one slammed book; Leq and Lmax can.

Milesight targets classrooms, hospitals, hotels, libraries, smart buildings and smart cities — anywhere noise complaints or acoustic comfort are managed without a permanent consultant with a sound-level meter. That framing also sets the limits.

| Not this                                                      | Consequence                                                                                                                                                                |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A type-approved sound-level meter with an acoustic calibrator | ±3 dB between 0 and 45 °C is indicative monitoring grade. It is not a legal noise-nuisance instrument and the guide says the device is not intended as a reference sensor. |
| A recording device                                            | No audio is captured, stored or transmitted — only three level figures per uplink.                                                                                         |
| An octave-band or spectral analyser                           | Output is a single A- or C-weighted broadband figure, not a frequency spectrum.                                                                                            |
| A 24-hour continuous logger                                   | The device samples in duty-cycled periods and reports at the reporting interval, and the battery budget assumes a 10-minute interval.                                      |
| An outdoor weatherproof sensor                                | IP30 and −20 to +60 °C describe protected indoor installation. Rain and jets of water are out of scope.                                                                    |
| A D2D controller                                              | The WS302 guide documents no Milesight D2D settings; its only advanced feature is the threshold alarm.                                                                     |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) lists one row:

| Workbook row | SKU         | Listing                          | Price (snapshot) |
| ------------ | ----------- | -------------------------------- | ---------------- |
| 115          | `MIL-WS302` | WS302 LoRaWAN Sound Level Sensor | €60.57           |

No band suffix appears in the workbook SKU; the datasheet's band list is CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 to AS923-4, so confirm the ordered frequency variant from the label and the ToolBox reading.

The packing list changed in guide V1.1 (9 October 2025): the battery is now pre-installed in the device and removed from the packing list. Box contents today are **1 × WS302 device (batteries fitted), 1 × 3M double-sided tape, 2 × wall mounting kits, 1 × theft-deterring screw, 1 × quick guide, 1 × warranty card**. Older stock may still show batteries as a separate line item; either way the device uses two ER14505 cells.

| Item                   | Documented value                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Measuring range        | 30 dBA to 120 dBA; 35 dBC to 120 dBC                                                                                                                       |
| Accuracy / resolution  | ±3 dB (0 to +45 °C); 0.1 dB                                                                                                                                |
| Frequency range        | 30 Hz to 8 kHz                                                                                                                                             |
| Weighting              | A and C frequency weighting (software switchable); fast time weighting (enable/disable)                                                                    |
| Reported values        | SPL (current), Leq (equivalent continuous), Lmax (maximum) per reporting period                                                                            |
| Radio                  | LoRaWAN Class A, OTAA or ABP, internal antenna                                                                                                             |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1, AS923-2, AS923-3, AS923-4                                                                        |
| TX power / sensitivity | 16 dBm (868), 22 dBm (915), 19 dBm (470); −137 dBm at 300 bps                                                                                              |
| Battery                | 2 × 2700 mAh ER14505 Li-SOCl₂ replaceable (alkaline not supported)                                                                                         |
| Battery life           | 10-minute interval at 25 °C: \~5 y fast-off (SF7 EU868/US915), 3.3 y SF10 EU868, 2.4 y SF10 US915; fast-on \~1.7 y SF7, 1.5 y SF10 EU868, 1.3 y SF10 US915 |
| Enclosure / weight     | 68 × 65 × 20.5 mm; 79.1 g with batteries; PC + ABS, white                                                                                                  |
| Protection / climate   | IP30; −20 to +60 °C; ≤95 % RH non-condensing                                                                                                               |
| Configuration          | NFC with Milesight ToolBox; downlink; default password `123456`                                                                                            |
| Approvals              | CE, FCC, Telec; RoHS                                                                                                                                       |

### Sound measurement: weighting, time weighting and the three values

**A-weighting or C-weighting.** A-weighting attenuates low and very high frequencies the way the ear does at moderate loudness; C-weighting is flatter and keeps more low-frequency energy. The guide's own guidance is explicit: use **A-weighting for normal environments** such as offices, hospitals and residential spaces, and **C-weighting for noisy environments above about 100 dB** such as factories, construction yards and dance halls. The choice is a software setting in ToolBox and a two-byte downlink (`ff 5d`). Because the weighting mode is echoed in every noise uplink, a decoder always knows which curve produced the figure — a 90 dB C-weighted reading and a 90 dB A-weighted reading are not the same sound field.

**Fast time weighting.** With fast time weighting enabled the meter follows rapid level changes more closely, which is what you want where sound fluctuates strongly (a classroom, a workshop, a lobby at break time). It is not free: the guide says plainly that enabling it increases power consumption and shortens battery life, and the datasheet's battery table quantifies the penalty — roughly a threefold reduction, from about 5 years to about 1.7 years at SF7 EU868/US915 with a 10-minute interval. Enable fast weighting only where the measurement justifies it.

**SPL, Leq and Lmax.** The uplink carries three signed 16-bit values scaled by ten. In the guide's worked example (`05 3f02 da01 6a02`) with A-weighting and fast time weighting enabled, `3f 02` = 0x023f = 575 → 57.5 dBA (the LAF reading), `da 01` = 0x01da = 474 → 47.4 dBA (LAeq over the period) and `6a 02` = 0x026a = 618 → 61.8 dBA (LAFmax). Reading them together: the room averaged about 47 dBA, was 57.5 dBA at the moment of sampling and peaked at 61.8 dBA during the interval. A classroom dashboard that only plots Leq will miss the peak; one that only plots the instantaneous value will chase noise.

**The limits of the figure.** The quoted ±3 dB accuracy applies between 0 and 45 °C — narrower than the device's −20 to +60 °C operating range — and the measurement floor and ceiling are 30 and 120 dBA. Readings near those bounds, or taken outside the accuracy temperature range, should be treated as indicative. The microphone must stay unobstructed: tape, paint, dust and a mounting that traps it against a surface all change the measurement.

The guide's appendix lists familiar reference levels (dBA): threshold of hearing 0, breathing 10, rustling leaves 20, whispering 30, quiet library or residential area 40, quiet office 50, normal conversation 60, busy traffic or normal radio 70, noisy restaurant 80, heavy truck, hair drier or power tools 90, subway train 100, construction noise 110, rock concert or thunder 120, threshold of pain 130. Milesight's recommendation is to keep environmental noise **below 70 dBA over 24 hours (75 dBA over 8 hours)** to prevent noise-induced hearing loss — useful when choosing a threshold for the alarm.

### Uplink payloads: basic information, periodic and alarm reports

Application port 85, channel/type/value records, little-endian data. The WS302 serial number uses the eight-byte `ff 16` form (16 digits), as on the WS201 and WS303 — not the six-byte `ff 08` form of the WS202, WS203 and WS301.

**Basic information** is sent on every join: `ff0bff ff0101 ff166743c13353300001 ff090100 ff0a0102 ff0f00`

| Field            | Bytes                        | Value in the example |
| ---------------- | ---------------------------- | -------------------- |
| Power on         | `ff 0b` → `ff`               | Device is on         |
| Protocol version | `ff 01` → `01`               | V1                   |
| Serial number    | `ff 16` → `6743c13353300001` | 16-digit SN          |
| Hardware version | `ff 09` → `0100`             | V1.0                 |
| Software version | `ff 0a` → `0102`             | V1.2                 |
| Device type      | `ff 0f` → `00`               | Class A              |

**Periodic report** (default every 10 minutes, range 1–1080 minutes) carries battery level and a seven-byte noise record on channel `05`, type `5b`:

| Field          | Bytes                    | Meaning                                                                       |
| -------------- | ------------------------ | ----------------------------------------------------------------------------- |
| Battery level  | `01 75` → `64`           | 100 %                                                                         |
| Weighting mode | byte 1 of `05 5b` → `05` | `01` A + time weighting off; `02` C + off; `05` A + fast on; `06` C + fast on |
| SPL            | bytes 2–3 → `3f 02`      | INT16 ÷ 10 → 57.5 dBA (average sound pressure level during the interval)      |
| Leq            | bytes 4–5 → `da 01`      | INT16 ÷ 10 → 47.4 dBA (equivalent continuous level)                           |
| Lmax           | bytes 6–7 → `6a 02`      | INT16 ÷ 10 → 61.8 dBA (maximum level in the interval)                         |

Full example: `017564 055b 05 3f02 da01 6a02`. The weighting byte tells the decoder whether the dB figures are A- or C-weighted and whether fast time weighting was active; a platform that ignores it will mix LAeq and LCeq values in one chart.

**Alarm reports.** The noise threshold alarm is sent on the same `05 5b` record — the guide's example is `055b 05 3f02 da01 6a02`, the same seven bytes without the battery field. Per the settings text, the device uploads the current data once when the SPL value exceeds the threshold **for more than one minute**, and only after the alarm is dismissed and re-triggered will it send the threshold alarm again. The low-battery alarm is `017501` when the battery drops to 1 %.

### Downlink commands and threshold alarm settings

| Command         | Channel/type | Bytes                                                                    | Notes                                                       |
| --------------- | ------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------- |
| Reboot          | `ff 10`      | 1 (`ff`)                                                                 | `ff10ff`                                                    |
| Report interval | `ff 03`      | 2: UINT16 seconds                                                        | `ff03b004` → 0x04b0 = 1200 s = 20 minutes                   |
| LED indicator   | `ff 2f`      | 1: `00` disable, `01` enable                                             | Controls the threshold-alarm LED behaviour                  |
| Weighting mode  | `ff 5d`      | 2: byte 1 `01` A / `02` C; byte 2 `00` time weighting off / `01` fast on | `ff5d0100` = A-weighting, fast time weighting off           |
| Threshold alarm | `ff 06`      | 9 bytes                                                                  | Fixed header, SPL threshold UINT16 ÷ 10 dB, four zero bytes |

**Threshold alarm format.** `ff 06` is nine bytes: bytes 1–3 are the fixed pattern `0a 00 00`, bytes 4–5 are the SPL threshold as UINT16 ÷ 10 dB, and bytes 6–9 are `00 00 00 00`. The worked example sets 65 dB: `ff060a00008a0200000000` → `8a 02` = 0x028a = 650 → 65.0 dB. There is one threshold and one condition (exceed); unlike the WS203 there is no below/within/between option. The alarm re-arms only after it is dismissed and re-triggered, so a room that stays loud produces one alarm, not a stream.

**LED behaviour.** The status LED blinks green when the level does not exceed the threshold and red when the level exceeds the threshold for more than one minute. The LED can be disabled (`ff 2f 00`) for production; with the LED on it is a visible current draw and a local indicator that a threshold has been set, which helps during commissioning and troubleshooting.

There is no D2D command set in the WS302 guide, no data storage, no retransmission and no time-synchronisation section. A sound sensor that should switch something else must go through the network server or platform, not a direct device-to-device command.

### LoRaWAN radio and network settings

The ToolBox LoRaWAN page exposes Device EUI, AppEUI (default `24E124C0002A0001`), application port 85, LoRaWAN 1.0.2 or 1.0.3, Class A (fixed), confirmed mode (one resend when no ACK), OTAA or ABP, and for ABP the NwkSKey/AppSKey defaults (`5572404C696E6B4C6F52613230313823`) with a DevAddr taken from the 5th to 12th digits of the serial number. Since Q4 2025 the default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`); earlier devices use `5572404C696E6B4C6F52613230313823`, and random AppKeys can be requested from sales.

Supported-frequency selection takes a channel index list for CN470, AU915 and US915 (`1, 40`, `1-40`, `1-40, 60`, `All`, `Null`) and the guide notes that channels 8–15 should be set for US915 or AU915 when using default Milesight gateway settings. ADR, spreading factor and TX power when ADR is off, RX2 data rate and RX2 frequency are configurable. Rejoin mode is OTAA-only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval; above 35 minutes every reporting interval; if there is no response it rejoins, and the number of packets sent is the configured count plus one.

The WS302 user guide's LoRaWAN parameter table does **not** list a Channel Mode (standard/single-channel) option, unlike the WS203, WS301 and WS303 guides. Do not assume the setting exists in this model's app page.

### Power, battery life and environmental limits

Two **ER14505 Li-SOCl₂** cells, 2700 mAh each, user-replaceable behind the rear cover; alkaline cells are not supported. The battery-life table is quoted at a 10-minute interval and 25 °C and is the clearest example in this batch of a setting changing the answer by a factor of three:

| Configuration                | SF7 EU868 / US915 | SF10 EU868  | SF10 US915  |
| ---------------------------- | ----------------- | ----------- | ----------- |
| Fast time weighting disabled | \~5 years         | \~3.3 years | \~2.4 years |
| Fast time weighting enabled  | \~1.7 years       | \~1.5 years | \~1.3 years |

The datasheet feature list still says "more than 4 years battery life", which matches only the better half of the fast-off column; it is flagged in the conflicts below. The realistic design approach is to decide the weighting first (does this room need fast response?), then the interval, then read the table, then leave ADR on so the network keeps the spreading factor low.

Physically the WS302 is 68 × 65 × 20.5 mm and 79.1 g with batteries, moulded in white PC + ABS, rated IP30, −20 to +60 °C and ≤95 % RH non-condensing. It is a wall- or ceiling-mounted indoor unit; the ceiling is recommended for small rooms. Condensation on the microphone port, dust build-up and mounting in a corner where reflections colour the sound all degrade the measurement more than the quoted ±3 dB suggests.

### Calibration, settings and commissioning with NFC ToolBox

In ToolBox the general page offers reporting interval (default 10 min, range 1–1080 min) for noise level and battery level, the LED indicator for threshold alarms, frequency weighting (A or C), fast time weighting (enable/disable with the power warning), the device password, calibration and threshold settings.

**Numerical calibration.** The WS302 accepts a calibration value for sound pressure level; the device adds that value to the raw reading in every report automatically. This is an offset for a known bias (for example against a reference meter in the same position), not a substitute for correct placement. Note that it shifts SPL, Leq and Lmax together; record the offset applied so a later reader can interpret the numbers.

**Commissioning sequence.** Pull the battery insulation sheet (newer units) or fit the cells, then long-press the power button for more than 3 seconds to switch on; the LED goes from off to on. In the Milesight ToolBox app over NFC, hold the phone to the device, read, set network and general parameters, write, and read back. Change the default password `123456`. Choose OTAA (required for Milesight IoT Cloud) or ABP, the band matching the gateway, and write. The internal reset button (hold more than 10 s to factory reset, LED quickly blinks) and the power button (hold more than 3 s for on/off) are the only hardware controls.

Templates can be saved and written to other units of the same model and frequency band, exported as JSON and deleted. Firmware upgrades are performed from ToolBox with a file downloaded from Milesight — only the Android version of the app supports the upgrade, and ToolBox operations are not allowed during it.

### Deployment and installation

The guide's installation note reads as an acoustics checklist:

* **Height 1.2–1.5 m** — ear height for seated and standing occupants, and the height at which the quoted measurement is typically made.
* **At least 1 m from walls or reflectors** and **about 1.5 m from doors or windows** — avoids corner gain and flanking noise.
* **Not close to the noise source** — a sensor beside a loudspeaker measures the speaker, not the room.
* **Microphone unobstructed** — no tape, cover, furniture or obstacle over the port.
* **Ceiling mounting for small rooms** — recommended where wall positions are all near a reflecting surface.

Two fixing methods. **Screws:** remove the rear cover, fix the wall plugs and screw the rear cover to the wall, clip the device on, then lock the bottom of the device to the rear cover with the supplied theft-deterring screw. **3M double-sided tape:** first fix the bottom of the device to the rear cover with the theft-deterring screw, then apply the tape to the back, remove the liner and press onto a flat surface. The tape rules are the familiar ones: not on rough, damp, crumbling, greasy or wallpapered walls; wipe the wall clean first; press firmly; allow 24 hours for full adhesion; use screws if the wall is unsuitable.

After mounting, take a reading in a quiet period and check it against the room's expected background (a quiet office should read near 50 dBA on the appendix scale). If the reading is implausible, check weighting, fast weighting, calibration value and microphone obstruction before blaming the sensor.

### Maintenance and battery replacement

Replace both ER14505 Li-SOCl₂ cells (never alkaline) when the reported level falls or the trend becomes steep. Remove the back cover, fit the new cells without reversing polarity, and refit the cover. Use new cells only — part-used cells shorten remaining life and give an inaccurate battery percentage — and remove the cells if the device is stored unused for an extended period.

On a maintenance visit, clean dust from the microphone port with a soft brush or dry cloth (never a wet cloth or solvent), confirm the device is still clipped and locked, re-check the weighting and threshold in ToolBox, and compare a quiet-period reading with the previous visit. Because there is no local data storage, history lives only in the network server: export the Leq series periodically if the site needs a record.

### Frequently asked questions

**What is the difference between SPL, Leq and Lmax?** SPL is the current sound pressure level at the sampling moment, Leq is the energy-equivalent continuous level over the reporting period and Lmax is the highest level reached in that period. All three are sent in every noise uplink, scaled by ten.

**A-weighting or C-weighting?** A for ordinary indoor environments (office, hospital, residential); C for very loud environments above about 100 dB (factories, construction, dance halls). The weighting used is reported in byte 1 of the `05 5b` record.

**Why did battery life drop from about 5 years to under 2?** Fast time weighting. The guide warns that it increases power consumption, and the datasheet table shows the \~5-year fast-off case becoming \~1.7 years (SF7) when enabled at a 10-minute interval.

**How quickly does the threshold alarm report?** When the SPL exceeds the threshold for more than one minute the device uploads the current data once; it will not repeat until the alarm is dismissed and re-triggered.

**Can it trigger another device directly?** Not via Milesight D2D — the WS302 guide documents no D2D settings. Use the network server or platform to act on the uplink.

**Does it record audio?** No. Only the three numeric levels are transmitted.

**Which battery?** Two ER14505 Li-SOCl₂ cells. Alkaline is not supported.

**Is the microphone replaceable or externally connected?** No — it is integrated behind the front face, so the installation rules about keeping it unobstructed apply.

### LoRaWAN end-device architecture, sensing chain and data model

**WS302 turns sound into three numbers per reporting period.** The microphone feeds a level detector that produces the instantaneous sound pressure level (SPL), the energy-averaged equivalent continuous level (Leq) and the maximum level (Lmax), over 30–120 dBA or 35–120 dBC with ±3 dB accuracy between 0 and 45 °C, 0.1 dB resolution and a 30 Hz–8 kHz range. The workbook row is `MIL-WS302` at €60.57, with no band suffix, so confirm the frequency variant from the label and the ToolBox reading.

**A LoRaWAN sensor is a duty-cycled sampling instrument, not a live probe.** The WS302 sleeps between events, wakes on a schedule or a trigger, takes a reading, decides whether that reading justifies an immediate packet, transmits, and then returns to sleep. Every claim in the datasheet — accuracy, battery life, alarm latency, history depth — is a property of that loop rather than of a single component. A sensor that samples every minute but reports every eighteen hours is a different product from one that reports on every threshold crossing, even when both carry the same model number. Model the loop explicitly before choosing a reporting interval: sampling interval, report interval, trigger conditions, uplink airtime, and the wake cost of each transmitted packet.

**Weighting is a first-class setting.** A-weighting follows the ear at moderate levels and is the guide's recommendation for ordinary indoor environments; C-weighting is flatter and is recommended above about 100 dB. Fast time weighting makes the meter follow rapid changes more closely but the guide warns that it raises power consumption — the datasheet's \~5-year fast-off case becomes \~1.7 years fast-on at SF7. The weighting mode is echoed in every noise record, so a decoder always knows which curve produced the figure. This is an indicative monitoring sensor, not a type-approved meter.

| Layer                | What to verify                                                            | Why it changes the result                                                                                                     |
| -------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Sensing element      | Technology, range, accuracy, resolution, field of view or response band   | A ±1 cm ToF reading and a ±0.2 °C temperature probe fail in different ways and cannot be substituted for one another          |
| Sample cycle         | Collecting or measuring interval, averaging window, dwell time            | A fast report interval does not shorten the collecting interval; the sample is only as fresh as the wake schedule             |
| Local decision       | Thresholds, alarm enable, dismiss report, hysteresis, LED or buzzer       | An alarm only exists if it is enabled, armed and reported; the default configuration is intentionally conservative            |
| Uplink payload       | Channel/type pairs, byte order, scaling, units, flags                     | A wrong divisor gives a plausible but wrong number; a decoder that assumes one model's serial-number length breaks on another |
| Downlink control     | Command bytes, lengths, ordering, Class A receive timing                  | A short or over-long command is rejected or truncated; a downlink sent while the device sleeps waits for the next uplink      |
| Network and platform | Gateway channel plan, Spread Factor, ADR, region band, decoder, retention | Registration is not delivery: the proof is a decoded payload with the right timestamp at the destination                      |

**The WS family shares one LoRaWAN dialect.** Every sensor in this batch is a Class A end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and selectable LoRaWAN 1.0.2 or 1.0.3. Confirmed uplinks are acknowledged by the server; when no ACK arrives the device resends once, so duplicate payloads at the receiver are expected behaviour, not a fault. The device-type field `ff 0f` reports `00` for Class A. There is no Class B or Class C option and therefore no schedule for downlinks: a command waits for the next uplink-triggered receive window.

**Uplink packets are typed hex records.** Each record is a channel byte, a type byte and N data bytes, with multi-byte values little-endian. Channel `ff` is device management: `ff 0b` power-on, `ff 01` protocol version, `ff 16` or `ff 08` serial number (the length differs by model), `ff 09` hardware version, `ff 0a` software version and `ff 0f` device type. A basic-information packet carrying these fields is sent on every join. Sensor data uses channel/type pairs that differ by model, so always decode against the table for the specific product and firmware.

**The payload is battery plus one seven-byte noise record.** `01 75` is battery level (UINT8, %) and `05 5b` carries the weighting mode byte followed by SPL, Leq and Lmax as three signed INT16 values divided by ten (the guide's example `055b 05 3f02 da01 6a02` decodes to 57.5, 47.4 and 61.8 dBA). The serial number is the eight-byte `ff 16` form (16 digits), as on the WS201 and WS303. The threshold alarm reuses the same `05 5b` record without the battery field, and the low-battery alarm is `017501`.

**Decode from bytes, not from names or assumptions.** The serial-number field is six bytes (`ff 08`, 12 digits) on the WS202, WS203 and WS301 but eight bytes (`ff 16`, 16 digits) on the WS201, WS302 and WS303, and the battery channel is the same `01 75` on most models. A single generic parser that hard-codes one record length will truncate or reject valid uplinks from the other half of the family. Handle unknown channel/type pairs by preserving the raw frame and logging them rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should also be captured as raw hex during acceptance so that a decoder change can be replayed against real frames.

### Battery budget, cell chemistry and environmental envelope

**Two 2700 mAh ER14505 Li-SOCl₂ cells; alkaline is not supported.** The battery table is quoted at a 10-minute interval and 25 °C: about 5 years (SF7 EU868/US915) with fast time weighting off, 3.3 years at SF10 EU868 and 2.4 years at SF10 US915; with fast weighting on it falls to about 1.7 years at SF7, 1.5 years at SF10 EU868 and 1.3 years at SF10 US915. The datasheet feature list still says "more than 4 years", matching only the better half of the fast-off column.

**The cells are primary lithium, not rechargeables.** These sensors are designed around lithium thionyl chloride (Li-SOCl₂) ER cylindrical cells or a lithium coin cell (CR2450). Milesight states explicitly that alkaline cells are not supported on the models that use ER cells: alkaline voltage and internal resistance give a misleading state-of-charge reading and a much shorter life. Fit the exact cell type in the guide, with the polarity marked in the battery compartment, from a fresh batch, and record the batch date. A partly used cell already in a drawer will shorten the interval to the next replacement and can corrupt the battery percentage the platform relies on.

**Battery-life claims are scenario arithmetic, not a warranty.** Each headline figure is quoted for a stated reporting interval, trigger count, temperature and indicator setting. The practical approach is to take the datasheet's scenario as a baseline and adjust for the site: a shorter report interval, a higher spreading factor, more frequent triggers, an enabled LED or buzzer, extra processing such as fast time weighting, cold conditions and a marginal radio link all consume finite energy. The table lists the levers in rough order of impact.

| Factor                   | Effect on the published figure                                          | How to control it                                                                               |
| ------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Reporting interval       | Dominant: every uplink carries a wake, a measure and a transmit         | Use the longest interval the workflow tolerates and shorten it only for a pilot                 |
| Spreading factor and ADR | Each SF step roughly doubles airtime, so battery life falls             | Leave ADR on for stationary units and confirm the SF the server actually assigned               |
| Trigger or alarm rate    | Every PIR trigger, threshold crossing or alarm burst is an extra uplink | Choose thresholds that are meaningful; use the vacancy delay or collecting interval to debounce |
| LED indicator            | Each blink is a visible current draw                                    | Disable the LED for production; keep it on only during commissioning                            |
| Extra processing         | Fast time weighting or frequent sampling adds active time               | Enable only where the measurement needs it and re-check the quoted life                         |
| Temperature              | Cold reduces usable capacity, especially near the lower limit           | Site indoors within the rated range; avoid unheated plant rooms                                 |
| Radio retries            | Confirmed mode resends once and rejoin attempts cost airtime            | Verify coverage at the mounting point and keep the gateway margin comfortable                   |
| Hibernate and standby    | Sleep states remove whole classes of wake-up                            | Use hibernate or low-power periods where the guide provides them                                |

**Decide the weighting before you quote a life.** Fast time weighting is the single biggest documented lever; the reporting interval and the spreading factor are the next two. A 10-minute interval is already the basis of the published figures, so a shorter one will reduce them proportionally. The LED (threshold indicator) can be disabled for production, and the microphone is a permanently powered element that the battery budget already accounts for.

**Envelope.** 68 × 65 × 20.5 mm, 79.1 g with the batteries, white PC + ABS, IP30, −20 to +60 °C and ≤95 % RH non-condensing — but ±3 dB accuracy is quoted only for 0 to +45 °C, so readings outside that window are outside the stated accuracy. Condensation on the microphone port, dust build-up and mounting in a corner where reflections colour the sound all degrade the measurement more than the quoted ±3 dB suggests.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions, not a licence to mount the unit in a wash-down area. Read the IP class for each model in this batch — the WS303's IP67 body is the exception; the other five are indoor IP30 or IP20 enclosures. Adhesive fixes also have conditions: dry, smooth, firm, grease-free surfaces, cleaned before application, pressed firmly and left for up to 24 hours. Where the wall is rough, damp or crumbling, use the supplied screws or a bracket instead. Leave a service loop and access to the battery cover; a sensor that cannot be opened for a battery change becomes a consumable, not an asset.

### Commissioning: ToolBox over NFC, LoRaWAN join and LED behaviour

**NFC ToolBox with calibration in the general page.** Read the device, confirm the DevEUI and serial number, then set the reporting interval (default 10 min, range 1–1080), the LED indicator for threshold alarms, the frequency weighting (A or C), fast time weighting (with its power warning), the numerical calibration offset and the threshold setting; change the default password `123456`. The calibration value is added to the SPL reading in every report and shifts SPL, Leq and Lmax together — it corrects a known bias against a reference meter, it does not fix placement.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC, and choose NFC as the mode. Hold the phone's NFC antenna area against the sensor's NFC position, tap Read and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template), then write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade is performed from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during an alarm.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Leave the default AppEUI `24E124C0002A0001` and application port 85 unless the server expects otherwise. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string, and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**Power and reset controls.** Newer units ship with the cells fitted; pull the insulation sheet, then long-press the power button for more than 3 seconds to switch on. The internal reset button reboots on a 3-second hold and factory-resets on a 10-second hold with a quick LED blink. In ToolBox choose OTAA (required for Milesight IoT Cloud) or ABP, the band matching the gateway, and for US915/AU915 on Milesight gateways the channel index 8–15.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet.

**Button, LED and factory reset.**

**Network notes specific to this model.** AppEUI `24E124C0002A0001`, port 85, LoRaWAN 1.0.2 or 1.0.3, Class A fixed. The WS302 guide's LoRaWAN parameter table does not list a Channel Mode (standard/single-channel) option, unlike the WS203, WS301 and WS303 — do not assume it exists. Rejoin mode is OTAA only, using LinkCheckReq at the reporting interval or every second interval up to 35 minutes. Firmware upgrades are performed from ToolBox with a file from Milesight; only the Android app supports it, and ToolBox operations are not allowed during the upgrade.

**Time matters for history.** Where a model stores records or timestamps alarms, its clock must be right. Two routes are documented: sync the device time and time zone from the phone in ToolBox, or, with LoRaWAN 1.0.3 and a server that supports device time synchronisation (the Milesight gateway embedded network server is the documented example), let the device send a DeviceTimeReq MAC command after joining. Network sync sets the time but not the time zone, and the device repeats the request every five days. A missing time zone shows up as records offset by hours, not as missing data.

### Downlink control, Milesight D2D and platform integration

**Five documented commands.** `ff 10 ff` reboots; `ff 03` plus UINT16 seconds sets the reporting interval (`ff03b004` = 1200 s); `ff 2f` with 00/01 enables or disables the threshold-alarm LED; `ff 5d` with two bytes sets the weighting (byte 1: 01 A, 02 C; byte 2: 00 fast off, 01 fast on — `ff5d0100` is A-weighting, fast off); and `ff 06` with nine bytes sets the threshold alarm.

**A Class A downlink is received only after an uplink.** The device opens its receive windows after it transmits, so a command queued while the sensor sleeps is delivered at the next uplink — which may be the reporting interval or a manual trigger. When a downlink appears to do nothing, check that one uplink arrived after the command was queued, that the application port is 85, that the command length matches the table exactly and that the bytes are hex without separators or prefixes. After a configuration downlink, read the device back in ToolBox to confirm it, or watch the next payload for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model; sensor status channels (for example `01 75` for battery) appear in uplinks and, on some models, as selectors in the downlink. Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time of the following uplink and the observed result.

**How `ff 06` is packed.** Bytes 1–3 are the fixed pattern `0a 00 00`, bytes 4–5 the SPL threshold as UINT16 ÷ 10 dB, bytes 6–9 zero. The guide's example sets 65 dB: `ff060a00008a0200000000` with `8a 02` = 650. There is one threshold and one condition (exceed); unlike the WS203 there is no below/within/between option. The device uploads the current data once when the SPL exceeds the threshold for more than one minute and does not repeat until the alarm is dismissed and re-triggered.

**Decoding and platform integration.** **No D2D on the WS302.** The guide documents no Milesight D2D page, no data storage or retransmission and no time-synchronisation section; a sound event that should switch something must be routed through the network server or platform. For decoding, apply the ÷10 scaling after assembling each little-endian INT16, read the weighting byte before charting the values (a platform that ignores it mixes LAeq and LCeq in one series), and test the decoder against the guide's worked example.

| Integration decision | Recommended practice                                                       | Failure mode if skipped                                          |
| -------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Device identity      | Key records by DevEUI or serial number, never by a mutable name            | Duplicated or merged assets after a rename                       |
| Port and payload     | Accept port 85 and decode by channel/type for the exact model and firmware | Silent mis-scaling, for example a temperature ten times too high |
| Boot and join events | Treat basic information separately from sensor data                        | Alarm dashboards counting a rejoin as a measurement              |
| Retransmission       | De-duplicate on timestamp plus field set when confirmed uplinks repeat     | Inflated histories and false alarm counts                        |
| Alarm state          | Store alarm, release and dismiss as separate events                        | Latched alarms that never clear or that clear silently           |
| Retention and export | Keep raw hex alongside decoded values; define retention                    | Inability to replay a decoder fix over past data                 |
| Time zone            | Normalise to UTC at ingest and display local time explicitly               | Records that move by an hour at the daylight-saving change       |

**Decode defensively.** Preserve the raw frame, decode only fields present in the document for that model, and mark missing fields as missing rather than zero. Some bytes carry meaning only in combination: a remaining-amount value of `ff` means the threshold is disabled, not 255 %, and an alarm byte with value `00` means release. A platform that cannot represent "disabled" or "released" will create phantom alarms. Where a value is signed or scaled (temperature is INT16 × 0.1 °C on the WS203, humidity UINT8 × 0.5 %RH, sound levels INT16 ÷ 10 dB on the WS302), apply the factor after assembling the little-endian integer, and unit-test the decoder against the worked examples on this page.

### Acceptance, maintenance, security and field support

**Acceptance is a quiet-period reading and a clap.** After joining with the cells fitted, confirm the serial number in the basic-information packet, take a reading in a quiet period and compare it with the room's expected background (a quiet office should read near 50 dBA on the appendix scale), then clap or speak loudly and confirm Lmax and SPL rise. Check the weighting mode byte in the noise record, the threshold value and the calibration offset, and record them in the asset register.

**Maintenance is mostly battery, mounting and the evidence trail.** A planned annual check that reads the battery level, inspects the fixing and cleans the sensing surface catches most field failures before they become missing data. Battery percentage is derived from voltage, so treat a sudden drop or a long plateau with suspicion and replace the cell rather than recalibrating the device around it. When a cell is replaced, note the date, the cell type and batch, confirm the device powers on and rejoins (the LED pattern is documented for each model), and verify the first scheduled report arrives.

**Maintenance.** Replace both ER14505 Li-SOCl₂ cells (never alkaline) when the reported level falls or the trend steepens; fit new cells, observe polarity, and refit the cover. Clean dust from the microphone port with a soft brush or dry cloth — never a wet cloth or solvent — confirm the device is still clipped and locked, re-check the weighting and threshold in ToolBox and compare a quiet-period reading with the previous visit. Export the Leq series periodically: there is no local storage.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Keep ToolBox and the firmware under a change process: download firmware only from Milesight, test on one unit, and record the version before and after. Payloads from occupancy, door, sound and leak sensors reveal behaviour, so limit who can read the platform, define a retention period, and avoid placing screenshots with device EUIs or keys in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result, and the configuration screenshot will be resolved in one exchange. Check the simple causes first — battery, join state, channel plan, port, command length, threshold enable, schedule — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the numbers.** State the model (`MIL-WS302`), firmware and hardware versions, DevEUI, gateway and network server, the last raw noise record hex, the weighting mode and calibration offset, and the observed versus expected level. Milesight support: `iot.support@milesight.com`, support.milesight-iot.com, resource download centre. Workbook note: one row (115) at €60.57, no accessory rows; the datasheet lists Telec approval in addition to CE and FCC.

**A handover record for the asset register.** Record the site and room, the asset the sensor monitors, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, thresholds and any alarm arming, the mounting position and height, the installation date, the commissioning date, who owns the ToolBox password, the battery type and replacement date, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS302 sound-level sensor, front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/ws302-01.png)

_The WS302 is a 68 × 65 × 20.5 mm indoor unit with an integrated microphone behind the front face and three reported values per uplink. Image: Milesight._ ![Milesight WS302 three-quarter view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/ws302-02.png)

_A single microphone port feeds the level detector. Dust and obstruction at the port are the first things to check when a reading looks wrong. Image: Milesight._ ![Milesight WS302 rear view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/ws302-03.png)

_The rear cover hides two ER14505 Li-SOCl₂ cells. The unit mounts by 3M tape or the supplied wall kits and theft-deterring screw. Image: Milesight._ ![WS302 microphone, LED and mounting-hole callouts](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/ws302-lorawan-sound-level-sensor-size.png)

_The guide draws the microphone position, the LED and the fixing holes. Keep the microphone port clear and avoid corner reflections that colour the sound. Image: Milesight._ ![WS302 classroom sound-monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/classroom.jpg)

_Milesight's example use is a classroom where Leq and Lmax over the reporting period show both average noise and short loud events. Image: Milesight._ ![WS302 hospital sound-monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/hospital.jpg)

_Patient rooms and wards use the same device to track quiet periods against a threshold. A quiet office should read near 50 dBA on the guide's reference scale. Image: Milesight._ ![WS302 hotel sound-monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/hotel.jpg)

_Corridors and rooms use the threshold alarm to flag sustained noise. The alarm reports once, and re-arms only after dismissal. Image: Milesight._ ![WS302 library sound-monitoring application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/library.jpg)

_Libraries and reading rooms are the classic Leq application: short peaks matter less than the energy average over the interval. Image: Milesight._ ![WS302 NFC/ToolBox configuration illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws302/ws302-lorawan-sound-level-sensor-nfc-configuration-1.png)

_Configuration is over NFC in ToolBox or by downlink: reporting interval, weighting, LED, calibration, threshold and password. Image: Milesight._

### Official downloads and reference conflicts

| Official source          | Link                                                                          |
| ------------------------ | ----------------------------------------------------------------------------- |
| WS302 product page       | https://www.milesight.com/iot/product/lorawan-sensor/ws302                    |
| WS302 datasheet          | https://resource.milesight.com/milesight/iot/document/ws302-datasheet-en.pdf  |
| WS302 user guide         | https://resource.milesight.com/milesight/iot/document/ws302-user-guide-en.pdf |
| Milesight SensorDecoders | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **"More than 4 years" versus the battery table.** The datasheet feature list quotes "More than 4 years battery life" without a scenario, while the specification table gives about 5 years only for fast time weighting off at SF7 EU868/US915, and 1.3–1.7 years with fast weighting on. The scenario, not the headline, is what to use.
2. **Accuracy temperature window.** ±3 dB is quoted for 0 to +45 °C, while the operating temperature range is −20 to +60 °C. Readings outside the narrower window are outside the stated accuracy.
3. **Packing list changed in V1.1.** Guide V1.1 (9 October 2025) states that the battery is pre-installed and removed from the packing list. Older documents list the cells separately.
4. **No D2D, storage or time sync documented.** Unlike the WS201, WS203, WS301 and WS303, the WS302 guide contains no Milesight D2D settings, no data storage or retransmission and no time-synchronisation section; do not plan those features for this model.
5. **No Channel Mode documented.** The WS302 LoRaWAN parameter table omits channel mode (standard/single-channel) that sibling WS guides list. Do not assume the setting is present.
6. **Serial-number length.** WS302 uses the eight-byte `ff 16` serial number (16 digits), not the six-byte `ff 08` form used by the WS202, WS203 and WS301.
7. **Threshold alarm is single-condition.** One threshold, exceed only, and the alarm re-arms only after being dismissed and re-triggered.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS201 fill level sensor](milesight-ws201-smart-fill-level-sensor.md) · [WS203 motion and TH sensor](milesight-ws203-motion-temperature-humidity-sensor.md) · [WS303 mini leak detection sensor](milesight-ws303-mini-leak-detection-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
