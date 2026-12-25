---
description: >-
  Dragino DS03A-LB and DS03A-LS LoRaWAN door sensor guide: magnetic probe gap,
  FPort 2 open/close payloads in 11 and 18 bytes, FPort 5 status, FPort 4
  configuration, FPort 3 history, timeout alarms, AT
keywords:
  - Dragino DS03A
  - DS03A-LB door sensor
  - DS03A-LS LoRaWAN
  - DS03A payload decoder
  - DS03A FPort 2
  - DS03A AT commands
  - Dragino door sensor magnetic probe
  - LoRaWAN door open sensor
  - DS03A datalog FPort 3
  - DS03A TTRCHANNEL dual channel
  - DS03A timeout alarm
  - DS03A battery life
  - Dragino DS03A price EU868
  - DS03A downlink commands
  - LoRaWAN window contact sensor
---

# Dragino DS03A-LB and DS03A-LS LoRaWAN Door Sensors: Probe Gap, Payload, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **DS03A-LB** (8500 mAh Li-SOCl₂) and **DS03A-LS** (solar panel + 3000 mAh Li-ion) door / window contact sensors, ordered as `DS03A-LB-XX` or `DS03A-LS-XX` where `XX` is the band (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470). Every unit ships with a **wired magnetic probe** on a braided cable, two magnet bars and four screws: the probe is the switch, the magnet is the target. A second input on PA4 exists only with `AT+TTRCHANNEL=2`; that makes FPort 2 **18 bytes** and disables the datalog. The NB-IoT siblings **DS03A-NB** and **DS03A-NS** are different radios and are excluded — they cannot join a LoRaWAN gateway. The manual prints no IP rating, only “weatherproof enclosure” and “Outdoor Use”.
{% endhint %}

### What Dragino DS03A-LB/LS door sensor is — and what it is not

The DS03A is a **door and window contact sensor**. A wired magnetic probe — the reed switch in the stainless-steel body drawn in the §1.9.1 probe drawing — is fixed to the frame, a magnet bar is fixed to the door leaf, and the node reports whether the two are within the switching gap. Each kit ships with the probe, two magnet bars (one long, one short) and four screws. The manual calls the product a “LoRaWAN Door Sensor” and describes its job as detecting open/close status and uplinking it so the server can show “the door status, open duration, open counts”.

**What it reports.** Every 2 hours, and on every open or close transition unless `AT+DISALARM=1`, the node sends an 11-byte FPort 2 frame: a flags byte (count mode, TDC flag, alarm, door status), a 24-bit total open count, a 24-bit last open duration in seconds and a 32-bit Unix timestamp. A second channel on PA4 turns that frame into 18 bytes. After join and every 12 h the node sends FPort 5 status; `26 02` returns the 11-byte FPort 4 configuration; `31 <start> <end> <interval>` fetches stored FPort 3 records. Configuration is by BLE (recommended), UART TTL or LoRaWAN downlink, and firmware updates over the air.

**What it is not.** It is not a motion, occupancy or PIR sensor — it senses a magnet, not a person. It is not a leak sensor: the WL03A and LWL04 cover water. It is not the pulse counter CPL03, which counts dry contacts on three inputs. It is not a supervised alarm panel: there is no tamper switch, siren or relay output in the manual. It is not the NB-IoT `DS03A-NB` or `DS03A-NS`. Two documentation traps: the §1.2 feature list says “Probe length: 40cm” while the probe drawing measures 105.5 mm × 20 mm (40 cm is the lead), and no IP number is printed anywhere although §1.1 says “weatherproof enclosure”.

### Variant, probe and order-code matrix

One enclosure family, two power options, eight order-code bands, and one probe in the box.

| Main unit | Power                                 | Order code    | Notes                                                     |
| --------- | ------------------------------------- | ------------- | --------------------------------------------------------- |
| DS03A-LB  | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) | `DS03A-LB-XX` | primary battery, “up to 5 years”, detachable whip antenna |
| DS03A-LS  | solar panel + 3000 mAh Li-ion         | `DS03A-LS-XX` | solar grille on the back, protection circuit, same probe  |

