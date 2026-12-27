---
description: >-
  Milesight EM410-RDL radar distance sensor guide covering application modes,
  installation, payload decoding, downlinks, commissioning and source conflicts.
keywords:
  - Milesight EM410-RDL
  - EM410-RDL
  - LoRaWAN radar sensor
  - radar distance sensor
  - radar level sensor
  - EM410-RDL payload
  - EM410-RDL decoder
  - EM410-RDL datasheet
  - EM410-RDL user guide
  - non-contact level sensor
  - sewage well monitoring
  - storage tank level
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - radar tank monitoring
---

# Milesight EM410-RDL LoRaWAN 60 GHz Radar Level Sensor: Scenario Modes, Mounting, Payload and Commiss

{% hint style="info" %}
**The Milesight EM410-RDL is a 60 GHz millimetre-wave radar level sensor for tanks, wells and open water. It measures 0.3–12 m with 1 mm resolution, claims up to ±2 mm accuracy only on a perfectly flat, smooth solid or still liquid surface, and is built around a PVDF G1½″ threaded housing rated IP68 at 1 m for 48 hours. One ER34615 cell is documented at roughly seven years on LoRaWAN. The design-defining details are the 8° beam, the 15° tilt cut-off, the four scenario modes (General, Rainwater Well, Wastewater Well, Tank) and the fact that the public datasheet does not list ATEX or IECEx certification.**
{% endhint %}

### What the EM410-RDL is — and what it is not

The **Milesight EM410-RDL** is a battery-powered **60 GHz frequency-modulated continuous-wave (FMCW) radar** level transmitter. It sends a millimetre-wave sweep downwards, measures the distance to the first usable reflection, and reports that distance as a signed 16-bit value in millimetres on LoRaWAN application port 85. Unlike an ultrasonic sensor it needs no temperature compensation for the speed of sound, tolerates a degree of vapour, wind and surface movement, and can be aimed through a small opening because the antenna beam is only about **8°** wide.

That narrow beam is the single most important mechanical fact. An 8° cone is narrow, so a small offset at the antenna becomes a much larger offset at the surface: at 10 m the footprint is still modest, but a badly aimed unit misses the liquid and sees a wall. The housing is a **PVDF** body in blue/grey, **Φ101 × 87 mm**, about **400 g**, with a **G1½″** tank thread and a **1 m / 48 h IP68** rating. The same physical sensor is offered in a **LoRaWAN** version and an **LTE Cat 1 (cellular)** version, and the LoRaWAN version is offered with an internal antenna or an external **EA** antenna.

**What it is not.**

* **Not a ±2 mm instrument on a moving, foaming or sloping surface.** Milesight states the ±2 mm figure for a perfectly smooth, flat, solid or still liquid surface. Wastewater, foam, turbulence, raked material, ice and condensation all degrade the echo. Treat ±2 mm as a best-case bench figure, not a field guarantee.
* **Not an ultrasonic level sensor.** It does not care about temperature or air density, but it does care about dielectric contrast, metallic obstructions, condensation on the lens and the radar cross-section of the target. Do not port ultrasonic mounting rules or accuracy expectations straight across.
* **Not a hazardous-area instrument by default.** The product page carries an "ATEX certified" image for the EM41x-RDL family, but the **datasheet approvals table lists CE and FCC for the LoRaWAN version and CE for the cellular version, with no ATEX or IECEx entry**. A hazardous-area claim needs the exact certificate and marking for the ordered part number; this page does not repeat the image as a certification claim.
* **Not a flow meter and not a leak detector.** It reports a distance, a scenario-derived level and a set of threshold, shift, blind-zone and position alarms. Volume, inflow and leak logic belong in the supervisory system.
* **Not a general-purpose 12 m rangefinder in every scenario.** The scenario mode changes what the sensor reports and how it treats the surface, and some modes (Tank) require the tank depth. Pick the mode before you mount.

