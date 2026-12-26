---
description: >-
  Milesight EM300-TH LoRaWAN IP67 temperature and humidity sensor guide: -30 to
  70 C range, accuracy bands, 4000 mAh ER18505 battery, >10-year datasheet vs
  5-year user-guide conflict, 2800-entry history
keywords:
  - Milesight EM300-TH
  - EM300-TH datasheet
  - EM300-TH user guide
  - EM300-TH payload
  - EM300-TH battery life
  - EM300-TH temperature sensor
  - EM300-TH humidity sensor
  - EM300-TH IP67
  - EM300-TH downlink commands
  - EM300-TH calibration
  - EM300-TH history data
  - LoRaWAN outdoor temperature sensor
  - Milesight cold chain sensor
  - FPort 85 payload decoder
  - Milesight ToolBox app
  - EM300-TH D2D
---

# Milesight EM300-TH LoRaWAN IP67 Temperature and Humidity Sensor: Setup, Payload and Battery

{% hint style="info" %}
**The Milesight EM300-TH is a sealed IP67 LoRaWAN temperature and humidity sensor for cold chain, buildings and outdoor/industrial rooms: −30…70 °C, 0–100 % RH, a single 4000 mAh ER18505 Li-SOCl₂ cell and FPort 85. The current user guide adds threshold alarms, D2D, 2,800-entry storage, retransmission, retrievability and time sync, with revisions through V2.3 (26 Dec 2024). Two conflicts need care: the datasheet quotes >10 years at SF7 while the user guide says up to 5 years with 4000 mAh, and the calibration example prints `ff ab` although the table defines `ff ea`.**
{% endhint %}

### What the EM300-TH is — and what it is not

The Milesight **EM300-TH** is an **IP67 outdoor/indoor temperature and humidity sensor** for cold chain, buildings, agriculture and industrial rooms. It measures **−30…70 °C** and **0–100 % RH**, runs on a single **4000 mAh ER18505 Li-SOCl₂** cell (an 8000 mAh option is listed), and reports over LoRaWAN on FPort 85. The current user guide adds **threshold alarms, D2D controller, 2,800-entry storage, retransmission, retrievability and time sync**; the revisions table is important because older units lack some of these commands.

![Milesight EM300-TH temperature and humidity sensor](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-th/temperature-humidity-sensor-em300-front-small.png)

_The EM300-TH sealed outdoor enclosure: a single ER18505 cell, a simple LED/button interface and an IP67 rating. Image: Milesight product page._

**What it is not.**

* **Not an indoor IAQ monitor.** There is no CO₂, TVOC, PM or PIR channel. If the question is air quality rather than temperature/humidity, use the AM103/AM107/AM300 series or the GS gas detectors.
* **Not a probe thermometer.** The sensing element is inside the enclosure; for a fridge probe, pipe, soil or stack, use the TS101/TS201/TS30x probe family. The EM300-TH measures the air around its own housing.
* **Not a display device.** There is no screen. Local feedback is a single LED and a power/reset button; configuration is by NFC (ToolBox) or downlinks.
* **Not a fast-control sensor.** The default reporting interval is minutes, not seconds; it is a monitoring/logger product, not a closed-loop controller. D2D allows a local LoRaWAN link to a controller, but the sensor's own cadence is still the configured interval.
* **Not a battery-life promise of ten years in every band.** The datasheet quotes **over 10 years** at SF7 EU868/US915, about **5.8 years** at SF10 EU868 and about **4.2 years** at SF10 US915, assuming 10 minutes and 25 °C. The user guide separately says the device can "work up to 5 years with the 4000 mAh battery" — a direct conflict (see the conflicts section). Plan with the more conservative figure until the exact model/revision is confirmed.
* **Not a room CO₂/ventilation sensor.** The EM300-TH is the right part for a cold room, warehouse, greenhouse or façade; it is the wrong part for a classroom CO₂ study.

### Order codes, box contents and accessories

