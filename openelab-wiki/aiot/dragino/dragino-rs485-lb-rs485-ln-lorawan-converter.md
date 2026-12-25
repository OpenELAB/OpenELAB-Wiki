---
description: >-
  Dragino RS485-LB/LS, RS485-LN and RS485-BL LoRaWAN RS485/UART converter guide:
  AT+COMMAND and AT+DATACUT polling rules, FPort 2 and FPort 5 payload decoding,
  Modbus worked examples, datalog, report-on
keywords:
  - Dragino RS485-LB
  - Dragino RS485-LN
  - Dragino RS485-BL
  - RS485 to LoRaWAN converter
  - RS485-LB payload decoder
  - RS485-LN FPort 2
  - RS485-LB AT+COMMAND
  - AT+DATACUT
  - Dragino Modbus LoRaWAN
  - RS485-LB datalog
  - RS485-LB battery life
  - RS485-LN Class C
  - RS485-BL ER26500
  - RS485W-LB 12V output
  - Dragino RS485 converter troubleshooting
---

# Dragino RS485-LB/LS, RS485-LN and RS485-BL LoRaWAN RS485 Converters: Specs, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the three LoRaWAN RS485/UART converters in the Dragino end-node range: the battery or solar **RS485-LB/LS** (with its 12 V **RS485W** variants and the 19000 mAh **RS485-LB2**), the mains **RS485-LN** and the older **RS485-BL**. Order codes are `RS485-LB-XX-YY` and `RS485-LS-XX-YY`, where `YY` = `12` (M12 gland) or `16` (M16 hole) and `XX` is the band (EU868, US915, AU915, AS923, IN865, KR920, CN470, EU433); the mains unit is `RS485-LN-XXX` with a band code only. The cellular **RS485-CB, RS485-CB2, RS485-NB, RS485-NB2, RS485-CS** and **RS485W-CS** are different products with their own manuals and are excluded here.
{% endhint %}

### What the Dragino RS485-LB/LS, RS485-LN and RS485-BL is — and what it is not

The Dragino RS485-LB/LS, RS485-LN and RS485-BL are **RS485/UART-to-LoRaWAN converters**. They are not sensors: there is no sensing element inside the box. On every sampling cycle the node sends one to fifteen user-defined byte strings out of its RS485 (or TTL) port, waits for the slave to answer, slices the reply with byte-position rules and packs the values into a LoRaWAN uplink. Dragino calls the three commands that define that behaviour `AT+COMMANDx` (what to send), `AT+DATACUTx` (which bytes of the reply to keep) and `AT+DATAUP` (how to assemble the uplink); `AT+MBFUN=1` is a one-click shortcut that auto-detects Modbus function codes 01–04 for standard register reads.

The three sub-families answer the same configuration question with a different power answer. The **RS485-LB/LS** is the battery or solar field unit: an IP67 enclosure, 8500 mAh Li-SOCl₂ (19000 mAh in the LB2), Bluetooth 5.1 for configuration, wireless OTA and a controllable 3.3 V and 5 V sensor supply. The **RS485-LN** is the mains unit: 7–24 V DC input, Class C by default so a server can talk to it at any time, no BLE, no battery, and an interrupt pin added in hardware v1.2. The **RS485-BL** is the older battery board: an ER26500 cell with an SPC1520 supercapacitor, Class A by default, a 500 mA 5 V sampling ceiling, and — important at first power-up — it **ships with the power jumper open**.

What the family is **not**: not a gateway, not a Modbus-to-LoRaWAN bridge with a fixed register map (you supply the command bytes), not a data logger with a local display, and not cellular. The workbook also lists **RS485-CB, -CB2, -NB, -NB2, -CS** and **RS485W-CS**, which are NB-IoT/LTE-M siblings excluded from this page. The **RS485W** variants are the same firmware and pinout plus a 12 V rail for the water-quality probes on the WQS-LB page.

### Variant, probe and order-code matrix

| Order code                                            | Power source                       | Radio and class                              | Notable hardware                                             | Notes for ordering                                                     |
| ----------------------------------------------------- | ---------------------------------- | -------------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `RS485-LB-XX-YY`                                      | 8500 mAh Li-SOCl₂                  | 1.0.3, Class A, BLE 5.1, OTA                 | 3.3 V + 5 V outputs, RS485, TTL, I²C, 1-Wire, interrupt      | The standard battery unit; `YY` is the gland: `12` = M12, `16` = M16   |
| `RS485-LS-XX-YY`                                      | Solar panel + 3000 mAh Li-ion      | Same firmware, Class A                       | Same board, solar enclosure                                  | No LED while battery protection is active — expose the panel to light  |
| `RS485-LB2-XX-YY`                                     | 19000 mAh Li-SOCl₂                 | Same firmware, Class A                       | Larger cell, LB2 enclosure drawing                           | Battery-capacity variant; check the enclosure dimensions differ        |
| `RS485W-LB-XX-YY` / `RS485W-LS-XX-YY`                 | 8500 mAh Li-SOCl₂ / solar + Li-ion | Same firmware, Class A                       | Adds a 12 V output from the internal 5 V rail (\~130 mA max) | For 12 V probes; the 12 V rail shares the `AT+5VT` timer               |
| `RS485-LN-XXX`                                        | 7–24 V DC mains, no cell           | 1.0.3, **Class C by default** (A selectable) | RS485 only, interrupt pin from hardware v1.2, no BLE         | `XXX` is the band only — the order list has **no** M12/M16 hole option |
| `RS485-BL-XXX`                                        | ER26500 + SPC1520 pack             | 1.0.3, **Class A by default** (C selectable) | RS485, TTL, I²C, 1-Wire, interrupt; 5 V sampling ≤ 500 mA    | **Ships powered off** — move the power jumper before anything else     |
| `RS485-CB`, `-CB2`, `-NB`, `-NB2`, `-CS`, `RS485W-CS` | cellular                           | NB-IoT/LTE-M                                 | —                                                            | **Not covered here** — different manuals, different payloads           |

