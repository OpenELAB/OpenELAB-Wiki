---
description: >-
  Milesight EM300-SLD LoRaWAN spot water-leak sensor guide: stainless-steel
  probe installation, 5 mm versus 2.4 cm trigger conflict, temperature and
  humidity channels, 2,800-record history, payload exam
keywords:
  - Milesight EM300-SLD
  - EM300-SLD datasheet
  - EM300-SLD user guide
  - EM300-SLD payload
  - spot leak sensor
  - LoRaWAN water leak sensor
  - stainless steel leak probe
  - EM300-SLD installation
  - EM300-SLD downlink commands
  - EM300-SLD battery life
  - EM300-SLD history data
  - water leakage alarm
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - basement flood detection
  - Milesight D2D
---

# Milesight EM300-SLD LoRaWAN Spot Leak Sensor: Probe Installation, Payload, Alarms and Battery

{% hint style="info" %}
**The Milesight EM300-SLD is a Class A LoRaWAN spot leak sensor with a small stainless-steel 316 two-pin probe, temperature and humidity sensors, 2,800 history records and Milesight D2D. The probe detects conductive liquid at the point where it is installed, not along a route or across a floor. Milesight’s datasheet says the trigger is a 5 mm liquid level, while the user guide says water must touch both pins over a soaking length greater than 2.4 cm; plan the mounting and acceptance test around the user-guide behaviour and verify the actual unit.**
{% endhint %}

### What the EM300-SLD is — and what it is not

The **Milesight EM300-SLD** is the point-detection member of the EM300 leak family. A small **stainless-steel 316 probe** with two exposed metal pins sits at the end of a **1.5 m cable** and is connected to an IP67 transceiver containing temperature and humidity sensors, a 4000 mAh ER18505 Li-SOCl₂ battery, NFC and LoRaWAN electronics. When conductive liquid bridges the two pins, the device reports `05 00 01`; when they are dry, the periodic leak channel is `05 00 00`.

A spot probe is the right instrument when the water will arrive at a known low point: a drain pan under a pump, a floor drain, the corner of a plant room, a pipe joint, a drip tray, a basement sump or a condensate tray. It is the wrong instrument when water can appear anywhere along a three-metre wall or under a large appliance. The EM300-ZLD sensing cable covers a route; the EM300-MLD printed membrane covers an area. SLD answers one local question: **are both pins wet now?**

The environmental channels are useful in the same room as the asset: temperature, humidity, leak state, battery and history travel over FPort 85. They are not a substitute for a calibrated room sensor, and the probe placement is determined by the leak risk rather than by air-flow conditions. A probe in a hot pipe trench may report a plausible temperature while telling you very little about the room.

**What it is not.**

* **Not a flood-area sensor.** A puddle three centimetres away from the probe may never touch both pins. Put the probe where water will collect and form a depth, not at the highest point of the leak.
* **Not a zone cable.** It cannot tell where along a pipe or floor the water appeared; it reports only the state at the probe.
* **Not a non-conductive liquid detector.** The operating principle is conductivity. Oils, fuels, many solvents, deionised water and non-conductive chemicals may not trigger it.
* **Not a corrosion-proof immersion instrument.** The pins are stainless steel 316, but the probe body, cable and connector still need sensible placement. Do not leave the connector underwater or expose it to aggressive chemicals without confirmation.
* **Not a direct valve controller.** It can raise a LoRaWAN alarm or send a two-byte Milesight D2D command to an agent, but it does not switch mains loads itself.
* **Not guaranteed to alarm on a single droplet.** The manual’s trigger wording involves both pins and a soaking path; a thin splash that wets only one pin may not latch.

### Order codes, box contents and accessories

| Item               | Documented detail                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Model              | Milesight EM300-SLD spot leak detection sensor with embedded temperature and humidity                                                          |
| Retailer SKU       | `MIL-EM300-SLD`; workbook price **€77.23 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                                     |
| Frequency variants | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; confirm the actual band on the label                                    |
| Packing list       | 1 × EM300-SLD device; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card; 1 × 3M double-sided tape; 1 × mounting screw |
| Probe              | Two-pin spot probe, stainless steel 316, white; **1.5 m cable**, customizable                                                                  |
| Transceiver        | 105.6 × 85.3 × 27 mm; ABS + PC flame-retardant housing, white; IP67                                                                            |
| Installation       | Transceiver: wall screw, 3M tape or cable ties. Probe: wall screw or 3M tape                                                                   |
| Configuration      | NFC via Milesight ToolBox; FPort 85 downlinks                                                                                                  |
| Battery            | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh version optional                                                                                       |
| Manufacturer page  | SLD and ZLD share the live Milesight **em300-sld-zld** product page; there is no separate standalone SLD page to cite                          |

