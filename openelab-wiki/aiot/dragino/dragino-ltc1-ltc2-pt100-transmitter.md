---
description: >-
  Dragino LTC1/LTC2-LB/LS PT100 LoRaWAN temperature transmitter guide: FPort 2,
  5, 7 and 8 payload decoding, FPort 3 datalog polling, AT commands and
  downlinks, probe codes, alarm thresholds, PT100 resi
keywords:
  - Dragino LTC1
  - Dragino LTC2
  - LTC1-LB
  - LTC2-LB
  - LTC1-LS
  - LTC2-LS
  - PT100 LoRaWAN transmitter
  - PT100 temperature transmitter
  - LTC2 payload decoder
  - LTC2 datalog
  - LTC1 AT commands
  - DR-SI probe
  - DR-HT probe
  - LTC2 FPort 3
  - PT100 resistance decoding
---

# Dragino LTC1/LTC2-LB/LS PT100 LoRaWAN Temperature Transmitter: FPorts, Datalog and AT Commands

{% hint style="info" %}
**Exact model naming.** This page covers the **Dragino LTC1-LB/LS and LTC2-LB/LS LoRaWAN PT100 temperature transmitters**, published as one manual: _LTC1/LTC2-LB/LS (PT100 Converter)_. **LTC1 = one PT100 channel, LTC2 = two.** Order codes are `LTC1-LB-XX`, `LTC2-LB-XX`, `LTC1-LS-XX` and `LTC2-LS-XX`, where `XX` is the band (`EU868`, `US915`, `AU915`, `AS923`, `KR920`, `IN865`, `CN470`, `EU433`), `LB` is the 8500 mAh Li-SOCl₂ battery version and `LS` is the solar-panel version with a 3000 mAh Li-ion cell. **No probe is in the box** — §7 states that the part number does not include the temperature sensor — so the PT100 probe is ordered separately as `DR-SI`, `DR-LT`, `DR-HT`, `DR-UHT`, `DR-FSA` or `DR-FT`. Not this family: the cellular **LTC2-CB / LTC2-CS / LTC2-FS** (NB-IoT, LTE-M), the older **LTC2-NA** article, and the look-alike thermocouple **TC01-LB**.
{% endhint %}

### What the LTC1/LTC2-LB/LS is — and what it is not

The LTC1/LTC2-LB/LS is Dragino's **industrial LoRaWAN 1.0.3 Class A temperature transmitter**. It reads a **3-wire PT100** resistance thermometer through a 24-bit ADC — one ADC on the LTC1, two independent ADCs on the LTC2 — converts the resistance into a temperature and uplinks it. OTAA keys are pre-loaded: the node joins when activated and repeats on a **20-minute default interval** (`AT+TDC=?` answers 1200000 ms). Configuration runs over **BLE 5.1**, a **UART AT console** at 9600 baud or LoRaWAN downlinks, and firmware updates over the air. It also carries a **datalog** of up to 3328 records, a per-channel **temperature alarm** with four thresholds, and the usual Dragino ACT button and LED set.

The decisive point is that **the node has no sensing element of its own**. Everything it reports comes from the probe on the cable, so the manual specifies the probes rather than the transmitter: every probe in §1.10 is **Class A, ±0.6 °C**, and no accuracy, resolution or conversion-time figure is printed for the transmitter itself. The probe is a separate order line — §7 says the part number excludes the temperature sensor — so budget for it and treat its range and mounting as the limits of the measurement. Dragino's four listed applications (logistics, food management, cold chain, industrial monitoring) are exactly the jobs where a stainless probe sits in a fridge, oven, tank or pipe.

It is **not** a thermocouple converter (TC01-LB), not an ambient logger (LHT65N, S31), not the legacy LTC2-NA and not a gateway; it has no display, no relay and no humidity channel.

### Variant, probe and order-code matrix

| Order code   | Channels  | Radio / battery                                                 | Notes                                               |
| ------------ | --------- | --------------------------------------------------------------- | --------------------------------------------------- |
| `LTC1-LB-XX` | 1 × PT100 | LoRaWAN 1.0.3 Class A, 8500 mAh Li-SOCl₂                        | One 24-bit ADC; channel 2 always reports 0.0        |
| `LTC2-LB-XX` | 2 × PT100 | LoRaWAN 1.0.3 Class A, 8500 mAh Li-SOCl₂                        | Two 24-bit ADCs; the probe set most retailers stock |
| `LTC1-LS-XX` | 1 × PT100 | LoRaWAN, solar panel + 3000 mAh Li-ion                          | Same payloads and commands; needs light             |
| `LTC2-LS-XX` | 2 × PT100 | LoRaWAN, solar panel + 3000 mAh Li-ion                          | Same payloads and commands; needs light             |
| `XX` band    | —         | `EU868` `US915` `AU915` `AS923` `KR920` `IN865` `CN470` `EU433` | Set by firmware image; not changeable by a downlink |

