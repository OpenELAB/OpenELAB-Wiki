---
description: >-
  Milesight TS101 LoRaWAN insertion temperature sensor guide: DS18B20 400 mm
  probe, -30 to 70 C range, 4000 mAh ER18505 battery, 1200-entry storage,
  payload examples, threshold and mutation alarms, cali
keywords:
  - Milesight TS101
  - TS101 insertion temperature sensor
  - TS101 payload
  - TS101 user guide
  - TS101 datasheet
  - TS101 battery life
  - TS101 downlink commands
  - TS101 threshold alarm
  - TS101 mutation alarm
  - TS101 history data
  - Milesight DS18B20
  - grain temperature sensor
  - compost temperature sensor
  - hay temperature monitoring
  - FPort 85
  - LoRaWAN insertion probe
---

# Milesight TS101 LoRaWAN Insertion Temperature Sensor: Payload, Alarms and Battery

{% hint style="info" %}
**The Milesight TS101 is an IP67, IK10 LoRaWAN insertion temperature sensor with a 400 mm 316 stainless-steel DS18B20 probe, a −30…70 °C range, typical ±0.5 °C accuracy and a 4000 mAh ER18505 battery. It stores 1200 records, supports threshold and mutation alarms, retransmission and history retrieval, and reaches up to 10 years at a 1-hour interval and SF7. It is a bulk-material probe for stacks, hay, grain and compost, not an ambient or high-temperature sensor.**
{% endhint %}

### What the TS101 is — and what it is not

The Milesight **TS101** is an all-in-one **LoRaWAN insertion temperature sensor**: a 400 mm stainless-steel DS18B20 probe fixed directly to a round transceiver housing containing the radio, a 4000 mAh ER18505 Li-SOCl₂ battery and NFC configuration electronics. It is built to be pushed into **tobacco or grain stacks, hay, compost piles and similar bulk materials** where an air probe would only measure the surface and a cabled logger would be awkward to protect.

![Milesight TS101 insertion temperature sensor](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ts101/ts101.png)

_The TS101: a 400 mm Ø7 mm stainless-steel DS18B20 insertion probe integrated with a Ø92 mm transceiver and battery housing. Image: Milesight product page._

![TS101 insertion installation](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ts101/ts101-installtion.png)

_The probe is designed for direct insertion into a stack or bulk material; the transceiver remains outside the material and needs radio coverage. Image: Milesight product page._

**What it is not.**

* **Not an ambient room sensor.** The DS18B20 is at the tip of a 400 mm probe and is intended to be inserted. In free air it only reads the air immediately around the tip; for room temperature/humidity use EM300-TH, EM320-TH or an AM-series unit.
* **Not a high-temperature probe.** The full measuring and operating range is **−30…+70 °C**. It is not a kiln, autoclave, oven, pasteuriser or steam-line sensor. For higher temperatures, look to a different probe family with a documented range.
* **Not a submersible water-quality probe.** The datasheet describes insertion into stacks and bulk solids; despite IP67 and a food-grade 316 stainless probe, it is not sold as a dissolved-oxygen, pH, EC or long-term immersion instrument. Confirm chemical compatibility with Milesight before using it in wet, acidic, saline or manure environments.
* **Not an impact logger.** The transceiver is IK10-rated, but the 7 mm probe is not an impact tool. Do not hammer it through stones, frozen material or compacted clinker; drill or form a pilot hole and push gently.
* **Not a multi-point thermometer.** One probe measures one point at its tip. It does not report a temperature profile along the 400 mm length. For a stack or compost windrow profile, install several TS101s at different depths and positions.
* **Not a display sensor.** There is no screen. Configuration and local read-out are by NFC in Milesight ToolBox; the status LED indicates operation.
* **Not a device with a replaceable external probe.** The probe is integrated with the transceiver. A damaged probe is a sensor replacement, not a plug-in probe swap (unlike the TS201/TS30x families).
* **Not a high-frequency logger.** The default report interval is 60 minutes and the configured range is 1–1080 minutes. It stores 1200 history entries, but it is not a continuous laboratory data-acquisition instrument.

### Order code, box contents and intended applications

