---
keywords:
  - RAK7432
  - RAK7432 4–20 mA LoRaWAN bridge
  - RAK7432 wiring
  - RAK7432 pinout
  - RAK7432 AT commands
  - RAK7432 AINVALUERANGE
  - RAK7432 payload decoder
  - 4–20 mA LoRaWAN sensor calibration
description: >-
  RAK7432 WisNode Bridge Analog 4–20 mA to LoRaWAN: two-channel wiring, 12–24 V
  supply, OTAA, AT commands, scaling, signed payload decoding and sensor tests.
---

# RAK7432 WisNode Bridge Analog: 4–20 mA to LoRaWAN

{% hint style="info" %}
**Exact product:** [**RAK7432 WisNode Bridge Analog — 4–20 mA current-loop to LoRaWAN**](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434). Select RAK7432 (4–20 mA) and the correct region; RAK7434 is the physically related but different 0–5 V model. A matching active OpenELAB.io product SKU could not be verified; confirm the exact manufacturer variant when ordering. This page applies to RAK7432 only.
{% endhint %}

### Overview

The RAK7432 is an industrial analog-input LoRaWAN end device designed to transmit measurements from two 4–20 mA current-output sensors over a LoRaWAN network. The bridge samples the loops through an analog-to-digital conversion circuit, can convert electrical readings to application-specific engineering units, and reports the values to a LoRaWAN network server via a compatible gateway. It can run periodically with a low-power sensor duty cycle and configurable sensor warm-up.

![WisNode Bridge Analog RAK7432 and RAK7434 product family](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7432-rak7434.png?fm=webp)

_RAKwireless — WisNode Bridge Analog RAK7432 and RAK7434 product family._

This is a **two-channel analog current receiver**, not a voltage-input RAK7434, an RS485 Modbus converter, or an analog output controller. It does not create a LoRaWAN radio link without a gateway and network server. The field sensor continues to need a properly designed current loop, including supply voltage and compliance budget.

| Need                                                     | Choose                                                                                          |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 4–20 mA pressure, flow, temperature or level transmitter | RAK7432                                                                                         |
| 0–5 V analog voltage sensor                              | RAK7434                                                                                         |
| RS485 / Modbus RTU sensor                                | [RAK7431 WisNode Bridge Serial](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md)    |
| Field LoRaWAN coverage and local/remote LNS              | Compatible gateway, e.g. [RAK7289V2](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) |

### Application scenarios and architecture

The RAK7432 suits industrial monitoring where analog transmitters already exist: tank/pipe pressure, reservoir level, moisture or process temperature via an industrial transmitter, energy equipment status, and remote data acquisition. Choose a channel range matching the actual sensor. For raw thermocouples, RTDs and transducers that do not produce current-loop output, use an appropriate transmitter rather than directly connecting them.

![RAK7432 current-loop and RAK7431 serial network architecture](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7432-datasheet/1.network-structure.png?fm=webp)

_RAKwireless — RAK7432 current-loop and RAK7431 serial network architecture._

The signal path is current loop → AIN1/AIN2 → ADC and scaling → LoRaWAN uplink → gateway → LNS → decoded telemetry application. A server can query or manage compatible functions remotely as described by the manufacturer. Time of sample and time of reception can differ because of radio scheduling/network latency. This link is appropriate for monitoring, not emergency shutdown, deterministic machine control or certified safety functions.

#### Understanding 4–20 mA current loops

A transmitter represents its measurement as a current. For a 0–10 bar sensor, 4 mA represents its lower-range value and 20 mA represents its upper-range value. At 12 mA (halfway), the ideal reading is 5 bar. The 4 mA live-zero allows some separation between a valid zero-process reading and an open circuit, though alarm thresholds are transmitter-specific. Do not assume all transmitters implement the same fault signaling.

The receiver must be inserted in the proper current path; current-mode and voltage-mode wiring are not interchangeable. A two-wire loop-powered transmitter draws power from the loop; a three/four-wire active transmitter may have a separate supply and current output. Evaluate transmitter voltage compliance: at maximum sensor current, the voltage available must cover the transmitter's minimum operating voltage, receiver burden, cable drop and any barriers. Manufacturer documentation does not specify a guaranteed receiver burden in the reviewed datasheet. Measure only with appropriate test equipment and obtain the exact hardware electrical specification if the voltage margin is tight.

### Technical specifications

The values below prioritize the exact-model [RAK7432 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7432-datasheet/) over the shared store marketing copy.

