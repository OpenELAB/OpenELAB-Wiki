---
description: >-
  Dragino TS01-LB and TS01-LS LoRaWAN tilting sensor guide: pitch and roll
  (±180°, 0.1°), DS18B20 temperature, FPort 2 payload in 10 bytes, FPort 5
  status, FPort 3 datalog, alarm modes, calibration, AT
keywords:
  - Dragino TS01
  - TS01-LB tilting sensor
  - TS01-LS LoRaWAN
  - TS01 payload decoder
  - TS01 pitch and roll
  - TS01 FPort 2
  - TS01 AT commands
  - LoRaWAN tilt sensor
  - TS01 datalog FPort 3
  - TS01 calibration AT+CAL
  - TS01 alarm AT+AMOD
  - TS01 battery life
  - Dragino TS01 price EU868
  - TS01 downlink commands
  - LoRaWAN inclinometer
---

# Dragino TS01-LB and TS01-LS LoRaWAN Tilting Sensors: Pitch, Roll, Payload, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **TS01-LB** (8500 mAh Li-SOCl₂) and **TS01-LS** (solar panel + 3000 mAh Li-ion) wireless tilting sensors, ordered as `TS01-LB-XXX` or `TS01-LS-XXX` where `XXX` is the band (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470). Each unit reports **pitch and roll** to 0.1° over ±180°, a DS18B20 temperature and an installation-direction flag on **FPort 2 (10 bytes)**, answers `26 01` with a 7-byte status on **FPort 5**, and can return stored records on **FPort 3**. The NB-IoT sibling **TS01-NB** is a different radio and is excluded. The manual prints no IP rating.
{% endhint %}

### What Dragino TS01-LB/LS tilting sensor is — and what it is not

The TS01 is a **wireless tilting sensor**: a LoRaWAN end node that measures the inclination of the surface it is bolted to and reports **pitch**, **roll** and the enclosure temperature. The manual describes it as a “LoRaWAN Tilting Sensor” for current-tilting and power-monitoring applications — the name in the documentation index is “Current Tilting & Power Monitoring” — and the sensing element is a three-axis angle module mounted at the bottom of the node (§2.7).

**What it reports.** Every 20 minutes by default, and on alarm if alarm mode is enabled, the node sends a 10-byte FPort 2 frame: battery voltage (mV), a flags byte holding the **alarm flag** and the **PB15 interrupt flag**, a signed DS18B20 temperature in tenths of a degree, **roll** and **pitch** in hundredths of a degree, and a one-byte **installation flag** (0 = horizontal, 1 = vertical). After join and on request `26 01` it sends a 7-byte FPort 5 status: model `0x2F`, firmware, band, sub-band and battery. A `31` poll returns stored records from FPort 3. Configuration is by BLE, UART TTL or LoRaWAN downlink; firmware updates over the air.

**What it is not.** It is not a compass, a gyroscope or a vibration analyser: the manual describes an angle module that works from gravity, quoted at 0.3° accuracy and 0.1° resolution (0.05° when the object is fixed), with a full ±180° range on both axes. It is not a data logger with a large flash — the datalog capacity table is given only as records per data rate. It is not the NB-IoT `TS01-NB` or `TS01-NB-GE`, which cannot join a LoRaWAN gateway. Two documentation traps: §1.3 lists a Band 2 low-frequency range (410–528 MHz) while the radio table gives 862–1020 MHz only, and no IP number is printed anywhere although §1.1 plainly means an outdoor sensor.

### Variant, probe and order-code matrix

One enclosure family, two power options and eight order-code bands.

| Main unit | Power                                 | Order code    | Notes                                                                              |
| --------- | ------------------------------------- | ------------- | ---------------------------------------------------------------------------------- |
| TS01-LB   | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) | `TS01-LB-XXX` | primary pack, 130 mA continuous / 2 A 1 s, <1 %/yr self-discharge, “up to 5 years” |
| TS01-LS   | solar panel + 3000 mAh Li-ion         | `TS01-LS-XXX` | solar grille, protection circuit, same radio and angle module                      |

