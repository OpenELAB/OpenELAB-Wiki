---
description: >-
  Engineering and deployment guide for the RAK7268V2 WisGate Edge Lite 2, the
  non-LTE indoor 8-channel LoRaWAN gateway: official SX1302 specifications,
  variant and PoE power options, Wi-Fi AP and Ethern
keywords:
  - RAK7268V2
  - WisGate Edge Lite 2
  - RAK7268V2 non-LTE
  - RAK7268V2 datasheet
  - RAK7268V2 specifications
  - RAK7268V2 quick start
  - RAK7268V2 PoE
  - RAK7268CV2 difference
  - indoor LoRaWAN gateway
  - 8 channel LoRaWAN gateway
  - SX1302 gateway
  - WisGateOS 2 gateway
  - RAK7268V2 setup
  - RAK7268V2 installation
  - LoRaWAN gateway PoE 802.3af
  - RAK7268V2 default IP
  - RAK7268V2 troubleshooting
---

# RAK7268V2 WisGate Edge Lite 2: Non-LTE Specs, PoE, Setup and Deployment

{% hint style="info" %}
**Exact model and source cautions:** This guide is about the **RAK7268V2 WisGate Edge Lite 2**, the **non-LTE** indoor eight-channel LoRaWAN gateway. It is **not** the **RAK7268CV2**, which adds a built-in LTE Cat 4 modem and is covered by the existing OpenELAB RAK7268CV2 page. RAKwireless publishes a combined **RAK7268V2/RAK7268CV2 datasheet**, so values must be read against the exact variant: **PoE (IEEE 802.3af, 36–57 V DC) is supported by all models**, while **12 V DC 1 A** and **9–24 V DC** appear only on selected models and the **RAK7268CV2-V** uses **9–36 V DC**. The NanoSIM slot is present on all models but **functional only on LTE-enabled versions**, and the LTE LED is functional only on the RAK7268CV2. RAKwireless does not publish the DC plug dimensions, polarity or adapter current rating in the reviewed pages; confirm the power variant and connector with the seller before ordering or applying power. The PoE switch or injector is **not included** in the shipment.
{% endhint %}

### What the RAK7268V2 WisGate Edge Lite 2 is — and what it is not

The RAK7268V2 WisGate Edge Lite 2 is an **indoor, eight-channel LoRaWAN gateway** in the RAK Edge Series. It is built around a **Semtech SX1302 Mini PCIe concentrator card** on an **MT7628** host with **128 MB DDR2 RAM**, and it runs **WisGateOS 2** — an OpenWrt-based gateway operating system with a Web UI, a built-in network server, packet-forwarder and Basics Station modes, extension add-ons and **WisDM** fleet management.

Its distinguishing feature inside the Edge Lite 2 family is the **absence of a cellular modem**. The RAK7268V2 reaches the Internet through its **10/100 Mbps Ethernet port** (which also accepts **PoE**) or its **2.4 GHz Wi-Fi** radio. The sibling **RAK7268CV2** has the same enclosure, radio layout and software but adds a **built-in LTE Cat 4** module; the **RAK7268CV2-V** is a US915 variant with an SX1303 card. If your site needs cellular backhaul, this is the wrong page: read the RAK7268CV2 guide instead. If you have wired Ethernet or Wi-Fi, the RAK7268V2 is the simpler, lower-cost choice, and its PoE support removes the need for a separate power supply at the mounting point.

The gateway is a **network element**, not a sensor, logger or application platform on its own. In **Built-in Network Server** mode it can host a modest local LoRaWAN network. In **Packet Forwarder** or **Basics Station** mode it forwards frames to an external LNS such as TTN, ChirpStack, AWS IoT Core for LoRaWAN or another compatible platform. It has no battery, no GPS, no cellular modem and no weatherproof enclosure: its **IP30** plastic housing is for protected indoor locations only.

| Requirement       | RAK7268V2 (this page)                        | RAK7268CV2 (related page)                          | Practical consequence                                       |
| ----------------- | -------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| Cellular backhaul | Not included                                 | Built-in LTE Cat 4                                 | Choose the CV2 only if LTE is genuinely needed              |
| SIM slot          | Physically present, not functional           | Functional                                         | A SIM inserted in a RAK7268V2 will not bring up a WAN       |
| LoRa concentrator | SX1302 Mini PCIe, 8 channels                 | SX1302; SX1303 on the CV2-V US915 variant          | Confirm the card fitted for fine-timestamp use cases        |
| Ethernet          | 10/100 Mbps, PoE 802.3af 36–57 V DC          | Same                                               | PoE works on both; a PoE switch or injector is not included |
| Power input       | PoE; 12 V 1 A or 9–24 V depending on variant | 12 V or 9–24 V; CV2-V 9–36 V                       | Read the label; the datasheet lists several options         |
| Wi-Fi             | 2.4 GHz 802.11b/g/n, integrated antenna      | Same                                               | AP enabled by default for commissioning                     |
| LoRa antenna      | External RP-SMA                              | Same                                               | Fit a regional antenna before powering the radio            |
| LTE antennas      | None                                         | Internal or external MAIN/AUX depending on variant | Two additional LTE antennas on external-LTE CV2 models      |
| Enclosure         | IP30 PC+ABS, 0.3 kg                          | Same                                               | Protected indoor use only                                   |
| Software          | WisGateOS 2, WisDM, extensions               | Same                                               | Same operating system and feature set                       |

### Edge Lite 2 variant and selection guide

