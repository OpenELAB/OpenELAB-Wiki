---
description: >-
  Dragino SW3L-LB and SW3L-LS LoRaWAN water flow sensor guide: 004, 006, 010 and
  020 pulse probes, FPort 2 total and interval volume, FPort 5 status, FPort 4
  configuration, FPort 3 history, calculate fl
keywords:
  - Dragino SW3L
  - SW3L-LB flow sensor
  - SW3L-LS LoRaWAN flow meter
  - LoRaWAN water flow sensor
  - Dragino pulse flow sensor
  - SW3L FPort 2 decoder
  - SW3L calculate flag
  - DW-004 flow sensor
  - SW3L continuous flow alarm
  - SW3L datalog FPort 3
  - SW3L AT commands
  - Dragino SW3L-020
  - SW3L payload decoder
  - LoRaWAN water usage monitor
  - Dragino SW3L troubleshooting
---

# Dragino SW3L-LB and SW3L-LS LoRaWAN Flow Sensors: Pulse Count, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **SW3L-LB** and **SW3L-LS** pulse flow sensors, ordered as `SW3L-LB-XXX-YYY` or the similarly printed `SW3L-LS-XX-YY` (`XXX`/`XX` = frequency band; `YY`/`YYY` = 004, 006, 010 or 020 inline probe). The cellular **SW3L-NB** and **SW3L-NS** are excluded; they cannot join a LoRaWAN gateway. The DN10 **SW3L-002-FE** is a minimum-200-piece ordering variant, not a normal retail SKU.
{% endhint %}

### What Dragino SW3L flow sensor is — and what it is not

The SW3L is a **pulse-counting water flow meter** rather than a pressure or ultrasonic sensor. Its inline turbine probe emits pulses as water passes; the electronics count them, apply the probe's pulses-per-litre factor and transmit the accumulated total or the count since the previous uplink. The enclosure holds the LoRaWAN radio, MCU, real-time clock, datalog memory and battery, and is connected to the pipe probe by a fixed cable. A 450-pulse/L meter therefore turns 9,597 pulses into `9597 ÷ 450 = 21.3 L` for the 004 probe, the worked example printed in §2.3.3.

**What it reports.** Every 20 minutes the node sends an 11-byte FPort 2 frame containing a flags byte, a 32-bit pulse count, digital-input and mode bits, a reserve byte and a Unix timestamp. It can also detect continuous flow through a two-part stop-duration and alarm-timer rule: if flow starts and does not stop within the alarm timer, it sends a Confirmed alarm and repeats every alarm timer until the flow stops. After join, and every 12 hours thereafter, it sends FPort 5 status; a `26 02` request produces the FPort 4 configuration report. Historical samples live in flash and are fetched with `31 <start> <end> <interval>`.

**What it is not.** It is not a magmeter, clamp-on ultrasonic meter or a certified billing instrument. Accuracy is the probe's declared ±5 %, with no calibration certificate or straight-pipe/flow-profile specification. It is not an arbitrary pulse logger: the probe factor must match the Calculate Flag and decoder, and the node's `-LB` battery cannot power a high-current third-party sensor. It is not the NB-IoT `SW3L-NB/NS` family, which is a different radio. Also check pipe size, pressure and maximum temperature before ordering: the probe is rated below 80 °C and 35–90 % RH with no frost.

### Variant, probe and order-code matrix

Two LoRaWAN enclosures and four standard inline probe sizes share one firmware family.

| Main unit | Power                         | Order code        | Flow probe            | Notes                                |
| --------- | ----------------------------- | ----------------- | --------------------- | ------------------------------------ |
| SW3L-LB   | 8500 mAh Li-SOCl₂ pack        | `SW3L-LB-XXX-YYY` | 004 / 006 / 010 / 020 | primary battery, up to 5 years claim |
| SW3L-LS   | solar panel + 3000 mAh Li-ion | `SW3L-LS-XX-YY`   | 004 / 006 / 010 / 020 | solar, protection circuit            |

