---
description: >-
  Dragino LPS8N indoor LoRaWAN gateway guide: SX1302 specifications, the LPS8NP
  PoE variant, EC25 4G LTE option, LED and button behaviour, Wi-Fi AP and
  fallback IP access, TTN v3 registration, ChirpStac
keywords:
  - Dragino LPS8N
  - LPS8N indoor LoRaWAN gateway
  - LPS8N specifications
  - LPS8N TTN setup
  - LPS8NP PoE gateway
  - LPS8N 4G EC25
  - SX1302 indoor gateway
  - LPS8N fallback IP
  - LPS8N firmware upgrade
  - LPS8N LED indicators
  - LPS8N DIN rail mount
  - LPS8N troubleshooting
  - Dragino LoRaWAN gateway 868 MHz
  - Dragino gateway ChirpStack
  - LPS8N datasheet
---

# Dragino LPS8N / LPS8NP Indoor LoRaWAN Gateway: Specs, PoE, 4G Option and TTN v3 Setup

{% hint style="info" %}
**Exact SKU and retailer-vs-official naming.** This page covers the **Dragino LPS8N** indoor LoRaWAN gateway and its Power-over-Ethernet sibling, the **LPS8NP**. Dragino's own order code is **LPS8N-XXX-YYY** or **LPS8NP-XXX-YYY**, where `XXX` is the frequency band (`868` = 863–870 MHz, `915` = 902–928 MHz) and `YYY` is the optional Quectel EC25 LTE module (`EC25-E`, `-AFX`, `-AUX` or `-J`). The `P` in LPS8NP is the only thing that adds **802.3af PoE** — the base LPS8N is powered from a **5 V DC, 2 A USB Type-C** input and the official specification lists PoE "for LPS8NP version" only. Retailers use their own short codes: Antratek lists `LPS8N-868`, `LPS8N-868-E` and `LPS8NP-868`; EXP-Tech lists `LPS8N-868` and `LPS8N-868-E`; an IoT-Shop listing appears with no manufacturer SKU and the workbook marks that match as not confirmed. The `-E` suffix is a retailer convention for the 4G variant, not a Dragino order-code element — confirm band, modem and PoE with the reseller before ordering.
{% endhint %}

### What the LPS8N is — and what it is not

The LPS8N is Dragino's **compact, indoor, single-Ethernet-port LoRaWAN gateway**. The Documentation Center describes it as "an open source LoRaWAN Indoor Gateway" that "lets you bridge LoRa wireless network to an IP network via WiFi, Ethernet, 3G or 4G cellular network". It uses the **Semtech packet forwarder** and the **LoRaWAN Basic Station** connection, is "fully compatible with LoRaWAN protocol", and carries an **SX1302 LoRaWAN concentrator that provides 10 programmable parallel demodulation paths**. Dragino's feature list summarises the radio as "emulates 49x LoRa demodulators".

Like every gateway in this family it has two less obvious capabilities. It ships with **pre-configured standard LoRaWAN frequency bands** for different countries and lets the user customise the band for a private LoRa network. And it "can communicate with ABP LoRaWAN end node without LoRaWAN server" — a system integrator can feed an existing IoT service without setting up a LoRaWAN server or subscribing to a third-party one.

The LPS8N is **not** the LPS8v2. The two share the LPS8 family name and a similar white indoor case, but the LPS8v2 is a different, newer-generation design documented on its own page: an Armbian Linux host with a quad-core processor, 512 MB RAM and 4 GB flash, a built-in ChirpStack v4 server and Node-RED. The LPS8N in this page runs **OpenWrt on a 400 MHz AR9331 with 64 MB RAM and 16 MB flash** and has no local network server. Order the part number you actually need.

The LPS8N is also **not** an outdoor gateway (the manual publishes no IP rating and no operating-temperature range), **not** a LoRaWAN network server, **not** a single-channel gateway, and **not** a LoRaWAN end device. The EC25 cellular modem is a backhaul option only, and PoE is present only on the LPS8NP.