| Parameter                    | Value or note                                                                                                         |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Analog input                 | Two 4–20 mA input channels (AIN1/AIN2)                                                                                |
| Electrical measurement range | 0–24 mA listed in datasheet; nominal 4–20 mA scaling                                                                  |
| Acquisition specification    | 0.01 mA reported acquisition accuracy, stated error range 0.1%                                                        |
| ADC report format            | Scaled signed 16-bit value × 100, big-endian; type-ID discrepancy discussed below                                     |
| LoRaWAN MAC                  | 1.0.3                                                                                                                 |
| Activation modes             | OTAA/ABP                                                                                                              |
| Class                        | A, B, C; verify actual LNS and firmware support                                                                       |
| RF bands                     | RU864, IN865, EU868, US915, AU915, KR920, KR923 listed; commands also have other region options depending on hardware |
| Max TX power                 | 20 dBm listed, subject to regional limits                                                                             |
| LoRa antenna                 | RP-SMA female external omnidirectional per datasheet; visually verify before selecting mating connector               |
| DC supply                    | Model datasheet says 12–24 V DC                                                                                       |
| USB                          | Micro USB 5 V / 500 mA, configuration/power for bridge only                                                           |
| Rated device power           | Max 1 W                                                                                                               |
| Sensor supply VOUT           | Exact-model datasheet lists 12 V DC; shared quick start instead states follows VIN                                    |
| Interface immunity           | 18 kV HBM, 13 kV IEC61000-4-2 contact, 4 kV IEC61000-4-4 EFT                                                          |
| Enclosure                    | Metal, IP31                                                                                                           |
| Dimensions                   | 93.6 × 100.3 × 24 mm                                                                                                  |
| Working/storage temp.        | −30 to +65 °C / −40 to +85 °C                                                                                         |
| Wall / DIN / magnetic        | Magnetic fittings optional                                                                                            |
| Indicators                   | Red USB power indicator, green operation/data                                                                         |
| Reporting interval           | 5–43200 s per command manual, default 600 s                                                                           |
| Start-up sensor warm-up      | Default 1000 ms in command manual                                                                                     |
| Low power                    | Switches analog circuitry and output off between acquisitions when enabled                                            |

A published 0.01 mA acquisition figure does not mean the complete sensor system is accurate to 0.01 mA; transmitter error, scaling, noise, drift, calibration, loop wiring and reporting resolution all contribute. Manufacturer describes line-of-sight range above 15 km under favorable conditions; do not treat it as a guaranteed factory/indoor range. Verify ingress protection: IP31 does not imply exposure to rain or hose washdown. Use a rated cabinet where needed.

{% hint style="warning" %}
**Important manufacturer inconsistency:** The RAK7432 model datasheet and quick start both specify 12–24 V input; the shared store page lists 8–48 V. For VOUT, the datasheet lists regulated or nominal 12 V DC but shared quick start says VOUT equals VIN. Use the stricter 12–24 V input specification. Do not assume output follows VIN or is always 12 V. Before connecting any sensor, obtain revision-specific confirmation of VOUT output voltage/current and measure the actual output under appropriate test conditions (respect low-power timing), or use a separately powered loop. Never use the 48 V figure as authorization to power RAK7432 at 48 V.
{% endhint %}

#### Package contents and selection

The [manufacturer store](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434) describes a bridge, 24 V/300 mA adapter, LoRa antenna, Micro USB cable and mounting kit. Confirm package, antenna, regional band and power adapter in the delivered shipment; exact regional SKU, inventory and accessories can vary. For magnetic mounting request the optional kit. Select genuine 4–20 mA model; identical enclosure appearance does not prove the analog type.

### Hardware, connectors and sensor wiring

![RAK7432 bottom terminal panel and USB interface](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7432-datasheet/2.bottom-panel.png?fm=webp)

_RAKwireless — RAK7432 bottom terminal panel and USB interface._ ![RAK7432 and RAK7434 interface definition; use 4–20 mA wiring for RAK7432](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/3.rak7432-rak7434-interface-pin-definition.png?fm=webp)

_RAKwireless — RAK7432 and RAK7434 interface definition; use 4–20 mA wiring for RAK7432._

| Label     | Meaning                                                                           |
| --------- | --------------------------------------------------------------------------------- |
| VIN       | DC positive, 12–24 V per dedicated datasheet                                      |
| GND       | Supply negative / signal return as depicted by hardware diagram                   |
| AIN1      | Channel 1 current-loop measurement                                                |
| AIN2      | Channel 2 current-loop measurement                                                |
| VOUT      | Optional sensor supply when using external DC; verify exact revision electrically |
| Micro USB | 5 V bridge power and USB serial configuration                                     |
| Reset     | Short press reboots system                                                        |
| Red LED   | Indicates USB power, not necessarily DC supply                                    |
| Green LED | Operation and data activity                                                       |

Do not rely on a generic table alone for terminal order; see the manufacturer illustrations. AIN1/AIN2 are input channels, not an output supply. The Micro USB interface cannot power external sensors through VOUT. Wire field devices when de-energized; do not apply voltage directly to a current input in a way that bypasses the specified loop. Do not infer isolation between channels or guaranteed permissible common-mode voltage from the datasheet's immunity numbers. For ground differences, hazardous areas, long exterior cable runs or intrinsic safety requirements, use a qualified system design.

![WisNode Bridge Analog connected sensor and external supply example](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/2.rak7432-rak7434-bridge-with-connected-sensor-and-power-supply.png?fm=webp)

_RAKwireless — WisNode Bridge Analog connected sensor and external supply example._

#### Two-wire, loop-powered transmitter

For a two-wire sensor, the supply, transmitter and receiver input share the loop. Conceptual topology for an externally powered loop (not a replacement for the official terminal drawing):

```
Suitable loop supply (+)
  -> transmitter (+)
  -> transmitter (-) current output
  -> RAK7432 AIN1
  -> specified RAK7432 signal return/GND
  -> loop supply (-)
```

1. Obtain the sensor datasheet: rated supply, polarity, 4–20 mA output, maximum loop load, wiring and fault current definition.
2. Confirm the bridge revision's terminal roles and ground relationship from the diagram. Use a common-reference loop only if the sensor and receiver permit it. Power the RAK7432 from 12–24 V DC or USB as supported, independently of the loop when necessary.
3. Assemble power-off. Use a suitable current-limited supply, respect transmitter range and check loop compliance before applying power.
4. Check the actual loop current using a properly connected mA instrument **in series** or a suitable loop calibrator; do not short terminals with a meter in current mode. Use a protected reference/calibrator in bench testing rather than deliberately overdriving the input.
5. Verify bridge reading on channel 1. Repeat channel 2 only after one channel has been characterized.

