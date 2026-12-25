---
description: >-
  Dragino WL03A-LB and WL03A-LS rope-type water leak controller guide: DR-WLN
  sensing cable and 30 m limit, FPort 2 leak status, FPort 5 status, FPort 4
  configuration, FPort 3 history, AT commands and d
keywords:
  - Dragino WL03A
  - WL03A-LB water leak controller
  - WL03A-LS LoRaWAN
  - Dragino rope water leak sensor
  - DR-WLN-10M leak cable
  - WL03A FPort 2 decoder
  - WL03A AT commands
  - WL03A payload decoder
  - LoRaWAN water leak detection
  - WL03A datalog FPort 3
  - water leak cable 30 meters
  - Dragino WL03A troubleshooting
  - WL03A leak alarm timeout
  - LoRaWAN leak controller LoRaWAN 1.0.3
  - Dragino WL03A price EU868
---

# Dragino WL03A-LB and WL03A-LS LoRaWAN Rope-Type Water Leak Controllers: Cable, Payload and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **WL03A-LB** (8500 mAh Li-SOCl₂) and **WL03A-LS** (solar + Li-ion) rope-type water leak controllers, ordered as `WL03A-LB-XX` or `WL03A-LS-XX` where `XX` is the band (EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865, CN779). **Every unit ships with a 1 m water leak cable and a termination end**; longer sensing cable is ordered separately as `DR-WLN-1M`, `DR-WLN-5M` or `DR-WLN-10M`, and the combined cable run may not exceed 30 m (FAQ 6.2). The cellular **WL03A-CB** is a different radio and is excluded — it cannot join a LoRaWAN gateway. Retailer listings for “WL03-Kabel” and “CABLE-1M” are cables, not controllers.
{% endhint %}

### What Dragino WL03A-LB/LS rope-type water leak controller is — and what it is not

The WL03A is a **rope-type water leak controller**: a LoRaWAN node with a yellow braided sensing cable instead of a point probe. Water bridging the two conductors along the cable changes its electrical state; the electronics turn that into a leak / no-leak status, a count of leak events, the duration of the most recent leak and a Unix timestamp, and send them over LoRaWAN. The manual calls it a “None-Position Rope Type Water Leak Controller”, meaning the cable reports **that** water is present somewhere along its length, not where.

**What it reports.** Every 2 hours the node sends an 11-byte FPort 2 frame: a status and alarm byte, a 24-bit total leak counter, a 24-bit last-leak duration in seconds and a 32-bit Unix timestamp. It also sends on every leak or no-leak state change unless `Disalarm` is set to 1, which is the mode Dragino suggests for pulse-meter style counting. After join and every 12 hours it sends FPort 5 status, a `26 02` request returns the FPort 4 configuration, and `31 <start> <end> <interval>` fetches stored records from flash as FPort 3. Leak events are sampled into the datalog so the server can recover readings missed while the network was down.

**What it is not.** It is not a leak locator — the manual defines no distance, section or zone output, so a 30 m cable tells you a leak exists on the run, not where. It is not an ultrasonic or flow-based consumption meter, it is not rated for submerged use (the cable lies on the floor and senses water above it), and it is not an intrinsically safe device. It is not the NB-IoT `WL03A-CB`, which is a different radio and a different firmware family. A controller without a cable, or with a cable longer than the 30 m limit, is not a working installation: the lead cable is an active sensor, not a mounting lead.

### Variant, probe and order-code matrix

Two LoRaWAN enclosures and one sensing cable family share the WL03A firmware.

| Main unit | Power                                 | Order code    | Notes                                                                    |
| --------- | ------------------------------------- | ------------- | ------------------------------------------------------------------------ |
| WL03A-LB  | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) | `WL03A-LB-XX` | primary battery, up to 5-year claim; antenna on SMA-type fitting         |
| WL03A-LS  | solar panel + 3000 mAh Li-ion         | `WL03A-LS-XX` | solar, protection circuit; no removable antenna, large panel on the back |

`XX` is the band: EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865 and — in §7 only — CN779. §1.2 lists eight bands and does not mention CN779, so confirm the band on the label. The FPort 5 band byte decodes a wider set (EU868, US915, IN865, AU915, KZ865, RU864, AS923, AS923-1/2/3, CN470, EU433, KR920, MA869) than §7 offers as order codes.

