---
description: >-
  Dragino POM01-L power outage monitoring sensor guide: 85–305 VAC supply,
  optocoupler AC detection, 17 V outage and 190/205 V low-voltage thresholds,
  FPort 2 flags, DS18B20 temperature word, FPort 5 st
keywords:
  - Dragino POM01-L
  - POM01-L power outage sensor
  - POM01-L LoRaWAN FPort 2
  - POM01-L power_outage flag
  - POM01-L low_voltage threshold
  - POM01-L 17V threshold
  - POM01-L FPort 5 status
  - POM01-L FPort 3 datalog
  - POM01-L DS18B20
  - POM01-L downlink 0x31
  - POM01-L AT+TDC
  - POM01-L backup battery
  - POM01-L decoder
  - POM01-L troubleshooting
  - Dragino AC power loss monitor
---

# Dragino POM01-L Power Outage Sensor: LoRaWAN Payload, Thresholds, Datalog and AT Commands

{% hint style="info" %}
**A mains-powered LoRaWAN sensor that reports whether AC mains is present, dipping or out.** The POM01-L is LoRaWAN 1.0.3 Class A, runs from **85–305 VAC** with an internal 1000 mAh Li-ion backup cell, and uses optocoupler-isolated AC detection. **FPort 2** carries the battery voltage, an external DS18B20 temperature word and two flags: `power_outage` (below 17 V) and `low_voltage` (below 190 V, clearing above 205 V). Status is on **FPort 5** and the datalog on **FPort 3**; every flag change also triggers an immediate uplink.
{% endhint %}

### What Dragino POM01-L LoRaWAN power outage monitoring sensor is — and what it is not

The Dragino POM01-L is a **LoRaWAN 1.0.3 Class A AC power-outage and low-voltage monitor**. It is wired to a mains feed of 85–305 VAC and uses an optocoupler-isolated detector to decide whether that feed is present, so the low-voltage side stays isolated from the AC conductors. When the monitored voltage falls below 17 V it sets `power_outage`; when it falls below 190 V and rises again above 205 V it tracks a separate `low_voltage` state. Every edge in either flag produces an immediate uplink in addition to the periodic report.

**What it measures and what it infers.** The POM01-L does not digitise a voltage. It reports two threshold states plus the word from an external DS18B20 temperature probe. There is no RMS voltage reading, no current and no energy accumulation in the payload: a “low voltage” flag means the feed crossed the window documented in §2.3.2 and §2.6, not that a specific voltage was sampled. Where a measured voltage or current is required, a different Dragino product is the right choice.

**Backup and datalog.** The unit is powered from the AC line and automatically switches to an internal **1000 mAh Li-ion** cell when the line fails. That is what allows an outage to be reported at all: with no mains the node is running from the backup, and the outage flag is the reason it is transmitting. Data logging stores each sample when the network does not acknowledge it and resends the stored records after acknowledgement resumes (§2.5.1).

**What is and is not in the box.** §8 lists the POM01-L LoRaWAN Power Outage Monitoring Sensor only, and the dimension and weight fields are printed blank. §1.8 shows how to wire a DS18B20 to the board, but the probe is not itemised in the packing list; order it separately if ambient temperature is needed. §4 and §6.1 refer to a solar panel, wording inherited from another battery product — see the conflicts list.

### Variant, probe and order-code matrix

The POM01-L is one hardware family with a regional band suffix. There is no probe variant, no current-clamp variant and no external-antenna model listed.

| Item                      | Order code                 | What it is                                                                                | Notes for ordering                                                                   |
| ------------------------- | -------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| POM01-L                   | `POM01-L-XX`               | LoRaWAN power-outage monitoring sensor, 85–305 VAC input, internal 1000 mAh Li-ion backup | `XX` = AS923, AU915, EU433, EU868, KR920, US915, IN865 or CN470                      |
| DS18B20 temperature probe | not listed as an accessory | External 1-Wire temperature sensor on the board input                                     | §1.8 gives the wiring; §8 does not itemise it, so order separately                   |
| Solar panel               | not in §1.2 or §8          | Mentioned only in §4 and §6.1                                                             | The feature list and packing list do not include one; treat the wording as inherited |

§7 lists eight bands and §2.7 states that each band uses a different firmware image, so changing region means changing firmware, not only a server setting. The FPort 5 band byte recognises more codes than the order list adds — KZ865, RU864, AS923-1/2/3 and MA869 — so read the byte rather than assuming the lowest code in each group.

