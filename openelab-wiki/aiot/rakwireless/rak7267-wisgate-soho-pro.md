---
description: >-
  Engineering and deployment guide for the RAK7267 WisGate Soho Pro outdoor
  8-channel LoRaWAN gateway: official IP67 specifications, internal LoRa, LTE,
  Wi-Fi and GPS antennas, 9–36 V DC and RAK9155 Bat
keywords:
  - RAK7267
  - WisGate Soho Pro
  - RAK7267 outdoor LoRaWAN gateway
  - RAK7267 specifications
  - RAK7267 datasheet
  - RAK7267 quick start
  - IP67 LoRaWAN gateway
  - LoRaWAN gateway with LTE and GPS
  - RAK7267 internal antenna
  - RAK7267 pole mount
  - RAK9155 Battery Plus
  - 9-36 V DC LoRaWAN gateway
  - SX1303 8 channel gateway
  - WisGateOS 2 outdoor gateway
  - RAK7267 installation
  - RAK7267 grounding
  - outdoor LoRaWAN gateway setup
---

# RAK7267 WisGate Soho Pro: Outdoor LoRaWAN Gateway Specs, LTE, GPS and Setup

{% hint style="info" %}
**Exact model and source cautions:** This guide covers the **RAK7267 WisGate Soho Pro** (order code family `RAK7267-XYZ`), an **outdoor, IP67, eight-channel LoRaWAN gateway** with internal LoRa, LTE Cat 1, Wi-Fi and GPS antennas and a **9–36 V DC** power range. Several points in the reviewed official material need care. The datasheet's LTE antenna table prints the upper frequency range as **“1710 MHz \~ 21700 MHz”**, which is physically anomalous and is almost certainly a typographical error; the module band table in the same datasheet should be treated as the reliable source and the antenna range confirmed with RAKwireless. The datasheet names the **“RAK Solar Battery Kit”** as a power option while the installation guide names the **RAK9155 Battery Plus**, so confirm which bundle and cable set is supplied. The installation guide states that the package illustration shows cables for **all** power options and that the actual out-of-box cable set **may vary by bundle**. RAKwireless does not publish the RAK7267's DC plug dimensions, polarity, adapter current rating or a typical power-consumption figure in the reviewed pages, so those details must be confirmed with the seller rather than assumed.
{% endhint %}

### What the RAK7267 WisGate Soho Pro is — and what it is not

The RAK7267 WisGate Soho Pro is an **outdoor eight-channel LoRaWAN gateway** built into an **IP67-rated Unify Enclosure** made of UV-stabilised, flame-retardant ABS plastic. Its distinguishing design decision is that the **LoRa, LTE, Wi-Fi and GPS antennas are all internal**, so there are no external antenna ports to seal, weatherproof or protect from lightning on the RF side. RAKwireless positions the gateway for outdoor deployments that need Wi-Fi, cellular backhaul or both, and pairs it with **WisGateOS 2** (OpenWrt-based), **WisDM** fleet management and **extension add-ons**.

The device is a **LoRaWAN gateway**, not a sensor, not a cellular router for general IT traffic, and not a complete application platform on its own. It supports three operating modes: a **Built-in Network Server** for small local networks, **Packet Forwarder** (Semtech UDP or MQTT-based forwarding to an external LNS), and **Basics Station** (LNS, CUPS and CUPS-BOOT connections). It does not include a battery, a solar panel, a SIM data plan, a mounting pole or a surge arrester. Its power accessories are sold separately unless your bundle states otherwise, and the **RAK9155 Battery Plus is explicitly not included in the bundle**.

A subtle but important interface point: the reviewed datasheet's interface list contains **DC 9–36 V, USB-C console, reset, NanoSIM, TF card, ground pad and LEDs — but no Ethernet port**. Unlike the RAK7268V2 and other Edge-series gateways, the RAK7267 is a **Wi-Fi and LTE backhaul gateway**; do not plan a wired Ethernet backhaul for this model on the basis of other RAK gateways.

| Requirement     | RAK7267 WisGate Soho Pro                      | Practical consequence                                                          |
| --------------- | --------------------------------------------- | ------------------------------------------------------------------------------ |
| Deployment      | Outdoor, pole mounted, IP67                   | Suitable for rooftops, masts and field cabinets; still needs correct grounding |
| LoRa radio      | SX1303, 8 channels, Listen Before Talk        | Fine timestamping and LBT features are part of the hardware platform           |
| Backhaul        | 2.4 GHz Wi-Fi and LTE Cat 1                   | No Ethernet port in the reviewed interface list; plan Wi-Fi or cellular        |
| Cellular region | EG915U-EU, EG915U-LA or EG915Q-NA             | Order the modem variant that matches the destination country                   |
| Antennas        | LoRa, LTE, Wi-Fi and GPS all internal         | No external antenna connector; antenna performance is fixed by the enclosure   |
| Power           | 9–36 V DC; RAK9155 Battery Plus compatible    | Wide input suits 12 V, 24 V or solar-battery systems                           |
| GPS             | Built-in GPS with internal antenna            | Useful for gateway location and timestamp-based services                       |
| Environment     | −30 to +55 °C, 0–95% RH non-condensing        | Designed for outdoor temperature swings but not for condensing humidity        |
| Enclosure       | 180 × 130 × 60 mm, 0.66 kg, UV-stabilised ABS | Light enough for pole mounting with the included steel strips                  |
| Software        | WisGateOS 2, WisDM, extension add-ons         | Remote management and OTA firmware workflows are supported                     |

### Outdoor gateway selection guide

