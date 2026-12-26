---
description: >-
  Dragino WSC2-Compact-LS accessory guide for DR-THP-6P, DR-IL-6P, DR-RG-6P,
  DR-CAP-SE, DR-6P-YCX leads, DR-ANT-OD-Fold antenna and WS-K2: specifications,
  wiring paths, payload decoding, decoder traps,
keywords:
  - Dragino DR-THP-6P
  - Dragino DR-IL-6P
  - Dragino DR-RG-6P
  - Dragino DR-CAP-SE
  - WSC2-Compact-LS accessories
  - WSC2-Compact-LS wiring
  - DR-6P-YCX extension cable
  - DR-ANT-OD-Fold antenna
  - Dragino WS-K2 bracket
  - WSC2 Compact payload decoder
  - Dragino rain gauge wiring
  - RS485 soil moisture sensor
  - WSC2 Compact i_flag
  - Dragino weather station kit
---

# Dragino WSC2-Compact-LS 6-Pin Weather Accessories: DR-THP-6P to DR-CAP-SE and Antenna

{% hint style="info" %}
**The sensing, cable, bracket and antenna parts used around the WSC2-Compact-LS weather transmitter.** Three electrical paths share the 6-pin ecosystem: I²C for temperature, humidity, pressure and light; a pulse input for the rain gauge; and optional RS485 for WSS sensors. DR-CAP-SE is a separate, non-Modbus probe with no stated compatible host, and DR-SE-6P belongs to the SE02-LB/SE0X-LB logger instead.
{% endhint %}

### What Dragino WSC2-Compact-LS 6-pin weather accessories is — and what it is not

The subjects here are the parts that feed, extend or connect to a **Dragino WSC2-Compact-LS**: the `DR-THP-6P` air probe, `DR-IL-6P` illuminance probe, `DR-RG-6P` tipping-bucket rain gauge, `DR-6P-YCX-5M/10M` extension leads, `DR-ANT-OD-Fold-868-915` antenna and optional `WS-K2` bracket. They have no battery, OTAA keys, radio, uplink interval or decoder; all network behaviour belongs to the host.

Two names need a different label. **DR-CAP-SE** is an RS485 soil probe with a private hexadecimal protocol and **no stated compatible host**; it is not Modbus RTU. **DR-SE-6P** is the moisture/EC probe for the **SE02-LB / SE0X-LB** logger, not this weather station. Neither is an I²C "6-pin" WSC2-Compact-LS accessory.

The host article calls this the third-generation weather-station kit, but §1.1 says the kit includes the transmitter and three sensors while §7 says the series contains only the transmitter and the sensors are separate orders. The workbook prices them separately. Treat them as distinct order lines unless a quotation bundles them.

The harness is not one six-wire bus. `DR-THP-6P` and `DR-IL-6P` use I²C; `DR-RG-6P` uses a pulse on `GPIO_EXTI`; WSS wind, soil, TSR and PAR sensors use RS485 through the additional `DR-F6C-4` cable. YCX leads extend the I²C/pulse harness only. This page covers the accessory products; the shared sections below cover host wiring, AT commands, power, acceptance and troubleshooting.

### Variant, probe and order-code matrix

| Part                       | What it is                                 | WSC2-Compact-LS path                  | Output / scale                    | Not                               |
| -------------------------- | ------------------------------------------ | ------------------------------------- | --------------------------------- | --------------------------------- |
| **DR-THP-6P**              | Temperature, humidity and pressure probe   | I²C: `SDA`, `SCL`, `VBAT_OUT`, `GND`  | 0.1 °C, 0.01 %RH, 0.01 hPa        | Not a soil probe or DS18B20       |
| **DR-IL-6P**               | BH1750 illuminance sensor                  | Same I²C harness                      | 1 lx steps to 65 535 lx           | Not PAR, UV or total radiation    |
| **DR-RG-6P**               | 200 mm tipping-bucket rain gauge           | Yellow to `GPIO_EXTI`, black to `GND` | 0.2 mm per tip                    | Not an RS485 rain sensor          |
| **DR-CAP-SE**              | RS485 soil-moisture and temperature probe  | No documented host connection         | 0–100 %, dry/normal/wet, raw ADCs | Not Modbus, not a WSC2 input      |
| **DR-6P-YCX-5M/10M**       | I²C/pulse extension lead                   | Extends the 6-pin harness             | No conversion                     | Not an RS485 adapter or sensor    |
| **DR-ANT-OD-Fold-868-915** | Foldable 868–915 MHz whip on magnetic base | RP-SMA plug if the radio matches      | 0.9 dBi maximum; 64 % efficient   | Not an amplifier or band filter   |
| **WS-K2**                  | Pole-mount bracket kit                     | Mechanical rain-gauge support         | None                              | Not included with ground mounting |
| **DR-SE-6P**               | SE0X soil moisture/EC probe                | SE0X-family logger only               | Soil moisture / EC                | Not a WSC2-Compact-LS accessory   |

The workbook title says `DR-RG-6P` is for "WSC2-L and WSC2-Compact", but the WSC2-L manual does not describe this pulse gauge as its sensor. Keep the documented compact-LS use until Dragino confirms the cross-reference.

### Official specifications

| Product                     | Official specification                                                                                                  | Interpretation                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **DR-THP-6P — temperature** | −40 to +80 °C; ±0.2 °C at 0–90 °C; 0.1 °C; <0.03 °C/year                                                                | Accuracy is stated for a narrower interval; no certificate is supplied       |
| **DR-THP-6P — humidity**    | 0–99.9 %RH; ±2 %RH; 0.01 %RH; <0.25 %RH/year                                                                            | No condensation or saturation rating is published                            |
| **DR-THP-6P — pressure**    | 300–1100 hPa; ±0.1 kPa at 25 °C, 101 kPa                                                                                | The decoded "Pa" label means hPa                                             |
| **DR-IL-6P**                | BH1750; 1 lx; 0–65 535 lx; −40 to 85 °C; 50 cm lead                                                                     | Visible-light lux; spectrum, cosine correction and IP rating are unpublished |
| **DR-RG-6P**                | 200 mm mouth; 40°–45° blade; 0–100 mm/day; 0.2 mm/tip; 0.01–4 mm/min; pulse; 2 m two-wire lead; ABS; under-funnel vents | Five tips = 1.0 mm; accuracy and calibration data are absent                 |
| **DR-CAP-SE**               | 0–100 % moisture; ambient −40 to +80 °C; material −10 to +80 °C; 5–12 V DC; 66 × 22 × 1.6 mm; 9600 baud; address 0x01   | Private RS485 frame with byte-XOR checksum; not Modbus                       |
| **DR-ANT-OD-Fold-868-915**  | 868–915 MHz; omnidirectional; 0.9 dBi maximum; 64 % efficiency; RP-SMA plug                                             | "Glue Stick" describes the whip form; VSWR and coax length are absent        |
| **Host context**            | LoRaWAN 1.0.3 Class A; IP66; 3000 mAh Li-ion; BLE 5.1; 20-minute default uplink                                         | Optional RS485 starts at v1.0.6; WSS-25 at v1.0.8                            |

