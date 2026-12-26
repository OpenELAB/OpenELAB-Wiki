---
description: >-
  Dragino LHT52 LoRaWAN temperature and humidity sensor guide: FPort 2, 3, 4 and
  5 payload layouts, AS-01 DS18B20 and AS-02 probes, AT commands, downlink 0x31
  datalog polling, 0xAA temperature alarm mod
keywords:
  - Dragino LHT52
  - LHT52 LoRaWAN temperature humidity sensor
  - LHT52 FPort 2 payload decoder
  - LHT52 FPort 5 device status
  - LHT52 FPort 3 datalog
  - LHT52 AT commands
  - LHT52 downlink 0x31 datalog poll
  - LHT52 alarm mode AT+WMOD
  - LHT52 AS-01 DS18B20 probe
  - LHT52 AS-02 program converter
  - LHT52 TTN decoder
  - LHT52 AAA LR03 battery
  - LHT52 178 datalog records
  - LHT52 troubleshooting
  - Dragino indoor temperature sensor IP52
---

# Dragino LHT52 LoRaWAN Temperature & Humidity Sensor: Payload, AT Commands and Probes

{% hint style="info" %}
**A wall-mounted indoor thermometer with a LoRaWAN radio and a USB-C probe socket.** The LHT52 is LoRaWAN 1.0.3 Class A, runs on two user-replaceable AAA LR03 cells, defaults to one uplink every 20 minutes and is rated IP52. It reports built-in temperature and humidity on **FPort 2**, status on **FPort 5**, a datalog on **FPort 3** and a DS18B20 ID on **FPort 4**. The optional **AS-01** DS18B20 probe and the **AS-02** USB-C program converter are separate order lines, and the manual calls the same button both reset and ACT.
{% endhint %}

### What Dragino LHT52 LoRaWAN temperature and humidity sensor is — and what it is not

The Dragino LHT52 is a **wall-attachable LoRaWAN 1.0.3 Class A thermometer and hygrometer**. Its job is narrow: measure the air temperature and relative humidity around it, optionally read one external probe through a USB Type-C socket, and uplink those values on a schedule. It carries a built-in temperature and humidity sensor, a USB Type-C sensor connector, two AAA LR03 cell holders, a three-colour LED, one push button and an IP52-rated plastic enclosure. Dragino targets it at food service, smart metering, building automation, smart cities, agriculture and factory environments — anywhere a mains-free indoor temperature point is needed and a LoRaWAN network already exists.

**What is inside the box.** The built-in sensor is the primary source: temperature with 0.01 °C resolution, ±0.3 °C typical accuracy and drift below 0.02 °C/yr; relative humidity with 0.1 %RH resolution, ±3 %RH typical accuracy and drift below 0.25 %RH/yr. The humidity range is 0–99 %RH, **no dew** — the element is not rated for condensation, so a cold-store door or a bathroom wall is the wrong place for it. The stated operating range is −10…50 °C or −40…60 °C, and the manual is explicit that the difference is the **battery**, not the sensor: ordinary AAA cells cover the narrower range, a special AAA such as the Energizer L92 the wider one.

**What the LHT52 is not.** It has no screen, no relay or other control output, no LoRaWAN relay mode, no Wi-Fi and no BLE configuration app. It is not an outdoor or wash-down product: IP52 covers dust in harmful quantity and dripping water, not hosed water. It measures no CO₂, pressure, light or soil moisture. Nor is it a large datalogger: it stores 178 readings, one per uplink, and overwrites the oldest.

**Why the manual has a datalog and an alarm.** Every uplink is also written to flash, so a LoRaWAN outage does not lose readings; the server polls the stored records by time window on FPort 3 once the link is back. Separately, an optional **alarm mode** checks the built-in temperature every minute or more and uplinks immediately when the reading leaves a configured window; it is off by default and adds power draw, so the manual recommends lengthening the normal uplink period when it is on. Out of the box the behaviour is one 11-byte reading every 20 minutes.

### Variant, probe and order-code matrix

The LHT52 is one hardware model with a band suffix and two optional accessories. There is no solar "LS" variant, no external-probe bundle and no screen version.

| Item            | Order code                         | What it is                                                                                               | Notes for ordering                                                                       |
| --------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| LHT52 main unit | `LHT52-XX`, where `XX` is the band | Wall-mount LoRaWAN temperature and humidity sensor, 2×AAA LR03                                           | §7.1 order codes: `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865`, `CN470` |
| AS-01           | `AS-01`                            | External temperature probe, DS18B20 on a 2 m cable, plugs into the LHT52 USB Type-C socket               | Not in the main package — order separately. FPort 2 flags it with `EXT# = 0x01`          |
| AS-02           | `AS-02`                            | USB Type-C program converter: AT console with a USB-TTL adapter, firmware upload with a DAP-Link adapter | Not in the main package — order separately. Not a sensor: it carries no reading          |
| AAA cells       | user-supplied                      | 2× AAA LR03 (1.5 V)                                                                                      | The packing list contains the sensor only                                                |

