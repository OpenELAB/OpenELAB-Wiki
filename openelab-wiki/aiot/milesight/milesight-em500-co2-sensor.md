---
description: >-
  Milesight EM500-CO2 LoRaWAN sensor guide covering NDIR CO2, temperature,
  humidity and pressure, calibration, payload decoding, downlinks and
  troubleshooting.
keywords:
  - Milesight EM500-CO2
  - EM500-CO2
  - LoRaWAN CO2 sensor
  - NDIR CO2 sensor
  - CO2 temperature humidity
  - barometric pressure sensor
  - EM500-CO2 payload
  - EM500-CO2 decoder
  - EM500-CO2 calibration
  - EM500-CO2 datasheet
  - EM500-CO2 user guide
  - indoor air quality
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - parking garage CO2
---

# Milesight EM500-CO2 LoRaWAN CO2, Temperature, Humidity and Barometric Pressure Sensor: Calibration,

{% hint style="info" %}
**The Milesight EM500-CO2 is an outdoor NDIR carbon-dioxide sensor that also reports temperature, relative humidity and barometric pressure. The CO2 cell spans 400–5000 ppm with ±(30 ppm + 3 % of reading) accuracy, the enclosure is IP65, and one 19,000 mAh ER34615 cell is rated at about ten years at a 10-minute interval and 25 °C. The design-critical points are the 400 ppm floor, the NDIR calibration workflow, the 12–18 inch mounting height guidance and the fact that the CO2, temperature and humidity channels share one payload with a 11-byte history record.**
{% endhint %}

### What the EM500-CO2 is — and what it is not

The **Milesight EM500-CO2** is a battery-powered **LoRaWAN 4-in-1 environmental sensor** for places where CO2 accumulates and where the surrounding air also matters: warehouses, basement and underground car parks, barns, forest-fire watch points, greenhouses and smart buildings. It combines an **NDIR (non-dispersive infrared) CO2 cell** with a **MEMS temperature sensor**, a **capacitive humidity sensor** and a **barometric pressure sensor** in an **IP65** ABS+PC enclosure measuring 147.9 × 71 × 69.5 mm and weighing about 434.7 g with the battery.

The CO2 range is **400–5000 ppm** with **1 ppm resolution**. That 400 ppm floor is roughly the current outdoor background, and it is a real instrument limit: the sensor is not specified below 400 ppm and a reading at the bottom of the range should be read as "at or near background", not as a precise ambient figure. Accuracy is quoted as **±(30 ppm + 3 % of reading)** at 0–50 °C and 0–85 %RH. At 1000 ppm that is about ±60 ppm; at 5000 ppm it is about ±180 ppm.

The secondary channels have their own limits:

| Channel             | Range         | Accuracy                                        | Resolution |
| ------------------- | ------------- | ----------------------------------------------- | ---------- |
| Temperature (MEMS)  | −30 to +70 °C | ±0.3 °C (0–70 °C), ±0.6 °C (−30–0 °C)           | 0.1 °C     |
| Relative humidity   | 0–100 %RH     | ±3 % (10–90 %), ±5 % outside                    | 0.5 %RH    |
| Barometric pressure | 300–1100 hPa  | ±1 hPa                                          | 0.1 hPa    |
| CO2 (NDIR)          | 400–5000 ppm  | ±(30 ppm + 3 % of reading) at 0–50 °C, 0–85 %RH | 1 ppm      |

**What it is not.**

* **Not a 0–400 ppm instrument.** The published range starts at 400 ppm. Below that, the output is at the bottom of the specified span and should not be quoted as an absolute concentration.
* **Not a reference-grade gas analyser.** ±(30 ppm + 3 %) is a ventilation-control and safety-screening accuracy, not a calibrated laboratory measurement.
* **Not a combustible-gas or oxygen sensor.** NDIR CO2 is selective to carbon dioxide; it does not detect methane, CO, VOC, smoke or oxygen depletion. For fire detection or confined-space entry, use certified detectors.
* **Not an outdoor-only device.** The IP65 enclosure is rated for harsh outdoor environments but the guide still recommends indoor mounting positions of **12–18 inches (about 30–45 cm) above the floor** where CO2 is expected to be concentrated.
* **Not a humidity-only or pressure-only logger.** All four channels are on one report; you can disable individual channels with `ff 18`, but the calibration and threshold logic is per channel.

### Order codes, box contents and the purchasing snapshot

