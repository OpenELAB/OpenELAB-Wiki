---
description: >-
  Dragino GroPoint Air-M guide: GroPoint Profile RS485 M12 5-pin probe wiring,
  2625-N-T-x-M-M ordering, 8500 mAh Li-SOCl2 battery, FPort 2 soil moisture and
  temperature payload decoding for GPLP-2 to GP
keywords:
  - Dragino GroPoint Air
  - GroPoint Air-M
  - GroPoint Air LoRaWAN
  - GroPoint Profile
  - GroPoint soil moisture sensor
  - Dragino soil moisture converter
  - GroPoint Air payload decoder
  - GroPoint Air FPort 2
  - GroPoint Air downlink
  - GroPoint Air AT commands
  - GroPoint Air 8500mAh
  - GroPoint Air battery life
  - GPLP-3 payload
  - GroPoint Air M12 5-pin
  - GroPoint Air troubleshooting
  - multi-depth soil moisture LoRaWAN
---

# Dragino GroPoint Air-M Soil Converter: GroPoint Profile Wiring, FPort 2 Payload and Downlinks

{% hint style="info" %}
**The GroPoint Air-M is a LoRaWAN converter, not a soil sensor: it powers and reads a third-party GroPoint Profile multi-depth moisture and temperature probe over RS485 through one M12 5-pin connector.** It is LoRaWAN 1.0.3 Class A on an 8500 mAh Li-SOCl2 pack, reports on FPort 2 every 20 minutes by default, and supports six probe sizes from GPLP-2 to GPLP-8. **The probe is not in the box — the packing list is "GroPoint Air-M x 1" — so budget for the GroPoint Profile separately.**
{% endhint %}

### What the Dragino GroPoint Air is — and what it is not

The **Dragino GroPoint Air-M** — sold as the **GroPoint Air** — is a LoRaWAN "Multi Soil Segment Converter" for agriculture: a battery-powered LoRaWAN Class A end node with one **M12 5-pin RS485 connector** that powers a **GroPoint Profile** multi-depth soil moisture and temperature probe, reads it, and uplinks the profile to a network server. Dragino calls the pairing "plug-and-play" and states that the GroPoint Profile is "powered by GroPoint Air, no need external power source".

**The sensor is not the product.** GroPoint Profile is a third-party probe family from GroPoint (gropoint.com). Dragino builds the radio, the battery and the RS485 interface; the sensing rods, the soil-moisture and temperature elements and their accuracy figures belong to GroPoint. §1.3 of the Dragino page is titled "Probe Specification" but contains only the connector description and a link to GroPoint's own product page, and §10 lists one item in the box: "GroPoint Air-M x 1".

**What it is not.**

* **Not a soil sensor.** There is no moisture or temperature element inside the enclosure. With no probe attached, the node reports the `7FFF` invalid-data marker (§8.2).
* **Not a generic RS485 gateway.** The pin mapping (§1.5) exposes RS485-A and RS485-B on the PCB, and the firmware reply even reserves a "Sensor Type" byte, but the documentation only supports the GroPoint Profile over the M12 port, using GroPoint's RS485 M12 variant.
* **Not an AT-configured-from-the-field product in normal use.** AT commands exist, but they need the enclosure open and a USB-TTL adapter on the internal UART at 9600 baud. Day-to-day changes go by LoRaWAN downlink.
* **Not a 5-year guarantee.** "Designed for long-term use for up to 5 years" is the wording in §1.1; it is a design target for an 8500 mAh Li-SOCl2 pack, not a warranty term.

**How it fits into an irrigation deployment.** The GroPoint Profile is buried vertically across the root zone. Each of its segments measures volumetric moisture and temperature at a fixed depth, so one node returns a soil column rather than a single point. The GroPoint Air sits on the surface or in a pit nearby, connects to the probe with an M12 cable, joins LoRaWAN with OTAA, and sends the column every 20 minutes by default (`AT+TDC` / downlink `0x01` changes this). Because a 21-byte upstream from a GPLP-3 already exceeds the 11-byte US915 DR0 limit, the radio steps up its data rate for the longer probe variants — see the data-rate section below.

### Variant and order-code matrix

Order code **`GROPOINT AIR-M-XX`**, where `XX` is one of eight LoRaWAN bands. Nothing else in the product changes: the enclosure, connector, battery and firmware behaviour are the same.

| Order code             | Band  | Notes from the Dragino page                                                          |
| ---------------------- | ----- | ------------------------------------------------------------------------------------ |
| `GROPOINT AIR-M-EU868` | EU868 | the variant the retail channel actually stocks (EXP-Tech lists "GroPoint Air-EU868") |
| `GROPOINT AIR-M-US915` | US915 | sub-band reported in the 0x26 status reply as `0x00`–`0x08`                          |
| `GROPOINT AIR-M-AU915` | AU915 | dwell-time rule below applies to long probe payloads                                 |
| `GROPOINT AIR-M-AS923` | AS923 | dwell-time rule below applies to long probe payloads                                 |
| `GROPOINT AIR-M-EU433` | EU433 | legacy European band                                                                 |
| `GROPOINT AIR-M-KR920` | KR920 | South Korea                                                                          |
| `GROPOINT AIR-M-IN865` | IN865 | India                                                                                |
| `GROPOINT AIR-M-CN470` | CN470 | China                                                                                |

The features list (§1.2) and the order list (§9) name the same eight bands, in a different order. The firmware-version reply (§4.5), however, defines **eleven** band codes: it adds KZ865, RU864 and the AS923-1 to AS923-4 sub-variants (`0x08`–`0x0B`). No order code is printed in the manual for those, so treat the band table in the 0x26 reply as a superset inherited from Dragino's common firmware, and the §9 list as the actual order catalogue.

**A second pairing to get right.** The probe is ordered from GroPoint, not from Dragino. §3.1 names one supported interface: RS485 with an M12 5-pin connector, GroPoint Profile model **`2625-N-T-x-M-M`**, where `x` is the number of levels the probe measures. The uplink section (§3.5) then uses a different naming scheme — **GPLP-2, GPLP-3, GPLP-4, GPLP-5, GPLP-6 and GPLP-8** — for the six probe sizes the firmware knows. The Dragino page never maps GPLP-n to the GroPoint part number; confirm with the supplier that the `x` you buy matches the GPLP-n model whose byte length your decoder expects.

**No variant matrix for the probe.** GroPoint's own ordering code carries more options than Dragino lists (interface, temperature-only or moisture-and-temperature, cable length and so on). The only rule Dragino gives is: RS485 + M12 5-pin. Anything outside that is not documented as supported.

### Official specifications

The table gathers what §1.2, §1.3, §3.5, §4 and §6 of the Dragino GroPoint Air-M page state.

