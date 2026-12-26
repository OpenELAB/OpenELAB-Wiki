---
description: >-
  Dragino SN50v3-CB NB-IoT/LTE-M sensor node guide: all ten CFGMOD working modes
  (DS18B20, SHT20/31, 3x ADC, HX711 weight, pulse count, 3 interrupts,
  LIDAR-Lite V3HP/ultrasonic distance, TMP117), model
keywords:
  - Dragino SN50v3-CB
  - SN50v3-CB payload
  - SN50v3-CB AT commands
  - SN50v3-CB manual
  - SN50v3-CB CFGMOD
  - SN50v3-CB modes
  - SN50v3-CB datasheet
  - SN50v3-CB price
  - SN50v3-CB battery
  - SN50v3-CB JSON decoder
  - SN50v3-CB HX711
  - SN50v3-CB DS18B20
  - SN50v3-CB distance mode
  - SN50v3-CB pulse count
  - SN50v3-CB downlink
  - NB-IoT sensor node
  - SN50v3-CB 49 byte payload
  - SN50v3-CB ThingsBoard
  - SN50v3-CB clock log
  - SN50v3-CB ADC
---

# Dragino SN50v3-CB NB-IoT Sensor Node: 10 Modes, Wiring and Payloads

{% hint style="info" %}
**The SN50v3-CB is Dragino's general-purpose battery sensor node: an STM32L072 host board with a Quectel BG95-NGFF NB-IoT/LTE-M modem, an 8500 mAh Li-SOCl₂ pack and a terminal block for your own sensors.** **Nothing is measured until you pick a working mode.** `AT+CFGMOD` selects one of ten firmware modes — DS18B20 / SHT20-31 / ADC / interrupts / pulse counting / HX711 load cell / LIDAR-Lite or ultrasonic distance / TMP117 — and the payload layout changes with the mode. The HEX model byte is `0x4C`; the sample frames carry firmware `0x6E` (110 = v1.1.0). **Sibling parts share the name: `-CB` is BG95 NB-IoT + LTE-M, `-CS` is the solar Li-ion build, `-NB` is the NB-IoT-only BC660K-GL, and `-LB`/`-LS` are LoRaWAN — the workbook prices all of them, so read the suffix before comparing.**
{% endhint %}

### What the Dragino SN50v3-CB NB-IoT/LTE-M Sensor Node are — and what they are not

The **Dragino SN50v3-CB NB-IoT/LTE-M Sensor Node** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes, gland sizes and the box

The node is ordered as **`SN50v3-CB-XX-YY`**. §9 of the manual prints the part number as `SN50v3-CB-XX` and then defines **two** variable fields, so the second one is the gland hole:

| Field | Value | Meaning                                                                                                           |
| ----- | ----- | ----------------------------------------------------------------------------------------------------------------- |
| `XX`  | `GE`  | General version. No SIM card in the box, no pre-pointed server: fit a nano-SIM, set the APN, choose the protocol. |
| `XX`  | `1T`  | 1NCE SIM pre-installed (10 years, 500 MB) and the node pre-configured to the ThingsEye platform.                  |
| `YY`  | `M12` | Cable-gland hole M12 — the smallest entry, for a thin sensor cable.                                               |
| `YY`  | `M16` | Cable-gland hole M16.                                                                                             |
| `YY`  | `M20` | Cable-gland hole M20 — the largest entry, for a multi-core or HX711 harness.                                      |

**The gland is part of the part number, not an accessory.** A node ordered with M12 will not accept an M20 gland without rework, and the cable you intend to run through it (a 3-wire DS18B20 lead is thin, a load-cell 4-wire shield is not) decides which you need. Quote the full code — `SN50v3-CB-GE-M12` — on the purchase order and in the asset register. The manual's §9 heading shows only the first placeholder, so confirm the second field with the distributor if the quotation looks truncated.

### What the four suffixes mean

| Suffix              | Radio                                     | Battery                                                | Notes                                                       |
| ------------------- | ----------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------- |
| `SN50v3-CB`         | BG95-NGFF — NB-IoT **and** LTE-M (Cat-M1) | ER26500 + SPC1520, 8500 mAh Li-SOCl₂, non-rechargeable | The subject of this page.                                   |
| `SN50v3-CS`         | Same NB-IoT/LTE-M radio                   | Solar-panel + rechargeable Li-ion                      | Larger carton (195 × 125 × 55 mm, 310 g) — the solar build. |
| `SN50v3-NB`         | BC660K-GL — NB-IoT only                   | 8500 mAh Li-SOCl₂                                      | Cheap sibling; no LTE-M fallback.                           |
| `SN50v3-LB` / `-LS` | LoRaWAN (EU868 etc.)                      | Li-SOCl₂ / solar Li-ion                                | A LoRaWAN end device — no SIM, no BG95, different payload.  |

Payloads, AT sets and model bytes differ between the cellular and LoRaWAN lines. A decoder written for the `-LB` will not read a `-CB` frame, and an NB-IoT-only `-NB` decoder should not be reused without checking the model byte.

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing in the workbook                                                     | SKU                   |          ex-VAT | incl. VAT |
| --------------------------------------------------------------------------- | --------------------- | --------------: | --------: |
| SN50v3-CB — NB-IoT/LTE-M digital sensor node (Antratek)                     | `SN50v3-CB-GE-M12`    |          €59.95 |    €71.34 |
| SN50v3-CB-GE-M12 at EXP-Tech                                                | `EXP-R51-291`         |          €53.50 |         — |
| SN50v3-NB — NB-IoT digital sensor node (Antratek)                           | `SN50v3-NB-GE-M12`    |          €49.95 |    €59.44 |
| SN50v3-NB with SIM card (Antratek)                                          | `SN50v3-NB-1T-M12`    |          €69.95 |    €83.24 |
| SN50v3-NB at EXP-Tech (M12)                                                 | `SN50V3-NB-GE-M12`    |          €46.80 |         — |
| SN50v3-CB — NB-IoT/LTE-M digital sensor node (IoT-Shop listing without SKU) | `SN50v3 Sensor Node`  |               — |    €71.28 |
| SN50v3-CS — solar powered NB-IoT/LTE-M digital sensor node (Antratek)       | SKU not listed        |          €64.95 |    €77.29 |
| SN50v3-LB LoRaWAN (Antratek / EXP-Tech)                                     | `SN50v3-LB-EU868-M12` | €44.95 / €39.60 |    €53.49 |
| SN50v3-LS solar LoRaWAN (Antratek)                                          | `SN50v3-LS-EU868-M12` |          €49.95 |    €59.44 |

**Read the table as three price points, not one:** the `-CB` (BG95, NB-IoT + LTE-M) sits about €10 above the NB-IoT-only `-NB` at Antratek (€59.95 vs €49.95 ex-VAT), the 1NCE `-NB-1T` adds about €20 for the bundled SIM, and the solar `-CS` adds about €5 over the `-CB` at Antratek. The workbook records no `-CB` 1T row; if you want a pre-pointed `-CB`, ask the distributor, since the manual documents `1T` for it. The workbook note "Single listing / match not confirmed" applies to most of these rows — treat the numbers as a snapshot of three shops on one date, not as a price list.

### Packing, size, weight and identification

