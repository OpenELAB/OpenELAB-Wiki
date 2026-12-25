---
description: >-
  Dragino LDS12, LDS25 and LDS40 LoRaWAN LiDAR ToF distance sensor guide:
  ranges, laser classes, FPort 2 measurement and FPort 5 status payloads, FPort
  3 datalog, the LDS25 wiper and FPort 6 frame, coun
keywords:
  - Dragino LDS12
  - Dragino LDS25
  - Dragino LDS40
  - LoRaWAN LiDAR distance sensor
  - LDS12-LB payload decoder
  - LDS25 auto-clean wiper
  - LDS40 ToF sensor
  - LDS12 FPort 2
  - LDS25 FPort 6
  - LiDAR ranging sensor
  - Dragino LDS25-LS
  - LDS40 datalog
  - LoRaWAN distance sensor
  - LDS12 battery life
  - Dragino LDS troubleshooting
---

# Dragino LDS12, LDS25 and LDS40 LoRaWAN LiDAR ToF Distance Sensors: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers **LDS12-LB/LS**, **LDS25-LB/LS** and **LDS40-LB/LS**, ordered as `LDS12-LB-XX`, `LDS25-LS-XX`, `LDS40-LB-XX` and so on, where `XX` is EU868, US915, AU915, AS923, IN865, KR920, EU433 or CN470. It does not cover the NB-IoT/LTE-M **LDS25-CB**, the unrelated **LDS02** door sensor or its magnet, or the retailer **LLDS40**. Model codes verified in FPort 5 are `0x24` (LDS12), `0x3E` (LDS25) and `0x25` (LDS40).
{% endhint %}

### What Dragino LDS LiDAR distance sensors is — and what it is not

The LDS family is Dragino's laser time-of-flight line: a narrow-beam optical probe, a LoRaWAN radio, a primary cell or solar cell, and a three-model range ladder. **LDS12** covers 0.1–12 m, **LDS25** extends that to 25 m and adds a silicone wiper for dusty installations, and **LDS40** reaches 40 m. All three speak the same three ports, which is why they share one guide: **FPort 2** carries the measurement, **FPort 5** the device status and **FPort 3** the stored history.

**Choose range, then geometry.** The laser measures a small spot, not a wide flood. At 12 m the LDS12's 3.6° cone is roughly 0.72 m across; the manual's §2.7.2 diagram plots a 0.36 m radius at 12 m. A narrow shaft or a bin opening therefore needs the probe centred and aimed at a hard, dry target. A dark, wet or tilted surface returns less light and eventually falls below the signal threshold.

**What it is not.** The LDS is not a general-purpose people counter (the LDS12 counting mode is explicitly experimental), not a radar that sees through dust or steam, and not a weatherproof outdoor gauge without attention to the optical window. The LDS25 is the wiper model — a brush on the optical mirror, not a pressure washer — and its motor makes the power arithmetic different. Model codes must be checked in FPort 5 because the three variants otherwise look alike.

### Variant, probe and order-code matrix

Each model is offered as `-LB` (8500 mAh Li-SOCl₂) or `-LS` (solar + 3000 mAh Li-ion), in eight regional variants.

| Model       | FPort 5 code | Range    | Accuracy                       | Resolution | Beam | Laser                  | Rating |
| ----------- | ------------ | -------- | ------------------------------ | ---------- | ---- | ---------------------- | ------ |
| LDS12-LB/LS | `0x24`       | 0.1–12 m | ±5 cm (0.1–5 m); ±1 % (5–12 m) | 1 cm       | 3.6° | 850 nm, 70 klux        | IP65   |
| LDS25-LB/LS | `0x3E`       | 0.1–25 m | ±6 cm (0.1–6 m); ±1 % (6–25 m) | 1 cm       | 3°   | 850 nm VCSEL, 100 klux | IP5X   |
| LDS40-LB/LS | `0x25`       | 0.1–40 m | not published; 1 cm resolution | 1 cm       | 3°   | 850 nm VCSEL, 100 klux | IP65   |

The manuals also quote a 10 % reflectivity range: LDS12 reaches 0.1–4 m in §1.3 (its §2.7.2 diagram says 0.1–5 m for the black target), LDS25 reaches 0.1–12 m and LDS40 reaches 0.1–13.5 m. The 90 % white-target ranges above are the headline numbers. Order codes replace `XX` with EU868, US915, AU915, AS923, IN865, KR920, EU433 or CN470. LDS25 ships with a 120 cm probe cable; LDS12 and LDS40 have 25 cm and 75 cm cables respectively. Excluded: cellular LDS25-CB, door sensor LDS02 and its magnet, and the separate retailer model LLDS40.

### Official specifications

