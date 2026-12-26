---
description: >-
  Dragino SE0X-CB/CS and SE0X-NB/NS guide: four-probe soil moisture, temperature
  and EC transmitter, 3.5 m probe leads, IP66 enclosure, BG95-NGFF and BC660K-GL
  variants, solar CS option, probe address 0
keywords:
  - Dragino SE0X-CB
  - SE0X-CS soil sensor
  - SE0X-NB quad soil
  - SE0X-CB payload
  - SE0X probe address
  - SE0X-CB AT commands
  - SE0X-CB datasheet
  - SE0X-CB manual
  - four probe soil moisture
  - AT+CFGMOD SE0X
  - BG95-NGFF soil transmitter
  - SE0X-NB BC660K
  - soil EC transmitter
  - SE0X-CB JSON
  - SE0X-CB HEX
  - SE0X installation
  - SE0X solar CS
---

# Dragino SE0X-CB/CS NB-IoT Quad Soil Moisture and EC Transmitter: Setup and Payload

{% hint style="info" %}
**SE0X-CB/CS is the multi-probe soil transmitter: up to four external moisture, temperature and EC probes on 3.5 m leads, an IP66 enclosure and either an 8500 mAh Li-SOCl₂ battery (CB) or a solar-plus-Li-ion build (CS).** The page is titled CB/CS but also discusses the NB variant. It is not a LoRaWAN node and it is not a single-probe SE01. **Confirm three manual defects before design: the CB feature line lists B71 while the spec table prints B17/B70; §1.3 is missing from the heading sequence; and the power text says “LoRa Transmit Mode” in a cellular manual.** The probe-address rules and `AT+CFGMOD` payload mode are the two settings that most often explain “missing sensor” or zeroed arrays.
{% endhint %}

### What the Dragino SE0X-CB/CS NB-IoT Quad Soil Moisture and EC Transmitter are — and what they are not

The **Dragino SE0X-CB/CS NB-IoT Quad Soil Moisture and EC Transmitter** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order code, probe set and box contents

The order pattern is **`SE0X-CB/CS-XX`** and the NB page adds **`SE0X-NB/NS-XX`**. The suffix is `GE` (no SIM, no server pre-configuration) or `1T` (1NCE 10-year, 500 MB SIM pre-configured for ThingsEye). `CB` is the battery enclosure and `CS` is the solar-powered enclosure with a 3000 mAh Li-ion battery; `NB/NS` are the corresponding NB-IoT-only builds. The model is a transmitter/logger, not a kit of four probes unless the order explicitly includes them. The manual's basic packing list is one SE0X transmitter and one external antenna. Ask the distributor to quote the `DR-SE-6P` probe quantity and cable length you need separately if the listing does not bundle them.