Band codes `XX`: EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865, RU864, KZ865. The datasheet also lists MA869 and the status decoder recognises AS923-1 to AS923-4. Band is **firmware**, not a switch: flashing the wrong image is the usual cause of a node that "will not join". Dragino documents RS485-LN and RS485-BL on their own pages rather than as options — treat the three as one software family but three different hardware purchases.

### Official specifications

| Parameter             | RS485-LB / LS (and W, LB2)                                                              | RS485-LN                                                | RS485-BL                                                      |
| --------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| LoRaWAN               | 1.0.3 Class A, OTAA                                                                     | 1.0.3 Class A & C, **default Class C**, OTAA            | 1.0.3 Class A & C, **default Class A**, OTAA                  |
| Frequency             | 862–1020 MHz (Band 1)                                                                   | 862–1020 MHz (Band 1) + 410–528 MHz (Band 2)            | 862–1020 MHz (Band 1) + 410–528 MHz (Band 2)                  |
| Transmit power        | +22 dBm constant                                                                        | +20 dBm, +14 dBm high-efficiency PA                     | +20 dBm                                                       |
| Receiver sensitivity  | −139 dBm                                                                                | −148 dBm (168 dB budget, IIP3 −12.5 dBm)                | −148 dBm (168 dB budget, IIP3 −12.5 dBm)                      |
| Supply                | 2.5–3.6 V internal cell; LS solar + Li-ion                                              | 7–24 V DC input (VIN+, VIN−)                            | Internal 8500 mAh Li-SOCl₂ pack (ER26500 + SPC1520)           |
| Consumption           | Sleep 5 µA @3.3 V; TX 125 mA @20 dBm, 82 mA @14 dBm                                     | Idle 32 mA @12 V; TX 65 mA @12 V                        | Idle 6 µA @3.3 V; TX 130 mA @3.3 V; 5 V sampling ≤ 500 mA     |
| Operating temperature | −40 to +85 °C                                                                           | Not stated on the LN page                               | −40 to +65 °C                                                 |
| Enclosure             | IP67                                                                                    | Not rated on the LN page                                | IP67                                                          |
| Field interfaces      | 1×RS485, 1×UART 3.3/5 V, 1×interrupt/digital in, 1×I²C, 1×1-Wire                        | RS485; interrupt from hardware v1.2                     | RS485, TTL 3.3/5 V, I²C, 1-Wire, interrupt                    |
| Sensor supply         | Controllable +3.3 V and +5 V; RS485W adds 12 V from 5 V, \~130 mA                       | None switched (supply comes from the DC input)          | Controllable 5 V, max 500 mA sampling                         |
| Polling capacity      | Up to 32 RS485 slaves on the bus; up to 15 pre-programmed commands per uplink           | Same rule set; 15 commands                              | Up to 32 slaves; up to 16 pre-programmed commands             |
| Extras                | Report-on-change (v1.1.1+), batch acquisition (v1.3.2+), datalog (v1.3.0+), `AT+RXMODE` | Listening mode (v1.4), downlink ack on FPort 200 (v1.4) | Datalog-lineage firmware; `AT+EXT` SHT31 / counting / DS18B20 |

The consumption figures **exclude the RS485 sensor**. Dragino says so explicitly on the LN page and it is true for all three: the 5 V or 12 V rail, the transceiver and the slave's own idle current must be added by the designer.

### Specifications the manual does not publish

The manuals leave several decision-critical values unstated. There is **no battery-life table** for the LB/LS or BL: the page links a separate "Battery Info & Power Consumption Analyze" document and a calculator rather than quoting years. There is **no enclosure IP rating on the RS485-LN page**, even though the LB/LS and BL state IP67, so do not assume the mains unit is weatherproof without written confirmation; the LN page also omits its operating temperature. There is **no flash capacity in bytes** for the datalog: the manual gives "3072 groups", the group cost per record length (1 group ≤10 bytes, 2 groups 11–25, 3 groups 26–40, 4 groups 41–55) and a 55-byte per-entry cap, from which capacity in days has to be worked out. There is **no current budget for the 3.3 V/5 V rails**, so measure the sensor against the 130 mA cell limit (2 A boost for 1 s) on the LB/LS and the 500 mA sampling ceiling on the BL. No solar yield or MTBF is given, and there is no error-code table for a failed Modbus CRC: the diagnostics are the LEDs and `AT+CFGDEV`.

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 23 RS485 rows across IoT-Shop, Antratek and EXP-Tech. Only the LoRaWAN sub-family is shown; cellular rows are listed separately below. Antratek prices are shown with and without VAT; EXP-Tech and IoT-Shop publish one figure and no VAT normalisation is applied.

