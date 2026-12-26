---
description: >-
  Milesight AM102 and AM102L LoRaWAN indoor temperature and humidity sensor
  guide: Sensirion CMOSens accuracy, the 2.13-inch e-ink AM102 versus the
  display-less AM102L, 2 x 2700 mAh ER14505 battery life
keywords:
  - Milesight AM102
  - Milesight AM102L
  - AM102 payload
  - AM102 user guide
  - AM102 datasheet
  - AM102 battery life
  - AM102 downlink commands
  - LoRaWAN temperature humidity sensor
  - Milesight IAQ sensor
  - AM102 NFC configuration
  - AM102 e-ink display
  - AM102 history data
  - Milesight ToolBox app
  - FPort 85 payload decoder
  - AM102 vs AM102L
  - indoor air quality LoRaWAN
---

# Milesight AM102 / AM102L LoRaWAN Temperature and Humidity Sensor: Setup, Payload and Battery

{% hint style="info" %}
**The Milesight AM102 and AM102L are the entry-level 2-in-1 indoor air-quality sensors: a Sensirion CMOSens temperature and humidity element, a LoRaWAN radio on FPort 85, and a 2 × 2700 mAh ER14505 Li-SOCl₂ pack that the datasheet rates at more than seven years at SF7.** The two order codes differ in one thing only — the **AM102** has a 2.13-inch black-and-white e-ink screen, the **AM102L** has none and is quoted at up to nine years because of it. **Three things trip people up: the default AppKey changed to "DeviceEUI + DeviceEUI" for units produced since Q4 2025, historical records live in a 1,280-entry ring buffer that only replays after a network outage or a `fd 6c` enquiry, and the AM102L's longer battery life is the absence of a display, not a better cell.** Figure every number here on the 10-minute reporting interval at 25 °C that Milesight's table assumes, and confirm the band suffix on the order.
{% endhint %}

### What the Milesight AM102 and AM102L are — and what they are not

The AM102 is a battery-powered LoRaWAN indoor ambience sensor that measures **air temperature and relative humidity** and reports them on a fixed schedule. That is the whole sensor list: there is no CO₂ cell, no TVOC element, no light sensor, no PIR detector and no barometer on this model. If you need any of those, the in-family upgrade is the **AM103** (adds an NDIR CO₂ cell) or the **AM104/AM107** (adds light, and on the AM107 also PIR, CO₂, TVOC and pressure). The AM102 is the part you buy when the question is simply _"how warm and how humid is this room, and how long will the battery last?"_

**What it is not.**

* **Not a CO₂ or air-quality index sensor.** The AM102 reports temperature and humidity only. The traffic-light-style LED indication, the NDIR CO₂ cell and the 640-entry history belong to the **AM103/AM103L**, which has its own OpenELAB guide. Do not buy the AM102 expecting a CO₂ ppm reading — the payload has no `07 7d` channel at all.
* **Not a mains-powered or USB-powered device.** There is no USB Type-C socket on the AM102/AM102L enclosure. Power comes from two replaceable ER14505 lithium-thionyl-chloride cells, and the only wired access is none at all — configuration is by NFC from a phone.
* **Not a real-time control sensor.** The default reporting interval is **10 minutes** and the datasheet's battery life depends on respecting that. A 1-minute interval is possible through ToolBox but multiplies the energy cost; the battery table in this guide shows what happens at SF10.
* **Not a display-less device in the AM102 case.** The **AM102L** is the variant with **no screen**. The e-ink panel is the single biggest difference in the bill of materials and is the reason the AM102L is quoted at up to nine years instead of seven.
* **Not certified for outdoor use.** The enclosure is **IP30** — protected against fingers, not against rain or washdown. It is an office, classroom, museum or healthcare-room product. For outdoor temperature and humidity use the **EM300-TH** or the **EM320-TH**, which are IP67 and have their own guides.
* **Not an IAQ monitor with a display you can read from across the room in the dark.** E-ink is reflective: it holds an image with the power off, but it is not backlit and its operating temperature is narrower than the sensor's (see the specification table below).
* **Not a device with a local button you press to send a reading.** The single front-side button is a **power/reset control**, not a report trigger. Data goes up on the configured interval, on alarm, or in a replay after a join.

**Who the AM102 is for.** Classrooms, meeting rooms, offices, museums, galleries, clinics, pharmacies and light-industrial rooms where the required data is temperature and humidity at 10-minute resolution, the device must run for years on primary cells, and the network is LoRaWAN (TTN, ChirpStack, Helium, a Milesight UG6x gateway or Milesight Development Platform). The AM102L is for the same rooms when nobody reads the screen — for example sensors placed above a false ceiling, in a plant room, or in quantity where a screen doubles the price of the bill of materials for no information gain.

### Order codes, box contents and the variant matrix

Milesight sells this family in band-specific order codes and in the two display variants. The retailer comparison workbook for 18 December 2026 records two IoT-Shop rows for this family:

| Listing (workbook) | Retailer | Price as recorded     | What it maps to                                           |
| ------------------ | -------- | --------------------- | --------------------------------------------------------- |
| `MIL-AM102-868`    | IoT-Shop | €68.90 incl. 19 % VAT | AM102, EU868, e-ink display                               |
| `MIL-AM102L`       | IoT-Shop | €55.81 incl. 19 % VAT | AM102L, display-less variant (band not stated in the SKU) |