| Item                    | Documented detail                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model                   | EM500-CO2 (LoRaWAN)                                                                                                                                                 |
| LoRaWAN bands           | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                                                               |
| Workbook row            | Row 39 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                     |
| Workbook SKU            | `MIL-EM500-CO2`                                                                                                                                                     |
| Workbook price snapshot | **€256.92 incl. VAT**                                                                                                                                               |
| Packing list            | 1 × EM500 transceiver (with bracket); 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN clip; 1 × quick guide; 1 × warranty card |
| Configuration           | NFC (ToolBox mobile app), USB Type-C (ToolBox PC software) and downlink                                                                                             |
| Battery                 | 1 × ER34615 19,000 mAh Li-SOCl₂, replaceable                                                                                                                        |
| Manufacturer resources  | EM500-CO2 product page, datasheet and user guide                                                                                                                    |

Confirm the band suffix and whether the DIN clip is included in the chosen order code; the workbook SKU does not carry a band suffix.

### Specifications that drive the design

| Parameter              | Documented value                                                                        | Design implication                                           |
| ---------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Enclosure              | ABS+PC, **IP65**, 147.9 × 71 × 69.5 mm, 434.7 g with battery                            | Splash and dust protected; not submersible and not IP67      |
| Operating temperature  | −30 to +70 °C (device); CO2 accuracy quoted 0–50 °C                                     | The CO2 cell accuracy band is narrower than the device range |
| Relative humidity      | 0–95 % non-condensing (device); CO2 accuracy quoted 0–85 %RH                            | High humidity reduces CO2 accuracy                           |
| Battery                | 1 × ER34615, 19,000 mAh                                                                 | 10 years at 10 min interval, 25 °C (laboratory guide)        |
| Reporting interval     | Minutes, default 10 min (see the EM500 general settings)                                | Shorter intervals reduce life                                |
| Data storage           | 1,000 records; retransmission supported                                                 | Outage recovery and history queries                          |
| Threshold alarms       | Temperature, CO2, temperature mutation                                                  | Configurable via `ff 06`                                     |
| Calibration            | Temperature, CO2 numerical, CO2 manual, auto background, pressure/altitude compensation | Wide calibration menu; use with care                         |
| Configuration          | NFC, USB Type-C (internal), downlink                                                    | USB Type-C is inside the sealed housing                      |
| Antenna                | Internal                                                                                | Keep the transceiver away from metal                         |
| Approvals              | CE, FCC, LoRaWAN Certified, ISED, ICASA, Telec (per datasheet list); RoHS               | No hazardous-area certification                              |
| Tx power / sensitivity | 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; −137 dBm @ 300 bps                | Band-dependent                                               |

### How the measurements behave in a real space

**CO2 is heavier than air in still conditions**, which is why the guide says to mount **no higher than 12–18 inches above the floor**. In a well-mixed ventilated room, CO2 is close to uniform and height matters less; in a warehouse corner, a car-park bay or a barn, the floor-level concentration is the one that matters. Milesight's guidance for enclosed or variable spaces is to **add one more sensor** rather than assume one unit represents the room.

**NDIR drift and calibration.** All NDIR CO2 sensors drift slowly. The EM500-CO2 offers several calibration paths:

* **CO2 numerical calibration** (`fff104` + enable + INT16 ppm) — add a fixed offset against a reference instrument.
* **CO2 manual calibration** (`ff1a03`) — put the device **outdoors for more than 10 minutes**, then trigger calibration; this sets the endpoint to a background value. It assumes the outdoor air is a valid 400 ppm-class reference.
* **CO2 auto background calibration** (`ff39` + enable + period hours + value ppm) — periodically re-zeros to the configured background, e.g. `ff3901a8009001` = enable, 168 h (7 days), 400 ppm.
* **Restore factory calibration** (`ff1a00`).

Manual and auto background calibration are only valid where the sensor regularly sees genuine outdoor air. A sensor in a sealed plant room that never sees background will be mis-calibrated by these commands. Use a reference gas or a numerical offset in that case, and record which method was used.

**Pressure and altitude compensation.** `ff87` takes 3 bytes: `00` disable, `01` barometric pressure compensation, `03` altitude compensation with an altitude of 0–5000 m in bytes 2–3. This matters for barometric readings at altitude and for CO2 if the site is far from sea level.

**Temperature mutation alarm.** The device can raise a `83 d7` frame when the temperature changes abruptly by more than a configured threshold. It is a change detector, not a certified rate-of-rise detector.

**Time and time zone.** The device clock can be set through ToolBox or `DeviceTimeReq` (LoRaWAN 1.0.3); the time zone is set with `ff17` (INT16 ÷ 10, e.g. `ff17ecff` = UTC−2). History records carry a UTC Unix timestamp; display in local time only after applying the configured time zone.

