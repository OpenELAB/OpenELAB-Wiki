---
description: >-
  Dragino LWL02 LoRaWAN water leak sensor guide: two external probes, 2 x AAA
  LR03 battery life, 10-byte FPort 2 payload with leak count, duration and
  alarm, downlinks 0x01-0xA9, AT commands, sub-band f
keywords:
  - Dragino LWL02
  - LWL02 water leak sensor
  - LWL02 LoRaWAN
  - Dragino leak sensor AAA battery
  - LWL02 FPort 2 decoder
  - LWL02 AT commands
  - LWL02 payload decoder
  - LoRaWAN water leak detection
  - LWL02 downlink 0xA7
  - LWL02 subband AT+CFREQBANDMASK
  - Dragino LWL02 troubleshooting
  - LWL02 alarm timeout AT+TTRIG
  - LWL02 battery replacement
  - Dragino LWL02 price EU868
  - LoRaWAN leak sensor 2 to 10 years battery
---

# Dragino LWL02 LoRaWAN Water Leak Sensor: AAA Battery, Payload, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **LWL02** LoRaWAN water leak sensor, ordered as `LWL02-XXX` (XXX = EU433, EU868, KR920, CN470, AS923, AU915, US915 or IN865). It is the AAA-powered enclosure with **two external 316 stainless-steel probes** on leads and a 10-byte FPort 2 payload. It is **not** the LWL04 (a CR123A triangular puck with three bottom contact posts) and not the rope-type WL03A controller. The manual has **no BLE** and no ACT button: the only local interfaces are the RESET button and the UART programming port. Since the LDWS v2.4 PCB the RESET hole, LED window and arrow marking changed — check §1.7 before ordering a replacement enclosure.
{% endhint %}

### What Dragino LWL02 water leak sensor is — and what it is not

The LWL02 is a **two-probe water leak sensor** in a screwless white enclosure powered by two AAA cells. Two external metal probes — 316 stainless steel, on flying leads — are the sensing element: when water bridges them the contact closes, the node records a water leak event and sends an uplink. The manual calls it a LoRaWAN Class A device built on an **SX1262** radio, delivered with a DevEUI, AppEUI and AppKey printed on the label sticker so that it joins by OTAA as soon as the batteries are fitted.

**What it reports.** A single 10-byte FPort 2 frame carries, in order: a 14-bit battery voltage, a status byte whose bit 6 is the water-leak state, a `MOD` byte that is `0x02` for a leak frame, a 24-bit total leak-event counter, a 24-bit duration in minutes for the most recent leak, and a 1-byte alarm field. The manual lists four uplink triggers: a **keep-alive** once per day, an **emergency event** when a leak is detected, a **periodic update every 10 minutes while in a leak state**, and a message when the node returns from leak to no-leak. The two event-driven messages can be switched off with `AT+DISALARM=1` or downlink `A7 01`, in which case the node still counts the events and reports them at the next periodic uplink.

**Configuration.** Parameters are changed by AT commands over a USB-to-TTL adapter at 115200 baud (password `123456`) or remotely by LoRaWAN downlink: keep-alive interval (`0x01`), reset (`0x04`), confirmed mode (`0x05`), clear counting (`0xA6`), alarm enable (`0xA7`), ADR/DR (`0xA8`) and alarm timeout (`0xA9`). Firmware is upgraded through the programming port; the LWL02 **uses the same firmware image as the LDS02** door sensor, which is why parts of the manual speak of “door open status” and “door open events”.

**What it is not.** It is not the **LWL04**, which is a CR123A triangular puck with three contact posts on its base and a different, larger payload; it is not the **WL03A**, which uses a braided sensing cable; and it does not measure level, depth or temperature. The body is not waterproof — only the probes may be submerged — and there is no BLE radio, no display and no history/datalog port. With the default `Disalarm=0` every leak start and every leak end costs an uplink, so a chattering probe on a wet floor can dominate the energy budget.

### Variant, probe and order-code matrix

One enclosure, one radio, eight order-code bands, two hardware revisions and no solar option.

| Item               | Order code                                                                | Notes                                                     |
| ------------------ | ------------------------------------------------------------------------- | --------------------------------------------------------- |
| LWL02, EU868       | `LWL02-EU868`                                                             | the SKU stocked by all three retailers in the workbook    |
| LWL02, other bands | `LWL02-EU433`, `-KR920`, `-CN470`, `-AS923`, `-AU915`, `-US915`, `-IN865` | §8 order list                                             |
| RU864              | —                                                                         | listed in §1.2 features but absent from the §8 order list |
| Hardware revision  | old PCB vs LDWS v2.4 PCB                                                  | new RESET pinhole and LED window, embossed arrow (§1.7)   |
| Probes             | 2 external probes, 316 stainless steel                                    | old and new probe shapes drawn in §1.5.2                  |
| Battery            | 2 x AAA LR03                                                              | replaceable; not included in the packing list             |