| Cable / accessory            | Order code            | Length | Role                                                                                               |
| ---------------------------- | --------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| Water leak cable (sensing)   | `DR-WLN-1M`           | 1 m    | extra sensing cable; the same type as the supplied one                                             |
| Water leak cable (sensing)   | `DR-WLN-5M`           | 5 m    | extra sensing cable                                                                                |
| Water leak cable (sensing)   | `DR-WLN-10M`          | 10 m   | extra sensing cable                                                                                |
| Termination end              | supplied              | —      | seals the far end of the last cable; listed in the box                                             |
| Lead / non-sensing extension | retailer “WL03-Kabel” | —      | the plain yellow lead between enclosure and sensing cable; no leak detect function, extension only |

Each WL03A ships with **one 1 m water leak cable and one termination end** (§7 notice and §8 packing list). Extra `DR-WLN-XX` cables join end to end through the inline connectors; §6.2 sets the **maximum combined cable length at 30 m** and warns that longer runs add resistance and detection error. The manual supplies no per-length count of cables: budget from the 1 m supplied cable and the 30 m ceiling. The cable shown in the §1.10 installation photo is deliberately drawn in two parts — a plain yellow lead and the braided sensing cable — and only the braided part detects water.

### Official specifications

| Parameter             | Official figure                                                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN 1.0.3, OTAA, Class A                                                                                                          |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; §7 adds CN779; status map adds KZ865, RU864, AS923-1/2/3, MA869               |
| Radio                 | +22 dBm constant, RX sensitivity down to −139 dBm, 862–1020 MHz                                                                       |
| Supply                | built-in battery, 2.5–3.6 V                                                                                                           |
| Battery               | -LB: 8500 mAh Li-SOCl₂, unchargeable, self-discharge <1 %/year at 25 °C, 130 mA continuous, 2 A for 1 s; -LS: solar + 3000 mAh Li-ion |
| Consumption           | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                                                              |
| Operating temperature | −40…85 °C                                                                                                                             |
| Sensor                | rope-type water leak cable, supplied 1 m, 30 m maximum combined                                                                       |
| Default interval      | 2 hours (FPort 4 `0x001C20` = 7200 s)                                                                                                 |
| Uplink ports          | FPort 2 leak status, FPort 5 status, FPort 4 configuration, FPort 3 historical records                                                |
| Configuration         | BLE v5.1 (recommended), UART TTL, LoRaWAN downlink, AT commands                                                                       |
| Firmware              | wireless OTA or UART TTL                                                                                                              |
| Claimed life          | up to 5 years                                                                                                                         |

The −40…85 °C figure is the node. The manual publishes no separate temperature, chemical or IP rating for the sensing cable, no enclosure IP number, and no weight; the LWL04 does quote IP65 for a different product, but the WL03A page does not. Buried, submerged or chemical-exposed cable runs are therefore outside what the reviewed manual documents.

### Specifications the manual does not publish