| Probe code | Mounting | Cable | Range          | Probe size        | Notes                                                                           |
| ---------- | -------- | ----- | -------------- | ----------------- | ------------------------------------------------------------------------------- |
| `DR-SI`    | Insert   | 2 m   | −60 to 200 °C  | φ5 × 30 mm        | "Standard IP68 probe", general environment                                      |
| `DR-LT`    | Insert   | 2 m   | −196 to 150 °C | φ5 × 30 mm        | Low-temperature version; the manual names vaccine transport                     |
| `DR-HT`    | Insert   | 3 m   | −70 to 450 °C  | φ4.5 × 30 mm      | High-temperature version                                                        |
| `DR-UHT`   | Insert   | 3 m   | −40 to 600 °C  | φ6 × 50 mm        | Ultra-high-temperature version; in the §1.10 table, absent from §7's probe list |
| `DR-FSA`   | Insert   | 2 m   | −40 to 260 °C  | φ4 × 150 mm       | Food-safety probe; silicone cable and handle rated to 200 °C                    |
| `DR-FT`    | Attached | 2 m   | −60 to 200 °C  | 3.6 × 7.5 × 20 mm | Flat type, fixed to a surface                                                   |

All six probes are PT100 Class A with ±0.6 °C precision. The manual's §1.10 table describes each bundle as "LTC1/LTC2-LB/LS with 1 × … probe", while §7 sells the transmitter without a probe — both readings are correct: the probe is a separately orderable option, and the bundle description is what a complete measuring point looks like. The product page is filed under `ltc1-ltc1n-ltc2-lb-ls` and the decoder repository also has an `LTC1N-LB&LTC2N-LB` folder, so read the label before flashing firmware.

### Official specifications

| Parameter                        | Official value from the reviewed Dragino manual                                                                                                                               |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN                          | 1.0.3, Class A, OTAA; default uplink interval 20 minutes                                                                                                                      |
| Regional bands                   | Order codes: AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470; the status list adds KZ865, RU864, AS923-1 to -3 and MA869                                               |
| Frequency range and output       | 862–1020 MHz; max +22 dBm constant RF output; RX sensitivity down to −139 dBm                                                                                                 |
| Channels                         | LTC1: max 1 temperature channel (one 24-bit ADC); LTC2: max 2 temperature channels (two 24-bit ADCs)                                                                          |
| Probe support                    | 3-wire PT100; Class A probes, ±0.6 °C; probe ranges −196 to 600 °C depending on model                                                                                         |
| Alarm                            | Per-channel temperature alarm: `AT+WMOD` enables it, `AT+ARTEMP` sets four thresholds (manual example −200 to 800 °C), `AT+CITEMP` sets the check interval (default 1 minute) |
| Datalog                          | Up to 3328 records; FPort 3 poll replies; storage time = TDC × 3328                                                                                                           |
| Configuration                    | BLE v5.1, AT commands over UART, LoRaWAN downlinks; wireless OTA update                                                                                                       |
| Supply and operating temperature | Built-in battery, 2.5–3.6 V; −40 to +85 °C                                                                                                                                    |
| Battery (LB)                     | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520 pack), non-rechargeable; self-discharge <1 %/year at 25 °C; 130 mA max continuous, 2 A boost for 1 s                                     |
| Battery (LS)                     | Solar panel plus 3000 mAh rechargeable Li-ion battery                                                                                                                         |
| Power consumption                | Sleep 5 µA at 3.3 V; TX 125 mA at 20 dBm, 82 mA at 14 dBm                                                                                                                     |
| Packing data                     | §8 prints the carton and weight labels with no values filled in                                                                                                               |

### Specifications the manual does not publish

| Item                                | Status in the reviewed Dragino documentation                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Enclosure ingress protection        | Only the `DR-SI` probe is called "IP68"; no IP number is printed for the transmitter enclosure or for the other probes    |
| Device dimensions and weight        | §8 has the fields but no numbers                                                                                          |
| Stated battery life                 | §1.1 says "designed for long-term use up to several years"; no years, uplink count or curve is given                      |
| Transmitter accuracy and resolution | No node-level accuracy, temperature resolution or sampling-time figure; only the Class A ±0.6 °C probe precision          |
| Alarm-flag bit positions            | §2.3.2 prints masks only for 0x01, 0x02 and 0x40; TEMP1H, TEMP1L, TEMP2H and TEMP2L are named without their bit positions |
| AT console password                 | "The AT+PIN on the box label"; the FAQ screenshot shows 123456 but no factory default is printed                          |

### Retailer claims versus the official manual

The 18 December 2026 workbook holds 17 LTC-family rows for IoT-Shop, Antratek and EXP-Tech — three LoRaWAN nodes, eleven PT100 probes and three other LTC2 models. Antratek prices are shown with and without VAT; no currency conversion is applied.