`XXX` is the band, and each band needs the matching firmware image; §7.2 says the way to change region is to flash the image for the required band. The §1.2 feature list names nine bands (including RU864) while the §8 ordering table sells eight. The battery is not a `-LB`/`-LS` choice: the LWL02 is battery-only, with no solar variant and no external DC input.

The **hardware revision** is identified from the outside (§1.7.1): the **new** version has a larger RESET hole, a thinner circular LED window under it and an edge-embossed arrow; the **old** version has a smaller hole where the LED used to be, a small LED hole above it and a fully recessed arrow. On the old version the RESET button is inside the enclosure and needs the case opened; on the new version a thin pin presses it through the hole (§1.7.2). No other accessory is listed: the manual draws a double-sided adhesive pad as included (§3) and the bottom lid has two screw holes, but there is no bracket, no cable gland and no `DR-*` probe option.

### Official specifications

| Parameter             | Official figure                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN Class A v1.0.3, OTAA                                                                                     |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865, RU864 (§1.2); §8 order list has eight, without RU864     |
| Radio                 | SX1262 LoRa core                                                                                                 |
| Supply                | 2 x AAA LR03 batteries, replaceable                                                                              |
| Battery life          | 16,000–70,000 uplink packets ⇒ “2 to 10 years”                                                                   |
| Low-battery threshold | platform reports 2.1 V (§5.1)                                                                                    |
| Operating temperature | −10…50 °C with a standard AAA cell, −40…60 °C with a special AAA cell such as Energizer L92 (§1.3, §7.6)         |
| Sensor                | two external metal probes, 316 stainless steel, short circuit in water                                           |
| Ingress               | body **not waterproof**; only the probes are immersed (§3)                                                       |
| Uplink                | 10-byte FPort 2 frame; keep-alive daily, emergency on leak, repeat every 10 min while leaking, event on leak end |
| Configuration         | AT commands over UART TTL (115200, password 123456) and LoRaWAN downlink; no BLE                                 |
| Firmware              | shared with LDS02; upgrade through the programming port / image update (§1.6, §7.1)                              |
| Order code            | `LWL02-XXX`, XXX = band                                                                                          |

The manual does **not** print an RF output power or receiver sensitivity for the LWL02. The +22 dBm / −139 dBm figures used in the worked link-budget example on this page are the standard SX1262 figures Dragino quotes on the sibling DLWS-005 manuals; treat them as a family planning value, not a figure from this document. “IP65” and similar ratings do not appear for this product at all — the manual only says the main body is not waterproof.

### Specifications the manual does not publish

