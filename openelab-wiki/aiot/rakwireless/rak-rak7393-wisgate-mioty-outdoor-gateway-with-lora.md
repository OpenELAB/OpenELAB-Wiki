---
keywords:
  - RAK7393
  - WisGate Connect Outdoor
  - RAK7393 mioty LoRaWAN gateway
  - RAK7393 mPCIe pinout
  - RAKPiOS
  - ConnectOS
  - mioty-cli
  - RAK7393 LTE setup
description: >-
  RAK7393 WisGate Connect Outdoor mioty and LoRaWAN gateway: CM4/CM5, mPCIe
  schematics, PoE, LTE, RAKPiOS, ConnectOS, mioty setup and diagnostics.
---

# RAK7393 WisGate Connect Outdoor: mioty, LoRaWAN, LTE and RAKPiOS

{% hint style="info" %}
**Product:** [**RAK7393 WisGate Connect Outdoor — mioty support with LoRa and LTE (OpenELAB)**](https://openelab.io/products/rakwireless-rak7393-wisgate-connect-outdoor?variant=45576400601286) — SKU Rak-715226. [Without LTE](https://openelab.io/products/rakwireless-rak7393-wisgate-connect-outdoor?variant=48391129694406) — Rak-715224. Manufacturer model: RAK7393. The same platform is sold in [8-channel](https://openelab.io/products/rakwireless-rak7393-wisgate-connect-outdoor?variant=45576400535750) (Rak-715167) and [16-channel](https://openelab.io/products/rakwireless-rak7393-wisgate-connect-outdoor?variant=45576400568518) (Rak-715222) configurations. This is an engineering guide to the platform with emphasis on the mioty/LoRa configuration. Confirm factory-installed radios, band, modem, Compute Module and software before deployment.
{% endhint %}

### Overview

RAK7393 WisGate Connect Outdoor is a modular industrial IoT gateway built around Raspberry Pi Compute Module 4 or 5 (CM4/CM5). It combines an outdoor IP67 enclosure, Linux-based edge computing, three Mini PCI Express expansion sockets, Gigabit Ethernet and configurable wireless radios. The mioty-equipped variant is capable of hosting a mioty base station alongside LoRaWAN, with optional cellular backhaul. It is **not** a fixed-function RAK7289 WisGateOS 2 gateway, nor does every RAK7393 include the same radios.

![RAK7393 WisGate Connect Outdoor enclosure](https://images.docs.rakwireless.com/wisgate/rak7393/rak7393.png)

_RAKwireless — RAK7393 WisGate Connect Outdoor enclosure._

A gateway receives radio traffic from field endpoints; a network server authenticates and processes that traffic; an application consumes the measurements. For mioty the base station and service center have roles distinct from a LoRaWAN concentrator and LNS. Do not send mioty telegrams to a LoRaWAN packet forwarder or register a mioty sensor using a LoRaWAN DevEUI/AppKey workflow.

| Deployment                          | Required parts                                             | Key acceptance test                                              |
| ----------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------- |
| Sub-GHz LoRaWAN                     | USB concentrator and matching antenna                      | LNS sees gateway and a joined end device sends data              |
| Two-band / expanded channel LoRaWAN | Two supported radios with confirmed regional configuration | Both intended radio interfaces receive traffic independently     |
| mioty plus LoRaWAN                  | Miromico Miro EdgeCard plus LoRaWAN concentrator           | One endpoint of each protocol reaches its own backend            |
| Cellular backhaul                   | Supported regional LTE modem, SIM/data plan and antennas   | Gateway traffic passes over modem with primary link disconnected |
| Standalone edge system              | Appropriate CM storage/RAM and local service stack         | Telemetry is processed on the gateway without external LNS       |

See the [manufacturer product overview](https://docs.rakwireless.com/product-categories/wisgate/rak7393/overview/) for supported configurations. The official documentation describes multiband and up to two LoRaWAN modules alongside other radios; actual channel count and band depend on what was ordered.

### Applications and system architecture

Typical designs include agricultural telemetry using local power, factory monitoring across a campus, distributed environmental sensing, smart-city metering, and integration of existing LoRaWAN nodes alongside higher-density mioty endpoints. A useful way to design the deployment is to separate four layers:

* Radio: antenna, band, concentrator, mioty card, optional LTE.
* Gateway: CM4/CM5 carrier, USB-connected peripherals, operating system and service containers.
* Transport: Ethernet, Wi-Fi where fitted, or LTE; DNS, time synchronization, VPN and TLS.
* Backend: external or local LoRaWAN LNS, mioty service center, application integration, historian/dashboard.

![RAK7393 carrier block diagram showing CM4/CM5, radio slots, interfaces and peripheral subsystems](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/rak7393-block-diagram.png)

_RAKwireless — RAK7393 carrier block diagram showing CM4/CM5, radio slots, interfaces and peripheral subsystems._

The carrier can monitor supply voltage and board temperature. Three supercapacitors provide short-duration power-loss handling (dying gasp), not a guaranteed UPS runtime. For extended operation, engineer a separate appropriately sized power system; Battery Plus can expose monitoring via RS485. Do not assume sensor data is being buffered during backhaul loss unless the deployed service and database explicitly implement buffering.

### Technical specifications

The following are platform specifications, not blanket guarantees about every radio bundle. Source: [RAK7393 datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7393/datasheet/).

| Parameter             | Specification                                                                                        |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| Compute module        | Raspberry Pi CM4 or CM5, including Lite                                                              |
| DC input              | 9–36 V DC, Kway four-pin power/RS485 connection                                                      |
| PoE                   | Active IEEE 802.3at; 42–57 V input, up to 30 W on AT modules                                         |
| Power budgeting       | Manufacturer recommends allowing 25 W for the compute module; budget attached radios and accessories |
| Wired network         | 1 × Gigabit Ethernet with PoE                                                                        |
| Wi-Fi                 | Optional depending on CM; Wi-Fi 5, 2.4/5 GHz                                                         |
| BLE                   | 5.0 on supported wireless CM                                                                         |
| Expansion             | 3 × mPCIe, USB 2.0 and designated UART/GPIO/SIM lines                                                |
| Flash                 | USB-C eMMC mass-storage flashing, switch/reset                                                       |
| Debug                 | USB-C debug UART; separate from flash port                                                           |
| Storage               | eMMC on non-Lite modules; microSD on Lite                                                            |
| RTC                   | PCF85063AT; CR2032 socket, wake capability                                                           |
| Crypto                | ATECC608                                                                                             |
| GNSS                  | u-blox ZOE-M8Q/MAX-10 (confirm revision)                                                             |
| Backup                | Three supercapacitors                                                                                |
| Sensors               | Supply voltage, PCB temperature                                                                      |
| Enclosure             | Aluminum/plastic, IP67; manufacturer describes NEMA-6                                                |
| Dimensions            | 240 × 240 × 89.5 mm                                                                                  |
| Operating temperature | −20 to +55 °C                                                                                        |
| Operating humidity    | 0–95% RH                                                                                             |
| Mounting              | Pole or wall                                                                                         |

The datasheet certification section does not list individual certificates. Request the compliance report for the exact CM/radio/antenna/market combination; IP67 alone does not qualify a site for all weather, surge or hazardous-location requirements.

#### CM4 versus CM5

| Field             | CM4                         | CM5                         |
| ----------------- | --------------------------- | --------------------------- |
| SoC               | BCM2711                     | BCM2712                     |
| Architecture      | 64-bit ARM Cortex-A72       | 64-bit ARM Cortex-A76       |
| CPU               | Four cores, 1.5 GHz nominal | Four cores, 2.4 GHz nominal |
| Memory options    | 1/2/4/8 GB LPDDR4-3200      | 2/4/8/16 GB LPDDR4-4267     |
| eMMC alternatives | Lite (0), 8/16/32 GB        | Lite (0), 16/32/64 GB       |

A CM5 can offer more processing headroom, but verify thermal conditions, power budget and software support. CM5's USB 3 interfaces are not routed to the RAK7393 radio sockets. For a simple forwarder a smaller CM can suffice; if deploying LNS, databases and dashboards locally, measure memory/storage growth and container resource usage.

### Hardware, connectors and antenna planning

#### External interfaces and power pinout

![RAK7393 external interface positions](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/rak7393-interfaces.png)

_RAKwireless — RAK7393 external interface positions._

Use the separate flash and debug USB-C connectors for their intended functions. Dedicated DC input shares its connector with external RS485 signals. The quick-start names the K20-T4 connector and mounting documentation calls out the K20-H4 mating connector; confirm connector gender and pin numbering on the exact assembly, not from cable color.

![Kway K20 four-pin connector](https://images.docs.rakwireless.com/wisgate/rak7393/quickstart/kway-k20.png)

_RAKwireless — Kway K20 four-pin connector._ ![Kway K20 mechanical drawing](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/kway-k20-dimensions.png)

_RAKwireless — Kway K20 mechanical drawing._ ![Kway K20 DC supply and RS485 pinout](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/kway-k20-pinout.png)

_RAKwireless — Kway K20 DC supply and RS485 pinout._

{% hint style="warning" %}
Choose **one** source, either 9–36 V DC or active 802.3at PoE. Do not energize both at once. Connect antennas before starting radios. Disconnect power before handling cards, antenna pigtails, SIM, storage or connector wiring. Use the official pinout and check polarity, supply voltage and cable current rating. Never apply DC power to an RS485 signal terminal.
{% endhint %}

Available power is not the nominal voltage alone: for a 25 W budget, a 24 V supply delivers approximately 1.04 A before losses and peripheral overhead; this is a sizing illustration, not the gateway's measured current. Use a supply with appropriate headroom, transient response, protection, and local standards. If powering over Ethernet, verify the switch/injector is active 802.3at and can supply the required port budget.

#### mPCIe slot map and electrical schematics

| Socket | Routed signals             | Radio placement considerations                                          |
| ------ | -------------------------- | ----------------------------------------------------------------------- |
| #1     | USB 2.0, UART5, I2C1, GPIO | Good choice for concentrator requiring UART GNSS; LTE needs on-card SIM |
| #2     | USB 2.0 and GPIO           | USB radio; LTE requires card-local SIM                                  |
| #3     | USB 2.0, GPIO, USIM        | LTE modem without onboard SIM holder uses external enclosure SIM        |

The Mini PCI Express physical shape does not imply full PCIe/SPI signal routing on this product. Use supported USB models. The three drawings below are authoritative for pin numbering.

![Mini PCI Express slot 1 detailed schematic](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/mpcie-slot-1-schematic.png)

_RAKwireless — Mini PCI Express slot 1 detailed schematic._ ![Mini PCI Express slot 2 detailed schematic](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/mpcie-slot-2-schematic.png)

_RAKwireless — Mini PCI Express slot 2 detailed schematic._ ![Mini PCI Express slot 3 detailed schematic](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/mpcie-slot-3-schematic.png)

_RAKwireless — Mini PCI Express slot 3 detailed schematic._

Specific carrier connections from the datasheet:

| CM GPIO | Purpose                                                |
| ------- | ------------------------------------------------------ |
| 12, 13  | UART5, slot #1                                         |
| 2, 3    | I2C1, slot #1                                          |
| 17      | SX130x reset, slot #1                                  |
| 25      | GPS reset (slot #1 pin 23 on applicable concentrators) |
| 26      | PPS on slot #1 and #2 pin 19, applicable concentrators |
| 27      | WAKE with pull-up on slot #1 and #2 pin 13             |
| USIM    | External SIM lines, slot #3                            |

The onboard USB hub provides four downstream interfaces: three radio slots and one USB-to-RS485 path. Connecting the flash USB-C disables that hub and changes the CM into a USB device; this is normal during recovery but not a networking mode.

#### Compatible radio modules

The official [compatible hardware table](https://docs.rakwireless.com/product-categories/wisgate/rak7393/compatible-hardware/) lists these options for each of the three slots (subject to their signal differences):

| Module                             | Purpose / constraint                       |
| ---------------------------------- | ------------------------------------------ |
| RAK5146-USB                        | Sub-GHz LoRaWAN concentrator, optional GPS |
| RAK2287-USB                        | LoRaWAN concentrator, optional GPS         |
| RAK2247-USB                        | LoRaWAN concentrator                       |
| RAK8213 EG95-E/NA; EC25-E/AU mPCIe | Cellular; SIM routing according to slot    |
| Miromico mioty EdgeCard            | mioty base station card                    |
| Z-Wave.Me mPCIe                    | Z-Wave expansion                           |
| Mixtile Zigbee & Z-Wave mPCIe      | Additional smart-building radio            |
| RAK19713                           | Mini PCIe LoRa module                      |

All CM4/CM5 versions are listed as compatible, and a heatsink is recommended. The enclosure can be ordered with five external Type-N connectors; two iPEX-to-N pigtails are included per the compatibility page, while GPS/LTE/Wi-Fi/BT antennas may be on the antenna board. Inspect delivered hardware to distinguish external ports and internal antennas. A connector count is not a guarantee of included antennas or simultaneously usable radios.

For each RF path, label the radio, band, antenna connector, pigtail and intended antenna. Avoid tight bends, pinched coax and loose connectors. Keep antennas appropriately separated; comply with the radio's legal EIRP and local frequency plan. An increase in antenna gain may require reducing conducted TX power.

#### RTC, GNSS and serial port

The PCF85063AT RTC has a CR2032 socket. Disable unused CLKOUT to reduce consumption; alarm output can wake a halted CM or serve a configured watchdog. Inspect time synchronization after boot and after network reconnection. For a concentrator requiring GNSS via UART, use slot #1 and enable UART5 in the appropriate CM/all section of /boot/firmware/config.txt:

```ini
dtoverlay=uart5
```

Then disable console use on that UART and enable serial hardware, using the documented commands:

```bash
sudo raspi-config nonint do_serial_cons 1
sudo raspi-config nonint do_serial_hw 0
sudo reboot
```

Check actual port names (/dev/ttyAMA0 or /dev/ttyS0 are cited by RAK). Avoid consuming the same serial port with multiple programs. GNSS lock, PPS and accurate host time are separate checks; outdoor antenna visibility is essential.

### Software and downloads

![RAK7393 software stack and application architecture](https://images.docs.rakwireless.com/wisgate/rak7393/datasheet/rak7393-software-structure.png)

_RAKwireless — RAK7393 software stack and application architecture._

RAKPiOS is the factory Linux image based on Raspberry Pi OS, with platform drivers, Docker and RAK tooling. ConnectOS is a separate OpenWrt-based option for web-based gateway configuration. Do not apply RAK7289 WisGateOS 2 firmware to this device. Confirm the operating system and version before following a GUI or CLI procedure.

| Resource                                                                                                                                                                                                                                                                                        | Role                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [RAKPiOS image downloads](https://downloads.rakwireless.com/LoRa/Software_Firmware/RAKPiOS/) / [GitHub releases](https://github.com/RAKWireless/rakpios/releases) / [image and flashing guide](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/quickstart/) | Obtain current compatible image and platform-specific instructions |
| [RAKPiOS service management](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/service-management/)                                                                                                                                                           | Docker, packet forwarders, LNS, service tools                      |
| [RAKPiOS mioty management](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/mioty/)                                                                                                                                                                          | EdgeCard configuration and backend connectivity                    |
| [ConnectOS installation](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/installation)                                                                                                                                                                    | Alternative OS flashing                                            |
| [ConnectOS documentation](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/)                                                                                                                                                                               | Web UI setup, gateway services                                     |
| [Raspberry Pi usbboot](https://github.com/raspberrypi/usbboot)                                                                                                                                                                                                                                  | rpiboot tool for eMMC                                              |
| [Raspberry Pi Imager](https://www.raspberrypi.com/software/)                                                                                                                                                                                                                                    | Flash compressed OS image                                          |
| [RAKWireless mioty-cli](https://github.com/RAKWireless/mioty-cli)                                                                                                                                                                                                                               | Open source mioty management utility                               |
| [Battery Plus Python examples](https://github.com/RAKWireless/wisblock-python/tree/master/power-supply/rak9155)                                                                                                                                                                                 | Read external power status using RS485                             |

Download links are manufacturer or upstream locations; verify image release, card firmware and regional configuration before flashing. No binary contents were audited in this article.

### Getting started: first boot and networking

#### Bench setup

1. Record device label and purchase option; photograph card labels and antenna ports before installation. Confirm an installed CM and working storage. Check concentrators, EdgeCard, modem/SIM, coax and correct antennas.
2. Connect Ethernet to a trusted DHCP LAN. Attach one power source. The OS is preinstalled on standard supplied configurations; give the first boot enough time to finish.
3. Find the address from DHCP leases under rakpios, via mDNS rakpios.local, or from the network page on a fitted OLED if available. Use SSH from the same LAN.
4. Change the initial password immediately, record the assigned IP/address, update keys and restrict management access to a trusted subnet.

```bash
ssh rak@rakpios.local
```

The factory username is rak and initial password is changeme. Its first login requires replacing the password. sudo subsequently requests your new password. Do not expose an uncommissioned gateway to the public Internet. If mDNS is unavailable, use the DHCP-assigned IP; if Ethernet does not work, consult the [RAKPiOS Wi-Fi AP fallback](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/tools).

Run this baseline diagnostic before adding software:

```bash
cat /etc/os-release
uname -a
hostnamectl
ip -brief address
ip route
nmcli device status
lsusb
df -h
free -h
timedatectl
docker version
```

Expected result: valid LAN address/default route, intended radio USB devices, enough space and accurate time. Retain baseline output with identifying details redacted when sharing.

#### Reinstall RAKPiOS or flash a replacement CM

Reinstallation erases the target; export provisioning, application volumes and network settings or make a storage backup first. Download the current image matching the platform. The official quick start gives an example 20260807-rakpios-1.0.0-arm64-lite.img.xz; use the release that is appropriate to your deployment.

* For CM4/CM5 Lite: write the image to a reliable microSD card (manufacturer recommends at least 8 GB), verify the write in Raspberry Pi Imager or Etcher, then install with power removed.
* For a non-Lite module: its eMMC is the target; the SD slot will not substitute for onboard storage.

![RAK7393 flash switch and Type-C flash connector locations](https://images.docs.rakwireless.com/wisgate/rak7393/quickstart/type-c-port-and-flash-switch-location.png)

_RAKwireless — RAK7393 flash switch and Type-C flash connector locations._

For eMMC, move the RAK7393 flash switch right, away from the Type-C flash port, with the device off. Connect the host via a data-capable Type-C cable and power on in flash mode. Run official rpiboot (Windows installer, macOS build, or Linux). Raspberry Pi OS may provide the packaged tool:

```bash
sudo apt update
sudo apt install rpiboot
sudo rpiboot
```

On other supported Linux hosts, use the usbboot build instructions in the upstream repository. Verify the newly enumerated drive is the Compute Module, not your computer disk. Use Imager's custom image option or Etcher, select the correct target, flash and verify. Disconnect flash USB, return the switch to normal boot, then power cycle. First boot can expand storage and reboot automatically when applying board overlays. If no flash drive appears, check switch, USB cable, power and host driver; no need to replace firmware simply because a DHCP lease was missing.

#### Ethernet and static addressing

NetworkManager manages profiles. Ethernet eth0 starts as DHCP client. A reservation on your router is usually safer than configuring static IP on a gateway remotely. To make a static profile, select an unused address outside the DHCP allocation, and retain a local recovery path.

Example (replace subnet and DNS with your site's values):

```bash
nmcli con show
sudo nmcli con add type ethernet con-name gateway-static ifname eth0 \
  ipv4.method manual ipv4.addresses 192.168.10.50/24 \
  ipv4.gateway 192.168.10.1 ipv4.dns 192.168.10.1
sudo nmcli con up gateway-static
ip -brief address
ip route
```

If using a .nmconnection file in /etc/NetworkManager/system-connections/, set ownership root:root and permissions 600, reload profiles, then activate or reboot as appropriate. Do not overwrite an active profile without a backup. Confirm a route and DNS lookup, not merely link LEDs.

#### Wi-Fi backhaul

Wi-Fi is available only on wireless CM variants with the appropriate antenna. Test while Ethernet remains available.

```bash
nmcli device wifi list
sudo nmcli --ask device wifi connect "YourSiteSSID" ifname wlan0
nmcli device status
ip -brief address
```

Use WPA credentials from your site and don't print passwords in logs. NetworkManager route metrics control preferred paths; lower metrics normally have precedence. Test failover by observing the actual default route with Ethernet disconnected and restoring after validation. For a manual Wi-Fi profile specify type wifi, interface wlan0, SSID, WPA-PSK security, automatic IPv4/IPv6 and the desired route metric. Restrict file permissions to root.

#### LTE and cellular modem configuration

Select a modem for the installation country's carrier bands. The official quick start lists EC25-E (Europe/MEA/parts of Asia), EC25-AU (Australia/NZ/Latin America), EG95-E (Europe/MEA/parts of Asia), and EG95-NA (North America). The RAK8213 variant can include these regional module options; check actual SKU and carrier requirements rather than assuming roaming.

1. With power off, use slot #3 for modems relying on the external SIM socket. Slots #1/#2 require the modem's own SIM holder. Install compatible LTE antenna(s) and activated SIM according to its instructions.
2. Boot and inspect ModemManager. If no modem is detected, check slot, power, USB mode and module identity before editing APN.
3. Obtain the exact APN from the carrier including any PIN, username/password and IP-family requirements.
4. Create a profile and activate it. Replace YOUR\_APN with your actual APN; a connection profile UUID is generated locally, not obtained from the SIM card.

```bash
mmcli -L
nmcli device status
sudo nmcli con add type gsm ifname "*" con-name gateway-lte apn YOUR_APN
sudo nmcli con up gateway-lte
ip -brief address
ip route
```

For the file-based approach, define type=gsm, set the modem interface (the guide illustrates cdc-wdm0), \[gsm] apn to your value, and IPv4/IPv6 method=auto; use a unique connection UUID and root-only permissions. For 1NCE the documented example is iot.1nce.net. In successful setups an interface such as wwan0 obtains an IP; exact name may differ. Test actual DNS/TLS reachability and server traffic, and test fallback while preserving an alternate management path. Cellular NAT may prevent incoming SSH; use a site-approved VPN rather than public exposure.

#### Battery Plus monitoring via RS485

The Kway power connector also carries RS485. The onboard TP8485E/CH341 path is connected using USB. Linux port numbering can shift with other USB devices; RAKPiOS supplies /dev/ttyWB0 as the intended stable alias. To identify it:

```bash
ls -l /dev/ttyWB0 /dev/serial/by-id/ 2>/dev/null
sudo dmesg | grep -i ch341
```

Use the [RAK9155 Python sample](https://github.com/RAKWireless/wisblock-python/tree/master/power-supply/rak9155) after verifying the attached Battery Plus protocol and port. Log state of charge, voltage and timestamps and set non-destructive alarm thresholds appropriate to the battery variant. Avoid sending write commands unless you have confirmed the device protocol. Simulate a loss of backhaul, not an uncontrolled power interruption, during initial data-path testing.

### Deploy LoRaWAN and mioty services

#### RAKPiOS container deployment

![RAKPiOS container deployment flow](https://images.docs.rakwireless.com/software-apis-and-library/rakpios/rakpios/service-management-flow.svg)

_RAKwireless — RAKPiOS container deployment flow._

The manufacturer [service management guide](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/service-management/) describes the current service catalogue and notes legacy 0.9.x Portainer scripts differ from 1.0.0. Launch:

```bash
rakpios-cli
```

![RAKPiOS service deployment menu](https://images.docs.rakwireless.com/software-apis-and-library/rakpios/rakpios/rakpios-cli/rakpios-cli-main-menu.png)

_RAKwireless — RAKPiOS service deployment menu._

Choose Deploy services, select a service and edit its advertised environment variables, then start it. Record the Notes panel containing URL, default credentials and, for a forwarder, gateway EUI. The first pull requires Internet access. Use List services to inspect start/stop/remove and follow logs. Portainer CE is deployed from the same catalogue; set a new administrator password. The docker group grants powerful host access, so do not grant it indiscriminately. Back up persistent volumes and don't remove them when testing updates.

![RAKPiOS curated service selection](https://images.docs.rakwireless.com/software-apis-and-library/rakpios/rakpios/rakpios-cli/rakpios-cli-deploy-services.png)

_RAKwireless — RAKPiOS curated service selection._

![RAKPiOS running service inventory](https://images.docs.rakwireless.com/software-apis-and-library/rakpios/rakpios/rakpios-cli/rakpios-cli-list-service.png)

_RAKwireless — RAKPiOS running service inventory._

![Portainer application template catalogue](https://images.docs.rakwireless.com/software-apis-and-library/rakpios/rakpios/portainer/portainer-app-template.png)

_RAKwireless — Portainer application template catalogue._

The catalogue includes UDP Packet Forwarder, LoRa Basics Station, ChirpStack v3/v4, The Things Stack LNS, Helium gateway-rs, mioty BSSCI, Mosquitto, Node-RED, Grafana, InfluxDB, ThingsBoard, OPC-UA, databases, VPN tools and other edge services. See the [full list](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/service-management/#services-available). Deploy only required services to avoid conflicting ports, resource contention and unnecessary attack surface.

#### LoRaWAN first packet

1. Inventory the concentrator model and radio band; ensure the host sees it and the firmware/forwarder matches USB hardware.
2. Choose one forwarder for the radio: Basics Station for a TLS-capable LNS connection, or UDP if required by a trusted local server. Do not run two processes on the same concentrator. Configure region, channels and radio mapping according to the selected forwarder's variables.
3. Register the gateway EUI on the chosen network server (e.g. The Things Stack or ChirpStack), set the server endpoint and credentials or TLS trust as required, and start the forwarder. For standalone use deploy the appropriate LNS stack as well.
4. Confirm gateway online / Last seen, then provision a known-good LoRaWAN endpoint with matching frequency plan, unique DevEUI and correct JoinEUI/AppKey. Send an uplink; confirm in server live events and examine RSSI/SNR, frequency and application data. On multi-radio setups test each radio with a corresponding band endpoint.
5. Use a low-risk confirmed/downlink test only after normal uplink reception is established. Check logs, not only UI status. Record network configuration, software versions and result.

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker logs --tail 100 CONTAINER_NAME
```

Replace CONTAINER\_NAME with the running forwarder name. See [The Things Stack gateway documentation](https://www.thethingsindustries.com/docs/hardware/gateways/) and [ChirpStack documentation](https://www.chirpstack.io/docs/). For a simpler fixed-function gateway reference, see [RAK7289V2 engineering guide](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md); its OS procedures are not interchangeable.

#### mioty base station commissioning

mioty's telegram-splitting PHY uses multiple short transmissions across time and frequency, rather than ordinary LoRaWAN framing. When a Miromico Miro EdgeCard is installed, it runs its own Linux and licensed base-station software behind a USB point-to-point network link. The general mioty documentation depicts other WisGate Connect hardware too: use this article's **RAK7393-specific** slot and enclosure data.

RAKPiOS 0.9.1 and newer include mioty-cli per the official [EdgeCard manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/mioty/). Two card firmware generations are documented: older pre-BSM 5.1 managed by SSH/SCP; BSM 5.1/BSSCI 1.1.0 or later managed through HTTP configuration API. The tool detects the generation. Run help before version-specific commands.

```bash
mioty-cli version
mioty-cli
mioty-cli setup
mioty-cli up
mioty-cli --verbose status
mioty-cli getall
```

The setup command establishes the host connection and routing/firewall rules. The status command applies to the newer family. Use getall for device/base station configuration and save a secured snapshot before modifying settings. For newer cards check mode, then choose base station only when intended; older cards instead use start/stop:

```bash
# BSM 5.1 / BSSCI 1.1.0 and newer only
mioty-cli mode
mioty-cli mode bs
mioty-cli status
# For the older card family, use mioty-cli start if required.
```

Configure the service-center address, port, identity, security material and regional band using the parameter names shown by your firmware and backend. The official tool supports get/set, cert (certificate file), dashboard on/off (tunnel), credentials, restart and reset; do not run reset or switch mode on a production card unless you have a restoration plan. Treat any displayed keys or credentials as sensitive. Service-center operation, local vs remote SC and firmware update workflows are family-specific; follow the [full mioty manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rakpios/mioty/) rather than substituting unverified command names.

Acceptance test: register a compatible mioty sensor with the chosen service center, send a known telegram and confirm receipt, decoded value, timestamp and endpoint identity. Then send an independent LoRaWAN uplink without stopping the mioty service. Both paths must work with correct credentials and matching antennas. If LTE is supplied, test both through that backhaul. Save logs with secret fields removed.

#### ConnectOS alternative

For a web-first workflow, flash only a compatible release using [ConnectOS installation](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/installation). After boot, follow the official Web UI setup for network/management access and change credentials. Configure concentrator through [Concentrator](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/concentratord) and choose appropriate MQTT, UDP or BasicStation forwarding. The [Docker interface](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/docker) deploys applications; [mioty setup](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/mioty) is for compatible cards; [Gateway Mesh](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/connectos/gateway-mesh) is an optional means of extending network coverage. The menu and compatible services depend on version; do not mix RAKPiOS terminal commands with an OpenWrt image without checking compatibility. Establish a first-packet baseline on each protocol after switching OS.

### Outdoor installation

#### Pole or wall mounting

The [official mounting guide](https://docs.rakwireless.com/product-categories/wisgate/rak7393/assembly-guide/) gives detailed installation figures. Verify pole and structure load rating and follow safe local work-at-height practices. Prepare the cable run, grounding scheme and surge protection before mounting.

1. Fix the bracket to the rear of the enclosure with four M6 × 12 screws. ![Enclosure bracket attachment](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/fix-the-bracket-to-the-enclosure.png)

_RAKwireless — Enclosure bracket attachment._ 2. Fit the pole clamps using the specified nuts, bolts and washers. Standard brackets fit 50–100 mm poles; larger poles require suitably rated separately sourced steel bands. ![Pole clamp fitting](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/position-and-secure-the-pole-clamps-around-the-pole.png)

_RAKwireless — Pole clamp fitting._ 3. Hang the enclosure and secure it with the two M6 × 12 fasteners; inspect stability, clearance and access for maintenance. ![Gateway fixed to pole](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/fix-the-enclosure-to-the-pole.png)

_RAKwireless — Gateway fixed to pole._

#### Power, PoE and cable glands

For DC use the manufacturer diagram above and verify the mating Kway pinout. For PoE connect gateway Ethernet to the injector's PoE port, then LAN port to network, and only then energize the injector. Do not power the DC connector in parallel.

![Active PoE adapter wiring](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/poe-adapter.png)

_RAKwireless — Active PoE adapter wiring._

Seal exposed Ethernet gland and antenna connections using the official procedure. Clean/dry the surface, wrap initial PVC tape (half-width overlap, covering about 10 mm beyond the connector); then use 50 cm of stretch waterproof tape stretched as described by RAK, three overlapping layers. Finish with three PVC layers with half-width overlap, fully covering connector ends. Arrange drip loops; inspect strain relief and keep unused entries sealed. Follow connector/gland manufacturer torque and sealing instructions.

![Initial PVC layer](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/wrap-with-pvc-tape.png)

_RAKwireless — Initial PVC layer._ ![Waterproof sealing tape](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/wrap-with-waterproof-tape.png)

_RAKwireless — Waterproof sealing tape._ ![Final PVC sealing layers](https://images.docs.rakwireless.com/wisgate/rak7393/assembly-guide/final-pvc-wrapping.png)

_RAKwireless — Final PVC sealing layers._

Use properly rated N-female to N-male lightning arrestors on external antenna terminals as recommended. RAK recommends 10 AWG or better grounding conductors for arrestors and enclosure terminal, tied into site grounding. Have a qualified installer design grounding, bonding, entry surge protection and local lightning protection; this is not a substitute for electrical code. Avoid outdoor maintenance when lightning risk exists.

### Troubleshooting and FAQs

| Symptom                                       | Check in order                                                                                                  |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| No boot or intermittent resets                | Single source, correct polarity/802.3at budget, connector, cable drop, flash switch normal, CM storage and heat |
| No DHCP lease                                 | Link LEDs/router DHCP, Ethernet cable, static profile conflict; fallback AP or local debug                      |
| SSH unreachable                               | Correct IP, same VLAN, host firewall, mDNS support; do not expose default password                              |
| eMMC not detected                             | Correct flash USB-C and switch, data cable, power, rpiboot driver; Lite has no eMMC                             |
| Radio not enumerated                          | USB model (not SPI-only), slot, flash cable disconnected, module seating and power                              |
| GNSS missing                                  | GNSS-capable hardware and correct slot, UART5 overlay, serial console disabled, antenna view and PPS            |
| LTE modem appears but no data                 | SIM slot mapping, SIM activation/PIN, APN, region/carrier, antenna signal, route, DNS                           |
| LoRaWAN gateway offline                       | Server endpoint/DNS/TLS/time, EUI, forwarder logs and backhaul                                                  |
| Gateway online but no endpoint joins          | Region/channel mismatch, antenna, device credentials, class/frequency plan                                      |
| mioty-cli unavailable                         | OS/version, executable PATH, exact card presence; check supported card family                                   |
| mioty base station online but telegram absent | Regional band, sensor registration, SC identity/certificates, host card routing, backend logs                   |
| Only one protocol works                       | Inventory cards/antennas, check concurrent services, USB enumeration, thermal/power, backend routes             |
| RS485 device missing                          | /dev/ttyWB0 alias, CH341 logs, proper Kway pinout and compatible Battery Plus protocol                          |
| Disk filling                                  | docker df, log rotation and database retention; back up volumes before cleanup                                  |
| Water or surge damage                         | De-energize and inspect professionally; don't reuse visibly damaged connectors or seals                         |

**Does every RAK7393 support mioty?** The carrier supports the EdgeCard, but a LoRaWAN-only bundle does not magically implement mioty in software. Select the mioty option, install supported radio hardware, and configure an appropriate service center.

**Can I use the gateway without a cellular SIM?** Yes, using Ethernet or optional Wi-Fi. A variant with no LTE hardware cannot establish cellular backhaul.

**Is it a LoRaWAN network server?** It can run a compatible LNS locally, or forward packets to a remote LNS. A forwarder alone is not an LNS.

**Can I power it from PoE and DC simultaneously for redundancy?** No. The manufacturer explicitly specifies single-source operation. Use a separately engineered upstream power system.

**Can I install a generic SPI or PCIe card?** Do not infer bus support from the socket shape. Check the three signal schematics and supported hardware list.

**What should be retained for handover?** Radio/CM inventory, OS/component versions, network and server profiles, acceptance test logs, link metric and backup/restore procedures. Record mounting, grounding, and RF paths; keep passwords and keys in an approved secret store.

### Resources, source coverage and validation

| Official RAK7393 chapter                                                                                            | Coverage in this engineering guide                                                 |
| ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Product overview](https://docs.rakwireless.com/product-categories/wisgate/rak7393/overview/)                       | Platform, variants, software and deployment designs                                |
| [Quick start](https://docs.rakwireless.com/product-categories/wisgate/rak7393/quickstart/)                          | Power, login, OS recovery, Ethernet/Wi-Fi/LTE, RS485                               |
| [Assembly/mounting](https://docs.rakwireless.com/product-categories/wisgate/rak7393/assembly-guide/)                | Brackets, engineering drawings, weatherproofing, surge protection                  |
| [Compatible hardware](https://docs.rakwireless.com/product-categories/wisgate/rak7393/compatible-hardware/)         | CM and full radio compatibility table, antenna connectors                          |
| [Services](https://docs.rakwireless.com/product-categories/wisgate/rak7393/services/)                               | RAKPiOS deployment, mioty card, ConnectOS                                          |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7393/datasheet/)                             | Platform specifications, CM comparison, pinouts, USB, RTC, GNSS, schematic figures |
| [Manufacturer store](https://store.rakwireless.com/products/rak7393-wisgate-connect-outdoor-industrial-iot-gateway) | Hardware purchase configurations                                                   |

Additional support: [RAKwireless product hub](./), [RAK7268CV2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md), [RAK2287 gateway kit](rak-rak2287-lorawan-raspberry-pi-4-kit.md).

**Validation:** Document-based engineering review, 23 December 2026. Official diagrams are attributed and linked to RAKwireless assets. OpenELAB variant SKUs checked in store data. Physical mounting, RF performance, flashing, live network integration and environmental testing were not performed during writing. Commands are version-specific reference procedures and illustrative configuration examples; verify locally before production deployment.
