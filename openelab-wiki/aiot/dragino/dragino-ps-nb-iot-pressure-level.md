---
description: >-
  Dragino PS-CB/CS NB-IoT/LTE-M pressure and level transmitter guide: thread,
  immersion, food-safety and wireless differential probes, ranges and accuracy,
  IP66 enclosure and IP68 immersion probe, BG95-
keywords:
  - Dragino PS-CB
  - PS-CB pressure sensor
  - PS-CB/CS NB-IoT
  - PS-CS solar pressure
  - PS-CB immersion probe
  - PS-CB probe model
  - AT+PROBE
  - PS-CB payload
  - PS-CB differential pressure
  - Dragino PS manual
  - NB-IoT level sensor
  - LTE-M pressure sensor
  - PS-CB HEX
  - 0x46 PS-CB
  - AT+STDC
  - AT+ROC
  - PS-CB order code
  - PS-CB battery
---

# Dragino PS-CB/CS NB-IoT Pressure, Level and Differential Transmitter: Setup and Payload

{% hint style="info" %}
**PS-CB/CS is the cellular pressure and liquid-level family: thread, immersion, food-safety thread and wireless differential-pressure probes.** The main unit samples an analogue probe and uploads current/voltage readings plus a probe-model tag, not a server-side converted pressure value. The 8500 mAh Li-SOCl₂ CB and solar-plus-3000-mAh CS builds use a Quectel BG95-NGFF with NB-IoT and LTE-M. **The payload section documents model byte 0x46 and the idc\_input/vdc\_input fields of the PS-CB-NA analogue node; confirm with Dragino how the probe-model setting is expected to be decoded. There is no LoRaWAN here.**
{% endhint %}

### What the Dragino PS-CB/CS NB-IoT Pressure and Level Transmitter are — and what they are not

The **Dragino PS-CB/CS NB-IoT Pressure and Level Transmitter** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes, variants and what is in the box

The family splits by probe architecture and then by range/thread. The order pattern the manual prints is **`PS-CB/CS-Txx-YY`** (thread), **`PS-CB/CS-Ixx-YY`** (immersion), **`PS-CB/CS-Fxx-YY`** (food-safety thread) and **`PS-CB-Dxx-YY` / `PS-CS-Dxx-YY`** (wireless differential pressure). `XX` is the pressure range and thread (or the immersion depth / differential range); `YY` is `GE` (general, no SIM, no server) or `1T` (1NCE 10-year 500 MB SIM pre-configured for ThingsEye). `CB` is the 8500 mAh Li-SOCl₂ battery enclosure; `CS` is the solar-plus-3000-mAh-Li-ion build. The box contains the transmitter with the chosen probe (or the differential sensor) and one external antenna. The manual's packing dimension/weight fields for this page are blank, so ask the seller for a carton weight before quoting freight.