The packing list includes only **one** 3M tape and **one** probe mounting screw in addition to the transceiver wall kit. Check that the kit has the correct probe lead length and connector before planning a concealed route. The 1.5 m cable is customizable from the factory, but extending it in the field with a random splice can affect the high-impedance leak input and is not a documented accessory.

### Specifications

| Parameter              | EM300-SLD figure                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Wireless technology    | LoRaWAN 1.0.2 / 1.0.3 and Milesight D2D; internal antenna                                                                            |
| LoRaWAN class          | Class A, OTAA or ABP; confirmed mode may retry once if no ACK                                                                        |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                                       |
| Tx power               | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                                              |
| Receiver sensitivity   | −137 dBm at 300 bps                                                                                                                  |
| Leakage detection      | Conductive liquid; two exposed metal pins in a stainless-steel 316 probe                                                             |
| Datasheet trigger      | **When liquid level reaches 5 mm**                                                                                                   |
| User-guide trigger     | **Water touches both metal pins at the same time; soaking water length > 2.4 cm**                                                    |
| Probe cable            | **1.5 m**, customizable                                                                                                              |
| Temperature            | −30…+70 °C; ±0.3 °C from 0…+70 °C, ±0.6 °C from −30…0 °C; 0.1 °C resolution                                                          |
| Humidity               | 0–100 % RH; ±3 % RH from 10–90 %, ±5 % RH outside that span; 0.5 % RH resolution                                                     |
| Local storage          | **2,800 history entries**; retransmission and retrievability supported                                                               |
| Alarms                 | Temperature threshold; water leakage; low battery; D2D controller                                                                    |
| D2D                    | Controller; default key is the legacy Milesight ASCII key; temperature and leak events                                               |
| Power                  | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh option listed                                                                                |
| Datasheet battery life | **>10 years at SF7**; **5.6 years at SF10 EU868**; **4.1 years at SF10 US915**, at 10-minute interval plus 24 triggers/day and 25 °C |
| Operating environment  | −30…+70 °C; 0–100 % RH non-condensing                                                                                                |
| Enclosure              | Transceiver IP67; ABS + PC flame-retardant, white; probe stainless steel 316                                                         |
| Approvals              | CE, FCC, ISED, RCM, Telec, ICASA; RoHS                                                                                               |
| Dimensions             | Transceiver 105.6 × 85.3 × 27 mm; probe dimensions shown in the user-guide drawing                                                   |

The two trigger descriptions need to be handled honestly. A **5 mm depth** in the datasheet is a simple installation rule for a level in a pan; the **>2.4 cm soaking length** in the user guide is a more specific condition for water bridging the pins along the probe. A shallow film may read wet on a bench cloth and fail in a barely wet tray. The acceptance test should reproduce the real expected water depth, not just touch one pin with a damp finger.

![Milesight EM300-SLD stainless-steel spot leak probe](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-probe-tyoe-front-small.png)

_The SLD uses a small two-pin stainless-steel 316 probe on a 1.5 m lead. Water must bridge the exposed pins; the probe is a point detector, not a cable or area membrane. Image: Milesight._

![EM300-SLD probe and transceiver relationship](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-probe-tyoe.png)

_Mount the transceiver above the likely water line and place the probe in the low point where liquid will collect. Keep the cable strain-relieved and the pins clear of metal objects. Image: Milesight._

![SLD point probe versus ZLD sensing cable](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-types.jpg)

_Milesight’s leak-family comparison: the SLD probe answers “is water here?”, while the ZLD cable covers a zone and does not pinpoint the leak along the cable. Image: Milesight._

![EM300-SLD probe installation in a drain pan or low point](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-installation.png)

_The two pins should point toward the place where water accumulates. A smooth, clean surface and a stable probe position produce a more repeatable alarm than a loose probe lying at an angle. Image: Milesight._

![EM300-SLD integrated temperature and humidity and alarm functions](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-alarms.jpg)

_The SLD reports leak state, temperature on `03 67` and humidity on `04 68`, and can generate a threshold alarm. The probe remains the primary leak input. Image: Milesight._

![EM300-SLD history and retransmission data](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-historial-daa.jpg)

