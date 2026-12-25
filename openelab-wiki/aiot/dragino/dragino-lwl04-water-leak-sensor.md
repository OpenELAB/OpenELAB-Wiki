---
description: >-
  Dragino LWL04 LoRaWAN water leak sensor guide: three-post wet contact and IP65
  housing, CR123A battery life, FPort 2 leak status, FPort 5 status, FPort 4
  configuration, FPort 3 history, AT commands an
keywords:
  - Dragino LWL04
  - LWL04 water leak sensor
  - LWL04 LoRaWAN
  - Dragino leak sensor CR123A
  - LWL04 FPort 2 decoder
  - LWL04 AT commands
  - LWL04 payload decoder
  - LoRaWAN water leak detection
  - LWL04 datalog FPort 3
  - LWL04 IP65
  - Dragino LWL04 troubleshooting
  - LWL04 leak alarm timeout
  - LWL04 magnet activation
  - Dragino LWL04 price EU868
  - LoRaWAN leak sensor 2 years battery
---

# Dragino LWL04 LoRaWAN Water Leak Sensor: CR123A Battery, Payload, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **LWL04** LoRaWAN water leak sensor, ordered as `LWL04-XXX` (XXX = EU433, EU868, KR920, CN470, AS923, AU915, US915 or IN865). It is the CR123A-powered, IP65 puck with three conductive posts on the bottom. It is **not** the LWL02 (a different, smaller leak sensor with its own manual) and not the rope-type WL03A controller, which uses a braided cable. The manual has **no FAQ section**, no BLE (§3.1 lists UART and downlink only) and no user button — activation and wake-up use the supplied magnet.
{% endhint %}

### What Dragino LWL04 water leak sensor is — and what it is not

The LWL04 is a **floor-standing water leak sensor**. Three metal posts on the bottom of a triangular white puck are the sensing element: when water rises between them it bridges the posts and the node reports a leak. The manual says the unit “does not need to be fixed, only placed on the ground”, that the posts adjust in height, that the alarm is a short circuit across them, and that a sealing ring in the main unit gives **IP65** protection. It is powered by one replaceable CR123A lithium cell.

**What it reports.** Every 2 hours the node sends an 11-byte FPort 2 frame: a status and alarm byte, a 24-bit total leak counter, a 24-bit last-leak duration in seconds and a 32-bit Unix timestamp. It also sends on every leak or no-leak state change unless `Disalarm` is set to 1, in which case it counts events and only sends at the interval. After join and every 12 hours it sends FPort 5 status, a `26 02` request returns the FPort 4 configuration, and `31 <start> <end> <interval>` fetches stored records from flash as FPort 3. It has no display, no button and no BLE radio: the only local interface is the internal UART header and a magnet that wakes the node.

**What it is not.** It is not a rope or cable leak controller (that is the WL03A) and it does not locate a leak — it detects water at the exact spot where the puck sits. It is not submersible or a level sensor: the posts are a wet/dry contact, not a depth measurement, and the manual gives no depth rating. It is not a LoRaWAN device with BLE provisioning, and it is not the LWL02. Because the cell is a CR123A, the 2–10-year claim is a range across usage, not a guaranteed life; with alarm uplinks enabled on a chattering wet floor it drops toward the low end.

### Variant, probe and order-code matrix

One enclosure, one radio, eight order-code bands and a single battery type.

| Item               | Order code                                                                | Notes                                                                                      |
| ------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| LWL04, EU868       | `LWL04-EU868`                                                             | the SKU stocked by all three retailers in the workbook                                     |
| LWL04, other bands | `LWL04-EU433`, `-KR920`, `-CN470`, `-AS923`, `-AU915`, `-US915`, `-IN865` | §7 order list                                                                              |
| RU864              | —                                                                         | listed in §1.2 features and decoded in FPort 5 (`0x06`), but absent from the §7 order list |
| Battery            | CR123A × 1                                                                | replaceable; the manual shows a RAMWAY CR123A, 3.0 V, 17.0 mm × 34.5 mm                    |

