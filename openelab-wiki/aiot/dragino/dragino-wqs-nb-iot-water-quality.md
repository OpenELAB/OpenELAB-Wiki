---
description: >-
  Dragino WQS-CB / WQS-CS NB-IoT/LTE-M water-quality transmitter guide: 1-to-3
  RS485 probe support, sensor flag byte (TS1, DO1, ORP, ECK10, ECK1, PH01),
  model byte 0x6C, BG95-NGFF band table vs feature-
keywords:
  - Dragino WQS-CB
  - WQS-CB water quality
  - WQS-CB payload
  - WQS-CB AT commands
  - WQS-CB sensor flag
  - WQS water quality sensor
  - WQS-CB manual
  - WQS-CB datasheet
  - WQS-CB price
  - WQS-CB battery
  - WQS-CB calibration
  - DR-PH01
  - DR-ECK1.0
  - DR-DO1
  - DR-TS1 turbidity
  - WQS-CB JSON decoder
  - WQS-CB MQTT
  - NB-IoT water quality
  - WQS-CB probe
  - WQS-CB ThingsBoard
---

# Dragino WQS-CB / WQS-CS NB-IoT Water Quality Transmitter: Probes, Payload and Setup

{% hint style="info" %}
**The WQS-CB is a water-quality telemetry main unit that accepts one, two or three RS485 probes through the supplied 1-to-3 splitter — pH, EC, ORP, dissolved oxygen, turbidity, residual chlorine or COD.** **It is not itself a sensor: the probes are ordered separately, and every uplink carries a six-bit sensor-flag byte (bit5…bit0 = TS1, DO1, ORP, ECK10, ECK1, PH01) that tells your decoder which two-byte values follow and in what order.** The `-CB` build uses the Quectel BG95-NGFF (NB-IoT plus LTE-M/Cat-M1) with an 8500 mAh Li-SOCl₂ pack; the `-CS` build is the solar version with a 3000 mAh Li-ion cell. The HEX model byte is `0x6C`, the JSON says `"Model":"WQS-CB"`, and the last eight clock-log samples ride along as JSON entries `"1"`–`"8"`. **Before you buy, read the workbook note below: the retailer comparison has no `WQS-CB` row at all — it prices the NB-IoT-only `WQS-NB`/`WQS-NS` and the LoRaWAN `WQS-LB`/`WQS-LS`, which are different radios and different payloads.**
{% endhint %}

### What the Dragino WQS-CB / WQS-CS NB-IoT Water Quality Sensor Transmitter are — and what they are not

The **Dragino WQS-CB / WQS-CS NB-IoT Water Quality Sensor Transmitter** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes, probe part numbers and what is in the box

The main unit is ordered as **`WQS-CB/CS-XX`**. `CB` and `CS` are the two power builds, not two radio options: `CB` is the 8500 mAh Li-SOCl₂ primary-battery unit and `CS` is the solar-panel-plus-3000 mAh-Li-ion unit. `XX` is the commercial suffix:

| Suffix | Meaning         | SIM                                       | Default server                                 |
| ------ | --------------- | ----------------------------------------- | ---------------------------------------------- |
| `GE`   | General version | Not included — fit your own nano-SIM      | None; you set APN, server address and protocol |
| `1T`   | 1NCE bundle     | 1NCE SIM, 10 years, 500 MB, pre-installed | Pre-pointed at the ThingsEye server            |

The probes are **separate order lines**. The manual's §8.2 part-number table lists:

| Probe      | Part number  | Probe                        | Part number  |
| ---------- | ------------ | ---------------------------- | ------------ |
| pH         | `DR-PH01`    | Dissolved oxygen             | `DR-DO1`     |
| EC, K = 1  | `DR-ECK1.0`  | Turbidity, 0.1–1000 NTU      | `DR-TS1`     |
| EC, K = 10 | `DR-ECK10.0` | Turbidity, 0–200 NTU         | `DR-TS200`   |
| EC, 200    | `DR-EC200`   | Turbidity, 0–4000 NTU        | `DR-TS4000`  |
| ORP        | `DR-ORP1`    | Residual chlorine, 0–2 mg/L  | `DR-CL-2ML`  |
| COD        | `DR-COD`     | Residual chlorine, 0–10 mg/L | `DR-CL-10ML` |

### Retailer comparison snapshot (workbook dated 18 December 2026)

**The workbook does not contain a single `WQS-CB` or `WQS-CS` row.** What it does contain, and what that means for a quotation, is set out below.

| Listing in the workbook                                         | Retailer | SKU            | ex-VAT | incl. VAT |
| --------------------------------------------------------------- | -------- | -------------- | -----: | --------: |
| WQS-NB – NB-IoT Water Quality Sensor Transmitter                | Antratek | `WQS-NB-GE`    | €64.95 |    €77.29 |
| WQS-NS – Solar NB-IoT Water Quality Transmitter                 | Antratek | `WQS-NS-GE`    | €69.95 |    €83.24 |
| WQS-NB-GE – NB-IoT Water Quality Sensor Converter               | EXP-Tech | —              | €56.00 |         — |
| WQS-LB – LoRaWAN Water Quality Sensor Transmitter               | Antratek | `WQS-LB-EU868` | €59.95 |    €71.34 |
| WQS-LS – Solar LoRaWAN Water Quality Transmitter                | Antratek | `WQS-LS-EU868` | €64.95 |    €77.29 |
| WQS-LB-EU868 – LoRaWAN converter                                | EXP-Tech | `WQS-LB-EU868` | €50.90 |         — |
| “Dragino WQS Water Quality Sensor Converter” (model not stated) | IoT-Shop | —              |      — |    €72.47 |

| Probe listing                           | Retailer                                          |                ex-VAT |                   incl. VAT |
| --------------------------------------- | ------------------------------------------------- | --------------------: | --------------------------: |
| DR-ECK1.0 EC K1                         | Antratek / EXP-Tech / IoT-Shop                    | €139.00 / €116.00 / — |       €165.41 / — / €142.68 |
| DR-ECK10.0 EC K10                       | EXP-Tech / IoT-Shop                               |            €98.00 / — |                 — / €142.68 |
| DR-EC200 EC 200                         | Antratek                                          |               €299.00 |                     €355.81 |
| DR-DO1 dissolved oxygen                 | Antratek / EXP-Tech / IoT-Shop                    | €329.00 / €346.95 / — |       €391.51 / — / €341.41 |
| DR-PH01 pH                              | EXP-Tech / IoT-Shop                               |           €180.70 / — |                 — / €178.38 |
| DR-ORP1 ORP                             | IoT-Shop (as `DR-ORP1`) / EXP-Tech (as `DR-OPR1`) |            — / €98.00 |                 €148.63 / — |
| DR-TS1 turbidity                        | EXP-Tech                                          |               €239.00 |                           — |
| DR-CL-2ML, DR-CL-10ML residual chlorine | Antratek / IoT-Shop                               |      €299.00 each / — | €355.81 each / €341.41 each |

Three commercial facts follow. First, the only water-quality **transmitters** the workbook prices are the **NB-IoT-only `WQS-NB`/`WQS-NS`** and the **LoRaWAN `WQS-LB`/`WQS-LS`**; a `WQS-CB` (BG95) quotation must be requested separately, because the radio, band list and HEX model byte all differ. Second, the EXP-Tech ORP row is spelled **`DR-OPR1`**, a transposition of Dragino's **`DR-ORP1`** — order the manufacturer's spelling. Third, probe prices dominate the bill of materials: budget per probe, not per node.

### Packing, size and weight

The packing list is one `WQS-CB/CS` main unit and one external antenna. The manual prints device size **13.0 × 5 × 4.5 cm**, **150 g**, package **14.0 × 8 × 5 cm**, **180 g** — the same figures as several sibling `-CB` pages, so they are likely templated for this larger enclosure; ask the distributor for a measured carton. Probes ship in their own boxes; the 1-to-3 splitter is part of the WQS-CB system (FAQ §6.1).

### How the device identifies itself

JSON uplinks report `"Model": "WQS-CB"`; HEX uplinks start with the IMEI and IMSI in packed BCD followed by a two-byte version field whose **high byte is `0x6C` for WQS-CB/CS** and whose low byte is the firmware, e.g. `0x6E` = 110 = v1.1.0. A `-CS` unit is expected to use the same firmware image, but the manual does not separately document a `-CS` model byte; confirm from a live frame before hard-coding a model check that rejects anything but `0x6C`.

### Specifications, radio variants and supply design

### Main-unit electrical and interface specification

