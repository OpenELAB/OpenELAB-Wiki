---
description: >-
  Dragino SE01-LB/LS LoRaWAN soil moisture, soil temperature and EC sensor
  guide: FPort 2 and FPort 3 payload decoding, MOD=0 and MOD=1 frames, interrupt
  and counting modes, DS18B20 probe, datalog polli
keywords:
  - Dragino SE01
  - SE01-LB
  - SE01-LS
  - LoRaWAN soil moisture sensor
  - soil EC sensor
  - SE01 payload decoder
  - SE01 FPort 2
  - SE01 datalog
  - SE01 AT commands
  - SE01 downlink
  - FDR soil moisture sensor
  - LoRaWAN soil temperature
  - SE01 counting mode
  - Dragino SE01 troubleshooting
  - SE01 soil conductivity
---

# Dragino SE01-LB/LS LoRaWAN Soil Moisture, Temperature and EC Sensor: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **Dragino SE01-LB/LS LoRaWAN Soil Moisture & EC Sensor**: a single-probe, three-in-one soil sensor that reports volumetric water content, soil temperature and soil electrical conductivity, with an optional external DS18B20 probe. Order codes are **SE01-LB-XX** (8500 mAh Li-SOCl₂) and **SE01-LS-XX** (solar panel plus 3000 mAh Li-ion), where `XX` is the band (`EU868`, `US915`, `AU915`, `AS923`, `KR920`, `IN865`, `CN470` or `EU433`). Do not confuse it with the **SE0X-LB/LS** four-depth probe family (a different manual, different payload and different probe), with the cellular siblings **SE01-CB**, **SE01-CS**, **SE01-NB**, **SE0X-CB**, **SE0X-NB** and **SE0X-NS** (NB-IoT/LTE-M radios that cannot be commissioned with LoRaWAN keys), or with **DR-SE-6P**, which is a spare probe/accessory listed by the retailers rather than a complete node. Confirm the exact suffix, band and probe count on the order.
{% endhint %}

### What the SE01-LB/LS is — and what it is not

The SE01-LB/LS is a battery-powered **LoRaWAN 1.0.3 Class A soil sensor**. Dragino describes it as being "designed to measure the soil moisture of saline-alkali soil and loamy soil", using the **FDR (frequency domain reflectometry)** method with **compensation from soil temperature and conductivity**. The same probe also reports **soil temperature** through an RTD element and **soil conductivity (EC)**, which the manual frames as the soluble salt concentration in soil or the soluble ion concentration in liquid fertiliser or growing medium. It is factory-calibrated, pre-loaded with OTAA keys, and after activation it joins and uplinks at a **20-minute default interval**. Configuration is available over BLE 5.1, over the AT command console and over LoRaWAN downlinks, and firmware can be updated over the air.

Three properties separate the SE01 from a generic "soil moisture" probe. First, it is a **three-in-one** measurement: moisture in % V/V, temperature in °C and EC in µS/cm all arrive in one 11-byte frame, and the moisture reading is already temperature- and EC-compensated in the sensor. Second, it has an **optional external DS18B20** input on its terminal block, so a second, independent temperature point can be wired to the same node (§1.9). Third, since **firmware V1.3.1** the node has a second measurement mode: alongside the normal interrupt uplink there is a **counting mode** that appends a 4-byte event counter to the frame and is configured by `AT+COUNTMOD` and `AT+SETCNT`.

It is **not** a pH sensor (that is the SPH01), not an air temperature and humidity sensor (LHT65N, S31), not the four-depth profile probe family (SE0X-LB/LS), and not a gateway. It has no relay output, no display and no documented alarm-threshold feature. The body is quoted as an **IP66 waterproof enclosure** in the feature list while §2.8 says the device was "tested and verified to meet the IP67 water proof level" — treat those as different claims and read the installation notes below. The `CB`, `CS` and `NB` suffixes are cellular radios with separate manuals.

### Variant and probe matrix