| Item              | Detail                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Retailer SKU      | `MIL-TS101-868M`, **€71.28** (IoT-Shop, workbook snapshot 18 December 2026); confirm VAT and band                                                 |
| Box contents      | TS101 with integrated 400 mm probe, battery, mounting accessories and quick guide as shipped; check the packing list against the seller's listing |
| Radio             | LoRaWAN 1.0.2/1.0.3, OTAA/ABP, **Class A**, FPort 85, AppEUI `24E124C0002A0001`                                                                   |
| Bands             | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4; confirm the order suffix                                                       |
| Transmit power    | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                                                           |
| Sensitivity       | −137 dBm at 300 bps                                                                                                                               |
| Configuration     | NFC via Milesight ToolBox; downlink commands on FPort 85                                                                                          |
| Local controls    | Internal power button; NFC; status LED                                                                                                            |
| Advanced features | 1200-entry storage, retransmission, retrievability, abrupt-change alarm                                                                           |
| Approvals         | CE, FCC, RoHS                                                                                                                                     |

The retail listing is a **EU868-class price**, not a universal SKU. The TS101's band list includes CN470 and the 470 MHz variant uses a different transmit power (19 dBm). If the order code has no band, stop and confirm it in writing before purchase.

**Where it earns its place.** Tobacco and grain warehousing: insert at several depths to find hot spots in stored leaf or grain. Hay and forage: monitor the centre of a bale or stack where microbial heating starts. Compost: track temperature through the windrow profile. Other bulk materials are suitable only if the material is soft enough to accept the probe, the temperature stays within −30…70 °C, and the chemistry is compatible with 316 stainless steel and the ABS+PC housing.

### Specifications, materials and environmental limits

| Parameter                 | TS101 figure                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| Sensor element            | DS18B20 digital temperature sensor, integrated in the probe tip                                        |
| Measuring range           | −30…+70 °C                                                                                             |
| Accuracy                  | Typ. ±0.5 °C (datasheet); confirm the calibration point for the application                            |
| Resolution                | 0.1 °C                                                                                                 |
| Transceiver housing       | ABS + PC, food-grade, phosphine-corrosion resistant, white                                             |
| Probe                     | 316 stainless steel, food-grade, phosphine-corrosion resistant, silver-grey                            |
| Ingress protection        | IP67                                                                                                   |
| Impact protection         | IK10 on the transceiver                                                                                |
| Operating temperature     | −30…+70 °C                                                                                             |
| Operating humidity        | 0…95 % RH non-condensing                                                                               |
| Transceiver dimensions    | Ø92 × 92 × 26 mm                                                                                       |
| Probe dimensions          | Ø7 × 400 mm                                                                                            |
| Battery                   | 1 × 4000 mAh ER18505 Li-SOCl₂, replaceable                                                             |
| Battery life (1 h, 25 °C) | Up to 10 years at SF7 on EU868 and US915; about 4.8 years at SF10 EU868; about 5.5 years at SF10 US915 |
| Local storage             | 1200 entries; data storage and retransmission configurable                                             |
| Wake-up method            | LoRaWAN Class A uplinks; NFC for setup; internal power button                                          |

**IP67 and IK10 are not a licence to abuse the probe.** The ratings are stated for the product; the probe is still a slender tube that can bend or snap at the housing joint. Insert it along its axis, not sideways. If the stack is crusted or contains stones, make a pilot hole slightly smaller than the probe and push it in by hand or with a gentle guided tool. Do not use the transceiver as a hammer handle.

**Accuracy is typical, not a certified metrology statement.** ±0.5 °C is a typical DS18B20 figure. The TS101 does not carry EN12830 in the datasheet, unlike the TS201/EM320-TH; for a regulated cold-chain or pharmaceutical application, use a probe with the required certification and a validated calibration plan. For bulk-temperature trend detection and hot-spot alarms, the TS101's accuracy is appropriate.

### Installation, depth and radio coverage

The TS101 has two installation problems to solve at once: the probe must reach the material at the measurement point, and the radio must escape the stack or building.

**Choosing the depth.** A 400 mm probe gives a 400 mm insertion length. For a bale or bag, push it into the centre. For a grain or tobacco stack, install several units at different heights and horizontal positions; the hottest region is often in the middle and can migrate. Mark each position on a plan and record the insertion depth, because a temperature without a known location is not actionable. Leave the transceiver outside the material or in a shallow recess so it is not buried under tons of grain.