`XXX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470. Each band needs its own firmware build. The FPort 5 band byte decodes a wider set than §7 sells — `01` EU868 to `0E` MA869, including KZ865, RU864, AS923-1/2/3, CN470, EU433 and KR920.

| Installation flag | `AT+INSTAL`   | Downlink | Meaning                                             | §1.10 drawing             |
| ----------------- | ------------- | -------- | --------------------------------------------------- | ------------------------- |
| 0 (default)       | `AT+INSTAL=0` | `F0 00`  | horizontal — unit flat, back parallel to the ground | “Horizontal installation” |
| 1                 | `AT+INSTAL=1` | `F0 01`  | vertical — unit on edge, antenna pointing down      | “Vertical installation”   |

| Module position                   | Role                                                                |
| --------------------------------- | ------------------------------------------------------------------- |
| Bottom of the node (§2.7 drawing) | the angle module: the axes whose acceleration gives pitch and roll  |
| PB15                              | interrupt / alarm input that sets the interrupt bit in FPort 2      |
| Main TXD, Main RXD                | UART TTL console for AT commands, same command set as the downlinks |

The manual documents no accessory order code: there is no bracket, magnet or probe in §8 and the LB/LS pack is built in. The TS01-NB (NB-IoT) is a sibling with its own manual and does not appear in the §7 LoRaWAN list.

### Official specifications

| Parameter             | Official figure                                                                                                                         |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                                            |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2, §7); FPort 5 map adds KZ865, RU864, AS923-1/2/3, MA869                    |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz (Band 1 HF); §1.3 also lists Band 2 LF 410–528 MHz                      |
| Supply                | built-in battery, 2.5–3.6 V                                                                                                             |
| Battery               | -LB: 8500 mAh Li-SOCl₂ ER26500 + SPC1520, 130 mA continuous, 2 A for 1 s, self-discharge <1 %/yr at 25 °C; -LS: solar + 3000 mAh Li-ion |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                                                |
| Operating temperature | −40…85 °C                                                                                                                               |
| Sensing               | pitch and roll, range −180°…180°, accuracy 0.3°, resolution 0.1° (0.05° when the object is fixed)                                       |
| Temperature sensor    | DS18B20, reported in tenths of °C on FPort 2                                                                                            |
| Default interval      | 20 minutes (§2.1)                                                                                                                       |
| Uplink ports          | FPort 2 tilt data, FPort 5 status, FPort 3 datalog                                                                                      |
| Configuration         | BLE v5.1, UART TTL, LoRaWAN downlink, AT commands                                                                                       |
| Firmware              | wireless OTA                                                                                                                            |
| Claimed life          | up to 5 years                                                                                                                           |

The −40…85 °C range is the electronics; the manual gives no temperature accuracy for the DS18B20 and no limits for the angle module. No IP rating is printed, and neither accuracy nor battery life is quoted with test conditions. There is no published low-battery voltage threshold.

### Specifications the manual does not publish

The manual gives no **IP rating**, no **low-battery threshold**, no **DS18B20 accuracy or resolution statement**, no **angle-module temperature drift**, no **zero-point repeatability after remounting**, no **vibration or shock limit**, no **datalog flash capacity in records or bytes** (only an entries-per-data-rate table), no **LS size or weight** (both printed as blank fields), no **part number for the solar panel or the Li-ion cell**, no **test conditions for the “up to 5 years” claim**, and no **changelog text** in §2.8 — the firmware section is a heading and a Dropbox link. There is no figure for the angle module’s mechanical alignment tolerance either, so the 0.3° accuracy should be read as a sensor specification, not as an installed-system accuracy: the bracket, the bolt torque and the surface flatness all sit outside it.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing                       | Price                       | What it is                                                                 |
| -------- | ----------------------------- | --------------------------- | -------------------------------------------------------------------------- |
| EXP-Tech | `TS01-LB-EU868`               | €56.60 excl.                | LoRaWAN tilting sensor, 8500 mAh -LB                                       |
| EXP-Tech | `TS01-LS-EU868`               | €61.80 excl.                | LoRaWAN tilting sensor, solar -LS; workbook SKU column reads `EXP-R51-247` |
| Antratek | `TS01-LB`                     | €83.24 incl. / €69.95 excl. | LoRaWAN tilting sensor, -LB                                                |
| Antratek | `TS01-LS`                     | €89.19 incl. / €74.95 excl. | solar -LS, single listing, match not confirmed                             |
| IoT-Shop | “Dragino TS01 Tilting Sensor” | €83.18 incl.                | single listing, no SKU in the workbook, match not confirmed                |
| Antratek | `TS01-NB-GE`                  | €92.76 incl. / €77.95 excl. | NB-IoT, excluded here                                                      |

The cheapest LoRaWAN listing is EXP-Tech’s -LB at €56.60 excluding VAT, with the -LS at €61.80; Antratek is roughly 24 % dearer on the same -LB (€69.95 excl.) and lists the -LS only as an unconfirmed single listing. IoT-Shop carries one generic “TS01” line at €83.18 including VAT with no SKU in the workbook. The `TS01-NB-GE` row is an NB-IoT model with its own manual and cannot join a LoRaWAN gateway. No retailer lists a spare battery pack, bracket or cable, and the EXP-Tech -LS row should be confirmed by quote: its SKU column does not carry the `TS01` prefix. No vendor names a band other than EU868.

### The official illustrations: what each figure shows

![TS01-LB and TS01-LS tilting sensor](https://wiki.dragino.com/assets/images/image-20240910104204-1-5f672785f2158a325f4b5c9cbb902739.png)

_The TS01-LB/LS product image used at the top of the manual: the sensor enclosure that carries the internal antenna and the angle module. Source: Dragino TS01-LB/LS §1.1._

![TS01 button, LED and working modes](https://wiki.dragino.com/assets/images/image-20250415141048-1-b3c9824e8356512944b9f193085713f1.jpeg)

_The §1.5 push button, LED and working-mode timing: 1–3 s uplink, >3 s activate, five presses deactivate. Source: Dragino TS01-LB/LS §1.5._

![TS01 pin definitions](https://wiki.dragino.com/assets/images/image-20230619114112-4-96b7157f497252bbc15f26c98188b74b.png)

_The §1.7 pin list, including PB15 for the interrupt input and the UART and supply pins used for configuration. Source: Dragino TS01-LB/LS §1.7._

![TS01-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250415141112-2-d77eac87989b7ec385eb78955e5397dd.jpeg)

_The –LB enclosure dimensions and mounting holes used to plan the bracket and to check clearance at the hinge. Source: Dragino TS01-LB/LS §1.8.1._

![TS01-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250327175053-1-c57b9093f9bf20a64df85ea4127cfee7.jpeg)

_The –LS version with the solar panel grille; no size or weight is printed for this variant in §8. Source: Dragino TS01-LB/LS §1.8.2._

![TS01 pitch and roll sketch](https://wiki.dragino.com/assets/images/image-20250327175115-2-c34853e97325a91eef6b616e4bdaa80b.jpeg)

_The §1.9 definition of pitch and roll: which rotation each axis reports and the sign convention used by the decoder. Source: Dragino TS01-LB/LS §1.9._

![TS01 horizontal installation direction](https://wiki.dragino.com/assets/images/image-20250327175135-3-728d1f5107467f44b3d760021a51dbad.jpeg)

_Horizontal installation per §1.10: the pose the manual draws as horizontal — `AT+INSTAL=0`. Source: Dragino TS01-LB/LS §1.10._

![TS01 vertical installation direction](https://wiki.dragino.com/assets/images/image-20250327175152-4-88889d36eb1ec8553195ffe36b06e966.jpeg)

_Vertical installation per §1.10: the pose the manual draws as vertical — `AT+INSTAL=1`. Source: Dragino TS01-LB/LS §1.10._

![TS01 payloads decoded in TTN v3](https://wiki.dragino.com/assets/images/TS01-5b1d0dc85f8b4688682d1da106e46d0a.png)

_The §2.3.1 and §2.3.2 TTN parse screens: the 7-byte FPort 5 status (model, firmware, band, sub-band, battery) and the 10-byte FPort 2 sample (battery, flags, DS18B20, roll, pitch, installation flag). Source: Dragino TS01-LB/LS §2.3.1._

![TS01 datalog records held in flash before a poll](https://wiki.dragino.com/assets/images/image-20231010190802-1-718e793c929dde39af0581aadc72109e.png)

_The §2.5.5 example of the 11-byte records held in flash: temperature, roll, pitch, flags and Unix timestamp, returned on FPort 3 after a `31` poll. Source: Dragino TS01-LB/LS §2.5.5._

![TS01 angle module position inside the node](https://wiki.dragino.com/assets/images/image-20240919150828-3-2242b53986a74cbf85afd7097d32ca7b.jpeg)

_The §2.7 drawing of where the angle module sits (bottom of the node), which sets the horizontal and vertical reference directions. Source: Dragino TS01-LB/LS §2.7._

![TS01 acceleration calibration check](https://wiki.dragino.com/assets/images/image-20240919144954-2-b2e3d60d98c9201684d88df9eddce786.png)

_The §2.7 calibration screen: after `AT+CAL` the `AT+ACC` output should read Ax 0.00 Ay 0.00 Az 1.00 to two decimals. Source: Dragino TS01-LB/LS §2.7._

### Package contents, packing and the ACT button

§8 lists one line: **TS01-LB or TS01-LS-XXX LoRaWAN Tilting Sensor**, in a box of **145 × 80 × 50 mm, 225 g** for the -LB. The -LS size and weight fields are printed blank, so weigh the parcel yourself if freight matters. No antenna, probe, cable, bracket or magnet is listed; the antenna is internal (§1.8 drawings) and the battery is built in.

The ACT button sits on the face next to the LED (§1.5). A **1–3 s** press sends an uplink, blinks the blue LED once and opens a 60 s BLE window. Longer than **3 s** activates the node: green fast-blink ×5, 3 s of OTA mode, then OTAA join; solid green for 5 s means joined. **Five presses** deactivates it into deep sleep (red solid 5 s). §2.2 says “press 5 seconds” to activate, which contradicts the §1.5 timing; hold the button until the green LED starts fast-blinking. BLE shuts down after 60 s without activity, so make BLE edits in one sitting.

### Uplink payload: bytes, sentinels and worked decodes

Three FPorts carry data: FPort 2 for the live tilt sample, FPort 5 for status and FPort 3 for stored records. All multi-byte integers are big-endian and all timestamps are Unix seconds in UTC; a browser decoder may print them in local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x2F` (model), bytes 1–2 firmware (`01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`, and the decoder prints `0xFF` as “NULL”) and bytes 5–6 battery in mV. Worked values are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV. Send downlink `26 01` to request it again.

