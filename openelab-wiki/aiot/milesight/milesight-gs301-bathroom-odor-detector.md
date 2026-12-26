---
description: >-
  Milesight GS301 LoRaWAN bathroom odour detector guide: NH3 0-10 ppm and H2S
  0-5 ppm electrochemical sensing, temperature and humidity, 4 x 4000 mAh
  ER18505 battery, 3-year life, D2D, LED/buzzer, paylo
keywords:
  - Milesight GS301
  - GS301 odour detector
  - GS301 payload
  - GS301 user guide
  - GS301 datasheet
  - GS301 NH3 sensor
  - GS301 H2S sensor
  - GS301 battery life
  - GS301 downlink commands
  - GS301 calibration
  - bathroom odor sensor
  - LoRaWAN gas sensor
  - Milesight air quality sensor
  - FPort 85 payload decoder
  - GS301 D2D
  - GS301 sensor life
---

# Milesight GS301 LoRaWAN Bathroom Odour Detector: NH3, H2S, Payload, Calibration and Battery

{% hint style="info" %}
**The Milesight GS301 is a LoRaWAN bathroom odour detector measuring NH₃ (0–10 ppm, ±5 % FS), H₂S (0–5 ppm, ±5 % FS), temperature and humidity from a 4 × 4000 mAh ER18505 pack, with LED, buzzer, NFC, D2D and Class A FPort 85 operation. Battery life is about 3 years at 10 minutes/25 °C and the electrochemical cells are >3-year consumables. Two firmware-dependent H₂S forms exist (`05 7d` /100 and `06 7d` /1000), and the unit is IP30 indoor equipment, not a safety gas monitor.**
{% endhint %}

### What the GS301 is — and what it is not

The Milesight **GS301** is a LoRaWAN **bathroom odour detector** — a 4-in-1 gas sensor for washrooms, changing rooms and public toilets. It measures **ammonia (NH₃, 0–10 ppm)**, **hydrogen sulfide (H₂S, 0–5 ppm)**, **temperature** and **relative humidity**, and reports an odour/alarm state to a building management system. It has a traffic-light LED, a buzzer, one external reset/reboot button, NFC configuration, D2D control and a **4 × 4000 mAh ER18505** battery pack. It is **Class A** on FPort 85.

![Milesight GS301 bathroom odour detector](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/gs301/bathroom-odor-detector-front-small.png)

_The GS301 wall/ceiling unit: NH₃ and H₂S electrochemical cells, temperature/humidity, LED and buzzer, in an IP30 indoor enclosure. Image: Milesight product page._

![GS301 four sensing channels](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/gs301/bathroom-odor-detector-4-sensor-in-1.png)

_The GS301 combines NH₃, H₂S, temperature and humidity channels; the gas cells dominate both the purchase price and the service plan. Image: Milesight product page._

**What it is not.**

* **Not a safety gas detector for life safety.** The GS301 is an odour/ventilation sensor with electrochemical cells (NH₃ ±5 % FS, H₂S ±5 % FS), not a certified personal or area safety monitor for toxic-gas exposure. For worker safety in a confined space or sewer, use certified safety instruments and follow the site's permit-to-work rules.
* **Not an outdoor or wet-area device.** IP30, −40…55 °C operating; it belongs inside a washroom, not in a rain-exposed or hose-down area. Do not direct water jets at the vents.
* **Not a CO₂ or air-quality monitor.** It has no CO₂, TVOC or PM channel. Use the AM/GS601 families for those.
* **Not a silent detector.** It has a buzzer and LED; both are configurable (`ff 2f`, `ff 3e`) and the buzz can be silenced or limited.
* **Not a mains device.** Four ER18505 cells (16,000 mAh total) give about **3 years** at 10 minutes and 25 °C, but the electrochemical gas cells themselves have a **>3-year life** and are consumables. The battery and the sensor cell are two different service intervals.
* **Not a duct sensor.** It samples the air at the unit. For a duct or roof extract, use a duct-mounted gas sensor/aspirator arrangement.
* **Not a "H₂S only" or "NH₃ only" model.** It reports both gas channels; the H₂S channel has two payload forms depending on firmware (`05 7d` on fw 1.1, `06 7d` /1000 on the current guide). Decode by the channel/type pair, not by length alone.

