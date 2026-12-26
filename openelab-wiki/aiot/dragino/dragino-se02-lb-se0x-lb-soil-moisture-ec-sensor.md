---
description: >-
  Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensor
  guide: FPort 2 payload, probe address assignment with AT+MADD, FPort 5 status,
  FPort 3 datalog polling, MOD 0/1 modes, AT+T
keywords:
  - Dragino SE02-LB
  - Dragino SE0X-LB
  - SE02-LB soil moisture sensor
  - SE0X-LB soil EC sensor
  - SE0X-LB probe address AT+MADD
  - SE0X-LB FPort 2 payload
  - SE02-LB FPort 5 device status
  - SE0X-LB FPort 3 datalog
  - Dragino soil temperature EC sensor
  - SE0X-LB 4 probe 3.5 m cable
  - SE02-LB 2 probe 2.5 m cable
  - SE0X-LB AT+TDC uplink interval
  - SE0X-LB MOD 0 MOD 1 raw value
  - SE0X-LB LoRaWAN 1.0.3 Class A
  - SE0X-LB soil installation IP67
  - SE0X-LB troubleshooting
---

# Dragino SE02-LB and SE0X-LB Soil Sensors: Payload, Probe Addressing, Datalog and AT Commands

{% hint style="info" %}
**Two- and four-probe LoRaWAN soil probes that measure volumetric moisture, temperature and electrical conductivity in one sensor head.** The SE02-LB ships with two 2.5 m probes; the SE0X-LB accepts up to four 3.5 m probes, each of which must be given its own address (0x01–0x04) before it appears in the payload. Both are LoRaWAN 1.0.3 Class A, 8500 mAh Li-SOCl₂, BLE 5.1 and OTA, and report the reading on **FPort 2**, device status on **FPort 5** and — on the SE02-LB page only — a datalog on **FPort 3**.
{% endhint %}

### What Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors is — and what it is not

The **Dragino SE02-LB** and **SE0X-LB** are LoRaWAN 1.0.3 Class A soil sensors for agriculture. Each probe measures **volumetric soil moisture** (FDR, compensated for soil temperature and conductivity), **soil temperature** (RTD, calibrated) and **soil electrical conductivity** at 25 °C, and the node uploads all three for every probe. The models differ in probe count and cable: the SE02-LB takes **two probes with 2.5 m cable**, the SE0X-LB **up to four probes with 3.5 m cable**. Both use the 8500 mAh ER26500 + SPC1520 Li-SOCl₂ pack, offer BLE 5.1 configuration and wireless OTA, and are quoted for up to five years.

**What it is not.** No air temperature, humidity, light, pressure or wind channel; no pH, nitrate or salinity index — only moisture, temperature and EC. No relay or valve output: the 5 V output (`AT+5VT`) is the sensor excitation that runs before a sample. No soil-type library: §1.1 says the probes are factory calibrated and FAQ 6.2 tells you to calibrate other soils in the IoT platform from the two reference soils. Moisture is an **FDR estimate** of volumetric water content, not a gravimetric result, and EC is bulk conductivity of the soil/water path, not a laboratory extract.

**The one thing that surprises installers.** On the SE0X-LB, probe addressing is a wiring job as well as an AT-command job. §2.1 and §3.3.5 require the yellow wire on `VBAT_OUT` while `AT+MADD=2`, `3` or `4` is sent, with only that probe connected; afterwards the yellow wire is disconnected and its core insulated. All probes leave the factory at address `0x01`, so connect them unchanged and the bus collides — one probe appears, or readings jump between depths.

### Variant, probe and order-code matrix

The family is ordered as `SE02-LB-XX` (two-probe sensor) or `SE0X-LB-XX` (four-probe transmitter), where `XX` is the band. There are no probe-length options in the order code and no external-antenna variant in the reviewed manuals.

| Item                        | What it is                                                            | Notes for ordering                                                         |
| --------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| SE02-LB                     | LoRaWAN soil moisture, temperature and EC sensor                      | 2 external probes, 2.5 m; 8500 mAh ER26500 + SPC1520                       |
| SE0X-LB                     | Same sensor, four-probe transmitter                                   | Up to 4 probes, 3.5 m; addresses 0x01–0x04                                 |
| Band suffix `XX`            | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470                | Each band is separate firmware; the FPort 5 status reports the loaded band |
| DR-SE-6P                    | Replacement probe listed for the SE0X in the retailer workbook        | Confirm connector, cable length and addressing for spares                  |
| SE0X-LS / CB / NB / NS / XB | Solar, NB-IoT/LTE-M and external-battery SE0X interfaces at retailers | Outside the two `-LB` manuals reviewed here                                |

**Band suffixes and firmware.** §7 lists eight band codes, but the §2.3.3 status map is longer and includes KZ865, RU864, AS923-1/2/3 and MA869. The unit ships with the firmware for its band; changing band means a firmware change, not an AT command. US915 and AU915 also report a sub-band (`0x00`–`0x08`), CN470 reports `0x0B`–`0x0C`, and every other band is `0x00`.

