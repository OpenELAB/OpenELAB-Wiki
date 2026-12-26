---
description: >-
  Dragino CT04L 4-channel LoRaWAN AC current converter guide: SCT013G-D-100,
  SCT024-300 and SCT036-600 clamps, 0.01 A resolution and 200 mA floor, FPort
  2/5/3/7/8 payloads, AT+CALARM thresholds, AT+PROP
keywords:
  - Dragino CT04L
  - CT04L LoRaWAN current sensor
  - CT04L 4 channel current
  - CT04L FPort 2 payload
  - CT04L SCT013G-D-100
  - CT04L SCT024-300
  - CT04L SCT036-600
  - CT04L AT+CALARM
  - CT04L AT+PROPORTION
  - CT04L AT+TOTALCURRENT
  - CT04L FPort 8 peak current
  - CT04L FPort 3 datalog
  - CT04L energy harvesting
  - CT04L current clamp accuracy
  - CT04L troubleshooting
---

# Dragino CT04L LoRaWAN 4-Channel AC Current Converter: Clamps, Payload, AT Commands and Datalog

{% hint style="info" %}
**A LoRaWAN 1.0.3 Class A converter that reads up to four external AC current clamps and reports amps, not volts.** The CT04L ships **without clamps**: choose SCT013G-D-100 (100 A), SCT024-300 (300 A) or SCT036-600 (600 A), each a 50 mA-secondary split-core transformer that scales the reading ×1, ×3 or ×6. **FPort 2** is the 11-byte live frame, **FPort 5** status and **FPort 3** datalog; **FPort 7** carries continuous-sampling groups and **FPort 8** instantaneous, maximum and average current. The unit harvests energy from the monitored conductor and needs a one-time USB-C power connection before first use.
{% endhint %}

### What Dragino CT04L LoRaWAN 4-channel AC current sensor converter is — and what it is not

The Dragino CT04L is a **LoRaWAN 1.0.3 Class A four-channel AC current converter**. It reads up to four external split-core clamps and uplinks amps per channel. It is not a voltage, power or energy meter: no mains-voltage input, watt, kWh or relay output. Each frame carries a battery word, flag byte and alarm byte; optional modes add accumulated or instantaneous, maximum and average current.

**Clamps are ordered separately and the ratio must match.** §1.3 and §8 list SCT013G-D-100 (100 A/50 mA, φ16 mm, ±1 %), SCT024-300 (300 A/50 mA, φ24 mm, ±0.5 %) and SCT036-600 (600 A/50 mA, φ36 mm, ±0.5 %). All produce 50 mA at rated primary, so the board cannot identify them. Set `AT+PROPORTION=100`, `300` or `600` for four identical clamps, `AT+RANGE` for channel pairs, or edit the decoder for mixed clamps (§7.3). A 300 A clamp left at 100 reads one third of the true current.

**Energy harvesting, not a user battery.** §1.1 says the CT04L harvests from the monitored current and needs no internal battery; §2.1 requires a USB-C power connection for first activation. A de-energised circuit yields no harvest, and no autonomy or minimum primary current is published. §1.4 nevertheless lists a “Built-in battery, 3.0V \~ 4.8V”, and both payloads carry a battery word; see the conflict list.

**Accuracy is the sum of two parts.** The clamp error in §1.3 applies to the clamp alone; the sampling module adds ±1 %. That gives about ±2 % for the 100 A clamp and ±1.5 % for the 300/600 A clamps, before any reference-meter error.

**Working modes.** `AT+MOD=1` (default) sends an FPort 2 frame each TDC period plus an alarm-triggered frame. `AT+MOD=2,aa,bb` samples every `aa` seconds, stores `bb` groups and sends FPort 7 with the TDC timer disabled. `AT+TOTALCURRENT` adds mA·min accumulation to FPort 2 or instant/max/average milliamps on FPort 8; both options require MOD=1 and draw more power.

### Variant, probe and order-code matrix

The CT04L is one board with regional firmware and three separately ordered clamps. §8 lists no solar, NB-IoT or 50 A variant, although §1.2’s feature list says “50A, 100A, 300A, 600A, etc.”.

| Part or option            | Choices                                                      | Notes                                                                    |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `CT04L-XX`                | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470       | One firmware image per band (§2.9); `XX` is the order-code suffix (§8)   |
| FPort 5 band byte         | `0x01`–`0x0E`, including KZ865, RU864, AS923-1/2/3 and MA869 | Read the loaded band from FPort 5; the map is longer than the order list |
| SCT013G-D-100             | 100 A/50 mA, φ16 mm, ±1 %                                    | 100 cm lead ±3 cm; box 100 × 80 × 30 mm, 80 g                            |
| SCT024-300                | 300 A/50 mA, φ24 mm, ±0.5 % / Class 0.2                      | Lead 100 cm ±3 cm; box 69 × 50 × 107 mm, 209 g                           |
| SCT036-600                | 600 A/50 mA, φ36 mm, ±0.5 % / Class 0.2                      | Lead 100 cm ±3 cm; box 74 × 74 × 100 mm, 330 g                           |
| USB Type-C breakout cable | 1 m, included (§1.8)                                         | Exposes UART for AT/firmware work and the ADC1 interrupt input           |

