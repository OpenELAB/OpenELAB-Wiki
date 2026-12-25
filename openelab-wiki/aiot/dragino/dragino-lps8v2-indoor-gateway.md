---
description: >-
  Dragino LPS8v2 indoor LoRaWAN gateway guide: quad-core Linux hardware, SX1302
  radio specifications, 868 vs 915 MHz and EC25 4G variants, LED and button
  behaviour, first-boot access, TTN v3 and Basic S
keywords:
  - Dragino LPS8v2
  - LPS8v2 LoRaWAN gateway
  - LPS8v2 specifications
  - LPS8v2 TTN setup
  - LPS8v2 4G EC25
  - LPS8v2 built-in ChirpStack
  - LPS8v2 Node-RED
  - LPS8v2 Modbus
  - SX1302 indoor gateway
  - Dragino indoor gateway
  - LPS8v2 firmware upgrade
  - LPS8v2 fallback IP
  - LPS8v2 MQTT forwarder
  - LPS8v2 troubleshooting
  - LoRaWAN gateway 868 MHz
---

# Dragino LPS8v2 Indoor LoRaWAN Gateway: Specs, ChirpStack, 4G, Modbus and Troubleshooting

{% hint style="info" %}
**Exact model and naming.** This page covers the **Dragino LPS8v2**, the current open-source indoor LoRaWAN gateway with a quad-core Linux host, 512 MB RAM, 4 GB eMMC, Wi-Fi, Ethernet, optional Quectel EC25 4G, and a factory-installed ChirpStack v4 network server plus Node-RED application server. Dragino's order code is **LPS8v2-XXX-YYY**, for example `LPS8v2-EU868-EC25-E`; `XXX` is the frequency band (`AS923`, `AU915`, `EU868`, `KR920`, `US915`, `IN865`) and `YYY` is the optional cellular module (`EC25-E`, `EC25-AFX`, `EC25-AUX`, `EC25-J`). Retailers abbreviate this to `LPS8v2-EU868` or `LPS8v2-EU868-EC25-E`. It is a different product from the older OpenWrt-based **LPS8N**, which has a single-core AR9331 and no built-in network server, and from the **LPS8** original. The LPS8v2 manual does **not** list PoE; power it from the documented 5 V 2 A DC input.
{% endhint %}

### What the LPS8v2 is — and what it is not

The LPS8v2 is an **open-source indoor LoRaWAN gateway** built around a quad-core Cortex-A7 Linux computer and a multi-channel LoRa concentrator. It converts LoRaWAN traffic into IP traffic over Ethernet, Wi-Fi, or an optional 4G modem, and it can also run a complete small LoRaWAN stack on the gateway itself. The official manual describes it as a gateway that connects LoRaWAN end nodes to a network server, with support for the **Semtech UDP packet forwarder**, **LoRaWAN Basic Station**, and the **ChirpStack MQTT forwarder**. Because the gateway runs Debian Linux on eMMC rather than a small OpenWrt image, Dragino ships it with ChirpStack v4 and Node-RED pre-installed and documents Docker-based extensions, serial-console access, OTA updates and a Modbus bridge.