The manual gives no **enclosure IP rating**, **cable temperature or chemical-resistance rating**, **cable cross-section or conductor material**, **detection time**, **minimum water depth**, **alarm repeat count**, **flash capacity**, **packing dimensions or weight** (all printed as blank placeholders: `Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), **certification list**, or **energy budget for the sensing front end**. It does not say how many `DR-WLN` cables can be chained before the 30 m limit, whether cable can be cut and re-terminated in the field, or what `AT+DETEDELAY` physically filters. There is no published value for the leak-detection current, so a battery-life spreadsheet can only model the radio.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook contains EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing                                                  | Price           | What it is                         |
| -------- | -------------------------------------------------------- | --------------- | ---------------------------------- |
| EXP-Tech | `WL03A-LB-EU868`                                         | €55.20          | LoRaWAN controller, 8500 mAh       |
| EXP-Tech | `WL03A-LS-EU868`                                         | €60.50          | LoRaWAN controller, solar + Li-ion |
| Antratek | `WL03A-LB`                                               | €64.95          | LoRaWAN controller (excl. VAT)     |
| Antratek | `WL03A-CB`                                               | €79.95          | cellular variant, excluded here    |
| Antratek | `WL03A-CB2-GE`                                           | €89.95          | cellular variant, excluded here    |
| IoT-Shop | `DG-WL03A-CB` “WL03A-CB Water Leak Sensor”               | €106.98         | cellular variant — not LoRaWAN     |
| Antratek | leak cable 1 m / 5 m / 10 m                              | €10 / €20 / €30 | `DR-WLN` sensing cable             |
| IoT-Shop | `DG-CABLE-1M` “CABLE-1M WLN-XXX leak detection cable”    | €11.78          | 1 m sensing cable                  |
| IoT-Shop | `DG-WL03-Kabel` “WL03-Kabel non-sensing extension cable” | €10.59          | plain extension lead, no detection |

Only the EXP-Tech and Antratek rows above are LoRaWAN WL03A controllers. The **IoT-Shop “WL03A-CB” at €106.98 and both Antratek CB listings are cellular** (NB-IoT/LTE-M) and cannot join a LoRaWAN gateway; the workbook mixes them into the same price table. The workbook has no `WL03A-LS` row from Antratek or IoT-Shop, no CN779/other-band listings, and no 5 m or 10 m cable row from EXP-Tech. Remember to budget a cable: the box includes 1 m only, so a long run adds one or more `DR-WLN-XX` lines to the order.

### The official illustrations: what each figure shows

![Dragino WL03A-LB and WL03A-LS rope-type water leak controllers](https://wiki.dragino.com/assets/images/image-20240109094306-3-04207bea2c10ae593e84ef653ff61d9e.png)

_The WL03A-LB (left, labelled, external antenna, 8500 mAh pack) and the WL03A-LS (right, solar panel, no external antenna), each with its yellow lead and braided water leak cable and the black termination end. Source: Dragino WL03A-LB/LS §1.9._

![WL03A-LB and WL03A-LS enclosure parts diagram](https://wiki.dragino.com/assets/images/image-20250417144029-2-b3c9824e8356512944b9f193085713f1.jpeg)

_Parts view of the two enclosures: attachable antenna, push button, LED indicator, pressure balance valve on the LB; solar panel, status LED and button on the LS. Source: Dragino WL03A-LB/LS §1.6._

![WL03A-LB pin definitions](https://wiki.dragino.com/assets/images/image-20230613144156-1-aae69b123a4e439c0864969dd298d1cb.png)

_Pin definitions for the WL03A-LB terminal block, showing the power, ground, pulse/leak input and 5 V output positions referenced by the wiring section. Source: Dragino WL03A-LB/LS §1.8._

![WL03A-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20240109095455-4-d34117d97e6b1ec53a5884bde374589b.png)

_LB mechanical drawing: 74 mm mounting-hole pitch, 55.60 mm body height, 117.50 mm / 127.80 mm length, 40.50 mm width, \~5 mm mounting holes and the antenna gland. Source: Dragino WL03A-LB/LS §1.9.1._

![WL03A-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250329172810-1-c57b9093f9bf20a64df85ea4127cfee7.jpeg)

_LS mechanical drawing with the solar panel on the back and the mounting ears; use it to plan a wall or pole bracket that does not shade the panel. Source: Dragino WL03A-LB/LS §1.9.2._

![WL03A-LB leak cable assembly and termination end](https://wiki.dragino.com/assets/images/image-20230522111349-3-064a4ff246dbfc3a3678fed99662baff.png)

_The installation photo identifies the plain yellow lead (extension only, no detection), the braided water leak detect cable and the termination end that fits at the far end of the last cable. Source: Dragino WL03A-LB/LS §1.10._

![WL03A FPort 5 status decoded in TTN](https://wiki.dragino.com/assets/images/image-20230609173750-1-baaee4fab9019583505683f58574e76b.png)

_TTN live data for FPort 5: BAT 3.726 V, FIRMWARE\_VERSION 1.0.0, FREQUENCY\_BAND EU868, SENSOR\_MODEL WL03A-LB, SUB\_BAND NULL. Source: Dragino WL03A-LB/LS §2.3.1._

![WL03A FPort 4 configuration decoded in TTN](https://wiki.dragino.com/assets/images/image-20230609174124-4-61b7baf08b2ca31e468b5f834e67829e.png)

_The FPort 4 report returned after the `26 02` request: DISALARM 0, KEEP\_STATUS 1, KEEP\_TIME 60, LEAK\_ALARM\_TIME 20, TDC 7200 s. Source: Dragino WL03A-LB/LS §2.3.2._

![WL03A FPort 2 live leak status decoded in TTN](https://wiki.dragino.com/assets/images/image-20230613133957-1-2cebfb6342b665ef4208888ee9fefc36.png)

_An FPort 2 frame decoded as SUM, NO LEAK, WATER\_LEAK\_TIMES 2, LAST\_WATER\_LEAK\_DURATION 13 s with TDC NO and timestamp 2023-06-13 03:36:10. Source: Dragino WL03A-LB/LS §2.3.3._

![WL03A FPort 3 history string decoded in TTN](https://wiki.dragino.com/assets/images/image-20230626112117-1-e40ffd618e86b20d96a04963474fcda7.png)

_The DATALOG string from the five-entry history poll, beginning `SUM,YES,FALSE,NO LEAK,4,0,2023-06-26 03:08:12` and continuing with the later leak and no-leak records. Source: Dragino WL03A-LB/LS §2.3.4._

### Package contents, packing and the ACT button

§8 lists: **WL03A-LB or WL03A-LS × 1**, **1 × 1 m water leak cable**, **1 × termination end**. The dimension and weight fields are printed as blanks (`Device Size: cm`, `Device Weight: g`, `Package Size / pcs : cm`, `Weight / pcs : g`), so weigh the parcel yourself if freight matters. No USB adapter, SMA antenna spanner, sealant or extra cable is listed; the LB antenna is already fitted in the product photo, the LS has no external antenna.

The ACT button and LEDs follow §1.6. A **1–3 s** press sends an uplink and blinks the blue LED once; BLE is then active for up to 60 s for configuration. A press longer than **3 s** activates the node: the green LED fast-blinks five times, the unit enters OTA mode for 3 s, then starts OTAA join; a solid green LED for 5 s means joined. **Five presses** deactivates it into deep sleep (red LED solid for 5 s). An LS unit with a dark LED may simply have its battery protection latched — expose the solar panel to sunlight first (FAQ 6.1).

### Uplink payload: bytes, sentinels and worked decodes

The WL03A uses four FPorts: FPort 2 for the live leak frame, FPort 5 for status, FPort 4 for configuration and FPort 3 for stored records. All multi-byte integers are big-endian and all timestamps are Unix seconds in UTC; a browser decoder may print them in local time.

**FPort 5 — device status (7 bytes).** Byte 0 is `0x1D` (model), bytes 1–2 firmware (for example `01 00` = v1.0.0), byte 3 band (`01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`–`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869), byte 4 sub-band (AU915/US915 `00`–`08`, CN470 `0B`–`0C`, others `00`) and bytes 5–6 battery in mV. The manual’s worked values are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV; the TTN capture in §2.3.1 shows 3.726 V, v1.0.0, EU868, `SENSOR_MODEL` WL03A-LB and `SUB_BAND` NULL. Sent once after join, then every 12 h, or on request with `26 01`. The frame also carries the LoRaWAN `DeviceTimeReq`.