![SE0X-CB quad soil transmitter](https://docs.dragino.com/assets/images/image-20250118092740-4-6dd5ca11d26018924f515fbb36303448.png)

_The SE0X main unit accepts several external soil probes and reports each channel separately._

![SE0X board and probe terminal layout](https://docs.dragino.com/assets/images/image-20250416170943-1-f85f7ab4939c63c26d2b7d9af647ca1c.jpeg)

_The main board provides the cellular modem, SIM holder, antenna port, battery connector and probe wiring; confirm the label for your CB/CS revision._

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing                                                                   | Workbook SKU | Antratek ex-VAT | Antratek incl. VAT | Notes                                      |
| ------------------------------------------------------------------------- | ------------ | --------------: | -----------------: | ------------------------------------------ |
| Dragino SE0X-CB – Quad NB-IoT/LTE-M Soil Moisture & EC Sensor Transmitter | `SE0X-CB-GE` |          €79.95 |             €95.14 | Single listing; probe bundle not confirmed |
| Dragino SE0X-NB – Quad NB-IoT Soil Moisture & EC Sensor Transmitter       | `SE0X-NB-GE` |          €69.95 |             €83.24 | NB-IoT only; probe bundle not confirmed    |
| Dragino DR-SE-6P – Soil Moisture & EC Sensor for SE0X                     | `DR-SE-6P`   |          €59.95 |             €71.34 | Probe accessory; price per probe as listed |

The workbook does not prove that a shop's `SE0X` listing includes a probe. A transmitter-only price can look attractive until four `DR-SE-6P` probes are added. A `-1T` bundle also carries a SIM and server pre-configuration. Ask for a written quotation with the transmitter, probe count, cable length, antenna, SIM and freight lines separated.

### Specifications, radio variants and supply design

### Measurement and probe architecture

SE0X uses the same three-parameter soil sensing principle as the SE01 family: volumetric moisture, soil temperature and electrical conductivity, plus the dielectric value in the payload. The page's specification for each probe gives moisture **0–100%**, accuracy **±3% from 0–53% and ±5% above 53%**, resolution **0.01%**; temperature **−40 to 85 °C**, accuracy **±0.3 °C from −10 to 50 °C and ±0.6 °C elsewhere**, resolution **0.01 °C**; and EC **0–20,000 µS/cm**, accuracy **±2% full scale**, resolution **1 µS/cm**. The sensing head is connected by a 3.5 m lead. The enclosure is quoted as **IP66**. The instrument supports up to **four external probes**, each addressed 01–04, with a yellow wire/address procedure and duplicate-address warning in the manual.

The main unit is not a laboratory analyser and does not measure water-quality parameters such as pH, dissolved oxygen or chlorine. It is a soil instrument: moisture is a volumetric estimate from a dielectric measurement, EC is a bulk conductivity estimate, and temperature is the probe's internal RTD value. Placement, soil density, salinity and probe-to-soil contact matter. A probe left in air or in a loose trench can produce stable-looking numbers that have no agronomic meaning.

### Radio, supply and variant conflicts

The CB/CS page identifies the **BG95-NGFF** as the cellular module. Its feature line lists a broad NB-IoT set including B71, while the §1.3 table is headed “NB-IoT Spec” and prints B17/B70 in the band block; the NB page names the `BC660K-GL` for the NB-only SKU. Confirm the exact radio on the label before a country-specific order. The CB battery build is **8500 mAh Li-SOCl₂**, non-rechargeable, with **10 µA** stop current and **350 mA** max transmit current. The CS build uses a **solar panel plus 3000 mAh Li-ion battery**. Supply is printed as 2.6–3.6 V. The page contains a power-section sentence about “LoRa Transmit Mode”; in a cellular manual that is a copy/paste defect, not evidence of a LoRa radio. Treat the cellular BG95 specification as the functional one and ask Dragino to correct the page.

### Hardware, controls, SIM and enclosure

The enclosure has a removable lid, cable glands and a sealed main board. The board includes the MCU, cellular module, nano-SIM holder, antenna connector, battery connector, ACT button, LED indicators, reset button, `JP2` power jumper and `SW1` boot switch. The external probes terminate on addressable terminals; a probe's address is set with the yellow wire procedure described in the manual and must be unique before the device is activated. After changing an address, disconnect or insulate the yellow lead so the probe stays at that address. With a duplicate address, the bus cannot be trusted and one or more channels will disappear or misreport.

![SE0X probe wiring and address terminals](https://docs.dragino.com/assets/images/image-20250218141409-1-ad8f854b7c0d9371d513ff8d3a0c7f33.png)

_Four external probes can be connected; address each probe 01–04 and avoid duplicate addresses._

![SE0X enclosure and cable gland detail](https://docs.dragino.com/assets/images/1751702941319-628-ec6c95a997987288c3f682f8fa08c9ff.png)

_Route probe and antenna cables through the glands with a drip loop and strain relief._

The antenna must be outside a metal cabinet and clear of the probe cables. BLE is intended for local configuration and firmware update and closes after inactivity; it is not a permanent telemetry link. The IP66 rating applies only when the lid, glands and cable entries are correctly sealed. A probe lead that is cut, pinched or left with exposed conductors can admit water into the enclosure through the gland. Keep spare blanking plugs in the service kit.

### Commissioning: SIM, power, network attach and AT setup

Start with the transmitter and probes on a bench. Check the label, firmware, serial PIN and probe addresses. Power the unit with a known-good battery or bench supply at the documented voltage, fit the antenna and attach the probes before activating the device. The manual's FAQ says the main unit detects external sensors when activated; if you connect or power a sensor after activation, reactivate the unit so the scan sees it. This is a common cause of a field call that looks like a missing probe.

For each probe, record its address, cable length and physical location. Connect a known wet and dry reference sample and confirm that the corresponding `water_soilN`, `temp_soilN` and `conduct_soilN` fields change. If one channel is zero while the others are good, inspect that probe's address and wiring first. The `sensor_flag` in JSON and the sensor-flag bits in HEX are the device's own connected-probe bitmap; a flag of zero means the unit did not believe a sensor was present. Set `AT+CFGMOD` deliberately: mode `0` is the default payload presentation on the page, while mode `1` is the “original value” layout. The two layouts put the same measurements in different positions. Update your decoder to match the mode, then record it in the site file.

For the network, use the CB family's `AT+APN`, `AT+IOTMOD`, `AT+CSQTIME`, `AT+TDC`, `AT+PRO` and `AT+SERVADDR` workflow. Search both RATs only while diagnosing; lock the band the carrier confirms and verify with the serving-cell query. The manual's band list conflict (B71 versus B17/B70) means you should not choose a SKU solely from the "B71" phrase. Use a short `AT+TDC` during commissioning, capture several JSON and/or HEX samples, then restore the production interval. Keep the probe cables separated from the mains and pump cables; a long wet cable is an antenna and a water path.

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

SE0X supports the family's general JSON (`Type=5`), HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) formats over CoAP, UDP, MQTT or TCP. In mode 0 JSON the live readings are named `water_soil1`…`water_soil4`, `temp_soil1`…`temp_soil4`, `conduct_soil1`…`conduct_soil4`, `sensor_flag`, `interrupt`, `interrupt_level`, `battery`, `signal`, `time`, `latitude`, `longitude` and `gps_time`. The numbered `"1"`…`"8"` objects are clock-log entries, not additional probes. Mode 1 places the original-value layout in the same payload type; a server that hard-codes mode 0 will mis-map every value if the device is switched to mode 1.

The sensor-flag field is a four-bit indicator for the connected probes. In the manual's example `sensor_flag:"1111"` accompanies four populated channels; a bit that is not set should make the server mark that channel absent rather than display a zero as a measurement. That distinction matters for alarms and for a maintenance dashboard. `AT+CFGMOD` is therefore part of the API contract, not a cosmetic setting.

A practical architecture is: MQTT with JSON for a pilot, then either JSON or HEX for production depending on message cost and decoder maturity. In either case, preserve the raw frame and the model/firmware bytes. CoAP is a good fit where the carrier or server offers a compact request/response endpoint; UDP is simplest where the server accepts raw datagrams; TCP is a persistent-socket option but is less forgiving of network transitions. For TLS, use the documented certificate setup — an encrypted port number alone does not establish trust.

### Worked payload example and decoder logic

### Mode 0 JSON: the default mental model

The page's Type 5 example is a four-channel payload:

```json
{"IMEI":"8685...","IMSI":"4543...","Model":"SE0X-CB",
 "interrupt":0,"interrupt_level":0,"battery":3.22,"signal":17,
 "sensor_flag":"1111",
 "water_soil1":40.32,"temp_soil1":19.33,"conduct_soil1":6716,
 "water_soil2":40.21,"temp_soil2":19.64,"conduct_soil2":6507,
 "water_soil3":36.35,"temp_soil3":19.67,"conduct_soil3":5858,
 "water_soil4":8.70,"temp_soil4":19.39,"conduct_soil4":2984,
 "time":"2025-01-20T08:01:12Z"}
```

The values are percent moisture, °C, and µS/cm respectively. Do not rename `conduct_soilN` to “salinity”; EC is electrical conductivity and salinity is a derived interpretation that needs a site-specific conversion. The example's four channels have the same timestamp because one scan populated the frame. If one probe is absent, check the bit in `sensor_flag` and the matching `water_soilN` field before assuming a calibration fault. The page's Type 3 and Type 1 variants reorganise these values for ThingsBoard and ThingSpeak; the numeric values remain sensor readings, but their field positions differ.

### Mode 1 and HEX: decode by the current table

Mode 1 is the page's “original value” presentation. It is still a Type 5 / Type 0 family payload, but the field ordering differs from mode 0. A decoder must branch on `AT+CFGMOD` and firmware model. The page gives model bytes **0x69** for the CB/CS family and **0x36** for the NB variant. The model byte identifies the device family; the low byte next to it is the firmware version. For a HEX frame, the safest procedure is to parse the fixed header (IMEI, IMSI, model/firmware, battery, signal, interrupt, sensor flag), then consume the connected-channel data in the order the manual's table specifies. The payload may contain a flag and a time marker for every channel; do not assume a fixed 16-byte sensor record when the number of connected probes changes.

If you receive a 4-channel JSON record with `sensor_flag` indicating fewer probes, treat the unset channels as null. If a historical entry has zeros, verify whether it is a real dry soil reading or an initialised placeholder. The manual's examples contain both fully populated and zeroed history entries, so a live capture from your unit is the acceptance reference. A decoder should also reject a frame whose model byte does not match the page or whose length is shorter than the required fixed fields; silently zero-padding a malformed frame hides the real failure.

### `AT+CFGMOD` worked check

Set the mode, take one sample in each mode if you are building a decoder, and compare the JSON keys or HEX offsets. The server schema should be versioned with both `model` and `payload_mode`. If an over-the-air firmware update changes the mode default, the decoder will keep working only if the server can see the mode or if the fleet manager sends an explicit configuration after the update. For a pilot, use a single mode across the fleet; mixed modes make dashboards and alarms brittle.

### AT command reference and practical configuration recipes

### Useful AT commands

| Command                                | Purpose                                 | Cautions                                 |
| -------------------------------------- | --------------------------------------- | ---------------------------------------- |
| `AT+CFG`                               | Full configuration dump                 | Save with firmware and model             |
| `AT+CFGMOD`                            | Select default vs original payload mode | Change server decoder with it            |
| `AT+COMMAND` / sensor-address commands | Probe address and module setup          | Avoid duplicate probe addresses          |
| `AT+APN`, `AT+PRO`, `AT+SERVADDR`      | Network and endpoint                    | Check APN from SIM vendor                |
| `AT+TDC`                               | Uplink period in seconds                | Restore production value                 |
| `AT+IOTMOD`, `AT+CSQTIME`              | RAT and search window                   | Longer search costs energy               |
| `AT+CLOCKLOG`                          | History depth                           | Match the eight-entry JSON example       |
| `AT+CDP`, `AT+GETLOG`, `AT+LDATA`      | History/log/last payload                | First-line diagnostics                   |
| `AT+QSW`                               | BG95 power                              | Use when manually issuing modem commands |
| `AT+TLSMOD`                            | TLS policy                              | Certificate flow is separate             |
| `AT+DOWNTE`                            | Downlink debug                          | Turn off after diagnosis                 |

The probe address procedure is separate from the cellular configuration. Work on one probe at a time: place the address lead, read/verify the address, then insulate or disconnect the lead so the setting does not change during a later wake. If the unit was activated before a probe was plugged in, reactivate it as the FAQ instructs. A robust commissioning script should query the configuration, print the current mode and clock-log setting, and then capture a live `AT+LDATA` frame. That one frame is more useful than a screenshot of a dashboard with no units.

### Downlinks, clock logging, alarms and report-on-change

SE0X uses the common cellular-family downlink command set, including interval, mode, receive time, reset, power-output, alarm, clock-log, GNSS, network search and debug controls. The page's special commands include probe-address configuration and `AT+CFGMOD`; an OTA or remote change should be made only after confirming the exact firmware supports it. A mode change is particularly sensitive: send the downlink, wait for the next uplink, and verify both the new mode and the mode field/decoder before leaving the site.

Clock logging stores historical scans alongside the live sample. The JSON example uses `"1"`–`"8"`; if the probe count is four, each history slot may contain four channels. The exact serialized array shape is the device's documented format, not a generic 2D table. Keep timestamps in UTC. If the device is configured to upload only on an interval and also on interrupt, a `tdc send flag` or interrupt flag can explain why two frames arrived close together; do not label that as a radio retry automatically.

For a multi-probe installation, a downlink that changes one channel's sampling mode or alarm threshold should be tested on a bench unit first. Preserve the old configuration and have a local recovery path (USB serial or BLE) in case a bad remote command disables the sensor scan. The safest fleet policy is one approved configuration per model/firmware and a staged rollout across sites.

### Power budget and battery-life planning

The CB version uses an **8500 mAh Li-SOCl₂** cell; the CS version is a **solar panel plus 3000 mAh Li-ion** design. The common radio figures are **10 µA** stop current and **350 mA** transmit current. The CS chain includes an MPPT charger, battery and weather sensor supplies, so a failure of the solar panel or storage battery stops the whole station. Size the panel for the worst month and for the enclosure's shading, not for a sunny bench. Check battery voltage and charge status in every payload; a flat Li-ion battery under a failed charger is not a radio fault.

For a CB battery, the dominant energy terms are network attach/search, transmit bursts and receive windows. Sampling four probes adds a small amount compared with a marginal cellular attach, but a constantly failing attach is expensive. Set the longest interval the project can tolerate, avoid unnecessary alarms and clock-log depth, and test at the actual site with the antenna in its final position. Do not run the board directly from a 5 V bench supply; verify the documented 2.6–3.6 V input and use the proper battery connection. The manual's “LoRa Transmit Mode” phrase is inconsistent with the cellular radio — confirm power figures with Dragino if a tender needs a certified budget.

### Deployment, installation and scientific placement

Plan the four probe locations before digging. Each probe should sit in the intended root zone and soil type, with the radio enclosure above the service water level. Use a hole diameter of at least 20 cm, remove stones from the sensing volume, preserve original soil density and insert probes vertically without rocking. Backfill carefully and mark each probe's channel number, depth, crop and installation date. Keep the 3.5 m leads tidy; do not pull them tight or leave a loop that collects water.

Place the enclosure where the antenna sees the operator's cell and where the cable glands are not submerged. A metal cabinet, pump controller, solar frame or irrigation valve box can detune or shield the antenna. Bring the antenna outside, use a drip loop, and seal every gland. If a probe shares a trench with mains or a pump cable, separate the leads to reduce noise and damage risk. For a CS solar site, orient and tilt the panel for the local latitude and inspect it after storms; a dirty panel is a slow battery failure.

A four-probe site benefits from a simple baseline: at installation, compare the four channels in the same wet/dry reference conditions. If one channel is an outlier, fix its address, cable or soil contact before commissioning. Then mark the four probe positions on a site sketch so a future reading can be compared like-for-like. The sensor is only as meaningful as the soil volume it is embedded in.

### Acceptance test and field checklist

1. Confirm the transmitter model, CB/CS variant, radio module, SIM type and firmware.
2. Confirm each probe address is unique (01–04) and that the sensor flag matches the connected probes.
3. Record `AT+CFGMOD`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, clock-log depth and band selection.
4. Capture a live JSON/HEX frame and verify all live and two historical entries against the manual.
5. Compare each probe against a wet/dry reference and check that no channel is silently zero.
6. Verify UTC timestamp, battery voltage, signal value and `sensor_flag`.
7. Send one harmless downlink and verify it in the next frame; then restore the production configuration.
8. Inspect the IP66 lid, glands, drip loops, antenna, cable strain relief and probe depth.
9. Record the site sketch, probe channel map, battery/solar install date and decoder version.
10. Leave a bench spare or recovery cable for a future firmware or address change.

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

### Particular checks for SE0X-CB/CS

* **One of four channels is missing.** Check that probe's address first, then the cable continuity and the `sensor_flag` bit. Duplicate addresses or an address changed after activation are common.
* **All channels zero.** Confirm probes were connected before activation, check battery/supply, and inspect `AT+CFGMOD`; a mode mismatch can make a working payload look like a missing channel in a hard-coded decoder.
* **Moisture changes but EC is flat.** Check soil contact and the EC scaling; EC is not a moisture proxy, and a dry or air-gapped probe can give a misleading value.
* **`sensor_flag` is `1111` but a value is zero.** Confirm whether zero is a real measurement or an uninitialised clock-log entry; then check the decoder and the probe reference.
* **The page has “LoRa” in the power text.** This is a documentation error in a cellular manual; verify the radio label and use the BG95 reference. Do not configure a LoRaWAN gateway.
* **CS unit goes flat quickly.** Check panel shading, charge voltage, battery health, panel wiring and whether rain/snow is covering the panel. A CS site's failure is often the solar chain, not the BG95.
* **Probe cable is damaged after installation.** Replace the probe or repair with a waterproof splice that preserves the address/insulation; never leave bare copper in the soil.

### FAQ and purchasing disambiguation

**Can SE0X read pH or water quality?** No. It is a soil moisture, temperature and EC transmitter. Use WQS for pH, DO, ORP, chlorine, turbidity or COD probes.

**Does the price include four probes?** Do not assume so. The manual's basic packing list is the transmitter and antenna; the workbook lists `DR-SE-6P` separately. Request an explicit bundle quotation.

**What is the difference between CB and CS?** CB is the 8500 mAh Li-SOCl₂ battery enclosure. CS is the solar-powered build with a 3000 mAh Li-ion battery. CB/CS are not different sensor probes.

**Can I use SE0X-NB on LTE-M?** No. The NB page names the BC660K-GL and describes NB-IoT; the CB page is the NB-IoT/LTE-M BG95 family.

**Why is B71 in the feature line and B17/B70 in the table?** That is a documented conflict in the current page. Confirm the module and carrier band before deployment; do not treat either sentence as a guarantee for every SKU.

**How many probes can I attach?** Up to four addressable external probes in the manual. Each probe has a 3.5 m lead. Do not parallel probes on the same address.

**Is the enclosure waterproof?** It is specified as IP66 when the lid, glands and cable entries are properly sealed. A damaged gland or exposed probe lead defeats that rating.

**Can I change the payload mode remotely?** The page documents mode selection, but a change must be matched by the server decoder. Test it on a bench unit and keep a local recovery method.

### Downloads, official sources and flagged documentation conflicts

### Official references

* [SE0X-CB/CS product manual](https://docs.dragino.com/docs/NB-IoT/soil-agriculture-sensors/se0x-cb/) — probe addressing, payload modes, AT commands, installation, order and FAQ.
* [SE0X-NB/NS product manual](https://docs.dragino.com/docs/NB-IoT/soil-agriculture-sensors/se0x-nb/) — NB-IoT-only variant and model-byte differences.
* [Dragino documentation center](https://docs.dragino.com/) and [Dragino support](mailto:Support@dragino.cc).
* Retailer comparison workbook, dated 18 December 2026, for the channel snapshot above.

### Documented conflicts and things to confirm

* The CB feature line includes **B71**; the specification table prints **B17/B70**. Confirm the actual SKU radio before relying on a band.
* The page heading sequence jumps from **1.2** to **1.4**; there is no visible §1.3 heading even though specification content appears in the page.
* The power section contains **“LoRa Transmit Mode”** wording although the product is cellular. Treat it as a copy/paste defect and verify the BG95 power figures with Dragino.
* The page is titled **SE0X-CB/CS** but also discusses **SE0X-NB/NS**; confirm which enclosure, radio and battery you are buying.
* Probe count, probe cable length and order bundling are not fully reflected in the workbook; quote the probes separately.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [SE01 soil moisture and EC probe](dragino-se01-nb-iot-soil-moisture-ec.md) · [RS485 cellular converter](dragino-rs485-nb-iot-converter.md) · [WQS water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [PS pressure / level transmitter](dragino-ps-nb-iot-pressure-level.md) · [S31 cellular temperature and humidity sensor](dragino-s31-cb-nb-iot-temperature-humidity.md)
