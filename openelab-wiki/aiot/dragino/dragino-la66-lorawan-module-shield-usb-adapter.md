---
description: >-
  Dragino LA66 LoRaWAN module guide: the bare SMD module, Arduino shield and USB
  adapter, AT command set, AT+SEND and AT+SENDB frames, FPort choice, join and
  OTAA keys, pin map, power budget, bootloader
keywords:
  - Dragino LA66
  - LA66 LoRaWAN module
  - LA66 Arduino shield
  - LA66 USB LoRaWAN adapter
  - LA66 AT commands
  - AT+SENDB example
  - LA66 FPort 2
  - LA66 pin mapping
  - LA66 datasheet specifications
  - LA66 firmware upgrade
  - LA66 bootloader V1.4
  - LA66 TTN join
  - LA66 USB v2
  - LA66 peer to peer firmware
  - Dragino LA66 price EU868
---

# Dragino LA66 LoRaWAN Module, Shield and USB Adapter: AT Commands, Payload, Firmware and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the three products built on the same **LA66** module: the bare SMD module `LA66-XXX`, the Arduino shield `LA66-LoRaWAN-Shield-XXX` and the USB adapter `LA66-USB-LoRaWAN-Adapter-XXX` (sold today as the V2 and listed by retailers as `LA66-USB-v2`), where `XXX` is the band (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470) or `PP` for peer-to-peer. There is **no ACT button**: the module joins on `AT+JOIN` over UART, and it has no sensor, no fixed FPort and no payload format of its own — your host sends the bytes. The separate **LA66S** module, the M2 USB adapter and the LTS5 are not covered here; no IP rating is printed.
{% endhint %}

### What Dragino LA66 LoRaWAN module is — and what it is not

The LA66 is a **LoRaWAN module, not a sensor node**. Dragino calls it “a small wireless LoRaWAN module” that includes the LoRaWAN v1.0.3 protocol, with a 32-bit 48 MHz CPU (FAQ 2.2 and 2.5 name the platform ASR6601), 256 KB flash, 64 KB RAM, a TCXO, an SMD antenna pad and an i-pex connector, on a 1.8–3.7 V supply. An external microcontroller — an Arduino Uno under the shield, a PC or Raspberry Pi through the USB adapter, or your own board on the bare module — talks to it on **Main TXD / Main RXD at 9600 baud** with AT commands (`AT+JOIN`, `AT+SEND`, `AT+SENDB`). Dragino says the same stack runs in more than a million end devices, that every module carries a world-unique OTAA key, and that open-source peer-to-peer firmware is available for non-LoRaWAN links.

**One module, three products.** The three datasheets share the module, the AT command set and most of the FAQ, so this page covers them together: the bare `LA66-XXX` module (module §1–§4), the `LA66-LoRaWAN-Shield-XXX` Arduino shield (RP-SMA jack, three-colour LED, BOOT ISP switch, JP6 power jumper, RESET button) and the `LA66-USB-LoRaWAN-Adapter-XXX` USB stick (CP2101/CP2102 bridge, spring antenna, 5 V). Module FAQ 2.1 sends readers to those two pages for worked examples.

**It has no payload format of its own.** There is no FPort table, no byte map and no sensor: the host picks the port, the length and the bytes. The PDF’s example `AT+SEND=0,2,5,happy` puts five ASCII characters on FPort 2, and `AT+SENDB=0,2,4,11223344` puts the four bytes `11 22 33 44` there. The decoder repository’s `LA66 USB` folder holds only the **location** payloads used by the Android app and the Python scripts (see Payload).

**What it is not.** It is not an end-node, a data logger or a gateway, it has no ACT button and no BLE menu: activation is `AT+JOIN` and every setting is an AT command on UART or in a downlink. It is not the **LA66S** (a separate module with its own wiki page), the M2 USB adapter or the LTS5. And it is not enclosed: no IP rating is printed — the bare module is a reflow-soldered SMD part, the shield an open Arduino board and the USB adapter a bare dongle.

### Variant, probe and order-code matrix

Three order codes built on one module, each with the same nine-way band suffix.

| Form factor     | Order code                     | Antenna                 | Input power printed                | Manual       |
| --------------- | ------------------------------ | ----------------------- | ---------------------------------- | ------------ |
| Bare SMD module | `LA66-XXX`                     | SMD antenna pad + i-pex | 1.8–3.7 V                          | module §1–§3 |
| Arduino shield  | `LA66-LoRaWAN-Shield-XXX`      | RP-SMA jack             | 1.8–3.7 V (copied from the module) | shield §1–§3 |
| USB adapter     | `LA66-USB-LoRaWAN-Adapter-XXX` | spring antenna + i-pex  | 5 V                                | USB §1–§3    |

`XXX` is the band: AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 or `PP`. `PP` is the peer-to-peer LoRa protocol order code and no frequency is printed beside it in any of the three order tables.

**Shield hardware (§1.4 drawing; the text only explains the LED).** Red LED = upstream packet; green on for 5 s = network connected; purple = downlink received. BOOT switch SW1: `FLASH` = LA66 software running mode, `ISP` = firmware upload mode. A power jumper (“used to evaluate consumption of LA66 module”), a RESET button, an RP-SMA jack, pins exposed from the LA66, and D10/D11 occupied when the jumper is fitted.

**USB adapter hardware (§1.4 drawing).** USB-A plug, a CP2102 USB-to-TTL bridge, a 4-pin header labelled `GND TXD RXD BOOT`, a RESET button, the LA66 module with its u.FL socket, and a helical spring “LoRa Antenna”. Three board revisions are named across the pages: `LA66_V1` needs the RST button pressed after plugging in, the V2 does not, and the **v1.2** “hardware design has eliminated the reset button”, so BOOT is shorted to RX with a wire instead (§1.10.2).

