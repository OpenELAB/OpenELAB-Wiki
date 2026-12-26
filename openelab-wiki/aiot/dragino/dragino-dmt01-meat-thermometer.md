---
description: >-
  Dragino DMT01 wireless meat thermometer guide: K10-BTS-P BLE probe, charging
  relay box, food −30…110 °C and ambient 0…380 °C limits, FPort 2 sensor data,
  FPort 3 datalog, FPort 5 device status, FPort
keywords:
  - Dragino DMT01
  - DMT01 wireless meat thermometer
  - K10-BTS-P probe
  - DMT01 LoRaWAN
  - DMT01 payload decoder
  - DMT01 FPort 2
  - DMT01 FPort 6
  - DMT01 datalog FPort 3
  - DMT01 downlink command
  - DMT01 BLE broadcast
  - DMT01 working mode
  - DMT01 alarm mode
  - DMT01 multi sampling
  - DMT01 firmware update
  - DMT01 troubleshooting
  - Dragino food thermometer LoRaWAN
---

# Dragino DMT01 Wireless Meat Thermometer: BLE Probe, Relay Box, FPort 2/3/5/6 Payloads and Downlinks

{% hint style="info" %}
**A two-part cooking thermometer: a food-grade Bluetooth probe (the K10-BTS-P) and a charging base that is also a LoRaWAN end node.** The probe measures −30…110 °C in food and 0…380 °C ambient; the base bridges BLE to LoRaWAN and uplinks FPort 2 every 60 seconds by default. **There are no AT commands — the DMT01 is configured by downlink or by the Android-only DeviceTool app — and the probe only streams live data in broadcast mode after firmware VX1.0.0.4.**
{% endhint %}

### What the Dragino DMT01 is — and what it is not

The **Dragino DMT01** is a wireless meat thermometer made of two parts: a **food-grade Bluetooth temperature probe** (the K10-BTS-P) and a **charging base that is also a LoRaWAN end node**. The probe — 126 mm long, 6 mm across — measures −30…110 °C inside food at ±0.5 °C and 0…380 °C of ambient (oven or grill) air at ±5 °C. The base holds and recharges the probe through the "recharge points" in its slot, reads the temperatures over Bluetooth Low Energy, and forwards them to a LoRaWAN network server. Dragino aims it at restaurants, central kitchens, catering, food processing and "cloud kitchens", as continuous evidence that a cook reached temperature.

**The split matters.** The probe has no LoRa radio and the base has no temperature sensor. That yields two modes. In **connection mode** — probe within BLE range — the base samples every 6 s and uplinks the last ten readings every 60 s on **FPort 2**. In **broadcast mode** — probe out of range (about 35 m in open air) — the probe advertises under the name `K10-BTS-P` and any BLE scanner can read it: a phone, or a Dragino BH01-LB hub that forwards the reading to the same network server. The base carries the 3000 mAh Li-ion battery, the USB Type-C port, the LoRaWAN keys, the FPort 3 datalog buffer, the LED, the ACT button and all configuration.

**What it is not.** Not a LoRaWAN thermometer — the probe cannot join a network. Not a standalone logger — the datalog lives in the base. Not an AT-command product: §3.1 says the DMT01 "can only be configured using Downlink commands and does not support configuration using AT commands". Not an outdoor instrument: the probe is IP67, but no IP rating is published for the wooden base. Not an ambient logger either: §3.2.6 limits alarm mode to the food probe temperature.

### Variant and order-code matrix

Order code **`DMT01-XX`**, where `XX` is the LoRaWAN band and nothing else changes. §6 lists nine suffixes.

| Suffix  | Band    | Notes                                                                |
| ------- | ------- | -------------------------------------------------------------------- |
| `EU868` | 868 MHz | standard European variant                                            |
| `EU433` | 433 MHz | legacy European band                                                 |
| `US915` | 915 MHz | sub-band 0–8 chosen in the network server                            |
| `AU915` | 915 MHz | sub-band 0–8                                                         |
| `AS923` | 923 MHz | the FPort 5 status byte also distinguishes AS923-1, -2 and -3 builds |
| `KR920` | 920 MHz | South Korea                                                          |
| `IN865` | 865 MHz | India                                                                |
| `CN470` | 470 MHz | sub-band 0x0B–0x0C                                                   |
| `CN779` | 779 MHz | China                                                                |

Two patterns are worth pointing out. **The band is firmware**: §2.5 says each band uses different firmware and that the user must update the firmware for their country, and the FPort 5 table lists fourteen band codes — adding KZ865, RU864, AS923-1/2/3 and MA869 — with no matching entry in §6. **The packing list is one line**: "DMT01 - Digital Meat Thermometer x 1", 190 × 80 × 50 mm, 310 g. It names no USB cable (although §1.10 requires the supplied white one) and no spare probe; the K10-BTS-P is the only probe in the manual, with no order code.

Firmware gates three behaviours:

| Behaviour                      | Requires                                         | Check without a tool                                                    |
| ------------------------------ | ------------------------------------------------ | ----------------------------------------------------------------------- |
| Switch mode by downlink or BLE | DMT01\_BLE v1.0.5 + DMT01\_LoRa v1.0.3 (FAQ 5.2) | BLE name: `DMT01` = old; `DMT01-BLE-LoRa-Mode` / `DMT01-BLE-Mode` = new |
| Configure mode over Bluetooth  | DeviceTool V1.11.0 or later (Android only)       | version shown in the app                                                |
| Live data in broadcast mode    | K10-BTS-P VX1.0.0.4                              | SUOTA shows the probe version                                           |

### Official specifications

The table is what §1.3 of the Dragino documentation centre page states, rearranged into probe, charger and common items.

| Item                         | Specification                                                                |
| ---------------------------- | ---------------------------------------------------------------------------- |
| Probe dimensions             | 126 mm long × 6 mm diameter                                                  |
| Food temperature             | −30…110 °C, accuracy ±0.5 °C                                                 |
| Ambient temperature          | 0…380 °C, accuracy ±5 °C                                                     |
| Probe wireless               | BLE 5.1; distance ≥ 30 m in open air (§2.5.3 says the link breaks near 35 m) |
| Probe battery                | 4 mAh; recharge < 2 hours; duration > 30 hours                               |
| Probe ingress protection     | IP67, dishwasher proof                                                       |
| Charger wireless             | BLE v5.1 + LoRaWAN                                                           |
| Charger power                | USB Type-C, +5 V; Li-ion 3000 mAh; recharge < 2 hours                        |
| Common DC supply             | +5 V via USB Type-C                                                          |
| Common operating temperature | **not stated** — the field is empty in §1.3                                  |