| Parameter                   | Documented value                                                                                                                                                                               |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supply voltage              | 2.5 – 3.6 V DC                                                                                                                                                                                 |
| Operating temperature       | −40 … +85 °C                                                                                                                                                                                   |
| Controllable battery output | 2.6 – 3.6 V (follows the battery)                                                                                                                                                              |
| Controllable +5 V output    | Yes — duration set with `AT+5VT`                                                                                                                                                               |
| Probe buses                 | 1 × RS485, 1 × UART (3.3 V or 5 V via SW2), 1 × I²C, 1 × 1-Wire                                                                                                                                |
| Other I/O                   | 1 × interrupt / digital in-out pin (`GPIO_EXTI`)                                                                                                                                               |
| Probes supported            | 1 to 3, via the supplied 1-to-3 splitter                                                                                                                                                       |
| Probe types                 | EC, pH, DO, ORP, TS (turbidity), CL (residual chlorine), COD                                                                                                                                   |
| Configuration               | BLE 5.1 (recommended) or UART TTL                                                                                                                                                              |
| Firmware update             | OTA over BLE, or UART TTL                                                                                                                                                                      |
| SIM                         | Nano-SIM, NB-IoT/LTE-M data plan                                                                                                                                                               |
| Location                    | GNSS supported, disabled by default                                                                                                                                                            |
| Enclosure                   | The WQS-CB page does not publish an IP rating for the main unit (the probes are IP68). Do not assume the electronics box may be submerged — treat it as a weatherproof enclosure in a cabinet. |

### Radio: BG95-NGFF and the band-table conflict

The `-CB` build carries a **Quectel BG95-NGFF**. The features list prints NB-IoT on `B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B28/B66/B71/B85` and LTE-M (Cat-M1) on `B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B26/B27/B28/B66/B85`. The detailed NB-IoT table in §1.2 then lists `B1, B2, B3, B4, B5, B8, B12, B13, B17, B18, B19, B20, B25, B28, B66, B70, B85` — it **adds B17 and B70 and omits B71**. This is the same inconsistency that appears on the other `-CB` datasheets in this family. Treat the table as the engineering statement and the feature line as marketing: confirm the operator's band appears in the table _and_ ask the distributor for the band list of the firmware you receive. For European deployments the working overlap is B8/B20 (and B3/B1 on some operators); for North America check B2/B4/B12/B13/B66 and the B71/B70/B17 question carefully before committing.

### Battery and power figures

The `-CB` uses an **ER26500 + SPC1520 Li-SOCl₂ pack, 8500 mAh**, non-rechargeable, **self-discharge <1 %/year at 25 °C**, maximum continuous current **130 mA**, maximum boost current **2 A for 1 second**. Dragino quotes **STOP mode 10 µA at 3.3 V** and **maximum transmit 350 mA at 3.3 V**. The `-CS` uses a **solar panel plus a 3000 mAh rechargeable Li-ion battery**; the manual warns in FAQ §6.2 that a fully-protected Li-ion cell may show no LED until the panel has seen direct sunlight.

### Probe specification table

| Probe        | Range                                        | Accuracy / resolution                     | Power and interface                                                      |
| ------------ | -------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------ |
| `DR-PH01`    | 0 – 14 pH                                    | ±0.15 pH; repeatability ±0.02 pH; 0.01 pH | DC 7–30 V, ≤0.5 W, RS485 Modbus-RTU 9600; IP68; 0.6 MPa; 0–60 °C ambient |
| `DR-ECK1.0`  | 0 – 2000 µS/cm                               | ±1 % FS; 1 µS/cm                          | DC 7–30 V, ≤0.5 W, RS485 9600; IP68                                      |
| `DR-ECK10.0` | 10 – 20000 µS/cm                             | ±1 % FS; 10 µS/cm                         | as above                                                                 |
| `DR-EC200`   | 1 – 200000 µS/cm                             | ±1 % FS; 1 µS/cm; salinity 0–70 PSU       | as above; for seawater and brine                                         |
| `DR-ORP1`    | −1999 … +1999 mV                             | ±3 mV; 1 mV; stability ≤2 mV/24 h         | DC 7–30 V; IP68; 0.6 MPa; 0–80 °C electrode                              |
| `DR-DO1`     | 0 – 20 mg/L; 0 – 50 °C                       | ±3 %; ±0.5 °C; 0.01 mg/L                  | DC 5–24 V, ≤0.5 W; 6 bar; IP68; fluorescence (optical)                   |
| `DR-TS1`     | 0.1 – 1000 NTU                               | ±5 % FS; 0.1 NTU                          | DC 10–30 V, 0.2 W, RS485 9600, 5 m cable; IP68                           |
| `DR-TS200`   | 0 – 200 NTU                                  | ±5 % FS; 1 NTU                            | as TS1                                                                   |
| `DR-TS4000`  | 0 – 4000 NTU                                 | ±5 % FS; 1 NTU                            | as TS1                                                                   |
| `DR-CL-2ML`  | 0 – 2 mg/L                                   | ±5 % FS; 0.01 mg/L                        | DC 7–30 V, 0.19 W, RS485 9600; IP68; 0.6 MPa                             |
| `DR-CL-10ML` | 0 – 10 mg/L                                  | ±5 % FS; 0.01 mg/L                        | as above                                                                 |
| `DR-COD`     | listed in §8.2 without a specification table | —                                         | ask Dragino                                                              |

### A supply discrepancy worth knowing before you design the power tree

The main unit's controllable outputs are **2.6–3.6 V (battery)** and **+5 V**, while the probe sheets specify **DC 7–30 V** (10–30 V for turbidity, 5–24 V for dissolved oxygen), and FAQ §6.1 recommends an **external 3.3 V / 2 A** supply connected to the battery terminals. Those numbers cannot all be simultaneously true for a raw RS485 probe wired straight to the 5 V rail: some probes need a boosted rail, or Dragino's probe variants accept a wider input than the datasheet text says. The practical reading is that the node does boost or switch the probe supply internally and the external-supply recommendation is about _current_, not voltage. Confirm the probe supply rail with a scope or with Dragino before adding a third-party probe to a `WQS-CB`, and never feed 7–30 V into the board's battery terminals.

### Hardware, controls, SIM and enclosure

### Board, switches, jumper and SIM

The board follows the standard Dragino `-CB` layout: a host MCU, the BG95-NGFF module, a nano-SIM holder, the antenna connector, the probe bus terminals and a battery lead. Four items matter during commissioning:

* **JP2** — the battery jumper. The device is powered only when JP2 is fitted (or an external supply is connected across the battery terminals).
* **SW1 (BOOT MODE)** — `Flash` is the normal working position and prints the console on UART. In `ISP` the application does not run, the radio does not attach and the LED does not work — check SW1 first on a board that seems dead after a firmware operation.
* **Reset** — reboots the device.
* **SW2** — sets the logic level of the external UART sensor pins `BOARD_RX` / `BOARD_TX`; a mismatch is the usual reason a UART peripheral "does not answer".
* **SIM** — nano-SIM, inserted with power off and the jumper removed.