**How many probes are in the box.** §1.2 lists two probes for the SE02-LB and "up to 4" for the SE0X-LB, but the §8 packing line names only the sensor or transmitter and the size and weight fields are blank. The workbook carries the probe as a separate `DR-SE-6P` product. Confirm with the seller whether an SE0X-LB order includes four probes or none, and record which address belongs to which depth before the probes go into the ground.

### Official specifications

Specifications from §1.2–§1.3 of both manuals. The sensing and radio specification is shared; probe count and cable length are the only differences printed.

| Parameter               | Value (both models unless stated)                                                            | Source         |
| ----------------------- | -------------------------------------------------------------------------------------------- | -------------- |
| Protocol                | LoRaWAN 1.0.3 Class A, OTAA                                                                  | §1.2           |
| Bands                   | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865                                       | §1.2, §7       |
| Probes                  | SE02-LB: 2 × 2.5 m; SE0X-LB: up to 4 × 3.5 m (±30 mm)                                        | §1.2, §1.9.3   |
| Soil moisture           | 0–100.00 %V/V, 0.01 %, ±3 % (0–53 %), ±5 % (>53 %); FDR with temperature and EC compensation | §1.3           |
| Soil temperature        | −40…85 °C, 0.01 °C; <0.3 °C over −10…50 °C, <0.6 °C elsewhere; RTD, calibrated               | §1.3           |
| Soil EC                 | 0–20 000 µS/cm at 25 °C (0–20.0 EC), 1 µS/cm, 2 %FS                                          | §1.3           |
| Supply / battery        | built-in 2.5–3.6 V; 8500 mAh Li-SOCl₂ ER26500 + SPC1520, not rechargeable                    | §1.3, §4       |
| Battery data            | <1 %/year self-discharge at 25 °C; 130 mA max continuous; 2 A boost for 1 s                  | §1.3           |
| Current                 | 5 µA sleep at 3.3 V; 125 mA at 20 dBm; 82 mA at 14 dBm                                       | §1.3           |
| Radio                   | 862–1020 MHz; +22 dBm; −139 dBm                                                              | §1.3           |
| Temperature / enclosure | −40…85 °C; IP66 enclosure (§2.8 also says tested to IP67)                                    | §1.2, §2.8     |
| Configuration / OTA     | BLE 5.1, UART, AT commands, downlink; OTA or UART update; 60 s BLE timeout                   | §1.2, §1.7, §5 |
| Default interval        | 20 minutes                                                                                   | §2.4           |

**Accuracy reading.** Moisture accuracy is ±3 % between 0 and 53 %V/V and ±5 % above 53 %, so a 30.0 % reading carries about ±0.9 percentage points before soil-specific calibration. Temperature accuracy is better than 0.3 °C between −10 and 50 °C. EC is quoted as 2 % of full scale (20 000 µS/cm), not of reading, and the manual notes the value can exceed that range. The feature list says IP66 while §2.8 says the device is tested to IP67: treat it as weatherproof equipment with intact glands and no direct high-pressure spray.

### Specifications the manual does not publish

Both manuals leave out several numbers a soil-sensor specification normally carries: no probe insertion or minimum burial depth, no sensing volume, no soil-specific calibration coefficients, no response time in soil, no long-term drift figure and no battery shelf life. EC is quoted at 25 °C with 2 %FS accuracy, but the temperature-compensation curve and cell constant are not given, and the range is open above 20 000 µS/cm ("can be greater than 20000"). The §1.9 and §8 dimension and weight fields are blank, so there is no enclosure size, probe diameter, cable jacket material or IP rating for the probe head itself. The SE0X-LB page has **no datalog section** and no `AT+TIMESTAMP`, `AT+SYNCMOD`, `AT+PNACKMD` or `AT+SYNCTDC` text: whether FPort 3 works on that model is not stated.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook has no SE02-LB row and one direct SE0X-LB row. Prices are snapshots and VAT treatment differs between columns; confirm the band suffix, probe quantity and cable length with the seller.

| Item                    | IoT-Shop (EUR incl. VAT) | Antratek (EUR incl. VAT)  | EXP-Tech (EUR excl. VAT) |
| ----------------------- | ------------------------ | ------------------------- | ------------------------ |
| SE0X-LB (SE0X-LB-EU868) | —                        | €65.39 (€54.95 excl. VAT) | €49.80                   |
| DR-SE-6P probe for SE0X | €61.76                   | €71.34 (€59.95 excl. VAT) | €51.00                   |

Only Antratek and EXP-Tech list the SE0X-LB, both as an EU868 SKU. Antratek also lists the solar SE0X-LS (€74.91 incl. VAT) and the NB-IoT/LTE-M SE0X-CB (€95.14), and IoT-Shop has an "SE0X-XB" row at €55.81 with no SKU — different interfaces from these `-LB` manuals. The DR-SE-6P probe costs about as much as the transmitter, so confirm what the box contains before ordering. With no SE02-LB row on this date, treat its price as a quote request.

