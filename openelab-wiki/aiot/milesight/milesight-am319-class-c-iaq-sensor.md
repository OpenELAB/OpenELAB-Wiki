---
description: >-
  Milesight AM319 Class C LoRaWAN IAQ sensor guide: photoacoustic CO2 400-2000
  ppm, TVOC, HCHO or O3 variant, 4.2-inch e-ink display, USB Type-C power with
  no batteries, 18,000-entry history, payload de
keywords:
  - Milesight AM319
  - AM319 Class C
  - AM319 CO2 sensor
  - AM319 HCHO
  - AM319 O3
  - AM319 payload
  - AM319 user guide
  - AM319 datasheet
  - AM319 USB power
  - AM319 e-ink display
  - AM319 downlink commands
  - Milesight IAQ sensor
  - photoacoustic CO2 sensor
  - FPort 85 payload decoder
  - AM319 history data
  - AM319 vs AM307
---

# Milesight AM319 Class C LoRaWAN IAQ Sensor: Setup, HCHO/O3, Payload and USB Power

{% hint style="info" %}
**The Milesight AM319 is the Class C, USB-powered indoor air-quality monitor in the AM300 chassis: photoacoustic CO₂ (400–2000 ppm), TVOC, temperature, humidity, light, PIR and a choice of HCHO or O₃ electrochemical sensing, with a 4.2-inch e-ink display, LED, buzzer and 18,000-entry history. It runs from USB Type-C 5 V/1 A only — there is no battery pack — and reports on FPort 85. No standalone AM319 user guide is published: the AM300-series guide supplies the command tables, but the Class C timing, 400–2000 ppm CO₂ range and 1-byte `ff 39` auto-calibration command are AM319-specific traps.**
{% endhint %}

### What the AM319 is — and what it is not

The Milesight **AM319** is the mains-powered, **Class C** indoor air-quality monitor in the AM300 chassis. It measures temperature and humidity, **photoacoustic CO₂ (400–2000 ppm)**, TVOC (IAQ level or concentration) and light/PIR, and is ordered with **either a formaldehyde (HCHO) electrochemical cell or an ozone (O₃) electrochemical cell**. It has a **4.2-inch black-and-white e-ink display**, traffic-light LED, buzzer, two buttons and **USB Type-C 5 V/1 A power — there is no battery option**. It reports over LoRaWAN on FPort 85.

![Milesight AM319 Class C IAQ sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am300/1-form/am319.png)

_AM319 shares the 4.2-inch e-ink AM300 enclosure but is a Class C, USB-powered instrument with a photoacoustic CO₂ cell and an HCHO or O₃ option. Image: Milesight product page._

**What the AM319 is not.**

* **Not a battery sensor.** The AM319 has no ER14505 pack; it needs **USB Type-C 5 V/1 A**. That makes it a mains/USB monitor for a fixed location with a power outlet or a certified USB supply, not a battery-only logger.
* **Not an NDIR CO₂ sensor.** The AM319 uses a **photoacoustic** CO₂ cell with a **400–2000 ppm** range and **±(50 ppm + 5 % of reading)** accuracy. That is a narrower range and a different accuracy class from the NDIR AM103/AM307 (400–5000 ppm). Do not compare the numbers across models without noting the cell type.
* **Not an AM300.** The AM300 series is predominantly Class A battery; the AM319 is **Class C**, USB-only, and has a different CO₂ technology and (optionally) HCHO or O₃. Many common opcodes are shared because both use the AM300-series user guide, but power, class, CO₂ and some command lengths differ.
* **Not both HCHO and O₃ at once.** The AM319 is ordered in an **HCHO version or an O₃ version**; the workbook has separate SKUs for each. One unit does not report both gases.
* **Not a replacement for the AM308 when PM2.5 is needed.** The AM319 has no particulate channel; PM2.5/PM10 require the AM308/AM308L.
* **Not a reference gas analyser.** HCHO accuracy is ±10 % and the cell life is about 6 years; O₃ is ±5 % of full scale with about 2 years of cell life. These are good IAQ/indoor-environment sensors, not certified ambient-air monitoring stations.
* **Not silent or headless.** It has a display, LED and buzzer; the LED/buzzer behaviour can be configured and the display content is selectable. The document for the AM319 hardware is the **AM300-series user guide** — a separate AM319 user guide is not published on the Milesight resource server (the URL returns 404).

### Order codes, box contents and accessories