`XXX`/`XX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470 in §7. The status decoder also recognises KZ865, RU864, AS923-1/2/3 and MA869, so confirm the installed firmware band rather than assuming every band is a stocked order code.

| Probe                   | Connection   | Flow range   | Pulse factor  | Maximum pressure                                |
| ----------------------- | ------------ | ------------ | ------------- | ----------------------------------------------- |
| SW3L-004 / DW-004       | G1/2″ · DN15 | 1–30 L/min   | 450 pulses/L  | ≤1.75 MPa                                       |
| SW3L-006 / DW-006       | G3/4″ · DN20 | 1–60 L/min   | 390 pulses/L  | ≤1.75 MPa                                       |
| SW3L-010 / DW-010       | G1″ · DN25   | 2–100 L/min  | 64 pulses/L   | ≤1.75 MPa                                       |
| SW3L-020 / DW-020       | G2″ · DN50   | 10–300 L/min | 12 pulses/L   | ≤1.75 MPa                                       |
| SW3L-002-FE / DW-002-FE | G1/4″ · DN10 | 0.5–6 L/min  | 1377 pulses/L | ≤0.8 MPa; MOQ 200, no standard off-shore supply |

All five probes declare ±5 %, 1 µA at 3.6 V (sensor only), below 80 °C and 35–90 % RH without frost. The 002-FE note says it is _not_ an off-shore model and requires a 200-piece order; treat it as a project variant, not a catalogue alternative. The four retail probes have a 1.75 MPa limit, so a pump or pressure-reducing valve upstream matters more than the radio range.

Calculate Flag mapping for the main decoder: `0` = 004 (450 pulses/L), `1` = 006 (390), `2` = 010 (64) and `3` = 020 (12). The manual tells -020 users to take the separate `SW3L-LB_-020_TTN_Decoder.txt`; verify what your downloaded decoder does before trusting the volume. Default flag is `0`, which is right only for the 004 probe.

### Official specifications

| Parameter             | Official figure                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                             |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; status map adds KZ865, RU864, AS923-1/2/3, MA869 |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm                                                        |
| Frequency range       | 862–1020 MHz                                                                                             |
| Supply                | built-in 2.5–3.6 V; -LB 8500 mAh Li-SOCl₂; -LS solar + 3000 mAh Li-ion                                   |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm; 130 mA continuous; 2 A for 1 s                 |
| Battery               | Li-SOCl₂ self-discharge <1 %/year at 25 °C; stated life up to 5 years                                    |
| Operating temperature | −40…85 °C node; probe <80 °C                                                                             |
| Probe accuracy        | ±5 % of flow reading; 1 µA at 3.6 V                                                                      |
| Default interval      | 20 minutes (FPort 4 `0x0004B0` = 1200 s)                                                                 |
| Uplink ports          | FPort 2 flow, FPort 5 status, FPort 4 configuration, FPort 3 historical records                          |
| Configuration         | BLE (recommended), UART TTL, LoRaWAN downlink, AT commands                                               |
| Firmware              | wireless OTA or UART TTL; SW3L-specific features from v1.2                                               |

The −40…85 °C figure is the node, not the flow probe. A turbine probe has a <80 °C water limit and a 35–90 % RH, no-frost limit, and the 002-FE pressure limit is only 0.8 MPa. The enclosure is described as weatherproof, but the manual publishes no IP number; mount it above the flood line and protect the cable gland from standing water.

### Specifications the manual does not publish

The manual gives no **pressure drop**, **minimum straight-pipe run**, **wetted materials**, **pipe-thread sealant rule**, **probe cable length**, **enclosure IP rating**, **flash capacity or number of stored records**, or **operating life of the flow probe**. It does not publish a **complete energy budget** for the pulse input, alarm repeats or 5 V rail. **Carton dimensions and weight** are present only as blank placeholders (`Device Size: cm`), and the order-information band list does not match the FPort 5 band map. There is no English statement of which **third-party pulse probes** have been tested, no maximum pulse frequency, and no calibration certificate or traceability claim. The current page's **5-year** battery-life claim and the legacy page's **10-year** claim are unsupported by test conditions.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 LoRaWAN listings from three retailers; prices are snapshots and VAT treatment differs.

| Retailer | Listing                                | Price                             | What it is                    |
| -------- | -------------------------------------- | --------------------------------- | ----------------------------- |
| IoT-Shop | SW3L-LS-868-004                        | €67.71                            | solar + 004 probe             |
| EXP-Tech | SW3L-LS-EU868-004 / -006               | €57.60 each                       | solar + DN15 / DN20           |
| EXP-Tech | SW3L-LS-EU868-010 / -020               | €61.60 / €63.60                   | solar + DN25 / DN50           |
| Antratek | SW3L-LB-EU868-004 / -006               | €65.39 incl. / €54.95 excl. each  | primary battery + DN15 / DN20 |
| Antratek | SW3L-LB-EU868-010 / -020               | €71.34 / €59.95; €77.29 / €64.95  | primary battery + DN25 / DN50 |
| Antratek | SW3L-LS-EU868-010                      | €77.29 incl. / €64.95 excl.       | solar + DN25                  |
| EXP-Tech | SW3L-LB-EU868-004 / -006 / -010 / -020 | €53.85 / €45.00 / €53.85 / €53.85 | primary battery, four probes  |
| Antratek | SW3L-NB-GE / SW3L-NS-GE                | €77.29–€118.94 incl.              | NB-IoT cellular, excluded     |
| Antratek | SW3L-NS-1T-020 (with SIM)              | €118.94 incl. / €99.95 excl.      | NB-IoT cellular, excluded     |

The workbook has **no `SW3L-002-FE` row** and no listing for every band or every LB/LS combination. Cellular `SW3L-NB` and `SW3L-NS` listings are in the same price table but are **not LoRaWAN**: an NB-IoT SIM kit cannot join a LoRaWAN gateway and is not a substitute for an SW3L-LB/LS. A bare price comparison also misses the probe size: DN15 and DN50 units are not interchangeable on the same pipe, and the -LS includes a solar panel that must see daylight.

### The official illustrations: what each figure shows

![Dragino SW3L-LB LoRaWAN flow sensor and inline probe](https://wiki.dragino.com/assets/images/image-20240108093525-3-ac116c6db0de4cceb4f04e9ca51193ea.png)

_The SW3L-LB enclosure, antenna and inline turbine probe: the probe screws into the pipe and the cable carries pulses to the node. Source: Dragino SW3L-LB/LS §1.1._

![DW-004 flow probe dimensions](https://wiki.dragino.com/assets/images/image-20250401111103-9-b9f61558bc96a42cb28516829b29aeea.jpeg)

_The DW-004 mechanical drawing for the G1/2″ / DN15 probe shows the overall 62 mm length, 35.99 mm body and thread size; check pipe clearance before ordering. Source: Dragino SW3L-LB/LS §1.10.1._

![SW3L FPort 5 status decoded in TTN](https://wiki.dragino.com/assets/images/image-20230614172520-3-72c71ac8c5ae04eba6721d014ac2b725.png)

_A live FPort 5 status frame: `BAT` 3.696 V, firmware `1.0.0`, `EU868`, `SENSOR_MODEL`_ _`SW3L-LB` and `SUB_BAND`_ _`NULL`. Source: Dragino SW3L-LB/LS §2.3.1._

![SW3L FPort 4 configuration decoded in TTN](https://wiki.dragino.com/assets/images/image-20230614172555-4-a86f01bd862b6fbe9e0a7a65764c3baf.png)

_The FPort 4 reply to `26 02`, showing `Alarm_Timer` 1, `Stop_Timer` 15 and `TDC` 600 s from payload `00 02 58 FF 0F 00 01 FF`. Source: Dragino SW3L-LB/LS §2.3.2._

![SW3L FPort 2 live water-flow decode](https://wiki.dragino.com/assets/images/image-20230626093242-1-b7882df940ecd366e2ed6dffe45e8e18.png)

_TTN live data for FPort 2: calculate flag 0, alarm FALSE, `Data_time` 09:42:30, MOD 0, PA4/PB15 low and a zero-litre interval reading. Source: Dragino SW3L-LB/LS §2.3.3._

![SW3L FPort 3 historical records decoded in TTN](https://wiki.dragino.com/assets/images/image-20230626093440-2-9fefd7b3a60dd15e791f2ea0aa035566.png)

_The DATALOG string returned for the manual's history poll, with the five timestamped entries beginning at 09:41:56 and ending at 09:48:44. Source: Dragino SW3L-LB/LS §2.3.4._

### Package contents, packing and the ACT button

§8 lists one item: **SW3L-LB or SW3L-LS LoRaWAN Flow Sensor**, which includes the attached inline probe. The dimension and weight fields are printed as blanks (`Device Size: cm`, `Device Weight: g`), so weigh the parcel yourself if freight matters. No thread sealant, pipe fittings, USB adapter or SIM is supplied. The legacy packing line says `SW3L Water Flow Sensor x 1`, consistent with the single-piece carton.

The ACT button and LEDs follow §1.6. A **1–3 s** press sends an uplink and turns on the blue LED once; BLE is active for configuration for up to 60 s. A press longer than **3 s** activates the node: the green LED fast-blinks five times, the unit enters OTA mode for 3 s, then starts OTAA join; a solid green LED for 5 s means joined. **Five presses** deactivates it into deep sleep (red LED solid for 5 s). The button is also how a stored or newly unpacked node is woken; an -LS with no LED response may simply need sunlight to release its battery protection.

### Uplink payload: bytes, sentinels and worked decodes

The SW3L uses four FPorts. The live flow frame is FPort 2; FPort 5 is status, FPort 4 is configuration and FPort 3 is historical data. All multi-byte integers are big-endian, and all Unix timestamps are UTC seconds even though a browser decoder may print local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x1F` (model), bytes 1–2 firmware (example `01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`; decoder maps `FF` to `NULL`) and bytes 5–6 battery in mV. Sent after join and every 12 h, or on demand with `26 01`. The worked frame `1F 01 00 01 00 0B 45` decodes to SW3L-LB, v1.0.0, EU868, sub-band 0, **2.885 V**; `1F 01 00 01 FF 0E 70` gives sub-band `NULL` and **3.696 V**. This frame also carries a LoRaWAN `DeviceTimeReq`.

