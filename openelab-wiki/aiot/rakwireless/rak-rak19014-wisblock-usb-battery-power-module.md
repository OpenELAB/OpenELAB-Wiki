---
keywords:
  - RAK19014
  - RAK19014 datasheet
  - WisBlock Power Slot
  - RAK19014 pinout
  - USB battery power module
  - WisBlock low power
  - RAK19014 Arduino
  - RAK19014 battery polarity
  - RAK19014 CAD
description: >-
  RAK19014 WisBlock battery USB power slot guide: 40-pin pinout, battery
  polarity, USB programming, CAD, assembly, current budgeting and low-power
  troubleshooting.
---

# RAKwireless RAK19014 WisBlock Battery USB Power Slot Module

The **RAK19014 WisBlock Battery USB Power Slot Module** is a 30 × 20 mm modular power PCB for battery-operated WisBlock systems. It provides a regulated 3.3 V rail, a battery connector, USB-C programming access, reset and two MCU-controlled LEDs. Unlike a battery charger, it has **no battery-charging circuit**. It is designed for a compatible WisBlock Base with a dedicated Power Slot, not as a stand-alone development board.

{% hint style="warning" %}
Do not charge a cell through RAK19014. The documented battery voltage must never exceed 4.3 V; the manufacturer's installation guidance primarily supports 3.7–4.2 V Li-ion batteries. Verify actual connector polarity, cell protection, chemistry and discharge range before connecting power. Do not insert or remove WisBlock modules while powered.
{% endhint %}