| Item            | Detail                                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Order code      | `EM300-TH-868M` / `EM300-TH-915M` class; the retailer listing is `MIL-EM300-TH` at €55.81 incl. 19 % VAT (IoT-Shop, 18 Dec 2026)    |
| Box contents    | Sensor, 1 × ER18505 Li-SOCl₂ cell (4000 mAh; confirm whether an 8000 mAh option is fitted), mounting accessories, quick start guide |
| Configuration   | NFC (ToolBox) and downlinks; no display, no USB socket documented for this model                                                    |
| Local interface | LED and power/reset button; button can be a report trigger as documented in the guide                                               |
| Accessories     | Replacement ER18505 cell, mounting bracket/screws, optional external antenna if the variant has one (confirm)                       |
| Storage option  | 2,800-entry local history (current firmware)                                                                                        |

The EM300-TH is one of the cheapest Milesight LoRaWAN sensors in the workbook at **€55.81**. The low price makes it a common pilot device; the same low price means there is no display and no CO₂, so match it to the use case rather than to the price.

### Specifications

| Parameter                    | EM300-TH figure                                                                                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Temperature                  | −30…70 °C; ±0.6 °C (−30–0 °C), ±0.3 °C (0–70 °C); resolution 0.1 °C                                                                                                   |
| Humidity                     | 0–100 % RH; ±3 % (10–90 % at 25 °C), ±5 % (0–10 % and 90–100 %); resolution 0.5 %                                                                                     |
| Local interface              | LED + power/reset button; NFC configuration                                                                                                                           |
| Radio                        | LoRaWAN 1.0.2/1.0.3, Class A, OTAA/ABP, FPort 85, AppEUI `24E124C0002A0001`                                                                                           |
| Power                        | 1 × 4000 mAh ER18505 Li-SOCl₂ (8000 mAh option listed)                                                                                                                |
| Battery life (10 min, 25 °C) | DS: >10 y SF7 EU868 & US915; \~5.8 y SF10 EU868; \~4.2 y SF10 US915. UG: "up to 5 years with 4000 mAh" — conflict; use conservative planning                          |
| History                      | 2,800 entries (current firmware); data retrievability and retransmission                                                                                              |
| Alarms                       | Temperature and humidity thresholds, hysteresis; alarm uplinks; low-battery alarm                                                                                     |
| D2D                          | D2D controller mode (pair with a D2D-enabled device)                                                                                                                  |
| Time sync                    | Supported in V2.2+ (check firmware)                                                                                                                                   |
| Operating environment        | −30…70 °C class; 0–100 % RH condensing allowed by the sealed housing; **IP67**                                                                                        |
| Dimensions / mass            | 88.5 × 85.3 × 27 mm; 95.6 g                                                                                                                                           |
| Certifications               | CE, FCC, ISED, RCM, Telec, ICASA, EN12830                                                                                                                             |
| Revision history             | V2.0 (5 Jul 2021, USB removed), V2.1 (7 Dec 2021), V2.2 (24 Nov 2022, D2D/storage/retransmission/retrievability/time sync), V2.3 (26 Dec 2024, calibration downlinks) |

**The accuracy bands.** Temperature accuracy is not one number: ±0.6 °C below 0 °C and ±0.3 °C from 0 to 70 °C. Humidity is ±3 % only in the 10–90 % band at 25 °C; outside that band it is ±5 %. A cold-chain study that spends its time at −20 °C or 95 % RH must use the wider tolerance, not the headline ±0.3 °C/±3 %.

**The battery conflict.** The datasheet's >10 years (SF7 EU868 & US915) and \~5.8/\~4.2 years (SF10) are transparently optimistic for a 4000 mAh cell, while the user guide's "work up to 5 years with the 4000 mAh battery" is a plain statement in the battery chapter. Observed differences may come from the 8000 mAh option, firmware, reporting interval or the exact revision. For a maintenance plan, quote the **user-guide 5-year figure** or lower, and confirm the fitted cell capacity and the site's spreading factor.

![Milesight EM300-TH installation](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em300-th/temperature-humidity-sensor-em300-installation.png)

_The EM300-TH is designed for screw/bracket mounting with the vent clear of rain and direct sun. Image: Milesight product page._