| Item            | Specification                                                                              |
| --------------- | ------------------------------------------------------------------------------------------ |
| LoRaWAN         | 1.0.3, Class A                                                                             |
| Bands           | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 (`GROPOINT AIR-M-XX`)               |
| Activation      | OTAA (unique DevEUI / AppEUI / AppKey on the sticker in the box)                           |
| Probe interface | M12 5-pin connector, RS485, pin definition matching GroPoint Profile M12 probes            |
| Supported probe | GroPoint Profile, model `2625-N-T-x-M-M` (x = number of levels)                            |
| Probe sizes     | GPLP-2, GPLP-3, GPLP-4, GPLP-5, GPLP-6, GPLP-8                                             |
| Battery         | 8500 mAh Li-SOCl2, ER26500 + SPC1520 battery pack                                          |
| Design life     | "up to 5 years"                                                                            |
| Enclosure       | IP66 ("IP66 Waterproof Enclosure", §1.2)                                                   |
| Uplink          | periodic on FPort 2; "every 20 minutes" by default (§3.5), interval changeable             |
| Sensor delay    | 1000 ms default (`AT+SDELAY`, downlink `0xA1`)                                             |
| Interrupt mode  | `AT+INTMOD`, default 0 = no interruption                                                   |
| Configuration   | AT commands over the internal UART (9600 baud), or LoRaWAN downlink                        |
| LED             | internal: 4 quick flashes when a probe is detected at power-on; one blink per transmission |

#### Specifications the manual does not publish

* **Dimensions and weight.** §10 prints "Device Size: cm", "Device Weight: g", "Package Size / pcs: cm" and "Weight / pcs: g" with the numbers missing.
* **Operating temperature range.** Not stated — neither for the converter nor for the probe. Any figure quoted by a reseller comes from GroPoint's probe data, not from this manual.
* **Probe accuracy, resolution and depth spacing.** The manual defers to GroPoint's product page (gropoint.com). The only depth information on the Dragino page is a drawing and a table of sensor positions for the 2- to 8-segment probes (§3.5, IMG15).
* **Current consumption.** No sleep, join or transmit figures, so the "up to 5 years" claim cannot be recalculated from the page.
* **Antenna gain and connector.** The product photograph shows an external whip antenna; no gain, connector or cable-loss figure is printed.
* **Payload sizes other than GPLP-3.** Only the 21-byte GPLP-3 frame is tabulated. The per-model lengths used in this guide come from the official decoder's length tables.
* **Number of uplink retries, duty-cycle policy, ADR setting.** All left to the network server; the page describes neither ADR nor a packet-limit regime.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer workbook carries **one GroPoint Air row** (row 122): EXP-Tech lists `GroPoint Air-EU868`, "Dragino GroPoint Air-EU868 LoRaWAN Multi Segment Soil Sensor Converter", at **€54.60 excluding VAT**. There is no IoT-Shop listing and no Antratek listing, and the workbook marks the match as "Single listing / match not confirmed". The retail SKU is a normalisation of the Dragino order code `GROPOINT AIR-M-EU868`.

| Retailer wording                                                   | What the official documentation actually says                                                             |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| "Multi Segment Soil Sensor Converter"                              | Accurate — it is a converter. The sensor is the separate GroPoint Profile probe                           |
| "LoRaWAN Multi Segment Soil Sensor" (shorthand in some catalogues) | Misleading: the €54.60 buys the enclosure, radio and battery only. "Package Includes: GroPoint Air-M x 1" |
| "EU868"                                                            | Matches the `GROPOINT AIR-M-EU868` order code                                                             |
| "LoRaWAN 1.0.3 Class A"                                            | Matches §1.2                                                                                              |
| "8500 mAh, up to 5 years"                                          | Matches §1.1 — but 5 years is a design target, not a tested life                                          |
| "IP66"                                                             | Matches the §1.2 feature list; no test report is linked                                                   |

**What the price does not include.** The GroPoint Profile probe (the actual sensor), its cable and any mounting hardware are separate purchases from a GroPoint distributor; the Dragino manual prints no price, no cable length and no part number for the probe beyond the `2625-N-T-x-M-M` model pattern. The workbook has no row for the probe, for a replacement ER26500 + SPC1520 pack, or for an antenna.

**VAT and comparability.** The single €54.60 figure is VAT-exclusive. Because no other retailer lists the product on the same date, there is no cross-retailer comparison to make; the only honest statement is that this is one distributor's ex-VAT snapshot taken on 18 December 2026 and that it excludes shipping, probe and duty.

### The official illustrations: what each figure shows

