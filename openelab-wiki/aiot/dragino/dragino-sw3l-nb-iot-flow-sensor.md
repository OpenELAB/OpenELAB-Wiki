---
description: >-
  Dragino SW3L-CB NB-IoT/LTE-M water flow sensor guide: DN10/15/20/25/50 probes
  and pulse constants (450, 390, 64, 12, 1377), model byte 0x4F, firmware byte
  conflict 0x65 vs 0x6E, BG95-NGFF band table,
keywords:
  - Dragino SW3L-CB
  - SW3L-CB flow sensor
  - SW3L-CB payload
  - SW3L-CB AT commands
  - SW3L-CB manual
  - SW3L-CB datasheet
  - SW3L-CB price
  - SW3L-CB battery
  - SW3L-CB alarm
  - SW3L-CB calculate flag
  - SW3L-CB JSON decoder
  - SW3L-CB MQTT
  - DW-004 flow sensor
  - DW-010 flow sensor
  - NB-IoT water flow sensor
  - SW3L-CB ThingsBoard
  - SW3L-CB Thingspeak
  - SW3L-CB clock log
  - SW3L-CB downlink
  - SW3L-CB pulse count
---

# Dragino SW3L-CB NB-IoT Flow Sensor: Probes, Pulse Payload and Setup

{% hint style="info" %}
**The SW3L-CB is a battery-powered NB-IoT/LTE-M water-flow transmitter: a pulse-counting main unit with a chosen DN10–DN50 mechanical flow probe, ordered by the last two digits of the order code.** **It counts pulses, converts them to litres by dividing by a user-set calculate flag (450 / 390 / 64 / 12, and 1377 for the off-shore DN10 probe), and reports `pulse`, `water_flow`, battery, signal and UTC time — plus a float/alarm byte from `AT+PTRIG` for continuous-flow (leak) detection.** The `-CB` build uses the Quectel BG95-NGFF (NB-IoT plus LTE-M/Cat-M1) with an 8500 mAh Li-SOCl₂ pack. The HEX model byte is `0x4F`, the JSON `"Model"` is `"SW3L-CB"`, and the manual prints two different uplink intervals in the same document: 20 minutes in the introduction and 2 hours (`AT+TDC=7200`) in the configuration chapter. **The retailer workbook has no `SW3L-CB` row at all — it prices the NB-IoT-only `SW3L-NB`/`SW3L-NS` and the LoRaWAN `SW3L-LB`/`SW3L-LS`, which are different radios with different payloads.**
{% endhint %}

### What the Dragino SW3L-CB NB-IoT/LTE-M Water Flow Sensor are — and what they are not

The **Dragino SW3L-CB NB-IoT/LTE-M Water Flow Sensor** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes and what each suffix selects

The flow node is ordered as **`SW3L-CB-XX-YY`**. The first field picks the commercial package, the second picks the mechanical flow probe that ships with the node:

| Field | Value | Meaning                                                                                                               |
| ----- | ----- | --------------------------------------------------------------------------------------------------------------------- |
| `XX`  | `GE`  | General version. No SIM card in the box and no pre-pointed server — fit a nano-SIM, set the APN, choose the protocol. |
| `XX`  | `1T`  | 1NCE SIM pre-installed (10 years, 500 MB) and firmware pre-pointed at the ThingsEye platform.                         |
| `YY`  | `004` | `DW-004` probe — G1/2" / DN15 — 1–30 L/min — 450 pulse = 1 L                                                          |
| `YY`  | `006` | `DW-006` probe — G3/4" / DN20 — 1–60 L/min — 390 pulse = 1 L                                                          |
| `YY`  | `010` | `DW-010` probe — G1" / DN25 — 2–100 L/min — 64 pulse = 1 L                                                            |
| `YY`  | `020` | `DW-020` probe — G2" / DN50 — 10–300 L/min — 12 pulse = 1 L                                                           |

**Write the last two digits in every quotation and asset register.** "SW3L-CB" alone does not say whether the meter is a DN15 for a washbasin feed or a DN50 for a building riser, and the pulse constant that turns raw counts into litres travels with the probe, not with the radio board. The firmware's default `AT+CALCFLAG` is **450** — correct for the DN15 `DW-004` and wrong for every other probe until you change it.

### The fifth probe that the order table omits

§1.4 of the wired specification also lists **`SW3L-002-FE` / `DW-002-FE`**: G1/4" / DN10, 0.5–6 L/min, **1377 pulse = 1 L**, ≤0.8 MPa. The footnote reads "SW3L-002-FE model is none off-shore model, only valid with MOQ of 200pcs ordering". The §7 order-information block does **not** list `002` among the `YY` options, and the `AT+CALCFLAG` example table lists 450, 390, 64 and 12 but not 1377. If a project needs the DN10 body, confirm with Dragino both the ordering route and the accepted `AT+CALCFLAG` range before designing around it.

### Retailer comparison snapshot (workbook dated 18 December 2026)

**The workbook contains no `SW3L-CB` and no `SW3L-CS` row.** What it prices is the NB-IoT-only `SW3L-NB`/`SW3L-NS` (BC660K-GL, NB-IoT only) and the LoRaWAN `SW3L-LB`/`SW3L-LS`, plus the LoRaWAN variants at EXP-Tech:

| Listing in the workbook                                            | SKU                 |          ex-VAT | incl. VAT |
| ------------------------------------------------------------------ | ------------------- | --------------: | --------: |
| SW3L-NB — NB-IoT flow sensor G1" DN25 (Antratek)                   | `SW3L-NB-GE-010`    |          €69.95 |    €83.24 |
| SW3L-NB — NB-IoT flow sensor G1/2" DN15 (Antratek)                 | `SW3L-NB-GE-004`    |          €64.95 |    €77.29 |
| SW3L-NS — solar NB-IoT flow sensor G1" DN25 (Antratek)             | `SW3L-NS-GE-010`    |          €74.95 |    €89.19 |
| SW3L-NS — solar NB-IoT flow sensor G1/2" DN15 (Antratek)           | `SW3L-NS-GE-004`    |          €69.95 |    €83.24 |
| SW3L-NS — solar NB-IoT flow sensor G2" DN50 (Antratek)             | `SW3L-NS-GE-020`    |          €79.95 |    €95.14 |
| SW3L-NS — solar NB-IoT flow sensor G2" DN50 with SIM (Antratek)    | `SW3L-NS-1T-020`    |          €99.95 |   €118.94 |
| SW3L-NS — solar NB-IoT flow sensor G3/4" DN20 (Antratek)           | `SW3L-NS-GE-006`    |          €69.95 |    €83.24 |
| SW3L-LB — LoRaWAN flow sensor G1" DN25 (Antratek / EXP-Tech)       | `SW3L-LB-EU868-010` | €59.95 / €53.85 |    €71.34 |
| SW3L-LB — LoRaWAN flow sensor G1/2" DN15 (Antratek / EXP-Tech)     | `SW3L-LB-EU868-004` | €54.95 / €53.85 |    €65.39 |
| SW3L-LB — LoRaWAN flow sensor G2" DN50 (Antratek / EXP-Tech)       | `SW3L-LB-EU868-020` | €64.95 / €53.85 |    €77.29 |
| SW3L-LB — LoRaWAN flow sensor G3/4" DN20 (Antratek / EXP-Tech)     | `SW3L-LB-EU868-006` | €54.95 / €45.00 |    €65.39 |
| SW3L-LS — solar LoRaWAN flow sensor G1" DN25 (Antratek / EXP-Tech) | `SW3L-LS-EU868-010` | €64.95 / €61.60 |    €77.29 |

Two commercial consequences. First, the `-CB` (BG95 LTE-M) build has to be quoted separately: every price in the workbook is for a different radio — `-NB` is NB-IoT only and `-LB`/`-LS` are LoRaWAN, so neither price is a proxy for a `SW3L-CB`. Second, the workbook mixes probe sizes in the same family: the `-004` rows are DN15 and the `-010` rows are DN25 at the same nominal model name, so a quote line copied without the suffix is ambiguous.

