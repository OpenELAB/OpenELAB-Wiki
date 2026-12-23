---
keywords:
  - RAK7201
  - WisNode Button 4K
  - RAK7201 AT commands
  - LoRaWAN button
  - RAK7201 payload decoder
  - RAK7201 firmware
  - LoRaWAN OTAA ABP
  - TTN button
description: >-
  RAK7201 WisNode Button 4K engineering manual: AT commands, OTAA/ABP, TTN, LED
  and battery data, payload decoder, regional radio tables and DFU firmware.
---

# RAK7201 WisNode Button 4K Engineering Guide

The RAK7201 WisNode Button 4K is an indoor LoRaWAN 1.0.2 Class A wireless trigger with four individually programmable keys, status LEDs, and a rechargeable 350 mAh LiPo battery. It sends a small application payload on a button press and can periodically send battery status. Use it to trigger non-safety-critical notifications, smart-home actions, workflow requests or demonstrations through a LoRaWAN Network Server (LNS), without running cables to the button.

**Lifecycle status:** RAKwireless places RAK7201 in its [end-of-life WisNode Button list](https://docs.rakwireless.com/end-of-life/wisnode-button/). This is a reference for engineering support of existing hardware. Confirm availability and maintenance support before specifying it for a new fleet. An exact live OpenELAB store listing has not been established; no unrelated model is substituted.

![RAK7201](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/datasheet/rak7201.png?fm=webp)

_RAK7201 — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/datasheet/)_._

This guide integrates the five official RAK7201 product chapters: overview, quick start, firmware upgrade, AT command manual and datasheet. It adds practical payload decoding, battery calculations, commissioning tests and troubleshooting. Version-dependent source facts are identified; examples are source-reviewed and have not been physically run by OpenELAB. Reviewed 23 December 2026.

## 1. Product architecture and intended use

```
Four-button RAK7201 (LoRaWAN Class A)
    |  LoRaWAN radio, device-specific keys
LoRaWAN gateway (e.g. RAK7268CV2)
    |  Internet or local forwarding
LoRaWAN Network Server
    |  payload bytes, metadata, counters
Application decoder -> automation / dashboard
```

The button does not directly switch mains equipment or send an IP message. The application interprets each payload and implements the corresponding action. Typical examples: four room status requests, notification buttons for inventory replenishment, a light control demo, meeting-room events, or education in IoT event processing. Use an appropriate separately validated system for emergency or safety-critical control. A transmission LED is not confirmation of application-level action.

![Deployment Scenario](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/datasheet/typical-deployment-scenario.png?fm=webp)

_Deployment Scenario — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/datasheet/)_._

Class A devices open their receive windows after uplinks. They cannot be expected to receive immediately at arbitrary times without uplinks; the RAK7201 stock firmware focuses on upstream button events. Distinguish LoRaWAN network ACKs from proof that downstream business logic successfully ran.

## 2. Hardware and radio specifications

| Item                         | Manufacturer specification                                           |
| ---------------------------- | -------------------------------------------------------------------- |
| Core shown by device status  | RAK4270, STM32L071KB MCU, Semtech SX1262                             |
| LoRaWAN                      | MAC 1.0.2, Class A                                                   |
| Activation                   | OTAA (default), ABP                                                  |
| Maximum RF TX capability     | 20 dBm, local limits may be lower                                    |
| Listed RX sensitivity        | −136 dBm                                                             |
| Antenna                      | Internal spring antenna                                              |
| Input                        | Micro USB (USB 2.0) configuration and charging                       |
| Battery                      | Rechargeable 3.7 V nominal, 350 mAh LiPo                             |
| Charge input / current       | 5 V / 500 mA                                                         |
| Standby current              | 4.8 µA                                                               |
| TX current                   | 77.4–153 mA, dependent on spreading factor, power and message length |
| Vendor battery-life estimate | About one year, dependent on usage and conditions                    |
| Dimensions                   | 43 × 57 × 15 mm                                                      |
| Operating environment        | Indoor, −20 to +60 °C                                                |
| LiPo pack dimensions         | 5.7 × 21 × 37.5 mm                                                   |
| Battery temperature limits   | Discharge −20 to +60 °C; charge +15 to +45 °C                        |
| Mounting                     | Sticker (flat dry surface)                                           |

Data source: [RAK7201 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7201/datasheet/). Treat model-specific radio and battery data as guide values, not a guarantee for used/aged units. The battery replacement specification describes a pack's nominal values; replacement should use an electrically/mechanically compatible protected battery by a qualified service team. Do not modify or charge a swollen/damaged battery, and charge only within the pack's specified temperature range.

### Regional bands

| Region                          | AT parameter |
| ------------------------------- | ------------ |
| Europe                          | EU868        |
| India                           | IN865        |
| North America                   | US915        |
| Australia                       | AU915        |
| Applicable Asian frequency plan | AS923        |
| South Korea                     | KR920        |

Select the appropriate regional hardware and actual gateway/server frequency plan; a regional AT setting cannot by itself establish hardware or regulatory compatibility. For US915 and AU915 especially, match the LNS's sub-band/channel plan. See the regional DR and power appendix later in this article. The maximum allowed EIRP for your country may differ from the radio capability.

## 3. Buttons, LEDs, charge status and mounting

![RAK7201 buttons and LED](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/datasheet/rak7201-buttons-and-leds.png?fm=webp)

_RAK7201 buttons and LED — RAKwireless,_ [_official datasheet_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/datasheet/)_._

| Key | Short press                              | Long press (\~3 s)              |
| --- | ---------------------------------------- | ------------------------------- |
| 1   | Sends Key 1 configured payload (stock A) | Enter/exit configuration mode   |
| 2   | Sends Key 2 configured payload (stock B) | Restart                         |
| 3   | Sends Key 3 configured payload (stock C) | No separate function documented |
| 4   | Sends Key 4 configured payload (stock D) | No separate function documented |

