---
description: >-
  Dragino PG1302 SX1302 LoRaWAN concentrator guide for Raspberry Pi, TinkerBoard
  and Orange Pi: pin mapping, power and antenna details, PG1302-PI variant,
  pre-built images, standalone draginofwd, Semtec
keywords:
  - Dragino PG1302
  - PG1302 concentrator
  - PG1302 Raspberry Pi
  - PG1302 SX1302
  - PG1302-PI
  - PG1302 specifications
  - PG1302 TTN setup
  - PG1302 Basic Station
  - PG1302 draginofwd
  - PG1302 GPS
  - SX1302 LoRaWAN concentrator
  - Dragino LoRa concentrator
  - PG1302 power supply
  - PG1302 troubleshooting
  - Raspberry Pi LoRaWAN gateway
---

# Dragino PG1302 SX1302 Concentrator: Raspberry Pi Setup, Semtech UDP and Basic Station

{% hint style="info" %}
**Exact model and host requirement.** This page covers the **Dragino PG1302**, a multi-channel SX1302 LoRaWAN concentrator board that plugs into a Raspberry Pi, TinkerBoard or Orange Pi using a Mini-PCIe edge connector and a host-specific converter board. The PG1302 is **not a standalone gateway**: it has no Linux processor, Ethernet port or enclosure of its own and needs a supported single-board computer with the right image or the `draginofwd` package. Dragino's order codes are **PG1302-XX** (board and LoRa antenna) and **PG1302-PI-XX** (adds the Raspberry Pi 3/4 converter PCB and screws). `XX` is `868` (EU868, IN865), `915` (US915, AU915, AS923, KR920) or `470` (CN470). The PG1302 uses a Semtech **SX1302** baseband with two SX1250 radios and supports 8 channels among many programmable demodulation paths; it is not an SX1276 single-channel module.
{% endhint %}

### What the PG1302 is — and what it is not

The PG1302 is a high-performance **LoRaWAN concentrator** designed to give a Raspberry Pi or similar Linux board multi-channel LoRaWAN gateway capability. Dragino describes it as suitable for building smart-metering and IoT networks with up to roughly 5,000 nodes per square kilometre in a moderately interfered environment, receiving simultaneously on random spreading factors and channels. The radio is based on the **Semtech SX1302**, with an SPI connection to the host, a Mini-PCIe mechanical interface and a converter board for the host's pinout. It receives up to −140 dBm and supports 3.3 V and 5 V host logic supplies through the converter.

