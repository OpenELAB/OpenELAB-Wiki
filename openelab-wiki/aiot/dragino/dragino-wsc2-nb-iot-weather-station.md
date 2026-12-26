---
description: >-
  Dragino WSC2-C NB-IoT/LTE-M weather station transmitter guide: WSC2-C-XX
  (GE/1T) order codes, WSS-09 nine-in-one and WSS-08 rain sensor specs, BG95
  band lists, 76-byte PMMOD=1 HEX decode with offsets,
keywords:
  - Dragino WSC2-C
  - WSC2-C payload
  - WSC2-C AT commands
  - WSC2-C manual
  - WSC2-C weather station
  - WSC2-C HEX decoder
  - WSC2-C JSON
  - WSC2-C price
  - WSC2-C datasheet
  - WSC2-C WSS-09
  - Dragino weather station
  - WSC2-C wind_angel
  - WSC2-C voise
  - WSC2-C PMMOD
  - WSC2-C AT+DYSENSOR
  - WSC2-C rain gauge
  - WSC2-C downlink
  - NB-IoT weather station
  - LTE-M weather station
  - WSC2-C battery
---

# Dragino WSC2-C Weather Station: Wiring, Payload Decode and AT Commands

{% hint style="info" %}
**The WSC2-C is the main unit of Dragino's weather-station kit — a weather-proof NB-IoT/LTE-M transmitter with three RS485 sensor ports, one pulse-count input and a 12 V charge input. It measures nothing on its own: the WSS-09 nine-in-one sensor, WSS-08 optical rain gauge and the WSS-2x RS485 sensors are bought separately.** **It is a powered installation, not a battery logger.** Sensors run only from an external 12 V supply (solar panel → MPPT → storage battery); the internal 1,000 mAh Li-ion pack keeps only the transmitter alive, and the manual states plainly that sensor values "will become invalid" when external power is off. **The sample frames carry model byte `0x6E`, firmware `0x6E` (110 = v1.1.0) and a 76-byte PMMOD=1 / 74-byte PMMOD=0 layout that includes the unusual-looking keys `wind_angel` and `voise`.** **Siblings share the WSC2 name — `WSC2-C` is this 3-port BLE/OTA unit, `WSC2-N` is the NB-IoT-only build, `WSC2-L` is LoRaWAN, and `WSC2-Compact-*` is a smaller solar station with a different sensor set — so read the suffix before comparing a quote.**
{% endhint %}

### What the Dragino WSC2-C NB-IoT/LTE-M Weather Station Transmitter are — and what they are not

The **Dragino WSC2-C NB-IoT/LTE-M Weather Station Transmitter** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes: what `WSC2-C-XX` actually means

| Field | Value | Meaning                                                                                                                      |
| ----- | ----- | ---------------------------------------------------------------------------------------------------------------------------- |
| `XX`  | `GE`  | General version — no SIM, no pre-pointed server. Fit a nano-SIM, set the APN, choose the protocol and payload type yourself. |
| `XX`  | `1T`  | 1NCE SIM pre-installed (10 years, 500 MB) and the unit pre-configured to the ThingsEye server.                               |

Unlike `SN50v3-CB` or `PS-CB-NA` there is **no gland-size field**: the sensor cable is moulded, so the order code stops at `-GE` or `-1T`. Quote it in full — `WSC2-C-GE` — because `WSC2-N-GE` (NB-IoT only) and `WSC2-Compact-CS-GE` (solar, compact sensor set) are different products at different prices.

### What the box does and does not contain

§9 is explicit: **"the WSC2-C only includes the wireless transmitter"**. A working station is a bill of materials, not one SKU: the main unit with its antenna connection and 1-to-3 sensor cable; sensors (WSS-09, WSS-08, WSS-21…27, or a DR-RG-6P tipping bucket); the **DR-F6C-4M** one-to-four adapter if more than three sensors are wanted; a solar panel, MPPT controller, 12 V battery and cabinet — which Dragino recommends buying **locally**; and a mast, pole bracket or wall (the unit is wall-attachable).

### The WSC2 family: which suffix is which

| Part                      | Radio                           | Battery / power                     | Sensors                                   | Note                                               |
| ------------------------- | ------------------------------- | ----------------------------------- | ----------------------------------------- | -------------------------------------------------- |
| **`WSC2-C`** (this page)  | BG95-NGFF, NB-IoT + LTE-M       | 12 V charge input + internal Li-ion | WSS-09, WSS-08, WSS-21…27                 | 3 RS485 ports, 1 pulse input, BLE 5.1, OTA.        |
| `WSC2-N`                  | NB-IoT only (BC660K-GL class)   | Same architecture                   | Same WSS set                              | Cheaper NB-IoT-only build.                         |
| `WSC2-L`                  | LoRaWAN (EU868 in the workbook) | Same architecture                   | Same WSS set                              | No SIM; needs a gateway.                           |
| `WSC2-Compact-CS`         | NB-IoT/LTE-M                    | Solar + Li-ion                      | **DR-RG-6P, DR-THP-6P, DR-IL-6P** (6-pin) | Smaller solar-first station, different connectors. |
| `WSC2-Compact-NS` / `-LS` | NB-IoT / LoRaWAN                | Solar + Li-ion                      | DR-\* 6-pin set                           | The NB-IoT or LoRaWAN compact build.               |

_WSS- and DR-_-6P sensors are not interchangeable.\*\* A WSS-09 bought for a `WSC2-C` will not plug into a `WSC2-Compact`, and the DR-THP-6P is not the WSS-25.

### Sensor options and what each one adds

| Sensor                  | Measures                                                                                                      | Interface | Notes                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------- |
| **WSS-09**              | Wind speed and direction, temperature, humidity, pressure, illumination, PM2.5, PM10, noise — nine parameters | RS485     | Flagship head; full specification in §1.3. Runs on 12 V. |
| **WSS-08**              | Rainfall, optical                                                                                             | Pulse     | 9–30 VDC, 6 cm sensing diameter, pulse output.           |
| **WSS-21**              | Listed in the Order Info sensor options without a description                                                 | RS485     | Confirm the parameter with Dragino before quoting.       |
| **WSS-22**              | Wind speed and wind direction                                                                                 | RS485     | —                                                        |
| **WSS-23**              | CO₂ and particulate matter                                                                                    | RS485     | `AT+PMMOD` must match the sensor fitted.                 |
| **WSS-24**              | Rain and snow detection, heated                                                                               | RS485     | The heater dominates the winter power budget.            |
| **WSS-25**              | Temperature, humidity, illuminance, barometric pressure                                                       | RS485     | —                                                        |
| **WSS-26** / **WSS-27** | Global radiation 300–3000 nm / PAR 400–700 nm                                                                 | RS485     | —                                                        |
| **DR-RG-6P**            | Rainfall, tipping bucket                                                                                      | Pulse     | 0.2 mm per pulse — set `AT+FACTOR=2,10`.                 |
| **DR-F6C-4M**           | 1-to-4 adapter cable                                                                                          | —         | Required when more than three sensors are connected.     |

**Only one pulse input exists.** The 1-to-3 cable carries a single `Count` line and the manual warns the COUNT "can be only use for one sensor": a pulse rain gauge excludes any second pulse device. RS485-A/B are a shared bus and can carry several sensors at distinct Modbus addresses — the four `AT+DYSENSOR` slots A1–A4.

### Retailer comparison snapshot (workbook dated 18 December 2026)

Transmitters, all EXP-Tech ex-VAT: `WSC2-C-GE` €92.00 · `WSC2-N-GE` €82.40 · `WSC2-Compact-CS-GE` €92.00 · `WSC2-Compact-NS-GE` €82.40 · `WSC2-Compact-LS-EU86` €71.20. LoRaWAN `WSC2-L`: €71.28 (IoT-Shop, `DG-WSC2-L`) and €57.30 (EXP-Tech, `WSC2-L-EU868`). IoT-Shop also lists a "WSC2-compact Weather Station Main Unit" at €83.18 with no SKU.

Sensors: `WSS-09` €525.00 (EXP-Tech) or €767.43 (IoT-Shop, `DG-WSS-09`) · `WSS-08` €98.65 (IoT-Shop) · `WSS-22` €76.80 · `WSS-23` €120.00 · `WSS-24` €43.20 · `WSS-25` €83.20 · `WSS-26` €229.00 · `WSS-27` €232.00 · `DR-RG-6P` €94.00 · `DR-THP-6P` €23.70 · `DR-IL-6P` €18.50 · `DR-6P-YCX-10M` €32.00 (EXP-Tech).