**FPort 4 — configuration report (8 bytes).** `TDC` (3 bytes, seconds) · `N/A` (1) · `Stop Timer` (1) · `Alarm Timer` (2) · `Reserve` (1). It is sent only after downlink `26 02`. In the screenshot `00 02 58 FF 0F 00 01 FF` decodes to TDC **600 s**, stop **15 s** and alarm **1 min**; the factory TDC is `0x0004B0` = 1200 s. The decoder reads `Alarm_Timer` from bytes 5–6, while the printed table places Stop Timer before it — use the published decoder's offsets.

**FPort 2 — live water flow (11 bytes).** Byte 0 flags: bits 7:6 reserved, bits 5:2 Calculate Flag, bit 1 alarm (`0` no, `1` alarm), bit 0 TDC flag (`1` normal scheduled packet, `0` non-TDC). Bytes 1–4 are total pulses since factory (MOD 0) or pulses since the last FPort 2 uplink (MOD 1). Byte 5 is bit 7 PA4 level, bit 6 PB15 level and bits 5:0 MOD. Byte 6 is reserve `0x01`; bytes 7–10 are a Unix timestamp. Worked example: `01 00 00 25 7D 00 01 64 92 C5 E4` has Calculate Flag 0, TDC YES, alarm FALSE, MOD 0, PA4/PB15 low, **9,597 pulses** and timestamp **2023-06-21 09:41:56 UTC**; `9597 ÷ 450 = 21.3 L`. A second example with `… 00 00 00 4F 01 01 …` carries 79 pulses = `79 ÷ 450 = 0.2 L` in interval mode. The manual's screenshots show **17:41** because the TTN browser decoder is displaying China Standard Time (UTC+8).

