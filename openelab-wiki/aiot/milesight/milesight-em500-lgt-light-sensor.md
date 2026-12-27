---
description: >-
  Milesight EM500-LGT LoRaWAN light sensor guide covering measurement, mounting,
  payload decoding, calibration, downlinks, troubleshooting and downloads.
keywords:
  - Milesight EM500-LGT
  - EM500-LGT
  - LoRaWAN light sensor
  - ambient light sensor
  - illuminance sensor
  - lux sensor
  - EM500-LGT payload
  - EM500-LGT decoder
  - EM500-LGT datasheet
  - EM500-LGT user guide
  - outdoor light monitoring
  - greenhouse lighting
  - Milesight outdoor sensor
  - Milesight LoRaWAN
  - light intensity monitoring
---

# Milesight EM500-LGT LoRaWAN Light Sensor: Wiring, Mounting, Lux Calibration, Payload and Commissioni

{% hint style="info" %}
**The Milesight EM500-LGT is an outdoor light sensor built from two parts: a white aluminium-alloy light head on a 3 m cable and an IP67 EM500 transceiver. It measures 0–100,000 lux with ±3 % accuracy and 10 lux resolution, stores 1,000 records and runs about ten years on one 19,000 mAh ER34615 cell at a 10-minute interval and 25 °C. The wiring between the two parts is the usual failure point, the sensor head is only IP65, and the report interval is 1–1080 minutes with a 10-minute factory default.**
{% endhint %}

### What the EM500-LGT is — and what it is not

The **Milesight EM500-LGT** answers one question in numbers: how much illuminance is falling on this spot, in **lux**. It is a two-piece device. The **light head** is a white aluminium-alloy housing, 64 × 58 × 34 mm, with a round optical window on its face. A **3 m cable** runs from the head to a terminal block inside the **EM500 transceiver**, a grey ABS+PC enclosure of 105.4 × 71 × 69.5 mm that carries the ER34615 lithium cell, the LoRaWAN radio and the internal NFC antenna. The transceiver is IP67; the light head is **IP65**, so the two parts must be treated as having different environmental ratings.

The light head is expected to be mounted **on top of the live part of the structure**, facing the sun or the measured light source, with a cable route down to the transceiver. Milesight positions the model for **smart buildings, urban lighting, greenhouse control, smart agriculture and weather monitoring** — applications where the interesting numbers are a daylight curve, a lamp output check or an over/under-illumination threshold.

**What it is not.**

* **Not a PAR, UV, UV-index or photopic spectral sensor.** It reports illuminance in lux, which is a photopic, human-eye-weighted quantity. Photosynthetically active radiation for horticulture, UV index for weather stations and PPFD for grow lights need different instruments.
* **Not a one-piece outdoor light switch.** The head and the transceiver are separate, and the cable and its terminal block must be installed correctly. A disconnected or mis-wired head produces a reading of `ff ff ff ff` (collection failure) rather than a fault code.
* **Not an IP67 light head.** The **transceiver is IP67**; the **light head is IP65**. Do not treat the head as submersible or assume it will survive a pressure wash at close range.
* **Not a lux-accurate laboratory instrument.** ±3 % is a practical accuracy class for daylight and artificial-light monitoring, not a calibratable reference standard. Use a lux meter for certification.
* **Not a self-contained logger for more than a few days of fine detail.** The transceiver stores 1,000 records locally; the ToolBox app exports only the last 14 days. Long-term data belongs in the network server.

### Order codes, box contents and the purchasing snapshot

| Item                    | Documented detail                                                                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Model                   | EM500-LGT (LoRaWAN)                                                                                                                                                                                    |
| LoRaWAN bands           | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923 (regional variants; see source conflict)                                                                                                 |
| Workbook row            | Row 38 of the OpenELAB Milesight comparison workbook, captured 18 December 2026                                                                                                                        |
| Workbook SKU            | `MIL-EM500-LGT` (the workbook lists a SKU without a band suffix)                                                                                                                                       |
| Workbook price snapshot | **€224.79 incl. VAT**                                                                                                                                                                                  |
| Packing list            | 1 × EM500 transceiver (with bracket); 4 × wall-mount kits; 4 × screw caps; 2 × fixing screws; 1 × hose clamp; optional DIN clip; 1 × quick guide; 1 × warranty card; the light head with its 3 m cable |
| Configuration           | NFC (ToolBox mobile app), USB Type-C (ToolBox PC software) and downlink                                                                                                                                |
| Battery                 | 1 × ER34615 19,000 mAh Li-SOCl₂, replaceable                                                                                                                                                           |
| Manufacturer resources  | EM500-LGT product page, datasheet and user guide                                                                                                                                                       |

