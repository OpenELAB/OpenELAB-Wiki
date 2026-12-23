---
keywords:
  - RAK4631
  - RAK4631 WisBlock
  - RAK4631 LoRaWAN setup
  - RAK4631 Arduino
  - RAK4631 PlatformIO
  - RAK4631 Meshtastic
  - RAK4631 pinout
description: >-
  Comprehensive RAK4631 WisBlock LPWAN Module guide covering nRF52840 and SX1262
  hardware, regional variants, pinout, Arduino, PlatformIO, LoRaWAN, BLE,
  Meshtastic, power, bootloader recovery and integr
---

# RAK4631 WisBlock LPWAN Module Engineering Guide

{% hint style="info" %}
**Model:** RAK4631 WisBlock Core · **OpenELAB scope:** RAK4631 Arduino/BSP variant

This guide combines the official RAKwireless product overview, installation guide, quick-start guide, datasheet, Meshtastic setup and bootloader documentation into one engineering workflow. The **RAK4631** Arduino/BSP firmware lane is different from the hardware-identical **RAK4631-R** RUI3 lane.
{% endhint %}

## What the RAK4631 is

RAK4631 is a WisBlock Core built around the Nordic nRF52840 MCU and Semtech SX1262 LoRa transceiver. It supports LoRaWAN 1.0.2, LoRa point-to-point communication and Bluetooth Low Energy 5.0. The breakout exposes the RAK4630 pins through WisBlock connectors, USB, UART, I2C, GPIO, SWD and optional NFC-related pins.

The module is intended to be installed on a compatible WisBlock Base. It is a core module, not a complete standalone sensor node. Sensor modules, IO modules, base boards, antennas, batteries and enclosures are separate compatibility decisions.

## Official source set