**FPort 4 — configuration report (8 bytes).** `TDC` (3 bytes, seconds) · `Disalarm` (1) · `Keep status` (1) · `Keep time` (2, seconds) · `Leak alarm time` (1, minutes). The factory TDC is `0x001C20` = 7200 s, `Disalarm` defaults to 0, and the leak-alarm repeat defaults to `0x0A` = 10 minutes. It is sent only after downlink `26 02`; the §2.3.2 TTN capture shows `DISALARM 0, KEEP_STATUS 1, KEEP_TIME 60, LEAK_ALARM_TIME 20, TDC 7200` from payload `00 1C 20 …`.

**FPort 2 — live leak status (11 bytes).** Byte 0 is Status & Alarm: bits 7:6 reserved, bits 5:4 reserved, **bit 3 count mod** (0 = leak count since factory, 1 = since the last FPort 2), **bit 2 TDC flag** (1 = a scheduled interval packet), **bit 1 alarm** (see the timeout trigger) and **bit 0 status** (1 = leak, 0 = no leak). Bytes 1–3 are the total leak count (`0x000000`–`0xFFFFFF`, up to 16,777,215), bytes 4–6 the last leak duration in seconds and bytes 7–10 the Unix timestamp. The §2.3.3 capture decodes `WATER_LEAK_STATUS NO LEAK`, `WATER_LEAK_TIMES 2`, `LAST_WATER_LEAK_DURATION 13` s with `TDC NO` and `CMOD SUM`.

**FPort 3 — historical leak records (11 bytes each).** Each entry has the same layout as FPort 2, with the flags byte gaining **bit 7 = reserve** and **bit 6 = poll message flag**. The node packs as many entries as the data rate allows: in the US915 example DR0 carries one entry (11 bytes), DR1 four entries (44 of 53), DR2 eleven entries and DR3 twenty-two. Poll with `31 <start:4> <end:4> <interval:1>`; the manual’s `31 64 99 01 10 64 99 01 4C 05` returns five entries — `SUM, NO, FALSE, NO LEAK, 4, 0, 2023-06-26 03:08:12` through `PART, NO, FALSE, NO LEAK, 0, 18, 2023-06-26 03:08:58` — and an empty window returns 11 zero bytes, which a stock decoder may render as 1970. Note the manual labels the timestamps 2023-06-26 while the decoder string prints `TIME: 2023-06-26 03:08:12` from `0x6499014A`; the same vector is used for both.