`XX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470 (§7). Each band needs its own firmware build. The FPort 5 band byte decodes a wider set than §7 sells — `01` EU868 to `0E` MA869, including KZ865, RU864 and AS923-1/2/3.

| Channel             | Pin | How to enable               | FPort 2 length | Datalog        |
| ------------------- | --- | --------------------------- | -------------- | -------------- |
| Channel 1 (default) | PA8 | `AT+TTRCHANNEL=1` (factory) | 11 bytes       | works          |
| Channel 2 added     | PA4 | `AT+TTRCHANNEL=2`           | 18 bytes       | **not usable** |

| Board pin | Role                                                            |
| --------- | --------------------------------------------------------------- |
| PA8       | channel 1 input; `AT+TTRIG1` timeout alarm applies to it        |
| PA4       | channel 2 input; needs `AT+TTRCHANNEL=2` and `AT+TTRIG2`        |
| +5V       | auxiliary supply switched by `AT+5VT` before a sample           |
| VDD, GND  | board supply rail; the terminal block is on the LB board (§1.8) |

The manual documents no accessory order code: the probe, magnet bars and screws are in the box (§1.1, §8) and there is no second-probe SKU. The DS03A-NB and DS03A-NS are NB-IoT siblings with their own manuals and do not appear in the LoRaWAN §7 list.

### Official specifications

| Parameter             | Official figure                                                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                                          |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (§1.2, §7); FPort 5 map adds KZ865, RU864, AS923-1/2/3, MA869                  |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz                                                                       |
| Supply                | built-in battery, 2.5–3.6 V                                                                                                           |
| Battery               | -LB: 8500 mAh Li-SOCl₂, unchargeable, self-discharge <1 %/year at 25 °C, 130 mA continuous, 2 A for 1 s; -LS: solar + 3000 mAh Li-ion |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                                              |
| Operating temperature | −40…85 °C                                                                                                                             |
| Sensing               | wired magnetic probe on a stainless braided lead; §1.2 “Probe length: 40cm”                                                           |
| Switching gap         | wood door 10–30 mm; iron door 30–45 mm (§1.10)                                                                                        |
| Default interval      | 2 hours (factory TDC `0x001C20` = 7200 s)                                                                                             |
| Count range           | 24-bit per channel, up to 16,777,215                                                                                                  |
| Uplink ports          | FPort 2 door status, FPort 5 status, FPort 4 configuration, FPort 3 history                                                           |
| Configuration         | BLE v5.1, UART TTL, LoRaWAN downlink, AT commands                                                                                     |
| Firmware              | wireless OTA or UART TTL                                                                                                              |
| Claimed life          | up to 5 years                                                                                                                         |

The −40…85 °C range is the electronics, not the magnet. No IP rating is printed even though the page says “weatherproof enclosure” and “Outdoor Use”; the two gap figures are the only installation numbers the manual gives. There is no published low-battery voltage threshold and no probe pull-up current.

### Specifications the manual does not publish

The manual gives no **IP rating**, no **low-battery threshold**, no **probe pull-up current or wetting voltage**, no **maximum cable run** beyond the fitted lead, no **magnet strength or part number**, no **gap figure for an LS fitted on a metal frame**, no **packing dimensions or weight** (all four printed as blank fields: `Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), no **flash capacity or record count**, no **certification list**, and no **firmware change log** in the page text (§2.8 only links a Dropbox folder). It does not say what a `Disalarm`-mode event uplink costs in airtime, whether the probe input is ESD-protected, or whether the lead can be extended.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing          | Price        | What it is                          |
| -------- | ---------------- | ------------ | ----------------------------------- |
| EXP-Tech | `DS03A-LB-EU868` | €47.40       | LoRaWAN door sensor, 8500 mAh -LB   |
| EXP-Tech | `DS03A-LS-EU868` | €52.00       | LoRaWAN door sensor, solar -LS      |
| IoT-Shop | `DG-DS03A-LS`    | €61.76 incl. | “DS03A Outdoor Tür-/Fensterkontakt” |
| EXP-Tech | `DS03A-NB-GE`    | €50.20       | NB-IoT, excluded here               |
| EXP-Tech | `DS03A-NS-GE`    | €55.40       | NB-IoT + solar, excluded here       |

Three of the five rows are the LoRaWAN sensor: EXP-Tech lists both the -LB and the -LS, IoT-Shop only the -LS (`DG-DS03A-LS`, the dearest of the three), and the workbook has **no Antratek DS03A row** at all. The `DS03A-NB-GE` and `DS03A-NS-GE` rows are NB-IoT models with their own manuals and cannot join a LoRaWAN gateway. No retailer lists a spare probe, a spare magnet or a bracket, and no listing quotes a switching gap — use the §1.10 figures (10–30 mm wood, 30–45 mm iron) rather than the shop text.

### The official illustrations: what each figure shows