The workbook rows carry the usual retailer-catalogue fields (SKU, price with and without VAT, SKU verification status, product URL, source catalogue URL, research date 18 December 2026). They are **shop listings, not Milesight part numbers**: the `-868` suffix is the shop's band marker. Milesight's own order codes are built as model + frequency band, for example `AM102-868` (EU868), `AM102-915` (US915), `AM102-868-1T`-style bundles where a network operator bundle is offered, and the same pattern for the AM102L. **Confirm the exact band code on the invoice**: EU868, US915, AU915, AS923, KR920, IN865 and CN470 versions exist in Milesight's frequency tables, and a US915 unit will not join a European gateway.

**What is in the box.** A factory-fresh AM102/AM102L ships with the sensor body, **two ER14505 Li-SOCl₂ batteries**, a quick start guide and the mounting hardware. The user guide's packing list is deliberately short: device, 2 × ER14505, quick start guide, warranty card, and a 3M adhesive pad plus screws for wall mounting. There is no USB cable and no power supply, because there is no DC socket.

**Variant matrix.**

| Model  | Screen           | Sensor set            | Battery quoted (10 min, 25 °C)                                 | Notes                                  |
| ------ | ---------------- | --------------------- | -------------------------------------------------------------- | -------------------------------------- |
| AM102  | 2.13" B\&W e-ink | Temperature, humidity | >7 y SF7 EU868 & US915; \~4.2 y SF10 EU868; \~2.2 y SF10 US915 | Shares the AM102L firmware and payload |
| AM102L | None             | Temperature, humidity | >9 y SF7 EU868 & US915; \~5.2 y SF10 EU868; \~2.4 y SF10 US915 | Same radio, same 1,280-entry buffer    |

**A note on the battery pre-installation conflict.** Early AM102 hardware shipped with the cells loose in the box; revision V1.1 of the user guide documents the AM102 with the **battery pre-installed** and the packing list adjusted accordingly. If you are writing an incoming-inspection procedure, do not assume the cells are loose — check the revision of the unit and the revision of the guide before you sign the goods-in form.

### Official specifications: temperature, humidity and the envelope

Take these figures from the **AM102/AM102L datasheet** (the datasheet file is named `am102-and-am102l-datasheet-en.pdf`) and the **AM102/AM102L user guide**, both on Milesight's resource server. The sensor figures are the Sensirion CMOSens pair:

| Parameter   | Temperature                                                  | Relative humidity         |
| ----------- | ------------------------------------------------------------ | ------------------------- |
| Range       | −20 to +60 °C                                                | 0 to 100 % RH             |
| Accuracy    | ±0.3 °C (−20 to 0 °C); ±0.2 °C (0 to 60 °C)                  | ±2 % RH at 25 °C, typical |
| Resolution  | 0.1 °C                                                       | 0.5 % RH                  |
| Sensor type | Sensirion CMOSens (integrated band-gap + capacitive polymer) | same element              |

**Radio and protocol.** LoRaWAN **1.0.2 / 1.0.3**, **Class A**, OTAA or ABP. Frequency bands as listed by Milesight: **EU868, US915, AU915, AS923, KR920, IN865, CN470** (band availability depends on the order code). Maximum Tx power **16 dBm** on 868 MHz and **20 dBm** on 915 MHz class radios; the receiver sensitivity figure is Milesight's standard SX126x-class number. Application port **85**.

**Electrical and mechanical.**

| Item                         | Figure                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Power supply                 | 2 × 2700 mAh ER14505 Li-SOCl₂ (replaceable)                                                                  |
| Battery life (10 min, 25 °C) | AM102: >7 y SF7 EU868 & US915; \~4.2 y (SF10, EU868); \~2.2 y (SF10, US915) — AM102L: >9 y; \~5.2 y; \~2.4 y |
| Operating temperature        | −20 to +60 °C (e-ink display −0 to +40 °C on the AM102)                                                      |
| Operating humidity           | 0 to 95 % RH (non-condensing)                                                                                |
| Ingress protection           | IP30                                                                                                         |
| Enclosure material           | PC + ABS, white                                                                                              |
| Dimensions                   | 68 × 65 × 20.5 mm                                                                                            |
| Mounting                     | 3M adhesive pad or screws (wall)                                                                             |
| Certifications               | CE, CE (RED), FCC, ISED                                                                                      |

**Features to plan around.** Threshold alarms on temperature and humidity (with configurable hysteresis in ToolBox), **1,280-entry local data storage**, **data retrievability** (pull stored records with a downlink enquiry), **data retransmission** (replay after a network outage), **screen hibernate mode** (switch the e-ink off between set hours to save battery), **smart screen mode** (refresh the display only when a value changed) and **NFC configuration** from the Milesight ToolBox app.

**What the datasheet does not print.** The AM102 datasheet gives no CO₂ figure, no TVOC figure and no accuracy class beyond the Sensirion typical values above. It also does not state a warm-up or stabilisation time for the humidity element. If your application needs a calibration statement (for example a pharma storage qualification), the AM102 is not the instrument: it is a comfort-grade sensor, and the accuracy line "±2 % RH at 25 °C typical" is the whole claim.

### Retailer listings versus the official documentation (18 December 2026)

The OpenELAB Milesight retailer comparison workbook was captured on **18 December 2026** and covers IoT-Shop (prices incl. 19 % VAT) and two other retailers. For this family it records exactly the two rows above. Three observations matter before you quote:

1. **The workbook has no AM104 row and no IoT-Shop row for the AM107** (the AM107 appears only as an EXP-Tech listing, `EXP-R58-042`, €165.00 excl. VAT, titled "AM107-868M"). If a customer asks for a seven-in-one sensor from IoT-Shop, the catalogue has a gap; the AM102/AM102L rows are the only two-in-one listings on that shop.
2. **The AM102L row carries no band suffix.** `MIL-AM102L` is a shop SKU, not a Milesight order code. Before ordering a batch of AM102L units, ask the shop to state the band in writing — a display-less sensor that ships on US915 will be a returns problem.
3. **SKU verification status differs between rows.** In the workbook, SKUs that were confirmed on the product page are marked as verified and those inferred from the URL pattern are marked "URL-derived; verify". Treat the price as indicative until the shop confirms the exact order code.

The workbook also lists the **SCT01** NFC commissioning tool at **€68.90** (IoT-Shop). If your field team must configure AM102 units without a personal phone — for example on a shared Android handset with a corporate MDM profile that blocks NFC — the SCT01 is the accessory to quote alongside.

### Hardware layout: screen, button, LED and the NFC zone

The AM102 is a small rounded-square enclosure, 68 × 65 × 20.5 mm, with the sensing vents on the body and the e-ink display on the front of the AM102. On the AM102L the same front face is a blank panel. Knowing where the NFC antenna is matters more than any other hardware detail, because **NFC is the only way to configure this sensor locally.**

* **Front / top face.** The 2.13-inch black-and-white e-ink screen (AM102 only) shows the current temperature and humidity, the battery icon, the LoRaWAN signal icon and the alarm/threshold indicator. The screen refreshes on the reporting interval and can be refreshed on demand by the smart screen mode logic.
* **One button (power/reset).** A short press refreshes the display on the AM102. A long press powers the device off or back on (the AM102 user guide documents the power-off/power-on behaviour with the LCD/LED state). It is **not** a "send now" button on this model.
* **One LED.** Blinks when the device joins the network and when a threshold alarm is raised. The LED can be disabled with the `ff 2f 00` downlink (see the downlink section) — worth doing in bedrooms, hospital rooms or anywhere a blink is a nuisance.
* **NFC area.** On the front of the enclosure near the screen. The ToolBox app reads and writes the configuration when the phone's NFC antenna is held over this area (remove the phone case; reposition if the first read fails).
* **Battery compartment.** On the rear. Two ER14505 Li-SOCl₂ cells in series-parallel holder; replace both at once and never fit alkaline AA cells — the guide is explicit that the firmware's battery-percentage curve assumes Li-SOCl₂ chemistry and the voltage profile of alkaline cells will read wrong.
* **Mounting.** 3M adhesive pad on the back, or two screws through the mounting holes. On a wall, avoid direct sunlight and avoid mounting directly over a radiator, a kitchen appliance or a window frame — those are the three classic causes of a plausible-looking but wrong temperature reading.

![AM102 temperature and humidity sensing accuracy and the 2-in-1 indoor air quality concept](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am102/accurate-monitoring.png)

_The AM102 combines the Sensirion CMOSens temperature element and capacitive humidity element in one enclosure; the datasheet quotes ±0.2 °C (0–60 °C) and ±2 % RH at 25 °C._

![AM102 NFC configuration from the Milesight ToolBox mobile app](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am102/nfc.png)

_NFC is the only local configuration path on the AM102/AM102L: ToolBox writes the LoRaWAN keys, reporting interval, thresholds and screen settings over the contactless link._

![AM102 smart screen mode keeps the e-ink display readable while cutting refresh energy](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am102/smart-screen-mode.png)

_Smart screen mode refreshes the 2.13-inch e-ink panel only when a value changes, which is one of the two features (with hibernate mode) that let the AM102 reach its quoted battery life._

### Commissioning step by step: from box to first uplink

The AM102 is configured by **NFC only** — there is no USB socket, no serial header and no DIP switch. You need an Android or iOS phone with NFC, the **Milesight ToolBox** app installed, and the device's **DevEUI** (printed on the label on the back of the unit and also reported in the `ff 16` field of the join packet).

**1. Prepare the device.** Pull the battery insulator tab (on hardware where the cells ship with a tab), or short-press the button to wake the unit. Confirm the screen lights or the LED blinks once. If not, fit the two ER14505 cells in the orientation printed in the battery compartment.

**2. Inventory the credentials before you touch a phone.** The three values you need for OTAA are the **DevEUI** (on the label), the **AppEUI / JoinEUI** (default `24E124C0002A0001`) and the **AppKey**. On the AM102 the default AppEUI is the shared Milesight value `24E124C0002A0001` and the AppKey rule has changed — see the LoRaWAN section below. Write the DevEUI down; the label is small and hard to read after the device is on a wall.

**3. Read the device with ToolBox.** Open ToolBox, choose **NFC → Device** on the home screen (subsequent launches: **Maintenance → NFC**), hold the phone's NFC antenna over the NFC area of the AM102 — the app instructs you to take the phone case off if the read fails. On success ToolBox shows the device home page with the model, firmware version, battery level and the **Device Settings** menu.

**4. Set the network parameters.** In **Settings → LoRaWAN Settings**: set **Join Type** to OTAA (default) or ABP, set the **Region/Frequency** to match the unit's hardware band (this is fixed by the hardware; the setting tells the radio which channel plan to use), paste the **DevEUI**, **AppEUI** (`24E124C0002A0001` default) and **AppKey**, and set **ADR** on if your network server supports it. Also review the **Subnet / Network** settings page: the **FPort is 85 by default** and must not be changed unless your server demands it.