### Packing, size and weight

The §8 packing list reads "SW3L-NB NB-IoT/LTE-M Flow sensor x 1, External antenna x 1" — the `SW3L-NB` wording is a copy-paste from the NB-IoT sibling page, not an indication that the `-CB` ships without a probe: the `YY` order code selects the DW-series probe. Device size **13.0 × 5 × 4.5 cm**, device weight **150 g**, package **14.0 × 8 × 5 cm**, **180 g**. Those figures are the same as several sibling `-CB` pages and look templated for the main unit; ask the distributor for the measured carton if freight matters, and confirm whether the probe ships in the same carton.

### How the device identifies itself

JSON uplinks carry `"Model": "SW3L-CB"` (the Type 3 ThingsBoard wrapper also carries it inside `payload`). HEX uplinks start with the IMEI and IMSI in packed BCD, then a two-byte version field whose **high byte is `0x4F` for the SW3L-CB** and whose low byte is the firmware, e.g. `0x6E` = 110 = v1.1.0. The manual's prose says the low byte in its own sample frame is `0x65` = 101 = v1.0.1, but the printed frame actually contains `0x6E` and an IMSI field — and the manual itself says IMSI was added in v1.1.0. Treat `0x6E` as the sample's real firmware and check your units with `AT+VER`-style queries or the console banner before assuming which build you have.

### Specifications, radio variants and supply design

### Main-unit electrical and interface specification

| Parameter              | Documented value                                                                |
| ---------------------- | ------------------------------------------------------------------------------- |
| Supply voltage         | 2.6 – 3.6 V DC                                                                  |
| Operating temperature  | −40 … +85 °C                                                                    |
| Cellular module        | Quectel BG95-NGFF (NB-IoT + LTE-M / Cat-M1)                                     |
| Battery                | ER26500 + SPC1520, 8500 mAh Li-SOCl₂, non-rechargeable                          |
| Self-discharge         | <1 %/year at 25 °C                                                              |
| Max continuous current | 130 mA                                                                          |
| Max boost current      | 2 A for 1 second                                                                |
| STOP mode              | 10 µA at 3.3 V                                                                  |
| Max transmit           | 350 mA at 3.3 V                                                                 |
| SIM                    | Nano-SIM, NB-IoT or LTE-M data plan                                             |
| Configuration          | BLE 5.1 (recommended) or UART TTL                                               |
| Firmware update        | OTA over BLE, or UART TTL                                                       |
| Location               | GNSS supported, disabled by default (`AT+GPS=0`)                                |
| Uplink protocols       | CoAP, UDP, MQTT/MQTTS, TCP                                                      |
| Payload types          | 0 (HEX), 1 (ThingSpeak), 3 (ThingsBoard), 5 (general JSON)                      |
| Alarm                  | Continuous-flow alarm, `AT+PTRIG=stop_seconds,alarm_minutes` (default disabled) |
| Enclosure              | "Weatherproof enclosure"; no IP rating is quoted on the SW3L-CB page            |
| Flow accuracy          | ±5 %                                                                            |
| Probe temperature      | < 80 °C                                                                         |
| Probe humidity         | 35 – 90 % RH, non-frost                                                         |
| Probe power            | 1 µA at 3.6 V (sensor only)                                                     |
| Probe pressure         | ≤0.8 MPa (DN10), ≤1.75 MPa (DN15 – DN50)                                        |

### Radio: BG95-NGFF and the band-table conflict

The `-CB` build carries a **Quectel BG95-NGFF**. The §1.2 feature list prints NB-IoT on `B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B28/B66/B71/B85` and LTE-M (Cat-M1) on `B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B26/B27/B28/B66/B85`. The detailed NB-IoT list in §1.3 then enumerates **B17 and B70 as well and omits B71**. This is the same inconsistency present on the other `-CB` datasheets in the family. Treat the table as the engineering statement: for Europe the working overlap is B8/B20 (plus B1/B3 on some operators); for North America confirm B2/B4/B12/B13/B66 and ask explicitly about B71/B70/B17 before committing a fleet — then verify the band actually used with `AT+QENG="servingcell"` after the first attach.

### Flow probe matrix

| Node / probe                | Thread       | Flow range     | Pulse constant | Resolution | Max pressure |
| --------------------------- | ------------ | -------------- | -------------- | ---------- | ------------ |
| `SW3L-002-FE` / `DW-002-FE` | G1/4" / DN10 | 0.5 – 6 L/min  | 1377 pulse/L   | 0.73 mL    | ≤0.8 MPa     |
| `SW3L-004` / `DW-004`       | G1/2" / DN15 | 1 – 30 L/min   | 450 pulse/L    | 2.22 mL    | ≤1.75 MPa    |
| `SW3L-006` / `DW-006`       | G3/4" / DN20 | 1 – 60 L/min   | 390 pulse/L    | 2.56 mL    | ≤1.75 MPa    |
| `SW3L-010` / `DW-010`       | G1" / DN25   | 2 – 100 L/min  | 64 pulse/L     | 15.6 mL    | ≤1.75 MPa    |
| `SW3L-020` / `DW-020`       | G2" / DN50   | 10 – 300 L/min | 12 pulse/L     | 83.3 mL    | ≤1.75 MPa    |

All probes: **±5 %** accuracy, **< 80 °C** media temperature, **35–90 % RH (no frost)**, **1 µA @ 3.6 V** sensor-only consumption.

### Derived numbers: resolution and maximum pulse rate

The table above implies two engineering limits that are worth computing before choosing a probe size. The per-pulse volume is `1000 / pulse_constant` millilitres; the pulse frequency at the top of the range is `range × pulse_constant / 60` hertz:

| Probe           | Volume per pulse |              Pulse rate at maximum flow |
| --------------- | ---------------: | --------------------------------------: |
| DN10 (1377 p/L) |          0.73 mL |                                137.7 Hz |
| DN15 (450 p/L)  |          2.22 mL |                                  225 Hz |
| DN20 (390 p/L)  |          2.56 mL | 390 Hz — the highest rate in the family |
| DN25 (64 p/L)   |          15.6 mL |                                106.7 Hz |
| DN50 (12 p/L)   |          83.3 mL |                                   60 Hz |

A leak of one drip per second is roughly 0.05 mL per drip; at DN25 (15.6 mL per pulse) it takes about five minutes to register a single count. That is why the manual's leak logic (`AT+PTRIG`) is based on _continuous flow_, not a small-volume threshold: the DN25 and DN50 bodies are not drip detectors, and the DN15/DN10 bodies suit a single toilet branch.

### What the node actually counts

The flow probe is a passive pulse generator (reed/Hall rotor). The SW3L-CB has one pulse input plus a switchable 5 V excitation output (`AT+5VT`); every pulse increments an internal counter. Two registers turn that counter into a payload:

* **The calculate flag** (`AT+CALCFLAG`, default 450) divides the pulse count into litres. `water_flow` in JSON is `pulse ÷ calculate flag` for the reporting interval.
* **The `Mod` byte** selects whether the reported pulse number is the _total since factory_ (`Mod = 0`) or the _total since the last uplink_ (`Mod = 1`).

With the default flag 450 and the DN25 probe (64 pulse/L) you would under-report by a factor of about seven (450 ÷ 64). Setting the flag is not optional housekeeping — it is part of commissioning.

### Battery and power figures

The `-CB` uses the **ER26500 + SPC1520 Li-SOCl₂ pack, 8500 mAh**, non-rechargeable, self-discharge **<1 %/year at 25 °C**, maximum continuous current **130 mA**, maximum boost **2 A for one second**. Dragino quotes **STOP mode 10 µA at 3.3 V** and **maximum transmit 350 mA at 3.3 V**. The manual mentions a solar-panel variant in FAQ §6.5 ("Why is there no LED response when I press the button on the solar panel model?"), but the SW3L-CB order information lists only `-CB` part numbers; the solar NB-IoT sibling is the `SW3L-NS` in the workbook.