With a separately powered current loop, don't also attach VOUT to it unless the exact wiring design requires it and both sources are compatible. Never directly connect two uncoordinated power supplies together.

#### Three-wire / four-wire active transmitter

Supply the transmitter as its manufacturer specifies; connect current output to AIN1 or AIN2 and return to the specified receiver reference (checking active/passive output type). Some current outputs are sourcing, others sinking; use matching loop topology. A current source feeding a receiver may not need VOUT. Do not join floating or isolated signal circuits without assessing common-mode voltage. Where the signal reference is uncertain, ask the sensor manufacturer or use a suitable isolated loop interface.

For long runs, use appropriate twisted/shielded cable and surge protection, keep distance from high-noise motor cables, and follow local shielding/bonding practices. Keep analog and RF cable routing separated. Document wire colors and terminal labels, not just equipment positions.

#### Installation

![RAK7432 wall, DIN rail and optional magnetic mounting](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7432-datasheet/3.mounting-options.png?fm=webp)

_RAKwireless — RAK7432 wall, DIN rail and optional magnetic mounting._

Mount rigidly and allow gland/strain relief and antenna clearance. Wall and DIN mounting are standard; magnetic mount requires accessories. Use a dry, rated enclosure suitable for humidity and dust; select an appropriate external RF feedthrough if the enclosure attenuates the antenna. Do not install in explosive atmospheres without verified approvals. Keep sensor terminals accessible for loop calibration and label each channel with its units and full-scale range.

### Software, AT console and pre-commissioning

Prepare exact bridge, appropriate antenna, a compatible 4–20 mA sensor or calibrator, power supply, gateway in coverage, Micro USB data cable and PC. Download the [RAK Serial Port Tool](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip) (manufacturer-linked via quick start). On a compatible host you can also use a serial terminal.

![RAK Serial Tool port selection for analog bridge](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/15.rak-serial-tool.png?fm=webp)

_RAKwireless — RAK Serial Tool port selection for analog bridge._

Connect device by USB; select enumerated COM port. The official [AT manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/) specifies 115200, 8 data bits, 1 stop bit, no parity. Use CR+LF endings. Commands are case-insensitive but follow uppercase examples. Read by entering just the command (e.g. AT+REGION); write via =value; =? tests supported operation. Expect payload/value then OK or OK; ERROR code indicates failure. Send one command at a time and wait for response.

A useful commissioning baseline:

```
AT+SYSINFO
AT+VERSION
AT+DEVEUI
AT+REGION
AT+JOINMODE
AT+CLASS
AT+AINPERIOD
AT+AINVALUERANGE
AT+AINLPMODE
AT+AINWARMUP
AT+AINREAD
```

The published AT+AINREAD read format doesn't clearly show the channel selector despite documenting channel IDs 1/2; issue the documented bare command, observe returned fields, and verify firmware-specific channel read syntax with RAK if needed. Do not invent a write parameter. Record firmware, model and SN, actual channel values and supply. Do not share AppKey/session keys or screenshots containing them.

### Getting started: connect to a LoRaWAN network

#### Choose the band and class

Confirm bridge hardware band, gateway region and physical antenna. Choose a frequency plan according to your installation country and local requirements; EU868 in the examples is not suitable everywhere. The shared command manual lists regions EU433, CN470, CN470ALI, RU864, IN865, EU868, US915, AU915, KR920, AS923; only use hardware-supported settings. US915/AU915 have multiple channels/sub-bands and require correct server/gateway channel plan.

OTAA uses an 8-byte DevEUI (unique per device), 8-byte AppEUI or JoinEUI, and 16-byte AppKey. ABP uses DevAddr (4 bytes), NwkSKey and AppSKey (16 bytes). Prefer OTAA and unique keys. Class A opens receive windows after uplinks, typically appropriate for periodic low-power sensing. Class B adds synchronized slots if server supports beacons; Class C generally keeps receive active, consuming more energy, suited to powered applications needing lower downlink delay. Do not assume a low-power sensor mode automatically changes LoRaWAN class.

#### Option A — RAK WisGate built-in network server

1. Power and access the Web UI of a compatible [RAK7268CV2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) or [RAK7289V2](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) gateway. Check gateway frequency plan. In LoRa select Built-in network server. ![WisGate LoRa work-mode configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/5.lora-page.png?fm=webp)

_RAKwireless — WisGate LoRa work-mode configuration._ 2. On Applications, add an application with name, description, application type and key policy. Unified key/Auto Add Device use one key and matching EUI; separate keys per device are normally preferable. RAK's example selects CayenneLPP and Only forward data object. Because the manufacturer's analog type definition is internally inconsistent, inspect raw payload before trusting any CayenneLPP automatic decode. ![WisGate applications view](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/6.application-page.png?fm=webp)

_RAKwireless — WisGate applications view._ ![Unified key configuration option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/7.unified-application-key.png?fm=webp)

_RAKwireless — Unified key configuration option._ ![Adding a WisGate application](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/9.adding-application.png?fm=webp)

