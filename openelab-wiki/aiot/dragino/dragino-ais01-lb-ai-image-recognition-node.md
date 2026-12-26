---
description: >-
  Dragino AIS01-LB AI image recognition node guide: camera probe, FPort 2 meter
  readings, FPort 3 image upload, FPort 4 clock log, FPort 5 status, FPort 6
  datalog, calibration downlink, AT commands, bat
keywords:
  - Dragino AIS01-LB
  - AIS01-LB AI image recognition
  - AIS01-LB meter reading
  - Dragino AI camera LoRaWAN
  - AIS01-LB payload decoder
  - AIS01-LB FPort 2 FPort 3
  - AIS01-LB image upload
  - AIS01-LB clock log
  - AIS01-LB datalog
  - AIS01-LB AT commands
  - AIS01-LB downlink 0x35 0x36
  - AIS01-LB camera calibration
  - AIS01-LB AUC USB TTL
  - AIS01-LB ThingsEye Node-RED
  - AIS01-LB firmware update
  - AIS01-LB troubleshooting
  - AIS01-LB price EU868
---

# Dragino AIS01-LB AI Image Recognition Node: Camera Readings, Payload, Calibration and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **AIS01-LB**, the LoRaWAN AI image recognition end node whose camera probe photographs a water, gas or electricity meter and whose on-board AI processor uplinks the digits it reads, sold as `AIS01-LB-XX` for eight bands. It is **not** the NB-IoT/LTE-M **AIS01-CB** or **AIS01-NB2**, which the workbook also lists; the reviewed manual documents the LoRaWAN model only. Configuration is by BLE 5.1 (60-second window) or AT commands over UART, and number recognition needs the optional **AUC** USB-TTL adapter for the initial camera calibration.
{% endhint %}

### What Dragino AIS01-LB AI image recognition node is — and what it is not

The AIS01-LB is a **LoRaWAN AI image recognition end node**: a mono camera on a 150 cm cable is fixed in front of the register of a water, gas or electricity meter, an on-board AI processor reads the digits from the photograph, and the node uplinks the reading — integer part, decimal part and a Unix timestamp — over LoRaWAN. Dragino ships it pre-trained for water meter, gas meter and power meter faces; dial faces with a pointer need the separate firmware mentioned in §1.1, and the camera should be calibrated before number recognition is trusted (the optional **AUC** USB-TTL adapter is required for that initial calibration, §9). The radio is LoRaWAN 1.0.3 Class A with OTAA keys on the label, a 8500 mAh Li/SOCl2 ER26500+SPC1520 pack, BLE 5.1 for configuration and an IP67 camera probe.

**What it reports.** Five uplink ports (§2.3):

* **FPort 5, device status (7 bytes)** — sensor model `0x1C`, two-byte firmware version, frequency-band code, sub-band and battery in millivolts. Sent as the first uplink after joining; requestable again with downlink `0x2601`.
* **FPort 2, the reading (15 bytes)** — battery (2), Unix timestamp (4), integer part (4), decimal part (4) and a camera detection mark (1). Sent every 20 minutes by default.
* **FPort 3, the image** — the JPEG split into 200-byte chunks behind an 8-byte header (timestamp, battery, total packets, packet number). Only sent when the server asks with downlink `0x0B01`, and only at the highest data rates.
* **FPort 4, clock log** — battery plus N × 12-byte records (time, integer, decimal). Only sent when `AT+CLOCKLOG` has been enabled.
* **FPort 6, datalog** — 12-byte records (time, integer, decimal) without the battery prefix, replayed after a rejoin when ACK mode is on.

**Working modes.** `AT+AISMODE` chooses how a reading is built: mode 0 uploads every sample in real time, mode 1 (the factory default) takes three samples in quick succession and sends the middle one so outliers are filtered, and mode 2 samples on a timer (5 minutes by default), keeps the maximum and sends after four samples. Modes 1 and 2 take an "error range" argument: a new value farther than that from the previous one is discarded.

**Configuration.** BLE 5.1 (the radio stays up for 60 s after an uplink, an activation or a reset), AT commands over UART, and LoRaWAN downlinks. The AIS01-specific downlinks are `0x35` (working mode), `0x36` (calibration points), `0x06` (the two interrupt pins), `0x34` (ACK mode), `0x08` (camera light, firmware 1.0.6 and later) and `0x2601` (status request).

**What it is not.** It is not a general-purpose camera — the frame is 640×480 mono at 110°, 64 KB, and the node never streams — and it is not the **AIS01-CB** or **AIS01-NB2** NB-IoT/LTE-M siblings the workbook also lists. There is no solar variant, no relay output and no external sensor port: the camera is the sensor. What it reports are the integer and decimal digits of a meter face, not an engineering unit; §7.4 warns that the camera has a built-in error band and needs recalibrating if readings drift.

### Variant, probe and order-code matrix

One radio and camera module, eight band suffixes, one required accessory, and three working modes that change the payload cadence.