| Parameter         | Official figure                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Protocol          | LoRaWAN 1.0.3, OTAA, Class A                                                                |
| Bands             | 862–1020 MHz; LDS40 also lists 410–528 MHz for CN470-class variants                         |
| Radio             | +22 dBm output, −139 dBm receiver sensitivity                                               |
| Supply            | 2.5–3.6 V; -LB 8500 mAh Li-SOCl₂; -LS solar + 3000 mAh Li-ion                               |
| Consumption       | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                    |
| Probe temperature | −20…60 °C operating; storage −20…75 °C (LDS12), −30…80 °C (LDS25/40)                        |
| Node temperature  | −40…85 °C                                                                                   |
| LDS12 optics      | 0.1–12 m at 90 %; 0.1–4 m at 10 %; 3.6°; 70 klux; 1 cm resolution                           |
| LDS25 optics      | 0.1–25 m at 90 %; 0.1–12 m at 10 %; 3°; 100 klux; auto-clean wiper                          |
| LDS40 optics      | 0.1–40 m at 90 %; 0.1–13.5 m at 10 %; 3°; 100 klux; 1 cm resolution                         |
| Configuration     | BLE, UART AT commands and LoRaWAN downlinks; OTA firmware                                   |
| Packing           | LDS25: LB box 195×125×55 mm, LS 210×110×10 mm, about 400 g; LDS12/LDS40 sizes not published |

The small print matters. LDS12's accuracy is quoted in two bands because the fixed ±5 cm dominates up to 5 m and a 1 % scale error dominates beyond it. LDS40's manual gives resolution and range but does not state a ± accuracy, so an accuracy claim copied from a reseller should be treated as unverified. The temperature ratings are for the probe; the node's −40…85 °C figure is not permission to exceed the probe's colder or hotter limit.

### Specifications the manual does not publish

Several numbers are absent. **No manual states energy per measurement**, so the battery calculation cannot include the laser or the LDS25 motor. **No microSD, flash capacity or log retention time** is given for the FPort 3 ring buffer, and no maximum number of poll entries is published beyond the US915 data-rate examples. **LDS40 has no ± accuracy**, only 1 cm resolution. **LDS12 and LDS40 have no packing dimensions or weight**, and none of the three gives an enclosure weight for the bare node. There is **no MTBF**, no stated laser class number in the downloaded text, and no calibration interval. The LDS12 counting-mode section is marked unreleased.

### Retailer claims versus the official manual

Retailer listings mix the three LoRaWAN models with a cellular model, a door sensor and a lookalike, so match the order code before comparing price.

| Retailer | Listing                 | Listed price                      | What it is                                         |
| -------- | ----------------------- | --------------------------------- | -------------------------------------------------- |
| IoT-Shop | Dragino LDS12 LiDAR ToF | €121.26                           | LDS12 family listing; band not stated              |
| IoT-Shop | Dragino LDS40 LiDAR ToF | €225.98                           | LDS40 family listing; band not stated              |
| IoT-Shop | DG-LLDS40               | €185.52                           | separate LLDS40 product, not covered here          |
| IoT-Shop | DG-LDS02-868            | €18.92                            | LDS02 door sensor, not a LiDAR level sensor        |
| IoT-Shop | DG-Magnet-LDS02         | €5.83                             | replacement magnet only                            |
| Antratek | LDS12-LB-EU868          | €130.84 incl. / €109.95 excl. VAT | battery LDS12, EU868                               |
| Antratek | LDS25-LB-EU868          | €332.01 / €279.00                 | battery LDS25 with wiper                           |
| Antratek | LDS25-CB                | €355.81 / €299.00                 | cellular NB-IoT/LTE-M, excluded                    |
| Antratek | LDS40-LB-EU868          | €237.94 / €199.95                 | battery LDS40                                      |
| Antratek | LDS02-EU868             | €23.74 / €19.95                   | door sensor, excluded                              |
| EXP-Tech | LDS12-LB-EU868          | €102.60                           | battery LDS12                                      |
| EXP-Tech | LDS12-LS-EU868          | €106.50                           | solar LDS12                                        |
| EXP-Tech | LDS25-LB-EU828          | €268.00                           | listing has an EU828 SKU typo; confirm it is EU868 |
| EXP-Tech | LDS25-LS-EU868          | €275.00                           | solar LDS25                                        |
| EXP-Tech | LDS40-LB-EU868          | €177.50                           | battery LDS40                                      |
| EXP-Tech | LDS40-LS-EU868          | €181.40                           | solar LDS40                                        |
| EXP-Tech | LDS02-EU868             | €15.75                            | door sensor, excluded                              |

Prices are listing snapshots, not quotations, and exclude tax or shipping where the retailer says so. Antratek shows inclusive and exclusive VAT side by side; the other two show a single figure. No LDS25 row appeared at IoT-Shop, no LDS40-LS row at Antratek, and EXP-Tech did not list LDS25-CB. The LDS02 door sensor and magnetic contact are a different product category despite the shared `LDS` prefix; LLDS40 is a separate retail SKU and is not the same order code as LDS40-LB/LS.

### The official illustrations: what each figure shows

