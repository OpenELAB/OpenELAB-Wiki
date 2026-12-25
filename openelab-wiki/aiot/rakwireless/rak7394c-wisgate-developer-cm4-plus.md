---
description: >-
  Engineering, commissioning and integration guide for the RAK7394C WisGate
  Developer CM4+, the cellular member of the RAK7394 series: a RAKR314 CM4
  carrier board with Raspberry Pi Compute Module 4, a R
keywords:
  - RAK7394C
  - WisGate Developer CM4
  - RAK7394C cellular gateway
  - RAK7394 datasheet
  - RAK7394C specifications
  - RAK7394C quick start
  - RAK2287 concentrator
  - RAK2013 cellular Pi HAT
  - RAKR314 CM4 carrier board
  - Raspberry Pi CM4 LoRaWAN gateway
  - SX1302 LoRaWAN gateway
  - developer LoRaWAN gateway
  - RAK7394C default IP
  - RAK7394C SSH login
  - RAK7394C ChirpStack
  - RAK7394C AWS IoT Core
  - LoRaWAN gateway GPS
  - RAK7394C troubleshooting
---

# RAK7394C WisGate Developer CM4+: Cellular CM4 LoRaWAN Gateway Guide

{% hint style="info" %}
**Exact model and source cautions:** This guide covers the **RAK7394C WisGate Developer CM4+** — RAKwireless's **RAK7394 WisGate Developer CM4**, cellular variant. Variants: **RAK7394** (standard), **RAK7394C** (cellular, RAK2013 Cellular Pi HAT) and **RAK7394P** (PoE, RAK9003). Only the C has LTE; only the P has PoE, so the C runs from **5 V / 3 A USB-C**. Fit **LoRa, LTE and GPS antennas before power** — RAKwireless warns that omitting them may damage the boards. The official pages contain conflicts catalogued below: a datasheet paragraph names **RAK7389**; LTE antenna text claims EG95 builds have no GPS antenna despite the built-in u-blox ZOE-M8Q; installation text lists only gateway and supply while the figure shows four antennas, a GPS puck, adapter and cable; the `gateway-version` sample output prints **RAK7248**; and band lists differ. The workbook retailer row (EXP-Tech SKU 670-715189, €229 excl. VAT, single listing, match not confirmed) is not official evidence; "CM4+" appears only in workbook/retailer titles.
{% endhint %}

### What the RAK7394C WisGate Developer CM4+ is — and what it is not

The **RAK7394C** is the cellular member of the RAKwireless **RAK7394 WisGate Developer CM4** series, a LoRaWAN gateway built on the **Raspberry Pi Compute Module 4 (CM4)**. Its stack combines a **RAKR314 CM4 carrier**, CM4, a **RAK2287 Pi HAT** with **RAK2287 SX1302** eight-channel mini-PCIe concentrator, and — on the C only — a **RAK2013 Cellular Pi HAT** with Quectel **BG96 or EG95**. A built-in **u-blox ZOE-M8Q** provides GPS. The reviewed specifications give **IP30**, **92 × 68.3 × 57.2 mm**, **5 V / 3 A USB-C** power, **27 dBm** maximum TX and **−139 dBm** sensitivity at SF12 / 125 kHz.

It is a **developer and evaluation gateway** running **RAKPiOS**, a Raspberry Pi OS derivative, for prototyping, proof-of-concept work and teaching. The CM4 carrier exposes two USB 2.0 ports, two USB 3.0 ports, Gigabit Ethernet and a 40-pin HAT interface, so it can be inspected and extended like a Linux computer — the reason for the "Developer" name.

What it is **not**:

* **Not outdoor:** **IP30**, **−10 to +55 °C**; use a desk, lab or dry cabinet.
* **Not PoE-powered:** PoE belongs to the **RAK7394P** (RAK9003); the C needs 5 V / 3 A USB-C.
* **Not WisGateOS 2:** administration is over **SSH** (`rak` / `changeme` first login) with `raspi-config`, `rakpios-cli`, `gateway-config` and `gateway-version`.
* **Not an application server:** it forwards to TTN v3, ChirpStack (built-in or external) or AWS IoT Core for LoRaWAN.
* **Not a long-range outdoor radio out of the box:** the supplied LoRa antenna is documented at **−2.0 dBi**.
* **"CM4+" is a catalogue label:** RAKwireless titles the product "RAK7394 WisGate Developer CM4"; the suffix is not an official model name.

| Question    | Answer for the RAK7394C                                         |
| ----------- | --------------------------------------------------------------- |
| Cellular    | C only — RAK2013 Cellular Pi HAT (Quectel BG96 or EG95)         |
| PoE         | No — RAK7394P only (RAK9003); the C uses 5 V / 3 A USB-C        |
| LoRa        | RAK2287, Semtech SX1302, 8 channels, 27 dBm maximum TX          |
| Host and OS | Raspberry Pi Compute Module 4 running RAKPiOS                   |
| Enclosure   | IP30, 92 × 68.3 × 57.2 mm, −10 to +55 °C                        |
| Target use  | Prototyping, PoC, evaluation, teaching, integration development |

### RAK7394 series variant and selection guide

RAKwireless builds three variants on the same core. Read the order code: retailer titles are often family-level.

| Variant                  | Contents                                                | Power           | Cellular | PoE | Choose it when                                     |
| ------------------------ | ------------------------------------------------------- | --------------- | -------- | --- | -------------------------------------------------- |
| RAK7394 (standard)       | RAKR314 carrier + CM4 + RAK2287 concentrator and Pi HAT | 5 V / 3 A USB-C | No       | No  | Ethernet or Wi-Fi backhaul is sufficient           |
| **RAK7394C (this page)** | Adds the **RAK2013 Cellular Pi HAT** (BG96 or EG95)     | 5 V / 3 A USB-C | Yes      | No  | You need LTE backhaul or a cellular field demo     |
| RAK7394P                 | Adds the **RAK9003** for Power-over-Ethernet            | PoE (and USB-C) | No       | Yes | You want single-cable power and data over Ethernet |

For cellular builds, the datasheet band table covers **EG95-E** (Europe: LTE FDD B1/B3/B7/B8/B20/B28A) and **EG95-NA** (North America: B2/B4/B5/B12/B13). If the fitted module is a **BG96**, confirm Cat M1/NB-IoT support in writing — the datasheet RF table describes EG95 Cat 4 only. Check the module marking, SIM roaming profile and carrier certification before purchase. PoE is exclusive to the **RAK7394P**; the standard RAK7394 has neither LTE nor PoE.

### Official hardware and radio specifications

