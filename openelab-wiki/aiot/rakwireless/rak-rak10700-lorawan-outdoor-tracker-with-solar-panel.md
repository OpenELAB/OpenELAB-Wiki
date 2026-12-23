---
keywords:
  - RAK10700
  - RAK10700 GNSS tracker
  - WisBlock solar tracker
  - RAK10700 AT commands
  - RAK10700 LoRaWAN TTN
  - RAK10700 ChirpStack
  - RAK10700 Cayenne LPP decoder
  - RAK10700 firmware
  - RAK10700 solar battery
  - RAK10700 P2P
description: >-
  RAK10700 GNSS LoRaWAN tracker engineering guide: solar and battery setup, TTN,
  ChirpStack, Helium, AT commands, Cayenne LPP decoding, firmware and field
  diagnostics.
---

# RAK10700 GNSS LoRaWAN Outdoor Tracker: Solar, AT Commands and Setup

{% hint style="info" %}
**Exact model:** RAK10700 WisBlock GNSS Tracker for LoRaWAN, outdoor Unify enclosure with optional solar panel. [**View the RAK10700 manufacturer product and regional options**](https://store.rakwireless.com/products/rak10700-gnss-tracker-for-lorawan)**.**

The manufacturer identifies order code 116034 on its product page; an exact OpenELAB.io product/SKU and solar/battery option could not be verified. This guide covers the documented RAK10700, not a substitute tracker or assumed bundle.
{% endhint %}

### Product overview

The RAK10700 is a modular battery-operated GNSS tracker that reports location, battery and environmental sensor data over LoRaWAN or raw LoRa point-to-point (P2P). It combines a RAK4631 Core with a GNSS receiver, motion sensor and environmental sensor on a WisBlock Base and can be purchased with an outdoor enclosure and optional solar panel. For positioning, the receiver needs a usable satellite fix; for wide-area telemetry it needs a correctly configured regional LoRaWAN network and gateway. It is not a cellular tracker or Meshtastic node in its documented factory firmware.

![RAK10700 WisBlock GNSS tracker in Unify enclosure](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/unify-enclosure.png)

_RAK10700 WisBlock GNSS tracker in Unify enclosure. Source: RAKwireless official documentation._

![RAK10700 block diagram showing controller, positioning, acceleration and environment modules](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/modules1.png)

_RAK10700 block diagram showing controller, positioning, acceleration and environment modules. Source: RAKwireless official documentation._

Use this manual to select the right band and enclosure, install a suitable rechargeable battery, establish serial communication, provision TTN/ChirpStack/Helium, decode data, update firmware and troubleshoot location or radio failures. [Manufacturer overview](https://docs.rakwireless.com/product-categories/wisblock/rak10700/overview/) · [Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak10700/datasheet/) · [Quick start](https://docs.rakwireless.com/product-categories/wisblock/rak10700/quickstart/) · [AT command manual](https://docs.rakwireless.com/product-categories/wisblock/rak10700/at-command-manual/).

#### Exact hardware and source-version differences

| Component   | Current product documentation                                  | Integration implications                                                                          |
| ----------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Base        | RAK19007                                                       | USB-C, battery and charging connectors; use the exact base pin map.                               |
| Core        | RAK4631 (nRF52840-class nRF52 MCU and SX1262 LoRa transceiver) | Runs tracker firmware, supports BLE and regional LoRa.                                            |
| GNSS        | RAK12501 / Quectel L76K                                        | Verify physical module before building custom firmware.                                           |
| Environment | RAK1906 / Bosch BME680                                         | Humidity, temperature, pressure, gas resistance.                                                  |
| Motion      | RAK1904 / ST LIS3DH                                            | Motion detection can trigger reports; factory payload does not carry acceleration axes.           |
| Enclosure   | IP65 enclosure described by quick start; optional solar        | Inspect actual variant, mounting and sealing; do not assume a battery or solar panel is included. |

The [open-source tracker project](https://github.com/RAKWireless/LPWAN-Tracker-Solution) describes an older RAK12500 u-blox or RAK1910 configuration with RAK5005-O base as well. Its custom firmware build is not automatically compatible with the newer RAK12501/L76K tracker. Confirm exact GNSS module, base, firmware and board target before changing source settings. The official product listing mentions Micro USB while the current quick start/datasheet show Type-C, and the enclosure dimensions also differ. The delivered unit and matching revision govern cables and enclosures. The datasheet lists LIS3DH ±18 g in its feature text, while the manufacturer product listing specifies ±16 g; use ±16 g as the verified store specification for the LIS3DH family and consult the sensor's own datasheet before selecting a measurement full-scale. The tracking firmware's published motion detection is not an acceleration measurement output.

### Applications

| Use case                           | Method                                                               | Key limitations                                                                               |
| ---------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Asset monitoring                   | Report GPS position with battery and environmental values            | Requires sky view and gateway coverage; not guaranteed theft-recovery or emergency service.   |
| Vehicle/fleet development          | Motion-triggered and periodic reporting                              | GNSS fixes, duty cycle and mobile coverage constrain update frequency; protect location data. |
| Agricultural/remote infrastructure | Solar-assisted battery node, pressure/temperature/humidity telemetry | Solar and battery budgets must be measured for local season, shade and reporting pattern.     |
| LoRaWAN coverage experiments       | Compare gateway uplink metadata and valid location fixes             | RSSI/SNR alone are not range or position accuracy guarantees.                                 |
| Standalone two-device LoRa link    | P2P and Cayenne LPP receiver                                         | No network server or built-in encryption of raw P2P payload; not LoRaWAN packet forwarding.   |
| Firmware development               | Adapt the open tracker application                                   | Match L76K versus older u-blox target and exact bootloader before programming.                |

### Specifications

| Parameter                                 | Manufacturer RAK10700 value or scope                                                                                                          |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Radio stack                               | LoRaWAN 1.0.2, OTAA or ABP; Class A and C in AT manual, B not supported                                                                       |
| Raw LoRa                                  | P2P mode with matched radio parameters                                                                                                        |
| BLE                                       | Supported by RAK4631; used in vendor firmware update tools                                                                                    |
| GNSS                                      | RAK12501/Quectel L76K in current docs; active integrated GPS antenna                                                                          |
| GPS antenna size / frequency              | 15 × 15 × 7 mm / 1575.42 MHz                                                                                                                  |
| Motion sensor                             | LIS3DH; vendor store specifies selectable ±2/4/8/16 g and output-rate range 1 Hz–5 kHz                                                        |
| Environmental sensor                      | BME680 gas resistance, relative humidity, temperature, pressure                                                                               |
| USB                                       | Current datasheet Type-C, 5 V DC and serial configuration; reset button                                                                       |
| Battery                                   | 3.7 V nominal rechargeable Li-ion/LiPo, up to 4.2 V; standard package no battery according to quick start, optional 3200 mAh variant in store |
| Typical GPS fixation time                 | Can take up to 45 s according to quick start; actual sky view, startup and environment can extend or prevent fix                              |
| Sleep current                             | 40 µA manufacturer-reported                                                                                                                   |
| RX current                                | 44 mA                                                                                                                                         |
| TX current values                         | 124/108/89/79/69 mA at reported power settings 20/17/13/10/7 dB (datasheet labels dB; do not interpret as EIRP)                               |
| Operation temperature                     | −40 to +60 °C for tracker, not a valid battery charging-temperature range                                                                     |
| Datasheet mechanical dimensions           | 95 mm W × 65 mm L × 58 mm H; approx. 211.2 g without battery; 3 mm material thickness                                                         |
| Manufacturer storefront enclosure variant | Unify 100 × 75 × 38 mm, optional solar version; confirm actual geometry before mount                                                          |
| Mounting                                  | Datasheet pole diameter 60–75 mm, wall/pole mounting; storefront lists separate Unify attachment kits                                         |
| Firmware release listed in datasheet      | V1.1.2, traditional DFU ZIP and UF2 package                                                                                                   |

Source: [official datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak10700/datasheet/), [quick start](https://docs.rakwireless.com/product-categories/wisblock/rak10700/quickstart/) and [product options](https://store.rakwireless.com/products/rak10700-gnss-tracker-for-lorawan). Current draw and enclosure values are not guarantees across all revisions or configurations.

#### Ordering band and radio region

The RAK10700 datasheet lists two commercial regional groupings: IN865/EU868/RU864, and US915/AU915/KR920/AS923. The RAK4630 H/L radio version and matching antenna matter. The AT manual also exposes codes for CN470/CN779/EU433, but their presence in firmware do not establish that every assembled tracker supports that band. Confirm hardware, antenna and local rules before enabling a radio band.

| AT+BAND code | Region  | Commercial tracker grouping                      |
| -----------: | ------- | ------------------------------------------------ |
|            0 | AS923-1 | US915/AU915/KR920/AS923                          |
|            1 | AU915   | same                                             |
|            2 | CN470   | Firmware code; not confirmed commercial grouping |
|            3 | CN779   | Firmware code; not confirmed commercial grouping |
|            4 | EU433   | Firmware code; not confirmed commercial grouping |
|            5 | EU868   | IN865/EU868/RU864                                |
|            6 | KR920   | US915/AU915/KR920/AS923                          |
|            7 | IN865   | IN865/EU868/RU864                                |
|            8 | US915   | US915/AU915/KR920/AS923                          |
|            9 | AS923-2 | Confirm local and network band                   |
|           10 | AS923-3 | Confirm local and network band                   |
|           11 | AS923-4 | Confirm local and network band                   |
|           12 | RU864   | IN865/EU868/RU864                                |

Use `AT+BAND=?` and `AT+MASK=?` to read configuration and match the actual gateway plan. The AT manual lists AU915/US915 masks 1–9 and CN470 1–12. The gateway's sub-band is not selected by copying a tutorial example. For local requirements and payload sizes consult the [LoRaWAN Regional Parameters](https://resources.lora-alliance.org/technical-specifications) applicable to your network and exact device. Regulatory certification and legal transmit settings depend on hardware and jurisdiction.

### Hardware and connections

#### USB and antenna system

![RAK10700 USB serial connector and reset access](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/usb-interface1.png)

_RAK10700 USB serial connector and reset access. Source: RAKwireless official documentation._

![Integrated active GPS antenna](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/gps_antenna.png)

_Integrated active GPS antenna. Source: RAKwireless official documentation._

![RAK10700 LoRa antenna](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/lora-antenna.png)

_RAK10700 LoRa antenna. Source: RAKwireless official documentation._

![RAK10700 BLE antenna](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/ble-antenna.png)

_RAK10700 BLE antenna. Source: RAKwireless official documentation._

The tracker includes separate LoRa, BLE and GNSS antenna paths. Inspect their connection at the documented ports before applying radio transmit power; do not force an IPEX connector or interchange GNSS and LoRa antennas. The manufacturer links its antenna data under the [RAK downloads center](https://downloads.rakwireless.com/); the product-specific antenna-file link resolves only to that index, so select exact antenna part/version from the shipped hardware. [RAK19007 pin definitions](https://docs.rakwireless.com/product-categories/wisblock/rak19007/datasheet?intcampaign=rak10700_wisblock_gnss_tracker_for_lorawan_documentation_datasheet_page\&intcontent=documentation_link%2F\&intmedium=organic\&intsource=docs_center\&intterm=rak19007_datasheet) and [RAK4631 Core engineering guide](rak-rak4631-wisblock-lpwan-module-arduino.md) provide the base/core connector references.

#### Battery installation, USB and solar

![Battery connection to internal WisBlock Base](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/battery-connect1.png)

_Battery connection to internal WisBlock Base. Source: RAKwireless official documentation._

![Battery placement inside the GNSS tracker enclosure](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/box-battery1.png)

_Battery placement inside the GNSS tracker enclosure. Source: RAKwireless official documentation._

![Battery cable and connector reference](https://images.docs.rakwireless.com/wisblock/rak10700/datasheet/connector.png)

_Battery cable and connector reference. Source: RAKwireless official documentation._

1. Inspect the enclosure variant and battery space; the standard quick start specifies no battery included. The storefront also offers an optional 3200 mAh rechargeable battery. Confirm what is supplied with the order, including the solar option.
2. Disconnect USB and any solar source before connecting a cell. Use a compatible protected rechargeable single-cell 3.7 V nominal Li-ion/LiPo (maximum 4.2 V), with correct voltage, connector and polarity per the actual RAK19007 base and cell datasheet. Matching battery connector is JST PHR-2, 2 mm pitch. Same shell does not prove same polarity.
3. Compare the actual board's connector labels, battery cable and polarity before mating. Secure the battery so it cannot move or press against components or antenna. Do not use a damaged, swollen or overheated cell.
4. Use a data-capable USB cable for a 5 V bench connection. The base charging circuit can charge the compatible battery; never connect primary/non-rechargeable cells to a charging path. Manufacturer quick start explicitly warns to unplug such a battery before USB configuration.
5. If the solar enclosure option is present, follow the actual base/panel connector documentation, verify panel rating and correct polarity, then check charge behavior and battery temperature against the cell's requirements. The tracker documentation does not specify a universal panel wattage, voltage or guaranteed solar runtime; do not connect an arbitrary panel or wire it directly to the rechargeable cell.
6. Reseat seals and strain relief after servicing. Bench check before final outdoor deployment. Do not claim IP65 for a modified enclosure or unsealed USB opening.

The current manufacturer listing offers pole vertical kit A, wall kit D, belt clip E, DIN rail F, magnet G, belt loop H, label I and hook-loop J as separate attachments. Select against the actual Unify enclosure and mechanical drawings; the older datasheet specifies 60–75 mm pole diameter, but do not apply it to a different bracket without checking its manual.

#### Installation for location acquisition

Mount in a location with a clear sky view and avoid metal shadowing of internal antennas; verify attachment strength and environmental suitability. During commissioning keep the tracker stationary in a known location and allow sufficient initialization time. A location fixation failure can occur while the LoRaWAN join works correctly, and vice versa. Treat missing or unchanged coordinates as invalid until verified against actual location and firmware behavior.

### Software and development resources

Factory configuration is via USB AT commands, not the generic RUI3 or Meshtastic command set. The current datasheet lists tracker firmware V1.1.2 in ZIP/UF2 formats. The open [LPWAN-Tracker-Solution](https://github.com/RAKWireless/LPWAN-Tracker-Solution) contains Arduino IDE and PlatformIO projects and dependencies such as WisBlock API, SX126x-Arduino, CayenneLPP, TinyGPSPlus, BME680 and the appropriate GNSS library. The older project refers to RAK12500/u-blox GNSS; confirm actual RAK12501/L76K code path before custom build. Do not install generic RAK4631 firmware or unrelated RAK3172 images on the tracker.

For serial configuration prepare a computer, USB data cable, network account/gateway in range and serial terminal such as [Termite](https://www.compuphase.com/software_termite.htm). The manufacturer demonstrates Windows; other systems may use a compatible terminal and locally enumerated USB serial port. Factory serial settings are fixed at 115200, 8 data bits, no parity, one stop bit (8N1), ASCII commands terminated by CR LF.

### Getting started: first connection and first valid uplink

#### Step 1 — Identify firmware and read settings

![GNSS tracker connected to the computer via USB](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/interfacing1.png)

_GNSS tracker connected to the computer via USB. Source: RAKwireless official documentation._

![Termite serial port setup at 115200 8N1](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/interfacing/connection-settings.png)

_Termite serial port setup at 115200 8N1. Source: RAKwireless official documentation._

![AT version-query result in the official serial terminal example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/interfacing/at-ver.png)

_AT version-query result in the official serial terminal example. Source: RAKwireless official documentation._

Connect USB, select the actual COM port (COM4 in the original illustration, not a universal value) and open the terminal. Send one command per line, with CR LF:

```
AT?
AT+VER=?
AT+STATUS=?
AT+BAND=?
AT+NWM=?
AT+SENDFREQ=?
```

**Expected result:** textual firmware/version and settings followed by OK. The help query uses a question mark, whereas reading the value is `=?`. If no reply, verify port, cable, line ending and firmware type. STATUS can reveal keys; save securely, do not upload to public logs. Record exact band, installed GNSS module, serial number, firmware, activation and current interval. If settings are being changed, reset with ATZ after saving, then reconnect serial because USB re-enumerates.

#### Step 2 — Choose network and activation

Use OTAA for a new production deployment: DevEUI and JoinEUI/AppEUI are 8 bytes each (16 hexadecimal characters); AppKey is 16 bytes (32 hex characters). ABP is an alternative with a 4-byte DevAddr and 16-byte NwkSKey/AppSKey. Do not reuse screenshot example credentials or store production keys in a firmware repository. Match the same LoRaWAN 1.0.2 settings on both sides. The historical RAK quick start specifies Regional Parameters revision A on TTN and B on ChirpStack; select the actual firmware's supported revision and current server profile, rather than silently choosing one for every installation. Class A is preferable for battery-powered first test; C stays listening more and substantially increases power.

#### Step 3 — The Things Network / The Things Stack OTAA

Use an account on the appropriate [TTS community cluster](https://eu1.cloud.thethings.network/) and a registered in-range gateway with the matching plan. Reference [current manual device registration](https://www.thethingsindustries.com/docs/hardware/devices/adding-devices/manual/) and [OTAA registration](https://www.thethingsindustries.com/docs/hardware/devices/adding-devices/manual/otaa/). The manufacturer UI images below show an earlier TTNv3 console; use the current field equivalents.

1. Create or open an application under your account or organization. Enter a lowercase alphanumeric/hyphen application ID and optional human-readable description. ![The Things Stack sign-in example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image001.png)

_The Things Stack sign-in example. Source: RAKwireless official documentation._

![The Things Stack console home](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image002.png)

_The Things Stack console home. Source: RAKwireless official documentation._

![Application creation view](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image003.png)

_Application creation view. Source: RAKwireless official documentation._

![Application ID and owner settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image004.png)

_Application ID and owner settings. Source: RAKwireless official documentation._

2. In End devices choose Register end device (older UI Add end device), use manual end-device specifics if not using a verified device repository entry. Select OTAA, the frequency plan for the device and gateway, and MAC version 1.0.2. Manufacturer example uses EU863–870 with SF9 RX2 and Regional Parameters revision A; select the verified firmware/region combination your network requires. ![Adding a device to an application](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image005.png)

_Adding a device to an application. Source: RAKwireless official documentation._

![Manual OTAA device registration](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image006.png)

_Manual OTAA device registration. Source: RAKwireless official documentation._

![OTAA identity input](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image007.png)

_OTAA identity input. Source: RAKwireless official documentation._

![Network layer frequency-plan and protocol settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image008.png)

_Network layer frequency-plan and protocol settings. Source: RAKwireless official documentation._

![Advanced network-layer settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image009.png)

_Advanced network-layer settings. Source: RAKwireless official documentation._

3. Enter unique End device ID, DevEUI and JoinEUI/AppEUI. Read the actual values from serial status or the unit label; use the same values in tracker. Enter or generate AppKey. Keep advanced values default unless the firmware/network requires a known change. Register. ![Join settings in the RAK illustrated example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image010.png)

_Join settings in the RAK illustrated example. Source: RAKwireless official documentation._

![AppKey generation screen](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image011.png)

_AppKey generation screen. Source: RAKwireless official documentation._

![Advanced join settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image012.png)

_Advanced join settings. Source: RAKwireless official documentation._

![Registered device identity and activation settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image014.png)

_Registered device identity and activation settings. Source: RAKwireless official documentation._

4. On the tracker select LoRaWAN, OTAA and Class A; EU868 example only for the actual frequency-compatible tracker deployed where permitted. Replace uppercase tokens with your private values (without angle brackets). Set an initial interval sufficiently long for fix and duty cycle. ATZ then reconnect.

```
AT+NWM=1
AT+NJM=1
AT+CLASS=A
AT+BAND=5
AT+DEVEUI=YOUR_DEVICE_EUI
AT+APPEUI=YOUR_JOIN_EUI
AT+APPKEY=YOUR_APP_KEY
AT+SENDFREQ=300
ATZ
```

![Tracker operation and frequency selection](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image015.png)

_Tracker operation and frequency selection. Source: RAKwireless official documentation._

![OTAA parameters example; never reuse sample keys](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/19.device-eui.png)

_OTAA parameters example; never reuse sample keys. Source: RAKwireless official documentation._

5. Reopen serial after reset. Read back band and join mode, then use the documented colon-delimited join command (first try parameters can be tuned to local regulations and network retry policy).

```
AT+JOIN=1:0:8:30
AT+NJS=?
```

![OTAA join command and serial response](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/22.join-command.png)

_OTAA join command and serial response. Source: RAKwireless official documentation._

![The Things Stack live uplink data](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-ttn/image018.png)

_The Things Stack live uplink data. Source: RAKwireless official documentation._

6. Check server Live data for JoinRequest, JoinAccept and application uplink; NJS should report 1 after successful activation. Configure the application uplink payload formatter for Cayenne LPP or the exact decoder below. Move to the clear-sky test location, allow time for a fix, and wait for the configured report interval. A JoinAccept is not a location fix. Verify raw payload, decoded units and reasonable coordinates; log gateway metadata, timestamps and measured battery voltage.

#### Step 4 — ChirpStack OTAA

ChirpStack is an open-source LoRaWAN Network Server; the RAK screenshots are from a legacy UI using Network servers and Service profiles. For current ChirpStack use its [Connect a device guide](https://www.chirpstack.io/docs/guides/connect-device.html) and [device profile reference](https://www.chirpstack.io/docs/chirpstack/features/device-profile.html). The exact local server deployment and gateway must already be configured. The device is an end node; register it under an application and set profile/keys, not as a gateway.

![RAK10700 and gateway in the ChirpStack network architecture](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/34.chirpstack-platform.png)

_RAK10700 and gateway in the ChirpStack network architecture. Source: RAKwireless official documentation._

1. Create an application for tracker devices. On legacy ChirpStack select the preconfigured service profile. In a current version use your tenant/application organization. Use a separate profile for this model. ![ChirpStack legacy applications page](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/35.application-section.png)

_ChirpStack legacy applications page. Source: RAKwireless official documentation._

![New application dialog](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/36.new-application.png)

_New application dialog. Source: RAKwireless official documentation._

![Application configuration and payload codec example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37.filling-parameters.png)

_Application configuration and payload codec example. Source: RAKwireless official documentation._

2. Create device profile: LoRaWAN MAC 1.0.2, applicable region and Regional Parameters revision (legacy RAK ChirpStack example uses B), unconfirmed or confirmed uplink policy per your project, uplink interval matching the tracker, Class A. Legacy settings show Max EIRP 0 as profile default; do not interpret zero as a transmit power instruction. Enable OTAA. Select Cayenne LPP payload codec where provided or install a compatible custom codec. ![Create device profile in legacy ChirpStack](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37-a.device-profile-create.png)

_Create device profile in legacy ChirpStack. Source: RAKwireless official documentation._

![Profile MAC version, regional revision and uplink interval](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37-a.device-profile-otaa-1.png)

_Profile MAC version, regional revision and uplink interval. Source: RAKwireless official documentation._

![OTAA profile join settings](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37-a.device-profile-otaa-2.png)

_OTAA profile join settings. Source: RAKwireless official documentation._

![Cayenne LPP codec selection](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37-a.device-profile-codec.png)

_Cayenne LPP codec selection. Source: RAKwireless official documentation._

3. Create device within application, enter descriptive name, correct DevEUI and select the OTAA profile. Enter actual AppKey in device keys; use a locally unique JoinEUI/AppEUI accepted by firmware and network. Legacy ChirpStack did not require an AppEUI in its UI but tracker firmware expects the field; RAK's legacy solution reuses DevEUI. For any deployment using an external Join Server or current JoinEUI requirements, configure the exact assigned identifier instead. ![Application list](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/38.application-available.png)

_Application list. Source: RAKwireless official documentation._

![Device list in the application](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/39.application-page.png)

_Device list in the application. Source: RAKwireless official documentation._

![Create LoRaWAN end node](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/40.adding-node.png)

_Create LoRaWAN end node. Source: RAKwireless official documentation._

![New device registration](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/41.new-device-registration.png)

_New device registration. Source: RAKwireless official documentation._

![Read hardware credential fields; do not disclose live keys](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/45a-get-from-device.png)

_Read hardware credential fields; do not disclose live keys. Source: RAKwireless official documentation._

![DevEUI field](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/46.device-eui.png)

_DevEUI field. Source: RAKwireless official documentation._

![AppKey provisioning field](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/46b.application-key.png)

_AppKey provisioning field. Source: RAKwireless official documentation._

4. Apply the same OTAA sequence above with your regional code. The RAK original example uses AS923-3 (`AT+BAND=10`), not a universal default. Reset, reopen serial and issue the join command. ![Tracker configuration example for ChirpStack OTAA](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/47.settings-mode.png)

_Tracker configuration example for ChirpStack OTAA. Source: RAKwireless official documentation._

![Serial join response](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/53.otaa-join-chirpstack.png)

_Serial join response. Source: RAKwireless official documentation._

![ChirpStack join request and accept events](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/54.chirpstack-console.png)

_ChirpStack join request and accept events. Source: RAKwireless official documentation._

![ChirpStack received LoRaWAN frame](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/55.message-received.png)

_ChirpStack received LoRaWAN frame. Source: RAKwireless official documentation._

![Decoded tracker data in the device view](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-otaa-mode/56.message-decoded.png)

_Decoded tracker data in the device view. Source: RAKwireless official documentation._

5. Verify join events, frame reception and decoded payload. Compare frame time and location against expected values. If network events are available but device data is not decoded, inspect codec versus actual firmware format.

#### Step 5 — ChirpStack ABP (legacy/static session)

Choose ABP only when its session-management constraints are acceptable. Profile must disable OTAA and set the actual MAC version/region. Register node and enter DevAddr, NwkSKey, AppSKey at both device and network. Keep frame-counter checking enabled for production: the legacy RAK tutorial temporarily disabled checks in a controlled test because reboot could reset counters. In deployment, maintain synchronized/persistent counters or reprovision session state securely; never treat disabled replay protection as normal operation.

![ABP device profile activation setting](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-chirpstack/37-a.device-profile-abp-2.png)

_ABP device profile activation setting. Source: RAKwireless official documentation._

![Changing to an ABP device profile](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/55.configuring-device-abp.png)

_Changing to an ABP device profile. Source: RAKwireless official documentation._

![Read ABP session identity and keys from the tracker](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/55a-get-device.png)

_Read ABP session identity and keys from the tracker. Source: RAKwireless official documentation._

![Legacy ChirpStack activation fields](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/56.abp-activation-parameters.png)

_Legacy ChirpStack activation fields. Source: RAKwireless official documentation._

On device, use Class A and the actual eligible band. Example uses AS923-3 only if appropriate there. Replace all private values:

```
AT+NWM=1
AT+NJM=0
AT+CLASS=A
AT+BAND=10
AT+DEVADDR=YOUR_DEVADDR
AT+NWKSKEY=YOUR_NWKSKEY
AT+APPSKEY=YOUR_APPSKEY
ATZ
```

After reconnect:

```
AT+JOIN=1:0:8:30
AT+NJS=?
```

Although ABP does not perform an over-the-air OTAA join, the vendor tracker firmware expects the JOIN command for its internal activation state. After a valid response observe the first application uplink on ChirpStack, not just a serial OK.

![Tracker ABP parameter example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/62.abp-session.png)

_Tracker ABP parameter example. Source: RAKwireless official documentation._

![ABP uplink in ChirpStack](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/55.message-received.png)

_ABP uplink in ChirpStack. Source: RAKwireless official documentation._

![Decoded ABP tracker payload](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/chirpstack-abp-mode/56.message-decoded.png)

_Decoded ABP tracker payload. Source: RAKwireless official documentation._

#### Step 6 — Helium LoRaWAN (historical and current integration)

The manufacturer quick-start contains an original Helium Console walkthrough. For new work, use the supported Helium-compatible LoRaWAN Network Server or provider for your account, and consult [Helium documentation](https://docs.helium.com/). The original Console and menus may no longer be available for new registration; screenshots below are retained as historical reference rather than a promise of current portal availability.

Core workflow remains: obtain provider access and coverage, register an OTAA device, set unique DevEUI/AppEUI/AppKey, configure the legal regional plan and activation mode, reboot and join, then install the Cayenne LPP decoder and route telemetry to the selected integration. In the historical Console this was Devices → Add Device, Functions → Decoder → Cayenne LPP, and Flows connecting the device to decoder. The original AS923-3 demonstration used NJM=1 and BAND=10; use your actual band, not that example. On the device execute the same key provisioning and JOIN sequence used above. Look for JoinRequest/JoinAccept, then valid decoded data with a fix.

![Historical Helium console sign-in](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/1.helium-console.png)

_Historical Helium console sign-in. Source: RAKwireless official documentation._

![Historical console home](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/2.home.png)

_Historical console home. Source: RAKwireless official documentation._

![Legacy Devices section](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/3.device-section.png)

_Legacy Devices section. Source: RAKwireless official documentation._

![Legacy device enrollment](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/4.add-device.png)

_Legacy device enrollment. Source: RAKwireless official documentation._

![Legacy registered devices](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/5.registered-device.png)

_Legacy registered devices. Source: RAKwireless official documentation._

![Legacy Cayenne LPP decoder creation](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/5a-add-function.png)

_Legacy Cayenne LPP decoder creation. Source: RAKwireless official documentation._

![Historical integration flow setup](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/5b-add-flow.png)

_Historical integration flow setup. Source: RAKwireless official documentation._

![Legacy OTAA configuration and join demonstration](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/5c-set-and-join.png)

_Legacy OTAA configuration and join demonstration. Source: RAKwireless official documentation._

![Legacy live join data](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/6.join.png)

_Legacy live join data. Source: RAKwireless official documentation._

![Legacy decoded live coordinates](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/connecting-to-helium-network/7a-decoded-live.png)

_Legacy decoded live coordinates. Source: RAKwireless official documentation._

#### Step 7 — Raw LoRa P2P transmitter and receiver

P2P bypasses LoRaWAN registration, network security and application layer. Use two frequency-compatible LoRa devices at a legal frequency and transmit power. Both must agree on spreading factor, bandwidth, coding rate, preamble length and sync/packet conventions. A normal LoRaWAN gateway path is not a raw-P2P application receiver. Do not send sensitive position data unencrypted over P2P.

The original RAK example uses 916.1 MHz, SF7, 125 kHz, coding rate 4/5, preamble 8 and a 22 dBm request. That is an example for a compatible band, not a globally lawful power or channel assignment. The combined P2P command differs between quick start and AT manual (the manual's example uses BW code 0 and CR 1 while the quick start uses 125 and CR 0). Avoid assuming those conventions apply to every firmware. Query `AT+P2P?`, `AT+PBW?`, `AT+PCR?` and read back resulting parameters. Set NWM=0 on each supported device; restart and use the firmware's documented individual command settings. Example for compatible firmware using the individual syntax:

```
AT+NWM=0
ATZ
AT+PFREQ=916100000
AT+PSF=7
AT+PBW=125
AT+PCR=1
AT+PPL=8
AT+PTP=10
AT+P2P=?
ATZ
```

Above transmit power is an illustrative lower setting; confirm hardware and local EIRP/channel rules. The `AT+PCR=1` convention is the manual's individual command range, not guaranteed to match the quick-start combined setting. The source illustration uses different power and combined syntax. Ensure both receivers and transmitter agree on actual interpreted coding rate and bandwidth; if command is rejected, use exact firmware help instead of retrying another unrelated setting.

![Manufacturer P2P configuration illustration](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/lora-p2p/1-settings.png)

_Manufacturer P2P configuration illustration. Source: RAKwireless official documentation._

![P2P reception example](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/lora-p2p/2-received.png)

_P2P reception example. Source: RAKwireless official documentation._

![Decoded receiver serial log](https://images.docs.rakwireless.com/wisblock/rak10700/quickstart/lora-p2p/3-receiver-decoded.png)

_Decoded receiver serial log. Source: RAKwireless official documentation._

For the receiver described in the vendor appendix (RAK4631 and WisBlock API), enable receive:

```
AT+PRECV=65534
```

65534 is continuous receive; 65535 listens until a packet arrives; finite millisecond values make a timed receive window. Use a short known test payload if supported by your transmitter, then wait for tracking payload. The official [P2P receiver application appendix](https://docs.rakwireless.com/product-categories/wisblock/rak10700/quickstart/#lora-p2p-receiver-app-for-gnss-tracker) contains the entire Arduino C++ example, built around WisBlock API callbacks, Wire, CayenneLPP and ArduinoJson. It uses `setup_app`, `init_app`, event handling and `lora_data_handler` to print received bytes and JSON. Use it on the documented RAK4631 receiver, not an arbitrary RAK radio. [WisBlock API](https://github.com/beegee-tokyo/WisBlock-API) · [CayenneLPPdec](https://github.com/gmag11/CayenneLPPdec). The standard decoder below can be used on host-side raw payloads; compare actual hexadecimal strings.

### AT command manual: complete command inventory

This section summarizes each command group in the manufacturer's full [RAK10700 AT manual](https://docs.rakwireless.com/product-categories/wisblock/rak10700/at-command-manual/). All typed commands end in CR LF. `AT+XXX?` requests help, `AT+XXX=?` reads current state, `AT+XXX=value` sets configuration, and plain commands execute actions. The USB serial connection drops on MCU reset. Configuration parameters often require ATZ and reconnect before taking effect. Do not run an entire table as a script; direction, state and dependencies differ.

| Return status                                                | Interpretation                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| OK                                                           | Command accepted; does not by itself prove an uplink or fix                    |
| +CME ERROR:1                                                 | Generic error or unsupported input                                             |
| +CME ERROR:2                                                 | Disallowed in current state                                                    |
| +CME ERROR:5                                                 | Invalid parameter                                                              |
| +CME ERROR:6                                                 | Parameter too long                                                             |
| +CME ERROR:8                                                 | Out-of-range value                                                             |
| AT\_NO\_NETWORK\_JOINED / AT\_BUSY\_ERROR / AT\_PARAM\_ERROR | Documented send/join response names; examine actual firmware and current state |

#### General and device information

| Command     | Purpose / expected response                                                       |
| ----------- | --------------------------------------------------------------------------------- |
| AT?         | List supported commands                                                           |
| ATR         | Restore defaults; destructive to existing config, backup before use               |
| ATZ         | Reset MCU; USB port reconnect required                                            |
| AT+STATUS=? | Current LoRaWAN settings (may include keys)                                       |
| AT+VER=?    | Firmware version                                                                  |
| AT+BAT=?    | Battery level; check actual output and units on firmware, compare battery reading |
| AT+RSSI=?   | Last received packet RSSI in dBm                                                  |
| AT+SNR=?    | Last packet signal/noise ratio                                                    |

#### LoRaWAN credentials, session and transmission

| Command     | Setting/value                                                       |
| ----------- | ------------------------------------------------------------------- |
| AT+APPEUI   | 8-byte application/Join EUI                                         |
| AT+DEVEUI   | 8-byte device identifier                                            |
| AT+APPKEY   | 16-byte OTAA root application key                                   |
| AT+DEVADDR  | 4-byte ABP address                                                  |
| AT+NWKSKEY  | 16-byte network session key                                         |
| AT+APPSKEY  | 16-byte application session key                                     |
| AT+NJM      | 1 OTAA; 0 ABP                                                       |
| AT+JOIN     | four fields: join:autojoin:retry interval:attempt count             |
| AT+NJS=?    | 0 not joined, 1 joined                                              |
| AT+CFM      | 0 unconfirmed, 1 confirmed                                          |
| AT+SEND     | port:payload hexadecimal; joined network required                   |
| AT+SENDFREQ | periodic report interval in seconds                                 |
| AT+ADR      | 0 off, 1 on; choose according to mobility and link design           |
| AT+CLASS    | A or C; B not supported in this manual                              |
| AT+DR       | 0–7 enumerated input; actual DR availability depends on region      |
| AT+TXP      | Region-specific TXPower index, not a universal dBm value            |
| AT+BAND     | Region code table above                                             |
| AT+MASK     | Channel sub-band mask for AU915, US915 and CN470 as described above |

Join format `AT+JOIN=1:0:8:30`: 1 begins join (0 stops), 0 disables automatic join at power-up (1 enables), retry interval in seconds 7–255 (default 30), attempt count 0–255. The manual describes default zero for auto-join and attempts; avoid unlimited attempts without reviewing behavior and local constraints. Choose joining parameters appropriate to your network. Example `AT+SEND=2:0102` sends arbitrary two-byte application data to FPort 2 after successful join, not a valid tracker Cayenne payload; use only for deliberate diagnostics with an appropriate server formatter.

SENDFREQ should be long enough for GNSS startup, data encoding, radio operation and duty-cycle constraints. The RAK quick start warns short intervals may cause invalid position reporting. Start with several minutes for bench qualification; tune after measurement. Class C and aggressive confirmed sends increase radio duty and energy.

#### P2P commands

| Command  | Parameter / function                                                                             |
| -------- | ------------------------------------------------------------------------------------------------ |
| AT+NWM   | 0 P2P, 1 LoRaWAN                                                                                 |
| AT+PFREQ | Frequency in Hz                                                                                  |
| AT+PSF   | Spreading factor 7–12                                                                            |
| AT+PBW   | Manual values 125, 250, 500, 062, 041, 031, 020, 015, 010, 007; firmware-specific interpretation |
| AT+PCR   | Manual enumeration 1–4; verify actual coding rate                                                |
| AT+PPL   | Preamble length 1–254                                                                            |
| AT+PTP   | Power 0–22; hardware and legal constraints apply                                                 |
| AT+P2P   | Frequency:SF:BW:CR:preamble:power; differing example conventions noted above                     |
| AT+PSEND | Raw hexadecimal payload                                                                          |
| AT+PRECV | Receive timeout ms; 65534 continuous, 65535 until reception                                      |

Check all parameters on both devices with read commands. For raw P2P, received event logs include RSSI, SNR and hex data. To return to LoRaWAN, set NWM=1, restore saved activation and region data, reset, reconnect and rejoin as appropriate.

#### Regional data-rate, transmit-power and payload appendices

The [AT manual appendices I–III](https://docs.rakwireless.com/product-categories/wisblock/rak10700/at-command-manual/#appendix) contain region-by-region DR modulation/bit rate, TXPower conversion and maximum MAC/application payload size for EU868, US915, AU915, KR920, AS923, IN865, RU864, CN470 and EU433 where defined. Use these plus the current network regional plan; not every code corresponds to the shipped RF hardware. Practical selections:

| Region      | DR and modulation examples from appendix I                          | Payload implications from appendix III                                                                                                     |
| ----------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| EU868       | DR0 SF12/125 kHz through DR5 SF7/125; DR6 SF7/250; DR7 FSK in table | N=51 at DR0–2, 115 at DR3, up to 242 at DR4–7 in original appendix                                                                         |
| US915       | DR0 SF10/125; DR1 SF9/125; DR2 SF8/125; DR3 SF7/125; DR4 SF8/500    | N=11,53,125,242,242 at DR0–4; full 30-byte standard tracker frame exceeds DR0 allowance                                                    |
| AU915       | DR0 SF12/125 to DR5 SF7/125; DR6 SF8/500                            | N=51 at DR0–2, 115 at DR3, 242 at DR4–6 in original appendix                                                                               |
| KR920       | DR0 SF12/125 through DR5 SF7/125                                    | N=51 at DR0–2, 115 at DR3, 242 at DR4–5                                                                                                    |
| AS923       | Check exact sub-band and dwell-time values                          | Appendix tables change allowable MAC length with uplink/downlink dwell time; e.g. M=19 at DR2 with dwell-time constraint versus 59 without |
| IN865       | DR0 SF12/125 through DR5 SF7/125; DR7 FSK in table                  | N=51 at DR0–2, 115 DR3, 242 DR4–7                                                                                                          |
| RU864       | Appendix II MaxEIRP baseline +16 dBm                                | N=51 at DR0–2, 115 DR3, 222 DR4–7 in RAK table                                                                                             |
| CN470/EU433 | Firmware codes, not verified commercial region variants             | See full appendix, legal and hardware rules                                                                                                |

M is MAC payload length as presented by the manual; N is usable application payload without that header. MAC options, server/region versions and dwell time can further reduce allowance. Check actual LoRaWAN configuration, especially low US915 DR or AS923 dwell restrictions. Do not increase data rate without confirming coverage, nor bypass duty-cycle constraints. Appendix II uses region-specific baseline and index steps: EU868 uses +16 dBm minus 2 dB per step in original table (TXP=2 maps to 12 dBm under that convention); other regions differ (e.g. KR920 +14 dBm, US915 conducted-power table). These are original table conventions, not authorization to transmit at maximum; actual device output, antenna gain, network and local regulations govern. See each complete official appendix for remaining rows and RFU codes. The CN470/EU433 examples are firmware tables and not a purchase-band recommendation.

### Payload format and decoder

The factory quick start describes standard Cayenne LPP using channel, type, and big-endian field bytes. No fixed array offset should be used without checking each channel and type: optional data may be absent. The official source repository also describes extended precision GNSS and a Helium Mapper raw format on compatible custom firmware. Select the codec that matches the loaded firmware, not simply the product name.

#### Standard 30-byte tracker frame

| Channel | Type (hex)       | Data bytes (excluding 2-byte channel/type) | Resolution and sign                                                  |
| ------: | ---------------- | -----------------------------------------: | -------------------------------------------------------------------- |
|       1 | 88 (GPS)         |                                          9 | Signed 24-bit lat/long × 0.0001°, altitude × 0.01 m, each big-endian |
|       2 | 02 (analog)      |                                          2 | Signed 16-bit × 0.01 V battery                                       |
|       3 | 68 (humidity)    |                                          1 | Unsigned × 0.5 % RH                                                  |
|       4 | 67 (temperature) |                                          2 | Signed 16-bit × 0.1 °C                                               |
|       5 | 73 (barometer)   |                                          2 | Unsigned 16-bit × 0.1 hPa                                            |
|       6 | 02 (analog)      |                                          2 | Signed 16-bit × 0.01 kΩ gas resistance per upstream channel map      |

Each field is preceded by channel and data-type bytes. GPS field occupies 11 bytes, battery 4, humidity 3, temperature 4, pressure 4 and gas 4, for 30 bytes. Motion sensor detects motion, not included as accelerometer axes. Gas resistance is not a directly calibrated CO₂ reading or an AQI. GPS encoded numerical precision is not measured positional accuracy. Source: [factory payload format](https://docs.rakwireless.com/product-categories/wisblock/rak10700/quickstart/#decoding-the-payload) and [source repository channel map](https://github.com/RAKWireless/LPWAN-Tracker-Solution).

For reference, other standard LPP types listed in quick start are digital input/output (0x00/0x01, 1 byte), analog input/output (0x02/0x03, 2 bytes signed, scale .01), illuminance (0x65, 2 unsigned bytes lux), presence (0x66, 1 byte), accelerometer (0x71, 6 signed bytes, per-axis .001 g) and gyrometer (0x86, 6 signed bytes, per-axis .01 °/s). These are LPP types, not all outputs of this tracker.

#### Original OpenELAB JavaScript codec (standard tracker only)

Use for The Things Stack or another server supporting decodeUplink(input). Supply an input.bytes array. It validates channel/type, bounds and duplicate channels; it rejects extended/unknown modes and truncated fields rather than returning misleading measurements. For a ChirpStack compatible JS codec use the same decodeUplink interface supported by the deployment. No real network keys are needed for decoding a decrypted application payload.

```javascript
function decodeTracker(bytes) {
  const out = {};
  let i = 0;
  function read(n, signed) {
    if (i + n > bytes.length) throw Error("Truncated field");
    let v = 0;
    for (let j = 0; j < n; j++) v = v * 256 + bytes[i++];
    if (signed && v >= 2 ** (8*n-1)) v -= 2 ** (8*n);
    return v;
  }
  const seen = new Set();
  while (i < bytes.length) {
    const channel = read(1, false), type = read(1, false);
    if (seen.has(channel)) throw Error("Duplicate channel");
    seen.add(channel);
    if (channel === 1 && type === 0x88) {
      out.latitude = read(3,true)/10000;
      out.longitude = read(3,true)/10000;
      out.altitude_m = read(3,true)/100;
      if (Math.abs(out.latitude)>90 || Math.abs(out.longitude)>180)
        throw Error("Coordinate out of range");
    } else if(channel===2 && type===0x02) out.battery_V=read(2,true)/100;
    else if(channel===3 && type===0x68) out.humidity_pct=read(1,false)/2;
    else if(channel===4 && type===0x67) out.temperature_C=read(2,true)/10;
    else if(channel===5 && type===0x73) out.pressure_hPa=read(2,false)/10;
    else if(channel===6 && type===0x02) out.gas_resistance_kOhm=read(2,true)/100;
    else throw Error("Unsupported channel/type "+channel+"/"+type);
  }
  return out;
}
function decodeUplink(input) {
  try { return { data: decodeTracker(input.bytes) }; }
  catch (e) { return { errors: [e.message] }; }
}
```

Synthetic test vector (hex, not actual tracking data):

```
0188000064FFFF380000FA020201720368640467FF9C057327100602012C
```

| Decoded field     | Expected illustration |
| ----------------- | --------------------: |
| Latitude          |                 0.01° |
| Longitude         |                −0.02° |
| Altitude          |                 2.5 m |
| Battery           |                3.70 V |
| Relative humidity |                   50% |
| Temperature       |                −10 °C |
| Pressure          |              1000 hPa |
| Gas resistance    |                  3 kΩ |

OpenELAB static JavaScript checks: this synthetic frame decodes to the specified values, and truncated, unknown and duplicate-channel samples are rejected. This is a software logic test only, not evidence of tracker hardware behavior. A valid numeric coordinate can still be stale or invalid; inspect fix state and time in the application. Zero is not proof of no fix, because zero latitude/longitude are possible coordinates.

#### Optional custom firmware data formats

The upstream tracker project describes `AT+GNSS` when available: 0 standard GPS precision, 1 extended type 137 (11 data bytes), 2 legacy Helium Mapper raw location format (four bytes latitude, four longitude, two altitude, two precision, two battery; total 14 bytes). Use `AT+GNSS?` to confirm command support before setting it; this optional command is documented in the source repository, not the factory AT manual. The extended field requires its matching official codec, not the standard decoder above. Check exact byte scales in the selected source version before implementing an extended decoder. The legacy Mapper raw payload does not contain Cayenne channel/type flags. Never interpret the raw payload with the standard decoder.

#### Application design and data quality

Store raw payload bytes, network frame counter, reception timestamp, device identity, codec version, decoded values, network gateways and radio metadata. Associate coordinates with a freshness/quality state; reject out-of-range locations rather than inventing a fix. Protect position data via application access controls; don't expose live coordinates or credentials in a public dashboard. Permit expected motion-triggered reports rather than assuming all reports are periodic. Use app-defined alert thresholds based on measured battery operation, not an unverified linear percentage derived from voltage.

### Firmware maintenance and custom development

The [official datasheet software section](https://docs.rakwireless.com/product-categories/wisblock/rak10700/datasheet/#software) lists V1.1.2 DFU ZIP, UF2 ZIP and firmware updater. Download only matching vendor packages; keep a copy of current firmware identity and configuration, including credentials secured separately. Do not reset or update a field tracker without authorization, backup and stable supply. Check release availability at time of update; the URL is named Latest, so it may change.

#### USB serial DFU update

1. Obtain [LPWAN-Tracker-Latest.zip](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/LPWAN-Tracker-Latest.zip) and [updater.zip](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/updater.zip). Extract updater as applicable following vendor directions and use the directory containing the DFU tool/package. Do not extract the application DFU ZIP for input to adafruit-nrfutil.
2. Connect USB with stable power; confirm RAK10700/RAK4631 firmware and the actual operating system port, close the terminal so it does not lock the port.
3. In command prompt, run the vendor's documented command, substituting actual COM port (example COM19).

```bat
adafruit-nrfutil dfu serial --package LPWAN-Tracker-Latest.zip -p COM19 -b 115200
```

4. Allow update to finish without disconnecting. Reconnect serial, query firmware and status, restore supported configurations only if needed, reset and perform a new first-result test. If tool or package is missing, stop rather than flash a generic image.

#### USB UF2 update

1. Download [LPWAN-Tracker-Latest-UF2.zip](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/LPWAN-Tracker-Latest-UF2.zip), extract LPWAN-Tracker-Latest.uf2.
2. Connect USB; double-press reset to enter supported RAK4631 UF2 bootloader. Confirm a drive named RAK4631 appears. If not, check correct firmware/bootloader rather than forcing an unrelated image.
3. Copy extracted UF2 to that disk; the bootloader handles the update and reset. Do not attempt a second copy during the reset.
4. Re-open the serial port, query `AT+VER=?`, restore documented settings if needed and confirm join + position payload. Return to exact RAK4631 recovery guidance if no bootloader drive appears.

#### BLE DFU via WisBlock Toolbox or nRF Connect

For Android, install [WisBlock Toolbox](https://play.google.com/store/apps/details?id=tk.giesecke.wisblock_toolbox), copy the verified DFU firmware package to the phone, open DFU mode within the app and connect to the tracker by BLE. Select the correct firmware package and start upload, keeping stable power. For Android/iOS, the official alternative is [nRF Connect Android](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp) or [nRF Connect iOS](https://apps.apple.com/us/app/nrf-connect-for-mobile/id1054362403): connect to the intended tracker, open DFU, choose the package and allow upload. Follow the relevant app version UI. Do not inadvertently select a nearby device. The older upstream application advertises as RAK-GNSS-xx for a limited window after boot and after measurement wake; behavior depends on firmware. If the device is not visible, bring it into range, wake/restart according to authorized procedure and rescan. Confirm new version over USB after updating.

#### Creating new application firmware

1. Inspect the actual modules under the enclosure and record the Base, Core and GNSS sensor revision. The source repository's older RAK12500/u-blox project has different sensor requirements from newer RAK12501/L76K.
2. Fetch [tracker source](https://github.com/RAKWireless/LPWAN-Tracker-Solution). Select ArduinoIDE/LPWAN-Tracker-Solution or PlatformIO project that explicitly supports your hardware. Inspect GNSS library and pin configuration.
3. Configure dependencies and the Core BSP. The upstream project lists its library dependencies in platformio.ini. Use the project environment, not a generic board profile. Compile first, check artifact formats and exact compatibility before upload.
4. Keep credentials out of source. The API offers read/update credentials in setup\_app, but hardcoded settings can overwrite later user configuration on reboot. Prefer USB configuration or supported BLE provisioning.
5. Add project-specific measurement state and report format only after reproducing baseline. Use the correct LPP decoder; if you change fields or precision, version the application payload and decoder together.
6. If building a P2P receiver, use the official Quick Start appendix as a distinct receiver firmware project. Do not flash receiver code to the tracker unless you deliberately change its role.

The source repository documents generated file naming including version/timestamp; its historical library versions and build settings are not a guarantee current hardware compiles unchanged. Neither custom tracker firmware compilation nor firmware flashing was performed here.

### Field deployment, power budgeting and troubleshooting

#### Energy and solar sizing

Using manufacturer reference sleep 0.040 mA, RX 44 mA and TX currents from the specification, calculate from observed time in each state; GNSS acquisition, sensors, BLE and charger losses must be measured separately. Example engineering calculation (assumed active load, not a tracker runtime result): if a measurement cycle is 300 s and a hypothetical node uses 50 mA for 35 s, 124 mA for 1 s, then sleeps at 0.040 mA for 264 s, average ≈ (1750 + 124 + 10.56)/300 = 6.28 mA. Ideal 3200 mAh / 6.28 mA ≈ 509 h (21 days). Real duration can be lower or different because GPS signal, spreading factor, warm-up, cold, battery usable capacity, charging loss, rejoin and motion frequency vary.

For solar design, record measured daily energy, battery usable watt-hours, worst expected solar hours and charging efficiency. Ensure panel and charge input are matched to the exact base and approved battery. Field-test the charging system through representative conditions. Do not extrapolate a solar runtime from the word "solar" in the bundle title. Keep cell charging temperature within the cell's rating regardless of the tracker electronics temperature spec.

#### Commissioning record

| Check     | Acceptance                                                                                    |
| --------- | --------------------------------------------------------------------------------------------- |
| Hardware  | Correct region and GNSS module, enclosure/solar variant, battery polarity, antenna connection |
| UART      | Current version and status read back; no unauthenticated credentials shared                   |
| Network   | Valid join + received application uplink on selected provider                                 |
| Location  | Outdoor known-location fix, timestamped valid coordinate compared to known position           |
| Payload   | Exact standard/extended/raw format selected; units and sign verified                          |
| Interval  | GNSS acquisition and legal duty-cycle conditions satisfied                                    |
| Supply    | Stable battery voltage under TX, no overheating, validated charging behavior                  |
| Enclosure | Sealed, mounted appropriately, connectors not strained; no unverified protection claims       |
| Recovery  | Version and configuration backup, documented DFU process and repeat test                      |

#### Troubleshooting by symptom

| Symptom                                   | Ordered diagnosis and action                                                                                                                                                   |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No COM port                               | Check USB-capable cable and actual connector type, correct Core/base version, power and OS enumeration. Try a known data cable.                                                |
| AT replies missing or odd                 | Match 115200 8N1 and CR LF; use AT? then AT+VER=?; confirm factory tracker firmware. Query current value with =?, not ?.                                                       |
| Version differs from docs                 | Record actual hardware/firmware, review exact vendor release before flashing. Older u-blox GNSS repository differs from L76K.                                                  |
| Lost port after ATZ                       | Expected behavior: close/reselect newly enumerated port, then read back settings.                                                                                              |
| Join never appears at server              | Verify NWM=1, eligible band, channel mask, region plan, gateway online/range, antenna, keys and unique DevEUI. Check join requests separately from accepts.                    |
| Join request but no accept                | Check JoinEUI/AppEUI, AppKey, server MAC/region profile, duplicate identity, gateway downlink operation and server logs.                                                       |
| Joined but no application data            | NJS=1, send interval and valid fix, FPort, payload length at DR, server application integration, battery brownout and reset.                                                   |
| Uplink but invalid coordinates            | Move into clear sky, allow fix, increase interval, verify actual GNSS module/antenna. Check codec and stale locations; do not use coordinates as proof of live fix.            |
| Payload formatter returns errors          | Compare raw decrypted bytes, LPP channel/type and actual firmware format; 30-byte standard frame may not fit certain low DR; do not decode extended or mapper raw as standard. |
| Temperature/humidity/pressure unrealistic | Check scale, sign and units, correct field type, sensor placement and measurement conditions. Gas resistance is not an AQI on its own.                                         |
| ABP works only before reset               | Frame counter/activation synchronization; keep replay checks active and use managed sessions or OTAA.                                                                          |
| P2P no reception                          | Confirm two appropriate devices, NWM=0, matching actual frequency, SF/BW/CR/preamble and active receive. Check combined command differences.                                   |
| Poor battery life                         | Check GNSS no-fix duration, short interval, Class C, confirmed uplinks/retries, BLE wake and actual whole-node current. Validate panel and seasonal solar input.               |
| Battery not charging                      | Verify rechargeable cell, polarity, connector, documented input/panel and safe charging temperature; isolate source and stop if heat/swelling.                                 |
| BLE DFU unavailable                       | Confirm compatible package/app, wake advertisement window, proximity, correct BLE identity; use supported USB DFU if necessary.                                                |
| UF2 drive does not appear                 | Check exact Core and bootloader, double reset, data cable. Use Core recovery reference, not unrelated firmware.                                                                |

#### Frequently asked questions

**Does RAK10700 need a SIM card?** No for the documented tracker configuration; it uses LoRaWAN or raw LoRa P2P, not cellular service. A LoRaWAN gateway and network can provide backend access.

**Is the solar panel and battery included?** Not universally; the quick start specifies optional solar enclosure and no battery in the standard unit, while the manufacturer store lists optional 3200 mAh battery options. Verify the exact order and physical parts.

**Can I make the tracker send a location every second?** The vendor warns GNSS acquisition can take up to 45 seconds in its example. Report intervals must allow valid fixes and be compatible with network/payload and regional regulatory conditions. Short reporting may yield invalid data or excessive energy consumption.

**What is the uplink data format?** Standard documented 30-byte Cayenne LPP frame; optional custom firmware may produce extended or mapper format. The matching decoder and current firmware identity determine interpretation.

**Does the tracker encrypt raw P2P position data?** The documented raw P2P usage does not encrypt packets by itself. Use LoRaWAN or a deliberately designed secure application protocol if location privacy is required.

**Can RAK10700 use Meshtastic?** This guide describes its manufacturer tracker firmware, not Meshtastic compatibility; adapting a separately supported Core requires different firmware, peripherals and verification. Do not flash a generic Meshtastic binary to retain tracker behavior.

### Downloads and technical documents

| Resource                                                                                                                                                                                                                                                                                           | Description                                                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [Product overview](https://docs.rakwireless.com/product-categories/wisblock/rak10700/overview/)                                                                                                                                                                                                    | Current component scope and features                                                        |
| [Quick Start Guide](https://docs.rakwireless.com/product-categories/wisblock/rak10700/quickstart/)                                                                                                                                                                                                 | Entire USB, Helium, TTN, ChirpStack OTAA/ABP, P2P, payload and full receiver example        |
| [AT Command Manual](https://docs.rakwireless.com/product-categories/wisblock/rak10700/at-command-manual/)                                                                                                                                                                                          | Full syntax/examples and three regional data-rate, TX power and payload appendices          |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak10700/datasheet/)                                                                                                                                                                                                          | Specifications, antenna, current, dimensions, downloads and USB/UF2/BLE firmware procedures |
| [DFU ZIP](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/LPWAN-Tracker-Latest.zip)                                                                                                                                                                                                      | V1.1.2 listed in tracker datasheet, verify current release                                  |
| [UF2 ZIP](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/LPWAN-Tracker-Latest-UF2.zip)                                                                                                                                                                                                  | V1.1.2 listed in tracker datasheet, verify current release                                  |
| [Firmware updater ZIP](https://downloads.rakwireless.com/LoRa/WisBlock/Solutions/updater.zip)                                                                                                                                                                                                      | Vendor serial update tool                                                                   |
| [Official source repository](https://github.com/RAKWireless/LPWAN-Tracker-Solution)                                                                                                                                                                                                                | Arduino/PlatformIO projects, custom payloads, dependencies, version and license files       |
| [WisBlock API](https://github.com/beegee-tokyo/WisBlock-API)                                                                                                                                                                                                                                       | Receiver and application toolkit                                                            |
| [Cayenne LPP receiver decoder](https://github.com/gmag11/CayenneLPPdec)                                                                                                                                                                                                                            | Optional Arduino decoding library                                                           |
| [RAK19007 base datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19007/datasheet?intcampaign=rak10700_wisblock_gnss_tracker_for_lorawan_documentation_datasheet_page\&intcontent=documentation_link%2F\&intmedium=organic\&intsource=docs_center\&intterm=rak19007_datasheet) | Base connector/pin definitions and power references                                         |
| [JST PHR-2 connector](https://www.jst-mfg.com/product/detail_e.php?series=199)                                                                                                                                                                                                                     | Battery connector series reference                                                          |
| [Battery certificate listing](https://downloads.rakwireless.com/Accessories/Certificate/904262%203.7V%203200mAh_%20un38.3/)                                                                                                                                                                        | Linked from manufacturer's optional battery listing; certificate itself not read/verified   |
| [Termite USB terminal](https://www.compuphase.com/software_termite.htm)                                                                                                                                                                                                                            | Serial configuration                                                                        |
| [WisBlock Toolbox Android](https://play.google.com/store/apps/details?id=tk.giesecke.wisblock_toolbox)                                                                                                                                                                                             | BLE provisioning/DFU when supported                                                         |
| [nRF Connect Android](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp) · [iOS](https://apps.apple.com/us/app/nrf-connect-for-mobile/id1054362403)                                                                                                                          | BLE DFU                                                                                     |
| [The Things Stack OTAA registration](https://www.thethingsindustries.com/docs/hardware/devices/adding-devices/manual/otaa/)                                                                                                                                                                        | Current network registration field guidance                                                 |
| [ChirpStack connection guide](https://www.chirpstack.io/docs/guides/connect-device.html)                                                                                                                                                                                                           | Current server setup for end nodes                                                          |
| [Helium documentation](https://docs.helium.com/)                                                                                                                                                                                                                                                   | Check current network/provider access                                                       |

Binary firmware/updater/certificate files are linked from the vendor and were not downloaded or flashed. No exact separate solar datasheet or mechanical CAD specific to the selected tracker enclosure was verified in the product's documentation; obtain the actual Unify accessory drawing and panel specification before fabrication or solar integration. All official major chapters and the full source receiver code are indexed; original diagrams and network screenshots are linked inline for engineering reference.

### References and validation

Reviewed all four product-specific manufacturer chapters, the manufacturer store listing, open tracker repository and current TTS/ChirpStack documentation. Source comparison revealed differences in GNSS/Base, USB connector, dimensions, accelerometer range, P2P arguments, RP revision and optional formats; these are scoped explicitly instead of silently combining revisions. All examples use private credential placeholders, correct units and readback steps. The standard payload decoder was executed with synthetic success, truncation, duplicate and unknown-type cases. No real GNSS fix, gateway uplink, firmware installation, battery charge test or physical environmental validation was performed. Exact OpenELAB SKU/store match remains unverified. Source review: 24 December 2026.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7289V2 outdoor LoRaWAN gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [Documentation map](/broken/pages/4WIhDtGM3XKUgz30hwTk).
