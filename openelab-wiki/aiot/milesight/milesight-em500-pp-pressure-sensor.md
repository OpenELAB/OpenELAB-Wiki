---
description: >-
  Milesight EM500-PP LoRaWAN pressure sensor guide covering ranges, process
  compatibility, installation, payload decoding, downlinks and troubleshooting.
keywords:
  - Milesight EM500-PP
  - EM500-PP
  - LoRaWAN pressure sensor
  - liquid pressure sensor
  - pipe pressure monitoring
  - EM500-PP payload
  - EM500-PP decoder
  - EM500-PP datasheet
  - EM500-PP user guide
  - pressure transmitter
  - industrial pressure monitoring
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - process pressure
  - pressure downlink
---

# Milesight EM500-PP LoRaWAN Pipe Pressure Sensor: Installation, Calibration, Thresholds, D2D and Payl

{% hint style="info" %}
**The Milesight EM500-PP is a vented-gauge pipe pressure sensor on a 1.5 m cable: a 316L stainless-steel G1/2″ male probe rated IP65 connected to an IP67 EM500 transceiver. It measures 0–1600 kPa (16 bar) with ±0.5 % of full scale accuracy, 1 kPa resolution and 150 % full-scale overload tolerance. The installation rules — straight pipe section, away from valves and pumps, anti-freeze, a damper for hydraulic spikes and a condenser for steam — matter more than the radio. The sensor supports pressure calibration, threshold alarms, Milesight D2D and history queries.**
{% endhint %}

### What the EM500-PP is — and what it is not

The **Milesight EM500-PP** is a battery-powered **LoRaWAN vented-gauge pressure transmitter** for pipes and tanks. Two parts make one measurement: a **316L stainless-steel pressure probe** (60.5 × Φ27 mm, 187 g with cable) that threads into the process with a **G1/2″ male** connection, and an **IP67 EM500 transceiver** (105.4 × 71 × 69.5 mm, 328 g with battery and bracket) that carries the ER34615 cell, the radio and the electronics. The probe is connected by a **1.5 m cable** and is rated **IP65**; the transceiver is **IP67**.

The measurement is **vented gauge**: the sensor reads pressure relative to the local atmosphere through a vent path, not absolute pressure. The range is **0–1600 kPa (16 bar)** with **±0.5 % of full scale** accuracy, **1 kPa (0.01 bar)** resolution, an **overload** limit of 150 % of full scale, and a long-term stability of **±0.3 % of full scale per year**. At 16 bar full scale, ±0.5 % FS is about ±8 kPa; at 4 bar, the same instrument is still ±8 kPa because the accuracy is quoted against the full scale, not the reading. That is the single most important accuracy fact in this guide.

**What it is not.**

* **Not an absolute-pressure sensor.** It is vented gauge. The vent path must stay open; a blocked or flooded vent gives wrong readings.
* **Not a differential-pressure transmitter.** There is one port, referenced to atmosphere.
* **Not a steam-rated sensor without a condenser.** For steam or other high-temperature gases Milesight requires a **condenser such as a buffer tube (coil)** and that the probe stays within its temperature limit (−10 to +70 °C).
* **Not a 16 bar instrument for every medium.** 316L stainless steel is a good general wetted material but is not a universal chemical certificate; check compatibility and temperature before installation.
* **Not a flow meter.** It measures pressure; flow and leak logic belong in the supervisory system.
* **Not a sensor you can "test" by poking the diaphragm.** Milesight explicitly warns that inserting a foreign object into the pressure diaphragm to simulate pressure can permanently damage it.
* **Not a permanent submersible head.** The probe is IP65, the transceiver IP67; neither is intended for continuous immersion.

### Order codes, box contents and the purchasing snapshot

