---
description: >-
  Dragino SN50v3-LB/LS LoRaWAN sensor node guide: all 12 working modes, FPort 2
  payload decoding, FPort 5 status, DS18B20, ADC, I2C, interrupt, counting,
  HX711 and PWM wiring, AT commands, downlinks, OT
keywords:
  - Dragino SN50v3
  - SN50v3-LB
  - SN50v3-LS
  - SN50v3 working modes
  - SN50v3 payload decoder
  - LoRaWAN sensor node
  - generic LoRaWAN node
  - SN50v3 AT commands
  - SN50v3 MOD=2 distance
  - SN50v3 interrupt mode
  - SN50v3 pin definitions
  - SN50v3 downlink
  - Dragino SN50v3 datasheet
  - SN50v3 troubleshooting
  - LoRaWAN I/O controller
---

# Dragino SN50v3-LB/LS LoRaWAN Sensor Node: 12 Working Modes, Payload Decoding and AT Commands

{% hint style="info" %}
**Exact model naming.** This page covers the **Dragino SN50v3-LB/LS LoRaWAN Sensor Node**, an open-source generic I/O node: a LoRaWAN 1.0.3 Class A radio with a terminal block, twelve firmware working modes (`AT+MOD=1…12`) and no sensor inside the box. Order codes are **SN50v3-LB-XX-YY** (8500 mAh Li-SOCl₂) and **SN50v3-LS-XX-YY** (solar panel plus 3000 mAh Li-ion), where `XX` is the band (`EU868`, `US915`, `AU915`, `AS923`, `AS923-4`, `KR920`, `IN865`, `CN470`, `EU433`) and `YY` is the cable-gland hole option (`12` = M12, `16` = M16, `20` = M20, `NH` = no hole). Do not confuse it with the cellular **SN50v3-CB**, **SN50v3-NB**, **SN50v3-NB-1T** and **SN50v3-CS** (NB-IoT/LTE-M radios with their own manuals and no LoRaWAN keys), or with the earlier LSN50/LSN50v2 generations that the same manual still references for AT commands and hardware revisions. Confirm the suffix, band and hole on the order.
{% endhint %}

### What the SN50v3-LB/LS is — and what it is not

The SN50v3-LB/LS is Dragino's third-generation **generic LoRaWAN sensor node** and the successor to the LSN50 series. It is built around a **Semtech SX1262** radio and a 48 MHz ARM microcontroller with 256 KB flash and 64 KB RAM, runs **LoRaWAN 1.0.3 Class A**, advertises +22 dBm output and −139 dBm sensitivity, and is supplied with either an 8500 mAh Li-SOCl₂ pack (LB) or a solar panel with a 3000 mAh Li-ion cell (LS). It is an **open-source hardware and software project**: firmware source, release binaries and hardware design files are on GitHub. Bluetooth 5.1 is included for local configuration and the firmware can be updated over the air.

The important thing to understand before buying is that **the box contains no sensor**. The SN50v3 is a radio, a battery, a terminal block and firmware that knows how to read what you wire to it: a DS18B20 on PC13, PB9 or PB8; analogue voltages on PA4, PA5 and PA8; a digital input on PB15; interrupt or pulse inputs on PA8, PA4 and PB15; I²C for an SHT20/SHT31 or BH1750; a DF-Robot waterproof ultrasonic probe or a LIDAR-Lite V3HP or TF-Mini radar in distance mode; an HX711 load cell; and a PWM input or output. Which set of pins is used, and therefore which bytes appear on the air, is decided by the working mode `AT+MOD=1…12`. Two nodes running the same firmware can therefore send completely different payloads.

It is **not** a temperature-and-humidity logger out of the box (that is the LHT65N or S31), not a soil probe (SE01, SPH01), not a pH or EC sensor, and not a gateway. It has **no datalog** — the manual documents no FPort 3 record store and no timestamped history on this page — no display, no relay and no published IP rating, only an "outdoor use" statement and a waterproof cable gland. The manual says nothing about alarm thresholds.

### Variant, mode and option matrix

| Model / option    | Meaning                                                                   | Notes                                                                           |
| ----------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `SN50v3-LB-XX-YY` | LoRaWAN node, 8500 mAh Li-SOCl₂ (ER26500 + SPC1520 pack)                  | Non-rechargeable; deep sleep 5 µA                                               |
| `SN50v3-LS-XX-YY` | LoRaWAN node, solar panel + 3000 mAh Li-ion                               | Same firmware and payloads; the LS build is a separate compile target (`LB_LS`) |
| `XX` band         | `EU868` `US915` `AU915` `AS923` `AS923-4` `KR920` `IN865` `CN470` `EU433` | Band is set by firmware image; it is not a downlink setting                     |
| `YY` hole         | `12` M12, `16` M16, `20` M20, `NH` no hole                                | Hole matches the cable gland; `NH` leaves no sensor entry                       |

