---
keywords:
  - RAK19011
  - WisBlock dual IO base board
  - RAK19011 pinout
  - WisBlock power slot
  - RAK19011 Arduino setup
  - RAK19011 schematic
  - RAK19011 STEP model
  - RAK19012 RAK19014
  - WisBlock sensor slot mapping
description: >-
  RAK19011 WisBlock dual IO base board: power module selection, all connector
  pinouts, slot conflicts, assembly, Arduino and PlatformIO setup, CAD,
  schematics and diagnostics.
---

# RAK19011 WisBlock Dual IO Base: Power Modules, Pinout and Assembly

{% hint style="info" %}
[**View RAKwireless RAK19011 Dual IO Base Board with Power Slot on OpenELAB**](https://openelab.io/products/rakwireless-wisblock-dual-io-base)

**Model:** RAK19011 · **OpenELAB SKU:** `Rak-110087` · **Scope:** bare modular base board; Core, Power and expansion modules are separate selections.
{% endhint %}

### Product overview

The RAK19011 is the 60 × 67 mm WisBlock carrier for systems requiring two I/O modules, six sensor positions and a separately selected power supply. It provides a mechanical mounting surface and routes the buses of the installed WisBlock Core to expansion connectors. Unlike the RAK19001 and RAK19007, the RAK19011 does not have an integral USB, battery or solar input: a compatible WisBlock Power module is mandatory. The base does not run firmware independently.

![RAK19011 front and rear PCB layout](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/rak19011-front-back-overview.png)

_RAK19011 front and rear PCB layout. Source: RAKwireless official documentation._

![RAK19011 system block diagram, MCU buses and module slots](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/rak19011-block-diagram.png)

_RAK19011 system block diagram, MCU buses and module slots. Source: RAKwireless official documentation._

Use this guide to design a multi-sensor node, select a power module, map shared pins, assemble the connectors without damaging them, and obtain a serial and I²C checkpoint before deploying radio or application code. [Official overview](https://docs.rakwireless.com/product-categories/wisblock/rak19011/overview/) · [Official datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19011/datasheet/).

### Applications and selection

| Application                 | Example configuration                                                     | Engineering constraint                                                                                                                    |
| --------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Environmental station       | RAK4631 + RAK19012 + compatible temperature/humidity and pressure sensors | Check I²C addresses, battery charging limits, sensor warm-up time and enclosure ventilation.                                              |
| Agricultural telemetry      | Core + RAK13010 SDI-12 module + separately compatible I/O module          | SDI-12 consumes GPIO pins; both I/O connectors share signals. See [RAK13010 SDI-12 reference](rak-rak13010-sdi-12-wisblock-interface.md). |
| Long-life primary-cell node | RAK19014 or RAK19015 plus compatible low-power Core                       | No charging circuit; verify cell voltage under transmit peaks and idle current.                                                           |
| Industrial DC-powered node  | RAK19016 plus suitable Core and sensor(s)                                 | 5–24 V DC at power module only; never apply to WisConnector signals.                                                                      |
| PoE-powered remote node     | RAK19017 + suitable Core                                                  | PoE supplies energy only, not Ethernet data.                                                                                              |
| Development bench           | RAK19012 and RAK4631 Arduino                                              | USB programming/debug through the Power module; add one sensor at a time.                                                                 |

Choose RAK19011 instead of RAK19001 if the power architecture must be modular, or instead of RAK19009/RAK19010 if six sensor slots and two I/O slots are needed. RAK19001 is also dual-I/O but has integral power interfaces. RAK19007 is the separate base used in the GNSS tracker; it is not the RAK19011. Connector count is not equivalent to independent buses.

### Specifications

| Parameter                                | RAK19011                                                                                          |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- |
| PCB dimensions                           | 60 × 67 mm (mechanical drawings below)                                                            |
| CPU slots                                | 1 × 40-pin Core connector                                                                         |
| Power slots                              | 1 × 40-pin Power connector                                                                        |
| I/O slots                                | 2 × 40-pin, common bus and signal routing                                                         |
| Sensor slots                             | 6 × 24-pin, A–D nominal standard size; E–F double-size                                            |
| Exposed headers                          | 40 contacts in 2.54 mm pitch Core headers; dedicated UART and I²C access                          |
| Signals                                  | I²C1/2, UART0/1, SPI, GPIO, ADC, USB, RESET, BOOT; availability depends on Core                   |
| User control                             | SW1 programmable push button; compatible Core required                                            |
| Nominal 3V3 rail                         | Provided via selected Power module                                                                |
| Switched 3V3\_S                          | Controlled via Core IO2                                                                           |
| Absolute stress limit on WisConnector IO | −0.3 V to VDD + 0.3 V; not a recommended operating range                                          |
| ESD rating (datasheet)                   | 2,000 V; no system enclosure ESD immunity implied                                                 |
| Standard operating temperature           | −35 to +75 °C, typical +25 °C                                                                     |
| Extended operating temperature           | −40 to +80 °C, typical +25 °C                                                                     |
| Storage                                  | −40 to +80 °C                                                                                     |
| Base leakage, manufacturer reported      | approximately 2 µA without modules                                                                |
| Example system sleep                     | approximately 10 µA with Core and compatible sleeping modules                                     |
| Example LoRa transmit current            | up to approximately 130 mA as reported in base datasheet; actual radio and other loads can differ |

Source for electrical, mechanical and environmental parameters: [RAK19011 datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19011/datasheet/). Current examples are not guaranteed across the six Power module alternatives or arbitrary module combinations. Apply the most restrictive specification among installed modules; the bare board ratings are not a rating for a finished cabinet.

### Hardware and connections

#### Identify every slot and header

![RAK19011 labelled Core, Power, IO and sensor slots plus headers](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/rak19011-interface.png)

_RAK19011 labelled Core, Power, IO and sensor slots plus headers. Source: RAKwireless official documentation._

![J19 and J20 Core pin breakout labels](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/j19-j20_label.png)

_J19 and J20 Core pin breakout labels. Source: RAKwireless official documentation._

![J18 and J21 dedicated UART and I2C header labels](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/j18-j21_label.png)

_J18 and J21 dedicated UART and I2C header labels. Source: RAKwireless official documentation._

The manufacturer datasheet calls the Core breakout headers J19/J20 in the heading and drawing but names J10/J15 in its prose. Use the PCB revision silkscreen and labelled figure, checked against the schematic, before attaching individual jumper leads. Do not infer a header's pin order from a similar base. J18 and J21 are the dedicated serial-bus access headers. SW1 goes to Core SW1; the Core datasheet and BSP determine the pin alias and pull state.

#### Select a compatible Power module before connecting voltage

| Power module                                                                                      | Source and purpose                                                       | Development access                        | Important boundary                                                                        |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------- | ----------------------------------------------------------------------------------------- |
| [RAK19012](https://docs.rakwireless.com/product-categories/wisblock/rak19012/overview/)           | USB, rechargeable LiPo, solar charging                                   | USB-C                                     | Charger present; use approved rechargeable cell only.                                     |
| [RAK19013](https://docs.rakwireless.com/product-categories/wisblock/rak19013/installation-guide/) | Rechargeable LiPo and solar, no USB                                      | RAK5804 for USB programming               | Select if access to onboard USB is undesirable.                                           |
| [RAK19014](rak-rak19014-wisblock-usb-battery-power-module.md)                                     | Battery, high-efficiency 3.3 V switching regulator, USB                  | USB-C                                     | No charging circuit; read the power board datasheet for allowed battery and USB behavior. |
| [RAK19015](https://docs.rakwireless.com/product-categories/wisblock/rak19015/installation-guide/) | Battery, no USB                                                          | RAK5804                                   | No built-in programming USB; check its battery range.                                     |
| [RAK19016](https://docs.rakwireless.com/product-categories/wisblock/rak19016/installation-guide/) | 5–24 V DC terminal, rechargeable LiPo backup/charging                    | RAK5804                                   | External supply goes only to the rated terminal, not VBAT/3V3.                            |
| [RAK19017](https://docs.rakwireless.com/product-categories/wisblock/rak19017/overview/)           | IEEE 802.3af PoE, 36–57 V input, 5 V converted output, up to 9 W at port | Separate Core-compatible programming path | RJ45 is power only. Do not treat it as an IP networking interface.                        |

Select the Power module before designing the enclosure. Consult its own current limit, startup behavior, charge termination, battery and connector specifications. No power board is implied by a bare-board purchase. Power-source switching, protection and charging belong to the specific module, not the RAK19011. The [WisBlock family overview](https://docs.rakwireless.com/product-categories/wisblock/) identifies the compatible modular power architecture.

#### Complete 40-pin connector pinout: Core, Power and IO A/B

![40-pin Core and Power WisConnector numbering and orientation](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/12.mcu-module-connector.png)

_40-pin Core and Power WisConnector numbering and orientation. Source: RAKwireless official documentation._

![40-pin IO connector number orientation](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/io-connector.png)

_40-pin IO connector number orientation. Source: RAKwireless official documentation._

The following cross-reference aligns connector **position numbers**, not MCU GPIO numbers. An installed Core can assign GPIO aliases differently. The IO A and IO B electrical mappings are identical; devices plugged into them can contend for signals. NC means not connected. Source: [datasheet connector definitions](https://docs.rakwireless.com/product-categories/wisblock/rak19011/datasheet/).

| Pin | Core             | Power     | I/O A & B |
| --: | ---------------- | --------- | --------- |
|   1 | VBAT             | VBAT      | VBAT      |
|   2 | VBAT             | VBAT      | VBAT      |
|   3 | GND              | GND       | GND       |
|   4 | GND              | GND       | GND       |
|   5 | 3V3              | 3V3       | 3V3       |
|   6 | 3V3              | 3V3       | 3V3\_S    |
|   7 | USB+             | USB+      | USB+      |
|   8 | USB−             | USB−      | USB−      |
|   9 | VBUS             | VBUS      | VBUS      |
|  10 | SW1              | VBUS      | SW1       |
|  11 | TXD0             | NC        | TXD0      |
|  12 | RXD0             | NC        | RXD0      |
|  13 | RESET            | RESET     | RESET     |
|  14 | LED1             | LED1      | LED1      |
|  15 | LED2             | LED2      | LED2      |
|  16 | IO8 / LED3       | NC        | LED3      |
|  17 | VDD              | 3V3       | VDD       |
|  18 | VDD              | 3V3       | VDD       |
|  19 | I2C1\_SDA        | I2C1\_SDA | I2C1\_SDA |
|  20 | I2C1\_SCL        | I2C1\_SCL | I2C1\_SCL |
|  21 | AIN0 / ADC\_VBAT | AIN0      | AIN0      |
|  22 | AIN1             | AIN1      | AIN1      |
|  23 | BOOT0            | NC        | NC        |
|  24 | IO7              | NC        | NC        |
|  25 | SPI\_CS          | SPI\_CS   | SPI\_CS   |
|  26 | SPI\_CLK         | SPI\_CLK  | SPI\_CLK  |
|  27 | SPI\_MISO        | SPI\_MISO | SPI\_MISO |
|  28 | SPI\_MOSI        | SPI\_MOSI | SPI\_MOSI |
|  29 | IO1              | NC        | IO1       |
|  30 | IO2              | NC        | IO2       |
|  31 | IO3              | NC        | IO3       |
|  32 | IO4              | NC        | IO4       |
|  33 | TXD1             | NC        | TXD1      |
|  34 | RXD1             | NC        | RXD1      |
|  35 | I2C2\_SDA        | I2C2\_SDA | I2C2\_SDA |
|  36 | I2C2\_SCL        | I2C2\_SCL | I2C2\_SCL |
|  37 | IO5              | IO5       | IO5       |
|  38 | IO6              | IO6       | IO6       |
|  39 | GND              | GND       | GND       |
|  40 | GND              | GND       | GND       |

Critical distinctions:

* Pins 1–2 VBAT and pin 9 VBUS are different power domains. USB VBUS is 5 V at the IO connector; do not connect VBUS to a battery.
* Pin 6 on the IO connectors is switched 3V3\_S rather than the always-on 3V3 available on pin 5. On the Core connector both positions are 3V3.
* Core and IO pins 17/18 are VDD, as defined by the selected Core. Power pins 17/18 are 3V3. VDD is not automatically tolerant of external 5 V.
* SW1 (pin 10) is a user button signal on supported Core models such as RAK4631/RAK4631-R and RAK11200. Power pin 10 is VBUS instead; never swap modules between a similarly shaped slot.
* Core pin 23 BOOT0 is a startup configuration signal for applicable Core models, not a generic sensor GPIO; use the exact bootloader instructions. IO pins 23–24 are NC.
* Core pin 16 is labelled IO8 in the summary but LED3 in the detailed table. Core pin 21 is AIN0 in the map and ADC\_VBAT in the explanatory table; UART1 TXD1 description repeats RX by mistake. Verify Core-specific definition and schematic before driving any of these pins. Core pin 24 IO7 is described as not connected in the datasheet. Do not assume an external function from the name alone.
* I2C lines are open-drain bus signals: verify the selected modules' pull-ups and logic voltage. SPI MISO is shared, and the default SPI\_CS is shared on many slots. Ensure only the addressed SPI device drives MISO. UART TX/RX routes are shared point-to-point signals, not an automatically addressable multidrop bus.
* RESET is not an arbitrary digital output; USB+/− are differential data lines, not general-purpose IO. LEDs 1–3 refer to signal functions, not guaranteed onboard indicators on every module.

#### Complete 24-pin sensor slot map (A–F)

![24-pin sensor WisConnector pin-number orientation](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/13.wissensor-module-connector.png)

_24-pin sensor WisConnector pin-number orientation. Source: RAKwireless official documentation._

Power and common serial signals do not vary by slot, but alternate UART and GPIO connections do. This table pairs the printed position number with each slot's base signal. Source: [RAK19011 sensor connector tables](https://docs.rakwireless.com/product-categories/wisblock/rak19011/datasheet/).

| Pin | A         | B         | C         | D         | E         | F         |
| --: | --------- | --------- | --------- | --------- | --------- | --------- |
|   1 | TXD0      | NC        | NC        | NC        | TXD0      | TXD1      |
|   2 | GND       | GND       | GND       | GND       | GND       | GND       |
|   3 | SPI\_CS   | SPI\_CS   | SPI\_CS   | SPI\_CS   | SPI\_CS   | SPI\_CS   |
|   4 | SPI\_CLK  | SPI\_CLK  | SPI\_CLK  | SPI\_CLK  | SPI\_CLK  | SPI\_CLK  |
|   5 | SPI\_MISO | SPI\_MISO | SPI\_MISO | SPI\_MISO | SPI\_MISO | SPI\_MISO |
|   6 | SPI\_MOSI | SPI\_MOSI | SPI\_MOSI | SPI\_MOSI | SPI\_MOSI | SPI\_MOSI |
|   7 | I2C1\_SCL | I2C1\_SCL | I2C1\_SCL | I2C1\_SCL | I2C1\_SCL | I2C1\_SCL |
|   8 | I2C1\_SDA | I2C1\_SDA | I2C1\_SDA | I2C1\_SDA | I2C1\_SDA | I2C1\_SDA |
|   9 | VDD       | VDD       | VDD       | VDD       | VDD       | VDD       |
|  10 | IO2       | IO1       | IO4       | IO6       | IO3       | IO5       |
|  11 | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    |
|  12 | IO1       | IO2       | IO3       | IO5       | IO4       | IO6       |
|  13 | NC        | NC        | NC        | NC        | NC        | NC        |
|  14 | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    | 3V3\_S    |
|  15 | NC        | NC        | NC        | NC        | NC        | NC        |
|  16 | VDD       | VDD       | VDD       | VDD       | VDD       | VDD       |
|  17 | NC        | NC        | NC        | NC        | NC        | NC        |
|  18 | NC        | NC        | NC        | NC        | NC        | NC        |
|  19 | NC        | NC        | NC        | NC        | NC        | NC        |
|  20 | NC        | NC        | NC        | NC        | NC        | NC        |
|  21 | NC        | NC        | NC        | NC        | NC        | NC        |
|  22 | NC        | NC        | NC        | NC        | NC        | NC        |
|  23 | GND       | GND       | GND       | GND       | GND       | GND       |
|  24 | RXD0      | NC        | NC        | NC        | RXD0      | RXD1      |

Pin 10/12 are the two slot-specific digital pins. If IO2 is in use for switched 3.3 V control, do not independently use that net as an interrupt; note the manufacturer warning about GPIO interrupt use with 3V3\_S. UART0 is exposed in A/E, UART1 in F; B/C/D have no UART pair on their sensor connectors. A module physically fitting in a sensor slot is therefore not proof of function. E/F have double-size mechanical space. Check sensor dimensions, mounting holes and enclosure interference (including adjacent module overhang).

#### Resolve pin and bus conflicts

1. Record each module and intended slot on a worksheet.
2. Open the [WisBlock IO Pin Mapping Tool instructions](https://learn.rakwireless.com/hc/en-us/articles/26743306645143-How-To-Use-the-WisBlock-IO-Pin-Mapping-Tool); select the exact base and Core, then select expansion modules. Compare indicated conflicts with individual product sheets.
3. For an I²C device, compare actual addresses and optional address jumpers. If addresses collide, reconfigure the supported address, use a supported I²C mux or change the module; a different mechanical slot alone does not create a separate I²C bus.
4. For UART, check lines, pin aliases, baud, direction and voltage. Only one transmitter may drive a shared MCU RX line at a time.
5. For SPI, identify independent chip-select routing before adding a second device. If both use the same CS, do not start simultaneous operation.
6. Reserve IO2 for switched sensor power; use IO4/5/6 only after verifying all consumers. For example, the RAK13010 Arduino example uses WB\_IO4 as output enable, WB\_IO5 for RX, WB\_IO6 for TX, and WB\_IO2 to enable power. Plugging that board in either I/O connector does not automatically free those pins for another module.
7. Check module consumption at startup and sleep. Inter-module back-power through signals can defeat the switched rail. Never enable an unpowered peripheral via signal injection.

Example planning worksheet (illustration, not a compatibility certification):

| Design element | Need                  | Conflict to check                                      |
| -------------- | --------------------- | ------------------------------------------------------ |
| Power          | RAK19012 USB/charger  | 3V3 source, battery and solar compatibility            |
| Core           | RAK4631 Arduino       | BSP, antennas, USB data, Core aliases                  |
| Sensor A       | I²C sensor            | I²C1 address, IO1 and IO2 optional interrupt           |
| Sensor C       | Additional I²C sensor | I²C1 address, IO3/IO4 use                              |
| IO A           | RAK13010              | IO4/5/6 and switched rail; 12 V sensor supply          |
| IO B           | Initially empty       | Only add after conflict and power budgets are verified |

#### Mechanical drawings, connector footprint and schematics

![RAK19011 board dimensions and mounting geometry](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/board-dimension.png)

_RAK19011 board dimensions and mounting geometry. Source: RAKwireless official documentation._

![RAK19011 manufacturer mechanical PCB drawing](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/rak19001-pwb.png)

_RAK19011 manufacturer mechanical PCB drawing. Source: RAKwireless official documentation._

![WisConnector PCB land pattern and footprint recommendations](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/fxxs1003k6m.png)

_WisConnector PCB land pattern and footprint recommendations. Source: RAKwireless official documentation._

Use the original STEP models and dimensional drawings for CAD, not an image scaled from a display. The second drawing is linked by the RAK19011 datasheet under a filename containing RAK19001; check actual drawing callouts against your delivered PCB and the RAK19011 STEP model before fabricating an enclosure. The M1.2 press-fit standoff datasheet below covers fastener integration.

![RAK19011 official schematic sheet 1](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/schematic1.png)

_RAK19011 official schematic sheet 1. Source: RAKwireless official documentation._

![RAK19011 official schematic sheet 2](https://images.docs.rakwireless.com/wisblock/rak19011/datasheet/schematic2.png)

_RAK19011 official schematic sheet 2. Source: RAKwireless official documentation._

Follow both schematic sheets when tracing power nets or GPIO conflicts. A bare RAK19011 is not rated as a finished waterproof product; design insulation, cable retention and ingress protection for the environment.

### Software and development resources

RAK19011 is a carrier, so the development tools and board target are selected for its Core. Example below uses a RAK4631 with Arduino firmware, not a RAK4631-R with RUI3. Review the [OpenELAB RAK4631 Arduino guide](rak-rak4631-wisblock-lpwan-module-arduino.md) for board setup, bootloader and radio examples. Official [software configuration](https://docs.rakwireless.com/product-categories/wisblock/rak19011/software-configuration/) lists Arduino and PlatformIO. Common WisBlock examples are identified for RAK4631, RAK11200 and RAK11310; individual sensor libraries and radio features still depend on the Core.

**Arduino IDE**

1. Install Arduino IDE from the [official Arduino site](https://www.arduino.cc/en/software).
2. Follow RAK's [Arduino BSP installation guide](https://docs.rakwireless.com/Knowledge-Hub/Learn/Installation-of-Board-Support-Package-in-Arduino-IDE?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=rakwireless_arduino_bsp). Use the board-manager index from the [BSP repository](https://github.com/RAKWireless/RAKwireless-Arduino-BSP-Index), choose the package and board for the exact Core, install the required module libraries.
3. Connect the USB-capable Power module with a data cable. Select the Core board and detected port. Compile a minimal sketch before adding complex module examples.
4. Examples can be opened from File → Examples after installing the BSP and appropriate library, or from the [WisBlock examples repository](https://github.com/RAKWireless/WisBlock/tree/master/examples). Record installed package versions and build log.

**PlatformIO**

1. Install PlatformIO in VS Code; use the [official BSP installation workflow](https://docs.rakwireless.com/Knowledge-Hub/Learn/Board-Support-Package-Installation-in-PlatformIO?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=platformio_bsp_installation_guide).
2. Open the example project corresponding to your Core in the [RAK PlatformIO directory](https://github.com/RAKWireless/WisBlock/tree/master/PlatformIO).
3. Inspect the environment, board, library dependencies and upload protocol in platformio.ini. Do not use another MCU's environment.
4. Build, upload, then monitor. Set monitor\_speed to match Serial.begin in the application's firmware. From a properly configured project directory the standard commands are:

```bash
pio run
pio run -t upload
pio device monitor
```

The last two commands interact with real hardware; confirm the selected port and keep attached output devices disconnected during the first upload. For a USB-less Power module, use the exact compatible programming interface, e.g. the RAK5804 when specified by the Power module's installation guide.

### Getting started: mechanical assembly and first sensor bus result

#### What you need

* RAK19011 PCB, screws and standoffs; storefront package lists 26 M1.2 × 3 screws and five M2.5 × 4 screws.
* RAK4631 Arduino Core, corresponding antenna(s) if radio is subsequently enabled, a RAK19012 Power module, USB-C data cable and a computer.
* Optional one documented I²C sensor module, with its example and expected I²C address.
* ESD-safe work surface, suitable screwdriver, inspection light and a regulated supply appropriate for the Power module. No battery or high-energy external supply is necessary for this USB bench example.

{% hint style="warning" %}
Disconnect USB, battery, solar, PoE and external DC before installing or removing any WisBlock module. Ensure you have the correct power slot, not a 40-pin I/O slot. Stop if a connector is bent, a PCB is tilted, polarity is uncertain or a rail becomes hot.
{% endhint %}

#### Attach a WisConnector correctly

The official installation guide shows the alignment, engagement and separation techniques for the small board-to-board connectors. Use the following visual checklist.

![Notation for attachment force and direction](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/1.arrows.png)

_Notation for attachment force and direction. Source: RAKwireless official documentation._

1. Align the male and female halves gently, with the long sides parallel. ![Align the connector without forcing it](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/2.alignment.png)

_Align the connector without forcing it. Source: RAKwireless official documentation._

2. Slightly tilt one end, below 20°, engage the other end without force, then level the header. ![Guide the header into the corresponding socket](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/3.header-to-socket.png)

_Guide the header into the corresponding socket. Source: RAKwireless official documentation._

![Check both connector halves are correctly matched before pressing](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/4.header-matched.png)

_Check both connector halves are correctly matched before pressing. Source: RAKwireless official documentation._

3. Press evenly across the connector until it seats. Do not lever against one side. ![Even pressure brings the mating halves into engagement](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/5.buckle-the-head.png)

_Even pressure brings the mating halves into engagement. Source: RAKwireless official documentation._

![Incorrect uneven pressure can damage the connector](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/6.uneven-forces.png)

_Incorrect uneven pressure can damage the connector. Source: RAKwireless official documentation._

4. Visually check parallelism and full seating. If seating is uneven, gently correct alignment; if it will not engage smoothly, separate and start over. ![Fully seated connector, parallel on both sides](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/7.buckle-header-to-socket.png)

_Fully seated connector, parallel on both sides. Source: RAKwireless official documentation._

![Incomplete seating is not acceptable](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/8.not-parallel.png)

_Incomplete seating is not acceptable. Source: RAKwireless official documentation._

#### Install Core, Power, Sensor and I/O

1. With all supplies removed, identify the CPU slot. Seat and secure the Core with the required M1.2 × 3 screws. ![Core and Power slot assembly illustration in the manufacturer installation guide](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/rak19001-core-assembly.png)

_Core and Power slot assembly illustration in the manufacturer installation guide. Source: RAKwireless official documentation._

2. Identify the separately labelled Power slot. Seat and fix the selected Power module with the module-specific fasteners. Do not substitute a generic I/O board.
3. Fit the selected sensor in a compatible A–F slot and use its specified M1.2 × 3 screw. Confirm it does not overlap another board. ![Installing WisBlock sensor modules in the sensor slots](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/rak19001-sensor-assembly.png)

_Installing WisBlock sensor modules in the sensor slots. Source: RAKwireless official documentation._

4. Fit any I/O board only after pin-conflict analysis. The manual specifies three M1.2 × 3 screws for its I/O module installation. ![Installing a WisBlock IO board on the RAK19011](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/rak19001-io-assembly.png)

_Installing a WisBlock IO board on the RAK19011. Source: RAKwireless official documentation._

5. Inspect clearances under the PCB and install the base in an appropriate nonconductive or spaced mounting system. Check all screws are snug without imposing torque not specified by the manufacturer.
6. Connect the RAK19012 USB data cable only, then confirm USB enumeration. If there is smoke, heat, smell or repeated resets, disconnect immediately and inspect.

#### First firmware result: serial heartbeat and I²C address scan

Use RAK4631 Arduino BSP, RAK19012 USB data connection, and one compatible I²C1 sensor. The following OpenELAB diagnostic deliberately does not start the radio, drive external actuators or write to sensor registers; it enables the documented switched sensor rail and scans standard 7-bit I²C addresses. A successful acknowledgment proves the bus can address a device, not that sensor values are valid. Other Core targets require their own aliases and I²C implementation.

```cpp
#include <Arduino.h>
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  const unsigned long start = millis();
  while (!Serial && millis() - start < 5000) delay(10);
  pinMode(WB_IO2, OUTPUT);
  digitalWrite(WB_IO2, HIGH);
  delay(500); // Increase if the installed sensor requires longer startup.
  Wire.begin();
  Serial.println("RAK19011 / RAK4631: I2C1 scan");
  unsigned found = 0;
  for (uint8_t addr = 0x08; addr <= 0x77; ++addr) {
    Wire.beginTransmission(addr);
    uint8_t status = Wire.endTransmission();
    if (status == 0) {
      Serial.print("ACK at 0x");
      if (addr < 0x10) Serial.print("0");
      Serial.println(addr, HEX);
      ++found;
    }
  }
  Serial.print("Responding addresses: ");
  Serial.println(found);
}

void loop() {
  delay(1000);
  Serial.println("alive");
}
```

**Expected result:** serial monitor at 115200 baud displays the scan header and repeated heartbeat followed by the responding address count. With no I²C sensor it may report zero (other attached devices can respond); with one sensor, compare its acknowledged address with its datasheet. Once it matches, open that exact sensor's official example to read physical measurements. Do not interpret addresses as model identity when multiple sensors share them. Compilation and hardware execution of this diagnostic were not performed by OpenELAB during this documentation update.

#### Validate the complete build

Add only one new module at a time, power off before each addition, rerun the serial and bus diagnostic as appropriate, then run its exact example. Check absence of unexpected resets, state changes on other devices or changes in sleep current. Record the module revisions, slot map, supply and firmware version together. If the project includes LoRaWAN, first use the RAK4631 radio-specific guide to configure the legal regional plan and establish a single uplink. Do not transmit without the correct antenna system.

#### Low-power verification and energy budgeting

The RAK19011's published leakage and example sleep current are not a battery-life estimate. For a measured duty cycle, compute average current:

`I_avg = (I_active × t_active + I_sleep × t_sleep) / T`.

Example: a hypothetical measured node spends 2 s at 130 mA and 298 s at 0.010 mA per 300 s. Average current ≈ 0.877 mA; a nominal 2,000 mAh battery would yield approximately 95 days in an ideal linear model before derating. This excludes converter loss, sensor warm-up, retransmissions and battery temperature/self-discharge. It is not performance data for the RAK19011.

Measure the whole node from its intended source (not just the Core), with the USB cable disconnected and the selected Power module configured. Allow the radio and sensors to enter sleep. If current is high, inspect sensor standby mode and switched 3V3\_S, peripheral back-power and Power module quiescent current. Check transmit-current peaks and brownout, since an average-current reading can hide them.

#### Detach modules safely

Power off and remove all sources. Remove the screws first; check the silkscreen for the proper lifting location. Separate with even upward force instead of twisting the PCB.

![Remove the retaining screws before detaching](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/rak19001-unscrew.png)

_Remove the retaining screws before detaching. Source: RAKwireless official documentation._

![Observe the detaching area marked on the PCB](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/17.detaching-silkscreen.png)

_Observe the detaching area marked on the PCB. Source: RAKwireless official documentation._

![Detach the connector evenly in parallel](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/9.detach-header.png)

_Detach the connector evenly in parallel. Source: RAKwireless official documentation._

![Avoid uneven long-side lifting](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/10.wrong-way-of-detaching.png)

_Avoid uneven long-side lifting. Source: RAKwireless official documentation._

![Avoid rotation during short-side release](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/11.dont-rotate.png)

_Avoid rotation during short-side release. Source: RAKwireless official documentation._

![Never concentrate force at one corner](https://images.docs.rakwireless.com/wisblock/rak19001/quickstart/12.dont-apply-force.png)

_Never concentrate force at one corner. Source: RAKwireless official documentation._

![Use the indicated PCB location to release the WisBlock module](https://images.docs.rakwireless.com/wisblock/rak19011/quickstart/18.detaching-module.png)

_Use the indicated PCB location to release the WisBlock module. Source: RAKwireless official documentation._

Do not use a sharp conductive pry tool against powered or densely populated boards. Reinspect the connector before reassembly. [Complete illustrated installation guide](https://docs.rakwireless.com/product-categories/wisblock/rak19011/installation-guide/).

### Troubleshooting and FAQs

| Symptom                                      | Ordered diagnosis and recovery                                                                                                                                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAK19011 seems unpowered                     | Verify a compatible Power module is installed in the Power slot, not IO. Check its rated source/connector and polarity, then inspect 3V3 using module-specific guidance. Remove all peripheral boards before retry. |
| No USB COM port                              | Base has no integrated USB. Verify module supports USB data (e.g. RAK19012), cable is data-capable, Core installed, correct port/driver. USB-less models need a documented programming path such as RAK5804.        |
| Serial port disappears after upload          | Wait for Core reset and re-enumeration, reselect the port, inspect bootloader instructions for exact Core firmware. Do not flash another Core image.                                                                |
| Sensor absent after I²C scan                 | Confirm A–F slot, exact bus and SDA/SCL routing, IO2 enables 3V3\_S, warm-up delay and address; inspect mount. Test just one sensor.                                                                                |
| Two devices work separately but not together | Compare I²C addresses, SPI CS, UART lines, pins 10/12 and IO module assignments; remove conflicts. Use the pin-mapping tool and schematic.                                                                          |
| UART sensor works in A but not D             | A has TXD0/RXD0 at 1/24; D does not. Select the slot that supplies the required UART and GPIO. F provides UART1 and E UART0.                                                                                        |
| Wake-ups fail or sensor power flickers       | IO2 is the switched-rail enable; ensure another module does not use it as a competing GPIO. Check firmware warm-up and sleep configuration.                                                                         |
| Unstable brownout during transmission        | Verify actual Power module transient current and source ESR; reduce unrelated loads and test at a documented supply. Review antenna match and source battery condition.                                             |
| Button has no response                       | Confirm Core supports SW1 and its actual BSP alias; check pull configuration and debouncing. Do not assume all Cores expose it identically.                                                                         |
| Board connection intermittent                | Disconnect power and remove screw(s); check parallel seating and damaged contacts using the installation procedure. Never force connector halves.                                                                   |
| PoE powers node but network absent           | RAK19017 supplies power only: no Ethernet data path. Use the actual communication module's transport.                                                                                                               |
| Unexpected high deep sleep consumption       | Measure whole node without USB, disable switched peripherals safely and check leakage/back-power; compare selected Power module, not only the base figure.                                                          |

**Can the RAK19011 run by itself?** No: it requires at least a compatible Power module and Core for a functional MCU system.

**Can I install two identical I/O modules?** Mechanical installation is possible, but both IO positions carry the same electrical signals. I²C address, chip select, GPIO and UART conflicts must be resolved; do not assume independent UARTs or automatic address assignment.

**Is the 5–24 V input part of RAK19011?** No. That range belongs to RAK19016's external input, not any RAK19011 IO, battery or VBUS pin.

**Does it support USB, battery and solar?** Only through the selected Power module and its documented interfaces. RAK19012 includes USB, LiPo charging and solar input; RAK19014 is a no-charger alternative.

**Where are the schematics and CAD?** Both schematic sheets appear above, and direct manufacturer STEP and fastener resources are listed below.

### Downloads and technical documents

| Resource                                                                                                                                                        | Purpose                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [RAK19011 overview](https://docs.rakwireless.com/product-categories/wisblock/rak19011/overview/)                                                                | Scope, features, official resource index                            |
| [Installation guide](https://docs.rakwireless.com/product-categories/wisblock/rak19011/installation-guide/)                                                     | Complete connector and module attachment/removal illustrations      |
| [Software configuration](https://docs.rakwireless.com/product-categories/wisblock/rak19011/software-configuration/)                                             | Arduino, PlatformIO, Core and module examples                       |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19011/datasheet/)                                                                       | Electrical, mechanical, pinouts, schematic and environmental limits |
| [RAK19011 STEP](https://downloads.rakwireless.com/3D_File/WisBlock/3D_RAK19011.stp)                                                                             | Base-board 3D model                                                 |
| [24-pin female WisConnector STEP](https://downloads.rakwireless.com/3D_File/Accessory/WisConnector/F24S1003K6M.stp)                                             | Sensor connector model                                              |
| [40-pin female WisConnector STEP](https://downloads.rakwireless.com/3D_File/Accessory/WisConnector/F40S1003K6M.stp)                                             | Core, Power and I/O mechanical design                               |
| [M1.2 press-fit standoff datasheet ZIP](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/M1.2_Press-Fit_Standoff_Datasheet.zip)                      | Mounting/fastener integration                                       |
| [WisBlock development repository](https://github.com/RAKWireless/WisBlock/)                                                                                     | Core, Sensor, IO, application examples                              |
| [Arduino BSP index](https://github.com/RAKWireless/RAKwireless-Arduino-BSP-Index)                                                                               | Supported Core board packages                                       |
| [PlatformIO sample projects](https://github.com/RAKWireless/WisBlock/tree/master/PlatformIO)                                                                    | Core-targeted environments                                          |
| [Pin mapping tool tutorial](https://learn.rakwireless.com/hc/en-us/articles/26743306645143-How-To-Use-the-WisBlock-IO-Pin-Mapping-Tool)                         | Shared bus/GPIO conflict planning                                   |
| [Modular power video](https://www.youtube.com/watch?v=lElJb0KDK7U)                                                                                              | Manufacturer video tutorial                                         |
| [Awesome WisBlock](https://github.com/RAKWireless/Awesome-WisBlock)                                                                                             | Custom modules and expansion resources                              |
| [RAKwireless Learn](https://learn.rakwireless.com/hc/en-us) · [Forum](https://forum.rakwireless.com/) · [Support](https://www.rakwireless.com/en-us/contact-us) | Application and revision-specific help                              |

Binary STEP/ZIP resources are linked at manufacturer-provided URLs; the files themselves were not opened or dimensionally validated here. Firmware belongs to the installed Core, not RAK19011; do not seek a base-board firmware image.

### References and validation

All four RAK19011 manufacturer chapters are indexed in Downloads above, with the board's technical illustrations and the complete connector installation sequence displayed in context. Numeric connector values were compared against its official maps, including conflicting header identifiers and Core labels noted explicitly. Store identity was verified against OpenELAB's exact product and SKU. Original assembly, pin-conflict planning, I²C diagnostic and energy-budget examples were added to help engineers commission the system. Source review date: 24 December 2026. The diagnostic was not compiled or run on physical hardware; no battery-life, electrical measurement or environmental test is claimed. CAD files and the installed Core/Power revision must be checked prior to production.

**Related OpenELAB engineering guides:** [RAKwireless hub](./) · [RAK4631 Core Arduino](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK13010 SDI-12](rak-rak13010-sdi-12-wisblock-interface.md) · [RAK19014 Power module](rak-rak19014-wisblock-usb-battery-power-module.md) · [Documentation map](/broken/pages/4WIhDtGM3XKUgz30hwTk).