![DS03A-LB and DS03A-LS door sensor kits](https://wiki.dragino.com/assets/images/image-20240108161155-2-7eb577c856253fa89c06c57b439a8d37.png)

_DS03A-LB (left, label, 8500 mAh pack) and DS03A-LS (right, solar back), each with antenna, wired probe on a braided lead, two magnet bars and four screws. Source: Dragino DS03A-LB/LS §1.1._

![DS03A-LB and DS03A-LS front and back views](https://wiki.dragino.com/assets/images/image-20250417152253-1-b3c9824e8356512944b9f193085713f1.jpeg)

_LB (left) and LS (right): push button, LED indicator / status LED, attachable antenna, pressure balance valve and the LS solar panel. Source: Dragino DS03A-LB/LS §1.6._

![DS03A-LB board pin labels](https://wiki.dragino.com/assets/images/image-20230630160843-7-6841cb40d1cb12e2f23a71d23aa80d51.png)

_LB board: terminals VDD, +5V, PA4, SCL, SDA, PC13, PB9, PB8, PA8, PB15, GND, plus the UART jumper, LED, power jumper, ISP, RUN and PA5. Source: Dragino DS03A-LB/LS §1.8._

![DS03A-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250331163305-1-456ab2811b3a5188b6d95a31d98ce591.jpeg)

_LB drawing: 74 mm mounting pitch, 55.60 mm height, 117.50/127.80 mm length, 40.50 mm width, 47.13 mm depth. Source: Dragino DS03A-LB/LS §1.9.1._

![DS03A magnetic probe mechanical drawing](https://wiki.dragino.com/assets/images/1654741444887-479-b80118cc739d653667be0957e7dbef24.png)

_The wired probe: 105.5 mm × 20 mm × 9.5 mm body, 70/87.5 mm mounting pitches, Ø4.0/Ø7.0 and Ø4.3/Ø8.3 holes, gland at the cable end. Source: Dragino DS03A-LB/LS §1.9.1._

![DS03A-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250331163324-2-4ab9c495288c0bf5d4d35d7a71578948.jpeg)

_LS drawing: solar grille on the back, 169 mm body, 78/102 mm width, 40 mm depth, 17.40 mm gland height. Source: Dragino DS03A-LB/LS §1.9.2._

![DS03A FPort 5 status in TTN](https://wiki.dragino.com/assets/images/image-20230630155406-1-b5d486ce7cf0c4c0ee52fad4131bf46d.png)

_TTN FPort 5: BAT 3.684, FIRMWARE\_VERSION 1.0.0, FREQUENCY\_BAND EU868, SENSOR\_MODEL DS03A-LB, SUB\_BAND NULL. Source: Dragino DS03A-LB/LS §2.3.1._

![DS03A FPort 4 report in TTN](https://wiki.dragino.com/assets/images/image-20230630155527-3-6824ac9701c68b6e86bfe3783f76853d.png)

_The FPort 4 report: ALARM\_TDC 10, DISALARM 1, KEEP\_STATUS1 1, KEEP\_STATUS2 1, KEEP\_TIME1 20, KEEP\_TIME2 30, TDC 7200. Source: Dragino DS03A-LB/LS §2.3.2._

![DS03A FPort 2 single-channel frames in TTN](https://wiki.dragino.com/assets/images/image-20230630155451-2-a7d0d8a4cbc9f6ad13dc48c42c799a46.png)

_FPort 2, single channel: ALARM FALSE, CMOD SUM, DOOR\_OPEN\_STATUS OPEN/CLOSE, DOOR\_OPEN\_TIMES 0→1, LAST\_DOOR\_OPEN\_DURATION 0→30, TDC YES/NO. Source: Dragino DS03A-LB/LS §2.3.3._

![DS03A FPort 2 dual-channel frames in TTN](https://wiki.dragino.com/assets/images/image-20230630155908-6-f2b07d28848ac05c3affba2235e71ea0.png)

_FPort 2, AT+TTRCHANNEL=2: ALARM1/ALARM2, DOOR1 and DOOR2 open status and counts, LAST\_DOOR1/2\_OPEN\_DURATION, TDC, TIME. Source: Dragino DS03A-LB/LS §2.3.3._

![DS03A FPort 3 history decoded in TTN](https://wiki.dragino.com/assets/images/image-20230630155556-4-03e94fe2877c7a36e10018b40d4179fe.png)

_The history payload after the `31` poll: DATALOG entries starting \[SUM,YES,FALSE,OPEN,0,0,2023-06-30 06:59:20] and \[SUM,NO,FALSE,CLOSE,0,99,2023-06-30 07:00:44]. Source: Dragino DS03A-LB/LS §2.3.4._

![DS03A stored door records printed on the console](https://wiki.dragino.com/assets/images/image-20230630172740-1-239cb4d941caf8348e3cc932e84b9b23.png)

_The serial log of the same stored records: bat:3660 beside each entry, with mod, status, open\_times, last\_open\_duration, alarm and tdc. Source: Dragino DS03A-LB/LS §2.3.4._

### Package contents, packing and the ACT button

§8 lists one line: **DS03A-LB or DS03A-LS LoRaWAN Temperature Sensor** — a copy-paste slip in the manual; the §1.1 photo shows the door sensor with its probe, two magnet bars and four screws. Dimensions and weights are printed as blank fields (`Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), so weigh the parcel yourself if freight matters. No USB adapter, bracket, spare magnet or spare probe is listed.

The ACT button sits on the face next to the LED (§1.6). A **1–3 s** press sends an uplink, blinks the blue LED once and opens a 60 s BLE window. Longer than **3 s** activates the node: green fast-blink ×5, 3 s of OTA mode, then OTAA join; solid green for 5 s means joined. **Five presses** deactivates it into deep sleep (red solid 5 s). §2.2 says “press the button for 5 seconds to activate”, longer than the >3 s threshold of §1.6. A dark LED on the solar model usually means the Li-ion protection circuit has latched — expose the panel to direct sunlight, then press ACT (FAQ 6.1).

### Uplink payload: bytes, sentinels and worked decodes

Four FPorts carry data: FPort 2 for the live door frame, FPort 5 for status, FPort 4 for configuration and FPort 3 for stored records. All multi-byte integers are big-endian and all timestamps are Unix seconds in UTC; a browser decoder may print them in local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x1B` (model), bytes 1–2 firmware (`01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`) and bytes 5–6 battery in mV. Worked values are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV; the §2.3.1 capture decodes `BAT 3.684, FIRMWARE_VERSION 1.0.0, FREQUENCY_BAND EU868, SENSOR_MODEL DS03A-LB, SUB_BAND NULL`. Sent once after join, then every 12 h, or on request with `26 01`; the frame carries the LoRaWAN `DeviceTimeReq`.

**FPort 4 — configuration report (11 bytes).** `TDC` (3, seconds) · `Disalarm` (1) · `Keep status1` (1) · `Keep time1` (2, seconds) · `Keep status2` (1) · `Keep time2` (2, seconds) · `Alarm interval` (1, minutes). The factory TDC is `0x001C20` = 7200 s; the other fields default to 0. Sent only after downlink `26 02`; the §2.3.2 capture shows `ALARM_TDC 10, DISALARM 1, KEEP_STATUS1 1, KEEP_STATUS2 1, KEEP_TIME1 20, KEEP_TIME2 30, TDC 7200`. `Keep status` 1 monitors the open state (`AT+TTRIG1=1,<s>`), 0 the closed state; `Keep time` is the timeout.

**FPort 2 — real-time door status (11 bytes, `AT+TTRCHANNEL=1`).** Byte 0: bits 7:4 reserved, **bit 3 count mod** (0 = since factory, 1 = since the previous FPort 2), **bit 2 TDC flag** (1 = scheduled interval packet), **bit 1 alarm** (set by the timeout trigger), **bit 0 status** (0 = close, 1 = open). Bytes 1–3 total open events (up to 16,777,215), bytes 4–6 the last open duration in seconds, bytes 7–10 the Unix timestamp. The §2.3.3 capture shows a scheduled frame with `ALARM FALSE, CMOD SUM, DOOR_OPEN_STATUS OPEN, DOOR_OPEN_TIMES 0, LAST_DOOR_OPEN_DURATION 0, TDC YES`, then an event frame with status CLOSE, duration 30 s and TDC NO, then OPEN with `DOOR_OPEN_TIMES 1`.

**FPort 2 dual channel (18 bytes, `AT+TTRCHANNEL=2`).** Bytes 0–10 are channel 1 exactly as above; byte 11 is `Status2 & Alarm2` (bits 7:2 reserved, bit 1 alarm2, bit 0 status2), bytes 12–14 channel 2 open events, bytes 15–17 channel 2 last open duration; the timestamp in bytes 7–10 is shared. TTN labels the fields `ALARM1, ALARM2, CMOD, DOOR1_OPEN_STATUS, DOOR1_OPEN_TIMES, DOOR2_OPEN_STATUS, DOOR2_OPEN_TIMES, LAST_DOOR1_OPEN_DURATION, LAST_DOOR2_OPEN_DURATION, TDC, TIME`. Two warnings: at a data rate whose maximum payload is 11 bytes the server receives “empty packets”, and **the datalog cannot be used** in this mode.

**FPort 3 — historical door records (11 bytes each).** Each entry has the single-channel layout, but the flags byte is redefined: **bit 7 no ACK message**, **bit 6 poll message flag**, bits 5:4 reserved, bit 3 count mod, bit 2 TDC flag, bit 1 alarm, bit 0 status. The node packs as many entries as the data rate allows: in the US915 example DR0 carries one entry (11 bytes), DR1 four (44 of 53), DR2 eleven and DR3 twenty-two. Poll with `31 <start:4> <end:4> <interval:1>`; the worked poll `31 64 9E 7D 34 64 9E 7E 9C 05` returns seven entries, from `45 00 00 00 00 00 00 64 9E 7D 48` (SUM, TDC flag, OPEN, 0, 0, 2023-06-30 06:59:20) to `4B 00 00 03 00 00 1F 64 9E 7E 6B` (PART, alarm, OPEN, 3 events, 31 s, 07:04:11). The flags in that capture set the poll bit, which is why the same bytes decode as `[SUM,YES,FALSE,OPEN,0,0,…]`. An empty window returns 11 zero bytes, which a stock decoder may render as 1970. The console log beside it also prints the stored battery value, `bat:3660`.

**Datalog and clock.** As on the other DLWS-005 nodes, the node asks for an ACK on every uplink but never retransmits on its own: a missed frame is marked non-ACK and the stored records are resent at 10 s intervals once a later uplink is acknowledged. Enable `SYNCMOD=1` (default) and `PNACKMD=1`; the server must answer the LoRaWAN 1.0.3 `DeviceTimeReq` (TTN v3, ChirpStack and Loriot do; TTN v2 discards the frame). `SYNCTDC` defaults to 10 days. Set the clock with `AT+TIMESTAMP=1611889405` or downlink `3060137afd00` = 2021-01-29 03:03:25 UTC.

### Configuration: AT commands and downlinks

The DS03A uses the shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus the door-specific controls below. Configure over BLE (recommended, 60 s window after an ACT press), UART TTL or LoRaWAN downlink.

| Task                           | AT command                | LoRaWAN downlink                                              |
| ------------------------------ | ------------------------- | ------------------------------------------------------------- |
| Uplink interval                | `AT+TDC=<ms>`             | `01` + 3 bytes seconds (`0100003C` = 60 s, `0100001E` = 30 s) |
| Auxiliary 5 V dwell            | `AT+5VT=<ms>`             | `07` + 2 bytes (`0701F4` = 500 ms, `070000` = 0)              |
| Suppress state-change uplinks  | `AT+DISALARM=1\|0`        | `A7 01` / `A7 00`                                             |
| Timeout alarm, channel 1       | `AT+TTRIG1=<state>,<sec>` | `A9 01 bb cc dd` (`A9 01 00 00 1E` = 30 s)                    |
| Timeout alarm, channel 2       | `AT+TTRIG2=<state>,<sec>` | `A9 02 bb cc dd`                                              |
| Alarm repeat interval          | `AT+TTRALARM=<min>`       | `0C aa` (60 = every 60 min, 0 = off, max 255)                 |
| Count mode                     | `AT+COUNTMOD=0\|1`        | `0B aa`                                                       |
| Number of channels             | `AT+TTRCHANNEL=1\|2`      | `0D aa`                                                       |
| Time sync                      | `AT+SYNCMOD=1[,tz]`       | `28 01`, `28 01 08`, `28 01 F4`, `28 00`                      |
| Clear count and last duration  | `AT+CLRC`                 | `A6 01`                                                       |
| Preset open count              | `AT+SETCNT=<ch>,<n>`      | `A6 01 00 00 64` (= 1,100); `A6 02 00 00 32` (= 2,50)         |
| Status / configuration request | —                         | `26 01` → FPort 5; `26 02` → FPort 4                          |
| History poll                   | —                         | `31` + start(4) + end(4) + interval(1)                        |

**Interval, 5 V rail and Disalarm.** `AT+TDC=60000` sets a 60 s interval (downlink `01 00 00 3C`); `AT+TDC=?` answers `30000 ms`, the manual’s own conflict with the 7200 s FPort 4 default — trust the read-back. `AT+5VT` drives the auxiliary 5 V output: the node enables the rail, waits the configured time, reads the input and closes it; `AT+5VT=?` reports `0` by default and `AT+5VT=500` holds the rail for half a second. `AT+DISALARM=1` (`A7 01`) suppresses event uplinks so only the periodic frame is sent; `0` (default) sends at TDC and on every state change.

**Timeout alarm on two channels.** `AT+TTRIG1=1,30` raises the Alarm1 bit when the door goes close→open and stays open 30 s; `AT+TTRIG1=0,30` raises it when the door goes open→close and stays closed 30 s; `AT+TTRIG1=0,0` disables it (default). The downlink is five bytes, `A9 aa bb cc dd`: `aa` = 01 for TTRIG1 or 02 for TTRIG2, `bb` = monitored state, `cc dd` = timeout in seconds. TTRIG2 only works with `AT+TTRCHANNEL=2`. `AT+TTRALARM=60` (`0C 3C`) repeats an alarm uplink every 60 minutes (maximum 255) while the state has not changed; `0` disables the repeat.

**Count mode, channels, clearing and presetting.** `AT+COUNTMOD=0` accumulates the open count; `1` resets it after each TDC uplink, and the last-close duration resets too. `AT+TTRCHANNEL=1` uses PA8 only; `=2` adds PA4 and makes FPort 2 18 bytes. `AT+CLRC` (`A6 01`) clears the open count and the last open duration; `AT+SETCNT=1,100` (`A6 01 00 00 64`) presets channel 1, `AT+SETCNT=1,0` clears it, and `AT+SETCNT=2,50` (`A6 02 00 00 32`) presets channel 2 — the manual’s response column for that row says “100 times”, a typo carried from the line above. The bare two-byte downlink `A6 01` is the clear command; `A6 01 00 00 64` is the preset.

**Time sync.** `AT+SYNCMOD=1` (default) lets the node take time from the LoRaWAN `DeviceTimeReq`; a time-zone offset may follow (`AT+SYNCMOD=1,8` = UTC+8, downlink `28 01 08`; `1,-12` = `28 01 F4`). `AT+SYNCMOD=0` (`28 00`) stops the sync so a manual `AT+TIMESTAMP` sticks.

### Downloads and technical documents

| Resource                             | Link                                                                                     |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| Payload decoder (link given in §2.4) | https://github.com/dragino/dragino-end-node-decoder/tree/main/                           |
| Current DS03A-LB/LS manual           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/ds03a-lb/ |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/        |
| BLE configuration guide              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/           |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/          |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                             |
| Firmware downloads (§2.8 link)       | https://www.dropbox.com/sh/b0uwyzjs4px4eao/AADvI7fPRwsFKTglEmaRRuaaa?dl=0                |
| Datacake integration (§2.6)          | https://docs.datacake.de/lorawan/lns/thethingsindustries#create-integration-on-tti       |
| Dragino support                      | Support@dragino.cc, Monday–Friday 09:00–18:00 GMT+8                                      |

§2.8 is a heading with a Dropbox link and no change-log entries in the page text, so read the installed firmware from FPort 5 (bytes 1–2). The decoder link is the repository root: pick the folder whose model byte is `0x1B`.

### Frequently asked questions

**How do I activate the DS03A?** Press and hold ACT for more than 3 s (§1.6): the green LED blinks rapidly five times, the node enters OTA mode for 3 s and starts an OTAA join; solid green for 5 s means joined. §2.2’s “press the button for 5 seconds” is the same gesture described loosely.

**Why does FPort 2 arrive as 18 bytes?** Because `AT+TTRCHANNEL=2` is set: channel 1 occupies bytes 0–10 and channel 2 bytes 11–17. Go back to `AT+TTRCHANNEL=1` for the 11-byte frame — and note the datalog does not work in dual-channel mode.

**The count does not change although the door opens.** Read bit 0 of byte 0 (status) and bit 3 (count mod). With `AT+COUNTMOD=1` the count is the number of events since the last FPort 2, and `AT+DISALARM=1` suppresses event uplinks entirely, so the count only appears in the scheduled frame.

**What do “keep status” and “keep time” in FPort 4 mean?** They are the configured timeout-alarm values for each channel (`AT+TTRIG1` / `AT+TTRIG2`): the state that is monitored (1 = open) and the timeout in seconds. `Alarm interval` is `AT+TTRALARM` in minutes.

**How far apart can probe and magnet be?** §1.10 gives **10–30 mm on a wood door** and **30–45 mm on an iron door**. The iron-door figure is larger because the magnet bar is used on the door leaf there; test the actual gap with the real frame before drilling.

**How do I clear or preset the open count?** `AT+CLRC` or downlink `A6 01` clears the count and the last duration; `AT+SETCNT=1,100` (`A6 01 00 00 64`) presets channel 1 and `AT+SETCNT=2,50` (`A6 02 00 00 32`) presets channel 2.

**Does the datalog work?** Yes in single-channel mode once `SYNCMOD=1` (default) and `PNACKMD=1` are set and the server answers `DeviceTimeReq`; no when `AT+TTRCHANNEL=2` is active.

**Why is the history timestamp 1970?** An empty poll window returns 11 zero bytes per record. Widen the `31` window; also remember Unix timestamps are UTC while a browser prints local time.

**Why is the LED dead on the solar model?** The Li-ion protection circuit has latched. Expose the solar panel to direct sunlight to reactivate the battery, then press ACT (FAQ 6.1).

**Is the DS03A waterproof?** The manual says “weatherproof enclosure” and “Outdoor Use” but prints **no IP number**; keep the gland tight and the lid closed, and do not assume immersion protection.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino DS03A-LB/LS door sensor is a LoRaWAN 1.0.3 Class A door and window contact sensor that reports open or close state, the open count, the last open duration and a Unix timestamp on FPort 2 from a wired magnetic probe. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino DS03A-LB/LS door sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ds03a-door`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The DS03A joins with OTAA and runs Class A. After a join it sends FPort 5 status and then the FPort 2 door frame; configuration reads and history polls wait for the next uplink because the radio sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm that FPort 5 reports model `0x1B` before trusting any door reading.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the live door frame — 11 bytes with the default single channel (`AT+TTRCHANNEL=1`), 18 bytes in dual-channel mode (`AT+TTRCHANNEL=2`) — **FPort 5** is the seven-byte status sent after join and every 12 hours, **FPort 4** is the 11-byte configuration report returned only after downlink `26 02`, and **FPort 3** is the stored record set returned after a `31` history poll. The decoder must dispatch on both FPort and channel count: an 18-byte FPort 2 is two channels, not a long single-channel frame. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 2 hours by default (§1.1, §2.1 and the FPort 4 factory TDC `0x001C20` = 7200 s), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`01001C20` = 7200 s); the manual’s own `AT+TDC=?` response prints 30000 ms = 30 s, which conflicts with the 2-hour default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The radio-plus-sleep total is `0.245 mAh/day`, or about `95 years` on 8500 mAh if nothing else drew current — a **floor**, not a forecast. Add the event frames the default mode allows: a door cycled 100 times a day (200 transitions) at 0.3 s each is `125 mA × 200 × 0.3 s ÷ 3600 = 2.1 mAh/day`, which cuts 8500 mAh to about `3,600 days`, roughly 10 years, before self-discharge, cold or the alarm repeat. A busy goods door with 500 transitions a day is `5.2 mAh/day` and about `1,560 days` (4.3 years). The manual claims “up to 5 years” with no test conditions, so measure a week at the real door rate.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget; the probe is a passive reed contact. The -LB pack is an 8500 mAh Li-SOCl₂ ER26500 + SPC1520, the -LS a 3000 mAh Li-ion cell with solar panel, and the manual claims “up to 5 years” with no test conditions. With `Disalarm` 0 every open and close is an uplink, and the manual warns that high-frequency open/close events “will cause lots of uplink and drain battery very fast”; a door left open with `AT+TTRALARM` set repeats an alarm uplink every interval. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Mount the probe on the frame and the magnet bar on the door leaf (or the reverse) so the two face each other across the gap: §1.10 quotes **10–30 mm on a wood door** and **30–45 mm on an iron door**. The probe’s braided stainless cable enters the enclosure through a gland and the antenna is the detachable whip shown in §1.6, so keep it vertical and clear of metal frames. 55.8 dB of free-space margin disappears through a steel door, a bonded warehouse wall or a metal roller shutter; test from the installed gap and check RSSI before shortening the interval.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` controls the auxiliary 5 V rail: the node enables the output, waits the configured time, reads the input and closes it. `AT+5VT=?` reports `0` as default; `AT+5VT=500` holds the rail for half a second and is only needed if something is powered from it. Two hours is the factory interval; shorter intervals give finer event resolution but scale airtime and current. `AT+DISALARM=1` is the largest single saving on a busy door — it removes the per-transition uplink and leaves only the periodic total. `AT+TTRALARM=60` adds a confirmed uplink every hour while a timeout alarm persists; use it for doors that matter, not as a default. `AT+COUNTMOD=1` (PART) shortens each count but adds no airtime.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino DS03A-LB/LS door sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The -LS Li-ion pack can enter protection after storage: put the solar panel in direct sunlight to wake it before calling the unit dead (FAQ 6.1). Replace only with the specified ER26500 + SPC1520 pack, keep polarity correct and reseat the gasket. Keep the gland tight, do not pull on the probe lead, and do not open the enclosure in wet conditions.

### Deployment scenarios

#### Warehouse roller door with an open-too-long alarm

Fit the probe on the frame and the magnet bar on the leaf, check the gap against §1.10, then leave `AT+MOD` territory alone: the DS03A default (`AT+TTRCHANNEL=1`) is what you want. Set `AT+TTRIG1=1,300` so an open door raises the alarm bit after five minutes and `AT+TTRALARM=60` to repeat hourly while it stays open; keep `Disalarm` 0 so every open and close is reported.

**What to verify**: FPort 5 shows model `0x1B`, the alarm bit appears once the timeout passes and clears on the next state change, the repeat stops when the door closes, and RSSI at the installed gap is comfortable.

#### Two-leaf container or double cabinet door

Set `AT+TTRCHANNEL=2` and use both inputs: PA8 for leaf 1, PA4 for leaf 2, with `AT+TTRIG1` and `AT+TTRIG2` configured per leaf. Accept the 18-byte FPort 2, check the data rate supports it (US915 DR0 does not), and plan for **no datalog** in this mode.

**What to verify**: the decoder separates DOOR1\_\* and DOOR2\_\* fields, `AT+SETCNT` is applied per channel, and the server keeps both counters across `AT+CLRC`.

#### Counting door cycles on a 2-hour schedule

Where only the total matters, set `AT+DISALARM=1` so the node uplinks only at TDC, and `AT+COUNTMOD=1` if each frame should report the count since the previous one. Clear the counter with `AT+CLRC` at commissioning and note the starting value.

**What to verify**: one FPort 2 every 2 hours with bit 2 set, the count increments by the real number of openings, and the airtime budget of the site tolerates the interval you choose.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino DS03A-LB/LS door sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                            | Likely cause                                                                             | Fix                                                                                                                                                                                                   |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Door status never changes                          | Probe and magnet too far apart, or mounted on a steel frame that shunts the field        | Check the gap against §1.10 (10–30 mm wood, 30–45 mm iron); test with the magnet held closer                                                                                                          |
| Status changes but no uplink                       | `AT+DISALARM=1` suppresses event frames                                                  | Set `AT+DISALARM=0` or wait for the TDC frame and read the count there                                                                                                                                |
| FPort 2 is 18 bytes                                | `AT+TTRCHANNEL=2` is set                                                                 | Send `AT+TTRCHANNEL=1` and `0D 01`; remember datalog is unavailable in dual mode                                                                                                                      |
| Server receives empty packets in dual-channel mode | The data rate’s maximum payload is 11 bytes                                              | Use a higher data rate (US915 DR0 carries 11 bytes) or revert to `AT+TTRCHANNEL=1`                                                                                                                    |
| Alarm bit never sets                               | `AT+TTRIG` is at default `0,0` (disabled), or TTRIG2 used with one channel               | Configure `AT+TTRIG1=1,<sec>`; TTRIG2 needs `AT+TTRCHANNEL=2`                                                                                                                                         |
| Count resets every interval                        | `AT+COUNTMOD=1` (PART)                                                                   | Send `AT+COUNTMOD=0` for a count since factory                                                                                                                                                        |
| Count seems off after a preset                     | `AT+SETCNT=2,50` response says “100 times” (typo) and `A6 01` is shared with `AT+CLRC`   | Read the counter back in the next FPort 2; use the 6-byte form for presets                                                                                                                            |
| Interval not what the manual says                  | `AT+TDC=?` reports 30 s while §2.1 and FPort 4 state 7200 s                              | Read back `AT+TDC=?` and FPort 4; the downlink uses seconds, the AT command milliseconds                                                                                                              |
| History poll returns all zeros                     | No records in the requested window, or dual-channel mode                                 | Widen the `31` poll window and confirm `AT+TTRCHANNEL=1`; 11 zero bytes is the documented “no data” reply                                                                                             |
| LED dead on the solar model                        | Li-ion protection latched after storage                                                  | Expose the solar panel to direct sunlight, then press ACT (FAQ 6.1)                                                                                                                                   |
| No uplink and no gateway traffic                   | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                   |
| Join Requests visible but no Join Accept           | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                  |
| Joined, but no sensor payload                      | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x1B`, firmware `0x0100` = v1.0.0, band, sub-band and battery (`0x0B45` = 2885 mV) |
| Payload decodes to zero or impossible values       | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                 |
| Battery reading falls quickly                      | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                    |
| Downlink never arrives                             | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                       |
| Reading is plausible but drifts                    | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                              |
| Configuration lost after reboot                    | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                     |
| Water ingress or condensation                      | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                         |
| Device will not respond to ACT                     | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                    |

### References and validation

This page was written from the Dragino Documentation Center article **DS03A-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/ds03a-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino DS03A-LB/LS door sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* §1.2 says “Probe length: 40cm”; the §1.9.1 probe drawing measures 105.5 mm × 20 mm × 9.5 mm, so 40 cm is the lead, not the probe.
* §2.2 says to press the button for 5 s to activate while §1.6 defines the activation as longer than 3 s.
* `AT+TDC=?` answers 30000 ms = 30 s while §1.1, §2.1 and the FPort 4 default `0x001C20` give 7200 s.
* The §3.3.4 downlink example `0xA9 01 00 00 1E` is said to equal `AT+TTRIG1=1,30`, but its state byte is `00`; the text also calls the alarm flag “the second bit of 1st byte” (bit 1) and, for channel 2, “the second bit of 12st byte”.
* §3.3.10’s response column says `AT+SETCNT=2,50` sets PA4 “to 100 times”; the command sets 50.
* `0xA6 01` is both `AT+CLRC` (§3.3.9) and the 6-byte `AT+SETCNT=1,100` form (§3.3.10); the payload length decides.
* §3.3.7 documents `AT+TTRCHANNEL` with downlink `0D aa`, while other DLWS-005 pages use `0x0D` for a debounce delay — check the payload length.
* §2.3.3’s note “When the maximum DR of some frequencies is 11 bytes, it will cause the server to receive empty packets” gives no data-rate table; the DR table in §2.3.4 is for FPort 3.
* §1.2 and §7 list eight bands; the FPort 5 map defines fourteen.
* §1.1 says “weatherproof enclosure” and §1.2 “Outdoor Use”, but no IP rating appears anywhere, and §8 leaves all dimensions and weights blank.
* §8 calls the box contents a “LoRaWAN Temperature Sensor”, carried over from the temperature-sensor manual.
* §2.8 is a heading with a Dropbox link and no change-log text, so firmware versions must be read from FPort 5.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino LWL04 leak sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino TS01 tilt sensor](dragino-ts01-tilting-sensor.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
