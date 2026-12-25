---
description: >-
  Dragino CPL03-LB and CPL03-LS LoRaWAN pulse and dry-contact sensor guide:
  FPort 2 open/close status, FPort 6 three-channel pulse counts, FPort 7
  interrupts, FPort 8 people counter, FPort 5 status, FPo
keywords:
  - Dragino CPL03
  - CPL03-LB pulse sensor
  - CPL03-LS LoRaWAN
  - Dragino dry contact sensor
  - CPL03 FPort 6 decoder
  - CPL03 pulse counter
  - CPL03 AT commands
  - CPL03 payload decoder
  - LoRaWAN pulse counter
  - CPL03 datalog FPort 3
  - Dragino CPL03 price EU868
  - CPL03 count mode
  - CPL03 alarm timeout
  - LoRaWAN dry contact input
  - Dragino CPL03 troubleshooting
---

# Dragino CPL03-LB and CPL03-LS LoRaWAN Pulse and Dry-Contact Sensors: Counts, Ports and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **CPL03-LB** (8500 mAh Li-SOCl₂) and **CPL03-LS** (solar + 3000 mAh Li-ion) pulse / dry-contact counters, ordered as `CPL03-LB-XX` or `CPL03-LS-XX` where `XX` is the band (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470). The six-wire pigtail is **three dry-contact inputs** (PA8, PA4, PB15, each paired with VDD), not six outputs; only four wires reach the terminal block because the VDD wires are joined inside the device (FAQ 6.5). The NB-IoT/LTE-M siblings **CPL03-CB, CPL03-NB and CPL03-NS** are different radios and are excluded — they cannot join a LoRaWAN gateway. Firmware v1.1.0 added interrupt mode, v1.1.1 Report on Change, v1.1.3 the people-counter mode and v1.1.4 LBT — check the installed version in the FPort 5 status frame before relying on those modes.
{% endhint %}

### What Dragino CPL03-LB/LS pulse and dry-contact sensor is — and what it is not

The CPL03 is a **pulse and dry-contact counter**: a LoRaWAN node with three contact inputs that counts transitions, times how long the contact stayed in its last state, and uploads the totals. It shares the enclosure and the DLWS-005 firmware family of the WL03A leak controller and the DS03A door sensor. `AT+MOD` selects one of four payload formats rather than changing the radio.

**What it reports.** In the default mode (`AT+MOD=1`) the node sends an 11-byte FPort 2 frame every 2 hours — and on every contact change unless `Disalarm` is set — with a flags byte, a 24-bit total pulse count, a 24-bit last duration and a Unix timestamp. `AT+MOD=2` counts three independent inputs (PA8, PA4, PB15) and sends three 24-bit totals on FPort 6, with an optional Report-on-Change byte since v1.1.1. `AT+MOD=3` (v1.1.0) reports input levels and which one triggered on FPort 7; `AT+MOD=4` (v1.1.3) pairs two PIR inputs into a direction counter on FPort 8. FPort 5 status, FPort 4 configuration and FPort 3 stored records complete the picture.

**What it is not.** It is not an Ethernet or M-Bus meter interface, it does not power a 4–20 mA loop, and it does not debounce arbitrary signals beyond the documented edge delay (`AT+TTRMODx` parameter `b`, in milliseconds). It is not a door-sensor kit: the DS03A ships with its magnetic contact, while the CPL03 is a bare three-input counter that expects you to wire the contact — a reed switch, a float switch or a meter’s open-collector output. It is not the NB-IoT `CPL03-CB/NB/NS`, which is a different radio. Nor is it a substitute for a pulse-rated meter: the recommended maximum is 200 Hz on a wet contact and 80 Hz on a dry contact, and the 24-bit counters wrap at 16,777,215.

### Variant, probe and order-code matrix

Two LoRaWAN enclosures and three inputs share the CPL03 firmware.

| Main unit | Power                                 | Order code    | Notes                                                             |
| --------- | ------------------------------------- | ------------- | ----------------------------------------------------------------- |
| CPL03-LB  | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) | `CPL03-LB-XX` | primary battery, up to 5-year claim; external antenna             |
| CPL03-LS  | solar panel + 3000 mAh Li-ion         | `CPL03-LS-XX` | solar, protection circuit; panel on the back, no external antenna |