**FPort 2 — tilt sample (10 bytes).** The manual’s own size row adds up to ten bytes (2 + 1 + 2 + 2 + 2 + 1) and both official decoders read it the same way:

| Offset | Length | Field                   | Manual decode (§2.3.2)                                        | Official decoder                                     |
| ------ | ------ | ----------------------- | ------------------------------------------------------------- | ---------------------------------------------------- |
| 0–1    | 2      | Battery                 | mV, unsigned: `0x0B45` = 2885                                 | `(word & 0x3FFF) ÷ 1000` → 2.885 V                   |
| 2      | 1      | Alarm & interrupt flags | bit 0 = alarm message, bit 7 (`0x80`) = PB15 interrupt packet | `Alarm_flag = b & 0x01`, `Interrupt_flag = b & 0x80` |
| 3–4    | 2      | DS18B20 temperature     | signed, ÷10 → °C                                              | signed, ÷10, two decimals                            |
| 5–6    | 2      | Roll                    | signed, ÷100 → degrees                                        | signed, ÷32768 × 180                                 |
| 7–8    | 2      | Pitch                   | signed, ÷100 → degrees                                        | signed, ÷32768 × 180                                 |
| 9      | 1      | Installation flag       | 0 horizontal, 1 vertical                                      | 0 → “Level”, otherwise “Vertical”                    |

