---
keywords:
  - RAK2287 WisLink LPWAN Concentrator Raspberry Pi 4 Kit
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete OpenELAB engineering guide for RAK2287 WisLink LPWAN Concentrator
  Raspberry Pi 4 Kit, based on official RAKwireless documentation with setup,
  examples, verification, troubleshooting and sourc
---

# RAK2287 WisLink LPWAN Concentrator Raspberry Pi 4 Kit Engineering Guide

{% hint style="info" %}
This page is model-specific. Match the exact hardware suffix, regional band, firmware lane and accessory option before following a procedure.
{% endhint %}

## Official sources

* [RAKwireless product documentation](https://docs.rakwireless.com/product-categories/wislink/rak2287/installation-guide/)
* [RAKwireless documentation center](https://docs.rakwireless.com/)

## What the kit contains

The official installation guide identifies the RAK2287 concentrator, Raspberry Pi 3/4 host, RAK2287 Pi HAT, LoRa and GPS antennas, SD card/card reader and firmware tools. The module is based on Semtech SX1302 and uses a mini-PCIe form factor with SPI and integrated ZOE-M8Q GPS.

## Image installation

1. Download the current RAK2287 firmware from the official documentation page.
2. Insert the SD card into the computer.
3. Use Balena Etcher or the current RAKwireless image tool to write the image.
4. Boot the Raspberry Pi with the RAK2287 HAT installed and both LoRa and GPS antennas connected.
5. Confirm that the concentrator is detected and that the gateway service starts.
6. Configure the regional channel plan and packet-forwarder credentials.

## First gateway check

Inspect service logs, GPS lock and concentrator detection before registering the gateway with a network server. A Raspberry Pi boot does not prove that the SX1302 concentrator is communicating over SPI.

## Safety and recovery

Never transmit with the RF port open. Keep a known-good SD-card image and record the gateway EUI, region and firmware version before upgrades.

## Validation and support

Record model, revision, region, firmware, power source, antenna and the first error log when requesting support. Commands and examples were source-reviewed. Physical hardware testing was not performed in this editorial pass.