| Item                  | Order code          | Notes                                                                    |
| --------------------- | ------------------- | ------------------------------------------------------------------------ |
| AIS01-LB, EU868       | `AIS01-LB-EU868`    | the row all three retailers stock                                        |
| AIS01-LB, other bands | `AIS01-LB-XX`       | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§8)              |
| AUC USB-TTL adapter   | `AUC`               | §9: needed to calibrate the camera for number recognition                |
| Spare camera module   | `DG-AIS` (IoT-Shop) | listed as "AIS AI Image Sensor Camera"; not in the manual's packing list |
| AIS01-CB              | `AIS01-CB-GE`       | NB-IoT/LTE-M sibling — excluded from this page                           |
| AIS01-NB2             | `AIS01-NB2-GE`      | NB-IoT AI camera sibling — excluded from this page                       |

`XX` is the default frequency band and the band is a **firmware** property: §2.5 says each band uses a different firmware and §6 lists "change frequency band/region" as an OTA reason. §1.2's feature list names CN470, EU433, KR920, US915, EU868, AS923 and AU915, while §2.3.1 decodes band codes up to `0x0E` MA869 and §8 sells IN865 — so an IN865 unit is ordered by suffix even though the feature bullet forgets it.

The three working modes are a configuration choice, not an order code (§3.3.1). §7.1 notes that firmware older than v1.0.2 restarted hourly, and §3.3.6 ties the camera light to firmware 1.0.6 or later — check the version in the FPort 5 status frame before assuming a feature exists.

### Official specifications

| Parameter             | Official figure                                                                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN v1.0.3 Class A, OTAA by default                                                                                                              |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915 (§1.2); IN865 in §2.3.1 and §8                                                                       |
| Radio                 | max +22 dBm constant output, RX sensitivity down to −139 dBm (§1.3)                                                                                  |
| Supply                | built-in battery, 2.5–3.6 V                                                                                                                          |
| Battery               | 8500 mAh Li/SOCl2, non-rechargeable (ER26500 + SPC1520 pack, §4)                                                                                     |
| Battery limits        | self-discharge <1 %/year @ 25 °C; max continuous 130 mA; max boost 2 A for 1 s                                                                       |
| Sleep current         | 5 µA @ 3.3 V                                                                                                                                         |
| Transmit current      | 125 mA @ 20 dBm, 82 mA @ 14 dBm                                                                                                                      |
| Camera                | mono, 110° angle, 640×480, 64 KB image, 206.1 mW, DC 5 V                                                                                             |
| Camera current        | idle 6 µA; take photo 41.22 mA for 3171 ms                                                                                                           |
| Camera cable          | 150 cm; probe 46.2 × 29 × 13.8 mm; IP67                                                                                                              |
| I/O                   | battery output (2.6–3.6 V), +5 V controllable output, 3 × interrupt or digital IN/OUT, 3 × one-wire, 1 × UART, 1 × I2C                               |
| Operating temperature | −40…85 °C                                                                                                                                            |
| Configuration         | BLE 5.1 (60 s timeout), AT commands over UART, LoRaWAN downlinks                                                                                     |
| Uplink interval       | 20 min default                                                                                                                                       |
| Uplinks               | FPort 5 status 7 B; FPort 2 reading 15 B; FPort 3 image 8 B header + 200 B; FPort 4 clock log 2 B + 12 B per record; FPort 6 datalog 12 B per record |
| Interrupts            | two interrupt inputs (`AT+INTMOD1`, `AT+INTMOD2`, downlink `0x06`)                                                                                   |
| Order code            | `AIS01-LB-XX`, XX = band                                                                                                                             |
| Ingress               | probe IP67 (§1.3); enclosure rating not published                                                                                                    |

The DC 5 V and 206.1 mW figures belong to the camera module, which the board feeds from its controllable +5 V output. The table says nothing about the processor, the flash size or the time a photo takes to upload.

### Specifications the manual does not publish

The manual does not publish a battery life in years, an uplink count, or any completion of the "8500 mAh" arithmetic; §4 only links the Dragino battery information page. It does not state how many readings the flash holds, although `AT+PDTA` prints up to **416 pages**. It gives no recognition-accuracy figure in percent and no success rate for water, gas or power meter faces. The size of one image is "around 3K Bytes" in §2.3.3, but the packet count field is one byte, so the manual never says what happens to a photo that needs more than 255 fragments. No current is given for the AI processor itself, for a BLE session, or for one image uplink at high data rate; the only camera numbers are the idle 6 µA and the 3171 ms photo. Antenna gain, IP rating of the main enclosure, certifications, MTBF and the temperature limits of the battery pack are also absent, and §2.2 summarises the join as "press the button for 5 seconds" without reconciling it with the 1–3 s and >3 s gestures in §1.5.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook lists the AIS01-LB at all three retailers, the AUC adapter at all three, and two NB-IoT siblings that must not be confused with it. Prices are snapshots; IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT.

