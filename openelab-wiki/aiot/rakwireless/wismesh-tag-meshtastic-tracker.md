---
description: >-
  WisMesh-Tag Meshtastic tracker setup and deployment guide: nRF52840 and SX1262
  hardware, 1000 mAh internal battery, GNSS and accelerometer, internal
  LoRa/BLE/GNSS antennas, LED and button behaviour, m
keywords:
  - WisMesh-Tag
  - WisMesh Tag Meshtastic
  - RAKwireless Meshtastic tracker
  - nRF52840 Meshtastic
  - SX1262 LoRa tracker
  - WisMesh Tag firmware
  - Meshtastic GPS tracker
  - 1000 mAh LoRa tracker
  - AT6558R GNSS
  - LIS2DH accelerometer
  - WisMesh Tag setup
  - WisMesh Tag buttons
  - Meshtastic node configuration
  - USB magnetic charging
  - nRF52 UF2 firmware
  - portable mesh tracker
---

# WisMesh-Tag Meshtastic Tracker: Setup, LEDs, Buttons, Firmware and Field Use

{% hint style="info" %}
**Exact model and scope:** The official product name is **WisMesh Tag**, also written **WisMesh-Tag** in firmware filenames and workbook row 36, where the item is described as a **WisMesh-Tag Meshtastic tracker**. There is no substantive hardware-variant conflict in the reviewed pages, but capitalization and hyphenation vary by page. The official overview calls the enclosure **weatherproof** and does not state a numeric ingress-protection rating in the reviewed text. Numeric enclosure dimensions are **not stated in the reviewed text**; use the official dimension figure in the quickstart. The device has an internal, non-user-replaceable battery, internal LoRa/BLE/GNSS antennas and no display. A matching magnetic USB cable is included, and the device arrives pre-flashed with Meshtastic firmware.
{% endhint %}

### What the WisMesh-Tag is — and what it is not

The WisMesh-Tag is a compact, wearable or portable Meshtastic node built around the Nordic nRF52840 microcontroller and the Semtech SX1262 LoRa transceiver. It has a 1,000 mAh internal battery, internal antennas for LoRa, Bluetooth Low Energy and GNSS, an ST LIS2DH accelerometer and an AT6558R GNSS receiver. The official overview describes it as a “super-slim” device for ready-to-use, long-lasting connectivity in an off-grid, decentralised Meshtastic mesh.

Meshtastic is an open-source initiative for affordable, low-power mesh communications. Nodes exchange messages and position information directly or through other nodes in the mesh. The WisMesh-Tag is therefore a radio node and tracker, not a conventional mobile phone, satellite messenger, Wi-Fi access point or internet gateway. It does not provide cellular service or satellite backhaul by itself, and it does not make a message reach the public internet unless a suitable internet-connected Meshtastic gateway or other infrastructure is within the mesh and correctly configured.

The device has **no display**. Status is communicated through three coloured LEDs, two buttons and the connected Meshtastic application. Configuration is performed from an Android device, Apple device, web client or Python CLI over Bluetooth or USB, depending on the application and firmware. The tracker has an internal GNSS module, but a position fix depends on sky view, antenna orientation, radio configuration and the GPS state. A double press of the front button sends the device's position; a triple press toggles GPS; neither action creates a fix in a room with no satellite visibility.

The enclosure cannot be opened without damaging the device. That restriction has practical consequences: do not pry the case to inspect the battery, do not attempt a user battery swap, and do not assume that a damaged enclosure can be repaired with tape and still retain weather resistance. Treat the WisMesh-Tag as a sealed electronic assembly and protect the charging connector and enclosure from impact, water immersion and excessive heat.

| Requirement      | WisMesh-Tag answer                                                            | Deployment consequence                                                      |
| ---------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Radio role       | Meshtastic LoRa node and tracker                                              | Needs compatible Meshtastic nodes or a gateway for a useful mesh            |
| MCU              | Nordic nRF52840                                                               | Configure and flash through Meshtastic tools for nRF52 devices              |
| LoRa transceiver | Semtech SX1262                                                                | Match region, frequency, channel and modem preset with the mesh             |
| Battery          | 1,000 mAh internal battery                                                    | Recharge before first use; battery is not user-replaceable                  |
| GNSS             | AT6558R with internal antenna                                                 | Outdoor sky view is needed for a position fix                               |
| Motion sensing   | ST LIS2DH accelerometer                                                       | Motion/tracker features depend on firmware configuration                    |
| Antennas         | Internal LoRa, BLE and GNSS antennas                                          | Do not expect an external antenna connector                                 |
| Display          | None                                                                          | Use LEDs, buttons and the companion application                             |
| Charging         | 4-pin magnetic connector; recommended 5 V / 0.5 A                             | Use the matching included magnetic USB cable                                |
| Enclosure        | Weatherproof per official text; numeric IP rating not stated in reviewed text | Protect from immersion; inspect the case and connector after use            |
| Firmware         | Pre-flashed Meshtastic firmware; UF2 update files                             | Use the correct `firmware-wismesh-tag-*.uf2` file and nRF52 flashing method |

