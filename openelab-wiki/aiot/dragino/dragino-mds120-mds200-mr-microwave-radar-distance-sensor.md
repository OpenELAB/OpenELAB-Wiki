---
description: >-
  Dragino MDS120, MDS200 and MR-03/12/25 LoRaWAN radar distance sensor guide: 60
  GHz, 24 GHz and 80 GHz ranges, FPort 2 object frames, FPort 5 status, FPort 3
  datalog, alarm thresholds, sampling-delay c
keywords:
  - Dragino MDS120
  - Dragino MDS200
  - Dragino MR-03
  - Dragino MR-12
  - Dragino MR-25
  - LoRaWAN microwave radar sensor
  - MDS120 payload decoder
  - MDS200 object distance
  - MR-25 FMCW radar
  - MDS120 FPort 2
  - MDS200 alarm mode
  - Radar distance sensor 60 GHz
  - Dragino MDS battery life
  - MDS200 datalog
  - Dragino radar troubleshooting
---

# Dragino MDS120, MDS200 and MR-03/12/25 LoRaWAN Radar Sensors: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This guide covers the LoRaWAN **MDS120-LB/LS**, **MDS200-LB/LS** and **MR-03/12/25-LB/LS**, ordered in the EU868-style form `MDS120-LB-XX`, `MDS200-LS-XX`, `MR-12-LB-XX` and so on. It excludes the cellular **MDS200-CS/NS**, **MR-03-CB/NB** and **MR-12-NB**, and the separate **LMDS120** retail listing. Check FPort 5: MDS120 reports `0x2A`, MDS200 `0x2B`, and MR-03/12/25 also reports `0x2A` — the same code as MDS120 — so identify an MR by its order label and 80 GHz specification, not the model byte alone.
{% endhint %}

### What Dragino MDS and MR radar distance sensors is — and what it is not

This family is Dragino's frequency-modulated continuous-wave (FMCW) radar line. The **MDS120** is a 60 GHz short-range sensor for 15 cm to 12 m; the **MDS200** is a 24 GHz, two-object sensor for 0.5–20 m with a configurable distance alarm; and the **MR-03/12/25** are 80 GHz sensors for 3, 12 and 25 m with 1 mm resolution and a 7.6° beam. They all run Class A LoRaWAN and report live readings on FPort 2, status on FPort 5 and logged readings on FPort 3.

**Why radar instead of laser or ultrasound.** Radar sees through darkness, dust and light rain, and does not need a clean optical window in the way an LDS does. MDS200 can report two objects in its 78° × 23° fan, which is useful for a bin or a sump where the nearest return may be a lid, an agitator or the tank wall. The MR's narrow 7.6° cone is the choice for a tall, narrow silo: at 25 m it is far narrower than an ultrasonic or wide radar beam.

**What it is not.** The MDS200 is not a people counter or a precision level gauge at 0.1 m accuracy; its value is presence, proximity and two-object detection. The MDS120 is not a 20 m sensor and its range depends on the v1.3 distance/accuracy selection. Radar also sees through some plastics but not through a steel tank wall, and a metal agitator or a moving lid inside the beam will become the nearest object. The MR model byte shared with MDS120 is a commissioning trap, not a variant option.

### Variant, probe and order-code matrix

Each LoRaWAN family has -LB (primary cell) and -LS (solar + Li-ion) versions, with regional suffixes.

| Model        | Radar / range               | Accuracy and resolution | Beam (H × V) | FPort 5 code | Frames                                   |
| ------------ | --------------------------- | ----------------------- | ------------ | ------------ | ---------------------------------------- |
| MDS120-LB/LS | 60 GHz FMCW, 15–1200 cm     | ±(2 cm + S·0.3 %), 1 cm | 25° × 23°    | `0x2A`       | FPort 2 8 B; FPort 3 11 B                |
| MDS200-LB/LS | 24.000–24.500 GHz, 0.5–20 m | ±0.1 m, 0.01 m          | 78° × 23°    | `0x2B`       | FPort 2 8 B, two objects; FPort 4 config |
| MR-03-LB/LS  | 80 GHz FMCW, 200–3000 mm    | ±20 mm, 1 mm            | 7.6° × 7.6°  | `0x2A`       | FPort 2 8 B; FPort 3 11 B                |
| MR-12-LB/LS  | 80 GHz FMCW, 200–12000 mm   | ±20 mm, 1 mm            | 7.6° × 7.6°  | `0x2A`       | same                                     |
| MR-25-LB/LS  | 80 GHz FMCW, 200–25000 mm   | ±20 mm, 1 mm            | 7.6° × 7.6°  | `0x2A`       | same                                     |

`S` is the measured distance in the MDS120 accuracy formula. The MR family has a 200 mm lower limit: the manual says values at or below 200 mm are returned as `0x00C8`, and `0x0000` means no sensor. MDS200's two special distances are `0x0001` (probe not detected) and `0x0002` (reading invalid). Order suffixes cover the usual Dragino regional bands; cellular variants are separate products and excluded from this page.