**Making the entry.** Choose a location away from forklift traffic and augers. A pilot hole made with a clean wooden or plastic rod is preferable to a metal drill if the material is loose. In compacted material, use a 6–7 mm rod to create a path, then insert the probe straight. Do not bend the probe to follow a curved path. Ensure the tip reaches the intended depth and that the housing is supported so the probe does not carry the full weight of a hanging cable or a falling bag.

**Radio path.** Bulk grain, water and metal structures absorb 470–915 MHz energy. A transceiver 0.5 m below the surface may not reach a gateway on the far side of the warehouse. Keep the housing in the headspace above the material, point the gateway toward the stack, and survey RSSI/SNR at each insertion point. If the building has a metal roof or many rack aisles, add a gateway or use a shorter SF before increasing battery cost.

**Environmental checks.** Condensation on the housing is normal in a cool warehouse but the TS101 is rated to 95 % RH non-condensing. Avoid direct water jets and wash-down. A food-grade housing is not the same as a clean-in-place rating. Protect the transceiver from repeated impact by pallets or machinery; IK10 is a transient rating, not a guarantee against a forklift.

**Battery replacement.** The battery is replaceable, but opening the housing in a dusty or wet environment risks compromising the seal. Replace with a fresh ER18505 Li-SOCl₂ cell only; alkaline cells are not supported by the product family's design and can give wrong voltage curves and leakage. Re-seal and recheck IP67 after service. Record the replacement date and battery lot.

### Commissioning and first data

The TS101 is configured over NFC, with the same ToolBox workflow as the rest of the Milesight range. The shared commissioning steps are in the later section of this page; the TS101-specific points are:

1. **Record the identity and band.** Note the DevEUI, model, hardware/software version and band. The datasheet's supported-frequency list is broad, so the label is the authority for the unit in hand.
2. **Set NFC and LoRaWAN parameters.** AppEUI `24E124C0002A0001`, FPort 85, correct regional plan and channel mask. For OTAA, use the date-appropriate AppKey: since Q4 2025 it is **DevEUI + DevEUI**; earlier units used `5572404C696E6B4C6F52613230313823`.
3. **Sync time before enabling storage.** The user guide explicitly requires a correct device time for history records to carry the right timestamps. ToolBox can sync time over NFC; a LoRaWAN 1.0.3 server can supply DeviceTime if the device is set to that version. The time zone is configured separately with `ff 17`.
4. **Set reporting, collection and alarms as one policy.** The default report interval is 60 min; collection interval default is 10 min. A 10 min collection interval with a 60 min report interval saves radio energy but still evaluates temperature changes locally, depending on firmware and alarm settings. Set temperature threshold and mutation values deliberately.
5. **Enable storage/retransmission before relying on history.** `ff 68 01` enables storage, `ff 69 01` enables retransmission, and `ff 6a` sets the retransmission interval. Retransmission only works when storage is enabled, and it increases uplinks and reduces battery life.
6. **Install, insert and test the radio path.** Join on the bench or at the transceiver's final height, then walk the probe to its target. Run a manual collection with the power button or wait for the next report; confirm a fresh frame and good RSSI/SNR. A bench join with the probe in a warm office says nothing about the stack RF path.
7. **Trigger one alarm safely.** Configure a threshold just outside the current temperature so a gentle warm-hand hold or a documented reference bath triggers it; confirm the alarm frame, the retrigger behaviour and the dismiss/clearing logic on the server. Restore the production threshold and read it back.

![TS101 NFC configuration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ts101/ts101-nfc.png)

_NFC configuration is used to set LoRaWAN parameters, intervals, storage and thresholds without opening the sealed housing. Image: Milesight product page._

### Uplink payload format

All TS101 uplinks use the standard Milesight **Channel + Type + Data** layout. Multi-byte values are little-endian. The application port is 85. A basic-information frame is sent after joining; periodic, alarm and historical frames follow.

#### Basic information

Example from the guide: `ff0bff ff0101 ff166732d07453450005 ff090100 ff0a0101 ff0f00`.