### Mounting the sensor correctly

* **Height.** Mount **no higher than 12–18 inches (about 30–45 cm) above the floor** where CO2 concentration is expected; this is the guide's explicit guidance.
* **Coverage.** In enclosed or variable spaces, add **one more sensor** rather than extrapolating from a single point.
* **Air flow.** Avoid dead corners, sealed cupboards and direct blasts from heaters, vents or doors. A sensor in a stagnant pocket reads the pocket, not the room.
* **Avoid condensation.** IP65 protects the housing, but condensation on the NDIR cell degrades accuracy. Keep non-condensing conditions and avoid direct water spray.
* **Radio.** Keep the transceiver away from large metal surfaces that attenuate the internal antenna; use the supplied bracket, hose clamp or optional DIN clip.
* **Service access.** Leave room to reach the NFC area and the USB Type-C port for calibration and firmware work.

### Power-on, LED, button and local configuration

* Internal LED indicator and internal power/reset button: **>3 s** to power off, **>10 s** to reset, **short press** for a status check.
* Configuration over **NFC** (ToolBox mobile app), **USB Type-C** (ToolBox PC software; internal port) or **downlink**.
* Default ToolBox password **`123456`**; change it and record the new value.
* Read the device first, then write; a failed NFC read should be retried after moving the phone, not overwritten.

### LoRaWAN identity, AppKey and payload framing

Shared EM500 platform: **AppEUI `24E124C0002A0001`**, **FPort 85**, LoRaWAN **1.0.2/1.0.3**, fixed **Class A**, OTAA or ABP. Default AppKey **`DevEUI + DevEUI`** for units since Q4 2025 (earlier `5572404C696E6B4C6F52613230313823`); ABP defaults use the legacy string for NwkSKey/AppSKey and the 5th–12th SN digits as DevAddr. Tx power 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; sensitivity −137 dBm @ 300 bps.

**Uplink channel map (FPort 85).**

| Channel/type | Meaning                    | Format                                                                        |
| ------------ | -------------------------- | ----------------------------------------------------------------------------- |
| `01 75`      | Battery                    | UINT8, %                                                                      |
| `03 67`      | Temperature                | INT16 ÷ 10, °C                                                                |
| `04 68`      | Humidity                   | UINT8 ÷ 2, %RH                                                                |
| `05 7d`      | CO2                        | UINT16, ppm                                                                   |
| `06 73`      | Barometric pressure        | UINT16 ÷ 10, hPa                                                              |
| `83 d7`      | Temperature mutation alarm | INT16 temp ÷ 10, INT16 mutation ÷ 10, byte `02`                               |
| `20 ce`      | Historical record          | 11 bytes: Unix time (4), CO2 (2), pressure (2), temperature (2), humidity (1) |
| —            | Collection failure         | all `ff` in the field                                                         |

### Worked payload decodes

**Periodic report.**

`03671001 046871 057dcd04 06735127`

* `03 67 10 01` → `0x0110` = 272 → **27.2 °C**.
* `04 68 71` → `0x71` = 113 → **56.5 %RH**.
* `05 7d cd 04` → `0x04cd` = **1229 ppm CO2**.
* `06 73 51 27` → `0x2751` = 10065 → **1006.5 hPa**.

**Historical record.**

`20ce 0d755b63 c903 6427 0101 75`

* `20 ce` → history header.
* `0d 75 5b 63` → Unix time 1,666,938,125 s.
* `c9 03` → CO2 `0x03c9` = **969 ppm**.
* `64 27` → pressure `0x2764` = 10084 → **1008.4 hPa**.
* `01 01` → temperature `0x0101` = 257 → **25.7 °C**.
* `75` → humidity 117 → **58.5 %RH**.

**Temperature mutation alarm.**

`83d722010c0002`

* `83 d7 22 01` → `0x0122` = 290 → **29.0 °C**.
* `0c 00` → `0x000c` = 12 → **1.2 °C mutation**.
* `02` → mutation alarm.

**Battery and poor-signal frames.** `017564` = 100 % battery; `017501` = 1 % low-battery alarm. Any all-`ff` field is a collection failure — publish null with a reason.

### Calibration, thresholds and downlinks

**Data collection settings.** `ff18` (2 bytes): byte 1 selects the sensor (`00` all, `01` temperature, `02` humidity, `05` CO2, `06` barometric pressure), byte 2 enables (`01`) or disables (`00`). Example `ff180101` disables temperature.

**Calibration.**