**Three gaps.** There is **no Antratek row for the WSC2-C at all**, so the usual three-retailer comparison cannot be made; no **WSS-21** row although the manual lists it; and the IoT-Shop Compact main unit at €83.18 has no SKU to match it to a variant.

**The transmitter is the cheap part.** WSC2-C-GE at €92 plus a WSS-09 at €525 is €617 before solar panel, MPPT, battery, cabinet and mast — the opposite of an LHT65-style node, where the radio dominates the cost.

### Specifications, radio variants and supply design

### The transmitter at a glance

| Item                    | Value as published                                                                                                  | Where            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------- |
| Cellular module         | NB-IoT / LTE-M (`-CB`, Quectel BG95-NGFF class); the `-NB` sibling is NB-IoT only                                   | §1.1, §5         |
| Uplink and payload      | TCP, MQTT, MQTTS, UDP, CoAP; general JSON (`Type=5`), HEX (`Type=0`), ThingSpeak (`Type=1`), ThingsBoard (`Type=3`) | §1.1, §2.3       |
| SIM / configuration     | Nano-SIM; AT commands over BLE 5.1 (recommended) or UART, plus cellular downlink; OTA firmware update               | §1.2, §3.1, §6   |
| Sensor interfaces       | 3 × RS485 port on a 1-to-3 cable (VCC, GND, RS485-A, RS485-B, Count) + 1 pulse-count input                          | §3.4.1           |
| 3rd-party sensors       | Up to four RS485/Modbus sensors at 4800 baud (type codes A1–A4)                                                     | §3.3.3           |
| Supply                  | 12 V input / recharge; sensors powered externally only                                                              | §1.1, §4.2       |
| Internal battery        | 1,000 mAh rechargeable Li-ion (see the 3,000 mAh conflict)                                                          | §1.1, §4.2, §5.1 |
| Power draw              | 18 mA @ 12 V (§4.1); idle 4 mA, transmit max 40 mA without external sensor (§5.2)                                   | §4.1, §5.2       |
| Temperature / enclosure | −20 °C to +60 °C; IP66 (§1.2) but §5.1 says IP65; wall-attachable                                                   | §1.2, §5.1, §5.3 |
| Default interval; size  | 2 hours (`AT+TDC=7200`); dimensions not published — §5.9 points to the LSn50v2 drawing                              | §2.4, §5.9       |

### Three band lists on one page — and only one belongs to the -CB part

§1.2 prints three separate lists:

* **"For -NB Bands":** B1, B2, B3, B4, B5, B8, B12, B13, B17, B18, B19, B20, B25, B28, B66, B70, B85.
* **"For -CB Bands":** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, **B71**, B85.
* **"CAT-M1 / LTE-M Bands":** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, **B26, B27**, B28, B66, B85.

The two NB-IoT lists differ exactly where it matters: `-NB` has **B17 and B70** and no B71; `-CB` has **B71** and neither B17 nor B70; LTE-M adds B26 and B27. Then §5.1 ("Features") repeats **only the -NB list** on a page whose sample frames are `-CB`/BG95 — a copy-paste from the `WSC2-N` page. **Use the §1.2 -CB list** and confirm B17/B70/B71 with Dragino before specifying a country that depends on them.

### WSS-09 nine-in-one sensor specification (§1.3)

| Parameter      | Range         | Accuracy                    | Note                                                                     |
| -------------- | ------------- | --------------------------- | ------------------------------------------------------------------------ |
| Wind speed     | 0–60 m/s      | ±(0.2 m/s + 0.02 × v)       | Ultrasonic — no start-up wind strength needed.                           |
| Wind direction | 0–359°        | ±3°                         | Ultrasonic, **built-in electronic compass** — no north alignment needed. |
| Temperature    | −40 to +80 °C | ±0.5 °C                     |                                                                          |
| Humidity       | 0–99 % RH     | typ. ±3 % RH                |                                                                          |
| Air pressure   | 0–120 kPa     | ±0.15 kPa at 25 °C, 101 kPa |                                                                          |
| Noise          | 30–120 dB     | ±0.5 dB                     | Reported as the `voise` field.                                           |
| PM2.5 / PM10   | 0–1000 µg/m³  | ±3 % FS                     | 1 µg/m³ resolution.                                                      |
| Illumination   | 0–200 klux    | ±7 % at 25 °C               | Reported as `illumination` in lux.                                       |

The table omits the WSS-09's **supply voltage and current** and says nothing about **field calibration** of the optical PM and noise channels. Ask Dragino for the sensor manual's electrical table before sizing the solar system.

### WSS-08 optical rain gauge (§1.4) and the RS485 limits

**WSS-08:** 9–30 VDC input, 6 cm sensing diameter, pulse output. It shares the single `Count` input with the DR-RG-6P — you cannot run both — and its **mm-per-pulse is not stated** here: the `AT+FACTOR` examples are written for the DR-RG-6P's 0.2 mm.

| RS485 limit      | Value                                                                | Source             |
| ---------------- | -------------------------------------------------------------------- | ------------------ |
| Baud rate        | **4800 bps only** (WSS-0X must be re-set from 9600)                  | §3.3.3, §7.3, §8.1 |
| Bus / slots      | RS485-A and RS485-B shared; four DIY slots (`Type_Code` A1–A4)       | §3.3.3, §3.4.1     |
| Query / response | ≤ 10 bytes each ("max can receive")                                  | §3.3.3             |
| CRC              | Optional — `has_CRC=1` and a CRC failure sets valid data to 0        | §3.3.3             |
| Timing           | Per-sensor timeout, ms (example 1500); global window `AT+DTR` 5–10 s | §3.3.3, §3.3.5     |
| Sensor supply    | ≤ 12 V (§8.1)                                                        | §8.1               |

The 10-byte response window is the hard constraint: a typical 4-register float read (13 bytes with header and CRC) does not fit — pick a 1–2 register reading or use a converter.

### Supply, charger and battery

The **12 V input** both **charges the internal pack** and, through the external-power adapter (§5.8.3), **powers the three sensor ports**. The pack is a **1,000 mAh rechargeable Li-ion** cell (§1.1, §1.2, §4.2, §5.1); the `WSC2-N` and `WSC2-Compact` pages quote 3,000 mAh. §4.2 is unambiguous: **"All sensors are only power by external power source. If external power source is off, all sensor won't work"** — the unit keeps transmitting on its cell but "the sensors value will become invalid". §4.1 gives **18 mA at 12 V** for the main unit alone and refers to a sensor chapter this page does not contain.

### Hardware, controls, SIM and enclosure

### Motherboard layout, pin mapping and the three ports