| Bytes                           | Meaning          | Decode             |
| ------------------------------- | ---------------- | ------------------ |
| `ff 0b ff`                      | Power on         | Device is on       |
| `ff 01 01`                      | Protocol version | V1                 |
| `ff 16 67 32 d0 74 53 45 00 05` | Serial number    | `6732d07453450005` |
| `ff 09 01 00`                   | Hardware version | V1.0               |
| `ff 0a 01 01`                   | Software version | V1.1               |
| `ff 0f 00`                      | Device type      | Class A            |

The serial number is eight bytes, not a decimal string. `ff 16` must be consumed as eight bytes before parsing the next channel. This is a frequent decoder bug: reading the serial as a variable-length field shifts `ff 09` and everything after it.

#### Periodic report

Example: `017564 0367f900`.

| Bytes         | Meaning       | Decode                           |
| ------------- | ------------- | -------------------------------- |
| `01 75 64`    | Battery level | 0x64 = 100 %                     |
| `03 67 f9 00` | Temperature   | 0x00f9 = 249 × 0.1 = **24.9 °C** |

`03 67` is a **signed** INT16 divided by 10. A negative temperature such as −5.0 °C is sent as two's complement, not as a sign-and-magnitude byte. A decoder that uses unsigned arithmetic will show 6553.1 °C. Battery level is a percentage, not a voltage; treat it as an estimate, especially near end of life or at cold temperature.

#### Alarms

| Frame                   | Example                | Meaning                                                                                                         |
| ----------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------- |
| Threshold alarm `83 67` | `83 67 52 01 01`       | Temperature `0x0152 = 338 × 0.1 = 33.8 °C`; final `01` = threshold alarm                                        |
| Mutation alarm `93 d7`  | `93 d7 4e 01 c6 02 02` | Temperature `0x014e = 334 × 0.1 = 33.4 °C`; mutation `0x02c6 = 710 / 100 = 7.1 °C`; final `02` = mutation alarm |

The mutation alarm uses **two different scaling factors**: the current temperature is INT16/10, while the temperature change is INT16/100. Decoding both as /10 gives a mutation of 71 °C, which is ten times too large. The guide defines mutation as `|current − last|`; it is an absolute difference, so a rapid cooling event can trigger it as well as heating.

The threshold alarm has a documented retrigger rule: when the temperature threshold is triggered, the device uploads immediately, and it sends the threshold alarm again only when the threshold is **re-triggered** after clearing. That is why a dashboard must implement its own latched state; you will not get a continuous stream of 30 alarm frames while the temperature sits above the limit. The mutation alarm is likewise event-driven.

#### Historical and retransmitted data

Example: `20 ce 0d 75 5b 63 04 01`.

| Bytes         | Meaning                | Decode                                            |
| ------------- | ---------------------- | ------------------------------------------------- |
| `20 ce`       | Historical data record | 6-byte record                                     |
| `0d 75 5b 63` | Unix timestamp         | `0x635b750d = 1666938125 s` (28 October 2022 UTC) |
| `04 01`       | Temperature            | `0x0104 = 260 × 0.1 = 26.0 °C`                    |

The timestamp is what distinguishes a retransmitted record from a live periodic reading. Store it alongside the value; if you drop it and use receipt time, a network outage will appear as a long block of identical “now” readings and destroy the temperature history. The network server's uplink time and the device timestamp can differ if the clock was never synced.

### Downlink command reference

All commands are sent on FPort 85. The TS101 uses the `ff` configuration channel and the `fd`/`fc` history pair. Downlinks are Class A: the device receives the command in its receive window after an uplink, so schedule them when the device is reporting.

#### General configuration

| Function                | Command       | Format / example                                                                         |
| ----------------------- | ------------- | ---------------------------------------------------------------------------------------- |
| Reboot                  | `ff 10 ff`    | Reboots without wiping configuration                                                     |
| Report interval         | `ff 03` + 2 B | UINT16 seconds. `ff 03 b0 04` → 0x04b0 = 1200 s = 20 min. Range 1–1080 min (60–64800 s). |
| Collect interval        | `ff 02` + 2 B | UINT16 seconds; default 10 min                                                           |
| UTC time zone           | `ff 17` + 2 B | INT16/10 hours. `ff 17 ec ff` → −20/10 = −2 h.                                           |
| Data storage            | `ff 68` + 1   | `00` disable, `01` enable                                                                |
| Data retransmission     | `ff 69` + 1   | `00` disable, `01` enable; only effective when storage is enabled                        |
| Retransmission interval | `ff 6a` + 3 B | Byte 1 `00` for retransmission; bytes 2–3 UINT16 seconds, 30–1200, default 600           |
| Retrievability interval | `ff 6a` + 3 B | Byte 1 `01` for history upload; bytes 2–3 UINT16 seconds, 30–1200, default 60            |
| Temperature calibration | `ff ab` + 3 B | Byte 1 `00` disable / `01` enable; bytes 2–3 INT16/10 °C. `ff ab 01 fd ff` → −0.3 °C     |
| Threshold configuration | `ff 06` + 9 B | CTRL + min + max + four reserved bytes; see below                                        |

