---
description: >-
  Dragino WSC2-L and WSC2-Compact-LS LoRaWAN weather station transmitter guide:
  WSS-08, WSS-09 and WSS-2x sensors, DR-THP-6P, DR-IL-6P and DR-RG-6P kit
  sensors, FPort 2 segment payload, FPort 5 status,
keywords:
  - Dragino WSC2-L
  - WSC2-Compact-LS
  - Dragino weather station
  - WSC2 LoRaWAN transmitter
  - Dragino WSS-09
  - Dragino WSS-08 rain gauge
  - Dragino WSS-22 wind sensor
  - DR-THP-6P sensor
  - DR-IL-6P illuminance
  - DR-RG-6P rain gauge
  - WSC2 FPort 2 decoder
  - WSC2 payload decoder
  - Dragino AT+DYSENSOR
  - WSC2 1-to-3 cable
  - Dragino AT+WINDMOD
  - WSC2 external 12V power
  - Dragino weather station kit
  - WSC2 troubleshooting
---

# Dragino WSC2-L and WSC2-Compact-LS LoRaWAN Weather Station Transmitters: FPort 2 Decode and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **WSC2-L** (`WSC2-L-XX`) and **WSC2-Compact-LS** (`WSC2-Compact-LS-XX`), where `XX` is AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470. Both are **transmitters only**: weather sensors are ordered separately. The cellular WSC2-N-GE, WSC2-C-GE, WSC2-Compact-CS-GE and WSC2-Compact-NS-GE (NB-IoT/LTE-M, no SIM) are excluded, as is the older WSC1-L.
{% endhint %}

### What Dragino WSC2 weather station transmitter is — and what it is not

The WSC2 is the **transmitter** half of a Dragino weather station, not the station itself. Two generations share the name. The **WSC2-L** is the larger outdoor main unit: a 12 V input recharges a 1000 mAh Li-ion backup, a five-pin sensor bus carries RS485 Modbus plus one pulse input, and a supplied 1-to-3 cable fans out to the WSS-2X and WSS-0X sensors. The **WSC2-Compact-LS** is the third-generation kit: a smaller solar unit with a 3000 mAh Li-ion cell that talks I²C to its DR-THP-6P, DR-IL-6P and DR-RG-6P sensors and can be extended with RS485 sensors through a DR-F6C-4 cable.

Both join LoRaWAN 1.0.3 OTAA, run Class A by default, report a seven-byte status on **FPort 5** and a sensor frame on **FPort 2**. What shapes every integration is the form of that frame. The WSC2-L sends a list of **type/length/value segments**, one per sensor, so the decoder must walk the payload rather than index fixed offsets. The WSC2-Compact-LS sends a fixed 19-byte record and, from firmware 1.0.6, an optional block flagged bit by bit in the `i_flag` byte.

**What it is not.** It is not a complete station out of the box: sensors are separate line items, and the WSC2-L needs a solar panel, storage battery, MPPT charger and cabinet bought locally. It is not a logger — neither manual documents a datalog. And the WSC2-L's internal cell runs the radio only.

### Variant, probe and order-code matrix

Two LoRaWAN transmitters and two sensor families.

| Main unit       | Power                                             | Order code           | FPort 5 model |
| --------------- | ------------------------------------------------- | -------------------- | ------------- |
| WSC2-L          | external 12 V (recharge) + 1000 mAh Li-ion backup | `WSC2-L-XX`          | `0x2E`        |
| WSC2-Compact-LS | 0.9 W solar panel + 3000 mAh Li-ion               | `WSC2-Compact-LS-XX` | `0x4A`        |

`XX` is AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470; each band is a separate firmware image. The WSC2-L order table prints US915 as `S915` — a typo, not a product. Sensors for the WSC2-L, all RS485 except the pulse-output WSS-08:

| Sensor | Measures                                                                                          | Notes                                                           |
| ------ | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| WSS-08 | optical rain gauge                                                                                | 9–30 VDC, 6 cm sensing diameter, pulse output on COUNT          |
| WSS-09 | 9-in-1: wind speed and direction, temperature, humidity, pressure, noise, PM2.5/PM10, illuminance | RS485; PM or CO2 mode set by `AT+PMMOD`                         |
| WSS-21 | tipping-bucket rainfall                                                                           | register-selectable totals via `AT+RAINFALLSWITCH` (FW ≥ 1.1.1) |
| WSS-22 | wind speed and wind direction                                                                     | RS485; source of the MSP wind fields                            |
| WSS-23 | CO2 and PM2.5 / PM10                                                                              | RS485                                                           |
| WSS-24 | rain and snow detection with heater                                                               | RS485                                                           |
| WSS-25 | temperature, humidity, illuminance, barometric pressure                                           | RS485; new 4-in-1 needs Compact-LS FW 1.0.8                     |
| WSS-26 | total solar radiation, 300–3000 nm                                                                | RS485                                                           |
| WSS-27 | PAR, 400–700 nm                                                                                   | RS485                                                           |

Legacy **WSS-0X** sensors (WSS-01…WSS-07) from the older WSC1-L run at **9600 baud by default** and must be switched to 4800 before the WSC2-L reads them (§7.3 gives a hex command per model). The WSC2-Compact-LS kit uses **DR-THP-6P** (temperature, humidity, pressure), **DR-IL-6P** (BH1750 illuminance) and **DR-RG-6P** (tipping bucket, 0.2 mm per tip), optionally extended with WSS-22, WSS-25, WSS-26, WSS-27 and up to two soil sensors. More than three sensors on a WSC2-L needs the `DR-F6C-4M` one-to-four cable.

### Official specifications

