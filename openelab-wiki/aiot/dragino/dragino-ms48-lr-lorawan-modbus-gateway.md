---
description: >-
  Dragino MS48-LR LoRaWAN-to-Modbus gateway guide: SX1302 hardware, RS485 and
  RS232 interfaces, 12–24 V power, 868/915 MHz and EC25 4G variants, first-boot
  access, built-in ChirpStack and Node-RED, Modb
keywords:
  - Dragino MS48-LR
  - MS48-LR Modbus gateway
  - MS48-LR LoRaWAN Modbus
  - MS48-LR specifications
  - MS48-LR RS485
  - MS48-LR RS232
  - MS48-LR built-in ChirpStack
  - MS48-LR Modbus register
  - LoRaWAN to Modbus RTU
  - LoRaWAN to Modbus TCP
  - Dragino Modbus gateway
  - MS48-LR 4G EC25
  - MS48-LR power consumption
  - MS48-LR troubleshooting
  - LoRaWAN PLC gateway
---

# Dragino MS48-LR LoRaWAN-to-Modbus Gateway: Specs, RS485, Registers and Downlinks

{% hint style="info" %}
**Exact model and purpose.** This page covers the **Dragino MS48-LR**, an open-source indoor LoRaWAN gateway that presents LoRaWAN sensor data as **Modbus RTU (RS485) and Modbus TCP registers** for a PLC, HMI or SCADA system. It contains a multi-channel SX1302/SX1250 LoRaWAN radio, a quad-core Linux host, Ethernet, Wi-Fi, optional Quectel EC25 4G, one RS485 port, one RS232 port and a factory-installed ChirpStack v4 network server plus Node-RED. Dragino's order code is **MS48-LR-XXX-YYY**, for example `MS48-LR-EU868-EC25-E`; `XXX` is `AS923`, `AU915`, `EU868`, `KR920`, `US915` or `IN865`, and `YYY` is the optional cellular module (`EC25-E`, `-AFX`, `-AUX` or `-J`). Retailers use `MS48-LR-EU868` and `MS48-LR-EU868-EC25-E`. It is not a passive RS485-to-LoRaWAN node converter like the RAK2470; it is a gateway with a Modbus slave server.
{% endhint %}

### What the MS48-LR is — and what it is not

The MS48-LR is designed for the gap between a LoRaWAN sensor network and industrial automation. Instead of sending MQTT or HTTP into a middleware layer, the gateway writes decoded LoRaWAN payloads into **Modbus holding registers** that a PLC can poll with **function code 03**. A PLC can also write to downlink registers with function code 16, and the MS48-LR queues a LoRaWAN downlink to the target sensor. The official manual describes it as a gateway that converts LoRaWAN to Modbus RTU or Modbus TCP, with a built-in ChirpStack network server and Node-RED application server. The radio uses a Semtech SX1250 front end with up to −140 dBm sensitivity, 10 programmable parallel demodulation paths and 8×8 channel LoRa packet detectors.