![WQS-CB board layout: JP2 power jumper, SW1 boot switch, reset button, SIM direction and SW2 UART level jumper](https://docs.dragino.com/assets/images/image-20250424134010-1-8a76d438bd7c6f2cb71d86823a70a0aa.jpeg)

_The pin-out photograph in the manual marks JP2 (battery jumper), SW1 (Flash/ISP), the reset button, the nano-SIM slot direction and SW2 (external UART level)._

![ACT button and LED behaviour table](https://docs.dragino.com/assets/images/image-20240103160425-4-220fd0ff2d1a41354bca6d18b16271a9.png)

_ACT for 1–3 s sends an uplink and opens BLE; more than 3 s activates the device (green LED blinks five times, 12 s OTA window, then attach)._

### Button, LED and BLE behaviour

Pressing **ACT for 1–3 seconds** sends an uplink (if the device is already attached, the blue LED blinks once) and wakes the BLE module so a phone can connect. Pressing **ACT for more than 3 seconds** activates the device: the green LED blinks fast five times, the device spends **12 seconds in OTA mode** and then begins to attach; the blue LED blinks once to show power-on. Once the network is found the blue LED is solid for three seconds. The "deactivate" gesture (the manual prints it as "x5") shows a solid red LED for five seconds and returns the unit to deep sleep — that is the correct state for storage and shipping.

BLE is active only after a button press, a power-on or a reset, and it **shuts down after 60 seconds without a connection** to protect the battery. That is why a phone that was paired yesterday cannot see the node today until ACT is pressed again.

### Temperature sensor and the probe bus

The board exposes a 1-Wire port for an external **DS18B20** temperature probe in addition to the RS485 probe bus. The manual's §1.9 gives the wiring:

![DS18B20 wiring to the WQS-CB 1-Wire port](https://docs.dragino.com/assets/images/image-20250506152713-1-09823c3bf5b1c840b7b4d3fde5ebcfba.jpeg)

_External DS18B20 temperature sensor wiring: the 1-Wire data line, VDD and GND land on the node terminal block._

![WQS-CB (battery) mechanical drawing](https://docs.dragino.com/assets/images/image-20250401160104-1-e6e56b78bcb05075557071467f960d2e.jpeg)

_Mechanical drawing of the WQS-CB battery build: enclosure dimensions, mounting holes and cable glands._

![WQS-CS (solar) mechanical drawing](https://docs.dragino.com/assets/images/image-20250401160124-2-4ab9c495288c0bf5d4d35d7a71578948.jpeg)

_Mechanical drawing of the WQS-CS solar build: a different enclosure with the solar panel and Li-ion battery compartment._

### Probe wiring and the splitter cable

The kit includes a **1-to-3 splitter** so up to three probes share the single RS485 bus; the firmware maps each Modbus-RTU address onto one of the six sensor slots. Three cautions:

1. **Do not connect or disconnect probes with the power on.** Wire the splitter first, check polarity (A→A, B→B, V+ and GND), then fit JP2.
2. **Every probe draws current**; the FAQ warns that consumption rises with each probe added and recommends an external 3.3 V / 2 A supply for two or three probes.
3. **Remove the transport protection.** Before immersion, the protective cover and the blue foam pad must come off every probe head; early readings stay inaccurate until the probe has stood in the new water for **about two hours**.

### Enclosure and mounting

The `-CB` is a sealed enclosure with cable glands for the probe leads and the antenna connector. Since no IP rating is published for the main unit, mount it **above the water line** in a cabinet or on a pole bracket with a drip loop in every probe cable. The `-CS` drawing shows a solar-topped enclosure with the same glands.

### Commissioning: SIM, power, network attach and AT setup

### Commissioning sequence

1. **Inspect and record.** Note the model, IMEI, IMSI and the six-character serial access password printed on the box (as `AT+PIN=xxxxxx`), then photograph the label. You will need the password for BLE or UART configuration.
2. **Fit the SIM and antenna** with the device powered off. `-GE` units have no SIM; use a nano-SIM with an NB-IoT/LTE-M data plan and the correct APN for the operator. `-1T` units arrive with the 1NCE SIM fitted and pre-pointed at ThingsEye.
3. **Prepare the probes.** Remove the protective cap and blue foam from each probe head. Do not touch the pH glass bulb or the DO fluorescent cap. Plan to soak the probes in the target water for two hours before judging a reading.
4. **Power up.** Fit JP2 and press ACT for more than 3 seconds: the green LED blinks five times, the device spends 12 s in the OTA window, then attaches. The blue LED blinks once at power-on and stays solid for three seconds when the network is found.
5. **Open the console.** Connect over BLE (recommended) or UART, enter the six-digit password, and send each command with a line break. `AT` should answer `OK`; `AT+CFG` prints the whole configuration.
6. **Check the radio path.** The signal index in the first uplink confirms coverage; confirm the operator band too. `AT+IOTMOD` restricts the RAT (0 eMTC, 1 NB-IoT, 2 both, as sibling pages document) and `AT+CSQTIME` lengthens the search window in marginal coverage.
7. **Set the APN and server.** `AT+APN="<apn>"`, then `AT+PRO=3,5`, `AT+SERVADDR="host",port`, the MQTT credentials and topics. §2.2 of the manual lists the legal transport/payload pairs: `AT+PRO=1,0|5` (CoAP HEX/JSON), `2,0|5` (UDP), `3,0|1|3|5` (MQTT HEX/ThingSpeak/ThingsBoard/JSON), `4,0|5` (TCP).
8. **Read the probes.** `AT+GETSENSORVALUE` returns the current measurement; if a probe is missing, the sensor flag in the next payload will not carry its bit. Fit the probe, check the splitter and re-read.
9. **Calibrate before you deploy** — pH, EC, ORP, and turbidity all have dedicated calibration commands (§3.24–3.27 of the manual) that require the probe to be in the calibration solution and the device to be restarted first.
10. **Confirm the uplink.** Set a short `AT+TDC` (e.g. 300 s), wait for a frame, then read `AT+LDATA` and `AT+GETLOG`. Compare the raw frame with the decoder in this guide, then restore the production interval and record the final `AT+CFG`.

### Serial access password and line endings

The box label prints the initial password as `AT+PIN=xxxxxx`; use the six digits to enter the AT window. Change it with `AT+PWORD=xxxxxx` (six characters) and record the new one. Every command must be followed by a line break — set "append newline" in the BLE tool or terminal, otherwise the node receives the characters and waits forever.

![Serial access password printed on the WQS-CB box label](https://docs.dragino.com/assets/images/image-20250226165815-1-d3c2886eabf20e0364d03ab409bca4ef.png)

_The box label prints AT+PIN=xxxxxx; the same label carries the model and the IMEI you will need for the server registration._

![Password change confirmation in the console](https://docs.dragino.com/assets/images/image-20240826162734-1-106098da53344dcbe3840c300de3d8ce.png)

_Changing the password with AT+PWORD=xxxxxx; the console answers OK and the new value must be recorded in the password manager._

### A safe commissioning recipe

```
AT
AT+CFG
AT+APN="<carrier-apn>"
AT+CSQTIME=10
AT+TDC=300
AT+PRO=3,5
AT+SERVADDR="broker.example.net",1883
AT+CLIENT="wqs-0001"
AT+UNAME="<user>"
AT+PWD="<password>"
AT+PUBTOPIC="dragino/wqs/0001/up"
AT+SUBTOPIC="dragino/wqs/0001/down"
AT+MQOS=1
AT+GETSENSORVALUE
AT+LDATA
AT+GETLOG
```

Use the short interval only while commissioning. After three clean frames, set `AT+TDC` to the production value, write the final values into the site record, and — if you enabled clock logging — check that the history arrays decode as described below.

### 1. Get the device into a known state before touching a sensor

Open the enclosure only in a dry, static-safe place. Check the model and firmware from the label and from `AT+MODEL` / `AT+VER`, then note the six-character serial access password printed on the box. The normal UART or BLE workflow is: connect the interface, enter the PIN when prompted, and send each command followed by a line break. The device does not require you to type an AT command into the cellular modem for ordinary operation; the host MCU translates the short Dragino command set into modem actions.

Useful first commands are `AT`, `AT?`, `AT+CFG`, `AT+MODEL`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+APN`, and `AT+GETLOG`. Save or photograph the output before changing anything. If a command returns an error, first check the terminal's line endings, the baud rate and the password prompt; a silent terminal is often a line-ending or PIN problem rather than a dead radio. The `SW1` switch selects the MCU boot mode: `Flash` is the normal work mode, while `ISP` is for firmware upgrade and produces no normal sensor traffic. `JP2` powers the board when fitted. The reset button reboots the MCU but does not erase the server configuration.

### 2. Fit the SIM and antenna in the right order

Power the device down before inserting or removing the nano-SIM. Confirm the SIM is an NB-IoT/LTE-M data SIM, not a voice-only or handset-only plan, and record its ICCID and APN. Fit the supplied antenna before the first attach; transmitting into an open connector is both a poor RF test and a potential damage risk. If the device is inside a metal cabinet, bring the antenna outside the shield or use an approved external antenna. Do not shorten, coil tightly or splice the antenna coax without checking the RF budget. The manual's SIM direction diagram is authoritative for the slot orientation; forcing a nano-SIM upside down is a common commissioning failure.

### 3. Attach to the network deliberately

Set the APN with `AT+APN="<apn>"` using the value from the SIM vendor. Check the radio access technology with the model's network-category command (`AT+IOTMOD` on BG95 pages): the manual documents mode 0 as eMTC/LTE-M, mode 1 as NB-IoT and mode 2 as both. Searching both modes is slower; where the carrier publishes a specific band, locking the band can shorten attach time. On a BG95 device the Quectel command is usually `AT+QCFG="band",<gsm>,<emtc>,<nb>,<effect>`, while some Dragino pages also show `AT+QBAND`. Treat the printed command as the first attempt and verify the result with `AT+QENG="servingcell"` or the equivalent status output rather than assuming the command changed the modem.

Allow several minutes for a first attach. `AT+CSQTIME` controls the network-search time; increasing it can reveal a weak signal that a short default search misses. `AT+LDATA` shows the last application payload, and `AT+GETLOG` shows recent uplink activity. A registration succeeded only when you can see the network state, a plausible signal metric and an application payload leaving the device — not merely an `OK` after an AT command.

### 4. Point the device at the server

Choose the transport and payload pair explicitly. In the family's convention, `AT+PRO=1` is CoAP, `2` is UDP, `3` is MQTT and `4` is TCP; the second argument selects payload encoding (`0` HEX, `5` JSON, and where supported `1` ThingSpeak or `3` ThingsBoard). Set `AT+SERVADDR=<host>,<port>`. For MQTT also set the client id, username, password, publish topic, subscribe topic and QoS; for CoAP populate the URI options that match the server route. If the endpoint uses DNS, set the DNS command documented for that model and test both name lookup and a direct IP address. If the broker requires TLS, configure `AT+TLSMOD` and install the required certificates according to Dragino's MQTT-TLS procedure; do not assume that enabling port 8883 alone enables a trusted TLS session.

### 5. Send a controlled test and then shorten the interval for commissioning

Press ACT for 1–3 seconds to wake the radio and request an uplink; the blue LED should blink once when the packet is sent. A long press (more than 3 seconds) activates the device/OTA path and is not the normal test gesture. BLE is available around an ACT-triggered wake or a reset and closes after roughly a minute of inactivity, so keep the phone or serial tool ready. For commissioning, set a short `AT+TDC` such as 60–300 seconds, confirm that several consecutive packets arrive and that the timestamp advances, then restore the production interval. Leaving a short interval in the field is one of the fastest ways to flatten an 8500 mAh pack. A successful single uplink is a smoke test; a successful 24-hour soak at the production interval is an acceptance test.

### 6. Prove the server path, not just the radio

Receive at least one payload in the exact format the application expects. Decode every field, compare the voltage with a multimeter at the terminals where practical, and compare the timestamp with UTC. If the device sends JSON, check that your consumer tolerates numeric types, nulls and any model-specific keys. If it sends HEX, paste the bytes into a decoder and verify byte order and scaling. Check the downlink path separately: publish a harmless configuration query or interval change to the device's subscribe topic/CoAP resource and confirm that the next uplink reflects it. Many field faults blamed on the sensor are actually a working radio attached to an unconfigured or mis-subscribed server.

### Uplink protocols, payload formats and cloud integration

### Transport and payload formats

`AT+PRO=<transport>,<payload>` selects both the transport and the serialisation. WQS-CB supports CoAP (1), UDP (2), MQTT (3) and TCP (4), and four payload types: **general JSON (`5`)**, **HEX (`0`)**, **ThingSpeak (`1`)** and **ThingsBoard (`3`)**. Not every combination is legal: ThingSpeak and ThingsBoard exist only on MQTT in the manual's examples, and CoAP/UDP/TCP are shown with HEX or JSON.

![WQS-CB network structure: NB-IoT/LTE-M base station, operator core and IoT server](https://docs.dragino.com/assets/images/image-20250110160340-1-abebb69c111cce4cebd76ad66ee0f154.png)

_The network path: probes on the RS485 bus, the WQS-CB over NB-IoT or LTE-M, the operator core network, and your CoAP/UDP/MQTT/TCP endpoint._

| `AT+PRO`      | Transport | Payload     | Typical destination                                |
| ------------- | --------- | ----------- | -------------------------------------------------- |
| `1,0` / `1,5` | CoAP      | HEX / JSON  | CoAP endpoint with URI options `AT+URI1`–`AT+URI8` |
| `2,0` / `2,5` | UDP       | HEX / JSON  | Raw UDP listener                                   |
| `3,0`         | MQTT      | HEX         | Broker with a custom decoder                       |
| `3,1`         | MQTT      | ThingSpeak  | ThingSpeak channels                                |
| `3,3`         | MQTT      | ThingsBoard | ThingsBoard device (sets the topic to `WQS_CB`)    |
| `3,5`         | MQTT      | JSON        | Broker with a JSON rule chain                      |
| `4,0` / `4,5` | TCP       | HEX / JSON  | Raw TCP socket                                     |

### General JSON (Type 5)

```json
{"IMEI":"868508065601703","IMSI":"460240210507483","Model":"WQS-CB","Tur":23.90,"EC_K1":25,"PH":7.82,"interrupt":0,"interrupt_level":0,"battery":3.22,"signal":27,"time":"2025-01-10T09:11:18Z","latitude":0.000000,"longitude":0.000000,"gps_time":"1970-01-01T00:00:00Z","1":[24.10,25,0.00,"2025-01-10T09:03:16Z"],"2":[0.00,0,0.00,"2025-01-10T08:17:02Z"],"3":[0.00,0,0.00,"2025-01-10T08:02:02Z"],"4":[0.00,0,0.00,"2025-01-10T07:47:02Z"],"5":[0.00,0,0.00,"2025-01-10T07:32:02Z"],"6":[0.00,0,0.00,"2025-01-10T07:17:02Z"],"7":[0.00,0,0.00,"2025-01-10T07:02:02Z"],"8":[0.00,0,0.00,"2025-01-10T06:47:02Z"]}
```

The manual's own notes explain the record:

* `Tur`, `EC_K1`, `PH`, `interrupt`, `interrupt_level`, `battery`, `signal`, `time`, `latitude`, `longitude` and `gps_time` are the values **at uplink time**.
* Entries `"1"` to `"8"` are the **last eight logged samples** written by `AT+CLOCKLOG=1,65535,15,8`. Each entry is `[Tur, EC_K1, PH, sampling time]` — that is the order the manual prints for the sample it captured with a DR-TS1, a DR-ECK1.0 and a DR-PH01 connected.
* The manual then states that the six possible sensor slots are always ordered **TS1, DO1, ORP, ECK10, ECK1, PH01** regardless of which two or three are fitted.

**Flagged conflict.** The JSON example carries only `Tur`, `EC_K1` and `PH` keys — no `DO1`, `ORP` or `ECK10` keys — and the per-sample arrays always have exactly three value slots. The ThingsBoard example below _does_ add a `DO` key. So a decoder cannot assume a fixed key set: treat any of `Tur`, `DO`, `ORP`, `EC_K10`, `EC_K1`, `PH` as optional and read the HEX sensor flag (or the log arrays) to learn which probes the device actually recognises. The three-value log array is also consistent with a maximum of three probes rather than with "any six".

### HEX (Type 0)

```
f868508065601703f4602402105074836c6e0ccc1a0100002300f7001903056780ebac00000000000000000000000000f1001a030a6780e95c00ef0019030c6780e5d800f1001900006780e2540000000000006780d77e0000000000006780d3fa0000000000006780d0760000000000006780ccf20000000000006780c96e
```

The manual's field notes: IMEI and IMSI in packed BCD (the leading `f` pads a 15-digit identifier); a two-byte version field where **`0x6C` is the WQS-CB/CS model** and `0x6E` = 110 = firmware v1.1.0; battery in millivolts (`0x0CCC` = 3276 mV); signal as an index (`0x1A` = 26, where 0 = −113 dBm or less, 1–30 maps from −111 to −53 dBm, 31 = −51 dBm or better, 99 = unknown); an interrupt byte whose bit 0 marks an interrupt-triggered uplink; an interrupt level byte (0 = falling edge, 1 = rising edge); a sensor-flag byte; two bytes per fitted sensor; the uplink timestamp; latitude and longitude; the GPS timestamp; and then the eight clock-log records.

### ThingsBoard (Type 3)

```json
{ "topic": "WQS_CB", "payload": { "IMEI": "868508065601703", "IMSI": "460240210507483", "Model": "WQS-CB", "Tur": 32.3, "DO": 12.68, "interrupt": 0, "interrupt_level": 0, "battery": 3.24, "signal": 23, "time": "2025-01-11T03:30:01Z", "latitude": 0.0, "longitude": 0.0, "gps_time": "1970-01-01T00:00:00Z", "1": [0.0, 0.0, "2025-01-11T03:13:34Z"], "2": [0.0, 0.0, "2025-01-11T02:58:34Z"], "3": [0.0, 0.0, "2025-01-11T02:43:34Z"], "4": [0.0, 0.0, "2025-01-11T02:28:34Z"], "5": [0.0, 0.0, "2025-01-11T02:13:34Z"], "6": [0.0, 0.0, "2025-01-11T01:58:34Z"], "7": [0.0, 0.0, "2025-01-11T01:43:34Z"], "8": [0.0, 0.0, "2025-01-11T01:28:34Z"] } }
```

Type 3 is a wrapper: `topic` is fixed to `WQS_CB` and `payload` is the general JSON object. Two differences from Type 5 are visible in the manual's sample: the payload carries a **`DO`** key (the test used a dissolved-oxygen probe) and the history entries are **two-value** tuples `[a, b, timestamp]` rather than the three-value tuple shown in Type 5. Update the dashboard's rule chain for both shapes if you switch payload type.

### ThingSpeak (Type 1)

The manual's ThingSpeak mapping (captured with a DR-TS1 and a DR-DO1 connected) is:

`field1=Tur&field2=DO&field3=Interrupt&field4=Interrupt_level&field5=Latitude&field6=Longitude&field7=BatV&field8=Signal`

Note the typo in the manual's last key (`Singal`); the field order is what matters: **turbidity, dissolved oxygen, interrupt, interrupt level, latitude, longitude, battery voltage, signal**. There is no field for pH, EC or ORP in the ThingSpeak layout.

![Node-RED dashboard fed by a WQS-CB](https://docs.dragino.com/assets/images/image-20250418154250-1-dfe1c810bce6363c418b81ebdd9083fa.jpeg)

_Node-RED dashboard example from the manual: a general JSON or UDP payload parsed with a custom flow._

![DataCake dashboard fed by a WQS-CB](https://docs.dragino.com/assets/images/image-20250418154257-2-e71ffceaf6f87489a1fa98bd959ac7cd.jpeg)

_DataCake dashboard example from the manual; the platform parses the JSON fields for the fitted probes._

![ThingsBoard dashboard fed by a WQS-CB](https://docs.dragino.com/assets/images/image-20250418154335-4-a653402f2d273378c77e645295a0cedd.jpeg)

_ThingsBoard dashboard example: the Type 3 payload arrives under the WQS\_CB topic and is split into telemetry keys._

![General JSON uplink (Type 5) in an MQTT client](https://docs.dragino.com/assets/images/image-20250110172307-1-a3f50f06ff15474d49d8c95c4906c21d.png)

_A real Type 5 JSON message from the manual: the live values are at uplink time and entries "1"-"8" are the clock-log history._

### Choosing a payload type

**Type 0 (HEX) or Type 5 (JSON)** is the safe default: both carry the sensor flag and the eight history records. Type 1 loses pH, EC and ORP; Type 3 changes the history tuple length. Version the decoder with the firmware byte and log the raw payload for the first week.

### Worked payload example and decoder logic

### Worked decode of the manual's HEX sample

The 127-byte frame printed in §2.2.2 decodes as follows (offsets are byte positions from the start of the frame):

| Offset | Bytes                     | Field                             | Decoded value                          |
| -----: | ------------------------- | --------------------------------- | -------------------------------------- |
|    0–7 | `f8 68 50 80 65 60 17 03` | IMEI, packed BCD with leading `f` | 868508065601703                        |
|   8–15 | `f4 60 24 02 10 50 74 83` | IMSI, packed BCD                  | 460240210507483                        |
|     16 | `6c`                      | Model                             | `0x6C` = WQS-CB/CS                     |
|     17 | `6e`                      | Firmware                          | 110 = v1.1.0                           |
|  18–19 | `0c cc`                   | Battery                           | 3276 mV = 3.276 V                      |
|     20 | `1a`                      | Signal index                      | 26 → about −61 dBm                     |
|     21 | `01`                      | Interrupt                         | bit 0 set → interrupt-triggered uplink |
|     22 | `00`                      | Interrupt level                   | falling edge / low level               |
|     23 | `00`                      | Flag byte (unused)                | idle                                   |
|     24 | `23`                      | Sensor flag                       | `00 100011` → TS1, ECK1, PH01          |
|  25–26 | `00 f7`                   | TS1 turbidity                     | 247 ÷ 10 = **24.70 NTU**               |
|  27–28 | `00 19`                   | ECK1 conductivity                 | **25 µS/cm**                           |
|  29–30 | `03 05`                   | PH01                              | 773 ÷ 100 = **7.73 pH**                |
|  31–34 | `67 80 eb ac`             | Uplink timestamp                  | 1736502188 → 2025-01-10T09:43:08Z      |
|  35–38 | `00 00 00 00`             | Latitude                          | 0 — GNSS off or no fix                 |
|  39–42 | `00 00 00 00`             | Longitude                         | 0 — GNSS off or no fix                 |
|  43–46 | `00 00 00 00`             | GPS timestamp                     | 0 → 1970-01-01T00:00:00Z               |
| 47–126 | 8 × 10 bytes              | Clock-log records                 | see the table below                    |

### The sensor flag byte

The flag uses bits 5…0 of one byte, assigned in the fixed order **TS1, DO1, ORP, ECK10, ECK1, PH01**:

| Bit    | 5               | 4                      | 3   | 2     | 1    | 0    |
| ------ | --------------- | ---------------------- | --- | ----- | ---- | ---- |
| Sensor | TS1 (turbidity) | DO1 (dissolved oxygen) | ORP | ECK10 | ECK1 | PH01 |

`0x23` = `00 100011` therefore means TS1, ECK1 and PH01 are fitted, and exactly three two-byte values follow: TS1 first, then ECK1, then PH01. If you fit a DR-DO1 and a DR-ORP1 instead, the flag would be `0x18` (`00 011000`) and the two values would follow in bit order, DO1 then ORP — the flag is the only reliable way to know which value is which.

### Clock-log records inside the frame

After the GPS timestamp the frame carries eight 10-byte records: two bytes per fitted sensor (in flag order) plus a four-byte timestamp. Decoding the manual's sample:

|  # | TS1 (÷10 NTU) | ECK1 (µS/cm) | PH01 (÷100) | Timestamp            |
| -: | ------------: | -----------: | ----------: | -------------------- |
|  1 |    241 → 24.1 |           26 |  778 → 7.78 | 2025-01-10T09:33:16Z |
|  2 |    239 → 23.9 |           25 |  780 → 7.80 | 2025-01-10T09:18:16Z |
|  3 |    241 → 24.1 |           25 |           0 | 2025-01-10T09:03:16Z |
|  4 |             0 |            0 |           0 | 2025-01-10T08:17:02Z |
|  5 |             0 |            0 |           0 | 2025-01-10T08:02:02Z |
|  6 |             0 |            0 |           0 | 2025-01-10T07:47:02Z |
|  7 |             0 |            0 |           0 | 2025-01-10T07:32:02Z |
|  8 |             0 |            0 |           0 | 2025-01-10T07:17:02Z |

The 15-minute spacing is exactly the `AT+CLOCKLOG=1,65535,15,8` setting quoted with the JSON example. Record 1 is the newest. Records 4–8 are zero because the log had only three samples at capture time (or the probes were not fitted for those slots).

### A minimal decoder

```python
import struct, datetime

SENSORS = ['PH01', 'ECK1', 'ECK10', 'ORP', 'DO1', 'TS1']   # index = bit number
DIV = {'TS1': 10.0, 'ECK1': 1.0, 'PH01': 100.0}   # confirmed by the manual's sample

def decode_hex(h):
    b = bytes.fromhex(h)
    out = dict(imei=b[0:8].hex()[1:], imsi=b[8:16].hex()[1:],
               model=b[16], fw=b[17], battery_mv=struct.unpack('>H', b[18:20])[0],
               signal=b[20], interrupt=b[21], interrupt_level=b[22],
               sensor_flag=b[24])
    # manual bit order: bit5 TS1, bit4 DO1, bit3 ORP, bit2 ECK10, bit1 ECK1, bit0 PH01
    fitted = [SENSORS[i] for i in range(5, -1, -1) if b[24] & (1 << i)]
    off = 25
    for name in fitted:
        raw = struct.unpack('>H', b[off:off + 2])[0]; off += 2
        out[name] = raw / DIV.get(name, 1.0)
    out['time'] = datetime.datetime.utcfromtimestamp(
        struct.unpack('>I', b[off:off + 4])[0]).isoformat() + 'Z'
    off += 4 + 12                                   # latitude, longitude, gps time
    recs = []
    while off + 10 <= len(b):
        r = {'t': datetime.datetime.utcfromtimestamp(
            struct.unpack('>I', b[off + 6:off + 10])[0]).isoformat() + 'Z'}
        p = off
        for name in fitted:
            r[name] = struct.unpack('>H', b[p:p + 2])[0] / DIV.get(name, 1.0); p += 2
        recs.append(r); off += 10
    out['history'] = recs
    return out
```

Two cautions on that code. It assumes the flag byte is at offset 24 — the manual's text describes the sensor flag as one byte but the worked sample has an extra `00` byte before it, which the WQS-NB sibling page calls the "flag" byte; check offset 23 and 24 on your own first frame. And the scale factors for `DO1`, `ORP` and `ECK10` are **not** demonstrated in the manual's sample, so confirm them against a reference instrument before they reach a dashboard.

### Cross-checking the JSON sample

The JSON example (uplink 09:11:18Z) and the HEX example (09:43:08Z) were captured at different moments, so they cannot be compared value-for-value. Note that the JSON history arrays carry three values per record _even when the later records are all zero_, and the ThingSpeak field list has no pH/EC/ORP slot. Keep a per-type decoder if a fleet mixes payload types.

### AT command reference and practical configuration recipes

### Command groups

| Group            | Commands                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| General          | `AT`, `AT?`, `AT+CFG`, `AT+MODEL`, `ATZ`, `AT+DEUI`, `AT+CFGMOD`, `AT+SLEEP`, `AT+PWORD`, `AT+FDR`, `AT+FDR1`                                             |
| Network / server | `AT+SERVADDR`, `AT+APN`, `AT+PRO`, `AT+TDC`, `AT+RXDL`, `AT+CSQTIME`, `AT+IOTMOD`, `AT+QBAND`, `AT+IPTYPE`, `AT+TLSMOD`, `AT+DNSCFG`, `AT+GDNS`, `AT+QSW` |
| MQTT             | `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`                                                                                |
| CoAP             | `AT+URI1` … `AT+URI8`                                                                                                                                     |
| Measurement      | `AT+GETSENSORVALUE`, `AT+5VT`, `AT+INTMOD`, `AT+CLOCKLOG`                                                                                                 |
| Calibration      | `AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALNTU`, `AT+CALZD2`, `AT+CALZD4`                                                                                |
| GNSS             | `AT+GPS`, `AT+GNSST`, `AT+GTDC`                                                                                                                           |
| Diagnostics      | `AT+LDATA`, `AT+GETLOG`, `AT+CDP`, `AT+DOWNTE`, `AT+BKDNS`                                                                                                |

### What the important ones do

| Command               | Purpose                                | Notes from the manual                                                    |
| --------------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| `AT+PRO=a,b`          | Transport and payload type             | 1 CoAP, 2 UDP, 3 MQTT, 4 TCP; 0 HEX, 5 JSON, 1 ThingSpeak, 3 ThingsBoard |
| `AT+TDC`              | Uplink interval in seconds             | Default 7200 s (2 h); downlink `0x01`                                    |
| `AT+RXDL`             | Receive window in ms                   | `AT+RXDL=1000` = 1 s; downlink `0x03`                                    |
| `AT+5VT`              | Extension time of the +5 V output      | `AT+5VT=2000` = 2000 ms; downlink `0x05`                                 |
| `AT+INTMOD`           | External trigger mode                  | 0 input/disabled, 1 both edges, 2 falling, 3 rising; downlink `0x06`     |
| `AT+CLOCKLOG=a,b,c,d` | Local sampling log                     | see the dedicated section below; downlink `0x08`                         |
| `AT+CSQTIME`          | Network search time (minutes)          | `AT+CSQTIME=10`; downlink `0x13`                                         |
| \`AT+CALPH=4          | 6                                      | 9\`                                                                      |
| \`AT+CALORP=86        | 256\`                                  | ORP calibration                                                          |
| \`AT+CALEC=1          | 10\`                                   | EC calibration                                                           |
| `AT+CALNTU=0…10`      | Turbidity calibration for TS1          | 0, 200, 400, 600, 800, 1000 NTU                                          |
| \`AT+CALZD2=0         | 2\`                                    | TS200 calibration                                                        |
| \`AT+CALZD4=0         | 4\`                                    | TS4000 calibration                                                       |
| `AT+BKDNS=a,b,c`      | Static DNS fallback (firmware ≥ 1.1.1) | `AT+BKDNS=1,0,<ip>,<port>`                                               |
| `AT+DOWNTE=0,1`       | Downlink debug                         | Shows raw downlink text in the console                                   |
| `AT+CDP`              | Read or clear cached records           | Up to 32 groups of 100 bytes on sibling pages                            |
| `AT+GETLOG`           | Print the uplink log                   | First diagnostic for "no data"                                           |

### Calibration procedure (AT commands only)

The manual is explicit that calibration commands have **no downlink equivalents**. For each buffer: put the probe in the calibration liquid, **restart the device**, send the command, and wait for `OK`. The manual's own step order for pH is 9.18 → 6.86 → 4.00, and the three-point sequence lives in §4.1.6 while the command table is in §3.24.

```
AT+CALPH=9      # 9.18 buffer
AT+CALPH=6      # 6.86 buffer
AT+CALPH=4      # 4.00 buffer
AT+CALORP=86    # 86 mV
AT+CALORP=256   # 256 mV
AT+CALEC=1      # 1413 uS/cm
AT+CALEC=10     # 12.88 mS/cm
AT+CALNTU=0     # TS1, 0 NTU
AT+CALNTU=2     # TS1, 200 NTU
AT+CALZD2=0     # TS200, 0 NTU
AT+CALZD2=2     # TS200, 200 NTU
AT+CALZD4=0     # TS4000, 0 NTU
AT+CALZD4=4     # TS4000, 4000 NTU
```

**Flagged conflict.** §3.27 prints `AT+CALZD2=0|2` and `AT+CALZD4=0|4`, while §4.5.5 prints `AT+CALZD2=1` (200 NTU) and `AT+CALZD4=1` (4000 NTU). Trust the command table in §3.27 but verify the response with `AT+GETSENSORVALUE` in the buffer before you trust the slope.

### Downlinks, clock logging, alarms and report-on-change

### Downlink command set

Downlinks are **command code + argument bytes**, injected by the broker, UDP listener or CoAP server in the same encoding as the uplink. They arrive during the receive window set by `AT+RXDL`, and the device confirms them on the next uplink.

| Code   | Length  | Example payload               | Effect                                                                                                    |
| ------ | ------- | ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| `0x01` | 3 bytes | `01 00 A8 C0`                 | `AT+TDC=43200` — 12 h uplink interval                                                                     |
| `0x03` | 3 bytes | `03 00 03 E8`                 | `AT+RXDL=1000` — 1000 ms receive window                                                                   |
| `0x04` | —       | `04 FF`                       | `ATZ` — reset the MCU (the manual prints the code as "0x04FF" without a length byte; check the raw bytes) |
| `0x05` | 3 bytes | `05 00 07 D0`                 | `AT+5VT=2000` — 2000 ms +5 V extension                                                                    |
| `0x06` | 3 bytes | `06 00 00 01` / `06 00 00 03` | `AT+INTMOD=1` (both edges) / `=3` (rising edge)                                                           |
| `0x07` | 1 byte  | `07 00` / `07 01`             | `AT+MQOS=0` / `=1`                                                                                        |
| `0x08` | 5 bytes | `08 01 FFFF 0F 08`            | `AT+CLOCKLOG=1,65535,15,8`                                                                                |
| `0x09` | 2 bytes | `09 00 00` / `09 01 02`       | `AT+TLSMOD=0,0` / `=1,2`                                                                                  |
| `0x10` | 2 bytes | `10 00 1E`                    | `AT+GNSST=30` — 30 s GNSS open time                                                                       |
| `0x11` | 1 byte  | `11 01`                       | `AT+GPS=1` — GPS on                                                                                       |
| `0x12` | 3 bytes | `12 00 00 18`                 | `AT+GTDC=24` — GNSS interval 24 h                                                                         |
| `0x13` | 1 byte  | `13 0A`                       | `AT+CSQTIME=10` — 10 min search time                                                                      |
| `0xF1` | 1 byte  | `F1 00` / `F1 01`             | TS200 calibration: 0 NTU / 200 NTU (§4.5.5)                                                               |
| `0xF2` | 1 byte  | `F2 00` / `F2 01`             | TS4000 calibration: 0 NTU / 4000 NTU (§4.5.5)                                                             |

There are **no downlinks** for the pH, ORP, EC or TS1 calibration commands (`AT+CALPH`, `AT+CALORP`, `AT+CALEC`, `AT+CALNTU`) and none for `AT+BKDNS`. The manual notes that when writing a downlink payload there must be **no spaces between bytes** — the spaced examples above are for readability.

### Clock logging (`AT+CLOCKLOG`) in detail

`AT+CLOCKLOG=a,b,c,d`:

* **a** — 0 to disable, 1 to enable.
* **b** — first sampling start second, range 0–3599, or **65535** to start after the node attaches and sends its first packet.
* **c** — sampling interval, 0–255 minutes.
* **d** — how many entries to include in each `AT+TDC` uplink, maximum 32.

The manual's worked example, `AT+CLOCKLOG=1,65535,1,5`, means: after the first packet, sample every minute, and attach the last five memory records to each uplink. Disable with `AT+CLOCKLOG=1,65535,0,0`. The downlink equivalent is `0x08` followed by five bytes: `08 01 FFFF 0F 08` is `AT+CLOCKLOG=1,65535,15,8` and `08 01 04B0 0F 08` is `AT+CLOCKLOG=1,1200,15,8`.

Two cautions from the manual: **synchronise the server time before enabling clock logging**, because if the time is not synchronised the command only takes effect after a node reset; and keep the depth (`d`) consistent with your decoder — the JSON example uses eight entries and the HEX sample carries eight 10-byte records, but the command allows up to 32.

![Clock-logging screenshot: AT+CLOCKLOG=1,65535,15,8](https://docs.dragino.com/assets/images/image-20240315141254-1-47df85d5954b0ea8fef9245801364c45.png)

_The clock-logging command in the console and the resulting history entries in the JSON uplink._

![Clock-log sample entries in a JSON message](https://docs.dragino.com/assets/images/image-20250111134736-5-59181ee05d3aba2679d3af1a2b8b4406.png)

_Each JSON entry 1-8 is \[Tur, EC\_K1, PH, sampling time] for the sample the manual captured._

![Powering the BG95 modem on and off with AT+QSW](https://docs.dragino.com/assets/images/image-20250111135034-6-e9d68e1e3aae5c7ab48cbd425b05a662.png)

_AT+QSW switches the BG95 module; use it after manual modem commands have left the radio on._

![Historical records query with AT+CDP](https://docs.dragino.com/assets/images/image-20250111135152-7-9b7ed25202aa3c7286e3fb38db6cafc2.png)

_AT+CDP reads (or clears) the cached records the node keeps when an uplink could not be delivered._

![Uplink log query with AT+GETLOG](https://docs.dragino.com/assets/images/image-20250111135224-8-a6e60f84efd410259a32d874e61c11c0.png)

_AT+GETLOG is the fastest first diagnostic when a server reports no data: it prints what the MCU actually sent._

### Downlink hygiene for a fleet

Change one parameter per downlink and confirm it in the next uplink; leave `AT+DOWNTE=0,1` (downlink debug) off in production; and remember that a sleeping NB-IoT module will not hear a message sent between receive windows.

### Power budget and battery-life planning

### Battery budget arithmetic

The `-CB` pack is 8500 mAh Li-SOCl₂. The manual quotes **10 µA stop** and **350 mA transmit** at 3.3 V; the BG95 attach sequence sits on top:

`average current ≈ sleep + (attach + TX + RX + probe sampling energy) / interval`

The probe count multiplies the sampling energy — the FAQ says consumption rises with **each additional sensor**. Illustrative arithmetic for one probe and a 2 s transmit pulse:

|   Uplink interval | Assumed charge per cycle | Charge per day | Indicative life from 6800 mAh usable |
| ----------------: | -----------------------: | -------------: | -----------------------------------: |
|        15 minutes |               \~0.40 mAh |       \~38 mAh |                           \~6 months |
|            1 hour |               \~0.40 mAh |      \~9.6 mAh |                          \~1.9 years |
| 2 hours (default) |               \~0.40 mAh |      \~4.8 mAh |                          \~3.9 years |
|           6 hours |               \~0.40 mAh |      \~1.6 mAh |                             >4 years |

These are **not** Dragino warranty figures: the 0.40 mAh per-cycle assumption bundles attach, transmit, listen and one probe reading, and a marginal site (long `AT+CSQTIME`, repeat attaches, cold temperature) can easily double it. Measure one cycle with a current logger or bench supply if the service life is contractual, and add the probe count as a multiplier on the sampling part.

### External supply for multi-probe builds

FAQ §6.1 is the most important power paragraph in the manual. It says external power is **strongly recommended** when the battery is depleted, when operating 2–3 sensors, or for extended monitoring. The connection method is: **disconnect the battery wires**, then connect a **3.3 V / 2 A** supply to the battery terminals. The FAQ shows a compatible adapter and the connector type.

![Recommended external 3.3 V / 2 A power adapter for WQS-CB](https://docs.dragino.com/assets/images/1750239222397-509-8dd374d4306db88c511144bda5800c62.png)

_Dragino FAQ 6.1 recommends a 3.3 V / 2 A external supply connected to the battery terminals when running two or three probes._

![Battery terminal connector type](https://docs.dragino.com/assets/images/image-20230131145708-3-2ced605a1c9e5f99800919cf4eaf631d.png)

_The two-wire battery connector: disconnect the cell before connecting the external supply to the same terminals._

### Solar variant (`-CS`)

The `-CS` is a **solar panel plus a 3000 mAh rechargeable Li-ion** build in a different enclosure. FAQ §6.2 warns that a protected Li-ion cell may show no LED until the panel sees direct sunlight. Treat the panel, controller and battery as monitored parts: if the panel fails, the node goes silent in days.

### Power-saving settings that matter

`AT+TDC` is the dominant lever. `AT+CSQTIME` trades charge for network search in marginal coverage, `AT+RXDL` lengthens every listen window, and `AT+CLOCKLOG` powers the probes on its own schedule — a one-minute log with three probes dominates the budget at any uplink interval.

### Deployment, installation and scientific placement

### Where to put the probes

The probes are the measurement; the box is only the radio. Mount the main unit above the water line in a cabinet or on a pole, with the antenna clear of metalwork, and hang the probes so the sensing heads see representative flow and no trapped air. The pH and ORP probes are designed for **submerged or in-pipe** installation using their **3/4-inch thread**; the pH installation drawing shows both a submerged (still well) arrangement and a pipeline tee.

![DR-PH01 pH probe dimensions](https://docs.dragino.com/assets/images/image-20240715181651-3-93d55130c79ebdf3a79aab9f9549a6be.png)

_Mechanical drawing of the DR-PH01: the 3/4-inch mounting thread and the sensing bulb geometry._

![DR-PH01 submerged installation](https://docs.dragino.com/assets/images/image-20240715181933-4-0d4be282efdf30a0ef76975ac3182737.png)

_Submerged installation: the probe lead passes through a waterproof pipe and the 3/4-inch thread is sealed with PTFE tape; the cable entry must stay above water._

![DR-PH01 pipeline installation](https://docs.dragino.com/assets/images/image-20240715182122-6-fa2577e2e01be9ec682bda2f620fad6e.png)

_Pipeline installation: the probe is screwed into a tee in the pipe; the manual warns not to power the probe while connecting it._

### Probe-specific placement and maintenance

**pH (`DR-PH01`).** Double salt-bridge reference, IP68 to 0.6 MPa. Keep the glass bulb wet (the protective bottle holds pH 4.00 buffer in 250 ml pure water plus 3 M KCl), shake out bubbles and rinse with deionised water before reading. Recalibrate every three months in service. If response slows, revive in 0.1 M HCl for 24 h then 3.3 M KCl for 24 h.

**EC (`DR-ECK1.0` / `DR-ECK10.0` / `DR-EC200`).** Match the probe constant to the water: K1 to 2000 µS/cm, K10 to 20 mS/cm, EC200 for seawater and brine. The manual states plainly that ECK1 and ECK10 **cannot be used in seawater** — use the EC200 there. Keep the electrode surfaces clean of oil and biofilm; agitation is what moves the reading.

**ORP (`DR-ORP1`).** Platinum electrode, −1999 to +1999 mV, ±3 mV. ORP probes usually need no routine calibration but should be checked against a standard solution when a reading is doubtful. The same storage and revive rules as pH apply (3.3 M KCl, 0.1 M HCl, toothpaste on an oxidised platinum face).

**Dissolved oxygen (`DR-DO1`).** Fluorescence type, no electrode consumption. It measures 0–20 mg/L and 0–50 °C with automatic temperature and pressure compensation, is rated to 6 bar and is usually supplied with 5–24 V. Do not let the fluorescent cap dry out; keep bubbles out of the measuring cell in pipeline installations.

**Turbidity (`DR-TS1` / `DR-TS200` / `DR-TS4000`).** 90° scattered-light optical probe, infrared LED, IP68, 5 m cable by default. It can be immersed directly; clean the optical window regularly and keep direct sunlight off the sample.

**Residual chlorine (`DR-CL-2ML` / `DR-CL-10ML`).** Needs a **flowing** sample: 30–60 L/h, pH 4–9, and no bubbles on the measurement end. Service life about one year; keep the platinum ring bright and clean it with dilute HCl or a little detergent as the manual describes.

### Soak, commissioning and documentation

Every probe gets the manual's **two-hour soak** in the target water before a reading is believed, and every probe's protective cap and blue foam is removed first. Record the probe serial numbers, calibration date, the buffer lots used, the date of the last maintenance clean and the depth at which the probe sits. A water-quality record without a calibration date is not defensible.

### Acceptance test and field checklist

### Acceptance test and field checklist

**Bench, before the site visit**

* Device powers up: JP2 fitted, ACT > 3 s, green LED five flashes, 12 s OTA window, blue LED power-on flash.
* SIM fitted, APN set and the node attached; the test uplink reports a usable signal index (loads of 20–31 preferred).
* `AT+CFG` captured and stored with the site record.
* `AT+GETSENSORVALUE` returns a plausible value for **each** fitted probe; the sensor flag in a test uplink matches the probes physically present.
* Probe readings move in the expected direction: breathe on a DO probe or place pH in buffer and watch the value change.
* Calibration accepted (`OK`) for each probe in its buffer and the slope re-checked in a second buffer.
* One uplink decoded end-to-end with the decoder in this guide; `AT+LDATA` matches the broker message byte for byte.
* Clock-log arrays decode if enabled; the timestamps are in UTC and spaced by the configured interval.
* Downlink tested: change `AT+TDC` by downlink and confirm the new value in the following uplink.

**Site, before sign-off**

* Enclosure above the water line, glands below the box, drip loop in every cable.
* Antenna clear of metal, cable not kinked, connector hand-tight.
* Probe heads fully immersed at the intended depth, no bubbles, flow across the sensor as specified for that probe type.
* Two-hour soak completed before the first accepted data point.
* The first 24 hours of uplinks reviewed for missing frames, unexpected interrupt uplinks or battery droop.
* Records filed: site, coordinates, IMEI, IMSI, SIM ICCID, the firmware byte from a test frame, `AT+CFG`, probe serials, buffer lots, calibration dates, commissioned-by.

### Troubleshooting

### Fault isolation order

1. **Confirm the device is awake.** Press ACT for 1–3 seconds and watch the LED. If there is no LED action, check battery voltage, the battery connector/polarity and the enclosure's power switch or jumper. Do not repeatedly press ACT while the battery is visibly low; a cellular transmit pulse can brown out a weak cell.
2. **Confirm the SIM and APN.** Reseat the nano-SIM with power off, confirm the carrier's NB-IoT/LTE-M plan and APN, and query the current APN. Test the SIM in a second device only if you have one; a handset cannot prove an NB-IoT attach.
3. **Confirm RF.** Check that the antenna is fitted, undamaged and connected to the correct port. Query signal state and serving-cell information. If the signal is absent, move the antenna outside the cabinet, try a different position/orientation, and verify that the selected band is supported by the local operator. Band lock is a diagnostic tool: a wrong lock can turn a usable site into a dead one.
4. **Confirm server configuration.** Read back `AT+PRO`, `AT+SERVADDR`, MQTT credentials/topics, CoAP URI options, TLS mode and payload type. A wrong port, a TLS mismatch or a subscribe-only broker account will look exactly like a radio failure from the sensor side.
5. **Confirm the payload contract.** Capture `AT+LDATA` or the raw server message. Decode it with the model-specific table in this guide. Check units, endianness, signed values, scaling, timestamps and optional fields. A correctly received but misdecoded frame is a server bug, not a sensor fault.
6. **Confirm the listen/downlink path.** Send a deliberately harmless configuration query and observe the next uplink. If downlinks never arrive, check the device's receive time, the broker's publish topic, the server's ACL and whether the node is in sleep at the publish instant.
7. **Confirm the power budget.** If the device worked at a short commissioning interval and then disappeared, calculate the production interval and check for failed attaches, repeated alarms, increased sampling or a weak cell. Restore a conservative interval and test with a fresh battery.
8. **Escalate with evidence.** Send Dragino support the model, firmware, full `AT+CFG`, `AT+GETLOG`, IMEI/IMSI (redacted as your policy requires), a raw payload, the exact server command and a clear description of the test. "No data" without the raw frame and configuration is difficult to diagnose.

### Particular checks for WQS-CB / WQS-CS

### "The transmitter sends but a probe reads zero"

The sensor flag is the tell. Decode the last frame: if the bit for the probe you fitted is not set, the firmware never recognised the probe, and the value slot is absent or zero. Check the 1-to-3 splitter seating, A/B/GND wiring, the probe's own supply and address, and whether the probe was plugged in while the node was powered (it should not be). Reboot the node after fixing the wiring.

### "The reading is plausible but wrong"

* **pH offset or slow response** — stale calibration, bubbles on the bulb, or a dry electrode. Rehydrate in 3 M KCl, recalibrate in fresh 4.00/6.86/9.18 buffers.
* **EC reading ten times off** — you fitted a K10 probe where the firmware expects a K1 (or vice versa). The flag identifies the slot (`ECK1` vs `ECK10`); match the probe to the slot.
* **EC reading in seawater** — ECK1/ECK10 are not for seawater; use EC200.
* **Turbidity pinned at zero or full scale** — wrong turbidity model selected for the calibration command (`AT+CALNTU` is for TS1 only; `AT+CALZD2`/`AT+CALZD4` for TS200/TS4000), or a dirty optical window.
* **DO reading drifts** — bubbles in the measuring cell, a dry fluorescent cap, or no temperature/pressure compensation reference.
* **ORP near zero** — a fouled platinum ring. Clean, then re-check against an ORP standard.

### "Battery dies in weeks"

Count the probes and read `AT+CLOCKLOG`. Two or three probes, a one-minute log and a short `AT+TDC` is the usual cause. Move to the external 3.3 V / 2 A supply the FAQ recommends, or restore a 2 h interval and disable the clock log until it is needed.

### "No data at the server at all"

Work the generic fault-isolation list above first (awake, SIM, RF, server settings, payload contract, downlink path, power). Then capture `AT+LDATA` and `AT+GETLOG` — they show what the MCU actually sent. A frame that is in `AT+LDATA` but absent at the broker is a network/credentials problem; a frame that is absent from `AT+LDATA` is a device problem.

### "Sensor calibration command returns nothing"

The calibration commands require the probe to be in the buffer **and** the device to have been restarted. Send the command after the restart, wait for `OK`, and confirm the change with `AT+GETSENSORVALUE` in the same buffer. Calibration has no downlink equivalent, so it cannot be done remotely.

### FAQ and purchasing disambiguation

**Is the WQS-CB a sensor on its own?** No. It is a transmitter; you must order at least one probe (`DR-PH01`, `DR-ECK1.0`, etc.) on a separate line.

**Can I connect three different probe types at once?** Yes — the manual says 1 to 3 probes from EC, pH, DO, ORP, TS, CL and COD, using the 1-to-3 splitter. The manual's own FAQ recommends external 3.3 V / 2 A power for 2–3 probes.

**How do I know which value is which in the payload?** The sensor flag byte, bits 5…0: TS1, DO1, ORP, ECK10, ECK1, PH01. In JSON the keys tell you the three most common probes, but the JSON example does not enumerate all six, so read the HEX flag or the log arrays.

**What is the difference between WQS-CB, WQS-NB, WQS-LS and WQS-LB?** `-CB` is BG95-NGFF (NB-IoT + LTE-M), 8500 mAh; `-CS` is the solar version of the same radio. `-NB`/`-NS` are the NB-IoT-only BC660K-GL builds (and the ones the retailer workbook actually prices); `-LB`/`-LS` are LoRaWAN and are not covered by any AT command or payload in this guide.

**The workbook prices a WQS-NB but not a WQS-CB — can I just order the NB?** Only if NB-IoT only is acceptable. The NB variant has its own payload (its HEX includes a per-sensor internal temperature that the CB sample does not) and different firmware. If the deployment needs LTE-M fallback or the CB band set, order the `WQS-CB`.

**Does the WQS-CB support LoRaWAN?** No — no DEVEUI, AppEUI, AppKey, FPort, TTN or ChirpStack. The LoRaWAN product is `WQS-LB`.

**Does the device have an alarm?** There is an external interrupt input (`AT+INTMOD`) that can trigger an immediate uplink, and the payload carries `interrupt` / `interrupt_level`. There is no threshold alarm command documented for this product; do threshold alarms on the server.

**Is GNSS included?** It is supported and off by default; enable with `AT+GPS=1` and set the interval with `AT+GTDC`. A zero latitude/longitude and a 1970 GPS timestamp mean "not enabled / no fix".

**Can a probe be left in the water permanently?** Yes for the IP68 probes, subject to maintenance — pH and ORP need periodic cleaning and calibration; the residual-chlorine probe has an expected life of about a year.

### Downloads, official sources and flagged documentation conflicts

### Official sources used for this guide

| Resource                                                                  | Link                                                                                           |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Dragino documentation centre — WQS-CB/CS                                  | https://docs.dragino.com/docs/NB-IoT/water-quality-sensors/wqs-cb/                             |
| Dragino wiki — WQS-CB/CS                                                  | https://wiki.dragino.com/docs/NB-IoT/water-quality-sensors/wqs-cb/                             |
| Dragino documentation centre — WQS-NB (sibling, payload cross-check)      | https://docs.dragino.com/docs/NB-IoT/water-quality-sensors/wqs-nb/                             |
| Dragino product page — WQS-NB                                             | https://www.dragino.com/products/water-air-quality-sensor/item/346-wqs-nb.html                 |
| Dragino documentation centre — WQS-LB (LoRaWAN sibling, not this product) | https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/wqs-lb/ |
| Firmware and changelog                                                    | Firmware download link on the WQS-CB/CS documentation page                                     |
| OTA update via BLE                                                        | BLE OTA instruction linked from §7 of the manual                                               |
| UART TTL firmware update                                                  | UART update instruction linked from §7 of the manual                                           |

All values in this guide are taken from the WQS-CB/CS documentation page as published at the review date. No hardware testing was performed. The retailer snapshot is taken from the Dragino retailer comparison workbook dated **18 December 2026**.

### Documentation conflicts and things to confirm with Dragino

1. **No WQS-CB/CS row in the retailer workbook.** The workbook prices `WQS-NB`/`WQS-NS` and the LoRaWAN `WQS-LB`/`WQS-LS` only. A `-CB` quotation must be requested separately, and the `-NB` price must not be used as a proxy for it.
2. **NB-IoT band list.** The feature line lists B71; the detailed table lists B17 and B70 and omits B71. Confirm the band list of the shipped firmware.
3. **Sensor set in JSON vs HEX.** The JSON sample shows only `Tur`, `EC_K1` and `PH`, the ThingsBoard sample adds `DO`, and the HEX description says the full order is TS1, DO1, ORP, ECK10, ECK1, PH01. The JSON key set is therefore not a reliable indicator of which probes are enabled.
4. **History tuple length.** Type 5 history entries are `[Tur, EC_K1, PH, time]` (4 values); the ThingsBoard Type 3 entries are `[a, b, time]` (3 values). Confirm what your firmware emits before writing a parser.
5. **An extra byte before the sensor flag in the HEX sample.** The text describes one sensor-flag byte but the worked sample carries a `00` "flag" byte then `23`; the WQS-NB page explicitly calls out two bytes ("flag and sensor flag").
6. **Internal temperature per sensor.** The WQS-NB page states that since firmware v1.1.0 the internal temperature of the PH01, ECK1.0, ECK10.0 and DO1 probes is added to the HEX payload — the WQS-CB sample at the same firmware byte `0x6E` has no such values. Confirm whether your `-CB` firmware includes them.
7. **Turbidity calibration command values.** §3.27 uses `AT+CALZD2=0|2` and `AT+CALZD4=0|4`; §4.5.5 uses `AT+CALZD2=1` and `AT+CALZD4=1` for the 200/4000 NTU points.
8. **Reset downlink format.** §3.6 prints "Downlink Commands: 0x04FF" without a length byte.
9. **Probe supply voltage.** Probe sheets say 7–30 V (10–30 V for turbidity, 5–24 V for DO) while the node exposes 2.6–3.6 V and +5 V controllable outputs and FAQ §6.1 recommends a 3.3 V / 2 A supply.
10. **Enclosure IP rating** for the main unit is not published (only the probes' IP68 is stated), and the printed packing figures (13.0 × 5 × 4.5 cm, 150 g) match several sibling `-CB` pages, so they look templated.
11. **Two-hour soak.** The manual states readings are inaccurate until the probe has been in the water for two hours, with the protective cap and blue foam removed.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [PS-CB / PS-CB-NA analogue and pressure node](dragino-ps-nb-iot-pressure-level.md) · [CPL03-CB pulse and contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [SE0X-CB multi-probe soil transmitter](dragino-se0x-nb-iot-multi-probe-soil.md) · [SW3L-CB flow sensor](dragino-sw3l-nb-iot-flow-sensor.md) · [SN50v3-CB sensor node](dragino-sn50v3-nb-iot-sensor-node.md)