| Decision                              | Select this option when                                                          | Check before purchase                                           |
| ------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| RAK7268V2 non-LTE                     | Ethernet or Wi-Fi backhaul is available and cellular is unnecessary              | Exact order code and power variant                              |
| RAK7268CV2                            | LTE Cat 4 backhaul, or LTE failover, is required                                 | Modem module (EG95-E/NA, EC25-J/AU/E) and its regional bands    |
| RAK7268CV2 with external LTE antennas | The cabinet or room attenuates cellular signals and external antennas are needed | MAIN/AUX RP-SMA ports and the two extra LTE antennas in the box |
| RAK7268CV2-V                          | US915 site needing the SX1303 card (EG95-NA only, 9–36 V DC)                     | Confirm the `-V` suffix and the US915 frequency plan            |
| PoE power                             | A PoE switch or injector is available at the mounting point                      | IEEE 802.3af compatibility, 36–57 V DC input, cable class       |
| 12 V DC adapter                       | A wall outlet is near the mounting point                                         | Only selected variants; adapter included per package list       |
| 9–24 V DC supply                      | An existing 24 V site supply is available                                        | Only selected variants; confirm the DC connector                |
| Built-in Network Server               | A small local network should run without an external LNS                         | Device count, keys, backup and application features             |
| Packet Forwarder                      | TTN, ChirpStack or another external LNS owns the devices                         | Protocol, gateway EUI, region and channel plan                  |
| Basics Station                        | The LNS expects secure WebSocket, LNS or CUPS provisioning                       | Trust chain, certificate expiry and clock accuracy              |

### Official hardware and radio specifications

The values below are from the official RAK7268V2/RAK7268CV2 WisGate Edge Lite 2 datasheet. Where a value is variant-dependent or not published, that is stated rather than inferred.

| Parameter                       | Official value                                                                                                            | Deployment note                                                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Models covered by the datasheet | RAK7268V2, RAK7268CV2, RAK7268CV2-V                                                                                       | Read every value against your exact variant                            |
| Processor and memory            | MT7628, 128 MB DDR2 RAM                                                                                                   | Embedded gateway processor; not a general-purpose server               |
| LoRa concentrator               | SX1302 Mini PCIe card, 8 channels (RAK7268V2/RAK7268CV2); SX1303 Mini PCIe card, 8 channels, US915 on RAK7268CV2-V        | Confirm the fitted card on the delivered unit                          |
| LoRa bands                      | EU868, IN865, RU864, US915, AU915, KR920, AS923-1/2/3/4, EU433, CN470                                                     | Regional firmware and antenna must match the deployment country        |
| LoRa TX power                   | 27 dBm maximum                                                                                                            | Regional limits may reduce the usable setting                          |
| LoRa RX sensitivity             | −139 dBm minimum                                                                                                          | Datasheet minimum; real performance depends on SF, bandwidth and noise |
| LoRa antenna                    | External, RP-SMA connector                                                                                                | Antenna gain is not stated in the gateway datasheet                    |
| Wi-Fi                           | IEEE 802.11b/g/n, 2.4 GHz, channels 1–13, 2.400–2.4835 GHz                                                                | Integrated PCB antenna                                                 |
| Wi-Fi TX power                  | Per chain: 19 dBm @ 802.11b 1/11 Mbps; 18 dBm @ 802.11g 6 Mbps; 16 dBm @ 54 Mbps; 18–15 dBm @ 802.11n                     | “The max power maybe different depending on local regulations”         |
| Wi-Fi RX sensitivity (typical)  | −95 dBm @ 802.11b 1 Mbps to −68 dBm @ 802.11n MCS7 HT40                                                                   | Datasheet typical values                                               |
| Cellular                        | Optional; NanoSIM 12 × 9 × 0.67 mm; EG95-E, EG95-NA, EC25-J, EC25-AU, EC25-E — **only with RAK7268CV2**; EG95-NA on CV2-V | Not present on the RAK7268V2                                           |
| Power — PoE                     | IEEE 802.3af, 36–57 V DC — **supported by all models**                                                                    | PoE switch/injector not included                                       |
| Power — DC                      | 12 V DC 1 A on selected models; 9–24 V DC on selected models; 9–36 V DC on RAK7268CV2-V                                   | Confirm your exact variant                                             |
| Power consumption               | 3 W typical                                                                                                               | No maximum figure published in the reviewed datasheet                  |
| Antennas                        | LoRa external RP-SMA; Wi-Fi integrated PCB; LTE internal or external (RP-SMA) depending on model                          | LTE antenna hardware applies to CV2 models only                        |
| Ingress protection              | IP30                                                                                                                      | Protected indoor installation only                                     |
| Enclosure material              | Plastic (PC+ABS)                                                                                                          | Do not drill additional holes                                          |
| Weight                          | 0.3 kg                                                                                                                    | Gateway only                                                           |
| Dimensions                      | 166 × 127.5 × 36 mm                                                                                                       | Gateway only, no antenna and no bracket                                |
| Operating temperature           | −10 to +55 °C                                                                                                             | Check cabinet thermal rise                                             |
| Storage temperature             | −10 to +65 °C                                                                                                             | Observe before transport or storage                                    |
| Humidity                        | 0–95% RH non-condensing, operating and storage                                                                            | Prevent condensation                                                   |
| Installation method             | Desktop, wall-mount, 14 mm, 16 mm and 24 mm rails (brackets included)                                                     | Wall mount uses a 5 mm drill bit and three holes                       |
| Certifications listed           | ANATEL, CE, ISED, ICASA, FCC, JRL, JTBL, KC, RCM, REACH, RoHS, RSM, UKCA, WPC (region- and variant-dependent)             | Match the certificate to the exact order code                          |