| Model                                    | Radio                 | Probe / sensing                                              | Battery                       | Notes                                                                 |
| ---------------------------------------- | --------------------- | ------------------------------------------------------------ | ----------------------------- | --------------------------------------------------------------------- |
| `SE01-LB-XX`                             | LoRaWAN 1.0.3 Class A | One FDR probe: moisture, soil temperature, EC; DS18B20 input | 8500 mAh Li-SOCl₂             | The LoRaWAN model documented on this page                             |
| `SE01-LS-XX`                             | LoRaWAN 1.0.3 Class A | Same probe; LS probe and bracket drawings in §1.10.2         | Solar panel + 3000 mAh Li-ion | Same payload and commands; needs light                                |
| `SE01-CB-GE`, `SE01-CS-GE`, `SE01-NB-GE` | NB-IoT / LTE-M        | Same sensing concept                                         | Internal or solar             | Cellular siblings, different manual                                   |
| `SE0X-LB-XX`, `SE0X-LS-XX`, `SE0X-XB`    | LoRaWAN               | **Four** soil probes on one transmitter                      | 8500 mAh or solar             | Different manual, different payload; not the SE01                     |
| `SE0X-CB-GE`, `SE0X-NB-GE`, `SE0X-NS-GE` | NB-IoT / LTE-M        | Four-probe variant, cellular                                 | Internal or solar             | Not LoRaWAN                                                           |
| `DR-SE-6P`                               | Accessory             | Spare soil moisture and EC probe for the SE0X family         | —                             | Sold as an accessory, not a node; check fit before buying for an SE01 |

The SE01-LB and SE01-LS share one manual, one decoder folder (`SE01-LB`) and one command set. In an asset register record the **full order code** including the band, because the band is set by firmware image and cannot be changed by a downlink.

### Official specifications

| Parameter                        | Official value from the reviewed Dragino manual                                                                                             |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN protocol                 | LoRaWAN 1.0.3, Class A, OTAA; default uplink interval 20 minutes                                                                            |
| Regional bands                   | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; each band uses its own firmware                                                     |
| Frequency range and output       | 862–1020 MHz; max +22 dBm constant RF output                                                                                                |
| Receiver sensitivity             | Down to −139 dBm                                                                                                                            |
| Soil moisture                    | Range 0–100.00 % V/V; resolution 0.01 %; accuracy ±3 % (0–53 %), ±5 % (above 53 %); FDR with temperature and EC compensation                |
| Soil temperature                 | Range −40.00 to +85.00 °C; resolution 0.01 °C; accuracy better than 0.3 °C from −10 to 50 °C, better than 0.6 °C elsewhere; RTD, calibrated |
| Soil conductivity (EC)           | Range 0–20000 µS/cm at 25 °C (0–20.0 EC); resolution 1 µS/cm; accuracy 2 % FS; temperature compensated                                      |
| External probe input             | One DS18B20 digital temperature sensor on the terminal block (§1.9)                                                                         |
| Supply and operating temperature | Built-in battery 2.5–3.6 V; operating temperature −40 to +85 °C                                                                             |
| Battery (LB)                     | 8500 mAh Li-SOCl₂, non-rechargeable; self-discharge <1 %/year at 25 °C; max continuous current 130 mA; max boost 2 A for 1 s                |
| Battery (LS)                     | Solar panel plus 3000 mAh rechargeable Li-ion battery                                                                                       |
| Sleep and transmit current       | 5 µA at 3.3 V in sleep; 125 mA at 20 dBm and 82 mA at 14 dBm when transmitting                                                              |
| Configuration                    | BLE v5.1 (active after a button press or power-on, off after 60 s idle), AT commands, LoRaWAN downlinks, wireless OTA                       |
| Enclosure                        | "IP66 Waterproof Enclosure" in the feature list; §2.8 states the device is tested to IP67                                                   |
| Packing data                     | SE01-LB 195 × 125 × 55 mm, 475 g; SE01-LS 255 × 115 × 65 mm, 540 g                                                                          |
| Stated service life              | Up to 5 years for the LB battery version                                                                                                    |

### Specifications the manual does not publish

| Item                                    | Status in the reviewed Dragino documentation                                                                                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Probe dimensions and insertion depth    | The LB and LS probe drawings are published as images (§1.10.1 and §1.10.2) but the text gives no dimensions and no minimum insertion depth                                   |
| Soil-type calibration curves            | Only a factory calibration for "mineral soil" is claimed, and the FAQ points to a separate calibration PDF for other soils                                                   |
| Salinity tolerance of the probe         | EC is quoted up to 20000 µS/cm; the long-term corrosion behaviour of the probe at the top of that range is not documented on this page                                       |
| Datalog record capacity                 | The page describes the datalog and the FPort 3 record format but does not print a record count for the SE01 (the poll interval is 5–255 s)                                   |
| Battery-life table per spreading factor | Not printed; Dragino links a battery information and power-consumption analysis and a separate battery-life guide                                                            |
| count\_mod bit position                 | The manual prints the bit for MOD only (`(byte >> 7) & 1`); the reference decoder reads `s_flag` from bit 4 and the low nibble as `i_flag`, but does not extract `count_mod` |
| Firmware version at shipment            | Not guaranteed; read it with the `0x26 01` status request after commissioning                                                                                                |

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 14 SE01/SE0X rows across IoT-Shop, Antratek and EXP-Tech, plus accessory rows. Roughly half are LoRaWAN SE01 units and the rest are the four-probe SE0X family or cellular radios. Antratek publishes prices with and without VAT, EXP-Tech and IoT-Shop publish one price each. No currency conversion is applied.