| Retailer | SKU in the workbook          | Price as collected                       | Official reading                  | Assessment                                                                                                  |
| -------- | ---------------------------- | ---------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| EXP-Tech | `RS485-LB-EU868-12`          | €39.10                                   | RS485-LB, EU868, M12 gland        | Lowest RS485-LB row in the workbook                                                                         |
| EXP-Tech | `RS485-LB-EU868-16`          | €39.10                                   | RS485-LB, EU868, M16 hole         | Same price as the M12 option — choose by gland, not cost                                                    |
| Antratek | `RS485-LB-EU868-12` / `-16`  | €53.49 incl. / €44.95 excl. VAT          | RS485-LB, EU868                   | Consistent; net figure €5.85 above EXP-Tech                                                                 |
| EXP-Tech | `RS485-LS-EU868-12` / `-16`  | €46.00                                   | RS485-LS solar, EU868             | Solar variant; packing is larger (145 × 110 × 50 mm)                                                        |
| EXP-Tech | `RS485W-LB-EU868-12` / `-16` | €43.60 (the -16 listed as `EXP-R51-397`) | RS485W-LB with 12 V output, EU868 | The 12 V rail is why you would pick this for water-quality probes; the internal code hides the model string |
| Antratek | `RS485-W-LB` / `RS485-W-LS`  | €53.49 / €59.44 incl.                    | RS485W-LB / RS485W-LS             | Priced as the standard part; confirm the W on the invoice                                                   |
| Antratek | `RS485-BL-EU868-12`          | €53.49 incl. / €44.95 excl. VAT          | RS485-BL, EU868, M12              | Older board; Class A default, 500 mA 5 V sampling                                                           |
| Antratek | `RS485-LN` (no band code)    | €58.25 incl. / €48.95 excl. VAT          | RS485-LN mains converter          | **Band not stated in the workbook row** — confirm on the invoice                                            |
| IoT-Shop | `DG-RS485-LN-M12-868`        | €46.29                                   | RS485-LN, EU868                   | IoT-Shop adds an `M12` label the official order code does not define — check what is in the box             |

Excluded from this page: `RS485-CB` (Antratek €77.29/€64.95), `RS485-CB2` (€89.19/€74.95), `RS485-CS` (IoT-Shop `DG-RS485-CS-GE` €89.13 and Antratek €83.24/€69.95), `RS485-NB` (€63.01/€52.95), `RS485-NB2` (€74.91/€62.95) and `RS485W-CS` (€95.14/€79.95) are **NB-IoT/LTE-M** products. The WSS-22 to WSS-27 rows in the same workbook are RS485 probes for the WQS/WSC2 pages, not converters.

### The official illustrations: what each figure shows