The table below is taken from the official RAK7394 datasheet (which covers RAK7394, RAK7394C and RAK7394P), the product overview, the quick start guide and the installation guide. Where the sources disagree or do not publish a value, that is stated rather than filled in.

| Parameter                                  | Official value                                                                            | Deployment note                                                               |
| ------------------------------------------ | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Models covered by the datasheet            | RAK7394, RAK7394C, RAK7394P                                                               | Read every value against your exact variant                                   |
| Host compute                               | Raspberry Pi Compute Module 4 on a RAKR314 carrier board                                  | eMMC CM4 by default; SD card is extra storage (boot only on CM4 Lite)         |
| LoRa concentrator                          | RAK2287 (Semtech SX1302), 8 channels, mini PCIe                                           | 8 channels, multiple spreading factors simultaneously                         |
| Host interface to the concentrator         | RAK2287 Pi HAT: 40-pin female Pi HAT connector + mPCIe connector                          | SPI, GPIO and UART paths per the block diagram                                |
| GPS                                        | Built-in u-blox ZOE-M8Q module; external GPS antenna with SMA male connector              | GPS antenna must be fitted before power                                       |
| Cellular (RAK7394C only)                   | RAK2013 Cellular Pi HAT; Quectel BG96 or EG95                                             | EG95 is LTE Cat 4, 150 Mbps downlink / 50 Mbps uplink                         |
| Cellular audio (RAK7394C)                  | RAK2013 audio codec and amplifier for VoLTE; speaker, mic and earphone connectors         | Not needed for LoRaWAN gateway use                                            |
| LoRa TX power                              | Up to 27 dBm (PA control 1, PWID control 22)                                              | Regional limits may require a lower setting                                   |
| LoRa RX sensitivity                        | −139 dBm at SF12 / 125 kHz down to −120 dBm at SF7 / 500 kHz                              | Typical values from the datasheet                                             |
| LoRa antenna connector                     | RP-SMA male (gateway side)                                                                | Supplied LoRa antenna is RP-SMA male with −2.0 dBi gain                       |
| LTE antenna connectors                     | Two RP-SMA male connectors labelled **Main** and **DIV** on the RAK7394C interface figure | See the antenna-count conflict below                                          |
| Wi-Fi                                      | Wi-Fi AP mode and client mode documented (`RAK_XXXX`, `192.168.230.1`)                    | Radio chip, bands and transmit power are not stated in the reviewed datasheet |
| Ethernet                                   | Gigabit Ethernet (RJ-45)                                                                  | DHCP client by default; hostname `rakpios`                                    |
| USB                                        | 2× USB 2.0, 2× USB 3.0                                                                    | Available for peripherals, modem dongles or debugging                         |
| Storage                                    | TF / microSD card slot; CM4 eMMC                                                          | Card slot is for extra storage on eMMC modules                                |
| Power                                      | 5 V / 3 A via USB Type-C (**USB-C Power Supply** port)                                    | PoE only on the RAK7394P                                                      |
| Current consumption (documented, per mode) | LoRa TX mode max 950 mA; standby typical 550 mA; burn test mode max 940 mA                | Different modes, not a sum; full gateway budget is not published              |
| Enclosure rating                           | IP30                                                                                      | Indoor, dry, protected location                                               |
| Dimensions                                 | 92 × 68.3 × 57.2 mm                                                                       | Identical for the C and P variants                                            |
| Weight                                     | Not stated in the reviewed datasheet                                                      | Ask the seller if shipping weight matters                                     |
| Operating temperature                      | −10 °C to +55 °C (typical +25 °C)                                                         | Not an outdoor temperature range                                              |
| Storage temperature                        | −40 °C to +85 °C                                                                          | Transport and warehouse limits                                                |
| Firmware / OS documented                   | RAKPiOS v0.7.1 (`20230815-rakpios-0.7.1-RAK7394-arm64-lite.zip`)                          | Check for a newer release before flashing                                     |

#### LoRa transmitter settings and measured characteristics

The datasheet publishes the PA / PWID power table so that you can pick a conducted output that respects local regulation: at **PA control 0**, PWID settings 10, 13, 17 and 20 give **−6, −3, 0 and 4 dBm**; at **PA control 1**, PWID settings 0, 2, 4, 7, 9, 10, 12, 13, 16, 18, 20 and 22 give **8, 10, 12, 14, 16, 17, 19, 20, 23, 25, 26 and 27 dBm**. RAKwireless notes a **±1.5 dB** variance between the table and actual test values, measured at **T = 25 °C, VDD = 5 V** unless stated otherwise.

| Parameter                                               | Datasheet value         |
| ------------------------------------------------------- | ----------------------- |
| Typical frequency range                                 | 863–870 MHz, FSK / LoRa |
| TX frequency variation vs temperature (power level 20)  | −3 kHz to +3 kHz        |
| TX power variation vs temperature (power level 20)      | −5 dBm to +5 dBm        |
| TX power variation                                      | ±1.5 dBm                |
| Recommended RSSI offset (Radio 1 and Radio 2, HAL v3.1) | −169.0                  |

| Signal bandwidth (kHz) | Spreading factor | Typical sensitivity |
| ---------------------: | ---------------: | ------------------: |
|                    125 |               12 |            −139 dBm |
|                    125 |                7 |            −125 dBm |
|                    250 |               12 |            −136 dBm |
|                    250 |                7 |            −123 dBm |
|                    500 |               12 |            −134 dBm |
|                    500 |                7 |            −120 dBm |

#### Frequency bands and cellular bands

The features list names **RU864, IN865, EU868, US915, AU915, KR920 and AS923**. The operating-frequency table adds **EU433** and **CN470** rows, and the LoRaWAN Network Server Guide lists **CN470** among the supported bands. Treat the union as the family's regional coverage and confirm the exact band of the unit you receive from its label or firmware before designing a channel plan.

| Region | Band  | Region        | Band  |
| ------ | ----- | ------------- | ----- |
| Europe | EU433 | Europe        | EU868 |
| China  | CN470 | North America | US915 |
| Russia | RU864 | Australia     | AU915 |
| India  | IN865 | Korea         | KR920 |
| Asia   | AS923 | —             | —     |

Cellular frequency bands are published for the **EG95** module family only (the RAK7394C feature list also mentions the **BG96**, but the datasheet band table does not include BG96 bands):

| Air interface | EG95-E (Europe)                | EG95-NA (North America)  |
| ------------- | ------------------------------ | ------------------------ |
| LTE FDD       | B1 / B3 / B7 / B8 / B20 / B28A | B2 / B4 / B5 / B12 / B13 |
| WCDMA         | B1 / B8                        | B2 / B4 / B5             |
| GSM / EDGE    | 900 / 1800 MHz                 | Not supported            |