![WSC2-C motherboard pin mapping](https://docs.dragino.com/assets/images/image-20240412165523-2-57481597394b924075d3125f52fef711.png)

_WSC2-C pin mapping from §5.7 — board header, sensor bus and count line._

Each of the three sensor connectors on the 1-to-3 cable carries **the same five pins**:

| Pin     | Meaning                                                              |
| ------- | -------------------------------------------------------------------- |
| VCC     | Sensor supply from the external 12 V adapter (not the internal cell) |
| GND     | Ground                                                               |
| RS485-A | Modbus A — shared bus                                                |
| RS485-B | Modbus B — shared bus                                                |
| Count   | Pulse/interrupt input (`GPIO_EXTI`) — **one sensor only**            |

So without the DR-F6C-4M adapter you get **three** physical connectors and up to **four** logical RS485 sensors only if some share a connector — which is what "RS485-A, RS485-B can be used to connect multiply sensors" means. Four separate cables means buying the adapter.

### Cable colours: the two "❌" traps

Two different cables are documented and both invert black and red:

**1-to-4 splitter main cable (§5.8.1)** — feeds the WSC2-C from the charger: **red** → GND of the battery-charging board (✅), **black** → the same GND (❌), white → RS485-A, green → RS485-B, yellow → GPIO\_EXIT (count).

**Single-interface cable (§5.8.2)** — the sensor-side plug: **red** → Power ✅ pin, **black** → Power ❌ pin, white → RS485-A, green → RS485-B, yellow → pulse interrupt pin, orange → not used, can be cut off.

![Single-interface cable wire definition](https://docs.dragino.com/assets/images/image-20250529100822-2-f1597ee43014f5b6b12d4f45c036e3fd.png)

_The single-interface cable: red is power, black is the unused pin, white/green are RS485 A/B, yellow is the pulse line._

**On both cables red is the one that works and black is the trap.** Verify with a meter before powering a sensor: a swapped supply on an RS485 sensor is usually the end of that sensor.

### External power adapter: what it feeds

![WSC2-C external power supply diagram](https://docs.dragino.com/assets/images/1764762175985-134-4bf1c6aacfe520ddaa0dcd722d8e0777.jpg)

_§5.8.3 — the adapter both charges the WSC2-C host battery and powers the three sensor interfaces._

The adapter has two jobs: **charge the internal battery** and **feed the three sensor ports directly**. That is why the sensor ports go dead the moment external 12 V is removed while the radio keeps transmitting on its own cell.

### The weather-station kit as installed

![Dragino WSC2-C weather station kit](https://docs.dragino.com/assets/images/1757317255557-476-59908a3301a7bd7c18b1a9f2274a3b82.png)

_The WSC2-C main unit as supplied: transmitter and multi-port sensor cable — sensors are separate items._

![Dragino WSS-09 nine in one weather sensor](https://docs.dragino.com/assets/images/image-20250505190455-1-70ce485378f1feeb61edbea154941900.png)

_The WSS-09 nine-in-one head: ultrasonic wind, temperature, humidity, pressure, light, PM2.5, PM10 and noise in one RS485 sensor._

### Button, LEDs and BLE behaviour

![WSC2-C button and LED panel](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_§5.5 — the ACT button and status LEDs inside the enclosure lid._

* **Act button:** hold for **more than 1 second** to force an uplink (§2.4); pressing it also wakes the device and activates BLE (§5.6). The manual cautions that the button may be invalid while the device is executing a program.
* **LEDs:** positions are shown but no state table is printed — treat them as activity indications, not diagnostics.
* **BLE** is not always on. It starts on a forced uplink, on activation, or at power-on/reset, and shuts down after **60 seconds** of no activity. Press ACT, connect within the minute, re-press if you miss it.

### Enclosure, rating and sleep states

* §1.2 says **IP66**; §5.1 says **IP65**. Ask for the test certificate if the rating is contractual.
* **Wall-attachable**; operating temperature **−20 °C to +60 °C** (§5.3) — the transmitter, not the WSS-09 (rated to −40 °C), is the cold-end limit of the system.
* §5.9 gives no drawing, only "Refer LSn50v2 enclosure drawing" — an obvious copy-paste and a warning that the drawing you find belongs to another product.
* A **nano-SIM slot** sits inside the enclosure (§1.2); fit the SIM with power off, before activation.
* §5.4 describes **deep sleep** (storage/shipping, no network attach) and **working mode** (join, sample, send, listen, then idle at the same consumption as deep sleep). There is no streaming mode: the WSC2-C is a periodic reporter and `AT+TDC` is the knob.

### Commissioning: SIM, power, network attach and AT setup

### First, the power chain — before any AT command

```
solar panel ──► MPPT charge controller ──► 12 V storage battery ──► ┌─ WSC2-C 12 V input (charges internal 1,000 mAh pack)
                                                                    └─ adapter ─► 3 × sensor port (VCC/GND)
```

The manual's two notices are the design rules: **"All weather sensors and WSC2-C are powered by MPPT solar recharge controller"** and **"Weather sensors won't work if solar panel and storage battery fails"**; and the panel, battery, MPPT and cabinet should be **bought locally** because of shipping and import limits.

![WSC2-C network structure](https://docs.dragino.com/assets/images/image-20250116134502-2-476321b23857a2291699c2a71c399bbb.jpeg)

_§2.2 — the network structure: sensors on RS485, WSC2-C on NB-IoT/LTE-M, server on the far side._

### The activation rule that catches everybody

> The main unit **detects external sensors only when it is activated.** Connect the sensor and switch on its external power _before_ activating; if you connect or power a sensor afterwards, **reactivate** the main unit.

That is §8.1's first note and the commonest reason a WSC2-C reports nothing about a sensor that is visibly wired and powered. So: build the power chain and confirm 12 V at the adapter; connect every sensor, powered, A→A and B→B; check each sensor runs at **4800** baud (an inherited WSS-0X is 9600); insert the SIM with power off; **then** activate so the detection pass runs; only then read the uplink.

### Commissioning sequence in eight steps

1. **Connect to the AT interface.** BLE via the Dragino app is the recommended route; UART is the alternative. Press ACT to wake BLE (60 s window) and enter the six-character password from the box label. Add a line break after every command.
2. **Dump before changing.** `AT`, `AT+CFG`, `AT+MODEL`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+APN`, `AT+COUNTMOD`, `AT+PMMOD`, `AT+DYSENSOR`, `AT+FACTOR`, `AT+GETLOG` — photograph the output.
3. **Confirm the sensor set.** `AT+GETSENSORVALUE` is the fastest proof that the WSS-09 is answering at all.
4. **Choose the particulate mode.** `AT+PMMOD=1` for PM2.5/PM10 (shipment default), `AT+PMMOD=0` for CO₂. Wrong mode means two fields of nonsense.
5. **Set the rain path.** `AT+FACTOR=2,10` for a DR-RG-6P, then `AT+COUNTMOD=1` for a running total — the factory default, interrupt mode, sends an uplink on a tip but no rainfall total.
6. **Set a commissioning interval.** `AT+TDC=300` while testing, back to `AT+TDC=7200` for production; ACT (1 s+) forces a single uplink.
7. **Attach.** `AT+APN`, `AT+IOTMOD=1` (NB-IoT) / `0` (eMTC) / `2` (both), `AT+CSQTIME` to bound the search.
8. **Point at the server and freeze.** `AT+PRO=3,5` MQTT + JSON, `AT+PRO=4,0` TCP + HEX, `AT+PRO=1,5` CoAP + JSON, `AT+PRO=2,0` UDP + HEX; then `AT+SERVADDR` and the MQTT or CoAP `AT+URI*` credentials. Decode one uplink, write the working values down, set the production interval and re-check.

### Reading the station as an instrument

The payload mixes sensor fields with diagnostics that are not decoration: `interrupt` and `interrupt_level` say whether the packet was an alarm or a schedule; the flag byte's `s_flag` says whether the sensor was recognised at all; `battery` and `signal` separate "sensor failed" from "radio failed". Good values with a falling `battery`, or `signal` 99 ("not known or not detectable"), is a different problem from a healthy battery with `s_flag` zero.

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

| `AT+PRO=` first value | Transport             | Combine with          | Example                    |
| --------------------- | --------------------- | --------------------- | -------------------------- |
| `1`                   | CoAP                  | `,0` HEX or `,5` JSON | `AT+PRO=1,5` → CoAP + JSON |
| `2`                   | UDP                   | `,0` HEX or `,5` JSON | `AT+PRO=2,0` → UDP + HEX   |
| `3`                   | MQTT (MQTTS with TLS) | `,0` HEX or `,5` JSON | `AT+PRO=3,5` → MQTT + JSON |
| `4`                   | TCP                   | `,0` HEX or `,5` JSON | `AT+PRO=4,0` → TCP + HEX   |

Payload types are `Type=0` HEX, `Type=1` ThingSpeak, `Type=3` ThingsBoard, `Type=5` general JSON. ThingSpeak is "only valid for ThingsSpeak Platform"; `Type=3` is a "special design for ThingsBoard" that "will also configure other default server to ThingsBoard", so it moves the default server settings as well as the format. Since **firmware v1.1.0 the IMSI has been added to the payload**, so older decoders that count fields must be updated.

### General JSON (`Type=5`) — PMMOD=1 (PM sensor)

```json
{"IMEI":"868508065628110","IMSI":"460240210507481","Model":"WSC2-C","payload_ver":0,
 "rain_count":120.00,"wind_speed":0.58,"wind_level":1,"wind_direction":3,"wind_angel":136,
 "humidity":43.1,"temperature":21.0,"voise":52.1,"PM2_5":41,"PM10":58,
 "pressure":101.8,"illumination":650,"interrupt":0,"interrupt_level":0,
 "battery":3.27,"signal":27,"time":"2025-01-18T01:22:56Z",
 "latitude":0.000000,"longitude":0.000000,"gps_time":"2025-01-18T01:07:06Z"}
```

| Key                            | Unit          | Notes                                                                                                |
| ------------------------------ | ------------- | ---------------------------------------------------------------------------------------------------- |
| `IMEI`, `IMSI`                 | —             | Modem identity; IMSI present since v1.1.0.                                                           |
| `Model`, `payload_ver`         | —             | `"WSC2-C"`; layout version (0 in the PM sample, 1 in the CO₂ sample).                                |
| `rain_count`                   | mm            | Accumulated rainfall, already multiplied by the pulse factor (120.00 = the 120 mm of the HEX frame). |
| `wind_speed`, `wind_level`     | m/s, —        | Instant or interval max/average depending on MSP; `wind_level` is an undefined small integer.        |
| `wind_direction`               | 8-point index | "0 for due north, increasing clockwise, 2 for due east" → index × 45°.                               |
| `wind_angel`                   | degrees       | 0° = north, 90° = east. Spelled `angel`, not `angle`.                                                |
| `humidity`, `temperature`      | % RH, °C      | One decimal; the HEX temperature field is signed.                                                    |
| `voise`                        | dB            | Noise level. Spelled `voise`, not `voice`.                                                           |
| `PM2_5`, `PM10`                | µg/m³         | PM mode only — CO₂ mode substitutes a single `CO2` key.                                              |
| `pressure`, `illumination`     | kPa, lux      | One decimal / integer.                                                                               |
| `interrupt`, `interrupt_level` | —             | Whether this uplink was triggered, and the edge (0 falling / 1 rising).                              |
| `battery`, `signal`            | V, 0–31 or 99 | Supply voltage to three decimals; signal index.                                                      |
| `time`, `gps_time`             | ISO-8601 UTC  | Uplink time; time of the last GNSS fix. `latitude`/`longitude` stay 0.000000 until a fix.            |

### General JSON — PMMOD=0 (CO₂ sensor)

The same object with `PM2_5` and `PM10` **replaced by one `CO2` key** and `payload_ver` shown as 1:

```json
{"IMEI":"868508065628110","IMSI":"460240210507481","Model":"WSC2-C","payload_ver":1,
 "rain_count":120.00,"wind_speed":0.27,"wind_level":1,"wind_direction":5,"wind_angel":229,
 "humidity":38.5,"temperature":24.1,"voise":62.4,"CO2":34,"pressure":101.1,
 "illumination":646,"interrupt":0,"interrupt_level":0,"battery":3.33,"signal":28,
 "time":"2025-01-20T05:37:16Z","latitude":0.000000,"longitude":0.000000,
 "gps_time":"2025-01-20T04:01:08Z"}
```

### ThingsBoard (`Type=3`), ThingSpeak (`Type=1`) and integration notes

`Type=3` wraps the same keys in ThingsBoard's default envelope (`topic` / `payload`, as the manual's screenshot shows). `Type=1` maps eight numeric fields in this order: `field1` `payload_ver`, `field2` `exit_count` (rainfall), `field3` `WIND_SPEED`, `field4` `WIND_LEVEL`, `field5` `WIND_DIRECTION`, `field6` `WIND_ANGLE`, `field7` humidity, `field8` temperature — the manual's sentence says "only four fields" and then lists eight; trust the list. In ThingSpeak mode PM/CO₂, pressure, illumination and battery are **not uploaded**.

* **MQTT:** `AT+PUBTOPIC` / `AT+SUBTOPIC` plus `AT+MQOS` (QoS 0–2); the node subscribes for downlinks, so the broker ACL must allow subscribe and the server must publish raw hex to the command topic.
* **TLS:** `AT+TLSMOD` selects 0 off, 1 no auth, 2 server auth, 3 server + client auth. `AT+URI1`…`AT+URI8` carry the CoAP/ThingsEye path and token; a `1T` unit arrives pre-filled.
* **Time:** `time` is UTC ISO-8601 from the cellular network; a drifting `time` usually means the unit is failing to attach at all.

### Worked payload example and decoder logic

### The 76-byte PMMOD=1 frame, byte by byte

Source frame (§2.3.2a):

```
f868508065628110 f460240210507481 6e6e 0cbc 1a 01 00 00 01 000004b0
0016 0001 0006 0110 0170 00e4 0233 0023 0032 03f9 0000028a 81 0a
a20352fc30 678b1974 00000000 00000000 678b098f
```

| Offset | Bytes                                                 | Field                | Decoded                                                          |
| -----: | ----------------------------------------------------- | -------------------- | ---------------------------------------------------------------- |
|   0–15 | `f8 68 50 80 65 62 81 10` · `f4 60 24 02 10 50 74 81` | IMEI / IMSI (BCD)    | `868508065628110` / `460240210507481`                            |
|     16 | `6e`                                                  | Model                | 0x6E = 110 → WSC2-C                                              |
|     17 | `6e`                                                  | Firmware             | 0x6E = 110 → v1.1.0                                              |
|  18–19 | `0c bc`                                               | BAT                  | 3260 → **3.260 V**                                               |
|     20 | `1a`                                                  | Signal               | 26 → ≈ −57 dBm                                                   |
|  21–22 | `01` `00`                                             | interrupt / level    | uplink triggered, falling edge                                   |
|  23–24 | `00 01`                                               | payload\_ver         | 1                                                                |
|  25–28 | `00 00 04 b0`                                         | exit\_count          | 1200 × 0.1 mm → **120.0 mm**                                     |
|  29–30 | `00 16`                                               | wind\_speed          | 22 ÷ 100 → **0.22 m/s**                                          |
|  31–32 | `00 01`                                               | wind\_level          | 1 (scale undefined)                                              |
|  33–34 | `00 06`                                               | wind\_direction      | 6 → 8-point index ≈ 270°                                         |
|  35–36 | `01 10`                                               | wind\_angel          | **272°**                                                         |
|  37–38 | `01 70`                                               | humidity             | 368 ÷ 10 → **36.8 %**                                            |
|  39–40 | `00 e4`                                               | temperature          | 228 ÷ 10 → **22.8 °C** (signed)                                  |
|  41–42 | `02 33`                                               | voise                | 563 ÷ 10 → **56.3 dB**                                           |
|  43–44 | `00 23`                                               | PM2\_5               | **35 µg/m³**                                                     |
|  45–46 | `00 32`                                               | PM10                 | **50 µg/m³**                                                     |
|  47–48 | `03 f9`                                               | pressure             | 1017 ÷ 10 → **101.7 kPa**                                        |
|  49–52 | `00 00 02 8a`                                         | illumination         | **650 lux** (32-bit)                                             |
|  53–54 | `81` `0a`                                             | flag                 | s\_flag / i\_flag bits; low nibble 1 ÷ 10 → **0.1 mm** per count |
|  55–59 | `a2 03 52 fc 30`                                      | DIY sensor A2        | addr `A2`, len 3, data `52 fc 30`                                |
|  60–63 | `67 8b 19 74`                                         | TimeStamp            | 1737169268 → **2025-01-18 03:01:08 UTC**                         |
|  64–71 | `00 … 00`                                             | latitude / longitude | 0 / 0 — no GPS fix                                               |
|  72–75 | `67 8b 09 8f`                                         | GPS timestamp        | 1737165199 → 2025-01-18 01:53:19 UTC                             |

The two 32-bit epochs are real times: the uplink at 03:01:08 UTC and the last fix 68 minutes earlier, normal for a GPS on its own `AT+GTDC` schedule. The manual's own "TimeStamp" worked example quotes `678b098f` — the **GPS** timestamp of this frame, not the uplink one.

### Scaling rules a decoder must get right

* **Battery / signal.** `0x0cbc` = 3260 ÷ 1000 = 3.260 V (second sample `0x0d13` = 3.347 V). Signal 26 ≈ −57 dBm (0 = −113 dBm or less, 31 = −51 dBm or better, 99 = not known).
* **Rainfall** = `exit_count` × the flag pair: low nibble of the flag byte ÷ the next byte = `0x81 & 0x0f` = 1 over `0x0a` = 10 → 0.1 mm per count, 1200 × 0.1 = 120 mm. That pair is exactly what `AT+FACTOR` sets, so a 0.2 mm gauge reads 2 over 10.
* **Temperature is signed.** `0xFF3F` → (0xFF3F − 65536)/10 = **−19.3 °C**; unsigned decoding reports 6534 °C in winter. **Humidity, voise, pressure** are ÷10.
* **Illumination is 32-bit** (`0x0000028a` = 650 lux). The low half is 650 here by luck; above 65,535 lux a 16-bit read wraps.
* **wind\_direction and wind\_angel** are two views of one angle: 6 × 45° = 270° against 272° here, 3 × 45° = 135° against 136° in the JSON sample.
* **The flag byte.** Worked literally, `(0x81 >> 6) & 0x01` is **0**, not the 1 the manual claims — the note does not reproduce its own conclusion.
* **GPS** is 32-bit degrees ÷ 1e6: latitude `0x015A7A7A` = 22.706810°, longitude `0x06CF33CE` = 114.242510°; zero means no fix.

### The 74-byte PMMOD=0 frame (CO₂ sensor)

```
f868508065628110 f460240210507481 6e6e 0d13 1c 01 000001000004b0
0011 0000 0005 00dc 01f0 00da 01eb 002f 03f6 00000286 01 0a
a203fafc1e 678dae10 00000000 00000000 678dad17
```

Offsets are identical to byte 42 (battery 3.347 V, signal 28, wind 0.17 m/s, level 0, direction 5, angle 220°, humidity 49.6 %, 21.8 °C, voise 49.1 dB). Bytes 43–44 then hold **CO2** (0x002f = 47) instead of two PM fields, so everything after shifts two bytes earlier: pressure 101.4 kPa (47–48), illumination 646 lux (49–52), flag 0.1 mm (53–54), DIY A2 `fa fc 1e` (55–59), timestamp 1737338384 = 2025-01-20 01:59:44 UTC (60–63), lat/long 0 (64–71), GPS timestamp 1737338135 (72–73).

**A decoder must key its offsets off the length (76 / 74) or `payload_ver`, never a fixed layout.** Note also that §2.3.2b gives the model byte as **`0x3e`** while both frames and §2.3.2a give `0x6e`, and converts `0x00000286` to "390 Lux" when it is **646**. The frame is the authority.

### Reference decoder (Python)

```python
import struct

def decode(b: bytes) -> dict:
    assert b[16] == 0x6E, "not a WSC2-C frame"
    h = lambda i: struct.unpack(">H", b[i:i + 2])[0]
    o = {"imei": b[0:8].hex(), "imsi": b[8:16].hex(), "fw": b[17],
         "battery_v": h(18) / 1000, "signal": b[20], "interrupt": b[21],
         "interrupt_level": b[22], "payload_ver": h(23),
         "exit_count": struct.unpack(">I", b[25:29])[0],
         "wind_speed": h(29) / 100, "wind_level": h(31), "wind_direction": h(33),
         "wind_angel": h(35), "humidity": h(37) / 10,
         "temperature": struct.unpack(">h", b[39:41])[0] / 10, "voise": h(41) / 10}
    if len(b) == 76:                      # PMMOD=1
        o["pm2_5"], o["pm10"], p = h(43), h(45), 47
    else:                                 # PMMOD=0 -> CO2, two bytes shorter
        o["co2"], p = h(43), 45
    o["pressure"] = h(p) / 10
    o["illumination"] = struct.unpack(">I", b[p + 2:p + 6])[0]
    flag = b[p + 6]
    o["s_flag"], o["i_flag"] = (flag >> 6) & 1, (flag >> 5) & 1
    o["mm_per_count"] = (flag & 0x0F) / b[p + 7]
    o["rain_mm"] = o["exit_count"] * o["mm_per_count"]
    o["time"] = struct.unpack(">I", b[-16:-12])[0]
    o["latitude"] = struct.unpack(">I", b[-12:-8])[0] / 1e6
    o["longitude"] = struct.unpack(">I", b[-8:-4])[0] / 1e6
    o["gps_time"] = struct.unpack(">I", b[-4:])[0]
    return o
```

On the PMMOD=1 frame this returns battery 3.26 V, 22.8 °C, wind\_angel 272, pressure 101.7, illumination 650, 0.1 mm per count, 120 mm and `time` 1737169268 — matching the table. The DIY segment (address, length, data) sits between the flag pair and `b[-16:]`; parse it from a known cursor rather than scanning for a `0x67` byte.

### Decoder checklist

1. Reject frames whose byte 16 is not `0x6E` — `WSC2-N` and `WSC2-Compact` use another family.
2. Choose the PM or CO₂ layout by **length** (76 / 74) or `payload_ver`; treat temperature as **signed 16-bit** and illumination as **32-bit**.
3. Derive rainfall from `exit_count` **times** the flag-byte factor — never hard-code 0.1 mm.
4. Keep the `wind_angel` and `voise` spellings in the schema, and log `s_flag`, `interrupt` and `interrupt_level` — they are the only in-band diagnostics you get.

### AT command reference and practical configuration recipes

### Command groups on the WSC2-C

| Group              | Commands                                                                                                                                |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Identity / general | `AT`, `AT?`, `AT+CFG`, `AT+MODEL`, `AT+VER`, `ATZ`, `AT+PWORD`                                                                          |
| Radio / network    | `AT+APN`, `AT+CSQTIME`, `AT+IOTMOD`, `AT+QBAND`, `AT+QSW`, `AT+IPTYPE`, `AT+DNSCFG`, `AT+GDNS`, `AT+BKDNS`, `AT+SLEEP`, `AT+RXDL`       |
| Server / protocol  | `AT+PRO`, `AT+SERVADDR`, `AT+TLSMOD`, `AT+MQOS`, `AT+URI1` … `AT+URI8`, `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC` |
| Data / timing      | `AT+TDC`, `AT+LDATA`, `AT+GETLOG`, `AT+GETSENSORVALUE`, `AT+DOWNTE`, `AT+FDR`, `AT+FDR1`                                                |
| Sensor path        | `AT+PMMOD`, `AT+DYSENSOR`, `AT+RSWRITE`, `AT+DTR`, `AT+COUNTMOD`, `AT+SETCNT`, `AT+FACTOR`, `AT+MSP`, `AT+INTMOD`                       |
| GNSS               | `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                                                                                         |

### Recipes that matter in the field

**Minimal MQTT + JSON bring-up:** `AT+PRO=3,5`, `AT+SERVADDR=<host>,1883`, `AT+CLIENT=<id>`, `AT+UNAME=<user>`, `AT+PWD=<password>`, `AT+PUBTOPIC=<topic>`, `AT+SUBTOPIC=<topic>`, `AT+MQOS=1`, `AT+APN=<apn>`, `AT+TDC=300`, then `ATZ` to apply.

**Register a third-party Modbus sensor on slot A1**

```
AT+DYSENSOR=A1,8,A103000000019CAA,8,24,1,1500
```

Seven arguments: `Type_Code=A1`, `Query_Length=8`, `Query_Command=A1 03 00 00 00 01 9C AA`, `Read_Length=8`, `Valid_Data=24` (offset 2 bytes, length 2 bytes — the value starts 3 bytes into the response), `has_CRC=1`, `timeout=1500 ms`. Delete with `AT+DYSENSOR=A1,0`; list with `AT+DYSENSOR`.

**Probe the bus by hand, and widen the window**

```
AT+RSWRITE=0103000001840A     # send 01 03 00 00 00 01 84 0A to the sensor
AT+DTR=5                      # seconds of RS485 receive window (downlink E0 00 00 05)
```

If `AT+RSWRITE` gets no reply, the wiring, baud rate or address is wrong — before blaming the node's polling.

**Counting vs interrupt mode for a rain gauge:** `AT+COUNTMOD=1` (a running total is reported), `AT+SETCNT=0` (start from zero, counting mode only), `AT+FACTOR=2,10` (DR-RG-6P, 0.2 mm per pulse).

**MSP mode:** `AT+MSP=1` samples wind every 20 s and reports a 2-byte maximum and a 2-byte average per TDC interval; with MSP off both are `0000`. If a WSS-09 and a WSS-22 are both connected, the payload prioritises **WSS-09** wind.

**Temperature compensation for the WSS-09 (§8.3):** `AT+RSWRITE=01 06 00 50 00 1E 09 D3` writes holding register `0x0050` on Modbus address `0x01` with `0x001E` and the CRC `09 D3` (+3 °C; downlink `E2` + the same bytes). Use it for a calibration offset, not to hide a siting problem.

**WSS-0X baud conversion (old sensors only).** WSS-01 … WSS-07 from a `WSC1-L` run at 9600 and will not answer until re-set to 4800. Connect a USB-RS485 adapter at **9600 8-N-1** (black → 12 V −, red → +12 V, yellow → RS485 A, orange → RS485 B) and send the model-specific frame; a correct command is echoed back.

| Sensor | Frame                     | Sensor | Frame                     |
| ------ | ------------------------- | ------ | ------------------------- |
| WSS-01 | `06 06 00 31 48 00 EF B2` | WSS-05 | `08 06 00 31 48 00 EE 9C` |
| WSS-02 | `07 06 00 31 48 00 EE 63` | WSS-06 | `0B 06 00 31 48 00 EE AF` |
| WSS-03 | `0C 06 00 31 48 00 EF 18` | WSS-07 | `0A 06 00 31 48 00 EF 7E` |
| WSS-04 | `04 06 00 31 48 00 EE 50` |        |                           |

**Other useful settings**

| Command                         | Effect                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| `AT+BKDNS=1,0` / `AT+BKDNS=2,1` | Static IP / dynamic DNS refreshed hourly (`=2,4,<ip>,<port>` adds a fallback)               |
| `AT+DOWNTE=0,1`                 | Downlink debugging on (first parameter fixed at 0)                                          |
| `AT+TLSMOD=0,0`                 | TLS off                                                                                     |
| `AT+GNSST=30`                   | 30 s for a GNSS fix at activation                                                           |
| `AT+GPS=1`, `AT+GTDC=24`        | GNSS on; position every 24 h                                                                |
| `AT+CSQTIME=10`                 | Up to 10 minutes to find the network                                                        |
| `AT+IOTMOD=1`                   | NB-IoT only — `0` eMTC, `2` both                                                            |
| `AT+QSW` / `AT+RXDL=1000`       | Power-cycle the BG95 module / 1000 ms post-uplink receive window                            |
| `AT+FDR` / `AT+FDR1`            | Factory reset / factory reset except passwords                                              |
| `AT+INTMOD`                     | 0 input, 1 both edges, 2 falling, 3 rising — listed, not described in a numbered subsection |

### Downlinks, clock logging, alarms and report-on-change

### Documented HEX downlink commands

The first byte selects the command; the length then carries the argument.

| Code   | Argument | Command              | Example                                         |
| ------ | -------- | -------------------- | ----------------------------------------------- |
| `0x01` | 3 bytes  | `AT+TDC` (s)         | `01 00 00 3C` = 60 s                            |
| `0x03` | 3 bytes  | `AT+RXDL` (ms)       | `03 00 03 E8` = 1000 ms                         |
| `0x04` | —        | `ATZ` reset          | `04 FF`                                         |
| `0x07` | 1 byte   | `AT+MQOS`            | `07 00` … `07 02`                               |
| `0x09` | 2 bytes  | `AT+TLSMOD`          | `09 00 00` off, `09 01 02` server + client auth |
| `0x09` | 5 bytes  | `AT+SETCNT`          | `09 00 00 03 E8` = start counting at 1000       |
| `0x10` | 1 byte   | `AT+COUNTMOD`        | `10 00` interrupt, `10 01` counting             |
| `0x10` | 2 bytes  | `AT+GNSST`           | `10 00 1E` = 30 s GNSS window                   |
| `0x11` | 1 byte   | `AT+GPS`             | `11 01` on                                      |
| `0x12` | 3 bytes  | `AT+GTDC` (h)        | `12 00 00 18` = 24 h                            |
| `0x13` | 1 byte   | `AT+CSQTIME` (min)   | `13 0A` = 10 min                                |
| `0x17` | 2 bytes  | `AT+FACTOR`          | `17 02 0A` = 2/10; `17 01 64` = 1/100           |
| `0x20` | 1 byte   | `AT+MSP`             | `20 01` enable, `20 00` disable                 |
| `0xE0` | 3 bytes  | `AT+DTR` (s)         | `E0 00 00 05` = 5 s                             |
| `0xE1` | 1 byte   | `AT+PMMOD`           | `E1 01` PM mode, `E1 00` CO₂ mode               |
| `0xE2` | n bytes  | `AT+RSWRITE`         | `E2 01 06 00 50 00 1E 09 D3`                    |
| `0xE5` | 1 byte   | `AT+DYSENSOR` delete | `E5 A1` deletes slot A1, `E5 FF` all            |

### Two code collisions, and how downlinks actually arrive

**`0x10` is both `AT+COUNTMOD` (1 argument byte) and `AT+GNSST` (2)**, and **`0x09` is both `AT+TLSMOD` (2) and `AT+SETCNT` (5)**. Length is the only discriminator the manual offers: prefer AT commands over BLE for `AT+GNSST`, or test the ambiguity on a spare unit.

* **MQTT:** the node must be subscribed to the topic the server publishes to (`AT+SUBTOPIC`); publish the **raw hex payload**. Platform envelopes (ThingsBoard, ThingsEye) are the exception.
* **CoAP:** the server needs the endpoint configured through `AT+URI*`.
* **Timing and proof:** the device listens briefly after an uplink (extend with `AT+RXDL`), so a downlink published while it sleeps waits for the next cycle — allow two intervals. After `01 00 00 3C` the next uplink should arrive about a minute later, the cleanest proof that the path works end to end.

### What has no downlink

`AT+BKDNS`, `AT+DOWNTE` and the `AT+FACTOR=?` query have no documented downlink form (the `AT+FACTOR` _set_ does, via `0x17`). §3.3.9 adds that "platform version selection is no longer needed; only downlink debugging can be toggled", with the first parameter fixed at 0: `AT+DOWNTE=0,1` enables, `AT+DOWNTE=0,0` disables. If a `1T` unit ignores a downlink, check this before suspecting the broker.

### Power budget and battery-life planning

### The numbers as published

| Mode                                 |                                       Figure | Source     |
| ------------------------------------ | -------------------------------------------: | ---------- |
| Main unit, average at 12 V           |                                        18 mA | §4.1       |
| Main unit, idle (no external sensor) |                                         4 mA | §5.2       |
| Main unit, transmit peak             |                                    max 40 mA | §5.2       |
| Internal backup battery              |                1,000 mAh Li-ion rechargeable | §1.1, §4.2 |
| Charge input                         |                                         12 V | §1.1       |
| Sensor consumption                   | "see the Sensors chapter" — not on this page | §4.1       |

The three current figures are **not on a common basis**: 18 mA at 12 V is 216 mW, 4 mA at a 3.7 V cell is \~15 mW. Read 18 mA as the main unit's average on the 12 V rail including charger and cellular activity, not as a state that adds linearly to the 4 mA idle.

### Why the internal 1,000 mAh pack is a bridge, not a design basis

At 4 mA idle, `1000 / 4 ≈ 250` hours — **about 10 days** — before the uplinks themselves. At a 2-hour interval there are 12 uplinks a day; 40 mA for 60 s each is only `12 × 40 mA × 1/60 h ≈ 8 mAh/day`, small next to the 96 mAh/day of idle. Realistic unattended run-time on the backup is therefore **days, not months**, and the sensor values are invalid anyway because the sensors run from the 12 V rail only. That is the correct reading of §4.2: the pack keeps the schedule and the clock alive through a cloudy patch and lets the unit alarm on loss of external power.

### Sizing the solar chain

Dragino publishes no solar sizing table. A defensible method from verifiable data: sum the **12 V-side** draw (WSC2-C at 18 mA plus every sensor's published current — the heated WSS-24 will dominate in winter); convert with `mA × 24 h = mAh/day`; divide by a system factor of about 0.6 (MPPT, battery round trip, cold derate); multiply by the **consecutive no-sun days** the site must ride through (3–5 is typical in temperate zones); then size the panel for the worst month's peak-sun hours and the battery for that window at a tolerable depth of discharge.

Worked example, transmitter only: 18 mA × 24 h = 432 mAh/day ≈ 5.2 Wh/day; with the 0.6 factor, 8.6 Wh/day of panel yield; five dark days needs ≈ 43 Wh of storage, a 12 V 4 Ah battery to about 90 % depth. Add a WSS-09 and a heated WSS-24 and the numbers multiply — the sensor current table is the missing document to request first.

### Power-saving levers that actually exist

* **`AT+TDC`** is the single biggest lever: 7,200 s by default; 86,400 s (daily) cuts cellular energy by 12×.
* **`AT+RXDL`** — a shorter receive window saves energy, a longer one improves downlink delivery.
* **`AT+GPS` / `AT+GTDC`** — GNSS is off in the samples (latitude 0); enabling it adds tens of seconds of receiver-on time per fix.
* **`AT+PMMOD` and `AT+MSP`** do not change radio energy: the PM fan/laser and the 20 s wind sampling are continuous sensor-side draws whenever the sensor is powered.

### Deployment, installation and scientific placement

### What the station is for

A WSC2-C installation is a **fixed, mains-free, cellular meteorological station**: wind, temperature, humidity, pressure, light, particulate or CO₂ (one of the two, by PMMOD), optionally rainfall, radiation and PAR. It suits an agricultural field station, a plant or mine boundary monitor, a campus display, a road or port microclimate site. It is wrong for a 1-second wind-gust study (the uplink is periodic), for indoors, and for anywhere without NB-IoT/LTE-M coverage.

### Siting the sensors — standard meteorological practice

The manual shows one photograph of an installed station and says no more about siting. The following is ordinary WMO-style practice, offered as guidance rather than Dragino specification:

| Sensor                  | Placement                                                                                                                                                                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wind (WSS-09, WSS-22)   | On a mast in **unobstructed** flow, 10 m above open ground or 2× the height of the nearest obstacle. The WSS-09's compass removes north alignment, but steel masts, antennas and guy wires corrupt a compass as badly as they disturb the flow. |
| Temperature / humidity  | In a radiation shield or ventilated screen, 1.5–2 m above grass or bare soil — not over asphalt or a roof, not next to the cabinet.                                                                                                             |
| Pressure                | At a known altitude; record the altitude so the reading can be reduced to sea level.                                                                                                                                                            |
| Rain (WSS-08, DR-RG-6P) | In the open, clear of the mast's rain shadow, orifice level, no nearby wall.                                                                                                                                                                    |
| Radiation / PAR         | On a levelled horizontal arm with an unobstructed horizon; a mast shadow at any hour is a systematic error.                                                                                                                                     |
| PM / CO₂                | Away from air-conditioning exhaust, generators and traffic; the inlet must not be sheltered.                                                                                                                                                    |

### Installation sequence for a real site

1. **Wall-mount the enclosure** with the cable entry facing down; antenna up and clear of metal.
2. **Run sensor cables** down the mast with drip loops, leaving slack so a sensor can be removed without cutting. Keep the enclosure reachable — you need ACT and the occasional look inside, and the 1-to-3 cable is fixed-length.
3. **Build the power chain in a cabinet**: panel outside, MPPT and 12 V battery inside, adapter to the WSC2-C and the sensor ports. Remember the colour trap: red works, black does not.
4. **Seal every gland**, and ground the mast with a surge path on the RS485 and power runs where lightning is a risk (Dragino documents no surge protection).
5. **Do the activation pass last**, with every sensor connected and powered, then **photograph the installed station** and file the picture with the coordinates.

### Where the failures actually come from

* **A sensor never detected** — connected after activation; reactivate. **At 9600 baud** — an inherited WSS-0X from a WSC1-L.
* **Rain totals 10× or 2× out** — `AT+FACTOR` left at 1/10 with a 0.2 mm DR-RG-6P, or 2/10 with a 0.1 mm gauge. **No rain value at all** — factory interrupt mode; no total until `AT+COUNTMOD=1`.
* **Temperature a couple of degrees out** — siting and screening first, the `AT+RSWRITE` register second.
* **Everything dead after a cloudy week** — the solar chain, as the manual itself says.
* **Worked, then stopped** — read `battery` and `signal` in the last uplink: 3.2 V and 26 are healthy; 3.0 V or `signal` 99 say "power" and "RF".

### Documents to obtain for a permanent station

For each sensor on the bill of materials: the Modbus register map (the WSS sensor command list is a separate spreadsheet — see Downloads), the supply current at 12 V, warm-up time, calibration interval and spare-parts address. None of that is on the WSC2-C page.

### Acceptance test and field checklist

### Bench acceptance (before it goes to site)

| # | Check                | Pass criterion                                                                                                                                 |
| - | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Visual               | Enclosure, antenna connection, SIM slot, 1-to-3 cable, sensor heads present; no crushed gland.                                                 |
| 2 | Power chain          | 12 V at the adapter feeding the sensor ports; internal battery ≥ 3.3 V after 10 minutes on charge.                                             |
| 3 | Detection            | Sensors connected and powered **before** activation; `AT+GETSENSORVALUE` plausible for each.                                                   |
| 4 | Parameters           | `AT+CFG` shows the expected `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+PMMOD`, `AT+COUNTMOD`, `AT+FACTOR`, `AT+APN`.                               |
| 5 | Uplink and decode    | One uplink at `AT+TDC=300` arrives and decodes: `wind_angel` and `voise` present, temperature and illumination plausible, `battery` 3.2–3.4 V. |
| 6 | Rain path            | With `AT+COUNTMOD=1`, a manual tip changes `exit_count` / `rain_count` by the factor's mm per pulse.                                           |
| 7 | Sensor coverage      | Every field bought is non-zero and moving (rotate the wind head, breathe on the humidity sensor).                                              |
| 8 | Downlink and restore | `01 00 00 3C` sets a 60 s interval and the next uplink arrives in about a minute; then `AT+TDC` back to production and `AT+CFG` photographed.  |

### Site acceptance and handover record

On the first visit: record coordinates, altitude, mast height and sensor heights; photograph the station from two angles plus a close-up of the sensor wiring; confirm the first daylight uplink and note `signal` and `battery`; verify panel open-circuit voltage and charge current at mid-day; check the rain gauge is level and the wind sensor above obstacles; confirm the server timestamp matches the device `time`; and agree who is called when `battery` trends below 3.1 V.

Keep one page per station: site ID, coordinates, model, IMEI, IMSI, SIM ICCID, APN, firmware, `AT+CFG` dump, sensor serial numbers and calibration dates, PM/CO₂ mode, rain factor and count mode, uplink interval, server/topic, commissioning date, installer and the photo set.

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

### Particular checks for WSC2-C

**1. RS485 sensor reports nothing.** Read §8.1 in order: (a) the main unit detects external sensors **only when activated** — connect and power the sensor, then activate, or reactivate afterwards; (b) sensor powered, not above **12 V**; (c) A to A and B to B; (d) baud rate **4800**; (e) reactivate and check the next uplink.

**2. A WSS-0X from an older WSC1-L is not found.** It is at 9600. Use a USB-RS485 converter at 9600 8-N-1 with the per-model frame (e.g. WSS-01 `06 06 00 31 48 00 EF B2`), then re-activate.

**3. A third-party sensor answers `AT+RSWRITE` but not the polling.** Query and response must fit the 10-byte limits and `Valid_Data` must point at the value inside the response; `has_CRC=1` zeroes valid data on a CRC error. Re-check the eight `AT+DYSENSOR` arguments against the worked example.

**4. Rain gauge has no data.** The default is interrupt mode: a tip uplinks but carries no total. `AT+COUNTMOD=1`, `AT+FACTOR` for the gauge (DR-RG-6P → `2,10`), optionally `AT+SETCNT=0`. Only one pulse device at a time.

**5. Rainfall totals look 10× or 2× out.** Check `AT+FACTOR`: 0.1 mm = 1,10; 0.2 mm (DR-RG-6P) = 2,10; 0.01 mm = 1,100. The payload flag byte confirms the factor in use.

**6. Temperature reads a couple of degrees out.** The manual's remedy is `AT+RSWRITE=01 06 00 50 00 1E 09 D3` (+3 °C, downlink `E2` + the same bytes). Fix siting and screening first.

**7. PM values look wrong, or CO₂ reads as PM.** Check `AT+PMMOD`: 1 = PM2.5/PM10 (shipment default), 0 = CO₂. The CO₂ payload is two bytes shorter.

**8. The station sends but the server sees no values.** Confirm payload type and key spellings (`wind_angel`, `voise`), and that the platform matches: ThingSpeak (`Type=1`) carries no pressure, illumination or battery, and ThingsBoard (`Type=3`) also changes the default server settings.

**9. A downlink does not take effect.** The device listens only briefly after an uplink: `AT+RXDL=1000`, allow two intervals, check the broker's subscribe ACL and `AT+SUBTOPIC`, and mind the `0x10` / `0x09` collisions.

**10. Faint humming or electrical noise (§8.2).** A certain amount of sound during long-term power-supply operation is normal and does not affect use — it is the ultrasonic/PM fan or the charger, not a fault.

**11. It still transmits but every sensor value is zero or stale.** External power is off; sensors run only from the external supply. Check the MPPT, the storage battery and the adapter cable (red, not black). **12. Everything dead after bad weather** — check panel and 12 V battery before opening the enclosure.

**13. Latitude and longitude are always 0.000000.** GNSS is off by default: `AT+GPS=1`, give it `AT+GNSST` seconds at activation, set `AT+GTDC`. `gps_time` 1970-01-01 or an old value means "never fixed".

**14. The SIM attaches in a phone but not in the WSC2-C.** It must be an NB-IoT or LTE-M data SIM with the operator's IoT APN: set `AT+APN`, bound the search with `AT+CSQTIME`, and match `AT+IOTMOD` (1 NB-IoT, 0 eMTC, 2 both) to the carrier.

**15. I changed something and it stopped answering.** `AT+FDR1` restores factory defaults except the password, `AT+FDR` restores everything; then redo the commissioning sequence from step 2.

### FAQ and purchasing disambiguation

**Is the WSC2-C a complete weather station?** No. §9 says it "only includes the wireless transmitter". Sensors (WSS-09, WSS-08, WSS-21…27) and the solar power chain are separate purchases.

**Which sensor should I start with?** The WSS-09 nine-in-one covers wind speed and direction, temperature, humidity, pressure, illumination, PM2.5, PM10 and noise in one RS485 head. It does not measure rain — add the WSS-08 or the DR-RG-6P for that.

**How many sensors can I connect?** Three connectors on the 1-to-3 cable, plus a fourth with the DR-F6C-4M adapter. RS485 sensors share the bus, but there is only **one** count/pulse input, so only one pulse device.

**Does it work with WSS-01…07 from an older WSC1-L?** Only after changing the sensor from 9600 to 4800 baud with the model-specific frame in §7.3. The WSS-2x family is 4800 by default.

**Is it LoRaWAN?** No — NB-IoT/LTE-M. The LoRaWAN siblings are `WSC2-L` and `WSC2-Compact-LS`. `-C` is the BG95 NB-IoT + LTE-M main unit with WSS sensors, `-N` its NB-IoT-only sibling, and `-Compact-*` a smaller solar station using the DR-\*-6P sensor set.

**What do `PMMOD=1` and `PMMOD=0` mean?** 1 = the particulate sensor (PM2.5 and PM10 fields, the shipment default); 0 = the CO₂ sensor (a single `CO2` field).

**Why are the JSON keys `wind_angel` and `voise`?** They are the spellings the firmware emits; decoders and database columns must match them exactly.

**Can it run on its internal battery alone, and does it have GPS?** It keeps transmitting for days on the pack, but the sensors stop because they are powered only from the external 12 V supply. The uplink does carry latitude, longitude and a GPS timestamp, but the samples show zeros until GNSS is enabled (`AT+GPS=1`) and has fixed.

**What does the workbook price?** WSC2-C-GE at €92.00 ex-VAT (EXP-Tech, no Antratek row); WSS-09 at €525 ex-VAT (EXP-Tech) or €767.43 (IoT-Shop); WSS-08 €98.65; DR-RG-6P €94. See the snapshot above for the rest.

### Downloads, official sources and flagged documentation conflicts

### Official sources used for this guide

| Source                                                      | URL                                                                                                                   | Used for                                                              |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| WSC2-C product manual (Dragino Documentation Center)        | [docs.dragino.com/docs/NB-IoT/weather-stations/wsc2-c](https://docs.dragino.com/docs/NB-IoT/weather-stations/wsc2-c/) | All specifications, payload examples, AT commands and downlink codes. |
| WSS-09 specification (§1.3) and WSS-08 specification (§1.4) | same page                                                                                                             | Sensor ranges, accuracy, supply.                                      |
| Dragino retailer comparison workbook                        | `Dragino_Retailer_Product_Comparison.xlsx`, 18 December 2026                                                          | Retailer snapshot, SKUs and prices.                                   |

### Downloads linked from the manual

| Resource                            | Link                                                                                                                                                                                                                                   | Purpose                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Firmware download folder            | [Dropbox firmware folder](https://www.dropbox.com/scl/fo/1xk8rn2ntji50rmay58ah/AKw0sGyPrSH-s2iBiAJde-w?rlkey=z214uqkty6cje2wlgt88kj377\&st=fple7pgh\&dl=0)                                                                             | WSC2-C firmware and changelog.                                      |
| Weather sensors Modbus command list | [Weather\_Sensors\_Modbus\_Command\_List.xlsx](https://www.dropbox.com/scl/fo/ztlw35a9xbkomu71u31im/AJ0vtpF_CRE7KYMQMJNa9tw/LTE-M/WSC2-C?dl=0\&e=1\&preview=Weather_Sensors_Modbus_Command_List.xlsx\&rlkey=ojjcsw927eaow01dgooldq3nu) | Modbus register maps for the WSS sensors (§7.2).                    |
| LSn50v2 enclosure drawing           | [Dropbox folder](https://www.dropbox.com/sh/0ir0l9jjmk6p95e/AADwWXorcKuNpPR5em7VgrEja?dl=0)                                                                                                                                            | The drawing §5.9 points to — an LSn50v2 drawing, not a WSC2-C one.  |
| Support                             | support@dragino.com (Mon–Fri, 09:00–18:00 GMT+8)                                                                                                                                                                                       | Include model, firmware, `AT+CFG`, a raw payload and the photo set. |

### Documentation conflicts and things to confirm with Dragino

1. **Battery 1,000 mAh vs 3,000 mAh.** §1.1, §1.2, §4.2 and §5.1 say 1,000 mAh; the `WSC2-N` and `WSC2-Compact` pages say 3,000 mAh. **IP66 vs IP65:** §1.2 says IP66, §5.1 says IP65.
2. **The `-NB` band list is printed on a `-CB` page.** §5.1 has B17 and B70 and no B71; §1.2's `-CB` list has B71 and neither B17 nor B70.
3. **Model byte `0x3e`.** §2.3.2b says `0x3e` for WSC2-C while the frame and §2.3.2a say `0x6e`; the same paragraph turns `0x00000286` into "390 Lux" when it is 646.
4. **`wind_angel` / `voise`** are misspelled in firmware and documentation alike; `wind_level` is undefined and `wind_direction` is printed "0\~3599" for 0–359°.
5. **"Only four fields"** — §2.3.4 says the ThingSpeak payload has four fields and then lists `field1`…`field8`. The PMMOD "Notice" list is identical for both modes.
6. **`payload_ver` differs in JSON (0 vs 1) but both HEX frames carry `0x0001`**; the "TimeStamp" worked example quotes the GPS timestamp `678b098f`, not `678b1974`.
7. **Downlink collisions** — `0x10` for `AT+COUNTMOD` (1 byte) and `AT+GNSST` (2); `0x09` for `AT+TLSMOD` (2) and `AT+SETCNT` (5).
8. **Flag-byte arithmetic** — `(0x81>>6)&0x01` is 0, not the 1 the note states; the meaning of `s_flag`/`i_flag` rests on that example.
9. **`AT+MSP` is in §3.6 but missing from the §3.7 command list**; §3.3.18 is skipped in the numbering; §5.9 refers to the LSn50v2 drawing.
10. **Cable naming** — §3.4.1 calls the supplied cable "1 to 3" while §5.8.1 calls the accessory a "1-to-4 splitter" (DR-F6C-4M); "max can add 4 sensors" versus three connectors.
11. **Workbook coverage and unpublished data** — no Antratek row and no WSS-21 row; WSS-09 and WSS-08 supply current, the charge-current limit and any solar sizing table are absent. Request them before sizing the power chain.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [SN50v3-CB sensor node](dragino-sn50v3-nb-iot-sensor-node.md) · [CPL03-CB pulse and contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [PS-CB pressure and level transmitter](dragino-ps-nb-iot-pressure-level.md) · [PS-CB-NA analog sensor node](dragino-ps-cb-na-nb-iot-analog-sensor.md) · [WQS-CB water quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [RAK2470 RS485 Modbus to LoRaWAN converter](../rakwireless/rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md)
