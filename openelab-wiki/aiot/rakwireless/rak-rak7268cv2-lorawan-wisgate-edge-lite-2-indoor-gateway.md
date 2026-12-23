---
keywords:
  - RAK7268CV2
  - RAK7268V2
  - WisGate Edge Lite 2
  - LTE LoRaWAN gateway
  - WisGateOS 2
  - LoRaWAN network server
  - Basics Station
  - WisDM
  - LoRaWAN MQTT integration
description: >-
  RAK7268CV2 LTE LoRaWAN gateway engineering manual: WisGateOS 2, SIM, PoE, LNS,
  TTN, ChirpStack, Basics Station, MQTT, failover, firmware and WisDM.
---

# RAK7268CV2 WisGate Edge Lite 2 Indoor LoRaWAN Gateway Engineering Guide

[OpenELAB WisGate Edge Lite 2 product family](https://openelab.io/products/rakwireless-wisgate-edge-lite-2). The currently observed OpenELAB EU868 external-LTE 12 V variant is SKU Rak-715170; the US915 option is non-LTE. Confirm the **RAK7268CV2 cellular** model, band, modem, antenna configuration and power input before ordering. The family also includes the non-cellular RAK7268V2; confirm the specific SKU and availability with the supplier.

The RAK7268CV2 is a compact indoor 8-channel LoRaWAN gateway with Ethernet, 2.4 GHz Wi-Fi and integrated LTE Cat 4 backhaul. It runs WisGateOS 2 and can operate its own local LoRaWAN Network Server (LNS), forward packets to a separate server, or connect via LoRa Basics Station. Remote monitoring and configuration through WisDM make it suitable for enterprise indoor networks and distributed installations. This is the **V2 generation**. The older RAK7268/RAK7268C uses different software documentation and first-login behavior; do not install its firmware or assume its credentials apply.

![RAK7268V2/RAK7268CV2](https://images.docs.rakwireless.com/wisgate/rak7268-v2/rak7268v2.png)

_RAK7268V2/RAK7268CV2 — RAKwireless,_ [_official overview_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/overview/)_._

This manual covers twelve official product-specific documentation chapters, plus their relevant WisGateOS 2 workflows. Manufacturer facts are distinguished from recommended engineering tests. UI labels can vary with firmware version and extensions; reviewed 23 December 2026. OpenELAB has not physically executed the procedures.

## 1. Model selection and architecture

### What is the difference between RAK7268V2 and RAK7268CV2?

| Model and variant                                    | Backhaul                              | DC input              |
| ---------------------------------------------------- | ------------------------------------- | --------------------- |
| RAK7268CV2 internal LTE antenna                      | Ethernet, Wi-Fi, LTE Cat 4            | 12 V                  |
| RAK7268CV2 external LTE antennas                     | Ethernet, Wi-Fi, LTE Cat 4            | 12 V                  |
| RAK7268CV2 internal LTE antenna                      | Ethernet, Wi-Fi, LTE Cat 4            | 9–24 V                |
| RAK7268V2 non-LTE                                    | Ethernet, Wi-Fi                       | 12 V                  |
| RAK7268V2 non-LTE                                    | Ethernet, Wi-Fi                       | 9–24 V                |
| RAK7268CV2-V (Verizon-oriented variant in datasheet) | Ethernet, Wi-Fi, applicable LTE modem | 9–36 V; US915, SX1303 |

The official datasheet lists IEEE 802.3af PoE for all models (36–57 V DC at the PoE interface). Check the label for DC supply; do not apply 24 V to a fixed 12 V unit. External LTE models include MAIN and AUX antenna connectors. The Wi-Fi antenna is integrated. The CV2-V has distinct radio and modem characteristics; confirm carrier approval with the [Verizon deployment checklist](https://downloads.rakwireless.com/LoRa/RAK7268V2/WisGate%20Edge%20Lite%202%20Variant%20Selection%20Checklist.pdf).

![RAK7268CV2 Block Diagram](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/block-diagram-with-lte.png)

_RAK7268CV2 Block Diagram — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)_._

![RAK7268V2 Block Diagram](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/block-diagram-without-lte.png)

_RAK7268V2 Block Diagram — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)_._

### Data path

```
LoRaWAN Class A / Class C end devices
                  |  LoRa RF
         RAK7268CV2 radio (8 channels)
                  |
           WisGateOS 2 gateway
                  |
      +-----------+------------+
      |                        |
 Built-in LNS             Packet forwarder /
 + app integration        Basics Station
      |                        |
 MQTT / HTTP(S)          Remote LNS
      |                        |
      +------ IoT application -+
  WAN: Ethernet / Wi-Fi / LTE     Management: WisDM
```

LoRaWAN is the long-range device link. LTE, Ethernet and Wi-Fi supply IP backhaul; a SIM is not a LoRaWAN device credential. The gateway does not extend a cellular carrier's radio coverage. For a local/offline deployment select built-in LNS; for fleet operation with a centralized server select a compatible remote mode. The LoRa radio, WAN connection and application endpoint must be validated independently.

## 2. Datasheet and engineering specifications

| Parameter                        | RAK specification                                                     |
| -------------------------------- | --------------------------------------------------------------------- |
| Processor / RAM                  | MT7628, 128 MB DDR2                                                   |
| Concentrator                     | SX1302, 8 channels; CV2-V uses SX1303 and US915                       |
| Regional RF plans                | EU868, IN865, RU864, US915, AU915, KR920, AS923-1/2/3/4, EU433, CN470 |
| Max LoRa TX / listed sensitivity | +27 dBm / −139 dBm; regional restrictions apply                       |
| Ethernet                         | 10/100BASE-T with PoE                                                 |
| Wi-Fi                            | IEEE 802.11b/g/n, 2.400–2.4835 GHz, channels 1–13 where permitted     |
| LTE                              | Quectel Cat 4 modem according to SKU, NanoSIM                         |
| Input                            | 12 V DC/1 A or wide input per label; IEEE 802.3af PoE                 |
| Typical power                    | 3 W                                                                   |
| LoRa antenna                     | External RP-SMA                                                       |
| LTE antenna                      | Internal or RP-SMA MAIN/AUX external                                  |
| Internal storage                 | Pre-installed 32 GB microSD for logs and uplink buffering             |
| Enclosure                        | PC+ABS plastic, IP30 (indoor)                                         |
| Mass / dimensions                | 0.3 kg, 166 × 127.5 × 36 mm without antenna/bracket                   |
| Operation                        | −10 to +55 °C; 0–95% RH non-condensing                                |
| Storage                          | −10 to +65 °C; 0–95% RH non-condensing                                |
| Mounting                         | Desktop, wall, ceiling and compatible 14/16/24 mm rails               |

IP30 is not weatherproof. Keep away from rain, water spray and condensation. The exact regional hardware variant, channel plan, local regulations, antenna gain and permitted EIRP determine usable RF output. The manufacturer's FCC guidance specifies 20 cm separation between radiator and person for applicable approved configurations; consult the exact regional certificate and installation instructions before deployment.

### Cellular modem and band matrix

| Modem   | Market                    | LTE FDD           | LTE TDD   | Other bands                  |
| ------- | ------------------------- | ----------------- | --------- | ---------------------------- |
| EG95-E  | EMEA                      | B1/3/7/8/20/28A   | —         | WCDMA B1/8; GSM/EDGE B3/8    |
| EG95-NA | North America; CV2-V also | B2/4/5/12/13      | —         | WCDMA B2/4/5                 |
| EC25-J  | Japan                     | B1/3/8/18/19/26   | B41       | WCDMA B1/6/8/19              |
| EC25-AU | LATAM / AU / NZ           | B1/2/3/4/5/7/8/28 | B40       | WCDMA B1/2/5/8; GSM B2/3/5/8 |
| EC25-E  | Korea / India             | B1/3/5/7/8/20     | B38/40/41 | WCDMA B1/5/8; GSM B3/8       |

Other Mini PCIe LTE modem options may be available for custom builds. Legacy fallback networks can be retired by operators. Check carrier bands, VoLTE/data-only requirements where applicable, APN, roaming, SIM plan and device approval before installation. Modem model does not establish the LoRaWAN band.

### Wi-Fi RF reference

Vendor TX power is per chain and country-limited; RX values are typical. This table helps select deployment link margins rather than implying guaranteed performance.

| Mode         | Data rate / MCS | TX (dBm) | RX sensitivity (dBm) |
| ------------ | --------------- | -------- | -------------------- |
| 802.11b      | 1 Mbps          | 19       | −95                  |
| 802.11b      | 11 Mbps         | 19       | −88                  |
| 802.11g      | 6 Mbps          | 18       | −90                  |
| 802.11g      | 54 Mbps         | 16       | −75                  |
| 802.11n HT20 | MCS0            | 18       | −89                  |
| 802.11n HT20 | MCS7            | 16       | −72                  |
| 802.11n HT40 | MCS0            | 17       | −86                  |
| 802.11n HT40 | MCS7            | 15       | −68                  |

Prefer wired backhaul where possible. Confirm the site permits the chosen Wi-Fi country code and channels. See [complete datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/).

## 3. Interfaces, connectors and LEDs

![RAK7268V2/RAK7268CV2 12 V power interfaces](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/interfaces.png)

_RAK7268V2/RAK7268CV2 12 V power interfaces — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)_._

