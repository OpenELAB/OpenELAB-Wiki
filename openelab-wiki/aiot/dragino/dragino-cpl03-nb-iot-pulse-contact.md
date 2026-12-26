---
description: >-
  Dragino CPL03-CB NB-IoT/LTE-M pulse and dry-contact sensor guide: AT+MOD=1
  open/close status and AT+MOD=2 3-pulse mode, three inputs on PA8/PA4/PB15, 200
  Hz wet and 80 Hz dry limits, 24-bit 16,777,215
keywords:
  - Dragino CPL03-CB
  - CPL03-CB NB-IoT
  - CPL03-CB pulse sensor
  - CPL03-CB dry contact
  - CPL03-CB payload
  - AT+MOD CPL03
  - CPL03 3 pulse mode
  - CPL03-CB manual
  - CPL03-CB AT commands
  - Dragino contact sensor
  - CPL03-CB price
  - CPL03-CB datasheet
  - NB-IoT pulse counter
  - LTE-M contact sensor
  - CPL03-CB timeout alarm
  - CPL03-CB battery
  - CPL03-CB downlink
  - CPL03-CB wiring
  - 0x50 CPL03
---

# Dragino CPL03-CB NB-IoT/LTE-M Pulse and Dry-Contact Sensor: Setup and Payload

{% hint style="info" %}
**The CPL03-CB is a battery-powered NB-IoT/LTE-M dry-contact and pulse counter in an IP67 enclosure.** It has two working personalities: a real-time open/close status monitor (`AT+MOD=1`) with a timeout alarm, and a three-channel pulse counter (`AT+MOD=2`) for water, gas or energy meters. **Read the mode numbering carefully: the payload description calls the open/close mode “work mode 0” and the pulse mode “work mode 1”, while the commands that switch between them are `AT+MOD=1` and `AT+MOD=2`.** The model byte is `0x50`, the pack is an 8500 mAh Li-SOCl₂ cell, and the eight clock-log slots hold the last eight samples. There is no LoRaWAN here.
{% endhint %}

### What the Dragino CPL03-CB NB-IoT Pulse and Dry-Contact Sensor are — and what they are not

The **Dragino CPL03-CB NB-IoT Pulse and Dry-Contact Sensor** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