### Order codes, box contents and accessories

| Item            | Detail                                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Retailer SKU    | `MIL-GS301-868M`, **€503.25** incl. 19 % VAT (IoT-Shop, 18 Dec 2026)                                                   |
| Box contents    | GS301 detector, 4 × ER18505 Li-SOCl₂ cells, mounting screws/bracket, quick start guide                                 |
| Local interface | LED, buzzer, one external reset/reboot button; NFC configuration                                                       |
| Accessory       | SCT01 NFC tool (€68.90 IoT-Shop) or Phone ToolBox; replacement ER18505 cells; filter/venting accessories if listed     |
| Sensor life     | NH₃/H₂S electrochemical cells **>3 years** (replace as consumables); confirm availability of replacement cells/service |
| Storage/life    | Battery \~3 years at 10 min/25 °C; sensor life >3 years; both are affected by temperature and gas exposure             |

At **€503.25**, the GS301 is one of the more expensive indoor sensors in the workbook. That price reflects the two electrochemical gas cells and the IP30/vented enclosure. It is not a commodity temperature sensor; if the application only needs temperature/humidity, the EM/AM families are far cheaper. Buy it when odour/ventilation control genuinely needs NH₃ and H₂S.

### Specifications

| Parameter             | GS301 figure                                                                            |
| --------------------- | --------------------------------------------------------------------------------------- |
| NH₃                   | Solid-polymer electrochemical, 0–10 ppm, ±5 % FS, resolution 0.01 ppm, drift <1 %/month |
| H₂S                   | Solid-polymer electrochemical, 0–5 ppm, ±5 % FS, resolution 0.001 ppm                   |
| Temperature           | −40…85 °C sensor range; ±0.2 °C, 0.1 °C resolution                                      |
| Humidity              | 0–100 % RH; ±2 %, 0.5 % resolution                                                      |
| Local alert           | LED + buzzer; one external reset/reboot button                                          |
| Configuration         | NFC (ToolBox) and downlinks; D2D                                                        |
| Radio                 | LoRaWAN 1.0.2/1.0.3, Class A, FPort 85, AppEUI `24E124C0002A0001`                       |
| Power                 | 4 × 4000 mAh ER18505 Li-SOCl₂                                                           |
| Battery life          | \~3 years at 10 min, 25 °C (datasheet)                                                  |
| Operating environment | −40…55 °C; 0–100 % RH; **IP30**; indoor                                                 |
| Mass / dimensions     | 221.4 g; confirm enclosure drawing in datasheet                                         |
| Bands                 | Includes CN470; confirm exact order code/band                                           |
| Transmit power        | 16 / 19 / 22 dBm depending on band                                                      |
| Certifications        | Confirm current datasheet (CE/FCC etc.)                                                 |

**Two accuracy statements to read together.** NH₃ accuracy is ±5 % of full scale (0–10 ppm), so ±0.5 ppm in absolute terms; resolution is 0.01 ppm but that is not accuracy. H₂S ±5 % of full scale (0–5 ppm) is ±0.25 ppm, with 0.001 ppm resolution. A 0.05 ppm change is visible in the payload but is well inside the accuracy band; do not raise an alarm on resolution-sized differences. Drift is quoted at <1 %/month for NH₃ — an annual drift of up to \~12 % of reading is possible, so a periodic calibration/zero check matters in a critical odour-control scheme.

### Retailer listing and procurement (18 December 2026)

The **Milesight retailer comparison workbook** captured on 18 December 2026 lists **`MIL-GS301-868M` at €503.25** on IoT-Shop including 19 % VAT. There is no other GS301 retailer row in the batch. Confirm three things before ordering: the band suffix (868 in the SKU), whether the price includes the four ER18505 cells and mounting hardware, and the replacement policy for the electrochemical cells — a >3-year cell life means a GS301 installed in 2026 needs a planned cell/service decision before 2029. Ask whether the cells are field-replaceable and what the replacement part number is; do not assume the sensor is disposable at the end of cell life.

