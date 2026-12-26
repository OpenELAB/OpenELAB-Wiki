---
description: >-
  Milesight EM320-TH LoRaWAN IP67 temperature and humidity sensor guide: -30 to
  60 C accuracy, food-grade enclosure, standard versus Button variant, 2 x 2700
  mAh ER14505 battery, >=10-year life, payload
keywords:
  - Milesight EM320-TH
  - EM320-TH datasheet
  - EM320-TH user guide
  - EM320-TH payload
  - EM320-TH battery life
  - EM320-TH Button
  - EM320-TH IP67
  - EM320-TH downlink commands
  - EM320-TH history data
  - EM320-TH calibration
  - LoRaWAN temperature sensor
  - cold chain temperature sensor
  - Milesight food grade sensor
  - FPort 85 payload decoder
  - Milesight ToolBox app
  - EM320-TH D2D
---

# Milesight EM320-TH LoRaWAN IP67 Temperature and Humidity Sensor: Setup, Payload and Downlinks

{% hint style="info" %}
**The Milesight EM320-TH is a compact IP67, food-grade LoRaWAN temperature and humidity sensor: −30…60 °C with ±0.2 °C from 0–60 °C, ±2 % RH at 25 °C, two ER14505 cells (5400 mAh total) and ≥10 years at 10 minutes and 25 °C. The standard model and the EM320-TH (Button) add an external button, external LED and button-triggered records. Watch four details: CN470 is not supported, humidity appears as either `04 68` or `04 9a`, the history record is 9 bytes, and the `+SS11` kit price is not the sensor price.**
{% endhint %}

### What the EM320-TH is — and what it is not

The Milesight **EM320-TH** is a compact, **IP67, food-grade** LoRaWAN temperature and humidity sensor for cold rooms, refrigerated transport, kitchens, laboratories and building HVAC. It is offered as the standard **EM320-TH** and as the **EM320-TH (Button)** with an external power button, external LED and button-driven collect/report. Both use **two 2700 mAh ER14505 Li-SOCl₂ cells** ("5400 mAh" in some copy means 2 × 2700), a **−30…60 °C** temperature element with ±0.2 °C accuracy from 0–60 °C, and LoRaWAN on FPort 85.

![Milesight EM320-TH temperature and humidity sensor](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em320-th/nfc-1.png)

_The EM320-TH: a compact IP67 temperature/humidity sensor in a food-grade PC+ABS enclosure, available with or without the external button/LED variant. Image: Milesight product page._

**What it is not.**

* **Not a probe thermometer.** The sensor is inside the enclosure. For a fridge probe, pipe, soil or stack use the TS101/TS201/TS30x; for a walk-in cold room the EM320-TH measures the air around the mounted unit.
* **Not an ultra-low-temperature logger.** The sensor is rated to **−30 °C**, not −80 °C. For dry ice, cryogenic or ultra-low freezer monitoring use a suitable specialist probe.
* **Not a CO₂ or IAQ sensor.** Temperature and humidity only. CO₂/TVOC/PM belong to the AM/GS families.
* **Not a display device.** There is no screen. The Button variant adds an external power button and LED, not a display.
* **Not a mains device.** Two ER14505 cells; no USB socket in the operating product. It is designed for a multi-year battery life, quoted at **≥10 years at 10 minutes and 25 °C**.
* **Not available in every band.** The datasheet lists IN865, RU864, EU868, US915, AU915, KR920 and AS923-1…4; **CN470 is not listed**. Confirm the exact band for the destination.
* **Not a substitute for a calibrated reference in a pharma qualification.** It carries EN12830 and food-grade materials, which is excellent for food/cold-chain monitoring, but a GxP validation still requires a site-specific calibration/qualification plan.

### Models, order codes and box contents

| Variant                    | Difference                                                                                           | Retailer listing (18 Dec 2026)           |
| -------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| EM320-TH                   | Standard temperature/humidity sensor                                                                 | `MIL-EM320-TH-868M` €60.57 incl. VAT     |
| EM320-TH (Button)          | Adds external power button, external LED, button-triggered collect/report, D2D, 100 % retransmission | Confirm SKU with seller                  |
| EM320-TH + magnet/SS11 kit | Sensor with door/window magnet accessory                                                             | `MIL-EM320TH+SS11-868` €181.95 incl. VAT |
| Magnetic-mount listing     | Sensor package with magnetic mounting                                                                | `MIL-EM320-868` €60.57 incl. VAT         |