_Each stored `20 ce` record carries a Unix timestamp, temperature, humidity and leak status. This makes SLD history different from the MLD placeholder bytes. Image: Milesight._

![EM300-SLD IP67 housing and probe cable](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-ip67.jpg)

_The transceiver is rated IP67, but the exposed sensing pins and cable connector are not a reason to submerge the electronics. Mount the housing above the splash line and keep the connector dry. Image: Milesight._

![EM300-SLD long-life battery claim and NFC configuration](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-long-battery-life.jpg)

_The datasheet’s battery table assumes a 10-minute interval and 24 triggers per day; the user guide also uses a “more than five years” phrase. Plan from the table and the site event rate. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The workbook lists **`MIL-EM300-SLD` at €77.23 including VAT**. The price is a snapshot, and the row does not establish the probe cable length, the battery version or the frequency band. Confirm all three in the order acknowledgment. No official standalone SLD product page exists at the time of this review; Milesight publishes SLD and ZLD together under `milesight.com/iot/product/lorawan-sensor/em300-sld-zld`, so the relevant datasheet and user guide should be downloaded individually.

Check the exact probe cable length against the installation. The standard **1.5 m** cable is long enough for a transceiver on the wall above a drain pan, but not for a remote sump across a room. Milesight lists cable length as customizable, so a longer factory lead should be ordered rather than spliced on site. Confirm whether the probe connector is latched and whether the cable gland can pass through the planned conduit.

### Probe placement, trigger behaviour and installation reality

The probe is a **two-pin conductivity detector**. When water touches both pins, the electrical path between them changes and the sensor records a leak. The probe is small so it can fit in narrow corners, drain pans, pits and floor drains; its two pins should be oriented toward the place where water will collect. If the probe sits on a flat floor with the pins horizontal, a thin film may not bridge them. If it sits with the pins pointing upward in a shallow tray, the water may need to rise past both pins before the alarm.

The user guide describes the trigger as **“water touches both metal pins at the same time (soaking water length > 2.4 cm)”**. The datasheet instead says **“when liquid level reaches 5 mm.”** These can be reconciled only by knowing the mounting orientation and the probe geometry: a vertical soak along the probe versus a shallow horizontal level in a pan. Because the manual does not provide a single universal equation, the installer should test the probe in the actual tray, at the actual low point, with the actual liquid. If the site must alarm at a 5 mm depth, document the test that demonstrates it; if it needs a particular soak length, orient the probe to achieve it.

**Choose the location for both the probe and the transceiver.** The probe goes at the first place water will collect: under a pump seal, in a drip tray, beside a pipe flange, in a floor drain or in a sump. The transceiver goes above the likely water line on a wall or frame with a good LoRaWAN path. Do not put the transceiver inside a metal cabinet or directly on a steel wall where the internal antenna is shielded. Keep the 1.5 m lead away from sharp edges, hot pipes, rodent routes and doors. Strain-relieve the cable near the probe so tension does not pull the pins out of position.

**Avoid metal contact.** The user guide explicitly warns not to touch the metal pins to metal objects because that can cause a false alarm. A drain pan, metal bracket, pipe and probe screw can all create a conductive bridge if the pins touch them. Use the supplied probe mount or a non-conductive clip, and check with the pin geometry that neither pin is shorted to the housing or frame. A stainless-steel probe in a wet metal sump is still a conductivity sensor; if the pan itself becomes a bridge, the alarm may latch permanently.

**Do not submerge the connector.** The transceiver is IP67, but the probe lead terminates at the housing. Keep the connection above the water line, route a drip loop before the gland and inspect the seal after installation. Use a cable tie or clip to hold the lead, not a metal clamp tight enough to crush the insulation. If the probe must be cleaned, disconnect it only after isolating the site and reading the user guide's maintenance procedure; dry the connector before reassembly.

**Test the real liquid.** Put enough conductive liquid in the tray to wet both pins, wait for at least one report cycle, and confirm the status changes to `Leaked`. Remove the liquid, dry the probe with a soft cloth, and confirm it returns to `No leak`. Repeat at least three times: once gently, once at the lowest expected level and once with the probe in its final orientation. Do not use a non-conductive test fluid and assume the result transfers to water. For a chemical leak, confirm the liquid is conductive and compatible with the probe and seal materials before relying on the alarm.

