---
description: >-
  Dragino CS01-LB LoRaWAN 4-channel current converter guide: CT clamp selection
  and ratio, FPort 2 live current payload, FPort 5 status, FPort 7 continuous
  sampling, FPort 2 accumulation in mA·min, FPor
keywords:
  - Dragino CS01-LB
  - CS01-LB 4 channel current
  - CS01-LB payload decoder
  - CS01-LB FPort 2
  - CS01-LB AT commands
  - Dragino current sensor converter
  - CS01-LB SCT013G
  - SCT024-300 split core CT
  - SCT036-600 600A CT
  - LoRaWAN AC current sensor
  - CS01-LB AT+PROPORTION
  - CS01-LB accumulation mA min
  - CS01-LB datalog FPort 3
  - CS01-LB alarm threshold
  - CS01-LB battery life
  - Dragino CS01-LB price EU868
---

# Dragino CS01-LB LoRaWAN 4-Channel Current Converter: CT Clamps, Payload, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **CS01-LB**, an 8500 mAh Li-SOCl₂ four-channel AC current sensor converter ordered as `CS01-LB-XX` (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470). The manual is titled CS01-LB with one specification table; later chapters write “CS01-LB/LS” and mention a solar variant, but no LS size, weight or order code is printed. **No current transformer ships in the box** — the node has four CT inputs and you buy the split-core clamps separately (SCT013G-D-100, SCT024-300, SCT036-600). The NB-IoT / LTE-M siblings **CS01-NB** and **CS01-NS** are different radios and excluded. Two traps: `AT+PROPORTION` rescales **all four** channels at once, and v1.0 firmware needs `AT+CCAL=0,0,0,0` before readings are accurate.
{% endhint %}

### What Dragino CS01-LB 4-channel current sensor converter is — and what it is not

The CS01-LB is a **four-channel AC current sensor converter**. Each of its four channels accepts a detachable split-core current transformer — the clamp opens, goes around one live conductor and plugs into the board on a 100 cm lead — and the node converts each channel’s 0–50 mA secondary into amperes and uplinks the four values. The manual calls it a “LoRaWAN 4 Channel Current Sensor Converter” with a “built-in 8500 mAh battery”, BLE configuration, OTA and preloaded keys so it auto-joins after activation.

**What it reports.** In the default `AT+MOD=1` mode the node sends an 11-byte **FPort 2** frame at every TDC and whenever a threshold alarm fires: a 16-bit battery word (14 bits of millivolts; interrupt flag and pin level in bits 15 and 14), four 16-bit currents in 0.01 A, and one alarm-status byte with a low and a high flag per channel. Since v1.3.1 the same frame can carry **current accumulation**: one `curtotal_mod` byte and four 4-byte mA·min totals, making it 28 bytes. `AT+MOD=2` makes it a **continuous sampler** that stores a group every `aa` seconds and bursts `bb` groups on **FPort 7**. After join and on downlink `26 01` it sends seven status bytes on **FPort 5**, and a `31` poll returns 11-byte records on **FPort 3**.

**What it is not.** It is not an energy meter: no voltage input, no power factor, no kWh output — you get amperes and multiply by a known voltage yourself. It is not a DC sensor or a 4–20 mA loop transmitter: the inputs want a 50 mA secondary CT. It is not a relay or breaker controller — the alarm flags and the `GPIO_EXTI` pin are signalling only — and it is not the NB-IoT `CS01-NB` or solar `CS01-NS` siblings. Three documentation traps: `AT+PROPORTION` rescales **all four** channels simultaneously, `AT+CALARM` thresholds are in amps on v1.0 but milliamps from v1.1, and the §1.3 photo of the “SCT013G-D-100” clamp is printed 25 A:50 mA while the table quotes 100 A/50 mA.

### Variant, probe and order-code matrix

One enclosure, one LoRaWAN radio, eight order-code bands, and **no CT in the box**.

| Model             | Power                                 | Order code                 | Notes                                                       |
| ----------------- | ------------------------------------- | -------------------------- | ----------------------------------------------------------- |
| CS01-LB           | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) | `CS01-LB-XX`               | the only LoRaWAN model with a specification and packing row |
| CS01-LS           | solar + Li-ion (referenced)           | not in §8                  | named in §2.6.2, §2.6.3, §2.8, §5; §9 size and weight blank |
| CS01-NB / CS01-NS | NB-IoT / LTE-M                        | `CS01-NB-GE`, `CS01-NS-GE` | different radios, excluded from this LoRaWAN page           |