| Parameter     | WSC2-L                                                                                        | WSC2-Compact-LS                                                                       |
| ------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Protocol      | LoRaWAN 1.0.3 Class A, OTAA                                                                   | same                                                                                  |
| Bands         | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865                                        | same                                                                                  |
| Supply        | 12 V input/recharge; 1000 mAh rechargeable Li-ion backup                                      | 0.9 W solar panel; 3000 mAh Li-ion                                                    |
| Consumption   | 18 mA at 12 V (§4.1); idle 4 mA, TX max 40 mA (§5.2)                                          | sleep 52.016 µA; sampling 6.32744 mA × 377.967 ms; TX 1.9–24.6 mA for 6.3–9.2 s by DR |
| Sensor bus    | 1-to-3 cable: VCC, GND, RS485-A, RS485-B, COUNT; 4800 baud; up to 4 third-party RS485 sensors | I²C for DR-THP-6P / DR-IL-6P; pulse COUNT for DR-RG-6P; RS485 via DR-F6C-4 for WSS-2x |
| Enclosure     | IP66 (§1.2) — IP65 in §5.1                                                                    | IP66                                                                                  |
| Temperature   | −20…+60 °C (§5.3)                                                                             | not stated; DR-THP-6P −40…+80 °C                                                      |
| Configuration | BLE 5.1, UART, LoRaWAN downlink, wireless OTA                                                 | same, plus a serial access password on the box label                                  |

**WSS-09 nine-in-one figures (§1.3).** Wind speed 0–60 m/s, ±(0.2 + 0.02·v) m/s, ultrasonic with no start threshold; wind direction 0–359° (the manual prints "0\~3599") ±3° with a built-in compass, so installation heading does not matter; temperature −40…+80 °C ±0.5 °C; humidity 0–99 %RH, typ ±3 %; pressure 0–120 kPa, ±0.15 kPa at 25 °C and 101 kPa; noise 30–120 dB ±0.5 dB; PM2.5 and PM10 0–1000 µg/m³, ±3 % FS, 1 µg/m³ resolution; illuminance 0–200 kLux ±7 % at 25 °C.

**Compact-LS kit sensors.** DR-THP-6P: −40…+80 °C ±0.2 °C over 0–90 °C, 0.1 °C resolution, drift < 0.03 °C/yr; humidity 0–99.9 %RH ±2 %; pressure 300–1100 hPa, ±0.1 kPa at 25 °C and 101 kPa. DR-IL-6P: BH1750, 0–65535 lx, 1 lx, −40…85 °C, 50 cm cable. DR-RG-6P: 200 mm collector, 0–100 mm/day, 0.2 mm resolution, 0.01–4 mm/min, 2 m two-wire pulse cable.

### Specifications the manual does not publish

There is **no dBm figure anywhere in either WSC2 manual** — no transmit power and no receiver sensitivity — so the 22 dBm, −139 dBm, 161 dB and 55.8 dB used on this page are DLWS-005 family values applied as a worked example. The WSC2-L manual publishes **no sleep current, no transmit current and no energy per sampling cycle**, only the single "18 mA at 12 V" line, and neither manual gives the energy drawn by the external sensors. **No flash capacity, log depth, carton dimensions or weights** are documented (the Compact-LS packing fields are blank); no accuracy is listed for any WSS-2X other than the WSS-09, there is no operating temperature for the WSC2-Compact-LS transmitter, and no maximum RS485 cable length.

### Retailer claims versus the official manual

The transmitter is the cheapest part of a weather station; the sensors dominate the bill. Prices are the 18 December 2026 snapshot from the OpenELAB retailer comparison workbook, not quotations.

| Retailer            | Listing                                | Listed price                    | What it is                                        |
| ------------------- | -------------------------------------- | ------------------------------- | ------------------------------------------------- |
| IoT-Shop            | DG-WSC2-L                              | €71.28                          | WSC2-L EU868 transmitter only                     |
| EXP-Tech            | WSC2-L-EU868                           | €57.30                          | WSC2-L EU868 transmitter only                     |
| Antratek            | WSC2-Compact-LS                        | €83.24 incl. / €69.95 excl. VAT | solar transmitter                                 |
| EXP-Tech            | WSC2-COMPACT-LS-EU86                   | €71.20                          | solar transmitter (code truncated in the listing) |
| IoT-Shop            | WSC2-compact Weather Station Main Unit | €83.18                          | solar transmitter                                 |
| IoT-Shop / EXP-Tech | DG-DR-IL-6P                            | €18.92 / €18.50                 | illuminance sensor                                |
| IoT-Shop / EXP-Tech | DG-DR-RG-6P                            | €118.88 / €94.00                | tipping-bucket rain gauge                         |
| IoT-Shop / EXP-Tech | DG-DR-THP-6P                           | €23.68 / €23.70                 | temperature, humidity, pressure                   |
| IoT-Shop            | DG-WSS-08                              | €98.65                          | optical rain gauge                                |
| IoT-Shop / EXP-Tech | DG-WSS-09                              | €767.43 / €525.00               | 9-in-1 sensor                                     |
| IoT-Shop / EXP-Tech | DG-WSS-22                              | €106.98 / €76.80                | wind speed and direction                          |
| IoT-Shop / EXP-Tech | DG-WSS-23                              | €154.58 / €120.00               | CO2 / PM                                          |
| IoT-Shop / EXP-Tech | DG-WSS-24                              | €59.38 / €43.20                 | rain and snow sensor                              |
| IoT-Shop / EXP-Tech | DG-WSS-25                              | €112.93 / €83.20                | 4-in-1 temperature, humidity, light, pressure     |
| IoT-Shop / EXP-Tech | DG-WSS-26                              | €275.96 / €229.00               | global radiation                                  |
| IoT-Shop / EXP-Tech | DG-WSS-27                              | €309.28 / €232.00               | PAR                                               |