**Datalog and clock.** The node acknowledges every uplink itself (Confirmed mode) but never retransmits on a missed ACK: it marks the record non-ACK and resends all stored records at 10 s intervals once a later ACK shows the network is back. Enable `SYNCMOD=1` (default) and `PNACKMD=1`; the server must answer LoRaWAN 1.0.3 `DeviceTimeReq` (TTN v3, ChirpStack and Loriot do; TTN v2 discards the frame). `SYNCTDC` defaults to 10 days. Set time with `AT+TIMESTAMP=1611889405` or downlink `3060137afd00` = 2021-01-29 03:03:25 UTC, or let the 12-hourly status frame carry the request.

### Configuration: AT commands and downlinks

The WL03A uses the shared DLWS-005 LoRaWAN commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) plus leak-specific controls. Configure over BLE (recommended, 60 s window after an ACT press), UART TTL or LoRaWAN downlink.

| Task                               | AT command               | LoRaWAN downlink                                                          |
| ---------------------------------- | ------------------------ | ------------------------------------------------------------------------- |
| Uplink interval                    | `AT+TDC=<ms>`            | `01` + 3 bytes seconds (`0100003C` = 60 s, `0100001E` = 30 s)             |
| Auxiliary 5 V dwell                | `AT+5VT=<ms>`            | `07` + 2 bytes (`0701F4` = 500 ms, `070000` = 0)                          |
| Disable state-change uplinks       | \`AT+DISALARM=1          | 0\`                                                                       |
| Set clock                          | `AT+TIMESTAMP=<unix>`    | `30` + 4 bytes (`3060137AFD00`)                                           |
| Time sync                          | `AT+SYNCMOD=1[,tz]`      | `28 01`, `28 01 08`, `28 01 F4`, `28 00`                                  |
| Timeout alarm                      | `AT+TTRIG=<state>,<sec>` | `A9` + state + 2-byte timeout (`A9 01 00 1E` = 1,30; `A9 00 00 00` = off) |
| Leak count mode                    | \`AT+COUNTMOD=0          | 1\`                                                                       |
| Leak alarm repeat                  | `AT+LEAKALARM=<min>`     | `0C 0A` (10 min) / `0C 00` (off)                                          |
| State-change debounce              | `AT+DETEDELAY=<ms>`      | `0D` + 2 bytes (`0D 00 32` = 50 ms, `0D 00 00` = off)                     |
| Clear leak count and last duration | `AT+CLRC`                | `A6 01`                                                                   |
| Preset leak count                  | `AT+SETCNT=<n>`          | `A5` + 3 bytes (`A5 00 00 64` = 100)                                      |
| Status / config request            | —                        | `26 01` → FPort 5; `26 02` → FPort 4                                      |
| History poll                       | —                        | `31` + start(4) + end(4) + interval(1)                                    |

**Interval and the 5 V rail.** `AT+TDC` and downlink `01` carry the same interval in different units: AT uses milliseconds, the downlink seconds. The `AT+TDC=?` example answers `30000 ms` although §2.1 and FPort 4 give 7200 s, so query the unit before changing it. `AT+5VT` holds the auxiliary 5 V output for the configured milliseconds before each sample (`0` default, `1000` = 1 s); the supplied passive leak cable does not need it.

**Disalarm, count mode and debounce.** `AT+DISALARM=1` sends only at the TDC interval; `0` (default) also sends on every leak or no-leak transition. `AT+COUNTMOD=0` reports the leak count since factory, `1` reports the count since the last FPort 2 uplink (the flags byte bit 3 then reads PART). `AT+DETEDELAY=50` (default) requires the new state to persist for 50 ms before it is accepted; `0` disables that filter and makes chatter on a wet cable more likely to toggle the status.

**Timeout alarm, leak alarm and clearing.** `AT+TTRIG=1,30` raises the alarm bit when the state changes from no leak to leak and stays leaked for 30 s; `AT+TTRIG=0,30` raises it when the state changes from leak to no leak and stays dry for 30 s; `AT+TTRIG=0,0` disables the feature (default). Downlink `A9 aa bb cc` carries the monitored state in `aa` and the timeout in `bb cc` seconds. `AT+LEAKALARM=10` (default) sends a confirmed uplink every 10 minutes while the leak persists; `0` disables it. `AT+CLRC` (`A6 01`) clears both the leak counter and the duration of the last leak, and `AT+SETCNT=100` (`A5 00 00 64`) presets the counter — useful when replacing a controller without resetting a dashboard’s history.

**Redundant length in §2.4.** The decoder file reference is `dragino-end-node-decoder/WL03A-LB`. BLE stays open for 60 s after a manual uplink or activation; a 1–3 s ACT press sends an uplink and opens BLE, a press over 3 s activates the node and starts the join.

### Downloads and technical documents

| Resource                             | Link                                                                                     |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| WL03A-LB decoder folder              | https://github.com/dragino/dragino-end-node-decoder/tree/main/WL03A-LB                   |
| Full decoder repository              | https://github.com/dragino/dragino-end-node-decoder                                      |
| Current WL03A-LB/LS manual           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/wl03a-lb/ |
| End-device AT and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/        |
| BLE configuration guide              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/           |
| OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/          |
| Battery life calculation             | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                             |
| Firmware downloads                   | https://www.dropbox.com/sh/qs74jsd0zecdk3q/AADHPJ4Sl6z980Cg-rCdzgeza?dl=0                |
| Dragino support                      | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                     |

The product folder is the authority for the decoder version; the model byte is `0x1D`. Firmware and OTA tools are the place to check which band build is installed before relying on the status byte.

### Frequently asked questions

**Do I need to buy a cable?** The box already contains a 1 m water leak cable and a termination end (§8). Buy `DR-WLN-5M` or `DR-WLN-10M` only for a longer run; the combined length may not exceed 30 m, and extending beyond 1 m requires another sensing cable, not a plain lead.

**How long can the leak cable be?** 30 m maximum combined (§1.2, §6.2). The FAQ explains that longer cable adds resistance and increases detection error, and that reliability beyond 30 m cannot be guaranteed. Retailer “WL03-Kabel” is a non-sensing extension lead.

**Why do I get a flood of uplinks when the floor dries?** `Disalarm` is 0 by default, so every leak/no-leak transition sends an uplink. The manual warns that high-frequency transitions “will cause lots of uplink and drain battery very fast”. Set `AT+DISALARM=1` if you only need the periodic frame, or raise `AT+DETEDELAY`.

**Why is the leak counter PART rather than SUM?** `AT+COUNTMOD=1` makes the counter count leaks since the previous FPort 2 uplink, so the decoder labels it PART. Set `AT+COUNTMOD=0` for the count since factory (SUM).

**What is the alarm bit for?** It is the timeout alarm set by `AT+TTRIG`. With `AT+TTRIG=1,30` the alarm bit is set when the state changes to leak and is still leaking 30 s later. It is not a water-presence alarm; for plain presence read bit 0 (status).

**Why is the timestamp 1970 or eight hours off?** 11 zero bytes from an empty history window decode as 1970 in some decoders, and Unix timestamps are UTC while a browser prints local time. Set time with `AT+TIMESTAMP` or let `DeviceTimeReq` work on a LoRaWAN 1.0.3 server.

**What does “keep status” and “keep time” in FPort 4 mean?** They are the configured values of the timeout-alarm feature (`AT+TTRIG`), i.e. the monitored state and its timeout in seconds — not a storage setting.

**Why is there no LED on the LS after storage?** The Li-ion protection circuit may have latched. Expose the solar panel to direct sunlight, then press ACT for 1–3 s or over 3 s to activate (FAQ 6.1).

**How do I clear the stored leak count?** `AT+CLRC` or downlink `A6 01` clears the leak count and the duration of the last leak; `AT+SETCNT=<n>` or `A5` + 3 bytes presets the counter instead.

**What is the difference between FPort 2 and FPort 3?** FPort 2 is the live 11-byte frame on the interval or a state change; FPort 3 is a pack of stored 11-byte entries fetched with a `31` poll. FPort 3 adds the poll flag in bit 6 and reserve in bit 7; never pass a history frame to the live decoder.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino WL03A-LB/LS rope-type water leak controller is a LoRaWAN 1.0.3 Class A rope-type water leak controller that measures the resistance of a sensing cable and reports leak state, leak count, last leak duration and a timestamp on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino WL03A-LB/LS rope-type water leak controller the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `wl03a-leak`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The WL03A joins with OTAA and runs Class A. After a successful join it sends FPort 5 status, then the FPort 2 leak frame; configuration and history requests wait for the next uplink because the receiver sleeps between cycles. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, JoinEUI and AppKey from the label, and confirm the first FPort 5 frame before judging the leak reading.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/WL03A-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the 11-byte live leak frame, **FPort 5** is the seven-byte status sent after join and every 12 hours, **FPort 4** is the eight-byte configuration report sent only after downlink `26 02`, and **FPort 3** is the stored record set returned after a `31` history poll. The decoder must dispatch on FPort: a parser that sends every frame through the FPort 2 path will misread status and history. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 2 hours by default (§1.1, §2.1 and FPort 4 default `0x001C20` = 7200 s), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds; the manual’s `AT+TDC=?` example answers 30 s, so read the actual reply rather than assuming the default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The -LB unit uses an **8500 mAh Li-SOCl₂** ER26500 + SPC1520 pack; the -LS uses a solar panel with a **3000 mAh Li-ion** cell. Published figures are **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm (82 mA at +14 dBm), 130 mA continuous and 2 A for one second. For 12 periodic uplinks per day at a 2-hour interval and 0.3 s of radio airtime:

`5 µA × 24 h = 0.12 mAh/day` asleep.

`125 mA × 12 × 0.3 s ÷ 3600 = 0.125 mAh/day` transmitting.

The radio-plus-sleep total is `0.245 mAh/day`, or about `95 years` on 8500 mAh if nothing else drew current. That is a **floor**, not a forecast: the manual claims up to 5 years and publishes no full test conditions. Leak events (each an extra uplink when `Disalarm` is 0), `LEAKALARM` repeats every 10 minutes while leaking, confirmed retries, cold weather, self-discharge below 1 %/yr and the sensing front end will dominate. Measure a week before promising years.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget. The sensing cable itself draws almost nothing, but the node re-reads the cable on every interval and on every state change. With `AT+DISALARM=0` a wet floor that flickers between leak and no-leak can produce an uplink per transition — the manual warns this “will cause lots of uplink and drain battery very fast”. Alarm repeats, confirmed frames and cold weather therefore matter more than the radio sleep current. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The controller is usually mounted on a wall, in a riser or inside a plant room, with the braided cable laid along the floor. Keep the antenna vertical and off metal pipework; 55.8 dB of free-space margin disappears through a steel cupboard or a concrete plant room. Lay the sensing cable on the floor as the manual shows, keep the termination end fitted at the far end, and leave a drip loop where the yellow lead enters the enclosure gland.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` controls the auxiliary 5 V output duration before a sample: the node enables the rail, waits the configured time, reads the water-leak input and closes the output. `AT+5VT=?` reports `0` as the default; a non-zero setting such as `AT+5VT=1000` holds the rail for 1 s. The supplied passive sensing cable does not need the rail. Changing the interval is a trade-off: 2 hours is the factory value and matches the 12-hourly status; shorter intervals give finer resolution for the counter but scale airtime and current proportionally. `AT+LEAKALARM=10` adds a confirmed uplink every 10 minutes for as long as the leak persists — generous for a building leak, expensive for a cable that sits wet for a week.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino WL03A-LB/LS rope-type water leak controller; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge or short the Li-SOCl₂ -LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The -LS Li-ion pack can enter protection after storage; put the solar panel in direct sunlight to wake it before calling the unit dead. Replace only with the specified ER26500 + SPC1520 pack, keep polarity correct and reseat the gasket. Disconnect the sensing cable before working on the enclosure and keep the termination end fitted so water cannot enter the braid.