Worked decodes from §2.3.2, using the manual’s ÷100 reading: temperature `0105` → `269 ÷ 10` = **26.1 °C** and `FF3F` → `−193 ÷ 10` = **−19.3 °C**; roll `0197` → `407 ÷ 100` = **4.07°** and `FF3F` → **−1.93°**; pitch `0251` → `593 ÷ 100` = **5.93°** and `FF21` → **−2.23°**. Negative values are two’s complement: convert the signed 16-bit integer before dividing. The alarm byte is described in §2.3.2 as “payload & 0x01” for the alarm message and “payload & 0x80 >> 7” for the interrupt packet, so read bit 0 and bit 7 separately.

**The scaling conflict to settle on the bench.** Roll and pitch are quoted two ways. The §2.3.2 text divides the raw word by 100 (`0197` → 4.07°); the two official decoders in the repository’s `TS01-LB` folder — `TS01-LB_TTN_Decoder.txt` and `TS01-LB_ChirpstackV4_Decoder.txt` — and the §2.5.5 datalog example compute `value ÷ 32768 × 180`, which makes `0197` = **2.24°** and `0236` = **3.11°**. The readings differ by a factor of about 1.8, so log one raw FPort 2 frame, decode it both ways and compare with the physical angle before publishing any threshold. Temperature has a smaller slip in the other direction: the §2.5.5 example prints `0x0110/100=27.2`, although 272 ÷ 100 is 2.72 and both the manual’s FPort 2 section and the decoders divide by 10 to give 27.2 °C.

**FPort 3 — datalog record (11 bytes per entry).**

| Offset | Length | Field                                                                         |
| ------ | ------ | ----------------------------------------------------------------------------- |
| 0–1    | 2      | DS18B20 temperature, signed tenths                                            |
| 2–3    | 2      | Roll                                                                          |
| 4–5    | 2      | Pitch                                                                         |
| 6      | 1      | External interrupt / alarm flags: `0x40` = poll reply, `0x80` = no-ACK record |
| 7–10   | 4      | Unix timestamp, seconds                                                       |

