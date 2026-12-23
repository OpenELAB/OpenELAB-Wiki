---
keywords:
  - RAK7289V2
  - RAK7289CV2 LTE
  - WisGate Edge Pro
  - RAK7289 16 channel gateway
  - WisGateOS 2
  - RAK7289V2 TTN ChirpStack
  - RAK7289V2 outdoor installation
description: >-
  RAK7289V2 and RAK7289CV2 gateway guide: 8/16-channel SX1303, IP67
  installation, WisGateOS 2, LTE failover, TTN, ChirpStack and WisDM.
---

# RAK7289V2 / RAK7289CV2 WisGate Edge Pro Outdoor LoRaWAN Gateway

{% hint style="info" %}
**Product:** [RAKwireless RAK7289CV2 LTE WisGate Edge Pro at OpenELAB](https://openelab.io/products/rakwireless-rak7289v2-wisgate-edge-pro?variant=45575658635462). Verified OpenELAB variants: [8-channel EU868, **Rak-715123**](https://openelab.io/products/rakwireless-rak7289v2-wisgate-edge-pro?variant=45575658635462), [16-channel EU868, Rak-715100](https://openelab.io/products/rakwireless-rak7289v2-wisgate-edge-pro?variant=45575658668230), [8-channel 915 MHz, Rak-716133](https://openelab.io/products/rakwireless-rak7289v2-wisgate-edge-pro?variant=50019726393542), and [16-channel 915 MHz, Rak-716134](https://openelab.io/products/rakwireless-rak7289v2-wisgate-edge-pro?variant=50019728064710). Choose the applicable region/sub-band. RAK7289V2 (without cellular modem) is also documented by RAKwireless; it is a separate hardware variant, not the same as the verified OpenELAB LTE listing. LoRa antennas are not included in the standard manufacturer package; select compatible antennas separately.
{% endhint %}

### What is RAK7289V2 / RAK7289CV2 WisGate Edge Pro?

The WisGate Edge Pro V2 is an industrial outdoor LoRaWAN gateway with one or two Semtech SX1303 concentrator cards, supporting 8 or 16 channels depending on hardware. It runs WisGateOS 2 (OpenWrt-based), supports Ethernet and Wi-Fi, integrated GPS, and optional LTE Cat 4 on the **RAK7289CV2**. It forwards LoRaWAN end-device traffic to a remote network server or hosts a local LoRaWAN Network Server. The gateway replaces the original RAK7289 generation; do not use legacy firmware or pinout procedures interchangeably.

Typical applications include industrial monitoring across outdoor sites, smart agriculture, campus sensor networks, metering and multi-gateway infrastructure. It is not a Meshtastic relay, cellular end device, or a general-purpose Internet router replacement.

#### Which hardware variant is appropriate?

| Variant               | LoRa channels  | Backhaul             | LoRa ports |
| --------------------- | -------------- | -------------------- | ---------- |
| RAK7289V2 8-channel   | 1 × SX1303, 8  | Ethernet, Wi-Fi      | 1 × N-type |
| RAK7289V2 16-channel  | 2 × SX1303, 16 | Ethernet, Wi-Fi      | 2 × N-type |
| RAK7289CV2 8-channel  | 1 × SX1303, 8  | Ethernet, Wi-Fi, LTE | 1 × N-type |
| RAK7289CV2 16-channel | 2 × SX1303, 16 | Ethernet, Wi-Fi, LTE | 2 × N-type |

All family variants support GPS and Wi-Fi; dying gasp is identified as optional in the feature table, so verify hardware and firmware support. The manufacturer's ordering table lists it across variants but availability must be checked. A second LoRa port is not antenna diversity for an 8-channel card: order the correct hardware.

![RAK7289V2 block diagram without LTE](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/datasheet/2.without-lte.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 datasheet._

![RAK7289CV2 block diagram with LTE](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/datasheet/1.with-lte.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 datasheet._

### Technical specifications and interfaces

| Parameter                          | Value                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------- |
| Processor / RAM                    | MT7628, 128 MB DDR2 RAM                                                     |
| LoRa concentrator                  | SX1303 mPCIe, max two cards                                                 |
| LoRa channel count                 | 8 standard, 16 optional hardware                                            |
| Regional bands (variant-dependent) | EU868, IN865, US915, AU915, KR920, AS923-1/2/3/4, EU433, CN470              |
| LoRa TX output / sensitivity       | Up to 27 dBm; −141 dBm at SF12 per datasheet                                |
| Wi-Fi                              | IEEE 802.11b/g/n 2.4 GHz, 2×2 MIMO, channels 1–13 where permitted           |
| Ethernet                           | 10/100 Mbps RJ45, IEEE 802.3af PoE                                          |
| PoE                                | 37–57 V DC IEEE 802.3af at gateway                                          |
| DC power                           | Regulated 12 V DC through dedicated waterproof port                         |
| Battery option                     | RAK9155 Battery Plus, optional regulated 12 V output                        |
| Cellular (CV2 only)                | LTE Cat 4 module variant, NanoSIM                                           |
| GPS                                | Integrated GPS and antenna                                                  |
| Antennas                           | External N-type LoRa; internal Wi-Fi, GPS and LTE (if fitted)               |
| Storage                            | Factory-installed 16 or 32 GB microSD, production-dependent                 |
| Enclosure                          | Aluminum and plastic, IP67/NEMA-6 as listed                                 |
| Mechanical size                    | 240 × 240 × 89.5 mm                                                         |
| Gateway mass                       | 4.6 kg excluding external accessories                                       |
| Operating / storage temperature    | −30 to +55 °C / −40 to +85 °C                                               |
| Humidity                           | 0–95% RH non-condensing for operation and storage                           |
| Mounting                           | Pole or wall                                                                |
| OS                                 | WisGateOS 2; built-in LNS LoRaWAN 1.0.3 as published                        |
| Optional features                  | LBT, fine timestamp, packet buffering, dying gasp, extension modules, WisDM |

Source: [RAK7289V2/CV2 datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/datasheet/). Radio output power is hardware capability; actual permitted EIRP depends on country, antenna gain, cable losses and channel regulations. Avoid assuming 27 dBm legal in all countries. Approximate link budgeting: EIRP = configured TX dBm + antenna gain dBi − cable/arrestor losses dB. Conduct a real site survey rather than inferring coverage from maximum sensitivity.

#### Wi-Fi detailed RF specifications (manufacturer per-chain TX / typical RX)

Operating band 2.400–2.4835 GHz; use legal channels and configured country.

| Mode/rate         | TX dBm | Typical RX sensitivity dBm |
| ----------------- | -----: | -------------------------: |
| 802.11b 1 Mbps    |     19 |                        −95 |
| 802.11b 11 Mbps   |     19 |                        −88 |
| 802.11g 6 Mbps    |     18 |                        −90 |
| 802.11g 54 Mbps   |     16 |                        −75 |
| 802.11n MCS0 HT20 |     18 |                        −89 |
| 802.11n MCS7 HT20 |     16 |                        −72 |
| 802.11n MCS0 HT40 |     17 |                        −86 |
| 802.11n MCS7 HT40 |     15 |                        −68 |

#### LTE module bands for CV2 only

| Modem variant (manufacturer region designation) | LTE FDD           | LTE TDD | Legacy bands                      |
| ----------------------------------------------- | ----------------- | ------- | --------------------------------- |
| EG95-E (EMEA)                                   | B1/3/7/8/20/28A   | —       | WCDMA B1/8; GSM/EDGE B3/8         |
| EG95-NA (North America)                         | B2/4/5/12/13      | —       | WCDMA B2/4/5                      |
| EC25-J (Japan)                                  | B1/3/8/18/19/26   | B41     | WCDMA B1/6/8/19                   |
| EC25-AU (Brazil in RAK datasheet)               | B1/2/3/4/5/7/8/28 | B40     | WCDMA B1/2/5/8; GSM/EDGE B2/3/5/8 |

Select a compatible modem, carrier and activated data SIM; match both LTE regional hardware and LoRaWAN frequency plan. These are distinct radio choices. A gateway may have a physical SIM slot even on non-LTE hardware; the existence of the slot does not enable cellular.

#### Interface map

![RAK7289V2 and RAK7289CV2 labelled connectors and LEDs](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/datasheet/rak7289v2-interfaces.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 datasheet._

| Interface        | Function                                                                              |
| ---------------- | ------------------------------------------------------------------------------------- |
| LoRa1 / LoRa2    | External N-type antenna port(s); second used for 16-channel hardware                  |
| ETH (PoE)        | Ethernet data and optional 802.3af input                                              |
| DC Input         | Regulated 12 V DC or approved RAK Battery Plus                                        |
| Console          | USB Type-C maintenance/debug connection                                               |
| RESET            | Short press reboot; ≥5 s factory reset (erases configuration)                         |
| NanoSIM          | 12 × 9 × 0.67 mm cellular SIM on CV2                                                  |
| TF card          | Factory-fitted microSD for logs and frame recovery; do not remove during installation |
| Reserved         | No user function; keep sealed                                                         |
| Ground pad/screw | Protective grounding and surge protection system                                      |
| LEDs             | PWR, ETH, LoRa1/2, LTE if fitted, WLAN                                                |

#### LED status interpretation

| LED   | On / flashing / off                                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------ |
| PWR   | On: power present; off: no power                                                                       |
| ETH   | On: link; flashing: traffic; off: link down                                                            |
| LoRa1 | On: radio active; flicker: RF traffic; off: inactive                                                   |
| LoRa2 | Same, only 16-channel hardware                                                                         |
| LTE   | 200 ms bright/1800 ms dark searching; 1800 ms bright/200 ms dark registered idle; fast flicker traffic |
| WLAN  | On: AP or station enabled; flashing: data; off: both disabled                                          |

LED activity alone does not prove delivery to a LoRaWAN network server. Verify status in the gateway dashboard and on the receiving LNS.

### Unboxing, pre-configuration and safe outdoor installation

![Manufacturer package list](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/1.package-list.png)

_Source: RAKwireless installation guide._

Verify enclosure, injector, mounting hardware and delivered accessories. LoRa antennas not included: select one (8 channels) or two (16). Prepare PC, outdoor Ethernet, qualified lightning protection, mounting tools, and NanoSIM (CV2). Inspect seals/connectors. Outdoor electrical work, height work and structural support for the 4.6 kg enclosure plus antennas require trained personnel and applicable codes; avoid storms.

**Pre-commission indoors:** insert SIM, attach antennas, power, Web UI, WAN/LNS, test node, export backup. Then power off and field-mount: secure enclosure, professional ground/SPD, antennas and cables, weatherproofing, single approved power source. Verify WAN, GPS, LNS, uplinks and failover after installation.

#### Insert SIM (RAK7289CV2)

Power off for safe maintenance, especially on WisGateOS earlier than 2.3.1. RAK documents SIM hot-swap support from 2.3.1; nevertheless power off if unsure. Unscrew NanoSIM metal cap, insert activated NanoSIM in the marked orientation, reinstall and securely seal the cap without damaging the gasket. Use a compatible plan and APN.

![Open sealed NanoSIM interface](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/Unscrewing-interface.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Insert SIM in correct orientation](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/insert-SIM-card.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

#### Mount the gateway

* Fasten the bracket to the enclosure with the four specified M6×12 screws.
* Fit the pole clamps and tighten bolts, washers and nuts. Included clamps support 50–100 mm pole diameters; larger poles require suitable separately obtained hose clamps/structural mounting solution.
* Hang gateway on mounting hook, adjust vertical alignment with the adjustment screw, secure with the two M6×12 screws. Do not leave weight on the hook alone. Confirm installation integrity and antenna vertical alignment.

![Attach bracket to enclosure](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/2.mounting.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Fit mounting clamps around pole](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/3.clamps.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Hose-clamp mounting alternative](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/4.hose-clamps.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Hang, align and fasten enclosure](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/5.fasten-enclosure.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

#### Grounding, lightning and Ethernet surge protection

A professional lightning protection design is essential for outdoor gateways. Grounding, RF arrestors and data surge protection form one coordinated system; the manufacturer notes lightning damage is not covered by its normal warranty. Ground bonding and earth electrode requirements depend on local regulations and building protection system.

![Official gateway enclosure, antenna arrestor and Ethernet SPD grounding diagram](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/10.lightning-protection.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

The official installation guide specifies:

* Ground enclosure at bottom-left ground point with 10 AWG or thicker grounding conductor to a qualified protective-earth point.
* Install correctly rated N-type female-to-male LoRa arrestors for each external antenna connection. Bond each to the proper ground rail/bar with 10 AWG or thicker conductor, kept short and straight as appropriate to the engineered protection system.
* Put appropriately rated Ethernet/PoE SPD between outdoor gateway and indoor injector/switch/router, and bond to the building ground. Select outdoor-rated cabling and SPD appropriate to Ethernet and 802.3af. The gateway already includes Ethernet-side surge protection; the additional SPD protects downstream indoor equipment.
* RAK recommends the RAK9731 Pulsar N-type cable (LMR-400 style, appropriate length), LoRa arrestors, signal surge protective device and outdoor Ethernet cabling. Verify ratings and compatibility for the actual site.

Do not treat these diagrams as a substitute for a licensed installation design. Verify protective bonding continuity, weatherproofed connection condition and cable routing as part of acceptance.

#### Connect antennas without stressing the enclosure

Connect one appropriate-band antenna to each required LoRa port. Long/heavy 8 dBi fiberglass antennas **must be mounted independently**, not directly on the gateway N connector or on a directly mounted arrestor. Wind load can break connectors and compromise IP67. Connect external pole-mounted antenna via suitable RF coax and arrestor; account for cable loss. Use strain relief and follow product antenna torque/connector guidance. Do not leave an active RF port open when powering the device.

![Gateway with RF antennas connected; long antennas require independent supports](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/11.attached-antenna.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

#### Ethernet gland and seal

Seat and tighten the weatherproof Ethernet gland; use suitable cable and maintain drip loops. Manufacturer sealing procedure: clean connector; apply PVC layer with 50% overlap extending about 10 mm below connector; stretch waterproof tape per instructions and apply three overlapping layers; add three final PVC layers covering head/tail with 50% overlap. Inspect for gaps and ensure tape does not defeat drain/vent or service access. Also seal unused ports with their caps. Re-inspect after weather exposure.

![Initial PVC wrap](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/7.pvc-tape.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Waterproof tape layers](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/8.waterproof-tape.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Final PVC wrapping](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/9.pvc-wrapping.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

#### One approved power input only

* **PoE:** connect gateway ETH (PoE) through properly rated cable to injector PoE output, then supply injector power. Connect injector LAN to switch/router or PC as appropriate. Use IEEE 802.3af equipment, not passive improvised PoE.
* **DC:** use the designated waterproof connector and a regulated 12 V DC certified supply. Connect Ethernet separately if used as data backhaul.
* **Off-grid:** use approved optional RAK9155 Battery Plus or compatible manufacturer-documented solar/battery system with regulated 12 V output. Never connect an unregulated solar charger/panel to the DC input, and never use both inputs simultaneously. Overvoltage damages hardware and can void warranty.

![Gateway PoE wiring through injector](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/12.powering-the-gateway.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

![Regulated external DC supply connection](https://images.docs.rakwireless.com/wisgate/rak7289v2-rak7289cv2/quickstart/external-power-supply.png)

_Source: RAKwireless RAK7289V2/RAK7289CV2 installation guide._

Source: [Unboxing and installation](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/installation-guide/) and [power specifications](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/datasheet/).

### WisGateOS 2 initial access and security

**Wi-Fi AP:** locate RAK7289V2\_XXXX or RAK7289CV2\_XXXX (last two MAC bytes), connect to initial open network in controlled environment; browser 192.168.230.1. After commissioning disable AP or set strong password.

**Ethernet:** injector LAN to PC (PoE output to gateway). Default 169.254.X.X derives from final two MAC bytes (hex 0F:01 → 169.254.15.1). Configure PC in same subnet (169.254.15.100/16 example), browse gateway; with router DHCP check lease. Restore PC original IP settings after work.

First login requires password ≥12 chars, Latin letter, number, special character; accept license. Subsequent username root, your set password. Save securely; forgotten password requires factory reset, which erases configuration. Export backup, note EUI and model. Restrict Web UI to authorized management network.

### WAN, LAN and failover

Network > WAN: configure Ethernet (DHCP or static address with gateway/DNS), Wi-Fi (enable interface, scan/select ESSID or enter manually, correct encryption and key, save), and cellular on CV2 (activated SIM, APN, username/password/PIN as required). Check usable IP, DNS and Internet path, not only LED or registration. With PoE, router/switch uses injector LAN; with DC use gateway Ethernet directly for data. Use a reserved DHCP address for stable management when appropriate. In Network > LAN set DHCP server, Ethernet LAN and Wi-Fi AP; do not enable conflicting WAN/LAN mode on the port. Use non-overlapping subnet and limited management access. Secure or disable AP.

**Multi-WAN:** Enable multiple interfaces, select Change Priority (e.g. Ethernet, LTE, Wi-Fi), configure per-interface tracking using ping or HTTP with suitable health target, retry/recovery settings. Test: send baseline uplink, interrupt primary data path without cutting PoE power, verify backup becomes active and new LNS payload received, restore primary and verify failback; record delay/loss/duplicates. Test buffering where enabled. This measures actual availability, not just Ethernet link. [Multi-WAN](https://learn.rakwireless.com/hc/en-us/articles/35981258308247-understanding-multi-wan-network-backup); [Auto failover](https://learn.rakwireless.com/hc/en-us/articles/35902135006871-how-to-enable-auto-failover-on-rak-gateways-using-ping-or-http-tracking); [Network manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/network/).

### LoRaWAN operating modes and region planning

| Mode                    | Where network functions run                | Appropriate use                                                                              |
| ----------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Built-in Network Server | On the gateway                             | Isolated/local networks, quick pilots, local app integrations, central gateway for extenders |
| Packet Forwarder        | External LNS                               | Existing ChirpStack, TTN, Loriot or multi-gateway architecture; UDP or MQTT bridge           |
| Basics Station          | External LNS over WSS/TLS; optionally CUPS | Authenticated managed networks, cloud platforms                                              |

LoRa > Configuration sets Work Mode. Select correct country and physical frequency plan first. A country code may automatically constrain TX power and LBT; don't override compliance settings. When operating 16 channels, server must support correct combined radio plan and network region. Confirm EU868, US915, AU915 or other region on every end device and backend. In US915/AU915 confirm compatible sub-bands/channel masks. The network and device MAC versions and activation keys need to match; see [WisGateOS LoRa Configuration manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/lora-configuration/).

### Example 1: local built-in LoRaWAN Network Server

In LoRa > Configuration choose Built-in network server, correct country and band, then Save. Under LoRa > Applications create an application with Separate Application keys (unique keys preferred; Unified Application key shares a key). Add an end device with DevEUI, AppKey, relevant App/Join EUI, matching LoRaWAN MAC version (1.0.2/1.0.3), region revision and device class. OTAA is recommended. ABP instead requires device address, AppSKey and NwkSKey and correct frame counters. Register a [RAK4631 Arduino node](rak-rak4631-wisblock-lpwan-module-arduino.md) or another compatible end device, trigger join and send the Hello! payload. Verify the join, raw bytes, FPort, uplink frame count, RSSI/SNR in device data and LoRa Statistics. Test a safe Class A downlink after an uplink opens receive windows. Save nonsecret evidence and a backup.

#### Advanced local server options

| Option                  | Engineering use and caveat                                                                                     | Manufacturer procedure                                                                                                                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Country code            | Regional power and LBT enforcement                                                                             | [Country code setup](https://learn.rakwireless.com/hc/en-us/articles/35955480374167-how-to-configure-country-code-on-rak-lorawan-gateways-for-rf-compliance)                                            |
| Packet whitelist/filter | Accept only intended devices; test join and data before activating                                             | [Packet filter](https://learn.rakwireless.com/hc/en-us/articles/35981809986071-configure-packet-filter-on-rak-lora-gateways)                                                                            |
| Gateway Backend         | Central built-in NS with extender gateways via MQTT; use secure broker and unique IDs                          | [Multi-gateway Gateway Backend](https://learn.rakwireless.com/hc/en-us/articles/35982425277463-How-to-Configure-a-RAK-Multi-Gateway-LoRaWAN-Network-Using-Gateway-Backend-Built-in-Network-Server-Mode) |
| Auto Add Device         | OTAA automatic registration for matching AppKey and Application EUI; only authorized fleet, not universal join | [Auto Add Device](https://learn.rakwireless.com/hc/en-us/articles/35799908448663-how-to-use-auto-add-device-on-rak-lorawan-gateways)                                                                    |
| Batch registration      | CSV/import or auto-generation, unique addressing/keys; validate small batch before fleet                       | [Batch Add Devices](https://learn.rakwireless.com/hc/en-us/articles/34600752584471-how-to-batch-add-devices-to-a-rak-lorawan-gateway)                                                                   |
| MQTT                    | Forward decoded uplink and configured downlink via broker                                                      | [Generic MQTT integration](https://learn.rakwireless.com/hc/en-us/articles/35956743083543-configure-generic-mqtt-integration-with-built-in-network-server)                                              |
| HTTP(S)                 | Send events to a webhook/REST endpoint                                                                         | [HTTP/HTTPS integration](https://learn.rakwireless.com/hc/en-us/articles/35981008302231-HTTP-HTTPS-Integration-to-Forward-LoRaWAN-Data-to-the-Cloud)                                                    |
| AWS                     | IoT Core endpoint and credentials                                                                              | [AWS IoT Core integration](https://learn.rakwireless.com/hc/en-us/articles/26475924574103-How-To-Implement-AWS-Integration-for-WisGate-Edge-V2)                                                         |

Gateway Backend settings include MQTT address (local default 127.0.0.1), port 1883 default for unencrypted local broker, MQTT v3.1/v3.1.1, authentication, TLS, keepalive and uplink/downlink/ack/stats topics. Configure remote extenders to reach the central broker using their authorized credentials; confirm packet traffic in central LNS. Do not expose an unauthenticated broker to the Internet.

### Example 2: ChirpStack/TTN via Semtech UDP

Register the exact gateway EUI from Dashboard > Overview in your ChirpStack v4 tenant and select the compatible region/sub-band. Confirm Gateway Bridge and enabled\_regions. In LoRa > Configuration choose Packet Forwarder > Semtech UDP GWMP, configure your own server hostname/IP, uplink/downlink UDP ports (typically 1700), then Save. Confirm LNS Online and send a test OTAA device uplink. Legacy UDP provides no native TLS, so use a protected private network/VPN or prefer authenticated Basics Station.

[ChirpStack v4 UDP](https://learn.rakwireless.com/hc/en-us/articles/34009196768791-how-to-connect-rak-gateways-to-chirpstack-v4-via-udp) · [ChirpStack v3 UDP](https://learn.rakwireless.com/hc/en-us/articles/35980054917271-how-to-connect-rak-gateways-to-chirpstack-v3-via-udp) · [TTN v3 UDP](https://learn.rakwireless.com/hc/en-us/articles/34008685153943-how-to-connect-rak-gateways-to-ttn-v3-via-udp) · [LORIOT UDP](https://learn.rakwireless.com/hc/en-us/articles/33839050412311-how-to-connect-rak-gateways-to-loriot-via-udp).

### Example 3: ChirpStack v4 MQTT Bridge

Choose Packet Forwarder > LoRa Gateway MQTT Bridge > MQTT ChirpStack 4.x (Protobuf). Configure authorized broker address, region, authentication, TLS/CA and port (1883 is plain MQTT default; use an approved TLS endpoint for production). Verify broker/topic settings against server, then LNS Online and real end-device data. This transports gateway-level packets, not decoded application telemetry.

With 16 channels grouped into US915 channels 0–15, RAK's v4 MQTT guide maps the region placeholder to the first 8-channel sub-band us915\_0 even for channels 8–15; configure both required server sub-bands. Similar behavior is documented for US915/AU915/CN470. Inspect actual topics and enabled regions. [ChirpStack v4 MQTT](https://learn.rakwireless.com/hc/en-us/articles/34008806066711-how-to-connect-rak-gateways-to-chirpstack-v4-via-mqtt) · [v3 JSON MQTT](https://learn.rakwireless.com/hc/en-us/articles/35979039759767-how-to-connect-rak-gateways-to-chirpstack-v3-via-mqtt-json) · [v3 Protobuf MQTT](https://learn.rakwireless.com/hc/en-us/articles/35979643096087-how-to-connect-rak-gateways-to-chirpstack-v3-via-mqtt-protobuf). Avoid legacy unsupported ChirpStack v2 for new deployments.

#### Advanced Packet Forwarder options

| Feature                  | When to enable                                                                                              | Source                                                                                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Custom/private channels  | Specific compatible plan permitted by jurisdiction; verify endpoint and server config                       | [Private channels](https://learn.rakwireless.com/hc/en-us/articles/34169889879191-how-to-configure-private-lorawan-channels-on-rak-gateways)                  |
| Automatic data recovery  | Buffer uplinks during LNS link loss and resend when recovered; check SD health, replay behavior, duplicates | [Auto Data Recovery](https://learn.rakwireless.com/hc/en-us/articles/35980330885143-how-to-enable-auto-data-recovery-for-packet-forwarder-mode)               |
| Secondary LNS forwarding | Secondary monitor/redundancy; primary handles device control; avoid conflicting downlinks                   | [LoRaWAN configuration chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/lorawan-configuration/)                                     |
| Fake GPS                 | Manual actual fixed site coordinates if GPS unavailable; not fabricated report                              | [Static/fake GPS](https://learn.rakwireless.com/hc/en-us/articles/34623631747735-how-to-set-up-fake-gps-for-virtual-gateway-location)                         |
| Fine timestamp           | Hardware-dependent high-resolution timestamps, needs synchronization for TDOA                               | [Fine Timestamp](https://learn.rakwireless.com/hc/en-us/articles/35956454537111-how-to-enable-fine-timestamp-for-precise-lorawan-geolocation-on-rak-gateways) |
| Packet filter            | Authorized whitelist; verify join before filtering                                                          | [Packet filter](https://learn.rakwireless.com/hc/en-us/articles/35981809986071-configure-packet-filter-on-rak-lora-gateways)                                  |
| Auto-connect TTN EU1     | Compatible EU1 setup only, still register device and gateway; confirm current cluster                       | [TTN EU1 auto-connect](https://learn.rakwireless.com/hc/en-us/articles/33756452884119-how-to-auto-connect-rak-gateway-to-ttn-eu1-in-packet-forwarder-mode)    |
| Country code/LBT         | Applicable spectrum rules; verify firmware/hardware, no unlicensed channel plan                             | [Country code](https://learn.rakwireless.com/hc/en-us/articles/35955480374167-how-to-configure-country-code-on-rak-lorawan-gateways-for-rf-compliance)        |

Buffering is not a guarantee of zero data loss—finite storage, link and server behavior, downlinks, duplicate suppression and power loss can affect results. Test outage and recovery deliberately on lab equipment.

### Example 4: Basics Station LNS on TTN v3

Register exact gateway EUI and regional frequency plan, generate gateway-specific LNS API key. In LoRa > Configuration choose Basics Station, LNS, server URL wss://eu1.cloud.thethings.network (use actual cluster), port 8887, TLS server authentication and Client token. Install provider trust/CA and token, Save, verify Connected and an end-device join/uplink. Allow outbound TCP 8887/DNS/NTP; check clock and TLS rather than bypassing verification.

[TTN LNS](https://learn.rakwireless.com/hc/en-us/articles/34006038655639-how-to-connect-rak-gateways-to-ttn-v3-using-basics-station-lns); [AWS LNS](https://learn.rakwireless.com/hc/en-us/articles/35977313751959-how-to-connect-rak-gateway-to-aws-iot-core-using-basics-station-lns); [ChirpStack v3 LNS](https://learn.rakwireless.com/hc/en-us/articles/35977609141655-how-to-connect-rak-gateway-to-chirpstack-v3-using-basics-station-lns); [v4 LNS](https://learn.rakwireless.com/hc/en-us/articles/35978760611607-how-to-connect-rak-gateway-to-chirpstack-v4-using-basics-station-lns).

**CUPS:** Basics Station can obtain remote configuration/credentials from CUPS; select CUPS and enter provider-specific URL/port/trust/authentication. CUPS-BOOT is for initial enrollment before CUPS. Protect credentials separately from LNS and verify enrollment plus actual uplink. [AWS CUPS](https://learn.rakwireless.com/hc/en-us/articles/35976169550615-how-to-connect-rak-gateway-to-aws-iot-core-using-basics-station-cups); [TTN CUPS](https://learn.rakwireless.com/hc/en-us/articles/34004729226775-how-to-connect-rak-gateways-to-ttn-v3-using-basics-station-cups); [Actility CUPS](https://learn.rakwireless.com/hc/en-us/articles/33758568645399-how-to-connect-rak-gateways-to-actility-via-basics-station-cups); [16-channel Basics Station](https://learn.rakwireless.com/hc/en-us/articles/35798804070423-16-Channel-Support-in-Basics-Station-Mode).

### Application integrations: MQTT, HTTP(S), AWS, ThingsBoard, Datacake

Built-in LNS Integration Interface is application-level decoded telemetry, unlike the gateway-level MQTT bridge. In LoRa > Configuration > Integration Interface > Generic MQTT set authorized broker address/port, v3.1/3.1.1, client ID, credentials, keepalive (10 s default) and TLS trust/certificates. Copy actual Join, Uplink, Downlink, Downlink ACK and Status topics; exact schema depends on firmware. Subscribe with approved lab client and permissions; trigger known sensor uplink and validate EUI/FPort/decoded fields. Example:

```bash
mosquitto_sub -h YOUR_BROKER -p 8883 --cafile YOUR_CA.pem -t 'YOUR_UPLINK_TOPIC' -v
```

Use unique gateway/broker credentials, restrict topics. For downlink follow exact schema and test noncritical action; Class A receives after uplink. [Generic MQTT](https://learn.rakwireless.com/hc/en-us/articles/35956743083543-configure-generic-mqtt-integration-with-built-in-network-server).

**HTTP(S):** configure Integration Interface and your authorized HTTPS webhook/REST endpoint, authentication and trust. Trigger sensor uplink, confirm correct payload, response and server logs; handle duplicate/replayed cached messages. [HTTP/HTTPS](https://learn.rakwireless.com/hc/en-us/articles/35981008302231-HTTP-HTTPS-Integration-to-Forward-LoRaWAN-Data-to-the-Cloud).

| Platform                                                                                                                             | Setup and verification                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| [AWS IoT Core](https://learn.rakwireless.com/hc/en-us/articles/26475924574103-how-to-implement-aws-integration-for-wisgate-edge-v2)  | Configure endpoint, certificates and authorized policy; monitor test message/charges |
| [ThingsBoard](https://learn.rakwireless.com/hc/en-us/articles/34169323076887-how-to-integrate-rak-gateway-with-thingsboard-via-mqtt) | Register device, route MQTT/HTTP with credentials, map fields to dashboard           |
| [Datacake](https://learn.rakwireless.com/hc/en-us/articles/35980629666711-how-to-integrate-rak-gateway-into-datacake-via-mqtt)       | Registered device and MQTT integration, map payload fields; verify visualization     |
| Custom application                                                                                                                   | Authenticated MQTT/HTTPS ingestion, timestamps, schema validation and idempotency    |

### Monitoring, statistics and commissioning measurements

Dashboard > Overview: model, EUI, firmware, uptime, CPU/RAM, WAN, SD health, GPS satellites and signal. Investigate SD faults before relying on packet buffering; keep factory card installed. GPS lock matters for precise timing, not merely a displayed location. Dashboard > LoRa Statistics: uplink/downlink counts, active devices, channels, RSSI and SNR. Test repeated packet delivery along a safe site survey with antenna, EIRP, radio settings, obstructions and received/sent count recorded.

* [Dashboard manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/dashboard/); [SD health](https://learn.rakwireless.com/hc/en-us/articles/35981427916439-sd-card-health-check-monitoring-automatic-status-detection-and-alerts); [GPS status](https://learn.rakwireless.com/hc/en-us/articles/35957329679639-check-gps-status-and-signal-quality-on-rak-lorawan-gateways).

### Diagnostics and system management

Diagnostics > System Log: turn on Auto Refresh; export logs using Web UI/file download or authorized remote collection. Diagnostics > Network Utilities: Ping tests permitted host reachability (ICMP may be blocked); Trace checks routing; Nslookup checks DNS. For TLS confirm time/NTP, CA, cluster and credentials. [Access system logs](https://learn.rakwireless.com/hc/en-us/articles/33980454019607-how-to-access-system-logs-on-rak-lorawan-gateways); [Diagnostics manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/diagnostics/).

Settings > Firmware: first export encrypted backup; note versions, extension compatibility, release notes and downtime. Obtain [official firmware ZIP](https://downloads.rakwireless.com/LoRa/WisGateOS2/WisGateOS2_Latest_Firmware.zip), select exact compatible image, upload using [Firmware manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/firmware/), maintain power while updating. After reboot verify firmware, WAN, region, LNS, uplink and extensions. Do not substitute original RAK7289 firmware.

Settings > General: configure device name, log rotation/retention, external syslog, NTP and reboot. Settings > Backup and Restore: create encrypted password-protected backup and archive securely; plain backups may contain secrets. Test restoration on compatible hardware in maintenance window. Reset erases configuration. File Browser retrieves SD/log/extension files; do not delete necessary files. [Log management](https://learn.rakwireless.com/hc/en-us/articles/35902274073495-how-to-configure-automatic-log-management-on-rak-lorawan-gateways); [External log server](https://learn.rakwireless.com/hc/en-us/articles/33981994100375-how-to-configure-an-external-log-server-for-rak-gateways); [Encrypted/plain backups](https://learn.rakwireless.com/hc/en-us/articles/35955621898647-how-to-safeguard-your-gateway-with-encrypted-and-plain-backup-options-in-wisgateos-2).

### WisDM fleet management and extensions

Enable Settings > WisDM > Allow WisDM Integration, register exact gateway in [WisDM](https://wisdm.rakwireless.com/) using [WisDM documentation](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisdm/quickstart/). Confirm EUI, ownership and online status; configure roles, groups, batch provisioning and monitoring. FOTA enables remote updates and disables manual Web UI firmware upgrade. Pilot updates before fleet rollout; verify network and radio after each update.

Extensions menu supports WireGuard/OpenVPN, Wi-Fi reboot, port management and packet storage. Check firmware/extension compatibility and use [extension guide](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/overview/). Back up, install only required extensions and test after reboot. Security baseline: unique admin password, secure/disable AP, restrict admin to management network/VPN, TLS, unique gateway and device credentials, protected backups, current firmware, logs and physically secured ports.

### Troubleshooting and deployment acceptance

| Symptom                   | Action / acceptance                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| No PWR                    | Check single input, rated PoE or regulated 12 V; confirm PWR and UI                            |
| No local UI               | Match AP suffix, link-local IP or router lease; confirm authenticated access                   |
| ETH down                  | Inspect gland/cable and interface mode; check link and valid IP                                |
| LTE searching             | CV2 variant, SIM, PIN/APN, operator bands; confirm data path                                   |
| Failover unavailable      | Backup priority, tracking targets and routing; disconnect data path only; confirm fresh uplink |
| Server offline            | EUI, regional plan, server/protocol, DNS/ports, clock, TLS tokens; confirm LNS connected       |
| No end-device join        | Match antennas/region/sub-band, device keys and MAC version; verify actual join                |
| Missing buffered messages | Check Auto Data Recovery, storage, retransmission and duplicates; document loss                |
| Missing 16 channels       | Dual hardware, antennas, LNS plan, topic region; test all intended channels                    |
| GPS no lock               | Check satellite visibility; static coordinates only for actual fixed site                      |
| MQTT no telemetry         | Check integration vs forwarder, topic/ACL/TLS/decoder; verify known event                      |
| Local firmware disabled   | Check WisDM FOTA and user permissions                                                          |
| Password lost             | Manufacturer factory reset erases config; prepare backup and reprovision                       |
| Damp connector            | Deenergize if unsafe; qualified inspection/repair; confirm seal integrity                      |

Before handover record exact model, channel count, EUI, version, region, antenna/cable, location, WAN failover, secured AP/admin, verification of protective grounding/seals, LNS status, known join/uplink, safe downlink when applicable, GPS/SD and encrypted configuration backup.

### Downloads and official source coverage

| Official chapter / download                                                                                                 | Coverage                                                                  |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Overview](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/overview/)                                     | Generation and features                                                   |
| [Unboxing and installation](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/installation-guide/)          | Mounting, grounding, antennas, power                                      |
| [Quick Start](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/quickstart/)                                | Wi-Fi/Ethernet access, WAN                                                |
| [Network and Connectivity](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/network-interface-management/) | WAN/LAN/failover                                                          |
| [LoRaWAN configuration](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/lorawan-configuration/)           | All modes and optional features                                           |
| [Performance/statistics](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/gateway-status/)                 | SD/GPS/radio                                                              |
| [Diagnostics](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/diagnostics/)                               | Logs/utilities                                                            |
| [System management](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/system-settings/)                     | Firmware, backups                                                         |
| [WisDM](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/remote-management/)                               | Remote provisioning/FOTA                                                  |
| [Extensions](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/extensions/)                                 | Optional functions                                                        |
| [Application integrations](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/integration-guide/)            | MQTT/HTTP/cloud                                                           |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7289v2/datasheet/)                                   | Hardware, RF, power, software, ordering, environmental test/certification |
| [WisGateOS 2 firmware ZIP](https://downloads.rakwireless.com/LoRa/WisGateOS2/WisGateOS2_Latest_Firmware.zip)                | Select matching image                                                     |
| [RAK download centre](https://downloads.rakwireless.com/)                                                                   | Certification and environmental reliability files                         |
| [RAK support forum](https://forum.rakwireless.com/)                                                                         | Technical support community                                               |

The specialist integration guides and complete WisGateOS 2 manuals are linked in their corresponding sections above.

### Frequently asked questions

**LTE model?** RAK7289CV2 supports LTE; non-C RAK7289V2 does not. **16-channel by software?** No, it requires two SX1303 cards and two active ports. **Can it run offline?** Built-in LNS processes local network traffic; cloud/server modes require corresponding backhaul. **Direct solar?** No, only regulated 12 V or approved Battery Plus; one supply at a time. **Long fiberglass antenna?** Independently mount and connect by appropriate coax. **Separate LNS?** Not needed for local mode; required for packet forwarder/Basics Station.

### Source review and verification

Reviewed 23 December 2026 against all twelve manufacturer model-specific chapters and linked WisGateOS 2 manual/RAK integration instructions. Technical and field-installation figures are included with attribution, and detailed manufacturer screenshots and full configuration guides linked by topic. The published firmware bundle and other binary certification files are manufacturer destinations, not independently extracted here. Hardware, live network-server, electrical inspection and field testing were **not performed**; do not interpret these engineering acceptance procedures as a completed test or certification. Verify regional regulations, firmware and model options on deployment.
