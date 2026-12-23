---
keywords:
  - RAK7268CV2 WisGate Edge Lite 2 Indoor LoRaWAN Gateway
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete OpenELAB engineering guide for RAK7268CV2 WisGate Edge Lite 2 Indoor
  LoRaWAN Gateway, based on official RAKwireless documentation with setup,
  examples, verification, troubleshooting and sourc
---

# RAK7268CV2 WisGate Edge Lite 2 Indoor LoRaWAN Gateway Engineering Guide

{% hint style="info" %}
This page is model-specific. Match the exact hardware suffix, regional band, firmware lane and accessory option before following a procedure.
{% endhint %}

## Official sources

* [RAKwireless product documentation](https://docs.rakwireless.com/product-categories/wisgate/rak7268/quickstart/)
* [RAKwireless documentation center](https://docs.rakwireless.com/)

## Required hardware

Prepare the gateway, Ethernet cable and a Windows, macOS or Linux computer. Cellular variants require power-off before inserting or removing the SIM card.

## Safe first boot

1. Attach the LoRa antenna to the RP-SMA connector before powering the gateway.
2. Use the supplied 12 V adapter or a supported PoE injector.
3. Connect Ethernet and wait for the boot/status LED.
4. Open the gateway's management interface using the address shown by the network or AP mode.
5. Set the region, administrator credentials, network backhaul and packet-forwarder settings.
6. Confirm gateway status, time synchronization and concentrator health.
7. Register the gateway EUI with the selected LoRaWAN network server.

Never power the gateway with the LoRa antenna port open. The official quick start documents LED states, AP mode, factory reset and network-search indicators.

## Recovery

A long press of the documented reset control restores factory settings. Save the configuration before changing firmware. Verify the regional channel plan after recovery because a factory reset can remove customized settings.

## Validation and support

Record model, revision, region, firmware, power source, antenna and the first error log when requesting support. Commands and examples were source-reviewed. Physical hardware testing was not performed in this editorial pass.