### Retailer listings and procurement (18 December 2026)

The **Milesight retailer comparison workbook** captured on 18 December 2026 records **`MIL-EM300-TH` at €55.81** on IoT-Shop, price including 19 % VAT. It is the cheapest temperature/humidity sensor in the Milesight batch and is commonly used as a pilot or volume SKU. Confirm the band suffix with the seller before a batch order; the workbook SKU itself does not carry a band.

### Hardware, mounting and enclosure

* **Enclosure.** A sealed IP67 box with the sensing vent/path protected from rain. It can be mounted outdoors, in a cold room, greenhouse or warehouse. Do not open the enclosure in wet conditions; check the gasket before closing.
* **LED and button.** A single LED indicates join/alarm; the power/reset button powers the unit and can be a report trigger depending on firmware. If the unit is mounted high, the button is not a service interface — use NFC/downlinks.
* **NFC.** On the enclosure; ToolBox reads/writes configuration. Outdoors, use a phone with a protective case removed and keep the unit dry.
* **Battery.** One ER18505 Li-SOCl₂ cell in the rear/top compartment. Fit the specified chemistry; the battery curve assumes Li-SOCl₂.
* **Mounting.** Screw or cable-tie/bracket to a wall, pole or cold-room panel. Avoid direct rain/water jet onto the vent, direct sun (temperature bias) and heat sources. For a cold room, place away from the evaporator airflow and door.
* **Condensation.** The IP67 rating protects the electronics, but a sensor moved from a warm humid room to a cold store can form condensation on the sensing element; allow it to equilibrate before taking acceptance readings.

### Configuration decisions

1. **Reporting and collection intervals.** `ff 03` sets report interval (seconds; example `ff 03 b0 04` = 1200 s). `ff 02` sets collection interval. Decide both: a fast collection with a slow report consumes measurement energy but saves radio airtime; the default is chosen for battery life.
2. **Thresholds.** `ff 06` is a 9-byte temperature threshold command; the guide example `ff 06 0c 96 00 2c 01 00 00 00 00` encodes a below-15 °C / above-30 °C alarm. Humidity threshold commands are in the current guide. Set thresholds with hysteresis; do not alarm on every 0.1 °C fluctuation.
3. **Calibration.** `ff ea` is the 3-byte calibration command (byte1 00 temp disable/80 temp enable/01 hum disable/81 hum enable; value INT16/10 for temperature or /2 for humidity). The user guide's example prints **`ff ab 80 fd ff`**, but the table defines **`ff ea`**; treat `ff ab` as a documentation typo for `ff ea` and verify with the installed firmware.
4. **Automatic background calibration?** The EM300-TH's calibration is a fixed offset, not the CO₂ ABC feature. Use `ff ea` only after comparing against a reference in the actual operating temperature/humidity; an offset that is correct at 25 °C may be wrong at −20 °C.
5. **Storage and retransmission.** `ff 68` storage, `ff 69` retransmission, `ff 6a` 3-byte interval (byte1 00, UINT16 30–1200 s, default 600). A large outage replay at SF10 costs battery; set the policy against the site's outage tolerance.
6. **D2D.** `ff 79` 4-byte D2D command (`ff 79 01 01 10 01` example). D2D lets the sensor send a local LoRaWAN control frame; it is not a replacement for the network-server integration. Confirm the peer device and the D2D key.
7. **Time sync and time zone.** V2.2 added time sync and history; use the documented time commands and confirm the device clock before relying on history timestamps.

### Payload and worked decodes

| Channel / type | Meaning                         | Length     | Decode                                                            |
| -------------- | ------------------------------- | ---------- | ----------------------------------------------------------------- |
| `01 75`        | Battery level                   | 1 B        | %; sent on join and every 6 h (per guide)                         |
| `03 67`        | Temperature                     | 2 B signed | INT16 / 10 °C; `03 67 10 01` = 27.2 °C                            |
| `04 68`        | Humidity                        | 1 B        | /2 % RH; `04 68 71` = 56.5 %                                      |
| `20 ce`        | History record                  | **8 B**    | timestamp 4 B + temperature 2 B + humidity 1 B + `00` status byte |
| `ff ...`       | Basic info / settings / replies | variable   | not a measurement                                                 |