There is no documented variant with a different threshold set. The 17 V outage threshold and the 190/205 V low-voltage window are fixed by the firmware described in §2.3.2 and §2.6; the adjustable items in §3.3 are the uplink interval, the PA8/PB15 interrupt mode and the datalog commands. If a site needs a different window, confirm with Dragino before the design depends on it.

The DS18B20 is the only external sensor named. §1.7 gives the pin definitions and §1.8 the wiring, and `AT+INTMOD` configures PA8 and PB15 as edge-triggered inputs (mode 1, 2 or 3) or leaves them as plain digital inputs (mode 0). Plan one function per pin: a pin wired to a temperature probe is not also a spare digital input.

### Official specifications

Specifications from §1.2–§1.4, §1.8, §2.1, §2.3 and §2.5. Where the manual omits a value the table says so rather than importing it from another Dragino mains product.

| Parameter                                  | Value                                                                                           | Source       |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------- | ------------ |
| Protocol                                   | LoRaWAN 1.0.3, Class A, OTAA by default                                                         | §1.2, §2.1   |
| Bands                                      | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865                                          | §1.2, §7     |
| Frequency / radio                          | 862–1020 MHz; +22 dBm constant; −137 dBm sensitivity                                            | §1.3         |
| Supply                                     | 85–305 VAC                                                                                      | §1.3         |
| Backup battery                             | 1000 mAh Li-ion; self-discharge <2 %/year at 25 °C; 130 mA continuous; 2 A boost at 4 V for 1 s | §1.3         |
| Current                                    | 50 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                       | §1.3         |
| Operating temperature                      | −40…85 °C                                                                                       | §1.3         |
| AC detection                               | Optocoupler-isolated 220 VAC / 110 VAC sensing                                                  | §1.1         |
| Outage threshold                           | Falls below 17 V sets `power_outage`; rises above 17 V clears it                                | §2.3.2, §2.6 |
| Low-voltage window                         | Falls below 190 V sets `low_voltage`; rises above 205 V clears it                               | §2.3.2       |
| External sensor                            | DS18B20 temperature probe on the board input                                                    | §1.8         |
| Uplink interval                            | 20 min default; `AT+TDC` in milliseconds                                                        | §2.1, §3.3.1 |
| Status model byte                          | `0x4F`                                                                                          | §2.3.1       |
| Datalog                                    | 11 bytes/record on FPort 3; US915 DR0 1, DR1 4, DR2 11, DR3 22 entries                          | §2.5.5       |
| BLE / OTA                                  | Bluetooth v5.1 configuration; wireless OTA firmware update                                      | §1.2         |
| Enclosure IP rating, terminal size, weight | not published on the POM01-L page                                                               | —            |

The 17 V outage threshold is far below any nominal mains voltage, which is the point: it detects that the feed has collapsed rather than that it is nominal. The 190/205 V window is the brown-out detector, with roughly 15 V of hysteresis so that a voltage hovering at the edge of the window does not produce a burst of uplinks. The DS18B20 word is reported whether or not a probe is fitted, so treat the out-of-range value in the manual’s own examples (327.6 °C) as the no-probe signature. The page gives no accuracy figure for the AC detector and no statement of how quickly a flag change is transmitted.

### Specifications the manual does not publish

The POM01-L page leaves several quantities unstated: no AC input current at 230 V, no reporting latency for a flag change, no isolation-voltage or surge rating for the optocoupler path, no terminal pitch or torque, no enclosure IP rating and no weight or dimensions (§8 prints the units with no numbers). There is no statement of how the 17 V outage comparator is filtered — waveform peak, average or zero-crossing — and no mains-frequency range. §1.3 gives a 50 µA sleep current at 3.3 V but the backup cell is a 3.0–4.8 V Li-ion, and the manual does not explain the rail conversion between them. The service life and replacement procedure for the backup cell are delegated to a separate battery note rather than published on the page. §2.2 still carries a “To be updated” placeholder where the gateway setup would be, and the worked datalog output prints `ds_temp=327.6`, which is outside the DS18B20 range and should not be read as a specification. Confirm any of these with Dragino before a design depends on them.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook has **no POM01-L row** in any of the three seller columns. Prices are snapshots and VAT treatment differs; confirm the part number and band with the seller.

| Item    | IoT-Shop (EUR incl. VAT) | Antratek (EUR) | EXP-Tech (EUR excl. VAT) |
| ------- | ------------------------ | -------------- | ------------------------ |
| POM01-L | —                        | —              | —                        |

