---
description: >-
  Engineering and deployment guide for the RAK7266 and RAK7266S WisGate Soho
  Lite indoor LoRaWAN gateways: official specifications, LTE and non-LTE variant
  selection, interfaces, antenna and SIM placeme
keywords:
  - RAK7266
  - RAK7266S
  - WisGate Soho Lite
  - RAK7266 LoRaWAN gateway
  - RAK7266S non-LTE gateway
  - indoor LoRaWAN gateway
  - RAK 8 channel gateway
  - RAK7266 datasheet
  - RAK7266 quick start
  - RAK7266 LTE Cat 1
  - WisGateOS 2 gateway
  - LoRaWAN gateway setup
  - RAK7266 specifications
  - RAK7266 antenna
  - RAK7266 power supply
  - LoRaWAN indoor gateway
  - RAK7266 troubleshooting
---

# RAK7266 and RAK7266S WisGate Soho Lite: Specs, LTE, Setup and Deployment

{% hint style="info" %}
**Exact models and source cautions:** This guide covers the **RAK7266 WisGate Soho Lite**, which includes a built-in **LTE Cat 1** modem, and the **RAK7266S WisGate Soho Lite**, the non-LTE version. The RAK7266 is offered with internal LTE antennas or with external LTE-antenna connections; RAKwireless states that the internal hardware and schematic are the same, and only the antenna connection method changes. The reviewed datasheet's package illustration is based on the external-LTE model, and it labels the secondary cellular connector **AUX / Reserve**, while the installation guide instructs the installer to attach the LTE antenna to **MAIN**. Confirm the exact port labels, bundle contents and modem variant before ordering or connecting antennas. RAKwireless does not publish the included power adapter's current rating, DC-plug dimensions or polarity in the reviewed RAK7266 pages, so those physical details must be verified with the seller rather than assumed.
{% endhint %}

### What the RAK7266 and RAK7266S are — and what they are not

The RAK7266 and RAK7266S WisGate Soho Lite are compact **indoor, eight-channel LoRaWAN gateways** in the RAK Soho Series. They run **WisGateOS 2**, an OpenWrt-based operating system, and provide a 100 Mbps Ethernet port plus a 2.4 GHz Wi-Fi radio. Their principal difference is the backhaul: a RAK7266 has an integrated LTE Cat 1 modem and can use Wi-Fi, Ethernet and cellular connectivity, whereas a RAK7266S has no cellular modem and relies on Wi-Fi or Ethernet. Both models still expose a NanoSIM slot, but the slot functions only on the LTE-enabled RAK7266.

The gateway is a network element, not a sensor, data logger or complete LoRaWAN application server by itself. In **Built-in Network Server** mode it can manage a modest local LoRaWAN network and applications directly. In **Packet Forwarder** or **Basics Station** mode it forwards radio packets to an external network server such as The Things Network, ChirpStack, AWS IoT Core for LoRaWAN, Actility ThingPark or another compatible platform. It does not include a battery, GPS, weatherproof enclosure, surge protector or cellular data plan. Its IP30 plastic enclosure is intended for protected indoor locations.

| Requirement         | RAK7266                                                                | RAK7266S                          | Practical consequence                                      |
| ------------------- | ---------------------------------------------------------------------- | --------------------------------- | ---------------------------------------------------------- |
| Cellular backhaul   | Built-in LTE Cat 1                                                     | Not included                      | Choose RAK7266 for cellular or cellular-failover sites     |
| Antenna arrangement | Internal LTE or external LTE connector, depending on order code        | No LTE antenna                    | Confirm the label and selected variant before installation |
| LoRa radio          | Eight channels, SX1302 by default; SX1303 version available on request | Same SX1302/SX1303 ordering basis | Confirm the concentrator card fitted to the delivered unit |
| Ethernet            | 10/100 Mbps, no PoE                                                    | 10/100 Mbps, no PoE               | Provide a separate 12 V DC supply; PoE is not supported    |
| Wi-Fi               | 2.4 GHz 802.11b/g/n, access point enabled by default                   | Same                              | Initial setup can be performed through the open AP         |
| Enclosure           | IP30 PC+ABS, indoor use                                                | Same                              | Do not treat as weatherproof for exposed outdoor mounting  |
| LoRaWAN work modes  | Built-in Network Server, Packet Forwarder, Basics Station              | Same                              | Select the mode that matches the network ownership model   |

### Indoor gateway selection guide

| Decision                  | Select this option when                                                                                               | Check before purchase                                                     |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| RAK7266 with internal LTE | The gateway sits in a cabinet or ceiling void where cellular signal is adequate and external pigtails are undesirable | Signal level inside the enclosure, modem region and carrier certification |
| RAK7266 with external LTE | The room or metal cabinet attenuates cellular signal and an external antenna is required                              | Exact connector labels, antenna gain, cable loss and regional LTE bands   |
| RAK7266S                  | Reliable Wi-Fi or Ethernet is available and cellular failover is unnecessary                                          | That the lower-cost non-LTE model is acceptable for the site              |
| Built-in Network Server   | The site must operate locally, with a small number of devices and no external LNS dependency                          | Device count, application features, backup and security requirements      |
| Packet Forwarder          | An existing LNS such as TTN or ChirpStack will manage devices                                                         | LNS protocol, gateway EUI, regional channel plan and server address       |
| Basics Station            | The LNS supports secure WebSocket, certificates and optional CUPS provisioning                                        | LNS/CUPS endpoint, trust chain, certificate expiry and clock accuracy     |
| Wi-Fi backhaul            | Cable routing is difficult and a controlled enterprise WLAN is available                                              | Coverage, channel congestion, roaming and security policy                 |
| Ethernet backhaul         | Stable wired connectivity is available                                                                                | 100 Mbps port capability, cable route and switch port protection          |
| LTE backhaul or failover  | Primary wired/Wi-Fi service is unreliable or absent                                                                   | SIM data plan, APN, antenna location and regional modem variant           |