| Retailer | SKU in the workbook                                                        | Price as collected                | Official reading               | Assessment                                                     |
| -------- | -------------------------------------------------------------------------- | --------------------------------- | ------------------------------ | -------------------------------------------------------------- |
| Antratek | `SE01-LB-EU868`                                                            | €118.94 incl. / €99.95 excl. VAT  | SE01-LB, one probe, EU868      | Base LoRaWAN unit; consistent                                  |
| EXP-Tech | `SE01-LB-EU868-8`                                                          | €92.60 excl. VAT                  | SE01-LB-EU868                  | Same model, lower net price; the `-8` suffix is the shop's own |
| Antratek | `SE01-LS-EU868`                                                            | €130.84 incl. / €109.95 excl. VAT | SE01-LS solar                  | Consistent                                                     |
| EXP-Tech | `SE01-LS-EU868`                                                            | €103.90 excl. VAT                 | SE01-LS solar                  | Consistent                                                     |
| IoT-Shop | "Dragino SE01 LoRaWAN Soil Moisture Sensor (Temperature, Conductivity)"    | €124.83                           | SE01, no SKU printed           | Ask whether it is LB or LS and which band                      |
| Antratek | `SE0X-LB-EU868`                                                            | €65.39 incl. / €54.95 excl. VAT   | SE0X-LB four-probe family      | Cheaper because it is a different product; not the SE01        |
| EXP-Tech | `SE0X-LB-EU868`                                                            | €49.80 excl. VAT                  | SE0X-LB                        | Same family, lower net price                                   |
| Antratek | `SE0X-LS`                                                                  | €74.91 incl. / €62.95 excl. VAT   | SE0X-LS solar                  | Different manual and payload                                   |
| EXP-Tech | `SE0X-LS-EU868`                                                            | €56.20 excl. VAT                  | SE0X-LS                        | Same; band stated                                              |
| IoT-Shop | "Dragino SE0X-XB LoRaWAN Soil Moisture Sensor (Temperature, Conductivity)" | €55.81                            | SE0X-XB                        | Four-probe family; no band printed                             |
| Antratek | `DR-SE-6P`                                                                 | €71.34 incl. / €59.95 excl. VAT   | Spare probe accessory for SE0X | Not a node; confirm it fits the SE01 before ordering           |
| IoT-Shop | `DG-DR-SE-6P`                                                              | €61.76                            | `DR-SE-6P` probe               | Same accessory, middle price                                   |
| EXP-Tech | `DR-SE-6P`                                                                 | €51.00 excl. VAT                  | `DR-SE-6P` probe               | Lowest accessory price                                         |

Two patterns matter for purchasing. First, the SE01 and the SE0X are both sold as "soil moisture and EC" sensors but the SE01 rows are roughly twice the price of the SE0X rows, because they are different products with different manuals — compare the order code, not the title. Second, the workbook also carries cellular `CB`, `CS` and `NB` rows in the same price band, so the suffix is what identifies the radio.

### The official illustrations: what each figure shows