### Hardware, controls, SIM and enclosure

### Board, jumper, boot switch and reset

The board follows the standard Dragino `-CB` layout: host MCU, BG95-NGFF module, nano-SIM holder, antenna connector, the flow-pulse input and 5 V sensor supply terminals, and the battery lead. Four items matter during commissioning:

* **JP2** — the battery jumper. Fitting it powers the device ("Power on Device when put this jumper").
* **SW1** — boot mode. `Flash` is the normal working position and the console prints on UART; `ISP` is the upgrade position (no radio activity, LED inactive). A board left in `ISP` will look completely dead.
* **Reset** — press to reboot the MCU.
* **SIM direction** — follow the arrow printed on the SIM holder; inserting a nano-SIM against the direction is the most common "no attach" cause after a wrong APN.

![Dragino SW3L-CB NB-IoT/LTE-M flow sensor with its probe](https://docs.dragino.com/assets/images/image-20231010090810-1-e26c56e001b949eb770ab9dbebe1c4bb.png)

_The SW3L-CB: a battery-powered NB-IoT/LTE-M main unit with a flow probe fitted on the pipe thread._

![SW3L-CB button and LED indications](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_The single ACT button and the LED patterns: 1–3 s sends an uplink, more than 3 s activates the device, five presses deactivates it._

![SW3L-CB pin definitions, switch and SIM direction](https://docs.dragino.com/assets/images/image-20240730155544-1-f20d3cce3408046bd3c4b7a1caa4e405.png)

_Terminal, switch and nano-SIM orientation drawing from §1.9 of the manual._

### Button, LED and BLE behaviour

| Action on ACT | Behaviour                                                                                                                                                                                                                                                                         |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Press 1 – 3 s | Sends an uplink if the node is already attached. Blue LED blinks once. BLE becomes active for configuration.                                                                                                                                                                      |
| Press > 3 s   | Activates the device: green LED fast-blinks 5 times, the node enters OTA mode for 12 seconds, then starts to attach. Blue LED blinks once to confirm power-on. BLE is active regardless of whether the attach succeeds; when signal is found the blue LED is solid for 3 seconds. |
| Press ×5      | Deactivates the device: red LED is solid for 5 seconds, then deep sleep.                                                                                                                                                                                                          |

The manual adds an operational caution: **when the device is executing a program the button may be ignored** — press it after the current uplink or attach sequence has finished. BLE is only active when you press the button for an uplink, press to activate, or the device powers on or resets; it shuts down 60 seconds after the last activity to save power. This is the designed behaviour, not a fault: if the phone drops the connection, press ACT again.

### Mechanical and probe interface

![DW-006 G3/4 inch flow probe mechanical drawing](https://docs.dragino.com/assets/images/image-20250401133716-2-b9f61558bc96a42cb28516829b29aeea.jpeg)

_Mechanical drawing of the DW-006 probe (G3/4" / DN20) — one of the four standard probe bodies. The DN15, DN25 and DN50 bodies differ in thread and length only._

![DW-020 G2 inch flow probe mechanical drawing](https://docs.dragino.com/assets/images/image-20250401133737-4-4ee0907a5718f5f7c3a055e747164816.jpeg)

_Mechanical drawing of the DW-020 probe (G2" / DN50), the largest body in the family._

The flow body is an inline mechanical meter: the process pipe is cut and the body screwed in with the flow arrow in the direction of travel. The pulse cable enters the main unit's pulse input (and GND); the 5 V excitation is only needed for third-party probes that require it. The unit's own housing is described as weatherproof but **no IP rating is published on the SW3L-CB page** — do not treat it as submersible, and do not bury it.

### Installation orientation

Mount the body with the flow arrow along the pipe and the rotor axis horizontal where the manual's drawing allows; keep the body full of water during flow and free of trapped air. Leave a straight pipe run before and after the body (the usual meter practice is several pipe diameters upstream and two downstream) so the rotor sees an even velocity profile — a body bolted immediately after an elbow will read low. A filter/strainer upstream protects the rotor from grit, and isolation valves on both sides make the probe replaceable without draining the building.

### Commissioning: SIM, power, network attach and AT setup

### Commissioning sequence for the SW3L-CB

1. **Power off, insert the SIM, fit the antenna.** Open the enclosure in a dry place; slide the nano-SIM into the holder in the direction of the arrow; connect the external antenna; then fit the JP2 battery jumper.
2. **Activate the node.** Press and hold ACT for more than 3 seconds: the green LED fast-blinks five times, the node passes through its 12-second OTA window, and starts attaching. The blue LED blinks once at power-on and turns solid for three seconds when a signal is found.
3. **Connect over BLE** with the Dragino BLE tool or the Dragino mobile app, and enter the six-digit **serial access password** printed on the box (`AT+PIN=xxxxxx`). It can be changed later with `AT+PWORD=xxxxxx`.
4. **Snapshot the configuration** with `AT+CFG`; record the model, firmware, APN, server, protocol and interval in the asset record before changing anything.
5. **Set the APN**: `AT+APN=iot.1nce.net` for 1NCE, or the operator's APN. Power-cycle or `ATZ` after a first-time SIM change if the node does not attach.
6. **Pick the protocol and payload** with `AT+PRO=<protocol>,<type>` — for example `AT+PRO=3,5` for MQTT + general JSON, `AT+PRO=2,0` for UDP + HEX. Set `AT+SERVADDR=<host>,<port>`, and for MQTT also `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`.
7. **Set the flow calibration** with `AT+CALCFLAG=<pulses per litre>`: 450 for the DW-004 (DN15), 390 for DW-006 (DN20), 64 for DW-010 (DN25), 12 for DW-020 (DN50).
8. **Test the sensor** with `AT+GETSENSORVALUE`; run water through the probe and confirm the count moves. `AT+SETCNT=0` clears the counter to zero before the acceptance run.
9. **Exercise an uplink** — press ACT for 1–3 seconds, or wait for the interval — then read the last message back with `AT+LDATA` and, if needed, the serial log with `AT+GETLOG` and the cached history with `AT+CDP`.
10. **Leave the site with production settings**: `AT+TDC` to the real reporting interval (default 7200 s), `AT+PTRIG=15,10` if continuous-flow alarm is wanted, and `AT+CLOCKLOG=1,65535,15,8` if clock logging is wanted.

### Working around slow attach: band lock and search order

The general `-CB` manual is direct about the commonest field problem: a BG95 searching every NB-IoT and LTE-M band takes a long time, can fail to attach and then reports **signal 99**. The cure is to steer it.

* `AT+IOTMOD=0` (eMTC/LTE-M), `1` (NB-IoT) or `2` (both) selects the radio technology to search.
* `AT+QBAND=<eMTC_bandval>,<NB-IoT_bandval>` sets the band bitmask for each.
* `AT+QCFG="iotopmode",<0|1|2>,1` and `AT+QCFG="nwscanseq",<00|01|02|03>,1` set the same choice and the scan order from the module side.
* `AT+QCFG="band",<GSM>,<eMTC>,<NB-IoT>,1` is the raw Quectel form; `AT+QBAND` is Dragino's shorthand.

Remember from the general manual: **power the BG95 on with `AT+QSW` before sending Quectel-level commands, and send `AT+QSW` again afterwards to switch it off**, otherwise the module keeps drawing current. After a successful attach, `AT+QENG="servingcell"` prints the band actually in use. A wrong band lock is the fastest way to turn a working site into a silent one — change one variable at a time, and record the original `AT+CFG`.

### Reading back what you set

`AT+CFG` prints the whole configuration in one block. For a single field the manual's convention is `AT+<CMD>=?` to read and `AT+<CMD>=<value>` to write. `AT+GETSENSORVALUE` returns the current measurement, `AT+LDATA` the last uplink payload, `AT+GETLOG` the uplink log and `AT+CDP` the cached records (up to 32 groups of up to 100 bytes each). Take a screenshot of `AT+CFG` and `AT+LDATA` for every node before it leaves the bench.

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

| Command      | Transport                    | Payload               |
| ------------ | ---------------------------- | --------------------- |
| `AT+PRO=1,0` | CoAP                         | HEX (Type 0)          |
| `AT+PRO=1,5` | CoAP                         | general JSON (Type 5) |
| `AT+PRO=2,0` | UDP                          | HEX (Type 0)          |
| `AT+PRO=2,5` | UDP                          | general JSON (Type 5) |
| `AT+PRO=3,0` | MQTT                         | HEX (Type 0)          |
| `AT+PRO=3,1` | MQTT                         | ThingSpeak (Type 1)   |
| `AT+PRO=3,3` | MQTT                         | ThingsBoard (Type 3)  |
| `AT+PRO=3,5` | MQTT                         | general JSON (Type 5) |
| `AT+PRO=4,0` | "TDP" (printed; TCP in §3.3) | HEX (Type 0)          |
| `AT+PRO=4,5` | "TDP" / TCP                  | general JSON (Type 5) |

The `"TDP"` spelling in §2.2 is a typo — §3.3 lists the protocols as `1:COAP, 2:UDP, 3:MQTT, 4:TCP`. Type 1 (ThingSpeak) only makes sense over MQTT. MQTT draws much more power than UDP or CoAP, so increase `AT+TDC` if you choose it.

### The network in one picture

![SW3L-CB network diagram: sensor to NB-IoT network to IoT server](https://docs.dragino.com/assets/images/image-20240801165103-2-d37aeef5a7f20ef68b9ce69067c296ce.png)

_The SW3L-CB network structure: the node attaches to the cellular network, which forwards its payload to the configured server over CoAP, UDP, MQTT or TCP._

### General JSON (Type 5)

The manual's live sample (firmware with IMSI support):

```json
{"IMEI":"868508065605159","IMSI":"454312901015184","Model":"SW3L-CB","alarm:":0,"pulse":231,
 "water_flow":0.51,"battery":3.210,"signal":23,"time":"2025-04-09T03:26:55Z",
 "latitude":0.000000,"longitude":0.000000,"gps_time":"1970-01-01T00:00:00Z",
 "1":[0.00,"1970-01-01T00:00:03Z"],"2":[0.00,"1970-01-01T00:00:24Z"],
 "3":[0.01,"2025-04-09T01:52:23Z"],"4":[0.05,"2025-04-09T01:37:23Z"],
 "5":[0.00,"1970-01-01T00:00:03Z"],"6":[0.00,"1970-01-01T00:00:24Z"],
 "7":[0.01,"1970-01-01T00:00:02Z"],"8":[0.05,"1970-01-01T00:00:01Z"]}
```

Read it as follows. `alarm`, `pulse`, `water_flow`, `battery`, `signal`, `latitude`, `longitude` and `gps_time` are the **values at uplink time**. Entries `"1"`–`"8"` are the **last eight clock-log samples** written by `AT+CLOCKLOG=1,65535,15,8`, each a two-element array of `[water flow, sampling time]`. In this capture 231 pulses ÷ 450 = 0.513 L, printed as `0.51`. GPS was off (`AT+GPS=0`), so latitude, longitude and `gps_time` are zero/epoch. Note the key `"alarm:"` — the colon is inside the quoted key name in the manual's sample, and the same key appears in the Type 3 sample; your parser must accept exactly that spelling (or whatever your firmware actually emits: confirm from a live frame before shipping a decoder).

![General JSON payload (Type 5) from an SW3L-CB in an MQTT client](https://docs.dragino.com/assets/images/image-20250409191512-3-e7c7aaec73f6b081beee6e925d129b84.png)

_A Type 5 JSON uplink as captured in an MQTT client: current values plus the clock-log history in entries "1"-"8"._

### ThingsBoard (Type 3)

Type 3 wraps the general JSON in a `topic`/`payload` envelope, and the manual notes the payload type also re-points the default server to ThingsBoard:

```json
{ "topic": "CB_PUB", "payload": { "IMEI": "864370064394515", "Model": "SW3L-CB", "alarm:": 0,
  "pulse": 358, "water_flow": 0.8, "battery": 3.574, "signal": 28, "latitude": 0.0, "longitude": 0.0,
  "gps_time": "2024-08-02T07:14:24Z", "1": [0.8, "2024-08-02T07:12:42Z"], "2": [0.8, "2024-08-02T06:26:44Z"],
  "3": [0.8, "2024-08-02T06:11:44Z"], "4": [0.8, "2024-07-31T02:05:27Z"], "5": [0.8, "2024-07-31T01:50:27Z"],
  "6": [0.8, "2024-07-31T01:35:27Z"], "7": [0.8, "2024-07-31T01:20:27Z"], "8": [0.8, "2024-07-31T01:05:27Z"] } }
```

The topic in this sample is **`CB_PUB`**, not the `WQS_CB` topic used on the water-quality page. On ThingsBoard you must configure the uplink converter for this nested shape, and the ThingsBoard downlink wrapping rule described in the general `-CB` manual applies (see below).

![MQTT client showing the SW3L-CB uplink](https://docs.dragino.com/assets/images/image-20250409191227-2-4be8d65e8ce1f5fd2a3f2789a54cd94e.png)

_The manual subscribes an MQTT client to the publish topic and shows the raw hex/JSON uplink arriving._

![ThingsBoard dashboard fed by an SW3L-CB](https://docs.dragino.com/assets/images/image-20240802152036-3-0913d9a2104d1a891e51e9fe113c11a8.png)

_The Type 3 ThingsBoard payload shown as a dashboard: pulse, water flow, battery and the history entries are visible._

### ThingSpeak (Type 1)

The Type 1 form is a pure query string with **only seven fields**:

`field1=Total_pulse&field2=Water_sum&filed3=Alarm&filed4=Battery&field5=Singal&field6=Latitude&field7=Longitude`

The manual spells two field names as `filed3` and `filed4` (missing the "d"? no — transposed "field"/"filed") and the signal field as `Singal`, in the same sentence that says the payload "includes only 7 fields". The intended order is: **total pulse, water summary (litres), alarm, battery, signal, latitude, longitude**. There is no timestamp and no clock-log history in Type 1, so do not choose it for a data-logging project.

### Worked payload example and decoder logic

### Worked decode of the manual's HEX sample

The example frame in §2.2.2 is **111 bytes**: a 39-byte header and then nine 8-byte records — the current uplink record and the last eight clock-log entries. Decoding the header:

| Offset | Bytes                     | Field                               | Decoded value                                                                                           |
| -----: | ------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
|    0–7 | `f8 62 40 60 79 15 62 34` | IMEI, packed BCD with a leading `f` | 862406079156234                                                                                         |
|   8–15 | `f4 60 08 70 23 30 00 60` | IMSI, packed BCD                    | 460087023300060                                                                                         |
|     16 | `4f`                      | Model                               | `0x4F` = SW3L-CB                                                                                        |
|     17 | `6e`                      | Firmware                            | 110 = v1.1.0 (the prose says 0x65 = 101; see conflicts)                                                 |
|  18–19 | `0c d4`                   | Battery                             | 3284 mV = 3.284 V                                                                                       |
|     20 | `1a`                      | Signal                              | 26 → about −61 dBm (`0` = −113 dBm or less, `1` = −111 dBm, … `31` = −51 dBm or better, `99` = unknown) |
|     21 | `00`                      | PA4 digital input                   | low                                                                                                     |
|     22 | `00`                      | PB15 digital input                  | low                                                                                                     |
|     23 | `00`                      | Alarm                               | 0 = normal uplink, 1 = water-flow abnormal alarm                                                        |
|     24 | `00`                      | Mod                                 | 0 = total pulse since factory, 1 = total pulse since last uplink                                        |
|  25–26 | `01 c2`                   | Calculate flag                      | 450 pulse per litre                                                                                     |
|  27–30 | `00 00 00 00`             | Latitude                            | 0 — GNSS off or no fix                                                                                  |
|  31–34 | `00 00 00 00`             | Longitude                           | 0 — GNSS off or no fix                                                                                  |
|  35–38 | `00 00 00 00`             | GPS timestamp                       | 0 → 1970-01-01T00:00:00Z                                                                                |
|  39–42 | `00 f6 3e 6d`             | Total pulse                         | 16,137,837                                                                                              |
|  43–46 | `67 f6 53 bd`             | Uplink timestamp                    | 2025-04-09T11:02:21Z                                                                                    |
| 47–110 | 8 × 8 bytes               | Clock-log records                   | pulse (4 bytes) + timestamp (4 bytes) each                                                              |

### The nine records in the sample

Each record is `[pulse, timestamp]`; the sample repeats the same cumulative count because no water was flowing during the log window:

|       # | Offset |      Pulse | Timestamp (UTC)     |
| ------: | -----: | ---------: | ------------------- |
| current |     39 | 16,137,837 | 2025-04-09 11:02:21 |
|       1 |     47 | 16,137,837 | 2025-04-09 11:02:03 |
|       2 |     55 | 16,137,837 | 2025-04-09 11:01:03 |
|       3 |     63 | 16,137,837 | 2025-04-09 11:00:03 |
|       4 |     71 | 16,137,837 | 2025-04-09 10:59:21 |
|       5 |     79 | 16,137,837 | 2025-04-09 10:58:03 |
|       6 |     87 | 16,137,837 | 2025-04-09 10:57:03 |
|       7 |     95 | 16,137,837 | 2025-04-09 10:56:03 |
|       8 |    103 | 16,137,837 | 2025-04-09 10:55:03 |

The earlier reading of this frame as "one byte short" was wrong: 39 header bytes plus nine 8-byte records is exactly 111, and every field lands on its expected boundary (39–42 pulse, 43–46 timestamp, then a regular 8-byte cadence). A decoder should nonetheless reject a frame whose length is not `39 + 8 × (1 + d)` where `d` is the `AT+CLOCKLOG` depth — the payload length varies with `d`.

### Converting counts to litres

`water_flow = pulse ÷ calculate_flag`; `total_pulse ÷ calculate_flag` is the cumulative volume. With the default 450 and the sample's total: 16,137,837 ÷ 450 = **35,861.9 L** since factory reset (about 35.9 m³). If the same pulse count came from a DN25 probe (64 pulse/L), the same bytes would mean 252,153 L — an error of nearly seven times if `AT+CALCFLAG` is left at 450. Change the flag and re-read `AT+CFG` to confirm it took.

### The two flags you must not confuse

* **Alarm (byte 23)** — set by the continuous-flow logic `AT+PTRIG`. `00` normal, `01` water-flow abnormal alarm.
* **Mod (byte 24)** — whether the pulse number is cumulative from the factory (`0`) or since the last uplink (`1`). A dashboard that sums `pulse` blindly will over-count on `Mod=0` nodes and under-count on `Mod=1`.

`AT+MOD` selects the work mode of the device (get or set); the manual documents the `Mod` payload byte but leaves the mapping from `AT+MOD` values to payload behaviour to the command reference — confirm on a live unit before building billing logic on it.

### Cross-check against the JSON sample

The JSON capture is from a different unit and a different moment: `pulse` 231, `water_flow` 0.51, battery 3.210 V, signal 23. 231 ÷ 450 = 0.513, which confirms that `water_flow` is litres per reporting interval even though the manual never writes the unit label. The `"1"`–`"8"` history in that JSON capture carries timestamps in 1970 and some repeated values — the signature of a clock-log array written before the node synchronised its clock with the network. Sync time (`AT+TIMESTAMP`, or let the modem get network time) before enabling `AT+CLOCKLOG`, as §3.9 warns.

### AT command reference and practical configuration recipes

### AT command set as published for the SW3L-CB

General commands (all are `AT+<CMD>?` help, `AT+<CMD>` run, `AT+<CMD>=<value>` set, `AT+<CMD>=?` get):

| Group               | Commands                                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identity and config | `AT`, `AT?`, `AT+MODEL`, `AT+CFG`, `AT+DEUI`, `AT+SLEEP`, `AT+DEBUG`, `AT+PWORD`, `AT+FDR`, `AT+FDR1`                                  |
| Radio and network   | `AT+APN`, `AT+SERVADDR`, `AT+PRO`, `AT+CSQTIME`, `AT+DNSCFG`, `AT+GDNS`, `AT+TLSMOD`, `AT+IPTYPE`, `AT+RXDL`, `AT+QSW`, `AT+TIMESTAMP` |
| Reporting           | `AT+TDC`, `AT+CLOCKLOG`, `AT+GETSENSORVALUE`, `AT+LDATA`, `AT+GETLOG`, `AT+CDP`                                                        |
| Flow logic          | `AT+PTRIG`, `AT+CALCFLAG`, `AT+SETCNT`, `AT+5VT`, `AT+MOD`                                                                             |
| MQTT                | `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`                                                             |
| CoAP                | `AT+URI1` … `AT+URI8`                                                                                                                  |
| GNSS                | `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                                                                                        |
| Downlink / debug    | `AT+DOWNTE` (since v1.1.0), `AT+BKDNS` (since v1.1.0), `AT+TIMESTAMP`                                                                  |

The password, once connected over BLE or UART, is entered at the prompt:

![Entering the six-digit serial access password](https://docs.dragino.com/assets/images/image-20250226165815-1-d3c2886eabf20e0364d03ab409bca4ef.png)

_The serial prompt asks for the password printed on the box; after it is accepted the AT command line is available._

### Recipes that matter in the field

| Aim                               | Command                         | Note                                                                                   |
| --------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------- |
| Change uplink interval            | `AT+TDC=1800`                   | Seconds. Default 7200 (2 h). The introduction's "every 20 minutes" is not the default. |
| Match the probe to litres         | `AT+CALCFLAG=64`                | 450/390/64/12 for DW-004/006/010/020; 1377 for DW-002-FE (confirm allowed).            |
| Zero the counter                  | `AT+SETCNT=0`                   | Or `AT+SETCNT=100` to preset a count.                                                  |
| Enable a leak alarm               | `AT+PTRIG=15,10`                | 15 s stop duration, 10 min alarm timer. `AT+PTRIG=0,0` disables.                       |
| Power a third-party probe for 1 s | `AT+5VT=1000`                   | Milliseconds; default 0 = normally closed 5 V.                                         |
| Hourly clock log, 8 entries       | `AT+CLOCKLOG=1,65535,15,8`      | Start after first uplink; 15-minute interval; 8 entries per uplink.                    |
| Read one measurement now          | `AT+GETSENSORVALUE`             | Returns the current sensor value without waiting for TDC.                              |
| Read last payload                 | `AT+LDATA`                      | The last uplink data, as sent.                                                         |
| Read the cache                    | `AT+CDP`                        | Up to 32 groups, 100 bytes per group.                                                  |
| GNSS on                           | `AT+GPS=1`, `AT+GTDC=24`        | `AT+GNSST=30` extends the search window (seconds).                                     |
| Static DNS fallback               | `AT+BKDNS=1,0,3.69.98.183,1883` | `AT+BKDNS=1,0,NULL` enables without a fallback IP (v1.1.0+).                           |

### What `AT+PTRIG` actually does

`AT+PTRIG=stop_seconds,alarm_minutes` defines two timers. **Stop duration** (default 15 s): if no pulse is seen for 15 s the node considers the flow event over. **Alarm timer** (default 0 = disabled): if flow started and no stop was seen within the alarm window, the node sends an uplink with the alarm byte set. After that alarm the node treats the flow as stopped and starts a new event — so a toilet valve stuck open for an hour at a 10-minute alarm timer produces an alarm every 10 minutes. That is the intended behaviour: the alarm is a repeating heartbeat of a persisting fault, not a one-shot latch.

![AT+CDP output listing saved historical records](https://docs.dragino.com/assets/images/image-20240802155043-8-98258bbb848d0fa485d727814c91c5d8.png)

_AT+CDP prints the cached history records: up to 32 groups of up to 100 bytes each._

![AT+GETLOG output listing the uplink log](https://docs.dragino.com/assets/images/image-20240802155114-9-4b5ccecef327a40146a6814c09e8b016.png)

_AT+GETLOG prints the packets the node has sent, useful for confirming what was actually transmitted._

### Downlinks, clock logging, alarms and report-on-change

### Documented downlink commands for the SW3L-CB

Only two HEX downlink commands are documented on the SW3L-CB page:

| Command                    | Length  | Format                                                                  | Example                                                                                 |
| -------------------------- | ------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `0x01` — set `AT+TDC`      | 3 bytes | `01` + 3-byte interval, big-endian, seconds                             | `01 00 A8 C0` = `AT+TDC=43200` (12 h)                                                   |
| `0x03` — set `AT+CLOCKLOG` | 5 bytes | `03` + `a` + `bbbb` (start second) + `cc` (interval min) + `dd` (depth) | `0301FFFF0F08` = `AT+CLOCKLOG=1,65535,15,8`; `030104B00F08` = `AT+CLOCKLOG=1,1200,15,8` |

The manual warns: **no spaces between bytes** in the downlink payload. There is **no documented downlink** for `AT+PTRIG`, `AT+CALCFLAG`, `AT+SETCNT`, `AT+5VT`, `AT+MOD`, `AT+DOWNTE` or `AT+BKDNS` — the manual prints "No downlink commands for feature" for the last two. If you need to change the leak alarm or the calculate flag remotely, you must use the JSON-form downlink path below, not a HEX code.

### The general `-CB` JSON downlink format

The general `-CB`/`-CS` manual (protocol-stack 004 and later) defines a unified **JSON downlink** that carries any AT command sequence:

```
{"Config":"[ATcommand1;ATcommand2;...]"}
```

Commands are separated by semicolons inside square brackets. The manual's examples:

* immediate settings: `{"Config":"[AT+TDC=360;AT+CSQTIME=5]"}`
* settings that need a reboot: `{"Config":"[AT+SERVADDR=xxx.xxx.xxx.xxx,yyyy;ATZ]"}`, `{"Config":"[AT+PRO=2,0;ATZ]"}`

After the device executes a JSON downlink it answers with an acknowledgement that includes its IMEI: `{"IMEI":"863663069842558","Downklink_Ack":"success"}` (the key is spelled `Downklink_Ack` in the manual). This acknowledgement exists only in JSON mode, and the general manual says UDP servers do not send an automatic ACK at all; the device-side convention is `Confirm=200`.

### ThingsBoard HEX wrapping

The general manual adds a special case: to use HEX-format downlinks on ThingsBoard (`AT+PRO=2,3`) you must set `AT+DWONTE=1,1`, after which a HEX command has to be wrapped in curly braces — for example `{0100012C}`. (Note the manual spells the command `AT+DWONTE` here and `AT+DOWNTE` elsewhere; confirm which one your firmware accepts.)

### What the manual does _not_ promise

* Downlinks are received in the short receive window after an uplink; the window is set with `AT+RXDL`. If the node is asleep at the wrong moment the downlink is lost — there is no store-and-forward for downlinks.
* The general manual's ACK/retransmission feature (`AT+REDPT`) explicitly excludes several `-CB` products (SN50v3-CB, WQS-CB, WSC2-C, RS485-CB, WL03A-CB, SDI-12-CB). SW3L-CB is not named in that exclusion list, but neither is the feature described on the SW3L-CB page — test it before relying on it.
* If no signal (signal 99) is seen for 12 consecutive TDC cycles the device performs an automatic software reset (general `-CB` manual §8.2.6).

### The MQTT subscription as a configuration channel

FAQ §6.2 documents a second remote path: the node can be configured by publishing the AT command to its subscription topic. The FAQ prints the subscription content as `{AT COMMAND}` and shows `AT+5VT=500` being sent from Node-RED; the general `-CB` manual shows the JSON form `{"Config":"[AT+TDC=360;AT+CSQTIME=5]"}`. Treat the JSON form as the documented standard and test the simpler form on your firmware before rolling it out fleet-wide.

![Configuring the SW3L-CB through its MQTT subscription topic](https://docs.dragino.com/assets/images/1698140180821-486-fec2333122538310527193f17ab0d55b.png)

_Node-RED publishes the AT command to the node sub-topic; the node executes it and the UART console shows the change._

![Serial console confirming the MQTT-subscribed AT command](https://docs.dragino.com/assets/images/image-20231024174641-2-e82bcfe4cf930aa8c4499c8cf1dbe65e.png)

_The console output after the subscribed command was executed — the second half of the FAQ 6.2 example._

### Clock logging and time

`AT+CLOCKLOG=a,b,c,d` enables sampling at a fixed clock offset independent of the uplink interval: `a` 0/1 enable, `b` first sampling second (0–3599, or 65535 to start after the first uplink), `c` interval in minutes (0–255), `d` number of entries carried per uplink (max 32). The manual's own example is `AT+CLOCKLOG=1,65535,1,5` — after the first uplink the node records a sample every minute and attaches the last five to each uplink. To switch it off: `AT+CLOCKLOG=1,65535,0,0`.

There is one hard requirement: **synchronise the server time before configuring clock logging**. If the node has not been time-synced, the command only takes effect after the next reset — which is exactly why the JSON sample in §2.2.1 shows 1970 timestamps in the `"1"`–`"8"` entries.

### Power budget and battery-life planning

### The battery in the box

The `-CB` uses the **ER26500 + SPC1520 Li-SOCl₂ pack, 8500 mAh**, non-rechargeable, with a stated self-discharge of **<1 %/year at 25 °C**. Dragino quotes a **10 µA STOP current at 3.3 V**, a **350 mA maximum transmit current at 3.3 V**, a **130 mA maximum continuous current**, and a **2 A / 1 second boost** capability. Those five numbers define the design envelope: the pack tolerates the transmit pulse but the average budget is set by how often you wake the radio.

### An illustrative budget

The manual does not publish a service-life curve for the SW3L-CB, so do the arithmetic yourself and treat it as an estimate. The charge used per uplink is roughly `350 mA × (seconds of active radio) ÷ 3600`. Assuming the radio is active for 10 seconds per uplink (attach + send + listen) and adding 10 µA of sleep current:

| Uplink interval | Uplinks/day | Radio charge/day | Sleep charge/day | Total per year | Crude life from 8500 mAh |
| --------------- | ----------: | ---------------: | ---------------: | -------------: | -----------------------: |
| 20 min          |          72 |           70 mAh |         0.24 mAh |      ≈ 25.6 Ah |               ≈ 4 months |
| 2 h (default)   |          12 |         11.7 mAh |         0.24 mAh |       ≈ 4.4 Ah |                ≈ 2 years |
| 6 h             |           4 |          3.9 mAh |         0.24 mAh |       ≈ 1.5 Ah |              ≈ 5.7 years |
| 12 h            |           2 |          1.9 mAh |         0.24 mAh |       ≈ 0.8 Ah |                > 8 years |
| 24 h            |           1 |          1.0 mAh |         0.24 mAh |      ≈ 0.45 Ah |               > 10 years |

These are arithmetic illustrations, **not a Dragino guarantee**: a poor attach can take tens of seconds, cold cells lose capacity, and every retry is another transmit. The trend is the message — the default 2-hour interval is deliberate, and the introduction's "every 20 minutes" would not survive a multi-year claim. Anything you add (GNSS, long `AT+RXDL` windows, MQTT rather than UDP) spends the same budget.

### Where the charge actually goes

* **Attach and retry.** The largest and most variable term: a band-locked node in good coverage attaches in seconds, a node searching every band can burn minutes per uplink. Follow the band-lock guidance above.
* **Protocol.** MQTT keeps a session and is more expensive than one-shot UDP or CoAP.
* **GNSS.** Off by default (`AT+GPS=0`). A fix can dominate the budget — keep `AT+GTDC` long (e.g. 24 h) and consider whether you need position at all.
* **Receive window.** `AT+RXDL` sets how long the node listens for a downlink after each uplink.

### The solar variant

FAQ §6.5 describes a solar-panel model whose LED stays dark because the battery has entered protection mode; expose the panel to direct sunlight to reactivate it. The SW3L-CB order information lists no `-CS` variant, and the workbook's solar NB-IoT flow sensor is the `SW3L-NS`, a different NB-IoT-only radio. Quote the `-NS` or ask Dragino whether a `-CS` build exists.

### Deployment, installation and scientific placement

### Choosing the probe for the pipe

Match the probe to the pipe diameter and the expected flow range, not to the pipe's nominal bore alone: a DN25 body on a 4 L/min branch is below its 2 L/min floor only at the very bottom of its range, but a DN15 body on a 3 L/h drip line is at the very bottom of its 1 L/min range. Use the flow-range column as a hard window: below the minimum the rotor stalls and you read zero, above the maximum the bearing wears and accuracy degrades.

### Installing the flow body

1. **Isolate and drain** the pipe; cut the section to suit the body; use the thread sealant compatible with potable water (PTFE tape, not oil-based paste).
2. **Fit the body in the flow direction** (arrow on the body). Keep the rotor axis horizontal unless the manual's installation drawing shows otherwise.
3. **Leave straight runs** upstream and downstream of the body — several diameters upstream, two downstream. Avoid fitting directly after a pump, an elbow or a partly-closed valve.
4. **Strain the water** upstream if the supply contains grit or scale; debris is the usual cause of a sticking rotor.
5. **Keep air out.** A body at the top of a loop traps air and reads high or erratically; bleed the line before the acceptance run.
6. **Protect from frost.** The probe is rated < 80 °C and 35–90 % RH with "no frost", so a body in an unheated riser needs insulation, trace heating or draining in winter.
7. **Bolt the main unit clear of the pipe** in a dry, shaded spot; keep the antenna clear of metal and valve actuators; do not submerge the enclosure (no IP rating is stated for it).

### The toilet / continuous-flow use case

The design example in §3.5 is a toilet cistern inlet: a flush is a short flow event, a stuck valve an endless one. Flow must stop within the stop duration (15 s) or the node decides the event never ended, and after the alarm timer (e.g. 10 min) it uplinks an alarm. Choose the DN15 probe (1–30 L/min, 450 pulse/L): a 5 L flush is 2,250 pulses, a clean event. A DN25 or DN50 body would not see the flush at all.

### Third-party flow meters

FAQ §6.4 says a third-party pulse meter can be connected: wire its pulse output to the SW3L-CB pulse input and GND, **make sure the pulse amplitude is below 5 V**, and **do not power the third-party meter from the SW3L-CB** unless you know its current is a few microamps — "otherwise the battery of SW3L-CB will be running out soon". If the probe needs excitation, use `AT+5VT` to window the 5 V supply to the measurement instant only, and set `AT+CALCFLAG` to the meter's pulse-per-litre constant (anything above the documented examples is unconfirmed).

![Wiring a third-party pulse flow meter to the SW3L-CB](https://docs.dragino.com/assets/images/image-20240918172719-1-1a8a15c91b2ac94010025668f79c188a.jpeg)

_FAQ 6.4 connection example: the third-party meter pulse output goes to the pulse input and GND; its amplitude must stay below 5 V._

### Accuracy: what ±5 % does and does not mean

The ±5 % figure is not defined further by the manual. Do not use this node for billing, custody transfer or regulatory submetering: it is not presented as a MID/OIML-approved meter and there is no calibration certificate. Use it for consumption monitoring, leak detection and trend alarm. If a discrepancy appears, check the calculate flag and pulse constant first, then the installation (air, straight run, debris), then the plumbing.

### Placement, antenna and enclosure

* Outside the cabinet the antenna should clear metalwork and be vertical; inside a steel cabinet the signal can drop by tens of dB.
* The enclosure is described as weatherproof; no IP figure is given on the SW3L-CB page. Mount it under a cover, cable glands down.
* Keep the pulse cable run short and out of the same conduit as mains cabling; a long, unshielded run on a 1 µA sensor can pick up noise.
* Record the pipe size, probe serial, `AT+CALCFLAG` value, install date and meter position (e.g. "cold supply to WC-2") at the time of installation — a pulse count with no pipe record is not interpretable later.

### Acceptance test and field checklist

### Bench acceptance (before it leaves the workshop)

* [ ] `AT+CFG` shows the expected model, APN, server, protocol, payload type, `AT+TDC`, `AT+CALCFLAG` and `AT+PTRIG`.
* [ ] Battery measured at the battery connector: ≥ 3.5 V for a fresh Li-SOCl₂ pack.
* [ ] SIM inserted in the correct direction; antenna connected; JP2 fitted; SW1 in `Flash`.
* [ ] `AT+GETSENSORVALUE` and `AT+LDATA` return sensible values; the calculate flag matches the probe constant.
* [ ] A test uplink appears at the server with the correct payload shape, and the decoder produces the same `water_flow` the node reports.
* [ ] Press ACT 1–3 s → an uplink arrives within one attach; press ×5 → the red LED and deep sleep.
* [ ] `AT+CLOCKLOG` set and a second uplink shows the history entries (and no 1970 timestamps).

### Site acceptance (first visit)

* [ ] Run a known volume through the probe (a 10 L container or a calibrated flow meter) and compare `pulse ÷ calculate_flag` with the placed volume — expect within ±5 % plus resolution.
* [ ] Confirm no leak at the joints after the acceptance run; re-tighten only after depressurising.
* [ ] Confirm the alarm: hold flow for longer than the `AT+PTRIG` alarm window and check the alarm byte in the uplink.
* [ ] Confirm the interval: two consecutive uplinks arrive at the expected spacing.
* [ ] Record the final `AT+CFG`, `AT+LDATA`, signal value and the band from `AT+QENG="servingcell"`.
* [ ] Photograph the installation, the probe orientation arrow, the unit mounted, the antenna and the label.

### Handover record

Site name; pipe and probe (e.g. DW-010, DN25); device IMEI and SIM ICCID; APN; server host/port/protocol/payload type; `AT+TDC`; `AT+CALCFLAG`; `AT+PTRIG`; firmware; install date; the initial counter value; and the measured acceptance volume. Store passwords in the password manager, not on the sheet.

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

### Particular checks for SW3L-CB

### Particular checks for the SW3L-CB

**The node reports a flow but the litres look wrong by a factor.** Almost always the calculate flag. `AT+CALCFLAG` defaults to 450 (DW-004); the DN20 needs 390, the DN25 64, the DN50 12, the DN10 1377. Read it back with `AT+CFG`, set it, and re-check on the next uplink.

**Pulse count never moves.** Confirm the probe is wet and actually flowing (below the minimum range the rotor stalls); confirm the pulse wires are on the pulse input and GND and the connector is seated; on a third-party meter confirm its pulse amplitude is < 5 V and that it has its own supply; try `AT+GETSENSORVALUE` while running water and `AT+SETCNT=0` to see the counter start from a known point.

**The leak alarm never fires.** `AT+PTRIG` defaults to `0,0` — the alarm is disabled out of the box. Set `AT+PTRIG=15,10` (or the site's values). Remember the alarm only fires if the flow never stops for the stop duration; a leak that pulses on and off below the stop-duration threshold is not an "event" to the node.

**The node reports nothing for hours after power-on.** The default interval is 7200 s (2 hours); the introduction's "20 minutes" is not the default. Press ACT 1–3 s to force an uplink, or check `AT+TDC`.

**`"alarm:"` is not `"alarm"`.** The manual's JSON sample has the colon inside the quoted key. Confirm what your firmware emits and make the decoder accept both spellings if you have a mixed fleet.

**Clock-log timestamps are 1970.** The node was not time-synced when `AT+CLOCKLOG` was set. Let the modem obtain network time, then reset and re-issue the command.

**Signal is 99 and the node retries forever.** This is Dragino's standard "not attached" signature. Check: SIM supports NB-IoT/LTE-M (a phone SIM does not prove it); the APN is right; the band lock (`AT+QBAND`/`AT+IOTMOD`) is right for the operator; the antenna is connected; the device is not being rejected by the carrier. The general `-CB` manual's troubleshooting list names wrong band lock as the most common cause.

**Console seems frozen after a command.** AT responses can be slow while the MCU talks to the BG95. Wait several seconds before power-cycling.

**The node died after a few weeks at a short interval.** Check the interval, protocol (MQTT is heavier), GNSS state, `AT+RXDL` and the clock-log depth. The 20-minute interval quoted in the introduction spends roughly 6× the default 2-hour budget.

### FAQ and purchasing disambiguation

### FAQ and purchasing disambiguation

**Is the SW3L-CB LoRaWAN?** No. It is NB-IoT/LTE-M (BG95-NGFF). There is no DEVEUI, AppEUI, AppKey, FPort or TTN/ChirpStack registration. The LoRaWAN flow sensor in the workbook is the `SW3L-LB` / `SW3L-LS`.

**What is the difference between SW3L-CB and SW3L-NB?** The radio: `-CB` carries the Quectel BG95-NGFF and supports both NB-IoT and LTE-M (Cat-M1); the `-NB` uses a BC660K-GL and is NB-IoT only. They are separate firmware lines and the HEX model byte and payload details differ — check the model byte (`0x4F` for the `-CB`) before reusing an `-NB` decoder.

**Why is there no `SW3L-CB` price online?** The retailer workbook (18 December 2026) prices only `SW3L-NB`/`SW3L-NS` and the LoRaWAN `SW3L-LB`/`SW3L-LS`. The `-CB` must be quoted separately. Use the `-NB` prices only as a point of comparison, not as a price for the LTE-M part.

**Which probe do I order?** The `YY` suffix: `004` = DN15 (1–30 L/min, 450 p/L), `006` = DN20 (1–60 L/min, 390 p/L), `010` = DN25 (2–100 L/min, 64 p/L), `020` = DN50 (10–300 L/min, 12 p/L). The `002` DN10 exists in the spec table with an MOQ of 200 and a footnote about offshore models.

**Is the probe included?** The order code ends with the probe, and §1.4 lists the probe model per node; the §8 packing list is templated ("SW3L-NB … x 1, external antenna x 1") and does not itemise the probe. Confirm the carton contents with the distributor.

**Can I use a third-party flow meter?** Yes — a pulse-output meter, amplitude < 5 V, connected to the pulse input and GND, with its own supply unless it is a microamp-class device (FAQ §6.4).

**Does the SW3L-CB have GNSS?** Yes, supported and disabled by default. Enable with `AT+GPS=1`; set the interval with `AT+GTDC` (hours) and the search window with `AT+GNSST` (seconds). Zero coordinates and a 1970 GPS timestamp mean "off or no fix".

**Does it control a valve?** No — it has no relay output. It has a 5 V sensor-excitation output (`AT+5VT`), a pulse input and two digital inputs (PA4, PB15). For a contact/valve application look at the `CPL03-CB` or an RS485 relay node.

### Downloads, official sources and flagged documentation conflicts

### Official sources used for this guide

| Resource                                                      | Link                                                                                                |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Dragino documentation centre — SW3L-CB                        | https://docs.dragino.com/docs/NB-IoT/flow-pressure-weight-sensors/sw3l-cb/                          |
| Dragino documentation centre — SW3L-NB (sibling, NB-IoT only) | https://docs.dragino.com/docs/NB-IoT/flow-pressure-weight-sensors/sw3l-nb/                          |
| Dragino documentation centre — SW3L-FB                        | https://docs.dragino.com/docs/NB-IoT/flow-pressure-weight-sensors/sw3l-fb-nb-iot\_lte-m-flow-sensor |
| Dragino general configuration — `-CB` / `-CS` models          | https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/               |
| Dragino FAQ — specify NB-IoT band                             | https://docs.dragino.com/docs/NB-IoT/faqs/specify-nb-iot-band/                                      |
| Firmware and changelog                                        | Firmware download link on the SW3L-CB documentation page (§5)                                       |
| OTA update via BLE                                            | BLE OTA instruction linked from §5 of the manual                                                    |
| UART TTL firmware update                                      | UART update instruction linked from §5 of the manual                                                |

All values in this guide are taken from the SW3L-CB documentation page and the general `-CB`/`-CS` manual as published at the review date. No hardware testing was performed. The retailer snapshot is taken from the Dragino retailer comparison workbook dated **18 December 2026**.

### Documentation conflicts and things to confirm with Dragino

1. **No `SW3L-CB` row in the retailer workbook.** The workbook prices `SW3L-NB`/`SW3L-NS` and the LoRaWAN `SW3L-LB`/`SW3L-LS` only. A `-CB` quotation must be requested separately; the `-NB` price is not the `-CB` price.
2. **Uplink interval: "20 minutes" vs 2 hours.** §1.1 says the sensor "will send water flow volume every 20 minutes"; §3.4 says the default interval is 2 hours and shows `AT+TDC=7200`. The command reference is the engineering statement.
3. **Firmware byte in the sample frame.** The prose says the lower byte `0x65` = 101 = v1.0.1, but the printed frame carries `0x6E` = 110 = v1.1.0 — and the same page says IMSI was added in v1.1.0, and the frame includes an IMSI. The sample is a 1.1.0 frame.
4. **NB-IoT band list.** The feature line includes B71; the detailed §1.3 table adds B17 and B70 and omits B71. Confirm the band list of the firmware you receive.
5. **`alarm:` key.** The general JSON and ThingsBoard samples spell the alarm key with a colon inside the quotes (`"alarm:"`). Confirm what your firmware emits.
6. **ThingSpeak typos and field count.** §2.2.4 says "only 7 fields" and then prints `filed3`, `filed4` and `Singal`. The field order is total pulse, water summary, alarm, battery, signal, latitude, longitude; there is no time field.
7. **"TDP" in §2.2.** The `AT+PRO=4,0` / `4,5` examples say "TDP Connection"; §3.3 lists protocol 4 as TCP.
8. **Calculate-flag examples omit 1377.** §3.7 lists 450, 390, 64, 12 only, while the spec table's DN10 probe needs 1377 pulse/L. Confirm the accepted range.
9. **The DN10 probe is in the spec table but not the order table.** `SW3L-002-FE` is "off-shore only, MOQ 200 pcs" and is not in the §7 `YY` list.
10. **Packing list says `SW3L-NB`.** A copy-paste from the NB-IoT page; the `-CB` order code still selects the `DW-xxx` probe.
11. **No IP rating for the main unit.** Only "weatherproof enclosure" is stated; do not submerge it.
12. **No downlink for the alarm, calculate flag, counter or 5 V output.** Only `0x01` (TDC) and `0x03` (CLOCKLOG) HEX downlinks are documented; the general JSON downlink path is the alternative.
13. **Solar variant.** FAQ §6.5 describes a solar-panel model, but the order information lists no `-CS` part; the workbook's solar NB-IoT flow sensor is the `SW3L-NS`.
14. **`AT+DWONTE` vs `AT+DOWNTE`.** The general `-CB` manual uses both spellings; confirm the command your firmware accepts.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [CPL03-CB pulse and contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [WQS-CB water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [PS-CB pressure and level transmitter](dragino-ps-nb-iot-pressure-level.md) · [SN50v3-CB digital sensor node](dragino-sn50v3-nb-iot-sensor-node.md) · [RAK2470 RS485 Modbus to LoRaWAN converter](../rakwireless/rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md)
