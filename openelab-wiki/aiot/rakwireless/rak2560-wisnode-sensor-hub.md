---
description: >-
  OpenELAB guide to the RAK2560 WisNode Sensor Hub, Sensor Probe and Probe IO:
  official specifications, SP11 pinouts, external 12 V requirement,
  installation, WisToolBox and RUI3 provisioning, LoRaWAN p
keywords:
  - RAK2560 WisNode Sensor Hub
  - RAK2560 Sensor Probe
  - RAK2560 Probe IO
  - RAK2560 SP11 connector
  - WisNode Sensor Hub
  - Probe IO 4-20 mA
  - Probe IO RS485 SDI-12
  - RAK2560 payload decoder
  - RAK2560 WisToolBox
  - RAK2560 RUI3 AT commands
  - RAK4630 LoRaWAN sensor hub
  - RAK1901 RAK1902 RAK1904
  - ER18505 Sensor Hub battery
  - RAK9154 Sensor Hub power
  - outdoor environmental monitoring node
  - RAK2560 installation guide
---

# RAK2560 WisNode Sensor Hub, Sensor Probe and Probe IO: Wiring, Setup and Payload Guide

{% hint style="info" %}
**Exact model and scope:** This page covers the **RAK2560 WisNode Sensor Hub**, **RAK2560 WisNode Sensor Probe** and **RAK2560 WisNode Sensor Probe IO**, also written **Probe IO** or **ProbeIO** in workbook shorthand. Workbook rows 38, 39, 56 and 57 are related parts of one modular system, not a guaranteed single bundle. Sensor Probe and Probe IO are accessories and cannot operate without a Hub. **Probe IO requires an external 12 V DC supply and cannot run solely from the Hub's ER18505 batteries.** Four source conflicts need attention: a footnote says custom/third-party sensors cannot connect, while other official pages describe Generic Probe IO integration; Probe IO supply current is stated as 0.5 A in one place and 1 A per rail in the PCBA table; Hub operating temperature is given as both −30 to +60 °C and −30 to +80 °C; and Sensor Probe humidity is described as both 0.1% and 1% resolution. Certification filenames also mention **RAK2560C**, with no separate RAK2560C datasheet in the reviewed set. Confirm the exact variant and compatibility before procurement.
{% endhint %}

### What the RAK2560 family is — and what it is not

The RAK2560 is a modular LoRaWAN environmental-monitoring system. Its Hub contains a RAK4630 module, RUI3 firmware, internal LoRa/Bluetooth/NFC antennas and two sealed SP11 ports. Measurement happens in a cabled accessory: the **Sensor Probe** hosts up to two WisBlock sensors, while the **Probe IO** converts RS-485, SDI-12, 4–20 mA, digital-input and dry-contact signals into the Hub's one-wire UART stream. The Hub then applies reporting rules and sends LoRaWAN or optional NB-IoT telemetry.

This is not a standalone temperature logger, a cellular router, an Ethernet/PoE device or a general-purpose PLC. SP11 is a keyed, locking RAKwireless connector, not an RJ45, a PoE interface or a generic five-pin M12. The Hub excludes measurement sensors unless ordered with a probe, and Probe IO does not protect or power an arbitrary third-party sensor simply because it has a compatible connector.

| Family part                     | Official role                                                         | Important limitation                                       |
| ------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------- |
| RAK2560 WisNode Sensor Hub      | RAK4630 controller, LoRaWAN/BLE/NFC, two SP11 ports                   | Not a complete sensor; needs power and an accessory        |
| RAK2560 WisNode Sensor Probe    | STM32L051C8 converter with up to two WisBlock sensors                 | Accessory only; IP67 body, 100 cm cable                    |
| RAK2560 WisNode Sensor Probe IO | Field interface for RS-485, SDI-12, 4–20 mA, two DO and one DI        | Accessory only; requires external 12 V DC and the Hub      |
| Generic Probe IO                | Integration path described by official quickstart/installation guides | Compatibility footnote conflicts with third-party guidance |

### Identity, workbook rows and source conflicts

The official names use “RAK2560 WisNode Sensor Hub,” “RAK2560 WisNode Sensor Probe” and “RAK2560 WisNode Sensor Probe IO.” Retail and workbook text may shorten these to SensorHub, Sensor ProbeIO or ProbeIO. Those labels are acceptable for search, but they are not proof that a quotation includes the Hub, cable, splitter, mounting bracket, adapter or batteries. The quickstart explicitly says ER18505 batteries are not included.