**Software options.** LoRaWAN 1.0.3 in Class A or C with OTAA (`AT+NJM=1`, default) or ABP (`AT+NJM=0`), plus an open-source peer-to-peer build for the `PP` order code; both are flashed over UART. The sibling `LA66S` module has its own manual and is not this product.

### Official specifications

| Parameter       | Official figure                                                      |
| --------------- | -------------------------------------------------------------------- |
| Protocol        | LoRaWAN 1.0.3 (OTAA or ABP); peer-to-peer firmware option            |
| CPU             | 32-bit 48 MHz (ASR6601 per FAQ 2.2/2.5 and the ASR6601 compile page) |
| Memory          | 256 KB flash, 64 KB RAM                                              |
| Input power     | 1.8–3.7 V (module); 5 V (USB adapter, bus-powered)                   |
| Sleep current   | <4 µA                                                                |
| Frequency range | 150–960 MHz                                                          |
| Transmit power  | +22 dBm constant                                                     |
| Sensitivity     | −148 dBm                                                             |
| TX current      | <90 mA at +17 dBm; 108 mA at +22 dBm                                 |
| RX current      | <9 mA                                                                |
| I/O voltage     | 3.3 V                                                                |
| Temperature     | storage −55…+125 °C; operating −40…+85 °C                            |
| Humidity        | storage 5–95 %, operating 10–95 %, non-condensing                    |
| Antenna         | SMD pad + i-pex (module); RP-SMA (shield); spring antenna (USB)      |
| Host interface  | UART on Main TXD / Main RXD, 9600 baud, 8N1, no flow control         |
| Firmware        | upgradable over UART; bootloader V1.4 shipped on the USB adapter     |

The table is the module’s §1.3 list, repeated verbatim on the shield page; the USB page substitutes 5 V and omits the <4 µA figure. There is no IP rating, no antenna gain and no LoRaWAN regional-parameter (RP) version anywhere in the three pages.

### Specifications the manual does not publish

There are no dimensions or weight for the shield or the USB adapter (only the module drawing gives 23.6 × 19.9 × 2.2 mm and about 2.15 g), no packing list or box size for any of the three, no antenna gain or VSWR, no current or regulator detail for the shield’s LED, level shifting or power jumper (the shield table simply repeats the module’s <4 µA and TX currents), no CP2102 current, no LoRaWAN regional-parameter version, no duty-cycle or airtime table for the `AT+DCS` setting, no certificate numbers behind the FCC statement, no flash-endurance figure, no frequency plan for the `PP` order code, and no description of the password prompt that the USB §1.5 boot banner prints. The manual also gives no reflow profile, pin-by-pin electrical table or land-pattern tolerance beyond the §1.7 drawing.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook holds EU868 listings from three retailers; prices are snapshots and VAT treatment differs (IoT-Shop shows VAT-inclusive prices, Antratek shows both, EXP-Tech excludes VAT).

| Retailer | Listing             | Price                       | What it is                                                         |
| -------- | ------------------- | --------------------------- | ------------------------------------------------------------------ |
| IoT-Shop | `DG-LA66`           | €11.78 incl.                | bare LA66 module                                                   |
| Antratek | `LA66-EU868`        | €12.97 incl. / €10.90 excl. | bare LA66 module                                                   |
| IoT-Shop | `DG-LA66-SHIELD`    | €22.49 incl.                | shield; the workbook notes the SKU is URL-derived and to verify it |
| Antratek | `LA66-Shield-EU868` | €23.68 incl. / €19.90 excl. | shield                                                             |
| EXP-Tech | `LA66-Shield-EU868` | €17.20 excl.                | shield                                                             |
| IoT-Shop | `DG-LA66-V2-USB`    | €23.68 incl.                | USB adapter V2, shared family documentation                        |
| Antratek | `LA66-USB-v2-EU868` | €27.25 incl. / €22.90 excl. | USB adapter V2                                                     |
| EXP-Tech | `LA66-v2-EU868`     | €22.40 excl.                | USB adapter V2, SKU column reads `LA66-v2`                         |

The lowest module price is IoT-Shop’s €11.78 including VAT — the only shop that undercuts Antratek’s €10.90 excluding VAT once tax is added — and EXP-Tech lists no bare module at all. The shield is cheapest at EXP-Tech (€17.20 excl., €19.90 excl. at Antratek, €22.49 incl. at IoT-Shop). For the USB adapter IoT-Shop is cheapest at €23.68 incl., below Antratek’s €22.90 and EXP-Tech’s €22.40 once VAT is added. The workbook marks the shield SKU as URL-derived and both USB rows “single listing / match not confirmed”, and the three shops disagree on the name — `LA66-V2-USB`, `LA66-USB-v2-EU868`, `LA66-v2-EU868`. No retailer lists the v1 board, the USB Type-C adapter, an ipex antenna or the bare module’s accessories, and none lists a band other than EU868.

### The official illustrations: what each figure shows