| Item            | Detail                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------- |
| Power           | 2 × 2700 mAh ER14505 Li-SOCl₂ (5400 mAh total)                                                      |
| Battery life    | ≥10 years at 10 min, 25 °C (datasheet); changes with SF, interval and temperature                   |
| Enclosure       | PC + ABS food grade; TPU on Button variants; 93.2 g; 85 × 58 × 18 mm; **IP67**                      |
| Mounting        | Wall screws, 3M adhesive, magnet or pole with optional 4-in-1 backplate                             |
| Local interface | Standard: LED + internal button as documented; Button variant: external power button + external LED |
| Configuration   | NFC (ToolBox) or downlinks; Button variant adds button functions                                    |
| Radio           | LoRaWAN 1.0.2/1.0.3, Class A, FPort 85, AppEUI `24E124C0002A0001`                                   |
| Certifications  | CE, FCC, Telec, EN12830; FDA food-grade material claim                                              |
| FUOTA           | Supported per product page/datasheet (confirm current firmware)                                     |

The workbook prices are very close: `MIL-EM320-TH-868M` and `MIL-EM320-868` are both **€60.57**, while the EM320TH + SS11 kit is **€181.95**. That last price is a kit price, not a sensor price; confirm what is in the box (magnet, cable, bracket) before comparing.

### Specifications

| Parameter             | EM320-TH figure                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| Temperature           | −30…60 °C; ±0.3 °C (−30–0 °C), ±0.2 °C (0–60 °C); resolution 0.1 °C                                  |
| Humidity              | 0–100 % RH; ±2 % at 25 °C; resolution 0.5 % default, switchable to 0.1 % (Button variants per guide) |
| Operating environment | −30…60 °C, RH ≤95 %, IP67; food-grade PC+ABS (+TPU on Button)                                        |
| Radio / Tx            | LoRaWAN 1.0.2/1.0.3, Class A, FPort 85; 16 dBm (868 band) / 20 dBm (915 band)                        |
| Battery               | 2 × 2700 mAh ER14505 Li-SOCl₂; ≥10 years at 10 min/25 °C                                             |
| Storage / history     | Local history records; range queries ≤300 records; size per guide/firmware                           |
| Alarms                | Temperature/humidity thresholds, shift alarm (Button), alarm reporting times, dismiss report         |
| D2D                   | Supported (notably Button variant; key/data commands `ff 35`, `f9 63`)                               |
| Button                | Button variant: collect & report, lock options (`f9 69`), button report type in payload              |
| Certifications        | CE, FCC, Telec, EN12830; FDA food-grade claim                                                        |

**Accuracy nuance.** ±0.2 °C applies from 0–60 °C; below 0 °C the tolerance is ±0.3 °C. Humidity ±2 % is specified at 25 °C; the datasheet does not give a full temperature coefficient, so a cold-room humidity verification should be done at the operating temperature, not assumed from the 25 °C figure. The Button variant's 0.1 % RH resolution is a resolution setting, not a claim of 0.1 % accuracy.

![Milesight EM320-TH magnetic mounting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em320-th/magnetic-mounting-with-4-in-1-bracket.png)

_The EM320-TH can be wall, strap, magnetic or pole mounted with the optional 4-in-1 bracket. Image: Milesight product page._

### Retailer listings and procurement (18 December 2026)

The **Milesight retailer comparison workbook** captured on 18 December 2026 records **`MIL-EM320-TH-868M` at €60.57**, **`MIL-EM320-868` at €60.57** and **`MIL-EM320TH+SS11-868` at €181.95**, all IoT-Shop prices including 19 % VAT. The first two are the standard sensor packages; the third is a kit with the SS11 magnet accessory. The workbook does not list a separate EM320-TH Button SKU, so request a quotation and confirm the exact model, band and button/LED fitment.

Three checks before ordering: confirm the band (the workbook SKUs are 868, and CN470 is not a listed band), confirm whether the unit is the Button variant, and confirm the box contents for the `MIL-EM320-868` "magnetic" listing — a magnetic mount is not the same accessory as the SS11 door magnet.

### Hardware, mounting and cold-chain practice