![CPL03-CB NB-IoT pulse and dry-contact sensor](https://docs.dragino.com/assets/images/image-20231012084342-1-9c80d0397f4516efc1e80f70856f45f7.png)

_Product view: the CPL03-CB combines a BG95-NGFF cellular radio, an 8500 mAh Li-SOCl2 pack and an IP67 enclosure with a six-wire contact cable._

### Order codes, variants and what is in the box

The cellular part number is **`CPL03-CB-XX`**, where `XX` is the commercial variant. The manual lists exactly two:

| Suffix | Meaning         | SIM                                       | Default server                                        |
| ------ | --------------- | ----------------------------------------- | ----------------------------------------------------- |
| `GE`   | General version | Not included                              | None — you configure APN, server address and protocol |
| `1T`   | 1NCE bundle     | 1NCE SIM, 10 years, 500 MB, pre-installed | Pre-pointed at ThingsEye                              |

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing                                     | Workbook SKU     | Antratek ex-VAT | Antratek incl. VAT | Notes                              |
| ------------------------------------------- | ---------------- | --------------: | -----------------: | ---------------------------------- |
| Dragino CPL03-CB pulse / dry-contact sensor | `CPL03-CB-GE`    |          €59.95 |             €71.34 | BG95-NGFF, no SIM                  |
| Dragino CPL03-CB with SIM card              | `CPL03-CB-1T`    |          €79.95 |             €95.14 | 1NCE SIM + ThingsEye preconfigured |
| Dragino CPL03-NB NB-IoT pulse sensor        | `CPL03-NB-GE`    |          €49.95 |             €59.44 | BC660K-GL, NB-IoT only; EXP €45.70 |
| Dragino CPL03-NS solar NB-IoT pulse sensor  | `CPL03-NS-GE`    |          €54.95 |             €65.39 | Solar panel + Li-ion build         |
| Dragino CPL03-LB LoRaWAN pulse sensor       | `CPL03-LB-EU868` |          €44.95 |             €53.49 | LoRaWAN, not cellular; EXP €41.10  |

Three things follow from that table. First, the **`-CB` and `-NB` parts are not the same radio**: the `-CB` uses the Quectel BG95-NGFF (NB-IoT plus LTE-M/Cat-M1) and the `-NB` uses the BC660K-GL (NB-IoT only) at a lower price. Second, the **`-NS` is a solar build** with a rechargeable cell, not a bigger primary battery. Third, the **`-LB` is a LoRaWAN device** on the same sensor hardware — none of the AT commands, payload bytes or server settings in this guide apply to it.

### What is in the carton

* `CPL03-CB` pulse/contact sensor × 1 (battery fitted).
* External antenna × 1.
* The multi-conductor dry-contact cable described in the manual's FAQ §6.6 (six wires at the field end, four landed at the terminal block).

Device size is **13.0 × 5 × 4.5 cm**, device weight **150 g**; package **14.0 × 8 × 5 cm**, **180 g** per piece. The packing list does not state a cable length, a mounting bracket or a SIM ejector tool: confirm the supplied cable length with Dragino or the retailer before designing a panel that assumes a particular lead.

### Model naming on the payload

The device reports `"Model": "CPL03-CB"` in JSON and a **model byte of `0x50`** in HEX. If you order an `-NB` unit, expect the NB-only firmware to report its own model designation; do not hard-code `0x50` in a shared decoder without confirming which build emitted the frame.

### Specifications, radio variants and supply design

### Measurement and electrical capability

| Parameter                              | Value                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------- |
| Supply voltage                         | 2.6 – 3.6 V DC                                                                  |
| Operating temperature                  | −40 … +85 °C                                                                    |
| Dry-contact inputs                     | 3 independent channels: PA8 (Port 1), PA4 (Port 2), PB15 (Port 3)               |
| Wet contact, max recommended frequency | 200 Hz                                                                          |
| Dry contact, max recommended frequency | 80 Hz                                                                           |
| Counter width                          | 24 bit, `0x000000` – `0xFFFFFF` = 16,777,215                                    |
| Counter behaviour at full scale        | Resets to 1 (the count rolls over)                                              |
| Count mode                             | `0` accumulative since factory (default); `1` reset after each uplink           |
| Working modes                          | `AT+MOD=1` real-time open/close status; `AT+MOD=2` three-channel pulse counting |
| Enclosure                              | IP67, weatherproof                                                              |
| Configuration                          | BLE 5.1 (recommended) or UART TTL                                               |
| Firmware update                        | OTA over BLE or UART                                                            |
| Location                               | GNSS supported, off by default                                                  |

### Radio

The `-CB` build carries a **Quectel BG95-NGFF**. Its feature line advertises NB-IoT on B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B28/B66/B71/B85 and LTE-M (Cat-M1) on B1/B2/B3/B4/B5/B8/B12/B13/B18/B19/B20/B25/B26/B27/B28/B66/B85. The detailed NB-IoT table in §1.3 then prints B1, B2, B3, B4, B5, B8, B12, B13, **B17**, B18, B19, B20, B25, B28, B66, **B70**, B85 — it adds B17 and B70, and it omits **B71** that the feature line quotes. This is the same inconsistency that appears on other `-CB` datasheets. Treat the feature line as marketing and the operator's band list as the authority: check that your carrier's NB-IoT or LTE-M band appears in _both_ the table and the feature line before committing a fleet.

### Battery and power

The pack is an **ER26500-type Li-SOCl₂** cell, **8500 mAh**, not rechargeable, with self-discharge **<1 %/year at 25 °C**, maximum continuous current **130 mA** and maximum boost current **2 A for 1 second**. Dragino quotes **STOP mode 10 µA at 3.3 V** and **transmit 350 mA at 3.3 V**.

Those figures describe a device that sleeps almost all the time. They do not describe a service life by themselves: the interval in `AT+TDC` (default 7200 s = 2 hours), the number of attach attempts, the listen window set by `AT+RXDL`, how often a door moves, and whether a timeout alarm repeats all draw from the same pack. The battery-life chapter below turns those into an arithmetic estimate.

### What this device is not

It is not a LoRaWAN node: there is no DEVEUI, AppEUI, AppKey, FPort or gateway. It is not a 4–20 mA analogue input, a thermistor logger or a water meter in a box. It counts **contact closures and pulses**; the physical meter, reed switch, float switch or hall-effect sensor is supplied by the installer. It is also not a mains-powered logger — there is no mains input on the two-wire terminal block.

### Hardware, controls, SIM and enclosure

### Board, controls, jumper and SIM

The board carries the BG95 module, the host MCU, the terminal block, the SIM holder and the programming/configuration interfaces. The elements the manual documents are:

* **JP2** — power-on jumper. The device is powered when this jumper is fitted. Remove it for storage or to fully isolate the board.
* **SW1 (BOOT MODE)** — `ISP` is the firmware-upgrade position: the application does not run, the LED does not work. `Flash` is the normal run position. Leave it in `Flash` after any maintenance, or the node will sit silent and look dead.
* **Reset button** — reboots the MCU without erasing configuration.
* **Nano-SIM slot** — the notch orientation is printed in the manual. A reversed SIM can seat and still never attach.
* **UART pads** — TX/RX/GND for a USB-TTL adapter at the documented baud rate; the alternative to BLE configuration.

### ACT button and LEDs

| Action    | Behaviour                                                                                                                                                                              |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ACT 1–3 s | Sends an uplink if the node is already attached; blue LED blinks once; BLE becomes connectable                                                                                         |
| ACT > 3 s | Activates the device: green LED fast-blinks 5×, OTA window for 12 s, then attaches to NB-IoT/Cat-M1; blue LED blinks once when powered on; blue LED solid for 3 s once signal is found |
| ACT × 5   | Deactivates: red LED solid for 5 s, then deep sleep                                                                                                                                    |

**Deep sleep** means no network registration at all — it is the shipping and storage state. **Working mode** means the node attaches, sends, listens briefly and then idles at deep-sleep current between sampling, transmit and receive windows; it stays registered, so pressing ACT 1–3 s produces an uplink without a full re-attach. BLE is switched on only after an ACT-triggered uplink, after an activation or reset, or at power-on, and it shuts itself off after **60 seconds** without a connection.

### Terminal block and the six-wire cable

The FAQ explains a detail that confuses almost everyone who opens the box: the field cable has **six wires** but only **four** are landed at the device terminal block. The three dry-contact channels are:

| Channel              | Pulse wire | Common / VDD wire |
| -------------------- | ---------- | ----------------- |
| Pulse Input 1 (PA8)  | White      | Black             |
| Pulse Input 2 (PA4)  | Red        | Yellow            |
| Pulse Input 3 (PB15) | Green      | Orange            |

At the device end the yellow and orange wires are soldered to the black wire internally, because three separate VDD wires would not fit the small screw terminals. So the terminal block needs **one** VDD connection (black) and the three pulse wires; at the field end you still get six individual wires and can wire three contacts without a junction box. When you meter the cable with a continuity tester, expect yellow–black and orange–black to read short: that is by design, not a fault.

![Six-wire field cable and the four-wire terminal block](https://docs.dragino.com/assets/images/1773211750120-271-e81f5eeaf8eb6a1461fd001d0cfe2a85.png)

_Field side: white to PA8, red to PA4, green to PB15, with black, yellow and orange all serving as VDD._

### Input conditioning: dry contact, wet contact and NPN

The device is designed for **dry contacts** — a volt-free reed switch, float switch, pushbutton or relay contact wired between the **VDD** pin and the pulse input pin. The manual's dry-contact diagram shows exactly that two-wire connection for each channel.

A **wet contact** (a powered pulse output from a meter) is possible but requires different wiring: connect the wet contact's **GND to the CPL03-CB GND** and its pulse output to the pulse pin, and the pulse output voltage **must be below 3.6 V**. Do not apply 5 V, 12 V or 24 V PLC signalling directly to PA8/PA4/PB15 — those pins are 3.3 V logic on a battery-powered MCU, and a 24 V pulse will damage the input.

The manual also includes a worked **NPN open-collector** example using PA8, with a connection diagram and a screenshot showing the count incrementing as pulses arrive. An NPN sensor sinks current to 0 V, so it replaces the dry contact rather than the VDD feed: the input is triggered by the pull-down, and the S0/NPN supply's negative rail must be common with the node's GND.

![NPN open-collector sensor wired to PA8](https://docs.dragino.com/assets/images/b9c096f5-8f55-412d-a13b-8f52a4bbbe7b-7ba5e83fc17570ac37fe7bfdeede873b.png)

_Worked NPN example from the manual: PA8 is the pulse input and the count increments as the sensor pulls the pin low._

![Wiring for real-time open/close status mode (AT+MOD=1)](https://docs.dragino.com/assets/images/image-20230810113214-2-1e81e579b7e057e05f78a6b3702f91f7.png)

_Open/close mode uses a single dry contact on PA8 with the VDD wire; the node reports level, count and last duration._

![Wiring for the three-channel pulse counting mode (AT+MOD=2)](https://docs.dragino.com/assets/images/image-20230810114416-3-b10102f72e3467ae070251bd7424b1a0.png)

_Pulse mode wires up to three dry contacts to PA8, PA4 and PB15, each with its own edge setting and 24-bit counter._

### Edge selection and debouncing

Because a contact can be wired either to close on "open" or to close on "close", each port has an independent edge selector in pulse mode: `AT+TTRMOD1` (PA8), `AT+TTRMOD2` (PA4) and `AT+TTRMOD3` (PB15), where `0` = falling edge (the default: count from closed to open) and `1` = rising edge (count from open to closed). In open/close status mode the same direction choice is what defines `trigger mode` in the payload.

There is no user-facing debounce setting on the page. That matters when the input is a mechanical reed switch on a fast meter or a wet output with ringing: the quoted limits are **80 Hz for dry contacts and 200 Hz for wet contacts**, so keep pulses at or below those rates and keep the cable short and screened if the environment is electrically noisy.

### Commissioning: SIM, power, network attach and AT setup

### 1. Fit the SIM and antenna

Open the enclosure in a dry, static-safe place. Seat the nano-SIM in the printed orientation, connect the external antenna, and close the lid with the gasket seated. Power the board by fitting JP2 (or by fitting the battery connector on the revision you have). Do not transmit without the antenna connected.

### 2. Wake the board and enter the AT window

Press ACT for more than 3 s. The green LED fast-blinks five times, the node opens a 12 s OTA window, then starts attaching. Within the first minute, open the BLE configuration app (or a UART terminal at the documented baud rate), connect, and enter the **six-digit serial access password printed on the box label** (`AT+PIN=xxxxxx`). Every command needs a line break — `\r\n` — at the end; a silent terminal after a valid password is nearly always a missing newline. The default password is on the label; change it with `AT+PWORD=xxxxxx` and record the new one.

![Serial access password printed on the box label](https://docs.dragino.com/assets/images/image-20250226165815-1-d3c2886eabf20e0364d03ab409bca4ef.png)

_The six-digit serial access password is printed on the box as AT+PIN=xxxxxx; the same label identifies the model and the IMEI._

### 3. Read back the factory state

Send `AT`, `AT?`, `AT+CFG`, `AT+MODEL`, `AT+VER`, `AT+TDC`, `AT+PRO`, `AT+SERVADDR`, `AT+GETLOG`. Photograph or save the output. Do not change anything until you have that baseline, because `AT+CFG` is the only record of what the node was doing when it arrived.

### 4. Choose the working mode before you wire the sensor

This is the step that decides what the payload means:

* **`AT+MOD=1`** — _real-time open/close status_ (default). One channel (PA8) is treated as a door/contact: the payload carries the current level, a running open count, the last open or close duration, a timeout-alarm bit and — if you enable clock logging — the last eight samples.
* **`AT+MOD=2`** — _three-channel pulse counting_. PA8, PA4 and PB15 each count independently, each with its own edge setting and its own 24-bit counter.

The downlink equivalents are `0x02 01` and `0x02 02`. Note the documentation's own numbering clash: the payload field description says _work mode 0 = real-time open/close status, work mode 1 = 3 pulse mode_, while the AT command that selects them is `AT+MOD=1` or `AT+MOD=2`. Decode the **JSON `work mode` field** as 0/1 per the field list, and send the **command** as 1/2. Test with one uplink before any server-side rule depends on it.

### 5. Configure counting behaviour

* **Edge:** `AT+TTRMOD1=0|1` for PA8 (and `2`, `3` for the other ports in pulse mode). `0` counts close→open, `1` counts open→close.
* **Count mode:** `AT+COUNTMOD=0` accumulates since factory; `AT+COUNTMOD=1` resets the counter after every uplink. A utility meter that must never lose a pulse wants `0`; a "pulses in the last interval" dashboard wants `1`.
* **Set a starting value:** `AT+SETCNT=1,aa` (and `=2,aa`, `=3,aa` in pulse mode) writes the current counter, for example when you replace a broken unit and want continuity with the old meter reading. Values are decimal in the AT form; the downlink forms are `0x21 xx xx xx xx`, `0x22 …`, `0x23 …`.
* **Clear:** `AT+CLRC` clears the open count and the last open duration in open/close mode; downlink `0xA1 00` clears all three counters in pulse mode.
* **Calculate flag:** `AT+CALCFLAG=0..7` — a user-defined tag the server can use to select a pulse factor (for example metres 1–50 with 1 L/pulse flagged 1, meters 51–100 with 1.5 L/pulse flagged 2).

### 6. Set the reporting interval and point the node at your server

`AT+TDC=7200` sets the periodic uplink to 2 hours (the factory default); `AT+TDC=43200` sets 12 hours. Then choose the transport and payload: `AT+PRO=3,5` for MQTT JSON (the most common choice), `AT+PRO=1,5` for CoAP JSON, `AT+PRO=2,5` for UDP JSON, `AT+PRO=4,5` for TCP JSON, or swap the second number to `0` for the compact HEX payload. Set `AT+SERVADDR` and the MQTT fields (`AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`). Full server walk-throughs for Node-Red, DataCake, Tago.IO, ThingSpeak and ThingsBoard are linked from the manual's server chapter.

### 7. Trigger one uplink and read the raw frame

Press ACT for 1–3 s to force an uplink, then read `AT+LDATA` for the last payload. Decode it against the tables below and confirm the numbers make sense: battery around 3.1–3.6 V, signal in the 0–31 range, `count time` incrementing when you touch the two contact wires together. Only then walk away.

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

![CPL03-CB network structure](https://docs.dragino.com/assets/images/image-20240622095839-1-9bb87b8dae2751f9a18e5f2e6f06c879.jpeg)

_The sensor talks to an NB-IoT/LTE-M base station and the operator core forwards the payload to your server over CoAP, UDP, MQTT or TCP; no LoRaWAN gateway is involved._

### The four payload types

`AT+PRO=<transport>,<payload>` picks both the transport and the encoding in one command:

| Payload      | `AT+PRO` second value | Shape                                                        | Typical consumer                              |
| ------------ | --------------------- | ------------------------------------------------------------ | --------------------------------------------- |
| General JSON | `5`                   | Flat JSON object with sample history                         | Custom ingestion, Node-Red, Tago.IO, DataCake |
| HEX          | `0`                   | Compact binary, model byte `0x50`                            | Firmware decoders, on-prem collectors         |
| ThingSpeak   | `1`                   | Eight `fieldN=` pairs                                        | ThingSpeak channel                            |
| ThingsBoard  | `3`                   | JSON wrapped in a `topic`/`payload` envelope, topic `002_CB` | ThingsBoard                                   |

| Transport | `AT+PRO` first value |
| --------- | -------------------- |
| CoAP      | `1`                  |
| UDP       | `2`                  |
| MQTT      | `3`                  |
| TCP       | `4`                  |

So `AT+PRO=3,5` is MQTT with general JSON, `AT+PRO=1,0` is CoAP with HEX, `AT+PRO=2,5` is UDP with JSON. TLS is separate: `AT+TLSMOD=0,0` disables it; `AT+TLSMOD=1,0` enables TLS without authentication; `1,1` performs server authentication; `1,2` performs server and client authentication.

### General JSON (Type=5), open/close mode

```json
{
  "IMEI": "868508065628110", "IMSI": "460240210507481",
  "Model": "CPL03-CB", "work mode": 1, "count_mode": 0,
  "tdc send flag": 1, "trigger mode": 0, "alarm": 0,
  "pa8 level status": 0, "count time": 0, "door duration": 0,
  "battery": 3.17, "signal": 24, "time": "2024-12-09T06:43:26Z",
  "latitude": 0.000000, "longitude": 0.000000, "gps_time": "1970-01-01T00:00:00Z",
  "1": [0, 0, 0, 0, 0, 4, 542, "2024-12-09T06:09:17Z"],
  "2": [0, 0, 0, 0, 0, 4, 542, "2024-12-09T05:54:17Z"]
}
```

The scalar fields are the values **at uplink time**. The numbered keys `1`–`8` are the last eight clock-log samples — each an array of `[count_mode, tdc send flag, trigger mode, alarm, pa8 level status, count time, door duration, sampling time]`. Entry `1` above says: count mode 0, TDC-send flag 0 (i.e. a non-scheduled packet), trigger mode 0, no alarm, PA8 low, 4 counts, last duration 542 seconds, at 06:09:17Z.

Field meanings:

| Field                                 | Meaning                                                                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `work mode`                           | 0 = real-time open/close status, 1 = 3-pulse mode (per the field list)                                                        |
| `count_mode`                          | 0 = total opens since factory; 1 = total opens since the last uplink                                                          |
| `tdc send flag`                       | 1 = this packet was sent on the normal `AT+TDC` schedule; 0 = sent off-schedule (event, alarm or manual)                      |
| `trigger mode`                        | 0 = count on close→open, last duration is the open time; 1 = count on open→close, last duration is the closed time            |
| `alarm`                               | Timeout-alarm bit, see `AT+TTRIG`                                                                                             |
| `pa8 level status`                    | 0 = PA8 low, 1 = PA8 high — the instantaneous contact state                                                                   |
| `count time`                          | Total count, 24-bit range `0x000000`–`0xFFFFFF` (max 16,777,215)                                                              |
| `door duration`                       | Last open duration (seconds) when `AT+TTRMOD1=0`, or last closed duration when `AT+TTRMOD1=1`                                 |
| `battery`                             | Pack voltage in volts, e.g. 3.17                                                                                              |
| `signal`                              | NB-IoT/Cat-M1 signal indicator: 0 = −113 dBm or less, 1 = −111 dBm, 2…30 = −109…−53 dBm, 31 = −51 dBm or better, 99 = unknown |
| `time`                                | UTC uplink timestamp                                                                                                          |
| `latitude` / `longitude` / `gps_time` | GNSS fix; `0.000000` and the 1970 epoch mean GPS is off                                                                       |

### General JSON (Type=5), three-pulse mode

```json
{
  "IMEI": "868508065628110", "IMSI": "460240210507481",
  "Model": "CPL03-CB", "work mode": 2, "calc flag": 0,
  "count_mode": 0, "tdc send flag": 1,
  "count time1": 10, "count time2": 20, "count time3": 30,
  "battery": 3.17, "signal": 26, "time": "2024-12-09T07:17:05Z",
  "latitude": 0.000000, "longitude": 0.000000, "gps_time": "1970-01-01T00:00:00Z",
  "1": [0, 0, 10, 20, 30, "2024-12-09T07:17:05Z"]
}
```

Here `count time1/2/3` are the three port counters (PA8, PA4, PB15) and each history entry is `[calc flag, count_mode, count time1, count time2, count time3, sampling time]`. `calc flag` is the 3-bit user tag from `AT+CALCFLAG`. The maximum count per port is again 16,777,215; exceeding it resets that port to 1.

### HEX payload (Type=0)

The HEX frame begins with the 15-digit IMEI, the 15-digit IMSI, a version word (`0x50` model byte in the high byte, firmware version in the low byte — `0x64` = 100 = v1.0.0, `0x6e` = 110 = v1.1.0), a two-byte battery voltage in millivolts, a one-byte signal indicator, a one-byte PA8 status word, then the 4-byte timestamp and the sample records.

The PA8 status byte is a bit-field, and its definition differs by mode:

* **Open/close mode:** `(count_mode << 5) | (tdc_send_flag << 4) | (0 << 3) | (trigger_mode << 2) | (alarm << 1) | level`
* **Three-pulse mode:** `(count_mode << 5) | (tdc_send_flag << 4) | (1 << 3) | calculate_flag`

The manual's own sample frames show a `0x506e` status byte in one three-pulse example and a `0x5064` status byte in an open/close example, so do not assume the low nibble alone tells you the mode without checking the `work mode` byte that follows. Decode `(status >> 3) & 1` as the mode discriminator if your firmware follows the formula above, and verify against a known frame before shipping a decoder.

### ThingSpeak and ThingsBoard

`Type=1` maps open/close mode to `field1=work mode`, `field2=count mode`, `field3=tdc send flag`, `field4=trigger mode`, `field5=alarm`, `field6=pa8 level status`, `field7=count time`, `field8=door duration`. In pulse mode it maps `field1=work mode`, `field2=calc flag`, `field3=count mode`, `field4=tdc send flag`, `field5=count time1`, `field6=count time2`, `field7=count time3`, `field8=battery` — note that battery moves into `field8` and the time series you would want (the counts) shares the channel with a voltage field, which makes the ThingSpeak channel awkward for dashboards.

`Type=3` wraps the same JSON as a ThingsBoard telemetry envelope with `"topic": "002_CB"` in both modes; the payload object inside carries the same keys as the general JSON.

### Worked payload example and decoder logic

![HEX payload example for open/close mode (AT+MOD=1)](https://docs.dragino.com/assets/images/image-20241226085423-1-b2085034668b922867fc4af96faae318.png)

_An MQTT capture of the general HEX frame with the open/close status byte; the same frame is decoded byte by byte in the table below._

### Worked HEX example: open/close mode

A frame captured from the manual (v1.1.0, three-pulse example) is:

```
f868508065628110 f460240210507481 506e 0c96 1a 18 00000a00001400001e 675698a6 ...
```

Read it left to right:

| Bytes                          | Field               | Value                                                                            |
| ------------------------------ | ------------------- | -------------------------------------------------------------------------------- |
| `f868508065628110`             | IMEI as BCD         | 868508065628110                                                                  |
| `f460240210507481`             | IMSI as BCD         | 460240210507481                                                                  |
| `50`                           | model byte          | 0x50 = CPL03-CB                                                                  |
| `6e`                           | firmware byte       | 110 → v1.1.0                                                                     |
| `0c96`                         | battery             | 0x0C96 = 3222 mV                                                                 |
| `1a`                           | signal              | 26 (−53 dBm or better)                                                           |
| `18`                           | PA8 status          | mode bit 1 → three-pulse mode, `calculate_flag` 0, count mode 0, TDC-send flag 1 |
| `00000a` / `000014` / `00001e` | port 1/2/3 counters | 10, 20, 30                                                                       |
| `675698a6`                     | timestamp           | 1733728422 → 2024-12-09T07:13:42Z                                                |

The open/close example uses the same layout except that the status byte is followed by the count and the last duration rather than three counters. A worked sanity check for the arithmetic: a battery word of `0x0c9a` is 3226 mV; `0x15` as a signal byte is 21, which the manual's scale maps to about −61 dBm; a timestamp of `0x650abc40` is 1695202368, i.e. 2023-09-20T09:32:48Z.

![HEX payload example for the three-pulse mode (AT+MOD=2)](https://docs.dragino.com/assets/images/image-20241226085551-1-decfc8b4afd1072d547b83d4fe939297.png)

_The three-pulse frame carries IMEI, IMSI, model and firmware bytes, battery, signal, the PA8 status word, three 4-byte counters and the timestamp._

### Decoder logic you can actually ship

1. Parse the text payload into a dict; do not index by position, because Dragino firmware adds keys over time.
2. Take `work mode` from the scalar fields; log `count time`, `door duration`, `alarm`, `pa8 level status` as the live state.
3. Iterate keys `"1"` … `"8"`; each is a sample with its own sampling timestamp. The scalar block repeats the most recent state and should not be double-counted.
4. Treat `count time` as a monotonic counter only when `count_mode` is 0. If the node is configured with `AT+COUNTMOD=1`, the value is per-interval and `count_mode` in the payload is the flag that tells you so — a dashboard that sums per-interval counts must detect the counter reset (a smaller value than the previous uplink) rather than assume a wrap at 16,777,215.
5. Convert counts to engineering units with the meter's pulse factor, and use `calc flag` when a fleet mixes factors. Four pulses per litre with `calc flag` 1 is 0.25 L per count; do the arithmetic server-side and store both raw count and litres.
6. Compute the duty state from `pa8 level status` and the `trigger mode` together: the same PA8 level means "closed" under one edge setting and "open" under the other.

### Clock logging and the eight slots

`AT+CLOCKLOG=a,b,c,d` turns the node into a small logger:

* `a` — 1 enables, 0 disables.
* `b` — first-sample offset in seconds (0–3599); **65535** means "start after the node has attached and sent its first packet".
* `c` — sampling interval in minutes (0–255).
* `d` — entries to upload per TDC (max 32).

Example: `AT+CLOCKLOG=1,65535,1,5` records one sample per minute after the first uplink and uploads the last five records with each TDC. The downlink form is `0x08` plus five bytes, e.g. `08 01 FFFF 0F 08` for a 15-minute interval with 8 entries, or `08 01 04B0 0F 08` for a 1200-second offset. To disable clock logging the manual states `AT+CLOCKLOG=1,65535,0,0`. The clock-log command also requires the node to have synchronised its time from the network first; if the server time has not been synchronised, the setting only takes effect after a node reset.

Memory is finite: `AT+CDP` shows the cached records (up to 32 groups, each up to 100 bytes) and can clear them. `AT+NOUD` controls how many cached records are uploaded per packet. If you enable clock logging on a slow TDC (say 12 hours) with a 1-minute interval and 32 entries, you will record far more than you upload and the buffer will wrap — choose `c` and `d` to match the interval: `d × c` should be close to `AT+TDC` in minutes.

### AT command reference and practical configuration recipes

### General commands

| Command              | Purpose                                                           |
| -------------------- | ----------------------------------------------------------------- |
| `AT`                 | Attention / confirm the terminal is alive                         |
| `AT?`                | Short help                                                        |
| `ATZ`                | MCU reset                                                         |
| `AT+CFG`             | Print all configuration                                           |
| `AT+TDC`             | Application data transmission interval, seconds                   |
| `AT+DEUI`            | Get or set the device ID (a Dragino-namespace field, not LoRaWAN) |
| `AT+5VT`             | Extend the time the 5 V output stays on                           |
| `AT+PRO`             | Choose protocol and payload type                                  |
| `AT+RXDL`            | Extend the send/receive window, milliseconds                      |
| `AT+DNSCFG`          | Get or set the DNS server (firmware v1.1.1 and later)             |
| `AT+GETSENSORVALUE`  | Return the current sensor measurement                             |
| `AT+NOUD`            | Get or set the number of cached records to upload                 |
| `AT+CDP`             | Read or clear cached data                                         |
| `AT+SERVADDR`        | Server address and port                                           |
| `AT+LDATA`           | Get the last upload data                                          |
| `AT+FDR` / `AT+FDR1` | Factory reset, or factory reset keeping passwords                 |
| `AT+PWORD`           | Set the serial access password                                    |

### MQTT management

`AT+CLIENT` (client ID), `AT+UNAME` (username), `AT+PWD` (password), `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS` (QoS 0–2). A minimal MQTT configuration sequence is: `AT+PRO=3,5`, `AT+SERVADDR=<host>,<port>`, `AT+CLIENT=<id>`, `AT+UNAME=<user>`, `AT+PWD=<pass>`, `AT+PUBTOPIC=<topic>`, `AT+SUBTOPIC=<topic>`, `AT+MQOS=0`. Re-read with `AT+CFG`; a wrong password or topic is indistinguishable from a radio fault when you only look at the dashboard.

### Mode and counting commands

| Command                                  | Range / values                                 | Effect                                          |
| ---------------------------------------- | ---------------------------------------------- | ----------------------------------------------- |
| `AT+MOD=1`                               | Real-time open/close status                    | Default working mode                            |
| `AT+MOD=2`                               | 3 × pulse counting                             | PA8, PA4, PB15 count independently              |
| `AT+TTRMOD1`, `AT+TTRMOD2`, `AT+TTRMOD3` | 0 falling (default), 1 rising                  | Edge select for PA8, PA4, PB15                  |
| `AT+CALCFLAG`                            | 0–7                                            | Server-side pulse-factor tag (pulse mode only)  |
| `AT+SETCNT`                              | `AT+SETCNT=1,aa`, `=2,aa`, `=3,aa`             | Write the current counter                       |
| `AT+COUNTMOD`                            | 0 accumulative (default), 1 reset after uplink | Counter behaviour                               |
| `AT+CLRC`                                | —                                              | Clear open count and last open duration         |
| `AT+DISALARM`                            | 0 / 1                                          | Enable or disable event (status-change) uplinks |
| `AT+TTRIG`                               | `AT+TTRIG=keep_status,keep_time`               | Timeout alarm (open/close mode only)            |
| `AT+TTRALARM`                            | minutes                                        | Repeat period for a persistent timeout alarm    |

### Timeout alarm in detail

`AT+TTRIG=1,30` means: monitor the _keep status_ 1 (close→open), and if the contact stays in that state for more than 30 seconds, send an uplink with the alarm bit set. `AT+TTRIG=0,0` is the factory default and disables the feature. `AT+TTRIG=0,30` would instead alarm on "closed for more than 30 s", which is what a door-left-open-plus-door-left-closed sensor would use to report a jammed or forgotten state. `AT+TTRALARM=60` repeats the alarm every 60 minutes while the condition persists; `AT+TTRALARM=0` disables the repeat. Both only take effect while `AT+MOD=1`.

### Network, GNSS and housekeeping

| Command               | Notes                                                                   |
| --------------------- | ----------------------------------------------------------------------- |
| `AT+TLSMOD=a,b`       | 0,0 disabled; 1,0 no auth; 1,1 server auth; 1,2 server + client auth    |
| `AT+GNSST`            | GNSS fix timeout in seconds (e.g. 30)                                   |
| `AT+GPS`              | 0 off, 1 on                                                             |
| `AT+GTDC`             | GPS positioning interval in hours                                       |
| `AT+CSQTIME`          | Network search time in minutes                                          |
| `AT+IPTYPE`           | 1 IPv4, 2 IPv6                                                          |
| `AT+IOTMOD`           | 0 = eMTC, 1 = NB-IoT, 2 = eMTC and NB-IoT                               |
| `AT+URI1` … `AT+URI8` | CoAP endpoint, e.g. `AT+URI1=11,"i"` and `AT+URI2=11,"<endpoint-uuid>"` |
| `AT+QSW`              | Power the BG95 module on (first call) or off (second call)              |
| `AT+GETLOG`           | Uplink log query                                                        |

### A configuration that is known to work

```
AT+CFG                       // read baseline
AT+MOD=2                     // three-pulse counting
AT+TTRMOD1=0                 // PA8 counts close->open
AT+COUNTMOD=0                // accumulate since factory
AT+CALCFLAG=1                // 1 L per pulse meter
AT+SETCNT=1,0                // zero the port-1 counter
AT+TDC=3600                  // hourly uplink
AT+TLSMOD=0,0                // plain MQTT for a first test
AT+PRO=3,5                   // MQTT, JSON
AT+SERVADDR=broker.example.com,1883
AT+CLIENT=cpl03-001
AT+UNAME=site_user
AT+PWD=site_password
AT+PUBTOPIC=site/cpl03/001
AT+MQOS=0
AT+CFG
AT+LDATA                     // read the last frame after an ACT-triggered uplink
```

Swap `AT+PRO=3,5` for `AT+PRO=1,5` (CoAP) if your platform prefers CoAP; the payload is the same JSON. If the broker requires TLS, add `AT+TLSMOD=1,1` before the first publish and use the TLS port.

### Downlinks, clock logging, alarms and report-on-change

### Downlink command map

Every downlink starts with a command code followed by a fixed-length argument. Lengths are positional, so a truncated downlink either fails silently or sets an unintended value — build downlinks with a helper that enforces the exact byte count.

| Code                 | Bytes after code | Equivalent AT command | Example                                        |
| -------------------- | ---------------- | --------------------- | ---------------------------------------------- |
| `0x01`               | 3                | `AT+TDC=`             | `01 00 A8 C0` → 43200 s (12 h)                 |
| `0x02`               | 1                | `AT+MOD=`             | `02 01` (status), `02 02` (pulse)              |
| `0x03`               | 3                | `AT+RXDL=`            | `03 00 03 E8` → 1000 ms                        |
| `0x04`               | —                | `ATZ`                 | `04 FF`                                        |
| `0x05`               | 3                | `AT+5VT=`             | `05 00 07 D0` → 2000 ms                        |
| `0x07`               | 1                | `AT+MQOS=`            | `07 01` → QoS 1                                |
| `0x08`               | 5                | `AT+CLOCKLOG=`        | `08 01 FFFF 0F 08`                             |
| `0x09`               | 2                | `AT+TLSMOD=`          | `09 01 02`                                     |
| `0x0A`               | 1                | `AT+TTRALARM=`        | `0A 3C` → 60 min                               |
| `0x0B`               | 1                | `AT+DISALARM=`        | `0B 00` → event uplinks on                     |
| `0x0C`               | 1                | `AT+TTRMOD1=`         | `0C 00`                                        |
| `0x0D`               | 1                | `AT+TTRMOD2=`         | `0D 01`                                        |
| `0x0E`               | 1                | `AT+TTRMOD3=`         | `0E 00`                                        |
| `0x0F`               | 8                | `AT+TTRIG=`           | `0F 00 00 00 01 00 00 00 1E` → `AT+TTRIG=1,30` |
| `0x10`               | 2                | `AT+GNSST=`           | `10 00 1E` → 30 s                              |
| `0x11`               | 1                | `AT+GPS=`             | `11 01` → GPS on                               |
| `0x12`               | 3                | `AT+GTDC=`            | `12 00 00 18` → 24 h                           |
| `0x13`               | 1                | `AT+CSQTIME=`         | `13 0A` → 10 min                               |
| `0x21`/`0x22`/`0x23` | 4                | `AT+SETCNT=1/2/3,aa`  | `21 00 00 00 0A`                               |
| `0xA1`               | 1                | `AT+CLRC` (clear)     | `A1 00`                                        |
| `0xA2`               | 1                | `AT+COUNTMOD=`        | `A2 00`                                        |
| `0xA3`               | 1                | `AT+CALCFLAG=`        | `A3 02`                                        |

The `0x0F` timeout form is worth spelling out: the command code is followed by **8 bytes**, each parameter padded to four bytes. `AT+TTRIG=1,30` is `0F 00 00 00 01 00 00 00 1E` — a 4-byte big-endian `1` then a 4-byte big-endian `30` (`0x1E`). Sending only two bytes after `0x0F` is the most common downlink mistake with this device.

### How to test a downlink end to end

1. Confirm the node is listening: after each uplink it opens a receive window whose length is `AT+RXDL` (plus the network's own paging delay). A downlink sent seconds after a TDC uplink is far more likely to arrive than one sent at a random time.
2. Send a harmless change first (e.g. `07 01` to set MQTT QoS 1 or a TDC change) and watch for a new uplink.
3. Read `AT+CFG` after the next uplink to confirm the parameter changed. The uplink itself does not acknowledge the downlink in the JSON payload; the configuration readback is your acknowledgement.
4. Only then send a destructive command such as `A1 00` (clear counts).

Firmware v1.1.0 added a downlink debugging mode (§3.24) and v1.1.1 added DNS configuration (§3.25); if a downlink is accepted but the parameter does not change, check the firmware byte in the HEX frame first.

### Power budget and battery-life planning

### The arithmetic

The datasheet numbers describe the pack, not the schedule. To estimate service life, count the charge drawn per uplink cycle:

* **Sleep / idle:** the stop current is quoted at **10 µA**, i.e. 87.6 mAh per year, before any uplink.
* **Transmit:** the module draws up to a **350 mA pulse** at 3.3 V; the exact energy per uplink depends on the payload size, the radio band, the link budget and the number of retransmissions. A single short NB-IoT transmission is typically tens of milliseconds at that current, repeated if the network asks for retransmission.
* **Attach:** a cold attach after a battery change or a long outage is seconds to minutes of searching and signalling — one of the largest single drains you will ever see, and the reason a device that "works fine on the bench" can lose a chunk of pack on its first week in a poor-coverage site.
* **Receive window:** `AT+RXDL` (default on the order of a couple of seconds of paging) after each uplink.
* **Event uplinks:** every contact change in `AT+DISALARM=0` mode generates a packet in addition to the TDC uplink. A door that opens 30 times a day turns a 12-hour TDC into 60 uplinks a day.
* **Timeout alarm:** `AT+TTRALARM` repeats until the state clears, on top of the event uplinks.

A practical estimate: take the measured per-uplink charge from a bench run (or assume 0.05–0.15 mAh per uplink for a short NB-IoT frame on a healthy cell), multiply by the number of uplinks per day, add the 10 µA baseline, and divide 8500 mAh by the daily total. At **one uplink per 2 h** (12 up) a day and 0.1 mAh per uplink you draw about 1.2 mAh/day plus 0.24 mAh/day of sleep, i.e. roughly 0.17 % of the pack per day — years of service. At **30 event uplinks a day** on top, the same cell gives a very different number. If a projection matters to a customer, put the device in its real installation with the real TDC and read the battery voltage in the JSON payload over several weeks; the voltage curve on 3.0–3.6 V is the only measurement that includes your local coverage.

### Battery voltage as a health signal

The payload reports battery volts (e.g. `3.17`), and the HEX frame reports millivolts (`0x0c96` = 3222 mV). The Li-SOCl₂ chemistry has a flat discharge curve and a rising internal resistance with age: voltage sags during a transmit pulse. A node reporting 3.5 V at rest but dropping to 2.9 V during transmit in one specific location is telling you about RF conditions, not about the cell. Log both the payload voltage and the time since the last "cold" reading, and alert on sustained decline.

### When you outgrow the primary cell

If the duty cycle is genuinely high — busy door, fast meter, one-minute clock logging — the 8500 mAh pack is the wrong tool. Options are the `-NS` solar build (a rechargeable Li-ion pack plus panel, needing a real solar installation and battery monitoring), an external supply, or a mains-powered industrial logger. Do not add a solar panel to a Li-SOCl₂ unit: it is not rechargeable.

### Deployment, installation and scientific placement

### Where the sensor goes, and what it is allowed to see

The CPL03-CB itself is an IP67 electronics enclosure; the sensing element is whatever contact you wire to it. That means installation quality is decided almost entirely by the **contact** and the **cable**:

* **Reed switch on a utility meter:** mount the reed switch in the meter's designated position; keep the cable run short, screened if the meter is near mains switchgear, and stay under 80 Hz dry-contact rate. Read the meter's pulse factor (litres or kWh per pulse) from its nameplate and record it in the site file — it becomes `calc flag` or the server-side multiplier.
* **Door / gate contact:** use a sealed magnetic reed or a roller contact; wire it between VDD (black, with yellow/orange already bonded) and PA8 (white) for channel 1. Set `AT+TTRMOD1` so that "open" is the counted event, then use `AT+TTRIG=1,<minutes×60>` for a door-left-open alarm.
* **Float switch or sump pump:** channel 1 or 2, edge set to count pump starts rather than level. Remember the 24-bit counter and the accumulative mode — a pump cycling 200 times a day still takes decades to reach 16.7 million.
* **NPN open-collector output:** follow the manual's NPN diagram with PA8, common the grounds, and verify the logic is inverting (the pin is pulled low when the sensor is active).
* **Wet contact:** only with the manual's GND-referenced wiring and a pulse amplitude **below 3.6 V**. If your meter outputs 12 V or 24 V, add an optocoupler or a relay in the panel; do not "just try it".

### Enclosure placement and radio

The aerial is external and connected by a short coax pigtail, so mount the antenna side up with the antenna clear of metal enclosures and at least a few centimetres from the cable gland and the contact cable. Do not mount the node flat against a steel door without a spacer: that detunes the antenna and the link budget falls exactly where you need it. Use the signal indicator in the payload (0–31, 99 = unknown) as your acceptance metric, not the LED.

For outdoor use, keep the lid gasket clean and seated, point the cable gland downward, and add a drip loop. IP67 protects against immersion for a short time but is not a warrant for a permanently submerged junction — put any splice in a gel-filled or potted joint.

### GNSS

GPS is available but disabled by default: `AT+GPS=0` means latitude and longitude are `0.000000` and `gps_time` is the 1970 epoch. If you enable it (`AT+GPS=1`), set the fix window (`AT+GNSST=30`) and the positioning interval (`AT+GTDC=24`). GNSS on a battery device is expensive — a cold fix is many seconds of receiver on-time — so enable it only for mobile assets or for a one-off site survey, never for a fixed door sensor.

### Series: same sensor, different radio

If the site already has a LoRaWAN gateway with good coverage, the `-LB` (EU868) sibling uses the same contact hardware and costs less. If the operator has NB-IoT but no LTE-M, the `-NB` is cheaper. If the site is off-grid and the duty cycle is high, the `-NS` solar build is the right order code. The commissioning and payload chapters on this page are for the `-CB` only.

### Acceptance test and field checklist

### Bench acceptance before it leaves the workshop

1. **Identity:** confirm the label model (`CPL03-CB`), firmware from `AT+VER` and the firmware byte in a test frame. Record the IMEI and IMSI. Check the order code suffix against what was ordered (GE vs 1T).
2. **Terminal continuity:** with the cable unplugged, confirm the six-wire harness maps white→PA8, red→PA4, green→PB15, black→VDD and that yellow and orange are bonded to black at the device end. A short between a pulse wire and VDD with no contact closed means a pinched cable.
3. **Mode and edge:** set `AT+MOD`, `AT+TTRMODn`, `AT+COUNTMOD` for the site. Read `AT+CFG` back.
4. **Count test:** short channel 1 between white and black ten times; confirm the count advances by exactly ten and that the edge direction counts the transition you expect. Repeat for channels 2 and 3 in pulse mode.
5. **Alarm test:** in `AT+MOD=1`, set `AT+TTRIG=1,10`, hold PA8 in the "keep" state for 11 seconds, and confirm an uplink arrives with `alarm: 1`. Clear it with `AT+TTRIG=0,0` afterwards if the site does not want it.
6. **Downlink test:** send one harmless downlink (for example `0A 00`) and confirm it is accepted by reading `AT+CFG`.
7. **Battery soak:** note `battery` voltage; let the node run for a day at the production TDC and compare. A pack that drops more than a few tens of millivolts at rest in a day is suspect.
8. **Server decode:** feed one JSON frame and one HEX frame through the decoder; check units, the alarm bit, the eight history entries and the timestamp.

### Field acceptance at handover

* Signal indicator ≥ 15 (about −83 dBm) for a stable install; anything below 10 should be re-sited or re-antenned before you accept it.
* First TDC uplink arrives within one interval of activation; `tdc send flag` is 1.
* A manual ACT 1–3 s uplink arrives.
* The reported contact state matches the physical contact in both directions.
* The count reported by the server matches the meter face after a known volume.
* Battery voltage is within the range you measured on the bench.
* For a `1T` unit, confirm the device appears in ThingsEye with the right sensor type.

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

### Particular checks for CPL03-CB

* **No LED when pressing ACT.** On the `-CS`/solar variant this is usually the Li-ion protection state — put the panel in direct sunlight to wake the pack. On the `-CB` check JP2 is fitted and the battery connector is seated, then measure the pack.
* **The node never attaches.** Confirm a nano-SIM in the right orientation; confirm the SIM is an NB-IoT/LTE-M data plan (a handset SIM may attach nowhere); confirm the APN; confirm the antenna; confirm the band appears in the operator's list **and** in the device's table. Use `AT+CSQTIME` to lengthen the search if the site is marginal.
* **Signal reads 99.** 99 means "not known or not detectable" — the modem is not registered. It is not a dBm value; do not average it.
* **`AT+` commands do nothing.** Check the line ending, the baud rate, and whether the six-digit password has been entered. After a firmware reflash confirm SW1 is back in `Flash`.
* **Counts are doubled.** The contact bounces, or the input is picking up a wet-contact edge it was not meant to see. Re-check the edge setting (`AT+TTRMODn`) and the debounce reality of the reed switch; a slow mechanical contact on a fast pulse train is the usual culprit.
* **Counter wrapped unexpectedly.** It reached 16,777,215 and reset to 1. If the meter has a high pulse rate, switch to `AT+COUNTMOD=1` or record the raw count and handle the wrap server-side.
* **The JSON history entries are zeros.** Clock logging is not enabled, or `AT+CLOCKLOG` was set before the node had a network time. Set `AT+CLOCKLOG=1,65535,<interval>,<count>` and reset the node if the time was not synchronised.
* **Alarm never fires.** Remember `AT+TTRIG` only works with `AT+MOD=1`, the "keep status" bit must match the state you are monitoring (1 = close→open, 0 = open→close), and the timeout is in seconds while `AT+TTRALARM` is in minutes.
* **`AT+DISALARM=1` and no event uplinks.** That is the point of the command: `1` restricts the node to TDC-only packets. Set `0` to restore event packets, and re-check the battery budget because you just increased the uplink count.
* **Six wires, four terminals.** By design — see the wiring section. Yellow and orange are internally bonded to black. Do not cut the yellow/orange wires and expect a change in behaviour.
* **Wet contact works on the bench and dies in the field.** The wet contact output is above 3.6 V or not ground-referenced to the node. Add isolation.
* **Downlink is not applied.** Confirm the byte length (especially the 8-byte `0x0F` form), confirm the node was listening, and confirm the parameter with `AT+CFG` rather than assuming the payload acknowledges it.
* **`AT+QSW` leaves the node silent.** `AT+QSW` powers the BG95 module off on the second call. Send it once more or reset the node.

### FAQ and purchasing disambiguation

**What is the difference between CPL03-CB and CPL03-NB?** The `-CB` uses the Quectel BG95-NGFF with NB-IoT and LTE-M (Cat-M1); the `-NB` uses the BC660K-GL and is NB-IoT only. The `-NB` is cheaper; the `-CB` is the safer choice where the carrier's LTE-M coverage matters.

**What is the difference between CPL03-CB and CPL03-LB?** The `-LB` is the LoRaWAN version of the same sensor (EU868). It needs a LoRaWAN gateway and The Things Stack or equivalent. None of the AT commands or payloads on this page apply to it.

**How many contacts can it count?** Three dry-contact inputs (PA8, PA4, PB15) in three-pulse mode; one logical door/contact plus counts in open/close status mode.

**What is the maximum count?** `0xFFFFFF` = 16,777,215 per channel. Past that the counter resets to 1. If you need a higher figure, reset after each uplink (`AT+COUNTMOD=1`) or accumulate server-side.

**What pulse rate can it read?** 80 Hz for dry contacts and 200 Hz for wet contacts, per the recommended maxima.

**Can I connect a 24 V meter output directly?** No. Wet contacts must have a pulse output below 3.6 V and share the node's ground. Use an optocoupler or relay for higher voltages.

**Why does my JSON say "work mode": 1 when I set `AT+MOD=2`?** Because the payload's field description numbers the modes differently from the command: the field list documents 0 = real-time open/close and 1 = 3-pulse mode, while the command uses 1 and 2. Decode the field per that list and set the command per §3.4.

**How do I get a door-left-open alarm?** `AT+MOD=1`, then `AT+TTRIG=1,<seconds>` (status 1 = close→open), optionally `AT+TTRALARM=<minutes>` to repeat. Downlink `0F 00 00 00 01 00 00 00 1E` for 30 s.

**Can it report location?** Yes, GNSS is supported but off by default (`AT+GPS=0`); with GPS off latitude/longitude are 0 and `gps_time` is the 1970 epoch.

**Does the 1T version need any configuration?** It ships with a 1NCE SIM and is pre-pointed at ThingsEye; you select the sensor type and activate it. You still need to check the band and signal in your country.

**What is the difference between `AT+CLRC` and `AT+SETCNT`?** `AT+CLRC` clears the open count and the last duration in open/close mode and the counters via downlink `A1 00`. `AT+SETCNT` writes an arbitrary starting value per port.

**Can I power a sensor from the node?** There is a `AT+5VT` extended 5 V control in the command set and a VDD pin next to the inputs, but for a dry contact you should not need to: the contact is volt-free and the node supplies the wetting voltage itself.

**What is the default uplink interval?** 2 hours (`AT+TDC=7200`), plus any event packets enabled by `AT+DISALARM=0`.

### Downloads, official sources and flagged documentation conflicts

### Official references

* [CPL03-CB product manual](https://docs.dragino.com/docs/NB-IoT/door-water-leak-contact-sensors/cpl03-cb/) — introduction, specifications, payload types, AT command set, clock logging, FAQ, order and packing.
* [Dragino documentation center](https://docs.dragino.com/) — sibling `-NB`, `-NS`, `-LB` manuals and the firmware changelog.
* [Dragino support](mailto:Support@dragino.cc) — Monday to Friday, 09:00–18:00 GMT+8.
* Retailer comparison workbook dated 18 December 2026 for the five order lines quoted in the table above.

### Documented conflicts and things to confirm

* **Mode numbering:** the payload field list numbers work modes 0 (open/close) and 1 (3-pulse); the AT command and downlink use `1` and `2`. Confirm what your firmware version emits before writing decoder branches.
* **Model-byte / version-byte mismatch in samples:** one three-pulse sample shows status `0x506e` and one open/close sample shows `0x5064`; the formula prints `(1<<3)` for pulse mode and `0<<3` for status mode. Verify against a captured frame.
* **Band list:** the feature line quotes B71; the §1.3 NB-IoT table lists B17 and B70 instead and omits B71. Confirm the operator band.
* **Clock-log disable value:** the manual states `AT+CLOCKLOG=1,65535,0,0` disables logging, i.e. `a=1` with a zero interval. Check that this is the behaviour your firmware shows rather than a typo for `a=0`.
* **Cable length and contents:** the packing list names only the node and antenna although the FAQ describes the six-wire contact cable; confirm the supplied lead length.
* **Retailer pricing** is a snapshot of 18 December 2026 and excludes the `-CB` solar and 1T bundles in some shops; re-quote before ordering.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [WQS water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [SW3L flow sensor](dragino-sw3l-nb-iot-flow-sensor.md) · [SN50v3 cellular sensor node](dragino-sn50v3-nb-iot-sensor-node.md) · [RS485 cellular converter](dragino-rs485-nb-iot-converter.md) · [S31-CB temperature and humidity node](dragino-s31-cb-nb-iot-temperature-humidity.md)