![RAK7268CV2 power and antenna interfaces](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/interfaces1.png)

_RAK7268CV2 power and antenna interfaces — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)_._

![RAK7268V2/RAK7268CV2 9-24 V power interfaces](https://images.docs.rakwireless.com/wisgate/rak7268-v2/datasheet/interfaces2.png)

_RAK7268V2/RAK7268CV2 9-24 V power interfaces — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)_._

| Label               | Use                                                                  |
| ------------------- | -------------------------------------------------------------------- |
| DC 12 V / DC 9–24 V | Use input range printed on unit; CV2-V separately rated              |
| ETH (PoE)           | 10/100 Mbps data and compatible PoE                                  |
| Console (USB-C)     | Maintenance and debugging; not the DC power connector                |
| Reset               | Short press reboots; hold ≥5 seconds for factory reset (destructive) |
| NanoSIM             | 12 × 9 × 0.67 mm; LTE-enabled versions only functional               |
| TF card             | 32 GB pre-installed; do not eject during installation/operation      |
| LoRa                | External RF antenna                                                  |
| MAIN / AUX          | Both external LTE antennas, where fitted                             |

### Status light interpretation

| LED       | State                  | Interpretation                               |
| --------- | ---------------------- | -------------------------------------------- |
| PWR       | On / off               | Powered / unpowered                          |
| LoRa      | On / off / flashing    | Module active / inactive / RF traffic        |
| WLAN      | On / off / flashing    | AP or STA enabled / both disabled / activity |
| ETH       | On / off / flashing    | Link / no link / activity                    |
| LTE (CV2) | 200 ms on, 1800 ms off | Modem searching/unregistered                 |
| LTE (CV2) | 1800 ms on, 200 ms off | Registered, idle                             |
| LTE (CV2) | 125 ms on, 125 ms off  | Active data traffic                          |
| Breathing | Slow green             | Boot in progress                             |
| Breathing | Slow blue              | WAN online and gateway process running       |
| Breathing | Fast red               | WAN offline or gateway process failure       |