| Item                    | Documented detail                                                                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model                   | EM500-PP (LoRaWAN)                                                                                                                                                                                            |
| Process connection      | G1/2″ male                                                                                                                                                                                                    |
| LoRaWAN bands           | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                                                                                                         |
| Workbook row            | Row 40 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                                               |
| Workbook SKU            | `MIL-EM500-PP`                                                                                                                                                                                                |
| Workbook price snapshot | **€283.10 incl. VAT**                                                                                                                                                                                         |
| Packing list            | 1 × EM500 transceiver (with bracket); 1 × pipe pressure probe with 1.5 m cable; 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN clip; 1 × quick guide; 1 × warranty card |
| Configuration           | NFC (ToolBox mobile app), USB Type-C (ToolBox PC software) and downlink                                                                                                                                       |
| Battery                 | 1 × ER34615 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                                                  |
| Manufacturer resources  | EM500-PP product page, datasheet and user guide                                                                                                                                                               |

Confirm the band suffix, the G1/2″ thread fit with the site's boss or adaptor, and whether a damper and condenser are needed for the process before ordering. The workbook SKU carries no band suffix.

### Specifications that drive the design

| Parameter              | Documented value                                                                     | Design implication                                                              |
| ---------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Pressure type          | Vented gauge                                                                         | Vent path must stay open; reference is local atmosphere                         |
| Range                  | 0–1600 kPa (16 bar)                                                                  | Confirm the process maximum against 16 bar, not just the normal operating point |
| Accuracy               | ±0.5 % FS                                                                            | ≈ ±8 kPa across the range, regardless of the reading                            |
| Resolution             | 1 kPa (0.01 bar)                                                                     | Payload is an integer in kPa                                                    |
| Overload               | 150 % FS (≈ 24 bar)                                                                  | Transient spikes above 24 bar can damage the cell                               |
| Long-term stability    | ±0.3 % FS/year                                                                       | Plan an annual check for critical service                                       |
| Process connection     | G1/2″ male                                                                           | Thread sealant and torque as site practice                                      |
| Wetted material        | Stainless steel 316L                                                                 | Check chemical compatibility                                                    |
| Probe                  | 60.5 × Φ27 mm, 187 g with cable, **IP65**, −10 to +70 °C                             | Temperature limit is tighter than the transceiver's                             |
| Transceiver            | 105.4 × 71 × 69.5 mm, 328 g, **IP67**, −30 to +70 °C                                 | Mount away from metal                                                           |
| Cable                  | 1.5 m                                                                                | Route with a drip loop; do not pull by the cable                                |
| Humidity               | 0–100 % non-condensing                                                               | Vent path and condensation management                                           |
| Battery                | 1 × ER34615, 19,000 mAh                                                              | 10 years at 10 min, 25 °C (laboratory guide)                                    |
| Advanced features      | Data storage (1,000), retransmission, retrievability, threshold alarm, Milesight D2D | See the downlink section                                                        |
| Approvals              | CE, FCC, ISED, ICASA, Telec; RoHS                                                    | No hazardous-area certification                                                 |
| Tx power / sensitivity | 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; −137 dBm @ 300 bps             | Band-dependent                                                                  |

### How the pressure measurement behaves in a real pipe

A pressure transmitter reads the pressure at the diaphragm. What the dashboard calls "pressure" is that number after any calibration offset, sampled at the collection interval and reported at the reporting interval. Three real-world effects dominate:

1. **Hydraulic spikes.** Valve opening and pump start/stop produce pressure transients far above the steady reading. Milesight explicitly warns that proximity to valves or pumps impacts the diaphragm and can damage it. Install a **damper** for high-pressure hydraulic or other liquid equipment.
2. **Freezing.** In winter, water freezing in the pressure inlet expands and can destroy the sensor. Outside installations need **anti-freeze measures**.
3. **Steam and hot gas.** Add a **condenser such as a buffer tube (coil)** and keep the probe within its −10 to +70 °C limit; the transceiver's wider −30 to +70 °C range does not extend the probe's limit.

The vented-gauge reference is the fourth, quieter issue: a vent that is blocked by dirt, ice, paint or water will produce a slowly wrong reading that looks plausible. Keep the vent clear and check it during service.

### Installing the probe and transceiver

**Pipe sensor installation rules (from the user guide).**

