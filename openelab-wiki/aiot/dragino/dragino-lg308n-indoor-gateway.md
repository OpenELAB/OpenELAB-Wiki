---
description: >-
  Dragino LG308N indoor LoRaWAN Pico gateway guide: SX1302 specifications, dual
  Ethernet WAN and LAN ports, EC25 4G option, six-LED status panel, GPIO LED
  control, first-boot Wi-Fi access, TTN v3 regist
keywords:
  - Dragino LG308N
  - LG308N indoor LoRaWAN gateway
  - LG308N specifications
  - LG308N TTN setup
  - LG308N 4G EC25
  - Dragino LoRaWAN Pico Gateway
  - SX1302 indoor gateway
  - LG308N LED control
  - LG308N firmware upgrade
  - LG308N fallback IP
  - LG308N datasheet
  - LG308N troubleshooting
  - indoor LoRaWAN gateway 868 MHz
  - Dragino gateway ChirpStack
  - LG308N power adapter
---

# Dragino LG308N Indoor LoRaWAN Gateway: Specs, Dual Ethernet, 4G Option and TTN v3 Setup

{% hint style="info" %}
**Exact SKU and retailer-vs-official naming.** This page covers the **Dragino LG308N** indoor LoRaWAN gateway, which Dragino calls an "open source LoRaWAN Pico Gateway". The workbook contains a single retailer row for it: **IoT-Shop, retailer SKU `DG-LG308N`, €225.98 incl. VAT** (price collected 18 December 2026). That retailer SKU does not encode the frequency band or the cellular option, so confirm both with the reseller. Dragino's own order code follows the `LG308N-XXX-YYY` pattern (frequency `868` = 863–870 MHz or `915` = 902–928 MHz; optional `EC25-E`, `-AFX`, `-AUX` or `-J` LTE module) — although the LG308N manual's "Order Info" section accidentally prints **`DLOS8N-XXX-YYY`**, a copy-paste error from the outdoor DLOS8N page. The same manual also refers to the product as the **LG08** in its firmware names, packing list and file-system screenshots.
{% endhint %}

### What the LG308N is — and what it is not

The LG308N is the **indoor, two-Ethernet-port member of Dragino's SX1302 gateway family**. The Documentation Center describes it as an "open source LoRaWAN Pico Gateway" that bridges a LoRa wireless network to an IP network "via WiFi, Ethernet, 3G or 4G cellular network." It uses the **Semtech packet forwarder**, is "fully compatible with LoRaWAN protocol", and carries an **SX1302 LoRa concentrator that provides 10 programmable parallel demodulation paths**. Dragino's feature list summarises the radio as "emulates 49x LoRa demodulators."

The LG308N has **two RJ45 ports** — a WAN port that takes DHCP from an upstream router and a LAN port that behaves as a DHCP router for a directly connected PC — plus Wi-Fi, a USB 2.0 host port for storage, a Mini-PCIe slot for the optional Quectel EC25 modem, and a 12–24 V DC input. It has pre-configured regional LoRaWAN bands and can also communicate with **ABP end nodes without any LoRaWAN server**.

It is **not** an outdoor unit. Unlike the DLOS8N, the LG308N manual publishes **no IP rating, no PoE support, no GPS module and no Power Analyze table** — the enclosure is a tabletop/rack-style indoor box (documented device size 26 × 9 × 8.5 cm, 450 g). It is not a network server, not a single-channel gateway, and not a LoRaWAN end device. Do not assume the DLOS8N's PoE, IP65 or GPS features carry over just because the two manuals share most of their text.

