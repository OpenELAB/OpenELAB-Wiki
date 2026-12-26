---
description: >-
  Dragino DS20L LoRaWAN smart distance detector guide: LiDAR 3–200 cm
  specification, MOD 1/2/3 payloads, counting and alarm setup, AT commands,
  downlinks, external power, prices and troubleshooting.
keywords:
  - Dragino DS20L
  - DS20L distance detector
  - LoRaWAN LiDAR distance sensor
  - DS20L payload decoder
  - DS20L FPort 2
  - DS20L FPort 5
  - DS20L MOD 1 MOD 2 MOD 3
  - DS20L distance alarm
  - DS20L object counting
  - DS20L AT commands
  - DS20L downlink commands
  - AT+MOD AT+DOL
  - DS20L external power
  - DS20L 2400 mAh battery
  - DS20L sensor state 0xFF
  - Dragino DS20L price EU868
---

# Dragino DS20L LoRaWAN Smart Distance Detector: LiDAR Range, Counting, Alarm and Setup

{% hint style="info" %}
**One model, three working modes.** This page covers the **DS20L**, a LoRaWAN 1.0.3 Class A LiDAR distance detector sold as `DS20L-XXX` for eight frequency bands. Its time-of-flight probe measures 3–200 cm, but the uplink layout changes with the selected mode: 10 bytes for periodic distance, 13 bytes for continuous counting, and 6 bytes for continuous distance alarm. Modes 2 and 3 require **external 3.3 V power** and firmware v1.0.2 or later for Mode 3. It is not a camera, does not identify people, and has no display.
{% endhint %}

### What Dragino DS20L LoRaWAN smart distance detector is — and what it is not

The Dragino DS20L is a **LoRaWAN smart distance detector**: a battery-powered end node with a time-of-flight LiDAR probe that measures the distance to an object from **3 cm to 200 cm** and sends the result over LoRaWAN. Dragino positions it for smart-city and building-automation tasks such as bin fill level, object counting on a conveyor and a prohibited-area alarm (§1.1–§1.5). The optical sensor is a **VCSEL** LiDAR with an **18° total field of view** (±9°) and the usual time-of-flight caveat: the 3–200 cm range is specified at **90 % reflectivity**, accuracy is **±2 cm from 3 to 100 cm** and **±5 % from 100 to 200 cm**, and mirrors, transparent glass, water and glossy tile can return a false or missing reading.

The product is more than a one-number distance probe. Firmware selects one of three modes, each with its own FPort 2 frame (§2.3.2). **MOD 1** measures periodically and reports distance, alarm and interrupt state plus a counter; **MOD 2** measures continuously and counts objects that cross a distance threshold for a set time; **MOD 3** measures continuously and flags an out-of-range condition. MOD 1 can run from the built-in **2400 mAh non-chargeable battery**; MOD 2 and MOD 3 draw about **21 mA idle at 3.3 V** and Dragino says they must be powered externally through the program cable, with the side switch set to **E**.

Configuration is by AT commands over the program cable or by LoRaWAN downlinks (§3.1). The manual publishes no display, no relay rating, no enclosure IP rating and no LoRa RF figures, so the DS20L is best understood as a LoRaWAN LiDAR head with a digital interrupt input and an alarm output described in the threshold table — not as a stand-alone industrial switch or a people-counting camera.

### Variant, probe and order-code matrix

One electronics platform, eight regional order codes and three firmware working modes.

| Item                      | Order code or selection        | Notes                                                                      |
| ------------------------- | ------------------------------ | -------------------------------------------------------------------------- |
| DS20L, EU868              | `DS20L-EU868`                  | the row EXP-Tech lists; the IoT-Shop listing uses `DG-DS20L-868`           |
| DS20L, other bands        | `DS20L-XXX`                    | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§9)                |
| MOD 1 periodic distance   | `AT+MOD=1` or downlink `0A 01` | 10-byte FPort 2 frame; battery or external power                           |
| MOD 2 continuous counting | `AT+MOD=2,<cond>,<mm>,<ms>`    | 13-byte frame; external 3.3 V power required                               |
| MOD 3 continuous alarm    | `AT+MOD=3,<cond>,<mm>,<ms>`    | 6-byte frame; external power and firmware v1.0.2+                          |
| External supply           | user-supplied 3.3 V            | connected through the program cable; switch to **E** (§7.2)                |
| Program cable             | not listed as included         | carries AT/UART, firmware update, external interrupt and power pins (§1.8) |

`XX` is the factory frequency band. The feature list names all eight order-code bands (§1.2), §2.3.1 lists fourteen band codes in total for the shared status frame, and §9 gives the eight orderable suffixes. Mode 3 is the only mode tied to a firmware minimum in the manual: §2.3.2 marks it **"Since firmware v1.0.2"**, and §7.3 instructs a user who cannot change mode to upgrade to v1.0.2 or later.