* Install in a **straight pipe section** where the medium flows straight; avoid **bends, splits, dead corners** or other places where vortices form.
* Do **not** install too close to a **valve or pump** — valve opening/closing and pump start/stop impact the diaphragm and can damage it.
* Install in a **low-vibration** environment.
* Install a **damper** if the sensor is used on high-pressure hydraulic or other liquid equipment.
* In freezing conditions, use **anti-freeze measures** on an outdoor probe.
* For **steam or high-temperature gas**, add a **condenser (buffer tube/coil)** and stay within the probe's temperature limit.
* **Never insert a foreign object into the pressure diaphragm** to simulate pressure.
* **Clean the sensor periodically** in high-corrosion or high-dust service.

**Transceiver installation.** Wall, pole or DIN-rail mounting using the supplied bracket, hose clamp or optional DIN clip. Keep the transceiver away from large metal surfaces, route the 1.5 m cable with a drip loop, and leave a service loop so the gland is not loaded. Confirm the gland seals on the cable jacket and that the cover gasket is seated.

**Safety.** Isolate or depressurise the pipe before installing or removing the probe, and follow the site's permit-to-work and lockout/tagout rules. Never loosen a fitting on a live pressurised line.

### Power-on, LED, button and local configuration

* Internal LED and internal power/reset button: **>3 s** to power off, **>10 s** to reset, **short press** for status.
* Configuration over **NFC** (ToolBox mobile app), **USB Type-C** (ToolBox PC software; internal) or **downlink**.
* Default ToolBox password **`123456`**; change it.
* Read first, then write; if NFC fails, move the phone and retry rather than overwriting an unidentified device.

### LoRaWAN identity, AppKey and payload framing

Shared EM500 platform: **AppEUI `24E124C0002A0001`**, **FPort 85**, LoRaWAN **1.0.2/1.0.3**, fixed **Class A**, OTAA or ABP. Default AppKey **`DevEUI + DevEUI`** for units since Q4 2025 (earlier `5572404C696E6B4C6F52613230313823`); ABP defaults use the legacy string for NwkSKey/AppSKey and the 5th–12th SN digits as DevAddr. Tx power 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; sensitivity −137 dBm @ 300 bps. Rejoin Mode and Single-Channel mode follow the EM500 platform behaviour.

**Uplink channel map (FPort 85).**

| Channel/type | Meaning            | Format                                            |
| ------------ | ------------------ | ------------------------------------------------- |
| `01 75`      | Battery            | UINT8, %                                          |
| `03 7b`      | Pressure           | UINT16, kPa                                       |
| `20 ce`      | Historical record  | 6 bytes: Unix timestamp (4) + pressure UINT16 kPa |
| —            | Collection failure | `ff ff`                                           |
| —            | Out of range       | `ff fd`                                           |

### Worked payload decodes

**Periodic pressure report.**

`037b0a00`

* `03 7b` → pressure channel.
* `0a 00` → little-endian `0x000a` = **10 kPa = 0.10 bar**.

**Battery.**

`017564` → `01 75 64` → **100 %**. Low battery: `017501` → **1 %**.

**Historical record.**

`20ce 0d755b63 0a00`

* `20 ce` → history header.
* `0d 75 5b 63` → Unix time 1,666,938,125 s.
* `0a 00` → **10 kPa**.

**Failure and out-of-range.** `ffff` = collection failure; `fffd` = out of range. Publish null with a reason.

### Calibration, thresholds, D2D and downlinks

**Pressure calibration.** `fff10301fdff` enables pressure calibration with a value of **−3 kPa** (`fff1` + `03` pressure + `01` enable + INT16 kPa). Use it only for a known, stable offset against a reference gauge.

**Pressure threshold alarm.** `ff06` + 9 bytes. Byte 1: `08` disable, `49` below, `4a` over, `4b` within, `4c` below-or-over. Bytes 2–3 minimum and 4–5 maximum as UINT16 kPa; bytes 6–9 zeros. Documented example for **below 100 kPa**: `ff06496400000000000000`. Alarm reporting times: `fff2` (UINT16); alarm dismiss report: `fff5` (`00` disable, `01` enable).