* **Enclosure.** Sealed food-grade PC+ABS, IP67. The sensor path is protected but must not be immersed or jet-washed; clean with a damp cloth and approved sanitizer, not a pressure washer.
* **Button variant.** External power button and external LED on the housing. A quick press collects and reports; the button can be locked (`f9 69`) to prevent tampering. The LED gives local feedback without a screen.
* **Standard variant.** LED and internal controls as documented; no external user button.
* **Mounting.** Wall, 3M pad, magnet or pole with the 4-in-1 backplate. In a cold room, mount away from the evaporator airflow, door and floor; in a kitchen, away from ovens, steam and direct spray. For a door/window magnet kit, mount the magnet on the moving leaf and the sensor on the frame per the SS11 instructions.
* **Thermal lag and condensation.** Moving a unit from a warm room to a freezer causes condensation and a slow equilibration; allow stabilisation before acceptance. A food-grade enclosure is not a substitute for a calibrated reference during a site qualification.
* **Battery.** Two ER14505 cells. Replace both at once with the specified chemistry; the battery percentage assumes Li-SOCl₂.

### Configuration decisions

1. **Reporting interval.** `ff 8e` (3 bytes: byte1 01, UINT16 minutes, 1–1440, default 10; `ff 8e 01 3c 00` = 60 min) sets the report interval. The 10-minute default underpins the ≥10-year battery claim; a 1-minute interval will not.
2. **Collection interval.** `f9 39` (2 bytes, minutes; `f9 39 3c 00` = 60 min) sets the collection interval. Collection and reporting can differ: the sensor can sample frequently and transmit less often, or vice versa depending on firmware.
3. **Humidity resolution.** `f9 d9` selects 00 = 0.5 % / 01 = 0.1 % (Button variant per guide). Higher resolution costs airtime; 0.5 % is sufficient for most cold-chain records.
4. **Button behaviour and lock.** `f9 69` sets button lock 00/01/02(10)/11 (Button variant), and `05 6b` in the payload reports trigger type (01 = button collect & report). Decide whether a button press is allowed to change the report cadence.
5. **Thresholds and shift alarm.** `f9 0b` (7 bytes) sets a temperature/humidity threshold; `f9 0c` (4 bytes) sets a **shift** threshold (Button variant). The guide example `f9 0b 01 02 72 01 00 00 01` encodes temperature above 37 °C. A shift alarm is useful for a cold room where a 2 °C jump matters more than an absolute limit.
6. **Alarm reporting.** `ff f2` (2 bytes) sets alarm reporting times and `ff f5` dismisses a report; configure the escalation policy, not just the threshold.
7. **D2D.** `ff 35` (8-byte key) and `f9 63` (4-byte data config, example `f9 63 01 01 02 00`) for D2D. Confirm the peer controller and key; D2D is local, not a replacement for the network server.
8. **Storage and retransmission.** `ff 68` storage, `ff 69` retransmission, `ff 6a` 3-byte interval (byte1 00, 30–1200 s, default 600). Button variants are documented with 100 % retransmission; confirm in the current guide and budget the battery.
9. **History reporting interval.** `f9 6f` enquires a configuration (including 0f history report interval); `ff 27 01` clears history; `ff 28 ff` enquires the periodic report. Use the enquiry before assuming a setting took effect.
10. **Calibration.** `ff ea` (3 bytes; `ff ea 80 64 00` = +10 °C example) applies a temperature/humidity offset. Do not use an offset to hide a siting error; validate at the operating temperature.

### Payload format and worked decodes

| Channel / type    | Meaning                   | Length     | Decode                                                                              |
| ----------------- | ------------------------- | ---------- | ----------------------------------------------------------------------------------- |
| `01 75`           | Battery                   | 1 B        | %                                                                                   |
| `03 67`           | Temperature               | 2 B signed | INT16 / 10 °C; error `0x8001`, lower over-range `0x8002`, upper over-range `0x8003` |
| `04 9a`           | Humidity (16-bit form)    | 2 B        | UINT16 / 10 %; error `0xFFFF`                                                       |
| `04 68`           | Humidity (8-bit form)     | 1 B        | UINT8 / 2 %; error `0xFF`                                                           |
| `05 6b`           | Trigger type              | 1 B        | 01 = button collect & report; other values per guide                                |
| `20 ce`           | History record            | **9 B**    | timestamp 4 B + temperature INT16/10 + humidity INT16/10 + report type 1 B          |
| `ff ff` / `ff fe` | TSL version / reset event | —          | basic info                                                                          |
| `ff 7c` etc.      | Basic information         | —          | model/firmware fields per guide                                                     |