**Calculate Flag and the -020 exception.** Flags 0–3 select 450, 390, 64 and 12 pulses/L in the main decoder, yet the manual directs -020 installations to the older `SW3L-LB_-020_TTN_Decoder.txt`, which recognises model `0x11` and uses a different FPort 3 layout. Keep the flag matched to the probe: default 0 suits only the 004.

**FPort 3 — historical records (11 bytes each).** The nominal entry is flags(1) · pulses(4) · MOD/PA4/PB15(1) · reserve(1) · Unix time(4). FPort 3's flags add `bit 7 = no-ACK message` and `bit 6 = poll message`, unlike FPort 2 where those bits are reserved. Maximum entries per uplink depend on data rate (US915 example: DR0 one, DR1 four, DR2 eleven, DR3 twenty-two). Poll with `31 <start:4> <end:4> <interval:1>`; interval is 5–255 s. The manual's five-entry reply decodes to 0.0, 0.0, 0.0, 0.0 and 0.7 L, the last with alarm TRUE. An empty poll returns 11 zero bytes, shown as 1970 by the stock decoder. The decoder's indexing does not follow the table above (see the conflicts list), so verify one known frame before building a dashboard parser.

**Datalog and clock.** The node ACKs every uplink in Confirmed mode but does not retransmit on a missed ACK: it marks the record non-ACK and resends stored records every 10 s once the network returns. Enable `SYNCMOD=1` (default) and `PNACKMD=1`; the server must answer LoRaWAN 1.0.3 `DeviceTimeReq` (TTN v3, ChirpStack and Loriot do; TTN v2 drops the frame). `SYNCTDC` defaults to 10 days. Set time with `AT+TIMESTAMP=1611889405` or downlink `30 60 13 7A FD 00` = 2021-01-29 03:03:25 UTC; the time zone in `SYNCMOD` only shifts the local display used by the decoder.

### Configuration: AT commands and downlinks

The SW3L uses the shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus flow-specific controls. Configure over BLE (recommended), UART TTL or LoRaWAN downlink.