### Hardware, mounting and maintenance

* **Enclosure and vents.** The GS301 has a vented sampling path for the NH₃/H₂S cells. Mount it where air moves through the washroom — not inside a closed cabinet, behind a door on a dead wall, or directly above a urinal where splash/cleaner spray can enter the vents. Follow Milesight's recommended mounting height/position for the room type.
* **LED and buzzer.** Front indicators for local status/alarm. `ff 2f 00/01` controls the LED; `ff 3e` controls the buzzer; `ff 3d 00` stops an active buzz.
* **Reset/reboot button.** One external button. A short/long press reboots/resets as documented; do not use it as a routine alarm-silence button.
* **NFC.** ToolBox configuration on the marked zone. The unit is high on a wall in many installations, so a phone with good NFC and a stable grip is needed; alternatively configure before mounting.
* **Battery pack.** Four ER18505 cells on the rear. Replace all four together. Note that opening the enclosure in a washroom should be done with dry hands and with the unit powered down; check the gasket/seal on reassembly.
* **Electrochemical cells.** These are consumables with >3-year life. Record the installation date and exposure environment. High humidity, high gas concentration and temperature shorten life. The `ff 7d ff` enquiry returns cell-lifetime status: `00` normal, `01` close to end, `02` end. Use it in the maintenance plan.

### Configuration decisions

1. **Reporting interval.** `ff 03` sets the reporting interval (2 bytes, seconds; `ff 03 b0 04` = 1200 s). The 3-year battery figure assumes 10 minutes and 25 °C. In a busy washroom a shorter interval gives faster ventilation response; in a low-traffic room a longer interval is adequate.
2. **Alarm thresholds.** `ff 06` is a 9-byte threshold command with a control byte. The control byte encodes the condition (disable / below / over / within / below-or-above) in bits 0–2 and the target in bits 3–7: `00001` NH₃, `00011` NH₃ abnormal D2D, `00101` NH₃ normal D2D, `00111` H₂S, `01000` H₂S abnormal, `01001` H₂S normal. The guide example `ff 06 0a 00 00 c8 00 00 00 00 00` configures NH₃ over 2 ppm. Set thresholds from the odour/ventilation strategy, not from the example; record them.
3. **Exceed reporting interval.** `ff 66` (2 bytes) sets how often an exceedance is reported. Use it to avoid saturating the network during a prolonged event.
4. **LED and buzzer.** `ff 2f` and `ff 3e`; consider whether a public washroom needs an audible buzzer at all, or only a BMS alarm. A buzzer can be silenced by `ff 3d 00`.
5. **Calibration.** `ff 8d` (4 bytes) calibrates the gas channels: byte1 `00` NH₃ / `01` H₂S, byte2 `00` factory / `01` set, bytes3–4 the value; the device replies `07 ea ...`. Calibration is a gas-cell service activity, not a routine button press. Use a certified reference gas and record the result.
6. **Sensor lifetime enquiry.** `ff 7d ff` returns `ff 7d 00` normal / `01` near end / `02` end. Add it to the maintenance schedule.
7. **D2D.** The guide includes D2D abnormal/normal targets in the threshold control byte (NH₃/H₂S). D2D can trigger a local ventilation controller; confirm the peer and the key, and remember D2D does not replace the BMS alarm.
8. **Device replies.** When a command takes effect, the device replies with `fe` + type + command. Log the reply; a command with the wrong length or an invalid parameter is ignored/rejected.

### Payload and worked decodes

The GS301 payload uses the Milesight channel/type/value structure. The gas channels are the reason to buy this sensor, so decode them carefully.