| Variant    | Sensors                                             | Retailer SKU (18 Dec 2026) | IoT-Shop price incl. 19 % VAT |
| ---------- | --------------------------------------------------- | -------------------------- | ----------------------------- |
| AM319 HCHO | Temp, RH, photoacoustic CO₂, TVOC, light, PIR, HCHO | `MIL-AM319-868-HCHO`       | €396.15                       |
| AM319 O₃   | Temp, RH, photoacoustic CO₂, TVOC, light, PIR, O₃   | `MIL-AM319-868-O3`         | €374.73                       |

| Item          | Detail                                                                                                               |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| Power         | **USB Type-C 5 V/1 A only**; no battery pack                                                                         |
| Display       | 4.2-inch black-and-white e-ink                                                                                       |
| Local alert   | Traffic-light LED and buzzer; two buttons (power/reset)                                                              |
| Box contents  | Sensor, USB Type-C cable/power supply as packed (confirm), mounting hardware, quick start guide                      |
| Accessory     | USB Type-C 5 V/1 A supply; SCT01 NFC tool (€68.90 IoT-Shop) or ToolBox app for NFC configuration                     |
| Documentation | AM319 datasheet; **AM300-series user guide** for configuration, payload and downlinks (no standalone AM319 UG found) |
| Radio         | LoRaWAN 1.0.2/1.0.3, **Class C**, FPort 85, AppEUI `24E124C0002A0001`                                                |

The HCHO version is €21.42 more than the O₃ version in the 18 December 2026 IoT-Shop snapshot. Confirm the band suffix (`-868` in the workbook) and whether the unit ships with a USB cable and a 5 V/1 A supply. If the site has only PoE, plan a PoE-to-USB-C splitter; the AM319 itself does not take PoE.

### Specifications

| Parameter              | AM319 figure                                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| CO₂                    | Photoacoustic, 400–2000 ppm, ±(50 ppm + 5 % of reading), resolution 1 ppm                                                |
| TVOC                   | IAQ level 1.00–5.00 ±1 or concentration 0–2000 μg/m³ (mode selectable with `ff eb`)                                      |
| HCHO (HCHO version)    | Electrochemical, 0–1.25 mg/m³, ±10 %, cell life about 6 years; 1 ppm HCHO = 1.25 mg/m³ at 760 mmHg / 20 °C per the guide |
| O₃ (O₃ version)        | Electrochemical, 0–10 ppm, ±5 % of full scale, cell life about 2 years                                                   |
| Temperature / humidity | Same AM300-series temperature and humidity class; confirm exact accuracy in the AM319 datasheet                          |
| Light                  | Light-level band channel `06 cb` (0–5)                                                                                   |
| PIR                    | Occupancy `05 00` (01 occupied / 00 vacant)                                                                              |
| Pressure               | Not a headline AM319 channel; confirm whether pressure is present in the installed firmware/table                        |
| Display                | 4.2-inch e-ink, selectable content/modes                                                                                 |
| Power                  | USB Type-C 5 V/1 A; no batteries                                                                                         |
| Operating environment  | Indoor; confirm temperature/humidity limits in the AM319 datasheet                                                       |
| Enclosure              | ABS UL94 HB; 148 g; 100.8 × 114 × 22 mm class housing                                                                    |
| Storage                | Up to **18,000 history entries** per the AM300-series guide                                                              |
| Radio / class          | LoRaWAN 1.0.2/1.0.3, **Class C**, FPort 85, AppEUI `24E124C0002A0001`                                                    |
| Certifications         | CE, CE (RED), FCC, ISED, WELL                                                                                            |
| Default AppKey         | DevEUI + DevEUI for units made since Q4 2025; legacy global key for older stock                                          |

**The photoacoustic CO₂ difference.** A 400–2000 ppm range covers typical indoor rooms, but it does not cover a poorly ventilated room that peeks above 2000 ppm; the AM319 will report its upper range limit, not a true value above it. The accuracy formula also grows with reading: at 1500 ppm the tolerance is ±125 ppm (50 + 75), so a 100 ppm difference between two units is within the stated band. If the project needs 0–5000 ppm and the NDIR cell, choose the AM103/AM307, not the AM319.

**HCHO units.** HCHO is reported with `0a 7d` at mg/m³ ×100 in the AM300-series guide; an alternate `0f 7d` channel is documented at ×1000 ppm. The AM319 guide's unit conversion is 1 ppm = 1.25 mg/m³ at 760 mmHg/20 °C. A decoder must know which channel/type and unit it is handling; publishing a raw ×100 integer as mg/m³ or ppm without that check is the most common AM319 integration error.

