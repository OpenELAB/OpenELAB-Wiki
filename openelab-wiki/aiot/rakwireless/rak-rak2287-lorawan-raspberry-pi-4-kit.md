---
keywords:
  - RAK2287 WisLink LPWAN Concentrator Raspberry Pi 4 Kit
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete RAK2287 guide covering SX1302 hardware, Raspberry Pi assembly,
  firmware image installation, antennas, gateway configuration, GPS,
  network-server integration and recovery.
---

# RAK2287 WisLink LPWAN Concentrator Raspberry Pi 4 Kit Engineering Guide

{% hint style="info" %}
This guide consolidates the current official RAKwireless documentation for the exact model and adds OpenELAB verification checkpoints, integration boundaries and troubleshooting.
{% endhint %}

## Official source set

* [RAK2287 documentation](https://docs.rakwireless.com/product-categories/wislink/rak2287/)\n- [RAK2287 installation guide](https://docs.rakwireless.com/product-categories/wislink/rak2287/installation-guide/)\n- [RAK2287 quick start](https://docs.rakwireless.com/product-categories/wislink/rak2287/quickstart/)\n- [RAK2287 network-server guide](https://docs.rakwireless.com/product-categories/wislink/rak2287/lorawan-network-server-guide/)\n- [RAK2287 firmware downloads](https://downloads.rakwireless.com/)

## Product architecture

RAK2287 is a mini-PCIe LPWAN concentrator based on Semtech SX1302. The kit uses a Raspberry Pi host and RAK2003/RAK2287 HAT. The concentrator also includes a ZOE-M8Q GPS receiver. It is a gateway concentrator, not an end sensor.

## Required hardware

* RAK2287 concentrator
* Raspberry Pi 3 or 4, with the kit option determining the included host
* RAK2287 Pi HAT
* LoRa antenna and GPS antenna
* 16 GB or larger SD card and card reader
* Stable Raspberry Pi power supply
* PC with Balena Etcher or another verified image writer

## Official assembly procedure

1. Download the latest RAK2287 Raspberry Pi firmware image.
2. Write it to the SD card with Balena Etcher and wait for **Flash Complete**.
3. Insert the RAK2287 into the HAT mini-PCIe connector at approximately 45 degrees.
4. Press the card down evenly and secure both screws.
5. Connect the LoRa and GPS u.FL pigtails to the correctly labeled ports.
6. Attach the HAT to the Raspberry Pi 40-pin connector.
7. Insert the flashed SD card.
8. Power the Raspberry Pi. The official guide recommends at least a 2 A supply.

Never power the concentrator with the RF antennas disconnected.

## First gateway checkpoint

After boot, verify that the concentrator service detects the SX1302, that the GPS path is visible and that the gateway region/channel plan matches the intended network server. A Raspberry Pi login alone does not prove that SPI communication with the concentrator works.

## Network-server integration

Record the gateway EUI, region, packet-forwarder mode, GPS status and firmware version. Configure the network server with the exact gateway identifier and frequency plan. Validate one uplink from a known LoRaWAN node before adding field devices.

## Recovery and troubleshooting

* **No boot** — reflash a spare SD card and check the Raspberry Pi supply.
* **No concentrator** — reseat the mini-PCIe card, check the HAT connector and inspect SPI/device logs.
* **No packets** — confirm region, antenna, channel plan and packet-forwarder credentials.
* **No GPS** — check the GPS antenna connection and allow a clear sky view.
* **Gateway resets during transmit** — inspect the 5 V supply, cable and thermal conditions.

## Official diagrams and downloads

Use the source selector for the product overview, installation guide, quick start, LoRaWAN network-server guide and datasheet. It includes the concentrator/HAT assembly diagram, antenna connection diagram, firmware image and hardware references.

## Validation

The official pages, diagrams, download selectors and procedures were reviewed on 23 December 2026. Hardware operation was not performed in this editing session.