LED extensions can modify breathing-light behavior. A registered LTE modem does not guarantee an IP session, DNS or reachability of the LNS. Check the corresponding dashboard.

## 4. Unboxing, SIM, mounting and safe power-up

![RAK7268V2/RAK7268CV2 package contents](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/package-lists.png)

_RAK7268V2/RAK7268CV2 package contents — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

The official package lists the gateway, LoRa antenna, power adapter, mounting bracket, screw kit and user manual. External-LTE versions additionally include two LTE antennas. Have an Ethernet cable, configuration PC, activated NanoSIM and optional compatible PoE source available. Exact contents vary by variant.

### Install the NanoSIM

1. Confirm the installed firmware where possible. WisGateOS 2.3.1 or later supports SIM hot-swapping per the current installation guide. For earlier firmware, or if version is unknown, shut the device down and disconnect power before inserting/removing the SIM.
2. Locate the NanoSIM slot and insert a correctly oriented SIM until seated; do not force an incompatible size or adapter.
3. Confirm the modem/carrier support and that data service is enabled. Keep APN and PIN information available.

![NanoSIM card slot](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/sim-inserted.png)

_NanoSIM card slot — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

### Mounting procedures

For wall mounting, choose a structurally suitable dry surface, inspect for hidden wiring, mark the three bracket holes and choose the correct hardware for the wall. Manufacturer's example uses a 5 mm drill, expansion plugs and screws. Secure the bracket before attaching the gateway.

![Wall-mounted bracket installation](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/wall_bracket_mounting.png)

_Wall-mounted bracket installation — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

For ceiling mounting choose suitable self-tapping screws or anchors for the material and weight. The manufacturer illustrates three 5 mm holes if using expansion tubes. Do not mount into an unsupported ceiling panel; follow site rules and use appropriately rated fixtures.

![Ceiling-mounted bracket installation](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/ceiling_mounting.png)

_Ceiling-mounted bracket installation — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

For a T-shaped rail, the included clip supports 14/16/24 mm widths. Remove the clip, engage one side of the rail in the bracket's two clips, fit the hooks into the bracket rails, slide them toward the other side, and check retention. Align the unit's hanging slot with the bracket locking plate, push into lock and gently tug to verify attachment.

![Bracket mounted on T-shaped keel structure](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/t-keel_mounting.png)

_Bracket mounted on T-shaped keel structure — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

![Fixed gateway](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/attach_gateway.png)

_Fixed gateway — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)_._

### Antennas and power

Fit the LoRa antenna to the LoRa RP-SMA connector, and both external LTE antennas to MAIN and AUX where fitted. Never power the gateway with an open RF port. Use the supplied adapter matched to the label or an IEEE 802.3af-compatible PoE switch/injector on ETH(PoE). Do not use unverified passive PoE wiring. Maintain cable strain relief, clearance for antennas and reasonable isolation from interference sources. Observe boot LEDs. Keep the microSD fitted and avoid power interruption during firmware writing.

## 5. First login to WisGateOS 2

### Access via Wi-Fi AP

1. Find `RAK7268CV2_XXXX` (non-cellular: `RAK7268V2_XXXX`). XXXX is derived from the last two MAC address bytes.
2. Join the default open access point from a commissioning workstation. Browse to `192.168.230.1`.
3. On first login, set a unique password and accept the license agreement. The official interface requires at least 12 characters with at least one Latin letter, digit and special character.
4. Confirm the LoRaWAN Statistics/dashboard screen. Subsequent login username is `root` with the password that you set. Secure or disable the open AP after configuration and restrict management to a trusted network.

![RAK7268CV2 default Wi-Fi AP access](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/3.access-via-wifi.png)

_RAK7268CV2 default Wi-Fi AP access —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

