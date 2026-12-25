---
description: >-
  Dragino LoRaWAN IoT Kit v3 guide: what is in the box, LPS8v2 gateway, LA66
  Arduino shield and USB adapter, DHT11 and RGB LED wiring, TTN v3 and built-in
  server examples, Node-RED dashboards, peer-to-p
keywords:
  - Dragino LoRaWAN IoT Kit v3
  - Dragino IoT Kit v3
  - LoRaWAN IoT kit
  - LA66 LoRaWAN Shield
  - LA66 USB adapter
  - LPS8v2 kit
  - Dragino IoT kits
  - Dragino starter kit
  - LA66 peer to peer
  - LoRaWAN relay LA66
  - Dragino Node-RED kit
  - Dragino TTN tutorial
  - LoRaWAN learning kit
  - Dragino DHT11 example
  - LoRaWAN development kit
---

# Dragino LoRaWAN IoT Kit v3: Contents, TTN and Node-RED Examples, LA66 P2P and Troubleshooting

{% hint style="info" %}
**What this kit is.** The **Dragino LoRaWAN IoT Kit v3** is a beginner and developer kit assembled around an **LPS8v2 indoor gateway**, a **LA66 LoRaWAN Arduino shield**, a **LA66 USB LoRaWAN adapter**, a DHT11 temperature/humidity sensor, an RGB LED and DuPont cables. It is a learning and prototyping kit, not a finished product enclosure or a calibrated sensor. The kit's examples cover LoRaWAN with TTN v3, the gateway's built-in network server, Node-RED, peer-to-peer LoRa between two LA66 nodes, and a limited LA66 relay experiment. Retailers list a standard 868 MHz kit and an optional 4G variant, `LoRaWAN kit v3-EC25`, which substitutes an LPS8v2 with an EC25 cellular modem. Confirm the exact contents and band with the reseller; the kit manual is the authoritative packing list.
{% endhint %}

### What the LoRaWAN IoT Kit v3 is — and what it is not

The kit is designed "for beginners and developers to learn LoRa/LoRaWAN/IoT" using the same hardware families found in real Dragino deployments: an indoor multi-channel gateway, Arduino-compatible LoRaWAN nodes and a small set of sensors. The manual lists six learning examples that progress from a public TTN network to a local ChirpStack/Node-RED stack, then to raw peer-to-peer LoRa and a relay experiment. Along the way a learner uses Arduino IDE, AT commands, a serial console, Linux basics, a network server and Node-RED dashboards.