| Retailer | Listing                                                                        | Price                        | What it is                                         |
| -------- | ------------------------------------------------------------------------------ | ---------------------------- | -------------------------------------------------- |
| Antratek | `AIS01-LB-EU868`                                                               | €83.24 incl. / €69.95 excl.  | the LoRaWAN node, EU868                            |
| EXP-Tech | `AIS01-LB-EU868`                                                               | €54.80 excl.                 | same node, described as "pre-trained"              |
| IoT-Shop | "Dragino AIS01 LoRaWAN AI Image Recognition End Node (Meter Reading)" — no SKU | €66.52                       | the node; band not stated on the row               |
| Antratek | `AUC`                                                                          | €29.75 incl. / €25.00 excl.  | AIS-to-USB calibration adapter                     |
| IoT-Shop | `DG-AUC`                                                                       | €29.63                       | the same adapter                                   |
| EXP-Tech | `AUC`                                                                          | €23.00 excl.                 | "USB TTL adapter for AIS01-LB-EU868"               |
| IoT-Shop | `DG-AIS`                                                                       | €28.44                       | "AIS AI Image Sensor Camera" — spare camera module |
| Antratek | `AIS01-CB-GE`                                                                  | €104.66 incl. / €87.95 excl. | NB-IoT/LTE-M AI node — different product           |
| EXP-Tech | `AIS01-NB2-GE`                                                                 | €80.05 excl.                 | NB-IoT AI camera — different product               |

Three things matter for a buyer. First, the AIS01-LB is quoted between €54.80 and €69.95 excluding VAT — a 28 % spread — and the IoT-Shop row carries no order code, so its band cannot be confirmed. Second, every retailer prices the AUC adapter separately (€23.00 to €29.75), and §9 says number recognition "requires" it for the initial calibration: budget for it. Third, the AIS01-CB and AIS01-NB2 rows are cellular devices at roughly €80–105, excluded from the spec tables above.

### The official illustrations: what each figure shows