**Excluded cellular listings**: WSC2-N-GE €82.40, WSC2-C-GE €92.00, WSC2-Compact-NS-GE €82.40, WSC2-Compact-CS-GE €92.00 (EXP-Tech, all without SIM). Note the scale: a WSC2-L is €57–71 but one WSS-09 is €525–767, so a quoted "weather station" is usually a sensor bundle plus a transmitter. No WSS-0X, WSS-21 or Antratek WSS-2X listings were found.

### The official illustrations: what each figure shows

![Dragino WSC2-L weather station transmitter with WSS-09 sensor and solar sensor](https://wiki.dragino.com/assets/images/WSC2-L_new-756b581129bc1938a87109ec713b9f17.jpg)

_The WSC2-L main unit with antenna, the WSS-09 nine-in-one weather sensor and a tipping-bucket/radiation sensor; the transmitter and the sensors are ordered separately. Source: Dragino WSC2-L §1.1._

![Dragino WSS-09 nine-in-one weather sensor](https://wiki.dragino.com/assets/images/1.1%20wss-09%20new-56366ff181fb44b84ba6312ee9f8f3f1.png)

_The WSS-09: ultrasonic wind speed and direction, temperature, humidity, pressure, noise, PM2.5/PM10 and illuminance in one white multi-plate housing, with cable and connector. Source: Dragino WSC2-L §1.3._

![WSC2-L FPort 5 device status decode in TTN](https://wiki.dragino.com/assets/images/image-20240415092848-2-ca883ea216ab649a36a226484930d634.png)

_A TTN live-data status frame `2E 01 00 01 00 0F E4`: SENSOR\_MODEL WSC2-L, firmware 1.0.0, EU868, sub-band 0, battery 4.068 V, with a `26 01` downlink on FPort 1. Source: Dragino WSC2-L §2.4.1._

![WSC2-L FPort 2 segment payload in colour](https://wiki.dragino.com/assets/images/image-20240418141304-6-a050fb0ccfc2df9da81189d5554e0816.png)

_The coloured byte breakdown of the FPort 2 payload: battery, version, rain, DS18B20, the WSS-09 block and three trailing third-party segments `A1`, `A2`, `A3`. Source: Dragino WSC2-L §2.4.2._

![WSC2-L motherboard pin definitions](https://wiki.dragino.com/assets/images/image-20240412165523-2-57481597394b924075d3125f52fef711.png)

_The WSC2-L motherboard: VBAT\_OUT, +5V, A/B, BOARD\_RX/TX, GPIO\_EXTI, SCL, SDA, ONE\_WIRE and GND terminals, the UART and SWD header, ISP/RUN/LED and power jumper. Source: Dragino WSC2-L §5.7._

![WSC2-L weather station installation diagram](https://wiki.dragino.com/assets/images/image-20240413172530-3-8c56071bdc0420e208ded9dbdd74457f.png)

_The reference installation: solar panel and storage battery through an MPPT charger feeding the WSC2-L and the RS485 sensor bus, optional third-party sensors, a DLOS8 gateway and TTN. Source: Dragino WSC2-L §2.1._

![Dragino DR-THP-6P temperature, humidity and pressure sensor](https://wiki.dragino.com/assets/images/image-20250419101412-3-8f19b6da3fe534837568e0c6e430a24f.jpeg)

_The DR-THP-6P 3-in-1 sensor with its grey radiation shield, cable and five-pin connector for the WSC2-Compact-LS. Source: Dragino WSC2-Compact-LS §1.3._

![Dragino DR-RG-6P tipping-bucket rain gauge](https://wiki.dragino.com/assets/images/image-20250419115430-4-f1756ca479eb618711441ccbe0a37dbb.png)

_The DR-RG-6P tipping-bucket rain gauge with its mounting brackets and two-wire pulse cable. Source: Dragino WSC2-Compact-LS §1.5._

![Dragino DR-IL-6P illuminance sensor](https://wiki.dragino.com/assets/images/image-20250419101019-1-6c5d3bebb289360b3bf7e3ae4d824d12.jpeg)

_The DR-IL-6P BH1750 illuminance sensor: round dome, bracket, cable and connector. Source: Dragino WSC2-Compact-LS §1.4._

![WSC2-Compact-LS FPort 5 status decoded](https://wiki.dragino.com/assets/images/image-20250317151856-2-26dc840709cbad75403238d921fbf374.png)

_TTN live data for the WSC2-Compact-LS from raw `4A 01 00 01 00 00 0C 66`: battery 3.174 V, EU868, sub-band 0 — and the decoder labels the model "WSC3-L". Source: Dragino WSC2-Compact-LS §2.3.1._

![WSC2-Compact-LS FPort 2 decode](https://wiki.dragino.com/assets/images/image-20250317173423-9-79fbdf032ed8e8a7a53b49e3551af11e.png)

_The 19-byte FPort 2 record decoded in TTN: battery 3.186 V, payload version 1, rain 120, humidity 35.7 %, pressure 102.20, temperature 23 °C, illumination 119 lx. Source: Dragino WSC2-Compact-LS §2.3.2._

![WSC2-Compact-LS power consumption table](https://wiki.dragino.com/assets/images/image-20250507183427-3-094353c452797a47c6249e57ddab2e23.png)

_The §4.1 consumption table: 52.016 µA sleep, sampling 6.32744 mA for 377.967 ms, watchdog, 190.853 µA per rain pulse, and transmit current and duration for EU868 DR0–DR5 and US915 DR0–DR3. Source: Dragino WSC2-Compact-LS §4.1._

### Package contents, packing and the ACT button

The WSC2-L carton contains the transmitter, antenna, the 1-to-3 sensor cable, a quick-start leaflet and the registration label; the 1000 mAh Li-ion cell is built in. The WSC2-Compact-LS carton contains the solar-powered transmitter with its 3000 mAh cell. In both cases **the weather sensors are separate line items** — §9 of the WSC2-L manual says so explicitly, and §7 of the Compact-LS manual repeats it, even though §2.1 and the Compact-LS §8 packing block read as if a kit were included. No carton dimensions or weights are printed.

The ACT button behaves the same on both. **1–3 seconds** sends an uplink and opens BLE for 60 seconds; **more than 3 seconds** activates the node, fast-blinks green five times, enters OTA for three seconds and starts the OTAA join; **five presses** enters deep sleep with a solid red LED for five seconds. BLE switches off after 60 seconds idle. On the WSC2-L keep the external 12 V on during activation or the join succeeds while every sensor field stays invalid.

### Uplink payload: bytes, sentinels and worked decodes

Both units use FPort 5 for device status and FPort 2 for measurements, and the two frames are built quite differently.

**FPort 5 — device status (7 bytes), identical on both units.** Byte 0 model (`0x2E` WSC2-L, `0x4A` WSC2-Compact-LS); bytes 1–2 firmware (`01 00` = v1.0.0); byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07`–`0A` AS923 variants); byte 4 sub-band (`00`–`08` on CN470, AU915 and US915, else `00`); bytes 5–6 battery in millivolts. `2E 01 00 01 00 0F E4` is WSC2-L v1.0.0, EU868, sub-band 0, `0x0FE4 = 4.068 V`; `4A 01 00 01 00 0C 66` is the Compact-LS, `0x0C66 = 3.174 V`.

**FPort 2 — WSC2-L: a list of segments.** Each segment is `Type | Length | Value`, so the only reliable parser is a loop.

| Type      | Len | Meaning and example                                                                                                                    |
| --------- | --- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `0x01`    | 7   | wind speed, max, average, level: `0x0015/10 = 2.1 m/s`; `0x02FE` no sensor, `0x02EE` value error; level `0x14` no sensor, `0x15` error |
| `0x02`    | 2   | wind level 0–18                                                                                                                        |
| `0x03`    | 2   | wind direction 0–7, north = 0 clockwise, east = 2                                                                                      |
| `0x04`    | 2   | wind angle, `0x02C9/10 = 66.6°`                                                                                                        |
| `0x05`    | 2   | humidity, `0x0164/10 = 35.6 %RH`                                                                                                       |
| `0x06`    | 2   | temperature, `0xFFDD/10 = −3.5 °C`                                                                                                     |
| `0x07`    | 2   | noise, `0x023E/10 = 57.4 dB`                                                                                                           |
| `0x08`    | 2   | PM2.5 or CO2 by `AT+PMMOD`: `0x0023 = 35 µg/m³`, `0x04FB = 1275 ppm`                                                                   |
| `0x09`    | 2   | PM10, `0x002D = 45 µg/m³`                                                                                                              |
| `0x0A`    | 2   | pressure, `0x2748/10 = 1005.6` (printed kPa, physically hPa)                                                                           |
| `0x0B`    | 4   | illuminance, `0x04D2 × 10 = 12340` (printed kLux, physically lx)                                                                       |
| `A1`–`A4` | 2+  | third-party RS485 segments from `AT+DYSENSOR`, e.g. `A1 02 00 0A`; `A2 02 00 32` = 50 W/m²                                             |

From firmware 1.1.1 **MSP mode** (`AT+MSP=1`) adds four bytes — maximum and average wind speed — to the wind segment. The manual's worked example is the 38-byte `0FF60100000000012F00280001000400AD025E0117023E0023003203ED0001678390A102FFFF`: battery `0x0FF6 = 4.086 V`, DS18B20 `0x012F = 30.3 °C`, wind `0.40 m/s` at level 1, direction 4, angle 17.3°, humidity 60.6 %, temperature 27.9 °C, noise 57.4 dB, PM2.5 35, PM10 50, pressure 100.5 hPa, illuminance 92035, `Mod 1`. The coloured figure in the same section is a **different, 50-byte** payload ending in three third-party segments, and the text quotes "54 bytes". Match the decoder to the installed firmware: 1.0.3 reads fixed offsets and fits only the 38-byte example; 1.1.5 and 1.2.0 expect a payload-version byte plus a fixed 28-byte WSS-09 block and return nonsense on both.

**FPort 2 — WSC2-Compact-LS: a fixed 19-byte record.**

| Bytes | Field                      | Example                                                    |
| ----- | -------------------------- | ---------------------------------------------------------- |
| 2     | battery, mV                | `0x0C72 = 3186 mV`                                         |
| 1     | payload version            | 1                                                          |
| 4     | cumulative rain            | `0x00000078 = 120` (× 0.2 mm per tip)                      |
| 2     | optional DS18B20 on 1-Wire | `0105 = 26.1 °C`, `FF3F = −19.3 °C`                        |
| 2     | temperature                | `0105 = 26.1 °C`, sign bit 15                              |
| 2     | humidity                   | `0x0199 = 409 → 40.9 %`                                    |
| 2     | pressure                   | `0x27ED = 10221 → 102.21` (printed "Pa", effectively hPa)  |
| 2     | illuminance                | `0x0097 = 151 lx`                                          |
| 1     | `i_flag`                   | bit 5 interrupt uplink; bits 0–4 select the optional block |

From firmware 1.0.6 that block follows byte 17 in a fixed order, present only when the matching `i_flag` bit is set: soil address 1 (6 bytes: water ÷ 100, temperature ÷ 100 signed, conductivity), soil address 2 (6 bytes), wind WSS-22 (12 bytes: max, average, speed, level, angle ÷ 10, direction), TSR WSS-26 (2 bytes, ÷ 10) and PAR WSS-27 (2 bytes). Only soil addresses 01 and 02 are recognised, so two probes need different addresses. Enable them with `AT+WSS=a,b,c,d,e,f` (default `0,0,0,0,0,0`) or downlink `F0` plus six bytes.

### Configuration: AT commands and downlinks

Both units use the common DLWS-005 commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+TIMESTAMP`) plus the weather-station set below. Configure over BLE (recommended), UART or downlink. The WSC2-L manual mentions no serial password; the Compact-LS prints an initial `AT+PIN=xxxxxx` on the box label and changes it with `AT+PWORD=xxxxxx`.

| Task                                | AT command                                                            | Downlink                           |
| ----------------------------------- | --------------------------------------------------------------------- | ---------------------------------- |
| Transmit interval                   | `AT+TDC=<ms>`                                                         | `01` + 3 bytes (`0100003C` = 60 s) |
| CO2 / PM mode (WSS-09 only)         | `AT+PMMOD=1` PM, `=0` CO2                                             | `E101` / `E100`                    |
| Add a third-party RS485 sensor      | `AT+DYSENSOR=Type,QueryLen,QueryCmd,ReadLen,ValidData,hasCRC,timeout` | —                                  |
| Delete one / all custom sensors     | `AT+DYSENSOR=A1,0`; `AT+DYSENSOR` lists                               | `E5A1` / `E5FF`                    |
| Raw RS485 write (≤ 10 bytes)        | `AT+RSWRITE=0103000001840A`                                           | `E2` + same hex                    |
| RS485 response timeout              | `AT+DTR=1000` (0–10000 ms)                                            | `E0` + 3 bytes                     |
| Counter preset (WSS-08)             | `AT+SETCNT=1000`                                                      | `09` + 4 bytes                     |
| Interrupt or counting mode          | `AT+COUNTMOD=0` interrupt, `=1` counting                              | `10 00` / `10 01`                  |
| Wind max/average (FW ≥ 1.1.1)       | `AT+MSP=1` / `=0`                                                     | `34 01` / `34 00`                  |
| Rain register select (WSS-21)       | \`AT+RAINFALLSWITCH=3                                                 | 4                                  |
| Rain pulse factor                   | `AT+FACTOR=1,10` (0.1 mm) or `1,100`                                  | no downlink                        |
| Extra sensors (Compact, FW ≥ 1.0.6) | `AT+WSS=a,b,c,d,e,f`                                                  | `F0` + 6 bytes                     |
| Wind sampling window (Compact)      | `AT+WINDT=<s>`, default 20                                            | `F1` + 1 byte (`F1 14`)            |
| Wind mode (Compact)                 | \`AT+WINDMOD=0                                                        | 1                                  |
| Time sync (Compact)                 | `AT+SYNCMOD=1`, `AT+SYNCTDC=aa,bb`                                    | `28 01`, `29 0C 00` (12 days)      |

**Third-party RS485 sensors.** `AT+DYSENSOR` takes type code A1–A4, the query frame length and hex, the response length, the valid-data descriptor, a CRC flag and a timeout in milliseconds; baud is fixed at 4800 and at most four sensors are allowed. The example `AT+DYSENSOR=A1,8,A103000000019CAA,8,24,1,1500` appends `A1 02 <data>` to every uplink — the text calls Valid\_Data 23 while the example uses 24, so verify the offsets against a real response. `AT+RSWRITE` sends up to ten raw bytes and is the drill before registering a sensor.

**Rain.** A WSS-08 needs `AT+COUNTMOD=1`: the WSC2-L ships in trigger/interrupt mode, where rain produces an uplink but no count (FAQ 8.4); the Compact-LS ships in counting mode (FAQ 6.1). `AT+FACTOR` matches the bucket — default `1,10` is 0.1 mm per pulse, and it has **no downlink**. On a WSS-21, `AT+RAINFALLSWITCH` selects the register: 3 total since power-on, 4 hourly, 5 last hour, 6 24-hour maximum, 8 24-hour minimum, 10 the default 24-hour total.

**Wind.** On the WSC2-L, `AT+MSP=1` samples wind every 10 s across the TDC window and adds maximum and average wind speed (four bytes). On the Compact-LS, `AT+WINDMOD` 0 takes one reading with no average or maximum, 1 keeps the sensors powered continuously and needs external power, and 2 powers up, waits about six seconds for the WSS-22 to stabilise, samples once per second for `AT+WINDT` seconds and computes average and maximum. Mode 2 is the battery-friendly option: the manual's measured cost at `AT+WINDT=20` is 1.315 mAh per acquisition.

**Extending the Compact-LS.** `AT+WSS=a,b,c,d,e,f` enables wind, soil address 1, soil address 2, TSR, PAR and the new WSS-25 4-in-1 (firmware 1.0.8 onward), in that order. Because the kit sensors are I²C and these are RS485, an additional **DR-F6C-4** cable is required; the §3.4.7.4 heading shows five arguments while the table and the `F0` downlink use six, so write all six.

**Time.** The Compact-LS sets its clock from the network (`AT+SYNCMOD=1`, a LoRaWAN 1.0.3 `DeviceTimeReq` answered by TTN v3, ChirpStack or Loriot — not TTN v2) or manually (`AT+SYNCMOD=0`, then `AT+TIMESTAMP=1742278702`, downlink `3067D9102E` = 18 March 2025 06:18:22).

### Downloads and technical documents

Everything referenced here is published by Dragino.

| Document                      | Where                                                                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| WSC2-L manual                 | [wiki.dragino.com — WSC2-L](https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-l/)                                         |
| WSC2-Compact-LS manual        | [wiki.dragino.com — WSC2-Compact-LS](https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-compact-ls/)                       |
| Payload decoders              | [dragino-end-node-decoder — WSC2-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/WSC2-LB) and the `WSC2-Compact-LS` folder |
| WSS-09 Modbus register list   | linked from WSC2-L §7.2                                                                                                                      |
| WSS-0X baud-rate hex commands | WSC2-L §7.3 — one command per model, WSS-01 to WSS-07                                                                                        |
| Firmware and changelog        | firmware download links in WSC2-L §6 and §5                                                                                                  |
| Enclosure drawing             | WSC2-L §5.9 links Dragino's Dropbox for the SN50v3-LB mechanical drawing                                                                     |
| AT command reference          | DLWS-005 general AT command and downlink page, linked from both manuals                                                                      |

Use the "Download PDF" button on each wiki article. The decoder repository is the authoritative list of payload layouts — read the version comments in each file before choosing one.

### Frequently asked questions

**Is the WSC2 a complete weather station?** No — it is the transmitter. Sensors, and on the WSC2-L the solar panel, battery, MPPT charger and cabinet, are separate purchases (§9 of the WSC2-L manual; §7 of the Compact-LS manual).

**Which model do I have?** Read FPort 5: `0x2E` is a WSC2-L, `0x4A` is a WSC2-Compact-LS. The Compact-LS decoder prints "WSC3-L" for `0x4A` and the manual's screenshot device is named `wsc3-l`.

**Why is the FPort 2 length different every time?** The WSC2-L frame is a list of segments, one per connected sensor, each with its own type and length. Add a sensor, enable MSP mode or attach a third-party RS485 device and the length changes. Walk the segments.

**Why are my wind values nonsense after pasting the decoder?** The 1.1.5 and 1.2.0 decoders expect a payload-version byte and a fixed 28-byte WSS-09 block; 1.0.3 uses fixed offsets and fits the 38-byte example in §2.4.2. Match the decoder to the firmware in FPort 5.

**The rain gauge gives no data.** A WSS-08 needs counting mode: `AT+COUNTMOD=1` (downlink `10 01`); the WSC2-L default is trigger mode, which uplinks on rain but omits the count. Also check `AT+FACTOR` against the bucket's mm-per-tip and, on a WSS-21, `AT+RAINFALLSWITCH`.

**My RS485 sensor returns nothing.** Check the three things §8.1 lists: 12 V at the sensor, A and B not swapped, and **4800 baud**. Legacy WSS-0X sensors ship at 9600 and need the §7.3 hex command plus a USB-RS485 adapter.

**How do I add a sensor that is not a WSS?** `AT+DYSENSOR` with type code A1–A4: query frame, response length, bytes to keep, timeout. Up to four sensors, 4800 baud only; test with `AT+RSWRITE` first.

**Can I run the station from its internal battery?** On the WSC2-L, no — the 1000 mAh cell keeps the radio alive only and all sensors stop when the 12 V goes. On the WSC2-Compact-LS the cell and panel are the supply; the manual's arithmetic gives about 56 h of ideal sun for a full charge.

**Why will the Compact-LS not accept AT commands?** It wants the six-character serial password printed on the box: send `AT+PIN=xxxxxx` first, and end every command with a newline.

**Why is there no LED on my solar unit?** The Li-ion protection has tripped. Put the panel in direct sunlight to wake the battery, then press ACT (FAQ 6.2).

### Step-by-step: register and commission on a LoRaWAN network server

Dragino WSC2 weather station transmitter is a LoRaWAN 1.0.3 Class A weather-station transmitter that powers an external RS485 Modbus sensor bus and reports the connected sensors as numbered type/length/value segments on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino WSC2 weather station transmitter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `wsc2-weather-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Both units join with OTAA using the DevEUI, JoinEUI and AppKey on the label. The **WSC2-L** needs its external 12 V supply connected before any sensor value is valid: with the supply off the radio still joins and uplinks from its 1000 mAh backup, but every sensor field is invalid. The **WSC2-Compact-LS** is self-contained. The FPort 5 status frame is the quickest way to confirm which model, band and firmware you have: `0x2E` for WSC2-L, `0x4A` for WSC2-Compact-LS.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/WSC2-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** carries the live sensor frame and changes length every time a sensor is added, removed or reconfigured. **FPort 5** is the seven-byte device status, sent once after join and again on demand with `26 01`. Commands and the timestamp write use other ports — `23 01` even moves the sensor uplink to FPort 1 — so never hard-code the port in a decoder. Decode by FPort first, then by the payload's own type codes. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes, stated in both manuals as the default period for each uplink and changed with `AT+TDC` (downlink `01` plus three bytes). On the WSC2-L a shorter interval also multiplies the RS485 polling: every cycle the node powers the sensor bus, waits the configured response timeout and reads up to four third-party sensors in turn.. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The WSC2-L budget begins with a plain number: **18 mA at 12 V** for the main unit alone, `216 mW`, or `5.18 Wh` per day before a single sensor. Its backup cell is 1000 mAh at 3.7 V — `3.7 Wh`, less than one day of that stated draw. That is why Dragino insists that **all sensors are powered only from the external 12 V supply**: the internal cell keeps the radio alive during an interruption, it does not run a station. At the separate §5.2 figure of 4 mA idle the cell would last about ten days. A 12 V battery sized for a season must cover the 18 mA main unit plus the sensors.

For the WSC2-Compact-LS the manual does publish a table. At a 20-minute interval there are 72 cycles per day. At EU868 DR0 the transmit phase is `24.5984 mA × 9.201 s = 0.0629 mAh` per cycle, `4.53 mAh/day`; sampling is `6.32744 mA × 377.967 ms = 0.000664 mAh`, `0.048 mAh/day`; the watchdog adds about `0.0045 mAh/day`; sleep is `52.016 µA × 24 h = 1.25 mAh/day`. That totals about `5.83 mAh/day`, roughly **515 days** on 3000 mAh with no sun, no rain pulses and no external sensors; at EU868 DR5 the same arithmetic gives about `1.49 mAh/day` and roughly 2,000 days. Both are worked examples, not Dragino claims: the manual also assumes **10,000 rain-gauge triggers per day**, and one wind acquisition in `AT+WINDMOD=2` with `AT+WINDT=20` measured **181.279 mA for 26.12 s = 1.315 mAh** — 72 times a day that is about 95 mAh/day, which dwarfs the radio. No energy figure exists for the WSC2-L external sensors: measure them.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

There is a gap here. The WSC2-L manual states **18 mA at 12 V** for the main unit and gives no transmit or sleep current, no per-data-rate energy and no decibel figure at all; the WSC2-Compact-LS manual instead publishes a full per-data-rate current table plus sampling, watchdog and per-pulse energy. Neither manual publishes a dBm output power or a receiver sensitivity figure, so the 22 dBm and −139 dBm used in the arithmetic above are **DLWS-005 family** values taken from the other Dragino end-node pages as a worked example only. Treat the 161 dB budget as an order-of-magnitude planning number, not a quoted specification. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A weather station is usually the highest thing on the site: the antenna sees the gateway, the enclosure also sees sun, rain and lightning. Keep the LoRa antenna clear of the pole, the panel frame and the mast cap, and route the sensor cable away from the panel wiring. The WSC2-L failure that catches people out is not RF but the 12 V supply: when the charger cuts out the node keeps uplinking and the payload still parses, but the wind, rain and temperature fields go invalid.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

§4.2 of the WSC2-L manual notes that Class A is the default because it keeps consumption low and that **Class C** allows real-time downlink at a power cost — a real choice on a solar node. §7.1 and the installation diagram list what you must buy locally: **solar panel, storage battery, MPPT solar charger and a cabinet**. §5.8.3 also shows an external adapter cable that charges the 1000 mAh cell and feeds the other three interfaces directly.

For the WSC2-Compact-LS the manual gives the charging arithmetic: `3000 mAh × 3.7 V = 11.1 Wh` stored; the 0.9 W panel at a quoted 22 % charging efficiency gives `0.198 W`; `11.1 Wh ÷ 0.198 W ≈ 56 h` of ideal midday sun from empty — a lower bound. The Compact-LS powers its I²C sensors from its own cell each cycle; the WSC2-L's RS485 bus depends entirely on the external 12 V.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino WSC2 weather station transmitter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The WSC2-L's 1000 mAh Li-ion cell is a **backup**: do not size a solar system on the assumption that it will run the sensor bus. When the 12 V fails the node keeps uplinking, which looks like success while every sensor value is invalid — alert on the `0x02FE` and `0x02EE` sentinels and on the status battery voltage, not on the uplink frontier. The WSC2-Compact-LS 3000 mAh pack has a protection state: if the LED does not respond after storage, expose the solar panel to direct sunlight before concluding the unit is dead (FAQ 6.2). Li-ion self-discharge is quoted at 2 % per year. Never run `AT+WINDMOD=1` (continuous sensor power) from the battery; the manual states it needs an external supply.

### Deployment scenarios

#### A field station: WSC2-L + WSS-09 + WSS-08 on solar

A WSC2-L, a WSS-09 nine-in-one and a WSS-08 optical rain gauge on the 1-to-3 cable, fed by a solar panel, an MPPT charger and a 12 V battery in a cabinet. Mount the WSS-09 clear of the panel and mast so ultrasonic readings are not disturbed.

**What to verify**: FPort 5 shows `0x2E` and the ordered band; the WSS-09 arrives as types `0x01`, `0x03`/`0x04`, `0x05`, `0x06`, `0x07`, `0x08`/`0x09`, `0x0A` and `0x0B`; `AT+PMMOD` matches the CO2 or PM sensor that was bought; and `AT+COUNTMOD=1` is set or the rain gauge reports nothing. Then pull the 12 V: uplinks continue but the segments turn to `0x02FE`/`0x02EE` sentinels.

#### A WSC2-L with a third-party RS485 sensor

A soil moisture probe at 4800 baud that is not on Dragino's list. Wire it to the bus, confirm 12 V and A/B, then use `AT+RSWRITE` to see the echo before registering it.

**What to verify**: `AT+DYSENSOR=A1,<len>,<query>,<readlen>,<valid>,1,1500` is accepted and the next uplink ends with an `A1` segment of matching length; the Valid\_Data offset is right (23 in the text, 24 in the example); the timeout is long enough but not wasteful. A legacy WSS-01…07 at 9600 must be converted to 4800 first.

#### A rooftop WSC2-Compact-LS, later extended with wind

Kit first: DR-THP-6P and DR-IL-6P on I²C, DR-RG-6P on the pulse input. Confirm FPort 5 `0x4A`, the 19-byte FPort 2 record and `AT+COUNTMOD=1`. Then add a WSS-22 with the DR-F6C-4 cable: `AT+WSS=1,0,0,0,0,0`, `AT+WINDMOD=2`, `AT+WINDT=20`.

**What to verify**: the `i_flag` wind bit sets and the payload gains 12 bytes of wind fields; `AT+WINDT` is long enough to average but short enough to spare the battery (1.315 mAh per acquisition at 20 s); pressure and illuminance read as hPa and lx despite the manual printing Pa and kLux.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino WSC2 weather station transmitter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                       | Likely cause                                                                             | Fix                                                                                                                                                                                                               |
| --------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FPort 2 length changes or the decoder throws  | The frame is dynamic: per-sensor segments (WSC2-L), optional block (Compact-LS)          | Walk the segments / test `i_flag` bits; pin the decoder to the firmware in FPort 5                                                                                                                                |
| Decoded wind, level or pressure are absurd    | Decoder generation does not match the payload layout                                     | Use the 1.0.3 fixed-offset decoder for the 38-byte example, 1.1.5/1.2.0 for newer firmware                                                                                                                        |
| Rain gauge yields no count                    | WSC2-L ships in trigger mode; WSS-08 needs counting mode                                 | `AT+COUNTMOD=1` or downlink `10 01`; check `AT+FACTOR` and, on WSS-21, `AT+RAINFALLSWITCH`                                                                                                                        |
| Third-party RS485 sensor reads nothing        | No 12 V, A/B reversed, or baud not 4800 (WSS-0X still at 9600)                           | Follow §8.1; probe with `AT+RSWRITE`; convert legacy WSS-0X with the §7.3 hex command                                                                                                                             |
| `A1`–`A4` segment is zero or short            | Valid\_Data offset or length wrong; CRC failing; timeout too short                       | Re-derive Valid\_Data from the response (23 vs 24), raise the `AT+DTR` timeout                                                                                                                                    |
| Battery drops and sensor values vanish        | External 12 V failed; the 1000 mAh cell runs the radio only                              | Size the solar/MPPT system for 18 mA plus sensors; alarm on status voltage and sentinels                                                                                                                          |
| No average or maximum wind speed              | MSP mode off (WSC2-L) or `AT+WINDMOD` is 0 (Compact)                                     | `AT+MSP=1` (`34 01`) or `AT+WINDMOD=2`; WSS-09 wins if it and a WSS-22 are both fitted                                                                                                                            |
| Compact-LS ignores AT commands or LED is dark | Serial password required; Li-ion protection tripped                                      | Send `AT+PIN=xxxxxx` with a newline; expose the panel to sun before judging it dead                                                                                                                               |
| No uplink and no gateway traffic              | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                               |
| Join Requests visible but no Join Accept      | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                              |
| Joined, but no sensor payload                 | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x2E` (WSC2-L) or `0x4A` (WSC2-Compact-LS), firmware, band, sub-band and battery in millivolts |
| Payload decodes to zero or impossible values  | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                             |
| Battery reading falls quickly                 | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                |
| Downlink never arrives                        | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                   |
| Reading is plausible but drifts               | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                          |
| Configuration lost after reboot               | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                 |
| Water ingress or condensation                 | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                     |
| Device will not respond to ACT                | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                |

### References and validation

This page was written from the Dragino Documentation Center article **WSC2-L / WSC2-Compact-LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-l/ and https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-compact-ls/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino WSC2 weather station transmitter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Eight manual details need care.** First, the FPort 2 examples disagree with each other and with the decoders: the text example is 38 bytes, the coloured figure in the same section is 50 bytes, and the sentence beside it claims "54 bytes"; the 1.1.5/1.2.0 decoder expects a payload-version byte plus a fixed 28-byte WSS-09 block and returns nonsense on both (WIND\_LEVEL 606, Pressure 3702.5), while 1.0.3 uses fixed offsets and decodes only the 38-byte example sensibly. Second, the WSC2-L is IP66 in §1.2 but IP65 in §5.1, and the §5.1 band list drops IN865. Third, consumption is 18 mA at 12 V in §4.1 but "idle 4 mA, transmit max 40 mA" in §5.2, and **neither manual prints a dBm output power or a receiver sensitivity** — the 22 dBm / −139 dBm figures are DLWS-005 family values. Fourth, §2.1 and the installation figure say the "WSC2-L Weather Station Kit already include 9 sensors" while §9 says the order "only includes the wireless transmitter"; the Compact-LS repeats it, its §7 says sensors are separate, and its §8 packing block has blank size and weight fields. Fifth, the WSC2-L order table prints US915 as `S915`. Sixth, `AT+DYSENSOR` describes Valid\_Data as 23 in the text but uses 24 in the example, §3.6 says "downlink 3400 … set the MSP mode to enable" when `34 01` enables and `34 00` disables, and §3.3.5 calls `AT+DTR` a "Transmit Interval" in seconds when it is the RS485 timeout in milliseconds. Seventh, the WSC2-L ships in trigger/interrupt mode and needs `AT+COUNTMOD=1` for a WSS-08, while the Compact-LS "ships … in counting mode by default"; the Compact `AT+WSS` text and §3.4.7.4 heading show five arguments while the table and the `F0` downlink use six, and the WSS-25 4-in-1 needs firmware 1.0.8. Eighth, units are misprinted: Compact pressure ends "102.21Pa" for a value that must be hPa, the WSC2-L prints pressure as kPa and illuminance as kLux, the WSS-09 wind-direction range reads "0\~3599", and the Compact-LS decoder labels model `0x4A` "WSC3-L".

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WQS water quality transmitter](dragino-wqs-lb-water-quality-transmitter.md) · [Dragino DDS ultrasonic sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [Dragino LDS LiDAR sensors](dragino-lds12-lds25-lds40-lidar-distance-sensor.md) · [Dragino MDS radar sensors](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md) · [Dragino SW3L flow sensors](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
