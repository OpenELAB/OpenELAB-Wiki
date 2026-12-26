---
description: >-
  Dragino RS485-CB/CS NB-IoT/LTE-M RS485 Modbus and UART converter guide:
  interfaces, IP66 enclosure, BG95-NGFF modem, CB battery and CS solar supplies,
  order codes and M12/M16 glands, sensor wiring, AT
keywords:
  - Dragino RS485-CB
  - RS485-CB Modbus
  - RS485-CS NB-IoT
  - RS485 cellular converter
  - RS485-CB payload
  - RS485-CB AT commands
  - AT+COMMAND RS485
  - AT+MBFUN
  - Dragino RS485 datasheet
  - RS485-CB manual
  - NB-IoT Modbus bridge
  - BG95-NGFF RS485
  - RS485-CB HEX
  - RS485-CB battery
  - RS485-CB MQTT
  - RS485 sensor node
  - RS485-CB order code
---

# Dragino RS485-CB/CS NB-IoT Modbus and UART Converter: Setup and Payload

{% hint style="info" %}
**RS485-CB/CS is a cellular sensor node that polls an external RS485/Modbus, UART, I²C or one-wire device and uploads the reply.** It is a general-purpose bridge, not a complete instrument: the sensor, its power and its protocol are supplied by you. The 8500 mAh Li-SOCl₂ CB and solar-plus-3000-mAh CS models have multiple serial/power outputs, up to 15 stored command slots and an IP66 enclosure. **The page names RS485-CB while also documenting CS and a CB2 listing in the workbook; confirm the exact order suffix and connector hole size. There is no LoRaWAN port here.**
{% endhint %}

### What the Dragino RS485-CB/CS NB-IoT Modbus and UART Converter are — and what they are not

The **Dragino RS485-CB/CS NB-IoT Modbus and UART Converter** is a Dragino NB-IoT/LTE-M field device in the current `-CB` cellular family. It is built for autonomous telemetry rather than for bench-style continuous streaming: the radio wakes, samples or polls its sensor path, sends one payload to a configured endpoint, listens briefly for a downlink, and then sleeps. The product page's own network diagram is the right mental model — the instrument does not need a LoRaWAN gateway, a local LoRa concentrator or The Things Stack. It needs mains-free power, a suitable nano-SIM data plan, an antenna in coverage, and an endpoint that understands the selected payload type.

**What it is not.** It is not a LoRaWAN end device, so DEVEUI, AppEUI, AppKey, OTAA, FPort, TTN registration and ChirpStack channel plans do not apply. It is not a Wi-Fi logger and it does not expose a permanent web server. `AT+DEUI` is compatible with Dragino's general command namespace and is not the same concept as a LoRaWAN DevEUI. It is also not a consumer phone hotspot: Dragino's manuals call for an NB-IoT or LTE-M data SIM, and a handset SIM can attach poorly or not at all. A `-CB` part uses the Quectel BG95-NGFF; the lower-cost `-NB` sibling uses the BC660K-GL and is NB-IoT only. The workbook and shop may list both, so read the last two letters of the order code before comparing band support.

**The operational promise.** With a good antenna and an operator-approved SIM, the device reports its sensor values, supply voltage, radio signal indicator and UTC timestamp. Most `-CB` pages use the same four server formats — general JSON (`Type=5`), compact HEX (`Type=0`), ThingSpeak (`Type=1`) and ThingsBoard (`Type=3`) — over CoAP, UDP, MQTT or TCP. That gives a small installation a straightforward path to a dashboard or an ingestion service, provided the decoder is written against the exact model and firmware. It does not make the payload self-describing: a JSON key such as `Tur` or `idc_input` still has units and a scaling rule that the server must apply.

**The engineering promise is conditional.** Dragino quotes an 8500 mAh Li-SOCl₂ pack, a 10 µA stop mode and a 350 mA transmit pulse. Those are component-level figures, not a guaranteed service life. The real interval is set by `AT+TDC`, the time spent searching for a network, the number of failed attaches, the listen window, the ambient temperature, and any alarm or report-on-change traffic. The pack is not rechargeable. A `-CS`/`-NS` solar version substitutes a rechargeable Li-ion battery and needs an adequate solar panel, MPPT controller, battery and cabinet at the site. The manual's own warning that weather sensors stop when the solar chain fails is the correct design assumption: treat the solar chain as a monitored part of the system, not as an infinite battery.