* [RAK4631 product overview](https://docs.rakwireless.com/product-categories/wisblock/rak4631/)
* [RAK4631 datasheet and hardware reference](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/)
* [RAK4631 installation guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/installation-guide/)
* [RAK4631 quick-start guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/quickstart/)
* [WisBlock general quick start](https://docs.rakwireless.com/product-categories/wisblock/quickstart/)
* [RAKwireless WisBlock examples](https://github.com/RAKWireless/WisBlock)
* [RAKwireless Arduino BSP](https://github.com/RAKWireless/RAK4631-Arduino)
* [RAKwireless store product family](https://store.rakwireless.com/products/rak4631-lpwan-node)

The official documentation page exposes downloadable selections for the product overview, installation guide, quick start, Meshtastic setup, bootloader update, Amazon Sidewalk starter kit and datasheet. Use the source page's download selector when a local PDF or image archive is required.

## Hardware identity and firmware boundary

| Item                        | RAK4631                                      |
| --------------------------- | -------------------------------------------- |
| MCU                         | Nordic nRF52840                              |
| LoRa transceiver            | Semtech SX1262                               |
| LoRaWAN                     | 1.0.2                                        |
| BLE                         | Bluetooth Low Energy 5.0                     |
| LoRa transmit power         | Up to 22 dBm in the documented PA boost mode |
| BLE transmit power          | -20 to +4 dBm in 4 dB steps                  |
| Sleep current               | 2.0 µA, LoRa and BLE asleep                  |
| Operating temperature       | -40 °C to +85 °C                             |
| Module size                 | 20 × 30 mm                                   |
| Recommended MCU/LoRa supply | 3.3 V nominal, with documented limits        |
| Development paths           | Arduino IDE or PlatformIO                    |
| Debug                       | USB through the WisBlock Base, exposed SWD   |

RAK4631 and RAK4631-R share common hardware but are **not interchangeable firmware targets**. RAK4631 uses the Arduino nRF52840 BSP. RAK4631-R uses RUI3 APIs and AT commands. Do not flash RUI3 firmware onto an Arduino-lane device unless you intentionally follow RAKwireless' conversion procedure.

## Regional variant selection

The RAK4630 radio variant must match the regulatory band.

| Variant    | Typical regions documented by RAKwireless                  |
| ---------- | ---------------------------------------------------------- |
| RAK4631(L) | EU433 and CN470                                            |
| RAK4631(H) | EU868, US915, AU915, KR920, AS923-1/2/3/4, IN865 and RU864 |

The exact ordered SKU and regional firmware must be confirmed before deployment. A gateway configured for EU868 cannot be used as evidence that a US915 or AS923 device is correctly configured.

## Board architecture and signal path

The nRF52840 communicates with the SX1262 over an internal SPI bus.

| SX1262 signal | nRF52840 pin | Function                |
| ------------- | ------------ | ----------------------- |
| NSS           | P1.10        | SPI chip select         |
| SCK           | P1.11        | SPI clock               |
| MOSI          | P1.12        | SPI master output       |
| MISO          | P1.13        | SPI master input        |
| BUSY          | P1.14        | Transceiver busy signal |
| DIO1          | P1.15        | Radio event interrupt   |
| NRESET        | P1.06        | Radio reset             |

For custom SX1262 firmware, the official datasheet additionally requires DIO2 antenna-switch control, DIO3 TCXO control and the SX1262 DC-DC regulator. Do not initialize the schematic's P1.07 antenna-switch path as a substitute for DIO2.

## WisConnector pinout

The following table is the official WisConnector mapping for the RAK4631 breakout.

| Pin | Signal     | Pin | Signal     |
| --- | ---------- | --- | ---------- |
| 1   | VBAT       | 2   | VBAT       |
| 3   | GND        | 4   | GND        |
| 5   | 3V3        | 6   | 3V3        |
| 7   | USB+       | 8   | USB-       |
| 9   | VBUS       | 10  | SW1        |
| 11  | UART1\_TX  | 12  | UART1\_RX  |
| 13  | RST        | 14  | LED1       |
| 15  | LED2       | 16  | QSPI\_DIO3 |
| 17  | 3V3        | 18  | 3V3        |
| 19  | I2C1\_SDA  | 20  | I2C1\_SCL  |
| 21  | AIN0       | 22  | AIN1       |
| 23  | BOOT0      | 24  | QSPI\_DIO2 |
| 25  | QSPI\_CE   | 26  | SCLK       |
| 27  | QSPI\_DIO1 | 28  | QSPI\_DIO0 |
| 29  | IO1        | 30  | IO2        |
| 31  | IO3        | 32  | IO4        |
| 33  | UART2\_TX  | 34  | UART2\_RX  |
| 35  | I2C2\_SDA  | 36  | I2C2\_SCL  |
| 37  | IO5\_NFC1  | 38  | IO6\_NFC2  |
| 39  | GND        | 40  | GND        |

NFC is disabled by default to preserve low-power behavior. Treat the alternate NFC pins as a deliberate feature selection, not a general-purpose GPIO assumption.

## Electrical and RF limits

The documented recommended operating range is 2.0–3.6 V for the MCU domain, with 3.3 V nominal operation. USB VBUS is specified around 5 V within the documented tolerance. Absolute maximum ratings are not operating targets.

The datasheet reports representative currents including approximately 2.0 µA sleep, 12.5 mA LoRa transmit at 20 dBm, 92 mA LoRa transmit at 17 dBm, 9 mA BLE transmit at +4 dBm and 17 mA LoRa receive. These are component or mode conditions, not a complete WisBlock assembly budget. Sensors, LEDs, regulators, radio duty cycle and battery protection add to the system load.

## Mechanical installation

1. Power down the WisBlock Base.
2. Place the RAK4631 into the Base CPU slot with the connectors aligned.
3. Press evenly on the connector area. Do not flex the PCB.
4. Install the screws and standoffs before moving the assembly.
5. Install compatible sensor or IO modules in their documented slots.
6. Connect both LoRa and BLE antennas to their labeled IPEX connectors before enabling either transceiver.

RAKwireless provides official board-overview, mounting, schematic, mechanical-dimension and WisConnector drawings on the datasheet page. Use those drawings for enclosure and custom-carrier work rather than estimating from photographs.

## Power, battery and solar

The WisBlock Core can be powered by USB or through the connected WisBlock Base. The Base determines battery and solar polarity and charging behavior.

* Use only the documented 3.7–4.2 V rechargeable LiPo range.
* Use only a supported 5 V solar panel.
* Do not connect a 12 V solar panel to a WisBlock charging input.
* Check battery wire polarity on the actual Base. JST connector shape does not guarantee polarity.
* Disconnect a non-rechargeable battery before connecting USB. Non-rechargeable cells are not supported for the charging path.

Do not use the RAK4631 current figures as a substitute for measuring the complete Base, sensor and radio assembly.

## Arduino IDE setup

1. Install Arduino IDE from Arduino's official installer.
2. Install the RAKwireless Arduino BSP using the RAKwireless BSP instructions.
3. Select **WisBlock Core RAK4631** in the board list.
4. Connect the Base USB port.
5. Select the enumerated serial port.
6. Open a RAK4631 or common WisBlock example.
7. Compile and upload.
8. Open Serial Monitor and verify the boot banner.

The current RAKwireless quick start warns that the guide is for Arduino-lane RAK4631 and does not directly apply to RAK4631-R.

## PlatformIO setup

Install the RAKwireless PlatformIO BSP and use the WisBlock examples repository. Keep the board definition, framework version and library dependencies in the project repository. Build a minimal blink or serial example before adding LoRaWAN and sensor libraries.

A PlatformIO build that succeeds for another nRF52840 board does not prove RAK4631 radio pin, antenna-switch, TCXO or regional compatibility.

## First radio-independent test

Before troubleshooting LoRaWAN, upload a serial or LED example. Verify:

* USB enumeration is stable.
* The selected board is RAK4631.
* Reset and upload complete without bootloader errors.
* Serial output appears at the example's documented baud rate.
* The LED or GPIO output changes as expected.

This separates USB, bootloader and MCU problems from RF and network problems.

## LoRaWAN commissioning

Use the official RAK4631 LoRaWAN examples and select the exact regional band.

1. Create an OTAA device record on the network server.
2. Record DevEUI, JoinEUI/AppEUI and AppKey securely.
3. Select the matching region in the firmware.
4. Upload the example.
5. Watch the serial log for join attempts.
6. Verify a successful join, frame counter and uplink payload.
7. Decode the payload using the exact example version.
8. Test downlink only after uplink is stable.

Do not reuse keys or region settings from another board. Confirm duty-cycle, sub-band, data-rate and power requirements for the deployment region.

## LoRa point-to-point

The SX1262 also supports LoRa point-to-point mode. Both endpoints must match frequency, bandwidth, spreading factor, coding rate, sync word, preamble and transmit power. Begin with two devices on a short, legal bench link and a small payload. A successful point-to-point packet does not validate LoRaWAN join credentials or gateway configuration.

## BLE development

RAK4631 exposes BLE through the nRF52840. Start from a BLE example and verify advertising and connection on a known phone or host before combining BLE with LoRa. Document connection interval, payload size and radio coexistence assumptions when measuring battery life.

## Meshtastic

Meshtastic uses a separate firmware and configuration path. Use the official RAK4631 Meshtastic setup page and match the firmware target, regional band and antenna. A Meshtastic node is not a LoRaWAN node until it is flashed and configured for the LoRaWAN application again.

First test with two nearby nodes, confirm the region and send a short text message. Keep a recovery path to the bootloader before changing firmware.

## Bootloader and recovery

When upload fails, separate application failure from bootloader failure.

1. Disconnect external sensors and battery loads.
2. Connect USB through the WisBlock Base.
3. Identify the bootloader serial/USB device.
4. Enter the documented bootloader mode.
5. Flash only the RAK4631 Arduino firmware intended for the board.
6. Re-select the normal serial port after reboot.
7. Re-upload the minimal serial example before restoring the full application.

Do not use RAK4631-R RUI3 images in an Arduino-lane recovery procedure.

## Example project structure

```
rak4631-project/
├── platformio.ini
├── src/
│   └── main.cpp
├── include/
│   └── device_config.h
├── lib/
├── test/
└── docs/
    ├── hardware-revision.md
    ├── region-and-antenna.md
    └── commissioning-log.md
```

Store region, keys, firmware version, library versions, payload format and test logs with the project. Keep secrets out of public repositories.

## Troubleshooting

### Upload fails or the device disappears

Check USB cable/data path, Base power, selected board, bootloader mode and whether a battery or accessory is causing a reset. Remove external modules and retry the minimal example.

### LoRa join never succeeds

Check regional variant, gateway band plan, OTAA keys, antenna connection, gateway coverage and duty-cycle restrictions. Compare the serial join log with a known-good device.

### Range is unexpectedly poor

Check the LoRa antenna connector, frequency match, cable loss, enclosure material, orientation and legal transmit-power limit. Never transmit without the antenna attached.

### Battery life is poor

Check radio duty cycle, sensor polling, LEDs, USB power, regulator quiescent current, BLE advertising and sleep entry. The 2.0 µA datasheet value applies to a defined sleep condition and is not the current of a complete running node.

### Sensor example conflicts with another module

Check I2C address, slot assignment, GPIO ownership, library version and module power control. Do not assume every WisBlock sensor example is safe to combine without checking bus and address conflicts.

## Official downloads and diagrams

The RAKwireless RAK4631 documentation page provides selectable downloads for:

* Product overview
* Installation guide
* Quick-start guide
* Meshtastic setup
* Bootloader update
* Amazon Sidewalk starter kit
* Datasheet
* Board overview and mounting drawing
* Mechanical dimensions
* WisConnector layout
* Schematic diagram
* WisConnector pin table
* RAK4631 module pinout

Use the official download selector rather than copying an old PDF or an unverified third-party mirror.

## Related OpenELAB pages

* [RAKwireless manufacturer hub](./)
* [RAK4631 Meshtastic Starter Kit](rak-rak4631-wisblock-meshtastic-starter-kit-for-lora.md)
* [WisBlock official documentation](https://docs.rakwireless.com/product-categories/wisblock/)
* [RAKwireless documentation center](https://docs.rakwireless.com/)

**Validation status:** official RAKwireless overview, datasheet, installation, quick-start and WisBlock documentation were reviewed on 23 December 2026. The official diagrams and downloads remain linked at their source so engineers receive the current revision. This page was not physically tested on an RAK4631 board during authoring.