![Dragino GroPoint Air-M enclosure with antenna and M12 probe cable](https://wiki.dragino.com/assets/images/image-20220530000243-1-553ed2bfdcd9ec75ef636937d3e8fa87.png)

_§1 product photograph: the grey IP66 enclosure with its external antenna and the M12 cable that ends in the 5-pin connector meant for the GroPoint Profile probe. Nothing in the picture is a sensor element._

![GroPoint Air in a LoRaWAN network diagram: GroPoint Profile to GroPoint Air to gateway to server to dashboard](https://wiki.dragino.com/assets/images/image-20220530002019-2-400a9469d2b22336a5d04287d8e1796e.png)

_§1.1 system diagram — the whole architecture on one line: GroPoint Profile (left) measures the soil column, GroPoint Air digitises and transmits it, an LPS8N gateway carries it to a LoRaWAN server, and a dashboard displays the traces._

![GroPoint Air PCB pin mapping: power rails, RS485, UART, I2C, interrupt, jumper and LED](https://wiki.dragino.com/assets/images/image-20220530002453-3-41f6bfaaa56c02807e9b9ee7328e4a58.png)

_§1.5 inner-PCB pin mapping: +3.3 V, +5 V, RS485-A, RS485-B, RXD, TXD, Interrupt, I2C\_SCL, I2C\_SDA, 1-wire and GND along the left edge; ISP/Flash, Power ON/OFF, LED, reset button, battery connector and the 3.3 V/5 V jumper across the top right. RS485-A/B are the pair the M12 connector uses._

![OTAA registration label with DevEUI, AppEUI, AppKey and serial number](https://wiki.dragino.com/assets/images/image-20230426084611-1-2d08515ad171ffeaa78fda6161717b08.png)

_§3.3 the OTAA key sticker. The values are printed per unit (DevEUI, AppEUI, AppKey, SN) and the QR code on the right encodes the same identity. Photograph reproduced from the wiki with the fields blurred._

![GroPoint Profile probe dimensions for the two- to eight-segment models with sensor position table](https://wiki.dragino.com/assets/images/image-20220621093414-1-9d953a0d38497b013270ebe5bceced45.png)

_§3.5 the only mechanical data on the page: side dimensions for the 2- to 8-segment GroPoint Profile probes and the table of sensor positions (cm) per model. The probe is not part of the GroPoint Air package._

![GroPoint Air enclosure opened, showing the power-on jumper beside the battery](https://wiki.dragino.com/assets/images/image-20220519094347-1-b8ed315804d14f2c8387e0359079808a.png)

_§3.3 step 3: the enclosure opened. The yellow arrow marks the jumper that powers the node — "Put the jumper to power on GroPoint Air" — beside the battery holder and the radio board. The same photo gateway/DLWS family layout is shared by Dragino's other end nodes._

![GroPoint Air UART header labels: SWDIO, SWCLK, NRST, UART\_RX, UART\_TX and GND](https://wiki.dragino.com/assets/images/1654593668970-604-f35a69943b5886f5af15fa8fdd2b1ea3.png)

_§5.1 the unpopulated header used for AT commands: SWDIO, SWCLK, NRST, UART\_RX, UART\_TX and GND. Only UART\_RX, UART\_TX and GND are needed for a USB-TTL adapter._

![Serial terminal at 9600 baud showing GroPoint Air boot messages and an AT command response](https://wiki.dragino.com/assets/images/1654653659449-932-d0adbc34036c88dab08ae6145198017d.png)

_§5.1 a USB-TTL session at 9600 baud: the board prints its system information at power-on, then answers an AT query with `AT+...` and the word `OK`. The terminal must send a line ending, as §8.1 warns._

![The Things Network live data view for a GroPoint Air uplink with decoded soil moisture and temperature fields](https://wiki.dragino.com/assets/images/image-20220611174943-1-3d77e74090e0c6b8a49d62ccefbc02e4.png)

_§3.3 the TTN V3 end-device live view after a join: the uplink table shows the port and the decoder output for the soil column._

### The GroPoint Profile probe: the other half of the system

Everything that makes a measurement happens in the GroPoint Profile probe. Dragino documents only the electrical interface, so this is what a buyer needs to reconcile between the two vendors.

**Interface.** §3.1 is explicit: "GroPoint Air must be used with GroPoint Profile", "Support RS485 Interface with M12 5pin connector", and the model to order is "2625-N-T-x-M-M (Where x is different depending on how many levels it detects)". The GroPoint Air's M12 connector is wired to the probe directly — there is no separate power supply to the probe, because the node feeds it over the same cable.

**The six sizes the firmware knows.** §3.5 lists six models by GPLP name. The official decoder turns each model number into a count of values. Reading the arrays `tem_len` and `hum_len` from `gropoint_Decoder_V1.0.0.js` gives the only published per-model byte map:

| Model (decoder `sen` value) | Temperature values | Soil-moisture values | Total uplink bytes |
| --------------------------- | ------------------ | -------------------- | ------------------ |
| GPLP-2 (`2`)                | 4                  | 2                    | 15                 |
| GPLP-3 (`3`)                | 6                  | 3                    | 21                 |
| GPLP-4 (`4`)                | 7                  | 4                    | 25                 |
| GPLP-5 (`5`)                | 9                  | 5                    | 31                 |
| GPLP-6 (`6`)                | 11                 | 6                    | 37                 |
| GPLP-8 (`8`)                | 13                 | 8                    | 45                 |

Total bytes = 3 header bytes (battery, sensor type) plus two bytes per value. The 21-byte GPLP-3 figure matches §3.5 exactly; the others follow the same rule.

**Why the counts are asymmetric.** The decoder expects more temperature readings than moisture readings for every model (GPLP-3: six temperatures against three moistures). Dragino never explains the extra temperature points, and the page's probe-position drawing (https://wiki.dragino.com/assets/images/image-20220621093414-1-9d953a0d38497b013270ebe5bceced45.png) is the only depth reference. Ask GroPoint for the depth map of the exact `x` variant before interpreting `tem4`…`tem6` as depths.

**Physical integration.** The probe is buried; the M12 connector is the only electrical joint. Nothing in the manual specifies an ingress rating for that joint or for the probe, only "IP66 Waterproof Enclosure" for the converter box (§1.2). Plan the cable route so the connector sits above the water table you expect, and use a drip loop — the manual does not describe one, but it also does not publish a connector depth rating.

### Commissioning: from unboxing to first uplink

The manual's worked example is The Things Network V3 (§3.3). Other LoRaWAN servers follow the same four steps: keys in, decoder in, power on, confirm.

#### Step 1 — Get the probe interface right

Connect the GroPoint Profile (RS485, M12 5-pin, `2625-N-T-x-M-M`) to the GroPoint Air's M12 connector before power is applied. Nothing on the node needs configuring for the probe; it identifies the model itself at boot.

#### Step 2 — Register the node with the OTAA keys from the sticker

Every GroPoint Air ships with a worldwide-unique OTAA key set printed on a sticker (§3.3, IMG4): DevEUI, AppEUI (called JoinEUI in TTN V3) and AppKey. In The Things Network: create the application, then **Add end device → Enter end device specifics manually**, choose the frequency plan that matches the order code (Europe 868 MHz for `GROPOINT AIR-M-EU868`), LoRaWAN 1.0.3 and RP001 Regional Parameters 1.0.3 Revision A, paste JoinEUI, DevEUI and AppKey, and give the device an ID.

#### Step 3 — Install the decoder

The page points at Dragino's decoder repository (`github.com/dragino/dragino-end-node-decoder`, folder "GroPoint Air") and shows where to paste the JavaScript into TTN's **Payload formatters → Uplink → Custom JavaScript**. Two versions exist in that folder: `gropoint_Decoder_V1.0.0.js` and the later `gropoint_Decoder_decoder_v1.1.txt`, which adds handling for the `7FFF` invalid marker.

#### Step 4 — Power on with the jumper

Open the enclosure and move the jumper ("Put the jumper to power on GroPoint Air", IMG13). The internal LED flashes **four times quickly** if a probe is detected at power-on (§2.1); after that it **blinks once per transmission**.

| After power-on    | What you should see                                                    |
| ----------------- | ---------------------------------------------------------------------- |
| Probe recognised  | LED flashes 4 times quickly                                            |
| Join request sent | one blink                                                              |
| Join accepted     | device status uplink, then FPort 2 payloads                            |
| Normal running    | FPort 2 uplink every 20 minutes (default) and one LED blink each time  |
| No probe          | no 4-flash sequence; FPort 2 arrives with `7FFF` invalid values (§8.2) |

### Uplink payload decoding: FPort 2

There are two uplink classes, per §3.4: **FPort 2** for the periodic soil report, and other ports for control replies (the `0x26` status reply). All values are big-endian. The layout below is the one in §3.5 for GPLP-3, generalised with the decoder's per-model `tem_len`/`hum_len` counts.

| Bytes      | Field              | Encoding                                                       |
| ---------- | ------------------ | -------------------------------------------------------------- |
| 2          | `Bat`              | battery voltage: \`((b0 << 8)                                  |
| 1          | `sen`              | sensor type: `b2 − 0x30` → the model digit (0x33 → 3 → GPLP-3) |
| 2 × N\_tem | `tem1` … `temN`    | signed 16-bit, tenths of a degree Celsius                      |
| 2 × N\_hum | `soil_moisture1` … | unsigned 16-bit, tenths of a percent (volumetric moisture)     |

**Signed temperature rule.** The v1.0.0 decoder tests the high bit of the first byte: if `bytes[i] & 0x80` is set it computes `(((b0 << 8) | b1) − 0xFFFF) / 10.0`, otherwise `((b0 << 8) | b1) / 10.0`. In plain terms: positive values are raw/10 and negative values are raw − 65535, divided by ten.

**Battery masking.** `Bat` is only 12 bits wide: the decoder masks the 16-bit word with `0x0FFF` before dividing. A frame starting `0E 10` therefore reads `0x0E10 = 3600 → 3.600 V`.

**Sensor-type sanity check.** The decoder decides the layout from the `sen` byte alone, then verifies it: `bytes.length − 3 == (tem_len[sen] + hum_len[sen]) × 2`. If the length does not fit the model, v1.0.0 skips the temperature block entirely and starts reading moisture values from byte 3. That is a silent mis-decode, so log both the raw length and the `sen` value during bring-up.

```python
import struct

TEM = [0, 0, 4, 6, 7, 9, 11, 12, 13]
HUM = [0, 0, 2, 3, 4, 5, 6, 7, 8]

def decode_gropoint(b):
    bat = ((b[0] << 8) | b[1]) & 0x0FFF
    sen = b[2] - 0x30
    out = {'battery_v': bat / 1000.0, 'model': f'GPLP-{sen}'}
    i = 3
    tem = []
    for _ in range(TEM[sen]):
        raw = (b[i] << 8) | b[i + 1]
        tem.append((raw - 0xFFFF) / 10.0 if b[i] & 0x80 else raw / 10.0)
        i += 2
    hum = [(b[i + 2 * k] << 8 | b[i + 2 * k + 1]) / 10.0 for k in range(HUM[sen])]
    out['temperature_c'] = tem
    out['soil_moisture_pct'] = hum
    return out
```

**Where the `sen` byte comes from.** The firmware appears to store the model as an ASCII digit: `0x32` = GPLP-2 … `0x38` = GPLP-8. That is why the decoder subtracts `0x30`. A `sen` byte outside `0x32`–`0x38` indexes past the length tables — check it before trusting a decode.

### Worked decoding examples

Four frames, worked by hand against the rules above. None of these is printed in the manual; they are constructed to be internally consistent with §3.5 and the official decoder, and you can check the arithmetic yourself.

#### Example 1 — GPLP-3, 21 bytes

`0E10 33 00FA 00EB 00DD 00C8 00B8 00AA 0145 012C 0113`

| Offset | Bytes   | Field           | Arithmetic      | Value   |
| ------ | ------- | --------------- | --------------- | ------- |
| 0      | `0E 10` | Bat             | 0x0E10 = 3600   | 3.600 V |
| 2      | `33`    | sen             | 0x33 − 0x30 = 3 | GPLP-3  |
| 3      | `00 FA` | tem1            | 250 / 10        | 25.0 °C |
| 5      | `00 EB` | tem2            | 235 / 10        | 23.5 °C |
| 7      | `00 DD` | tem3            | 221 / 10        | 22.1 °C |
| 9      | `00 C8` | tem4            | 200 / 10        | 20.0 °C |
| 11     | `00 B8` | tem5            | 184 / 10        | 18.4 °C |
| 13     | `00 AA` | tem6            | 170 / 10        | 17.0 °C |
| 15     | `01 45` | soil\_moisture1 | 325 / 10        | 32.5    |
| 17     | `01 2C` | soil\_moisture2 | 300 / 10        | 30.0    |
| 19     | `01 13` | soil\_moisture3 | 275 / 10        | 27.5    |

Check: 2 + 1 + 6×2 + 3×2 = 21 bytes, the GPLP-3 length in §3.5. The reading is a textbook soil column: warm at the surface, colder with depth, and moisture falling from 32.5 to 27.5 as the probe goes deeper.

#### Example 2 — GPLP-2, 15 bytes

`0E10 32 00FA 00E6 00D2 00BE 02BC 0258`

Battery 3.600 V, `sen` 0x32 − 0x30 = 2 (GPLP-2), then four temperatures (25.0, 23.0, 21.0, 19.0 °C from 0x00FA, 0x00E6, 0x00D2, 0x00BE) and two moistures (0x02BC = 700 → 70.0; 0x0258 = 600 → 60.0). Total 3 + 8 + 4 = 15 bytes. A 70 % moisture reading is plausible in a saturated bed; a reading above 100 should be treated as a sensor or scaling fault rather than irrigation.

#### Example 3 — a sub-zero temperature

Take `tem1` = `FF CE` (raw 65486). The high bit is set, so the official decoder computes (65486 − 65535)/10 = **−4.9 °C**. Two's-complement arithmetic gives 65486 − 65536 = −50 → −5.0 °C. The published decoder is 0.1 °C high for every negative value; if sub-zero soil matters to you, use `raw − 0x10000` instead. Frost at −0.1 °C shows up as `FF FF` → (65535 − 65535)/10 = 0.0 °C in the official decoder but is really −0.1 °C.

#### Example 4 — the invalid marker

§8.2: "the device will judge the length of the data received by the serial port. If the length of the received data is 0 … it is invalid data, and the uploaded data is 7FFF." So an FPort 2 frame whose value slot is `7F FF` means the probe did not answer. The v1.1 decoder explicitly checks for `0x7F 0xFF` and writes `"Invalid data"` into the moisture field; the v1.0.0 decoder does not and will print 3276.7. Use v1.1, or add the check yourself.

### Downlink command reference

Dragino splits configuration into **general commands** shared by every DLWS-005 end node (uplink interval, radio and LoRaWAN settings) and **GroPoint-specific commands** listed on the page (§4). General commands are documented on the shared "End Device AT Commands and Downlink Command" page; the five below are the ones printed for the GroPoint Air.

| Feature                        | Downlink code | Format                                        | Worked example                                                                                                        |
| ------------------------------ | ------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Set transmit interval (TDC)    | `0x01`        | `01` + 3-byte seconds, big-endian             | `0100001E` → 30 s; `0100003C` → 60 s; `010004B0` → 1200 s (20 min); `01000E10` → 3600 s (60 min); `01000708` → 1800 s |
| Set interrupt mode (INTMOD)    | `0x06`        | `06` + 3 bytes                                | `06000000` → interrupt off; `06000003` → rising-edge trigger                                                          |
| Set sensor delay time (SDELAY) | `0xA1`        | `A1` + 3-byte milliseconds                    | `A10003E8` → 1000 ms; `A10007D0` → 2000 ms                                                                            |
| Query sensor model             | `0xFA00`      | 2 bytes                                       | `FA00` → re-reads the probe model                                                                                     |
| Get firmware version           | `0x26`        | `26` + 1 byte (01 confirmed / 00 unconfirmed) | `2601` → status uplink on FPort "(any)"                                                                               |

**Transmit interval.** §4.1's worked example is `0100003C` = 60 seconds; the same section shows `0100001E` = 30 seconds. The 20-minute default described in §3.5 corresponds to `010004B0`. Values are seconds, big-endian, three bytes — so the maximum settable interval is 0xFFFFFF s, about 194 days.

**Interrupt mode.** §4.2 is the least clearly written command on the page: the "Function" column of the AT table runs the four mode labels together ("Set Transmit Interval (Disable Interrupt), (Trigger by rising and falling edge) (Trigger by falling edge) (Trigger by rising edge)"), and the text below the table says the 3-byte value is the mode number — `06000000` off, `06000003` rising edge — so modes 1 and 2 are falling edge and rising-and-falling edge in some order. It matters only if something is wired to the PCB's `Interrupt` line (pin 7 on the mapping).

**Sensor delay.** The probe answers slowly, and slower for bigger probes: "The more bytes of the returned value, the longer the delay" (§4.3). Default 1000 ms; the command exists so a slow GPLP-8 can be given more time. If a large probe returns `7FFF` intermittently, try `A10007D0` (2000 ms) before blaming the cable.

**Query sensor model.** `FA00` forces the node to re-detect the probe and update its stored model. Use it after swapping a probe of a different length — otherwise the frame length and the `sen` byte can disagree and the decoder mis-parses.

**Firmware version.** `26 01` asks for a confirmed reply and `26 00` for a non-confirmed one ("Reply to the confirmation package: 26 01 / Reply to non-confirmed packet: 26 00"). Send it on any FPort; the answer is the 11-byte status payload decoded in the next section.

### The firmware-version reply: decoding the 0x26 status uplink

Downlink `0x26` produces an 11-byte uplink (§4.5). The manual prints the field sizes as 1, 1, 1, 2, 1, 4, 1, in this order:

| Offset | Size | Field            | Notes                                                                                                                                      |
| ------ | ---- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 0      | 1    | Software Type    | "Always 0x03 for GroPoint Air"                                                                                                             |
| 1      | 1    | Frequency Band   | 0x01 EU868, 0x02 US915, 0x03 IN865, 0x04 AU915, 0x05 KZ865, 0x06 RU864, 0x07 AS923, 0x08 AS923-1, 0x09 AS923-2, 0x0A AS923-3, 0x0B AS923-4 |
| 2      | 1    | Sub-band         | 0x00–0x08                                                                                                                                  |
| 3–4    | 2    | Firmware Version | 0x0100 means v1.0.0                                                                                                                        |
| 5      | 1    | Sensor Type      | table lists 0x01 LSE01 … 0x08 LSLP01                                                                                                       |
| 6–9    | 4    | Reserve          | not described                                                                                                                              |
| 10     | 1    | Message Type     | "Always 0x02"                                                                                                                              |

**Worked read: `03 01 00 01 00 00 00 00 00 00 02`.** Software type 0x03 (GroPoint Air); band 0x01 (EU868); sub-band 0x00; firmware 0x0100 → v1.0.0; sensor type 0x00; four reserve bytes; message type 0x02. That is the expected reply from a current EU868 unit running the v1.0 firmware listed in §2.2 ("v1.0: Release").

**Two things to notice.** First, the band table here lists eleven bands while the order list has eight — the reply can report KZ865, RU864 and AS923-1…-4 builds that have no `GROPOINT AIR-M-XX` code. Second, the "Sensor Type" table (LSE01, LDDS75, LDDS20, LLMS01, LSPH01, LSNPK01, LDDS45, LSLP01) is copied from a Dragino soil/level node: none of those is a GroPoint model. Whatever the byte reports, the model that matters for decoding FPort 2 is the ASCII `sen` byte inside the FPort 2 frame (0x32–0x38), not this field.

**Why it is useful in the field.** One downlink answers "which firmware and which band is this unit really?" without opening the box. Record the reply per serial number: it is the quickest way to catch a mis-shipped band before a site visit.

### AT command console: wiring, baud rate and the three AT commands

AT commands are the bench path: they need the lid off, a USB-to-TTL adapter on the internal header, and a terminal program at **9600 baud** (§5.1).

| USB-TTL adapter | GroPoint Air header |
| --------------- | ------------------- |
| GND             | GND                 |
| TXD             | UART\_RXD           |
| RXD             | UART\_TXD           |

The header also carries SWDIO, SWCLK and NRST (firmware programming) which the AT cable does not need. The adapter must be 3.3 V-level; the manual does not state a voltage but the board is a 3.3 V design with a 3.3 V/5 V jumper on the PCB.

**Power-on banner.** With the terminal open, apply power and the node prints its system information (https://wiki.dragino.com/assets/images/1654653659449-932-d0adbc34036c88dab08ae6145198017d.png) — a string of `AT+...`-style version lines and radio parameters. That banner is the proof the UART wiring is right.

**The three documented AT commands.**

| Command     | Query         | Set              | Response                                                                                      |
| ----------- | ------------- | ---------------- | --------------------------------------------------------------------------------------------- |
| `AT+TDC`    | `AT+TDC=?`    | `AT+TDC=60000`   | `30000 OK the interval is 30000ms = 30s` / `OK Set transmit interval to 60000ms = 60 seconds` |
| `AT+INTMOD` | `AT+INTMOD=?` | `AT+INTMOD=2`    | `0 OK the mode is 0 =No interruption` / `OK`                                                  |
| `AT+SDELAY` | `AT+SDELAY=?` | `AT+SDELAY=2000` | `1000 OK the sensor delay time is 1000ms` / `OK Set the sensor delay time to 2000ms`          |

**The AT+TDC contradiction to note.** The query example returns 30000 ms — 30 seconds — while §3.5 says the node uplinks "every 20 minutes" (1200 s, i.e. 1 200 000 ms). Both cannot be the factory default for the same firmware. Read your own unit's `AT+TDC=?` before assuming an interval; the 20-minute value is the one stated in the uplink section and the 30 000 ms one is an example response.

**The classic failure.** §8.1: if you can see console output but cannot type to the device, your serial tool is not appending a line ending. Add `\r\n` (ENTER) to the send string; Dragino's terminals call this "加回车换行" in the screenshot.

### Payload length, data rate and dwell time

A soil column is a long payload, and LoRaWAN regions treat long payloads differently. §3.5 gives three explicit rules:

| Region | Condition                                           | Behaviour                           |
| ------ | --------------------------------------------------- | ----------------------------------- |
| US915  | DR = 0 and payload length > 11 bytes                | this packet is sent at DR 1 instead |
| AU915  | DR = 2, Dwelltime = 1 and payload length > 11 bytes | this packet is sent at DR 3 instead |
| AS923  | DR = 2, Dwelltime = 1 and payload length > 11 bytes | this packet is sent at DR 3 instead |

**What this means in practice.** Every GroPoint model is longer than 11 bytes (15 to 45 bytes by the decoder's lengths). On US915 a node at DR0 will therefore always step up to DR1 for FPort 2; the network server must have DR1 enabled for the device, or the uplink will be dropped or the join-request flow will look healthy while data never arrives. On AU915 and AS923 the same applies whenever dwell time is enforced and the device sits at DR2. EU868 has no such rule, which is why the EU868 variant is the least troublesome.

**Reception sensitivity.** A longer payload at a higher data rate costs range. A GPLP-8 frame at 45 bytes is three times the airtime of a GPLP-2 frame at 15 bytes; the page publishes no link budget or range figures, so treat "long range" as unquantified and confirm coverage at the deepest probe size you intend to buy.

**Choosing the interval.** Both the interval (downlink `0x01`) and the probe size drive airtime and battery. Dragino's 5-year claim in §1.1 does not state which interval and which model it assumes. A 20-minute interval is 72 uplinks a day; 60 minutes is 24. If the duty cycle or battery matters, start at 60 minutes (`01000E10`) and shorten only after you have seen the diurnal curve.

**Gateway-side check.** Because the data rate changes per packet, look at the TTN "gateway traffic" or "live data" view and confirm the DR of FPort 2 uplinks matches what your frequency plan expects. A device stuck at DR0 sending 21 bytes will show repeated drops with no application-level error.

### Visualising data: TTN, Datacake and other servers

§3.3 walks through The Things Network V3 and §3.6 through Datacake. Both are screenshots rather than text, so here is what each step actually does.

#### TTN V3

1. **Create the application** (Applications → Create application) — the screenshots show the standard form.
2. **Add the end device** — "Register end device → Enter end device specifics manually"; frequency plan per band; LoRaWAN 1.0.3; RP001 Regional Parameters 1.0.3 Revision A; JoinEUI, DevEUI, AppKey from the sticker; end-device ID is the "platform ID" the page mentions.
3. **Add the payload formatter** — Applications → Payload formatters → Uplink → Custom JavaScript, paste `gropoint_Decoder_V1.0.0.js` (or v1.1). §3.3 calls this "add decoder".
4. **Power the node on** (jumper) and watch the live data view: the decoder output lists `battery_v` (called `bat` in v1.0.0), `sen`, `tem1`… and `soil_moisture1`….

The page's screenshots show a pre-filled DevEUI/AppKey (blurred in the manual) and the "Frequency plan: Europe 863-870 MHz (SF9 for RX2 - recommended)" selection — the same plan choice as any EU868 Dragino node.

#### Datacake

§3.6 is two steps. Step 1 links TTN V3 to Datacake using Datacake's documented The Things Industries integration. Step 2 — and this is a copy-paste slip in the manual — is headed "Configure **SW3L** in Datacake". The seven screenshots beneath it are GroPoint Air screenshots: the "Add LoRaWAN Device" wizard with product name **GroPoint Air**, the network-server list with **The Things Stack V3** selected, and the field-mapping screens.

Datacake is convenient for a soil-moisture dashboard because it can chart `soil_moisture1..n` per depth. It is not required: any network server that accepts the JavaScript decoder, or any MQTT consumer that implements the same 21-byte rule, gives the same numbers.

#### Other servers

The page only claims "Usages with other LoRaWAN IoT servers are similar". The decoder repository also carries ChirpStack v4 and ChirpStack v3 versions (`GroPoint_Air_chirpstackV4_decoder.txt`, `GroPoint_Air_chirpstack_decoder.txt`), which are the files to use if your LNS is not TTN.

### Battery, power budget and lifecycle

§1.1 states the power source plainly: an **8500 mAh Li-SOCl2 battery**, "designed for long-term use for up to 5 years". §6 adds that the cell is an **ER26500 + SPC1520 battery pack** and points to Dragino's generic "Battery Info & Power Consumption Analyze" page for the discharge data and replacement procedure.

**What the pack is.** The ER26500 is a C-size spiral-wound lithium thionyl-chloride cell (nominally 3.6 V); the SPC1520 is a supercapacitor paired with it to supply the current pulse a LoRa transmission needs. §6 does not spell this out, but it is why a "8500 mAh" pack can drive a 22 dBm radio at all: the cell itself is a low-rate energy source. This guide takes the pack composition as stated and does not re-derive a lifetime.

**What the page does not give.** No sleep current, no TX and RX current, no join energy, no assumed uplink interval, no probe-excitation energy. Therefore the 5-year figure cannot be checked or scaled to, say, a 5-minute interval. Treat "up to 5 years" as an upper design bound measured at some undisclosed default — presumably the 20-minute report of §3.5 with a small probe.

**Reading the battery in the payload.** The two `Bat` bytes at the head of every FPort 2 frame are the only voltage report: `((b0<<8)|b1) & 0x0FFF` / 1000, volts. On a healthy Li-SOCl2 pack expect a flat 3.5–3.6 V for most of its life and a decline only near the end. Because the pack's chemistry has a very flat discharge curve, a falling voltage is a late warning; a rising temperature (if you are logging `tem` near the surface) is not a battery indicator.

**Replacement.** The manual's link is the generic Dragino battery page (the battery holder sits beside the board in IMG13, connector labelled "Battery Connector"). A replacement pack's connector and the 3.3 V/5 V jumper must match the board: after replacing a pack, re-check that the jumper is in its original position before closing the lid.

**Lifecycle costs to budget.** Battery pack (every few years), the probe (GroPoint Profile; no price or life published by Dragino), and the node (€54.60 ex-VAT at the single distributor in the 18 December 2026 workbook). The node is the cheapest of the three.

### Worked examples: from a 21-byte frame to an irrigation decision

These are interpretation examples. The arithmetic comes from the decoder rules above; the agronomy is the operator's, not Dragino's.

#### Same column, two times of day

Take a GPLP-3 in a vineyard. At 06:00 the frame decodes to 32.5 / 30.0 / 27.5 at the three moisture depths (Example 1 above). At 18:00 the payload is `0E10 33 00D2 00C8 00BE 00B4 00A0 00A0 012C 0113 0104`:

| Field     | 06:00 | 18:00         | Change  |
| --------- | ----- | ------------- | ------- |
| tem1      | 25.0  | 21.0 (0x00D2) | −4.0 °C |
| tem2      | 23.5  | 20.0 (0x00C8) | −3.5    |
| tem3      | 22.1  | 19.0 (0x00BE) | −3.1    |
| tem4      | 20.0  | 18.0 (0x00B4) | −2.0    |
| tem5      | 18.4  | 16.0 (0x00A0) | −2.4    |
| tem6      | 17.0  | 16.0 (0x00A0) | −1.0    |
| moisture1 | 32.5  | 30.0 (0x012C) | −2.5    |
| moisture2 | 30.0  | 27.5 (0x0113) | −2.5    |
| moisture3 | 27.5  | 26.0 (0x0104) | −1.5    |

What this shows: the two upper depths drained at the same rate while the deepest barely moved — a profile trending dry from the top down, the pattern you would act on with irrigation. A single-depth sensor would have shown only "30 %".

#### Changing the reporting interval by downlink

The node's default is 20 minutes (1200 s, `010004B0`). To move to hourly reports for a rain-fed plot, send `01000E10` (0x0E10 = 3600 s) on FPort 1 or any valid downlink port; to go to every 30 minutes send `01000708` (1800 s). After the change the sequence of FPort 2 arrivals should show the new spacing; the LED still blinks once per transmission so a bench observer can count.

#### A probe swap, then a forced re-read

After swapping a GPLP-3 for a GPLP-5, the first frames may still decode against the old length. Send `FA00` (query sensor model) so the node re-reads the probe, then confirm the next FPort 2 has `sen` = 0x35 and 31 bytes: 2 + 1 + 9×2 + 5×2.

#### Reading a rise after rain

A 40 mm event should move the topmost moisture first and the deepest last. If the deepest moisture never moves and the top two do, either the probe is shorter than you think or the `sen` byte and frame length are inconsistent — check `bytes.length` before believing the trend.

### Acceptance testing and performance baseline

A bench acceptance for a GroPoint Air plus probe before it goes in the ground. No hardware was tested to write this article; these are the checks the manual's own behaviour implies.

| #  | Check                         | Expected result                                                   | If it fails                                                 |
| -- | ----------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------- |
| 1  | Enclosure and connector       | IP66-rated box, M12 5-pin cable matches the probe's connector     | confirm the probe is the RS485 M12 variant `2625-N-T-x-M-M` |
| 2  | Power-on LED (probe attached) | 4 quick flashes (§2.1)                                            | no probe detected: check cable, seat, and `AT+SDELAY`       |
| 3  | Power-on LED (no probe)       | no 4-flash burst                                                  | —                                                           |
| 4  | Serial banner at 9600 baud    | system info printed (§5.1)                                        | swap TX/RX; add line ending (§8.1)                          |
| 5  | `AT+SDELAY=?`                 | reports 1000 ms                                                   | note the actual value                                       |
| 6  | `AT+TDC=?`                    | reports the current interval — the manual's example says 30000 ms | record it; §3.5 says 20 min                                 |
| 7  | OTAA join on the server       | join-accept, then a device status uplink                          | confirm keys, band and LoRaWAN 1.0.3 revision               |
| 8  | Payload decoder               | `bat` ≈ 3.5–3.6 V, `sen` = model digit, values plausible          | check length against the model table                        |
| 9  | 21-byte frame check (GPLP-3)  | exact 21 bytes                                                    | wrong model or `sen`/length mismatch                        |
| 10 | Downlink `0x01`               | interval changes; next uplinks spaced accordingly                 | confirm port and 3-byte big-endian value                    |
| 11 | Downlink `0x26 01`            | 11-byte reply, software type 0x03                                 | confirm FPort "any" downlink is accepted                    |
| 12 | 24-hour soak                  | no `7FFF` frames                                                  | check probe seating; try `A10007D0`                         |

**Baseline to record before burial.** Serial number and OTAA keys, firmware from `0x26`, band byte, `AT+SDELAY` and `AT+TDC` values, the first decoded FPort 2 frame and its length, and the moisture percentages against a gravimetric sample if you take one. A GPLP-3 baseline is: `sen` = 0x33, 21 bytes, 3.600 V battery, six temperatures and three moistures.

### Deployment scenarios

Dragino lists one application, "Smart Agriculture" (§1.4). The six probe sizes and the depth-profile payload make a few more concrete.

**Vineyard and orchard irrigation scheduling.** A GPLP-5 or GPLP-6 spans the main root zone. The multi-depth moisture profile shows whether irrigation should be short and frequent (top-heavy) or a deep soak; a node reported hourly (downlink `01000E10`) is enough for a daily decision. Enclosure on a post at the head of the row, antenna up, M12 connector above the irrigation line.

**Research plots and lysimeters.** A GPLP-8 gives eight moisture depths and thirteen temperature points in a 45-byte frame. At US915 that always has to run above DR0; log the raw bytes as well as the decoded values because the v1.0.0 decoder silently skips the temperature block if the length check fails.

**Golf greens and turf.** Profile moisture under a turf root zone; short probe (GPLP-2/GPLP-3), 20-minute interval, moisture threshold alerts. Temperature near the surface is useful for frost logging: remember the 0.1 °C negative-value quirk of the official decoder.

**Greenhouse and nursery benches.** Probe in a substrate bag or bed; the six temperatures will read air-to-root. Because the node is an IP66 outdoor box with an external antenna, mounting inside a metal-frame greenhouse is the one place the radio link (not the sensor) is the likely limit.

**Battery and interval choices by site.** Remote sites without mains: 60-minute uplinks, 5-year design target, single pack. Sites with a gateway nearby: 20 minutes (default) is fine. Every interval change is one downlink (`0x01`); no site visit is needed to slow a node down, but speeding one up again does need the node on air.

### Troubleshooting

| Symptom                                             | Likely cause                                                                               | Fix                                                                                                                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No LED or serial output after moving the jumper     | battery flat, jumper not on the pins, or battery connector unseated                        | check the jumper position (https://wiki.dragino.com/assets/images/image-20220519094347-1-b8ed315804d14f2c8387e0359079808a.png); measure the pack; reseat "Battery Connector" |
| LED does not flash 4 times at power-on              | probe not attached, wrong probe interface, or faulty cable                                 | use the GroPoint Profile RS485 M12 5-pin `2625-N-T-x-M-M`; reseat the connector                                                                                              |
| FPort 2 shows `7FFF`                                | probe did not answer; §8.2 invalid data                                                    | check seating; raise the sensor delay (`A10007D0`); check power to the probe                                                                                                 |
| Serial console prints but AT input does nothing     | terminal sends no line ending (§8.1)                                                       | add `\r\n` (ENTER) to the command string                                                                                                                                     |
| No join on TTN                                      | keys, band or LoRaWAN version mismatch                                                     | re-enter the sticker keys; match the frequency plan to the order code; LoRaWAN 1.0.3 / RP001 1.0.3 Reva                                                                      |
| Join accepted, no FPort 2 ever                      | server not sending the downlink, or the uplink is dropped at DR0 (US915)                   | allow DR1 on US915; AU915/AS923 dwell-time DR3; check the live data view                                                                                                     |
| Decoded moisture looks wrong / `tem` fields missing | frame length and `sen` mismatch; v1.0.0 decoder skips temperatures when length check fails | send `FA00`; verify `bytes.length` against the model table; use decoder v1.1                                                                                                 |
| Negative temperatures read 0.1 °C high              | official decoder uses raw − 0xFFFF                                                         | use raw − 0x10000 for values with the high bit set                                                                                                                           |
| Interval does not change after `0x01` downlink      | payload not 4 bytes big-endian, or wrong port                                              | send `01` + 3 bytes, e.g. `01000E10` for 3600 s                                                                                                                              |
| Sensor delay setting rejected                       | value not 3 bytes, or below the probe's need                                               | `A10003E8` = 1000 ms, `A10007D0` = 2000 ms                                                                                                                                   |
| `0x26` reply missing                                | downlink not confirmed                                                                     | send `26 01` on a port your server allows; the reply is 11 bytes                                                                                                             |
| Datacake gets no data                               | TTN integration or product mapping                                                         | follow §3.6 Step 1 link; the Step 2 heading says "SW3L" but the screenshots are GroPoint Air                                                                                 |

**Two documentation-specific traps.** First, §8.2's fix is about probe communication, not about the radio: a `7FFF` in the frame means the node heard nothing from the probe on the RS485 link. Second, the AT examples and §3.5 disagree on the default interval (30 s vs 20 min) — always read the actual value with `AT+TDC=?`.

### Frequently asked questions

**Does the box include the soil probe?** No. §10: "Package Includes: GroPoint Air-M x 1". The GroPoint Profile is a separate GroPoint product.

**Which GroPoint probe do I order?** §3.1: GroPoint Profile with RS485 interface and M12 5-pin connector, model `2625-N-T-x-M-M`, where x is the number of levels. Confirm that the x you order matches the GPLP-n model size your decoder expects.

**What does it measure?** Multi-depth soil moisture and temperature from the probe. No EC, pH or salinity is in the payload.

**How often does it transmit?** Every 20 minutes by default (§3.5); change it with `AT+TDC` or downlink `0x01`. The AT query example in §4.1 prints 30000 ms, so check the unit in front of you.

**How long does the battery last?** "Up to 5 years" (§1.1) from an 8500 mAh Li-SOCl2 (ER26500 + SPC1520) pack. No current-consumption figures are published to check it against a different interval.

**How many bytes will my probe send?** 15 (GPLP-2), 21 (GPLP-3), 25 (GPLP-4), 31 (GPLP-5), 37 (GPLP-6), 45 (GPLP-8) — from the official decoder's length tables; §3.5 prints only the 21-byte GPLP-3 example.

**Is it LoRaWAN 1.0.3 or 1.1?** 1.0.3, Class A (§1.2).

**Can I use it with TTN?** Yes — §3.3 is a TTN V3 walkthrough; the decoder repository also has ChirpStack versions.

**What is the `sen` byte?** The probe model as an ASCII digit: 0x32 = GPLP-2 … 0x38 = GPLP-8. The decoder subtracts 0x30.

**What is `7FFF`?** Invalid data: the probe did not answer (§8.2). Check the cable and raise the sensor delay.

**Can it read other RS485 sensors?** Not according to the documentation. RS485-A/B pins are on the PCB but the supported sensor is the GroPoint Profile only.

**Can I change the frequency band myself?** §7.1: yes — download the image for the required band from the firmware page (the Dropbox link in §2.2) and follow the "how to upgrade image" instructions.

**Is the enclosure waterproof?** "IP66 Waterproof Enclosure" is in the §1.2 feature list. No IP rating is given for the probe or for the M12 joint.

**Where are the dimensions?** Not published: §10 leaves all four fields blank. Ask Dragino for a drawing before designing a mount.

### Downloads and technical documents

| Resource                                   | Link                                                                                    | Purpose                                                            |
| ------------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Dragino GroPoint Air-M documentation page  | https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/gropoint-air/   | the source for this guide: §1–§10, payload, downlinks, AT commands |
| Firmware images (Dropbox, §2.2)            | https://www.dropbox.com/sh/xjj8dh5zs1zre20/AAB5pGtSHItnTrpPLUpRNJAYa?dl=0               | v1.0 release and band-specific images (FAQ 7.1)                    |
| Dragino end-node decoder repository        | https://github.com/dragino/dragino-end-node-decoder/tree/main/                          | `GroPoint Air/`: JS decoders v1.0.0 and v1.1, ChirpStack v3/v4     |
| GroPoint Profile product page              | https://www.gropoint.com/products/soil-sensors/gropoint-profile                         | the probe's own specification (accuracy, depths, cable options)    |
| Dragino AT commands and downlink reference | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/       | the general DLWS-005 commands the page delegates to                |
| Datacake TTN integration guide             | https://docs.datacake.de/lorawan/lns/thethingsindustries#create-integration-on-tti      | §3.6 Step 1 link                                                   |
| Dragino product page (workbook link)       | https://www.dragino.com/products/agriculture-weather-station/item/227-gropoint-air.html | manufacturer catalogue entry for `GROPOINT AIR-M-XX`               |
| Retailer listing (workbook row 122)        | https://exp-tech.de/en/products/dragino-gropoint-air-eu868                              | the single 18 December 2026 price point: €54.60 excl. VAT          |

**Not on the page.** There is no PDF datasheet, no mechanical drawing with numbers, no certificate, and no bibliography. The page's "Download PDF" is the wiki's own page export.

### References and validation

* **Default interval stated twice, two ways.** §3.5 says FPort 2 is sent "every 20 minutes"; the `AT+TDC=?` example response in §4.1 prints "the interval is 30000ms = 30s". The default cannot be both; read `AT+TDC=?` on the unit.
* **Band table wider than the order catalogue.** §4.5 lists eleven frequency-band codes (adding KZ865, RU864, AS923-1…-4); §1.2 and §9 list eight order codes. Two products, one firmware family.
* **"Sensor Type" table is from another product.** The 0x26 reply's Sensor Type values are LSE01, LDDS75, LDDS20, LLMS01, LSPH01, LSNPK01, LDDS45, LSLP01 — none is a GroPoint probe. The FPort 2 `sen` byte is the field that identifies the model.
* **INTMOD table is garbled.** §4.2's function column concatenates four mode descriptions onto one line; the text and examples only pin down 0 = off and 3 = rising edge.
* **"Configure SW3L in Datacake" (§3.6).** A copy-paste heading from the SW3L page; the seven screenshots are GroPoint Air's.
* **§1.3 has no probe specification.** The heading promises it; the body gives the connector and a link to gropoint.com. Accuracy, resolution and depth spacing must come from GroPoint.
* **Dimensions blank in §10.** All four size and weight fields are empty.
* **Two naming schemes for the probes.** §3.1 gives GroPoint's `2625-N-T-x-M-M`; §3.5 gives Dragino's GPLP-2…GPLP-8; no mapping table is printed.
* **Official decoder negative-temperature off-by-0.1 °C.** `(raw − 0xFFFF)/10` instead of `(raw − 0x10000)/10`: `FFCE` reads −4.9 °C where two's complement gives −5.0 °C, and `FFFF` reads 0.0 °C instead of −0.1 °C.
* **v1.0.0 decoder has no invalid-data check.** It prints 3276.7 for `7FFF`; v1.1 (`gropoint_Decoder_decoder_v1.1.txt`) maps `0x7F 0xFF` to "Invalid data". §8.2 documents the marker, so the newer decoder is the one to install.
* **Silent layout fallback in v1.0.0.** If `bytes.length − 3` does not equal `(tem_len + hum_len) × 2`, it skips the temperature block and reads moisture from byte 3 — a mis-decode rather than an error.
* **Band naming in the workbook.** The workbook SKU is "GroPoint Air-EU868"; the Dragino order code is `GROPOINT AIR-M-EU868`.
* **Price coverage.** One row only (row 122, EXP-Tech, €54.60 excluding VAT, 18 December 2026); no IoT-Shop, no Antratek, no probe, battery or antenna row; the match is flagged "single listing / match not confirmed".
* **Validation scope.** No hardware was tested for this article; every figure traces to the Dragino wiki page and the official decoder files as read on 26 December 2026.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LSE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino LSE01/SPH01 soil moisture and pH guide](dragino-sph01-soil-ph-sensor.md) · [Dragino LLMS01/soil moisture leaf sensor](dragino-se02-lb-se0x-lb-soil-moisture-ec-sensor.md) · [Dragino LWL02 water leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT52 temperature and humidity node](dragino-lht52-temperature-humidity-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