![Dragino LPS8v2 indoor LoRaWAN gateway, front and rear views](https://wiki.dragino.com/assets/images/image-20220620202334-2-b0617dbd57fa409d1a480bd0eecbbfc2.png)

_Dragino LPS8v2 indoor LoRaWAN gateway. The unit has one RJ45 Ethernet port, a USB port, an optional cellular modem, a Wi-Fi antenna and a LoRa antenna; the chassis is intended for indoor mounting, not for outdoor cabinets. Source: Dragino Documentation Center, LPS8v2 user manual._

What it is **not**: it is not a single-channel gateway, not a LoRaWAN end device, and not an outdoor enclosure. Its IP rating is not published in the LPS8v2 manual, and no lightning protection, GPS or battery backup is specified. The optional EC25 cellular modem is a WAN back-up path, not a LoRa radio. Built-in ChirpStack is convenient for evaluation and small sites, but the manual treats it as a local server on the gateway; for production networks many teams still point the gateway at an external TTN, ChirpStack or private LNS cluster.

### Variant matrix: which LPS8v2 to order

| Order-code element      | Options in the official manual                                                                                                          | What it changes                                                                                                                                                                                       | Retailer codes in the workbook |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Frequency band (`XXX`)  | `EU868`, `IN865`, `KR920`, `AS923`, `AU915`, `US915`                                                                                    | Hardware RF filter and the regional plans available in the Web UI. The 868 hardware covers 863–870 MHz (EU868, RU864, IN865, KZ865); the 915 hardware covers 902–928 MHz (US915, AU915, AS923, KR920) | `LPS8v2-EU868`, `LPS8v2-868`   |
| Cellular option (`YYY`) | None, `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan) | Fits a Mini-PCIe LTE modem and Micro SIM holder; enables 4G as main or back-up WAN                                                                                                                    | `-EC25-E`, `-E`                |
| Power                   | 5 V 2 A DC, USB-C style connector as shown in the manual                                                                                | No PoE option is documented for LPS8v2                                                                                                                                                                | Not a separate SKU             |
| Embedded software       | Debian Linux, ChirpStack v4, Node-RED, Docker. Older units may have an earlier image or the TTN Stack v3 build                          | Determines whether the local LNS is ChirpStack or TTN Stack, and which migration path applies                                                                                                         | Not encoded in the order code  |

**Which one to buy.** For a European indoor site, the non-cellular `LPS8v2-EU868` is sufficient when Ethernet or Wi-Fi reaches the gateway. Add `EC25-E` only if the install has no reliable wired or Wi-Fi backhaul; the non-cellular unit has no SIM slot and cannot be upgraded in the field by a firmware switch. If a project requires PoE, choose a PoE injector plus the documented 5 V supply, or select a different gateway such as the LPS8NP; do not feed PoE directly into the LPS8v2 Ethernet port. Verify the band printed on the label before configuring a frequency plan, because a 868 MHz front end cannot be turned into a genuine 915 MHz gateway by software alone.

### Official specifications

| Category                          | Specification from the LPS8v2 manual                                                                                                                                              |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Processor and memory              | Quad-core Cortex-A7 at 1.2 GHz, 512 MB RAM, 4 GB eMMC                                                                                                                             |
| Linux platform                    | Open-source Debian; SSH and Web UI; Docker support                                                                                                                                |
| Wired interface                   | 1 × 10M/100M RJ45 Ethernet                                                                                                                                                        |
| Wi-Fi                             | IEEE 802.11 b/g/n, 2.4 GHz; client and access-point operation described in the manual                                                                                             |
| LoRaWAN radio                     | Multi-channel SX1302/SX1250 class concentrator; up to −140 dBm sensitivity; maximum +27 dBm transmit power; 10 programmable parallel demodulation paths; 125/250/500 kHz channels |
| Cellular (optional)               | Quectel EC25 LTE module, Micro SIM, external 4G antenna; 4G as WAN or back-up WAN                                                                                                 |
| Power                             | 5 V 2 A DC                                                                                                                                                                        |
| Operating and storage temperature | −20 to +70 °C                                                                                                                                                                     |
| Software features                 | Semtech UDP, LoRaWAN Basic Station, ChirpStack MQTT forwarder, built-in ChirpStack v4, Node-RED, MQTT forwarding, LoRaWAN-to-Modbus bridge, remote.it, auto-update                |
| Not published                     | IP rating, enclosure material, weight, package dimensions, full power-consumption table, PoE, GPS, lightning protection                                                           |

### Specification conflicts and documentation gaps

| Conflict or gap                           | What the Documentation Center says                                                                                                                                     | How to treat it                                                                                                                       |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Built-in network server changed over time | The LPS8v2 was originally shipped with a TTN Stack v3 image; since 6 June 2023 the default is **ChirpStack v4**                                                        | Check the software version and the Server menu before following a tutorial. A TTN Stack backup image is available for older workflows |
| Factory reset and the built-in server     | The manual warns that a factory reset does **not** erase data stored in the built-in server                                                                            | Treat the local ChirpStack database as separate from the gateway reset; back it up before resetting                                   |
| Built-in server login                     | Current ChirpStack instructions use **admin / admin**; older LPS8v2 and kit tutorials show `admin / dragino` for the TTN Stack                                         | Use the credentials printed in the current LPS8v2 manual or the Server page, and change them immediately                              |
| Armbian is not named                      | The manual calls the OS "open-source Debian" and uses Debian commands such as `apt`; some community notes call it Armbian                                              | Describe the host as Debian Linux; do not assume Armbian-specific tooling                                                             |
| Status LED wording                        | The manual maps solid green to "alive and connected to a LoRaWAN server" and blinking green to "Internet available but no LoRaWAN server"; solid red means no Internet | Verify the actual state on the Home page, which reports each interface separately                                                     |
| Sub-band numbering                        | Sub-band numbers for CN470, US915, AU915 and AS923 start from **0** in the built-in server, while some external servers start from 1                                   | Confirm the sub-band convention for each server; `us915_1` in the manual's example is US915 FSB2                                      |
| Source typo for forwarded payload size    | The Modbus section says the register length must be "greater than or for 12" bytes because a forwarded record adds DevAddr, FCnt, RSSI and date fields                 | Treat 12 bytes as the minimum payload-plus-overhead warning and size registers from the actual payload documentation                  |
| Camera/component revisions                | The manual notes a hardware revision (HP0C 1.4) for cellular support and recommends the latest software for several fixes                                              | Check the label and install the latest Dragino package set before comparing behaviour with this guide                                 |

### Retailer listings recorded in the workbook (18 December 2026)

The workbook is a retailer comparison, not a Dragino price list. Prices below preserve the spreadsheet values; retailers collect VAT differently and use their own SKUs.

| Retailer | Retailer SKU              | Price recorded | VAT treatment in the workbook | Interpretation                                                           |
| -------- | ------------------------- | -------------- | ----------------------------- | ------------------------------------------------------------------------ |
| IoT-Shop | No manufacturer SKU shown | €199.80        | Price includes VAT            | Basic LPS8v2 listing; confirm band and cellular option with the reseller |
| EXP-Tech | `LPS8v2-EU868`            | €179.00        | Price excludes VAT            | EU868, no 4G modem                                                       |
| EXP-Tech | `LPS8v2-EU868-EC25-E`     | €235.00        | Price excludes VAT            | EU868 with Quectel EC25-E cellular modem                                 |

The retailer suffixes are their own conventions. A listing that says only "LPS8v2" should be treated as **band and modem unspecified** until the seller confirms the label. Prices are historical snapshots for comparison and exclude shipping, duties or optional antennas unless explicitly stated.

### LEDs, button, ports and first access

The LPS8v2 has four status indicators: **Power** (red, solid when powered), **ETH** (RGB, blinks green when an Ethernet link is active), **SYS** (RGB: solid green when the gateway is alive and connected to a LoRaWAN server; blinking green when Internet exists but no LoRaWAN connection is established or the unit is still booting; solid red when there is no Internet) and **Wi-Fi** (shows Wi-Fi access-point or client status).

The single button has two hold functions. Hold it for **4–5 seconds** to reload the network configuration and re-initialise Wi-Fi; the ETH LED blinks blue during this action. Hold it for **more than 10 seconds** to perform a factory reset; the ETH LED becomes solid blue. The manual explicitly warns that a factory reset does not delete data in the built-in ChirpStack server. Back up the server database and export a system backup before using the button.

On first boot the LPS8v2 creates a Wi-Fi access point named `dragino-xxxxxx` with the default password `dragino+dragino` (for software versions from 23 May 2024 onward; older firmware may differ). Join it from a laptop and the laptop receives a `10.130.1.xxx` address while the gateway is `10.130.1.1`. Open `http://10.130.1.1/` and log in as **root / dragino**. The Web UI is also reachable through the DHCP address learned from a router, through Wi-Fi client mode, or through the documented fallback address.

![LPS8v2 Wi-Fi access point configuration page](https://wiki.dragino.com/assets/images/image-20230527084515-1-93c69cc83d36fbf9bb87dd3b19244fa5.png)

_The LPS8v2 Network → Wi-Fi page. On first boot the gateway runs as an access point; after commissioning, the same page is used to join an upstream SSID as a Wi-Fi client. Source: Dragino Documentation Center, LPS8v2 section 2.1._

If the access point is unavailable, connect a PC to the Ethernet port and configure the PC manually: IP `172.31.255.253`, mask `255.255.255.252`, gateway `172.31.255.254`. Then open `http://172.31.255.254/`. The fallback address is also documented for SSH. If the fallback address does not answer, ping `172.31.255.254`, check the PC firewall, and confirm the Ethernet cable is in the WAN port rather than a LAN port on another device.

![LPS8v2 network configuration and fallback IP page](https://wiki.dragino.com/assets/images/image-20230107084650-2-833e7c289858d26ff1a60758fa7361b9.png)

_The LPS8v2 fallback-IP configuration. Manual PC addressing of 172.31.255.253/30 is the documented recovery path when DHCP and the access point are both unavailable. Source: Dragino Documentation Center, LPS8v2 section 2.1.1._

### Step-by-step commissioning

#### Step 1 — Decide the network architecture

Choose one of three uplink patterns before changing settings: (a) the LPS8v2 forwards to an external LoRaWAN server such as TTN v3, ChirpStack or AWS IoT Core; (b) it forwards to the built-in ChirpStack v4 on the same box; or (c) it forwards to an external MQTT broker using the ChirpStack MQTT forwarder. The manual's Quick Configuration page brings the most common choices together.

![LPS8v2 quick configuration guide page](https://wiki.dragino.com/assets/images/1764327181367-393-d7d55792b757ed3584b2b97b2ea96040.png)

_The LPS8v2 Quick Configuration page. It is a guided starting point for frequency plan, gateway EUI, network mode and LoRaWAN server selection; the individual settings remain in the LoRa, LoRaWAN and Network menus. Source: Dragino Documentation Center, LPS8v2 Quick Configuration Guide._

#### Step 2 — Bring up the WAN path

Under **Network → Network**, leave the default WAN DHCP client enabled when an Ethernet router is present. Under **Network → Wi-Fi**, use Wi-Fi Survey to select an upstream access point, enter the passphrase, and apply. On an EC25 unit, insert the Micro SIM with the gateway powered off, reboot, and configure **Network → Cellular**. The APN field must not be left empty; enter the carrier APN even when the modem reports automatic registration. Select cellular as the main WAN or as a backup triggered when WAN/Wi-Fi becomes invalid.

The **Home** page is the quickest health check. A green tick means the interface has Internet, a yellow tick means it has an IP address but is not the selected route, and a red cross means it has no connection. Do not move on to LoRaWAN registration until at least one interface is green.

#### Step 3 — Set the LoRa frequency plan

Open **LoRa → LoRa**, choose the plan matching the hardware band, and apply. The 868 MHz hardware exposes 863–870 MHz plans (EU868, RU864, IN865, KZ865); the 915 MHz hardware exposes 902–928 MHz plans (US915, AU915, AS923, KR920). Confirm the active channels in **LogRead → LoRa Log** after the radio restarts.

![LPS8v2 LoRa frequency-plan configuration page](https://wiki.dragino.com/assets/images/image-20220622103332-9-026dffdd45ba7bdd4a8818059e01909d.png)

_The LPS8v2 LoRa → LoRa page. The hardware band restricts the plans that can be selected; choosing a plan outside the front-end filter range produces very short range and should not be used for deployment. Source: Dragino Documentation Center, LPS8v2 section 5.2._

#### Step 4 — Copy the gateway EUI

The gateway EUI (also called the gateway ID) is shown at the top of **LoRaWAN → LoRaWAN Semtech UDP** and on the device label. Record it exactly; it is the identifier an external network server will use. The manual's screens use a value such as `a84041...`; do not copy the example unless it matches your label.

#### Step 5 — Forward to TTN v3, Basic Station or the built-in server

For **The Things Network v3**, select LoRaWAN Semtech UDP, ensure the server address is the regional cluster (`eu1.cloud.thethings.network`, `nam1.cloud.thethings.network` or `au1.cloud.thethings.network`), keep the documented upstream/downstream ports, register the gateway in TTN as a legacy packet forwarder, and confirm the gateway status goes from "disconnected" to "connected". TTN v2 was switched off in December 2021; the LPS8v2 guide targets v3.

For **LoRaWAN Basic Station**, select the Basic Station page, paste the gateway EUI and the LNS URI, and upload the certificate/key bundle generated by the network server. Basic Station is the preferred path for AWS IoT Core for LoRaWAN and for TTN deployments that require certificate authentication.

![LPS8v2 LoRaWAN Semtech UDP settings page](https://wiki.dragino.com/assets/images/image-20220622103355-10-5a83179ff23c2d5ad86441dbc16a6c55.png)

_The LPS8v2 LoRaWAN → Semtech UDP page. This is the legacy packet-forwarder path used by TTN v3, ChirpStack and most private LNS platforms; the adjacent Basic Station tab uses a certificate-based connection instead. Source: Dragino Documentation Center, LPS8v2 section 5.3._

For the **built-in network server**, open **Server → Network Server**, log in to ChirpStack v4 (default `admin / admin` on current software; the manual says to launch it from the Server menu), create the gateway using the same EUI, create or import a device profile, and register end devices. The local ChirpStack is backed by Docker. Its fallback URLs are `http://<local-IP>:8080` for ChirpStack and `http://<local-IP>:1880` for Node-RED; the manual's Server page provides "Launch" buttons that fill in the right address. If the URL does not open, confirm that the gateway's LAN address has not changed and that the Docker containers are running.

![LPS8v2 built-in ChirpStack server launch page](https://wiki.dragino.com/assets/images/image-20231106180816-4-980c332265c812c6b7c5372adea4b046.png)

_The LPS8v2 Server page. Current firmware starts ChirpStack v4 and Node-RED; the Launch buttons open the local server on port 8080 and the flow editor on port 1880. Source: Dragino Documentation Center, LPS8v2 built-in server section._

### Web UI reference

| Menu                              | Main controls                                                       | Operational notes                                                              |
| --------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Home                              | Interface status, traffic counters, system information              | Green/yellow/red ticks show whether Internet is actually usable                |
| LoRa → LoRa                       | Frequency plan, channel mask, transmit power                        | A plan outside the hardware band is unsupported                                |
| LoRaWAN → Semtech UDP             | Gateway EUI, server address, ports                                  | Standard path for TTN v3, ChirpStack and most LNS platforms                    |
| LoRaWAN → Basic Station           | LNS URI, certificates, gateway EUI                                  | Used for certificate-authenticated LoRaWAN                                     |
| Forwarder → MQTT Forwarder        | MQTT broker, topic prefix, TLS credentials                          | Since recent firmware, forwards built-in ChirpStack data to an external broker |
| Network → Wi-Fi                   | Access-point settings, Wi-Fi client survey                          | First-boot AP uses `dragino-xxxxxx` / `dragino+dragino`                        |
| Network → System Status           | Interface addresses, routes, DNS                                    | Check before blaming the LoRa side                                             |
| Network → Network                 | WAN/LAN addressing and DHCP                                         | Default WAN is DHCP                                                            |
| Network → Cellular                | SIM status, APN, main/backup WAN                                    | APN cannot be empty                                                            |
| System → Overview                 | Firmware and hardware versions                                      | Record before upgrades                                                         |
| System → General                  | Root/admin passwords, time zone, fallback IP, Docker bridge gateway | Change default passwords; keep Docker bridge subnet off the site LAN           |
| System → Backup/Restore           | Configuration archive                                               | Export before firmware changes; server data is separate                        |
| System → Reboot/Reset             | Reboot, reset network, factory reset                                | Factory reset does not erase the local ChirpStack database                     |
| System → Remoteit                 | Remote access agent                                                 | Requires a Remote.it account                                                   |
| System → Package Management       | Core package versions                                               | Check that update packages are current                                         |
| LogRead → LoRa Log                | Concentrator start-up and channel state                             | First place to look for a failed radio start                                   |
| LogRead → Gateway Traffic         | Live uplinks, downlinks and joins                                   | Useful for confirming FPort and payload bytes                                  |
| LogRead → System Log / Record Log | Linux and forwarding logs                                           | Also available over SSH with `journalctl`                                      |

### Built-in ChirpStack v4 and Node-RED

The built-in server is a real ChirpStack v4 deployment running in Docker. The manual's workflow is: enable the built-in LNS, open ChirpStack, register the gateway, create a device profile for the end device's LoRaWAN version and regional parameters, create an application, add the device with its DevEUI, JoinEUI and AppKey, and attach a payload codec. Dragino publishes end-node decoders; the manual uses an LHT65N as the example. For a batch of sensors, use the documented batch-registration page rather than creating devices one at a time.

The local server and Node-RED are optional. To stop them over SSH, the manual uses the service names `ttnstack` and `nodered` with `systemctl start`, `stop`, `enable` or `disable`. The naming reflects the earlier TTN Stack image; on a ChirpStack image verify which unit is installed with `systemctl list-units | grep -E 'chirp|ttn|node'` before assuming the service name. Disabling the local server frees CPU, RAM and ports and is recommended when an external LNS is used.

**Migration note.** Since June 2023 the factory default is ChirpStack v4 instead of The Things Stack. The manual provides a migration script, fetched from `http://repo.dragino.com/release/tool/chirpstack/migrate_chirpstack`, and a `dragino-LPS8V2-TTN` backup image for returning to the TTN Stack v3 build. Treat either operation as a firmware-level change: export the configuration and back up any local server databases first. InfluxDB and Grafana are not pre-installed; the manual links to separate installation notes if dashboards are required.

### MQTT forwarding and the Modbus bridge

The **ChirpStack MQTT forwarder** is for connecting the LPS8v2 to an external ChirpStack instance over MQTT instead of UDP. The documented sequence is: set the packet forwarder to a custom/private server with localhost and port 1700, SSH to the gateway as `root`, download the armhf `.deb` from `artifacts.chirpstack.io`, install it with `dpkg -i`, edit `/etc/chirpstack-mqtt-forwarder/chirpstack-mqtt-forwarder.toml` to set the topic prefix, broker URI, username, password and TLS paths, then start the `chirpstack-mqtt-forwarder` service. A running built-in ChirpStack can conflict with the forwarder; stop the built-in server first and confirm with `journalctl -u chirpstack-mqtt-forwarder -f`.

![LPS8v2 MQTT forwarder configuration page](https://wiki.dragino.com/assets/images/image-20240902092034-1-a5c361cb89e467b38043caa9649a2a5c.png)

_The LPS8v2 MQTT forwarder page. It is intended for forwarding traffic from the built-in ChirpStack to an external MQTT broker; the service runs on the gateway and is configured separately from the Web UI's Semtech UDP settings. Source: Dragino Documentation Center, LPS8v2 MQTT forwarder section._

The **LoRaWAN-to-Modbus bridge** lets a PLC read LoRaWAN sensor values from registers without a separate gateway application. Enable the built-in LNS, register the gateway and sensor in ChirpStack, add a decoder, then open the Modbus page. Set the slave mode to RTU or TCP, the slave port (for example 502), and the downlink token (a ChirpStack API key) if downlinks are needed. Define objects that map a LoRa device to a payload register start and length, a decode register start and length, and optionally downlink registers. The manual's worked example maps a node EUI such as `a840412aaf11222f` to payload register `0xABCD` with length 14, creating registers `0xABCD` to `0xABCD+13`. A second example starts at `0x0000` with length 14, creating `0x0000` to `0x000D`. Values that do not fit are replaced with `FFFF`.

Key field rules from the manual:

* The payload register start is 1–65535 and is typically 16; the payload register length is the number of 16-bit registers to write.
* Decode Register Start is written in hexadecimal and is separate from the payload registers. Decode Register Length defaults to 4; use 2 for integers and 4 for floats or negative numbers (IEEE-754).
* The built-in-server decode-key provider is recommended because it can fetch the device's ChirpStack decoder automatically. Maker and Custom providers exist for other codecs.
* Only one sensor may own a given register range. Plan the map on paper before enabling the slave.
* The manual's IEEE-754 examples are 23.20 → `4037333333333333`, −23.20 → `C037333333333333` and 23 → `4037000000000000`.
* Downlink registers are optional and are written with Modbus function code 16. The gateway converts a register block such as `0301`, `FFFF`, `FF01` into the corresponding LoRaWAN downlink payload.

### Linux, firmware, OTA and recovery

The LPS8v2 runs Debian and exposes SSH on port 22 with `root / dragino` (change it). Use the serial USB console if the network is unreachable: the manual's UART header is Port 1, with GND, TXD and RXD; connect a USB-UART adapter with TX↔RX, RX↔TX and GND↔GND at **115200 baud**. The gateway also supports a watchdog, but the manual notes it was not enabled before 24 November 2023; the enable script is published on `repo.dragino.com`.

Automatic updates run on boot and at midnight. A manual update is available from the Web UI or with `apt update` followed by `apt install` for the Dragino packages; the manual warns that the Web UI's Manual Update button can take about 10 minutes and produces its log only after that period. Do not power off during an update. If an update breaks the Web UI, the documented recovery is to reboot for the auto-update or reinstall the HTTP package over SSH.

Useful Linux commands and log locations from the manual:

```
journalctl -u draginofwd -f
tail -f /var/log/station.log
tail -f /var/log/syslog
cat /var/log/qmilog.txt
dmesg
df -h
du -sh /usr/local /usr /var
```

`qmilog.txt` is the cellular modem log (Quectel `quectel-CM` driver). `journalctl -u draginofwd -f` follows the packet forwarder; `/var/log/station.log` is the Basic Station log; `/var/log/syslog` and `dmesg` cover the Linux host and USB devices. For NTP, the image uses **chrony** with `/etc/chrony/chrony.conf`; the service can be started, stopped or disabled with `systemctl`. Time sync matters for TLS and for TTN join nonces; check it before debugging authentication failures.

### Worked examples

#### Example 1 — Indoor office floor with Ethernet and TTN v3

A three-floor office has one LPS8v2-EU868 on the middle floor, powered from a 5 V 2 A adapter, with a wired uplink to the corporate switch. The 868 MHz plan is EU868, the gateway uses Semtech UDP to `eu1.cloud.thethings.network`, and sensors are LoRaWAN class A devices at SF7–SF9. Expected range through drywall and furnishings is hundreds of metres, not kilometres; the manual gives no indoor range figure, so treat any quoted number as site-specific. Acceptance test: join each device, confirm an uplink in TTN's live data, compare the decoded value with the sensor's local display, and leave the gateway running for 24 hours to check for DHCP or power events.

#### Example 2 — Remote pump house with EC25-E backhaul

An LPWAN sensor installation has no wired Internet and no Wi-Fi coverage. Fit an LPS8v2-EU868-EC25-E, a Micro SIM with a static or publicly routable APN if the carrier supports it, and an external 4G antenna. Configure the APN, set cellular as main WAN, confirm the Home page green tick, then register the gateway in TTN. Because cellular is metered, reduce status traffic: the FAQ documents changing the ping interval (1.1.1.1 / 8.8.8.8), the LoRa status-packet interval, and auto-update. Do not disable auto-update permanently unless you have a patch process; the manual's own troubleshooting notes several bugs fixed by package updates.

#### Example 3 — Local proof of concept with ChirpStack and Node-RED

A university lab wants an offline demonstration. On an LPS8v2 with a current image, open the built-in ChirpStack, create an application, register one LHT65N-class sensor, and import or paste a decoder. Open Node-RED at `http://<gateway-IP>:1880`, add an MQTT input node pointed at the local ChirpStack MQTT broker, and plot temperature in a dashboard node. This is the pattern the LPS8v2 Modbus and batch-registration sections extend. Back up the device profile, application and decoder before the demonstration; a factory reset will not remove them, but a reflash will.

#### Example 4 — PLC integration over Modbus TCP

A packaging line already has a PLC scanning Modbus TCP. The LPS8v2 hosts the LNS and exposes a Modbus slave on port 502. Register the sensor, set Payload Register Start `0xABCD` and length 14, Decode Register Start `0x0400` and length 4 (float), and enable the slave. In the PLC, read holding register `0x0400` with function code 03 and convert the two registers as IEEE-754. To change a set-point, configure two downlink registers and a ChirpStack API token; the PLC writes them with FC16, and the LPS8v2 queues a downlink to the sensor. Document the register map and protect the Modbus port with a firewall or VLAN because Modbus TCP has no native authentication.

#### Example 5 — An external MQTT broker alongside the built-in server

A site already runs an MQTT broker for dashboards. Install `chirpstack-mqtt-forwarder`, set its server URI and credentials, and leave the built-in ChirpStack available for device management. Use TLS if the broker is off-site, and keep port 1883 firewalled to known gateways. If the broker password is rotated, update it on the gateway and restart `chirpstack-mqtt-forwarder`; a silent authentication failure will show in its journal.

### Power, link budget and sizing calculations

Dragino does not publish a complete LPS8v2 power-consumption table. The power supply is specified at **5 V, 2 A**, which sets the upper bound of the adapter, not the average draw. For an indoor site, a 5 V 2 A adapter rated for continuous operation and a short, thick USB cable is the simple choice. If the unit is fed from a UPS, budget 10 W nameplate per gateway and measure the actual draw with a USB power meter before sizing a battery. A worked example: a 12 V 7 Ah lead-acid block through a 5 V buck converter has roughly 84 Wh nominal; at an assumed 5 W average (the manual does not state this figure) and 80% usable depth and converter efficiency, the supplied energy is about 54 Wh, or roughly 10 hours. This is an illustrative calculation, not a Dragino specification; verify with a meter.

For RF planning, work in link-budget terms rather than a single "range" number. With +27 dBm gateway output, assume 2 dBi antenna gain on each end, a 130 dB path-loss allowance at 868 MHz, and no cable loss: received power is 27 + 2 + 2 − 130 = **−99 dBm**. A LoRa receiver at SF7 in a 125 kHz channel is typically usable far below that, so a clear line-of-sight link can tolerate more loss; indoors, walls add tens of dB and the limiting factor is usually building attenuation and antenna height, not the gateway's sensitivity figure. The −140 dBm sensitivity in the manual is a best-case radio figure, not a guarantee for a finished installation.

Duty cycle is the other constraint. EU868 sub-bands normally impose a 1% duty cycle. A 20-byte payload at SF9/125 kHz occupies roughly 0.2 seconds of airtime; at 1% the minimum interval is about 20 seconds, and practical sensors send every 5–15 minutes. A gateway receiving 50 sensors at one message per 10 minutes sees an average of one uplink every 12 seconds, well within one concentrator's capacity. When estimating battery life for end nodes, add join traffic and retransmissions; the gateway's own power does not depend much on traffic at these rates.

### Deployment scenarios

| Scenario                          | Recommended configuration                                              | Main risk to manage                                            |
| --------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------- |
| Office or classroom demonstration | Ethernet WAN, EU868, external TTN v3 or local ChirpStack               | Default passwords and open Modbus/Node-RED ports               |
| Retail store with existing Wi-Fi  | Wi-Fi client, non-cellular LPS8v2, elevated placement                  | Wi-Fi roaming and power saving on the upstream AP              |
| Remote site with 4G only          | EC25-E model, cellular main WAN, external 4G antenna                   | Carrier NAT, SIM data cap, APN misconfiguration                |
| OT/PLC integration                | Built-in LNS plus Modbus TCP or RS485 bridge                           | Register-range collisions and unauthenticated Modbus access    |
| Building-automation test bench    | Node-RED on the gateway, local MQTT                                    | Docker containers competing for RAM with large flows           |
| Multi-gateway site                | External LNS, Semtech UDP or Basic Station, deterministic channel plan | Frequency-plan mismatch between bands and overlapping gateways |

### Acceptance testing and maintenance

A sensible acceptance sequence is: (1) record label, firmware, EUI and hardware revision; (2) confirm the intended band against the RF filter; (3) verify Internet, NTP time and DNS; (4) confirm the gateway is connected in the LNS and the LoRa log shows all channels; (5) send a known payload from a test node and compare the decoded value with the node's own display; (6) test a downlink if the application needs one; (7) export a configuration backup; (8) label the unit, document the register map or MQTT topic, and record who owns the local ChirpStack account.

Maintenance is mostly software hygiene. Keep the gateway's Dragino packages current, but schedule updates: the manual records fixes for 4G data consumption, HTTP login after HTTPS upgrades, watchdog support, recurring crashes and built-in-server offline behaviour. After each update, recheck the frequency plan and the LNS connection because a package can reset defaults. Review storage with `df -h` and `du -sh /usr/local /usr /var`; a full eMMC can stop Docker and the local server. If the gateway reports the built-in server gateway as offline, install the latest update before resetting the database.

### Troubleshooting

| Symptom                                                       | Likely cause and documented remedy                                                                                                                 |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cannot log in to TTN Stack                                    | The URL may use a hostname while the network resolves only IPv4, or the server URL is stale; update the URL in the LoRaWAN page                    |
| TTN shows "Not Running" and the URI contains `dragino-123456` | Use "Update To DEFAULT" on the LoRaWAN page, then re-register the gateway                                                                          |
| Fallback IP does not respond                                  | Set the PC to 172.31.255.253/30, ping 172.31.255.254, disable the firewall temporarily, and check the cable/port                                   |
| Access point missing, fallback IP also fails                  | The manual documents a recovery for MT7601U Wi-Fi modules: install the latest Dragino packages and the HP0C kernel package over SSH                |
| Manual update appears to do nothing                           | Wait about ten minutes and read the update log; the operation is deliberately quiet                                                                |
| Reset of the built-in server needed                           | For TTN Stack delete the devices; for ChirpStack use Server → Network Server → Reset                                                               |
| Storage full                                                  | Check `df -h` and the large directories; remove unused Docker images and old updates only after a backup                                           |
| Local ChirpStack cache corrupted                              | Stop ChirpStack, stop the `chirpstack_redis_1` container, remove the Redis container and volume as documented, then start the server               |
| Login page broken after an HTTPS update                       | Reboot to let auto-update finish, or reinstall `dragino-httpd` over SSH                                                                            |
| Frequent crashes or reboots                                   | Update the DTB to the fixed version cited in the manual and repair auto-update; check the power adapter and cable                                  |
| Built-in server reports the gateway offline                   | Install the latest update; if it persists, reset the local network server and re-register the gateway                                              |
| No updates arriving                                           | The January 19 update changed the repository source; run the documented Update Fix Tool or correct the `deb` source line to the `jammy` repository |
| 4G connection fails                                           | Verify SIM, APN, antenna and modem log in `/var/log/qmilog.txt`; confirm the EC25 variant matches the carrier                                      |
| No LoRa traffic                                               | Check LoRa log and Gateway Traffic; confirm the node's join keys, frequency plan and FPort                                                         |

### Downloads and official resources

| Resource                                   | Where to find it                                                                                                                                                                          |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LPS8v2 user manual and quick configuration | Dragino Documentation Center, LPS8v2 page: [https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/lps8v2/](https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/lps8v2/) |
| Firmware and OTA notes                     | Linked from the LPS8v2 manual's OTA section and the Dragino firmware pages                                                                                                                |
| ChirpStack migration script                | `http://repo.dragino.com/release/tool/chirpstack/migrate_chirpstack` (documented in the manual)                                                                                           |
| Watchdog enable script                     | `http://repo.dragino.com/release/tool/watchdog/enable_watchdog.sh` (documented in the manual)                                                                                             |
| ChirpStack MQTT forwarder                  | `https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/chirpstack-mqtt-forwarder_4.3.0_linux_armhf.deb`                                                                     |
| LPS8v2 TTN Stack backup image              | Linked as `dragino-LPS8V2-TTN backup package` in the manual                                                                                                                               |
| Dragino Documentation Center               | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                    |
| Dragino download portal                    | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                  |
| Dragino GitHub                             | [https://github.com/dragino](https://github.com/dragino)                                                                                                                                  |

### Frequently asked questions

**Can I use the LPS8v2 as a LoRaWAN network server without a cloud service?** Yes. Current firmware includes ChirpStack v4 and Node-RED. The manual treats this as a local server; you still need to create the gateway, device profile, application and devices, and attach a decoder. It is suitable for small sites and evaluation; larger or regulated deployments may prefer an external LNS with backups and monitoring.

**Does the LPS8v2 support PoE?** The LPS8v2 manual specifies a 5 V 2 A DC input and does not document PoE. The similarly named LPS8NP has 802.3af PoE. Do not apply PoE to the LPS8v2 Ethernet port unless a separate injector and splitter are explicitly supported by the reseller.

**What is the difference between LPS8v2 and LPS8N?** The LPS8v2 has a quad-core Cortex-A7, 512 MB RAM, 4 GB eMMC, Debian, Docker, ChirpStack v4, Node-RED and a Modbus bridge. The LPS8N is the older OpenWrt/AR9331 design with 64 MB RAM, 16 MB flash and no built-in network server. They are not firmware-compatible.

**Does a factory reset delete my ChirpStack devices?** The manual explicitly says no. Back up and delete devices from the Server menu before handing the gateway on, and export a system backup before a reset.

**How do I reach the gateway if the Wi-Fi access point disappears?** Use the wired fallback address: PC 172.31.255.253, mask 255.255.255.252, gateway 172.31.255.254, then `http://172.31.255.254/`. If that fails, use the serial console at 115200 baud or the MT7601U recovery documented in the troubleshooting section.

**Can I use both built-in ChirpStack and an external server?** Not on the same UDP port at the same time. The manual warns that the ChirpStack MQTT forwarder conflicts with a running built-in server. Disable the local stack or move one path to a different port or broker.

**How do I choose a sub-band for US915 or AU915?** The manual says the built-in server counts sub-bands from 0, so `us915_1` is FSB2. Confirm the convention in the external network server too; a mismatch is a common cause of a gateway that appears online but hears no nodes.

**Where do I find the gateway EUI?** On the label and at the top of the LoRaWAN Semtech UDP page. Copy it exactly; do not include colons.

**How do I change the hostname?** Use `hostnamectl set-hostname dragino-123456` and reboot, as documented in the FAQ. Keep the new name unique on the LAN.

**How do I reduce 4G data use?** Change the keepalive ping target and interval (1.1.1.1 or 8.8.8.8), lengthen the LoRa status-packet interval, and disable auto-update if the carrier plan is metered. Re-enable a manual patch schedule.

**Can I migrate from ChirpStack to TTN Stack on the gateway?** The manual publishes a TTN Stack v3 backup image (`dragino-LPS8V2-TTN`) and flashing instructions. This replaces the installed image; back up the local server first.

**What power supply should I use?** A regulated 5 V 2 A DC adapter, as specified. A USB port that current-limits below 2 A may reboot the gateway during LTE transmission.

### References and validation

This page was written from the Dragino Documentation Center LPS8v2 user manual (introduction, specifications, LEDs and button, access methods, quick start, advanced network setup, Web UI pages, built-in ChirpStack and Node-RED server notes, watchdog, serial console, OTA, logs, MQTT forwarder, Modbus bridge, FAQ and troubleshooting) and cross-checked against the three LPS8v2 retailer rows in the workbook. No LPS8v2 was powered, configured or tested. Documented inconsistencies are preserved and labelled: the built-in server changed from TTN Stack to ChirpStack v4, the login credentials differ between older and current manuals, factory reset does not erase local server data, the sub-band numbering starts at zero, and the Modbus section's register-length wording is ambiguous. Values the manual does not publish — IP rating, weight, package size, full power consumption, PoE — are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [LG308N indoor gateway](dragino-lg308n-indoor-gateway.md) · [LG01v2 single-channel gateway](dragino-lg01v2-single-channel-gateway.md) · [MS48-LR Modbus gateway](dragino-ms48-lr-lorawan-modbus-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](../rakwireless/rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