| Product identity            | Verified detail                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Manufacturer / model        | RAKwireless RAK19014                                                                                                                                                                                                                                                                                                                                                                                |
| Manufacturer order code     | 110104                                                                                                                                                                                                                                                                                                                                                                                              |
| Board family                | WisBlock Power Slot                                                                                                                                                                                                                                                                                                                                                                                 |
| Compatible carrier examples | RAK19010, [RAK19011 dual IO base](rak-rak19011-wisblock-base-dual-io-base-board-with-power-slot.md)                                                                                                                                                                                                                                                                                                 |
| Official product            | [RAK19014 product information](https://store.rakwireless.com/products/usb-battery-power-slot-module-rak19014)                                                                                                                                                                                                                                                                                       |
| OpenELAB                    | [RAKwireless product collection](https://openelab.io/collections/brands-rak-wirelss); standalone SKU not located in current catalog lookup                                                                                                                                                                                                                                                          |
| Official documentation      | [Overview](https://docs.rakwireless.com/product-categories/wisblock/rak19014/overview/) · [Installation](https://docs.rakwireless.com/product-categories/wisblock/rak19014/installation-guide/) · [Software](https://docs.rakwireless.com/product-categories/wisblock/rak19014/software-configuration/) · [Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19014/datasheet/) |

![RAK19014 power slot module with USB-C and battery input](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak19014/rak19014.png?fm=webp)

_RAK19014 power slot module with USB-C and battery input. Source: RAKwireless official documentation._

## 1. What the RAK19014 does and when to select it

A WisBlock system separates the processor and radio (Core), the mechanical and electrical interconnect (Base), the application-specific sensors and IO, and the power module. The RAK19014 belongs to the fourth group. It routes battery power through a high-efficiency switching regulator and connects the Core's USB data interface to a physically accessible USB-C receptacle. Keeping the power hardware minimal avoids the standing consumption of unnecessary charging hardware.

It is a practical choice for a battery-fed remote temperature logger, asset status sensor, or LPWAN endpoint that must remain programmable after installation. There is no radio, processor, battery, solar input or charge-management circuit on this module. Actual wireless capabilities depend on the installed Core and antenna. A USB connector alone does not imply USB charging or support for every USB protocol.

| Power module | Selection rationale                                                                      |
| ------------ | ---------------------------------------------------------------------------------------- |
| RAK19012     | USB, external battery and solar charging options where the base needs rechargeable power |
| RAK19013     | Battery/solar power without exposed USB programming                                      |
| RAK19014     | Battery power plus USB programming; no onboard charger                                   |
| RAK19015     | Battery power without USB programming; no onboard charger                                |
| RAK19016     | Wider DC input (5–24 V), industrial supply applications                                  |
| RAK19017     | Ethernet PoE power option                                                                |

Consult each module's own datasheet before choosing a power architecture; this table distinguishes roles rather than guaranteeing electrical compatibility for every revision. RAK19014 is not a substitute for a solar charge controller, a battery protection board, or RAK19016's wider voltage input.

## 2. Hardware specifications and operating limits

| Parameter                                        | RAK19014                                                                         |
| ------------------------------------------------ | -------------------------------------------------------------------------------- |
| Dimensions                                       | 30 × 20 mm                                                                       |
| Battery interface                                | Two-pin VBAT/GND, matching JST PHR-2 cable housing, 2 mm pitch                   |
| Preferred battery in official installation guide | 3.7–4.2 V Li-ion                                                                 |
| VBAT absolute stress limits                      | −0.3 to 4.3 V (not an operating range)                                           |
| WisConnector IO absolute stress limits           | −0.3 V to VDD + 0.3 V                                                            |
| Regulated system rail                            | 3.3 V switching supply                                                           |
| USB interface                                    | Type-C, USB 2.0 according to official store, Core programming/debug connectivity |
| Connector                                        | 40-pin WisConnector for dedicated Power Slot                                     |
| Control                                          | Hardware reset button connected to Core reset                                    |
| Indicators                                       | Green and blue, separately controlled by Core firmware                           |
| Normal operating temperature                     | −35 to +75 °C (typical +25 °C)                                                   |
| Extended operating temperature                   | −40 to +80 °C (typical +25 °C)                                                   |
| Storage temperature                              | −40 to +80 °C (typical +25 °C)                                                   |

Source: [RAK19014 hardware datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19014/datasheet/). Absolute maximum values are damage thresholds, not design setpoints. Choose a cell and enclosure rated for the actual environmental conditions; the PCB temperature range is not a battery charging/discharging rating. The published datasheet does not specify a guaranteed 3.3 V output current, efficiency curve, sleep current or minimum usable battery voltage. Do not infer these from the connector rating; qualify the complete assembled system.

![USB-C, battery connector, user LEDs and reset location](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/usb-batt-reset.png)

_USB-C, battery connector, user LEDs and reset location. Source: RAKwireless official documentation._

![40-pin board-to-board WisConnector orientation](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/boart-to-board-connector.png)

_40-pin board-to-board WisConnector orientation. Source: RAKwireless official documentation._

![RAK19014 PCB battery polarity reference](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/battery-polarity.png)

_RAK19014 PCB battery polarity reference. Source: RAKwireless official documentation._

### Battery connector and USB-C behavior

The two contacts are VBAT positive and GND negative, not a pair of data lines. The cable connector is compatible with [JST PH PHR-2](https://www.jst-mfg.com/product/detail_e.php?series=199). Pre-crimped cables are available from [RAKwireless](https://store.rakwireless.com/products/battery-connector-cable). An identical keyed housing can be wired in either polarity by different vendors; measure the voltage between contacts on the unplugged battery and match the marked PCB polarity before insertion.

The USB\_P, USB\_N and VBUS signals are carried to the base through the Power Slot. The official documentation identifies USB as a programming interface and describes the design as battery-powered. Do not assume a USB-only boot or a particular power-path priority when both USB and battery are present; the datasheet does not give a full power-source truth table. Use the official assembled configuration for firmware loading, and qualify the actual core/base revision if your application needs USB-only operation or simultaneous sources.

![Battery cable connector mating position](https://images.docs.rakwireless.com/wisblock/rak19014/quickstart/battery.png)

_Battery cable connector mating position. Source: RAKwireless official documentation._

### 40-pin power-slot pin definitions

The following table accounts for every contact, including unconnected contacts. Orientation is critical: use the labeled drawing, not a mirrored bottom view.

![RAK19014 numbered 40-pin connector pinout](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/pinout.png)

_RAK19014 numbered 40-pin connector pinout. Source: RAKwireless official documentation._

| Odd pin | Signal    | Even pin | Signal |
| ------- | --------- | -------- | ------ |
| 1       | VBAT      | 2        | VBAT   |
| 3       | GND       | 4        | GND    |
| 5       | 3V3       | 6        | 3V3    |
| 7       | USB\_P    | 8        | USB\_N |
| 9       | VBUS      | 10       | NC     |
| 11      | NC        | 12       | NC     |
| 13      | RESET     | 14       | LED1   |
| 15      | LED2      | 16       | NC     |
| 17      | NC        | 18       | NC     |
| 19      | NC        | 20       | NC     |
| 21      | ADC\_VBAT | 22       | NC     |
| 23      | NC        | 24       | NC     |
| 25      | NC        | 26       | NC     |
| 27      | NC        | 28       | NC     |
| 29      | NC        | 30       | NC     |
| 31      | NC        | 32       | NC     |
| 33      | NC        | 34       | NC     |
| 35      | NC        | 36       | NC     |
| 37      | NC        | 38       | NC     |
| 39      | GND       | 40       | GND    |

VBAT is the cell rail; 3V3 is the regulated supply; USB\_P/N are USB differential signals; VBUS is the USB supply signal; RESET and LED1/LED2 connect to the Core through the base. ADC\_VBAT is the battery-sense interface. Do not feed VBAT into a 3.3 V GPIO. NC means this module does not connect the corresponding pin, not that it can be repurposed arbitrarily. Use the selected Core's ADC specification and the circuit divider before converting battery readings. The manufacturer notes VBAT, 3V3, RESET, LED1, LED2 and GND are connected with the WisBlock IO connector.

### Mechanical drawings, footprint and circuit

![RAK19014 mounting in the dedicated base-board power slot](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/mounting-mechanism.png)

_RAK19014 mounting in the dedicated base-board power slot. Source: RAKwireless official documentation._

![Mechanical drawing for enclosure design and service clearance](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/mechanical-dimensions.png)

_Mechanical drawing for enclosure design and service clearance. Source: RAKwireless official documentation._

![WisConnector PCB footprint including placement recommendations](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/wisconnector-pcb.png)

_WisConnector PCB footprint including placement recommendations. Source: RAKwireless official documentation._

![RAK19014 electrical schematic for power rail and control-signal diagnosis](https://images.docs.rakwireless.com/wisblock/rak19014/datasheet/rak19014-schematic.png)

_RAK19014 electrical schematic for power rail and control-signal diagnosis. Source: RAKwireless official documentation._

Use the STEP files in Downloads for CAD alignment. Reserve room for the USB plug bend radius, battery plug, reset access, mounting screw driver and the prescribed detachment points. Check the real assembly with the selected case rather than using only the nominal footprint.

## 3. Hardware assembly and battery selection

The official product listing includes one RAK19014 module and one USB cable; verify supplied screws and other hardware with the base kit. The store describes a minimum PCB size of 20 × 30 × 1 mm, not total assembled height. It also lists non-rechargeable battery support at 3.7–4.3 V, while the datasheet classifies 4.3 V as an absolute maximum and the installation guide primarily recommends 3.7–4.2 V Li-ion. Design within the normal supported range, not the stress threshold, and confirm primary-cell chemistry and pulse behavior with the manufacturer.

### Equipment and preflight

* RAK19014, compatible Power Slot Base and a supported WisBlock Core, e.g. [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md).
* A battery selected for the documented voltage and the radio's peak current, matching cable; battery management/protection suitable for its chemistry.
* Appropriate assembly screws, nonconducting work surface, ESD precautions, multimeter and data-capable USB-C cable.
* For radio-equipped Core: correct regional antenna attached before transmitting.

![RAK19014 reference hardware assembly](https://images.docs.rakwireless.com/wisblock/rak19014/quickstart/rak19014-setup.png)

_RAK19014 reference hardware assembly. Source: RAKwireless official documentation._

1. Disconnect battery and USB. Inspect boards and mating connectors for debris, damage or bent contacts.
2. Locate the dedicated Power Slot on the Base, align the module connector without twisting, and press directly over the connector until seated. Install the specified retaining screws. The official installation guide illustrates the shared power-slot mounting procedure using a RAK19013 module; the identical method applies to RAK19014, not the electrical circuitry of RAK19013.

![Shared WisBlock power-module installation illustration (RAK19013 example)](https://images.docs.rakwireless.com/wisblock/rak19013/quickstart/mounting-mechanism.png)

_Shared WisBlock power-module installation illustration (RAK19013 example). Source: RAKwireless official documentation._

3. Install the Core, compatible IO/sensor modules and any antennas following their own guides. Use the [WisBlock pin mapping instructions](https://learn.rakwireless.com/hc/en-us/articles/26743306645143-How-To-Use-the-WisBlock-IO-Pin-Mapping-Tool) to identify shared pin conflicts; select the actual Base/Core and slots.
4. Verify battery voltage and polarity before mating. Confirm intended cell voltage under load, no pinching of leads and adequate cell pulse capability. If using rechargeable cells, charge using an appropriate external charger following cell manufacturer instructions, not through RAK19014.
5. Connect the battery. Look for expected Core operation and measure the marked 3.3 V test location on the base (use the base's documentation). User LEDs may stay off until software configures them. If nothing starts or the rail collapses, disconnect power and investigate.

### Removing a board without harming the WisConnector

Disconnect all power. Remove screws, identify the PCB detach markings, then lift at the marked connector location with distributed force. Do not pry from the USB port or bend the PCB. The following official generic images are from the RAK19013 chapter used by RAK19014's installation guide.

![Remove the module retaining screws before lifting](https://images.docs.rakwireless.com/wisblock/rak19013/quickstart/removing_screw.png)

_Remove the module retaining screws before lifting. Source: RAKwireless official documentation._

![Find the detach silkscreen on the PCB](https://images.docs.rakwireless.com/wisblock/rak19013/quickstart/detach_silkscreen.png)

_Find the detach silkscreen on the PCB. Source: RAKwireless official documentation._

![Apply even lifting force in the indicated connector area](https://images.docs.rakwireless.com/wisblock/rak19013/quickstart/detach_module.png)

_Apply even lifting force in the indicated connector area. Source: RAKwireless official documentation._

### Choosing a battery: primary versus rechargeable

A battery's nominal voltage is not its maximum voltage or its loaded voltage. Check the cell vendor's fully charged/open-circuit specification, cold-temperature voltage, current pulses, cutoff voltage and protection. Primary lithium chemistries vary widely and cannot be charged; do not use a primary battery simply because it fits the connector. The board does not supply external battery charging or a guaranteed low-voltage cutoff. For a non-rechargeable deployment, use only a design-qualified compatible cell; for a rechargeable deployment, use a dedicated chemistry-specific charger and approved protection, disconnected as required by its instructions.

## 4. Software setup and programming the installed Core

RAK19014 itself has no firmware. The software configuration chapter provides development guidance for the WisBlock Core. USB-C provides a host connection for programming and debugging; install the board support package appropriate to the specific Core and bootloader.

### Arduino IDE workflow

1. Assemble the board and connect battery power safely. Plug a known data-capable Type-C cable into RAK19014.
2. Install Arduino IDE and follow the [RAKwireless Arduino BSP installation guide](https://docs.rakwireless.com/Knowledge-Hub/Learn/Installation-of-Board-Support-Package-in-Arduino-IDE?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=rakwireless_arduino_bsp). Obtain the current index/board definitions from the [official Arduino BSP repository](https://github.com/RAKWireless/RAKwireless-Arduino-BSP-Index). Select the actual installed Core (RAK4631, RAK11200 or RAK11310 as applicable), not RAK19014.
3. Select the enumerated board/serial port. Follow Core-specific bootloader/reset steps if it does not appear. A RAK4631 running RUI3 and a RAK4631 running Arduino firmware are distinct workflows; do not overwrite production firmware without a recovery path.
4. Open the examples for your board and compile/upload a simple program. After the upload, USB serial device identity can change if the bootloader and application expose separate ports.
5. Use the sample below on a compatible Arduino BSP, then perform a battery-only boot. Blink is a bench diagnostic, not a recommended production sleep workload.

```cpp
// OpenELAB example: verify both user LEDs through a compatible WisBlock Core.
// Select the correct RAK Arduino BSP board before compiling.
#if defined(LED_GREEN) && defined(LED_BLUE)
const int greenPin = LED_GREEN;
const int bluePin = LED_BLUE;
#elif defined(PIN_LED1) && defined(PIN_LED2)
const int greenPin = PIN_LED1;
const int bluePin = PIN_LED2;
#else
#error "Use a WisBlock Core BSP with LED pin definitions."
#endif

void setup() {
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

void loop() {
  digitalWrite(greenPin, HIGH);
  digitalWrite(bluePin, LOW);
  delay(400);
  digitalWrite(greenPin, LOW);
  digitalWrite(bluePin, HIGH);
  delay(400);
}
```

Expected result: alternating LED states, with actual on/off polarity determined by the Core board definition. Press reset and confirm that the test repeats. If the sketch compiles and both indicators remain off, inspect the core/base connector and LED pin definitions before changing the hardware.

### PlatformIO workflow

Install VS Code/PlatformIO and follow the [RAK PlatformIO BSP guide](https://docs.rakwireless.com/Knowledge-Hub/Learn/Board-Support-Package-Installation-in-PlatformIO?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=platformio_bsp_installation_guide). Open a matching official environment from [WisBlock PlatformIO examples](https://github.com/RAKWireless/WisBlock/tree/master/PlatformIO), verify the selected platform, framework, board and upload tool, then Build, Upload and Monitor. Do not guess a board identifier or upload speed for a different Core. The same LED test concept applies to Arduino-framework projects using the published pin symbols. The [WisBlock example repository](https://github.com/RAKWireless/WisBlock/tree/master/examples) includes a common folder for RAK4631, RAK11200 and RAK11310; individual radio and sleep APIs can differ.

### Battery voltage sensing and low-power application

The ADC\_VBAT route is a sense signal, not a universal ADC calibration. Consult the base schematic, RAK19014 schematic and Core board definitions for analog pin, scale and reference. Verify the converted cell voltage against a multimeter at several points within the supported range. If no reliable divided-voltage definition exists in your board package, do not invent a conversion constant. Monitor voltage during TX pulses in addition to idle voltage; a cell under high impedance can appear healthy at rest and reset the radio during transmission.

## 5. Estimate battery life and qualify power consumption

A previous prototype's average current is not a specification for a new assembly. Include the regulator, CPU sleep, sensor standby, conversion overhead, LED, wakeup, radio TX/RX and retries. A useful calculation is the time-weighted **battery-side** current; do not combine 3.3 V rail currents with battery capacity without accounting for conversion.

Example engineering estimate (illustrative, not measured RAK19014 values): a 2,000 mAh usable cell powers a node with 0.04 mA during 595 s of sleep, and 20 mA average during each 5 s measurement/transmit period.

* Sleep contribution: 0.04 × 595 / 600 = 0.0397 mA.
* Active contribution: 20 × 5 / 600 = 0.1667 mA.
* Mean battery-side draw: approximately 0.206 mA.
* Ideal life: 2,000 / 0.206 ≈ 9,690 hours, 404 days. If only 70% of capacity is usable under the chosen discharge/cold conditions, the corresponding planning value is about 283 days.

Measure before promising service life. Use an appropriate profiling instrument/current shunt that captures transmission peaks and very small standby loads without introducing enough burden voltage to cause false resets. Disconnect USB during battery-only measurements: host VBUS, debug sessions and serial logging can hide the real current. Record current for a complete reporting interval and compare firmware modes; disable debug LEDs and idle peripherals, then recheck. Confirm the measured rail remains stable under worst-case radio burst, sensors and cold cell conditions.

## 6. Commissioning and acceptance procedure

| Stage                  | Method                                                | Expected evidence                                                |
| ---------------------- | ----------------------------------------------------- | ---------------------------------------------------------------- |
| Unpowered inspection   | Correct Power Slot, screws, polarity, no damage       | Photos and BOM                                                   |
| Battery                | Measure across disconnected connector                 | Within chosen normal cell voltage, below 4.3 V, correct polarity |
| Rail                   | Measure at documented base point under load           | Stable 3.3 V nominal, no repeated resets                         |
| USB                    | Connect data cable; select actual Core                | Port/bootloader recognized and upload completes                  |
| LEDs and reset         | Run above test                                        | Both indicators respond; reset reruns                            |
| Battery-only boot      | Disconnect USB, cycle battery safely                  | Application starts without host                                  |
| Application            | Measure sensor and transmit using correct radio setup | Expected application data                                        |
| Sleep and peak current | Capture full cycle, repeat under worst case           | Within planned current and battery pulse limits                  |
| Mechanical             | Fit into enclosure, inspect cable clearance           | No strain on connector or lever arm                              |

Keep a commissioning record of Core/firmware revisions, base model, power module revision, cell part number, polarity photo, sleep/current waveform and observed runtime. This will make production debugging significantly easier.

## 7. Troubleshooting

| Symptom                                 | Diagnosis and resolution                                                                                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No rail, no boot                        | Disconnect; verify VBAT magnitude and polarity, seating in Power Slot, cell under load, screws, base/core fit. Never reverse leads experimentally.           |
| Boots only on USB                       | Check actual battery voltage and cable mating/polarity; measure the rail with battery only. USB does not prove battery operation.                            |
| Battery not charging when USB connected | Expected: no charger is fitted. Use an appropriate external charger or select a charging-capable module.                                                     |
| USB port not detected                   | Try known USB data cable and host port, inspect receptacle, correct BSP/bootloader and cable, inspect Core seating. Use Core-specific recovery instructions. |
| LED never lights                        | Firmware-controlled, not power/charging indicators. Test with correct pin constants, check high/low polarity and pin conflicts.                              |
| Reset loops during radio TX             | Capture battery voltage and 3.3 V rail at pulse; inspect cell impedance/cable drop and radio peak demand; avoid under-rated battery.                         |
| Sleep current too high                  | Remove USB, disable LED/logging/peripherals and check sensor and radio sleep states; profile each module, not only the regulator.                            |
| ADC battery reading inaccurate          | Verify divider ratio, reference, channel and board revision; compare against a meter; do not connect battery directly to ADC.                                |
| Connector loose                         | Remove all power, inspect mating connector and reseat directly over connector; fasten screws.                                                                |
| Board gets hot                          | Immediately disconnect. Check for reversed battery, short circuits, wrong slot, damaged module; do not keep powering a faulty board.                         |

## 8. Downloads, drawings and official resources

| Resource                                                                                                                                       | Use                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [RAK19014 datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19014/datasheet/)                                             | Ratings, pinout, figures, schematic and footprint |
| [RAK19014 installation](https://docs.rakwireless.com/product-categories/wisblock/rak19014/installation-guide/)                                 | Connector assembly, battery warning               |
| [Software configuration](https://docs.rakwireless.com/product-categories/wisblock/rak19014/software-configuration/)                            | Core setup and examples                           |
| [RAK19014 STEP model](https://downloads.rakwireless.com/3D_File/WisBlock/3D_RAK19014.stp)                                                      | Manufacturer 3D model                             |
| [40-pin male connector STEP](https://downloads.rakwireless.com/3D_File/Accessory/WisConnector/M40S1003K6M.stp)                                 | Connector CAD                                     |
| [WisBlock quickstart](https://docs.rakwireless.com/product-categories/wisblock/quickstart/)                                                    | System architecture and assembly                  |
| [WisBlock source code](https://github.com/RAKWireless/WisBlock/)                                                                               | Examples, application development                 |
| [Arduino BSP](https://github.com/RAKWireless/RAKwireless-Arduino-BSP-Index)                                                                    | Board support                                     |
| [PlatformIO repository](https://github.com/RAKWireless/WisBlock/tree/master/PlatformIO)                                                        | Supported environments                            |
| [WisBlock Pin Mapper instructions](https://learn.rakwireless.com/hc/en-us/articles/26743306645143-How-To-Use-the-WisBlock-IO-Pin-Mapping-Tool) | Pin conflict validation                           |
| [Modular power supply video](https://www.youtube.com/watch?v=fv0y22VDVB0)                                                                      | Manufacturer tutorial                             |
| [RAK19014 product listing](https://store.rakwireless.com/products/usb-battery-power-slot-module-rak19014)                                      | Ordering code, package and resources              |
| [JST PH connector information](https://www.jst-mfg.com/product/detail_e.php?series=199)                                                        | Connector family and CAD                          |
| [RAKwireless Learn](https://learn.rakwireless.com/) / [Forum](https://forum.rakwireless.com/)                                                  | Application notes and support                     |

The manufacturer provides a document-selection download control on its documentation pages; linked STEP files are the direct manufacturer download targets. The model binaries were not opened or dimensionally validated in this guide. No standalone RAK19014 firmware is needed.

## 9. Frequently asked questions

**Does RAK19014 charge a Li-ion battery through USB-C?** No. The connector is intended for Core programming and the board has no charger.

**What voltage can I use?** The official installation guide primarily recommends 3.7–4.2 V Li-ion and sets a 4.3 V absolute upper limit. Never design to that limit. Check chemistry, protection and discharge behavior.

**Can I use a 5 V or 12 V supply at the battery connector?** No. The specified VBAT maximum is 4.3 V. Select a correctly rated wider-voltage power module where appropriate.

**Is RAK19014 compatible with my older WisBlock Base?** Only a Base equipped with a dedicated compatible Power Slot is appropriate. Older integrated-power boards and IO slots cannot be assumed compatible.

**Does RAK19014 support LoRaWAN?** The power module itself has no radio. LoRaWAN is supported by compatible installed Core modules and firmware.

**How can I reduce sleep consumption?** Profile the battery-side current with USB disconnected, eliminate unnecessary LEDs and logging, configure sensor/radio sleep, and validate the complete assembly.

**Is there a minimum battery voltage or maximum regulated current specification?** The official public datasheet does not publish a numeric guaranteed operating minimum or rail current. Verify your PCB revision and worst-case load with RAKwireless before design freeze.

## 10. Source coverage and related engineering guides

All four official RAK19014 chapters are addressed: overview (§1 and §8), installation (§3), software configuration (§4), datasheet (§2). The battery sizing, verification, example code, and troubleshooting sections are OpenELAB engineering additions rather than claims of hardware bench testing. Figures retain manufacturer provenance, including shared WisBlock detachment examples. Source review: 24 December 2026. Follow the latest manufacturer revision if specifications change.

* [RAK19011 dual IO base and power slot guide](rak-rak19011-wisblock-base-dual-io-base-board-with-power-slot.md)
* [RAKwireless engineering guides](./)
