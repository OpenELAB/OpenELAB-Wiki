---
description: >-
  Dragino LG01v2 single-channel LoRa gateway guide: why it is a peer-to-peer
  gateway and not a LoRaWAN gateway, quad-core Linux hardware, 868/915 MHz and
  EC25 4G variants, LED and button behaviour, firs
keywords:
  - Dragino LG01v2
  - LG01v2 single channel gateway
  - LG01v2 LoRa gateway
  - LG01v2 specifications
  - LG01v2 peer to peer
  - LG01v2 not LoRaWAN
  - LG01v2 AT commands
  - LG01v2 minicom
  - LG01v2 Node-RED
  - LG01v2 4G EC25
  - Dragino single channel gateway
  - LG01v2 fallback IP
  - LG01v2 firmware
  - LG01v2 troubleshooting
  - LoRa gateway 868 MHz
---

# Dragino LG01v2 Single-Channel LoRa Gateway: Specs, P2P Examples, AT Commands and Troubleshooting

{% hint style="info" %}
**Read this before buying: LG01v2 is not a LoRaWAN gateway.** Dragino's manual states plainly that the LG01v2 is designed for **point-to-point (P2P) LoRa** and "can't register and connect to the LoRaWAN server (such as The Things Network, AWS, or Chirpstack)." It contains one LoRa channel and a Linux host, and its built-in server is **Node-RED only** — there is no ChirpStack or TTN Stack on the device. If your project must join LoRaWAN end nodes to a network server, use an LPS8v2, LPS8N, LG308N or DLOS8N instead. The LG01v2 order code is **LG01v2-XXX-YYY**, where `XXX` is `868` (863–870 MHz) or `915` (902–928 MHz) and `YYY` is the optional Quectel EC25 cellular module (`EC25-E`, `-AFX`, `-AUX` or `-J`). Retailers list it as `LG01v2-868` or "LG01v2 indoor private LoRa gateway with server" — the wording "with server" refers to Node-RED, not a LoRaWAN network server.
{% endhint %}

### What the LG01v2 is — and what it is not

The LG01v2 is an **open-source single-channel LoRa gateway** that bridges a private LoRa radio link to an IP network over Ethernet, Wi-Fi or an optional 4G modem. It is intended for simple sensor-to-server links, remote control, telemetry demonstrations and cost-sensitive installations where a handful of LoRa nodes talk directly to the gateway rather than through a LoRaWAN network. Dragino describes it as a single-channel LoRa module "to minimize the cost for private P2P-LoRa network." The gateway runs Debian on a quad-core Cortex-A7 with 512 MB RAM and 4 GB eMMC, so it can also host Node-RED flows that receive LoRa packets, decode them and display dashboards.