![Dragino LG308N indoor LoRaWAN gateway with two Ethernet ports and Wi-Fi antenna](https://wiki.dragino.com/assets/images/1657010676286-732-4e5e24d4cd8d8adff27f5b1388bc9130.png)

_Dragino LG308N indoor LoRaWAN Pico gateway. The front panel carries the status LEDs; the rear carries two RJ45 ports, the DC input, USB and the antenna connectors. Source: Dragino Documentation Center, LG308N user manual._

### Variant matrix: which LG308N to order

| Order-code element      | Options in the official manual                                                                                                          | What it changes                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Frequency band (`XXX`)  | `868`: 863–870 MHz, bands EU868, RU864, IN865, KZ865; `915`: 902–928 MHz, bands US915, AU915, AS923, KR920                              | RF filter and regional parameters; not field-changeable                                |
| Cellular option (`YYY`) | None, `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan) | Adds a modem and SIM slot; enables cellular main or backup WAN                         |
| Antenna                 | Stick antenna for the LoRa RF part, 433, 868 or 915 MHz "depending the model ordered" (packing list)                                    | The packing list mentions 433 MHz although the order info lists only 868 and 915 bands |
| Power adapter           | EU / AU / US type "depends on country to be used"                                                                                       | Included in the box; 12–24 V DC, 2 A input                                             |

The workbook's IoT-Shop SKU `DG-LG308N` carries none of these suffixes, which is why the variant should be confirmed in writing before purchase.

![LG308N hardware system structure diagram showing the Linux processor, SX1302 radio, dual Ethernet, Wi-Fi, USB and cellular blocks](https://wiki.dragino.com/assets/images/image-20221101103113-1-a839bf5b6a50e1924178dc43813bee0c.png)

_LG308N hardware system structure from the official manual: AR9331 Linux host, SX1302 concentrator with two SX1250 front ends, two Ethernet ports, Wi-Fi, USB host, Mini-PCIe cellular and the 12–24 V DC input. Source: Dragino Documentation Center, LG308N section 1.4._

### Official specifications

| Subsystem           | Official specification (LG308N manual, section 1.2)                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Linux host          | 400 MHz AR9331 processor, 64 MB RAM, 16 MB flash, OpenWrt-based Linux                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Wired interfaces    | 10M/100M RJ45 ports × 2 (WAN + LAN), USB 2.0 host connector × 1, Mini-PCIe connector × 1                                                                                                                                                                                                                                                                                                                                                                                                                   |
| LoRaWAN radio       | SX1302 + 2 × SX1250; up to −142.5 dBm sensitivity with the SX1250 TX/RX front end; 70 dB CW interferer rejection at 1 MHz offset; negative-SNR operation with CCR up to 9 dB; 8 × 8 channel LoRa packet detectors; 8 × SF5–SF12 and 8 × SF5–SF10 LoRa demodulators; 125/250/500 kHz LoRa demodulator and 1 × (G)FSK demodulator; dual digital TX/RX front-end interfaces; 10 programmable parallel demodulation paths; dynamic data-rate adaptation; antenna diversity or simultaneous dual-band operation |
| Wi-Fi               | IEEE 802.11 b/g/n, 2.4–2.462 GHz; TX power 11n MCS7/15 11 dBm, 11n MCS0 17 dBm, 11b 18 dBm, 11g 54M 12 dBm, 11g 6M 18 dBm; sensitivity 11g 54M −71 dBm, 11n 20M −67 dBm                                                                                                                                                                                                                                                                                                                                    |
| Cellular (optional) | Quectel EC25 LTE module, standard-size SIM slot (the 4G instructions describe a Micro SIM), 2 × 4G sticker antennas; up to 150 Mbps downlink / 50 Mbps uplink; LTE, UMTS/HSPA+ and GSM/GPRS/EDGE; MIMO                                                                                                                                                                                                                                                                                                     |
| Power               | 12–24 V DC, 2 A; EU/AU/US power adapter in the box; **no PoE port documented**                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Feature list        | Open-source Linux system; managed by Web GUI and SSH via LAN or Wi-Fi; emulates 49× LoRa demodulators; LoRaWAN gateway; 10 programmable parallel demodulation paths                                                                                                                                                                                                                                                                                                                                        |
| Not published       | IP rating, operating temperature, enclosure material, power consumption table, GPS, surge/lightning protection                                                                                                                                                                                                                                                                                                                                                                                             |

### Specification conflicts and gaps you should know

| Conflict or gap                                 | What the manual says                                                                                                                                                   | How to treat it                                                                             |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Sensitivity −142.5 dBm vs the DLOS8N's −140 dBm | Both gateways describe the same SX1302 + 2 × SX1250 front end, yet the DLOS8N page says "up to −140 dBm" and the LG308N page says "up to −142.5 dBm"                   | Treat the figures as the manual states them per product; they are not a measured comparison |
| "Order Info" says `DLOS8N-XXX-YYY`              | The LG308N page's order section is copied from the outdoor unit                                                                                                        | Use `LG308N-XXX-YYY` when ordering and treat the printed `DLOS8N` as a typo                 |
| GPS mentioned in the LoRaWAN settings note      | The LoRaWAN settings page says latitude/longitude "will use the actual value from GPS module", yet no GPS module appears in the LG308N specification or interface list | Do not plan on GPS; confirm with Dragino if location fields matter                          |
| "LG308N or LG08 LoRa Gateway"                   | Packing list uses both names; firmware revisions are labelled `LG02_LG08--build-...`; the fallback-IP FAQ says "connect the PC to LG01's LAN port"                     | Copy-paste legacy naming; the device is the LG308N                                          |
| Packing size text is garbled                    | "Package Size: 49 x 19.5 x x 19Package Size: 4912 cm" and a second "Weight: 2.5kg" follow the device size and 450 g                                                    | Use device size 26 × 9 × 8.5 cm and 450 g; ask the reseller for shipped weight              |
| Power consumption                               | No Power Analyze table on the LG308N page, unlike the DLOS8N                                                                                                           | Use the 12–24 V, 2 A input rating as the design limit and measure a unit in situ            |
| 433 MHz antenna in packing list                 | Order info lists only 868 and 915 bands                                                                                                                                | Confirm the frequency on the label                                                          |

### LEDs, button and GPIO control

The LG308N has **six LEDs** (per firmware newer than `LG02_LG08--build-v5.3.1584002217-20200312-1639`):

| LED            | Behaviour                                                                                                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| PWR            | Solid when the device is properly powered                                                                                                                                            |
| HEART          | "No function yet" out of the box, but controllable from the shell (GPIO 27)                                                                                                          |
| SYS            | Solid: device alive with LoRaWAN server connection. Blinking: device has Internet but no LoRaWAN connection, or is booting (blinks for several seconds). Off: no Internet connection |
| ETH (two LEDs) | Ethernet interface connection status                                                                                                                                                 |
| Wi-Fi          | Wi-Fi interface connection status                                                                                                                                                    |

![LG308N front panel LED indicators layout](https://wiki.dragino.com/assets/images/1657011208596-209-3a9acff651110046b938b361caa34d71.png)

_LG308N LED indicators and front-panel view. Three of the six LEDs are programmable by a developer; the PWR LED is hard-wired to +3.3 V. Source: Dragino Documentation Center, LG308N sections 1.5–1.6._

The **black toggle button** has two documented actions:

* **Long press 4–5 s** — reloads the network and re-initialises the Wi-Fi configuration; the **SYS LED blinks red** until the reload finishes.
* **Long press more than 30 s** — restarts and restores factory settings; the LED turns off when the button is released.

**Developer LED control (from FAQ 10.5).** "Except the PWR LED, which is controlled by +3v3 power directly, all other LEDs can be controlled by developer."

```
echo 1 > /sys/class/leds/dragino2\red\wlan/brightness   # global LED on
echo 0 > /sys/class/leds/dragino2\red\wlan/brightness   # global LED off
echo 27 > /sys/class/gpio/export                        # HEART LED: export GPIO 27 as an output first
echo out > /sys/class/gpio/gpio27/direction
echo 0 > /sys/class/gpio/gpio27/value                   # ON
echo 1 > /sys/class/gpio/gpio27/value                   # OFF
```

### Step-by-step: first boot and initial access

The LG308N is a **Wi-Fi access point by default**. On first boot it creates a network called `dragino-xxxxxx`; the manual notes that in the latest firmware this is password protected with `dragino+dragino`. A connected PC receives `10.130.1.xxx` and the gateway is `10.130.1.1`.

| Access path                  | How to connect                                                              | Address                             |
| ---------------------------- | --------------------------------------------------------------------------- | ----------------------------------- |
| Wi-Fi access point (default) | Join `dragino-xxxxxx` with password `dragino+dragino`                       | `http://10.130.1.1/`                |
| WAN port with DHCP           | Cable the WAN port to a router; find the leased IP in the router            | `http://<IP>` or `http://<IP>:8000` |
| LAN port direct              | Set the PC to DHCP; the LAN port is a DHCP router with default 10.130.1.1   | `http://10.130.1.1/`                |
| Wi-Fi client with DHCP       | After joining an upstream AP via System → Wi-Fi → Wi-Fi WAN Client Settings | `http://<IP>:8000`                  |
| LAN/WAN fallback IP          | PC 172.31.255.253, netmask 255.255.255.252, cable to the gateway            | `http://172.31.255.254`             |

Log in with **root / dragino**. (The manual's sentence "You will see the login interface of DLOS8N" is another copy-paste artefact; the login dialog is identical.)

#### Step 1 — Confirm the uplink on the Home page

By default the LG308N uses the **WAN port**. Connect it to the upstream router, then check the Home page: a **green tick** means the interface has Internet, a **yellow tick** means it has an IP address but is not used for Internet, and a **red cross** means it is not connected.

![LG308N home page showing the internet connection status tick marks](https://wiki.dragino.com/assets/images/1657012821329-972-f8a4130eb752d08e48617352579b9e57.png)

_LG308N Home page internet status: green tick = Internet, yellow tick = IP only, red cross = disconnected. Source: Dragino Documentation Center, LG308N section 3.5._

#### Step 2 — (Optional) configure Wi-Fi client or cellular backup

* **Wi-Fi client:** System → Wi-Fi → Wi-Fi WAN Client Settings → Wi-Fi Survey → select the AP → enter the passphrase → Save & Apply.
* **Cellular:** fit the Micro SIM (the manual shows the slot direction), power-cycle the LG308N so it detects the SIM, then configure **System → Cellular**. With backup WAN selected the device uses cellular while WAN or Wi-Fi is invalid and switches back once they recover.

![LG308N cellular SIM card installation direction](https://wiki.dragino.com/assets/images/image-20220705171836-8-bfb5db191db2a3229c603c90cf609195.png)

_LG308N SIM card installation. After fitting the Micro SIM the manual instructs a power off/on cycle so the EC25 modem detects the card. Source: Dragino Documentation Center, LG308N section 3.4._

#### Step 3 — Record the gateway EUI and set the frequency plan

The unique gateway ID (EUI) is on the **LoRaWAN** page; the manual's example is `a840411e96744154`. Under **LoRa → LoRa**, select the band for your region:

| Hardware version | Valid frequency range | Bands on the page          |
| ---------------- | --------------------- | -------------------------- |
| `868`            | 863–870 MHz           | EU868, RU864, IN865, KZ865 |
| `915`            | 902–928 MHz           | US915, AU915, AS923, KR920 |

Check the active channels in **LogRead → LoRa Log**.

### Step-by-step: connect the LG308N to The Things Network v3

![LG308N forwarding LoRaWAN packets to a network server with the Semtech packet forwarder](https://wiki.dragino.com/assets/images/1657012860422-990-97b3ebea358cdba52f37a3d807fc420f.png)

_LG308N packet flow: end node → LG308N (Semtech packet forwarder) → LoRaWAN network server such as TTN v3. Source: Dragino Documentation Center, LG308N section 4._

#### Step 1 — Create the gateway in TTN

1. Register or sign in at `account.thethingsnetwork.org` and open the console.
2. Use the cluster picker. The manual maps clusters to gateway server addresses: **Europe 1 → `eu1.cloud.thethings.network`**, **North America 1 → `nam1.cloud.thethings.network`**, **Australia 1 → `au1.cloud.thethings.network`**. The legacy TTN v2 console shut down in December 2021.
3. **Gateways → Add gateway**: enter the gateway ID (the LG308N EUI), a name and the matching frequency plan. The Gateway Server address "must match the gateway configuration, otherwise you will have problem for End Node to join the network."

#### Step 2 — Point the LG308N at TTN

Open **LoRaWAN → LoRaWAN** (the Semtech UDP page), choose the right server provider, enter the TTN gateway server address and click **Save & Apply**. The Home page then shows the LoRaWAN connection ready and the TTN console shows the gateway connected.

#### Step 3 — Match the frequency and verify with an end device

Set the band under LoRa → LoRa to match the end node, then add a device in TTN. The manual's worked example is the Dragino **LT-22222-L** IO controller: create an application, choose **Add end device**, select OTAA, enter the Device EUI, App EUI and App Key from the label, and pick the LoRaWAN version (v1.0.2 or v1.0.3 are the common options). Power the node, let it join, and read **Live data** in TTN.

### Web UI reference

| Menu                                                                                                                        | Purpose                                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Home                                                                                                                        | System status and per-interface Internet ticks                                                                                                                              |
| LoRa → LoRa                                                                                                                 | Frequency plan and custom band                                                                                                                                              |
| LoRa → ABP Decryption                                                                                                       | Serverless ABP reception and forwarding                                                                                                                                     |
| LoRaWAN → LoRaWAN (Semtech UDP)                                                                                             | Generic UDP packet forwarder for TTN, ChirpStack and similar                                                                                                                |
| LoRaWAN → Basic Station                                                                                                     | Basic Station for TTN, AWS IoT Core for LoRaWAN, ChirpStack, ThingPark, Senet                                                                                               |
| LoRaWAN → LORIOT                                                                                                            | LORIOT settings                                                                                                                                                             |
| MQTT Settings                                                                                                               | Forward ABP node data to an MQTT broker                                                                                                                                     |
| Network                                                                                                                     | LAN, WAN, Wi-Fi and cellular settings; network status                                                                                                                       |
| System → General, Backup/Restore, Remote.it, Remote Mgmt & Auto Provision, Firmware Upgrade, Reboot/Reset, Package Maintain | Login settings, timezone, port forwarding, fallback interface, keepalive script, logread level, Internet Detect; configuration backup; remote access; firmware and packages |
| LogRead (LoRa Log, Gateway Traffic, System Log, Record Log)                                                                 | Active frequencies, traffic, logs                                                                                                                                           |

**Internet Detect:** enabled by default. With no network the gateway reboots after 15 minutes — the documented explanation for a gateway that "reboots every 15 minutes without Internet". It can be switched to manual detection (Wi-Fi, Ethernet or 4G) or disabled on System → General.

### LoRaWAN settings page: what each field is for

The **LoRaWAN → LoRaWAN** page is the single most important screen on the LG308N: it is where the gateway is told which network server to talk to. Per the manual, the page is used "for the connection set up to a general LoRaWAN Network server such as: TTN, ChirpStack etc." The elements it exposes are:

| Field or control       | What to enter                                                               | Notes from the manual                                                                                                  |
| ---------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Server provider        | The network-server family (TTN, ChirpStack, or a custom Semtech UDP server) | Changing the provider changes which fields the page shows; LORIOT and Basic Station each have their own dedicated page |
| Gateway EUI            | Read-only — the gateway's own unique ID                                     | The manual's example is `a840411e96744154`; it must match the gateway ID you register in TTN                           |
| Server address         | The network-server host name, e.g. `eu1.cloud.thethings.network`            | Must match the TTN cluster you registered the gateway in                                                               |
| Uplink / downlink port | `1700` / `1700` for the Semtech UDP packet forwarder                        | Same port numbers on both sides                                                                                        |
| Latitude / longitude   | Optional location used for map display                                      | Carries a footnote about a GPS module — see the conflicts table above; entering a fixed value is safe                  |
| Packet filter          | Drop unwanted LoRaWAN packets                                               | The manual's footnote points to its "Filter unwanted LoRaWAN packets" instruction                                      |

The **LoRaWAN → LoRaWAN – Basic Station** page is a separate, TLS-based protocol and the manual lists TTN, AWS IoT Core for LoRaWAN, ChirpStack, ThingPark and Senet as supported platforms. **LoRaWAN → LORIOT** is a third page, specific to the LORIOT network server. **LoRa → ABP Decryption** and **MQTT Settings** are the pair used for serverless ABP nodes: decryption happens on the gateway and the decoded payloads are forwarded to your own MQTT broker or HTTP endpoint.

### System and remote-management settings in detail

**Two logins.** The LG308N has two web accounts: `root` / `dragino` and `admin` / `dragino`. Both have the same rights in the Web UI, but only `root` can open an SSH session to the Linux system; `admin` is confined to the web interface. The passwords for both are set on **System → General**.

**System → General** also holds the settings that most often explain "mysterious" gateway behaviour:

| Setting                            | What it does                                                  | Practical effect                                                                                                                        |
| ---------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| System Password                    | Changes the `root` and `admin` passwords                      | Do this before the unit leaves the bench                                                                                                |
| Timezone                           | Sets the device timezone                                      | Controls timestamps in the logs and in gateway traffic                                                                                  |
| Port forwarding                    | Enables or disables HTTP and SSH access via the WAN interface | Disable it when the WAN side is an untrusted network; reach SSH on port 2222 only where you need it                                     |
| Fallback Settings                  | Enables or disables the fallback interface                    | The 172.31.255.254 fallback address answers only while this interface is enabled                                                        |
| Keepalive\_Script                  | Sets the keep-alive script interval                           | Leave at the default unless you are debugging a WAN link that fails silently                                                            |
| Logread Level                      | Sets how verbose the logread output is                        | Raise it while diagnosing, then lower it again so the log stays readable                                                                |
| Enable Internet Detect and Recover | Internet Detect, enabled by default                           | With no network the gateway reboots after 15 minutes; switch to manual detection or disable it when the gateway is legitimately offline |

**System → Backup/Restore Config** exports and restores the configuration — take a backup before every firmware upgrade and again after commissioning. **System → Remote.it** connects the gateway to Remote.it for remote access. **System → Remote Mgmt & Auto Provision** covers batch configuration and remote management: the manual describes Auto Provision for provisioning many gateways from one place and R-SSH for remote access, and points to Dragino's Remote Manager documentation plus an auto-update feature note. **System → Reboot/Reset** restarts the device or resets it to defaults, and **System → Package Maintain** lists installed packages and any that can be upgraded.

**System → Firmware Upgrade** repeats the upgrade procedure described below (flash the `squashfs-sysupgrade.bin` image, uncheck Preserve Settings, the system boots the new firmware automatically). It is also where the LG308N manual says, verbatim, "We keep improving the DLOS8N Linux side firmware for new features and bug fixes" — another copy-paste artefact from the outdoor DLOS8N page that does not change the procedure.

### What is in the box, and what is not

The official packing list (section 13 of the manual) is short:

* **LG308N (or LG08) LoRa Gateway × 1** — the same product under its legacy name.
* **Stick antenna for the LoRa RF part × 1** — 433, 868 or 915 MHz "depends the model ordered", although the order info lists only 868 and 915.
* **Power adapter × 1** — EU, AU or US type depending on the destination country.
* **Packaging** — an environmental-protection paper box.

The documented device size is **26 × 9 × 8.5 cm** and the device weight is **450 g**. The package-size line reads "49 x 19.5 x x 19" and then "4912 cm", and a second weight line says **2.5 kg**; treat the shipping weight as unverified until the reseller confirms it.

**Not in the box, and not in the manual's specification:** a SIM card (relevant only to EC25 variants), a microSD card, a PoE injector, mounting brackets or a serial console cable. The optional EC25 modem is described as coming with "2 × 4G sticker antennas". If you need PoE, choose a PoE gateway — the LG308N's power input is 12–24 V DC at 2 A only.

### Commissioning checklist

Before the LG308N is handed over:

1. Confirm the model label matches the band on the order (`868` or `915`) and that any EC25 suffix is printed on the label.
2. Power the unit from the supplied adapter and confirm the PWR LED is solid.
3. Log in at 10.130.1.1 over the Wi-Fi AP, or on the WAN/LAN address, and change the `root` and `admin` passwords under System → General.
4. Set the timezone and confirm NTP synchronises (the gateway uses ntpd; `uci set system.ntp.server=...` changes the server).
5. Set LoRa → LoRa to the regional band your end devices will use, then confirm the active channels in LogRead → LoRa Log.
6. Enter the network-server address on LoRaWAN → LoRaWAN, Save & Apply, and confirm the gateway connects in the server console.
7. If an EC25 modem is fitted: insert a Micro SIM, power-cycle, configure System → Cellular, and test backup WAN by pulling the Ethernet cable.
8. Register one reference end device (the manual's example is the LT-22222-L) and confirm decoded uplinks in the server's live data.
9. Export the configuration with System → Backup/Restore Config and record the gateway EUI on the asset label.
10. Leave Internet Detect on for an Internet-connected site; switch it to manual detection or disable it for an intentionally offline site.

### ChirpStack, LORIOT and other integrations

* **ChirpStack gateway bridge (firmware):** for ChirpStack v3 use the `Chirpstack-Bridge-V3.14.6-Bridge--build-v5.4.1679487778-20230322-2024` build; for v4 use `Chirpstack-Bridge-V4--build-v5.4.1670655072-20221210-1452`. Different ChirpStack versions need different bridge configurations, and no separate bridge package is needed after flashing. _Known broken links (checked 25 December 2026): the Dragino download directories for both bridge builds return HTTP 404; get them via the firmware page or Dragino support._
* **ChirpStack MQTT forwarder:** set **LoRaWAN → Semtech UDP** to Custom, server `localhost`, uplink/downlink port 1700; then over SSH:

```
cd /tmp
wget https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips_24kc/chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
opkg install chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
```

Then edit `/etc/chirpstack-mqtt-forwarder/chirpstack-mqtt-forwarder.toml`: `topic_prefix` = the ChirpStack frequency, `server` = e.g. `tcp://10.130.2.15:1883`; add `username`, `password`, `ca_cert`, `tls_cert`, `tls_key` as required. Control it with `/etc/init.d/chirpstack-mqtt-forwarder start|stop|restart` and watch `logread -f`.

* **LORIOT:** supported through the LoRaWAN → LORIOT page (FAQ 10.2).
* **Basic Station:** the manual lists TTN, AWS IoT Core for LoRaWAN, ChirpStack, ThingPark and Senet as compatible platforms.
* **MQTT forwarding:** ABP end nodes only — "only support ABP LoRaWAN End Node."
* **Packet filtering:** drop unwanted LoRaWAN packets on the gateway.
* **NTP:** change the server with `uci set system.ntp.server='0.openwrt.pool.ntp.org'` (plus optional `uci add_list` lines for 1–3) and `uci commit system`. A Windows NTP host "may cause the time synchronization to fail."

### Linux system, packages and storage

* **SSH:** port **22** via the Wi-Fi AP network, port **2222** via the WAN interface; user `root`, password `dragino`.
* **File transfer:** SCP and a built-in SFTP server (WinSCP in Windows). `logread -f` streams the system log for debugging.
* **Flash and RAM:** 16 MB flash and 64 MB RAM; `/tmp` and `/var` are RAM-backed and wiped on reboot; the system uses about 8–10 MB of flash.
* **USB storage:** plug the stick, find the device (`/dev/sda1`), `mount /dev/sda1 /mnt/`, and add the mount to `/etc/rc.local` to make it persistent.
* **opkg:** `opkg update`, `opkg list`, `opkg install iperf` (installs `iperf 2.0.12-1` and `uclibcxx 0.2.4-3` for `mips_24kc`). More than 3000 packages are available from Dragino's package server.
* **Kernel dependency error:** retry with `--force-depends` as long as the actual kernel version matches.

### Firmware upgrade, OTA and recovery

* **Web UI:** System → Firmware Upgrade → select the `xxxxx–xxxxx-squashfs-sysupgrade.bin` image → Flash Image → Process Update. Uncheck **Preserve Settings** so old settings do not conflict with the new firmware.
* **Linux console:** SCP the image to `/var` and run `/sbin/sysupgrade –n /var/Your_Image`. Keep the image in `/var`, "otherwise it may exceed the available flash size."
* **OTA:** the LG308N supports system auto update over the air (see Dragino's firmware-update guide).
* **Recovery:** Dragino's "Recover Gateway" instruction; for a lost IP use the LAN/WAN fallback address 172.31.255.254 with PC 172.31.255.253/255.255.255.252. The manual notes the fallback IP can be disabled in the WAN and DHCP page.
* **Change log:** the LG308N's firmware and change log are linked from the Reference section (LG308N/OLG308N firmware, Dragino OpenWrt LEDE 18.06 source, hardware source code).

### Worked calculations and sizing examples

The LG308N page publishes **no measured power table**. The following worked examples state their assumptions explicitly and are not Dragino figures.

#### Worked example 1 — adapter and UPS runtime

Assumption: the supplied 12 V adapter is rated within the 12–24 V DC, 2 A input window, i.e. up to **24 W**. Take an illustrative continuous draw of 1 A at 12 V (12 W) for a gateway with Wi-Fi active — a placeholder until measured.

* A 12 V, 7 Ah sealed battery holds 84 Wh nominal.
* At 12 W and 100 % depth of discharge: 84 ÷ 12 = **7 h**; at a 50 % depth of discharge: **3.5 h**.
* To ride out a 4 h outage at 50 % DoD you need 12 W × 4 h ÷ 0.5 = 96 Wh ≈ **8 Ah at 12 V**.
* Measure the actual draw at the DC socket before specifying a battery; use the DLOS8N's 1.2–3.4 W table only as an order-of-magnitude sanity check, not as an LG308N specification.

#### Worked example 2 — uplink capacity under a 1 % duty cycle

European 868 MHz bands commonly impose a 1 % duty cycle per sub-band (a regulatory assumption, check your own band). One channel at 1 % gives **36 s of airtime per hour**. Using the standard LoRa time-on-air formula for a 20-byte payload, BW125 kHz, coding rate 4/5, preamble 8, CRC on, explicit header (computed, not quoted from Dragino):

| Spreading factor | Time on air | Uplinks per hour per channel at 1 % |
| ---------------- | ----------- | ----------------------------------- |
| SF7              | 56.6 ms     | ≈ 636                               |
| SF9              | 185.3 ms    | ≈ 194                               |
| SF12             | 1318.9 ms   | ≈ 27                                |

A single LG308N channel therefore supports hundreds of short SF7 reports per hour or a few dozen long SF12 reports; the eight channels and ten demodulation paths multiply that budget.

#### Worked example 3 — link budget with the −142.5 dBm sensitivity figure

The manual publishes sensitivity ("up to −142.5 dBm") but no TX power in dBm, so a complete budget needs a worked assumption. Take 14 dBm node TX, 2 dBi node antenna, 3 dBi gateway antenna, and free-space path loss `FSPL(dB) = 32.44 + 20·log10(f MHz) + 20·log10(d km)`:

| Distance | FSPL at 868 MHz | Received power at 14 dBm TX |
| -------- | --------------- | --------------------------- |
| 1 km     | 91.2 dB         | −72.2 dBm                   |
| 5 km     | 105.2 dB        | −86.2 dBm                   |
| 10 km    | 111.2 dB        | −92.2 dBm                   |
| 30 km    | 120.8 dB        | −101.8 dBm                  |

Even at 30 km free-space the signal sits \~40 dB above the −142.5 dBm sensitivity — real indoor range is limited by walls and clutter, typically tens of metres to a few hundred metres for indoor end nodes. Every doubling of distance costs about 6 dB of free-space loss.

### Deployment scenarios

#### Building or campus gateway

LG308N-868 on a central floor, WAN port to the building switch, LAN port to a local service laptop, 868 MHz band for EU868 sensors. LogRead → Gateway Traffic confirms packets locally.

#### Small office with 4G backup

LG308N with EC25-E: WAN to the office router, cellular as backup WAN so the LoRaWAN link survives a broadband outage for as long as the SIM data plan lasts.

#### Lab and integration test bench

LAN port as a DHCP router for a PC, USB stick for log storage, SSH to run the ChirpStack MQTT forwarder against a local ChirpStack instance.

#### Offline industrial cell

ABP nodes + ABP decryption on the gateway → MQTT broker on the plant network, no Internet and no LoRaWAN server required.

#### Evaluation before an outdoor rollout

Use the LG308N indoors to validate the frequency plan, end-device behaviour and server integration, then move to a DLOS8N for the IP65 outdoor site.

### Acceptance testing and performance baseline

| Test                 | Pass criterion                                          | Where to look                    |
| -------------------- | ------------------------------------------------------- | -------------------------------- |
| Power                | PWR LED solid; SYS LED leaves the boot blink            | Front panel                      |
| Internet             | Green tick on the active interface                      | Web UI → Home                    |
| LoRaWAN link         | SYS LED solid; Home page shows LoRaWAN ready            | Home page and the server console |
| Frequency            | Logged channels match the band                          | LogRead → LoRa Log               |
| Uplink path          | Node joins and uplinks appear in the server's live data | TTN / ChirpStack console         |
| Ethernet ports       | WAN gets DHCP; LAN hands out 10.130.1.x                 | Home, PC network settings        |
| Cellular (if fitted) | SIM detected; cellular status up                        | System → Cellular                |
| LED control          | GPIO 27 toggles the HEART LED                           | SSH                              |
| Storage (if fitted)  | Device mounted under `/mnt`                             | SSH                              |

### Maintenance and inspection

* Keep the unit dry and dust-free; the manual publishes no IP rating, so treat it as an indoor appliance.
* Check the six LEDs and the Home page after firmware updates and power events.
* Export the configuration with System → Backup/Restore Config before upgrades.
* Review the change log and uncheck Preserve Settings on major upgrades.
* Label the unit with the gateway EUI and frequency band.
* Replace the stick antenna with an external antenna only with the correct band and connector; confirm connector type on the label rather than assuming.

### Troubleshooting

| Symptom                        | Likely cause                              | Fix                                                                      |
| ------------------------------ | ----------------------------------------- | ------------------------------------------------------------------------ |
| Rebooting every 15 minutes     | Internet Detect enabled, no uplink        | Fix the uplink or set manual detection / disable on System → General     |
| SYS LED off after boot         | No Internet on the uplink                 | Check WAN cable, DHCP lease, Wi-Fi client credentials, SIM               |
| SYS LED blinking, Internet OK  | LoRaWAN server not connected              | Check server address, ports 1700/1700, gateway EUI in the server         |
| End nodes cannot join          | Frequency plan or server address mismatch | Align LoRa band, TTN gateway server address and end-device plan          |
| Lost the Wi-Fi IP              | Changed Wi-Fi settings                    | PC 172.31.255.253/255.255.255.252 on the LAN port, browse 172.31.255.254 |
| Cannot log in to SSH           | Wrong account or port                     | `root` with port 22 on the Wi-Fi AP LAN, port 2222 via WAN               |
| `opkg` kernel error            | Kernel ID mismatch                        | `--force-depends` if the kernel version is the same                      |
| Cellular not working           | SIM not detected after insertion          | Power-cycle the unit after fitting the Micro SIM                         |
| USB stick missing after reboot | Mount not persistent                      | Add the mount to `/etc/rc.local`                                         |
| 868 unit used on a 915 plan    | RF filter attenuates out-of-band          | Use the matching hardware band                                           |
| Time sync fails                | Windows NTP host                          | Use a pool NTP server via `uci`                                          |
| Firmware upload rejected       | Wrong image or wrong directory            | `squashfs-sysupgrade.bin`; SCP to `/var`                                 |

### Frequently asked questions

**What is a Dragino LG308N?** An indoor LoRaWAN gateway with an SX1302 concentrator, two Ethernet ports (WAN + LAN), Wi-Fi, USB and an optional Quectel EC25 4G modem. Dragino calls it an "open source LoRaWAN Pico Gateway".

**How is the LG308N different from the DLOS8N?** The LG308N is the indoor box: two RJ45 ports, no PoE, no IP rating, no GPS and no published power table. The DLOS8N is the IP65 outdoor unit with PoE (37–57 V), GPS and a published Power Analyze table.

**Which frequency bands does it support?** 868 hardware: 863–870 MHz (EU868, RU864, IN865, KZ865). 915 hardware: 902–928 MHz (US915, AU915, AS923, KR920). The band is set by the hardware filter.

**What are the default login details?** Wi-Fi SSID `dragino-xxxxxx`, password `dragino+dragino`; Web and SSH user `root`, password `dragino`; gateway at 10.130.1.1.

**Does the LG308N support PoE?** The LG308N manual documents no PoE port; power is 12–24 V DC at 2 A. Choose a PoE gateway (for example the LPS8NP) if you need 802.3af.

**Can I control the LEDs from my own application?** Yes. The PWR LED is fixed to +3.3 V; the global LED is written under `/sys/class/leds/dragino2\red\wlan/brightness`, and the HEART LED is GPIO 27 (export, set direction `out`, then write 0 for on and 1 for off).

**Does the LG308N have GPS?** The specification and interface list contain no GPS module. A note on the LoRaWAN settings page mentions a GPS module — treat it as a documentation carry-over and do not plan on GPS.

**Can it work offline?** Yes for ABP nodes: ABP decryption on the gateway, with optional forwarding to your own MQTT broker.

**What firmware file do I need?** The `squashfs-sysupgrade.bin` image from the LG308N firmware directory. Flash via the Web UI or SCP it to `/var` and run `/sbin/sysupgrade –n /var/Your_Image`.

**How much memory is free?** 16 MB flash and 64 MB RAM, with 8–10 MB of flash used by the system. Use a USB stick for user data.

**Does the LG308N work with ChirpStack?** Yes: a v3 or v4 gateway-bridge firmware, or the ChirpStack MQTT forwarder installed with `opkg`.

**Where do I find the gateway EUI?** On the LoRaWAN page of the Web UI. The manual's example value is `a840411e96744154`.

### Downloads and technical documents

| Resource                            | Link                                                                                                                            | Purpose                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| LG308N user manual (primary source) | https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/lg308n/                                                           | Specification, setup, Web UI, FAQ                  |
| Dragino Documentation Center        | https://wiki.dragino.com/                                                                                                       | All gateways and end nodes                         |
| LoRaWAN gateway product list        | https://wiki.dragino.com/docs/LoRaWAN-Gateway/                                                                                  | Compare LG308N with DLOS8N, LPS8N, LPS8v2          |
| LG308N / OLG308N firmware           | https://www.dragino.com/downloads/                                                                                              | Firmware images (browser User-Agent required)      |
| Gateway firmware update guide       | https://wiki.dragino.com/docs/LoRaWAN-Gateway/firmware-update/                                                                  | Upgrade and OTA procedure                          |
| Dragino OpenWrt source (LEDE 18.06) | https://github.com/dragino/openwrt\_lede-18.06                                                                                  | Build your own firmware                            |
| ChirpStack integration guide        | https://wiki.dragino.com/docs/LoRaWAN-Server/network-server/chirpstack/                                                         | Bridge and MQTT forwarder                          |
| ChirpStack MQTT forwarder package   | https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips\_24kc/                                  | `chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk` |
| Custom frequency band guide         | https://wiki.dragino.com/docs/LoRaWAN-Gateway/configuration/how-to-customize-lorawan-frequency-band/                            | Non-standard channel plans                         |
| MQTT forward instruction            | https://wiki.dragino.com/docs/LoRaWAN-Gateway/cloud-integration/mqtt-forward-instruction/                                       | ABP data to an MQTT broker                         |
| ABP communication without a server  | https://wiki.dragino.com/docs/LoRaWAN-Gateway/configuration/communicate-with-abp-end-node-without-lorawan-network-server-lg308/ | Serverless ABP mode                                |
| Dragino support                     | mailto:support@dragino.com                                                                                                      | Monday–Friday 09:00–18:00 GMT+8                    |

### References and validation

This page was written from the Dragino Documentation Center LG308N user manual (sections 1–16, including the LED/button description, the TTN v3 walkthrough, the FAQ with LED-control commands, the Order Info and Packing Info sections), cross-checked against the single IoT-Shop workbook row for the LG308N. No LG308N was powered, configured or tested. Documented inconsistencies are preserved and labelled: the `DLOS8N-XXX-YYY` order code on the LG308N page, the "LG08"/"LG01" legacy naming, the GPS note, the 433 MHz antenna in the packing list, the garbled package dimensions and the −142.5 dBm versus −140 dBm sensitivity difference between the LG308N and DLOS8N manuals. Values the manual does not publish — power consumption, IP rating, operating temperature — are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [DLOS8N outdoor gateway](dragino-dlos8n-outdoor-gateway.md) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](../rakwireless/rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAKwireless hub](../rakwireless/) · [AIoT documentation overview](../aiot-wiki-home-page.md)