**Commission the radio separately from the probe test.** After joining, check the sensor frame on FPort 85, the RSSI/SNR at the gateway, the battery value and the temperature/humidity plausibility. A probe can alarm correctly while the radio path is too weak to deliver the message. Put the transceiver where the gateway sees it, not merely where the cable reaches; if the only available height is poor for RF, order a longer probe lead rather than hiding the transceiver behind metal.

### Configuration decisions before you join

1. **Set the report interval.** The user guide lists a default of **10 minutes** and a range of **1–1,080 minutes**. Ten minutes is suitable for a critical pump or server room; a low-risk storeroom can use a longer interval. `ff 03` accepts seconds even though ToolBox displays minutes.
2. **Enable leak alarms and set repeats.** Alarm Setting uses `ff 06` with byte 1 `11`, bytes 6–7 reporting interval in seconds and bytes 8–9 repeat count. The guide example is 60 s and 2 reports. A leak alarm should be distinguishable from a periodic state byte in the server topic.
3. **Decide whether temperature threshold alarms are needed.** Temperature threshold and alarm settings share `ff 06`; byte 1 distinguishes modes `08`–`0c` from `10`/`11`. A threshold alarm is not a substitute for a heat detector or a certified thermostat.
4. **Turn on storage before leaving the site.** `ff 68 01` enables local storage; `ff 69 01` enables retransmission. Storage is the only way to recover measurements during a network outage, but it increases battery use and can overwrite old records in a busy installation.
5. **Synchronise time and time zone.** History uses Unix timestamps. ToolBox is the simplest commissioning method; LoRaWAN 1.0.3 `DeviceTimeReq` can supply UTC but not the local time zone. Verify one history record against a known time.
6. **Choose the D2D events.** The SLD can send a two-byte D2D command on temperature-threshold trigger/release or on leak/no leak. Configure a site-unique D2D key and match the agent's RX2 parameters. D2D is not a substitute for a supervised alarm path.
7. **Do not borrow MLD commands blindly.** SLD has T/RH and a calibration block; MLD does not. The two leak models share `05 00`, `ff 06` alarm, `ff 79` leak D2D and `20 ce`, but their history bytes and feature sets differ.

### Payload and worked decodes

The SLD uses FPort 85. Channel/type/value groups are read sequentially; a periodic frame may include only selected groups, and alarm packets are short.

| Item              | Channel | Type | Bytes | Decode                                                                   |
| ----------------- | ------- | ---- | ----- | ------------------------------------------------------------------------ |
| Battery           | `01`    | `75` | 1     | UINT8 percent; `64` = 100 %                                              |
| Temperature       | `03`    | `67` | 2     | INT16 / 10 °C                                                            |
| Humidity          | `04`    | `68` | 1     | UINT8 / 2 %RH                                                            |
| Water leakage     | `05`    | `00` | 1     | `00` no leak; `01` leaked                                                |
| Temperature alarm | `03`    | `67` | 2     | Current temperature when threshold alarm is enabled                      |
| Low-battery alarm | `01`    | `75` | 1     | `01` = 1 %                                                               |
| History record    | `20`    | `ce` | 8     | Unix timestamp UINT32; temperature INT16/10; humidity UINT8/2; leak byte |

**Periodic dry frame.** `03671001046871050000` decodes as:

* `03 67 10 01` → `0x0110` = 272 → **27.2 °C**
* `04 68 71` → 113 / 2 = **56.5 %RH**
* `05 00 00` → **no leak**

**Leak alarm.** `050001` is the short event: channel `05`, type `00`, value `01` = leaked. It has no timestamp or T/RH bytes. A periodic state `05 00 00` is not an alarm dismiss in the event topic; keep the two topics separate.

**Battery frames.** `017564` is 100 %; `017501` is the low-battery alarm at 1 %. A join normally produces a basic-information frame and a battery report; battery is then reported about every six hours.

**Temperature threshold alarm.** `03671001` is a temperature value of 27.2 °C in an alarm frame. Whether it represents over, under or within range depends on the threshold configuration sent earlier.

**History record.** `20ce0d755b6308015700` decodes as:

* timestamp `0d 75 5b 63` → **1666938125 s** (28 October 2022 06:22:05 UTC)
* temperature `08 01` → 264 / 10 = **26.4 °C**
* humidity `57` → 87 / 2 = **43.5 %RH**
* leak byte `00` = **no leak**

An SLD history record with a leak would end in `01`. Unlike MLD, the middle temperature and humidity bytes are real measurements and must be decoded with the correct signed/scale rules.

### Downlink command reference