**Milesight D2D (device-to-device) control.** The EM500-PP can send a command directly to another Milesight D2D device when a threshold condition occurs.

| Item        | Command                      | Notes                                                                                                                                                                                     |
| ----------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D2D feature | `ff84` + `00`/`01`           | `01` enables                                                                                                                                                                              |
| D2D key     | `ff35` + first 16 hex digits | Last 16 digits fixed as zeros; e.g. `ff35 1234567812345678` sets key `12345678123456780000000000000000`                                                                                   |
| D2D setting | `ff96` + 8 bytes             | Byte 1: `01` pressure threshold triggered, `02` released; byte 2: `00` disable / `01` enable; byte 3: `00` disable LoRa uplink / `01` enable; bytes 4–5: D2D command; bytes 6–8: `000000` |

Documented example: when the threshold is reached, send D2D command `0110` → `ff960101001001000000`.

**General downlinks.** Reboot `ff10ff`; collect interval `ff02` + UINT16 s; report interval `ff03` + UINT16 s; data storage `ff68`; retransmission `ff69`; retransmission interval `ff6a00` + UINT16 s (30–1200, default 600); time zone `ff17` INT16 ÷ 10 (e.g. `ff17ecff` = UTC−2); device time `ff11`; sync with LNS `ff4a`.

**History enquiry.** `fd6b` + timestamp (nearest record); `fd6c` + start + end; `fd6dff` stops. Replies `fc6b`/`fc6c` with a status byte (`00` success, `01`/`02` other). The retrievability interval is `ff6a01` + UINT16 seconds (30–1200, default 60); a range returns at most **300 records**.

### History, battery and schedule planning

The EM500-PP stores **1,000 records** and supports retransmission and retrievability; enable storage first and make sure the clock is set. The ToolBox app exports the last 14 days. Battery life is quoted at **10 years (10 min interval, 25 °C)** for one ER34615; shorter intervals, retries, rejoin and cold weather reduce it. Alkaline cells are unsupported.

### Reading the pressure numbers in a dashboard

The payload is a single unsigned 16-bit integer in kilopascals. Everything the dashboard calls "bar", "psi" or "percent of range" is a unit conversion or a linear scaling that the supervisory system applies. Three conventions are worth fixing in writing before go-live, because they cause most of the arguments after an installation:

* **Unit.** The sensor reports **kPa**. 100 kPa = 1 bar = 14.5 psi. Decide whether the dashboard shows bar, kPa or psi, and put the unit on the axis label, the alarm text and the exported CSV header. A 10 kPa reading is 0.10 bar, not 10 bar.
* **Gauge versus absolute.** The reading is vented gauge. If the site's other instruments report absolute pressure, the difference is the local atmospheric pressure (roughly 101 kPa at sea level, less at altitude). Convert deliberately or keep the two scales separate; do not plot them on one axis without a note.
* **Zero and span.** The instrument is a 0–1600 kPa device with ±0.5 % FS accuracy. A reading of 12 kPa in an empty line is inside the error band, not a fault. Do not "zero" the sensor with a numerical calibration offset to hide a normal offset unless a reference gauge confirms it; the calibration command (`fff1 03`) is a fixed signed offset in kPa applied to every reading.

**Trend and deadband logic.** Because the resolution is 1 kPa and the accuracy is about ±8 kPa, a dashboard that alarms on a 2 kPa change will alarm on noise. Set thresholds with a deadband that is at least as wide as the accuracy band, and set alarm reporting times (`fff2`) and the alarm dismiss report (`fff5`) so that a brief transient does not produce a burst of identical messages. For a pump-cycling line, the useful signal is usually the running and standing pressures, not the instantaneous value during the transient.

**Clock, timestamps and reporting cadence.** The collection interval sets how often the probe is read; the reporting interval sets how often a frame is sent. With a short collection interval and a long reporting interval the device buffers readings, and the history record (`20 ce`) carries the Unix timestamp of the collected sample rather than the time it was sent. Synchronise the clock (ToolBox or `DeviceTimeReq` on LoRaWAN 1.0.3) and set the time zone (`ff17`) so that the timestamp on the history record and the timestamp on the dashboard agree. An unsynchronised clock is the most common reason a replayed history record appears to belong to the wrong day.