| MOD | Working mode                 | Bytes on FPort 2 | Fields, in order                                                                                                                              |
| --- | ---------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Default: DS18B20 + ADC + I²C | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA4(2), digital in PB15 + interrupt PA8(1), SHT20/SHT31 temperature or BH1750(2), SHT20/SHT31 humidity(2)  |
| 2   | Distance                     | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA4(2), digital in PB15 + PA8(1), distance LIDAR-Lite V3HP or ultrasonic(2), reserved(2)                   |
| 3   | Three ADC + I²C              | 12               | ADC1 on PA4(2), ADC2 on PA5(2), ADC3 on PA8(2), digital interrupt PB15(1), temperature SHT20/SHT31/BH1750(2), humidity SHT20/SHT31(2), BAT(1) |
| 4   | Three DS18B20                | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA4(2), digital in PB15 + PA8(1), DS18B20 on PB9(2), DS18B20 on PB8(2)                                     |
| 5   | HX711 load cell              | 11               | BAT(2), DS18B20(2), ADC on PA4(2), digital in PB15 + interrupt(1), weight in grams(4)                                                         |
| 6   | Counting                     | 11               | BAT(2), DS18B20(2), ADC(2), digital in PB15(1), count on PA8(4)                                                                               |
| 7   | Three interrupt contacts     | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA5(2), INT1 on PA8(1), INT2 on PA4(1), INT3 on PB15(1), reserved(2)                                       |
| 8   | Three ADC + one DS18B20      | 11               | BAT(2), DS18B20(2), ADC1 on PA4(2), digital interrupt PB15(1), ADC2 on PA5(2), ADC3 on PA8(2)                                                 |
| 9   | Three DS18B20 + two counters | 15               | BAT(2), DS18B20 on PC13(2), DS18B20 on PB9(2), digital interrupt PB15(1), DS18B20 on PB8(2), count1 on PA8(4), count2 on PA4(4)               |
| 10  | PWM input capture            | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA4(2), PWM setting + interrupt PA8(1), pulse period(2), high duration(2)                                  |
| 11  | TMP117 (fw V1.3.0+)          | 11               | BAT(2), DS18B20 on PC13(2), ADC on PA4(2), digital in PB15 + PA8(1), TMP117 temperature(2), reserved 0x0000(2)                                |
| 12  | Count + SHT31 (fw V1.3.1+)   | 11               | BAT(2), SHT31 temperature(2), SHT31 humidity(2), digital in PB15(1), count on PA8(4)                                                          |

Modes 3, 9 and 10 break the pattern: MOD=3 puts the battery in **one byte at the end** instead of two at the start, MOD=9 is the only 15-byte frame, and MOD=10 reports a PWM measurement rather than an environmental value. Availability depends on firmware — TMP117 arrived in V1.3.0, Count+SHT31 in V1.3.1 — so read the version from the FPort 5 status reply first.

### Official specifications

| Parameter                 | Official value from the reviewed Dragino manual                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN                   | 1.0.3, Class A, OTAA; default uplink interval 20 minutes                                                               |
| Regional bands            | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (order codes also list AS923-4); separate firmware per band     |
| Radio                     | SX1262; 862–1020 MHz; max +22 dBm constant RF output; RX sensitivity down to −139 dBm                                  |
| Microcontroller           | 48 MHz ARM, 256 KB flash, 64 KB RAM; BLE v5.1 for configuration; OTA firmware update                                   |
| Supply                    | Built-in battery, 2.5–3.6 V; operating temperature −40 to +85 °C                                                       |
| I/O                       | Battery output (2.6–3.6 V), controllable +5 V output, 3 × interrupt or digital IN/OUT, 3 × one-wire, 1 × UART, 1 × I²C |
| Battery (LB)              | 8500 mAh Li-SOCl₂, non-rechargeable; self-discharge <1 %/year at 25 °C; 130 mA continuous, 2 A boost for 1 s           |
| Battery (LS)              | Solar panel + 3000 mAh Li-ion (rechargeable); 3000 mAh per §4                                                          |
| Power consumption         | Sleep 5 µA at 3.3 V; TX 125 mA at +20 dBm, 82 mA at +14 dBm                                                            |
| Enclosure / environmental | "Designed for outdoor use"; no IP rating is printed in the manual                                                      |

### Specifications the manual does not publish