![Dragino RS485-LB/LS RS485 and UART to LoRaWAN converter](https://wiki.dragino.com/assets/images/image-20240103144153-3-c2a82a174c836e2af9aa35ff052530d9.png)

_The RS485-LB/LS enclosure: an IP67 battery or solar housing with the antenna gland on top, a cable gland for the RS485 pair and the status LED and ACT button on the lid. The same housing carries the RS485-LB (8500 mAh), RS485-LB2 (19000 mAh) and the solar RS485-LS. Source: Dragino RS485-LB/LS §1.1._

![RS485-LB pin definitions](https://wiki.dragino.com/assets/images/image-20250218100147-1-b0060c08ff10ccaae1d366f7517e39c8.jpeg)

_The RS485-LB board layout: RS485 A/B terminals, the 3.3 V and 5 V controllable outputs, the TTL TX/RX pins and the SW2 jumper that sets the external UART level. Compare this drawing with the RS485W-LB layout before wiring a 12 V probe. Source: Dragino RS485-LB/LS §1.8.1._

![RS485W-LB pin definitions with the added 12 V output](https://wiki.dragino.com/assets/images/image-20250424133629-2-8a76d438bd7c6f2cb71d86823a70a0aa.jpeg)

_The RS485W-LB board adds a 12 V output derived from the internal 5 V rail. It is switched by the same `AT+5VT` timer as the 5 V pin and is limited to roughly 130 mA, which is the constraint when choosing a water-quality probe. Source: Dragino RS485-LB/LS §1.8.2._

![Dragino RS485 Configure Tool screenshot](https://wiki.dragino.com/assets/images/image-20231127144411-1-bfe793d5b1d3b9686fdb948a59c814fe.png)

_The RS485 Configure Tool is the manufacturer's recommended way to build the command list: it writes `AT+COMMANDx`, `AT+DATACUTx` and `AT+PAYVER`, then shows the bytes the node will send. The same settings can be written by AT command over BLE or UART, or by the `AF`/`AB`/`AE`/`A8` downlinks. Source: Dragino RS485-LB/LS §2.6.1._

![Compose the uplink payload with AT+DATAUP](https://wiki.dragino.com/assets/images/1653272787040-634-676f74c95de9555ed442dd56ed005e73.png)

_How the returned bytes become the LoRaWAN frame: the battery and interrupt word, the payload-version byte set by `AT+PAYVER`, then the sliced values produced by `AT+DATACUTx` in command order. Source: Dragino RS485-LB/LS §2.6.2.4._

![Uplink payload examples for the RS485-LB](https://wiki.dragino.com/assets/images/1653272901032-107-928d0ecf96536d68a2640880552bccc1.png)

_Worked uplink payloads as the manual prints them. Note the US915 warning beside the table: the maximum bytes per frame depend on the data rate, which is why the manual can only show the payloads a given server and DR allowed. Source: Dragino RS485-LB/LS §2.6.2.4._

### Package contents, packing and the ACT button

Packing differs by sub-family and is quoted exactly as the three manuals print it.

| Model                | In the box                                       | Package size / weight                                           |
| -------------------- | ------------------------------------------------ | --------------------------------------------------------------- |
| RS485-LB / RS485W-LB | Converter ×1, stick antenna ×1, program cable ×1 | 145 × 80 × 50 mm, 225 g                                         |
| RS485-LS / RS485W-LS | Converter ×1, stick antenna ×1, program cable ×1 | 145 × 110 × 50 mm, 285 g                                        |
| RS485-LN             | Converter ×1, stick antenna ×1, program cable ×1 | 130 × 100 × 35 mm, 250 g                                        |
| RS485-BL             | Converter ×1, stick antenna ×1, program cable ×1 | Device 13.5 × 7 × 3 cm / 105 g; package 14.5 × 8 × 5 cm / 170 g |

No RS485 sensor, no SIM, no power supply and no wall bracket is listed in any of the three boxes: the sensor is the other half of the purchase. The LB/LS also includes a **2-pin jumper for the SW2 UART-level selection** (not itemised in the packing list) that must be moved to match the external sensor's logic level.

**Buttons and LEDs.** The LB/LS has one ACT button: a 1–3 s press sends an uplink and wakes BLE, a press longer than 3 s activates the device (green fast blink ×5, three seconds of OTA mode, then the OTAA join, solid green 5 s when joined) and five presses put it into deep sleep (red solid 5 s). BLE stays open for 60 s. The **RS485-LN** has ACT (≥1 s sends an uplink), RST and PRO (firmware upload) plus PWR and SYS LEDs: green fast blink ×5 at power-on means joining, solid green 5 s means joined, blue blink per uplink, green blink per downlink. The **RS485-BL** has no LED table and no BLE: move the internal jumper to power it, and the RST button reboots it. That jumper is the commonest reason a brand-new RS485-BL appears dead.

### Uplink payload: bytes, sentinels and worked decodes

Three payload shapes share one family manual. Read the sub-family before you decode.

**FPort 5 — device status (RS485-LB/LS).** Send downlink `26 01`; the node answers on FPort 5 with 7 bytes:

| Offset | Bytes | Field          | Decode                                                                                                                                                                                                              |
| ------ | ----- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1     | Sensor model   | `0x30` for RS485-LB/LS                                                                                                                                                                                              |
| 1–2    | 2     | Firmware       | `0x0100` = v1.0.0; the decoder prints `(b1 & 0x0F).(b2>>4).(b2 & 0x0F)`                                                                                                                                             |
| 3      | 1     | Frequency band | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1 to -3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 (decoder also `0x0F` AS923-4) |
| 4      | 1     | Sub-band       | `0x00`–`0x08` on US915/AU915, `0x0B`–`0x0C` on CN470, `0x00` elsewhere; `0xFF` prints as `NULL`                                                                                                                     |
| 5–6    | 2     | Battery        | Millivolts: `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                                                  |

Worked status frame: `30 01 00 01 00 0B 45` → RS485-LB, v1.0.0, EU868, sub-band `0x00`, 2.885 V.

**FPort 2 — the measurement frame.** The first bytes are fixed, the rest is whatever `AT+DATACUTx` kept:

| Sub-family  | Bytes 0–1                                                                          | Byte 2                             | From byte 3                     |
| ----------- | ---------------------------------------------------------------------------------- | ---------------------------------- | ------------------------------- |
| RS485-LB/LS | Battery mV (15 bits) with the interrupt flag in **bit 15** of the same 16-bit word | `PAYLOAD_VER` (set by `AT+PAYVER`) | RETURN1 + RETURN2 + … as sliced |
| RS485-LN    | **No battery word** — the frame starts at the payload version                      | `PAYLOAD_VER`                      | RETURN1 + RETURN2 + …           |
| RS485-BL    | Battery mV (15 bits) + interrupt flag in bit 15                                    | `PAYLOAD_VER`                      | RETURN1 + RETURN2 + …           |

Worked LB/LS decode, `0B 45 01 08 21`:

* `0x0B45 = 2885 mV`, bit 15 clear → normal (not interrupt) uplink. The manual's interrupt example is `8B 49`: `0x8B49 >> 15 & 1 = 1` and the battery field is `0x0B49 = 2889 mV`.
* `PAYLOAD_VER = 0x01` — the decoder for this payload version knows the sensor is a distance meter returning millimetres.
* `0x0821 = 2081 mm` — the sliced value the manual uses in its own datalog example.

Worked LN decode, `01 08 21` → PAYVER 1, then the same 2081 mm value; there is no battery field, which is the trap when reusing the LB decoder. Worked BL decode, `0B 45 01 …` → the BL decoder reads `BatV = ((b0<<8 | b1) & 0x7FFF)/1000 = 2.885`, `EXTI_Trigger = (b0 & 0x80) ? "TRUE" : "FALSE"`, `Pay_ver = b2`.

**FPort 3 — segmented follow-on frames.** With `AT+DATAUP=1` each sliced value is sent in its own uplink; with `AT+DATAUP=2` the external-sensor block (SHT31, counting, DS18B20 added by `AT+EXT`) is sent separately from the RS485 return. The FPort 3 layout is `PAYLOAD COUNT` + `PAYLOAD#` + the data; the `AT+DATAUP=1,Timeout` form spaces these frames by a configurable number of seconds (`AD 01 00 00 14` = 20 s).

**Datalog reply.** After the poll downlink `31 <start:4> <end:4> <interval:1>` the node answers one frame per stored record: `Unix timestamp (4 B) | payload length (1 B) | battery mV (2 B) | PAYLOAD_VER (1 B) | sensor bytes`. From the manual's table, `67E264BA 05 0CA8 01 0821` is 2025-03-25 08:09:30, 5 bytes, 3240 mV, PAYVER 1, 2081 mm. Each group holds at most 55 bytes; longer readings are truncated in the log.

**Report on change (v1.1.1+).** With `AT+ROC` enabled the node only uplinks when a returned value changes beyond the threshold; the payload keeps the FPort 2 prefix, so the decoder does not change — only the timing does.

### Configuration: AT commands and downlinks

Every setting can be written three ways: the Dragino RS485 Configure Tool (recommended by the manual because it builds the command list for you), AT commands over BLE or the UART, or a LoRaWAN downlink. The downlink type codes below are the LB/LS numbering; the LN and BL share most of them but always check the version note next to each command.

| Task                                           | AT command                                                                     | Downlink                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------- |
| Send interval                                  | `AT+TDC=<ms>`                                                                  | `01` + 3 bytes                                          |
| Uplink type: RS485/Modbus or TTL               | `AT+MOD=1` (RS485) / `2` (TTL)                                                 | `0A aa`                                                 |
| Debug / configure the slave only (not sampled) | `AT+CFGDEV=xx xx …,m` (≤40 bytes, m=1 adds CRC-16/MODBUS)                      | `A8 MM NN XX… YY`                                       |
| Payload version byte                           | `AT+PAYVER=n`                                                                  | `AE nn`                                                 |
| Sampling command 1–15                          | `AT+COMMANDx=xx xx …,m`                                                        | `AF MM NN LL XX… YY` (NN: 0 no CRC, 1 CRC, 2 = DATACUT) |
| Slice rule for the reply                       | `AT+DATACUTx=a,b,c` (a = reply length, b = 1 byte or 2 sections, c = position) | `AF MM 02 LL …`                                         |
| Auto Modbus read (fc 01–04)                    | `AT+MBFUN=1` / `0`                                                             | —                                                       |
| Uplink assembly                                | `AT+DATAUP=0/1/2` (optional timeout)                                           | `AD 00` / `AD 01` / `AD 02` / `AD 01 00 00 14`          |
| 3.3 V / 5 V output duration                    | `AT+3V3T=<ms>`, `AT+5VT=<ms>`                                                  | `07 01 …` (5 V), `07 02 …` (3.3 V), `07 03/04` on/off   |
| External SHT31 / counting / DS18B20            | `AT+EXT=a,b,c`                                                                 | `0B aa bb cc`                                           |
| Report on change                               | `AT+ROC=…`                                                                     | see ROC section                                         |
| Interrupt mode                                 | `AT+INTMOD=…`                                                                  | `06` + 3 bytes                                          |
| Listen on the bus (LN, v1.4)                   | `AT+RXMODE=1,10` / `2,500` / `0,0`                                             | `A6 aa bb cc`                                           |
| Status query                                   | —                                                                              | `26 01` → FPort 5                                       |
| Datalog poll                                   | —                                                                              | `31 <start:4> <end:4> <interval:1>`                     |

**The rule set in one paragraph.** `AT+COMMAND1=01 03 00 00 00 02,1` sends a Modbus read of two holding registers at address 1 with the CRC appended. `AT+DATACUT1=09,1,3` then says "the reply is 9 bytes, grab one byte at position 3" (or `AT+DATACUT1=09,2,3+4` for two sections, up to three sections). `AT+DATAUP=0` puts every sliced value in a single uplink; `1` splits each into its own; `2` keeps the external module separate. `AT+SEARCHx` is the optional variant that first finds a byte pattern and then slices relative to it.

**Datalog and time.** `AT+SYNCMOD=1` (default) makes the node send `DeviceTimeReq` after join and the server must answer with `DeviceTimeAns`. `AT+PNACKMD=1` enables the datalog: uplinks are sent confirmed, a missing ACK stores the record, and on the next ACK the node replays stored records at 10 s intervals. Set the clock by hand with `AT+TIMESTAMP=<unix>` or downlink `30 <unix>`.

**RS485-LN specifics (v1.4+).** Every accepted downlink returns an acknowledgement on **FPort 200**: first byte `01` success or `00` failure, the rest echoes the downlink. `AT+RXMODE` turns the LN into a bus sniffer: mode 1 sends an uplink after N bytes have been seen from another master, mode 2 captures a timed window (up to 65535 ms) from the first character.

### Downloads and technical documents

| Resource                                       | Link                                                                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| RS485-LB / RS485-LN / RS485-BL decoder folders | https://github.com/dragino/dragino-end-node-decoder/tree/main/RS485-LB (also `/RS485-LN`, `/RS485-BL`) |
| Full decoder repository                        | https://github.com/dragino/dragino-end-node-decoder                                                    |
| RS485-LB/LS manual                             | https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/rs485-lb/                   |
| RS485-LN manual                                | https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/rs485-ln/                   |
| RS485-BL manual                                | https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/rs485-bl/                   |
| Firmware images and flash loader               | https://www.dragino.com/downloads/                                                                     |
| Dragino support                                | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                                   |

Firmware images are band-specific. The LB/LS page also publishes a change log with the report-on-change (v1.1.1), datalog (v1.3.0) and batch acquisition (v1.3.2) versions; flashing is done over BLE OTA on the LB/LS and over the program cable with the flash loader on the LN and BL.

### Frequently asked questions

**Can one RS485-LB read more than one sensor?** Yes. Up to 32 RS485 devices can sit on the bus and the node pre-programs up to 15 commands per sampling cycle (`AT+COMMAND1` … `AT+COMMAND15`, each with its own `AT+DATACUTx`). Other slaves can be polled on demand with the `A8` downlink.

**What happens if the reply is longer than a LoRaWAN frame?** The manual's FAQ says the server shows "payload not provided" because the payload exceeded the data-rate limit. Shorten the slice with `AT+DATACUTx`, enable `AT+DATAUP=1` to split the values, or raise the data rate (`AT+ADR=0` then `AT+DR=3`).

**Which payload decoder do I load?** The one in the folder for your sub-family: `RS485-LB`, `RS485-LN` or `RS485-BL`. The LB decoder expects a battery word and the LN does not; a generic decoder reads the LN's payload-version byte as battery.

**Do I need `AT+PAYVER`?** It writes the third byte of the FPort 2 frame and lets your server pick between sensor decoders. Set it to match the decoder you attach; changing it changes the frame, so change both together.

**Can I connect an RS232 device?** Not directly: the port is differential RS485. Dragino's FAQ points to an RS485↔RS232 converter in between, and the same answer applies to the LN.

### Step-by-step: register and commission on a LoRaWAN network server

the Dragino RS485-LB/LS, RS485-LN and RS485-BL is a family of LoRaWAN 1.0.3 RS485/UART-to-LoRaWAN converters that execute user-defined Modbus or TTL command lists and pack the returned bytes into a LoRaWAN uplink. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a the Dragino RS485-LB/LS, RS485-LN and RS485-BL the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm on the battery-powered RS485-LB/LS and +20 dBm on the mains RS485-LN and the RS485-BL; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `rs485-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. All three sub-families join with OTAA. The RS485-LB/LS is Class A only. The RS485-LN ships as **Class C** by default (Class A is selectable) and the RS485-BL ships as **Class A** by default (Class C is selectable). On TTN choose LoRaWAN 1.0.3 and the matching frequency plan; select Class C only where the server and gateway really schedule Class C downlinks, because a Class C device keeps its receiver open between uplinks.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/RS485-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

On this family the measurement frame is **FPort 2** (2-byte battery and interrupt word on the LB/LS and BL, then the payload-version byte, then the bytes your command list returned), the device-status frame is **FPort 5** on the RS485-LB/LS and answers downlink `26 01`, segmented follow-on frames from `AT+DATAUP=1` or `2` go out on **FPort 3**, and the RS485-LN from v1.4 answers every accepted downlink with a short acknowledgement on **FPort 200**. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes on the battery-powered RS485-LB/LS (the manual's datalog example calls 20 minutes the default TDC), set with `AT+TDC` or downlink `01` plus three bytes; the RS485-LN and RS485-BL ship at the firmware default and change the same way. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The battery-powered RS485-LB is specified with an **8500 mAh Li-SOCl₂** cell (the RS485-LB2 carries 19000 mAh, and the RS485-LS replaces the primary cell with a solar panel and a 3000 mAh Li-ion cell). Published consumption is **5 µA** in sleep at 3.3 V and **125 mA** at +20 dBm transmit (82 mA at +14 dBm). Assume one uplink every 20 minutes — 72 cycles a day — and 0.3 s of transmit airtime per cycle, ignoring the receive windows:

`5 µA × 24 h = 0.12 mAh/day` of sleep charge.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` of transmit charge.

The first-order total is `0.87 mAh/day`, which divides into 8500 mAh as roughly `9,770 days`, or about `26.8 years`. That number is **a floor, not a forecast**: it ignores the energy spent powering the RS485 sensor, the 5 V boost converter, the transceiver, the join attempts, the ACK wait of the datalog feature and self-discharge. A 5 V probe drawing 20 mA for 2 s per cycle is `20 mA × 2 s × 72 ÷ 3600 = 0.8 mAh/day` on its own — doubling the radio's consumption. Measure the sensor, add it to the 5 µA sleep figure, then derate for cold and for the end-of-life knee of a Li-SOCl₂ cell.

The **RS485-LN** is fed from **7–24 V DC**; the manual quotes **32 mA at 12 V idle** and **65 mA at 12 V at 20 dBm transmit**. Idle alone is `32 mA × 12 V = 0.384 W`, which is `9.2 Wh/day` or about `3.4 kWh a year`; adding 21.6 s of transmit a day at `0.78 W` contributes only about `0.005 kWh` a year. Size the supply for the idle current plus the RS485 sensor, not for the transmit burst.

The **RS485-BL** uses the ER26500 + SPC1520 pack the manual names and quotes **6 µA** idle at 3.3 V and **130 mA** at 20 dBm, with a 5 V sampling current of up to 500 mA. The same 72-cycle arithmetic gives `0.144 + 0.78 = 0.92 mAh/day` against an 8500 mAh pack, but the 500 mA sampling ceiling is the number that constrains the design: a sensor that needs 500 mA for a second per poll cannot be run from a 6 µA-sleep device without a supercapacitor — which is exactly what the SPC1520 in the pack is for.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm on the battery-powered RS485-LB/LS and +20 dBm on the mains RS485-LN and the RS485-BL maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The +22 dBm figure is the RS485-LB/LS maximum; the RS485-LN and RS485-BL are +20 dBm parts with a 168 dB budget (20 dBm − (−148 dBm)), and the 2 dB difference matters at the edge of coverage. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Tick the budget against the power variant you actually order. The RS485-LN and RS485-BL quote −148 dBm sensitivity and +20 dBm output, a 168 dB arithmetic budget and 7 dB more than the LB/LS figure used above; their radios have an IIP3 of −12.5 dBm, so dense 868 MHz interference in a plant is a more realistic limit than the sensitivity number. The LB/LS is a 862–1020 MHz Band 1 radio only; the LN and BL also quote Band 2 (410–528 MHz).

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

For the RS485 family the airtime question is a payload-length question. Every byte returned from the RS485 bus must fit in one LoRaWAN frame at the data rate the server selects: the manual reproduces the regional limit table (for example 11 bytes at US915 DR0, 53 bytes at US915 DR3) and its FAQ points operators at `AT+ADR=0` plus `AT+DR=3` when a reply is cut short. A Modbus register read returning 20 bytes per device, polled from four devices, is 80 bytes before the battery and payload-version bytes — longer than any single frame at the lower data rates. That is what `AT+DATACUT` (keep only the bytes that matter), `AT+DATAUP=1` (split into several uplinks) and the FPort 3 frames are for.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the the Dragino RS485-LB/LS, RS485-LN and RS485-BL; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The RS485-LB/LS and RS485-BL contain a non-rechargeable Li-SOCl₂ cell (or, on the LS, a Li-ion cell behind a solar charge controller). Do not attempt to recharge the primary cell, do not fit an alkaline or rechargeable substitute in a sealed IP67 enclosure, and do not short the pack. The RS485-LN has no cell: its maintenance item is the 7–24 V supply. On the LS, a unit that has tripped battery protection will not answer a button press; expose the panel to light and let the cell recover before diagnosing a radio fault.

### Deployment scenarios

#### Industrial Modbus energy meter on a monthly read

The commonest deployment: one or more Modbus RTU energy meters on the bus, read with `AT+COMMANDx` (function 03) and sliced with `AT+DATACUTx`. Use the RS485-LN when a 12/24 V supply is available and the server may want to poll on demand (Class C); use the RS485-LB when the meter sits in a cabinet without mains. A 20-minute to 1-hour interval with a short slice (4 bytes of energy plus the battery word) is normal.

#### Water-quality probe behind an RS485W-LB

The RS485W-LB exists for the 12 V probes on the WQS-LB page (pH, EC, ORP, DO, turbidity). The 12 V rail comes from the 5 V regulator, is switched by `AT+5VT` (a dwell long enough for the probe to wake is essential) and is limited to about 130 mA. Probe start-up current dominates the battery budget, so measure one cycle with a current probe before promising a life figure. With mains present the RS485-LN plus the same probe is the lower-risk design.

#### Datalog for a link that drops every evening

Enable `SYNCMOD=1` and `PNACKMD=1`, let the server answer `DeviceTimeReq`, and the node stores every unacknowledged reading with a Unix timestamp — up to 3072 groups (3072 readings of ≤10 bytes, 1536 of 11–25 bytes, 1024 of 26–40 bytes, 768 of 41–55 bytes). After the link recovers, poll with `31 <start> <end> <interval>` and the node replays the window; clear the log with `A3 01`. At the 20-minute default a 20-byte reading fills the log in roughly 21 days.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for the Dragino RS485-LB/LS, RS485-LN and RS485-BL. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                                         | Likely cause                                                                                                  | Fix                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The node joins but the server shows "payload not provided" or a truncated frame | The reply plus prefixes exceeds the maximum payload for the data rate                                         | Shorten with `AT+DATACUTx`, use `AT+DATAUP=1`, or set `AT+ADR=0` and `AT+DR=3` as the FAQ describes                                                                                                                                     |
| The sensor never answers; the payload is all `FF` or empty                      | Wrong baud/parity, missing CRC (`m=1`), wrong slave address, or A/B reversed                                  | Echo the command with `AT+CFGDEV` and watch the bus with a PC serial tool; check `AT+BAUDR`, `AT+PARITY`, `AT+STOPBIT`; see FAQ 6.4                                                                                                     |
| `AT+COMMANDx` seems to be ignored                                               | `AT+MBFUN=1` has lower priority than `AT+DATACUT`; a leftover DATACUT overrides the auto Modbus read          | Clear it (`AT+DATACUTx=0,0,0`) or set `AT+MBFUN=0` and define the command explicitly                                                                                                                                                    |
| 5 V or 12 V sensor browns out or resets                                         | The rail is powered only for the `AT+5VT` dwell and is limited to \~130 mA on the W variant, 500 mA on the BL | Increase `AT+5VT` (max 65,535 ms before v1.4.0 / 65,000 ms from v1.4.0 / 180,000 ms from v1.4.4) and check inrush                                                                                                                       |
| A brand-new RS485-BL is completely dead                                         | It ships powered off with the power jumper open                                                               | Move the jumper, then check battery voltage > 2.8 V and the RUN/ISP switch in RUN                                                                                                                                                       |
| The RS485-LN does not answer a downlink                                         | It must be Class C on the server and joined; the ack arrives on FPort 200 from firmware v1.4                  | Confirm the device class is C, check the FPort 200 first byte, and remember A8-type commands send no response                                                                                                                           |
| Datalog poll returns nothing or 1970 timestamps                                 | `PNACKMD`/`SYNCMOD` not enabled, no `DeviceTimeAns` from the server, or an empty window                       | Enable both, confirm the server supports v1.0.3 MAC time, set the clock with `AT+TIMESTAMP`, widen the window                                                                                                                           |
| Interrupt uplink never arrives                                                  | Input not wired between 3V3\_out and GPIO\_EXTI, or `AT+INTMOD` not set                                       | Wire the dry contact as §2.6.4 shows and confirm bit 15 of the FPort 2 word is set                                                                                                                                                      |
| No uplink and no gateway traffic                                                | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                                 | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                     |
| Join Requests visible but no Join Accept                                        | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                                      | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                    |
| Joined, but no sensor payload                                                   | Wrong FPort filter, decoder not attached, or device still in a configuration mode                             | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send downlink `26 01` and confirm the FPort 5 status frame shows sensor model `0x30`, the firmware version, the band, the sub-band and the battery voltage |
| Payload decodes to zero or impossible values                                    | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                         | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                   |
| Battery reading falls quickly                                                   | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell                      | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                      |
| Downlink never arrives                                                          | Server queued it outside a Class A window, wrong port or malformed payload                                    | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                         |
| Reading is plausible but drifts                                                 | Probe contamination, wrong calibration medium, cable damage or sensor ageing                                  | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                |
| Configuration lost after reboot                                                 | Command not saved, wrong downlink format, or firmware update reset defaults                                   | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                       |
| Water ingress or condensation                                                   | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                                   | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                           |
| Device will not respond to ACT                                                  | Battery protection (LS), depleted battery, or button gesture not held long enough                             | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                      |

### References and validation

This page was written from the Dragino Documentation Center article **RS485-LB/LS, RS485-LN and RS485-BL (Dragino Documentation Center)** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/rs485-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No the Dragino RS485-LB/LS, RS485-LN and RS485-BL was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Five source details need handling. **The radio figures differ by sub-family**: the RS485-LB/LS page states +22 dBm and −139 dBm (161 dB), while the RS485-LN and RS485-BL pages state +20 dBm and −148 dBm (168 dB); this page quotes each sub-family separately. **The RS485-LN order code has no hole option**: the LB/LS family is ordered as `RS485-LB-XX-YY` with `YY` = 12 or 16, whereas the LN and BL lists stop at the band code. **Class differs by model**: the LN is Class C by default and the BL and LB/LS are Class A, yet all three pages carry a generic "Class A & Class C" feature bullet — read the default from the operation-mode section. **The LB/LS battery word does not exist on the LN**: the LN uplink is one PAYVER byte followed by the returns, so an LB decoder mis-reads an LN frame; the LN manual nevertheless keeps the LB sentence "below is the decoder for the first 3 bytes". Finally the **`AT+5VT` maximum changed twice** (65,535 ms before v1.4.0, 65,000 ms from v1.4.0, 180,000 ms from v1.4.4), and the RS485W 12 V rail shares that control with a \~130 mA ceiling.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WQS-LB water quality transmitter](dragino-wqs-lb-water-quality-transmitter.md) · [Dragino PS-LB/LS probe-pressure sensors](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino DDS ultrasonic distance sensors](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