### Official hardware and radio specifications

The following values are from the official RAK7266/RAK7266S datasheet. Where a specification is mode-dependent or was not published, that limitation is stated rather than inferred.

| Parameter                 | Official value                                                           | Deployment note                                                                     |
| ------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Models                    | RAK7266 (LTE) and RAK7266S (non-LTE)                                     | Match the printed label and invoice to the intended variant                         |
| Processor and memory      | MT7628, 128 MB DDR2 RAM                                                  | Embedded gateway processor; not a general-purpose server                            |
| LoRa concentrator         | SX1302 Mini PCIe by default; SX1303 available on request                 | Confirm the fitted card, especially for fine-timestamp use cases                    |
| LoRa channels             | 8                                                                        | Capacity is shared across spreading factors and channels                            |
| LoRa bands                | EU868, IN865, RU864, US915, AU915, KR920, AS923-1/2/3/4, EU433 and CN470 | Regional firmware and antenna must match the deployment country                     |
| LoRa transmit power       | 27 dBm maximum                                                           | Conducted power may be limited by regional rules and country code                   |
| LoRa receiver sensitivity | −139 dBm minimum                                                         | Datasheet minimum; real performance depends on SF, bandwidth and interference       |
| LoRa antenna              | External, RP-SMA connector                                               | Antenna gain is not specified in the gateway datasheet                              |
| Wi-Fi                     | 2.4 GHz IEEE 802.11b/g/n, channels 1–13, 2.4–2.4835 GHz                  | Integrated PCB antenna                                                              |
| Wi-Fi transmit power      | Up to 19 dBm per chain for 802.11b; lower for faster rates               | Maximum may vary by local regulation                                                |
| Cellular                  | LTE Cat 1; NanoSIM 12 × 9 × 0.67 mm                                      | RAK7266 only                                                                        |
| Cellular modules          | Quectel EG915U-EU, EG915U-LA or EG915Q-NA, depending on region           | Confirm exact module and supported bands before ordering a SIM                      |
| Ethernet                  | 10/100 Mbps Base-T, no PoE                                               | RJ-45 wired LAN/WAN use                                                             |
| Power input               | 12 V DC                                                                  | Adapter current rating, polarity and plug size are not stated in the reviewed pages |
| Ingress protection        | IP30                                                                     | Protected indoor installation only                                                  |
| Enclosure                 | PC+ABS plastic                                                           | Do not drill additional holes that compromise dust protection                       |
| Dimensions                | 166 × 127.5 × 36 mm, gateway only                                        | Excludes antenna and mounting bracket                                               |
| Weight                    | 0.3 kg                                                                   | Gateway only; packaging and accessories add weight                                  |
| Operating temperature     | −10 to +55 °C                                                            | Verify the actual room or cabinet thermal rise                                      |
| Storage temperature       | −10 to +65 °C                                                            | Observe before cold-weather transport or storage                                    |
| Humidity                  | 0–95% RH, non-condensing                                                 | Prevent condensation inside cabinets and cold surfaces                              |
| Mounting                  | Desktop, wall, ceiling or 14/16/24 mm rail with included bracket         | Check rail width and screw fixing before site work                                  |

| Interface or indicator | Official description                                                             | What the installer should check                                                     |
| ---------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| DC 12 V                | Power input                                                                      | Confirm voltage, polarity and plug dimensions with the seller before applying power |
| ETH                    | 10/100 Mbps Ethernet                                                             | Use a protected indoor cable path and verify link negotiation                       |
| Console                | USB Type-C for debugging and maintenance                                         | Not required for routine Web UI commissioning; reserve for service work             |
| Reset                  | Short press reboots; hold at least 5 seconds for factory reset                   | Factory reset erases configuration; record the configuration first                  |
| NanoSIM                | Present on all models, functional only on LTE versions                           | Use a full-size NanoSIM, not an adapter that can jam the slot                       |
| TF card                | Pre-installed 16 GB or 32 GB microSD, capacity varies by batch                   | Do not eject it; it stores logs and uplink frame buffering                          |
| LoRa                   | RP-SMA antenna connector                                                         | Fit a regional LoRa antenna before powering the radio                               |
| LTE MAIN               | External LTE antenna connector on applicable models                              | Attach the correct regional LTE antenna; verify the label                           |
| LTE AUX                | Described as reserve in the reviewed datasheet                                   | Do not assume it is an active diversity port without written confirmation           |
| PWR LED                | On when powered                                                                  | Confirms supply presence                                                            |
| LoRa LED               | On when active; flashing during transmit/receive                                 | A permanently off LED warrants a radio/log check                                    |
| WLAN LED               | On when AP or STA is active; flashing on traffic                                 | Off can indicate Wi-Fi intentionally disabled                                       |
| LTE LED                | Search, registered-idle and data-traffic blink patterns on RAK7266               | Not functional on RAK7266S                                                          |
| ETH LED                | On for link, flashing for traffic                                                | Off indicates cable, switch or port problem                                         |
| Breathing LED          | Green slow blink booting; blue slow blink normal online; red fast blink abnormal | Red may mean WAN offline or gateway-process failure                                 |