![Dragino LG01v2 single-channel LoRa gateway](https://wiki.dragino.com/assets/images/image-20221028134937-1-4de370260aedb1fe321b6590153f64d7.jpeg)

_Dragino LG01v2 single-channel LoRa gateway. The enclosure has one LoRa antenna connector, an Ethernet port, Wi-Fi and an optional cellular modem; the radio is a single-channel transceiver, not a multi-channel LoRaWAN concentrator. Source: Dragino Documentation Center, LG01v2 user manual._

What it is **not**:

* **Not a LoRaWAN gateway.** It cannot complete a LoRaWAN join or forward LoRaWAN uplinks to TTN, AWS, ChirpStack or a private LNS. Dragino's manual repeats this in the introduction and the P2P example notes.
* **Not a multi-channel concentrator.** It receives on one frequency and one spreading factor at a time. A LoRaWAN-style ABP node can be configured to transmit on that single channel, but the gateway is still treating the packet as raw LoRa, not decoding LoRaWAN MAC layers.
* **Not a LoRaWAN network server.** The built-in server is Node-RED, an application/flow server. There is no ChirpStack or TTN Stack.
* **Not an outdoor unit.** No IP rating, surge protection or extended-temperature rating is published.

The LG01v2 is useful when the requirement is narrow and explicit: one-way sensor telemetry from a small number of custom LoRa nodes, a test bench for LoRa modulation settings, or a gateway that runs Node-RED at the edge. It is the wrong choice for a multi-node LoRaWAN deployment because capacity, downlink scheduling and network-server features are absent.

### Variant matrix: which LG01v2 to order

| Order-code element      | Options in the official manual                                                                                                          | What it changes                                                                                    | Retailer codes in the workbook                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Frequency band (`XXX`)  | `868`: 863–870 MHz; `915`: 902–928 MHz                                                                                                  | RF filter and antenna tuning; the radio must be configured to a frequency inside the hardware band | `LG01v2-868`, sometimes listed without a suffix  |
| Cellular option (`YYY`) | None, `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan) | Adds a Mini-PCIe LTE modem and SIM holder; provides WAN or back-up WAN                             | `-EC25-E`, `-E`                                  |
| LoRa configuration      | AT commands over the serial console determine frequency, bandwidth, spreading factor, power, CRC, IQ and sync word                      | A factory image is not pre-tuned to one sensor network; commissioning is required                  | Not encoded in the SKU                           |
| Embedded software       | Debian, Node-RED, no LoRaWAN server                                                                                                     | Determines the application platform only                                                           | "with server" in a retailer title means Node-RED |

**Which one to buy.** Order the 868 MHz variant for Europe and the 915 MHz variant for the Americas, Australia, New Zealand, Asia or other 902–928 MHz jurisdictions, then confirm the exact channel and spreading factor against local radio rules. The EC25 modem is only needed when neither Ethernet nor Wi-Fi is available. Because the radio is single-channel, check the number of sensors: more than a few transmitters on the same channel will collide, and there is no LoRaWAN MAC scheduler to manage retries.

### Official specifications

| Category                          | Specification from the LG01v2 manual                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Processor and memory              | Quad-core Cortex-A7 at 1.2 GHz, 512 MB RAM, 4 GB eMMC                                                                     |
| Linux platform                    | Open-source Debian; Web UI, SSH and serial console                                                                        |
| Wired interface                   | 1 × 10M/100M RJ45 Ethernet                                                                                                |
| Wi-Fi                             | IEEE 802.11 b/g/n, 2.4 GHz; client operation documented; no Wi-Fi AP method is listed in the LG01v2 quick-start section   |
| LoRa radio                        | Single-channel LoRa transceiver; frequency, bandwidth, SF, power and packet format set by AT commands                     |
| Cellular (optional)               | Quectel EC25 LTE module, external 4G antenna; main or back-up WAN                                                         |
| Power                             | 5 V 2 A DC                                                                                                                |
| Operating and storage temperature | −20 to +65 °C                                                                                                             |
| Software features                 | Node-RED built-in, Web UI, SSH, remote.it, package management, auto-update, serial AT command interface                   |
| Not published                     | IP rating, weight, package dimensions, power-consumption table, receive sensitivity table, PoE, GPS, lightning protection |

### Specification conflicts and documentation gaps

| Conflict or gap                                            | What the manual says                                                                                                                        | How to treat it                                                                                                        |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| "Indoor private LoRa gateway with server" retailer wording | The LG01v2 manual's only built-in server is Node-RED                                                                                        | "Server" does not mean LoRaWAN network server; confirm the application requirement before purchase                     |
| Usage of "LoRaWAN" in examples                             | One example uses an LSN50v2 LoRaWAN node in ABP single-frequency mode, but the introduction says LG01v2 cannot connect to a LoRaWAN server  | The example is a raw-LoRa reception workaround, not LoRaWAN compliance. Do not use it for production LoRaWAN           |
| No Wi-Fi access point in quick start                       | LPS8v2 documents a first-boot AP; the LG01v2 quick-start lists Ethernet DHCP, fallback IP and Wi-Fi client, but not an AP                   | Do not plan a first boot over an LG01v2 AP unless the current firmware page shows one. Use Ethernet or the fallback IP |
| Factory reset procedure                                    | The troubleshooting/FAQ entry points to downloading a `dragino-lg01v2-1.7-0210` image and flashing it, rather than only pressing the button | Treat reflash as the last-resort reset; export configuration and back up Node-RED flows first                          |
| SYS LED purpose                                            | The LED table labels SYS but does not give a functional definition as detailed as the LPS8v2                                                | Use the Web UI Home/System Status pages for health checks                                                              |
| Packing list not in the reviewed manual                    | The manual's Order Info gives codes but no complete box contents list                                                                       | Ask the reseller which antenna, power adapter and mounting parts are included                                          |

### Retailer listings recorded in the workbook (18 December 2026)

| Retailer                | Retailer SKU                                             | Price recorded                              | VAT treatment in the workbook | Interpretation                                                     |
| ----------------------- | -------------------------------------------------------- | ------------------------------------------- | ----------------------------- | ------------------------------------------------------------------ |
| IoT-Shop                | No manufacturer SKU shown                                | €106.98                                     | Price includes VAT            | Basic LG01v2 listing; confirm band and cellular option             |
| Antratek                | `LG01v2-868`                                             | €117.81 including VAT; €99.00 excluding VAT | Both figures recorded         | EU868, non-cellular version                                        |
| Additional workbook row | "Dragino LG01v2 Indoor Private LoRa Gateway with Server" | See the workbook row                        | Varies by retailer            | Treat as the same LG01v2 family; "server" is Node-RED, not LoRaWAN |

Retailer codes are not Dragino order codes, and a listing that omits the band should not be ordered without confirmation. Prices are historical snapshots for comparison and exclude shipping, duties and accessories unless the listing says otherwise.

### LEDs, button, interfaces and first access

The LG01v2 has four status indicators: **Power** (red, solid when powered), **ETH** (RGB, blinks green when the Ethernet link is active), **SYS** (purpose not expanded in the LED table) and **Wi-Fi** (shows Wi-Fi client state). The manual describes the same two-stage button behaviour as the rest of this Dragino family: hold **4–5 seconds** to reload the network configuration and initialise Wi-Fi (the ETH LED blinks blue), and hold **more than 10 seconds** to restore factory settings (the ETH LED becomes solid blue).

There is no documented first-boot Wi-Fi access point for the LG01v2. The practical commissioning paths are:

1. **Ethernet with DHCP** — connect the RJ45 port to a router, look up the leased address in the router's client list, then browse to the address. The manual shows a DHCP client table as an example.
2. **Fallback IP** — set a PC Ethernet interface to IP `172.31.255.253`, mask `255.255.255.252`, gateway `172.31.255.254`, connect the PC to the gateway's Ethernet port, and browse to `http://172.31.255.254/`.
3. **Wi-Fi client** — after the gateway has joined an upstream access point, use the DHCP address shown by the router.
4. **Serial console** — the AT-command interface described below, when the network configuration is broken.

![LG01v2 DHCP client table showing a newly connected gateway](https://wiki.dragino.com/assets/images/image-20220622100129-1-60f050209dbe419105f8cba8a57ce1f2.png)

_The LG01v2 is found by its DHCP lease on first connection. The manual lists Ethernet DHCP, fallback IP and Wi-Fi client as the access methods; unlike the LPS8v2, it does not document a first-boot access point. Source: Dragino Documentation Center, LG01v2 quick start._

![LG01v2 fallback IP settings](https://wiki.dragino.com/assets/images/image-20230107084650-2-833e7c289858d26ff1a60758fa7361b9.png)

_The LG01v2 fallback-IP page and PC addressing. Use 172.31.255.253/30 on the PC and 172.31.255.254 as the gateway; this is the recovery route when DHCP is unavailable. Source: Dragino Documentation Center, LG01v2 section 2.1.1._

The default Web login is **root / dragino**. SSH on port 22 also uses `root / dragino`. Change both passwords at commissioning. The Web UI has a compact menu: Home, Network → Wi-Fi and System Status, System → System Overview, Backup/Restore, System General, Remote.it and Package Management, plus the built-in Node-RED launcher.

![LG01v2 Web UI login page](https://wiki.dragino.com/assets/images/image-20230506115438-13-b786a84178fe0b21e3cd620cfb66f69a.png)

_The LG01v2 Web UI login. The default credentials are root / dragino; only root has SSH access. Source: Dragino Documentation Center, LG01v2 section 2.1.2._

### Step-by-step commissioning

#### Step 1 — Establish management access

Connect Ethernet to a DHCP router and find the lease, or use the 172.31.255.253/30 fallback path. Log in at the Web UI and record the firmware version, hardware revision, MAC address and the IP address you will allocate permanently. If the site uses a managed switch, create a DHCP reservation so the address survives power cycles.

#### Step 2 — Configure the WAN path

The default WAN is Ethernet DHCP. For Wi-Fi, open **Network → Wi-Fi**, survey for the upstream access point, enter the passphrase and apply. For an EC25 model, insert the Micro SIM while powered off, reboot, open the cellular page, enter the carrier APN (it cannot be empty), select main or back-up WAN, and confirm the Home page reports Internet. A green tick means the interface has Internet, a yellow tick means it has an IP address but is not the active route, and a red cross means no connection.

#### Step 3 — Open the built-in Node-RED

The manual calls the built-in application server **Node-RED**. Open **System → Built-in Server**, then launch Node-RED at `http://<hostname>:1880` or `http://<local-IP>:1880`. The manual's example uses a hostname such as `dragino-54ff12`. Node-RED is the only server on the LG01v2; there is no LoRaWAN network server to log in to.

![LG01v2 built-in Node-RED server page](https://wiki.dragino.com/assets/images/image-20230506113737-9-765e5197fbbbe0bf7c2fadd89bcb0d2d.png)

_The LG01v2 built-in server page. Node-RED provides flows, dashboards and MQTT/HTTP integrations, but it does not turn the gateway into a LoRaWAN network server. Source: Dragino Documentation Center, LG01v2 built-in server section._

#### Step 4 — Configure the LoRa radio over serial

The LG01v2's LoRa module is configured with **AT commands**, not through a LoRaWAN page. The manual's procedure is: SSH to the gateway as `root`, run `minicom -s`, select the serial device `/dev/ttyUSB0`, set **9600 baud, 8 data bits, no parity, 1 stop bit**, and open the console. Send `AT+CFG` to print every current parameter. The documented parameters include:

| AT command                  | Meaning in the manual                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------- |
| `AT+FRE=<tx>,<rx>`          | Transmit and receive frequency in MHz, for example `904.100,904.100`                          |
| `AT+GROUPMOD=<n>`           | Group mode for the radio module                                                               |
| `AT+BW=<tx>,<rx>`           | LoRa bandwidth code, for example `0,0` for 125 kHz                                            |
| `AT+SF=<tx>,<rx>`           | Spreading factor, for example `12,12` or `10,10`                                              |
| `AT+POWER=14`               | Transmit power in dBm                                                                         |
| `AT+CRC=<tx>,<rx>`          | CRC on/off for transmit and receive                                                           |
| `AT+HEADER=<tx>,<rx>`       | Explicit/implicit header mode                                                                 |
| `AT+CR=<tx>,<rx>`           | Coding rate                                                                                   |
| `AT+IQ=<tx>,<rx>`           | IQ inversion, normally `0,0`                                                                  |
| `AT+PREAMBLE=<tx>,<rx>`     | Preamble length, for example `8,8`                                                            |
| `AT+SYNCWORD=<n>`           | `0` private sync word, `1` public LoRaWAN sync word                                           |
| `AT+RXMOD=<timeout>,<mode>` | Receive timeout and reply mode: `0` no ACK, `1` reply including source, `2` ACK `0x00`/`0xFF` |
| `AT+RXDAFORM=<n>`           | `0` hexadecimal display, `1` string display                                                   |

The serial session is the source of truth for the radio configuration; the Web UI does not wrap all of these settings. Record the exact commands used so a replacement gateway can be provisioned identically.

![LG01v2 LoRa module configuration in minicom](https://wiki.dragino.com/assets/images/image-20221029174703-3-4426de712fe5db45de7e5544f119b12f.png)

_Configuring the LG01v2 LoRa module in minicom at 9600 8N1 on `/dev/ttyUSB0`. `AT+CFG` prints the active frequency, bandwidth, spreading factor, power and packet-format settings. Source: Dragino Documentation Center, LG01v2 serial-configuration section._

### Web UI and system reference

| Menu                        | Controls                              | Notes                                              |
| --------------------------- | ------------------------------------- | -------------------------------------------------- |
| Home                        | Interface status and system summary   | Confirm Internet before debugging LoRa             |
| Network → Wi-Fi             | Wi-Fi client survey and credentials   | No first-boot AP is documented                     |
| Network → System Status     | Addresses, routes and interface state | Useful when DHCP changes                           |
| System → System Overview    | Firmware and hardware information     | Record before updates                              |
| System → Backup/Restore     | Configuration archive                 | Back up before changing radio settings or flashing |
| System → System General     | Passwords, time zone, fallback IP     | Change default credentials                         |
| System → Remoteit           | Remote access agent                   | Needs a Remote.it account                          |
| System → Package Management | Core package versions                 | Use to check update level                          |
| System → Built-in Server    | Node-RED launcher                     | Node-RED runs at port 1880                         |

Useful commands and logs from the LG01v2 manual include `systemctl` service checks, `dmesg` for USB/serial device discovery, and the same Debian-style `apt` package workflow described for the LPS8v2. Because the LoRa modem appears as `/dev/ttyUSB0`, a missing serial device after reboot usually means the USB bridge was not enumerated; check `dmesg` before re-running minicom.

### Worked P2P example 1: LA66 shield + Arduino UNO + DHT11

The manual's main example builds a sensing link with a **Dragino LA66 shield** on an Arduino UNO, a DHT11 temperature/humidity sensor and an RGB LED. The sender and the LG01v2 must agree on every radio parameter; otherwise packets arrive as noise or not at all.

1. On the LA66 sender, set the frequency to **868.100 MHz** (or the 915 MHz equivalent for that hardware), bandwidth code `0,0` (125 kHz), spreading factor `12,12`, power `14` dBm, CRC on, explicit header, coding rate 4/5, IQ normal, preamble `8,8`, private sync word `0`, and receive mode `6,0`. The LA66 manual's command list is the authority for syntax.
2. On the LG01v2, set the same frequency, bandwidth, spreading factor, CRC, header, coding rate, IQ and preamble over the serial console, but set the receiver's `AT+RXMOD=65535,2` so it listens continuously and returns an ACK where the example requires one.
3. Send a test string with `AT+SEND=1,hello world,2,3` (or the equivalent command in the current LA66 firmware). The manual's screenshot shows the ACK and the received string in the LG01v2 console.
4. Import the Node-RED flow named **`Log-Temperature-Sensor-and-send-data-to-Node-red.json`**, point its serial or MQTT input to the gateway's device path, and open the dashboard at `http://<local-IP>` to see the plotted temperature.

![LG01v2 Node-RED temperature chart](https://wiki.dragino.com/assets/images/image-20221108180458-11-907f396f61129a940a5a9708a338bd9c.png)

_The LG01v2 Node-RED dashboard plotting temperature received from the LA66 sensor example. The gateway decodes the raw LoRa payload in a flow; it is not using a LoRaWAN network server. Source: Dragino Documentation Center, LG01v2 section 5.2._

This example is best treated as a laboratory reference. It proves the radio link and the Node-RED pipeline, but it does not provide LoRaWAN join security, adaptive data rate, roaming or multi-gateway handover.

### Worked P2P example 2: Arduino LoRa shield

The manual also documents an Arduino LoRa shield sender using the **LoRa.h** style library. Set the library's frequency to `868.1` MHz (or the regional equivalent), bandwidth `125E3`, spreading factor `SF12`, coding rate `4/5`, sync word `0x12` (public), and transmit a small text frame. Match all of those values on the LG01v2's AT interface. If the library sends a different preamble length or header mode, packets will not appear in the console. The example is useful for checking whether a third-party Arduino library is compatible before investing in a custom sensor board.

### Worked example 3: a LoRaWAN node in ABP single-frequency mode

Dragino includes an example that tunes an **LSN50v2 LoRaWAN end node** to a single frequency and spreading factor so the LG01v2 can receive its raw payload. The node is put in ABP mode (`AT+NJM=0`), ADR off (`AT+ADR=0`), data rate 0 (`AT+DR=0`; the manual notes DR3 for 915 MHz), channel set to 868.100 MHz (`AT+CHS=868100000`), a device address such as `FFFFF111` (`AT+DADDR=FFFFF111`), and a status interval of 300000 ms (`AT+TDC=300000`). The sync word is set to public (`1`) and the radio is saved/reloaded with `ATZ`.

On the LG01v2 side, the radio settings must match the node's single channel. The Node-RED flow **`LG01v2_LSN50v2_S31.json`** includes a **LoRaWAN Packet Decrypter** node that takes the raw frame and decrypts the application payload using the ABP **NwkSKey** and **AppSKey**. The manual shows the decrypted fields and a dashboard.

**Do not read this as LoRaWAN gateway support.** The node is transmitting a LoRaWAN-format frame on a fixed channel; the LG01v2 is receiving raw LoRa and Node-RED is decoding the bytes. There is no join procedure, no MAC command handling, no downlink scheduling and no compliance with a LoRaWAN network server. For a real LoRaWAN deployment, use a multi-channel gateway and a supported LNS.

### Power, radio range and capacity planning

The LG01v2 is specified for **5 V 2 A DC** and an operating range of **−20 to +65 °C**. The manual does not publish a power-consumption table, so a UPS or solar budget must start from a measured draw. A conservative planning assumption for a 5 V/2 A adapter is 10 W nameplate, but the average draw of the Linux host plus a single-channel radio is usually lower; measure it with a USB power meter during boot, idle and continuous reception before sizing a battery. For example, a 12 V 7 Ah battery is nominally 84 Wh; after 80% usable depth and a conservative 85% DC-DC efficiency, about 57 Wh is available. At an assumed 4 W average (not a published figure), that is roughly 14 hours. Add derating for cold temperature if the gateway is installed in an unheated cabinet.

Radio range is governed by spreading factor and surroundings. SF12 at 125 kHz has the longest theoretical link but also the longest airtime and the greatest collision exposure on a single channel. A 20-byte payload at SF12 occupies several hundred milliseconds; with many sensors, the channel saturates quickly. Keep the sensor population small, stagger transmit intervals, and avoid using SF12 for mains-powered devices that could use SF9. The manual gives no certified range figure; treat vendor demonstrations as line-of-sight, favourable-weather results.

Because the LG01v2 is single-channel, capacity planning is simple arithmetic: if each sensor transmits for `T` seconds every `P` seconds, the channel utilisation is the sum of `T/P` over all sensors. Keep it well below 20–30% to leave margin for retries and interference. With SF12 and a 1-second packet every 10 minutes, one sensor uses 0.17% of the channel; ten sensors use 1.7%; a sensor sending every 10 seconds would use 10% on its own. Those are illustrative figures, not manual specifications, but they show why long intervals matter.

### Deployment scenarios

| Scenario                                           | Fit with LG01v2                                                 | Main limitation                                                      |
| -------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| Single soil-moisture sensor and Node-RED dashboard | Good: one channel, one sensor, private sync word                | No LoRaWAN join or remote provisioning                               |
| Remote switch or relay control with ACK            | Possible with `RXMOD=65535,2` and matched firmware              | Single-channel collisions; no guaranteed delivery under interference |
| LoRaWAN sensor fleet                               | Poor: choose LPS8v2, LPS8N, LG308N or DLOS8N                    | LG01v2 cannot register with a LoRaWAN server                         |
| Classroom demonstration of LoRa parameters         | Excellent: serial console exposes frequency, SF, BW and power   | Requires manual AT-command discipline                                |
| Cellular-only telemetry site                       | Possible with EC25-E and Node-RED at the edge                   | Carrier NAT, SIM data costs, no local network server                 |
| Production building automation                     | Not recommended without an application-level reliability design | Linux host and Node-RED need patching and backup                     |

### Acceptance testing, maintenance and firmware recovery

Acceptance should prove the entire chain, not just that the gateway pings. Power the LG01v2 from the intended adapter, confirm the Ethernet/Wi-Fi/cellular route, verify NTP time, open minicom and capture `AT+CFG`, send at least 100 packets from the chosen sender at the intended interval, and confirm in Node-RED that every packet arrives with the expected payload and no unexplained drops. Then stop the sender, reboot the gateway, and confirm the radio settings persisted. Record the AT-command set, the Node-RED flow export, the IP reservation and the SIM APN.

Back up the system configuration from **System → Backup/Restore**, and export the Node-RED flow as JSON. The automatic update system runs on the Debian host; schedule updates and recheck the AT settings afterwards. The manual's factory-reset route for the LG01v2 is a reflash with the **`dragino-lg01v2-1.7-0210`** image rather than only a button press. That image is a last resort: export the backup and Node-RED flows first, and confirm that the image matches the `868` or `915` hardware. An image for the wrong band can leave the unit with a frequency plan it cannot legally or effectively use.

### Troubleshooting

| Symptom                                     | Likely cause and documented remedy                                                                                                  |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Cannot find the gateway on the LAN          | Check the DHCP lease, then use the fallback PC address 172.31.255.253/30 and browse to 172.31.255.254; check the firewall and cable |
| Web login fails                             | Default is root / dragino; if changed and lost, use the serial console or reflash after a backup                                    |
| Node-RED does not open                      | Confirm the gateway has Internet/LAN address and open the Built-in Server page; use the local IP at port 1880                       |
| `minicom` cannot open the port              | Confirm `/dev/ttyUSB0` exists with `dmesg`; check baud 9600, 8N1, no flow control                                                   |
| AT commands return no response              | The adapter may be on another tty, flow control may be enabled, or the module is unpowered; reboot and check `dmesg`                |
| Sender packets do not appear                | Frequency, bandwidth, SF, CRC, header, preamble and sync word must all match; verify both ends with their configuration printouts   |
| LG01v2 receives but ACK is missing          | The example uses `AT+RXMOD=65535,2`; confirm the sender's confirmation mode and that the receive window is long enough for the ACK  |
| Packets arrive corrupted                    | Check antenna band, supply voltage, IQ inversion and CRC; reduce distance for a bench test                                          |
| A LoRaWAN node joins but traffic is ignored | Expected: LG01v2 is not a LoRaWAN gateway. The ABP single-channel example only receives raw frames                                  |
| Node-RED flow stops after reboot            | Export the flow, check the flow startup state and the service log; large flows can exhaust the 512 MB RAM                           |
| 4G does not connect                         | Verify SIM, APN, antenna and modem band; check the modem log and whether the EC25 variant matches the carrier                       |
| Configuration lost after power cycle        | Save/apply settings, export backup, and check the power supply brown-out behaviour                                                  |

### Downloads and official resources

| Resource                        | Where to find it                                                                                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LG01v2 user manual              | Dragino Documentation Center: [https://wiki.dragino.com/docs/LoRaWAN-Gateway/single-channel/lg01v2/](https://wiki.dragino.com/docs/LoRaWAN-Gateway/single-channel/lg01v2/) |
| LG01v2 firmware recovery image  | `dragino-lg01v2-1.7-0210` linked from the manual                                                                                                                           |
| LA66 shield and adapter manuals | Dragino Documentation Center, LA66 product pages                                                                                                                           |
| Node-RED example flows          | `Log-Temperature-Sensor-and-send-data-to-Node-red.json` and `LG01v2_LSN50v2_S31.json`, linked in the LG01v2 examples                                                       |
| Dragino Documentation Center    | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                     |
| Dragino downloads               | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                   |
| Dragino GitHub                  | [https://github.com/dragino](https://github.com/dragino)                                                                                                                   |

### Frequently asked questions

**Can the LG01v2 connect to The Things Network?** No. Dragino's manual says it cannot register with TTN, AWS, ChirpStack or other LoRaWAN servers. It is a P2P LoRa gateway. Use a multi-channel gateway for TTN.

**Why does the product page say "with server"?** The built-in server is Node-RED, an application flow server. It is not a LoRaWAN network server.

**How many sensors can it receive?** There is no hard vendor number, but one radio listens on one channel and one spreading factor at a time. Plan for a small number of low-duty-cycle senders and keep channel utilisation low. A fleet of LoRaWAN nodes needs a multi-channel gateway.

**What is the difference between `AT+SYNCWORD=0` and `1`?** The manual describes `0` as private and `1` as public. A private sender and receiver must share the selected value; a LoRaWAN node generally uses the public value.

**How do I get the gateway EUI for TTN?** You do not. The LG01v2 is not registrable as a LoRaWAN gateway. It has no LoRaWAN gateway EUI workflow in its manual.

**Can I run Node-RED flows without Internet?** Yes, provided you can reach the gateway's LAN address and Node-RED is running on the local host. The gateway does not need cloud access for local P2P reception, although time sync and updates require Internet.

**Is there a Wi-Fi access point for first boot?** The reviewed manual does not document one. Use Ethernet DHCP, the 172.31.255.254 fallback address, Wi-Fi client after configuration, or the serial console.

**What power supply does it need?** 5 V 2 A DC. The manual does not publish a consumption table, so measure the actual load if the unit will run from a battery or PoE splitter.

**Does the LG01v2 support LoRaWAN downlinks?** No. It can send arbitrary LoRa P2P packets and ACKs through the AT interface, but it does not implement LoRaWAN MAC scheduling or network-server downlink queues.

**Can the ABP single-frequency example be used in production?** Only as a custom private link, not as a compliant LoRaWAN network. There is no join, no MAC command handling and no multi-channel reception. Use it for bench experiments and migrate to a real gateway for deployment.

**What is `RXMOD=65535`?** In the example it means the receiver listens continuously with the maximum timeout; the second parameter selects reply/ACK behaviour. Match the sender and receiver modes exactly.

**How do I restore a bricked unit?** Download the correct `dragino-lg01v2-1.7-0210` image, follow Dragino's image-flash instructions, and restore the configuration and Node-RED flow backups you exported.

### Security and reliability for a private P2P link

A P2P LoRa gateway has no LoRaWAN join server, no network-session keys generated by the gateway and no MAC-layer replay protection from a network server. Treat the radio payload as an untrusted byte string. If the application needs authenticity or confidentiality, add an application-layer scheme: a short HMAC over the payload with a key stored in the sensor and in the Node-RED flow, a monotonic counter to reject replays, and encryption such as AES-CTR where the payload contains personal or commercially sensitive data. The private sync word is not encryption; it only separates your packets from neighbouring networks on the same frequency.

Keep the gateway off the public Internet. Put Node-RED and SSH behind a VPN, restrict the management VLAN to known administrators, replace the default root password, disable unused services and export backups before every firmware change. Because the radio is single-channel, design for loss: send each reading two or three times with a sequence number, allow the receiver to de-duplicate, and alarm when no packet has arrived within three expected intervals. In Node-RED, use a `trigger` node for the watchdog, a `function` node for HMAC and sequence checks, and a persistent context store if counters must survive reboots. These measures do not turn the LG01v2 into LoRaWAN, but they make a small private link operationally predictable and safer against casual interference.

### References and validation

This page was written from the Dragino Documentation Center LG01v2 user manual (introduction, specifications, LED and button description, access methods, Web UI, built-in Node-RED server, serial/AT-command configuration, LA66 and Arduino examples, the ABP single-frequency example, order information and troubleshooting) and cross-checked against the LG01v2 retailer rows in the workbook. No LG01v2 was powered, configured or tested. The central product limitation is preserved exactly: it is a single-channel P2P LoRa gateway and is not a LoRaWAN gateway. Other gaps are labelled: no Wi-Fi access-point method is documented, no complete packing list or power-consumption table is published, and the factory-reset route is an image reflash. Values the manual does not publish are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [LG308N indoor gateway](dragino-lg308n-indoor-gateway.md) · [LoRaWAN IoT Kit v3](dragino-lorawan-iot-kit-v3.md) · [RAK7268CV2 WisGate Edge Lite 2](../rakwireless/rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