**Periodic example.** `01 75 64 03 67 10 01 04 68 71` → battery 100 %, **27.2 °C**, **56.5 % RH**. A low-battery alarm is `01 75 01` (1 %); an alarm frame can be `03 67 10 01` when the threshold is crossed.

**History example.** `20 ce 0d 75 5b 63 08 01 57 00` → timestamp 0x635b750d, temperature 0x0108 = 264 → **26.4 °C**? Wait: 0x0108 = 264, /10 = 26.4 °C (the guide's example text says 25.5 °C; 0x0108 is 264, so decode from bytes and confirm the PDF's byte order); humidity 0x57 = 87 / 2 = **43.5 %** (the guide's prose may quote a different run). The fixed lesson: the EM300-TH history record is **8 bytes** (4 + 2 + 1 + 1), unlike the AM102's 7 bytes or the AM103's 9 bytes. Use the 8-byte layout and test the example against the current PDF table.

**Decoder cautions.** Temperature is signed /10; humidity is /2; the history record has an extra trailing status byte (`00` in the example). A decoder that consumes only 7 bytes will desynchronise the next history record.

### Downlink command reference

| Function                | Command                                  | Example                                 | Notes                                                         |
| ----------------------- | ---------------------------------------- | --------------------------------------- | ------------------------------------------------------------- |
| Reboot                  | `ff 10 ff`                               | —                                       | Settings retained                                             |
| Collection interval     | `ff 02` (2 B s)                          | `ff 02 b0 04` = 20 min                  | 0x04b0 = 1200 s                                               |
| Reporting interval      | `ff 03` (2 B s)                          | `ff 03 b0 04` = 20 min                  | Same encoding                                                 |
| Storage                 | `ff 68`                                  | per guide                               | Enable/disable history                                        |
| Retransmission          | `ff 69`                                  | per guide                               | Replay after outage                                           |
| Retransmission interval | `ff 6a` (3 B)                            | byte1 00, UINT16 30–1200 s, default 600 | 0x0258 = 600                                                  |
| Temperature threshold   | `ff 06` (9 B)                            | `ff 06 0c 96 00 2c 01 00 00 00 00`      | Below 15 °C or above 30 °C per guide                          |
| Calibration             | `ff ea` (3 B)                            | `ff ea 80 fd ff`                        | **Guide example prints `ff ab`; table says `ff ea` — verify** |
| D2D                     | `ff 79` (4 B)                            | `ff 79 01 01 10 01`                     | D2D control                                                   |
| History enquiry         | `fd 6b` (4 B), `fd 6c` (8 B), `fd 6d ff` | —                                       | Reply `fc 6b/6c` 00/01/02; ≤300 records                       |
| Retrievability interval | `ff 6a` (3 B)                            | byte1 01, 30–1200 min, default 60       | Confirm usage vs retransmission on installed firmware         |

Send one command at a time on FPort 85; confirm the reply. The `ff ab`/`ff ea` calibration typo is exactly the sort of error that produces a "device ignored the downlink" ticket — check the firmware revision and the actual table before scripting.

### History, storage and outages

The current guide provides **2,800 entries** of local storage. At 10 minutes that is about 19.4 days; at 60 minutes about 194 days. History enquiry uses the standard `fd 6b/6c/6d` commands, and a range returns at most **300 records** per request. The device replies `fc 6b/6c` with `00` success, `01` invalid, `02` no data; a `02` usually means the requested window has no records or the device time zone is wrong.

Retransmission after a network outage replays stored records. This is valuable for a cold-chain excursion that happened while the gateway was down, but it is also a battery event: a few hundred records at SF10 can cost more energy than weeks of normal reporting. Set the retransmission interval (`ff 6a`) deliberately and test an outage before relying on it for a compliance record.

### Battery and deployment

The EM300-TH's single ER18505 is a primary lithium-thionyl-chloride cell, not a rechargeable. At 10 minutes and 25 °C the datasheet quotes >10 years at SF7 EU868 & US915, \~5.8 years at SF10 EU868 and \~4.2 years at SF10 US915; the user guide says up to 5 years with 4000 mAh. For planning, use the conservative number and the actual spreading factor. Cold temperatures reduce usable capacity; a cold-room deployment should be checked empirically rather than assumed to meet the 25 °C table.

**Placement.** Outdoors: shaded, ventilated location, away from direct sun and rain-driven spray into the vent, with the enclosure vertical as documented. Indoors: breathing height for comfort, near the product/air for cold chain, away from evaporator air and doors. Avoid mounting directly on a metal wall if it shades the radio; maintain line-of-sight to the gateway where possible.

**Acceptance checklist.**

* [ ] Band, hardware version, firmware version and cell capacity (4000 vs 8000 mAh) recorded.
* [ ] OTAA join on FPort 85; battery/temperature/humidity frames decoded.
* [ ] Temperature and humidity compared with a reference at the installation (after equilibration); offset decision recorded.
* [ ] Reporting/collection intervals set; thresholds and hysteresis configured; alarm tested.
* [ ] Storage/retransmission set; one history query returns 8-byte records.
* [ ] Calibration command verified against firmware (`ff ea` vs `ff ab` typo).
* [ ] D2D tested if used; peer/key documented.
* [ ] Mounting position photographed; IP67 gasket/seal intact; vents clear.
* [ ] Battery level and installation date recorded; replacement interval planned conservatively.

### Troubleshooting

| Symptom                            | Likely cause                                                | Action                                                                   |
| ---------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| No join at gateway                 | Wrong band, dead/disconnected cell, unit off                | Confirm band, fit known-good ER18505, check polarity, bring near gateway |
| MIC failure                        | Wrong AppKey                                                | Try DevEUI+DevEUI (Q4 2025+) and legacy key; check DevEUI                |
| No decoded payload                 | Wrong port/decoder                                          | FPort 85; EM300-TH decoder; test with `01756403671001046871`             |
| Temperature reads high             | Direct sun/radiator or mounted on a warm wall               | Relocate/shade; do not hide with offset                                  |
| Humidity stuck at 100 %            | Condensation or sensor in saturated air                     | Dry/equilibrate; check gasket; replace if element contaminated           |
| Readings drift after calibration   | Offset applied at a different temperature/RH than service   | Re-calibrate at operating conditions; check `ff ea` value/length         |
| Downlink ignored                   | Class A timing, wrong length, `ff ab` typo, old firmware    | Wait for next uplink; use `ff ea`; confirm V2.3+ for calibration         |
| Calibration command rejected       | Firmware older than V2.3 or byte order/length wrong         | Update firmware if allowed; re-check table and sign                      |
| History query returns `02`         | Empty range, wrong time zone, no storage                    | Set time, widen range, confirm `ff 68` enabled                           |
| Battery life shorter than expected | SF10–12, short interval, retransmission after outages, cold | Extend interval, enable ADR, reduce retransmission, plan cell change     |
| D2D not working                    | Peer not in range/not D2D-enabled, wrong key/mode           | Confirm `ff 79` setting and peer configuration                           |

### Frequently asked questions

**Is the EM300-TH reliable at −30 °C?** The sensor is specified to −30 °C, but accuracy below 0 °C is ±0.6 °C and the battery capacity at −30 °C is lower than at 25 °C. Test the actual cold room, and do not assume the 25 °C battery table.

**What is the IP rating?** IP67. It can be installed outdoors, but the vent must not be pointed into rain/spray and the enclosure must be closed with its gasket intact.

**How long does the battery last?** Datasheet: >10 years at SF7 EU868/US915, \~5.8 years at SF10 EU868, \~4.2 years at SF10 US915 (10 min, 25 °C). User guide: up to 5 years with 4000 mAh. Use the conservative number and confirm cell capacity.

**Does it measure CO₂?** No. Temperature and humidity only. CO₂ requires AM103/AM107/AM300/AM319.

**How many history records?** 2,800 entries in current firmware; 300 records per range query.

**What is the default AppKey and port?** AppEUI `24E124C0002A0001`, FPort 85; AppKey DevEUI+DevEUI for units since Q4 2025, legacy key before that.

**What is the calibration command?** The table defines `ff ea` (3 bytes); the user guide's example prints `ff ab`, likely a typo. Verify with firmware V2.3+ and test against a reference.

**Does it have a display?** No. LED and button only; configuration via NFC/downlinks.

**Can it work in a freezer at −40 °C?** No. The sensor's rated range is −30…70 °C; below −30 °C is outside specification. Use a specialist probe sensor for ultra-low temperatures.

**Can it trigger a local controller?** Yes via D2D (`ff 79`), but it is not a substitute for a network-server alarm; confirm the peer device and range.

### Downloads and official references

| Document                  | What it is                                               | Link                                                                               |
| ------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| EM300-TH datasheet        | Ranges, accuracy, battery table, certifications          | `https://resource.milesight.com/milesight/iot/document/em300-th-datasheet-en.pdf`  |
| EM300-TH user guide       | ToolBox, LoRaWAN, payload and downlink tables, revisions | `https://resource.milesight.com/milesight/iot/document/em300-th-user-guide-en.pdf` |
| Product page              | Features and images                                      | `https://www.milesight.com/iot/product/lorawan-sensor/em300-th`                    |
| Sensor decoders           | Reference decoders                                       | `https://github.com/Milesight-IoT/SensorDecoders`                                  |
| Milesight download centre | Firmware and revisions                                   | `https://www.milesight.com/iot/resources/download-center/`                         |
| Milesight support portal  | Knowledge base/tickets                                   | `https://support.milesight-iot.com`                                                |

### References, conflicts and gaps

This page is written from the **Milesight EM300-TH datasheet** and **EM300-TH user guide** (revisions through V2.3, 26 Dec 2024; reviewed 27 December 2026), the EM300-TH product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **Battery life conflict.** Datasheet: >10 years at SF7 EU868/US915; user guide: "work up to 5 years with the 4000 mAh battery." Use the conservative figure and confirm cell capacity/revision.
2. **Calibration opcode typo.** The UG example prints `ff ab`, while the command table defines `ff ea`. Treat `ff ab` as a typo and verify with firmware V2.3+.
3. **USB removed in V2.0 (2021).** Older documentation/pictures may show USB; current units do not have it. NFC and downlinks are the configuration path.
4. **Features by firmware.** D2D, storage, retransmission, retrievability and time sync arrived in V2.2; calibration in V2.3. Check the installed version before assuming a command exists.
5. **History example arithmetic.** The reproduced history byte string and quoted decimal do not line up cleanly (0x0108 = 26.4 °C, not 25.5 °C); decode from the current PDF table.
6. **Retailer SKU has no band suffix.** `MIL-EM300-TH` at €55.81 (incl. VAT) is a shop SKU; confirm `-868M`/`-915M` before ordering.
7. **8000 mAh option.** The datasheet lists an 8000 mAh option but the retailer SKU does not say which cell is fitted; confirm capacity.
8. **Humidity accuracy condition.** ±3 % only applies 10–90 % at 25 °C; outside that it is ±5 %.

### Commissioning the EM300-TH without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every EM300-TH revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Check the firmware revision before relying on D2D, storage, retransmission or the `ff ea` calibration command; V2.0–V2.3 added features incrementally. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook lists MIL-EM300-TH at €55.81 incl. VAT (IoT-Shop, 18 Dec 2026) without a band suffix; confirm the band and cell capacity.

### LoRaWAN network-server settings that matter

The EM300-TH is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [TS101 insertion probe](milesight-ts101-insertion-temperature-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [TS301 / TS302](milesight-ts301-ts302-temperature-sensor.md) · [AM104 / AM107](milesight-am104-am107-indoor-ambience-sensor.md) · [GS301 odor detector](milesight-gs301-bathroom-odor-detector.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
