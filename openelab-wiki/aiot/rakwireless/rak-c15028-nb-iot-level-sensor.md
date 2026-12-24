---
keywords:
  - C15028 water level sensor
  - RAK C15028
  - RAK2560 water level monitoring
  - ULB16 water level sensor
  - RAK Sensor Probe IO
  - water level monitoring LoRaWAN
  - water level sensor NB-IoT
  - RAK2560 Sensor Hub
  - hydrostatic water level sensor
  - 4-20 mA water level sensor
  - C15028 payload decoder
  - C15028 wiring
  - RAK sensor hub power
  - water level telemetry
  - tank level monitoring
  - RAK water level setup
description: >-
  C15028 Water Level Sensor guide: RAK2560 Sensor Hub, Probe IO and ULB16
  hydrostatic probe specifications, LoRaWAN and NB-IoT variants, SP11 wiring, 12
  V power requirements, WisToolBox setup, 4–20 mA a
---

# C15028 Water Level Sensor: RAK2560 Hub, ULB16 Probe, LoRaWAN and NB-IoT Setup

{% hint style="info" %}
**Exact model and variants:** OpenELAB titles this product **C15028 NB-IoT Level Sensor**, but RAKwireless documents and sells it as the **Water Level Monitoring Solution**, store SKU **C15028**, in two communication variants: **LoRaWAN / 863–930 MHz** and **NB-IoT / 863–930 MHz**, each with EU, US, AU or UK power plug options. The solution comprises a **RAK2560 WisNode Sensor Hub**, a **Sensor Probe IO**, and a **ULB16 stainless-steel hydrostatic pressure probe**. The “level” sensor is therefore a pressure-diaphragm probe, not a float switch or ultrasonic sensor.

Two conflicts must be resolved before design. The C15028 store specification lists a **0–5 mH₂O** kit range and an **external power supply**, while the solution overview and ULB16 family table describe a wider **0–200 mH₂O** family. The official Sensor Hub and Probe IO documents also state that a Hub with Probe IO **cannot run on batteries** and requires an external 12 VDC supply. A third-party retailer listing claiming an included H18650CH battery and 200 m range conflicts with those official documents. Confirm the ordered range, communications variant and power arrangement with the seller. This is a complete sensor system, not a standalone probe.
{% endhint %}

### Product overview

The C15028 Water Level Monitoring Solution packages the three components needed to measure liquid depth and send telemetry over a low-power wide-area network:

1. **ULB16 water level sensor** — an IP68 stainless-steel probe with a pressure diaphragm that measures hydrostatic head at the submerged tip.
2. **Sensor Probe IO** — a sealed interface module that reads the probe’s 4–20 mA output and other supported interfaces, then passes the measurement over a one-wire link.
3. **RAK2560 WisNode Sensor Hub** — the LoRaWAN or NB-IoT/CAT-M1 radio, power manager, data logger and configuration endpoint.

RAKwireless describes applications in hydrology, tanks, sewage, petroleum, chemical, medical and metallurgical settings. The practical requirement is always the same: the probe must be installed at a known elevation, exposed to the liquid pressure without becoming buried in sludge, and connected to a powered, weather-protected Hub with adequate network coverage.