| Item                            | Command                            | Example                                               |
| ------------------------------- | ---------------------------------- | ----------------------------------------------------- |
| Temperature calibration         | `fff1 00` + enable + INT16 ÷ 10 °C | `fff10001fdff` = −0.3 °C                              |
| CO2 numerical calibration       | `fff1 04` + enable + INT16 ppm     | —                                                     |
| CO2 manual calibration          | `ff1a03` (outdoors >10 min first)  | `ff1a03`                                              |
| CO2 restore factory calibration | `ff1a00`                           | `ff1a00`                                              |
| Auto background calibration     | `ff39` + enable + hours + ppm      | `ff3901a8009001` = 168 h, 400 ppm                     |
| Pressure/altitude compensation  | `ff87` + mode + altitude           | `00` disable, `01` barometric, `03` altitude 0–5000 m |

**Thresholds.**

| Item                  | Byte 1 codes                                                         | Value fields                     |
| --------------------- | -------------------------------------------------------------------- | -------------------------------- |
| Temperature threshold | `10` disable, `51` below, `52` over, `53` within, `54` below-or-over | INT16 ÷ 10 °C, min then max      |
| CO2 threshold         | `08` disable, `49` below, `4a` over, `4b` within, `4c` below-or-over | UINT16 ppm, min then max         |
| Temperature mutation  | `1d` disable, `5d` enable                                            | mutation threshold INT16 ÷ 10 °C |

Example — temperature below 15 °C or over 30 °C: `ff065496002c0100000000`. Alarm reporting times: `fff2`; alarm dismiss report: `fff5` (00 disable, 01 enable).

**General downlinks.** Reboot `ff10ff`; collect interval `ff02` + UINT16 s (example `ff02b004` = 1200 s = 20 min); report interval `ff03` + UINT16 s (example `ff03b004`); data storage `ff68`; retransmission `ff69`; retransmission interval `ff6a00` + UINT16 s (30–1200, default 600); time zone `ff17` INT16 ÷ 10 (example `ff17ecff` = UTC−2); device time `ff11` Unix timestamp; sync with LNS `ff4a`.

**History enquiry.** `fd6b` + timestamp for the nearest record; `fd6c` + start + end for a range; `fd6dff` to stop. Replies are `fc6b`/`fc6c` with a status byte (`00` success, `01`/`02` other). The retrievability interval is `ff6a01` + UINT16 seconds (30–1200, default 60), and a range returns at most **300 records**.

### History, battery and schedule planning

The EM500-CO2 stores **1,000 records** and supports retransmission and retrievability. Enable storage before relying on `fd 6b`/`fd 6c`, and confirm the clock is set — history timestamps are UTC from the device clock. The ToolBox app exports only the last 14 days.

Battery: one ER34615 at **10 years (10 min interval, 25 °C)**. The NDIR cell draws more than a simple temperature sensor, so the headline figure assumes the default 10-minute report. Shortening the interval, enabling retransmission, rejoin or frequent alarmed reports all reduce life. Cold temperatures reduce usable capacity, and alkaline cells are not supported.

### Site acceptance checks

1. **Identity.** Photograph the label; record DevEUI, serial number, band, hardware and firmware versions.
2. **Decode.** Verify a basic-information frame and a periodic frame decode all four channels with correct scaling.
3. **Placement.** Confirm the mounting height (12–18 in / 30–45 cm where applicable), air flow and absence of direct spray.
4. **Calibration baseline.** Record whether the unit is factory-calibrated or has a manual/auto background calibration, and when it was last performed.
5. **Threshold.** Trip and clear a CO2 or temperature threshold if safe, and confirm the alarm frame.
6. **History.** Retrieve one record and confirm the timestamp and field order.
7. **Radio.** Confirm join, port 85, FCnt, RSSI/SNR and the channel plan.
8. **Physical.** Confirm the cover, gland and bracket are sealed and the unit is clear of metal obstructions.

### Troubleshooting

