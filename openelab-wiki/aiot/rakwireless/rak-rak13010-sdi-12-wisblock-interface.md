---
keywords:
  - RAK13010
  - SDI-12 WisBlock
  - RAK13010 pinout
  - RAK13010 Arduino
  - SDI-12 12V jumper
  - RAK13010 SDI12 library
  - SDI-12 sensor logger
  - RAK13010 datasheet
  - RAK13010 troubleshooting
description: >-
  RAK13010 WisBlock SDI-12 module: 12 V sensor power jumper wiring, pinout,
  Arduino library, SDI-12 commands, sensor logger examples, low-power design and
  CAD downloads.
---

# RAK13010 WisBlock SDI-12: Wiring, Arduino Library and Sensor Data

{% hint style="info" %}
**Exact model:** RAK13010 WisBlock SDI-12 interface, manufacturer order code 100100. [**View the exact RAK13010 manufacturer product**](https://store.rakwireless.com/products/sdi-12-interface-rak13010)**.**

An exact active OpenELAB.io product/SKU match could not be verified. This is a manufacturer-specific engineering reference, not a claim that another RAKwireless product is electrically interchangeable.
{% endhint %}

### Product overview

The RAK13010 converts the WisBlock Core's 3.3 V digital signals into the bidirectional SDI-12 (Serial Digital Interface at 1200 baud) bus used by intelligent environmental sensors. It occupies a 40-pin WisBlock IO slot and contains a 12 V step-up supply for the sensor bus, selectable against an external 12 V supply by a jumper. It is **not** a standalone datalogger or LoRaWAN modem: the installed Core runs the protocol library, schedules measurements, handles the result and optionally transmits it using its own radio. For the first successful measurement, use one known sensor, a supported Core and the manufacturer's RAK13010 library.

![RAK13010 PCB top and bottom, with field terminal and power selector](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-overview.png?fm=webp)

_RAK13010 PCB top and bottom, with field terminal and power selector. Source: RAKwireless official datasheet._

Unlike RS485/Modbus or I²C, SDI-12 uses one half-duplex data conductor, power and ground. Addressed sensors share the same data line; the logger issues a request and sensors return measurements as ASCII strings. The module is particularly useful where a soil, weather or hydrology probe has an SDI-12 output rather than an analog output. [Official overview](https://docs.rakwireless.com/product-categories/wisblock/rak13010/overview/) · [Official datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak13010/datasheet/) · [SDI-12 standard](https://www.sdi-12.org/specification.php).

### Applications and compatibility

| Application                                    | Appropriate design                                              | Verify first                                                                      |
| ---------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Soil moisture, water potential and temperature | One or more addressed SDI-12 probes                             | Sensor measurement command, units, addresses, warm-up, startup current            |
| Agriculture/weather station                    | A compatible weather sensor providing SDI-12 outputs            | 12 V capacity at actual cable length, peak current and all values in the response |
| Hydrology and environmental monitoring         | A logger polling level or other certified SDI-12 sensors        | Sensor power requirements, cable routing, grounding and enclosure                 |
| USB bench diagnostics                          | RAK4631 and RAK13010 running Interface example                  | Correct Arduino BSP, USB serial rate and independent sensor power                 |
| Remote LoRaWAN node                            | SDI-12 acquisition plus RAK4631 LoRaWAN application             | Independent sensor and network tests, payload format, regional parameters         |
| Sensor emulation                               | A separate WisBlock configured as a slave with simulated values | Shared ground and one valid bus supply, no competing drivers                      |

A base such as RAK19007 has an IO slot; [RAK19011](rak-rak19011-wisblock-base-dual-io-base-board-with-power-slot.md) has two identical mapped IO slots and a separate power module. Both need a compatible Core. More I/O sockets do not mean independent signal nets: check the IO4/IO5/IO6 and IO2 assignments on the base, and avoid another module using them concurrently.

#### SDI-12 versus other field interfaces

| Interface         | Physical/data model                                                                     | RAK13010 suitability                                                                              |
| ----------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| SDI-12            | Single bidirectional data wire; nominal 12 V sensor supply; ASCII, addressed; 1200 baud | Designed for this                                                                                 |
| RS485 Modbus RTU  | Differential A/B pair and register protocol                                             | Not supported by this module; use an RS485 interface                                              |
| Ordinary TTL UART | Separate TX/RX, logic domains and framing                                               | SDI-12 needs electrical conversion, line direction and timing; do not attach sensor DATA directly |
| 4–20 mA           | Analog current loop                                                                     | Requires analog current acquisition, not SDI-12                                                   |
| I²C               | SDA/SCL open-drain bus, board-level addressing                                          | Different hardware and protocol                                                                   |

### Specifications

All RAK13010 electrical values here are manufacturer-reported recommended/nominal values unless a maximum is explicitly shown.

| Item                                        | Value / meaning                                                             |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| Type                                        | WisBlock Interface, 40-pin IO connector                                     |
| PCB size                                    | 35 × 25 mm (vendor store lists approximately 1 mm board thickness)          |
| Operating temperature                       | −40 to +85 °C, module only                                                  |
| Core supply/signals                         | 3V3\_S nominal 3.3 V, VBAT used by circuit                                  |
| VBAT                                        | 4.2 V typical in RAK13010 datasheet; not a claimed min/max range            |
| Buffer's supply                             | Nominal 5 V (SN74LVC1G125DBVR)                                              |
| Internal sensor supply                      | 12 V nominal                                                                |
| Internal 12 V maximum output                | 300 mA, do not exceed; account for startup current and converter headroom   |
| External sensor supply                      | 12 V nominal at J2, jumper configuration below                              |
| Interface                                   | Bidirectional SDI-12 single data line                                       |
| Bus bit rate                                | 1200 baud; framed as 7 data bits, even parity, 1 stop bit; inverse logic    |
| Sensor wires                                | 12 V, DATA, GND                                                             |
| Core-side GPIO in official Arduino examples | WB\_IO5 RX, WB\_IO6 TX, WB\_IO4 active-low OE, WB\_IO2 switched rail enable |
| Manufacturer library                        | RAK13010-SDI12, library.properties version 1.0.1; BSD-3-Clause              |

Source: [hardware datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak13010/datasheet/) and [official library source](https://github.com/RAKWireless/RAK13010-SDI12). The manufacturer does not specify a separate firmware image for the interface module itself. Do not infer a 12 V input tolerance on its MCU-side pins. The current rating is for the onboard 12 V source, not a LoRa radio or the base board.

### Hardware and connections

#### Mount the RAK13010 and identify parts

![RAK13010 mounting on a WisBlock base IO position](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-mount.png?fm=webp)

_RAK13010 mounting on a WisBlock base IO position. Source: RAKwireless official datasheet._

Before attaching the module, disconnect battery, USB, solar and any external 12 V supply. Align the 40-pin WisConnector in the IO slot, seat it evenly, fix the module using the specified WisBlock screws and check the connector is parallel. Consult the [RAK19011 connector installation guide](rak-rak19011-wisblock-base-dual-io-base-board-with-power-slot.md) for the full illustrated assembly process.

Identify the J3 jumper and J2 field terminal from the module silkscreen and official schematic. Do not select power by cable color; use the delivered sensor's wiring chart and connector polarity.

#### Complete WisBlock connector assignments

![RAK13010 40-pin WisConnector reference pinout](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-pinout.jpg)

_RAK13010 40-pin WisConnector reference pinout. Source: RAKwireless official datasheet._

| Pin(s)             | RAK13010 module designation | Function                                    |
| ------------------ | --------------------------- | ------------------------------------------- |
| 1, 2               | VBAT                        | Battery-side feed to internal power circuit |
| 3, 4, 39, 40       | GND                         | Ground return                               |
| 6                  | 3V3\_S                      | Switched nominal 3.3 V                      |
| 30                 | IO2                         | Power enable relationship via Base/Core     |
| 32                 | OE                          | Output-enable control                       |
| 37                 | RXD                         | Receive signal to Core                      |
| 38                 | TXD                         | Send signal from Core                       |
| 5, 7–29, 31, 33–36 | NC                          | Not connected on RAK13010                   |

These groupings cover all 40 connector positions as shown in the [RAK13010 datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak13010/datasheet/). In standard WisBlock Base IO maps these positions 37 and 38 are **IO5/IO6**, while position 32 is **IO4**, not the separate UART1 TXD1 and RXD1 pins. The manufacturer's source sketch confirms the following mapping for the Arduino RAK4631 workflow:

| Signal in sketch | RAK4631 alias | Role                                                            |
| ---------------- | ------------- | --------------------------------------------------------------- |
| RX\_PIN          | WB\_IO5       | Receives level-converted SDI-12 data                            |
| TX\_PIN          | WB\_IO6       | Drives transmit buffer                                          |
| OE               | WB\_IO4       | Active-low output enable; release the data bus when not sending |
| Switched supply  | WB\_IO2       | HIGH for powering 3V3\_S in example                             |

This is why choosing Serial1 or treating the connector's RXD/TXD labels as ordinary hardware UART pins is not a supported substitute for the SDI-12 library. The aliases must exist on the exact Core target; other Core models need their documented mapping. See [manufacturer basic example](https://github.com/RAKWireless/RAK13010-SDI12/blob/main/examples/RAK13010_SDI_12_Basic_Data_Request/RAK13010_SDI_12_Basic_Data_Request.ino).

#### Select internal or external 12 V supply (J3 jumper)

| Supply mode        | J3 selection    | External wiring                                  | Application                                                                                          |
| ------------------ | --------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Onboard 12 V boost | Bridge pins 1–2 | Do not inject external 12 V into J2              | Single or multiple compatible sensors with combined peak load below onboard rating                   |
| External 12 V      | Bridge pins 2–3 | J2 pin 1 = external +12 V; J2 pin 4 = return/GND | Larger sensor loads or independent power supply, within the complete bus wiring and terminal ratings |

The RAK13010 datasheet states that external supply selection pulls U1's EN low to shut down the internal converter. Confirm the jumper is on only one pair with all supplies removed. Use the board labels and schematic to identify the sensor supply output, DATA and GND; pin 1 of J2 is the documented **external feed**, not an instruction to wire it as the sensor V+ terminal in both modes. The datasheet does not provide a separate prose table for all J2 terminals; do not invent their order from an image of the PCB. If the labels or drawing cannot be read, stop and obtain exact revision documentation.

{% hint style="warning" %}
A 12 V sensor supply is not the SDI-12 data-signal voltage. Never connect +12 V to DATA, IO5, IO6 or another Core GPIO. Never change J3 while live. Keep a common ground between the bus and logger; use a suitable regulated, current-limited 12 V supply where external power is required. Do not parallel internal and external 12 V outputs.
{% endhint %}

#### Electrical circuit and timing: why a separate SDI-12 library is needed

![RAK13010 full schematic, including 12 V supply selection and data translation](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-schem.jpg)

_RAK13010 full schematic, including 12 V supply selection and data translation. Source: RAKwireless official datasheet._

The circuit uses Q2 to translate the bus receive level into the 3.3 V domain. U3 is the output buffer that converts the TX signal to 5 V and can disable the output. OE is active-low in the vendor examples: the line must be released when the logger expects a sensor's response. The published timing drawing separates the transmitting portion t0 from the receive portion t1.

![RAK13010 SDI-12 timing diagram, transmit and receive states](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-timing.png?fm=webp)

_RAK13010 SDI-12 timing diagram, transmit and receive states. Source: RAKwireless official datasheet._

SDI-12 uses inverted logic and specific break/wake, parity and timing behavior. On the data wire, the logger sends a wake/break and ASCII command with an exclamation-mark terminator; the sensor returns a response ending in CR/LF. The RAK13010 library handles the signal timing and direction for the supported Core. For an oscilloscope test, measure bus DATA relative to GND with a high-impedance input; check direction release as well as framing. Do not infer a 12 V waveform on the data line or drive the bus permanently.

#### Mechanical integration

![RAK13010 board dimensions for enclosure and attachment](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/rak13010-dim.png?fm=webp)

_RAK13010 board dimensions for enclosure and attachment. Source: RAKwireless official datasheet._

![WisConnector footprint and PCB layout recommendations](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak13010/datasheet/wisblock-conn.png?fm=webp)

_WisConnector footprint and PCB layout recommendations. Source: RAKwireless official datasheet._

Use the manufacturer's STEP model and 40-pin male connector model for mechanical design. Supply sufficient clearance for J3 and terminals, retain cable strain, and avoid exposed field terminals in a conductive enclosure. The −40 to +85 °C module rating is not an IP rating. For outdoor use, design a suitable enclosure, surge/static protection, cabling and environmental measures; confirm the sensor and power source's own temperature limits.

### Software and development resources

The official library's README identifies support for RAK4631 and RAK1330. Its version file lists 1.0.1. The Core's radio behavior, bootloader and BSP are independent of the interface. Start with RAK4631 Arduino firmware, a compatible USB-enabled base/power configuration, and its standard board package. Do not assume the Arduino sketch can be loaded unchanged on an RUI3 target. Reference [RAK4631 Arduino installation and firmware](rak-rak4631-wisblock-lpwan-module-arduino.md).

#### Arduino IDE installation

1. Install Arduino IDE and the exact RAKwireless Arduino BSP using [official BSP guidance](https://docs.rakwireless.com/Knowledge-Hub/Learn/Installation-of-Board-Support-Package-in-Arduino-IDE?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=rakwireless_arduino_bsp). Select the board for the actual Core.
2. In the Arduino Library Manager, search for RAK13010 or RAKwireless\_SDI-12. Confirm library source is RAKWireless/RAK13010-SDI12 and record version. If not listed, download the repository archive and install through Add .ZIP Library or unpack into the correct sketchbook libraries directory. Avoid simultaneous incompatible SDI-12 libraries.
3. The correct header used in all three RAK source files is `RAK13010_SDI12.h`; the class is `RAK_SDI12`. Compile the exact manufacturer's example first.
4. Select the USB serial port, upload after disconnecting other field actuators, and open Serial Monitor at 115200 baud. The host serial rate is **not** the sensor bus speed.
5. If the Core firmware uses RUI3, choose the RUI3-specific BSP and compatible example, rather than copying the alternate commented Serial.begin line without checking. The first procedure here is restricted to Arduino BSP.

#### PlatformIO

Follow [RAKwireless PlatformIO BSP setup](https://docs.rakwireless.com/Knowledge-Hub/Learn/Board-Support-Package-Installation-in-PlatformIO?intcampaign=wisblock_modularization_documentation_software_configuration_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=platformio_bsp_installation_guide), create a project for the exact Core, select the correct environment, then add the manufacturer-specified dependency to platformio.ini:

```ini
lib_deps =
  RAKWireless/RAKWireless RAK13010 SDI12 library
monitor_speed = 115200
```

Alternatively install the repository archive into PlatformIO's library directory or use its library manager. The package spelling above comes from the upstream README. The library repository includes BSD-3-Clause license; keep attribution if redistributing source. Use the Core's supported environment and test at the recorded library version.

#### Official code example directory and use cases

| Example                                                                                                                                                          | Purpose                                                       | How to use                                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Basic Data Request](https://github.com/RAKWireless/RAK13010-SDI12/blob/main/examples/RAK13010_SDI_12_Basic_Data_Request/RAK13010_SDI_12_Basic_Data_Request.ino) | Single sensor M/D transaction                                 | Set SENSOR\_ADDRESS; send newline via Serial Monitor; observe T/R logs. See timing limitation below.                                           |
| [Interface](https://github.com/RAKWireless/RAK13010-SDI12/blob/main/examples/RAK13010_SDI_12_Interface/RAK13010_SDI_12_Interface.ino)                            | USB to SDI-12 bridge and diagnostics                          | Type queries; choose command or verbatim mode and echo behavior.                                                                               |
| [Slave](https://github.com/RAKWireless/RAK13010-SDI12/blob/main/examples/RAK13010_SDI_12_Slave/RAK13010_SDI_12_Slave.ino)                                        | Emulate a sensor                                              | Demonstrates address, identify, M/C, data and address-change responses using simulated data, not physical sensor readings.                     |
| [WisBlock common examples index](https://github.com/RAKWireless/WisBlock)                                                                                        | Additional example set under common/IO/RAK13010\_SDI\_12\_BUS | Address Change, Basic Data Request, Check All Addresses, Concurrent Logger, Interface, Slave; exact folder name is listed in repository index. |

The Basic Data Request, Interface and Slave source files were retrieved from the official GitHub repository and read. The wider WisBlock examples index lists the remaining examples; the individual project directory was not accessible in web retrieval. Use the repository directly for those source files. Do not interpret a listed example as a verified compile for every Core.

#### Library API reference

| Function/method                                       | Task                                                                          |
| ----------------------------------------------------- | ----------------------------------------------------------------------------- |
| RAK\_SDI12(rx, tx, oe), begin()                       | Configure the three pins and start bus operation                              |
| begin(rx, tx, oe)                                     | Alternate initialization for object made without pin arguments                |
| end()                                                 | Disable operation, preserving object/buffer                                   |
| setDataPin(rx, tx), getDataPin()                      | Manage data pin mapping; inspect version-specific signature                   |
| forceListen()                                         | Release output and listen                                                     |
| forceHold()                                           | Force holding state if necessary after a complete response                    |
| setActive(), isActive()                               | Select or inspect active instance                                             |
| available(), read(), clearBuffer()                    | Inspect/read received bytes, clear overflow                                   |
| parseInt(), parseFloat()                              | Stream numeric parsing; address, sign, count and errors still need validation |
| sendCommand(String/char pointer), optional wake delay | Logger request with SDI-12 timing                                             |
| sendResponse(String/char pointer)                     | Emulate a sensor response                                                     |
| writeChar()                                           | Low-level character writer with inverse logic and parity                      |

See upstream [library README](https://github.com/RAKWireless/RAK13010-SDI12) for overloads, state behavior, timing (default stream timeout 150 ms) and return values. The application must separately manage potentially many seconds of sensor conversion time; 150 ms is not a measurement completion timeout.

### Getting started: a working measurement from one SDI-12 sensor

#### Prerequisites and installation checklist

Prepare a RAK13010, Arduino RAK4631 Core, compatible Base (e.g. RAK19007 or RAK19011 with RAK19012), USB data cable, ESD tools, one genuine SDI-12 sensor and its manufacturer wiring and measurement reference. Use internal 12 V only if the sensor's startup and steady-state current and total load fit within the 300 mA maximum; otherwise use the documented external 12 V mode.

1. Disconnect all power. Assemble Base/Core and RAK13010 in IO slot. Set J3 for the selected mode, inspect labels and wire the sensor's 12 V, DATA and GND. Never identify sensor wires by color alone.
2. Connect the appropriate power source and USB data connection. Verify chosen sensor rail voltage without applying voltage to data pins.
3. Install board package and library, select board and port, upload the official Interface example. It sets IO2 HIGH, initializes Serial at 115200 and enables the SDI-12 bus. Wait until its help text is visible.
4. Open Serial Monitor set to 115200 with a single newline terminator. Use **verbatim** mode, so you supply the exact command case and terminator rather than relying on the example's uppercase and exclamation-mark auto-append. The firmware accepts `mode v`, `mode s`, `fb on`, `fb off` and `help`.
5. With **one sensor only**, enter `?!` to learn its address. For an already-known address use its acknowledge command (e.g. `0!`). Multiple sensors answering a broadcast query can collide.
6. Enter the identified address plus I! to read the identification; compare the reported version, vendor and model to the physical sensor.
7. Request a measurement, wait for the time advertised by the device (or a valid service request), then read data.

#### Command and response reference

Examples use a single sensor at address 0; replace it with the actual address. The general standard allows digits and upper/lowercase letters, subject to the sensor's support. The following command symbols and fields follow [SDI-12 specification v1.4](https://www.sdi-12.org/specification.php); exact measurement order, units and supported extensions come from the sensor manual.

| Command         | Expected response                              | Meaning / action                                                           |
| --------------- | ---------------------------------------------- | -------------------------------------------------------------------------- |
| `?!`            | address + CR LF                                | Discover only a single attached sensor                                     |
| `0!`            | 0 + CR LF                                      | Acknowledge address 0                                                      |
| `0I!`           | address + identification fields                | Firmware capability and sensor identity                                    |
| `0M!`           | `0tttn` + CR LF                                | Start measurement; ttt = seconds, n = count of values                      |
| `0D0!`          | address + signed values + CR LF                | Read first data record after conversion completion                         |
| `0D1!` … `0D9!` | address + further values                       | Read additional blocks until advertised count is retrieved                 |
| `0C!`           | `0tttnn` + CR LF                               | Concurrent measurement; ttt seconds, nn values                             |
| `0R0!`          | data record if supported                       | Continuous measurement variant; check device manual                        |
| `0A1!`          | new address, if supported                      | Change address to 1; isolate the sensor and verify individually            |
| `0MC!`, `0CC!`  | supported measurement and CRC-related response | CRC variants require correct decoding and sensor support; consult standard |

Illustrative session, **not a measurement**:

```
> ?!
< 0
> 0!
< 0
> 0M!
< 00052
# Wait 5 seconds, or a valid earlier service request.
> 0D0!
< 0+21.7-0.35
```

Here 0 is the address, 005 is the advertised conversion time in seconds, and 2 is the number of values. The string contains two signed numeric values (21.7 and −0.35). Do not label them temperature, moisture or other units without the sensor manual. If only one appears, request the next D block within the command sequence.

**Expected result:** correct identity and valid response address, followed by the advertised number of measurements in engineering units defined by the sensor. Save raw received strings and timestamps in your test log. A response is not a calibration or absolute-accuracy test.

#### Basic Data Request example: what the stock sketch does

In the manufacturer sketch, SENSOR\_ADDRESS is initially 'A'; set it to the attached sensor's actual address. Press Enter with the configured terminal. The sketch sends the measurement command, prints the received response, pauses two seconds, and then requests D0.

The fixed two-second delay and single D0 are limitations of the introductory example, not SDI-12 protocol limits. For a sensor advertising a longer time or more data blocks, use the Interface procedure above, then extend firmware to parse the requested waiting duration and value count. Avoid sending new M commands before collecting previous measurements. Set timeout and recovery for an absent sensor instead of blocking the radio or system indefinitely.

#### OpenELAB minimal diagnostic sketch: one known address

This separate example uses the pin aliases and library methods read in the upstream source; it powers the switched rail and sends an acknowledge command to address '0' when you press Enter. It makes no assumptions about sensor measurement ordering and does not start the radio. Confirm the known address first; adjust the constant. Use Arduino RAK4631.

```cpp
#include <Arduino.h>
#include "RAK13010_SDI12.h"

RAK_SDI12 bus(WB_IO5, WB_IO6, WB_IO4);
const char address = '0';

void setup() {
  pinMode(WB_IO2, OUTPUT);
  digitalWrite(WB_IO2, HIGH);
  Serial.begin(115200);
  unsigned long start = millis();
  while (!Serial && millis() - start < 5000) delay(10);
  bus.begin();
  delay(500); // increase for the selected sensor's startup requirement
  bus.forceListen();
  Serial.println("Press Enter to query known sensor address.");
}

void loop() {
  if (Serial.available()) {
    char ch = Serial.read();
    if (ch == '\n') {
      String command = String(address) + "!";
      bus.clearBuffer();
      bus.sendCommand(command);
      Serial.println("Query sent; awaiting response.");
    }
  }
  int count = bus.available();
  if (count < 0) {
    bus.clearBuffer();
    Serial.println("SDI-12 receive buffer overflow");
  } else {
    while (count-- > 0) Serial.write(bus.read());
  }
}
```

Use newline (LF) as the serial-monitor line ending. With a valid sensor at address 0, expect its address and line ending in response. The diagnostic has not been compiled or hardware-tested; use the source-verified manufacturer Interface example if this sketch requires adaptation. A manual response check is deliberately simpler than a logger application with an automatic timeout.

#### Multiple sensor addresses and concurrent acquisition

1. Connect one sensor at a time; query and record its existing address and model.
2. If its address duplicates another, use the sensor's documented address-change operation with only that unit connected. Verify new address after the device has had time to save nonvolatile settings. Do not send broadcast address-change commands on a live multi-sensor bus.
3. Power off; wire compatible sensors in parallel to the correct supply/data/ground buses. Verify total peak current, cable limits and address uniqueness.
4. Query each address individually before measuring. Retrieve all advertised D records, tagging values with sensor address, model, command, expected count, units and time.
5. For ordinary M requests, collect results before starting another request unless the sensor documentation permits concurrent behavior. C requests permit a different scheduling approach: record each device's time-to-ready and read data only after that time.
6. In the logger, bound retries, distinguish missing/invalid readings from zero, store timestamps and sensor metadata, and discard incomplete measurements rather than replacing them with silent zeroes.

#### OpenELAB parser example for host-side logging

The following Python parser handles basic ASCII non-CRC D-response records from a known sensor. It is intentionally strict: address mismatches and malformed fields raise errors; reject partial data downstream against the M or C response count. It does not handle CRC, binary or vendor-specific extensions. Apply only to already-extracted sensor lines (strip bridge debug prefixes).

```python
import re

def parse_sdi12_values(line, expected_address):
    line = line.rstrip("\r\n")
    if not line or line[0] != expected_address:
        raise ValueError("Unexpected SDI-12 address")
    rest = line[1:]
    fields = re.findall(r"[+-](?:\d+(?:\.\d*)?|\.\d+)", rest)
    if not fields or "".join(fields) != rest:
        raise ValueError("Malformed or unsupported SDI-12 data")
    return [float(field) for field in fields]

assert parse_sdi12_values("0+21.7-0.35\r\n", "0") == [21.7, -0.35]
assert parse_sdi12_values("A+0+12.5-8\r\n", "A") == [0.0, 12.5, -8.0]
```

An application should also check the announced number of measurements over all D blocks, sensor-defined units, plausibility, measurement timeout and optional CRC. Do not use a numeric value from an invalid/late response as a new measurement.

#### Low-power and LoRaWAN integration

Establish sensor acquisition over USB before starting LoRaWAN. For a duty-cycled node, design an explicit state machine: enable the switched rail → allow sensor startup → issue M/C command → wait correctly → retrieve and validate all data → encode timestamp/status and measured values → transmit within applicable regional limits → put sensor and Core into sleep. Refer to [RAK4631 LoRaWAN firmware and join guide](rak-rak4631-wisblock-lpwan-module-arduino.md). The RAK13010 itself has no network credentials or AT-command firmware.

Do not assume turning off WB\_IO2 de-energizes an **external** 12 V sensor rail; distinguish the switched logic supply and selected sensor power path. Before cutting power, release the bus, account for external devices and avoid backfeeding unpowered GPIO. If externally powered sensors remain active, their current continues to count in the system budget. The following estimate illustrates why the boost converter rating is not a battery current rating:

* 12 V × 100 mA sensor load = 1.2 W.
* At 3.7 V battery and hypothetical 85% conversion efficiency, input current ≈ 1.2/(3.7 × 0.85) ≈ 382 mA, excluding other modules.
* At the 12 V × 300 mA upper sensor output rating, the same assumption implies roughly 1.14 A input before additional loads.

These are calculation examples, not measured RAK13010 efficiency or recommended continuous loads. Confirm real battery discharge ability, regulator limits, connectors, voltage droop, losses and sensor startup peaks. Log current during sensor standby, conversion, LoRa transmit and sleep. If radio operations disrupt timing, separate SDI-12 transactions from radio work; avoid long unbounded blocking delays.

### Troubleshooting and FAQs

| Problem                                          | Checks in order                                                                                                                                                                                                                                                                          |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAK13010 has no 12 V output                      | Disconnect power, verify J3 pair, base slot seating, VBAT and 3V3\_S; inspect IO2 HIGH in firmware, measure the documented supply pins. Test no load first. Do not exceed rating.                                                                                                        |
| External source connected but sensor not powered | Check J3 2–3, external +12 V on J2 pin 1 and GND on pin 4, output wiring by labels, regulated source and polarity. Do not connect two power sources together.                                                                                                                            |
| No response to a known address                   | Confirm one sensor, correct DATA/GND, compatible voltage, startup delay, address case, library header/board, TX/RX/OE GPIO use. Use verbatim bridge mode and exact terminator.                                                                                                           |
| Wrong data or unexpected response length         | Confirm M/C response time and count, issue D0 onward, check CR LF and sign-separated values, sensor manual, optional CRC; don't use fixed 2 s delay for slow sensors.                                                                                                                    |
| Identical address sensors collide                | Disconnect all but one, query and individually change/schedule addresses. Check addresses again after saving; avoid simultaneous response.                                                                                                                                               |
| Works with USB but fails on battery              | Verify VBAT under load, boost overhead, sensor startup, power-on sequence, peak load, USB wait timeout and radio join separately.                                                                                                                                                        |
| Deep sleep current high                          | Measure module and system separately; inspect converter EN/IO2, bus release, external sensor rail and Core wakeups. See [manufacturer forum discussion](https://forum.rakwireless.com/t/high-deepsleep-consumption-sdi-12-rak13010/10679) as context, not a universal current guarantee. |
| Compile or upload fails                          | Check Core type (Arduino versus RUI3), board package/library versions and include name. Remove incompatible library duplicates; compile the unchanged official example.                                                                                                                  |
| Two I/O devices conflict on RAK19011             | Both IO sockets share IO2/4/5/6 and buses. Use the slot map and tool, remove conflicting device or redesign.                                                                                                                                                                             |
| Serial port lost                                 | Re-enumerate USB after reset, select correct Core's bootloader procedure. Do not flash another model.                                                                                                                                                                                    |
| Bus waveform wrong                               | Check DATA relative to ground, inverse logic, wake sequence, even parity, direction and shared-line contention. Avoid permanently driving data.                                                                                                                                          |
| Response works through USB but not LoRaWAN       | Validate sensor response independently and then dummy uplink; inspect join, regional band, payload size/decoder, measurement timing and different power states.                                                                                                                          |

**Does the RAK13010 supply the sensors?** The onboard boost provides nominal 12 V and is rated up to 300 mA total. Alternatively select external 12 V via the jumper and prescribed wiring.

**Can RAK13010 read a Modbus probe?** Not directly. The protocol and physical interface differ; use an appropriate RS485 module.

**How many sensors can I connect?** The address space and physical bus capability do not guarantee a particular sensor count. Verify unique addresses, cable characteristics, maximum total current, loading and application timing; some sensors only allow a subset of addresses.

**What is the correct baud rate?** USB serial is 115200 in the sample firmware; the actual field bus is SDI-12 at 1200 baud with its own byte framing and inverse logic.

**Is it necessary to flash RAK13010?** No separate application flash is documented for the interface. Flash the supported WisBlock Core with the compatible library/example or your own validated logger application.

### Downloads and technical documents

| Manufacturer resource                                                                                                                                                                                                                                                                    | Purpose                                                                                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [RAK13010 overview](https://docs.rakwireless.com/product-categories/wisblock/rak13010/overview/)                                                                                                                                                                                         | Product capabilities and resource map                                                                               |
| [RAK13010 datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak13010/datasheet/)                                                                                                                                                                                       | Pinout, electrical table, PCB layout, supply modes and schematics; all seven datasheet illustrations embedded above |
| [RAK13010 STEP](https://downloads.rakwireless.com/3D_File/WisBlock/3D_RAK13010.stp)                                                                                                                                                                                                      | Board mechanical model                                                                                              |
| [40-pin male WisConnector STEP](https://downloads.rakwireless.com/3D_File/Accessory/WisConnector/M40S1003K6M.stp)                                                                                                                                                                        | Mating connector model                                                                                              |
| [WisBlock Quick Start](https://docs.rakwireless.com/product-categories/wisblock/quickstart?intcampaign=rak13010_wisblock_sdi-12_module_documentation_product_overview_page\&intcontent=documentation_link\&intmedium=organic\&intsource=docs_center\&intterm=wisblock_quick_start_guide) | Platform installation and assembly                                                                                  |
| [WisBlock source and additional logger examples](https://github.com/RAKWireless/WisBlock/)                                                                                                                                                                                               | Address Change, Check All Addresses, Concurrent Logger and other examples                                           |
| [RAK13010-SDI12 library repository](https://github.com/RAKWireless/RAK13010-SDI12)                                                                                                                                                                                                       | Library source, API reference, three example sketches and license                                                   |
| [Library metadata/version](https://github.com/RAKWireless/RAK13010-SDI12/blob/main/library.properties)                                                                                                                                                                                   | Version 1.0.1 in file                                                                                               |
| [Custom WisBlock IO module tutorial](https://learn.rakwireless.com/hc/en-us/articles/26743881131927-How-To-Make-Your-Own-WisBlock-IO-Board)                                                                                                                                              | Expansion design                                                                                                    |
| [SDI-12 specification](https://www.sdi-12.org/specification.php)                                                                                                                                                                                                                         | Protocol electrical and command standard; current revision listed on standards site                                 |
| [SDI-12 v1.4 20 February 2023 PDF](https://www.sdi-12.org/current_specification/SDI-12%20Specification%201.4%20February%2020%202023.pdf)                                                                                                                                                 | Full protocol document                                                                                              |
| [Manufacturer support forum](https://forum.rakwireless.com/)                                                                                                                                                                                                                             | Sensor/firmware-specific integration issues                                                                         |

STEP files are official linked downloads, not locally opened or verified for dimensions. Check the exact sensor datasheet and its wiring diagram separately; RAK13010 documentation cannot specify every third-party sensor's outputs. The module does not have a separate firmware image.

### References and validation

Both product-specific documentation chapters (overview and datasheet) were reviewed, along with the manufacturer's library README, version file and three actual GitHub example sketches. All seven official datasheet illustrations appear with captions, including schematic, timing, mechanical drawings and pinout. The source discrepancy between connector RXD/TXD names and Core IO5/IO6 aliases is explained; J2 wiring not specified in prose must be checked from board/schematic before energizing. The extra diagnostic and parser are original engineering examples; no physical sensor, Arduino build, firmware upload or LoRaWAN transmission was tested. Manufacturer order code 100100 was verified; no exact active OpenELAB SKU/store page was established. Source review: 24 December 2026.

**Related OpenELAB guides:** [RAK19011 hardware and slot pinouts](rak-rak19011-wisblock-base-dual-io-base-board-with-power-slot.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7431 Modbus RS485 converter](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md) · [RAKwireless hub](./) · [Documentation map](/broken/pages/4WIhDtGM3XKUgz30hwTk).