All SLD downlinks use FPort 85. General settings and history commands are the same as the neighbouring EM300 models, but the calibration example and the two `ff 06` functions need careful review.

| Function                | Command / field                    | Notes                                                                                       |
| ----------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------- |
| Reboot                  | `ff10ff`                           | Use during a maintenance window                                                             |
| Collect interval        | `ff02b004`                         | UINT16 seconds; `b004` = 1200 s                                                             |
| Report interval         | `ff03b004`                         | UINT16 seconds; ToolBox range 1–1080 min                                                    |
| Data storage            | `ff6801`                           | `00` disable, `01` enable                                                                   |
| Data retransmission     | `ff6901`                           | Requires storage                                                                            |
| Retransmission interval | `ff6a00e803`                       | Byte 1 `00`; 30–1200 s, default 600                                                         |
| Retrievability interval | `ff6a013c00`                       | Byte 1 `01`; default 60 s                                                                   |
| Temperature calibration | `ff ea 80 fd ff`                   | Enable, −0.3 °C. The guide’s printed example begins `ff ab`, conflicting with its own table |
| Temperature threshold   | `ff060c96002c0100000000`           | Mode `0c` below or over; min 15.0 °C, max 30.0 °C; bytes 6–9 zero                           |
| Alarm setting           | `ff0611000000003c000200`           | Mode `11` enable; 60 s interval; 2 reports; same `ff 06` channel as threshold               |
| D2D temperature         | `ff7901011001`                     | Event `01` threshold; mode `01` D2D only; command bytes `10 01`                             |
| D2D leak                | `ff790103xxxx`                     | Event `03` leak; two-byte command                                                           |
| D2D no leak             | `ff790104xxxx`                     | Event `04`; mode `00/01/03`; optional LoRa uplink                                           |
| History at a time       | `fd6b` + 4-byte Unix time          | Reply `fc6b00/01/02`                                                                        |
| History in a range      | `fd6c` + start UINT32 + end UINT32 | At most 300 records per range query                                                         |
| Stop history query      | `fd6dff`                           | Stops the report stream                                                                     |

**Calibration typo.** The table lists channel `ff`, type `ea`, three data bytes `80 fd ff` for temperature offset −0.3 °C. The printed example is `ffab80fdff`, which changes the type to `ab`. Read back the calibration value in ToolBox and verify the observed shift before trusting the command. The endian arithmetic is correct in the example: `fd ff` = `0xfffd` signed = −3, divided by 10 = −0.3 °C.

**`ff 06` dual use.** A nine-byte temperature-threshold command uses first byte `08`–`0c`; an Alarm Setting command uses `10` or `11`. Both are valid SLD commands. A network-server macro should expose them as separate functions so an installer does not paste one where the other was intended.

### History, retransmission and the 2,800-record envelope

The SLD stores **2,800 records**. Each stored `20 ce` record has eight bytes: a Unix timestamp, signed temperature, humidity and leak state. It is a complete sample, unlike the MLD record where the T/RH position is fixed to `000000`. The device can retransmit records after a network outage and can answer `fd 6b` / `fd 6c` history queries.

At a 10-minute interval, 2,800 records is about 19.4 days without alarms. With a longer interval the buffer lasts longer, but the timestamp resolution and ability to reconstruct a leak onset become coarser. The device stores periodic data when storage is enabled; alarms and event frames should be kept in the server's alarm history even when history recording is on. The guide caps a range query at **300 records**, so a long outage requires several queries or a server-side backfill.

Synchronise the clock before enabling storage. ToolBox can set time and time zone; a LoRaWAN 1.0.3 server can answer `DeviceTimeReq` but does not set the local time zone. After a reset or battery replacement, verify the clock. If the time is wrong, a history record's timestamp can appear in the past or future, and a range query may miss the data.

Retransmission is controlled separately from storage. If the device loses the network, it records a lost-data time point and sends stored records after reconnection. The default interval is 600 s, configurable from 30 to 1200 s. Frequent retransmission shortens battery life, so do not enable a 30 s retransmission interval on a healthy network without a reason.

### Battery, deployment scenarios and commissioning

The datasheet gives **more than 10 years at SF7**, **about 5.6 years at SF10 EU868**, and **about 4.1 years at SF10 US915** for a 10-minute reporting interval plus 24 leak triggers per day at 25 °C. The user guide’s feature text says the 4000 mAh battery can work “more than 5 years,” a less specific claim. Use the table for a design estimate and reduce the claimed life for a busy pump room, cold store or high-SF link.