`XXX` is the band; each band uses different firmware and the node is ordered for one band only. The §7 list has eight bands, the §1.2 features list has nine (adding RU864) and the FPort 5 band map recognises 14 values (adding KZ865, RU864, AS923-1/2/3 and MA869) — confirm the installed firmware from FPort 5 rather than assuming every value is a stocked SKU.

There are **no accessories in the manual**: no probe, no cable and no mounting kit. The packing list is a single line, `LWL04 x 1`, plus the battery fitted. The magnet used to wake the unit is described in §1.6 as a “black round soft magnet (shipped with LWL04)”; it is a commissioning tool, not a mount.

### Official specifications

| Parameter             | Official figure                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                       |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865, RU864 (§1.2); §7 order list has the same set without RU864 |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz                                                    |
| Supply                | internal CR123A, 1500 mAh, 3.0 V, replaceable                                                                      |
| Battery life          | 16,000–70,000 uplinks ⇒ “2–10 years”                                                                               |
| Low-battery threshold | platform reports 2.3–2.5 V                                                                                         |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                           |
| Operating temperature | −40…85 °C (battery discharge life is affected at extremes)                                                         |
| Sealing               | IP65, sealing ring in the main unit                                                                                |
| Sensor                | three bottom metal posts (4 mm water-level alarm, height adjustable), short circuit on water                       |
| Default interval      | 2 hours (`0x001C20` = 7200 s)                                                                                      |
| Uplink ports          | FPort 2 leak status, FPort 5 status, FPort 4 configuration, FPort 3 historical records                             |
| Configuration         | UART TTL and LoRaWAN downlink (no BLE); AT commands                                                                |
| Firmware              | wireless OTA or UART TTL                                                                                           |

“IP65” is dust-tight and protected against water jets, not immersion; the manual never claims a depth or a duration under water. The −40…85 °C range is the electronics; the manual warns that extreme temperature affects battery discharge life and that storage and operation depend on the CR123A cell used.

### Specifications the manual does not publish

The manual gives no **water detection threshold in millimetres**, no **response time**, no **minimum water conductivity**, no **depth rating**, no **cycle life of the contact posts**, no **flash capacity** or number of records, no **complete energy budget**, no **weight of the unit** (the packing weight 120 g includes the box), and no **calibration or test certificate**. The FAQ section (§6) is present as a heading but empty. There is no statement on how the height-adjustable posts change the trigger level, whether the posts can be replaced if they corrode, or how the IP65 seal should be maintained when the CR123A is replaced beyond “make sure the direction is correct”.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing        | Price  | What it is                       |
| -------- | -------------- | ------ | -------------------------------- |
| EXP-Tech | `LWL04-EU868`  | €20.00 | LoRaWAN leak sensor, EU868       |
| IoT-Shop | `DG-LWL04-868` | €23.68 | LoRaWAN leak sensor, EU868       |
| Antratek | `LWL04-EU868`  | €24.95 | LoRaWAN leak sensor, EU868       |
| EXP-Tech | LWL02          | €14.80 | different product, excluded here |
| IoT-Shop | LWL02          | €18.92 | different product, excluded here |
| Antratek | LWL02          | €19.95 | different product, excluded here |

The three LWL04 rows are the same product at three price points within about €5. The workbook also lists the **LWL02** at each retailer; it is a smaller leak sensor with its own manual and is not an LWL04 with a different label. No retailer lists a sparmer CR123A cell, a magnet or a spare sealing ring, and the workbook has no other-band rows.

### The official illustrations: what each figure shows