**What the device cannot tell you.** There is no flow channel, no temperature channel and no leak flag on the EM500-PP. A "leak" is an inference from pressure behaviour, usually a slow decay in a closed section, and it needs a supervisory rule with a time constant long enough to distinguish a leak from a valve passing or a temperature-driven change.

### Site acceptance checks

1. **Identity.** Record DevEUI, serial number, band, hardware and firmware versions.
2. **Installation review.** Straight section, clear of valves and pumps, low vibration, anti-freeze and condenser where required, damper where required.
3. **Decode.** Confirm a basic-information frame and a periodic pressure frame in kPa.
4. **Calibration baseline.** Record whether a pressure calibration offset was applied and its value.
5. **Threshold.** Trip and clear a pressure threshold if safe; confirm the alarm frame.
6. **D2D (if used).** Confirm the D2D key, the trigger/release mapping and the target device.
7. **History.** Retrieve one record and confirm the timestamp and value.
8. **Radio.** Confirm join, port 85, FCnt, RSSI/SNR and the channel plan; confirm the cable gland and cover seal.

### Troubleshooting

| Symptom                               | Likely cause                                 | What to check                                       |
| ------------------------------------- | -------------------------------------------- | --------------------------------------------------- |
| Reading drifts slowly                 | Blocked or flooded vent path                 | Check the vent; keep it clear                       |
| Reading spikes with pump or valve     | Hydraulic transient                          | Move the tap point; install a damper                |
| Pressure reads 0 with a live line     | Probe blocked, isolator closed or wiring     | Check the isolation valve and the probe             |
| Value `ffff`                          | Collection failure                           | Check the cable, gland and probe                    |
| Value `fffd`                          | Out of range                                 | Confirm the process pressure is within 0–1600 kPa   |
| Sensor damaged after "testing"        | Foreign object pushed into the diaphragm     | Never poke the diaphragm; replace the probe         |
| Frozen probe in winter                | Water freezing in the inlet                  | Add anti-freeze measures; replace if damaged        |
| Steam application reads high or fails | No condenser                                 | Add a buffer tube/coil; check the probe temperature |
| Battery drains fast                   | Short interval, retransmission, rejoin, cold | Review schedule and temperature                     |
| Downlink accepted but no change       | Class A asleep                               | Send before a scheduled uplink and read back        |

### Frequently asked questions

**What does "vented gauge" mean?** It measures pressure relative to local atmosphere through a vent. Keep the vent open; it is not an absolute-pressure sensor.

**What is the accuracy in kPa?** ±0.5 % of full scale: about ±8 kPa across the 0–1600 kPa range.

**Can it measure steam?** Only with a condenser such as a buffer tube (coil) and within the probe's −10 to +70 °C limit.

**What is the overload limit?** 150 % of full scale (about 24 bar).

**Does it support D2D?** Yes — `ff84` enable, `ff35` key, `ff96` mapping with threshold-triggered (`01`) and released (`02`) events.

**Does it have local history?** Yes, 1,000 records with retransmission and `fd6b`/`fd6c` queries (300-record range limit).

**Can I use alkaline batteries?** No; use the specified ER34615 Li-SOCl₂ cell.

**Is it certified for hazardous areas?** No hazardous-area certification is listed; approvals are CE, FCC, ISED, ICASA, Telec and RoHS.

![Milesight EM500-PP pressure sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pp/em500-pp-pipe-pressure-sensor-1-small.png)

_The EM500-PP couples a cabled pressure probe to a LoRaWAN transceiver. Image: Milesight._ ![EM500-PP pipe compatibility view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pp/em500-pp-pipe-pressure-sensor-compatibility-with-various-pipes-2.jpg)

