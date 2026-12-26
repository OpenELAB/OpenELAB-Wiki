---
description: >-
  Dragino PS-CB-NA NB-IoT/LTE-M analog sensor node guide: PS-CB-NA-XX-YY (GE/1T,
  M12/M16/M20) order codes, 0-20 mA and 0-30 V input specifications, 3V3/5V/12V
  sensor supply timing, BG95-NGFF band lists,
keywords:
  - Dragino PS-CB-NA
  - PS-CB-NA payload
  - PS-CB-NA AT commands
  - PS-CB-NA manual
  - PS-CB-NA 4-20mA
  - PS-CB-NA analog sensor
  - PS-CB-NA datasheet
  - PS-CB-NA price
  - PS-CB-NA HEX decoder
  - PS-CB-NA JSON
  - PS-CB-NA probe model
  - PS-CB-NA clock log
  - PS-CB-NA downlink
  - PS-CB-NA battery
  - PS-CB-NA wiring
  - NB-IoT analog sensor
  - LTE-M analog sensor
  - PS-CB-NA idc_input
  - PS-CB-NA AT+PROBE
  - PS-CB-NA ROC
---

# Dragino PS-CB-NA Analog Sensor Node: 0-20 mA, 0-30 V, Payload Decode and AT Commands

{% hint style="info" %}
**The PS-CB-NA is Dragino's analogue sensor node for the NB-IoT/LTE-M range: one 0–20 mA current input, one 0–30 V voltage input, one digital interrupt input and switched 3V3 / 5 V / 12 V sensor supplies in an IP66 battery enclosure. It measures nothing by itself — the 4–20 mA transmitter, pH electrode, pressure probe or voltage source is yours to supply and calibrate.** **Setting the probe model matters more than any other parameter.** `AT+PROBE` tells the server what a 12 mA loop current means (pH 7, 2.5 m of water, 0.5 MPa), because the node only ever reports milliamps and volts. **The frame is 113 bytes, model byte `0x46`, firmware `0x70` (112 = v1.1.2): IMEI, IMSI, model/firmware, battery, signal, IN1/IN2, EXTI level and flag, `idc_alarm`, `vdc_alarm`, probe model, latitude, longitude, GPS time, the live IDC and VDC samples, the uplink timestamp and eight clock-log records.** **The same payload chapter is reused by the PS-CB / PS-CB-I5 / PS-CB-I10 pressure and level siblings, and the JSON prints `"Model":"PS-CB"` — so confirm the model byte and firmware before wiring a decoder to a quoted field name.**
{% endhint %}

### What the Dragino PS-CB-NA NB-IoT/LTE-M Analog Sensor Node are — and what they are not

The **Dragino PS-CB-NA NB-IoT/LTE-M Analog Sensor Node** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes: what `PS-CB-NA-XX-YY` actually means

§7 prints the part number as `PS-CB-NA-XX-YY` and then defines both fields:

| Field | Value | Meaning                                                                                                                       |
| ----- | ----- | ----------------------------------------------------------------------------------------------------------------------------- |
| `XX`  | `GE`  | General version. No SIM in the box, no pre-pointed server: fit a nano-SIM, set the APN, choose the protocol and payload type. |
| `XX`  | `1T`  | 1NCE SIM pre-installed (10 years, 500 MB) and the unit pre-configured to the ThingsEye platform.                              |
| `YY`  | `M12` | Cable-gland hole M12 — the smallest entry, for a thin probe lead.                                                             |
| `YY`  | `M16` | Cable-gland hole M16.                                                                                                         |
| `YY`  | `M20` | Cable-gland hole M20 — the largest entry, for a multi-core or shielded analogue cable.                                        |

§7 calls `YY` "the grand connector hole size", a typo for **gland**; the three values are the standard M12/M16/M20 cable-gland threads. Quote the full code — `PS-CB-NA-GE-M12` — because the gland must fit the probe lead: a 4–20 mA pressure transmitter usually needs three wires in a shielded jacket, and a pH electrode with temperature compensator needs more.

### What the box does and does not contain

§8 lists **two items: the PS-CB-NA node and one external antenna.** There is no probe, no SIM (unless `-1T`), no loop power supply, no shield clamp and no calibration certificate. Everything the "analog sensor" measures is whatever you wire to its terminal block.

| Packing figure | PS-CB-NA         | PS-CS-NA (solar sibling) |
| -------------- | ---------------- | ------------------------ |
| Carton         | 170 × 80 × 55 mm | 160 × 105 × 45 mm        |
| Weight         | 250 g            | 285 g                    |

### The family: which suffix is which

| Part                       | Radio                            | Power                                | Note                                                                                                                                  |
| -------------------------- | -------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| **`PS-CB-NA`** (this page) | BG95-NGFF — NB-IoT **and** LTE-M | ER26500 + SPC1520, 8500 mAh Li-SOCl₂ | The analogue **node**.                                                                                                                |
| `PS-NB-NA`                 | BC660K-GL — NB-IoT only          | Same Li-SOCl₂ pack                   | Cheaper NB-IoT-only build, no LTE-M fallback.                                                                                         |
| `PS-NS-NA`                 | NB-IoT                           | Solar panel + rechargeable Li-ion    | The solar counterpart.                                                                                                                |
| `PS-CS-NA`                 | NB-IoT + LTE-M                   | Solar panel + Li-ion                 | Solar `-CB` build; the manual's §8 packing table lists it.                                                                            |
| `PS-LB-NA` / `PS-LS-NA`    | LoRaWAN                          | Li-SOCl₂ / solar Li-ion              | LoRaWAN end devices — no SIM, no BG95, different payload.                                                                             |
| `PS-CB-I5` / `PS-CB-I10`   | NB-IoT + LTE-M                   | Same pack + fitted probe             | **Pressure / level sensors with a 5 m or 10 m submersible probe** — a different product that shares the `-NA` node's payload chapter. |

**`-NA` is the node; `-I5`/`-I10` are instruments with the probe already fitted.** Both answer to model byte `0x46` and to the same JSON field names in the manual, which is exactly why the probe model and the firmware byte have to be recorded per unit.

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing in the workbook                                                | SKU                  |  ex-VAT | incl. VAT |
| ---------------------------------------------------------------------- | -------------------- | ------: | --------: |
| PS-CB-NA — NB-IoT/LTE-M Analog Sensor Node (Antratek)                  | `PS-CB-NA-GE-M12`    |  €72.95 |    €86.81 |
| PS-NB-NA — NB-IoT Analog Sensor Node (Antratek)                        | `PS-NB-NA-GE-M12`    |  €62.95 |    €74.91 |
| PS-NB-NA at EXP-Tech                                                   | `PS-NB-NA-GE-M12`    |  €49.90 |         — |
| PS-NS-NA — Solar Powered NB-IoT Analog Sensor Node (Antratek)          | `PS-NS-NA-GE-M12`    |  €67.95 |    €80.86 |
| PS-LB-NA — LoRaWAN Analog Sensor Node (Antratek)                       | `PS-LB-NA-EU868-M12` |  €54.95 |    €65.39 |
| PS-LB-NA at EXP-Tech                                                   | `EXP-R51-244`        |  €42.80 |         — |
| PS-LB-NA-EU868-M20 (EXP-Tech)                                          | `PS-LB-NA-EU868-M20` |  €42.80 |         — |
| PS-LS-NA — Solar Powered LoRaWAN Analog Sensor Node (Antratek)         | `PS-LS-NA-EU868-M12` |  €59.95 |    €71.34 |
| PS-CB-I5 — NB-IoT/LTE-M Liquid Level Pressure Sensor, 5 m (Antratek)   | `PS-CB-I5-GE`        | €149.00 |   €177.31 |
| PS-CB-I10 — NB-IoT/LTE-M Liquid Level Pressure Sensor, 10 m (Antratek) | `PS-CB-I10-GE`       | €169.00 |   €201.11 |