The workbook SKU has no band suffix, so the frequency plan is not established by the spreadsheet. Confirm the band, the cable length and the DIN clip option in writing when ordering, and confirm that the light head and transceiver ship together for the chosen order code.

### Specifications that drive the design

| Parameter             | Documented value                                                        | Design implication                                                                          |
| --------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Measuring range       | 0–100,000 lux                                                           | Covers moonlight to direct sun; check the upper end against your light source               |
| Accuracy              | ±3 %                                                                    | Comparison-grade, not a reference standard                                                  |
| Resolution            | 10 lux                                                                  | Values arrive quantised to 10 lux                                                           |
| Cable length          | 3 m                                                                     | Longer runs need the site to verify the signal; the cable is part of the delivered assembly |
| Light head            | Aluminium alloy, white, 64 × 58 × 34 mm, 280 g with cable               | Face the optical window towards the measured light                                          |
| Transceiver           | ABS+PC grey, 105.4 × 71 × 69.5 mm, 333 g with battery and bracket       | Mount away from metal and obstacles                                                         |
| Ingress protection    | Transceiver **IP67**; light head **IP65**                               | Different ratings; do not generalise IP67 to the head                                       |
| Operating temperature | Transceiver −30 to +70 °C; light head −30 to +60 °C                     | The head is the limiting component in hot locations                                         |
| Relative humidity     | 0–100 % non-condensing                                                  | Sealed head; condensation on the window is the practical issue                              |
| Configuration         | NFC, USB Type-C (internal), downlink                                    | USB Type-C is for configuration and console                                                 |
| Power on/off          | NFC or internal power button                                            | Button also resets                                                                          |
| Reporting interval    | 1–1080 min, default **10 min**                                          | Short intervals cost battery; the default is already aggressive for a 10-year claim         |
| Data storage          | 1,000 entries                                                           | Local buffer for outage recovery                                                            |
| Advanced features     | Data Storage, Data Retransmission, Data Retrievability, Threshold Alarm | See the downlink section                                                                    |
| Battery               | 1 × ER34615 19,000 mAh                                                  | 10 years at 10 min, 25 °C (laboratory guide)                                                |
| Approvals             | CE, FCC, Telec, ICASA; RoHS                                             | No hazardous-area certification listed                                                      |
| Antenna               | Internal                                                                | Keep the transceiver away from metal enclosures                                             |

### How the light head is wired to the transceiver

The EM500 transceiver has an internal screw terminal block. The light head's cable ends in four conductors that must be landed on the correct terminals. The guide labels the block as:

| Terminal | Wire colour | Signal      |
| -------- | ----------- | ----------- |
| 1        | Black       | GND         |
| 4        | Blue        | B           |
| 5        | Green       | A           |
| 6        | Red         | VOUT = 12 V |

Procedure from the user guide:

1. Unscrew the transceiver cover and open the housing.
2. Pass the light-head cable through the cable gland, leaving enough slack for a service loop.
3. Screw the four conductors into terminals **1 (black), 4 (blue), 5 (green) and 6 (red)** exactly as labelled inside the lid and in the guide — the colours are not in sequential order.
4. Tighten the gland so the seal grips the cable jacket, not the individual wires.
5. Refit the cover, confirm the sealing gasket is seated, and check that the cable cannot be pulled out of the gland.

A wrong landing order does not damage the light head in most cases, but will produce nonsense readings or a collection failure. Photograph the terminal block before closing the housing so a later reviewer can see what was actually wired.

### Power-on, LED, button and local configuration

The EM500-LGT has an **internal LED indicator** and an **internal power/reset button**.

* **Hold the power button for more than 3 seconds** to switch the device off.
* **Hold for more than 10 seconds** to reset the device.
* **A short press** triggers a status check.

Configuration paths are NFC (ToolBox mobile app), **USB Type-C** (ToolBox PC software, configuration and console) and LoRaWAN downlinks. The default ToolBox password is **`123456`**; change it. Remove a thick phone case and align the phone's NFC antenna with the marked area on the enclosure.

Note that the light head is powered from the transceiver's **12 V output (VOUT)**. The transceiver measures the head's analogue signal on inputs A and B. This is why the cable and terminal block matter so much: a loose GND or VOUT connection turns a real light level into a failure code.

### LoRaWAN identity, AppKey and payload framing

The EM500 platform facts, shared with the other EM500 models in this batch, are:

* **AppEUI (JoinEUI):** `24E124C0002A0001`
* **Application port:** 85
* **LoRaWAN version:** 1.0.2 and 1.0.3
* **Class:** fixed Class A
* **Join type:** OTAA or ABP
* **Default AppKey:** `DevEUI + DevEUI` for units produced since Q4 2025 (example `24e1241234567890` twice); earlier units use `5572404C696E6B4C6F52613230313823`
* **ABP defaults:** NwkSKey and AppSKey use the legacy key string; DevAddr is the 5th–12th digits of the serial number
* **Frequency plans:** CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923 regional variants
* **Tx power:** 16 dBm @ 868 MHz, 20 dBm @ 915 MHz, 19 dBm @ 470 MHz; sensitivity −137 dBm @ 300 bps
* **Rejoin Mode:** OTAA only; LinkCheckReq-based connectivity validation
* **Single-Channel mode:** available for constrained gateways

**Uplink channel map (FPort 85).**

| Channel/type | Meaning           | Format                                         |
| ------------ | ----------------- | ---------------------------------------------- |
| `01 75`      | Battery level     | UINT8, %                                       |
| `03 94`      | Light             | UINT32, lux                                    |
| `20 ce`      | Historical record | 8 bytes: Unix timestamp (4) + light UINT32 lux |
| —            | Failure           | Light = `ff ff ff ff`                          |
| —            | Out of range      | Light = `ff ff ff fd`                          |

The 32-bit light field is the one to watch in decoder reviews. A 16-bit parser that truncates the top two bytes will read a bright day as a small number near zero; `0x00008732` is 34,610 lux, but a reader that takes only the low 16 bits sees `0x8732` = 34,610 anyway, and one that takes the high 16 bits sees 0. Parse all four bytes, little-endian, unsigned.

### Worked payload decodes

**Periodic light report.**

`0394 32870000`

* `03 94` → light channel.
* `32 87 00 00` → little-endian `0x00008732` = **34,610 lux**.

**Battery report.**

`017564` → `01 75 64` → battery `0x64` = **100 %**.

**Low-battery alarm.**

`017501` → `01 75 01` → battery **1 %**, the documented low-battery threshold.

**Historical record.**

`20ce 0d755b63 32870000`

* `20 ce` → history record header.
* `0d 75 5b 63` → little-endian `0x635b750d` = **1,666,938,125 s** Unix time.
* `32 87 00 00` → **34,610 lux** at that timestamp.

**Basic information (on join).**

`ff0bff ff0101 ff166136c40091605408 ff090200 ff0a0101 ff0f00`

* `ff 0b ff` → power on.
* `ff 01 01` → protocol version 1.
* `ff 16` → serial number `6136c40091605408`.
* `ff 09 02 00` → hardware version 2.0.
* `ff 0a 01 01` → software version 1.1.
* `ff 0f 00` → Class A.

**Failure and out-of-range.** A light field of `ffffffff` means the device failed to collect data; `fffffffd` means the value is outside the measuring range. Publish these as null with a reason, never as 4,294,967,295 lux.

### Calibration and threshold settings

**Light calibration.** The documented light calibration command is `fff10801` followed by a signed 16-bit lux offset, for example `fff10801fdff` = **−3 lux**. Use it to remove a known, stable offset against a reference meter — not to compensate for a dirty window or a shadow, which should be fixed physically.

**Threshold alarm.** The general threshold command is `ff06` followed by 9 bytes. Byte 1 selects the condition:

| Byte 1 | Condition     |
| ------ | ------------- |
| `08`   | Disable       |
| `49`   | Below         |
| `4a`   | Over          |
| `4b`   | Within        |
| `4c`   | Below or over |

Bytes 2–3 are the minimum and bytes 4–5 the maximum, as UINT16 lux; the final four bytes are reserved zeros. The documented example for a **below 100 lux** alarm is `ff06496400000000000000`.

**Other useful downlinks.**

| Purpose                 | Command                    | Notes                               |
| ----------------------- | -------------------------- | ----------------------------------- |
| Reboot                  | `ff10ff`                   | Outside a report window             |
| Collect once            | `ff02` + UINT16 seconds    | Collection interval                 |
| Re-collect setting      | `ff1c`                     | Re-collection times and interval    |
| Report interval         | `ff03` + UINT16 seconds    | Overrides the 1–1080-minute setting |
| Data storage            | `ff68`                     | Enable/disable                      |
| Data retransmission     | `ff69`                     | Replay stored records               |
| Retransmission interval | `ff6a00` + UINT16 seconds  | 30–1200, default **600 s**          |
| Time zone               | `ff17` + INT16 ÷ 10        | Set the displayed time zone         |
| Device time             | `ff11`                     | Query/set                           |
| Time sync               | `ff4a`                     | Request a time sync                 |
| Alarm reporting times   | `fff2`                     | Repeat count for alarms             |
| Alarm dismiss           | `fff5`                     | Clear an alarm                      |
| History query           | `fd6b` / `fd6c` / `fd6dff` | Point, range, stop                  |
| Retrievability interval | `ff6a01` + UINT16 seconds  | 30–1200, default **60 s**           |

