---
keywords:
  - RAK7268CV2 WisGate Edge Lite 2 Indoor LoRaWAN Gateway
  - RAKwireless setup
  - LoRaWAN
description: >-
  Complete RAK7268CV2 guide covering antenna safety, power, LED states, AP mode,
  Ethernet, Wi-Fi client mode, LTE variants, reset, network-server setup and
  recovery.
---

# RAK7268CV2 WisGate Edge Lite 2 Indoor LoRaWAN Gateway Engineering Guide

{% hint style="info" %}
This guide consolidates the current official RAKwireless documentation for the exact model and adds OpenELAB verification checkpoints, integration boundaries and troubleshooting.
{% endhint %}

## Official source set

* [RAK7268 documentation](https://docs.rakwireless.com/product-categories/wisgate/rak7268/)\n- [RAK7268 quick start](https://docs.rakwireless.com/product-categories/wisgate/rak7268/quickstart/)\n- [RAKwireless documentation center](https://docs.rakwireless.com/)

## Prerequisites

Prepare the RAK7268CV2, LoRa antenna, Ethernet cable and a Windows, macOS or Linux computer. Cellular variants must be powered off before inserting or removing a SIM.

## Safe power-on

1. Attach the LoRa antenna to the RP-SMA connector.
2. Connect the supplied 12 V adapter or a supported PoE injector.
3. Power on and observe the status LEDs.
4. Keep the antenna attached during all radio tests.

Do not power the gateway with an open LoRa antenna port.

## LED interpretation

* PWR on means power is present.
* Breathing indicates the system is up.
* ETH on means link, flicker means transfer.
* LoRa on means the radio is up, flicker means radio traffic.
* WLAN slow flicker indicates disconnected STA mode, on indicates connected.
* LTE LED patterns distinguish searching, idle and data transfer on cellular variants.

## First access through Wi-Fi AP mode

The default AP SSID is **RAK7268\_XXXX**, where XXXX is derived from the MAC address. Connect to the open AP and browse to **192.168.230.1**. The documented initial credentials are username `root`, password `root`.

Change the password and secure or disable the open AP immediately after the first login.

## Ethernet access

Connect the gateway ETH port to the network. For the documented direct-link path, the gateway uses a link-local address derived from the MAC. Set the computer to the same subnet if necessary, open the web UI and then move the gateway to the production network.

## Internet backhaul

In the web UI, choose Wi-Fi client mode, scan for the SSID, select encryption and enter the key. For Ethernet, connect to a DHCP router and confirm the assigned address. Cellular variants require a valid SIM and APN configuration.

## LoRaWAN commissioning

1. Select the correct regional channel plan.
2. Confirm gateway time synchronization.
3. Configure packet-forwarder/network-server credentials.
4. Register the gateway EUI with the server.
5. Start with one known node and verify uplinks.
6. Record gateway firmware, region, backhaul and antenna details.

## Reset and recovery

A short reset press restarts the gateway. Holding reset for at least five seconds restores factory settings. Back up the configuration before resetting, and re-check region and security settings afterward.

## Troubleshooting

* **No AP** — check WLAN LED, reboot, then use Ethernet.
* **No web UI** — verify subnet and address, then try the documented AP mode.
* **No LoRa traffic** — inspect antenna, region, packet-forwarder state and node credentials.
* **LTE unavailable** — power off before SIM changes, verify APN and signal.
* **Unexpected factory reset behavior** — avoid long reset presses during normal operation.

## Official diagrams and downloads

Use the official source selector for the product overview, quick start, network-server guide and datasheet. It includes top/back-panel diagrams, LED references, web-login figures, Wi-Fi and Ethernet configuration screenshots.

## Validation

The official pages, diagrams, download selectors and procedures were reviewed on 23 December 2026. Hardware operation was not performed in this editing session.