![AM319 display configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am300/2-iaq-at-a-glance/multiple-display-style-1.png)

_The AM319 offers several e-ink display layouts; screen content is selected with the `ff f0` bitmask in the AM300-series user guide. Image: Milesight product page._

### Hardware, power and mounting

* **Enclosure and display.** The AM319 uses the 4.2-inch e-ink AM300 housing in ABS UL94 HB. The display is reflective and shows the selected values/IAQ face. The LED is a traffic light; the buzzer is internal.
* **Power.** USB Type-C 5 V/1 A only. There is no battery compartment to populate. Plan cable routing and strain relief; a USB connector that is pulled out is a dead sensor. If the outlet is switched, mark it "do not switch off".
* **Buttons.** Power and reset buttons on the enclosure. Button-lock levels (`ff 25`: 00/01/02/04/07) can prevent passers-by changing settings.
* **NFC.** ToolBox configuration via the marked NFC area. The AM300-series guide covers the ToolBox flow; the AM319 uses the same AppEUI and port.
* **Mounting.** Wall bracket or screws at breathing height, away from windows, radiators, ventilation outlets and direct sun. Do not block the vents or the PIR lens. The AM319 is not outdoor rated; an IP30 indoor instrument belongs inside the building envelope.
* **USB supply quality.** Use a 5 V/1 A source; avoid fast-charge negotiation unless the guide permits it. A noisy or under-powered USB supply can cause reboots that look like LoRaWAN faults.

### Configuration decisions

1. **Class C downlinks are different.** Because the AM319 is Class C, the receiver is normally open between uplinks, so a downlink can be delivered without waiting for an uplink. That makes remote configuration much faster than on Class A — and makes it easier to send a burst of commands that collide or are applied out of order. Send one command, read the reply, then send the next.
2. **CO₂ calibration and ABC.** The AM300-series guide provides `ff 1a` (factory/manual calibration) and `ff 39` automatic background calibration; for AM319 the `ff 39` command is a single-byte form (unlike the 5-byte AM30x form). Photoacoustic cells still benefit from a fresh-air reference; in a 24/7 occupied room, define a manual calibration policy.
3. **TVOC mode.** `ff eb` selects `00` IAQ level (×100 payload) or `01` concentration (μg/m³, `08 e6`). Record the mode per unit.
4. **HCHO/O₃ channel.** Record which variant is installed (HCHO vs O₃). A decoder built for HCHO will emit nonsense for an O₃ unit because the channel/type and scaling differ.
5. **Display, LED and buzzer.** Configure screen content (`ff f0`), screen mode (`ff 3c`), screen on/off (`ff 2d`), LED (`ff 2e`), buzzer (`ff 3e`) and read back with `ff 2c 00`. In a classroom or clinic, an audible buzzer may be appropriate; in a bedroom it may not.
6. **Time zone and history.** Set `ff 17` UTC offset before relying on timestamps. Set storage/retransmission (`ff 68`, `ff 69`, `ff 6a`) to match the outage tolerance. Class C makes history enquiry replies faster, but the 300-record per-range limit remains.
7. **Button lock.** Set `ff 25` to the lock level the site needs; a public corridor unit with unlocked buttons is an easy target for tampering.

### Payload and worked decodes

The AM319 uses the same channel/type/value structure as the AM300 series, with the AM319-specific HCHO/O₃ and photoacoustic CO₂. Key channels:

| Channel / type | Meaning            | Length  | Decode                                        |
| -------------- | ------------------ | ------- | --------------------------------------------- |
| `05 00`        | PIR occupancy      | 1 B     | 01 occupied / 00 vacant                       |
| `06 cb`        | Light level        | 1 B     | band 0–5                                      |
| `07 7d`        | CO₂                | 2 B     | UINT16 ppm (400–2000 for AM319)               |
| `08 7d`        | TVOC IAQ level     | 2 B     | /100 → 1.00–5.00                              |
| `08 e6`        | TVOC concentration | 2 B     | UINT16 μg/m³                                  |
| `0a 7d`        | HCHO               | 2 B     | /100 mg/m³ (HCHO version)                     |
| `0d 7d`        | O₃                 | 2 B     | /100 (O₃ version; confirm unit from guide)    |
| `0f 7d`        | HCHO alternate     | 2 B     | /1000 ppm per guide; confirm with model       |
| `20 ce`        | History record     | 16–22 B | model-dependent layout; walk fields per guide |