_RAKwireless — Adding a WisGate application._ 3. Save. Add end device in End devices using OTAA, end-device identity/name, class and matching MAC (1.0.3); use default frame counter width unless network administrator requires otherwise. Enter exact DevEUI into device list and confirm. If using ABP, enter appropriate DevAddr and session keys as required by server. ![Adding analog bridge as a LoRaWAN end device](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/13.adding-end-device.png?fm=webp)

_RAKwireless — Adding analog bridge as a LoRaWAN end device._ 4. Open USB serial tool (115200) and import registered OTAA data. The following example uses Class C to match the manufacturer demonstration and EU868. Replace all placeholders with your actual hex values (without brackets).

```
AT+DEVEUI=<DEV_EUI_16_HEX>
AT+APPEUI=<JOIN_EUI_16_HEX>
AT+APPKEY=<APP_KEY_32_HEX>
AT+REGION=EU868
AT+CLASS=C
AT+JOINMODE=OTAA
AT+RESTART
```

![RAK7432/RAK7434 OTAA serial configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/16.configuring-the-rak7432-rak7434.png?fm=webp)

_RAKwireless — RAK7432/RAK7434 OTAA serial configuration._ ![Successful LoRaWAN join event](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/17.rak7432-rak7434-successful-join.png?fm=webp)

_RAKwireless — Successful LoRaWAN join event._

A successful OTAA activation reports EVENT:1:JOIN\_NETWORK and the gateway shows device activity. If a device is listed but not active, it may never have completed join. After join, observe first periodic analog reading or locally read the channel, then compare decoded application value with measured current.

#### Option B — The Things Stack / TTN