There is no solar or LS version in this manual. There is also no separate probe: the LiDAR is inside the enclosure behind the black oval window shown in §1.6, and the product is ordered as one unit. The workbook's two model strings (`DS20L-EU868` and `DG-DS20L-868`) are retailer SKUs for the same EU868 product, not different hardware.

### Official specifications

| Parameter               | Official figure                                                   |
| ----------------------- | ----------------------------------------------------------------- |
| Protocol                | LoRaWAN v1.0.3 Class A, OTAA by default (§1.1, §2.1)              |
| Order-code bands        | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 (§1.2, §9) |
| Sensing range           | 3–200 cm at 90 % target reflectivity (§1.3)                       |
| Accuracy                | ±2 cm over 3–100 cm; ±5 % over 100–200 cm (§1.3)                  |
| Field of view           | ±9°, total 18° (§1.3)                                             |
| Light source            | VCSEL (§1.3)                                                      |
| Operating environment   | −40…80 °C; 0…99.9 % RH non-condensing (§1.3)                      |
| Storage temperature     | −10…45 °C (§1.3)                                                  |
| Internal battery        | 2400 mAh, non-chargeable; chemistry not stated (§1.1, §4)         |
| Battery-mode current    | 0.003 mA idle at 3.3 V; 360 mA maximum (§1.4)                     |
| Continuous-mode current | 21 mA idle at 3.3 V; 360 mA maximum (§1.4)                        |
| External supply         | 3.3 V through the program cable; side switch to E (§7.2)          |
| Uplink interval         | 20 min default (§2.1)                                             |
| FPort 5 status          | 7 bytes; sensor model `0x21` (§2.3.1)                             |
| FPort 2 payload         | 10 B MOD 1, 13 B MOD 2, 6 B MOD 3 (§2.3.2)                        |
| Distance units          | millimetres in the payload; 3–200 cm range (§2.3.2)               |
| Threshold range         | 10–2000 mm in MOD 2/3; 3–2000 mm in `AT+DOL` (§3.3.3–§3.3.4)      |
| Configuration           | AT commands over UART; LoRaWAN downlinks (§3)                     |
| Firmware                | UART or LoRaWAN OTA; v1.0.2+ for MOD 3 (§2.3.2, §6)               |
| Order code              | `DS20L-XXX`, XX = band (§9)                                       |

The manual does not print DS20L-specific RF power or sensitivity figures; the guide's link calculation uses the SX1262-family planning class (+22 dBm / −139 dBm) rather than presenting those as measured DS20L values. Dimensions, weight, ingress protection and antenna type are absent from the text and are left blank in §10.

### Specifications the manual does not publish

Several numbers an integrator needs are missing from the reviewed page. There is no **battery chemistry**, nominal voltage or capacity-versus-temperature curve for the 2400 mAh cell; no **LoRa output power, sensitivity, antenna gain or connector**; no **IP rating** or IK impact rating; no **dimensions or weight** (the §10 lines are empty placeholders); and no laser class, beam spot size or eye-safety statement for the VCSEL. The manual gives a 360 mA maximum but does not separate LiDAR measuring current from radio transmit current, does not give a MOD 1 sampling burst duration or a complete duty-cycle calculation, and does not publish a life estimate behind "up to several years\*".

The MOD 1 periodic sample can be set by `AT+DOL` between 100 and 10000 ms, but the manual does not say how a "sample" maps to repeated LiDAR firings, how many samples are averaged, or what the response time is after a target moves. It publishes no measurement resolution, repeatability, temperature drift or behaviour at 100 % reflectivity. The firmware changelog is not included in the page, only a link to the download; the external 3.3 V supply current limit and connector pin current rating are not stated; and the alarm output described as "DO output is high" has no voltage, current or isolation specification. Finally, §1.7's interface definition and §1.8's pin mapping are drawings only, so the pin names and wire colours must be read from the diagrams rather than copied from text.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook contains two DS20L listings. Prices are snapshots and do not include the external 3.3 V supply needed for MOD 2 or MOD 3.

| Retailer | Listing        | Price            | Match basis                                          |
| -------- | -------------- | ---------------- | ---------------------------------------------------- |
| IoT-Shop | `DG-DS20L-868` | €40.34 incl. VAT | product page/title; SKU derived from the listing URL |
| EXP-Tech | `DS20L-EU868`  | €34.20 excl. VAT | product page; normalised SKU                         |
| Antratek | —              | no DS20L row     | —                                                    |

The spread is about 18 % once VAT is treated consistently, so both listings are best treated as EU868 price references rather than a recommended supplier ranking. Neither listing establishes that a program cable, external power supply or mounting bracket is included. Buy according to the **order-code band** on the label or invoice: a US915 or AU915 DS20L is a different firmware build even though the enclosure and LiDAR are identical.

### The official illustrations: what each figure shows