The two uses of `ff 6a` are distinguished by the **first data byte** (`00` retransmission, `01` retrievability). Sending the wrong subcommand sets the wrong interval; verify the reply/read-back. The time-zone command uses **tenths of an hour** (`INT16/10`), unlike the `INT16/60` minute encoding used on several newer Milesight devices. `ff 17 ec ff` is −2 hours, not −2/10 minute.

#### Threshold configuration (`ff 06`)

The 9-byte payload is `CTRL + Min(2 B) + Max(2 B) + 00000000(4 B)`. The control byte is decoded as:

* Bits 0–2: condition — `000` disable, `001` below, `010` above, `011` within, `100` below-or-above.
* Bits 3–5: target — `001` temperature threshold, `010` temperature mutation threshold.
* Bit 6: `1` enable alarm, `0` disable.
* Bit 7: reserved.

Examples:

* `ff 06 ca 00 00 2c 01 00 00 00 00` → CTRL `0xca` = enable, temperature threshold, above; max `0x012c = 300 / 10 = 30 °C`. This reports above 30 °C.
* `ff 06 10 00 00 32 00 00 00 00 00` → CTRL `0x10` = mutation target, above, alarm disabled; max `0x0032 = 50 / 10 = 5.0 °C` in the guide's example. The example is demonstrating the encoding and leaves the alarm disabled; for a live mutation alarm set bit 6.

The threshold value is stored in the selected temperature unit on the ToolBox side, while the uplink report is fixed in °C. If a unit has been switched to °F, re-enter the thresholds in the correct unit and confirm the decoded alarm against a reference. Do not copy a Celsius command into a Fahrenheit-configured device.

#### History enquiry

| Function                | Command       | Format                                      |
| ----------------------- | ------------- | ------------------------------------------- |
| Data at one time point  | `fd 6b` + 4 B | Unix timestamp, seconds                     |
| Data in a time range    | `fd 6c` + 8 B | Start timestamp 4 B + end timestamp 4 B     |
| Stop query              | `fd 6d ff`    | Stops the history upload                    |
| Retrievability interval | `ff 6a` + 3 B | Byte 1 `01`; interval 30–1200 s, default 60 |

The reply is `fc 6b` or `fc 6c` with status `00` success, `01` invalid time/range, `02` no data. A successful enquiry is followed by history records (`20 ce`) at the retrievability interval, up to **300 records per range**. For a point enquiry, the guide says the device returns the record closest to the requested time within the reporting interval — for example, at a 10-minute report interval a 17:00 query searches 16:50–17:10. This tolerance is why a point query can return a timestamp that is not exactly on the hour.

### Storage, retransmission and clock behaviour

The TS101 can store up to **1200 entries** locally. Storage is disabled or enabled with `ff 68`; retransmission with `ff 69`. The user guide gives four operational rules that matter in the field:

1. Retransmission only takes effect when data storage is enabled.
2. The device records a “data lost” time point when it detects the network is deactivated via Rejoin Mode, and retransmits after reconnecting.
3. If the device reboots before retransmission finishes, it sends the retransmission data again after rejoining.
4. Retransmission raises uplink frequency and shortens battery life.

Stored records use the `20 ce` frame with a device timestamp. ToolBox can export stored data as CSV to the phone, but only the **last 14 days** at most. That is a local convenience, not a replacement for server-side time-series storage. If the network server is the system of record, enable retransmission and size the retention for outage bursts; if the audit requires complete history, export regularly and keep the raw uplinks.

