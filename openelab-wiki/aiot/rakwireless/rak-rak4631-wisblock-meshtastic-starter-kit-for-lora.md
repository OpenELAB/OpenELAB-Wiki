---
keywords:
  - RAK4631 WisBlock Meshtastic Starter Kit
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete OpenELAB engineering guide for RAK4631 WisBlock Meshtastic Starter
  Kit, based on official RAKwireless documentation with setup, examples,
  verification, troubleshooting and source links.
---

# RAK4631 WisBlock Meshtastic Starter Kit Engineering Guide

{% hint style="info" %}
This page is model-specific. Match the exact hardware suffix, regional band, firmware lane and accessory option before following a procedure.
{% endhint %}

## Official sources

* [RAKwireless product documentation](https://docs.rakwireless.com/product-categories/meshtastic/wismesh-starter-kit/)
* [RAKwireless documentation center](https://docs.rakwireless.com/)

## Kit purpose

The official kit combines a WisBlock nRF52840 core, sensor modules, enclosure parts and a 2 dBi antenna for a configurable Meshtastic node, tracker or weather station.

## Assembly and first message

1. Assemble the core, base and selected modules with power removed.
2. Confirm the antenna is connected before radio transmission.
3. Flash the Meshtastic firmware matching the board and regional band.
4. Set the region in Meshtastic and use a unique node name.
5. Confirm battery voltage and radio status.
6. Place a second known-good Meshtastic node nearby and send a short text message.
7. Confirm the received message, node ID and channel settings.

## Troubleshooting

No radio traffic usually means region, antenna, firmware target or channel mismatch. A node that resets under transmit load needs battery, connector and power-path inspection. Keep sensor modules disconnected during the first radio-only test.

## Validation and support

Record model, revision, region, firmware, power source, antenna and the first error log when requesting support. Commands and examples were source-reviewed. Physical hardware testing was not performed in this editorial pass.