### The official illustrations: what each figure shows

![Dragino SE0X-LB LoRaWAN soil moisture and EC sensor](https://wiki.dragino.com/assets/images/image-20241226140636-3-f1b4dd50d6fe6c0a9b773ef7406b7c37.png)

_The SE0X-LB transmitter with its external soil probes; the LB version uses the 8500 mAh Li-SOCl₂ pack inside an IP66 enclosure. Source: Dragino SE0X-LB §1.1._

![SE0X-LB pre-loaded LoRaWAN registration keys](https://wiki.dragino.com/assets/images/image-20250416170902-1-f85f7ab4939c63c26d2b7d9af647ca1c.jpeg)

_Each SE0X-LB ships pre-loaded with a unique set of LoRaWAN keys and a DevEUI label for OTAA registration. Source: Dragino SE0X-LB §1.1._

![SE0X-LB ACT button and LED behaviour](https://wiki.dragino.com/assets/images/image-20250416171113-2-8125e2d6b78784cd3ed64acf5e87d363.jpeg)

_The ACT table: 1–3 s sends an uplink and wakes BLE, >3 s activates and joins, and five presses deactivate the node. Source: Dragino SE0X-LB §1.6._

![SE0X-LB pin definitions](https://wiki.dragino.com/assets/images/image-20250218141038-2-b0060c08ff10ccaae1d366f7517e39c8.jpeg)

_Board pinout: probe connectors, the VBAT\_OUT terminal used with the yellow address wire, and the 5 V sensor output. Source: Dragino SE0X-LB §1.8._

![SE0X-LB probe cable dimension](https://wiki.dragino.com/assets/images/1751702941319-628-ec6c95a997987288c3f682f8fa08c9ff.png)

_Cable drawing: the SE0X-LB probe cable is 3500 mm long with a ±30 mm tolerance. Source: Dragino SE0X-LB §1.9.3._

![SE0X-LB wiring during sensor operation](https://wiki.dragino.com/assets/images/image-20250414091358-1-267df43191ff8802f94033409821fa43.jpeg)

_Normal wiring: probes connect to the board without the yellow wire, which is used only for address changes. Source: Dragino SE0X-LB §2.1._

![SE0X-LB wiring when changing the sensor address](https://wiki.dragino.com/assets/images/image-20250414092154-2-1518bdafdb9ccae027b43530c97b00ef.jpeg)

_Address-change wiring: the yellow wire is connected to VBAT\_OUT while AT+MADD is issued, then removed and insulated. Source: Dragino SE0X-LB §2.1._

![SE0X-LB network example with an LPS8v2 gateway](https://wiki.dragino.com/assets/images/image-20241205143034-1-6389a642febbe390de48cec2c00e65ac.png)

_The manual’s OTAA example uses an LPS8v2 LoRaWAN gateway connected to TTN v3. Source: Dragino SE0X-LB §2.2._

![SE0X-LB TTN payload decoder screen](https://wiki.dragino.com/assets/images/image-20241009140556-1-671a336cc88f5c75e7d12212022d6060.png)

_The TTN v3 screen after adding the Dragino payload decoder for the SE0X-LB. Source: Dragino SE0X-LB §2.2._

![SE0X-LB FPort 2 payload for four probes](https://wiki.dragino.com/assets/images/image-20241104200506-7-3300fe84eb7b372692cc2aa3836d83c6.png)

_The 29-byte MOD=0 uplink for four recognised probes: BAT, node temperature, four probe blocks and the flag byte. Source: Dragino SE0X-LB §2.3.1._

![SE0X-LB MOD 1 raw-value payload](https://wiki.dragino.com/assets/images/image-20241104200449-6-d2c154e63df389ec2211cbe3634db758.png)

_MOD=1 payload: raw moisture and EC values, with reserved positions replacing the calibrated temperature words. Source: Dragino SE0X-LB §2.3.2._

![SE0X-LB device status on FPort 5](https://wiki.dragino.com/assets/images/image-20241104190415-2-b20e22ca6fdd7bcf6cae9fbf7fe4f957.png)

_Device status: model 0xF9, firmware 0x0100, band, sub-band and battery voltage in millivolts. Source: Dragino SE0X-LB §2.3.3._

### Packing list, probe handling and installation in soil

The §8 packing list is one line per model — **SE02-LB LoRaWAN Soil Moisture & EC Sensor** and **SE0X-LB LoRaWAN Soil Moisture & EC Sensor Transmitter** — and the size and weight fields are blank. Probes appear in §1.2 (2 × 2.5 m; up to 4 × 3.5 m) but not in the packing line, so confirm probe quantity with the distributor; the DR-SE-6P is sold as a spare.

**Bench check first.** Connect the probes and join the network on the bench while readings can still be compared with a bucket of soil. On an SE0X-LB confirm all four sensor-flag bits are set and that moisture moves between dry and wet soil. Do not pull a probe by its cable, bend the cable at the gland, or leave soil in an open connector.

**Vertical insertion for a spot reading.** §2.8: pick a position clear of rocks, split the soil at the depth to be measured, keep the original density, push the probe in vertically and do not let it wobble — a loose fit leaves an air gap that reads as dry soil.

**Horizontal insertion for long-term monitoring.** Dig a hole more than 20 cm in diameter, insert the probe horizontally into the undisturbed wall at the required depth, and backfill in layers re-compacted to the original density so the cable leaves through the backfill.

**Waterproofing is about the entries.** §2.8 quotes an IP67 test and lists what it does not cover: close-range direct spray, machine washdown, and cold water on a sun-heated case (the IPX7 test uses water within 5 K of device temperature; cold water on a hot case creates negative pressure). Avoid spraying at peak daytime heat, and check the cable glands, probe entry and pressure-balance valve at installation.

**SE0X-LB addressing before closing the case.** Re-address probes 2, 3 and 4 one at a time: only that probe connected, yellow wire on `VBAT_OUT`, `AT+MADD=2/3/4`, confirm the reply, disconnect and tape the yellow core. Leave probe 1 at `0x01` and write the address-to-depth map on the cable tag and in the asset record.

### LoRaWAN payloads: FPort 2, FPort 3 datalog and FPort 5 status

Both products use the same payload family and decoder folder. Branch on FPort first: **FPort 2** is the live reading (MOD 0 default, MOD 1 raw), **FPort 5** the status returned after downlink `26 01`, and **FPort 3** the stored datalog records documented on the SE02-LB page.

**FPort 2, MOD=0.** The SE02-LB sends 17 bytes: BAT (2), DS18B20 board temperature (2), moisture, temperature and EC for probe 1 (2 each), the same three for probe 2 (2 each), and one flag byte. The SE0X-LB sends 11, 17, 23 or 29 bytes for one to four recognised probes. The lengths differ by exactly six bytes per probe, fixing the layout: 2 bytes BAT, 2 bytes node temperature (the DS18B20 field of the SE02-LB table), a 6-byte block per probe (moisture, temperature, EC) and the flag byte — one probe is `2 + 2 + 6 + 1 = 11` bytes, four is 29. A probe that is not recognised is simply absent, and the frame is shorter.

| Field            | Encoding                        | Example                                 |
| ---------------- | ------------------------------- | --------------------------------------- |
| BAT              | millivolts                      | `0x0C8A` = 3210 mV                      |
| Soil moisture    | 0–10 000, ÷100 → %V/V           | `0x05DC` = 1500 → 15.00 %               |
| Soil temperature | signed 16-bit, ÷100 → °C        | `0x0105` → 2.61 °C; `0xFF7E` → −1.29 °C |
| Soil EC          | µS/cm, 1 count = 1 µS/cm        | `0x00C8` = 200 µS/cm                    |
| Flag byte        | MOD, interrupt and sensor flags | see below                               |

**FPort 2, MOD=1.** MOD 1 returns "the original AD value of moisture and original conductivity (with temperature drift compensation)". The SE02-LB table keeps 17 bytes: BAT, DS18B20, a reserved slot where soil temperature was, raw moisture, raw EC, another reserved slot, raw moisture 2, raw EC 2, flag byte. The reserved positions are printed as "meaningless" and must be ignored. Use MOD 1 to build a soil-specific curve in the platform (FAQ 6.2); switch with `AT+MOD=1` / `0A01` and back with `AT+MOD=0` / `0A00`.

**The flag byte (§2.3.8–2.3.10).** Bit 7 = MOD (0 default, 1 raw); bit 0 = interrupt\_flag (1 = uplink triggered by the interrupt input); bit 4 = sensor\_flag on the SE02-LB (1 = probe detected); on the SE0X-LB bits 7–4 are a four-bit sensor mask, left to right addresses 01–04 (`1111` = four probes). The examples print the byte as decimal `10` and test it: `mod = (byte >> 7) & 0x01`, `interrupt = byte & 0x01`, `sensor = (byte >> 4) & 0x01`. The SE0X-LB text indexes the byte as `bytes[4]`, impossible in a 29-byte frame — use the last byte.

**FPort 5, device status (§2.3.3).** Downlink `26 01` returns a 7-byte frame: sensor model (`0xF1` SE02-LB, `0xF9` SE0X-LB), firmware version (SE02-LB `0x0110` = v1.1.0, SE0X-LB `0x0100` = v1.0.0), frequency band, sub-band and battery in millivolts. Band codes: `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08`–`0x0A` AS923-1/2/3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869. Sub-band is `0x00`–`0x08` for AU915/US915, `0x0B`–`0x0C` for CN470 and `0x00` elsewhere.

**FPort 3, datalog (SE02-LB §2.6.4).** The MOD 0 record is moisture, temperature, EC, moisture 2, temperature 2, EC 2 (2 bytes each), a 1-byte datalog identifier and a 4-byte Unix timestamp; MOD 1 replaces the temperature words with reserved slots and uses raw moisture and EC. The page adds that **each data entry is 11 bytes** and that the node sends as many as the data rate allows: US915 DR0 (11 bytes) one entry, DR1 (53 bytes) four, DR2 eleven, DR3 twenty-two. An empty window returns 11 bytes of zero. The printed table sums to 17 bytes for two probes while 11 is the one-probe length — capture a real poll and fix the decoder against it.

**Enabling and polling.** Set `SYNCMOD=1` (the default) so the node requests time with the `DeviceTimeReq` MAC command, and `PNACKMD=1` to enable the datalog. `AT+SYNCTDC` sets the time-request period (default 10 days); `AT+TIMESTAMP=1719999000` or downlink `30 66 85 1A 18 00` sets the clock. Poll with `31` + 4-byte start + 4-byte end + 1-byte interval (5–255 s); the manual's `31 66852828 66852A80 05` asks for 10:30–10:40 on 3 July 2024 every 5 s. The reply arrives on FPort 3 with the poll flag set. If the network is down the node marks uplinks NACK and resends at about 10 s once an acknowledged uplink proves the link is back.

### AT commands, probe addressing and downlink control

Configuration is by AT command over BLE (recommended), UART TTL or LoRaWAN downlink. BLE wakes when the button is pressed to send an uplink, when it is pressed to activate, and at power-on or reset, and shuts down after 60 s without an activity connection. The general commands belong to the shared DLWS-005 set on the Dragino wiki; the model-specific ones are below.

| AT command                               | What it does                                                                   | Example                                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `AT+TDC`                                 | Read/set transmit interval in ms                                               | `AT+TDC=?` → `30000 OK`; `AT+TDC=60000` → 60 s                  |
| `AT+DISAT`                               | Leave AT mode (password needed again)                                          | `AT+DISAT` → `OK`                                               |
| `AT+INTMOD`                              | Interrupt mode for GPIO\_EXTI; 0 disables                                      | `AT+INTMOD=?` → `0 OK`                                          |
| `AT+5VT`                                 | 5 V sensor-output duration before sampling                                     | `AT+5VT=500` → `OK`                                             |
| `AT+MOD`                                 | 0 default values, 1 raw values                                                 | `AT+MOD=1` → `OK`                                               |
| `AT+MADD`                                | SE0X-LB only: probe address 1–4                                                | `AT+MADD=2` → `Successfully modified sensor address to 0x02 OK` |
| `AT+SYNCMOD`, `AT+PNACKMD`, `AT+SYNCTDC` | Time sync from server, datalog/ACK mode, time-request period (default 10 days) | shared DLWS-005 commands                                        |
| `AT+TIMESTAMP`                           | Set the Unix timestamp                                                         | `AT+TIMESTAMP=1719999000`                                       |

**Downlinks** go on any port with the type code first: `01` + 3-byte seconds = TDC (`01 00 00 3C` = 60 s); `04 FF` reset; `05 01 01 01` CFM; `06 00 00 00` interrupt off and `06 00 00 03` rising edge; `07 01 F4` = `AT+5VT=500`; `0A 00` / `0A 01` = MOD; `26 01` = status request; `30` + 4-byte timestamp; `31` + start + end + interval = datalog poll.

**Addressing SE0X-LB probes.** Leave probe 1 at `0x01`. Connect probe 2 alone, put the yellow wire on `VBAT_OUT`, send `AT+MADD=2`, confirm the reply, remove and insulate the yellow wire. Repeat for `AT+MADD=3` and `AT+MADD=4`. The command fails with more than one probe connected, and there is no downlink equivalent — this is a local BLE or UART job before installation.

**Read back after any change.** Re-query `AT+TDC=?`, `AT+MOD=?` and the FPort 5 status (`26 01`), and confirm the four sensor-flag bits on an SE0X-LB.

### Downloads and technical documents

| Resource                        | Link                                                                              |
| ------------------------------- | --------------------------------------------------------------------------------- |
| SE02-LB documentation           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se02-lb/  |
| SE0X-LB documentation           | https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se0x-lb/  |
| Payload decoder repository      | https://github.com/dragino/dragino-end-node-decoder/tree/main/                    |
| OTA firmware update procedure   | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/   |
| AT command reference (DLWS-005) | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/ |
| Frequency plans                 | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/frequency-band/       |
| Dragino downloads portal        | https://www.dragino.com/downloads/                                                |

Both pages link the same decoder repository, and the SE02-LB page names a `SE0X-LB` folder inside it. The firmware download link, the battery-information page and the UART update instructions are relative wiki links: follow them from the product page rather than guessing a URL. Firmware is band-specific.

### Frequently asked questions

**What is the difference between the SE02-LB and the SE0X-LB?** Probe count and cable. The SE02-LB has two probes on 2.5 m cable and a fixed 17-byte payload; the SE0X-LB accepts up to four probes on 3.5 m cable and its payload grows by six bytes per recognised probe (11, 17, 23 or 29 bytes).

**How many probes can the SE0X-LB use, and how are they addressed?** Four, at `0x01`–`0x04`. All leave the factory at `0x01`; leave the first there and set each additional probe on its own with the yellow wire on `VBAT_OUT` and `AT+MADD=2`, `3` or `4`, then disconnect and insulate the yellow wire.

**Only one probe appears on my SE0X-LB.** The probes share address `0x01`, or a probe is not seated. Address them one at a time and confirm the four sensor-flag bits in the last payload byte (`1111` = four probes).

**Which FPort carries what?** FPort 2 the live reading, FPort 5 device status after downlink `26 01`, FPort 3 the datalog reply documented on the SE02-LB page. Make the decoder branch on FPort.

**How do I convert the values?** Moisture ÷100 → %V/V (`0x05DC` → 15.00 %); temperature signed ÷100 → °C (`0x0105` → 2.61 °C, `0xFF7E` → −1.29 °C); EC in µS/cm directly; BAT in mV.

**What is MOD 1 for?** Raw AD values of moisture and conductivity (temperature-compensated) with reserved slots where the calibrated temperature words were. Use it for a soil-specific platform calibration, then return with `AT+MOD=0` or `0A00`.

**How do I change the uplink interval?** `AT+TDC=60000` sets 60 s; the downlink is `01` plus a 3-byte seconds value (`01 00 00 3C`). Default 20 minutes.

**How do I use the datalog?** On the SE02-LB ensure `SYNCMOD=1` (default) and `PNACKMD=1`, let the node get time from the server, set the clock with `AT+TIMESTAMP` or `30 …` if needed, then poll with `31` + start + end + interval; replies arrive on FPort 3. The SE0X-LB page does not document the datalog.

**Can the probes be used in other soil types?** §1.1 says factory calibrated for mineral soil and also for saline-alkali and loamy soil; FAQ 6.2 says saline-alkali and loamy and tells you to calibrate other soils in the platform. Run a gravimetric drying curve before trusting the defaults in a new medium.

**How long does the battery last?** Up to five years from the 8500 mAh Li-SOCl₂ pack at the 20-minute default. Self-discharge is under 1 %/year at 25 °C; cold soil and short intervals shorten life.

**Why can't I join TTN in US915 or AU915?** The FAQ points to channel mapping and the Eight Channel Mode section. Confirm the band suffix matches the gateway and the server's frequency plan. **No LED on button press?** FAQ 6.4 describes a solar model in battery protection; these LB units have no solar panel. Check that the node is not in deep sleep (five presses deactivates it), that the battery is not flat, and hold the button for more than three seconds.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors is a LoRaWAN 1.0.3 **Class A** soil sensor. It samples the probes, uplinks on its configured interval and opens its receive windows only after a transmission, so a downlink that changes the interval, the mode or the interrupt setting is delivered after the next uplink.. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `se02-se0x-soil`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The SE02-LB and SE0X-LB are battery-only products: the 8500 mAh ER26500 + SPC1520 pack is built in and is not rechargeable. There is no solar panel and no external 12 V input on the LB version; the solar (LS) and NB-IoT (CB/NB/NS) members of the SE0X family are different order codes with different manuals.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

Both products use FPort 2 for the live reading, FPort 5 for device status and — on the SE02-LB page — FPort 3 for each stored datalog record. The decoder must branch on FPort: the same 2-byte moisture word is a live value on FPort 2 and a stored value on FPort 3, and the battery field on FPort 5 is in millivolts, not percent. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is the default uplink interval is 20 minutes; it is changed with `AT+TDC` (milliseconds) or with the 4-byte downlink `01 00 00 3C` for 60 seconds. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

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

The manuals publish the ingredients for an arithmetic check: **8500 mAh** cell capacity, **5 µA** sleep at 3.3 V and **125 mA** at 20 dBm transmit. At the default 20-minute interval a node sends 72 uplinks a day. If each uplink, including the receive windows, costs about 1.5 s at 125 mA, the transmit charge is `72 × 1.5 × 125 / 3600 ≈ 3.75 mAh/day`. Sleep is `0.005 mA × 24 h = 0.12 mAh/day`, so the total is about **3.9 mAh/day**, and `8500 / 3.9 ≈ 2,180 days`, a little under six years. Dragino's "up to 5 years" is more conservative and allows for self-discharge (<1 %/year at 25 °C), sensor sampling between uplinks and the capacity lost at low temperature. At a 5-minute interval there are 288 uplinks a day, about four times the transmit charge, and the same arithmetic falls to roughly 1.5 years. These are planning numbers from headline figures, not a discharge curve.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The +22 dBm output and −139 dBm sensitivity are Dragino’s published radio figures for both products. The battery is a pack, not a single cell: an ER26500 Li-SOCl₂ cell with an SPC1520 pulse capacitor, quoted at 8500 mAh with a self-discharge below 1 % per year at 25 °C and a 130 mA maximum continuous current. The 5 µA sleep and 125 mA at 20 dBm transmit figures describe the radio and sensor, not the pulse current the capacitor supplies at the start of a transmission. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Soil probes spend their life under a crop canopy, and the SE02-LB/SE0X-LB antenna is inside an enclosure that §2.8 tells you to keep above ground. Burial depth, wet soil, foliage and gateway height therefore dominate the real link; the 161 dB arithmetic budget is not a promise of coverage from a probe buried 40 cm deep. Keep the enclosure out of the soil, clear of metal irrigation pipe and raised-bed frames, and confirm the regional band in the FPort 5 status before blaming the network server.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The pack is an ER26500 Li-SOCl₂ cell with an SPC1520 pulse capacitor, and the split matters: the cell supplies the 8500 mAh at low continuous current (130 mA maximum continuous), the capacitor supplies the 2 A one-second boost the radio and sensor draw at wake-up. A cold pack has a higher internal resistance and less usable capacity, so a probe in cold soil shows a shorter service life than the same unit on a bench. The cell is not rechargeable and there is no solar input on the LB version; when the pack is exhausted, replace it with the Dragino pack for the model and re-check the date and interval in the asset record. Interval is the largest lever: 5 minutes means four times the daily uplinks of 20 minutes.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                                                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                                                                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 (soil moisture, temperature and EC), with status on 5 with the expected length for the configured mode |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map                                                 |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty                                                      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                                                                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored                                                      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature                                                  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                                                             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry                                                    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                                                                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The SE02-LB and SE0X-LB use a non-rechargeable **8500 mAh Li-SOCl₂ ER26500 + SPC1520 pack**. Do not attempt to recharge it, do not fit a different chemistry or voltage, and observe polarity when the pack is replaced. The SPC1520 can hold charge after the cell is removed; let the board discharge before handling it and avoid shorting the pack terminals. Dispose of the pack at a lithium-battery recycling point, do not puncture or incinerate it, and store the node with the battery connected only after the seal and glands have been checked.

### Deployment scenarios

#### Surface irrigation decision with one probe per zone

Install one probe per irrigation zone at root depth (typically 20–30 cm), vertical insertion per §2.8, with the enclosure on a post above the crop line. Keep the 20-minute default through the season and read moisture against the ±3 % band. **Verify:** each probe tracks a hand-sampled gravimetric check, the zone-to-address map is recorded, and the enclosure is above sprinkler spray.

#### Four-depth profile on one SE0X-LB node

Four probes at 20, 40, 60 and 80 cm, addressed 01–04, installed horizontally in one backfilled borehole more than 20 cm in diameter. One node and one network registration then give a soil-water profile. **Verify:** all four sensor-flag bits are set, each address changes when only that depth is wetted, and the depth-to-address table is in the asset record.

#### Greenhouse substrate with a platform calibration (MOD 1)

In peat, coir or perlite the factory soil calibration will not hold. Switch to MOD 1 (`AT+MOD=1`), log raw moisture and EC while taking gravimetric samples at three or four water contents, and derive the curve in the platform. **Verify:** the platform curve reproduces the gravimetric percentages within the accuracy band, and the raw values are archived with the calibration.

#### Datalog recovery after a gateway outage (SE02-LB)

Where a gateway sleeps or coverage is intermittent, enable `PNACKMD=1` with `SYNCMOD=1`, let the node sync time, and poll `31 …` for the outage window when the link returns. **Verify:** the FPort 3 records fall inside the gap, an empty window returns an 11-byte zero record, and the entry length matches the decoder (the manual's 11-byte and 17-byte statements disagree — document which your firmware produces).

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SE0X-LB shows only one probe                 | All probes still at address 0x01, or a probe not seated                                  | Address 02–04 one at a time with the yellow wire on VBAT\_OUT and AT+MADD; confirm the four sensor-flag bits                                                                                                                                                                                                                                             |
| AT+MADD fails                                | More than one probe connected, or the yellow wire is not on VBAT\_OUT                    | Connect only the probe being addressed; move the yellow wire; retry                                                                                                                                                                                                                                                                                      |
| Moisture reads 0 % in wet soil               | Air gap around the probe, damaged cable, or MOD 1 raw value read as calibrated           | Backfill around the probe; check the connection; confirm the flag byte MOD bit and decoder branch                                                                                                                                                                                                                                                        |
| Moisture always 100 %                        | Probe in standing water, or no soil-specific calibration                                 | Move the probe out of free water; calibrate with MOD 1 raw values                                                                                                                                                                                                                                                                                        |
| Temperature reads a large negative number    | Signed 16-bit value decoded as unsigned                                                  | Decode two's complement, as in the manual's 0xFF7E example                                                                                                                                                                                                                                                                                               |
| EC far above 20 000 µS/cm                    | Range exceeded (the manual says it can), or probe fouled                                 | Clean the probe, compare with a reference EC meter, do not read 2 %FS accuracy outside the range                                                                                                                                                                                                                                                         |
| Join fails on US915 or AU915                 | Channel mapping or band firmware mismatch                                                | Follow the Eight Channel Mode note; confirm band suffix and the FPort 5 band code                                                                                                                                                                                                                                                                        |
| No LED response to the button                | Node in deep sleep (five presses) or battery flat                                        | Long-press to activate; measure the pack; five presses deactivate silently until the red LED confirms it                                                                                                                                                                                                                                                 |
| AT commands not accepted                     | No ENTER sent, AT mode left with AT+DISAT, or BLE timed out                              | Send CR/LF; re-enter the password; press the button to wake BLE and reconnect within 60 s                                                                                                                                                                                                                                                                |
| Datalog poll returns 11 zero bytes           | Empty window, or the clock is not synchronised                                           | Check SYNCMOD and server MAC support; set time with AT+TIMESTAMP; confirm the window is inside the stored range                                                                                                                                                                                                                                          |
| Water inside the enclosure                   | Gland, probe entry or pressure valve not sealed; direct spray                            | Reseal and check all entries; add shielding; avoid spraying a sun-heated case                                                                                                                                                                                                                                                                            |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                                                                                                                                                      |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                                                                                                                                                     |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2 (soil moisture, temperature and EC), with status on 5; attach the product decoder; request status with downlink `26 01`, which returns the 7-byte FPort 5 frame; the sensor model byte is `0xF1` for the SE02-LB and `0xF9` for the SE0X-LB, and the battery field is in millivolts (`0x0C8A` = 3210 mV) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                                                                                                                                                    |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                                                                                                                                                       |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                                                                                                                                          |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                                                                                                                                                 |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                                                                                                                                                        |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                                                                                                                                            |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                                                                                                                                                       |

### References and validation

This page was written from the Dragino Documentation Center article **SE02-LB and SE0X-LB** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se02-lb/ and https://wiki.dragino.com/docs/LoRaWAN-End-Node/soil-agriculture-sensors/se0x-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino SE02-LB and SE0X-LB LoRaWAN soil moisture, temperature and EC sensors was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the SE02-LB and SE0X-LB manuals.** Reproduced inconsistencies; where a setting is affected, the safer reading is given.

* **Factory soil calibration.** §1.1 says the probe is "calibrated in factory for Mineral soil type" and, in the same paragraph, "designed to measure the soil moisture of saline-alkali soil and loamy soil"; FAQ 6.2 says "calibrated for saline-alkali soil and loamy soil". Confirm the reference medium with Dragino.
* **SE01-LB named on SE02-LB and SE0X-LB pages.** SE02-LB §6.2 opens "SE01-LB can be used…"; SE0X-LB §2.6 says "If SE01-LB fails to get the time…". Copy-paste from the SE01-LB manual.
* **Flag byte index.** SE02-LB §2.3.8 reads `bytes[16]` (correct for 17 bytes); SE0X-LB §2.3.8 reads `bytes[4]` for a 29-byte frame whose flag byte is last. SE02-LB §2.3.9 also writes `mod=bytes[16] &0x01` for what its heading calls interrupt\_flag.
* **Temperature register versus specification.** §2.3.6 says the register range is −4000 to +800 (−40.00…+8.00 °C) while §1.3 specifies −40…85 °C, and the example `0x09EC` (25.40 °C) lies above the register range. Treat the range as a documentation error and confirm readings above +8 °C on a real unit.
* **Datalog entry length.** SE02-LB §2.6.4 prints a two-probe table that sums to 17 bytes, then says each entry is 11 bytes and that an 11-byte DR0 frame holds one entry. Measure the real reply before fixing the decoder.
* **No datalog section on the SE0X-LB page.** It goes from §2.5 Downlink Payload to §2.6 Set Device Time, with no `AT+TIMESTAMP`, `AT+SYNCMOD`, `AT+PNACKMD` or FPort 3 text. Do not assume the SE02-LB datalog applies.
* **Activation hold time.** §1.6 says ">3s"; §2.2 step 3 says "Press the button for 5 seconds". The table is more specific.
* **IP66 versus IP67.** §1.2 says "IP66 Waterproof Enclosure"; §2.8 says the device is tested to IP67 and lists what that does not cover (close-range spray, washdown, cold water on a sun-heated case).
* **MOD downlink code.** §3.3.6 prints "Downlink Command: 0x07" then "Command Code (0x0A)". `0x07` is the 5 V output duration; `0x0A` is MOD (§2.5, examples `0A00`/`0A01`).
* **5 V duration arithmetic.** §3.3.4 shows `AT+5VT=500` with the text "Close after a delay of 1000 milliseconds", while downlink `07 01 F4` sets 500. 0x01F4 is 500; read "1000" as a typo.
* **SE0X-LB addressing steps** are numbered 1, 2, 3, 3 ("Repeat Step 3 to assign address 04"): read the second Step 3 as Step 4.
* **Solar FAQ on a non-solar product.** FAQ 6.4 answers a question about the solar panel model and battery protection on both LB pages; the solar unit is the SE0X-LS.

The pages also omit probe insertion depth, response time, drift, enclosure dimensions (size and weight fields blank) and any IP rating for the probe head.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