| Retailer | SKU in the workbook | Price as collected              | Official reading                                        | Assessment                                                                 |
| -------- | ------------------- | ------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------- |
| Antratek | `DR-SI`             | €14.28 incl. / €12.00 excl. VAT | DR-SI standard IP68 probe, 2 m                          | Lowest net price for the standard probe                                    |
| EXP-Tech | `DR-SI`             | €12.68 excl. VAT                | DR-SI                                                   | €0.68 above Antratek net                                                   |
| IoT-Shop | `DG-DR-SI`          | €15.35                          | "Standard Probe for LTC2-LB"                            | Same probe, titled for the LTC2-LB only, highest price                     |
| Antratek | `DR-HT`             | €14.28 incl. / €12.00 excl. VAT | DR-HT probe, 3 m, −70 to 450 °C                         | Cheapest DR-HT net                                                         |
| EXP-Tech | `DR-HT`             | €12.68 excl. VAT                | DR-HT                                                   | Same pattern as the DR-SI: EXP-Tech within €0.68                           |
| Antratek | `DR-LT`             | €16.66 incl. / €14.00 excl. VAT | DR-LT probe, −196 to 150 °C                             | The only DR-LT row that states the probe code                              |
| IoT-Shop | no SKU printed      | €17.73                          | "DR-LT Low-Temperature Probe for LTC2"                  | Highest DR-LT price                                                        |
| EXP-Tech | `R51371`            | €13.84 excl. VAT                | DR-LT probe described as "low temperature, for LTC2-LB" | Cheapest DR-LT; `R51371` is EXP-Tech's own code, not a Dragino part number |
| EXP-Tech | `EXP-R51-373`       | €15.76 excl. VAT                | DR-FSA food-safety probe, −40 to 260 °C                 | Cheapest DR-FSA; again an EXP-Tech internal code                           |
| IoT-Shop | `DG-DR-FSA`         | €21.30                          | DR-FSA food-safety probe                                | €5.54 above EXP-Tech for the same probe                                    |
| EXP-Tech | `DR-FT`             | €12.68 excl. VAT                | DR-FT flat-type probe                                   | Cheapest flat probe                                                        |
| Antratek | no SKU printed      | €34.51 incl. / €29.00 excl. VAT | "Ultra High Temperature Probe", DR-UHT −40 to 600 °C    | The only DR-UHT row; DR-UHT is missing from §7's probe-option list         |
| Antratek | `LTC1-LS-EU868`     | €67.77 incl. / €56.95 excl. VAT | LTC1-LS, one channel, solar                             | The only LTC1 row in the workbook                                          |
| Antratek | `LTC2-LB-EU868`     | €65.39 incl. / €54.95 excl. VAT | LTC2-LB, two channels                                   | €5.35 net above EXP-Tech                                                   |
| EXP-Tech | `LTC2-LB-EU868`     | €49.60 excl. VAT                | LTC2-LB, two channels                                   | Cheapest LTC2-LB row                                                       |

Not in the table: the three non-LoRaWAN rows — IoT-Shop `DG-LTC2-CS` (€86.75, cellular; its documentation link points at the NB-IoT LTC1/LTC2-CB article), `DG-LTC2-FS` (€71.28, NB-IoT) and `DG-LTC2-NA` (€55.81, the older LTC2 article). **No node row includes a probe**, so a working measuring point costs the node plus a DR-series probe, and no LTC2-LS, non-EU band or LTC1-LB row exists in the price set.

### The official illustrations: what each figure shows