**What the workbook does not contain.** There is **one** PS-CB-NA row — Antratek `PS-CB-NA-GE-M12` — and no IoT-Shop or EXP-Tech listing at all, so the usual three-retailer comparison cannot be made. There is also no `-1T` row, no M16 or M20 row, and no `PS-CS-NA` solar row. The two `PS-CB-I*` rows are complete instruments, not the node: at €149–€169 they are the cheapest way to see what a fitted probe costs. Treat the €72.95 node price as **node only** — a 4–20 mA transmitter, a pH electrode or a 0–1 MPa probe is a second purchase that can exceed it.

### Specifications, radio variants and supply design

### The node at a glance

| Item                | Value as published                                                      | Where      |
| ------------------- | ----------------------------------------------------------------------- | ---------- |
| Current input (IDC) | 0–20 mA, accuracy 0.02 mA, resolution 0.001 mA                          | §1.3       |
| Voltage input (VDC) | 0–30 V, accuracy 0.02 V, resolution 0.001 V                             | §1.3       |
| Sensor supplies     | 5 V and 12 V outputs (§1.2); a 3V3 rail is implied by `AT+3V3T` (§3.6)  | §1.2, §3.6 |
| Digital inputs      | IN1, IN2 plus a GPIO\_EXTI interrupt pin on the screw terminal          | §2.2.2     |
| Radio               | Quectel BG95-NGFF, NB-IoT and LTE-M (Cat-M1)                            | §1.3       |
| Battery             | ER26500 + SPC1520 pack, 8500 mAh Li-SOCl₂, **not rechargeable**         | §1.2, §4   |
| Supply voltage      | 2.6–3.6 V                                                               | §1.3       |
| Temperature         | −40 … +85 °C (operating)                                                | §1.3       |
| Enclosure           | IP66                                                                    | §1.2       |
| SIM                 | Nano-SIM slot                                                           | §1.2       |
| Local access        | Bluetooth 5.1 (BLE) configuration and OTA; UART TTL                     | §1.7, §3.1 |
| Positioning         | GNSS optional, off by default (`AT+GPS=0`)                              | §2.2       |
| Sleep / transmit    | 10 µA STOP at 3.3 V; 350 mA max transmit at 3.3 V                       | §1.3       |
| Battery limits      | 130 mA continuous, 2 A boost for 1 s, <1 %/year self-discharge at 25 °C | §1.3       |

### Band support — and the table that disagrees with itself

§1.2 lists the bands as features:

* **NB-IoT:** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, **B71**, B85.
* **LTE-M (Cat-M1):** the same list plus **B26 and B27**.

§1.3 then prints a per-band table "Support Bands" that goes B1…B28, B66, **B70**, B85 — it **adds B17 and B70 and drops B71**. Both lists name the same module (BG95-NGFF). Neither list can be taken as authoritative: a `-CB` node is sold into whichever country the operator covers, so confirm the band your carrier uses against the _module datasheet_, not against either table alone. Band lock diagnostics belong in commissioning, not in a permanent configuration, for the same reason.

### Battery and supply design

The pack is a **primary (non-rechargeable) Li-SOCl₂ cell with a supercapacitor**: ER26500 (C-size thionyl chloride) plus an SPC1520 pulse-capable element. It is chosen because Li-SOCl₂ has almost no self-discharge — under 1 % per year at 25 °C — but a poor pulse response, which the SPC1520 covers for the 350 mA transmit burst. The 2 A-for-one-second rating is a pulse figure, not a continuous one; never size a continuously powered sensor from it. The manual's own guidance is to use this pack for long-term, low-rate deployment, and the `-CS`/`-NS` solar variants substitute a rechargeable Li-ion cell for anyone who needs to run a 12 V sensor continuously.

### A 4–20 mA loop powered by the node: what the schematic implies

No external loop supply is needed for a two-wire transmitter **if** it can run from the node's 12 V rail:

1. `12V` terminal → transmitter `+`.
2. Transmitter `−` → the node's `IDC` terminal.
3. Node `GND` → the loop returns through the node's own sense resistor.

With `AT+12VT=1000` the node powers the loop for one second before each sample. A three-wire 4–20 mA transmitter instead takes its supply from `12V`/`5V` and its signal wire goes to `IDC`; a 0–10 V transmitter goes to `VDC` and its ground to `GND`. Both configurations assume the sensor's common-mode range stays inside the node's ratings, and that no external supply is injected into the `IDC`/`VDC` pins — check that before energising, because the inputs are specified only for what the manual states, and the manual publishes no absolute-maximum section.

### What is not specified

There is no published input impedance, no isolation rating, no absolute maximum, no warm-up time, no cable-length limit and no EMC statement on this page. A serious installation plan should request the input schematic and the isolation details from Dragino before connecting a mains-referenced 0–10 V transducer or a long submerged cable.

### Hardware, controls, SIM and enclosure

### The board: jumper, boot switch and reset