_Confirm process material, pressure range and connection compatibility before installing the probe. Image: Milesight._ ![EM500-PP process connection detail](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pp/em500-pp-pipe-pressure-sensor-compatibility-with-various-pipes-1.jpg)

_The probe connection and seal must suit the pipe or vessel and its pressure rating. Image: Milesight._ ![EM500-PP NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pp/em500-pp-pipe-pressure-sensor-nfc-1.png)

_Commission the transceiver before pressurising the process and verify the decoded pressure. Image: Milesight._ ![EM500-PP mounting arrangement](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-pp/em500-pp-pipe-pressure-sensor-versatile-installation-1.png)

_Keep the transceiver outside the process envelope and route the cable with strain relief. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                             |
| --------------------------- | -------------------------------------------------------------------------------- |
| EM500-PP product page       | https://www.milesight.com/iot/product/lorawan-sensor/em500-pp                    |
| EM500-PP datasheet          | https://resource.milesight.com/milesight/iot/document/em500-pp-datasheet-en.pdf  |
| EM500-PP user guide         | https://resource.milesight.com/milesight/iot/document/em500-pp-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                  |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                         |
| Milesight support portal    | https://support.milesight-iot.com                                                |

**Documented conflicts and gaps.**

1. **Frequency list.** The datasheet lists **AS923-1/2/3/4**, while the user-guide revision history notes that **AS923-2/3/4** were added in a later revision. Confirm the exact regional variant.
2. **Accuracy is full-scale based.** ±0.5 % FS, not ±0.5 % of reading; do not quote a percentage-of-reading error.
3. **Probe is IP65, not IP67.** The transceiver is IP67; the wetted probe is IP65.
4. **Probe temperature limit is narrower.** −10 to +70 °C on the probe versus −30 to +70 °C on the transceiver.
5. **D2D key format.** Only the first 16 hex digits are written with `ff35`; the last 16 are fixed zeros.
6. **Workbook SKU has no band suffix.** Confirm the band and thread fit in writing before ordering.

### LoRaWAN network-server settings that matter

EM500-PP uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-PP user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

| Setting                | Value to use                                                                                       | Practical consequence                                                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification  | 1.0.2 and 1.0.3 supported                                                                          | Select the version the installed firmware and server both support; keep it consistent across the site                                                          |
| Activation             | OTAA preferred; ABP supported                                                                      | OTAA gives the server and installer an auditable identity. Use ABP only for a controlled migration and replace every factory session key                       |
| Device class           | Class A, fixed                                                                                     | The radio receives only after an uplink. Queue configuration before a scheduled report, or wake/report locally when a fast writeback is needed                 |
| AppEUI / JoinEUI       | `24E124C0002A0001`                                                                                 | This is shared by the family and is not a unique device identifier                                                                                             |
| Application port       | FPort 85                                                                                           | Keep uplinks, downlinks, history replies and alarm traffic on port 85 unless a deliberate gateway-side re-porting rule is documented                           |
| Default AppKey         | Device EUI repeated twice on units produced since Q4 2025                                          | Example: `24e1241234567890` twice. Older EM500 units use `5572404C696E6B4C6F52613230313823`; the EM400-UDL guide still prints only that legacy value           |
| ABP defaults           | NwkSKey and AppSKey use the legacy AppKey value                                                    | The default DevAddr is the 5th–12th digits of the serial number. These defaults are lab conveniences, not production security                                  |
| Frequency plans        | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923 regional variants as stated on the label | Order the exact band version; changing region with a downlink is not a supported substitute for the correct radio build                                        |
| Maximum transmit power | 19 dBm at 470 MHz, 16 dBm at 868 MHz, 20 dBm at 915 MHz                                            | Regional regulation and duty cycle still apply. Raising power is not a cure for a blocked antenna or a poor mounting position                                  |
| Receiver sensitivity   | −137 dBm at 300 bps                                                                                | Treat the link budget as a planning check, not proof that the installed path is clear                                                                          |
| Antenna                | Internal on these models unless the exact variant is external                                      | Keep the transceiver away from metal enclosures and dense obstacles. For external-antenna variants, follow the model-specific cable and connector instructions |