`XX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470 (§8). The FPort 5 band byte decodes a wider set — `01` EU868 to `0E` MA869, including KZ865, RU864 and AS923-1/2/3.

| Current transformer | Ratio         | Aperture                     | Accuracy          | Packing             |
| ------------------- | ------------- | ---------------------------- | ----------------- | ------------------- |
| SCT013G-D-100       | 100 A / 50 mA | φ16 mm, body 32 × 31 × 22 mm | ±1 %              | 100×80×30 mm, 80 g  |
| SCT024-300          | 300 A / 50 mA | φ24 mm                       | ±0.5 %, class 0.2 | 69×50×107 mm, 209 g |
| SCT036-600          | 600 A / 50 mA | φ36 mm                       | ±0.5 %, class 0.2 | 74×74×100 mm, 330 g |

Every CT ships with a **100 cm lead (±3 cm)** ending in a barrel plug that goes to one of the four board sockets. With no CT the node falls back to a default ratio of 2000:1 (100 A / 50 mA), so a 300 A or 600 A clamp reads three or six times low until `AT+PROPORTION` (or the decoder arithmetic of FAQ 7.2) is applied. Third-party 50 mA CTs work on the same basis.

| Board pin                       | Role on the LB board (§1.8)                            |
| ------------------------------- | ------------------------------------------------------ |
| VBAT\_OUT, +5V, GND             | pack rail, switched auxiliary 5 V and ground           |
| A, B, BOARD\_RX, BOARD\_TX      | serial port; `SW2` sets the RX/TX level                |
| GPIO\_EXTI, SCL, SDA, ONE\_WIRE | interrupt input and sensor buses                       |
| ISP, RUN, LED, RESET, SW2       | flash and run jumpers, LED, reset button, level jumper |

The manual documents no bracket or spare-lead order code.

### Official specifications

| Parameter             | Official figure                                                                                                      |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                         |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2, §8); FPort 5 map adds KZ865, RU864, AS923-1/2/3, MA869 |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz                                                      |
| Supply                | built-in battery, 2.5–3.6 V                                                                                          |
| Battery               | 8500 mAh Li-SOCl₂, unchargeable, self-discharge <1 %/year at 25 °C, 130 mA continuous, 2 A for 1 s                   |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                             |
| Operating temperature | −40…85 °C                                                                                                            |
| Channels              | 4, each a split-core CT input, 50 mA secondary, “ratios: 50 A, 100 A, etc.” (§1.2)                                   |
| Resolution            | 0.01 A at `AT+RESOLUTION=0` (default); 0.001 A at `=1`, 3 bytes per channel                                          |
| Ratio scaling         | `AT+PROPORTION`: 100 default (×1), 300 (×3), 600 (×6), range 1–65535, all channels                                   |
| Default interval      | 20 minutes                                                                                                           |
| Alarm                 | per-channel low/high threshold (`AT+CALARM`), repeat floor `AT+ATDC` default 20 min                                  |
| Accumulation          | since v1.3.1, mA·min totals per channel, `AT+TOTALCURRENT`, `AT+SETCURRENT`                                          |
| Uplink ports          | FPort 2 current, FPort 7 continuous burst, FPort 5 status, FPort 3 datalog                                           |
| Configuration         | BLE v5.1, UART TTL, LoRaWAN downlink, AT commands                                                                    |
| Firmware              | wireless OTA or UART TTL                                                                                             |

The −40…85 °C range is the electronics; the CT’s own insulation class is not printed. There is no published energy accuracy figure, no low-battery voltage threshold, and no IP rating even though §1.7 mentions a pressure-balance valve on the enclosure.

### Specifications the manual does not publish

The manual gives no **IP rating**, no **low-battery threshold**, no **CT insulation class or voltage rating**, no **burden resistance**, no **channel-to-channel overshoot or isolation figure**, no **sampling window or mains-frequency range** beyond an implied 50/60 Hz, no **flash capacity or record count** for the datalog, no **certification list**, and no **firmware change log** in the page text (§6 only links a Dropbox folder). §9 prints no size or weight at all for a CS01-LS. It does not say how `AT+SETCURRENT` behaves across a reboot, nor whether the accumulation counters roll over at 2³² mA·min.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing                                   | Price                       | What it is                                                                                    |
| -------- | ----------------------------------------- | --------------------------- | --------------------------------------------------------------------------------------------- |
| Antratek | `CS01-LB-EU868`                           | €95.14 incl. / €79.95 excl. | LoRaWAN four-channel converter, product page                                                  |
| EXP-Tech | `CS01-LB-EU868`                           | €63.00 excl.                | LoRaWAN four-channel converter                                                                |
| IoT-Shop | “Dragino CS01 4-Channel Sensor Converter” | €80.80 incl.                | SKU not confirmed; title says “CS01 4 Kanal Sensor Konverter”, URL slug `dragino-cs01-lb-868` |

CT clamps are listed separately: IoT-Shop `DG-SCT013G-D-100` €11.78 and `DG-SCT024-300` €18.92 (no SCT036); Antratek SCT013G 100 A €14.22 incl. / €11.95 excl., SCT024-300 €23.74 / €19.95, SCT036-600 €26.12 / €21.95; EXP-Tech 100 A €9.50, 300 A €18.20, 600 A €19.00 (excl.). The workbook flags the IoT-Shop row as a single, unconfirmed match: ask for the `CS01-LB-EU868` code on the invoice. The `CS01-NB-GE` (€107.04 / €89.95 at Antratek, €78.00 at EXP-Tech) and `CS01-NS-GE` (€112.99 / €94.95) are cellular and excluded. **No listing includes a CT** — budget one clamp per monitored channel.

### The official illustrations: what each figure shows

![Dragino CS01-LB charger converter with three CT clamps](https://wiki.dragino.com/assets/images/image-20240128210544-1-120d4b9fc65bdaa80c893ef1283d44df.png)

_The CS01-LB enclosure with antenna beside three split-core current transformers on their leads; four CT inputs are on the board. Source: Dragino CS01-LB §1.1._

![SCT013G-D-100 blue split-core current transformer](https://wiki.dragino.com/assets/images/image-20240831103534-4-1e37aa48bde14b4cd8cd9dca8f7b9875.jpeg)

_The blue SCT013G clamp on its lead; the photographed label reads 25A:50mA class:1 while the §1.3 table quotes 100 A / 50 mA. Source: Dragino CS01-LB §1.3._

![SCT013G clamp mechanical drawing](https://wiki.dragino.com/assets/images/image-20240831103305-3-8efe94abe2b37aee000b059845c0cde4.png)

_SCT013G outline: 32 × 31 × 22 mm body, 13 mm jaw gap, φ11.5 mm aperture, 23.5 mm lead exit, 34 mm base and barrel plug. Source: Dragino CS01-LB §1.3._

![SCT024-300 split-core current transformer](https://wiki.dragino.com/assets/images/image-20240902155828-2-358b6177eb781d1bcefe67cce6abdf0b.png)

_The mid-size black split-core clamp photographed for the 300 A range, with its 100 cm lead and plug for one of the four board sockets. Source: Dragino CS01-LB §1.3._

![SCT036-600 split-core current transformer](https://wiki.dragino.com/assets/images/image-20240902155655-1-f239a7179ead2cd9f161a4df24da947a.png)

_The largest clamp in the accessory list, the φ36 mm SCT036-600 rated 600 A / 50 mA, shown with its lead and barrel plug. Source: Dragino CS01-LB §1.3._

![CS01-LB enclosure features](https://wiki.dragino.com/assets/images/image-20240123095435-2-ac634b1a3b80f2648dd008013624aff5.png)

_Enclosure elevation: detachable whip antenna, push button, LED indicator and the pressure balance valve on the case. Source: Dragino CS01-LB §1.6._

![CS01-LB board terminals and jumpers](https://wiki.dragino.com/assets/images/image-20250218134840-1-b0060c08ff10ccaae1d366f7517e39c8.jpeg)

_LB board: screw terminals VBAT\_OUT, +5V, A, B, BOARD\_RX, BOARD\_TX, GPIO\_EXTI, SCL, SDA, ONE\_WIRE, GND; ISP, RUN, LED, RESET, SW2, SWD header. Source: Dragino CS01-LB §1.8._

![CS01-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250415154702-1-d77eac87989b7ec385eb78955e5397dd.jpeg)

_Enclosure drawing: 74 mm hole pitch, 55.60 mm height, 117.50 / 127.80 mm length, 47 mm depth, 40.50 mm width, 21.50 mm gland. Source: Dragino CS01-LB §1.9._

![CS01-LB to TTN architecture](https://wiki.dragino.com/assets/images/CS01-LB-TTN-38d89e6c806ada0130498386ce856067.jpg)

_Architecture figure from §2.2: current transformers into the CS01-LB, LoRaWAN uplink to a gateway and The Things Network with a payload decoder. Source: Dragino CS01-LB §2.2._

![CS01-LB FPort 5 status in TTN](https://wiki.dragino.com/assets/images/temp4cj-2-942d172d6559057b390caaf8a435d803.png)

_TTN FPort 5 after downlink 26 01: BAT 3.168, FIRMWARE\_VERSION 1.2.0 in the screen formatter, FREQUENCY\_BAND EU868, SENSOR\_MODEL CS01-LB, SUB\_BAND NULL. Source: Dragino CS01-LB §2.5._

![CS01-LB FPort 2 current payload in TTN](https://wiki.dragino.com/assets/images/temp4cj-4-72a74112f781922c7db1a65b68427b9c.png)

_TTN FPort 2: BatV 3.198, Current1\_A 14.14, Current2\_A 14.06, Current3\_A 14.21, Current4\_A 0, EXTI\_Level LOW, EXTI\_Trigger FALSE. Source: Dragino CS01-LB §2.6.1._

![CS01-LB FPort 7 continuous sampling in TTN](https://wiki.dragino.com/assets/images/temp4cj-5-89923edfead648dee382afc09b951b27.png)

_TTN FPort 7 with AT+MOD=2: BAT\_V 3.174 and DATALOG groups of four currents, 10.65, 10.58, 10.70, 0.00 then 13.84, 13.76, 13.91, 0.00. Source: Dragino CS01-LB §2.6.2._

![CS01-LB FPort 2 accumulation payload in TTN](https://wiki.dragino.com/assets/images/1752657925969-383-d861c943647b0b4a82740302a09c3b72.png)

_TTN FPort 2 with accumulation: curtotal1\_mA\_min 100072, curtotal2 98194, curtotal3 100296, curtotal4 100566, curtotal\_mod 2, SNR 10, RSSI −42. Source: Dragino CS01-LB §2.6.3._

![CS01-LB FPort 3 datalog in TTN and console](https://wiki.dragino.com/assets/images/image-20240219110826-3-b11409e9c6815f51f9ef59d1fd3b546d.png)

_The serial log of stored records (bat:3648, current1 0.29, level:low, status:false) and the TTN FPort 3 DATALOG reply with three currents and a timestamp per entry. Source: Dragino CS01-LB §2.8.4._

![ThingsEye dashboard for CS01-LB](https://wiki.dragino.com/assets/images/Screenshot-2025-02-14-at-15.39.08-8a5ee5d5135f309d98d7c18963ea843e.png)

_ThingsEye tiles: Current1\_A 4.07, Current2\_A 3.88, Battery 3.642 V, Current3\_A 0, Current4\_A 0.07, Rssi −93 dB, last update 8M ago. Source: Dragino CS01-LB §4.1._

![CS01-LB battery life spreadsheet](https://wiki.dragino.com/assets/images/image-20240723152001-2-c76d6f6ef7353c24e3d757c1722ea33b.png)

_The §4.2 spreadsheet: 0.0172 mAh per alarm frame, 0.0053268 mAh sleep, 0.076761064 single-channel and 0.109365489 four-channel uplink energy, 1492 and 1427 days. Source: Dragino CS01-LB §4.2._

![SCT036-600 current transformer specification card](https://wiki.dragino.com/assets/images/image-20250220135957-1-c5c0a0993919f8564a5db72ad7dcf872.png)

_SCT036-600 card: split-core current transformer, 600 A / 50 mA, φ36 mm aperture, class 0.2, ±0.5 %, 100 cm lead. Source: Dragino CS01-LB §7.1._

### Package contents, packing and the ACT button

§9 lists **CS01-LB LoRaWAN 4 Channels Current Sensor Converter**: 145 × 105 × 55 mm, 310 g. The CS01-LS rows are printed blank. The CT cartons are listed separately: SCT013G 100 × 80 × 30 mm, 80 g; SCT024 69 × 50 × 107 mm, 209 g; SCT036 74 × 74 × 100 mm, 330 g. No USB adapter, bracket or spare lead is listed.

The ACT button sits next to the LED on the face shown in §1.6, together with the detachable antenna, the `Push Button`, the `LED Indicator` and the `Pressure Balance Valve`. A **1–3 s** press sends an uplink, blinks the blue LED once and opens a 60 s BLE window. Longer than **3 s** activates the node: green fast-blink ×5, 3 s of OTA mode, then OTAA join; solid green for 5 s means joined. **Five presses** deactivates it into deep sleep (red solid 5 s). §2.4.2 says “press the ACT button for 5 seconds”, longer than the >3 s threshold of §1.6. The LED is dead above 60 s idle with BLE off; press ACT to wake it.

### Uplink payload: bytes, sentinels and worked decodes

Four FPorts carry data: FPort 2 live current, FPort 5 status, FPort 7 continuous bursts, FPort 3 stored records. All multi-byte integers are big-endian. **A decoder that ignores FPort and the accumulation flag will slice the wrong bytes**: FPort 2 is 11 bytes normally and 28 bytes with accumulation, FPort 5 is 7 bytes, and every FPort 3 entry is 11 bytes.

**FPort 5 — device status (7 bytes).** Requested with downlink `26 01`; sent once after join. Layout: model (1) | firmware (2) | band (1) | sub-band (1) | battery (2). Example `33 01 00 01 FF 0C 60` decodes as model `0x33` = CS01-LB, firmware `0x0100` = v1.0.0, band `0x01` = EU868, sub-band `0xFF` = not applicable, battery `0x0C60` = 3168 mV. Band bytes (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869) and sub-band (0x00–0x08 US915/AU915, 0x0B–0x0C CN470, else 0x00). The TTN screenshot of this frame prints the formatter version as 1.2.0 although `0x0100` is v1.0.0 — read the hex, not the screen.

**FPort 2, `AT+MOD=1` — live current (11 bytes).** Layout: battery word (2) | current 1 (2) | current 2 (2) | current 3 (2) | current 4 (2) | alarm status (1). The battery word is masked with `0x3FFF`; bit 15 is the “uplink caused by interrupt” flag and bit 14 the interrupt-pin level. Each current word is unsigned and divided by 100, so 0.01 A per count. The alarm byte maps bits 7→0 to Cur1L, Cur1H, Cur2L, Cur2H, Cur3L, Cur3H, Cur4L, Cur4H; a low flag is true below the threshold, a high flag above it.

Worked example `0C 7E 05 86 05 7E 05 8D 00 00 00`: battery `0x0C7E & 0x3FFF` = 3198 mV; current 1 `0x0586` = 1414 → **14.14 A**; current 2 `0x057E` = 1406 → **14.06 A**; current 3 `0x058D` = 1421 → **14.21 A**; current 4 `0x0000` = 0 A (no CT fitted); alarm byte `0x00` = no flags. The manual’s prose writes the interrupt bits as `0x0C & 0x80 >> 15` and `0x0C & 0x40 >> 14`; those byte indices are wrong because the flags sit in the 16-bit battery word.

**FPort 2 with accumulation (28 bytes, v1.3.1+).** When `AT+TOTALCURRENT` is on, the 11-byte frame is followed by `curtotal_mod` (1 byte: `00` off, `01` on, `02` on and auto-clear after each TDC uplink) and four 4-byte totals in **mA·min**. Example `0C FC 01 EA 01 E1 01 EB 01 EC 00 02 00 01 86 E8 00 01 7F 92 00 01 87 C8 00 01 88 D6`: battery 3324 mV; 4.90 A, 4.81 A, 4.91 A, 4.92 A; alarm `0x00`; `curtotal_mod` = `02`; totals `0x000186E8` = 100 072, `0x00017F92` = 98 194, `0x000187C8` = 100 296, `0x000188D6` = 100 566 mA·min. One mA·min is one milliampere drawn for one minute, so 100 072 mA·min is about 1.67 Ah on channel 1.

**FPort 7, `AT+MOD=2` — continuous sampling.** Layout: battery (2) | N × 8-byte groups, each four 16-bit currents in 0.01 A, ordered **oldest first**: `AT+MOD=2,60,5` samples every 60 s and uplinks five groups (42 bytes), group 1 being the fourth-most-recent reading and group 5 the current one; maximum 30 groups. Example `0C 66 04 29 04 22 04 2E 00 00 04 2D 04 26 04 33 00 00 …`: battery `0x0C66 & 0x3FFF` = 3174 mV; group 1 = 10.65, 10.58, 10.70, 0.00 A; group 2 = 10.69, 10.62, 10.75, 0.00 A. The manual masks this field with `0x3FFFF`, a slip for `0x3FFF`.

**FPort 3 — datalog (11 bytes per entry).** Requested with `31 <start> <end> <interval>`; each entry is flags (1) | Current1 (2) | Current2 (2) | Current3 (2) | Unix time (4). The flag byte carries bit 7 “no-ACK”, bit 6 “poll reply”, bits 5:2 reserved, bit 1 interrupt level, bit 0 interrupt flag. An empty poll returns 11 zero bytes. **Only three currents are stored** — channel 4 is absent. The manual’s poll `31 65BD9718 65BDA528 3C` is printed as “23/05/24 03:30:41” to “03:33:00”, but `0x65BD9718` is 2024-02-03 01:30:00 UTC and `0x65BDA528` is 02:30:00 UTC. Its first reply `40 05 65 05 62 05 6A 65 BD 97 44` is a poll reply with 13.81, 13.78, 13.86 A at 1706923844 = 2024-02-03 01:30:44 UTC.

### Configuration: AT commands and downlinks

Configuration is by BLE v5.1 (recommended), UART TTL at the board header, or LoRaWAN downlink. AT commands are sent without a line ending over serial; downlinks are hex on FPort 1 and execute at the next uplink. All commands below are from §3.3 “Commands Specially Designed for CS01-LB”.

**Interval and status.** `AT+TDC=?` reads the period (the manual prints `30000` ms = 30 s against a 20-minute default); `AT+TDC=60000` sets 60 s. Downlink `01` plus three big-endian bytes of seconds: `01 00 00 1E` = 30 s, `01 00 00 3C` = 60 s. `AT+GETSENSORVALUE=0` prints the last reading on serial; `=1` also uplinks it. `26 01` requests the FPort 5 status frame.

**Working mode and continuous sampling.** `AT+MOD=1` is general acquisition (FPort 2 at TDC and on alarm). `AT+MOD=2,aa,bb` samples every `aa` seconds and uplinks `bb` groups on FPort 7; `AT+MOD=2,60,5` is the manual’s example; a fourth parameter `cc` (LS only) keeps the 5 V rail on when `cc` = 1. Downlink `0A 01` returns to MOD=1, `0A 02 00 3C 05` sets 60 s and five groups, `0A 02 00 3C 05 00` the four-parameter form. In MOD=2 the TDC is ignored and the uplink period is `aa × bb` seconds.

**Alarm thresholds.** `AT+CALARM` takes nine parameters: enable (0/1), then per channel a direction flag and threshold — `0,xx` alarms below xx, `1,xx` above, `0,0` disables the channel. The unit is **amps on v1.0** and **milliamps from v1.1**: `AT+CALARM=1,1,20,1,20,0,0,0,0` (v1.0), `AT+CALARM=1,1,10000,0,20000,0,0,0,0` (≥ v1.1); it only works in `AT+MOD=1`. Downlink `0x0B` is documented three incompatible ways — `0B` + 17 bytes, `0B` + 9 bytes, and `0B` + 9 bytes + a trailing `01`/`02` selector (`0B 01 01 00 27 10 00 00 4E 20 01` sets parameters 1–5, `... 02` the rest): check the payload length against your firmware. `AT+ATDC=30` (downlink `0C 1E`) sets the minimum minutes between two alarm packets; default 20.

**Channels, ratio and resolution.** `AT+ENCHANNEL=1,1,0,0` (downlink `08 01 01 00 00`) disables channels 3 and 4 to save battery; default `1,1,1,1`. `AT+PROPORTION` (since v1.2, downlink `0D` + 2 bytes) defaults to 100 and rescales **all four channels at once**: `0D 00 64` = 100 (×1, 100 A CT), `0D 01 2C` = 300 (×3, 300 A CT), `0D 02 58` = 600 (×6, 600 A CT); range 1–65535. `AT+RESOLUTION=0` (downlink `0E 00`) gives 0.01 A on two bytes per channel; `=1` (`0E 01`) gives 0.001 A and **three bytes per channel**, so every payload length above changes.

**Accumulation.** `AT+TOTALCURRENT=a,b` (downlink `09 aa bb`): `a` = 0 off, 1 on, 2 on and auto-clear after each TDC uplink; `b` = sampling interval in seconds, 0–60 and must divide 60 — it **cannot be 1** because four channels take over a second to read. `AT+TOTALCURRENT=1,20` = `09 01 14`; `=2,20` = `09 02 14`. `AT+SETCURRENT=a,b` (downlink `10` + channel + 4 bytes): `a` = 0 all channels, 1–4 one channel; `b` = starting value 0–4 294 967 295 mA·min, `0` clears. Examples: `AT+SETCURRENT=1,100` = `10 01 00 00 00 64`, `AT+SETCURRENT=4,400` = `10 04 00 00 01 90`.

**Interrupt, 5 V rail and datalog.** `AT+INTMOD` sets the `GPIO_EXTI` input: 0 disabled (plain digital input), 1 both edges, 2 falling, 3 rising — downlink `06` + three bytes (`06 00 00 00` off, `06 00 00 03` rising). `AT+3V3T=1000` holds the 3.3 V sensor rail for 1000 ms before sampling (downlink `07` + 3 bytes: voltage selector then duration; `07 01 01 F4` = 500 ms; default 0). `AT+SYNCMOD=1` (default) takes time from `DeviceTimeReq` (needs LoRaWAN 1.0.3 — ChirpStack, TTN v3, Loriot; TTN v2 discards the frame), `AT+SYNCTDC` sets the re-request period (default 10 days), and `AT+TIMESTAMP=1611889405` or downlink `30 60 13 7A FD 00` sets 2021-01-29 03:03:25 UTC. Datalog needs `SYNCMOD=1` and `AT+PNACKMD=1`; poll with `31 <start:4> <end:4> <interval:1>`, `3C` = 60 s. General DLWS-005 commands (`AT+CFG`, `AT+RESET`, `AT+PNACKMD`) are on the Dragino AT-command page linked below.

### Downloads and technical documents

| Resource                             | Link                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------- |
| Payload decoder (§2.7)               | https://github.com/dragino/dragino-end-node-decoder/tree/main/CS01-LB                        |
| Current CS01-LB manual               | https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/cs01-lb/     |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/            |
| BLE configuration guide              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/               |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/              |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                 |
| Firmware and change log (§6)         | https://www.dropbox.com/scl/fo/cnnyz4ynebs3am96jvtv0/h?rlkey=4no594ssi0nzt2lc3irbkid9b\&dl=0 |
| ThingsEye integration (§2.11)        | https://docs.thingseye.io/                                                                   |
| Dragino support                      | Support@dragino.cc, Monday–Friday 09:00–18:00 GMT+8                                          |

§6 offers firmware over the air (recommended) or over UART TTL, and points to the Dropbox folder above; the manager also lists a second Dropbox share for CS01-LB files. Read the installed firmware from FPort 5 (bytes 1–2) before applying a decoder written for a later version.

### Frequently asked questions

**How do I activate the CS01-LB?** Press and hold ACT for more than 3 s (§1.6): the green LED blinks rapidly five times, the node enters OTA mode for 3 s and starts an OTAA join; solid green for 5 s means joined. §2.4.2’s “press the ACT button for 5 seconds” describes the same gesture.

**The currents read exactly three or six times too low.** The node assumes a 100 A / 50 mA CT (`AT+PROPORTION=100`). A 300 A clamp needs `AT+PROPORTION=300` or the decoder arithmetic of FAQ 7.2 (`decode.Current1_A = ((bytes[2]<<8 | bytes[3])/100)*3`); a 600 A clamp needs 600. The setting applies to all four channels at once.

**I have mixed CT ratings on one node.** Leave proportion at 100 and apply ×3 or ×6 per channel in the decoder (FAQ 7.2, §3.3.10), or give each CT size its own node.

**Readings are inaccurate on a new v1.0 unit.** §2.6.1 says `AT+CCAL=0,0,0,0` must be set once on v1.0 firmware; FAQ 7.3 repeats it. Later firmware does not need it.

**Readings sit at a few tens of mA with no load.** FAQ 7.5 calls this no-load noise of “a few tens of milliamperes”, typical of a split-core CT. Accuracy is ±1 % of reading, usable from about 0.1 A to 1 A (FAQ 7.6); use a lower-rated CT and `AT+RESOLUTION=1`, which improves resolution from 10 mA to 1 mA (FAQ 7.7).

**Can I use third-party CTs?** Yes (FAQ 7.8): the default ratio is 2000:1 (100 A / 50 mA), the secondary must be 50 mA and the plug must match. FAQ 7.1 also explains the SCT036-600 (600 A / 50 mA, φ36 mm, ±0.5 %), whose §1.3 photo prints “25A:50mA class:1”.

**Why is FPort 2 28 bytes?** Accumulation is on: 11-byte base, `curtotal_mod`, four 4-byte mA·min totals. With `AT+RESOLUTION=1` each current is 3 bytes, so lengths change again.

**Why is the accumulation total zero?** Accumulation needs `AT+MOD=1` and `AT+TOTALCURRENT` set (since v1.3.1), and the sampling interval cannot be 1 s.

**Why do I get no LED on the solar model?** FAQ 7.4: expose the panel to sunlight to release the Li-ion protection circuit, then press ACT.

**What does FPort 3 store?** Only channels 1–3 plus the flags byte and a Unix timestamp, 11 bytes per entry; channel 4 is absent from the datalog record.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino CS01-LB 4-channel current sensor converter is a LoRaWAN 1.0.3 Class A four-channel AC current sensor converter that samples up to four split-core CTs on FPort 2 and, since v1.3.1, reports accumulated mA·min totals once enabled. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino CS01-LB 4-channel current sensor converter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `cs01-current`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The CS01-LB joins with OTAA and runs Class A. After a join it sends FPort 5 status and then the FPort 2 current frame; configuration downlinks are taken at the next uplink because the radio sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm that FPort 5 reports model `0x33` before trusting any current reading. On v1.0 firmware run `AT+CCAL=0,0,0,0` once (§2.6.1) or readings may be inaccurate.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/CS01-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live current frame — 11 bytes in the default `AT+MOD=1`, or **28 bytes** when accumulation is enabled (the same 11 bytes, one `curtotal_mod` byte and four 4-byte mA·min totals) — **FPort 7** is the continuous-sampling burst (`AT+MOD=2`, battery plus 8 bytes per group, up to 30 groups), **FPort 5** is the seven-byte status sent after join and after downlink `26 01`, **FPort 3** is the 11-byte-per-entry datalog returned after a `31` poll. The decoder must dispatch on FPort, and on the accumulation flag, before slicing currents. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes by default (§2.1 and the §5 power figures), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`0100001E` = 30 s, `0100003C` = 60 s); the manual’s own `AT+TDC=?` response prints 30000 ms = 30 s, which conflicts with the 20-minute default. In `AT+MOD=2` continuous sampling the TDC is ignored and the uplink period is `aa × bb` seconds. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB pack is 8500 mAh Li-SOCl₂ (ER26500 + SPC1520), 5 µA asleep at 3.3 V, 125 mA transmitting at +20 dBm (82 mA at +14 dBm), 130 mA continuous and 2 A for one second. The manual’s own spreadsheet (§4.2) prices one uplink at 0.0172 mAh for a single alarm frame, 0.076761064 mAh for a single-channel TDC frame and 0.109365489 mAh for a four-channel TDC frame, with 0.0053268 mAh/day of sleep.

Worked floor for a healthy link: at the 20-minute default there are 72 uplinks a day; `72 × 0.109365489 = 7.87 mAh/day` of transmission plus `0.0053268 × 24 = 0.128 mAh/day` asleep, or about 8.0 mAh/day. `8500 ÷ 8.0 ≈ 1,060 days` — a floor, because the manual’s own four-channel figure for the same interval is 12 months.

The manual’s §4.2 case is a channel-4 low-current alarm: `AT+CALARM=1,0,0,0,0,0,0,0,100`, `AT+ENCHANNEL=0,0,0,1`, `AT+ATDC=5`, TDC about 6 hours, four outages a day. That is 4 alarm + 4 regular uplinks a day, 288 alarm frames a day at 0.0172 mAh, sleep 0.128 mAh and 8 TDC frames, giving **1492 days (single channel) or 1427 days (four channels)** on 8500 mAh — `8500 ÷ (4.9536 + 0.1278 + 0.6141) = 1492.4`. Its table also lists 1487–1492 and 1422–1427 days for the EU868 and US915/AS923 rows.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget; the load is an 8500 mAh Li-SOCl₂ ER26500 + SPC1520 pack rated 130 mA continuous and 2 A for 1 s. Measurement is not free: with four CTs the manual measures 0.109365489 mAh per four-channel uplink against 0.076761064 mAh for a single-channel frame, and it recommends `AT+ENCHANNEL` to switch off channels with no CT. `AT+MOD=2` continuous sampling is explicitly called “high power consumption” and may need external supply. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Each CT clamps around **one insulated live conductor** — the split-core jaw must close and latch; a CT around both live and neutral reads near zero because the fields cancel. Keep the 100 cm lead away from inverters and VFDs, and fit the enclosure outside the breaker panel. 55.8 dB of free-space margin disappears through a steel panel door: test RSSI at the installed position. The manual prints no IP rating and shows a pressure-balance valve in §1.6.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+MOD=2` continuous sampling is the largest drain — §5 quotes about **10 months** at a 1-minute sample and 5-minute uplink and **12 months** at 20-minute uplinks for four active channels. `AT+ENCHANNEL` switching off unused CTs is the simplest saving; `AT+ATDC` bounds how often an alarm may repeat (default 20 min); `AT+RESOLUTION=1` lengthens frames; `AT+TOTALCURRENT` adds 17 bytes to every FPort 2 frame. A short TDC increases airtime linearly, and the manual notes the LS variant can run from an external 3.3 V adapter.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino CS01-LB 4-channel current sensor converter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ pack, and stay below the 130 mA continuous and 2 A one-second limits. Replace only with the specified ER26500 + SPC1520 pack, keep polarity correct and reseat the gasket. Never open a CT jaw while it is around a live conductor, keep the split-core clamps away from bare busbars, and do not open the enclosure in wet conditions.