Stock quick start documents A/B/C/D payload characters. Inspect the firmware's real output with device status and the LNS before relying on assumptions; the datasheet describes button identity transmission generally. While the device is still transmitting an event, additional presses are ignored until the device is available. For event-critical scenarios design applications around this limitation.

| Indicator                     | Pattern                      | Meaning                                     |
| ----------------------------- | ---------------------------- | ------------------------------------------- |
| Blue LED corresponding to key | One flash                    | Local press registered                      |
| Same blue LED                 | Two flashes                  | Transmission reported successful            |
| Red LED Key 4                 | Two flashes                  | Failed transmission (context-dependent)     |
| Red LED Key 4                 | 1 s flash after button press | No network connection                       |
| Red LED Key 4                 | 1 s join-failure indication  | Join failed; follow serial/live logs        |
| Four blue LEDs                | Clockwise 1→2→4→3            | OTAA join in progress                       |
| Four blue LEDs                | All flash together about 1 s | Successful join                             |
| Four blue LEDs                | Continuously lit             | Configuration mode                          |
| Red LED Key 2                 | On / off                     | Charging / not charging or charge completed |

The quick start also distinguishes repeat red flashes during failed joins. Interpret them in context (join versus button send). If serial and server logs disagree with a light indication, use the actual network-server event as proof. Charge on a suitable USB 5 V port within +15 to +45 °C, with key 2 red indicating charging. Attach included sticker to a clean flat indoor surface, preserving access to USB and keys. Avoid mounting near large metal objects, high interference or moisture because of the internal spring antenna and indoor design.

## 4. Unbox and connect the RAK7201 to a computer

The official package contains one button, Micro USB cable and mounting sticker. For configuration use a Windows PC, compatible data cable, LoRaWAN gateway in range and access to a network server. A charge-only cable may power the button without providing serial access.

1. Download [RAK Serial Port Tool v1.2.1 ZIP](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip), extract and open it on a Windows PC.
2. Connect the button by Micro USB. Open Device Manager using Windows+R → `devmgmt.msc`, then Ports (COM & LPT); find USB-SERIAL CH340. Record COM number (e.g. COM4; yours may differ). If no port appears, test a data-capable cable/port and install an appropriate trusted CH340 driver if required.
3. Select the actual COM port, baud rate **115200**, then Open. Avoid opening the same port in multiple programs.
4. Hold Key 1 for three seconds until all four LEDs glow blue. The serial tool should report entry to configuration mode.
5. Send `at+version` and `at+help`. Record firmware version and supported commands; firmware can vary. Use `at+get_config=device:status` to inspect button mappings and heartbeat, and `at+get_config=lora:status` to inspect region, join, keys and status. **Redact credentials** in screen captures and support logs.

![RAK7201 Micro USB connection to computer](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/int1-laptop-connection.png?fm=webp)

_RAK7201 Micro USB connection to computer —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![Windows Device Manager CH340 COM port](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/int3-device-manager.png?fm=webp)

_Windows Device Manager CH340 COM port —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![Entering RAK7201 configuration mode in the serial tool](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/int5-configuration-mode.png?fm=webp)

_Entering RAK7201 configuration mode in the serial tool —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

A normal response begins with OK for successful read/write commands. The manufacturer AT manual also defines numbered errors; close other serial tools, verify correct syntax and mode, and consult the exact [AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7201/at-command-manual/) for errors.

## 5. LoRaWAN provisioning fundamentals

Before configuring any server, record the node's DevEUI (label on rear), the real regional band, and supported MAC version. Its AppEUI (called JoinEUI in many modern consoles) and AppKey depend on the provisioning plan. Treat keys as secrets.

| Parameter        | Purpose                                                          | Typical format            |
| ---------------- | ---------------------------------------------------------------- | ------------------------- |
| DevEUI           | Unique end-device identity                                       | 16 hexadecimal characters |
| AppEUI / JoinEUI | Identifies join context/application in LoRaWAN 1.0.2 terminology | 16 hex characters         |
| AppKey           | OTAA root key                                                    | 32 hex characters         |
| DevAddr          | Address used in a session                                        | 8 hex characters          |
| AppSKey          | ABP application session key                                      | 32 hex characters         |
| NwkSKey          | ABP network session key                                          | 32 hex characters         |

OTAA dynamically activates the node using its registered IDs and AppKey; preferred by default for most applications. ABP uses pre-provisioned session parameters and has no join request exchange. Session counters need careful management to prevent replay protection rejecting frames. Do not reuse example credentials from vendor screenshots or arbitrary keys across multiple nodes.

### Configure OTAA on the serial console

Prepare registration on your LNS first. With the button in configuration mode, send these lines one at a time. Replace capitalized placeholders with the actual hex values (no angle brackets, spaces or 0x prefix). This is an EU868 example; select the hardware's actual region.

```
at+set_config=lora:join_mode:0
at+set_config=lora:region:EU868
at+set_config=lora:dev_eui:YOUR_16_HEX_DEV_EUI
at+set_config=lora:app_eui:YOUR_16_HEX_JOIN_EUI
at+set_config=lora:app_key:YOUR_32_HEX_APP_KEY
at+get_config=lora:status
at+join
```

The manufacturer quick start also shows a Class A command `at+set_config=lora:class:0` in its TTN workflow, although the versioned AT command list does not include class setting; Class A is fixed/default. Use the command only if supported by the installed firmware; do not change the class to B/C. After a successful join the serial output should report Join Success and four blue LEDs together; confirm join accept and uplink in LNS. Alternatively apply settings and restart with `at+set_config=device:restart`, which triggers automatic OTAA join attempts.