### Identity, casing and documentation gaps

The official overview and quickstart use **WisMesh Tag** as the product name. The workbook row uses **WisMesh-Tag Meshtastic tracker**, and the firmware filename pattern uses `wismesh-tag`. These should be treated as the same product family. The most important procurement checks are not the hyphen, but the regional LoRa band, the included magnetic cable and the exact firmware variant for the radio band. The official overview says the device supports **8xx and 9xx MHz LoRa bands**; it does not describe every national sub-band or imply that one unit can transmit on every 8xx/9xx frequency. Confirm the exact regional version and the operator's licence or licence-exempt rules before purchasing or transmitting.

| Item                     | Official statement or gap                                                     | What to record before deployment                              |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Product name             | WisMesh Tag / WisMesh-Tag                                                     | Use the exact name on the invoice and asset record            |
| Workbook description     | WisMesh-Tag Meshtastic tracker                                                | Treat as the same family; confirm regional band with seller   |
| MCU and radio            | nRF52840 and SX1262                                                           | Record firmware version and region after setup                |
| Battery                  | 1,000 mAh built-in                                                            | Record charge date and observed runtime if measured           |
| Enclosure ingress rating | “Weatherproof” is stated; a numeric rating is not stated in the reviewed text | Do not claim an IP number from the reviewed pages alone       |
| Enclosure dimensions     | Not stated in the reviewed text; quickstart has a dimension figure            | Measure the delivered unit before designing a mount           |
| Weight                   | Not stated in the reviewed text                                               | Do not use an assumed weight for a payload calculation        |
| Operating temperature    | Not stated in the reviewed text                                               | Avoid extreme heat or cold until RAKwireless confirms limits  |
| GNSS accuracy            | Not stated in the reviewed text                                               | Measure actual position scatter during site acceptance        |
| Radio transmit power     | Not stated in the reviewed text                                               | Do not calculate a regulatory EIRP from an assumed value      |
| Charging current         | Recommended charger is 5 V / 0.5 A; internal charge current is not stated     | Use the recommended charger and allow a realistic charge time |

### Official hardware and radio specifications

| Parameter           | Official value                               | Notes                                                               |
| ------------------- | -------------------------------------------- | ------------------------------------------------------------------- |
| Product             | WisMesh Tag                                  | Meshtastic tracker with no display                                  |
| MCU                 | Nordic nRF52840                              | Meshtastic Community Approval list device according to the overview |
| LoRa transceiver    | Semtech SX1262                               | Matched with an internal LoRa antenna                               |
| Battery             | 1,000 mAh built-in                           | Internal, pre-installed and not user-replaceable                    |
| LoRa band support   | 8xx and 9xx MHz                              | Confirm the exact regional variant and legal frequency plan         |
| Antennas            | Internal LoRa, BLE and GNSS                  | No external antenna connector is described                          |
| GNSS                | AT6558R                                      | Used for location; GPS can be toggled with the front button         |
| Accelerometer       | ST LIS2DH                                    | Integrated motion sensor                                            |
| Display             | None                                         | LED and application-based status only                               |
| User controls       | Front user button and back reset/boot button | Long press front button shuts down; back button does not power off  |
| LEDs                | Red, green and blue                          | Charging, power/DFU/MCU activity and message indications            |
| Charging/USB port   | 4-pin magnetic connector                     | Charging and USB interface for firmware or debug                    |
| Recommended charger | 5 V, 0.5 A                                   | Use the matched cable and a regulated supply                        |
| Firmware            | Meshtastic, pre-flashed                      | Update with official Meshtastic/RAKwireless UF2 firmware if needed  |
| Enclosure           | Weatherproof, per overview                   | Numeric IP rating not stated in reviewed text                       |
| Dimensions          | Not stated in reviewed text                  | See official quickstart dimension figure                            |

The official quickstart includes a dimensions figure, but the extracted text does not provide a numeric length, width, thickness or weight. This guide therefore does not publish an invented figure. Before designing a custom holster or enclosure, open the official quickstart figure, measure the delivered unit with calipers and add clearance for the magnetic connector and clothing or mounting material.