The rain gauge closes a pulse for each 0.2 mm tip; the host counts edges rather than receiving a calibrated rainfall value. `DR-CAP-SE` temperature is printed in tenths of a degree and its "CRC8" is a single-byte XOR, not Modbus polynomial CRC.

### Specifications the manual does not publish

The articles do not publish an accuracy-versus-temperature curve, calibration certificate, response time, self-heating figure, chemical compatibility, ingress rating for DR-THP-6P or DR-IL-6P, connector sealing class or maximum cable extension. Host §1.10 and all §8 dimensions/weights are blank, and pins 5, 6 and 10 are unlabelled. DR-RG-6P lacks accuracy, operating temperature, heater, collector-level tolerance and calibration procedure; its article has no power or order section.

DR-CAP-SE lacks measurement accuracy, resolution, response time, IP rating, connector drawing, current draw, negative-temperature encoding, Modbus identity and compatible host. No manual was located for the YCX leads or antenna installation. The DS18B20 description names +3.3 V, 1-Wire and GND pins absent from the pin map. Obtain these values in writing before design or procurement.

### Retailer claims versus the official manual

The 18 December 2026 workbook covers only part of this family. Prices are snapshots, blanks mean no offer was captured, and VAT treatment differs.

| Product            | IoT-Shop                     | Antratek                    | EXP-Tech                                          | Qualification                      |
| ------------------ | ---------------------------- | --------------------------- | ------------------------------------------------- | ---------------------------------- |
| **DR-THP-6P**      | €23.68 incl.; `DG-DR-THP-6P` | No row                      | €23.70 excl.; `DR-THP-6P`                         | Normalised SKU                     |
| **DR-IL-6P**       | €18.92 incl.; `DG-DR-IL-6P`  | No row                      | €18.50 excl.; `DR-IL-6P`                          | Normalised SKU                     |
| **DR-RG-6P**       | €118.88 incl.; `DG-DR-RG-6P` | No row                      | €94 excl.; `DR-RG-6P`                             | Title spans both WSC2 families     |
| **DR-ANT-OD-Fold** | No row                       | No row                      | €2.50 excl.; SKU truncated `DR-ANT-OD-FOLD-868-9` | Confirm exact order code           |
| **DR-6P-YCX-10M**  | No row                       | No row                      | €32 excl.; `DR-6P-YCX-10M`                        | Single listing; no 5 m row         |
| **DR-SE-6P**       | €61.76 incl.; `DG-DR-SE-6P`  | €71.34 incl. / €59.95 excl. | €51 excl.; `DR-SE-6P`                             | SE0X part, not this host           |
| **DR-CAP-SE**      | No row                       | No row                      | No row                                            | No captured price or order section |

There is no WS-K2 row, no 5 m YCX row and no bundle row. Confirm the antenna's gain, band and connector rather than relying on the low EXP-Tech price, and do not substitute DR-SE-6P or DR-CAP-SE for a documented WSC2 input.

### The official illustrations: what each figure shows