**Example periodic frame** `05 00 06 cb 03 07 7d 80 03 08 7d 64 00 0b 7d 22 00`: PIR `00` (vacant), light band `03` (101–500 lx), CO₂ `0x0380` = **896 ppm**, TVOC `0x0064` = 100 → **1.00**, PM2.5 `0x0022` = 34 μg/m³ (if a particulate channel were present; the AM319 does not have one — this part is an example of why the decoder must be model-specific). On an AM319 HCHO unit, the `0a 7d` field is HCHO; on an O₃ unit, `0d 7d` is O₃. Never publish both from one generic AM300 decoder without checking the variant.

**Worked HCHO example.** `0a 7d 32 00` → `0x0032` = 50 → **0.50 mg/m³** (if the ×100 mg/m³ scaling applies). The equivalent ppm at 760 mmHg/20 °C is 0.50 / 1.25 = 0.40 ppm. Confirm which HCHO channel/type the installed firmware uses (`0a 7d` vs `0f 7d`) before publishing a unit.

**Worked CO₂ boundary.** `07 7d 7d 07` → `0x077d` = 1917 ppm, inside the AM319's 400–2000 ppm range. `07 7d d0 07` = 2000 ppm. A value above 2000 ppm is outside the specified range; do not assume the photoacoustic cell is linear there.

### Downlink command reference (AM319 notes)

The AM319 uses the AM300-series command set with the following differences and cautions:

| Function                    | Command                            | AM319 note                                                |
| --------------------------- | ---------------------------------- | --------------------------------------------------------- |
| Reboot                      | `ff 10 ff`                         | Common                                                    |
| Reporting interval          | `ff 03` (2 B s)                    | Common                                                    |
| TVOC mode                   | `ff eb`                            | 00 level / 01 concentration                               |
| LED mode                    | `ff 2e`                            | 00 off, 01 always on (**AM319 only** per guide), 02 blink |
| Buzzer                      | `ff 3e` / `ff 3d 00`               | Enable / stop                                             |
| LED+buzzer enquiry          | `ff 2c 00`                         | Reply `fe 2e .. fe 3e ..`                                 |
| Storage / retransmission    | `ff 68` / `ff 69` / `ff 6a`        | 3 B interval: byte1 00, UINT16 30–1200 s, default 600     |
| Button lock                 | `ff 25`                            | 00/01/02/04/07                                            |
| UTC offset                  | `ff 17` (INT16/10)                 | `ff 17 ec ff` = −2 h                                      |
| CO₂ calibration             | `ff 1a`                            | 00 factory / 03 manual                                    |
| Auto background calibration | `ff 39`                            | **1-byte form on AM319**, 5-byte form on AM30x            |
| Pressure compensation       | `ff f4`                            | Confirm applicability to AM319                            |
| Screen                      | `ff 2d`, `ff 3c`, `ff 66`, `ff f0` | `ff f0` 4 B content bitmask; `ff 2d 00` disables e-ink    |
| History enquiry             | `fd 6b` / `fd 6c` / `fd 6d ff`     | Reply `fc 6b/6c` 00/01/02; ≤300 records/range             |
| Retrievability interval     | `ff 6a` (3 B)                      | byte1 01, 30–1200 min, default 60                         |

**The two command-length traps.** `ff 39` is 1 byte on AM319 but 5 bytes on AM30x; a script copied from an AM307 can be rejected by the AM319. And the HCHO/O₃ variants share the AM300-series guide but not the same gas channel; configure and decode per variant. Always read back the setting (`ff 2c 00` for LED/buzzer; the relevant query for others) rather than assuming a write succeeded.

### History and storage

The AM300-series guide gives the AM319 up to **18,000 history entries**. In Class C the device is normally listening, so history enquiries are faster than on a Class A sensor, but the downlink/reply size limits still apply: a range query returns at most **300 records per request**. Records use `20 ce` with a model-dependent layout; the AM319 record can include temperature, humidity, PIR, light, CO₂ and TVOC (and HCHO or O₃ depending on variant). Size the ring buffer against the reporting interval: at 10 minutes, 18,000 entries is about 125 days; at 1 minute it is 12.5 days.