![Dragino LPS8N indoor LoRaWAN gateway providing a Wi-Fi network to a laptop](https://wiki.dragino.com/assets/images/1657085974260-168-914a64ed510cf2b021e63478d5f3bf3e.png)

_Dragino LPS8N indoor LoRaWAN gateway. On first boot the unit is a Wi-Fi access point so a laptop can join its network and reach the web interface at 10.130.1.1. Source: Dragino Documentation Center, LPS8N section 2.1.1._

### Variant matrix: LPS8N, LPS8NP or the EC25 version

| Order-code element      | Options in the official manual                                                                                                          | What it changes                                                                                                       | Retailer codes seen in the workbook              |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Model                   | `LPS8N` (5 V DC USB Type-C power) or `LPS8NP` (adds IEEE 802.3af PoE)                                                                   | Whether the unit can be powered over the Ethernet cable                                                               | `LPS8N-868`, `LPS8NP-868`                        |
| Frequency band (`XXX`)  | `868`: 863–870 MHz — EU868, RU864, IN865, KZ865. `915`: 902–928 MHz — US915, AU915, AS923, KR920                                        | RF front-end filter and supported regional parameters; fixed by hardware                                              | `-868` (retailer shorthand for the 868 band)     |
| Cellular option (`YYY`) | None, `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan) | Fits the EC25 modem in the Mini-PCIe slot, adds a Micro SIM slot and 4G antennas; enables cellular main or backup WAN | `-868-E` (retailer shorthand for the 4G version) |
| Antenna                 | Stick antenna for the LoRa RF part, "470 or 868 or 915 Mhz depends the model ordered" (packing list)                                    | Only the LoRa stick antenna is listed in the box                                                                      | Not a separate SKU                               |

**Which one to buy.** Choose **LPS8NP** only if you really need 802.3af PoE from a switch or injector; if you have a 5 V USB-C supply or adapter, the plain LPS8N is the one the manual's default power input describes. Add the EC25 suffix only when the site has no wired or Wi-Fi backhaul; the non-cellular unit has no SIM slot. `868` and `915` are hardware variants — the manual's FAQ (10.3) says a 868 MHz unit _can_ be switched to a US915 band in software, but performance is "greatly decreased" because the 868 MHz unit is filtered for 863–870 MHz.

![LPS8N system overview block diagram: 400 MHz AR9331 Linux module, LoRa wireless module, Wi-Fi, USB hub, Mini-PCIe and USB Type-C power input](https://wiki.dragino.com/assets/images/image-20220830153228-1-58e4ce15b4f3b22efdd15b0a721080cb.png)

_LPS8N system overview from the official manual: a 400 MHz MIPS AR9331 Linux module with 64 MB DDR and 16 MB flash, the LoRa wireless module on its left, Wi-Fi and RJ45 on the right, a USB hub feeding the Mini-PCIe slot (optional 3G/4G module) and the USB port, and a 5 V / 2 A USB Type-C power input. Source: Dragino Documentation Center, LPS8N section 1.4._

### Official specifications

| Category            | Specification (LPS8N manual, section 1.2)                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Linux part          | 400 MHz AR9331 processor, 64 MB RAM, 16 MB flash                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Wired interfaces    | 10M/100M RJ45 port × 1 (WAN), USB 2.0 host connector × 1, Mini-PCIe connector × 1                                                                                                                                                                                                                                                                                                                                                                                                               |
| LoRaWAN radio       | SX1302 + 2 × SX1250 concentrator; up to **−140 dBm** sensitivity; 70 dB CW interferer rejection at 1 MHz offset; negative-SNR operation with CCR up to 9 dB; 8 × 8 channels LoRa packet detectors; 8 × SF5–SF12 and 8 × SF5–SF10 LoRa demodulators; 125/250/500 kHz LoRa demodulator and 1 × (G)FSK demodulator; dual digital TX/RX front-end interfaces; 10 programmable parallel demodulation paths; dynamic data-rate adaptation; true antenna diversity or simultaneous dual-band operation |
| Wi-Fi               | IEEE 802.11 b/g/n, 2.4–2.462 GHz; TX power: 11n MCS7/15 11 dBm, 11n MCS0 17 dBm, 11b 18 dBm, 11g 54M 12 dBm, 11g 6M 18 dBm; sensitivity: 11g 54M −71 dBm, 11n 20M −67 dBm                                                                                                                                                                                                                                                                                                                       |
| Cellular (optional) | Quectel EC25 LTE module, **Micro SIM** slot, external 4G sticker antenna, up to 150 Mbps downlink / 50 Mbps uplink, LTE / UMTS / HSPA+ / GSM / GPRS / EDGE, MIMO                                                                                                                                                                                                                                                                                                                                |
| Power               | 5 V DC, 2 A, USB Type-C; **802.3af PoE on the LPS8NP version only**                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Software features   | Open-source OpenWrt; managed by Web GUI and SSH via WAN or Wi-Fi; remote access with Reverse-SSH or Remote.it; emulates 49× LoRa demodulators; LoRaWAN gateway; pre-configured and customisable regional settings; local decoding of ABP end-node data forwarded to MQTT; different-level login; Semtech packet forwarder; LoRaWAN Basic Station                                                                                                                                                |
| Not published       | IP rating, operating temperature, enclosure material, power-consumption table, GPS, lightning protection                                                                                                                                                                                                                                                                                                                                                                                        |

### Specification conflicts and gaps you should know

| Conflict or gap                              | What the manual says                                                                                                                                                                                             | How to treat it                                                                  |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| PoE belongs to the LPS8NP only               | The specification lists "802.3af PoE (for LPS8NP version)" and the order info offers both `LPS8N-XXX-YYY` and `LPS8NP-XXX-YYY`                                                                                   | Do not assume a plain LPS8N accepts PoE; if the listing does not say LPS8NP, ask |
| "LPS8N – German Manual" heading              | The very top of the English page carries this heading above a screenshot of a printed manual cover, and the rest of the page is the English manual                                                               | Read the page as the English manual; the German edition is a separate document   |
| A GPS footnote on the LoRaWAN settings page  | The note says the user can ignore latitude and longitude because the LPS8N "will use the actual value from GPS module" — yet no GPS module appears in the specification, the interface list or the block diagram | Do not plan on GPS; enter coordinates manually if the server needs them          |
| "LPS8N" vs "LPS8" in firmware folder names   | The firmware and change-log links point to the shared LoRa\_Gateway/LPS8 firmware area                                                                                                                           | Use the LoRa Gateway Firmware page and pick the LPS8N image                      |
| Packing list says 470, 868 or 915 MHz        | Order info lists only 868 and 915 bands                                                                                                                                                                          | Read the frequency from the label                                                |
| 470–510 MHz in the frequency-plan screenshot | The LoRa → LoRa screenshot shows CN470 as an option, but the hardware table lists only the 863–870 and 902–928 MHz variants                                                                                      | CN470 needs the matching hardware variant; confirm before ordering               |
| "3G or 4G cellular network"                  | The introduction mentions 3G/4G, but the current cellular option in the specification is the LTE-only Quectel EC25                                                                                               | Treat the modem as 4G LTE                                                        |
| No power-consumption table                   | The DLOS8N page publishes a Power Analyze table; the LPS8N page does not                                                                                                                                         | Use the 5 V, 2 A input rating as the design limit and measure a unit in situ     |

### Retailer claims versus official documentation

| Retailer | Retailer SKU     | Price in the workbook (collected 18 December 2026) | What the official manual says       | Assessment                                                                          |
| -------- | ---------------- | -------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| Antratek | `LPS8N-868`      | €166.54 incl. VAT / €139.95 excl. VAT              | LPS8N, 868 band, no cellular option | Consistent with the 868 MHz non-LTE unit                                            |
| Antratek | `LPS8N-868-E`    | €237.94 incl. VAT / €199.95 excl. VAT              | LPS8N-868 with an EC25 modem        | The `-E` is the retailer's "4G" suffix; ask which EC25 regional variant is supplied |
| Antratek | `LPS8NP-868`     | €178.44 incl. VAT / €149.95 excl. VAT              | LPS8NP-868 with 802.3af PoE         | Consistent with the PoE variant                                                     |
| EXP-Tech | `LPS8N-868`      | €118 excl. VAT                                     | LPS8N, 868 band, no cellular option | Consistent                                                                          |
| EXP-Tech | `LPS8N-868-E`    | €178 excl. VAT                                     | LPS8N-868 with an EC25 modem        | Consistent with the 4G variant                                                      |
| IoT-Shop | No SKU published | €142.68 incl. VAT                                  | —                                   | Workbook marks the match as "not confirmed"; confirm the variant before ordering    |

VAT treatment differs per retailer: Antratek publishes both incl. and excl. VAT figures, EXP-Tech publishes the excl. VAT figure only and IoT-Shop publishes the incl. VAT figure only. The figures are reproduced exactly as collected on 18 December 2026 and are not converted or averaged here.

### LEDs, button, DIN rail mounting and enclosure

The LPS8N has **four LEDs**:

| LED      | Behaviour per the manual                                                                                                                                                                                  |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Power    | Red LED, solid when the device is properly powered                                                                                                                                                        |
| Wireless | Green LED, solid when the device enables its Wi-Fi access point                                                                                                                                           |
| SYS      | RGB LED. **Solid blue**: device alive with a LoRaWAN server connection. **Blinking blue**: Internet connection but no LoRaWAN connection, or the device is booting. **Solid red**: no Internet connection |
| ETH      | Ethernet interface connection status                                                                                                                                                                      |

The **black toggle button** has two documented actions:

* **Long press 4–5 s** — the gateway reloads the network and re-initialises the Wi-Fi configuration; the **SYS LED blinks blue** until the reload is finished.
* **Long press more than 30 s** — the gateway restarts and restores factory settings; the LED turns off when the button is released.

The enclosure is a **12 × 12 × 3 cm, 187 g** white indoor box. FAQ 10.4 of the manual shows a **DIN rail mounting** reference: a metal DIN-rail clip is fixed to the back of the case with the four case screws and the unit then clips onto a standard rail. The clip is shown in the manual's photographs but is not part of the packing list, so sourcing it is a separate step.

![LPS8N DIN rail mounting reference: DIN rail clip fitted to the back of the case and the gateway clipped onto a rail](https://wiki.dragino.com/assets/images/image-20240318095136-1-007c8b40643fdc0786bd78a51230b763.jpeg)

_LPS8N DIN rail mounting reference from the official manual (FAQ 10.4): the clip screws onto the back of the enclosure, then the gateway clips onto a standard DIN rail. Source: Dragino Documentation Center, LPS8N FAQ 10.4._

### Package contents, dimensions and weight

| Package item                       | Quantity | Notes                                           |
| ---------------------------------- | -------- | ----------------------------------------------- |
| LPS8N or LPS8NP LoRaWAN Gateway    | 1        | Variant as ordered                              |
| Stick antenna for the LoRa RF part | 1        | 470, 868 or 915 MHz "depends the model ordered" |
| Packaging                          | 1        | Environmental protection paper box              |
| Device size                        | —        | 12 × 12 × 3 cm                                  |
| Device weight                      | —        | 187 g                                           |
| Package size                       | —        | 14.5 × 13.5 × 6 cm                              |
| Package weight                     | —        | 300 g                                           |

The packing list does **not** mention a power adapter or a USB Type-C cable. That is a real difference from the LG308N and DLOS8N pages, which list a power adapter; budget for a 5 V, 2 A USB-C supply (or an 802.3af PoE source for the LPS8NP) unless your reseller confirms one is included. The list also contains no SIM card, no microSD card, no DIN clip, no mounting hardware and no serial console cable.

### Step-by-step: first boot and initial access

The LPS8N boots as a **Wi-Fi access point by factory default**. The manual documents five ways to reach the web interface:

| Access path                         | How to connect                                                                              | Address                                                           |
| ----------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Wi-Fi access point (default)        | Join `dragino-xxxxxx`, password `dragino+dragino`; the PC receives 10.130.1.xxx             | `http://10.130.1.1/`                                              |
| Ethernet port with DHCP from router | Cable the Ethernet port to your router, find the leased address in the router's client list | `http://<IP>` or `http://<IP>:8000`                               |
| Wi-Fi client with DHCP from router  | After joining an upstream AP                                                                | `http://<IP>`                                                     |
| WAN-port fallback IP                | PC 172.31.255.253, netmask 255.255.255.252, cable to the WAN port                           | `http://172.31.255.254` (port 8000 in the latest firmware)        |
| SSH                                 | PC and gateway on the same network                                                          | Port **22** via the Wi-Fi AP, port **2222** via the WAN interface |

Log in with **root / dragino**. The manual adds that the latest firmware uses **port 8000 for HTTP** and **port 2222 for SSH** when you come in over the WAN address (`http://IP_ADDRESS:8000`), and that the fallback interface can be switched off in the WAN and DHCP page.

#### Step 1 — Confirm the uplink on the Home page

By default the LPS8N uses its Ethernet port as the WAN uplink. On the **Home** page the manual's System-overview image summarises every path at once: green tick = this interface has an Internet connection, yellow tick = this interface has an IP address but is not used for the Internet, red cross = not connected.

![LPS8N Home page system overview showing Wi-Fi, Ethernet, LoRa, Wi-Fi AP and IoT service status ticks](https://wiki.dragino.com/assets/images/1657091099235-452-523a4023cdffe586cdb26793e5aaf32a.png)

_LPS8N Home page system overview: the Wi-Fi and Ethernet ticks show Internet reachability (green = Internet, yellow = IP address only, red cross = disconnected) beside the LoRa, Wi-Fi AP and IoT service status. Source: Dragino Documentation Center, LPS8N section 3.5._

#### Step 2 — (Optional) configure Wi-Fi client or cellular backup

* **Wi-Fi client:** System → Wi-Fi → Wi-Fi WAN Client Settings → Wi-Fi Survey → pick the access point → enter the passphrase → Save & Apply.
* **Cellular:** fit the **Micro SIM** in the documented direction, power the LPS8N off and on again so the EC25 modem detects the card, then configure **System → Cellular**. With cellular set as backup WAN the device uses the cellular link while the WAN port or Wi-Fi is invalid and switches back once they recover. Without a modem, the Cellular page shows "Cellular not detected".

![LPS8N Micro SIM card installation direction for the optional EC25 4G modem](https://wiki.dragino.com/assets/images/image-20241231155446-1-36cd4df37705effbd73b3e2231578fe7.jpeg)

_LPS8N Micro SIM installation for the optional EC25 LTE modem: the card slides into its slot in the document edge of the case; the manual then asks for a power off/on cycle so the modem detects it. Source: Dragino Documentation Center, LPS8N section 3.4._

#### Step 3 — Record the gateway ID and set the frequency plan

The unique gateway ID is shown on the **LoRaWAN** page; the manual's example is `a840411e96744154`. Under **LoRa → LoRa** choose the band for your region:

| Hardware version | Valid frequency range | Bands listed on the page   |
| ---------------- | --------------------- | -------------------------- |
| `868`            | 863–870 MHz           | EU868, RU864, IN865, KZ865 |
| `915`            | 902–928 MHz           | US915, AU915, AS923, KR920 |

The page's **Frequency Plan** drop-down in the manual's screenshot also lists CN470 China 470 MHz (470–510), AU915, KR920, AS923 and RU864 options plus **Customized Bands**; the hardware table above is the constraint on what your unit can actually radiate. Check the channels in use under **LogRead → LoRa Log**.

### Step-by-step: connect the LPS8N to The Things Network v3

![LPS8N LoRaWAN configuration page: Service Provider set to The Things Network V3 with server address eu1.cloud.thethings.network and ports 1700](https://wiki.dragino.com/assets/images/1657094183213-301-cbe1f7c874bb5a9c0f9f814afddcdaaf.png)

_LPS8N LoRaWAN configuration page: Gateway ID, Service Provider (here "The Things Network V3"), Server Address `eu1.cloud.thethings.network`, Uplink and Downlink Port 1700, FPort and DevAddr packet filters, and the current mode (LoRaWAN Semtech UDP). Source: Dragino Documentation Center, LPS8N section 4.2._

#### Step 1 — Create the gateway in TTN v3

1. Register or sign in at the TTN console and open the cluster picker. The manual maps **Europe 1 → `eu1.cloud.thethings.network`**, **North America 1 → `nam1.cloud.thethings.network`** and **Australia 1 → `au1.cloud.thethings.network`**. The legacy TTN v2 console shut down in December 2021.
2. **Gateways → Add gateway**: enter the gateway ID (the LPS8N gateway ID from the LoRaWAN page), a name and the matching frequency plan. The manual warns that the Gateway Server address "must match the gateway configuration, otherwise you will have problem for End Node to join the network".

#### Step 2 — Point the LPS8N at TTN

Make sure the LPS8N has a working Internet connection, open **LoRaWAN → LoRaWAN**, choose the right server provider, enter the TTN gateway server address and click **Save & Apply**. The Home page then shows the LoRaWAN connection ready and the TTN console shows the gateway connected.

#### Step 3 — Match the frequency

Set **LoRa → LoRa** to the frequency plan that matches the end node, then confirm the active channels under **LogRead → LoRa Log**.

#### Step 4 — Add an end device and confirm uplinks

The manual's worked example is a Dragino **LT-22222-L** IO Controller. In TTN create an application and **Add end device**, pick **OTAA**, enter the **DevEUI**, **AppEUI** and **AppKey** from the device label (the manual notes the LT-22222-L can also have these codes changed over its serial port with AT commands), select the LoRaWAN version (v1.0.2 and v1.0.3 are the common choices) and the matching frequency plan and class. Power the node, let it join, then read **Live data** in TTN — the manual notes it can take a little time for data to appear.

### Web UI reference

| Menu                                                                                                                               | Purpose                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Home                                                                                                                               | System overview with per-interface Internet ticks                                                                                                                                        |
| LoRa → LoRa                                                                                                                        | Radio settings: debug level, keep-alive period, frequency plan, customised bands                                                                                                         |
| LoRa → ABP Decryption                                                                                                              | Receive ABP end nodes without a LoRaWAN server, for offline sites or MQTT/HTTP forwarding                                                                                                |
| LoRaWAN → LoRaWAN (Semtech UDP)                                                                                                    | Generic UDP packet forwarder for TTN, ChirpStack and similar                                                                                                                             |
| LoRaWAN → LoRaWAN – Basic Station                                                                                                  | Basic Station for TTN, AWS IoT Core for LoRaWAN, ChirpStack, ThingPark, Senet                                                                                                            |
| LoRaWAN → LORIOT                                                                                                                   | LORIOT network-server settings                                                                                                                                                           |
| MQTT Settings                                                                                                                      | Forward ABP node data to an MQTT broker                                                                                                                                                  |
| Network → Network Status / Network / Wi-Fi / Cellular                                                                              | LAN (access point) settings, WAN port settings, Wi-Fi client address, cellular backup WAN                                                                                                |
| System → General, Backup/Restore Config, Remote.it, Remote Mgmt & Auto Provision, Firmware Upgrade, Reboot/Reset, Package Maintain | Passwords, timezone, WAN port forwarding, fallback interface, keepalive script, logread level, Internet Detect; config backup; remote access; auto-provision; firmware; reboot; packages |
| LogRead → LoRa Log / Gateway Traffic / System Log / Record Log                                                                     | Active frequencies, gateway traffic, system log, recorded logs                                                                                                                           |

**LoRaWAN page fields.** The LoRaWAN → LoRaWAN page starts with a contact **Email**, the read-only **Gateway ID**, then a **Primary LoRaWAN Server** block: **Service Provider** (TTN, ChirpStack or custom), **Server Address**, **Uplink Port** and **Downlink Port** (both 1700 for Semtech UDP). A **Packet Filter** block carries **FPort Filter** and **DevAddr Filter** values — 0 means no filtering — and the page ends with the **Current Mode** line and Save & Apply. The manual's footnote about latitude/longitude refers to the GPS note discussed in the conflicts table above.

**System → General** holds the settings that most often explain odd behaviour: the two logins (`root / dragino` and `admin / dragino`, same Web UI rights, only `root` can SSH), timezone, **port forwarding** (enable/disable HTTP and SSH access via the WAN interface), **fallback settings** (enable/disable the fallback interface), the **keepalive script** interval, the **logread level**, and **Internet Detect and Recover**: _Auto Detect_ is enabled by default and reboots the gateway after 15 minutes without a network; _Manual Detect_ lets you choose Wi-Fi, Ethernet, 4G — or disable detection.

**System → Backup/Restore Config** exports and restores the configuration. **System → Remote.it** connects the gateway to Remote.it. **System → Remote Mgmt & Auto Provision** covers batch configuration and remote management (Auto Provision and R-SSH, with Dragino's Remote Manager documentation and an auto-update feature note). **System → Reboot/Reset** restarts or resets the device; **System → Package Maintain** lists installed packages and any available upgrades.

### ChirpStack, LORIOT, Basic Station and other integrations

* **ChirpStack gateway bridge (firmware):** for ChirpStack v3 flash the `Chirpstack-Bridge-V3.14.6-Bridge--build-v5.4.1679487778-20230322-2024` build; for ChirpStack v4 the `Chirpstack-Bridge-V4--build-v5.4.1670655072-20221210-1452` build. Different ChirpStack versions use different gateway-bridge configurations, and after flashing the bridge firmware there is no need to download or install a separate bridge package. _Known broken links (checked 25 December 2026): the Dragino download directories for both LPS8 bridge builds return HTTP 404 — get the images from the firmware page or Dragino support._
* **ChirpStack MQTT forwarder:** a MQTT packet forwarder that runs on the gateway itself (it "must always be installed on the gateway"). In the Web UI set **LoRaWAN → Semtech UDP** to Custom / Private, server address `localhost`, uplink 1700, downlink 1700, Save & Apply. Then over SSH:

```
cd /tmp
wget https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips_24kc/chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
opkg install chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk
```

Edit `/etc/chirpstack-mqtt-forwarder/chirpstack-mqtt-forwarder.toml`: `topic_prefix` corresponds to the frequency of the ChirpStack server, `server` is the broker address (example `tcp://10.130.2.15:1883`), and `username`, `password`, `ca_cert`, `tls_cert`, `tls_key` are set as required. Control it with `/etc/init.d/chirpstack-mqtt-forwarder start|stop|restart` and watch `logread -f`.

* **LORIOT:** configured on the LoRaWAN → LORIOT page.
* **Basic Station:** TTN, AWS IoT Core for LoRaWAN, ChirpStack, ThingPark and Senet are listed as supported platforms.
* **MQTT forwarding:** ABP end nodes only — "only support ABP LoRaWAN End Node".
* **Packet filtering:** drop unwanted LoRaWAN packets on the gateway (FPort and DevAddr filters on the LoRaWAN page).
* **NTP:** `uci set system.ntp.server='0.openwrt.pool.ntp.org'`, optional `uci add_list` lines for servers 1–3, then `uci commit system`. A Windows NTP host "may cause the time synchronization to fail".

### Linux system, packages and storage

* **SSH:** port **22** via the Wi-Fi AP network, port **2222** via the WAN interface; user `root`, password `dragino`. `logread -f` streams the system log.
* **File transfer:** the LPS8N supports SCP and has a built-in SFTP server (WinSCP is the manual's Windows example).
* **File system:** 16 MB flash and 64 MB RAM; `/tmp` and `/var` are RAM-backed and erased on reboot; the system uses about 8–10 MB of flash, "which means there is not much room for user to store data in the LPS8N flash".
* **USB storage:** plug a card reader or USB flash drive into the USB port, find the device (`/dev/sda1`), `mount /dev/sda1 /mnt/`, and make it persistent, for example with `sed -i '3cmount \dev\sda1 \mnt\' /etc/rc.local` as printed in the manual.
* **opkg:** `opkg update`, `opkg list`, `opkg install iperf` (the manual's example installs `iperf 2.0.12-1` and `uclibcxx 0.2.4-3` for `mips_24kc`); more than 3000 packages are available from Dragino's package server. If a kernel module refuses to install because of a kernel-ID mismatch, `opkg install ... --force-depends` works as long as the actual kernel version matches.

### Firmware upgrade, OTA and recovery

* **Web UI:** System → Firmware Upgrade → choose the `xxxxx–xxxxx-squashfs-sysupgrade.bin` image → Flash Image → Process Update. Uncheck **Preserve Settings** so old settings do not conflict with the new firmware.
* **Linux console:** SCP the image to `/var` and run `/sbin/sysupgrade –n /var/Your_Image`. Keep the image in `/var`, "otherwise it may exceed the available flash size".
* **OTA:** the LPS8N supports system auto-update over the air (see Dragino's OTA firmware page).
* **Recovery:** follow Dragino's "Recover Gateway" instruction; for a lost IP use the WAN fallback address 172.31.255.254 with the PC at 172.31.255.253 / 255.255.255.252.
* **Sources:** Dragino OpenWrt LEDE 18.06 source code and compile instructions for custom firmware, the LoRa Gateway Firmware page and the firmware change log.

### Worked calculations and sizing examples

The LPS8N page publishes **no measured power table**, so the examples below state their assumptions and are not Dragino figures.

#### Worked example 1 — USB-C supply and battery runtime

The documented power input is **5 V DC, 2 A** — a 10 W envelope. Take an illustrative continuous draw of 0.6 A at 5 V (3 W) for a Wi-Fi-enabled gateway; measure the real figure at the USB-C socket before sizing anything.

* A 5 V, 10 000 mAh USB power bank is about 50 Wh nominal (37 Wh at 3.7 V cell voltage before conversion). At 3 W and 80 % converter efficiency: 37 Wh × 0.8 ÷ 3 W ≈ **9.9 h**.
* To ride out a 4-hour outage at 3 W: 3 W × 4 h ÷ 0.8 = 15 Wh ≈ **4 000 mAh** at 3.7 V.
* For an LPS8NP fed by an 802.3af switch, the PoE budget of the switch port (typically 15.4 W at the PSE) is far above a 10 W input rating; confirm the switch can deliver 802.3af on that port.

#### Worked example 2 — uplink capacity under a 1 % duty cycle

A 1 % duty cycle per sub-band is a regulatory assumption for common 868 MHz bands — check your own band. One channel at 1 % gives **36 s of airtime per hour**. Using the standard LoRa time-on-air formula for a 20-byte payload, BW125 kHz, coding rate 4/5, preamble 8, CRC on, explicit header (computed, not quoted from Dragino):

| Spreading factor | Time on air | Uplinks per hour per channel at 1 % |
| ---------------- | ----------- | ----------------------------------- |
| SF7              | 56.6 ms     | ≈ 636                               |
| SF9              | 185.3 ms    | ≈ 194                               |
| SF12             | 1318.9 ms   | ≈ 27                                |

A single channel therefore carries hundreds of short SF7 reports per hour or a few dozen long SF12 reports; the gateway's eight channels and ten demodulation paths multiply that budget.

#### Worked example 3 — link budget with the −140 dBm sensitivity figure

The manual publishes "up to −140 dBm" sensitivity but no dBm transmit power, so the budget needs a stated assumption: 14 dBm node TX, 2 dBi node antenna, 3 dBi gateway antenna, and free-space path loss `FSPL(dB) = 32.44 + 20·log10(f MHz) + 20·log10(d km)`.

| Distance | FSPL at 868 MHz | Received power at 14 dBm TX |
| -------- | --------------- | --------------------------- |
| 1 km     | 91.2 dB         | −72.2 dBm                   |
| 5 km     | 105.2 dB        | −86.2 dBm                   |
| 10 km    | 111.2 dB        | −92.2 dBm                   |
| 30 km    | 120.8 dB        | −101.8 dBm                  |

Even at 30 km in free space the signal is about 38 dB above the −140 dBm sensitivity; indoors the range is set by walls and clutter, typically tens of metres to a few hundred metres. Every doubling of distance costs roughly 6 dB of free-space loss.

### Deployment scenarios

#### Office or lab gateway on Ethernet

LPS8N-868 cabled to the office switch (WAN port, DHCP), 868 MHz band, TTN or ChirpStack. A USB stick or microSD reader provides log storage.

#### PoE ceiling or ceiling-void deployment

LPS8NP-868 on an 802.3af switch port: one cable for power and backhaul, no USB-C supply to route. Confirm the variant is LPS8NP before installing in a ceiling where the USB-C socket is hard to reach.

#### Small site with 4G backup

LPS8N-868-EC25-E: Ethernet as primary WAN, cellular configured as backup WAN so the LoRaWAN link survives a broadband outage while the SIM plan lasts.

#### Serverless ABP cell

ABP nodes plus ABP Decryption on the gateway, forwarding to an MQTT broker on the plant network — no Internet and no LoRaWAN server.

#### Evaluation bench before an outdoor rollout

Validate the frequency plan, end-device behaviour and server integration on the bench with the LPS8N, then move the same EUI and plan to a DLOS8N for the IP65 outdoor site.

### Acceptance testing and performance baseline

| Test                 | Pass criterion                                                | Where to look                |
| -------------------- | ------------------------------------------------------------- | ---------------------------- |
| Power                | Power LED solid red; SYS LED leaves the boot blink            | Front panel                  |
| Wi-Fi AP             | Wireless LED solid green; SSID visible                        | Front panel, laptop scan     |
| Internet             | Green tick on the active interface                            | Home page                    |
| LoRaWAN link         | SYS LED solid blue; LoRaWAN connection ready on Home          | Home page and server console |
| Frequency            | Logged channels match the band                                | LogRead → LoRa Log           |
| Uplink path          | Node joins and uplinks appear in the server's live data       | TTN / ChirpStack console     |
| Cellular (if fitted) | SIM detected and cellular status up                           | System → Cellular            |
| Ethernet port        | DHCP lease obtained from the upstream router                  | Home page, router list       |
| Fallback IP          | 172.31.255.254 answers with PC 172.31.255.253/255.255.255.252 | Browser                      |

### Maintenance and inspection

* The manual publishes no IP rating: treat the LPS8N as an indoor appliance, keep it dry and dust-free, and ventilate the case.
* Check the four LEDs and the Home page after firmware updates and power events.
* Export the configuration with System → Backup/Restore Config before upgrades and after commissioning.
* Review the change log and uncheck Preserve Settings on major upgrades.
* Label each unit with its gateway ID, frequency band and whether it is an LPS8NP (PoE).
* Inspect the USB-C connector and the stick antenna connector for strain; use a USB-C cable rated for 5 V / 2 A.

### Troubleshooting

| Symptom                                                   | Likely cause                                                                                       | Fix                                                                                        |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Gateway reboots every 15 minutes                          | Internet Detect enabled and no uplink                                                              | Fix the uplink, or set Manual Detect / disable Internet Detect under System → General      |
| Only the Power LED is on, nothing else blinks             | Power adapter issue or a broken main board (FAQ 11.5)                                              | Try another 5 V / 2 A supply; if it persists contact Dragino support                       |
| Connected to the SSID but the laptop gets no DHCP address | Known bug in firmware before 2019-09-23 (fixed in LG02\_LG08--build-v5.2.1569218466-20190923-1402) | Upgrade the firmware, or use the fallback IP to reach the device                           |
| Lost the Wi-Fi IP after reconfiguring                     | Wi-Fi settings changed                                                                             | PC 172.31.255.253 / 255.255.255.252 on the WAN port, browse 172.31.255.254                 |
| Cannot reach HTTP/SSH on the WAN address                  | Port forwarding disabled, or port 2222 not used                                                    | System → General → port forwarding; use `http://IP:8000` and SSH port 2222 on the WAN side |
| SYS LED blinking blue with Internet                       | No LoRaWAN server connection                                                                       | Check server address, ports 1700, gateway ID                                               |
| SYS LED red                                               | No Internet connection                                                                             | Check WAN cable, DHCP lease, Wi-Fi client credentials, SIM and cellular status             |
| End nodes cannot join                                     | Frequency plan or server address mismatch                                                          | Align LoRa band, TTN gateway server address and end-device plan                            |
| `opkg install` fails with a kernel dependency error       | Kernel ID mismatch in the package metadata                                                         | Reinstall with `--force-depends` if the actual kernel version matches (FAQ 11.1)           |
| Cellular page shows "Cellular not detected"               | No EC25 modem fitted                                                                               | Expected on non-cellular units                                                             |
| Fallback IP does not answer                               | Fallback interface disabled                                                                        | Re-enable in WAN and DHCP page                                                             |
| Firmware image fails to upload                            | Image is the wrong file for the model                                                              | Use the `squashfs-sysupgrade.bin` image for LPS8N from the LoRa Gateway Firmware page      |

### Frequently asked questions

**What is the difference between the LPS8N and the LPS8NP?** The LPS8NP adds IEEE 802.3af Power over Ethernet. The specification lists PoE "for LPS8NP version" and the order code has an `P` (`LPS8NP-XXX-YYY`). Both have the same radio and the same 5 V, 2 A USB Type-C input.

**Is the LPS8N the same as the LPS8v2?** No. The LPS8N is an OpenWrt gateway on a 400 MHz AR9331 with 64 MB RAM and 16 MB flash. The LPS8v2 is a newer, separate product (Armbian host, quad-core CPU, 512 MB RAM, 4 GB flash) with a built-in ChirpStack v4 server and Node-RED. They have separate manuals and separate order codes.

**What frequency bands does the LPS8N support?** 868 hardware: 863–870 MHz (EU868, RU864, IN865, KZ865). 915 hardware: 902–928 MHz (US915, AU915, AS923, KR920). The band is set by the hardware filter; the FAQ notes a 868 unit can be set to US915 in software but with "greatly decreased" performance.

**What are the default login details?** Wi-Fi SSID `dragino-xxxxxx`, password `dragino+dragino`; web login `root` / `dragino` (or `admin` / `dragino` for web only); the gateway is at 10.130.1.1.

**How do I find the gateway ID?** On the LoRaWAN page of the web interface. The manual's example value is `a840411e96744154`.

**Can the LPS8N work without a LoRaWAN server?** Yes, for ABP end nodes: LoRa → ABP Decryption decodes them on the gateway, and the MQTT Settings page forwards the data to a broker. The manual restricts MQTT forwarding to ABP nodes.

**Does the LPS8N have GPS?** No GPS module is listed in the specification, interface list or block diagram. A footnote on the LoRaWAN page mentions a GPS module — treat it as documentation carry-over and enter coordinates by hand if needed.

**How do I recover a gateway whose firmware has crashed, or whose IP I lost?** Use Dragino's "Recover Gateway" instruction. If you cannot reach the web UI, connect a PC to the WAN port with 172.31.255.253 / 255.255.255.252 and browse to 172.31.255.254 (HTTP port 8000 in the latest firmware, SSH 2222).

**Does the LPS8N support PoE?** Only the LPS8NP variant. The base LPS8N is powered from 5 V DC, 2 A over USB Type-C.

**Can I mount the LPS8N on a DIN rail?** Yes: the manual's FAQ 10.4 shows a DIN-rail clip fixed to the back of the enclosure with the case screws. The clip is not in the packing list.

**What firmware file do I need and how do I flash it?** The `xxxxx–xxxxx-squashfs-sysupgrade.bin` image from the LoRa Gateway Firmware page, flashed from System → Firmware Upgrade (uncheck Preserve Settings), or over SSH via `/sbin/sysupgrade –n /var/Your_Image`.

**Does the LPS8N work with ChirpStack?** Yes: flash the ChirpStack v3 or v4 gateway-bridge firmware, or install the ChirpStack MQTT forwarder with `opkg` and point the packet forwarder at `localhost:1700`.

**What is in the box?** The gateway, one stick antenna for the LoRa RF part and the paper box. No power adapter, cable, SIM, DIN clip or mounting kit is listed.

### Downloads and technical documents

| Resource                            | Link                                                                                           | Purpose                                                              |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| LPS8N user manual (primary source)  | https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/lps8n/                           | Specification, setup, Web UI, FAQ                                    |
| Dragino Documentation Center        | https://wiki.dragino.com/                                                                      | All gateways and end nodes                                           |
| LoRaWAN gateway product list        | https://wiki.dragino.com/docs/LoRaWAN-Gateway/                                                 | Compare LPS8N with LPS8v2, LG308N, DLOS8N                            |
| LoRa Gateway firmware               | https://www.dragino.com/downloads/                                                             | LPS8N `squashfs-sysupgrade.bin` images (browser User-Agent required) |
| Dragino OpenWrt source (LEDE 18.06) | https://github.com/dragino/openwrt\_lede-18.06                                                 | Build your own firmware                                              |
| ChirpStack integration guide        | https://wiki.dragino.com/docs/LoRaWAN-Server/network-server/chirpstack/                        | Gateway bridge and MQTT forwarder                                    |
| ChirpStack MQTT forwarder package   | https://artifacts.chirpstack.io/downloads/chirpstack-mqtt-forwarder/vendor/dragino/mips\_24kc/ | `chirpstack-mqtt-forwarder_4.3.0-r1_mips_24kc.ipk`                   |
| ABP communication without a server  | https://wiki.dragino.com/docs/LoRaWAN-Gateway/                                                 | Serverless ABP mode and MQTT forward instruction                     |
| Dragino support                     | mailto:support@dragino.com                                                                     | Monday–Friday 09:00–18:00 GMT+8                                      |

### References and validation

This page was written from the Dragino Documentation Center LPS8N user manual (sections 1–14: introduction, specifications, LED and button description, access instructions, TTN v3 walkthrough, Web UI pages, additional features, Linux system, firmware upgrade, FAQ including DIN rail mounting, troubleshooting and packing info) and cross-checked against the six LPS8N / LPS8NP retailer rows in the workbook. No LPS8N was powered, configured or tested. Documented inconsistencies are preserved and labelled: the "German Manual" heading above an English page, the PoE line being LPS8NP-only, the GPS footnote on the LoRaWAN page, the 470 MHz antenna in the packing list, CN470 in the frequency-plan screenshot, the missing power adapter in the packing list and the firmware links that point at the shared LPS8 folder. Values the manual does not publish — power consumption, IP rating, operating temperature — are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LG308N indoor gateway](dragino-lg308n-indoor-gateway.md) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [DLOS8N outdoor gateway](dragino-dlos8n-outdoor-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](../rakwireless/rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAKwireless hub](../rakwireless/) · [AIoT documentation overview](../aiot-wiki-home-page.md)