![Dragino LTC1 and LTC2 PT100 LoRaWAN temperature transmitters in LB and LS versions with probes](https://wiki.dragino.com/assets/images/1756447178653-126-b09efe2f4b9c81e0d30fd679bcb45bfb.png)

_The LTC1 (one probe, top) and LTC2 (two probes, bottom) with their PT100 probes, each shown in the LB enclosure with its product label and in the LS solar-panel housing. Source: Dragino LTC1/LTC2-LB/LS §1.1._

![Dragino DR-SI standard IP68 PT100 probe for the LTC1 and LTC2](https://wiki.dragino.com/assets/images/image-20240905135914-8-855cf38500bf1ed99f9a17ea458fd4be.png)

_The DR-SI standard probe from the §1.10 variant table: braided stainless cable, 2 m, φ5 × 30 mm stainless tip, Class A, −60 to 200 °C, tagged `LTC2-SI` in the manual's photo. Source: Dragino LTC1/LTC2-LB/LS §1.10._

![TTN v3 live data for an LTC2-LB on FPort 2](https://wiki.dragino.com/assets/images/image-20240907151447-12-e652d0fdf3a5d0339d27b5a31ff54a4f.png)

_The TTN v3 live-data view for an LTC2-LB: the 11-byte FPort 2 frame is decoded into `BatV`, `Data_time`, `Interrupt_flag`, `Interrupt_level`, the four alarm flags, `Temp_Channel1` and `Temp_Channel2`. Source: Dragino LTC1/LTC2-LB/LS §2.3.2._

![TTN v3 example of the FPort 5 device status frame after downlink 0x26 01](https://wiki.dragino.com/assets/images/1756191364692-918-ed2eff7e1e06d2cd5b9e644a6dfce5d1.png)

_The device status exchange: the `26 01` downlink on FPort 1 is answered on FPort 5 with battery, firmware version, frequency band and sub-band; the same log shows an FPort 2 uplink carrying `LCT1_button` and `Node_type`. Source: Dragino LTC1/LTC2-LB/LS §2.3.1._

![TTN v3 example of an FPort 3 datalog reply to the 0x31 poll command](https://wiki.dragino.com/assets/images/image-20240907161952-18-cc2e93edc0fa2bd6a63abbbcea1ce829.png)

_The datalog reply: after the `31 66 DB FF CC 66 DC 00 F8 0A` poll on FPort 1, the LTC2-LB answers on FPort 3 with the decoded `DATALOG` array of timestamped channel readings. Source: Dragino LTC1/LTC2-LB/LS §2.4.5._

![Serial console session with the LTC2-LB at 9600 baud after entering the AT password](https://wiki.dragino.com/assets/images/image-20240907172040-19-0f277b13440b8c4a174cc662d7611f02.png)

_The UART console in a serial terminal at 9600 baud: password entry, `ATZ`, then the boot banner reporting the LTC2 sensor, image version, LoRaWAN stack and frequency band. Source: Dragino LTC1/LTC2-LB/LS §6.1._

### Package contents, packing and the ACT button

The packing list is one line: **LTC1/LTC2-LB or LTC1/LTC2-LS LoRaWAN Temperature Transmitter × 1** — and, by §7, **no probe**. §8 prints the device size, device weight, package size and weight labels but leaves every value blank, so carton data must come from the shipping label. Check that the band in the order code matches the gateway and that the label says LTC1 or LTC2: the two are identical in appearance and differ only in the number of probe connectors.

| ACT action         | What the manual says happens     | What to expect                                                                                                                       |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1–3 s press        | Send an uplink if already joined | Blue LED blinks once; the BLE module becomes active for configuration                                                                |
| Hold more than 3 s | Activate the device              | Green LED fast-blinks five times, the node spends 3 s in OTA mode and then joins; green LED is solid for 5 s after a successful join |
| Five presses       | Deactivate the device            | Red LED solid for 5 s; the node returns to deep sleep                                                                                |

Shipping state is deep sleep, "sensor doesn't have any LoRaWAN activate". BLE is offered only after a button press, after an activation or at power-on and reset, and shuts down after 60 seconds without a connection. On the LTC1 sampling module — the small unit on the probe cable — one press takes a sample and uplinks it at once; with `AT+LTCLED=1,1` its green LED flashes for 500 ms while sampling and its blue LED stays on for 2 s on a server ACK, while `AT+LTCLED=0,0` silences both (LTC1-LB only, since v1.3.0). On the LS version a dead-looking button usually means the Li-ion cell has entered protection: expose the panel to direct sunlight.

### Uplink payload: FPort 2, continuous sampling on FPort 7 and 8, and the FPort 5 status frame

**MOD=1, the default (general acquisition mode), 11 bytes on FPort 2:**

| Offset | Length  | Field                                           | Decode                                                                                                                                                                                                                                     |
| ------ | ------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0–1    | 2 bytes | BAT                                             | Unsigned 16-bit millivolts; the manual's examples are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV                                                                                                                                            |
| 2      | 1 byte  | Interrupt flag, level, alarm flags, button flag | Bit 0 (0x01) = interrupt uplink, bit 1 (0x02) = interrupt pin level (high when set), bit 6 (0x40) = the packet was triggered by the LTC1 module button (since v1.3.0); TEMP1H, TEMP1L, TEMP2H and TEMP2L alarm flags live in the same byte |
| 3–4    | 2 bytes | Channel 1 temperature                           | Signed 16-bit, divide by 10; `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C                                                                                                                                                                       |
| 5–6    | 2 bytes | Channel 2 temperature                           | Same encoding; always 0.0 on an LTC1, which has no second channel                                                                                                                                                                          |
| 7–10   | 4 bytes | Unix timestamp                                  | `0x66DBFD00` = 1725693184 = 2024-09-07 07:13:04 UTC                                                                                                                                                                                        |

**Sentinel values.** Two codes in either temperature field are diagnostic, not measurements: **−327.6 °C means the PT100 probe is not connected** and **−983 °C means the PT100 converter is not connected**. A decoder should mask both before the value reaches a dashboard. The alarm flags only move when the alarm mode is on: with `AT+WMOD=1`, TEMP1L (and TEMP2L) go true when that channel falls below its lower threshold and TEMP1H (TEMP2H) go true when it rises above the upper threshold.

**Worked decode (manual screenshot, LTC2-LB).** The frame `0C 66 02 00 FB 00 F6 66 DB FD 00` reads: battery `0x0C66` = 3174 mV → 3.174 V; flag byte `0x02` → interrupt flag false, interrupt level high; channel 1 `0x00FB` = 251 → 25.1 °C; channel 2 `0x00F6` = 246 → 24.6 °C; timestamp `0x66DBFD00` = 1725693184 → 2024-09-07 07:13:04 UTC.

**MOD=2 (continuous sampling mode), FPort 7.** `AT+MOD=2,aa,bb` sets the sampling interval `aa` in seconds and the number of groups `bb`; the TDC interval is disabled while the mode is active and the node uplinks only when `bb` groups have been collected. The manual's example `AT+MOD=2,60,5` reads both channels once a minute and, after five groups, sends **22 bytes** on FPort 7: battery (2) plus five 4-byte groups of channel 1 and channel 2, oldest first (`Group1` = the fourth reading back … `Group5` = the latest). Each 4-byte group holds channel 1 then channel 2, so `00F7 00FC` is 24.7 °C and 25.2 °C. The payload is dynamic and carries **up to 60 groups**. Since v1.3.0 a fourth parameter selects one channel only: `AT+MOD=2,60,5,1` or `…,2` sends 2-byte groups (one channel each, up to 120 groups) on **FPort 8**; the same example then totals **12 bytes**. The manual warns that a long payload forces the node to pick a suitable data rate, which "might decrease the transmit distance", and that continuous mode "has high power consumption".

**Status (FPort 5).** A downlink of `0x26 01` makes the node answer on **FPort 5** with a seven-byte frame: sensor model (the manual states **`0x3D`** for this family), a two-byte firmware version (its example `0x01330` means v1.3.0), a band byte (`0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869), a sub-band byte (`0x00`–`0x08` on US915/AU915, `0x0B`–`0x0C` on CN470, "always 0x00" on the other bands) and the battery voltage in millivolts (`0x0CFC` = 3324 mV, `0x0B49` = 2889 mV).

### Datalog: FPort 3 records, timestamps and the 0x31 poll

The datalog exists "to ensure the IoT server can get all sampling data from the sensor even if the LoRaWAN network is down". Each sampling stores one record, **maximum 3328 records**, so the retained history is `TDC × 3328` — about 46 days at the 20-minute default. Two settings enable it: **`SYNCMOD=1`** (default, time sync by LoRaWAN MAC command) and **`PNACKMD=1`** (the datalog switch, factory default 0). The node sends confirmed frames but **does not retransmit** an unacknowledged one: it marks it NONE-ACK, keeps it, and after a later uplink is acknowledged it resends the stored frames at **10-second intervals**.

**Time.** After joining, the node sends the `DeviceTimeReq` MAC command and expects `DeviceTimeAns`; the server must be LoRaWAN 1.0.3 or later (TTN v3, ChirpStack and LORIOT support it, TTN v2 does not and will drop the uplink carrying the request). Without an answer the node falls back to its internal clock and retries every `AT+SYNCTDC` period. The time can also be written directly: `AT+TIMESTAMP=1725693900` or the downlink `30 66 DB FF CC 00` set 2024-09-07 07:25:00 UTC.

**Polling.** Downlink `0x31` + timestamp start (4) + timestamp end (4) + uplink interval (1) asks for every record in the window, at 5–255 s between reply frames. The manual's example `31 66 DB FF CC 66 DC 00 F8 0A` polls 15:25:00 to 15:30:00 (local, UTC+8) at a 10 s interval.

**Record format on FPort 3, 11 bytes per record:** reserved (2) | **channel 2 temperature** (2) | **channel 1 temperature** (2) | interrupt flag and level (1) | Unix timestamp (4). Note the order: on FPort 2 channel 1 comes first, on FPort 3 channel 2 comes first. The manual's example record `0000 00F7 00FC 42 66DBFFD0` decodes as `0x00F7` = 24.7 °C on channel 2, `0x00FC` = 25.2 °C on channel 1, `0x42` → level high (0x02) and flag false (0x01 clear), timestamp `0x66DBFFD0` = 1725693904 → 2024-09-07 07:25:04 UTC. Records per reply follow the data rate: on US915, **DR0 = 1 record** (11 bytes), **DR1 = 4 records** (44 bytes), **DR2 = 11 records**, **DR3 = 22 records**; a poll that finds nothing returns **11 zero bytes**. From the FAQ (§6.7), the Ω resistance of each channel is computed **in the payload decoder**, not in firmware: update the device-profile decoder (v1.2 for firmware v1.2 and above; the v1.0 TTN and ChirpStack v4 variants for v1.0) to receive `Resistance_Channel1` and `Resistance_Channel2` on FPort 2 and `Resistance_DATALOG` on FPort 3 (and FPort 7 on the v1.2 decoder). Values are rounded to three decimals without trailing zeros — 0 °C is reported as 100, not 100.000.

### Configuration: AT commands, downlinks and the serial console

Dragino splits the command set in two: **general commands** shared by every device on the DLWS-005 LoRaWAN stack (join, ADR, region, confirmed mode and so on), documented on the general AT-commands wiki page, and the **LTC-specific commands** below.

| Command        | Function                                                                                           | Downlink format and examples                                                                           |
| -------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `AT+TDC`       | Uplink interval; `AT+TDC=?` shows 1200000 ms (20 min); `AT+TDC=600000` sets 10 min                 | `0x01` + 3 bytes seconds: `0100001E` = 30 s, `0100003C` = 60 s                                         |
| `AT+INTMOD`    | Interrupt mode on the interrupt pin: 0 digital input, 1 both edges, 2 falling, 3 rising; default 2 | `0x06` + 3 bytes: `06000000` off, `06000003` rising edge                                               |
| `AT+WMOD`      | Alarm mode: 0 disabled (default), 1 enabled                                                        | `0xA5`: `A500` off, `A501` on                                                                          |
| `AT+CITEMP`    | Alarm check interval in minutes; default 1                                                         | `0xA6` + 2 bytes: `A6000A` = 10 minutes                                                                |
| `AT+ARTEMP`    | Four alarm thresholds, `low1,high1,low2,high2` in °C                                               | `0xA7` + 8 bytes: `A7FF380320FF380320` = −200, 800, −200, 800; `A7000A0064000A0065` = 10, 100, 10, 101 |
| `AT+PDTA=s,e`  | Print flash pages `s` to `e` over the serial console (max 400 pages)                               | No downlink                                                                                            |
| `AT+PLDTA=n`   | Print the last `n` stored records over serial                                                      | No downlink                                                                                            |
| `AT+CLRDTA`    | Clear the flash record                                                                             | `0xA3`: `A301`                                                                                         |
| `AT+PNACKMD`   | Enable datalog: 0 default, 1 on                                                                    | `0x34`: `3401`                                                                                         |
| `AT+MOD`       | Working mode: 1 general (default), 2 continuous sampling                                           | `0x0A`: `0A01` = MOD 1; `0A02003C05` = MOD 2, 60 s, 5 groups; `0A02003C0501` = channel 1 only          |
| `AT+SYNCMOD`   | Time-zone calibration: enable flag and offset; default 1,0                                         | `0x28` + 2 bytes: `280000` off, `2801FA` = UTC−6, `280106` = UTC+6                                     |
| `AT+SYNCTDC`   | Time-sync interval and unit (0 day, 1 hour); default 12,1                                          | `0x29`: `290C00` = every 12 days, `290C01` = every 12 hours                                            |
| `AT+LTCLED`    | LTC1-LB only (v1.3.0+): green sample flash and blue ACK flash; default 1,0                         | `0x07`: `070100` = 1,0; `070101` = 1,1                                                                 |
| `AT+TIMESTAMP` | Set the clock: `AT+TIMESTAMP=1725693900`                                                           | `0x30` + 4 bytes: `3066DBFFCC00`                                                                       |
| poll           | Read the datalog window                                                                            | `0x31` + start (4) + end (4) + interval (1)                                                            |

**Negative thresholds** use two's complement: −200 °C is 65536 − 200 = 65336 = `0xFF38`, which is why the manual's −200/800 example starts `FF38 0320`. In **working mode 2** the TDC timer stops, `bb` groups accumulate before one uplink, and the batch has to fit the data-rate limit — read the DR before choosing 60 groups.

**The serial console (§6.1).** Connect a USB-to-TTL adapter with **GND↔GND, RXD↔TXD and TXD↔RXD**, open the port at **9600** baud, and note that AT commands are **disabled by default**: enter the password (the `AT+PIN` printed on the box label; the manual's screenshot uses `123456`) followed by `ATZ`. After five minutes without input the console locks again and the password must be re-entered; commands also need a line ending — FAQ 6.4 exists because some terminals do not send ENTER with the Send button. The example banner after `ATZ` reports `LTC2 sensor Detected`, image version v1.0, LoRaWAN stack `DR-LWS-007` and the frequency band.

### Downloads and technical documents

| Document                                    | Link                                                                                                                                                                                                                                                                | What it is for                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Official LTC1/LTC2-LB/LS article            | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/ltc1-ltc2-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/ltc1-ltc2-lb/)                                                                              | The source for every table on this page                               |
| TTN v3 payload decoder folder               | [https://github.com/dragino/dragino-end-node-decoder/tree/main/LTC1-LB%26LTC2-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/LTC1-LB%26LTC2-LB)                                                                                                  | Decoders for firmware v1.0 and v1.2+, including the resistance fields |
| Earlier LTC2 (PT100 converter) article      | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/ltc2/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/ltc2/)                                                                                              | The older LTC2-NA page; different manual, different payload           |
| Firmware and changelog                      | [https://www.dropbox.com/scl/fo/q3w10zxznqvf0bdtdflab/AP\_PngyY1vh2bCjn2nJl67M?rlkey=gxs04he1zbtv0cr37tt5bl2nr\&st=rqy2x03q\&dl=0](https://www.dropbox.com/scl/fo/q3w10zxznqvf0bdtdflab/AP_PngyY1vh2bCjn2nJl67M?rlkey=gxs04he1zbtv0cr37tt5bl2nr\&st=rqy2x03q\&dl=0) | Dragino's firmware folder for this family                             |
| OTA firmware update guide                   | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/)                                                                                                  | The recommended wireless update route                                 |
| UART TTL firmware update guide              | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/)                                                                                                        | The cabled fallback                                                   |
| General AT commands and downlinks           | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/)                                                                                              | The shared command set (`SYNCMOD`, `PNACKMD`, join, ADR)              |
| Battery info and power-consumption analysis | [https://wiki.dragino.com/docs/FAQs/battery-life-calculation/](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/)                                                                                                                                        | Dragino's battery model for LB and LS nodes                           |

### Frequently asked questions

**Which probe should I order?** None is in the box. Order `DR-SI` (2 m, −60 to 200 °C) as the standard choice, `DR-LT` for down to −196 °C, `DR-HT` to 450 °C, `DR-UHT` to 600 °C, `DR-FSA` for food (150 mm silicone handle) or `DR-FT` for a flat mount; all are Class A, ±0.6 °C.

**Why does channel 2 read 0.0 — and what do −327.6 °C and −983 °C mean?** An LTC1 has one 24-bit ADC, so its channel 2 field is always 0.0 °C. On an LTC2 the same field reports −327.6 °C when that channel's PT100 probe is missing and −983 °C when the PT100 converter is missing; both are transport values, so the decoder — not the dashboard — should mask them.

**Can I get the probe resistance in ohms?** Yes — FAQ 6.7 states that the Ω value is computed in the payload decoder, with no firmware change. Install the v1.2 decoder (or the v1.0 TTN / ChirpStack v4 decoder for v1.0 firmware) to gain `Resistance_Channel1`, `Resistance_Channel2` and `Resistance_DATALOG`.

**How does the temperature alarm work?** `AT+WMOD=1` enables it, `AT+ARTEMP=low1,high1,low2,high2` (downlink `0xA7` + 8 bytes) sets the thresholds and `AT+CITEMP` the check interval (minutes, default 1). A crossing sets TEMP1H, TEMP1L, TEMP2H or TEMP2L in the FPort 2 flag byte. It is a reporting flag, not a relay: nothing switches.

**How do I wire a two-wire PT100?** FAQ 6.3: strip the cable end and connect the black wire to the positive terminal and the red wire to the negative terminal, then short-circuit the red and white wires. A custom 3-wire probe follows the same rule (FAQ 6.2).

**The LS unit shows no LED when I press the button.** FAQ 6.5: the Li-ion battery has entered protection. Expose the solar panel to direct sunlight until the cell recovers, then repeat the ACT gesture. The same advice applies after long storage.

### Step-by-step: register and commission on a LoRaWAN network server

LTC1/LTC2-LB/LS is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a LTC1/LTC2-LB/LS the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ltc2-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/LTC1-LB%26LTC2-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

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

Assume an 8500 mAh non-rechargeable Li-SOCl₂ pack (self-discharge <1 %/year at 25 °C, 130 mA maximum continuous current, 2 A boost for 1 s), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states only that the product is "designed for long-term use up to several years" (§1.1), with no years, uplink count or discharge curve attached; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The LTC is a transmitter on a cable: the probe sheath, the gland where the cable enters a tank or oven, and any metal enclosure around the node all add loss, and a closed oven door or steel tank wall can cost tens of decibels. Mount the transmitter outside the hot zone with the probe through the wall, measure the received signal at the intended height before the hole is drilled, and remember that the LS panel needs light while the antenna needs line of sight to the gateway.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the LTC1/LTC2-LB/LS; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Cold-chain van or vaccine fridge on an LTC1-LS

A single PT100 in a fridge or cold box is the LTC1's core job, and the LS variant covers vehicles and remote cabinets where mains power is absent. Thread the probe through the door seal or a gland, keep the solar panel clear of the boxes, and set the alarm thresholds (`AT+WMOD=1`, `AT+ARTEMP`) around the product's allowed band, not the fridge's set point. The alarm is only a flag in the FPort 2 byte — the refrigeration controller keeps its own thermostat — and a van parked indoors for a week will drain the 3000 mAh Li-ion cell.

#### Food-safety probe on an LTC2-LB with a DR-FSA

For a cooking or pasteurising check, the DR-FSA's 150 mm silicone handle lets an operator hold the probe in the product while the transmitter stays outside the oven. Plug the probe in, confirm the reading against a calibrated reference thermometer at working temperature, and use the second channel for a second probe or leave it at 0.0. The manual publishes no transmitter accuracy: the ±0.6 °C figure belongs to the probe, so an uncertainty budget has to rest on that probes specification plus a periodic comparison.

#### ΔT across a heat exchanger with two DR-HT probes

The LTC2's two channels are independent ADCs, so one node can report supply and return temperature on one timestamp — the pair a heat-meter or plant-efficiency calculation needs. Clip both probes to the pipes with good thermal contact and insulation, choose `DR-HT` above 200 °C, and keep the transmitter away from the pipe heat. Both channels travel in the same 11-byte frame, and on FPort 3 the datalog lists channel 2 first, so a custom decoder must not swap them.

#### Backfilling a gap after a LoRaWAN outage

With `PNACKMD=1` and `SYNCMOD=1` the node keeps records it could not deliver and releases them at 10-second intervals once a later uplink is acknowledged. In practice: let the node join, confirm the `DeviceTimeAns` exchange, and poll with `0x31` over the missing window when coverage returns. Stored history is `TDC × 3328` (about 46 days at 20 minutes), but the clock is the weak link — without a time sync the record timestamps follow the internal clock, and the manual's examples mix UTC with UTC+8.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for LTC1/LTC2-LB/LS. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                                | Likely cause                                                                                                              | Fix                                                                                                                                                     |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A channel reads −327.6 °C                                              | That channel's PT100 probe is not connected: plug out, cable cut, or a custom probe wired to the wrong terminals          | Reseat the connector, check continuity and re-wire per FAQ 6.2/6.3 (red and white shorted for a two-wire probe); the sentinel clears on the next sample |
| A channel reads −983 °C                                                | The PT100 converter for that channel is not connected — a converter fault, not a probe fault                              | Swap the probe between channels to confirm, then raise it with Dragino; re-seating the probe will not clear this code                                   |
| Channel 2 is always 0.0 °C                                             | An LTC1 is in use — it has only one 24-bit ADC                                                                            | Treat channel 2 as invalid on an LTC1; on an LTC2 look instead for −327.6 °C, which means the second probe is missing                                   |
| Datalog poll answers with 11 zero bytes, or nothing arrives on FPort 3 | `PNACKMD` is still 0, the window falls outside the 3328 stored records, or the `0x31` frame lacks start, end and interval | Enable `PNACKMD=1`, poll a window inside `TDC × 3328`, and send `31` + start (4) + end (4) + interval (1)                                               |
| No uplink and no gateway traffic                                       | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                             | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                     |
| Join Requests visible but no Join Accept                               | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                                  | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                    |
| Joined, but no sensor payload                                          | Wrong FPort filter, decoder not attached, or device still in a configuration mode                                         | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                                              |
| Payload decodes to zero or impossible values                           | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                                     | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                   |
| Battery reading falls quickly                                          | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                                  | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                      |
| Downlink never arrives                                                 | Server queued it outside a Class A window, wrong port or malformed payload                                                | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                         |
| Reading is plausible but drifts                                        | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                              | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                |
| Configuration lost after reboot                                        | Command not saved, wrong downlink format, or firmware update reset defaults                                               | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                       |
| Water ingress or condensation                                          | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                               | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                           |
| Device will not respond to ACT                                         | Battery protection (LS), depleted battery, or button gesture not held long enough                                         | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                      |

### References and validation

This page was written from the Dragino Documentation Center article **LTC1/LTC2-LB/LS (PT100 Converter)** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/ltc1-ltc2-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No LTC1/LTC2-LB/LS was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Three source inconsistencies are worth knowing. §2.3.1 says the FPort 5 sensor-model byte is `0x3D` for "LTC1/LTC2-LB/LS", yet the TTN screenshot on the same page prints `Node_type: LTC2-LB`; decoders should accept both. In the AT+MOD downlink section, examples 3 and 4 print the identical payload `0A 02 00 3C 05 01` although the text says example 3 selects channel 1 and example 4 channel 2 — the fourth parameter is what picks the channel, so encode `…05 01` for channel 1 and `…05 02` for channel 2 and verify the result on FPort 8. The §2.3.2 byte list names its alarm bits "TEMP2H flag & TEMP1L flag" (a typo for TEMP2L) and never prints their bit positions, so the four alarm flags cannot be decoded from the page alone. §1.3's band list omits KZ865, RU864, MA869 and AS923-1 to -3 that §2.3.1 decodes; §7's probe list omits the DR-UHT that §1.10 and the retailers sell; §8 leaves every packing value blank; and the `AT+INTMOD` table rows are printed on top of one another. The 0x31 example also gives one instant as 15:25 local and 07:25:04 UTC.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino SE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino SPH01 soil pH sensor](dragino-sph01-soil-ph-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino AQS01-L CO₂ sensor](dragino-aqs01-co2-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