![Dragino LDS12-LB/LS LiDAR ToF distance sensor](https://wiki.dragino.com/assets/images/image-20240106164829-3-42d503b5f80a11beec089172fe7509c7.png)

_The LDS12: a LiDAR probe on a 25 cm cable, a LoRaWAN enclosure and the label used during OTAA registration. Source: Dragino LDS12-LB/LS §1.1._

![LDS12 FPort 5 device status payload](https://wiki.dragino.com/assets/images/image-20230805103904-1-abd37634713c7e8c8c8970f4d26ed3f5.png)

_The TTN console parse of the 7-byte FPort 5 status frame, showing model 0x24, firmware, band, sub-band and battery. Source: Dragino LDS12-LB/LS §2.3.1._

![LDS12 FPort 2 measurement decoded in TTN](https://wiki.dragino.com/assets/images/image-20230805104104-2-a318991dd42a8be9f363b03f08d50775.png)

_The 11-byte measurement frame decoded by the LDS12 decoder: battery, DS18B20, LiDAR distance, signal, temperatures, interrupt flag and message type. Source: Dragino LDS12-LB/LS §2.3.2._

![LDS12 FPort 3 datalog poll answer](https://wiki.dragino.com/assets/images/image-20230805144936-2-bd5526f198a33f6b3dadf4b31b84f871.png)

_The history answer for poll 31 64CC680C 64CC6974 05: 360 cm, signal 176, 30 °C and the manual's High/True interrupt flags. Source: Dragino LDS12-LB/LS §2.3.3._

![LDS12 beam, blind zone and spot radius](https://wiki.dragino.com/assets/images/1654831774373-275-7387108f12d270de768ace31fcaa1ab0.png)

_The §2.7.2 optical geometry: no return below 10 cm, a black 10 % target to 5 m, a white 90 % target to 12 m and a spot radius up to 0.36 m. Source: Dragino LDS12-LB/LS §2.7.2._

![LDS12 FPort 6 counting-mode frames](https://wiki.dragino.com/assets/images/image-20240118092651-1-413316983edc0c8773995c584e94a840.png)

_The TTN live-data example for continuous counting: 21 bytes with battery 3.042 V and two 100–450 and 450–800 cm window counts. Source: Dragino LDS12-LB/LS §6.1._

![Dragino LDS25-LB/LS auto-clean LiDAR sensor](https://wiki.dragino.com/assets/images/image-20241204095259-2-74d61f49cf23819a6aae128552892189.png)

_The LDS25: 25 m range, 3° beam, 120 cm probe cable and the silicone wiper across the optical mirror. Source: Dragino LDS25-LB/LS §1.1._

![LDS25 FPort 5 device status payload](https://wiki.dragino.com/assets/images/image-20241007153616-2-6e9b26a919d101e6fb09547a5616dda8.png)

_The 7-byte status frame with model 0x3E, firmware, band, sub-band and battery. Source: Dragino LDS25-LB/LS §2.3.1._

![LDS25 FPort 2 measurement decoded in TTN](https://wiki.dragino.com/assets/images/image-20241007153805-3-9db59266139bb714ed9e5c2d4012438a.png)

_The LDS25 11-byte measurement frame after decoding: battery, temperature, 0.1 cm distance, optical signal and message type. Source: Dragino LDS25-LB/LS §2.3.2._

![LDS25 FPort 6 wiper report](https://wiki.dragino.com/assets/images/image-20250218172814-1-2c0f2e72f6c21333fb378e64c9f1e938.png)

_The wiper report: mode 1, one clean, five-minute interval and last-clean timestamp 2025-02-18 09:23:08 from frame 01 01 0005 67B4517C. Source: Dragino LDS25-LB/LS §2.3.4._

![LiDAR time-of-flight principle](https://wiki.dragino.com/assets/images/1654831757579-263-c42665f3ec1f3e8aabf9436d27ba4ff8.png)

_The time-of-flight explanation, with a modulated optical phase and the round-trip distance equation. Source: Dragino LDS12-LB/LS §2.7.1._

![LDS25 spot size over 22 m](https://wiki.dragino.com/assets/images/image-20241008153923-3-17b6e89205387dc848d0800500dadddd.png)

_The LDS25 beam diagram: the cone widens with distance, showing why the probe must be centred in a narrow shaft. The manual heading carries a legacy TF02-Pro-W label. Source: Dragino LDS25-LB/LS §2.8.2._

![Dragino LDS40-LB/LS long-range LiDAR sensor](https://wiki.dragino.com/assets/images/image-20240108084517-3-0c672c962c875aa893bc99a9c2a42d03.png)

_The LDS40: 40 m range, 3° beam and 75 cm probe cable. Source: Dragino LDS40-LB/LS §1.1._

![LDS40 FPort 5 device status payload](https://wiki.dragino.com/assets/images/image-20230805160928-1-e634177aa6710cea1dc104f2e02e9650.png)

_The 7-byte status frame with model 0x25, firmware, band, sub-band and battery. Source: Dragino LDS40-LB/LS §2.3.1._

![LDS40 FPort 2 measurement decoded in TTN](https://wiki.dragino.com/assets/images/image-20230805161003-2-9102a855baa79afe489a902f24a08765.png)

_The LDS40 measurement decoded in the console, with the stricter signal check that replaces a return at or below 60 with 4500. Source: Dragino LDS40-LB/LS §2.3.2._

![LDS40 FPort 3 history poll answer](https://wiki.dragino.com/assets/images/image-20230805162044-4-cf2cdc153c2b63448d698b1c6e2b901b.png)

_The history answer for poll 31 64CCA6DC 64CCA844 05: 353 cm, signal 1672, 31 °C and timestamp 2023-08-04 07:21:12. Source: Dragino LDS40-LB/LS §2.3.3._

![LDS40 FPort 2 valid-data example](https://wiki.dragino.com/assets/images/image-20250409151333-8-3a031753bb5895b31c21e5fcaaa72ddc.jpeg)

_A second LDS40 decode showing battery 3.359 V, distance 353 cm, signal 248, LiDAR temperature 29 °C and no DS18B20 probe. Source: Dragino LDS40-LB/LS §2.3.2._

### Package contents, packing and the ACT button

The standard carton contains the LDS node with its LiDAR probe on a fixed cable, the appropriate antenna for the ordered band, a quick-start leaflet and the registration label. The -LS carton substitutes the solar panel and Li-ion cell for the primary pack. LDS25 is the only manual that publishes carton figures: **195×125×55 mm** for the -LB and **210×110×10 mm** for the -LS, about **400 g**. LDS12 and LDS40 leave the size and weight fields blank.

The ACT button is the commissioning control: a short press wakes the node and sends a join request or uplink; check the LED sequence before closing a cabinet. Pressing and holding for the manual's confirmation interval performs activation or deep sleep depending on the model and firmware. Do not treat the button as a reset for the radio credentials — those live in the LoRaWAN settings and can be read or replaced with `AT+DEUI`, `AT+APPEUI` and `AT+APPKEY` over BLE or UART. Inspect the optical window and, on LDS25, confirm the wiper arm is seated and free to sweep before mounting.

### Uplink payload: bytes, sentinels and worked decodes

The three models share a compact port map. FPort 5 status is seven bytes; FPort 2 measurement is eleven bytes; FPort 3 history is eleven bytes per entry. LDS25 adds FPort 6 wiper information from firmware v1.2. The decoders are separate folders because model ranges, signal rules and the wiper frame differ.

**FPort 5 — device status (7 bytes).**

| Offset | Bytes | Field                                                                                                                                                                           |
| ------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | model: `0x24` LDS12, `0x3E` LDS25, `0x25` LDS40                                                                                                                                 |
| 1–2    | 2     | firmware, e.g. `0x0100` = v1.0.0                                                                                                                                                |
| 3      | 1     | band: `01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/-2/-3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869, `0F` AS923-4 |
| 4      | 1     | sub-band: `00`–`08` for US915/AU915, `0B`–`0C` for CN470, `00` or `FF` when unused                                                                                              |
| 5–6    | 2     | battery in mV, e.g. `0x0B45` = 2885 mV, `0x0C96` = 3222 mV                                                                                                                      |

The firmware decoder is `(b1 & 0x0F).(b2 >> 4).(b2 & 0x0F)`. Query status with downlink `26 01`.

**FPort 2 — live measurement (11 bytes).**

| Offset | Bytes | Field                                                                                                                          |
| ------ | ----- | ------------------------------------------------------------------------------------------------------------------------------ |
| 0–1    | 2     | battery, decoder masks `0x3FFF`                                                                                                |
| 2–3    | 2     | DS18B20 temperature: `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C                                                                   |
| 4–5    | 2     | LiDAR distance, 0.1 cm per count: `0x0BEA` = 3050 → 305.0 cm                                                                   |
| 6–7    | 2     | return signal strength: LDS12/25 credible above 100 (and not `0xFFFF`); LDS40 credible above 60, otherwise 4500 is substituted |
| 8      | 1     | interrupt flag (bit 0) and level (bit 1)                                                                                       |
| 9      | 1     | LiDAR temperature, signed: `0x1C` = 28 °C, `0xF2` = −14 °C                                                                     |
| 10     | 1     | message type: `0x01` normal, `0x02` configuration reply                                                                        |

A worked LDS12 example from §2.3.2 gives `Bat 3.042 V`, `DS18B20 26.1 °C`, `Lidar_distance 305.0 cm`, `Lidar_signal 471` and `Message_type 1`; the raw frame is shown in the console illustration. The signal is not RSSI or SNR: it is the optical return strength. A reading near the lower threshold should be checked for a dark target, dust or rain rather than blamed on the LoRa link. `0x0000` or a value outside the model range means no usable return; on LDS25 the end-to-end probe range warning and `AT+REMODUST` test come before suspecting the decoder.

**FPort 3 — history (11 bytes per entry).**

| Offset | Bytes | Field                                                                                                |
| ------ | ----- | ---------------------------------------------------------------------------------------------------- |
| 0      | 1     | flags: bit 7 no-ACK, bit 6 poll reply, bit 5–2 reserved, bit 1 interrupt level, bit 0 interrupt flag |
| 1      | 1     | reserved, `0xFF`                                                                                     |
| 2–3    | 2     | distance, 0.1 cm                                                                                     |
| 4–5    | 2     | signal strength                                                                                      |
| 6      | 1     | LiDAR temperature, signed                                                                            |
| 7–10   | 4     | Unix timestamp                                                                                       |

Poll with `31 <start:4> <end:4> <interval:1>` (interval 5–255 s). LDS12's `31 64CC680C 64CC6974 05` asks for a five-second window on 2023-08-04; the first returned entry, `43 FF 0E 10 00 B0 1E 64CC680C`, has flags `0x43`, distance `0x0E10` = 3600 → **360.0 cm**, signal `0x00B0` = 176, temperature 30 °C, timestamp 1691115532 = 02:53:00, matching the manual's `[360,176,30,High,True]`. LDS40's `31 64CCA6DC 64CCA844 05` returns entries such as `40 FF 0DCA 0688 1F 64CCA6E8`: `0x0DCA` = 3530 → **353.0 cm**, signal 1672, temp 31 °C, timestamp 1691137760 = 07:21:12. LDS25's `31 6705E4CC 6705EAA8 05` returns five entries; the first `40 FF 0CEE 007E 1B 6705E500` is 331.0 cm, signal 126, 27 °C. An empty window is **eleven zero bytes**. Frame capacity follows the data rate: US915 DR0 one entry, DR1 four, DR2 eleven, DR3 twenty-two.

**LDS25 FPort 6 — wiper report (8 bytes, firmware ≥ v1.2).** Only sent when `AT+REMODUST=a,b,c,1` enables the post-clean uplink: byte 0 `Wiper_workmode` (`0x01` timed, `0x02` before every uplink), byte 1 `clean_times`, bytes 2–3 `clean_interval` in minutes (`0x0005` = 5, `0x0384` = 900), bytes 4–7 `last_clean_time` as Unix time. The manual's frame `01 01 00 05 67B4517C` means mode 1, one clean, interval 5 min, last clean 2025-02-18 09:23:08. Use it to prove the wiper ran, not as a substitute for checking the optical window.

**LDS12 FPort 6 — counting experiment.** §6.1 describes continuous counting with an external supply: `BAT(2) | Lower1(2 cm) | Upper1(2 cm) | Count1_times(4) | Lower2(2) | Upper2(2) | Count2_times(4) | Interrupt flag & level(1)`. The manual's table sums to 19 bytes, but the TTN sample is 21 bytes (`0B DC 0064 01C2 00000000 01C2 0320 00000000 00 00`), so the last bytes are ambiguous. The manual itself says the feature is unreleased and warns that the internal battery will drain quickly; do not ship a decoder based on it.

### Configuration: AT commands and downlinks

The shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) work across the family. The table lists the light sensor commands used by the LDS.

| Task                     | AT command                                                                       | Downlink                                              |
| ------------------------ | -------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Transmit interval        | `AT+TDC=<ms>`                                                                    | `01` + 3 bytes (`0100001E` = 30 s, `0100003C` = 60 s) |
| Interrupt mode           | `AT+INTMOD=0…3` (0 off/digital input, 1 both edges, 2 falling default, 3 rising) | `06` + 3 bytes (`06000003` = rising)                  |
| 3.3 V output dwell       | `AT+3V3T=<ms>` (0 always on, 65535 always off)                                   | `07 01` + 2 bytes (`07010000`, `070101F4` = 500 ms)   |
| LDS25 wiper schedule     | `AT+REMODUST=a,b,c,d`                                                            | `08 02` + 5 bytes (`0802010105A000` = 1,1,1440,0)     |
| LDS25 clean now          | `AT+REMODUST`                                                                    | `08 01`                                               |
| LDS25 print datalog      | `AT+PDTA=1,1` (up to 416 pages)                                                  | no downlink                                           |
| LDS25 print last entries | `AT+PLDTA=10`                                                                    | no downlink                                           |
| Clear datalog            | `AT+CLRDTA`                                                                      | `A3 01`                                               |
| Set the clock            | `AT+TIMESTAMP=<unix>`                                                            | `30 60 13 7A FD 00` (2021-01-29 03:03:25)             |
| Status query             | —                                                                                | `26 01` → FPort 5                                     |
| History poll             | —                                                                                | `31 <start:4> <end:4> <interval:1>`                   |

**Interval, interrupt and supply.** `AT+TDC` is entered in milliseconds but the downlink carries seconds in three bytes. `AT+INTMOD` maps GPIO\_EXTI: 0 makes it a digital input, 1 triggers on both edges, 2 on the falling edge (the default) and 3 on the rising edge. `AT+3V3T` sets how long the switched 3.3 V rail stays up: 0 leaves it on continuously, 65535 never turns it on, and the manual's 500 ms example is `070101F4`.

**LDS25 auto-clean.** `AT+REMODUST=a,b,c,d`: `a=1` is timed cleaning, `a=2` cleans before each uplink; `b` is how many cleans per activation (maximum 10); `c` is the interval in minutes, with 0 required when `a=2`; `d=0` suppresses the uplink after cleaning and `d=1` sends the FPort 6 report. The default is `1,1,1440,0` — one clean every 1440 minutes, daily. The manual recommends a daily schedule so the silicone wiper and battery last; cleaning before every uplink is for a genuinely dirty process. Downlink examples are `08 02 01 01 05 A0 00` for 1,1,1440,0; `08 02 01 01 02 D0 01` for 1,1,720,1; and `08 02 02 01 00 00 00` for mode 2, one clean before each uplink. `08 01` triggers a clean immediately.

**Datalog and time.** Enable the history with `AT+PNACKMD=1`; confirmed uplinks that receive no ACK become no-ACK records and are replayed after the next ACK about every 10 seconds. `AT+SYNCMOD=1` (default) sends `DeviceTimeReq` after join, so the network server must support LoRaWAN 1.0.3 `DeviceTimeAns` — TTN v3, ChirpStack and Loriot do; a v1.0.2 server will drop it. `AT+SYNCTDC` sets the re-sync period (default 10 days). Set the clock manually with `AT+TIMESTAMP=<unix>`, for example `AT+TIMESTAMP=1611889405`, or downlink `30 60 13 7A FD 00`.

**LDS25 datalog maintenance.** `AT+PDTA=1,1` prints a page and will produce up to 416 pages for a full flash; `AT+PLDTA=10` prints the last ten entries; `AT+CLRDTA` erases the flash. These are local console operations, not LoRaWAN downlinks. Keep the node awake and the serial terminal's line ending enabled — Dragino's FAQ says missing ENTER is the usual reason typed AT commands appear to do nothing.

**LDS12 counting mode — do not deploy casually.** `AT+MEACOUNT=a,b,c,d,e,f` enables the continuous counting experiment (`a=1` on), samples per second (maximum 20), lower/upper bounds for area 1 and lower/upper for area 2 in centimetres. `AT+MEACOUNT=?` answers `1,20,100,450,450,800 OK`; `AT+MEACOUNT=0,0,0,0,0,0` disables it. The equivalent downlink is `08` plus ten bytes, e.g. `08 01 14 0064 01C2 01C2 0320`. `AT+SETCNT=1|2,<n>` sets a counter to zero or a known value (downlink `09 01` or `09 02` plus four bytes, e.g. `09 02 0000001E` = channel 2 count 30). The manual says this mode needs external power; treat the count arithmetic and its 19-versus-21-byte frame as prototype documentation.

### Downloads and technical documents

| Resource                 | Link                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------- |
| LDS12 decoder folder     | https://github.com/dragino/dragino-end-node-decoder/tree/main/LDS12-LB             |
| LDS25 and LDS40 decoders | https://github.com/dragino/dragino-end-node-decoder/tree/main/LDS25-LB · /LDS40-LB |
| Full decoder repository  | https://github.com/dragino/dragino-end-node-decoder                                |
| LDS12 manual             | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/lds12-lb/  |
| LDS25 manual             | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/lds25-lb/  |
| LDS40 manual             | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/lds40-lb/  |
| Firmware and flash tools | https://www.dragino.com/downloads/                                                 |
| Battery information      | Dragino "Battery Info & Power Consumption Analyze", linked from §4 of each manual  |
| Dragino support          | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                               |

The decoder folders are separate because the signal-credibility rule and the wiper frame are model-specific. Use the LDS12 decoder for LDS12, the LDS25 decoder for LDS25 (including FPort 6), and the LDS40 decoder for the 40 m model; do not assume an LDS12 decoder's optical signal threshold is valid on LDS40.

### Frequently asked questions

**Why is my distance reading 0 or much larger than 40 m?** Check three things in order: the target is inside the 10 cm blind zone or outside the model's range; the optical window is wet, dusty or blocked; the decoder is the one for the model. A wet face on a cold morning can read as no return even when the radio is healthy.

**Why does FPort 5 show a model I did not order?** Model bytes are `0x24` LDS12, `0x3E` LDS25 and `0x25` LDS40. A mismatch means the wrong node, firmware or decoder. Confirm the order code on the label and compare the status frame with `26 01` before changing anything on the server.

**What does "signal strength" mean?** It is the optical return count, not LoRa RSSI. LDS12 and LDS25 manuals treat values above 100 and below 65535 as credible; LDS40 says values at or below 60 are unreliable and inserts 4500 in the decoded distance. A low count on a dark matt target is expected; move the target, clean the lens or shorten the range.

**Why did the LDS25 wiper not report on FPort 6?** FPort 6 requires firmware v1.2 or newer and `AT+REMODUST` with the final `d=1`, which asks for an uplink after cleaning. Check `AT+REMODUST=?`, confirm the node is awake, and remember the wiper report is separate from the FPort 2 reading.

**How do I set the LDS25 to clean once a day?** Use `AT+REMODUST=1,1,1440,0` or downlink `08 02 01 01 05 A0 00`. That is the manual's default cadence and its recommendation for wiper and battery life. Do not use `08 01` as a battery-saving test: it cleans immediately and ignores the schedule.

**Why does the LDS12 datalog poll return eleven zero bytes?** No records exist in the requested window, the time is not synchronised, or logging is disabled (`AT+PNACKMD=0`). Enable confirmed uplinks and a time source (`AT+SYNCMOD=1`, LoRaWAN 1.0.3), then poll a window that contains at least one logged measurement.

**Can I use LDS12's counting mode for a people gate?** Not for a production installation. §6.1 says it is an unreleased feature, requires external power, and its table is 19 bytes while the TTN sample is 21. Feed the unit externally and validate the count against a manual tally first.

**Can the -LS be left in a dark warehouse?** Only if the load is small enough for the Li-ion cell. The -LS is solar-recharged; a dark location turns it into a 3000 mAh battery node. Calculate the daily energy and add margin, or order -LB where mains or a reliable panel is unavailable.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LDS LiDAR distance sensors is a LoRaWAN 1.0.3 Class A laser time-of-flight distance sensor family that reports a millimetre-scale gap on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LDS LiDAR distance sensors the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm on all three models; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lds-lidar-tof-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LDS family joins with OTAA and runs Class A: the receiver wakes only after an uplink. Configure LoRaWAN 1.0.3 and the matching regional plan on TTN or ChirpStack, then enter the DevEUI, JoinEUI and AppKey from the label. A configuration downlink — interval, interrupt mode, wiper schedule or datalog poll — waits until the node next transmits.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/LDS12-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live measurement, **FPort 5** is the seven-byte status reply to downlink `26 01`, and **FPort 3** replays stored history. Only the LDS25 uses **FPort 6**, first for its wiper report (firmware ≥ v1.2) and, in the LDS12 counting experiment, for a continuous-mode count frame. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes according to §2.1 of each manual and set by `AT+TDC` or downlink `01` plus three bytes; the manuals' own `AT+TDC=?` transcripts return `30000 OK` (30 s), so read the live value back rather than trusting the example. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

Alarm thresholds and datalog settings are separate from the periodic interval. Set thresholds from the actual process requirement and the sensor accuracy, not from a round number. For example, a soil-moisture alarm set at 30 % should account for the probe's stated accuracy and for the difference between mineral soil and the calibration medium. Datalog is useful when coverage is intermittent, but it only records when the feature is enabled and synchronised; the device cannot recover samples from a period when it was asleep without a time reference. The manual's datalog section explains the `SYNCMOD`, `PNACKMD`, timestamp and poll commands for each model.

#### Step 6 — Queue one downlink and confirm the return path

Class A downlinks are delivered after an uplink. Queue a harmless read-only request first — for example a request for device status or the current transmit interval — and watch the next uplink in the server's gateway or device log. Do not begin with a factory-reset or calibration command. If the request is accepted, the device replies on the documented port with the configured format. This proves both the downlink path and the server-side scheduling before you change anything that affects measurements.

For a first write test, change the interval to a temporary bench value, wait for the response, then restore the intended value. Record the exact payload you sent. If nothing arrives, check that the network server is scheduling the downlink in a Class A receive window and that the device is actually uplinking; a queued downlink is not transmitted by the gateway until the node's receive window opens.

#### Step 7 — Move to the installation site and repeat the acceptance check

After the bench join, move the node to its service location with the antenna orientation and probe depth intended for production. Trigger a manual uplink if the model supports it or wait for the scheduled one. Compare RSSI and SNR with the bench values, confirm the join survives the move (or that the gateway sees the new uplink), and verify that the payload still decodes. If the node is outside coverage, fix the antenna height, gateway placement or external antenna before changing the sensor configuration. A calibration or alarm change cannot repair a weak RF link.

#### Step 8 — Archive the asset record

Record the model, order code, band, DevEUI, join mode, frequency plan, firmware version, install date, gateway, antenna type, probe serial or type, calibration date, uplink interval, alarm thresholds, datalog status and battery type. Attach the commissioning payload and the photos of the label and enclosure. This record is what makes a later replacement possible without rebuilding the network registration from memory.

### Power, airtime and link-budget worked examples

The figures in this section are **worked engineering examples**, not manufacturer measurements. They show how to use the published numbers and where a design decision depends on assumptions the manual does not supply. The official battery-life guide is linked under **Downloads and technical documents**; use it for the manufacturer's own load model.

#### Worked example 1 — power and energy sanity check

The -LB models use an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS models use a solar panel and a **3000 mAh Li-ion** cell. Published consumption is **5 µA** asleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), with a 130 mA continuous limit and a 2 A one-second boost allowance. At one uplink every 20 minutes — 72 per day — and an assumed 0.3 s of airtime:

`5 µA × 24 h = 0.12 mAh/day` of sleep charge.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` of transmit charge.

That is `0.87 mAh/day`; `8500 ÷ 0.87` is about `9,770 days`, or `26.8 years`. This is a **floor**, not a forecast: it excludes the laser measurement, the MCU wake time and the LDS25 wiper motor. Measure a real duty cycle before quoting the manual's "up to 5 years", and lengthen the interval where the application allows.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm on all three models maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

All three models use the same +22 dBm radio and −139 dBm receiver, so the radio-budget arithmetic is identical. The laser, the processor and on the LDS25 the wiper motor are the parts that make one model cost more battery than another; Dragino publishes a headline five-year life but no per-measurement energy figure. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A narrow laser cone helps in a silo or a lift shaft, but the antenna still lives inside the enclosure. Keep the antenna vertical and outside steelwork, and remember that a metal hopper, a lift car or a closed cabinet can block the LoRaWAN path even when the optical path is perfect. The 55.8 dB figure is free-space margin, not a guarantee inside plant.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The LDS25's silicone wiper is the one moving part in the family. Its schedule is programmable (`AT+REMODUST`), so a daily 1440-minute clean is far kinder to both the motor and the battery than cleaning before every uplink. A solar -LS should be mounted with an unobstructed south-facing panel and checked after a week of real weather; a dirty panel is a flat battery with no RF fault.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode       |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LDS LiDAR distance sensors; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The -LB pack is not a rechargeable doorstop: respect the 130 mA continuous and 2 A pulse limits, do not attempt to recharge a Li-SOCl₂ cell, and replace a depleted pack only with the matching ER26500 + SPC1520 assembly. On the -LS, a cell that has tripped its protection circuit may look dead until the panel sees direct sun.

### Deployment scenarios

#### A 12 m bin bay with an LDS12

Three refuse bays share one wall, each with an LDS12 aimed at the flat underside of a lid. The 3.6° cone at 12 m is narrow enough that the three beams do not overlap. Mount at least 10 cm above the highest lid position, aim perpendicular to the surface, and set the interval to the time a bay takes to fill — often 30–60 minutes, not 20 seconds.

**What to verify**: the FPort 2 distance and signal count for a closed lid, an open lid and a full bay; the signal must stay above the model's credible threshold, not merely produce a number. Check the converter frame's configuration and the ACT button behaviour, then leave a 24-hour log to see whether night condensation changes the optical return.

#### A dusty grain silo with the LDS25

The LDS25's advantage is the silicone wiper, but the schedule is the design decision. A grain intake throws dust for a few minutes each hour; set `AT+REMODUST=1,1,1440,0` for a daily clean and inspect whether the optical window stays clear. If the process is genuinely dirty every cycle, `a=2` cleans before each uplink; expect more current and shorten the battery estimate accordingly. The 3° cone reaches 25 m, and the 120 cm cable lets the probe sit below the enclosure's mounting bracket.

**What to verify**: the wiper actually sweeps without fouling the window, the FPort 6 frame (after enabling `d=1`) carries the expected interval and timestamp, and the battery falls at a rate consistent with the chosen cadence. Keep the antenna outside the silo's steel shell; the optical path is inside, but the LoRa path is not.

#### A 40 m lift shaft or outdoor hopper with the LDS40

For a 40 m shaft, the 3° cone is still only about 2 m wide at the bottom, so centre the beam on a fixed reference rather than the moving lift car. If the target is a dark or wet surface below 13.5 m, the 10 % reflectivity range is the number to design to, not 40 m. The LDS40's signal rule is stricter than LDS12's: values at or below 60 are treated as unreliable and decoded as 4500, so watch the signal field before trusting the distance.

**What to verify**: the 40 m range under the site's actual target reflectivity, stable readings across the shaft temperature range, and FPort 3 history after a simulated network outage. The manual does not publish a ± accuracy for LDS40 — do not promise ±5 cm to a client until you have measured it against a tape.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LDS LiDAR distance sensors. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                 |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LDS12/25/40 distance reads 0                 | Target inside 10 cm blind zone, beyond range, or no optical return                       | Move the target, clean the window, check signal and model range                                                                                                                                                     |
| Distance jumps between a value and 4500      | LDS40 signal at or below 60 is being replaced by the 4500 sentinel                       | Improve aim or target reflectivity; do not decode 4500 as a real 45 m                                                                                                                                               |
| FPort 2 decodes but DS18B20 is nonsense      | No external DS18B20 fitted, or the sensor is on the wrong pins                           | Fit the optional probe or ignore that field; do not treat `0x0CCC` as a temperature                                                                                                                                 |
| FPort 5 shows the wrong model                | Wrong node or wrong decoder; model codes are 0x24, 0x3E and 0x25                         | Confirm the label and the 7-byte status frame; use the matching decoder folder                                                                                                                                      |
| LDS25 wiper never runs                       | `AT+REMODUST` disabled, interval not reached, or wiper stalled                           | Check the schedule and battery; test `AT+REMODUST` / `08 01`; inspect the arm                                                                                                                                       |
| No FPort 6 after a wiper cycle               | Firmware older than v1.2 or final parameter `d=0`                                        | Update firmware and set `AT+REMODUST=…,1`; wait for the next clean                                                                                                                                                  |
| History poll returns all zeros               | Empty time window, clock unsynchronised, or logging disabled                             | Enable `AT+PNACKMD=1`, sync time with `AT+SYNCMOD=1`, poll a known window                                                                                                                                           |
| Poll returns fewer entries than expected     | US915 data-rate payload limit (DR0 1, DR1 4, DR2 11, DR3 22)                             | Raise the data rate or narrow the window                                                                                                                                                                            |
| AT commands seem ignored over UART           | Terminal sends no line ending                                                            | Enable CR/LF or use BLE, then retry                                                                                                                                                                                 |
| -LS has no LED after dark storage            | Li-ion protection tripped in a flat cell                                                 | Expose the solar panel to direct sunlight and retry                                                                                                                                                                 |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                 |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and check FPort 5: model `0x24` = LDS12, `0x3E` = LDS25, `0x25` = LDS40, followed by firmware, band, sub-band and battery |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                               |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                  |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                     |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                            |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                   |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                       |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                  |

### References and validation

This page was written from the Dragino Documentation Center article **LDS12-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/lds12-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LDS LiDAR distance sensors was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Six details need handling before installation.** First, §2.1 of all three manuals states a default uplink interval of 20 minutes, while each `AT+TDC=?` transcript answers `30000 OK` — 30 seconds; read back `AT+TDC=?` on the unit in hand. Second, LDS40 §1.1 says "0m to 40m", whereas §1.2 and §1.3 specify 0.1–40 m and a 0.1 m minimum range. Third, LDS25 §1.1 says "±1 % starting at 25m", while §1.2 and §1.3 give ±6 cm from 0.1–6 m and ±1 % from 6–25 m. Fourth, the laser-signal rule is model-specific: LDS12 and LDS25 call a signal above 100 and not `65535` credible, whereas LDS40 calls values at or below 60 unreliable and substitutes 4500 in the output. Fifth, LDS12 §6.1 labels the FPort 6 counting mode an "unreleased feature", requires external power, and shows a 19-byte field table beside a 21-byte TTN sample — do not build a production parser from that illustration alone. Sixth, only LDS25 publishes package dimensions and weight; LDS12 and LDS40 leave the packing measurements blank, and LDS40 quotes only 1 cm resolution without a ± accuracy figure.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino DDS ultrasonic sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [Dragino MDS radar sensors](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md) · [Dragino PS-LB pressure sensors](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