![Dragino DR-ANT-OD-Fold-868-915 foldable antenna with magnetic base, coax and RP-SMA plug](https://wiki.dragino.com/assets/images/DR-ANT-OD-Fold-85719748122e43d7cbe8d7ffbe66cf09.png)

_Official product photograph: folding whip, dome magnetic base, coiled coax and right-angle **RP-SMA plug**. The WSC2-Compact-LS article does not state its mating connector, so verify before ordering. Source: Dragino Antenna article §1._

![Black Dragino DR-RG-6P tipping-bucket rain gauge with metal ground feet](https://wiki.dragino.com/assets/images/DR-RG-6P-adab8a63181819c4367da99a48ed6618.png)

_The **DR-RG-6P** has a black funnel body and metal ground-mounting feet. Ground screws are included; pole mounting needs the separately sold WS-K2 bracket. Source: Dragino DR-RG-6P article §1._

![DR-RG-6P wiring callout: yellow to interrupt, black to ground, four conductors unused](https://wiki.dragino.com/assets/images/cd8fea5a4026e8b7ea6fa2a896f66bde-d97b179fb92ca3e1b8eacb6ea456020c.jpg)

_The wiring call-out is authoritative: **yellow → Interrupt Pin**, **black → GND**, and orange, red, white and green are **NULL**. Only two conductors are used despite the multi-contact plug. Source: Dragino DR-RG-6P article §1.3._

![DR-RG-6P dimension drawing with 208 mm top, 217 mm base and 220 mm height](https://wiki.dragino.com/assets/images/image-20250505184528-20-232e1f229790ed7d9ff2e62b89c9dfe9-232e1f229790ed7d9ff2e62b89c9dfe9.png)

_Approximate external dimensions are **208 mm** across the top, **217 mm** across the base and **220 mm** high. Weight, pole diameter and packing dimensions are absent. Source: Dragino DR-RG-6P article §1.4._

![Dragino WS-K2 pole bracket kit with pipe clamp, U-bolts and mounting plate](https://wiki.dragino.com/assets/images/image-20220624152218-1-3159f5658d2554b0515006bbf0d7a770-3159f5658d2554b0515006bbf0d7a770.png)

_The **WS-K2** kit shows the pole clamp, U-bolts and bracket plate. Its steel grade, pole-diameter range and corrosion class are not stated. Source: Dragino DR-RG-6P article §1.5._

![WSC2-Compact-LS transmitter with DR-RG-6P, DR-THP-6P and round DR-IL-6P sensor](https://wiki.dragino.com/assets/images/WSC2-Compact-LS%20\(2\)-34beec987615e0d3e9b20a4828101a96.png)

_The family illustration separates the **transmitter** from the rain, air and illuminance sensors, supporting §7 as the ordering authority over §1.1’s shorter "kit includes" sentence. Source: Dragino WSC2-Compact-LS §1._

![WSC2-Compact-LS pin map and colour tables, with an RS485-BL and LA66 board photograph](https://wiki.dragino.com/assets/images/1775786365023-427-7c851123d5a1c170941053c7210c8569.jpg)

_The tables define I²C as red `VBAT_OUT`, black `GND`, white `SCL`, green `SDA`, yellow `GPIO_EXTI`, and RS485 as red `+5V`, black `GND`, white `A`, green `B`. The photograph still names **RS485-BL v2** and **LA66**: treat it as a board-layout carry-over. Pins 5, 6 and 10 are unlabelled. Source: Dragino WSC2-Compact-LS §3.4.7.4._

![WSC2-Compact-LS power-consumption table for sleep, sampling, watchdog, rain and uplink](https://wiki.dragino.com/assets/images/image-20250507183427-3-094353c452797a47c6249e57ddab2e23.png)

_Official current table: sleep **52.016 µA**; sampling **6.327 44 mA / 377.967 ms**; watchdog **3.357 56 mA / 1 ms every 18 s**; rain **190.853 µA** without pulse duration; plus EU868 and US915 transmit rows. The shared section works these values through the battery budget. Source: Dragino WSC2-Compact-LS §4._

![DR-CAP-SE probe with green blade, black body, M12 cable and Address 19 tag](https://wiki.dragino.com/assets/images/DR-CAP-SE-1-a3b52997afb7b54550159a38f31f83bd.jpg)

_The **DR-CAP-SE** has a green blade, black body, M12 lead and tag reading **"Address: 19"**. The documented default is **0x01**, so read configuration before assuming what the tag means. Source: Dragino DR-CAP-SE article §1._

![DR-CAP-SE mechanical drawing and M12 pinout with detailed dimensions](https://wiki.dragino.com/assets/images/ee2c2efe8ad74de8f51c499027e2cf57-fbb04ccf824d3b5a8ae81df873b3c169.png)

_Drawing dimensions include **77 ± 2**, **68 ± 3**, **58 ± 1**, **26 ± 1**, **20** and **10 mm**, a **700 ± 20 mm** cable, **32 ± 1 mm** connector and **Ø14 ± 0.5 mm** lead detail. The M12×1 pinout is GND / A / B / VDD. Source: Dragino DR-CAP-SE article §3._

![WSC2-Compact-LS with whip antenna, cable and two mult-rod soil probes](https://wiki.dragino.com/assets/images/image-20250419101412-3-8f19b6da3fe534837568e0c6e430a24f.jpeg)

_This family image sits in host §1.3 and shows two handheld multi-rod probes. It is contextual artwork, not a wiring diagram; RS485 soil addresses **01 and 02** are defined later in §2.3.3 and §3.4.7. Source: Dragino WSC2-Compact-LS §1.3._

![Four-panel application collage: Green House, Orchard Nursery, Farmland and Soil Research](https://wiki.dragino.com/assets/images/image-20250419101019-1-6c5d3bebb289360b3bf7e3ae4d824d12.jpeg)

_The collage shows four target environments, not extra products. No spray-zone, mounting-height or drip-protection limit is published for the sensors. Source: Dragino WSC2-Compact-LS §1.4._

### What ships with the weather station, the sensors, the bracket and the antenna

§1.1 says the weather-station kit includes the transmitter and the 3-in-1, illuminance and rain sensors; §7 says the series contains only the transmitter and the sensors are purchased separately. §8 lists only **"WSC2-Compact-LS LoRaWAN Weather Station Kit"** and leaves every size and weight blank. Confirm the bundle in the quotation.

The `DR-RG-6P` package includes ground screws and a two-metre lead; pole mounting needs the optional **WS-K2**. No packing list is printed for DR-THP-6P, DR-IL-6P, DR-CAP-SE, YCX leads or the antenna. `DR-SE-6P` belongs to the SE0X family.

### Which accessory owns each payload field — and the decoder traps

The WSC2-Compact-LS places accessory readings in its **FPort 2** frame and its own status in **FPort 5**. The §2.3.2 base layout is **18 bytes**: Battery (2), `Payload_ver` (1), Rain (4), `temp_DS18B20` (2), Temperature (2), Humidity (2), Pressure (2), illumination (2) and `i_flag` (1). A previous WSC2 guide on this wiki called this fixed 19 bytes; the official table sums to 18.

| Bytes | Field          | Accessory / rule                                                          |
| ----- | -------------- | ------------------------------------------------------------------------- |
| 0–1   | Battery        | Host cell, `raw ÷ 1000` V                                                 |
| 2     | `Payload_ver`  | Decoder-layout selector                                                   |
| 3–6   | Rain           | `DR-RG-6P` tip count × **0.2 mm**                                         |
| 7–8   | `temp_DS18B20` | Optional external 1-Wire probe; decoders read it unconditionally          |
| 9–10  | Temperature    | `DR-THP-6P`, signed tenths of °C                                          |
| 11–12 | Humidity       | `DR-THP-6P`, `raw ÷ 10` %RH                                               |
| 13–14 | Pressure       | `raw ÷ 100`; 0x27ED → **102.21 hPa**, not Pa                              |
| 15–16 | Illumination   | `DR-IL-6P`, raw lux                                                       |
| 17    | `i_flag`       | Decoders use bits 0–4 for conditional blocks and bit 5 for interrupt mode |

From v1.0.6, enabled blocks follow in fixed order: soil address 1 (6 bytes), soil address 2 (6 bytes), wind (12), TSR (2) and PAR (2). The v1.0.6 TTN decoder starts at `k = 0`, tests `i_flag` bits 0–4, and advances after each block. Soil moisture is `raw ÷ 100` %, temperature uses 0.01 °C and EC is raw µS/cm. For negative temperature the decoder uses **`(raw − 0xFFFF) ÷ 100`** rather than two's-complement `(raw − 0x10000) ÷ 100`: 0xFF7E gives −1.29 °C instead of −1.30 °C.

The wind block holds maximum, average and instantaneous speed, wind level, angle ×10 and direction index. The older `WSC2-Compact-LS.txt` decoder omits the 12-byte offset after wind, so TSR and PAR are misread when wind is enabled; `WSC2-Compact-LS-V1.0.6_TTN_decoder.txt` fixes it. Neither decoder has fields for the **WSS-25 4-in-1** enabled by v1.0.8. The manual's soil headings are swapped, TSR `0x0061` is printed as 97 while the v1.0.6 decoder returns **9.7**, and the PAR example is captioned "TSR".

**DR-CAP-SE** has its own frame: `08 AddrH AddrL Cmd Len Data… CRC8`, where CRC8 is XOR from header through last data byte. Official read capture: **TX `08 00 01 01 00 08` → RX `08 00 01 01 0B 00 0D C6 09 00 00 EC 08 3B 1E`**. Decode status `00`, soil ADC `0x0DC6` = 3526, moisture **9 %**, class `00` dry, temperature **23.6 °C**, NTC ADC `0x083B` = 2107 and CRC `0x1E`. Nine data bytes follow `Len = 0x0B`, which implies eleven: capture a real frame before writing a parser.

### Installing the probes, rain gauge, antenna and DR-CAP-SE — and the commands that can mislead

### Air, light and rain probes

Power off while wiring and photograph the colour order. Place `DR-THP-6P` where air moves freely but rain, enclosure heat and solar radiation do not dominate; no radiation shield or IP rating is published, so add an engineered shield if needed. Pressure is absolute barometric pressure, not sea-level-corrected altitude data. Point `DR-IL-6P` upward, clean its window and remember it measures visible lux, not PAR or UV; the 50 cm lead fixes local placement.

Mount `DR-RG-6P` clear of rain shadows, level the base in two directions, keep the under-funnel vents open and use the ground screws or WS-K2 bracket. The manual warns: **do not power on while connecting cables**. Wire yellow to `GPIO_EXTI`, black to `GND`, and isolate the other conductors. Confirm `AT+COUNTMOD=1`, set a known baseline with `AT+SETCNT` if required, then tip the bucket five times and check a five-count, 1.0 mm rise.

### DR-CAP-SE bench commissioning

Use 5–12 V DC and USB-RS485 at **9600 8N1**, address **0x01**. Do not assume the WSC2 `+5V` rail can supply it: that rail is documented for WSS sensors and has no published current limit. The **"Address: 19"** tag conflicts with 0x01; try 0x01 first, and never assign address 0, which is broadcast. Start with `08 00 01 01 00 08` (last byte = XOR of the preceding five).

Command `0x02` changes baud: index 0 is 9600, 4 is 115200, and 1–3 are unconfirmed; send at the old rate and switch after the reply. `08 00 01 02 01 04 0E` → `08 00 01 02 02 00 04 0D`. Command `0x03` changes address immediately and saves to flash: `08 00 01 03 01 05 0E` → `08 00 05 03 02 00 05 09`. Command `0x04` saves dry/wet ADC calibration, for example `08 00 01 04 04 0E 10 05 78 6A` for 3600/1400. Command `0x05` reads configuration; `0x08`, such as `08 00 01 08 00 01`, restores factory settings and erases calibration.

The 0x01 capture has nine data bytes under `Len = 0x0B`; 0x05 has twelve under `Len = 0x0F` where the specification says `0x0D`; `BaudIdx` is two bytes in 0x05 but one in 0x02. Logs also show stray trailing `C4` or fourteen `00` bytes. Parse the observed length, verify XOR and confirm with Dragino. Since no host is stated, use a separate gateway or PLC with a custom driver.

### Antenna, YCX leads and DR-SE-6P

DR-ANT-OD-Fold-868-915 has an **RP-SMA plug**, 0.9 dBi maximum gain and 64 % efficiency. Confirm the radio has a matching RP-SMA jack; the WSC2-Compact-LS article never states its connector. Keep the whip vertical, clear of metal, avoid sharp coax bends and compare RSSI. It is a modest-gain replacement, not an amplifier.

DR-6P-YCX-5M/10M extends the I²C/pulse harness only; no manual, conductor map, rating or chain limit was located, and only the 10 m item appears in the workbook. Do not use it as RS485. DR-SE-6P belongs to the SE0X architecture and is not a WSC2 substitute.

### Downloads and technical documents

| Resource                                                                                                                                                                      | Use                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [WSC2-Compact-LS article](https://docs.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-compact-ls)                                                                    | Host and sensor specifications, payload, AT commands, power, FAQ and ordering |
| [DR-RG-6P article](https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/dr-rg-6p-tipping-bucket-rain-gauges-with-pulse-output)                     | Gauge wiring, dimensions and ground/pole installation                         |
| [DR-CAP-SE article](https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/dr-cap-se)                                                                | Probe specifications, drawing, frame format and commands                      |
| [Antenna article](https://wiki.dragino.com/docs/Non-Wireless-Sensors/antenna)                                                                                                 | DR-ANT-OD-Fold description and datasheet link                                 |
| [WSC2-Compact-LS kit files](https://www.dropbox.com/scl/fo/gps7b9znbrdqecuw720o4/AJP6TpU7e3bIUjEVxctzZdE?rlkey=e9ie2g8app43fx4nmwn2wtu6z\&st=6ifredbq\&dl=0)                  | Dragino's shared folder                                                       |
| [DR-RG-6P folder](https://www.dropbox.com/sh/7wa2elfm2q8xq4l/AAB7ZB_gSVGrhmJEgU2LyTQNa?dl=0)                                                                                  | Gauge and WS-K2 material                                                      |
| [Antenna folder](https://www.dropbox.com/scl/fo/orc0z76nyhsh59fai36ea/ADCMMtQAE2-rDIfys4AgmSA?rlkey=qx4w84wimdqyd9yk9llcvqgsx\&st=r5nf2my7\&dl=0)                             | Antenna datasheet and related files                                           |
| [WSC2-Compact-LS decoders](https://github.com/dragino/dragino-end-node-decoder/tree/main/WSC2-Compact-LS)                                                                     | Compare the old decoder with the v1.0.6 wind-offset fix                       |
| [WSS family](https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/)                                                                                | Compatible RS485 wind, soil, TSR and PAR sensors                              |
| [WSC2-L](https://wiki.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-l) · [SE0X-LB](https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se0x-lb) | Compare the separate WSC2-L host and the correct DR-SE-6P family              |

Firmware uses [LoRaWAN OTA](https://wiki.dragino.com/docs/LoRaWAN-End-Node/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/) or [UART TTL](https://wiki.dragino.com/docs/LoRaWAN-End-Node/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/). General [AT/downlink rules](https://wiki.dragino.com/docs/LoRaWAN-End-Node/LoRaWAN-General-Configuration/at-commands-downlink/) and [battery-life FAQ](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/) are linked from the host manual. Support: Monday–Friday, 09:00–18:00 GMT+8, **support@dragino.com**.

### Frequently asked questions

**Which parts form a complete weather station?** WSC2-Compact-LS plus DR-THP-6P, DR-IL-6P and DR-RG-6P. Add WS-K2 only for pole mounting. §7 treats the sensors as separate lines even though §1.1 calls them part of the kit, so confirm the bundle in writing.

**Which accessories connect to the host directly?** DR-THP-6P and DR-IL-6P on I²C; DR-RG-6P on the pulse input; WSS-22/25/26/27 on optional RS485 through DR-F6C-4. DR-CAP-SE, DR-SE-6P and the YCX leads are not documented as general-purpose 6-pin inputs.

**Is DR-CAP-SE compatible?** No compatibility statement exists. Its private `08 … XOR-CRC8` protocol is not Modbus, while the host RS485 path is documented for WSS sensors. Use a custom-driver gateway or obtain Dragino confirmation.

**Why does the DR-CAP-SE tag say "Address: 19" when the default is 0x01?** The article does not explain it. Start at 0x01 and 9600 8N1, read command 0x05, and record the actual configuration before changing address or baud.

**How do I turn rain counts into millimetres?** In counting mode multiply the FPort 2 `Rain` value by 0.2 mm; five tips are 1.0 mm. Zero despite tipping points to `AT+COUNTMOD`, `AT+INTMOD` or yellow/black wiring.

**Why are optional fields missing or misdecoded?** Check `i_flag`, `AT+WSS`, DR-F6C-4 and firmware: wind/soil/TSR/PAR need v1.0.6, WSS-25 needs v1.0.8. If TSR/PAR are wrong while wind is enabled, load the v1.0.6 decoder that advances past the 12-byte wind block.

**What is TSR for 0x0061?** The manual prints 97; the v1.0.6 decoder divides by 10 and reports 9.7. No unit accompanies the example. Use the newer decoder and record its version.

**Why does pressure read 102.21 "Pa"?** It means **hPa**: 0x27ED = 10 221, divided by 100. Ambient pressure near 101.3 kPa is 1013 hPa.

**Can I add the "optional" DS18B20?** The text names +3.3 V, 1-Wire and GND pins that are absent from the pin map, and both decoders read its bytes unconditionally. Ask Dragino which physical pins are intended and record the no-probe payload.

**Will a YCX lead place a sensor 10 m away?** No manual, conductor map, protection rating or chain limit was located. Confirm single-lead or chained use with Dragino and use it only on the I²C/pulse harness.

**Which antenna connector does the host use?** The host article does not say. DR-ANT-OD-Fold has an RP-SMA plug, so match the radio jack and 868–915 MHz band before ordering.

**Does DR-RG-6P work with WSC2-L?** The workbook title says yes, but the WSC2-L manual does not describe it as that host's sensor. Treat compact-LS use as documented and confirm WSC2-L separately.

### Step-by-step: fit the 6-pin sensors to a WSC2-Compact-LS, join the network and decode a first frame

Dragino WSC2-Compact-LS 6-pin weather accessories are field-fit accessories. The radio, battery, solar panel, LoRaWAN stack, decoder and AT console all live in the **WSC2-Compact-LS** transmitter; the accessory only decides what is measured. That split fixes the order of work: sort the sensor set into the host's electrical paths, prove the wiring with the power off, tell the firmware which sensors are actually fitted, join the network, and then compare the first decoded frame with a reference instrument.

#### Step 1 — Sort the sensor set into the host's three electrical paths

The WSC2-Compact-LS is not one bus. It has three paths, and every accessory belongs to exactly one of them.

| Path              | Host pins                       | Accessories that use it                                                                                             | Firmware needed                                       |
| ----------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| I²C               | `SDA`, `SCL`, `VBAT_OUT`, `GND` | `DR-THP-6P` temperature / humidity / pressure, `DR-IL-6P` illuminance                                               | All versions                                          |
| Pulse / interrupt | `GPIO_EXTI`, `GND`              | `DR-RG-6P` tipping-bucket rain gauge                                                                                | All versions; counting mode is the default            |
| RS485 (optional)  | `A`, `B`, `+5V`, `GND`          | `WSS-22` wind, two soil probes at addresses **01 and 02 only**, `WSS-26` TSR, `WSS-27` PAR, and the `WSS-25` 4-in-1 | v1.0.6 for wind, TSR, PAR and soil; v1.0.8 for WSS-25 |

Two sentences in §3.4.7 are easy to miss and they change the bill of materials. First, the host's default sensor protocol is **I²C**, while the wind-speed and direction, TSR, PAR and soil sensors are **RS485**, so those sensors need **an additional DR-F6C-4 cable**. Second, the two soil slots are fixed: the firmware recognises soil sensors only at **address 01** and **address 02**, so two probes must be given different addresses. The `DR-6P-YCX-5M` and `DR-6P-YCX-10M` leads are 6-pin extension cables for the I²C and pulse harness — they do not turn a port into RS485.

Two names in this family do not belong to the WSC2-Compact-LS. `DR-SE-6P` is the soil-moisture and EC probe for the **SE02-LB / SE0X-LB** logger and is described on the [SE02-LB/SE0X-LB page](dragino-se02-lb-se0x-lb-soil-moisture-ec-sensor.md). `DR-CAP-SE` is an RS485 soil-moisture and temperature probe with its own hexadecimal frame (`08 … XOR-CRC8` at 9600 8N1) and **no stated compatible host anywhere in its article**. It is not Modbus RTU, and the WSC2-Compact-LS RS485 path is documented only for the Dragino `WSS-22/25/26/27` sensors, so do not assume the host can poll a `DR-CAP-SE`: confirm with Dragino, or read it through a separate RS485 gateway running a custom driver for its frame. Neither part is an I²C "6-pin" accessory.

#### Step 2 — Wire with the power off and label every lead

Take the pin map from the §1.9 board photograph: `①VBAT OUT`, `②+5V`, `③A`, `④B`, `⑦GPIO_EXTI`, `⑧SCL`, `⑨SDA`, `⑪GND`. The caption on that photograph still names **RS485-BL** and the **LA66 LoRaWAN Module**, which is a layout carry-over from a different board; treat the numbered colour table beside the photograph as the authority and confirm the revision of the board you received. Nothing in the manual labels pins 5, 6 or 10.

For the rain gauge the §1.3 call-out is explicit: **yellow → Interrupt Pin**, **black → GND**, and orange, red, white and green → **NULL**. The gauge is described as a two-metre two-wire lead, so only the yellow and black conductors are used even though the plug carries more pins. For `DR-THP-6P` and `DR-IL-6P` use the I²C table: red → `VBAT_OUT`, black → `GND`, white → `SCL`, green → `SDA`, yellow → `GPIO_EXTI`. The rain-gauge installation notice reads: **do not power on while connecting the cables; double-check the wiring before power on.**

Photograph the connector before it goes on a mast. The 6-pin plugs are not keyed like M12 field connectors and a 180° rotation will put `VBAT_OUT` onto the wrong pin. Keep the connector and the cable gland where water cannot stand, strain-relieve the lead below the housing, and leave a drip loop. For RS485 use twisted pair for A and B, keep the run short, and treat the screen as a drain at one end only.

#### Step 3 — Select the rain-gauge mode before trusting any rainfall number

A WSC2-Compact-LS **ships in counting mode** (`AT+COUNTMOD=1`). In counting mode every tip increments the counter and the FPort 2 `Rain` field carries the accumulated total. To start the count from a known value use `AT+SETCNT=1000` (downlink `0x09` plus four bytes, for example `09 00 00 03 E8`). In interrupt mode (`AT+COUNTMOD=0`, downlink `0x10 00`) the node uplinks when it sees an edge, but the payload **does not include the rainfall count** — that is exactly the "no rain data" case in FAQ §6.1. Check `AT+COUNTMOD=?` before looking for a hardware fault. Edge-triggered uplinks also need `AT+INTMOD` (downlink `0x06` plus three bytes: `06 00 00 03` is the printed rising-edge example and `06 00 00 00` disables the interrupt; the default is 0). The bucket resolution is **0.2 mm per tip**, so one millimetre of rain is five counts.

#### Step 4 — Tell the firmware which RS485 sensors exist

From v1.0.6 the optional sensors are enabled by `AT+WSS=a,b,c,d,e,f` (default `0,0,0,0,0,0`): a = `WSS-22` wind, b = soil at address 1, c = soil at address 2, d = `WSS-26` TSR, e = `WSS-27` PAR, f = the new `WSS-25` 4-in-1 (v1.0.8). The equivalent downlink is `0xF0` plus six bytes; the manual's all-on example is `F0 01 01 01 01 01 01`. §2.3.3 instead prints `AT+WSS=1,1,1,1,1` as the "enable all" example — five values for a six-field command. Until Dragino confirms which field the five-value form leaves out, send the six-field command.

Wind needs one more decision, because it changes both the payload fields and the energy budget. `AT+WINDMOD=0` takes a single reading when an uplink is prepared and reports no average or maximum. Mode 1 keeps the external sensors powered for the whole `AT+TDC` interval and computes average and maximum — the manual says this mode **needs an external supply** and is not suitable for battery operation. Mode 2 powers the sensors once per cycle, waits about **6 seconds** for the WSS-22 to stabilise, samples once per second for `AT+WINDT` seconds (default 20, range 0–255), then reports average and maximum. The downlinks are `0xF2` for the mode and `0xF1` for the duration (`F1 14` = 20 s). The 6-second settle time is outside `WINDT`, so the powered window is longer than the configured figure.

#### Step 5 — Set the clock, then activate and join

LoRaWAN time sync is on by default (`AT+SYNCMOD=1`, downlink `0x28 01`). The node sends `DeviceTimeReq` after joining and expects `DeviceTimeAns`; TTN v3, ChirpStack and LORIOT support it, TTN v2 does not and will drop that uplink. `AT+SYNCTDC` reads back `12,1`, which the field legend (0 = days, 1 = hours) makes **12 hours**, while the §2.5 text says the default request period is **10 days** and the downlink example `29 0C 00` is plainly 12 days. Set the interval explicitly. `AT+SYNCMOD` and the synchronisation interval take effect after a reset or after the `26 01` status request. To set the clock by hand, use `AT+SYNCMOD=0` first — otherwise server time overwrites it — then `AT+TIMESTAMP=1742278702` (or downlink `30 67 D9 10 2E`), which the article decodes as 18 March 2025, 06:18:22.

Join with a long press: more than 3 s on ACT activates the device (green LED fast-blinking five times, three seconds of OTA mode, then the OTAA join; solid green for five seconds once joined). A 1–3 s press sends one uplink and wakes BLE for 60 seconds; five presses deactivate the device to deep sleep. Configure over **BLE 5.1** in the Dragino application, over UART, or by LoRaWAN downlink. The AT console asks for the six-digit password printed on the box label as `AT+PIN=xxxxxx`; `AT+PWORD` changes it. Add the decoder for the firmware in use, then request the status frame with downlink `26 01`: FPort 5 must report **Sensor Model `0x4A`**, the firmware, the band code, the sub-band and the battery voltage. A decoder that maps `0x4A` to "WSC3-L" is only a label — the values are right.

#### Step 6 — Read one FPort 2 frame and prove each field against a reference

The base record is 18 bytes: battery, payload version, rain counter, DS18B20, temperature, humidity, pressure, illuminance and `i_flag`. Work through the example below byte by byte, then confirm three things on the real device: that the rain field rises by five counts per millimetre, that temperature and humidity agree with a reference meter inside the stated tolerances, and that `i_flag` bit 5 is set only on uplinks the rain interrupt triggered. When a value looks wrong, re-decode the raw bytes before touching the sensor: most "bad probe" cases are a decoder offset or a wrong `AT+WSS` setting.

### Power, battery life and the solar budget for the accessory set

Only the transmitter has a battery. `DR-THP-6P` and `DR-IL-6P` draw power from the host's `VBAT_OUT`/I²C rail, `DR-RG-6P` contributes nothing but a switch closure on `GPIO_EXTI`, and the RS485 sensors run from the host's `+5V` rail only during the acquisition window. The numbers below are the §4 table for the transmitter **with the DR-THP-6P and DR-IL-6P connected**, plus the separate wind-mode measurements in §3.4.7.

| Item                    | Current      | Duration            | Where it comes from                     |
| ----------------------- | ------------ | ------------------- | --------------------------------------- |
| Sleep                   | 52.016 µA    | continuous          | §4 table                                |
| Sampling per cycle      | 6.327 44 mA  | 377.967 ms          | §4 table (DR-THP-6P and DR-IL-6P)       |
| Watchdog                | 3.357 56 mA  | 1 ms every 18 s     | §4 table                                |
| Rain gauge per pulse    | 190.853 µA   | duration not stated | §4 table                                |
| EU868 DR0 uplink        | 24.598 4 mA  | 9.201 s             | §4 table, TXP 0                         |
| EU868 DR5 uplink        | 1.908 98 mA  | 6.348 s             | §4 table, TXP 0                         |
| US915 DR0 uplink        | 5.968 03 mA  | 6.387 s             | §4 table, TXP 0                         |
| US915 DR3 uplink        | 1.823 96 mA  | 6.158 s             | §4 table, TXP 0                         |
| Wind mode 1             | 737.742 µA   | 9.966 s             | §3.4.7 measured set = **0.002 042 mAh** |
| Wind mode 2, `WINDT=20` | 181.279 mA   | 26.12 s             | §3.4.7 measured set = **1.315 mAh**     |
| Battery self-discharge  | 2 % per year | —                   | §4 table (Li-ion)                       |
| Battery                 | 3000 mAh     | —                   | §4                                      |

**Worked example — a EU868 node at the default 20-minute interval.** There are three uplinks per hour. The radio term is `3 × 24.598 4 mA × 9.201 s = 678.98 mA·s` per hour, or `0.1886 mA` averaged. Sampling is `3 × 6.327 44 mA × 0.377 967 s = 7.174 mA·s` per hour, or `0.001 99 mA`. The watchdog is `3.357 56 mA × 0.001 s` every 18 s, or `0.000 19 mA` averaged. Adding sleep gives `0.052 016 + 0.1886 + 0.001 99 + 0.000 19 = 0.2428 mA`, and `3000 mAh ÷ 0.2428 mA = 12 356 h`, about **515 days** before self-discharge. Applying the 2 %/year self-discharge term, `t = (1/k) ln(1 + kQ₀/I)` with `k = 0.02 ÷ 8760 h⁻¹`, gives about **12 180 h, roughly 500 days**. At EU868 DR5 the radio term falls to `0.0101 mA`, the average to `0.0643 mA`, and the same arithmetic gives about **46 650 h (5.3 years)**, or **44 300 h (5.1 years)** with self-discharge. US915 DR0 gives about `0.086 mA` (≈ 3.9 years) and US915 DR3 about `0.0636 mA` (≈ 5.1 years). These are battery-only figures; a solar LS unit with good light recharges daily, so the number to watch is the daily energy, not the cycle life.

**The rain term cannot be computed as printed.** §4 lists "rain gauge power usage per pulse: current 190.853 µA" with no pulse duration, and the sample prompt assumes 10,000 triggers per day. Without the duration the per-pulse charge cannot be converted to mAh; at 10,000 triggers per day even a very short pulse adds up, which is why the manual's own prompt includes it. Ask Dragino for the pulse width before sizing a low-light site.

**Worked example — the cost of wind.** At the default 20-minute interval there are 72 cycles per day. Mode 2 with `WINDT=20` costs `1.315 mAh × 72 = 94.7 mAh/day`. Compare that with the whole EU868 DR0 base budget above: `0.2428 mA × 24 h = 5.83 mAh/day`. Wind mode 2 at default settings is therefore about **16 times** the base consumption, and `3000 mAh ÷ (94.7 + 5.8) mAh/day` is about **30 days** with no sun. Mode 1 is measured at `0.002 042 mAh` per sampled set, or about `0.147 mAh/day` at 72 cycles — trivially small — but it is only valid with an external supply, because the sensors stay powered between samples. If a site is battery-only, shorten `AT+WINDT`, lengthen `AT+TDC`, or use mode 0.

**Worked example — the solar panel.** The manual gives a 3000 mAh cell, a 0.9 W panel and 22 % charging efficiency, and states 56 hours to fill an empty battery in direct midday sun. Check: `3000 mAh × 3.7 V = 11.1 Wh`; `0.9 W × 22 % = 0.198 W`; `11.1 Wh ÷ 0.198 W = 56 h`. At 3.7 V the panel therefore delivers about 53.5 mA, and 56 h × 53.5 mA ≈ 3000 mAh. A base node at 5.83 mAh/day needs about `0.022 Wh/day`, or roughly **0.11 h** of equivalent midday sun; a wind node at 100 mAh/day needs about `0.37 Wh/day`, or roughly **1.9 h**. Neither figure includes cloud, low sun angle, panel soiling or the derating of the cell at low temperature, so treat 1.9 h as the clear-sky minimum, not a design margin.

Two practical notes close the budget. First, if the LS unit shows no LED response to the button, FAQ §6.2 attributes it to the rechargeable cell's protection state and the remedy is to put the solar panel in direct sunlight. Second, the RS485 path powers the external sensors during the acquisition window, so the wind-mode figures already include the WSS-22 — but the manual publishes no current limit for the `+5V` pin, which matters for a `DR-CAP-SE` (5–12 V DC supply, with no stated host) or a heated or aspirated third-party sensor.

### Acceptance testing and performance baseline

Accept an accessory in two places: at the connector, and in the host's decoded uplink. There is no join and no network identity on an accessory page — those steps belong to the WSC2-Compact-LS. Record raw bytes and the reference reading at each stage.

| Check                    | How to verify                                                             | Pass criterion / record                                                                     |
| ------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Box label and keys       | Read the sticker before closing the enclosure                             | Six-digit `AT+PIN`, DevEUI and AppKey recorded; band matches the order code                 |
| Pin map and wiring       | Compare the §1.9 photograph and colour table with your own board and plug | Red/black/white/green/yellow landed as tabulated; power was off while wiring                |
| BLE console              | Connect within 60 s of an ACT press; enter `AT+PIN`; send `ATZ`           | Prompt returns; `AT+TDC=?` and `AT+COUNTMOD=?` report the expected values                   |
| OTAA join                | Press ACT for more than 3 s                                               | Green LED fast-blinks five times, then solid for five seconds; uplink appears on the server |
| Status frame             | Downlink `26 01`; decode FPort 5                                          | Sensor model `0x4A`, firmware, band code, sub-band and battery voltage as expected          |
| Base record              | Decode one FPort 2 frame                                                  | 18 bytes; battery ≈ measured cell voltage; `i_flag` bit 5 clear on a periodic uplink        |
| Temperature and humidity | Compare with a calibrated reference in the same air                       | Within ±0.2 °C at 0–90 °C and ±2 %RH; allow equilibration time                              |
| Pressure                 | Compare with a reference barometer at about 101 kPa                       | Within ±0.1 kPa at 25 °C; field values track weather, not altitude settings                 |
| Illuminance              | Cover the sensor, then light it                                           | Reads near 0 lx dark, rises with light, saturates at 65 535 lx; no stuck value              |
| Rain gauge               | Tip the bucket five times by hand and read `Rain`                         | Counter rises by 5 counts = 1.0 mm at 0.2 mm per tip; `COUNTMOD=1`                          |
| DS18B20 field            | Read bytes 7–8 with nothing on the 1-Wire pins                            | Record what the host sends when the probe is absent; the decoders still evaluate it         |
| RS485 sensors            | Set `AT+WSS`, read the optional blocks                                    | `i_flag` bits 0–4 match the fitted sensors; soil addresses are 01 and 02                    |
| Wind                     | `AT+WINDMOD` 0, 2 with a known `AT+WINDT`                                 | Mode 2 fills average and maximum; angle follows the vane; direction index changes           |
| DR-CAP-SE                | USB-RS485 at 9600 8N1; send `08 00 01 01 00 08`                           | Replies `08 00 01 01 0B … 1E`; moisture and temperature plausible against a reference       |
| Antenna fitted           | Check the connector type and compare RSSI with the supplied antenna       | Connector mates without force; RSSI is stable and the link budget closes                    |
| Time                     | `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`                                | Clock advances after the timestamp command; server sync state as intended                   |

### Maintenance and inspection

Inspect the air probe and light window for dust, webs, salt and insects; clean with a soft cloth and water. Keep the rain funnel and under-funnel vents clear, confirm the base is level, and tip it by hand at each visit. Check the antenna, coax and RP-SMA contact and strain-relieve the 6-pin lead. Inspect the DR-CAP-SE blade and M12 seal, record its configuration, and avoid factory resets that erase calibration.

| Interval                             | Task                                                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| At installation                      | Photograph connector, colour order, board revision, band and first raw frames (FPort 2 and FPort 5)                       |
| First week                           | Compare temperature, humidity, pressure and illuminance against a reference; confirm rain counts follow a known tip count |
| Monthly                              | Clean the tipping bucket funnel and the vents beneath it; check the illuminance window for dirt and cobwebs               |
| Quarterly                            | Inspect cables, glands and strain relief; re-check the rain bucket for level and for leaf or insect debris                |
| After any re-wiring or sensor change | Re-read one FPort 2 frame and an FPort 5 status frame; confirm `AT+WSS` and `AT+COUNTMOD` still match what is fitted      |
| Wet season or storm                  | Check battery voltage from FPort 5 and the rain counter after heavy rainfall; confirm sensor addresses were not lost      |
| Annually                             | Review battery voltage trend, cable condition, spares holding and whether the firmware/decoder pair is still current      |

### Deployment scenarios

| Scenario                      | Accessory set                                     | Why                                                                                                             |
| ----------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Agricultural weather station  | WSC2-Compact-LS + DR-THP-6P + DR-IL-6P + DR-RG-6P | Air temperature, humidity, pressure, visible light and rainfall; wind/soil/TSR/PAR are optional RS485 additions |
| Rain-only monitoring          | WSC2-Compact-LS + DR-RG-6P                        | Documented pulse gauge; use WS-K2 where ground mounting is impractical                                          |
| Greenhouse or nursery climate | WSC2-Compact-LS + DR-THP-6P + DR-IL-6P            | Tracks the named air and light variables in the official application collage; shield from spray and direct sun  |
| Wind, soil, TSR or PAR        | WSC2-Compact-LS + WSS-22/25/26/27 + DR-F6C-4      | The host's documented RS485 sensor path, gated by v1.0.6/v1.0.8                                                 |
| Custom soil probe project     | DR-CAP-SE + custom-driver RS485 gateway           | Private protocol needs its own parser and should not be assumed to work with WSC2                               |
| Logger-based soil EC          | SE02-LB/SE0X-LB + DR-SE-6P                        | The workbook part belongs to the SE0X architecture                                                              |
| Antenna replacement           | DR-ANT-OD-Fold-868-915                            | Only after matching RP-SMA and 868–915 MHz; not a gain amplifier                                                |

### Troubleshooting

| Symptom                                            | Likely cause                                                                               | Fix                                                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `Rain` stays at 0 while the bucket tips            | Device was switched to interrupt mode (`AT+COUNTMOD=0`)                                    | Set `AT+COUNTMOD=1`; FAQ §6.1 says interrupt mode omits the count                               |
| No rain-triggered uplinks at all                   | `AT+INTMOD=0` (default) or the yellow wire is not on `GPIO_EXTI`                           | Set an interrupt mode with `AT+INTMOD`; check yellow → interrupt pin, black → GND               |
| Rain total jumps or is ten times too large         | Count not scaled by 0.2 mm per tip, or `AT+SETCNT` was used without resetting the baseline | Decode `Rain × 0.2`; record the start count in the asset record                                 |
| Temperature, humidity or pressure missing          | Wrong I²C lead order, or the probe is not on the `VBAT_OUT`/I²C rail                       | Check red → `VBAT_OUT`, white → `SCL`, green → `SDA`, black → `GND`; power-cycle and re-read    |
| Pressure looks like a huge number                  | Value not divided by 100, or the unit "Pa" in the manual read as pascals                   | Decode `27 ED` as 102.21 hPa; the manual prints "Pa" but the quantity is hPa                    |
| Wind fields never appear after `AT+WSS`            | No DR-F6C-4 cable, wrong RS485 polarity, or firmware below v1.0.6                          | Fit the DR-F6C-4, swap A/B once, confirm the firmware in FPort 5                                |
| Wind average and maximum are always zero or absent | `AT+WINDMOD=0` reports a single reading only                                               | Use mode 2 (battery) or mode 1 (external supply) and set `AT+WINDT`                             |
| Battery empties in about a month                   | Wind mode 2 with a 20-second sample at a 20-minute interval                                | Lengthen `AT+TDC`, shorten `AT+WINDT`, or add the solar panel; see the worked example           |
| No LED response on the LS unit                     | Rechargeable cell in protection                                                            | Expose the solar panel to direct sunlight (FAQ §6.2)                                            |
| Soil block reads implausible values                | Soil probe address is not 01 or 02, or `AT+WSS` field not enabled                          | Re-address the probe to 01 or 02, enable the matching field, re-read                            |
| DR-CAP-SE does not answer                          | Baud or address changed; the tag reads "Address: 19" while the article says 0x01           | Try 0x01 first at 9600 8N1, then the tag address; capture the raw frame and verify the XOR      |
| DR-CAP-SE parser reports a length error            | The captured `Len` byte does not match the data byte count for commands 0x01 and 0x05      | Parse by the observed 9 and 12 data bytes, verify CRC8, and confirm the convention with Dragino |
| Uplink port or payload unfamiliar                  | Downlink `23 01` changed the uplink port, or the wrong decoder is loaded                   | Check `FPort`; send `23 01` again or match the decoder to the firmware version                  |

### References and validation

This page was written from the Dragino Documentation Center articles for WSC2-Compact-LS at the URLs below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including their specification, wiring, pin-mapping, payload, AT-command, power and FAQ sections, together with the Dragino end-node decoder repository for the FPort 2 and FPort 5 decoding rules, and the SE02-LB/SE0X-LB and WSS sensor pages on this wiki for the host and RS485 context. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No accessory in this family was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/LoRaWAN-End-Node/weather-stations/wsc2-compact-ls

* **DR-CAP-SE has no stated host and is not Modbus RTU.** The host's RS485 path names only WSS-22/25/26/27; DR-CAP-SE uses a private `08 … XOR-CRC8` frame. Do not assume the transmitter polls it.
* **DR-CAP-SE frame lengths conflict.** 0x01 has nine data bytes under `Len = 0x0B`; 0x05 has twelve under `0x0F` where the specification says `0x0D`. `BaudIdx` is two bytes in 0x05 but one in 0x02; baud indices 1–3 are unconfirmed; the tag says "Address: 19" versus default 0x01; negative temperature encoding is unspecified; logs show stray `C4` or fourteen `00` bytes; the 5–12 V supply has no host or current limit.
* **Kit contents conflict.** §1.1 includes the sensors; §7 sells them separately. §8 has one packing line with blank dimensions/weights, and §1.10 is empty.
* **The wiring image says RS485-BL v2 and LA66.** Only pins 1, 2, 3, 4, 7, 8, 9 and 11 are numbered. Follow the colour tables and confirm board revision.
* **`AT+WSS` has five versus six fields.** §2.3.3 and §3.4.7.4 print five values; §3.4.7.1 defines six fields and the F0 downlink carries six bytes. Send six until confirmed.
* **The existing WSC2 page calls the frame 19 bytes.** The official FPort 2 table sums to **18 bytes**; correct that separate page rather than changing a decoder to match the typo.
* **DS18B20 is optional in prose but unconditional in code.** Both decoders read bytes 7–8, the pin map shows no 1-Wire/3.3 V pins, and the `i_flag` bit map is incomplete.
* **Pressure is labelled "Pa" but is hPa.** 0x27ED divided by 100 gives 102.21 hPa.
* **TSR/PAR and wind offsets conflict.** The manual prints TSR 97 while v1.0.6 divides by 10 to 9.7; the PAR example is captioned "TSR"; the old decoder omits `k += 12` after wind; neither decoder has WSS-25 fields.
* **Soil headings are swapped.** The `conduct_SOIL` text describes temperature and `temp_SOIL` describes EC; `(raw − 0xFFFF) ÷ 100` gives −1.29 °C for 0xFF7E where two's complement gives −1.30 °C.
* **Model 0x4A is labelled "WSC3-L" by the decoder.** The decoder also accepts bands missing from §7's order list and maps sub-band 0xFF to "NULL".
* **Time values conflict.** §2.5 says a 10-day default; `AT+SYNCTDC=?` prints `12,1` (12 hours by its legend); `29 0C 00` is 12 days; `AT+TDC=?` prints 30000 ms against a 20-minute default.
* **Rain-pulse current lacks duration.** The 190.853 µA figure cannot become mAh without a pulse width, and the `AT+INTMOD` table description is garbled.
* **Antenna and YCX documentation is incomplete.** No accessory manual was located; the host connector is unstated; the workbook SKU is truncated `DR-ANT-OD-FOLD-868-9`.
* **Workbook rows cross host families.** DR-RG-6P claims WSC2-L and WSC2-Compact although the WSC2-L manual does not; DR-SE-6P is an SE0X part; WSS sensors and DR-CAP-SE have no workbook rows.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino WSS weather sensors](dragino-wss-weather-sensor-rs485-modbus-family.md) · [Dragino SE02-LB/SE0X-LB soil logger](dragino-se02-lb-se0x-lb-soil-moisture-ec-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