**5. Set the reporting interval and the alarms.** The default **reporting interval is 10 minutes** (600 s); the range in ToolBox is **1 to 1080 minutes**. Set the **temperature threshold** and **humidity threshold** if you want alarm uplinks between periodic reports. On the AM102, thresholds are configured in ToolBox numerically; the alarm then reports as a `03 67` packet with the alarm byte.

**6. Set the screen (AM102 only).** In **Settings → Screen Settings**: enable or disable the display, choose **smart screen mode** (refresh only on change) and, if the room is dark for part of the day, set **screen hibernate mode** — a start time, an end time and a weekday bitmask — so the panel is off between 22:00 and 09:00 on weekdays, for example (`ff 75 01 28 05 1c 02 3e`).

**7. Synchronise the clock.** ToolBox can set the device time from the phone (`Sync Time`) or set a UTC offset. Time matters because **all historical records are timestamped in device time** and the `fd 6c` enquiry is answered against that clock. A sensor whose clock reads 1970 will store useless records.

**8. Watch the join.** Hold the phone over the NFC area and choose **Confirm**/**Write** to push the settings; then remove the phone and let the device attempt the join. In TTN/ChirpStack you should see a Join Request with the DevEUI and AppEUI `24E124C0002A0001`, followed by the **basic-information packet** `ff 0b ff ff 01 01 …` and then the first periodic report.

**9. If the join fails.** Check, in this order: (a) the **band** of the unit against the gateway's frequency plan; (b) the **AppKey** version — see the Q4 2025 rule below; (c) the network server's **FPort** expectations (uplinks arrive on port 85); (d) the gateway's coverage (check the gateway's own traffic log, not just the device's LED); (e) whether the device is still in a join back-off after repeated failures (wait at least 10 minutes or reboot the device with the `ff10ff` downlink or ToolBox).

**10. Record the acceptance evidence.** Before the device disappears above a ceiling, record: DevEUI, AppEUI, band, firmware version from the `ff 0a` field, hardware version from `ff 09`, first battery percentage (`01 75`), and the timestamp of the first successful uplink. That is the baseline for every warranty conversation.

### LoRaWAN settings: OTAA, ABP, AppEUI and the AppKey rule that changed

**The defaults, as printed in the AM102 user guide.**

| Setting                               | Value                                                                                              |
| ------------------------------------- | -------------------------------------------------------------------------------------------------- |
| LoRaWAN version                       | 1.0.2 / 1.0.3                                                                                      |
| Activation                            | OTAA (default) or ABP                                                                              |
| Class                                 | A                                                                                                  |
| AppEUI / JoinEUI (default)            | `24E124C0002A0001`                                                                                 |
| Application port (FPort)              | 85 (uplinks and downlinks)                                                                         |
| AppKey (older units, to 2025)         | `5572404C696E6B4C6F52613230313823` (the ASCII hex of "T²$LinkLoRa202018#"-style Milesight default) |
| AppKey (units produced since Q4 2025) | **DeviceEUI followed by DeviceEUI** (16 bytes: the 8-byte DevEUI repeated twice)                   |
| ABP DevAddr (default)                 | the 5th–12th digits of the serial number                                                           |
| ABP NwkSKey / AppSKey (default)       | `5572404C696E6B4C6F52613230313823`                                                                 |

**The AppKey rule.** Milesight changed the default OTAA AppKey from a fixed global value to a per-device value for units produced **since Q4 2025**: the AppKey is the DevEUI repeated twice, so a device with DevEUI `24e1241234567890` has AppKey `24e124123456789024e1241234567890`. This is documented in the AM102 user guide's LoRaWAN chapter. In practice: if the join request appears on the gateway but the network server rejects it with a MIC error, try both keys before suspecting the radio. Most "won't join" tickets on this family are a wrong AppKey, not a broken device.

**Rejoin behaviour.** The AM102 uses LoRaWAN 1.0.2/1.0.3 with a **rejoin mode** that can be configured in ToolBox. The rule printed in the guide: with a reporting interval of **≤ 35 minutes** the device sends a `LinkCheckReq` on every reporting cycle or at double the interval; with an interval **> 35 minutes** it sends one every interval; and rejoin mode is available on **OTAA only** (ABP devices do not rejoin). If you see periodic LinkCheck uplinks on your network server, this is why — they are not lost data.

**ABP notes.** ABP is supported (the device ships with a default DevAddr derived from the serial number and default session keys). ABP means no join request and no downlink window without an uplink; for a sensor that reports every 10 minutes that is fine. If you need network-initiated downlinks outside an uplink window, you need Class C hardware (AM319, GS601) — the AM102 is a Class A device and only listens after its own uplink.

**Channel plan and masks.** In ToolBox the **channel mask** can be set for bands that use sub-bands (US915, AU915, CN470). The AM102 guide documents the mask value as an index list per channel group, e.g. `1,40` for the first sub-band. If your network server only listens on sub-band 2 (channels 8–15) and the device transmits on sub-band 1 (0–7), the join requests are simply lost: confirm the mask matches the gateway.

### Uplink payload format with worked byte-level decodes

Milesight's payload is a repeated **Channel (1 byte) + Type (1 byte) + Data (n bytes)** structure, little-endian for multi-byte values. Everything is sent on **FPort 85**. Decoder reference implementation: `https://github.com/Milesight-IoT/SensorDecoders` (look for the `AM102` folder).

**Basic information packet (sent on join).** Reported immediately after a successful join: device on (`ff 0b`), protocol version (`ff 01`), serial number (`ff 16`, 8 bytes), hardware version (`ff 09`), software version (`ff 0a`), device type (`ff 0f`, 00 = Class A) and sensor status (`ff 18`, a 2-byte bitmask: bit 0 = temperature, bit 1 = humidity).

```
ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00 ff180003
```

| Field            | Bytes                    | Value                                                     |
| ---------------- | ------------------------ | --------------------------------------------------------- |
| Power on         | `ff 0b ff`               | Device is on                                              |
| Protocol version | `ff 01 01`               | V1                                                        |
| Serial number    | `ff 16 6136c40091605408` | SN `6136c40091605408` (the DevEUI is derived from the SN) |
| Hardware version | `ff 09 0200`             | V2.0                                                      |
| Software version | `ff 0a 0101`             | V1.1                                                      |
| Device type      | `ff 0f 00`               | Class A                                                   |
| Sensor status    | `ff 18 0003`             | bits 0 and 1 set → temperature and humidity enabled       |

**Periodic report.** Sent every reporting interval (default 10 min) with the three fields below — battery, temperature, humidity.

```
017564 03671001 046871
```

| Channel-Type | Data    | Decode                                              |
| ------------ | ------- | --------------------------------------------------- |
| `01 75`      | `64`    | Battery = 0x64 = 100 %                              |
| `03 67`      | `10 01` | Little-endian 0x0110 = 272 → 272 / 10 = **27.2 °C** |
| `04 68`      | `71`    | 0x71 = 113 → 113 / 2 = **56.5 % RH**                |

**Threshold alarm report.** If the temperature crosses the configured threshold the device sends a `03 67` packet carrying the triggering value — for example `03671001` = 27.2 °C on a threshold alarm. A humidity threshold alarm is reported the same way on `04 68`. **Low battery alarm**: `017501` = battery at **1 %** (the alarm threshold is hard-wired to 1 %, not configurable).

**Historical / retransmission record.** After an outage or an enquiry, each stored record is sent as channel `20`, type `ce`, with **7 bytes**: a 4-byte UNIX timestamp (UTC, device time base), a 2-byte temperature (INT16 / 10) and a 1-byte humidity (UINT8 / 2).

```
20ce 0d755b63 0801 57
```

| Field       | Bytes         | Decode                                                 |
| ----------- | ------------- | ------------------------------------------------------ |
| Timestamp   | `0d 75 5b 63` | LE 0x635b750d = 1666938125 s → 2022-10-28 08:22:05 UTC |
| Temperature | `08 01`       | LE 0x0108 = 264 → 26.4 °C                              |
| Humidity    | `57`          | 0x57 = 87 → 43.5 % RH                                  |

**Edge cases to decode correctly.** Temperature is a **signed** INT16: `f6ff` is −10 → −1.0 °C, so your decoder must sign-extend. Humidity is an unsigned byte divided by 2 — the AM102 reports 0.5 % resolution, so `01` is 0.5 % and `c8` is 100 %. Battery is a plain byte in percent. All multi-byte values are **little-endian**: read `10 01` as 0x0110, not 0x1001.

### Downlink command reference

Downlinks go to **FPort 85**. The AM102 uses the standard Milesight `ff`-channel configuration scheme: `ff` + type + parameters. A downlink only reaches the device in the receive window after an uplink (Class A), so expect up to one reporting interval of latency.

| Function                     | Command                     | Notes / example                                         |
| ---------------------------- | --------------------------- | ------------------------------------------------------- |
| Reboot                       | `ff 10 ff`                  | Safe first test downlink; device re-joins               |
| Set report interval          | `ff 03` + UINT16 seconds    | `ff03b004` = 0x04b0 = 1200 s = 20 min                   |
| LED indicator                | `ff 2f` + 00/01             | `ff2f00` disables the blink                             |
| Data storage                 | `ff 68` + 00/01             | Enable local 1,280-entry buffer                         |
| Data retransmission          | `ff 69` + 00/01             | Replay after outage                                     |
| Retransmission interval      | `ff 6a` + 3 bytes           | byte 1 = 00, bytes 2–3 UINT16 s, 30–1200, default 600   |
| UTC time zone                | `ff 17` + INT16/10          | `ff17ecff` → 0xffec = −20 → UTC−2                       |
| Device time                  | `ff 11` + UINT32 s          | Set the UNIX clock                                      |
| Screen display               | `ff 2d` + 00/01             | `ff2d00` disables the e-ink (AM102)                     |
| Last-update display          | `ff 85` + 00/01             | Show "last update" line                                 |
| Smart screen mode            | `ff 56` + 00/01             | Refresh only on change                                  |
| Least refresh time           | `ff 86` + UINT16 min        | Range 2–1080 min                                        |
| Screen fresh time            | `ff 5a` + UINT16 s          | Duration of a refresh                                   |
| Hibernate mode               | `ff 75` + 6 bytes           | enable(1) + start min(2) + end min(2) + weekday mask(1) |
| Enquire data at a time point | `fd 6b` + UINT32 s          | Returns the record closest to that time                 |
| Enquire data in a range      | `fd 6c` + start(4) + end(4) | Up to 300 records per query                             |
| Stop query report            | `fd 6d ff`                  | Halts a running replay                                  |

**Worked downlink examples.**

* **Set a 20-minute report interval:** `ff03b004` → `ff` = channel, `03` = type, `b0 04` = 0x04b0 = 1200 s.
* **Put the screen to sleep 22:00 → 09:00, Monday to Friday:** `ff7501 2805 1c02 3e` → enable = 01; start = 0x0528 = 1320 min = 22:00; end = 0x021c = 540 min = 09:00; weekday mask 0x3e = `0011 1110` = Mon–Fri.
* **Enquire the stored records for one hour:** `fd6c 64735b63 7c885b63` → start 0x635b7364 = 1666937700 s, end 0x635b887c = 1666943100 s. The device replies `fc6c00` (enquiry success) and then streams the `20 ce` records at the retransmission interval.

**Query replies.** A successful enquiry answers `fc 6b`/`fc 6c` with `00` = success, `01` = invalid time point or range, `02` = no data in that window. The device sends **no more than 300 records per range enquiry**; if you need more, page the window or turn on periodic retransmission instead. The retransmission interval used between replay packets is itself the `ff 6a` value (30–1200 s, default 60 s for the enquiry path).

### Historical data, retransmission and retrievability

The AM102 stores **1,280 records** in a ring buffer when **Data Storage** is enabled (`ff 68 01`). At a 10-minute interval that is **roughly eight days** of history — enough to cover a weekend outage and a Monday-morning backfill, not enough to run a compliance archive. Three mechanisms move that data:

1. **Retransmission after an outage.** When the network returns, the device replays the stored records (`20 ce`) at the retransmission interval (default 600 s; 30–1200 s configurable). This is automatic if `ff 69` is enabled.
2. **Enquiry by downlink.** `fd 6b` (time point) or `fd 6c` (range) asks for specific stored records. The device reports `fc 6c 00` and then streams `20 ce` records, each with its own timestamp. Up to 300 records per query.
3. **Location-based lookup caveat.** A time-point enquiry returns the record **closest to** the requested timestamp within ±1 reporting interval (the guide's example: a 10-minute interval and a 17:00 query searches 16:50–17:10). If you need exact interval alignment, query a range.

**What is stored, exactly.** One `20 ce` record per reporting interval: timestamp (4 bytes), temperature (2), humidity (1). The record is written **whether or not the uplink succeeded**, which is the point: the buffer is the local record of truth, and the uplink is the transport. The clock must be right, because records are timestamped at write time.

**What is not stored.** There is no per-record alarm flag and no separate alarm history on the AM102 — the alarm uplink is a live event. If you need a full alarm audit trail, log the alarm packets in your application server.

### Battery-life budget: what the datasheet numbers really mean

Milesight's battery table is quoted at a **10-minute reporting interval and 25 °C** and is a class-A LoRaWAN model: wake, sample, transmit one short uplink, open two receive windows, sleep. The published figures:

| Model  | SF7 EU868 & US915 | SF10 EU868  | SF10 US915  |
| ------ | ----------------- | ----------- | ----------- |
| AM102  | > 7 years         | \~4.2 years | \~2.2 years |
| AM102L | > 9 years         | \~5.2 years | \~2.4 years |

**How to read the table.** SF7 is the fast spreading factor used close to the gateway; SF10 is four spreading factors slower, so the same 18-byte payload is on air roughly 8–16× longer and the battery figure collapses accordingly (7 years → 4.2 years on EU868; 7 → 2.2 on US915). The US915 numbers are lower because US915 transmits on a 500 kHz channel for some masks but the join/retry overhead and the different Tx power make the average worse than EU868 at the same SF. **If you plan a five-year deployment, plan for SF10, not SF7.**

**What moves the number.** Every one of these costs battery:

* **Reporting interval.** Halving the interval roughly doubles the radio duty cycle. The datasheet figure is for 10 minutes; 1 minute is not sustainable for a decade.
* **Spreading factor / distance.** The network server's ADR control chooses this; do not disable ADR on a sensor you expect to last.
* **Retransmission storms.** After a long outage the device replays the buffer at the retransmission interval — each replayed record is a full uplink.
* **Screen refresh (AM102 only).** E-ink is low-energy but not free; smart screen mode and hibernate mode exist for a reason.
* **Temperature.** Li-SOCl₂ cells lose capacity at low temperature; the 25 °C table is optimistic for a cold plant room, and the −20 °C operating limit is the sensor's, not the cell's, comfort zone.

**A worked estimate.** Suppose a 10-minute interval at SF10 EU868 (4.2 years quoted). Halving to a 5-minute interval roughly doubles the uplinks per day (288 vs 144) and would move the estimate toward \~2 years, assuming the join/periodic overhead scales. This is an estimate from the radio model, not a datasheet number — treat it as a planning margin, and if a five-minute interval is mandatory, budget a battery-replacement service visit every 18–24 months.

### Deployment scenarios that fit the AM102

**Classrooms and meeting rooms.** The AM102 is at its best here: temperature and humidity drive the comfort and ventilation case, the e-ink screen gives teachers a value to read without an app, and the 10-minute interval matches the lesson clock. Put one sensor per room, away from the door and the window, at 1.5–2 m height.

**Museums and galleries.** The AM102's combination of a display, a long battery and a small footprint suits display-case rooms and gallery walls where humidity swings matter more than CO₂. The `museum.png`-led product page example on Milesight's site is exactly this use case; the relevant numbers are the ±2 % RH humidity accuracy and the 0.5 % resolution.

**Offices and open-plan areas.** Where the question is "is this zone too warm?", the AM102 works but the AM103 (CO₂) is usually the better fit for ventilation control. For a first LoRaWAN pilot, the AM102 is the cheapest way to get a working sensor on the network.

**Pharmacy, clinic and light-industrial rooms.** Acceptable for comfort monitoring where the requirement is a trend log rather than a qualified calibration. If the requirement is a validated storage record (e.g. a cold room or a drug store at 2–8 °C), this is the wrong sensor: it stops at −20 °C and is comfort-grade; the **TS101** or **TS201** probes are the right family.

**Where not to put it.** Outdoors (IP30), in a washdown area (IP30), in a sauna or pool hall (condensation and 95 % RH limit), on a south-facing window, above a radiator, or inside a sealed cabinet where the sensor sees the cabinet's air rather than the room's.

![AM102 mounting options: adhesive pad or screws on a flat wall](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am102/mounting-options.png)

_The AM102 fixes to a flat surface with the supplied 3M pad or two screws; keep it away from direct sun, radiators and windows._

![AM102 hibernate mode: the e-ink screen off between set hours on selected weekdays](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/am102/hibernation-mode.png)

_Hibernate mode (`ff 75`) turns the e-ink panel off between two minute-of-day timestamps on a weekday bitmask — the 22:00–09:00 Mon–Fri example is `ff7501 2805 1c02 3e`._

### Acceptance checklist and test plan

Run this before the sensor goes on the wall. Every item is testable with a phone, a gateway and a network server console.

| #  | Check                         | Pass criterion                                                                                            |
| -- | ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| 1  | Label vs order code           | Model and band on the label match the invoice; DevEUI recorded                                            |
| 2  | ToolBox NFC read              | Device page opens; model, firmware, battery shown                                                         |
| 3  | Firmware and hardware version | Recorded from `ff 09` / `ff 0a`                                                                           |
| 4  | LoRaWAN join                  | Join Request seen on the gateway; join Accept sent; basic-info `ff 0b` packet received on FPort 85        |
| 5  | AppEUI                        | `24E124C0002A0001` unless you deliberately changed it                                                     |
| 6  | AppKey                        | Join accepted with the Q4 2025 DevEUI-repeated key (or the legacy key for older stock)                    |
| 7  | First periodic report         | `01 75`, `03 67`, `04 68` decode in your server to plausible local temperature and humidity               |
| 8  | Interval                      | Second uplink arrives at the configured interval (± a few seconds)                                        |
| 9  | Threshold alarm               | Warm the sensor (hand cupped over the vents) or lower the threshold; `03 67` alarm packet arrives         |
| 10 | Low battery alarm             | Confirm the alarm packet format in your decoder with the `017501` test vector                             |
| 11 | Downlink path                 | Send `ff10ff` — the device reboots and re-joins within one reporting interval                             |
| 12 | Screen (AM102)                | Values shown match decoded payload; smart screen mode refreshes on change                                 |
| 13 | History                       | Enable storage (`ff 68 01`), wait two intervals, send `fd 6c` and see `20 ce` records for past timestamps |
| 14 | Time sync                     | Device timestamp matches UTC within seconds after ToolBox sync                                            |
| 15 | Mounting                      | Installed at 1.5–2 m, out of sun and away from HVAC outlets; label photo filed                            |

### Troubleshooting table

| Symptom                                             | Likely cause                                                        | What to do                                                                                                               |
| --------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| No join request on the gateway                      | Wrong band or channel mask; wrong AppKey; gateway sub-band mismatch | Check the unit's band against the gateway's frequency plan; try both AppKey rules; confirm the US915/AU915 sub-band mask |
| Join request seen, join accept rejected (MIC error) | AppKey wrong                                                        | Try `DevEUI + DevEUI` (Q4 2025 rule) and the legacy default key                                                          |
| Device joins then goes silent                       | Reporting interval set very long; battery exhausted                 | Read the device with ToolBox over NFC to see the interval and battery level                                              |
| Temperature reads 2–4 °C high                       | Mounted in sun, above a radiator, or near a window                  | Relocate; the sensor has no external probe                                                                               |
| Humidity pinned at 100 %                            | Condensing conditions above the 95 % RH rating                      | Dry the room or move the sensor; not covered by warranty                                                                 |
| Screen blank but device reports                     | Display disabled (`ff 2d 00`), hibernate mode active, or AM102L     | Check screen settings in ToolBox; confirm the model                                                                      |
| Screen unreadable in a dark room                    | E-ink is not backlit                                                | Expected; read the value in the app or on your dashboard                                                                 |
| Downlink appears to do nothing                      | Class A: the device only listens right after an uplink              | Wait one reporting interval; resend; check the network server's downlink queue                                           |
| `fd 6c` answers `fc 6c 02`                          | Data storage disabled, or no record in the window                   | Enable `ff 68 01`, confirm the clock, widen the range                                                                    |
| Records have 1970 timestamps                        | Device clock never set                                              | Sync time in ToolBox (`Sync Time`) or set UTC offset with `ff 17`                                                        |
| Battery drops much faster than the table            | SF10, short interval, retransmission after outages, cold            | Check ADR is on; lengthen the interval; check the RSSI/SNR in the server                                                 |
| No NFC read from ToolBox                            | Phone case, wrong antenna position, NFC off                         | Remove the case; try the top of the phone; re-open the NFC screen                                                        |
| Alarm never fires                                   | Threshold disabled or set the wrong side of the value               | Re-check the threshold in ToolBox; test by cupping the sensor in your hand                                               |

### FAQ

**Which model should I order, AM102 or AM102L?** If anyone will read the screen, AM102. If the sensor is above a ceiling, in a plant room, or one of fifty in a rollout, AM102L — you save roughly 19 % on the IoT-Shop price (€55.81 vs €68.90 incl. VAT on 18 December 2026) and gain about two years of quoted battery life.

**Is the AM102 a CO₂ sensor?** No. It reports temperature and humidity only. Buy the AM103 or AM107 if you need CO₂.

**What are the default AppEUI and FPort?** AppEUI `24E124C0002A0001`; application port 85 for both uplinks and downlinks.

**What is the default AppKey?** Units made before Q4 2025 use the legacy Milesight global default; units made since Q4 2025 use **DevEUI repeated twice**. If in doubt, try both — a MIC failure in the join server is diagnostic.

**What is the default reporting interval?** 10 minutes (600 s). The range is 1–1080 minutes; the battery figures assume 10 minutes at 25 °C.

**Can I power it from USB?** No. The AM102 has no USB socket. Two ER14505 Li-SOCl₂ cells only; alkaline AA cells are not supported because the battery curve assumes Li-SOCl₂.

**How many records does it store?** 1,280 entries, 7 bytes each (timestamp, temperature, humidity). At 10 minutes that is about eight days.

**Does it work outdoors?** No — IP30 and an in-room sensor. Use the EM300-TH or EM320-TH (IP67).

**Can I change the temperature/humidity offsets?** The AM102 datasheet quotes typical accuracy and the user guide does not list a temperature-calibration downlink for this model. If you need an offset, do it in your application server, or choose a family member whose guide documents calibration.

**Why does my decoder show the wrong humidity?** Humidity is a single byte divided by 2 (0.5 % resolution) and temperature is a signed 16-bit value divided by 10 — the two most common decoder bugs on this family.

**How long does the battery really last?** The quoted table is 10 minutes at 25 °C. Plan for SF10, and plan for the retransmission cost after outages. See the battery-section worked estimate.

**Is the AM102 the same radio as the AM103?** Same LoRaWAN platform (AppEUI, FPort, 1.0.2/1.0.3, Class A), different sensor payload. The AM103 adds the `07 7d` CO₂ channel and the LED traffic light.

### Downloads and official references

| Document                  | What it is                                                       | Link                                                                                      |
| ------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| AM102 & AM102L datasheet  | Ranges, accuracy, battery table, certifications                  | `https://resource.milesight.com/milesight/iot/document/am102-and-am102l-datasheet-en.pdf` |
| AM102 & AM102L user guide | ToolBox steps, LoRaWAN chapter, full payload and downlink tables | `https://resource.milesight.com/milesight/iot/document/am102%26am102l-user-guide-en.pdf`  |
| Product page              | Features, images, related products                               | `https://www.milesight.com/iot/product/lorawan-sensor/am102`                              |
| Sensor decoders (GitHub)  | Reference JavaScript decoders for the AM102 payload              | `https://github.com/Milesight-IoT/SensorDecoders`                                         |
| Download centre           | Firmware, current document revisions                             | `https://www.milesight.com/iot/resources/download-center/`                                |
| Milesight support portal  | Tickets and knowledge base                                       | `https://support.milesight-iot.com`                                                       |

### References and validation

This page is written from the **Milesight AM102/AM102L datasheet** and **AM102/AM102L user guide** (English, current revision on the Milesight resource server on 27 December 2026), the Milesight AM102 product page, and the OpenELAB **Milesight retailer comparison workbook** captured on 18 December 2026 (IoT-Shop, Antratek and EXP-Tech rows, prices as recorded, SKU verification status as recorded). Every numeric figure above is either quoted from the datasheet/user guide or explicitly labelled as an estimate.

**Conflicts and gaps found in the sources**

1. **Battery pre-installation.** The V1.1 user guide documents the AM102 with the batteries **pre-installed**, while older stock ships the two ER14505 cells loose with an insulator tab. Check the guide revision and the unit revision before writing an incoming-inspection step.
2. **AppKey default depends on production date.** The guide states the DevEUI-repeated AppKey for units produced since Q4 2025 and the legacy global default before that; both keys must be tried when commissioning mixed stock.
3. **The AM102L has no band in its retailer SKU.** `MIL-AM102L` in the 18 December 2026 workbook carries no band suffix; the AM102 row is `MIL-AM102-868`. Confirm the band in writing before ordering.
4. **E-ink operating range is narrower than the sensor.** The sensor operates −20 to +60 °C but the e-ink display is specified 0 to +40 °C; the datasheet does not say what the screen shows outside that range.
5. **No calibration downlink is documented for the AM102.** Unlike the AM103 (CO₂ calibration `ff 1a`, `ff 39`) and the AM300 series, this guide's downlink chapter has no temperature or humidity offset command.
6. **The phrase "typical" in the humidity accuracy.** ±2 % RH at 25 °C is a typical value with no maximum-error or drift figure in the datasheet.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [AM103 / AM103L CO2 sensor](milesight-am103-am103l-co2-iaq-sensor.md) · [AM104 / AM107 ambience sensor](milesight-am104-am107-indoor-ambience-sensor.md) · [AM300 series](milesight-am300-series-indoor-ambience-sensor.md) · [AM319 Class C IAQ sensor](milesight-am319-class-c-iaq-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