### Official specifications

| Parameter     | Official figure                                                                        |
| ------------- | -------------------------------------------------------------------------------------- |
| Protocol      | LoRaWAN 1.0.3, OTAA, Class A                                                           |
| Bands         | 862–1020 MHz (LoRaWAN variants)                                                        |
| Radio         | +22 dBm output, −139 dBm receiver sensitivity                                          |
| Supply        | built-in 2.5–3.6 V battery; -LB 8500 mAh Li-SOCl₂; -LS solar + 3000 mAh Li-ion         |
| Consumption   | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm; 130 mA continuous, 2 A pulse |
| Temperature   | node −40…85 °C; consult the probe/radar installation section for local limits          |
| MDS120 radar  | 60 GHz FMCW, 15–1200 cm, ±(2 cm + S·0.3 %), 1 cm resolution, 25° × 23°                 |
| MDS200 radar  | 24.000–24.500 GHz FMCW, 0.5–20 m, ±0.1 m, 0.01 m resolution, 78° × 23°                 |
| MR radar      | 80 GHz FMCW; 0.2–3/12/25 m, ±20 mm, 1 mm resolution, 7.6° × 7.6°                       |
| Configuration | BLE 5.1, UART, LoRaWAN downlinks and OTA; alarm and sampling options vary by model     |
| Packing       | device, antenna and leaflet; published size and weight are blank in the manuals        |

The 60 GHz, 24 GHz and 80 GHz front ends are not interchangeable. MDS120's 15 cm lower limit makes it the close-range choice, MDS200's 0.5–20 m and two-object frame suit a tank or hopper, and MR's 25 m maximum with ±20 mm accuracy and 7.6° beam suits a narrow shaft. The manuals publish battery and radio figures for the whole family, but not radar acquisition energy, laser/radar class, or a calibration interval.

### Specifications the manual does not publish

The manuals leave several figures blank. There is **no radar acquisition current, scan time or energy per measurement**, so the battery arithmetic cannot include the sensor front end. **No flash capacity, retention time or maximum record count** is published, although the MDS120/MR manuals state each FPort 3 entry is 11 bytes and frame count depends on data rate. **No packing size or weight** is filled in, and **no MTBF or calibration interval** is stated. MDS200 does not publish an accuracy figure in dB or a false-alarm probability. MDS120 v1.3 describes parameters that exist only in newer firmware but does not state the minimum firmware on the label.

### Retailer claims versus the official manual

Resellers mix LoRaWAN sensors, cellular variants and a different LMDS listing, so the order code is the safe identifier.

| Retailer | Listing                        | Listed price                     | Status                                             |
| -------- | ------------------------------ | -------------------------------- | -------------------------------------------------- |
| IoT-Shop | DG-LMDS120-868                 | €130.78                          | LMDS120 retail listing, separate from MDS120-LB/LS |
| IoT-Shop | Dragino MDS120 Distance Sensor | €184.33                          | MDS120 family, band not stated                     |
| IoT-Shop | DG-MDS200-CS-GE                | €178.38                          | cellular MDS200-CS, excluded                       |
| EXP-Tech | MDS120-LB-EU868                | €125.00                          | battery MDS120                                     |
| EXP-Tech | MDS120-LS-EU868                | €134.10                          | solar MDS120                                       |
| EXP-Tech | MDS200-LS-EU868                | €136.70                          | solar MDS200                                       |
| EXP-Tech | MDS200-NS-GE                   | €149.00                          | NB-IoT MDS200-NS, excluded                         |
| EXP-Tech | MDS200-LB-EU868                | €128.80                          | battery MDS200                                     |
| Antratek | MDS200-LB-EU868                | €117.81 incl. / €99.00 excl. VAT | battery MDS200                                     |
| Antratek | MR-03-LB-EU868                 | €201.11 / €169.00                | LoRaWAN MR-03                                      |
| Antratek | MR-03-CB-GE                    | €224.91 / €189.00                | cellular, excluded                                 |
| Antratek | MR-03-NB-GE                    | €213.01 / €179.00                | NB-IoT, excluded                                   |
| Antratek | MR-12-LB-EU868                 | €236.81 / €199.00                | LoRaWAN MR-12                                      |
| Antratek | MR-12-NB-GE                    | €248.71 / €209.00                | NB-IoT, excluded                                   |
| Antratek | MR-25-LB-EU868                 | €332.01 / €279.00                | LoRaWAN MR-25                                      |

Prices are listing snapshots, not quotes. IoT-Shop listed no MDS200-LB, MR or MDS120-LS; EXP-Tech listed no MR; Antratek listed no MDS120, MR-25 NB or MDS200-LS at the time of the survey. Antratek's two figures are inclusive and exclusive VAT. The MR-03-CB/NB, MR-12-NB and MDS200-CS/NS are cellular radios with a different payload path and no LoRaWAN fallback; do not order them for a LoRaWAN network.