### Order codes, box contents and the purchasing snapshot

| Item                    | Documented detail                                                                                                                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Models                  | EM410-RDL (LoRaWAN); cellular variant documented in the same datasheet                                                                                                                                                                                                         |
| Antenna                 | Internal, or external **EA** version with a 50 Ω SMB male connector and one external antenna                                                                                                                                                                                   |
| LoRaWAN bands           | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                                                                                                                                                                          |
| Workbook row            | Row 37 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                                                                                                                |
| Workbook SKU            | Not listed — the retailer row has a price but no manufacturer SKU                                                                                                                                                                                                              |
| Workbook price snapshot | **€321.18 incl. VAT**                                                                                                                                                                                                                                                          |
| Packing list            | 1 × EM410-RDL sensor; 1 × mounting bracket; 1 × bubble level; 1 × waterproof tape; 1 × G1½″ nut; 4 × wall-mount screw kits; 1 × O-ring seal; 1 × ER34615 battery; EA version only: SMB magnetic antenna, screw kit and antenna cable gland; 1 × warranty card; 1 × quick guide |
| Configuration           | NFC and Bluetooth through Milesight ToolBox; LoRaWAN downlinks; no USB port is documented                                                                                                                                                                                      |
| Battery                 | 1 × ER34615 Li-SOCl₂ (19,000 mAh), replaceable; alkaline cells explicitly unsupported                                                                                                                                                                                          |
| Manufacturer resources  | [EM41x-RDL product page](https://www.milesight.com/iot/product/lorawan-sensor/em41x-rdl), datasheet and user guide (both filed as `em41x-rdl`, not `em410-rdl`)                                                                                                                |

The workbook row gives a price without a SKU, so the band, antenna variant (internal or EA) and firmware are **not** established by the spreadsheet. Confirm the exact order code, the frequency plan and whether the external antenna and cable gland are in the box before purchase. Milesight publishes the datasheet and user guide under the **`em41x-rdl`** document name, which covers both the EM410 and EM411 variants; the page references the same document family.

### Specifications that drive the design

| Parameter              | Documented value                                                                  | Design implication                                                                             |
| ---------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Radar frequency        | 60 GHz FMCW                                                                       | Millimetre-wave front end; keep the lens clean and the beam path clear                         |
| Beam angle             | \~8°                                                                              | Narrow cone: small aiming errors grow with distance; use the supplied bubble level             |
| Measuring range        | 0.3–12 m                                                                          | Minimum 300 mm dead zone; maximum depends on surface and target reflectivity                   |
| Resolution             | 1 mm                                                                              | Raw distance is an integer in millimetres                                                      |
| Accuracy               | Up to ±2 mm, only on a perfectly smooth, flat, solid or still liquid surface      | Do not quote ±2 mm for foam, waves, solids or sloping surfaces                                 |
| Housing                | PVDF, blue/grey, UL94 V0; Φ101 × 87 mm; \~400 g                                   | Chemical-resistant body; check chemical compatibility for the specific medium                  |
| Process connection     | G1½″ tank thread; nut torque ≤ 4 N·m                                              | Do not over-torque the PVDF thread                                                             |
| Ingress protection     | IP68 at 1 m for 48 h                                                              | The only sensor in this batch rated for temporary immersion; still not a permanent submersible |
| Operating temperature  | −40 to +70 °C (LoRaWAN); −35 to +70 °C (cellular)                                 | Condensation and ice on the lens are the practical cold-weather limits                         |
| Relative humidity      | 0–100 % non-condensing                                                            | Sealed electronics; condensation on the radome is the failure mode to manage                   |
| Battery                | 1 × ER34615, 19,000 mAh                                                           | ER34615 only; alkaline is unsupported                                                          |
| Battery life           | \~7 years LoRaWAN, \~5 years cellular (15 min collection, 1440 min report, 25 °C) | Shorter report intervals, rejoin and retries reduce life                                       |
| Tx power / sensitivity | 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; −137 dBm @ 300 bps          | Band-dependent; −137 dBm is a planning figure, not a site guarantee                            |
| LoRaWAN                | 1.0.2 / 1.0.3, OTAA or ABP, fixed Class A                                         | Downlinks arrive after an uplink                                                               |
| Approvals              | CE, FCC (LoRaWAN); CE (cellular)                                                  | No ATEX/IECEx entry in the datasheet approval table                                            |
| Antenna                | Internal, or external 50 Ω SMB male (EA version)                                  | External antenna needs the supplied gland and a clean cable route                              |

The accuracy statement deserves emphasis. A radar sensor's headline millimetre repeatability is measured on a reference reflector or a still water surface. On a real tank with a mixer, a ladder, a foam layer or a tilted surface, the dominant error is the echo path, not the radar. Plan acceptance tests on the actual medium at the actual temperatures, and record the surface condition alongside every reading.

### How the radar behaves in a real vessel

The EM410-RDL reports the distance from the antenna face to the detected surface. The scenario mode decides how that distance is interpreted and which supporting values (tank depth, threshold, shift) matter.

| Scenario (`ff 1c` / `f9 12`) | Code | What it assumes                                                         | Typical use                                          |
| ---------------------------- | ---- | ----------------------------------------------------------------------- | ---------------------------------------------------- |
| General                      | `00` | Reports the raw distance; no tank geometry assumed                      | Default; commissioning and custom logic              |
| Rainwater Well               | `01` | Well/rainwater geometry; useful with tilt detection                     | Rainwater harvesting wells and sumps                 |
| Wastewater Well              | `02` | Wastewater well geometry; expects debris and a moving surface           | Sewage wells, pump stations                          |
| Tank                         | `03` | Measures the liquid surface to the tank bottom; requires the tank depth | Storage tanks where level above the bottom is wanted |

Three behaviours drive more field problems than the radio does:

1. **Tilt cut-off.** With **Tilt & Distance Switch** enabled, the device stops ranging when the horizontal offset exceeds **15°** and reports its position state (`05 00`). A bracket that sags or a tank that moves will silently stop producing a usable distance, so monitor the position channel and not only the distance.
2. **Blind zone.** Within roughly **30 cm** of the antenna the radar cannot resolve a target. The blind-zone channel (`b4 82`) reports a status byte that distinguishes "no target within 30 cm" (distance field `ff fd`), "target within 30 cm" (distance reported), "cannot collect" (`ff fd`) and "sensor abnormal" (`ff ff`). A tank that fills into the blind zone is not being measured.
3. **Distance shift.** The sensor can compare each reading with the previous one and raise a shift alarm when the change exceeds a configurable threshold. That is a fast-level-change detector, not a level accuracy claim; a real sudden fill or draw-down will trip it.

Condensation, ice, a spider's web over the lens, a froth layer, a tank wall inside the beam, an agitator shaft and a filling jet all change the echo. Milesight's own "common issues" artwork lists frozen surfaces, foreign objects, corrosion resistance and turbulent water as the practical concerns. Walk the beam path before you trust the millimetre figure.

### Mounting the sensor correctly

**Bracket mounting.** The packing list includes a mounting bracket, a bubble level and four wall-mount screw kits. The guide numbers three bracket positions that correspond to mounting heights:

* **1–2 m** above the target → bracket position **1**
* **2.1–3 m** → bracket position **2**
* **3.1–6 m** → bracket position **3**

Set the bracket to the position matching the real height, then aim the sensor with the bubble level. A unit that is level at the bracket but tilted relative to the surface will still be wrong.

**Tank mounting through the G1½″ thread.** Fit the O-ring seal, thread the sensor into the G1½″ boss and tighten the nut to **no more than 4 N·m** — PVDF threads strip and crack if over-tightened. Mount the sensor **at least 20 cm from the tank wall**, perpendicular to the surface, with a clear path to the liquid. Confirm that the red dots on the waterproof cover align on reassembly, and turn the top cover clockwise to the edge marks.

**Placement rules to treat as acceptance criteria.**

* Keep the antenna **≥ 20 cm from the wall** and out of the path of inlets, agitators, ladders and dip pipes.
* Mount **perpendicular** to the surface; check with the bubble level after the cable is dressed, not before.
* Keep the transceiver body away from large metal surfaces when the internal antenna is used; the EA version can move the antenna away from a metal tank wall.
* For open water, account for **turbulent water**, **frozen surfaces** and **floating debris** — all three appear in Milesight's own issue artwork.
* Do not install where an obstruction can enter the 8° cone between the sensor and the highest expected surface.

**Chemical and mechanical compatibility.** PVDF is resistant to many aggressive media, but "PVDF" is not a blanket certificate for every chemical, temperature and concentration. Verify the wetted material against the site's chemical data sheet, and confirm that the sealed O-ring is compatible with the medium before installation.

### Power-on, NFC and local configuration

The EM410-RDL has **two local configuration paths: NFC and Bluetooth**. Milesight recommends **Bluetooth for the first installation** because the configuration set is larger than the NFC-only models and the app presents the full menu. Bluetooth is a one-to-one link: it terminates after **3 minutes of inactivity** and only one phone can connect at a time. The default ToolBox password is **`123456`**; change it and store the new value in the site secret store.

**Battery and LED behaviour.**

* Open the housing, fit the **ER34615** cell with the correct polarity. **Alkaline cells are not supported.**
* Green LED on for about 3 seconds after the battery is fitted: the device is booting.
* Short the two metal contacts for **more than 3 s** to reboot; the LED blinks slowly.
* Short the contacts for **more than 10 s** to factory reset; the LED blinks quickly.
* A **short touch (< 3 s)** triggers a status check.
* Reassemble the waterproof cover with the red dots aligned, then turn the top cover clockwise to the edge marks.

**General settings to record on the bench.**

| Setting                | Range / options                                            | Default  | Comment                                                          |
| ---------------------- | ---------------------------------------------------------- | -------- | ---------------------------------------------------------------- |
| Reporting interval     | 1–1440 min                                                 | 1440 min | The default is once a day; most projects shorten it deliberately |
| Scenario Mode          | 00 General, 01 Rainwater Well, 02 Wastewater Well, 03 Tank | 00       | LoRaWAN only for the tank-geometry options                       |
| Measurement range      | Per scenario; LoRaWAN only                                 | —        | Set to the real maximum distance to reject far echoes            |
| Tank depth             | LoRaWAN only                                               | —        | Required for Tank mode; must match the vessel drawing            |
| Tilt & Distance Switch | On / off                                                   | —        | Disables ranging beyond 15° offset when enabled                  |
| Data storage           | On / off                                                   | —        | Local record buffer                                              |
| Data retransmission    | On / off                                                   | —        | Replays stored records after an outage                           |
| Change password        | —                                                          | `123456` | Change it                                                        |

Because the default reporting interval is **1440 minutes**, a freshly installed unit can look dead for a day. Either shorten the interval or wake/report locally during commissioning, and record which you did.

### LoRaWAN identity, AppKey and payload framing

The factory AppEUI is **`24E124C0002A0001`**, the application port is **85**, LoRaWAN **1.0.2 and 1.0.3** are supported, and the work mode is fixed **Class A**. Join type is OTAA or ABP. With **Confirmed Mode** enabled, an unacknowledged uplink is retransmitted once.

The default AppKey printed in the current guide is the legacy shared value **`5572404C696E6B4C6F52613230313823`**. The ABP defaults use the same string for **NwkSKey** and **AppSKey**, and the default **DevAddr** is the **5th to 12th digits of the serial number**. These defaults are lab conveniences: in production, generate a random AppKey, replace every ABP session key and confirm the key rule with Milesight for the exact hardware revision, because the EM500 family moved to a `DevEUI + DevEUI` AppKey for units produced since Q4 2025.

Other LoRaWAN features documented for this model include **ADR**, spreading-factor and transmit-power limits, **RX2** data rate and frequency, a channel index for CN470/US915/AU915, and **Rejoin Mode**. Rejoin Mode is OTAA-only: the device sends a LinkCheckReq to validate connectivity and rejoins when there is no response. For a reporting interval of **35 minutes or less** it sends on every reporting interval or every second interval; above 35 minutes it sends every reporting interval. The number actually sent is the configured number **plus one**, and a loss is recorded after **32 + 1** unanswered requests. Treat rejoin as a recovery mechanism, not a substitute for coverage.

**Uplink channel map (FPort 85).**

| Channel/type | Meaning                        | Format                                                                                                                |
| ------------ | ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `01 75`      | Battery level                  | UINT8, %                                                                                                              |
| `04 82`      | Distance / level               | INT16, mm                                                                                                             |
| `05 00`      | Device position                | 1 byte: `00` normal, `01` tilt ≥ 15°                                                                                  |
| `06 c7`      | Radar signal strength          | INT16 × 0.01 dBm                                                                                                      |
| `84 82`      | Distance/level + alarm         | INT16 mm + status byte (`01` alarm, `00` dismiss)                                                                     |
| `94 82`      | Distance/level shift threshold | INT16 distance + INT16 shift + `02`                                                                                   |
| `b4 82`      | Blind zone                     | INT16 distance + status (`00` alarm dismiss, `01` alarm, `02` cannot collect, `03` sensor abnormal)                   |
| `20 ce`      | History record                 | 11 bytes: Unix time (4), distance INT16 mm, temperature INT16 × 0.1 °C, distance mutation INT16 mm, alarm status byte |

The **alarm status byte** in `20 ce` history records is a bit field: bit 0 threshold alarm, bit 1 threshold dismiss, bit 2 blind-zone alarm, bit 3 blind-zone dismiss, bit 4 shift-threshold alarm, bit 5 device position, bits 6–7 `00`. Decode it as flags, not as a number.

### Worked payload decodes

**Periodic report.**

`017562 0482aa0c 06c70303 050000`

* `01 75 62` → `0x62` = **98 % battery**.
* `04 82 aa 0c` → little-endian `0x0caa` = **3242 mm = 3.242 m**.
* `06 c7 03 03` → little-endian signed `0x0303` = 771 → **7.71 dBm** radar signal strength.
* `05 00 00` → **normal** position (no tilt).

Read the radar signal strength as a diagnostic: a strong echo with a jumpy distance usually means multipath or a nearby reflector, not a better measurement.

**Threshold alarm.**

`8482 c827 01 9482 c827850c 02`

* `84 82 c8 27` → `0x27c8` = **10184 mm** with alarm byte `01` (alarm active).
* `94 82 c8 27 85 0c 02` → distance 10184 mm, shift threshold `0x0c85` = **3205 mm**, type `02`.

**Blind-zone report.**

`b482 ac00 01`

* `b4 82 ac 00` → `0x00ac` = **172 mm** (target within the blind zone, distance reported).
* trailing `01` → blind-zone alarm.

**Basic information (on join).**

`ff0bff ff0101 fffeff ff166862e21141780013 ff090100 ff0a0101 ff0f00 ffff0100`

This decodes power-on, protocol version, the 16-digit serial number, hardware/software version, device class and the `ff ff 01 00` field. Keep the raw frame with the asset record; the serial number is an identity field, not a measurement.

### Calibration and threshold settings

Downlinks are sent on **FPort 85** as `Channel + Type + Parameter`. Common commands:

| Purpose                 | Command                                          | Notes                                          |
| ----------------------- | ------------------------------------------------ | ---------------------------------------------- |
| Reboot                  | `ff10ff`                                         | Schedule outside a report window               |
| Set UTC time zone       | `ffbd` + INT16 offset ÷ 60                       | Example `ffbd10ff` → offset −4 h               |
| Query status            | `ff28 01`                                        | Returns a status frame                         |
| Reporting interval      | `ff8e00` + UINT16 minutes (1–1440)               | Example `ff8e000400` → 4 min                   |
| Measurement range       | `ff1b` + 5 bytes (mode + `0000` + UINT16 max mm) | LoRaWAN                                        |
| Tilt & Distance Switch  | `ff3e01` enable / `ff3e00` disable               | Disables ranging at ≥ 15°                      |
| Data storage            | `ff68`                                           | Enable/disable local storage                   |
| Data retransmission     | `ff69`                                           | Replay stored records                          |
| Retransmission interval | `ff6a00` + UINT16 seconds                        | Retrievability window; 30–1200 s, default 60 s |
| Distance calibration    | `ffab` + enable + INT16 mm                       | Adds a fixed offset                            |
| Outlier recalibration   | `ff1c` + times (1–3) + interval (1–10 s)         | Filtering aid, not a fix for real fast changes |
| Threshold alarm         | `ff06` + 9 bytes                                 | Control byte, thresholds, flags                |
| Alarm reporting times   | `fff2` + count (1–1000)                          | Default 1                                      |
| Clear history           | `ff2701`                                         | Clears the stored record buffer                |
| Blind-zone calibration  | `ff2a01`                                         | Re-learns the dead zone                        |
| Scenario                | `f912` + scenario code                           | `f91202` = Wastewater Well                     |
| Collecting interval     | `ff39` + minutes (1–1440)                        | Radar collection cadence                       |
| Radar echo quality      | `ff14` + level (−10 to 35)                       | Tuning                                         |
| Sensitivity             | `ff15` + value (0.1–1)                           | Tuning                                         |
| Peak sorting            | `ff16` + `00` nearest / `01` strongest           | Which echo to prefer                           |

**Threshold-alarm control byte (`ff06`, byte 1).** Bits 2–0 select the condition: `000` disable, `001` below, `010` over, `011` within, `100` below-or-over, `101` distance shifts over. Bits 5–3 select the alarm source: `001` distance threshold alarm, `010` distance shifts threshold alarm. Bit 7 = `0` disable / `1` enable threshold dismiss. Official examples:

* Below 1 m **or** over 10 m: `ff068ce803102700000000`
* Distance shifts over 0.5 m: `ff06950000f40100000000`
* Disable tilt switch: `ff3e00`
* Scenario = Wastewater Well: `f91202`
* UTC −4 h: `ffbd10ff`

**History queries.** `fd6b` + Unix timestamp asks for the closest record; `fd6c` + start + end asks for a range; `fd6dff` stops a query. Replies are `fc6b`/`fc6c` followed by a status byte (`00` success, `01`/`02` other outcomes), and the retransmission/retrievability interval is `ff6a01` + UINT16 seconds (30–1200, default 60). A range returns at most **300 records**. Official range example: `fd6c 9600dc66 9646e166` (2024-09-07 15:28:22 → 2024-09-11 15:28:22) → `fc6c00`. A point query returns the closest record within ± the reporting interval.

**Cellular variant.** The LTE Cat 1 version supports bands B1/B3/B5/B7/B8/B20/B28 (EMEA/AU/NZ), a Nano SIM, TCP/UDP/MQTT/AWS and the Milesight platform, with MQTT topics `em/[SN]/uplink` and `em/[SN]/downlink`. Retransmission is not supported in UDP mode, and the cellular radio has a shorter battery estimate (\~5 years) and narrower temperature range (−35 to +70 °C) than the LoRaWAN build.

### History, battery and schedule planning

The EM410-RDL documents **local data storage, retransmission and history queries** — unlike the EM400-UDL. Enable storage and retransmission only after the clock is synchronised, and confirm the server deduplicates replayed records. The history record carries its own Unix timestamp, device temperature and a mutation field as well as the distance, so a replayed record is richer than the periodic uplink.

Battery life is quoted as **about 7 years** on LoRaWAN at a 15-minute collection interval and a 1440-minute (daily) report interval at 25 °C. Raising the report rate, enabling rejoin or confirmed mode, and cold weather all reduce life. The ER34615 cell is not interchangeable with alkaline cells; use the specified Li-SOCl₂ cell.

### Site acceptance checks

1. **Identity.** Photograph the label; record DevEUI, serial number, model/order code, band, antenna variant, hardware and firmware versions.
2. **Configuration.** Record scenario mode, measurement range, tank depth, reporting and collecting intervals, tilt switch state, thresholds and calibration.
3. **Bench decode.** Confirm the basic-information frame and at least one periodic frame decode with the correct units and signedness.
4. **Tilt behaviour.** If the tilt switch is enabled, verify the position channel and that ranging stops beyond 15°.
5. **Alarm paths.** Trip and clear a threshold, a shift and a blind-zone condition if safe, and confirm the frames decode.
6. **History.** Retrieve one record and confirm the timestamp and units.
7. **Radio.** Confirm join, port 85, FCnt, RSSI/SNR and the channel plan.
8. **Seal and hand over.** Confirm O-ring, red-dot alignment, cover marks, cable gland and the finished mounting photograph.

### Troubleshooting

| Symptom                                                        | Likely cause                                                | What to check                                                                          |
| -------------------------------------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| No distance reported                                           | Tilt ≥ 15° with tilt switch on, or target in the blind zone | Check `05 00` position state and the blind-zone channel                                |
| Distance jumps or reads a wall                                 | Beam hitting the tank wall, ladder, agitator or inlet       | Re-aim with the bubble level; keep ≥ 20 cm from the wall; narrow the measurement range |
| Poor accuracy on a real tank                                   | Foam, turbulence, sloping or icy surface                    | Record the surface condition; do not quote the ±2 mm bench figure                      |
| Radar signal strength low                                      | Condensation, ice, dirt, foreign object over the lens       | Clean the lens; check the "common issues" artwork                                      |
| Device appears dead for a day                                  | Default reporting interval is 1440 min                      | Shorten the interval or wake/report locally                                            |
| Battery drains fast                                            | Short intervals, rejoin, confirmed mode, cold               | Review schedule, rejoin and temperature                                                |
| Downlink looks accepted but nothing happens                    | Class A device asleep                                       | Send before a scheduled uplink and read back                                           |
| Blind zone never clears while filling                          | Tank filling into the \~30 cm dead zone                     | Move the level set-point or the mounting height                                        |
| "ATEX" on the product page but no certificate in the datasheet | Marketing image not matched by the approval table           | Request the exact certificate for the ordered part number                              |

### Frequently asked questions

**Is the EM410-RDL really ±2 mm?** Only on a perfectly smooth, flat, solid or still liquid surface, per the datasheet. On turbulent wastewater or foam, expect the echo path to dominate.

**Can it measure through a tank roof?** No. It measures through the opening or boss to the surface; the beam must have a clear path and the sensor must see the liquid or solid surface.

**What is the difference between General, Rainwater Well, Wastewater Well and Tank modes?** Scenario mode changes how the distance is interpreted and which geometry (tank depth) is used. Tank mode measures the liquid surface to the tank bottom and needs the tank depth; the well modes fit well and sump geometry.

**Why did the device stop reporting distance?** Most often the tilt switch: beyond 15° the device stops ranging. Check the position channel, then the blind zone.

**Does it have local history?** Yes — storage, retransmission and `fd6b`/`fd6c` history queries are documented, with a 300-record range limit and a 30–1200 s retrievability interval (default 60 s).

**Is the ATEX image a certification?** No. The datasheet approvals table lists CE and FCC (LoRaWAN) and CE (cellular) only. Request the exact certificate for a hazardous-area installation.

**Can alkaline batteries be used?** No. Use the specified ER34615 Li-SOCl₂ cell.

**What antenna does the EA version use?** An external 50 Ω SMB male antenna supplied with a magnetic mount, screw kit and antenna cable gland.

![Milesight EM410-RDL front view](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-udl-front-small.png)

_The compact radar face is mounted above the target and measures distance without touching the surface. Image: Milesight._ ![Milesight EM410-RDL connector and mounting detail](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-udl-bottom-small.png)

_The enclosure and mounting hardware must keep the antenna and radome clear and correctly oriented. Image: Milesight._ ![EM410-RDL standard radar mode diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-rdl-application-mode-standard-right.png)

_Standard mode defines a measurement path and range appropriate to the configured application. Image: Milesight._ ![EM410-RDL sewage well application mode](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-rdl-application-mode-sewage-well-right.png)

_Radar avoids contact with the liquid, but foam, turbulence and a narrow well still affect the echo. Image: Milesight._ ![EM410-RDL storage tank application mode](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-rdl-application-mode-storage-tank-mode-right.png)

_Tank geometry and the mounting datum determine how a reported distance becomes a usable level. Image: Milesight._ ![EM410-RDL timely alert illustration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em410-rdl/em410-rdl-timely-alert.png)

_Threshold, change and device-status events should be tested with the same payload decoder used in production. Image: Milesight._

### Official downloads and reference conflicts

| Official source              | Link                                                                                   |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| EM41x-RDL product page       | https://www.milesight.com/iot/product/lorawan-sensor/em41x-rdl                         |
| EM41x-RDL datasheet          | https://resource.milesight.com/milesight/iot/document/em41x-rdl-datasheet-en.pdf       |
| EM41x-RDL LoRaWAN user guide | https://resource.milesight.com/milesight/iot/document/em41x-rdl-lora-user-guide-en.pdf |
| Milesight decoder reference  | https://github.com/Milesight-IoT/SensorDecoders                                        |
| Milesight download centre    | https://www.milesight.com/iot/resources/download-center/                               |
| Milesight support portal     | https://support.milesight-iot.com                                                      |

**Documented conflicts and gaps.**

1. **ATEX image versus datasheet approvals.** The product page shows an "EM41x-RDL ATEX certified" image, but the datasheet approvals table lists only CE/FCC (LoRaWAN) and CE (cellular). No ATEX/IECEx certificate number or marking is given. Do not claim hazardous-area certification without the exact certificate.
2. **Document naming.** Datasheet and user guide are published as `em41x-rdl`, covering the EM410/EM411 family, while the workbook row is titled "EM410-RDL". Confirm the exact model.
3. **Workbook SKU missing.** The retailer row carries a price but no SKU, so band, antenna variant and firmware are not established by the spreadsheet.
4. **AppKey generation.** The current guide prints the legacy shared AppKey; confirm the key rule for the exact hardware revision (the EM500 family moved to `DevEUI + DevEUI` for units since Q4 2025).
5. **Accuracy footnote.** The ±2 mm figure is explicitly conditional on a perfectly smooth, flat, solid or still liquid surface; it is not a field guarantee.
6. **Default report interval.** The 1440-minute default is easy to mistake for a dead device; confirm the configured interval before diagnosing a fault.

### LoRaWAN network-server settings that matter

EM410-RDL uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM410-RDL user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM410-RDL is a non-contact radar family with application modes for standard, sewage-well and storage-tank use. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The EM410-RDL is a radar sensor, not an ultrasonic sensor: do not reuse an EM400-UDL or EM500-UDL payload decoder or acoustic installation rule. Its application-mode commands and distance/mutation records are documented separately.

### Commissioning the EM410-RDL without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM400-UDL](milesight-em400-udl-ultrasonic-distance-sensor.md) · [EM500-UDL](milesight-em500-udl-ultrasonic-distance-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