![WisMesh-Tag Meshtastic tracker product view](https://images.docs.rakwireless.com/meshtastic/wismesh-tag.png)

_WisMesh-Tag product appearance. The sealed slim enclosure contains the LoRa, BLE and GNSS antennas and the 1,000 mAh battery. Source: RAKwireless WisMesh Tag overview and quickstart._

![WisMesh-Tag front user button](https://images.docs.rakwireless.com/meshtastic/wismesh-tag-button.png)

_WisMesh-Tag front user button. Single, double, triple and long presses perform different firmware-controlled actions. Source: RAKwireless WisMesh Tag quickstart._

### LEDs, buttons and the charging port

The WisMesh-Tag uses three LEDs and two buttons to communicate its state. Because there is no display, understanding these indications is essential for field operation and troubleshooting.

| Indicator or control | Pattern                                      | Meaning                    | Practical action                                                                 |
| -------------------- | -------------------------------------------- | -------------------------- | -------------------------------------------------------------------------------- |
| Red LED              | On when USB charging connector is plugged in | Charging indicator         | Confirm the cable is seated; charging works even when the device is switched off |
| Green LED            | Solid                                        | Device is powered on       | Normal on state                                                                  |
| Green LED            | Breathing                                    | BLE DFU mode               | Use the correct firmware procedure or exit DFU if update is not intended         |
| Green LED            | Blinking                                     | MCU activity               | Normal activity or processing; not necessarily an error                          |
| Blue LED             | Lights when a message is received            | Message indication         | Open the Meshtastic application to read the message                              |
| Front button         | Single press                                 | Dismiss notifications      | Clears notification state                                                        |
| Front button         | Double press                                 | Send the device's position | Requires a valid GNSS fix and configured position behaviour                      |
| Front button         | Triple press                                 | Toggle GPS on or off       | Turn GPS off to reduce power if location is not needed                           |
| Front button         | Long press                                   | Shut down the device       | Use this gesture for shutdown; the back button does not do it                    |
| Back button          | Single press                                 | Reset the device           | Restarts firmware without changing configuration                                 |
| Back button          | Double press                                 | Enter DFU mode             | Used for firmware update; observe green breathing LED                            |
| Back button          | Long press                                   | Not a power-off gesture    | Documented as not supporting long-press power off                                |

The front button is the user control on top of the device. Its actions are controlled by the Meshtastic firmware, so the exact behaviour can change with firmware version and configuration. The back button is positioned at the top of the device and is intended primarily for reset and boot-mode functions. A single press resets the device; a double press enters DFU mode. Do not use the back button as a daily power switch and do not assume a long press there will turn the unit off.

![WisMesh-Tag back reset and boot button](https://images.docs.rakwireless.com/meshtastic/wismesh-tag-reset-button.png)

_WisMesh-Tag back button. A single press resets the device and a double press enters DFU mode; the button does not support long-press power-off. Source: RAKwireless WisMesh Tag quickstart._

![WisMesh-Tag 4-pin magnetic charging and USB port](https://images.docs.rakwireless.com/meshtastic/wismesh-tag-port.png)

_WisMesh-Tag 4-pin magnetic charging and USB interface. The matching magnetic USB cable is included in the package. Source: RAKwireless WisMesh Tag quickstart._

The 4-pin top connector both recharges the battery and provides a USB interface for flashing or debugging firmware. The recommended charger is **5 V at 0.5 A**. Do not apply a higher voltage, reverse polarity or an unregulated industrial supply to the magnetic contacts. Use the included matching magnetic cable and a regulated USB adapter. Inspect the contacts for dirt, moisture or corrosion; a poor magnetic contact can look like a dead battery or a failed firmware update.

### Package contents and preparation

The quickstart lists the WisMesh Tag and a USB cable as the prerequisites. It also states that a matching magnetic connector cable with a USB connector is included in the WisMesh Tag package. The reviewed pages do not publish a broader box contents list, so confirm any lanyard, clip, documentation card or regional variant with the seller. No external antenna is listed; the antennas are internal.

| Item                   | Status in reviewed documents      | Check on receipt                                          |
| ---------------------- | --------------------------------- | --------------------------------------------------------- |
| WisMesh Tag unit       | Included                          | Enclosure intact, no cracks, charging contacts clean      |
| Magnetic USB cable     | Stated as included                | Connector magnets seat correctly and cable is not damaged |
| Battery                | Internal and installed            | Device should accept charge; do not open the enclosure    |
| Firmware               | Pre-flashed Meshtastic            | Confirm version in the application                        |
| External antenna       | Not listed; antennas are internal | Do not attempt to add an antenna through the enclosure    |
| Lanyard, clip or mount | Not stated in reviewed text       | Confirm with seller if the chosen use requires one        |
| Paper quick-start card | Not confirmed in reviewed text    | Download the official PDF as the authoritative copy       |

Before first power-on, connect the magnetic cable and charge the device fully. The red LED should illuminate while charging. The device can charge while switched off, so a dark green LED during charging is not by itself a failure. Once charged, disconnect the cable carefully and check that the contacts are dry and clean. If the device has been stored for a long time, allow a longer initial charge and observe whether the red LED eventually turns off or the application reports a healthy battery state.

### Meshtastic configuration applications

The quickstart lists four configuration options: the Android app, Apple app, web client and Python CLI. At least one must be installed to configure the device for a Meshtastic network. The device is pre-flashed, but it still needs a region, channel and other settings that match the mesh.

| Application or tool | Typical platform                                         | Best use in this deployment                                        | Official entry point                             |
| ------------------- | -------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------ |
| Android app         | Android phone or tablet                                  | Field setup, BLE pairing, map and message testing                  | https://meshtastic.org/docs/category/android-app |
| Apple app           | iPhone or iPad                                           | Field setup and portable mesh use                                  | https://meshtastic.org/docs/category/apple-apps  |
| Web client          | Desktop browser with compatible USB/Bluetooth connection | Configuration from a computer when a desktop workflow is preferred | https://meshtastic.org/docs/software/web-client  |
| Python CLI          | Computer with Python and USB/serial access               | Scripted configuration, diagnostics and repeatable provisioning    | https://meshtastic.org/docs/software/python/cli  |

The exact menu labels vary by Meshtastic release. Follow the current Meshtastic configuration guide rather than an old screenshot. The essential settings are the **region**, the **channel and PSK**, the **node identity**, and the **position/GPS reporting mode**. All nodes that need to communicate must use a compatible region and channel configuration. Incorrect region settings can cause illegal transmissions or failure to communicate; a channel mismatch will normally make nodes invisible to one another.

### Step-by-step setup and commissioning

#### Step 1 — Charge before first use

Connect the included magnetic USB cable to the 4-pin port and a regulated 5 V / 0.5 A USB charger. Confirm the red LED indicates charging. Allow the internal 1,000 mAh battery to charge fully before extended testing. Keep the device in a dry, room-temperature place and do not cover it while charging. The enclosure cannot be opened, so do not attempt to check the battery manually.

#### Step 2 — Install and open a configuration application

Install the Android app, Apple app, web client or Python CLI from the official Meshtastic documentation. Grant the permissions the operating system requires for Bluetooth scanning and location; some Android versions require location permission for BLE discovery. Use the current app version and check that the phone or computer has Bluetooth enabled if pairing over BLE.

#### Step 3 — Power on and confirm the LED state

Disconnect the charger and power the device on according to the Meshtastic quick-start procedure. Confirm the green LED shows the powered-on state. Remember that a long press of the front button shuts the device down, while the back button is for reset and DFU. If the green LED is breathing rather than solid, the device is in BLE DFU mode; single-press the back button to reset before normal configuration.

#### Step 4 — Pair or connect in the Meshtastic application

Open the application and scan for nearby Meshtastic devices. Select the WisMesh Tag when it appears. If the app asks for a device identity or pairing confirmation, follow the on-screen prompt. Keep the phone close to the device during discovery. If the device is not found, check that it is powered on, that the green LED is not in DFU mode, that Bluetooth is enabled on the phone and that no other device is already connected.

#### Step 5 — Set the region and legal radio parameters

Choose the correct region for the country of operation. The WisMesh Tag supports 8xx and 9xx MHz LoRa bands, but the legal frequency plan, duty cycle and power limits depend on the destination. Match the region with every other node in the mesh. Do not leave the device on a region that does not correspond to its hardware variant or the site's regulations. Confirm the selected region and regional frequency before transmitting.

#### Step 6 — Configure channel, identity and position behaviour

Set the mesh channel and, where used, the shared PSK. Set a clear long name and short name for the node so that messages and position reports are identifiable. Configure the position update policy for the use case: continuous tracking, periodic position, fixed position or disabled GPS. A double press of the front button sends the device's position when a fix is available; a triple press toggles GPS. Turn GPS off when location is not needed to conserve battery.

#### Step 7 — Confirm GNSS reception outdoors

Take the device outdoors with a clear view of the sky. Enable GPS if it was toggled off and allow time for a cold start. Check the application's node information and map for a valid position and satellite count if the app displays it. The official documentation does not state GNSS accuracy, time-to-first-fix or antenna gain, so record the observed fix time and location scatter rather than quoting a datasheet number. Indoor fixes may be impossible or highly inaccurate.

#### Step 8 — Send a test message and position

From a second compatible node, send a direct or channel message to the WisMesh Tag. Confirm the blue message LED lights when a message is received and that the message appears in the application. On the WisMesh Tag, double-press the front button to send its position and confirm that the other node or map receives it. Test the triple-press GPS toggle and a single press to dismiss notifications. Record the results and the time of day.

#### Step 9 — Verify reset and DFU indications without flashing

Single-press the back button and confirm that the device resets and returns to normal operation. If a firmware update is planned, double-press the back button and confirm the green breathing LED indicates BLE DFU mode. Do not double-press the back button casually during a field deployment; accidentally entering DFU mode takes the node off the mesh until it is reset or updated.

#### Step 10 — Label and record the asset

Attach a small external label if the site permits it, without covering the LEDs, buttons or charging contacts. Record the serial number, firmware version, region, channel name, node ID, battery charge date and the application used for configuration. Photograph the device and the official dimension figure if a custom mount is being made.

### Firmware and update procedure

The WisMesh Tag comes pre-flashed with Meshtastic firmware. RAKwireless recommends downloading the latest Meshtastic firmware and uploading it to the device to stay compatible with the Meshtastic network. For firmware 1.3 and 2.0, from November 1, 2022, the WisMesh device is auto-detected and works with stock firmware. The WisMesh Tag firmware filename pattern is:

`firmware-wismesh-tag-w.x.yy.zzzzzzz.uf2`

The `w.x.yy.zzzzzzz` portion changes with the release. Download the firmware from the official Meshtastic downloads page or the current RAKwireless resource, and verify that the file is intended for the WisMesh Tag and the installed radio variant. Do not use a firmware file for a different board, a different radio band or a generic nRF52 device merely because it has a similar name.

| Firmware step                 | Action                                                                  | Check                                                       |
| ----------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1. Identify current version   | Read the firmware version in the Meshtastic application                 | Record the version and build string                         |
| 2. Download official firmware | Use https://meshtastic.org/downloads or the RAKwireless quickstart link | File name matches `firmware-wismesh-tag-w.x.yy.zzzzzzz.uf2` |
| 3. Enter DFU mode             | Double-press the back button                                            | Green LED breathes; application or computer sees the device |
| 4. Flash                      | Follow the official nRF52 flashing guide                                | Use the correct UF2 and do not interrupt power              |
| 5. Verify                     | Read the firmware version again and check node operation                | Version updated; region, channel and position still correct |
| 6. Reset if needed            | Single-press the back button                                            | Device returns to solid green and normal mesh activity      |

The official flashing guide is the Meshtastic **Guide to flash nRF52 devices** at `https://meshtastic.org/docs/getting-started/flashing-firmware/nrf52`. The WisMesh Tag's 4-pin connector serves as a USB interface for flashing or debugging, and the included magnetic cable is the matching connection. If the magnetic cable is loose, the flash can fail or the device can disconnect; stabilise the device and cable before starting. Never remove power during a firmware write.

### Battery, charging and energy budgeting

The official specification gives a 1,000 mAh internal battery but does not state its nominal voltage, usable depth of discharge, charge current, self-discharge, operating temperature range or expected runtime. The following calculations are therefore illustrative only and must be replaced by measured results for an operational plan.

#### Example 1 — Nominal energy with an assumed cell voltage

If the internal lithium-ion cell is assumed to have a nominal voltage of 3.7 V, its nameplate energy would be `1.0 Ah × 3.7 V = 3.7 Wh`. This is an assumption for arithmetic, not a value stated in the reviewed official documentation. If a planning margin reserves 20% for ageing and low temperature, the illustrative usable energy would be `3.7 Wh × 0.80 = 2.96 Wh`.

#### Example 2 — Runtime with an assumed average current

Suppose a field test measures an average current of 10 mA at the battery. At 1,000 mAh, the first-order runtime is `1,000 mAh ÷ 10 mA = 100 hours`, or about 4.2 days, before applying ageing and depth-of-discharge margins. With a 20% margin, the illustrative runtime is about 80 hours. At an average 50 mA it is about 20 hours before margin, or 16 hours after the same margin. These numbers are not official runtime claims. GPS on, frequent position sends, high transmit power, dense mesh traffic and cold weather can increase average current substantially.

#### Example 3 — Charging time with an assumed charge current

The recommended charger is 5 V / 0.5 A, but the charger's output current is not necessarily the current entering the battery. If, purely as an arithmetic assumption, 500 mA were delivered continuously into a 1,000 mAh battery, the ideal charge time would be `1,000 mAh ÷ 500 mA = 2 hours`. A real lithium-ion charger tapers current during the constant-voltage phase, so the actual time will be longer. The reviewed documentation does not state the charge current or charge time; do not promise a two-hour recharge to a user.

#### Example 4 — GNSS and reporting duty cycle

Battery life is dominated by how often the GNSS receiver is on and how often the LoRa radio transmits. A node that keeps GPS continuously enabled and sends position reports every minute will consume far more energy than a node that enables GPS only when needed and sends a position occasionally. The triple-press GPS toggle gives field users a direct way to turn GPS off. The best engineering method is to measure current or battery depletion over a representative 24-hour period with the intended region, modem preset, position interval and message traffic.

### Using the buttons in the field

The front button is the primary user control. A single press dismisses notifications, which is useful when the blue message LED has illuminated and the user has seen the message. A double press sends the current position; if GPS is off or no fix is available, the node may not have a new position to send. A triple press toggles GPS on or off. A long press shuts down the device. Because there is no display, these patterns should be taught to field users and tested before deployment.

The back button is deliberately separate. A single press resets the device, and a double press enters DFU mode. A long press on the back button does not power off the device. Confusing the two buttons can leave a node in DFU mode or cause an unexpected reboot, so label the functions in the operating procedure and avoid pressing the back button during message tests unless a reset is intended.

| Field task             | Action                    | Expected indication                     | Caution                                                    |
| ---------------------- | ------------------------- | --------------------------------------- | ---------------------------------------------------------- |
| Dismiss a notification | Single press front button | Notification state clears               | Does not delete the message history in all app versions    |
| Send position          | Double press front button | Position packet is sent if a fix exists | GPS must be on and the node must have a usable position    |
| Turn GPS on or off     | Triple press front button | GPS state changes                       | Confirm in the app; turning GPS off stops new fixes        |
| Shut down              | Long press front button   | Device powers down                      | Back-button long press does not shut down                  |
| Reset                  | Single press back button  | Device restarts                         | May interrupt an in-progress message or firmware operation |
| Enter DFU              | Double press back button  | Green breathing LED                     | Only use when ready to flash; reset to leave DFU           |

### Meshtastic network design and deployment scenarios

#### Scenario A — Hiker position beacon

A hiker carries the WisMesh Tag in a jacket pocket or on a backpack strap with a clear view of the sky. Other members of the group carry compatible Meshtastic nodes or use a portable tracker. The group uses the same region and channel. GPS is enabled for the hike, position is sent at intervals or by front-button double press, and the blue LED confirms incoming messages. The hiker turns GPS off when location sharing is not needed. The thin enclosure is kept out of standing water and away from hard impacts.

#### Scenario B — Base camp and relay coverage

A camp has a WisMesh Tag at the entrance and another Meshtastic node on a raised pole near the main tent. The tag's internal antenna is sufficient for short-range wearable use, but the camp's range is determined by terrain, vegetation, radio preset and node height. A relay or gateway at a higher point extends coverage. The installer does not assume that a single tag can cover a valley; a site survey sends test messages from likely user positions and records delivery success.

#### Scenario C — Incident-response team without cellular coverage

An incident-response team uses Meshtastic to exchange text messages and positions when cellular networks are unavailable. Each team member carries a WisMesh Tag, while a command post uses a larger Meshtastic device or a gateway if internet backhaul is available. The team pre-configures the region, channel, PSK and node names before deployment. The command post records each tag's battery state and tests the front-button double-press position function. The tag's no-display design is an advantage for a simple wearable node, but the lack of a screen means users must rely on the phone app or LED indications during the operation.

#### Scenario D — Temporary asset tracking

A WisMesh Tag is attached to a portable asset or vehicle for a short field exercise. The installer confirms the enclosure is not damaged, the magnetic charging contacts are covered or protected from mud, and the GPS antenna has a sky view. The receiver records position at a configured interval and the mesh carries the position to another node. Because the official documentation does not state a tracking accuracy or battery runtime, the exercise includes a time-stamped baseline and a recovery plan if the battery is depleted.

#### Scenario E — Lab provisioning before issue

A technician charges a batch of tags, connects each one to the configuration application, checks the firmware version, sets the same region and channel, assigns unique node names and verifies that the back button resets the unit. The technician records the MAC or node identifier and the firmware filename used. Tags are then powered down with a documented charge state and stored in a dry, cool place. This workflow avoids field configuration errors and creates an auditable asset record.

### Acceptance testing and field baseline

| Test                 | Method                                                | Acceptance evidence                                                   |
| -------------------- | ----------------------------------------------------- | --------------------------------------------------------------------- |
| Physical inspection  | Check enclosure, buttons, magnetic contacts and cable | No cracks, no loose contacts; cable seats cleanly                     |
| Charging             | Connect 5 V / 0.5 A charger and observe red LED       | Red LED on; device accepts charge while off                           |
| Power state          | Power on and observe green LED                        | Solid green; no breathing DFU pattern                                 |
| BLE connection       | Open Meshtastic app and scan                          | Device appears and connects with Bluetooth enabled                    |
| Region and channel   | Read settings in app                                  | Correct legal region and matching channel/PSK                         |
| Firmware             | Read version in app                                   | Matches intended release and has the correct WisMesh Tag file lineage |
| GNSS                 | Take outdoors; check position and fix status          | Valid position appears within a recorded test time                    |
| Position send        | Double press front button                             | Position packet received by a second node or visible in app           |
| GPS toggle           | Triple press front button                             | GPS state changes as confirmed in app                                 |
| Message receive      | Send from another node                                | Blue LED illuminates and message appears                              |
| Notification dismiss | Single press front button                             | Notification state clears                                             |
| Reset                | Single press back button                              | Device restarts and reconnects                                        |
| DFU                  | Double press back button, then reset                  | Green breathing LED in DFU; normal operation after reset              |
| Mesh reach           | Send messages from several expected positions         | Delivery success recorded with location, time and radio settings      |

### Maintenance and handling

The reviewed quickstart does not publish a detailed maintenance schedule. The following care practices follow the sealed enclosure, internal battery and weatherproof claim without assuming a numeric IP rating or opening the device.

| Interval               | Task                                                             | Reason                                                                       |
| ---------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Before each field use  | Inspect enclosure, buttons, charging contacts and magnetic cable | Detect cracks, dirt, corrosion or cable damage                               |
| After wet or dirty use | Wipe dry with a soft cloth; keep the magnetic port clean and dry | Reduce connector corrosion and charging faults                               |
| Monthly in storage     | Check charge state and recharge if low                           | Lithium-ion cells should not be left deeply discharged                       |
| After firmware changes | Recheck region, channel, node name and GPS state                 | Firmware updates or resets can expose configuration mistakes                 |
| After a fall or impact | Inspect the sealed case and test charging, BLE and GNSS          | The enclosure cannot be opened without damage; do not rely on a cracked case |
| End of life            | Recycle through a proper electronic/battery stream               | The internal battery is not user-replaceable                                 |

Do not leave the device in a hot vehicle, near a heater, in direct sun for long periods or in freezing water. Do not attempt to open the case, replace the battery, drill the enclosure or attach an external antenna. Do not immerse the magnetic connector if the enclosure is damaged. If the device becomes hot, swollen, discoloured, smoky or odorous, stop using it, keep it away from combustible material and seek professional service or recycling.

### Troubleshooting

| Symptom                                | Likely cause                                                                            | Fix                                                                                                         |
| -------------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Red LED does not light when charging   | Cable not seated, USB source off, dirty contacts or damaged cable                       | Reseat the magnetic connector, try a known 5 V / 0.5 A USB source and inspect the contacts                  |
| Device does not stay on after charging | Battery depleted or not charged enough; fault in the sealed pack                        | Leave on charge longer, check red LED, then reset with a single press of the back button                    |
| Green LED is breathing                 | BLE DFU mode                                                                            | Single-press the back button to reset, or perform the intended firmware update                              |
| Green LED does not light at all        | Device switched off, battery discharged or charging-only state                          | Charge fully and check the power-on procedure; do not open the enclosure                                    |
| App cannot find the device             | Device off, Bluetooth disabled, phone permission missing, already connected or DFU mode | Check power, Bluetooth, app permissions and reset the device                                                |
| GPS never gets a fix                   | Indoors, GPS toggled off, cold start or poor sky view                                   | Go outdoors, triple-press the front button to enable GPS, wait for a clear-sky fix and check the app        |
| Double press does not send position    | GPS off, no fix or position configuration disabled                                      | Enable GPS, wait for a fix and confirm position settings in the app                                         |
| Blue message LED never lights          | No message received, wrong channel/region, out of range or no other node active         | Verify region, channel and PSK; test with a nearby node and check antenna/enclosure orientation             |
| Messages from other nodes are missing  | Region or channel mismatch, different PSK, hop limit or radio preset                    | Compare all Meshtastic settings and test with nodes that are known to work                                  |
| Back button long press does nothing    | By design: the back button does not support long-press power-off                        | Use the front button long press for shutdown                                                                |
| Firmware update is not offered         | Wrong device selected, device not in DFU, cable disconnected or file not for this board | Double-press the back button, use the included cable and verify the UF2 filename                            |
| Device disconnects during flashing     | Loose magnetic cable or power interruption                                              | Stabilise the cable, restart the DFU procedure and never unplug during a write                              |
| Battery life is shorter than expected  | GPS left on, frequent reports, high traffic, cold conditions or ageing                  | Turn GPS off when not needed, reduce reporting, check settings and measure the actual average current       |
| Range is poor                          | Terrain, buildings, antenna orientation, node height, region, preset or interference    | Move nodes, raise a relay, use the correct region/preset and conduct a site survey                          |
| Enclosure cracked or bent              | Impact, attempted opening or excessive force                                            | Stop using it; the enclosure cannot be opened without damage and a damaged case may lose weather resistance |
| Charging contacts corroded             | Moisture, salt, dirt or poor storage                                                    | Dry and clean gently; use a protected storage position and replace a damaged cable                          |

### Frequently asked questions

**What is the WisMesh Tag?** It is a compact Meshtastic tracker with an nRF52840 MCU, SX1262 LoRa transceiver, 1,000 mAh internal battery, GNSS, accelerometer and internal LoRa/BLE/GNSS antennas. It has no display and is configured through a Meshtastic application.

**Is it the same as the WisMesh-Tag Meshtastic tracker in the workbook?** Yes, the hyphenated workbook name and the official “WisMesh Tag” name refer to the same product family in the reviewed documentation. Confirm the regional band and package contents with the seller.

**Does it have a screen?** No. The official overview explicitly states that the WisMesh Tag does not have a display. Use the LEDs, buttons and connected application.

**Can I replace or open the battery?** No. The enclosure cannot be opened without damaging the device, and the battery is internal. Do not pry the case or attempt a user battery swap.

**What charger should I use?** The quickstart recommends a **5 V, 0.5 A** USB charger and says a matching magnetic USB connector cable is included. Use a regulated source and inspect the contacts before charging.

**How do I turn it off?** The official quickstart states that a **long press of the front button** shuts down the device. The back button does not support long-press power-off.

**How do I send my position?** Double-press the front button. A valid GNSS fix and the correct position settings are still required. Triple-press the front button to toggle GPS on or off.

**What does the blue LED mean?** The blue LED is the message indicator. It lights when a message is received. It does not by itself prove that the message reached every node in the mesh.

**Why does the green LED breathe?** Breathing green indicates BLE DFU mode. If a firmware update is not intended, single-press the back button to reset the device.

**How do I update the firmware?** Download the official WisMesh Tag UF2 file matching the device and follow the Meshtastic nRF52 flashing guide. The firmware filename pattern is `firmware-wismesh-tag-w.x.yy.zzzzzzz.uf2`. Enter DFU mode with a double press of the back button and use the included magnetic cable.

**Does it work with stock Meshtastic firmware?** The quickstart says the WisMesh device is auto-detected for firmware 1.3 and 2.0 from November 1, 2022, and works with stock firmware. Still confirm the current release and exact hardware revision.

**Does it have an external antenna connector?** No external antenna is described; the LoRa, BLE and GNSS antennas are internal. Do not drill or open the enclosure to add one.

**What is its IP rating?** The official overview calls the enclosure weatherproof, but a numeric ingress-protection rating is not stated in the reviewed text. Do not quote an IP number without the current official datasheet or label.

**What are its dimensions and weight?** Numeric dimensions are not stated in the reviewed text; the quickstart contains a dimension figure. Weight is also not stated in the reviewed text. Measure the delivered unit before making a custom mount.

**How long does the battery last?** The battery is 1,000 mAh, but the official pages do not state a runtime. Battery life depends on GPS state, transmit power, reporting interval, mesh traffic, temperature and ageing. Use the illustrative calculations above only as a starting point and measure the actual duty cycle.

**Which frequency band should I order?** The official page says 8xx and 9xx MHz LoRa bands, but it does not list every regional sub-band. Confirm the exact legal frequency for the destination and order the matching variant.

**Can I use it without a phone?** The device can operate as a pre-configured node, and the front and back buttons provide limited local control. Initial configuration, message reading and firmware management require a compatible application or tool. There is no on-device display.

**What certifications are listed?** The official overview links CE and FCC certification documents for the WisMesh Tag. Download the current files from the official certification page and confirm they match the hardware revision.

### Downloads and technical documents

| Resource                                  | Link                                                                                                               | Purpose                                                             |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| WisMesh Tag product overview              | https://docs.rakwireless.com/product-categories/meshtastic/wismesh-tag/overview/                                   | Hardware features, certification links and getting-started resource |
| WisMesh Tag quickstart                    | https://docs.rakwireless.com/product-categories/meshtastic/wismesh-tag/quickstart/                                 | LEDs, buttons, charging, firmware pattern and setup                 |
| WisMesh Tag Getting Started PDF           | https://downloads.rakwireless.com/Meshtastic/Quick%20Start%20Guide\_WisMesh%20Tag.pdf                              | Printable quick-start guide with figures                            |
| Meshtastic introduction                   | https://meshtastic.org/docs/introduction                                                                           | Mesh network concepts and ecosystem overview                        |
| RAKwireless Meshtastic Basic Device Setup | https://docs.rakwireless.com/product-categories/meshtastic/meshtastic-basic-device-setup/                          | RAKwireless setup context                                           |
| Meshtastic firmware downloads             | https://meshtastic.org/downloads                                                                                   | Current UF2 firmware files                                          |
| Meshtastic nRF52 flashing guide           | https://meshtastic.org/docs/getting-started/flashing-firmware/nrf52                                                | Firmware update procedure                                           |
| Meshtastic configuration guide            | https://meshtastic.org/docs/configuration/                                                                         | Region, channel, position and node settings                         |
| Android application documentation         | https://meshtastic.org/docs/category/android-app                                                                   | Android setup and use                                               |
| Apple application documentation           | https://meshtastic.org/docs/category/apple-apps                                                                    | Apple setup and use                                                 |
| Web client documentation                  | https://meshtastic.org/docs/software/web-client                                                                    | Browser-based configuration                                         |
| Python CLI documentation                  | https://meshtastic.org/docs/software/python/cli                                                                    | Command-line configuration and diagnostics                          |
| CE certification                          | https://downloads.rakwireless.com/Meshtastic/Certifications/WisMesh\_Tag/WisMesh\_Tag\_CE\_Certification.pdf       | CE compliance document                                              |
| FCC DTS certification                     | https://downloads.rakwireless.com/Meshtastic/Certifications/WisMesh\_Tag/WisMesh\_Tag\_FCC\_Certification(DTS).pdf | FCC DTS compliance document                                         |
| FCC DXX certification                     | https://downloads.rakwireless.com/Meshtastic/Certifications/WisMesh\_Tag/WisMesh\_Tag\_FCC\_Certification(DXX).pdf | FCC DXX compliance document                                         |
| Product image                             | https://images.docs.rakwireless.com/meshtastic/wismesh-tag.png                                                     | Product appearance                                                  |
| User button figure                        | https://images.docs.rakwireless.com/meshtastic/wismesh-tag-button.png                                              | Front-button location                                               |
| Back-button figure                        | https://images.docs.rakwireless.com/meshtastic/wismesh-tag-reset-button.png                                        | Reset and DFU button location                                       |
| Magnetic port figure                      | https://images.docs.rakwireless.com/meshtastic/wismesh-tag-port.png                                                | 4-pin charging and USB port                                         |

### References and validation

This review used the official RAKwireless WisMesh Tag overview and quickstart pages, the linked Quick Start Guide PDF, the product figures, the certification links and the Meshtastic documentation linked from the quickstart. Workbook row 36 was compared with the official name. No WisMesh Tag hardware was charged, paired, flashed, opened or field-tested. The official text does not state a numeric ingress-protection rating, enclosure dimensions, weight, operating temperature, GNSS accuracy, transmit power, charge current or runtime; those gaps are stated explicitly rather than filled with guesses. Energy and charging calculations in this page are illustrative examples with stated assumptions, not measured performance claims.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7590 Field Tester Pad](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md)