The LWL02 page gives no **dimensions or weight in text** (the terminal and probe sizes are drawings only in §1.5), no **RF output power or receiver sensitivity**, no **IP or IK rating**, no **sleep and transmit current consumption** (the §5.2 power section just links to Dragino's generic battery-life guide), no **factory value for the keep-alive interval** (only “once per day” in prose and the `0100003C` = 60 s example), no **water detection threshold, response time or minimum conductivity**, no **probe lead length**, no **flash capacity** (there is no datalog on this model), no **expected life of the probes**, and no **battery model in the packing list**. §1.6 also gives the firmware as a shared LDS02 image with no version number, so the installed version cannot be read from a published status frame.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook lists the LWL02 at three EU868 retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer                       | Listing        | Price                       | What it is                                     |
| ------------------------------ | -------------- | --------------------------- | ---------------------------------------------- |
| EXP-Tech                       | `LWL02-EU868`  | €14.80                      | LoRaWAN leak sensor, EU868                     |
| IoT-Shop                       | `DG-LWL02-868` | €18.92                      | LoRaWAN leak sensor, EU868                     |
| Antratek                       | `LWL02-EU868`  | €23.74 incl. / €19.95 excl. | LoRaWAN leak sensor, EU868                     |
| EXP-Tech / IoT-Shop / Antratek | LWL04          | €20.00 / €23.68 / €24.95    | different product (CR123A puck), excluded here |

The three LWL02 rows are the same product at three price points; the €14.80 EXP-Tech row is well below the other two, so confirm stock and that the listing really ships the external-probe LWL02. The workbook also lists the **LWL04** at each retailer — that is the separate CR123A puck with three bottom posts, not an LWL02 variant. No retailer lists spare probes, AAA cells or the adhesive pad, and the workbook has no other-band rows.

### The official illustrations: what each figure shows

![Dragino LWL02 water leak sensor with its two external probes](https://wiki.dragino.com/assets/images/image-20250207150946-1-f3969e78884c3bd50cf6dbc42b799467.jpeg)

_The LWL02 terminal node: screwless white enclosure with its two external stainless-steel probes on leads (the only wetted part). Source: Dragino LWL02 §1.1._

![LWL02 old-version probe drawing](https://wiki.dragino.com/assets/images/1751435918793-943-82151661e34c1d7e633c22a49ebae83d.png)

_The old-version probe outline and dimensions for the LWL02 (§1.5.2); the metal probe is 316 stainless steel. Source: Dragino LWL02 §1.5.2._

![LWL02 new-version probe drawing](https://wiki.dragino.com/assets/images/1751449168085-179-db1f7e9758fb8ec9aaee2c8c29eab0b3.jpg)

_The new-version probe outline; compare with the old drawing when ordering a replacement probe. Source: Dragino LWL02 §1.5.2._

![LWL02 old and new enclosure comparison](https://wiki.dragino.com/assets/images/image-20250507161458-4-fd2d5e6ef9ed47305c45b45c30dd137d.jpeg)

_How to tell the hardware revisions apart: RESET hole size, LED window and the embossed versus recessed arrow on the housing. Source: Dragino LWL02 §1.7.1._

![LWL02 RESET button access on the new version](https://wiki.dragino.com/assets/images/image-20250507172832-6-6ead21b278abc0aaecd13d803bc301bc.png)

_On the LDWS v2.4 PCB the RESET button sits behind a pinhole and can be pressed with a thin pin without opening the case; the old version needs the case opened. Source: Dragino LWL02 §1.7.2._

![LWL02 screw fixing through the bottom lid](https://wiki.dragino.com/assets/images/image-20231222114059-1-4e1f7747006699d0056742737e63d8f4.jpeg)

_Fixing with screws: remove the bottom lid, fix it to the surface through the two holes, then clip the top back on until it clicks. Source: Dragino LWL02 §3._

![LWL02 wall installation with the probes in the drip zone](https://wiki.dragino.com/assets/images/image-20220608144447-4-d818610d676fc4d9b728e0c17eaae646.png)

_The recommended wall installation: the body stays dry above the water line while the probes are positioned where water would collect — the body is not waterproof. Source: Dragino LWL02 §3._

![LWL02 how it works: probes, OTAA and uplink](https://wiki.dragino.com/assets/images/image-20230426084834-1-2d08515ad171ffeaa78fda6161717b08.png)

_The LWL02 block diagram: two probes short in water, the node sends an OTAA-joined Class A uplink, and the label keys identify the device. Source: Dragino LWL02 §4.1._

![LWL02 network architecture with gateway, The Things Stack and ThingsEye](https://wiki.dragino.com/assets/images/lwl02-tts-feff546a6470b07d5ee89a98456053a3.jpg)

_The documented reference architecture: LWL02 → LoRaWAN gateway (for example LPS8N) → The Things Stack → ThingsEye, with downlinks returning the same path. Source: Dragino LWL02 §4.2._

![LWL02 FPort 2 alarm payload example in the decoder](https://wiki.dragino.com/assets/images/1654672186477-234-793315282fe72c5cffc822760f6547c8.png)

_The §4.3.6 worked alarm example: byte 9 masked with `0x01` gives the alarm status (0 or 1). Source: Dragino LWL02 §4.3.6._

![LWL02 downlink payload sent from The Things Stack console](https://wiki.dragino.com/assets/images/1654673412319-976-62e359b8d66dd23c8077c6c96ef492f3.png)

_Sending a downlink from The Things Stack: port, payload and confirmation settings, as used for `0x01`, `0xA6`, `0xA7`, `0xA8` and `0xA9`. Source: Dragino LWL02 §4.4._

![LWL02 AAA LR03 battery example](https://wiki.dragino.com/assets/images/1654675278044-307-3bfcb5fad1e05916e1af991e3aa9942c.png)

_The AAA LR03 cell the manual shows for the LWL02: two are fitted in series and are replaceable when the platform reports about 2.1 V. Source: Dragino LWL02 §5.1._

![LWL02 USB-to-TTL adapter connected for AT commands](https://wiki.dragino.com/assets/images/image-20221226104917-1-d50f3b3f309328cd4e51e74e0b2d89f6.png)

_Accessing AT commands: a USB-to-TTL adapter on the UART programming port at 115200 baud, password 123456, then `AT+CLPM=1` to return to low power. Source: Dragino LWL02 §6.1._

### Package contents, packing and the ACT button

§9 lists a single item: **LWL02 x 1**. No screws, no USB-TTL adapter, no bracket and no battery are named in the packing list. §3 does say a **double-sided adhesive pad is included** and the bottom lid has **two holes for screws** if you prefer to fix it that way (screw the bottom lid to the surface first, then clip the top on until it clicks).

There is **no ACT button** on the LWL02. Power-on is the battery: open the enclosure and insert **2 x AAA** cells (§2), and the LED blinks. §1.7.2 defines what the **RESET** button does — “restart the device through the physical reset button … suitable for rapid restart when the equipment malfunctions” — pressed through the pinhole on the new hardware and inside the case on the old one. The LED table is: power-on **green 1 s, red 1 s, blue 1 s**; joined successfully **green 5 s**; uplink sent **green blink once**; downlink received **blue blink once**. If the device does not join within a reasonable period the manual tells you to remove the battery to conserve power. When replacing cells, §5.1 warns the enclosure has no screws (open it from the middle seam with a nail), the polarity must be right, the cells must be new AAA LR03 and their surfaces must not be damaged.

### Uplink payload: bytes, sentinels and worked decodes

The LWL02 has one uplink port, **FPort 2**, and a fixed 10-byte frame. All multi-byte integers are big-endian.

| Size (bytes) | 2            | 1                   | 3                          | 3                              | 1            |
| ------------ | ------------ | ------------------- | -------------------------- | ------------------------------ | ------------ |
| Field        | Status & BAT | MOD (always `0x02`) | Total\_water\_leak\_events | Last water leak duration (min) | Alarm status |

**Battery and status word (bytes 0–1).** The battery voltage is `(byte0 << 8 | byte1) & 0x3FFF`, in millivolts. The manual's worked values are `0x0B88 & 0x3FFF` = **2952 mV** and `0xD152 & 0x3FFF` = **4434 mV** — the second is 4.4 V, which two AAA cells cannot produce, so it is a copied LDS02 (3.6 V Li-SOCl₂) example; expect 2.6–3.2 V on a healthy LWL02. Two flags live in the top bits of byte 0 and are not part of the masked battery value: **bit 7 (`0x80`) is the door-open status** and **bit 6 (`0x40`) is the water leak status**. The manual's check is `byte0 & 0x40`: `0x0B` → no leak (0), `0xD1` → leak (1). §4.3.2 labels this bit `DOOR_OPEN_STATUS` because the LWL02 runs the shared LDS02 firmware.

**MOD byte (byte 2).** Always `0x02` for a water-leak frame (§4.3.3). The published decoder also understands `1` (door frame: open status, count, duration, alarm) and `3` (both statuses plus the alarm) because the same payload layout is shared with the LDS02.

**Total\_water\_leak\_events (bytes 3–5).** A 24-bit counter, up to 16,777,215 events. The manual's examples: `00 00 93` = **147** events and `00 00 00` = 0. Clear it with `AT+CLRC`/`A6 01`, which the manual says “resets both the count numbers and the time”.

**Last water leak duration (bytes 6–8).** A 24-bit value in **minutes**: `00 00 25` = **37 minutes**, `00 00 01` = 1 minute. This is the duration of the most recent leak event, not a running total.

**Alarm (byte 9).** Bit 0 is the alarm status: `01` → 1, `00` → 0 (§4.3.6). It is raised by the timeout alarm in §4.6: with `AT+TTRIG=1,30` the node sets the alarm bit when the state has been “open” (leaking) for more than 30 s. The default is disabled.

**Decoder behaviour.** The TTS decoder (`LWL02/lds01_02_payload_ttn_v1.5.txt` in the dragino-end-node-decoder repository) computes `BAT_V = ((bytes[0]<<8 | bytes[1]) & 0x3FFF)/1000`, `WATER_LEAK_STATUS = bytes[0] & 0x40`, `ALARM = bytes[9] & 0x01`, and for `MOD == 2` returns `WATER_LEAK_TIMES` and `LAST_WATER_LEAK_DURATION` **without** the `ALARM` field. Its length guard `0x07 > bytes[0] < 0x0f` is a JavaScript chained comparison that always evaluates true, so it filters nothing. If you need the alarm on a leak frame, read byte 9 bit 0 in your own function.

**Uplink triggers and rate.** §4.2 defines four: a keep-alive **once per day**; an **emergency event** on leak detection (can be disabled); a **periodic update every 10 minutes while in a leak state**; and a message when the state returns from leak to no leak (can be disabled). With `AT+DISALARM=1` only the periodic keep-alive is sent and events are just counted. `AT+COUNTMOD`/`AT+CLRC`/`AT+SETCNT` style controls from the LDS02 manual are not documented on this page beyond “clear counting” (`0xA6`), so treat count-mode changes as unverified on the LWL02.

### Configuration: AT commands and downlinks

Configuration is by **AT command over UART TTL** or by **LoRaWAN downlink**; there is no BLE and no display. The manual points at Dragino's AT command manual in the LDS01 download folder for the full command set.

| Task                            | AT command                                             | LoRaWAN downlink                                                     |
| ------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------- |
| Enter AT mode                   | open serial port at **115200**, send password `123456` | —                                                                    |
| Set keep-alive / TDC interval   | `AT+TDC=<ms>`                                          | `01` + 3 bytes seconds (`0100003C` = 60 s)                           |
| Reset the node                  | RESET button, or `AT+RESET`                            | `04FF` (type `0x04`, 2 bytes)                                        |
| Confirmed / unconfirmed uplinks | —                                                      | `05 01` = confirmed, `05 00` = unconfirmed                           |
| Clear counting                  | `AT+CLRC`                                              | `A6 01` (clears count and time)                                      |
| Disable / enable event uplinks  | `AT+DISALARM=1` / `=0`                                 | `A7 01` / `A7 00`                                                    |
| ADR and data rate               | `AT+CADR`, `AT+CDATARATE`                              | `A8 AA BB` (`A8 00 02` = ADR off, DR 2; DR valid only after ADR = 0) |
| Timeout alarm                   | `AT+TTRIG=<state>,<seconds>`                           | `A9 AA BB CC` (`A9 01 00 1E` = on, 30 s; `A9 00 00 00` = off)        |
| US915/AU915 sub-band (pre-v1.6) | `AT+CFREQBANDMASK=0001` then RESET                     | —                                                                    |
| Return to low-power mode        | `AT+CLPM=1`                                            | —                                                                    |

**AT access (§6.1).** Connect a USB-to-TTL adapter, open the port at **115200** baud, and send the password `123456`. Each command needs ENTER; the RED LED turns on when the first command is accepted. After configuration send `AT+CLPM=1` to return the device to low-power mode — the manual notes the RED LED then turns off. Leaving the node in AT mode with the adapter attached keeps it awake and drains the cells.

**Downlink type codes (§4.4).** The table of type codes is short and each entry has a worked payload: `0x01` carries a 4-byte keep-alive interval in seconds (the manual's `0100003C` sets 60 s); `0x04` is a 2-byte reset (`04FF`); `0x05` selects confirmed (`05 01`) or unconfirmed (`05 00`) uplinks; `0xA6 01` clears the counting (for the LWL02 it resets both the count and the time); `0xA7 01` = `AT+DISALARM=1` and `0xA7 00` = `AT+DISALARM=0`; `0xA8 AA BB` sets ADR (`AA`) and, only when ADR is disabled, the data rate (`BB`) — `A8 00 02` means ADR off, DR 2; and `0xA9 AA BB CC` sets the timeout alarm with `AA` the state and `BB CC` the timeout in seconds.

**The timeout alarm (§4.6) needs reading twice.** The text says `AT+TTRIG=1,30` raises the alarm bit when the state has been “open” for more than 30 s and that `AT+TTRIG=0,0` disables it; the downlink form is `0xA9 01 00 1E` for 30 s and `0xA9 00 00 00` to disable. But the same section carries a parenthesis: “This command is specifically applicable to LDS02. For the LWL02, this command can only enable the alarm, but the alarm time is fixed at 10 minutes.” The two statements disagree on whether the timeout you send is honoured; test `AT+TTRIG=1,30` against a stopwatch before relying on a specific delay.

**Sub-band before and after firmware v1.6 (§7.4).** Before v1.6 the LWL02 defaults to **sub-band 2** in AU915/US915. To move it: press RESET, send `123456`, send `AT+CFREQBANDMASK=0001` (sub-band 1; `0002` = sub-band 2), then press RESET to restart. From **v1.6** the node uses channel mask `0x0000`, which covers all sub-bands, so no AT command is needed. This is the documented cause of the Helium AU915 failure in §7.5: Helium moved from sub-band 2 to sub-band 6 and pre-v1.6 sensors stopped joining.

### Downloads and technical documents

| Resource                                            | Link                                                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Decoder repository (folder `LWL02`)                 | https://github.com/dragino/dragino-end-node-decoder/tree/main/                        |
| Current LWL02 manual                                | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lwl02/ |
| Shared LDS02/LWL02 firmware images                  | https://www.dropbox.com/sh/6ls5i0zsvujvbc8/AABe3V5aQXdy7zSxEdEA3DHOa?dl=0             |
| AT command manual (LDS01 folder referenced by §6.1) | http://www.dragino.com/downloads/index.php?dir=LoRa\_End\_Node/LDS01/                 |
| OTA / image update guide                            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/       |
| Battery life calculation                            | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                          |
| Dragino support                                     | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                  |

The manual's decoder points at the repository root, so open the `LWL02` folder; the decoder there is the LDS02/LWL01 lineage file, consistent with the shared firmware.

### Frequently asked questions

**How do I power on and join the LWL02?** Open the enclosure, insert **2 x AAA** batteries (§2) and the LED blinks. The node joins with OTAA using the DevEUI, AppEUI and AppKey printed on the label sticker (§4.1). If it has not joined after a reasonable time, remove the battery to conserve power.

**How do I change the frequency band?** Flash the firmware image for the target band (§7.2) using the LDS02/LWL02 update method (§7.1). There is no AT command for the region.

**Can I stop the uplink for every leak event to save battery?** Yes (§7.3): `AT+DISALARM=1` makes the node send only on the TDC schedule; `AT+DISALARM=0` sends on the schedule **and** on every status change. The downlink equivalents are `A7 01` and `A7 00`.

**Why will my AU915/US915 sensor not join a new network or Helium?** Sub-band (§7.4, §7.5). Before firmware v1.6 the default is sub-band 2; Helium AU915 moved to sub-band 6. Press RESET, send `123456`, send `AT+CFREQBANDMASK=<mask>` (for example `0006` for sub-band 6, `0001` for sub-band 1), then RESET. Since v1.6 the mask is `0x0000`, covering all sub-bands.

**Why does the payload say “door open” when it is a leak sensor?** Because the LWL02 uses the shared LDS02 firmware (§1.6). Bit 6 of byte 0 is the water-leak status — the decoder calls it `WATER_LEAK_STATUS`; bit 7 is the door status of the LDS02 and has no function here. The manual's example `0x0B` → `0x40` mask → 0 (no leak) and `0xD1` → 1 (leak).

**What does the alarm bit mean and how do I set it?** It is the timeout alarm of §4.6. `AT+TTRIG=1,30` or `A9 01 00 1E` enables it with 30 s; the alarm is then the lowest bit of the last payload byte. §4.6 also says that on the LWL02 the timeout is fixed at 10 minutes, so verify the behaviour experimentally.

**How do I clear the leak count?** `AT+CLRC` over UART or downlink `A6 01`; the manual says this resets both the count numbers and the time.

**How long do the batteries last and when should I replace them?** The manual quotes 16,000–70,000 uplinks = 2–10 years (§1.1); replace when the platform shows about **2.1 V** (§5.1). Use new AAA LR03 cells with undamaged surfaces and the correct polarity; the enclosure has no screws and is opened from the middle seam with a nail.

**How do I read the battery voltage?** `(byte0 << 8 | byte1) & 0x3FFF` gives millivolts — `0x0B88` = 2952 mV. Ignore the manual's 4434 mV example; two AAA cells cannot reach it.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LWL02 water leak sensor is a LoRaWAN 1.0.3 Class A water leak sensor that shorts two external stainless-steel probes when water bridges them and reports battery voltage, leak status, total leak events, last leak duration in minutes and an alarm bit on FPort 2. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LWL02 water leak sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lwl02-leak`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LWL02 joins with OTAA and runs Class A. It has a 10-byte FPort 2 frame only — there is no FPort 5 status or FPort 3 history as on the LWL04 — so the battery voltage, leak state and alarm all arrive in the same payload. Register it as LoRaWAN 1.0.3 OTAA, paste the DevEUI, AppEUI and AppKey from the label sticker, and confirm the first FPort 2 frame before judging the leak reading. If your server generated different keys, write them with the AT commands over UART.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** is the only uplink port: a fixed 10-byte frame that is sent as a daily keep-alive, as an emergency event when a leak starts, every 10 minutes while the leak lasts and again when the leak ends. There is no separate status or history port, so the decoder must not assume fixed offsets for every message type: the byte-2 MOD field says which variant (1 door, 2 leak, 3 combined) the frame carries. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a daily keep-alive interval set with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`0100003C` = 60 s); the manual does not print the factory value, only that the node sends a keep-alive “once per day” (§4.2). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The LWL02 uses **2 x AAA LR03** cells and the manual quotes **16,000–70,000 uplink packets**, which it turns into “2 to 10 years” (§1.1). The two numbers are consistent only at a particular duty cycle: `70,000 ÷ 10 years ÷ 365 = 19 uplinks/day`, and `16,000 ÷ 2 years ÷ 365 = 22 uplinks/day`. In other words the 2–10-year range assumes roughly **20 uplinks per day** — the daily keep-alive plus leak-event traffic — not one uplink a day.

A worked arithmetic check with typical alkaline AAA capacity (about 1000 mAh at 3 V, not a published LWL02 figure): ten years is 87,600 hours, so the average current budget would be `1000 mAh ÷ 87,600 h = 11 µA` including sleep, sampling and radio. That is why the manual's own calculator (linked under Downloads) matters more than the headline: a 10-minute repeat while leaking is 144 uplinks a day and moves the same cells to the low end of the range within weeks of a persistent leak.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget and the sensing element is two passive stainless-steel probes that short in water. The batteries are two replaceable AAA LR03 cells; the manual quotes 16,000–70,000 uplinks, i.e. a 2–10-year range that depends on the keep-alive interval, `Disalarm`, the leak-event rate, the 10-minute leak-state repeat and temperature. With `AT+DISALARM=0` (default) every leak start and every leak end costs an extra uplink, and a splashy contact can chatter. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The LWL02 is a wall or floor box with two flying probes: mount the body above the likely water line and run the probes to where water would collect — the manual warns that “the LWL02 main body is not waterproof, so please avoid allowing water to enter the main body” (§3). Its radio is a small internal antenna inside a plastic shell, so do not bury the body in a metal sump or fix it behind a steel plate; 55.8 dB of free-space margin disappears quickly in a basement. The probes are 316 stainless steel and are the only wetted part; the enclosure and the battery compartment are not.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+5VT` does not appear on the LWL02: the probes are passive contacts and there is no auxiliary rail to switch. The battery levers that do exist are the keep-alive interval (`AT+TDC`, downlink `01`), `AT+DISALARM=1` to suppress the per-event uplinks, and `AT+CLPM=1` to leave AT mode — the manual shows the RED LED stays on while the node is in the command console, which is a bench-time drain. The 10-minute repeat while a leak lasts is not configurable in the documented command set; §1.1 says only that the event uplinks can be disabled. Replace the cells when the platform shows about 2.1 V (§5.1) and always with new AAA LR03.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LWL02 water leak sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The LWL02 uses two **AAA LR03** cells: fit a matched pair of new cells, with the polarity shown in the enclosure, and do not mix chemistries or a used cell with a new one. §5.1 warns that the battery surfaces must not be damaged and that the cells must be new. Operating temperature depends on the cell — −10…50 °C for a standard AAA and −40…60 °C for a special AAA such as the Energizer L92 (§7.6) — so choose the cell for the site, not just the price. Dispose of the old cells under local rules.

### Deployment scenarios

#### Under a boiler or below an air-conditioner condensate line

Fix the body to the wall at skirting height with the adhesive pad or the two bottom-lid screws, and lay the two probes on the floor at the low point where water would pool. Keep the terminal above the likely water line: the manual is explicit that the body is not waterproof (§3). Leave the default `Disalarm=0` so a leak is reported at once, and check that the keep-alive interval suits the site (`0100003C` = 60 s in the manual's example is a bench value, not a deployment value).

**What to verify**: the first FPort 2 frame shows 2.6–3.2 V on a fresh AAA pair, a wet-cloth test across the probes flips bit 6 of byte 0 and increments `Total_water_leak_events`, and the duration field resets to 0 on a dry run.

#### Counting leak events with Disalarm set

Where the leak contact is treated as a counter rather than an alarm, set `AT+DISALARM=1` so only the scheduled uplinks are sent while the node keeps counting, and clear the count at commissioning with `AT+CLRC` or downlink `A6 01`. Note that with the alarm disabled you lose the immediate leak notification and the 10-minute repeat while leaking.

**What to verify**: the counter increments on each wet/dry cycle at the next scheduled uplink, the duration field holds minutes (not seconds), and the airtime budget tolerates the chosen keep-alive interval.

#### Battery-life planning for a 5-year site

The manual's 16,000–70,000 uplink range only makes sense at roughly 20 uplinks per day (70,000 ÷ 10 years ≈ 19/day; 16,000 ÷ 2 years ≈ 22/day). A daily keep-alive alone is one uplink per day; the rest of the budget goes to leak starts, leak ends and the 10-minute repeat while a leak persists. Use `AT+DISALARM=1` on a wet, chattering site, keep the probes clean and dry when idle, and fit fresh AAA LR03 cells rather than mixing a used and a new cell.

**What to verify**: actual uplinks per day from the network-server counter, the battery voltage trend over the first month, and a spare pair of AAA cells on site.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LWL02 water leak sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                     | Likely cause                                                                            | Fix                                                                                                          |
| ------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Leak never detected                         | Probes dirty, corroded, shorted only by clean water, or placed above the water line     | Clean the two probes, lay them at the low point, wet-test with a damp cloth across both                      |
| Leak stays ON after drying                  | Water bridging the probes, wet debris, or the 10-minute leak-state repeat still running | Dry the probes and the surface, wait for the next uplink, check bit 6 of byte 0                              |
| Joins fine on the bench but not at the site | The gateway uses a different sub-band (AU915/US915), or the region image is wrong       | Check firmware: pre-v1.6 defaults to sub-band 2, set `AT+CFREQBANDMASK`; confirm the band ordered            |
| Uplinks far more frequent than expected     | `Disalarm=0` with a chattering contact, or a leak lasting hours (10-minute repeat)      | Set `AT+DISALARM=1` or dry the contact; accept the repeat while a real leak persists                         |
| Battery drains in weeks                     | Node left in AT mode (RED LED on), short TDC, event chatter, cold site                  | Send `AT+CLPM=1` after configuration, restore the keep-alive interval, raise `Disalarm`, warm-test the cells |
| Battery voltage reads 4.4 V                 | The manual's second example (`0xD152`) is a copied LDS02 3.6 V value                    | Decode `& 0x3FFF` in mV; healthy AAA pairs read about 2.6–3.2 V                                              |
| Alarm bit never sets                        | Timeout alarm disabled (default `AT+TTRIG=0,0`) or the leak ends before the timeout     | Enable `AT+TTRIG=1,30` or `A9 01 00 1E`; remember §4.6 says LWL02 fixes the time at 10 minutes               |
| Payload decodes as door status              | Older or generic LDS02 decoder, or reading bit 7 instead of bit 6                       | Use the `LWL02` folder decoder; water leak is `bytes[0] & 0x40`, `MOD` = 2                                   |
| Count does not clear                        | Wrong downlink length or port                                                           | Send `A6 01` on the downlink port; or `AT+CLRC` over UART                                                    |

\| No uplink and no gateway traffic | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light | | Join Requests visible but no Join Accept | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan | | Joined, but no sensor payload | Wrong FPort filter, decoder not attached, or device still in a configuration mode | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read the first bytes of the FPort 2 frame: `(bytes[0] << 8 | bytes[1]) & 0x3FFF` in mV, bit `0x40` of byte 0 is the water leak status and bit `0x01` of byte 9 is the alarm | | Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating | | Battery reading falls quickly | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry | | Downlink never arrives | Server queued it outside a Class A window, wrong port or malformed payload | Wait for the next uplink; confirm the port and command length; send one read-only command first | | Reading is plausible but drifts | Probe contamination, wrong calibration medium, cable damage or sensor ageing | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails | | Configuration lost after reboot | Command not saved, wrong downlink format, or firmware update reset defaults | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update | | Water ingress or condensation | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location | | Device will not respond to ACT | Battery protection (LS), depleted battery, or button gesture not held long enough | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture |

### References and validation

This page was written from the Dragino Documentation Center article **LWL02** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lwl02/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LWL02 water leak sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them. First, §4.3.2–§4.3.5 label the fields `DOOR_OPEN_STATUS`, “door open events” and “last door open duration”, copied from the LDS02 door-sensor manual that shares the firmware, although the MOD byte is fixed at `0x02` and the decoder reports `WATER_LEAK_STATUS`. Second, §4.6 says the timeout alarm is “specifically applicable to LDS02” and that on the LWL02 “the alarm time is fixed at 10 minutes”, yet the same section documents a four-byte `0xA9 AA BB CC` downlink and `AT+TTRIG=1,30` that carry the timeout in seconds. Third, §1.2 lists RU864 among the bands but the §8 order table offers only eight bands without RU864. Fourth, the §4.3.1 battery example `0xD152 & 0x3FFF` = 4434 mV cannot come from two AAA cells, and the two bits it masks (`0x80`, `0x40`) overlap the 14-bit battery mask — the decoder reads `bytes[0] & 0x80` and `bytes[0] & 0x40` for status separately, so use the decoder's arithmetic, not a naive 16-bit read. Fifth, the manual never prints the factory value of the keep-alive interval: §1.1 says “periodically every day”, §4.2 says a keep-alive “once per day”, and the only number is the 60 s example `0100003C`. Sixth, §1.3 gives a battery-dependent temperature range and §7.6 explains it, but the specification table does not say which cell is supplied — the packing list names no battery. Seventh, §6.1's AT command manual link points at the **LDS01** download folder although the LWL02 runs the LDS02 firmware; §1.6's firmware link is the shared LDS02/LWL02 Dropbox folder with no version number. Eighth, §7.4 calls the pre-v1.6 default “Subband 2” and uses `AT+CFREQBANDMASK=0006` for sub-band 6 in one example while the step text says `0006` = sub-band 6 and `0001`/`0002` for 1/2 — read the mask from the AT boot banner. Ninth, the §5.1 low-battery figure is 2.1 V while the payload can only be read after a decode; a flat 2.1 V pair under load will often recover to a higher resting voltage. Tenth, the published LWL02 decoder's length guard `0x07 > bytes[0] < 0x0f` is a JavaScript chained comparison that is always true, and for `MOD == 2` it omits the `ALARM` field that §4.3.6 documents.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL04 leak sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino CPL03 pulse sensor](dragino-cpl03-pulse-dry-contact-sensor.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
