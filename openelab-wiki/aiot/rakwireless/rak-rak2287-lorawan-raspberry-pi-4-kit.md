---
keywords:
  - RAK2287
  - RAK2287 Raspberry Pi 4 kit
  - SX1302 LoRaWAN gateway
  - RAK2003 HAT
  - ChirpStack
  - The Things Network
  - LoRaWAN gateway setup
description: >-
  Build a RAK2287 SX1302 LoRaWAN gateway with Raspberry Pi 4: pinout, RF and
  power specs, firmware, TTN, ChirpStack, network setup and troubleshooting.
---

# RAK2287 WisLink LPWAN Concentrator Raspberry Pi 4 Kit Engineering Guide

[OpenELAB RAK2287 concentrator module](https://openelab.io/products/rakwireless-rak2287-lorawan-gateway-concentrator) — check whether the listed variant is SPI or USB and whether it has GPS. This guide covers the manufacturer Raspberry Pi 4 kit configuration; the linked store product is the **concentrator module** (observed EU868 USB GPS SKU Rak-515009, with SPI GPS and 915 MHz selections), and does not by itself establish that a Pi, HAT, antennas or card are included.

The RAK2287 is a Semtech SX1302 multi-channel LoRaWAN concentrator on a 52-contact Mini PCIe-format board. With a compatible host, RF antennas and software, it receives LoRaWAN frames from battery-powered devices and relays them to a LoRaWAN network server. A Raspberry Pi 4 plus RAK2003 Pi HAT provides an economical platform for a private gateway, an educational lab, or a field prototype. It is neither a standalone gateway nor an end device: the Linux host supplies networking, timing configuration, packet forwarding and, optionally, an embedded network server.

![RAK2287 WisLink LPWAN Concentrator](https://images.docs.rakwireless.com/wislink/rak2287/rak2287.png)

_RAK2287 WisLink LPWAN Concentrator — RAKwireless,_ [_official overview_](https://docs.rakwireless.com/product-categories/wislink/rak2287/overview/)_._

**Document scope:** RAK2287 SPI and USB board families, GPS-equipped and non-GPS versions; Raspberry Pi 3B+/4 reference setup; RAK's documented precompiled image and older bundled ChirpStack interface. Commands are source-reviewed, not hardware-tested by OpenELAB. Menus and default credentials below apply to the documented RAK image; check your exact installed version before using them. Reviewed 23 December 2026.

## 1. Choose the right RAK2287 configuration

### Board variants

RAK's ordering nomenclature is RAK2287-XY, where X defines the electronics and Y defines the regional RF variant. Do not infer radio compatibility from the Mini PCIe form factor.

| X suffix | SX1302 | STM32L412Kx | GNSS ZOE-M8Q | Host data interface |
| -------- | ------ | ----------- | ------------ | ------------------- |
| S        | Yes    | No          | Yes          | SPI                 |
| M        | Yes    | No          | No           | SPI                 |
| A        | Yes    | Yes         | Yes          | USB                 |
| C        | Yes    | Yes         | No           | USB                 |

Check the actual board label, host wiring, and antenna frequency before ordering. Mini PCIe-shaped cards can use different electrical signals; a generic PCIe slot or laptop adapter does not guarantee the required power, SPI, reset, USB or GNSS routing. The official setup uses the RAK2003 HAT. For custom carriers, use the reference schematic and the exact variant pinout.

### System architecture and applications

```
LoRaWAN sensor / actuator
     |  sub-GHz LoRa radio
RAK2287 (SX1302 + 2 x SX1250)
     |  SPI or USB, according to module
Raspberry Pi 4 + compatible HAT
     |  Ethernet / Wi-Fi, packet forwarder
     +--> The Things Stack (remote)
     +--> ChirpStack (local or remote)
              |  application integration
         MQTT / webhook / dashboard
```

The concentrator simultaneously listens on several channels and spreading factors. The SX1302 provides ten programmable reception paths, an 8×8 packet detector, eight SF5–SF12 and eight SF5–SF10 LoRa demodulators, plus a fast LoRa demodulator at 125/250/500 kHz and a (G)FSK demodulator. It can demodulate up to 16 packets concurrently under applicable conditions. The vendor mentions a moderate-interference deployment density of up to 500 nodes/km²; actual capacity depends on airtime, collision rate, traffic patterns and regulatory limits, not merely the number of demodulators.

Good use cases include submeters, room occupancy telemetry, environmental sensors, research testbeds, campus sensor networks and LoRaWAN application development. For a managed fleet with integrated LTE, enclosure and turnkey management, consider a finished WisGate gateway such as [RAK7268CV2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md).

## 2. Hardware reference and RF specifications

![RAK2287 Board Overview](https://images.docs.rakwireless.com/wislink/rak2287/datasheet/board-overview.jpg)

_RAK2287 Board Overview — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)_._

![RAK2287 Block Diagram](https://images.docs.rakwireless.com/wislink/rak2287/datasheet/block-diagram.png)

_RAK2287 Block Diagram — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)_._

| Parameter                       | Vendor specification                                       |
| ------------------------------- | ---------------------------------------------------------- |
| Baseband / RF front ends        | Semtech SX1302 / two SX1250                                |
| Connector                       | 52-pin Mini PCIe form factor                               |
| Nominal power                   | 3.3 V DC; operating range 3.0–3.6 V                        |
| TX output capability            | Up to 27 dBm (regional limits may require less)            |
| Typical sensitivity             | −139 dBm, SF12, 125 kHz                                    |
| RF connector                    | u.FL, nominal 50 Ω; J1 LoRa TX/RX                          |
| GNSS                            | ZOE-M8Q on equipped variants; UART/I²C, PPS                |
| Board dimensions                | 30 × 50.96 mm; thickest point 10.5 mm                      |
| Mass                            | 16.3 g                                                     |
| Operating / storage temperature | −40 to +85 °C for module; host/enclosure limits may differ |
| TX current at 27 dBm, 3.3 V     | 511–513 mA; 512 mA typical                                 |
| RX current, TX disabled         | 70–101 mA; 81.6 mA typical                                 |

### Regional frequency options

| LoRaWAN region | Typical market                                |
| -------------- | --------------------------------------------- |
| EU868 / EU433  | Europe (choose lawful locally available plan) |
| US915          | North America                                 |
| AU915          | Australia                                     |
| AS923          | Applicable Asian regional subplan             |
| KR920          | South Korea                                   |
| IN865          | India                                         |
| CN470          | China                                         |

A regional parameter selected in software does not convert the RF front end or antenna to a different physical band. For US915 and AU915, also align the channel sub-band on the end-device and server. Set country, power and antenna gain to comply with the deployment's regulations. For current plan definitions check [The Things Network frequency plans](https://www.thethingsnetwork.org/docs/lorawan/frequency-plans/).

### Receiver sensitivity by modulation

| Bandwidth (kHz) | SF | Typical sensitivity (dBm) |
| --------------- | -- | ------------------------- |
| 125             | 12 | −139                      |
| 125             | 7  | −125                      |
| 250             | 7  | −123                      |
| 500             | 12 | −134                      |
| 500             | 7  | −120                      |

Higher SF can improve sensitivity but lengthens airtime. Received strength and SNR depend on the whole link, antenna installation, interference and path loss. These are module laboratory values, not a promise of a particular distance.

### Full pin mapping for carrier integration

![RAK2287 Pinout Diagram](https://images.docs.rakwireless.com/wislink/rak2287/datasheet/pinout2.png)

_RAK2287 Pinout Diagram — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)_._

This consolidated mapping is grouped by function, rather than by the conventional Mini PCIe pin names. Pins within each group below are individually enumerated, including the unused contacts. Always use the variant-specific datasheet for final circuitry.

| Contact number(s)                                             | RAK2287 signal     | Function / design note                                   |
| ------------------------------------------------------------- | ------------------ | -------------------------------------------------------- |
| 2, 24, 39, 41, 52                                             | 3V3                | Main DC rail                                             |
| 4, 9, 15, 18, 21, 26, 27, 29, 34, 35, 37, 40, 43, 50          | GND                | Ground return                                            |
| 6                                                             | GPIO(6)            | SX1302 bidirectional GPIO                                |
| 13                                                            | MCU\_NRESET        | Reserved, normally unconnected                           |
| 19                                                            | PPS                | GNSS time-pulse output; leave open if unused             |
| 22                                                            | SX1302\_RESET      | Active high; ≥100 ns reset pulse                         |
| 23                                                            | RESET\_GPS         | Active-low GNSS reset; leave open if unused              |
| 25                                                            | STANDBY\_GPS       | Active-low GNSS external interrupt; leave open if unused |
| 30, 32                                                        | I2C\_SCL, I2C\_SDA | Access to ZOE-M8Q GNSS                                   |
| 31                                                            | PI\_UART\_TX       | Host TX to GPS RX                                        |
| 33                                                            | PI\_UART\_RX       | Host RX from GPS TX                                      |
| 36, 38                                                        | USB\_DM, USB\_DP   | USB differential pair; 90 Ω differential impedance       |
| 45                                                            | HOST\_SCK          | SPI clock                                                |
| 47                                                            | HOST\_MISO         | SPI data toward host                                     |
| 49                                                            | HOST\_MOSI         | SPI data from host                                       |
| 51                                                            | HOST\_CSN          | SPI chip-select                                          |
| 1, 3, 5, 7, 8, 10, 11, 12, 14, 16, 17, 20, 28, 42, 44, 46, 48 | NC                 | Do not connect                                           |

SPI is synchronous full-duplex with SX1302 as slave; the GPS-equipped variant routes UART/I²C and pulse timing. GNSS is useful for time/location in supported gateway implementations, and is not necessary for ordinary uplink forwarding. Do not blindly connect 5 V logic. The datasheet's maximum table specifies −0.3 to 3.6 V for supply, reset, SPI and GPS\_PPS, and ≤3.6 V at USB data pins. It lists RF mismatch ruggedness of 10:1 VSWR as a stress limit, not a condition to operate antenna-free. The listed ESD limits are 1 kV HBM/CDM. Use ESD protection, dry handling and stable regulation; the board has no reverse-polarity or overvoltage protection. The manufacturer minimum reference supply design is **3.3 V / 1 A** for the module.

![Schematic Diagram of RAK2287](https://images.docs.rakwireless.com/wislink/rak2287/datasheet/schematic-diagram.jpg)

_Schematic Diagram of RAK2287 — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)_._

![RAK2287 Board Dimensions](https://images.docs.rakwireless.com/wislink/rak2287/datasheet/dimension.png)

_RAK2287 Board Dimensions — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)_._

Allow clearance for the heatsink, connector engagement, mounting screws and antenna pigtail bend radius; Pi CPU, regulator, case and peripherals impose additional thermal constraints. Reference [3D STEP file](https://downloads.rakwireless.com/3D_File/WisLink/PWB-RAK2287.stp) for mechanical CAD. See full [datasheet](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/) for exact mechanical tolerances, reference circuit and absolute limits.

## 3. Prepare the Raspberry Pi 4 gateway kit

### Required equipment

| Item                                                  | Why needed                             |
| ----------------------------------------------------- | -------------------------------------- |
| RAK2287 (correct interface and regional model)        | RF concentrator                        |
| Raspberry Pi 4 (Pi 3B+/4 supported by RAK image)      | Host Linux system                      |
| Matching RAK2003/RAK2287 Pi HAT and two module screws | Electrical and mechanical connection   |
| Correct-frequency LoRa antenna with pigtail           | Safe RF operation; attach before power |
| GNSS antenna with u.FL pigtail, if equipped           | GNSS reception                         |
| 16 GB or larger microSD and reader                    | RAK image storage                      |
| Pi-rated regulated supply                             | Pi4 USB-C, host + peripherals demand   |
| PC and Ethernet cable or Wi-Fi                        | Flashing and configuration             |
| A known-good LoRaWAN end device                       | End-to-end commissioning test          |

The official guide recommends at least 2 A for its reference setup. Choose the host manufacturer's recommended Pi4 power supply with sufficient headroom for the concentrator and any USB accessories. The board's 3.3 V supply specification is distinct from the 5 V host input. Avoid hot-plugging HATs or RF connectors.

## 4. Download and flash firmware

The manufacturer published a ready-to-flash Raspberry Pi image based on Raspbian; the datasheet lists v4.2.7R for Pi3B+/4. Check the actual downloaded release, not a similarly named image for SX1301 or a different adapter.

1. Download [RAK2287 firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK2287-Mini-PCIe/Firmware/RAK2287_Latest_Firmware.zip) from the official server. Extract the image if required by the writer.
2. Install [balenaEtcher](https://www.balena.io/etcher/). Back up the target microSD; flashing replaces its contents.
3. Insert the card into the reader. In Etcher choose the RAK image, then explicitly select the removable target drive by size.
4. Start flashing and wait for writing and validation to finish. Eject the card cleanly. A verification error warrants retry with a reliable card/reader.
5. Keep the original ZIP and version information for disaster recovery. On an old image keep the device on a trusted management network and assess software support before Internet exposure.

![Balena Etcher Software](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/2prerequisites/2.balena-etcher-software.png)

_Balena Etcher Software — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/installation-guide/)_._

Alternative for advanced integration: RAK's [rak\_common\_for\_gateway](https://github.com/RAKWireless/rak_common_for_gateway) repository contains configurator/installation scripts and support for different HAT and USB variants. Use its current README and release-specific OS dependencies; a fresh Raspberry Pi OS image is not automatically a configured LoRaWAN gateway.

## 5. Assemble the hardware and boot

1. Disconnect the Pi from power and use antistatic precautions. Locate the module's Mini PCIe edge connector and HAT slot.
2. Insert the concentrating board into the HAT slot at approximately 45°, seating all contacts evenly. Lower the board gently and fasten the two retaining screws.
3. Identify the LoRa and GPS connectors on the board. Align each u.FL plug squarely and press vertically into place; do not pull or lever the socket. LoRa belongs on the RF port; GPS only on equipped boards.
4. Verify the HAT 40-pin socket aligns with all GPIO header pins on the Pi. Fit with the proper orientation, no offset rows or bent pins.
5. Insert the flashed microSD into the Pi. Ensure the antennas are connected and the board is supported. Power through USB-C for Pi4, micro USB for compatible Pi3.
6. Allow a few minutes for first boot. Watch Pi power and activity indicators. Do not interrupt the first initialization.

![Assembly of the Concentrator and the HAT](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/2prerequisites/3.assembly-of-the-concentrator-and-hat.jpg)

_Assembly of the Concentrator and the HAT — RAKwireless,_ [_official installation guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/installation-guide/)_._

**Stop condition:** disconnected LoRa antenna, damaged RF connector, unexpected heat, power instability, or reversed/misaligned header. Remove power and correct the fault before testing.

## 6. First access over Wi-Fi or Ethernet

RAK's image defaults to AP mode. Find SSID `Rakwireless_XXXX`, join using `rakwireless`, then SSH to `192.168.230.1`. DHCP on this AP normally assigns your computer an address automatically.

![RAK2287 Raspberry Pi gateway access point](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/2prerequisites/4.wifi.png)

_RAK2287 Raspberry Pi gateway access point —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

For direct Ethernet, use the documented fixed gateway IP `192.168.10.10`. Connect directly using a network cable. Temporarily set the workstation IPv4 address to `192.168.10.20` and subnet mask `255.255.255.0` if compatible with your setup; do not use a duplicate address. On Windows select the Ethernet adapter properties, IPv4 properties, and specify the manual IP; restore DHCP later.

### SSH on Windows, macOS and Linux

Windows can use [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/), or the built-in OpenSSH client in modern Windows. macOS Terminal and Linux shells use the same commands. Choose exactly one address:

```bash
ssh pi@192.168.230.1
# or for a direct Ethernet setup:
ssh pi@192.168.10.10
```

Documented initial RAK image login: user `pi`, password `raspberry`. Do not expose this interface to the public Internet or reuse the default password. Verify the server fingerprint against the expected device if available. Newer images or self-installed systems may behave differently. Run:

```bash
sudo gateway-config
sudo gateway-version
```

The first command opens settings. The second identifies version and gateway EUI. Record the EUI as a 16-hex-character identifier; the registration on the server must match it exactly. This is a different identifier from the sensor's DevEUI.

![Gateway version and EUI output](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/3configuring-the-gateway/2.command-line.png)

_Gateway version and EUI output —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

## 7. Configure LoRaWAN frequencies, password and packet forwarding

![RAK gateway-config main menu](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/3configuring-the-gateway/1.configuring-options.png)

_RAK gateway-config main menu —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

| gateway-config option                  | Task                                           |
| -------------------------------------- | ---------------------------------------------- |
| 1 Set Pi Password                      | Replace default local SSH password immediately |
| 2 Set Up RAK Gateway LoRa Concentrator | Choose LoRaWAN server and region               |
| 3 Restart Packet Forwarder             | Apply changes / recover forwarding process     |
| 4 Edit Packet Forwarder Config         | Advanced changes in global\_conf.json          |
| 5 Configure WiFi                       | Manage AP, client and country                  |
| 6 Configure LAN                        | Static LAN and router addressing               |

Select option 1, approve the change, enter and confirm a unique password. Confirm a new SSH session before disconnecting the old one. Next select option 2 and choose TTN or ChirpStack. Frequency plan choices must match the actual radio SKU, country and server. Do not alter custom channel files until a known-good basic setup works; back up the current configuration first.

![Setup RAK Gateway LoRa concentrator menu](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/3configuring-the-gateway/6.choosing-setup-rak-gateway.png)

_Setup RAK Gateway LoRa concentrator menu —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

### TTN selection

Choose TTN and the exact frequency plan. The official screenshot displays the legacy menu; the modern server is The Things Stack v3. Check the actual destination configured in the packet forwarder and the correct regional cluster. See registration in section 9.

![TTN channel plan selection](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/3configuring-the-gateway/8.ttn-channel.png)

_TTN channel plan selection —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

### ChirpStack selection

Choose ChirpStack, select the regional channel configuration, then set the server destination. `127.0.0.1` selects the local server on the Pi; a separate LNS requires its real hostname/IP and matching forwarding protocol. The menu also provides an ADR configuration option. Adaptive Data Rate is beneficial for static nodes with stable links; evaluate the traffic and mobility requirements.

![Local ChirpStack default server address](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/3configuring-the-gateway/12.default-lora-ip.png)

_Local ChirpStack default server address —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

After a configuration change, restart the packet forwarder through its menu. Validate the LNS's gateway heartbeat and then a real uplink. A ping or SSH success alone does not establish LoRaWAN functionality.

## 8. Connect the gateway to a network

### Wi-Fi client operation

Open option 5 in gateway-config. In the RAK image, AP mode and client mode are mutually exclusive. Before switching, keep direct Ethernet access available so wrong Wi-Fi settings do not lock you out.

![Wi-Fi settings, AP and client modes](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/4connecting-to-a-network/1.configure-wifi.png)

_Wi-Fi settings, AP and client modes —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

1. Select Enable Client Mode/Disable AP Mode.
2. Use Add New SSID for Client Mode. Set Wi-Fi country according to the operating country, type the SSID exactly, then its key.
3. Reboot if requested and locate the LAN IP from your router's DHCP lease list. Confirm the Pi can reach the server. If the AP is retained for commissioning, use Modify SSID and Password for AP Mode to secure it.
4. To recover a failed Wi-Fi client setup, shut the Pi down, remove the microSD, open its accessible boot volume on a PC, create a file named exactly `rak_ap` (no extension, e.g. Windows Command Prompt `cd > rak_ap` while in that volume or use a file manager with extensions visible). Reinsert the card and boot. Reconnect to the RAK AP and repeat the configuration. This recovery marker is specific to RAK's image.

![Creating the RAK AP recovery marker on the SD card](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/4connecting-to-a-network/8.create-rak-ap.png)

_Creating the RAK AP recovery marker on the SD card —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)_._

### Ethernet to router

Select option 6 Configure LAN. Set a unique gateway static IP in the router's subnet (not in conflict with other addresses), then enter the LAN address of the router as gateway. Apply, then run `sudo reboot` if required by the image. Connect from the new IP. Check hostname/DNS and route before configuring external LNS. Use a reserved management address or DHCP according to the actual image/network policy.

```bash
ip addr
ip route
ping -c 3 <router-ip>
getent hosts <lns-hostname>
timedatectl
```

Replace bracketed placeholders with actual values. ICMP failure alone may signify filtering. Keep an administration connection available if changing network settings.

## 9. Connect to The Things Network / The Things Stack

1. Log in to the [TTN website](https://www.thethingsnetwork.org/) and open the appropriate The Things Stack console/region. Register a gateway; enter the exact gateway EUI from gateway-version, a unique gateway ID and a descriptive name.
2. Choose the gateway's real frequency plan and location/antenna placement if appropriate; review the privacy of publishing precise site coordinates.
3. RAK's historical TTN screenshots show an option for legacy packet forwarder; where available, select the compatible Semtech UDP forwarder. In current TTS deployments, use its current server settings and supported protocol. Legacy UDP is not encrypted or authenticated by itself; prefer a supported secure connection for production, or isolate it over a protected network.
4. Set the Pi's packet-forwarder endpoint and region as described in section 7. Confirm the server reports a recent gateway connection.
5. Create an application, enroll a LoRaWAN end device with its own DevEUI/JoinEUI/AppKey (OTAA), configure the same radio plan and trigger a join. Check server live data for join, uplink and decoded payload, and a downlink if applicable.

![Registering your gateway](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/5connecting-to-the-ttn/4.register-gateway.png)

_Registering your gateway — RAKwireless,_ [_official lorawan network server guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/)_._

![Gateway overview](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/5connecting-to-the-ttn/5.gateway-connected.png)

_Gateway overview — RAKwireless,_ [_official lorawan network server guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/)_._

Official UI images represent the manufacturer's documented legacy flow; consult [current The Things Stack gateway documentation](https://www.thethingsindustries.com/docs/hardware/gateways/) for the matching platform version. Never enter a node's DevEUI where the gateway EUI is requested. Do not share real AppKeys or network API keys.

## 10. Connect to ChirpStack (local or external)

### Built-in ChirpStack on the official Pi image

The manufacturer guide documents EU868 and the integrated ChirpStack as initial defaults. Set the correct RF region even if accepting the local LNS. From a computer able to reach the Pi, browse to `http://<gateway-ip>:8080`. The documented legacy image uses admin/admin; change this password immediately and do not expose this HTTP interface to untrusted networks.

![ChirpStack web-based UI](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/6connect-with-chirpstack/2.log-in.png)

_ChirpStack web-based UI — RAKwireless,_ [_official lorawan network server guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/)_._

Open Gateways, select `rak_gateway` where present, and confirm its Last seen value is recent. This validates the path from the local packet forwarder to the built-in server, not reception from an actual sensor.

![Last Seen Status](https://images.docs.rakwireless.com/wislink/rak2287/quickstart/6connect-with-chirpstack/4.last-seen.png)

_Last Seen Status — RAKwireless,_ [_official lorawan network server guide_](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/)_._

Create an application/device profile for the actual node (LoRaWAN MAC/Regional Parameters version), register its identifiers, set the OTAA credential, and test a live join and uplink. If installed software differs from the guide, use its own current UI and do not assume embedded ChirpStack v3 screens apply to v4.

### Independent ChirpStack deployment

Install [ChirpStack](https://www.chirpstack.io/docs/) on a separate server following its official versioned deployment guide. On the Pi choose ChirpStack and enter the server destination instead of loopback. Configure the appropriate Semtech UDP gateway bridge or other supported protocol in the server installation, add the EUI, align regional configuration and inspect incoming traffic. Restrict network access to required services; keep the network server and application integration secured. For MQTT-based telemetry, subscribe to the actual application event topics for your installed ChirpStack version, and never publish join keys into telemetry logs.

## 11. Practical verification lab: first wireless sensor uplink

Use a known regional LoRaWAN device such as [RAK7201](rak-rak7201-wisnode-iot-button-4k.md) (legacy product), or another compatible device. Begin at modest TX power with a safe antenna distance, avoid placing high-power transmitting antennas directly beside one another, and monitor the dashboard.

| Test                | Evidence you should save                                      |
| ------------------- | ------------------------------------------------------------- |
| Power + boot        | Linux login, no repeated resets or undervoltage               |
| Radio configuration | Selected region, hardware interface, concentrator startup log |
| LNS connectivity    | Gateway EUI and recent last-seen update                       |
| OTAA join           | Join request and accept, without exposing secrets             |
| First uplink        | Device EUI, fPort, frame counter, RSSI, SNR, payload          |
| Reboot persistence  | Gateway reconnects, no unexpected configuration loss          |
| WAN disruption      | Observe reconnect behavior and whether uplinks were lost      |
| Coverage            | Multiple points, SNR and RSSI, time and antenna placement     |

Example acceptance record: an EU868 end device is registered as Class A OTAA, sends a documented payload, and the server shows an increasing frame counter on successive legitimate messages. Example only; check the actual node decoder. Use a sequence number to detect missed or duplicated events rather than judging reliability solely from one packet.

## 12. Diagnostics, maintenance and troubleshooting

Common Linux checks (service names depend on the RAK image; discover them first):

```bash
sudo gateway-version
ls /dev/spidev* 2>/dev/null
lsusb
ip -br addr
ip route
df -h
systemctl --type=service --all | grep -Ei 'rak|lora|chirp|packet'
# substitute the actual installed service name
sudo journalctl -u <packet-forwarder-service> -n 100 --no-pager
```

On an SPI build a missing spidev device warrants checking overlays/driver and host configuration; a USB build should enumerate the appropriate interface. Never change variant blindly. GPS no-fix indoors is common: match the correct GNSS antenna and place it where sky visibility is adequate. Verify GNSS port availability and time source before relying on timestamp-dependent functions.

| Symptom                                  | Likely issue / corrective sequence                                                                         |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Pi inaccessible after imaging            | Confirm image target, card verification, supply, boot activity, AP name and network adapter                |
| SSH rejects default password             | Previous password change or different image; consult local console/authorized recovery                     |
| AP disappeared after client setup        | Use wired management or documented rak\_ap marker                                                          |
| Host online, concentrator does not start | Cold-shutdown; inspect HAT seating, radio variant, SPI/USB enumeration, 3.3 V supply and logs              |
| Gateway EUI missing or mismatched        | Run gateway-version; use actual identifier on LNS                                                          |
| Gateway offline in LNS                   | Check DNS, route, server endpoint, transport support, firewall, region and service log                     |
| Gateway online, no join/uplinks          | Verify node and gateway bands/sub-band, antenna, node keys and network server profile; inspect packet logs |
| Joins intermittently                     | Check power, interference, RF path and channel-plan compatibility                                          |
| Weak signal                              | Inspect pigtail connection, antenna orientation, band, site attenuation; evaluate RSSI and SNR together    |
| No downlink                              | Check regional TX limits, radio mode, timing, RX parameters and server scheduling                          |
| Pi resets under radio activity           | Check host undervoltage and supply capacity, temperature, cabling, peripherals                             |
| GPS absent                               | Confirm GPS-equipped variant and antenna; test clear-sky behavior; do not assume all models have GNSS      |
| Disk full or corrupt                     | Check df, preserve logs/configuration, use reliable SD media; reflash backup if necessary                  |

Before updating, record board suffix, gateway EUI, network settings, RF plan, image version and server endpoint; export relevant LNS configuration separately, protect credentials and make a known-good card image using your approved process. Never disconnect power while writing an image. Keep Pi security patches, access control, secure management and recovery plans appropriate to the deployment. The manufacturer's image and its embedded server may be older than modern network server releases.

## 13. Downloads, reference files and official chapter index

| Resource                                                                                                                      | Purpose                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [RAK2287 product overview](https://docs.rakwireless.com/product-categories/wislink/rak2287/overview/)                         | Features, architecture and manufacturer resources                                                      |
| [Installation guide](https://docs.rakwireless.com/product-categories/wislink/rak2287/installation-guide/)                     | Required components, flash image, HAT assembly and antennas                                            |
| [Quick start](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)                                    | AP, Ethernet, SSH, gateway-config and recovery (all UI screenshots)                                    |
| [LoRaWAN network server guide](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/) | TTN registration and built-in/external ChirpStack                                                      |
| [Full datasheet](https://docs.rakwireless.com/product-categories/wislink/rak2287/datasheet/)                                  | Electrical ratings, pinout, radio performance, circuit, dimensions, variants and certification section |
| [Firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK2287-Mini-PCIe/Firmware/RAK2287_Latest_Firmware.zip)                 | Official Pi ready image; confirm version                                                               |
| [3D STEP model](https://downloads.rakwireless.com/3D_File/WisLink/PWB-RAK2287.stp)                                            | Carrier and case CAD integration                                                                       |
| [RAK gateway source code](https://github.com/RAKWireless/rak_common_for_gateway)                                              | Advanced installation and configuration                                                                |
| [ChirpStack docs](https://www.chirpstack.io/docs/)                                                                            | Current independent LNS                                                                                |
| [TTS gateway docs](https://www.thethingsindustries.com/docs/hardware/gateways/)                                               | Current server setup                                                                                   |

Manufacturer images embedded with attribution; further click-by-click legacy UI screenshots are available in the linked exact chapters. The manufacturer page does not supply separate certificate files in its displayed certification heading. Obtain model and band-specific compliance records from the supplier before a regulated deployment. Binary download links are manufacturer destinations; no binaries have been executed or independently checksummed by OpenELAB.

## 14. Frequently asked engineering questions

**Is a RAK2287 the same as an eight-channel finished gateway?** No. It provides the radio concentrator; a host, carrier, software, network connection and antennas are needed.

**Can I use a RAK2287 with Raspberry Pi 4?** Yes, with a compatible HAT and the correct RAK image/interface variant. Pi 3B+ is also listed for the reference image.

**Does RAK2287 support USB and SPI?** The order suffix determines the host transport. S/M are SPI; A/C are USB. GPS is present on S/A.

**Does it work without Internet?** A local ChirpStack deployment can provide local LoRaWAN operation, provided the devices and server are appropriately configured. External server modes require reachability.

**What RF distance can I expect?** No fixed range can be guaranteed. Perform a site survey using the correct antenna, actual node TX settings, region and terrain; record RSSI/SNR and delivery success.

**Where are certificates and mechanical dimensions?** Consult the official datasheet and STEP model; request the exact variant's certification if it is not published.