**Periodic example.** `01 75 64 03 67 34 01 04 68 4e 05 6b 01` decodes as battery **100 %**, temperature `0x0134` = 308 → **30.8 °C**, humidity `0x4e` = 78 / 2 = **39 % RH** (8-bit humidity form), trigger **button collect & report**. Note the humidity form: this frame uses `04 68` (one byte /2), while other firmware/examples use `04 9a` (two bytes /10). A decoder that assumes only one form will misread the frame or lose alignment.

**History example.** `20 ce fd 60 5b 69 16 01 1a 02 01` → timestamp `0x695b60fd` = 1767596285 s, temperature `0x0116` = 278 → **27.8 °C**, humidity `0x021a` = 538 → **53.8 % RH**, report type `01` = periodic. Report types 01 periodic, 02 manual, 03–0e temperature alarms/over-range, 0f–18 humidity alarms. The history record is **9 bytes**; do not confuse it with the EM300-TH's 8-byte record.

**Over-range and error handling.** A temperature of `0x8001` is an error, `0x8002` is lower over-range and `0x8003` is upper over-range — not −3276.7 °C. Humidity `0xFFFF` (16-bit) or `0xFF` (8-bit) is an error. Publish null with a reason; do not plot those sentinels as measurements.

### Downlink command reference

The EM320-TH guide has an unusually rich command set, including many `f9` commands. The key ones:

| Function                 | Command                                    | Example                                                                                                                                                                                                                                                  | Notes                                   |
| ------------------------ | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Reporting interval       | `ff 8e` (3 B: 01 + UINT16 min)             | `ff 8e 01 3c 00` = 60 min                                                                                                                                                                                                                                | 1–1440 min, default 10                  |
| Collection interval      | `f9 39` (2 B min)                          | `f9 39 3c 00` = 60 min                                                                                                                                                                                                                                   | Collection cadence                      |
| Humidity resolution      | `f9 d9`                                    | `00` = 0.5 %, `01` = 0.1 %                                                                                                                                                                                                                               | Button variant                          |
| Button lock              | `f9 69`                                    | 00/01/02(10)/11                                                                                                                                                                                                                                          | Button variant                          |
| Configuration enquiry    | `f9 6f` + index                            | 01 report interval, 02 collection, 03 threshold, 04 shift, 05 alarm times, 06 dismiss, 07 humidity res, 08 temp cal, 09 hum cal, 10 button lock, 0a D2D key, 0b D2D data, 0c storage, 0d retransmission, 0e retrans interval, 0f history report interval | Reply mirrors config                    |
| Reboot                   | `ff 10 ff`                                 | —                                                                                                                                                                                                                                                        | Settings retained                       |
| Clear history            | `ff 27 01`                                 | —                                                                                                                                                                                                                                                        | Confirm before use                      |
| Enquire periodic report  | `ff 28 ff`                                 | —                                                                                                                                                                                                                                                        | Read current report config              |
| Storage / retransmission | `ff 68` / `ff 69`                          | per guide                                                                                                                                                                                                                                                |                                         |
| Retransmission interval  | `ff 6a` (3 B)                              | byte1 00, 30–1200 s, default 600                                                                                                                                                                                                                         |                                         |
| D2D key                  | `ff 35` (8 B)                              | per guide                                                                                                                                                                                                                                                |                                         |
| D2D data                 | `f9 63` (4 B)                              | `f9 63 01 01 02 00`                                                                                                                                                                                                                                      |                                         |
| Calibration              | `ff ea` (3 B)                              | `ff ea 80 64 00` = +10 °C                                                                                                                                                                                                                                | Offset, not a sensor fix                |
| Threshold                | `f9 0b` (7 B)                              | `f9 0b 01 02 72 01 00 00 01` = temp above 37 °C                                                                                                                                                                                                          | Byte1 01 temp / 03 hum, etc.            |
| Shift threshold          | `f9 0c` (4 B)                              | per guide                                                                                                                                                                                                                                                | Button variant                          |
| Alarm reporting times    | `ff f2` (2 B)                              | per guide                                                                                                                                                                                                                                                |                                         |
| Dismiss report           | `ff f5`                                    | per guide                                                                                                                                                                                                                                                |                                         |
| History enquiry          | `fd 6b` (4 B) / `fd 6c` (8 B) / `fd 6d ff` | —                                                                                                                                                                                                                                                        | Reply `fc 6b/6c` 00/01/02; ≤300 records |
| Retrievability interval  | `ff 6a` (3 B)                              | byte1 01, 30–1200 min, default 60                                                                                                                                                                                                                        | Confirm usage                           |