| Item                        | Status in the reviewed Dragino documentation                                                                                                             |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ingress protection rating   | The introduction says "designed for outdoor use" and §7.2 discusses waterproofing the gland, but no IP number is stated anywhere on the page             |
| Stated battery life         | No years or uplink-count claim is printed for either the LB or the LS version; Dragino links a battery-life guide and power-consumption analysis instead |
| Datalog / stored history    | Not documented on this page: there is no FPort 3 record format, no record capacity and no timestamp command                                              |
| ADC scaling and calibration | The ADC range (0.1–1.1 V, ≈0.24 mV resolution) is given but no accuracy figure; external dividers are the user's responsibility                          |
| Ultrasonic accuracy         | "Within 1 centimeter" over 24–600 cm, with no temperature compensation or beam-angle statement                                                           |

### Retailer claims versus the official manual

The 18 December 2026 workbook holds 17 SN50v3 rows for IoT-Shop, Antratek and EXP-Tech. Seven are LoRaWAN SN50v3-LB/LS rows, eight are cellular `CB`/`NB`/`CS` rows and two carry no usable SKU. Antratek publishes prices with and without VAT, EXP-Tech and IoT-Shop publish one price each. No currency conversion is applied.

| Retailer | SKU in the workbook                | Price as collected              | Official reading                     | Assessment                                                                       |
| -------- | ---------------------------------- | ------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------- |
| EXP-Tech | `SN50v3-LB-EU868-M12`              | €39.60 excl. VAT                | SN50v3-LB, EU868, M12 hole           | Lowest LoRaWAN row in the workbook                                               |
| EXP-Tech | `SN50V3-LB-EU868-16`, `-20`, `-NH` | €40.10 excl. VAT each           | SN50v3-LB, M16 / M20 / no hole       | Same node, same price; the hole is the only difference                           |
| Antratek | `SN50v3-LB-EU868-M12`              | €53.49 incl. / €44.95 excl. VAT | SN50v3-LB, EU868, M12                | €5.35 net above EXP-Tech for the identical order code                            |
| EXP-Tech | `SN50v3-LS-EU868-12`, `-16`, `-NH` | €45.40 excl. VAT each           | SN50v3-LS solar, M12 / M16 / no hole | LS costs €5.80 more than LB at EXP-Tech                                          |
| EXP-Tech | `SN50v3-LS-EU868-M20`              | €45.40 excl. VAT                | SN50v3-LS, M20                       | SKU column says `-M20`, the product title says `-20`; `-20` is the manual's form |
| IoT-Shop | "Dragino SN50v3 Sensor Node"       | €71.28                          | No SKU, band, hole or LB/LS          | Highest price in the batch and the least information; ask before ordering        |
| Antratek | `SN50v3-NB-GE-M12`                 | €59.44 incl. / €49.95 excl. VAT | SN50v3-NB, NB-IoT                    | Not a LoRaWAN node                                                               |

Not in the table: Antratek's `SN50v3-LS-EU868-M12` (€59.44 incl. / €49.95 excl. VAT, €4.55 net above EXP-Tech) and the cellular rows — `SN50v3-CB-GE-M12` (Antratek €71.34 / €59.95; EXP-Tech €53.50), `SN50v3-NB-GE-M12` / `-M16` (EXP-Tech €46.80), `SN50v3-NB-1T-M12` with SIM (Antratek €83.24 / €69.95) and the solar `SN50v3-CS` (Antratek €77.29 / €64.95). The cellular four are separate NB-IoT/LTE-M manuals and will not join a LoRaWAN network server. Note also that the workbook carries no SN50v3 row for any band other than EU868, and that no retailer price includes a sensor: the DS18B20, ultrasonic probe, SHT31 board or load cell is bought separately.

### The official illustrations: what each figure shows