A typical SLD deployment is a **pump or boiler room**: the transceiver is on the wall above a drain, the probe sits in the sump or drip pan, and the temperature/humidity channels provide a rough indication of the plant-room environment. Another is a **basement or floor drain**: the probe is placed at the low point and the transceiver is kept above flood level. A third is a **pipe joint or valve**: the probe sits on a drip tray under the joint, where a small leak will pool. A fourth is an **equipment cabinet or vending machine**: the probe is inside a leak tray and the transceiver is outside the metal enclosure for RF.

For each scenario, record the probe orientation, lowest expected water depth, cable route, transceiver height, radio RSSI/SNR, time source, report interval, alarm interval and alarm repeats. Run the wet/dry test three times and keep the log. Photograph the installation before closing the panel. If the site uses D2D, test the agent action separately from the LoRaWAN uplink; a D2D-only command produces no LoRaWAN alarm packet unless mode `03` is selected.

### Troubleshooting

| Symptom                              | Likely cause                                                                                          | Check and fix                                                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Never alarms when wet                | Water does not bridge both pins, pins are too high, non-conductive liquid, cable connector not seated | Lower or rotate the probe, test with water at the real level, confirm the liquid is conductive, reseat the connector |
| Always reports leaked when dry       | Pins shorted to a metal pan or frame, water trapped in the probe, condensation, damaged cable         | Inspect the pin clearance, dry the probe, move it off metal, check the 1.5 m cable and connector                     |
| Trigger depth differs from 5 mm      | Datasheet and user-guide trigger descriptions differ                                                  | Reproduce the site depth and probe orientation; document actual pass/fail rather than assuming 5 mm                  |
| Leak state is 01 but no alarm packet | Alarm reporting disabled or repeat count zero                                                         | Enable `ff 06 11…`; confirm the alarm interval and count                                                             |
| Temperature alarm misbehaves         | `ff 06` threshold and alarm modes confused                                                            | Use `08`–`0c` for threshold, `10`/`11` for alarm; read back                                                          |
| Calibration command ignored          | Example typo `ff ab` instead of table type `ff ea`, or wrong offset                                   | Send the `ff ea 80 fd ff` form and verify the ToolBox readback                                                       |
| No history                           | Storage disabled, clock wrong, wrong timestamp, query too large                                       | Enable `ff 68 01`, sync time, use `fd 6b/6c` and expect at most 300 records                                          |
| D2D does not trigger                 | Key/RX2 mismatch or event mode disabled                                                               | Match both devices; test `ff 79` event code and command bytes                                                        |
| Short battery life                   | 10-minute reports, frequent leak events, high SF, retransmission                                      | Increase interval, reduce repeats, improve RF, check battery size and temperature                                    |
| Radio weak                           | Transceiver inside metal cabinet or under equipment                                                   | Move the transceiver outside metal, keep the probe on its 1.5 m lead, verify the band                                |

### Frequently asked questions

**Where should the probe be mounted?** At the first low point or collection area where conductive liquid will reach both pins. The transceiver should be above the likely water line with a clear RF path.

**Does it detect a leak on the floor away from the probe?** No. It is a spot detector. Use ZLD for a route or MLD for a flat area.

**Why do the datasheet and manual disagree on trigger depth?** The datasheet states a 5 mm liquid level; the user guide describes both pins being covered over a soaking length >2.4 cm. Test the installed orientation and real liquid depth and record the result.

**Does it measure temperature and humidity?** Yes. `03 67` is temperature and `04 68` is humidity; history records include both.

**Can the probe be immersed permanently?** The sensing pins are stainless steel 316, but the cable connector and housing installation should keep the electronics above water. Do not assume the exposed probe assembly is a permanent submersible instrument.

**How many history records are stored?** **2,800**. A range query returns at most 300 records.

**Can it open a valve without a gateway?** It can send a D2D command to a compatible Milesight D2D agent. It does not directly drive a valve or relay.

**Can a longer cable be fitted?** Milesight lists the 1.5 m cable as customizable. Order the required factory length; a field splice is not a documented accessory.

### Downloads and official references

