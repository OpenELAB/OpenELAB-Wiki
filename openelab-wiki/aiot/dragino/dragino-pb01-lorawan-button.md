---
description: >-
  Dragino PB01 LoRaWAN push button guide: PB01-LW white and PB01-LR red panic
  button, FPort 2 sensor values, FPort 5 device status, FPort 3 datalog, AT
  commands, downlinks, buzzer, AS-02 wiring, battery
keywords:
  - Dragino PB01
  - PB01 LoRaWAN push button
  - PB01-LW PB01-LR
  - PB01 panic button
  - PB01 payload decoder
  - PB01 FPort 2 FPort 5 FPort 3
  - PB01 datalog
  - PB01 AT commands
  - PB01 downlink commands
  - PB01 temperature humidity
  - PB01 battery replacement
  - PB01 buzzer AT+SOUND
  - PB01 AT+STIME button press time
  - PB01 AS-02 program converter
  - PB01 firmware update TremoProgrammer
  - PB01 troubleshooting
  - Dragino PB01 price EU868
---

# Dragino PB01-LW / PB01-LR LoRaWAN Push Button: Payload, Datalog, AT Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the **PB01** LoRaWAN push button, sold as `PB01-LW-XX` (white button) and `PB01-LR-XX` (red panic button), XXX = the band. It is the single-button 2 x AAA device with a built-in temperature/humidity sensor, a buzzer and three uplink ports (FPort 5 status, FPort 2 values, FPort 3 datalog). It is **not** the PB05-L five-button panel and not the LHT65N temperature logger — although a re-flashed PB01 can act as a firmware programmer for LHT65N nodes (§6.6). AT commands need the optional **AS-02** USB Type-C converter at 9600 baud; the case has no screws and opens from the bottom.
{% endhint %}

### What Dragino PB01 LoRaWAN push button is — and what it is not

The PB01 is a **LoRaWAN push button**: a wall-mountable box with one large button on the front, 2 x AAA LR03 cells inside, a built-in temperature and humidity sensor, a small buzzer and an LED. Dragino ships it in a white case (`PB01-LW-XX`) and in a red case (`PB01-LR-XX`) that the retailers list as a panic button; the radio, firmware and payload are identical. It speaks LoRaWAN 1.0.3 Class A, joins by OTAA, is rated IP52, and changes settings either over a UART console through the optional AS-02 USB Type-C converter or by LoRaWAN downlink.

**What it reports.** The PB01 uses three uplink ports. **FPort 5** is a 7-byte device-status frame — sensor model `0x35`, a two-byte firmware version, the frequency band code, the sub-band and a battery voltage in millivolts — that the node sends as its **first uplink after joining** and that you can request again with downlink `0x2601`. **FPort 2** is the 8-byte real-time frame: a two-byte battery voltage, one byte holding the `Sound_ACK` and `Sound_key` flags, one alarm byte, a signed two-byte temperature in 0.1 °C and an unsigned two-byte humidity in 0.1 %RH. It is sent every **20 minutes** by default. **FPort 3** carries the datalog: 11-byte records of temperature, humidity, a third 0.1-scaled value, an alarm/ack flag and a 32-bit Unix timestamp, returned only when the server polls with downlink `0x31`.

**Configuration.** The documented commands cover the uplink interval (`AT+TDC`, downlink `01`), reboot and factory reset (`ATZ`, `04FF`; `AT+FDR`, `04FE`), confirmed uplinks (`AT+CFM`, `05`), join mode (`AT+NJM`, `20`), retransmissions (`AT+RPL`, `21`), ADR/DR/TXP (`22`), the re-join timer (`AT+RJTDC`, `26`), the datalog poll (`31`) and a "no downlink for N minutes, then re-join" watchdog (`AT+DDETECT`, `32`). PB01-only commands set the password (`AT+PWORD`), the button and ACK tones (`AT+SOUND`, `A1`), the hold time that guards against accidental presses (`AT+STIME`, `A2`) and the buzzer music type (`AT+OPTION`, `A3`).

**What it is not.** It is not the **PB05-L**, the five-button LoRaWAN panel with its own layout, payload and `E2` extension cable, and it is not a door sensor: the alarm bit is set by a human pressing the button, not by a magnet. It has no temperature probe port, no external sensor input, no relay output and no solar `-LS` variant. The buzzer is a local annunciator, not a siren, and the manual makes no claim that the button is a certified emergency call point. §6.6 also documents using a re-flashed PB01 as a **firmware programmer for LHT65N series nodes** — a bench tool, not a normal operating mode.

### Variant, probe and order-code matrix

One radio, two button colours, eight bands, and an optional converter for the AT console.

| Item               | Order code                                             | Notes                                                        |
| ------------------ | ------------------------------------------------------ | ------------------------------------------------------------ |
| PB01, white button | `PB01-LW-XX`                                           | §7.1; the workbook's `PB01-LW-EU868` rows                    |
| PB01, red button   | `PB01-LR-XX`                                           | §7.1; listed by EXP-Tech and IoT-Shop as a panic button      |
| Bands              | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 | §7.1 order list (eight); §1.2 features list omits IN865      |
| AS-02 converter    | `AS-02`                                                | optional USB Type-C access to the AT console (§5)            |
| PB05-L             | `PB05-L-EU868` etc.                                    | different product — five buttons, own payload; excluded here |
| Datalog store      | 178 sets, 11 bytes each                                | §2.4.3                                                       |