| Channel / type    | Meaning                       | Length     | Decode                                                                                                     |
| ----------------- | ----------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| `01 75`           | Battery                       | 1 B        | %                                                                                                          |
| `02 67`           | Temperature                   | 2 B signed | INT16 / 10 °C                                                                                              |
| `03 68`           | Humidity                      | 1 B        | /2 % RH                                                                                                    |
| `04 7d`           | NH₃                           | 2 B        | UINT16 / 100 ppm                                                                                           |
| `05 7d`           | H₂S (firmware 1.1)            | 2 B        | UINT16 / 100 ppm; confirm firmware                                                                         |
| `06 7d`           | H₂S (current guide)           | 2 B        | UINT16 / 1000 ppm                                                                                          |
| `07 ea`           | Calibration result            | 5 B        | result/status; see calibration command                                                                     |
| `ff 7c`           | Sensor ID                     | 8 B        | hex-to-ASCII; not sent on US915/AU915/AS923 at SF10+; example `7462460000000000-6034250000000000-01010207` |
| `ff ff` / `ff fe` | Collection error / polarizing | —          | `ffff`/`ff` = collection error, `fffe` = polarizing                                                        |
| `20 ce`           | History record                | per guide  | timestamp + values; confirm layout                                                                         |

**Periodic example.** `01 75 64 02 67 00 01 03 68 56 04 7d 02 00 06 7d 18 00` → battery **100 %**, temperature `0x0100` = 256 → **25.6 °C**, humidity `0x56` = 86 / 2 = **43 % RH**, NH₃ `0x0002` = 2 / 100 = **0.02 ppm**, H₂S `0x0018` = 24 / 1000 = **0.024 ppm** (using the `06 7d` form). If the installed firmware uses `05 7d`, H₂S = 24 / 100 = 0.24 ppm — a factor-of-ten difference. Confirm the channel/type from the actual frame and the firmware version.

**Alarm example.** `04 7d c8 00` → `0x00c8` = 200 / 100 = **2.00 ppm NH₃**; `06 7d 3c 00` → 60 / 1000 = **0.060 ppm H₂S**. A low-battery example `01 75 01` = 1 %. Use the threshold and the alarm context to route these to the BMS; do not treat an alarm frame as a periodic trend sample without deduplication.

**Error states.** `ffff` / `ff` means collection error and `fffe` means the gas cell is polarizing (warming up after power-on). A new or reset GS301 may report `fffe` for a period before valid gas readings; do not treat that as a 65.5 ppm alarm. The sensor ID `ff 7c` is an ASCII hex field; note the guide's restriction that it is not sent on US915/AU915/AS923 at SF10+.

### Downlink command reference

| Function                  | Command                    | Example                                                                         | Notes                                            |
| ------------------------- | -------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------ |
| Reboot                    | `ff 10 ff`                 | —                                                                               | Settings retained                                |
| Reporting interval        | `ff 03` (2 B s)            | `ff 03 b0 04` = 20 min                                                          | 0x04b0 = 1200 s                                  |
| LED                       | `ff 2f`                    | `ff 2f 00` off, `01` on                                                         | Local indication                                 |
| Buzzer                    | `ff 3e`                    | 00/01                                                                           | Enable/disable                                   |
| Stop buzzer               | `ff 3d 00`                 | —                                                                               | Silence an active alarm                          |
| Exceed reporting interval | `ff 66` (2 B)              | per guide                                                                       | Repetition during exceedance                     |
| Sensor lifetime enquiry   | `ff 7d ff`                 | reply `ff 7d 00` normal / 01 near end / 02 end                                  | Maintenance                                      |
| Gas calibration           | `ff 8d` (4 B)              | byte1 00 NH₃ / 01 H₂S, byte2 00 factory / 01 set, bytes3–4 value; reply `07 ea` | Reference gas                                    |
| Threshold                 | `ff 06` (9 B)              | `ff 06 0a 00 00 c8 00 00 00 00 00` = NH₃ over 2 ppm                             | Control byte per guide                           |
| History enquiry           | `fd 6b`/`fd 6c`/`fd 6d ff` | —                                                                               | Reply `fc 6b/6c` 00/01/02; ≤300 records          |
| D2D settings              | per guide                  | —                                                                               | Abnormal/normal D2D targets in threshold control |

Send one command per uplink, log the `fe` reply, and confirm the installed firmware before relying on the `05 7d` vs `06 7d` H₂S form. If a calibration command is rejected, check byte order, length and the correct gas byte (00 vs 01).

### History, storage and maintenance