1. Milesight **EM300-SLD Datasheet** — probe material, trigger condition, battery table, temperature/humidity, dimensions and approvals.
2. Milesight **EM300-SLD User Guide V2.3 (26 Dec 2024)** — probe installation, quick leak test, NFC settings, uplink examples, downlink commands and history query.
3. Milesight shared product page: `milesight.com/iot/product/lorawan-sensor/em300-sld-zld` — SLD/ZLD imagery and links; there is no separate SLD-only page at the time of this review.
4. Milesight decoder repository: `github.com/Milesight-IoT/SensorDecoders` — reference implementations to test against this page’s frames.
5. Milesight Download Center: `milesight.com/iot/resources/download-center/` — current PDFs, firmware and release notes.
6. OpenELAB retailer workbook — IoT-Shop price snapshot, not a substitute for the official manual.

### References, conflicts and gaps

1. **Trigger condition conflict.** Datasheet: liquid level reaches 5 mm. User guide: water touches both metal pins, soaking water length >2.4 cm. Confirm the physical probe geometry and the intended water depth with a wet test.
2. **Battery life wording conflict.** Datasheet table: >10 years SF7, 5.6 years SF10 EU, 4.1 years SF10 US with 24 triggers/day. User guide: “more than 5 years” for the 4000 mAh cell. Use the table and state the assumptions.
3. **Calibration typo.** Table defines `ff ea 80 fd ff`; the printed example starts `ff ab`. The table and the arithmetic support `ff ea`.
4. **`ff 06` dual use.** Temperature threshold and Alarm Setting share channel/type. Byte 1 distinguishes `08`–`0c` from `10`/`11`.
5. **No standalone product page.** SLD and ZLD are published together under the `em300-sld-zld` URL. Download the SLD-specific datasheet and user guide rather than relying on the combined page.
6. **No hardware test.** All trigger, payload and battery statements are documentary; verify the installed probe orientation, alarm latency and history on the actual unit.

### LoRaWAN network-server settings that matter

EM300-SLD belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-SLD user guide and datasheet; they are not assumptions from another manufacturer's device.

| Setting               | Value to use                                                   | Practical consequence                                                                                                                              |
| --------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification | 1.0.2 and 1.0.3                                                | Select the matching MAC version in the server if it offers a choice; keep the same version for the whole site                                      |
| Activation            | OTAA preferred; ABP supported                                  | OTAA is easier to rotate and audit. Use ABP only on a controlled test bench or legacy server, and replace the factory session keys                 |
| Device class          | Class A, fixed                                                 | The sensor opens receive windows only after an uplink. Queue configuration downlinks before a scheduled report or trigger a report with the button |
| AppEUI / JoinEUI      | `24E124C0002A0001`                                             | Shared by the family; it does not identify an individual sensor                                                                                    |
| Application port      | FPort 85                                                       | Both uplinks and downlinks use port 85. A decoder listening on another port will appear to receive nothing                                         |
| Default AppKey        | Device EUI repeated twice for units produced since Q4 2025     | Example: `24e1241234567890` + `24e1241234567890`. Older units use `5572404C696E6B4C6F52613230313823`                                               |
| ABP defaults          | NwkSKey and AppSKey use the legacy ASCII string above          | The default DevAddr is derived from the 5th–12th serial-number digits. Re-key before production                                                    |
| Frequency plans       | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 | Order the exact band variant. The region cannot be changed reliably in the field by a downlink                                                     |
| Maximum Tx power      | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz        | Regional duty-cycle and legal limits still apply; do not raise power to hide a poor installation                                                   |
| Receiver sensitivity  | −137 dBm at 300 bps                                            | A good link budget is not a substitute for antenna height and a clear Fresnel zone                                                                 |
| Antenna               | Internal                                                       | Do not wrap the housing in metal, mount it inside a metal cabinet, or place it directly on foil-faced insulation                                   |

Milesight documents the usual channel-mask rule for its gateways: on CN470, US915 and AU915 the end device should use the gateway's 8-channel block, commonly channel indices 8–15. Confirm that the gateway and the network-server channel plan agree before blaming the sensor for a join failure. A join request that reaches the gateway but receives no accept is usually a key, AppEUI/JoinEUI or channel-plan mismatch; a join request that never reaches the gateway is an RF, band or gateway problem first.

For EM300-SLD the important channels are battery `01 75`, temperature `03 67`, humidity `04 68`, water leakage `05 00`, and history `20 ce` with timestamp, temperature, humidity and leak byte. The standalone leak event uses the short frame `05 00 01`. The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

EM300-SLD combines a leak state with environmental telemetry. Its periodic frame carries `03 67`, `04 68` and `05 00`, its leak event is `05 00 01`, and its eight-byte history record contains timestamp, temperature, humidity and leak byte. The two-metal-pin probe is a point sensor: it detects water at the probe, not along a cable or across a floor.