**Clock.** Sync the device time in ToolBox before enabling storage. A unit whose clock is wrong stores plausible-looking values against the wrong dates. A LoRaWAN 1.0.3 network server that supports DeviceTime can sync time automatically via a MAC command; the time zone still has to be set. After a battery replacement or factory reset, recheck the clock, time zone and history timestamps before trusting a compliance export.

**Alarm retriggering.** Because the threshold alarm is retriggered only after clearing, a server that simply counts `83 67` frames will under-count a long excursion. Track the first alarm, the clear or normal condition, and any subsequent alarm. If the site needs a continuous alarm state, compute it from the periodic temperature and the configured threshold, or use the `20 ce` status/normal context where available.

### Battery life, power budget and replacement

The TS101 is powered by one **4000 mAh ER18505 Li-SOCl₂** cell. The datasheet's headline is **up to 10 years** at a **1-hour report interval and 25 °C**, using SF7 on EU868 and US915. At SF10 the same conditions give about **4.8 years on EU868** and **5.5 years on US915**. Those are laboratory figures, not a guaranteed service life.

The dominant variables are:

* **Spreading factor and range.** Every extra SF step increases time on air; SF10 roughly halves life compared with SF7 in the datasheet. A difficult stack RF path can therefore cost years of battery.
* **Report and collection interval.** A 1-hour report is the headline condition. One-minute reporting or frequent retransmission increases radio energy sharply. Collection interval also consumes sensor power, though less than the radio.
* **Temperature.** Li-SOCl₂ cells have poor pulse capability at deep cold. The −30 °C operating limit is a survival/functional limit, not a promise of the 10-year life. A battery at −25 °C may show a lower voltage and passivate; a site that needs frequent transmissions in a freezer should use a different power design.
* **Retransmission after outages.** A long gateway outage followed by replay at SF10 is an energy spike. Limit the number of retransmission attempts or the history range you query.
* **Alarm traffic.** The device sends immediately on a threshold trigger and on retrigger; repeated excursions consume extra uplinks.

For a site estimate, start from the datasheet curve, multiply by the ratio of report intervals, and apply a conservative factor for SF and temperature. Do not present a 10-year lab figure as a warranty. At year 5–7, check battery percentage trends and plan a replacement window before the cell fails in winter. Replace with a new ER18505 Li-SOCl₂ cell, not an alkaline cell, and restore the time/storage settings after service.

### Deployment examples

**Tobacco warehouse.** Insert several TS101s at 0.5–2 m depths in the stack, keep the transceivers in the headspace above the leaf, and map each DevEUI to a rack coordinate. Set a temperature threshold at the site's safe limit and a mutation threshold to catch a sudden heating front. The warehouse temperature itself can be below −30 °C in winter only if the site is a freezer; for normal tobacco storage the probe range is ample. Watch condensation in humid seasons and keep the housing out of wash-down.

**Grain silo or flat store.** Grain is a poor RF medium and a 400 mm probe only samples one point. Use a grid, not one sensor in the centre, and survey RF at each point. Set a threshold based on grain type and moisture, and log the daily trend. Do not insert the probe through a metal auger or a stone; a bent probe is not repairable. Use the internal power button to take a manual reading during inspection, but do not rely on manual readings as the only data source.

**Hay and forage.** A hay bale can heat rapidly if it is too wet. Insert one or more probes into the centre or the suspected wet zone, set a low mutation threshold, and alert on both absolute and rate-of-rise. The probe is thin; a bale that is dense or contains stems may deflect it. Use a guide and keep the transceiver outside the bale. If the site uses moisture probes too, pair temperature with moisture rather than treating temperature alone as proof of spoilage.

**Compost windrow.** Compost naturally reaches 55–70 °C, close to the TS101's upper limit. Temperature is expected to rise, so a low threshold will alarm constantly. Set the threshold near the process limit (or for a specific pathogen reduction protocol) and use the mutation rate for turning/aeration events. The 400 mm probe reaches only part of a windrow; for a profile, install several at different depths or use the probe at the core. Confirm the 70 °C limit before using it in a thermophilic phase.

**Not suitable:** ambient office temperature, fuel tanks, ovens, kilns, steam lines, deep freezers below −30 °C, high-pressure or corrosive chemical vessels, or places where a probe break could contaminate food. For those, select a sensor with the correct range, wetted-material rating and certification.

### Acceptance-test checklist