| Interface or indicator | Official description                                                             | What the installer should check                        |
| ---------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------ |
| DC 12 V / DC 9–24 V    | Power input (variant-dependent)                                                  | Confirm the label on the unit and the supplied adapter |
| ETH (PoE)              | 10/100 Mbps Ethernet; PoE lets the gateway receive power and data over one cable | Verify IEEE 802.3af PSE capability and cable class     |
| Console                | USB Type-C port for debugging and maintenance                                    | Reserve for service work                               |
| Reset                  | Short press reboots; long press ≥5 seconds performs a factory reset              | Factory reset erases configuration; back up first      |
| NanoSIM                | Slot available on all models but **functional only on LTE-enabled versions**     | Inactive on RAK7268V2                                  |
| TF card                | Pre-installed **32 GB** microSD for log storage and uplink frame buffering       | **Do not eject the SD card during installation**       |
| LEDs                   | PWR, LoRa, WLAN, LTE (CV2 only), Breathing LED, ETH                              | See the LED table below                                |
| LoRa connector         | RP-SMA LoRa antenna connector                                                    | Fit the antenna before applying power                  |
| MAIN / AUX             | LTE antenna connectors on models with external LTE antennas only                 | Not present on RAK7268V2                               |

#### LED indicator behaviour

| LED           | Status                                      | Meaning                                                               |
| ------------- | ------------------------------------------- | --------------------------------------------------------------------- |
| PWR           | On / Off                                    | Gateway powered on / powered off                                      |
| LoRa          | On / Off / Flashing                         | Module active / inactive / transmitting or receiving LoRa packets     |
| WLAN          | On / Off / Flashing                         | Wi-Fi enabled (AP or STA) / disabled / data transmitting or receiving |
| LTE           | Slow flash 1 (200 ms bright / 1800 ms dark) | Searching for network, unregistered (functional only in RAK7268CV2)   |
| LTE           | Slow flash 2 (1800 ms bright / 200 ms dark) | Idle, registered to network (RAK7268CV2 only)                         |
| LTE           | Quick flash (125 ms bright / 125 ms dark)   | Data transmitting or receiving (RAK7268CV2 only)                      |
| ETH           | On / Off / Flashing                         | Link up / link down / data transmitting and receiving                 |
| Breathing LED | Green slow blinking                         | Booting                                                               |
| Breathing LED | Blue slow blinking                          | Normal: WAN online and gateway process running                        |
| Breathing LED | Red fast blinking                           | Abnormal: WAN offline or gateway process failed                       |

The breathing-light behaviour can be customised through WisGateOS 2 extensions, as described in the RAKwireless extensions documentation.