| Decision                | Select this option when                                          | Check before purchase                                                          |
| ----------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| RAK7267 with EG915U-EU  | Site is in EMEA, Brazil, Australia or New Zealand                | LTE band support for the specific carrier, not just the region name            |
| RAK7267 with EG915U-LA  | Site is in Latin America                                         | Bands B2/B3/B4/B5/B7/B8/B28/B66 coverage at the site                           |
| RAK7267 with EG915Q-NA  | Site is in North America                                         | Bands B2/B4/B5/B12/B13/B66/B71 and carrier certification                       |
| Wi-Fi-only backhaul     | A controlled 2.4 GHz WLAN reaches the pole                       | Signal level, roaming, channel congestion and security policy                  |
| LTE backhaul            | No reliable wired or Wi-Fi path exists                           | SIM data plan, APN, antenna location inside the enclosure and carrier approval |
| Wi-Fi plus LTE          | Primary WAN with a cellular backup is required                   | Failover/fail-back logic and a data budget for the backup path                 |
| RAK9155 Battery Plus    | Off-grid or solar-powered deployment                             | Battery is **not included**; confirm dedicated cable and charge source         |
| Custom 9–36 V DC supply | A 12 V or 24 V site supply is already available                  | Cable size, fuse, polarity, connector and voltage at the gateway terminals     |
| Built-in Network Server | Small local network that must run without an external LNS        | Device count, keys, backup and application features                            |
| Packet Forwarder        | TTN, ChirpStack, Loriot or another external LNS owns the devices | Protocol (UDP/MQTT), gateway EUI, region and channel plan                      |
| Basics Station          | The LNS expects secure WebSocket, LNS or CUPS provisioning       | Trust chain, certificate expiry and clock accuracy                             |

### Official hardware and radio specifications

The values below are transcribed from the official RAK7267 WisGate Soho Pro datasheet. Where a value is not published in the reviewed pages, that gap is stated rather than filled with a guess.

| Parameter             | Official value                                                                                                            | Deployment note                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Model                 | RAK7267 WisGate Soho Pro (`RAK7267-XYZ`)                                                                                  | SX1303, Cat 1 cellular, GPS and Wi-Fi all listed as included                 |
| Processor and memory  | MT7628 with 128 MB DDR2 RAM                                                                                               | Embedded gateway processor; not a general-purpose server                     |
| LoRa concentrator     | Semtech SX1303 on board, 8 channels                                                                                       | Listen Before Talk and fine timestamping supported                           |
| LoRa bands            | EU868, IN865, RU864, US915, AU915, KR920, AS923-1/2/3/4                                                                   | Regional firmware and antenna must match the deployment country              |
| LoRa TX power         | 27 dBm maximum                                                                                                            | Conducted power; regional limits may reduce the usable setting               |
| LoRa RX sensitivity   | −140 dBm minimum                                                                                                          | Datasheet minimum; real sensitivity depends on SF, bandwidth and noise floor |
| LoRa antenna          | Internal; 863–928 MHz, peak gain 2.5 dBi, VSWR ≤1.5, efficiency >85%, vertical                                            | Fixed by the enclosure; there is no external LoRa port                       |
| Wi-Fi                 | IEEE 802.11b/g/n, 2.4 GHz, channels 1–13, 2×2 MIMO                                                                        | Internal antenna; 2 dBi peak gain, VSWR ≤2.5, efficiency >75%                |
| Wi-Fi TX power        | 802.11b 19 dBm per chain; 802.11g 16–18 dBm; 802.11n 15–18 dBm                                                            | Maximum may differ by local regulation                                       |
| Wi-Fi RX sensitivity  | Typical −95 dBm at 1 Mbps (802.11b) to −68 dBm at MCS7 HT40                                                               | Datasheet typical values                                                     |
| Cellular              | LTE Cat 1; NanoSIM 12 × 9 × 0.67 mm; EG915U-EU, EG915U-LA or EG915Q-NA                                                    | Module variant is fixed at order time                                        |
| LTE antenna           | Internal; 700–960 MHz plus the printed “1710 MHz \~ 21700 MHz” range; peak gain 3 dBi, VSWR ≤3, efficiency >60%, vertical | See the source-conflict table for the frequency-range anomaly                |
| GPS                   | Built-in GPS; internal antenna 1575–1602 MHz, peak gain 28 dBi, VSWR <2, RHCP                                             | No external GPS connector                                                    |
| Power input           | 9–36 V DC                                                                                                                 | Adapter current rating, polarity and DC plug size are not published          |
| Battery compatibility | RAK9155 Battery Plus (sold separately); datasheet also names “RAK Solar Battery Kit”                                      | Confirm the exact accessory SKU and cable                                    |
| Ingress protection    | IP67                                                                                                                      | Dust-tight and protected against water ingress when properly closed          |
| Enclosure             | UV-stabilised ABS, flame-retardant Unify Enclosure                                                                        | Do not open or drill the sealed enclosure                                    |
| Dimensions            | 180 × 130 × 60 mm                                                                                                         | Excludes pole strips and mounting hardware                                   |
| Weight                | 0.66 kg                                                                                                                   | Gateway only                                                                 |
| Operating temperature | −30 to +55 °C                                                                                                             | Check solar gain on a dark enclosure at the site                             |
| Storage temperature   | −40 to +85 °C                                                                                                             | Observe for transport and unpowered storage                                  |
| Humidity              | 0–95% RH non-condensing, operating and storage                                                                            | Condensation is not permitted                                                |
| Mounting              | Pole mounting (other options available per request)                                                                       | Supplied steel strips fit **65–89 mm** poles only                            |
| Certifications listed | ANATEL, CE, FCC, ISED, RCM, RoHS, RSM, REACH, VERIZON, UKCA, WPC (region-dependent)                                       | Match the certificate to the exact model, band and LTE module                |

| Interface or indicator | Official description                                                                                            | What the installer should check                                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| DC 9–36 V              | Power input                                                                                                     | Confirm voltage, polarity and connector against the supplied cable          |
| Console                | USB Type-C port for debugging and maintenance                                                                   | Not needed for routine Web UI commissioning; keep the cap tight outdoors    |
| Reset                  | Short press reboots; long press ≥5 seconds performs a factory reset                                             | Factory reset erases configuration; back up first                           |
| NanoSIM                | Slot for a NanoSIM card enabling cellular connectivity                                                          | Undo the metal cap, seat the SIM to the marked orientation, tighten the cap |
| TF card                | Pre-installed 16 GB or 32 GB microSD for logs and uplink frame buffering; capacity may vary by production batch | **Do not eject the SD card during installation**                            |
| Ground pad             | Earth grounding point for surge protection and EMI shielding                                                    | Connect to a reliable ground with 10 AWG or thicker wire                    |
| PWR LED                | On when powered                                                                                                 | Confirms supply presence                                                    |
| LoRa LED               | On when the LoRa module is active; flickers during transmit or receive                                          | Permanently off suggests a radio or configuration fault                     |
| WLAN LED               | On when Wi-Fi AP or STA mode is enabled; flashes on traffic                                                     | Off means Wi-Fi is disabled or not configured                               |
| LTE LED                | Search, registered-idle and data patterns; timing differs between EG915Q-NA and EG915U-EU/LA                    | Compare the blink rhythm with the datasheet table for the fitted modem      |