![Dragino SN50v3-LB/LS LoRaWAN sensor node with antenna and cable gland](https://wiki.dragino.com/assets/images/image-20240103095714-2-7b91933c8a5f070d150d043b01388b6c.png)

_The SN50v3-LB/LS product image. The enclosure holds the radio, the battery pack and the terminal block; outside there is the antenna connector and the cable gland whose thread size is the `YY` order-code suffix. Source: Dragino Documentation Center, SN50v3-LB/LS §1.1._

![SN50v3-LB/LS ACT button and LED behaviour table](https://wiki.dragino.com/assets/images/image-20250415113729-1-b3c9824e8356512944b9f193085713f1.jpeg)

_The ACT button and LED table from §1.5. The gesture set is shared across the Dragino end-node family: a 1–3 s press uplinks and wakes BLE, a press longer than 3 s activates, and five presses deactivate to deep sleep. Source: Dragino Documentation Center, SN50v3-LB/LS §1.5._

![SN50v3-LB/LS pin definitions](https://wiki.dragino.com/assets/images/image-20230610163213-1-38ebb3d1857aa8fc6072de625cfa4edd.png)

_The pin definitions in §1.7: battery output, switched +5 V output, the three interrupt/digital pins (PA8, PA4, PB15), the one-wire pins (PC13, PB9, PB8), the two ADC pins, UART and I²C. Every wiring figure in the manual refers to these names. Source: Dragino Documentation Center, SN50v3-LB/LS §1.7._

![Mechanical drawing of the SN50v3-LB enclosure](https://wiki.dragino.com/assets/images/image-20240924112806-1-7372ee8e77f02000746d1bf1602d8c5b.png)

_The SN50v3-LB mechanical drawing from §1.8.1. This is the enclosure that holds the ER26500 Li-SOCl₂ pack; §1.8.2 has the larger LS drawing with the solar panel. Source: Dragino Documentation Center, SN50v3-LB/LS §1.8.1._

![TTN v3 payload parse for SN50v3 MOD=1 default mode](https://wiki.dragino.com/assets/images/image-20220627150949-6-243638cc8103e510329d8aa80eb32966.png)

_The TTN v3 parse of a MOD=1 frame, the default 11-byte layout: battery, DS18B20, ADC, digital input and interrupt byte, then the I²C temperature and humidity pair. Source: Dragino Documentation Center, SN50v3-LB/LS §2.3.2.1._

![SN50v3 MOD=2 distance mode with an ultrasonic probe](https://wiki.dragino.com/assets/images/1656324539647-568-ae1a6e7dcad23be31e967d497e259694.png)

_The distance-mode wiring in §2.3.2.2. The ultrasonic probe reports in millimetres in bytes 8–9; the same mode accepts a LIDAR-Lite V3HP or a TF-Mini/TF-Luna radar on a different pin map. Source: Dragino Documentation Center, SN50v3-LB/LS §2.3.2.2._

### Package contents, packing and the ACT button

The packing list is one line: **one SN50v3-LB or SN50v3-LS LoRaWAN Generic Node**. There is no sensor, no probe and no battery in the accessories sense — the LB battery is inside the sealed pack — and the manual prints the carton data: **SN50v3-LB 140 × 80 × 50 mm, 225 g; SN50v3-LS 160 × 105 × 45 mm, 290 g**. Check that the label matches the band and the hole option ordered; an `NH` unit has no gland, so a sensor cable cannot enter the enclosure. §7.2 adds that the gland itself becomes the waterproofing weak point once several sensor cables share one entry, and suggests exchanging it for a multi-cable type.

| ACT action         | What the manual says happens     | What to expect                                                                                                                       |
| ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1–3 s press        | Send an uplink if already joined | Blue LED blinks once; the BLE module becomes active for configuration                                                                |
| Hold more than 3 s | Activate the device              | Green LED fast-blinks five times, the node spends 3 s in OTA mode and then joins; green LED is solid for 5 s after a successful join |
| Five presses       | Deactivate the device            | Red LED solid for 5 s; the node returns to deep sleep                                                                                |

Shipping state is deep sleep, which the manual defines as "sensor doesn't have any LoRaWAN activate". BLE is only offered after a button press, after an activation or at power-on and reset, and it is shut down after 60 seconds without a connection. On the LS model a dead-looking button usually means the Li-ion cell has entered protection: expose the panel to direct sunlight.

### Uplink payload: FPort 2, the twelve working modes and worked decoding

Sensor data arrives on **FPort 2**; the structure depends entirely on the working mode set with `AT+MOD=n` (or the `0x0A` downlink). The manual warns that the mode change only takes effect after `ATZ`, and its own `AT+MOD=4` example answers "OK Attention: Take effect after ATZ". All twelve layouts are listed in the matrix above; the shared field definitions are below.

**MOD=1, the default, 11 bytes on FPort 2:**

| Offset | Length  | Field                             | Decode                                                                                                                                                                                             |
| ------ | ------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1    | 2 bytes | BAT                               | Unsigned 16-bit millivolts; the manual's examples are `0x0B45` = 2885 mV and `0x0B49` = 2889 mV                                                                                                    |
| 2–3    | 2 bytes | DS18B20 on PC13                   | Signed 16-bit, divide by 10; `0x0105` = 26.1 °C, `0xFF3F` = −19.3 °C, `0x0000` = no probe                                                                                                          |
| 4–5    | 2 bytes | ADC on PA4                        | Raw converter value; the range is about 0.1–1.1 V at ≈0.24 mV per step, and the manual prints no scaling formula                                                                                   |
| 6      | 1 byte  | Digital in PB15 and interrupt PA8 | Bit 7 is the door/interrupt status (`(bytes[6] & 0x80) ? "CLOSE" : "OPEN"` in the reference decoder); PB15 is the manual's "bit 1"; bits 2–6 carry the working mode (`byte >> 2 & 0x1f`, 0 = MOD1) |
| 7–8    | 2 bytes | I²C temperature                   | SHT20/SHT31 or BH1750: `0x0116` = 278 → 27.8 °C                                                                                                                                                    |
| 9–10   | 2 bytes | I²C humidity                      | SHT20/SHT31: `0x0248` = 584 → 58.4 %                                                                                                                                                               |

**Worked decode.** Assembling the manual's own examples into one MOD=1 frame gives `0B 45 01 05 01 F4 80 01 16 02 48`. Battery `0x0B45` = 2885 mV → 2.885 V. DS18B20 `0x0105` = 261 → 26.1 °C. ADC `0x01F4` = 500 → a raw count, not a voltage. Byte 6 `0x80`: the door flag is set so the reference decoder prints `CLOSE`, PB15 reads low, and `(0x80 >> 2) & 0x1F` = 0, which confirms MOD=1. Temperature `0x0116` = 278 → 27.8 °C. Humidity `0x0248` = 584 → 58.4 %. Change the mode and the same eleven bytes mean something else — the most common decoding mistake on this node.

**Fields that behave differently by mode.** In **MOD=2** the node measures distance with a LIDAR-Lite V3HP or an ultrasonic probe, in millimetres, in bytes 8–9: `0x0C2D` = 3117 → 311.7 cm, usable from 24 to 600 cm within about 1 cm. The TF-Mini and TF-Luna radar variant uses a different map — BAT, DS18B20, digital in, ADC, distance, signal strength — and the manual warns to **remove R1/R2** (about 240 µA standby) with the LIDAR-Lite and **R3/R4** (about 400 µA) with the TF variant. In **MOD=5** the last four bytes are the calibrated weight in grams; in **MOD=6** and **MOD=12** the last four are an event counter on PA8; in **MOD=9** there are two counters, on PA8 and PA4, and the frame grows to 15 bytes. In **MOD=10** the last two pairs are pulse period and high duration; frequency is `1000000 / period` Hz with `AT+PWMSET=0` (µs) or `1000 / period` Hz with `AT+PWMSET=1` (ms), and duty cycle is high duration ÷ period × 100 %.

**Status (FPort 5).** A downlink of `0x26 01` makes the node answer on **FPort 5** with a seven-byte frame: sensor model **`0x1C`**, a two-byte firmware version (`0x0100` = v1.0.0), a band byte (`0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869), a sub-band byte (0x00–0x08 for US915/AU915, 0x0B–0x0C for CN470, 0x00 everywhere else) and the battery voltage in millivolts (`0x0B45` = 2885 mV). The list includes KZ865, RU864 and MA869, which are absent from the order codes.

**One transmission-size trap.** §2.3.2 states that some modes have a payload longer than 12 bytes and that on **US915, AU915 and AS923 the DR0 maximum is 11 bytes**, so a node transmitting 12 bytes at DR0 leaves the server with a **NULL payload**. MOD=3 (12 bytes) and MOD=9 (15 bytes) are the ones to check, and the server's data-rate limit must be raised or the node's data rate constrained before those modes are used on those bands.

### Configuration: BLE, UART and LoRaWAN downlinks

Dragino lists three configuration paths: **AT commands over Bluetooth** (recommended), **AT commands over the UART TTL interface**, and **LoRaWAN downlinks**. General system commands — uplink interval, region, ADR, join and so on — are shared with every Dragino device running the DLWS-005 LoRaWAN stack and are listed on Dragino's AT-command wiki page. The commands below are specific to the SN50v3.

| Command                    | Function                                                                                                                                      | Downlink format and examples                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `AT+TDC`                   | Uplink interval. `AT+TDC=?` answers 30000 in the manual's example; `AT+TDC=60000` sets 60 s                                                   | `0x01` + 3 bytes: `01 00 00 1E` = 30 s, `01 00 00 3C` = 60 s                                        |
| `AT+MOD`                   | Working mode 1–12; takes effect after `ATZ`                                                                                                   | `0x0A` + 1 byte: `0A01`, `0A04`                                                                     |
| `AT+INTMOD1/2/3`           | Interrupt mode for PA8 / PA4 / PB15: `0` off, `1` rising and falling, `2` falling, `3` rising                                                 | `0x06 00` + pin (`00` PA8, `01` PA4, `02` PB15) + mode: `06 00 00 01`, `06 00 01 02`, `06 00 02 03` |
| `AT+INTMODx=a,b` (V1.3.4+) | Adds mode `4` (rising and falling, only if the level differs from the previous uplink) and a hold time `b` of 0–65535 ms: `AT+INTMOD2=2,1000` | `0x06 00` + pin + mode + 2-byte delay: `06 00 01 02 0B B8` = PA4, falling, 3000 ms                  |
| `AT+5VT`                   | Switched +5 V time before sampling; default 500 ms, `AT+5VT=1000` sets 1 s                                                                    | `0x07` + 2 bytes: `07 00 00`, `07 01 F4` = 500                                                      |
| `AT+WEIGRE`, `AT+WEIGAP`   | MOD=5 only: zero the HX711 and set the weight factor (default 400.0)                                                                          | `0x08`: `08 01` zeroes; `08 02 0F A3` = 400.3, `08 02 0F A0` = 400.0                                |
| `AT+SETCNT`                | Preset counter 1 (PA8, MOD 6/9) or 2 (PA4, MOD 9): `AT+SETCNT=1,100`                                                                          | `0x09` + selector + 4 bytes: `09 01 00 00 00 00`, `09 02 00 00 03 E8` = 1000                        |
| `AT+PWMSET`                | PWM capture unit: `0` µs (20 Hz–100 kHz), `1` ms (5 Hz–250 Hz)                                                                                | `0x0C` + 1 byte: `0C00`, `0C01`                                                                     |
| `AT+PWMOUT=a,b,c`          | PWM output: `a` seconds (0–65535, 65535 = continuous), `b` Hz (5–100000), `c` % (0–100); `AT+PWMOUT=5,1000,50`                                | `0x0B` + 6 bytes: `0B 00 03 E8 32 00 05` = 1000 Hz, 50 %, 5 s                                       |
| `0x26 01`                  | Request the device status frame on FPort 5                                                                                                    | `26 01`                                                                                             |

Wiring details that change the power budget: the **BAT pin is always live**, so only a low-power sensor should use it; the **+5 V output is switched on before sampling** and off afterwards and is the recommended supply for anything hungry; the **SDA pin must not exceed 3.6 V**; and a PWM signal on a pin that cannot hold its idle level adds about **360 µA** of sleep current unless R2 is removed. PWM output is not battery-friendly either: real-time output puts the node in Class C and needs an external supply, as do outputs longer than 30 s. There is **no datalog section** on this page — nothing to poll, no FPort 3.

### Downloads and technical documents

| Document                       | Link                                                                                                                                                                                                                                                         | What it is for                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Official SN50v3-LB/LS article  | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/sn50v3-lbsn50v3-ls/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/sn50v3-lbsn50v3-ls/)                                                             | The source for every table on this page                                               |
| TTN v3 payload decoder         | [https://github.com/dragino/dragino-end-node-decoder/tree/main/SN50\_v3-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/SN50_v3-LB)                                                                                                        | Decoder scripts for the twelve modes and the FPort 5 status frame                     |
| Dragino end-node decoder index | [https://github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                                                                                                                   | Compare with the LHT65N, S31 and SE01 folders before choosing one                     |
| Firmware and changelog         | [https://www.dropbox.com/sh/4rov7bcp6u28exp/AACt-wAySd4si5AXi8DBmvSca?dl=0](https://www.dropbox.com/sh/4rov7bcp6u28exp/AACt-wAySd4si5AXi8DBmvSca?dl=0)                                                                                                       | Dragino's firmware folder for the SN50v3; OTA image and change log                    |
| Firmware source and releases   | [https://github.com/dragino/SN50v3/releases](https://github.com/dragino/SN50v3/releases)                                                                                                                                                                     | Open-source firmware; the LS build needs the `LB_LS` macro                            |
| Hardware design files          | [https://github.com/dragino/Lora/tree/master/LSN50/v3.0](https://github.com/dragino/Lora/tree/master/LSN50/v3.0)                                                                                                                                             | Schematics and board files; the manual's hardware revision notes refer to this design |
| AT command manual (LSN50 PDF)  | [http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/\&file=DRAGINO\_LSN50\_AT\_Commands\_v1.5.1.pdf](http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/\&file=DRAGINO_LSN50_AT_Commands_v1.5.1.pdf)                                       | The AT-command reference the page links for `INTMOD`, `ATZ` and the general commands  |
| PWM output application note    | [https://www.dropbox.com/scl/fi/r3trcet2knujg40w0mgyn/Generate-PWM-Output-on-SN50v3.pdf?rlkey=rxsgmrhhrv62iiiwjq9sv10bn\&dl=0](https://www.dropbox.com/scl/fi/r3trcet2knujg40w0mgyn/Generate-PWM-Output-on-SN50v3.pdf?rlkey=rxsgmrhhrv62iiiwjq9sv10bn\&dl=0) | FAQ 7.1: generating a PWM output on the SN50v3                                        |
| Battery-life guide             | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/Battery_Analyze/DRAGINO_Battery_Life_Guide.pdf)                                   | Dragino's load model for LB and LS nodes                                              |
| Dragino Documentation Center   | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                                                                                       | Product index and the general LoRaWAN configuration pages                             |

### Frequently asked questions

**Can I use the SN50v3 as a temperature logger straight out of the box?** No. It has no sensor inside; you need a DS18B20 on PC13 (or PB9/PB8 in MOD=4, MOD=9), and until one is connected the temperature fields are empty. If the requirement is a finished temperature and humidity logger, the LHT65N or S31 is the right product.

**Which working mode should I start with?** MOD=1 for one DS18B20 plus one analogue channel and an I²C device; MOD=3 or MOD=8 for three analogue channels; MOD=4 or MOD=9 for several DS18B20 probes; MOD=7 for three dry contacts; MOD=6 or MOD=12 for pulse counting. Set it with `AT+MOD=n`, then `ATZ` — the manual is explicit that the change only takes effect after the reset — or send downlink `0A nn`.

**Why does the server show a NULL payload?** Two documented cases: a mode whose payload exceeds the data-rate maximum (US915, AU915 and AS923 allow only 11 bytes at DR0, so the 12-byte MOD=3 or 15-byte MOD=9 frame is lost), or a decoder that expects a different mode's layout. Confirm the mode from the status frame and check the raw frame length before blaming the radio.

**How is the ADC scaled?** The manual gives the input range, about 0.1–1.1 V at roughly 0.24 mV per step, and a diagram for dividing a larger voltage by three with external resistors, but no conversion formula. Take the scale from the decoder you install and treat the channel as an uncalibrated voltage until checked with a meter. After the LSN50 v3.3 hardware change the PA5 reading became one sixth of its former value.

**What is the difference between the interrupt, counting and digital-input modes?** PB15 is a digital input whose state appears in bit 1 of byte 6. PA8, PA4 and PB15 can be edge interrupts, in MOD=1 for one contact, in MOD=7 for three, and PA8 can instead count pulses in MOD=6, MOD=9 and MOD=12. Since firmware V1.3.4 the interrupt modes gained a hold-time parameter and mode 4, which only triggers if the level has changed since the last uplink.

**Do I need to remove resistors for the distance sensors?** Yes, the manual says so: remove R1/R2 with a LIDAR-Lite V3HP or the node draws about 240 µA in standby, and remove R3/R4 for the TF-Mini/TF-Luna layout, where the standby current is about 400 µA. These resistors are also in the path of the sleep budget, so a "flat" LS battery may simply be a mis-wired MOD=2.

**Why is there no LED on my LS unit?** §7.3: the Li-ion cell has entered protection. Expose the solar panel to direct sunlight to reactivate it, then repeat the ACT gesture. On the LB, no LED with a fresh battery points instead to the button gesture or the battery itself.

### Step-by-step: register and commission on a LoRaWAN network server

SN50v3-LB/LS is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a SN50v3-LB/LS the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `sn50v3-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/SN50_v3-LB); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

The manual documents FPort **2** for normal sensor data, FPort **5** for device status, and FPort **3** for datalog records where the model supports datalog. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, device-status and datalog frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes (factory default). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

#### Worked example 1 — a first-order battery-current estimate

Assume an 8500 mAh Li-SOCl₂ pack (the manual describes it in §4 as an ER26500 cell plus SPC1520 battery pack), with the LS version using a solar panel and a 3000 mAh Li-ion cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `9,770 days`, or about `26.8 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states no service-life figure on this page — it links Dragino's battery-life guide and power-consumption analysis instead (§4); treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The SN50v3 is usually mounted on a mast or wall beside the sensor it reads, and the enclosure, the cable runs and the sensor itself all add loss: a metal cabinet, a wet probe pit or a full crop canopy can cost tens of decibels. If the sensor sits inside a metal tank or pipe, the node must be mounted outside it and the sensor cable extended. Measure the received signal at the intended height before the hole is drilled, and remember that the LS panel needs light while the antenna needs line of sight to the gateway — the two requirements do not always point the same way.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                             |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                        |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                          |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode                |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, temperature, humidity/soil/CO₂ and status fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty               |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                          |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored               |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature           |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                      |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry             |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                         |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe installed in soil, food or a duct, record the insertion depth and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the SN50v3-LB/LS; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Ultrasonic tank level with MOD=2

A water or feed tank is the classic SN50v3 job: the ultrasonic probe is fixed to the tank top looking down at the surface and wired for MOD=2, and the distance in millimetres is converted to level by subtracting it from the tank height. Set the full and empty distances in the platform, mount the probe clear of the inlet stream and check the 24–600 cm range against the real tank. The node goes outside the tank. Do not choose an ultrasonic probe for a narrow neck where the beam hits the walls, and remember to remove the resistors the manual names for the probe you fit.

#### Three dry contacts with MOD=7 — pump, door and overflow

MOD=7 turns the SN50v3 into a three-input contact transmitter: PA8, PA4 and PB15 each carry an interrupt flag and a status bit, so a float switch, a door contact and a pump-run contact can all be watched by one node. Configure each pin with `AT+INTMODx` for the trigger edge and, on V1.3.4 and later, a hold time that rejects chatter. Wire the contacts to VDD on one side, keep the cable run short outside the enclosure, and confirm which of the NO or NC contact types you bought before trusting the OPEN/CLOSE label in the decoder.

#### HX711 load cell for a silo, beehive or feed bin

MOD=5 reads a load cell through an HX711 and reports a weight in grams in the last four bytes, alongside the battery, DS18B20 temperature and one ADC channel. Zero the scale with `AT+WEIGRE`, load a known mass, adjust `AT+WEIGAP` from its default of 400.0 until the reading matches, and repeat after changing the platform. Weight drift with temperature is a property of the load cell and its mount, not of the radio: leave a temperature channel connected so the drift can be seen, and check the zero again after the first week outdoors.

#### Pulse counting on a water meter, gas meter or tipping bucket

MOD=6 counts pulses on PA8, MOD=12 adds an SHT31 temperature and humidity pair, and MOD=9 counts on both PA8 and PA4. Preset the running total with `AT+SETCNT`, but note that the count is total events since reset: the platform must subtract consecutive frames to get a rate. Keep the input cable away from the antenna feed, because the manual notes that LoRa transmissions can couple into a PIR or reed input and add spurious counts — a counter that advances by exactly one per uplink is an RF coupling problem, not a meter fault.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for SN50v3-LB/LS. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                          | Likely cause                                                                             | Fix                                                                                                                                    |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Distance reads zero or a constant                | MOD=2 not selected, probe wired to the wrong pins, or the target is outside 24–600 cm    | Confirm `AT+MOD=2` and `ATZ`, re-check the ultrasonic or LIDAR-Lite wiring, and test against a target in the middle of the range       |
| Weight is wrong or drifts                        | `AT+WEIGAP` not calibrated for this load cell, or `AT+WEIGRE` not run after mounting     | Zero with `AT+WEIGRE`, adjust the factor with `AT+WEIGAP` against a known mass, and check with `AT+GETSENSORVALUE=0`                   |
| Counter advances by one on every uplink          | LoRa transmit energy coupling into the pulse or PIR input                                | Shorten and separate the input cable, add filtering or a lower-value pull-up, and confirm against a pulse source that is not the radio |
| Mode change appears to do nothing                | `AT+MOD=n` only takes effect after `ATZ`                                                 | Send `ATZ` after the command (or accept that the downlink `0A nn` needs the same restart) and confirm with a FPort 5 status frame      |
| ADC reads full scale or reacts only at one point | Input above the 0.1–1.1 V window, or the PA5 channel scaled after the v3.3 revision      | Use the manual's divider, rescale PA5 by the documented factor of one sixth, and re-check the decoder scale                            |
| No uplink and no gateway traffic                 | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light    |
| Join Requests visible but no Join Accept         | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                   |
| Joined, but no sensor payload                    | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                             |
| Payload decodes to zero or impossible values     | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                  |
| Battery reading falls quickly                    | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                     |
| Downlink never arrives                           | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                        |
| Reading is plausible but drifts                  | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails               |
| Configuration lost after reboot                  | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                      |
| Water ingress or condensation                    | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                          |
| Device will not respond to ACT                   | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                     |

### References and validation

This page was written from the Dragino Documentation Center article **SN50v3-LB/LS LoRaWAN Sensor Node** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/sn50v3-lbsn50v3-ls/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No SN50v3-LB/LS was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Several details on this page need to be read together. `AT+TDC=?` answers "30000 OK" in §3.3.1, which contradicts the 20-minute default stated in §2.1 and in the §2.3.2 notice; the downlink encoding (three bytes, seconds) is unambiguous, so trust the setting you send and read the interval back. The §3.3.4 response text for the 500 ms default is described in the surrounding SE01-style wording as 1000 ms, while the downlink example `0701F4` encodes 500 — the default is stated as 500 in both the AT table and the payload section. §2.3.3.4 refers to "the position of PA5 on the hardware after LSN50 v3.3", and the AT manual linked from the page is titled DRAGINO\_LSN50\_AT\_Commands — both are legacy LSN50 names inside an SN50v3 document. For PWM, §3.3.8 first prints the downlink as `0B + frequency(3) + duty(1) + time(2)` and elsewhere as `0B bb cc aa` mapping to `AT+PWMOUT=a,b,c`, the parameter table gives the output time in seconds while the example text says "5ms", and the feature carries the note "Firmware not release, contact Dragino for testing". The working-mode formula `byte >> 2 & 0x1f` uses bits 2–6 while the text calls them "the 3rd \~ 7th bit", one-indexed. Finally the §2.3.1 status band list includes KZ865, RU864 and MA869 that no order code offers, and §2.3.2's "all modes share the same Payload Explanation from HERE" points at a placeholder link.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LHT65N/LHT65S temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino SE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino SPH01 soil pH sensor](dragino-sph01-soil-ph-sensor.md) · [Dragino LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino DLOS8N gateway](dragino-dlos8n-outdoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
