---
description: >-
  Dragino LoRaWAN documentation for OpenELAB: DLOS8N, LG308N, LPS8N / LPS8NP,
  LPS8v2 and LG01v2 gateways, MS48-LR Modbus gateway, PG1302 Raspberry Pi
  concentrator and the LoRaWAN IoT Kit v3, with offici
---

# Dragino

Dragino makes open-source LoRa and LoRaWAN hardware: indoor and outdoor gateways, Raspberry Pi concentrator cards, Modbus bridges, single-channel private-LoRa gateways and learning kits. This section collects OpenELAB's Dragino engineering guides, written against Dragino's own Documentation Center ([wiki.dragino.com](https://wiki.dragino.com/)) and product pages.

Each guide follows the same pattern: official specifications with sourced figures, packing list and variant matrix, first-boot and network-server commissioning (TTN v3, ChirpStack, Basic Station or Semtech UDP depending on the product), worked power, duty-cycle and link-budget calculations, troubleshooting tables, FAQs, a downloads table and notes on the documentation conflicts found in the manufacturer sources. All pages were reviewed on 25 December 2026 and cross-checked against the 18 December 2026 Dragino retailer comparison workbook (IoT-Shop, Antratek, EXP-Tech). No hardware was tested; confirm values against the current Dragino manual before procurement or deployment.

**Popular product guides**

Every Dragino family in the batch-1 retailer comparison workbook, in the order the guides were published. Match the exact model, band and option: the 868 MHz and 915 MHz variants, the EC25 4G variants and the PoE variant are different hardware and different order codes.

| Product guide                                                                                                                                | Models / order codes                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [Dragino DLOS8N outdoor LoRaWAN gateway: specs, 4G/PoE options, TTN v3 setup and troubleshooting](dragino-dlos8n-outdoor-gateway.md)         | DLOS8N-EU868, DLOS8N-EU868-EC25, DLOS8N-EU868-EC25-E                         |
| [Dragino LG308N indoor LoRaWAN gateway: specs, dual Ethernet, 4G option and TTN v3 setup](dragino-lg308n-indoor-gateway.md)                  | DG-LG308N (retailer SKU carries no band or EC25 suffix — confirm in writing) |
| [Dragino LPS8N / LPS8NP indoor LoRaWAN gateway: specs, PoE, 4G option and TTN v3 setup](dragino-lps8n-indoor-gateway.md)                     | LPS8N-868, LPS8N-868-E, LPS8NP-868 (PoE)                                     |
| [Dragino LPS8v2 indoor LoRaWAN gateway: specs, ChirpStack, 4G, Modbus and troubleshooting](dragino-lps8v2-indoor-gateway.md)                 | LPS8v2-EU868, LPS8v2-EU868-EC25-E                                            |
| [Dragino LG01v2 single-channel LoRa gateway: specs, P2P examples, AT commands and troubleshooting](dragino-lg01v2-single-channel-gateway.md) | LG01v2-868 (private LoRa, not LoRaWAN)                                       |
| [Dragino MS48-LR LoRaWAN-to-Modbus gateway: specs, RS485, registers and downlinks](dragino-ms48-lr-lorawan-modbus-gateway.md)                | MS48-LR-EU868, MS48-LR-EU868-EC25-E                                          |
| [Dragino PG1302 SX1302 concentrator: Raspberry Pi setup, Semtech UDP and Basic Station](dragino-pg1302-lorawan-concentrator.md)              | PG1302-868, PG1302-RPI-868                                                   |
| [Dragino LoRaWAN IoT Kit v3: contents, TTN and Node-RED examples, LA66 P2P and troubleshooting](dragino-lorawan-iot-kit-v3.md)               | LoRaWAN IoT Kit v3, LoRaWAN kit v3-EC25                                      |

**Detailed engineering guides**

Use these individual model references for specifications, official illustrations, commissioning, worked examples, troubleshooting and direct manufacturer documentation:

* [Dragino DLOS8N Outdoor LoRaWAN Gateway: Specs, 4G/PoE Options, TTN v3 Setup and Troubleshooting](dragino-dlos8n-outdoor-gateway.md)
* [Dragino LG308N Indoor LoRaWAN Gateway: Specs, Dual Ethernet, 4G Option and TTN v3 Setup](dragino-lg308n-indoor-gateway.md)
* [Dragino LPS8N / LPS8NP Indoor LoRaWAN Gateway: Specs, PoE, 4G Option and TTN v3 Setup](dragino-lps8n-indoor-gateway.md)
* [Dragino LPS8v2 Indoor LoRaWAN Gateway: Specs, ChirpStack, 4G, Modbus and Troubleshooting](dragino-lps8v2-indoor-gateway.md)
* [Dragino LG01v2 Single-Channel LoRa Gateway: Specs, P2P Examples, AT Commands and Troubleshooting](dragino-lg01v2-single-channel-gateway.md)
* [Dragino MS48-LR LoRaWAN-to-Modbus Gateway: Specs, RS485, Registers and Downlinks](dragino-ms48-lr-lorawan-modbus-gateway.md)
* [Dragino PG1302 SX1302 Concentrator: Raspberry Pi Setup, Semtech UDP and Basic Station](dragino-pg1302-lorawan-concentrator.md)
* [Dragino LoRaWAN IoT Kit v3: Contents, TTN and Node-RED Examples, LA66 P2P and Troubleshooting](dragino-lorawan-iot-kit-v3.md)

**Product families**

| Family                                                  | Typical use                                                                                                                                           | Start with                                                                                                                         |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Indoor LoRaWAN gateways (LPS8N, LPS8NP, LPS8v2, LG308N) | Office, lab and building LoRaWAN coverage on Ethernet, Wi-Fi or 4G; LPS8v2 adds a local ChirpStack v4 server, Node-RED and LoRaWAN-to-Modbus bridging | [LPS8v2](dragino-lps8v2-indoor-gateway.md) · [LPS8N](dragino-lps8n-indoor-gateway.md) · [LG308N](dragino-lg308n-indoor-gateway.md) |
| Outdoor LoRaWAN gateway (DLOS8N)                        | Pole- or wall-mounted coverage with an IP65 enclosure, PoE 37–57 V or 4G backhaul                                                                     | [DLOS8N](dragino-dlos8n-outdoor-gateway.md)                                                                                        |
| Raspberry Pi concentrator (PG1302)                      | Adding an SX1302 LoRaWAN radio to a Raspberry Pi, TinkerBoard or Orange Pi; Semtech UDP or Basic Station                                              | [PG1302](dragino-pg1302-lorawan-concentrator.md)                                                                                   |
| LoRaWAN-to-Modbus gateway (MS48-LR)                     | Polling RS485/RS232 Modbus sensors and exposing them as LoRaWAN uplinks, and writing registers from downlinks                                         | [MS48-LR](dragino-ms48-lr-lorawan-modbus-gateway.md)                                                                               |
| Single-channel private-LoRa gateway (LG01v2)            | Peer-to-peer and Node-RED experiments where no LoRaWAN network server is involved                                                                     | [LG01v2](dragino-lg01v2-single-channel-gateway.md)                                                                                 |
| Learning kit (LoRaWAN IoT Kit v3)                       | Teaching LoRaWAN, Node-RED, peer-to-peer LoRa and relay limits with an LPS8v2, two LA66 boards and a DHT11                                            | [IoT Kit v3](dragino-lorawan-iot-kit-v3.md)                                                                                        |

**Check these before you buy or deploy**

The manufacturer manuals contain a handful of conflicts and omissions that change wiring, credentials or radio settings. Each guide documents them in context; the short list is:

* **LG01v2 is not a LoRaWAN gateway.** Its manual describes a single-channel peer-to-peer gateway with a Node-RED server. It cannot register with TTN or ChirpStack.
* **PoE applies to the LPS8NP only.** The standard LPS8N has no PoE input, and neither LPS8N variant has GPS.
* **DLOS8N PoE range is 37–57 V and the enclosure is IP65.** The manual's packing list and antenna notes conflict on whether a stick or a fiberglass antenna is included; confirm with the reseller.
* **LPS8v2 credentials and defaults changed.** Factory reset does not erase the built-in ChirpStack data, and the default server image moved from TTN Stack to ChirpStack v4 (`admin / admin` rather than the older `admin / dragino`).
* **MS48-LR register arithmetic has typos.** The documented register block `0xABCD` with length 14 ends at `0xABDA`, not `0xABE1`; the manual also contains `chmod +` and `df -sh` typos, and FPort 5 downlinks overwrite the configured value.
* **PG1302 needs its own supply and antenna.** The board is rated 5 V 1 A while a Raspberry Pi needs 5 V 3 A, the GPS antenna is not in the box, and `i2cdetect` was removed on newer board revisions.
* **IoT Kit v3 predates the current LPS8v2 firmware.** The kit manual assumes the TTN Stack v3 server, its peer-to-peer example says SF10 in text but `AT+SF=12,12` on the shield and `AT+SF=10,10` on the USB adapter, and the LA66 relay handles uplinks only at 1–3 seconds per packet.

**Manufacturer resources**

* [Dragino Documentation Center](https://wiki.dragino.com/)
* [Dragino product website](https://www.dragino.com/)
* [Dragino downloads](https://www.dragino.com/downloads/)
* [Dragino gateway documentation index](https://wiki.dragino.com/docs/LoRaWAN-Gateway/)
* [Dragino GitHub](https://github.com/dragino)
* Technical support: [support@dragino.com](mailto:support@dragino.com), Monday–Friday 09:00–18:00 GMT+8

**What comes next**

Batch 1 covers the eight Dragino gateway, concentrator and kit families above. Later batches will add the Dragino end nodes and sensors listed in the same retailer comparison workbook — the LHT65N temperature and humidity family, soil, level and pressure sensors, and RS485/Modbus nodes.

[Explore AIoT documentation](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