| Conflict or omission       | Reviewed evidence                                                                                                                                                                                                          | Engineering response                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Third-party sensor support | The Probe IO feature footnote says custom or third-party sensors cannot connect and directs users to support. The overview, quickstart, installation guide and Generic Probe IO articles describe third-party integration. | Send the exact sensor, protocol, voltage and wiring diagram to RAKwireless and obtain written compatibility confirmation. |
| Probe IO current           | Feature list says 5 V/VIN/24 V at 0.5 A; PCBA table lists 24 V at 1 A, 5 V at 1 A and 3.3 V at 150 mA.                                                                                                                     | Treat the figures as an unresolved revision conflict. Keep loads below the lowest applicable value and measure.           |
| Hub operating temperature  | Main table: −30 to +60 °C. Environmental table: −30 to +80 °C, +25 °C typical.                                                                                                                                             | Use the narrower −30 to +60 °C range for design unless RAKwireless confirms otherwise.                                    |
| Probe humidity             | Sensor Probe decoder table gives `0x68` at 0.1%; Probe IO table and JSON example give `0x68` at 1% RH and `0x70` at 0.1%.                                                                                                  | Decode from the actual type code and firmware; verify against a humidity reference.                                       |
| RAK2560C naming            | CE/FCC/ISED filenames read SensorHub\_RAK2560\_RAK2560C; no separate RAK2560C page was in the reviewed text.                                                                                                               | Match nameplate and certificate scope before claiming conformity.                                                         |
| Weight and packing list    | Hub weight and a complete packing list are not stated in the reviewed extracted text.                                                                                                                                      | Request both in the current quotation if structure or customs paperwork depends on them.                                  |
| Firmware version           | Hub datasheet links v1.2.27 at review.                                                                                                                                                                                     | Check current downloads and release notes before field updates.                                                           |

{% hint style="warning" %}
**Mandatory power distinction:** Use the Hub's ER18505 pack only for configurations supported by the official power notes. Any Probe IO installation needs an external, regulated 12 V DC supply within the SP11 input range of 5–16 V. The Probe IO datasheet explicitly says it cannot operate on batteries. The RAK9154 solar battery can power the Hub, but it does not remove Probe IO's external 12 V requirement.
{% endhint %}

### System architecture and topology