**Why the distinctions matter commercially.** An NB-IoT-only module is appropriate where the local operator has a robust NB-IoT footprint and the project wants the lower part cost. A BG95 `-CB` part adds LTE-M (Cat M1), which can roam or fall back differently and is often the safer choice where the deployment country or carrier is uncertain. Neither variant is a universal cellular modem: confirm the country, operator, band, SIM form factor, APN, roaming policy and server protocol before ordering a batch. The retailer workbook is a purchasing clue, not a regulatory guarantee.

### Models, order codes, box contents and retailer snapshot

### Order codes, variants and what is in the box

The official order pattern is **`RS485-CB-XX`** with optional **`YY`** connector-hole size (`M12` or `M16`), and the page also documents the **RS485-CS** solar variant. `XX` is `GE` (general, no SIM or server configuration) or `1T` (1NCE 10-year, 500 MB SIM pre-configured for ThingsEye). The workbook's **RS485-CB2** line is a different listing/product revision; do not assume it is identical to the CB/CS described here. The packing list is one RS485-CB node and one external antenna. The enclosure has a configurable gland opening for the sensor cable; the order code's M12/M16 choice matters for a pre-made cable or gland.

![RS485-CB cellular converter](https://docs.dragino.com/assets/images/image-20231008143931-2-f7b3a7acd44d268cf45deb0f7f707973.png)

_The RS485-CB is a bridge between a fieldbus sensor and an NB-IoT/LTE-M server; it is not itself a sensing element._

![RS485-CB board, SIM holder and terminals](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_The main board carries the cellular modem, MCU, sensor terminals, power outputs and the antenna connector._

### Retailer comparison snapshot (workbook dated 18 December 2026)

| Listing                                                         | Workbook SKU      | Antratek ex-VAT | Antratek incl. VAT | Notes                                                   |
| --------------------------------------------------------------- | ----------------- | --------------: | -----------------: | ------------------------------------------------------- |
| Dragino RS485-CB – RS485-Modbus/UART to NB-IoT/LTE-M Converter  | `RS485-CB-GE-M12` |          €64.95 |             €77.29 | Single listing; M12 gland                               |
| Dragino RS485-CB2 – RS485-Modbus/UART to NB-IoT/LTE-M Converter | —                 |          €74.95 |             €89.19 | Different workbook line; confirm exact product revision |

The workbook's `CB2` price is higher and its SKU is not populated. Ask the seller which PCB revision and which antenna/gland bundle is supplied before comparing. A CS solar version often appears as a separate order line because it includes a solar charging path and Li-ion battery. The `1T` version adds a SIM and ThingsEye pre-configuration; the SIM plan and server subscription are not free accessories.

### Specifications, radio variants and supply design

### Interfaces and electrical capability

The converter exposes **one RS485 interface**, **one UART interface** (3.3 V / 5 V logic), **one interrupt/digital input**, **one I²C interface**, **one one-wire interface**, a controllable battery output and a controllable **+5 V** output. The RS485 port is intended for Modbus RTU or other serial sensors; the UART is for a TTL serial device. The page's specification also gives the enclosure as **IP66** and the radio as **Quectel BG95-NGFF**. The unit can store up to **15 command slots** (`AT+COMMAND1` … `AT+COMMANDF`) and can cut or search sensor responses with `AT+DATACUT` and `AT+SEARCH`.

The sensor is not included. You must provide its baud rate, data bits/parity/stop bits, request frame, response length, checksum rule and supply voltage. A Modbus device needs a correct slave address and function code; a UART device needs a command and terminator. Dragino's `AT+CFGDEV` and `AT+MBFUN` helpers simplify some of this, but they do not turn an unknown proprietary protocol into Modbus. If the sensor needs 12 V or mains power, use a separately rated supply; do not assume the board's +5 V output can power it.

### Power and radio

The CB build uses an **8500 mAh Li-SOCl₂** battery, with **10 µA** stop-mode current and **350 mA** transmit current; the CS build uses a **solar panel plus 3000 mAh Li-ion** battery. The manual's supply range is printed in the family's cellular pages; confirm the exact revision's voltage before connecting an external supply. The BG95 is NB-IoT/LTE-M, not LoRaWAN. Band support must be checked against the carrier and the exact module; do not assume every CB feature line applies to every order revision. The page's battery table and order suffix variants have changed across revisions, so record the label, `AT+MODEL` and `AT+VER` for the fleet.

The +5 V output duration is configurable with the family's `+5V` command. A sensor that needs a long warm-up or a high inrush current may require a larger external supply. Keep sensor power and signal grounds clean; a long RS485 cable with no termination or ground reference can produce replies that look like “no sensor” even when the converter is working.

### Hardware, controls, SIM and enclosure

Open the enclosure only with the power removed. Fit the aerial, SIM and sensor cable before the first network test. The RS485 terminals are A/B (and signal ground where required); verify the sensor's A/B polarity and use twisted pair for a long run. The UART pins are logic-level, not RS232 voltage; do not connect a DB9 RS232 port directly. The interrupt input is for a dry contact or logic signal within the board's ratings; do not apply mains or an inductive spike without isolation. The I²C and one-wire ports need the sensor's pull-ups and cable-length limits, and the +5 V output is a supply rail, not a data line.

![RS485-CB sensor terminal and power output detail](https://docs.dragino.com/assets/images/RS485W-45c99dbde93a3e8173c3325199aec460.jpeg)

_The connector and gland size must match the sensor cable; the order code selects an M12 or M16 hole._

![RS485-CB installed in an enclosure](https://docs.dragino.com/assets/images/image-20240731113834-1-f23a288357411e58b765d9e47b5e1097.png)

_Use a drip loop and strain relief; keep the antenna outside a metal cabinet._

The ACT button wakes the unit for an uplink and BLE configuration; a long press activates/OTA as described in the family guide. `SW1` selects normal `Flash` execution versus `ISP` firmware mode; `JP2` powers the board. The reset button reboots but does not erase the SIM or command slots. A sensor connected after activation may need a reactivation/scan before the unit sees it; check the FAQ and your firmware revision. Keep the serial PIN and a local USB/BLE recovery path. The IP66 rating is conditional on the lid, cable gland and blanking plugs being correctly seated.

### Commissioning: SIM, power, network attach and AT setup

Commission the bridge in two independent halves: prove the sensor link locally, then prove the cellular/uplink path. First connect the sensor to a laptop USB-RS485 adapter or a known serial tool and capture the exact request/response bytes. Record baud, parity, slave address, register map, byte order and scaling. Then enter those values into the converter's command slots. Do not debug a Modbus mapping and an APN at the same time; two unknowns make a field fault ambiguous.

Use the page's serial access workflow: connect by USB/UART or BLE, enter the six-character PIN from the label, and send commands with line breaks. Dump `AT+CFG`, `AT+MODEL` and the firmware version. Store commands in the numbered slots, configure the polling interval and timeout, and read back the slots. If a sensor does not respond, the manual describes a fill policy: `AT+MOD=1` fills the returned data with `FF` bytes and `AT+MOD=2` fills with `00` bytes. That is a diagnostic aid, not a substitute for an error flag — record which fill mode is active so a server does not interpret dummy bytes as a measurement. The page also documents interrupt modes 0–3; choose the mode that matches your input wiring.

For the radio side, configure the APN and RAT, set the server address and protocol, send a controlled uplink and read `AT+LDATA`. A useful first test is a fixed command-slot reply that you can decode by hand. Once that works, add the real conversion/scaling rule. Then shorten the interval, capture at least three frames, and restore the production interval. If the sensor is a polled Modbus device, check the response timeout and inter-command delay; a slow sensor can return stale data or a timeout if the converter is too impatient.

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

The converter supports the family's CoAP, UDP, MQTT and TCP transports with HEX (`Type=0`) and general JSON (`Type=5`) payloads. The distinctive part is that the sensor reply is carried as a **Payload string** rather than as named sensor fields. In the manual's JSON example the top-level keys include `Model:"RS485-CB"`, `Payload`, `interrupt`, `interrupt_level`, `battery`, `signal`, `time`, `latitude`, `longitude`, `gps_time` and numbered `"1"`–`"8"` entries. Each numbered entry is a two-element array of **(payload string, sampling timestamp)**, not a moisture value. Your application must parse that inner string according to the sensor's own protocol.

This design is powerful but easy to mis-integrate. Decide whether the converter sends the raw sensor frame or a transformed/cut frame. `AT+DATACUT` can strip a header/trailer; `AT+SEARCH` can locate a marker; the command slot can include a length/checksum. If the server stores only the decoded result and discards the raw `Payload`, you lose the ability to audit a corrupt frame. Store both the raw payload string and the decoded engineering value. A Modbus “register” is not automatically a temperature; it needs the slave's scale and signedness. A UART reply may be ASCII or binary, and an ASCII string may look like valid hex to a careless parser.

TLS, MQTT authentication and CoAP URI options use the family's documented command set. For a broker, configure the client ID, username/password, publish/subscribe topics and QoS and test with a known message. Do not expose a raw Modbus register to the internet without authentication/authorisation at the broker. The page's downlink debugging mode is useful for validating a remote command; keep it off in production.

### Worked payload example and decoder logic

### General JSON Type 5

The manual's RS485-CB JSON example has this shape (ellipses are illustrative; the live unit returns the actual identifiers):

```json
{"IMEI":"8685...","IMSI":"4602...","Model":"RS485-CB",
 "Payload":"0108b0","interrupt":0,"interrupt_level":0,
 "battery":3.265,"signal":27,"time":"2025-01-13T00:57:00Z",
 "latitude":0.000000,"longitude":0.000000,
 "gps_time":"1970-01-01T00:00:00Z",
 "1":["0108b5","2025-01-11T09:55:58Z"],
 "2":["0108b8","2025-01-11T09:40:58Z"]}
```

`Payload` is the current sensor transaction encoded as a hexadecimal string. The numbered entries are clock-log snapshots. The example's `0108b0` must be interpreted with the command slot and sensor protocol that produced it; it is not a Dragino sensor value on its own. For a Modbus RTU response, strip the slave address/function/byte-count/checksum if your decoder expects only data; for an ASCII sensor, convert the bytes using the sensor's character set. Record whether the converter's `DATACUT` setting has already removed a prefix.

### HEX Type 0 and model byte

The RS485-CB HEX example uses model byte **0x60** (the low byte is firmware version; the example's `0x6f` corresponds to 1.1.1 in the manual). The frame carries IMEI, IMSI, model/firmware, battery, signal, interrupt/GPIO state and the payload string/records. Because the payload length depends on the external sensor, the frame does not have the fixed 49-byte shape of a DS18B20 node. Parse the fixed header first, then use the length/marker fields and the selected command to locate the sensor bytes. Validate the CRC/checksum of the external protocol after extraction; the cellular transport has its own error detection, but it does not validate the sensor's reply.

A worked test: if the command slot is a Modbus read and the raw payload is `0108b0`, first identify whether `01` is the slave address and `08` the function code. If the sensor manual says register 0x0001 is a signed temperature ×10, decode only after you know the byte order and whether the device returns a word or a byte count. If the converter is set to fill `FF` or `00` on timeout, reject the filled pattern as a failed poll unless the sensor's real data can legitimately equal it. This is why the `AT+MOD` fill mode belongs in the site record.

For a cloud dashboard, display the sensor value and a “transaction valid” indicator. A payload that is 2 bytes shorter than expected, has a bad checksum, or is all-FF should generate a poll-failure alert, not a spike. Preserve the timestamp of the poll and the timestamp of the device uplink separately if the sensor itself carries time.

### AT command reference and practical configuration recipes

### Command-slot workflow

| Command                           | Function                        | Note                                           |
| --------------------------------- | ------------------------------- | ---------------------------------------------- |
| `AT+COMMAND1` … `AT+COMMANDF`     | Store up to 15 polling commands | One slot per transaction; document the mapping |
| `AT+DATACUTx`                     | Cut header/trailer from a reply | Match the sensor's protocol                    |
| `AT+SEARCHx`                      | Search for a marker/length      | Useful for variable replies                    |
| `AT+CFGDEV`                       | Configure the external device   | Check exact options in your firmware           |
| `AT+MBFUN`                        | Modbus helper                   | Still verify slave address/register map        |
| `AT+MOD`                          | Timeout fill (`FF` or `00`)     | Make the server reject filled data             |
| `AT+TDC`                          | Poll/uplink interval            | Account for sensor response time               |
| `AT+APN`, `AT+PRO`, `AT+SERVADDR` | Cellular setup                  | Use the approved SIM APN                       |
| `AT+LDATA`, `AT+GETLOG`           | Last frame/log                  | First diagnostic                               |
| `AT+CLOCKLOG`                     | History depth                   | Match JSON decoder                             |
| `AT+TLSMOD`, `AT+DOWNTE`          | Security/debug                  | Use documented certificate flow                |

A reliable commissioning script prints the command slots back, performs one poll, and shows the raw `Payload` and the CRC result. Do not paste a production password into a wiki or a shared shell history. If the external sensor has an addressable bus, scan one address at a time and record collisions. If it needs a warm-up current above the board's +5 V limit, use an external supply and a clean common reference. Before changing a command slot remotely, confirm the sensor's protocol is stable and that a bad slot cannot lock out the local recovery path.

### Downlinks, clock logging, alarms and report-on-change

The family's downlink mechanism can change the interval, receive window, reset state, output power, clock logging, alarms, GNSS and debug modes. For RS485, the most important downlink risk is changing a command slot or the sensor power mode while a poll is in flight. Test each change on a bench unit with a real sensor, then send it to one field unit and compare two consecutive frames. A server should keep the previous command-slot set and a rollback path; a serial console or BLE connection is the recovery route if a remote slot is wrong.

`AT+CLOCKLOG` stores historical payloads alongside the live reading. The JSON example's `"1"`–`"8"` entries contain both the payload string and its sample time. Keep them as raw strings; if the sensor reply is variable-length, do not assume every entry has the same string length. A downlink that changes the sensor type or command slot should update the decoder's version and the dashboard's unit labels at the same time. If the device's `tdc send flag` distinguishes a scheduled uplink from an interrupt/change uplink, show that flag to the operator rather than treating an extra frame as a duplicate. Turn downlink debug off after the test.

### Power budget and battery-life planning

The CB battery is **8500 mAh Li-SOCl₂**; the CS version is **solar + 3000 mAh Li-ion**. The base radio figures are **10 µA** stop and **350 mA** transmit. A polled RS485 sensor adds its own supply current, sensor warm-up time and the converter's listening/processing energy. The single biggest external-load risk is leaving the +5 V output on continuously or wiring a sensor whose idle current exceeds the converter's budget. Use `AT+5VT`/the documented power-output duration so the sensor is powered only around the poll if the sensor permits it.

Calculate three cases: normal poll, sensor timeout, and weak-signal attach. A timeout that repeats every interval can cost nearly as much as a good sample, and a sensor that holds the bus low can fail the poll every time. Measure the sensor's current with its own supply; do not infer it from a datasheet's “typical” number. For solar CS sites, include the sensor supply in the panel/battery sizing, not just the BG95. A 3.3 V/2.6 V supply rail is not a 5 V sensor supply; check the actual terminal labels and the order revision.

If a site uses a long RS485 cable, termination and bias resistors can add a small standing current. A sensor with a heating or cleaning cycle may need a larger battery, a solar build or an external power controller. Set a server alarm on battery voltage and poll success, and replace a failing battery before the network margin disappears. Keep a spare battery and a known-good sensor for service visits.

### Deployment, installation and scientific placement

Mount the enclosure outside the splash zone, with the antenna clear of metal and the cable glands below the lid but above any standing water. Use a drip loop on every cable. For an RS485 run, use twisted pair, respect the sensor's termination and common-mode limits, and keep the bus away from VFD/motor cables. If the sensor is in a wet or corrosive location, use a properly rated sensor enclosure and cable; the converter's IP66 rating does not make an unsealed sensor waterproof. The gland size in the order code (M12/M16) must fit the cable diameter; a loose gland is a water path.

Label the command slot, sensor address, poll interval, baud/parity and scaling at the enclosure. If the site has multiple RS485 devices, keep a bus map and a termination plan; a second device added later can change the electrical load. Test the full cable run after installation, not only on a short bench lead. For a long UART cable, check logic-level drop and noise; RS485 is preferable for distance. Confirm the +5 V output's current limit and polarity before connecting a sensor. If the sensor is battery-powered, agree how its own sleep/wake is coordinated with the converter's poll; a poll to a sleeping sensor will simply time out.

Finally, decide what “no data” should mean in the dashboard. A cellular heartbeat with a failed sensor poll is different from a radio outage. Encode both the transport status and the sensor-transaction status so the operator can dispatch the right technician.

### Acceptance test and field checklist

1. Record the exact RS485 model/revision, CB vs CS, gland size, SIM and firmware.
2. Confirm the sensor's electrical interface, baud/parity, address, request frame and checksum.
3. Store and read back every command slot; test one poll with the sensor on a short cable.
4. Repeat the poll on the final cable length and confirm timeout/error behaviour.
5. Verify the `AT+MOD` fill mode and ensure the server rejects `FF`/`00` timeout frames.
6. Send three consecutive uplinks; decode `Payload`, numbered history, battery, signal and time.
7. Test one downlink/configuration change on a bench unit and retain a rollback.
8. Confirm the antenna, enclosure, glands, cable loops and +5 V output rating.
9. Set the production interval and verify a 24-hour period with no unexpected retries.
10. File the bus map, raw sample, decoder version and support contacts.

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

### Particular checks for RS485-CB/CS

* **The converter reports no sensor data.** First prove the sensor with a USB-RS485 adapter. Check A/B polarity, signal ground, termination, baud/parity, slave address and response timeout. A valid cellular heartbeat with an empty sensor payload points to the bus, not the SIM.
* **The reply is all `FF` or `00`.** That is the manual's timeout fill behaviour (`AT+MOD=1`/`2`), not necessarily a reading. Fix the poll and make the server reject the fill pattern.
* **One Modbus register looks like a huge number.** Check signedness, byte order, register width and scale. A 16-bit value read as unsigned can look like 65,000 instead of a negative temperature.
* **The sensor works on the bench but not in the field.** Use the final cable length and power supply; check voltage drop, termination and noise. For UART, use RS485 for distance.
* **The +5 V sensor resets during polling.** Check inrush and the output duration/current rating; use an external supply if the load exceeds the board. Do not tie a 12 V sensor to +5 V.
* **Radio attaches but no uplink reaches the server.** Check `AT+LDATA`, APN, `AT+PRO`, `AT+SERVADDR`, topics and TLS. A command-slot error and a broker error look different in the logs.
* **A remote change made the unit unusable.** Use the documented local serial/BLE recovery and restore the previous command slot/configuration. Keep a known-good sensor for the bench.

### FAQ and purchasing disambiguation

**Is RS485-CB a Modbus master?** The page documents RS485/Modbus helpers and command slots for polling external sensors. It is not a general PLC; confirm your sensor's function codes, timing and checksum against the manual and test them.

**Can it read LoRaWAN sensors?** No. RS485-CB is a cellular NB-IoT/LTE-M bridge. Its interfaces are RS485, UART, I²C, one-wire and digital/interrupt.

**What does `Payload:"0108b0"` mean?** It is the raw external-sensor transaction or a cut version of it, encoded as hex characters. Decode it with the sensor's protocol and the command-slot settings; Dragino cannot assign a universal engineering value to it.

**Does the price include a sensor?** No. The basic box is the converter and antenna. The sensor, cable, power supply and SIM are additional.

**What is CB2?** A separate workbook listing for a different revision/offer. Confirm the exact PCB, interfaces and bundle with the seller; do not silently substitute it for the CB/CS page.

**Why do I get `FF` bytes on a timeout?** The manual describes fill modes for a non-responding sensor. They are diagnostic filler, not valid measurements; reject them in the server.

**Can I power a 12 V sensor from the board?** No. Use the documented +5 V output only within its rating, or an external supply for higher-voltage sensors.

**Is TLS automatic?** No. `AT+TLSMOD` selects policy; certificates/server trust must be configured as documented.

### Downloads, official sources and flagged documentation conflicts

### Official references

* [RS485-CB/CS product manual](https://docs.dragino.com/docs/NB-IoT/rs485-sdi-12-sensor-nodes/rs485-cb/) — interfaces, command slots, payload examples, AT reference, order and packing.
* [Dragino documentation center](https://docs.dragino.com/) and [Dragino support](mailto:Support@dragino.cc).
* Retailer comparison workbook, dated 18 December 2026, for the `RS485-CB` and `CB2` listings.

### Documented conflicts and things to confirm

* The manual title and text use **RS485-CB/CS**, while the workbook also lists **RS485-CB2** with a different price and no SKU. Confirm the revision before ordering.
* Battery/order lines have changed across revisions; record `AT+MODEL`, `AT+VER`, the battery label and the gland suffix.
* The page's general manual applies to several CB/CS devices; make sure a command shown in the shared manual is supported by your RS485 firmware.
* The packing list does not publish a usable device dimension/weight for every revision; obtain a measured carton for freight.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino cellular RF and commissioning overview](./) · [SE0X quad soil transmitter](dragino-se0x-nb-iot-multi-probe-soil.md) · [PS pressure / level transmitter](dragino-ps-nb-iot-pressure-level.md) · [WQS water-quality transmitter](dragino-wqs-nb-iot-water-quality.md) · [CPL03 pulse/contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [SN50v3 cellular sensor node](dragino-sn50v3-nb-iot-sensor-node.md)