The EG95 is a Quectel LTE Cat 4 module series for M2M and IoT applications using 3GPP Rel. 11 LTE, quoted at **150 Mbps downlink and 50 Mbps uplink**. The feature list also describes cellular support for "NB-IoT / LTE CAT-M1 / LTE CAT1 / LTE CAT4", which is the capability envelope of the BG96 and EG95 modules taken together; the datasheet's cellular section, however, describes only the EG95 Cat 4 behaviour. If your project depends on NB-IoT or Cat M1, confirm the fitted module with the seller.

#### Interfaces, connectors and controls (RAK7394C)

The official RAK7394C interface figure is the authoritative map of the enclosure. On the **antenna face**: the **LoRa Antenna (RP-SMA male)**, the **GPS Antenna (SMA female)**, the **LTE Antenna (DIV)** and **LTE Antenna (Main)** (both RP-SMA male), a **TF card slot** and **two LEDs**. On the **USB and network face**: **2× USB 2.0**, **2× USB 3.0** and **Gigabit Ethernet**. On the **service face**: **Speaker (Cellular)**, **Mic (Cellular)** and **Earphone (Cellular)** jacks, **RESET (Cellular)**, **PWRKEY (Cellular)**, a **USB (Cellular)** port, the **SIM card slot (Cellular)**, and the two USB Type-C ports labelled **USB-C Boot** and **USB-C Power Supply**.