![Dragino AIS01-LB LoRaWAN AI image recognition node](https://wiki.dragino.com/assets/images/image-20240703155711-1-c382b8b3f95325da628e4943ace83bc1.png)

_The AIS01-LB: a LoRaWAN 1.0.3 Class A node whose camera probe reads a water, gas or electricity meter. Source: Dragino AIS01-LB §1.1._

![AIS01-LB motherboard pin definitions](https://wiki.dragino.com/assets/images/image-20230610163213-1-38ebb3d1857aa8fc6072de625cfa4edd.png)

_The motherboard pin definitions: battery output, +5 V controllable output, three interrupt/digital pins, three one-wire channels, UART and I2C. Source: Dragino AIS01-LB §1.7._

![AIS01-LB reset button and board layout for the LB version](https://wiki.dragino.com/assets/images/image-20250415164656-1-d77eac87989b7ec385eb78955e5397dd.jpeg)

_The LB-version board: the reset button reboots the device, JP2 powers the board and SW1 selects ISP or FLASH mode. Source: Dragino AIS01-LB §1.8.1._

![AIS01-LB registration sticker with DevEUI, AppEUI and AppKey](https://wiki.dragino.com/assets/images/image-20250328114314-1-baa5b72834d744625759ba49f77a340c.jpeg)

_The sticker shipped with each AIS01-LB carrying the default DevEUI, AppEUI and AppKey needed for OTAA. Source: Dragino AIS01-LB §2.2._

![AIS01-LB FPort 2 reading payload layout](https://wiki.dragino.com/assets/images/image-20240809152705-2-6528debb2b529a757b7992410aed9bef.png)

_The FPort 2 reading frame: 2-byte battery, 4-byte timestamp, 4-byte integer, 4-byte decimal and the 1-byte camera detection mark. Source: Dragino AIS01-LB §2.3.2._

![AIS01-LB FPort 2 battery field](https://wiki.dragino.com/assets/images/image-20240809152724-3-46420b41118c53d69b61678d9fbc4ffb.png)

_The battery field of the FPort 2 frame — two bytes of millivolts, e.g. 0x0E1C = 3612 mV. Source: Dragino AIS01-LB §2.3.2.1._

![AIS01-LB FPort 2 decimal field](https://wiki.dragino.com/assets/images/image-20240809153443-7-8fd1a607f9dbae3eabfccd92ef9c6ecd.png)

_The decimal field of the FPort 2 frame: four bytes that hold the digits after the decimal point, divided by 1 000 000. Source: Dragino AIS01-LB §2.3.2.4._

![AIS01-LB FPort 2 detection mark](https://wiki.dragino.com/assets/images/image-20240809153602-8-de633287a03dd2d7c7170fb757534440.png)

_The detection mark: the last byte of the FPort 2 frame is 01 when the camera is connected and 00 when it is not. Source: Dragino AIS01-LB §2.3.2.5._

![AIS01-LB FPort 3 image upload payload layout](https://wiki.dragino.com/assets/images/1715151066947-928-5b4ccae70f9ed3e0d4aae57a81f40b9d.png)

_The FPort 3 image fragment: timestamp, battery, total packets, packet number and up to 200 bytes of JPEG data. Source: Dragino AIS01-LB §2.3.3._

![AIS01-LB combined image reassembled from FPort 3 packets](https://wiki.dragino.com/assets/images/image-20240801092020-2-f642b5e68d29b12bd3c4540bb0a2a8d6.png)

_Rebuilding the photo: strip the first 8 bytes of every FPort 3 fragment, concatenate the JPEG bytes and convert the result to an image. Source: Dragino AIS01-LB §2.3.3.6._

![AIS01-LB FPort 6 datalog payload layout](https://wiki.dragino.com/assets/images/image-20240518163158-1-9c4b418aa1f618fd80216cc7cc5b231b.png)

_The FPort 6 datalog: 12-byte records of timestamp, integer and decimal, sent after a rejoin without the battery prefix. Source: Dragino AIS01-LB §2.3.5._

![AIS01-LB ThingsEye dashboard](https://wiki.dragino.com/assets/images/image-20240803161147-10-afa9a202a46579fce0ff2e94aaa0760b.png)

_The ThingsEye dashboard pulled together from the rule chain and dashboard template: battery, reading, image and command modules. Source: Dragino AIS01-LB §2.6.5._

![AIS01-LB camera calibration downlink](https://wiki.dragino.com/assets/images/d7e37ddf70cff0c77b27fb680300d6f5-3fe9edefb214f0824be7930d85eaabb1.png)

_Issuing the calibration instructions: downlink 0x36 carries the digit count and the X/Y coordinate pair of every digit on the dial. Source: Dragino AIS01-LB §3.3.2._

### Package contents, packing and the ACT button

§9 names one item: **AIS01-LB LoRaWAN AI Image Recognition End Node × 1**, in a 145 × 100 × 50 mm package weighing 285 g. The optional accessory is the **AUC UART configurator** (100 × 80 × 30 mm, 40 g), and §9's note is explicit: "If the number recognition feature is required, you must purchase an AUC USB TTL adapter to perform the initial calibration of the camera."

No mounting bracket is in the box, and §11 explains why: water meters come in many sizes, so the fixture that holds the camera in front of the register is site-made and "the installation bracket is not included in delivery". Its field photographs (Step 1 to Step 3) show the camera on the meter, the before/after comparison and the calibration step, and warn that strong ambient light — sun or a lamp — must be blocked with a cover such as cardboard to stop reflections spoiling the reading.

There is no battery in the package to fit and no screwdriver step in the manual: the node ships with its ER26500 + SPC1520 pack wired in and in deep sleep. To wake it, press the ACT button for more than 3 s (§1.5); to store it again, press five times (red LED on for 5 s). The AUC adapter, a USB-TTL lead, the calibration coordinates and a known meter reading are the only bench items the manual assumes.

### Uplink payload: bytes, sentinels and worked decodes

Five ports, five layouts (§2.3). Whole frames are big-endian unless a field is noted as reversed.

**FPort 5 — device status, 7 bytes** (§2.3.1):

| Byte | Field            | Encoding                                                                                                                                                                              |
| ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x1C` = AIS01-LB                                                                                                                                                                     |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4    | Sub-band         | `0x00`–`0x08` for AU915/US915; `0x0B`–`0x0C` for CN470; `0x00` otherwise; `0xFF` = none                                                                                               |
| 5–6  | Battery          | millivolts, `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                    |

**FPort 2 — the reading, 15 bytes** (§2.3.2):

| Byte  | Field          | Encoding                                                             |
| ----- | -------------- | -------------------------------------------------------------------- |
| 0–1   | Battery        | millivolts; `0x0E1C` = 3612 mV                                       |
| 2–5   | SysTime        | Unix timestamp; `0x66B5C1B0` = 2024-08-09 07:13:52 UTC               |
| 6–9   | Integer        | digits before the decimal point; `0x00007A15` = 31253                |
| 10–13 | Decimal        | digits after the point ÷ 1 000 000; `0x0006BF6F` = 442223 → 0.442223 |
| 14    | Detection mark | `0x01` camera connected, `0x00` not connected                        |

The manual's worked frame is `0E1C 66B5C1B0 00007A15 0006BF6F 01`: 3612 mV, 2024-08-09 07:13:52, reading **31253.442223**, camera connected. Older firmware stops at 14 bytes (FAQ 7.2) — the fifteenth byte is the camera-present flag added later. The manual's own text for the decimal misprints the value as `0x0006VF6F`, and the decoder applies different divisors above 100 000, so check the raw bytes against this table rather than trusting one code path.

**FPort 3 — image upload** (§2.3.3): 4-byte timestamp, 2-byte battery (`0x0BBE` = 3006 mV), 1-byte total packets, 1-byte packet number starting at 0, then up to 200 bytes of JPEG. A photo is "around 3 kB", so it needs the highest data rate — more than 210 bytes per uplink — and the server must first send downlink `0x0B01`. To rebuild the image, concatenate the fragments **after dropping the first 8 bytes of each**, then treat the result as a file; §2.3.3.6 shows the `FFD8FFE0…` JPEG magic as the first bytes of packet 0.

**FPort 4 — clock log** (§2.3.4): 2-byte battery, then 12-byte records of 4-byte timestamp, 4-byte integer, 4-byte decimal — the records' **byte order is reversed** relative to FPort 2. The manual's example payload `0A8C 663C66C6 02000000 3CAE0100 …` decodes to 2700 mV and five readings, with `0x02000000` → 2 and `0x3CAE0100` → `0x0001AE3C` = 11014. **FPort 6 — datalog** (§2.3.5) repeats the same 12-byte records without the battery prefix, e.g. `66482503 00080002 0007A120` → 2024-05-18 01:53:00, 2, 500000 ÷ 10⁶ = 0.5.

**Decoder behaviour.** Port 2 reports `Reading`, `BatV`, `Data_Time` and `Node_type` but not the detection mark; port 3 returns only battery, time and packet numbers — never image bytes. Port 4 walks 32 records regardless of length; ports 5 and 6 follow the manual except for the model constant.

### Configuration: AT commands and downlinks

Configuration is BLE 5.1 (AT commands over the BLE console — Dragino's recommended route), AT commands over a UART TTL adapter, or LoRaWAN downlinks (§3.1). The general commands — interval, join mode, confirmed uplinks, ADR/DR/TXP — are shared with every Dragino node on the DLWS-005 stack; the AIS01-specific ones are below (§3.3).

| Task                  | AT command                               | LoRaWAN downlink                        |
| --------------------- | ---------------------------------------- | --------------------------------------- |
| Uplink interval       | `AT+TDC=1200000` (ms)                    | `01` + 3 bytes of seconds               |
| Working mode          | `AT+AISMODE=1,2`                         | `350100000002` (mode 1, error 2)        |
| Mode 0 / mode 2       | `AT+AISMODE=0` / `AT+AISMODE=2,300000,2` | `3500` / `3502000493E000000002`         |
| Calibration points    | — (GUI)                                  | `36` + count + X/Y pairs, little-endian |
| Interrupt mode 1 / 2  | `AT+INTMOD1=3`, `AT+INTMOD2=2`           | `06000003`, `06000102`                  |
| ACK request mode      | `AT+PNACKMD=1`                           | `3401`                                  |
| Print flash pages     | `AT+PDTA=1,3` (max 416 pages)            | none                                    |
| Clear flash records   | `AT+CLRDTA`                              | none                                    |
| Clock log             | `AT+CLOCKLOG=1,65535,1,5`                | none                                    |
| Camera light (≥1.0.6) | `AT+AISLED=1`                            | `0801`                                  |
| Device status request | —                                        | `2601`                                  |

**Working mode in detail.** `AT+AISMODE=1,2` is the factory setting: three samples are taken quickly, sorted, and only the middle value is sent, with "2" as the permitted step from the previous reading. `AT+AISMODE=2,300000,2` samples every 300 000 ms (5 minutes) and uploads the maximum of four samples, so the default cadence is one packet per 20 minutes even though the sample timer is 5 minutes; §3.3.1 notes that in mode 2 the packet is sent immediately after the fourth sample and that modes 0 and 1 keep following `AT+TDC`.

**Calibration.** Downlink `0x36` carries the number of digits and one little-endian X/Y pair per digit: the manual's example is `36 00 05 7c00 5f00 8300 6700 a800 4d00 a900 6300 bd00 4b00 bf00 6100 e400 4600 e400 5e00` — five digits, the first at (125, 95). Coordinates are written byte-swapped (125 = `0x007C` → `7C 00`); how to obtain them is in Dragino's AI Image Sensor Calibration article referenced in §1.1.

**Interrupts, ACK mode and storage.** `AT+INTMOD1` and `AT+INTMOD2` set the trigger for the two GPIO interrupt inputs: 0 off, 1 both edges, 2 falling, 3 rising; downlink `06` is followed by `00 00 xx` for INTMOD1 or `00 01 xx` for INTMOD2. `AT+PNACKMD=1` (downlink `0x34 01`) makes the node request an ACK and re-send the unacknowledged records at the next ACK — the switch behind FPort 6. `AT+PDTA=1,3` prints flash pages 1 to 3 (maximum 416) in rows of date, integer and decimal; `AT+CLRDTA` erases the stored records.

**Clock log.** `AT+CLOCKLOG=a,b,c,d`: `a` enables (0/1), `b` is the start in seconds (0–3599, or 65535 to start after the first packet), `c` the sampling interval in minutes (0–255) and `d` how many entries ride on each `AT+TDC` uplink (maximum 8). The manual's example `AT+CLOCKLOG=1,65535,1,5` with `AT+TDC=30000` records one reading a minute and sends the last five with every uplink; server time must be synchronised first. The camera light is `AT+AISLED=1` or `0801`, with firmware 1.0.6 or later on the node and the camera.

**BLE and UART.** BLE turns on after an uplink press, activation or reset and shuts off after 60 s without a connection (§1.6). On the board, JP2 powers the node, SW1 selects ISP (upgrade) or FLASH (run) mode and the reset button reboots it (§1.7); firmware arrives over the air (§6) or over UART.

### Downloads and technical documents

| Resource                                           | Link                                                                                                                                        |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Decoder repository (AIS01 folder)                  | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                                                              |
| Current AIS01-LB manual                            | https://wiki.dragino.com/docs/LoRaWAN-End-Node/ai-image-recognition/ais01-lb/                                                               |
| Device firmware (§6)                               | https://www.dropbox.com/scl/fo/36lwybl9trog871km5o7y/AFNQGdco3E5YoFMG57GNohs?rlkey=f1grlhfcwxfuzgjinuopkdzmg\&st=sxudgifz\&dl=0             |
| Camera firmware (§3.3.6)                           | https://www.dropbox.com/scl/fo/jhdb62q0pe7tbcw7f0deh/AMgkCH75jkg7FxaB5M4hC0A?rlkey=tlyt4jsl277wzfjmc0bfmzmz8\&e=1\&st=d1nyai71\&dl=0        |
| ThingsEye decoder, rule chain and dashboard (§2.6) | https://www.dropbox.com/scl/fo/2sg3lt6m1ksi4yfstd6ft/AIWNnOwIYDAsPLITzVkJkY8/thingseye?rlkey=u5f72d1l2kk4fynmzebcvml3a\&st=udveedtw\&dl=0   |
| Node-RED flow (§2.7)                               | https://www.dropbox.com/scl/fo/2sg3lt6m1ksi4yfstd6ft/AAyVR\_Cghmzlv9kwk4ELj-c/node%20red?rlkey=u5f72d1l2kk4fynmzebcvml3a\&st=udveedtw\&dl=0 |
| AT command and downlink reference (DLWS-005)       | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/                                                           |
| OTA / image update guide                           | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                                                             |
| Battery life calculation                           | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                                                                |
| Dragino support                                    | support@dragino.cc (the AIS01-LB manual's §10 address); support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                |

§1.1 also links two wiki articles that have no separate file in the box: "Update Firmware for the AI Sensors" for the digital-wheel and pointer dials, and "AI Image Sensor Calibration" for camera calibration and assembly photographs. §2.6 and §2.7 point to the ThingsEye rule chain (`ais01_rule.json`), dashboard (`ais01 dashboard.json`) and Node-RED flow inside the shared folder above.

### Frequently asked questions

**How do I turn on and join the AIS01-LB?** Press the ACT button for more than 3 s (§1.5): the green LED fast-blinks five times, the node enters OTA mode for 3 s and joins. Register it first as LoRaWAN 1.0.3 OTAA with the DevEUI, AppEUI and AppKey on the sticker (§2.2).

**What does each port carry?** FPort 5 status (7 bytes, model `0x1C`), FPort 2 the 15-byte reading, FPort 3 image fragments after `0x0B01`, FPort 4 clock-log records, FPort 6 datalog records. See §2.3.

**Why is my FPort 2 payload only 14 bytes?** FAQ 7.2: the earliest firmware had no fifteenth byte; the new byte reports whether the camera is connected (`01` yes, `00` no).

**How do I get the photo?** Send downlink `0x0B01`, or type `0B01` in the ThingsEye / Node-RED command box (§2.6.5, §2.7.4). The node uploads on FPort 3 only at the highest data rate; drop the first 8 bytes of each fragment and join the rest (§2.3.3.6).

**How do I calibrate the number reading?** With the AUC USB-TTL adapter and the camera calibrated per the AI Image Sensor Calibration article, then send downlink `0x36` with the digit count and X/Y coordinates of each digit (§3.3.2). Recalibrate if readings drift (§7.4).

**Why does the node restart every hour?** FAQ 7.1: a firmware fault fixed in v1.0.2; check the version bytes in FPort 5.

**How do I turn the camera light on?** `AT+AISLED=1` or downlink `0801`, with node firmware 1.0.6 or later and the matching camera firmware (§3.3.6).

**What are the three working modes?** 0 sends every sample, 1 (default) sends the middle of three quick samples, 2 samples every 5 minutes and sends the maximum of four (§1.4, §3.3.1).

### Step-by-step: register and commission on a LoRaWAN network server

Dragino AIS01-LB AI image recognition node is a LoRaWAN 1.0.3 Class A AI camera node: an on-board processor reads the digits of a water, gas or electricity meter from a photograph, uplinks the reading on FPort 2 every 20 minutes by default, and can send the JPEG itself in 200-byte FPort 3 fragments when the server requests it with downlink `0x0B01`. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino AIS01-LB AI image recognition node the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ais01-image-recognition`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The AIS01-LB joins by OTAA and runs Class A. Its **first uplink after a successful join is the FPort 5 device status** — model `0x1C`, firmware, band, sub-band and battery — and the FPort 2 reading follows on the 20-minute schedule. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, AppEUI and AppKey from the sticker in the package, then press and hold the ACT button for more than 3 s: the green LED fast-blinks five times, the node spends 3 s in OTA mode and then joins. A 1–3 s press sends an uplink and opens BLE for 60 s.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Five uplink ports must be routed separately: **FPort 5** the 7-byte device status sent on join, **FPort 2** the 15-byte reading, **FPort 3** the image fragments (only after downlink `0x0B01`), **FPort 4** the clock-log records and **FPort 6** the datalog replayed after a rejoin. A decoder that treats every port as FPort 2 will misread the status frame that arrives first — byte 0 is `0x1C`, not a battery voltage. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default for the FPort 2 reading (§2.1, §2.3.2) — `AT+TDC` takes milliseconds and the `0x01` downlink takes three bytes of seconds; in mode 2 (`AT+AISMODE=2`) the send interval follows the sampling period instead, so four samples at 5 minutes produce one uplink every 20 minutes (§3.3.1). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The AIS01-LB runs on a **8500 mAh Li/SOCl2** pack and the manual publishes sleep **5 µA** at 3.3 V and LoRa transmit **125 mA at 20 dBm** (§1.3), but no life in years: §4 only links the battery information page. At the default 20-minute interval the node sends **72 uplinks a day**. If a 15-byte frame at SF10 costs roughly 0.4 s of airtime at 125 mA, that is 50 mAs per uplink, or `72 × 50 = 3 600 mAs = 1 mAh` a day — about 0.36 Ah a year. The **camera** dominates: each photo draws 41.22 mA for 3171 ms, about `41.22 × 3.171 = 130.7 mAs`; in the default mode 1 every reading is three photos, so `3 × 130.7 = 392 mAs = 0.109 mAh` per reading and `72 × 0.109 = 7.8 mAh` a day — **2.86 Ah a year**. Sleep at 5 µA adds `0.005 × 8760 = 44 mAh` a year and the camera's 6 µA idle adds about 0.05 Ah a year, so the stack is roughly 4.2 Ah a year before self-discharge (<1 % a year at 25 °C) and regulator losses: an upper bound near two years of nameplate capacity, not a promise.

That is why the mode and the interval matter more than the radio. Mode 0 sends a photo on every sample and triples the camera energy of the default; a 60-minute interval or `AT+AISMODE=2` with a longer sample period cuts the daily photo count; alarm and interrupt uplinks each add a reading.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes a sleep current of **5 µA** at 3.3 V, a LoRa transmit current of **125 mA at 20 dBm** (82 mA at 14 dBm) and a camera that draws **41.22 mA for 3171 ms** per photo — 206.1 mW at 5 V, 6 µA when idle (§1.3). The 8500 mAh Li/SOCl2 pack is not rechargeable: its 2.5–3.6 V range sets the endpoint, self-discharge is quoted at <1 % per year at 25 °C, and the maximum continuous current is 130 mA with 2 A boost for 1 s. In the default working mode each reading costs three photographs, so the camera, not the radio, is the dominant load. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The AIS01-LB is an indoor, in-enclosure device: the camera sits at the end of a 150 cm cable, aimed at a meter face, usually inside a meter cabinet, a plant room or a riser. The 110° mono lens at 640×480 needs a clear, glare-free view of the register; §11 warns that strong ambient light needs a cardboard shade. The −139 dBm sensitivity and +22 dBm output are an SX1262 radio figure quoted for the node; they say nothing about how well the camera reads a scratched dial, which is a lighting and mounting problem, not an RF one.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

There is no `AT+5VT`-style programmable rail on the AIS01-LB, but the board does expose a controllable +5 V output, three one-wire channels, an I2C bus, a UART and three digital/interrupt pins (§1.3) — enough for a small external sensor, at the cost of extra current the manual does not quantify. The levers it does quantify are the interval (`AT+TDC`, downlink `01`), the working mode (`AT+AISMODE`, `0x35`), the camera light (`AT+AISLED`, `0x08`) and the interrupt inputs (`AT+INTMOD`). For a long deployment, keep the default mode 1 and a 20-minute or longer interval, leave `AT+AISLED=0`, and remember that every `0x0B01` image request adds five high-data-rate uplinks that no battery table in the manual covers.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino AIS01-LB AI image recognition node; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The AIS01-LB is powered by a **8500 mAh Li/SOCl2 ER26500 + SPC1520 pack** (§4): a primary, non-rechargeable lithium cell with a 2.5–3.6 V working range, a maximum continuous current of 130 mA and a 2 A, 1 s boost limit (§1.3). Do not attempt to recharge it or substitute a rechargeable cell of different voltage. The pack is built into the node and the manual offers a battery information and replacement page rather than a door or a cradle, so treat replacement as a service job. Spent Li/SOCl2 cells must go to a battery collection point under local rules; §5's "expose the solar panel to sunlight" advice belongs to the solar models and not to this pack.

### Deployment scenarios

#### A water meter in a block's meter cabinet

Mount the camera on the meter fixture with the register centred in the 110° view, shade it from the cabinet lamp with a cardboard hood if glare shows in the photo, and join the node as LoRaWAN 1.0.3 OTAA with `AT+AISMODE=1,2` so single misreads are filtered. Leave the interval at 20 minutes; the reading arrives on FPort 2 with the timestamp of the sample.

**What to verify**: the FPort 5 frame shows `0x1C` and the firmware, the FPort 2 detection mark is `01`, the decoded `Reading` matches the dial, and a `0x0B01` request returns FPort 3 fragments whose reassembled JPEG shows the same digits.

#### Reading a gas meter on a rejoin-triggered datalog

Where the gateway is intermittent, set `AT+PNACKMD=1` so the node asks for an ACK and stores what was not acknowledged; after the link returns the records come back on FPort 6, 12 bytes each. Combine with `AT+TDC=3600000` if the contract is one reading an hour.

**What to verify**: an FPort 6 reply only after a rejoin, the records' reversed byte order (the timestamp reads normally, the integer and decimal are little-endian), and that the datalog's decoded readings match the FPort 2 values of the same day.

#### Four readings an hour for a billed batch — the clock log

`AT+CLOCKLOG=1,65535,1,5` with `AT+TDC=30000` records one sample a minute and sends the last five on each uplink on FPort 4 — battery first, then 12-byte records in reversed byte order (§2.3.4).

**What to verify**: the record count matches `d` (max 8), timestamps are one minute apart, and the server time was synchronised before the command.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino AIS01-LB AI image recognition node. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                                          | Fix                                                                                                                                                                                                                                                                                           |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Camera reading is wrong or drifts            | Camera not calibrated, glare from sun or lamp, scratched dial, or firmware older than 1.0.2           | Recalibrate with the AUC adapter and downlink `0x36`; shade the dial (§11); check the FPort 5 firmware                                                                                                                                                                                        |
| FPort 2 detection mark is `00`               | Camera cable or connector, or the camera is not seen by the board                                     | Check the camera connector, power-cycle the node, read the mark again (`01` = connected)                                                                                                                                                                                                      |
| FPort 3 never arrives                        | `0x0B01` was never sent, the data rate is too low for 200-byte packets, or the camera is disconnected | Send `0x0B01` and wait for the next uplink; use the highest data rate (more than 210 bytes); check the detection mark                                                                                                                                                                         |
| Reassembled image will not open              | First 8 bytes of each fragment were not dropped, or packets were joined out of order                  | Drop the 8-byte header from every FPort 3 payload, sort by packet number, then decode the stream as JPEG                                                                                                                                                                                      |
| Node restarts every hour                     | Firmware older than v1.0.2 (§7.1)                                                                     | Update the firmware, check the version in FPort 5                                                                                                                                                                                                                                             |
| Clock log missing                            | `AT+CLOCKLOG` not enabled, time not synchronised first, or fewer records than `d`                     | Enable, sync server time before the command, and allow for the reset note in §3.3.8                                                                                                                                                                                                           |
| Datalog FPort 6 is empty                     | `AT+PNACKMD=0` or no missed ACK since the last erase                                                  | Set `PNACKMD=1`; wait for a missed uplink; `AT+CLRDTA` clears records                                                                                                                                                                                                                         |
| Reading shows 0 or a huge decimal            | Decoder divisor branch on the decimal field, or the dial has no digits visible                        | Read the raw bytes: decimal ÷ 1 000 000 (`0x0006BF6F` → 0.442223); aim the camera and re-calibrate                                                                                                                                                                                            |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                         | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                           |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                              | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                                          |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode                     | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — byte 0 is `0x1C` for AIS01-LB — and the last byte of the FPort 2 frame is the camera detection mark: `0x01` means the camera is connected, `0x00` means it is not |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                 | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                                         |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell              | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                            |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload                            | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                               |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing                          | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                                      |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults                           | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                             |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                           | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                                 |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough                     | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                            |

### References and validation

This page was written from the Dragino Documentation Center article **AIS01-LB** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/ai-image-recognition/ais01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino AIS01-LB AI image recognition node was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual and decoder inconsistencies found during this review. First, the published decoder checks `bytes[0] == 0x38` on FPort 5 and labels the unit `AI01_LB`, while §2.3.1 states the AIS01-LB model code is `0x1C`: a status frame decoded with the repository decoder reports model `NULL`. Second, the FPort 2 branch of the decoder never returns the detection mark (byte 14) and applies a different divisor for decimal values above 100 000, whereas §2.3.2 gives one rule — decimal ÷ 1 000 000 — and §2.3.2.4's own printed `0x0006VF6F` is a typo for `0x0006BF6F`. Third, the FPort 3 branch returns only battery, time, total packets and packet number: it never returns image data, and it contains a leftover reading branch that references `decimal` and `integer` from FPort 2. Fourth, the FPort 4 decoder loops over 32 records regardless of payload length and reads times big-endian while integers and decimals are little-endian; §2.3.4 warns the record order is reversed but only by example. Fifth, the FPort 6 decoder loops 3 324 records and divides decimals below 100 000 by 1 000, inconsistent with the ÷ 1 000 000 used on FPort 2. Sixth, §1.2's feature list omits IN865 while §2.3.1 and §8 include it. Seventh, §2.2 says "press the button for 5 seconds" although §1.5 defines 1–3 s as an uplink and >3 s as activation. Eighth, FAQ 7.3 answers a question about the solar panel model's protected battery, which does not exist on the Li/SOCl2 AIS01-LB. Ninth, §3.3.3 prints the interrupt commands with the label "Set Transmit Interval". Tenth, the packet-count byte limits an image to 255 fragments, a limit the manual never mentions while describing "around 3 kB" photos.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LCC01 load cell converter](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino DS20L distance detector](dragino-ds20l-smart-distance-detector.md) · [Dragino LMS01 leaf moisture sensor](dragino-lms01-llms01-leaf-moisture-sensor.md) · [Dragino TC01 thermocouple converter](dragino-tc01-lb-lb-thermocouple-converter.md) · [Dragino T68DL temperature sensor](dragino-t68dl-temperature-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