The decoders walk FPort 3 in 11-byte groups and apply the same `÷32768 × 180` scaling to the stored roll and pitch — but they also carry a `bytes[6+i] & 0x01 → “OPEN”/“CLOSE”` branch copied from a door-sensor decoder, so ignore their flag text and read `0x40` and `0x80` per the manual. Poll with `31 <start> <end> <interval>` (the manual’s first example is `31 5FC5F350 5FC60160 05`, and its worked reply uses `31 646D84E1 646D856C 05`); the interval is 5–255 s, an empty window returns 11 zero bytes per entry, and the maximum entries per uplink depends on the data rate (US915 DR0: 1, DR1: 4, DR2: 11, DR3: 22). The datalog needs `SYNCMOD=1` (default) and `PNACKMD=1`, a server that implements LoRaWAN 1.0.3 MAC, and time in the node — set it with `AT+TIMESTAMP=1611889405` or downlink `30 60137AFD00`; `AT+SYNCTDC` defaults to 10 days.

### Configuration: AT commands and downlinks

Configuration is by BLE v5.1 (recommended), UART TTL on Main TXD/RXD or LoRaWAN downlink. `AT+CFG` prints the current settings; every `AT+X=?` form prints the accepted values. The general DLWS-005 downlink set applies as well.

**Timing and alarm interval.** `AT+TDC=<ms>` sets the uplink interval; the manual’s own example is `AT+TDC=?` → 30000 ms (30 s) although §2.1 gives a 20-minute default; the downlink is `01` plus three bytes of seconds (`0100001E` = 30 s, `0100003C` = 60 s — note the bytes are seconds, not milliseconds). `AT+ATDC=<minutes>` is the alarm repeat interval: §2.6 shows `AT+ATDC=5`, §3.3.3 shows `AT+ATDC=30` and downlink `0D 00 1E` = 30 minutes.

**Alarm mode.** `AT+AMOD` selects how the alarm flag is raised (downlink `F5 01` for mode 1):

| Mode | Meaning                      | Threshold command                                        | Downlink example |
| ---- | ---------------------------- | -------------------------------------------------------- | ---------------- |
| 0    | alarm off                    | —                                                        | `F5 00`          |
| 1    | change since the last uplink | `AT+XALARM=<v>`, `AT+YALARM=<v>` (for example 10 and 20) | `F3 00 1E`       |
| 2    | window comparison            | `AT+XALARM=<min>,<max>`                                  | `F3 00 1E 00 50` |

In mode 2 the manual’s own comments must be read with care: `AT+XALARM=0,50` is described as “above max”, `AT+XALARM=50,0` as “below min” and a pair such as `AT+XALARM=50,80` as an outside-range window, but the surrounding comments attach the wrong wording to the example. Test the configured window with a real tilt before trusting the flag. The Y axis uses the same layout on `F4 …` downlinks.

**Calibration and installation direction.** `AT+CAL` (downlink `F2 00`) starts the calibration; §2.7 then says to run `AT+ACC` (added in v1.1, no downlink) and confirm the printed acceleration is `Ax 0.00 Ay 0.00 Az 1.00` — two decimals, a small deviation is acceptable — before the calibration is valid. Calibrate with the unit bolted in its final installation direction: the module is at the bottom of the node and §2.7 explains that the antenna-down orientation is treated as vertical and the unit flat with its back parallel to the ground as horizontal. Then store the direction with `AT+INSTAL=0` or `AT+INSTAL=1` (downlinks `F0 00`, `F0 01`) so FPort 2’s installation flag matches reality.

**PB15 interrupt.** `AT+INTMOD` sets how the PB15 input is used: 0 = digital input / interrupt disabled, 1 = rising and falling, 2 = falling, 3 = rising. `AT+INTMOD=?` prints `0` as “Disable”. Downlink `06` plus three bytes (`06000000` off, `06000003` rising). The §3.3 table mislabels the row “Set Transmit Interval” — the command byte is `06` and it does not change the interval.

**Other commands.** `AT+SYNCTDC=<days>,<hours>` is the time-sync period (default 10 days); `AT+TIMESTAMP=<unix>` sets the clock; `AT+CFG` reads back the whole configuration. A `26 01` downlink re-sends status, `26 02` returns the configuration and `31 …` polls the datalog. Restore any test change by re-issuing the documented default and reading it back.

### Downloads and technical documents

| Resource                                       | Link                                                                                     |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------- |
| TS01-LB decoders for TTN and ChirpStack (§2.4) | https://github.com/dragino/dragino-end-node-decoder/tree/main/TS01-LB                    |
| Dragino end-node decoder repository            | https://github.com/dragino/dragino-end-node-decoder/tree/main/                           |
| Current TS01-LB/LS manual                      | https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/ts01-lb/ |
| End-device AT and downlink reference           | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/        |
| BLE configuration guide                        | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/           |
| OTA firmware update guide                      | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/          |
| Battery life calculation                       | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                             |
| Firmware downloads (§2.8 link)                 | https://www.dropbox.com/sh/b0uwyzjs4px4eao/AADvI7fPRwsFKTglEmaRRuaaa?dl=0                |
| Dragino support                                | Support@dragino.cc, Monday–Friday 09:00–18:00 GMT+8                                      |