| Task                           | AT command          | LoRaWAN downlink                           |
| ------------------------------ | ------------------- | ------------------------------------------ |
| Uplink interval                | `AT+TDC=<ms>`       | `01` + 3 bytes seconds (`0100003C` = 60 s) |
| Auxiliary 5 V dwell            | `AT+5VT=<ms>`       | `07` + 2 bytes (`0701F4` = 500 ms)         |
| Clock sync                     | `AT+SYNCMOD=1[,tz]` | `28 01`, `28 01 08`, `28 01 F4`, `28 00`   |
| Flow alarm                     | `AT+PTRIG=15,3`     | `AA 0F 00 03` (classic)                    |
| Extended flow alarm (v1.2+)    | `AT+PTRIG=15,3,1,1` | `AA 0F 00 03 01 01`                        |
| Calculate Flag                 | \`AT+CALCFLAG=0     | 1                                          |
| Set pulse counter              | `AT+SETCNT=<n>`     | `A6` + 4 bytes (`A600000064` = 100)        |
| Count mode                     | \`AT+MOD=0          | 1\`                                        |
| Flow threshold trigger (v1.2+) | `AT+FTRIG=a,b,c,d`  | `AC` + 9 bytes                             |
| Clear flash records            | `AT+CLRDTA`         | no downlink in current page; legacy `A301` |
| Status / config request        | —                   | `26 01` → FPort 5; `26 02` → FPort 4       |
| History poll                   | —                   | `31` + start(4) + end(4) + interval(1)     |

**Interval and the 5 V rail.** `AT+TDC` and downlink `01` carry the same interval in different units: AT uses milliseconds, the downlink seconds. The `AT+TDC=?` example replies `30000 ms = 30 s` although §2.1 and FPort 4 give a 1200 s default, so query the unit before changing it. `AT+5VT` holds the auxiliary output for the configured milliseconds before each sample (`0` default, `1000` = 1 s); the supplied passive probe does not need it.

**Continuous-flow alarm.** `AT+PTRIG=15,3` means: if no pulse is seen for **15 s**, the flow event is considered stopped; if flow has not stopped within **3 minutes**, send a Confirmed alarm. Alarm timer `0` disables it, which is the default. After an alarm the node starts a new event, so a leak lasting an hour repeats every 3 minutes. Downlink `AA aa bb cc` carries the stop duration in `aa` (1 byte) and alarm timer in `bb cc` (2 bytes, minutes). Firmware v1.2 adds `AT+PTRIG=15,3,1,1`: parameter c selects 0 minutes / 1 seconds for the alarm timer, and d = 1 sends a packet when flow stops, adding `Water_flow_state: Start/Stop flowing` to the decode. Downlink `AA` then grows to six bytes; do not send the short form to a v1.2 unit if you expect the stop packet.

**Calculate Flag, counter and mode.** `AT+CALCFLAG=0` selects 450 pulses/L (004), `1` = 390 (006) and `2` = 64 (010); downlinks are `A500`, `A501`, `A502`. The default is 0. `AT+SETCNT=0` or `100` rewrites the cumulative counter (`A600000064` = 100), useful when replacing a meter without resetting the dashboard history. `AT+MOD=0` reports total pulses since factory (default); `AT+MOD=1` reports pulses since the last FPort 2 uplink. The decoder's `bytes[5]==0x01` check mishandles MOD 1 when PA4 or PB15 is high, so verify the field name on the live frame.

**Threshold trigger (firmware v1.2+).** `AT+FTRIG=a,b,c,d` adds a volume trigger: `a` is pulses per litre (0 means `b` is a pulse count), `b` is the volume or pulse threshold (up to 4,294,967,295), `c` is the minimum reporting interval in minutes (0–255) and `d` resets the accumulated volume after reporting (0/1). Example `AT+FTRIG=450,100,3,0` sends a packet every 100 L with a 3-minute floor and no reset; downlink `AC 01C2 00000064 03 00`. On a meter with no 450-pulse factor, set `a` to the actual factor or use `a=0` and a pulse count.

**Flash, time and configuration path.** `AT+CLRDTA` clears stored samples after a flash-write error (legacy FAQ 5.5: run it, then restart); the current page gives no downlink, the legacy page lists `0xA301`. `AT+TIMESTAMP` and the `30` downlink set the clock when the server does not answer `DeviceTimeReq`. `26 01` asks for FPort 5 status, `26 02` for FPort 4 configuration, and `31` for history in the supplied window (5–255 s interval). BLE stays active for 60 s after a manual uplink or activation; a 1–3 s ACT press sends an uplink and opens BLE, and a press over 3 s activates/joins.

### Downloads and technical documents

| Resource                             | Link                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| SW3L-LB decoder folder               | https://github.com/dragino/dragino-end-node-decoder/tree/main/SW3L-LB                |
| Full decoder repository              | https://github.com/dragino/dragino-end-node-decoder                                  |
| Current SW3L-LB/LS manual            | https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/sw3l-lb/ |
| Legacy SW3L manual                   | https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/sw3l/    |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/    |
| BLE configuration guide              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/       |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/      |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                         |
| Firmware downloads                   | https://www.dropbox.com/sh/qs74jsd0zecdk3q/AADHPJ4Sl6z980Cg-rCdzgeza?dl=0            |
| Dragino support                      | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                 |

The product folder is the authority for the exact decoder version and the model dependent `-020` handling; the manual's FPort 3 table and its example disagree, so test one known historical frame before trusting a custom parser. Firmware and OTA tools are the place to check whether v1.2 threshold features are present.

### Frequently asked questions

**Why is the water volume wrong by a large factor?** The Calculate Flag does not match the probe: 0 = 450 pulses/L (004), 1 = 390 (006), 2 = 64 (010), 3 = 12 (020). Default 0 makes a -006, -010 or -020 wrong. Set `AT+CALCFLAG` and use the decoder matched to the firmware; the manual also says -020 should use the separate file.

**Why does the decoder call a MOD 1 value `Total_pulse`?** The stock decoder tests `bytes[5]==0x01` for MOD 1, ignoring PA4/PB15: if either is high, `bytes[5]` is `0x41`, `0x81` or `0xC1` and the interval count is labelled `Total_pulse`. Treat the label as a decoder bug and read the byte 5 bits yourself.

**Why is the timestamp eight hours ahead or behind?** The payload contains a Unix UTC timestamp; the decoder's JavaScript `new Date` converts it to the browser's local zone. A `2023-06-21 09:41:56` UTC frame appears as 17:41:56 in China Standard Time. Subtract the local offset before comparing with UTC logs, and set `AT+SYNCMOD` time zone only when local display is intended.

**Why do historical records look wrong or the decoder string end with a comma?** The published FPort 3 decoder walks a legacy packing that does not match the byte table, stepping by 11 bytes; the five-entry example matches the decoder, not the table. Test the exact decoder file against that example, then parse FPort 3 with a version-specific function and treat 11 zero bytes as `no data`.

**How do I connect a third-party pulse meter?** Connect its pulse output and GND to the pulse input; FAQ 6.2 requires a pulse output below 5 V and warns against powering the meter from the node unless it draws only a few µA. The status table calls PA4/PB15 inputs below 3.3 V, so verify the level. Then set the Calculate Flag and pulse factor; the stock factor will not match an arbitrary meter.

**Why is there no LED on an LS unit after storage?** The Li-ion protection circuit may have tripped. Expose the solar panel to direct sunlight, then press ACT for 1–3 s or >3 s to activate. If the battery is deeply discharged, replace or service it per the battery guide; do not assume a dark LED means a dead radio.

**Why does an alarm repeat every three minutes?** After an alarm the node treats the event as stopped and starts a new one, so flow continuing for an hour repeats every alarm timer. Set the timer to 0 to disable alarms, or lengthen it if the Confirmed traffic is unwanted.

**What is the difference between FPort 2 and FPort 3?** FPort 2 is the live 11-byte sample on the interval or a manual trigger; FPort 3 is a packet of stored 11-byte records fetched with `31`. The flags differ (`bit 7` no-ACK, `bit 6` poll) and the decoder walks FPort 3 differently: never feed a history frame to the live decoder.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino SW3L flow sensor is a LoRaWAN 1.0.3 Class A pulse-counting flow sensor that totals pulses from an inline turbine probe and reports water volume on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino SW3L flow sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `sw3l-flow-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The SW3L joins with OTAA and runs Class A. After a successful join it sends FPort 5 status, then the FPort 2 flow frame; configuration, threshold and history requests wait for the next uplink because the receiver sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm the first FPort 5 frame before judging the flow reading.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/SW3L-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the 11-byte live flow frame, **FPort 5** is the seven-byte status sent after join and every 12 hours, **FPort 4** is the eight-byte configuration report sent only after downlink `26 02`, and **FPort 3** is the stored record set returned after a `31` history poll. The decoder must dispatch on FPort: a parser that sends every frame through the FPort 2 path will misread status and history. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes by default (§1.1, §2.1 and FPort 4 default `0x0004B0` = 1200 s), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds; the manual's `AT+TDC=?` example returns 30 s, so read the actual reply rather than assuming the default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB unit uses an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel with a **3000 mAh Li-ion** cell. Published figures are **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), 130 mA continuous and 2 A for one second. For 72 periodic uplinks per day and 0.3 s of radio airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep.

