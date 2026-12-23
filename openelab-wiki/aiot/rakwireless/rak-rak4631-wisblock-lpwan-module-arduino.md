---
keywords:
  - RAK4631 WisBlock LPWAN Module Arduino
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete OpenELAB engineering guide for RAK4631 WisBlock LPWAN Module Arduino,
  based on official RAKwireless documentation with setup, examples,
  verification, troubleshooting and source links.
---

# RAK4631 WisBlock LPWAN Module Arduino Engineering Guide

{% hint style="info" %}
This page is model-specific. Match the exact hardware suffix, regional band, firmware lane and accessory option before following a procedure.
{% endhint %}

## Official sources

* [RAKwireless product documentation](https://docs.rakwireless.com/product-categories/wisblock/rak4631/quickstart/)
* [RAKwireless documentation center](https://docs.rakwireless.com/)

## Hardware and firmware boundary

RAK4631 combines an nRF52840 MCU and Semtech SX1262 LoRa transceiver. It supports LoRaWAN and LoRa point-to-point communication. RAK4631 and RAK4631-R share hardware but use different firmware lanes. This page targets the Arduino BSP, not RUI3 firmware.

## Arduino first program

1. Assemble the RAK4631 on a compatible WisBlock Base.
2. Install Arduino IDE from Arduino's official installer.
3. Install the RAKwireless Arduino BSP.
4. Select the **WisBlock Core RAK4631** board and the correct serial port.
5. Open a RAK4631 example from the WisBlock examples repository.
6. Compile and upload over USB.
7. Open Serial Monitor and verify boot output before configuring LoRaWAN keys.

PlatformIO is also supported. Install the PlatformIO BSP and add the libraries required by the selected example.

## LoRaWAN commissioning

Select the regional band, configure OTAA credentials, join a known network and verify an uplink before adding sensors. Keep the region and radio settings in source control. Do not use ordinary RAK4631 LoRa examples with RAK4631-R RUI3 firmware without converting the firmware lane.

## Low-power check

Measure sleep current only after disabling debug output and confirming the board's power path. A current value from a datasheet is not a measurement of a complete WisBlock assembly.

## Validation and support

Record model, revision, region, firmware, power source, antenna and the first error log when requesting support. Commands and examples were source-reviewed. Physical hardware testing was not performed in this editorial pass.