### Deployment scenarios

#### Server room or basement floor leak monitoring

Lay the sensing cable along the floor around the air-conditioning units, pipe risers or the low corner of a server room, with the termination end fitted at the far end and the controller on the wall above the flood line. Choose WL03A-LB for a site without power and WL03A-LS for a lit plant room. Leave the default 2-hour interval, keep `Disalarm` 0 so a leak is reported immediately, and set `AT+LEAKALARM=10` so a continuing leak re-reports every 10 minutes.

**What to verify**: first FPort 5 status (model `0x1D`, battery above 2.8 V), a manual wet-cloth test that flips bit 0 and increments the counter, the cable length stays under 30 m, and the FPort 2 timestamp matches UTC.

#### Pulse-meter style counting with Disalarm and COUNTMOD

Where the leak contact is treated as a counter — for example a tipping-bucket or float switch wired to a cable break — set `AT+DISALARM=1` so only periodic uplinks are sent and `AT+COUNTMOD=1` so each FPort 2 carries the count since the previous uplink. Clear the counter with `AT+CLRC` at commissioning and note the starting total.

**What to verify**: the counter increments on each event, the decoder shows PART, the interval is short enough to resolve events, and the airtime budget tolerates the chosen interval.

#### Warehouse or cold-store long perimeter run