![WisGateOS 2 first-login password setup](https://images.docs.rakwireless.com/software-apis-and-library/wisgateos2/main/login-page.png)

_WisGateOS 2 first-login password setup —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

**Important correction:** the V2 gateway uses first-login password creation. Do not use the older V1 root/root instructions. If the V2 password is lost, factory reset is the documented recovery and erases settings; retain a secure backup.

### Access via direct Ethernet

Connect the gateway ETH port to the PC. The default direct-link address is in 169.254/16 and derived from the final two MAC bytes: for MAC ending 0F:01, use gateway `169.254.15.1` and a distinct PC address such as `169.254.15.100`, on a matching subnet. Convert each hexadecimal byte to decimal. Use the Windows IPv4 adapter properties or corresponding macOS/Linux settings. Browse to the gateway address. After connecting to the router via DHCP, use its assigned IP and restore the workstation's usual network settings.

![Direct Ethernet and link-local gateway access](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/4.via-wan-port.png)

_Direct Ethernet and link-local gateway access —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

![LoRaWAN Statistics view after first login](https://images.docs.rakwireless.com/software-apis-and-library/wisgateos2/main/stat-page.png)

_LoRaWAN Statistics view after first login —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

## 6. WAN, LAN and reliable connectivity

The gateway has separate WAN backhaul and local management functions. Go to Network > WAN. Select one or more suitable interfaces.

### Ethernet backhaul

Connect ETH(PoE) to the router/switch; DHCP should provide an IP, default route and DNS. Inspect the WAN Ethernet section, configure static addressing if needed according to the site's network plan and keep an alternative administrative path. Record the lease/reservation and EUI. Test DNS and reachability of the intended LNS, not just link status.

![WisGateOS 2 Ethernet settings](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/13.connect-ethernet.png)

_WisGateOS 2 Ethernet settings —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

### Wi-Fi WAN (station mode)

Open Network > WAN > Wi-Fi, expand Settings, enable the interface. Scan for the SSID or enter manually, select encryption and enter the network key. Apply and confirm the assigned IP in WAN status. If it fails, keep AP/direct Ethernet access to correct credentials; confirm 2.4 GHz support and Wi-Fi country. Do not expose management through an open AP.

![Wi-Fi WAN ESSID, encryption and key](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/11.wifi-credentials.png)

_Wi-Fi WAN ESSID, encryption and key —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

### LTE WAN

With a valid activated SIM and attached LTE antennas, the CV2 may connect automatically. If needed open Network > WAN > Cellular > Settings and configure APN, username, password and PIN exactly as specified by the operator. Confirm SIM readiness, network registration, IP address, signal and DNS. Use a secure vault for credentials. If the modem registers but no internet connectivity exists, verify data allowance, roaming, APN/authentication and coverage.

![WisGateOS 2 cellular WAN settings](https://images.docs.rakwireless.com/wisgate/rak7268-v2/quickstart/cellular-general1.png)

_WisGateOS 2 cellular WAN settings —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)_._

### Multi-WAN priority and failover

Enable the interfaces you intend to use, define priority (for example Ethernet primary, LTE secondary, Wi-Fi as additional option), and configure tracking using the current WisGateOS 2 WAN menu. Multi-network backup chooses the highest-priority usable link; auto failover monitors connection health (ping/HTTP tracking as configured) and switches to backups when the primary fails, then restores primary when healthy. Test actual failure, including a WAN with physical link still up but upstream connectivity lost.

Recommended experiment: start a low-rate sensor uplink stream, record normal gateway last-seen time, interrupt only Ethernet upstream, observe WAN status and LTE activation, restore Ethernet, confirm reversion, and compare sequence numbers. Do not claim zero loss merely because the failover interface appears online. Buffering is separate and mode-dependent.

### LAN configuration

Network > LAN manages local IP, DHCP server, Ethernet LAN and Wi-Fi AP settings. Plan distinct subnets and ensure only intended DHCP servers operate in a segment. Secure the AP, restrict management by firewall, and use VLAN (802.1Q) where supported and appropriate. Verify new settings from an alternate connection before disabling the previous one. See [official networking chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/network-interface-management/) and [WisGateOS 2 user manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview/).

## 7. LoRaWAN mode selection and configuration

| Mode                    | Where LNS runs | Transport / use                                                               |
| ----------------------- | -------------- | ----------------------------------------------------------------------------- |
| Built-in Network Server | On gateway     | Private local device management, MQTT/HTTP integration, multi-gateway backend |
| Packet Forwarder        | External LNS   | Semtech UDP Gateway Message Protocol or MQTT bridge; match server version     |
| Basics Station          | External LNS   | Secure WebSocket LNS or CUPS remote provisioning; TLS/authentication          |

LoRa > Configuration is the mode and regional setup entry point. Record gateway EUI and software version first. Set country/region and channel plan matching the radio SKU, end devices and LNS. Do not select a different band's antenna or use a software-only frequency change to bypass hardware or regulatory limits.

### Mode A — built-in LoRaWAN network server

![Set the gateway work mode](https://images.docs.rakwireless.com/wisgate/rak7240-v2/lorawan-network-server-guide/built-in-ns/network_server_settings.png)

_Set the gateway work mode — RAKwireless,_ [_official lorawan configuration_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/)_._

![Configure frequency band](https://images.docs.rakwireless.com/wisgate/rak7240-v2/lorawan-network-server-guide/built-in-ns/band_channel_select.png)

_Configure frequency band — RAKwireless,_ [_official lorawan configuration_](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/)_._

1. LoRa > Configuration, set Work mode to Built-in network server. Choose the country and band. Save/apply.
2. Open the LoRaWAN applications section and create an application (for example lab-sensors). Choose unique identifier/name and correct settings. Use generated credentials where appropriate and store secrets securely.
3. Within the application add an end device with its DevEUI and activation method. Use OTAA with the node's JoinEUI/AppEUI and AppKey, compatible MAC version, regional parameters, and Class A or C as supported. If ABP is necessary, use the exact DevAddr, AppSKey and NwkSKey from server side and manage counters carefully.
4. Configure the node. Trigger join, then an uplink. Inspect live device data. Check EUI, RSSI, SNR, fPort, FCnt and payload.
5. Configure the application integration (section 9) and verify a test event reaches the downstream endpoint. Test downlinks only for devices that support the selected scheduling and message format.

For example connect a Class A RAK7201 (see [its engineering guide](rak-rak7201-wisnode-iot-button-4k.md)) with EU868 OTAA and map four button messages to distinct events. The device must wake and uplink first for Class A receive windows. Use a compatible decoder based on observed bytes.

Advanced built-in LNS settings:

* **Country code:** selects lawful regional power/sub-bands; verify area and antenna gain.
* **Packet filter:** whitelist traffic appropriate for the target deployment; test a permitted and non-permitted device before enforcing.
* **Gateway backend:** use MQTT to add extender gateways to a central built-in LNS, assign a unique EUI to each and verify all are visible; plan secure transport and broker access.
* **Auto Add Devices:** enroll devices using configured join credentials and controls; restrict trust boundaries to authorized devices. Disable if unnecessary.
* **Batch Add Devices:** prepare and validate the official CSV/template or automatic provisioning, import a small test set before the full fleet, avoid exposing AppKeys. Check each device's unique DevEUI.
* **Cloud:** generic MQTT, HTTP(S), AWS IoT Core. See integration section.

Each of these features has a dedicated vendor tutorial linked in [LoRaWAN Configuration > Built-in Network Server](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/); field names and supported options depend on the firmware build.

### Mode B — Packet Forwarder

1. Register the gateway EUI on the external LNS and select a compatible plan.
2. In LoRa > Configuration select Packet Forwarder and the transport supported by the server. For Semtech UDP, enter its actual server address and documented uplink/downlink UDP ports. UDP 1700 is a common default, but use the server's configuration. Plain UDP has no native TLS; use secure network isolation or the supported secure alternatives when required.
3. For ChirpStack MQTT bridge, use the exact broker hostname, port, user/key, regional topic format and TLS files required by the server version. ChirpStack v2 is legacy; v4 is preferred for new deployments.
4. Apply, wait for recent gateway heartbeat/connection, then test a join, radio uplink and downlink. Confirm gateway EUI and plan.

The official gateway-specific chapter includes separate vendor guides for TTN v3 UDP, ChirpStack v3/v4 UDP, LORIOT UDP, MQTT to built-in LNS, ChirpStack v3/v4 MQTT. Use the matching guide linked under Supported Network Servers rather than reusing another platform's server URL.

Advanced packet-forwarder configuration:

| Option                   | Reason / validation                                                                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Country Code             | Align legal frequencies, sub-band and TX power                                                                                                   |
| Private Channel          | Align custom sub-band or channel plan with LNS; test known device                                                                                |
| Auto Data Recovery       | Buffer uplinks on microSD during external LNS interruption; on restoration compare sequence gaps; finite storage/time and mode limitations apply |
| Secondary LNS Forwarding | Primary controls devices; secondary receives uplinks for visibility/redundancy; avoid conflicting control                                        |
| Fake GPS                 | Enter justified static coordinates for sites without working GNSS; update if moved                                                               |
| Packet Filter            | Restrict forwarding by configured whitelist; test pass/fail                                                                                      |
| TTN EU1 auto-connect     | Applicable to supported EU1 Semtech UDP setup; verify plan and registration                                                                      |

The supplier description mentions frame buffering; it cannot guarantee delivery in every outage or preserve timely downlinks. Configure the feature, inspect SD card health and test with the intended device and server.

### Mode C — LoRa Basics Station

Basics Station provides a WebSocket-based gateway connection with security options. Select this mode and choose the server type according to your LNS service. These parameters are server-specific:

| Server type | Function                                           | Vendor-supported examples                |
| ----------- | -------------------------------------------------- | ---------------------------------------- |
| LNS         | Direct WebSocket gateway-to-server                 | AWS IoT Core, TTN v3, ChirpStack v3/v4   |
| CUPS        | Remote configuration and credential provisioning   | AWS IoT Core, TTN v3, Actility ThingPark |
| CUPS-BOOT   | Initial provisioning before primary CUPS operation | Only if required by server instructions  |

In the remote LNS create a gateway record and obtain the correct endpoint, trust chain, and required authentication credentials. Set gateway work mode Basics Station, frequency region, LNS/CUPS endpoint, and matching certificate/token files as instructed by that platform. Verify NTP/time, DNS and WAN reachability. Apply, check station connection and packet activity, then join an actual device. If TLS fails, inspect time, CA trust chain, endpoint and credential format first; do not disable trust validation. The gateway supports packet filter in this mode; use only if tested. The product's [official LoRaWAN Configuration chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/) links each LNS/CUPS provider's exact tutorial, covering all server types above.

## 8. Example — connect to The Things Stack or ChirpStack

### TTS v3 quick commissioning (remote server)

Create a gateway in the correct [The Things Stack regional console](https://www.thethingsnetwork.org/), with the EUI from Dashboard > Overview and exact frequency plan. Prefer secure Basics Station if supported. Generate the gateway-specific authentication credential in TTS and follow the official product-specific TTN LNS/CUPS guide. When using UDP for a legacy deployment, use the regional server endpoint and matching protocol selection. Confirm connection in the gateway overview. Register a separate end device, join it and inspect live events; a green WAN status without actual device traffic is insufficient.

### ChirpStack v4

In your [ChirpStack server](https://www.chirpstack.io/docs/) create the gateway record with its EUI. Configure a regional gateway bridge and MQTT backend or the chosen Basics Station option according to the deployed server. Use the same region at gateway, bridge and node. Apply gateway settings, confirm last-seen and join/uplink events. If switching from built-in LNS to remote, save any local application/device configuration first and avoid leaving the same node concurrently controlled by multiple servers.

## 9. Application integration: MQTT, HTTP(S) and cloud platforms

Integrations are for application data from the built-in network server. MQTT bridging in Packet Forwarder mode is a different gateway-to-LNS transport. The application integration does not replace device registration.

### Generic MQTT

Prepare a reachable broker with TLS, a unique user with limited publish/subscribe rights and intended topic structure. In the built-in LNS application integration select Generic MQTT, set broker address/port, authentication, TLS and publisher topic fields required by your firmware. Save and send a known uplink. Use an authorized MQTT client to monitor the actual configured topic:

```bash
# Example subscriber (replace topic and broker with deployment values)
mosquitto_sub -h broker.example.net -p 8883 \
  --cafile /path/to/ca.crt -t 'lab/uplink/#' -v
```

Supply authentication using your organization's approved secret mechanism; do not paste real secrets into a wiki or shell history. The topic here is illustrative, not a fixed RAK schema. Inspect actual JSON and decode data at application level. Check its EUI, counter, timestamp, fPort and bytes. For downlink, use the version-specific gateway integration topic and schema; verify the device class and scheduling mechanism.

### HTTP/HTTPS

Create an authenticated HTTPS endpoint controlled by your organization. In the application integration choose HTTP/HTTPS, enter the endpoint URL and auth settings available on your firmware. Start listening, send a known uplink, validate response status and inspect the received body. Record event identifiers/counters to handle duplicate delivery. Do not use a public webhook with production credentials unless permitted. Test endpoint failure and recovery. Avoid forwarding identifiers or precise locations beyond the data governance policy.

### AWS IoT Core, ThingsBoard, Datacake

* **AWS IoT Core:** use the manufacturer AWS IoT Core integration instructions, device endpoint, certificate and private key; create the least-privilege IoT policy, confirm TLS and MQTT topic event. Distinguish application integration from AWS LoRaWAN Basics Station which is external LNS.
* **ThingsBoard:** configure its MQTT or HTTP ingestion endpoint/token, map uplink keys to telemetry and use a small dashboard to verify button or sensor updates. Match topic/payload schema and token scope.
* **Datacake:** configure the vendor-supported MQTT integration, add a corresponding device and payload field mappings. Verify sensor data and dashboard timestamps. Never hardcode production credentials.
* **Custom:** capture raw payload first, implement a decoder for the specific device, validate port and length, and design idempotent application handling (DevEUI + frame counter/session identifier where available).

All platform-specific steps/links are indexed in [Application Integrations](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/integration-guide/) and the mode-specific integration section of the manufacturer [LoRaWAN chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/). Using the version-accurate external platform guide is important when UI or credential workflows change.

## 10. Performance, monitoring and diagnostics

In Dashboard > Overview identify model, firmware, EUI, uptime, network interface state, CPU/RAM and SD health. In Dashboard > LoRa Statistics review uplinks/downlinks, active devices, channel distribution, RSSI and SNR. Correlate with server-side event logs; gateway reception does not prove the LNS accepted an uplink or that an application processed it.

| Observation                         | Interpretation / next step                                                 |
| ----------------------------------- | -------------------------------------------------------------------------- |
| PWR on, breathing green persists    | Inspect boot and version; check supply, logs                               |
| Breathing red                       | WAN failure or gateway process issue; isolate which                        |
| LoRa frames seen but no device join | Check regional plan, credentials and MAC profiles                          |
| LNS online, no traffic              | Check RF path, antenna, node and channel/sub-band                          |
| High RSSI but poor SNR              | Possible local interference; compare channels                              |
| SD health degraded                  | Export logs and config, contact support; preserve uptime and stored frames |
| CPU/RAM high or disk pressure       | Investigate logging, extensions, traffic and diagnostics                   |

### Diagnostics tools

Diagnostics > System Log: turn on Auto Refresh during reproduction, record timestamps and a small sanitized log excerpt; remove credentials and personal information. Consult the official guide for local or remote log retrieval.

Diagnostics > Network Utilities:

* Ping a known reachable host to test basic IP reachability and latency.
* Trace the route to the LNS to identify routing problems; routers may block probes.
* Nslookup the server hostname to test DNS. DNS success does not establish port or TLS reachability.

Example test sequence: gateway sees Ethernet or LTE IP → ping default router if allowed → resolve known LNS host → inspect forwarding logs and connection on server → send actual uplink. Check clock if using TLS, and correlate gateway, server, and application times. Official [Performance & Statistics](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/gateway-status/) and [Diagnostics & Tools](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/diagnostics/) describe these menus and SD monitoring.

## 11. Firmware and system management

### Firmware upgrade (WisGateOS 2 only)

1. Read model, current firmware version and release notes; check compatibility with extensions and migration rules. V2 does not use original RAK7268 WisGateOS 1 firmware. The official package is [WisGateOS 2 latest firmware ZIP](https://downloads.rakwireless.com/LoRa/WisGateOS2/WisGateOS2_Latest_Firmware.zip).
2. Export backup and logs prior to maintenance; securely save EUI, radio plan, connection setup, device configuration and WisDM assignment. Read release notes for signature requirements, previous-version restrictions and required Internet access.
3. Extract the supported image as directed by manufacturer. In Settings > Firmware choose manual upgrade and select the correct firmware. Do not select unrelated firmware or assume downgrade is supported.
4. Ensure stable power/network. If WisDM FOTA is enabled, the Web UI manual firmware workflow is disabled. Schedule upgrade through the appropriate fleet tool instead.
5. Start update and allow reboot. Confirm installed version, WAN links, radio mode, recent gateway heartbeat, application events, optional extension behavior and recovery access.

The product guide identifies [firmware releases](https://docs.rakwireless.com/release-notes/wisgateos2/) and [WisGateOS 2 Edge/Soho manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview/). Check the specific target version before upgrading, especially migrations.

### General settings

Settings > General lets you manage device name, system logs, network time synchronization and reboot. Configure NTP with the approved server, set meaningful device names (site/location identifier without sensitive details), and test timestamp consistency. Configure log rotation so retention does not fill the SD card; select appropriate maximum size/rotation and remote syslog where needed. In a pilot, reproduce an error and verify logs reach the external collector.

### Backup/restore, reset and File Browser

Under Settings > Backup and Restore generate a backup before major changes. Choose an encrypted backup when sensitive settings are present; store encryption password separately. Keep a compatible firmware record and verify recovery on a spare/test gateway if possible. Plain backups contain potentially sensitive information. Restore only trusted files matching supported model/version; monitor reboot and revalidate radio, WAN and device access. Factory reset via UI or hold reset for ≥5 seconds returns default settings and erases configuration; only perform as authorized and with recovery plan. A short press reboots, not factory resets.

File Browser provides access to gateway files such as stored logs and extension packages on microSD. Download necessary diagnostics rather than deleting unknown files. Avoid ejecting the card or clearing important frames while active. See [official System Management chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/system-settings/).

## 12. WisDM fleet management and extensions

### WisDM onboarding

1. Check gateway Internet reachability, time and installed firmware.
2. In Settings > WisDM enable Allow WisDM Integration.
3. Register the gateway on [WisDM](https://wisdm.rakwireless.com/) using the authorized organization's account and exact gateway identity. Verify the gateway appears connected and authorized.
4. Assign an appropriate site/group, verify live metrics/logs and configure role-based access. Test remote changes on a pilot before bulk provisioning.
5. Configure FOTA only after confirming maintenance policy. When WisDM FOTA is enabled, manual Web UI firmware upgrade is disabled. Validate updates on one gateway before pushing a fleet.

WisDM provides remote configuration, provisioning at scale, live status and metrics, firmware management and user permissions. See the [official WisDM product chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/remote-management/).

### WisGateOS 2 extensions

Extensions provide optional VPN (WireGuard/OpenVPN), Wi-Fi reboot, port management, LoRa packet storage and other capabilities including breathing-light customization. In Web UI > Extensions inspect available compatible packages, read the release-specific extension guide, download only official or trusted packages, install in a maintenance window, configure permissions and connectivity, and validate rollback/uninstall procedures. Different firmware versions have different support; recent versions can require Internet access for signed extension installation. A VPN extension requires approved server configuration, key handling and access rules. Avoid opening public management ports to substitute for a VPN. See [official Extensions chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/extensions/).

## 13. Practical deployment acceptance test

Scenario: an indoor building with three LoRaWAN sensors, Ethernet primary with LTE backup, central/remote LNS or built-in LNS forwarding to MQTT.

| Phase               | Evidence                                                                 |
| ------------------- | ------------------------------------------------------------------------ |
| Inventory           | Model, serial/EUI (restricted), LoRa region, modem and supply variant    |
| Installation        | Bracket retained, antennas attached, dry location, cable strain relief   |
| Management          | Unique password, secured or disabled open AP, authorized access          |
| WAN                 | Assigned IP, DNS, server reachability; Ethernet, Wi-Fi/LTE as configured |
| Radio               | Correct regional plan and matching end devices                           |
| Join                | Device OTAA accepted or verified ABP uplink                              |
| Data                | Distinct sensor fPort, payload, frame counter, RSSI and SNR              |
| Integration         | Expected MQTT/HTTP event reaches authorized receiver                     |
| Failover            | Record outage, backup switchover, recovery and sequence gaps             |
| Backup and firmware | Backup secured, version recorded, reboot persistency checked             |
| Monitoring          | WisDM (if enabled), health, logs, and alert handling documented          |

A gateway status indicator, packet forwarder heartbeat, node uplink and application event are four separate checkpoints. Do not substitute one for all four.

## 14. Troubleshooting decision table

| Problem                            | Investigation and fix                                                                                    |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| PWR off                            | Correct DC variant or compatible 802.3af PoE; check cable and source                                     |
| Open AP not visible                | Allow boot; check if AP was disabled, use direct Ethernet                                                |
| Browser cannot reach 192.168.230.1 | Verify connected to gateway AP rather than router; check client address                                  |
| Direct Ethernet unreachable        | Convert MAC bytes to link-local decimal, set distinct PC address in same subnet, inspect ETH link        |
| First login fails                  | V2 requires creating password; confirm actual hardware generation and firmware                           |
| Admin password lost                | Recover via authorized factory reset only after warning about configuration loss                         |
| LTE searching continuously         | Verify SIM seating, plan, coverage, modem regional bands and antennas; use power-off if firmware unknown |
| LTE registered but no Internet     | APN/PIN/roaming/data allowance, IP/DNS/route and firewall                                                |
| Failover doesn't switch            | Confirm priorities, tracking target/method, both links independently usable                              |
| LoRa appears inactive              | Check gateway mode and process logs, correct region, antenna and software                                |
| TTS/ChirpStack gateway offline     | EUI mismatch, host/port/protocol, WAN, DNS, TLS time/trust; check LNS logs                               |
| Uplink received, node won't join   | AppKey, JoinEUI/DevEUI, MAC and region, sub-band, join-server configuration                              |
| Uplink visible, dashboard empty    | App integration topic/endpoint/auth, payload mapping, HTTP response; use raw event                       |
| Downlink not delivered             | Device class and receive windows, LNS queue, regulatory airtime, RX profile                              |
| Buffer does not replay             | Verify PF mode and enabled feature, SD health, size/retention and LNS support                            |
| Firmware upload disabled           | Check WisDM FOTA setting and applicable policy                                                           |
| TLS fails after reboot             | NTP/time, CA certificate, endpoint/SNI, credential expiry                                                |
| SD/log storage issue               | Backup, rotation, inspect health, consult manufacturer before hardware changes                           |

## 15. Downloads and complete source coverage

All twelve sections of the exact V2 documentation have been reviewed and integrated into this article. The source index enables detailed, version-dependent screen reference and further platform guides.

| Official chapter                                                                                                                   | Where covered here                                          |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Product Overview](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/overview/)                                    | Sections 1–2                                                |
| [Unboxing & Installation](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/installation-guide/)                   | Section 4                                                   |
| [Quick Start Guide](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/quickstart/)                                 | Sections 5–7                                                |
| [Network & Connectivity Settings](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/network-interface-management/) | Section 6                                                   |
| [LoRaWAN Configuration](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/lorawan-configuration/)                  | Sections 7–9, all modes, optional features and server links |
| [Performance & LoRaWAN Statistics](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/gateway-status/)              | Section 10                                                  |
| [Diagnostics & Tools](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/diagnostics/)                              | Sections 10, 14                                             |
| [System Management](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/system-settings/)                            | Section 11                                                  |
| [Fleet Management – WisDM](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/remote-management/)                   | Section 12                                                  |
| [Extensions](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/extensions/)                                        | Section 12                                                  |
| [Application Integrations](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/integration-guide/)                   | Section 9                                                   |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/)                                          | Sections 1–3, RF/LEDs/environment/compliance                |

Additional downloads: [Firmware ZIP](https://downloads.rakwireless.com/LoRa/WisGateOS2/WisGateOS2_Latest_Firmware.zip), [Verizon variant selection checklist PDF](https://downloads.rakwireless.com/LoRa/RAK7268V2/WisGate%20Edge%20Lite%202%20Variant%20Selection%20Checklist.pdf), [WisGateOS 2 manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2/wisgateos2-edge-soho/overview/), [RAK product forum](https://forum.rakwireless.com/). Binary URLs originate from the manufacturer; contents have not been executed or independently checksummed. Images are original RAKwireless figure links with attribution. The remaining vendor UI detail and platform-specific version-dependent field names are maintained at the linked source guides.

## 16. Frequently asked questions

**Does RAK7268CV2 have LTE?** Yes. The C model includes LTE; RAK7268V2 without C is non-cellular. Modem and antenna variant depend on ordered SKU.

**Can the gateway run without an external LNS?** Yes. The built-in LNS supports local device registration and application integration; WAN remains needed for remote/cloud features.

**Can I use RAK7268 V1 firmware on CV2?** No. The product requires the compatible WisGateOS 2 image for the V2 generation.

**What is the default password?** WisGateOS 2 first login requires creating one; subsequent username is root. The open commissioning AP should be secured immediately.

**Can I use this outdoors?** The enclosure is IP30 and intended for indoor operation. Choose a suitable outdoor gateway or engineer an appropriately rated and approved housing system.

**Does gateway forwarding work during LTE/Ethernet outage?** Multi-WAN backup can switch to another working link. Local buffering is a specific PF feature and subject to storage/connectivity limits. Test your own interruption scenario.

**What is the difference between MQTT bridge and application MQTT integration?** The bridge forwards gateway radio traffic to a network server. Application MQTT delivers processed end-device events to downstream systems from the built-in LNS.