### Configure ABP

On the LNS set Class A ABP, region and unique provisioned DevAddr, AppSKey and NwkSKey. The server manages session state and counters. Then configure the unit in configuration mode:

```
at+set_config=lora:join_mode:1
at+set_config=lora:region:EU868
at+set_config=lora:dev_addr:YOUR_8_HEX_DEVICE_ADDRESS
at+set_config=lora:apps_key:YOUR_32_HEX_APP_SESSION_KEY
at+set_config=lora:nwks_key:YOUR_32_HEX_NETWORK_SESSION_KEY
at+set_config=device:restart
```

There is no OTAA Join Success to wait for in ABP mode. Press a button and confirm the LNS actually receives and accepts the uplink. Ensure counters are managed according to the server's policy; do not disable security checks as a troubleshooting shortcut.

## 6. Connecting to a RAK WisGate built-in LNS

Choose a compatible gateway such as [RAK7268CV2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md), and configure its built-in network server with the matching band. The stock RAK7201 tutorial screenshots show an older WisGate UI; current WisGateOS 2 has its own layout and first-login setup. The field meanings remain relevant.

1. Log in to the gateway with authorized credentials. Choose Built-in Network Server mode in the LoRaWAN settings. Open application management and create an application (e.g. button-lab). If using Auto Add, enable only for the intended controlled device group, generate appropriate application credentials and save.
2. Open the application and add/register the real device DevEUI from its rear label. Name device, select Class A and OTAA by default, and enter the AppEUI/AppKey consistent with your application registration. Save without exposing key values.
3. On the button execute the OTAA commands from section 5 and restart or join. The server should see join request, accept and later uplink. If using older auto-enrollment workflow, verify the newly registered device appears under the intended application.
4. Exit configuration mode (Key 1 long press as appropriate), then test short presses of each key. Open application > device > live data (exact name depends on gateway firmware). Save the decoded and raw payload, port, frame counter, RSSI and SNR.
5. For ABP, edit device activation mode, enter 8-hex-digit DevAddr and generate session keys on server. Apply the ABP procedure in section 5, restart, and verify an uplink rather than a join. Use unique credentials.
6. Configure application MQTT/HTTP integration only after uplink reception is established. Use the decoder below to distinguish button and battery events.

![Built-in LNS registration with node class and activation settings](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/bis6-conf-device-settings.png?fm=webp)

_Built-in LNS registration with node class and activation settings —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![Live Device Data received from the button in OTAA mode](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/bis11-received-data-otaa.png?fm=webp)

_Live Device Data received from the button in OTAA mode —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![Example of ABP fields in older WisGate Web UI](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/bis13-abp-mode-conf.png?fm=webp)

_Example of ABP fields in older WisGate Web UI —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

The official built-in LNS guide contains all legacy registration UI screens for both methods. Consult your gateway's current manual for exact menu names and newer security requirements.

## 7. Connecting to The Things Stack v3 (TTN)

### Prerequisites and application