`XX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470 (§7; §1.2 lists the same eight in another order). The FPort 5 band byte decodes a wider set — adding KZ865, RU864, AS923-1/2/3 and MA869 — than §7 offers as order codes.

| Field input   | Wire pair                       | Pin  | In `AT+MOD=2`                        | In `AT+MOD=1` / `AT+MOD=3`                               |
| ------------- | ------------------------------- | ---- | ------------------------------------ | -------------------------------------------------------- |
| Pulse input 1 | white + black                   | PA8  | Port 1 total pulse                   | the counted contact (MOD 1); interrupt channel 1 (MOD 3) |
| Pulse input 2 | red + yellow                    | PA4  | Port 2 total pulse                   | interrupt channel 2                                      |
| Pulse input 3 | green + orange                  | PB15 | Port 3 total pulse                   | interrupt channel 3                                      |
| Common VDD    | black, yellow and orange joined | VDD  | reference for the three dry contacts | same                                                     |

Three dry contacts need six wires at the sensor end — one signal and one VDD per contact. FAQ 6.5 explains that the three VDD wires are joined inside the device (black, yellow, orange), so one black wire enters the terminal block while the pigtail shows six. No accessory is documented in §7 or §8. A wet contact is possible only with the wiring of FAQ 6.2 — contact GND to CPL03 GND, pulse output to the pulse pin, output below 3.6 V.

### Official specifications

| Parameter             | Official figure                                                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                                          |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; §7 adds no others; status map adds KZ865, RU864, AS923-1/2/3, MA869           |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz                                                                       |
| Supply                | built-in battery, 2.5–3.6 V                                                                                                           |
| Battery               | -LB: 8500 mAh Li-SOCl₂, unchargeable, self-discharge <1 %/year at 25 °C, 130 mA continuous, 2 A for 1 s; -LS: solar + 3000 mAh Li-ion |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                                              |
| Operating temperature | −40…85 °C                                                                                                                             |
| Protection            | IP67                                                                                                                                  |
| Inputs                | 3 dry-contact / pulse inputs on PA8, PA4, PB15, common VDD                                                                            |
| Pulse rate            | wet contact 200 Hz recommended maximum; dry contact 80 Hz recommended maximum                                                         |
| Count range           | 24-bit per input, `0x000000`–`0xFFFFFF` (16,777,215); exceeding it resets the port to 1                                               |
| Default interval      | 2 hours (FPort 4 `0x001C20` = 7200 s)                                                                                                 |
| Uplink ports          | FPort 2 default, FPort 6 pulse, FPort 7 interrupt, FPort 8 people counter, FPort 5 status, FPort 4 configuration, FPort 3 history     |
| Configuration         | BLE v5.1 (recommended), UART TTL, LoRaWAN downlink, AT commands                                                                       |
| Firmware              | wireless OTA or UART TTL; interrupt mode v1.1.0, ROC v1.1.1, people counter v1.1.3, LBT v1.1.4                                        |
| Claimed life          | up to 5 years                                                                                                                         |

The −40…85 °C figure is the node, not a contact. The manual publishes no input electrical limit beyond the 3.6 V wet-contact rule in FAQ 6.2, no wetting current and no hardware de-bounce figure; the pulse-rate ceilings are _recommended_. A bouncing contact counts as multiple pulses unless `AT+TTRMODx` delay filtering is configured.

### Specifications the manual does not publish

The manual gives no **input wetting current or pull-up resistance**, **minimum pulse width**, **contact resistance threshold**, **hardware debounce floor**, **pigtail length or wire gauge**, **cable-gland IP rating**, **packing dimensions or weight** (all printed as blank fields: `Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), **certification list**, or **energy budget per pulse**. It does not say what a `Disalarm`-mode event uplink costs in airtime, whether the inputs are ESD-protected, how `AT+5VT` behaves when the contact is already powered, or what happens when two inputs transition in the same millisecond. With no published pull-up current, a battery spreadsheet can only model the radio.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing                                 | Price                       | What it is                                         |
| -------- | --------------------------------------- | --------------------------- | -------------------------------------------------- |
| EXP-Tech | `CPL03-LB-EU868`                        | €41.10                      | LoRaWAN pulse / dry-contact sensor, 8500 mAh       |
| EXP-Tech | `CPL03-LS-EU868`                        | €46.30                      | LoRaWAN pulse / dry-contact sensor, solar + Li-ion |
| Antratek | `CPL03-LB-EU868`                        | €53.49 incl. / €44.95 excl. | LoRaWAN pulse / dry-contact sensor                 |
| IoT-Shop | “Dragino CPL03 Contact Sensor” (no SKU) | €71.28 incl.                | variant not stated — confirm before ordering       |
| Antratek | `CPL03-CB-GE`                           | €71.34 incl. / €59.95 excl. | cellular, excluded here                            |
| Antratek | `CPL03-CB-1T`                           | €95.14 incl. / €79.95 excl. | cellular + SIM card, excluded here                 |
| Antratek | `CPL03-NB-GE`                           | €59.44 incl. / €49.95 excl. | NB-IoT, excluded here                              |
| Antratek | `CPL03-NS-GE`                           | €65.39 incl. / €54.95 excl. | solar NB-IoT, excluded here                        |
| EXP-Tech | `CPL03-NB-GE`                           | €45.70                      | NB-IoT, excluded here                              |

Only the EXP-Tech and Antratek LB/LS rows are LoRaWAN CPL03 sensors; the CB/NB/NS and EXP-Tech NB rows are cellular and cannot join a LoRaWAN gateway. The IoT-Shop listing has no SKU, so -LB or -LS is unconfirmed and it is the dearest LoRaWAN-eligible price. No `CPL03-LS` row exists at Antratek or IoT-Shop, and there are no multi-band or accessory listings: the reed switch, float switch or meter pulse output is yours to supply.

### The official illustrations: what each figure shows