### The official illustrations: what each figure shows

![Dragino MDS120-LB/LS microwave radar sensor](https://wiki.dragino.com/assets/images/image-20240106114023-3-f8aec3f167fdef3789315261a57c2170.png)

_The MDS120 with its radar face, LoRaWAN antenna and cable gland; the -LB and -LS share the housing. Source: Dragino MDS120-LB/LS §1.1._

![MDS120 DS18B20 wiring](https://wiki.dragino.com/assets/images/1760148519966-615-25a794e821a670a00db6ebe0e0c3cbea.jpg)

_The optional DS18B20 connection to VBAT, GND and ONE\_WIRE on the MDS120 motherboard. Source: Dragino MDS120-LB/LS §1.10._

![MDS120 FPort 5 device status](https://wiki.dragino.com/assets/images/MDS120-lb-0c33375171cdd6011c509d563fc108e0.png)

_The seven-byte status frame: model 0x2A, firmware, band, sub-band and battery 3.056 V. Source: Dragino MDS120-LB/LS §2.3.1._

![MDS120 FPort 2 distance decoded](https://wiki.dragino.com/assets/images/image-20230203142732-5-889e62ceb2b9de06a0b984b4a041c9da.png)

_The TTN live-data parse of the 8-byte frame: battery 3.054 V, 330 mm distance, interrupt 0, DS18B20 26.1 °C and sensor flag. Source: Dragino MDS120-LB/LS §2.3.2._

![MDS120 TTN payload formatter](https://wiki.dragino.com/assets/images/image-20250411172418-9-5b4ee18915dbbb3e33543c318957a395.jpeg)

_The TTN v3 JavaScript formatter used to decode the MDS120 FPort 2 frame. Source: Dragino MDS120-LB/LS §2.3.4._

![MDS120 Unix timestamp conversion](https://wiki.dragino.com/assets/images/image-20250411172607-15-cb3bc431221012f8c0a3ad05c40796b2.jpeg)

_The manual's epoch-converter example for AT+TIMESTAMP and the 2021-01-29 timestamp. Source: Dragino MDS120-LB/LS §2.6.3._

![Dragino MDS200-LB/LS radar sensor](https://wiki.dragino.com/assets/images/image-20240106151314-2-d36bb0aa40bc73269de2d13c72ea4417.png)

_The MDS200: a 24 GHz two-object radar with a separate probe head on its cable and the LoRaWAN enclosure. Source: Dragino MDS200-LB/LS §1.1._

![MDS200 radar beam](https://wiki.dragino.com/assets/images/image-20250414140627-2-27a2887d2e1164d70ddac8335f24b61b.jpeg)

_The MDS200 measurement angle: 78° horizontal and 23° vertical, the fan used to find Object 1 and Object 2. Source: Dragino MDS200-LB/LS §1.5._

![MDS200 FPort 5 device status](https://wiki.dragino.com/assets/images/MDS200-port5-9db39e27ba304aa142609dd65c42228f.png)

_The MDS200 status frame, confirming model 0x2B, firmware, band, sub-band and battery. Source: Dragino MDS200-LB/LS §2.3.1._

![MDS200 FPort 4 configuration reply](https://wiki.dragino.com/assets/images/image-20250414160655-12-67f9c77151e8cdc48a9d8550e5c45a22.jpeg)

_The sensor-configuration frame returned after downlink 26 02: TDC, alarm interval, alarm settings and interrupt settings. Source: Dragino MDS200-LB/LS §2.3.2._

![MDS200 three-object beam illustration](https://wiki.dragino.com/assets/images/image-20250414160628-11-593b4b48349937679c76358996a89a7d.jpeg)

_The manual's illustration of returns at different ranges inside the wide fan; the payload carries the nearest two, and alarm logic uses Object 1. Source: Dragino MDS200-LB/LS §2.3.3._

![MDS200 FPort 3 datalog frames](https://wiki.dragino.com/assets/images/image-20230803101154-2-c0c1695d584dc069bbeeca0a33d45f75.png)

_The TTN live-data view of stored MDS200 records, with the poll flag and timestamps. Source: Dragino MDS200-LB/LS §2.3.4._

![Dragino MR-03/12/25-LB/LS 80 GHz radar sensor](https://wiki.dragino.com/assets/images/1761118048468-565-05d1931b43032ea3cc601d6b011c6384.png)

_The MR family: a compact metal radar head on a cable connected to the LoRaWAN enclosure. Source: Dragino MR-03/12/25-LB/LS §1.1._

![MR radar mechanical dimensions](https://wiki.dragino.com/assets/images/1761118510046-788-bdfc55501c4d867a8f86ac7fc0e4d9ca.png)

_The MR probe outline and mounting dimensions, including the M20×1.5/M12×0.75 threads and 70 mm flange. Source: Dragino MR-03/12/25-LB/LS §1.10._

![MR measurement starting point](https://wiki.dragino.com/assets/images/1764895921925-970-4ba3a89bb82c48f34844fc26740f6ada.png)

_The MR manual's reference plane for the measurement: distance is measured from the marked front face, not the cable entry. Source: Dragino MR-03/12/25-LB/LS §1.11._

![MR FPort 2 distance decoded in TTN](https://wiki.dragino.com/assets/images/1764762270997-445-64664b4e5324b859201dd42fcd9ebda1.png)

_A 0.17 m MR reading in TTN with battery 3.068 V, interrupt 0, DS18B20 32.76 °C and sensor flag 1. Source: Dragino MR-03/12/25-LB/LS §2.3.2._

![MR FPort 5 device status](https://wiki.dragino.com/assets/images/1764844054392-211-a14f6c4c2aeaa94f3326ff1b84cb7fff.png)

_The MR status frame with the shared model byte 0x2A, firmware, band, sub-band and battery 3.27 V. Source: Dragino MR-03/12/25-LB/LS §2.3.1._

![MR FPort 3 datalog example](https://wiki.dragino.com/assets/images/1764849160918-102-dade21dd8265419ee5125020ae74bc3f.png)

_The FPort 3 reply to poll 31 69317298 69317478 05, with eight 11-byte entries and the 200 mm sentinel. Source: Dragino MR-03/12/25-LB/LS §2.6.5._

### Package contents, packing and the ACT button

The carton contains the radar sensor with its antenna, a quick-start leaflet and the registration label. The -LB version has the ER26500 + SPC1520 primary pack; the -LS replaces it with the solar panel and 3000 mAh Li-ion cell. All three manuals leave device and carton size/weight blank, so the only reliable shipping figure comes from the distributor's label.

The ACT button has three documented behaviours: 1–3 seconds sends an uplink and wakes BLE; more than 3 seconds activates the node, flashes the green LED five times, enters OTA for three seconds and then joins; five presses puts it into deep sleep with a red LED. On a solar unit with no LED, expose the panel to direct sun first — the Li-ion protection circuit may have tripped in storage. The button does not clear LoRaWAN credentials. Record the DevEUI, JoinEUI and AppKey, and inspect the radome and cable gland before mounting.

### Uplink payload: bytes, sentinels and worked decodes

The family shares FPort 5 status, but FPort 2 differs: MDS120 and MR carry one distance plus an optional DS18B20; MDS200 carries two object distances and an alarm byte. The models also differ in units: MDS120 is millimetres, MDS200 is centimetres and MR is millimetres. Decode by model, not by frame length.

**FPort 5 — device status (7 bytes, all).** Byte 0 model (`0x2A` MDS120/MR, `0x2B` MDS200); bytes 1–2 firmware; byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/-2/-3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869); byte 4 sub-band; bytes 5–6 battery in mV (`0x0B45` = 2885, `0x0B49` = 2889). Query with `26 01`.

**MDS120 FPort 2 — 8 bytes.**

| Offset | Bytes | Field                                                             |
| ------ | ----- | ----------------------------------------------------------------- |
| 0–1    | 2     | battery; decoder masks `0x3FFF`                                   |
| 2–3    | 2     | distance in mm; `0x0DC6` = 3526 mm; `0x3FFF` or `0x0000` invalid  |
| 4      | 1     | interrupt flag                                                    |
| 5–6    | 2     | DS18B20: `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C, `0x0CCC` = none |
| 7      | 1     | sensor flag                                                       |

MDS120's TTN example decodes battery 3.054 V, distance 330 mm, interrupt 0, DS18B20 26.1 °C and a valid sensor flag. The optional DS18B20 wires to VBAT, GND and ONE\_WIRE as shown in the wiring figure; without it the temperature slot is `0x0CCC`.

**MDS200 FPort 2 — 8 bytes, two objects.**

| Offset | Bytes | Field                                                                |
| ------ | ----- | -------------------------------------------------------------------- |
| 0–1    | 2     | battery in mV                                                        |
| 2–3    | 2     | Object 1 distance in cm (`0x0073` = 115 cm)                          |
| 4–5    | 2     | Object 2 distance in cm                                              |
| 6      | 1     | bits 7–2 DALARM counter, bit 1 distance alarm, bit 0 interrupt alarm |

`0x0001` on object 1 means no probe detected; `0x0002` means the reading exceeds the valid range. Alarm mode follows the closest object (Object 1). The 78° horizontal fan and 23° vertical fan can include a tank wall or an agitator; move the sensor until the first object is the surface you intend to measure. The FPort 4 reply (sent after `26 02`) carries `TDC(3 s) | ATDC(1 min) | Alarm settings(4) | Interrupt settings(1)`.

**MR-03/12/25 FPort 2 — 8 bytes.**

| Offset | Bytes | Field                                                            |
| ------ | ----- | ---------------------------------------------------------------- |
| 0–1    | 2     | battery                                                          |
| 2–3    | 2     | distance in mm; `0x00C8` = 200 mm sentinel for invalid/too close |
| 4      | 1     | digital interrupt                                                |
| 5–6    | 2     | DS18B20; `0x0CCC` when absent                                    |
| 7      | 1     | sensor flag                                                      |

The ranges are 200–3000 mm (MR-03), 200–12000 mm (MR-12) and 200–25000 mm (MR-25). The prose says values at or below 200 mm are reported as `0x00C8`; the manual's example line has a typo `00CB(H) = 200`. Use `0x00C8` in a decoder and treat it as invalid, not as a real 20 cm reading. The 80 GHz radar's 7.6° × 7.6° beam is much narrower than MDS200's, so it is the better fit for a tall vessel.

**FPort 3 — flash history.** MDS120 and MR store the FPort 2 frame without the framing: `BAT(2) | Distance(2) | TempC_DS18B20(2) | poll/no-ACK and interrupt flags(1) | Unix timestamp(4)` = 11 bytes. Poll with `31 <start:4> <end:4> <interval:1>`. MR's manual uses `31 69317298 69317478 05` for 2025-12-04 11:38–11:46 at five-second intervals and returns eight entries. The first, `0D48 00C8 0CCC 40 693172A0`, is battery `0x0D48` = 3400 mV, distance 200 mm (invalid sentinel), no DS18B20, flags `0x40` (poll reply, no interrupt), timestamp 2025-12-04 11:38:08. An empty window returns eleven zero bytes. US915 payload limits are DR0 one entry, DR1 four, DR2 eleven, DR3 twenty-two.

**MDS200 FPort 3.** The MDS200 manual does not publish a different per-entry table; its stored samples are read through the same poll command and are best treated as raw FPort 2 measurements with timestamps. Do not reuse the MDS120/MR 11-byte decoder on MDS200: its FPort 2 includes two object distances and no DS18B20.

### Configuration: AT commands and downlinks

The shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) apply across the family. The table shows the model-specific controls.

| Task                           | AT command                                                 | Downlink                                                                         |
| ------------------------------ | ---------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Transmit interval              | `AT+TDC=<ms>`                                              | `01` + 3 bytes (`0100003C` = 60 s)                                               |
| Interrupt mode                 | `AT+INTMOD=0…3` (0 off, 1 both edges, 2 falling, 3 rising) | `06` + 3 bytes (`06000003` = rising)                                             |
| MDS200 alarm interval          | `AT+ATDC=<min>` (default 1 min)                            | `0D` + 1 byte (`0D02` = 2 min)                                                   |
| MDS200 alarm distance          | `AT+ALARMC=<low>,<high>` cm                                | `A2` + 4 bytes (`A2006400C8` = 100–200 cm)                                       |
| MDS200 enter/exit alarm        | `AT+ALARM=1` / `0`                                         | `A301` enter, `A300` exit                                                        |
| MDS120 v1.3 detection distance | `AT+SMDD=5` or `10`                                        | `B305` 5 m, `B30A` 10 m                                                          |
| MDS120 v1.3 accuracy           | `AT+SAL=0` 10 mm, `1` 5 mm, `2` 2 mm                       | `B400`, `B401`, `B402`                                                           |
| MDS120 v1.3 sampling speed     | `AT+SSL=0…2`                                               | `B500` slow, `B501` normal, `B502` fast                                          |
| MDS120 command delays          | `AT+CD1EL=<ms>`, `AT+CD2EL=<ms>`                           | `B601F4` = 500 ms, `B703E8` = 1000 ms                                            |
| MR calibration                 | `AT+RSWRITE=<hex>`                                         | `E2` + up to 10 bytes                                                            |
| MR print / clear log           | `AT+PDTA`, `AT+PLDTA`, `AT+CLRDTA`                         | `A301` clear                                                                     |
| Set clock                      | `AT+TIMESTAMP=<unix>`                                      | `30 60 13 7A FD 00`                                                              |
| Status / config / poll         | —                                                          | `2601` → FPort 5; `2602` → FPort 4 (MDS200); `31 <start:4> <end:4> <interval:1>` |

**MDS120 v1.3 distance, accuracy and timing are a set.** `AT+SMDD=10` or downlink `B30A` selects 10 m; `AT+SAL=1` selects 5 mm accuracy and `B402` selects 2 mm, which automatically limits the maximum distance to 2.5 m. Set the command delays to match: `AT+CD1EL=500` with `AT+CD2EL=2000` for 5 m, or `1000` and `3000` for 10 m. If the AT command is rejected, the console can return `ff od bl bd 00 00`; the manual calls that invalid modification. `AT+DQUE?` queries the parameters. The sampling speed (`AT+SSL`) and accuracy interact with energy per scan, so benchmark a full cycle after changing them.

**MDS200 alarm mode.** `AT+ALARMC=100,200` arms an alarm below 100 cm or above 200 cm; the limits are 50 cm and 2000 cm. In alarm mode the node transmits at `AT+ATDC` (default one minute) for up to 60 uplinks; `A301` enters the mode and `A300` exits it. Alarm logic watches Object 1 only. The FPort 2 status byte carries a six-bit DALARM counter plus separate distance-alarm and interrupt-alarm bits, so a value near 200 cm is not the only evidence that an alarm fired.

**MR calibration and logging.** The MR supports a sensor calibration correction through `AT+RSWRITE`: the manual's example sends `0106006B0064F9FD` to add 100 units, and a negative correction uses two's-complement hex such as `FF9C`. Positive corrections are limited to 0–1000. The same family provides `AT+PDTA=1,1` to print a page, `AT+PLDTA=5` to print the last entries and `AT+CLRDTA` or `A301` to clear flash. `AT+5VT=<ms>` controls the switched power output; the downlink is `07` plus two bytes.

**Time and logging.** `AT+PNACKMD=1` stores uplinks that do not receive an ACK and replays them after the next ACK; `AT+SYNCMOD=1` sends `DeviceTimeReq` after join, requiring a LoRaWAN 1.0.3 network such as TTN v3, ChirpStack or Loriot. TTN v2 drops the frame. `AT+SYNCTDC` defaults to ten days; set the clock with `AT+TIMESTAMP=<unix>` or `30` plus four bytes. Do not poll a window before the clock is synchronised — an empty window returns eleven zero bytes, which looks like a dead logger.

### Downloads and technical documents

| Resource                      | Link                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------- |
| MDS120 decoder folder         | https://github.com/dragino/dragino-end-node-decoder/tree/main/MDS120-LB             |
| MDS200 and MR decoder folders | https://github.com/dragino/dragino-end-node-decoder/tree/main/MDS200-LB · /MRxx\_LB |
| Full decoder repository       | https://github.com/dragino/dragino-end-node-decoder                                 |
| MDS120 manual                 | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/mds120-lb/  |
| MDS200 manual                 | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/mds200-lb/  |
| MR-03/12/25 manual            | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/mr-lb/      |
| Firmware and flash tools      | https://www.dragino.com/downloads/                                                  |
| Battery information           | Dragino "Battery Info & Power Consumption Analyze", linked from each manual's §4    |
| Dragino support               | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                |

The decoders are not interchangeable. MDS120 and MR have an 8-byte FPort 2 with one distance and DS18B20, but the units differ (mm both) and the MR's 200 mm sentinel and shared `0x2A` model code require care. MDS200 has two object distances in centimetres and a different alarm byte, so a one-distance decoder will silently misreport it.

### Frequently asked questions

**Why does FPort 5 show the same model code for MDS120 and MR?** Both use `0x2A`. The status frame also carries firmware, band and battery but no orthogonal model field. Confirm the order label or the radar frequency (60 GHz versus 80 GHz); do not select a decoder solely from model byte.

**Why does MDS200 show two objects, one of them the tank wall?** The 24 GHz beam is 78° wide, so the nearest return may be a wall, lid or agitator. Object 1 is the closest and is the only object used by the alarm; move the sensor so Object 1 is the intended surface. Object 2 may legitimately be a second surface in the beam.

**Why is the MDS120 reading `0x3FFF` or `0x0000`?** `0x3FFF` is the invalid-distance sentinel and `0x0000` means no return. Check that the target lies in 15–1200 cm, that the radome is clear, and that v1.3 did not put the sensor in 2 mm accuracy mode, which limits maximum distance to 2.5 m.

**Why does the MR report exactly 200 mm below 0.2 m?** The MR clamps every reading at or below 200 mm to the invalid sentinel `0x00C8`. The manual's `00CB` sample is a typographical error. Treat 200 mm as invalid; do not install an MR where the target can come closer than 20 cm.

**Why did MDS200 alarm mode run the battery down?** Alarm mode uses `AT+ATDC`, default one minute, for up to 60 uplinks. A shopping-centre tank that sits outside its band all afternoon will keep the radio busy. Narrow the alarm window, lengthen `ATDC`, or disable alarm mode with `A300` after commissioning.

**Why did changing `AT+SMDD` not stick on v1.3?** Set `AT+SAL` and the command delays together: 500/2000 ms for 5 m, 1000/3000 ms for 10 m, and remember `SAL=2` forces 2.5 m. If the response begins with `ff`, the sensor rejected the change. Verify with `AT+DQUE?`, not just an `OK`.

**Why does the history poll return eleven zero bytes?** No entries exist in that window, or time has not synchronised. Enable logging, join a LoRaWAN 1.0.3 network that answers `DeviceTimeAns`, or set the clock with `AT+TIMESTAMP`. Then poll a window during which the node was awake.

**Why no LED on an MDS200-LS after storage?** The Li-ion protection circuit may have tripped. Expose the solar panel to direct sun, then press the ACT button for 1–3 seconds. A primary-cell model has a battery pack but no solar recharge path.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino MDS and MR radar distance sensors is a LoRaWAN 1.0.3 Class A family of frequency-modulated continuous-wave radar distance sensors reporting objects on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino MDS and MR radar distance sensors the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm on all LoRaWAN variants; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `mds-radar-distance-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. All three families join with OTAA and run Class A by default: the receiver opens after an uplink, so a configuration or poll downlink waits for the next transmission. Configure LoRaWAN 1.0.3 and the correct regional plan, then enter the DevEUI, JoinEUI and AppKey from the label. The radar runs locally and stores samples in flash; the network only receives the frames the node chooses to send.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/MDS120-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live distance frame and **FPort 5** is the seven-byte status reply to downlink `26 01`. **FPort 3** carries the FPort 2 frames stored in flash. On MDS200, **FPort 4** returns the sensor configuration after `26 02`; MDS120 and MR have no FPort 4 configuration frame. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes in the MDS120 and MR manuals, and in MDS200 §2.4; MDS200 §2.3.3 contradicts this with "every 1 hour (TDC time)", so read back `AT+TDC=?` before deployment. MDS200 alarm mode defaults to one uplink per minute for up to 60 uplinks. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB version contains an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel and a **3000 mAh Li-ion** cell. The manuals publish **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), a 130 mA continuous ceiling and a 2 A one-second boost. Assume one uplink every 20 minutes — 72 a day — and 0.3 s of radio airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` transmitting.

That is `0.87 mAh/day`, and `8500 ÷ 0.87` is about `9,770 days`, or `26.8 years`. The radar's acquisition current is not in the manual, so this is a **floor**. MDS200 alarm mode at one uplink per minute multiplies the radio term by three; MDS120's 5 m/10 m and 2 mm modes add acquisition time. Never quote the arithmetic as a guarantee of the five-year headline.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm on all LoRaWAN variants maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The three families use the same +22 dBm LoRaWAN radio and −139 dBm receiver. The radar front end differs sharply: MDS200 exposes two objects and can enter a one-minute alarm mode, while MR uses an 80 GHz front end with millimetre resolution. Published sleep and transmit current do not include radar acquisition, so the battery estimate must be treated as a lower bound. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Radar tolerates dust, darkness and a dirty window much better than a laser, but it does not bend around metal. A 24 GHz or 60 GHz signal is absorbed by water and reflected by steel, so mount the sensor away from tank walls and check the beam's 78° × 23° (MDS200) or 25° × 23° (MDS120) footprint. Keep the LoRa antenna clear of the same steelwork; 55.8 dB of free-space margin vanishes behind a hopper.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

On MDS120 v1.3, accuracy and detection distance are coupled: selecting 2 mm accuracy (`AT+SAL=2`) automatically drops the maximum detection distance to 2.5 m. The command delays `AT+CD1EL` and `AT+CD2EL` must also match the selected range — 500/2000 ms for 5 m and 1000/3000 ms for 10 m — or the stored maximum is not changed. These settings change energy per scan as well as range, so log a real sample before estimating life.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino MDS and MR radar distance sensors; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The -LB cell is a non-rechargeable Li-SOCl₂ pack. Keep within the 130 mA continuous and 2 A pulse limits; never charge it or substitute a mismatched cell. The -LS Li-ion pack can be asleep on a flat cell and show no LED until the solar panel sees direct sun. A radar sensor mounted high on a tank should have a safe way to reach the ACT button and battery compartment before it is commissioned.

### Deployment scenarios

#### A 12 m sump: MDS120, but check the accuracy mode

An MDS120 at the top of a 12 m sump, centred over the water and aimed down. Set `AT+TDC` to the site's change rate — 20 minutes is the manual default but a wet well that fills in an hour needs shorter. If level precision matters, select 5 mm or 2 mm accuracy, remembering that 2 mm limits the maximum range to 2.5 m and that the delay commands must be matched.

**What to verify**: the target is beyond 15 cm and inside the selected distance; the signal is not `0x3FFF`; the FPort 2 distance and DS18B20 reading move only when the surface moves. Run the TTN decoder and check the optional temperature slot is `0x0CCC` or a plausible temperature, not random bytes.

#### A 20 m bin or hopper: MDS200 with an alarm band

MDS200 is the wide-beam, two-object option. Mount it so the 78° × 23° fan contains the waste surface but not the lift mechanism at rest. Set `AT+ALARMC=100,200` for a band 1–2 m from the sensor, and set `AT+ATDC` to a cadence that the battery can tolerate. Probe 1 is the closest object and the only one the alarm watches; observe both distances before enabling alarm mode.

**What to verify**: Object 1 settles on the intended surface, `0x0001`/`0x0002` do not appear in normal operation, and the status byte's alarm bits match a deliberate hand stop. Check that FPort 4 configuration matches the TDC and alarm interval, and that an `A300` exit really returns the node to its normal schedule.

#### A narrow 25 m silo: MR-25 and the 7.6° cone

For a tall, narrow vessel, the MR-25's 7.6° beam creates a much smaller footprint at 25 m than a 78° MDS200. Keep the 200 mm lower limit in mind: a full silo that reaches within 20 cm will read 200 mm sentinel. The sensor must be mounted rigidly; a swinging cable or loose bracket can move the aim by more than the beam angle over 25 m.

**What to verify**: FPort 5 says `0x2A` and the label says MR-25; the 1 mm resolution is stable against a fixed reference; the DS18B20 field reads `0x0CCC` if no probe is fitted. Poll FPort 3 after a simulated outage and confirm the timestamp and distance entries match the TTN live feed. Remember that the manual's `00CB = 200` line is a typo; your decoder must use `0x00C8`.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino MDS and MR radar distance sensors. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                        |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MDS200 distance reads 0x0001 or 0x0002       | No probe detected, or reading outside the valid range                                    | Check beam clearing, target distance and 0.5–20 m limits                                                                                                                                                   |
| MDS200 Object 1 is the tank wall             | 78° × 23° beam sees the nearest metal surface                                            | Reposition or shroud the sensor; Object 1 is the alarm object                                                                                                                                              |
| MDS120 returns 0x3FFF or 0x0000              | Invalid return or no target                                                              | Check 15–1200 cm range, radome and v1.3 distance/accuracy setting                                                                                                                                          |
| MR reads exactly 200 mm at close range       | Values at or below 200 mm clamp to `0x00C8`                                              | Treat as invalid; mount so the target stays beyond 20 cm                                                                                                                                                   |
| MDS120 and MR look identical in FPort 5      | Both report model `0x2A`                                                                 | Identify by order label and 60 GHz versus 80 GHz spec; choose the right decoder                                                                                                                            |
| Alarm mode drains the battery                | `AT+ATDC` defaults to 1 minute for 60 uplinks                                            | Widen thresholds, lengthen ATDC, exit with A300 after tests                                                                                                                                                |
| v1.3 distance change does not stick          | Accuracy and delay settings are inconsistent                                             | Use SAL 0/1/2 with 500/2000 or 1000/3000 ms delays; verify `AT+DQUE?`                                                                                                                                      |
| Datalog poll returns 11 zero bytes           | Empty window or clock not synchronised                                                   | Enable PNACKMD, sync DeviceTimeReq on LoRaWAN 1.0.3, or set TIMESTAMP                                                                                                                                      |
| Sampling-speed downlink does nothing         | Manual prints `0xB4` in the text for `AT+SSL`                                            | Use `AT+SSL` or downlink `B5`; `B4` is accuracy                                                                                                                                                            |
| -LS no LED after storage                     | Li-ion protection tripped                                                                | Expose solar panel to direct sunlight and retry ACT                                                                                                                                                        |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                        |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                       |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and inspect FPort 5: model `0x2A` for MDS120 or MR, `0x2B` for MDS200, plus firmware, band, sub-band and battery |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                      |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                         |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                            |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                   |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                          |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                              |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                         |

### References and validation

This page was written from the Dragino Documentation Center article **MDS120-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/mds120-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino MDS and MR radar distance sensors was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Six source details need handling.** First, MDS200 §2.3.3 says the measurement uplink is sent every 1 hour, while §2.4 and the command chapter say the default is 20 minutes; treat the command response as authoritative. Second, MR-03/12/25 FPort 5 reports model `0x2A`, the same value as MDS120, so the model byte cannot distinguish them. Third, the MR payload table labels the final byte "Sensor Flag" and its text calls it an ultrasonic sensor, although the product is an 80 GHz radar. Fourth, the MR manual's example says `00CB(H) = 200 mm`, but `0x00CB` is 203; the sentinel the prose and decoder use is `0x00C8` = 200, and all values at or below 200 mm are invalid. Fifth, MDS200's FPort 4 is a configuration-reply frame, not a measurement, and is only sent after `26 02`. Sixth, the MDS120 command chapter has a copy-paste error: the sampling-speed downlink is written as `0xB4` in the text but `0xB5` in its examples; use `B5` for `AT+SSL` and `B4` for `AT+SAL`.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LDS LiDAR sensors](dragino-lds12-lds25-lds40-lidar-distance-sensor.md) · [Dragino DDS ultrasonic sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [Dragino PS-LB pressure sensors](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