![Dragino LoRaWAN IoT Kit v3 components](https://wiki.dragino.com/assets/images/1669017918121-199-c4c1eef11ac4ace2fc6e478ad5a75949.png)

_The Dragino LoRaWAN IoT Kit v3. The kit combines an LPS8v2 gateway, LA66 Arduino shield, LA66 USB adapter, DHT11 sensor, RGB LED and DuPont cables for a series of LoRaWAN and peer-to-peer exercises. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 overview._

What it is **not**:

* **Not a calibrated instrument.** The DHT11 is a hobby-grade temperature/humidity sensor; readings are for demonstration, not metrology.
* **Not an outdoor kit.** The LPS8v2 is an indoor gateway and the LA66 boards are exposed development hardware. No enclosure, IP rating or surge protection is included.
* **Not a ready-to-deploy LoRaWAN relay.** Example 6 calls the LA66 relay "limited": it works only at fixed frequency/data rate, handles uplinks only and spends 1–3 seconds relaying a packet.
* **Not a single hardware revision frozen in time.** The kit manual was written when the LPS8v2 shipped with a TTN Stack v3 image; current LPS8v2 firmware defaults to ChirpStack v4. The examples remain valid conceptually, but menu names and default logins differ.

### Packing list and variant matrix

The manual's packing list is:

| Item                                  | Quantity | Purpose in the kit                                                                                      |
| ------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------- |
| LPS8v2 LoRaWAN gateway                | 1        | Indoor multi-channel gateway; runs TTN/Basic Station forwarding or the built-in ChirpStack and Node-RED |
| LA66 LoRaWAN Shield for Arduino       | 1        | Arduino-form-factor LoRaWAN/P2P node with a DHT11 and RGB LED interface                                 |
| LA66 USB LoRaWAN Adapter              | 1        | USB-stick LoRaWAN/P2P node for a PC, mobile phone or Raspberry Pi                                       |
| DHT11 temperature and humidity sensor | 1        | Demonstration sensor                                                                                    |
| RGB LED                               | 1        | Visual output for downlink and P2P examples                                                             |
| DuPont cable, male-to-male            | 20       | Breadboarding and Arduino wiring                                                                        |
| DuPont cable, female-to-female        | 20       | Breadboarding and Arduino wiring                                                                        |
| DuPont cable, male-to-female          | 20       | Breadboarding and Arduino wiring                                                                        |

There is no separate Dragino order code printed in the kit manual, and the manual does not publish weight, dimensions or a power-supply list. Retailers distinguish two variants from the workbook:

| Retailer and SKU                | Price recorded (18 December 2026) | VAT treatment      | Interpretation                                    |
| ------------------------------- | --------------------------------- | ------------------ | ------------------------------------------------- |
| EXP-Tech, `LoRaWAN IoT Kit v3`  | €188.00                           | Price excludes VAT | Standard 868 MHz kit                              |
| EXP-Tech, `LoRaWAN kit v3-EC25` | €236.00                           | Price excludes VAT | 868 MHz kit with a 4G EC25 variant of the gateway |

Retailer SKUs are their own conventions. Prices are workbook snapshots and exclude shipping and duties. Ask the seller to confirm that the box contains both LA66 boards and the gateway variant you expect; a kit missing the USB adapter cannot complete the two-node exercises.

### The LPS8v2 gateway inside the kit

The gateway is the **LPS8v2** described in its own guide: a quad-core Cortex-A7 Linux host with 512 MB RAM, 4 GB eMMC, Ethernet, Wi-Fi, optional Quectel EC25 4G, a multi-channel SX1302/SX1250 LoRaWAN radio, Semtech UDP and Basic Station forwarding, and (on current firmware) a built-in ChirpStack v4 network server and Node-RED application server. The kit's first-boot instructions follow the LPS8v2 manual: join the `dragino-xxxxxx` Wi-Fi access point with password `dragino+dragino`, open `http://10.130.1.1/`, and log in as **root / dragino**.

The built-in server is the biggest version-drift point in the kit. The kit manual's screenshots show a TTN Stack v3 server with **User ID admin, Password dragino** at `http://<hostname>:8080` or `http://<local-IP>:8080`. Current LPS8v2 firmware ships ChirpStack v4, whose default login in the LPS8v2 manual is **admin / admin**. If your gateway's Server page says ChirpStack, use the current LPS8v2 credentials and menu names; if it says TTN Stack, follow the kit screenshots. Either way, change the default password on first use.

### The LA66 shield and LA66 USB adapter

The **LA66** is a LoRa/LoRaWAN module used in two form factors in this kit. The Arduino shield carries the module, a header for an Arduino UNO, connections for the DHT11 and RGB LED, and a USB/serial interface for configuration. The USB adapter puts the same module in a stick that plugs into a PC, Android phone or Raspberry Pi. Both can run **LoRaWAN firmware** or **peer-to-peer firmware**; the firmware choice determines which examples they can run.

In LoRaWAN mode, start by configuring the regional frequency, join mode (OTAA or ABP) and keys. The kit uses OTAA on TTN v3 for the first examples: create an application, register each LA66 with its DevEUI/JoinEUI/AppKey, and use the Dragino-provided decoder in the application. The LA66 shield example reads the DHT11 and sends temperature/humidity; the USB adapter example is used with a mobile app to send its location or a test payload. The exact AT-command syntax is in the LA66 manuals, which are linked from the kit page; do not assume LPS8v2 commands apply to LA66.

In peer-to-peer mode, both LA66 boards are reflashed with the **LA66 Peer-to-Peer firmware** and configured with the same frequency, bandwidth, spreading factor, CRC, header, coding rate, IQ, preamble and sync word. They then exchange raw strings with `AT+SEND` and `AT+SENDB` without a network server. The kit manual's P2P example uses **904.100 MHz**, a US-band frequency; European users must substitute a legal EU868 frequency such as 868.100 MHz and check duty cycle and e.i.r.p. rules.

### Example 1 — LoRaWAN network with TTN v3

The first exercise connects the LPS8v2, LA66 shield and LA66 USB adapter to **The Things Network v3** and uses an external application server in TTN to view data.

1. Power the LPS8v2, join its access point, log in at `http://10.130.1.1/`, set the EU868 plan, copy the gateway EUI, and register the gateway in TTN as a legacy packet forwarder pointing at the right regional cluster.
2. Create a TTN application and register the LA66 shield and LA66 USB adapter as devices with OTAA. Copy each DevEUI, JoinEUI and AppKey exactly.
3. Add the Dragino decoder for the LA66 payload in the TTN application so the raw bytes become named fields.
4. Wire the DHT11 to the LA66 shield, open the Arduino sketch supplied in the kit, compile and upload it, then open the serial monitor.
5. Confirm the shield joins and its temperature/humidity uplinks appear in TTN live data. Repeat with the USB adapter in the mobile app.

![LoRaWAN IoT Kit v3 Example 1 architecture: LPS8v2, LA66 shield, LA66 USB and TTN v3](https://wiki.dragino.com/assets/images/1669019691933-772-738378f64d68dbb8d18d2e71585a2acf.png)

_Example 1 architecture: the LPS8v2 forwards LoRaWAN traffic from the LA66 shield and USB adapter to TTN v3, where an application decodes and displays the data. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 1._

The common failure in this exercise is not the radio but the registration: a mistyped DevEUI, the wrong TTN cluster, or a gateway registered as Basic Station while configured for Semtech UDP. Verify the gateway and device status separately before changing firmware.

### Example 2 — built-in LoRaWAN server on the gateway

The second exercise repeats Example 1 without an external network server. Enable the built-in LoRaWAN server in the LPS8v2, open it from the Server page, register the gateway EUI, create a device profile and application, and add the two LA66 devices. On the TTN Stack image the kit manual shows `http://<hostname>:8080` or `http://<local-IP>:8080` with **admin / dragino**; on current ChirpStack v4 firmware use the LPS8v2's current credentials and port 8080.

![LoRaWAN IoT Kit v3 Example 2 architecture: local LoRaWAN server](https://wiki.dragino.com/assets/images/1669019757521-444-c4ad137c0735bf96c8a9d39b2974e963.png)

_Example 2 architecture: the same LA66 nodes send to the LPS8v2's built-in LoRaWAN server instead of TTN. The gateway's server screens and credentials differ between the TTN Stack and ChirpStack generations. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 2._

This exercise teaches the difference between a gateway and a network server. The gateway still only forwards radio packets; the built-in server provides device registry, session handling and decoded application data. Back up the device profile and decoder before switching between examples.

### Example 3 — built-in LoRaWAN server plus Node-RED

The third exercise adds **Node-RED**, which is also pre-installed on the LPS8v2. The kit manual opens Node-RED at `http://<hostname>:1880` or `http://<local-IP>:1880` with **admin / dragino**. Use an MQTT input node pointed at the local ChirpStack/TTN Stack broker, a JSON or function node to extract temperature and humidity, a chart or gauge dashboard node, and an optional output node that publishes a downlink request.

![LoRaWAN IoT Kit v3 Example 3 architecture: built-in server and Node-RED](https://wiki.dragino.com/assets/images/1669019855783-448-6e2e28cdbe448b7ffd4575fc6c2e984c.png)

_Example 3 architecture: the built-in LoRaWAN server receives the LA66 uplinks and Node-RED subscribes locally to plot them. No cloud account is required once the gateway and nodes are configured. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 3._

![LoRaWAN IoT Kit v3 Node-RED dashboard](https://wiki.dragino.com/assets/images/1669019884655-805-0019a244c05fc3e6d1773f916aa13c74.png)

_Node-RED running on the LPS8v2 in the kit's Example 3. The flow receives decoded sensor values from the local server and plots them in a dashboard. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 3._

This is the most useful architecture for a classroom: it is self-contained, requires no cloud account and exposes every stage of the data path. It also reveals the limits of the gateway's 512 MB RAM when large Node-RED flows or many debug messages are left running.

### Example 4 — peer-to-peer test between the two LA66 boards

The fourth exercise removes LoRaWAN entirely. Both LA66 boards are reflashed with the **LA66 Peer-to-Peer firmware** (not the LoRaWAN firmware), then configured with matching radio parameters. The kit manual's example uses:

| Parameter        | Setting in the manual                                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Frequency        | `AT+FRE=904.100,904.100` (US example; use a legal regional channel for your site)                                            |
| Bandwidth        | `AT+BW=0,0` (125 kHz)                                                                                                        |
| Spreading factor | The manual text says "set: SF10" alongside commands showing `AT+SF=12,12`; verify the actual value on both ends and match it |
| CRC              | `AT+CRC=1,1`                                                                                                                 |
| Header           | `AT+HEADER=0,0` (explicit)                                                                                                   |
| Coding rate      | `AT+CR=1,1`                                                                                                                  |
| IQ               | `AT+IQ=0,0`                                                                                                                  |
| Preamble         | `AT+PREAMBLE=8,8`                                                                                                            |
| Sync word        | `AT+SYNCWORD=0` (private)                                                                                                    |
| Receive mode     | `AT+RXMOD=6,0` on the shield; `AT+RXMOD=65535,0` on the USB adapter                                                          |
| Data format      | `AT+RXDAFORM=1` for string display (0 for hex)                                                                               |

The shield runs the Arduino sketch **`Log-Temperature-Sensor-and-Control-RBG-LED.ino`** (the filename in the manual contains the "RG" ordering typo; confirm the actual file). It reads the DHT11, sends the temperature/humidity payload and listens for a command that changes the RGB LED. The USB adapter is configured on a phone with a USB serial console app (the manual specifies an Android app). Send `AT+SEND=1,000101,2,0` from the USB adapter and the shield turns the RGB LED red.

![LoRaWAN IoT Kit v3 Example 4 peer-to-peer architecture](https://wiki.dragino.com/assets/images/1669019964124-630-33728b150c2a24db4736bc046e1308ac.png)

_Example 4 architecture: the LA66 shield and LA66 USB adapter communicate directly in peer-to-peer mode, with no gateway or network server. Both boards must run the P2P firmware and identical radio settings. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 4._

![LoRaWAN IoT Kit v3 DHT11 and RGB LED wiring](https://wiki.dragino.com/assets/images/1669020260360-253-b65d7dc5b4acbe2a39c584cd42e4cf6a.png)

_The DHT11 and RGB LED wiring on the LA66 shield. The DHT11 data pin and the LED channels are defined in the supplied Arduino sketch; do not change pin assignments without matching the code. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 4 wiring._

![LoRaWAN IoT Kit v3 Arduino serial monitor output](https://wiki.dragino.com/assets/images/1669020309356-484-0adece4a12abc7a5b8c2ca5f4a23d555.png)

_Serial monitor output from the Example 4 Arduino sketch. The DHT11 reading is sent as a P2P payload and the received command toggles the RGB LED. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 4._

The P2P example is excellent for teaching radio parameters because every setting is explicit. It is not a LoRaWAN network: there is no join, no encryption negotiation, no MAC layer and no gateway. The discrepancy between "SF10" in the manual text and `AT+SF=12,12` in the command block is a documentation inconsistency; choose one value, set both ends, and record it.

#### Example 4 command matrix: what each board is actually told

The kit manual prints the AT commands twice — once for the LA66 shield on an Arduino UNO (section 5.1.1) and once for the LA66 USB adapter (section 5.2). Read side by side they are almost identical, and the two places where they differ are exactly the places that stop a peer-to-peer link working if the page is copied blindly.

| Setting          | LA66 shield + Arduino UNO (manual 5.1.1)                | LA66 USB adapter (manual 5.2) | What to check                                                                                                                                                        |
| ---------------- | ------------------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Frequency        | `AT+FRE=904.100,904.100`                                | `AT+FRE=904.100,904.100`      | Both blocks carry the same argument, but the shield's comment shows the value as `9041100000` and the USB comment as `904100000`. Type the argument, not the comment |
| Bandwidth        | `AT+BW=0,0` → 125 kHz                                   | `AT+BW=0,0` → 125 kHz         | Bandwidth index 0 is 125 kHz on both                                                                                                                                 |
| Spreading factor | `AT+SF=12,12` while the text beside it says "set: SF10" | `AT+SF=10,10`                 | **Mismatch.** Choose one value and write the same number on both boards before transmitting                                                                          |
| CRC              | `AT+CRC=1,1`                                            | `AT+CRC=1,1`                  | 1 = CRC on                                                                                                                                                           |
| Header           | `AT+HEADER=0,0`                                         | `AT+HEADER=0,0`               | 0 = explicit                                                                                                                                                         |
| Coding rate      | `AT+CR=1,1`                                             | `AT+CR=1,1`                   | 1 = 4/5                                                                                                                                                              |
| IQ inversion     | `AT+IQ=0,0`                                             | `AT+IQ=0,0`                   | 0 = normal                                                                                                                                                           |
| Preamble         | `AT+PREAMBLE=8,8`                                       | `AT+PREAMBLE=8,8`             | Length 8 on both                                                                                                                                                     |
| Sync word        | `AT+SYNCWORD=0`                                         | `AT+SYNCWORD=0`               | 0 = private, 1 = public. Example 6 uses 1                                                                                                                            |
| Receive mode     | `AT+RXMOD=6,0`                                          | `AT+RXMOD=65535,0`            | The manual labels this "Rx Timeout and Reply mode". The two values are different on purpose as printed — do not "correct" one to match the other                     |
| Data format      | not listed                                              | `AT+RXDAFORM=1`               | 1 = ASCII string display, 0 = hex                                                                                                                                    |

Two practical consequences follow. First, a literal copy of both blocks leaves an SF12 transmitter talking to an SF10 receiver, which can never decode each other; set both boards to the same spreading factor, send a test payload, confirm it appears on the USB adapter's serial app, and only then start the Arduino sketch. Second, because the shield answers with a short receive mode (`AT+RXMOD=6,0`) while the USB adapter waits indefinitely for a human to type (`AT+RXMOD=65535,0`), the two ends are configured for different jobs: one is a sensor that must get back to its loop, the other is a hand-held console.

### Example 5 — peer-to-peer reception on the LPS8v2

The fifth exercise keeps the P2P firmware but plugs the **LA66 USB adapter into the LPS8v2** and plots the received data in the gateway's Node-RED. The LPS8v2's own LoRa concentrator is not used for this exercise; the LA66 USB adapter acts as the P2P receiver and the gateway provides Linux, Node-RED and the dashboard.

The manual notes that for a larger deployment you should use an **LG01v2** instead of an LPS8v2 plus a LA66 USB adapter, because the LG01v2 has a single-channel LoRa module inside. That is correct architecturally, but remember the LG01v2 warning from its own manual: it is a P2P gateway and cannot register with a LoRaWAN server.

### Example 6 — limited LoRaWAN relay using a LA66 shield

The final exercise is the most advanced. One LA66 USB adapter stays on **LoRaWAN firmware** and is configured in ABP at a fixed frequency and data rate. A LA66 shield is put on **Point-to-Point firmware** and configured as a relay: it listens to the LoRaWAN node's uplink and re-transmits the payload to the gateway. The kit manual's example uses `AT+CHS=904100000`, `AT+NJM=0`, `AT+ADR=0` and `AT+DR=0` on the LoRaWAN node; the relay uses 904.100 MHz, 125 kHz, SF10, CRC on, explicit header, coding rate 4/5, IQ normal, preamble 8, sync word 1, `AT+RXMOD=65535,1` (relay mode) and `AT+WAITTIME=1000`.

The uplink test command is `AT+SENDB=01,02,8,05820802581ea0a5`, whose format is `AT+SENDB=<confirm_status>,<Fport>,<data_len>,<data>`. The manual reports two duplicate messages in Gateway Traffic and a field test with maximum RSSI −134 dBm and SNR 13.8 dB; without the relay the link reached about 833 m and with the relay about 2 km.

![LoRaWAN IoT Kit v3 Example 6 relay test](https://wiki.dragino.com/assets/images/1669021878786-276-943c7233d36596d68d83b55c9b56c4ef.png)

_Example 6 relay test. A LA66 shield on P2P firmware relays a fixed-channel LoRaWAN ABP uplink toward the gateway; the experiment produced two duplicate messages in Gateway Traffic. Source: Dragino Documentation Center, LoRaWAN IoT Kit v3 Example 6._

The manual lists the limits: the relay works only at a **fixed frequency, data rate and bandwidth**; it handles **uplinks only** and does not relay LoRaWAN downlinks; its capacity depends on the uplink rate; and a LA66 spends roughly **1–3 seconds** relaying one packet. This is a demonstration of range extension, not a production repeater. A production design needs a LoRaWAN-compliant relay or a second gateway with backhaul.

### Step-by-step lab setup and wiring discipline

Before any example, inventory the box and label the two LA66 boards (shield and USB) so device keys and firmware versions do not get mixed. Install the Arduino IDE and the CH340/CP210x USB driver needed by the boards, confirm the serial port appears, and read the LA66 manual for the exact AT-command set and firmware-flashing procedure. Never flash a LA66 with LPS8v2 firmware or vice versa.

Wire the DHT11 with the data line to the pin defined in the sketch, power and ground to the correct rails, and a pull-up resistor if the module does not already include one. The RGB LED needs current-limiting resistors; do not drive an LED directly from a GPIO without them. Use the three colours of DuPont cable consistently (red for supply, black for ground, yellow for signal) and photograph the wiring before changing examples.

For LoRaWAN, record for each board: firmware type, DevEUI, JoinEUI, AppKey, frequency plan, data rate and FPort. For P2P, record: frequency, bandwidth, spreading factor, coding rate, preamble, sync word, IQ, CRC, header and receive mode. Keep these records in the lab book; most "random" failures are mismatched settings between two boards.

### Learning outcomes mapped to the exercises

The kit manual's own list of learning goals is a ready-made syllabus. This table maps each goal to the exercise that teaches it and to the evidence a learner should be able to show afterwards.

| Learning goal (kit manual 1.3)                                | Exercise                                                    | Evidence of completion                                                                                                                                           |
| ------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Understand the structure of an IoT network and how it works   | Example 1 (TTN v3) plus the data-path exercise              | The learner draws sensor → LoRa modulation → gateway concentrator → packet forwarder → network server → decoder → application and names the protocol at each hop |
| Learn coding for an Arduino microcontroller                   | Example 4 (LA66 shield sketch)                              | The sketch compiles and uploads, and the serial monitor shows DHT11 readings                                                                                     |
| Learn some common sensors                                     | Example 4 (DHT11)                                           | The learner explains why the DHT11 needs a short interval between reads and why it is a demonstration part, not a calibrated instrument                          |
| Learn basic Linux commands                                    | Examples 2, 3 and 5 (gateway shell, Node-RED, IP discovery) | The learner finds the gateway IP, opens the server and Node-RED pages and checks that the service is running                                                     |
| Learn about LoRaWAN and how to set up a LoRaWAN network       | Examples 1–3                                                | A device joins, uplinks decode in the network server, and the gateway and device EUIs are recorded                                                               |
| Learn about Node-RED and how to use it as an IoT server       | Example 3                                                   | A dashboard chart plots live temperature and humidity from the local server                                                                                      |
| Compare ways of connecting a LoRaWAN network to an IoT server | Examples 1, 2 and 3                                         | The learner tabulates public TTN, built-in server and local Node-RED by cost, privacy, latency and maintenance effort                                            |

### A four-session classroom plan

The kit is aimed at beginners and developers, and the six examples divide naturally into four sessions of roughly 90 minutes each. Timings assume two learners per kit; shrink or stretch as needed.

| Session               | Content                                                                                                                                                                          | Exit check                                                                                |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1. From box to uplink | Unbox and inventory; label the two LA66 boards; tour the LPS8v2 web interface; register the gateway and both LA66 devices in TTN v3 (Example 1); watch Live Data                 | One decoded uplink with RSSI, SNR and FPort recorded in the lab book                      |
| 2. No cloud required  | Enable and log into the gateway's built-in LoRaWAN server (Example 2); register the same devices locally; add a Node-RED flow and dashboard (Example 3)                          | A dashboard chart that updates when the shield is moved to another room                   |
| 3. Raw LoRa           | Reflash both LA66 boards with the peer-to-peer firmware; walk through every row of the Example 4 command matrix; upload the Arduino sketch; toggle the RGB LED from the phone    | A P2P payload received on the USB adapter and a colour change on command                  |
| 4. Limits and range   | Example 5 (plot P2P data in the gateway's Node-RED); Example 6 (LA66 relay on an ABP fixed channel); discuss the relay limits, duty cycle and why this is not a LoRaWAN repeater | The learner states three reasons the LA66 relay cannot serve as production infrastructure |

### Lab record and acceptance checklist

A kit shared between classes loses its settings quickly. Keep a one-page record per kit and tick each line before calling an exercise complete.

| Check            | Pass criterion                                                                                                                                                    | Record                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Inventory        | LPS8v2, LA66 shield, LA66 USB adapter, DHT11, RGB LED and the three 20-piece DuPont bundles are all present                                                       | Kit variant (standard or `LoRaWAN kit v3-EC25`) and serial numbers       |
| Board identity   | Shield and USB adapter are labelled and never swapped between roles                                                                                               | Which board carries which firmware                                       |
| Firmware         | Each LA66 carries the firmware its exercise needs: LoRaWAN for Examples 1–3 and the Example 6 node; peer-to-peer for the Example 4/5 pair and the Example 6 relay | Firmware file name and flash date                                        |
| Gateway          | The LPS8v2 is online in the network server with the expected gateway EUI and regional frequency plan                                                              | EUI, frequency plan, firmware version                                    |
| LoRaWAN identity | DevEUI, JoinEUI and AppKey recorded in a key store (never printed on the worksheet) and the decoder applied                                                       | Device list with FPort and payload format                                |
| Radio settings   | For P2P, all eleven settings are identical on both boards, including the deliberately chosen spreading factor                                                     | A table with the chosen SF and a one-line note about the manual conflict |
| Evidence         | Screenshots of Live Data, the Node-RED dashboard, the serial monitor and the gateway traffic log                                                                  | Saved with date and learner name                                         |
| Reset            | Boards returned to a known state (LoRaWAN firmware, temporary keys removed) before the kit goes back in the box                                                   | Reset date                                                               |

### Worked calculations and learning exercises

#### Airtime and battery exercise

Have learners calculate the airtime of a 20-byte payload at SF10/125 kHz using the LoRa airtime formula or a calculator, then compute duty cycle at a 5-minute interval. In the EU868 band, the 1% sub-band limit means a 1-second packet needs at least 100 seconds between transmissions on that sub-band. Ask them to compare SF7 versus SF12: the higher spreading factor increases range but multiplies airtime, reducing both battery life and network capacity. This is why LoRaWAN uses ADR and why the kit's relay example, which spends 1–3 seconds per packet, is not scalable.

#### Link-budget exercise

With 14 dBm transmit power, 2 dBi antennas at both ends and 110 dB of path loss, the received power is 14 + 2 + 2 − 110 = **−92 dBm**. At SF10 the receiver can decode well below that, so the link has margin; add 20–30 dB of building loss and the margin disappears. Have learners measure RSSI and SNR at several distances outdoors and compare with the free-space path-loss formula. The kit manual's relay field test (−134 dBm RSSI, 13.8 dB SNR at the limit) is a useful reality check: SNR can still be positive at very low RSSI, but the link is close to its sensitivity floor.

#### Data path exercise

Draw the path for each example: sensor → LoRa modulation → gateway concentrator → packet forwarder → network server → decoder → MQTT → Node-RED → dashboard. Mark where the data is encrypted (LoRaWAN join/session keys), where it is authenticated (network server), and where it is plaintext (local Node-RED or serial console). This makes clear why the P2P examples are only suitable for learning and private experiments.

### Deployment scenarios for the kit

| Scenario                       | Recommended exercise                    | Limitation to explain                                                  |
| ------------------------------ | --------------------------------------- | ---------------------------------------------------------------------- |
| Classroom LoRaWAN introduction | Examples 1–3 with TTN then local server | Requires internet for TTN; local server credentials differ by firmware |
| Radio-parameter lab            | Example 4 P2P with two LA66 boards      | No encryption or MAC layer; shared frequency must be legal             |
| Edge dashboard demonstration   | Example 5 with LA66 USB on the LPS8v2   | Uses the gateway only as a Linux/Node-RED host, not its LoRa radio     |
| Range-extension demonstration  | Example 6 relay                         | Fixed frequency/DR, uplinks only, 1–3 s per packet                     |
| Prototype sensor development   | Arduino shield + DHT11                  | DHT11 accuracy and exposed boards; not a product                       |
| 4G lab                         | Kit with LPS8v2-EC25 variant            | SIM/data plan and cellular band compatibility                          |

### Troubleshooting

| Symptom                                        | Likely cause and remedy                                                                                                                                    |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cannot join TTN                                | Check gateway online status, EUI, regional cluster, device keys, frequency plan and antenna; verify the decoder only after a raw uplink appears            |
| Built-in server login fails                    | The kit manual shows TTN Stack `admin / dragino`; current LPS8v2 uses ChirpStack `admin / admin`. Check the Server page and firmware                       |
| Node-RED page does not open                    | Use the gateway's current IP and port 1880; confirm Node-RED is running and the browser is on the same LAN                                                 |
| LA66 not detected on USB                       | Install the correct USB-serial driver, check the cable supports data, and confirm the serial port in Device Manager or `/dev/ttyUSB*`                      |
| Arduino upload fails                           | Select the correct board and port, close the serial monitor during upload, and check the USB cable                                                         |
| DHT11 returns no reading                       | Check power, data pin, pull-up and the sketch's sensor type; DHT11 needs a short interval between reads                                                    |
| RGB LED does not light                         | Check current-limiting resistors, common cathode/anode wiring and pin definitions; confirm the P2P command reached the shield                              |
| P2P packets not received                       | Match frequency, bandwidth, SF, CRC, header, coding rate, IQ, preamble and sync word on both boards; check `AT+RXMOD`                                      |
| Response is garbled                            | `AT+RXDAFORM=1` for strings and `0` for hex; baud rate must match the serial app                                                                           |
| Relay test shows no duplicate                  | Confirm ABP fixed-channel settings, relay mode `RXMOD=65535,1`, wait time, and that the LoRaWAN adapter is actually transmitting on the configured channel |
| Kit manual SF value conflicts                  | The text says SF10 while commands show SF12; choose one and set both ends. Record the chosen value                                                         |
| Gateway loses its built-in server after update | Back up the server and use the current LPS8v2 recovery guidance; do not factory-reset before exporting data                                                |

### Downloads and official resources

| Resource                                                             | Where to find it                                                                                                                                                                       |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN IoT Kit v3 user manual                                       | Dragino Documentation Center: [https://wiki.dragino.com/docs/LoRaWAN-Gateway/iot-kits/lorawan-iot-kit-v3/](https://wiki.dragino.com/docs/LoRaWAN-Gateway/iot-kits/lorawan-iot-kit-v3/) |
| LPS8v2 user manual                                                   | Dragino Documentation Center, LPS8v2 page                                                                                                                                              |
| LA66 LoRaWAN Shield manual                                           | Dragino Documentation Center, LA66 shield page                                                                                                                                         |
| LA66 USB adapter manual and Android app                              | Dragino Documentation Center, LA66 USB page                                                                                                                                            |
| Arduino sketch                                                       | `Log-Temperature-Sensor-and-Control-RBG-LED.ino`, linked in the kit manual (verify filename)                                                                                           |
| LA66 Peer-to-Peer firmware                                           | Linked from the LA66 product pages and the kit's P2P example                                                                                                                           |
| Dragino Documentation Center                                         | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                 |
| Dragino downloads                                                    | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                               |
| Dragino GitHub                                                       | [https://github.com/dragino](https://github.com/dragino)                                                                                                                               |
| LoRa Modem Design Guide (distance reference cited by the kit manual) | Linked from the kit manual's reference section                                                                                                                                         |
| LoRa Low Energy Design Guide and airtime calculator                  | Linked from the kit manual's reference section                                                                                                                                         |
| Technical support                                                    | [support@dragino.com](mailto:support@dragino.com), Monday–Friday 09:00–18:00 GMT+8                                                                                                     |

### Frequently asked questions

**What is in the box?** An LPS8v2 gateway, LA66 Arduino shield, LA66 USB adapter, one DHT11 sensor, one RGB LED and 20 each of male-male, female-female and male-female DuPont cables. Confirm the exact kit variant with the retailer.

**Do I need a LoRaWAN account?** Examples 1–3 with TTN need a free TTN account. Examples 2–3 can run entirely on the gateway's built-in server, and Examples 4–6 are P2P or relay tests that do not need a network server.

**Which LPS8v2 firmware does the kit assume?** The kit manual screenshots predate the shift to ChirpStack v4 and show a TTN Stack v3 server with admin / dragino. Current LPS8v2 units ship ChirpStack v4 (admin / admin in the current manual). Check the Server page before following the screenshots.

**Can I use the kit outdoors?** No. The gateway and boards are indoor/development hardware with no IP rating or surge protection. Use an enclosure and external antenna protection if you must go outdoors.

**Why does the manual say SF10 in one place and SF12 in another?** That is a documentation inconsistency in the P2P example. Both ends must use the same value; choose one deliberately and record it.

**Can the LA66 relay extend a LoRaWAN network?** Only as a demonstration. The manual limits it to fixed frequency/data rate/bandwidth, uplinks only, with 1–3 seconds per relayed packet. It is not a production LoRaWAN repeater.

**Can I run the LA66 USB adapter on a Raspberry Pi instead of a phone?** Yes. It appears as a USB serial device; use a terminal program and the same AT commands. The manual's mobile app is convenience, not a requirement.

**What frequency should European users choose?** The manual's examples use 904.100 MHz, which is for the US band. Use a legal EU868 channel such as 868.100 MHz, keep the same value on both boards, and respect duty cycle and e.i.r.p. limits.

**Does the kit teach LoRaWAN security?** It introduces OTAA keys and the idea of network/application session keys, but it is a learning kit. Do not treat the default credentials, exposed boards or example private sync word as a security design.

**Can I buy the 4G variant?** Yes. The workbook records an EXP-Tech `LoRaWAN kit v3-EC25` variant with a 4G gateway. Confirm the EC25 module variant matches the carrier's bands.

**Can I use a different gateway with the LA66 boards?** Yes. The LA66 shield and USB adapter are standard LoRaWAN devices. They can join TTN, ChirpStack or another LoRaWAN network server with a compatible multi-channel gateway.

**Why do the shield and USB command blocks give different spreading factors?** The manual's shield block shows `AT+SF=12,12` while the USB block shows `AT+SF=10,10`, and the shield text also says "set: SF10". It is a documentation inconsistency, not a feature. Both ends must use one identical value; pick it, write it in the lab book and set it on both boards.

**The `AT+FRE` comment shows a different number from the command. Which is right?** The command argument `AT+FRE=904.100,904.100` is what the module accepts; the shield comment renders it as `9041100000` while the USB comment shows `904100000`. Treat the comments as typos and the arguments as the specification, then confirm the frequency in the module's reply and keep the same legal channel on both boards.

**Which phone app does the manual use?** The manual links a "USB Serial Console" app and a Dragino Android APK, both marked Android only, and notes that a USB-to-Type-C adapter is needed to connect the LA66 USB adapter to the phone. On iOS, or on a laptop or Raspberry Pi, use any serial terminal at the same settings and send the identical AT commands.

**What does `AT+SENDB=01,02,8,05820802581ea0a5` mean?** The manual gives the format `AT+SENDB=<confirm_status>,<Fport>,<data_len>,<data>`. In the example the field `01` follows the manual's `confirn_status` naming, `02` is FPort 2, `8` is the payload length in bytes, and `05820802581ea0a5` is the eight-byte payload in hex. The relay forwards this frame, which is why the gateway traffic shows two identical messages.

**How do I get support from Dragino?** The manual lists support Monday to Friday, 09:00–18:00 GMT+8, by email to support@dragino.com, and asks for the product model, an accurate description of the problem and the steps that reproduce it. Because of time zones there is no live support, so include screenshots and log extracts in the first message.

### References and validation

This page was written from the Dragino Documentation Center LoRaWAN IoT Kit v3 manual (overview, features, learning goals, packing list, Examples 1–6, LA66 peer-to-peer commands, relay test, limitations, technical support and references) and the LPS8v2 and LA66 manuals it links to, and cross-checked against the two IoT Kit v3 retailer rows in the workbook. No kit was assembled, flashed or tested. Documented inconsistencies are preserved and labelled: the kit manual assumes the older TTN Stack server while current LPS8v2 firmware ships ChirpStack v4; the P2P example says SF10 in text and SF12 in commands; the Arduino sketch filename contains "RBG"; and the relay experiment is explicitly limited. Values the manual does not publish — weight, dimensions, power consumption, kit order code — are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [LG01v2 single-channel gateway](dragino-lg01v2-single-channel-gateway.md) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [LG308N indoor gateway](dragino-lg308n-indoor-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](../rakwireless/rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