**Band suffixes.** §7.1 lists eight bands but the §1.2 feature list prints only seven and omits **IN865**, and the FPort 5 band byte is a longer list again: it also encodes KZ865, RU864 and AS923-1/2/3, none of which are order codes. Read the status byte for the band actually loaded and the label for the band you ordered. The sub-band byte (`0x00–0x08`) is meaningful only on CN470, AU915 and US915.

**External probe is a single channel.** The USB Type-C socket accepts the AS-01 DS18B20 probe: the payload then gains a third temperature word plus an `EXT#` byte naming it, and idle current rises from 5 µA to 6 µA. The probe is ±0.5 °C from −10 to +85 °C and ±2 °C over −55…+125 °C at 0.0625 °C resolution — coarser than the built-in sensor. There is no second external channel and no external humidity probe.

### Official specifications

Numbers from §1.3–§1.6 and §4–§5, quoted from the manual; where a value is absent it is marked not published rather than filled in from another product.

| Parameter                    | Value                                                                                         | Source     |
| ---------------------------- | --------------------------------------------------------------------------------------------- | ---------- |
| Protocol                     | LoRaWAN 1.0.3, Class A, OTAA or ABP (`AT+NJM`)                                                | §1.1, §1.2 |
| Bands (order)                | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470                                        | §7.1       |
| Transmit power / sensitivity | not published in the LHT52 manual                                                             | —          |
| Uplink interval              | 20 min default (`AT+TDC=120000`); settable                                                    | §2.1, §3.1 |
| Built-in temperature         | −10…50 °C (ordinary AAA) or −40…60 °C (special AAA); 0.01 °C; ±0.3 °C typ.; drift <0.02 °C/yr | §1.3, §1.5 |
| Built-in humidity            | 0–99.0 %RH, no dew; 0.1 %RH; ±3 %RH typ.; drift <0.25 %RH/yr                                  | §1.3       |
| External probe               | AS-01 DS18B20: 0.0625 °C, ±0.5 °C (−10…85 °C), ±2 °C (−55…125 °C), 2 m cable                  | §5.1       |
| Power consumption            | idle 5 µA (6 µA with AS-01); transmit max 110 mA                                              | §1.4       |
| Battery                      | 2× AAA LR03 (1.5 V), user replaceable; low-battery notice at 2.1 V                            | §1.2, §4.1 |
| Enclosure                    | wall-attachable, IP52, no screws (open from below)                                            | §1.2, §4.1 |
| Radio/antenna                | internal, no connector published                                                              | —          |
| Datalog                      | 178 records of 11 bytes; one per uplink; polled by time window                                | §2.4.3     |
| Status                       | FPort 5, 8 bytes: model `0x09`, firmware, band, sub-band, battery                             | §2.4.1     |
| Packing                      | 1× LHT52; package 80×70×30 mm; 60 g                                                           | §8         |

**Reading the accuracy figures.** ±0.3 °C and ±3 %RH are "typ." values, not guaranteed maxima, and no accuracy curve is published — confirm against a reference at the working point. The external DS18B20 keeps its ±2 °C datasheet figure outside −10…85 °C; do not quote ±0.5 °C for a freezer probe at −30 °C.

**Power figures are quiescent plus peak.** 5 µA idle and 110 mA transmit are the only two currents printed, so any battery-life calculation from the datasheet is a model, not a measurement; the Dragino battery-life calculator is linked under Downloads.

### Specifications the manual does not publish

The LHT52 manual omits several quantities an integrator will ask for. There is **no radio table at all** — no transmit power, sensitivity, frequency accuracy or antenna gain — so the link budget in the power section is a planning estimate built on SX1262-class figures Dragino prints for neighbouring products. There is no measured average current per uplink, no battery-life table in the page, and no discharge curve for AAA cells at −10 °C or at −40 °C with special cells.

On the sensing side there is no thermal response time for the built-in sensor, no humidity accuracy curve, no hysteresis or drift for the external probe beyond its DS18B20 datasheet accuracy, and no statement of how fast the external reading follows a step change. The manual does not publish the IP52 test method, the enclosure material or the device dimensions (only the 80×70×30 mm package at 60 g), does not list current firmware images per band in the page, and does not say how the alarm threshold behaves when the AS-01 is fitted — the alarm text refers only to the built-in temperature. Confirm these with Dragino before they enter a specification.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook lists the LHT52 and both accessories. Prices are snapshots; retailer VAT treatment differs and the band suffix and cable length are worth confirming before comparing.