![Dragino SE01-LB/LS LoRaWAN soil moisture, temperature and EC sensor](https://wiki.dragino.com/assets/images/image-20240105090614-2-5310af3d2192ffb308fe6eee337446fa.png)

_The SE01-LB/LS product page image from the Documentation Center. One probe carries the moisture, temperature and EC elements; the enclosure holds the radio, battery and the terminal block for the optional DS18B20. Source: Dragino Documentation Center, SE01-LB/LS §1.1._

![SE01-LB/LS button and LED behaviour table](https://wiki.dragino.com/assets/images/image-20250416162329-4-b3c9824e8356512944b9f193085713f1.jpeg)

_The ACT button and LED table from §1.6. The same gesture set is used across the Dragino end-node family: a short press uplinks, a long press activates and a five-press sequence deactivates. Source: Dragino Documentation Center, SE01-LB/LS §1.6._

![Mechanical drawing of the SE01-LB main device](https://wiki.dragino.com/assets/images/image-20250329143139-1-88f2c9f5e89ce7957e5e0fd7af8ade76.jpeg)

_The SE01-LB main device drawing from §1.10.1. The cable gland at the bottom of the enclosure is the probe entry; §2.8 lists the glands, the probe cable entry and the pressure balance valve as the points to check at installation. Source: Dragino Documentation Center, SE01-LB/LS §1.10.1._

![TTN v3 parse of an SE01-LB/LS FPort 2 frame in MOD=0 interrupt mode](https://wiki.dragino.com/assets/images/1758789676440-863-ab4047ddef19e9ee08b57059070b52b5.png)

_The example parse in TTN v3 for MOD=0 and interrupt mode. The frame is 11 bytes: battery, DS18B20 temperature, soil moisture, soil temperature, EC and the flag byte. Source: Dragino Documentation Center, SE01-LB/LS §2.3.1.1._

![TTN v3 parse of an SE01-LB/LS FPort 2 frame in MOD=0 counting mode](https://wiki.dragino.com/assets/images/1758790653335-846-19efc6f403d7248d7f96139c6d3b6b0a.png)

_The same MOD=0 layout in counting mode. The frame grows to 15 bytes because a 4-byte count value is appended after the flag byte; the count is not reset by a mode switch or a restart. Source: Dragino Documentation Center, SE01-LB/LS §2.3.1.2._

![SE01-LB/LS soil installation diagram](https://wiki.dragino.com/assets/images/image-20250329144027-10-af53c7eed4f2581c47481ba2cbbe21aa.jpeg)

_The installation sequence in §2.8: choose the position, avoid rocks, split the surface soil to the measured depth, keep the original density, then insert the probe vertically without shaking or horizontally into a hole wider than 20 cm. Source: Dragino Documentation Center, SE01-LB/LS §2.8._

### Package contents, packing and the ACT button

The official packing list is a single line: one **SE01-LB or SE01-LS LoRaWAN Soil Moisture & EC Sensor**. Unlike some other Dragino pages, this one prints the numbers: **SE01-LB 195 × 125 × 55 mm and 475 g per piece; SE01-LS 255 × 115 × 65 mm and 540 g per piece**. The LS box is larger and heavier because of the solar panel and bracket. Check that the box label matches the band you ordered; on an LS unit check that the panel and its cable are present.

| ACT action         | What the manual says happens     | What to expect                                                                                                                                    |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–3 s press        | Send an uplink if already joined | Blue LED blinks once; BLE becomes active for configuration                                                                                        |
| Hold more than 3 s | Activate the device              | Green LED fast-blinks five times, the node enters OTA mode for 3 seconds and then joins; green LED is solid for 5 seconds after a successful join |
| Five presses       | Deactivate the device            | Red LED solid for 5 seconds; the node returns to deep sleep                                                                                       |

Shipping state is deep sleep, which the manual describes as "sensor doesn't have any LoRaWAN activate" — the node does not join until it is activated. BLE is only active after a button press, an activation or a power-on, and it shuts down after 60 seconds without a connection. On an LS unit a dead-looking button usually means the Li-ion cell is in protection: expose the panel to direct sunlight and wait before diagnosing a fault.

### Uplink payload: FPort 2 and worked decoding

Since firmware **V1.3.1** there are two functional modes (**interrupt** and **counting**) inside each of the two working modes (`AT+MOD=0` and `AT+MOD=1`). Mode switching and a node restart **do not reset the count value**; use `AT+SETCNT=0` to clear it.

**MOD=0 (default), interrupt mode — 11 bytes on FPort 2:**

| Offset | Length  | Field                  | Decode                                                                                                                                  |
| ------ | ------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2 bytes | BAT                    | Unsigned 16-bit millivolts; the manual's examples are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV                                         |
| 2–3    | 2 bytes | DS18B20 temperature    | Signed 16-bit, divide by 10; `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C; `0x0CCC` = 327.60 °C means **no probe connected**                 |
| 4–5    | 2 bytes | Soil moisture          | 0–10000 divided by 100 → % V/V; `0x05DC` = 1500 → 15 %                                                                                  |
| 6–7    | 2 bytes | Soil temperature       | Signed 16-bit, divide by 100; `0x0105` = 2.61 °C, `0x09EC` = 25.40 °C, `0xFF7E` = −1.29 °C                                              |
| 8–9    | 2 bytes | Soil conductivity (EC) | 0–20000 µS/cm; `0x00C8` = 200 µS/cm; the manual notes the value can exceed 20000 and that irrigation water is usually below 800 µS/cm   |
| 10     | 1 byte  | MOD and flags          | bit 7 = MOD; the reference decoder reads `s_flag = (byte >> 4) & 1` and the low nibble as `i_flag`; `count_mod` is set in the same byte |

**Counting mode** appends a **4-byte count value** after the flag byte, so the MOD=0 frame becomes **15 bytes** (`0x00000168` = 360 counts). **MOD=1** reports raw values instead of engineering units: `BAT(2) | Temperature(2, reserve, ignore) | Soil conductivity raw(2) | Soil moisture raw(2) | Dielectric constant raw(2) | flags(1)`, in **11 bytes** (15 in counting mode). For MOD=1 the manual says the raw transport is for users who want the original AD values of moisture and conductivity, with temperature-drift compensation applied, and that the decoder reports them as dielectric constant, raw water and raw conductivity.

**Worked decode.** Assembling the manual's own field examples into one 11-byte MOD=0 frame gives `0B 45 01 05 05 DC 09 EC 00 C8 00`. Battery `0x0B45` = 2885 mV → 2.885 V. DS18B20 `0x0105` = 261 → 26.1 °C. Soil moisture `0x05DC` = 1500 → 15.00 % V/V. Soil temperature `0x09EC` = 2540 → 25.40 °C. EC `0x00C8` = 200 → 200 µS/cm. Flag byte `0x00`: MOD = 0, interrupt mode, `s_flag` clear (the reference decoder reads soil sensor identification from bit 4, so a healthy probe should show `0x10` there — check this bit if the frame is valid but no soil reading appears). The soil temperature sign rule is `(value − 0xFFFF) / 100` per the manual, which gives −1.29 °C for `0xFF7E` rather than the exact −1.30 °C. The DS18B20 field is a separate signed word divided by 10: `0xFF3F` → −19.3 °C.

**Status (FPort 5).** A downlink of `0x26 01` makes the node answer on **FPort 5** with a six-byte status frame: sensor model **`0x26`**, a two-byte firmware version (for example `0x0100` = v1.0.0), a band byte (`0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869), a sub-band byte (`0x00`–`0x08` for US915/AU915, `0x0B`–`0x0C` for CN470, `0xFF` or `0x00` otherwise) and the battery voltage. The model byte is specific to the SE01 family, so FPort 5 is the quickest way to confirm what a node is after an unlabelled install.

**Datalog (FPort 3).** With **MOD=0** each 11-byte record is `Humidity(2) | Temperature(2) | Soil conductivity(2) | flags(1) | Unix timestamp(4)`; with **MOD=1** it is `dielectric constant(2) | raw soil moisture(2) | raw soil conductivity(2) | flags(1) | timestamp(4)`. Note the order change: on FPort 2 the soil temperature word (offset 6–7) comes **after** moisture, while on FPort 3 the record starts with moisture then temperature. The flag byte carries the MOD, the PA8 level and the poll-message flag (bit 7 set on a poll reply). Records per reply follow the data rate: DR0 → 1 entry (11 bytes), DR1 → 4 entries, DR2 → 11 entries, DR3 → 22 entries; a poll with nothing in the window returns **11 zero bytes**. The manual's poll example is `31 646D84E1 646D856C 05` (start 23 May 2024 03:30:41, stop 03:33:00, 5 s interval).

### Configuration, datalog and poll features

| Feature              | AT command                               | Downlink form                             | Practical note                                                                           |
| -------------------- | ---------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| Transmit interval    | `AT+TDC=...` (ms)                        | `0x01` + 3 bytes seconds                  | `0100003C` = 60 s, `0100001E` = 30 s; default 20 minutes in §2.4                         |
| Working mode         | `AT+MOD=0` / `1`                         | `0x0A 00` / `0x0A 01`                     | 0 = engineering units, 1 = raw values                                                    |
| Trigger mode         | `AT+COUNTMOD=0` / `1`                    | `0x10 00` / `0x10 01`                     | 0 = interrupt, 1 = counting; since firmware V1.3.1                                       |
| Count value          | `AT+SETCNT=1000`                         | `0x09` + 4 bytes (`09000003E8`)           | Sets where counting starts; `AT+SETCNT=0` clears it; not reset by mode change or restart |
| Interrupt mode (PA8) | `AT+INTMOD=0..3`                         | `0x06` + 3 bytes                          | 0 off, 1 both edges, 2 falling, 3 rising; `06000003` = rising edge                       |
| 5 V output duration  | `AT+5VT=...` (ms)                        | `0x07` + 2 bytes                          | Default 0; `0701F4` = `AT+5VT=500`; powers an external sensor before sampling            |
| Confirmed uplinks    | `AT+CFM=0` / `1`                         | `0x05 00 00 00` / `0x05 00 00 01`         | `05000001` = `AT+CFM=1`                                                                  |
| Sync and datalog     | `AT+SYNCMOD`, `AT+PNACKMD`, `AT+SYNCTDC` | general commands                          | `SYNCMOD=1` default sends DeviceTimeReq; `PNACKMD=1` enables the datalog                 |
| Set device time      | `AT+TIMESTAMP=1611889405`                | `0x30` + 4 bytes (`3060137AFD00`)         | 29 January 2021 03:03:25 UTC                                                             |
| Poll datalog         | —                                        | `0x31` + start(4) + stop(4) + interval(1) | Interval range 5–255 s                                                                   |

**Datalog rules.** The SE01 waits for an ACK on every uplink; when there is no network it marks the record as non-ACK and stores the data, and once a later uplink is acknowledged it resends all non-ACK messages at 10-second intervals. Unlike some siblings it does **not** re-transmit a packet that was not acknowledged — it only marks it. Both `SYNCMOD=1` (default) and `PNACKMD=1` must be enabled. After joining, the node sends the LoRaWAN `DeviceTimeReq` MAC command and expects `DeviceTimeAns`; the server must be LoRaWAN 1.0.3 or later (TTN v3, ChirpStack and LORIOT support it, older TTN v2 does not and will drop the uplink that carries the request). If no time is received the node falls back to its internal clock and retries according to `AT+SYNCTDC` (default 10 days). Note that §2.6.1(a) refers to "S31x-LB/LS" in the middle of the SE01 datalog description — a copy-over from the S31 page; the sentence that follows correctly describes the SE01.

### Downloads and technical documents

| Resource                                    | Link                                                                                                                                                                                                                       | Purpose                                                                        |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Official SE01-LB/LS documentation           | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se01-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se01-lb/)                                                       | The source manual for every specification and command on this page             |
| Dragino payload decoder (SE01-LB folder)    | [https://github.com/dragino/dragino-end-node-decoder/tree/main/SE01-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/SE01-LB)                                                                             | TTN and ChirpStack decoder scripts for FPort 2, 3 and 5 frames                 |
| Dragino end-node decoder index              | [https://github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                                                                                 | Compare with the LHT65N, S31 and SE0X folders before choosing one              |
| Firmware, changelog and test reports        | [https://www.dropbox.com/sh/sl7fhggzqy0tcbx/AAAIESNEZiKyiHQQz8XIf4e\_a?dl=0](https://www.dropbox.com/sh/sl7fhggzqy0tcbx/AAAIESNEZiKyiHQQz8XIf4e_a?dl=0)                                                                    | Dragino's firmware folder for the SE01-LB/LS                                   |
| Calibration for other soil types            | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/LSE01/Calibrate\_to\_other\_Soil\_20230522.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/LSE01/Calibrate_to_other_Soil_20230522.pdf)         | The formula referenced by FAQ 6.2 for soils other than saline-alkali and loamy |
| Battery-life guide                          | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/Battery_Analyze/DRAGINO_Battery_Life_Guide.pdf) | Dragino's own load model and battery assumptions                               |
| Battery info and power-consumption analysis | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                                                   | Linked from §4 of the manual; look under the LoRaWAN end-node downloads        |
| Dragino Documentation Center                | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                                                     | Product index and related end-node manuals                                     |

The Documentation Center exposes a **Download PDF** print action on the article but no permanent static PDF URL, so the official article is the citation target here. Dropbox folders should be downloaded as a package and the retrieval date recorded with the asset.

### Frequently asked questions

**SE01 or SE0X — which one do I need?** The SE01 is one probe with one moisture, temperature and EC reading. The SE0X is a transmitter with four probes and its own manual, payload and decoder. They are both described by retailers as "soil moisture and EC" sensors, so check the order code; the SE0X rows are about half the price of the SE01 rows.

**What is the difference between MOD=0 and MOD=1?** `MOD=0` sends the processed values in engineering units (% V/V, °C, µS/cm). `MOD=1` sends raw values — dielectric constant, raw soil moisture and raw conductivity — for users who do their own calibration. Both the units and the byte layout change, so the decoder must read MOD from bit 7 of the last byte.

**Why does my DS18B20 field read 327.60 °C?** Because no external DS18B20 is connected. The manual documents `0x0CCC / 10 = 327.60 °C` as the "not connected" value for this field, so a decoder should mask or annotate it instead of plotting it. If a probe is wired and you still see it, check the three wires at the terminal block against the §1.9 wiring figure.

**The soil temperature formula in the manual looks odd.** It is: the register is a signed 16-bit integer in hundredths of a degree, but the manual's worked example subtracts `0xFFFF` rather than 65536, which makes its `0xFF7E` example read −1.29 °C instead of −1.30 °C. Positive values are simple: `0x09EC` = 2540 → 25.40 °C. Note the scale factor is ×100 for soil temperature but ×10 for the DS18B20.

**Can the SE01 be used on other soil types?** The manual says it is factory-calibrated for mineral soil, while the FAQ says saline-alkali and loamy soil; both agree that other soils can be used with a correction applied in the platform, and a calibration PDF is linked from the FAQ. Whatever the wording, a site-specific gravimetric comparison is the only way to confirm accuracy in a new soil.

**How do I enable counting mode?** Since firmware V1.3.1: send `AT+COUNTMOD=1` (downlink `0x10 01`) and optionally set the starting value with `AT+SETCNT=...` (downlink `0x09` plus four bytes). The uplink grows from 11 to 15 bytes and the last four are the count, which survives a reboot and a mode switch — clear it with `AT+SETCNT=0`. Note that the reference TTN decoder only reads an 11-byte FPort 2 frame and will not show the count.

**How do I read the stored datalog?** Enable `PNACKMD=1` and keep `SYNCMOD=1`, let the records accumulate while out of coverage, then send the `0x31` poll with start time, stop time and a 5–255 s interval. Replies arrive on FPort 3 and carry 1, 4, 11 or 22 records depending on the data rate. A poll that finds nothing returns eleven zero bytes, and an empty payload with sensible timestamps usually means the start/stop window, not the node, is wrong.

**What does the IP rating actually cover?** The feature list says IP66 and §2.8 says IP67. The §2.8 text qualifies it: IP67 covers temporary immersion, normal rain and atomised spray at normal working distance, but not close-range direct spraying or machine washdown, and the IPX7 test uses water within 5 K of the device temperature. Check the cable glands, the probe cable entry and the pressure balance valve at installation.

### Step-by-step: register and commission on a LoRaWAN network server

SE01-LB/LS is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a SE01-LB/LS the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `se01-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/SE01-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

The manual documents FPort **2** for normal sensor data, FPort **5** for device status, and FPort **3** for datalog records where the model supports datalog. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, device-status and datalog frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes (factory default). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

#### Worked example 1 — a first-order battery-current estimate

Assume an 8500 mAh Li-SOCl₂ pack (the manual also describes it in §4 as an ER26500 cell plus SPC1520 battery pack), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states up to 5 years of use, subject to the battery-life guide and the actual traffic profile; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The SE01 is buried at the probe and the enclosure sits at the surface, so the radio is usually mounted low to the ground, under a crop canopy or inside a metal irrigation cabinet. All three add loss: a buried probe with the box flat on wet soil loses far more signal than the same box on a post at 1.5 m. Plan the mounting height before you drill, and check the received signal strength at the intended depth and orientation rather than at the bench.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                             |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                        |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                          |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode                |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, temperature, humidity/soil/CO₂ and status fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty               |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                          |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored               |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature           |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                      |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry             |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                         |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe installed in soil, food or a duct, record the insertion depth and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the SE01-LB/LS; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Orchard and vineyard irrigation scheduling

The SE01 gives moisture, temperature and EC in one frame, which is exactly the combination needed to decide whether to irrigate. Install the probe in the active root zone, not at the surface: the manual recommends a hole wider than 20 cm, a horizontal insert and backfill for long-term measurement. Record the irrigation trigger as a moisture threshold on the dashboard rather than a fixed schedule, and watch EC over the season, because accumulating salts show up as a rising conductivity trend before the plants show stress.

#### Saline-alkali field reclamation

The manual names saline-alkali soil as one of the two target soils, and EC is the number that tracks reclamation progress. Deploy several nodes across the field so that leaching is visible spatially rather than from a single point, and keep the probe depth the same at every point. The EC range reaches 20000 µS/cm, well above the conductivity of typical irrigation water, so the sensor can follow a saline soil through a leaching campaign; log the EC trend alongside the moisture so a wetting front is not mistaken for a salt change.

#### Greenhouse and soilless substrate monitoring

In a greenhouse the substrate is a small, fast-changing volume: nutrient solution, drips and roots all move moisture and EC within minutes. Use a shorter uplink interval than the 20-minute default only if the loRaWAN airtime and battery budget allow, and be aware that EC in a nutrient solution behaves differently from EC in mineral soil. The counting mode is useful here for a pulse-counter or a tipping-bucket rain gauge wired to the same node, because the count is appended to the normal frame.

#### Deep profile point with an external DS18B20

The optional DS18B20 input lets one node report the soil temperature at the probe head and a second temperature where the probe cable does not reach, for example in a compost heap or a water tank next to the field. Wire it per the §1.9 figure, confirm the field is no longer 327.60 °C, and remember that the DS18B20 is divided by 10 while the soil temperature channel is divided by 100.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for SE01-LB/LS. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                               | Likely cause                                                                                | Fix                                                                                                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| DS18B20 field reads 327.60 °C                                         | No external DS18B20 is connected, or the wiring is open                                     | The manual documents `0x0CCC / 10 = 327.60 °C` as the not-connected value; check the §1.9 wiring and mask the sentinel in the decoder |
| Soil moisture and EC read zero or do not move                         | Probe in an air gap or a stone pocket, or the probe was never identified                    | Check `s_flag` (bit 4 of the flag byte); re-insert the probe per §2.8 and backfill to the original density                            |
| Soil temperature decodes to an odd value near 655 °C                  | The signed 16-bit word was treated as unsigned, or divided by 10 instead of 100             | Apply `value / 100`, or `(value − 0xFFFF) / 100` when bit 15 is set; `0x09EC` = 25.40 °C                                              |
| Decoder output shifts by four bytes after a firmware update           | The node was switched to counting mode and now sends 15 bytes                               | Read `count_mod` from the flag byte and take the last four bytes as the count, or set `AT+COUNTMOD=0`                                 |
| `AT+TDC=?` answers 30000 although the interval seems to be 20 minutes | The 30000 in the command table is an example response, not the factory default              | §2.4 states the default is 20 minutes; read your own unit with `AT+TDC=?`                                                             |
| Datalog poll returns eleven zero bytes                                | No stored record falls inside the start and stop window, or the interval byte excluded them | Widen the window, use a 5–255 s interval, and confirm `PNACKMD=1` and `SYNCMOD=1`                                                     |
| Datalog timestamps are 1970 or never advance                          | DeviceTimeReq was never answered, or the node was set with `AT+TIMESTAMP` and then drifted  | Use a LoRaWAN 1.0.3+ server (TTN v3, ChirpStack, LORIOT), keep `SYNCMOD=1`, and re-check the first poll                               |
| Will not join TTN on US915 or AU915                                   | Channel mapping: the node uses the eight-channel plan                                       | Follow FAQ 6.3 and the Eight Channel Mode section; match the gateway sub-band                                                         |
| The LS button appears dead and no LED lights                          | The Li-ion cell has entered protection                                                      | Expose the solar panel to direct sunlight to reactivate the battery, then retry the activation gesture                                |

\| No uplink and no gateway traffic | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light | | Join Requests visible but no Join Accept | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan | | Joined, but no sensor payload | Wrong FPort filter, decoder not attached, or device still in a configuration mode | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5 | | Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating | | Battery reading falls quickly | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry | | Downlink never arrives | Server queued it outside a Class A window, wrong port or malformed payload | Wait for the next uplink; confirm the port and command length; send one read-only command first | | Reading is plausible but drifts | Probe contamination, wrong calibration medium, cable damage or sensor ageing | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails | | Configuration lost after reboot | Command not saved, wrong downlink format, or firmware update reset defaults | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update | | Water ingress or condensation | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location | | Device will not respond to ACT | Battery protection (LS), depleted battery, or button gesture not held long enough | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture |

### References and validation

This page was written from the Dragino Documentation Center article **SE01-LB/LS LoRaWAN Soil Moisture & EC Sensor** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No SE01-LB/LS was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

The SE01 page carries several inconsistencies that should be quoted with care. The feature list calls the enclosure IP66 while §2.8 states that the device is "tested and verified to meet the IP67 water proof level"; the §2.8 text is the more detailed claim and adds the spray and washdown caveats. The introduction says the device has "been calibrated in factory for Mineral soil type" while FAQ 6.2 says it is calibrated for saline-alkali soil and loamy soil — the same page, two different statements, and the calibration PDF is the reference. §2.3.9 says "firmware version at least v2.1 supports changing mode" for the MOD downlink while §2.3 introduces the counting mode as a V1.3.1 feature. §2.6.1(a) refers to "S31x-LB/LS" inside the SE01 datalog description, a copy-over from the S31 page. The `AT+TDC=?` example returns 30000 ms although §2.4 states the default interval is 20 minutes, the `AT+5VT=500` response text says 1000 milliseconds while the downlink example `0701F4` encodes 500, and the AT+INTMOD response text reads "Set Transmit Interval" instead of the interrupt mode. The status band byte list includes KZ865, RU864 and MA869, which are absent from the regional band list and the order codes. Finally the soil temperature example subtracts 0xFFFF instead of 65536, which is why the manual reads −1.29 °C where the exact value is −1.30 °C.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino SPH01 soil pH sensor](dragino-sph01-soil-ph-sensor.md) · [Dragino LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino DLOS8N gateway](dragino-dlos8n-outdoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