`XX` is the default frequency band and the band is a **firmware** property: §6.4 says the only way to change region is to flash the image for the required band (`eu868.bin`, `us915.bin`, …). The white and red buttons are the same board in a different colour of case; nothing in the manual suggests a different firmware, payload or button behaviour for `PB01-LR`. The manual calls the button "alarm button" throughout, which is why the red version sells as a panic button.

Two accessories and one special mode matter for ordering. The **AS-02** USB Type-C converter is what makes the `AT` console reachable without soldering to the programming pads, and the workbook shows it listed by two of the three retailers. The **PB01-as-programmer** path in §6.6 is only for firms that need to flash LHT65N firmware with a Dragino tool: it needs a special LHT65N image from Dragino, TremoProgrammer and a data cable, and the PB01 forgets its own job until the LHT65N image is replaced. Everything else in the ordering table is the button itself and the band suffix.

### Official specifications

| Parameter             | Official figure                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Protocol              | LoRaWAN v1.0.3, Class A, OTAA (ABP supported, not recommended)                                           |
| Bands                 | CN470, EU433, KR920, US915, EU868, AS923, AU915 (§1.2); §7.1 adds IN865                                  |
| Button                | 1 x push button, white (`PB01-LW`) or red (`PB01-LR`)                                                    |
| Sensors               | built-in temperature and humidity (the decoder names them `TempC_SHT41` / `Hum_SHT41`)                   |
| Temperature           | 0.01 °C resolution, ±0.2 °C typ., drift < 0.03 °C/year                                                   |
| Humidity              | 0.01 %RH resolution, ±1.8 %RH typ., drift < 0.2 %RH/year, 0–99.0 %RH no dew                              |
| Indicator             | single LED (green / blue / red), plus a buzzer with five music types                                     |
| Power                 | 2 x AAA LR03, replaceable; idle 5 µA, transmit max 110 mA (§1.4)                                         |
| Low-battery threshold | 2.1 V (§4.1)                                                                                             |
| Operating temperature | −10…50 °C with a standard AAA cell, −40…60 °C with a special AAA cell such as Energizer L92 (§1.5, §6.5) |
| Ingress               | IP52                                                                                                     |
| Uplink interval       | 20 min default (`AT+TDC=1200000`)                                                                        |
| Uplinks               | FPort 5 status 7 bytes; FPort 2 values 8 bytes; FPort 3 datalog 11 bytes/entry, 178 entries max          |
| Configuration         | AT commands at 9600 baud, password 123456, 5-minute session timeout; LoRaWAN downlinks                   |
| Firmware              | bootloader + work program, TremoProgrammer at 921600 baud, boot pin `D-`                                 |
| Order code            | `PB01-LW-XX` / `PB01-LR-XX`, XX = band                                                                   |

The manual does **not** print an RF output power or a receiver sensitivity for the PB01. The +22 dBm / −139 dBm figures used in the worked link-budget example on this page are the standard SX1262 figures Dragino quotes on the sibling DLWS-005 manuals; treat them as a family planning value, not a figure from this document. The manual also gives no IP rating for the battery compartment alone, no battery-life in years (it refers you to the Dragino battery analyzer instead) and no uplink-count estimate — "several years" in §1.1 is qualified by "depends on the frequency of data transmission".

### Specifications the manual does not publish