§2.8 is a heading with a Dropbox link and no change-log entries in the page text, so read the installed firmware from FPort 5 (bytes 1–2). The `TS01-LB` folder holds `TS01-LB_TTN_Decoder.txt` and `TS01-LB_ChirpstackV4_Decoder.txt`; both divide roll and pitch by 32768 × 180 and decode the FPort 3 flag byte as door-sensor OPEN/CLOSE, so check them against the manual before use.

### Frequently asked questions

**How do I activate the TS01?** Press and hold ACT for more than 3 s (§1.5): the green LED blinks rapidly five times, the node enters OTA mode for 3 s and starts an OTAA join; solid green for 5 s means joined. §2.2’s “press 5 seconds” is the same gesture described loosely. A 1–3 s press only sends an uplink and opens the 60 s BLE window; five presses deactivate the node.

**Is the angle in degrees already?** Not until you choose the scaling. The §2.3.2 text divides roll and pitch by 100, so `0197` = 4.07°; the official TTN and ChirpStack decoders in the repository’s `TS01-LB` folder divide by 32768 and multiply by 180, so the same bytes read 2.24°. Both agree that temperature is ÷10. Decode one raw frame both ways against a known angle, then keep the decoder that matches.

**Which way up do I mount it?** §1.10 defines horizontal (unit flat, back parallel to the ground) and vertical (on edge, antenna pointing down). Set `AT+INSTAL=0` or `AT+INSTAL=1` to match, so the installation flag in FPort 2 and the calibration refer to the same orientation.

**How do I calibrate it?** Bolt the node in its final position, run `AT+CAL`, then `AT+ACC` and confirm `Ax 0.00 Ay 0.00 Az 1.00` to two decimals (small deviations accepted). If the accelerations are far from that, the node is not in the reference orientation or the calibration did not run.

**The alarm bit never sets.** Check `AT+AMOD` is not 0, and that the threshold command matches the mode: mode 1 takes one value per axis (`AT+XALARM=10`), mode 2 takes `min,max` (`AT+XALARM=0,50`). `AT+INTMOD` only configures the PB15 input; it is not the alarm comparator.

**What does the `0x80` bit in the flags byte mean?** It is the PB15 interrupt packet marker: the frame was triggered by the PB15 input rather than the schedule. Bit 0 is the alarm message. Decode them separately.

**What is the RSSI/interval trade-off?** The default is 20 minutes (72 frames a day). Shortening `AT+TDC` scales airtime and current almost linearly; at 5-minute intervals it is 288 frames a day, four times the default.

**Why is the LED dead on the solar model?** The Li-ion protection circuit has latched. Expose the solar panel to direct sunlight to reactivate the battery, then press ACT (FAQ 6.1).