![RAK2560 ecosystem showing Hub, Sensor Probe, Probe IO, splitter and cable](https://images.docs.rakwireless.com/wisnode/rak2560/quickstart/sensor-hub-ecosystem.png)

_Figure 1. Official RAK2560 ecosystem. The Hub is the radio/controller; Sensor Probe and Probe IO are separate cabled accessories._

The Hub has two identical IP67 SP11 ports. Each supports a Sensor Probe or Probe IO, extension cables and splitters. The installation guide states that a single port can support a maximum of four Sensor Probes or Probe IO units. The sources do not publish a maximum total chain length, minimum far-end voltage or aggregate power budget for four wired accessories, so each joint and load must be planned conservatively.

![RAK2560 Hub connection schematic showing battery, 12 V input, SP11 power and probe branches](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/connection-schematics.png)

_Figure 2. Official connection schematic. Hub SP11 pin 1 accepts 5–16 V; pin 4 supplies the low-voltage probe rail; Probe IO also needs the 12 V field path._

| Topology               | What it does                                                         | Caution                                                   |
| ---------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| Direct                 | Probe cable plugs into either Hub port                               | Lock the nut and leave a drip loop                        |
| Extender               | Moves the probe away from the Hub                                    | Each added joint increases sealing and strain risk        |
| Splitter               | Shares one port between up to four probes                            | Do not assume the source can power four arbitrary sensors |
| Splitter plus extender | Combines reach and fan-out                                           | Verify voltage at the far end and support the cable       |
| Power plus sensor      | One SP11 path accepts external power while accessories use the ports | Review the official schematic; never back-feed pin 4      |

### Official RAK2560 Hub specifications

The Hub combines a UV-resistant plastic top, die-cast metal body and internal gasket. Its mounting kit is specified for a 215 km/h wind load, and a hall-effect sensor in the bracket provides anti-theft detection. These are installation features, not substitutes for local structural and electrical code compliance.

| Parameter         | Official value                                                                     | Practical note                                          |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Core              | RAK4630: nRF52840 MCU + SX1262 radio; RUI3-based                                   | Select the correct regional band                        |
| LoRa coverage     | 868–930 MHz family; EU868, US915, AS923, AS920, AU915, KR920, IN865 listed         | Region must match gateway and local law                 |
| Antennas          | Internal LoRa (also NB-IoT), NFC and Bluetooth                                     | No external LoRa connector listed                       |
| Ports             | 2 × SP11, IP67, five pins                                                          | Hub enclosure is IP66; mated connector is IP67          |
| Dimensions        | 120 × 80 × 39 mm                                                                   | Weight not stated in reviewed text                      |
| Mounting          | Wall or pole, vertical/horizontal; bracket 50–80 mm pole                           | 215 km/h design load; larger strips not included        |
| Power             | 12 V DC nominal; SP11 input 5–16 V; recommended 12 V 1 A adapter                   | 12 V adapter preferred by quickstart                    |
| Solar             | 12 V DC solar panel input; overview references RAK9154                             | Source must remain stable within 5–16 V                 |
| Batteries         | 2–4 × 3.6 V ER18505 4000 mAh Li-SOCl2, not included                                | Primary cells; never recharge                           |
| NB-IoT            | Optional RAK5860 interface module                                                  | Confirm ordered variant, SIM and coverage               |
| Protection        | 6 kV surge and 8 kV ESD                                                            | External surge protection may still be required         |
| Operating/storage | Operating −30 to +60 °C or −30 to +80 °C depending on table; storage −40 to +80 °C | Use the narrower operating figure pending clarification |
| Firmware          | v1.2.27 linked at review                                                           | Confirm latest before deployment                        |

| Hub mode    | Condition            | Min    | Typical | Max    |
| ----------- | -------------------- | ------ | ------- | ------ |
| Active TX   | 20 dBm, 3.6 V        | 110 mA | 120 mA  | 130 mA |
| Active RX   | TX off, RX on        | 7.5 mA | 8.55 mA | 15 mA  |
| Active idle | MCU awake, TX/RX off | 3.0 mA | 3.3 mA  | 3.6 mA |
| Sleep       | Sleep                | 13 µA  | 15 µA   | 20 µA  |

![RAK2560 Hub body dimensions](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/body-dimensions.png)

_Figure 3. Official Hub dimensions, 120 × 80 × 39 mm. Add connector clearance, bracket access and cable bend radius._

### Official Sensor Probe specifications

The Sensor Probe is a vented, IP67 cylindrical accessory with a 100 cm cable. It auto-identifies up to two WisBlock modules and uses an STM32L051C8 to send readings to the Hub. Its GORE vent equalises pressure; do not cover it with tape, insulation or paint.

| Parameter             | Official value                                               |
| --------------------- | ------------------------------------------------------------ |
| Controller            | STM32L051C8                                                  |
| Sensor capacity       | Up to two WisBlock modules; combinations A, B, C, AB, AC, BC |
| Interface             | One-wire UART, SP11, 100 cm cable                            |
| Dimensions/protection | 90 × 30 mm; IP67 body; GORE vent; UL/EN60950-22 design       |
| Supply                | 3.4–3.6 V from Hub SP11 pin 4                                |
| Current               | Active 3.2/3.5/3.6 mA; sleep 11/14/16 µA (min/typ/max)       |
| Temperature           | −30 °C min, +25 °C typ, +80 °C max in environmental table    |

| Code | Module            | Sensor IC | Measurements                        |
| ---- | ----------------- | --------- | ----------------------------------- |
| A    | RAK1901           | SHTC3     | Temperature and humidity            |
| B    | RAK1902           | KPS22HB   | Temperature and barometric pressure |
| C    | RAK1904           | LIS3DH    | 3-axis acceleration                 |
| AB   | RAK1901 + RAK1902 | Combined  | Temperature, humidity, pressure     |
| AC   | RAK1901 + RAK1904 | Combined  | Climate plus motion                 |
| BC   | RAK1902 + RAK1904 | Combined  | Pressure plus motion                |

An AB probe can display two temperature values because the RAK1901 and RAK1902 temperature sensors have different accuracy levels. That is expected. Choose and document which reading drives dashboards and alarms.

![RAK2560 Sensor Probe dimensions](https://images.docs.rakwireless.com/wisnode/rak2560/probe-datasheet/sensor-probe-dimensions.png)

_Figure 4. Official Sensor Probe dimensions, 90 × 30 mm. The cable and connector enlarge the installed envelope._

### Official Probe IO specifications

Probe IO converts industrial field signals to the Hub's one-wire UART. The official interface count is one RS-485 device, one SDI-12 device, one 4–20 mA device, two dry-contact digital outputs and one digital input. It is not a high-power switching module; use a rated interposing relay or contactor for mains or inductive loads.

| Parameter             | Official value                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------- |
| Controller            | STM32L051C8                                                                                   |
| Field interfaces      | 1 × RS-485, 1 × SDI-12, 1 × 4–20 mA, 2 × dry-contact DO, 1 × DI                               |
| Auxiliary supply      | 5 V / VIN / 24 V listed; summary 0.5 A conflicts with PCBA 24 V/1 A, 5 V/1 A and 3.3 V/150 mA |
| Hub connector         | SP11, 100 cm cable; external 12 V required on pin 1                                           |
| Dimensions/protection | 74 × 33 × 26 mm; IP67; UL/EN60950-22 design                                                   |
| Current               | Active 3.2/3.5/3.6 mA; sleep 40/60/90 µA (min/typ/max)                                        |
| Temperature           | −30 °C min, +25 °C typ, +80 °C max in environmental table                                     |

![RAK2560 Probe IO dimensions](https://images.docs.rakwireless.com/wisnode/rak2560/io-datasheet/probe-io-dimensions.png)

_Figure 5. Official Probe IO dimensions, 74 × 33 × 26 mm. Allow space for the gland, lid and wire bend radius._

### SP11 pinouts and connector rules

SP11 uses a keyed moulded plug and locking ring. The Hub side carries a 5–16 V input, ground, a reserved pin, a probe supply and one-wire UART. Sensor Probe and Probe IO do not use every pin identically. Pin 1 is no-connect on a Sensor Probe but is the external supply input on Probe IO; pin 4 must never be fed an external 12 V source.

| Pin | Hub function                              | Sensor Probe       | Probe IO                         |
| --- | ----------------------------------------- | ------------------ | -------------------------------- |
| 1   | Vin, 5–16 V input (12 V nominal)          | NC                 | Vin / external 12 V field supply |
| 2   | GND                                       | GND                | GND                              |
| 3   | Reserved                                  | Reserved           | Reserved                         |
| 4   | Vcc\_Probe: 3.3 V support / 3.4 V battery | Receives 3.4–3.6 V | Receives probe supply            |
| 5   | One-wire UART                             | One-wire UART      | One-wire UART                    |

![RAK2560 Hub SP11 pin definition](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/pin-definition.png)

_Figure 6. Official Hub SP11 pinout. Pin 1 is input power, pin 4 is probe power and pin 5 is data._

![RAK2560 Sensor Probe connector pin definition](https://images.docs.rakwireless.com/wisnode/rak2560/probe-datasheet/pin-definition.png)

_Figure 7. Official Sensor Probe connector. Pin 1 is no-connect and power arrives on pin 4._

The Probe IO datasheet also gives a device-side wiring convention for field interfaces: pin 1 is VIN/24 V, pin 2 is GND, pin 3 is NC, and pins 4/5 carry the signal pair. That table is for the field interface, not permission to wire a sensor directly into the Hub.

| Interface | Pin 1    | Pin 2 | Pin 3 | Pin 4    | Pin 5     |
| --------- | -------- | ----- | ----- | -------- | --------- |
| RS-485    | VIN/24 V | GND   | NC    | B−       | A+        |
| SDI-12    | VIN/24 V | GND   | NC    | NC       | Data      |
| 4–20 mA   | VIN/24 V | GND   | NC    | NC       | Signal in |
| DO        | VIN/24 V | GND   | NC    | DO0\_COM | DO0\_OUT  |
| DI        | VIN/24 V | GND   | NC    | DI\_COM  | DI        |

### Probe IO terminals and PCBA wiring

Field cables enter through the Probe IO gland and terminate on J1 or J6. Do not confuse terminal numbers with a sensor maker's wire colours.

| Terminal         | Name                  | Function                             |
| ---------------- | --------------------- | ------------------------------------ |
| J1-14/15         | 485\_A+ / 485\_B−     | RS-485 pair                          |
| J1-16/17         | UART1\_TX / UART1\_RX | MCU UART                             |
| J1-18/19, 21, 25 | GND                   | Ground                               |
| J1-20            | 4-20mA\_IN            | 4–20 mA input                        |
| J1-22/23/24      | GPIO1/2/3             | MCU GPIO                             |
| J1-26            | SDI-12\_IN            | SDI-12 data                          |
| J6-1/2           | DO0\_OUT / DO0\_COM   | Digital output 0                     |
| J6-3/4           | DO1\_OUT / DO1\_COM   | Digital output 1                     |
| J6-5/6           | DI / DI\_COM          | Digital input                        |
| J6-7             | DC3v3\_OUT            | 3.3 V auxiliary, 150 mA per table    |
| J6-10/11         | VIN / GND             | Adapter supply                       |
| J6-12/13         | DC24V / 5V0           | Auxiliary rails; table says 1 A each |

![RAK2560 Probe IO PCBA terminal layout](https://images.docs.rakwireless.com/wisnode/rak2560/io-datasheet/pcba-pin-definition.png)

_Figure 8. Official Probe IO J1 and J6 terminal positions. Confirm polarity and sensor voltage before tightening._

Because the sources disagree on aggregate current, do not design a 24 V, 1 A load from a 12 V, 1 A adapter without accounting for conversion and the unknown total rail budget. A 4–20 mA transmitter also needs adequate loop compliance voltage. Confirm the board revision, rail limits and thermal derating with RAKwireless, then measure the finished load.

### Power design, batteries and the Probe IO exception

The quickstart recommends a 12 V DC adapter. The Hub can also use a 12 V solar supply or 2–4 ER18505 3.6 V primary cells. The SP11 input is 5–16 V, so the source must stay inside that window at all temperatures and transmit pulses. The cells are Li-SOCl2, not rechargeable lithium-ion; do not attempt to charge them.

Probe IO changes the power architecture. Its controller receives the low-voltage probe rail on pin 4, but its field circuits require external 12 V on pin 1. A battery-only Hub may work with a low-power Sensor Probe and still fail completely with Probe IO. Use a mains adapter, regulated solar system or approved rechargeable 12 V supply, with low-voltage disconnect and surge protection as appropriate.

| Supply option           | Hub            | Sensor Probe | Probe IO            | Comment                                                     |
| ----------------------- | -------------- | ------------ | ------------------- | ----------------------------------------------------------- |
| 12 V, 1 A adapter       | Yes            | Yes          | Yes                 | Recommended for bench and mains sites                       |
| 12 V solar with storage | Yes, if stable | Yes          | Yes, if 12 V stable | Plan charge control and surge protection                    |
| 2–4 ER18505 cells       | Yes            | Yes          | **No**              | Battery-only use limited to supported low-power accessories |
| PoE/Ethernet            | No             | No           | No                  | Not a documented RAK2560 input                              |

### Package contents and procurement verification

No single complete packing list is published in the reviewed pages. Confirm every line item: Hub variant, region, optional RAK5860, Sensor Probe combination or Probe IO, 100 cm cable, extenders, splitters, wall/pole brackets, security screw, 12 V adapter, batteries and SIM. Batteries are explicitly not included.

| Item                                    | Why verify it                                                 |
| --------------------------------------- | ------------------------------------------------------------- |
| Hub and regional band                   | Determines radio, gateway and legal operation                 |
| Sensor Probe A/B/C/AB/AC/BC or Probe IO | Determines measurements, field wiring and power               |
| Cables, splitters and extenders         | The 100 cm probe cable rarely reaches the final location      |
| Mounting hardware                       | Hub and probe have different brackets; pole limit is 50–80 mm |
| 12 V supply and batteries               | Probe IO needs external 12 V; cells are not included          |
| RAK5860/SIM and certification           | NB-IoT is optional; certificate scope can read RAK2560C       |

### Installation sequence

1. **Survey the site.** Choose a radio-friendly Hub position, a representative probe location and a dry cable route. Keep the Hub away from walkways, standing water, heat sources and vehicle paths.
2. **Inspect and label.** Photograph serial numbers and check SP11 contacts, seals and cable length. Confirm the probe type and power source before opening anything.
3. **Fit the SIM and batteries, if used.** Remove the four Phillips screws on the rear cover, insert the SIM into its socket when NB-IoT is fitted, and fit 2–4 ER18505 cells with the negative end against the spring. Reinstall the rubber seal without twists and tighten the four screws evenly.

![RAK2560 battery fitting illustration](https://images.docs.rakwireless.com/wisnode/rak2560/installation/fitting-the-batteries.png)

_Figure 9. Official ER18505 installation illustration. Batteries are not included; observe holder polarity._

4. **Mount the Hub.** Drill with a 5 mm bit for wall anchors, or fix the bracket to a 50–80 mm pole with a steel strip. Slide the Hub tab into the bracket until it clicks, then fit the security screw. Larger pole strips are not included.
5. **Mount the Sensor Probe.** Use the probe bracket and two screws for a wall, or a steel strip for a pole. Keep the GORE vent clear, orient the cable downward and avoid direct heat sources.
6. **Wire Probe IO, if used.** Remove the lid with a Phillips screwdriver. Pass the field cable through the gland, land conductors on J1/J6 according to the sensor diagram, tighten the gland seal and close the lid. The terminal connection depends on the sensor type.

![RAK2560 Probe IO cable gland and terminal wiring](https://images.docs.rakwireless.com/wisnode/rak2560/installation/connecting-the-cable.png)

_Figure 10. Official Probe IO wiring illustration. The gland must seal on the cable jacket, not on loose individual cores._

7. **Connect the accessory.** Plug Sensor Probe or Probe IO directly into either SP11 port, or use approved extenders and splitters. A port supports up to four probes or Probe IO units; support the cable and form a drip loop at every joint.
8. **Connect power and inspect.** Do not power the Hub before sensors are connected. Verify 12 V nominal at the SP11 input and external 12 V for Probe IO, then check every gasket, gland, connector and bracket. Record the installation with photographs and cable labels.

### Configuration with WisToolBox

The official quickstart configures the Hub with **WisToolBox** over NFC and Bluetooth. Labels can vary with app/firmware version.

1. Install WisToolBox and enable NFC and Bluetooth. Some Android phones also require Location/GPS before BLE scanning; the quickstart says location information is not used or shared by the app.
2. Connect the probes first, then power the Hub. BLE advertising stops automatically if no connection is made within **30 seconds**, so start commissioning immediately after power-up.
3. Tap **SELECT DEVICE**, choose the RAK2560 Hub, hold the phone on the **N** NFC mark and press **CONNECT**. Keep the phone in place until the scan succeeds and synchronisation completes.
4. In **SENSOR HUB INFO**, record hardware, firmware, DevEUI, model, serial number and detected probe count.
5. In **LORA & LORAWAN PARAMETERS**, set Join mode and Active region, read AppEUI, AppKey and DevEUI, configure auto-join and ADR, register those credentials in the network server and press **Join network**.
6. In **SENSOR PROBE**, check Probe ID (1–250), hardware/firmware, model, sensor count and A/B/C combination. Confirm the physical module against the reported type.
7. Set sensor rules: change-triggered reporting, periodic uplink, interval (60–86,400 seconds), lower and upper thresholds. Document the units and the reference sensor for an AB two-temperature probe.
8. Confirm real uplinks and decoded values at the network server. If values are absent, check detection and power first; if values are implausible, inspect raw payload before changing the radio.

### RUI3 AT-command provisioning reference

The product quickstart uses WisToolBox fields rather than AT syntax. The current **RUI3 AT Command Manual** documents the following commands for RUI3 devices. Use real credentials, not these examples. EUIs and keys are MSB first; DevEUI/AppEUI are 16 hex digits and AppKey is 32. Malformed values can return `AT_PARAM_ERROR`.

```
AT+DEVEUI=1122334455667788
AT+DEVEUI?
AT+APPEUI=0102030405060708
AT+APPEUI?
AT+APPKEY=01020AFBA1CD4D20010230405A6B7F88
AT+APPKEY?
AT+NJM=1
AT+NJM?
AT+JOIN
AT+JOIN?
```

`AT+NJM=1` selects OTAA and `AT+NJM=0` ABP in the manual. Confirm the transport and command support for the installed RAK2560 firmware before automating; the quickstart remains the product-specific authority.

### Sensor rules and reporting behaviour

| Bit | Rule      | Meaning                                                            |
| --- | --------- | ------------------------------------------------------------------ |
| 0   | Alert     | Temporarily use minimum interval when below/above/between triggers |
| 1   | Below     | Send below lower threshold                                         |
| 2   | Above     | Send above upper threshold                                         |
| 3   | Periodic  | Send at the configured interval                                    |
| 4   | Between   | Send between thresholds                                            |
| 5   | Different | Send when data changes from the previous value                     |

`0x03` enables Alert plus Below. `0x08` enables Periodic only. `0x20` enables Different only. Enabling many rules can produce much more traffic than the nominal interval suggests, especially near a threshold.

### Payload format and decoder examples

RAK2560 uplinks use a compact TLV stream: one-byte channel ID, one-byte sensor type and fixed-length data. The sensor type is `IPSO_ID − 3200`; for temperature, `3303 − 3200 = 103 = 0x67`. The official repository contains the complete definitions and maintained decoders.

| Item                        | Type                 | Bytes  | Scale / note                                             |
| --------------------------- | -------------------- | ------ | -------------------------------------------------------- |
| Serial                      | `0x7E`               | 3      | Hex, MSB first                                           |
| Temperature                 | `0x67`               | 2      | Signed, 0.1 °C                                           |
| Humidity                    | `0x68`               | 1      | 1% RH in Probe IO/JSON; one Sensor Probe table says 0.1% |
| High-precision humidity     | `0x70`               | 2      | 0.1% RH                                                  |
| Pressure                    | `0x73`               | 2      | 0.1 hPa                                                  |
| Acceleration                | `0x71`               | 6      | 3 signed axes, 0.001 G each                              |
| Hub voltage                 | `0xBB`               | 2      | 0.01 V                                                   |
| Gravity X/Y/Z               | `0x1B`/`0x1C`/`0x1D` | 2 each | Signed, 1 mg                                             |
| Digital input/output/analog | `0x00`/`0x01`/`0x02` | 1/1/2  | On/off; analog 0.01 mA or V                              |
| Battery voltage/current/SOC | `0xBA`/`0xB9`/`0xB8` | 2/2/1  | 0.01 V, 0.01 A, percent in RAK9154 example               |

Official weather-station sample:

```
007E006F07 01BE0000 02BF0000 036700C6 047002E7 05732719
```

Decoded: serial `006f07`, wind speed `0 m/s`, direction `0°`, temperature `19.8 °C`, humidity `74.3% RH`, pressure `1000.9 hPa`.

Official RAK9154-on-Sensor-Hub sample:

```
007e00280c15ba04f116b9000017b8641867011819f300401af30001
```

Decoded: `12.65 V`, `0 A`, `100%`, `28.0 °C`, error `0x0040`, firmware `V00.01`. The RAK2560 page calls `0x0040` “no error,” while the RAK9154 bit table associates bit 6 with over-voltage protection. Treat that label as another source conflict.

The explanatory Python decoder below adapts the official weather-station example, is limited to the listed types and was **not executed for this review**. Production code should load a maintained type dictionary and preserve raw data.

```python
TYPE_TABLE = {
    0x7E: ("SSN", 3, 1, "", False),
    0x67: ("Temperature", 2, 0.1, "C", True),
    0x68: ("Humidity", 1, 1, "%RH", False),
    0x70: ("High-Precise-Humidity", 2, 0.1, "%RH", False),
    0x73: ("Barometer", 2, 0.1, "hPa", False),
    0xBE: ("Wind-Speed", 2, 0.01, "m/s", False),
    0xBF: ("Wind-Direction", 2, 1, "deg", False),
}

def decode(hex_string):
    raw = bytes.fromhex(hex_string)
    pos = 0
    result = {}
    while pos < len(raw):
        sensor_type = raw[pos + 1]
        name, size, scale, unit, signed = TYPE_TABLE[sensor_type]
        data = raw[pos + 2:pos + 2 + size]
        value = int.from_bytes(data, "big", signed=signed)
        result[name] = data.hex() if name == "SSN" else {
            "value": round(value * scale, 3), "unit": unit
        }
        pos += 2 + size
    return result

print(decode("007E006F0701BE000002BF0000036700C6047002E705732719"))
```

### Worked calculations with stated assumptions

The official pages do not publish a complete runtime, solar-harvest, far-end voltage or simultaneous Probe IO rail budget. The examples below are arithmetic only.

1. **Battery nameplate energy.** One ER18505 is 3.6 V × 4 Ah = 14.4 Wh. Four cells in the 3.6 V Hub arrangement give 57.6 Wh and 16,000 mAh; two cells give 28.8 Wh and 8,000 mAh. A 20% reserve on four cells reduces the planning figure to 46.1 Wh and 12,800 mAh before temperature or pulse derating.
2. **Duty-cycle current.** Assume 10 seconds at 120 mA every 15 minutes, 15 µA otherwise, ignoring RX/retries/sensors. Active fraction is 10/900 = 0.01111. Average current ≈ 120 × 0.01111 + 0.015 × 0.9889 = 1.35 mA, or 32.4 mAh/day. At 16,000 mAh this is about 494 days before derating; a 20% reserve gives about 395 days.
3. **Payload volume.** At a 900-second interval there are 96 uplinks/day. A 23-byte sample carries 2,208 application bytes/day. At 60 seconds, 1,440 uplinks/day carry 33,120 bytes/day. LoRaWAN headers, MIC, retries and network overhead are additional.
4. **Probe controller load.** Four probes at 3.5 mA typical controller current would draw about 14 mA on the low-voltage rail, before WisBlock sensor load. One 24 V, 20 mA transmitter adds 0.48 W on the field side. This does not establish available simultaneous rail power.
5. **Voltage drop.** With assumed loop resistance 0.2 Ω and load 0.2 A, Vdrop = 0.2 × 0.2 = 0.04 V. At 2 Ω it would be 0.4 V. These resistances are examples, not cable specifications. Measure the installed far-end voltage because no maximum chain length or official drop limit is published.

### Commissioning, acceptance and deployment scenarios

| Acceptance check       | Evidence to record                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------- |
| Mechanical and sealing | Bracket, security screw, gasket, gland, vent, SP11 lock and drip loops inspected    |
| Power                  | Source type, voltage at SP11 input and external 12 V for Probe IO                   |
| Detection              | Hub serial, firmware, Probe ID, hardware model, sensor count and combination        |
| Sensor plausibility    | Reading versus trusted reference or known contact state; both AB temperatures noted |
| Rules                  | Trigger change, interval, thresholds and uplinks counted at network server          |
| Radio                  | DevEUI/AppEUI/AppKey match, region, join mode and join result                       |
| Payload                | Raw hex retained alongside decoded value and dashboard field                        |

| Deployment                 | Arrangement                                           | Key caution                                                  |
| -------------------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| Outdoor weather station    | AB Sensor Probe, 12 V/solar Hub, elevated mast        | Shield from heat, keep vent clear, document two temperatures |
| Battery greenhouse logger  | A or AB Sensor Probe with ER18505 cells               | No Probe IO; measure real duty cycle                         |
| Tank or industrial monitor | Probe IO, external 12 V, RS-485/4–20 mA sensor        | Confirm third-party compatibility in writing                 |
| Soil or water site         | Probe IO with SDI-12 or analogue probe, external 12 V | Probe IO body does not protect an exposed sensor             |
| Dry-contact monitoring     | Probe IO DI/DO, 12 V supply                           | Use interposing relay for inductive or mains loads           |
| Bench commissioning        | Hub, one probe, 12 V adapter, WisToolBox              | Use correct regional radio settings                          |

### Maintenance and inspection

Inspect seals, glands, SP11 locking rings, brackets, vent, cables and solar panels at intervals set by exposure. Check that the external 12 V source remains within 5–16 V and that no Probe IO is running on batteries alone. Clear dust, leaves, ice, insects and vegetation from the Hub, probe and vent. Record battery installation date and voltage; replace primary cells with the specified ER18505 type and never recharge them. Review uplink gaps, drift, threshold chatter and join errors, and log every firmware, threshold or decoder change. Do not open factory-sealed radio or probe housings; only the documented Hub rear cover and Probe IO field lid are serviceable.

### Troubleshooting

| Symptom                              | Likely cause                                                            | Fix                                                                     |
| ------------------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Hub not visible in BLE scan          | 30-second advertising window expired; Bluetooth/NFC off; phone far away | Power-cycle, enable radios and select immediately                       |
| NFC connection fails                 | Case blocks NFC or wrong device selected                                | Remove case, enable NFC and retry on the N mark                         |
| No probe detected                    | Loose SP11, damaged cable, unpowered probe or wrong accessory           | Reseat, substitute known-good cable/probe, verify pin 4 supply properly |
| Probe IO has no readings             | No external 12 V, incorrect terminal or bad field wiring                | Verify SP11 pin 1 supply and sensor wiring against J1/J6                |
| Probe IO fails on battery-only Hub   | Official Probe IO note requires external 12 V                           | Add a regulated 12 V source; never back-feed pin 4                      |
| Temperature reads high               | Direct sun, probe near Hub or poor airflow                              | Move/shield probe and compare with reference                            |
| AB probe has two temperatures        | RAK1901/RAK1902 accuracy differs                                        | Document reference; not automatically a fault                           |
| Humidity scale wrong                 | `0x68` vs `0x70`, firmware or stale decoder                             | Inspect type code, use official decoder, compare with reference         |
| Frequent uplinks near threshold      | Multiple rule bits or Alert interval enabled                            | Review rule key, thresholds and server uplink count                     |
| Hub never joins                      | Region/credentials/gateway mismatch                                     | Compare DevEUI/AppEUI/AppKey, region and join mode                      |
| Gateway receives but dashboard empty | Network-server decoder or type definitions wrong                        | Decode raw hex first and update decoder                                 |
| Water inside enclosure               | Twisted gasket, loose gland, unlocked connector or crack                | Isolate power, dry, replace seals or damaged parts                      |
| Battery life short                   | Frequent TX/RX, join retries, cold temperature or sensor load           | Measure duty cycle, increase interval, inspect supply                   |
| Hub resets during TX                 | Weak cells, source droop or long cable                                  | Check voltage under load and reduce joints/load                         |
| DO will not switch load              | Contact rating exceeded or wrong COM/OUT pair                           | Use rated relay/contactor and verify terminals                          |

### Frequently asked questions

**Is the Hub a complete sensor?** No. Add a Sensor Probe or Probe IO; the Hub is the radio/controller.

**What is the difference between Sensor Probe and Probe IO?** Sensor Probe hosts up to two WisBlock environmental modules. Probe IO adapts RS-485, SDI-12, 4–20 mA, DI and DO signals.

**Can Probe IO run only from Hub batteries?** No. RAKwireless explicitly requires external 12 V DC for Probe IO and says it cannot operate on batteries.

**Can I connect a third-party sensor?** Other official pages describe Generic Probe IO integration, but one Probe IO footnote says custom/third-party sensors cannot connect. Obtain written compatibility confirmation for the exact sensor.

**How many probes fit?** Up to four Sensor Probes or Probe IO units per SP11 port using splitters, according to the installation guide. No maximum total cable length or aggregate power figure is published.

**Which batteries are used?** 2–4 ER18505 3.6 V 4000 mAh Li-SOCl2 primary cells, not included. Do not recharge them.

**Does it support solar and NB-IoT?** The Hub lists 12 V solar input and an optional RAK5860 NB-IoT module. Confirm the ordered variant, SIM, band and power stability.

**Why two temperatures on an AB probe?** RAK1901 and RAK1902 use different temperature sensors with different accuracy. Select one as the documented reference.

**How do I configure reporting?** WisToolBox exposes interval (60–86,400 s), periodic/change options and thresholds. The rules use the six bits documented above.

**Is it waterproof?** Hub is IP66; SP11 connectors, Sensor Probe and Probe IO bodies are IP67 when correctly sealed. That does not make a third-party sensing element waterproof.

### Downloads and technical documents

| Resource                        | Link                                                                                                                | Purpose                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| RAK2560 overview                | https://docs.rakwireless.com/product-categories/wisnode/rak2560/overview/                                           | Features, family description and RAK9154 reference         |
| RAK2560 quickstart              | https://docs.rakwireless.com/product-categories/wisnode/rak2560/quickstart/                                         | WisToolBox setup, rules and LoRaWAN registration           |
| RAK2560 installation guide      | https://docs.rakwireless.com/product-categories/wisnode/rak2560/installation-guide/                                 | SIM/battery fitting, mounts, splitters and Probe IO wiring |
| Hub datasheet                   | https://docs.rakwireless.com/product-categories/wisnode/rak2560/hub-datasheet/                                      | Hub pinout, power, RF, mechanical and environmental data   |
| Sensor Probe datasheet          | https://docs.rakwireless.com/product-categories/wisnode/rak2560/probe-datasheet/                                    | Probe dimensions, vent, modules and power                  |
| Probe IO datasheet              | https://docs.rakwireless.com/product-categories/wisnode/rak2560/probe-io-datasheet/                                 | Field interfaces, terminals and supply notes               |
| Payload decoder                 | https://docs.rakwireless.com/product-categories/wisnode/rak2560/payload-decoder/                                    | Type tables and official sample payloads                   |
| Firmware                        | https://downloads.rakwireless.com/LoRa/SensorHub/Firmware/RAK2560\_Latest\_Firmware.zip                             | Current firmware package linked by datasheet               |
| Standardized payload repository | https://github.com/RAKWireless/RAKwireless\_Standardized\_Payload                                                   | Complete maintained definitions and decoders               |
| CE certification                | https://downloads.rakwireless.com/LoRa/SensorHub/Certification/SensorHub\_RAK2560\_RAK2560C\_CE\_Certification.pdf  | Certificate named for RAK2560/RAK2560C                     |
| FCC certification               | https://downloads.rakwireless.com/LoRa/SensorHub/Certification/SensorHub\_RAK2560\_RAK2560C\_FCC\_Certification.pdf | FCC document                                               |
| ISED report                     | https://downloads.rakwireless.com/LoRa/SensorHub/Certification/SensorHub\_RAK2560\_RAK2560C\_ISED\_Report.pdf       | ISED report                                                |

### References and validation

This review used the official RAK2560 overview, quickstart, installation guide, Hub datasheet, Sensor Probe datasheet, Probe IO datasheet, payload-decoder page and published firmware, certification and standardized-payload links. RUI3 AT syntax was checked against the current RUI3 AT Command Manual rather than inferred from the product quickstart. No Hub, probe, gateway, sensor or power supply was installed, powered or tested. The third-party footnote, Probe IO current, operating temperature, humidity scale, RAK2560C certificate naming and RAK9154 error-bit label remain unresolved in the reviewed sources. The Python decoder is explanatory and was not executed.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK2470 Outdoor RS485 Modbus to LoRaWAN Converter](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK7431 WisNode Bridge Serial](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK7590 Field Tester Pad](rak-rak7590-lorawan-field-tester-tablet.md)