![Dragino DS20L LoRaWAN smart distance detector](https://wiki.dragino.com/assets/images/image-20231110085342-2-1b89d9a2586e7270443bb56577709f65.png)

_The DS20L: a LoRaWAN 1.0.3 Class A time-of-flight LiDAR detector with a 3–200 cm range and a battery or external 3.3 V supply. Source: Dragino DS20L §1.1._

![DS20L product overview and enclosure](https://wiki.dragino.com/assets/images/image-20240122174214-1-85168d12d03d46b4a781108483c2f2c7.png)

_The DS20L enclosure and interior overview: the black oval LiDAR window, the electronics and the side activation/power interface. Source: Dragino DS20L §1.1._

![DS20L LiDAR probe position](https://wiki.dragino.com/assets/images/1701155390576-216-32783cafb1085c5a4ea3201f5fd8df64.png)

_The black oval hole on the enclosure is the LiDAR probe window — aim it at the target and keep it clean and unobstructed. Source: Dragino DS20L §1.6._

![DS20L interface definition](https://wiki.dragino.com/assets/images/image-20231128151132-2-30a943d6262dc7c569199ea2f646e379.png)

_The interface diagram defines the connector and side controls; the manual publishes this as a drawing rather than a text pin table. Source: Dragino DS20L §1.7._

![DS20L program cable pin mapping](https://wiki.dragino.com/assets/images/image-20240314102509-1-fa26112990200f4fc3eb40dbc9c4dd87.jpeg)

_The program-cable pin map carries AT/UART configuration, firmware update, the external interrupt input and the external power input. Source: Dragino DS20L §1.8._

![DS20L mechanical drawing](https://wiki.dragino.com/assets/images/image-20240515104600-1-4fb0cfe7d1e0e4493851a926102fab7c.png)

_The mechanical drawing: the manual does not publish dimensions or weight in text and leaves the packing-table fields blank. Source: Dragino DS20L §1.9._

![DS20L FPort 5 device status payload](https://wiki.dragino.com/assets/images/image-20231206151412-3-560ece456f9cc8803c13a8100d76ea75.png)

_The 7-byte FPort 5 status format: sensor model 0x21, firmware version, frequency band, sub-band and battery voltage. Source: Dragino DS20L §2.3.1._

![DS20L MOD 1 periodic distance payload](https://wiki.dragino.com/assets/images/image-20231206195704-6-e9ac76df98487c15e311583d3706398c.png)

_The 10-byte MOD 1 FPort 2 frame: battery, mode/alarm/interrupt bits, distance in millimetres, sensor state and 32-bit interrupt count. Source: Dragino DS20L §2.3.2._

![DS20L MOD 2 continuous counting payload](https://wiki.dragino.com/assets/images/image-20240311135925-2-57f46d65deae63e6884356129cc9ba41.png)

_The 13-byte MOD 2 FPort 2 frame: battery, mode/collection bit, 32-bit count, 32-bit pulse time and 16-bit distance threshold in millimetres. Source: Dragino DS20L §2.3.2._

![DS20L MOD 3 continuous distance alarm payload](https://wiki.dragino.com/assets/images/image-20240411160810-1-38314857081f0f7281480272923fc312.png)

_The 6-byte MOD 3 FPort 2 frame: battery, mode/alarm/interrupt bits, distance in millimetres and distance state. Source: Dragino DS20L §2.3.2._

![DS20L payload decoded in The Things Network](https://wiki.dragino.com/assets/images/image-20231206143515-1-5cf718c62d590ccff9f943edb5d2ad2f.png)

_The TTN payload-decoder setup: Dragino publishes a JavaScript decoder, but the reviewed copy does not cover the current MOD 2/3 layouts correctly. Source: Dragino DS20L §2.4._

![DS20L MOD 1 threshold and sampling example](https://wiki.dragino.com/assets/images/image-20231214111618-1-754a8c65ffbada5ebe9130733f68e4f8.png)

_The AT+DOL threshold example: sample every 400 ms and raise the alarm flag when distance leaves the 100–1800 mm window. Source: Dragino DS20L §3.3.4._

![DS20L external power connection](https://wiki.dragino.com/assets/images/image-20240312104724-1-790b48e1ec68c201feb7451e8a1949a3.png)

_The §7.2 external-power wiring: connect the regulated 3.3 V supply to the program-cable 3.3 V and GND pins and set the side switch to E. Source: Dragino DS20L §7.2._

### Package contents, packing and the ACT button

§10 lists one item: **DS20L LoRaWAN Smart Distance Detector × 1**. The remaining packing-table lines are printed as empty placeholders — "Device Size: cm", "Device Weight: g", "Package Size / pcs: cm" and "Weight / pcs: g" — so the manual supplies no shipping dimensions or weight.

The internal 2400 mAh battery is already fitted and §1.1 calls it non-chargeable. The manual does not list a program cable, USB-TTL adapter, external 3.3 V supply or mounting bracket in the box, although it shows a program-cable pin mapping (§1.8) and relies on the side switch and button for activation. Treat those as separate items until your invoice says otherwise. The factory state is a low-power mode with the nodes asleep; §2.2's activation step is required before the first join.

The **ACT button** has two documented uses in §2.2 and the FAQ: a press of about **5 s** activates and joins on battery power, while power cycling, moving the side switch from I to E and back, or pressing RESET is the documented way to reactivate the node when troubleshooting a dead sensor (§7.5). The side switch must be on **I** for the internal battery and **E** for external 3.3 V; in E, the external supply itself becomes the power-on/reset control.

### Uplink payload: bytes, sentinels and worked decodes

All multi-byte integers are big-endian. Check **FPort and frame length** before decoding: a 7-byte FPort 5 status frame is not an FPort 2 measurement, and a 6-byte MOD 3 frame is not a truncated MOD 1 frame (§2.3).

**FPort 5 — device status, 7 bytes** (§2.3.1; requested with downlink `0x26 01`):

| Byte | Field            | Encoding                                                                                                                                                                              |
| ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x21` = DS20L                                                                                                                                                                        |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                                                                                     |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 |
| 4    | Sub-band         | `0x00`–`0x08` for AU915/US915; `0x0B`–`0x0C` for CN470; `0x00` otherwise                                                                                                              |
| 5–6  | Battery          | millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                                                                                                                                    |

Example: `21 0100 01 00 0B45` → DS20L, firmware v1.0.0, EU868, sub-band 0, battery 2885 mV.

**FPort 2, MOD 1 — periodic distance, 10 bytes** (§2.3.2):

| Byte | Field                   | Encoding                                                                                                   |
| ---- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| 0–1  | Battery                 | millivolts; `0x0E10` = 3600 mV                                                                             |
| 2    | MOD + alarm + interrupt | bits 7:6 = MOD (`1`); per the manual prose and decoder, bit 5 = distance alarm, bit 4 = external interrupt |
| 3–4  | Distance                | millimetres; `0x0708` = 1800 mm = 180 cm                                                                   |
| 5    | Sensor state            | `0x00` normal; `0x0x` collection error; `0xFF` no sensor detected                                          |
| 6–9  | Interrupt count         | 32-bit count; `0x000007D0` = 2000                                                                          |

Worked frame: `0E10 60 0708 00 000007D0` → 3600 mV, MOD 1, alarm bit 1, interrupt bit 0, **1800 mm**, state normal, count **2000**. The manual's bit table swaps the bit-5 and bit-4 names; the prose and decoder agree on alarm at bit 5 and interrupt at bit 4.

**FPort 2, MOD 2 — continuous counting, 13 bytes**:

| Byte  | Field                 | Encoding                                                                          |
| ----- | --------------------- | --------------------------------------------------------------------------------- |
| 0–1   | Battery               | millivolts; `0x0C36` = 3126 mV                                                    |
| 2     | MOD + collection mode | bits 7:6 = MOD (`2`); bit 5 = `0` low-level collection, `1` high-level collection |
| 3–6   | Counting              | total since startup; `0x00001010` = 4112                                          |
| 7–10  | Pulse time            | milliseconds; `0x000000C8` = 200 ms                                               |
| 11–12 | Collection threshold  | millimetres; `0x0032` = 50 mm                                                     |

Worked frame: `0C36 80 00001010 000000C8 0032` → 3126 mV, MOD 2, low-level collection, **4112 objects**, 200 ms pulse, **50 mm** threshold. `AT+MOD=2,0,50,200` counts a target closer than 50 mm for at least 200 ms; `AT+MOD=2,1,50,200` counts a target farther than 50 mm.

**FPort 2, MOD 3 — continuous distance alarm, 6 bytes** (firmware v1.0.2+):

| Byte | Field                   | Encoding                                                         |
| ---- | ----------------------- | ---------------------------------------------------------------- |
| 0–1  | Battery                 | millivolts                                                       |
| 2    | MOD + alarm + interrupt | bits 7:6 = MOD (`3`); bit 5 = alarm; bit 4 = interrupt-pin level |
| 3–4  | Distance                | millimetres                                                      |
| 5    | Distance state          | `0x00` normal; `0x0x` collection error                           |

Worked frame: `0C36 C0 0708 00` → 3126 mV, MOD 3, alarm clear, interrupt low, **1800 mm**, normal state.

The published decoder documents `batV`, `Distance_mm`, `distance_state`, `Interrupt`, `alarm`, `MOD` and `Interrupt_count` for MOD 1, but its non-MOD-1 `else` branch expects a legacy threshold layout and will not correctly decode the 13-byte MOD 2 or 6-byte MOD 3 frames above. Its FPort 5 branch also reads eight bytes (`bytes[5]` and `bytes[6..7]`) and returns `SMODE: sensor`; the manual frame is seven bytes and the variable is undefined. Use the manual tables and validate the decoder before trusting a dashboard.

### Configuration: AT commands and downlinks

The DS20L has no BLE console. It is configured by **AT commands over the UART program cable** or by **LoRaWAN downlinks** (§3.1); general interval, join, ADR, data-rate and transmit-power commands are the shared Dragino DLWS-005 set (§3.2).

| Task                                | AT command                                             | Downlink                                      |
| ----------------------------------- | ------------------------------------------------------ | --------------------------------------------- |
| Uplink interval                     | `AT+TDC=60000` (ms)                                    | `01` + 3 bytes of seconds (`0100003C` = 60 s) |
| Interrupt mode on GPIO\_EXTI        | `AT+INTMOD=0` off, `3` rising edge (default)           | `06` + 3 bytes (`06000000`, `06000003`)       |
| Select working mode                 | `AT+MOD=1`; `AT+MOD=2,0,50,200`; `AT+MOD=3,0,1800,200` | `0A` + mode/arguments                         |
| Threshold and sampling (MOD 1 only) | `AT+DOL=1,1800,100,0,400`                              | `07 01 0708 0064 00 0190`                     |
| Device status request               | —                                                      | `2601`                                        |

**Mode selection.** `AT+MOD=1` is periodic distance. `AT+MOD=2,aa,bb,cc` is continuous counting: `aa` = `0` count while distance is **below** `bb`, or `1` count while above; `bb` is 10–2000 mm; `cc` is the minimum time in milliseconds (minimum 100 ms) for which the condition must hold. `AT+MOD=3,aa,bb,cc` uses the same argument pattern for an alarm instead of a count. The manual says the node resets after a mode change and the response adds "take effect after ATZ"; both descriptions mean you must allow the reboot and then re-check the mode. The downlink examples are `0A 01`, `0A 02 00 00 32 00 00 00 C8` and `0A 03 00 00 32 00 00 00 C8`; the format line says "0x0A followed by 6 bytes" although the worked examples carry eight bytes after `0A`, so copy the full example and verify the mode in a status/setting readback.

**Thresholds in MOD 1.** `AT+DOL=<mode>,<upper>,<lower>,<count-or-alarm>,<sample-ms>` accepts mode `0` off, `1` both upper and lower limits, `2` below the upper limit and `3` above the lower limit. The upper and lower values are 3–2000 mm; the fourth argument is `0` for over-limit alarm (DO high) or `1` for object counting; sampling is 100–10000 ms. `AT+DOL=1,1800,100,0,400` therefore samples every 400 ms at uplink time and raises the alarm flag if the distance is below 100 mm or above 1800 mm. Downlink `07` mirrors it: `07 00 0000 0000 00 0190` disables the limits while keeping 400 ms sampling.

**External interrupt.** `AT+INTMOD` applies only in MOD 1. `0` uses GPIO\_EXTI as a plain digital input, `3` is the default rising-edge trigger, and `1` should be avoided: the manual warns that it requires both edges to exist simultaneously, disturbs low-power operation and increases battery drain. Downlink `06` takes three bytes of mode.

**Field checks.** The manual does not expose a separate "save" command. After a change, read the interval (`AT+TDC=?`), request the 7-byte FPort 5 status or allow the next scheduled uplink, and verify the frame length matches the new mode. If you change the mode, expect a reboot and a fresh join/uplink sequence rather than an immediate reply from the old session.

### Downloads and technical documents

| Resource                          | Link                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| DS20L documentation article       | https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/ds20l/              |
| Decoder repository                | https://github.com/dragino/dragino-end-node-decoder/tree/main/                              |
| DS20L firmware and changelog      | https://www.dropbox.com/sh/zqv1vt3komgp4tu/AAC33PnXIcWOVl\_UXBEAeT\_xa?dl=0                 |
| AT command and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/           |
| OTA firmware update guide         | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/             |
| Battery life calculation          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                |
| Dragino support                   | support@dragino.cc (DS20L manual §11); support@dragino.com, Monday–Friday 09:00–18:00 GMT+8 |

§6 supports band changes, feature updates and bug fixes by LoRaWAN OTA (recommended) or UART; §7.4 warns that TremoProgrammer needs the two JP3 pins kept connected during burning and recommends Drago's Sensor Manager Utility for the shipping bootloader. The manual's download links are authoritative for the firmware version that adds MOD 3.

### Frequently asked questions

**How far can the DS20L measure?** 3 cm to 200 cm, quoted at **90 % target reflectivity** (§1.3). Accuracy is ±2 cm between 3 and 100 cm and ±5 % between 100 and 200 cm. Targets that are dark, angled, wet, transparent or mirror-like will not obey those figures; §8.2 specifically warns about mirrors, smooth floor tile, glass and water.

**Why does MOD 2 or MOD 3 stop or reset?** Those modes use continuous measurement with an idle current of **21 mA at 3.3 V** and are intended to run from an external 3.3 V supply with the side switch on **E** (§1.4, §2.3.2). The internal 2400 mAh cell is sized for periodic MOD 1 operation. If MOD 3 cannot be selected at all, §7.3 says upgrade the firmware to v1.0.2 or later.

**How do I count objects or create an alarm?** Use `AT+MOD=2,0,50,200` for "closer than 50 mm for 200 ms → count", or `AT+MOD=2,1,50,200` for "farther than 50 mm". Use `AT+MOD=3,0,1800,200` for an alarm when the target is closer than 1800 mm for 200 ms. The downlink equivalent is `0A` plus the mode and arguments; remember the command reboots the node.

**What is the difference between `AT+DOL` and `AT+MOD`?** `AT+MOD` selects the overall mode and belongs to all three modes. `AT+DOL` sets upper/lower limits and the sampling window inside **MOD 1 only**; it changes the alarm bit on the periodic 10-byte frame and optionally uses the count-alarm parameter. It is not the threshold used by MOD 2 or MOD 3, whose arguments are in the `AT+MOD` command itself.

**Why is there no response to firmware burning?** Keep the two JP3 pins connected while burning with TremoProgrammer, or use the recommended **Dragino Sensor Manager Utility.exe** with the shipped bootloader (§7.4). If AT input does not work, make sure your serial tool sends an **ENTER** after each command (§8.1).

**What does sensor state `0xFF` mean?** It means "no sensor connection detected" (§2.3.2, §7.5), not a distance of 255 cm. Re-activate the node, photograph the probe with a phone camera to look for a bright IR spot, then check the LiDAR cable; if the spot is absent after reconnection, contact the purchase channel for exchange. Also clean the IR-pass filter with a dry, dust-free cloth if readings are erratic.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino DS20L LoRaWAN smart distance detector is a LoRaWAN 1.0.3 Class A time-of-flight LiDAR distance detector whose FPort 2 payload is 10 bytes in periodic mode, 13 bytes in continuous counting mode and 6 bytes in continuous alarm mode, with a 7-byte device-status frame on FPort 5. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino DS20L LoRaWAN smart distance detector the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ds20l-distance`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The DS20L joins by OTAA and runs Class A. Register it as LoRaWAN 1.0.3 with the DevEUI, AppEUI and AppKey from the label, set the side switch to **I** for the internal battery or **E** for external 3.3 V power, and press the button for about 5 s. With the switch on I the green LED fast-blinks five times, the node enters OTA mode for 3 s and then joins; a successful join is followed by a green LED solid for 5 s. The manual's main uplink is **FPort 2** and its configuration reply is **FPort 5**.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Port and length must be checked together: **FPort 5** is the 7-byte status frame (model `0x21`), while **FPort 2** is 10 bytes in MOD 1, 13 bytes in MOD 2 and 6 bytes in MOD 3. A single fixed-offset parser for FPort 2 cannot decode all three modes, and the published decoder's legacy non-MOD-1 branch does not match either current continuous-mode layout. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default (§2.1) — changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of **seconds** (`0100001E` = 30 s, `0100003C` = 60 s); §3.3.1's `AT+TDC=?` reply of 30000 ms is the generic stack example, not the product default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The DS20L runs from a **2400 mAh non-chargeable** internal cell, and §1.4 gives the currents needed to build a first estimate: **0.003 mA idle** in battery mode, **21 mA idle** in continuous mode and **360 mA maximum** at 3.3 V. The manual gives no chemistry, usable voltage window, transmit-only current, ranging burst duration or "several years" calculation, so the arithmetic below is an explicit upper-bound sketch, not a Dragino specification.

At a 20-minute interval there are **72 scheduled uplinks a day**. Suppose each uplink costs 0.4 s of radio airtime at the 360 mA maximum — `0.4 × 360 = 144 mAs = 0.04 mAh` — and add a 0.1 s LiDAR measurement burst at the same maximum — `0.1 × 360 = 36 mAs = 0.01 mAh`. The daily radio-plus-ranging work is `(0.04 + 0.01) × 72 = 3.6 mAh`, or **1.31 Ah a year**. Battery-mode idle adds `0.003 × 8760 = 26 mAh` a year. The combined **1.34 Ah a year** is only 56 % of nameplate per year, so a 2400 mAh cell suggests at most about **1.8 years** under this deliberately conservative 360 mA assumption, before cold temperature, self-discharge and conversion losses.

Continuous mode is a different calculation: **21 mA idle** alone is `21 × 24 = 504 mAh` a day, so the 2400 mAh cell would be nominally exhausted in about **4.8 days** before ranging and radio traffic. That is why the manual says MOD 2 and MOD 3 need external power, and why the battery-life claim belongs to periodic MOD 1 only. Measure the actual average current in your mode and at your temperature before committing to a multi-year deployment.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes **0.003 mA** idle in battery mode, **21 mA** idle in continuous mode and a **360 mA** maximum, all at 3.3 V (§1.4). It gives a **2400 mAh non-chargeable** internal battery but not its chemistry, voltage curve or a worked life calculation; "up to several years" (§1.1) therefore applies to periodic MOD 1 use, while MOD 2 and MOD 3 are explicitly intended for external power because their 21 mA idle current alone would exhaust the pack in days. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The DS20L is an optical sensor: aim the black LiDAR window at the target, keep the beam clear of glass, water, mirrors and polished tile, and allow a mounting bracket that can be angled and locked. The manual does not state the radio output power, receiver sensitivity, enclosure rating or antenna type, so the link figures used by this guide are the SX1262-family planning values (+22 dBm / −139 dBm), not quoted DS20L measurements. Treat the enclosure as indoor unless Dragino confirms an ingress rating, and keep the program cable gland and the side switch dry.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

External power is applied through the **program cable** rather than a separate barrel jack: §7.2 instructs the user to connect the positive 3.3 V supply to the `3.3v` pin and the negative side to `GND`, then move the side switch to **E**. The same cable carries the UART for AT commands, the firmware-update interface and the external-interrupt input (§1.8). Power cycling the external supply, toggling the side switch I→E, or pressing RESET reactivates the node when the LiDAR state is `0xFF`.

The manual does not state the external supply current limit beyond the **360 mA maximum** device draw, nor whether the supply is protected against reverse polarity. Use a regulated, current-limited 3.3 V source with short, strain-relieved leads and do not connect the battery and an external supply in a way the switch does not select. For MOD 2/3, the external supply also protects the non-rechargeable internal cell from the 21 mA continuous load.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino DS20L LoRaWAN smart distance detector; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The DS20L contains a **2400 mAh non-chargeable battery** (§1.1, §4). The manual does not name its chemistry or voltage, so do not assume it is a rechargeable lithium-ion cell and do not apply charging voltage. Keep the enclosure within the stated −40…80 °C operating and −10…45 °C storage ranges, avoid shorting the program-cable power pins, and dispose of the complete unit or removed cell through a battery-collection scheme under local rules. Replacement is not described in the reviewed page; contact Dragino support if the cell is exhausted.

### Deployment scenarios

#### Rubbish-bin fill level (MOD 1, battery)

Mount the DS20L above the bin looking down at the surface of the waste. Set `AT+MOD=1` and `AT+DOL=2,200,10,400`: MOD 1 samples every 400 ms around each 20-minute uplink, and the upper-limit mode `2` raises the alarm flag when the fill surface comes within 200 mm. The manual's worked example uses 200, 10 mm limits and the 400 ms window; the corresponding downlink is `07 02 00C8 000A 01 0190`. **Verify**: the FPort 2 frame is 10 bytes, the alarm bit changes only after the target enters the limit, and the sensor-state byte stays `00`.

#### SMT conveyor counting (MOD 2, external power)

Power the node from 3.3 V on the program cable, move the switch to E, and set `AT+MOD=2,0,50,200`. The 13-byte FPort 2 frame carries the running count since startup; a board passing within 50 mm for 200 ms increments it. The manual's own case describes PCBA counting inside an SMT machine and warns that "continuous measurement is high" and battery operation is not enough. **Verify**: the count increases by one per board, the 50 mm threshold and 200 ms pulse are both in the frame, and the collection-mode bit matches your low-level wiring.

#### Prohibited-area alarm (MOD 3, external power, fw v1.0.2+)

Aim the LiDAR across the entrance to a restricted zone, power the node externally and set `AT+MOD=3,0,1800,200`: an object closer than 1800 mm for at least 200 ms raises the 6-byte MOD 3 alarm flag. This is the mode the manual's §4.3 case intends, although §4.3.2 mistakenly says "1800 cm" instead of millimetres. **Verify**: the payload is 6 bytes, MOD bits decode as 3, distance is around `0708` hex (1800 mm) at the boundary, and the alarm bit clears when the zone is empty.

#### Battery versus external supply planning

For a MOD 1 bin monitor, the 2400 mAh internal cell plus a 20-minute interval is the intended configuration; a longer `AT+TDC` interval is the only large lever the manual quantifies. For continuous counting or alarm, budget for a **3.3 V external supply** and weatherproof its cable: the 21 mA continuous idle alone is about 504 mAh a day, so the internal 2400 mAh cell would not last a week even before measurement and radio current. **Verify**: switch position E, external voltage present, and the device restarts when external power is cycled (FAQ §7.2).

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino DS20L LoRaWAN smart distance detector. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                               | Likely cause                                                                                         | Fix                                                                                                                                                                                                                                     |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No join and no gateway traffic                        | Side switch in the wrong position, no external 3.3 V when switched to E, or flat internal battery    | Check the switch: I for battery, E for external 3.3 V (§7.2); press the button about 5 s and watch the green LED                                                                                                                        |
| MOD 3 cannot be selected                              | Firmware older than v1.0.2                                                                           | Download the matching-band firmware and update over OTA or UART (§7.3, §6)                                                                                                                                                              |
| Node resets after `AT+MOD` and settings seem lost     | A mode change deliberately reboots the node and the response says "take effect after ATZ"            | Wait for restart, re-read the mode, then send the next command; do not send several settings in one burst                                                                                                                               |
| MOD 2 count never rises                               | Target not inside the configured 50 mm band, pulse shorter than 200 ms, or wrong collection polarity | Try the opposite `aa` condition (`0` below / `1` above), increase `cc`, and confirm bit 5 of byte 2 matches the wiring                                                                                                                  |
| Distance reads 0xFF or state error                    | LiDAR cable loose, probe blocked, or no sensor detected                                              | Re-activate, inspect the black oval window and cable, look for an IR spot with a phone camera (§7.5)                                                                                                                                    |
| Distance wrong on glossy tile, glass, mirror or water | Time-of-flight reflection or transparency; the manual explicitly excludes these cases                | Reposition or shade the target; use a matte reference surface; clean the IR-pass filter with a dry lint-free cloth (§8.2)                                                                                                               |
| Downlink seems ignored                                | Sent outside a Class A receive window, wrong port, or argument count does not match the firmware     | Queue it for the next uplink, resend one documented example, and verify the frame length for the selected mode                                                                                                                          |
| AT console shows output but ignores typing            | Serial tool is not appending ENTER                                                                   | Enable CR/LF or add ENTER to the send string (§8.1)                                                                                                                                                                                     |
| TremoProgrammer cannot burn firmware                  | JP3 pins not held together during the burn, or the utility is unsuitable for the shipped bootloader  | Keep the two JP3 pins connected, or use Dragino Sensor Manager Utility.exe as §7.4 recommends                                                                                                                                           |
| Battery drains in days in MOD 2/3                     | Continuous 21 mA idle draw, not a battery defect                                                     | Move the side switch to E and connect a 3.3 V external supply; keep the internal battery for MOD 1                                                                                                                                      |
| No uplink and no gateway traffic                      | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna                        | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                     |
| Join Requests visible but no Join Accept              | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                             | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                    |
| Joined, but no sensor payload                         | Wrong FPort filter, decoder not attached, or device still in a configuration mode                    | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — byte 0 is `0x21` for DS20L, bytes 1–2 the firmware, byte 3 the band and bytes 5–6 the battery in millivolts |
| Payload decodes to zero or impossible values          | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode                | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                   |
| Battery reading falls quickly                         | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell             | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                      |
| Downlink never arrives                                | Server queued it outside a Class A window, wrong port or malformed payload                           | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                         |
| Reading is plausible but drifts                       | Probe contamination, wrong calibration medium, cable damage or sensor ageing                         | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                |
| Configuration lost after reboot                       | Command not saved, wrong downlink format, or firmware update reset defaults                          | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                       |
| Water ingress or condensation                         | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve                          | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                           |
| Device will not respond to ACT                        | Battery protection (LS), depleted battery, or button gesture not held long enough                    | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                      |

### References and validation

This page was written from the Dragino Documentation Center article **DS20L** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/distance-level-detection/ds20l/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino DS20L LoRaWAN smart distance detector was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual and decoder inconsistencies found during this review. First, the published decoder's FPort 2 branch treats every non-MOD-1 frame as the old threshold layout (`do_flag`, `limit`, `upper_limit`, `lower_limit`) and has no branch for the current **13-byte MOD 2** or **6-byte MOD 3** tables in §2.3.2, so MOD 2/3 payloads decode with undefined or misaligned fields. Second, its FPort 5 branch reads `alarm = bytes[5]` and `batV` from bytes 6–7 as though the status frame were eight bytes, while §2.3.1 defines a **7-byte** frame ending at battery bytes 5–6; the battery will be shifted or undefined. Third, the FPort 5 return includes `SMODE: sensor`, but the variable `sensor` is never assigned — the model string is stored in `sensor_mode` — so the field is `undefined`. Fourth, §2.3.2's MOD 1 bit table labels bit 5 "Digital Interrupt" and bit 4 "Distance Alarm", while the prose and decoder treat bit 5 as alarm and bit 4 as interrupt. Fifth, §3.3.3 says the downlink is `0x0A` followed by six bytes, but its worked MOD 2 and MOD 3 examples contain eight bytes after `0A`; §3.3.4 similarly describes `0x07` plus nine bytes while the printed `07 01 0708 0064 00 0190` is nine bytes in total. Sixth, §4.3.2 says an 1800 setting means "1800 cm" although every other section, and the hex `0708`, are millimetres. Seventh, §4.2.2 prints `0A 02 00 00 32 00 00 00 CB` with a final `CB` where the documented 200 ms value is `C8` (`0x000000C8`). Eighth, the §4.1.2 AT example `AT+DOL=2,200,10,400` has four arguments although the command syntax table requires five (`<mode>,<upper>,<lower>,<count-or-alarm>,<sample-ms>`); the accompanying downlink has all five fields. Ninth, §3.3.1's `AT+TDC=?` example replies 30000 ms (30 s) although §2.1 states the default is 20 minutes. Tenth, §7.2's external-power instructions and §1.8's pin map are diagram-led and the manual gives no polarity-safe connector specification.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LCC01 load cell converter](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino AIS01-LB AI camera node](dragino-ais01-lb-ai-image-recognition-node.md) · [Dragino LMS01 leaf moisture sensor](dragino-lms01-llms01-leaf-moisture-sensor.md) · [Dragino TC01-LB thermocouple converter](dragino-tc01-lb-lb-thermocouple-converter.md) · [Dragino T68DL temperature sensor](dragino-t68dl-temperature-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