The absence of a row is a workbook coverage gap, not evidence that these sellers never stock the product. Because the unit is ordered as `POM01-L-XX`, the band suffix and the matching firmware must be confirmed in writing. Neither the DS18B20 probe nor a spare backup cell appears in the workbook, so both are separate purchases if the application needs them.

### The official illustrations: what each figure shows

![Dragino POM01-L power outage monitoring sensor](https://wiki.dragino.com/assets/images/1772766048592-774-d8625c7e2a49ee2636ec930c723b9431.png)

_The Dragino POM01-L, the mains-powered LoRaWAN power-outage monitor described on this page. Source: Dragino POM01-L §1._

![POM01-L ACT button and LED behaviour](https://wiki.dragino.com/assets/images/1762239814189-590-eb6bfd06cc9cf68a5b725e0d9d6fcfa1.png)

_The ACT button table: 1–3 s sends an uplink and wakes BLE, >3 s activates and joins, and five presses return the unit to deep sleep. Source: Dragino POM01-L §1.5._

![POM01-L pin definitions](https://wiki.dragino.com/assets/images/image-20240926134323-1-3f7aef97d2ab0704188e129f89f31bd8.png)

_Pin definitions for the POM01-L board, including the interrupt-capable PA8 and PB15 lines used by the DS18B20 input. Source: Dragino POM01-L §1.7._

![POM01-L DS18B20 wiring](https://wiki.dragino.com/assets/images/1749779850163-145-0fa299b8d33ff30fedaf7441c2cca19f.jpg)

_Wiring of the external DS18B20 temperature probe to the POM01-L board. Source: Dragino POM01-L §1.8._

![POM01-L mechanical drawing, LB version](https://wiki.dragino.com/assets/images/image-20250409174350-1-e6e56b78bcb05075557071467f960d2e.jpeg)

_Mechanical drawing of the LB-version enclosure for mounting and clearance planning. Source: Dragino POM01-L §1.9.1._

![POM01-L DevEUI sticker](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_Each POM01-L ships with a sticker carrying the default DevEUI and OTAA registration information. Source: Dragino POM01-L §2.2._

![Creating the POM01-L application in TTN](https://wiki.dragino.com/assets/images/1761803950062-840-7db8bbf13a6333bf23e4b0da2d47df52.png)

_Step 1 of the manual’s TTN v3 walk-through: the application screens used for the OTAA example. Source: Dragino POM01-L §2.2._

![Registering the POM01-L end device in TTN](https://wiki.dragino.com/assets/images/1761804253475-480-6c8386af7c0bf0cbeba493f7ddf0a121.png)

_Adding the end device to the application and entering the OTAA keys in the network server. Source: Dragino POM01-L §2.2._

![POM01-L FPort 5 status parsed in TTN v3](https://wiki.dragino.com/assets/images/1761737813715-754-59d1aaa417e0b4f9d1a995580aa0f3b3.png)

_Worked parse of the 8-byte FPort 5 status frame in TTN v3: model 0x4F, firmware, band, sub-band and battery. Source: Dragino POM01-L §2.3.1._

![POM01-L FPort 2 sensor data example](https://wiki.dragino.com/assets/images/1761804332681-521-92466cb656796a55b58dc879a04ecf8f.png)

_The 8-byte FPort 2 frame: battery millivolts, the DS18B20 temperature word and the power\_outage and low\_voltage flags. Source: Dragino POM01-L §2.3.2._

![POM01-L voltage detection work flow](https://wiki.dragino.com/assets/images/1762240891426-223-85f0e2b42248c8a1b2d137315c0da4c0.png)

_The manual’s flow chart of the voltage-detection states that decide when a status-change uplink is sent. Source: Dragino POM01-L §2.6._

![POM01-L voltage detection example, 0 V to 110 V](https://wiki.dragino.com/assets/images/1762240392307-843-924ab55d1452cb50b6da4675fc580cdf.png)

_One of the four state-transition examples: rising from 0 V to 110 V clears power\_outage while low\_voltage stays set. Source: Dragino POM01-L §2.6.1._

### Packing list, AC connection and first power-up

The reviewed §8 packing list contains the **POM01-L LoRaWAN Power Outage Monitoring Sensor**. Package dimensions and weight are printed as blank fields (`cm` and `g`), so no shipping weight is available. The DS18B20 probe, a terminal cover and any mounting hardware are not itemised, and the manual does not describe a separate DC adapter: the AC input is the supply.

**AC connection.** The POM01-L accepts 85–305 VAC on its mains terminals. Have a competent electrician make the connection inside the distribution board, isolate and prove dead first, and keep the low-voltage wiring and antenna clear of the AC conductors. The optocoupler isolates the detection path, but that is functional isolation for measurement, not a licence to work on the board while it is energised. Place the unit where the antenna is not screened by a closed metal enclosure and where a BLE link can reach it during commissioning.

**Probe and first power-up.** If ambient temperature is required, wire the DS18B20 to the pins shown in §1.8 before applying power, observing the pin order in the drawing. After power-up press ACT for more than 3 s to activate and join, or for 1–3 s to send an uplink and wake BLE; five presses return the unit to deep sleep. On activation the green LED blinks five times, the device spends 3 s in OTA mode and then starts joining, and the green LED stays solid for 5 s after a successful join. Confirm the band in FPort 5 matches the label before leaving site.

**Bench test before installation.** Connect the unit to a variable AC source or a switched socket, join it and verify both edges. Dropping the supply below 17 V should set `power_outage` and produce an uplink; a voltage between 17 V and 190 V should set `low_voltage` alone; restoring above 205 V should clear both. Record the raw FPort 2 hex for each state and keep it with the asset record.

### LoRaWAN payloads: FPort 2, 3 and 5

The POM01-L has three uplink ports: **FPort 2** for the live 8-byte reading, **FPort 5** for device status and **FPort 3** for each 11-byte datalog record. None of them contains a voltage, a current or a float. The payload reports two state flags, the battery voltage and a temperature word.

### FPort 5 — device status (8 bytes, after join and on request)

| Bytes | 1            | 2                | 1              | 1        | 2            |
| ----- | ------------ | ---------------- | -------------- | -------- | ------------ |
| Field | Sensor model | Firmware version | Frequency band | Sub-band | Battery (mV) |

The model byte is `0x4F` and firmware `0x0100` means v1.0.0. Band codes are `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920 and `0x0E` MA869. Sub-band is `0x00–0x08` on AU915/US915, `0x0B–0x0C` on CN470 and `0x00` elsewhere. The last word is big-endian millivolts: `0x0CF0` = 3312 mV, `0x0B49` = 2889 mV. Request it with downlink `26 01`.

### FPort 2 — sensor data (8 bytes, every 20 min and on every flag change)

| Bytes | 2            | 2                           | 1             | 1            |
| ----- | ------------ | --------------------------- | ------------- | ------------ |
| Field | Battery (mV) | temp\_DS18B20 (÷10, signed) | power\_outage | low\_voltage |

Battery is millivolts: `0x0D44` = 3396 mV. The temperature word is a signed 16-bit value in tenths of a degree. For `0x0105` the top bit is zero, so the value is 261/10 = **26.1 °C**; for `0xFF3F` the top bit is set, so the value is (65343 − 65536)/10 = **−19.3 °C**. A raw `0x0CCC` would decode to 327.6 °C, which is outside the DS18B20 range and is what the manual’s own example prints when no probe is answering. Treat it as a fault, not a temperature.

`power_outage` is `0x01` when the monitored voltage is below 17 V and `0x00` above it. `low_voltage` is `0x01` below 190 V and `0x00` above 205 V, with the previous state held in between. Two sentences in §2.3.2 describe the same flags as “below 180 volts”; the 190/205 V pair is the switching window, and §2.6.1’s four examples show the transitions.

### FPort 3 — datalog record (11 bytes per entry)

| Bytes | 2            | 2             | 1             | 1            | 1            | 4              |
| ----- | ------------ | ------------- | ------------- | ------------ | ------------ | -------------- |
| Field | Battery (mV) | temp\_DS18B20 | power\_outage | low\_voltage | status flags | Unix timestamp |

The first four fields repeat FPort 2 in the same order; the extra byte is the status byte, `0x40` in the manual’s example. Its bits are: bit 7 no-ACK, bit 6 poll-message flag, bit 5 sync-time OK, bit 4 Unix-time request, bits 3–0 extension `0b1001`. §2.5.5 describes that byte in a separate table and does not count it in the “retrieval data payload” table, yet the entry is 11 bytes — count it explicitly.

Worked decode from §2.5.5: `0D 44 0C CC 01 01 40 69 04 03 2D` gives battery 3396 mV, temperature word `0x0CCC` (327.6 °C, i.e. no valid probe), `power_outage` 1, `low_voltage` 1, flags `0x40` (a poll reply), and Unix time `0x6904032D` = 1761870637 s = 2025-10-31 00:30:00. Entries are packed by data rate: on US915, DR0 carries 1 entry, DR1 4 entries (44 bytes), DR2 11 entries and DR3 22 entries. An empty window returns **11 bytes of zero**. Poll with `31` + 4-byte start + 4-byte end + 1-byte interval (5–255 s), for example `31 69040308 69040524 05` for 00:30:00–00:39:00 at 5 s.

### Configuration: AT commands, downlinks and thresholds

Configuration uses AT commands over BLE (the manual’s recommended method), AT commands over UART, or LoRaWAN downlinks; §3.1 lists all three. There is no DIP switch and no field-adjustable threshold on the POM01-L.

| Function               | AT command          | Downlink       | Notes                                                                                     |
| ---------------------- | ------------------- | -------------- | ----------------------------------------------------------------------------------------- |
| Uplink interval        | `AT+TDC=60000`      | `01` + 3 bytes | Default 20 min; `0100003C` = 60 s, `0100001E` = 30 s                                      |
| Device status          | —                   | `26 01`        | Returns the FPort 5 frame                                                                 |
| Interrupt mode         | `AT+INTMOD=1,1`     | `06` + 2 bytes | 0 off/digital input, 1 both edges, 2 falling, 3 rising; `060303` = rising on PA8 and PB15 |
| Print a datalog page   | `AT+PDTA=1,1`       | none           | Pages 1–416                                                                               |
| Print the last entries | `AT+PLDTA=10`       | none           | Last N records                                                                            |
| Clear flash            | `AT+CLRDTA`         | `A3 01`        | `0xA3` alone clears as well                                                               |
| General settings       | shared DLWS-005 set | shared         | `AT+CFG`, `ATZ`, `AT+FDR`, ADR/DR/TXP, `AT+SYNCMOD`, `AT+PNACKMD`, `AT+SYNCTDC`           |

**Datalog.** §2.5.2 requires `SYNCMOD=1` (the default) and `PNACKMD=1`. After joining, the node sends `DeviceTimeReq` and the server answers `DeviceTimeAns`; if no time arrives the node keeps its own clock and retries on the `AT+SYNCTDC` period (default 10 days). The server must support LoRaWAN 1.0.3 MAC or later — ChirpStack, TTN v3 and LORIOT do, while the older TTN v3 stack does not, and §2.5.2 warns that a server which discards the time request also loses that uplink. Every uplink is confirmed, but an unacknowledged record is marked NONE-ACK rather than retransmitted at once; after a later ACK the stored records are resent at 10-second intervals. Poll windows are in Unix seconds: `31 69040308 69040524 05`.

**Interrupts and thresholds.** `AT+INTMOD` sets the mode of PA8 and PB15: 0 disables the interrupt and leaves the pin a plain digital input, 1 triggers on both edges, 2 on the falling edge and 3 on the rising edge. The downlink carries two bytes, one per pin, so `060303` selects rising-edge triggering on both. In contrast, `power_outage` at 17 V and `low_voltage` at 190/205 V are not configurable by any command shown in §3.3 — do not plan on re-scaling them.

**Firmware and band.** §2.7 and §5 state that each band uses its own firmware image; OTA is the recommended update route and UART TTL the alternative. Read back the configuration after changes and confirm the band, firmware and model bytes in FPort 5 against the label on the unit.

### Downloads and technical documents

| Resource                                  | Link                                                                                     |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| POM01-L documentation                     | https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/pom01-l/ |
| POM01-L decoder (repository root)         | https://github.com/dragino/dragino-end-node-decoder/tree/main/                           |
| Dragino firmware and downloads            | https://www.dragino.com/downloads/                                                       |
| LoRaWAN OTA firmware update guide         | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/          |
| Battery and power-consumption analysis    | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                             |
| LoRaWAN AT command and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/        |

§2.4 links the decoder as `dragino-end-node-decoder/tree/main/POM01-L`; that sub-folder returned a 404 when this page was written, so the repository root is linked above and the decoder should be taken from the branch that matches the installed firmware. §2.8 and §5 point to a Dropbox folder for firmware; the stable landing page is the Dragino downloads portal. §2.5.1’s battery-and-power note is the reference for the 1000 mAh backup cell.

### Frequently asked questions

**What exactly does the POM01-L report?** Two state flags, a battery voltage and an external DS18B20 temperature word. There is no voltage, current or power reading in the payload: `power_outage` means the monitored AC is below 17 V and `low_voltage` means the feed is inside the 190–205 V window.

**How do the 180 V, 190 V and 205 V numbers fit together?** §2.3.2 defines low voltage as falling below 190 V and clearing above 205 V. The feature list and two sentences of §2.3.2 say “<180 V”; treat 190/205 V as the implemented window and 180 V as a description.

**What triggers an uplink besides the interval?** Any change of `power_outage` or `low_voltage`: a packet is sent when the voltage drops below or rises above 17 V, and when it crosses 190 V downward or 205 V upward. §2.6.1 illustrates the four transitions.

**What is the default interval?** 20 minutes. Change it with `AT+TDC=<ms>` or with downlink `01` plus three seconds, for example `0100003C` for 60 s.

**How do I read the temperature?** Signed 16-bit, tenths of a degree: `0105` → 26.1 °C, `FF3F` → −19.3 °C. A word decoding to 327.6 °C (`0CCC`), as printed in the manual’s own examples, means no probe is answering.

**How do I get the status frame?** Send downlink `26 01`. The reply is FPort 5: model `0x4F`, firmware, band, sub-band and battery in millivolts.

**How do I collect the datalog?** Enable `SYNCMOD=1` and `PNACKMD=1`, then poll with `31` + start + end + interval. Decode FPort 3 at 11 bytes per entry; eleven zero bytes mean no record in that window.

**Does it keep reporting during a power cut?** Yes, for as long as the 1000 mAh backup cell lasts: §1.1 says the unit switches to the internal Li-ion automatically. The page publishes no autonomy figure, so measure it by pulling the AC feed on a charged unit and counting the uplinks.

**Can I power it from 12 V or a battery?** The supply specification is 85–305 VAC. The manual describes no DC adapter or DC input, and a low-voltage DC feed would not exercise the AC detector that produces the flags.

**Why is there no LED response?** The unit is in deep sleep after five ACT presses, or it has no supply. Press ACT for more than 3 s to activate and watch for five green blinks, 3 s of OTA mode and a solid green for 5 s after join. §6.1’s solar-panel answer is inherited wording.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino POM01-L LoRaWAN power outage monitoring sensor is a LoRaWAN 1.0.3 **Class A** mains-power-monitoring sensor. It uplinks on its configured interval and on every threshold change, and opens receive windows only after a transmission, so a downlink waits for the next uplink or the next flag edge.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino POM01-L LoRaWAN power outage monitoring sensor the receiver sensitivity is quoted down to 137 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `pom01-l-power`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The POM01-L is line-powered: connect 85–305 VAC to the AC terminals before expecting any LED or radio response. The internal 1000 mAh Li-ion cell is a backup that carries the node through an outage, not the primary supply, and the manual publishes no field-replaceable cell part number.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

POM01-L uses FPort 5 for device status, FPort 2 for the 8-byte live frame and FPort 3 for each 11-byte datalog record. Branch on FPort: FPort 2 ends with two flag bytes, while FPort 3 inserts a status byte before the 4-byte Unix timestamp. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default period for each uplink is 20 minutes (`AT+TDC=1200000` ms); the manual’s worked examples set `AT+TDC=60000` for a 60-second bench test, and any change of either flag adds an immediate uplink between periodic reports. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The POM01-L has two budgets because it runs from the AC line and carries a **1000 mAh Li-ion** cell as backup. On mains, the published consumption is 50 µA in sleep at 3.3 V and 125 mA at +20 dBm (82 mA at +14 dBm) while transmitting. At the default 20-minute interval that is 72 transmissions a day; at one second each and 125 mA the radio draws `72 × 1 × 125 / 3600 = 2.5 mAh/day`, trivial against the AC supply. On backup the same arithmetic applies from the cell: 72 short transmissions cost about 2.5 mAh/day plus sleep, so an ideal 1000 mAh cell would exceed a year of ordinary reporting if the node were battery-powered continuously. The outage question is different: §1.3 quotes 130 mA maximum continuous current and a 2 A boost for 1 s at 4 V, so the cell can carry a transmission burst, but no autonomy figure is published. Measure it by removing the AC feed from a charged unit and counting the uplinks.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `137 dBm`. The arithmetic link budget is therefore:

`22 dBm − (137 dBm) = 159 dB` where the sensitivity figure is treated as a negative number.

The +22 dBm and −137 dBm figures are Dragino’s published radio specifications for the POM01-L. The node runs from the AC mains, so the 50 µA sleep current governs standby when the line is absent and the Li-ion backup is carrying the node, while the 125 mA at +20 dBm and 82 mA at +14 dBm figures apply when the radio transmits. Antenna placement inside a metal distribution cabinet matters more than battery arithmetic: plan for a plastic window or an external antenna where the board is screened. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `159 − 105.2 = 53.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

A POM01-L is normally installed inside a distribution board next to contactors, which is an electrically noisy and often shielded location. Keep the antenna outside a closed metal enclosure, separate the antenna and low-voltage wiring from the AC sensing conductors, and confirm the regional band reported in FPort 5 before blaming the network server for a poor join.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

Nothing in §3 lets the user change the outage threshold, so treat 17 V and the 190/205 V window as fixed. Fit the unit on the same feed you want to monitor: a detector on a contactor coil sees the coil, not the primary. Provide a labelled isolator, correct overcurrent protection and a neutral where the board wiring requires one, and keep the antenna and low-voltage wiring away from the AC conductors. A mains outage also removes any local router or gateway, so if outage events are the thing being recorded put the gateway on a UPS; otherwise the flag change is stored and only reported when the network returns. Record the FPort 5 battery word at commissioning so a later low reading can be attributed to an outage rather than a faulty cell.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                                                |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                                                  |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 (power-outage and low-voltage flags), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                                                  |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                                       |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                                                  |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                                       |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                                                   |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                                              |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                                                     |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                                                 |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino POM01-L LoRaWAN power outage monitoring sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The POM01-L contains a **1000 mAh Li-ion rechargeable backup cell** that the manual does not describe as user-replaceable; battery service is delegated to a separate battery note. Do not open the enclosure to swap the cell unless Dragino confirms the procedure, do not fit a different chemistry or a higher-voltage pack, and do not short the cell or its connector. The boost limit of 2 A for one second is a cell rating, not an invitation to power other loads. Isolate the AC supply before removing any cover, and dispose of a spent pack at a battery-recycling point. After long storage, run the unit on AC and confirm the battery word in FPort 5 reads a sensible millivolt value before relying on it for outage reporting.

### Deployment scenarios

#### Distribution-board outage logging for a retail cabinet

Wire the POM01-L across the incoming feed of the cabinet, join it to the network server, and leave the 20-minute interval as the heartbeat. Route `power_outage` to an outage event and `low_voltage` to a brown-out event so the two are counted separately. **Verify:** switching the isolator off produces a `power_outage` uplink within the expected reporting time, switching back on clears it, and the FPort 5 battery word shows the backup cell was charged before the test.

#### Cold-store or pump-station outage duration report

Use the datalog to reconstruct an outage that happened while the gateway was also down. Enable `SYNCMOD=1` and `PNACKMD=1`, and poll the window after the network returns. **Verify:** the FPort 3 entries show the flag edges at the times the site log records, the poll returns 11 bytes per entry, and an empty window is rejected as all zeros rather than plotted as a voltage.

#### Brown-out survey before adding a UPS

Log `low_voltage` over a week to find whether the site’s dips are frequent or rare. Keep the interval at 20 minutes and remember that the node also uplinks on every edge, so the event count is not the sample count. **Verify:** the number of edge-driven uplinks matches the number of `low_voltage` transitions in the datalog, and the site’s power-quality recorder agrees on the times.

#### Temperature-assisted fault triage

Fit a DS18B20 inside the cabinet and read the temperature word alongside the flags. A board that is hot when the supply fails points at a thermal cause rather than a distribution fault. **Verify:** the temperature word reads a plausible value (not 327.6 °C), the probe is on the same supply as the node, and the reading is compared with a handheld thermometer.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino POM01-L LoRaWAN power outage monitoring sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                          | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                       |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No LED or uplink after wiring                    | No AC supply, terminals not seated, or unit still in deep sleep                          | Check 85–305 VAC at the terminals; press ACT >3 s to activate; confirm the band firmware                                                                                                                                                                  |
| Join requests but no Join Accept                 | Wrong band suffix or keys; gateway on another frequency plan                             | Read the label and the FPort 5 band byte; re-enter DevEUI/AppEUI/AppKey; confirm the gateway region                                                                                                                                                       |
| `power_outage` never asserts                     | Unit wired to a control feed that stays up, or thresholds misread                        | Confirm the detector is on the feed you intend to monitor; expect below 17 V only on a real collapse                                                                                                                                                      |
| `low_voltage` toggles rapidly                    | Feed hovering at the edge of the 190/205 V window                                        | Check the AC supply quality; remember the 15 V hysteresis; log the edges before adding a UPS                                                                                                                                                              |
| Temperature reads 327.6 °C                       | No DS18B20 connected or the probe wiring is open                                         | Check §1.8 wiring and the pin order; a valid reading is inside −55…125 °C                                                                                                                                                                                 |
| FPort 5 battery field low                        | Backup cell discharged after a long outage or storage                                    | Run on AC and re-read FPort 5; the cell is not described as field-replaceable                                                                                                                                                                             |
| Datalog poll returns 11 zero bytes               | Empty window or timestamps not in Unix seconds                                           | Widen the window; confirm the start/end encoding; treat all-zero as no record                                                                                                                                                                             |
| Datalog count empty                              | `SYNCMOD` or `PNACKMD` off, or no confirmed uplink yet                                   | Set `SYNCMOD=1`, `PNACKMD=1`, join and complete a confirmed exchange                                                                                                                                                                                      |
| Server rejects the uplink carrying DeviceTimeReq | Network server without LoRaWAN 1.0.3 MAC support                                         | Use a server that supports the MAC command, or set `SYNCMOD=0` as §2.5.2 warns                                                                                                                                                                            |
| Cannot change the thresholds                     | Only TDC, INTMOD and datalog are configurable                                            | Treat 17 V and 190/205 V as fixed; confirm any other requirement with Dragino                                                                                                                                                                             |
| No uplink and no gateway traffic                 | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                       |
| Join Requests visible but no Join Accept         | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                      |
| Joined, but no sensor payload                    | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2 (power-outage and low-voltage flags), with status on 5; attach the product decoder; request status with downlink `26 01`, which returns the 8-byte FPort 5 frame; the POM01-L sensor model byte is `0x4F` |
| Payload decodes to zero or impossible values     | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                     |
| Battery reading falls quickly                    | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                        |
| Downlink never arrives                           | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                           |
| Reading is plausible but drifts                  | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                  |
| Configuration lost after reboot                  | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                         |
| Water ingress or condensation                    | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                             |
| Device will not respond to ACT                   | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                        |

### References and validation

This page was written from the Dragino Documentation Center article **POM01-L** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/current-tilting-power-monitoring/pom01-l/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino POM01-L LoRaWAN power outage monitoring sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the POM01-L manual.** These are reproduced inconsistencies; where a setting is affected, the safer reading is given.

* **Low-voltage threshold stated three ways.** §1.2’s feature list says “< 180v”, §1.1 says “low-voltage triggering (180v)”, while §2.3.2 defines the state as falling below 190 V and clearing above 205 V, and its example notes still say “greater than 180 volts”. Use 190/205 V for the switching window.
* **Outage example uses a fourth number.** §2.6.1’s last example says the voltage “drops from above 17V to below 15V”, while §2.3.2 defines the threshold at 17 V. Treat 15 V as illustrative.
* **Backup cell described two ways.** §1.2 calls the 1000 mAh Li-ion a “back up rechargeable” battery and §1.3 gives a 50 µA sleep current at 3.3 V, but §4 calls it a “1000mAh Recharable Battery with Solar Panel” and §6.1 asks about a “solar panel model”. No panel is in the feature or packing list.
* **Temperature outside the sensor range.** §2.5.5’s worked entry decodes `0x0CCC` as 327.6 °C and §3.3.5 prints `ds_temp=327.6` in the live log. A DS18B20 cannot report that; read it as the no-probe signature.
* **Datalog hex typo.** §2.5.5’s sample string drops the leading zero from the sixth entry (`D440CCC…`). Decode by fixed 11-byte offsets, not by splitting the printed string.
* **Status byte missing from the table.** §2.5.5’s “retrieval data payload” table totals 10 bytes but the text says each entry is 11 bytes; the status byte is described in a separate table. Count 11.
* **Timestamp differs from the stored record.** §2.5.5’s flash listing shows the first entry at 00:30:37 while the decoded Unix time is 00:30:00. Treat the timestamp field as authoritative.
* **Decoder link 404.** §2.4 links `dragino-end-node-decoder/tree/main/POM01-L`, which did not resolve when this page was reviewed; use the repository root and match the firmware branch.
* **Inherited product name.** The page is filed under “Current Tilting & Power Monitoring”, and the title calls it a Power Outage Monitoring Sensor, but §1.1 also mentions optocoupler detection of “220 VAC / 110VAC” while the supply range is 85–305 VAC. Design to the range, not the examples.
* **Placeholder in the joining guide.** §2.2 contains “To be updated” where the gateway setup would be, so follow the generic Dragino TTN v3 procedure instead.

The page also omits IP rating, terminal data, reporting latency, isolation rating and an autonomy figure for the backup cell; these are procurement questions, not contradictions.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