**Is the TS01 waterproof?** The manual describes an outdoor sensor but prints **no IP number**; keep the gland tight, mount it with the cable entry pointing down, and do not assume immersion protection.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino TS01-LB/LS tilting sensor is a LoRaWAN 1.0.3 Class A tilting sensor that measures pitch and roll in degrees, a DS18B20 temperature and the installation direction of the internal angle module, and reports them on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino TS01-LB/LS tilting sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ts01-tilt`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The TS01 joins with OTAA and runs Class A. After a join it sends FPort 5 status and then the FPort 2 tilt frame; configuration reads, calibration and history polls wait for the next uplink because the radio sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm that FPort 5 reports model `0x2F` before trusting any angle.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live tilt frame — 10 bytes carrying battery, the alarm and PB15 interrupt flags, DS18B20 temperature, roll, pitch and the installation flag — **FPort 5** is the seven-byte status sent after join and on `26 01`, **FPort 3** carries the stored datalog records returned after a `31` poll, and a `26 02` request returns the configuration on the request port. The decoder must dispatch on FPort first: a 10-byte frame on FPort 2 is one live sample and an 11-byte group on FPort 3 is one stored record. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes by default (§2.1), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`0100001E` = 30 s, `0100003C` = 60 s); the manual’s own `AT+TDC=?` response prints 30000 ms = 30 s, which conflicts with the 20-minute default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB unit uses an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel with a **3000 mAh Li-ion** cell. Published figures are **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm and **82 mA** at +14 dBm. For 72 uplinks per day (the 20-minute default) at 0.3 s of airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep; `125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` transmitting.

That is `0.87 mAh/day` for radio plus sleep, about `9,700 days` on 8500 mAh if nothing else drew current — a **floor**, not a forecast. Shorten the interval to 5 minutes (288 uplinks) and the transmit term becomes `3.0 mAh/day`; at 1 minute (1,440 uplinks) it is `15 mAh/day`, roughly 560 days before self-discharge, cold or alarms. The angle module and the DS18B20 draw current in the sleep window too, and the manual does not state their share, so measure a week at the real interval.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget; the sensing element is a MEMS accelerometer that measures gravity, not a gyroscope. The -LB pack is an 8500 mAh Li-SOCl₂ ER26500 + SPC1520 (130 mA continuous, 2 A for 1 s, self-discharge <1 %/year), the -LS a 3000 mAh Li-ion cell with solar panel, and the manual claims “up to 5 years” with no test conditions. The default 20-minute uplink is 72 frames a day; shortening `AT+TDC` multiplies both airtime and battery drain. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The internal antenna sits at the top of the enclosure below the cable gland shown in §1.8, so mount the node with the antenna end clear of metal: a tilt sensor is usually bolted to a steel beam, mast or hatch lever that will detune the antenna and eat the 55.8 dB free-space margin. §1.10 defines two installation directions — horizontal (back parallel to the ground) and vertical (antenna pointing down) — and the installation flag in FPort 2 records which one was chosen with `AT+INSTAL`.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+ATDC` is the alarm repeat interval in minutes; every repeat is an extra uplink while an alarm persists, so a sensor that sits outside its window for an hour at `AT+ATDC=5` adds 12 frames. `AT+AMOD=1` (change since the last uplink) is the economical alarm mode because it only fires on movement; mode 2 can remain true for hours and keep repeating. The PB15 interrupt (`AT+INTMOD`) can wake the node outside the schedule, so every pulse on that pin is an uplink — debounce the source or disable it with `AT+INTMOD=0` (`06000000`) when unused. `AT+SYNCTDC` defaults to 10 days and a time sync is a downlink, not an uplink.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino TS01-LB/LS tilting sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The -LS Li-ion pack can enter protection after storage: put the solar panel in direct sunlight to wake it before calling the unit dead (FAQ 6.1). Replace only with the specified chemistry and size, note the date, verify polarity and gasket seating, and dispose of the old cell under local rules.

### Deployment scenarios

#### Hatch or lid open-too-far alarm

Bolt the TS01 flat on the lid with the antenna end clear of the hinge steel, calibrate with `AT+CAL` / `AT+ACC`, then set `AT+INSTAL` to match §1.10. Use mode 2: `AT+AMOD=2` and `AT+XALARM=0,50` for a 50° roll window, with `AT+ATDC=30` for the repeat interval. Keep the 20-minute `AT+TDC` schedule for the normal readings.

**What to verify**: FPort 5 shows model `0x2F`, the alarm bit sets only when the lid passes the configured angle, the repeat arrives at the ATDC interval while the lid stays open, and the bit clears after the lid is closed and a new sample is sent.

#### Solar-panel tracker: pitch tracking over the day

The “power monitoring” name in the documentation index refers to this use — measuring the tilt of a panel or mount. Mount the TS01 vertically per §1.10 with the installation flag at 1, keep `AT+AMOD=1` with `AT+XALARM=2` so a 2° change since the last uplink raises the flag, and leave TDC at 20 minutes.

**What to verify**: pitch moves smoothly with the tracker angle, temperature follows ambient, and the change-detection alarm does not fire on noise (a few hundredths of a degree) — if it does, raise the threshold.

#### Warehouse rack or bridge-bearing monitoring with the datalog

Enable `AT+SYNCMOD=1` (default) and `AT+PNACKMD=1`, confirm the server supports LoRaWAN 1.0.3 MAC time, then let the node store records between polls. Poll with `31 <start> <end> <interval>` and expect at most the per-data-rate entry count in one reply.