**Matching setting to clamp.** `AT+PROPORTION` applies one multiplier to all channels: 100 (×1), 300 (×3) or 600 (×6). `AT+RANGE` takes two values, for channels 1–2 and 3–4, each 0, 1 or 2 for 100, 300 or 600 A. Mixed clamps need the per-channel decoder edit shown in §7.3; §3.3.9 points to FAQ 7.2, but 7.2 covers over-range damage and 7.3 holds the recipe. Because every clamp has a 50 mA secondary, the CT04L always measures a 0–50 mA AC input and relies on these settings to report primary amps.

### Official specifications

Specifications are quoted from §1.1–§1.4, §1.6, §1.8, §2.5, §2.6, §2.9 and §3.3. Missing or contradictory values are marked, not filled in from another product.

| Parameter                | Published value                                                                                | Where            |
| ------------------------ | ---------------------------------------------------------------------------------------------- | ---------------- |
| LoRaWAN                  | 1.0.3, Class A, OTAA                                                                           | §1.2, §2.1       |
| Bands                    | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865; separate firmware                      | §1.2, §2.9       |
| Frequency range          | 862–1020 MHz (band 1, HF)                                                                      | §1.4             |
| RF output / sensitivity  | +22 dBm constant; down to −139 dBm                                                             | §1.4             |
| Channels / clamps        | Up to 4 external clamps; 100, 300 or 600 A at 50 mA secondary (§1.2 also says 50 A)            | §1.1–§1.3        |
| Current resolution       | 0.01 A default; 0.001 A with `AT+RESOLUTION=1`; 200 mA lower limit                             | §2.6.1, §3.3.10  |
| Accuracy                 | Clamp ±1 % (100 A) or ±0.5 % / Class 0.2 (300/600 A), plus module ±1 %                         | §1.3             |
| Supply                   | “Built-in battery, 3.0V \~ 4.8V” (§1.4) versus harvesting with no internal battery (§1.1–§1.2) | conflicting      |
| Sleep / transmit current | 5 µA at 3.3 V; 125 mA at 20 dBm, 82 mA at 14 dBm                                               | §1.4             |
| Temperature              | −10 °C to 65 °C                                                                                | §1.4             |
| First use / interval     | USB-C activation (§2.1); 20-minute default uplink                                              | §2.1             |
| Alarms                   | Per-channel below/above via `AT+CALARM`; rate-limited by `AT+ATDC`, default 20 min             | §2.6.1, §3.3.6–7 |
| Local configuration      | UART at 9600 baud, password-protected; BLE after a 1–3 s ACT press; LoRaWAN downlinks          | §1.6, §3.1, §7.6 |
| Firmware update          | Wireless OTA, or UART with TremoProgrammer / Dragino Sensor Manager                            | §6, §7.8         |
| Datalog / model byte     | FPort 3, 11 bytes per record; model `0x52` in FPort 5                                          | §2.5, §2.8.4     |
| Package                  | 125 × 108 × 55 mm, 202 g                                                                       | §9               |

### Specifications the manual does not publish

The manual omits **total system accuracy** (it leaves the clamp and module errors to be combined), clamp frequency range, phase error, burden, linearity, isolation, surge rating and creepage distance. It does not say whether all four channels are sampled simultaneously, only that sampling them takes over one second (§3.3.11). §5 “Power Consumption” says “To be updated”, so there is no harvesting curve or minimum primary current. Datalog capacity, flash size and retention are absent. §1.7 is missing; `AT+INTMOD` refers elsewhere for its setup. The storage behind the “battery” word is unspecified, and the clamps have no ambient temperature range. Confirm these with Dragino before a design depends on them.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook has **no CT04L row** in any seller column, so it cannot price the converter. It lists the three separately purchased clamps. Prices are snapshots and the VAT columns differ.

| Clamp                 | IoT-Shop (EUR incl. VAT) | Antratek (EUR incl. VAT) | EXP-Tech (EUR excl. VAT) |
| --------------------- | ------------------------ | ------------------------ | ------------------------ |
| SCT013G-D-100 (100 A) | €11.78                   | €14.22 (€11.95 net)      | €9.50                    |
| SCT024-300 (300 A)    | €18.92                   | €23.74 (€19.95 net)      | €18.20                   |
| SCT036-600 (600 A)    | —                        | €26.12 (€21.95 net)      | €19.00                   |

IoT-Shop has no 600 A listing, which is a coverage gap rather than proof it never stocks it. Ask the distributor for the CT04L price in the required band and confirm that no clamp is bundled: §8 says it is not. A four-channel installation needs four clamps, so budget for them separately.