### Commissioning the EM300-SLD without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-SLD
8. **Finish with a negative test and a sealed handover.** Block one report or place the device out of range for one interval, confirm storage/retransmission or alarm behaviour, restore the link and verify replay. Then close the enclosure, strain-relieve any cable, photograph the final mounting and attach the configuration record to the asset.

### Decoder implementation checklist

A decoder for this batch should be small, boring and testable. The subtle bugs are almost always in framing, scaling or treating diagnostics as measurements. Before a decoder reaches a dashboard, review each item below against the real frame stream.

* **Walk the buffer; do not index fixed offsets.** An uplink contains only the channels present in that report. A periodic frame, an alarm frame, a low-battery frame and a history record have different lengths. Read channel and type, look up the length for that pair and continue until the buffer is exhausted.
* **Use little-endian and signed types correctly.** Temperature is a signed INT16 divided by 10; humidity is an unsigned byte divided by 2 on the models that carry it. A negative temperature that appears as 6553.5 °C is an unsigned-conversion defect.
* **Handle the error sentinels.** Milesight uses values such as `ff`, `8001`, `8002`, `8003` and `ffff` for invalid, disconnected or over-range readings. Publish `null` with a reason instead of a plausible but false number.
* **Separate state from alarm.** A periodic leak/contact/level value is current state; an `83 ed`, `85 00`, `85 e1`, `05 00` or `06 00` alarm frame has its own event semantics. Do not turn every state byte into a new alarm.
* **Decode history as records, not as live telemetry.** History frames carry their own Unix timestamp and often omit or zero fields not fitted to that model. Keep the timestamp from the payload, not the arrival time.
* **Distinguish firmware-dependent channels.** Older pulse-counter firmware uses different uplink and history lengths. Inspect the firmware version in the basic-information packet and select the matching path; reject the wrong length rather than truncating it.
* **Keep the raw frame and version the decoder.** Store the original hex alongside decoded output and record the decoder commit in the network-server configuration. Milesight's `Milesight-IoT/SensorDecoders` repository is a reference to review and test, not an unreviewed dependency.
* **Unit-test the page examples.** Every worked decode below is a regression vector. Include normal, alarm, low-battery, history and malformed lengths. A decoder change that breaks one vector should never be promoted.

### Firmware, security, spares and end of life

Treat the sensor as a long-lived field asset rather than a disposable radio. Keep one spare of the exact model and band on the shelf, pre-configured except for its DevEUI and keys, so a water-damaged or failed unit can be replaced without an international order. Store join keys, ABP session keys and the ToolBox NFC password in a secret manager. Restrict who may read them, rotate them when a contractor leaves, and never paste them into a public work order.

Record the installed firmware and the user-guide revision with the asset. A later accuracy or command question is much easier to answer when the revision is known. If FUOTA is used, schedule the transfer outside critical reporting windows, verify battery condition, and run the full payload regression after reboot; a successful transfer does not prove every channel survived. If FUOTA is not used, record that decision at handover.

Retire a device deliberately: delete its identity and keys from the network server, remove it from dashboards and alarms, wipe the configuration before the hardware leaves the organisation, and keep the final firmware/configuration record for the retention period. For spares and accessories, match band, connector, membrane/cable length and mounting hardware exactly. A cable that fits mechanically can still be the wrong sensing element.

### Downloads, revisions and validation trail

The documents below are the primary sources for this page: the current product datasheet, the model-specific user guide, the product page from which the diagrams were taken, and Milesight's decoder repository. Check the revision date printed on the first page before quoting a specification, and check the installed firmware before assuming that a downlink or history format exists. The retailer workbook is a purchasing snapshot, not a technical specification: use it to find an order code and price, then confirm the exact band, revision and included accessories with the seller in writing.

OpenELAB writes these guides to make the official documentation usable, not to replace it. Where two official sources disagree, both are reproduced and the conflict is flagged in the relevant section. No hardware was tested for this page, so every value is documentary and every deployment should repeat the bench checks above.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-ZLD zone leak](milesight-em300-zld-zone-leakage-detection-sensor.md) · [EM300-MLD membrane leak](milesight-em300-mld-water-leak-sensor.md) · [EM300-DI pulse counter](milesight-em300-di-lorawan-pulse-counter.md) · [EM300-MCS contact sensor](milesight-em300-mcs-door-window-contact-sensor.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