1. Use [The Things Stack Console](https://eu1.cloud.thethings.network/) for your selected cluster. Ensure a gateway registered to that network is online and within range.
2. Create an application. Choose owner, unique lowercase application ID, optional display name and description. ![Creating application in The Things Stack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/20.create-an-application.png?fm=webp)

_RAKwireless — Creating application in The Things Stack._ 3. Select Register end device → Enter device specifics manually. Set region and LoRaWAN 1.0.3, and enter JoinEUI (AppEUI). The manufacturer's EU example uses Europe 863–870 MHz, recommended SF9 for RX2. Confirm the JoinEUI; provisioning fields open. ![Manual frequency plan and OTAA registration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/24.registering-the-device.png?fm=webp)

_RAKwireless — Manual frequency plan and OTAA registration._ 4. Enter physical unit DevEUI, generate or enter unique AppKey from approved provisioning data, and assign device ID. Register the device. Check identifiers against label/AT readback. ![RAK7432/RAK7434 registration fields](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/25.registration-data.png?fm=webp)

_RAKwireless — RAK7432/RAK7434 registration fields._ ![Registered device overview](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/26.registered-device.png?fm=webp)

_RAKwireless — Registered device overview._ 5. Program matching values using the serial commands from Option A, but select Class A for initial periodic sensing if appropriate. Restart once; monitor the serial JOIN\_NETWORK event and the Console live event feed. ![OTAA parameter location in The Things Stack](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/27.otaa-device-parameters.png?fm=webp)

_RAKwireless — OTAA parameter location in The Things Stack._ ![Serial confirmation after joining](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/30.joining-the-network-configuration.png?fm=webp)

_RAKwireless — Serial confirmation after joining._ ![The Things Stack live data feed showing uplink](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/31.receiving-data-in-the-live-data-feed.png?fm=webp)

_RAKwireless — The Things Stack live data feed showing uplink._

For ABP, provision an ABP device on the server, set AT+DEVADDR, AT+NWKSKEY, AT+APPSKEY (matching exact key formats) and AT+JOINMODE=ABP, then restart. ABP does not send OTAA join requests; verify authenticated application uplinks and frame counter behavior. If initial bring-up works but subsequent uplinks are rejected, investigate counter/session resets rather than disabling protection.

### Configure analog channels and reporting

The [official AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/) defines five acquisition commands. Start with raw current conversion and continuously powered sensor while calibrating; enable low-power duty cycling only after establishing an accurate reference.

| Command          | Parameter       | Effect / limits                                                                         |
| ---------------- | --------------- | --------------------------------------------------------------------------------------- |
| AT+AINPERIOD     | seconds         | 5–43200 seconds; default 600                                                            |
| AT+AINVALUERANGE | channel:min:max | Channel 1/2; endpoints −300…300; factory current result 4…20                            |
| AT+AINLPMODE     | 0/1             | 0 keeps low-power disabled; 1 gates sensor output/acquisition circuitry between samples |
| AT+AINWARMUP     | ms              | Time to let sensor stabilize in low-power mode; default 1000 ms                         |
| AT+AINREAD       | Read            | Present analog input data; consult firmware-specific response                           |

Example commissioning settings for raw current:

```
AT+AINLPMODE=0
AT+AINVALUERANGE=1:4:20
AT+AINVALUERANGE=2:4:20
AT+AINPERIOD=100
AT+AINVALUERANGE
AT+AINPERIOD
AT+AINREAD
```

![AINPERIOD configuration example](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/32.ainperiod-command-execution.png?fm=webp)

_RAKwireless — AINPERIOD configuration example._ ![AINVALUERANGE mapping example from manufacturer](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/33.ainvaluerange-command-execution.png?fm=webp)

_RAKwireless — AINVALUERANGE mapping example from manufacturer._ ![AINLPMODE enable example from manufacturer](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/34.ainlpmode-command-execution.png?fm=webp)

_RAKwireless — AINLPMODE enable example from manufacturer._

A shorter reporting interval reduces latency but increases RF airtime, battery load and backend messages. A 100-second value is a commissioning example, not universal optimum. Once verified, choose reporting consistent with actual process dynamics, duty-cycle/airtime limits and network policy. Do not assume the 5-second minimum is advisable for all LoRaWAN networks.

#### Linear range scaling

A nominal current of 4–20 mA maps linearly to sensor's configured physical range:

Physical value = min + (I\_mA − 4) × (max − min) / 16.

Example AIN1 pressure, 0–10 bar: AT+AINVALUERANGE=1:0:10. Example AIN2 temperature transmitter, −50…+150 °C: AT+AINVALUERANGE=2:-50:150. A 12 mA input yields 5 bar or 50 °C respectively, if the sensor is linear and those ranges are true. The manufacturer quick start illustrates AT+AINVALUERANGE=1:-150:150; that is a generic mapping example, not a specific sensor rating.

| Input | Raw current | Pressure 0–10 bar | Temperature −50…150 °C |
| ----- | ----------- | ----------------- | ---------------------- |
| 4 mA  | 4.00        | 0.00              | −50.00                 |
| 8 mA  | 8.00        | 2.50              | 0.00                   |
| 12 mA | 12.00       | 5.00              | 50.00                  |
| 16 mA | 16.00       | 7.50              | 100.00                 |
| 20 mA | 20.00       | 10.00             | 150.00                 |

These values are ideal calculated expectations, not measurements. The configured endpoints must stay within the command's −300…300 limit. For a sensor range exceeding that span, consider transmitting raw mA and applying engineering scaling on your server. Avoid double scaling: if bridge already maps to pressure, do not apply mA-to-pressure calculation again.

#### Calibration and commissioning procedure with a loop calibrator

1. With power off, disconnect process transmitter and connect a calibrated 4–20 mA simulator suitable for use with the bridge receiver. Ensure the calibrator is set to the correct sourcing/simulation mode and no competing supply is connected.
2. Power the bridge and use raw mapping 4:20, low power disabled. Test channel 1 at 4, 8, 12, 16, 20 mA. Wait for stabilization and record actual reference and bridge raw readings.
3. Repeat channel 2. Confirm the intended channel label, check independence of channels, and watch for reference changes caused by connecting second sensor.
4. Compare bridge data via AT+AINREAD and received LoRaWAN bytes. Calculate deviation and compare against the project tolerance, accounting for calibrator and transmitter specs. Do not adjust mapping to conceal noise, a wiring issue or faulty calibration.
5. Once validated, restore sensor, configure engineering units and repeat at known process values. Keep raw mA alongside engineering values if your data path supports it.
6. Carefully test a disconnected sensor or defined transmitter fault state as appropriate to the design, without injecting out-of-spec current. Determine how firmware reports values outside the nominal range; never assume whether it clamps, extrapolates or flags a fault without testing. The published 0–24 mA interface span is distinct from normal 4–20 mA operation.

Example recording sheet:

| Channel | Reference mA                  | Local read | Received value | Error      | Pass criteria     |
| ------- | ----------------------------- | ---------- | -------------- | ---------- | ----------------- |
| 1       | 4, 8, 12, 16, 20 individually | record     | record         | calculated | project tolerance |
| 2       | 4, 8, 12, 16, 20 individually | record     | record         | calculated | project tolerance |

#### Low-power mode and sensor warm-up

When AT+AINLPMODE=1, the bridge can shut down the analog input and its sensor power output between acquisitions. At a scheduled wakeup it powers the circuit, waits AINWARMUP, acquires and reports. The sensor must reach a stable output within the warm-up period. Sensors with separate permanent power may behave differently; test output and acquisition timing.

```
AT+AINLPMODE=1
AT+AINWARMUP=5000
AT+AINPERIOD=600
```

5000 milliseconds is an illustrative override for an instrument taking several seconds to settle, not a guaranteed value. Check its datasheet; some transmitters require continuous power or much longer startup. Capture first sample after wake against continuously powered baseline. If each wake yields drifting/missing readings, lengthen warm-up or disable low power. Confirm the period comfortably exceeds warm-up plus acquisition/transmit overhead. Class C may still consume considerable receive current even with sensor gating.

For energy planning, measure actual current at VIN through several cycles, including wake, sensor warm-up, LoRaWAN send/retry and idle. Average current is approximately sum of each state's current × duration divided by cycle time. The manufacturer's MCU sleep figure does not include regulator losses, sensor current, radio receive or external circuitry; do not estimate battery life from that alone.

### LoRaWAN payload decoding and examples

The manufacturer [data format section](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/#lorawan-data-format-definition) describes each channel report as four bytes: channel ID (one byte), analog data type (one byte), signed 16-bit scaled value (two bytes, big-endian). A report for two channels therefore contains eight bytes when both are present in that format.

| Field         | Interpretation                                                                          |
| ------------- | --------------------------------------------------------------------------------------- |
| Channel       | 0x01 = AIN1; 0x02 = AIN2                                                                |
| Type          | Documentation text says 0x02, but official example shows 0x04; confirm on real firmware |
| Value MSB/LSB | Signed two's complement 16-bit count; divide by 100                                     |
| Unit          | Raw mA or configured engineering unit; not encoded as a separate unit field in example  |

The official parsing example is 010401EF02040474. First record 01 04 01 EF gives 495 / 100 = 4.95; second 02 04 04 74 gives 1140 / 100 = 11.40. If raw mapping is enabled these represent mA; if physical scaling was configured the values correspond to your assigned units. The official prose calls the type code 0x02 but the worked example actually uses 0x04. Treat this as a documentation discrepancy, not proof that both codes always mean analog on every firmware. Record your actual raw packets and firmware; use a strict type setting in production.

#### The Things Stack JavaScript uplink formatter

Below is an original defensive reference decoder for the manufacturer-described four-byte records. It defaults to the example's 0x04 type, validates record boundaries, channel ID and duplicate channels, correctly handles negative numbers, and surfaces a mismatch rather than returning a plausible but wrong reading. Test with known calibration data. Change EXPECTED\_TYPE only after verifying the firmware's actual type.

```javascript
function decodeUplink(input) {
  const b = input.bytes;
  const EXPECTED_TYPE = 0x04; // verify against your RAK7432 firmware
  if (b.length === 0 || b.length % 4 !== 0) {
    return { errors: ["Invalid analog record length"] };
  }

  const data = {};
  const seen = {};
  for (let i = 0; i < b.length; i += 4) {
    const ch = b[i];
    const type = b[i + 1];
    if ((ch !== 1 && ch !== 2) || seen[ch]) {
      return { errors: ["Unexpected or duplicate channel " + ch] };
    }
    if (type !== EXPECTED_TYPE) {
      return { errors: ["Unexpected RAK7432 type " + type
        + "; confirm firmware and decoder"] };
    }
    seen[ch] = true;
    let value = (b[i + 2] << 8) | b[i + 3];
    if (value & 0x8000) value -= 0x10000;
    data["ain" + ch] = value / 100;
  }
  return { data };
}
```

In The Things Stack, choose your application or device's Payload formatters → Uplink → Custom JavaScript and use this reference. For ChirpStack, adapt to the installed codec function ABI (often decodeUplink in current versions) and confirm whether your device profile applies the codec to the intended FPort. For the WisGate built-in server, use the payload/representation configuration or an application-side decoder.

| Test hex         | Expected              | Notes                                                                     |
| ---------------- | --------------------- | ------------------------------------------------------------------------- |
| 010401EF02040474 | ain1 4.95, ain2 11.40 | Official example                                                          |
| 010404B0         | ain1 12.00            | Synthetic single record; verify device can actually report single channel |
| 0104FF9C         | ain1 −1.00            | Synthetic signed value for configured negative engineering range          |
| 010401           | Error                 | Truncated                                                                 |
| 030401EF         | Error                 | Invalid channel                                                           |
| 010201EF         | Type mismatch         | Confirm firmware before changing EXPECTED\_TYPE                           |

Do not use an arbitrary hex-to-number conversion that ignores signedness. The type/length/channel tuples may look like a standard CayenneLPP record but the device documentation and example specifically need confirmation. Do not trust an incorrect generic LPP decoder by default. Distinguish raw bytes, hex strings and Base64 encoding from the LNS; decode only once.

#### Application scaling example

If bridge sends raw current mA, calculate physical values in your application:

```python
def current_to_units(current_ma, lower, upper):
    if upper <= lower:
        raise ValueError("Invalid configured engineering range")
    value = lower + (current_ma - 4) * (upper - lower) / 16
    return {
        "value": value,
        "nominal_range": 4 <= current_ma <= 20
    }

print(current_to_units(12.0, 0.0, 10.0))
# Expected: value 5.0, nominal_range True
```

Flag out-of-nominal loops rather than silently clamp/replace with zero. Negative engineering outputs may be correct. Add units, calibration/range version, timestamp, device/channel ID and quality flag to stored records. Check stale data separately; if no new measurement for the site's expected cycle plus margin, mark it stale. Avoid automatically treating a LoRaWAN confirmed message or gateway Last Seen as proof of valid analog reading.

#### Active query and remote management

The datasheet describes remote management and active queries from a server. The shared analog AT manual documents local command settings and uplink structure but does not give the detailed RAK7431 DTU MQTT/FPort configuration protocol for RAK7432. Do **not** send RAK7431's FPort 129 serial instruction messages to the analog bridge. Request the revision-specific remote command/response format from RAK or confirm with the actual supported network server integration before enabling remote writes. Test safe read-only remote queries first and check response at the server; Class A downlinks can be held until the next uplink.

### AT command reference

All groups in the [RAK7432/RAK7434 AT manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/) are summarized here. Local console commands are shared with the 0–5 V unit; acquisition scaling and wiring differ.

| LoRaWAN command                    | Function and valid setting                                                                             |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------ |
| AT+DEVEUI                          | 8-byte identity                                                                                        |
| AT+REGION                          | Region accepted by hardware, match plan                                                                |
| AT+JOINMODE                        | OTAA or ABP                                                                                            |
| AT+PUBLIC                          | 0 private, 1 public                                                                                    |
| AT+CLASS                           | A/B/C                                                                                                  |
| AT+APPEUI, AT+APPKEY               | 8-byte JoinEUI, 16-byte root key                                                                       |
| AT+DEVADDR, AT+APPSKEY, AT+NWKSKEY | 4-byte address, 16-byte session keys                                                                   |
| AT+ADR                             | 0 off/1 on                                                                                             |
| AT+DATARATE                        | DR index 0–7 in manual, use regional valid subset, ADR off                                             |
| AT+CONFIRM                         | 0 unconfirmed/1 confirmed                                                                              |
| AT+RETRY                           | 1–8 confirmed attempts setting                                                                         |
| AT+CHANNEL                         | Read channel map; set startid:endid only CN470/US915/AU915; restart                                    |
| AT+ADDCHANNEL                      | freq:drmin:drmax (Hz) in permitted EU433/RU864/EU868/KR920/AS923; restart                              |
| AT+RMCHANNEL                       | freq:drmin:drmax for regions that allow removal; restart                                               |
| AT+CHANMASK                        | Read-only hex channel mask                                                                             |
| AT+TXPOWER                         | dBm with regional max EIRP minus 2n steps; ADR off; check hardware limit                               |
| AT+PINGNB                          | Class B ping slot count 1,2,4,8,16,32,64,128; restart                                                  |
| AT+LPTP                            | RAK proprietary split-message protocol, 0 off default/1 on; only built-in RAK LNS, not general LoRaWAN |

| Acquisition command | Value                                     |
| ------------------- | ----------------------------------------- |
| AT+AINPERIOD        | 5…43200 s                                 |
| AT+AINVALUERANGE    | channel (1/2):min:max, endpoints −300…300 |
| AT+AINLPMODE        | 0 or 1                                    |
| AT+AINWARMUP        | Warm-up time (ms), default 1000           |
| AT+AINREAD          | Current input read operation              |

| System command | Function                                                |
| -------------- | ------------------------------------------------------- |
| AT+TIMEZONE    | −12…+12 UTC offset                                      |
| AT+VERSION     | Read firmware version                                   |
| AT+SYSLOGLVL   | 0 off / 1…6 level, immediate                            |
| AT+ECHO        | 0/1, temporary echo; disabled after restart             |
| AT+RESTART     | Reboot                                                  |
| AT+FACTORY     | Restore factory settings; \~60 s; don't interrupt power |
| AT+SYSTIME     | UNIX timestamp in seconds                               |
| AT+DATETIME    | LNS-synchronized date/time, MAC/server support required |
| AT+SYSINFO     | Model, serial number, version and vendor                |

Manual also describes AT+SLEEP in the wakeup event guidance. After USB input wakes a low-power module, use documented firmware behavior to restore low power; test wake/sleep before battery deployment.

#### Regional DR reference (from official appendix)

| Region group                  | Normal uplink DRs in manual                                          |
| ----------------------------- | -------------------------------------------------------------------- |
| EU433 / RU864 / EU868 / AS923 | DR0–5 SF12…SF7 /125 kHz; DR6 SF7/250 kHz, DR7 FSK 50 kbps per manual |
| CN470 / KR920                 | DR0–5 SF12…SF7 /125 kHz                                              |
| US915                         | DR0–3 SF10…SF7 /125 kHz; DR4 SF8/500 kHz                             |
| AU915                         | DR0–5 SF12…SF7 /125 kHz; DR6 SF8/500 kHz                             |
| IN865                         | DR0–5 SF12…SF7 /125 kHz; check DR7 and current network spec          |

US915/AU915 also include downlink DR8–13 at 500 kHz per regional table. See [full appendix](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/#appendix-data-rate-of-each-region) for the numerical indicative rates, reserved indexes and detailed bandwidths. Match the network regional specification; do not force unsupported DR settings because a command is accepted.

#### Common errors and status events

| Console result | Meaning                                       |
| -------------- | --------------------------------------------- |
| ERROR 1        | Unsupported command or operation              |
| ERROR 2        | Syntax error; check termination or separators |
| ERROR 3        | Storage failure                               |
| ERROR 4        | System busy                                   |
| ERROR 5        | Wrong number/format of parameters             |
| ERROR 6        | Resource shortage                             |
| ERROR 7        | Value out of permitted range                  |

An event is formatted EVENT:id:message with optional additional fields. Event 0 STARTUP; 1 JOIN\_NETWORK; 2 LEAVE\_NETWORK; 5 SYSTEM\_WAKEUP; 6 RESTART. The manual describes an OTAA rejoin after eight consecutive unanswered confirmed uplinks. A successful join does not establish the sensor is wired correctly. Verify value and timestamp as separate acceptance checks.

### Firmware, maintenance and downloads

The official RAK7432/RAK7434 product documentation provides overview, quick start, shared AT manual and individual datasheets; unlike the RAK7431 documentation, it does not list a model-specific public DFU upgrade chapter in this documentation set. Do not use RAK7431 firmware or assume that an analog variant shares its DFU binary. Record AT+VERSION and AT+SYSINFO and obtain exactly matched RAK7432 firmware and procedure from RAKwireless if an upgrade is required. The current [firmware catalog](https://docs.rakwireless.com/firmware/) should be checked for model-specific updates.

For planned maintenance, save configuration (including channel scaling and timing), keys in secure storage, regional data, decoder version and known calibration results. Export telemetry to retain history. A short physical Reset restarts the device. AT+FACTORY erases settings and can take about 60 seconds; use only after configuration backup and stable power. Following recovery, re-provision, join, test both channels and verify expected units before reconnecting to production. Do not claim a factory reset is an upgrade.

| Download / source                                                                                                        | Purpose                                                    |
| ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| [RAK Serial Port Tool v1.2.1 ZIP](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip)          | USB configuration                                          |
| [RAK7432 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7432-datasheet/)          | Model-specific electrical/mechanical information           |
| [RAK7432/7434 official overview](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/overview/)      | Documentation download selector, supported model family    |
| [RAK7432/7434 quick-start](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/quickstart/)          | All procedure screenshots, built-in LNS and TTS            |
| [RAK7432/7434 AT reference](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/)  | Full command examples, data format and DR tables           |
| [RAK7434 separate datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7434-datasheet/) | For distinguishing 0–5 V model, not RAK7432 specifications |
| [RAK Downloads](https://downloads.rakwireless.com/)                                                                      | Official tools and files                                   |
| [Manufacturer product page](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434)                       | Selection and included items                               |

The official source asset and download targets were reviewed; ZIP binary contents and live flashing were not tested.

### Troubleshooting and FAQs

| Symptom                                | Checks in order                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| No power / red LED off                 | Red LED is USB-specific; check VIN polarity and 12–24 V at terminals, supply current, green activity                |
| No COM port                            | Micro USB data cable, host USB enumeration/permissions, other tools occupying serial port                           |
| Commands fail                          | 115200 8N1, CR+LF, model/firmware, syntax and error code                                                            |
| RAK7432 reads zero at a powered sensor | Open loop or wrong polarity, active/passive wiring, supply/compliance, current input not voltage, channel selection |
| External sensor not powered            | USB cannot power VOUT; check DC mode, low-power timing, actual output voltage/current for revision                  |
| Reading drifts after wake              | Sensor startup longer than AINWARMUP; check power stability, test continuous power, adjust warm-up                  |
| Exactly wrong scale                    | Compare raw mA and AINVALUERANGE, sensor physical range; avoid double scaling                                       |
| Negative value appears huge            | Interpret as signed 16-bit two's complement; divide by 100                                                          |
| AIN1 or AIN2 absent                    | Check raw bytes, channel ID, sensor wiring and data length, don't substitute zero                                   |
| Payload decoder error type 02 or 04    | Source discrepancy; confirm real packets and firmware, adjust strict expected type only after test                  |
| Joined but no telemetry                | Reporting period, low-power state, sensor acquisition, LNS uplink event, decoder conditions, timing                 |
| No join                                | Physical band/antenna, channel plan/subband, server identity, OTAA keys, gateway connectivity                       |
| Server rejects after restart           | Session/counter/nonce state; rejoin with proper provisioning                                                        |
| Faults after upgrade/reset             | Wrong firmware/revision or lost configuration; restore exact model settings and prove both channels                 |
| Poor RF coverage                       | Site survey, matching antenna, install height and placement, interference, legal TX power                           |
| Power drains too fast                  | Actual complete system current, two sensors, class C, wake duration, reporting and confirmed retries                |

**Can a 0–5 V or 0–10 V sensor be wired directly to RAK7432?** No. Use the appropriate input model or a compatible signal-conditioning transmitter. RAK7434 supports 0–5 V, not automatically 0–10 V.

**Can I power a sensor from USB?** Not via VOUT on these devices. USB powers/configures the bridge. Use an external compliant DC source and properly designed current loop.

**What voltage is VOUT?** The sources conflict (12 V vs VIN). Confirm hardware revision and current capability with RAKwireless or use an independent loop supply. Do not assume the shared family specification over the exact datasheet.

**What if a nominal 4–20 mA sensor has a range larger than 300?** Use raw current mapping and calculate engineering units on the application server. Command scaling endpoints are limited to −300…300.

**How many analog sensors can be connected?** Two current channels as listed in the model datasheet. Check shared supply capacity, signal returns and loop compliance; test both simultaneously.

**Do I need an MQTT broker?** Not for radio joining. An LNS is required; an MQTT broker may be an application integration to transport the data from LNS to downstream dashboards.

**What is the expected first working result?** The bridge joins, channel 1 and 2 independently report known values, LNS raw bytes match the documented structure, strict decoder returns correctly signed/scaled data, and operating mode, interval and warm-up survive a restart. Prove accuracy with calibrated input rather than relying merely on a green LED or join event.

### Official source coverage and references

| Manufacturer documentation                                                                                      | Integrated coverage                                                                                        |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [RAK7432/RAK7434 overview](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/overview/)   | Product purpose, channels, LoRaWAN and network architecture                                                |
| [RAK7432 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7432-datasheet/) | Model-specific specification, power and measured input range, terminals, mounting                          |
| [Shared quick-start guide](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/quickstart/) | Sensor connections, settings, built-in LNS, TTN OTAA, acquisition period/range/low power, official figures |
| [Shared AT manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/)  | Local command groups, acquisition, errors, status events, regional DR tables, signed message format        |
| [RAK7434 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7434-datasheet/) | Related but distinct 0–5 V model selection                                                                 |
| [Manufacturer store](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434)                     | Model selection, package contents and highlighted source discrepancy                                       |

Related pages: [RAKwireless hub](./), [RAK7431 RS485 bridge](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md), [RAK7393 gateway](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md).

**Validation:** Engineering review of official documentation as of 23 December 2026. Key wiring, mounting and commissioning screenshots are linked with manufacturer attribution; remaining screenshots are accessible via the official chapter URLs. The examples include calculated/synthetic expected values, not measured data. Actual current-loop wiring, VOUT behavior, firmware type-byte compatibility, live LoRaWAN join and calibration remain to be verified on the installed hardware revision.