### Deployment scenarios

#### Office or breaker-panel load monitoring with four 100 A clamps

Fit one SCT013G-D-100 per live conductor, leave `AT+PROPORTION=100` and `AT+RESOLUTION=0`, set `AT+ENCHANNEL=1,1,1,1`, keep the 20-minute TDC and map `Current1_A`–`Current4_A` plus the alarm byte into your dashboard. §4.1 describes this office use case; the screenshot there shows four current tiles, battery and RSSI.

**What to verify**: FPort 5 reports model `0x33` and firmware; each channel reads the clamp’s real load against a clamp meter; alarm flags set and clear when a load crosses `AT+CALARM`; RSSI stays well above the sensitivity floor through the panel door.

#### Mixed 100 A, 300 A and 600 A clamps on one node

Because `AT+PROPORTION` rescales every channel, either put equal CT ratings on one node or leave proportion at 100 and multiply per channel in the decoder as FAQ 7.2 does (`×3` for SCT024-300, `×6` for SCT036-600). Use `AT+RESOLUTION=1` only if the 3-byte-per-channel payload is accepted by your decoder.

**What to verify**: every channel agrees with a clamp meter at a known load after scaling; the decoder length matches the resolution setting; the server data rate can carry the longer frame.

#### Production-line runtime and energy accounting