| Symptom                                       | Likely cause                                 | What to check                                                                     |
| --------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| CO2 reads at or near 400 ppm in a closed room | Sensor calibration or range floor            | Check `ff1a03` background calibration and ventilation; 400 ppm is the range floor |
| CO2 drifts over weeks                         | Normal NDIR drift                            | Schedule auto background or manual calibration; record the method                 |
| CO2 value is `ffff`                           | Collection failure                           | Check the NDIR cell and the power/battery state                                   |
| Humidity reads 100 % or 0 %                   | Condensation or out-of-range                 | Check for condensation on the sensor intake; verify 0–100 % range                 |
| Temperature reads −30 °C in a warm room       | Wrong decoder scaling or °C/°F               | Confirm INT16 ÷ 10 and the configured unit                                        |
| Pressure reads 0 or 1000+ hPa                 | Decoder parsing the wrong divisor            | Confirm UINT16 ÷ 10 hPa                                                           |
| Battery drains fast                           | Short interval, retransmission, rejoin, cold | Review the schedule and temperature                                               |
| Device not found by NFC                       | Thick case, misalignment                     | Remove the case, align the antenna with the mark                                  |
| History timestamps wrong                      | Clock not set or time zone unset             | Sync via ToolBox or `DeviceTimeReq`, set `ff17`                                   |

### Frequently asked questions

**How accurate is the CO2 reading?** ±(30 ppm + 3 % of reading) at 0–50 °C and 0–85 %RH. At 1000 ppm that is about ±60 ppm.

**Why does it never read below 400 ppm?** The published range begins at 400 ppm; below that the reading is at the bottom of the specified span.

**How do I calibrate the CO2 cell?** Use a numerical offset (`fff104`), a manual background calibration after >10 min outdoors (`ff1a03`) or an automatic background calibration (`ff39`). Use manual/auto only where the sensor sees real outdoor air.

**Does it measure anything besides CO2?** Temperature, humidity and barometric pressure, all in the same payload. Individual channels can be disabled with `ff18`.

**Is it suitable for a car park or basement?** Yes, with the documented mounting-height and coverage guidance (12–18 inches above the floor; add a sensor in enclosed or variable spaces).

**Is it IP67?** No — the enclosure is **IP65**.

**Does it have local history?** Yes, 1,000 records with retransmission and `fd6b`/`fd6c` queries (300-record range limit).

**Is it certified for hazardous areas?** No hazardous-area certification is listed; approvals include CE, FCC, LoRaWAN Certified and others per the datasheet, plus RoHS.

![Milesight EM500-CO2 sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-co2/em500-outdoor-co2-sensor-front-small.png)

_The EM500-CO2 combines an NDIR CO2 cell with temperature, humidity and pressure sensing. Image: Milesight._ ![EM500-CO2 in an indoor environment](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-co2/em500-outdoor-co2-sensor-wine.jpg)

_Placement must reflect the air being assessed and the documented 12–18 inch floor clearance guidance. Image: Milesight._ ![EM500-CO2 NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-co2/em500-outdoor-co2-sensor-nfc-configuration-a.png)

_NFC is used for commissioning; the CO2 calibration workflow remains a separate, documented operation. Image: Milesight._ ![EM500-CO2 mounting arrangement](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em500-co2/em500-outdoor-co2-sensor-installation-a.png)

_Keep the air intake unobstructed and avoid direct spray, condensation and local exhaust streams. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| EM500-CO2 product page      | https://www.milesight.com/iot/product/lorawan-sensor/em500-co2                    |
| EM500-CO2 datasheet         | https://resource.milesight.com/milesight/iot/document/em500-co2-datasheet-en.pdf  |
| EM500-CO2 user guide        | https://resource.milesight.com/milesight/iot/document/em500-co2-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                   |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                          |
| Milesight support portal    | https://support.milesight-iot.com                                                 |

**Documented conflicts and gaps.**

1. **Frequency list.** The datasheet lists **AS923-1/2/3/4**, while the user-guide revision history notes that **AS923-2/3/4** were added in a later revision. Confirm the exact regional variant.
2. **CO2 range floor.** 400 ppm is the published minimum; lower readings are not validated measurements.
3. **Ingress protection.** The enclosure is **IP65**, not IP67 as on some other EM500 models.
4. **Mounting height.** The 12–18 inch guidance appears in the user guide (installation section) and is easy to miss.
5. **USB Type-C is internal.** It is for configuration and console inside the sealed housing, not a field port.
6. **Calibration assumptions.** Manual and auto background calibration assume the sensor sees genuine outdoor air; a sealed plant room will mis-calibrate.

### LoRaWAN network-server settings that matter

EM500-CO2 uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-CO2 user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM500-CO2 is a four-channel environmental sensor with one NDIR CO2 channel and three supporting environmental channels in each payload. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The CO2 cell's published range starts at 400 ppm, and the NDIR accuracy is ±(30 ppm + 3 % of reading). Manual or automatic background calibration must only be used where the sensor can see genuine outdoor air.

### Commissioning the EM500-CO2 without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-LGT](milesight-em500-lgt-light-sensor.md) · [EM500-SMTC](milesight-em500-smtc-soil-moisture-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