**History query example.** `fd6c 64735b63 7c885b63` → `fc6c00`. `fd6c` takes a start and end Unix timestamp; the reply `fc6c` carries a status byte (`00` success). `fd6b` + timestamp asks for the closest record, and `fd6dff` stops a run.

**Time synchronisation.** The clock can be set through ToolBox or over LoRaWAN 1.0.3 with `DeviceTimeReq` every **5 days**. The server does not supply a time zone with that request; set the time zone through ToolBox or the `ff17` downlink. Retransmitted history records carry their own timestamp from the device clock, so an unsynchronised clock makes the history hard to reconcile.

### History, battery and schedule planning

The EM500-LGT documents **1,000 stored records**, **data retransmission** and **data retrievability**. Retransmission requires storage to be enabled and Rejoin Mode to be available, and retransmitted records include a timestamp. The default retransmission interval is **600 seconds** (`ff6a00`), and the retrievability interval is **60 seconds** (`ff6a01`); both accept 30–1200 s. The ToolBox app exports only the **last 14 days** of data, so plan on the network server for anything longer.

Battery: one ER34615, 19,000 mAh, rated at **10 years at a 10-minute interval and 25 °C**. That headline assumes the default 10-minute reporting interval, no retries and no rejoin. Every extra report, retransmission, rejoin or alarm reduces life. Cold weather reduces usable capacity. Do not substitute an alkaline cell; the ER34615 Li-SOCl₂ cell is the documented power source.

### Mounting the sensor correctly

* **Light head:** mount it on top of the measured surface or structure with the round optical window facing the sun or the lamp, unobstructed by shade, foliage, brackets or nearby walls. Clean the window at commissioning and record the date; a 3 % accuracy claim is meaningless through a dirty window.
* **Transceiver:** wall, pole or DIN-rail mounting using the supplied bracket, hose clamp or optional DIN clip. Keep it away from large metal surfaces, dense concrete and other obstructions that attenuate the LoRaWAN antenna.
* **Cable route:** 3 m of cable must reach from the head to the transceiver with a service loop. Avoid sharp bends, tension and water traps; the gland seals on the cable jacket.
* **Thermal limits:** the transceiver can go to +70 °C but the head only to +60 °C. In a roof space or beside a hot luminaire, the head is the limiting part.

### Site acceptance checks

1. **Identity.** Photograph the label; record DevEUI, serial number, band, hardware and firmware versions.
2. **Wiring.** Confirm terminals 1/4/5/6 land the black/blue/green/red conductors as documented; photograph the block.
3. **Decode.** Verify a basic-information frame and a periodic light frame decode in lux, as a 32-bit value.
4. **Calibration.** If a reference meter is available, compare at one or two light levels and record the offset; apply calibration only if it is stable.
5. **Threshold.** Trip and clear a threshold if the environment allows, and confirm the alarm frame.
6. **History.** Retrieve one stored record and check the timestamp and value.
7. **Radio.** Confirm join, port 85, FCnt, RSSI/SNR and the channel plan.
8. **Physical.** Confirm the head faces the source, the window is clean, the gland is tight and the cover is sealed.

### Troubleshooting

| Symptom                                           | Likely cause                                                   | What to check                                             |
| ------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------- |
| Light value is `ffffffff`                         | Head not wired, loose terminal, cable damage or VOUT/GND fault | Re-check terminals 1/4/5/6 and the cable gland            |
| Light reads `fffffffd`                            | Outside 0–100,000 lux                                          | Check the light level and head orientation                |
| Reading is always low or zero                     | Head shaded, dirty window, facing away                         | Re-aim and clean the window                               |
| Reading looks like a small number on a bright day | Decoder parsing only part of the 32-bit field                  | Parse all four bytes little-endian, unsigned              |
| Battery drains quickly                            | Short report interval, retries, rejoin, cold                   | Review interval, retransmission and temperature           |
| No uplinks after a long silence                   | Device switched off or battery flat                            | Check power button, battery and LED                       |
| History timestamps look wrong                     | Clock not synchronised or time zone unset                      | Use ToolBox or `DeviceTimeReq`, set time zone with `ff17` |
| Device is not seen during NFC                     | Thick case, wrong antenna position                             | Remove the case, align the NFC antenna with the mark      |