**What §1.3 does not publish.** No LoRaWAN version or class: the TTN walkthrough (§2.3) asks the user to choose a version in the console, and §3.1 only names the DLWS-005 stack. No sub-band selection command, although FPort 5 reports the sub-band (0–8 for US915/AU915, 0x0B–0x0C for CN470). No current consumption figures, so no honest battery-life estimate for the base is possible. No IP rating for the charging base. No flash capacity or record count for the datalog. No probe order code. And no figure for how quickly the first uplink follows activation — FAQ 5.3 gives ≤ 8 s for the probe–base BLE link.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer workbook carries **one DMT01 row** (row 102): IoT-Shop lists `DG-DMT01` — "DMT01 Wireless Food Thermometer (BLE, LoRaWAN)" — at **€89.13 including VAT**. The SKU is derived from the product URL rather than printed in the workbook, and no Antratek or EXP-Tech listing exists for the DMT01. Everything below therefore refers to that single listing and the official manual at `wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/`.

| Reseller shorthand                         | What the manual actually says                                                                                                                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Wireless meat thermometer, BLE + LoRaWAN" | True, but two devices: BLE from probe to base, LoRaWAN from base to gateway. The probe is not a LoRaWAN node                                                                                |
| "Up to 30 m wireless range"                | That is the probe-to-base BLE link. The LoRaWAN range belongs to the gateway network and is not a property of the DMT01                                                                     |
| "App monitoring"                           | The only apps the manual names are DeviceTool V1.11.0+ (Android, Bluetooth configuration) and EspBleOTA / SUOTA (Android, firmware). No consumer iOS app and no vendor cloud are documented |
| "Multi-probe"                              | The packing list is one thermometer. Broadcast mode lets one BH01-LB scan several DMT01 probes at once — that is a hub capacity statement, not a multi-probe kit                            |
| "Data logger"                              | Datalog exists (FPort 3), but the buffer lives in the base and is enabled by downlink `07 01`                                                                                               |
| "IP67"                                     | Probe only. The manual publishes no IP rating for the charging base                                                                                                                         |

Prices in the workbook include VAT where the column says "incl. VAT" and exclude it where the column says "excl. VAT" — the €89.13 IoT-Shop figure is a VAT-inclusive retail price, not comparable with EXP-Tech's VAT-exclusive column without the destination country's rate. The workbook also contains no row for a spare K10-BTS-P probe, for the white USB cable, or for the BH01-LB hub that broadcast mode depends on; those must be quoted separately.

### The official illustrations: what each figure shows

The DMT01 article is unusually picture-led: the probe, the charger, the LED, the app screens and the payload fields are largely documented as screenshots. These are the figures that carry engineering information.