* [ ] Label DevEUI, SKU/band, hardware/software version and insertion location recorded.
* [ ] Radio parameters (OTAA/ABP, AppEUI, AppKey, FPort 85, channel mask) match the server.
* [ ] Decoder parses `ff 16` as 8 bytes and `03 67` as signed INT16/10.
* [ ] Clock synced, time zone set, storage enabled, retransmission policy agreed.
* [ ] Report interval and collection interval read back from the device.
* [ ] One above-threshold alarm and one mutation alarm tested; retrigger and clear confirmed in the server.
* [ ] History query `fd 6b` and `fd 6c` returns records with the correct timestamp and no more than 300 per range.
* [ ] Probe inserted straight to the planned depth; no bend at the housing; transceiver supported.
* [ ] RSSI/SNR checked at the final insertion position, not just on the bench.
* [ ] Battery percentage and firmware recorded; replacement interval and calibration method documented.

### Troubleshooting table

| Symptom                                              | Likely cause                                                       | Check / fix                                                                                                             |
| ---------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Join succeeds but temperature decodes as 6553 °C     | Signed/unsigned error                                              | Decode `03 67` as signed INT16, then divide by 10. Test with a negative-temperature vector.                             |
| Decoder loses all fields after the basic-info serial | `ff 16` read as variable length                                    | Consume exactly 8 bytes; keep a known basic-info frame as a unit test.                                                  |
| Temperature looks 10× too high or low                | Scaling applied twice, or alarm mutation confused with temperature | Periodic `03 67` and alarm `83 67` are /10; mutation value in `93 d7` is /100.                                          |
| Alarm never repeats while temperature stays high     | Threshold alarm is retriggered only after clearing                 | Compute state from periodic data or configure server-side hysteresis; do not count frames as duration.                  |
| Server shows no historical records                   | Storage disabled, clock wrong, or query range invalid              | Enable `ff 68 01`, sync time, check `fc 6b/6c` reply (`01` invalid, `02` no data), respect 300-record cap.              |
| History timestamps are all today                     | Device clock not synced; server used receipt time                  | Sync in ToolBox, set time zone, preserve the `20 ce` timestamp in storage.                                              |
| Retransmission never occurs                          | `ff 69` enabled but storage disabled, or device cannot rejoin      | Enable storage first; check gateway coverage and Rejoin Mode. Confirm `ff 6a` byte 1 `00`.                              |
| Report interval barely changes                       | `ff 03` is seconds, not minutes                                    | Send seconds, e.g. 1200 for 20 min; read back the setting.                                                              |
| Probe reads warm/cool slowly                         | Thermal mass of the stack and probe                                | Wait for stabilisation; use a pilot hole with good contact; do not expect a rapid air-like response.                    |
| Probe bends or breaks                                | Inserted off-axis into hard material                               | Use a pilot hole, push straight, never use the housing as a lever. Replace the unit.                                    |
| No radio from deep in the stack                      | Material attenuation and buried antenna                            | Keep the transceiver in the headspace; add a gateway; improve SF only after checking link budget and battery.           |
| Battery dies early in winter                         | Li-SOCl₂ cold performance, SF10, frequent reports                  | Compare against the SF/interval curve, reduce report frequency, use a warmer mounting or a different power design.      |
| History export only shows two weeks                  | ToolBox export limit                                               | Export regularly or use server-side retention; the 14-day cap is a ToolBox limit, not the device's 1200-entry capacity. |

### Frequently asked questions

**Can the TS101 measure air temperature in a room?** Technically it reads the air at the probe tip, but it is an insertion sensor with no humidity channel and a 400 mm rigid probe. For room monitoring, an EM/AM ambient sensor is cheaper to mount, more accurate for the application and easier to calibrate.

**Can I put it in a freezer below −30 °C?** No. The operating and measuring range is −30…+70 °C. A unit at −40 °C is outside specification, and the Li-SOCl₂ cell will not deliver its rated life.

**Can it measure compost at 65 °C?** Yes, within the 70 °C limit, but compost is a high-temperature, humid, biologically active environment. Keep the transceiver outside the pile, watch for condensation and do not treat the typical ±0.5 °C as a certified process measurement. If the windrow goes above 70 °C, the TS101 is out of range.

**Is the probe replaceable?** The battery is replaceable; the probe is integrated. For a detachable external probe, choose TS201 or the TS30x family (subject to their own ranges and certifications).