#### LED blink patterns for the LTE indicator

| Modem                 | Slow flicker pattern         | Meaning                             | Fast flicker pattern        | Meaning                        |
| --------------------- | ---------------------------- | ----------------------------------- | --------------------------- | ------------------------------ |
| EG915Q-NA             | 200 ms bright / 1800 ms dark | Searching for network, unregistered | 125 ms bright / 125 ms dark | Data transmitting or receiving |
| EG915Q-NA             | 1800 ms bright / 200 ms dark | Idle, registered to network         | —                           | —                              |
| EG915U-EU / EG915U-LA | 200 ms bright / 1800 ms dark | Searching for network, unregistered | 62 ms bright / 63 ms dark   | Data transmitting or receiving |
| EG915U-EU / EG915U-LA | 234 ms bright / 266 ms dark  | Idle, registered to network         | —                           | —                              |

![RAK7267 WisGate Soho Pro outdoor gateway](https://images.docs.rakwireless.com/wisgate/rak7267/rak7267.png)

_The RAK7267 WisGate Soho Pro in its IP67 UV-stabilised ABS Unify Enclosure. All four antennas — LoRa, LTE, Wi-Fi and GPS — are internal, so the sealed enclosure has no RF connectors. Source: RAKwireless RAK7267 datasheet and overview._

![RAK7267 block diagram](https://images.docs.rakwireless.com/wisgate/rak7267/datasheet/block_diagram.png)

_RAK7267 hardware block diagram showing the MT7628 host, SX1303 LoRa concentrator, LTE Cat 1 modem, Wi-Fi and GPS with internal antennas. Source: RAKwireless RAK7267 datasheet, Figure 1._

![RAK7267 interfaces](https://images.docs.rakwireless.com/wisgate/rak7267/datasheet/3.interfaces.png)

_RAK7267 interface layout: DC 9–36 V input, USB Type-C console, reset, NanoSIM behind a metal cap, the pre-installed TF card and the grounding pad. Note that there is no Ethernet port in this interface set. Source: RAKwireless RAK7267 datasheet._

![RAK7267 package list](https://images.docs.rakwireless.com/wisgate/rak7267/quickstart/1.package.png)

_The official RAK7267 package illustration. RAKwireless notes that it shows cables for all supported power options and that the actual cable set may vary by bundle — count and verify the delivered accessories against your order. Source: RAKwireless RAK7267 installation guide._

![RAK7267 pole mounts](https://images.docs.rakwireless.com/wisgate/rak7267/quickstart/pole-vertical-a.png)

_Pole mounts marked with the letter A attach to the Unify Enclosure with four M3 × 8 mm screws and washers before the two steel strips clamp the assembly to a 65–89 mm pole. Source: RAKwireless RAK7267 installation guide._

![RAK7267 mounted on a pole](https://images.docs.rakwireless.com/wisgate/rak7267/quickstart/vertical-pole.png)

_The RAK7267 clamped to a vertical pole with the supplied steel strips. The strips only support 65–89 mm diameter poles; other mounting options must be requested from RAKwireless. Source: RAKwireless RAK7267 installation guide._

### Variant and claim validation

| Item                        | Official evidence                                                                      | Conflict or limitation                                                                                  | Action                                                                                                                     |
| --------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| LTE antenna frequency range | LTE antenna table prints “700 MHz \~ 960 MHz” and “1710 MHz \~ 21700 MHz”              | “21700 MHz” is physically impossible for an LTE antenna; most likely a typographical error for 2170 MHz | Rely on the LTE modem band table; ask RAKwireless to confirm the antenna's true upper range if your carrier uses B7/B4/B66 |
| Battery accessory naming    | Datasheet says “RAK Solar Battery Kit”; installation guide says “RAK9155 Battery Plus” | Two names may refer to the same accessory family or to different kits                                   | Confirm the exact SKU, voltage range and cable with the seller                                                             |
| Bundle cable set            | Package illustration includes DC cable, power-adapter cable and Battery Plus cable     | Official note: packing list shows cables for all power options and may not match the box                | List the cables actually received; do not assume a 12 V adapter is included                                                |
| TF card capacity            | Datasheet says 16 GB or 32 GB, “capacity may vary by production batch”                 | Not a configurable choice at order time                                                                 | Record the fitted card capacity; do not eject it                                                                           |
| Pole diameter               | Steel strips support 65–89 mm only                                                     | Larger or smaller poles need a different mount                                                          | Measure the pole before mobilising                                                                                         |
| Backhaul interfaces         | Datasheet interface list has no Ethernet port; quick start offers Wi-Fi or LTE         | Retail listings or family pages may suggest Ethernet on “WisGate” devices generally                     | Treat RAK7267 as Wi-Fi/LTE-only backhaul                                                                                   |
| Power consumption           | No typical or maximum consumption figure in the reviewed datasheet                     | Cannot size a battery or solar panel from datasheet alone                                               | Measure at the site or obtain figures from RAKwireless support                                                             |
| DC connector and polarity   | Not published in the reviewed pages                                                    | A wrong plug or reversed polarity can destroy the gateway                                               | Use only the supplied cables or verify with the seller in writing                                                          |
| Certifications              | Datasheet page lists many certifications                                               | Certificates belong to specific models, bands and LTE modules                                           | Ask for the certificate covering your exact order code                                                                     |
| “Internal antennas” only    | Datasheet and overview agree the antennas are internal                                 | No external antenna upgrade path                                                                        | Validate coverage on site before permanent mounting                                                                        |

### Package contents and required extras

The official package illustration for the RAK7267 shows the gateway, the pole-mounting hardware, a user manual, and the cable set that covers the supported power options: a DC cable, a power-adapter cable and the RAK9155 Battery Plus cable. RAKwireless adds a note that this packing list “shows cables for all power options supported by the gateway” and “may not exactly match the cable options out of the box, depending on the bundle you purchased.” Treat the picture as a family illustration rather than a guaranteed carton manifest.

| Item                             | Status                            | Notes                                                         |
| -------------------------------- | --------------------------------- | ------------------------------------------------------------- |
| RAK7267 WisGate Soho Pro gateway | Included                          | Confirm the correct LTE module variant on the label           |
| Pole mounts and steel strips     | Included                          | Four M3 × 8 mm screws with washers; strips fit 65–89 mm poles |
| User manual                      | Included per package illustration | Quick-start leaflet; full documentation is online             |
| Power adapter and/or DC cable    | Bundle-dependent                  | Confirm which cables are in the carton                        |
| RAK9155 Battery Plus cable       | Shown in the package illustration | Battery itself is **not included**                            |
| NanoSIM card                     | Not included                      | 12 × 9 × 0.67 mm, activated data plan                         |
| PC for configuration             | Not included                      | Windows, macOS or Linux with a Wi-Fi adapter and browser      |
| RAK9155 Battery Plus             | Not included                      | Purchase separately for off-grid or solar use                 |
| Grounding wire and clamp         | Not included                      | 10 AWG or thicker, plus a qualified earth point               |
| SIM tool / small screwdriver     | Not included                      | Needed for the SIM cap and M3 screws                          |

### Backhaul, network and LoRaWAN architecture

The RAK7267 connects to the Internet through **Wi-Fi client mode** or **LTE**. Wi-Fi is configured from **Network > WAN > Wi-Fi** in the Web UI: enable the interface, scan for the ESSID or type it manually, select the encryption method and enter the key. LTE is configured from **Network > WAN > Cellular**: with a valid, activated SIM the gateway will typically connect automatically, but some operators require a manual **APN**, username, password or PIN. The LTE LED rhythm tells you whether the modem is searching, idle-registered or passing data.

On the LoRaWAN side the reviewed configuration page describes three work modes. **Built-in Network Server** lets the gateway host applications and devices locally, with optional country-code setting, packet filter, gateway backend, AWS IoT Core integration, generic MQTT integration, auto-add devices, batch-add devices and HTTP/HTTPS integration. **Packet Forwarder** forwards to an external LNS either over Semtech UDP (TTN, ChirpStack v3/v4, Loriot) or the LoRa Gateway MQTT Bridge (ChirpStack v2/v3/v4, or a multi-gateway setup where extender gateways attach to a central gateway running the Built-in Network Server). Optional Packet Forwarder features include country-code setting, private channel definition, auto data recovery, secondary LNS forwarding, fake GPS, fine timestamp and packet filter. **Basics Station** supports LNS, CUPS and CUPS-BOOT server types, with optional 16-channel support and packet filter.

Two software features matter particularly for an outdoor gateway that may lose its backhaul. First, **LoRa frame buffering in Packet Forwarder mode** stores uplinks during a network-server outage so they can be forwarded when the link returns. Second, **auto data recovery** is listed as an optional Packet Forwarder feature for temporary local buffering during connection loss. Both depend on the pre-installed TF card, which is one reason RAKwireless warns not to eject it.

### Installation and commissioning

The installation guide recommends completing basic configuration **indoors before field installation**, so that gateway access, Internet connectivity, SIM status and LoRaWAN server settings are verified before the unit is permanently mounted. The sequence below follows that logic.

#### Step 1 — Unbox, photograph and record identity

Lay out the carton contents against the bundle and the package illustration. Photograph the label, record the order code and the LTE module variant, the gateway EUI and the Wi-Fi MAC address, and note the TF card capacity printed on the label or shown in the Web UI later. Confirm that the pole-mount hardware (four M3 × 8 mm screws with washers, two pole mounts, two steel strips) and the expected power cables are present.

#### Step 2 — Confirm the power option you will use

Decide whether the unit will be powered by the supplied adapter (recommended for indoor configuration), by a custom 9–36 V DC supply through the DC cable, or by a RAK9155 Battery Plus through its dedicated cable. Check the voltage of any custom supply against the 9–36 V DC range before connecting. Do not substitute a laptop charger, a PoE injector or a 5 V USB supply; none of these is a documented RAK7267 input.

#### Step 3 — Insert the NanoSIM if cellular is used

Unscrew the metal cap of the NanoSIM interface on the Unify Enclosure to expose the slot. Push the NanoSIM into the slot following the orientation marking on the interface, then screw the metal cap back tightly. If the gateway is running **WisGateOS 2.3.1 or later** the slot supports **hot-swapping**; on versions earlier than 2.3.1 the slot is **not hot-swappable**, so always power off the gateway before inserting or removing the SIM.

#### Step 4 — Power on indoors and confirm LEDs

Connect the chosen power cable and apply power. Confirm the **PWR** LED is on and watch the **LoRa**, **WLAN** and **LTE** indicators. The LTE LED will search if a SIM is fitted; the WLAN LED should be on because the default Wi-Fi access point is enabled. A red or absent indicator at this stage is easier to diagnose on a bench than on a mast.

#### Step 5 — Join the default Wi-Fi access point

Look for the SSID **`RAK7267_XXXX`**, where `XXXX` is the last two bytes of the gateway's MAC address. The default access point is an **open network with no password**, provided for commissioning. Open a browser and go to **`192.168.230.1`**.

#### Step 6 — Log in and set a strong password

The default username is **`root`**. On first login you must set a login password that is **at least 12 characters long**, contains **at least one special character** from the documented set, **at least one number**, and **at least one standard Latin letter**. Accept the license agreement and click **Set password**. You will be redirected to the **LoRaWAN Statistics** page. Store the password in an approved credential store: the only documented recovery for a forgotten WisGateOS 2 password is a factory reset, which erases all configuration.

#### Step 7 — Set gateway identity, time, region and country code

Record the gateway EUI, confirm that the clock synchronises through NTP, and check the arrangement for time zone and location. Set the region and country code so the gateway transmits only on permitted frequencies and power levels. Selecting the wrong region is both a compliance risk and a practical fault: end devices on a different regional plan will not be heard.

#### Step 8 — Configure the WAN path (Wi-Fi and/or LTE)

For **Wi-Fi**, go to **Network > WAN > Wi-Fi**, expand the section, open **Settings**, ensure the interface is enabled, then **Scan** for your ESSID or click **Enter network (E)SSID manually**. Choose the correct encryption method and key and click **Save**. If the values are right, the site's DHCP server should give the gateway an address you can use for later management.

For **LTE**, go to **Network > WAN > Cellular**, open **Settings**, and enter the APN, username, password and PIN supplied by the operator if automatic attachment does not succeed. Confirm the SIM is activated for data services. Watch the LTE LED transition from the search pattern to the idle-registered pattern.

#### Step 9 — Select and configure the LoRaWAN work mode

Open **LoRa > Configuration > Work mode** and choose **Built-in Network Server**, **Packet Forwarder** or **Basics Station** to match your network architecture. In Built-in mode, select the region and create the application and devices. In Packet Forwarder mode, choose the protocol and server, enter the server address and port and select the correct regional channel plan. In Basics Station mode, enter the LNS or CUPS endpoint and upload or generate the required certificates and keys. Save and verify that the gateway shows as connected.

#### Step 10 — Power off and fit the pole mounts

Once indoor pre-configuration is complete, power the gateway off. Attach the pole mounts (marked **A**) to the Unify Enclosure using four M3 × 8 mm screws with washers, following the mounting positions in the installation guide. Check that the screws are fully seated — they are the mechanical load path that holds the whole enclosure on the pole.

#### Step 11 — Mount the enclosure and clamp the strips

Measure the pole first: the supplied steel strips support **65–89 mm** diameter poles only. Pass the two steel strips around the pole and through the pole-mount slots, then tighten them so the enclosure cannot rotate or slide. Orient the gateway so the cable entry and LEDs are accessible for maintenance. If the pole is outside this range, obtain a compatible mount from RAKwireless or a third party before climbing.

#### Step 12 — Ground the enclosure

Locate the grounding screw on the bottom side of the casing. Use **10 AWG or thicker** grounding wire. Connect one end to the gateway grounding screw and the other to a proper grounding point: a grounding rail mounted on the building wall, a grounding bar in field deployments, or another qualified protective-earth system. RAKwireless warns that lightning strikes can generate surges that damage the gateway and that the warranty does not cover lightning damage, so grounding should be treated as mandatory, not optional.

#### Step 13 — Connect the final power source and verify

Connect the final power source: the DC adapter indoors, a 9–36 V DC supply through the DC cable, or a RAK9155 Battery Plus through its dedicated cable (battery not included). Confirm the PWR LED, then verify the gateway is **online in WisGateOS 2 or WisDM** as the installation guide requests. Check WAN status, LTE registration, LoRa statistics, NTP sync and the LTE/WLAN LED patterns, and record everything in the site log.

### Worked engineering examples

The calculations below are **worked examples with stated assumptions**. They are arithmetic illustrations, not RAK7267 datasheet ratings. No RAK7267 was measured for this page.

#### Worked example 1 — 9–36 V DC input and current for a given load

Because the RAK7267 accepts 9–36 V DC, the input current falls as the supply voltage rises for the same power. If a hypothetical site load were **10 W** and the supply were ideal, the input current would be `10 W / 12 V ≈ 0.83 A`, `10 W / 24 V ≈ 0.42 A` and `10 W / 36 V ≈ 0.28 A`. A real gateway will draw a duty-cycled load (largely receive, with transmit bursts), and the supply must also cover conversion losses and cable drop. The reviewed datasheet does not publish a typical or maximum power figure for the RAK7267, so these numbers cannot be turned into a procurement decision without a measured value or a RAKwireless figure.

#### Worked example 2 — cable voltage drop on a 24 V site supply

Suppose the gateway is 20 m from the DC source and uses 20 AWG copper cable. 20 AWG copper is about 33.3 Ω per kilometre per conductor, so the go-and-return loop is 40 m, giving `33.3 × 0.04 ≈ 1.33 Ω`. At a hypothetical 1 A that is a drop of `1.33 V`, so a 24 V supply would arrive at about `22.7 V` — still comfortably inside the 9–36 V window. The same cable on a 12 V supply at 1 A would deliver about `10.7 V`, which is above the 9 V minimum but leaves little margin if the supply sags or current rises. Recalculate for your actual load and cable; if the result falls near 9 V, use a shorter run, thicker conductor or a higher supply voltage.

#### Worked example 3 — theoretical EIRP from a 27 dBm radio and the internal 2.5 dBi antenna

The datasheet gives a maximum conducted LoRa transmit power of 27 dBm and an internal LoRa antenna peak gain of 2.5 dBi. Ignoring cable loss (there is no external cable — the antenna is internal), the arithmetic EIRP is `27 dBm + 2.5 dBi = 29.5 dBm`. In linear terms that is `10^(29.5/10) mW ≈ 891 mW`, or roughly 0.89 W. This is an arithmetic bound only: countries impose EIRP and duty-cycle limits, and the gateway's country code and TX-power setting are what actually govern output. Note also that the internal antenna's 2.5 dBi is a peak figure with vertical polarisation; real gain falls off away from the horizontal plane.

#### Worked example 4 — free-space path loss and sensitivity margin

At 868 MHz the free-space path loss at 1 km is approximately `32.45 + 20 log10(868) + 20 log10(1) ≈ 91.2 dB`. At 3 km it is about `91.2 + 20 log10(3) ≈ 100.7 dB`, and at 5 km about `105.1 dB`. With a 29.5 dBm EIRP, a receiver sensitivity of −140 dBm and a hypothetical 0 dBi receiving antenna, the theoretical maximum path loss before the receiver limit is `29.5 − (−140) = 169.5 dB`. That would leave an ideal free-space margin of about `78 dB` at 1 km and about `64 dB` at 5 km. Those numbers are not coverage predictions: buildings, trees, terrain, bodies, rain, interference and antenna pattern all consume margin. Use them only to compare antenna heights and link budgets, then test at real positions.

#### Worked example 5 — battery and solar sizing (hypothetical)

The RAK9155 Battery Plus is named as the compatible battery, but its capacity is not stated in the RAK7267 documentation reviewed here. To show the arithmetic, suppose a deployment uses a hypothetical 12 V, 100 Wh battery and the gateway's average consumption (not published) were, say, 4 W. Ideal runtime would be `100 Wh / 4 W = 25 h`. Applying an 80% usable depth of discharge for battery health gives `20 h`, and a 90% converter efficiency gives about `18 h`. A solar panel must then replace the daily energy: at 24 h × 4 W = 96 Wh per day, and assuming only 3 peak-sun hours per day at a derated 70%, the panel would need to be about `96 / (3 × 0.7) ≈ 46 W`. Replace every assumption with measured values — the arithmetic is shown so you can see where the numbers come from, not to prescribe a kit.

#### Worked example 6 — LTE data volume planning

Suppose a site carries 5,000 LoRa uplinks per day and each forwarded packet plus JSON and transport overhead averages 200 bytes. That is `5,000 × 200 × 30 = 30,000,000 bytes` per 30-day month, about 30 MB of raw uplink traffic. Add acknowledgements, TLS or MQTT session traffic, management polling, WisDM heartbeats, retries and occasional firmware updates. A planning allowance of 100–250 MB per month is reasonable for a small site, but the true figure depends on packet rate, protocol and carrier billing. Watch the first month's usage before committing to a plan; an “unlimited” consumer SIM may have fair-use limits or carrier restrictions that make it unsuitable for a fixed installation.

### Deployment scenarios

#### Rooftop or mast gateway in a town centre

For an urban rooftop, the IP67 enclosure and internal antennas remove the need to weatherproof RF connectors, but the building still needs a qualified earth point for the grounding pad. Mount the gateway clear of parapets and metal plant so the internal LoRa antenna has a view of the street. If the building's Wi-Fi reaches the roof, use Wi-Fi backhaul and keep LTE as a fallback; otherwise use LTE. Record which LTE band the modem attaches to and note the RSSI so a later change in the urban RF environment can be compared against a baseline.

#### Off-grid solar site with RAK9155 Battery Plus

For a field site without mains power, power the gateway from a RAK9155 Battery Plus (purchased separately) with the dedicated cable, charged by a solar source. Because the RAK7267 accepts 9–36 V DC, it suits a battery whose voltage varies with state of charge. Mount the enclosure so its face is not in continuous direct sun at midday if the site regularly approaches the +55 °C operating limit, and verify the battery's own temperature limits separately. Confirm how the battery signals low state of charge and whether the gateway will shut down cleanly.

#### Smart agriculture or irrigation control

In a rural installation, LTE is usually the only backhaul. Check the LTE module region (EU, LA or NA) and the coverage map at the specific field, not the nearest town. The RAK7267's internal LTE antenna has 3 dBi peak gain, so placement near ground level or beside a metal water tank can degrade the link. Because the gateway is IP67, it can be pole-mounted beside a pump house, but the pole must be within the 65–89 mm range of the supplied strips, and a separate grounding rod is advisable in open fields.

#### Campus Wi-Fi backhaul with LTE failover

Where a site has a reliable 2.4 GHz Wi-Fi network, configure Wi-Fi as primary and LTE as a backup. Test failover by disabling the Wi-Fi interface or removing the SSID and watching the default route change. Remember that LoRa frame buffering can hold uplinks during an outage, but buffering is not a substitute for backhaul: confirm the buffer depth and the behaviour on reconnection, and monitor the SIM's data use so a long outage does not exhaust the plan.

#### Local proof of concept with the Built-in Network Server

For a demonstration, the Built-in Network Server removes the need for an external LNS: create an application, add devices and watch LoRaWAN statistics from the Web UI. Before moving to production, decide whether the gateway or an external server will own device keys and application data. Export or back up the configuration, and document that a factory reset — the documented password-recovery path — would remove everything stored on the gateway.

### Acceptance testing and performance baseline

| Test          | Method                                                             | Pass criterion                                                  |
| ------------- | ------------------------------------------------------------------ | --------------------------------------------------------------- |
| Mechanical    | Inspect pole mounts, M3 × 8 screws, steel strips and enclosure lid | No movement, no missing hardware, strips within 65–89 mm range  |
| Grounding     | Check grounding screw and 10 AWG conductor to earth point          | Continuity to protective earth, no loose strands, strain relief |
| Power         | Confirm supply voltage within 9–36 V DC and PWR LED                | Stable boot, no repeated reboot, no visible damage              |
| Wi-Fi AP      | Join `RAK7267_XXXX` and browse to `192.168.230.1`                  | Web UI loads; AP is disabled or secured after commissioning     |
| Wi-Fi client  | Configure site SSID and confirm address                            | Internet reachability and management access from the LAN        |
| Cellular      | Insert activated SIM, verify registration and APN                  | LTE LED idle-registered pattern; WAN address present            |
| LoRa region   | Read country code, band, channel plan and TX power                 | Matches site, antenna and end-device plan                       |
| GPS           | Check reported location/fix in the Web UI                          | Coordinates consistent with the site (where GPS is used)        |
| Uplink        | Send fixed test packets from known nodes                           | Stable packet count, plausible RSSI/SNR, no unexplained loss    |
| Downlink      | Trigger a confirmed downlink                                       | Device receives it at the expected spreading factor             |
| Diagnostics   | Run ping, traceroute and nslookup from the gateway                 | Expected DNS and route to the LNS endpoint                      |
| Logs and time | Check NTP sync, log rotation and SD card health                    | Correct clock, logs retained, card healthy                      |
| Enclosure     | Inspect SIM cap, cable gland, console port cap and ground screw    | All caps tight, no water path, no cable strain                  |

Record the date, firmware version, gateway EUI, LTE module, SIM/APN, Wi-Fi SSID, antenna configuration (fixed internal), mounting height, node positions and the observed RSSI/SNR. A baseline taken before the unit is hoisted to a mast makes later troubleshooting far quicker.

### Maintenance and inspection

Keep firmware current through the official RAKwireless release path and check release notes before upgrading, because changes to LoRaWAN modes, regional settings or the LTE driver can alter behaviour. Back up the configuration before any upgrade. If WisDM FOTA is enabled, manual Web UI upgrades are disabled by design, so choose one management path and record it.

Inspect the gateway at least every six months and after any storm, pole work or backhaul change. Check that the SIM cap and console cap are tight, the enclosure is free of cracks, the pole strips are tensioned and the grounding conductor is intact and uncorroded. Look for insect nests or water inside any external connector cap. Verify the LEDs against the datasheet patterns, confirm the SD card reports healthy, confirm the clock is correct, and test the backup WAN path (Wi-Fi or LTE) by removing the primary. Review the LoRa statistics for a change in noise floor or dropped frames after nearby construction or new radio equipment appears.

Keep spares that match the installed configuration: a compatible 9–36 V DC supply and the correct DC cable, an activated SIM on the same carrier, a spare Ethernet-free Wi-Fi credential record, and a note of the LTE module variant so a replacement can be ordered correctly. Because the antennas are internal, there is no antenna to replace — a damaged antenna means a gateway repair.

### Troubleshooting

| Symptom                                        | Likely cause                                                                               | Fix                                                                                                               |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| No PWR LED                                     | No supply, wrong cable, supply outside 9–36 V DC or reversed polarity                      | Disconnect, verify supply voltage and connector with the seller's documentation, retest with the supplied adapter |
| Gateway boots then reboots repeatedly          | Supply sag under transmit bursts, high cable resistance or loose connector                 | Measure voltage at the gateway under load; shorten or thicken cable; check connectors and fuse                    |
| Cannot see `RAK7267_XXXX` AP                   | Wi-Fi AP disabled, already configured as client, or unit still booting                     | Wait for boot, connect via an existing LAN/Wi-Fi path, or factory reset (≥5 s) accepting configuration loss       |
| Web UI login fails                             | Wrong username, forgotten password or browser autofill                                     | Use username `root`; try a clean browser profile; if lost, factory reset and reconfigure                          |
| LTE LED keeps flashing the search pattern      | SIM not activated, no coverage, wrong modem band, SIM not seated or cap not closed         | Re-seat the SIM, confirm data plan, check module variant against the carrier bands, enter APN                     |
| LTE registers but no Internet                  | APN wrong, PIN required, data cap reached, DNS failure                                     | Correct APN/PIN, check carrier status, run gateway ping/nslookup diagnostics                                      |
| Wi-Fi client will not get an address           | Wrong key, 5 GHz-only SSID, weak signal, DHCP saturated                                    | Use a 2.4 GHz SSID, re-enter credentials, move gateway, check DHCP pool                                           |
| LoRa LED off                                   | Module not active, region not configured or hardware fault                                 | Check LoRa configuration and region, reboot, inspect logs; escalate if persistent                                 |
| Devices not seen by LNS                        | Wrong region/channel plan, server address or port, firewall, or gateway EUI not registered | Compare region and channel plan with the device, verify EUI and server settings, check outbound connectivity      |
| Packets present at LNS but gaps                | Backhaul congestion, LTE retries, duty-cycle limits, RF interference                       | Check WAN statistics, SINR, channel occupancy; consider a different LTE antenna location (fixed) or band plan     |
| GPS shows no fix                               | Indoor pre-configuration, poor sky view, region, or feature disabled                       | Test outdoors with a clear sky view; allow for cold-start time; confirm GPS enabled in settings                   |
| Web UI reachable on AP but not from LAN        | AP and LAN addresses differ, firewall rule, or WAN not yet up                              | Note the new DHCP address after joining the site network, check firewall and routes                               |
| After firmware upgrade the unit is unreachable | IP changed, Wi-Fi settings reset or service restart delay                                  | Scan the LAN for the new address, wait for services, connect via USB-C console if needed                          |
| Water or condensation inside the enclosure     | SIM cap or console cap not tight, cable gland damaged, or enclosure cracked                | Power down, dry and inspect, reseal or replace gasket; do not operate with moisture inside                        |
| Random disconnects in a storm                  | Grounding or surge damage                                                                  | Inspect grounding path and cabling; replace damaged unit; add surge protection on the DC line                     |

### Frequently asked questions

**Does the RAK7267 have Ethernet?** Not according to the reviewed datasheet interface list. The interfaces are DC 9–36 V, USB Type-C console, reset, NanoSIM, TF card, ground pad and LEDs. Backhaul is Wi-Fi or LTE. If you need a wired LoRaWAN gateway with similar features, look at another model in the RAK WisGate range rather than assuming Ethernet is present.

**Is the RAK7267 the same as the RAK7266?** No. The RAK7266 and RAK7266S are indoor IP30 gateways (Soho Lite) with an external LoRa antenna and an Ethernet port; the RAK7267 is the outdoor IP67 Soho Pro with all antennas internal, GPS, a 9–36 V DC input and a SX1303 concentrator. They share the Soho-family naming and WisGateOS 2 software but are different hardware.

**Does the RAK7267 support LTE Cat 1 or Cat 4?** The datasheet lists Quectel **EG915U-EU, EG915U-LA and EG915Q-NA** modules and describes them as IoT/M2M LTE **Cat 1** modules. The RAK7268CV2 by contrast uses Cat 4 EG95/EC25 modules. Pick the module for your region before ordering.

**Which LTE bands does it support?** EG915U-EU: LTE FDD B1/B3/B5/B7/B8/B20/B28 (GSM B2/B3/B5/B8) for EMEA, Brazil, Australia and New Zealand. EG915U-LA: LTE FDD B2/B3/B4/B5/B7/B8/B28/B66 (GSM B2/B3/B5/B8) for Latin America. EG915Q-NA: LTE FDD B2/B4/B5/B12/B13/B66/B71 for North America.

**Why does the datasheet say 1710 MHz \~ 21700 MHz?** That value is physically implausible for an antenna and appears to be a typographical error in the datasheet. This page does not silently correct it. Check the modem band table for the actual LTE bands used and ask RAKwireless to confirm the antenna's true upper frequency range.

**What is the power consumption?** The reviewed datasheet does not publish a typical or maximum figure. It gives the input range (9–36 V DC) and compatibility with the RAK9155 Battery Plus. For battery or solar sizing, request the figure from RAKwireless support or measure the unit in your operating mode.

**Can I use a 12 V or 24 V supply?** Yes, both are inside the 9–36 V DC range, provided the connector and polarity are correct and the supply can deliver the required current. The reviewed pages do not state the plug dimensions or polarity, so use the supplied cable or confirm with the seller.

**Is the RAK9155 Battery Plus included?** No. The installation guide states explicitly that the battery is not included in the bundle and must be purchased separately. Confirm which cable the bundle includes and whether the datasheet's “RAK Solar Battery Kit” refers to the same accessory.

**How do I know the SIM is hot-swappable?** On WisGateOS 2.3.1 or later the slot supports hot-swapping. On earlier versions it does not: power the gateway off before inserting or removing a SIM. When done, screw the metal cap back tightly.

**Can I connect an external antenna for better range?** No. The LoRa, LTE, Wi-Fi and GPS antennas are internal. There is no external connector. Improve coverage by choosing a better mounting position, not by adding an antenna.

**What pole diameter does the mount accept?** The two supplied steel strips support 65–89 mm diameter poles only. Other mounting options are available from RAKwireless on request per the datasheet.

**Do I have to ground the gateway?** Yes — the installation guide recommends connecting the ground pad to a reliable earth with 10 AWG or thicker wire, and states that the warranty does not cover lightning damage. Grounding is the primary defence for an outdoor gateway.

**Can I recover a forgotten password?** Only by factory reset: hold reset for at least 5 seconds. This erases all configuration. Back up the configuration and store credentials before deployment.

### Downloads and technical documents

| Resource                           | Link                                                                                                                  | Purpose                                                              |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| RAK7267 product overview           | https://docs.rakwireless.com/product-categories/wisgate/rak7267/overview/                                             | Positioning, hardware and software features                          |
| RAK7267 datasheet                  | https://docs.rakwireless.com/product-categories/wisgate/rak7267/datasheet/                                            | Official specs, interfaces, LED patterns, RF and LTE radio tables    |
| RAK7267 quick start guide          | https://docs.rakwireless.com/product-categories/wisgate/rak7267/quickstart/                                           | Wi-Fi AP login, password rules, Wi-Fi and LTE WAN setup              |
| RAK7267 unboxing and installation  | https://docs.rakwireless.com/product-categories/wisgate/rak7267/installation-guide/                                   | Package list, SIM insertion, pole mounting, grounding, power options |
| LoRaWAN configuration              | https://docs.rakwireless.com/product-categories/wisgate/rak7267/lorawan-configuration/                                | Built-in NS, Packet Forwarder, Basics Station and optional features  |
| Network and connectivity settings  | https://docs.rakwireless.com/product-categories/wisgate/rak7267/network-interface-management/                         | WAN, LAN and multi-WAN behaviour                                     |
| Diagnostics and tools              | https://docs.rakwireless.com/product-categories/wisgate/rak7267/diagnostics/                                          | Logs, ping, traceroute and DNS lookups                               |
| Gateway status and LoRa statistics | https://docs.rakwireless.com/product-categories/wisgate/rak7267/gateway-status/                                       | Dashboard, SD-card health, CPU/memory and LoRaWAN traffic            |
| WisDM remote management            | https://docs.rakwireless.com/product-categories/wisgate/rak7267/remote-management/                                    | Fleet management, monitoring and FOTA                                |
| System settings                    | https://docs.rakwireless.com/product-categories/wisgate/rak7267/system-settings/                                      | Firmware, time, backup, restore and reset                            |
| Extensions                         | https://docs.rakwireless.com/product-categories/wisgate/rak7267/extensions/                                           | Extension add-ons and breathing-light customisation                  |
| Application integrations           | https://docs.rakwireless.com/product-categories/wisgate/rak7267/integration-guide/                                    | Cloud and application integration guides                             |
| Gateway family comparison          | https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/gateway-family-comparison/                          | Side-by-side comparison with RAK7240V2 and RAK7285                   |
| WisGateOS 2 documentation          | https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview/ | General Web UI, WAN, LAN and gateway feature reference               |

### References and validation

This page was prepared from the official RAKwireless RAK7267 overview, datasheet, quick start guide, unboxing and installation guide, LoRaWAN configuration, network-interface management, remote-management, system-settings, diagnostics, gateway-status, extensions and application-integration pages, together with the product images published on those pages and the gateway family comparison table. The review keeps several limitations visible. First, the datasheet's LTE antenna frequency range contains an impossible value (“21700 MHz”); it is quoted here as published, flagged as a likely typo, and not used in any calculation. Second, the datasheet's “RAK Solar Battery Kit” and the installation guide's “RAK9155 Battery Plus” are not reconciled in the official text, and the battery is not included. Third, the package illustration is explicitly noted by RAKwireless as showing all power-option cables and may not match the bundle. Fourth, the reviewed pages do not publish typical power consumption, DC connector dimensions, polarity, adapter current rating or battery capacity. Those values are not invented here. No RAK7267 gateway, SIM, battery, antenna or pole mount was installed, powered or measured in the preparation of this page.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK920429 12 V 2 A Multi-Plug Power Supply](rak-rak920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au.md) · [RAK925049 LoRaWAN Antenna 5.8 dBi](rak-rak925049-lorawan-antenna-5-8-dbi.md)