The `f9 6f` enquiry is your friend: it returns the current setting for each index, so a configuration audit does not require NFC access. Send one command per uplink window, log the reply, and if a command is rejected check the **model variant** (standard vs Button) and the firmware version — several `f9` commands are Button-only.

### History, storage and retransmission

The EM320-TH stores history records in its local ring buffer; records use `20 ce` with the **9-byte** layout (timestamp, temperature, humidity, report type). The standard history enquiry applies: `fd 6b` time-point, `fd 6c` time range (8 bytes), `fd 6d ff` all; reply `fc 6b`/`fc 6c` with `00` success, `01` invalid, `02` no data; at most **300 records per range**.

The **Button variant** supports manual records (`05 6b 01`, history report type 02 manual) in addition to periodic and alarm records. That is useful for a cold-chain handover: a driver presses the button at pickup and delivery, and the history contains a manual timestamp even if the network is temporarily unavailable. Test the button record path before relying on it for compliance.

Retransmission after outages is configurable; the Button variant is documented with 100 % retransmission. As always, the battery cost of replaying a long outage at SF10 is real. Set the storage/retransmission policy with the site's outage tolerance and the battery budget in mind.

### Battery, installation and acceptance

The two ER14505 cells give the datasheet's **≥10 years at 10 minutes and 25 °C**. At SF10 or in a cold room the real interval is shorter; at a 1-minute report interval it is much shorter. The 5400 mAh figure is 2 × 2700, not a single larger cell. Replace both cells together; do not mix chemistries.

**Placement.** Cold room: away from the evaporator, door and floor, at mid-height. Kitchen: away from ovens, steam, direct spray and sanitizer pooling. Building HVAC: representative room air, away from supply diffusers and direct sun. Door/window monitoring: sensor on the frame, magnet on the leaf, aligned within the SS11 gap tolerance.

**Acceptance checklist.**

* [ ] Variant (standard vs Button), band, firmware and hardware recorded; label photographed.
* [ ] OTAA join on FPort 85; periodic frame decoded; `04 68` vs `04 9a` humidity form confirmed.
* [ ] Temperature/humidity compared with a reference after equilibration; offset decision recorded.
* [ ] Reporting/collection intervals, button lock, humidity resolution (Button) and thresholds configured.
* [ ] Trigger-type channel and LED/button behaviour tested on the Button variant.
* [ ] D2D tested if used; key/config documented.
* [ ] History query returns 9-byte records; manual record tested on Button variant.
* [ ] Mounting position photographed; IP67 seal intact; vent clear; magnet alignment verified if used.
* [ ] Battery level and install date recorded; battery forecast documented.

### Troubleshooting

| Symptom                           | Likely cause                                                     | Action                                                           |
| --------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| No join                           | Wrong band, cell issue, out of range                             | Confirm band, check both cells/polarity, bring near gateway      |
| MIC failure                       | Wrong AppKey                                                     | Try DevEUI+DevEUI and legacy key; check DevEUI                   |
| Payload misaligned after humidity | Decoder assumes `04 68` vs `04 9a` incorrectly                   | Inspect type byte; support both forms; test both examples        |
| Temperature reads 3276.7          | Decoder treats `0x8001` as a value                               | Handle error/over-range sentinels as null                        |
| Button press does nothing         | Button locked (`f9 69`) or command unsupported on standard model | Unlock; confirm Button variant/firmware                          |
| D2D not working                   | Peer/key/data config wrong or out of range                       | Check `f9 63`, `ff 35`, peer settings                            |
| Downlink ignored                  | Class A timing, wrong command for variant/firmware               | Wait for uplink; check Button-only commands; verify length       |
| History query returns `02`        | No records/range/time zone wrong                                 | Check time setting, widen range, use `fd 6c` correctly           |
| Battery drains fast               | Short interval, SF10+, 100 % retransmission, cold                | Extend interval, enable ADR, review retransmission               |
| Humidity resolution unchanged     | `f9 d9` unsupported on standard model                            | Confirm variant/firmware; 0.1 % is Button-specific               |
| Magnet kit not alarming           | Gap/alignment or accessory config                                | Recheck SS11 mounting; confirm magnet channel/threshold in guide |

### Frequently asked questions

**Is the EM320-TH waterproof?** It is **IP67** — protected against dust and temporary immersion — but not for pressure washing or continuous immersion. Clean with a damp cloth and approved sanitizer.

