---
description: >-
  Dragino DLOS8N outdoor LoRaWAN gateway guide: SX1302 concentrator
  specifications, 868 vs 915 MHz variants, EC25 4G LTE options, IP65 enclosure,
  802.3af PoE 37–57 V, LED and button behaviour, first-boo
keywords:
  - Dragino DLOS8N
  - DLOS8N outdoor LoRaWAN gateway
  - DLOS8N specifications
  - DLOS8N TTN setup
  - DLOS8N 4G EC25
  - DLOS8N PoE
  - SX1302 LoRaWAN gateway
  - Dragino outdoor gateway
  - DLOS8N IP65
  - DLOS8N firmware upgrade
  - DLOS8N power consumption
  - DLOS8N fallback IP
  - DLOS8N troubleshooting
  - LoRaWAN gateway outdoor 868 MHz
  - Dragino gateway ChirpStack
---

# Dragino DLOS8N Outdoor LoRaWAN Gateway: Specs, 4G/PoE Options, TTN v3 Setup and Troubleshooting

{% hint style="info" %}
**Exact SKU and retailer-vs-official naming.** This page covers the **Dragino DLOS8N** outdoor LoRaWAN IoT gateway — an open-source, IP65, SX1302-based LoRaWAN gateway with Wi-Fi, Ethernet, optional cellular backhaul, GPS and 802.3af PoE. Dragino's own order code is **DLOS8N-XXX-YYY** (for example `DLOS8N-868-EC25-E`), where `XXX` is the frequency band (`868` = 863–870 MHz, `915` = 902–928 MHz) and `YYY` is the optional Quectel EC25 LTE module (`EC25-E`, `-AFX`, `-AUX` or `-J`). Retailers use their own suffixes: Antratek lists `DLOS8N-EU868` and `DLOS8N-EU868-EC25`; EXP-Tech lists `DLOS8N-EU868` and `DLOS8N-EU868-EC25-E`; an IoT-Shop listing appears without a manufacturer SKU. Those retailer codes are _not_ Dragino order codes — confirm band and LTE module with the reseller before ordering. No Dragino page in this review states a EU-only restriction, and the non-LTE DLOS8N has no cellular modem at all.
{% endhint %}

### What the DLOS8N is — and what it is not

The DLOS8N is an open-source **outdoor LoRaWAN IoT gateway**. Per the Dragino Documentation Center user manual, it bridges a LoRa wireless network to an IP network through Wi-Fi, Ethernet or an optional 3G/4G cellular modem, so that LoRaWAN end nodes "send data and reach extremely long ranges at low data-rates." The radio front end is a **Semtech SX1302 LoRaWAN concentrator paired with two SX1250 transceivers**, and the gateway supports both the **legacy Semtech UDP packet forwarder** and the **LoRaWAN Basic Station (LoRaWAN Station) connection**, so it is "fully compatible with LoRaWAN protocol." It also speaks the LoRaWAN MQTT paths described later — MQTT forwarding for ABP nodes and the ChirpStack MQTT forwarder.

Two capabilities distinguish it from a bare packet forwarder. First, the DLOS8N can "communicate with ABP LoRaWAN end node without LoRaWAN server", which lets a system integrator feed an existing IoT service without standing up a network server. Second, it supports **auto-provision and remote management**, which Dragino describes as designed for "mass deployment and long term maintain."

It is **not** a LoRaWAN network server (it forwards to TTN, ChirpStack, LORIOT, AWS IoT Core for LoRaWAN, Senet, Actility ThingPark and similar), **not** an indoor unit (the enclosure is rated IP65 and the operating range is −40 to 85 °C), **not** a single-channel gateway, and **not** a LoRaWAN end device. The optional EC25 cellular modem is a backhaul option only.