The GS301 stores history records internally (confirm the entry count for the installed firmware in the current guide). The standard Milesight history enquiry applies: `fd 6b` time-point, `fd 6c` range, `fd 6d ff` all; reply `fc 6b/6c` with `00` success, `01` invalid, `02` no data; at most **300 records per range**. For an odour complaint investigation, export the NH₃/H₂S history and correlate it with the ventilation schedule and cleaning times; a single alarm frame is not a trend.

**Two consumables, two schedules.** The battery pack (4 × ER18505) is quoted at \~3 years at 10 min/25 °C; the electrochemical cells are quoted at >3 years. Record both install dates. Use `ff 7d ff` to check cell end-of-life status and log the reply at each service visit. When a cell reaches `02`, plan replacement; when the battery reports low, replace all four cells. A unit with a good battery and an expired gas cell is still a failed odour sensor.

### Battery, deployment and acceptance

The battery is a 4-cell ER18505 pack (16,000 mAh total). The 3-year figure assumes 10 minutes and 25 °C; a washroom at 30 °C, a 1-minute interval, SF10–12 or frequent alarm reporting shortens it. The gas cells' life is >3 years and is affected by exposure; a heavily used washroom may consume cells faster than the datasheet's nominal condition.

**Placement.** Mount at the height/position Milesight recommends for the room geometry, with free air movement to the vents, away from direct water spray, urinals (splash/cleaner), extract grilles (unless measuring extract air deliberately) and doors. In a large washroom, one GS301 may not represent the whole room; use multiple units or a sampling strategy. The GS301 is IP30, so do not hose it down.

**Acceptance checklist.**

* [ ] Band, firmware, hardware version and cell install date recorded; label photographed.
* [ ] OTAA join on FPort 85; periodic frame decoded, including the H₂S form (`05 7d` or `06 7d`).
* [ ] NH₃ and H₂S zero/background readings recorded after polarisation (`fffe` gone).
* [ ] Thresholds, exceed reporting interval, LED and buzzer configured; alarm tested with a safe reference or calibration gas.
* [ ] `ff 7d ff` sensor-lifetime status recorded.
* [ ] `ff 10 ff` reboot and settings readback after commissioning.
* [ ] History query returns records; time zone and clock confirmed.
* [ ] Mounting position photographed; vents clear of spray/obstruction; gasket intact.
* [ ] Battery level and install date recorded; cell replacement date planned.

### Troubleshooting

| Symptom                    | Likely cause                                        | Action                                                           |
| -------------------------- | --------------------------------------------------- | ---------------------------------------------------------------- |
| Gas readings `fffe`        | Cell polarising after power-on                      | Wait for polarisation; do not alarm on `fffe`                    |
| Gas readings `ffff`        | Collection error or cell fault                      | Check connections/cell, reboot, replace cell if persistent       |
| H₂S ten times too high/low | Wrong H₂S channel form (`05 7d` vs `06 7d`)         | Confirm firmware and channel/type; use /100 or /1000 accordingly |
| No join                    | Wrong band, dead battery pack, out of range         | Confirm band, check 4 cells, bring near gateway                  |
| Buzzer unstoppable         | Command length/firmware or button                   | Send `ff 3d 00`; check `ff 3e`; reboot if needed                 |
| Alarm every few minutes    | Threshold too low, exceed interval too short, drift | Review `ff 06`, `ff 66`; calibrate/zero with reference           |
| Sensor lifetime `02`       | Gas cell expired                                    | Replace cell/service per guide; record date                      |
| Battery life short         | Short interval, high temp, SF10+, frequent alarms   | Extend interval, review SF and alarm repetition                  |
| Calibration rejected       | Wrong gas byte, length or reference value           | Re-check `ff 8d` format and byte order; confirm firmware         |
| History returns `02`       | No data/wrong time range/time zone                  | Check clock/time zone, widen range                               |
| Water ingress/condensation | IP30 unit sprayed or in wet area                    | Relocate/dry; check vents/seal; do not jet-wash                  |

### Frequently asked questions

**Is the GS301 a safety H₂S monitor?** No. It is an odour/ventilation sensor with ±5 % FS electrochemical cells. For worker safety use certified safety instruments and follow confined-space rules.

