---
keywords:
  - RAK2470
  - RAK215030
  - RAKwireless 215030
  - WisNode Bridge Serial Prime
  - RS485 Modbus to LoRaWAN
  - RAK2470 datasheet
  - RAK2470 pinout
  - IO.Box
  - RAK2470 Modbus polling
  - RAK2470 TTN
  - RAK2470 ChirpStack
  - RAK2470 firmware
  - FPort 130 131
description: >-
  RAK2470 outdoor RS485 Modbus to LoRaWAN converter (SKU 215030): M12 pinout,
  IO.Box, three LNS integrations, Modbus payloads, remote commands, firmware and
  diagnostics.
---

# RAKwireless RAK2470 (SKU 215030) Outdoor RS485 Modbus to LoRaWAN Converter

The **RAK2470 WisNode Bridge Serial Prime** (manufacturer SKU **215030**, also listed as RAK215030) connects industrial RS485 equipment to a LoRaWAN network. This rugged, pole-mounted converter supports Modbus polling with structured data, polling with raw responses, and passive bidirectional serial forwarding. It uses a 5–12 V DC supply, a four-pin circular connector and a built-in antenna. It is an RS485-only Class C end device, not a gateway or a relay controller.

| Product identity        | Specification                                                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Manufacturer            | RAKwireless                                                                                                                         |
| Model                   | RAK2470 WisNode Bridge Serial Prime                                                                                                 |
| Manufacturer order code | 215030 (confirm frequency variant on label/order)                                                                                   |
| Official product        | [Outdoor RS485 converter](https://store.rakwireless.com/products/wisnode-bridge-serial-prime-rak2470)                               |
| OpenELAB                | [RAKwireless collection](https://openelab.io/collections/brands-rak-wirelss); exact standalone SKU not found in live catalog lookup |
| Configuration           | IO.Box Desktop and dedicated configuration cable (separate accessory)                                                               |
| Official documentation  | [RAK2470 product documentation](https://docs.rakwireless.com/product-categories/wisnode/rak2470/overview/)                          |

![RAK2470 WisNode Bridge Serial Prime outdoor enclosure](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/datasheet/rak2470.png?fm=webp)

_RAK2470 WisNode Bridge Serial Prime outdoor enclosure. Source: RAKwireless official documentation._

{% hint style="warning" %}
RAK2470 is not RAK7431 or RAK2461. It has no physical DI/DO, relay or analog inputs. The common Bridge IO downlink guide also covers other models, so use only RS485 and supported system commands described here. Never connect a 24 V supply directly to the 5–12 V input. Follow your sensor's power requirements, wiring, isolation and register map. Test read-only commands on a bench before enabling remote control in production.
{% endhint %}

## 1. System architecture and application selection

RS485 describes a differential wired physical layer; Modbus RTU defines the request/response protocol used by many industrial sensors. RAK2470 connects one RS485 bus to an existing LoRaWAN infrastructure. In parsing mode the bridge is the polling master, obtains replies, interprets selected registers and reports values upstream. The LoRaWAN gateway forwards radio traffic to a network server, which handles activation, frame counters and delivery to your application. It is not a real-time replacement for a wired PLC network.

![RAK2470 system architecture connecting RS485 sensors through LoRaWAN gateway to cloud](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/typical-application.png?fm=webp)

_RAK2470 system architecture connecting RS485 sensors through LoRaWAN gateway to cloud. Source: RAKwireless official documentation._

```
RS485 slave(s) <---- differential A/B ----> RAK2470
  local sensors                           LoRaWAN Class C end device
                                                    |
                                              LoRa radio link
                                                    |
                                         Compatible LoRaWAN gateway
                                                    |
                                       Network server + payload decoder
                                                    |
                                 Telemetry database / alerting / dashboard
```

Typical cases include solar charge controllers and inverters, street-light monitoring, agricultural moisture and conductivity probes, water or energy meter readings, and remote status telemetry. A wired bus can have several addressed slave devices if the electrical bus design and protocol configuration support them. Do not connect two active Modbus masters to the same physical segment without a designed arbitration scheme. Choose a reporting interval that respects the network's capacity, regional restrictions and application needs; Class C availability improves downlink responsiveness but does not guarantee deterministic timing.

| Requirement                                                                 | Recommended approach                                                           |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Cloud-friendly engineering values                                           | Parsing Mode                                                                   |
| Bridge should poll slave; server needs original Modbus bytes                | Polling Transparent Mode                                                       |
| Server originates complete proprietary/Modbus frames; no autonomous polling | Passive Transparent Mode                                                       |
| DI/DO relay control or mixed IO                                             | Evaluate RAK2461 variants instead                                              |
| Mains or 24 V industrial bus power                                          | Use a correctly rated external regulated supply/isolated design                |
| A battery-operated Class A node                                             | Use an appropriately designed low-power endpoint instead; this unit is Class C |

## 2. Datasheet, dimensions and engineering limits

The official technical datasheet is the primary reference. The manufacturer store and technical datasheet are not fully consistent; the table records the discrepancy rather than offering an unconditional rating.

| Parameter                                          | Official RAK2470 datasheet                                                                    |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| LoRaWAN stack                                      | 1.0.3                                                                                         |
| Regional parameters                                | RP001-1.0.3                                                                                   |
| End-device class                                   | C                                                                                             |
| Supported bands (select correct regional hardware) | EU868, IN865, RU864, US915, AU915, KR920, AS923, CN470                                        |
| Radio TX power                                     | 22 dBm listed in datasheet; storefront specification table says 20 dBm                        |
| RF antenna                                         | Internal fiberglass antenna, 863–928 MHz, VSWR less than 2, efficiency >80%, gain up to 3 dBi |
| RS485 data rates                                   | 9600 / 115200 bit/s in datasheet                                                              |
| RS485 capacity                                     | Up to 32 devices (datasheet and overview)                                                     |
| DC supply                                          | 5–12 V, stable input                                                                          |
| Electrical interface                               | M12-4 circular connector, RS485 A/B + supply and ground                                       |
| Enclosure                                          | Fiberglass, nominal diameter × length 30 × 215 mm                                             |
| Protection grade                                   | IP67 enclosure                                                                                |
| Operating temperature                              | −40 to +85 °C in technical datasheet                                                          |
| Storage temperature                                | −40 to +85 °C in technical datasheet                                                          |
| Mounting                                           | Pole, included steel strips for 55–80 mm diameter                                             |
| PC setup                                           | IO.Box over dedicated configuration cable                                                     |

[Technical datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2470/datasheet/) · [Official product listing](https://store.rakwireless.com/products/wisnode-bridge-serial-prime-rak2470).

{% hint style="info" %}
**Revision-dependent claims:** the store also shows additional baud rates (2400, 4800, 19200, 38400, 57600), a feature claim of 200 Modbus devices, and a separate specification table with working temperature −20 to +70 °C, storage −30 to +85 °C. Use the datasheet's 32-device capacity and published 9600/115200 speeds for initial designs; verify other rates in IO.Box and obtain model/firmware-specific written confirmation before promising a larger bus or operating outside the overlapping temperature range. Regulatory TX limits depend on selected region; the 863–928 MHz antenna spec also does not establish suitability for a CN470 hardware variant. Confirm the actual band and regional approval. The public datasheet has a Certification heading but provides no certificate file there; request the certificate for your purchased variant instead of assuming compliance.
{% endhint %}

The quickstart lists Windows and macOS with Linux described as forthcoming, while the store lists Linux support. Verify actual current IO.Box release before relying on Linux in a commissioning workflow. No guaranteed current consumption or full RS485 isolation specification is provided in the public datasheet; size and qualify the supply and bus accordingly.

## 3. Package, preparation, and wiring

![Official package contents including bridge, mounting kit, T cable and adapter](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/2.package-contents.png?fm=webp)

_Official package contents including bridge, mounting kit, T cable and adapter. Source: RAKwireless official documentation._

| Item                                    | Quantity / purpose                                              |
| --------------------------------------- | --------------------------------------------------------------- |
| RAK2470                                 | 1                                                               |
| Mounting kit / bracket and steel strips | 1 kit; 2 strips                                                 |
| T-type conversion cable                 | 1, 1 m per branch as specified                                  |
| Power adapter                           | 1, included 12 V DC adapter referenced in quickstart            |
| Dedicated configuration cable           | Separate purchase; at least one required; reusable across units |
| RS485 sensor / controller               | User supplied                                                   |
| Gateway and LNS                         | User supplied or separately provided                            |

Prepare a Windows/macOS PC with IO.Box, power supply, known-good RS485 device and its register map, compatible LoRaWAN gateway in range, LNS credentials, mounting tools and meter. The [configuration cable](https://store.rakwireless.com/products/configuration-cable-for-wisnode-bridge-serial-prime-rak2470?intcampaign=rak2470_wisnode_bridge_serial_prime_documentation_quick_start_guide_page\&intcontent=store_link\&intmedium=organic\&intsource=docs_center\&intterm=configuration_cable_for_wisnode_bridge_serial_prime_rak2470) is distinct from the T-type cable and must be acquired before field work. It is used for the device configuration port; do not replace it with a generic RS485-to-USB adapter unless the manufacturer supports that connection.

### M12-4 pin mapping

![Manufacturer M12 four-pin connector pin definition](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/datasheet/3.m12-4-connector-pin-definition-new.png?fm=webp)

_Manufacturer M12 four-pin connector pin definition. Source: RAKwireless official documentation._

| Pin | Signal   | Function               | Direction     |
| --- | -------- | ---------------------- | ------------- |
| 1   | VCC      | 5–12 V DC power input  | Input         |
| 2   | RS485\_A | Differential A+        | Bidirectional |
| 3   | RS485\_B | Differential B−        | Bidirectional |
| 4   | GND      | Power return/reference | Input         |

The drawing establishes orientation; viewing the mating connector from the opposite side can mirror positions. A/B nomenclature varies between manufacturers. Cross-check electrical polarity and sensor documentation, not wire color alone. Do not apply supply voltage to A/B. The device's connector is intended for power plus RS485, not USB or Ethernet.

### T-type cable interfaces

![T-type conversion cable: M12-4, L20-4 and DC power branch](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/datasheet/4.t-type-conversion-cable-new.png?fm=webp)

_T-type conversion cable: M12-4, L20-4 and DC power branch. Source: RAKwireless official documentation._

| Interface                               | Contact | Meaning                                              |
| --------------------------------------- | ------- | ---------------------------------------------------- |
| L20-4 straight-through sensor connector | 1       | Sensor positive power                                |
| L20-4                                   | 2       | Sensor RS485 A                                       |
| L20-4                                   | 3       | Sensor RS485 B                                       |
| L20-4                                   | 4       | Sensor negative power                                |
| M12-4 female-pin connector to RAK2470   | 1       | 5–12 V DC                                            |
| M12-4                                   | 2       | A+                                                   |
| M12-4                                   | 3       | B−                                                   |
| M12-4                                   | 4       | GND                                                  |
| DC barrel port                          | Input   | Shared external power for bridge + compatible sensor |

The standard branch length is 1 m. Longer custom cable options can be requested from RAKwireless (inquiry@rakwireless.com). Confirm pin mapping on custom cables and measure voltage at the device. Do not connect a second supply so that it backfeeds the first; if the sensor has its own power supply, use the manufacturer's documented wiring and common-reference/isolation arrangement.

### Connection method A: self-powered compatible equipment

Some MPPT controllers or inverters expose a compatible four-pin connector that supplies the bridge and RS485 data. Verify the power voltage, pin order, current availability and interface type. If your controller does not provide 5–12 V on the documented VCC pin, do not directly mate it; use a suitable interface and supply.

![Direct and external-power connection scenarios for an RS485 device](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/8.connecting-the-bridge-to-a-device.png?fm=webp)

_Direct and external-power connection scenarios for an RS485 device. Source: RAKwireless official documentation._

### Connection method B: externally powered sensor

1. With supply disconnected, connect sensor positive/negative to L20-4 pins 1/4 and differential A/B to pins 2/3, using manufacturer cable or documented adapters. The RK520-02 moisture, temperature and EC probe is the official example, not a universal register map.
2. Connect the RAK2470 through the T cable. Verify both devices can share the selected 5–12 V voltage; a sensor needing more than 12 V cannot be powered directly from this branch.
3. For initial setup attach the dedicated USB configuration cable as illustrated; otherwise attach the normal operating connector. Connect the included 12 V adapter to the DC input only after inspection.

![Sensor data interface connection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/connecting-the-sensor-to-the-t-type-conversion.png?fm=webp)

_Sensor data interface connection. Source: RAKwireless official documentation._

![RAK2470 configuration cable connection to computer](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/rak2470-connection.png?fm=webp)

_RAK2470 configuration cable connection to computer. Source: RAKwireless official documentation._

![Applying DC power through the T-cable](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/device-with-power-supply.png?fm=webp)

_Applying DC power through the T-cable. Source: RAKwireless official documentation._

4. Once configured, remove the setup cable to restore the operational RS485 path. The bridge shares one serial channel between configuration and field RS485. Normal polling generally cannot be observed while that channel is occupied by setup.
5. Verify the power rail and actual LoRaWAN uplink before installing outdoors.

### RS485 bus design notes

Use a twisted-pair cable suitable for RS485, with a topology and termination/biasing based on the connected devices and cable length. For longer runs, avoid arbitrary stubs and address duplication; proper termination belongs at the appropriate ends, not every slave. Ground potential differences, outdoor surge exposure and inverter switching noise can damage or disrupt unprotected buses. If galvanic isolation is required, choose qualified external isolation and surge protection; no integrated isolation rating is published for this device. Plan the common reference and shield grounding with the site's qualified engineer. Mount the radio away from continuous metal obstructions and test signal quality at its actual height.

## 4. Install IO.Box and establish local configuration

Download the manufacturer app for [macOS](https://apps.apple.com/us/app/io-box/id6472883259?mt=12) or [Windows](https://apps.microsoft.com/detail/9nbxvlt622bs?gl=US\&hl=en-US). The [IO.Box software documentation](https://docs.rakwireless.com/product-categories/software-tools/) and device [quickstart](https://docs.rakwireless.com/product-categories/wisnode/rak2470/quickstart/) give current platform information. Record the app version and firmware before working.

![Local connection from the official quickstart](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/connecting-the-sensor-to-the-t-type-conversion.png?fm=webp)

_Local connection from the official quickstart. Source: RAKwireless official documentation._

![IO.Box Connect Device screen](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/iobox-get-started.png?fm=webp)

_IO.Box Connect Device screen. Source: RAKwireless official documentation._

1. Connect the powered bridge with the dedicated configuration cable and launch IO.Box.
2. Choose Connect Device. Select the detected model/DevEUI. Match the label to prevent configuring the wrong unit.
3. If not detected, power cycle and reconnect promptly. The standard configuration window starts at 30 seconds; operations in the window can extend it, up to 30 minutes. An unsuccessful LoRaWAN join leaves configuration available for correction; after successful activation and window expiration, the serial port changes to normal RS485 service.

![IO.Box no-device detection screen](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/io.box6.png?fm=webp)

_IO.Box no-device detection screen. Source: RAKwireless official documentation._

4. Set RS485 parameters, create poll tasks if required, and save. Configure LoRaWAN settings next. Remove the configuration cable for normal operation.

## 5. RS485 communication and Modbus polling tutorial

### Choose the serial settings

![IO.Box RS485 tab in Parsing Mode](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/parsing-mode.png?fm=webp)

_IO.Box RS485 tab in Parsing Mode. Source: RAKwireless official documentation._

| Setting                       | How to determine                                                         |
| ----------------------------- | ------------------------------------------------------------------------ |
| Baud rate                     | Match slave (9600 or 115200 as technical baseline; verify wider choices) |
| Data bits                     | Match sensor manual                                                      |
| Stop bits                     | Match sensor manual                                                      |
| Parity                        | Match sensor manual (none, odd, even as supported)                       |
| Transmission mode             | Parsing, Polling Transparent, Passive Transparent                        |
| Device address                | Modbus slave address set at actual equipment                             |
| Register addresses/function   | Exact register map, including address convention                         |
| Quantity/scale/representation | Width, signedness, byte/word order and physical units                    |

Modbus RTU addresses on the wire are usually zero-based; a manual's notation such as holding register 40001 may map to protocol offset 0. Do not enter 40001 as an offset automatically. Function 03 reads holding registers, 04 input registers, 01 coils and 02 discrete inputs. Functions that write alter the attached equipment, so keep initial testing read-only.

### Create a parsed polling task

![Add a Modbus poll task (shared Bridge IO screen)](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/add-poll-task.png?fm=webp)

_Add a Modbus poll task (shared Bridge IO screen). Source: RAKwireless official documentation._

Use RS485 > Modbus Poll Task > Add. Set unique Channel ID, Device Address, Function Code, Register Address, data type, quantity if applicable, scale, Sensor Type, and report interval. Use Check and inspect each output before Save.

| Check output | Interpret it                                                      |
| ------------ | ----------------------------------------------------------------- |
| Request      | Raw Modbus request the bridge intends to send                     |
| Response     | Slave's reply, including response function and data               |
| Value        | Parsed representation from chosen type and scale                  |
| Uplink Data  | Resulting application payload according to configured sensor type |

The manufacturer demonstrates temperature, moisture and electrical conductivity poll tasks. It also mentions a pH sensor in the add-task text; these are examples, not a substitute for your sensor's register specification. Use the screenshot values only for the corresponding sensor model/configuration.

![Temperature poll task configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_temperature_poll_task_int.png?fm=webp)

_Temperature poll task configuration. Source: RAKwireless official documentation._

![Moisture poll task configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_moisture_poll_task_int.png?fm=webp)

_Moisture poll task configuration. Source: RAKwireless official documentation._

![Electrical conductivity poll task configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_ec_poll_task_int.png?fm=webp)

_Electrical conductivity poll task configuration. Source: RAKwireless official documentation._

![List of configured parsed polling tasks](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/lorawan-poll-tasks.png?fm=webp)

_List of configured parsed polling tasks. Source: RAKwireless official documentation._

### Original bench example: one Modbus holding register

Assume a test slave at address 1, 9600 bit/s, 8 data bits, no parity, 1 stop bit, with a documented signed temperature register at offset 0x0000, scale 0.1 °C/count. These are hypothetical sensor settings; use the real sensor manual for production.

| Task field         | Value                                                       |
| ------------------ | ----------------------------------------------------------- |
| Channel            | 1                                                           |
| Slave address      | 1                                                           |
| Function           | 03 Read Holding Registers                                   |
| Start              | 0x0000                                                      |
| Data type          | INT16 BE (one register)                                     |
| Scale              | 0.1                                                         |
| Sensor type        | Temperature (103 / 0x67)                                    |
| Reporting interval | 60 s for bench, evaluate regional airtime before deployment |

A corresponding Modbus RTU read request is `01 03 00 00 00 01 84 0A` (including CRC). A raw data word `00 D9` = 217 → 21.7 °C; `FF 9C` is −100 in signed 16-bit two's complement → −10.0 °C. If the data itself is correct but the engineering value is off by a factor of 10, inspect scale; if wildly different, inspect data type, endian ordering or incorrect register address. Check with the known sensor reading before trusting the server's decoder.

### Raw binary poll task within Parsing Mode

If your application needs original Modbus bytes represented as a binary sensor payload, set Data Type to Modbus ADU as shown in IO.Box and Sensor Type to Raw Data in Binary (Modbus ADU). Create each task with the correct slave/function/register details, use Check, then save. The common downlink type table labels code 1 as Modbus PDU; do not infer ADU/PDU handling from a label alone. Confirm whether address and CRC are present by examining the actual uplink for your firmware. This method is distinct from transparent transmission mode.

![Add raw Modbus poll task](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add-poll-task.png?fm=webp)

_Add raw Modbus poll task. Source: RAKwireless official documentation._

![Temperature raw-binary poll task](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_temperature_poll_task_bin.png?fm=webp)

_Temperature raw-binary poll task. Source: RAKwireless official documentation._

![Moisture raw-binary poll task](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_moisture_poll_task_bin.png?fm=webp)

_Moisture raw-binary poll task. Source: RAKwireless official documentation._

![EC raw-binary poll task](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/add_ec_poll_task_bin.png?fm=webp)

_EC raw-binary poll task. Source: RAKwireless official documentation._

![Configured raw-binary polling tasks](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/lorawan-poll-tasks-bin.png?fm=webp)

_Configured raw-binary polling tasks. Source: RAKwireless official documentation._

In normal field operation, remove the configuration cable, attach the T-type cable and wait for the next report. The shared UART can block regular sensor traffic during configuration even if the LoRaWAN activation appears correct.

## 6. Configure LoRaWAN activation and reporting

![IO.Box LoRaWAN configuration tab](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/lorawan-tab6.png?fm=webp)

_IO.Box LoRaWAN configuration tab. Source: RAKwireless official documentation._

| IO.Box field                  | What it means                                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| DevEUI                        | Unique 64-bit device identity supplied by RAK                                                                    |
| Region                        | Must match device band, gateway, LNS and local rules                                                             |
| Join Mode                     | OTAA or ABP                                                                                                      |
| Class                         | C; configure LNS device profile consistently                                                                     |
| AppEUI / JoinEUI              | 64-bit application/join identity for OTAA, terminology varies by server                                          |
| AppKey                        | 128-bit OTAA secret; use unique securely generated keys                                                          |
| ABP parameters                | DevAddr and applicable network/application session keys; configure matching LNS                                  |
| Confirm Mode                  | Requests network acknowledgment of uplinks; adds downlink/airtime load                                           |
| ADR                           | Lets network assign an appropriate data rate when supported                                                      |
| DataRate                      | Manual when ADR is not used; affects range, airtime, maximum payload                                             |
| TX Power Level                | Source describes level 0 as regional maximum and each index increment as −2 dB; verify region and permitted EIRP |
| Global Data Collection Period | 60–86400 seconds                                                                                                 |
| LoRaWAN Status                | Activation indicator; activation is not confirmation of Modbus readings                                          |

Apply settings and use an LNS paired to the gateway. Choose the specific LoRaWAN 1.0.3 device profile and regional parameters, including sub-band/channel plan where relevant. OTAA is generally preferable for new installations. Store keys in a secret manager, not public docs, screenshots or code. For ABP ensure matching counters/session parameters and a deliberate recovery plan. Use confirmed uplinks judiciously and batch readings only where supported and within allowable payload size.

## 7. Three complete network-server onboarding routes

### A. WisGateOS 2 built-in network server

This local route avoids a separate external LNS. Use the gateway's own setup guide for Web UI access and ensure the gateway region matches the node.

1. Sign into the gateway Web UI and open LoRa. Select Built-in network server as the operating mode.

![WisGateOS 2 sign-in](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-wisgateos-v2-login-page.png?fm=webp)

_WisGateOS 2 sign-in. Source: RAKwireless official documentation._

![Gateway LoRa settings page](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-lora-page.png?fm=webp)

_Gateway LoRa settings page. Source: RAKwireless official documentation._

2. In Applications select Add application. Fill name and key configuration. Manufacturer example uses Unified Application Key; for production prefer unique device keys if the server supports them. Auto Add Device needs the Application EUI and matching key; restrict auto-registration to a controlled commissioning window.

![Built-in network server applications](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-application-page.png?fm=webp)

_Built-in network server applications. Source: RAKwireless official documentation._

![New application configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-9.adding-application.png?fm=webp)

_New application configuration. Source: RAKwireless official documentation._

![Unified application key option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-7.unified-application-key.png?fm=webp)

_Unified application key option. Source: RAKwireless official documentation._

![Auto Add Device option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-8.auto-add-device.png?fm=webp)

_Auto Add Device option. Source: RAKwireless official documentation._

3. For the manufacturer's structured payload example select CayenneLPP and Only forward data object. If using raw/transparent payloads or advanced types, use the correct codec rather than assuming every byte is standard Cayenne LPP.
4. Under End devices, add the device manually if it was not auto-registered. Choose activation mode (OTAA in the example), Class C and LoRaWAN MAC version. For ABP enter the applicable session keys. Retain the default frame-counter width unless a verified design requires otherwise.

![Saved application and Add end device](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-11.adding-device.png?fm=webp)

_Saved application and Add end device. Source: RAKwireless official documentation._

![Enter device EUI and add to list](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-13.adding-end-device.png?fm=webp)

_Enter device EUI and add to list. Source: RAKwireless official documentation._

![Confirm adding the device](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-confirm_add_device.png?fm=webp)

_Confirm adding the device. Source: RAKwireless official documentation._

5. Check the gateway's device Online status and IO.Box activation information, disconnect the configuration cable and connect the normal T cable. Wait for real periodic data; verify payload bytes against the local value.

![Device online in built-in LNS](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-device-online.png?fm=webp)

_Device online in built-in LNS. Source: RAKwireless official documentation._

![LoRaWAN status activated in IO.Box](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/lorawan-status6.png?fm=webp)

_LoRaWAN status activated in IO.Box. Source: RAKwireless official documentation._

![Example structured sensor uplink in gateway UI](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/built-in-polling-task-parameters.png?fm=webp)

_Example structured sensor uplink in gateway UI. Source: RAKwireless official documentation._

The official example shows temperature data `00D9` = 217 × 0.1 = 21.7 °C, and EC data `0002EE00` = 192000 × 0.001 = 192 µS/cm. The document's RH/moisture example has an inconsistent written conversion (653 × 0.001 is 0.653, not 65.3 as printed). Verify whether the intermediate is a fraction or a percent with your configured sensor type and generated decoder. Do not propagate the erroneous arithmetic or assign unverified units.

### B. The Things Stack / The Things Network (TTN v3)

First connect the gateway, using the manufacturer guide that matches your chosen method:

* [RAK gateways to TTN v3 over UDP packet forwarder](https://learn.rakwireless.com/hc/en-us/articles/34008685153943-how-to-connect-rak-gateways-to-ttn-v3-via-udp).
* [RAK gateways to TTN v3 with Basics Station LNS](https://learn.rakwireless.com/hc/en-us/articles/34006038655639-how-to-connect-rak-gateways-to-ttn-v3-using-basics-station-lns).
* [RAK gateways to TTN v3 with Basics Station CUPS](https://learn.rakwireless.com/hc/en-us/articles/34004729226775-how-to-connect-rak-gateways-to-ttn-v3-using-basics-station-cups).

IO.Box can automatically create an application and register the current device. Follow [IO.Box integration configuration](https://docs.rakwireless.com/product-categories/software-tools/io-box/integration-configuration/).

1. In IO.Box Integration, select The Things Stack > Onboard to The Things Stack Server. Confirm creation of the device profile.
2. Create/select a server with appropriate cluster address (example eu1.cloud.thethings.network), TLS/API configuration, User ID and authorized API key. Manufacturer example uses port 1884. Check your deployment's actual endpoint. Create scoped credentials through TTN user settings/API keys and save securely.
3. Create/select application and confirm registration of DevEUI and AppKey. Manual alternative: in TTN Console create application, register an end device with the proper region/frequency plan and LoRaWAN 1.0.3 OTAA/ABP parameters, then enter the matching settings in IO.Box.
4. If auto-generated formatter is not installed, IO.Box Integration > Copy Uplink Decode Script and Copy Downlink Encode Script; in TTN select device Payload formatters > Custom JavaScript formatter for Uplink and Downlink, paste and save.

![RAK2470 registered in TTN](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/ttn-added-device.png?fm=webp)

_RAK2470 registered in TTN. Source: RAKwireless official documentation._

![Apply network configuration in IO.Box](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/ttn-active-device.png?fm=webp)

_Apply network configuration in IO.Box. Source: RAKwireless official documentation._

![RAK2470 activated in TTN](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/ttn-device-online.png?fm=webp)

_RAK2470 activated in TTN. Source: RAKwireless official documentation._

5. Apply, check device activation, remove configuration cable, attach the normal RS485 connection, and monitor Live data. Validate the FPort, raw bytes, decoder output and engineering unit.

![TTN data details after normal polling starts](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/ttn-data-details.png?fm=webp)

_TTN data details after normal polling starts. Source: RAKwireless official documentation._

### C. ChirpStack v4

Connect gateway using one supported transport:

* [RAK gateway to ChirpStack v4 over UDP](https://learn.rakwireless.com/hc/en-us/articles/34009196768791-how-to-connect-rak-gateways-to-chirpstack-v4-via-udp).
* [RAK gateway to ChirpStack v4 over MQTT](https://learn.rakwireless.com/hc/en-us/articles/34008806066711-how-to-connect-rak-gateways-to-chirpstack-v4-via-mqtt).
* [RAK gateway to ChirpStack v4 via Basics Station LNS](https://learn.rakwireless.com/hc/en-us/articles/35978760611607-how-to-connect-rak-gateway-to-chirpstack-v4-using-basics-station-lns).

1. In IO.Box Integration select ChirpStack v4 > Onboard to ChirpStack Server and confirm device profile creation.
2. Select/create server, using actual server address and port (the vendor example uses 9480), auth method, scoped API key or supported credentials, and tenant. Generate API key through ChirpStack's API-key management; protect it.
3. Select/create application and confirm end-device registration. Manual route: in ChirpStack create a compatible Class C device profile, select region and MAC/RP versions, create device under the application, enter DevEUI and OTAA keys or ABP session, matching IO.Box.
4. If necessary use IO.Box Copy Encode/Decode Script; paste the JavaScript codec into Device Profile > Codec, submit. After changing a polling task's type/unit/name, adding/removing tasks, or changing parsing/transparent modes, use Update Decoder so the server schema matches the actual device.

![RAK2470 registered in ChirpStack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/chirpstack-added-device.png?fm=webp)

_RAK2470 registered in ChirpStack. Source: RAKwireless official documentation._

![Apply activation in IO.Box](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/chirpstack-active-device.png?fm=webp)

_Apply activation in IO.Box. Source: RAKwireless official documentation._

![Device joined in ChirpStack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/chirpstack-joined-chirpstack.png?fm=webp)

_Device joined in ChirpStack. Source: RAKwireless official documentation._

5. Verify activated status and remove configuration cable. Wait for polling uplinks, check event logs/raw payload and decoded values. Confirm the application delivery route (e.g., your configured MQTT integration or webhook) separately from gateway/LNS connectivity.

![Device online in ChirpStack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/chirpstack-device-online.png?fm=webp)

_Device online in ChirpStack. Source: RAKwireless official documentation._

![Modbus data event details in ChirpStack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/chirpstack-data-details.png?fm=webp)

_Modbus data event details in ChirpStack. Source: RAKwireless official documentation._

### Fleet profiles and codec maintenance

IO.Box Profiles can save configurations for reuse on identical models and matching interface/sensor types. Save a validated template after bench testing; do not duplicate unique EUIs, AppKeys, API keys or location metadata. When poll configuration changes, regenerate the matching server decoder for TTN or ChirpStack. Retain a versioned copy of the codec and raw sample bytes. For the full server integration screens and profiles, use [IO.Box Integration Configuration](https://docs.rakwireless.com/product-categories/software-tools/io-box/integration-configuration/).

## 8. Instant configuration uplink (FPort 3)

Immediately after successful OTAA Join Accept (or ABP session initialization), the bridge emits its configuration summary independently of normal application telemetry. This eleven-byte packet uses FPort 3. Sample hex: `1201010000246f05030000`.

| Offset (zero-based) | Bytes       | Interpretation                       |
| ------------------- | ----------- | ------------------------------------ |
| 0                   | 12          | Protocol vendor                      |
| 1                   | 01          | Protocol version                     |
| 2                   | 01          | Configuration message type           |
| 3–6                 | 00 00 24 6F | Last four bytes of DevEUI            |
| 7                   | 05          | Region (US915)                       |
| 8                   | 03          | 3 enabled RS485 poll tasks           |
| 9                   | 00          | Enabled DI channels, zero on RAK2470 |
| 10                  | 00          | Enabled DO channels, zero on RAK2470 |

Region code reference: 1 CN470, 2 RU864, 3 IN865, 4 EU868, 5 US915, 6 AU915, 7 KR920, 8 AS923-1, 9 AS923-2, 10 AS923-3, 11 AS923-4. These are payload codes; they do not assign legal operating bands.

![FPort 3 configuration event in built-in LNS (shared Bridge IO example)](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/instant-configuration-uplink/bulit-in-instant.png?fm=webp)

_FPort 3 configuration event in built-in LNS (shared Bridge IO example). Source: RAKwireless official documentation._

![FPort 3 configuration event in TTN](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/instant-configuration-uplink/ttn-instant.png?fm=webp)

_FPort 3 configuration event in TTN. Source: RAKwireless official documentation._

![FPort 3 configuration event in ChirpStack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/instant-configuration-uplink/chirpstack-instant.png?fm=webp)

_FPort 3 configuration event in ChirpStack. Source: RAKwireless official documentation._

OpenELAB parser example for an application service; run only for FPort 3, not the normal telemetry FPort:

```python
def parse_config(fport: int, payload_hex: str) -> dict:
    frame = bytes.fromhex(payload_hex)
    if fport != 3 or len(frame) != 11 or frame[:3] != bytes([0x12, 1, 1]):
        raise ValueError("Not a supported Bridge IO configuration packet")
    names = {1:"CN470", 2:"RU864", 3:"IN865", 4:"EU868", 5:"US915",
             6:"AU915", 7:"KR920", 8:"AS923-1", 9:"AS923-2",
             10:"AS923-3", 11:"AS923-4"}
    return {"dev_eui_suffix": frame[3:7].hex().upper(),
            "region": names.get(frame[7], "Unknown"),
            "rs485_tasks": frame[8], "di": frame[9], "do": frame[10]}

print(parse_config(3, "1201010000246f05030000"))
# 0000246F, US915, 3 RS485 tasks, 0 DI and 0 DO
```

This frame does not contain the entire DevEUI. Identify the device from authenticated LNS metadata and use the suffix as a consistency check. A configuration uplink does not prove slave communication.

## 9. Remote configuration via LoRaWAN downlink

The official [remote configuration protocol](https://docs.rakwireless.com/product-categories/wisnode/rak2470/remote-device-configuration-via-lorawan-downlink/) covers several Bridge IO models. This section filters it for **RS485-only RAK2470**. Hardware-unavailable DI, DO, AI, AO, RTD, DS18B20 and pulse counter types are not usable even if a common firmware reserves numerical channels.

### FPort selection and preflight

| FPort | Direction / function                                      | RAK2470 use                                                      |
| ----- | --------------------------------------------------------- | ---------------------------------------------------------------- |
| 1     | Downlink DO control                                       | Not supported (no DO); uplinks may carry sensor/transparent data |
| 3     | Uplink configuration summary                              | See §8                                                           |
| 10    | Downlink channel read/write; response uplink              | Modbus parameter management                                      |
| 11    | Downlink reboot                                           | FF FF FF, no application response                                |
| 130   | Downlink Modbus request in Polling Transparent Mode       | Bridge adds CRC                                                  |
| 131   | Downlink complete RS485 frame in Passive Transparent Mode | Bridge forwards unchanged                                        |

Ports 130 and 131 require firmware v2.1.7 or later where enabled. Check device version and configured mode. Enter the port in the LNS port field separately from payload; hex bytes are not ASCII strings. A confirmed downlink is only a radio-level receipt; verify actual configuration response or slave result. Do not send remote write requests to live equipment until tested on an isolated bench with documented authority.

### FPort 10: command-byte encoding

Format: channel ID (1 byte), command (1 byte), then operation-specific bytes. Command bits:

| Bits | Meaning                                                                                                                                                               |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 7    | 0 read; 1 write                                                                                                                                                       |
| 6–3  | Channel type: 7 = Modbus (0=DI, 1=DO, 2=AI, 3=AO, 4=PT100/PT1000, 5=DS18B20, 6=pulse counter unsupported; 8–15 reserved; other types not physical RAK2470 interfaces) |
| 2    | Channel enable state (0 disabled / 1 enabled)                                                                                                                         |
| 1–0  | 00 combined; 01 individual parameter; others not defined here                                                                                                         |

| Modbus operation                         | Command hex |
| ---------------------------------------- | ----------- |
| Combined read                            | 38          |
| Combined write enabled                   | BC          |
| Individual read                          | 39          |
| Individual write enabled                 | BD          |
| Combined response channel enabled (read) | 3C          |

A successful FPort 10 operation returns an uplink on FPort 10; the enable bit in a read response represents the current state. Invalid type/index can generate no application reply. Read back the configuration if in doubt.

### Combined parameter order and lengths

| Index | Parameter            | Type / size      |
| ----- | -------------------- | ---------------- |
| 0     | Slave/device address | u8 / 1           |
| 1     | Function code        | u8 / 1           |
| 2     | Register address     | u16 / 2          |
| 3     | Quantity             | u16 / 2          |
| 4     | Data type            | u8 / 1           |
| 5     | Scale                | IEEE-754 f32 / 4 |
| 6     | Sensor type          | u8 / 1           |
| 7     | Interval             | u32 / 4          |

Multi-byte values are encoded in the byte order of the official examples (big-endian for these configuration fields). Combined read for Modbus channel 1: `01 38`. Manufacturer example response `01 3C 01 04 00 01 00 01 04 3D CC CC CD 67 00 00 00 3C` decodes as enabled channel 1, slave 1, FC04, offset 1, quantity 1, INT16 BE, scale 0.1, temperature, interval 60 s.

Configure example channel 1 with read holding register, slave 1, offset 0, quantity 1, INT16 BE, scale 0.1, temperature and 60 s:

```
FPort: 10
01 BC 01 03 00 00 00 01 04 3D CC CC CD 67 00 00 00 3C
```

This is the protocol example; it configures active polling only if the attached sensor supports these settings. Format matches the official example. Read back with `01 38` and inspect the FPort 10 response.

### Individual parameter update

Format for read: channel / command / parameter index. Format for write: channel / command / index / exactly sized value. To change only interval of enabled Modbus channel 1 to 600 seconds (0x00000258), use `01 BD 07 00 00 02 58` on FPort 10. Read the interval with `01 39 07` and verify the reply. Do not guess indexes for unsupported channels.

### Complete Modbus data type codes

For FC03/FC04, firmware automatically sets Quantity according to fixed-width 16-bit/32-bit data type. Other functions preserve specified quantity. Binary and string are variable length.

| Type        | Code | Register count where fixed |
| ----------- | ---- | -------------------------- |
| Modbus PDU  | 1    | —                          |
| INT8        | 2    | 1                          |
| UINT8       | 3    | 1                          |
| INT16 BE    | 4    | 1                          |
| INT16 LE    | 5    | 1                          |
| UINT16 BE   | 6    | 1                          |
| UINT16 LE   | 7    | 1                          |
| INT32 ABCD  | 8    | 2                          |
| INT32 DCBA  | 9    | 2                          |
| UINT32 ABCD | 10   | 2                          |
| UINT32 DCBA | 11   | 2                          |
| FLOAT ABCD  | 12   | 2                          |
| FLOAT DCBA  | 13   | 2                          |
| Binary      | 14   | Variable                   |
| INT32 CDAB  | 15   | 2                          |
| UINT32 CDAB | 16   | 2                          |
| FLOAT CDAB  | 17   | 2                          |
| String      | 18   | Variable                   |

Source: remote configuration guide, Modbus Data Type Codes. The firmware-specific table is authoritative; no code for BADC is documented. Confirm type/word order by testing a known value against the sensor manual. Do not interpret the numeric type ID as a standard Modbus function code.

### Scale encoding (IEEE-754)

| Factor | Four hexadecimal bytes |
| ------ | ---------------------- |
| 1      | 3F 80 00 00            |
| 10     | 41 20 00 00            |
| 100    | 42 C8 00 00            |
| 1000   | 44 7A 00 00            |
| 0.1    | 3D CC CC CD            |
| 0.01   | 3C 23 D7 0A            |
| 0.001  | 3A 83 12 6F            |

### Sensor type code reference

The sensor type denotes the interpretation/routing of parsed payloads, not a physical transducer built into RAK2470. The common Bridge IO table includes digital/analog output labels; they do not provide physical channels on this product.

| Meaning               | Decimal | Meaning                | Decimal |
| --------------------- | ------- | ---------------------- | ------- |
| Digital input         | 0       | Digital output         | 1       |
| Analog input          | 2       | Analog output          | 3       |
| Nitrogen              | 16      | Phosphorus             | 17      |
| Potassium             | 18      | Salinity               | 19      |
| Dissolved oxygen      | 20      | Chemical oxygen demand | 22      |
| Turbidity             | 23      | NO3                    | 24      |
| NH4                   | 25      | BOD                    | 26      |
| Illuminance           | 101     | Presence               | 102     |
| Temperature           | 103     | Gas                    | 105     |
| High precise humidity | 112     | Barometer              | 115     |
| Battery level         | 116     | Precipitation          | 119     |
| Gas percentage        | 120     | CO2 concentration      | 125     |
| High precision EC     | 127     | VOC                    | 138     |
| Gust                  | 146     | Strikes                | 147     |
| Capacity              | 184     | DC current             | 185     |
| DC voltage            | 186     | Moisture               | 188     |
| Wind speed            | 190     | Wind direction         | 191     |
| Precision EC          | 192     | High precision pH      | 193     |
| pH                    | 194     | PM10                   | 227     |
| PM2.5                 | 228     | Orientation            | 229     |
| Noise                 | 233     | Raw binary Modbus      | 241     |
| Raw binary 2          | 243     | Raw binary 4           | 244     |
| Generic float32       | 245     | Generic int32          | 246     |
| Generic uint32        | 247     | Raw binary             | 248     |

Source: manufacturer [remote command parameter reference](https://docs.rakwireless.com/product-categories/wisnode/rak2470/remote-device-configuration-via-lorawan-downlink/). Regenerate payload codecs after changing these types.

### Original Python example to build a configuration command

```python
import struct

def modbus_config(channel, slave, func, reg, qty, dtype, scale,
                  sensor_type, interval):
    # FPort 10, enabled combined write. Big-endian fields.
    if func not in (3, 4):
        raise ValueError("Example accepts read-register polling only")
    if not 1 <= slave <= 247 or not 0 <= reg <= 65535:
        raise ValueError("Invalid Modbus slave or register")
    if not 60 <= interval <= 86400:
        raise ValueError("Example interval outside configured planning range")
    return (bytes([channel, 0xBC, slave, func])
            + struct.pack(">HHBfBI", reg, qty, dtype, scale, sensor_type, interval))

cmd = modbus_config(1, 1, 3, 0, 1, 4, 0.1, 103, 60)
print(cmd.hex(" "))
# 01 bc 01 03 00 00 00 01 04 3d cc cc cd 67 00 00 00 3c
```

This helper constructs the shown read-register polling task; it does not connect to a network, send messages, or validate the target register map. When using the LNS, select FPort 10 and copy just the resulting bytes. Start with read-only Modbus operations.

### FPort 11: remote restart

Send the exact 3-byte sequence `FF FF FF` on port 11. The unit restarts immediately on receipt. No application-level reply is expected. Schedule downtime, then verify reconnect and a fresh uplink. If a local serial console is available the documented event is `+EVT:DOWNLINK REBOOT`. A reboot must not be used as a routine substitute for diagnosing supply or bus failures.

## 10. Transparent RS485 modes and raw frame examples

Only one transmission mode may be active at once. The selected LoRaWAN region and data rate determine maximum application payload; streaming serial data at full baud rate over LoRaWAN is not feasible. Design traffic to fit network airtime and maximum payload.

![Polling Transparent Mode settings (shared Bridge IO documentation)](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/polling-transparent-mode.png?fm=webp)

_Polling Transparent Mode settings (shared Bridge IO documentation). Source: RAKwireless official documentation._

### Polling Transparent Mode: active requests without structured parsing

Choose RS485 > Transmission Mode > Polling Transparent Mode. Configure serial settings, add and validate polling tasks, then save. The bridge queries slaves according to the task and returns raw Modbus response data. Downlink FPort 130 lets the server initiate a Modbus request; include address/function/data, **exclude CRC** — the firmware generates it.

![Transparent polling task validation](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/polling_transparent_temperature.png?fm=webp)

_Transparent polling task validation. Source: RAKwireless official documentation._

Example: read one holding register starting at offset 0x0000 from slave 1. FPort 130 payload is `01 03 00 00 00 01`. Bridge sends the RTU frame `01 03 00 00 00 01 84 0A`. Another official example uses FC02, offset 0x0200, quantity 1: FPort 130 `01 02 02 00 00 01` becomes RTU `01 02 02 00 00 01 B8 72`. The raw RS485 response is delivered on uplink FPort 1; the official protocol describes removing the three-byte channel/type/payload-length wrapper, leaving the raw response. Confirm the payload format for your firmware and configured decoder, and preserve the raw bytes.

### Passive Transparent Mode: bidirectional forwarded serial frames

![Passive Transparent Mode without a polling task (shared Bridge IO screen)](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/passive-transparent-mode.png?fm=webp)

_Passive Transparent Mode without a polling task (shared Bridge IO screen). Source: RAKwireless official documentation._

Set Passive Transparent Mode and matching serial parameters; no active polling task is needed. RS485 receive data becomes raw LoRaWAN uplinks. Downlink FPort 131 sends a complete frame exactly as supplied. For Modbus RTU, **include** the CRC. Example of reading a single discrete input: `01 02 02 00 00 01 B8 72`. The same frame would be wrong on FPort 130 because the bridge would append another CRC. Incoming long data may be split across multiple FPort 1 uplinks; do not assume that each LNS payload is one complete serial protocol frame. Handle frame assembly according to actual observed firmware behavior; avoid payload sizes that require fragmentation when possible.

### CRC calculation example

```python
def modbus_crc(data: bytes) -> bytes:
    crc = 0xFFFF
    for value in data:
        crc ^= value
        for _ in range(8):
            crc = (crc >> 1) ^ 0xA001 if crc & 1 else crc >> 1
    return crc.to_bytes(2, "little")

frame = bytes.fromhex("01 02 02 00 00 01")
full = frame + modbus_crc(frame)
assert full.hex() == "010202000001b872"
print("port 130:", frame.hex())
print("port 131:", full.hex())
```

A Modbus exception response (function code with high bit set) is a real reply indicating a slave-side exception, unlike a timeout. Distinguish it from LNS ACK and decode using the slave documentation.

## 11. Send and verify downlinks on each server

| Server               | Procedure                                                                                                                                            |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Built-in WisGateOS 2 | LoRa > Applications > End devices > Downlink; enable frame confirmation as appropriate, fill FPort and HEX Bytes, Send.                              |
| TTN                  | Application > End Device > Messaging > Schedule downlink; select Bytes, port and hex, choose queue insertion policy, optionally confirmed, schedule. |
| ChirpStack           | Application > device > Queue; fill confirmed flag, FPort and HEX, Enqueue.                                                                           |

![Built-in LNS downlink form](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/built-in-downlink-rs485.png?fm=webp)

_Built-in LNS downlink form. Source: RAKwireless official documentation._

![TTN Schedule downlink form](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/ttn-downlink-rs485.png?fm=webp)

_TTN Schedule downlink form. Source: RAKwireless official documentation._

![ChirpStack enqueue form](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/chirpstack-downlink-rs485.png?fm=webp)

_ChirpStack enqueue form. Source: RAKwireless official documentation._

Use a queue policy appropriate to your application; Replace queue overwrites existing commands, so avoid it where outstanding actions should be preserved. Check target DevEUI, exact port, mode, frame length, device activation and response. For FPort 10, wait for response on port 10 or read back. For reboot, wait for reconnection. For 130/131, validate the actual raw FPort 1 response, not just confirmed MAC ACK. Secure network/application API access and audit configuration changes. LoRaWAN can delay or lose messages; use independent safeguards for critical process controls.

## 12. Outdoor pole mounting and field deployment

Preconfigure on a bench. Inspect enclosure and cable seals, fit the bracket using four M4 × 20 screws, then attach to a 55–80 mm diameter pole with two steel strips from the mounting kit. Use a suitable tool and qualified mechanical mounting practice. Confirm positive retention, cable strain relief, drip loops, connector engagement and antenna clearance. The IP67 rating refers to the enclosure when correctly assembled, not exposed ports or arbitrary cable modifications.

![Secure RAK2470 to supplied mounting bracket](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/5.fixing-the-device-to-the-mounting-kit.png?fm=webp)

_Secure RAK2470 to supplied mounting bracket. Source: RAKwireless official documentation._

![Attach steel strip fasteners around pole](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/6.using-the-steel-strips.png?fm=webp)

_Attach steel strip fasteners around pole. Source: RAKwireless official documentation._

![Mated circular connector after installation](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/7.adding-the-connector.png?fm=webp)

_Mated circular connector after installation. Source: RAKwireless official documentation._

Before leaving site: verify stable supply, expected signal quality, successful LNS activation, decoded sensor reading compared with local reference, reception over several reporting periods, and at least one benign read-only downlink if relevant. Do not rely on a single successful packet. Document position, assigned band, gateway ID, firmware and sensor register map.

## 13. Maintenance, firmware upgrade, reboot and factory reset

![IO.Box System Reset and Firmware Upgrade controls](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/system.png?fm=webp)

_IO.Box System Reset and Firmware Upgrade controls. Source: RAKwireless official documentation._

Use the model-specific [RAK2470 firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK2470/Firmware/RAK2470_Latest_Firmware.zip) from the [official maintenance guide](https://docs.rakwireless.com/product-categories/wisnode/rak2470/maintenance-and-firmware-upgrade/). This is a direct manufacturer download target; the binary is not inspected or flashed in this document. Do not substitute RAK2461, RAK7431 or unrelated WisBlock firmware.

1. Record firmware and hardware revision, serial number, device type, DevEUI, band, configuration, polling tasks and codec. Secure backup of credentials and settings; plan downtime.
2. Install the current compatible IO.Box app, power device from stable supply and connect using local configuration cable.
3. Download firmware to computer, select Firmware Upgrade and the correct package/file according to IO.Box. Review displayed firmware information, click Upgrade and wait. Do not unplug or power-cycle during update.

![Review firmware information before update](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/firmware-info1.png?fm=webp)

_Review firmware information before update. Source: RAKwireless official documentation._

![Firmware transfer in progress](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/upgrading1.png?fm=webp)

_Firmware transfer in progress. Source: RAKwireless official documentation._

![Successful firmware upgrade confirmation](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/upgrade-ok1.png?fm=webp)

_Successful firmware upgrade confirmation. Source: RAKwireless official documentation._

4. After completion reconnect, check firmware version, verify settings and region, join, unplug configuration cable and retest RS485 telemetry/transparent modes and remote reads. For transparent modes verify v2.1.7+.
5. Reboot in System tab if required; after OK the session disconnects. Reconnect after restart.

![Reboot confirmation dialog](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/reboot.png?fm=webp)

_Reboot confirmation dialog. Source: RAKwireless official documentation._

6. Reset to Factory only when deliberately reprovisioning the device. Save configuration before confirmation, as network and application settings may need restoration.

![Reset to Factory operation](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak2470/quickstart/reset.png?fm=webp)

_Reset to Factory operation. Source: RAKwireless official documentation._

Device Version Information includes hardware and firmware version, DevEUI, model, serial number, device type and frequency band. For recurring problems capture these plus raw request/response and LNS events, removing keys and personal/site-sensitive details before sharing.

## 14. Troubleshooting decision matrix

| Symptom                                | Checks in order                                                                                                                                                            |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No device in IO.Box                    | Stable 5–12 V, correct configuration cable, host port/app, re-enter 30 s window by power cycle; check actual device identity                                               |
| Device not activated                   | Correct regional band and channel plan, gateway connected to same LNS, matching DevEUI/JoinEUI/AppKey or ABP parameters, RF range; inspect join events                     |
| Joined but no application data         | Remove configuration cable (shared serial port), normal T connection, active tasks/interval, sensor supply and RS485 wiring, LoRaWAN payload size                          |
| RS485 timeout                          | Check A/B orientation, slave address, baud/parity/data/stop, supply under load, common reference, termination/bias and presence of another master; validate with one slave |
| Modbus exception                       | Inspect function and exception code, offset convention, quantity and permissions in slave manual                                                                           |
| Value incorrect / negative / 10× off   | Compare known raw register value, signedness, byte/word order, scale, expected unit and current decoder revision                                                           |
| Only FPort 3 seen                      | Configuration summary is not sensor data; wait normal reporting period after leaving configuration mode; verify task count >0 for polling modes                            |
| Decoder not showing all tasks          | Update server payload codec after changes; check mode, type and payload size; inspect raw uplink                                                                           |
| FPort 10 has ACK but no changed config | Wrong channel/type, enable bit, index or length; confirm actual FPort 10 response using a read operation                                                                   |
| FPort 130 timeout                      | Select Polling Transparent, firmware support, no CRC in payload, correct slave settings                                                                                    |
| FPort 131 timeout                      | Select Passive Transparent, firmware support, full frame including CRC, correct RS485 protocol                                                                             |
| Large frames missing/incomplete        | Determine max payload under current region/DataRate, reduce length/poll quantity, use correct fragmentation strategy                                                       |
| Downlink delayed                       | Check gateway/LNS queue, activation, network restrictions and Class C device profile; do not rely on deterministic timing                                                  |
| Unit goes offline after FPort 11       | Restart is expected; wait for rejoin and next uplink                                                                                                                       |
| Intermittent field resets              | Measure stable supply at device under load, inspect connector, environmental conditions, grounding and interference                                                        |
| Firmware upgrade failed                | Keep stable power, do not use incompatible package; follow maintenance guide and contact manufacturer if recovery is required                                              |
| Condensation or physical damage        | Remove power and inspect properly; replace damaged seals/cables rather than continuing operation                                                                           |

## 15. Production commissioning checklist

| Layer                | Record and acceptance criteria                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Product / regulatory | Exact model, SKU, region, firmware and verified approval/operating constraints                                             |
| Power                | Measured input voltage at the bridge with sensor operating, source current capacity, fuse/protection design where required |
| RS485                | M12 pinout photo, slave addresses, serial format, tested register map, correct scale and known-value response              |
| IO.Box               | Local setup and saved task list, mode and reporting interval, profile version                                              |
| LoRaWAN              | Gateway online, device activated with matching band, FPort 3 summary and application data                                  |
| Application          | Correct decoder output, expected units, raw sample retained; alarms and data freshness tested                              |
| Remote maintenance   | Read-only test and corresponding response, firmware file/recovery record                                                   |
| Installation         | Pole fit, secure connector/strain relief, enclosure condition, RF measurements                                             |
| Long-run test        | Observe multiple polling periods in normal conditions and expected fault handling; test offline/reconnect behaviour        |

## 16. Downloads and official documentation map

| Manufacturer resource                                                                                                                                                                                                                                                                                                                                          | Covered here                                             |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [Product overview](https://docs.rakwireless.com/product-categories/wisnode/rak2470/overview/)                                                                                                                                                                                                                                                                  | §1 architecture, applications                            |
| [Quick start](https://docs.rakwireless.com/product-categories/wisnode/rak2470/quickstart/)                                                                                                                                                                                                                                                                     | §3 wiring, §4 IO.Box, §6 network setup, §12 installation |
| [RS485 device configuration guide](https://docs.rakwireless.com/product-categories/wisnode/rak2470/rs485-device-configuration-guide/)                                                                                                                                                                                                                          | §3, §5 and §7: parsed and raw poll, three LNS routes     |
| [Instant configuration uplink](https://docs.rakwireless.com/product-categories/wisnode/rak2470/instant-configuration-uplink/)                                                                                                                                                                                                                                  | §8 full 11-byte packet                                   |
| [Remote configuration via downlink](https://docs.rakwireless.com/product-categories/wisnode/rak2470/remote-device-configuration-via-lorawan-downlink/)                                                                                                                                                                                                         | §9–11 applicable command tables and verification         |
| [RS485 transparent transmission](https://docs.rakwireless.com/product-categories/wisnode/rak2470/rs485-transparent-transmission/)                                                                                                                                                                                                                              | §10 modes, FPort 130/131 examples                        |
| [Maintenance and firmware upgrade](https://docs.rakwireless.com/product-categories/wisnode/rak2470/maintenance-and-firmware-upgrade/)                                                                                                                                                                                                                          | §13 update, reboot, reset                                |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2470/datasheet/)                                                                                                                                                                                                                                                                        | §2 ratings, §3 pinout and cable                          |
| [Direct manufacturer RAK2470 latest firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK2470/Firmware/RAK2470_Latest_Firmware.zip)                                                                                                                                                                                                                         | Firmware update (verify release and downloaded file)     |
| [IO.Box macOS download](https://apps.apple.com/us/app/io-box/id6472883259?mt=12) / [IO.Box Windows download](https://apps.microsoft.com/detail/9nbxvlt622bs?gl=US\&hl=en-US)                                                                                                                                                                                   | Device setup                                             |
| [Dedicated configuration cable](https://store.rakwireless.com/products/configuration-cable-for-wisnode-bridge-serial-prime-rak2470?intcampaign=rak2470_wisnode_bridge_serial_prime_documentation_quick_start_guide_page\&intcontent=store_link\&intmedium=organic\&intsource=docs_center\&intterm=configuration_cable_for_wisnode_bridge_serial_prime_rak2470) | Ordering/accessory                                       |
| [IO.Box integration configuration](https://docs.rakwireless.com/product-categories/software-tools/io-box/integration-configuration/)                                                                                                                                                                                                                           | TTN/ChirpStack profiles and generated codecs             |
| [RAKwireless product listing](https://store.rakwireless.com/products/wisnode-bridge-serial-prime-rak2470)                                                                                                                                                                                                                                                      | SKU, variants and package                                |
| [RAKwireless Forum](https://forum.rakwireless.com/)                                                                                                                                                                                                                                                                                                            | Community troubleshooting                                |

The official chapter pages have a documentation export selector. Use it for current offline copies; the manufacturer does not expose every chapter as a fixed direct PDF URL. All eight chapters are incorporated with the RS485-specific scope; common screenshots sourced from RAK2461 document assets are identified as shared Bridge IO illustrations. Nonexistent DI/DO/analog interfaces are deliberately not taught as RAK2470 features. The separate integration page includes more software-level screenshots for onboarding.

## 17. FAQ

**What is RAK215030?** It is manufacturer order code 215030 for the RAK2470 WisNode Bridge Serial Prime outdoor Modbus/RS485-to-LoRaWAN converter. Confirm band-specific variant on the label.

**Is a configuration cable included?** No; the manufacturer expressly requires at least one separately purchased configuration cable, which can be reused.

**How many RS485 devices can be used?** The technical overview and datasheet list up to 32, whereas the storefront mentions 200. Design to the technical baseline and obtain written confirmation for greater capacity or different hardware/firmware revisions.

**Can I power it from 24 V?** Not directly. Supply 5–12 V DC with adequate capacity. Use a properly rated regulated system if source voltage is higher.

**Does it support Modbus TCP?** The hardware interface is RS485, and the LoRaWAN bridge supports Modbus serial polling/raw transport. Modbus TCP is a different transport and is not a documented native interface.

**Can I connect a relay or analog sensor?** It has no physical DI/DO or analog input; use an RS485-compatible transducer or a suitable other Bridge IO model such as RAK2461.

**Why do I see a join but no poll data?** The setup cable occupies the shared RS485 configuration channel. Restore the normal T-cable connection and wait for reporting.

**What is the difference between FPort 130 and 131?** Port 130 is TX in Polling Transparent mode, and adds the Modbus CRC automatically. Port 131 is passive raw transmission and needs the complete serial frame including CRC for Modbus.

**Can I use TTN and ChirpStack?** Yes, with appropriate regional gateway and LNS configuration. IO.Box can generate codecs and assist onboarding to both.

**Can I use the bridge for safety-critical control?** Treat LoRaWAN as best-effort wireless telemetry, not a deterministic or safety-rated control loop. Use a separate qualified local protective system.

## 18. Related OpenELAB engineering guides and review status

* [RAK7431 WisNode Bridge Serial guide](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md) — different model; do not apply its command/firmware details to RAK2470.
* [RAKwireless guide index](./).
* Source review: 24 December 2026. This guide adds original wiring decision criteria, numeric examples, code, field validation and diagnostic procedures to the technical source set. Specification discrepancies are explicitly marked; no physical device was exercised or firmware flashed. Use the latest manufacturer revision and your own acceptance testing.