**Package includes:** SN50v3-CB NB-IoT/LTE-M sensor node × 1 and external antenna × 1. **No sensor is included** — DS18B20 probes, SHT20/SHT31 boards, load cells and distance sensors are user-supplied unless a bundle says otherwise. Carton: 170 × 80 × 55 mm, 250 g for the `-CB`; 195 × 125 × 55 mm, 310 g for the `-CS`.

**Identity.** The HEX model byte is `0x4C` and the firmware byte in every sample frame is `0x6E` = 110 = v1.1.0. The JSON `"Model"` field prints `"SN50V3-CB"` (capital V3) while the manual text writes "SN50v3-CB" — match case-insensitively. §2.3.2's prose still says the lower byte example is `0x64` = 100 = v1.0.0, which is the older frame description, not what the samples carry.

### Specifications, radio variants and supply design

### Host board, interfaces and supply

| Item                  | Value                                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Host MCU              | STM32L072 (Arm Cortex-M0+, 32 MHz, 192 KB Flash, 6 KB EEPROM, 20 KB RAM), STM32Cube HAL, open-source firmware            |
| Radio                 | Quectel **BG95-NGFF**, NB-IoT and LTE-M (Cat-M1)                                                                         |
| Supply                | 2.6 – 3.6 V (battery directly)                                                                                           |
| Operating temperature | −40 … +85 °C                                                                                                             |
| I/O                   | Battery output (2.6 – 3.6 V), +5 V controllable output, 3 × interrupt or digital IN/OUT, 3 × one-wire, 1 × UART, 1 × I²C |
| Configuration         | BLE 5.1 (recommended) or UART; six-digit serial access password                                                          |
| Firmware update       | BLE OTA (recommended) or UART TTL                                                                                        |
| Uplink                | MQTT, MQTTS, TCP, UDP or CoAP                                                                                            |

### Radio: BG95-NGFF bands — and the two band lists

The feature list in §1.2 gives **NB-IoT** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, **B71**, B85 and **LTE-M** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B26, B27, B28, B66, B85. The detailed §1.3 table gives NB-IoT B1 … B13, **B17**, B18, B19, B20, B25, B28, B66, **B70**, B85 — it adds B17 and B70 and **omits B71**, and it does not list B26/B27 for LTE-M. Both lists are on the same page. Before a design is frozen, ask Dragino which list matches the firmware you will receive, and confirm the operator's band in the country of installation is in it.

### Bands and the band command

The BG95 is steered with `AT+IOTMOD` (0 = eMTC/LTE-M, 1 = NB-IoT, 2 = both) and the band bitmask command `AT+QBAND=<eMTC_bandval>,<NB-IoT_bandval>`, or with the raw Quectel `AT+QCFG="band",…` form. Power the modem on with `AT+QSW` before Quectel-level commands and off again afterwards. Verify with `AT+QENG="servingcell"` from the BG95 command set. A wrong band lock is the commonest self-inflicted "no attach" on this family.

### Battery and power figures

| Parameter              | Value                                                       |
| ---------------------- | ----------------------------------------------------------- |
| Pack                   | ER26500 + SPC1520, Li-SOCl₂, **8500 mAh**, non-rechargeable |
| Self-discharge         | < 1 %/year at 25 °C                                         |
| Max continuous current | 130 mA                                                      |
| Max boost current      | 2 A for 1 second                                            |
| STOP mode              | 10 µA at 3.3 V                                              |
| Max transmit           | 350 mA at 3.3 V                                             |

Deep sleep means no network activity at all — the state the node ships in. Working mode attaches, samples, uplinks, listens and then returns to an IDLE state with the same draw as deep sleep.

### ADC: resolution, reference and the v3.3 divider

The ADC pins measure **0 to Vbat** against the STM32's internal reference and report millivolts. Anything above Vbat must be divided down externally or the pin can be damaged. The manual adds two warnings that matter:

* **Software minimum is 2.5 V.** "When battery lower than this value, device won't be able to send LoRa Uplink" — the sentence is a copy-paste from the LoRaWAN manual, but the 2.5 V floor is a real limit to check before blaming the server. (The specification section above quotes 2.6 V as the supply minimum.)
* **SN50 v3.3 hardware changed PA5.** From that board revision the PA5 position moved and "the collected voltage becomes one-sixth of the original". A board-revision-dependent scale factor of ×6 must be applied to PA5 readings on v3.3 and later — check the board silkscreen before writing the decoder.

§4 also says the ADC "monitors the voltage on the PA0 line", while the mode tables assign ADC channels to PA4, PA5 and PA8. Treat PA0 as stale text and wire to the pins named in the mode table for your firmware.

### Hardware, controls, SIM and enclosure

### Motherboard, jumper, boot switch and reset

The board is the standard Dragino `-CB` carrier with a terminal block for sensor leads. Four items decide whether it works:

* **JP2** — battery jumper. Fitting it powers the device.
* **SW1** — boot mode. `Flash` is the normal working position; `ISP` is the firmware-upgrade position, in which "device won't have any signal in this mode … LED won't work, firmware won't run". A board left in `ISP` looks completely dead.
* **Reset** — press to reboot the MCU.
* **SIM direction** — follow the arrow; a nano-SIM inserted against it is the commonest "no attach" after a wrong APN.