![PS-CB-NA motherboard showing jumper JP2, boot switch SW1, reset button and SIM slot](https://docs.dragino.com/assets/images/image-20240730143319-1-02cf48af2f2882f4aeb86df1922aa528.jpeg)

_The PS-CB-NA motherboard: JP2 power jumper, SW1 boot switch, reset button, SIM holder and screw terminal (§1.8)._

| Control         | Function                                                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **JP2**         | Power-on jumper. With JP2 fitted (or bridged) the node is powered; remove it to isolate the battery for storage or shipping. |
| **SW1 — ISP**   | Firmware-upgrade mode. "Device won't have any signal in this mode… LED won't work. Firmware won't run."                      |
| **SW1 — Flash** | Work mode. The firmware runs and prints console output on the UART.                                                          |
| **Reset**       | Reboots the device.                                                                                                          |

If a node is silent on the terminal and the LED does nothing, check **SW1 is in Flash, not ISP** before suspecting the battery — it is the single most common bench mistake with this board, and §1.8.2 says the ISP position produces exactly that symptom.

### Buttons, LEDs and BLE

![PS-CB-NA ACT button and LED behaviour table from the manual](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_ACT button and LED behaviour (§1.6): 1–3 s uplink, more than 3 s activation and OTA window, five presses to sleep._

| Action    | Behaviour                                                                                                                     |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| ACT 1–3 s | Sends an uplink if already attached; the blue LED blinks once and BLE becomes available.                                      |
| ACT > 3 s | **Activates** the device: green LED fast-blinks 5 times, 12 s OTA window, then network attach; blue blinks once when powered. |
| ACT × 5   | **Deactivates** into Deep Sleep; red LED solid for 5 s.                                                                       |

BLE is only active after a button-initiated uplink, a button activation, or a power-on/reset, and **shuts down after 60 s without a connection**. Once the node is awake, BLE stays available whether or not the network attach succeeded — which is how you configure a node on a bench with no coverage. The manual also warns that buttons may be ignored while the firmware is executing a task; wait for the current uplink to finish before pressing again.

### Mechanical and mounting

![PS-CB-NA mechanical drawing with enclosure dimensions and mounting points](https://docs.dragino.com/assets/images/image-20250415140025-1-d77eac87989b7ec385eb78955e5397dd.jpeg)

_Mechanical drawing (§1.9): IP66 enclosure, cable gland and mounting dimensions._

The enclosure is the same wall-mountable IP66 box as the RS485-CB converter, with a single gland at the bottom and the antenna on top. Mount the gland face **down**, leave a drip loop in the probe cable, and keep the antenna clear of metal. Nothing in the enclosure is rated for submersion: the submersible part is the probe, not the node.

### Terminal block and signal names

The manual refers to "the screw terminal" and calls out that **the interrupt pin is a separate pin on it**. The terminals a commissioning technician needs to identify are: the two analogue inputs (`IDC`, `VDC`), the digital pair (`IN1`, `IN2`), the interrupt line (`GPIO_EXTI`), the sensor supplies (`3V3`, `5V`, `12V`) and ground (`GND`). Because the pin-name silkscreen on the PCB and the names in the payload do not always match (the payload calls the interrupt level `interrupt_level` and the flag `interrupt`), photograph the silkscreen and record which wire went to which terminal in the site file.

### SIM card

The SIM is a **nano-SIM** in the holder shown in §1.8.4, inserted with the notch as drawn, power off, and with the SIM's flat contact face towards the board. A handset SIM will usually attach on LTE-M but not on NB-IoT; use an IoT data plan, and record the ICCID on the asset sheet because it appears in no uplink field (the payload carries IMEI and IMSI, not the ICCID).

### Commissioning: SIM, power, network attach and AT setup

### Bench setup: prove the node before wiring anything

Fit the antenna, insert the nano-SIM, fit JP2 and check SW1 is in **Flash**. Connect over BLE (or UART) and send `AT` — you should get `OK`. Then read the state you are about to change: `AT+MODEL`, `AT+VER` if present, `AT+CFG`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+APN`.

### Configure the analogue side first

Three parameters decide whether the analogue value is meaningful at all:

| Parameter          | Command                                                                                      | What to set it to                                                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Probe model        | `AT+PROBE=0003` (3 m water depth), `AT+PROBE=0101` (pressure type A), `AT+PROBE=0000` (none) | Must match the sensor fitted — the server uses it to convert 4–20 mA into engineering units.                                              |
| Sensor supply time | `AT+12VT=1000`, `AT+5VT=1000`, `AT+3V3T=1000`                                                | **5 V and 12 V default to 0 = normally closed.** Until you set a time, a loop-powered transmitter gets no power and the IDC reading is 0. |
| Interrupt mode     | `AT+INTMOD=0` … `3`                                                                          | 0 disables the interrupt and treats the pin as a digital input; 1 both edges; 2 falling; 3 rising.                                        |

Set the supply time for the rail you actually wired (12 V for most loops), then confirm with a multimeter that the terminal comes up for the set number of milliseconds at each sample.

### Prove the loop with a known current

Before the node goes on a mast, feed it a **known** 4 mA, 12 mA and 20 mA (or 0 V, 15 V, 30 V) and check three things: the number the node reports in `AT+GETSENSORVALUE`, the number in the JSON field, and the number your decoder computes after applying the probe model. If those three disagree, the fault is on the server side, not the sensor.

### Then hand over

Record the probe model, the supply times, the interval, the firmware and the calibration date in the asset record. A node with `AT+PROBE` still at `0000` will report milliamps forever while the dashboard shows a plausible-looking but unlabeled number.

The six steps that follow are the general `-CB` commissioning checklist that applies to every Dragino cellular node; the `PS-CB-NA` specifics are the probe model and the supply-rail timing above.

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

### Transports and payload types

`AT+PRO=<transport>,<type>` sets both at once. The manual's own table is short enough to reproduce:

| Setting              | Transport | Payload           | Notes                                                             |
| -------------------- | --------- | ----------------- | ----------------------------------------------------------------- |
| `AT+PRO=1,n`         | CoAP      | 0 = HEX, 5 = JSON | CoAP needs `AT+URI1`…`AT+URI8`; `-CB` parts fix `AT+URI1=11,"i"`. |
| `AT+PRO=2,0` / `2,5` | UDP       | HEX / JSON        | The plainest option; Tago.IO and Node-RED are shown with it.      |
| `AT+PRO=3,0`         | MQTT      | HEX               |                                                                   |
| `AT+PRO=3,1`         | MQTT      | ThingSpeak        | field-oriented, six fields.                                       |
| `AT+PRO=3,3`         | MQTT      | ThingsBoard       | wrapped `topic` / `payload` envelope.                             |
| `AT+PRO=3,5`         | MQTT      | JSON              | The most common dashboard choice.                                 |
| `AT+PRO=4,0` / `4,5` | TCP       | HEX / JSON        |                                                                   |

Two firmware notes from §2.2: **IMSI was added to the payload in v1.1.0**, and **`idc_alarm` / `vdc_alarm` were added in v1.1.2** when report-on-change arrived. A decoder written for an older firmware will see a shorter frame — key it on the frame length or the firmware byte, not on a fixed offset table from a blog post. Beyond the raw formats, the manual shows Node-RED (MQTT/UDP), DataCake (MQTT), Tago.IO (UDP/MQTT), ThingSpeak (`Type=1`), ThingsBoard (`Type=3`) and ThingsEye (1NCE, `-1T`) integrations.

### Type 5 (JSON) and Type 0 (HEX) — the two default formats

Type 5 is a flat JSON object, one level, with values already scaled (milliamps, volts, signal index, battery volts); `time` is UTC ISO-8601, `gps_time` reads `1970-01-01T00:00:00Z` until `AT+GPS=1` has produced a fix, and entries `"1"`…`"8"` are the clock-log samples `[idc, vdc, timestamp]`. Type 0 is the fixed-width 113-byte frame: 8-byte IMEI and IMSI with an `f` prefix, model and firmware bytes, 2-byte battery millivolts, a signal index, the flag block, probe model, latitude, longitude, GPS time, the live IDC and VDC samples, the uplink timestamp and the clock-log records. Both are tabulated field by field in the payload section.

### Type 1 — ThingSpeak

Six fields, in the manual's order: `field1 = idc_input`, `field2 = vdc_input`, `field3 = battery`, `field4 = signal`, `field5 = interrupt`, `field6 = interrupt_level`. §2.2.4 says the payload "includes only four fields" and then lists six — trust the list. Note the manual's own spelling in this section is `idc_intput` / `vdc_intput`; the ThingSpeak field _names_ are yours to choose, but a decoder that pattern-matches on the manual's text will need the typo. ThingSpeak uploads carry no alarm state, no probe model, no coordinates and no clock-log records.

### Type 3 — ThingsBoard

ThingsBoard receives an envelope with a `topic` (`CB_PUB`) and a `payload` object holding the same IMEI / Model / `idc_intput` / `vdc_intput` / battery / signal / latitude / longitude / gps\_time keys plus the numbered clock-log arrays. Choosing `Type=3` also re-points the default server to ThingsBoard, per §2.2.3, so re-check `AT+SERVADDR` after switching.

![ThingsBoard dashboard showing PS-CB-NA telemetry](https://docs.dragino.com/assets/images/image-20240726114549-3-b1492e3a0e72fe539c3c284e711cda5f.png)

_The ThingsBoard view the manual shows for the `Type=3` payload (§2.2.3)._

### MQTT, TLS and downlink configuration

MQTT needs `AT+CLIENT` (client ID), `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC` and `AT+MQOS` (QoS 0–2). The node **subscribes** to the command topic, so the broker ACL must allow subscribe; to change a parameter remotely, publish the literal AT command as the message body — `{AT COMMAND}`, e.g. `AT+5VT=500` — and the node executes it and shows the exchange on its serial console (§6.2). `AT+TLSMOD` selects the TLS mode; `AT+IPTYPE` picks IPv4 or IPv6; `AT+DNSCFG` / `AT+GDNS` set the resolver. For CoAP the path lives in the URI options: `AT+URI1=11,"i"`, `AT+URI2=11,"<uuid>"`, and `AT+URI3`/`AT+URI4` for a second endpoint.

### Worked payload example and decoder logic

### General JSON (Type=5), field by field

The manual's example, captured on firmware v1.1.2 with the ROC fields present (line breaks added here):

```json
{"IMEI":"868508065605159","IMSI":"454312901015184","Model":"PS-CB","idc_input":5.970,
 "vdc_input":0.000,"interrupt":0,"interrupt_level":0,"battery":3.328,"signal":24,
 "idc_alarm":"IDC_INC","vdc_alarm":"NULL","time":"2025-07-11T08:12:42Z",
 "latitude":0.000000,"longitude":0.000000,"gps_time":"1970-01-01T00:00:00Z",
 "1":[4.989,0.000,"2025-07-11T08:04:43Z"],"2":[4.989,0.000,"2025-07-11T07:49:43Z"],
 "3":[0.000,4.993,"2025-07-11T07:34:35Z"],"4":[0.000,4.993,"2025-07-11T07:19:35Z"],
 "5":[0.000,4.991,"2025-07-11T07:04:35Z"],"6":[0.000,1.997,"2025-07-11T06:34:00Z"],
 "7":[0.000,1.100,"2025-07-10T02:19:30Z"],"8":[0.000,15.533,"2025-07-10T02:04:23Z"]}
```

| Key                                 | Units / meaning                                                                                                                    |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `IMEI`, `IMSI`                      | Modem identity; IMSI appears from firmware v1.1.0.                                                                                 |
| `Model`                             | `PS-CB` — the manual prints the short name, not `PS-CB-NA`.                                                                        |
| `idc_input`                         | Live 0–20 mA reading at uplink time, milliamps, three decimals.                                                                    |
| `vdc_input`                         | Live 0–30 V reading at uplink time, volts, three decimals.                                                                         |
| `interrupt`, `interrupt_level`      | GPIO\_EXTI flag (was this packet triggered by the interrupt pin?) and pin level at sample time.                                    |
| `battery`                           | Pack voltage, e.g. 3.328 V.                                                                                                        |
| `signal`                            | CSQ-style index: 0–31, 99 = unknown.                                                                                               |
| `idc_alarm`, `vdc_alarm`            | `NULL` for a normal uplink, `IDC_INC`/`VDC_INC` or `IDC_DEC`/`VDC_DEC` when the uplink was forced by a report-on-change threshold. |
| `time`                              | Uplink timestamp, UTC.                                                                                                             |
| `latitude`, `longitude`, `gps_time` | Last GNSS fix; zero and 1970 until `AT+GPS=1` is enabled.                                                                          |
| `"1"`…`"8"`                         | Clock-log samples: `[idc, vdc, sampling time]`, oldest last, as configured by `AT+CLOCKLOG=1,65535,15,8`.                          |

**Read the clock-log entries with care.** In this example the entries alternate channels — `[4.989, 0.000]`, then `[0.000, 4.993]` — which is the signature of a bench test that moved one source between the two inputs, not two readings of the same loop. Do not assume the node alternates channels: IDC and VDC are sampled in the same record, and a field installation usually shows a steady current on one and zero or a constant on the other.

### HEX (Type=0): the 113-byte frame, byte by byte

Manual §2.2.2 frame (113 bytes). It is the _same_ uplink as the JSON above, which makes it the best cross-check a decoder writer can get:

```
f868508065605159 f454312901015184 4670 0cf2 16 00 00 00 00 02 00 0000 00000000
00000000 00000000 0002 0000 6870c653 137d00006870c59b 137d00006870c217 000013816870be8b
000013816870bb07 0000137f6870b783 000007cd6870b058 0000044c686f2332 00003cad686f1fa7
```

Spaces are added here for readability only — the frame is sent as one continuous 226-character hex string. The grouping above follows the field boundaries: fixed header to offset 20, then the single-byte flags, then the 2-byte probe model, the three 4-byte GPS fields, the two 2-byte live readings, the 4-byte timestamp, and finally the eight 8-byte log records.

|  Offset | Bytes                     | Field                | Decoded in this sample                                |
| ------: | ------------------------- | -------------------- | ----------------------------------------------------- |
|     0–7 | `f8 68 50 80 65 60 51 59` | IMEI with `f` prefix | 868508065605159                                       |
|    8–15 | `f4 54 31 29 01 01 51 84` | IMSI with `f` prefix | 454312901015184                                       |
|      16 | `46`                      | Model                | 0x46 → PS-CB-NA (shared with the PS-CB pressure line) |
|      17 | `70`                      | Firmware             | 0x70 = 112 → **v1.1.2**                               |
|   18–19 | `0c f2`                   | Battery              | 0x0CF2 = 3314 → 3.314 V                               |
|      20 | `16`                      | Signal index         | 22 → about −57 dBm                                    |
|      21 | `00`                      | IN1 level            | low                                                   |
|      22 | `00`                      | IN2 level            | low                                                   |
|      23 | `00`                      | GPIO\_EXTI level     | low                                                   |
|      24 | `00`                      | GPIO\_EXTI flag      | normal (not interrupt-triggered) uplink               |
|      25 | `02`                      | `idc_alarm`          | 2 → decrement-threshold ROC uplink in this frame      |
|      26 | `00`                      | `vdc_alarm`          | 0 → normal                                            |
|   27–28 | `00 00`                   | Probe model          | 0 → none set                                          |
|   29–32 | `00 00 00 00`             | Latitude             | 0 → no fix                                            |
|   33–36 | `00 00 00 00`             | Longitude            | 0 → no fix                                            |
|   37–40 | `00 00 00 00`             | GPS timestamp        | 0 → 1970-01-01                                        |
|   41–42 | `00 02`                   | Live IDC sample      | 2 → 0.002 mA                                          |
|   43–44 | `00 00`                   | Live VDC sample      | 0 → 0.000 V                                           |
|   45–48 | `68 70 c6 53`             | Uplink timestamp     | 1752221267 → 2025-07-11 08:07:47 UTC                  |
|   49–56 | `13 7d 00 00 68 70 c5 9b` | Log record 1         | 4.989 mA, 0.000 V, 08:04:43                           |
|   57–64 | `13 7d 00 00 68 70 c2 17` | Log record 2         | 4.989 mA, 0.000 V, 07:49:43                           |
|   65–72 | `00 00 13 81 68 70 be 8b` | Log record 3         | 0.000 mA, 4.993 V, 07:34:35                           |
|   73–80 | `00 00 13 81 68 70 bb 07` | Log record 4         | 0.000 mA, 4.993 V, 07:19:35                           |
|   81–88 | `00 00 13 7f 68 70 b7 83` | Log record 5         | 0.000 mA, 4.991 V, 07:04:35                           |
|   89–96 | `00 00 07 cd 68 70 b0 58` | Log record 6         | 0.000 mA, 1.997 V, 06:34:00                           |
|  97–104 | `00 00 04 4c 68 6f 23 32` | Log record 7         | 0.000 mA, 1.100 V, 02:19:30                           |
| 105–112 | `00 00 3c ad 68 6f 1f a7` | Log record 8         | 0.000 mA, 15.533 V, 02:04:23                          |

**Each log record is 8 bytes: 2-byte IDC, 2-byte VDC, 4-byte UNIX time** — _value first, timestamp second_. That is the opposite of what the JSON's `[idc, vdc, time]` ordering suggests, so a binary decoder must not read the record as timestamp-first. Every record in this frame reproduces the JSON entry of the same index, which is a free unit test for your decoder.

### Scaling and the worked examples the manual gives

| Field     | Raw        | Conversion            | Result                  |
| --------- | ---------- | --------------------- | ----------------------- |
| IDC       | `27 AE`    | 10158 ÷ 1000          | **10.158 mA**           |
| VDC       | `13 8E`    | 5006 ÷ 1000           | **5.006 V**             |
| Battery   | `0D DE`    | 3550                  | 3.550 V                 |
| Battery   | `0B 49`    | 2889                  | 2.889 V                 |
| Signal    | `13`       | index 19              | about −57 dBm           |
| Latitude  | `015A771E` | 22705950 ÷ 1 000 000  | 22.705950°              |
| Longitude | `11424250` | 114242500 ÷ 1 000 000 | 114.242500°             |
| GPS time  | `6682595D` | 1719818589            | 2024-07-01 15:23:09 UTC |
| Timestamp | `66A31694` | 1721964180            | 2024-07-26 07:23:00 UTC |

Both analogue channels are **fixed-point to three decimals, unsigned**. There is no sign bit: a negative pressure or a reversed loop shows up as a raw value of 0, not as a negative number, because the hardware input range is 0–20 mA and 0–30 V only.

### Probe model: what 12 mA means

`AT+PROBE=aabb` gives the server the scale. `aa=00` selects **water-depth mode** with `bb` the probe's depth in metres (`0003` = 3 m, `000A` = 10 m); `aa=01` selects **pressure mode** with `bb` the transmitter type, A→01 … L→0C; `0000` clears it. The manual's table of worked meanings, all at 12 mA:

| Probe type               | 4–20 mA full scale | Meaning at 12 mA            |
| ------------------------ | ------------------ | --------------------------- |
| pH combination electrode | 0–14 pH            | pH 7                        |
| Water pressure sensor    | 0–5 m              | 2.5 m of pure water         |
| Pressure transmitter     | 0–1 MPa            | 0.5 MPa (air, gas or water) |

Those three examples are consistent with a **4–20 mA** span, where 12 mA is the midpoint. The node itself only transmits milliamps: the probe model is metadata that lets your dashboard apply the right linear map, and it does not add a calibration offset. A pH electrode's own calibration, a pressure transmitter's zero drift and a probe's cable resistance remain the integrator's problem.

### Alarms, the interrupt flag and what triggered the uplink

Two independent mechanisms can force an uplink:

* **External interrupt.** `GPIO_EXTI` with `AT+INTMOD` set to 1, 2 or 3. The HEX `GPIO_EXTI flag` byte (offset 24) and the JSON `interrupt` field say whether _this_ packet was interrupt-triggered; `interrupt_level` / offset 23 give the pin level at sample time.
* **Report on change.** `AT+ROC` compares each new IDC and VDC sample against a stored reference and sends an uplink when the difference exceeds a threshold. `idc_alarm` and `vdc_alarm` then carry `IDC_INC`/`IDC_DEC`/`VDC_INC`/`VDC_DEC` in JSON, or 1/2 in the HEX alarm bytes. §2.2.1's second state prints `"vdc_alarm": "IDC_INC"` — a copy-paste error; the third state correctly says `VDC_DEC`.

A packet can be "normal" (both alarm fields `NULL`, interrupt flag 0) and still be one of the eight clock-log entries — the alarm fields describe the _trigger_, not the content.

### Cached records and the uplink log

`AT+CDP` reads or clears the cached history: **up to 32 groups, each up to 100 bytes** (§3.11). `AT+LDATA` returns the last uploaded frame, and `AT+GETLOG` prints the uplink log. On a site visit, capture all three before clearing anything — they are the only record of what the node tried to send while the SIM was suspended.

![PS-CB-NA clock logging output in the serial console](https://docs.dragino.com/assets/images/image-20240408084118-1-47df85d5954b0ea8fef9245801364c45.png)

_Clock logging (§3.9): the timestamped records that later appear as JSON entries 1–8 and as the eight HEX log records._

### AT command reference and practical configuration recipes

### AT command map

| Command                                                                    | Purpose                                        | Practical note                             |
| -------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------ |
| `AT`, `AT?`, `AT+CFG`                                                      | Attention, short help, print all settings      | Capture `AT+CFG` before changing anything. |
| `AT+MODEL`, `AT+VER`                                                       | Module identity and firmware                   | Record both.                               |
| `AT+TDC`                                                                   | Uplink interval, seconds                       | Default 7200.                              |
| `AT+PRO`                                                                   | Transport and payload type                     | `AT+PRO=3,5` = MQTT + JSON.                |
| `AT+SERVADDR`                                                              | Server host and port                           |                                            |
| `AT+APN`                                                                   | APN                                            |                                            |
| `AT+PROBE`                                                                 | Probe model                                    | §3.7; also downlink 0x08.                  |
| `AT+STDC`                                                                  | Multiple collection, one uplink                | Takes effect **after `ATZ`**.              |
| `AT+CLOCKLOG`                                                              | Time-stamped logging                           | §3.9; downlink 0x03.                       |
| `AT+ROC`                                                                   | Report on change                               | v1.1.2; mode 3 from v1.1.3.                |
| `AT+3V3T` / `AT+5VT` / `AT+12VT`                                           | Sensor supply timing                           | 0 and 65535 differ per rail — see below.   |
| `AT+INTMOD`                                                                | Interrupt trigger mode                         | 0 off / 1 both / 2 falling / 3 rising.     |
| `AT+GETSENSORVALUE`                                                        | Current sensor reading                         | The commissioning sanity check.            |
| `AT+LDATA`, `AT+GETLOG`, `AT+CDP`                                          | Last frame, uplink log, cached records         |                                            |
| `AT+TIMESTAMP`                                                             | UNIX time in seconds                           |                                            |
| `AT+QSW`                                                                   | Power the BG95 module on/off                   | Toggles on each call.                      |
| `AT+IOTMOD`                                                                | RAT: 0 eMTC, 1 NB-IoT, 2 both                  |                                            |
| `AT+CSQTIME`, `AT+IPTYPE`, `AT+TLSMOD`, `AT+DNSCFG`, `AT+GDNS`             | Attach timer, IP version, TLS, DNS             |                                            |
| `AT+URI1`…`AT+URI8`                                                        | CoAP path options                              | `-CB` fixes `AT+URI1=11,"i"`.              |
| `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS` | MQTT credentials and topics                    |                                            |
| `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                            | GNSS on/off, interval, window                  | Off by default.                            |
| `AT+DOWNTE=0,a`                                                            | Downlink debug mode                            | v1.1.0; `0,1` shows raw downlinks.         |
| `AT+PWORD`, `AT+FDR`, `AT+FDR1`                                            | Password, factory reset, reset except password |                                            |
| `AT+SLEEP`, `AT+DEBUG`, `AT+DEUI`, `ATZ`                                   | Sleep state, verbose output, device ID, reboot | `ATZ` is also what applies `AT+STDC`.      |

### Supply timing: the trap that makes the loop read zero

The three supply-time commands do **not** share a convention:

| Command   | Value 0                       | Value 65535     | Example                              |
| --------- | ----------------------------- | --------------- | ------------------------------------ |
| `AT+3V3T` | **Normally open** (default)   | Normally closed | `AT+3V3T=1000` → close after 1000 ms |
| `AT+5VT`  | **Normally closed** (default) | Normally open   | `AT+5VT=1000` → close after 1000 ms  |
| `AT+12VT` | **Normally closed** (default) | —               | `AT+12VT=500` → close after 500 ms   |

So a loop-powered 4–20 mA transmitter fed from `12V` gets **no power at all** on a factory-fresh node until `AT+12VT` is set to a millisecond value (or 65535 for always-on). The 3V3 rail is the opposite: it is on by default, which is convenient for a 3.3 V sensor and wasteful for the battery. Before each sample the node switches the rail on, waits the configured time, reads the input and switches off again (§3.6).

### Recipes that get used

```
// Water-depth probe, 3 m type, 12 V loop, one-second warm-up
AT+PROBE=0003
AT+12VT=1000
AT+TDC=3600
AT+CFG

// Report on change: check every 60 s, alarm on >3 mA or >500 mV
AT+ROC=1,60,3000,500

// Alarm when current drops below 3 mA (v1.1.3 mode 3)
AT+ROC=3,60,0,3000,0,5000

// Twelve samples every 10 s, one uplink, then reboot to apply
AT+STDC=1,10,12
ATZ

// Clock log: start after the first uplink, 15-minute interval, 8 records
AT+CLOCKLOG=1,65535,15,8

// Rising-edge interrupt on GPIO_EXTI
AT+INTMOD=3

// Capability check: what do the ROC settings read back as?
AT+ROC=?

// Read the last frame and the cache before clearing
AT+LDATA
AT+CDP
```

`AT+STDC` is the one command in this group whose effect is deferred: §3.8 prints "Attention: Take effect after ATZ" on both the enable and the disable example. Send `ATZ` and let the node re-attach before you conclude the command did nothing.

### CoAP and MQTT specifics

For CoAP: `AT+URI1=11,"i"` (fixed on `-CB` parts), `AT+URI2=11,"<endpoint-uuid>"`, and a second endpoint in `AT+URI3`/`AT+URI4`; `AT+PRO=1,5` selects CoAP with JSON. For MQTT the manual's §6.2 shows the subscription path: publish the bare AT command to the subscribe topic — `AT+5VT=500` — and the node applies it. That is the same mechanism as a downlink, which is why the downlink table and the MQTT table contain the same settings.

### Downlinks, clock logging, alarms and report-on-change

### Downlink codes

| Code   | Command                          | Bytes after the code | Example                   | Effect                                                           |
| ------ | -------------------------------- | -------------------- | ------------------------- | ---------------------------------------------------------------- |
| `0x01` | `AT+TDC`                         | 3                    | `01 00 A8 C0`             | Interval 43200 s (12 h). `A8C0` = 43200.                         |
| `0x03` | `AT+CLOCKLOG`                    | 5                    | `03 01 FF FF 0F 08`       | `AT+CLOCKLOG=1,65535,15,8`.                                      |
| `0x06` | `AT+INTMOD`                      | 3                    | `06 00 00 03`             | Rising-edge trigger. `06 00 00 00` disables.                     |
| `0x07` | `AT+3V3T` / `AT+5VT` / `AT+12VT` | 3                    | `07 01 01 F4`             | Supply 01 = 3V3, 02 = 5V, 03 = 12V; then 2 bytes of time.        |
| `0x08` | `AT+PROBE`                       | 2                    | `08 00 03`                | `AT+PROBE=0003` (3 m water depth); `08 01 01` → `AT+PROBE=0101`. |
| `0x09` | `AT+ROC`                         | 6 or 9               | `09 01 00 3C 0B B8 01 F4` | Mode 1, 60 s, 3000 µA, 500 mV.                                   |
| `0xAE` | `AT+STDC`                        | 4                    | `AE 01 02 58 12`          | `AT+STDC=1,600,18`.                                              |

### Report on change (0x09)

Two formats exist.

**Firmware v1.1.2 — 8 bytes:**

```
0x09  aa  bbbb  cccc  dddd
      │   │     │     └── VDC threshold, millivolts
      │   │     └──────── IDC threshold, microamps
      │   └────────────── detection interval, seconds
      └────────────────── mode: 00 off, 01 mode 1, 02 mode 2
```

| Downlink                  | Equivalent command      |
| ------------------------- | ----------------------- |
| `09 01 00 3C 0B B8 01 F4` | `AT+ROC=1,60,3000,500`  |
| `09 02 00 78 00 00 01 F4` | `AT+ROC=2,120,0,500`    |
| `09 02 00 78 0B B8 01 F4` | `AT+ROC=2,120,3000,500` |

**Firmware v1.1.3 — mode 3, 10 bytes:** `09 03 aa aa bb cc cc dd ee ee` where `aa aa` is the interval in seconds, `bb` the IDC direction (0 = alarm below threshold, 1 = above), `cc cc` the IDC threshold in µA, `dd` the VDC direction, `ee ee` the VDC threshold in mV.

| Downlink                        | Equivalent command           |
| ------------------------------- | ---------------------------- |
| `09 03 00 3C 00 0B B8 00 13 38` | `AT+ROC=3,60,0,3000,0,5000`  |
| `09 03 00 B4 01 0B B8 01 13 38` | `AT+ROC=3,180,1,3000,1,5000` |
| `09 03 01 2C 00 0B B8 01 13 38` | `AT+ROC=3,300,0,3000,1,5000` |

**Mode 1 versus mode 2.** Mode 1 refreshes the comparison value only when a threshold is crossed; mode 2 also refreshes it on every regular transmission, so an alarm is always measured against the most recent uplink. For a slow-drifting 4–20 mA loop, mode 2 is the safer default.

### Clock logging (0x03)

`AT+CLOCKLOG=a,b,c,d`: `a` = 0 disable / 1 enable; `b` = first-sampling start second (0–3599, or 65535 = start after the first uplink); `c` = sampling interval in minutes (0–255); `d` = how many entries to attach per uplink (max 32). The manual's own examples: `AT+CLOCKLOG=1,65535,1,3` — after the first packet, one record a minute, last three attached to each uplink.

| Downlink            | Command                    |
| ------------------- | -------------------------- |
| `03 01 FF FF 0F 08` | `AT+CLOCKLOG=1,65535,15,8` |
| `03 01 04 B0 0F 08` | `AT+CLOCKLOG=1,1200,15,8`  |

Two manual notes to respect: **synchronise the server time before configuring this command**, otherwise it only takes effect after the next node reset; and the disable recipe in §3.9 is printed as `AT+CLOCKLOG=1,65535,0,0`, which leaves the enable bit at 1 — the safer disable is `AT+CLOCKLOG=0,0,0,0`, and `d = 0` achieves the same thing. The field `b` is a _delay_ in seconds before the first sample, not a wall-clock second of the hour; the manual's phrase "start second" reads like wall-clock but both examples treat it as a delay (65535 = after the first uplink).

### Downlink mechanics and caveats

Downlinks arrive during the node's receive window after an uplink. `AT+RXDL` lengthens the window, at an energy cost; `AT+DOWNTE=0,1` (v1.1.0) makes the node print the raw downlink so you can see what the server sent. Write the bytes **without spaces** in the platform's payload field — §3.9 says so explicitly even though its own examples are spaced. A downlink that sets `AT+STDC` still needs the `ATZ` to take effect, and a downlink that changes the payload type does not re-point the server the way `Type=3` does when used locally.

### Power budget and battery-life planning

### The numbers as published

| Mode                   |                               Figure | Source |
| ---------------------- | -----------------------------------: | ------ |
| STOP (deep sleep)      |                       10 µA at 3.3 V | §1.3   |
| Max transmit           |                      350 mA at 3.3 V | §1.3   |
| Max continuous current |                               130 mA | §1.3   |
| Max boost current      |                          2 A for 1 s | §1.3   |
| Battery                | ER26500 + SPC1520, 8500 mAh Li-SOCl₂ | §4     |
| Self-discharge         |                  < 1 %/year at 25 °C | §1.3   |
| Supply voltage         |                            2.6–3.6 V | §1.3   |

### What 8500 mAh actually buys

The arithmetic is dominated by the sensor, not the radio. Take the manual's figures:

* Sleep: 10 µA → **0.24 mAh/day**.
* One uplink a day, 350 mA for roughly 10 s including attach and receive: **≈ 1 mAh/day**.
* A 4–20 mA transmitter powered for 1 s per hour at 20 mA: 20 mA × 24 s ÷ 3600 = **≈ 0.13 mAh/day**.
* The same transmitter powered for 30 s every 15 minutes: 20 mA × 2880 s ÷ 3600 = **16 mAh/day** — a hundred times the radio.

At \~1.5 mAh/day the 8500 mAh pack would suggest a decade of life — which is why the datasheet says "several years": the limit is the cell's **self-discharge (under 1 %/year)** and passivation, not the load. At 16 mAh/day the same pack is a 500-day battery, and any continuous 12 V sensor turns this into a mains-powered design that needs the solar sibling.

### Design rules

1. **Keep the 5 V and 12 V rails off except during sampling.** They default to normally closed; leave them there and set a millisecond window with `AT+12VT` / `AT+5VT` just long enough for the probe to settle.
2. **Watch the 3V3 rail's default.** It is normally **open** out of the box, so a sleeping node with nothing on 3V3 still pays for it. Set `AT+3V3T=65535` (normally closed) if nothing uses it.
3. **Choose the interval from the sensor, not from the radio.** `AT+TDC` between 1 and 6 hours is typical; `AT+STDC` and `AT+ROC` both add uplinks you did not schedule.
4. **Never design around the 2 A boost.** It is a 1-second pulse for the radio, not a supply for a load.
5. **The pack is not rechargeable.** Once an ER26500 pack is spent it is replaced, not charged; the solar variants (`-NS`, `-CS`) are the rechargeable builds.

### Reading the pack charge from the payload

The battery field (2 bytes, millivolts) is the pack's terminal voltage at uplink time; the manual's examples, `0x0DDE` = 3550 mV and `0x0B49` = 2889 mV, bracket the useful range. A Li-SOCl₂ cell sits near 3.6 V for most of its life and falls steeply at the end: below about 3.0 V (especially with a signal index above 30) is the "pack nearly spent" signature, and a reading that collapses only during transmit points at a poor contact or cold joint, not the cell.

The LEDs are not a battery gauge: blue blinks once per uplink, green fast-blinks five times on activation and red is solid for 5 s on deactivation — none of it reflects charge. On a solar variant, a dead LED means the battery protection has tripped and §6.3 says the fix is sunlight.

### Deployment, installation and scientific placement

### What the node is for

§1.4 lists smart buildings, logistics, smart metering, smart agriculture, smart cities and smart factory. In practice an analogue node earns its place wherever the sensor you already own speaks **4–20 mA or 0–10 V** rather than RS485: a two-wire pressure transmitter in a tank, a pH electrode with a 4–20 mA head, a 0–10 V anemometer or a 4–20 mA level probe in a sump. It is the wrong choice for a sensor that needs excitation, a bridge or a thermocouple, and it measures one loop at a time.

### Wiring practice

![PS-CB-NA 0-20 mA input wiring diagram](https://docs.dragino.com/assets/images/image-20230904112121-3-b62809575a806acf3d381ddb6470d2a2.png)

_The 0–20 mA input wired to a current source (§2.2.2): the IDC terminal accepts the loop current directly._

![PS-CB-NA connected to a two-wire 4-20 mA sensor](https://docs.dragino.com/assets/images/image-20240730150222-2-8aa3d57bb1d02b84abd9b257eb03f064.png)

_A two-wire 4–20 mA transmitter: the node's 12 V rail feeds the loop and the return current is measured on IDC (§2.2.2)._

* **Two-wire 4–20 mA.** `12V` → transmitter `+`; transmitter `−` → `IDC`. The loop is powered by the node and measured at the same time. Set `AT+12VT` before you expect a reading.
* **Three-wire 4–20 mA or 0–10 V.** Supply from `12V` or `5V`, signal to `IDC` or `VDC`, ground to `GND`. Three-wire sensors are not loop-powered and read their own supply.
* **Shielded cable.** Earth the shield at the cabinet end only; a shield earthed at both ends in a field installation is the usual cause of a noisy 4–20 mA reading.
* **Long cable.** Loop current is immune to cable resistance; a 0–10 V signal is not, so prefer 4–20 mA for a run beyond a few tens of metres.

### Siting

| Probe                  | Placement                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Water depth / pressure | At the level you want to measure, with the probe's own zero at the datum. Submersible probes are sealed; the node never is.         |
| pH electrode           | In the process stream or a flow cell, not in still water; keep the reference junction wet and record the calibration buffer values. |
| Air / gas pressure     | Tapped off the vessel or duct, with a condensate trap; the transmitter's own range determines the scale.                            |

### Installation sequence

1. **Mount the enclosure** gland-down, antenna clear of metal, cable entry at the bottom.
2. **Wire the loop** with the gland and drip loop in place; leave a service loop so the probe can be removed without cutting the cable.
3. **Set the analogue parameters** (`AT+PROBE`, `AT+12VT`/`AT+5VT`) before the node goes on the wall, while the terminal is still reachable.
4. **Seal the gland**, check the IP66 rating is not compromised by an over-thick cable, and photograph the terminal block, the label and the probe for the asset record.

### Acceptance test and field checklist

### Bench acceptance (before it goes to site)

Run this with a current source and a calibrated DC supply, not with the real probe.

| Step | Action                                                      | Pass criterion                                                               |
| ---: | ----------------------------------------------------------- | ---------------------------------------------------------------------------- |
|    1 | `AT`, `AT+CFG`, `AT+MODEL` over BLE                         | Replies `OK`, model and firmware recorded.                                   |
|    2 | `AT+PROBE=<your model>` then `AT+PROBE=?`                   | Reads back the value you set.                                                |
|    3 | `AT+12VT=1000` (or `AT+5VT=1000`), then `AT+GETSENSORVALUE` | Terminal voltage appears during the sample.                                  |
|    4 | Feed **4.000 mA**, **12.000 mA**, **20.000 mA**             | JSON `idc_input` within the 0.02 mA accuracy at each point.                  |
|    5 | Feed **0 V**, **15 V**, **30 V** on `VDC`                   | `vdc_input` within 0.02 V at each point.                                     |
|    6 | Trigger `GPIO_EXTI` with `AT+INTMOD=3`                      | Uplink arrives, `interrupt` = 1, `interrupt_level` follows the pin.          |
|    7 | `AT+ROC=1,60,3000,500`, then step the current by 5 mA       | An unscheduled uplink with `idc_alarm` = `IDC_INC` or `IDC_DEC`.             |
|    8 | `AT+CLOCKLOG=1,65535,15,8`, wait three intervals            | Entries `"1"`…`"8"` present in the JSON and eight 8-byte records in the HEX. |
|    9 | Decode one HEX frame with your server-side decoder          | Matches the JSON of the same uplink to three decimals.                       |

### Field acceptance

* Uplink arrives at the interval set with `AT+TDC`; `time` is current UTC.
* `battery` above 3.4 V on a fresh pack; `signal` between 2 and 30.
* Live IDC and VDC match the local instrument (a hand-held meter on the loop).
* `latitude`/`longitude` are 0 and `gps_time` is 1970 **unless** `AT+GPS=1` was intended — then a fix within the documented window.
* The enclosure is IP66-closed, gland down, antenna clear, no cable strain.
* Asset record holds: model, IMEI, IMSI, ICCID, firmware, probe model, supply times, interval, server, protocol, payload type, calibration date and photographs.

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

### Particular checks for PS-CB-NA

* **Terminal is silent, LED dead.** SW1 in ISP; JP2 not fitted; flat pack. Check in that order, then try a fresh battery.
* **`AT+GETSENSORVALUE` returns 0.000 mA with a loop-powered transmitter.** `AT+12VT` still at 0 (normally closed). Set a millisecond window and repeat.
* **IDC reads a value but the dashboard shows a different physical quantity.** The probe model is wrong or unset. `AT+PROBE` only labels the range; your dashboard must apply the 4–20 mA span for that model.
* **Reading is exactly 4.000 mA.** Correct behaviour for a zero-scale 4–20 mA transmitter; if you expected 0 mA, the transmitter is four-wire loop-powered wrongly or is a 0–20 mA device that starts at zero.
* **No `idc_alarm` / `vdc_alarm` keys in the JSON.** Firmware older than v1.1.2. Check the firmware byte (offset 17) and the `AT+VER` reply.
* **`AT+STDC` seems to do nothing.** It is deferred until `ATZ`; the manual states this on both its enable and its disable example.
* **Clock-log entries are missing or stale.** Server time was not synchronised when `AT+CLOCKLOG` was set; the command only takes effect after a node reset. `d` = 0 sends no entries.
* **Downlink accepted but no effect.** Bytes pasted with spaces, wrong code length (0x01 needs 3 bytes, 0x03 five, 0x07 three, 0x09 six or nine, 0xAE four), or the payload type in use cannot carry the reply.
* **MQTT downlink ignored.** The node subscribes to `AT+SUBTOPIC`; the broker ACL must allow subscribe and the message body must be the bare AT command, e.g. `AT+5VT=500`.
* **Payload length is not 113 bytes.** An older firmware (before v1.1.2) omits the alarm bytes; a different model shares the `0x46` byte with the PS-CB pressure line. Confirm `AT+MODEL`.

### FAQ and purchasing disambiguation

**What is the difference between PS-CB-NA and PS-CB-I5?** The `-NA` is an analogue _node_ with a bare 0–20 mA and 0–30 V input; the `-I5`/`-I10` are pressure/level instruments with a submersible probe already fitted. Both answer to model byte `0x46` and share the manual's payload chapter.

**Can it power my 4–20 mA transmitter?** Yes, from the `12V` rail, provided the transmitter works within the rail's current and the loop voltage it needs. But the 12 V rail is **normally closed** by default: set `AT+12VT` to a millisecond value (or 65535) or the reading will be 0.000 mA.

**Is the input 0–20 mA or 4–20 mA?** The hardware range is 0–20 mA. A 4–20 mA transmitter reads about 4.000 at zero; subtract the offset in the server. The manual's examples of "12 mA means pH 7 / 2.5 m / 0.5 MPa" all assume the 4–20 mA span.

**Why does my JSON say `"Model":"PS-CB"`?** The manual prints the short family name in the payload example. Key your decoder on the HEX model byte (0x46) and the firmware byte; the JSON model string is not a variant discriminator.

**What does `AT+PROBE` actually change?** Nothing in the measurement. It stores a probe-model code that travels in the payload so the server can convert milliamps to engineering units. Without it the node still reports milliamps, but the dashboard cannot know what they mean.

**How many records can I store?** The manual documents up to 32 cached groups of up to 100 bytes (`AT+CDP`) and up to 32 clock-log entries per uplink (`AT+CLOCKLOG` field `d`). The two are different mechanisms: `AT+CLOCKLOG` attaches records to each uplink; `AT+CDP` reads the cache.

**Does it support LTE-M as well as NB-IoT?** Yes — `-CB` is the BG95-NGFF with both. `AT+IOTMOD` selects 0 eMTC, 1 NB-IoT or 2 both. The `-NB` sibling is NB-IoT only.

**Does it work with `AT+STDC` in both directions?** `AT+STDC=1,...` collects **VDC** repeatedly; `AT+STDC=2,...` collects **IDC**. Both take effect after `ATZ`.

**How do I get the data into ThingsBoard or ThingSpeak?** Use `AT+PRO=3,3` for ThingsBoard or `AT+PRO=3,1` for ThingSpeak — remember the Type 3 JSON uses `idc_intput` / `vdc_intput` (the manual's spelling).

### Downloads, official sources and flagged documentation conflicts

### Official sources used for this guide

| Source                                                 | URL                                                                                                                                         | Used for                                                              |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| PS-CB-NA product manual (Dragino Documentation Center) | [docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/ps-cb-na](https://docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/ps-cb-na/) | All specifications, payload examples, AT commands and downlink codes. |
| PS-CB-NA section §2.2 payload formats                  | same page                                                                                                                                   | Type 0, 1, 3 and 5 examples and the 113-byte layout.                  |
| Dragino retailer comparison workbook                   | `Dragino_Retailer_Product_Comparison.xlsx`, 18 December 2026                                                                                | Retailer snapshot, SKUs and prices.                                   |

### Downloads and related pages linked from the manual

| Resource                        | Link                                                                                                                                                                                                      | Purpose                                                             |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| General CB/CS configuration     | [docs.dragino.com/docs/NB-IoT/general-configuration](https://docs.dragino.com/docs/NB-IoT/general-configuration/)                                                                                         | Attach-network and server-connection procedures (§2.1).             |
| Firmware update                 | [docs.dragino.com/docs/NB-IoT/firmware-update](https://docs.dragino.com/docs/NB-IoT/firmware-update/)                                                                                                     | Firmware, changelog and the two update paths.                       |
| BLE OTA upgrade                 | [BLE upgrade for NB-IoT/LTE-M end node](https://docs.dragino.com/docs/NB-IoT/firmware-update/ble-upgrade-for-nb-iot-lte-m-end-node/)                                                                      | The recommended OTA method (§5).                                    |
| UART TTL upgrade                | [UART TTL upgrade for NB-IoT/LTE-M devices](https://docs.dragino.com/docs/NB-IoT/firmware-update/uart-ttl-upgrade-for-nb-iot-lte-m-devices/)                                                              | The cabled alternative.                                             |
| BG95 vendor datasheet folder    | [Dropbox — Vendor Datasheet / BG95](https://www.dropbox.com/scl/fo/1mzflb9p9kx15btnc11gr/ALDWTvDjuVoXvDJuYWCRh5U/Vendor%20Datasheet/BG95?dl=0\&rlkey=ku98jt8u30coqy66saebai2co\&subfolder_nav_tracking=1) | The module's own AT command set and band tables (§6.1).             |
| Battery info and power analysis | [Dropbox — battery info](https://www.dropbox.com/scl/fo/nejxzbxj4gk06khxrvv3e/AFb1Uad9Q-DELiSY9EAue-o?rlkey=wtnykrtkf4xkbcmwqcgrsorjw\&st=67p29vd7\&dl=0)                                                 | ER26500 + SPC1520 details and replacement (§4).                     |
| Support                         | support@dragino.com (Mon–Fri, 09:00–18:00 GMT+8)                                                                                                                                                          | Include model, firmware, `AT+CFG`, a raw payload and the photo set. |

### Documentation conflicts and things to confirm with Dragino

1. **Band table contradicts the feature list.** §1.2 has **B71** and no B17/B70; §1.3 prints B17 and **B70** and drops B71. Both name the BG95-NGFF.
2. **`"Model":"PS-CB"` in the JSON**, not `PS-CB-NA`; and the HEX model byte `0x46` is described as "for PS-CB-NA" on a page whose pressure siblings (`PS-CB-I5`/`I10`) also emit `0x46`. The payload chapter is shared.
3. **`vdc_alarm` state text.** §2.2.1's second state prints `"vdc_alarm": "IDC_INC"`; the third correctly prints `VDC_DEC`.
4. **`0–20 mA` versus `4–20 mA`.** §1.1 says "4 20mA, 0 30v input" while §1.2 and §1.3 say 0–20 mA; the two agree only if the range is 0–20 mA and 4–20 mA is a signalling convention — yet the probe-model examples assume a 4–20 mA span.
5. **Supply voltage 2.6–3.6 V** here, while the PS-CB/PS-CS sibling pages print 2.5 V for the same battery pack.
6. **"5v and 12v output" only.** `AT+3V3T` exists in §3.6, so a 3V3 rail exists too — and its default (normally open) differs from the 5 V/12 V default (normally closed).
7. **Order-code wording.** §7 calls `YY` "the grand connector hole size" — a typo for gland. The heading shows `PS-CB-NA-XX-YY` but the list below only spells out the two field names.
8. **The shared clock-log example.** The JSON says the entries come from `AT+CLOCKLOG=1,65535,15,8`, and §3.9's example uses `1,65535,1,3`; and the disable recipe `AT+CLOCKLOG=1,65535,0,0` leaves the enable bit set.
9. **Downlink example typos.** §3.9 captions both `0x03` examples "Set SHT record time" (a copy from an SHT sensor page) and shows spaced bytes while the text says "there must be no Spaces".
10. **ThingSpeak field count.** §2.2.4 says "only four fields" and then lists six; the same section spells the keys `idc_intput` / `vdc_intput`.
11. **The two worked examples are different uplinks.** The JSON `time` is 08:12:42 with `idc_input` 5.970 mA; the HEX has 08:07:47 and a live IDC of 0.002 mA. Do not cross-validate them field-for-field beyond the clock-log records, which do match.
12. **Clock-log record order.** The HEX stores `IDC, VDC, timestamp` per 8-byte record (value first); the JSON reads `[idc, vdc, time]` — take the byte order from the frame, not from the JSON's key order.
13. **Workbook coverage.** Only one PS-CB-NA row (Antratek `PS-CB-NA-GE-M12`, €72.95 ex-VAT); no IoT-Shop or EXP-Tech listing, no `-1T`, no M16/M20, no `PS-CS-NA`. A three-retailer comparison is therefore impossible from this workbook.
14. **Unpublished data.** No input impedance, isolation rating, absolute maximum, loop compliance voltage, warm-up time or EMC statement. Request them before connecting a mains-referenced transducer.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [PS-CB pressure and level transmitter](dragino-ps-nb-iot-pressure-level.md) · [S31-CB temperature and humidity node](dragino-s31-cb-nb-iot-temperature-humidity.md) · [RS485-CB converter](dragino-rs485-nb-iot-converter.md) · [SN50v3-CB sensor node](dragino-sn50v3-nb-iot-sensor-node.md) · [WSC2-C weather station](dragino-wsc2-nb-iot-weather-station.md) · [RAK2470 RS485 Modbus to LoRaWAN converter](../rakwireless/rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md)
