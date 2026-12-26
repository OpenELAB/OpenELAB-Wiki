---
description: >-
  Dragino SE01-CB and SE01-NB NB-IoT/LTE-M soil moisture, soil temperature and
  EC sensor guide: order codes, probe specifications, BG95-NGFF and BC660K-GL
  variants, band and supply conflicts, SIM/APN co
keywords:
  - Dragino SE01-CB
  - SE01-NB soil sensor
  - SE01-CB payload
  - SE01-CB AT commands
  - SE01 soil moisture EC
  - SE01-CB datasheet
  - SE01-CB manual
  - SE01-CB battery life
  - BG95-NGFF soil sensor
  - BC660K-GL SE01-NB
  - NB-IoT soil moisture sensor
  - soil EC temperature probe
  - SE01-CB JSON decoder
  - AT+SOILTEMPALARM
  - AT+CLOCKLOG
  - SE01-CB MQTT
  - SE01-CB installation
---

# Dragino SE01-CB / SE01-NB NB-IoT Soil Moisture and EC Sensor: Payload and Setup

{% hint style="info" %}
**The SE01-CB and SE01-NB are third-generation soil probes with a fully encapsulated moisture, temperature and electrical-conductivity head and an 8500 mAh Li-SOCl₂ battery. The -CB uses the Quectel BG95-NGFF (NB-IoT and LTE-M); the -NB uses the BC660K-GL (NB-IoT only). Neither is LoRaWAN.** **Before ordering, confirm the band contradiction: the -CB feature line lists B71 while the specification table prints B17/B70, and the supply table says 2.6 V for -CB but 2.5 V for -NB.** The probe is also a three-parameter sensor: its “temperature” is an internal RTD soil-temperature reading, not the separate DS18B20 used on some other Dragino pages. The JSON record layout, HEX `0x56` model byte and eight clock-log slots are documented below with a worked decode.
{% endhint %}

### What the Dragino SE01-CB / SE01-NB NB-IoT Soil Moisture and EC Sensor are — and what they are not

The **Dragino SE01-CB / SE01-NB NB-IoT Soil Moisture and EC Sensor** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order code and physical build

The official order code is **`SE01-CB-XX`**; the companion page adds **`SE01-NB-XX`**. The suffix is:

* **`GE`** — general version; no SIM card and no server pre-configuration.
* **`1T`** — a 1NCE 10-year, 500 MB SIM card, pre-configured for the ThingsEye server.

The packing list is deliberately short: one SE01 sensor and one external antenna. The published dimension and weight fields are blank on the current page, so do not invent a shipping weight for a tender; ask the distributor for a measured carton if freight matters. The probe arrives with a cable and a sealed sensing head; the radio and battery sit in the main enclosure. The model is intended to be buried with the probe in original-density soil while the enclosure stays above ground or in a protected cabinet.

