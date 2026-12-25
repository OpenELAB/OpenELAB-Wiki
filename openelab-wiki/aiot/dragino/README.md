---
description: >-
  Dragino LoRaWAN documentation for OpenELAB: gateways, concentrators and kits
  plus end-node and industrial sensor guides for LHT65N/LHT65S, S31/S31B,
  D20/D22/D23, SE01, SN50v3, LTC1/LTC2, SPH01, AQS01-
---

# Dragino

Dragino makes open-source LoRa and LoRaWAN hardware: indoor and outdoor gateways, Raspberry Pi concentrator cards, Modbus bridges, private-LoRa gateways, learning kits, end nodes and environmental sensors. This section collects OpenELAB's Dragino engineering guides, written against Dragino's own Documentation Center ([wiki.dragino.com](https://wiki.dragino.com/)) and product pages.

Each guide follows the same pattern: official specifications with sourced figures, packing list and variant matrix, first-boot and network-server commissioning (TTN v3, ChirpStack, Basic Station or Semtech UDP depending on the product), worked power, duty-cycle and link-budget calculations, troubleshooting tables, FAQs, a downloads table and notes on the documentation conflicts found in the manufacturer sources. All pages were reviewed on 25 December 2026 and cross-checked against the 18 December 2026 Dragino retailer comparison workbook (IoT-Shop, Antratek, EXP-Tech). No hardware was tested; confirm values against the current Dragino manual before procurement or deployment.

**Popular product guides — batch 1 gateways, concentrators and kits**

Every Dragino gateway, concentrator and kit family in the batch-1 retailer comparison workbook, in the order the guides were published. Match the exact model, band and option: the 868 MHz and 915 MHz variants, the EC25 4G variants and the PoE variant are different hardware and different order codes.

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

**Batch 2 end-node and sensor guides**

The eight Dragino end-node families in the workbook's sensor batch. Confirm the exact suffix before ordering: `LB` is the lithium primary cell, `LS` is solar plus Li-ion, `S31` has a cabled probe while `S31B` has the probe inside the enclosure, and several workbook rows are cellular or mains-powered sibling products on separate manuals.

| Product guide                                                                                                                            | Models / order codes                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [Dragino LHT65N / LHT65S temperature and humidity sensor: specs, probes and setup](dragino-lht65n-lht65s-temperature-humidity-sensor.md) | LHT65N, LHT65S; E3, E31F, NE117, DC and DS probes                     |
| [Dragino S31 / S31B-LB/LS temperature and humidity sensor: specs, payload and setup](dragino-s31-s31b-temperature-humidity-sensor.md)    | S31-LB/LS, S31B-LB/LS (3 m probe vs internal SHT31)                   |
| [Dragino D20 / D20S / D22 / D23-LB/LS temperature sensor: specs, payload and setup](dragino-d20-d22-d23-temperature-sensor.md)           | D20 (1 probe), D20S (soil probe), D22 (2), D23 (3); LB/LS             |
| [Dragino SE01-LB/LS soil moisture, temperature and EC sensor: specs, payload and setup](dragino-se01-soil-moisture-ec-sensor.md)         | SE01-LB/LS; one three-in-one soil probe, optional DS18B20             |
| [Dragino SN50v3-LB/LS sensor node: 12 working modes, payload and AT commands](dragino-sn50v3-generic-sensor-node.md)                     | SN50v3-LB/LS-XX-YY; generic I/O node, no sensor in the box            |
| [Dragino LTC1/LTC2-LB/LS PT100 transmitter: FPorts, datalog and AT commands](dragino-ltc1-ltc2-pt100-transmitter.md)                     | LTC1 (1 channel), LTC2 (2 channels); PT100 probe ordered separately   |
| [Dragino SPH01-LB/LS soil pH sensor: FPort 2 payload, pH calibration and datalog](dragino-sph01-soil-ph-sensor.md)                       | SPH01-LB-LS-XX; integrated pH and soil-temperature probe              |
| [Dragino AQS01-L indoor CO₂ sensor: payload, calibration, datalog and alarms](dragino-aqs01-co2-sensor.md)                               | AQS01-L-XX; CO₂, temperature, humidity and pressure, 4000 mAh ER18505 |

**Batch 3 industrial converter and sensor guides**

The eight Dragino industrial families in the workbook: RS485 converters, pressure and level, ultrasonic, LiDAR and radar distance sensors, water quality, weather stations and flow. Check the suffix and the probe before ordering — `-LB` is Li-SOCl₂, `-LS` adds solar and Li-ion, the RS485-LN is mains-powered Class C, DDS04 probes are ordered separately, and WQS / WSC2 sensors are separate order lines.

| Product guide                                                                                                                                                | Models / order codes                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| [Dragino RS485-LB/LS, RS485-LN and RS485-BL RS485 converters: specs, payload and setup](dragino-rs485-lb-rs485-ln-lorawan-converter.md)                      | `RS485-LB/LS-XX-YY` (YY = 12 or 16 gland), `RS485-LB2`, `RS485W-LB/LS`, `RS485-LN-XXX` (mains, Class C), `RS485-BL-XXX`          |
| [Dragino PS-LB/LS pressure and liquid level sensor: specs, payload and setup](dragino-ps-lb-ps-ls-pressure-sensor.md)                                        | `PS-LB/LS-<range>-<band>`: `-TG2/-TG4` thread, `-Ixx` immersion, `-FG2/-FG4` food-safe, `-Dxx` differential air, `-NA` bare node |
| [Dragino DDS04, DDS20, DDS45 and DDS75 ultrasonic distance sensors: specs, payload and setup](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md) | `DDS04-LB/LS` (plus A01A-15, A02-15, A13-15, A16-15 probes), `DDS20-LB/LS`, `DDS45-LB/LS`, `DDS75-LB/LS`                         |
| [Dragino LDS12, LDS25 and LDS40 LiDAR ToF distance sensors: specs, payload and setup](dragino-lds12-lds25-lds40-lidar-distance-sensor.md)                    | `LDS12-LB/LS` (12 m), `LDS25-LB/LS` (25 m), `LDS40-LB/LS` (40 m)                                                                 |
| [Dragino MDS120, MDS200 and MR-03/12/25 radar distance sensors: specs, payload and setup](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md)       | `MDS120-LB/LS`, `MDS200-LB/LS`, `MR-03-LB/LS`, `MR-12-LB/LS`, `MR-25-LB/LS`                                                      |
| [Dragino WQS-LB/LS water quality transmitter: probes, payloads and setup](dragino-wqs-lb-water-quality-transmitter.md)                                       | `WQS-LB-XX`, `WQS-LS-XX` with DR-PH01, DR-ECK1.0 / ECK10.0, DR-EC200, DR-ORP1, DR-DO1, DR-TS1/200/4000 and DR-CL probes          |
| [Dragino WSC2-L and WSC2-Compact-LS weather station transmitters: FPort 2 decode and setup](dragino-wsc2-weather-station-transmitter.md)                     | `WSC2-L-XX`, `WSC2-Compact-LS-XX` with WSS-09, WSS-21 … WSS-27 and pulse WSS-08 sensors                                          |
| [Dragino SW3L-LB/LS flow sensor: pulse count, payload and setup](dragino-sw3l-flow-sensor.md)                                                                | `SW3L-LB-XXX-YYY`, `SW3L-LS-XX-YY` with 004, 006, 010 or 020 inline probe                                                        |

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
* [Dragino LHT65N / LHT65S LoRaWAN Temperature and Humidity Sensor: Specs, Probes and Setup](dragino-lht65n-lht65s-temperature-humidity-sensor.md)
* [Dragino S31 / S31B-LB/LS LoRaWAN Temperature and Humidity Sensor: Specs, Payload and Setup](dragino-s31-s31b-temperature-humidity-sensor.md)
* [Dragino D20 / D20S / D22 / D23-LB/LS LoRaWAN Temperature Sensor: Specs, Payload and Setup](dragino-d20-d22-d23-temperature-sensor.md)
* [Dragino SE01-LB/LS LoRaWAN Soil Moisture, Temperature and EC Sensor: Specs, Payload and Setup](dragino-se01-soil-moisture-ec-sensor.md)
* [Dragino SN50v3-LB/LS LoRaWAN Sensor Node: 12 Working Modes, Payload Decoding and AT Commands](dragino-sn50v3-generic-sensor-node.md)
* [Dragino LTC1/LTC2-LB/LS PT100 LoRaWAN Temperature Transmitter: FPorts, Datalog and AT Commands](dragino-ltc1-ltc2-pt100-transmitter.md)
* [Dragino SPH01-LB/LS LoRaWAN Soil pH Sensor: FPort 2 Payload, pH Calibration and Datalog](dragino-sph01-soil-ph-sensor.md)
* [Dragino AQS01-L LoRaWAN Indoor CO₂ Sensor: Payload, Calibration, Datalog and Alarms](dragino-aqs01-co2-sensor.md)
* [Dragino RS485-LB/LS, RS485-LN and RS485-BL LoRaWAN RS485 Converters: Specs, Payload and Setup](dragino-rs485-lb-rs485-ln-lorawan-converter.md)
* [Dragino PS-LB/LS LoRaWAN Pressure and Liquid Level Sensor: Specs, Payload and Setup](dragino-ps-lb-ps-ls-pressure-sensor.md)
* [Dragino DDS04, DDS20, DDS45 and DDS75 LoRaWAN Ultrasonic Distance Sensors: Specs, Payload and Setup](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md)
* [Dragino LDS12, LDS25 and LDS40 LoRaWAN LiDAR ToF Distance Sensors: Specs, Payload and Setup](dragino-lds12-lds25-lds40-lidar-distance-sensor.md)
* [Dragino MDS120, MDS200 and MR-03/12/25 LoRaWAN Radar Sensors: Specs, Payload and Setup](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md)
* [Dragino WQS-LB and WQS-LS LoRaWAN Water Quality Transmitter: Probes, Payloads and Setup](dragino-wqs-lb-water-quality-transmitter.md)
* [Dragino WSC2-L and WSC2-Compact-LS LoRaWAN Weather Station Transmitters: FPort 2 Decode and Setup](dragino-wsc2-weather-station-transmitter.md)
* [Dragino SW3L-LB and SW3L-LS LoRaWAN Flow Sensors: Pulse Count, Payload and Setup](dragino-sw3l-flow-sensor.md)

**Product families**

| Family                                                          | Typical use                                                                                                                                           | Start with                                                                                                                                                                 |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indoor LoRaWAN gateways (LPS8N, LPS8NP, LPS8v2, LG308N)         | Office, lab and building LoRaWAN coverage on Ethernet, Wi-Fi or 4G; LPS8v2 adds a local ChirpStack v4 server, Node-RED and LoRaWAN-to-Modbus bridging | [LPS8v2](dragino-lps8v2-indoor-gateway.md) · [LPS8N](dragino-lps8n-indoor-gateway.md) · [LG308N](dragino-lg308n-indoor-gateway.md)                                         |
| Outdoor LoRaWAN gateway (DLOS8N)                                | Pole- or wall-mounted coverage with an IP65 enclosure, PoE 37–57 V or 4G backhaul                                                                     | [DLOS8N](dragino-dlos8n-outdoor-gateway.md)                                                                                                                                |
| Raspberry Pi concentrator (PG1302)                              | Adding an SX1302 LoRaWAN radio to a Raspberry Pi, TinkerBoard or Orange Pi; Semtech UDP or Basic Station                                              | [PG1302](dragino-pg1302-lorawan-concentrator.md)                                                                                                                           |
| LoRaWAN-to-Modbus gateway (MS48-LR)                             | Polling RS485/RS232 Modbus sensors and exposing them as LoRaWAN uplinks, and writing registers from downlinks                                         | [MS48-LR](dragino-ms48-lr-lorawan-modbus-gateway.md)                                                                                                                       |
| Single-channel private-LoRa gateway (LG01v2)                    | Peer-to-peer and Node-RED experiments where no LoRaWAN network server is involved                                                                     | [LG01v2](dragino-lg01v2-single-channel-gateway.md)                                                                                                                         |
| Learning kit (LoRaWAN IoT Kit v3)                               | Teaching LoRaWAN, Node-RED, peer-to-peer LoRa and relay limits with an LPS8v2, two LA66 boards and a DHT11                                            | [IoT Kit v3](dragino-lorawan-iot-kit-v3.md)                                                                                                                                |
| Temperature and humidity (LHT65N/LHT65S, S31/S31B, D20/D22/D23) | Room, cold-chain, HVAC, soil or multi-point temperature; choose the cabled vs internal probe and LB vs LS power option                                | [LHT65N](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [S31](dragino-s31-s31b-temperature-humidity-sensor.md) · [D20](dragino-d20-d22-d23-temperature-sensor.md) |
| Soil moisture, EC and pH (SE01, SPH01)                          | Volumetric water content, conductivity, soil temperature and acidity for irrigation and agronomy trials                                               | [SE01](dragino-se01-soil-moisture-ec-sensor.md) · [SPH01](dragino-sph01-soil-ph-sensor.md)                                                                                 |
| Generic I/O node (SN50v3)                                       | Twelve working modes for external sensors, pulse counters, relays or analogue/Modbus inputs; the box contains no sensor                               | [SN50v3](dragino-sn50v3-generic-sensor-node.md)                                                                                                                            |
| PT100 transmitter (LTC1/LTC2)                                   | One or two industrial PT100 probes over LoRaWAN; probe is a separate order                                                                            | [LTC1/LTC2](dragino-ltc1-ltc2-pt100-transmitter.md)                                                                                                                        |
| Indoor air quality (AQS01-L)                                    | CO₂, temperature, humidity and pressure for rooms; alarms and datalog but no IP rating                                                                | [AQS01-L](dragino-aqs01-co2-sensor.md)                                                                                                                                     |
| RS485 converter (RS485-LB/LS, RS485-LN, RS485-BL)               | Turning an RS485 Modbus sensor into a LoRaWAN node; LB/LS and BL are battery units, LN is 7–24 V mains and Class C by default                         | [RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md)                                                                                                         |
| Pressure and liquid level (PS-LB/LS)                            | Thread, immersion, food-safe, differential air and bare-node builds with 0.2 % FS accuracy                                                            | [PS-LB/LS](dragino-ps-lb-ps-ls-pressure-sensor.md)                                                                                                                         |
| Ultrasonic distance (DDS04, DDS20, DDS45, DDS75)                | Non-contact level through a container wall or distance to a flat object from 20 mm to 7.5 m; DDS04 takes up to four probes                            | [DDS family](dragino-dds04-dds20-dds45-dds75-ultrasonic-distance-sensor.md)                                                                                                |
| LiDAR ToF distance (LDS12, LDS25, LDS40)                        | Narrow-beam laser distance for tanks, silos and position sensing out to 40 m                                                                          | [LDS family](dragino-lds12-lds25-lds40-lidar-distance-sensor.md)                                                                                                           |
| Microwave radar (MDS120, MDS200, MR-03/12/25)                   | 24, 60 and 80 GHz radar for level and distance through dust, steam or vibration                                                                       | [MDS / MR family](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md)                                                                                             |
| Water quality (WQS-LB/LS)                                       | pH, EC, ORP, dissolved oxygen, turbidity and free chlorine from up to three RS485 probes                                                              | [WQS-LB/LS](dragino-wqs-lb-water-quality-transmitter.md)                                                                                                                   |
| Weather station (WSC2-L, WSC2-Compact-LS)                       | Solar or 12 V transmitter for WSS-xx wind, rain, radiation, PAR, PM and noise sensors                                                                 | [WSC2](dragino-wsc2-weather-station-transmitter.md)                                                                                                                        |
| Flow sensor (SW3L-LB/LS)                                        | Pulse-counting inline turbine meter with 004/006/010/020 probes, total and interval volume, continuous-flow alarm                                     | [SW3L](dragino-sw3l-flow-sensor.md)                                                                                                                                        |

**Check these before you buy or deploy**

The manufacturer manuals contain a handful of conflicts and omissions that change wiring, credentials or radio settings. Each guide documents them in context; the short list is:

* **LG01v2 is not a LoRaWAN gateway.** Its manual describes a single-channel peer-to-peer gateway with a Node-RED server. It cannot register with TTN or ChirpStack.
* **PoE applies to the LPS8NP only.** The standard LPS8N has no PoE input, and neither LPS8N variant has GPS.
* **DLOS8N PoE range is 37–57 V and the enclosure is IP65.** The manual's packing list and antenna notes conflict on whether a stick or a fiberglass antenna is included; confirm with the reseller.
* **LPS8v2 credentials and defaults changed.** Factory reset does not erase the built-in ChirpStack data, and the default server image moved from TTN Stack to ChirpStack v4 (`admin / admin` rather than the older `admin / dragino`).
* **MS48-LR register arithmetic has typos.** The documented register block `0xABCD` with length 14 ends at `0xABDA`, not `0xABE1`; the manual also contains `chmod +` and `df -sh` typos, and FPort 5 downlinks overwrite the configured value.
* **PG1302 needs its own supply and antenna.** The board is rated 5 V 1 A while a Raspberry Pi needs 5 V 3 A, the GPS antenna is not in the box, and `i2cdetect` was removed on newer board revisions.
* **IoT Kit v3 predates the current LPS8v2 firmware.** The kit manual assumes the TTN Stack v3 server, its peer-to-peer example says SF10 in text but `AT+SF=12,12` on the shield and `AT+SF=10,10` on the USB adapter, and the LA66 relay handles uplinks only at 1–3 seconds per packet.
* **Cell and solar suffixes are not cosmetic.** `S31` uses a 3 m cabled SHT31 probe while `S31B` puts it inside the box; `LB` is Li-SOCl₂ and `LS` adds a solar panel and Li-ion cell. Workbook rows ending `-NB`, `-CB`, `-CS`, `-FE` or `-KS` are cellular or mains siblings with different manuals.
* **Several workbook rows are separate products.** LHT65N-E5/PIR/VIB, S31-LB2/S31B-LE/S31-NB, SPH01-NB, the cellular SN50v3 variants and the EXP-Tech `CO2-LE-EU868` are not options on the linked guides. Check the exact SKU and band.
* **LTC1/LTC2 do not include a PT100 probe.** The transmitter is only half the measurement; order a `DR-*` probe separately. The manual also prints the status sensor-model byte as `0x3D` while its TTN example decodes `Node_type: LTC2-LB`, and its AT+MOD examples 3 and 4 both read `0A 02 00 3C 05 01` although the text assigns different channels.
* **SPH01 pH range and SPH01-NB.** The manual's specifications say 3–10 pH while its payload table prints 0–14; treat 3–10 as the accuracy-valid range. `SPH01-NB` is NB-IoT, not LoRaWAN.
* **AQS01-L is indoor, not the CO2-LE.** No IP rating is published and the enclosure is vented. §1.1 says battery life “more than 2 years” while §4.1 says 2–8 years; §6.1 says no calibration is needed while §3.4 warns of drift. CO₂ alarm polling once per minute is a large battery load.
* **RS485 sub-families are different radios and classes.** LB/LS quote +22 dBm / −139 dBm while LN and BL quote +20 dBm / −148 dBm; the RS485-LN is Class C by default and its uplink starts with a PAYVER byte an LB decoder does not expect; the RS485-BL ships powered off and needs the power jumper moved; the RS485W 12 V rail shares `AT+5VT` with a \~130 mA ceiling.
* **The stated 20-minute default is contradicted by `AT+TDC=?`.** On PS-LB/LS, DDS04/20/45/75, LDS12/25/40 and MDS the text says 20 minutes while the example query answers `30000` (30 s) — read the value back. On PS-LB/LS the 3V3 and 5 V rail polarities are inverted (`AT+3V3T=0` normally open, `AT+5VT=0` normally closed), and the MDS120 sampling-speed downlink is `0xB4` in the text but `0xB5` in its examples.
* **Distance-sensor units and headlines disagree with their own tables.** DDS04 §2.4.2 says centimetres while its worked example divides 790 by ten to print 79 cm (wire value is millimetres), and it documents an A13-16 probe no order list offers. LDS40 "0m to 40m" and LDS25 "±1 % starting at 25m" conflict with §1.2/§1.3 (0.1–40 m; ±6 cm to 6 m then ±1 %), and the laser-signal rule differs by model.
* **Radar model bytes collide and the MR manual says “ultrasonic”.** MR-03/12/25 and MDS120 all report FPort 5 model `0x2A`; the MR payload table calls an 80 GHz radar an ultrasonic sensor and its example turns `0x00CB` into 200 mm when the sentinel is `0x00C8` = 200. MDS200 §2.3.3 says 1 hour while §2.4 says 20 minutes, and its FPort 4 frame is a configuration reply, not a measurement.
* **WQS datalog entries are variable, not 11 bytes.** The FPort 3 table lists up to 16 bytes per entry although the text says 11; the flag byte is one byte in the table and two from v1.3.1; an absent DS18B20 returns `0CCC`, which is 327.6 °C when divided by ten, not a null; and a DR-COD probe is documented but not orderable. Confirm firmware and fitted probes before parsing.
* **WSC2 payload examples disagree with each other.** FPort 2 samples are 38 bytes in text, 50 in the figure and “54” in prose, and only the 1.0.3 decoder reads the 38-byte case sensibly; the node is IP66 in §1.2 but IP65 in §5.1, neither manual prints RF power or sensitivity, the kit promises “9 sensors” while §9 says only the transmitter ships, and US915 is printed `S915`. The WSC2-L ships in trigger mode and needs `AT+COUNTMOD=1` for a WSS-08.
* **SW3L conflicts on battery life, decoder and history layout.** The current page claims 5 years where the legacy page claims 10; the FPort 3 byte table does not match the published decoder (the five-entry example does); the FPort 2 decoder labels an interval count `Total_pulse` when PA4 or PB15 is high; the `-020` decoder expects model `0x11` while status reports `0x1F`; and `AT+CLRDTA`'s downlink appears only in the legacy page. The DN10 SW3L-002-FE needs a 200-piece order.

**Manufacturer resources**

* [Dragino Documentation Center](https://wiki.dragino.com/)
* [Dragino product website](https://www.dragino.com/)
* [Dragino downloads](https://www.dragino.com/downloads/)
* [Dragino gateway documentation index](https://wiki.dragino.com/docs/LoRaWAN-Gateway/)
* [Dragino GitHub](https://github.com/dragino)
* Technical support: [support@dragino.com](mailto:support@dragino.com), Monday–Friday 09:00–18:00 GMT+8

**What comes next**

Batches 1–3 now cover twenty-four Dragino families: the eight gateway, concentrator and kit guides, the eight end-node and sensor guides and the eight industrial converter and sensor guides above. Later batches will add the remaining Dragino families in the 18 December 2026 retailer comparison workbook, including SDI-11/SDI-12 converters, WL03A / LWL02 / LWL04 water leak sensors, CPL03 and DS03A switch and door sensors, the CS01 current converter, TS01 tilt sensor, LA66 module, PB01 button, AIS01 camera and the DR-\* accessory probes. Each new page will keep the same source-reviewed specification, payload, diagram, downloads, troubleshooting and SEO/GEO structure.

[Explore AIoT documentation](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