Set the time zone (`ff 17`) and DST before correlating history with a BMS log. The AM319's clock is not a GPS time source. For an IAQ investigation, export the raw history frames and keep the decoder version that produced the CSV; a later firmware update may add a channel and change record length.

### Power, installation and battery-free design

The AM319 is the family's **powered** option: USB Type-C 5 V/1 A, no cells. That removes the battery-replacement question (and the "battery life" table on AM300 datasheets does not apply) but introduces three installation checks: a permanent 5 V supply, cable strain relief and an outlet that cannot be switched off by a cleaner or a timer. A USB power bank is not a substitute for a permanent supply; if backup is required, use a UPS on the outlet and document the runtime.

Mount the AM319 at breathing height, away from direct sun and HVAC outlets, with clear space around the vents and PIR lens. In a room with a ceiling supply, use a cable gland/trunking that does not block the vents. Confirm the local electrical code allows the USB adapter location; do not run a mains extension across a classroom floor.

### Deployment, acceptance and troubleshooting

**Acceptance checklist.**

* [ ] Variant recorded: **HCHO** or **O₃**; band and firmware recorded; label photographed.
* [ ] USB Type-C 5 V/1 A supply installed and secured; outlet labelled do not switch off.
* [ ] OTAA join as **Class C** on FPort 85; network server configured for Class C downlink behaviour.
* [ ] Periodic report decoded: temperature, humidity, CO₂, TVOC, light, PIR and the fitted HCHO/O₃ channel.
* [ ] TVOC mode and HCHO/O₃ scaling recorded; decoder tested against raw frames.
* [ ] CO₂ calibration/ABC policy set; `ff 39` length confirmed for AM319.
* [ ] Display content/mode, LED and buzzer configured and read back; button lock set.
* [ ] Time zone/DST set; history query returns records; record layout matches the variant.
* [ ] Mounting position photographed; vents/PIR clear; no direct sun.

| Symptom                  | Likely cause                                                            | Action                                                                |
| ------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Device does not power up | No USB supply, wrong cable, switched outlet, supply too weak            | Use 5 V/1 A USB-C supply; check outlet; try a known cable             |
| Reboots intermittently   | Under-powered/noisy USB supply or loose connector                       | Replace supply/cable; strain-relieve; check for moisture              |
| Join MIC failure         | Wrong AppKey (production date)                                          | Try DevEUI+DevEUI and legacy key; check DevEUI                        |
| No downlink response     | Server not treating device as Class C; wrong port; wrong command length | Enable Class C on the LNS, FPort 85, verify `ff 39`/command length    |
| CO₂ stuck at 2000 ppm    | Room above photoacoustic range or cell fault                            | Ventilate/compare with reference; the AM319 is specified 400–2000 ppm |
| HCHO reads zero always   | Decoder reading the wrong variant/channel or unit                       | Confirm HCHO unit and `0a 7d`/`0f 7d` scaling; test with raw frame    |
| O₃ value implausible     | Wrong scaling or O₃ cell expired (\~2 y)                                | Check scaling; review cell age; replace per guide                     |
| TVOC ×100 off            | `ff eb` mode mismatch                                                   | Read back mode; fix decoder                                           |
| Screen blank             | `ff 2d 00` or screen mode                                               | Read back screen setting; restore                                     |
| History query times out  | LNS class/downlink issue or oversized range                             | Confirm Class C, request ≤300 records, check time zone                |
| Buzzer cannot be stopped | Command length or firmware                                              | Send `ff 3d 00`; read back `ff 2c 00`; confirm firmware               |

### Frequently asked questions

**Does the AM319 use batteries?** No. USB Type-C 5 V/1 A only. There is no ER14505 pack.

**What CO₂ sensor is in the AM319?** A photoacoustic cell, 400–2000 ppm, ±(50 ppm + 5 % of reading). It is not the NDIR cell used in the AM103/AM307.

**Can I order both HCHO and O₃ in one AM319?** No. The AM319 is an HCHO version or an O₃ version; order the SKU for the gas you need.

**Why is there no separate AM319 user guide?** Milesight publishes the AM319 datasheet but no standalone AM319 user guide on the resource server (the URL is 404). Use the AM300-series user guide for ToolBox, LoRaWAN, payload and downlink tables, and confirm the AM319-specific differences (Class C, USB power, photoacoustic CO₂, `ff 39` length, HCHO/O₃ variant).