![Dragino DLOS8N outdoor LoRaWAN gateway enclosure with external antenna connectors and mounting hardware](https://wiki.dragino.com/assets/images/DLOS8N-26ee5168cc16137135379fc00e06e476.jpg)

_Dragino DLOS8N outdoor LoRaWAN IoT gateway. The IP65 enclosure carries the LoRa, Wi-Fi, GPS and (on EC25 models) 4G antennas; it is a full eight-channel SX1302 gateway, not a single-channel device. Source: Dragino Documentation Center, DLOS8N user manual._

### Variant matrix: which DLOS8N to order

| Order-code element      | Options in the official manual                                                                                                                                                                                                    | What it changes                                                                     | Retailer codes seen in the workbook                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Frequency band (`XXX`)  | `868`: 863–870 MHz, bands EU868, RU864, IN865, KZ865. `915`: 902–928 MHz, bands US915, AU915, AS923, KR920                                                                                                                        | RF front-end filter and supported LoRaWAN regional parameters                       | `-EU868`, `-868` (retailer convention for the 868 band) |
| Cellular option (`YYY`) | None (no modem), `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas: Verizon, AT\&T FirstNet, U.S. Cellular; Canada: Telus), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan: DOCOMO, SoftBank, KDDI) | Whether a SIM slot and LTE modem are fitted; cellular failover becomes available    | `-EC25`, `-EC25-E`                                      |
| GPS                     | Built-in GPS module listed in the Feature list (location and timing)                                                                                                                                                              | Position reporting in the system log and a GPS field reported to the network server | Not separately listed by retailers                      |
| Power                   | 12–24 V DC, 2 A input; IEEE 802.3af PoE port, 37–57 V DC                                                                                                                                                                          | Whether the unit can be fed over the Ethernet cable                                 | Not a separate SKU                                      |

**Which one to buy.** Choose `868` for Europe, Russia, India, Kazakhstan and other EU868/RU864/IN865/KZ865 deployments, and `915` for North America, Australia, Asia-923 and Korea. Choose the EC25 option only if there is no reliable wired or Wi-Fi uplink at the site, because the non-LTE unit exposes the same feature set without a modem — and the manual notes that on a unit without a cellular module the Cellular page reports "Cellular not detected."

![DLOS8N hardware system structure showing the Linux CPU, SX1302/SX1250 radio, Wi-Fi, Ethernet, USB and optional cellular blocks](https://wiki.dragino.com/assets/images/image-20220907154423-1-68c6a879852549d14a4078bd02d22043.png)

_DLOS8N hardware system structure from the official manual: AR9331 Linux host, SX1302 concentrator with two SX1250 front ends, Wi-Fi, 10/100 Ethernet, USB 2.0 host, Mini-PCIe cellular and GPS. Source: Dragino Documentation Center, DLOS8N section 1.4._

### Official specifications

These values are transcribed from section 1.2 of the DLOS8N manual. Where a figure is not published it is explicitly marked rather than inferred.

| Subsystem           | Official specification                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Linux host          | 400 MHz AR9331 processor, 64 MB RAM, 16 MB flash, OpenWrt-based embedded Linux                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Wired interfaces    | 10M/100M RJ45 port × 1, USB 2.0 host connector × 1, Mini-PCIe connector × 1                                                                                                                                                                                                                                                                                                                                                                                                                                |
| LoRaWAN radio       | SX1302 + 2 × SX1250; up to −140 dBm sensitivity with the SX1250 front end; 70 dB CW interferer rejection at 1 MHz offset; operation at negative SNR with CCR up to 9 dB; 8 × 8 channel LoRa packet detectors; 8 × SF5–SF12 and 8 × SF5–SF10 LoRa demodulators; 125/250/500 kHz LoRa demodulator and 1 × (G)FSK demodulator; dual digital TX/RX front-end interfaces; 10 programmable parallel demodulation paths; dynamic data-rate adaptation; true antenna diversity or simultaneous dual-band operation |
| Wi-Fi               | IEEE 802.11 b/g/n, 2.4–2.462 GHz; TX power 11n MCS7/15 11 dBm, 11n MCS0 17 dBm, 11b 18 dBm, 11g 54M 12 dBm, 11g 6M 18 dBm; sensitivity 11g 54M −71 dBm, 11n 20M −67 dBm                                                                                                                                                                                                                                                                                                                                    |
| Cellular (optional) | Quectel EC25 LTE module, standard-size SIM slot, 2 × 4G sticker antennas; up to 150 Mbps downlink and 50 Mbps uplink; LTE, UMTS/HSPA+ and GSM/GPRS/EDGE; MIMO                                                                                                                                                                                                                                                                                                                                              |
| Power over Ethernet | IEEE 802.3af compliant, wide input 37–57 V DC, thermal cut-off, short-circuit protection, over-current protection, 4 kVrms isolation, enhanced surge protection                                                                                                                                                                                                                                                                                                                                            |
| DC power            | 12–24 V DC, 2 A input; feature list quotes 12 V, 300–500 mA consumption                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Environmental       | IP65 enclosure, operating temperature −40 to 85 °C, lightning protection listed in the feature list                                                                                                                                                                                                                                                                                                                                                                                                        |
| Extras              | Built-in GPS module for location and timing, external fibre-glass antenna, "far seeing" LED indicator, packet filtering, auto-provision, remote monitoring                                                                                                                                                                                                                                                                                                                                                 |

### Specifications the manual does not publish

| Item                                                             | Status in the reviewed Dragino documentation                                                           |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Enclosure dimensions and weight of the bare unit                 | Not stated — only the packaged size (49 × 19.5 × 12 cm) and gross weight (2.5 kg) are given            |
| Enclosure material and impact rating                             | Not stated                                                                                             |
| Receiver sensitivity at a specific spreading factor              | Not stated as a per-SF table; only "up to −140 dBm" is quoted                                          |
| Maximum TX power in dBm                                          | Not stated numerically on the DLOS8N page                                                              |
| LoRaWAN 1.0.x / 1.1 certification status                         | Not stated; the manual only says "fully compatible with LoRaWAN protocol"                              |
| Mean time between failures                                       | Not stated                                                                                             |
| Static IP / DHCP reservation behaviour of the fallback interface | Fallback IP is documented (172.31.255.254) but not the lease behaviour                                 |
| Static PDF datasheet URL                                         | The Documentation Center offers a "Download PDF" print button per page; no static PDF URL is published |

### Retailer claims versus official documentation

| Retailer | Retailer SKU          | Price in the workbook (collected 18 December 2026) | What the official manual says                                                        | Assessment                                                                    |
| -------- | --------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Antratek | `DLOS8N-EU868`        | €297.44 incl. VAT / €249.95 excl. VAT              | DLOS8N-868, no cellular option                                                       | Consistent with the 868 MHz non-LTE unit                                      |
| Antratek | `DLOS8N-EU868-EC25`   | €356.94 incl. VAT / €299.95 excl. VAT              | DLOS8N-868 with an EC25-class modem (regional suffix not stated in the retailer SKU) | Ask which EC25 suffix is supplied — EC25-E is the EMEA variant                |
| EXP-Tech | `DLOS8N-EU868`        | €239 excl. VAT                                     | DLOS8N-868, no cellular option                                                       | Consistent                                                                    |
| EXP-Tech | `DLOS8N-EU868-EC25-E` | €289 excl. VAT                                     | DLOS8N-868-EC25-E                                                                    | Consistent with the EMEA modem suffix                                         |
| IoT-Shop | No SKU published      | €255.73 incl. VAT                                  | —                                                                                    | The workbook records no manufacturer SKU; confirm the variant before ordering |

VAT treatment differs per retailer: Antratek publishes both incl. and excl. VAT figures, EXP-Tech publishes the excl. VAT figure only, IoT-Shop publishes the incl. VAT figure only. The figures are reproduced exactly as collected on 18 December 2026 and are not converted or averaged here.

### LEDs, button and Wi-Fi antenna direction

A single waterproof **tri-colour LED** on the enclosure summarises the state machine:

| LED state      | Meaning per the manual                                                             |
| -------------- | ---------------------------------------------------------------------------------- |
| Solid green    | DLOS8N is alive **and** has a LoRaWAN server connection                            |
| Blinking green | The device has Internet access but no LoRaWAN connection, or the device is booting |
| Solid red      | The device has no Internet connection                                              |

![DLOS8N waterproof tri-colour LED indicator states](https://wiki.dragino.com/assets/images/1652411720670-489-bcd1c156e9cb4092cb600b05852a734f.png)

_The DLOS8N uses one waterproof tri-colour LED: solid green = LoRaWAN server connected, blinking green = Internet without LoRaWAN or booting, solid red = no Internet. Source: Dragino Documentation Center, DLOS8N section 1.6._

The **black toggle button** has two documented actions:

* **Long press 4–5 s** — reloads the network and re-initialises the Wi-Fi configuration. The LED blinks green until the reload finishes.
* **Long press more than 30 s** — restarts and restores factory settings. When the button is released the LED turns off.

The DLOS8N uses a **directional Wi-Fi antenna**. The manual includes a direction diagram (section 1.8) that should be followed when the unit is mounted outdoors, because the Wi-Fi elevation pattern is not omnidirectional in the way a stick antenna's is. If the gateway will only use Ethernet or 4G, Wi-Fi direction is irrelevant.

### Package contents, dimensions and weight

| Package item                       | Quantity | Notes                                                                |
| ---------------------------------- | -------- | -------------------------------------------------------------------- |
| DLOS8N LoRaWAN IoT Gateway         | 1        | Variant as ordered (`-868` or `-915`, with or without an EC25 modem) |
| Stick antenna for the LoRa RF part | 1        | Frequency 470, 868 or 915 MHz depending on the model ordered         |
| Packaging                          | 1        | Environmental protection paper box                                   |
| Package size                       | —        | 49 × 19.5 × 12 cm                                                    |
| Weight                             | —        | 2.5 kg                                                               |

**Documentation conflict:** the Feature list advertises an "external fiber glass antenna" while the Packing Information lists a "stick antenna for LoRa RF part". Confirm with the reseller which antenna is in the box for the SKU you order, and plan an external antenna (plus cable and surge protection) if the gateway will be pole-mounted in a cabinet. The packing list does **not** mention a PoE injector, a power supply, a SIM card, mounting brackets or a GPS antenna.

### Step-by-step: first boot and initial access

The DLOS8N is configured as a **Wi-Fi access point** by default. On first boot it auto-generates a Wi-Fi network named `dragino-xxxxxx` with the password `dragino+dragino`. A PC that joins it receives a `10.130.1.xxx` address; the gateway is `10.130.1.1`.

#### Step 1 — Connect to the gateway

Four documented access paths exist:

| Method                           | How                                                                                  | Address to use                               |
| -------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------- |
| Wi-Fi access point (default)     | Join SSID `dragino-xxxxxx`, password `dragino+dragino`                               | `http://10.130.1.1/`                         |
| Ethernet with DHCP from a router | Plug the WAN port into a router; find the leased address in the router's client list | `http://<IP>:8000`                           |
| Wi-Fi client mode with DHCP      | After the gateway joins an upstream AP (System → Wi-Fi → Wi-Fi WAN Client Settings)  | `http://<IP>:8000`                           |
| Fallback IP on the WAN port      | Set a PC Ethernet port to 172.31.255.253, mask 255.255.255.252, cable to WAN         | `http://172.31.255.254:8000` (SSH port 2222) |

#### Step 2 — Log in to the Web UI

Open the address in a browser. The login dialog accepts **root / dragino** or **admin / dragino**. Both accounts have the same Web rights; only `root` can log in over SSH. Change both passwords on first commissioning (System → General) because the defaults are published in the manual.

![DLOS8N web interface login page](https://wiki.dragino.com/assets/images/1652414287022-223-875d9fe5fbc1b5eaf3150718a388c920.png)

_The DLOS8N Web UI login. Default credentials are root / dragino (Web and SSH) and admin / dragino (Web only). Source: Dragino Documentation Center, DLOS8N section 2.2._

#### Step 3 — Choose the uplink

Out of the box the DLOS8N uses the **WAN port** for Internet. Three alternatives are documented:

* **Wi-Fi client** — System → Wi-Fi → Wi-Fi WAN Client Settings → Wi-Fi Survey → pick the AP → enter the passphrase → Save & Apply.
* **Cellular** — on an EC25 model, release the four screws, pull out the PCB and fit the SIM card, then configure System → Cellular. With "Backup WAN" selected the unit uses cellular when WAN or Wi-Fi is not valid and switches back when they recover.
* **Confirm on the Home page** — a green tick means the interface has Internet, a yellow tick means it has an IP address but is not used for Internet, and a red cross means it is not connected.

![DLOS8N home page internet connection status indicators](https://wiki.dragino.com/assets/images/image-20220916112620-2-ad83e175d944e9de492173a37bee7fe3.png)

_The DLOS8N Home page reports each interface with a green tick (Internet), yellow tick (IP but not the active route) or red cross (not connected). Source: Dragino Documentation Center, DLOS8N section 3.5._

#### Step 4 — Note the gateway EUI and set the frequency plan

The unique **gateway ID (EUI)** is shown on the LoRaWAN page. The manual's example value is `a840411e96744154`. Under **LoRa → LoRa**, pick the LoRaWAN frequency plan for your region; the page lists the following hardware limits:

| Hardware version | Valid frequency range | Band names on the page     |
| ---------------- | --------------------- | -------------------------- |
| `868`            | 863–870 MHz           | EU868, RU864, IN865, KZ865 |
| `915`            | 902–928 MHz           | US915, AU915, AS923, KR920 |

After applying, confirm the frequencies actually in use in **LogRead → LoRa Log**. A custom band can be defined with the procedure in the Dragino configuration guides (the page links to "How to customize LoRaWAN frequency band").

**Do not** try to run a 915 MHz plan on the 868 MHz unit. The FAQ says it is "possible but the distance will be very short" because the 868 hardware carries an RF filter for 863–870 MHz, attenuating everything else.

### Step-by-step: register the DLOS8N on The Things Network v3

![DLOS8N forwarding LoRaWAN packets to a network server using the Semtech packet forwarder](https://wiki.dragino.com/assets/images/image-20220513140429-1-61fc075248f45e8e96b53bc5139c87c3.png)

_Packet flow for the TTN v3 example: end node → DLOS8N (Semtech UDP packet forwarder) → The Things Network v3 → application. Source: Dragino Documentation Center, DLOS8N section 4._

#### Step 1 — Create a gateway in the TTN v3 console

1. Sign in at `account.thethingsnetwork.org` and open the console.
2. Choose the cluster picker. The manual maps the clusters to their gateway server addresses:

| TTN v3 cluster  | Gateway server address         |
| --------------- | ------------------------------ |
| Europe 1        | `eu1.cloud.thethings.network`  |
| North America 1 | `nam1.cloud.thethings.network` |
| Australia 1     | `au1.cloud.thethings.network`  |

3. Go to **Gateways → Add gateway**, enter the gateway ID you recorded, the gateway EUI (the DLOS8N's own ID), a name and the frequency plan.
4. **Gateway Server address must match the gateway configuration**, otherwise end nodes will not be able to join.

#### Step 2 — Point the DLOS8N at TTN

In the DLOS8N Web UI open **LoRaWAN → Semtech UDP**, select the TTN-compatible server provider (or Custom with the matching server address), paste the TTN gateway server address, and **Save & Apply**. When the connection is up the Home page reports the LoRaWAN connection as ready and the TTN console shows the gateway as connected. The manual reminds you that "the server address must match the Gateway server address you choose in TTN V3."

#### Step 3 — Match the frequency plan to the end node

In TTN the gateway's frequency plan must match the end device. On the gateway, the band selected under **LoRa → LoRa** must match too. Verify in **LogRead → LoRa Log** that the active channels are the ones you expect.

#### Step 4 — Register an end device and confirm uplinks

The manual uses a Dragino **LT-22222-L** IO controller as the reference node. Register it in TTN with **OTAA**: Device EUI, App EUI and App Key from the device label (three codes the manual describes as dev EUI, app EUI and app key stored in the device at manufacture). Select OTAA activation mode, the LoRaWAN version (v1.0.2 or v1.0.3 are the common options), the regional parameters and the class. Power the node, wait for the join, then read **Live data** in TTN.

### Web UI reference: the pages that matter

| Menu                                                           | What it controls                                                                                                                                       |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Home                                                           | System status; per-interface Internet tick marks; LoRaWAN connection state                                                                             |
| LoRa → LoRa                                                    | Frequency plan and custom band                                                                                                                         |
| LoRa → ABP Decryption                                          | Receive ABP end nodes without a network server, e.g. for offline sites or MQTT/HTTP forwarding                                                         |
| LoRaWAN → Semtech UDP                                          | Generic UDP packet forwarder to TTN, ChirpStack and similar                                                                                            |
| LoRaWAN → Basic Station                                        | LoRaWAN Basic Station for AWS IoT Core for LoRaWAN, TTN, ChirpStack, Senet and Actility ThingPark Enterprise                                           |
| LoRaWAN → LORIOT                                               | Settings for the LORIOT network server                                                                                                                 |
| MQTT Settings                                                  | Forward ABP node data to an MQTT broker                                                                                                                |
| Network → Network Status / Network / Wi-Fi / Cellular          | LAN (AP) settings, WAN settings, Wi-Fi client settings, cellular backup WAN                                                                            |
| System → System Overview / General                             | System information; login passwords, timezone, port forwarding (HTTP/SSH on WAN), fallback interface, keepalive script, logread level, Internet Detect |
| System → Backup/Restore Config                                 | Export and restore configuration                                                                                                                       |
| System → Remote.it, Remote Mgmt & Auto Provision               | Remote access, remote management and batch auto-provision                                                                                              |
| System → Firmware Upgrade, Reboot/Reset, Package Maintain      | Firmware flash, restart/reset, installed packages                                                                                                      |
| LogRead → LoRa Log / Gateway Traffic / System Log / Record Log | Active frequencies, live gateway traffic, system log, recorded logs                                                                                    |

**Internet Detect:** enabled by default on System → General. With auto-detect the gateway reboots after 15 minutes without a network. That is the documented explanation for a gateway that "reboots every 15 minutes without Internet." Manual detect lets you pick Wi-Fi, Ethernet or 4G, or disable the check.

### Alternative network servers and integrations

**ChirpStack via gateway bridge.** Two gateway-bridge firmware builds are named: the ChirpStack v3 bridge (`Chirpstack-Bridge-V3.14.6-Bridge--build-v5.4.1679487778-20230322-2024`) and the ChirpStack v4 bridge (`Chirpstack-Bridge-V4--build-v5.4.1670655072-20221210-1452`). Different ChirpStack versions need different bridge configurations, and after flashing the bridge firmware you do not re-download the bridge package. _Known broken links (checked 25 December 2026): both Dragino download directories for these bridge builds return HTTP 404; use the firmware page or contact Dragino support._

**ChirpStack via the MQTT forwarder.** The MQTT forwarder always runs on the gateway, and the manual's procedure is:

1. In the Web UI set **LoRaWAN → Semtech UDP** to Custom with server address `localhost`, uplink port 1700 and downlink port 1700; Save & Apply.
2. SSH into the gateway (root, port 2222 on the WAN side) and install the package:

```
cd /tmp
wget https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips_24kc/chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
opkg install chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
```

3. Edit `/etc/chirpstack-mqtt-forwarder/chirpstack-mqtt-forwarder.toml`: set `topic_prefix` to the ChirpStack frequency setting and `server` to the broker, for example `tcp://10.130.2.15:1883`. Set `username`, `password`, `ca_cert`, `tls_cert` and `tls_key` as required.
4. Control the service with `/etc/init.d/chirpstack-mqtt-forwarder start|stop|restart` and watch it with `logread -f`.

**MQTT forwarding for ABP nodes.** If end nodes run ABP, the DLOS8N can forward their decoded data straight to an MQTT broker (LoRaWAN → ABP Decryption plus the MQTT Settings page). The manual restricts this path: "only support ABP LoRaWAN End Node."

**Packet filtering.** Unwanted LoRaWAN packets can be dropped on the gateway before forwarding — useful to keep a busy gateway from relaying another operator's devices.

### Power analysis and worked sizing calculations

The manual's Power Analyze table is measured at 12 V and is more informative than the headline "300–500 mA" in the feature list. Representative rows:

| State (12 V input)                             | Current         | Power           |
| ---------------------------------------------- | --------------- | --------------- |
| Starting current                               | 98–154 mA       | 1.18–1.85 W     |
| No network                                     | 155–166 mA      | 1.86–1.99 W     |
| Wi-Fi + Internet, LoRa started                 | 150–160 mA      | 1.80–1.92 W     |
| Wi-Fi + Internet + LoRa + 4G                   | 160–226 mA      | 1.92–2.71 W     |
| Wi-Fi + Internet + LoRa + 4G + 32 GB USB stick | 213–286 mA      | 2.56–3.43 W     |
| Wi-Fi + Internet + LoRa + 32 GB USB stick      | 190–216 mA      | 2.28–2.59 W     |
| 4G connection, LoRa started                    | 117–227 mA      | 1.40–2.72 W     |
| Manual send / manual accept                    | 155 mA / 160 mA | 1.86 W / 1.92 W |

The PoE sub-table (tested at 12 V on the POS side) shows starting current 96–228 mA, no-network 154–166 mA, Wi-Fi + LoRa 154–176 mA, adding 4G 214–228 mA, adding 4G and a 32 GB USB stick 262–286 mA, cellular-only 214–230 mA, and manual send/accept 208 / 164 mA — i.e. roughly 1.15–3.43 W of 12 V power, or about 0.5 W more than the DC table in the same states.

#### Worked example 1 — 12 V battery and solar sizing

Assumptions (worked example, not an official figure): 12 V lead-acid or LiFePO4 pack, average draw 180 mA (Wi-Fi + LoRa with occasional 4G activity, from the table above), 24 h operation, 3 consecutive overcast days, 50 % usable depth of discharge, 75 % charge-path efficiency.

* Daily energy: 12 V × 0.18 A = 2.16 W; × 24 h = **51.8 Wh/day**.
* Autonomy: 51.8 Wh × 3 days = 155.5 Wh; ÷ 0.5 depth of discharge = **311 Wh** of nominal battery, i.e. about 26 Ah at 12 V.
* Recharge in one usable sun hour: 155.5 Wh ÷ (1 h × 0.75) ≈ **207 W** of panel for a single-day recovery, or about 70 W for a three-day recovery.

Sizing conservatively to the manual's worst-case row (286 mA, 3.43 W) gives 82.3 Wh/day and about 330 Wh / 27 Ah of battery. Add the 4G modem's own peaks and a cold-temperature derating before committing to a real site.

#### Worked example 2 — PoE budget

IEEE 802.3af allows about 15.4 W at the PSE and roughly 12.95 W at the PD. The DLOS8N's measured PoE-side consumption is at most 3.43 W (286 mA at 12 V), so a standard 802.3af injector has ample headroom even allowing for cable loss over 100 m of Cat 5e. The manual's wide input range of **37–57 V DC** is the PD-side specification: a passive 24 V injector will not power the DLOS8N, and the unit must see a compliant 802.3af handshake.

#### Worked example 3 — LoRa link budget

The only sensitivity figure the manual publishes is "up to −140 dBm" with the SX1250 front end, and it publishes no TX power in dBm, so a complete link budget cannot be built from official DLOS8N data alone. Using the textbook free-space path loss formula `FSPL(dB) = 32.44 + 20·log10(f MHz) + 20·log10(d km)` as a worked assumption: at 868 MHz, FSPL at 1 km is 32.44 + 58.77 + 0 = **91.2 dB**; at 5 km **105.2 dB**; at 10 km **111.2 dB**. With an illustrative 14 dBm node, 2 dBi node antenna and 3 dBi gateway antenna, the received power at 10 km free-space would be 14 + 2 + 3 − 111.2 = **−92.2 dBm**, comfortably above −140 dBm — which is why real range is set by clutter, Fresnel-zone clearance and the environment, not by receiver sensitivity. Every doubling of distance adds about 6 dB of free-space loss.

### Linux system, packages and storage

The DLOS8N runs an **OpenWrt** Linux system that users are free to configure.

* **SSH:** port **22** when reached via the Wi-Fi AP network, port **2222** through the WAN interface; user `root`, default password `dragino`.
* **File transfer:** SCP and a built-in SFTP server (WinSCP is the manual's Windows example).
* **Flash/RAM:** 16 MB flash and 64 MB RAM. `/tmp` and `/var` live in RAM and are erased on reboot; everything else is on flash. The system itself occupies about 8–10 MB of flash, so there is very little room for user data.
* **USB storage:** plug a USB flash drive or card reader into the USB port, find it with `ls` (e.g. `/dev/sda1`), `mount /dev/sda1 /mnt/`, and make it persistent with `sed -i '3cmount \\dev\\sda1 \\mnt\\' /etc/rc.local`.
* **opkg:** `opkg update`, `opkg list`, `opkg install iperf` (the manual's example pulls in `uclibcxx`). Dragino's package server exposes 3000+ packages.
* **Kernel-module error:** if `opkg install` reports `kernel (= ...)` dependency errors for a `kmod-*` package, the FAQ says to add `--force-depends` "as long as the actual kernel version is the same".

### Firmware upgrade, OTA and recovery

* **Web UI:** System → Firmware Upgrade → choose the image (named `xxxxx–xxxxx-squashfs-sysupgrade.bin`) → Flash Image → Process Update. Uncheck **Preserve Settings** "to ensure that there is no conflict between the old settings and the new firmware"; the gateway boots with defaults afterwards.
* **Linux console:** SCP the image to `/var` and run `/sbin/sysupgrade –n /var/Your_Image`. The manual stresses transferring to `/var`, because the image may exceed the available flash.
* **Cellular caveat:** firmware `lgw--build-v5.4.1746500086-20250506-1102` switched cellular dialing from `pppd` to `qmi`. You must not use Preserve Settings across that change; if you did, reset the gateway to restore normal cellular operation.
* **OTA:** the DLOS8N supports system auto update over the air (details in Dragino's firmware-update documentation).
* **Recovery:** the FAQ points to Dragino's "Recover Gateway" article; the fallback IP below is the documented way back in when the Wi-Fi IP is lost.

The official change-log link under the DLOS8N "Change Log" entry (`.../downloads/LoRa_Gateway/DLSO8/Firmware/ChangeLog`) returned HTTP 404 when checked on 25 December 2026 — a typo in the official page (`DLSO8` instead of `DLOS8`); the `DLOS8` path resolves.

### Deployment scenarios

#### Smart-agriculture pole gateway with 4G backhaul

DLOS8N-868-EC25-E on a pole, PoE or 12 V solar, 868 MHz band, EC25-E for EMEA coverage. Use the directional Wi-Fi antenna only during commissioning, then rely on the cellular link.

#### Point-to-multipoint campus gateway

DLOS8N-915 on a rooftop, Ethernet WAN, external antenna, feeds TTN v3 over Semtech UDP. LogRead → Gateway Traffic is the local acceptance test.

#### Indoor-to-outdoor cabinet retrofit

DLOS8N-868 in an IP65 cabinet with a DIN or PoE injector; the 802.3af port accepts 37–57 V DC. Confirm the enclosure's thermal performance at −40 to 85 °C ambient limits.

#### Offline ABP site

DLOS8N with no WAN: ABP end nodes are decoded on the gateway and pushed to an MQTT broker on the local network. The manual explicitly supports this mode ("no internet connection").

#### ChirpStack-native deployment

DLOS8N forwarding to a local ChirpStack instance through the MQTT forwarder (Semtech UDP on localhost:1700) or the v3/v4 gateway-bridge firmware.

### Acceptance testing and performance baseline

| Test                | Pass criterion                                        | Where to look                                          |
| ------------------- | ----------------------------------------------------- | ------------------------------------------------------ |
| Power-up            | Tri-colour LED leaves solid red once Internet is up   | Enclosure LED                                          |
| Internet            | Home page shows a green tick for the active interface | Web UI → Home                                          |
| LoRaWAN link        | LED solid green; Home page shows LoRaWAN ready        | Web UI → Home, TTN → Gateway live data                 |
| Frequency           | Channels in the log match the regional plan           | LogRead → LoRa Log                                     |
| Uplink path         | Node joins and packets appear in TTN Live data        | TTN console                                            |
| Cellular            | `AT+QNWINFO` returns the expected mode and band       | SSH → `minicom -s`, serial `/dev/ttyModemAT`, 9600 8N1 |
| GPS                 | Position appears after fix                            | LogRead → System Log                                   |
| Storage (if fitted) | Device mounted at `/mnt`                              | SSH                                                    |

### Maintenance and inspection

* Inspect the IP65 gland and antenna connectors annually; re-torque and replace UV-degraded cable ties.
* Check the tri-colour LED and Home page tick marks after every storm; a solid red LED after an outage means the uplink, not the radio, is down.
* Confirm the firmware level and read the change log before updating; on EC25 units remember the pppd→qmi boundary.
* Export the configuration via System → Backup/Restore Config before any upgrade.
* Clean dust from the enclosure fins; retain the fallback-IP procedure for field recovery.
* Record the gateway EUI and the TTN cluster on the asset label.

### Troubleshooting

| Symptom                                                      | Likely cause                                                 | Fix                                                                                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Gateway reboots every 15 minutes                             | Internet Detect is enabled and the uplink is down            | Fix the uplink, or System → General → Internet Detect (manual detect or disable)                             |
| Cannot reach the Web UI after changing Wi-Fi                 | Wi-Fi IP lost                                                | Set PC to 172.31.255.253/255.255.255.252, connect to WAN, browse `http://172.31.255.254:8000`; SSH port 2222 |
| LED solid red                                                | No Internet on the uplink                                    | Check WAN/Wi-Fi/4G status on Home; check cable, DHCP and SIM                                                 |
| LED blinking green                                           | Internet up, LoRaWAN not connected                           | Verify server address, ports 1700/1700 and the gateway EUI in the server console                             |
| End nodes cannot join                                        | Frequency plan or server address mismatch                    | Match LoRa band and TTN gateway server address; check LogRead → LoRa Log                                     |
| Cellular page says "Cellular not detected"                   | Gateway has no EC25 modem                                    | Expected on non-LTE SKUs                                                                                     |
| Cellular stopped working after firmware update               | Preserve Settings carried old pppd config into the qmi build | Reset the gateway                                                                                            |
| `opkg install kmod-...` fails with a kernel dependency error | Kernel ID mismatch                                           | Retry with `--force-depends` if the kernel version is the same                                               |
| USB stick not seen after reboot                              | Mount is not persistent                                      | Add the mount line to `/etc/rc.local`                                                                        |
| 868 unit used on 915 MHz plan performs badly                 | RF filter attenuates out-of-band frequencies                 | Use the correct hardware band                                                                                |
| Firmware image rejected                                      | Wrong file or not in `/var`                                  | Use the `squashfs-sysupgrade.bin` image; SCP to `/var`                                                       |
| Time sync fails with a Windows NTP host                      | Documented limitation                                        | Point `system.ntp.server` at a pool address with `uci`                                                       |

### Frequently asked questions

**What is a Dragino DLOS8N?** An outdoor, IP65, open-source LoRaWAN gateway built around a Semtech SX1302 concentrator with two SX1250 transceivers, an AR9331 Linux host, Wi-Fi, Ethernet, optional 4G LTE and GPS. It forwards LoRaWAN traffic to TTN, ChirpStack, LORIOT and other servers using the Semtech UDP packet forwarder or LoRaWAN Basic Station.

**Which frequency band should I buy?** `868` covers 863–870 MHz (EU868, RU864, IN865, KZ865); `915` covers 902–928 MHz (US915, AU915, AS923, KR920). The hardware filter is band-specific, so buying the wrong one is not fixable in software.

**Does the DLOS8N need a 4G SIM?** Only if you order the EC25 option. Without it the unit is Ethernet and Wi-Fi only and the Cellular page shows "Cellular not detected".

**What is the default Wi-Fi password?** SSID `dragino-xxxxxx`, password `dragino+dragino`; the gateway is at 10.130.1.1 and the Web login is root / dragino (or admin / dragino).

**How do I reach the DLOS8N if I lose its IP?** Use the fallback IP: PC 172.31.255.253, mask 255.255.255.252, gateway 172.31.255.254, HTTP port 8000 and SSH port 2222.

**What power supply does it need?** 12–24 V DC at 2 A, or IEEE 802.3af PoE (37–57 V DC). Measured consumption at 12 V is roughly 1.2–3.4 W depending on Wi-Fi, 4G and USB load.

**Can the DLOS8N work without a LoRaWAN server?** Yes for ABP end nodes: the manual documents ABP decryption on the gateway so data can be forwarded to your own MQTT or HTTP service.

**Can it connect to ChirpStack?** Yes — through the gateway-bridge firmware (separate v3 and v4 builds) or the ChirpStack MQTT forwarder installed with `opkg`.

**Does it work with LORIOT and AWS IoT Core?** Yes: LORIOT has its own settings page; Basic Station covers AWS IoT Core for LoRaWAN, TTN, ChirpStack, Senet and Actility ThingPark Enterprise.

**Why does the gateway reboot every 15 minutes without Internet?** Internet Detect is on by default and reboots the unit after 15 minutes without a network. Change or disable it on System → General.

**How much flash is free for my own files?** The system uses about 8–10 MB of the 16 MB flash; `/tmp` and `/var` are RAM. Use a USB stick for anything larger.

**Is the DLOS8N an 8-channel gateway?** The radio is an SX1302 with 8 × 8 channel LoRa packet detectors and ten programmable parallel demodulation paths — it is a full multi-channel concentrator, not a single-channel gateway.

### Downloads and technical documents

| Resource                                          | Link                                                                                                                            | Purpose                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| DLOS8N user manual (this review's primary source) | https://wiki.dragino.com/docs/LoRaWAN-Gateway/outdoor-gateways/dlos8n/                                                          | Full specification, setup, Web UI and FAQ          |
| Dragino Documentation Center                      | https://wiki.dragino.com/                                                                                                       | Gateway and end-node manuals                       |
| LoRaWAN gateway product list                      | https://wiki.dragino.com/docs/LoRaWAN-Gateway/                                                                                  | Compare DLOS8N with other Dragino gateways         |
| DLOS8N firmware directory                         | https://www.dragino.com/downloads/index.php?dir=LoRa\_Gateway/DLOS8/Firmware/Release/                                           | sysupgrade images (browser User-Agent required)    |
| Gateway firmware update guide                     | https://wiki.dragino.com/docs/LoRaWAN-Gateway/firmware-update/                                                                  | Upgrade and OTA procedure                          |
| Dragino OpenWrt source (LEDE 18.06)               | https://github.com/dragino/openwrt\_lede-18.06                                                                                  | Build your own firmware                            |
| ChirpStack MQTT forwarder package                 | https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips\_24kc/                                  | `chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk` |
| ChirpStack integration guide                      | https://wiki.dragino.com/docs/LoRaWAN-Server/network-server/chirpstack/                                                         | Bridge and MQTT forwarder setup                    |
| Custom frequency band guide                       | https://wiki.dragino.com/docs/LoRaWAN-Gateway/configuration/how-to-customize-lorawan-frequency-band/                            | Non-standard channel plans                         |
| MQTT forward instruction                          | https://wiki.dragino.com/docs/LoRaWAN-Gateway/cloud-integration/mqtt-forward-instruction/                                       | ABP node data to an MQTT broker                    |
| ABP communication without a server                | https://wiki.dragino.com/docs/LoRaWAN-Gateway/configuration/communicate-with-abp-end-node-without-lorawan-network-server-lg308/ | Serverless ABP mode                                |
| Packet filtering                                  | https://wiki.dragino.com/docs/LoRaWAN-Gateway/configuration/filter-unwanted-lorawan-packets/                                    | Drop unwanted packets                              |
| Dragino support                                   | mailto:support@dragino.com                                                                                                      | Monday–Friday 09:00–18:00 GMT+8                    |

### References and validation

This page was written from the Dragino Documentation Center DLOS8N user manual (sections 1–16, including the Power Analyze table, the FAQ and the Order and Packing information), cross-checked against the retailer rows extracted from the workbook for Antratek, EXP-Tech and IoT-Shop. No DLOS8N was powered, configured or tested. Conflicts in the official text are flagged rather than smoothed over: the Feature list's 12 V 300–500 mA consumption versus the lower measured rows in the Power Analyze table, the "external fiber glass antenna" feature versus the "stick antenna" packing list, and the two broken official links (the `DLSO8` change-log typo and the two ChirpStack gateway-bridge download directories). Values the manual does not publish are marked "not stated".

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LG308N indoor gateway](dragino-lg308n-indoor-gateway.md) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [LoRaWAN IoT Kit v3](dragino-lorawan-iot-kit-v3.md) · [RAK7289V2 WisGate Edge Pro](../rakwireless/rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAKwireless hub](../rakwireless/) · [AIoT documentation overview](../aiot-wiki-home-page.md)
