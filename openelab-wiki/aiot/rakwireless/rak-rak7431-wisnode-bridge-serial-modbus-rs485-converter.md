---
keywords:
  - RAK7431
  - RAK7431 WisNode Bridge Serial
  - RS485 Modbus to LoRaWAN
  - RAK7431 wiring pinout
  - RAK7431 AT commands
  - RAK7431 polling
  - RAK7431 MQTT FPort 129
  - RAK7431 firmware
description: >-
  RAK7431 WisNode Bridge Serial engineering guide: RS485 Modbus wiring, LoRaWAN
  OTAA, AT commands, scheduled polling, MQTT remote configuration, DFU and
  debugging.
---

# RAK7431 WisNode Bridge Serial: RS485 Modbus to LoRaWAN

{% hint style="info" %}
**Exact model:** [**RAK7431 WisNode Bridge Serial — RS485 Modbus to LoRaWAN**](https://store.rakwireless.com/products/lorawan-rs485-modbus-bridge-rak7431). Manufacturer listing example SKU 203000 (regional options vary). A matching active OpenELAB.io listing could not be verified at review time; use the manufacturer model and regional band when confirming availability. This guide covers RAK7431, not the analog-input RAK7432/RAK7434 or newer Bridge IO Lite.
{% endhint %}

### Overview

What is the RAK7431? It is an industrial serial-to-LoRaWAN bridge that connects up to 16 addressed RS485 devices to a wireless IoT network. The RAK7431 can query Modbus RTU slaves on a schedule, forward their responses as radio payloads, and accept commands from an application over LoRaWAN. It is a LoRaWAN **end device**, not a gateway, RS485-to-Ethernet adapter or Modbus TCP server. A compatible LoRaWAN gateway and network server are required.

![RAK7431 WisNode Bridge Serial enclosure and antenna](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431.png?fm=webp)

_RAKwireless — RAK7431 WisNode Bridge Serial enclosure and antenna._

Typical use: retrofit a wired bus containing water meters, temperature/humidity transmitters, energy monitors, industrial controllers or agricultural instruments without running a new field cable all the way to a control room.

There are two independent protocol choices to understand:

| Choice                             | What changes                                                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------------- |
| MODBUS / P2P data interface        | How the bridge works with serial instructions                                                |
| Scheduled polling enabled/disabled | Whether the bridge periodically executes stored requests autonomously                        |
| Transparent / non-transparent      | Whether serial bytes are forwarded directly or framed inside the manufacturer's DTU protocol |
| OTAA / ABP                         | How the LoRaWAN end device is activated                                                      |
| Class A / B / C                    | When the device receives downlinks; firmware and LNS must support chosen class               |

In its Modbus mode the unit maintains up to 32 polling instructions; each can be up to 128 bytes. This is distinct from the supported 16 physical RS485 nodes. A single node can have multiple polls at different register addresses.

### Applications and network architecture

![RAK7431 serial bridge bidirectional LoRaWAN network topology](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431-1.png?fm=webp)

_RAKwireless — RAK7431 serial bridge bidirectional LoRaWAN network topology._

The example architecture is field instruments → two-wire RS485 → RAK7431 → LoRaWAN gateway → LNS → application. Downlink traffic travels in the reverse direction. The bridge must be the intended bus master for queries; separate external masters on the same half-duplex network can collide. Use unique Modbus slave addresses and one consistent serial setting. The application should distinguish a stale value, a communication error and a legitimate zero reading.

Unlike a fully wired control system, LoRaWAN has limited bandwidth and variable latency. Use it for monitoring and non-time-critical commands, not safety interlocks, emergency stops or deterministic motion control. A confirmed downlink acknowledges radio protocol delivery; it does not prove that an instrument executed a command. Verify application response and physical readback where required.

### Technical specifications

Values from the [official RAK7431 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7431/datasheet/); software capabilities are further detailed in the [AT Command Manual](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/).

| Parameter                      | Value                                                                                                                                     |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol                       | LoRaWAN 1.0.3                                                                                                                             |
| Class                          | A, B, C listed; verify support of installed firmware and LNS (quick-start examples use A/C)                                               |
| Activation                     | OTAA, ABP                                                                                                                                 |
| Radio variants                 | RU864, IN865, EU868, US915, AU915, KR920, KR923 listed in datasheet; more region command options in manual depending on HB/MB/LB hardware |
| Max conducted LoRa TX power    | 20 dBm, subject to legal region/antenna limits                                                                                            |
| Antenna interface              | Datasheet lists SMA male; inspect mating port/gender before buying antenna                                                                |
| Bus                            | RS485, 16 addressed nodes                                                                                                                 |
| Data baud rate                 | Datasheet lists 9600–115200 bps; AT manual also lists 2400, 4800, 14400                                                                   |
| Poll entries                   | Up to 32, 128 bytes each, IDs 1–127                                                                                                       |
| Serial framing                 | 7/8 data bits, 1/1.5/2 stop bits, NONE/EVEN/ODD parity per command manual                                                                 |
| DC input                       | 8–48 V DC                                                                                                                                 |
| USB input                      | 5 V / 500 mA via Micro USB (device only)                                                                                                  |
| Output voltage                 | VOUT follows VIN when DC-powered; not available on USB-only supply                                                                        |
| Rated device power             | Maximum 1 W                                                                                                                               |
| MCU sleep                      | Manufacturer lists 4 µA sleep; not total installed system consumption                                                                     |
| Interface protection           | 18 kV HBM; 13 kV IEC61000-4-2 contact; 4 kV IEC61000-4-4 EFT per datasheet                                                                |
| Enclosure                      | Metal, IP31                                                                                                                               |
| Dimensions                     | 93.6 × 100.3 × 24 mm                                                                                                                      |
| Operating / storage            | −30…+65 °C / −40…+85 °C                                                                                                                   |
| Installation                   | Wall, DIN rail, optional magnetic accessories                                                                                             |
| Indicators                     | Red USB power; green operation/data                                                                                                       |
| Firmware in official datasheet | v1.1.0069 at source review                                                                                                                |

Manufacturer quotes open-area range above 15 km, not a guaranteed range for industrial installations. Frequency, antenna, interference, obstructions, gateway sensitivity, installation and legal EIRP determine actual performance. Verify RF coverage on site. IP31 is not an outdoor-rated enclosure; use a suitably rated cabinet in wet or dusty locations. Do not infer compliance certificates for all variants from interface immunity values.

### Hardware, pinout and wiring

![RAK7431 bottom panel and port labels](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431-4.png?fm=webp)

_RAKwireless — RAK7431 bottom panel and port labels._ ![RAK7431 interface terminal definitions](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/rak7431-interface-pin-def.png?fm=webp)

_RAKwireless — RAK7431 interface terminal definitions._

| Terminal/interface | Function               | Connection                                        |
| ------------------ | ---------------------- | ------------------------------------------------- |
| VIN                | DC positive            | 8–48 V DC positive                                |
| GND (supply)       | Return                 | DC negative                                       |
| 485A               | Differential bus A     | Match instrument A (check its marking / polarity) |
| 485B               | Differential bus B     | Match instrument B                                |
| GND (data)         | Reference              | Sensor reference when required by design          |
| VOUT               | External sensor supply | Follows VIN only on the DC supply                 |
| Micro USB          | Configuration/power    | 5 V, up to 500 mA; data cable for AT console      |
| Reset              | Restart                | Short press                                       |
| Red LED            | USB power indicator    | Not a reliable DC power indicator                 |
| Green LED          | System/data indicator  | Flashes during traffic                            |

Good practice: use manufacturer wiring figure for screw-terminal order. Never feed 24 V into an RS485 signal pin, nor assume VOUT is a regulated 5 V or 12 V source. Confirm downstream voltage and current rating; the published 1 W is device rated power, not a guaranteed VOUT load capacity. Use independent sensor power if unsure. RS485 common-mode voltage and surge conditions must be assessed; the table does not establish galvanic isolation. Use isolation or surge mitigation as needed.

![RAK7431 Modbus wiring and external device connection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431-5.png?fm=webp)

_RAKwireless — RAK7431 Modbus wiring and external device connection._ ![RAK7431 connected to a field sensor and DC supply](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/device-with-power-supply.png?fm=webp)

_RAKwireless — RAK7431 connected to a field sensor and DC supply._

#### Connect a single Modbus sensor safely

1. Identify the sensor's current supply rating, communication terminals, protocol, slave address, baud/parity/data/stop bits and register map. The software cannot infer its register layout.
2. With power off, attach the matching LoRa antenna. Wire a regulated DC supply to VIN/GND. Wire A-to-A and B-to-B, and GND when appropriate. Some vendors use A/B nomenclature differently; use the actual polarity definition. If using VOUT, ensure the sensor tolerates VIN and verify the output capability for the exact revision.
3. Use twisted-pair RS485 cable. Prefer a linear daisy-chain bus; avoid long stubs/star branches. Terminate both physical ends using appropriate impedance (commonly 120 Ω when required by the cable/system design); do not add resistors at every intermediate device. Use correctly designed failsafe bias and one bus master.
4. For initial commissioning use one slave with its known address and direct connection. Start with read-only holding/input register requests. Validate remote read before allowing writes to actuators.
5. Energize the sensor and bridge, inspect operation, then connect the USB data cable and configure. If connecting USB and DC concurrently for configuration, follow hardware guidance; USB cannot energize VOUT. Avoid unintended ground loops across an industrial PC.

#### Mounting

![RAK7431 wall, DIN rail and magnetic mounting options](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/mounting.jpg?fm=webp)

_RAKwireless — RAK7431 wall, DIN rail and magnetic mounting options._

Mounting to wall or DIN rail is standard. Magnetic mount needs the optional assembly. Provide cable strain relief, antenna clearance, dry environment and maintenance access. Keep serial cable away from variable-frequency drives and mains runs; use shielding and grounding appropriate to the site. Never assume IP31 protects against sprayed water or condensation.

### Software and local AT configuration

Download the [RAK Serial Port Tool](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip) (ZIP), use it on your supported system, or another compatible serial terminal configured to match the documented console. Connect Micro USB (data-capable) and choose the enumerated port. Windows Device Manager shows COM ports; on Linux inspect /dev/ttyUSB\* or /dev/ttyACM\* and check permissions, and on macOS inspect /dev/cu.\*. Configuration console is **115200 baud**, 8 data bits, no parity, 1 stop bit, no flow control per manual; it is separate from the Modbus bus baud rate.

![RAK Serial Port Tool connection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/rak-serial-port-tool.png?fm=webp)

_RAKwireless — RAK Serial Port Tool connection._

Set CR+LF termination for commands. Example read/write/test syntax: AT+REGION, AT+REGION=EU868, AT+REGION=?. On this firmware, bare command name is the read form; the =? form is a capability test, not necessarily a readback. Expect value then OK for successful reads, OK for writes, or ERROR code and message. Don't paste blocks into a terminal too quickly; send one line, wait for its response, then continue. Use these readbacks before changing configuration:

```
AT+SYSINFO
AT+VERSION
AT+DEVEUI
AT+REGION
AT+CLASS
AT+JOINMODE
AT+BAUDRATE
AT+DATABIT
AT+STOPBIT
AT+PARITY
AT+DTUMODE
AT+TRANSPARENT
AT+ENABLEPOLL
AT+POLLPERIOD
AT+POLLTASK
```

Never publish root or session keys, even in screenshots. DevEUI can identify a physical device. Store credentials in an access-controlled vault. Record configuration before firmware/reset changes.

### Getting started: join a LoRaWAN network

#### Region and activation planning

Use the exact physical regional-band variant. The command accepts EU433, CN470, CN470ALI, RU864, IN865, EU868, US915, AU915, KR920 and AS923 in the source manual; a command accepting a region does not mean a particular RF board can transmit there. Align server frequency plan, radio hardware, gateway sub-band/channels and network rules. EU868 examples below are illustrative only. For US915/AU915 check channel-mask mapping and network server sub-band plan.

For OTAA, provision DevEUI (8 bytes / 16 hex digits), AppEUI (JoinEUI, 8 bytes) and AppKey (16 bytes / 32 hex digits). For ABP use DevAddr (4 bytes), NwkSKey and AppSKey (16 bytes each); configure unique session keys and frame counters according to server policy. Prefer OTAA for initial setup and security.

| Class | Use                                                                                         |
| ----- | ------------------------------------------------------------------------------------------- |
| A     | Receive windows follow an uplink; lowest radio receive duty; downlink may wait              |
| B     | Scheduled additional receive slots; requires network/beacon support                         |
| C     | Receiver stays open much of the time; convenient for DC-powered control, higher consumption |

The datasheet lists all three classes, while the built-in network quick-start describes A and C; verify your specific firmware/service before relying on Class B.

#### Option A — WisGate built-in network server

Use a compatible RAK gateway in Built-in network server mode, e.g. [RAK7268CV2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) or [RAK7289V2](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md). The gateway region must match the bridge and antenna.

1. Log in to the gateway web interface, select LoRa, check Work mode is Built-in network server. Navigate to Applications. ![WisGateOS LoRa work mode](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/lora-page.png?fm=webp)

_RAKwireless — WisGateOS LoRa work mode._ 2. Add an application with name, optional description and appropriate type. Choose separate application keys per device where practical; unified key and Auto Add Device using Application EUI are supported by the example but expand the key's impact if compromised. RAK's example uses CayenneLPP / Only forward data object; choose the payload display appropriate to raw Modbus data, as CayenneLPP is not a generic Modbus decoder. ![Create an application in built-in network server](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/application-page.png?fm=webp)

_RAKwireless — Create an application in built-in network server._ ![Unified application key option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/7.unified-application-key.png?fm=webp)

_RAKwireless — Unified application key option._ 3. In End devices choose Add end device. Set OTAA, device/group name, supported class, frame counter and MAC version according to the bridge (datasheet 1.0.3). Add the bridge's exact DevEUI, and set the corresponding credentials. For ABP fill session keys and DevAddr; don't copy sample keys. ![Add end device with matching identity](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/13.adding-end-device.png?fm=webp)

_RAKwireless — Add end device with matching identity._ 4. Use USB configuration to write the matching credentials on RAK7431, then set mode/region and restart. The next block shows placeholders—replace each with your device's actual hexadecimal value without brackets.

```
AT+DEVEUI=<16-HEX-DIGIT-DEV-EUI>
AT+APPEUI=<16-HEX-DIGIT-JOIN-EUI>
AT+APPKEY=<32-HEX-DIGIT-APP-KEY>
AT+REGION=EU868
AT+JOINMODE=OTAA
AT+CLASS=C
AT+RESTART
```

![AT configuration of RAK7431 for LoRaWAN](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/configuring-the-rak7431.png?fm=webp)

_RAKwireless — AT configuration of RAK7431 for LoRaWAN._ ![Serial console displaying successful join](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/rak7431-successful-join.png?fm=webp)

_RAKwireless — Serial console displaying successful join._

Expected: device restarts, sends OTAA join request, reports EVENT:1:JOIN\_NETWORK when activated, and shows a join event in LNS. If no join, debug radio layer first; if join requests arrive but no accept, investigate region, app credentials, server profile, nonce or receive path. Only proceed to sensor data when activation is proven.

#### Option B — The Things Stack / TTN

Use [The Things Stack Console](https://eu1.cloud.thethings.network/) (select appropriate deployment cluster). A compatible connected gateway must be within range.

1. Create application, choose organization/owner, lowercase unique application ID, optional name/description.
2. Add end device. The official quick start uses the device repository: search vendor RAKwireless Technology Co., RAK7431 WisNode Bridge Serial, select listed matching hardware/firmware profile and frequency plan. If profile unavailable, use manual registration consistent with LoRaWAN 1.0.3 and actual regional parameters. ![RAK7431 device repository entry](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/image006.png?fm=webp)

_RAKwireless — RAK7431 device repository entry._ 3. EU example: Europe 863–870 MHz with recommended SF9 RX2. Enter actual JoinEUI/AppEUI and DevEUI label/readback, generate a unique AppKey; assign device ID and register. ![The Things Stack device registration details](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/image007.png?fm=webp)

_RAKwireless — The Things Stack device registration details._ 4. Set matching local values with AT commands above; use Class A for basic TTN test, region corresponding to physical hardware, OTAA, restart. Open Live data and verify join and first uplink. ![The Things Stack live data for RAK7431](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/image013.png?fm=webp)

_RAKwireless — The Things Stack live data for RAK7431._

For ABP, select ABP server provisioning and write AT+DEVADDR, AT+NWKSKEY, AT+APPSKEY and AT+JOINMODE=ABP, restart, send a test message, and preserve frame counters. ABP does not perform an OTAA join exchange. Do not disable frame counters simply to hide an authentication problem.

#### Option C — Helium network

The manufacturer [quick start](https://docs.rakwireless.com/product-categories/wisnode/rak7431/quickstart/#connect-to-helium) illustrates Helium's older console interface: create a device, select or generate DevEUI, AppEUI and AppKey, register and configure the bridge with matching OTAA credentials, region and Class A, restart, and view live events.

![Helium console example device registration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/4.add-device.png?fm=webp)

_RAKwireless — Helium console example device registration._ ![Helium console example live join and packet data](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/7.live-data.png?fm=webp)

_RAKwireless — Helium console example live join and packet data._

These screenshots are historical; Helium operator/LNS onboarding and console availability can change. Use your current Helium-compatible LNS and coverage, follow its provisioning process, and do not expect the exact old workflow or account balance to remain unchanged. The activation principles are the same.

### RS485 Modbus data transmission and polling

#### Configure serial parameters

Use the exact parameters from the instrument documentation. Example for a 9600 bps slave using 8N1 (the sensor in RAK's example uses 9600; framing must actually match yours):

```
AT+BAUDRATE=9600
AT+DATABIT=8
AT+STOPBIT=1
AT+PARITY=NONE
AT+DTUMODE=MODBUS
AT+MODBUSTIMEOUT=500
AT+MODBUSRETRY=1
AT+TRANSPARENT=1
AT+ENABLEPOLL=1
AT+POLLPERIOD=60
AT+RESTART
```

The 500 ms response timeout and retry are engineering example values; choose based on the slave's documented latency. Serial framing configuration and enabling polling become active at restart. Poll period and task changes apply next cycle or reboot; DTU mode, transparent mode and timeout/retry apply immediately according to the manual. Poll interval is seconds. Don't schedule more bus work or radio packets than the interval can support.

![RAK7431 polling flow between gateway and field nodes](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431-2.png?fm=webp)

_RAKwireless — RAK7431 polling flow between gateway and field nodes._ ![RAK7431 transparent and framed serial data flow](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/datasheet/rak7431-3.png?fm=webp)

_RAKwireless — RAK7431 transparent and framed serial data flow._

#### Construct and verify a read request

Modbus RTU frame 01 03 00 00 00 02 C4 0B is a read-holding-register request; address 1, function 03, start address zero, two registers and CRC16 sent low byte first. It is valid for the manufacturer's example only if those registers mean what the sensor documentation says. Human-readable register numbers (e.g. 40001) are not automatically the transmitted offset; consult the slave map.

```
AT+ADDPOLL=1:010300000002C40B
AT+POLLTASK
```

If additional slaves have addresses 4, 8 and 15, and identical register mapping, official example request hex is:

| Task | Device address | Request bytes    |
| ---- | -------------- | ---------------- |
| 1    | 01             | 010300000002C40B |
| 2    | 04             | 040300000002C45E |
| 3    | 08             | 080300000002C492 |
| 4    | 0F             | 0F0300000002C525 |

```
AT+ADDPOLL=2:040300000002C45E
AT+ADDPOLL=3:080300000002C492
AT+ADDPOLL=4:0F0300000002C525
AT+POLLTASK
```

Add only physically present slaves with correct map. An instruction ID can be 1–127, maximum stored instructions 32, each instruction up to 128 bytes. To delete an obsolete task use AT+RMPOLL=2 (example ID), then read AT+POLLTASK. For recurring calendar-based tasks the manual supports AT+ADDSCHEDULETASK=id:type:weekday:hour:minute:second:data with WEEK/DAY/HOUR; weekday 0 Sunday and 1–6 Monday–Saturday; hour 0–23, minute/second 0–59; hours not used for HOUR. The weekday only applies to WEEK. Confirm current device local time and exact omitted parameter syntax in the manual; use AT+RMSCHEDULETASK=id to remove.

#### Observe a complete data path

Enable logs as needed using AT+SYSLOGLVL=6 (diagnostic level; reduce after testing). On serial console look for DTU Tx (request), DTU Rx (reply), LoRa Tx (radio transmit). Compare the bytes with the LNS payload:

![Transparent RS485 response in serial output](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/transparent-mode.png?fm=webp)

_RAKwireless — Transparent RS485 response in serial output._ ![Non-transparent response with protocol header](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/non-transparent-mode.png?fm=webp)

_RAKwireless — Non-transparent response with protocol header._

For the RAK temperature/humidity example register values 0x0210 and 0x012F represent 528 and 303 raw counts, scaled by 0.1 to 52.8% RH and 30.3 °C. That scaling is sensor-specific; other models may use signed 16-bit, IEEE754 floats, different word order or scaling. Never infer temperature from any unsolicited two-register reply.

Illustrative Python decoder for a transparent Modbus RTU response carrying precisely two 16-bit registers:

```python
def crc16_modbus(data):
    crc = 0xffff
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = (crc >> 1) ^ (0xa001 if crc & 1 else 0)
    return crc

def decode_two_registers(frame, expected_addr=1):
    if len(frame) != 9 or frame[0] != expected_addr:
        raise ValueError("Unexpected frame length or address")
    if frame[1] != 3 or frame[2] != 4:
        raise ValueError("Not a two-register function-03 reply")
    if crc16_modbus(frame[:-2]) != int.from_bytes(frame[-2:], "little"):
        raise ValueError("CRC mismatch")
    return [int.from_bytes(frame[i:i+2], "big") for i in (3, 5)]

# Construct a synthetic valid response for the example values.
body = bytes.fromhex("0103040210012F")
reply = body + crc16_modbus(body).to_bytes(2, "little")
humidity, temperature = decode_two_registers(reply)
print(humidity / 10, temperature / 10)
```

Expected synthetic output: 52.8 30.3. The sample assumes the original full RTU CRC is preserved; inspect real data. If the gateway encodes Base64, decode that first; for framed mode remove the documented DTU header and validate the payload type/length before calling. A Modbus exception reply has function code bit 7 set, not normal register data. Treat timeouts and exception codes as errors, not zeros.

#### Poll-cycle engineering

Estimate bus request/reply time from baud and framing, plus turnaround, sensor delay, timeout and retries. A 500 ms timeout plus one retry means a nonresponsive slave can consume at least approximately 1 second before overhead. With many slaves, bus time and radio airtime can both become bottlenecks. Avoid polling high-rate live control registers over LoRaWAN; increase intervals, combine logically adjacent read-only registers with suitable payload size, use fewer retries, and keep regional payload size and duty-cycle constraints. The 128-byte instruction storage limit is not the guaranteed allowable LoRaWAN payload size. Measure end-to-end delivery and rate-limit remote commands.

### MQTT integration and remote configuration

The manufacturer [MQTT guide](https://docs.rakwireless.com/product-categories/wisnode/rak7431/mqtt-integration-and-remote-configuration/) uses the WisGate built-in network server and MQTT.fx. These topics are specific to the gateway's MQTT integration, not The Things Stack or ChirpStack's topic schemas.

#### Connect a client and read uplink messages

1. Confirm bridge joined and sending data. Enable the gateway MQTT service and use its documented connection parameters (default example port 1883, broker address gateway IP). Install MQTT.fx or a compatible client. ![MQTT.fx profile broker address and port](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/mqttfx-settings.png?fm=webp)

_RAKwireless — MQTT.fx profile broker address and port._ 2. Use unique client ID, configured authentication and TLS if supported. Plain MQTT port 1883 should remain on a trusted private network; do not expose it publicly. Click Connect or use mosquitto\_sub. 3. A temporary wildcard subscription # can debug an isolated lab broker; for normal use subscribe to the application-specific topics and apply broker ACLs.

```
Application/<application_ID>/device/<device_EUI>/join
Application/<application_ID>/device/<device_EUI>/rx
Application/<application_ID>/device/<device_EUI>/tx
Application/<application_ID>/device/<device_EUI>/ack
Application/<application_ID>/device/<device_EUI>/status
```

```bash
mosquitto_sub -h GATEWAY_IP -p 1883 \
  -t 'Application/APP_ID/device/DEV_EUI/rx' -v
```

Replace placeholders; authentication and TLS options depend on site config. Observe rx when the bridge polls. Configure the application Decode Type in LoRa → Applications → selected application settings to view raw/hex or encoded data as desired. A Base64 string is transport encoding, not a sensor value.

![RAK7431 uplink MQTT data](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/subscribed-topic-data.png?fm=webp)

_RAKwireless — RAK7431 uplink MQTT data._ ![WisGateOS payload decode type setting](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/quickstart/data-encode-decode-type.png?fm=webp)

_RAKwireless — WisGateOS payload decode type setting._

#### FPort routing

| FPort | Uplink                                       | Downlink                                |
| ----- | -------------------------------------------- | --------------------------------------- |
| 1–128 | Scheduled poll/task; port associated with ID | Reserved                                |
| 129   | Framed remote response                       | Remote framed instruction               |
| 130   | Transparent serial bytes                     | Transparent remote serial request       |
| 200   | —                                            | Remote restart                          |
| 201   | —                                            | Remote ADR setting                      |
| 202   | —                                            | Remote data rate (ADR off)              |
| 203   | —                                            | Remote power (ADR off)                  |
| 204   | —                                            | Remote confirmation setting             |
| 205   | —                                            | Retransmission control (confirmed mode) |

Other ports are reserved per manual; do not choose undocumented message types. LoRaWAN reserved FPorts and limits also apply. A Class A device may not see a downlink before its next uplink.

#### DTU framed packet layout

Header has five bytes followed by message body:

| Offset   | Field                                      | Size     |
| -------- | ------------------------------------------ | -------- |
| 0        | DTU\_CMD                                   | 1 byte   |
| 1–2      | MSER sequence                              | 2 bytes  |
| 3–4      | MDATA\_LEN (body length, excluding header) | 2 bytes  |
| 5 onward | MDATA                                      | variable |

High bit of command indicates uplink (1) versus downlink (0); next bit indicates failure (1) versus success (0); reserved bit and lower five bits encode type. Example command 03 becomes 83 for success and C3 for failure. Track sequence numbers and validate total body length instead of assuming every response is successful.

| Type     | Operation                               | Success code                  |
| -------- | --------------------------------------- | ----------------------------- |
| 01       | Scheduled poll/task                     | 81                            |
| 02       | Remote serial transfer                  | 82                            |
| 03/04/05 | Add/remove/read poll entry              | 83/84/85                      |
| 06/07    | Read/set LoRa configuration             | 86/87                         |
| 08/09    | Read/set DTU settings                   | 88/89                         |
| 0A/0B/0C | Add/remove/read calendar-scheduled task | 8A/8B/8C                      |
| 1D/1E    | Initialize LoRa/DTU settings            | 9D/9E                         |
| 1F       | Restart system                          | 9F (see manual for operation) |

The full [AT command manual Appendix II](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/#appendix-ii-modbus-data-encapsulation-protocol) defines message subtype fields and failure codes. Use the official framing definition for firmware in service. In particular, the online MQTT example contains apparent length/hex inconsistencies in some write/read responses; don't blindly copy an odd-length hex string.

#### Appendix II message bodies and configuration limits

The detailed official protocol further specifies these body fields. The table gives the message structure for constructing or examining packets, not permission to change a production bridge without validation.

| Type    | Request body                                                  | Success body                                                       | Failure body                   |
| ------- | ------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------ |
| 01      | Autonomous scheduled report, not a command to run             | task ID + response                                                 | task ID/error, verify firmware |
| 02      | Raw serial instruction bytes                                  | response bytes                                                     | error code                     |
| 03      | task ID (1 byte) + instruction                                | task ID                                                            | task ID + error                |
| 04      | task ID                                                       | task ID                                                            | task ID + error                |
| 05      | task ID                                                       | task ID + instruction                                              | task ID + error                |
| 0A      | task ID, schedule type, weekday/hour/minute/second, task data | task ID                                                            | task ID + error                |
| 0B      | task ID                                                       | task ID                                                            | task ID + error                |
| 0C      | task ID                                                       | task ID, schedule type, weekday/hour/minute/second, task data      | task ID + error                |
| 06      | empty                                                         | DR, TX power, confirm, retry, ADR, duty-cycle flag (one byte each) | error code                     |
| 07      | those six configuration bytes                                 | empty                                                              | error code                     |
| 08      | empty                                                         | poll enable, period, timeout, retry, packed RS485 framing          | error code                     |
| 09      | corresponding DTU configuration                               | empty                                                              | error code                     |
| 1D / 1E | empty                                                         | empty                                                              | error code                     |

Calendar schedule codes: 00 hourly, 01 daily, 02 weekly; weekday 0=Sunday, 1–6=Monday–Saturday. Deleting a nonexistent entry may return success as an idempotent operation. The manual's packed RS485 byte includes baud index 0–7 (2400, 4800, 9600, 14400, 19200, 38400, 57600, 115200), data bits, stop bits (0/1/2 for 1/1.5/2), parity (0/1/2 for none/even/odd); read and write tables contradict one another on data-bit interpretation. The manual's read/write DTU field sizes and timeout units also conflict with its 3600-second example and reset values (1000 ms), so do not implement 08/09 field parsing or writes solely from that table. Check actual firmware and contact RAK for authoritative layout. Prefer USB AT commands for configuring bus timing and framing until resolved.

The remote LoRa body uses DR 0–5 and TX power value 0–20 per Appendix II; remote retry field is listed 0–15, unlike local AT+RETRY range 1–8. This is a remote protocol distinction and firmware-dependent. Do not disable regional airtime protections. The manual's reset-state values include DR0, 19 dBm, confirmed on, retry 3, ADR on and duty-cycle off; these are manufacturer-reported initialization values, not safe universal recommendations. DTU initialization lists polling enabled, 3600 s, timeout 1000 ms and 115200 8N1 (packed E0). Verify before reconnecting any controlled equipment.

#### Remote configuration examples (use isolated bench network)

Publish to the tx topic with FPort 129, data encoding configured to hex as in the manufacturer example. Begin with read-only LoRa configuration:

```json
{"confirmed":true,"fPort":129,"data":"0600010000"}
```

Expected response type 86, sequence 0001; body contains data rate, power setting, confirmed flag, retry, ADR and duty-cycle settings. For read DTU config:

```json
{"confirmed":true,"fPort":129,"data":"0800020000"}
```

Response 88 with corresponding sequence gives poll enabled, cycle, bus timeout, retry and RS485 settings. These examples use distinct sequence numbers to allow matching. For adding the test poll task:

```json
{"confirmed":true,"fPort":129,"data":"030003000901010300000002C40B"}
```

Breakdown: 03 add; 0003 sequence; 0009 body length; 01 task; eight-byte Modbus instruction. Verify response code 83 plus matching sequence, body length and task ID; confirm actual task inventory via serial and next poll. Acknowledgment is not the same as a validated reading. For read task 1, header/body hex 050004000101; for delete task 1 on test hardware 040005000101 (destructive to that task). Expected reply code 85 or 84 respectively, or failed status. Use a unique serial per command and back up production configuration.

The official guide also demonstrates 07 setting LoRa parameters; its published example is odd-length hex, so verify valid header/body length and field parameters against Appendix II before generating the command. 09 configures DTU poll period, e.g. official example body 01 00000E10 01 0050 changes period to 3600 s with other bus parameters; verify all fields because it changes more than period. Commands 1D and 1E restore LoRa/DTU settings; do not send in production without backup. Prefer local USB for initial radio changes because remote misconfiguration can orphan the device.

For parser-side validation of a framed response:

```python
def parse_dtu(raw):
    if len(raw) < 5:
        raise ValueError("Short DTU header")
    cmd = raw[0]
    seq = int.from_bytes(raw[1:3], "big")
    length = int.from_bytes(raw[3:5], "big")
    if len(raw) != 5 + length:
        raise ValueError("Declared payload length mismatch")
    return {"uplink": bool(cmd & 0x80),
            "failed": bool(cmd & 0x40),
            "type": cmd & 0x1f, "sequence": seq,
            "data": raw[5:].hex()}
```

Illustrative structural parser only; add firmware-specific decoding and field checks for every subtype. Do not interpret failure bodies as valid sensor values.

### AT command reference

Full syntax, examples and regional DR tables: [RAK7431 AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/). The following reference covers all listed command groups in engineering terms. Most readable commands also support =?; write command responses should be checked individually.

| Command (AT+ prefix)            | Value / purpose                                                                                                           |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| DEVEUI, APPEUI, APPKEY          | OTAA identity and key; 8, 8, 16 bytes respectively                                                                        |
| DEVADDR, APPSKEY, NWKSKEY       | ABP address/session keys; 4, 16, 16 bytes                                                                                 |
| REGION                          | Region string supported by appropriate hardware                                                                           |
| JOINMODE                        | OTAA or ABP                                                                                                               |
| PUBLIC                          | Public/private LoRaWAN network setting, 0/1                                                                               |
| CLASS                           | A/B/C; verify LNS                                                                                                         |
| ADR                             | 0/1 adaptive data rate                                                                                                    |
| DATARATE                        | Regional DR index when ADR disabled                                                                                       |
| CONFIRM                         | 0/1 unconfirmed/confirmed uplink                                                                                          |
| RETRY                           | LoRa confirmed retransmission settings                                                                                    |
| CHANNEL                         | Read channel map; write startid:endid only for CN470/US915/AU915, restart                                                 |
| ADDCHANNEL, RMCHANNEL           | Add/remove freq:drmin:drmax in permitted EU433/RU864/EU868/KR920/AS923, restart                                           |
| CHANMASK                        | Read-only hex channel mask; use AT+CHANNEL to set the channel range for CN470/US915/AU915                                 |
| TXPOWER                         | Transmit power in dBm when ADR is off; supported steps max EIRP minus 2n, subject to hardware/antenna and regional limits |
| PINGNB                          | Class B ping-slot periodicity setting                                                                                     |
| LPTP                            | RAK proprietary message splitting (0 off default/1 on), compatible only with RAK built-in LNS                             |
| BAUDRATE                        | 2400/4800/9600/14400/19200/38400/57600/115200 as listed in manual                                                         |
| DATABIT                         | 7/8                                                                                                                       |
| STOPBIT                         | 1/1.5/2                                                                                                                   |
| PARITY                          | NONE/EVEN/ODD                                                                                                             |
| DTUMODE                         | P2P/MODBUS                                                                                                                |
| MODBUSTIMEOUT                   | Response window in milliseconds                                                                                           |
| TRANSPARENT                     | 1 transparent; 0 framed (default)                                                                                         |
| MODBUSRETRY                     | 0 to 8                                                                                                                    |
| ENABLEPOLL                      | 1 on, 0 off; restart                                                                                                      |
| POLLPERIOD                      | Cycle seconds                                                                                                             |
| ADDPOLL, RMPOLL, POLLTASK       | Add/remove/list periodic requests                                                                                         |
| ADDSCHEDULETASK, RMSCHEDULETASK | Add/delete calendar-triggered serial tasks                                                                                |
| TIMEZONE                        | −12 to +12                                                                                                                |
| VERSION, SYSINFO                | Firmware/model/SN                                                                                                         |
| SYSLOGLVL                       | 0 off; 1–6 verbosity                                                                                                      |
| ECHO                            | 0/1 temporary command echo                                                                                                |
| BOOT                            | Enter boot upgrade mode; use only documented DFU workflow                                                                 |
| RESTART                         | Reboot                                                                                                                    |
| FACTORY                         | Factory reset, destructive, approximate 60 s; don't power off                                                             |
| SYSTIME                         | UNIX seconds                                                                                                              |
| DATETIME                        | Server-synchronized time (MAC/server support required)                                                                    |
| WAKEUPBYTE                      | Configurable wake byte (check exact hex format)                                                                           |

The manual groups data rates by EU433/RU864/EU868/AS923 (DR0–5 SF12–7 at 125 kHz, DR6 SF7/250 kHz, DR7 FSK), CN470/KR920 (DR0–5 SF12–7/125 kHz), US915 (DR0–3 SF10–7/125 kHz and DR4 SF8/500 kHz), AU915 (DR0–5 SF12–7/125 kHz and DR6 SF8/500 kHz), and IN865 (DR0–5 SF12–7/125 kHz). US/AU downlink DR8–13 use 500 kHz; consult the [exact regional tables](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/#appendix-i-data-rate-of-each-region) for valid rates and reserved identifiers. DR0 means different parameters in some regions. Transmit power permitted by the AT command depends on region, hardware and antenna gain. Change ADR, rate and power only within the network plan and legal limits.

#### AT errors and events

| Code    | Meaning / first action                                 |
| ------- | ------------------------------------------------------ |
| ERROR 1 | Unsupported operation; verify firmware and exact model |
| ERROR 2 | Invalid syntax/line ending                             |
| ERROR 3 | Storage write failure; save settings and investigate   |
| ERROR 4 | System busy; wait and retry once                       |
| ERROR 5 | Parameter format or argument count                     |
| ERROR 6 | Insufficient resources; inspect task capacity          |
| ERROR 7 | Parameter outside allowed range                        |

Events: 0 STARTUP; 1 JOIN\_NETWORK; 2 LEAVE\_NETWORK; 5 SYSTEM\_WAKEUP; 6 RESTART. The manufacturer describes rejoin after eight unanswered confirmed uplinks for OTAA; don't continuously send confirmed packets for troubleshooting. Class A can sleep between tasks; console input can wake it. The manual describes AT+SLEEP to return to low power. Reduce log output and test behavior in your actual RF environment.

### Firmware upgrade, recovery and downloads

The official [firmware upgrade guide](https://docs.rakwireless.com/product-categories/wisnode/rak7431/firmware-upgrade-guide/) and [firmware catalog](https://docs.rakwireless.com/firmware/) identify RAK7431 v1.1.0069 at review.

1. Save device identity, regional variant, configuration and poll list. Confirm correct model and radio band. Use stable power, a data-capable Micro USB cable and RAK DFU Tool. Close other terminals.
2. Download and extract the [RAK7431 firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK7431/Firmware/RAK7431_Latest_Firmware.zip). Select correct image: HB (US915, AS923, AU915, KR920), MB (EU868, IN865, RU864), LB (EU433, CN470). Do not cross-flash other hardware or another device's image. The guide introduction incorrectly references another model; the download/model-specific procedure is for RAK7431.
3. Obtain RAK DFU Tool from [RAK download center](https://downloads.rakwireless.com/), verify host OS and choose correct COM port. On Windows inspect Device Manager; Linux/macOS use OS USB enumeration. ![Windows serial COM port identification](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/firmware-upgrade-guide/2.com-port-check.png?fm=webp)

_RAKwireless — Windows serial COM port identification._ 4. Launch DFU tool, choose verified image/port, press Upgrade and wait until completion. Do not disconnect USB or power during write. ![RAK DFU upgrade tool](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7431/firmware-upgrade-guide/3.rak-dfu-tool.png?fm=webp)

_RAKwireless — RAK DFU upgrade tool._ 5. Restart, read AT+VERSION and AT+SYSINFO, verify region/class/keys and poll tasks. Restore configuration if reset, repeat OTAA join and known single read, then check MQTT data. If flashing fails, record exact error and consult manufacturer; do not randomly try alternate band files.

| Resource                        | Link                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Serial tool                     | [RAK Serial Port Tool ZIP](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip)                  |
| Firmware                        | [RAK7431 latest package](https://downloads.rakwireless.com/LoRa/RAK7431/Firmware/RAK7431_Latest_Firmware.zip)             |
| DFU tool                        | [RAK download center](https://downloads.rakwireless.com/)                                                                 |
| Offline official manual         | [Product overview / chapter download selector](https://docs.rakwireless.com/product-categories/wisnode/rak7431/overview/) |
| Full serial and protocol manual | [AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/)                   |
| MQTT client                     | [MQTT.fx website](https://mqttfx.jensd.de/)                                                                               |

Firmware binaries are manufacturer links; confirm release and file integrity before deploying. No flashing was performed for this guide.

### Troubleshooting and FAQs

| Problem                        | Diagnostic action                                                                                        |
| ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Red LED off on DC              | Red indicator is USB power only; verify DC voltage and green activity                                    |
| USB not recognized             | Data cable, host permissions, device manager, port not locked by other software                          |
| AT command gets no answer      | 115200 console, 8N1, CR+LF, correct port, wake from sleep                                                |
| Slave not responding           | Power, A/B polarity and reference, address, baud, framing, termination, CRC and function                 |
| One slave works, multiple fail | Unique addresses, no duplicate masters, bus topology, termination, timeout, sufficient polling cycle     |
| Sensor replies but no uplink   | Check join event, DTUMODE, polling state, RF plan, LoRa Tx and LNS logs                                  |
| Uplink raw values wrong        | Hex/Base64 distinction, response vs request, framed/transparent, CRC, register map, signedness and scale |
| Remote config not applied      | Correct topic/EUI, port 129, hex, sequence, length, class receive windows, check reply success           |
| Remote response shows failure  | Decode status bit and error body; reconcile task ID and capacity                                         |
| Long downlink delay            | Class A timing, LNS queue and downlink limits; don't expect immediate control                            |
| Range poor                     | Correct regional antenna, installation loss, RF blockage, interference, EIRP                             |
| After upgrade cannot join      | Correct HB/MB/LB, version, credentials, region, gateway plan, restore settings                           |
| Factory reset stalls           | Stable power, wait documented time; don't cycle during storage initialization                            |

**Can this read a 4–20 mA sensor directly?** No; it reads RS485 serial data. Use [RAK7432](rak-rak7432-wisnode-bridge-to-lorawan.md) for current-loop analog inputs and the RAK7434 for 0–5 V.

**Does the RS485-to-LoRaWAN converter support Modbus TCP?** The device interface is RS485. Make protocol conversion in a backend application if needed; don't attach an Ethernet cable to serial screw terminals.

**How many sensors and polling instructions?** Up to 16 addressed field devices and 32 stored requests. Actual capacity depends on bus response time, payload and airtime.

**Why does a radio ACK not confirm a relay changed?** A LoRaWAN acknowledgment is different from Modbus reply and physical equipment state. Use readback and fail-safe local control.

**What is a successful commissioning result?** USB command readback; one known slave responds on bus; decoded LNS value matches a known instrument reading; remote query returns matching sequence/status; after restart schedules continue; record firmware, region, frame and timestamps. Then expand to other nodes.

### Official source coverage and references

| Official chapter                                                                                                                        | Included here                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Overview](https://docs.rakwireless.com/product-categories/wisnode/rak7431/overview/)                                                   | Architecture, usage, modes, limits                                               |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7431/datasheet/)                                                 | Specifications, port figures, wiring, installation, firmware                     |
| [Quick start](https://docs.rakwireless.com/product-categories/wisnode/rak7431/quickstart/)                                              | Built-in LNS, TTN, historical Helium, local USB and radio configuration          |
| [Data transmission and polling](https://docs.rakwireless.com/product-categories/wisnode/rak7431/rs485-data-transmission-and-polling/)   | Modbus examples, scheduled requests, both transmission modes and data validation |
| [MQTT remote configuration](https://docs.rakwireless.com/product-categories/wisnode/rak7431/mqtt-integration-and-remote-configuration/) | Topics, broker profiles, FPort, message structures, read/write/reset examples    |
| [AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7431/at-command-manual/)                                 | All command groups, regional RF appendix, FPorts, events and DTU protocol        |
| [Firmware upgrade](https://docs.rakwireless.com/product-categories/wisnode/rak7431/firmware-upgrade-guide/)                             | DFU, correct band-specific files, recovery                                       |
| [Manufacturer product](https://store.rakwireless.com/products/lorawan-rs485-modbus-bridge-rak7431)                                      | Product options                                                                  |

Related: [RAKwireless engineering hub](./), [RAK7432 current-loop bridge](rak-rak7432-wisnode-bridge-to-lorawan.md), [RAK7393 gateway](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md).

**Validation:** Documentation and manufacturer-linked figures reviewed 23 December 2026. Wiring and frame examples are model-specific; synthetic decoder example is illustrative and not a claim of a physical test. Live bus, RF transmission, MQTT remote writes and firmware upgrade were not exercised in this authoring session. Check current operating firmware, sensor register mapping, regional limits and site safety before production use.