Enable accumulation with `AT+TOTALCURRENT=2,20` (sample every 20 s, clear after each TDC frame) and read `curtotal1_mA_min`–`curtotal4_mA_min` from the 28-byte FPort 2 frame; multiply by the supply voltage for a watt-hour estimate. For fast transients use `AT+MOD=2,60,5` (five one-minute groups on FPort 7).

**What to verify**: totals increase roughly linearly with load, reset on the TDC boundary in mode 2, and the FPort 7 burst fits the data rate the server grants.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino CS01-LB 4-channel current sensor converter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                            | Likely cause                                                                                 | Fix                                                                                                                                                                                                   |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One channel reads 0 A although a CT is fitted      | CT not latched, wrong socket, or channel disabled                                            | Close the jaw until it clicks, check the four plugs, read `AT+ENCHANNEL=?`                                                                                                                            |
| All currents 3× or 6× low, or 3× high after a swap | A 300 A or 600 A clamp on the default ratio, or `AT+PROPORTION=300` left set with a 100 A CT | Set `AT+PROPORTION` to 100, 300 or 600, or scale per channel in the decoder (FAQ 7.2)                                                                                                                 |
| Currents inaccurate or offset on a new unit        | v1.0 firmware without the one-time calibration reset                                         | Send `AT+CCAL=0,0,0,0` (§2.6.1)                                                                                                                                                                       |
| Reading near zero with load present                | CT around both live and neutral, or jaw not closed                                           | Clamp **one** conductor only and latch the jaw                                                                                                                                                        |
| A few tens of mA with nothing on                   | Documented no-load noise of a split-core CT                                                  | Treat readings below 0.1 A as noise; smaller CT plus `AT+RESOLUTION=1` (FAQ 7.6/7.7)                                                                                                                  |
| FPort 2 is 28 bytes, or longer after a setting     | Accumulation on (v1.3.1), or `AT+RESOLUTION=1` with 3 bytes per current                      | Update the decoder, or set `AT+TOTALCURRENT=0,0` / `0E 00`                                                                                                                                            |
| FPort 7 frames lost or never arrive                | 42-byte burst; node picks a lower DR and “may reduce transmission distance”                  | Shorten `bb`, widen interval, check gateway DR and RSSI                                                                                                                                               |
| Alarm never fires                                  | `AT+MOD=2`, wrong units (A on v1.0 vs mA on v1.1), or `AT+ATDC` window                       | Use `AT+MOD=1`, check units by firmware, wait the 20-minute repeat floor                                                                                                                              |
| Accumulation stays 0                               | `AT+TOTALCURRENT` off, `AT+MOD=2`, or interval set to 1 s                                    | Enable `AT+TOTALCURRENT=1,20`, use `AT+MOD=1`, never set `b=1`                                                                                                                                        |
| FPort 3 poll returns 11 zero bytes                 | Empty window, or datalog not enabled                                                         | Set `AT+PNACKMD=1` with `SYNCMOD=1`, widen the `31` window                                                                                                                                            |
| Interval is 30 s although the manual says 20 min   | `AT+TDC=?` prints 30000 ms against a 20-minute default                                       | Read `AT+TDC=?` back and pick the value you actually want                                                                                                                                             |
| No uplink and no gateway traffic                   | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                   |
| Join Requests visible but no Join Accept           | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                     | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                  |
| Joined, but no sensor payload                      | Wrong FPort filter, decoder not attached, or device still in a configuration mode            | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x33`, firmware `0x0100` = v1.0.0, band, sub-band and battery (`0x0C60` = 3168 mV) |
| Payload decodes to zero or impossible values       | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode        | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                 |
| Battery reading falls quickly                      | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell     | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                    |
| Downlink never arrives                             | Server queued it outside a Class A window, wrong port or malformed payload                   | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                       |
| Reading is plausible but drifts                    | Probe contamination, wrong calibration medium, cable damage or sensor ageing                 | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                              |
| Configuration lost after reboot                    | Command not saved, wrong downlink format, or firmware update reset defaults                  | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                     |
| Water ingress or condensation                      | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                  | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                         |
| Device will not respond to ACT                     | Battery protection (LS), depleted battery, or button gesture not held long enough            | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                    |

### References and validation

This page was written from the Dragino Documentation Center article **CS01-LB** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/cs01-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino CS01-LB 4-channel current sensor converter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* `AT+TDC=?` answers 30000 ms = 30 s (§3.3.1) while §2.1 and the §5 battery figures use a 20-minute default.
* The §1.3 clamp photos do not match the table: the blue SCT013G label reads “25A:50mA class:1” against 100 A / 50 mA ±1 %, and the other two photos show different bodies.
* The interrupt-bit prose (`0x0C&0x80>>15`, `0x0C&0x40>>14`) masks byte 0 although the flag and level are bits 15 and 14 of the 16-bit battery word.
* The `AT+INTMOD` table labels mode 2 “(Disable Interrupt)” while the text defines 2 as falling edge and 0 as disabled.
* `AT+CALARM` downlink `0x0B` is printed three ways (17 bytes, 9 bytes, 9 bytes plus a `01`/`02` selector), and the same 9-byte example is 20 A on v1.0 and 20 000 mA on v1.1.
* §4.2 says the alarm should trigger “when current reaches 0.1 \[A]” but sets channel 4 at 100 mA, channels 1–3 at 0, and enables only channel 4.
* `AT+MOD=2,60,5,0` is shown with four parameters while the heading documents three; the fourth is described as LS-only.
* FPort 7 masks battery with `0x3FFFF` where FPort 2 and FPort 5 use `0x3FFF`.
* The FPort 3 poll timestamps are printed as “23/05/24 03:30:41” and “03:33:00”, but the hex values are 2024-02-03 01:30:00 and 02:30:00 UTC; FPort 3 also stores only three of the four currents.
* §2.2 calls the uplinking device “CB01-LB”, §2.4.2 says to press ACT for 5 s while §1.6 defines activation as longer than 3 s, and §9 leaves the CS01-LS size and weight blank while later sections refer to CS01-LB/LS; no IP rating is printed.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino TS01 tilt sensor](dragino-ts01-tilting-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [Dragino WSC2 water-level sensor](dragino-wsc2-weather-station-transmitter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