**What gases does it measure?** Ammonia (NH₃, 0–10 ppm) and hydrogen sulfide (H₂S, 0–5 ppm), plus temperature and humidity.

**How long do the batteries and gas cells last?** Battery \~3 years at 10 min/25 °C; electrochemical cells >3 years. Both are service items; check `ff 7d ff`.

**Why does H₂S have two channel types?** Firmware 1.1 uses `05 7d` (/100); the current guide uses `06 7d` (/1000). Decode by the type byte and confirm firmware.

**Is it IP65/IP67?** No, IP30 — indoor washroom use, not hose-down. Protect from direct spray.

**Can it control ventilation directly?** It can use D2D to a local controller and report to a BMS over LoRaWAN. D2D is local and not a substitute for the BMS alarm.

**How do I silence the buzzer?** `ff 3d 00` stops an active buzz; `ff 3e 00` disables the buzzer. Check the reply.

**What is the default AppKey and port?** AppEUI `24E124C0002A0001`, FPort 85; AppKey DevEUI+DevEUI since Q4 2025, legacy before.

**Does it support CN470?** Yes, CN470 is listed for GS301 (unlike EM320-TH/GS601); confirm the order code.

**How accurate are the gas readings?** ±5 % of full scale: ±0.5 ppm NH₃, ±0.25 ppm H₂S. Resolution (0.01/0.001 ppm) is finer than accuracy.

### Downloads and official references

| Document                  | What it is                                      | Link                                                                            |
| ------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------- |
| GS301 datasheet           | Gas ranges, accuracy, battery, certifications   | `https://resource.milesight.com/milesight/iot/document/gs301-datasheet-en.pdf`  |
| GS301 user guide          | ToolBox, LoRaWAN, payload/downlink, calibration | `https://resource.milesight.com/milesight/iot/document/gs301-user-guide-en.pdf` |
| Product page              | Features and images                             | `https://www.milesight.com/iot/product/lorawan-sensor/gs301`                    |
| Sensor decoders           | Reference decoders                              | `https://github.com/Milesight-IoT/SensorDecoders`                               |
| Milesight download centre | Firmware/revisions                              | `https://www.milesight.com/iot/resources/download-center/`                      |
| Milesight support portal  | Knowledge base/tickets                          | `https://support.milesight-iot.com`                                             |

### References, conflicts and gaps

This page is written from the **Milesight GS301 datasheet** and **GS301 user guide** (reviewed 27 December 2026), the GS301 product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **H₂S has two payload forms.** Firmware 1.1 `05 7d` (/100) vs current `06 7d` (/1000). Confirm firmware and decode by channel/type.
2. **Accuracy vs resolution.** ±5 % FS is ±0.5 ppm NH₃ / ±0.25 ppm H₂S; 0.01/0.001 ppm resolution is not accuracy.
3. **Drift is a service item.** NH₃ drift <1 %/month; a year of drift can be significant. Plan reference-gas calibration.
4. **Two consumable lifetimes.** Battery \~3 years (10 min/25 °C) and gas cells >3 years; record both dates and use `ff 7d ff`.
5. **IP30, not wet-rated.** Washroom use only; no hose-down.
6. **`ff 06` control byte is easy to misread.** Bits 0–2 condition, bits 3–7 target id; the example is NH₃ over 2 ppm. Verify with the current table.
7. **Sensor ID restriction.** `ff 7c` is not sent on US915/AU915/AS923 at SF10+; plan asset identification accordingly.
8. **Not a safety instrument.** Use certified safety monitors for toxic-gas exposure; GS301 is for odour/ventilation control.
9. **Retailer has a single row.** `MIL-GS301-868M` €503.25 incl. VAT; confirm CN470/band, cells and replacement-cell availability.

### Commissioning the GS301 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every GS301 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Record the firmware version to resolve the 05 7d vs 06 7d H2S scaling, and record both battery and gas-cell install dates. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook lists MIL-GS301-868M at €503.25 incl. VAT (IoT-Shop, 18 Dec 2026); GS301 supports CN470 per datasheet but confirm the ordered band.

### LoRaWAN network-server settings that matter

The GS301 is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [GS601 vape detector](milesight-gs601-vape-detector.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