![SN50v3-CB motherboard pinout as labelled on the silkscreen](https://docs.dragino.com/assets/images/image-20240716143117-1-f20d3cce3408046bd3c4b7a1caa4e405.png)

_Figure 1.8-1: the silkscreen pin labels used throughout the manual and this guide._

![STM32L072 microcontroller pin mapping for the SN50v3-CB board](https://docs.dragino.com/assets/images/1766472069018-758-7759c89ce4383ebd6600502119850d75.png)

_Figure 1.8-2: the underlying STM32 GPIO map, for developers who need direct pin access._

The manual is explicit that all wiring instructions refer to the **silkscreen labels** of Figure 1.8-1, not to the MCU port names of Figure 1.8-2. When a mode talks about PA4, PA5, PA8, PB15, PB8, PB9 or PC13 it is naming the same physical terminal you see on the board.

### Button, LED and BLE behaviour

| Action on ACT | Behaviour                                                                                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Press 1 – 3 s | Sends an uplink if already attached; blue LED blinks once. BLE becomes active for configuration.                                                              |
| Press > 3 s   | Activates the device: green LED fast-blinks 5 times, 12-second OTA window, then attach. Blue LED blinks once at power-on; solid for 3 s once signal is found. |
| Press ×5      | Deactivates the device: red LED solid 5 s, then deep sleep.                                                                                                   |

BLE is active only after an ACT-triggered uplink, after activation, or after power-on/reset, and shuts down 60 seconds after the last activity. If the phone drops the connection, press ACT again.

![SN50v3-CB ACT button and LED indication patterns](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_The single ACT button and its LED codes: 1–3 s uplink, >3 s activate, five presses deactivate._

### The ten wiring modes in one table

| `AT+CFGMOD` | Mode                           | What it reads                                                    | Pins                          |
| ----------: | ------------------------------ | ---------------------------------------------------------------- | ----------------------------- |
|           1 | Default                        | DS18B20 + SHT20/SHT31 + ADC + PA4 level + interrupt              | PC13 one-wire, I²C, PA4       |
|           2 | Distance                       | LIDAR-Lite V3HP or ultrasonic rangefinder (+ DS18B20, ADC)       | UART/I²C sensor port, PA4     |
|           3 | 3 × ADC + I²C                  | ADC1/2/3 plus SHT20/SHT31 (board v3.1)                           | PA4, PA5, PA8                 |
|           4 | 3 × DS18B20                    | Three one-wire temperature probes + one ADC                      | PC13, PB9, PB8                |
|           5 | HX711                          | Load-cell weight + DS18B20 + ADC                                 | HX711 on GPIO, PC13           |
|           6 | Counting                       | Pulse count on PB15                                              | PB15                          |
|           7 | 3 × ADC + 3 × DS18B20          | Mixed analogue + temperature (firmware ≥ 1.0.2)                  | PA4, PA5, PA8; PC13, PB9, PB8 |
|           8 | 3 interrupts **or** 3 counters | Interrupts or counts on three pins; `AT+EXT` switches            | PB15, PA4, PA8                |
|           9 | Count + SHT31                  | Count on PA8 plus temperature/humidity (firmware ≥ 1.0.2)        | PA8, I²C                      |
|          10 | TMP117                         | High-accuracy I²C temperature + DS18B20 + ADC (firmware ≥ 1.0.2) | I²C, PC13, PA4                |

**There is no `CFGMOD=0`, no RS485 mode (that is the `-485` node) and no SDI-12 mode (that is the `-SDI` node).** Sensor wiring must match the mode; the node does not auto-detect.

### Wiring notes that the manual calls out

* **HX711 load cell.** Do not power the HX711 from the node's 3.3 V rail — it stays permanently powered and "the battery will run out soon". The HX711 accepts 5 V, but feeding it directly from the node's +5 V gave unstable readings; the manual's fix is to run +5 V through an **LDO module** to the HX711 VCC. Both HX711 boards must be calibrated before use (`AT+WEIGRE`, `AT+WEIGAP`).
* **Ultrasonic sensor.** "Need to remove R1 and R2 resistors to get low power, otherwise there will be 240 µA standby current" — a 240 µA always-on load is 2.1 Ah a year, more than a quarter of the pack.
* **Analogue sensors.** Use the +5 V output to switch sensor power so the sensor is only energised during the measurement; only very low-current sensors may be powered from VDD.
* **DS18B20.** A missing probe reads `0xFFFF` in HEX and `-409.5` in JSON — treat both as "not connected", not as a temperature.

### Commissioning: SIM, power, network attach and AT setup

### Commissioning sequence for the SN50v3-CB

1. **Power off, fit the SIM and antenna, then fit JP2.** Check the board revision (v3.1, v3.3) and the gland size before closing the lid; both change how you decode the payload.
2. **Activate the node.** Press and hold ACT for more than three seconds: green LED fast-blinks five times, the 12-second OTA window passes, then the node attaches. Blue LED steady for three seconds means signal found.
3. **Connect over BLE** (recommended) or UART with the Dragino tool, enter the six-digit serial access password printed on the box (`AT+PIN=xxxxxx`), and change it with `AT+PWORD=xxxxxx` if required.
4. **Snapshot the configuration** with `AT+CFG`; record model, firmware, APN, server, protocol, payload type, interval and `AT+CFGMOD`.
5. **Choose the working mode** with `AT+CFGMOD=<1..10>` _before_ wiring the sensor — the mode sets the pins and the payload layout. Then wire to the matching pins.
6. **Set the APN** with `AT+APN=<apn>` and the protocol/payload pair with `AT+PRO=<protocol>,<type>` (e.g. `AT+PRO=3,5` MQTT + JSON, `AT+PRO=2,0` UDP + HEX), then `AT+SERVADDR=<host>,<port>` and, for MQTT, client id, username, password, pub/sub topics and `AT+MQOS`.
7. **Set the interval** with `AT+TDC` — the manual quotes a 1-hour default in one place and 2 hours in another (see the conflicts list); read `AT+TDC=?` back to see what your firmware really does.
8. **Calibrate what needs calibrating**: the HX711 with `AT+WEIGRE` (zero) and `AT+WEIGAP` (factor, default 400); the process side of analogue sensors against a meter.
9. **Test one uplink**: press ACT 1–3 s, then read `AT+LDATA`, `AT+GETLOG` and `AT+CDP` and decode the frame against the mode table for the mode you chose.
10. **Leave production settings**: production `AT+TDC`, `AT+CLOCKLOG` if you want history, `AT+GPS=0` unless you need location, and a saved `AT+CFG` in the asset record.

### Working around slow attach

* `AT+IOTMOD=0` (LTE-M), `1` (NB-IoT) or `2` (both) selects the radio technology to search; searching both is slower.
* `AT+QBAND=<eMTC_bandval>,<NB-IoT_bandval>` sets the band bitmask; `AT+QCFG="band",<GSM>,<eMTC>,<NB-IoT>,1` is the raw Quectel form.
* `AT+CSQTIME=<minutes>` sets how long the node searches for the network; lengthen it when a site attaches only occasionally.
* `AT+QSW` powers the BG95 on before Quectel-level commands and off afterwards; leaving it on without the off command wastes charge.
* After a successful attach, `AT+QENG="servingcell"` reports the band in use. Record it.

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

### Protocol and payload-type matrix

`AT+PRO=<protocol>,<type>` combines the transport with the payload format. The manual's own examples:

| Command                              | Transport | Payload                                       |
| ------------------------------------ | --------- | --------------------------------------------- |
| `AT+PRO=1,0` / `1,5`                 | CoAP      | HEX / general JSON                            |
| `AT+PRO=2,0` / `2,5`                 | UDP       | HEX / general JSON                            |
| `AT+PRO=3,0` / `3,1` / `3,3` / `3,5` | MQTT      | HEX / ThingSpeak / ThingsBoard / general JSON |
| `AT+PRO=4,0` / `4,5`                 | TCP       | HEX / general JSON                            |

### The network in one picture

![SN50v3-CB network diagram from sensor node to IoT server](https://docs.dragino.com/assets/images/image-20240720151210-1-2a5aac0f66039a5cc519b2a9cf809625.jpeg)

_The SN50v3-CB network structure: the node attaches to the NB-IoT/LTE-M network, which forwards its payload to the configured server._

### General JSON (Type 5) — mode 1

```json
{"IMEI":"868508065628110","IMSI":"460240210507481","Model":"SN50V3-CB","mod":1,"battery":3.21,"signal":20,
 "time":"2024-12-09T09:35:21Z","latitude":0.000000,"longitude":0.000000,"gps_time":"1970-01-01T00:00:00Z",
 "DS18B20_Temp":25.6,"digital_in":0,"interrupt":0,"interrupt_level":0,"adc1":0,"temperature":25.5,
 "humidity":51.8,"1":[24.4,52.3,0,25.0,"2024-12-09T09:17:50Z"],"2":[24.0,52.5,0,25.5,"2024-12-09T09:02:50Z"],
 "3":[23.8,53.1,1,25.8,"2024-12-09T08:47:50Z"],"4":[204.8,1.0,0,0.4,"2024-12-09T07:47:05Z"],
 "5":[204.8,1.0,0,0.4,"2024-12-09T07:32:05Z"],"6":[23.3,54.2,0,0.4,"2024-12-09T06:09:17Z"],
 "7":[23.1,53.9,0,0.4,"2024-12-09T05:54:17Z"],"8":[22.5,54.8,0,0.4,"2024-12-09T05:39:17Z"]}
```

Note the key is **`mod`** (not `mode`), the model string is `SN50V3-CB`, and entries `"1"`–`"8"` are the last 1–8 clock-log samples as `[temperature, humidity, ADC, DS18B20_Temp, timestamp]`. Entries 4 and 5 in this sample show 204.8 °C and 1.0 %RH with a DS18B20 value of 0.4 — impossible as measurements. They are either stale records or a borrowed sample; a decoder should range-check history entries rather than alarm on them. Another note from the manual: **only the HEX payload carries the PA4-level byte; JSON does not.**

![SN50v3-CB mode-1 uplink seen in an MQTT client](https://docs.dragino.com/assets/images/image-20241209174436-5-134a82f14f69129597b35c273d14da51.png)

_A mode-1 uplink arriving in an MQTT client: hex frame followed by the JSON rendering._

![SN50v3-CB mode-1 JSON payload in an MQTT client](https://docs.dragino.com/assets/images/image-20241209174407-4-2f892ec154f6d41d8e99193ed011f125.png)

_The Type 5 JSON form of the same mode-1 uplink, including clock-log entries "1"–"8"._

### ThingsBoard (Type 3)

Type 3 wraps the general JSON in a `topic` / `payload` envelope and, per the manual, "will also configure other default server to ThingsBoard". The topic in the SN50v3-CB sample is **`002_CB`**:

```json
{ "topic": "002_CB",
  "payload": { "IMEI": "…", "mod": 1, "battery": 3.21, "signal": 23, "time": "2024-12-18T03:16:28Z",
    "latitude": 0.0, "longitude": 0.0, "gps_time": "1970-01-01T00:00:00Z", "DS18B20_Temp": -409.5,
    "digital_in": 0, "interrupt": 0, "interrupt_level": 0, "adc1": 1, "temperature": 21.5, "humidity": 34.1,
    "1": [21.5, 33.8, 0, -409.5, "2024-12-18T03:01:49Z"], "2": [21.5, 36.3, 1, -409.5, "2024-12-18T02:46:49Z"] } }
```

The topic string differs per Dragino product (`WQS_CB`, `CB_PUB`, `002_CB`) — do not copy a topic from another page of this family. The negative DS18B20 value is the JSON sentinel for "probe not connected" (HEX prints `0xFFFF`). The general `-CB` manual's ThingsBoard downlink-wrapping rule applies to commands sent from the platform.

### ThingSpeak (Type 1)

The Type 1 payload is a query string for ThingSpeak only. §2.3.4 says "It includes only four fields" and then lists **seven**: `field1=mode`, `field2=battery`, `field3=signal`, `field4=latitude`, `field5=longitude`, `field6=digital_in`, `field7=interrupt`. There is no timestamp, no temperature and no clock-log history in Type 1 — it is a heartbeat format, not an environmental one.

### Worked payload example and decoder logic

### Worked decode of the mode-1 sample (49 bytes)

The manual's default-mode frame, split exactly as it is printed:

```
f868508065628110  f460240210507481  4c6e  0cba  16  01  0104  00  00  00  0001  00fe  01fd
6756bb09  00000000  00000000  00000000
```

| Bytes              | Field                      | Value                                                          |
| ------------------ | -------------------------- | -------------------------------------------------------------- |
| `f868508065628110` | Device ID (`0xf` + IMEI)   | IMEI 868508065628110                                           |
| `f460240210507481` | SIM card ID (`0xf` + IMSI) | IMSI 460240210507481                                           |
| `4c` `6e`          | Model / firmware           | 0x4C = SN50v3-CB; 0x6E = 110 = v1.1.0                          |
| `0cba`             | Battery                    | 3258 mV = 3.258 V                                              |
| `16`               | Signal                     | 22                                                             |
| `01`               | Mode                       | CFGMOD 1                                                       |
| `0104`             | DS18B20 temperature        | 260 / 10 = **26.0 °C** (`FFFF` = not connected)                |
| `00`               | PA4 level                  | 0 — HEX only, absent from JSON                                 |
| `00`               | Interrupt                  | 0                                                              |
| `00`               | Interrupt level            | 0                                                              |
| `0001`             | ADC                        | 1 mV (the manual notes ±50 mV error on this channel)           |
| `00fe`             | SHT20/SHT31 temperature    | 254 / 10 = **25.4 °C**                                         |
| `01fd`             | SHT20/SHT31 humidity       | 509 / 10 = **50.9 %RH**                                        |
| `6756bb09`         | Timestamp                  | 1733737225 = 2024-12-09 17:40:25                               |
| `00000000`         | Latitude                   | 0 = no fix or GPS off; `0x015a775a` = 22.706010°               |
| `00000000`         | Longitude                  | 0 = no fix or GPS off; `0x06cf35d6` = 114.243030°              |
| `00000000`         | GPS timestamp              | 0 → `1970-01-01T00:00:00Z`; `0x6682595d` = 2024-07-01 15:23:09 |

**Scaling rules to hard-code:** battery is big-endian millivolts; temperatures are signed tenths of a degree (negative values are two's complement in the low 16 bits, e.g. `0xf0d1` = −20.9 °C); humidity is unsigned tenths of %RH; latitude and longitude are **degrees × 1,000,000** in 32 bits; the main timestamp is a 32-bit Unix epoch in **local device time as reported** — compare it with UTC in the JSON form before trusting the offset.

### Every mode in one frame map

|                  Mode | Sample length | After the mode byte, in order                                                                                              |
| --------------------: | ------------: | -------------------------------------------------------------------------------------------------------------------------- |
|           1 (default) |            49 | DS18B20(2) PA4(1) int(1) int\_lvl(1) ADC(2) SHT\_T(2) SHT\_RH(2) ts(4) lat(4) lon(4) gps\_ts(4)                            |
|          2 (distance) |            47 | DS18B20(2) PA4(1) int(1) int\_lvl(1) ADC(2) distance(2, cm) ts(4) lat(4) lon(4) gps\_ts(4)                                 |
|       3 (3×ADC + I²C) |            51 | ADC1(2) PA4(1) int(1) int\_lvl(1) ADC2(2) SHT\_T(2) SHT\_RH(2) ADC3(2) ts(4) lat(4) lon(4) gps\_ts(4)                      |
|         4 (3×DS18B20) |            49 | DS18B20\_1(2) ADC(2) PA4(1) int(1) int\_lvl(1) DS18B20\_2(2) DS18B20\_3(2) ts(4) lat(4) lon(4) gps\_ts(4)                  |
|             5 (HX711) |            49 | DS18B20(2) ADC(2) PA4(1) int(1) int\_lvl(1) weight(4, g) ts(4) lat(4) lon(4) gps\_ts(4)                                    |
|        6 (count PB15) |            42 | count(4) ts(4) lat(4) lon(4) gps\_ts(4)                                                                                    |
| 7 (3×ADC + 3×DS18B20) |            53 | PA4(1) int(1) int\_lvl(1) ADC1(2) ADC2(2) ADC3(2) DS18B20\_1(2) DS18B20\_2(2) DS18B20\_3(2) ts(4) lat(4) lon(4) gps\_ts(4) |
|     8a (3 interrupts) |            48 | ADC2(2) DS18B20(2) int(1) int\_lvl(1) int\_pa4(1) lvl\_pa4(1) int\_pa8(1) lvl\_pa8(1) ts(4) lat(4) lon(4) gps\_ts(4)       |
|         8b (3 counts) |            50 | count1(4) count2(4) count3(4) ts(4) lat(4) lon(4) gps\_ts(4)                                                               |
|     9 (count + SHT31) |            47 | digital\_in(1) count(4) SHT\_T(2) SHT\_RH(2) ts(4) lat(4) lon(4) gps\_ts(4)                                                |
|           10 (TMP117) |            46 | DS18B20(2) ADC1(2) int(1) int\_lvl(1) TMP117(2, /100 °C) ts(4) lat(4) lon(4) gps\_ts(4)                                    |

**The byte counts in the manual's headings do not match the manual's own samples.** §2.2.1–2.2.4 state 49, 47, 51 and 49 bytes, which is exactly what their frames contain. From §2.2.5 onward the stated lengths are short: mode 5 says 47 and prints 49; mode 6 says 34 and prints 42; mode 7 says 45 and prints 53; mode 8a says 40 and prints 48; mode 8b says 42 and prints 50; mode 9 says 39 and prints 47; mode 10 says 38 and prints 46. The gap is 8 bytes in modes 6–10 — exactly latitude plus longitude — and 2 bytes in mode 5. Use the table above (derived from the printed frames and the per-field keys the manual lists) and check `AT+LDATA` length at commissioning before writing a strict decoder.

### Worked examples from the other modes

**Mode 6 — counting on PB15 (42 bytes):** `…4c6e 0cbb 14 06 0000000a 6762704b 00000000 00000000 00000000` → battery 3259 mV, signal 20, count `0x0000000a` = **10 pulses**, timestamp 2024-12-18 14:48:43. The JSON key is `count`; the history entry is `[count, timestamp]`. Enable counting with `AT+EXT=0,0,0,1` (last parameter 1 = count mode).

**Mode 8b — three counters (50 bytes):** `…4c6e 0cc6 13 08 0000000e 00000014 00000022 67628acc …` → count1 (PB15) **14**, count2 (PA4) **20**, count3 (PA8) **34**, timestamp 2024-12-18 16:41:48.

**Mode 9 — count on PA8 plus SHT31 (47 bytes):** `…4c6e 0cbe 15 09 00 0000001e 00db 016a 67626264 …` → digital\_in 0, count **30**, SHT31 21.9 °C, 36.2 %RH.

**Mode 10 — TMP117 (46 bytes):** `…4c6e 0cc6 16 0a ffff 0001 00 00 095b 6762838d …` → DS18B20 not connected, ADC1 1 mV, interrupt 0, TMP117 `0x095b` = 2395 → **23.95 °C** (two decimals, unlike the SHT/DS18B20 tenths).

**Mode 2 — distance (47 bytes):** `…4c6e 0c26 19 02 ffff 00 00 00 0000 0150 676268fd …` → distance `0x0150` = **336 cm**. The prose in the same section prints the battery as `0x0c36 = 3110 mV`; the frame carries `0x0c26`, which is the value that equals 3110 mV. The frame is right and the prose hex is a typo.

![SN50v3-CB mode-1 HEX uplink format reference table](https://docs.dragino.com/assets/images/image-20241226085700-1-0b1fdba7cab3ca48cbb48859f1707920.png)

_The manual's mode-1 HEX layout: the reference for the 49-byte decode above._

![SN50v3-CB TMP117 mode uplink example](https://docs.dragino.com/assets/images/image-20250103170332-17-2f279ff7dfed578fd56a6ab766832dd7.png)

_The mode-10 TMP117 example: 2-decimal temperature after the interrupt bytes._

### Where the payload-type boundary sits

Type 5 (JSON) and Type 0 (HEX) carry the same fields except **PA4 level**, which exists only in HEX. The mode number tells the decoder which field map to apply — a `mod` of 2 followed by a 49-byte decoder silently mis-reads distance as temperature. Key the decoder on `(model byte 0x4C, mode byte)` and reject a frame whose length is not in the table above.

### AT command reference and practical configuration recipes

### AT command set as published for the SN50v3-CB

| Group           | Commands                                                                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| General         | `AT`, `AT?`, `AT+MODEL`, `AT+CFG`, `AT+DEUI`, `ATZ`, `AT+FDR`, `AT+FDR1`, `AT+PWORD`, `AT+SLEEP`, `AT+IPTYPE`                                |
| Sensor / mode   | `AT+CFGMOD`, `AT+INTMOD`, `AT+EXT`, `AT+5VT`, `AT+GETSENSORVALUE`, `AT+CLOCKLOG`, `AT+WEIGRE`, `AT+WEIGAP`                                   |
| Radio / network | `AT+APN`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+RXDL`, `AT+CSQTIME`, `AT+DNSCFG`, `AT+GDNS`, `AT+TLSMOD`, `AT+QBAND`, `AT+IOTMOD`, `AT+QSW` |
| MQTT            | `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`                                                                   |
| CoAP            | `AT+URI1` … `AT+URI8`                                                                                                                        |
| GNSS            | `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                                                                                              |
| Storage / debug | `AT+LDATA`, `AT+CDP`, `AT+GETLOG`, `AT+PDTA`, `AT+PLDTA`, `AT+CLRDTA`, `AT+DOWNTE`, `AT+BKDNS`                                               |

Convention: `AT+<CMD>?` prints help for the command, `AT+<CMD>=?` reads the current value, `AT+<CMD>=<value>` sets it, `AT+<CMD>` runs it.

### Recipes that matter in the field

| Aim                          | Command                                 | Note                                                                           |
| ---------------------------- | --------------------------------------- | ------------------------------------------------------------------------------ |
| Pick the working mode        | `AT+CFGMOD=4`                           | 1–10 per the mode table; do this before wiring.                                |
| Change the uplink interval   | `AT+TDC=3600`                           | Seconds. The manual says 1 h in §2.2 and 2 h in §3.4 — verify with `AT+TDC=?`. |
| Three DS18B20 probes         | `AT+CFGMOD=4`                           | PC13, PB9, PB8; `FFFF` = disconnected.                                         |
| Three analogue channels      | `AT+CFGMOD=3`                           | ADC1 PA4, ADC2 PA5, ADC3 PA8.                                                  |
| Interrupt mode on three pins | `AT+INTMOD=1,0,2`                       | a = PB15, b = PA4, c = PA8; 0 input, 1 both edges, 2 falling, 3 rising.        |
| Count mode on three pins     | `AT+EXT=0,0,0,1`                        | Last parameter 1 = count mode (0 = interrupt mode); serial only.               |
| Preset the counters          | `AT+EXT=50,100,200,1`                   | PB15 = 50, PA4 = 100, PA8 = 200.                                               |
| Zero the load cell           | `AT+WEIGRE`                             | No load on the cell.                                                           |
| Set the weighing factor      | `AT+WEIGAP=403.0`                       | Default 400; iterate until the reported weight matches the known mass.         |
| Clock log, 8 entries         | `AT+CLOCKLOG=1,65535,15,8`              | Start after the first uplink, 15-minute interval, 8 entries per uplink.        |
| Read a sensor now            | `AT+GETSENSORVALUE`                     | Current measurement without waiting for TDC.                                   |
| Read the last payload        | `AT+LDATA`                              | What was actually sent.                                                        |
| Read the cache               | `AT+CDP`                                | Up to 32 groups, 100 bytes per group.                                          |
| Dump the flash records       | `AT+PDTA` / `AT+PLDTA` / `AT+CLRDTA`    | Print a page range, print the last sets, or clear.                             |
| GNSS                         | `AT+GPS=1`, `AT+GTDC=24`, `AT+GNSST=30` | Position every 24 h, 30-second search window.                                  |
| Downlink debug               | `AT+DOWNTE=0,1`                         | Shows raw downlink messages (firmware ≥ 1.1.0).                                |
| Static DNS fallback          | `AT+BKDNS=1,0,3.69.98.183,1883`         | Firmware ≥ 1.1.1; `AT+BKDNS=1,0,NULL` enables without a fallback IP.           |

### `AT+EXT` — the command that turns pins into counters

`AT+EXT=a,b,c,d` sets the terminal-block pins PB15 (a), PA4 (b) and PA8 (c) and the last parameter `d` selects **0 = interrupt trigger mode** (count values irrelevant; the manual recommends `AT+EXT=0,0,0,0`) or **1 = counting mode**. `AT+EXT=?` returns the counts and the current mode, e.g. `1:108,2:92,3:78,1`. It applies to the modes whose payload contains counts or interrupts — 6, 8, and PA8 in mode 9 (`AT+EXT=0,0,50,1` presets the PA8 count to 50). **There is no downlink for `AT+EXT`:** it is a serial/BLE-only setting, so the counting logic has to be configured on site.

### `AT+INTMOD` — interrupts that wake the node

`AT+INTMOD=a,b,c` sets the trigger for PB15, PA4 and PA8: **0 = plain input (interrupt off)**, 1 = both edges, 2 = falling edge, 3 = rising edge. Default is `AT+INTMOD?` → `1:0,2:0,3:0`. The interrupt causes an uplink, which is how the SN50v3-CB becomes a door, flow or tamper event node — the interrupt byte and its level byte appear in the mode-1, 2, 3, 4, 5, 7, 8 and 10 payloads.

### Downlinks, clock logging, alarms and report-on-change

### Documented HEX downlink commands

| Code   | Command       | Format                    | Example                                         |
| ------ | ------------- | ------------------------- | ----------------------------------------------- |
| `0x01` | `AT+TDC`      | `01` + 3-byte seconds     | `01 00 A8 C0` = 43200 s (12 h)                  |
| `0x02` | `AT+CFGMOD`   | `02` + 1 byte mode        | `02 02` = mode 2 (distance)                     |
| `0x03` | `AT+RXDL`     | `03` + 3-byte ms          | `03 00 03 E8` = 1000 ms                         |
| `0x04` | reset (`ATZ`) | `04 FF`                   | —                                               |
| `0x05` | `AT+5VT`      | `05` + 3-byte ms          | `05 00 07 D0` = 2000 ms                         |
| `0x06` | `AT+INTMOD`   | `06` + a b c              | `06 01 00 02` = `AT+INTMOD=1,0,2`               |
| `0x07` | `AT+MQOS`     | `07` + 1 byte             | `07 01` = QoS 1                                 |
| `0x08` | `AT+CLOCKLOG` | `08` + a + bbbb + cc + dd | `08 01 FFFF 0F 08` = `AT+CLOCKLOG=1,65535,15,8` |
| `0x09` | `AT+TLSMOD`   | `09` + 2 bytes            | `09 01 02` = server + client auth               |
| `0x10` | `AT+GNSST`    | `10` + 2 bytes            | `10 00 1E` = 30 s                               |
| `0x11` | `AT+GPS`      | `11` + 1 byte             | `11 01` = GPS on                                |
| `0x12` | `AT+GTDC`     | `12` + 3-byte hours       | `12 00 00 18` = 24 h                            |
| `0x13` | `AT+CSQTIME`  | `13` + 1 byte minutes     | `13 0A` = 10 minutes                            |

The manual warns: **no spaces between bytes** in the downlink payload. There is **no downlink** for `AT+EXT`, `AT+WEIGRE`, `AT+WEIGAP`, `AT+DOWNTE` or `AT+BKDNS` — the last two print "No downlink commands for feature". `AT+CFGMOD` can be changed remotely (`02 xx`), which is powerful and dangerous: changing the mode changes the payload layout, so change the server-side decoder in the same maintenance window.

### The general `-CB` JSON downlink format

The `-CB` family also accepts a JSON downlink that names the command: the general manual shows the pattern of a JSON object carrying the AT command and its argument, delivered on the node's downlink topic. Exact key names are firmware-dependent. Confirm on the bench with `AT+DOWNTE=0,1` so the raw downlink is printed, and prefer the HEX codes above where they exist.

### ThingsBoard HEX wrapping

When the downlink is sent from ThingsBoard, the general `-CB` manual requires the command to be wrapped in ThingsBoard's own envelope rather than published raw. Test the wrap with a harmless read (`AT+RXDL`) before ever sending a mode or interval change.

### Power budget and battery-life planning

### The battery in the box

The `-CB` carries the **ER26500 + SPC1520 Li-SOCl₂ pack, 8500 mAh**, non-rechargeable: < 1 %/year self-discharge at 25 °C, 130 mA continuous, 2 A for one second, 10 µA STOP, 350 mA maximum transmit. Those figures set the envelope. What actually drains the pack is how often you wake the radio, and for how long each wake lasts.

### An illustrative budget

Dragino publishes no service-life curve for the SN50v3-CB, so this is arithmetic, not a promise. At roughly 350 mA for 10 s of active radio per uplink:

| Uplink interval | Uplinks/day | Radio charge/day | Total per year | Crude life from 8500 mAh |
| --------------- | ----------: | ---------------: | -------------: | -----------------------: |
| 10 min          |         144 |          140 mAh |        ≈ 51 Ah |               ≈ 2 months |
| 1 h             |          24 |         23.3 mAh |       ≈ 8.5 Ah |                 ≈ 1 year |
| 2 h             |          12 |         11.7 mAh |       ≈ 4.3 Ah |                ≈ 2 years |
| 6 h             |           4 |          3.9 mAh |       ≈ 1.4 Ah |                ≈ 6 years |
| 24 h            |           1 |          1.0 mAh |      ≈ 0.35 Ah |               > 10 years |

The trend is the message: the difference between the manual's 1-hour and 2-hour default is a factor of two in service life. Treat the table as a planning ceiling — a poor attach, cold cells and retries all erode it.

### Where the charge actually goes on this node

* **Attach and retry.** The largest and most variable term; band-lock as described above.
* **Sensor excitation.** The HX711 left on the 3.3 V rail, or an ultrasonic sensor without R1/R2 removed (240 µA), can outspend the modem. Use the +5 V switched output and `AT+5VT` to window the supply.
* **GNSS.** Off by default. A fix is expensive: keep `AT+GTDC` long (24 h) and `AT+GNSST` short.
* **Protocol.** MQTT keeps a session; UDP or CoAP is lighter.
* **Clock log.** Sampling is cheap, but each history entry lengthens every payload; 8 entries × 5 fields is not free.

### Button-triggered uplinks

Every 1–3 s press of ACT sends an uplink if the node is attached. Useful during commissioning, expensive if someone presses it repeatedly on a site visit: a handful of test presses is a rounding error, a maintenance habit is not.

### Deployment, installation and scientific placement

### What this node is for — and what it is not

The SN50v3-CB is a **carrier board with a radio**, not a finished instrument. It does not measure anything on its own: you choose the mode, wire the sensors and own the calibration. That makes it the right answer where the measurement is unusual (a load cell, a level rangefinder, a stack of DS18B20 probes, a pulse meter, three analogue transducers) and the wrong answer where a packaged sensor already exists — Dragino's dedicated `-CB` pages (S31-CB, D20-CB, PS-CB, CPL03-CB, WQS-CB …) are cheaper to commission and arrive calibrated against a documented payload.

### Wiring practice

* **Keep sensor leads inside the gland rating.** The M12/M16/M20 hole is sized for the cable; a shielded 4-core HX711 harness rarely passes an M12 gland.
* **Separate analogue returns from switched loads.** Run the sensor ground back to the terminal-block ground, not to the enclosure.
* **One-wire runs.** DS18B20 on PC13/PB9/PB8: long unshielded runs pick up noise on the 1 µA class bus; the manual's star topology (three separate one-wire ports) exists so you do not have to branch.
* **Voltage dividers.** ADC inputs take 0–Vbat. A 0–10 V transducer needs a divider, and on board v3.3 the PA5 channel reads one-sixth — apply that factor in the decoder, not in the divider.
* **HX711.** Power through an LDO from +5 V, not from 3.3 V, and not directly from +5 V either (the manual reports unstable readings).

### Enclosure, antenna and siting

* The `-CB` carton is 170 × 80 × 55 mm, 250 g. The manual does not publish an IP rating on this page — mount under a cover, glands down, and do not submerge.
* Fit the external antenna, keep it vertical, and bring it clear of metalwork; a steel cabinet can cost tens of dB.
* The pack is non-rechargeable; plan a replacement interval from the budget above and record the install date.
* For solar, the `-CS` build has the rechargeable Li-ion pack and a larger carton (195 × 125 × 55 mm). The FAQ's "no LED response" note refers to the solar variant's battery protection state — expose the panel to direct light to reactivate.

### Choosing between this node and a packaged sensor

| Need                                         | Use                                                         |
| -------------------------------------------- | ----------------------------------------------------------- |
| Temperature/humidity in a room               | S31-CB / D20-CB                                             |
| Up to 3 DS18B20 probes, or 3 analogue inputs | **SN50v3-CB** modes 4, 3, 7                                 |
| Weight / load cell                           | **SN50v3-CB** mode 5 (HX711)                                |
| Pulse counting (water, gas, energy meter)    | **SN50v3-CB** mode 6 / 8b / 9, or CPL03-CB for 1–2 channels |
| Door/tamper/contact events                   | SN50v3-CB with `AT+INTMOD` (three interrupts) or CPL03-CB   |
| Distance / level by rangefinder              | **SN50v3-CB** mode 2                                        |
| Soil, water quality, pressure, flow          | the dedicated `-CB` pages                                   |
| RS485 Modbus sensors                         | RS485-CB                                                    |

### Acceptance test and field checklist

### Bench acceptance (before it leaves the workshop)

* [ ] Board revision recorded (v3.1 or v3.3 — PA5 scaling) and gland size matches the cable.
* [ ] `AT+CFG` shows the expected model, APN, server, protocol, payload type, `AT+TDC` and `AT+CFGMOD`.
* [ ] The wired sensor matches the chosen mode's pins; `AT+GETSENSORVALUE` returns a plausible value.
* [ ] Missing probes read `FFFF` in HEX / `-409.5` in JSON, not a number.
* [ ] One uplink captured with `AT+LDATA`, decoded by the mode-specific map, and its length matches the table above.
* [ ] Interrupt or count behaviour exercised: `AT+INTMOD` or `AT+EXT` set, event produced, interrupt/count bytes seen.
* [ ] HX711 (if used): `AT+WEIGRE` zeroed, `AT+WEIGAP` calibrated against a known mass, powered through an LDO.
* [ ] `AT+CLOCKLOG` set and a second uplink shows history entries with sane timestamps.
* [ ] Press ACT 1–3 s → uplink; press ×5 → red LED and deep sleep.

### Site acceptance (first visit)

* [ ] Compare the ADC channel with a multimeter at the terminal (remember the v3.3 PA5 ÷ 6 factor).
* [ ] Compare a reference thermometer against SHT/DS18B20/TMP117 readings after a 15-minute soak.
* [ ] Confirm the payload arrives at the expected interval and that the timestamp advances.
* [ ] Confirm the downlink path with a harmless change (e.g. `AT+RXDL`) and see it take effect.
* [ ] Record `AT+CFG`, `AT+LDATA`, the serving band from `AT+QENG="servingcell"` and the signal value.
* [ ] Photograph the wiring, the gland, the antenna and the label.

### Handover record

Site name; node SKU with gland size; IMEI and SIM ICCID; APN; server host/port/protocol/payload type; `AT+CFGMOD`; sensor list with serial numbers; calibration factors (HX711 factor, divider ratios, PA5 factor); `AT+TDC`; clock-log setting; firmware; install date; first payload captured. Keep passwords in the password manager.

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

### Particular checks for SN50v3-CB

**Nothing but zeros or `FFFF` in the sensor fields.** The sensor is not wired to the pin that the _current mode_ uses. Check `AT+CFGMOD` first: mode 4 reads PC13/PB9/PB8 one-wire, mode 3 reads PA4/PA5/PA8, mode 9 counts PA8. A DS18B20 on PA4 will never appear.

**Temperatures read about six times too high (or a factor of six low) on PA5.** Board v3.3 moved PA5 and the collected voltage is one-sixth of the original. Apply ×6 to PA5 readings on v3.3 and later, and record which board revision each unit has.

**Weight drifts or the battery dies in weeks.** The HX711 is powered permanently. Move it to the switched +5 V through an LDO (the manual warns that 3.3 V and even direct +5 V both misbehave) and re-run `AT+WEIGRE` / `AT+WEIGAP`.

**An ultrasonic sensor flattens the battery.** R1 and R2 must be removed to drop the standby current from 240 µA; without that the sensor alone spends more than a quarter of the pack in a year.

**The payload length does not match the manual's heading.** The manual's stated byte counts for modes 5–10 are wrong (they omit latitude/longitude or the weight width). Compare against the frame map on this page and against the 8-byte header (IMEI+IMSI) plus 2 model/firmware bytes.

**A decoder that works in mode 1 breaks after a remote mode change.** `0x02` downlinks change the field map. Version the decoder by mode byte and reject frames that do not match.

**Interrupt counts never move.** `AT+EXT` is serial/BLE-only — there is no downlink for it. The node must be set to count mode (last parameter 1) on site, and the pin must be in the mode that carries counts (6, 8, 9 for PA8).

**The node sends nothing after a firmware update.** Check `SW1` is back in `Flash`, then check `AT+CFGMOD` and `AT+PRO` survived (a factory reset `AT+FDR` also clears the server settings; `AT+FDR1` keeps the password only).

**Time is 1970 in clock-log entries.** The node was not time-synced when `AT+CLOCKLOG` was set — the command takes effect only after a reset in that case. Let the modem obtain network time, reset and re-issue.

### FAQ and purchasing disambiguation

### FAQ and purchasing disambiguation

**Is the SN50v3-CB a sensor?** No. It is a sensor _node_: a BG95 carrier board with terminals for your sensors. You must choose `AT+CFGMOD`, wire the sensor and own the calibration.

**Which mode should I start with?** Mode 1 (default) if you have a DS18B20 and/or an SHT20/SHT31 on I²C. Mode 4 for three DS18B20 probes, mode 3 for three analogue channels, mode 7 for three of each, mode 6 for a pulse counter on PB15, mode 5 for a load cell, mode 2 for distance, mode 10 for a TMP117.

**What is the difference between SN50v3-CB and SN50v3-NB?** The radio. `-CB` carries the Quectel BG95-NGFF (NB-IoT **and** LTE-M); `-NB` uses the BC660K-GL (NB-IoT only). They are separate firmware lines with different payload details — check the model byte before reusing a decoder.

**Is the SN50v3-CB LoRaWAN?** No. The LoRaWAN siblings are `SN50v3-LB` and `SN50v3-LS`. No DEVEUI/AppKey/FPort applies here.

**Which gland do I order?** `M12`, `M16` or `M20` as the last field of `SN50v3-CB-GE-<gland>`. Size it to the sensor cable — a 4-wire load-cell harness will not pass M12.

**What is in the box?** The node and an external antenna. No sensor, no SIM in the `GE` version, no cable glands beyond the one in the enclosure.

**Does the workbook price the CB?** Yes: `SN50v3-CB-GE-M12` at €59.95 ex-VAT / €71.34 incl. (Antratek) and `EXP-R51-291` at €53.50 (EXP-Tech). The workbook does not list a `-CB-1T` row or a `-CB` with a bundled sensor.

**Can I use it for a 0–10 V sensor?** Only through an external divider: the ADC range is 0 – Vbat (2.6–3.6 V) and exceeding it can destroy the pin.

**Can I change the mode remotely?** Yes — downlink `02 xx` sets `AT+CFGMOD`. Change the decoder at the same time, or the data becomes unreadable.

**Is the battery replaceable?** It is the ER26500 + SPC1520 pack that Dragino documents for the `-CB` family; the manual links a battery information and replacement page. Plan the replacement from the budget above.

### Downloads, official sources and flagged documentation conflicts

### Official sources used for this guide

| Resource                                                        | Link                                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Dragino documentation centre — SN50v3-CB                        | https://docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/sn50v3-cb/             |
| Dragino documentation centre — SN50v3-NB (sibling, NB-IoT only) | https://docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/sn50v3-nb/             |
| Dragino general configuration — `-CB` / `-CS` models            | https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/ |
| Firmware changelog and download                                 | Firmware download link on the SN50v3-CB page (§6)                                     |
| Source code                                                     | https://github.com/dragino/SN50V3-CB (project file `SN50V3-CB\MDK-ARM\uvprojx`)       |
| OTA / UART firmware update instructions                         | Linked from §6 of the SN50v3-CB page                                                  |

All values are taken from the SN50v3-CB documentation page and the general `-CB`/`-CS` manual as published at the review date. No hardware testing was performed. The retailer snapshot is from the Dragino retailer comparison workbook dated **18 December 2026**.

### Documentation conflicts and things to confirm with Dragino

1. **Default uplink interval: 1 hour vs 2 hours.** §2.2 says "By default, the device will send an uplink message every 1 hour"; §3.4 says "By default, Sensor will send uplinks every 2 hours" and shows `AT+TDC=7200`. Read `AT+TDC=?` on the unit.
2. **Byte counts for modes 5–10 do not match the printed frames.** Stated 47/34/45/40/42/39/38 versus printed 49/42/53/48/50/47/46. The gap equals latitude+longitude (8 bytes) in modes 6–10 and the weight width (2 bytes) in mode 5.
3. **Two NB-IoT band lists.** §1.2 includes B71 and no B17/B70; §1.3 includes B17 and B70 and no B71, and drops B26/B27 from the LTE-M list. Confirm the firmware's band table.
4. **Firmware byte in the prose.** §2.3.2 says the lower version byte example is `0x64` = 100 = v1.0.0; every printed sample frame carries `0x6E` = 110 = v1.1.0, and several modes are marked "added since v1.0.2".
5. **Order-code placeholders.** §9 prints `SN50v3-CB-XX` but then defines XX (GE/1T) and YY (M12/M16/M20); the SKUs the workbook lists are `SN50v3-CB-GE-M12`, i.e. two fields.
6. **ADC pin naming.** §4 says the ADC "monitors the voltage on the PA0 line"; the mode tables use PA4, PA5 and PA8. §4's "won't be able to send LoRa Uplink" sentence is a copy-paste from the LoRaWAN manual.
7. **Supply minimum: 2.6 V vs 2.5 V.** §1.3 says 2.6–3.6 V; §4 says the minimum VBat is 2.5 V.
8. **PA5 scaling changed on board v3.3.** The collected voltage "becomes one-sixth of the original" — a hardware-revision-dependent factor that no payload field carries.
9. **ThingSpeak field count.** §2.3.4 says "It includes only four fields" then lists seven (mode, battery, signal, latitude, longitude, digital\_in, interrupt).
10. **History entries in the JSON sample.** Entries 4 and 5 read 204.8 °C / 1.0 %RH / DS18B20 0.4, and the ThingsBoard sample shows 130.0 and 0.0 — impossible values from an unexplained configuration. Range-check history data.
11. **JSON model string case.** `"Model":"SN50V3-CB"` in the sample vs "SN50v3-CB" in the text; compare case-insensitively.
12. **Mode-2 battery hex typo.** Prose says `0x0c36 = 3110 mV`; the frame carries `0x0c26`, which is 3110 mV.
13. **No downlink for `AT+EXT`.** Counting/interrupt mode selection is serial/BLE only — plan site access.
14. **No IP rating published** on the SN50v3-CB page; only the mechanical carton data is given.
15. **§9 `YY` wording.** The gland field is described as "The grand connector hole size" (typo for gland) with values M12/M16/M20.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [CPL03-CB pulse and contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [RS485-CB Modbus node](dragino-rs485-nb-iot-converter.md) · [SE0X-CB soil moisture and EC](dragino-se0x-nb-iot-multi-probe-soil.md) · [WSC2-C weather station transmitter](dragino-wsc2-nb-iot-weather-station.md) · [RAK2470 RS485 Modbus to LoRaWAN converter](../rakwireless/rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md)