![Dragino LWL04 water leak sensor top and bottom views](https://wiki.dragino.com/assets/images/image-20240907162913-1-f01c129c2d896f0e10614989afd2c4d7.png)

_The LWL04 triangular puck: top shell (left) and the bottom face (right) with the three conductive posts and the fixing/screw points. It is placed on the floor, not fixed. Source: Dragino LWL04 §1.9._

![LWL04 magnet activation at the bottom centre](https://wiki.dragino.com/assets/images/image-20240914175018-1-414402e96973f9e7521c7e3f9f7dc661.png)

_The black round soft magnet is held at the bottom centre of the housing; the green LED on the front lights when the magnet is sensed, and a hold over 3 s activates the node and starts the join. Source: Dragino LWL04 §1.6._

![LWL04 internal board with UART, reset and LED](https://wiki.dragino.com/assets/images/image-20240909154408-3-93dd5b9226359505efa2ee180615d29d.jpeg)

_Inside the LWL04: UART header (RXD, TXD, GND), RESET button, ISP switch, FLASH header, LED and the CR123A cell. This is the only local configuration port — the model has no BLE. Source: Dragino LWL04 §1.8._

![LWL04 bottom posts and screw holes](https://wiki.dragino.com/assets/images/image-20240911113233-10-fb0c37a5c440ad63cba518c1c052cdad.png)

_The bottom face: posts 1, 2 and 3 are the water-immersion conductive hardware (4 mm water-level alarm, height adjustable); A–F are stainless-steel screw holes. Source: Dragino LWL04 §1.9._

![LWL04 mechanical drawing](https://wiki.dragino.com/assets/images/image-20240911105106-6-79838881ad63ea44a670787754fc1717.png)

_Mechanical drawing of the triangular body: 59.00 mm × 65.96 mm outline, 48.00 mm and 55.43 mm hole pitches, Ø2.20 mm holes, 1.20 mm plate thickness. Source: Dragino LWL04 §1.9._

![LWL04 FPort 5 status decoded in TTN](https://wiki.dragino.com/assets/images/image-20240909175405-10-5e82eda0a37bf5083c408418678db183.png)

_TTN live data for FPort 5: firmware 1.0.0, frequency band EU868, SENSOR\_MODEL LWL04 and the battery value decoded from the last two bytes. Source: Dragino LWL04 §2.3.1._

![LWL04 FPort 4 configuration decoded in TTN](https://wiki.dragino.com/assets/images/image-20240909175910-11-0b5e27762b0eb1ed62571110526f30d2.png)

_The FPort 4 report returned after the `26 02` request, showing DISALARM, KEEP\_STATUS, KEEP\_TIME, LEAK\_ALARM\_TIME and TDC as decoded in the TTN console. Source: Dragino LWL04 §2.3.2._

![LWL04 FPort 2 live leak status decoded in TTN](https://wiki.dragino.com/assets/images/image-20240909180324-12-23896ba4f1bf67c12bf78340ed98364f.png)

_An FPort 2 live frame decoded in TTN: COUNTMOD, TDC\_FLAG, ALARM, WATER\_LEAK\_STATUS, WATER\_LEAK\_TIMES, LAST\_WATER\_LEAK\_DURATION and TIME. Source: Dragino LWL04 §2.3.3._

![LWL04 FPort 3 history decoded in TTN](https://wiki.dragino.com/assets/images/image-20240911095614-4-29f4be79f546555b21876b7c6b2e349d.png)

_The DATALOG string from the manual’s five-entry history poll, beginning `SUM,YES,FALSE,NO LEAK,0,0,2024-09-11 01:30:26` and ending 01:38:18. Source: Dragino LWL04 §2.3.4._

![RAMWAY CR123A cell used by the LWL04](https://wiki.dragino.com/assets/images/image-20240911104508-5-ed3db39cd5685a4252c5dc5746c3b4bf.png)

_The CR123A cell shown in §4.1: 3.0 V lithium, 17.0 mm diameter and 34.5 mm length. Fit a new, undamaged cell of the same size with the correct polarity. Source: Dragino LWL04 §4.1._

### Package contents, packing and the ACT button

§8 lists a single item: **LWL04 × 1**. The packing figures are the only complete ones in this family: **135 × 100 × 35 mm** and **120 g** per piece. The CR123A cell is fitted when shipped; the magnet is described in §1.6 as shipped with the unit. No USB adapter, cable, bracket or spare O-ring is listed.

There is no ACT button on the LWL04. §1.6 and §1.7 define the **magnet gesture** instead. Hold the supplied black round magnet at the bottom centre of the housing: the green LED lights to show the magnet is sensed. A **1–3 s** hold sends an uplink and blinks the LED once; a hold longer than **3 s** activates the node — the green LED blinks rapidly five times, the unit enters OTA mode for 3 s, then starts OTAA join, with a solid green LED for 5 s once joined. **A five-pulse gesture** deactivates it into deep sleep (red LED solid for 5 s). If the device does not join within a reasonable period the manual advises removing the battery or using the magnet to trigger sleep mode to conserve power. §1.7’s table still says the 1–3 s uplink blinks a **blue** LED although the device has a single green/red LED — a text carry-over from the button-based models.

### Uplink payload: bytes, sentinels and worked decodes

The LWL04 uses four FPorts: FPort 2 for the live leak frame, FPort 5 for status, FPort 4 for configuration and FPort 3 for stored records. All multi-byte integers are big-endian and all timestamps are Unix seconds in UTC; a browser decoder may print them in local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x36` (model), bytes 1–2 firmware (for example `01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`) and bytes 5–6 battery in mV. The manual’s worked values are `0x0BE3` = 3043 mV and `0x0B49` = 2889 mV. Sent once after join, then every 12 h, or on request with `26 01`; the frame also carries the LoRaWAN `DeviceTimeReq`.

**FPort 4 — configuration report (8 bytes).** `TDC` (3 bytes, seconds) · `Disalarm` (1) · `Keep status` (1) · `Keep time` (2, seconds) · `Leak alarm time` (1, minutes). The factory TDC is `0x001C20` = 7200 s, `Disalarm` defaults to 0 and the leak-alarm repeat defaults to `0x0A` = 10 minutes. Sent only after downlink `26 02`.

**FPort 2 — live leak status (11 bytes).** Byte 0 is Status & Alarm: bits 7:6 and 5:4 reserved, **bit 3 count mod** (0 = leak count since factory, 1 = since the last FPort 2), **bit 2 TDC flag** (1 = scheduled interval packet), **bit 1 alarm** (set by the timeout trigger) and **bit 0 status** (1 = leak, 0 = no leak). Bytes 1–3 are the total leak count (`0x000000`–`0xFFFFFF`, up to 16,777,215), bytes 4–6 the last leak duration in seconds and bytes 7–10 the Unix timestamp. “Total leak events” is a count of leak events, not of pulses.

**FPort 3 — historical leak records (11 bytes each).** Each entry repeats the FPort 2 layout, with the flags byte adding **bit 7 = reserve** and **bit 6 = poll message flag**. The node packs as many entries as the data rate allows: in the US915 example DR0 carries one entry (11 bytes), DR1 four entries (44 of 53), DR2 eleven entries and DR3 twenty-two. Poll with `31 <start:4> <end:4> <interval:1>`. The manual’s worked poll `31 66 E0 F2 98 66 E0 F4 F0 05` returns five entries from `44 00 00 00 00 00 00 66 E0 F2 B2` to `44 00 00 00 00 00 00 66 E0 F4 8A`, decoded as `SUM, YES, FALSE, NO LEAK, 0, 0` at 2024-09-11 01:30:26, 01:32:18, 01:34:18, 01:36:18 and 01:38:18. An empty window returns 11 zero bytes; a stock decoder may render the epoch as 1970.

**Datalog and clock.** As with the WL03A, the node acknowledges uplinks itself (Confirmed mode) but does not retransmit a missed ACK — it marks the record non-ACK and resends stored records when a later uplink is acknowledged. The manual adds one LWL04-specific note: after a reset in cumulative counting mode, the last stored leak count is read back as the initial value. Time can be set two ways: leave `SYNCMOD=1` (default) so the node sends the MAC `DeviceTimeReq` after join and receives `DeviceTimeAns` from a LoRaWAN 1.0.3 server, or set `SYNCMOD=0` and write `AT+TIMESTAMP=1725957832` / downlink `3066E006C800` = 2024-09-10 08:43:52 UTC (overwritten by server time while `SYNCMOD=1`).

### Configuration: AT commands and downlinks

The LWL04 uses the shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus leak-specific controls. Configuration is by **UART TTL or LoRaWAN downlink only** — §3.1 lists no BLE option for this model.

| Task                               | AT command               | LoRaWAN downlink                                                          |
| ---------------------------------- | ------------------------ | ------------------------------------------------------------------------- |
| Uplink interval                    | `AT+TDC=<ms>`            | `01` + 3 bytes seconds (`01001C20` = 7200 s, `010004B0` = 1200 s)         |
| Auxiliary 5 V dwell                | `AT+5VT=<ms>`            | `07` + 2 bytes (`0701F4` = 500 ms, `070000` = 0)                          |
| Disable state-change uplinks       | \`AT+DISALARM=1          | 0\`                                                                       |
| Set clock                          | `AT+TIMESTAMP=<unix>`    | `30` + 4 bytes (`3066E006C800`, `3066E0F29800`)                           |
| Time sync                          | `AT+SYNCMOD=1[,tz]`      | `28 01`, `28 01 08`, `28 01 F4`, `28 00`                                  |
| Timeout alarm                      | `AT+TTRIG=<state>,<sec>` | `A9` + state + 2-byte timeout (`A9 01 00 1E` = 1,30; `A9 00 00 00` = off) |
| Leak count mode                    | \`AT+COUNTMOD=0          | 1\`                                                                       |
| Leak alarm repeat                  | `AT+LEAKALARM=<min>`     | `0C 0A` (10 min) / `0C 00` (off)                                          |
| State-change debounce              | `AT+DETEDELAY=<ms>`      | `0D` + 2 bytes (`0D 00 32` = 50 ms, `0D 00 00` = off)                     |
| Clear leak count and last duration | `AT+CLRC`                | `A6 01`                                                                   |
| Preset leak count                  | `AT+SETCNT=<n>`          | `A5` + 3 bytes (`A5 00 00 64` = 100)                                      |
| Status / config request            | —                        | `26 01` → FPort 5; `26 02` → FPort 4                                      |
| History poll                       | —                        | `31` + start(4) + end(4) + interval(1)                                    |

**Interval and the 5 V rail.** `AT+TDC` and downlink `01` carry the same interval in different units: AT uses milliseconds, the downlink seconds. Here the manual agrees with itself: `AT+TDC=?` answers `7200000 ms` = 7200 s = 2 hours, and the FPort 4 factory TDC is `0x001C20`. `AT+5VT` holds the auxiliary 5 V output for the configured milliseconds before each sample (`0` default, `1000` = 1 s); the three bottom posts are a passive contact and do not use it.

**Disalarm, count mode and debounce.** `AT+DISALARM=1` sends only at the TDC interval; `0` (default) also sends on every leak or no-leak transition. `AT+COUNTMOD=0` reports the leak count since factory, `1` reports the count since the last FPort 2 uplink. `AT+DETEDELAY=50` (default) requires the new state to persist for 50 ms; `0` disables the filter and makes a shimmering water surface more likely to toggle the status.

**Timeout alarm, leak alarm and clearing.** `AT+TTRIG=1,30` raises the alarm bit when the state changes from no leak to leak and stays leaked for 30 s; `AT+TTRIG=0,30` raises it when the state changes from leak to no leak and stays dry for 30 s; `AT+TTRIG=0,0` disables the feature (default). Downlink `A9 aa bb cc` carries the monitored state in `aa` and the timeout in `bb cc` seconds. `AT+LEAKALARM=10` (default) sends a confirmed uplink every 10 minutes while the leak persists; `0` disables it. `AT+CLRC` (`A6 01`) clears the leak counter and the duration of the last leak, and `AT+SETCNT=100` (`A5 00 00 64`) presets the counter.

**Decoder and configuration path.** The decoder is in the dragino-end-node-decoder repository (the manual links the repository root, not a per-product folder). There is no BLE radio: to change a parameter in the field you either send a downlink or open the enclosure and use the UART header shown in §1.8.

### Downloads and technical documents

| Resource                             | Link                                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| Decoder repository                   | https://github.com/dragino/dragino-end-node-decoder/tree/main/                        |
| Current LWL04 manual                 | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lwl04/ |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/     |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/       |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                          |
| Firmware downloads                   | https://www.dropbox.com/sh/qs74jsd0zecdk3q/AADHPJ4Sl6z980Cg-rCdzgeza?dl=0             |
| Dragino support                      | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                  |

The manual’s decoder link is the repository root, so find the folder that matches the model byte `0x36`. Firmware and OTA tools are the place to check which band build is installed before relying on the status byte.

### Frequently asked questions

The LWL04 manual has an **empty FAQ section** (§6). The questions below are answered from the rest of the reviewed manual and marked accordingly.

**How do I activate the LWL04?** Hold the supplied round magnet at the bottom centre for more than 3 s (§1.6): the green LED blinks rapidly five times, the node enters OTA mode for 3 s and starts an OTAA join. There is no button and no BLE radio.

**Why does the sensor say “no leak” while standing in water?** The contact is three bottom posts. Water must bridge them; clean mud, grease or corrosion from the posts, and remember the manual warns a magnet wakes the device but does not itself create a leak event.

**How long does the CR123A last?** The manual quotes 16,000–70,000 uplink packets and “2–10 years” (§1.1). The range depends on interval, leak-event rate, `Disalarm`, `LEAKALARM` repeats and temperature; the platform reports low battery at 2.3–2.5 V (§4.1). Replace with a new CR123A and check polarity.

**What happens to the count after a battery change?** §2.4 says that after a reset, in cumulative counting mode, the last stored leak count is read as the initial value. Check the first FPort 2 after a battery swap and use `AT+SETCNT` if the count needs correcting.

**Is the LWL04 waterproof?** It is **IP65** — dust-tight and protected against water jets — with a sealing ring in the main unit (§1.1, §1.2). The manual does not rate it for immersion, so do not submerge it.

**Why is the timestamp 1970 or shifted by hours?** 11 zero bytes from an empty history window decode as 1970, and Unix timestamps are UTC while a browser prints local time. Set time with `AT+TIMESTAMP` (with `SYNCMOD=0`) or let `DeviceTimeReq` work on a LoRaWAN 1.0.3 server.

**What do “keep status” and “keep time” in FPort 4 mean?** They are the configured values of the timeout-alarm feature (`AT+TTRIG`): the monitored state and its timeout in seconds.

**How do I clear the leak count?** `AT+CLRC` or downlink `A6 01` clears the leak count and the duration of the last leak; `AT+SETCNT=<n>` or `A5` + 3 bytes presets the counter.

**Why can’t I connect over BLE?** Because the LWL04 has none. §3.1 lists UART and LoRaWAN downlink as the only configuration methods; the magnet gesture is the only user interface.

**What is the difference between FPort 2 and FPort 3?** FPort 2 is the live 11-byte frame on the interval or a state change; FPort 3 is a pack of stored 11-byte entries fetched with a `31` poll. FPort 3 adds the poll flag in bit 6 and reserve in bit 7; never pass a history frame to the live decoder.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LWL04 water leak sensor is a LoRaWAN 1.0.3 Class A water leak sensor that shorts three bottom contact posts when water covers them and reports leak state, leak count, last leak duration and a timestamp on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LWL04 water leak sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lwl04-leak`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LWL04 joins with OTAA and runs Class A. After a successful join it sends FPort 5 status, then the FPort 2 leak frame; configuration and history requests wait for the next uplink because the receiver sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm the first FPort 5 frame before judging the leak reading.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the 11-byte live leak frame, **FPort 5** is the seven-byte status sent after join and every 12 hours, **FPort 4** is the eight-byte configuration report sent only after downlink `26 02`, and **FPort 3** is the stored record set returned after a `31` history poll. The decoder must dispatch on FPort: a parser that sends every frame through the FPort 2 path will misread status and history. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 2 hours by default (§2.1, §2.3.2 and `AT+TDC=?` = 7200000 ms), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`01001C20` = 7200 s); §1.1 loosely says the node sends “periodically data every day”. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The LWL04 uses one **CR123A 1500 mAh** lithium cell. Published figures are **5 µA** sleep at 3.3 V and **125 mA** at +20 dBm (82 mA at +14 dBm); the manual adds that the cell provides roughly **16,000–70,000 uplinks**, which it turns into “2–10 years”. For 12 periodic uplinks per day at a 2-hour interval and 0.3 s of radio airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep.

`125 mA × 12 × 0.3 s ÷ 3600 = 0.125 mAh/day` transmitting.

That is `0.245 mAh/day`, or about `4.7 years` on 1500 mAh if nothing else drew current and the cell delivered its full capacity — which is why the manual quotes a 2–10-year range rather than a number. A leak event adds an uplink when `Disalarm` is 0; `LEAKALARM=10` adds a confirmed uplink every 10 minutes for as long as the leak lasts. A wet floor that toggles will dominate the budget.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget and the sensor itself is just three metal posts that short in water. The battery is a replaceable CR123A; the manual quotes 16,000–70,000 uplinks, i.e. a 2–10-year range that depends entirely on interval, `Disalarm` setting, leak-event rate and temperature. With `AT+DISALARM=0` a wet floor that flickers between leak and no-leak can produce an uplink per transition, and the manual warns this “will cause lots of uplink and drain battery very fast”. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The LWL04 is a floor puck: put it where water would collect first — under a boiler, beside a pump or in the low corner of a plant room — with the three posts on the bottom and nothing propping the body up. Its radio is a small internal antenna inside a plastic shell, so do not bury it in a metal sump or cover it with a steel plate; 55.8 dB of free-space margin disappears quickly in a basement. The puck is IP65, not submersible: the manual describes a sealing ring and floor placement, and does not rate it for immersion.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` controls the auxiliary 5 V output duration before a sample: the node enables the rail, waits the configured time, reads the input and closes the output. `AT+5VT=?` reports `0` as the default; a non-zero setting such as `AT+5VT=1000` holds the rail for 1 s. The three bottom posts are passive and do not need the rail. The interval and alarm settings are the two real battery levers: 7200 s and `LEAKALARM=10` are the factory values; a shorter interval scales airtime, and `Disalarm=0` adds one uplink per state transition. The CR123A is replaceable (§4.1) — a low reading of 2.3–2.5 V in the platform is the documented signal to change it, and a fresh, undamaged cell of the correct size is required.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LWL04 water leak sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The LWL04 uses a non-rechargeable CR123A lithium cell: do not attempt to recharge it, short it or heat it. When replacing, fit a new CR123A with the correct polarity (the manual stresses “make sure the direction is correct” and that the battery surface is not damaged) and reseat the sealing ring so the IP65 claim is preserved. Dispose of the old cell under local rules. The −40…85 °C range is for the electronics; the manual warns that extreme temperature affects battery discharge life.

### Deployment scenarios

#### Under a boiler, dishwasher or pump in a plant room

Place the puck on the floor at the lowest point within 1–2 m of the appliance, posts down, nothing underneath it. Use an LWL04-LB-class battery-only site (there is one LWL04 model; choose the -LB style CR123A cell) where mains power is absent. Leave the default 2-hour interval, keep `Disalarm` 0 so a leak is reported immediately, and set `AT+LEAKALARM=10` so a continuing leak re-reports every 10 minutes.

**What to verify**: FPort 5 status (model `0x36`, battery above 2.9 V), a wet-cloth test that flips bit 0 and increments the counter, the posts are clean and the puck is level, and the FPort 2 timestamp is UTC.

#### Counting events with Disalarm and COUNTMOD

Where the leak contact is treated as a counter, set `AT+DISALARM=1` so only periodic uplinks are sent and `AT+COUNTMOD=1` so each FPort 2 carries the count since the previous uplink. Clear the counter with `AT+CLRC` at commissioning and note the starting total.

**What to verify**: the counter increments on each event, the decoder shows PART, the interval is short enough to resolve events, and the airtime budget tolerates the chosen interval.

#### Battery-life planning for a 5-year site

Start from the manual’s 16,000–70,000 uplink range: at 12 uplinks a day (2-hour interval) 70,000 uplinks is about 16 years of periodic frames alone, so the low end of the range is reached when event uplinks or a shorter interval dominate. Reduce `Disalarm` chatter, keep `LEAKALARM` at 0 if repeated confirmed alarms are not required, and check the low-battery report between 2.3 and 2.5 V.

**What to verify**: actual uplinks per day from the network server counter, battery voltage trend over the first month, and a spare CR123A on site.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LWL04 water leak sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                 |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Leak never detected                          | Posts dirty, corroded or not bridging; puck on a raised surface                          | Clean the three posts, place the puck directly on the floor at the low point, wet-test across the posts                                                                                                             |
| Leak stays ON after drying                   | Water trapped under the puck, or `DETEDELAY` filtering a slow change                     | Dry the floor and posts, wait for the next interval, check the debounce value                                                                                                                                       |
| Leak reports but count does not change       | `COUNTMOD` set to 1 (increments only between periodic uplinks) or counter cleared        | Read bit 3 of the status byte; use `AT+COUNTMOD=0` for a factory count; check `AT+CLRC` was not just sent                                                                                                           |
| Uplinks far more frequent than 2 h           | `Disalarm` is 0 and the contact is chattering, or `LEAKALARM` repeat                     | Set `AT+DISALARM=1` or raise `AT+DETEDELAY`; set `AT+LEAKALARM=0` if continuous alarms are not wanted                                                                                                               |
| Battery drains in weeks                      | Short interval, `Disalarm=0` chattering, cold location, or an old CR123A                 | Restore 7200 s, raise debounce, warm-test the cell, fit a new CR123A                                                                                                                                                |
| Node will not wake with the magnet           | Magnet not at the bottom centre, held too short, or flat battery                         | Hold the round magnet at the centre for over 3 s; watch for the green LED; replace the CR123A                                                                                                                       |
| Datalog timestamps look wrong                | Node never received `DeviceTimeReq` or `AT+TIMESTAMP`                                    | Use a LoRaWAN 1.0.3 server with `SYNCMOD=1`, or set `SYNCMOD=0` and `AT+TIMESTAMP` explicitly                                                                                                                       |
| History poll returns all zeros               | No records in the requested window                                                       | Widen the `31` poll window; 11 zero bytes is the documented “no data” reply                                                                                                                                         |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                 |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x36`, firmware, band, sub-band and battery (for example `0x0BE3` = 3.043 V, `0x0B49` = 2.889 V) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                               |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                  |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                     |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                            |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                   |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                       |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                  |

### References and validation

This page was written from the Dragino Documentation Center article **LWL04** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lwl04/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LWL04 water leak sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them. First, §1.1 says the node sends “periodically data every day”, while §2.1, §2.3.2 and `AT+TDC=?` (= 7200000 ms) all state a 2-hour interval — the 2-hour value is the consistent one. Second, the §2.4.1 timestamp example writes `AT+TIMESTAMP=1726018200` / downlink `3066E0F29800` (which is 2024-09-11 01:30:00 UTC) but captions it “2021 – Jan -- 29 Friday 03:03:25”, copied from the WL03A page. Third, §3.3.8 gives the LEAKALARM downlink as `0xAC 0A` in one bullet and `0x0C 00` in the next; the command type is `0x0C`. Fourth, the §1.7 LED table says the 1–3 s uplink blinks a “blue led”, but the LWL04 has one green/red LED and §1.6/§1.7 describe the green light only. Fifth, §1.2 lists RU864 among the bands and the FPort 5 map decodes `0x06` RU864, while the §7 order list omits RU864. Sixth, the timeout-alarm text again calls the flag “the second bit of 1st byte”, i.e. bit 1, and mentions “door opening too long”, copied from the door-sensor manual; the `Disalarm` note about “pulse meter application” is likewise inherited from the pulse-counter manual. Seventh, §3.3.9 calls `0x0D` a “timeout” though it is the millisecond debounce. Eighth, the FAQ section (§6) is empty; there is no IP-rating table row for immersion and no weight for the unit itself. Ninth, the packing figures are complete for this model, unlike the WL03A, so do not assume the same blanks. Tenth, the decoder link points at the repository root rather than a product folder, so the matching decoder must be selected by model byte `0x36`.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino TS01 tilt sensor](dragino-ts01-tilting-sensor.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