**What to verify**: the poll reply length matches 11 bytes per entry, `0x40` marks the poll reply, timestamps are plausible UTC values, and the stored angles match the live FPort 2 frames for the same moments.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino TS01-LB/LS tilting sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                       | Likely cause                                                                             | Fix                                                                                                                                                                                                   |
| --------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Roll and pitch are swapped or inverted        | The unit is mounted on a different face than §1.9/§1.10 assume                           | Mount it per §1.10, recalibrate with `AT+CAL` + `AT+ACC`, and reset `AT+INSTAL` to match                                                                                                              |
| Angles drift after remounting                 | Calibration is stale or the bracket moved                                                | Re-run `AT+CAL`, confirm `Ax 0.00 Ay 0.00 Az 1.00` with `AT+ACC`                                                                                                                                      |
| Temperature reads −19.3 °C in a warm room     | The signed field was decoded as unsigned                                                 | Convert the 16-bit value as two’s complement before dividing by 10                                                                                                                                    |
| Angles read about 1.8× too small or too large | The manual’s ÷100 reading was used where the decoder uses ÷32768×180 (or the reverse)    | Decode one raw frame both ways against a known angle; then use the same decoder for FPort 2 and FPort 3                                                                                               |
| Alarm bit never sets                          | `AT+AMOD=0`, or the threshold form does not match the mode                               | Use `AT+AMOD=1` with one value per axis, or `AT+AMOD=2` with `min,max`                                                                                                                                |
| Flag byte reads 0x80 instead of 0x01          | The frame was triggered by the PB15 interrupt, not the alarm comparator                  | Treat bit 7 as the interrupt marker and bit 0 as the alarm                                                                                                                                            |
| History poll returns all zeros                | Empty window, or `SYNCMOD`/`PNACKMD` not set                                             | Widen the `31` window, enable `AT+PNACKMD=1`, confirm 1.0.3 MAC time                                                                                                                                  |
| Interval not what the manual says             | `AT+TDC=?` reports 30 s while §2.1 states 20 min                                         | Read back `AT+TDC=?` and the received cadence; the downlink is in seconds, the AT command in milliseconds                                                                                             |
| LED dead on the solar model                   | Li-ion protection latched after storage                                                  | Expose the solar panel to direct sunlight, then press ACT (FAQ 6.1)                                                                                                                                   |
| No uplink and no gateway traffic              | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                   |
| Join Requests visible but no Join Accept      | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                  |
| Joined, but no sensor payload                 | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x2F`, firmware `0x0100` = v1.0.0, band, sub-band and battery (`0x0B45` = 2885 mV) |
| Payload decodes to zero or impossible values  | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                 |
| Battery reading falls quickly                 | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                    |
| Downlink never arrives                        | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                       |
| Reading is plausible but drifts               | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                              |
| Configuration lost after reboot               | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                     |
| Water ingress or condensation                 | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                         |
| Device will not respond to ACT                | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                    |

### References and validation

This page was written from the Dragino Documentation Center article **TS01-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/ts01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino TS01-LB/LS tilting sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* `AT+TDC=?` answers 30000 ms = 30 s while §2.1 states a 20-minute default uplink.
* `AT+ATDC=5` (§2.6) versus `AT+ATDC=30` and downlink `0D 00 1E` = 30 (§3.3.3) for the same alarm interval.
* §2.2 says to press the button for 5 s to activate while §1.5 defines activation as longer than 3 s.
* Roll and pitch scaling is inconsistent: §2.3.2 divides by 100 (`0197` → 4.07°) while §2.5.5 and both official decoders use ÷32768×180 (`0197` → 2.24°, `0236` → 3.11°).
* The §2.5.5 example prints `0x0110/100=27.2`; 272 ÷ 100 is 2.72, and the manual’s own FPort 2 rule and the decoders divide by 10 to give 27.2 °C.
* Both official decoders decode the FPort 3 flag byte with a door-sensor `OPEN`/`CLOSE` test (`bytes[6+i] & 0x01`) instead of the manual’s `0x40` poll-reply and `0x80` no-ACK flags, and the manual’s FPort 2 size row (2+1+2+2+2+1) is 10 bytes while the same section’s neighbours describe an 11-byte frame.
* The decoders label instal flag 0 as “Level” while the manual calls it horizontal.
* The min/max comments under the mode-2 examples (“Alarm when Roll lower than 50” after `AT+XALARM=50,80`) contradict the stated rule that a non-zero pair alarms outside the window.
* §2.7 calls the antenna-down pose “horizontal” and the back-parallel-to-ground pose “vertical”, the opposite naming to the §1.10 “Horizontal” and “Vertical” installation drawings; set `AT+INSTAL` by the pose you actually used, not by the word.
* The §3.3 response row for `AT+INTMOD=2` is labelled “Set Transmit Interval”.
* §8 leaves the -LS size and weight blank and prints only the -LB box (145 × 80 × 50 mm, 225 g).
* §1.3 lists a Band 2 LF range of 410–528 MHz while the radio table gives 862–1020 MHz only.
* No IP rating appears in the specification or packing sections.
* The comparison workbook’s EXP-Tech TS01-LS row has the SKU column `EXP-R51-247` against a `TS01-LS-EU868` product URL, and the IoT-Shop TS01 line carries no SKU — confirm both by quote.
* §1.2 gives the pitch/roll accuracy (0.3°) and resolution (0.1°, 0.05° when fixed) with no test conditions and no temperature range for the angle module.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino LWL04 leak sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino CS01 current sensor](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