**What is the difference between AM319 and AM307?** AM319 is Class C, USB-powered, photoacoustic CO₂ 400–2000 ppm with HCHO or O₃; AM307 is Class A battery, NDIR CO₂ 400–5000 ppm with TVOC, pressure and PIR. AM319 is best for a powered IAQ/health study; AM307 for a battery multi-sensor room deployment.

**How accurate is the HCHO sensor?** ±10 %, range 0–1.25 mg/m³, cell life about 6 years. Use 1 ppm = 1.25 mg/m³ at 760 mmHg/20 °C for conversion.

**How long does the O₃ cell last?** About 2 years; range 0–10 ppm, ±5 % of full scale. Record the cell install date.

**What is the default AppKey and port?** AppEUI `24E124C0002A0001`, FPort 85, AppKey DevEUI+DevEUI for units since Q4 2025 (legacy key before).

**Does the AM319 work with TTN/ChirpStack?** Yes, as a Class C LoRaWAN 1.0.2/1.0.3 device. The network server must be configured for Class C and FPort 85; the AM300-series decoder must be adapted for HCHO/O₃.

**How many history records?** Up to 18,000 per the AM300-series guide; 300 records per range query.

### Downloads and official references

| Document                  | What it is                                                                            | Link                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| AM319 datasheet           | Ranges, accuracy, certifications                                                      | `https://resource.milesight.com/milesight/iot/document/am319-datasheet-en.pdf`         |
| AM300 series user guide   | ToolBox, LoRaWAN, payload and downlink tables (use for AM319; no standalone AM319 UG) | `https://resource.milesight.com/milesight/iot/document/am300-series-user-guide-en.pdf` |
| Product page              | AM319 features and images                                                             | `https://www.milesight.com/iot/product/lorawan-sensor/am319`                           |
| Sensor decoders           | Reference decoders                                                                    | `https://github.com/Milesight-IoT/SensorDecoders`                                      |
| Milesight download centre | Firmware/revisions                                                                    | `https://www.milesight.com/iot/resources/download-center/`                             |
| Milesight support portal  | Knowledge base/tickets                                                                | `https://support.milesight-iot.com`                                                    |

### References, conflicts and gaps

This page is written from the **Milesight AM319 datasheet**, the **AM300 series user guide** (used because no AM319 user guide is published), the AM319 product page (reviewed 27 December 2026), and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026.

1. **No standalone AM319 user guide.** The AM319 datasheet exists, but the AM319 user-guide URL returns 404. AM319 configuration/payload details rely on the AM300-series guide; confirm AM319-specific differences.
2. **Class C and USB-only vs the AM300 family.** The AM319 is Class C and 5 V USB-powered with no batteries; AM300 models are mostly Class A battery. Do not apply battery/Class A timing.
3. **Photoacoustic CO₂ has a 400–2000 ppm range.** It is not the 400–5000 ppm NDIR cell of the AM103/AM307; readings above 2000 ppm are outside the specified range.
4. **HCHO or O₃, not both.** The two retailer SKUs are separate variants; confirm which is installed before decoding.
5. **HCHO scaling has two documented channels.** `0a 7d` at /100 mg/m³ and `0f 7d` at /1000 ppm; confirm the firmware/table and publish the unit explicitly.
6. **`ff 39` length differs.** AM319 uses a 1-byte form; AM30x uses 5 bytes. A copied script can be rejected.
7. **No AM319-specific images.** The product page shares AM300 family images; the guide images used here are the AM300 family photos and display style. Do not infer an AM319-specific enclosure from a family image.
8. **No batteries means no battery-life table for AM319.** Any quoted "years of battery" figure belongs to an AM300 variant, not the AM319.

### Commissioning the AM319 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every AM319 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. Record the AM319 variant (HCHO or O3), the USB power arrangement and the fact that the AM300-series user guide, not a standalone AM319 UG, is the command reference. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. Retailer prices are IoT-Shop listings incl. 19 % VAT on 18 December 2026: HCHO €396.15, O3 €374.73.

### LoRaWAN network-server settings that matter

The AM319 is a LoRaWAN end device on **FPort 85** and is **Class C**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [AM104 / AM107](milesight-am104-am107-indoor-ambience-sensor.md) · [GS301 odor detector](milesight-gs301-bathroom-odor-detector.md) · [GS601 vape detector](milesight-gs601-vape-detector.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [TS101 insertion probe](milesight-ts101-insertion-temperature-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