Use one WL03A-LS with 5 m or 10 m sensing cable sections joined to cover a long floor line, staying under 30 m, and mount the solar panel where it sees daylight. Remember that the cable reports presence only, so divide long runs into separate controllers where the operator needs a zone.

**What to verify**: total cable length, connector tightness, panel orientation, and that a wet test at the far end still trips the node (a break in the cable is not a leak).

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino WL03A-LB/LS rope-type water leak controller. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                             |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Leak never detected                          | Sensing cable not the braided type, termination end missing, or cable cut/loop broken    | Use `DR-WLN` sensing cable, fit the termination end, and test with a wet cloth across the braided section                                                                                       |
| Leak stays ON after drying                   | Water trapped in the braid, or `DETEDELAY` filtering a slow change                       | Dry the cable, wait for the next interval, check the debounce value; replace a contaminated cable section                                                                                       |
| Leak reports but no count change             | `COUNTMOD` set to 1 (increments only between periodic uplinks) or counter cleared        | Read bit 3 of the status byte; use `AT+COUNTMOD=0` for a factory count; check `AT+CLRC` was not just sent                                                                                       |
| Uplinks far more frequent than 2 h           | `Disalarm` is 0 and the contact is chattering, or `LEAKALARM` repeat                     | Set `AT+DISALARM=1` or raise `AT+DETEDELAY`; set `AT+LEAKALARM=0` if continuous alarms are not wanted                                                                                           |
| Interval not what the manual says            | `AT+TDC=?` reports 30 s in the manual while §2.1 states 7200 s                           | Read back `AT+TDC=?` and the FPort 4 report; the downlink uses seconds, the AT command milliseconds                                                                                             |
| Datalog timestamps look wrong                | Node never received `DeviceTimeReq` or `AT+TIMESTAMP`                                    | Use a LoRaWAN 1.0.3 server, set `SYNCMOD=1`, or set the clock explicitly with `AT+TIMESTAMP`                                                                                                    |
| History poll returns all zeros               | No records in the requested window                                                       | Widen the `31` poll window; 11 zero bytes is the documented “no data” reply                                                                                                                     |
| Alarm bit never sets                         | `AT+TTRIG` is at default `0,0` (disabled)                                                | Configure `AT+TTRIG=1,<sec>` or `A9 01 00 <sec>` and confirm the state holds for the timeout                                                                                                    |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                             |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                            |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x1D`, firmware, band, sub-band and battery (for example `0x0B45` = 2.885 V) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                           |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                              |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                 |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                        |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                               |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                   |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                              |

### References and validation

This page was written from the Dragino Documentation Center article **WL03A-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/wl03a-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino WL03A-LB/LS rope-type water leak controller was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them. First, `AT+TDC=?` is documented to answer `30000 ms = 30 s`, while §1.1, §2.1 and the FPort 4 factory value `0x001C20` all state a 2-hour (7200 s) interval. Second, the timeout-alarm text calls the flag “the second bit of 1st byte”, which is bit 1 — consistent with the FPort 2 table but easy to misread as bit 2. Third, the `Disalarm` description says the mode is “normally use for pulse meter application”, wording carried over from the pulse-counter (CPL03) manual, and the `AT+TTRIG` description mentions “door opening too long”, wording carried over from the door-sensor (DS03A) manual. Fourth, §1.2 lists eight bands without CN779, while §7 adds CN779 as an order code and the FPort 5 band map recognises KZ865, RU864, AS923-1/2/3 and MA869 that §7 does not offer. Fifth, §7 offers only the 1 m sensing cable in the box but `DR-WLN` in 1/5/10 m separately — the workbook also lists a non-sensing “WL03-Kabel” extension lead that the manual does not describe. Sixth, the downlink table calls `0x0D` “timeout” while it is the millisecond debounce (`AT+DETEDELAY`). Seventh, the packing dimensions and weights are empty placeholders. Eighth, the `AT+DETEDELAY` minimum/maximum range is not published, and the `AT+SYNCMOD=1,-12` example uses `0x28 01 F4` for a negative time zone whose two’s-complement value is not explained. Ninth, the manual calls the product a “None-Position Rope Type Water Leak Controller” (sic) and never states an enclosure IP rating. Tenth, the §2.3.4 text labels the decoded timestamps 2023-06-26 while the hex epoch also appears in TTN captures as the same date; use the raw epoch if it matters.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL04 leak sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino WSC2 weather station](dragino-wsc2-weather-station-transmitter.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