Several things a buyer or integrator would want are simply absent. The manual does not state the radio chipset, the transmit power, the receiver sensitivity or the antenna gain. It does not publish a battery-life figure in years or in uplinks; §4.2 sends you to the Dragino battery calculator spreadsheet with a choice of product model, uplink interval and working mode. It does not say how many datalog records the node keeps before it overwrites — §2.4.3 says only that the PB01 "will save 178 sets of historical data". It does not document what the third 0.1-scaled value in each FPort 3 record is, although the decoder carries it as `cc`; the FPort 2 frame has no third field, so the datalog evidently stores something the real-time frame does not print. There is no published current consumption for the buzzer, for the LED or for the button-press uplink, no MTBF, no certification list beyond the FCC warning in §11, and no statement of what happens to the 178 stored records on a factory reset or a firmware update.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook lists the PB01 in white and red, plus the AS-02 converter; prices are snapshots and the VAT treatment differs by retailer (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer                       | Listing                                                | Price                          | What it is                                                       |
| ------------------------------ | ------------------------------------------------------ | ------------------------------ | ---------------------------------------------------------------- |
| IoT-Shop                       | "Dragino PB01-L LoRaWAN Smart Button" (no SKU printed) | €26.06                         | the button, presumably white; SKU not stated                     |
| EXP-Tech                       | `PB01-LR-EU868`                                        | €23.00 excl.                   | red panic-button version                                         |
| EXP-Tech                       | `PB01-LW-EU868`                                        | €23.00 excl.                   | white-button version                                             |
| Antratek                       | `PB01-LW-EU868`                                        | €35.64 incl. / €29.95 excl.    | white-button version                                             |
| Antratek                       | `AS-02`                                                | €9.46 incl. / €7.95 excl.      | USB Type-C program converter (accessory)                         |
| IoT-Shop                       | `DG-AS-02`                                             | €4.64                          | the same accessory, listed as a program converter for LHT52/PB01 |
| IoT-Shop / Antratek / EXP-Tech | PB05-L                                                 | €28.44 / €47.54 incl. / €26.60 | five-button panel — different product, excluded                  |

Two things stand out. First, EXP-Tech prices the white `PB01-LW-EU868` at exactly the same €23.00 as the red `PB01-LR-EU868`, while Antratek's white listing is €29.95 excluding VAT — a 30 % gap for what the manual describes as the same board in a different colour. Second, the IoT-Shop row "PB01-L" carries no order code, so it cannot be matched to `PB01-LW` or `PB01-LR` with certainty; treat the colour as unconfirmed. The AS-02 converter is listed separately at every retailer that stocks it, and no workbook row covers spare batteries, a wall bracket or the E2 cable.

### The official illustrations: what each figure shows

![Dragino PB01 LoRaWAN push button](https://wiki.dragino.com/assets/images/image-20240705094013-3-385d8992d6b651bd907853d802445ce4.png)

_The PB01: a wall-mountable single-button LoRaWAN transmitter with a built-in temperature/humidity sensor, a buzzer and one LED. Source: Dragino PB01 §1.1._

![PB01 battery compartment with two AAA LR03 cells](https://wiki.dragino.com/assets/images/image-20220621093835-2-bac15c52555dafa72df126a39f36fb00.png)

_Turning the PB01 on: open the enclosure from the bottom and insert 2 x AAA LR03 cells — there are no screws. Source: Dragino PB01 §2.2._

![PB01 network diagram: node, gateway, The Things Stack Cloud](https://wiki.dragino.com/assets/images/pb01-ttn-4b366c99b2b8aba0779366308bdaa9e6.jpg)

_How the PB01 communicates end to end: LoRaWAN uplinks to a gateway, on to The Things Stack Cloud, and downlinks on the same path. Source: Dragino PB01 §2.3._

![PB01 registration sticker with DevEUI, AppEUI and AppKey](https://wiki.dragino.com/assets/images/image-20230426083617-1-2d08515ad171ffeaa78fda6161717b08.png)

_The registration information printed on the sticker inside the cardboard package: DevEUI, AppEUI and AppKey, needed for OTAA. Source: Dragino PB01 §2.3._

![Activating the PB01 with a long press of the ACT button](https://wiki.dragino.com/assets/images/image-20240507143104-5-6736942a2d35dd6c9a1399546a757c88.png)

_Activating the node: long-press the ACT button and the PB01 joins The Things Stack and starts uplinking. Source: Dragino PB01 §2.3.1.3._

![PB01 FPort 5 device status decoded in The Things Stack](https://wiki.dragino.com/assets/images/image-20240507152130-12-93463cde6217c739a5c7f47f8d04566d.png)

_The device-status uplink on FPort 5 as The Things Stack decodes it: sensor model, firmware version, band, sub-band and battery. Source: Dragino PB01 §2.4.1._

![PB01 FPort 2 real-time sensor values decoded in The Things Stack](https://wiki.dragino.com/assets/images/image-20240507150155-11-96fca6ec669cd7c295f0c0a5fa4394c1.png)

_The FPort 2 real-time frame decoded: battery voltage, the two sound flags, the alarm bit, temperature and humidity. Source: Dragino PB01 §2.4.2._

![PB01 FPort 3 datalog entries decoded in The Things Stack](https://wiki.dragino.com/assets/images/image-20240510144912-1-2a1e61babc4e28700fdbb2d6f8f7ad84.png)

_A datalog reply on FPort 3: each 11-byte record carries temperature, humidity, a third scaled value, a flag and a Unix timestamp. Source: Dragino PB01 §2.4.3._

![PB01 ACT button](https://wiki.dragino.com/assets/images/image-20240510161626-17-09463d7abbc9d3f369ce8962edc2c813.png)

_The ACT button: a long press resets the node and makes it rejoin the network. Source: Dragino PB01 §2.8._

![PB01 alarm button](https://wiki.dragino.com/assets/images/image-20240705095149-5-0b2cc432307f61b4147ea02f826edcda.png)

_The alarm button (the front push button, red on PB01-LR): a press sends an uplink immediately with the alarm flag set to TRUE. Source: Dragino PB01 §2.8._

![AS-02 USB Type-C program converter for the PB01](https://wiki.dragino.com/assets/images/image-20220621141724-3-eb8410feb3b5368541f69e09a279a480.png)

_The optional AS-02 USB Type-C converter, which exposes the PB01 AT console when paired with a USB-TTL adapter. Source: Dragino PB01 §5._

![PB01 AT console wiring through the AS-02 converter](https://wiki.dragino.com/assets/images/image-20240511085914-1-accef47b2c8f3271a3b3abe9bf473a54.png)

_Connecting a USB-to-TTL adapter through the AS-02: GND to GND, RXD to D+, TXD to A11, then 9600 baud and password 123456. Source: Dragino PB01 §6.1._

![Flashing LHT65N firmware onto a PB01 with TremoProgrammer](https://wiki.dragino.com/assets/images/1768287561692-781-dbcf0eaa692bc431c5d79f2600f25011.png)

_§6.6: a PB01 loaded with a special LHT65N image can program LHT65N nodes over a data cable, using TremoProgrammer at 921600 baud. Source: Dragino PB01 §6.6._

### Package contents, packing and the ACT button

§8 lists one item: **PB01 LoRaWAN Push Button x 1**. No battery, no screw, no bracket, no USB-TTL adapter and no AS-02 converter is named in the packing list — cells of the specified AAA LR03 size must be bought separately, and the AT console needs the optional AS-02.

Mechanically the case has **no screws**: §4.1 says to open the battery cover with a nail, and §2.2 says the enclosure opens "from the bottom". Insert **2 x AAA LR03** batteries and the device powers on; the manual's three-step sequence is open the enclosure, fit the cells, then long-press the ACT button to re-join.

There are two gestures. The **ACT button** is a long press: it resets the node and rejoins the network (§2.8), and the same press activates the node for the first time after registration (§2.3.1.3). The **alarm button** — the big front button — sends an uplink immediately with the alarm bit set to TRUE. The LED reports state (§2.9): holding ACT lights it green, green flashing means restart, a blue flash is a network-access request and a solid green for 5 s means the join succeeded; during OTAA each join request blinks green once; after joining, each uplink blinks blue or green; and after an alarm press the LED **flashes red until the platform acknowledges**, then stays blue for 5 s. The buzzer (§2.10) emits a button tone after the alarm press and an ACK tone when a downlink acknowledgement arrives — both can be switched off with `AT+SOUND`.

### Uplink payload: bytes, sentinels and worked decodes

Three ports, three different layouts (§2.4). The FPort 5 status frame is 7 bytes:

| Byte | Field            | Encoding                                                                                                                      |
| ---- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 0    | Sensor model     | `0x35` = PB01                                                                                                                 |
| 1–2  | Firmware version | `0x0100` = v1.0.0                                                                                                             |
| 3    | Frequency band   | `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/-2/-3 |
| 4    | Sub-band         | `0x00`–`0x08` for CN470/AU915/US915, otherwise `0x00`; `0xFF` means none                                                      |
| 5–6  | Battery          | big-endian millivolts, `0x0CDE` = 3294 mV                                                                                     |

The FPort 2 real-time frame is 8 bytes:

| Byte | Field                       | Encoding                                                                |
| ---- | --------------------------- | ----------------------------------------------------------------------- |
| 0–1  | Battery                     | big-endian millivolts, `0x0CEA` = 3306 mV, `0x0D08` = 3336 mV           |
| 2    | `Sound_ACK` and `Sound_key` | bit 1 = ACK sound, bit 0 = key sound per §2.4.2; the decoder swaps them |
| 3    | `Alarm`                     | bit 0; `0x01` = TRUE, `0x00` = FALSE                                    |
| 4–5  | Temperature                 | signed big-endian, ÷10 °C; `0x0111` = 27.3 °C, `0xFF0D` = −24.3 °C      |
| 6–7  | Humidity                    | unsigned big-endian, ÷10 %RH; `0x02A8` = 68.0 %                         |

The manual's worked frame is `0C EA 03 01 01 11 02 A8`: 3306 mV, both sounds open (`0x03` → ACK bit 1, key bit 1), alarm TRUE, 27.3 °C, 68.0 %RH. For `0xFF0D` the high bit set means a negative number, so `(0xFF0D − 65536) / 10 = −24.3 °C`.

**FPort 3, the datalog.** Each record is **11 bytes** — temperature (2), humidity (2), a third ÷10 value (2), an alarm/`PNACKMD` flag (1, bit 0) and a 4-byte Unix timestamp — and a poll returns as many whole records as the current data rate allows: US915 DR0 one record (11 bytes), DR1 four records (44 bytes), and the table in §2.4.3 claims 11 records at DR2 and 22 at DR3. If nothing was logged in the polled window the node returns **11 bytes of zeros**. The poll itself is downlink `0x31` + start timestamp + end timestamp + interval in seconds: `3161DE7C7061DE8A800A` asks for 2022-01-12 15:00:00 to 16:00:00 at 10 s intervals, and the manual's §2.7.4 example uses `5FC5F350`–`5FC60160` with a 5-second interval (allowed range 5–255 s).

**Decoder behaviour.** The published `PB01_decoder.txt` switches on the port: FPort 2 requires exactly 8 bytes (`Invalid payload length` otherwise), FPort 3 requires a length that is a multiple of 11 (`Invalid datalog format`), and FPort 5 reports `SENSOR_MODEL` as `PB01-L` when byte 0 is `0x35`. It then assembles the firmware as `major.minor.patch` from the two version bytes, maps the band code through a table wider than §2.4.1's (it adds `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869, `0x0F` AS923\_4), treats sub-band `0xFF` as `NULL`, and returns the datalog array with each record's timestamp rendered in local time by the JavaScript `Date` object.

### Configuration: AT commands and downlinks

Configuration is either AT commands over the AS-02 converter (§6.1) or LoRaWAN downlinks (§3.1). The general commands are shared with every Dragino node on the DLWS-005 stack; the PB01-specific ones are the sound, movement-time and music commands.

| Task                  | AT command                        | LoRaWAN downlink              |
| --------------------- | --------------------------------- | ----------------------------- |
| Uplink interval       | `AT+TDC=300000` (ms)              | `01 00012C` (seconds)         |
| Reboot / rejoin       | `ATZ`                             | `04 FF`                       |
| Factory reset         | `AT+FDR`                          | `04 FE`                       |
| Confirmed uplinks     | `AT+CFM=1,7,1`                    | `05 01 07 01`                 |
| Join mode             | `AT+NJM=1` (OTAA)                 | `20 01`                       |
| Retransmissions       | `AT+RPL=1`                        | `21 01`                       |
| ADR, DR, TXP          | `AT+ADR=0`, `AT+DR=1`, `AT+TXP=1` | `22 00 01 01`                 |
| Re-join timer         | `AT+RJTDC=10` (min)               | `26 000A`                     |
| Datalog poll          | —                                 | `31 <start> <end> <interval>` |
| Downlink watchdog     | `AT+DDETECT=1,1440,2880`          | `32 01 05A0`                  |
| Password              | `AT+PWORD=999999999`              | none                          |
| Button / ACK sound    | `AT+SOUND=0,1`                    | `A1 00 01`                    |
| Press-hold time       | `AT+STIME=1000` (ms)              | `A2 03E8`                     |
| Buzzer music          | `AT+OPTION=1`                     | `A3 01`                       |
| Device status request | —                                 | `26 01`                       |

**Units differ between the two paths.** `AT+TDC` takes **milliseconds** (default 1200000, i.e. 20 minutes) while the `0x01` downlink is `01` + three bytes of **seconds**; the manual's `0100012C` is 300 s and its `AT+TDC=300000` example is the same 300 s. Confirmed mode `AT+CFM` defaults to `0,7,0` — off, seven retries, counter increment off — and `AT+CFM=1,7,1` or `05010701` turns on confirmed uplinks with seven retries and a frame-counter increment per retry.

**Datalog needs two switches.** §2.7.2 requires `SYNCMOD=1` (the default, per the `AT+CFG` dump in §6.2) so the node can request time from the server with `DeviceTimeReq`, and `PNACKMD=1` to enable the store — the same dump prints `AT+PNACKMD=0`, so the feature ships **off**. If no time answer arrives the node falls back to its internal clock and asks again after `AT+SYNCTDC` (default 10 days). The datalog logic is a store-and-forward: each uplink is sent confirmed, a missing ACK marks the record none-ack rather than retransmitting it, and after the next ACK the node re-sends the marked records at 10-second intervals.

**The AT console.** Connect the AS-02 to a USB-TTL adapter (GND–GND, RXD–`D+`, TXD–`A11`), set the terminal to **9600 baud**, and enter the password `123456`. AT commands are disabled until then and the session closes after five minutes. `AT+CFG` prints the whole configuration, including `AT+TDC=1200000`, `AT+PPORT`-style port setting `AT+PORT=2`, `AT+PWORD=123456`, `AT+SOUND=0,0`, `AT+OPTION=3` and `AT+STIME=0`. From the factory the node answers `AT+ADR=1`, `AT+NJM=1`, `AT+CLASS=A`, `AT+CFM=0,7,0`, `AT+RJTDC=20` and `AT+DDETECT=1,1440,2880`.

**Region and firmware.** There is no AT command for the frequency band: §6.4 says to flash the image for the required band (`eu868.bin`, `us915.bin`, …). With a working bootloader the update is DraginoSensorManagerUtility over the same UART; without one, TremoProgrammer at 921600 baud writes the bootloader `LoRa_OTA_Bootloder_v1.3.bin` to `0x08000000` and then the work image, with the boot pin `D-` pulled high and released after burning. §6.6 uses the same route to load a special LHT65N image so the PB01 can flash LHT65N nodes over a data cable.

### Downloads and technical documents

| Resource                                        | Link                                                                                                                            |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Decoder repository (folder `PB01`)              | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                                                  |
| Current PB01 manual                             | https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/pb01/                                                   |
| PB01 firmware, bootloader and datasheets (§6.3) | https://www.dropbox.com/scl/fo/y7pvm58wcr8319d5o4ujr/APZtqlbzRCNBHoPWTmmMMWs?rlkey=wfh93x2dhcev3ydn0846rinf0\&st=kdp6lg7t\&dl=0 |
| TremoProgrammer utility (§6.3.2)                | https://www.dropbox.com/scl/fo/gk1rb5pnnjw4kv5m5cs0z/h?rlkey=906ouvgbvif721f9bj795vfrh\&dl=0                                    |
| Dragino battery analyzer (§4.2)                 | https://www.dropbox.com/sh/sxrgszkac4ips0q/AAA4XjBI3HAHNpdbU3ALN1j0a/Battery%20Document/Battery\_Analyze?dl=0                   |
| AT command and downlink reference (DLWS-005)    | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/                                               |
| OTA / image update guide                        | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/                                                 |
| Battery life calculation                        | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                                                                    |
| Dragino support                                 | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                                                            |

The manual's decoder section (§2.4.4) sends you to the repository root, so open the `PB01` folder for `PB01_decoder.txt`; a separate `PB05` folder exists for the five-button panel and is not interchangeable.

### Frequently asked questions

**How do I turn on and join the PB01?** Open the enclosure from the bottom, insert **2 x AAA LR03** cells (§2.2), register the node on the server with the DevEUI, AppEUI and AppKey from the sticker in the package, then **long-press the ACT button** (§2.3.1.3). A solid green light for 5 seconds means the join succeeded.

**Which port carries what?** FPort 5 = device status (first uplink after joining, also requestable with downlink `0x2601`); FPort 2 = the 8-byte real-time frame every 20 minutes; FPort 3 = datalog replies only. See §2.4.

**What is the default uplink interval and how do I change it?** 20 minutes (`AT+TDC=1200000`, §3.1). Change it with `AT+TDC=<ms>` or downlink `01` + three bytes of seconds — remember the AT command is in milliseconds and the downlink in seconds.

**How do I use the datalog?** Ensure `SYNCMOD=1` and set `PNACKMD=1` (§2.7.2); the node then stores each sample (178 sets) and can be polled with downlink `0x31` + start + end + interval (§2.7.4). The reply arrives on FPort 3 in 11-byte records. Remember the factory `AT+CFG` dump shows `PNACKMD=0`, so it ships off.

**What does the alarm button do?** A press sends an uplink immediately with `Alarm = TRUE` (§2.8); the LED flashes red until the platform acknowledges. `AT+STIME` sets the hold time (0–1000 ms) that must be exceeded to prevent accidental presses.

**How do I silence the buzzer?** `AT+SOUND=0,0` (or downlink `A10000`) turns both the button tone and the ACK tone off; `AT+OPTION=0..4` chooses the button tone. The AT+CFG dump in §6.2 already shows `AT+SOUND=0,0`, although §2.4.2 says both sounds are on by default — check the actual node.

**How do I read battery voltage?** FPort 2 bytes 0–1 (or FPort 5 bytes 5–6) as big-endian millivolts: `0x0CEA` = 3306 mV (§2.4.2). Replace the cells when the reading approaches **2.1 V** (§4.1).

**Do I need the AS-02 to configure it?** For AT commands, yes: §6.1 wires an AS-02 USB Type-C converter between the PB01 and a USB-TTL adapter and opens the console at **9600 baud** with password `123456`. Without it you can still configure everything through LoRaWAN downlinks.

**Can I change the frequency band by command?** No. §6.4 says the band is set by the firmware image; flash the image for the region (`eu868.bin` etc.) via the bootloader path in §6.3.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino PB01 LoRaWAN push button is a LoRaWAN 1.0.3 Class A push-button transmitter with a single alarm button, a built-in temperature and humidity sensor, a buzzer and three uplink ports: FPort 5 for device status, FPort 2 for real-time values and FPort 3 for the datalog. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino PB01 LoRaWAN push button the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `pb01-button`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The PB01 joins by OTAA (ABP is supported but the manual advises against it) and runs Class A. Its **first uplink after a successful join is the FPort 5 device status** — model, firmware, band, sub-band and battery — and the FPort 2 value frame follows on the 20-minute schedule. Register it as LoRaWAN 1.0.3, paste the DevEUI, AppEUI and AppKey printed on the sticker inside the cardboard package, then **long-press the ACT button** to trigger the join. The manual states that PB01 currently supports only manual registration on The Things Stack.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Three uplinks must be decoded separately: **FPort 5** carries the 7-byte device status sent on join (requestable with downlink `0x2601`), **FPort 2** the 8-byte real-time frame of battery, sound flags, alarm, temperature and humidity, and **FPort 3** the 11-byte-per-entry datalog that is only ever sent in reply to a poll. A decoder that parses every port as FPort 2 will report nonsense on the first message after a join, because that first message is the status frame. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is a **20-minute** default — `AT+TDC=?` answers `1200000 OK`, i.e. 1200000 ms — changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of **seconds** (the manual's example `0100012C` sets 300 s). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The PB01 runs on **2 x AAA LR03** cells and the manual publishes an idle current of **5 µA** and a maximum transmit current of **110 mA** (§1.4) but no life in years: §4.2 defers to the Dragino battery analyzer spreadsheet, where you choose product model, uplink interval and working mode. A sanity check of your own is still useful. At the default 20-minute interval the node sends **72 uplinks a day** (plus one FPort 5 status frame after each join). If a short LoRaWAN frame at SF10 costs roughly 0.4 s of airtime at 110 mA, that is about 8.8 mAs per uplink, or `72 × 8.8 = 634 mAs ≈ 0.18 mAh` a day on the transmit budget alone — about 64 mAh a year. Against a nominal 1000 mAh AAA pair, the radio is not the limiting term: the **5 µA** sleep current is `0.005 mA × 8760 h = 44 mAh` a year, the same order as the radio, and the regulator quiescent draw, self-discharge and cell ageing do the rest.

That is why the interval matters more than the button. A 5-minute interval is 288 uplinks a day and more than triples the transmit share; a 60-minute interval cuts it to 24. Add the buzzer, the LED flashes on every press, the confirmed-uplink retries and the datalog's 10-second replay burst after an outage, and the honest answer is that only the spreadsheet or a bench measurement can predict years. Replace the cells when the frame reports about **2.1 V** (§4.1).

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The manual publishes an idle current of **5 µA** and a maximum transmit current of **110 mA** (§1.4). The default 20-minute interval is 72 uplinks a day, and every alarm-button press adds an uplink with the alarm flag set plus, on a confirmed request, the wait for an ACK — during which the LED flashes red (§2.9). The buzzer and its music type are the other user-visible load; `AT+SOUND=0,0` silences both tones. The two AAA LR03 cells are replaceable and §4.1 sets the service point at **2.1 V**. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The PB01 is a wall-mountable IP52 indoor button with an internal antenna, so it belongs on a dry wall inside the building, not on a gate post or a cold-store door frame where condensate runs. Its radio shares the enclosure with the battery, the buzzer and the hand that presses the button — the human body is a good 433/868 MHz absorber, so allow a few dB of margin for a button pressed by a standing adult. The red `PB01-LR` is the same radio in a red case, not a different transmit power.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

There is no `AT+5VT`-style auxiliary rail on the PB01: the only external sensor is the on-board temperature/humidity device. The levers the manual does give you are the uplink interval (`AT+TDC`, downlink `01`), confirmed mode off by default (`AT+CFM=0,7,0`), the sound switches (`AT+SOUND`, `AT+OPTION`), the press-hold time (`AT+STIME`) and the datalog switch `PNACKMD` — off at the factory, and worth leaving off unless you need the store-and-forward. Note also that the LED flashing red until an ACK arrives is an active radio session: a confirmed alarm press costs more than an unconfirmed one, which is the trade-off behind `AT+CFM`.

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

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino PB01 LoRaWAN push button; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The PB01 uses two **AAA LR03** 1.5 V cells (§4). §4.1 says any two generic AAA batteries may be used when the voltage falls to about 2.1 V, that the case has no screws and opens with a nail, and that the polarity printed inside the compartment must be respected. The operating range of the whole device follows the cell: −10…50 °C for an ordinary AAA, −40…60 °C for a special AAA such as the Energizer L92 (§1.5, §6.5). Fit a matched pair of new cells rather than mixing one old and one new, and dispose of the old cells under local rules.

### Deployment scenarios

#### A reception-desk call button in a hotel or clinic

Mount the PB01 at hand height on a dry wall within a few metres of a gateway, register it as LoRaWAN 1.0.3 OTAA, and point the alarm to the duty phone through the network-server integration. Set `AT+STIME=1000` so a brush against the case does not trigger a call, keep `AT+SOUND=0,1` so the caller hears the ACK tone, and leave the interval at 20 minutes for a battery heartbeat.

**What to verify**: the join completes with a solid green light, a press produces an FPort 2 frame with `Alarm = TRUE` within a second or two, the LED flashes red and then stays blue for 5 s once the ACK arrives, and the 20-minute heartbeat continues with `Alarm = FALSE`.

#### A red panic button at a lone-worker station

Order `PB01-LR-EU868` for the red button, place it where it cannot be pressed by accident but is reachable at arm's length, and consider `AT+CFM=1,7,1` so the press is acknowledged. Because the alarm is a Class A uplink, the press only reaches the server if the gateway hears it — check the site's RSSI with the enclosure in place, not on the bench.

**What to verify**: press-to-server latency measured at the site, the alarm flag in the decoder output, and the ACK/red-flash LED sequence confirming the return path; then set `AT+SOUND=0,0` if the buzzer is unwanted in a quiet room.

#### Recovering missed presses with the datalog

Where the gateway is intermittent — a basement plant room, a lift lobby, a temporary site — enable `PNACKMD=1`, confirm `SYNCMOD=1`, and let the node store its 20-minute samples. After an outage, poll the missing window with `0x31` + start + end + interval and let the node replay the 11-byte records on FPort 3 (at 10-second spacing for the marked none-ack messages).

**What to verify**: the poll reply length is a multiple of 11, the timestamps fall inside the requested window, and a window with no samples returns 11 bytes of zeros rather than silence.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino PB01 LoRaWAN push button. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                    | Likely cause                                                                      | Fix                                                                                                      |
| ------------------------------------------ | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Button press produces no uplink            | Hold time `AT+STIME` not reached, flat cells, or node never joined                | Hold the button past the configured time; read the battery; check the LED sequence for join state        |
| First uplink after join decodes as garbage | The first message is FPort 5 device status, not FPort 2 values                    | Route FPort 5 to the status decoder; expect `0x35` in byte 0                                             |
| Alarm flag always FALSE after a press      | Wrong byte tested (bit 0 of byte 3 of FPort 2), or the press was below `AT+STIME` | Decode `bytes[3] & 0x01`; lower `AT+STIME`; watch for the red LED flash                                  |
| Sound flags inverted                       | Manual bit assignment and the decoder disagree on byte 2                          | Check both bits against the node's `AT+SOUND` setting and pick the interpretation your firmware confirms |
| No buzzer tone                             | `AT+SOUND` is `0,0` — the state printed by the factory `AT+CFG` dump              | Set `AT+SOUND=1,1`; choose the melody with `AT+OPTION`                                                   |
| Datalog poll returns nothing or zeros      | `PNACKMD` is 0 (factory default), no time sync, or the window is empty            | Set `PNACKMD=1`, confirm `SYNCMOD=1`; poll a window that contains samples; remember zeros mean "no data" |
| Downlink sets the wrong interval           | `AT+TDC` is milliseconds, the `0x01` downlink is seconds                          | Divide by 1000 for the downlink: 1200000 ms = `0100012C` (300 s in the manual's smaller example)         |
| Cannot enter AT mode                       | Missing AS-02, wrong baud rate, or 5-minute session timeout                       | Wire GND/RXD/TXD to the AS-02 as in §6.1, use 9600 baud, re-enter password `123456`                      |
| Node rejoins or drops after a while        | `AT+DDETECT` watchdog fired because no downlink arrived in the set window         | Read `AT+DDETECT`; extend the window or disable; check that the server answers downlinks                 |

\| No uplink and no gateway traffic | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light | | Join Requests visible but no Join Accept | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan | | Joined, but no sensor payload | Wrong FPort filter, decoder not attached, or device still in a configuration mode | Allow the first scheduled uplink; check FPort 2; attach the product decoder; the FPort 5 frame confirms the unit is alive — byte 0 is `0x35` for PB01, bytes 1–2 the firmware, byte 3 the band — and `bytes[3] & 0x01` of the FPort 2 frame is the alarm flag set by the alarm button | | Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating | | Battery reading falls quickly | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry | | Downlink never arrives | Server queued it outside a Class A window, wrong port or malformed payload | Wait for the next uplink; confirm the port and command length; send one read-only command first | | Reading is plausible but drifts | Probe contamination, wrong calibration medium, cable damage or sensor ageing | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails | | Configuration lost after reboot | Command not saved, wrong downlink format, or firmware update reset defaults | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update | | Water ingress or condensation | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location | | Device will not respond to ACT | Battery protection (LS), depleted battery, or button gesture not held long enough | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture |

### References and validation

This page was written from the Dragino Documentation Center article **PB01** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/pb01/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino PB01 LoRaWAN push button was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them. First, §1.1 describes "a single push button" while §2.8 documents two controls — the ACT button (long press to reset and rejoin) and the alarm button that sends `Alarm = TRUE`. Second, the manual and its own decoder disagree on byte 2 of FPort 2: §2.4.2 makes `Sound_ACK` bit 1 and `Sound_key` bit 0, but the published `PB01_decoder.txt` computes `Sound_key` from bit 1 and `Sound_ACK` from bit 0, so the two flags are swapped between document and code. Third, §2.4.2 says both sounds are "enabled by default", yet the factory `AT+CFG` dump printed in §6.2 reports `AT+SOUND=0,0`. Fourth, the negative-temperature example on §2.4.2 divides by 10 in one line and by 100 in the next for the same `0xFF0D`; the ÷10 result (−24.3 °C) is the one consistent with the frame. Fifth, §3.1 shows `AT+ADR=?` answering `1 OK` but labels the default `0`, and prints the identical downlink `0x22000101` for both `AT+DR=1` and `AT+TXP=1`. Sixth, §3.5 caps `AT+STIME` at 1000 ms and its example downlink `A203E8` is 1000 ms, but the caption says "hold the alarm button for 10 seconds". Seventh, §3.4 offers five music types (0–4) for `AT+OPTION` while its downlink parameter list stops at 3. Eighth, §2.4.1 lists band codes only from `0x01` to `0x0A`, while the decoder also maps `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869 and `0x0F` AS923\_4 — codes you need because §7.1 sells CN470, EU433 and KR920. Ninth, §2.4.3 gives US915 datalog capacities of 11 entries at DR2 and 22 at DR3, which exceed the 53-byte and 222-byte maxima quoted in the same table. Tenth, §2.4.1 asks for downlink `0x2601` to fetch device status while §3.1 assigns prefix `0x26` to `AT+RJTDC`.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LHT65N logger](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino SW3L flow sensor](dragino-sw3l-flow-sensor.md) · [Dragino TS01 touch sensor](dragino-ts01-tilting-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