`125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day` transmitting.

The radio-plus-sleep total is `0.87 mAh/day`, or about `26.8 years` on 8500 mAh if nothing else drew current. That is a **floor**, not a forecast: the manual's current page claims up to 5 years, the legacy page claims up to 10 years, and neither publishes the full test conditions. The probe's 1 µA helps, but confirmed alarm frames, extra retries, cold weather, self-discharge below 1 %/yr at 25 °C and any third-party sensor can shorten life. Measure a week before promising years.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget, and the supplied pulse probe is specified at only 1 µA. The enclosure is still an outdoor datalogger: the -LB pack has a 130 mA continuous limit and a 2 A one-second boost limit, while a third-party meter or frequent confirmed-flow alarms can dominate the energy budget. Size the battery around the real pulse sensor and alarm rate, not the radio alone. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Flow meters usually sit in a pit, plant room, riser or basement, and the node is often bolted beside a metal pipe. Keep the antenna vertical and outside the metal enclosure or meter box; 55.8 dB of free-space margin disappears quickly through steel and wet concrete. Route the probe cable away from pump starters and VFD wiring, leave a service loop, and fit a drip loop below the gland so water cannot run into the enclosure.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` controls the auxiliary 5 V output duration before a sample: the node enables the rail, waits the configured time, reads the pulse input and closes the output. `AT+5VT=?` reports `0` as the default; a non-zero setting such as `AT+5VT=1000` holds the rail for 1 s. For the supplied passive pulse probe the rail is not needed. A third-party meter may be wired to the pulse input and GND, but its pulse output must stay below 5 V per FAQ 6.2; do not power a thirsty meter from the node's battery. If an external meter needs power, check its current first and use a separate supply.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino SW3L flow sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The -LS Li-ion pack can enter protection after storage; put the solar panel in direct sunlight to wake it before calling the unit dead. Replace only with the specified ER26500 + SPC1520 pack, keep polarity correct and reseat the gasket. Isolate the battery before connecting a third-party pulse sensor, and never apply more than 5 V to the pulse input (the status table separately specifies PA4/PB15 digital inputs below 3.3 V).

### Deployment scenarios

#### Building water-use monitoring on a DN15 or DN20 main

Use an SW3L-LB-004 or -006 on the incoming cold main, probe arrow along the flow and a service loop in the cable. Mount the enclosure above the floor and outside a closed metal meter box; keep the antenna vertical. Set the Calculate Flag to 0 for the 004 or 1 for the 006, leave the interval at 20 minutes, and decode FPort 2 as total pulses for billing-style dashboards or MOD 1 for interval litres. Log the first week against the mechanical meter and confirm a known 10 L draw changes the total by the expected pulses.

**What to verify**: pulse factor, ARROW direction, no leak at the union, FPort 5 battery above 2.8 V, FPort 2 `tdc_interval` YES and a plausible 32-bit total. If the total resets to zero unexpectedly, check whether `AT+SETCNT=0` or a battery replacement was performed, not the radio join.

#### A toilet or branch leak alarm

An SW3L-LB-006 on a branch serving toilets or a washroom can run `AT+PTRIG=15,3` (15 s stop duration, 3 min alarm timer): a Confirmed alarm fires when flow runs longer than 3 minutes and repeats every 3 minutes while the leak continues. On v1.2 firmware, `AT+PTRIG=15,3,1,1` also sends a packet when flow stops; verify the decoder shows `Water_flow_state` before relying on it. Keep the alarm timer shorter than the damage you will accept but longer than a legitimate fill or flush.

**What to verify**: the branch meter's minimum and maximum flow, the alarm repeat setting, confirmed uplink scheduling on the network server, and the decoder's handling of the extra three bytes in the extended `AA` downlink. A Confirmed alarm every 3 minutes consumes more airtime than the 20-minute periodic frame; check regional duty-cycle limits.

#### Solar flow monitoring at a remote irrigation or tank inlet

Use an SW3L-LS-010 or -020 with the panel facing the sun and the probe sized to the pipe's real flow range. The LS unit is a 3000 mAh Li-ion pack, not a primary cell: its protection circuit may need direct sun after storage, and the panel limits the site under shade, dust or snow. On a DN50 meter, confirm the -020 decoder applies the 12-pulse factor and that flow never exceeds 300 L/min or 1.75 MPa.

**What to verify**: panel voltage and cleaning access, probe factor in the decoder, FPort 5 battery after a week of cloudy weather, and an interval sample compared with a local totaliser. At a remote site also confirm `SYNCMOD=1` and `PNACKMD=1` with a LoRaWAN 1.0.3 server, otherwise stored records carry an unreliable clock and cannot be replayed correctly.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino SW3L flow sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                        | Likely cause                                                                             | Fix                                                                                                                                                                                             |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Volume is wrong by a constant factor           | Calculate Flag does not match 004/006/010/020 or decoder is old                          | Set `AT+CALCFLAG` and use the matching decoder; default 0 is only for 004                                                                                                                       |
| Decoder says `Total_pulse` when MOD 1 is set   | `bytes[5]==0x01` test ignores PA4/PB15                                                   | Inspect byte 5; treat the label as a known decoder bug                                                                                                                                          |
| FPort 3 string is shifted or ends with a comma | Published decoder uses legacy FPort 3 packing and 11-byte loop                           | Test the manual example; use a firmware-specific parser or slice only complete 11-byte records                                                                                                  |
| Empty history shows 1970-01-01                 | 11 zero bytes treated as a real timestamp by stock decoder                               | Treat an all-zero 11-byte block as no data                                                                                                                                                      |
| Continuous-flow alarm repeats                  | Alarm timer restarts each event and repeats in Confirmed mode                            | Set `AT+PTRIG=15,0` to disable or lengthen the timer; review airtime                                                                                                                            |
| Water reading jumps after power loss           | Counter state or `SETCNT`/`CALCFLAG` changed                                             | Read FPort 2 and FPort 4; recheck CALCFLAG, `AT+SETCNT` and battery replacement                                                                                                                 |
| No FPort 3 records after an outage             | `PNACKMD=0`, no ACK, or server lacks DeviceTimeAns                                       | Set `AT+PNACKMD=1`, `SYNCMOD=1`, use TTN v3/ChirpStack/Loriot; poll a valid time window                                                                                                         |
| Timestamp eight hours off                      | Decoder displays local time, payload is UTC                                              | Subtract or add the browser zone offset; set `AT+SYNCMOD=1` deliberately                                                                                                                        |
| Third-party meter not counted                  | Pulse voltage above 5 V, missing GND, or sensor not powered                              | Check FAQ 6.2, verify pulse level (<5 V; PA4/PB15 table says <3.3 V), set factor and decoder                                                                                                    |
| LS unit dead after storage                     | Li-ion protection tripped                                                                | Expose solar panel to direct sun, then press ACT; inspect battery guide                                                                                                                         |
| No LoRaWAN join                                | Node in deep sleep, wrong band or flat battery                                           | Press ACT >3 s to activate; check FPort 5 band and battery, antenna and gateway plan                                                                                                            |
| Flash write error on UART                      | Corrupt datalog flash blocks the boot                                                    | Run `AT+CLRDTA`, restart, then recheck `PNACKMD` and time sync (legacy FAQ 5.5)                                                                                                                 |
| No uplink and no gateway traffic               | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                             |
| Join Requests visible but no Join Accept       | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                            |
| Joined, but no sensor payload                  | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x1F`, firmware, band, sub-band and battery (for example `0x0B45` = 2.885 V) |
| Payload decodes to zero or impossible values   | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                           |
| Battery reading falls quickly                  | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                              |
| Downlink never arrives                         | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                 |
| Reading is plausible but drifts                | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                        |
| Configuration lost after reboot                | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                               |
| Water ingress or condensation                  | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                   |
| Device will not respond to ACT                 | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                              |