Use a compatible gateway registered on the same TTS/TTN network or verified public coverage on the same network. Check frequency plan (including sub-band where applicable), node label and region. Log in via [The Things Network website](https://www.thethingsnetwork.org/) and choose the appropriate TTS region/console. Create an application or use an existing one. The application ID should be unique in its scope and meet console naming rules (lowercase letters, digits, hyphens); supply a useful descriptive name.

### Register the node manually as OTAA

1. Within the application choose add/register end device. Use manual registration if no exact device profile exists. Set LoRaWAN MAC version **1.0.2**, Class A, OTAA, and the regional parameters appropriate to the installed firmware. The manufacturer's historical EU868 example uses PHY 1.0.2 Rev A and Europe 863–870 MHz SF9 RX2 recommended profile; verify this against your actual device and current server configuration, especially RX2. Do not assume all regions use EU868.
2. Enter DevEUI from the device, JoinEUI/AppEUI from the node status or assigned by the provisioning process, and a unique AppKey. Record them safely.
3. Review network and join parameters; avoid changing advanced defaults without reason. Add the device.
4. Enter configuration mode and write matching OTAA parameters on the button (section 5). If real EUI values are already correct, updating the AppKey and region may suffice. Restart or join and watch the console's Live Data.
5. Confirm join, uplink, payload, port, frame counter and signal metrics. Repeat all four buttons. Later configure Payload formatters > Uplink (custom JavaScript) using the example in section 11, adapting to your observed data.

![TTS manual device registration: OTAA and LoRaWAN 1.0.2](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/ttn6-register-otaa-device.png?fm=webp)

_TTS manual device registration: OTAA and LoRaWAN 1.0.2 —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![TTS join settings in vendor reference interface](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/ttn12-join-settings.png?fm=webp)

_TTS join settings in vendor reference interface —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

![Serial confirmation of successful OTAA join](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/ttn18-join-confirmation.png?fm=webp)

_Serial confirmation of successful OTAA join —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

The official guide uses older screenshots; modern fields may be renamed. See [The Things Stack documentation](https://www.thethingsindustries.com/docs/) for current console operation and [TTN frequency plans](https://www.thethingsnetwork.org/docs/lorawan/frequency-plans/) for region choice.

### Helium LoRaWAN (legacy workflow)

The official quick start includes the historical Helium Console workflow. The old `console.helium.com` sign-up screenshots may no longer reflect a usable hosted console or current Helium network services. Do not promise old account creation or onboarding availability. For an existing Helium deployment, use the current, supported LNS/provider that serves Helium LoRaWAN coverage. Create a device with a unique DevEUI, JoinEUI/AppEUI and AppKey, confirm a matching band and nearby hotspot coverage, then provision using the common OTAA commands. Verify join requests and uplinks in the actual provider's console. The stock example uses EU868 OTAA. See [manufacturer Helium chapter in the quick start](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/) for historical screenshots. Validate current provider requirements independently before purchasing services.

## 8. Configure the four button payloads and heartbeat

The command structure is `at+button=<button>:<port>:<data>`. Button index 1–4, frame port 1–223, data maximum 10 characters according to the AT manual. Treat data encoding as firmware-specific; use test events to determine bytes. The official example uses ASCII "HelloWorld" for one button. A simple application mapping could be:

```
at+button=1:10:START
at+button=2:10:STOP
at+button=3:10:HELP
at+button=4:10:CHECK
at+get_config=device:status
```

These labels are illustrative workflow events, not safety controls. Send one at a time and check OK. Exit config mode to send key events. Confirm frame port 10 and distinct payloads in LNS. If the firmware treats characters differently, revise the decoder to the observed bytes. Avoid reserved/conflicting event labels (e.g. one beginning with an ambiguous 0x48 or 0x57 followed by a single byte). Do not put private data into button payloads.

![Changing one button's payload and checking device status](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/key1-change-data-sent.png?fm=webp)

_Changing one button's payload and checking device status —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

You can issue a test uplink directly from configuration mode:

```
at+send=lora:10:5A00
```

The manufacturer manual documents a maximum 10-character data argument for this command. Observe the actual encoding of 5A00 in the LNS rather than assuming whether it will be ASCII or binary. Confirmed send may report RX RSSI/SNR with acknowledgment context. Unconfirmed send only indicates the local transmission result, not a business action.

### Battery heartbeat and alarms

The periodic heartbeat is disabled by default. Set the interval in hours, 1–120, or 0 to disable.

```
at+heartbeat=1
at+get_config=device:status
# disable when not needed
at+heartbeat=0
```

![Configuration of hourly heartbeat interval](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/hbf1-set-heartbeat.png?fm=webp)

_Configuration of hourly heartbeat interval —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

The stock heartbeat uses exactly two bytes. The first identifies battery reporting, the second is battery percentage as a hexadecimal byte. Low-battery warnings use a different header.

| Raw bytes (hex)   | Meaning                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| 48 60             | Heartbeat with 0x60 = 96%                                               |
| 48 14             | Heartbeat at 20% (example conversion)                                   |
| 57 14             | Automatic battery-low warning below 20%                                 |
| 57 0A             | Automatic battery-low warning below 10%                                 |
| 41 / 42 / 43 / 44 | Possible ASCII A/B/C/D stock key values; verify actual received payload |

The low-level values in alarm frames represent thresholds, not necessarily exact measured percentage. Use separate event types for battery report and battery warning.

![Heartbeat data displayed in gateway live device data](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/quickstart/hbf2-heartbeat-message.png?fm=webp)

_Heartbeat data displayed in gateway live device data —_ [_RAKwireless quick start_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)_._

For a deployed fleet, choose heartbeat frequency considering duty-cycle limits, radio airtime, battery use and detection time. A heartbeat missing from the LNS can indicate RF outage, battery depletion or configuration error; do not conclude battery failure alone.

## 9. Complete RAK7201 AT command reference

The manufacturer AT manual describes two command families. Values below are for stock RAK7201 firmware, not generic newer RUI3 commands. Enter configuration mode (hold Key 1 for 3 s), then submit a command and wait for response. Some firmware displays additional settings in the status output; do not assume all can be written.

### Command syntax, response and error codes

The serial protocol allows command lines up to 255 characters including CR/LF. Each line begins with `at+` and ends with carriage return + line feed; RAK Serial Port Tool adds line termination automatically. `=` separates command name from arguments and `:` separates multiple arguments. Successful reads return OK followed by data; writes return OK. Restart ends with Initialization OK. Failure returns ERROR plus a numeric code.

| Error   | Meaning / corrective direction                                    |
| ------- | ----------------------------------------------------------------- |
| 1       | Command unsupported; use at+help                                  |
| 2       | Argument invalid; check syntax and range                          |
| 3       | Flash read/write failure; preserve configuration and seek support |
| 5       | UART send failure; inspect serial link                            |
| 80      | Radio busy; wait until operation completes                        |
| 81      | Unavailable service or command in current radio state             |
| 82      | Invalid LoRa parameters                                           |
| 83      | Invalid frequency                                                 |
| 84      | Invalid data rate                                                 |
| 85      | Invalid frequency and DR combination                              |
| 86      | No joined network; check provisioning                             |
| 87      | Packet exceeds permitted length                                   |
| 88      | Server restricted service because of duty cycle                   |
| 89      | Unsupported region code                                           |
| 90      | Duty-cycle restriction; wait for permitted send time              |
| 91      | No valid LoRa channel                                             |
| 92      | No available LoRa channel                                         |
| 93      | Internal protocol state error                                     |
| 94      | TX timeout                                                        |
| 95 / 96 | Timeout receiving in RX1 / RX2                                    |
| 97 / 98 | RX1 / RX2 reception error                                         |
| 99      | Join failed                                                       |
| 100     | Duplicate downlink or invalid count                               |
| 101     | Payload invalid for the selected DR                               |
| 102     | Multiple downlink packets lost                                    |
| 103     | Packet address mismatch                                           |
| 104     | Message integrity check failed                                    |

For duty-cycle and channel errors, correct regional configuration and wait for the legal transmission window rather than repeatedly retrying. For address/MIC/counter errors reconcile the credentials and session on the authorized server. Never disable integrity checks to make a failing test pass.

### Device management commands

| Command                            | Purpose / argument                                                      |
| ---------------------------------- | ----------------------------------------------------------------------- |
| `at+version`                       | Read firmware version; response OK plus version                         |
| `at+help`                          | Print commands supported by this firmware                               |
| `at+get_config=device:status`      | Read board core, MCU, radio, heartbeat interval, ports and key payloads |
| `at+set_config=device:restart`     | Restart; if OTAA, attempts to join automatically                        |
| `at+heartbeat=<interval>`          | 1–120 h, 0 disables                                                     |
| `at+button=<button>:<port>:<data>` | Button 1–4, port 1–223, ≤10 characters                                  |

### LoRaWAN commands

| Command                                         | Argument / behavior                                                        |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| `at+join`                                       | Start join in OTAA; look for Join Success                                  |
| `at+send=lora:<port>:<data>`                    | Port 1–223 and maximum 10 characters                                       |
| `at+set_config=lora:region:<region>`            | IN865/EU868/US915/AU915/KR920/AS923; default EU868                         |
| `at+get_config=lora:channel`                    | Query active and inactive channel table                                    |
| `at+set_config=lora:ch_mask:<channel>:<status>` | Channel number for region, 0 close / 1 open                                |
| `at+set_config=lora:dev_eui:<deveui>`           | 16 hex digits                                                              |
| `at+set_config=lora:app_eui:<appeui>`           | 16 hex digits                                                              |
| `at+set_config=lora:app_key:<appkey>`           | OTAA application key, 32 hex digits                                        |
| `at+set_config=lora:dev_addr:<devaddr>`         | ABP address, 8 hex digits                                                  |
| `at+set_config=lora:apps_key:<appskey>`         | ABP AppSKey, 32 hex digits                                                 |
| `at+set_config=lora:nwks_key:<nwkskey>`         | ABP NwkSKey, 32 hex digits                                                 |
| `at+set_config=lora:join_mode:<mode>`           | 0 OTAA (default), 1 ABP                                                    |
| `at+set_config=lora:confirm:<type>`             | 0 unconfirmed (default), 1 confirmed                                       |
| `at+set_config=lora:dr:<dr>`                    | Region-dependent DR (see appendix)                                         |
| `at+set_config=lora:tx_power:<power>`           | Region-dependent power index, 0 highest configured regional setting        |
| `at+set_config=lora:adr:<status>`               | 0 disabled, 1 enabled (default)                                            |
| `at+get_config=lora:status`                     | Read credentials, region, MAC parameters, join state, counters, ADR and DR |
| `at+set_config=lora:default_parameters`         | Restore default LoRa parameters; back up keys/config first                 |

The AT quick start includes `at+set_config=lora:class:0` in the TTN workflow even though the manual list omits it; use it only if the installed firmware supports it. The fixed Class A profile is documented.

### How to interpret channel status

Example entry from an EU868 channel list: `*0,on,868100000,0,5`.

| Element   | Meaning                     |
| --------- | --------------------------- |
| \*        | Enabled channel marker      |
| 0         | Channel index               |
| on        | Enabled state               |
| 868100000 | Frequency in Hz (868.1 MHz) |
| 0,5       | Supported DR range DR0–DR5  |

The official example includes 868.1, 868.3, 868.5 MHz and 867.1–867.9 MHz channels. Read the actual channel list before altering masks. In US915/AU915 the channel/sub-band configuration must align with gateway/LNS; choosing the broad region alone may not be enough. Disabling mandatory/default channels may prevent joining or violate the configured plan. Perform controlled trials and restore valid settings.

### Interpreting status and responses

* `at+get_config=device:status` reports RAK4270 / STM32L071KB / SX1262 in the manual example, heartbeat hours, and each button's port and information.
* `at+get_config=lora:status` includes region, class, OTAA/ABP mode, EUI/keys, joined state, IsConfirm, AdrEnable, RX2 frequency/DR, receive/join delays, current/initial data rate, TX index and uplink/downlink counters.
* The official confirmed-send example includes `RX RSSI:-105 SNR:-12`. These are received signal parameters of the response, not a guarantee of application-level success.
* Avoid copying status containing AppKey or session keys to bug reports; mask secrets. Record keys only in approved secure storage.
* For write commands, expect OK. If an error is returned, inspect exact syntax, value range, config mode and firmware version using the [official error code table](https://docs.rakwireless.com/product-categories/wisnode/rak7201/at-command-manual/). An OK from configuration does not prove successful radio communication.

### Regional radio data rate appendix

The figures reflect the manufacturer's LoRaWAN 1.0.2 manual reference; indicative PHY bit rate is not application throughput. RFU entries are reserved; use supported regional values only.

| DR    | EU868/AS923 modulation | KR920    | IN865       | US915           | AU915           |
| ----- | ---------------------- | -------- | ----------- | --------------- | --------------- |
| 0     | SF12/125 kHz (250 bps) | SF12/125 | SF12/125    | SF10/125 (980)  | SF12/125 (250)  |
| 1     | SF11/125 (440)         | SF11/125 | SF11/125    | SF9/125 (1760)  | SF11/125 (440)  |
| 2     | SF10/125 (980)         | SF10/125 | SF10/125    | SF8/125 (3125)  | SF10/125 (980)  |
| 3     | SF9/125 (1760)         | SF9/125  | SF9/125     | SF7/125 (5470)  | SF9/125 (1760)  |
| 4     | SF8/125 (3125)         | SF8/125  | SF8/125     | SF8/500 (12500) | SF8/125 (3125)  |
| 5     | SF7/125 (5470)         | SF7/125  | SF7/125     | RFU             | SF7/125 (5470)  |
| 6     | SF7/250 (11000)        | RFU      | RFU         | RFU             | SF8/500 (12500) |
| 7     | FSK 50 kbps            | RFU      | FSK 50 kbps | RFU             | RFU             |
| 8     | RFU                    | RFU      | RFU         | SF12/500 (980)  | SF12/500 (980)  |
| 9     | RFU                    | RFU      | RFU         | SF11/500 (1760) | SF11/500 (1760) |
| 10    | RFU                    | RFU      | RFU         | SF10/500 (3900) | SF10/500 (3900) |
| 11    | RFU                    | RFU      | RFU         | SF9/500 (7000)  | SF9/500 (7000)  |
| 12    | RFU                    | RFU      | RFU         | SF8/500 (12500) | SF8/500 (12500) |
| 13    | RFU                    | RFU      | RFU         | SF7/500 (21900) | SF7/500 (21900) |
| 14–15 | RFU                    | RFU      | RFU         | RFU             | RFU             |

Where modulation is identical at 125 kHz, the indicative PHY rates are the same as the EU868 column. In US915/AU915, higher DR indexes include downlink-specific settings; do not blindly use a downlink DR for uplink. Use the actual regional plan, data-rate direction, dwell and device limits.

### Regional transmit power index reference

The manual gives theoretical regional power index mappings. Hardware max of 20 dBm and applicable country rules/antenna gain take precedence. EIRP and conducted power are not interchangeable.

| Region | Reference maximum in manual | Valid index range shown | Step            |
| ------ | --------------------------- | ----------------------- | --------------- |
| EU868  | +16 dBm EIRP                | 0–7                     | −2 dB per index |
| US915  | 30 dBm conducted expression | 0–10                    | −2 dB per index |
| AU915  | +30 dBm EIRP                | 0–10                    | −2 dB per index |
| KR920  | +14 dBm EIRP                | 0–7                     | −2 dB per index |
| AS923  | +16 dBm EIRP                | 0–7                     | −2 dB per index |
| IN865  | +30 dBm EIRP                | 0–10                    | −2 dB per index |

Use `at+set_config=lora:tx_power:0` only when appropriate to the plan and legal power. Index 0 is a power level index, not 0 dBm. Do not select 30 dBm expecting the RAK7201 radio to achieve it. Higher spreading factors increase time on air; aggressive confirmation and repeated joins can significantly affect battery life and network capacity. ADR is enabled by default and can be suitable for stationary indoor nodes. For controlled range experiments, document each region, channel, data rate, transmit index and test environment.

See [AT command manual, appendices 1 and 2](https://docs.rakwireless.com/product-categories/wisnode/rak7201/at-command-manual/) for full source tables and parameter notes.

## 10. Firmware update, restart and maintenance

### Firmware resources

The datasheet lists firmware v1.0.2 for RAK7201; manufacturer download destination may offer a different version. Use only the exact RAK7201 image. Before update, privately retain existing EUI/credentials from approved storage, radio settings, all four key mappings and heartbeat interval. Avoid recording secrets in logs.

1. Download and extract [RAK Device Firmware Upgrade Tool v1.4 ZIP](https://downloads.rakwireless.com/LoRa/Tools/RAK_Device_Firmware_Upgrade_tool/RAK_Device_Firmware_Upgrade_Tool_v1.4.zip) and [RAK7201 firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK7201/Firmware/RAK7201_Latest_Firmware.zip). Firmware file inside should be a .bin.
2. Connect via a reliable Micro USB data cable to the Windows workstation. Close the RAK Serial Port Tool to release the COM port; keep the battery sufficiently charged and stable power.
3. Hold Key 1 to enter configuration mode (four blue LEDs on). Open RAK DFU, select the verified serial port (Device Manager CH340), set 115200 baud.
4. Click Select Firmware and choose the exact extracted RAK7201 .bin. Check file identity and version before proceeding.
5. Click Upgrade. LEDs may go dark while progress appears; allow up to two minutes for the documented procedure. Do not disconnect cable, close tool, restart PC, or abort.
6. On success, device restarts. The clockwise blue LED sequence indicates operation/join behavior. Reopen serial tool, enter configuration mode, check at+version and settings; re-provision if necessary using the approved keys. Test actual join/Uplink and each button.

![RAK DFY tool overview](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/firmware-upgrade-guide/dfu-tool-overview.png?fm=webp)

_RAK DFY tool overview — RAKwireless,_ [_official firmware upgrade guide_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)_._

![Checking the Serial Port number](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/firmware-upgrade-guide/serial-port-number.png?fm=webp)

_Checking the Serial Port number — RAKwireless,_ [_official firmware upgrade guide_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)_._

![Selecting the firmware](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/firmware-upgrade-guide/select-firmware.png?fm=webp)

_Selecting the firmware — RAKwireless,_ [_official firmware upgrade guide_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)_._

![The upgrade process](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/firmware-upgrade-guide/upgrade-process.png?fm=webp)

_The upgrade process — RAKwireless,_ [_official firmware upgrade guide_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)_._

![Successful firmware upgrade](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7201/firmware-upgrade-guide/upgrade-success.png?fm=webp)

_Successful firmware upgrade — RAKwireless,_ [_official firmware upgrade guide_](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)_._

The manufacturer legacy unit is end-of-life; no guarantee of future firmware releases. Download URLs are references to the official files, not independently validated binaries. Follow the [firmware update guide](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/) if the installed tool differs. Do not attempt a firmware for RAK612 or another radio module.

### Restart and resetting configuration

Hold Key 2 for three seconds; its blue light stays on during the long press then goes off as the unit resets. Alternatively issue `at+set_config=device:restart`. For OTAA the device attempts joining automatically (manufacturer describes three attempts) with clockwise LED sequence; red Key 4 lights for about one second when join fails. Diagnose the cause before repeated attempts. A normal reboot is not the same as restoring LoRa defaults. The latter uses `at+set_config=lora:default_parameters`, so save keys, regional parameters and other configuration before use. Confirm the result and configure the device again as needed.

## 11. Example payload decoder and applications

This independent JavaScript uplink formatter is designed for The Things Stack-style inputs (bytes and fPort). It uses the documented two-byte heartbeat and threshold codes and common stock/configured ASCII values. Adapt it to your actual observed firmware data and port. It deliberately preserves unknown frames as raw hex.

```javascript
function decodeUplink(input) {
  const b = Array.from(input.bytes || []);
  const hex = b.map(x => x.toString(16).padStart(2, "0")).join("");
  const common = { fPort: input.fPort, raw_hex: hex };
  if (b.length === 2 && b[0] === 0x48 && b[1] <= 100) {
    return { data: { ...common, event: "heartbeat", battery_percent: b[1] } };
  }
  if (b.length === 2 && b[0] === 0x57 && [0x14, 0x0a].includes(b[1])) {
    return { data: { ...common, event: "battery_low", threshold_percent: b[1] } };
  }
  const ascii = b.every(x => x >= 32 && x <= 126)
    ? String.fromCharCode(...b) : null;
  const mapping = {
    A: 1, B: 2, C: 3, D: 4,
    START: 1, STOP: 2, HELP: 3, CHECK: 4
  };
  if (ascii !== null && Object.prototype.hasOwnProperty.call(mapping, ascii)) {
    return { data: { ...common, event: "button", key: mapping[ascii], value: ascii } };
  }
  return { data: { ...common, event: "unknown", text: ascii },
           warnings: ["Verify the configured button payload and port"] };
}
```

Example tests (hex input shown as bytes):

| Test bytes                      | Expected decoder result             |
| ------------------------------- | ----------------------------------- |
| \[0x48, 0x60]                   | heartbeat; battery\_percent 96      |
| \[0x57, 0x14]                   | battery\_low; threshold\_percent 20 |
| \[0x57, 0x0a]                   | battery\_low; threshold\_percent 10 |
| \[0x41]                         | button; key 1, value A              |
| \[0x43, 0x48, 0x45, 0x43, 0x4b] | button; key 4, value CHECK          |
| \[0xff]                         | unknown; raw\_hex ff                |

For ChirpStack, adapt the function interface to its version-specific codec contract and test the same bytes. In the receiving application, map authorized device IDs to permitted operations; use a stable event identifier and device/frame/session metadata to suppress duplicates. Log raw and decoded values for debugging, use a distinct battery alarm handler, and avoid treating an RF message as an authenticated command for a safety-critical control. LoRaWAN keys authenticate network communication; application authorization is still needed.

### Example use case — facilities request buttons

Assign Key 1 to "request assistance," Key 2 to "request consumables," Key 3 to "room ready," Key 4 to "status check." Use short payloads on a common configured frame port and adapt the decoder mapping. Route events from WisGate built-in LNS using MQTT or HTTP(S), or a TTS/ChirpStack application integration. Verify that each button changes only the intended application event and that repeated presses during TX are ignored as the manufacturer documents. Acknowledgment should be shown by the application only after processing; if required, use a separate reliable feedback mechanism.

## 12. Battery budget and radio engineering considerations

The manufacturer quotes a 350 mAh battery and 4.8 µA standby. In an idealized no-transmit calculation, standby is 0.0048 mA × 24 h = 0.1152 mAh per day. A rough charge budget can include standby plus transmissions and other activity:

```
daily_mAh ≈ sleep_mA × sleep_hours
          + sum(tx_current_mA × tx_seconds / 3600)
          + RX, LED, retries, join and other consumption
estimated_days ≈ usable_capacity_mAh / daily_mAh
```

For example 30 transmissions/day at an illustrative 100 mA for 0.25 s each use about 0.208 mAh/day, plus standby \~0.115 mAh/day, before receive windows, LEDs, re-joins, battery losses, temperature, aging and self-discharge. The simplified model is not a guaranteed lifetime. A deployed fleet with frequent presses or hourly confirmed messages can consume substantially more; measure actual current/traffic using a suitable instrument and realistic link conditions. Use the manufacturer one-year value only as an indicative estimate under its conditions.

Higher TX power and longer SF increase charge use and airtime. Avoid unnecessary confirmed sends and too-frequent heartbeats. Test your target site's RF conditions and gateway coverage; use real packet delivery statistics. Charge only at the specified temperature, and keep spare legacy hardware within approved storage and maintenance practices.

## 13. Commissioning acceptance tests

| Test                 | Expected evidence                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| Serial setup         | COM port, 115200 baud, configuration LEDs and valid version                                              |
| Identity             | DevEUI matches rear label and LNS; region matches gateway/server                                         |
| OTAA                 | Join event and accepted first uplink                                                                     |
| ABP if required      | Accepted uplink with session keys/counters (no join)                                                     |
| Four keys            | Correct frame port, payload bytes and application mapping                                                |
| Press during sending | Additional key action correctly understood as potentially ignored                                        |
| Heartbeat            | 0x48 + percent, interval configured                                                                      |
| Alarm decoding       | 0x57 threshold frames decoded separately using test fixtures; do not deliberately over-discharge battery |
| Restart              | Configured action persists or is restored; automatic join as appropriate                                 |
| Firmware             | Correct .bin and version; connectivity post-upgrade                                                      |
| Range and battery    | Repeat uplinks at planned mounting locations with RSSI/SNR and delivery log                              |

Use a bench-test LNS with an independent known-good node before diagnosing failure on the RAK7201. Keep the node's real credentials private. For occupied facilities avoid unvalidated emergency-control wording or expectations.

## 14. Troubleshooting

| Symptom                                      | Likely cause and corrective action                                                                                    |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| No COM port                                  | Charge-only/defective USB cable, wrong USB port, CH340 driver; inspect Device Manager                                 |
| Cannot open COM                              | Another terminal/DFU holds it; close other programs and reopen                                                        |
| No AT response                               | Verify 115200 baud and correct port, hold Key 1 until all blue LEDs on; check firmware and command spelling           |
| Command error                                | Validate argument length, range and lowercase syntax against version-specific help/manual                             |
| Configuration LEDs remain on                 | Exit configuration with Key 1 long press before testing normal key events                                             |
| No gateway in range                          | Confirm correct regional gateway and LNS, test nearby at appropriate power and distance                               |
| OTAA join never completes                    | Check DevEUI, JoinEUI/AppEUI, AppKey, MAC/PHY profile, region and channel mask; inspect LNS join request/accept       |
| ABP transmission not accepted                | Validate session address/keys, regional channels and frame counters; no OTAA join occurs                              |
| Key 4 red after a press                      | Node not joined, failed send, channel/network issue; correlate LED with logs                                          |
| Only some keys work                          | Check programmed payload/fPort, busy TX behavior and decoder mapping                                                  |
| Confirmed send fails although uplink visible | Downlink/ACK issue, RX timing/profile, LNS scheduling or state; inspect gateway/server                                |
| Heartbeat missing                            | Check interval not 0, connectivity and raw payload; allow expected interval                                           |
| Decoder reports unknown                      | Inspect actual bytes, port and key configuration rather than assuming ASCII                                           |
| Short battery life                           | Older battery, high SF/power, repeats, frequent heartbeats, cold conditions or poor coverage; measure and tune safely |
| No charging light                            | Check data/charging cable, 5 V supply, temperature and charging state; stop if battery damaged                        |
| DFU tool can't find port                     | Close terminal, enter configuration mode, verify CH340 port and baud                                                  |
| DFU fails or remains stalled                 | Follow official recovery/support guidance; avoid repeated uncontrolled interruptions or wrong image                   |
| Network stops after restart                  | Verify auto-join attempts, credentials and server counters; check regional plan                                       |

## 15. Official downloads and coverage index

| Resource                                                                                                                                     | Purpose / location in this guide                                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [Product Overview](https://docs.rakwireless.com/product-categories/wisnode/rak7201/overview/)                                                | Architecture, features and applications (§1–2)                                                     |
| [Quick Start Guide](https://docs.rakwireless.com/product-categories/wisnode/rak7201/quickstart/)                                             | Serial, Helium legacy, built-in LNS OTAA/ABP, TTS, buttons, LEDs, heartbeat and restart (§3–8, 10) |
| [Firmware Update Guide](https://docs.rakwireless.com/product-categories/wisnode/rak7201/firmware-upgrade-guide/)                             | DFU process and all upgrade figures (§10)                                                          |
| [AT Command Manual](https://docs.rakwireless.com/product-categories/wisnode/rak7201/at-command-manual/)                                      | All documented commands, responses, error reference, DR/power tables (§9)                          |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7201/datasheet/)                                                      | RF, hardware, actuators, mechanical, battery and firmware (§1–3)                                   |
| [Firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK7201/Firmware/RAK7201_Latest_Firmware.zip)                                          | Exact product firmware                                                                             |
| [RAK Serial Port Tool v1.2.1](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip)                                  | Legacy Windows serial utility                                                                      |
| [RAK DFU Tool v1.4](https://downloads.rakwireless.com/LoRa/Tools/RAK_Device_Firmware_Upgrade_tool/RAK_Device_Firmware_Upgrade_Tool_v1.4.zip) | Firmware update tool                                                                               |
| [End-of-life list](https://docs.rakwireless.com/end-of-life/wisnode-button/)                                                                 | Product lifecycle                                                                                  |
| [The Things Stack](https://www.thethingsindustries.com/docs/)                                                                                | Current console and formatter operations                                                           |

RAKwireless product diagrams and selected procedural screenshots are linked to their authoritative sources at relevant steps. The full sources retain all historical UI screenshots, detailed error codes and reference documentation. The manufacturer datasheet includes a certification heading without specific files in its displayed content; ask RAK for exact variant compliance information if required. Binary downloads are vendor-provided destinations; no downloaded firmware has been executed or checksummed by OpenELAB.

## 16. Frequently asked questions

**What is RAK7201?** An indoor four-key LoRaWAN 1.0.2 Class A battery-powered wireless trigger; it sends a configurable short message to a gateway/LNS.

**What baud rate should I use?** 115200 bps, with the correct CH340 COM port. Hold Key 1 for about 3 seconds to enter configuration mode.

**What are the default button payloads?** The official quick start lists A, B, C, D; confirm your firmware using the device status and LNS data. Payloads can be customized through at+button.

**How do I read the battery?** Enable heartbeat at an interval of 1–120 hours. A two-byte 48 60 frame means 96% battery, while 57 14 or 57 0A identifies the low-battery threshold warnings.

**Does it use OTAA or ABP?** Both are documented; OTAA is default. ABP has no join exchange and needs carefully managed session keys and counters.

**Can I use it with TTN or a private WisGate server?** Yes, using the matching LoRaWAN 1.0.2 profile, regional plan and provisioned keys. The legacy Helium workflow must be adapted to an available current provider.

**Is the RAK7201 still supported for new deployments?** RAK's EOL list includes it. Use this guide to maintain devices and verify availability of alternatives with the manufacturer/supplier before committing to new deployments.