![Dragino PS-CB/CS NB-IoT pressure and level transmitter](https://docs.dragino.com/assets/images/1776146794438-354-307fbc7ab30e53cacbdf85ea076e0f1d.png)

_The PS-CB/CS main unit is a cellular transmitter; the pressure element is the separate probe shown in the probe-type sections below._

![PS-CB/CS thread-installation pressure probe](https://docs.dragino.com/assets/images/1675071448299-229-0cf8bd73310655125fedd9405def0c86.png)

_Thread-installation probe (Hersman pressure transmitter): −0.1 … 60 MPa, 0.2% FS, various thread types and ranges to order._

![PS-CB/CS immersion-type level probe](https://docs.dragino.com/assets/images/1776129940042-207-b90f9611e7c7724b1755a13302735e5d.png)

_Immersion probe, IP68, 316 stainless steel, custom range up to 100 m; the probe ships separately and is wired to the main unit._

![PS-CB/CS wireless differential air-pressure probe](https://docs.dragino.com/assets/images/1776130008480-396-55fe16802b99904151eef1c560e14c97.png)

_Wireless differential-pressure probe: −100 Pa … 100 kPa optional ranges, 0.5% FS, indoor use, PU tubing 8 mm OD × 5 mm ID._

![PS-CB/CS immersion probe wiring to the main unit](https://docs.dragino.com/assets/images/image-20230913150619-1-b11f084e7fbb3e1a1d4a26812058665f.png)

_Immersion wiring: the probe is shipped separately and its leads are terminated on the main board as the manual shows._

![PS-CB/CS food-safety thread probe application](https://docs.dragino.com/assets/images/1776148595839-234-50d858bfe7f4da6a2527e8c3329546ea.png)

_Food-safety thread probe applications: milk/oil tanks, pigment and paint storage, pulp and cement, concrete pump trucks._

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing                                                      | Workbook SKU   | Antratek ex-VAT | Antratek incl. VAT | Notes                               |
| ------------------------------------------------------------ | -------------- | --------------: | -----------------: | ----------------------------------- |
| Dragino PS-CB-I5 – liquid-level pressure sensor, 5 m cable   | `PS-CB-I5-GE`  |         €149.00 |            €177.31 | Immersion probe, CB battery version |
| Dragino PS-CB-I10 – liquid-level pressure sensor, 10 m cable | `PS-CB-I10-GE` |         €169.00 |            €201.11 | Immersion probe, longer cable       |

The workbook row set for this family is incomplete: only the two `PS-CB-I5`/`PS-CB-I10` lines are listed as CB models, while the `PS-NB-*` lines (thread, immersion and `-NA` analogue) are the NB-only BC660K siblings documented on a separate Dragino page. Do not assume the `PS-NB-*` price or the `PS-CB-NA` price is the price of a thread or differential `PS-CB/CS` kit — every probe range and thread is quoted separately because the pressure element dominates the cost. Request a written quotation with the exact `PS-CB/CS-<type><range>-<GE|1T>` string, probe material, thread and cable length.

### How the four probe families differ

* **Thread installation (`Txx`)** — a Hersman-style pressure transmitter screwed into a pipe or tank port; ranges −0.1 … 0 … 60 MPa, 0.2% FS, 200% FS overload, various thread types and connector options by order code.
* **Immersion (`Ixx`)** — a submersible probe hung into a well, tank or channel; IP68, 316 stainless steel, range customised up to 100 m of water column, operating temperature 0 … 50 °C, cable operating −40 … +70 °C.
* **Food-safety thread (`Fxx`)** — a hygienic thread probe for milk/oil tanks and process vessels; −100 kPa … 100 MPa, 4–20 mA, 24 V DC supply, 10–70 °C compensated, IP65.
* **Wireless differential (`Dxx`)** — two-port differential air-pressure sensor for filter clogging and indoor air control; −100 Pa … 100 kPa optional, 0.5% FS, 0.05% resolution, 300% overload, 0–50 °C compensation, indoor use only, 8 mm OD × 5 mm ID PU tubing included.

Ordering the wrong family is the most expensive mistake in this product line. A thread probe cannot measure a tank level it is not wetted to; an immersion probe cannot be screwed into a pressurised pipe; a differential sensor is not a gauge pressure sensor and is specified for indoor air only.

### Specifications, radio variants and supply design

### Measurement and electrical capability

The main unit is an analogue front end, not a pressure-chip instrument. The manual's common specification prints **current input 0–20 mA, accuracy 0.02 mA, resolution 0.001 mA** and **voltage input 0–30 V, accuracy 0.02 V, resolution 0.001 V**. It also gives a **5 V and 12 V output** to power an external sensor and describes the family as supporting 4–20 mA probes. The implication is important: the transmitter measures the loop current (or a voltage) and the server is supposed to convert that reading into pressure, depth or level using the probe's range — which is exactly what the `AT+PROBE` setting is for.

| Probe family       | Range                   | Accuracy                  | Overload / notes                            | Environment                                |
| ------------------ | ----------------------- | ------------------------- | ------------------------------------------- | ------------------------------------------ |
| Thread `Txx`       | −0.1 … 60 MPa (by code) | 0.2% FS                   | 200% FS; long-term stability 0.2% FS ±0.05% | −20 … 60 °C operating; −30 … 80 °C storage |
| Immersion `Ixx`    | custom, up to 100 m     | 0.2% FS                   | ±0.2% FS/year; 316 stainless steel          | 0 … 50 °C operating; probe IP68            |
| Food-safety `Fxx`  | −100 kPa … 100 MPa      | 0.2% FS (page)            | 4–20 mA, 24 V DC, 10–70 °C compensation     | IP65                                       |
| Differential `Dxx` | −100 Pa … 100 kPa       | 0.5% FS, 0.05% resolution | 300% FS; ±0.03% FS/°C zero drift            | 0–50 °C compensation; indoor only          |

The thread probe's zero temperature drift is quoted as 0.03% FS/°C (≤100 kPa) and 0.02% FS/°C (>100 kPa); its FS drift is 0.003% FS/°C and 0.002% FS/°C respectively. These are laboratory figures. In a real tank the reading also depends on venting, cable weight, mounting torque, vapour pressure and whether the probe sees the fluid the calibration assumed.

### Radio

The `-CB` build uses a **Quectel BG95-NGFF**. The feature line lists NB-IoT B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B28/B66/B71/B85 and LTE-M/Cat-M1 B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B26/B27/B28/B66/B85. The NB-IoT table in §1.3 prints B1–B25, B28, B66, **B70**, B85 and omits B71; the feature line includes B71 but the table does not. Treat the band list as a confirmation item: check the actual module label and the operator's band in the country of deployment before a fleet order. The NB-only sibling (PS-NB) uses a different module and is NB-IoT only; the `-CB` part is the one that can use LTE-M/CAT-M1.

### Battery and supply

`PS-CB` uses an **ER26500 + SPC1520** Li-SOCl₂ pack, **8500 mAh**, self-discharge <1%/year at 25 °C, maximum continuous current 130 mA, maximum boost current 2 A for 1 s. STOP current is quoted at **10 µA** at 3.3 V, transmit at **350 mA** at 3.3 V. `PS-CS` replaces the pack with a 3000 mAh rechargeable Li-ion cell plus solar panel. Supply voltage range is 2.5–3.6 V (PS-CB/CS page) — note that some sibling CB pages print 2.6 V minimum; treat 2.5 V as the page value and design the battery chain with margin.

### Enclosure and interfaces

The main unit is an **IP66** enclosure with a nano-SIM slot, an external antenna connector, a BLE interface for configuration and OTA, a screw-terminal block for the probe and a GPIO/external-interrupt input. The immersion probe is IP68; the food-safety probe is IP65; the differential sensor is for indoor air and its tubing is not a wet-process connection. Probe material, wetted parts and seal compatibility are the buyer's responsibility to check against the medium (clean water, seawater, milk, oil, paint, cement slurry).

### Hardware, controls, SIM and enclosure

### Board, controls, SIM and jumpers

The main board carries the BG95 module, the MCU, the analogue front end, the power outputs (5 V, 12 V, 3.3 V as documented), the screw terminals and the SIM holder. The manual's §1.9 pin-definition section shows the jumper/switches you will actually touch:

* **SW1 (BOOT MODE)** — `Flash` is the normal run position; the other position is for firmware download. Leave it in the normal position after any maintenance or the unit will not run its application.
* **Reset button** — MCU reset; it does not erase configuration.
* **JP2** — a jumper documented on the page (check the manual picture before changing it; it is not a user feature on every revision).
* **SIM direction** — the nano-SIM notch orientation is printed in the manual; a reversed SIM can feel seated and never attach.

### ACT button and LEDs

| Action    | Result                                                                                                                                               |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| ACT 1–3 s | Send an uplink if already attached; blue LED blinks once; BLE becomes connectable                                                                    |
| ACT >3 s  | Activate: green LED fast-blinks 5×, OTA window for 12 s, then attach; blue LED blinks once when powered up and is solid for 3 s when signal is found |
| ACT ×5    | Deactivate: red LED solid 5 s; device enters deep sleep                                                                                              |

BLE is active only after an ACT-triggered uplink, after an activation/reset, or at power-on; it closes after about 60 s of inactivity. A USB-TTL connection to the UART pads is the other configuration route. The serial access password is the six-digit code printed on the box (`AT+PIN=xxxxxx`) and can be changed with `AT+PWORD=xxxxxx`.

### Wiring the probe

Thread and food-safety probes are supplied as a complete probe with a cable; the immersion probe is shipped separately and must be landed on the terminal block exactly as the manual's wiring diagram shows. The differential sensor is wired the same way but has two pressure ports and a vent/`+`/`−` orientation that matters. Before powering the loop, confirm the probe's supply requirement (the food-safety probe is specified as 24 V DC / 4–20 mA, which is not something the battery board can supply directly — the 12 V output and an external supply must be planned with the seller) and confirm the polarity of the current loop.

### Installation orientation

Thread probes must be torqued into a matching port without twisting the cable; use a wrench on the probe hex, not on the body. Immersion probes hang vertically with the cable strain-relieved and the probe off the bottom (silt) so it measures the water column, not the sediment. Food-safety probes use a hygienic thread and a seal suitable for the process; the 10–70 °C compensation range is the temperature the probe expects. Differential sensors must be mounted indoors, higher than the filter tap if condensate is possible, with the tubing kept short and sloping back to the port so condensate drains.

### Commissioning: SIM, power, network attach and AT setup

### 1. Prepare the probe and the loop

Identify the probe family from the label and the order code. For an immersion probe, check the cable gland, the 316 probe body and the cable length against the order. For a thread probe, confirm the range, thread and that the wetted material is compatible. For a differential sensor, confirm the range and that both ports and the tubing are clean.

### 2. Fit the SIM and antenna

Open the enclosure in a dry place, fit the nano-SIM in the documented orientation, connect the external antenna, and close the lid with the gasket seated. Do not power the unit with the antenna disconnected; a cellular transmit pulse into an open connector is bad practice and can stress the PA.

### 3. Wake and configure the probe model first

Enter the AT window (BLE or UART) with the six-digit password. Run `AT+CFG`, `AT+MODEL`, `AT+VER` and `AT+PROBE=?` and record the output. Then set the probe model to match the physical probe:

* `AT+PROBE=0003` — water-depth mode, 3 m probe; `AT+PROBE=000A` — water-depth mode, 10 m probe.
* `AT+PROBE=0101` — pressure-transmitter mode, first type (A); the manual maps `A`–`L` to `01`–`0C`.
* `AT+PROBE=0000` — initial state, no probe model set.

The first byte `00` is water-depth mode (current converted to depth using the probe's metres); `01` is pressure mode (current converted to pressure using the probe type). The server must be told the same model. If you leave `AT+PROBE=0000`, the raw 4–20 mA reading is all you get and the server cannot know the engineering range.

### 4. Set the analogue sampling behaviour

`AT+STDC=a,b,c` selects multiple-sample uplinks: `a=0` disables it (use `AT+TDC`), `a=1` repeatedly samples the **VDC** input, `a=2` repeatedly samples the **IDC** input; `b` is the interval in seconds (1–65535) and `c` is the count (1–120). Example `AT+STDC=1,10,18` samples VDC every 10 s and reports 18 samples per uplink — take effect after `ATZ`. `AT+CLOCKLOG=1,65535,15,8` is the example that fills JSON entries `1`–`8` with the last eight samples (each entry is `[idc_input, vdc_input, timestamp]`).

### 5. Attach, then point at the server

Set `AT+APN` for the SIM's operator, `AT+PRO=SERVADDR` pair (`AT+PRO=2,5` for UDP + JSON, `AT+PRO=3,5` for MQTT + JSON, `AT+PRO=4,0` for TCP + HEX, and so on), `AT+SERVADDR=host,port`, plus MQTT client/user/password/topics or CoAP URI options. Query `AT+CSQTIME` and allow several minutes for a first attach. `AT+LDATA` shows the last payload; `AT+GETLOG` shows recent uplinks.

### 6. Prove the reading with a known pressure

A bench check with a hand pump or a known water column is worth an hour: compare the reported current with a multimeter in series, compare the computed depth/pressure with the reference, and confirm the probe-model value in the payload matches what the server expects. For a 4–20 mA probe, 4 mA is the zero point and 20 mA is full scale (the manual's example: 12 mA means 7 on a 0–14 pH probe, 2.5 m on a 0–5 m level probe, 0.5 MPa on a 0–1 MPa transmitter).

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

PS-CB/CS uses the family's four server formats: general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`), over CoAP, UDP, MQTT or TCP. The `AT+PRO` first argument selects the transport (`1` CoAP, `2` UDP, `3` MQTT, `4` TCP) and the second selects the payload encoding (`0` HEX, `5` JSON, `1` ThingSpeak, `3` ThingsBoard). Since firmware v1.1.0 the IMSI is included in the payload; since **v1.1.2** the report-on-change feature adds `idc_alarm` and `vdc_alarm`.

For a dashboard, `Type=5` plus MQTT is the least error-prone path: one JSON document per uplink with named fields. For a bandwidth- or cost-constrained SIM, `Type=0` HEX `Type=0` with a decoder is compact. `Type=1` (ThingSpeak) carries only the field list the manual prints (`field1=idc_input … field6=interrupt_level`), so choose it only if the destination is ThingSpeak. `Type=3` is a ThingsBoard-specific envelope with `topic` and `payload` wrapping.

### What a server must do with the payload

1. Identify the device by IMEI and model byte.
2. Read `idc_input` (mA) and `vdc_input` (V) at uplink time.
3. Read the probe-model byte from the HEX payload (or the `AT+PROBE` configuration you recorded) and convert current to depth/pressure with the probe's range.
4. For JSON, parse the numbered `"1"`–`"8"` entries as `[idc, vdc, timestamp]`, not as `[pressure, temperature]`.
5. Treat `idc_alarm`/`vdc_alarm` as event flags: `NULL` = ordinary uplink, `IDC_INC`/`VDC_INC` = incremental ROC trigger, `IDC_DEC`/`VDC_DEC` = decremental ROC trigger.
6. Store battery, signal, timestamp and GPS fields; GPS is disabled by default (`AT+GPS=0`) and the latitude/longitude are then 0 and `gps_time` is the 1970 epoch.

### TLS, MQTT and CoAP

`AT+TLSMOD` selects TLS policy and the certificate flow is a separate Dragino procedure — enabling port 8883 is not the same as a trusted TLS session. MQTT needs `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`. CoAP needs `AT+URI1`=`11,"i"` and `AT+URI2`=`11,"<endpoint>"` (repeated in pairs for multiple endpoints). The manual's FAQ shows that an MQTT subscription message can carry an AT command string, which is useful but should never be enabled on a broker open to the world.

### Worked payload example and decoder logic

### General JSON (Type=5)

The manual's example (firmware v1.1.2, ROC fields present):

```
{"IMEI":"868508065605159","IMSI":"454312901015184","Model":"PS-CB","idc_input":5.970,"vdc_input":0.000,"interrupt":0,"interrupt_level":0,"battery":3.328,"signal":24,"idc_alarm":"IDC_INC","vdc_alarm":"NULL","time":"2025-07-11T08:12:42Z","latitude":0.000000,"longitude":0.000000,"gps_time":"1970-01-01T00:00:00Z","1":[4.989,0.000,"2025-07-11T08:04:43Z"],"2":[4.989,0.000,"2025-07-11T07:49:43Z"],"3":[0.000,4.993,"2025-07-11T07:34:35Z"],"4":[0.000,4.993,"2025-07-11T07:19:35Z"],"5":[0.000,4.991,"2025-07-11T07:04:35Z"],"6":[0.000,1.997,"2025-07-11T06:34:00Z"],"7":[0.000,1.100,"2025-07-10T02:19:30Z"],"8":[0.000,15.533,"2025-07-10T02:04:23Z"]}
```

`idc_input`, `vdc_input`, `interrupt`, `interrupt_level`, `battery`, `signal`, `idc_alarm`, `vdc_alarm`, `time`, `latitude`, `longitude` and `gps_time` are the values at uplink time. Entries `1`–`8` are the last eight clock-log samples (`AT+CLOCKLOG=1,65535,15,8`), each `[Idc_input, Vdc_input, Sampling time]`. Notice that in this example the two measured quantities look like they alternate between channels — one entry is `[4.989, 0.000]`, the next `[0.000, 4.993]`. That is a strong hint that the example mixes an IDC probe and a VDC probe on the two channels; it is not two readings of the same pressure. Read the manual's `AT+PROBE`/`AT+STDC` notes and your own capture before assuming which channel carries the live measurement.

### HEX (Type=0) field order

The manual's HEX example begins `f868508065605159f45431290101518446700cf216...`. Decode it as:

| Field                             | Example            | Meaning                                                                              |
| --------------------------------- | ------------------ | ------------------------------------------------------------------------------------ |
| Device ID (`f` + IMEI)            | `f868508065605159` | IMEI 868508065605159                                                                 |
| SIM (`f` + IMSI)                  | `f454312901015184` | IMSI 454312901015184                                                                 |
| Model / firmware                  | `46 70`            | Model **0x46** (the manual text says “for PS-CB-NA”), firmware `0x70` = 112 = v1.1.2 |
| Battery                           | `0c f2`            | 0x0CF2 = 3314 mV                                                                     |
| Signal                            | `16`               | 0x16 = 22 (see the manual's CSQ scale)                                               |
| Digital inputs, GPIO\_EXTI, flags | `00 00 00 00`      | IN1/IN2 levels, EXTI level, EXTI flag                                                |
| idc\_alarm / vdc\_alarm           | `00 00`            | 0 normal; 1 incremental; 2 decremental                                               |
| Probe model                       | as configured      | Meaning depends on `AT+PROBE`                                                        |
| Latitude / longitude / GPS time   | `00000000…`        | GPS disabled by default                                                              |
| 0–20 mA sample                    | e.g. `27AE`        | 10158 / 1000 = 10.158 mA                                                             |
| 0–30 V sample                     | e.g. `138E`        | 5006 / 1000 = 5.006 V                                                                |
| Timestamp                         | 4 bytes            | UNIX seconds                                                                         |

The page states the higher byte “Specify Sensor Model: 0x46 for PS-CB-NA” and the battery field “Check the battery voltage for PS-CB-NA”. This is the documentation conflict flagged throughout this guide: the PS-CB/CS pressure page's payload chapter reuses the analogue-node (PS-CB-NA) payload definition. The `idc_input`/`vdc_input` fields and probe model are the analogue-node contract; the pressure family's own conversion depends on `AT+PROBE`. Confirm with Dragino which payload contract your firmware emits before writing a decoder, and use the [PS-CB-NA guide](dragino-ps-cb-na-nb-iot-analog-sensor.md) as the authoritative description of the analogue payload.

### Probe-model meaning

`AT+PROBE=aabb` — `aa=00` water-depth mode (`bb` = probe depth in metres), `aa=01` pressure mode (`bb` = pressure-transmitter type `01`–`0C`, i.e. A–L). The server reads the model and applies the matching full-scale conversion: the manual's own examples show 4–20 mA mapping to 0–14 pH, 0–5 m water depth and 0–1 MPa pressure. Treat the probe-model byte as metadata, not as a calibrated pressure; it identifies the range, it does not remove the need for a site zero/offset check.

### AT command reference and practical configuration recipes

### AT command map (PS-CB/CS)

| Command                           | Purpose                                        | Practical note                                               |
| --------------------------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| `AT+CFG`, `AT+MODEL`, `AT+VER`    | Dump configuration and identity                | Save before and after changes                                |
| `AT+PROBE`                        | Probe model / conversion type                  | Must match the physical probe                                |
| `AT+STDC`                         | Multiple VDC/IDC samples per uplink            | `a=1` VDC, `a=2` IDC; takes effect after `ATZ`               |
| `AT+3V3T`, `AT+5VT`, `AT+12VT`    | Power-output duration                          | `0` normally open, `65535` normally closed, else ms then off |
| `AT+INTMOD`                       | External interrupt mode                        | 0 disabled/digital input, 1 both edges, 2 falling, 3 rising  |
| `AT+TDC`                          | Uplink interval (s)                            | Restore production interval after commissioning              |
| `AT+CLOCKLOG`                     | Clock-log sampling                             | `a,b,c,d` = enable, start, interval, entries                 |
| `AT+APN`, `AT+PRO`, `AT+SERVADDR` | Network and endpoint                           | Match SIM and server                                         |
| `AT+CSQTIME`, `AT+QSW`            | Search time and BG95 power                     | `QSW` toggles the modem for manual AT work                   |
| `AT+ROC`                          | Report-on-change                               | v1.1.2 modes 1/2; v1.1.3 adds mode 3 (see below)             |
| `AT+CDP`, `AT+GETLOG`, `AT+LDATA` | Cached data, uplink log, last payload          | First-line diagnostics                                       |
| `AT+TLSMOD`, `AT+DOWNTE`          | TLS policy, downlink debug                     | Turn debug off in production                                 |
| `AT+GPS`, `AT+GTDC`, `AT+GNSST`   | GNSS                                           | Off by default; costs energy                                 |
| `AT+FDR`, `AT+FDR1`, `AT+PWORD`   | Factory reset, reset except password, password | Document before resetting                                    |

### Power-output timing for an analogue probe

Before each sample the firmware enables the external sensor power, waits the configured duration (`AT+5VT`, `AT+12VT`), reads the loop, builds the payload and closes the output. The manual's tables: `AT+3V3T=0` normally open (default), `1000` = keep on for 1000 ms then off, `65535` normally closed; `AT+5VT=0` normally closed (default), `1000` = 1 s, `65535` normally open; `AT+12VT=0` normally closed, `500` = 500 ms. The matching downlink is command `0x07`: `070101F4` → `AT+3V3T=500`, `070203E8` → `AT+5VT=1000`, `070301F4` → `AT+12VT=500`.

If the probe needs more warm-up than the default, increase the output time enough to cover the sensor's settling plus the ADC conversion; do not leave the 12 V output permanently on or the 8500 mAh pack will be gone in weeks. For a 24 V / 4–20 mA food-safety probe, plan an external supply — the board's outputs are 5 V and 12 V.

### Downlinks, clock logging, alarms and report-on-change

### Downlink command set

The page documents these downlink commands for PS-CB/CS (hex, no spaces in the payload):

| Downlink                  | Equivalent                       | Purpose                                                  |
| ------------------------- | -------------------------------- | -------------------------------------------------------- |
| `06 aa bb cc`             | `AT+INTMOD`                      | 3-byte interrupt mode; `06000000` off, `06000003` rising |
| `07 pp tt tt`             | `AT+3V3T` / `AT+5VT` / `AT+12VT` | `pp` = 01/02/03 for 3V3/5V/12V, then 16-bit ms           |
| `08 aa bb`                | `AT+PROBE`                       | `080003` → water-depth 3 m; `080101` → pressure type A   |
| `AE aa bb bb cc`          | `AT+STDC`                        | `AE 01 02 58 12` → `AT+STDC=1,600,18`                    |
| `09 aa bb bb cc cc dd dd` | `AT+ROC` (v1.1.2)                | mode 0/1/2, interval, IDC μA, VDC mV                     |
| `09 03 …`                 | `AT+ROC=3,…` (v1.1.3)            | absolute-threshold alarm with direction per channel      |

### Report-on-change (ROC) — v1.1.2 and later

`AT+ROC=1,60,3000,500` checks every 60 s and sends an ROC uplink if the current changes by more than 3000 µA (3 mA) or the voltage by more than 500 mV, refreshing the comparison value only when a threshold is exceeded. Mode 2 (`AT+ROC=2,120,3000,500`) also refreshes the comparison during ordinary TDC/manual uplinks, which suits a slowly drifting process. Mode 3 (v1.1.3) changes the logic to absolute thresholds with a direction: `AT+ROC=3,60,0,3000,0,5000` alarms when IDC is **below** 3 mA or VDC is **below** 5000 mV; `AT+ROC=3,180,1,3000,1,5000` alarms when above. The alarm state appears in `idc_alarm`/`vdc_alarm` (`IDC_INC`, `IDC_DEC`, `VDC_DEC`, or `NULL`) and in the two HEX flag bytes.

ROC is a useful feature for a level alarm and a battery killer if misconfigured: an interval of 60 s with a threshold near the noise floor will turn the node into a 1-minute transmitter. Commission it with a realistic deadband, confirm the alarm clears, and log the event in the site record. Clock logging (`AT+CLOCKLOG`) is independent: it stores up to 32 records (max 100 bytes each) and the numbered JSON entries are what a server sees; `AT+CDP` reads or clears the cache.

### Downlink safety

A probe-model change or an ROC change alters what the server receives. Send one downlink, read back with a query, and wait for the next uplink to confirm both the device configuration and the server decode. Keep a known-good configuration note (or a `AT+CFG` dump) so a failed experiment can be reversed locally. Note that `AT+STDC` takes effect after `ATZ`.

### Power budget and battery-life planning

### Battery and interval

`PS-CB` is an 8500 mAh Li-SOCl₂ pack (ER26500 + SPC1520). STOP current is quoted at 10 µA at 3.3 V; the transmit pulse reaches 350 mA at 3.3 V. Those are component figures. The true service life is set by `AT+TDC`, the attach/search time (`AT+CSQTIME`), the number of failed attaches, the listen window, the ROC check rate and the temperature. A single 3 mA ROC check every 60 s and a 15-minute clock-log interval are not free.

A realistic planning method: take the mAh of the pack (about 8,500), subtract a self-discharge allowance (<1%/year at 25 °C), estimate the daily charge as (sleep current × 24 h) + (number of uplinks × charge per uplink). The manual's own AI-calculation workflow asks you to plug in the transmit current, the uplink interval, the search time and the listen time. For a rough sanity check, assume a healthy attach and a 2-hour uplink interval and expect a multi-year life; assume a weak signal, a 1-minute ROC check and a 5-minute diagnostic interval and expect months. Cold weather reduces Li-SOCl₂ capacity and increases the chance of a brown-out on transmit.

### Solar (PS-CS)

`PS-CS` uses a 3000 mAh Li-ion cell plus a solar panel. The panel must see sun, the charge path must work, and the battery must not be in protection. The manual's FAQ notes that a CS unit with no LED response may have its battery in protection mode; expose the panel to direct sunlight to reactivate it. Treat the solar chain as a monitored part of the system (panel voltage, battery voltage trend), not as an infinite battery. Shading, snow, dust and a failed charge controller are the usual causes of a CS site that “dies after a few months”.

### Duty-cycle rules that matter

* Keep the production `AT+TDC` at the longest interval the application tolerates.
* Do not leave `AT+STDC` or `AT+CLOCKLOG` in a fast diagnostic setting.
* Do not leave the 5 V/12 V outputs permanently on (`65535`) unless the probe genuinely needs it — and then re-check the budget.
* Use ROC only with a deadband larger than the sensor's noise and the process's real slew.
* For a trial, record battery voltage at each uplink for the first 24 h; a steady decline is a warning, a step change after a configuration is a clue.

### Deployment, installation and scientific placement

### Choosing the probe for the job

| Job                                              | Probe                    | Why                                              |
| ------------------------------------------------ | ------------------------ | ------------------------------------------------ |
| Pressure in a pipe or tank port                  | `Txx` thread             | Screws into a port; 0.2% FS; up to 60 MPa        |
| Tank / well / channel level                      | `Ixx` immersion          | IP68, 316 SS, custom range up to 100 m           |
| Hygienic process tank (milk, oil, paint, cement) | `Fxx` food-safety thread | 4–20 mA, 10–70 °C compensation, IP65             |
| Filter clogging / indoor air differential        | `Dxx` differential       | Pa-range sensitivity, 300% overload, indoor only |

### Installation rules from the manual

* **Thread:** order the correct thread size and install into a compatible port; use the probe hex, not the cable, to tighten; do not exceed the probe's pressure rating; support the cable so the thread carries no load.
* **Immersion:** wire the separately shipped probe as the manual shows; protect the cable (CGYPU 5×0.2 mm², operating −40…+70 °C, can be bent 15× its outer diameter at −30 °C); do not let the probe rest in sediment; vent the reference if the probe is gauge type.
* **Food-safety:** check the seal/thread compatibility with the process; respect the 10–70 °C compensated range; IP65 is not a submersible rating.
* **Differential:** indoor only; use the supplied PU tubing (8 mm OD × 5 mm ID); the manual warns that tubing connections may need warming to seat; mount so condensate drains back to the port; do not use for wet or pressurised process fluids.
* **Zero:** verify the zero at atmospheric pressure before installation where accessible; the manual warns about ice and pressure spikes damaging the diaphragm.

### Site engineering

The pressure reading is only as good as the installation. A buried or silted immersion probe reads the sediment pressure, not the water column. A thread probe on a pump discharge reads the pump's pressure ripple; a damped or averaged view may be needed. A differential sensor whose tubing is pinched or full of water reads the tubing, not the filter. Record the mounting height, probe depth, fluid density (for level calculation), local atmospheric pressure and the date of any zero adjustment.

For level, remember that pressure = ρgh: the same probe reads a different depth in salt water, milk or slurry than in clean water. If the site fluid differs from the calibration fluid, either apply a density correction on the server or ask Dragino about a range scaled for the fluid. Outdoor enclosures should have a drip loop, the antenna above the liquid, and the cable gland facing down where possible.

### Acceptance test and field checklist

### Acceptance test and field checklist

1. Confirm the order code matches the probe family, range, thread and `GE`/`1T` suffix.
2. Photograph the label, probe label and wiring before closing the enclosure.
3. Read `AT+CFG`, `AT+MODEL`, `AT+VER` and `AT+PROBE=?`; save the output.
4. Confirm the probe model is set to the physical probe and that the server uses the same mapping.
5. Compare the reported 4–20 mA current with a series multimeter at a known pressure or water column.
6. Confirm `AT+TDC`, `AT+STDC`, `AT+CLOCKLOG`, `AT+ROC` and the power-output durations are at production values.
7. Send several uplinks and decode the JSON (and at least one HEX frame) end to end.
8. Test one downlink (for example a harmless `AT+PROBE` query or an interval change) and confirm the readback.
9. Verify the SIM plan, APN, antenna, signal, and that the server sees the expected model byte.
10. Record the site location, probe depth/height, fluid, battery install date, firmware and decoder version.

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

### Particular checks for PS-CB/CS

* **The value is a small current (e.g. 4–20 mA), not a pressure.** That is expected: this family uploads the analogue reading. Set `AT+PROBE` and decode on the server; without the probe model the number is meaningless.
* **The pressure reads zero or negative at rest.** Check the loop supply, polarity, whether the probe is vented/gauge type, and the zero at atmospheric pressure. A submersible probe sitting in silt can read a false head.
* **The reading is offset by a constant.** Look for mounting height, fluid density (level), atmospheric reference or a probe zero trim. A 4–20 mA loop's 4 mA is the zero point; a mis-scaled server will add a constant offset.
* **The reading is noisy.** Check pump ripple, tubing resonance, cable routing near VFDs, and whether the probe range is much larger than the process (a 60 MPa probe on a 1 MPa line loses resolution).
* **`idc_alarm` stays `NULL`.** ROC is disabled or the change never exceeded the threshold. Query `AT+ROC=?`; remember v1.1.2 modes 1/2 are change thresholds and v1.1.3 mode 3 is absolute-threshold logic.
* **ROC alarms every interval.** The threshold is inside the noise band or the interval is too short. Raise the threshold, lengthen the interval, or switch mode.
* **No data after a probe-model change.** `AT+STDC` needs `ATZ`; some changes need a reboot. Re-query the configuration and check `AT+LDATA`.
* **An immersion probe's cable is damaged.** Replace the probe; a field splice in a wet well usually fails. Keep the cable strain-relieved and off the bottom.
* **CS unit is dead.** Check for battery protection mode (sunlight reactivation), panel shading, charge wiring and battery voltage.
* **Differential sensor drifts.** Check tubing for condensate, kinks or a loose push-fit; keep the run short and sloping to the port.

### FAQ and purchasing disambiguation

**Is PS-CB/CS a pressure transmitter or an analogue node?** It is a pressure/level family whose main unit measures the probe's analogue output. The payload section on the page reuses the PS-CB-NA analogue-node fields (`idc_input`, `vdc_input`, model `0x46`), so confirm with Dragino which payload contract your firmware emits.

**What does `AT+PROBE=0003` mean?** Water-depth mode with a 3 m probe. `0101` is pressure-transmitter mode, type A. `0000` means no probe model set.

**Why do I see both current and voltage in the JSON?** The analogue front end has a 0–20 mA input and a 0–30 V input. `AT+STDC` can sample either channel repeatedly. Read the payload and the probe wiring before assuming which channel is live.

**Can I use a 24 V food-safety probe?** The board provides 5 V and 12 V outputs; the food-safety probe is specified at 24 V DC / 4–20 mA. Plan an external supply with the seller.

**Does the immersion probe connect directly?** It is shipped separately and wired to the main unit as the manual shows. Check the wiring diagram before powering.

**Is the differential sensor for water?** No. It is specified for indoor air, with PU tubing, −100 Pa…100 kPa ranges and 300% overload.

**Which battery — CB or CS?** CB is the 8500 mAh Li-SOCl₂ pack. CS is the solar + 3000 mAh Li-ion build. CS needs a real solar installation and battery monitoring.

**Does GPS work?** It is supported but disabled by default (`AT+GPS=0`); with GPS off, latitude/longitude are 0 and `gps_time` is the 1970 epoch.

**What is the difference between PS-CB/CS and PS-CB-NA?** PS-CB-NA is the general analogue node with a 0–20 mA and 0–30 V input for third-party probes (including pH and pressure transmitters). PS-CB/CS is the pressure/level family with a Dragino-supplied probe. They share a payload-like structure on the page — check the model byte.

### Downloads, official sources and flagged documentation conflicts

### Official references

* [PS-CB/CS product manual](https://docs.dragino.com/docs/NB-IoT/flow-pressure-weight-sensors/ps-cb/) — probe types, specifications, payload types, AT commands, ROC, installation, order and FAQ.
* [PS-CB-NA analogue-sensor manual](https://docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/ps-cb-na/) — the analogue-node payload that this page's payload chapter mirrors.
* [Dragino documentation center](https://docs.dragino.com/) and [Dragino support](mailto:Support@dragino.cc).
* Retailer comparison workbook, dated 18 December 2026, for the two `PS-CB-I5/I10` lines quoted above.

### Documented conflicts and things to confirm

* **Payload/model-byte conflict:** the PS-CB/CS pressure page prints “Specify Sensor Model: 0x46 for PS-CB-NA” and documents `idc_input`/`vdc_input`, which is the analogue-node payload. Confirm which contract your firmware emits.
* **Band list conflict:** the feature line includes **B71**; the NB-IoT table lists B1–B25, B28, B66, **B70**, B85 and omits B71.
* **Supply voltage:** the PS-CB/CS page prints 2.5–3.6 V; some sibling CB pages print 2.6 V. Keep design margin.
* **Order-code confusion:** the manual's general order table uses `XX` for range/thread; the workbook only lists `PS-CB-I5`/`I10` plus NB-only `PS-*` lines. Request the exact string in writing.
* **Wiring / supply:** the food-safety probe's 24 V DC / 4–20 mA spec does not match the board's 5 V/12 V outputs — plan an external supply.
* **Packing dimensions/weight** are blank on this page; get a measured carton for freight.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [PS-CB-NA analogue sensor node](dragino-ps-cb-na-nb-iot-analog-sensor.md) · [WQS water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [SW3L flow sensor](dragino-sw3l-nb-iot-flow-sensor.md) · [SE0X quad soil transmitter](dragino-se0x-nb-iot-multi-probe-soil.md) · [SN50v3 cellular sensor node](dragino-sn50v3-nb-iot-sensor-node.md)