![RAK7266 WisGate Soho Lite indoor gateway](https://images.docs.rakwireless.com/wisgate/rak7266/rak7266.png)

_RAK7266 WisGate Soho Lite enclosure and connector layout. The external-antenna version is shown; the RAK7266S and internal-LTE variants do not have the same cellular connector arrangement. Source: RAKwireless RAK7266 datasheet._

![RAK7266 external LTE interface layout](https://images.docs.rakwireless.com/wisgate/rak7266/datasheet/interfaces1.png)

_Interface diagram for the RAK7266 with external LTE antenna connectors, including the RP-SMA LoRa port and cellular connector. Confirm whether a second cellular port is active, reserve-only or absent on the delivered unit. Source: RAKwireless RAK7266 datasheet._

![RAK7266 internal block diagram](https://images.docs.rakwireless.com/wisgate/rak7266/datasheet/block-diagram1.png)

_RAK7266 hardware block diagram. RAKwireless states that internal-antenna and external-antenna LTE variants use the same core hardware design and differ in antenna connection. Source: RAKwireless RAK7266 datasheet._

### Variant and claim validation

| Item                         | Official evidence                                                          | Conflict or limitation                                                                    | Action                                                              |
| ---------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| RAK7266 versus RAK7266S      | Datasheet and overview distinguish LTE and non-LTE models                  | Retail listings sometimes shorten both to “RAK7266”                                       | Require the full order code and LTE status on the invoice           |
| Internal versus external LTE | Same cellular hardware, different antenna connection                       | Enclosure ports and included LTE antenna differ                                           | Confirm external antenna presence and port labels on delivery       |
| Cellular diversity port      | Datasheet labels AUX as reserve                                            | Some high-level descriptions refer to MAIN/AUX connectors                                 | Use MAIN and obtain written confirmation before using AUX           |
| Included antenna             | LoRa antenna is listed; LTE antenna is listed only for external-LTE models | Package image is based on the external-LTE model                                          | Count accessories against the exact bundle, not the generic image   |
| Power adapter                | 12 V DC is documented                                                      | Current rating, connector dimensions and polarity are not published on the reviewed pages | Ask the seller for the adapter label and connector specification    |
| Memory card                  | 16 GB or 32 GB pre-installed                                               | Capacity may vary by production batch                                                     | Check the installed card through the UI or label; do not remove it  |
| Local storage purpose        | Logs and uplink frame buffering                                            | Not a user application filesystem guarantee                                               | Back up configuration and treat the card as a replaceable wear item |
| LTE bands                    | Module-dependent EG915U-EU, EG915U-LA or EG915Q-NA                         | A gateway may support different bands from the SIM's roaming profile                      | Match module region, carrier approval and SIM plan                  |
| PoE                          | Not supported; 100 Mbps Ethernet only                                      | Some similar RAK gateways support PoE                                                     | Plan a separate 12 V DC feed; do not inject PoE into this model     |

### Package contents and required extras

The official installation guide's package list is explicitly based on the **RAK7266 with an external LTE antenna**. Actual contents vary with the model and bundle. For that pictured configuration the list is:

* One RAK7266/RAK7266S gateway.
* One LoRa antenna.
* One LTE antenna, only with RAK7266 models that have external LTE antenna connections.
* One power supply.
* One mounting bracket.
* Fasteners or screw kit only if included in the specific bundle; confirm the carton label.

The following items are not established by the generic package list and must be checked or supplied separately: an Ethernet cable, a NanoSIM card, a suitable router or switch, a regional LTE antenna for any internal-LTE model used in a weak-signal cabinet, power protection, a wall/rail fixing kit appropriate to the building material, and a configuration computer. The internal-LTE model has no external LTE antenna in the described package because the antenna is inside the enclosure. The RAK7266S has no cellular antenna requirement.

Before installation, photograph the carton label, gateway label, power-adapter label, Ethernet MAC address, serial number, module marking and LTE port labels. Record the last bytes of the Wi-Fi MAC because they determine the default SSID and are used in the Ethernet link-local addressing example. Keep the packing list with the commissioning record so that a later warranty or band mismatch question can be resolved from evidence.

### Backhaul, network and LoRaWAN architecture

WisGateOS 2 can enable multiple WAN interfaces at the same time. Ethernet, Wi-Fi client and cellular interfaces can be given a priority order; the gateway uses the highest-priority available link and can fail over to a backup. Auto Failover can monitor the active connection by reachability tests and return to the preferred link when it recovers. This is useful for a retail back room or branch office where Ethernet is preferred, Wi-Fi is a secondary path and LTE is the last-resort circuit. The failover feature must be configured and tested deliberately; merely inserting a SIM does not prove that the gateway will use it when Ethernet fails.

| Work mode               | Where packets are processed                                     | Best fit                                                             | Important check                                                       |
| ----------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Built-in Network Server | On the gateway                                                  | Small standalone installation, local proof of concept, isolated site | Application, device registration, region, backup and security         |
| Packet Forwarder        | External LoRaWAN network server                                 | TTN, ChirpStack, Loriot, private LNS                                 | Gateway EUI, server address/port, protocol, channel plan and firewall |
| Basics Station          | External LNS over secure WebSocket, with LNS, CUPS or CUPS-BOOT | Cloud-managed fleets needing certificates or remote provisioning     | Certificate/trust chain, server URI, time sync and CUPS configuration |

In Packet Forwarder mode, the reviewed page lists Semtech UDP forwarding to TTN v3, ChirpStack v3/v4 and Loriot, plus an MQTT bridge for a Built-in-LNS extender architecture and ChirpStack v3/v4 MQTT options. It also documents optional local features such as packet filtering, private channel selection, auto data recovery during an LNS outage, secondary LNS forwarding, country-code enforcement and a static “fake GPS” location for gateways without a usable GPS fix. These options are useful, but each one changes the failure mode: a packet filter can silently reject an unlisted device, an incorrect country code can restrict channels or power, and a secondary LNS can create confusing duplicate traffic if the primary is also active.

In Built-in Network Server mode the workflow is: choose the LoRa work mode, select the correct country/region, create an application, add end devices and, if needed, enable integrations such as MQTT, AWS IoT Core, HTTP/HTTPS, auto-add or batch device import. The gateway can also act as the central node in a multi-gateway architecture when extender gateways connect through the gateway-backend MQTT mechanism. For a serious production deployment, document which node owns device keys, how uplinks are decoded and how configuration backups are protected.

### Installation and commissioning

#### Step 1 — Unbox and record identity

Open the carton in a clean indoor area. Compare the label with the invoice: confirm RAK7266 versus RAK7266S, LTE internal versus external, regional LoRa variant, modem region and power-adapter markings. Inspect the enclosure for cracks, the antenna connectors for bent centre pins, and the mounting bracket for missing fasteners. Record the serial number, LoRa gateway EUI, Wi-Fi MAC and Ethernet MAC. Do not remove the pre-installed microSD card; RAKwireless warns that it stores logs and uplink frame buffering needed by the gateway.

#### Step 2 — Confirm the power and antenna interface

Read the adapter label and the gateway's DC input marking. The official pages specify 12 V DC but do not state the adapter's current rating, plug dimensions or polarity. If the adapter and gateway came as a matched RAK bundle, use the supplied adapter; if substituting a supply, obtain the exact connector and polarity specification from the seller or RAK support before connecting. Verify that the LoRa antenna is the correct regional band. For an external-LTE RAK7266, attach the LTE antenna to the port labelled MAIN, using the antenna appropriate for the installed EG915 module. Do not connect an antenna to an unverified AUX/reserve port as though it were a second active radio without written confirmation.

#### Step 3 — Fit the SIM only as the installed version permits

Use a NanoSIM of 12 × 9 × 0.67 mm. RAKwireless states that SIM hot-swapping is supported only on WisGateOS 2.3.1 or later; on earlier firmware, power the gateway off before inserting or removing the SIM. Insert the SIM fully into the rear slot in the orientation marked on the enclosure. If the slot feels blocked, do not force it; a micro-SIM adapter can damage the contacts. A valid SIM must be activated for data and may require an APN, username, password or PIN supplied by the operator. RAK7266S owners can leave the slot empty; it is not functional on the non-LTE model.

#### Step 4 — Choose and attach the mounting bracket

The bracket supports desktop placement, wall mounting, ceiling mounting and rail widths of 14 mm, 16 mm and 24 mm. For wall mounting, the official guide uses a 5 mm drill and three holes with expansion plugs and screws. For ceiling mounting, verify that the ceiling can carry the gateway and select fasteners appropriate to the ceiling material. For T-shaped keel or rail mounting, remove the mounting clip, engage one side of the rail, then slide the clip across the other side until it locks. Do not drill into the gateway enclosure.

#### Step 5 — Mount the gateway and manage cables

Seat the gateway's lower hanging hole on the bracket's locking plate, move it toward the bracket until the plate engages, and pull gently to confirm retention. Leave service loop and strain relief on the Ethernet, power and antenna cables. Keep the gateway away from water pipes, condensation points, strong heat sources, large motors and power converters. In a metal cabinet, place the antenna or unit so that the LoRa antenna is not buried behind metallic panels; if the unit is external-LTE, route the cellular antenna to a location with a measured signal.

#### Step 6 — Power on and confirm physical status

Connect the 12 V DC supply only after the LoRa antenna and any required LTE antenna are fitted. Watch the PWR LED and breathing LED: green slow blink indicates booting; blue slow blink indicates normal operation with WAN online and the gateway process running; red fast blink indicates abnormal WAN or process status. Do not assume a red breathing LED means a dead radio; it may simply mean that the WAN path is not yet configured. Check the Ethernet link LED if a cable is connected.

#### Step 7 — Join the default Wi-Fi access point

The default AP SSID is `RAK7266_XXXX` for the LTE model or `RAK7266S_XXXX` for the non-LTE model, where `XXXX` is the last two bytes of the Wi-Fi MAC address. The AP is open by default. Connect a laptop, open a browser and browse to `http://192.168.230.1`. The first-login page requires a new password of at least 12 characters containing a special character, a number and a standard Latin letter. Accept the licence agreement and set the password. The default username is `root`. Save the password securely: if it is lost, the documented recovery path is a factory reset, which erases the configuration. After commissioning, disable the open AP or secure it with a strong password.

#### Step 8 — Set identity, time and regional compliance

In the Web UI, set a meaningful device name and verify the firmware version, time synchronization and LoRa gateway EUI. Select the correct country and frequency band. Country selection affects permitted channels, sub-bands and transmit power; do not leave a gateway set to a different region merely because it is convenient. Confirm that the configured region matches the antenna and the end devices. If the installation is in a regulated environment, keep a screenshot of the country, band, power and channel settings with the commissioning record.

#### Step 9 — Configure wired, Wi-Fi or cellular WAN

For Ethernet, connect the ETH port to a switch or router and let the network's DHCP server issue an address. For Wi-Fi client operation, go to **Network > WAN > Wi-Fi**, enable the interface, scan for the ESSID or enter it manually, select the correct encryption mode and enter the key. Save and confirm that a DHCP address is received. For LTE, go to **Network > WAN > Cellular**, verify that the SIM is registered and, where required, enter the APN, username, password and PIN. Confirm that the LTE LED reaches the registered-idle pattern and that the WAN page shows a usable address. Do not expose the management UI directly to the public Internet; use a VPN, firewall rules or WisDM as appropriate.

#### Step 10 — Set up multi-WAN and failover

Assign a priority order that reflects cost, performance and reliability. A typical order is Ethernet, Wi-Fi client, then LTE. Enable failover tracking and choose a reachability target that is allowed by the network policy. Perform a controlled test: disconnect the primary link, confirm that the backup comes up, then reconnect the primary and confirm that traffic returns. Check that the gateway's DNS and NTP remain correct after the transition. Do not use a public test target if the site's firewall forbids it; choose a documented internal endpoint.

#### Step 11 — Select the LoRaWAN work mode

For a local network, select **Built-in Network Server**, choose the region, create an application, add devices and test a join. For an external network server, select **Packet Forwarder** or **Basics Station**, enter the server address/port or WebSocket URI, and provide the gateway EUI and any certificates required by the server. In packet-forwarder mode, configure the same regional channel plan and sub-band on both gateway and LNS. In Basics Station mode, verify the clock, trust chain, certificate expiry and CUPS/LNS URI. Use the smallest set of enabled features necessary for the first test, then add packet filtering or secondary forwarding only after the basic path is stable.

#### Step 12 — Verify and document

Record the final management address, WAN priority, cellular APN (without the password), LoRa work mode, server identity, region, transmit power, enabled channels, firmware version, SD-card health and a screenshot of gateway status. Verify that the antenna port used, the SIM carrier, the Ethernet switch port and the mounting position are all recorded. If the gateway is handed over to another team, include the password-recovery consequence and the physical location of the reset control.

### Worked engineering examples

These calculations are planning examples, not measurements of a delivered RAK7266. Every assumption is stated so that the result can be replaced with site data.

#### Worked example 1 — 12 V DC power budget

The official input is 12 V DC, but the reviewed pages do not publish a typical or maximum current. Suppose a chosen supply is rated 12 V, 2 A. Its theoretical maximum output is `12 V × 2 A = 24 W`. If the design reserves 20% for adapter tolerance, thermal derating and future load, the planning envelope is `24 W × 0.80 = 19.2 W`. This is a supply-capacity calculation, not a claim that the gateway consumes 24 W. For a first estimate, suppose site measurements later show 4 W average consumption: the average current is `4 W ÷ 12 V = 0.33 A`, leaving substantial nominal headroom in a 2 A adapter. Measure actual input current during boot, LTE transmission, Wi-Fi traffic and LoRa transmission before finalising a battery-backed design. A supply that is merely “12 V” but cannot deliver the startup current may cause reboot loops even if its steady-state rating appears adequate.

#### Worked example 2 — theoretical EIRP with an external antenna

The gateway's maximum conducted LoRa transmit power is 27 dBm. Suppose a compliant site antenna has 3 dBi gain and the short jumper has 1 dB loss. EIRP is `27 dBm + 3 dBi − 1 dB = 29 dBm`. Converting to power: `10^(29/10) mW ≈ 794 mW`. If a 5.8 dBi antenna is used with the same 1 dB loss, EIRP becomes `31.8 dBm`, or about `1.51 W`. Both are arithmetic examples only; local EIRP limits, duty-cycle rules and antenna gain must be checked. Higher gain is not automatically better because it narrows vertical coverage and can make the deployment non-compliant.

#### Worked example 3 — free-space path loss and sensitivity margin

At 868 MHz, the free-space path loss at 1 km is approximately `32.45 + 20 log10(868) + 20 log10(1) ≈ 91.2 dB`. At 3 km it is `91.2 + 20 log10(3) ≈ 100.7 dB`. With 29 dBm EIRP, a receiver sensitivity of −139 dBm and a hypothetical 0 dBi receiving antenna, the theoretical maximum path loss before the receiver limit is `29 − (−139) = 168 dB`. The ideal free-space margin at 1 km would therefore be about `168 − 91.2 = 76.8 dB`, and at 3 km about `67.3 dB`. That huge nominal number is not a prediction of building penetration: walls, floors, rain, interference, antenna orientation, body loss and fading consume the margin. Use it only to compare antenna/cable changes and then test at real locations.

#### Worked example 4 — Ethernet link-local address from the MAC

RAKwireless gives the example where the last four bits of the MAC lead to gateway address `169.254.15.1`. If the last four bits are `0F:01`, the documented example gateway address is `169.254.15.1`, and a directly connected PC can be set to `169.254.15.100` with the same subnet mask. Do not copy this address to another gateway. Read the actual label, calculate or obtain the gateway address from the documented RAK method, and confirm that no other device on the direct link uses the same address. Restore the PC to DHCP after commissioning.

#### Worked example 5 — LTE data planning

Suppose a site sends 5,000 gateway uplinks per day and the JSON packet plus transport overhead averages 200 bytes. That is `5,000 × 200 × 30 = 30,000,000 bytes` per 30-day month, or about 30 MB of raw traffic. Add TLS, acknowledgements, retries, management polling and firmware updates. A conservative planning allowance of 100–250 MB per month may be appropriate for a small site, but the actual figure depends on packet rate, payload size, protocol, polling and carrier billing. Monitor the first month before choosing a SIM plan; an “unlimited” consumer SIM may be unsuitable for a fixed industrial deployment because of fair-use limits, NAT or carrier restrictions.

### Deployment scenarios

#### Indoor warehouse or workshop

Mount the gateway high enough to clear racks and stock, but not so high that the antenna pattern misses nearby floor-level devices. Use Ethernet for backhaul and keep the LTE model as a failover path if cellular coverage is verified. The IP30 enclosure is suitable for a dry office or protected electrical room, not a wash-down area. Record rack aisle positions and test RSSI/SNR at the furthest aisle and behind the densest metal rack.

#### Retail back office

A RAK7266S can use the store's wired LAN or Wi-Fi and avoid an extra cellular subscription. Place the gateway away from the point-of-sale router, fluorescent ballasts and metal shelving. Keep the management AP disabled after setup and put the gateway on a segregated VLAN with only the required LNS endpoint reachable. If the store has unreliable broadband, use RAK7266 LTE failover and test that a POS outage does not take the LoRaWAN service down.

#### Branch office with LTE primary

Where no fixed line is available, the RAK7266's LTE Cat 1 modem provides backhaul directly. Confirm the installed EG915 module and carrier band support, place the gateway near a window if internal LTE signal is weak, and verify the LTE LED transitions from searching to registered-idle. Set a data budget and monitor monthly consumption, because a gateway left in a retry loop can consume more data than expected.

#### Rail-mounted controller cabinet

The supplied bracket accepts 14, 16 and 24 mm rails. Fit the gateway on a DIN-rail adapter only if the adapter and mechanical support are compatible with the bracket; do not hang the unit from loose wiring. Ensure the cabinet has ventilation because the operating limit is −10 to +55 °C and a sealed cabinet in direct sun can exceed ambient temperature. Keep the LoRa antenna connector accessible and protect the USB-C console port from dust and accidental contact.

#### Local proof of concept with Built-in Network Server

For a demo with a handful of devices, the built-in mode reduces dependencies: use the gateway's Web UI to create an application, register end devices and observe LoRa statistics. Before moving to production, decide whether the gateway or an external LNS will own device keys, application data and firmware updates. Back up the configuration and export a list of device identifiers and application settings; a factory reset without a backup will remove them.

### Acceptance testing and performance baseline

| Test             | Method                                                                   | Pass criterion                                                |
| ---------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------- |
| Mechanical       | Inspect bracket, rail, screws, antenna connector and cable strain relief | Secure, no movement, no connector load and no exposed port    |
| Power            | Confirm 12 V DC marking, adapter label and LED state                     | Correct supply, stable boot, no repeated reboot               |
| Ethernet         | Connect to a switch and check link and DHCP address                      | 100 Mbps link negotiated and management reachable             |
| Wi-Fi AP         | Join the default SSID and browse to `192.168.230.1`                      | Web UI loads; AP is disabled or secured after commissioning   |
| Wi-Fi client     | Configure the site SSID and verify address                               | Internet reachability and management access from the LAN      |
| Cellular         | Insert activated SIM, verify registration and APN                        | Registered-idle LED pattern and usable WAN address            |
| Failover         | Remove the primary WAN, observe backup, restore primary                  | Backup activates and primary returns without manual reset     |
| LoRa region      | Read country, band, channels and TX power                                | Matches the site, antenna and end-device plan                 |
| Uplink           | Send repeated packets from fixed test nodes                              | Stable packet count, RSSI/SNR and no unexplained loss         |
| Downlink         | Trigger a confirmed downlink                                             | Device receives the downlink at the expected spreading factor |
| Diagnostics      | Use ping, trace and nslookup from the gateway                            | Expected DNS and route to the LNS endpoint                    |
| Storage and logs | Check SD-card health, log rotation and NTP                               | Card healthy, clock correct and logs retained as intended     |

Record the test date, firmware version, gateway EUI, WAN order, APN name, antenna type, cable length, node positions, RSSI/SNR and observed packet success. A baseline taken before the gateway is moved or the firmware is updated makes later troubleshooting substantially faster.

### Maintenance and inspection

Keep the firmware current through the official RAKwireless release path. Before upgrading, back up the configuration, record the current version and check the release notes for changes to LoRaWAN modes or regional settings. If WisDM FOTA is enabled, manual Web UI upgrades are disabled by design; choose one management path and document it. Use the system log and SD-card health indicators to catch storage degradation. Configure log rotation so that logs do not fill the card, and forward syslog to a central server only over a trusted network.

Inspect the gateway at least every six months and after any electrical storm, cabinet work or network change. Check for dust blocking ventilation, condensation, loose power plugs, damaged antenna threads, corrosion, a full SD card and a red breathing LED. Test the backup WAN path and the configured failover target. Review the Wi-Fi AP state: the default open AP is convenient for commissioning and should not remain open in a shared building. Keep a spare 12 V adapter of the verified connector type, a known-good Ethernet cable and a replacement antenna labelled for the correct band.

### Troubleshooting

| Symptom                                 | Likely cause                                                                                | Fix                                                                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| No PWR LED                              | Supply absent, wrong plug, reversed polarity on a substituted adapter or failed supply      | Disconnect power, verify the supplied adapter and connector specification, and test with a known-good matched supply; do not guess polarity |
| Breathing LED red                       | WAN offline, gateway process failed or boot problem                                         | Check WAN interface and default route; inspect system logs; reboot; if it persists, capture logs before factory reset                       |
| Cannot see default Wi-Fi AP             | Wi-Fi disabled, AP changed during an earlier setup or gateway already connected by Ethernet | Connect by Ethernet, check the Wi-Fi configuration, or reset with the documented ≥5 second reset while accepting configuration loss         |
| Web UI login fails                      | Wrong username, forgotten first-login password or browser cached credentials                | Use username `root`; try a clean browser session; if the password is lost, factory reset and reconfigure from a backup                      |
| Ethernet link is down                   | Bad cable, switch port disabled or damaged connector                                        | Try a known-good patch lead and switch port; inspect the RJ-45 latch and port for damage                                                    |
| Ethernet is up but no Web UI            | PC is not on the same link-local subnet or gateway address differs from the example         | Read the MAC-based addressing rule, set the PC in the same subnet temporarily, or use Wi-Fi AP mode                                         |
| LTE LED keeps searching                 | SIM not activated, poor coverage, wrong module band or missing APN                          | Check SIM data service, antenna placement, module region and APN; test the SIM in a phone only if the plan permits                          |
| LTE registers but no Internet           | APN authentication, carrier routing, SIM data cap or DNS problem                            | Verify APN username/password/PIN, carrier status, default route and DNS; use gateway ping and nslookup diagnostics                          |
| Wi-Fi client does not obtain an address | Wrong SSID/key, 5 GHz-only AP, weak signal or DHCP problem                                  | Use a 2.4 GHz SSID, re-enter the key, move the gateway for stronger signal and check the site DHCP pool                                     |
| Failover does not switch                | Backup interface disabled, tracking target blocked or priority order wrong                  | Enable the backup WAN, choose an allowed tracking target and repeat the controlled disconnect test                                          |
| LoRa packets absent in LNS              | Wrong work mode, server address/port, gateway EUI, firewall or regional channel plan        | Compare gateway and LNS settings; verify outbound traffic; test with Built-in Network Server to isolate the radio path                      |
| Some devices never join                 | Packet filter whitelist, region mismatch or device keys                                     | Temporarily review filter rules, verify the region and confirm the end-device join configuration; do not disable security permanently       |
| SD-card warning                         | Card wear, corruption or log/backup saturation                                              | Back up configuration and logs, inspect health, and replace the card only with a matching RAK-supported procedure; do not hot-eject it      |
| Random reboots under load               | Undersized or noisy 12 V supply, loose connector or overheating                             | Measure input voltage at boot and under LTE/Wi-Fi load, check supply current, improve ventilation and inspect the connector                 |
| SD-card data missing after a reset      | Factory reset or card removal erased buffered logs/configuration                            | Restore the last verified backup and avoid ejecting the card during operation                                                               |

### Frequently asked questions

**Is the RAK7266S simply a RAK7266 without an antenna?** No. The official distinction is cellular capability: RAK7266 includes an LTE Cat 1 modem, while RAK7266S is the non-LTE model. The NanoSIM slot may physically exist on both, but it is functional only on the LTE version.

**Do I need an external LTE antenna?** Only if the ordered RAK7266 has external antenna connections or the internal-antenna model is installed where cellular signal is too weak. The external-antenna model is intended to let the installer choose a better antenna location. Confirm the exact model and port labels before buying an antenna.

**Can I use the gateway outdoors?** Not as delivered. The enclosure is IP30 plastic and the operating temperature is −10 to +55 °C. An outdoor cabinet or weatherproof enclosure with thermal management and surge protection would be required, and the resulting installation must be reviewed for antenna, grounding and access safety.

**Does the Ethernet port provide PoE?** No. The datasheet specifies a 100 Mbps Ethernet port and separately specifies 12 V DC power, with no PoE feature. Use a separate 12 V supply and do not connect a PoE injector to the ETH port.

**What is the default IP address and username?** Through the default Wi-Fi AP, browse to `192.168.230.1`. On first login the username is `root` and you must set a new password. The password must be at least 12 characters and include a special character, a number and a Latin letter.

**Why is the Ethernet default address 169.254.x.x?** RAKwireless uses a link-local subnet derived from the last four bits of the MAC address. The documented example maps `0F:01` to `169.254.15.1` and a PC address of `169.254.15.100`. Confirm the actual gateway address before assigning a static PC address.

**Can I use RAK7266S with LTE later?** No. The non-LTE model does not include the cellular modem. A separate cellular router can be connected to its Ethernet port, but that is an external backhaul solution rather than an upgrade of the RAK7266S radio.

**Which LoRaWAN work mode should I choose?** Use Built-in Network Server for a small, self-contained local installation; Packet Forwarder for a conventional external LNS such as TTN or ChirpStack; and Basics Station for an LNS/CUPS deployment requiring secure WebSocket and certificate-based provisioning. The choice determines where device keys and application data live.

**Can the gateway use two WANs at once?** Yes. The reviewed network page describes multiple WAN interfaces with priority and auto-failover. The backup does not replace the primary until the configured tracking and failover logic decides the primary has failed, so test that logic rather than assuming automatic switching.

**How do I recover a forgotten password?** The documented recovery is a factory reset by holding the reset control for at least five seconds. That erases configuration. Back up the gateway before deployment and store the password in an approved credential store.

**Is the included antenna suitable for any region?** No. The gateway supports multiple regional bands, but an antenna must be matched to the installed band and connector. Confirm the regional variant, antenna label and frequency range; do not use an EU antenna on a US915 installation or vice versa.

**Can I install a different microSD card?** The gateway ships with a 16 GB or 32 GB card depending on batch, and RAKwireless warns against ejecting it during installation. Treat replacement as a service procedure, back up first and use a card and formatting method supported by RAKwireless for the installed firmware.

### Downloads and technical documents

| Resource                            | Link                                                                                                                 | Purpose                                                                |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| RAK7266/RAK7266S product overview   | https://docs.rakwireless.com/product-categories/wisgate/rak7266/overview/                                            | Model positioning, features and variant descriptions                   |
| RAK7266/RAK7266S datasheet          | https://docs.rakwireless.com/product-categories/wisgate/rak7266/datasheet/                                           | Official hardware, RF, LTE, environmental and interface data           |
| RAK7266/RAK7266S quick start        | https://docs.rakwireless.com/product-categories/wisgate/rak7266/quickstart/                                          | Wi-Fi AP, Ethernet access, login, WAN and first LoRaWAN configuration  |
| RAK7266/RAK7266S installation guide | https://docs.rakwireless.com/product-categories/wisgate/rak7266/installation-guide/                                  | Package contents, SIM insertion, bracket mounting, antenna and power   |
| LoRaWAN configuration               | https://docs.rakwireless.com/product-categories/wisgate/rak7266/lorawan-configuration/                               | Built-in NS, Packet Forwarder, Basics Station and integration features |
| Network and connectivity settings   | https://docs.rakwireless.com/product-categories/wisgate/rak7266/network-interface-management/                        | WAN/LAN, multi-WAN backup and auto-failover                            |
| Diagnostics and tools               | https://docs.rakwireless.com/product-categories/wisgate/rak7266/diagnostics/                                         | System logs, ping, trace and DNS lookup                                |
| Gateway status and LoRa statistics  | https://docs.rakwireless.com/product-categories/wisgate/rak7266/gateway-status/                                      | Overview, SD-card health, CPU/memory and LoRaWAN traffic               |
| WisDM remote management             | https://docs.rakwireless.com/product-categories/wisgate/rak7266/remote-management/                                   | Fleet configuration, monitoring and FOTA                               |
| System management                   | https://docs.rakwireless.com/product-categories/wisgate/rak7266/system-settings/                                     | Firmware, logs, time, backup, restore, reset and file browser          |
| WisGateOS 2 documentation           | https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview | General Web UI, WAN, LAN and gateway feature reference                 |

### References and validation

This page was prepared from the official RAKwireless RAK7266/RAK7266S overview, datasheet, quick start, installation guide, LoRaWAN configuration, network-interface management, remote-management, system-settings, diagnostics, gateway-status and extensions pages, together with the product images published on those pages. The review deliberately keeps three limitations visible. First, the public package image is based on the RAK7266 external-LTE model, so it cannot be used to promise the contents of every RAK7266S or internal-LTE carton. Second, the reviewed datasheet labels the AUX cellular connector as reserve and the installation guide refers to MAIN; the page therefore does not promise active AUX diversity. Third, the reviewed pages specify 12 V DC but do not publish the adapter's current rating, plug size or polarity, the included antenna gain, a complete maximum-power-consumption table or a complete LoRaWAN throughput figure. Those values are not invented here. No gateway, radio, SIM or antenna was installed, powered or measured in the preparation of this page.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK920429 12 V 2 A Multi-Plug Power Supply](rak-rak920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au.md)