**Does it work in a freezer?** Down to −30 °C; below that it is out of specification. Accuracy below 0 °C is ±0.3 °C.

**What is the difference between EM320-TH and EM320-TH (Button)?** The Button variant adds an external power button, external LED, button-triggered collect/report, 0.1 % RH resolution option and documented 100 % retransmission/D2D features.

**How long does the battery last?** ≥10 years at 10 minutes and 25 °C. Shorter intervals, SF10+, cold temperatures and retransmission reduce it.

**Is it food-safe?** The enclosure is food-grade PC+ABS (TPU on Button) and the product carries an FDA food-grade claim. That is a material claim, not a calibration certificate; a GxP site still needs its own qualification.

**Does it work with CN470?** No — the datasheet lists IN865, RU864, EU868, US915, AU915, KR920 and AS923-1…4, not CN470.

**What are the humidity channel forms?** Two forms appear: `04 9a` (UINT16/10) and `04 68` (UINT8/2). Support both and use the type byte, not the length assumption.

**How many history records?** Confirm the current firmware's storage size; queries return at most 300 records per range. The record is 9 bytes.

**Can I calibrate it?** Yes, with `ff ea` (3 bytes; e.g. `ff ea 80 64 00` = +10 °C). Use a reference at operating temperature; do not hide siting errors.

**What is the default AppKey and port?** AppEUI `24E124C0002A0001`, FPort 85; AppKey DevEUI+DevEUI since Q4 2025, legacy before.

### Downloads and official references

| Document                  | What it is                                    | Link                                                                               |
| ------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------- |
| EM320-TH datasheet        | Ranges, accuracy, bands, certifications       | `https://resource.milesight.com/milesight/iot/document/em320-th-datasheet-en.pdf`  |
| EM320-TH user guide       | ToolBox, LoRaWAN, payload and downlink tables | `https://resource.milesight.com/milesight/iot/document/em320-th-user-guide-en.pdf` |
| Product page              | Features, images, accessories                 | `https://www.milesight.com/iot/product/lorawan-sensor/em320-th`                    |
| Sensor decoders           | Reference decoders                            | `https://github.com/Milesight-IoT/SensorDecoders`                                  |
| Milesight download centre | Firmware/revisions                            | `https://www.milesight.com/iot/resources/download-center/`                         |
| Milesight support portal  | Knowledge base/tickets                        | `https://support.milesight-iot.com`                                                |

### References, conflicts and gaps

This page is written from the **Milesight EM320-TH datasheet** and **EM320-TH user guide** (reviewed 27 December 2026), the EM320-TH product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **"5400 mAh" is 2 × 2700 mAh.** Do not quote it as a single cell or assume an 8000 mAh option.
2. **No CN470 in the datasheet band list.** Confirm the band for the destination; the workbook SKUs are 868.
3. **No separate Button SKU in the workbook.** The standard and Button variants differ in button, LED, humidity resolution and D2D/retransmission features; confirm what is supplied.
4. **`MIL-EM320-868` is a magnetic-mount listing, not the SS11 kit.** The SS11 kit is `MIL-EM320TH+SS11-868` at €181.95; confirm box contents.
5. **Two humidity channel encodings (`04 68` and `04 9a`).** Both appear in the guide; a decoder must branch on the type byte.
6. **History record is 9 bytes and includes a report type.** Manual button records (type 02) differ from periodic (01) and alarms; do not decode a periodic-only template.
7. **0.1 % RH is a Button-variant option, not accuracy.** ±2 % RH is the accuracy claim at 25 °C.
8. **Retransmission/battery:** 100 % retransmission is documented for Button variants; a long outage replay at SF10 is a real battery cost.

### Commissioning the EM320-TH without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every EM320-TH revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Record whether the unit is the standard EM320-TH or the Button variant; button lock, humidity resolution and some `f9` commands are variant-specific. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. Workbook prices are IoT-Shop incl. 19 % VAT on 18 December 2026: sensor €60.57, magnetic listing €60.57, SS11 kit €181.95; the Button SKU is not listed.

### LoRaWAN network-server settings that matter

The EM320-TH is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [TS101 insertion probe](milesight-ts101-insertion-temperature-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [TS301 / TS302](milesight-ts301-ts302-temperature-sensor.md) · [AM104 / AM107](milesight-am104-am107-indoor-ambience-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