![Dragino DMT01 food-grade stainless steel probe with the red ATTENTION label around the shaft](https://wiki.dragino.com/assets/images/1753592237986-145-272404d0362ee2e9c5067d739598d29b.png)

_§1 product photograph: the 126 mm × 6 mm stainless probe with the red "ATTENTION! PLEASE REMOVE THIS LABEL BEFORE USE" wrapper. The label is a shipping sticker, not part of the probe._

![DMT01 bamboo charging base with the probe seated in its slot](https://wiki.dragino.com/assets/images/1753592287802-550-7d486440851bb11c5b3ecaba8e8b005c.png)

_§1.5 appearance: the wooden charging base. The probe drops into the moulded channel; the recess at the far end holds the cable connector, and a metal plate sits on the top face beside the slot._

![DMT01 annotated diagram: recharge points, 380 °C ambient limit, 110 °C food limit, safety line, BLE probe, LED and button](https://wiki.dragino.com/assets/images/1756863662962-997-e52760c2994946848d59137a10d23c23.png)

_§1.5 annotated diagram — the one figure to read before first use. It marks the two "Recharge Point" contacts at the tip and the collar, the ≤380 °C ambient limit, the ≤110 °C food limit, the immersion "Safety Line", the "USB Port on side for Charging", the LED and the button, and spells out the two jobs of the base in yellow: "1) Recharge the Probe 2) Get data from BLE probe and send via LoRaWAN"._

![DMT01 probe label close-up: the label is not heat-resistant and must be removed before use](https://wiki.dragino.com/assets/images/1756191427184-804-0a12e9b7e382c8525f59607a935c8a9d.png)

_§1.5 detail: "This label is not heat-resistant. Must be removed before use." Cooking with the label on is the most common first-hour mistake._

![DMT01 charging base end view showing the repeater charging port and the charging status light](https://wiki.dragino.com/assets/images/1754907903533-701-c3e632cc9ca65af42f5b3786531040f3.jpg)

_§1.10: the USB Type-C "repeater charging port" and the "charging status light" on the end of the base. Solid red while the base charges, solid green when full; the green breathing LED means the probe is inserted and charging._

![DMT01 white USB Type-C charging cable](https://wiki.dragino.com/assets/images/1757304063113-766-d0e5777becd57e2d0da6b6ae44c221d2.jpg)

_§1.10: the "dedicated white USB cable". Dragino warns that third-party cables "may prevent the device from charging properly"; note that §7's packing list does not name the cable._

![DMT01 system overview: food-grade probe to charger over BLE, charger to gateway over LoRaWAN, gateway to the internet](https://wiki.dragino.com/assets/images/1753622303925-386-30f4ee7a1e331c177474504d98084ef3.png)

_§2.1 connection mode: the food-grade probe talks BLE to the charger, and only the charger holds the LoRaWAN link to the gateway and the internet. Swap the charger for a BH01-LB and the same drawing becomes broadcast mode._

### Commissioning: from unboxing to first uplink

Two things go wrong for new users far more often than anything else: the probe is left uncharged, and the probe is taken out of range before the LoRaWAN join has completed. Follow the order below.

#### Step 1 — Charge the base, then the probe

Plug the supplied white USB cable into the repeater charging port on the end of the base (§1.10): the charging light is solid red while charging and solid green when full, under two hours in both cases. The base may arrive flat because of "uncertain transit and storage duration", so charge it on receipt. Then seat the probe in its slot — the LED breathes green while the probe charges and goes out the moment it is lifted. No breathing green means the probe is not seated properly: take it out and put it back.

#### Step 2 — Remove the red label from the probe

Pull the "ATTENTION!" wrapper off the shaft. It is not heat-resistant and is not part of the product.

#### Step 3 — Register the DMT01 on a LoRaWAN server (OTAA)

The DMT01 joins with OTAA using the DevEUI, AppEUI and AppKey on the registration sheet inside the box. In The Things Stack: create the application, choose **Register end device**, select **Enter end device specifics manually**, set the frequency plan to match the order code (EU868 for a `DMT01-EU868`) and pick the LoRaWAN version; put the AppEUI from the sheet into the **JoinEUI** box (the DMT01 still calls it AppEUI), add the DevEUI and AppKey, give it an end-device ID and register. The keys are not printed on the base — keep the sheet.

#### Step 4 — Activate with a 3-second press

**Take the probe out of the base first.** Hold ACT for more than three seconds: the LEDs alternate red and green for three seconds, the DMT01 enters working mode and starts joining. §1.9 adds that every activation also returns the device to the default **BLE/LoRa** working mode.

#### Step 5 — Seat the probe, then take it out again

After the join, seat the probe and let the BLE link come up (about 8 s after removal per FAQ 5.3 — a single green blink confirms it). Take the probe out; the first FPort 2 frame should arrive within a minute, because the default multi-sampling setting is one sample every 6 s, ten per uplink.

| Trigger                     | Port    | Contents                                                                |
| --------------------------- | ------- | ----------------------------------------------------------------------- |
| Probe removed from the base | FPort 6 | timestamp, `0x02` PROBE\_OUT, BoxBat                                    |
| Probe seated and charged    | FPort 6 | timestamp, `0x03` PROBE\_FULL, BoxBat                                   |
| Probe seated, idle          | FPort 6 | timestamp, `0x04` KEEP\_ALIVE every 2 hours                             |
| Normal running              | FPort 2 | timestamp, DevMode, probe MAC, ProbeBat, BoxBat, ten food/ambient pairs |
| After downlink `0x26 01`    | FPort 5 | model, firmware version, band, sub-band                                 |

### Uplink payload decoding: FPort 6, FPort 5 and FPort 2

Four uplink ports: **FPort 2** temperature, **FPort 3** datalog replay, **FPort 5** status reply, **FPort 6** probe events. Timestamps are UNIX seconds; multi-byte values are little-endian.

#### FPort 6 — probe in-place detection and status

Six bytes: a 4-byte timestamp, a 1-byte ProbeEvent and a 1-byte BoxBat (the base's battery percentage).

| ProbeEvent | Meaning                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| `0x01`     | PROBE\_IN — probe placed in the base                                                                     |
| `0x02`     | PROBE\_OUT — probe taken out                                                                             |
| `0x03`     | PROBE\_FULL — probe finished charging                                                                    |
| `0x04`     | KEEP\_ALIVE — base online; every 2 h while the probe stays in the base and the base is not in deep sleep |

Worked example (§2.3.1): `68946BB4 04 32` → timestamp 0x68946BB4 = 1754557364 (7 August 2025, 09:02:44 UTC), ProbeEvent `04` KEEP\_ALIVE, BoxBat `0x32` = 50 %.

#### FPort 5 — device status

Downlink `0x26 01` makes the base answer on FPort 5 with five bytes: **Sensor Model** (`0x4B` for the DMT01), **Firmware Version** (2 bytes, e.g. `0x0101` = v1.0.1), **Frequency Band**, **Sub-band**. Band bytes: `01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08` AS923-1, `09` AS923-2, `0A` AS923-3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869. Sub-band is `0x00`–`0x08` for US915/AU915, `0x0B`–`0x0C` for CN470, `0x00` elsewhere.

#### FPort 2 — sensor data

4 + 1 + 6 + 1 + 1 + 2n bytes: **Timestamp**, **DevMode**, **MACaddr**, **ProbeBat**, **BoxBat**, then _n_ pairs of **food temperature** and **ambient temperature**. With the default _n_ = 10 the frame is 53 bytes. **Samples run oldest first** — sample 1 from the start of the window, sample 10 from just before the uplink. DevMode: `01` BLE/LoRa, `02` LoRa-only, `03` BLE-only.

Temperatures are signed 16-bit little-endian in tenths of a degree: swap the bytes, then test bit 15. `D3 00` → 0x00D3 = 211 → 21.1 °C. `7D 80` → 0x807D, bit 15 set → mask to 0x007D = 125 → −12.5 °C. The formula `-(v & 0x7FFF)/10` is the one to implement.

```python
import struct
def decode_fport2(b):
    ts, = struct.unpack_from('<I', b, 0)
    devmode, mac = b[4], b[5:11].hex().upper()
    probebat, boxbat = b[11], b[12]
    samples = [(f / 10.0, a / 10.0) for f, a in
               (struct.unpack_from('<hh', b, i) for i in range(13, len(b) - 1, 4))]
    return ts, devmode, mac, probebat, boxbat, samples
```

On a frame shaped like the manual's screenshot — `689085D7 01 C12309250F1A 64 46 …` — this yields timestamp 1754301911 (4 August 2025, 10:05:11 UTC), DevMode BLE/LoRa, MAC C1:23:09:25:0F:1A, ProbeBat 100 %, BoxBat 70 %, then ten pairs.

**What is not in the payload:** millivolt battery readings, a packet counter, probe RSSI (added only by a BH01-LB capture) or a per-sample timestamp — one UNIX time covers the whole window.

### Bluetooth broadcast payloads: relay box and probe

Two devices broadcast, and they look different in a scanner.

**The charging base** advertises as `DMT01-BLE-LoRa-Mode` (BLE/LoRa mode) or `DMT01-BLE-Mode` (BLE-only) on firmware v1.0.5 and later; older units advertise as plain `DMT01` (FAQ 5.2). §2.4.1 shows a raw advertisement from nRF Connect:

`0201060609444D5430310EFF 01C12309250F1AD100CD006446 0512E001E001`

The first 12 bytes are the Bluetooth header and the last 6 the trailer, so the payload is `01 C1 23 09 25 0F 1A D1 00 CD 00 64 46`: DevMode `01` (BLE/LoRa); MAC `C12309250F1A` → C1:23:09:25:0F:1A; food `D1 00` → 0x00D1 = 209 → 20.9 °C; ambient `CD 00` → 205 → 20.5 °C; ProbeBat `0x64` = 100 %; BoxBat `0x46` = 70 %.

**Read the byte order from the example, not the bullet list.** §2.4.1 introduces the fields as DevMode, MAC, ProbeBat, BoxBat, food, ambient — but the packet it decodes puts the two temperatures directly after the MAC and the two battery bytes last. A decoder written from the bullets reads a temperature as a battery level and a battery byte as a temperature.

**The probe** advertises only when it has lost the base. Scan for `K10-BTS-P`; the scan response carries the name (ASCII `4B31302D4254532D50`) and the advertisement the data. Dragino's example

`020106 17FF4852010000000000000000 9EF1024DB36C 2401 1601 32 0303F5FE 0A094B31302D4254532D50`

gives BLE address 6C:B3:4D:02:F1:9E (byte-reversed), food `24 01` → 0x0124 = 292 → 29.2 °C, ambient `16 01` → 278 → 27.8 °C, battery `0x32` = 50 %. `BD 80` → −18.9 °C shows the sign rule.

**The firmware caveat.** On probe firmware VX1.0.0.3 the probe only measures while connected; FAQ 5.1 says it stops sampling when it leaves the base and repeats the last value. Live data in broadcast mode needs K10-BTS-P **VX1.0.0.4** via SUOTA.

### Capturing the probe with a BH01-LB hub

Broadcast mode exists so a second Dragino device — the **BH01-LB** (or solar BH01-LS) — can collect the probe's advertisement and forward it over LoRaWAN.

**The hub scans for DMT01 probes by default.** It can pick up several probes in one scan and uplink them in one packet; §2.5.2 quotes 18 + n bytes on **FPort 2**, capped at 252 bytes and split if larger. Dragino publishes a decoder, `BH01-LB_Decode_V1.0.1.txt`, and shows the parsed output in The Things Stack.

**Scanning only happens in windows.** §2.5.3: the scanner runs (a) when the periodic timer fires — `AT+TDC`, 20 minutes by default; (b) when ACT is pressed for 1–3 s; or (c) at reset. If nothing is heard the payload is all zeros. That is normal.

**To stop the hub hearing other beacons**, send `AT+MODEL=0300` over serial or the downlink `0x080300` from the network server; both restrict it to DMT01 probes.

**Capture only works if the BLE link is truly broken.** The probe switches to broadcast mode only beyond the base's range — about 35 m in open space (§2.5.3) — so a hub next to the probe hears nothing while the base is in range. The tell-tale: while the probe is disconnected the DMT01's own uplink reads zeros except the timestamp.

The hub-side fields are timestamp, MAC, working mode (`04` for the DMT01 mode), payload length, food temperature, ambient temperature, probe battery and probe RSSI (`0xCB` = −53 dB) — the last left out of Dragino's default decoder and escaped in JSON. Provision **the hub's** DevEUI and AppKey on the server: in broadcast mode the probe is not a LoRaWAN device.

### Datalog, time synchronisation and FPort 3 replay

The datalog covers a dropped network. §2.6.1: the DMT01 waits for an ACK on every uplink; if none arrives it marks the record NON-ACK, stores the sample and resends when the network answers again.

**How it works.** Every uplink goes out in CONFIRMED mode. A failed frame is not retransmitted immediately — it is flagged NON-ACK and the device keeps sampling. When a later uplink is acknowledged it treats the network as restored and flushes the stored records at 10-second intervals (§2.6.2). Enable with downlink `07 01`, disable with `07 00` — the same confirmed-mode command as §3.2.4.

**Time is the weak point.** Stored records carry the base's clock, so the clock must be right. §2.6.4: after joining the device sends the LoRaWAN `DeviceTimeReq` MAC command and the server answers `DeviceTimeAns`. This needs a server at LoRaWAN 1.0.3 (MAC v1.0.3) or later — ChirpStack, The Things Stack v3 and Loriot support it; The Things Stack v2 does not and discards the uplink carrying it. The sync interval is set with downlink `0x28`, default **10 days**.

#### FPort 3 payload layout

| Bytes | Field                                                   |
| ----- | ------------------------------------------------------- |
| 4     | Timestamp (UNIX, little-endian)                         |
| 1     | DevMode                                                 |
| 6     | MAC address                                             |
| 1     | ProbeBat                                                |
| 1     | BoxBat                                                  |
| 1     | Message Type (`0x40` = POLL\_REPLY)                     |
| 1     | tempDataLength — total temperature bytes in this record |
| 2n    | food 1, ambient 1, … food n, ambient n                  |

Samples run **oldest to newest**. Each entry is **11 bytes** and a record is padded to the largest entry count the data rate allows: §2.6.5's US915 example gives DR0 = 11 bytes (1 entry), DR1 = 53 bytes (4 entries), DR2 = 11 entries, DR3 = 22 entries. An empty poll returns 11 zero bytes.

**Polling.** Downlink `0x31` carries a start and a stop time of four bytes each: `31 6892FD70 68931030` asks for the window between 6 August 2025 07:00:00 and 08:20:00 UTC.

**Worked record:** `68930FD2 01 C12309250F1A 64 3C 40 28 E000 EA00 DF00 EA00 …` → timestamp 1754468306 (6 August 2025, about 08:18 UTC), DevMode BLE/LoRa, MAC C1:23:09:25:0F:1A, ProbeBat 100 %, BoxBat 60 %, Message Type 0x40 POLL\_REPLY, tempDataLength 40 (ten pairs), food 1 `E0 00` = 22.4 °C, ambient 1 `EA 00` = 23.4 °C, food 2 `DF 00` = 0x00DF = 223 → 22.3 °C (the manual prints 25.3 — see the validation notes).

### Working modes: BLE/LoRa, LoRa-only and BLE-only

The base has three operating modes (§2.7). The probe is independent — it always measures and always broadcasts when disconnected — but the base decides which radios it runs.

| Mode               | Base behaviour                                 | Downlink    |
| ------------------ | ---------------------------------------------- | ----------- |
| BLE/LoRa (default) | Bluetooth broadcast and LoRaWAN simultaneously | `0x0B 0x01` |
| LoRa-only          | LoRaWAN only, no Bluetooth broadcast           | `0x0B 0x02` |
| BLE-only           | Bluetooth broadcast only, no LoRaWAN uplinks   | `0x0B 0x03` |

**By downlink.** Send the two-byte command on port 1 in The Things Stack's _Schedule downlink_ panel, as in the §2.7.1.1 screenshot where `0B 02` is queued. Because the device is downlink-triggered, the command lands on the next uplink.

**By Bluetooth, with DeviceTool.** §2.7.1.2: install Devices.tool **V1.11.0 or later** (Android only), open it, tap the three-dot menu, choose **DMT01 Config**, scan and connect, set the mode, then disconnect. Older builds lack the entry (FAQ 5.2).

**The LED confirms it:** solid red for three seconds.

Three rules catch people out. (1) **Remove the probe** before any Bluetooth configuration or OTA session — §2.7.2 says so for relay-box configuration, downlink configuration and OTA alike. (2) **Activation resets the mode**: §1.9 says each activation returns the DMT01 to the default BLE/LoRa mode. (3) **The BLE name reveals the firmware**: `DMT01-BLE-LoRa-Mode` / `DMT01-BLE-Mode` are new builds; plain `DMT01` is old firmware that cannot be switched remotely at all.

**Why switch?** LoRa-only removes a second radio and its advertising where the base only reports; BLE-only is for bench work and range testing — no join, no uplinks, the quickest way to confirm a probe is broadcasting before involving a gateway.

### Downlink command reference

The DMT01 has **no AT command set** (§3.1). Everything is configured by downlink on port 1; the common DLWS-005 commands (uplink interval, RF parameters, reboot) are documented at `wiki.dragino.com/docs/LoRaWAN-General-Configuration/`. The DMT01-specific set:

| Command               | Payload                 | Function                                        | Notes                                                      |
| --------------------- | ----------------------- | ----------------------------------------------- | ---------------------------------------------------------- |
| Set transmit interval | `01 aa bb cc`           | TDC uplink interval, 3 bytes big-endian seconds | `01 00 00 1E` = 30 s; `01 00 00 3C` = 60 s                 |
| Get device status     | `26 01`                 | Triggers the FPort 5 reply                      | Model, firmware, band, sub-band                            |
| Clear flash record    | `08 01`                 | Deletes all stored datalog records              | Use after draining the log                                 |
| Confirmed mode        | `07 01` / `07 00`       | Confirmed uplinks and NON-ACK storage on / off  | §2.6.2 calls the same command enabling non-ACK sending     |
| Time sync interval    | `28 nn`                 | Sync every `nn` days (default 10)               | `28 01` = daily                                            |
| Alarm thresholds      | `09 aa aa bb bb`        | Min and max food temperature, 0.1 °C units      | `09 00 64 03 84` = 10.0–90.0 °C; `09 00 00 00 00` disables |
| Multi-sampling        | `0A aa aa bb`           | Sampling interval (6–65535 s), count 1–12       | `0A 00 06 0A` = 6 s × 10 → one uplink per minute           |
| Working mode          | `0B 01` / `02` / `03`   | BLE/LoRa, LoRa-only, BLE-only                   | Solid red LED for 3 s on success                           |
| Poll datalog          | `31 <start:4> <stop:4>` | Replays FPort 3 records between two UNIX times  | See the datalog section                                    |

**Delivery.** Downlinks queue on the server and arrive at the next uplink. In The Things Stack use _Messaging → Downlink → Schedule downlink_, set the FPort, type the bytes in _Payload_, and tick _Confirmed downlink_ only if you want the server to retry.

**Three commands have dual documentation.** `0x07` is "Confirmed Mode" in §3.2.4 and "Enable Datalog" in §2.6.2 — one byte, one mechanism. `0x28` is a day count in §3.2.5 (default 10) and an enable switch in §2.6.4 (`28 01` / `28 00`) — read it as a day count. `0x09` and `0x0A` have no read-back command, so record what you sent. There is also no documented read command for the current TDC: §3.2.1 gives a write form only, unlike the AT-style Dragino nodes where `AT+TDC=?` returns the setting.

### Alarm mode and multi-sampling: the two commands that shape the data

#### Alarm mode — downlink `0x09`

§3.2.6: when the sampled food temperature falls below or exceeds the thresholds the device alarms and changes its sampling. The payload is the command plus four bytes: minimum and maximum as 16-bit big-endian integers in tenths of a degree.

| Example    | Payload          | Meaning                                                |
| ---------- | ---------------- | ------------------------------------------------------ |
| Thresholds | `09 00 64 03 84` | min 0x0064 = 100 → 10.0 °C; max 0x0384 = 900 → 90.0 °C |
| Disable    | `09 00 00 00 00` | alarm mode off                                         |

The minimum may not go below −30 °C and the maximum may not exceed 110 °C — the probe's own limits. When a threshold is crossed, **sampling runs every 6 s and each set of readings is uploaded immediately**, suspending the normal 60-second batch. Alarm mode applies to food temperature only, never ambient. The traffic consequence is real: an alarm can mean up to ten times the uplinks per minute, so size the duty-cycle budget and the battery expectation for it.

#### Multi-sampling — downlink `0x0A`

§3.2.7: "perform multiple samples and upload the data together in a single transmission". Three bytes after the command: a 16-bit sampling interval in seconds (6–65535) and a one-byte count (1–12).

* Default `0A 00 06 0A` — one sample every 6 s, ten per uplink → one uplink a minute.
* Fast `0A 00 06 01` — one sample every 6 s, sent alone.
* Sparse `0A 00 3C 0C` — one sample a minute, twelve per uplink → one uplink every 12 minutes.

The count sets the FPort 2 length: 13 + 4n bytes, so _n_ = 12 is the largest batch and 65 bytes the longest default-class frame.

**Interaction with `0x01`.** §2.3.3 says the uplink interval is "determined by the probe sampling interval multiplied by the number of samples, as configured in the Multi-Sampling command". §3.2.1 calls `0x01` the transmit interval, also called TDC. The manual never says which wins. Treat `0x0A` as the FPort 2 cadence while sampling and `0x01` as the general TDC, then verify on the server's live feed.

### Battery, charging and power budget

| Battery       | Capacity        | Recharge                   | Quoted runtime    | What drains it                                                       |
| ------------- | --------------- | -------------------------- | ----------------- | -------------------------------------------------------------------- |
| Probe         | 4 mAh           | < 2 h in the base          | > 30 h            | 6-second sampling while connected; BLE advertising in broadcast mode |
| Charging base | 3000 mAh Li-ion | < 2 h over USB Type-C +5 V | **not published** | LoRaWAN uplinks, BLE link and advertising, LED                       |

**The probe's 30 hours is one charge.** One charge covers slightly more than a day of continuous cooking, or several shorter sessions; the base tops it up whenever the probe is parked. The contacts are the two "recharge points" in the §1.5 diagram, at the tip of the slot and at the collar, and they only work when the probe is fully seated.

**Charge the base with the supplied white cable.** §1.10: the cable "is designed with a specific charging protocol"; third-party cables "may prevent the device from charging properly". The same note warns the unit may arrive flat after transit and that if the LED does not breathe green the probe should be lifted out and reinserted.

**Low battery is announced twice.** A red LED blinking for 15 seconds means the base is at or below 20 % (§1.7); over the air BoxBat is a percentage on FPort 2, FPort 6 and FPort 3, so a server alert on `BoxBat < 20` is the remote equivalent.

**Deep sleep.** Three ACT presses put the base into deep sleep (green flash, red flash, LED out — §1.7, §1.9); there is no LoRaWAN activity at all, which is the shipping state (§1.6). To wake it, remove the probe and hold ACT for more than three seconds; the base resets its LoRa module and rejoins.

**What you cannot calculate.** No sleep, transmit or receive current is published for the base, so any "months of battery life" claim on a reseller page is an estimate. Bench-measure it: log BoxBat on FPort 2 for a week at the intended interval and read the slope.

### Firmware updates: LoRa OTA and BLE OTA

The base has two software parts (§4): **LoRa**, updated over the air, and the **BLE/controller** part, updated over Bluetooth.

**LoRa firmware — over the air.** §4.1: use Dragino's **Sensor Manager Utility** (v1.5 in the screenshot) with the DevEUI and password, pick the file for the correct band (the screenshot uses `EU868 (22).bin` for a `LoRa_Freq: EU868` unit), press _Start upgrade_. The band selector matters: a US915 image on an EU868 unit will not join. The same route delivers the working-mode patch (DMT01\_LoRa v1.0.3). If the tool sits at "Please wait…", remove the probe and press the button for three seconds to reset the base.

**BLE firmware — EspBleOTA, Android only.** §4.2: install the EspBleOTA APK, grant Bluetooth permission, pull the scan list to rescan, select `DMT01`, pick the firmware file from the phone's storage and wait. The app is Android-only and asks for the file path.

**Probe firmware — SUOTA, Android only.** Most units need this (FAQ 5.1). Install the Renesas SUOTA app and the `K10-BTS-P-OTA-VX1.0.0.4.bin` file; make sure the probe is disconnected from the base and from every other Bluetooth tool; SCAN, connect, _UPDATE DEVICE_, select the `.bin`, send, confirm the reboot. Reconnect and check the version reads **VX1.0.0.4**. Without it the probe stops measuring once it leaves the base.

**The mode-switching floor.** FAQ 5.2: remote mode switching needs **DMT01\_BLE v1.0.5 and DMT01\_LoRa v1.0.3**; older units switched only with the physical button, which Dragino removed to prevent accidental presses. Check by scanning: `DMT01` = old, `DMT01-BLE-LoRa-Mode` / `DMT01-BLE-Mode` = new. Use DeviceTool **V1.11.0 or later** for the Bluetooth route. **Always remove the probe before an OTA session** (§2.7.2, §4.1).

### Worked examples

#### Example 1 — decode an FPort 2 batch

Frame: `689085D7 01 C12309250F1A 64 46 D300 CD00 D400 CE00 …`

1. Timestamp `68 90 85 D7` → 0x689085D7 = 1754301911 → 4 August 2025, 10:05:11 UTC.
2. DevMode `01` → BLE/LoRa: the probe is connected to the base.
3. MAC `C12309250F1A` → C1:23:09:25:0F:1A; ProbeBat `64` = 100 %; BoxBat `46` = 70 %.
4. Food `D3 00` → 0x00D3 = 211 → 21.1 °C; ambient `CD 00` → 205 → 20.5 °C. Repeat: with the default setting the frame holds ten pairs, oldest first.

#### Example 2 — a negative temperature

`7D 80` → swap to 0x807D; bit 15 set → 0x807D & 0x7FFF = 125 → −12.5 °C. The probe's own `BD 80` → 0x80BD & 0x7FFF = 189 → −18.9 °C.

#### Example 3 — PROBE\_OUT on FPort 6

`68946BB4 02 32` → timestamp 1754557364 (7 August 2025, 09:02:44 UTC), ProbeEvent `02` PROBE\_OUT, BoxBat `32` = 50 %. Two hours later, if the probe is still seated, expect `… 04 32` as KEEP\_ALIVE.

#### Example 4 — alarm between 60 °C and 75 °C

60.0 °C → 600 = 0x0258; 75.0 °C → 750 = 0x02EE. Downlink `09 02 58 02 EE`; cancel with `09 00 00 00 00`. Verify by watching the FPort 2 cadence drop to one frame per sample above 75 °C.

#### Example 5 — poll the night's datalog

Gateway down 18:00 to 06:00: convert both to UNIX seconds and send `31 <start> <stop>`. The base answers on FPort 3 with as many 11-byte entries as the data rate allows per frame, oldest first; an empty poll returns 11 zero bytes.

#### Example 6 — status after a firmware flash

`26 01` → FPort 5 `4B 01 05 01 00`: model 0x4B = DMT01, firmware 0x0105 = v1.0.5, band 0x01 = EU868, sub-band 0x00. An answer of `4B 01 01 01 00` (v1.0.1) means an OTA is needed before promising downlink mode control.

### Acceptance testing and performance baseline

| #  | Test           | How                                             | Pass criterion                                        |
| -- | -------------- | ----------------------------------------------- | ----------------------------------------------------- |
| 1  | Base charges   | Supplied white cable                            | Solid red, then solid green in under 2 h              |
| 2  | Probe charges  | Seat the probe                                  | Green breathing LED; off on removal                   |
| 3  | OTAA join      | Register keys, hold ACT > 3 s                   | Join accept; red/green alternation for 3 s            |
| 4  | Status reply   | Downlink `26 01`                                | FPort 5, model 0x4B, correct band byte                |
| 5  | Probe link     | Seat then remove the probe                      | Single green blink; `02` PROBE\_OUT on FPort 6        |
| 6  | Sensor data    | Probe out in ambient air                        | FPort 2 every \~60 s, 53-byte frames, 10 pairs        |
| 7  | Accuracy       | Ice water (0 °C) and a hot reference            | Within ±0.5 °C across the food range                  |
| 8  | Alarm mode     | `09 00 64 03 84`, take the probe past the limit | Sampling every 6 s, immediate uploads                 |
| 9  | Multi-sampling | `0A 00 06 0C` then back to `0A 00 06 0A`        | Frame length follows 13 + 4n                          |
| 10 | Datalog        | `07 01`, block the gateway, unblock, poll `31`  | NON-ACK records replayed on FPort 3                   |
| 11 | Mode switch    | `0B 02` then `0B 01`                            | Solid red 3 s; BLE name changes accordingly           |
| 12 | Broadcast mode | Walk the probe > 35 m with a BH01-LB nearby     | `K10-BTS-P` heard; BH01-LB FPort 2 carries the probe  |
| 13 | Probe firmware | SUOTA scan and read version                     | VX1.0.0.4 or later if broadcast live data is required |

**Baseline to write on the sheet:** 53-byte FPort 2 frames at the default cadence; 6-byte FPort 6 events; 5-byte FPort 5 replies; first FPort 2 within 60 s of probe removal; BLE re-link within \~8 s (FAQ 5.3).

### Maintenance and lifecycle

**The probe is the consumable-adjacent part.** It is IP67 and dishwasher-proof — the only IP rating in the document — so daily cleaning is a dishwasher cycle or a wash with the label off. Inspect the two recharge contact rings for grease and sauce residue; a film on the contacts is the usual reason a probe stops charging in the slot. The probe's 4 mAh cell ages; a probe that no longer gives its stated > 30 h per charge is the unit to replace, and Dragino publishes no celldegradation curve.

**The charging base stays dry.** No IP rating is published for the wooden enclosure, so it belongs on a shelf away from the range, not on the pass. Treat the USB Type-C port as the weak point: a damaged port is not field-replaceable per the documentation.

**Firmware hygiene.** Record the FPort 5 status reply (firmware version, band, sub-band) at commissioning and after every OTA. Dragino's changelog is the only source for what each build fixes, and the manual's own support routes — FAQ entries — depend on knowing the build: old BLE firmware cannot switch mode remotely, and probe VX1.0.0.3 does not measure in broadcast mode.

**Datalog housekeeping.** The flash buffer is cleared with downlink `08 01`. Agree a policy: either drain the log after every network outage and clear it, or clear it on a schedule. Leaving an old log in place mixes a previous session's records into later polls, since FPort 3 carries only the stored timestamps, not a session identifier.

**Spares and consumables.** Dragino lists only the DMT01 kit in §7 and no probe order code; in practice a site with several bases wants one spare probe and one spare base per ten units. The white USB cable is the only approved charger and is not itemised in the packing list, so order spares with the kit.

**End of life.** Both batteries are internal; the manual documents no user-replaceable cell. Recycle through WEEE for the electronics and treat the probe as mixed stainless/electronics waste.

### Deployment scenarios

**Restaurant kitchen — one base on a shelf.** The base sits within Bluetooth range of the line (well inside 30 m), connected to the network server through the venue's LoRaWAN gateway or a public one. The probe goes into the joint, the chef watches the temperature; when the probe is returned to the base it recharges. FPort 6 PROBE\_OUT / PROBE\_IN gives a passive record of how many times a probe left the cradle, which is the audit trail HACCP asks for.

**Large site — the probe leaves the base.** Two rooms of the same complex, or a probe walked to a different part of a central kitchen, means broadcast mode. Place a BH01-LB where it hears the probe and sends the readings to the same network server. Remember the two preconditions: the BLE link to the base must actually be broken (roughly 35 m), and the probe must be on VX1.0.0.4.

**Pilot without a gateway.** BLE-only mode plus a phone running nRF Connect is the fastest way to show a customer the probe working: no LoRaWAN join, no server. It is also the mode to leave a unit in on a bench so it does not consume uplinks.

**Cold chain and transport.** Nothing in the manual makes the DMT01 a transport logger — no accelerometer, no cellular, no IP rating for the base — but the datalog (FPort 3) plus the 30-hour probe battery covers a cooking shift, not a multi-day shipment. Size expectations accordingly.

**Multi-probe kitchens.** One BH01-LB scans several DMT01 probes in each window, and the DMT01 itself is one probe per base. Where the requirement is "six pans, six probes", the architecture is six bases — or six probes in broadcast mode with a hub that filters to DMT01 only (`AT+MODEL=0300`).

### Troubleshooting

| Symptom                                            | Likely cause                                                                          | Fix                                                                                              |
| -------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Temperature reads 0 °C (32 °F)                     | No valid reading: probe out of range, link not yet up, or BLE interference (FAQ 5.3)  | Re-seat the probe; allow \~8 s for the link; move the base closer                                |
| Probe stops changing temperature in broadcast mode | Probe firmware VX1.0.0.3 stops sampling when disconnected (FAQ 5.1)                   | Upgrade the probe to VX1.0.0.4 with SUOTA                                                        |
| Downlink `0x0B` or DeviceTool does nothing         | Old firmware — remote mode switching starts at DMT01\_BLE v1.0.5 / DMT01\_LoRa v1.0.3 | Check the BLE name; OTA both parts; DeviceTool V1.11.0+                                          |
| DeviceTool has no "DMT01 Config" entry             | App older than V1.11.0                                                                | Update the app (Android only)                                                                    |
| Probe not charging in the base                     | Not seated, dirty recharge contacts, or base battery flat                             | Wipe the contacts; re-seat; charge the base with the supplied white cable                        |
| Base does not charge                               | Third-party cable (§1.10)                                                             | Use the supplied white USB cable                                                                 |
| No FPort 2 after join                              | Probe still in the base; wrong band; device in deep sleep                             | Remove the probe; check the FPort 5 band byte; hold ACT > 3 s                                    |
| FPort 2 temperatures are nonsense                  | Byte order reversed, or sign bit not masked                                           | Little-endian; use `-(v & 0x7FFF)/10` for negatives                                              |
| FPort 3 poll returns 11 zero bytes                 | Nothing stored in the window, or datalog not enabled                                  | Enable `07 01`; widen the start/stop times; check the clock                                      |
| Datalog time-stamps are wrong                      | No DeviceTimeReq support on the server (TTN v2)                                       | Use a LoRaWAN 1.0.3 server; set `0x28`                                                           |
| BH01-LB uplink is all zeros                        | No probe heard in the scan window                                                     | Trigger with ACT 1–3 s; wait for the 20-minute TDC; confirm the probe is out of the base's range |
| BH01-LB never sees the probe                       | Probe still connected to the base                                                     | Take the probe beyond \~35 m; watch for zeroed DMT01 data                                        |
| LED blinks red for 15 s                            | Base battery at or below 20 %                                                         | Charge the base                                                                                  |
| Device silent after a triple ACT press             | It is in deep sleep                                                                   | Remove the probe, hold ACT > 3 s to reset and rejoin                                             |

### Frequently asked questions

**Does the box include the probe and the cable?** §7 lists "DMT01 - Digital Meat Thermometer x 1"; the manual does not itemise the USB cable even though §1.10 requires the supplied white one. Confirm the cable with the reseller.

**Can I use my own USB charger?** The cable is the constraint, not the adapter: Dragino says use the supplied white cable. Any +5 V USB source is fine.

**How often does it uplink?** Every 60 s by default: a 6-second sampling interval times ten samples per uplink (`0A 00 06 0A`). Change either with `0x0A`.

**Why are there ten temperatures in one payload?** The base batches ten samples per uplink, oldest first; the last is the most recent.

**Can I read it with my phone?** Yes, in broadcast mode: `K10-BTS-P` is visible to nRF Connect once the probe is away from the base. The base advertises `DMT01-BLE-LoRa-Mode` (or `DMT01-BLE-Mode`) on new firmware.

**Is there an iOS app?** None is documented. DeviceTool, EspBleOTA and SUOTA are described as Android-only.

**Does the probe work in a sous-vide bath?** The probe is IP67 and the food range starts at −30 °C, so yes within the stated range; the manual makes no sous-vide-specific claim.

**What happens if the network drops mid-service?** With `07 01` the base stores NON-ACK records and replays them on FPort 3 at 10 s intervals after the network returns. Without it those samples are lost.

**How do I know the firmware on a unit I just bought?** Scan for its BLE name (old = `DMT01`) or send `26 01` and read FPort 5.

**Can two bases share one probe?** No. The probe pairs with the base it was last connected to; a second base will not receive its data.

**Can one base handle two probes?** No — one probe per base. Several probes need several bases, or broadcast mode with a BH01-LB.

**How far can the probe be from the base?** At least 30 m in open air per §1.3, around 35 m is where the link breaks per §2.5.3. Walls and a metal oven cut that sharply.

**Why does the ambient field read 0–380 °C when the food limit is 110 °C?** Two different sensors on the probe: a food contact sensor and an ambient sensor, the latter with the wider range and the looser ±5 °C accuracy.

**Can I set the alarm for the ambient temperature?** No — §3.2.6 limits alarm mode to the food probe temperature.

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                                                                                                                             | Purpose                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| DMT01 wiki article (all sections) | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/)                                                                                                         | The primary source for every figure in this guide                   |
| Specification and features (§1.3) | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#13--specification](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#13--specification)                                                                     | Probe and charger datasheet values                                  |
| Payload formats (§2.3)            | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#23-lorawan-payload](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#23-lorawan-payload)                                                                   | FPort 6, 5 and 2 layouts                                            |
| Datalog and FPort 3 (§2.6)        | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#26-datalog-feature](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#26-datalog-feature)                                                                   | NON-ACK storage, time sync, polling                                 |
| BH01-LB capture (§2.5)            | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#25-use-the-bh01-lb-to-capture-the-bluetooth-payload](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#25-use-the-bh01-lb-to-capture-the-bluetooth-payload) | Broadcast-mode integration                                          |
| Downlink command set (§3.2)       | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#32-downlink-commands-set](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#32-downlink-commands-set)                                                       | TDC, status, flash clear, confirmed, time sync, alarm, multi-sample |
| Firmware update (§4)              | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#4-firmware-update](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#4-firmware-update)                                                                     | LoRa OTA and BLE OTA pointers                                       |
| FAQs (§5)                         | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#5-faq](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/dmt01/#5-faq)                                                                                             | Probe firmware issue, mode switching, 0 °C readings                 |
| Dragino general LoRaWAN commands  | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/)                                                                                                                                                     | The shared DLWS-005 command set referenced in §3.1                  |
| Dragino LoRaWAN FAQ               | [https://wiki.dragino.com/docs/LoRaWAN-FAQs/](https://wiki.dragino.com/docs/LoRaWAN-FAQs/)                                                                                                                                                                                       | Platform-level questions that apply to the DMT01                    |
| Dragino LoRaWAN troubleshooting   | [https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/](https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/)                                                                                                                                                             | Join and range issues                                               |
| BH01-LB/LS documentation          | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/)                                                                                                                       | The hub that reads the probe in broadcast mode                      |

### References and validation

* **Byte order of the Bluetooth advertisement.** §2.4.1 lists the fields as DevMode, MAC, ProbeBat, BoxBat, food, ambient — but the packet it decodes (`01C12309250F1AD100CD006446`) places both temperatures before both battery bytes. Decode from the example: `D100` = 20.9 °C, `CD00` = 20.5 °C, `64` = 100 %, `46` = 70 %.
* **Negative-temperature arithmetic.** The §2.3.3 walkthrough prints `−125/10 = −12.5 °C` for `7D 80`; the masked word is 0x007D = 125 only after swapping, and the same slip appears for `BD 80` (−189). The formula `-(v & 0x7FFF)/10` is right.
* **Datalog walkthrough arithmetic.** §2.6.5 reads `DF00` as 25.3 °C; 0x00DF = 223 → 22.3 °C. The first pair (`E000` → 22.4 °C) is correct.
* **`0x28` is documented two ways** — a day count in §3.2.5 (default 10, `01` = daily) and an enable switch in §2.6.4 (`28 01` / `28 00`). Treat it as a day count. **`0x07`** is likewise "Confirmed Mode" in §3.2.4 and "enable non-ACK sending" in §2.6.2: one command, one mechanism.
* **TDC versus multi-sampling.** §2.3.3 says the uplink interval is sampling interval × sample count; §3.2.1 calls `0x01` the transmit interval (TDC). The manual does not say which dominates; §2.3.3 matches the observed 60 s default.
* **§2.6 text still says "LC01"** in two paragraphs where it means the DMT01 — copy-paste from another product's page.
* **§1.3 leaves operating temperature blank**, and no IP rating is published for the charging base. Every IP67 claim on a reseller page traces to the probe.
* **The packing list omits the cable**: §1.10 says only the supplied white USB cable should be used, §7 does not itemise it.
* **The FPort 2 layout table is truncated** — its header ends "Ambient temperature1 … Ambient temperature10" with no "Food temperature2"; the pair structure is confirmed by the payload sizes in the §2.6.5 walkthrough.
* **§2.5.3 quotes a different BLE range from §1.3** (about 35 m versus "≥ 30 m in an open environment") — both open-air figures.
* **Price coverage.** The 18 December 2026 Dragino retailer workbook has one DMT01 row (row 102, IoT-Shop, `DG-DMT01`, €89.13 incl. VAT, SKU derived from the URL). No Antratek or EXP-Tech listing, no probe-only row, no cable row, no BH01-LB row.
* **Validation scope.** No hardware was tested for this article; all figures trace to the Dragino wiki page as read on 26 December 2026.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino BH01-LB/LS BLE to LoRaWAN hub](dragino-bh01-ble-to-lorawan.md) · [Dragino LHT65N temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [Dragino PB05-L push button](dragino-pb05-l-push-button.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