![Dragino LA66 LoRaWAN module](https://wiki.dragino.com/assets/images/image-20220719093358-2-1de81db90451b139f6ec5dd7b90f8491.png)

_The LA66 module (§1.1): shield can, u.FL connector and solder pads around the edge. Source: Dragino LA66 LoRaWAN Module §1.1._

![LA66 module dimension drawing](https://wiki.dragino.com/assets/images/image-20220718094750-3-3ef1a5058dab3c91d7db6f03e86ae7f7.png)

_The §1.5 drawing: 23.6 × 19.9 × 2.2 mm (±0.15 / ±0.15 / ±0.2) and about 2.15 g — figures that appear only in this image. Source: Dragino LA66 LoRaWAN Module §1.5._

![LA66 pin mapping with numbered pads](https://wiki.dragino.com/assets/images/image-20220720111850-1-c44b9e18961b39f41563e12eb3f58246.png)

_The §1.6 pin map: pads 1–18 left, 19–31 bottom (RSTN 26, PA13 27), 32–49 right (VCC 32/33, RXD 34, TXD 35), 50–62 top (VCC 52/55, ANT 58/60, GND 57/59/61/62). Source: Dragino LA66 LoRaWAN Module §1.6._

![Dragino LA66 LoRaWAN Shield for Arduino](https://wiki.dragino.com/assets/images/image-20220715000826-2-36dcbb6c9f7996726b7b696f1fc53534.png)

_The shield (§1.1) on the Arduino form factor, with the RP-SMA jack at one end. Source: Dragino LA66 LoRaWAN Shield §1.1._

![LA66 Shield pin mapping and LED](https://wiki.dragino.com/assets/images/image-20220817085048-1-fcef48762a0d487b185c9135f1ff115e.png)

_The §1.4 drawing: 3-colour LED, BOOT switch (FLASH / ISP), JP6 power jumper, RESET button, RP-SMA jack and D10/D11, which are occupied when the jumper is fitted. Source: Dragino LA66 LoRaWAN Shield §1.4._

![LA66 Shield stacked on an Arduino Uno](https://wiki.dragino.com/assets/images/image-20220723170210-2-51cefa7ec1e698df221f0783c016e63e.jpg)

_The §1.5 connection diagram for the AT-command example: the shield on the Uno with the USB lead to the PC. Source: Dragino LA66 LoRaWAN Shield §1.5._

![Join-TTN-network sketch, serial log and TTN live data](https://wiki.dragino.com/assets/images/image-20220723172938-9-e129bdc08b680c3b52ce09d651067354.png)

_The §1.6 result: the sketch, the serial console printing `JOINED` with RSSI −15, and TTN live data on FPort 2 (SF12BW125, SNR 12.2, RSSI −71, payload 11 22 33 44). Source: Dragino LA66 LoRaWAN Shield §1.6._

![LA66 Shield wired to a USB-TTL adapter for firmware upgrade](https://wiki.dragino.com/assets/images/image-20220602102240-4-a493c930f080eb600b4f5745fbfed547.png)

_The §1.9.2 photo: the shield linked to a USB-TTL adapter by GND, TXD and RXD wires with a yellow jumper on JP6. Source: Dragino LA66 LoRaWAN Shield §1.9.2._

![Tremo Programmer download settings](https://wiki.dragino.com/assets/images/image-20220602103357-7-693600bc7d28bd5add91c642035d35ef.png)

_The §1.9.3 screen: 921600 baud, the shield LA66 v1.0 20220530.bin loaded at 0x08000000, Start and Erase All. Source: Dragino LA66 LoRaWAN Shield §1.9.3._

![Dragino LA66 USB LoRaWAN adapter](https://wiki.dragino.com/assets/images/image-20220715001142-3-d716b5c7f10790d5e3f66ff285cf48f3.png)

_The USB adapter (§1.1): USB-A plug, 4-pin header, RESET button, LA66 module and helical spring antenna. Source: Dragino LA66 USB LoRaWAN Adapter §1.1._

![LA66 USB adapter pin mapping and block diagram](https://wiki.dragino.com/assets/images/image-20220813183239-3-1bbbec785069620901c7b031c9777dfa.png)

_The §1.4 drawing: header GND / TXD / RXD / BOOT, RESET button, LoRa antenna and the USB → CP2102 → LA66 block diagram. Source: Dragino LA66 USB LoRaWAN Adapter §1.4._

![LA66 USB serial console after reset: joined on US915](https://wiki.dragino.com/assets/images/image-20220602161935-10-75f745a1f73ea773c24af8e4cfcd9c49.png)

_The §1.5 serial window: image v1.0, stack DR-LWS-006, US915, DevEui …77 88, TX 904.100 MHz DR 0, RX 923.900 MHz DR 10, RSSI −74, `JOINED` — under the “Enter Password to Active AT Commands” banner. Source: Dragino LA66 USB LoRaWAN Adapter §1.5._

![LA66 USB adapter underside: spring antenna and ipex socket](https://wiki.dragino.com/assets/images/image-20231129155939-1-b5cec320a4d9a505006995610ba5202f.png)

_FAQ 2.4: the ASR6601 side of the adapter, the spring antenna and the u.FL socket, with a red box around C3, L1 and C6 to remove before fitting an external antenna. Source: Dragino LA66 USB LoRaWAN Adapter §2.4._

### Package contents, packing and the ACT button

None of the three pages has a packing section: §3 is order information only, with no box size, weight or contents list. From the drawings and photos, the **module** ships as a bare SMD part (2.15 g per §1.5; no box, antenna, connector or reflow profile is described); the **shield** is the assembled board with its RP-SMA jack, BOOT switch and JP6 jumper and no antenna in the box; the **USB adapter** ships with a bootloader (“we ship the LA66 USB LoRaWAN Adapter with a boot loader by default, and the latest boot loader is V1.4”, §1.10.1), a fitted spring antenna, and — per the §1.9.1 note — a **USB Type-C adapter** for phones.

There is **no ACT button on any of the three**. The only controls are the shield’s RESET button and BOOT switch, and the RESET button on the USB adapter (fitted on v1 and V2, removed on v1.2). Saving the photograph of the OTAA keys is still the right commissioning habit: `AT+FDR` keeps the keys but resets everything else, and `AT+CFG` is the fastest way to prove the label against the module.

### Uplink payload: bytes, sentinels and worked decodes

The LA66 defines **no payload**. Unlike every sensor in this hub there is no FPort table, no byte map and no vendor decoder for a general uplink: the host chooses the port, the length and the bytes, and every Dragino example uses **FPort 2** simply because the examples do. What the manual defines is the two commands that put bytes on the air and the two that read a downlink back.

**`AT+SEND` — text (§4.7).** `AT+SEND=<confirm_status>,<FPort>,<data_len>,<data>`. The PDF’s example is `AT+SEND=0,2,5,happy`: confirm status 0, FPort 2, five bytes, the ASCII string `happy` (`68 61 70 70 79`). The USB §1.5 example `AT+SEND=01,02,10,0123456789` is confirm 1, FPort 2, ten digits (`30 31 32 33 34 35 36 37 38 39`). The manual’s template for that second example prints as `AT+SEND=<confirn_status>, ,<data_len>,` with an empty field: copy the working example rather than typing the template.

**`AT+SENDB` — hex (§5.31).** `AT+SENDB=<confirm_status>,<FPort>,<data_len>,<data>`. The PDF example `AT+SENDB=0,2,4,11223344` sends `11 22 33 44` on FPort 2 and answers with `UpLinkCounter` and `TX on freq 904.100 MHz at DR 3`. Shield FAQ 2.3 and USB §1.5/§1.8 use `AT+SENDB=01,02,8,05820802581ea0a5` — a **confirmed** uplink of the eight bytes `05 82 08 02 58 1E A0 A5` on FPort 2.

**Worked decode.** Those eight bytes have no documented meaning. Read with the repository’s 8-byte location decoder (lat = bytes 0–3 ÷ 1 000 000, lon = bytes 4–7 ÷ 1 000 000) they would be 92.40781 and 1478.402213 — not a valid coordinate — which confirms it is an arbitrary test frame.

**What the vendor decoders actually expect.** The `LA66 USB` folder (`LA66-decode.txt`, `TTN_map.txt`, `ChirpStack_map.txt`) decodes only the app’s location frames:

| Length   | Fields                                                 | Decoder                                                                       |
| -------- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| 8 bytes  | latitude (0–3), longitude (4–7), each ÷ 1 000 000      | `LA66-decode.txt`                                                             |
| 12 bytes | latitude (0–3), longitude (4–7), Unix timestamp (8–11) | `LA66-decode.txt`, with `beijintime = (ts + 28800) × 1000` — UTC+8 hard-coded |
| 9 bytes  | flag (0), latitude (1–4), longitude (5–8)              | `TTN_map.txt` → “Dragino\_Mapper”                                             |
| 13 bytes | as 9 bytes plus timestamp (9–12)                       | `TTN_map.txt`                                                                 |

**Reading a downlink.** `AT+RECV` prints the last received data as `<port:data>`, `AT+RECVB` in hex (`AT+RECVB=?` answers `2: 0010`: two bytes on port 2). Because the module is Class A by default, a downlink can only arrive in the RX1/RX2 windows after an uplink — queue it in the server, then send an uplink to open the window. `AT+CFM=1,7,1` sets a confirmed uplink with seven retries; `AT+CFM=?` prints `0,7,0` (confirm status, retries, counter increment).

### Configuration: AT commands and downlinks

Configuration is entirely by AT command on the UART (9600 8N1) — there is no BLE menu and no button-driven mode. `AT+XXX?` prints help, `AT+XXX=?` reads a value, `AT+XXX=<value>` writes one, and every command answers `<CR><LF><Status>` with `OK`, `AT_ERROR`, `AT_PARAM_ERROR`, `AT_BUSY_ERROR`, `AT_TEST_PARAM_OVERFLOW`, `AT_NO_NETWORK_JOINED` or `AT_RX_ERROR`.

**General.** `AT?` (short help), `ATZ` (MCU reset — prints the banner: image version, `LoRaWan Stack`, frequency band, DevEUI), `AT+FDR` (factory data reset, keys reserved), `AT+VER` (image version and band, e.g. `1.3 EU868`) and `AT+CFG` (prints all settings).

**Keys and identifiers (hex with spaces).** `AT+DEUI` (8 bytes), `AT+APPEUI` (8), `AT+APPKEY` (16), `AT+NWKID`, `AT+DADDR`, `AT+NWKSKEY`, `AT+APPSKEY` for ABP.

**Join and send (§4).** `AT+NJM` (1 = OTAA default, 0 = ABP), `AT+JOIN`, `AT+NJS` (join status), `AT+CFM` (confirm mode: `AT+CFM=1,7,1`), `AT+SEND` and `AT+SENDB` as above.

**Network management (§5).** `AT+ADR` (1 on by default), `AT+CLASS` (A or C), `AT+DR` (0–7, only after `AT+ADR=0`), `AT+TXP` (0–5, 0 = MAX per the LoRaWAN spec), `AT+DCS` (duty-cycle limit, “only for testing”), `AT+PNM` (public network mode), `AT+RX1DL`/`AT+RX2DL` (1000/2000 ms), `AT+RX2DR`, `AT+RX2FQ`, `AT+JN1DL`/`AT+JN2DL` (5000/6000 ms), `AT+FCD`/`AT+FCU` (frame counters), `AT+RSSI`/`AT+SNR` (last packet), `AT+PORT` (application port used by the plain `AT+SEND` form), `AT+CHS` (single-channel frequency in Hz) and `AT+CHE` (eight-channel block, US915/AU915/CN470 only, 0 = all channels).

**Power and timing.** `AT+SLEEP` (1/0), `AT+RJTDC` (re-join interval in minutes, default 20), `AT+SETMAXNBTRANS` (max repetitions in LinkADR, e.g. `1,1`), `AT+TIMESTAMP` (Unix seconds), `AT+LEAPSEC` (18), `AT+SYNCMOD` and `AT+SYNCTDC` (time sync, 20 days), `AT+DEVICETIMEREQ=1`, `AT+DDETECT` (downlink detection), `AT+BAT` (supply in mV, e.g. 3329) and `AT+RPL` (response level, default 0).

**Two vendor fixes worth knowing.** The USB FAQ 2.3 answers “invalid credentials, the device goes into low power mode” with `AT+UUID=666666666666`; that command is not in the 28-page AT PDF. And the boot banner in the §1.5 screenshot asks for a password (“Enter Password to Active AT Commands”) and advertises `AT+DEBUG`, neither of which the PDF documents — send the commands from the examples and they run without a prompt.

### Downloads and technical documents

| Resource                                             | Link                                                                                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| LA66 AT Command Sets V1.0 (2022-12-12)               | https://www.dropbox.com/scl/fi/3mll5vn9wd446wuk7fwtn/LA66-AT-commands.pdf?rlkey=webesgp6himl162wnx7xssqa1\&dl=0                 |
| Module manual (source of this page)                  | https://wiki.dragino.com/docs/LoRaWAN-End-Node/lora-modules-accessories/la66-module/                                            |
| Shield manual                                        | https://wiki.dragino.com/docs/LoRaWAN-End-Node/lora-modules-accessories/la66-lorawan-shield/                                    |
| USB adapter manual                                   | https://wiki.dragino.com/docs/LoRaWAN-End-Node/lora-modules-accessories/la66-usb-lorawan-adapter/                               |
| Shield source code (three Arduino sketches)          | https://www.dropbox.com/sh/hgtycj0go4tka2r/AAACRRIRriMAudB2m3ThH7Sba?dl=0                                                       |
| Tremo Programmer flashing tool                       | https://www.dropbox.com/sh/j0qyc7a9ejit7jk/AACtx2tK4gEv6YFXMIVUM4dLa?dl=0                                                       |
| Hardware design files (shield and USB)               | https://www.dropbox.com/sh/a3wbmdcvqjxaqw5/AADZfvAiykJTK624RgMquH86a?dl=0                                                       |
| Firmware folder — choose the “with bootloader” build | https://www.dropbox.com/sh/g99v0fxcltn9r1y/AABJQUWNgt61Z567OcUf-sIya/LA66%20LoRaWAN%20module/Firmware?dl=0                      |
| Bootloader V1.4                                      | https://www.dropbox.com/scl/fo/b1970z4kjrhym28wkmayw/AM1SOP4DQpF2AIYSbw8NygI?rlkey=gc6x95k5oid3mgncwbopz4b2f\&st=gdqg4508\&dl=0 |
| Mobile app APK and Node-RED flow JSON                | https://www.dropbox.com/sh/zxwx16qb777uvkz/AABE\_P8coGCQ4DAC8enH4bUya?dl=0                                                      |
| Mobile app source (GitHub)                           | https://github.com/dragino/LA66\_Mobile\_App                                                                                    |
| PC and Raspberry Pi Python scripts                   | https://github.com/dragino/LA66/blob/main/Send\_information\_to\_TTN\_WindosPC.py                                               |
| Location decoders (LA66 USB folder)                  | https://github.com/dragino/dragino-end-node-decoder/tree/main/LA66%20USB                                                        |
| Node-RED decoders                                    | https://github.com/dragino/dragino-end-node-decoder/tree/main/Node-RED                                                          |
| Compile and upload for ASR6601                       | https://wiki.dragino.com/docs/LoRaWAN-For-Developer/compile-and-upload-code-to-asr6601-platform/                                |
| Peer-to-peer firmware instructions                   | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/instruction-for-la66-peer-to-peer-firmware/                         |

The firmware link on the USB page (“UART Access for LoRa ST v4 base model”) is titled for a different product; it is the flashing procedure both pages point to. The AT command PDF is V1.0 dated 2022-12-12 and its examples show stack `DR-LWS-007`, while the USB §1.5 screenshot shows image v1.0 and stack `DR-LWS-006`, and `AT+VER=?` in the PDF answers `1.3 EU868` — read the installed version with `AT+VER=?` rather than trusting any of the three numbers.

### Frequently asked questions

**How do I activate the LA66?** There is nothing to press. Set the keys (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`), confirm `AT+NJM=1` (OTAA) and send `AT+JOIN`; `AT+NJS` answers 1 once joined and the serial log prints `JOINED` (§1.5 screenshot). The shield’s green LED stays on for 5 s when the join is accepted, and red flashes on each uplink.

**How do I send data, and on which port?** `AT+SEND=<confirm>,<port>,<len>,<text>` or `AT+SENDB=<confirm>,<port>,<len>,<hex>`. The port is yours to choose; the examples use 02, and the length must equal the bytes supplied. A confirmed uplink (first argument 1) waits for an ACK and is retried; `AT+CFM` sets the default confirm mode and retry count.

**Is there a decoder for LA66 payloads?** Not for a general uplink — the payload is whatever your host sent. Dragino’s `LA66 USB` decoders only interpret the Android app’s location frames (8, 12, 9 or 13 bytes). If you write your own payload, write your own decoder.

**Which firmware is on my module?** Read `AT+VER=?` and the `ATZ` banner: image version, `LoRaWan Stack` number and band. The manual’s own screenshots disagree (v1.0 / `DR-LWS-006`, PDF examples v1.1 / `DR-LWS-007`, `AT+VER=?` → `1.3 EU868`), so quote what your module prints.

**Should I flash the build “with bootloader”?** Yes. The USB adapter ships with a bootloader; §1.10.2 explains that the OTA tool assumes 0x0800D000 while Dragino’s bootloader sits at 0x08000000, so the “with bootloader” binary is the one that works over the normal UART upgrade route.

**How do I upgrade firmware?** Shield: USB-TTL on GND/TXD/RXD straight through, jumper on JP6, SW1 to `ISP`, press RST, then Tremo Programmer at 921600 baud with the `.bin` at 0x08000000. USB adapter: the same steps, but the v1/V2 board needs the RESET button pressed and the v1.2 board — which “has eliminated the reset button” — needs BOOT shorted to RX with a wire before plugging in; unplug and replug afterwards.

**Can the LA66 run without an external microcontroller?** Yes — module FAQ 2.3 confirms the module’s own I/O can be used and points at the ASR6601 SDK LoRa examples; the AT firmware is the default, not the only option. Likewise `PP` (FAQ 2.4) is served by the open-source peer-to-peer build, with no frequency printed for that order code — confirm the channel plan with Dragino.

**What supply does it need?** 1.8–3.7 V on the module with 3.3 V I/O; 5 V through USB on the adapter; the shield is powered from the Arduino headers (its table merely repeats the module’s 1.8–3.7 V). Do not put 5 V on the module’s VCC pin. None of the three is waterproof — no IP rating is printed, so enclose any of them used outdoors.

**“Invalid credentials” and the module drops into low power mode — what now?** USB FAQ 2.3 gives one fix: send `AT+UUID=666666666666`. The command is absent from the AT PDF, so treat it as vendor guidance rather than documented behaviour.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino LA66 LoRaWAN module is a LoRaWAN 1.0.3 transceiver module with no sensor of its own: an external microcontroller, an Arduino Uno under the shield or a PC through the USB adapter drives it with AT commands over a 9600-baud UART and supplies every byte it transmits. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino LA66 LoRaWAN module the receiver sensitivity is quoted down to 148 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `la66-node`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The LA66 has **no ACT button**: it joins when the host sends `AT+JOIN` (alternatively as ABP with `AT+NJM=0` and the keys of that mode) after joining the DevEUI, JoinEUI/AppEUI and AppKey with `AT+DEUI`, `AT+APPEUI` and `AT+APPKEY`. It runs LoRaWAN 1.0.3 and Class A; `AT+CLASS` also accepts `C`, and `AT+CFG` prints every setting. Where the shared acceptance table below says “ACT gesture”, read `AT+JOIN`, and send one `AT+SENDB` frame to produce the uplink it asks for.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**No FPort is fixed by the manual.** `AT+SEND=<confirm>,<port>,<len>,<text>` and `AT+SENDB=<confirm>,<port>,<len>,<hex>` carry the application port inside the command, so the port is whatever your application assigns; every Dragino example — shield FAQ 2.3, the USB PC, Raspberry Pi and mobile-app sections — uses **FPort 02**, which is why this page quotes 2. The third argument is the length in bytes (characters for text) and must match the data you supply. Downlinks arrive on the port the server chose; read them with `AT+RECV` (raw) or `AT+RECVB` (hex). The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is there is no scheduled uplink: the module transmits only when the host sends `AT+SEND` or `AT+SENDB`. `AT+RJTDC` sets the re-join interval in minutes (default 20), `AT+SYNCTDC` the time-sync interval in days (default 20) and `AT+JN1DL`/`AT+JN2DL` the join-accept delays (5000/6000 ms). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

Alarm thresholds and datalog settings are separate from the periodic interval. Set thresholds from the actual process requirement and the sensor accuracy, not from a round number. For example, a soil-moisture alarm set at 30 % should account for the probe's stated accuracy and for the difference between mineral soil and the calibration medium. Datalog is useful when coverage is intermittent, but it only records when the feature is enabled and synchronised; the device cannot recover samples from a period when it was asleep without a time reference. The manual's datalog section explains the `SYNCMOD`, `PNACKMD`, timestamp and poll commands for each model.

#### Step 6 — Queue one downlink and confirm the return path

Class A downlinks are delivered after an uplink. Queue a harmless read-only request first — for example a request for device status or the current transmit interval — and watch the next uplink in the server's gateway or device log. Do not begin with a factory-reset or calibration command. If the request is accepted, the device replies on the documented port with the configured format. This proves both the downlink path and the server-side scheduling before you change anything that affects measurements.

For a first write test, change the interval to a temporary bench value, wait for the response, then restore the intended value. Record the exact payload you sent. If nothing arrives, check that the network server is scheduling the downlink in a Class A receive window and that the device is actually uplinking; a queued downlink is not transmitted by the gateway until the node's receive window opens.

#### Step 7 — Move to the installation site and repeat the acceptance check

After the bench join, move the node to its service location with the antenna orientation and probe depth intended for production. Trigger a manual uplink if the model supports it or wait for the scheduled one. Compare RSSI and SNR with the bench values, confirm the join survives the move (or that the gateway sees the new uplink), and verify that the payload still decodes. If the node is outside coverage, fix the antenna height, gateway placement or external antenna before changing the sensor configuration. A calibration or alarm change cannot repair a weak RF link.

#### Step 8 — Archive the asset record

Record the model, order code, band, DevEUI, join mode, frequency plan, firmware version, install date, gateway, antenna type, probe serial or type, calibration date, uplink interval, alarm thresholds, datalog status and battery type. Attach the commissioning payload and the photos of the label and enclosure. This record is what makes a later replacement possible without rebuilding the network registration from memory.

### Power, airtime and link-budget worked examples

The figures in this section are **worked engineering examples**, not manufacturer measurements. They show how to use the published numbers and where a design decision depends on assumptions the manual does not supply. The official battery-life guide is linked under **Downloads and technical documents**; use it for the manufacturer's own load model.

#### Worked example 1 — power and energy sanity check

Published figures for the module: **<4 µA** asleep, **<9 mA** receiving, **<90 mA** at +17 dBm and **108 mA** at +22 dBm transmitting, from a 1.8–3.7 V rail. A USB adapter in Class A that receives one downlink a day and sends, say, 12 uplinks at 0.3 s of airtime each works out as:

`4 µA × 24 h = 0.096 mAh/day` asleep; `108 mA × 12 × 0.3 s ÷ 3600 = 0.108 mAh/day` transmitting; RX windows `9 mA × 2 s ÷ 3600 ≈ 0.005 mAh/day` — about **0.21 mAh/day** in total.

On that arithmetic a 1000 mAh USB port budget would last years, which is the wrong conclusion: the PC, phone or Raspberry Pi behind the adapter draws watts, and the CP2102 bridge is powered whenever the stick is plugged in. The same is true of the shield on an Arduino Uno, where the Uno’s regulator and LEDs dominate. The manual publishes no battery model, no solar option and no life claim for the LA66: treat the <4 µA figure as the module’s own sleep floor and measure the host.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `148 dBm`. The arithmetic link budget is therefore:

`22 dBm − (148 dBm) = 170 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transceiver with a +22 dBm / −148 dBm budget and a TCXO. The bare module runs from a 1.8–3.7 V rail at <4 µA asleep, <9 mA receiving and 108 mA at +22 dBm, with 3.3 V I/O. The USB adapter is bus-powered at 5 V through a CP2101/CP2102 bridge; the shield takes its power from the Arduino headers. In all three the host — the PC, the phone or the Arduino regulator — dominates the energy bill, and the manual publishes no battery or life claim for the module. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `170 − 105.2 = 64.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

Three antenna routes: the SMD pad, the u.FL (i-pex) socket on the module, and the RP-SMA jack on the shield or the spring antenna on the USB adapter. To use the ipex socket the USB page says to remove the spring antenna **and** the resistor and capacitor (§2.4, pictured in the FAQ photo); if you keep the spring antenna, keep it clear of the PC chassis, USB hub and metal desk, because at 5 km the free-space margin is 64.8 dB and a metal enclosure will eat it. No antenna gain is published for any of the three antennas, and the FCC statement asks for 20 cm between the radiator and the body.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

`AT+SLEEP=1` is the default low-power state and the module wakes for the UART or the transmit slots only. `AT+RJTDC` (20 minutes) re-joins if the link is lost, `AT+ADR` is on by default and `AT+SETMAXNBTRANS` caps repetitions in the ADR back-off. `AT+TXP` (0 = max, 5 = min) and `AT+DR` (after `AT+ADR=0`) are the two levers that trade airtime for range: at DR0 a 51-byte payload is on air for about 1.8 s in EU868, at DR5 about 0.1 s. `AT+DCS` enables the ETSI duty-cycle limit and the manual marks it “only for testing”; `AT+SYNCTDC` (20 days) and `AT+DEVICETIMEREQ=1` bring the clock back through downlinks, which are themselves transmissions from the gateway. `AT+BAT` reports the supply in mV.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode       |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino LA66 LoRaWAN module; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. The module’s supply pin is a 1.8–3.7 V rail with 3.3 V I/O — never apply 5 V to VCC (pins 32, 33, 52, 55; see the §1.6 drawing) or reverse the polarity. The USB adapter is 5 V only through its USB plug; the shield takes power from the Arduino headers, and the JP6 jumper exists to measure the module’s consumption, so remove it before putting an ammeter in series. The module is a static-sensitive SMD part: handle by the edges, and do not reflow it at a profile Dragino has not published. There is no battery in any of the three products and no charger circuit.

### Deployment scenarios

#### Arduino Uno + shield: DHT11 to TTN and Node-RED

Stack the shield on the Uno, fit an antenna on the RP-SMA jack, then open Dragino’s `Log-Temperature-Sensor-and-send-data-to-TTN` sketch (DHT11 data on D8 in the screenshot), register the DevEUI in TTN v3, let the sketch join and send. The §1.7 capture shows the serial console at 9600 baud printing `Temperature: 27.70°C`, `Humidity: 49.00%` with `UpLinkCounter= 35`, and the Node-RED dashboard plotting the same values.

**What to verify**: the console prints `JOINED` once, `AT+CFG` shows the right EUI and band, TTN live data shows FPort 2 with a payload length matching the sketch, and the Node-RED decoder returns the same temperature and humidity.

#### PC or Raspberry Pi with the USB adapter: telemetry or a walking map

Plug the adapter in, open the serial tool at 9600 baud (pressing RST on a v1; not needed on V2), wait for `JOINED`, then either run Dragino’s `Send_information_to_TTN_WindosPC.py` to post CPU and RAM usage, or use the Android app over the bundled USB Type-C adapter to stream phone location to TTN v3 and plot it in Node-RED (§1.9.2).

**What to verify**: the adapter enumerates as a CP2102 COM port, `AT+CFG` prints the keys you registered, `AT+SENDB=01,02,8,05820802581ea0a5` returns OK and appears on FPort 2 in TTN, and the Node-RED flow plots the location points.

#### Custom board around the bare module

Power the module from a 1.8–3.7 V rail (not 5 V), wire the host UART to Main TXD / Main RXD at 9600 8N1, expose RSTN and GND for recovery, and keep the SMD pad or u.FL connector clear of copper. From the host: `AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+NJM=1`, `AT+JOIN`, poll `AT+NJS`, then `AT+SENDB`.

**What to verify**: `AT` answers `OK` and `AT?` prints the help, `AT+VER=?` reports the band you ordered, `AT+NJS` shows 1, `AT+BAT` reads a sensible mV figure, and the first `AT+SENDB` arrives on the port you chose in your own payload decoder.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino LA66 LoRaWAN module. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                                             |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No answer to any AT command                  | Wrong UART pins, wrong baud, or the shield is not powering the module                    | Use Main TXD/Main RXD (pins 35 TXD, 34 RXD in the §1.6 drawing) at 9600 8N1 with no flow control; fit JP6, press RST, send `AT` then `AT?`                                                                                      |
| `AT+SEND` answers `AT_NO_NETWORK_JOINED`     | The module has not joined                                                                | Check `AT+NJM` (1 = OTAA), the three keys and the band in `AT+VER=?`, then `AT+JOIN`, `AT+NJS`                                                                                                                                  |
| Join never completes                         | Keys mistyped, wrong band, or no gateway coverage in that band                           | Read the keys back with `AT+CFG`; compare letter by letter; the join tries 72 times (`JoinRequest NbTrials= 72` in the banner)                                                                                                  |
| `AT+DR=2` or `AT+TXP=1` seems ignored        | ADR is on, and 0 is the maximum power in the LoRaWAN spec                                | Set `AT+ADR=0` before `AT+DR`; `AT+TXP` takes 0–5 with 0 = MAX — check `AT+TXP=?` and `AT+CFG`                                                                                                                                  |
| Shield LED: only red flashes, never green    | Red is per uplink; green is a 5 s “network connected” indication                         | Green for 5 s at join is normal, not an error state                                                                                                                                                                             |
| Downlink never arrives                       | Class A listens only in RX1/RX2 after an uplink                                          | Queue the downlink in the server, send `AT+SENDB`, then read it with `AT+RECV` or `AT+RECVB`                                                                                                                                    |
| USB adapter shows no COM port                | CP2101/CP2102 driver missing, or a charge-only cable                                     | Install the Silicon Labs CP210x driver and try another USB port; the board is bus-powered at 5 V                                                                                                                                |
| USB upgrade through a hub fails              | Hub power or timing                                                                      | The manual says to connect directly to the PC port instead                                                                                                                                                                      |
| `invalid credentials`, device sleeps         | Documented USB FAQ symptom                                                               | Send `AT+UUID=666666666666` (§2.3) and retry the join                                                                                                                                                                           |
| After J-Link debugging OTA stopped working   | The linker address was left at 0x08000000                                                | Restore `gcc.ld` to 0x0800D000 and re-flash the OTA bootloader (module FAQ 2.5 note)                                                                                                                                            |
| `AT+CHE` returns an error or odd list        | Eight-channel mode exists only for US915, AU915 and CN470                                | Leave `AT+CHE` alone on EU868/AS923; use `AT+CHS` only for single-channel bench tests                                                                                                                                           |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                                             |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                                            |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read `AT+VER=?` (image version and band, e.g. `1.3 EU868`), `AT+NJS` (1 = joined), `AT+CFG` (every setting) and `AT+BAT` (supply in mV, e.g. 3329) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                                           |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                                              |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                                                 |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                                                        |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                                               |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                                                   |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                                              |

### References and validation

This page was written from the Dragino Documentation Center article **LA66 LoRaWAN Module** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/lora-modules-accessories/la66-module/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino LA66 LoRaWAN module was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* The shield’s §1.3 table repeats the bare module’s 1.8–3.7 V input and <4 µA sleep current without describing the shield’s own supply or regulator; the USB page instead prints 5 V and drops the <4 µA line.
* Shield §1.9.2 gives the USB-TTL wiring as `TXD ↔ TXD, RXD ↔ RXD` (straight through, because the header is labelled from the LA66 side) — the opposite of the usual cross-over habit.
* USB §1.5 prints example 2 as `AT+SEND=<confirn_status>, ,<data_len>,` (empty field, misspelled name); §1.10.2 says the bootloader “needs to be burned at address .” — the address only appears later as 0x08000000 — and calls the tool `OTA_Tool` where the steps say Tremo Programmer.
* The firmware-update link on both the shield and USB pages is titled “UART Access for LoRa ST v4 base model”, a different product, and shield §1.7 refers to “same steps as 2.5” on a page whose FAQ stops at 2.3.
* Version numbers disagree: the USB §1.5 screenshot shows image v1.0 / `LoRaWan Stack: DR-LWS-006`, the AT PDF examples v1.1 / `DR-LWS-007`, and `AT+VER=?` answers `1.3 EU868`.
* The §1.5 boot banner prints “Enter Password to Active AT Commands” and `AT+DEBUG`, neither of which appears in the 28-page AT PDF — which is V1.0 dated 2022-12-12, uses US915 examples, and does not contain `AT+UUID=666666666666` (USB FAQ 2.3) either.
* `AT+DDETECT` §5.29 prints the example `AT+SYNCTDC=1,1440,2880` under the wrong command name, and §5.28’s `AT+SYNCTDC?` help repeats the “time synchronization method” text from `AT+SYNCMOD`.
* Names drift: `LA66-LoRaWAN-Shield-XXX` / `LA66-USB-LoRaWAN-Adapter-XXX` versus `LA66_V1`, `LA66 V2`, the v1.2 board (mentioned only inside §1.10.2) and the retailer SKUs `LA66-USB-v2-EU868` / `LA66-v2-EU868`.
* Module §1.5–1.7 are drawings only (23.6 × 19.9 × 2.2 mm, 2.15 g and the pin names appear nowhere in the text), and `PP` is offered as an order-code suffix on all three pages with no frequency, channel plan or antenna guidance attached.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino CS01 current sensor](dragino-cs01-current-sensor-converter.md) · [Dragino SDI-12 converter](dragino-sdi-12-lb-ls-sdi-12-to-lorawan-converter.md) · [Dragino RS485 converter](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino WL03A rope leak controller](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino SN50v3 node](dragino-sn50v3-generic-sensor-node.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