**How many history records can it hold?** 1200. A history query returns at most 300 records per range enquiry. Retransmission only works when storage is enabled.

**What is the difference between report interval and collection interval?** Collection interval sets how often the temperature is sampled and evaluated; report interval sets how often the current value is transmitted. Local alarms can act on collection without waiting for the report, but the server sees only the uplinks. Confirm the exact firmware behaviour when choosing a slow report interval.

**Does it support D2D?** No D2D is listed for the TS101. Use the network server or a controller for actions.

**What is the default AppKey?** Since Q4 2025, **DevEUI + DevEUI**; earlier devices use `5572404C696E6B4C6F52613230313823`. AppEUI is `24E124C0002A0001`, port 85.

**Can it be washed down?** It is IP67, but the datasheet positions it for insertion in stacks, not hose-down or immersion. Clean the housing with a damp cloth and avoid jets, solvents and high-pressure steam.

### Downloads and official references

| Resource             | Purpose                                                    | Link                                                                            |
| -------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------- |
| TS101 datasheet      | Range, accuracy, battery life, dimensions, approvals       | `https://resource.milesight.com/milesight/iot/document/ts101-datasheet-en.pdf`  |
| TS101 user guide     | NFC, LoRaWAN, payload, downlinks, history                  | `https://resource.milesight.com/milesight/iot/document/ts101-user-guide-en.pdf` |
| Product page         | Features and images                                        | `https://www.milesight.com/iot/product/lorawan-sensor/ts101`                    |
| Sensor decoders      | Reference decoders (validate against this guide's vectors) | `https://github.com/Milesight-IoT/SensorDecoders`                               |
| Download centre      | Firmware and current revisions                             | `https://www.milesight.com/iot/resources/download-center/`                      |
| Documentation centre | Datasheets and manuals                                     | `https://www.milesight.com/products/docs/en/`                                   |
| Support portal       | Technical support                                          | `https://support.milesight-iot.com`                                             |

### Source notes and conflicts

This page was written from the **TS101 datasheet** and **TS101 user guide**, the Milesight product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026. No TS101 hardware was tested.

1. **Range versus application.** The probe is rated to 70 °C, so compost can approach the limit; do not present it as a high-temperature probe.
2. **Battery life is conditional.** 10 years is SF7 at a 1-hour interval and 25 °C on EU868/US915; SF10 cuts the figure to about 4.8 years (EU868) or 5.5 years (US915).
3. **Retailer band.** `MIL-TS101-868M` is the EU868-class listing; the family also supports CN470 and other bands with a different transmit power. Confirm the suffix.
4. **ToolBox export cap.** Only the last 14 days can be exported via ToolBox, even though the device stores 1200 entries. Use server retention for longer history.
5. **Two `ff 6a` functions.** Byte 1 selects retransmission (`00`) or retrievability (`01`); interval units and defaults differ. Verify the read-back.
6. **Time-zone scaling.** `ff 17` uses INT16/10, not INT16/60. A copied newer-Milesight time-zone command will be wrong.
7. **Alarm retriggering.** The threshold alarm is retriggered only after clearing; a dashboard cannot infer duration from the number of alarm frames.
8. **No D2D and no humidity.** The TS101 is a single-point insertion temperature device.
9. **Not a certified cold-chain logger.** The datasheet does not carry EN12830; if that certification is required, choose a suitable probe family.

### Commissioning the TS101 without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every TS101 revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. The TS101 uses ff 17 time zone at INT16/10, two different ff 6a interval modes, and a 93 d7 mutation value scaled by 100 while the temperature is scaled by 10. A photo of the installed position, the NFC password owner and the replacement date complete the asset record. The workbook lists MIL-TS101-868M at EUR 71.28. The family supports CN470 and other bands; battery life drops to about 4.8 years at SF10 EU868 and ToolBox exports only the last 14 days.

### LoRaWAN network-server settings that matter

The TS101 is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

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

**Related OpenELAB guides:** [Milesight hub](./) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [TS301 / TS302](milesight-ts301-ts302-temperature-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [AM102 / AM102L](milesight-am102-am102l-indoor-iaq-sensor.md) · [AM103 / AM103L](milesight-am103-am103l-co2-iaq-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