![RAK7268V2 WisGate Edge Lite 2 indoor gateway](https://images.docs.rakwireless.com/wisgate/rak7268-v2/rak7268v2.png)

_The RAK7268V2 WisGate Edge Lite 2 in its indoor IP30 PC+ABS enclosure. The non-LTE RAK7268V2 has a single external RP-SMA LoRa connector and an integrated Wi-Fi antenna; the LTE antenna connectors exist only on LTE variants. Source: RAKwireless RAK7268V2/RAK7268CV2 datasheet._

![RAK7268V2 block diagram](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/block-diagram-without-lte.png)

_RAK7268V2 (non-LTE) block diagram: MT7628 host, SX1302 LoRa concentrator, 2.4 GHz Wi-Fi and the Ethernet/PoE path, with no cellular modem. Source: RAKwireless RAK7268V2/RAK7268CV2 datasheet._

![RAK7268V2 12 V power interfaces](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/interfaces.png)

_The 12 V DC variant interface layout: DC input, ETH (PoE) port, USB Type-C console, reset, microSD card and LEDs. The 9–24 V DC variant has a different DC input arrangement. Source: RAKwireless RAK7268V2/RAK7268CV2 datasheet._

![RAK7268V2 package contents](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/package-lists.png)

_Official package contents for the RAK7268V2/RAK7268CV2 family: gateway, LoRa antenna, power supply adapter, mounting bracket, screw kit and user manual. Models with external LTE antennas add two LTE antennas; the PoE switch or injector is not included. Source: RAKwireless RAK7268V2 installation guide._

![RAK7268V2 wall bracket mounting](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/wall_bracket_mounting.png)

_Wall mounting uses a 5 mm drill bit and three holes with expansion plugs. The same bracket also supports ceiling mounting and T-shaped rails of 14, 16 and 24 mm width. Source: RAKwireless RAK7268V2 installation guide._

![RAK7268V2 Ethernet access](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/4.via-wan-port.png)

_Direct Ethernet access to the gateway's ETH (PoE) port. With no DHCP server on the link, the gateway uses a link-local address derived from the last four bits of its MAC address. Source: RAKwireless RAK7268V2 quick start guide._

### Variant and claim validation

| Item                        | Official evidence                                                                                 | Conflict or limitation                                                                                   | Action                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| RAK7268V2 versus RAK7268CV2 | Datasheet describes V2 as Non-LTE and CV2 as built-in LTE Cat 4                                   | The datasheet, quick start and installation guide cover both models together, and many images are shared | Read the printed model and order code; verify that the carton is the non-LTE V2    |
| NanoSIM slot                | Present on all models, functional only on LTE versions                                            | A RAK7268V2 still has a physical SIM slot and a printed LTE LED position                                 | Do not buy a SIM for a RAK7268V2; the slot is inactive                             |
| Power input                 | List includes PoE 36–57 V DC (all models), 12 V 1 A (selected), 9–24 V (selected), 9–36 V (CV2-V) | The label and adapter must match the delivered variant                                                   | Confirm the exact power option on the invoice and label before connecting a supply |
| PoE availability            | Datasheet and installation guide state PoE support                                                | A PoE switch or injector is not included                                                                 | Budget for a compatible 802.3af PSE                                                |
| Antenna arrangements        | LoRa is external RP-SMA on all; LTE internal or external depends on model                         | Some illustrations show LTE MAIN/AUX connectors                                                          | RAK7268V2 has no LTE connectors                                                    |
| DC connector and polarity   | Not published in the reviewed pages                                                               | Wrong plug could damage the unit                                                                         | Use the supplied adapter or confirm with the seller                                |
| Power consumption           | 3 W typical                                                                                       | No maximum or peak figure is published                                                                   | Use the typical value only for rough budgeting, allow headroom for TX bursts       |
| Default IP addresses        | Wi-Fi AP: 192.168.230.1; Ethernet: 169.254.X.X derived from the MAC                               | The link-local address is not fixed; it is per-unit                                                      | Read the MAC and derive the address, or use the AP first                           |
| SD card resilience          | 32 GB card pre-installed for logs and frame buffering                                             | Capacity may be consumed by logs                                                                         | Monitor card health; never eject during installation                               |
| FCC exposure                | Minimum 20 cm separation between radiator and body                                                | A desk-level install can violate this                                                                    | Mount at least 20 cm from users in normal operation                                |

### Package contents and required extras

The official package contents list for the RAK7268V2/RAK7268CV2 states: **1 × gateway, 1 × LoRa antenna, 1 × power supply adapter, 1 × mounting bracket, 1 × screw kit for mounting and 1 × user manual**. The list carries a note that **package contents may vary depending on the purchased version**, and that models with external LTE antennas include **two additional LTE antennas**. The installation guide also warns that a PoE switch or injector is **not included in the shipment**.

| Item                           | Status                          | Notes                                                        |
| ------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| RAK7268V2 gateway              | Included                        | Confirm non-LTE model and power variant                      |
| LoRa antenna                   | Included                        | RP-SMA; confirm the regional band                            |
| Power supply adapter           | Included per package list       | 12 V or 9–24 V depending on variant; confirm plug            |
| Mounting bracket and screw kit | Included                        | Wall, ceiling and 14/16/24 mm rail mounting                  |
| User manual                    | Included                        | Quick-start leaflet; full documentation is online            |
| LTE antennas                   | Only on external-LTE CV2 models | Not applicable to RAK7268V2                                  |
| Ethernet cable (RJ-45)         | Not included                    | Required for Ethernet access and PoE                         |
| PoE switch or PoE injector     | Not included                    | Required to power the gateway by PoE                         |
| nanoSIM card                   | Not applicable                  | Slot inactive on RAK7268V2                                   |
| Computer for configuration     | Not included                    | Windows, macOS or Linux with Wi-Fi or Ethernet and a browser |

### Backhaul, network and LoRaWAN architecture

The RAK7268V2 can be reached and can reach the Internet two ways: **Wi-Fi** and **Ethernet**. Multiple connection types can be configured at the same time — the quick start notes this specifically — so a site can use Ethernet as the primary WAN and Wi-Fi as a backup, or vice versa. The examples in the official quick start use the **DC 12 V version** as the reference model.

**Wi-Fi access point mode** is the default: the gateway broadcasts an open SSID and serves its Web UI at `192.168.230.1`. That AP is for commissioning. **Ethernet access** is the alternative: with no DHCP server on the direct link, the gateway uses a link-local address derived from the last four bits of its MAC address. Once the gateway is connected to a real router, the router's DHCP server assigns the address automatically.

On the LoRaWAN side the gateway supports **Built-in Network Server**, **Packet Forwarder** and **Basics Station** modes. Server-side features listed in the datasheet include LoRa frame filtering (node whitelisting in Packet Forwarder mode), MQTT v3.1 bridging with TLS (compatible with ChirpStack LNS), and LoRa frame buffering in Packet Forwarder mode during a network-server outage. Gateway-side features include Wi-Fi AP and client modes, SSH2, NTP, 802.1Q VLAN support, firewall, OpenVPN, ping watchdog, data logger, DHCP server and client, web UI, LoRa statistics, OTA management, WisDM, frequency band and country code setup, TX power setup, uplink backup and location setup.

Two infrastructure details are worth deciding before installation. First: **which device owns the network** — the gateway's built-in server for a small local deployment, or an external LNS for a production network. Second: **where the gateway's logging and buffering storage lives** — the pre-installed 32 GB microSD card. Both affect backup, monitoring and recovery planning.

### Installation and commissioning

The official installation guide notes that the installation steps are similar across the variants and uses one model as the example. The sequence below follows the official flow and adds the verification steps an installer should capture.

#### Step 1 — Unbox, record identity and confirm the variant

Match the carton against the package list and the purchased order code. Record the gateway EUI (it is used to register the gateway on an LNS), the Wi-Fi MAC address and the model and power variant printed on the label. Confirm that the delivered unit is the **RAK7268V2 non-LTE** model if that is what you ordered; the datasheet, quick start and installation guide are shared with the RAK7268CV2, so paperwork alone is not proof.

#### Step 2 — Decide the power source

Choose **PoE** (a PoE switch or injector, not included), the **supplied power adapter** (12 V or 9–24 V depending on the variant), or another DC source matching the label. Before connecting anything, confirm that the supply voltage is inside the range printed on the unit, that its connector matches, and that the power source can deliver the required current. The datasheet states 3 W typical consumption and no maximum figure.

#### Step 3 — Insert the NanoSIM only if the model is cellular

For the RAK7268CV2 (not the RAK7268V2), insert a NanoSIM into the slot on the back of the gateway, ensuring it is securely seated. If the gateway is running **WisGateOS 2.3.1 or later**, the slot supports hot-swapping; on earlier versions, power off before inserting or removing a SIM. On the RAK7268V2 the slot is present but not functional, so this step can be skipped.

#### Step 4 — Choose and mount the bracket

The bracket supports **wall mounting** (5 mm drill bit, three holes, expansion plugs, screws through the bracket holes), **ceiling mounting** (ensure the ceiling can carry the gateway; mark the hole positions; use self-tapping screws or expansion tubes and self-tapping screws according to the ceiling material) and **T-shaped keel mounting** (the bracket supports rail widths of **14 mm, 16 mm and 24 mm**). For T-keel mounting, remove the mounting clip from the bracket, insert one side of the T-shaped keel into the two clips of the bracket, fit the two T-shaped hooks on the mounting clip into the T-shaped rails, slide the clip to the other side of the keel and confirm it is in place.

#### Step 5 — Hang the gateway on the bracket

Align the lower edge of the gateway's hanging hole with the bracket's locking plate, move the gateway towards the bracket so that the locking plate enters the hanging hole, then pull the gateway to confirm it is seated.

#### Step 6 — Attach the antennas

Screw the **LoRa antenna** onto the connector labelled **LoRa** on the gateway. On models with external LTE antennas (RAK7268CV2 variants only), screw the LTE antennas onto the RP-SMA connectors labelled **MAIN** and **AUX**. The installation guide warns: **do not power the device if any antenna port (LoRa or LTE) has been left open**, to avoid potential damage to the gateway.

#### Step 7 — Power the gateway

Connect the **power adapter** (recommended and included in the package) to the device and to a power outlet; or connect an Ethernet cable to the **ETH (PoE)** port with a properly connected and powered PoE switch or injector (not included). Confirm that the **PWR** LED is on. The breathing LED should go from green slow blinking (booting) to blue slow blinking (normal, WAN online and gateway process running) once the WAN is up.

#### Step 8 — Access the gateway by Wi-Fi AP mode

Look for the SSID **`RAK7268V2_XXXX`** (or `RAK7268CV2_XXXX` on the LTE model), where `XXXX` is the last two bytes of the gateway MAC address. The default AP is an **open network with no password**. Connect, open a browser and go to **`192.168.230.1`**.

#### Step 9 — Or access the gateway by Ethernet

Connect an Ethernet cable from the gateway's **ETH (PoE)** port to the PC. Set a static IP address on the PC in the same subnet as the gateway. The default gateway address is in **`169.254.X.X`**, derived from the last four bits of the MAC address. The official example: if the last four bits are `0F:01`, the gateway IP is `169.254.15.1`, and the PC can be set to `169.254.15.100` (Windows: Internet Properties > Internet Protocol Version 4 (TCP/IPv4) > Use the following IP address). Then browse to the gateway's address. Restore the PC to DHCP once finished.

#### Step 10 — Log in and set the first password

The default username is **`root`**. On first login you must set a password that is **at least 12 characters long**, has **at least one special character**, **at least one number**, and **at least one standard Latin letter**. Check the agreement box to accept the License Agreement, then click **Set password**. You will be redirected to the **LoRaWAN Statistics** page. Save the password securely: the only documented recovery is a factory reset, which erases all configuration.

#### Step 11 — Configure the WAN (Wi-Fi and/or Ethernet)

For Wi-Fi: **Network > WAN > Wi-Fi**, expand the section, click **Settings**, ensure the Interface is enabled, click **Scan** to choose the ESSID (or **Enter network (E)SSID manually**), select the correct **Encryption** method, enter the **Key**, and **Save**. For Ethernet: connect the ETH (PoE) port to your router; the router's DHCP server will assign an address, which you can use to reach the Web UI. Note that Wi-Fi and Ethernet can be configured at the same time; decide which is primary and which is backup.

#### Step 12 — Secure the management plane

Once configuration is complete, **disable the open Wi-Fi AP or secure it with a strong password** — RAKwireless strongly recommends this after initial configuration to prevent unauthorised access. Change any default credentials, restrict management access to trusted networks, and confirm the firewall configuration.

#### Step 13 — Configure the LoRaWAN work mode

Open **LoRa > Configuration > Work mode** and select **Built-in Network Server**, **Packet Forwarder** or **Basics Station**. In Built-in mode, select the region, create an application and add devices. In Packet Forwarder mode, set the server address and port, choose the protocol and pick the correct regional channel plan. In Basics Station mode, configure the LNS or CUPS endpoint and certificates. Save and verify the gateway appears online at the LNS.

#### Step 14 — Verify, label and document

Record the firmware version, gateway EUI, WAN configuration, LoRa region, channel plan, server address and the LED states. Label the unit with its asset ID and management address. Take the acceptance-test baseline (below) while the unit is still accessible.

### Worked engineering examples

The calculations below are **worked examples with stated assumptions** — they are arithmetic illustrations, not published RAK7268V2 performance data. No RAK7268V2 was measured for this page.

#### Worked example 1 — PoE 802.3af power budget

IEEE 802.3af limits the power delivered by the PSE to about **15.4 W** and the power available to the powered device to about **12.95 W** after cable loss. The RAK7268V2's typical consumption is **3 W**. If we assume a switching-converter efficiency of 85%, the input power would be about `3 W / 0.85 ≈ 3.5 W`, roughly **27%** of the 12.95 W PD budget. That leaves ample headroom for TX bursts. In 802.3af the maximum loop current is 350 mA; at 48 V nominal, 3.5 W corresponds to about `3.5 W / 48 V ≈ 73 mA`, about **21%** of the current limit. Even with the drop across a long cable, the gateway is comfortably inside 802.3af — provided the PSE is genuinely 802.3af-compliant and the cable is of adequate class.

#### Worked example 2 — 12 V DC adapter sizing

The 12 V variant states a **1 A** supply, which is `12 V × 1 A = 12 W` of available power. Against the 3 W typical consumption that is a `12 / 3 = 4×` margin. Marginal sizing matters because transmit bursts and startup inrush are not captured by a typical figure. If a substitute supply is considered, match the voltage, current, polarity and connector exactly; the reviewed pages do not publish the plug dimensions.

#### Worked example 3 — voltage drop on a long DC run

Suppose a 9–24 V variant is fed from a 24 V supply 15 m away through 18 AWG copper. 18 AWG copper is about 21.0 Ω per kilometre per conductor; the go-and-return loop is 30 m, so `21.0 × 0.03 ≈ 0.63 Ω`. At a hypothetical 0.2 A average current (3 W at 24 V is 0.125 A, plus conversion losses), the drop is `0.2 × 0.63 ≈ 0.13 V`, leaving about 23.9 V at the gateway — well inside the range. The drop becomes significant only for thin, long cables or higher current; calculate for your own route, and prefer local PoE or a local adapter if the run is long.

#### Worked example 4 — theoretical EIRP with a regional antenna

The datasheet gives a maximum conducted LoRa TX power of **27 dBm**. The gateway datasheet does not state the included antenna's gain. If an external antenna of **3 dBi** gain were fitted with about 1 dB of cable and connector loss, the arithmetic EIRP would be `27 + 3 − 1 = 29 dBm`, about `10^(29/10) ≈ 794 mW`. With a **5.8 dBi** antenna and the same 1 dB loss, `27 + 5.8 − 1 = 31.8 dBm`, about `1.51 W`. These are arithmetic examples only: EIRP limits, duty cycle and antenna gain must be checked for the country of operation. Higher gain is not automatically better, because it narrows vertical coverage.

#### Worked example 5 — free-space path loss and sensitivity margin

At 868 MHz the free-space path loss at 1 km is about `32.45 + 20 log10(868) + 20 log10(1) ≈ 91.2 dB`; at 3 km, about `91.2 + 20 log10(3) ≈ 100.7 dB`.

With 29 dBm EIRP, a receiver sensitivity of −139 dBm and a hypothetical 0 dBi receiving antenna, the theoretical maximum path loss is `29 − (−139) = 168 dB`. That leaves an ideal free-space margin of about `76.8 dB` at 1 km and about `67.3 dB` at 3 km. Walls, floors, stock, bodies, interference and antenna pattern consume that margin rapidly; use these numbers only to compare antenna and cable choices, and then measure at real locations.

#### Worked example 6 — Ethernet link-local addressing from the MAC

RAKwireless's documented example is: last four bits `0F:01` → gateway `169.254.15.1`, PC `169.254.15.100`. The subnet is derived per unit, so two gateways on one bench will have different link-local addresses. Read the MAC from the label, calculate or obtain the address through the documented RAK method, and confirm that no other device on the direct link uses it. Remember that the Ethernet default is link-local only when there is no DHCP server; on a normal LAN the gateway is a DHCP client and gets an address from the router.

#### Worked example 7 — microSD log capacity (hypothetical)

The RAK7268V2 ships with a **32 GB** microSD card. Suppose a deployment writes 50 MB of logs and buffered frames per day. `32,000 MB / 50 MB per day ≈ 640 days` of raw capacity. In practice you should keep a comfortable margin for filesystem overhead, log rotation and buffered frames during backhaul outages, so plan to review card health well before the card is full. The real usage rate is not published in the reviewed datasheet; measure it in your deployment.

### Deployment scenarios

#### Office or warehouse with Ethernet and PoE

The most straightforward RAK7268V2 deployment: mount the gateway on a wall or ceiling near the area to be covered, run a single Ethernet cable to an 802.3af PoE switch, and attach the LoRa antenna. PoE removes the need for a local power outlet. Place the gateway high enough to clear racking but not so high that the antenna pattern misses floor-level devices. Test RSSI and SNR at the furthest aisle and behind the densest metal rack.

#### Retail store with Wi-Fi backhaul

Where a cable run is impractical but the store has a controlled 2.4 GHz WLAN, the RAK7268V2 can use Wi-Fi as its WAN. Keep the gateway on a segregated VLAN or SSID with access only to the required LNS endpoint. Disable or secure the default open AP after commissioning. If the store's broadband is unreliable, the CV2 model — not the V2 — is the one to consider for LTE failover.

#### Ceiling-mounted hall with a T-keel rail

The mounting bracket supports T-shaped keel rails of **14, 16 and 24 mm** width, which makes the RAK7268V2 well suited to suspended-ceiling installations in halls, schools and offices. Fit the mounting clip correctly and confirm the ceiling can support the weight (0.3 kg gateway plus antenna and cable). Keep the antenna clear of metal ceiling tiles and light fittings.

#### Control-cabinet or 19-inch rack installation

The gateway is IP30 and 166 × 127.5 × 36 mm, so it can sit on a shelf or be fixed to a panel inside a cabinet. Ensure the cabinet is ventilated: the operating limit is −10 to +55 °C, and a sealed cabinet in a warm room can exceed it. Feed the antenna cable through a suitable gland and keep the RP-SMA connection strain-free. Use the 9–24 V variant with the site's 24 V supply where available, or PoE.

#### Small local proof of concept with the Built-in Network Server

For a pilot, the gateway's built-in server reduces dependencies: create an application, register devices and watch the LoRa statistics in the Web UI. Before scaling, decide who owns device keys and application data in production, back up the configuration, and export device identifiers and settings. A factory reset — the documented recovery for a lost password — wipes this local configuration.

### Acceptance testing and performance baseline

| Test          | Method                                                             | Pass criterion                                               |
| ------------- | ------------------------------------------------------------------ | ------------------------------------------------------------ |
| Mechanical    | Inspect bracket, screws, antenna connector and cable strain relief | Secure, no movement, no exposed port                         |
| Power         | Confirm the supply option (PoE or DC) and PWR LED                  | Correct supply, stable boot, no reboot loop                  |
| PoE (if used) | Confirm PSE class and port status                                  | 802.3af PSE recognised; link and power stable                |
| Ethernet      | Connect to a switch and check link and DHCP address                | 100 Mbps link negotiated; management reachable               |
| Wi-Fi AP      | Join `RAK7268V2_XXXX` and browse to `192.168.230.1`                | Web UI loads; AP is disabled or secured after commissioning  |
| Wi-Fi client  | Configure the site SSID and check the address                      | Internet reachability and management access from the LAN     |
| LoRa region   | Read country code, band, channel plan and TX power                 | Matches the site, antenna and end-device plan                |
| Uplink        | Send fixed test packets from known nodes                           | Stable packet count, plausible RSSI/SNR, no unexplained loss |
| Downlink      | Trigger a confirmed downlink                                       | Device receives it at the expected spreading factor          |
| Diagnostics   | Run ping, traceroute and nslookup from the gateway                 | Expected DNS and route to the LNS endpoint                   |
| Logs and time | Check NTP sync, log rotation and SD card health                    | Correct clock, logs retained, card healthy                   |
| LEDs          | Compare LED states to the official table                           | Breathing LED blue slow blink normal; no red fast blink      |

Record the date, firmware version, gateway EUI, WAN configuration, antenna type and gain, cable length, node positions, RSSI/SNR and packet success. A baseline taken before moving the gateway or upgrading firmware makes later troubleshooting faster.

### Maintenance and inspection

Keep the firmware current through the official RAKwireless release path. Before upgrading, back up the configuration, record the current version and read the release notes for changes to LoRaWAN modes or regional settings. If WisDM FOTA is enabled, manual Web UI upgrades are disabled by design: pick one management path and document it. Monitor the pre-installed 32 GB microSD card health and configure log rotation so logs do not fill the card. Forward syslog to a central server only over a trusted network.

Inspect the gateway at least every six months and after any electrical, network or building change. Check for dust blocking ventilation, loose power plugs or Ethernet connectors, damaged antenna threads, corrosion and a red breathing LED. Test the backup WAN path (Wi-Fi or Ethernet) by removing the primary. Review the open Wi-Fi AP state: the default open AP is convenient for commissioning and should not remain open in a shared building. Keep a spare compatible adapter of the verified connector type (for DC variants), a known-good Ethernet patch lead and a spare antenna labelled for the correct band.

### Troubleshooting

| Symptom                                        | Likely cause                                                                     | Fix                                                                                                     |
| ---------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| No PWR LED                                     | No supply, PoE PSE not delivering power, wrong adapter or failed supply          | Confirm PSE is 802.3af and the port is enabled; try the supplied adapter; verify connector and polarity |
| Gateway reboots when the radio transmits       | Insufficient PoE budget or high-resistance cable; supply sag                     | Try a closer/better PSE or cable, or the supplied DC adapter; check cable integrity                     |
| Breathing LED red (fast blink)                 | WAN offline or gateway process failed                                            | Check WAN interface and default route; inspect system logs; reboot; capture logs before a factory reset |
| Cannot see `RAK7268V2_XXXX` Wi-Fi AP           | Wi-Fi AP disabled, already configured as client, or still booting                | Wait for boot; connect by Ethernet; reset with ≥5 s press accepting configuration loss                  |
| Web UI login fails                             | Wrong username, forgotten password or cached credentials                         | Use username `root`; try a clean browser session; if lost, factory reset and reconfigure                |
| Ethernet link is down                          | Bad cable, switch port disabled, PoE/PSE fault                                   | Try a known-good lead and port; inspect the RJ-45 latch and port                                        |
| Ethernet is up but no Web UI                   | PC not on the gateway's link-local subnet (no DHCP server present)               | Read the MAC-based link-local rule, set the PC in the same subnet temporarily, or use the Wi-Fi AP      |
| Wi-Fi client does not get an address           | Wrong SSID/key, 5 GHz-only AP, weak signal or DHCP issue                         | Use a 2.4 GHz SSID, re-enter the key, move the gateway closer, check the DHCP pool                      |
| Devices not seen at the LNS                    | Wrong region/channel plan, wrong server address/port, gateway EUI not registered | Compare region and plan with the device; verify EUI and server settings; check outbound connectivity    |
| Packets present but gaps                       | WAN congestion, RF interference, duty-cycle limits, SD buffering behaviour       | Check WAN statistics and channel occupancy; review buffering settings; test with fewer nodes            |
| LTE LED not working                            | RAK7268V2 has no LTE modem; the LED is functional only on RAK7268CV2             | Expected on RAK7268V2; no fix required                                                                  |
| SIM card has no effect                         | NanoSIM slot is physically present but not functional on non-LTE models          | Use Ethernet or Wi-Fi backhaul; order the CV2 if LTE is required                                        |
| After firmware upgrade the unit is unreachable | IP changed, Wi-Fi settings reset, services restarting                            | Scan the LAN for a new address; wait; connect via Ethernet or the USB-C console if needed               |
| Web UI slow or unresponsive                    | Browser session, CPU/memory load or a large log/statistics table                 | Check gateway status for CPU/memory; clear the browser session; reduce log verbosity; reboot if needed  |

### Frequently asked questions

**Is the RAK7268V2 the same as the RAK7268CV2?** No. The RAK7268V2 is the **non-LTE** model; the RAK7268CV2 adds a built-in LTE Cat 4 modem and LTE antennas. Both share the same datasheet, quick start and installation guide, so read the model label. This page covers the RAK7268V2; the CV2 has its own OpenELAB guide.

**Does the RAK7268V2 support PoE?** Yes — PoE (IEEE 802.3af, 36–57 V DC) is listed as supported by **all models**. The PoE switch or injector is not included in the shipment, so budget for a compatible PSE.

**What power input does the RAK7268V2 use?** It depends on the variant: the datasheet lists **12 V DC 1 A** on selected models and **9–24 V DC** on selected models, alongside the PoE option. Confirm the exact power option on the label and invoice. The datasheet does not publish DC plug dimensions or polarity.

**Can I use the NanoSIM slot?** No. The slot is present on all models but functional only on LTE-enabled versions. The RAK7268V2 is a non-LTE gateway and has no cellular modem.

**What is the default Wi-Fi SSID and IP address?** The SSID is `RAK7268V2_XXXX`, where `XXXX` is the last two bytes of the MAC address. The default AP is open (no password) and the Web UI address is `192.168.230.1`. The default username is `root`.

**What is the default IP address on Ethernet?** When no DHCP server is present, the gateway uses a **link-local** address `169.254.X.X` derived from the last four bits of its MAC address — for example `0F:01` gives gateway `169.254.15.1`. Set your PC to a free address in the same subnet, for example `169.254.15.100`. On a normal LAN the gateway is a DHCP client and the router assigns its address.

**What are the first-login password rules?** At least 12 characters, at least one special character, at least one number, and at least one standard Latin letter. If the password is lost, the only documented recovery is a factory reset, which erases configuration.

**Which LoRaWAN work modes are supported?** Built-in Network Server, Packet Forwarder and Basics Station. The built-in mode is intended for small local networks; the other two forward to an external LNS such as TTN, ChirpStack or AWS IoT Core for LoRaWAN.

**Does the RAK7268V2 have GPS?** No. GPS is not listed for the Edge Lite 2 datasheet; the GPS-supporting gateways are in the outdoor range (for example RAK7267, RAK7240V2 and RAK7285).

**What antenna does it use?** An external **RP-SMA** LoRa antenna on the LoRa connector, plus an integrated PCB antenna for 2.4 GHz Wi-Fi. The datasheet does not state the included antenna's gain, so confirm the antenna's band and gain before calculating EIRP.

**Can I mount it outdoors?** No. The enclosure is **IP30** plastic (PC+ABS) and the operating range is −10 to +55 °C — designed for protected indoor locations. For outdoor installations, use an IP67 gateway such as the RAK7267.

**What does the breathing light tell me?** Green slow blinking means booting, blue slow blinking means normal (WAN online and gateway process running), and red fast blinking means abnormal (WAN offline or gateway process failed). Extensions can customise the behaviour.

**Do I need external antennas for LTE?** Not on the RAK7268V2 — it has no LTE. External LTE MAIN/AUX connectors exist only on RAK7268CV2 variants ordered with external LTE antennas, and those versions include two additional LTE antennas.

**How do I do a factory reset?** Long press the reset button for at least 5 seconds. A short press reboots the device. Factory reset erases all configuration, so back up first.

### Downloads and technical documents

| Resource                           | Link                                                                                                                  | Purpose                                                                |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| RAK7268V2 product overview         | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/overview/                                           | Positioning, features and variant descriptions                         |
| RAK7268V2/RAK7268CV2 datasheet     | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/                                          | Official specifications, variants, interfaces, LEDs, RF and LTE tables |
| RAK7268V2 quick start guide        | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/                                         | Wi-Fi AP and Ethernet access, login, Wi-Fi/Ethernet/cellular WAN       |
| RAK7268V2 installation guide       | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/                                 | Package contents, SIM, wall/ceiling/T-keel mounting, antenna, power    |
| LoRaWAN configuration              | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/                              | Built-in NS, Packet Forwarder, Basics Station and optional features    |
| Network and connectivity settings  | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/network-interface-management/                       | WAN and LAN configuration                                              |
| Diagnostics and tools              | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/diagnostics/                                        | Logs, ping, traceroute and DNS lookups                                 |
| Gateway status and LoRa statistics | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/gateway-status/                                     | Dashboard, SD-card health, CPU/memory and LoRaWAN traffic              |
| WisDM remote management            | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/remote-management/                                  | Fleet management, monitoring and FOTA                                  |
| System settings                    | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/system-settings/                                    | Firmware, time, backup, restore and reset                              |
| Extensions                         | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/extensions/                                         | Extension add-ons and breathing-light customisation                    |
| Application integrations           | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/integration-guide/                                  | Cloud and application integration guides                               |
| Gateway family comparison          | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/gateway-family-comparison/                          | Comparison of outdoor RAK gateways (RAK7240V2, RAK7267, RAK7285)       |
| WisGateOS 2 documentation          | https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview/ | General Web UI, WAN, LAN and gateway feature reference                 |

### References and validation

This page was prepared from the official RAKwireless RAK7268V2 overview, datasheet, quick start guide, installation guide, LoRaWAN configuration, network-interface management, remote-management, system-settings, diagnostics, gateway-status, extensions, application-integration and gateway-family-comparison pages, together with the product images published on those pages. The review deliberately keeps several limitations visible. First, the datasheet, quick start and installation guide cover the **RAK7268V2, RAK7268CV2 and RAK7268CV2-V together**, and many illustrations show the LTE variants; values for the non-LTE V2 are identified as such wherever the source distinguishes them. Second, power input is **variant-dependent** (PoE on all models; 12 V 1 A or 9–24 V on selected models; 9–36 V on the CV2-V), and the reviewed pages do not publish DC plug dimensions, polarity or a maximum consumption figure. Third, the NanoSIM slot and LTE LED exist physically on the shared chassis but are functional only on LTE models. Fourth, the included antenna's gain is not stated in the gateway datasheet, so the EIRP and link-budget examples use clearly labelled assumptions. Those values are not invented here. No RAK7268V2, antenna, PoE switch or end device was installed, powered or measured in the preparation of this page.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK920429 12 V 2 A Multi-Plug Power Supply](rak-rak920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au.md) · [RAK925049 LoRaWAN Antenna 5.8 dBi](rak-rak925049-lorawan-antenna-5-8-dbi.md)