Milesight's low-power devices expect the gateway and server to agree on channel masks. On CN470, US915 and AU915, use the gateway's approved eight-channel block rather than enabling random channels. A join request visible at the gateway with no accept normally points to a key, JoinEUI, channel-plan or replay-window mismatch. A join request absent from the gateway log points first to band, antenna, power or gateway coverage.

The EM500-PP reports pressure from a cabled process probe and must be selected by range, medium, connection and process temperature, not only by radio band. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The EM500-PP pressure probe has its own process rating and medium compatibility; the IP67 transceiver rating does not qualify the wetted path. Isolate and depressurise the process before installation or maintenance.

### Commissioning the EM500-PP without guesswork

Commission locally, record what was written, then join with the frame log open. The order matters: if the device joins before the server profile, decoder and payload topic are ready, the first frames are easy to misclassify and difficult to reproduce later.

1. **Record the identity before changing anything.** Photograph the label and transcribe the DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band. Confirm that the serial-number characters used for an ABP DevAddr are copied exactly.
2. **Open the correct local path.** EM500 models expose NFC and an internal USB Type-C port for ToolBox. EM400-UDL documents NFC configuration. Remove a thick phone case, hold the NFC antenna over the marked area, read first, then write. The default ToolBox password is `123456`; change it and retain the new value in the site secret store.
3. **Write identity and radio settings as one controlled block.** Use OTAA, the correct JoinEUI, the regional plan, the approved channel mask and FPort 85. Try the Q4-2025-or-later `DevEUI + DevEUI` AppKey rule for a new EM500 first; for a legacy unit, check the delivery documentation before trying the older shared key. For EM400-UDL, verify the key rule with Milesight because its current user guide prints the legacy key.
4. **Configure the physical measurement before enabling alarms.** Enter the right probe range or scenario, units, mounting orientation and tilt switch. A correct temperature or distance reading from the wrong range or scenario can still be wrong as a level measurement.
5. **Set cadence, storage and retransmission together.** Collection interval, reporting interval, alarm repeat count, local storage and retransmission each consume energy. Record the values, write them, read them back and save a ToolBox template labelled with the date and firmware.
6. **Join on a known-good gateway.** Confirm the join-accept in the server, then inspect the first basic-information frame and one periodic frame. Check DevEUI, port, FCnt, RSSI/SNR, battery, units and timestamps before the sensor leaves the bench.
7. **Exercise every output normally used by the site.** Raise and clear a threshold if safe, issue a harmless configuration readback, retrieve one history record and block the gateway long enough to prove that the documented storage/retransmission behaviour occurs. Do not assume an alarm byte works because a periodic value decodes.
8. **Seal and hand over with evidence.** Reassemble seals, cable glands and antenna connectors exactly as shown in the installation chapter. Photograph the finished mounting, cable strain relief, cable route, ground/lightning protection and configuration summary.

The most common commissioning error is not a radio failure. It is a server configured for the previous model's parser, units or reporting interval. Keep a model-specific decoder profile and a versioned configuration record.

### Decoder implementation checklist

A production decoder should be deterministic, reject impossible lengths and never turn a diagnostic byte into a measurement. Review these points against each model's uplink table.

