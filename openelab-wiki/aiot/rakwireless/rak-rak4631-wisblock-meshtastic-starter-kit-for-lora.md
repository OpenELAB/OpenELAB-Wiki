---
keywords:
  - RAK4631 WisMesh Starter Kit
  - Meshtastic RAK4631 setup
  - RAK19007 Meshtastic
  - RAK4631 UF2
  - Meshtastic BLE
  - Meshtastic private channel
  - WisMesh GPS OLED
description: >-
  Build a RAK4631 WisMesh Meshtastic node: kit options, antennas, UF2 firmware,
  BLE setup, private channels, GPS, power and field tests.
---

# RAK4631 WisMesh Meshtastic Starter Kit: Assembly and Setup

{% hint style="info" %}
**Product scope:** RAKwireless WisMesh RAK4631 Starter Kit for Meshtastic. The exact pre-flashed WisMesh SKU could not be matched to a current OpenELAB listing. The related verified **Arduino WisBlock Starter Kit** contains RAK19007 + RAK4631: [868 MHz, Rak-115014](https://openelab.io/products/rakwireless-wisblock-rak19007-and-rak4631?variant=45589842198726) or [915 MHz, Rak-116013](https://openelab.io/products/rakwireless-wisblock-rak19007-and-rak4631?variant=49861533597894). These are hardware-compatible development options, not a confirmed identical Meshtastic-preflashed bundle. Check antennas, base, sensor/display options and firmware before ordering. See the [manufacturer WisMesh kit overview](https://docs.rakwireless.com/product-categories/meshtastic/wismesh-starter-kit/overview/).
{% endhint %}

### What is the RAK4631 WisMesh Starter Kit?

The RAKwireless WisMesh RAK4631 Starter Kit is a modular DIY Meshtastic device built around a low-power nRF52840 MCU and SX1262 LoRa transceiver. It is designed for off-grid text communication, mobile location reporting, configured repeaters and sensor nodes. Meshtastic is an open-source mesh protocol on LoRa, not LoRaWAN: messages hop between compatible devices without requiring a mobile network, LoRaWAN network server or Wi-Fi router for local communication. A phone connects over Bluetooth Low Energy to a radio node, not directly to distant devices.

Use a second compatible node to verify the first radio link. A single kit cannot demonstrate a two-node radio path by itself. Mesh radio is a supplementary communication tool, not a guaranteed emergency communications service.

### What can you build?

| Project                  | Recommended configuration                                               | Engineer's success criterion                                         |
| ------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Basic portable chat node | Core + base + LoRa/BLE antennas + phone                                 | Two nodes exchange text on same region and channel                   |
| Remote sensor station    | Add compatible WisBlock sensor, suitable enclosure and battery/solar    | Periodic sensor data received and correctly decoded                  |
| Position tracker         | Optional RAK12501 GNSS + GPS antenna                                    | Valid fix outdoors, position shared only with intended channel       |
| Fixed relay              | Weather-resistant enclosure, safe power, suitable antenna and node role | Repeatable improvement to peer delivery, not just extra rebroadcasts |
| Display-equipped node    | Optional RAK1921 OLED or supported display                              | Readable screen, correct pin and display configuration               |
| Evaluation platform      | Use standard Arduino Core or pre-flashed kit                            | Reversible application update with documented firmware versions      |

### Specifications and kit selection

| Component / capability   | Details                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Core                     | RAK4631 Arduino/UF2 variant, Nordic nRF52840 with SX1262                                                   |
| Processor / storage      | Arm Cortex-M4F, 64 MHz, 1 MB Flash, 256 KB RAM                                                             |
| Communication            | LoRa mesh + BLE 5.0 interface to phone; no onboard Wi-Fi                                                   |
| Core dimensions          | 20 × 30 mm, installed on selected WisBlock Base                                                            |
| Base boards              | RAK19007, RAK19003 or RAK19001 per current printed getting-started sheet                                   |
| LoRa antenna options     | 2 dBi SMA rubber antenna with IPEX-to-SMA pigtail, or included PCB LoRa antenna                            |
| BLE antenna              | PCB antenna attaches to BLE-labelled port                                                                  |
| USB                      | Cable to the selected base board; data and appropriate USB power                                           |
| Power                    | USB or approved compatible rechargeable single-cell battery; supported 5 V solar input depends on base     |
| Firmware                 | Pre-flashed Meshtastic in official WisMesh kit; current generic RAK4631 target supports base autodetection |
| Optional GNSS            | RAK12501 plus GPS antenna, if ordered                                                                      |
| Optional OLED            | RAK1921 with pin header; verify mechanical orientation and board revision                                  |
| Other optional equipment | Compatible sensors and enclosure options; not all included in every configuration                          |

Reference: [official quick start PDF](https://downloads.rakwireless.com/Meshtastic/Quick%20Start%20Guide_WisMesh%20RAK4631%20Starter%20Kit.pdf) and [Core datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/). A kit's temperature and weather resistance depend on its exact enclosure, battery and modules; do not apply the Core's industrial-temperature rating to the assembled node.

#### Package inventory checklist

The manufacturer printed sheet specifies one supported base, one RAK4631 core, one SMA rubber LoRa antenna, one IPEX-to-SMA pigtail, one BLE antenna, one LoRa PCB antenna and one USB cable. GNSS module, GPS antenna and OLED are optional. Verify physical package contents with your order before soldering or energizing. Battery, solar panel and enclosure selection also depend on the option ordered.

* [ ] Core and base model confirmed; board not damaged.
* [ ] Region-appropriate LoRa hardware and antenna identified.
* [ ] All needed antennas, fasteners and data cable available.
* [ ] Optional sensors/display fitted to compatible slot.
* [ ] Rechargeable battery polarity and dimensions confirmed if used.
* [ ] A second node and phone or USB client arranged for testing.

### Hardware assembly and antennas

#### Install the Core and optional modules

The official kit normally arrives with the Core already seated on the base. For the related Arduino kit or replacing components, remove USB/battery/solar power and work on an ESD-safe surface. Align the WisConnector and mounting holes, press carefully over the connector, then secure the board with appropriate M1.2 × 3 mm screws. Use the same process on supported bases but confirm slot location for each sensor.

![RAK4631 to WisBlock Base board connection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/rak5005-connect.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![RAK4631 mounting sketch showing connector and screw](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/mounting-sketch.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

For removal, release fasteners before lifting. Check the silkscreen removal point and lift at the connector area evenly; do not pull on antennas, pry away a corner or bend the PCB.

![Remove mounting screws](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/16.removing-screws.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![Find designated detachment position](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/17.detaching-silkscreen.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![Correct module detachment motion](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/18.detaching-module.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

#### Attach LoRa and BLE antennas

1. Find the LoRa and BLE markings on the RAK4631. Do not swap them.
2. For the external rubber antenna, connect the miniature RF pigtail to the LoRa port, secure the SMA bulkhead if used, then screw the rubber antenna onto it. Avoid tension on the cable.
3. Alternatively, connect the region-compatible PCB LoRa antenna instead. The two LoRa antennas are alternatives for the one port, not simultaneous connections.
4. Attach the BLE PCB antenna to the BLE port. Press miniature connectors gently and vertically, with the two halves aligned.

![2 dBi SMA rubber LoRa antenna and pigtail option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/rubber-antenna.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![LoRa PCB antenna option](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/lora-pcb-antenna.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![BLE PCB antenna](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/ble-antenna.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

![RAK4631 labelled antenna connectors](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/rak4631-antenna-label.png?fm=webp)

_Source: RAKwireless WisMesh Starter Kit quick start._

Never power a radio with its intended antenna disconnected. Keep PCB antennas away from metal, battery cells, cables carrying fast switching signals and one another. Do not bend the pigtail tightly or twist the miniature connector. The rubber antenna may require a mechanically supported bulkhead on the case.

Verify antenna band with the [2 dBi rubber antenna specification](https://downloads.rakwireless.com/Accessories/Antenna/Rubber-Antenna/2701C042_Sunnyway_LoRa%20Antenna_SWE047-ZT_20240411.pdf), [863–870 MHz PCB antenna PDF](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_863-870_MHz_\(RAKARB04\)_Datasheet.pdf) or [902–928 MHz PCB antenna PDF](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_902-928_MHz_\(RAKARB03\)_Datasheet.pdf). Use the correct H/L hardware variant; a software country selection cannot retune the RF matching network.

#### Optional RAK12501 GNSS and RAK1921 OLED

The [official kit PDF](https://downloads.rakwireless.com/Meshtastic/Quick%20Start%20Guide_WisMesh%20RAK4631%20Starter%20Kit.pdf) includes assembly diagrams for the RAK19001, RAK19003 and RAK19007 arrangements.

1. Power off and seat the RAK12501 in its supported sensor slot following its own mounting guide. Attach the GPS antenna to the GNSS module—not to the radio's LoRa or BLE port. Position it toward open sky and avoid shielding.
2. If your kit includes the RAK1921 display, verify pin-header location and orientation against the PDF. RAK calls for soldering the display header to the base and trimming if necessary. Only do this with batteries and USB removed, suitable soldering equipment and skill. Ensure no shorted pins or conductive trimming debris.
3. Recheck seating and the display clearance inside the enclosure. Only then power up for the first test. If optional modules complicate boot, remove them (with power disconnected) to isolate the Core first.

### Battery, enclosure and field power

A compatible WisBlock Base provides battery charging and USB power; the RAK4631 itself is not a charger. Use the base datasheet for permissible single-cell rechargeable battery, connector polarity and current. The common 3.7 V nominal / 4.2 V charged LiPo and 5 V solar options are described in [RAK4631 installation](rak-rak4631-wisblock-lpwan-module-arduino.md). Never connect a 12 V panel, use an unverified battery connector, or attach USB/solar to a board using a non-rechargeable cell. Use appropriate battery protection and an enclosure that does not compress or puncture the cell. Keep the antenna clear of metal; add strain relief and cable glands if deployed outdoors. Do not assume the starter kit as shipped is weatherproof.

Engineering checklist for a solar node: confirm dark-period battery reserve, sensor sampling rate, transmit airtime, standby consumption, charger input voltage at open-circuit and low-temperature charging restrictions. Test real current including GPS, screen, LEDs and mesh forwarding. A larger battery does not compensate for insufficient sunlight or excessive retransmissions.

### Firmware: verify, flash and recover

#### Identify the correct target

The manufacturer ships the WisMesh kit with Meshtastic installed. If its firmware is compatible with the rest of your network, configure it first. If updating, use [Meshtastic downloads](https://meshtastic.org/downloads/) and [web flasher](https://flasher.meshtastic.org/). Keep backup settings and note the existing firmware version before replacing it.

| Configuration                    | File selection                                                          |
| -------------------------------- | ----------------------------------------------------------------------- |
| Standard RAK4631, supported base | firmware-rak4631-w.x.yy.zzzzzzz.uf2 (version placeholders)              |
| RAK4631 + RAK14000 E-Ink         | firmware-rak4631\_eink-w.x.yy.zzzzzzz.uf2                               |
| Old RAK19003 v1.2 builds         | Board-specific historical target; EOL, do not select for new deployment |
| RAK4631-R / RUI3 bootloader      | Not directly UF2-compatible; use manufacturer conversion first          |
| Non-RAK4631 MCU                  | Different target and procedure; do not flash RAK4631 UF2                |

Firmware 1.3/2.0 onward introduced general base autodetection. Modern filenames can vary; select the RAK4631 device target, not a file merely containing "nRF52".

#### USB UF2 update

1. With both antennas connected, plug in a verified USB data cable.
2. Double-tap the reset button on the WisBlock Base. The RAK4631 mass-storage drive should appear. Open INFO\_UF2.TXT to verify target and bootloader version.
3. Download a compatible release, unpack the archive if needed, and copy the matching application UF2 onto that drive. Do not copy the ZIP itself or bootloader ZIP as an app.
4. Wait while the board writes and reboots; drive disappearance on reboot is normal.
5. Open the serial log or phone app and verify firmware version. If the optional screen is installed, its startup display can provide a second indication.

![UF2 drive example](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/new-drive.png?fm=webp)

_Source: RAKwireless RAK4631 Bootloader Update Guide._

If no UF2 drive appears, try a known-good cable and USB port, ensure the base reset button is accessible, close serial programs and double-tap again. For older bootloader or RUI3 conversion, use [RAK4631 Arduino bootloader and recovery guide](rak-rak4631-wisblock-lpwan-module-arduino.md) and [manufacturer Meshtastic setup](https://docs.rakwireless.com/product-categories/wisblock/rak4631/meshtastic-setup/). Flashing application UF2 preserves the compatible bootloader; flashing a different Arduino application removes Meshtastic. Factory reset/erase is destructive and may remove channels or stored settings—use only after backup.

### Mobile setup: connect and configure Meshtastic

Install the [Meshtastic application](https://meshtastic.org/docs/software/) on Android or iOS, turn on BLE and grant the device permissions required for communication. The following menu labels follow RAK's Android example; iOS and firmware versions may present equivalent settings differently.

#### 1. Pair the node

Open the app's device selector, tap the add button, choose the correct node and respond to pairing. If equipped with a display, use its displayed PIN. A displayless device may use 123456; if not, use its serial debug log over USB to find the generated PIN. Avoid connecting to a similarly named nearby node.

![Add a Meshtastic device in Android app](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/01-android-add-device.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

![Enter the device BLE pairing PIN](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/04-android-add-device.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

Expected result: a connected node, device information and current firmware status. If you need a USB-only or desktop workflow, use the [Meshtastic Web Client](https://client.meshtastic.org/) with a supported Web Serial browser, or the Python CLI below.

#### 2. Set the permitted region

New nodes can show UNSET; this must be changed before the first radio test. Select the region appropriate to the physical location, the hardware band and local radio rules. For example EU\_868 and US are different regulatory/radio settings, not interchangeable. Consult [Meshtastic region configuration](https://meshtastic.org/docs/configuration/radio/lora/) for current values and limitations. Keep defaults unless there is a reason to make a custom network.

![Select the correct Meshtastic region](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/07-android-device-region.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

#### 3. Channel and encryption

In the Radio Configuration menu, open Channels. Default LONGFAST settings make initial interoperability convenient, but default/public channels are not suitable for confidential communications. Set a meaningful channel name and create a unique private PSK for a closed deployment. Copy channel settings securely to each intended participant (QR sharing can expose key material; do not publish it). Meshtastic channel protection and node identity do not guarantee anonymity or safety against traffic analysis. Keep position and personal details off public channels.

![Configure private channel name and PSK](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/11-android-custom-channel.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

#### 4. LoRa modem preset and frequency slot

In LoRa configuration, compare all nodes' region, modem preset, frequency slot and frequency offset. Primary channels/PSKs must also match. The official private sensor-network example switches from LONG\_FAST to SHORT\_FAST and uses a selected frequency slot; these values are only appropriate when every node uses them and the region permits them. Do not change settings on only one end. Faster presets trade link budget/range for lower airtime depending on environment.

![Meshtastic modem preset and frequency slot settings](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/12-android-custom-lora-config.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

#### 5. Configure node identity and role

Give each unit a distinguishable long and short name. Start with the default client role for normal two-node testing. Select repeater, tracker or other specialized roles only after checking current [Meshtastic device configuration](https://meshtastic.org/docs/configuration/radio/device/); excessively aggressive forwarding in a busy mesh can decrease delivery reliability. Test role changes on a bench before mounting devices remotely.

#### 6. GNSS and display

If the device has a compatible GNSS module, open Position settings. Enable appropriate location reporting only if desired. Set reasonable update intervals so GPS and radio traffic do not exhaust a battery. Validate a first fix outdoors under open sky. A node without GNSS can use a fixed location if that is desired; distinguish fixed configuration from live position.

![Meshtastic GNSS position settings](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/17-android-gnss-settings.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

If a screen displays corruption, open Display settings and try the supported display type rather than random pin assignments. The RAK help recommends SSD1306 for its applicable OLED devices; confirm RAK1921 or other target first. If the screen is blank, check firmware target, header, module power and display configuration before replacing the board.

![Display type and OLED detection settings](https://res.rakwireless.com/ext/images.docs.rakwireless.com/meshtastic/meshtastic-quick-start/18-android-display.png?fm=webp)

_Source: RAKwireless WisMesh Basic Device Setup._

#### 7. Optional MQTT gateway

A standard RAK4631 has BLE and USB, not onboard Wi-Fi. It can be part of a gateway setup using appropriate external connectivity or companion equipment; do not follow the ESP32 Wi-Fi instructions for this nRF52840 core. In LoRa settings, Ignore MQTT filters broker-originated messages; OK to MQTT permits sharing data to MQTT when a gateway and channel settings enable it. Also configure channel uplink/downlink policy, broker credentials, access permissions and data retention. Disable cloud forwarding of private locations or sensitive telemetry unless intentionally authorized. See [RAK WisMesh Basic Setup Guide](https://docs.rakwireless.com/product-categories/meshtastic/meshtastic-basic-device-setup/) for the linked gateway guide.

### Practical test 1: two-node off-grid message

Equipment: two compatible configured nodes, one or two phones (or a phone and USB client), antennas, stable supplies. Record firmware, region, channel, preset and frequency slot. Keep nodes a few metres apart to establish a bench baseline; don't put radiating antennas directly against each other.

1. Pair phone A with node A; connect phone B or USB client to node B.
2. Check node names and matching communication settings.
3. On A, send a short text such as "OpenELAB bench test A-01".
4. On B, confirm the exact text and sender node ID. Reply B-01; verify at A.
5. Record whether delivery is direct or relayed, timestamp, RSSI/SNR if displayed and any retry status. On a public channel others may receive the text; use a private test channel without sensitive information.
6. Disconnect Internet/mobile data on the phone only if appropriate for the test; local mesh text should not rely on Internet when BLE and RF remain available.

Acceptance criterion: successful bidirectional exchange of unique messages, with sender ID and timestamps recorded. BLE connected alone is not proof of a working LoRa path.

### Practical test 2: USB client and engineering logs

Install the current [Meshtastic Python CLI](https://meshtastic.org/docs/software/python/cli/) in a virtual environment. Use a known USB device name from your operating system. The commands below are common examples; inspect --help for installed CLI version.

```bash
python3 -m venv mesh-env
source mesh-env/bin/activate
python -m pip install meshtastic
meshtastic --help
meshtastic --port /dev/ttyACM0 --info
meshtastic --port /dev/ttyACM0 --nodes
meshtastic --port /dev/ttyACM0 --sendtext "OpenELAB serial test"
```

On Windows activate mesh-env\Scripts\activate and replace the serial port with the actual COM port. On macOS use the enumerated /dev/cu.usbmodem… device. The information and nodes output provide configuration and mesh visibility; the receiving peer should show the same test text. If the CLI reports device busy, close the serial monitor or Web Client. To collect a reproducible support case, save the output with version and timestamp; redact PSKs, private position and personal identifiers.

### Practical test 3: GPS, telemetry and coverage

For an equipped position node, verify GNSS fix under sky, device-reported time, coordinates and position interval; then verify another intended node receives them. For a compatible sensor module, enable the appropriate Telemetry function in the current firmware and ensure the exact sensor is supported. Establish a bench reading before trusting it outdoors. Confirm temperature/pressure/humidity units rather than treating all fields as generic values.

For a coverage experiment, start with the working bench configuration and test at progressively increasing distances along a safe route. Maintain legal RF settings, avoid traffic or restricted locations, record antenna height, orientation, obstructions, environment, number of messages sent/received and signal metrics. Compute packet delivery as received ÷ sent × 100%. Repeat each segment and reverse direction. Mesh links may be asymmetric or affected by routing; don't report maximum range based on a single successful packet.

### Troubleshooting: isolate hardware, software and radio

| Symptom                     | Likely issue and next action                                                                           | Verification                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| No lights / no USB port     | Check cable, base, supply, Core seating; remove optional modules with power off                        | USB enumerates                     |
| BLE not found               | Turn on permissions, reset node, verify Meshtastic firmware and BLE antenna; close competing app       | Node appears                       |
| Incorrect pairing PIN       | Read display or serial debug; forget stale phone pairing and retry                                     | Connected app shows config         |
| Region shows UNSET          | Select proper local region before RF TX                                                                | Region persisted                   |
| Can pair but cannot message | Compare antennas, hardware band, region, preset, slot, offset, channel name and PSK; direct bench test | Both receive unique text           |
| UF2 not accepted            | Correct target and compatible Arduino UF2 bootloader; check INFO\_UF2.TXT                              | Application reboots                |
| GNSS no fix                 | GPS antenna on GNSS module, clear sky, module detection and position setting                           | Valid fix and plausible position   |
| OLED garbled/blank          | Inspect header, power, driver and display target                                                       | Clear text                         |
| Low battery life            | Review GPS interval, role, retransmits, display, sensors; measure actual current                       | Measured duty cycle matches budget |
| Resets during transmit      | Inspect charged battery, connector, regulator, USB cable voltage drop                                  | Stable TX and no reset logs        |
| Mesh congested              | Return to suitable default role/preset, reduce unnecessary telemetry, check repeated traffic           | Better measured delivery           |
| MQTT missing                | Check gateway backhaul, intentional uplink policy, broker credentials and privacy                      | Authorized broker receives event   |

### Downloads, documentation and related modules

| Resource                                                                                                                                                                                                                                                                                                                                                                                                                                        | Purpose                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [WisMesh Starter Kit overview](https://docs.rakwireless.com/product-categories/meshtastic/wismesh-starter-kit/overview/)                                                                                                                                                                                                                                                                                                                        | Official product and kit information                         |
| [WisMesh Starter Kit quick start](https://docs.rakwireless.com/product-categories/meshtastic/wismesh-starter-kit/quickstart/)                                                                                                                                                                                                                                                                                                                   | Hardware mounting, antennas, software, base board references |
| [Printable getting-started guide (PDF)](https://downloads.rakwireless.com/Meshtastic/Quick%20Start%20Guide_WisMesh%20RAK4631%20Starter%20Kit.pdf)                                                                                                                                                                                                                                                                                               | Illustrated kit inventory and optional GPS/OLED assembly     |
| [RAK WisMesh Basic Device Setup](https://docs.rakwireless.com/product-categories/meshtastic/meshtastic-basic-device-setup/)                                                                                                                                                                                                                                                                                                                     | BLE, channels, LoRa, position, display, MQTT                 |
| [RAK4631 engineering guide](rak-rak4631-wisblock-lpwan-module-arduino.md)                                                                                                                                                                                                                                                                                                                                                                       | Core specs, pinout, schematics, power, recovery              |
| [Meshtastic firmware](https://meshtastic.org/downloads/) and [Web flasher](https://flasher.meshtastic.org/)                                                                                                                                                                                                                                                                                                                                     | Firmware, compatible targets                                 |
| [Meshtastic getting started](https://meshtastic.org/docs/getting-started/)                                                                                                                                                                                                                                                                                                                                                                      | Upstream setup and flashing                                  |
| [Web Client](https://client.meshtastic.org/) / [Python CLI](https://meshtastic.org/docs/software/python/cli/)                                                                                                                                                                                                                                                                                                                                   | PC configuration and diagnostics                             |
| [RAK19007 base](https://docs.rakwireless.com/product-categories/wisblock/rak19007/overview/) / [RAK19003](https://docs.rakwireless.com/product-categories/wisblock/rak19003/overview/) / [RAK19001](https://docs.rakwireless.com/product-categories/wisblock/rak19001/overview/)                                                                                                                                                                | Base-specific pins and power                                 |
| [2 dBi antenna](https://downloads.rakwireless.com/Accessories/Antenna/Rubber-Antenna/2701C042_Sunnyway_LoRa%20Antenna_SWE047-ZT_20240411.pdf) / [863–870 MHz PCB](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_863-870_MHz_\(RAKARB04\)_Datasheet.pdf) / [902–928 MHz PCB](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_902-928_MHz_\(RAKARB03\)_Datasheet.pdf) | Official antenna datasheets                                  |
| [Meshtastic firmware repository](https://github.com/meshtastic/firmware)                                                                                                                                                                                                                                                                                                                                                                        | Upstream releases and source                                 |

### Frequently asked questions

**Can I use the Arduino WisBlock Starter Kit instead?** Yes, the RAK4631 Arduino core and compatible base can be programmed for Meshtastic with the correct UF2. Verify antenna, accessory and bundle differences; the dedicated WisMesh kit is normally pre-flashed.

**Is a LoRaWAN gateway required?** No. Local Meshtastic communication uses peer LoRa radio nodes; LoRaWAN gateways and OTAA are different systems.

**Can two regions communicate?** Only configure and operate the radio in the permitted local region; all communicating nodes need compatible RF and channel settings.

**Does the kit include GPS, OLED and battery?** GNSS and display are optional in the manufacturer PDF, and battery/enclosure choice depends on the order. Check the delivered configuration.

**What range is guaranteed?** None. Test the intended terrain and installation; antenna gain, RF settings, obstructions, noise and network load affect delivery.

### Source coverage and validation

Reviewed 23 December 2026. This guide covers the manufacturer's two product-specific chapters, official printed PDF, RAK4631 Core documentation, and relevant RAK4631 BLE setup sections of the shared WisMesh guide. Official hardware figures and key app screenshots are embedded; the complete illustrated PDF remains available for all optional assembly configurations. The ESP32 Wi-Fi and RP2040-only workflows from the shared guide intentionally are not applied to the RAK4631. Firmware and app UI change over time. These procedures and examples were documentation-reviewed, not physically tested, and the exact pre-flashed OpenELAB WisMesh SKU was not verified.