![Dragino MS48-LR LoRaWAN-to-Modbus gateway with RS485 and RS232 terminals](https://wiki.dragino.com/assets/images/image-20231127105359-1-50af781295296062b048bc004f5057eb.png)

_Dragino MS48-LR LoRaWAN-to-Modbus gateway. The metal enclosure exposes RS485 and RS232 terminals, an Ethernet port, USB and antenna connectors; it is an indoor DIN/desktop unit with a 12–24 V DC input. Source: Dragino Documentation Center, MS48-LR user manual._

What it is **not**: it is not a LoRaWAN end device, not a Modbus master, and not an outdoor gateway. The MS48-LR acts as a **Modbus slave** (RTU and/or TCP), so the PLC is the master that polls it. It does not scan arbitrary Modbus meters on its own; it receives LoRaWAN uplinks and maps their decoded fields into its own register space. It also does not include a cellular modem unless the `YYY` suffix says so, and it does not include a power supply in the documented packing information.

### Variant matrix and order information

| Order-code element      | Options in the official manual                                                                                                          | What it changes                                                                                                                                                            | Retailer codes in the workbook |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Frequency band (`XXX`)  | `EU868`, `IN865`, `KR920`, `AS923`, `AU915`, `US915`                                                                                    | RF filter and available regional plans. The 868 hardware covers 863–870 MHz (EU868, RU864, IN865, KZ865); the 915 hardware covers 902–928 MHz (US915, AU915, AS923, KR920) | `MS48-LR-EU868`                |
| Cellular option (`YYY`) | None, `EC25-E` (EMEA, Korea, Thailand, India), `EC25-AFX` (Americas), `EC25-AUX` (Latin America, New Zealand, Taiwan), `EC25-J` (Japan) | Adds a Quectel EC25 LTE modem, standard SIM slot and two 4G antennas; 4G can be main or back-up WAN                                                                        | `MS48-LR-EU868-EC25-E`         |
| Fieldbus ports          | RS485 on `/dev/ttyS1`, RS232 on `/dev/ttyS2`, plus Modbus TCP over Ethernet                                                             | Determines how the PLC connects; all three can be used subject to the same register map                                                                                    | Not a separate SKU             |
| Power                   | 12–24 V DC, 2 A                                                                                                                         | The unit is not a 5 V device; do not connect a USB supply                                                                                                                  | Not a separate SKU             |

**Which one to buy.** Select the band for the region and the EC25 variant for the carrier only if the plant has no Ethernet or Wi-Fi. The non-cellular model has no SIM slot. Because the MS48-LR is a Modbus slave, confirm the PLC's serial parameters and whether it supports Modbus TCP or only RTU before choosing the cable and port. Allow for an isolated 12–24 V supply; industrial installations should also provide surge protection on the RS485 trunk and a clean earth reference.

### Official specifications

| Category                          | Specification from the MS48-LR manual                                                                                                                                                                                                                                                                     |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Processor and memory              | Quad-core Cortex-A7 at 1.2 GHz, 512 MB RAM, 4 GB eMMC                                                                                                                                                                                                                                                     |
| Wired interface                   | 1 × 10M/100M RJ45 Ethernet; USB 2.0 host × 1; Mini-PCIe × 1                                                                                                                                                                                                                                               |
| Fieldbus                          | RS485 × 1 on `/dev/ttyS1`; RS232 × 1 on `/dev/ttyS2`                                                                                                                                                                                                                                                      |
| Wi-Fi                             | IEEE 802.11 b/g/n, 2.4 GHz                                                                                                                                                                                                                                                                                |
| LoRaWAN radio                     | Up to −140 dBm sensitivity with SX1250 Tx/Rx front end; 70 dB CW interferer rejection at 1 MHz; 10 programmable parallel demodulation paths; 8×8 channel LoRa packet detectors; SF5–SF12 demodulators; 125/250/500 kHz; (G)FSK; dual digital TX/RX front end; antenna diversity or simultaneous dual-band |
| Cellular (optional)               | Quectel EC25 LTE module, standard SIM slot, two 4G sticker antennas, up to 150 Mbps downlink / 50 Mbps uplink, MIMO                                                                                                                                                                                       |
| Power input                       | 12–24 V DC, 2 A                                                                                                                                                                                                                                                                                           |
| Operating and storage temperature | −20 to +70 °C                                                                                                                                                                                                                                                                                             |
| Software features                 | Built-in ChirpStack v4 network server, Node-RED, Semtech UDP, Basic Station, Modbus RTU/TCP slave, Modbus downlink registers, NTP/chrony, backup/restore, Remote.it                                                                                                                                       |
| Not published                     | IP rating, enclosure material, weight, package dimensions, ingress-protection rating for fieldbus terminals, GPS, lightning protection                                                                                                                                                                    |

### Specification conflicts and documentation gaps

| Conflict or gap                                     | What the manual says                                                                                           | How to treat it                                                                                                                                                     |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Register-range arithmetic in the old Modbus example | The example maps register start `0xABCD` with length 14 and calls the range `0xABCD–0xABE1`                    | A length of 14 registers starting at `0xABCD` ends at `0xABDA`, not `0xABE1`. Treat the start/length fields as authoritative and calculate the end address yourself |
| Downlink register range wording                     | A second example says address `0x10` with length 3 gives `0x10–0x13`                                           | Three registers starting at `0x10` cover `0x10`, `0x11` and `0x12`. Confirm the written-offset convention in the current Web UI before programming the PLC          |
| Command typo in the full-storage fix                | The storage-recovery section prints `chmod +` before running the patch script                                  | Use a valid command such as `chmod +x /tmp/ms48_patch_1739257261` after downloading the file; verify the script before running                                      |
| `df -sh` typo                                       | The check-storage section uses `df -sh` in one place                                                           | The normal command is `df -h`                                                                                                                                       |
| Power table column alignment                        | The extracted table has a header "Input Power (+12V)" and columns that do not align cleanly in text extraction | Use the source table in the manual and the values reproduced below; do not treat the extraction artifacts as additional columns                                     |
| Built-in server versions                            | Current images use ChirpStack v4; older tutorials may show a TTN Stack image                                   | Check the Server menu and firmware before following a tutorial                                                                                                      |
| Modbus FPort overwrite                              | Status uplinks on FPort 5 can overwrite registers with `0` if not filtered                                     | Use the per-DevEUI "Accept Fport" setting or place application data on a dedicated port                                                                             |

### Retailer listings recorded in the workbook (18 December 2026)

| Retailer | Retailer SKU              | Price recorded                               | VAT treatment in the workbook | Interpretation                                |
| -------- | ------------------------- | -------------------------------------------- | ----------------------------- | --------------------------------------------- |
| IoT-Shop | No manufacturer SKU shown | €220.03                                      | Price includes VAT            | Basic MS48-LR listing; confirm band and modem |
| Antratek | `MS48-LR-EU868`           | €236.81 including VAT; €199.00 excluding VAT | Both figures recorded         | EU868, no 4G modem                            |
| Antratek | `MS48-LR-EU868-EC25-E`    | €308.21 including VAT; €259.00 excluding VAT | Both figures recorded         | EU868 with EC25-E                             |
| EXP-Tech | `MS48-LR-EU868`           | €209.00                                      | Price excludes VAT            | EU868, no 4G modem                            |
| EXP-Tech | `MS48-LR-EU868-EC25-E`    | €239.00                                      | Price excludes VAT            | EU868 with EC25-E                             |

The table preserves the workbook's retailer SKUs and VAT conventions. Reseller codes are not necessarily Dragino order codes; confirm the exact band and cellular module before ordering. Prices exclude shipping and duties unless stated, and are snapshots rather than live quotations.

### LEDs, buttons, interfaces and wiring

The MS48-LR has six LEDs. **LED1 (ETH)** blinks green when Ethernet is connected. **LED2 (RET)** indicates the reload/restore button state: solid green after a 4–5 second hold for network reload, blinking green after a 10-second hold for restore. **LED3** is marked undefined in the manual. **LED4 (Power)** is solid green when powered. **LED5 (WiFi)** is solid when Wi-Fi WAN is connected, blinking when it failed, and off when Wi-Fi is not enabled. **LED6 (SYS)** is solid green when the gateway is alive and connected to a LoRaWAN server, blinking green when no LoRaWAN connection exists or the unit is booting, and off when there is no Internet.

There are two buttons: **RST** restarts the unit, and **Toggle** has the two hold functions: 4–5 seconds reloads the network configuration and re-initialises Wi-Fi; more than 10 seconds restores factory defaults. Export the configuration and local server data first. The manual does not state that the MS48-LR factory reset preserves the built-in ChirpStack database as clearly as the LPS8v2 manual does, so treat the server data as at risk and back it up.

The RS485 port is `/dev/ttyS1` and needs **GPIO21** as its direction control. The documented bring-up is: `echo 21 > /sys/class/gpio/export`, `echo out > /sys/class/gpio/gpio21/direction`; for transmit set GPIO21 low and write bytes to `/dev/ttyS1`; for receive set GPIO21 high and read with `cat /dev/ttyS1 | xxd -p -u`. The RS232 port is `/dev/ttyS2`. Use an isolated RS485 transceiver and a 120 Ω termination resistor at the physical ends of a long bus; the manual's GPIO sequence is for the on-board transceiver, not for an external USB adapter.

![MS48-LR RS485 and RS232 interface details](https://wiki.dragino.com/assets/images/image-20240108150505-1-4266f7670d760f7f2b1a0752d23ea1dc.png)

_The MS48-LR fieldbus interfaces: RS485 is on `/dev/ttyS1` with GPIO21 direction control; RS232 is on `/dev/ttyS2`. Source: Dragino Documentation Center, MS48-LR hardware section._

### First access and network setup

The MS48-LR is configured initially as a Wi-Fi access point. Join `dragino-xxxxxx` with password `dragino+dragino` (on current software) and open `http://10.130.1.1/`. Only one client can join the access point at a time. The Web login accepts **root / dragino** and, according to the manual, **admin / dragino** for Web-only access; root is required for SSH. Ethernet DHCP, Wi-Fi client mode and the fallback IP offer the other access paths. For the fallback path, set the PC to `172.31.255.253`, mask `255.255.255.252`, gateway `172.31.255.254`, and browse to `http://172.31.255.254/`.

![MS48-LR Web UI login](https://wiki.dragino.com/assets/images/image-20240320134426-1-8700815e17c3ad531c6bb5a150f3f220.png)

_The MS48-LR Web UI login. Default Web accounts are root / dragino and admin / dragino; only root can use SSH. Change both passwords at commissioning. Source: Dragino Documentation Center, MS48-LR access section._

### Step-by-step commissioning

#### Step 1 — Establish Ethernet or Wi-Fi backhaul

Connect Ethernet to a DHCP router or use the first-boot access point to configure Wi-Fi client mode. Open **Network → Wi-Fi**, survey for the upstream SSID, enter the passphrase, and apply. For an EC25 unit, power off, insert the SIM, power on, open **Network → Cellular**, enter the carrier APN (it cannot be empty), choose main or back-up WAN, and check the Home page. A green tick means Internet, yellow means an IP address without the active route, and red means no connection.

#### Step 2 — Set the loRa frequency plan and gateway EUI

Open **LoRa → LoRa** and choose the regional plan for the hardware band. The 868 MHz unit supports 863–870 MHz plans (EU868, RU864, IN865, KZ865); the 915 MHz unit supports 902–928 MHz plans (US915, AU915, AS923, KR920). Record the gateway EUI from the LoRaWAN Semtech UDP page and the device label. Do not run a plan outside the front-end filter range.

![MS48-LR LoRa frequency configuration page](https://wiki.dragino.com/assets/images/image-20231109145418-1-2e9d2eafbfa529af397010c0e3712c54.png)

_The MS48-LR LoRa → LoRa page. The selected frequency plan must match the hardware band; the LoRa log confirms the channels after the radio restarts. Source: Dragino Documentation Center, MS48-LR Web UI section._

#### Step 3 — Choose the network server

For **external TTN v3 or ChirpStack**, use **LoRaWAN → Semtech UDP**, enter the regional server address and register the gateway EUI in the LNS. For certificate-based networks, use **LoRaWAN → Basic Station** with the LNS URI and certificates. For a local proof of concept, use the built-in **ChirpStack v4** server: open the Server page, launch ChirpStack, log in with the current manual's credentials (admin / admin on current ChirpStack builds), register the gateway, create a device profile and application, and add the sensor with its DevEUI, JoinEUI and AppKey.

![MS48-LR LoRaWAN Semtech UDP page](https://wiki.dragino.com/assets/images/image-20231109145535-2-e11a5cb86d578475d5b79a4ae4a75db3.png)

_The MS48-LR LoRaWAN Semtech UDP page. For the built-in-server workflow, this page supplies the gateway EUI and server settings that are repeated in ChirpStack. Source: Dragino Documentation Center, MS48-LR Web UI section._

#### Step 4 — Add a payload decoder

ChirpStack must decode the sensor's binary payload before the Modbus bridge can map fields into registers. On the built-in server, open the device profile's codec tab and attach the Dragino decoder for the sensor model (the manual uses an LHT65N as the example). On an external server, install the corresponding decoder in the device profile or application. Send a test uplink and confirm that the decoded JSON contains named fields such as temperature and humidity. A raw base64 payload with no decoded object cannot populate Modbus registers correctly.

#### Step 5 — Enable the built-in LNS and open the Modbus page

In the MS48-LR Web UI, enable the built-in LoRaWAN network server, then open the Modbus slave configuration. Current firmware calls this the new-style Modbus page; older firmware used a simpler "Enable Modbus Slave" page. Both are documented, and the register semantics are the same. Configure the slave mode as RTU over RS485, TCP on port 502, or both. Enter the downlink token only if the PLC will write set-points to sensors.

![MS48-LR built-in ChirpStack login](https://wiki.dragino.com/assets/images/image-20231110170323-4-89470d0672300223933896e97091a684.png)

_The MS48-LR built-in ChirpStack server. The built-in LNS is optional; if an external network server is used, the Modbus bridge still needs decoded data from the built-in stack or an equivalent local feed. Source: Dragino Documentation Center, MS48-LR built-in server section._

#### Step 6 — Map a sensor to registers

In the Modbus object table, create an object for the sensor. The important fields in the new interface are **Device EUI**, **Payload Register Start**, **Payload Register Length**, **Decode Register Start**, **Decode Register Length**, **Decode Key Provider**, optional **Downlink Register Start/Length**, and **Filter Fport**.

* **Payload Register Start** is the first register holding the raw LoRaWAN payload as forwarded by the built-in server. It is normally 16 or a project-specific base such as `0xABCD`.
* **Payload Register Length** is the number of 16-bit registers allocated to the forwarded record. Dragino notes that a typical Dragino payload of 11 bytes occupies 6 registers, but the forwarded record also adds DevAddr (2 bytes), FCnt (1), RSSI (1) and date (2), so the default register length should be greater than 12 bytes' worth of registers. Size from the actual payload, and keep one sensor per register range.
* **Decode Register Start** is a separate hex address where the decoded application fields begin. **Decode Register Length** defaults to 4; use 2 registers for 16-bit integers and 4 registers for IEEE-754 floats or negative values.
* **Decode Key Provider** selects how the codec is obtained. The manual recommends **Built-in Server**, which fetches the device's ChirpStack decoder; Maker and Custom are for other codecs.
* **Filter Fport** restricts which LoRaWAN application port is accepted, from 1 to 255. If left blank, all ports are accepted. Use it to stop status uplinks on FPort 5 from overwriting application registers with zero; an example carries data on FPort 2.

A worked map, assuming a float temperature in the first decoded register: allocate payload registers `0x0100`–`0x010F` (length 16), decode registers `0x0200`–`0x0203` (length 4), accept FPort 2, and tell the PLC to read `0x0200` with FC03 and interpret the 32-bit word order as IEEE-754. Verify the word order against the gateway's Web display before writing PLC logic.

![MS48-LR Modbus register mapping for a LoRaWAN sensor](https://wiki.dragino.com/assets/images/image-20231111105300-3-c5fc5b6ef8ed4b7e596bc2bcc1f1ce31.png)

_An MS48-LR Modbus object mapping example. Payload registers hold the raw forwarded record, while decode registers hold the decoded field; the two ranges must not overlap. Source: Dragino Documentation Center, MS48-LR Modbus section._

#### Step 7 — Configure the PLC or Modbus master

For **Modbus RTU**, wire the PLC to the MS48-LR RS485 terminals, set the PLC to **9600 baud, no parity, 1 stop bit** as in the manual's example, enable function code 03, and set the response timeout to more than 3000 ms. For **Modbus TCP**, point the PLC at the gateway's LAN IP and slave port (for example 502), with a connect timeout above 3000 ms. If the MS48-LR is on a different subnet, fix routing before troubleshooting Modbus. Read the decode registers first and confirm values change when a sensor uplink arrives.

#### Step 8 — Test downlink control

To send a set-point, create a ChirpStack **API key** (menu API Keys), paste it into the Modbus page's **Downlink token** field and reload the service, then configure downlink registers for the device: Device EUI, Downlink Register Start, and Downlink Register Length. Use **function code 16** to write the register block. Downlink registers should not already hold application data, and each register is 16 bits by default. The manual's example writes `0x0301`, `0xFFFF`, `0xFF01` into a three-register block and shows the gateway converting this into the downlink payload `030101`. Because a single-byte downlink has special handling in Modbus TCP, confirm the byte order in the sensor manual and in the ChirpStack Queue page after the write.

![MS48-LR Modbus downlink register configuration](https://wiki.dragino.com/assets/images/image-20241230112132-4-3f762726b6a930f584fbba9fe1e2e220.jpeg)

_The MS48-LR Modbus downlink configuration. A PLC writes the downlink registers with FC16; the gateway queues the resulting LoRaWAN payload to the sensor through ChirpStack. Source: Dragino Documentation Center, MS48-LR downlink example._

### Modbus register semantics and scaling

Modbus registers are 16 bits wide, while LoRa sensors commonly report 32-bit integers or IEEE-754 floats. Two conventions must be agreed between the gateway map and the PLC: **word order** (high word first or low word first) and **byte order inside each register**. The MS48-LR manual's IEEE-754 examples imply a 32-bit big-endian representation: `23.20` → `4037333333333333`, `−23.20` → `C037333333333333`, and `23` → `4037000000000000`. If the PLC reads `4037` then `3333`, it sees the same value as the gateway; if it sees `3333` then `4037`, change the PLC's float word order rather than re-scaling the number.

For unsigned integers, a 16-bit value occupies one register; a 32-bit value occupies two and may exceed 65535, so the PLC must combine two registers. To create a simple engineering-unit value, decide whether scaling happens in the sensor, in the ChirpStack decoder, or in the PLC. The safest pattern is to let the ChirpStack decoder output a JSON number in engineering units, place that float in the decode registers, and let the PLC read it directly. Avoid multiplying in two places; a double-scaled temperature is a common commissioning error.

Reserve register ranges generously. The payload block is a raw copy of the forwarded record and can change when the network server or firmware changes its metadata format. The decode block is what the PLC should depend on. Keep a wire sheet with: sensor model, DevEUI, FPort, payload register base and length, decode register base and length, data type, word order, and any scaling. Update it whenever a device or codec changes.

### RS232 and Node-RED example

The RS232 port is not only for Modbus. The manual includes a Node-RED example where an **LHT65N temperature sensor** controls an **RS232 relay**. The flow, named **`MS48-LR read LHT65N's temperature control RS232 relay.json`**, connects Node-RED to the local ChirpStack MQTT broker, receives the decoded temperature, compares it with a threshold and writes a serial command to `/dev/ttyS2`. This is useful for retrofitting simple serial devices that are not Modbus slaves themselves.

Before importing the flow, confirm the relay's serial protocol (baud rate, command terminator and relay channel), install the Node-RED serial node if it is not already present, and test the command from a terminal first with `stty` and `printf`. Keep the RS232 cable short in electrically noisy cabinets and use an isolated converter if the relay and gateway have separate power supplies.

### Power analysis and supply sizing

The MS48-LR is specified for **12–24 V DC, 2 A**. Dragino publishes a measured power table at +12 V. The extracted rows are reproduced below; the source table's column alignment is imperfect, so treat the headline pairs as the reliable data and verify the table in the current manual before designing a supply.

| Operating state in the manual     | Current at +12 V | Power         |
| --------------------------------- | ---------------- | ------------- |
| Starting                          | 90–190 mA        | 1.08–2.28 W   |
| No network                        | 179–210 mA       | 2.148–2.52 W  |
| Wi-Fi + Internet, LoRa starting   | 137–178 mA       | 1.644–2.136 W |
| Wi-Fi + Internet + 4G             | 144–201 mA       | 1.728–2.412 W |
| Wi-Fi + Internet + 4G + 64 GB USB | 172–225 mA       | 2.1–2.7 W     |
| 4G only, LoRa starting            | 161–226 mA       | 1.932–2.712 W |
| Wi-Fi + Internet + 64 GB USB      | 162–193 mA       | 1.956–2.316 W |
| Manual send                       | 377 mA           | 4.524 W       |
| Manual receive                    | 175 mA           | 2.1 W         |

A 12 V 2 A supply therefore has ample margin for one gateway, even during a manual transmit burst. For a 24 V cabinet bus, use a DC-DC converter rated for at least 1 A at 12 V and account for cable drop. For a UPS, the measured idle-to-4G range is roughly 1.7–2.7 W; add 20–30% for converter losses and battery ageing. Example: 2.7 W for 24 hours is 64.8 Wh; a 12 V 7 Ah battery is nominally 84 Wh, so after 80% depth and 85% converter efficiency about 57 Wh is usable, giving roughly 21 hours at that load. This is a planning estimate from the manual's table, not a runtime guarantee.

When the gateway also powers a 64 GB USB device or a high-current sensor load, check the supply's continuous current and the terminal temperature. Brown-outs can look like random reboots or dropped LoRaWAN sessions, so measure the 12 V rail at the terminal during a transmit burst before blaming firmware.

### LoRaWAN-to-Modbus worked examples

#### Example 1 — Temperature and humidity into a PLC

A PLC polls holding registers `0x0200`–`0x0203` every second with FC03. Register `0x0200`–`0x0201` holds temperature as an IEEE-754 float, `0x0202` holds relative humidity as an unsigned integer, and `0x0203` holds battery voltage in millivolts divided by 100. In the MS48-LR, map the LHT65N to payload registers starting at `0x0100` with length 16, decode registers starting at `0x0200` with length 8, and FPort 2. The ChirpStack decoder emits a JSON object with the four fields; the Modbus page packs them in declaration order. On the PLC, read a block of eight registers and unpack floats with the word order confirmed against the Web UI. Log one raw uplink and one PLC read side by side during acceptance.

#### Example 2 — Downlink set-point through FC16

The PLC needs to change a sensor's report interval or alarm threshold. The gateway creates a downlink register block at `0x0300` with length 3, and the PLC writes three registers with FC16. The MS48-LR converts the block into the sensor's downlink payload and queues it in ChirpStack. The manual's three-register example is `0301`, `FFFF`, `FF01`, which becomes `030101`. After the write, open the ChirpStack **Queue** page and then **Gateway Traffic** to confirm the downlink was transmitted and, if the sensor supports confirmation, acknowledged. Because the write is not idempotent if the PLC repeats it before the queue drains, use a PLC one-shot or a handshake register.

#### Example 3 — RS485 Modbus RTU to a legacy HMI

A legacy HMI is RS485-only. Wire A/B to the MS48-LR RS485 terminals, set the HMI to 9600 8N1 and slave ID as configured on the gateway, and poll the decode registers with FC03. Keep the response timeout above 3000 ms as the manual recommends. If the bus has other slaves, put the MS48-LR at the end of the trunk with 120 Ω termination. Check that the HMI's register addressing is zero-based or one-based consistent with the gateway's displayed map; a one-register offset is a common reason a poll succeeds but the value is wrong.

#### Example 4 — Case study: LoRaWAN sensor controlling a relay

Dragino publishes a case study titled around controlling a relay through LoRaWAN and Modbus, with an operation video. The concept is the same as the RS232 Node-RED example: a LoRaWAN sensor reports a condition, the MS48-LR decodes it, and either the Modbus map exposes it to a PLC or a Node-RED flow drives a local relay. The case study is useful for understanding the intended architecture, but it is a vendor demonstration and not a certification for safety-critical control. Interlock safety functions in hard-wired hardware, not in a LoRaWAN downlink.

### Deployment scenarios

| Scenario                                    | Recommended configuration                                     | Main risk                                              |
| ------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------ |
| Factory floor PLC reads temperature sensors | MS48-LR-EU868, Ethernet, Modbus TCP to PLC, LHT65N on FPort 2 | Register-map errors, IP conflicts                      |
| Legacy HMI on RS485                         | MS48-LR-EU868, RS485 RTU at 9600 8N1, decode registers only   | Wrong A/B polarity, missing termination                |
| Remote pumping station                      | MS48-LR-EU868-EC25-E, 4G backhaul, local Modbus TCP           | Carrier NAT, SIM data cap, 12–24 V supply              |
| Simple relay automation                     | Node-RED flow over RS232, LHT65N threshold                    | Do not use for safety interlock                        |
| Battery-backed cabinet                      | 12 V supply from UPS, measured 2.7 W planning load            | Battery ageing and cold-temperature capacity           |
| Multi-sensor line                           | One register block per sensor, FPort filter, documented map   | Overlapping ranges and status packets overwriting data |

### Acceptance testing and maintenance

Acceptance should include: a label/firmware/EUI record; confirmation of band and power polarity; a network route test; a LoRaWAN join and decoded uplink; a Modbus read of raw payload registers; a Modbus read of decoded registers; an FC16 write and Queue confirmation for one downlink; an RS485 or RS232 loopback test if used; and a 24-hour soak with the PLC polling. Export the system configuration, the ChirpStack application/device database and any Node-RED flows. Document the register map with word order and scaling, and store it next to the PLC program.

Maintenance checks: clear dust from the enclosure vents, verify terminal torque, inspect the RS485 shield and termination, check storage with `df -h`, confirm NTP time and the LoRaWAN connection after every update, and rotate default passwords. Dragino's manual includes a storage-recovery procedure that prunes Docker data or migrates the Docker ChirpStack to a binary deployment; back up the server before running it. Do not run a downloaded patch script without reading it.

### Troubleshooting

| Symptom                               | Likely cause and documented remedy                                                                                         |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Manual update appears stuck           | Wait about ten minutes and check the update log; the operation can be silent                                               |
| Need to reset the built-in server     | Use Server → Network Server → Reset; export the configuration first                                                        |
| Modbus TCP downlink of one byte fails | The manual documents a single-byte downlink workaround; confirm the register block and byte order                          |
| Storage full                          | Check `df -h` instead of the manual's `df -sh` typo; use the documented Docker prune or binary-migration patch with backup |
| PLC reads zero after an uplink        | Check FPort filter and whether an FPort 5 status packet overwrote the decode range                                         |
| Gateway online, no sensors            | Confirm frequency plan, sub-band, device keys, FPort and LoRa log                                                          |
| Modbus RTU gives no response          | Check A/B polarity, baud 9600 8N1, slave ID, termination and timeout >3000 ms; test with a USB-RS485 adapter               |
| Modbus TCP times out                  | Confirm the PLC and gateway are routed, port 502 is open, and the slave is enabled in the correct mode                     |
| Decoded float is nonsense             | Check IEEE-754 word order and whether the decoder outputs a float or an integer; align the PLC data type                   |
| Downlink never leaves the gateway     | Confirm the ChirpStack API token, downlink registers, Queue page and sensor's downlink window                              |
| Gateway reboots during transmission   | Measure the 12–24 V rail; use a supply with margin and check terminal voltage                                              |
| Wi-Fi client fails                    | Re-enter the SSID/passphrase, confirm 2.4 GHz compatibility and DHCP, and use Ethernet as fallback                         |
| 4G does not connect                   | Check SIM, APN (not empty), antenna, EC25 variant and modem log                                                            |

### Downloads and official resources

| Resource                         | Where to find it                                                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| MS48-LR user manual              | Dragino Documentation Center: [https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/ms48-lr/](https://wiki.dragino.com/docs/LoRaWAN-Gateway/indoor-gateways/ms48-lr/) |
| MS48-LR firmware and patch notes | Linked from the MS48-LR manual and Dragino firmware pages                                                                                                                      |
| Full-storage patch               | `https://repo.dragino.com/release/patch/ms48_patch_1739257261` as printed in the manual; inspect before executing                                                              |
| Node-RED RS232 flow              | `MS48-LR read LHT65N's temperature control RS232 relay.json`, linked in the manual                                                                                             |
| Case-study image and video       | Linked in the MS48-LR case-study section                                                                                                                                       |
| Dragino Documentation Center     | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                         |
| Dragino downloads                | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                       |
| Dragino GitHub                   | [https://github.com/dragino](https://github.com/dragino)                                                                                                                       |

### Frequently asked questions

**Is the MS48-LR a Modbus master or slave?** It is a Modbus **slave**. A PLC or HMI is the master and polls the MS48-LR's registers. The gateway receives LoRaWAN uplinks and writes decoded values into those registers.

**Does it support both Modbus RTU and Modbus TCP?** Yes. RTU is available on the RS485 port and TCP over Ethernet; the manual documents enabling them and mapping registers. RS232 is also available for serial applications and Node-RED flows.

**Which Modbus function code reads sensor data?** Function code 03 (read holding registers) in the manual's examples. Downlink register writes use function code 16.

**Can a PLC send a downlink to a LoRaWAN sensor?** Yes, through the gateway's downlink registers and a ChirpStack API token. The PLC writes the downlink register block with FC16; the gateway converts it to a LoRaWAN payload and queues it in ChirpStack. Confirm the sensor's downlink format and use a one-shot write.

**Why does my value change to zero?** Status uplinks on FPort 5 can overwrite registers if no FPort filter is set. Set "Accept Fport" to the application port, such as 2.

**What is the register range for a length of 14 starting at 0xABCD?** Registers `0xABCD` through `0xABDA`. The manual's old example prints `0xABE1`, which does not match the length; trust the start and length fields and calculate the end in your PLC map.

**What power supply does it need?** 12–24 V DC, 2 A. The measured table at 12 V shows roughly 1.7–2.7 W in normal connected states and 4.5 W during a manual send. Do not power it from 5 V.

**Can it power a 64 GB USB device?** The manual includes a power row for Wi-Fi + Internet + 4G + 64 GB USB at 172–225 mA / 2.1–2.7 W at 12 V. Check the supply and USB device current; the gateway is not a general-purpose high-power USB charger.

**Does it have a built-in LoRaWAN server?** Current firmware includes ChirpStack v4 and Node-RED. You can use them for a local proof of concept or point the gateway at an external LNS. The Modbus bridge depends on decoded data, so the codec must be configured.

**Does the MS48-LR work outdoors?** The reviewed manual does not publish an IP rating or outdoor temperature range; the specified operating range is −20 to +70 °C. Install it in a protected cabinet if the site is outdoors.

**How do I back up the built-in server?** Use System → Backup to generate an archive and download it. The manual also describes moving the built-in server data to another MS48-LR by restoring the archive. Test the restore on a spare unit before relying on it.

**What is the difference between MS48-LR and a RAK2470?** The RAK2470 is a field device that converts RS485 Modbus meters to LoRaWAN. The MS48-LR is a LoRaWAN gateway that exposes network data as Modbus registers to a PLC. They solve opposite directions of the same problem.

### References and validation

This page was written from the Dragino Documentation Center MS48-LR user manual (introduction, specifications, LEDs and buttons, access, Web UI, built-in ChirpStack and Node-RED, Modbus RTU/TCP mapping, modbus downlink, RS232 Node-RED example, power table, NTP/backup, order information, case study, troubleshooting and FAQ) and cross-checked against the six MS48-LR retailer rows in the workbook. No MS48-LR was powered, configured or tested. Documented inconsistencies are preserved and labelled: register-range arithmetic in the old example, downlink range wording, the `chmod +` and `df -sh` typos, power-table column alignment and possible built-in-server version drift. Values the manual does not publish — IP rating, weight, package size, GPS and lightning protection — are marked as not published.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [LPS8N indoor gateway](dragino-lps8n-indoor-gateway.md) · [LG01v2 single-channel gateway](dragino-lg01v2-single-channel-gateway.md) · [RAK2470 RS485 Modbus to LoRaWAN converter](../rakwireless/rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAKwireless hub](../rakwireless/) · [AIoT documentation overview](../aiot-wiki-home-page.md)