### References and validation

This page was written from the Dragino Documentation Center article **SW3L-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/flow-pressure-weight-sensors/sw3l-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino SW3L flow sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Ten manual details need care.** First, the current page claims up to **5 years** of battery life while the legacy page claims **10 years** for the same 8500 mAh pack; neither states the interval, temperature or alarm duty. Second, the FPort 3 byte table is not what the published decoder walks: the table lists flag(1), pulses(4), MOD/PA4/PB15(1), reserve(1), timestamp(4), but the decoder reads `bytes[1]` for PA4/PB15/MOD and `bytes[3..6]` for the count, and the manual's five-entry example matches the decoder. Do not write a custom FPort 3 parser from the table alone. Third, the FPort 2 decoder decides `Last_pulse` versus `Total_pulse` by testing `bytes[5]==0x01`, which ignores any PA4 or PB15 bit; with `MOD=1` and PA4 high, the decoder still labels the value `Total_pulse`. Fourth, the current page gives model `0x1F`, while the legacy page and the separate `-020` decoder expect `0x11`; that `-020` decoder returns no `SENSOR_MODEL` for `0x1F` and has an older FPort 3 layout. Fifth, the manual says `-020` needs the separate decoder, yet the main decoder does divide by 12 when Calculate Flag is 3; §2.3.3 calls the flag user-defined while §3.3.5 documents only 0–2. Sixth, the order-code line reads `SW3L-LB-XXX-YYY or SW3L-LS-XX-YY` (the LS form is short two characters), and the §7 band list omits RU864, KZ865, AS923-1/2/3 and MA869 that the FPort 5 band map recognises. Seventh, `AT+TDC=?` shows 30000 ms = 30 s while the stated default is 1200 s = 20 min, and the AT command uses milliseconds whereas the downlink carries seconds. Eighth, `AT+CLRDTA` has no downlink in the current page but the legacy page lists `0xA301`, and the legacy FAQ documents a flash-write error cleared by it. The DN10 `SW3L-002-FE` appears in §1.9 with MOQ 200 but not in the §7 order list or retail rows. The FAQ accepts a third-party pulse output below 5 V, while §2.3.3 calls PA4/PB15 inputs below 3.3 V; verify the level before connecting a 5 V meter.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WSC2 weather stations](dragino-wsc2-weather-station-transmitter.md) · [Dragino PS-LB pressure sensors](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino WQS water quality](dragino-wqs-lb-water-quality-transmitter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