### The official illustrations: what each figure shows

![Dragino CT04L LoRaWAN 4-channel AC current sensor converter](https://wiki.dragino.com/assets/images/%E4%B8%BB%E5%9B%BE-06dbf054e89974f717b28b70385882e9.jpg)

_The Dragino CT04L, the four-channel LoRaWAN AC current sensor converter described on this page. Source: Dragino CT04L §1._

![SCT013G-D-100 100 A current clamp dimension drawing](https://wiki.dragino.com/assets/images/100A-1e37aa48bde14b4cd8cd9dca8f7b9875.jpeg)

_Dimension drawing of the SCT013G-D-100 clamp: 100 A/50 mA, φ16 mm aperture and 100 cm lead. Source: Dragino CT04L §1.3._

![SCT024-300 300 A current clamp dimension drawing](https://wiki.dragino.com/assets/images/300A-358b6177eb781d1bcefe67cce6abdf0b.png)

_Dimension drawing of the SCT024-300 clamp: 300 A/50 mA, φ24 mm aperture and 100 cm lead. Source: Dragino CT04L §1.3._

![SCT036-600 600 A current clamp dimension drawing](https://wiki.dragino.com/assets/images/600A-f239a7179ead2cd9f161a4df24da947a.png)

_Dimension drawing of the SCT036-600 clamp: 600 A/50 mA, φ36 mm aperture and 100 cm lead. Source: Dragino CT04L §1.3._

!\[CT04L ACT button and LED indicator]\(https://wiki.dragino.com/assets/images/act button-02b8a757d760fa3f0cf482359ca0bbc3.jpg)

_The ACT button and LED: 1–3 s sends an uplink and wakes BLE, >3 s activates and joins, and five presses return the unit to deep sleep. Source: Dragino CT04L §1.6._

!\[CT04L Type-C breakout cable pin mapping]\(https://wiki.dragino.com/assets/images/E2 Cable Pin Mapping-75939f2ebd9c95489601fe423e6a47ae.png)

_Pin mapping of the 1 m USB Type-C breakout cable that exposes all CT04L Type-C pins, including UART and the ADC1 interrupt input. Source: Dragino CT04L §1.8._

![CT04L registration information sticker](https://wiki.dragino.com/assets/images/key-2d08515ad171ffeaa78fda6161717b08.png)

_The registration sticker carrying each CT04L’s unique DevEUI, AppEUI and AppKey. Source: Dragino CT04L §2.3._

![CT04L FPort 5 status uplink example](https://wiki.dragino.com/assets/images/2601-28d80f634f27c87c89af89758775ae33.png)

_Worked FPort 5 status payload 52 01 00 01 FF 12 1E: model 0x52, firmware v1.0.0, EU868, sub-band 0 and a 4638 mV battery word. Source: Dragino CT04L §2.5._

!\[CT04L current accumulation payload example]\(https://wiki.dragino.com/assets/images/TOTALCURRENT payload2-4c3206c7048ef2403ca23ae023312690.png)

_The §2.6.3 accumulation example: an FPort 2 frame extended with a mode byte and four 4-byte mA·min totals. Source: Dragino CT04L §2.6.3._

![CT04L AT+PLDTA output listing stored records](https://wiki.dragino.com/assets/images/PLDTA=5-e233ad8026a7af34eefb6fa26eb0b8ed.png)

_The `AT+PLDTA=5` output: the last five records, each with battery voltage, four channel currents, interrupt level and flag. Source: Dragino CT04L §2.8.4._

![CT04L AT+CALARM configuration example](https://wiki.dragino.com/assets/images/AT+CALARM=1,0,0,0,0,0,0,0,100-5028366d8d2219a5913839e432c847ed.png)

_The §4.2 case study: `AT+CALARM=1,0,0,0,0,0,0,0,100` with a 5-minute alarm interval and a 6-hour regular uplink. Source: Dragino CT04L §4.2._

!\[CT04L UART connection to a USB-to-TTL adapter]\(https://wiki.dragino.com/assets/images/Connection Example-a5d44659cafe1e7098f6f2b15078b8d2.png)

_Connecting a USB-to-TTL adapter to the CT04L: adapter TXD, RXD and GND to the Type-C breakout cable. Source: Dragino CT04L §7.5._

!\[CT04L AT command session in a serial terminal]\(https://wiki.dragino.com/assets/images/ATZ LOG-9dc2f369d52254a6e12776c9633a1c07.png)

_A serial terminal session at 9600 baud: enter the password, then `ATZ`, to unlock the CT04L AT commands. Source: Dragino CT04L §7.6._

!\[CT04L firmware upgrade wiring through the breakout cable]\(https://wiki.dragino.com/assets/images/E2 cable to usb-ttl-abbae7a4c8852b9161cef19f1aec9616.png)

_Firmware upgrade wiring: port 4 (blue wire, 3V3) of the E2 breakout cable to the USB-to-TTL adapter’s 3.3 V pin to enter burn mode. Source: Dragino CT04L §7.8._

### Packing list, clamp selection and installation

§9 lists only the **CT04L LoRaWAN 4 Channels Current Sensor Converter**, in a 125 × 108 × 55 mm, 202 g box. **No clamp is included**: §1.3 and §8 say the sensors are ordered separately, in boxes of 100 × 80 × 30 mm / 80 g (100 A), 69 × 50 × 107 mm / 209 g (300 A) and 74 × 74 × 100 mm / 330 g (600 A). No screw pack, DIN clip, terminal cover or desiccant is itemised; a USB-to-Type-C cable is supplied for activation (§2.1).

**Fit and set up.** Match the clamp rating to the expected current with start-up headroom, and check the aperture passes the conductor (φ16, φ24 or φ36 mm; all leads 100 cm ±3 cm). Encircle **one** conductor only — a live/neutral pair cancels to near zero — and close clean, undamaged faces fully. Set `AT+PROPORTION` for four identical clamps or `AT+RANGE` in pairs, then apply the decoder edit for mixed clamps (§7.3). Set `AT+CALARM` in amps for v1.0 or milliamps from v1.1, disable unused channels with `AT+ENCHANNEL`, and label each channel with its circuit and clamp size.

**First use.** Connect the supplied USB-C cable to activate the board (§2.1), then press ACT: 1–3 s sends an uplink and wakes BLE; over 3 s joins (fast green ×5, OTA for 3 s, solid green 5 s on success); five presses deactivate (red 5 s). §2.1/§2.4 also say “more than 5 seconds”, contradicting the table. Keep the breakout cable reachable, keep the antenna clear of a closed metal enclosure, and isolate the panel before fitting any clamp.

### LoRaWAN payloads: FPort 2, 3, 5, 7 and 8

The CT04L uses five uplink ports, each with a different layout. Branch on FPort before parsing.

**FPort 5 — status, 8 bytes (reply to `26 01`):** model 1, firmware 2, band 1, sub-band 1, battery mV 2. Model is `0x52`; example `52 01 00 01 FF 12 1E` is v1.0.0, EU868, sub-band 0, 4638 mV. Band map: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/2/3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869. Sub-band is `0x00`–`0x08` for US915/AU915, `0x0B`–`0x0C` for CN470, otherwise `0x00`.

**FPort 2 — live reading, 11 bytes (MOD=1):** battery/flags 2, Current 1–4 each 2, alarm 1. The battery word is mV; its high-byte bits are `0x80` interrupt uplink, `0x40` interrupt-pin level and `0x20` USB power. Each current is big-endian at 0.01 A with a 200 mA floor: `0x024F` = 5.91 A. `AT+RESOLUTION=1` changes these to 3-byte words at 0.001 A, so the layout no longer applies. Example `12 C0 02 4F 02 45 02 53 02 4F 00`: 4800 mV; 5.91, 5.81, 5.95, 5.91 A; no alarm. Alarm bits 7→0 are Cur1L, Cur1H, Cur2L, Cur2H, Cur3L, Cur3H, Cur4L, Cur4H.

**FPort 2 with accumulation (`AT+TOTALCURRENT=1,b` or `2,b`):** after the alarm byte come a mode byte (0 off, 1 on, 2 on and clear after TDC) and four 4-byte mA·min totals. Example `12 C0 02 7E 02 73 02 7F 04 FC 00 01 00 01 90 FE 00 16 E6 8E 00 17 37 4B 00 18 8C A2` (28 bytes): 4800 mV, mode 1, totals 102654 / 1500814 / 1521483 / 1608866 mA·min, live words 6.38 / 6.27 / 6.39 / 12.76 A. The page writes “mA/min”; read milliamp-minutes. Its per-field text quotes 4.90–4.92 A, which belongs to another payload.

**FPort 7 — grouped samples (MOD=2):** 2-byte battery plus `bb` × 8 bytes, each group four 2-byte 0.01 A words; `bb` ≤30, TDC disabled. `AT+MOD=2,60,5` gives 42 bytes: `12C0 000C03E503F403F4 000C03E003EE03EE 000C03DD03EC03EC 000C03D703E403E4 000C03D503E203E3`. Battery 4800 mV; channel 1 is 0.12 A throughout, channels 2–4 fall from about 10.1 to 9.9 A. Group 1 is fourth most recent, group 5 current. This high-power mode may need external supply and a lower data rate.

**FPort 8 — instant/max/average (MOD=1, `AT+TOTALCURRENT=3,b`):** 2-byte battery plus twelve 3-byte values in milliamps: four instantaneous, four maximum, four average, still 200 mA-floored. Example `13 02 00 2D 5A … 00 2B 66` (38 bytes): 4866 mV; instant/max 11.610, 11.397, 11.605, 11.580 A; average 11.130, 10.966, 11.124, 11.110 A. Values cover the `b` interval, are cleared after uplink, and the maximum table repeats instantaneous readings and misprints channel 2 (conflict below).

**FPort 3 — datalog, 11 bytes/entry:** flag 1, Current 1–3 each 2, Unix time 4. Flags: bit 7 no-ACK, bit 6 poll reply, bits 5:2 reserved, bit 1 interrupt level, bit 0 interrupt flag. Only three currents are printed, though the product has four. Example `40 00 0B 00 04 00 08 6B 1B 93 9B`: poll reply, 0.11/0.04/0.08 A, time 1796969371 = 2026-12-11 06:09:31 UTC. §2.8 uses `SYNCMOD=1` and `PNACKMD=1`: an unacknowledged confirmed uplink is marked no-ACK, then resent at 10 s intervals after a later ACK. Set time with `AT+TIMESTAMP=<unix>` or `30` + 4 bytes (`30 6B175362 00` = 2026-12-08 00:46:26). Poll with `31` + start + end + interval; the manual’s `31 6B1B937C 6B1B9598 05` covers 06:09–06:18 on 2026-12-11, though the text misprints the stop value. US915 DR0/1/2/3 return 1/4/11/22 entries (11/44/121/242 bytes); an empty poll is 11 zero bytes. `AT+PLDTA=n`, `AT+PDTA=s,e` and `AT+CLRDTA` (`32 00`) inspect or clear it.

### Configuration: AT commands and downlinks

AT commands run over the 9600-baud UART on the Type-C breakout; BLE works while awake after a 1–3 s ACT press; settings also accept LoRaWAN downlinks. §7.6 requires the password — by default the **last six characters of the AppSKey** — and times out after five minutes.

| Function                    | Downlink               | AT command                  | Notes                                                        |
| --------------------------- | ---------------------- | --------------------------- | ------------------------------------------------------------ |
| Interval                    | `01` + 3 B             | `AT+TDC`                    | Seconds; `0100003C` = 60 s; disabled in MOD=2                |
| Status / read               | `26 01`; —             | `AT+GETSENSORVALUE=0/1`     | Status on FPort 5; 0 local, 1 also uplinks                   |
| Interrupt                   | `06` + 3 B             | `AT+INTMOD`                 | 0 off, 1 both edges, 2 falling, 3 rising; ADC1 pin           |
| Mode                        | `0A`                   | `AT+MOD`                    | `0A 01`; `0A 02 00 3C 05` = mode 2, 60 s, 5 groups           |
| Alarm thresholds / interval | `0B`; `0C` + 1 B       | `AT+CALARM`; `AT+ATDC`      | 9 parameters; interval in minutes, default 20 (`0C 1E` = 30) |
| Enable channels             | `08` + 4 B             | `AT+ENCHANNEL`              | Default `1,1,1,1`; `0801010100` disables channel 4           |
| Proportion / range          | `0D` + 2 B; `0F` + 2 B | `AT+PROPORTION`; `AT+RANGE` | 100/300/600 A globally; range 0/1/2 for channels 1–2 and 3–4 |
| Resolution                  | `0E` + 1 B             | `AT+RESOLUTION`             | 0 = 0.01 A; 1 = 0.001 A (3-byte currents)                    |
| Total current               | `09 aa bb`             | `AT+TOTALCURRENT`           | `a` 0–3; `b` 0–60, must divide 60, not 1                     |
| Set accumulation            | `10` + 5 B             | `AT+SETCURRENT`             | Channel 0–4 (0 = all) + 4-byte mA·min total                  |
| Clear flash                 | `32 00` (or `A3 01`)   | `AT+CLRDTA`                 | Shared command list also gives `A3 01`                       |

**Alarms.** `AT+CALARM` takes enable plus four direction/threshold pairs (0 below, 1 above). **v1.0 uses amps** — `AT+CALARM=1,1,20,1,20,0,0,0,0`; **v1.1+ uses milliamps** — `AT+CALARM=1,1,10000,0,20000,0,0,0,0`. They act only in MOD=1 and are rate-limited by `AT+ATDC`. Downlink `0x0B` has three printed forms: 17-byte with 3-byte thresholds (`0B 01 01 00 27 10 00 00 4E 20 00 00 00 00 00 00 00 00`), 9-byte (`0B 01 01 14 01 14 00 00 00 00`), and 11-byte two-step ending `01`/`02`. Read back `AT+CALARM=?`.

**Ratio, rate and totals.** `AT+PROPORTION` multiplies all four channels; §3.3.9 allows 0–65535 but says “cannot be set to 0”. `AT+RANGE` addresses pairs; mixed clamps need §7.3’s decoder. `AT+TOTALCURRENT` works only in MOD=1: 0 off, 1 accumulate, 2 accumulate and clear after TDC, 3 FPort 8 statistics; `b` divides 60 and is not 1 because four channels take over a second. `AT+SETCURRENT=a,b` sets or clears totals (channel 0–4, 0–4294967295 mA·min). These modes can need external power. If readings look wrong, §7.4 recommends checking and resetting `AT+CCAL=0,0,0,0`; re-read `AT+CFG` after a firmware change.

### Downloads and technical documents

| Resource                                     | Link                                                                                   |
| -------------------------------------------- | -------------------------------------------------------------------------------------- |
| CT04L documentation                          | https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/ct04l/ |
| CT04L payload decoder (repository root)      | https://github.com/dragino/dragino-end-node-decoder/tree/main/                         |
| Dragino firmware and downloads               | https://www.dragino.com/downloads/                                                     |
| LoRaWAN OTA firmware update guide            | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/        |
| General AT commands and downlinks (DLWS-005) | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/      |
| Frequency plans                              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/frequency-band/            |

§2.7 names a `CT04L_v1.0_TTN_Decoder.txt` payload formatter linked from the page; take the decoder from the matching firmware branch and confirm it handles the accumulation, FPort 7 and FPort 8 layouts if those modes are enabled. §2.10 and §6 link the same firmware download page, which is band-specific: load the image for the band printed on the label. §2.11 describes ThingsEye and Datacake integrations through The Things Stack, and §4.1 links a case study on monitoring an office’s power status. §7.5 links the UART adapter options (CP2101, CH340 or FT232) and §7.8 the TremoProgrammer or Dragino Sensor Manager utility for wired upgrades.

### Frequently asked questions

**Are clamps included?** No. §1.3 and §8 make them separate purchases: 100 A (SCT013G-D-100), 300 A (SCT024-300) or 600 A (SCT036-600), each 50 mA secondary and 100 cm lead.

**Which ratio setting?** `AT+PROPORTION=100/300/600` for four identical clamps; `AT+RANGE` for pairs; a per-channel decoder edit for mixed clamps (§7.3). A reading one third or one sixth of truth usually means a 300/600 A clamp is still at 100.

**What resolution and floor?** 0.01 A default, 0.001 A with `AT+RESOLUTION=1` (3-byte currents), and a 200 mA lower sampling limit on every channel.

**What is in the payload?** FPort 2: battery/flags, four amps, alarm; FPort 5: 8-byte status; FPort 3: 11-byte datalog; FPort 7: grouped samples; FPort 8: instant/max/average milliamps. No volts, watts or kWh.

**Is there a battery?** §1.1–§1.2 say no internal battery is required and describe harvesting; §1.4 says “Built-in battery, 3.0V \~ 4.8V”; payloads report a battery word. Activate once from USB-C (§2.1), and log that word at the quietest load before promising autonomy.

**How do interval alarms and datalog work?** Default interval 20 min via `AT+TDC` or downlink `01`+3 B; alarms add uplinks, rate-limited by `AT+ATDC`. For datalog set `SYNCMOD=1`, `PNACKMD=1` and `AT+TIMESTAMP`, then poll `31` + start/end/interval; `32 00` clears.

**AT commands do not answer.** Enter the last six AppSKey characters at 9600 baud within the 5-minute session; check the Type-C UART wiring in §1.8/§7.5.

**Is it a CS01-LB?** No: CS01-LB is single-channel; CT04L is four-channel. §2.2 and the fourth `AT+MOD` parameter retain text from other products.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino CT04L LoRaWAN 4-channel AC current sensor converter is a LoRaWAN 1.0.3 **Class A** current converter. It uplinks on its configured interval — 20 minutes by default — or when a current threshold alarm fires, and opens receive windows only after a transmission, so a downlink waits for the next uplink or alarm packet.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino CT04L LoRaWAN 4-channel AC current sensor converter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `ct04l-current`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The CT04L has no user-replaceable battery: §1.1 describes energy harvesting from the monitored current through the external clamps and §1.2 lists “No Internal Battery Required”. Before first use §2.1 requires the unit to be connected to a USB power source to activate it; after that the clamps power it and recharge it. A circuit that is de-energised supplies no power, so an unused channel cannot be relied on to keep the node awake.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

CT04L branches on FPort: 5 is the 8-byte status frame, 2 the 11-byte live reading (or the longer accumulation frame), 3 each 11-byte datalog record, 7 the continuous-sampling groups and 8 the instantaneous/maximum/average triplets. A decoder that assumes FPort 2 for everything will misparse the others. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default uplink period is 20 minutes (§2.1, §2.6.1); the manual’s examples use `AT+TDC=60000` for a 60-second bench test, and a threshold alarm adds an uplink between periods, limited by `AT+ATDC` (default 20 minutes between alarm packets). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

§5 is “To be updated”, so a worked budget starts from §1.4: 5 µA sleep at 3.3 V; 125 mA at 20 dBm (82 mA at 14 dBm). At the default 20 minutes, 72 FPort 2 uplinks/day at roughly 0.1 s airtime draw `72 × 0.1 × 125 / 3600 ≈ 0.25 mAh/day`; sleep adds `0.005 × 24 = 0.12 mAh/day`. That is under 1 mAh/day, so the harvest, not the radio, is limiting. §4.2 gives about 0.0172 mAh/detection, 0.0768 per single-channel uplink and 0.1094 per four-channel uplink, or roughly 0.6/0.9 mAh/day for one/four channels in its four-outage case. No harvesting curve is published: log FPort 5 battery over a week at the lowest load before promising autonomy.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The +22 dBm and −139 dBm figures are Dragino’s published radio specifications for the CT04L. The node is an energy harvester, so the 5 µA sleep current at 3.3 V and the 125 mA at +20 dBm and 82 mA at +14 dBm transmit currents describe the board rather than a battery life: §5 “Power Consumption” is marked “To be updated”. A clamp generates power only while its conductor carries current, so commissioning on a de-energised circuit needs the USB-C supply described in §2.1. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A CT04L is installed in a distribution board with its clamps around the phase conductors; a closed metal enclosure and adjacent cabling are unkind to 868 or 915 MHz. Keep the antenna outside a closed metal cabinet, clear of the clamp leads, and read the frequency-band byte in FPort 5 before blaming the gateway: each band needs its own firmware image (§2.9).

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

Here the budget question is whether the clamps can supply the pulse, not how long a cell lasts. With no harvesting curve, minimum primary current or storage figure, log the battery word in FPort 2/5 at the quietest time and after long idle. Keep the Type-C breakout reachable for first activation and de-energised bench work. `AT+ENCHANNEL=1,1,0,0` disables unused channels; avoid MOD=2 and `AT+TOTALCURRENT` on intermittent loads, because both hold the board awake and may need external power.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                                     |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                                       |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 (four-channel AC current), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                                       |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                            |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                                       |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                            |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                                        |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                                   |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                                          |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                                      |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino CT04L LoRaWAN 4-channel AC current sensor converter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The CT04L has no user-replaceable battery: §1.1 and §1.2 describe energy harvesting from the monitored current through the clamps and state that no internal battery is required, while §1.4 still lists a “Built-in battery, 3.0V \~ 4.8V”. Do not open the enclosure in search of a cell, do not fit one, and do not feed an external supply into the battery terminals — the USB Type-C port is the documented way to power the board for first use and bench work (§2.1, §7.10). Treat the clamps and their leads as part of a mains installation: isolate the circuit before fitting a clamp, never position a clamp around a bare live conductor, and dispose of any failed board through electrical-waste channels rather than opening it.

### Deployment scenarios

#### Three-phase feeder monitoring

Fit four same-size clamps to three phases and neutral, set `AT+PROPORTION` once and thresholds just above normal load. **Verify:** each channel against a clamp meter, alarm bits on a switched load, and FPort 5 band against the gateway.

#### Machine run/stop detection

Use one 100 A clamp and a low threshold so starts/stops send an alarm without touching the control circuit; keep `AT+ATDC` at a few minutes. **Verify:** alarm frames on stop and restart, and FPort 2 current against the nameplate.

#### Peak/average load survey

Run `AT+TOTALCURRENT=3,20` over a shift and read FPort 8 max/average, remembering the 200 mA floor and MOD=1 requirement. **Verify:** max is at least the panel ammeter reading and average lies between daily minimum and maximum.

#### Datalog backfill

With `SYNCMOD=1` and `PNACKMD=1`, missed records are marked no-ACK and resent every 10 s after recovery; poll `31` to fill the gap. **Verify:** timestamps bracket the outage and the count matches missed intervals.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino CT04L LoRaWAN 4-channel AC current sensor converter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                                               |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Channel reads ⅓ or ⅙ of truth                | 300/600 A clamp left at proportion 100                                                   | Set `AT+PROPORTION` or `AT+RANGE`; read back `AT+PROPORTION=?`                                                                                                                                                                                    |
| All channels near zero                       | Clamp around live+neutral pair or no conductor                                           | Clamp one conductor; clean faces and close latch                                                                                                                                                                                                  |
| Low/noisy small load                         | Below the 200 mA floor                                                                   | Accept the floor or use a smaller clamp                                                                                                                                                                                                           |
| No uplink after install                      | Never USB-activated, or circuit de-energised                                             | Activate with USB-C (§2.1); press ACT >3 s; read FPort 5 battery                                                                                                                                                                                  |
| Join Request but no Accept                   | Wrong suffix, keys or band firmware                                                      | Match band byte; re-enter DevEUI/AppEUI/AppKey; reflash                                                                                                                                                                                           |
| Reset when USB removed                       | Expected power-source switch (§7.1)                                                      | No action unless it repeats without USB; check harvesting                                                                                                                                                                                         |
| Alarm rejects/wrong level                    | v1.0 amps versus v1.1+ milliamps                                                         | Read firmware in FPort 5; use matching unit and read back                                                                                                                                                                                         |
| Downlink `0B` ignored                        | Sent one of three different layouts                                                      | Pick one length exactly, then read back `AT+CALARM=?`                                                                                                                                                                                             |
| FPort 3 has no channel 4                     | Table documents only three currents                                                      | Check firmware with Dragino; do not assume a 4-channel record                                                                                                                                                                                     |
| Poll gives 11 zeros                          | Empty window or clock not set                                                            | Widen window; set `AT+TIMESTAMP`; retry                                                                                                                                                                                                           |
| AT silent                                    | No password, wrong baud or timed out                                                     | Last six AppSKey chars, 9600 baud, within 5 min                                                                                                                                                                                                   |
| `AT+PROPORTION=0` refused                    | Zero is forbidden                                                                        | Use 100/300/600; change decoder for others                                                                                                                                                                                                        |
| MOD=2 uplink missing                         | TDC disabled; waits for `bb` groups                                                      | Wait for full group or return to MOD=1                                                                                                                                                                                                            |
| Meter correct but payload wrong              | Decoder mismatches resolution or model                                                   | Match `AT+RESOLUTION` and model `0x52`                                                                                                                                                                                                            |
| Drift after calibration                      | `AT+CCAL` left set                                                                       | Reset `AT+CCAL=0,0,0,0` (§7.4)                                                                                                                                                                                                                    |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                               |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                              |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2 (four-channel AC current), with status on 5; attach the product decoder; request status with downlink `26 01`; the reply arrives on FPort 5 as 8 bytes, and the CT04L sensor model byte is `0x52` |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                             |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                   |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                          |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                 |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                     |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                |

### References and validation

This page was written from the Dragino Documentation Center article **CT04L** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/ct04l/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino CT04L LoRaWAN 4-channel AC current sensor converter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the CT04L manual.** These are reproduced inconsistencies; where a setting is affected, the safer reading is given.

* **No battery, but battery voltage is reported.** §1.1 says harvesting “eliminat\[es] the need for an internal battery”; §1.2 says “No Internal Battery Required”; §2.1 says USB can “recharge it”. Yet §1.4 lists “Built-in battery, 3.0V \~ 4.8V”, and FPort 2/5 carry a battery word reading 4.800 V. Treat storage as unspecified.
* **Alarm units changed at v1.1.** §3.3.6 says thresholds are amps on v1.0 and milliamps later; its two examples (`20`, `10000`) show that change, §4.2 uses mA, and the v1.0/v1.1 split is not in one change log.
* **Downlink `0x0B` has three layouts:** 17-byte with 3-byte thresholds, 9-byte with 16-bit thresholds, and 11-byte two-step ending `01`/`02`. Read back `AT+CALARM=?`.
* **`AT+MOD` includes a CS01-LS parameter.** §3.3.5’s fourth parameter, “5V normally open … standby current 16mA”, is marked “valid only for CS01-LS” in the CT04L table.
* **Two overlapping ratio commands.** `AT+PROPORTION` is global, `AT+RANGE` works in pairs, and §3.3.9 points to FAQ 7.2 for mixed clamps while 7.3 has the decoder; neither says which command wins.
* **Proportion range** says “0 to 65535 (cannot be set to 0)”.
* **Datalog shows only three currents.** §2.8.4 fits Current 1–3 and a timestamp into 11 bytes, although `AT+PLDTA` below shows current4; no channel-4 poll field is documented.
* **Examples disagree.** §2.8.4’s stop time is `6B1B9598` but the text prints `65BDA528`; §2.6.3 quotes 4.90–4.92 A not in its payload (6.38–12.76 A); §2.6.4 repeats instant values as maxima and misprints channel 2.
* **ACT time is two values.** The §1.6 table says >3 s to activate; §2.1 and §2.4 also say “more than 5 seconds” / “5 seconds”. The table matches the LED sequence.
* **Text inherited from other products.** §2.2 says “The CB01-LB sends messages…”; §7.1 is headed “CT04”; §7.5 ends “Type-C Adapter <--> LHT65N/S”; §7.6/§7.8 refer to FAQ 6.1/7.4 when UART is 7.5; §7.8–7.9 mention “CT04L/LS” not in §8.
* **Missing §1.7 and empty §5.** Numbering skips 1.7; “Power Consumption” says only “To be updated”, though §1.4 gives sleep/transmit currents.
* **Battery arithmetic** says `0x12C0/1000 = 4800mV / 1000 = 4.800V`; the word is already in mV.
* **Unlisted 50 A clamp.** §1.2 promises “50A, 100A, 300A, 600A, etc.”; §1.3/§8 list only 100, 300 and 600 A.

Isolation, frequency range, sampling method, storage capacity and harvesting yield are omitted rather than contradictory.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