![Dragino PG1302 SX1302 LoRaWAN concentrator board](https://wiki.dragino.com/assets/images/image-20220616085956-1-d33e934ec2459b406bc5a4b74e5156ef.jpeg)

_Dragino PG1302 SX1302 concentrator. The board carries two RF connectors — the left connector is for the optional GPS antenna and the right connector is for the LoRa antenna — plus a Mini-PCIe edge connector and status LEDs. Source: Dragino Documentation Center, PG1302 user manual._

What it is **not**:

* **Not a complete gateway.** There is no CPU, operating system, Ethernet jack, Wi-Fi radio or power regulator beyond what the host provides. The Raspberry Pi, TinkerBoard or Orange Pi supplies the network interface, Linux stack and packet forwarder.
* **Not a LoRaWAN network server.** It forwards packets to TTN, ChirpStack, AWS IoT Core, LORIOT or another LNS using Semtech UDP or Basic Station. It does not host a network server.
* **Not an outdoor product.** No IP rating, surge protection or enclosure is specified. Use an outdoor-rated enclosure, PoE splitter and antenna surge arrestor if the host must be mounted outside.
* **Not a plug-and-play HAT for every Pi.** The `PG1302-PI` converter board is documented for Raspberry Pi 3/4 form factors; Raspberry Pi 5 and other hosts need the correct pin mapping and software support confirmed against the current Dragino documentation.

### Supported hosts, variants and order information

| Order code or host            | What the manual documents                                                                | Notes                                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `PG1302-868`                  | 868 MHz board and LoRa antenna; 863–870 MHz                                              | Bands: EU868, IN865 (the manual's regional list also names RU864/KZ865 on the 868 Web page) |
| `PG1302-915`                  | 915 MHz board and LoRa antenna; 902–928 MHz                                              | Bands: US915, AU915, AS923, KR920                                                           |
| `PG1302-470`                  | 470 MHz board                                                                            | Band: CN470                                                                                 |
| `PG1302-PI-XX`                | PG1302, LoRa antenna, Raspberry Pi 3/4 converter PCB and mounting screws                 | The `-PI` suffix is the practical SKU for a Raspberry Pi build                              |
| Raspberry Pi 3B/3B+/4/4B/5/5B | Listed as supported hosts; pre-built Dragino image available for Pi 4 64-bit with Web UI | Pi 5 support depends on the current image and kernel; verify before buying                  |
| TinkerBoard 2/2S              | Listed as supported; install Dragino-FWD in the existing OS                              | No pre-built Web UI image is promised for these hosts                                       |
| Orange Pi PC / PC PLUS        | Listed as supported; install Dragino-FWD in the existing OS                              | Check the 32-bit vs 64-bit package and pin mapping                                          |

**Which one to buy.** For a Raspberry Pi 3 or 4, order `PG1302-PI-868` or `PG1302-PI-915`: the converter PCB is what maps the Mini-PCIe edge to the Pi header and is easy to omit if you order only the bare `PG1302`. For a Pi 5, TinkerBoard or Orange Pi, confirm with Dragino or the reseller which converter and image are supported for that exact board revision before purchase. A LoRa antenna is listed in both packages; a **GPS antenna is not** listed even though the manual documents GPS support — buy one separately if you need GPS timing or location.

### Official specifications

| Category                  | Specification from the PG1302 manual                                                                                                                              |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Baseband and radios       | Semtech SX1302 with SX1250 front end; multi-channel LoRaWAN concentrator                                                                                          |
| Sensitivity               | Up to −140 dBm                                                                                                                                                    |
| Channels and demodulation | 10 programmable parallel demodulation paths; simultaneous reception across channels and spreading factors (the manual's feature list gives the SX1302 capability) |
| Host interface            | Mini-PCIe edge connector; SPI for LoRa; converter board for Raspberry Pi 3/4                                                                                      |
| Host supply               | Supports 3.3 V and 5 V host interfaces; board power input documented as 5 V 1 A                                                                                   |
| Power consumption         | Less than 300 mA at 3.3 V (the manual links a separate detail test report)                                                                                        |
| Antenna connectors        | One I-PEX/u.FL connector for LoRa; a second connector for GPS (left = GPS, right = LoRa)                                                                          |
| LEDs                      | TX blinks on transmit, RX blinks on receive, Config is always on                                                                                                  |
| Operating temperature     | −40 to +80 °C                                                                                                                                                     |
| Supported hosts           | Raspberry Pi 3B/3B+/4/4B/5/5B, TinkerBoard 2/2S, Orange Pi PC/PC PLUS                                                                                             |
| Not published             | IP rating, enclosure, dimensions of the bare board, GPS antenna in the box, surge protection                                                                      |

### Specification conflicts and gaps

| Conflict or gap                                    | What the manual says                                                                                                | How to treat it                                                                                                                                                                           |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Power: 5 V 1 A versus "power the RPi with 5 V 3 A" | The interface table says the board takes 5 V 1 A; a hardware notice says to power the Raspberry Pi with 5 V 3 A     | They describe different loads: the board alone is specified at 1 A, while a Raspberry Pi plus concentrator plus USB devices needs a 3 A supply. Size the host supply for the whole system |
| GPS antenna missing from the packing list          | The manual documents GPS support and a GPS connector, but the PG1302 and PG1302-PI boxes list only the LoRa antenna | Buy a GPS antenna separately if GPS is required; do not assume it is in the box                                                                                                           |
| GPS connector order                                | The manual notes left = GPS, right = LoRa, but this is easy to reverse on a small board                             | Verify against the silkscreen and the installation photo before connecting an antenna                                                                                                     |
| EU868 list includes RU864/KZ865                    | The Web UI's 868 band description lists EU868, RU864, IN865 and KZ865                                               | These share the 863–870 MHz hardware range but have different regional parameters; choose the exact plan for the country                                                                  |
| I2C detection removed on newer boards              | The troubleshooting note says the `i2cdetect` check was removed because I2C was removed on the latest PG1302        | Do not rely on seeing address `60` on a current board; check SPI and the packet-forwarder log instead                                                                                     |
| Source placeholder in the gateway-EUI example      | The Semtech UDP example shows `b827ebxxxxbcffff` with `xxxx` as a placeholder                                       | Derive the EUI from the Pi's real `eth0` MAC: six hex bytes followed by `ffff`, with no colons                                                                                            |

### Retailer listings recorded in the workbook (18 December 2026)

| Retailer | Retailer SKU     | Price recorded                               | VAT treatment in the workbook | Interpretation                                                                             |
| -------- | ---------------- | -------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------ |
| Antratek | `PG1302-RPI-868` | €130.84 including VAT; €109.95 excluding VAT | Both figures recorded         | 868 MHz board with Raspberry Pi converter; confirm whether "RPI" maps to the `-PI` package |
| EXP-Tech | `PG1302-868`     | €92.90                                       | Price excludes VAT            | 868 MHz bare board; confirm whether the converter PCB and antenna are included             |

The Antratek and EXP-Tech codes are retailer conventions; Dragino's own codes are `PG1302-868` and `PG1302-PI-868`. Because the converter PCB is essential for a Raspberry Pi build, ask the seller explicitly whether the SKU includes it. Prices are 18 December 2026 workbook snapshots and exclude shipping and duties unless stated.

### Hardware installation and pin mapping

The PG1302 connects to the host through the Mini-PCIe edge and a converter board that breaks out SPI, power and ground to the Raspberry Pi header. Dragino documents the pin mapping and warns that the board is static-sensitive. Install it with the host powered off and unplugged, use standoffs and the supplied screws so the board cannot short against the HDMI or USB shells, and connect the LoRa antenna **before** applying power. Transmitting into an open connector can damage the RF front end.

![PG1302 pin mapping and host connector](https://wiki.dragino.com/assets/images/image-20240506170941-3-96be0263455899ca4c6ab83444c05955.png)

_PG1302 pin mapping to the host header. The SPI lines, 3.3 V/5 V supply and ground must match the host and converter board; the `-PI` package supplies the Raspberry Pi 3/4 converter PCB. Source: Dragino Documentation Center, PG1302 hardware section._

![PG1302 installed on a Raspberry Pi with antenna connections](https://wiki.dragino.com/assets/images/image-20220621104746-1-aa53423753d913c811abe8acdb760bd2.png)

_A PG1302 mounted on a Raspberry Pi. The LoRa antenna connects to the right-hand RF port and the optional GPS antenna to the left-hand port; the host is powered separately through its usual USB-C or micro-USB input. Source: Dragino Documentation Center, PG1302 installation section._

### Step-by-step: pre-built Raspberry Pi image

#### Step 1 — Flash the image

Dragino publishes a pre-built Raspberry Pi image, named in the manual as **`PG1302_for_Rpi4_64_with_webui`**, containing the OS, `draginofwd` and a Web UI. Download it from the PG1302 downloads section, write it to a microSD card with balenaEtcher, insert the card, connect Ethernet and power the Pi with a **5 V 3 A** supply as the hardware notice recommends.

![Flashing the PG1302 Raspberry Pi image with balenaEtcher](https://wiki.dragino.com/assets/images/1651744119133-233-5745ad9abb15320ddceb2599a10e5302.png)

_The Dragino PG1302 Raspberry Pi image being written with balenaEtcher. The pre-built image includes the packet forwarder and Web UI; TinkerBoard and Orange Pi users install `draginofwd` into their own OS instead. Source: Dragino Documentation Center, PG1302 section 4.2._

#### Step 2 — Find the Pi and log in

Connect the Pi's Ethernet port to a router, find its DHCP lease, and SSH to it. The default login is **root / dragino**; change it. The Web UI is available at the Pi's HTTP address with the same credentials. If the DHCP lease is not visible, use a serial console or the router's client list; the Pi image may also run a first-boot discovery service.

![PG1302 Raspberry Pi SSH console](https://wiki.dragino.com/assets/images/1651744193675-591-0068c481898e58239193c60680cd3d3d.png)

_Logging in to the PG1302 Raspberry Pi image over SSH. Default credentials are root / dragino; the console is the path to `raspi-config`, packet-forwarder files and service logs. Source: Dragino Documentation Center, PG1302 section 4.3._

#### Step 3 — Enable SPI and I2C and set the regional plan

Run `sudo raspi-config`, enable **SPI** and **I2C**, and reboot. Open the Web UI's **LoRa** page and select the frequency plan for the hardware band: 863–870 MHz plans for the 868 board, 902–928 MHz plans for the 915 board, CN470 for the 470 board. On a standalone install, the same choice is made by copying the regional file from `/etc/lora/cfg-302/` over `/etc/lora/global_conf.json`, for example `cp /etc/lora/cfg-302/EU-global_conf.json /etc/lora/global_conf.json`.

![PG1302 Web UI LoRa frequency page](https://wiki.dragino.com/assets/images/1651744554845-970-53365c0f5e6269f8fb9d3a2d9c383873.png)

_The PG1302 Web UI LoRa page on the pre-built Raspberry Pi image. The frequency plan must match the board's RF filter; changing it in software does not convert an 868 MHz board into a 915 MHz one. Source: Dragino Documentation Center, PG1302 section 4.4.2._

#### Step 4 — Read the gateway EUI

The Semtech UDP convention is the Raspberry Pi's `eth0` MAC address in hex with `ffff` appended, no colons. Example from the manual: MAC `b8:27:eb:49:62:bc` becomes `b827eb4962bcffff`. Record the real MAC from `ip link show eth0`; do not copy a placeholder. Register this EUI in the network server.

#### Step 5 — Configure TTN v3 or another Semtech UDP server

On the Web UI, open **LoRaWAN → Semtech UDP**, enter the server address for the regional TTN cluster (`eu1.cloud.thethings.network`, `nam1.cloud.thethings.network` or `au1.cloud.thethings.network`), keep the documented ports, and save. In TTN, add a gateway as a **legacy packet forwarder** with the EUI you recorded. On a standalone install, edit the `gateway_ID` and `server_address` fields in `/etc/lora/local_conf.json`, then start `draginofwd`.

#### Step 6 — Test the forwarder

Run `sudo systemctl status draginofwd` and `journalctl -u draginofwd -f`, or open **LogRead → LoRa Log** in the Web UI. A healthy start lists the SX1302 radios and the channel plan. Send an uplink from a known node and confirm it appears in **LogRead → Gateway Traffic** and in the network server's live data.

![PG1302 Semtech UDP configuration page](https://wiki.dragino.com/assets/images/1651744767914-283-759e64b3895bc10b7f341b61b3543828.png)

_The PG1302 Semtech UDP page. The gateway EUI is the host Ethernet MAC plus `ffff`; the server address and ports are those of the selected LoRaWAN network server. Source: Dragino Documentation Center, PG1302 section 4.4.3.1._

### Step-by-step: Basic Station mode

Basic Station is a certificate-authenticated LoRaWAN gateway protocol used by TTN v3, AWS IoT Core for LoRaWAN and some private LNS platforms. The PG1302 standalone package includes a Basic Station binary. The manual's procedure is:

1. Register the gateway in the network server in **Basic Station** mode and download the gateway API keys/certificates.
2. Create the `/etc/station/` directory and place `cups.key`, `cups.trust`, `cups.uri`, `lns.key` and `station.conf` in it. The `cups.trust` file is available from Dragino's LPS8 downloads area; `cups.uri` contains the LNS URI, for example `https://eu1.cloud.thethings.network:443`.
3. Set the gateway EUI in `station.conf` and confirm the trust chain. Link the SX1302 station binary: `ln -sf /usr/bin/station_sx1302 /usr/bin/station`.
4. Start the service with `systemctl start draginostation`, enable it at boot, and watch `tail -f /var/log/station.log`.

![PG1302 Basic Station configuration page](https://wiki.dragino.com/assets/images/1651744890629-683-c67708dedaa6b30de25fdb70a1f7286a.png)

_The PG1302 Basic Station page on the Raspberry Pi image. Basic Station uses LNS and CUPS certificates rather than the UDP server address; the gateway must be registered in Basic Station mode at the network server. Source: Dragino Documentation Center, PG1302 section 4.4.3.2._

Common Basic Station failures are a missing `cups.trust`, a `cups.uri` with the wrong regional host, a clock that is far from UTC (TLS fails), or the `station` symlink pointing at a non-SX1302 binary. Check `journalctl` or `/var/log/station.log` for the exact TLS or protocol error before changing the configuration.

### Standalone installation on Raspberry Pi OS, TinkerBoard and Orange Pi

If you already have a working Linux image on the host, install the standalone packet forwarder rather than flashing Dragino's image. Dragino publishes three `.deb` packages: `draginofwd-32bit.deb` for Raspberry Pi and Orange Pi 32-bit systems, `draginofwd-64bit.deb` for 64-bit Raspberry Pi and Orange Pi systems, and `draginofwd-tinker-32bit.deb` for 32-bit TinkerBoard. Install with `dpkg -i <package>.deb` and resolve dependencies with `apt -f install` if needed.

After installation, the configuration lives under `/etc/lora/`:

* `cfg-302/` contains regional `global_conf.json` files and the SX1302 register configuration.
* `global_conf.json` is the active radio and channel plan.
* `local_conf.json` holds the gateway EUI and server address/port.
* `devskey` is present in the manual's file listing and should be protected.

Edit `local_conf.json` to set `gateway_ID` and the server host/port. Choose the regional plan by copying the correct file from `cfg-302/` to `global_conf.json`. Then manage the service with `systemctl start draginofwd`, `status`, `enable`, `stop` or `disable`. The manual's example OS is Raspbian GNU/Linux 8 (Jessie) on a Raspberry Pi 4B, which is old; on a modern OS confirm that the package's dependencies and kernel SPI driver are compatible before deploying.

![PG1302 local\_conf.json packet-forwarder settings](https://wiki.dragino.com/assets/images/1651745709709-887-9a155a694845ca1b85d04f0649e1bea0.png)

_The PG1302 `local_conf.json` file. `gateway_ID` is the host MAC plus `ffff`; `server_address` and the server ports must match the network server. Source: Dragino Documentation Center, PG1302 standalone forwarder section._

![PG1302 regional configuration files in /etc/lora/cfg-302](https://wiki.dragino.com/assets/images/1651745867516-322-ad02c0f42c5769b358aee36d2ca172cf.png)

_The `/etc/lora/cfg-302` directory on the PG1302 host. Copy the regional file that matches the board and country over `global_conf.json`; the default may be US915. Source: Dragino Documentation Center, PG1302 section 5.2.1._

### GPS support

The PG1302 can use GPS for gateway location and timing. The GPS receiver appears as `/dev/ttyS0` or `/dev/ttyAMA0` on Raspberry Pi hosts depending on the OS overlay. The manual's procedure is: confirm the device exists, run `cat /dev/ttyS0` to see NMEA sentences, add the GPS serial device and coordinates to the Semtech UDP configuration, stop `draginofwd`, run the forwarder in the foreground to test, and check for warnings. Many `WARNING` lines usually mean the GPS has no valid fix; move the antenna outdoors or to a window. The board's GPS LED is lit when the location is valid and off when invalid.

![PG1302 GPS console output](https://wiki.dragino.com/assets/images/image-20240118160132-1-e949b36ba29054b90268cbb1ff3ceae1.png)

_PG1302 GPS NMEA output on the host serial port. A valid fix is required before GPS timing or coordinates are useful; the board's GPS LED indicates lock. Source: Dragino Documentation Center, PG1302 GPS section._

GPS is optional for a basic LoRaWAN gateway. Do not enable it in the packet-forwarder configuration until the serial device and antenna are proven, because a stream of invalid-fix warnings can obscure the real start-up state. For indoor installations, enter fixed coordinates in the network server instead of relying on GPS.

### Worked examples and capacity planning

#### Example 1 — Single-floor office gateway

A Raspberry Pi 4 with a `PG1302-PI-868`, a 5 V 3 A supply, Ethernet and an indoor LoRa antenna is mounted at ceiling height. The EUI is derived from `eth0`, the regional plan is EU868, and TTN v3 receives Semtech UDP. Twenty battery sensors at SF7–SF9 report every 10 minutes. The concentrator's multi-channel receiver handles this easily; the limiting factor is building attenuation. Acceptance: all sensors join, 24 hours of uplinks with no gaps, and a downlink test to one class A device.

#### Example 2 — GPS-timed gateway in a cabinet

A remote cabinet has a Pi 4, PG1302-PI-915, a GPS antenna on the roof and a 4G router. The host uses the GPS for location and time. Test the NMEA stream and GPS LED before enabling the serial device in `global_conf.json`; if the antenna cannot see sky, keep GPS disabled. Provide a UPS because GPS and LoRa service both need time to recover after a power cut.

#### Example 3 — Capacity estimate

Suppose each sensor sends a 20-byte payload at SF9/125 kHz; airtime is roughly 0.2 seconds. At one message per 10 minutes, one sensor needs about 0.033% of a single channel's time. A multi-channel concentrator with eight 125 kHz channels has roughly eight times the capacity of a single-channel receiver; even at 30% target utilisation, the arithmetic allows thousands of such sensors in theory. Real capacity is limited by collisions, retransmissions, downlink windows and the network server; the manual's "up to 5,000 nodes per km²" is a planning headline, not a guaranteed figure. Model the actual payload and interval before promising a density.

### Antenna, enclosure and RF integration

The PG1302's RF performance depends more on the antenna system and installation than on the data sheet. The board has a tiny I-PEX connector, so most projects use a short I-PEX-to-SMA pigtail to a bulkhead connector on an enclosure, then a coaxial cable to an outdoor antenna. Every extra metre of thin coax costs 1–3 dB at 868 or 915 MHz. Keep the pigtail under 15–20 cm, choose an SMA connector that matches the antenna (SMA male on the antenna usually needs an SMA female bulkhead), and verify the centre pin before powering the transmitter. A 3 dBi omnidirectional antenna is adequate for a single-room gateway; a 5–6 dBi fibre-glass antenna on a roof or mast can improve coverage in one sector, but it also increases the risk of receiving distant interferers and must stay within the local e.i.r.p. limit.

Mount the antenna as high as practical and away from metal roofs, air-conditioning units and large electrical cabinets. Indoors, a ceiling-mounted colinear antenna facing down covers a floor better than an antenna sitting beside the Raspberry Pi's USB hub. Outdoors, use a lightning arrestor on the coax entry, bond the mast and enclosure to site earth, and provide a drip loop. The PG1302 itself has no surge protection, so a direct strike or a nearby transient will couple through the antenna and Ethernet unless external protection is installed.

If the host must be outdoors, use a lockable, UV-rated enclosure with a DIN rail or mounting plate. A Raspberry Pi 4 plus PG1302 plus a 4G router draws enough power that passive cooling is important; add a filtered vent or a small fan, and feed the host through a PoE splitter rated for at least 5 V 3 A. Do not power the Pi through the GPIO header from a random 5 V source. Keep the microSD card accessible, label the enclosure with the gateway EUI, and leave a service loop in the antenna coax so the board can be removed on the bench.

Before deploying, bench-test the complete assembly: RF pigtail attached, antenna connected, supply measured, SPI enabled, forwarder running, a node at known distance joining, and uplinks visible in the network server. Then disconnect main power and confirm the gateway recovers automatically. A common field failure is a gateway that works on the bench with a short USB cable but browns out at the top of a mast; measuring the 5 V rail at the Pi during a transmit burst catches this before the site visit. Take photographs of the board orientation, antenna port assignment and cable routing, and keep a spare I-PEX pigtail and microSD image with the site documentation so a replacement can be fitted without guessing.

### Deployment scenarios

| Scenario                       | Configuration                                                          | Main risk                                  |
| ------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------ |
| Lab LoRaWAN gateway            | Pi 4 + PG1302-PI + pre-built image + TTN v3                            | Default root password and exposed SSH      |
| Building sensor network        | Pi 4 + PG1302-PI-868 + Ethernet + external LNS                         | Indoor attenuation and antenna placement   |
| Remote telemetry cabinet       | Pi + PG1302 + 4G router + UPS                                          | Power budget and carrier NAT               |
| GPS-timed installation         | PG1302 + separate GPS antenna + fixed location config                  | Missing GPS antenna in box, invalid fix    |
| TinkerBoard or Orange Pi build | Existing OS + correct `draginofwd` `.deb`                              | Wrong architecture/package and pin mapping |
| Outdoor deployment             | Host and board in weatherproof enclosure with PoE and surge protection | No IP rating on the bare product           |

### Acceptance testing and maintenance

Acceptance: record host model, OS image/version, PG1302 band and board revision; verify 5 V rail under load; confirm SPI is enabled; start the forwarder and inspect the LoRa log; register the gateway EUI in the LNS; send 100 uplinks from a test node; test a downlink; confirm NTP time; export the configuration and back up the SD card. If GPS is used, prove a valid fix and then reboot to confirm persistence.

Maintenance: update the host OS and `draginofwd` on a schedule, check `journalctl -u draginofwd` for SPI or concentrator errors, monitor SD-card health (use a high-endurance card), keep a spare flashed card, and review the antenna and enclosure annually. Do not upgrade the kernel without checking that the SX1302 SPI driver and device-tree overlay still load. On Raspberry Pi 5 and newer kernels, SPI timing and GPIO changes can break older instructions; test on a spare unit first.

### Troubleshooting

| Symptom                                    | Likely cause and documented remedy                                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Failed to start the concentrator"         | Check that SPI and I2C are enabled; confirm the SX1302 board is seated and the correct `global_conf.json` path is selected                           |
| `i2cdetect -y 1` does not show address 60  | Newer PG1302 boards removed the I2C connection; the manual says this check was removed. Focus on SPI and the forwarder log                           |
| Forwarder starts but no packets            | Check antenna connector (right = LoRa), regional plan, gateway EUI and server address/ports; confirm the node is transmitting on a supported channel |
| Gateway EUI mismatch                       | Use `eth0` MAC plus `ffff`, no colons. Changing Ethernet adapter or USB-Ethernet changes the MAC and therefore the EUI                               |
| Basic Station TLS error                    | Check clock/NTP, `cups.uri` regional host, `cups.trust` and the certificate permissions                                                              |
| Basic Station binary error                 | Confirm `ln -sf /usr/bin/station_sx1302 /usr/bin/station` and that the service uses the SX1302 binary                                                |
| GPS warnings but no fix                    | Move the GPS antenna outdoors; confirm it is on the left connector and `/dev/ttyS0` or `/dev/ttyAMA0` is the right device                            |
| Pi undervoltage or reboots during transmit | Use a 5 V 3 A supply and a short cable; measure the 5 V rail at the Pi                                                                               |
| `dpkg -i` dependency errors                | Run `apt -f install` and confirm the package architecture matches the OS                                                                             |
| No Web UI on the pre-built image           | Confirm the Pi has an IP address, the Web service is enabled, and the image is the Pi 4 64-bit Web UI build                                          |
| TinkerBoard/Orange Pi does not start       | Verify the `-tinker` or 32/64-bit package, kernel SPI support and pin mapping                                                                        |
| Time wrong after boot                      | Configure NTP or RTC; TLS and gateway nonces require correct time                                                                                    |

### Downloads and official resources

| Resource                       | Where to find it                                                                                                                                                                   |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PG1302 user manual             | Dragino Documentation Center: [https://wiki.dragino.com/docs/LoRaWAN-Gateway/lora-concentrators/pg1302/](https://wiki.dragino.com/docs/LoRaWAN-Gateway/lora-concentrators/pg1302/) |
| Raspberry Pi image             | `PG1302_for_Rpi4_64_with_webui`, linked from the PG1302 manual                                                                                                                     |
| Standalone packet forwarder    | `draginofwd-32bit.deb`, `draginofwd-64bit.deb`, `draginofwd-tinker-32bit.deb` under Dragino's PG1302 software downloads                                                            |
| `cups.trust` for Basic Station | Dragino LPS8 customized-script downloads area, linked in the PG1302 manual                                                                                                         |
| Power-consumption test report  | Linked from PG1302 section 1.6                                                                                                                                                     |
| Dragino Documentation Center   | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                             |
| Dragino downloads              | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                           |
| Dragino GitHub                 | [https://github.com/dragino](https://github.com/dragino)                                                                                                                           |

### Frequently asked questions

**Is the PG1302 a complete gateway?** No. It is a concentrator board for a Raspberry Pi, TinkerBoard or Orange Pi. The host supplies Linux, networking and the packet forwarder.

**Which Raspberry Pi models are supported?** The manual lists Pi 3B/3B+/4/4B/5/5B. The `PG1302-PI` converter is documented for Pi 3/4; confirm Pi 5 support and the correct image before buying.

**What is the difference between PG1302 and PG1302-PI?** `PG1302` is the board and LoRa antenna. `PG1302-PI` adds the Raspberry Pi 3/4 converter PCB and screws. For a Pi build, order the `-PI` variant.

**Can I power the board from the Pi's 5 V pin?** The board is specified at 5 V 1 A and less than 300 mA at 3.3 V, but the host plus board plus peripherals needs a 5 V 3 A supply. Do not power a Pi and concentrator from a weak USB port.

**Do I need a GPS antenna?** Only if you use GPS timing or location. The packing list does not include one. The GPS connector is the left-hand RF connector; the LoRa antenna goes on the right.

**How do I calculate the gateway EUI?** Take the host `eth0` MAC, remove colons and append `ffff`. Example: `b8:27:eb:49:62:bc` → `b827eb4962bcffff`.

**Which server modes are supported?** Semtech UDP and LoRaWAN Basic Station. The manual documents both, including certificate files and `cups.uri` for Basic Station.

**Can I install the software on Raspberry Pi OS instead of flashing the image?** Yes. Install the matching standalone `draginofwd` `.deb`, copy the regional plan from `/etc/lora/cfg-302/`, edit `local_conf.json`, and start the service.

**Why does `i2cdetect` not show 60?** Dragino's troubleshooting note says I2C was removed on newer PG1302 boards, so that test no longer applies. Check SPI and the packet-forwarder log instead.

**What range can I expect?** Dragino does not publish a single range figure for PG1302. Range depends on antenna, height, spreading factor, terrain and interference. Use a link budget and a site survey rather than a vendor headline.

**Can I use the PG1302 outdoors?** The board has no IP rating or enclosure. Put the host and board in a weatherproof enclosure with PoE, ventilation and surge protection, or keep the concentrator indoors and run coax to an outdoor antenna.

**What antenna connector does it use?** The manual specifies an I-PEX connector for LoRa and a second I-PEX connector for GPS. Verify the pigtail type before ordering an external antenna.

### References and validation

This page was written from the Dragino Documentation Center PG1302 user manual (introduction, features, interfaces, pin mapping, LEDs, power consumption, antenna installation, supported hosts, pre-built Raspberry Pi image, Web UI, standalone `draginofwd` installation, Semtech UDP and Basic Station configuration, GPS support, troubleshooting, order information, packing information and support) and cross-checked against the PG1302 retailer rows in the workbook. No PG1302 was assembled, powered or tested. Documented inconsistencies are preserved and labelled: 5 V 1 A board input versus 5 V 3 A host recommendation, GPS support without a GPS antenna in the packing list, the placeholder in the EUI example, the removed I2C check and the regional list wording. Values the manual does not publish are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [DLOS8N outdoor gateway](dragino-dlos8n-outdoor-gateway.md) · [RAK2287 WisLink concentrator kit](../rakwireless/rak-rak2287-lorawan-raspberry-pi-4-kit.md) · [RAKwireless hub](../rakwireless/) · [AIoT documentation overview](../aiot-wiki-home-page.md)