![CPL03-LB and CPL03-LS pulse and contact sensors](https://wiki.dragino.com/assets/images/image-20240108180055-3-4709f44f5869d6e86093167ccc569125.png)

_CPL03-LB (left, external antenna, 8500 mAh pack) and CPL03-LS (right, solar panel), each with a six-wire pigtail. Source: Dragino CPL03-LB/LS §1.1._

![CPL03-LB board pin labels](https://wiki.dragino.com/assets/images/image-20250401084750-1-83abac86bf59a59f9189825836fead08.jpeg)

_LB board: terminals VDD, +5V, PA4, SCL, SDA, PC13, PB9, PB8, PA8, PB15, GND, plus JP5, ISP, RUN, LED and PA5. Source: Dragino CPL03-LB/LS §1.8._

![CPL03-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250401084816-2-e6e56b78bcb05075557071467f960d2e.jpeg)

_LB drawing: 74 mm mounting pitch, 55.60 mm height, 117.50/127.80 mm length, 40.50 mm width, \~5 mm holes. Source: Dragino CPL03-LB/LS §1.9.1._

![CPL03-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250401084826-3-4ab9c495288c0bf5d4d35d7a71578948.jpeg)

_LS drawing: solar grille on the back, 102 mm body, 78 mm width, 40 mm depth, 169 mm overall. Source: Dragino CPL03-LB/LS §1.9.2._

![CPL03 FPort 5 status decoded in TTN](https://wiki.dragino.com/assets/images/image-20230702165811-1-d048ce9850ae13bbe163f893dfdde792.png)

_TTN FPort 5: BAT 3.696, FIRMWARE\_VERSION 1.0.0, FREQUENCY\_BAND EU868, SENSOR\_MODEL CPL03-LB, SUB\_BAND NULL. Source: Dragino CPL03-LB/LS §2.3.1._

![CPL03 FPort 4 report in TTN](https://wiki.dragino.com/assets/images/image-20230702170310-2-faf3ea53d8548bc3427c3bbacc4a3e24.png)

_The FPort 4 report after `26 02`: TDC 7200 s, DISALARM 0, KEEP\_STATUS 0, KEEP\_TIME 0, ALARM\_TDC 0, TTRIG\_MOD1/2/3 0. Source: Dragino CPL03-LB/LS §2.3.2._

![CPL03 FPort 2 status in TTN](https://wiki.dragino.com/assets/images/image-20230702170355-3-2bffa0258040c5d5bd1d0f75e713a8c1.png)

_FPort 2 frames: ALARM FALSE, CMOD SUM, LAST\_DURATION 36, PIN\_STATUS OPEN/CLOSE, TDC YES/NO, TOTAL\_PULSE 0 and 1, WORKMOD CPL01. Source: Dragino CPL03-LB/LS §2.3.3._

![CPL03 pigtail and pulse ports](https://wiki.dragino.com/assets/images/image-20230810114416-3-b10102f72e3467ae070251bd7424b1a0.png)

_Cable end: Port 1 (PA8) white + black, Port 2 (PA4) red + yellow, Port 3 (PB15) green + orange. Source: Dragino CPL03-LB/LS §2.3.4._

![CPL03 FPort 3 datalog in TTN](https://wiki.dragino.com/assets/images/image-20230712154740-1-4145ec297eb7bcf4f35415fbfd164583.png)

_History after the `31` poll: DATALOG entries \[CPL01,SUM,NO,FALSE,OPEN,0,1,50,2023-07-12 07:14:10] and the later CPL03 records. Source: Dragino CPL03-LB/LS §2.3.6._

![CPL03 pigtail wire labels](https://wiki.dragino.com/assets/images/1773211750120-271-29c93dcfba076c29b2a61ecab7393cbc.png)

_The six wires by pin: PA8 (white + black), PB15 (green + orange), PA4 (red + yellow). Source: Dragino CPL03-LB/LS §6.5._

![CPL03 NPN input on PA8](https://wiki.dragino.com/assets/images/b9c096f5-8f55-412d-a13b-8f52a4bbbe7b-7ba5e83fc17570ac37fe7bfdeede873b.png)

_FAQ 6.6 NPN wiring: collector to PA8, emitter to GND. Source: Dragino CPL03-LB/LS §6.6._

### Package contents, packing and the ACT button

§8 lists: **CPL03-LB or CPL03-LS × 1**. Dimensions and weights are printed as blank fields (`Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), so weigh the parcel yourself if freight matters. No magnet, reed switch, spanner or USB adapter is listed: the six-wire pigtail and sealed gland are already fitted (the LS drawing also shows the two-pin interface and mounting ears); the dry contact is yours to supply.

The ACT button and LEDs follow §1.6. A **1–3 s** press sends an uplink, blinks the blue LED once and opens a 60 s BLE window. Longer than **3 s** activates the node: green fast-blink ×5, 3 s of OTA mode, then OTAA join; solid green for 5 s means joined. **Five presses** deactivates it into deep sleep (red solid 5 s). A dark LS LED may just be a latched protection circuit — expose the solar panel to sunlight first (FAQ 6.4).

### Uplink payload: bytes, sentinels and worked decodes

Each work mode has its own layout: FPort 2 (default open/close), FPort 6 (three pulse counters), FPort 7 (interrupts), FPort 8 (people counter), FPort 5 (status), FPort 4 (configuration) and FPort 3 (stored records). All multi-byte integers are big-endian and all timestamps Unix seconds; a browser decoder may print them in local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x20` (model), bytes 1–2 firmware (for example `01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`) and bytes 5–6 battery in mV. Worked values are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV; the §2.3.1 capture decodes `BAT 3.696, FIRMWARE_VERSION 1.0.0, FREQUENCY_BAND EU868, SENSOR_MODEL CPL03-LB, SUB_BAND NULL`. Sent once after join, then every 12 h, or on request with `26 01`; it carries the LoRaWAN `DeviceTimeReq`.

**FPort 4 — configuration report (11 bytes).** `TDC` (3 bytes, seconds) · `Disalarm` (1) · `Keep status` (1) · `Keep time` (2, seconds) · `Trigger1 mod` PA8 (1) · `Trigger2 mod` PA4 (1) · `Trigger3 mod` PB15 (1) · `Alarm interval` (1, minutes). The factory TDC is `0x001C20` = 7200 s; `Disalarm`, the trigger modes and the alarm interval default to 0. It is sent only after downlink `26 02`; the §2.3.2 capture shows `TDC 7200` with `DISALARM 0, KEEP_STATUS 0, KEEP_TIME 0, ALARM_TDC 0, TTRIG_MOD1/2/3 0`. It is **three bytes longer** than the WL03A FPort 4 report because of the three trigger-mode bytes.

**FPort 2 — real-time open/close status, 11 bytes (default `AT+MOD=1`).** Byte 0: bits 7:6 reserved, **bit 5 count mod** (0 = since factory, 1 = since the previous FPort 2), **bit 4 TDC flag** (1 = scheduled interval packet), **bit 3 work mode** (0 = CPL01-style real-time mode, the CPL03 default; 1 = three-pulse mode), **bit 2 trigger1 mod** (edge that increments), **bit 1 alarm**, **bit 0 status** (0 close, 1 open). Bytes 1–3 total pulse (up to 16,777,215), bytes 4–6 last duration in seconds, bytes 7–10 the Unix timestamp. The §2.3.3 capture decodes `ALARM FALSE, CMOD SUM, LAST_DURATION 36, PIN_STATUS OPEN, TDC NO, TIME 2023-07-02 08:50:58, TOTAL_PULSE 1, TTRIG_MOD 0, WORKMOD CPL01` — the label reads CPL01 because the field is shared with that earlier product, not because the hardware differs.

**FPort 6 — 3× pulse counting mode, 10 bytes (`AT+MOD=2`).** Byte 0 status: bits 7:6 reserved, bit 5 count mod, bit 4 TDC flag, bit 3 work mode, bits 2:0 **calculate flag**. Then `Port1 Total Pulse (PA8)`, `Port2 Total Pulse (PA4)` and `Port3 Total Pulse (PB15)`, three bytes each. Since v1.1.1 a Report-on-Change byte is appended, making 11 bytes: bits 2/1/0 are `PB15_ROC`, `PA4_ROC`, `PA8_ROC`. The per-port maximum is 16,777,215; exceeding it resets the port to 1. The calculate flag is a 0–7 tag (`AT+CALCFLAG`) so a server can apply a different pulse factor per meter class.

**FPort 7 — 3 interrupt mode, 11 bytes (`AT+MOD=3`, since v1.1.0).** Byte 0 packs the three inputs: bit 5 `PB15_Trigger`, bit 4 `PB15_Status`, bit 3 `PA4_Trigger`, bit 2 `PA4_Status`, bit 1 `PA8_Trigger`, bit 0 `PA8_Status`; bytes 1–10 are reserved. The masks are `PA8_Trigger = bytes[0] & 0x02`, `PA8_Status = bytes[0] & 0x01` (0 = low / OPEN, 1 = high / CLOSE), `PA4_Trigger & 0x08`, `PA4_Status & 0x04`, `PB15_Trigger & 0x20`, `PB15_Status & 0x10`. There is **no datalog** in this mode; the inputs are levels, not counts.

**FPort 8 — bi-direction people counter, 11 bytes (`AT+MOD=4`, since v1.1.3).** Byte 0: `count_mod = bytes[0] & 0x20` (0 SUM, 1 PART), `tdc_interval = bytes[0] & 0x10`, `calculate_flag = bytes[0] & 0x07`; bytes 1–3 `pa8topa4_pulse`, bytes 4–6 `pa4topa8_pulse`, bytes 7–10 the timestamp. It needs two PIR sensors along a passage, A on PA8 and B on PA4: a trigger on A then B inside `AT+COUNTDELAY` (default 1000 ms) counts one A→B passage, the reverse one B→A. The inputs are single-channel — if person X triggers A but leaves another way and Y then triggers B, the node miscounts — so trust the mode only for one-at-a-time traffic.

**FPort 3 — historical records (11 bytes each).** The node packs as many entries as the data rate allows: in the US915 example DR0 carries one entry, DR1 four, DR2 eleven and DR3 twenty-two. Poll with `31 <start:4> <end:4> <interval:1>`; the example `31 64 AE 52 C2 64 AE 54 E0 05` returns nine entries — four CPL01-style records from `[CPL01,SUM,NO,FALSE,OPEN,0,1,50,2023-07-12 07:14:10]` to `[CPL01,PART,NO,FALSE,CLOSE,1,18,61,2023-07-12 07:19:45]`, then five CPL03 records `[CPL03,PART,YES,0,0,0,…]`, `[CPL03,PART,NO,0,23,5,…]` and three `[CPL03,SUM,NO,4,23,5,…]`. A CPL03 record decodes as `[WORKMOD, COUNTMOD, TDC_FLAG, CALCULATE_FLAG, PORT1_TOTAL_PULSE, PORT2_TOTAL_PULSE, TIME]` — “only count value 1 and count value 2 are sent” — so port 3 is absent from history. An empty window returns 11 zero bytes, which a stock decoder may render as 1970.

**Datalog and clock.** The node acknowledges every uplink itself (Confirmed mode) but never retransmits on a missed ACK: it marks the record non-ACK and resends all stored records at 10 s intervals once a later ACK shows the network is back. Enable `SYNCMOD=1` (default) and `PNACKMD=1`; the server must answer the LoRaWAN 1.0.3 `DeviceTimeReq` (TTN v3, ChirpStack and Loriot do; TTN v2 discards it). `SYNCTDC` defaults to 10 days. Set the clock with `AT+TIMESTAMP=1611889405` or downlink `3060137afd00` = 2021-01-29 03:03:25 UTC; poll intervals run 5–255 s.

### Configuration: AT commands and downlinks

The CPL03 uses the shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus the counter-specific controls below. Configure over BLE (recommended, 60 s window after an ACT press), UART TTL or LoRaWAN downlink.

| Task                                  | AT command                   | LoRaWAN downlink                                                             |
| ------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------- |
| Uplink interval                       | `AT+TDC=<ms>`                | `01` + 3 bytes seconds (`0100003C` = 60 s, `0100001E` = 30 s)                |
| Auxiliary 5 V dwell                   | `AT+5VT=<ms>`                | `07` + 2 bytes (`0701F4` = 500 ms, `070000` = 0)                             |
| Suppress state-change uplinks         | \`AT+DISALARM=1              | 0\`                                                                          |
| Timeout alarm                         | `AT+TTRIG=<state>,<sec>`     | `A9` + state + 2-byte timeout (`A9 01 00 1E` = 1,30)                         |
| Alarm repeat interval                 | `AT+TTRALARM=<min>`          | `0C aa` (60 = every 60 min, 0 = off)                                         |
| Trigger edge / delay (PA8, PA4, PB15) | `AT+TTRMOD1`/`2`/`3=<a>,<b>` | \`A4 01                                                                      |
| Calculate flag (MOD 2)                | `AT+CALCFLAG=0–7`            | `A5 01` (= `AT+CALCFLAG=1`)                                                  |
| Preset one counter                    | `AT+SETCNT=<port>,<n>`       | `A6 01 00 00 64` (= 1,100); `A6 02 00 00 00`; `A6 03 00 00 32` (= 3,50)      |
| Clear all counters                    | `AT+CLRC`                    | `A6 01`                                                                      |
| Count mode                            | \`AT+COUNTMOD=0              | 1\`                                                                          |
| Work mode                             | \`AT+MOD=1                   | 2\`                                                                          |
| Report on Change                      | `AT+ROC=<on>,<i1>,<i2>,<i3>` | `A8` + 7 bytes (`A8 01 02 58 00 00 00 00` = 1,600,0,0)                       |
| LBT, random offset, count delay       | \`AT+LBTSET=0                | 1`,` AT+RANDOMTIME=~~`,` AT+COUNTDELAY=\`~~                                  |
| Status / config / history request     | —                            | `26 01` → FPort 5; `26 02` → FPort 4; `31` + start(4) + end(4) + interval(1) |

**Interval, 5 V rail and Disalarm.** `AT+TDC=60000` sets a 60 s interval (downlink `01 00 00 3C`; the manual’s `AT+TDC=?` example answers 30000 ms = 30 s, conflicting with the 7200 s FPort 4 default). `AT+5VT` drives the auxiliary 5 V output: the node enables the rail, waits the configured time, reads the input and closes it; `AT+5VT=?` reports `0` by default and `AT+5VT=500` holds the rail for half a second. `AT+DISALARM=1` (`A7 01`) suppresses event-triggered uplinks so only the periodic frame is sent; `0` (default) sends at TDC and on every state change. The manual ties this switch to `AT+MOD=1` only.

**Trigger modes — two meanings for one command.** `AT+TTRMODx=a,b` changes meaning with the work mode. In `AT+MOD=2` and `AT+MOD=4`, `a` is the counting edge: `1` counts open→close (rising), `0` close→open (falling). In `AT+MOD=3` and the default `AT+MOD=1` it is a filter: `0` disables the input, `1` triggers on both edges, `2` on the falling edge, `3` (default) on the rising edge. `b` is a delay in milliseconds (0–65535): with `AT+TTRMOD1=1,100` the edge is accepted only if the level holds 100 ms. Downlink `A4 01|02|03 aa bb bb` sets the same values for PA8, PA4 and PB15. The manual prints the `AT+TTRMOD1=a,b` heading twice (§3.3.6.1 and §3.3.6.2) and repeats this for TTRMOD2 and TTRMOD3.

**Timeout alarm, repeat and counters.** `AT+TTRIG=1,30` raises the alarm bit when the contact changes close→open and stays open 30 s; `AT+TTRIG=0,30` for open→close; `AT+TTRIG=0,0` disables it (default). Downlink `A9 aa bb cc` carries the monitored state in `aa` and the timeout in `bb cc` seconds. `AT+TTRALARM=60` then sends an alarm uplink every interval (minutes) while the state persists; `0` disables the repeat. `AT+COUNTMOD=0` (default) accumulates, `1` resets at each TDC uplink and flags bit 5 reads PART. `AT+CALCFLAG` tags the frame with 0–7 for several meter classes. `AT+CLRC` or downlink `A6 01` clears all counters; `AT+SETCNT=1,100` (`A6 01 00 00 64`) presets port 1, `=2,0` port 2, `=3,50` (`A6 03 00 00 32`) port 3. `AT+ROC=1,600,0,0` (v1.1.1) sends an extra FPort 6 uplink when a counter’s increment reaches the setpoint, and the appended `ROC_flag` byte names the channel.

**Datalog, time and the remaining commands.** As in the FPort 3 notes, datalog needs `SYNCMOD=1`, `PNACKMD=1` and a server that answers `DeviceTimeReq`; `AT+TIMESTAMP` sets the clock (§2.5). `AT+LBTSET=1` (`0D 01`, v1.1.4) enables listen-before-talk; `AT+DEBUG` toggles the debug print, the only way to watch the LBT frequency check. `AT+RANDOMTIME=30` (`0F 1E`) adds ±30 s of jitter around TDC and a random 0–30 s delay after an interrupt. `AT+COUNTDELAY=1000` (`0D 03 E8`) sets the maximum time a PIR A→B or B→A movement may take in people-counter mode; `0` disables the check. Note `0x0D` is used by both LBT and count delay (§3.3.16, §3.3.18).

### Downloads and technical documents

| Resource                             | Link                                                                                     |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| Payload decoder (link given in §2.4) | https://github.com/dragino/dragino-end-node-decoder/tree/main                            |
| Current CPL03-LB/LS manual           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/cpl03-lb/ |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/        |
| BLE configuration guide              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/           |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/          |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                             |
| Firmware downloads                   | https://www.dropbox.com/sh/qs74jsd0zecdk3q/AADHPJ4Sl6z980Cg-rCdzgeza?dl=0                |
| Dragino support                      | Support@dragino.cc, Monday–Friday 09:00–18:00 GMT+8                                      |

§2.4 links the decoder repository root, not a CPL03 folder: confirm the decoder matches the FPort in use (2, 6, 7 or 8) and the model byte `0x20`. Check the band build with the firmware tools.

### Frequently asked questions

**What is the maximum count and what happens after it?** 16,777,215 (`0xFF FF FF`). FAQ 6.3 says the count resets at the maximum; the FPort 6 table adds that it resets to 1. Plan a server-side rollover.

**Can I connect a wet contact?** Only with FAQ 6.2 wiring: contact GND to CPL03 GND, pulse output to the pulse pin, output below 3.6 V.

**Why does the pigtail have six wires but the terminal block only four?** FAQ 6.5: each input needs a signal and a VDD wire; the three VDD wires (black, yellow, orange) are joined inside, so one black wire enters the terminal block.

**Why is there no LED response on the solar model?** The Li-ion protection circuit may have latched. Expose the solar panel to direct sunlight to reactivate the battery, then press ACT (FAQ 6.4).

**How do I count a meter that pulses faster than one per interval?** Select a count mode: `AT+DISALARM=1` keeps the periodic total without an uplink per pulse, and `AT+MOD=2` counts three inputs on FPort 6. Remember the ceilings — 200 Hz wet, 80 Hz dry — and that a 2-hour frame resolves totals, not timing.

**Why does my FPort 2 decode say WORKMOD CPL01?** Bit 3 of the flags byte is shared with the earlier CPL01 and stays 0 in the default `AT+MOD=1` mode. It is a mode label, not a product identifier.

**Why is FPort 6 ten bytes in the manual but eleven on my device?** Firmware v1.1.1 appended the one-byte `ROC_flag` (§2.6).

**How do I wire an NPN sensor?** FAQ 6.6: collector to PA8, emitter to GND; each detected pulse increments the counter.

**Is there a datalog in interrupt mode?** No. §2.3.5 states there is no datalog when `AT+MOD=3` is used; the 11-byte FPort 7 frame is the only record.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino CPL03-LB/LS pulse and dry-contact sensor is a LoRaWAN 1.0.3 Class A pulse and dry-contact counter that counts contact transitions on up to three inputs and reports the count, the last open or close duration and a timestamp. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino CPL03-LB/LS pulse and dry-contact sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `cpl03-pulse`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The CPL03 joins with OTAA and runs Class A. After a successful join it sends FPort 5 status and then the FPort 2 frame in the default mode (`AT+MOD=1`). Configuration and history requests wait for the next uplink because the receiver sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm the first FPort 5 frame before judging the count.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the 11-byte real-time open/close frame of the default mode, **FPort 6** the 3-channel pulse frame (`AT+MOD=2`), **FPort 7** the interrupt frame (`AT+MOD=3`), **FPort 8** the bi-direction people counter (`AT+MOD=4`), **FPort 5** the seven-byte status sent after join and every 12 hours, **FPort 4** the 11-byte configuration report sent only after downlink `26 02`, and **FPort 3** the stored records returned after a `31` history poll. The decoder must dispatch on FPort and on the work mode: a parser that sends every frame through the FPort 2 path will misread pulse counts, status and history. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 2 hours by default (§2.1 and the FPort 4 default `0x001C20` = 7200 s), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds; the manual’s `AT+TDC=?` example answers 30 s, so read the actual reply rather than assuming the default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB unit uses an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel with a **3000 mAh Li-ion** cell. Published figures are **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), 130 mA continuous and 2 A for one second. For 12 uplinks per day at a 2-hour interval and 0.3 s of airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep; `125 mA × 12 × 0.3 s ÷ 3600 = 0.125 mAh/day` transmitting.

The radio-plus-sleep total is `0.245 mAh/day`, or about `95 years` on 8500 mAh if nothing else drew current — a **floor**, not a forecast. Add the event uplinks the default mode allows: 500 contact transitions per day at 0.3 s each is `125 mA × 500 × 0.3 s ÷ 3600 = 5.2 mAh/day`, which cuts 8500 mAh to about `1,560 days`, roughly 4.3 years before self-discharge, cold or confirmed retries. The manual claims up to 5 years with no test conditions. Measure a week at the real pulse rate before promising years.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget. The contact inputs are passive pulls, but every transition can be an uplink: with `AT+DISALARM=0` a chattering reed switch or a fast pulse train “will cause lots of uplink and drain battery very fast”. At the documented 80 Hz dry-contact ceiling a CPL03 in event mode cannot uplink every pulse at all — that is what the count modes (`AT+DISALARM=1` or `AT+MOD=2`) are for. Alarm repeats, confirmed frames and cold weather therefore matter more than the radio sleep current. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The counter is usually mounted inside a meter box, a cabinet or a door frame, with the six-wire pigtail entering through the gland to the pulse output or dry contact. Keep the antenna vertical and off metal pipework, and close the lid: IP67 is quoted for the assembled case, not for a gland left loose. 55.8 dB of free-space margin disappears through a steel cabinet or a concrete meter-room wall, so test the RF path from the installed position, not from the bench.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` controls the auxiliary 5 V rail: the node enables the output, waits the configured time, reads the input and closes the rail. `AT+5VT=?` reports `0` as default; `AT+5VT=500` holds the rail for half a second and is only needed for a sensor that requires it. Two hours is the factory interval; shorter intervals give finer resolution but scale airtime and current. `AT+DISALARM=1` is the single largest saving in event-dense installations — it removes the per-pulse uplink and leaves only the periodic total. `AT+TTRALARM=60` adds a confirmed uplink every hour while a timeout alarm persists; use it for doors that matter, not as a default. `AT+ROC` trades the other way: each threshold crossing is an extra FPort 6 uplink, so set meaningful increments (for example 600 or 3000 pulses).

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino CPL03-LB/LS pulse and dry-contact sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The -LS Li-ion pack can enter protection after storage; put the solar panel in direct sunlight to wake it before calling the unit dead. Replace only with the specified ER26500 + SPC1520 pack, keep polarity correct and reseat the gasket. Disconnect the contact wiring before working on the enclosure, keep the gland tight, and never apply more than 3.6 V to a pulse input.

### Deployment scenarios

#### Water meter or gas meter pulse counting

Wire the meter’s dry-contact or open-collector output across VDD and PA8 (white + black), set `AT+MOD=2` if the meter has two or three outputs, and set `AT+DISALARM=1` so the counter uplinks only on the interval. Pick `AT+CALCFLAG` per meter class (1 for 1 L/pulse, 2 for 1.5 L/pulse) and read totals from FPort 6.

**What to verify**: the total increments once per pulse (not twice — check the trigger edge), it survives an `AT+TDC` change, it does not exceed 16,777,215 between server-side rollovers, and the FPort 6 length is 11 bytes on firmware ≥ v1.1.1.

#### Door, gate or cabinet contact with a timeout alarm

Use the default `AT+MOD=1` with a reed switch on PA8, keep `Disalarm` 0 so each open and close is reported, and set `AT+TTRIG=1,300` to raise the alarm bit if the door stays open five minutes; add `AT+TTRALARM=60` for an hourly reminder.

**What to verify**: the alarm bit clears only after the state changes, the repeat stops when the door closes, the debounce (`AT+TTRMOD1=1,100`) rejects slam chatter, and `AT+TDC` matches the reporting interval you want.

#### Passage people counting with two PIR sensors

Set `AT+MOD=4`, wire PIR A to PA8 and PIR B to PA4, and place the sensors at opposite ends of the passage so a walk-through triggers A then B (or B then A). Tune `AT+COUNTDELAY` (default 1000 ms) to the walking time across the gap and read the two direction counters from FPort 8.

**What to verify**: single-file traffic only, the delay is longer than the real walk time but shorter than the gap between two people, and the PIR pulse width is shorter than the edge-delay filter.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino CPL03-LB/LS pulse and dry-contact sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                             |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Count never increments                       | Contact on the wrong pair, or the trigger edge set to the idle transition                | Check the white/black pair on PA8 for MOD 1, and the `AT+TTRMOD1` edge for the counting direction                                                                                               |
| Count increments twice per event             | Switch bounce inside the edge-delay window                                               | Set `AT+TTRMOD1=1,<ms>` so the level must hold before the edge is accepted                                                                                                                      |
| Uplinks far more frequent than 2 h           | `Disalarm` is 0 and the contact chatters, or `TTRALARM` repeats                          | Set `AT+DISALARM=1`; `AT+TTRALARM=0` disables repeats                                                                                                                                           |
| FPort 6 frame is 10 bytes, not 11            | Firmware older than v1.1.1 (no ROC flag)                                                 | Read the firmware in FPort 5; upgrade OTA or parse both lengths                                                                                                                                 |
| No FPort 7 or FPort 8 frames                 | Firmware older than v1.1.0 (MOD 3) or v1.1.3 (MOD 4)                                     | Check FPort 5 firmware, upgrade OTA, confirm `AT+MOD` was accepted                                                                                                                              |
| Count jumps or wraps to 1                    | 24-bit overflow (16,777,215) or a preset counter                                         | Read FPort 6 raw values, total across rollovers, or align the server with `AT+SETCNT`                                                                                                           |
| History poll returns all zeros               | No records in the requested window                                                       | Widen the `31` poll window; 11 zero bytes is the documented “no data” reply                                                                                                                     |
| Alarm bit never sets                         | `AT+TTRIG` is at default `0,0` (disabled)                                                | Configure `AT+TTRIG=1,<sec>` or `A9 01 00 <sec>`; confirm the state holds for the timeout                                                                                                       |
| Interval not what the manual says            | `AT+TDC=?` reports 30 s while §2.1 and FPort 4 state 7200 s                              | Read back both; the downlink uses seconds, `AT+TDC` milliseconds                                                                                                                                |
| People counter miscounts                     | Two people pass in opposite orders, or PIR pulse shorter than COUNTDELAY                 | Single-file traffic only; retune `AT+COUNTDELAY`; log a walk-through test                                                                                                                       |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                             |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                            |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x20`, firmware, band, sub-band and battery (for example `0x0B45` = 2.885 V) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                           |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                              |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                 |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                        |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                               |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                   |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                              |

### References and validation

This page was written from the Dragino Documentation Center article **CPL03-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/cpl03-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino CPL03-LB/LS pulse and dry-contact sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* §1.1 says the node sends data “every day”; §2.1 and the FPort 4 default `0x001C20` give 2 hours (7200 s), and `AT+TDC=?` answers 30000 ms.
* The §2.3.3 table says Status 0 = Close and 1 = Open, but the bullet list under it reverses them; the FPort 3 hex vector (flags `0x41` → OPEN) agrees with the table.
* `AT+TTRMOD1=a,b` appears twice as a heading (§3.3.6.1 for MOD 2/4, §3.3.6.2 for MOD 1/3) with different parameter meanings; TTRMOD2 and TTRMOD3 repeat the pattern.
* §3.3.13 documents downlinks `0A 01`/`0A 02` only for `AT+MOD=1` and `2`, while §2.3.5 uses MOD 3 and §2.3.7 MOD 4 without downlink codes.
* §3.3.16 (LBT) and §3.3.18 (count delay) both claim downlink `0x0D`.
* The §3.3.10 response column is shifted: `AT+SETCNT=1,100` is described as setting the count “to 0” and `=2,0` as “to 100”.
* `0xA6 01` is used both for `AT+CLRC` (§3.3.11) and for `AT+SETCNT=1,100` (§3.3.10); the payload length decides.
* The §2.6 ROC-flag text reads inverted: 0 = “the uplink is generated by the ROC”, 1 = “not generated”.
* The §2.3.7 calculate-flag example “0x10(H) = (0x10 & 0x07) = 0” muddles a 3-bit field.
* The FPort 2 and FPort 6 bit tables describe `work mod` as 0 = CPL01, 1 = CPL03 3-pulse, yet the default FPort 2 frame decodes as WORKMOD CPL01.
* §1.2 and §7 offer eight bands; the FPort 5 map defines fourteen.
* §2.2 says to press the button for 5 s to activate while §1.6 defines >3 s; §1.2 lists IP67 although §8 leaves dimensions and weights blank.
* Several sentences say “door sensor” and “open door times”, wording carried over from the DS03A manual.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino LWL04 leak sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino SDI-12 converter](dragino-sdi-12-lb-ls-sdi-12-to-lorawan-converter.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