| Item                    | IoT-Shop (EUR incl. VAT) | Antratek (EUR) | EXP-Tech (EUR excl. VAT) |
| ----------------------- | ------------------------ | -------------- | ------------------------ |
| LHT52                   | €24.28                   | €29.69         | €20.50                   |
| AS-01 DS18B20 probe     | €4.64                    | €7.08          | €3.85                    |
| AS-02 program converter | €4.64                    | €9.46          | —                        |

The workbook's LHT52 row reads "indoor LoRaWAN Temperature & Humidity Sensor", which matches the IP52 wall-mount AAA product described here. Neither accessory is included: a listing for the LHT52 alone contains neither the AS-01 probe nor the AS-02 converter, so an AT-command or firmware job needs the AS-02 added and a remote-temperature job needs the AS-01. There is no row for AAA cells, a bracket, or a solar variant (none exists).

### The official illustrations: what each figure shows

![Dragino LHT52 LoRaWAN temperature and humidity sensor](https://wiki.dragino.com/assets/images/1655774244188-589-64cf7420aa2c6a697b6dad8d1c6f1183.png)

_The LHT52 enclosure: a wall-mountable IP52 box with a built-in temperature and humidity sensor and a USB Type-C socket for the optional AS-01 probe. Source: Dragino LHT52 §1.1._

![Opening the LHT52 enclosure from below](https://wiki.dragino.com/assets/images/image-20220621093835-1-5cfb95982f133225c3a81df5db10ec3b.png)

_Step 1 of activation: the LHT52 has no screws; the lid is opened from below by levering the seam at the bottom of the case. Source: Dragino LHT52 §2.2._

![Inserting two AAA LR03 batteries into the LHT52](https://wiki.dragino.com/assets/images/image-20220621093835-2-bac15c52555dafa72df126a39f36fb00.png)

_Step 2 of activation: fit 2× AAA LR03 cells with the polarity shown in the holder. The cells are user-supplied. Source: Dragino LHT52 §2.2._

![Pressing the LHT52 reset button to activate the device](https://wiki.dragino.com/assets/images/image-20220621093835-3-67bb9338761ecf0679943c4db3419f70.png)

_Step 3 of activation: press the reset button (also called ACT in §2.3) once after fitting the cells to start the join. Source: Dragino LHT52 §2.2._

![LHT52 uplinks arriving at the LoRaWAN network server](https://wiki.dragino.com/assets/images/1655775912928-657-34272187828206977d6cdc84eb99f5aa.png)

_The manual uses a LoRaWAN IoT server as the example; the same procedure applies to any LoRaWAN 1.0.3 server. Source: Dragino LHT52 §2.3._

![The LHT52 DevEUI sticker shipped with each unit](https://wiki.dragino.com/assets/images/image-20230426083617-1-2d08515ad171ffeaa78fda6161717b08.png)

_Every LHT52 carries a sticker with its DevEUI; record it with the AppEUI/JoinEUI and AppKey before installation. Source: Dragino LHT52 §2.3._

![Creating the application in the LoRaWAN server](https://wiki.dragino.com/assets/images/image-20250603093306-1-bd4260ef2f34a00c2a09d28edc1fd567.png)

_The TTN v3 walkthrough begins by creating an application that will hold the LHT52 end device. Source: Dragino LHT52 §2.3._

![Registering the LHT52 in TTN v3 with the OTAA keys](https://wiki.dragino.com/assets/images/image-20241009140556-1-1f2c573edc1104d6a959429f39637ee8.png)

_The TTN screenshot shows the end-device form: enter the specifics manually, then add the DevEUI and AppKey from the label. Source: Dragino LHT52 §2.3._

![Using the ACT button to make the LHT52 join TTN v3](https://wiki.dragino.com/assets/images/image-20220621095134-4-13128dd977fd5dea214db7cb967e998d.png)

_After pressing ACT the LHT52 sends Join Requests and, on success, starts uplinking sensor data to the server. Source: Dragino LHT52 §2.3._

![LHT52 FPort 5 device status frame](https://wiki.dragino.com/assets/images/image-20220621100550-5-16491ec8c48cbac428fa087a5f8e0db0.png)

_The FPort 5 uplink (8 bytes) carries the sensor model 0x09, firmware, band, sub-band and battery in millivolts. Source: Dragino LHT52 §2.4.1._

![LHT52 FPort 2 real-time sensor value frame](https://wiki.dragino.com/assets/images/image-20220621101526-7-236d1dd00579fb690fcd478501849a5c.png)

_The FPort 2 uplink (11 bytes) carries temperature, humidity, external temperature, EXT# and a Unix timestamp. Source: Dragino LHT52 §2.4.2._

![Setting the LHT52 temperature alarm range (15–50 °C)](https://wiki.dragino.com/assets/images/image-20220621114109-14-a51577d591c2df98ad5d44cef3bec9d7.png)

_The §2.7 example sets a normal range of 15 °C to 50 °C, alarm mode on and a 2-minute check interval; the same change can be sent as downlink AA 01 0002 000F 0032. Source: Dragino LHT52 §2.7._

### Package contents, battery, LED and the single button

**Package:** one LHT52 Temperature & Humidity Sensor. Package size 80 × 70 × 30 mm, weight 60 g. The packing list does not include AAA cells, an AS-01 probe, an AS-02 converter, a USB cable, screws or a bracket: the AS-01 and AS-02 are §7.2 accessories that "need to order separately". Do not assume a listing that shows a probe photo includes one.

**Opening and batteries (§2.2, §4.1).** The LHT52 has no screws. Open the enclosure from below with a fingernail in the middle seam, fit **2× AAA LR03 (1.5 V)** cells with the polarity printed in the holder, then press the reset button to activate the device. The manual notes the LHT52 shows 2.1 V in the platform when the cells run low; generic AAA cells are acceptable as replacements.

**LED (§2.8).** A single triple-colour LED reports state. On restart, green, red and blue light in sequence. During the OTAA join, green blinks once per Join Request; a successful join holds green solid for five seconds. After joining, each uplink blinks the LED once — **blue when an external sensor is connected, green when it is not** — so the colour is a quick check that the AS-01 is being seen. Each successful downlink blinks purple. In AT-command mode the red LED stays on until the node is power-cycled, the reset button is pressed, or `AT+CLPM=1` is sent; a permanently red LED on the bench is a console indicator, not a fault.

**The button (§2.9).** One button: pressing it resets the LHT52 and makes it join again. §2.2 calls it "the reset button" and §2.3 the "ACT button"; both names refer to this single control. No long-press, alarm-cancel or factory-reset gesture is documented — factory reset is `AT+FDR` or downlink `04 FE`.

**Activation order.** Fit the cells, register the OTAA keys (DevEUI, AppEUI/JoinEUI, AppKey) from the label in the server, then press the button once near a gateway: the first uplink is the FPort 5 status frame.

### Uplink payloads: FPort 2, 3, 4 and 5 with worked decodes

The LHT52 has four uplink ports that do not share a layout: **FPort 2** is the real-time reading, **FPort 5** device status, **FPort 3** a datalog record and **FPort 4** the DS18B20 ID. An 11-byte FPort 2 frame and an 11-byte FPort 3 frame have the same length and a different field order, so a decoder that keys on length alone will silently swap temperature and humidity on historic records.

### FPort 5 — device status (8 bytes: first uplink after join, then every 12 hours)

| Bytes | 1            | 2                | 1              | 1        | 2            |
| ----- | ------------ | ---------------- | -------------- | -------- | ------------ |
| Field | Sensor model | Firmware version | Frequency band | Sub-band | Battery (mV) |

Sensor model is `0x09` for the LHT52 and firmware `0x0100` means v1.0.0. Band codes: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3. Sub-band `0x00–0x08` is used only on CN470, AU915 and US915 and is `0x00` elsewhere. Battery is a 16-bit big-endian millivolt value: the manual's example `0x0B3A` = **2874 mV**. Request the frame at any time with downlink `23 01`.

### FPort 2 — real-time sensor value (11 bytes, then every 20 minutes by default)

| Bytes | 2           | 2        | 2                    | 1      | 4              |
| ----- | ----------- | -------- | -------------------- | ------ | -------------- |
| Field | Temperature | Humidity | External temperature | `EXT#` | Unix timestamp |

Worked example: `08 CD 02 20 7F FF 01 61 CD 4E DD`.

| Field                | Hex        | Decode                          | Result                   |
| -------------------- | ---------- | ------------------------------- | ------------------------ |
| Temperature          | `08CD`     | 2253 / 100                      | **22.53 °C**             |
| Humidity             | `0220`     | 544 / 10                        | **54.4 %RH**             |
| External temperature | `7FFF`     | no probe fitted (sentinel)      | —                        |
| `EXT#`               | `01`       | AS-01 DS18B20 temperature probe | probe type               |
| Unix time            | `61CD4EDD` | 1,641,752,797                   | 2022-01-12, 07:46:37 UTC |

Temperature and external temperature are **signed** 16-bit big-endian hundredths of a degree; the manual's negative example `F5C6` is `(0xF5C6 − 65536) / 100 = −26.18 °C`. Humidity is unsigned tenths of a percent. `EXT#` names the probe: `0x01` is the AS-01 temperature probe, and the example frame carries `7FFF` in the external word even though `EXT#` is set — show "no external probe value", not 327.67 °C, whenever that sentinel appears.

### FPort 3 — datalog record (11 bytes per entry, field order differs from FPort 2)

| Bytes | 2                    | 2        | 2           | 1      | 4              |
| ----- | -------------------- | -------- | ----------- | ------ | -------------- |
| Field | External temperature | Humidity | Temperature | `EXT#` | Unix timestamp |

This is the frame a poll returns. The first two words are swapped relative to FPort 2: **external temperature first, then humidity, then the built-in temperature**. Decode by FPort, not by byte count. Each entry is 11 bytes and the node packs as many as the data rate allows: in US915 the manual quotes DR0 = 1 entry, DR1 = 4, DR2 = 11 and DR3 = 22. If the window holds no record the node answers with **11 bytes of zero**, which a naive decoder renders as 0 °C — reject an all-zero frame.

### FPort 4 — DS18B20 ID (8 bytes, on request)

Request the 64-bit ROM code of the attached DS18B20 with downlink `23 02`. The manual's example reply is `28 86 63 B2 00 00 00 9F`: family code `28`, a 48-bit serial and the CRC byte. Record it next to the probe serial so two probes on one site can be told apart after a swap; the reading itself is still the temperature words on FPort 2.

### Datalog polling frame (downlink `31`)

The poll downlink is `31` + 4-byte start timestamp + 4-byte end timestamp + 1-byte interval (5–255 s). The manual's example `3161DE7C7061DE8A800A` asks for 2022-01-12 15:00:00 to 16:00:00 at a 10-second interval (`0x0A` = 10); the node then sends the stored records on FPort 3, one uplink per interval, until the window is exhausted.

Branch on FPort in the decoder and keep the raw hex in the server log: the two 11-byte frames differ only in field order, `7FFF` means no probe, and an empty poll is all zeros.

### Configuration: AT commands, downlink command set and the alarm window

Configuration is available over the USB Type-C console (through the AS-02 program converter) at **115200 baud**, or remotely through LoRaWAN downlinks. The default AT password is `123456`; the console times out after 5 minutes. The commands mix the shared DLWS-005 LoRaWAN set with LHT52-specific ones; the table lists the LHT52-specific commands from §3.1.

| Function                   | AT command            | Downlink                      | Notes                                                         |
| -------------------------- | --------------------- | ----------------------------- | ------------------------------------------------------------- |
| Uplink interval            | `AT+TDC=300000`       | `01 00 01 2C`                 | milliseconds; `00012C` = 300 s. Default `1200000` ms (20 min) |
| Reboot                     | `ATZ`                 | `04 FF`                       | reboot without wiping settings                                |
| Factory reset              | `AT+FDR`              | `04 FE`                       | restores defaults                                             |
| Confirmed uplink           | `AT+CFM=1`            | `05 01` / `05 00`             | default 0 (off)                                               |
| Sub-band                   | `AT+CHE=2`            | —                             | CN470 / US915 / AU915 only; 0–7, default 0                    |
| Alarm mode                 | `AT+WMOD=1`           | `A5 01` / `A5 00`             | **takes effect after ATZ**; default 0 (off)                   |
| Alarm check interval       | `AT+CITEMP=2`         | `A7 00 02`                    | minutes, default 1                                            |
| Alarm window               | `AT+ARTEMP=15,50`     | part of `AA …`                | default −40,125 °C                                            |
| Join mode                  | `AT+NJM=0`            | `20 00` / `20 01`             | ABP / OTAA; takes effect after ATZ; default 1 (OTAA)          |
| ADR                        | `AT+ADR=0`            | `22 00` / `22 01`             | default 1 (on)                                                |
| DR and TX power            | `AT+DR=1`, `AT+TXP=0` | `22 00 01 00`                 | only when ADR = 0                                             |
| Upload config / DS18B20 ID | `AT+CFG`              | `23 01` / `23 02`             | replies FPort 5 / FPort 4                                     |
| High-rate upload           | `AT+DWELL=1`          | `25 01`                       | AS923 / AU915; after ATZ; default 1                           |
| Rejoin interval            | `AT+RJTDC=10`         | `26 00 0A`                    | minutes, default 20                                           |
| Poll datalog               | —                     | `31 <start> <end> <interval>` | e.g. `3161DE7C7061DE8A800A`                                   |
| Offline re-join            | `AT+DDETECT=1,1440`   | `32 01 05A0`                  | flag + minutes; pre-v1.1 default `0,1440`, post-v1.1 `1,2880` |
| Alarm by downlink          | —                     | `AA 01 0002 000F 0032`        | mode 1, 2 min, 15–50 °C                                       |
| Password                   | `AT+PWORD=999999`     | none                          | max 9 digits; default `123456`                                |
| Console LED                | `AT+CLPM=1`           | —                             | clears the red AT-mode LED                                    |

**Setting the alarm window by downlink.** The manual's example is `AA 01 0002 000F 0032`: `AA` command, `01` = `AT+WMOD`, `0002` = `AT+CITEMP` minutes, `000F` = 15 °C, `0032` = 50 °C. The page prints it once with spaces and once run together (`AA010002000F0032`) and the §3.1 table adds a stray leading `0X`; send the 9-byte spaced form. `AT+WMOD=1` needs a reboot (`ATZ`) before it takes effect, and so does a downlink `A5 01`.

**Reading configuration back.** `AT+CFG` prints the keys (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`), the LoRaWAN timings, `AT+PWORD=123456`, `AT+EXT=1`, `AT+TDC=120000`, `AT+RJTDC=20`, `AT+DDETECT=0,1440`, `AT+WMOD=0`, `AT+CITEMP=1` and `AT+ARTEMP=-40,125`. Compare it with FPort 5 status to confirm the band and firmware loaded; `AT+PDTA=?` prints the stored-record count (174 in the example, 178 in §2.4.3).

**AT console wiring (§6.1).** With the AS-02 and a USB-TTL adapter: GND–GND, RXD–D+, TXD–A11; a DAP-Link uses the same three wires for firmware upload. Set the serial tool to 115200 baud, enter the password, then `ATZ`. Send `AT+CLPM=1` or power-cycle to return the LED to normal.

### Downloads and technical documents

| Resource                          | Link                                                                               |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| LHT52 documentation               | https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/lht52/ |
| Decoder repository                | https://github.com/dragino/dragino-end-node-decoder/tree/main/                     |
| Shared downlink command set       | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/  |
| Battery-life calculation          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                       |
| LoRaWAN OTA / image upgrade guide | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/    |
| Dragino downloads / firmware      | https://www.dragino.com/downloads/                                                 |

The LHT52 firmware is upgraded through the USB Type-C program converter (AS-02) with a DAP-Link adapter, not over the air; the band-specific image is chosen during the upgrade and is the only way to change region. The decoder is published in the dragino-end-node-decoder repository; open the LHT52 folder for the current firmware rather than copying a decoder from a forum post. The Dragino downloads portal carries the datasheet, photos and firmware.

### Frequently asked questions

**Why is there no reading after I fit the batteries?** The LHT52 does not start by itself. Insert two AAA LR03 cells, then press the reset button once (the manual also calls it ACT). It joins with the OTAA keys from the label and sends FPort 5 status first, then the first FPort 2 reading.

**What is the default uplink interval?** 20 minutes: `AT+TDC=120000` returns `1200000 OK`. Set a new period with `AT+TDC=<ms>` or downlink `01` plus a 4-byte millisecond value.

**Which FPort should my decoder read?** FPort 2 is the live reading, FPort 5 status, FPort 3 datalog records, FPort 4 the DS18B20 ID. Branch on FPort — the 11-byte FPort 2 and FPort 3 frames carry the same fields in a different order.

**Why does the external temperature read 327.67 °C?** `0x7FFF` is the "no external probe" sentinel. If `EXT#` is `0x01` but the word is `7FFF`, the AS-01 is not being read; check the Type-C connection and the `AT+EXT` setting.

**How do I poll the datalog?** Send `31` + start timestamp + end timestamp + interval (5–255 s), for example `3161DE7C7061DE8A800A`. Replies arrive on FPort 3 at the polled interval; an empty window returns 11 zero bytes.

**How many records are stored?** §2.4.3 says 178; the AT-command FAQ says `AT+PDTA=?` reports 174. Treat 178 as the design figure and read the actual count from the node.

**How do I turn on the temperature alarm?** Set `AT+ARTEMP=lo,hi`, `AT+CITEMP=<minutes>`, `AT+WMOD=1`, then reboot with `ATZ`; or send the 9-byte downlink `AA 01 0002 000F 0032` (2 min, 15–50 °C) and reboot. Alarm mode is off by default and draws more power, so the manual suggests lengthening `TDC`.

**What battery does it take?** Two AAA LR03 cells, user-supplied; the packing list contains only the sensor. Ordinary AAA cells give −10…50 °C, a special AAA such as the Energizer L92 gives −40…60 °C.

**Can I use it outdoors?** No — IP52 is an indoor rating (dripping water, not hosed water or driving rain), and the humidity range stops at 99 %RH with no condensation. The AS-01 is the only probe the manual describes; the AS-02 is the USB-C program converter, not a sensor.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LHT52 LoRaWAN temperature and humidity sensor is a LoRaWAN 1.0.3 **Class A** temperature and humidity sensor. It uplinks on its configured period and opens its receive windows only after a transmission, so every downlink-based change waits for the next uplink.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LHT52 LoRaWAN temperature and humidity sensor the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm (SX1262-class planning figure; the LHT52 manual prints no radio table); that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lht52-temp-hum`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LHT52 is shipped without batteries in the box: open the enclosure from below with a fingernail in the seam, fit two AAA LR03 cells observing polarity, then press the reset button; §2.3 calls the same button the ACT button.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

LHT52 uses FPort 5 for device status, FPort 2 for the 11-byte real-time sensor value, FPort 3 for each 11-byte datalog record and FPort 4 for the 8-byte DS18B20 ID. The decoder must branch on FPort and length because the same 11 bytes mean different fields on FPort 2 and FPort 3. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default period for each uplink is 20 minutes (`AT+TDC=120000`, i.e. 1,200,000 ms, printed as 1200000 OK by `AT+TDC=?`). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The LHT52 publishes only two current numbers: 5 µA idle (6 µA with an AS-01) and 110 mA maximum while transmitting. At the default 20-minute interval there are `24 × 3 = 72` uplinks per day. If each uplink occupies the radio for one second at 110 mA, the transmit charge is `72 × 1 s × 110 mA = 7,920 mA·s = 2.2 mAh/day`. The idle term at 5 µA over 24 h is `0.005 mA × 24 h = 0.12 mAh/day`, and at 6 µA with the AS-01 it is 0.144 mAh/day. So, in this simple model, the radio costs about eighteen times the sleep current. A 1,000 mAh-equivalent AAA pair then gives roughly `1000 / 2.3 ≈ 435 days` before self-discharge, temperature and join overheads are counted — which is the order of magnitude behind Dragino's "several years". Double the interval to 40 minutes and the radio term halves (1.1 mAh/day), taking the model to roughly `1000 / 1.24 ≈ 800 days`. These are illustrative arithmetic on two datasheet numbers, not a measured discharge curve: run the Dragino battery calculator for the manufacturer's load model, and remember that a real uplink's airtime at US915 DR0 is far longer than one second.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm (SX1262-class planning figure; the LHT52 manual prints no radio table) maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The LHT52 manual publishes no radio table. The +22 dBm and −139 dBm numbers used here are the SX1262-class figures Dragino prints for the rest of this sensor generation; substitute the value in the current datasheet if it differs. The real link also depends on the antenna inside the IP52 housing and the data rate the server chooses. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The LHT52 spends almost all of its life at 5 µA (6 µA with an AS-01 probe fitted) and draws up to 110 mA only while transmitting. The idle term — not the radio — is what makes a pair of AAA cells last "several years": a 1,200 mAh-class AAA pack divided by 5 µA is the arithmetic ceiling, and the real number is set by cell chemistry, temperature and how often the node joins or retries.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The strongest battery levers in the LHT52 are `AT+TDC` (the periodic interval), the alarm mode (`AT+WMOD`, `AT+CITEMP`), the confirmed-uplink flag `AT+CFM`, the re-join behaviour (`AT+DDETECT`, `AT+RJTDC`) and the data rate chosen by ADR. Alarm mode is described as increasing power consumption, and the manual recommends lengthening the normal uplink time when it is enabled. Cold AAA cells lose capacity quickly below 0 °C; the −40…60 °C rating depends on a special cell such as the Energizer L92, and even then the capacity at −40 °C is a fraction of the datasheet figure. Use fresh, reputable AAA LR03 cells and replace both at the same time.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                                         |
| ----------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                                    |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                                      |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 (real-time sensor value), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                                      |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                           |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                                      |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                           |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                                       |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                                  |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                                         |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                                     |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LHT52 LoRaWAN temperature and humidity sensor; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The LHT52 uses **2× AAA LR03 (1.5 V)** cells that the user fits and replaces; the packing list ships the sensor only. Observe the polarity printed in the holder, use the same brand and freshness in both positions, and dispose of spent alkaline cells at a local collection point. Ordinary AAA cells support −10…50 °C; a special AAA such as the Energizer L92 supports −40…60 °C. Do not attempt to power the unit from a bench supply through the probe socket, and do not fit rechargeable cells of a different voltage without confirming the supply range with Dragino.

### Deployment scenarios

#### Cold-room door monitoring with an AS-01 probe

Mount the LHT52 body on the door frame outside the sealed volume and pass the AS-01 cable into the cold space, so the body stays within −10…50 °C while the probe measures the stored temperature. Register it as OTAA Class A, keep the 20-minute interval, and read the third temperature word on FPort 2 with `EXT# = 0x01`. **Verify:** the external word is not `7FFF`, the probe tracks a handheld reference within ±0.5 °C over −10…85 °C, and the humidity stays below 99 %RH without condensation.

#### Food-service cold chain with alarm mode

With the LHT52 in a chiller or display cabinet, set `AT+ARTEMP=2,8`, `AT+CITEMP=2` and `AT+WMOD=1`, reboot, and lengthen `TDC` from 20 minutes to an hour as the manual recommends. Route the alarm flag to a real alert in the dashboard rather than leaving it in the message log. **Verify:** crossing the threshold produces an uplink within the check interval and the FPort 5 battery reading is still well above 2.1 V after a week.

#### Historic backfill after a network outage

Leave the datalog running at the default interval. When a gateway or server outage is repaired, poll the missing window with `31 <start> <end> <interval>` and treat an all-zero reply as "no records", not as 0 °C. **Verify:** a polled record matches the live reading at the same timestamp, the FPort 3 field order is decoded correctly (external temperature first), and the poll stops when the window is exhausted.

#### Building-automation temperature point for HVAC

Install the LHT52 on an interior wall away from sunlight, doors and air outlets, at 1.5 m. Treat the integration as pushed uplinks rather than a polled dashboard value; there is no downlink-polled real-time reading other than the datalog. **Verify:** the interval in the server matches `AT+TDC` and the decode matches a reference thermometer.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LHT52 LoRaWAN temperature and humidity sensor. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                                                |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No uplink after fitting AAA cells            | Batteries inserted but the reset button never pressed; dead cells; reversed polarity     | Press the reset button once; check cell voltage and orientation; replace with fresh AAA LR03                                                                                                                                                                                       |
| Join requests seen, no Join Accept           | DevEUI / AppEUI / AppKey typo, or wrong band suffix ordered                              | Re-enter the label keys; confirm the band suffix and the FPort 5 band byte                                                                                                                                                                                                         |
| No payload after a successful join           | Decoder subscribed to the wrong FPort, or the first FPort 2 reading not yet sent         | Confirm FPort 5 was received, then wait for the next FPort 2 frame; attach the LHT52 decoder                                                                                                                                                                                       |
| External temperature reads 327.67 °C         | `0x7FFF` sentinel — no probe seen, or the AS-01 is not seated                            | Reseat the USB Type-C plug; check `AT+EXT`; confirm via `AT+CFG`; request the DS18B20 ID with downlink `23 02`                                                                                                                                                                     |
| Datalog poll returns all zeros               | The requested window has no records, or timestamps are in the wrong units                | Widen the window; confirm Unix seconds; remember the empty reply is 11 zero bytes                                                                                                                                                                                                  |
| Datalog count lower than expected            | Manual prints 178 in §2.4.3 and 174 in the AT FAQ                                        | Read `AT+PDTA=?` for the actual count; treat the difference as a documentation issue                                                                                                                                                                                               |
| Alarm mode never triggers                    | `AT+WMOD=1` set but node not rebooted; or thresholds wrong                               | Send `ATZ` after enabling; check `AT+ARTEMP`; confirm `AT+WMOD=?` returns 1                                                                                                                                                                                                        |
| Battery drains quickly                       | Short `TDC`, alarm mode enabled, frequent joins, cold AAA cells                          | Restore `TDC=1200000`; lengthen `TDC` with alarm; check the re-join settings (`AT+DDETECT`, `AT+RJTDC`)                                                                                                                                                                            |
| Red LED permanently on                       | AT-command console mode, not a fault                                                     | Power cycle, press the button, or send `AT+CLPM=1`                                                                                                                                                                                                                                 |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                               |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2 (real-time sensor value), with status on 5; attach the product decoder; request status with downlink `23 01`, which returns the 8-byte FPort 5 frame; the LHT52 sensor model byte is `0x09` and the battery field is in millivolts |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                              |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                 |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                    |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                           |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                  |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                      |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                 |

### References and validation

This page was written from the Dragino Documentation Center article **LHT52** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/lht52/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LHT52 LoRaWAN temperature and humidity sensor was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the LHT52 manual.** These are printed inconsistencies, not trader opinions; where they affect a setting, the safer reading is given.

* **Datalog depth.** §2.4.3 says the LHT52 saves **178** sets of history data; §6.2 says `AT+PDTA=?` reports **174**. Read the actual count from the node.
* **Default interval printed two ways.** `AT+TDC=?` returns `1200000 OK` (milliseconds) while `AT+CFG` prints `AT+TDC=120000`. Both are the 20-minute default, but a script that parses the second form as milliseconds is wrong by a factor of 1000.
* **FPort 3 field order differs from FPort 2.** FPort 2 is Temperature, Humidity, External Temperature, `EXT#`, timestamp; FPort 3 is External Temperature, Humidity, Temperature, `EXT#`, timestamp. Same 11-byte length.
* **Band list.** §1.2 features list seven bands and omit IN865; §7.1 order information lists eight including IN865; the FPort 5 band map adds KZ865, RU864 and AS923-1/2/3.
* **Deferred setting.** §3.1 says `AT+WMOD=1` (and `AT+NJM=0`, `AT+DWELL=1`) "takes effect after ATZ"; a downlink that changes them needs the node rebooted before the new mode runs.
* **Alarm downlink formatting.** Printed as `AA 01 0002 000F 0032` in the text and `AA010002000F0032` elsewhere, and the §3.1 table shows an extra leading `0X`; the 9-byte form is the one to send.
* **`AT+DWELL` wording.** The §3.1 table describes value 1 as "close" in the downlink column and "high rate upload" in the function column, while the default is 1; read the linked shared command page before changing it.
* **Button name.** §2.2 says "press the reset button to activate"; §2.3 says "Use ACT button to activate". It is the same single button.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