![C15028 Water Level Monitoring Solution with Sensor Hub and probe](https://store.rakwireless.com/cdn/shop/files/SensorHub_water-level-monitoring-Type2_1200x1200.png?v=1778240079)

_C15028 Water Level Monitoring Solution: RAK2560 Sensor Hub, Sensor Probe IO and ULB16 water level probe. Source: RAKwireless C15028 store listing._

![RAK2560 water level monitoring sensor hardware](https://images.docs.rakwireless.com/wisnode/water-level-monitoring/water-level-monitoring-sensor.png)

_Official solution overview image showing the Sensor Hub and water-level probe. Source: RAKwireless Water Level Monitoring documentation._

The C15028 is not a single radio-only board. The Hub is the network device that appears in the LoRaWAN network server or cellular broker; the Probe IO and ULB16 are powered accessories attached through the Hub’s SP11 connector. If the probe is detached, the Hub cannot manufacture a water-level value. If the Probe IO is attached without external 12 V power, the system is outside its documented operating mode.

### SKU, communication and plug matrix

| Store option                 | Radio path                                        | Power plug       | Key requirement                                     |
| ---------------------------- | ------------------------------------------------- | ---------------- | --------------------------------------------------- |
| C15028 LoRaWAN / 863–930 MHz | RAK2560 Sensor Hub LoRaWAN                        | EU, US, AU or UK | A compatible LoRaWAN gateway and LNS                |
| C15028 NB-IoT / 863–930 MHz  | RAK2560 Sensor Hub with RAK5860 NB-IoT/LTE module | EU, US, AU or UK | An activated SIM and suitable NB-IoT/LTE-M coverage |

The store note explains that the Sensor Hub comes in a LoRaWAN-only version and a LoRaWAN + NB-IoT version, with the optional RAK5860 module supporting LTE CAT M1 and NB2. The two cellular categories trade data rate against coverage and power: CAT M1 offers higher throughput and lower latency, while NB2 favours long battery life and deep coverage. In the C15028 configuration, however, the Probe IO still requires external power, so the cellular category should not be selected on the assumption that the whole kit will run from small primary cells.

The 863–930 MHz label describes the Hub’s embedded LoRa antenna and the frequency span supported by the hardware. LoRaWAN regional configuration still has to match the destination: the solution documents list CN470, EU868, IN865, RU864, US915, AU915, KR920 and AS923-1/2/3/4. A European 863–870 MHz unit is not configured for US915 merely by changing a software menu if the antenna or regional certification is unsuitable; order the correct regional hardware and choose the matching regional plan.

### Architecture and signal chain

![System circuit diagram for the water-level solution](https://images.docs.rakwireless.com/wisnode/water-level-monitoring/datasheet/3.system-circuit-diagram.png)

_Water Level Monitoring Solution system diagram: ULB16 probe to Sensor Probe IO, then one-wire data and power over SP11 to the RAK2560 Sensor Hub, then LoRaWAN or NB-IoT to the cloud. Source: RAKwireless Water Level Monitoring datasheet._

The measurement path is:

`hydrostatic pressure at probe tip → ULB16 4–20 mA signal → Probe IO analog input → one-wire UART over SP11 → RAK2560 processing, thresholds and payload encoding → LoRaWAN gateway/LNS or cellular MQTT/AWS IoT`.

The 4–20 mA current loop is a useful diagnostic point. It is an analog current proportional to the configured depth range, not a digital fieldbus. The Probe IO reads it and the Hub converts it to the payload described later. Maintenance staff with a loop calibrator can therefore verify the probe and wiring independently of the radio, provided they follow safe isolation and do not disturb the sealed connector.

### Component specifications

#### RAK2560 WisNode Sensor Hub

| Parameter                 | Documented value                                                                       | Relevance to C15028                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Radio MCU and transceiver | RAK4630: nRF52840 MCU and SX1262 LoRa radio                                            | Low-power LoRaWAN end node                                                                     |
| Cellular option           | RAK5860 NB-IoT/LTE CAT M1/NB2 module                                                   | Required for the NB-IoT C15028 variant                                                         |
| LoRa band                 | 860–930 MHz embedded antenna; 700–960 and 1700–2170 MHz support                        | Regional ordering and antenna matching                                                         |
| External interfaces       | 2 × SP11, IP67                                                                         | One port powers/reads the Probe IO; the other can take external power or a supported accessory |
| Sensors/probes            | Auto-detection of connected probes                                                     | Simplifies WisToolBox setup                                                                    |
| Local configuration       | NFC and Bluetooth Low Energy                                                           | Used by WisToolBox mobile app                                                                  |
| Power                     | 12 VDC external or 2–4 × ER18505 3.6 V 4000 mAh Li-SOCl2 cells; batteries not included | Probe IO forces external 12 V operation                                                        |
| Enclosure                 | IP66                                                                                   | Outdoor capable, but connector protection and mounting matter                                  |
| Dimensions                | 120 × 80 × 39 mm                                                                       | Plan enclosure and pole/wall clearance                                                         |
| Operating temperature     | −30 to +80 °C                                                                          | Check probe and cable limits separately                                                        |
| Security                  | Hall-effect anti-theft sensor in the mounting bracket                                  | Optional tamper awareness                                                                      |
| Protocol stack            | LoRaWAN; NB-IoT/CAT-M1 via the cellular module                                         | Use the variant matching the order                                                             |

The Hub’s power table is useful for power budgeting. At 20 dBm and 3.6 V supply, TX current is 110 mA minimum, 120 mA typical and 130 mA maximum. RX is 7.5/8.55/15 mA, idle is 3.0/3.3/3.6 mA, and sleep is 13/15/20 µA (min/typical/max). These figures describe the Hub radio states; they do not include the external load of a Probe IO and ULB16, which is why the supplied 12 V adapter is mandatory for this kit.

#### RAK2560 Sensor Probe IO

| Parameter              | Documented value                                                                 | Practical meaning                                                        |
| ---------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Function               | Sensor Hub accessory, not a standalone product                                   | Must connect to a RAK2560 Hub                                            |
| Supported interfaces   | One RS-485, one SDI-12, one 4–20 mA, two dry-contact DO, one DI                  | The ULB16 uses the 4–20 mA input                                         |
| MCU                    | STM32L051C8                                                                      | Local acquisition and protocol conversion                                |
| Probe-to-Hub connector | SP11, IP67, 100 cm cable                                                         | Plugs into one Hub port                                                  |
| Power input            | 3.4–3.6 V on SP11 pin 4 from the Hub                                             | The Hub must supply this rail                                            |
| Sensor excitation      | 5 V / VIN / 24 V at up to 0.5 A depending on the interface                       | UL B16 supply requirements must match the supplied assembly              |
| Dimensions             | 74 × 33 × 26 mm                                                                  | Compact sealed module                                                    |
| Ingress rating         | IP67 for the probe body                                                          | Suitable outdoors when connectors are properly mated                     |
| Custom sensors         | Custom or third-party sensors cannot be connected according to the official note | Contact RAKwireless for compatibility before assuming a sensor will work |
| Power consumption      | 3.2/3.5/3.6 mA active; 40/60/90 µA sleep                                         | Significant when deciding whether a battery mode is plausible            |

The official Probe IO note is strict: it supports RAKwireless solution sensors and cannot accept arbitrary third-party sensors without confirmation. This matters for the ULB16, which is factory-assembled with the Probe IO in the C15028 kit. Do not substitute another 4–20 mA probe simply because the electrical input range matches; the Hub firmware must recognise and decode the attached probe type.

#### ULB16 water level sensor

| Parameter               | Water Level Monitoring documentation                                           | C15028 store configuration           | Note                                                                    |
| ----------------------- | ------------------------------------------------------------------------------ | ------------------------------------ | ----------------------------------------------------------------------- |
| Sensing principle       | Pressure diaphragm in the probe                                                | Stainless-steel hydrostatic probe    | Measures head pressure, not distance to surface                         |
| Measurement range       | 0–1 to 200 mH₂O family; overview says wide 0–200 mH₂O                          | 0–5 mH₂O                             | Confirm the ordered variant; 0–5 m is the specific kit listing          |
| Accuracy / resolution   | 0.25–0.5% FS accuracy; overview lists 0.25% FS resolution                      | 0.25% FS standard, 0.5% FS option    | At 5 m FS, 0.25% FS is 12.5 mm                                          |
| Long-term stability     | <0.1% FS/year                                                                  | <0.1% FS/year                        | Periodic reference checks are still sensible                            |
| Output                  | 4–20 mA                                                                        | 4–20 mA                              | Requires the Probe IO analog input                                      |
| Supply                  | 12–36 VDC default in the probe table                                           | Supplied through the C15028 assembly | Do not power the bare probe from an unknown source                      |
| Compensated temperature | 0–70 °C (datasheet); store states 0–70 °C                                      | 0–70 °C                              | Temperature compensation is built into the probe                        |
| Operating temperature   | Probe table: 0–70 °C; store: −30 to +100 °C                                    | Store −30 to +100 °C                 | Use the narrower documented range where it applies; confirm with seller |
| Housing                 | 304 stainless steel                                                            | 304 stainless steel                  | Corrosion resistance depends on water chemistry                         |
| Cable                   | Φ7.6 mm shielded cable with vent hose; 6 m sensor-to-Probe IO in store listing | 6 m                                  | Keep the vent path clear and protect the cable                          |
| Ingress rating          | IP68                                                                           | IP68                                 | Submersible probe; connectors and Hub still need care                   |

The C15028 sensor-to-Probe IO cable is 6 m according to the store package table. That is a significant installation allowance: the Probe IO should be mounted above the waterline or in a protected enclosure, with the ULB16 cable reaching the measurement point. Do not assume the cable can be extended indefinitely without checking signal quality, voltage drop and the manufacturer’s supported accessories.

### Package contents

The store package list is the procurement reference for the complete C15028 kit.

| Item                             | Quantity       | Role                                              |
| -------------------------------- | -------------- | ------------------------------------------------- |
| RAK2560 Sensor Hub               | 1              | LoRaWAN or NB-IoT radio and controller            |
| Sensor Probe IO                  | 1              | 4–20 mA interface and one-wire bridge             |
| ULB16 water level sensor         | 1              | Hydrostatic pressure probe                        |
| Power supply for the Sensor Hub  | 1              | Required because Probe IO cannot run on batteries |
| Sensor Hub wall mount            | 1              | Wall installation                                 |
| Sensor Hub pole mount, φ65–89 mm | 1              | Pole installation                                 |
| Screw kit                        | 1              | Fixing hardware                                   |
| SIM card                         | Not included   | Required for NB-IoT variant                       |
| Network connection or gateway    | Not included   | Required for data delivery                        |
| MicroSD or local storage         | Not applicable | Data is transmitted through the selected network  |

The C15028 listing says the Probe IO and water-level sensor are pre-assembled at the factory. Inspect the seal and connector before deployment; do not open the probe or attempt to shorten the sensor cable unless RAKwireless has approved the procedure.

### Power architecture and SP11 wiring

![RAK2560 Sensor Hub SP11 pin definition](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/pin-definition.png)

_RAK2560 Sensor Hub SP11 pin definition. Both Hub ports use the same five-pin arrangement. Source: RAKwireless RAK2560 Hub datasheet._

| SP11 pin | Name          | Direction / type    | Function                                                           |
| -------- | ------------- | ------------------- | ------------------------------------------------------------------ |
| 1        | Vin           | Power input, 5–16 V | 12 VDC supply input from adapter, solar accessory or powered cable |
| 2        | GND           | Ground              | Return path                                                        |
| 3        | Reserved      | I/O                 | Not defined; leave alone                                           |
| 4        | Vcc\_Probe    | Power output        | 3.3 V support mode / 3.4 V battery mode to the probe               |
| 5        | One-wire UART | I/O                 | Data between Hub and Probe IO                                      |

The official Probe IO table clarifies that the Probe IO receives its main power through **SP11 pin 4 at 3.4–3.6 V from the Hub**. It is not powered from a separate wall adapter plugged directly into the Probe IO. The 12 V supply enters the Hub through pin 1, and the Hub generates the probe rail. The Probe IO’s own sensor excitation outputs (5 V, VIN or 24 V) are separate from the Hub-side SP11 supply.

This leads to a firm commissioning rule: **when a Probe IO is present, use external 12 VDC power. Do not rely on the Hub’s ER18505 cells.** The Hub may accept 2–4 ER18505 batteries for certain native Sensor Probe configurations, but the official documentation states that a Probe IO configuration cannot operate on batteries. If the installation needs off-grid power, use the RAK9154 Solar Battery add-on and connect the Sensor Hub to the RAK9154 Output 1 port as documented, or provide a suitably rated 12 V solar/battery system. The external supply must remain stable and within the Hub input range.

![12 VDC power adapter connection for the water-level solution](https://images.docs.rakwireless.com/wisnode/water-level-monitoring/quickstart/18.power-adapter-connection.png)

_12 VDC power adapter connection to the Sensor Hub. The barrel adapter feeds the Hub; the external power cable then uses an SP11 port. Source: RAKwireless Water Level Monitoring quick start._

The quick start warns against powering the Hub before the sensor is connected. Follow the documented sequence: complete the probe/Probe IO/Hub connections first, then apply 12 V. If the sensor is disconnected while powered, do not repeatedly hot-plug the SP11 connector in a wet environment; isolate power, inspect and dry the connector, then reconnect.

### Mechanical installation

![Complete water-level monitoring installation](https://images.docs.rakwireless.com/wisnode/water-level-monitoring/quickstart/water-level-monitoring-complete-setup.png)

_Complete Water Level Monitoring setup with the Sensor Hub mounted above the water level and the probe cable routed to the ULB16. Source: RAKwireless Water Level Monitoring quick start._

#### Step 1 — Choose the Hub location

Mount the RAK2560 above the expected high-water line, inside a shelter or on a pole with the cable entries facing downward where possible. Keep the Hub out of direct flood water and away from chemical splash. Check LoRaWAN or NB-IoT coverage at the exact mounting position; a site that works at ground level may not work inside a metal cabinet. Leave room for the 6 m probe cable, the 12 V adapter and service access.

#### Step 2 — Mount the Hub

For wall mounting, drill with the documented 5 mm bit, insert anchors, fix the bracket and hang the Hub on its tabs. For pole mounting, the quick start gives a 50–80 mm pole range and the store kit includes a φ65–89 mm clamp; confirm the actual pole. Fit a security screw where specified so the Hub cannot be lifted from the bracket. The pole and bracket must be able to carry the Hub, cable load and wind.

#### Step 3 — Install the Probe IO and ULB16

The Probe IO and ULB16 are pre-assembled. Mount the Probe IO above the waterline or in a protected position so its IP67 connector is not continuously submerged or strained. Route the probe cable down a protected path, avoiding sharp edges, gates, machinery and areas where people or vehicles can snag it. Provide strain relief at the probe head; the cable itself should not support the probe.

#### Step 4 — Position the ULB16

The ULB16 measures the pressure at its sensing diaphragm. It must be submerged at the lowest level to be monitored and have a clear liquid path to the diaphragm. Avoid placing it directly in sludge, sand, debris or high-velocity flow that can bury or erode it. A stilling well, protective cage or mounting bracket may be needed depending on the water body. Ensure the probe’s vent path is not blocked by mud, ice or paint; a blocked vent can bias atmospheric-pressure compensation.

The probe must sit at a documented reference elevation. If the display is configured to report 0 m at the sensor tip, then the reported level is the height of liquid above the sensor, not necessarily the depth from the top of the tank. If the application needs depth from a tank rim, record the offset and convert in the application layer. Do not change the physical mounting height without updating the offset.

#### Step 5 — Connect the SP11 and seal it

Align the white dot on the SP11 plug with the white dot on the Hub socket, push firmly, and tighten the locking nut by hand. The connector is keyed; forcing it misaligns the pins. Inspect the O-ring, keep grit out of the threads and confirm the cable exits with a drip loop. Use the available Hub port that does not collide with the power cable. If the sensor cable is too short, use the supported RAK Sensor Hub extension cable rather than splicing the probe cable.

#### Step 6 — Connect power

Connect the ULB16 and Probe IO to the Hub first. Then connect the external power cable to the Hub SP11 port and the 12 V adapter to the barrel input. Use the supplied adapter or a supply that meets the Hub’s 5–16 V input and current requirements. For solar operation, connect the Sensor Hub to the RAK9154 Output 1 port as specified; do not connect a random solar panel directly to the SP11 power pins without a regulator and battery management.

### Network configuration

Configuration is performed with the **WisToolBox** mobile app over NFC/Bluetooth. The quick start notes that the Hub’s BLE broadcast shuts down after 30 seconds if no connection is made, so connect promptly after power-up or power-cycle it and try again. Some Android phones require GPS to be enabled for BLE scanning; the app does not use that permission to collect location data.

#### Step 1 — Power up and connect to WisToolBox

After hardware installation, apply 12 V power. Open WisToolBox, enable Bluetooth and NFC, select the Sensor Hub and sync. Confirm the device model, firmware, DevEUI and connected probe count. If no probe appears, stop and check the SP11 seating and Probe IO power before joining a network.

#### Step 2 — Configure LoRaWAN

Select the active region, Join mode, DevEUI, JoinEUI/Application EUI and AppKey. Enable or disable auto-join and ADR according to the deployment. For LoRaWAN, the Sensor Hub uses OTAA or ABP as supported by the firmware; the official example registers the device in TTN v3 using JoinEUI, DevEUI and AppKey and then uses **Join network** in WisToolBox. The same credentials must exist on both sides.

| Setting                   | What to choose                              | Why it matters                                        |
| ------------------------- | ------------------------------------------- | ----------------------------------------------------- |
| Active region             | The country’s legal LoRaWAN plan            | Frequency and duty-cycle compliance                   |
| Join mode                 | OTAA for normal deployments                 | Secure join and key rotation; ABP only where required |
| DevEUI / JoinEUI / AppKey | Match the LNS registration exactly          | A one-character mismatch prevents join                |
| Auto-join                 | On for unattended sites                     | Rejoins after power loss                              |
| ADR                       | On where the network supports it            | Balances data rate, range and airtime                 |
| Confirm mode              | Off unless confirmed downlinks are required | Confirmed uplinks consume downlink capacity and power |
| Data interval             | 60–86,400 s                                 | Controls battery/airtime versus response time         |

#### Step 3 — Configure NB-IoT/LTE-M

In the NB-IoT variant, insert an activated SIM card before closing the Hub, then select LTE-M in WisToolBox. Check that the operator is recognised and the IP network status is activated. Open the application/network settings and choose the service:

* **AWS IoT Core** if the SIM and cloud account are provisioned for AWS IoT;
* **Generic MQTT** for another broker. Enter the broker address, port, client ID, authentication and topic parameters exactly as required by the broker.

The official quick start uses a public MQTT broker address as a configuration example only. Do not send production telemetry to an unauthenticated public broker. Use TLS where supported, unique credentials and an application-level topic design. Confirm the SIM’s APN and operator requirements with the carrier; a SIM that works in a phone may be barred from NB-IoT or M2M networks.

#### Step 4 — Configure the water level probe

Open the **Sensor Probe** tab, select the water-level probe and review the decoded value. Configure:

* **Sensor interval (s):** 60–86,400 seconds between periodic uplinks;
* **Send periodic uplink:** on if regular heartbeats are required;
* **Send uplink if value changes:** on for event-driven changes;
* **Lower threshold (m):** minimum acceptable level;
* **Upper threshold (m):** maximum acceptable level;
* **Send uplink if below/above threshold:** choose the alarm conditions;
* **Send uplink if within threshold:** optional window reporting.

Click **Apply** and wait for “Commands applied successfully.” A threshold is only a report trigger unless the receiving application also raises an alarm; the sensor does not change a pump or valve by itself.

### Connecting the Sensor Hub to a LoRaWAN network server

![TTN gateway and application setup for the water-level solution](https://images.docs.rakwireless.com/wisnode/water-level-monitoring/lorawan-network-server-guide/37.gateway-connected-successfully.png)

_Official Water Level Monitoring network-server guide: the gateway connection is confirmed in TTN before the application and Datacake steps. Source: RAKwireless Water Level Monitoring LNS guide._

The documented cloud example uses **The Things Network v3** and **Datacake**:

1. Register the gateway in TTN v3 with its Gateway EUI and correct frequency plan.
2. Create a gateway API key with the required link rights.
3. Configure the gateway’s LoRa Basics Station connection to the TTN LNS URL, port 8887, with TLS server and client-token authentication.
4. Confirm the gateway shows connected in TTN.
5. Create an application and register the Sensor Hub as an end device using its DevEUI, JoinEUI and AppKey.
6. Make the WisToolBox credentials match the TTN registration and click **Join network**.
7. Confirm the join and uplink in the TTN console.
8. For visualisation, add a TTN webhook integration to Datacake and map the decoded water-level field to a dashboard.

The same architecture applies to ChirpStack or another LNS, but the gateway and device configuration screens differ. The essential invariants are the regional plan, the three OTAA credentials, the correct payload decoder and a downlink path if thresholds or intervals are changed remotely.

### Payload decoding and 4–20 mA conversion

The water-level payload documented by RAKwireless uses the generic Sensor Hub format: one byte channel ID, one byte sensor type, then the data value.

| Field       | Length              | Example      | Meaning                                             |
| ----------- | ------------------- | ------------ | --------------------------------------------------- |
| Channel ID  | 1 byte              | `01`         | Probe channel 1                                     |
| Sensor type | 1 byte              | `02`         | Water level / analog input type shown in the sample |
| Data        | 2 bytes, big-endian | `01 e0`      | Raw value 0x01E0 = 480                              |
| Scale       | 0.01 m per count    | `480 × 0.01` | 4.80 m                                              |

The official sample payload is:

`01 02 01 e0`

Convert `0x01E0` to decimal: `1×256 + 14×16 + 0 = 480`. Multiply by the 0.01 m coefficient: `480 × 0.01 = 4.80 m`. The datasheet text prints “4.8 m/s,” which is a typographical error; the sensor measures level in metres, and the same page’s next worked example also produces metres.

The 4–20 mA conversion is independently documented:

`Level (m) = (measured current − 4 mA) / (20 mA − 4 mA) × full-scale depth (m)`.

For a 0–5 m range, the span is 16 mA over 5 m, or `3.2 mA per metre`. If the measured current is 4.8 mA:

`(4.8 − 4.0) / 3.2 = 0.25 m`.

The two examples are consistent: the digital payload uses a 0.01 m coefficient, while the analog current scale uses 3.2 mA/m. If a payload decodes to 5.1 m on a 0–5 m kit, treat it as an over-range or calibration/configuration issue rather than a valid level; check the probe range selected in WisToolBox and the physical installation.

For NB-IoT, the Hub reports JSON fields through the configured MQTT/AWS IoT service. The exact field names and units should be taken from the generated payload/decoder configuration for the firmware version; do not assume that the LoRaWAN binary layout is identical to the JSON payload.

### Commissioning and reference verification

A water-level installation should be verified against an independent measurement before it is trusted for alarms or billing.

1. **Dry inspection:** confirm the probe is clean, cable is intact, Probe IO is above likely flood level and SP11 connections are fully locked.
2. **Power check:** confirm the Hub is running from the supplied 12 V adapter, not batteries, and that the external power connector is seated.
3. **Probe detection:** confirm WisToolBox detects the water-level probe and shows a plausible value.
4. **Reference check:** with the probe submerged at a known depth, compare the reported level with a dip tape, staff gauge or measured datum. Record the offset if the installation uses a tank-rim reference.
5. **Threshold test:** temporarily set a threshold near the current value or use a test container; verify that the event reaches the LNS/broker and that the dashboard alarm logic works.
6. **Network check:** confirm RSSI/SNR or cellular signal, join status, uplink interval and last-seen time. Verify the device rejoins after a power cycle.
7. **Weatherproofing:** confirm the mounting is secure, cable has a drip loop, connectors are locked and no cable is under tension.
8. **As-built record:** record probe elevation, range, units, channel, payload decoder version, LNS/broker, SIM/APN, thresholds and power source.

### Maintenance and field checks

The ULB16 is an IP68 probe but is not maintenance-free. Biofouling, silt, sediment, ice, chemical scaling and cable damage all affect a hydrostatic measurement.

| Interval               | Task                                                                     | Why                                                            |
| ---------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------- |
| Monthly in dirty water | Clean the pressure port and inspect for silt, weeds or biofilm           | A blocked diaphragm reads low or sticks                        |
| Every 3–6 months       | Check probe cable, strain relief and Probe IO connector                  | Water, UV and rodents damage cables                            |
| Every 6 months         | Inspect Hub mount, solar/power cable and enclosure seal                  | Prevent water entry and cable pull                             |
| Annually               | Compare against a reference gauge and log the offset                     | Detects drift and installation movement                        |
| Before winter          | Check for ice risk and ensure the probe is not trapped in freezing water | Ice can damage the diaphragm or cable                          |
| After a flood or storm | Inspect probe position, cable and Hub power                              | High water can move or bury the probe                          |
| Battery/solar sites    | Check battery state and charge                                           | Probe IO requires external power; a depleted supply stops data |

Do not scrape the diaphragm with a metal tool. Rinse with clean water and use a soft brush where the manufacturer permits. If the probe has been exposed to chemicals, check the 304 stainless-steel compatibility with the process fluid; 304 is not suitable for every acid, chloride or high-salinity environment. In aggressive media, ask RAKwireless about a compatible probe before deploying.

### Troubleshooting

| Symptom                                            | Likely cause                                                                 | Check                                           | Corrective action                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------- |
| Hub does not power on                              | 12 V adapter missing, reversed or not seated                                 | Measure adapter output and connector            | Use the supplied adapter or a stable 12 V supply with correct polarity |
| Hub runs briefly on batteries but probe is missing | Probe IO cannot operate from battery power                                   | Check power source and Probe IO LED/status      | Connect external 12 V power                                            |
| Water-level probe not detected                     | SP11 not fully locked, incorrect port or damaged cable                       | Inspect white dots, locking nut and cable       | Reconnect with power off; replace damaged cable                        |
| Value stuck at 0 m or 5 m                          | Probe buried, vent blocked, open/short loop or wrong range                   | Compare raw 4–20 mA and physical inspection     | Clean the probe, check wiring and confirm range                        |
| Value drifts slowly                                | Biofouling, sediment, temperature or installation movement                   | Compare with a reference gauge                  | Clean, re-datum and check temperature range                            |
| Negative level                                     | Probe mounted above the reference datum or configuration offset              | Check mounting height and zero reference        | Correct the installation or apply the documented offset                |
| Payload decodes 100× too large                     | Decoder uses 0.01 scale on an integer already scaled, or wrong field         | Inspect raw bytes and decoder                   | Use the official decoder for the firmware payload                      |
| LoRaWAN join fails                                 | Wrong region, DevEUI/JoinEUI/AppKey mismatch or no gateway coverage          | Check WisToolBox and LNS registrations          | Match credentials and regional plan; move Hub for coverage             |
| NB-IoT never attaches                              | SIM not activated, wrong APN, no cellular coverage or module variant missing | Check operator/IP status in WisToolBox          | Activate SIM, confirm APN/M2M plan and antenna/coverage                |
| MQTT connects but no data                          | Wrong topic, broker credentials or publish interval                          | Check broker logs and WisToolBox network status | Correct broker settings; trigger a manual uplink                       |
| Threshold event not received                       | Threshold not applied, event flag off or LNS integration broken              | Send a test uplink and inspect LNS              | Apply settings and fix webhook/integration                             |
| Reported level changes with weather                | Vent tube blocked or atmospheric compensation impaired                       | Inspect probe vent and cable                    | Clear the vent path and protect the cable                              |
| Water enters the Hub                               | Connector not locked, seal damaged or mounting below flood level             | Inspect O-rings and enclosure                   | Isolate power, dry, replace seals and relocate above flood level       |
| Reading differs from dip tape                      | Probe elevation not recorded, density/temperature, or cable length offset    | Measure datum and compare units                 | Apply a documented offset and check fluid conditions                   |
| Readings stop during day but return at night       | Solar/battery or thermal issue                                               | Check power voltage and enclosure temperature   | Repair supply and provide shade/ventilation                            |

### Frequently asked questions

**Is the C15028 an NB-IoT sensor or a LoRaWAN sensor?** The store offers both variants under C15028: LoRaWAN / 863–930 MHz and NB-IoT / 863–930 MHz. OpenELAB’s title highlights NB-IoT, but the hardware must be ordered in the communication variant required by the project. Check the order code and Hub module.

**What does “water level” mean on this sensor?** The ULB16 is a hydrostatic pressure probe. It measures the pressure head at its diaphragm and converts it to liquid depth using the configured range. It does not measure distance from the surface with ultrasound or radar.

**What range does the C15028 measure?** The C15028 store specification lists 0–5 mH₂O. The ULB16 family documentation supports wider 0–1 to 200 mH₂O versions, but the kit listing and the ordered part determine the actual range. Confirm before designing a tank or well.

**Can it run on batteries?** Not when a Probe IO is fitted. The official documentation says the Hub requires an external 12 VDC supply for Probe IO operation. The Hub itself supports ER18505 batteries for some native probe configurations, but that is not the C15028 configuration.

**Why does my retailer listing say a battery is included?** Some third-party catalogue pages conflict with RAKwireless’s official documentation and list a non-replaceable H18650CH. Treat the official Hub and Probe IO documents and the C15028 package list as authoritative, and ask the seller to confirm the exact power arrangement in writing.

**What is the 6 m cable?** The C15028 store listing specifies a 6 m cable between the water-level sensor and the Probe IO. The Probe IO has a separate 100 cm cable to the Hub. Plan for both lengths, and use RAK-approved extensions rather than splicing.

**What is the accuracy at 5 m?** The store lists 0.25% FS standard accuracy (0.5% FS option). At a 5 m full scale, 0.25% FS corresponds to 12.5 mm. Installation, datum and fluid conditions can dominate that figure.

**Can I connect a third-party 4–20 mA probe?** The official Probe IO note says custom or third-party sensors cannot be connected; contact RAKwireless support to check compatibility. Do not assume that matching the 4–20 mA input is sufficient.

**How often can it send data?** The sensor interval range shown in WisToolBox is 60–86,400 seconds. Choose the interval based on the process time constant, battery/solar budget and network airtime or cellular data plan.

**Does it need a SIM card for LoRaWAN?** No. A SIM is only required for the NB-IoT/LTE-M variant.

**Can it control a pump?** The Probe IO has digital outputs, but the C15028 water-level solution is documented as a monitoring solution. Any pump control would require a separate supported output configuration and a properly rated relay/contactor design; do not assume the kit includes pump-control firmware.

**Can the probe be used in salt water or chemicals?** The housing is 304 stainless steel. Suitability depends on chloride, acidity, temperature and fouling. Confirm chemical compatibility with RAKwireless before deploying in aggressive water.

**What happens if the probe is buried in silt?** The pressure diaphragm can become blocked and report a stuck or drifted value. Use a stilling well, protective cage or raised mounting point and schedule cleaning.

### Downloads and technical documents

| Resource                                                                                                                                         | Purpose                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| [Water Level Monitoring overview](https://docs.rakwireless.com/product-categories/wisnode/water-level-monitoring/overview/)                      | Official solution description, features and package list         |
| [Water Level Monitoring quick start](https://docs.rakwireless.com/product-categories/wisnode/water-level-monitoring/quickstart/)                 | Mounting, SIM installation, WisToolBox setup and thresholds      |
| [Water Level Monitoring datasheet](https://docs.rakwireless.com/product-categories/wisnode/water-level-monitoring/datasheet/)                    | ULB16, Probe IO and payload/sample details                       |
| [Water Level Monitoring LNS guide](https://docs.rakwireless.com/product-categories/wisnode/water-level-monitoring/lorawan-network-server-guide/) | TTN v3 and Datacake workflow                                     |
| [RAK2560 Sensor Hub overview](https://docs.rakwireless.com/product-categories/wisnode/rak2560/overview/)                                         | Hub platform and accessories                                     |
| [RAK2560 Hub datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2560/hub-datasheet/)                                          | SP11 pinout, power and RF specifications                         |
| [RAK2560 Probe IO datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2560/probe-io-datasheet/)                                | Interface support, dimensions, power and third-party sensor note |
| [RAK2560 payload decoder](https://docs.rakwireless.com/product-categories/wisnode/rak2560/payload-decoder/)                                      | Channel/type/data decoding and sensor type table                 |
| [RAKwireless C15028 store page](https://store.rakwireless.com/products/water-level-monitoring)                                                   | Variants, kit contents, 0–5 m configuration and power note       |
| [RAKwireless support](https://www.rakwireless.com/en-us/contact-us)                                                                              | Range, probe compatibility and custom integration questions      |

### References and validation

This guide was assembled from RAKwireless’s **Water Level Monitoring overview, quick start, datasheet and LoRaWAN network-server guide**, the **RAK2560 overview, Hub datasheet, Probe IO datasheet and payload decoder**, and the **C15028 store listing**. The payload conversion and 4–20 mA arithmetic were recomputed from the published examples and are shown step by step. No C15028, ULB16, Probe IO or RAK2560 hardware was submerged, calibrated, wired or field-tested for this review.

Source reconciliation: the C15028 store lists a **0–5 mH₂O** kit and external power supply, while the solution overview and ULB16 family table describe **0–200 mH₂O** family support; the official Probe IO and Sensor Hub documents state that Probe IO configurations require external 12 VDC and cannot operate on batteries; the datasheet’s payload sentence says “4.8 m/s” where the arithmetic and sensor function show metres; the payload table heading shows a sensor-type/channel ambiguity resolved by the `01 02 01 e0` sample layout and generated decoder; and a retailer listing claiming an included non-replaceable H18650CH conflicts with the official power documents. The ULB16 documentation also gives two operating temperature ranges (0–70 °C in the probe table and −30 to +100 °C in the store), so site suitability must be confirmed for the exact part.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