![RAK7394C WisGate Developer CM4+ interfaces](https://images.docs.rakwireless.com/wisgate/rak7394/datasheet/6.rak7394c-interfaces.png)

_The official RAK7394C interface map: antenna face (LoRa RP-SMA, GPS SMA female, LTE Main/DIV RP-SMA, TF card slot, 2× LED); USB and network face (2× USB 2.0, 2× USB 3.0, Gigabit Ethernet); service face (Speaker, Mic, Earphone, RESET, PWRKEY, USB (Cellular), SIM card slot, USB-C Boot and USB-C Power Supply). In this figure the USB-C Power Supply port is the outer port nearest the enclosure corner and USB-C Boot is the adjacent inner port. Source: RAKwireless RAK7394 datasheet._

Three practical points follow. The **USB-C Power Supply** port and the **USB-C Boot** port are different physical ports; RAKwireless tells you to consult the Interfaces section of the datasheet if you are unsure which is which, so use the figure and never "try both". The audio jacks, `PWRKEY` and `RESET` are labelled **(Cellular)** because they belong to the RAK2013 subsystem; the reviewed documentation publishes no reset or power-key procedure for them. And the datasheet publishes no LED behaviour table for the RAK7394C — use the operating system for real diagnostics (`ip a`, `systemctl status`, `journalctl`, `sudo gateway-version`).

#### Supplied and supported antennas

| Antenna      | Connector   | Gain                                                                                                 | Notes from the datasheet                                                                                     |
| ------------ | ----------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| LoRa antenna | RP-SMA male | **−2.0 dBi**                                                                                         | VSWR 1.5:1; working −35 °C to +80 °C, 0–95% RH; storage −40 °C to +85 °C                                     |
| LTE antenna  | RP-SMA male | 1.63 / 1.84 / 1.96 / 2.23 / 0.03 / 0.01 / 1.97 dBi at 700 / 800 / 880 / 960 / 1710 / 1880 / 2170 MHz | VSWR printed as 9.3 / 4.6 / 3.6 / 4.9 / 9.3 / 4.4 / 15 across the same frequencies; working −35 °C to +80 °C |
| GPS antenna  | SMA male    | 4.5 dBi typical at zenith (70 mm² GND plane)                                                         | 1575.42 MHz, right-hand circular, 50 Ω; amplifier gain 27 dB; 3–5 V DC at 5 ± 2 mA; working −35 °C to +80 °C |

Two cautions follow. The LoRa antenna gain is **−2.0 dBi**, so at the maximum 27 dBm conducted setting the supplied antenna radiates about 25 dBm EIRP before cable loss. And the LTE antenna VSWR values are high on some bands (9.3 at 700 MHz, 15 at 2170 MHz, as printed); treat the LTE antenna as a bench antenna and judge real signal quality from the modem statistics.

### Source conflicts and claim validation

The RAK7394 documentation set is young and contains copy-editing artefacts from earlier gateway pages. They are listed here so you recognise them, and so you know which sections to cite with confidence.

| # | Conflict                                                                                                                                                                                             | How to handle it                                                                                                                                                                                                                                                           |
| - | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | The datasheet Description contains a paragraph reading _"The RAK7389 is designed for prototyping, proof-of-concept demonstrations, and evaluation…"_                                                 | Editorial carry-over. Cite the RAK7394 description, features and specification tables, not the RAK7389 sentence                                                                                                                                                            |
| 2 | The LTE antenna section says _"For a built-in BG96, there is one LTE antenna and one GPS antenna. For module built-in EG91/EG95, there are two LTE antennas and no GPS antenna."_                    | Contradicts the built-in **u-blox ZOE-M8Q GPS**, the GPS antenna section and the installation guide's GPS antenna requirement. The interface figure shows **two LTE (Main/DIV) plus one GPS** connector. Confirm the bundle's antenna count and always fit the GPS antenna |
| 3 | Package-contents text lists only the gateway and a power supply, while the labelled **RAK7394C package inclusion** figure shows the gateway, four antennas, a GPS puck, an adapter and a USB-C cable | Confirm the bundle in writing at order time                                                                                                                                                                                                                                |
| 4 | The AWS onboarding sample `gateway-version` output shows `RAKwireless gateway RAK7248 no LTE version 4.2.7R install from firmware`                                                                   | Reused illustration from another developer gateway; your unit should report a RAK7394-family string. Never use the sample gateway ID or EUI                                                                                                                                |
| 5 | Frequency-band lists differ: the features list omits EU433 and CN470; the RF table includes both; the LNS guide lists RU864, IN865, EU868, US915, AU915, KR920, AS923 and CN470                      | Confirm the band of the specific unit; the transmitter table is characterised over 863–870 MHz                                                                                                                                                                             |
| 6 | The cellular feature list mentions BG96 and "NB-IoT / LTE CAT-M1 / LTE CAT1 / LTE CAT4", while the band table covers **EG95-E** and **EG95-NA** Cat 4 only                                           | Request the fitted-module datasheet if you need Cat M1 or NB-IoT                                                                                                                                                                                                           |
| 7 | Two USB-C ports exist and the installation guide does not say which is which, pointing to the datasheet Interfaces figure                                                                            | **USB-C Power Supply** is the outer port nearest the enclosure corner; **USB-C Boot** is adjacent. Never apply power to the Boot port                                                                                                                                      |
| 8 | Workbook and retailer titles use "WisGate Developer CM4+"; RAKwireless uses "RAK7394 WisGate Developer CM4"                                                                                          | Same family; the **C** suffix identifies the cellular variant                                                                                                                                                                                                              |
| 9 | Retailer row: EXP-Tech SKU 670-715189, €229 excl. VAT, single listing, "match not confirmed"; no official store price captured                                                                       | Price and SKU are retailer data only. Confirm variant, module and bundle with the seller                                                                                                                                                                                   |

No hardware was purchased, opened or measured in the preparation of this page; the review is based on the official RAKwireless documentation set plus the workbook retailer row.

### Package contents and required extras

RAKwireless publishes an **Unboxing & Installation** page rather than a formal packing list. Its text names only the gateway and a **power supply**, but the labelled RAK7394C figure shows the gateway, **one LoRa whip antenna, two LTE antennas, a GPS puck antenna**, a USB-C adapter and a USB-C cable. Treat the figure as indicative and confirm the bundle with the seller.

![RAK7394C package inclusion](https://images.docs.rakwireless.com/wisgate/rak7394/quickstart/2.rak7394c.png)

_Official "RAK7394C package inclusion" figure: gateway, one LoRa antenna, two LTE antennas, GPS puck marked 1575.42 MHz / 3–5 V, USB adapter and USB-C cable. The text list names only gateway and supply, so confirm accessories with the seller. Source: RAKwireless RAK7394 installation guide._

| Item                                   | In the official RAK7394C figure | Still needed                                                                |
| -------------------------------------- | ------------------------------- | --------------------------------------------------------------------------- |
| RAK7394C gateway                       | Yes                             | —                                                                           |
| 5 V USB-C power supply and cable       | Yes                             | A local plug adapter if the supplied adapter is for another market          |
| LoRa antenna (RP-SMA)                  | Yes (one)                       | A higher-gain regional antenna for outdoor or long-range work               |
| LTE antennas (RP-SMA)                  | Yes (two, Main/DIV)             | External LTE antennas if the site needs them                                |
| GPS antenna (SMA puck)                 | Yes                             | A window or outdoor location for a fix                                      |
| NanoSIM card                           | No                              | LTE data plan and the correct SIM size for the slot in the interface figure |
| microSD / TF card                      | No                              | Optional extra storage for logs on an eMMC CM4                              |
| Ethernet cable, PoE switch or injector | No                              | The RAK7394C does not accept PoE                                            |
| Mounting hardware                      | No                              | The unit is a desk or shelf device; no bracket is in the bundle             |

### System architecture and LoRaWAN data path

The RAK7394C is a four-board stack; understanding it explains the power budget, antenna rules and software layout.

![RAK7394C system structure](https://images.docs.rakwireless.com/wisgate/rak7394/datasheet/3.rak7394c-structure.png)

_RAK7394C system structure: a LoRaWAN end node (RAK7204 example) talks over LoRa to the gateway's RAK2287 Pi HAT and RAK2287 concentrator, stacked with the RAKR314 CM4 carrier/CM4 and, on the C, the RAK2013 Cellular Pi HAT; backhaul is cellular, Wi-Fi or Ethernet. Source: RAKwireless RAK7394 datasheet._

* **RAK2287 Pi HAT + concentrator.** The 40-pin Pi HAT carries a mini-PCIe slot for the RAK2287, which contains the SX1302 baseband, RF front end, GPS front end and heat sink and handles LoRa modulation and demodulation.
* **RAKR314 carrier + CM4.** A Raspberry Pi 4-form-factor carrier with 40-pin GPIO, 2× USB 2.0, 2× USB 3.0, two USB-C ports (power and boot/programming), Ethernet, a card slot and PoE HAT support for the RAK7394P. Pi-ready ID EEPROM identifies HATs to the CM4.
* **RAK2013 Cellular Pi HAT (C only).** A HAT-standard cellular add-on for the CM4 UART using Quectel BG96 or EG95, with a VoLTE audio codec/amplifier and speaker, mic and earphone jacks.
* **GPS.** The u-blox ZOE-M8Q supplies position and time for timestamping and logs; NTP is still required for Basics Station and TLS.

![RAK7394 block diagram](https://images.docs.rakwireless.com/wisgate/rak7394/datasheet/7.block-diagram.png)

_RAK7394 block diagram: the RAKR314 carrier (Ethernet, 4× USB, MCU, power input) drives the RAK2287 Pi HAT through the 40-pin connector (SPI, GPIO, UART, 5 V to 3.3 V DC-DC); the HAT links to the RAK2287 concentrator over 52-pin mini-PCIe. The concentrator contains the SX130x, GPS, RF front end, LEDs and LoRa/GPS antenna ports. Source: RAKwireless RAK7394 datasheet._

Data path: LoRa frames are demodulated by the SX1302 and passed over SPI to the CM4, where a Semtech UDP packet forwarder or Basics Station forwards them over IP to the network server. Protocol processing happens in the network server, not in the gateway — everything above the concentrator is Linux on the CM4, which is why the "Developer" name fits.

**RAKPiOS** is the OS (v0.7.1 documented; quick start default user `rak`). The key tools are:

| Tool                       | What it does                                                     | When you use it                                                    |
| -------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| `raspi-config`             | Raspberry Pi OS configuration: wireless LAN, password, locale    | First boot, Wi-Fi setup, password change                           |
| `rakpios-cli`              | RAKPiOS network interface manager ("Manage networks")            | Switching between Wi-Fi AP and client modes                        |
| `gateway-config`           | RAK gateway menu; shows the gateway EUI at the top               | Choosing TTN, ChirpStack or the built-in server, and the frequency |
| `gateway-version`          | Prints OS, kernel, firmware string and gateway ID                | Recording the baseline and locating the EUI                        |
| `systemctl` / `journalctl` | Service control and logs (`ttn-gateway.service`, Basics Station) | Diagnostics and forwarder changes                                  |

### Installation and commissioning

Follow the official order — **Unboxing & Installation → Quick Start → Gateway Configuration → LoRaWAN Network Server Guide** — with engineer-level checks added. Do not skip Step 4: RAKwireless warns that powering without the LoRa, LTE and GPS antennas may damage the boards.

#### Step 1 — Unbox, identify and record

Open the box on a clean, static-safe bench. Photograph the gateway, antennas, GPS puck, adapter and cable against the package figure, and record the invoice, SKU and visible module marking (for example EG95-E or EG95-NA).

#### Step 2 — Confirm the variant

A **RAK7394C** has the **SIM card slot (Cellular)** and **LTE Main/DIV** connectors beside the LoRa and GPS ports. A LoRa-only unit is a standard RAK7394; a package mentioning RAK9003 indicates the PoE-only RAK7394P. Confirm the exact variant on the invoice.

#### Step 3 — Attach the LoRa, LTE and GPS antennas (before power)

Hand-tighten the **LoRa antenna** to its RP-SMA port, the **LTE antennas** to **Main** and **DIV** RP-SMA ports, and the **GPS puck** to the **SMA female** GPS port. Check connector types before forcing a thread: GPS is SMA, LoRa and LTE are RP-SMA, and both are easily damaged by over-torquing.

#### Step 4 — Verify that every antenna is attached (critical)

RAKwireless states: _"Before powering the device, ensure that the LoRa, LTE (for the Cellular variant only), and GPS antennas are connected. Failing to attach the antennas may damage the boards."_ Transmitting into an open port can reflect power into the RF front end. Power down before removing or changing antennas.

#### Step 5 — Insert the SIM card (RAK7394C)

With power off, seat a NanoSIM in the **SIM card slot (Cellular)** following the tray orientation. No hot-swap capability is documented for this model. Configure the carrier APN, username and password later in RAKPiOS network tools.

#### Step 6 — Power the gateway on the correct USB-C port

Connect the **5 V / 3 A** supply to **USB-C Power Supply** — the outer port nearest the enclosure corner in the datasheet interface figure — not **USB-C Boot** (programming). The RAK7394C has no PoE input. Watch the LEDs and CM4 boot activity.

#### Step 7 — Wait for first boot

First boot of a fresh RAKPiOS image takes longer while the filesystem expands and services start; do not cycle power. With no Ethernet connected, the gateway starts a Wi-Fi AP named **`RAK_XXXX`**, where `XXXX` is the last two bytes of its Wi-Fi MAC.

![RAK7394 Wi-Fi access point](https://images.docs.rakwireless.com/wisgate/rak7394/quickstart/3.access-point.png)

_Access point: with no other connection, the RAK7394 appears as `RAK_XXXX`, password `rakwireless`, gateway `192.168.230.1`. Source: RAKwireless RAK7394 quick start guide._

#### Step 8 — Connect by Wi-Fi AP mode

Join `RAK_XXXX` with password **`rakwireless`** and open **`http://192.168.230.1`**. AP mode is the default when no Ethernet or other connection is established.

#### Step 9 — Or connect by Ethernet

Connect **Gigabit Ethernet** to a router or switch. RAKPiOS is a **DHCP client**; find the lease under hostname **`rakpios`** and use that address for SSH. Ethernet also supplies Internet access automatically.

#### Step 10 — Log in over SSH and change the default password

SSH to the gateway with any client (the guide uses PuTTY on Windows, Terminal on macOS/Linux). Default credentials are **`rak` / `changeme`**. The first login forces a password change; the session closes after the change, so reconnect with the new password. Record it in the site password manager.

#### Step 11 — Update the system and confirm the identity

Run:

```bash
sudo apt update && sudo apt upgrade -y
sudo gateway-version
sudo gateway-config
```

`gateway-version` prints the OS/kernel, firmware string and gateway ID; `gateway-config` shows the **gateway EUI** at the top. The official `gateway-version` sample prints a RAK7248 string (conflict 4); your unit should report a RAK7394-family string. Record the EUI for LNS registration.

#### Step 12 — Connect the gateway to the Internet

* **Ethernet:** DHCP client; nothing to configure.
* **Wi-Fi client:** `sudo raspi-config` → **System Options → Wireless LAN**, set country, SSID and passphrase, finish, verify with `ifconfig`, then `sudo reboot`.
* **Cellular:** with SIM and LTE antennas fitted, configure the RAK2013 modem through `rakpios-cli` ("Manage networks") and the carrier APN. Ensure the intended uplink carries the default route.

#### Step 13 — Point the gateway at a LoRaWAN network server

Run `sudo gateway-config`, choose the LoRa Server (for example **TTN** or **built-in ChirpStack**) and the national **frequency plan**. TTN v3 registration uses the gateway EUI in the TTN console; alternatives are detailed below.

#### Step 14 — Verify, label and document

Confirm the gateway is online in the LNS, join a known node and check RSSI/SNR. Label the unit with hostname, IP, EUI, firmware, band and date. Back up configuration changes and note edits under `/etc` or the forwarder service.

### Worked engineering examples

The arithmetic below uses published figures and clearly labelled assumptions. It is not measurement; replace assumptions with your own site data.

#### Worked example 1 — the 5 V / 3 A supply envelope versus the documented currents

The datasheet specifies **5 V / 3 A**, i.e. a **15 W** supply envelope. The three documented currents describe different modes, so they must not be added:

| Documented mode      | Current | Power at 5 V |
| -------------------- | ------: | -----------: |
| LoRa TX mode (max)   |  950 mA |       4.75 W |
| Standby (typical)    |  550 mA |       2.75 W |
| Burn test mode (max) |  940 mA |       4.70 W |

Headroom over the highest documented figure is 3.00 A ÷ 0.95 A ≈ **3.2×**, but the documented currents cover the LoRa/HAT side only and exclude a stated total for the CM4, Wi-Fi and LTE module. Use the supplied 5 V / 3 A adapter; for unattended operation, log the USB-C inlet current with an inline meter during busy uplinks.

#### Worked example 2 — USB-C cable voltage drop

Assume a 1 m USB-C cable with a loop resistance of 0.3 Ω, and a 1.5 m thin cable with 0.8 Ω (both are assumptions — measure your cable if it matters). The drop is I × R, so the voltage at the gateway is 5 V minus the drop:

|                           Load |           0.3 Ω cable |          0.8 Ω cable |
| -----------------------------: | --------------------: | -------------------: |
|               0.55 A (standby) | drop 0.165 V → 4.84 V | drop 0.44 V → 4.56 V |
|           0.95 A (LoRa TX max) | drop 0.285 V → 4.72 V | drop 0.76 V → 4.24 V |
| 2.0 A (hypothetical sustained) | drop 0.600 V → 4.40 V | drop 1.60 V → 3.40 V |

At 5 V a thin, long cable can drop the rail by 15% or more at only 0.95 A. Use the supplied cable or a short, thick 5 V/3 A cable; a gateway that reboots when the radio transmits is usually a supply or cable problem, not RF.

#### Worked example 3 — EIRP with the supplied antenna and with an external antenna

EIRP = conducted TX power + antenna gain − cable loss. At the datasheet maximum of **27 dBm** conducted and the supplied **−2.0 dBi** LoRa antenna fastened directly to the RP-SMA port:

* EIRP = 27 + (−2.0) = **25 dBm** (about 316 mW).

Now assume a customer replaces the whip with a 5.8 dBi antenna on a 2 m cable whose loss is 1.5 dB (assumptions):

* EIRP = 27 + 5.8 − 1.5 = **31.3 dBm** (about 1.35 W).

For context only, if a region allowed 14 dBm ERP, that is 16.15 dBm EIRP (ERP + 2.15 dB). With the 5.8 dBi antenna and 1.5 dB cable loss, the compliant conducted setting is 16.15 − 5.8 + 1.5 = **11.85 dBm**, roughly the **12 dBm** PA row (PA control 1, PWID 4). The PA table reaches −6 dBm, but always confirm local limits and duty-cycle rules before raising power.

#### Worked example 4 — free-space path loss and sensitivity margin

Free-space path loss is FSPL(dB) = 32.44 + 20·log10(d in km) + 20·log10(f in MHz). At **868 MHz**:

* 1 km: 32.44 + 0 + 58.77 = **91.2 dB**
* 5 km: 91.2 + 14.0 = **105.2 dB**

With the gateway receiving through the supplied antenna (25 dBm EIRP) from an end device with a 0 dBi antenna at 5 km, the received power would be 25 − 105.2 = **−80.2 dBm**. Against the datasheet sensitivity of **−139 dBm at SF12 / 125 kHz** that is a 58.8 dB margin; against **−125 dBm at SF7 / 125 kHz** it is 44.8 dB. In buildings a wall can cost 10–20 dB and a floor 15–25 dB; use these numbers to compare configurations, then confirm with real uplink tests.

#### Worked example 5 — backhaul data volume for a capacity and LTE-plan decision

LoRaWAN payloads are small, but the gateway wraps each one in a packet-forwarder JSON message plus UDP/IP overhead. Assume 150 end devices, one uplink every 60 s, 24 h operation, and an assumed 300 bytes on the wire per forwarded uplink (replace with a packet capture if you need a firm figure):

* Uplinks per day: 150 × 1,440 = **216,000**
* Daily volume: 216,000 × 300 B ≈ **64.8 MB**
* 30-day volume: ≈ **1.94 GB**

At 1 kB per uplink the same traffic is about 6.5 GB per 30 days. LoRaWAN backhaul is modest; OS updates (hundreds of megabytes), remote sessions and add-ons consume an LTE plan. Size for updates as well as forwarding, and prefer Ethernet or Wi-Fi when available.

#### Worked example 6 — standby energy cost and an unsupported "power bank" runtime

At the documented **550 mA standby** at 5 V, the gateway draws **2.75 W**. Over a year: 2.75 × 8,760 = **24.1 kWh**, which at an assumed €0.30/kWh is about **€7.20**.

A 20,000 mAh / 74 Wh power bank at 85% usable energy gives 62.9 Wh — about **22.9 h in standby**, less during transmission. RAKwireless does not document the RAK7394C as UPS-capable, state graceful shutdown on power loss, or publish the USB-C PD profile it negotiates. Treat battery operation as an experiment with a backed-up image, never an approved configuration.

### LoRaWAN network server integration

Before connecting to a server, finish the gateway configuration (band, LoRa Server selection and Internet access). RAKwireless documents three routes: **The Things Stack (TTNv3)**, **ChirpStack** and **AWS IoT Core for LoRaWAN**.

#### The Things Stack (TTNv3)

Connect the gateway to the Internet using the Wi-Fi or Ethernet instructions from the quick start guide, then in `sudo gateway-config` select **TTN** as the LoRa Server and set the correct frequency. Register the gateway in the TTN v3 console using its gateway EUI, following RAKwireless's "How to Register a RAK Gateway in TTN v3" article. Confirm that the gateway shows connected in the console and that a test device's uplinks appear in the application.

#### Built-in ChirpStack (local evaluation)

With the latest firmware — or the `rak_common_for_gateway` repository — a ChirpStack instance is built into every RAK Developer gateway. On the **first boot after flashing the latest firmware**, the gateway comes up in the **EU868 band** with the **built-in ChirpStack** as its default LoRa Server; if that is what you want, no further configuration is needed.

The web UI is at **`http://<gateway-IP>:8080`** (for example `http://192.168.0.100:8080`), with username **`admin`** and password **`admin`**. Change the password immediately from the user icon. Device profiles are pre-configured, and the gateway is pre-registered as **`rak_gateway`**; open the **Gateways** tab → `rak_gateway` → check that **Last seen** is a few seconds ago. If you have disabled AP mode and joined a Wi-Fi network, find the address with a scanner such as Advanced IP Scanner.

#### Independent ChirpStack

To point the gateway at a ChirpStack instance running on another host or in the cloud, run `sudo gateway-config` and choose **"Setup RAK Gateway LoRa concentrator"** (item 2 in the menu), entering the IP address of the ChirpStack host. Then register the gateway in that ChirpStack following RAKwireless's "How to Register a RAK Gateway in ChirpStack v3" article.

#### AWS IoT Core for LoRaWAN (Basics Station)

AWS requires switching the gateway from the Semtech packet forwarder to **Basics Station**. In the official sequence: create the AWS account and permissions, register the gateway in the AWS console for the correct band and role, download its certificate and provisioning credentials, and update RAKPiOS over SSH while recording the EUI. Clone and build:

```bash
git clone https://github.com/lorabasics/basicstation.git
cd basicstation
make platform=corecell variant=std
```

Replace the temperature-sensor driver and rebuild:

```bash
sudo cp -f /opt/ttn-gateway/sx1302_hal/libloragw/src/loragw_stts751.c \
  deps/lgw1302/platform-corecell/libloragw/src/loragw_stts751.c
make clean
make platform=corecell variant=std
```

In `examples/corecell`, set `SX1302_RESET_PIN=17` in the reset script (the guide names `reset_gw.sh`; comments mention `reset_lgw.sh`; the power-enable pin is 18). Create `lns-aws`, copy `lns-ttn/station.conf` into it and add the AWS certificates (`cups.crt`, `cups.key`, `cups.trust`, `cups.uri` appear in the listing). Disable the packet forwarder with `sudo systemctl edit ttn-gateway.service` (`Restart=no`), then `sudo systemctl daemon-reload` and restart the service; kill the remaining `ttn-gateway` process (restore `Restart=always` to revert). From `examples/corecell`, run `./start-station.sh -l lns-aws/`; the gateway should appear connected in AWS.

#### AWS IoT Core application workflow (beyond connectivity)

The companion guide decodes uplinks with a **Lambda** function (`RAK-HelloWorld`, Python 3.8 in the guide) that reads a base64 Cayenne temperature field (`0x67`) and republishes to `<DevEui>/project/sensor/decoded`; grant `iot:Publish`. An IoT **rule** `LoRaWANRouting` republishes to `project/sensor/decoded` and invokes the Lambda. **SNS** SMS alerts use topic `text_topic`, a verified phone subscription and rule `text_alert` filtering `temperature > 25` from `+/project/sensor/decoded`. **Downlinks** use the published SAM template (`aws-samples/aws-iot-core-lorawan/send_downlink_payload`) by publishing base64 to **`cmd/downlink/{WirelessDeviceId}`**. **AWS IoT Analytics** and **QuickSight** visualise via rule `Visualize` (`SELECT * FROM 'project/sensor/decoded'`) and dataset query `SELECT devEui as device_id, temperature as temp, timestamp as time FROM LoRa_datastore`. The guide uses a RAK4631; other LoRaWAN devices also work.

### Deployment scenarios

| Scenario                      | Configuration                                                                           | Why the RAK7394C fits                                                            |
| ----------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Desk proof of concept         | Built-in ChirpStack, EU868 defaults, supplied antennas, USB-C adapter                   | Zero external infrastructure; a RAK4631 node can join within minutes             |
| Lab evaluation against TTN v3 | Ethernet or Wi-Fi client mode, TTN gateway EUI registered, external 3 dBi antenna       | Cloud LNS features without owning a server                                       |
| Cellular-only field demo      | RAK2013 with an EG95-E or EG95-NA module, NanoSIM, LTE antennas, GPS puck near a window | No Wi-Fi or Ethernet at the site; LTE gives backhaul and GPS gives position/time |
| Developer workstation gateway | SSH access, `rakpios-cli`, USB ports free for a debug dongle                            | The CM4 is a normal Linux host, so tooling and scripts can be installed          |
| Factory or office pilot       | Ethernet backhaul, wall-adjacent shelf, fixed channel plan, recorded baseline           | IP30 suits dry indoor areas; Ethernet avoids Wi-Fi contention                    |
| Teaching and training         | Built-in ChirpStack on 192.168.230.1, one node per student group                        | Isolated, resettable, no cloud account required                                  |

### Acceptance testing and performance baseline

| Test                    | Method                                                                      | Pass criterion                                              |
| ----------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Mechanical and antennas | Inspect all four connectors; confirm LoRa, GPS, LTE Main and DIV are fitted | Hand-tight, correct connector type, no cross-threading      |
| Power                   | Confirm the 5 V / 3 A supply on **USB-C Power Supply**, not Boot            | Stable boot, no reboot loop when the radio transmits        |
| Network                 | `ifconfig` / `ip a`, ping the default gateway and a public address          | Address, route and DNS resolve                              |
| Identity                | `sudo gateway-version`, `sudo gateway-config`                               | EUI and firmware recorded; RAK7394-family string            |
| LoRa band               | `sudo gateway-config` region and channel plan                               | Matches the country, antenna and end-device plan            |
| Uplink and downlink     | Join a known node, send confirmed and unconfirmed frames                    | Frames arrive with plausible RSSI/SNR; downlink is received |
| GPS (if used)           | Check the GPS time/position source in the OS                                | Fix obtained with the puck in a window or outdoors          |
| LTE (if used)           | Check modem registration and signal statistics with the SIM fitted          | Registered on the intended band; data session up            |
| Server link             | LNS shows the gateway as connected, "Last seen" seconds ago                 | Stable connection across a `sudo reboot`                    |

Record the date, firmware version, gateway EUI, band, antenna type and gain, cable length and the RSSI/SNR of the test frames. Keep this baseline with the unit.

### Maintenance and inspection

Check the gateways at least every six months and after any change of location, firmware or antenna. Inspect the USB-C socket and cable for strain, the antenna threads for damage, and the enclosure vents and heat sink area for dust; the RAK2287 relies on its heat sink, and the IP30 housing has no fan. Keep the RAKPiOS image and forwarder services updated along the official release path, taking a configuration backup before every upgrade. Review the Wi-Fi AP state after commissioning — an open `RAK_XXXX` access point with the published default password should not remain enabled in a shared building. Change the default RAKPiOS password, the ChirpStack `admin` password and any default credentials on the first day. Log the SIM plan usage if LTE is the backhaul.

### Troubleshooting

| Symptom                              | Likely cause                                                                         | Fix                                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| No LEDs, no boot                     | Power applied to **USB-C Boot**, weak supply or thin cable                           | Move the cable to **USB-C Power Supply**; use the 5 V / 3 A supply and supplied cable               |
| Reboots when the radio transmits     | Supply or cable voltage drop under the 950 mA TX peak                                | Shorter/thicker cable, 3 A supply; measure the 5 V rail under load                                  |
| Cannot see `RAK_XXXX` Wi-Fi          | No AP mode because Ethernet is connected, or the unit is still booting               | Disconnect Ethernet, wait for boot; or find `rakpios` on the LAN and use Ethernet                   |
| SSH login rejected                   | Default password already changed, or wrong username                                  | Username is `rak`; if the password is lost, reflash the image (see gateway configuration guide)     |
| Session closed after password change | Expected behaviour on first login                                                    | Reopen SSH and log in with the new password                                                         |
| Ethernet has no address              | Cable/port fault, or the DHCP server is unreachable                                  | Try a known-good lead and port; check link LEDs; confirm the router lease for `rakpios`             |
| No Internet over Wi-Fi               | Wrong SSID/passphrase, 2.4/5 GHz mismatch, or wrong country                          | Re-run `sudo raspi-config` → System Options → Wireless LAN; verify with `ifconfig`                  |
| LTE never registers                  | SIM not seated, wrong APN, missing LTE antennas, or module band for another region   | Reseat the SIM with power off, check APN, confirm EG95-E vs EG95-NA, verify antenna connection      |
| No GPS fix                           | GPS antenna not fitted, or indoor placement                                          | Fit the SMA GPS puck and place it near a window; check that the antenna is SMA, not RP-SMA          |
| Gateway shows offline in LNS         | Wrong EUI, wrong server address/port, no outbound route, or the forwarder is stopped | Compare EUI in `gateway-config`; test DNS and routing; check `systemctl status ttn-gateway`         |
| Basics Station will not start        | Reset pin not set to 17, old `loragw_stts751.c`, or `ttn-gateway` still running      | Re-apply the file replacement and rebuild; set `SX1302_RESET_PIN=17`; kill the packet-forwarder PID |
| ChirpStack UI unreachable on :8080   | Wrong IP, or ChirpStack not installed on this image                                  | Use the gateway's current IP; confirm the firmware includes the built-in ChirpStack                 |
| Uplinks arrive with poor SNR         | Supplied −2 dBi antenna, long or lossy cable, interference                           | Swap to a higher-gain antenna, shorten cable, move the unit away from metal and Wi-Fi APs           |
| Devices do not join                  | Gateway band/plan differs from the device, or no device profile                      | Match region and channel plan; create the device profile in the LNS                                 |

### Frequently asked questions

**Does the RAK7394C support PoE?** No. Power-over-Ethernet is supported only on the **RAK7394P** variant. The RAK7394C is powered from a 5 V / 3 A USB-C supply on the **USB-C Power Supply** port.

**Which USB-C port do I use for power?** The port labelled **USB-C Power Supply** in the official interface figure — the outer port nearest the enclosure corner. **USB-C Boot** is the adjacent port and is used for programming/flashing the CM4.

**Why must antennas be fitted before power?** RAKwireless warns that powering the unit without the LoRa, LTE and GPS antennas attached may damage the boards. Transmitting into an open RF port can reflect energy back into the front end.

**Is the LTE modem included on every RAK7394?** No. Only the **RAK7394C** includes the RAK2013 Cellular Pi HAT. The standard RAK7394 and the PoE RAK7394P have no cellular modem.

**Can I power it from a laptop USB-C port?** Not recommended. The datasheet specifies 5 V / 3 A, and a laptop port may not provide that current or a stable rail during a 950 mA transmit peak.

**What is the default Wi-Fi password and IP?** SSID `RAK_XXXX` (last two bytes of the Wi-Fi MAC), password `rakwireless`, gateway address `192.168.230.1`.

**What are the default SSH credentials?** Username `rak`, password `changeme`. You must change the password on first login; the session then closes and you reconnect with the new password.

**Does it run WisGateOS?** No. The RAK7394 family runs **RAKPiOS**, a Raspberry Pi OS-derived image managed with `raspi-config`, `rakpios-cli`, `gateway-config` and `gateway-version`.

**Can it run a LoRaWAN server by itself?** Yes, the latest firmware includes a built-in ChirpStack reachable at `http://<gateway-IP>:8080`, with default `admin` / `admin` — change it immediately.

**Can I use the gateway outdoors?** No. The enclosure is **IP30** and the operating range is −10 °C to +55 °C. Use an outdoor gateway such as the RAK7267 or RAK7289V2.

**What is the difference between RAK7394C and RAK7394P?** The C adds LTE (RAK2013); the P adds PoE (RAK9003). Neither has both features on the reviewed documentation.

**Is the 27 dBm transmit power legal everywhere?** No. 27 dBm is the hardware maximum. Regional limits can be much lower; the PA table lets you set as low as −6 dBm.

### Downloads and technical documents

| Resource                               | Link                                                                                                                                    | Purpose                                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| RAK7394 product overview               | https://docs.rakwireless.com/product-categories/wisgate/rak7394/overview/                                                               | Variants, features and positioning                                                            |
| RAK7394 datasheet                      | https://docs.rakwireless.com/product-categories/wisgate/rak7394/datasheet/                                                              | Full specifications, interfaces, RF tables, antenna data, electrical and environmental limits |
| RAK7394 quick start guide              | https://docs.rakwireless.com/product-categories/wisgate/rak7394/quickstart/                                                             | Wi-Fi AP and Ethernet access, SSH login, Wi-Fi client, reboot                                 |
| RAK7394 unboxing and installation      | https://docs.rakwireless.com/product-categories/wisgate/rak7394/installation-guide/                                                     | Package contents, antenna connections, power                                                  |
| RAK7394 gateway configuration          | https://docs.rakwireless.com/product-categories/wisgate/rak7394/gateway-configuration/                                                  | Reflashing, password change, network interface switching                                      |
| RAK7394 LoRaWAN network server guide   | https://docs.rakwireless.com/product-categories/wisgate/rak7394/lorawan-network-server-guide/                                           | TTN v3, built-in and independent ChirpStack, AWS Basics Station                               |
| RAK7394 AWS IoT Core application guide | https://docs.rakwireless.com/product-categories/wisgate/rak7394/aws-iot-core-application/                                               | Lambda, rules, SNS, downlink, IoT Analytics and QuickSight                                    |
| RAKR314 flashing the OS                | https://docs.rakwireless.com/product-categories/wisgate/rakr314/flashing-the-os/                                                        | Reflash procedure referenced by the gateway configuration guide                               |
| RAKPiOS v0.7.1 image (documented)      | https://downloads.rakwireless.com/LoRa/Software\_Firmware/RAKPiOS/History-Version-Release/20230815-rakpios-0.7.1-RAK7394-arm64-lite.zip | Documented firmware/OS image; check for newer releases                                        |
| RAK7394 product page (store)           | https://store.rakwireless.com/products/wisgate-developer-cm4-cm4-cm4p-rak7394-rak7394p-rak7394c                                         | Official product family page                                                                  |

### References and validation

Prepared from the official RAKwireless RAK7394 product overview, datasheet, quick start, installation, gateway-configuration, LoRaWAN network server and AWS IoT Core application guides, plus their images. Deliberately unresolved source conflicts: a datasheet paragraph names **RAK7389**; LTE antenna text contradicts the ZOE-M8Q GPS and interface figure on antenna count; installation text is shorter than the package figure; the `gateway-version` sample prints **RAK7248**; band lists differ; cellular features and the EG95-only band table disagree; and USB-C power versus boot is resolved only by the interface figure. The EXP-Tech row (SKU 670-715189, €229 excl. VAT, single listing, match not confirmed) is retailer evidence only. All arithmetic is assumption-based; no hardware was purchased or measured.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK2287 WisLink Concentrator Kit](rak-rak2287-lorawan-raspberry-pi-4-kit.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK925049 LoRaWAN Antenna 5.8 dBi](rak-rak925049-lorawan-antenna-5-8-dbi.md)