![SE01-CB soil moisture and EC sensor with probe](https://docs.dragino.com/assets/images/image-20231013105122-1-0ce0441da4664f706557031bcefaa2af.png)

_Product view: the SE01-CB combines a three-parameter soil probe with a cellular transmitter and external antenna._

![SE01-CB circuit board, battery and terminal layout](https://docs.dragino.com/assets/images/image-20250416162551-1-26f4c0f4cec61ce56748d8d8ffde0620.jpeg)

_The main board carries the host MCU, BG95-NGFF modem, SIM holder and antenna connector; JP2 powers the board and SW1 selects Flash or ISP mode._

### Retailer comparison snapshot (workbook dated 18 December 2026)

The workbook contains two direct listings:

| Listing                                                  | Workbook SKU | Antratek ex-VAT | Antratek incl. VAT | Notes                                             |
| -------------------------------------------------------- | ------------ | --------------: | -----------------: | ------------------------------------------------- |
| Dragino SE01-CB – NB-IoT/LTE-M Soil Moisture & EC Sensor | `SE01-CB-GE` |         €119.95 |            €142.74 | Single listing; no confirmed pack-size comparison |
| Dragino SE01-NB – NB-IoT Soil Moisture & EC Sensor       | `SE01-NB-GE` |         €109.95 |            €130.84 | Single listing; NB-IoT only                       |

Treat these as a dated channel check, not a quotation. A `-1T` SKU includes a different SIM bundle and is not price-comparable with the `GE` listing. The workbook has no independent line for the probe alone, so a replacement probe quote must come from the distributor. Also compare the cost of the antenna, mounting hardware, SIM plan and a spare battery before declaring one variant cheaper.

### Specifications, radio variants and supply design

### Sensor performance

The SE01 measures three quantities in the same soil volume: volumetric water content, temperature and bulk electrical conductivity. The manual gives moisture as **0–100% with ±3% accuracy from 0–53% and ±5% above 53%, resolution 0.01%**; temperature as **−40 to 85 °C with ±0.3 °C from −10 to 50 °C and ±0.6 °C outside that band, resolution 0.01 °C**; and EC as **0–20,000 µS/cm with ±2% full scale, resolution 1 µS/cm**. The probe also reports a soil dielectric constant in the JSON/HEX payload, which is the raw electrical quantity behind the moisture calculation rather than a separate soil test.

The short probe body is designed to be inserted into disturbed or original-density soil. The manual's installation sequence says to dig a hole greater than 20 cm in diameter, choose a position away from stones and hard objects, preserve the natural soil density around the probe, insert it vertically without shaking, and backfill so that the sensing volume stays in contact with soil. A probe left in air, in a loose trench or against a rock will report a plausible but meaningless number. The temperature reading is the probe's own RTD measurement; this page's sensor is not the DS18B20 variant used on the S31/D20 family.

### Radio, supply and environmental limits

The `-CB` version uses the **Quectel BG95-NGFF** and is described as NB-IoT (Cat NB2) plus LTE-M (Cat M1). The manual's feature line lists NB-IoT bands including B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, B71 and B85; the §1.3 specification table instead prints B17/B70 in the NB-IoT band block. That is a documentation conflict, not a band you can assume. Confirm the exact module SKU and operator band with Dragino or the distributor before a country-specific rollout. The `-NB` page names the BC660K-GL and lists B17/B70; it is NB-IoT only and should not be sold as an LTE-M fallback device.

The power section gives an **8500 mAh Li-SOCl₂** cell, a **10 µA** stop-mode figure, a **350 mA** maximum transmit pulse and a **2.6–3.6 V** supply on `-CB` versus **2.5–3.6 V** on `-NB`. The cell is non-rechargeable. A 2 A, one-second boost is quoted for the radio transient, so do not power the board from a small coin cell or a high-impedance battery holder. The working temperature is −40 to 85 °C at the electronics level; the probe's soil-temperature and moisture accuracy will be worse at the edges of its range and after long burial.

### Hardware, controls, SIM and enclosure

The sealed probe head is connected to the main enclosure by a cable. Inside the enclosure are the host MCU, cellular modem, nano-SIM slot, antenna connector, battery, ACT button, LEDs, reset button, `JP2` power jumper and `SW1` boot switch. The ACT behavior follows Dragino's cellular family: a 1–3 second press requests an uplink and wakes BLE; a press longer than 3 seconds enters the activation/OTA path; a rapid five-press gesture is used on some Dragino devices to deactivate, but the SE01 page's activation table is the one to follow. BLE opens for configuration and console output after a button wake, power-on or reset, then closes after about 60 seconds of inactivity.

Fit the antenna before the first attach. Put the external antenna outside any metal enclosure, keep the coax bend radius reasonable, and do not run the antenna alongside mains or motor cables. For a buried probe, protect the cable at the entry point, leave a service loop, and seal the gland. The probe is a soil instrument, not a pressure-rated submersible instrument; do not use it in a water tank or under hydrostatic head. For permanent installation, record the hole depth, backfill method, soil type and any fertiliser or irrigation changes. Those are part of the measurement metadata, not optional notes.

![ACT button and LED layout](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_The ACT button and LEDs give a local wake, link and status indication; the exact blink pattern is printed in the manual._

![Inserting the SE01 probe vertically into prepared soil](https://docs.dragino.com/assets/images/image-20250331134334-3-10349b590e883c6593675e056494dafe.jpeg)

_Dig a hole wider than the probe, preserve original soil density, avoid rocks and keep the probe stable after backfilling._

### Commissioning: SIM, power, network attach and AT setup

Before a field visit, set the device on a bench with a known SIM, a charged battery and a laptop or BLE phone. Note the firmware/model values and the serial PIN. If the page's firmware predates a feature you need, check the official firmware notes before assuming that a command exists. When the device is first powered after storage, allow the battery voltage to settle and check for a brown-out under a transmit pulse; a Li-SOCl₂ cell that has been sitting for years can still read a healthy open-circuit voltage while failing under load.

For a soil deployment, do a dry-bench capture first, then insert the probe in a bucket of prepared soil or a water-saturated sample to verify that moisture, temperature and EC move in the expected direction. Do not calibrate against tap water alone unless the official procedure says so; the manual's own FAQ points to the soil-type/calibration discussion and does not promise a single universal offset. Mark the probe depth and record the sample's soil type. Then return the device to the field, wake it with a short ACT press and confirm the first uplink. If the first packet has zero or stale values, check whether it is a placeholder or a pre-sampling record before changing calibration.

The SE01 page's network commands use the CB family's `AT+IOTMOD` for RAT selection and a band command that is inconsistent between `AT+QBAND` and the BG95 `AT+QCFG` form. In the field, lock only to a band the carrier confirms; otherwise use the multi-band search and give `AT+CSQTIME` enough time. On first attach, keep the antenna clear and the SIM in the correct orientation. If the device is mounted in a metal cabinet, move the antenna out through a proper bulkhead; a buried probe does not mean the radio must be buried.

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

The SE01 supports the family's four server styles. `AT+PRO` selects the transport and `AT+PRO`'s second argument selects the payload: `1` CoAP, `2` UDP, `3` MQTT or `4` TCP; encoding `0` is HEX, `5` general JSON, and where supported `1` ThingSpeak and `3` ThingsBoard. The same sensor values appear in each, but schemas differ. The manual's JSON example includes `"Model":"SE01-CB"` and the live fields `temperature`, `humidity`, `conduct soil`, `soil dielectric constant`, `interrupt`, `interrupt_level`, `battery`, `signal`, `time`, `latitude`, `longitude` and `gps_time`. The eight numbered objects are clock-log samples, not eight additional sensors.

MQTT setup requires `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC` and `AT+MQOS`; CoAP uses the URI options; TCP/UDP need only the server address and port plus the payload mode. TLS is switched by `AT+TLSMOD` and needs the certificate procedure if server authentication is enabled. A server that accepts a JSON body but not a 100-byte cellular payload may need a compact HEX decoder. Conversely, a dashboard that displays `conduct soil` must label the unit as µS/cm rather than pretending it is a percentage.

### General JSON or HEX?

Use JSON when the integration is exploratory or the payload budget is generous; use HEX when the SIM plan, airtime or broker message size matters. Keep the raw bytes in either case. The Type 5 JSON carries human-readable names but still relies on the server to know that `temperature` is in °C, `humidity` is volumetric water content in percent and `conduct soil` is EC in µS/cm. The Type 0 frame is smaller and has fixed byte offsets; it is a better choice for a constrained decoder or a high-volume fleet, provided the decoder is versioned with the firmware.

### Worked payload example and decoder logic

### General JSON Type 5

A representative SE01-CB JSON frame follows. The live block is the current sample; entries `"1"` through `"8"` are historical samples written by `AT+CLOCKLOG`. In the manual's example, the top-level fields include `temperature`, `humidity`, `conduct soil`, `soil dielectric constant`, `interrupt`, `interrupt_level`, `battery`, `signal`, `time`, `latitude`, `longitude` and `gps_time`. Each numbered entry is a mixed array in the order **\[moisture, temperature, EC, dielectric constant, sampling timestamp]**. Note the manual's own sample has an entry 1 with `0.0, 0.0, 0, 0.0`; that is a placeholder-like record, not a reason to invent a sensor reading.

A field engineer should decode in this order: (1) identify model and firmware, (2) check the top-level `time`, (3) compare `battery` and `signal` with the site record, (4) convert `humidity` from percent and `temperature` from °C, (5) treat `conduct soil` as µS/cm and `soil dielectric constant` as a unitless electrical quantity, (6) preserve the eight clock-log arrays for auditing. If a value is `null`, absent or implausible, mark it as missing rather than replacing it with zero. If the device has not obtained GNSS, `latitude`/`longitude` may be zero and `gps_time` may be the 1970 epoch; that is the manual's documented behavior, not a decoding error.

### HEX Type 0 and model byte

The SE01-CB HEX example has a **0x56** model byte and the SE01-NB page uses **0x05** for its model variant. The 144-byte sample breaks into a live block followed by eight 12-byte records. Each historical record carries **2-byte moisture, 2-byte temperature, 2-byte EC, 2-byte dielectric constant and a 4-byte Unix timestamp**. The live block carries IMEI, IMSI, version/model, battery, signal, interrupt level and the live soil values, then the timestamp and location fields. The frame is not a LoRaWAN frame and has no MIC/FPort; it is a proprietary Dragino payload carried inside the chosen cellular transport.

For a worked decode from the SE01 page: the live timestamp `6768dc6b` is 1734925419, or **2024-12-23 03:43:39 UTC**; a moisture word `00fa` is 250, scaled to **2.50%**; a temperature word `0253` is 595, scaled to **5.95 °C**; a dielectric word `00db` is 219, scaled to **21.9**. A historical timestamp `6768d74e` is 1734924110, or **2024-12-23 03:21:50 UTC**. The exact byte offsets must be taken from the current manual's table, not guessed from this prose; label the decoder with model byte and firmware date. If the frame is shorter than expected, do not zero-fill it in production — log the length and reject it for review.

### ThingsBoard and ThingSpeak

Type 3 wraps values in a ThingsBoard-oriented object and Type 1 arranges the fields for ThingSpeak channels. The sensor values are the same, but the connector's field order is different. Configure a dashboard only after capturing one raw sample, and keep a second decoder for the Type 3 wrapper if the project uses ThingsBoard's stock payload path. The manual's ThingSpeak example is not a substitute for the ThingSpeak channel setup: you still need to map each channel to the correct field and unit.

### AT command reference and practical configuration recipes

### Core command set

| Command                               | What to use it for           | Practical note                                            |
| ------------------------------------- | ---------------------------- | --------------------------------------------------------- |
| `AT`, `AT?`, `AT+MODEL`, `AT+VER`     | Wake and identify            | Capture model/firmware before changing anything           |
| `AT+CFG`                              | Read the whole configuration | Save to the site record                                   |
| `AT+PIN` / `AT+PWORD`                 | Serial/BLE access            | PIN is on the box label; password is six characters       |
| `AT+APN`                              | Carrier APN                  | Set from the SIM vendor, not from a guess                 |
| `AT+PRO`                              | Transport + payload type     | `1` CoAP, `2` UDP, `3` MQTT, `4` TCP; `0` HEX, `5` JSON   |
| `AT+SERVADDR`                         | Host and port                | Use a resolvable hostname or a tested IP                  |
| `AT+TDC`                              | Uplink interval in seconds   | 7200 s is the family default; restore after commissioning |
| `AT+RXDL`                             | Receive window               | Longer window costs energy but improves downlink chance   |
| `AT+CSQTIME`                          | Network search time          | Increase for marginal coverage, then record it            |
| `AT+IOTMOD`                           | RAT selection                | 0 eMTC, 1 NB-IoT, 2 both (as the page documents)          |
| `AT+GETSENSORVALUE`                   | On-demand sample             | Useful on the bench; verify whether it triggers an uplink |
| `AT+SOILTEMPALARM`, `AT+SOILHUMALARM` | Threshold alarms             | Set only after defining the acceptable band               |
| `AT+CLOCKLOG`                         | Local sampling log           | Match the server's eight-entry decoder                    |
| `AT+CDP`                              | Read saved history           | Up to 32 groups of up to 100 bytes                        |
| `AT+GETLOG`                           | Uplink log                   | Best first diagnostic for “no data”                       |
| `AT+LDATA`                            | Last uploaded data           | Confirms what the MCU actually sent                       |
| `AT+QSW`                              | BG95 power                   | Power down the modem after manual modem commands          |
| `AT+TLSMOD`                           | TLS mode                     | Follow the MQTT-TLS certificate procedure if enabled      |
| `AT+DOWNTE`                           | Downlink debug               | `0,1` enables raw downlink visibility                     |

`AT+SOILTEMPALARM` and `AT+SOILHUMALARM` are threshold controls, not magic calibration commands. Decide whether an alarm is a server-side rule or an on-device report-on-change rule before enabling it; duplicated alarms waste battery and make the dashboard noisy. `AT+CLOCKLOG` writes historical samples into the payload. The manual's example uses an eight-entry log, which matches the eight numbered JSON arrays. When you change the log depth, update the decoder and check that the payload still fits the configured broker or CoAP message limit.

### A safe commissioning recipe

```
AT
AT+CFG
AT+APN="<carrier-apn>"
AT+IOTMOD=2
AT+CSQTIME=10
AT+TDC=300
AT+PRO=3,5
AT+SERVADDR="broker.example.net",1883
AT+CLIENT="se01-0001"
AT+UNAME="<user>"
AT+PWD="<password>"
AT+PUBTOPIC="dragino/se01/0001/up"
AT+SUBTOPIC="dragino/se01/0001/down"
AT+MQOS=1
AT+LDATA
AT+GETLOG
```

Use a short interval only while commissioning. After three good frames, set `AT+TDC` to the production value and write the final values into the site record. If the server uses TLS, replace the plain-MQTT example with the documented TLS and certificate sequence; do not send a placeholder password in a shared document.

### Downlinks, clock logging, alarms and report-on-change

The SE01 page documents the cellular family's downlink mechanism as a short command code plus argument bytes carried in the selected TCP/UDP/MQTT/CoAP downlink. The page's own list includes interval (`0x01`), working mode (`0x02`), receive timing, reset, `+5V`, alarm and clock-log controls, GNSS controls and network-search timing, with exact offsets shown in its section 3. The safe operational use is to validate one query or one interval change at a time. If a downlink changes the sample rate, confirm the new value in the next uplink and in `AT+CFG`; do not assume a publish to an MQTT topic was accepted by the broker.

Clock logging is separate from the scheduled uplink. `AT+CLOCKLOG=1,65535,15,8` in the manual is an example of enabling a log with an eight-record depth. The first numbered JSON object (`"1"`) is the most recent sample, and `"8"` the oldest in that window. Keep the local timestamp in UTC and do not treat a 1970 timestamp in an uninitialised GPS field as a real event. If an alarm or change-of-state feature is enabled on the firmware, record which uplink triggered it (`interrupt`, `interrupt_level`, alarm status) and whether the device also sends periodic heartbeats. A server rule that auto-closes an alarm without checking the next sample can create false recoveries.

The `AT+DOWNTE=0,1` diagnostic mode is useful when a downlink appears to be ignored: it exposes the raw downlink to the console. Turn it back to `0,0` after debugging to avoid leaving a verbose mode in the field. For a fleet, version the downlink codes alongside the firmware and reject unknown command bytes instead of guessing a mapping.

### Power budget and battery-life planning

The battery is an **8500 mAh Li-SOCl₂** cell with the manual's **10 µA** stop figure and **350 mA** maximum transmit current. A planning equation is:

`average current ≈ sleep current + (sample energy + attach energy + TX/RX energy) / interval + self-discharge`

This is intentionally approximate: attach energy depends on the cell, band, search time and retries; transmit current is a pulse, not a continuous average; and the battery's usable capacity is lower at cold temperature and high pulse load. Do not promise a number of years from the 8500 mAh label alone. If you need a field-life estimate, measure one complete cycle with a current logger or bench supply, obtain the operator's assumed attach time, and use the worst-case signal condition. A 5-minute search at every wake is very different from a 10-second attach.

The `-CB` supply range is printed as 2.6–3.6 V and the `-NB` range as 2.5–3.6 V. Do not run the board from a 5 V source or a solar panel without the specified `-CS` power architecture. Check the battery voltage before and after a burst, and set a server threshold that warns while the voltage is still falling gradually. For a non-rechargeable pack, a field replacement plan is part of the deployment design. For a solar installation, the panel, charge controller and Li-ion battery must be sized for the worst month, not the best week; the manual's own warning is that the sensors stop working if the solar chain fails.

Shorten `AT+TDC` only during commissioning. Each extra attach and each failed downlink retry is a real energy cost. Enable alarms and clock logging deliberately; an alarm that fires every wake can be worse than no alarm. If a site has a seasonal need, change the interval with a downlink and record the old value so it can be restored. Keep a spare battery and antenna in the service kit, and test a replacement node on the bench before visiting a remote site.

### Deployment, installation and scientific placement

### Soil placement

Choose a representative location, not the wettest or driest corner of the plot. Dig a hole greater than 20 cm across, remove stones from the sensing zone and preserve the natural soil density when refilling. Insert the probe vertically, avoid rocking it, and backfill in layers. If the probe is in a root zone, record the crop and depth; a moisture reading without depth and soil type is hard to interpret. Keep the main enclosure and antenna above the service water level, use a drip loop on the cable, and protect the gland from standing water. Mark the cable route so a future cultivator does not cut it.

Do a wet/dry response check before burial: a saturated sample should move moisture upward, a dry sample downward, and temperature should track the ambient soil. EC is sensitive to fertiliser, salinity and probe-soil contact, so treat a single absolute EC value as a site trend rather than a laboratory-grade measurement without following Dragino's calibration guidance. The manual's FAQ says the probe can be used across soil types but direct calibration is a separate topic; do not blindly apply a “soil type” offset from another probe family. Take a reference sample at installation if the project needs a correction curve.

### RF placement

The antenna is part of the sensor. Put it above ground, away from metal panels, pumps, irrigation controllers and mains wiring. If the first attach is slow, move the antenna first and change the radio mode second. Keep the coax dry and strain-relieved. For a remote plot with weak coverage, a higher-gain antenna or a better mounting height may be more effective than increasing `AT+CSQTIME` forever. Do not bury the antenna with the probe; the cellular path is the least reversible part of the installation.

### Acceptance test and field checklist

1. Confirm the exact model suffix, order code, SIM type and SIM ICCID; record the APN.
2. Record `AT+MODEL`, firmware, `AT+CFG`, battery voltage and serial PIN custody.
3. Verify a clean attach with the antenna fitted and the enclosure closed.
4. Send at least three consecutive uplinks at a short commissioning interval and decode each one.
5. Compare moisture, temperature and EC changes against a wet/dry reference sample.
6. Verify the UTC timestamp, battery field, signal value and all eight clock-log arrays.
7. Test one downlink query or interval change and confirm the following uplink.
8. Restore the production `AT+TDC`; check that the device sleeps and wakes on schedule.
9. Inspect the enclosure, gland, cable loop, antenna and probe depth; photograph the installation.
10. Leave the site with a written battery, signal, interval and decoder-version record.

A passing bench test means the radio and server path work. A passing field test means the probe is in contact with the intended soil volume, the antenna is clear, the interval is sustainable and the dashboard can distinguish a real value from a missing or placeholder record.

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

### Particular checks for SE01-CB / SE01-NB

* **Moisture stays at zero or a flat value.** Check probe burial and cable continuity, then compare with a known wet sample. Verify that the decoder is reading the right JSON key or HEX offset; the dielectric field is not moisture in percent.
* **Temperature is absent on a page that mentions DS18B20.** This page's SE01 is an RTD soil-temperature probe, not the DS18B20 accessory used on some S31/D20 variants. Do not add a DS18B20 decoder to the SE01 frame.
* **EC is negative or absurdly high.** Check calibration/soil contact and the scaling factor; a signed-value bug or a missing decimal point in a custom decoder is common.
* **The device attaches but no data reaches the server.** Use `AT+LDATA` and `AT+GETLOG`. If `LDATA` has a frame, inspect `AT+PRO`, `AT+SERVADDR`, topic/URI and the broker ACL; if not, revisit APN and attach.
* **Band lock produces no service.** Try the unforced band search, confirm the exact BG95/BC660K module and use `AT+QENG="servingcell"` (or the documented equivalent) to see the actual band. The manual's B71/B17/B70 discrepancy must be resolved for the purchased SKU.
* **The device works only near the laptop.** Check antenna seating and whether the enclosure door or a metal cabinet is shielding the signal. A short USB cable can also act as an accidental antenna if the board is open.
* **The battery dies sooner than estimated.** Inspect `AT+TDC`, receive time, alarm frequency, attach retries, signal quality and temperature. Restore the production interval and record the actual attach time before changing hardware.

### FAQ and purchasing disambiguation

**Is SE01-CB a LoRaWAN sensor?** No. It uses NB-IoT/LTE-M and a SIM. The `-NB` sibling is NB-IoT only.

**Which model is the LTE-M version?** The `-CB` page names the BG95-NGFF and describes both NB-IoT and LTE-M. The `-NB` page names the BC660K-GL and is NB-IoT only. Confirm the physical label and band table before purchase.

**Why are there B71 and B17/B70 in the same manual?** The feature line and the specification table conflict. That is a documentation defect to resolve with Dragino/distributor; do not assume a band that the module in your hand does not list.

**Is the probe's temperature reading the DS18B20 temperature?** No. The SE01 reports an internal RTD soil-temperature value plus moisture and EC. The DS18B20 is used on other Dragino products.

**Can I put the probe in water?** No. It is a soil probe; use a pressure/level or water-quality product for immersion. Keep the enclosure and antenna above the service water level.

**Do I need a gateway?** No LoRa gateway is required. You need cellular coverage, an approved SIM/data plan, an antenna and a server that accepts the selected protocol and payload.

**Can I use the `1T` variant with my own server?** The `1T` version is pre-configured for the ThingsEye service with a 1NCE SIM. You can reconfigure the server if the SIM plan permits it, but the commercial bundle is not the same as a bare `GE` unit.

**How many history records are in the JSON?** The example shows eight numbered entries (`1`–`8`), matching an eight-entry clock-log configuration. Confirm the depth you programmed and version the decoder.

**What if latitude and longitude are zero?** GPS/GNSS is not enabled by default on these cellular pages; a zero location and 1970 `gps_time` are expected initial values.

### Downloads, official sources and flagged documentation conflicts

### Official references

* [SE01-CB product manual](https://docs.dragino.com/docs/NB-IoT/soil-agriculture-sensors/se01-cb/) — introduction, specifications, JSON and HEX payloads, AT set, clock log, order and packing.
* [SE01-NB product manual](https://docs.dragino.com/docs/NB-IoT/soil-agriculture-sensors/se01-nb/) — BC660K-GL variant and model-specific differences.
* [Dragino documentation center](https://docs.dragino.com/) and [Dragino support](mailto:Support@dragino.cc) — current firmware notes and support escalation.
* The workbook snapshot used for the retailer table is `Dragino_Retailer_Product_Comparison.xlsx`, dated 18 December 2026; prices are channel evidence, not a live quotation.

### Documented conflicts and things to confirm

* The `-CB` feature line lists **B71**, while the §1.3 NB-IoT table prints **B17/B70**. Confirm the actual module band set before a country deployment.
* Supply voltage is printed as **2.6–3.6 V** for `-CB` and **2.5–3.6 V** for `-NB`.
* The current page does not publish a usable IP rating for the SE01 enclosure; do not advertise an IP number that the order page has not stated.
* The manual's JSON sample contains zero/placeholder-like values in entry `"1"` for some fields while the HEX record contains non-zero data. Treat field values from the matching live frame, not from a copied example.
* The probe is a three-parameter soil instrument (moisture, RTD temperature, EC); do not substitute a DS18B20 or a water-quality interpretation.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [SE0X quad soil transmitter](dragino-se0x-nb-iot-multi-probe-soil.md) · [RS485 cellular converter](dragino-rs485-nb-iot-converter.md) · [PS pressure / level transmitter](dragino-ps-nb-iot-pressure-level.md) · [WQS water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [S31 cellular temperature and humidity sensor](dragino-s31-cb-nb-iot-temperature-humidity.md)