* **Parse by channel and type, not fixed offset.** A periodic frame can contain battery, primary measurement, secondary measurements and alarm flags. Basic-information, alarm and history records have different shapes. Walk the buffer until it is exhausted and fail cleanly on unknown or truncated fields.
* **Apply the stated signedness and divisor.** Temperature is typically signed INT16 divided by 10. Pressure, distance, depth and level use the specific signed or unsigned type and scale in the model table. A negative reading rendered near 65,000 is an unsigned-conversion bug.
* **Treat invalid sensor codes as data quality, not numbers.** Milesight uses all-`ff` fields or special values to indicate collection failure or out-of-range data. Publish `null` plus a reason, and expose the raw hexadecimal string.
* **Keep alarms separate from periodic measurements.** A periodic measurement, a threshold frame, an alarm-dismiss frame, a low-battery byte and a retransmitted history record have different operational meanings even when they reuse a channel/type pair.
* **Preserve payload time.** History records begin with a Unix timestamp. Use that timestamp for the sample, keep receive time separately, and show the configured time zone because the payload timestamp itself is UTC-based.
* **Scope downlinks to the model.** Commands such as pressure calibration, light calibration, CO2 background calibration and radar scenario selection are not interchangeable. Validate the command length and read back the result.
* **Version the decoder with the firmware.** Record a commit or configuration version in the network server. Store regression vectors for periodic, alarm, low-battery and history frames, including negative values and malformed lengths.
* **Review Milesight's public decoder repository, then test it.** `Milesight-IoT/SensorDecoders` is useful evidence for field names and known firmware variants, but it is not a substitute for testing the exact payload examples on this page.

### Installation, enclosure and electrical practice

These sensors are outdoor-rated, but their ratings are conditional. An IP67 transceiver is not a licence to submerge it unless the model says so; EM410-RDL alone specifies IP68 at 1 m for 48 hours. Respect the separate rating of every probe, cable and light head.

Mount the transceiver where the radio path is clear. Metal cabinets, foil-faced insulation, concrete pockets, equipment rooms and direct mounting against a steel pipe can reduce range or detune the antenna. Use the supplied wall, pole or DIN bracket as intended, keep fasteners and screw caps sealed, and leave a service loop rather than pulling a cable tight.

For wired probes, isolate or depressurise the process before opening a pipe or tank. Follow site permit-to-work, lockout/tagout, hot-work, pressure and chemical procedures. Check that the probe material, temperature range, cable jacket and process connection are compatible with the actual medium; a datasheet range is not a material compatibility certificate for every chemical. Route cables through the documented gland, tighten only to the instructed torque and make a drip loop where liquid can run down the lead.

For outdoor units, consider surge and lightning exposure, UV, frost, flooding and maintenance access. A radio cable, pressure transducer or submersible level probe can be destroyed by a surge even when the transceiver survives. Follow local electrical code and the site's grounding design; do not improvise a safety earth through a signal wire.

### Battery, storage, firmware and lifecycle

The long-life estimates are laboratory figures for a stated interval and temperature, not a warranty for an arbitrary schedule. Increasing report frequency, collection frequency, retries, alarm repeats, storage, retransmission and scanning all reduce life. Cold temperature also reduces usable capacity. Calculate a site budget from the actual uplink length, spreading factor, interval and retry policy, then add margin.

Replace only with the specified ER34615 Li-SOCl₂ cell where the model uses one, or the two ER26500 cells specified for EM400-UDL. Alkaline cells are explicitly unsupported. Replace batteries in a dry, ESD-safe work area, preserve seals and dispose of cells under local rules. A low-battery uplink means plan replacement, not merely silence the alarm.

Local storage and retransmission are recovery features, not a guarantee of unlimited outage buffering. Check the documented record count, enable storage and retransmission only after time synchronisation, and confirm that the server recognises duplicate retransmitted frames. Do not rely on a history query to retrieve more than the documented per-range limit.

Keep join keys, ABP session keys and the ToolBox password in a secret manager. Record the installed firmware and guide revision with the asset. If FUOTA or local upgrade is used, schedule it outside a critical reporting window, confirm battery state and repeat the payload regression afterwards. At decommissioning, remove the device from the network server, delete dashboards and alarms, wipe local configuration and retain the final configuration and firmware record for the required retention period.

### Downloads, revisions and validation trail

Use the official pages below as primary sources. Check the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command or limit as current. The OpenELAB retailer comparison workbook is a purchasing snapshot only: it helps identify the packet and price to investigate, not the radio band, probe length or firmware behaviour. Confirm those in writing before purchase.

This page aims to make the official documentation usable and auditable, not to replace it. Where two official sources disagree, both statements are shown in the product's source-conflict section. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-SWL](milesight-em500-swl-submersible-level-sensor.md) · [EM500-PT100](milesight-em500-pt100-temperature-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