### Frequently asked questions

**What is the difference between the IP67 transceiver and the IP65 light head?** The transceiver is sealed to IP67; the light head is IP65 only. Do not treat the head as submersible.

**Does the light head need its own battery?** No. Its 12 V supply comes from the transceiver VOUT terminal (red).

**Can the EM500-LGT measure UV or PAR?** No. It reports photopic illuminance in lux only.

**How many records does it store, and how far back can I export?** 1,000 records locally; the ToolBox app exports the last 14 days.

**What interval can I configure?** 1–1080 minutes (default 10 minutes) via the report-interval setting, and `ff03` with seconds via downlink.

**Is retransmission automatic?** It requires data storage to be enabled and Rejoin Mode; the default retransmission interval is 600 s.

**Can I use alkaline batteries?** No. Use the specified ER34615 Li-SOCl₂ cell.

**Is the EM500-LGT certified for hazardous areas?** No hazardous-area certification is listed; approvals are CE, FCC, Telec, ICASA and RoHS.

![Milesight EM500-LGT light sensor](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-lgt/em500-outdoor-light-sensor-front-small.png)

_The EM500-LGT pairs an outdoor IP67 transceiver with a light-sensitive element. Image: Milesight._ ![EM500-LGT application view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-lgt/em500-outdoor-light-sensor-appliation.png)

_Light sensors should face the intended area without local shadows or artificial light contamination. Image: Milesight._ ![EM500-LGT NFC configuration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-lgt/em500-outdoor-light-sensor-nfc-configuration-a.png)

_NFC configuration lets a technician set the report interval and calibration before mounting. Image: Milesight._ ![EM500-LGT NFC commissioning](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-lgt/em500-outdoor-light-sensor-nfc-configuration-b.png)

_Keep the phone aligned with the marked NFC point and verify the configuration after the write. Image: Milesight._ ![EM500-LGT wall mounting](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-lgt/em500-outdoor-light-sensor-installation-a.png)

_Mount the housing securely and keep the sensing face exposed to the light being assessed. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| EM500-LGT product page      | https://www.milesight.com/iot/product/lorawan-sensor/em500-lgt                    |
| EM500-LGT datasheet         | https://resource.milesight.com/milesight/iot/document/em500-lgt-datasheet-en.pdf  |
| EM500-LGT user guide        | https://resource.milesight.com/milesight/iot/document/em500-lgt-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                   |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                          |
| Milesight support portal    | https://support.milesight-iot.com                                                 |

**Documented conflicts and gaps.**

1. **Frequency list.** The datasheet lists **AS923** generically, while the user-guide revision history notes that **AS923-2, AS923-3 and AS923-4** were added. Confirm the exact regional variant of the ordered unit.
2. **Ingress protection split.** The transceiver is **IP67** and the light head is **IP65**; the product name alone does not tell you which part is being quoted.
3. **Default report interval.** The user guide gives 1–1080 minutes with a **10-minute** default; confirm what was actually written during commissioning.
4. **USB Type-C is internal.** The datasheet lists USB Type-C for configuration and console, but it is inside the sealed transceiver; it is not a field port.
5. **ToolBox export window.** Only the last 14 days are exportable through the app, even though 1,000 records are stored.
6. **Time zone source.** `DeviceTimeReq` supplies UTC; the time zone must be set separately by ToolBox or `ff17`.

### LoRaWAN network-server settings that matter

EM500-LGT uses Milesight's long-life outdoor sensor platform. Build the network-server profile once, validate it on one unit, then copy the same profile to the rest of the batch. The values below come from the EM500-LGT user guide and datasheet; do not borrow convenient defaults from a different manufacturer or an older Milesight model.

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

The EM500-LGT is a battery-powered outdoor light sensor whose readings depend on clean optics, unobstructed placement and the configured unit and calibration. The payload uses repeated channel/type/value groups. Values are little-endian unless a table says otherwise. Channel `ff` carries device identity, reset events, acknowledgements and configuration replies; measurement consumers should keep these frames but route them to a diagnostics stream rather than a numeric measurement column. Store the original hexadecimal frame and its radio metadata so a later decoder review can reconstruct every field.

The EM500-LGT reports light and its transceiver status, not a calibrated CIE colour measurement. Keep the sensing face clean and check whether the site's light spectrum or enclosure optics change the reported value.

### Commissioning the EM500-LGT without guesswork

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

**Related OpenELAB guides:** [Milesight hub](./) · [EM500-CO2](milesight-em500-co2-sensor.md) · [EM500-PT100](milesight-em500-pt100-temperature-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
