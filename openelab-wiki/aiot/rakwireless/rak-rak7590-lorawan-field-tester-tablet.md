---
keywords:
  - RAK7590
  - RAK7590 Field Tester Pad
  - LoRaWAN field tester tablet
  - LoRaWAN coverage survey
  - RAK7590 datasheet
  - RAK7590 TTN ChirpStack AWS
  - RAK7590 Field Test Data Processor
  - RSSI SNR LoRaWAN packet loss
  - RAK7590 offline maps
  - RAK7590 firmware update
  - RAK7590 troubleshooting
description: >-
  RAK7590 Field Tester Pad for LoRaWAN: 7-inch coverage survey tablet, setup
  with WisGateOS, TTN, TTI, ChirpStack and AWS, RSSI/SNR, GPS heatmaps, CSV/HTML
  reports, firmware and troubleshooting.
---

# RAK7590 Field Tester Pad: LoRaWAN Coverage, GPS Maps and Reports

{% hint style="info" %}
[**RAKwireless RAK7590 Field Tester Pad for LoRaWAN**](https://store.rakwireless.com/products/field-tester-pad-lorawan-field-tester) — manufacturer model RAK7590. Exact OpenELAB store SKU not confirmed; this is the manufacturer's product listing. Confirm 8xx MHz or 9xx MHz variant against the actual regional plan. Do not confuse the tablet with the smaller RAK10701-L or Helium mapper.
{% endhint %}

### What is the RAK7590 LoRaWAN Field Tester Pad?

The RAK7590 is a purpose-built portable LoRaWAN network test instrument, based on Raspberry Pi CM4. Its 7-inch LCD lets engineers measure network performance at the intended installation site rather than infer coverage from a distance estimate. It can assess uplink and downlink behavior, show RSSI and SNR, track packet loss, attach GPS or manually assigned locations to tests, and create geographic maps and reports. An onboard 20 Ah lithium battery supports a full field shift under the manufacturer's conditions.

![RAK7590 WisGate Field Tester Pad with external LoRa antenna](https://images.docs.rakwireless.com/wisgate/rak10701-pad/rak10701-pad.png)

_Figure — RAK7590 WisGate Field Tester Pad with external LoRa antenna. Source: RAKwireless official documentation._

Use it for gateway site selection, initial proof of concept, warehouse and campus RF surveys, field acceptance, maintenance, interference diagnosis, and comparing candidate endpoint placements. It is an OTAA Class A end device, **not** a LoRaWAN gateway or spectrum analyzer. To get full uplink statistics on the pad, run RAK's Field Test Data Processor Extension on a compatible WisGateOS 2 gateway. Basic LinkCheck operation can be used without that extension.

### System architecture: uplink and downlink

![Field Tester Pad, gateway, LNS, MQTT and Field Test Data Processor system workflow](https://images.docs.rakwireless.com/wisgate/rak10701-pad/field-tester-roadmap.png)

_Figure — Field Tester Pad, gateway, LNS, MQTT and Field Test Data Processor system workflow. Source: RAKwireless official documentation._

1. The test pad transmits LoRaWAN uplinks containing information such as sequence and location.
2. Receiving gateways forward frames to the authorized LNS. The LNS processes network/session state and publishes application messages with reception metadata through MQTT.
3. The RAK extension subscribes to those messages, calculates reception metrics and creates responses for the test pad.
4. The LNS schedules responses; the gateway transmits them in the appropriate Class A receive window. The pad displays results only for packets actually received or acknowledged.
5. The gateway extension and the tablet keep different perspectives of the test. Export both sides for complete troubleshooting.

| Work mode         | Requirements                                                                                 | What the engineer sees                                                                   |
| ----------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| LinkCheck         | Joined LoRaWAN network, standard LinkCheck MAC support                                       | Basic received downlink information, RSSI/SNR and gateway count from LinkCheck responses |
| Field Tester Mode | Compatible RAK gateway, Field Test Data Processor extension, working MQTT and downlink chain | Uplink plus downlink metrics, coverage analysis and richer gateway-side information      |

This distinction is essential: a device joined to a healthy LNS may still show LinkCheck only if the extension has not been connected. A missing downlink can also hide otherwise successful uplinks in the pad's history. Do not diagnose all packet loss as poor RF.

### Full technical specifications

| Item                          | Specification                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------- |
| Platform                      | Raspberry Pi Compute Module 4                                                                       |
| Display                       | 7 inch, 1024 × 600 LCD touch interface                                                              |
| LoRaWAN                       | 1.0.3; OTAA, Class A                                                                                |
| RF variants                   | 8xx or 9xx MHz; match target region                                                                 |
| LoRa antenna                  | Supplied 2.3 dBi external antenna, SMA connector                                                    |
| GPS antenna                   | 1575.42–1602 MHz, 0.6 dBi, LNA gain 22 dB, efficiency 42%                                           |
| Wi-Fi / BLE antennas          | 2400–2500 MHz, 3.12 dBi, efficiency 79.95% each                                                     |
| Networking                    | Wi-Fi, RJ45 10/100/1000 Mbps Ethernet                                                               |
| USB 1                         | Type-A for USB devices / flash-drive export                                                         |
| USB 2                         | USB-C 5 V, ≥2 A, direct device power only                                                           |
| DC charger                    | 5 V / 3 A, for internal battery charging                                                            |
| Storage                       | Removable microSD containing firmware, not hot-swappable                                            |
| Battery                       | 20,000 mAh at 3.7 V nominal (approximately 74 Wh)                                                   |
| Rated runtime                 | More than 11 hours per full charge, manufacturer figure                                             |
| Charge time                   | About 10 h with recommended DC adapter                                                              |
| Maximum consumption           | 7.3 W, continuous RF transmission and GPS acquisition                                               |
| Standby current               | \~0.6 mA after shutdown; physical switch off for storage                                            |
| RTC                           | Auxiliary source rated up to 5 years                                                                |
| Storage temperature           | −20 to +60 °C                                                                                       |
| Operating temperature         | −20 to +40 °C                                                                                       |
| Long-term powered-off storage | Manufacturer lists up to 3 years after fully charged; monitor condition, follow storage guidance    |
| Maps/report                   | Offline maps, GPS/manual labels, scatter chart, HTML/PDF depending on firmware, uplink/downlink CSV |

Battery life depends on conditions and use. The nominal 74 Wh divided by 7.3 W is roughly 10 hours at constant maximum load ignoring conversion losses, not a contradiction of the runtime claim measured under different conditions. Do not interpret an operating temperature limit as permission to charge outside the charging adapter/battery safety instructions. No IP rating was specified in the examined datasheet, so protect from precipitation and dust.

#### Ordering by frequency plan

| Region example           | Band                               | Hardware |
| ------------------------ | ---------------------------------- | -------- |
| Russia                   | RU864                              | 8xx MHz  |
| India                    | IN865                              | 8xx MHz  |
| Europe                   | EU868                              | 8xx MHz  |
| United States and Canada | US915                              | 9xx MHz  |
| Australia                | AU915                              | 9xx MHz  |
| Korea                    | KR920                              | 9xx MHz  |
| Asian regional plans     | AS923-1, AS923-2, AS923-3, AS923-4 | 9xx MHz  |

Within a supported region use the gateway's frequency plan and legal regional settings. US915/AU915 channel grouping and AS923 version are not interchangeable. Do not assume selecting a band in the menu can change the physical radio/antenna variant.

![RAK7590 manufacturer mechanical dimension drawing](https://images.docs.rakwireless.com/wisgate/rak10701-pad/10701-pad-size.png)

_Figure — RAK7590 manufacturer mechanical dimension drawing. Source: RAKwireless official documentation._

### Hardware tour and package contents

![RAK7590 package contents: pad, antenna, adapter, USB cable, microSD reader, stand and manual](https://images.docs.rakwireless.com/wisgate/rak10701-pad/rak10701-pad-package.png)

_Figure — RAK7590 package contents: pad, antenna, adapter, USB cable, microSD reader, stand and manual. Source: RAKwireless official documentation._

Inspect kit contents before field work. The manufacturer lists the tablet, 2.3 dBi LoRa antenna, DC adapter, Type-C USB cable, SD reader, desktop stand and manual. Bring a USB flash drive for reports, test gateway and authorized LNS access separately.

![RAK7590 physical connector and switch locations](https://images.docs.rakwireless.com/wisgate/rak10701-pad/interfaces.png)

_Figure — RAK7590 physical connector and switch locations. Source: RAKwireless official documentation._

| Interface          | Function                                                               |
| ------------------ | ---------------------------------------------------------------------- |
| Power switch       | Controls battery output; does not disconnect external USB-C power      |
| Battery charge LED | Red while charging, off when not charging                              |
| Top DC input       | 5 V / 3 A charging input                                               |
| SMA                | LoRa antenna; fit before enabling transmission                         |
| ETH                | Wired Ethernet to CM4 for network access                               |
| USB 1 Type-A       | Storage/keyboard/accessories, report export                            |
| MicroSD            | Device OS and firmware; shut down and remove all power before removal  |
| USB 2 Type-C       | Direct power 5 V ≥2 A, does not charge or provide serial communication |

#### Assembly and power

Fit the correct-band antenna on the top SMA connector by hand without forcing or cross-threading. Install the stand on a level surface and insert the pad in the bracket slot; adjust for visibility. Avoid covering the LoRa and internal GPS antennas during testing.

![Installing the LoRa antenna on the tablet](https://images.docs.rakwireless.com/wisgate/rak10701-pad/rak10701-pad-antenna-install.png)

_Figure — Installing the LoRa antenna on the tablet. Source: RAKwireless official documentation._ ![Desktop stand assembly](https://images.docs.rakwireless.com/wisgate/rak10701-pad/rak10701-pad-metal-stand.png)

_Figure — Desktop stand assembly. Source: RAKwireless official documentation._

For the first use, plug the supplied 5 V/3 A charger into DC input and charge for about 10 hours with the battery switch off. Then disconnect external power as appropriate and turn on battery power. For indoor long-duration testing, use USB 2 with a stable regulated 5 V ≥2 A supply, keeping the battery switch off if desired. The USB-C power-only port does not recharge the pack. RAK's FAQ allows using USB 2 to operate the tablet while charging through the dedicated DC input with the switch off. Use approved supplies.

For storage, stop test, shut down software, switch battery power off, and disconnect direct power. A software shutdown alone may still leave standby load and cause deep discharge. If the pack is unresponsive, try the correct charger for at least 30 minutes before a single power-on attempt; do not repeatedly cycle or open a damaged battery.

#### Initial setup

On first startup read the onboarding pages and select the final start button. If the Pad cannot reach an NTP server, confirm local time zone, date and time via the RTC prompt. With NTP active manual time adjustment is disabled. Download the maps needed for the site before going offline, or skip this step if only signal charts and CSV are required.

![Onboarding workflow](https://images.docs.rakwireless.com/wisgate/rak10701-pad/onboarding-guide.png)

_Figure — Onboarding workflow. Source: RAKwireless official documentation._ ![Date, time and time-zone confirmation](https://images.docs.rakwireless.com/wisgate/rak10701-pad/time-confirm.png)

_Figure — Date, time and time-zone confirmation. Source: RAKwireless official documentation._ ![Optional offline map download prompt](https://images.docs.rakwireless.com/wisgate/rak10701-pad/download-map.png)

_Figure — Optional offline map download prompt. Source: RAKwireless official documentation._

### Dashboard and metrics

![Main display showing LoRaWAN status, metrics, charts, GPS, gateway details and test controls](https://images.docs.rakwireless.com/wisgate/rak10701-pad/labeling-test-sucessful.png)

_Figure — Main display showing LoRaWAN status, metrics, charts, GPS, gateway details and test controls. Source: RAKwireless official documentation._

| UI element          | Interpretation                                                                       |
| ------------------- | ------------------------------------------------------------------------------------ |
| Label               | NULL for unlabelled record; named label for fixed-point test                         |
| Uplink status       | Joining, join success/failure, send success/failure, idle and x/50 progress          |
| Last downlink       | Elapsed time since last downlink, color indicator for success/failure                |
| System time         | Timestamp basis for all records                                                      |
| Battery             | Remaining charge indicator                                                           |
| Line graph          | Most recent 20 packets; choose uplink/downlink RSSI, SNR and loss views              |
| GPS                 | Coordinates when valid; No GPS otherwise                                             |
| Start/End Labeling  | Begin/stop a fixed-location 50-uplink measurement                                    |
| Start/Stop Test     | Begin or stop overall testing including labeling                                     |
| Uplink stats        | Signal at receiving gateway, SNR, loss and DR; requires extension for full view      |
| Downlink stats      | Signal received at tablet, SNR, loss and DR                                          |
| Gateway information | Count, partial nearest gateway EUI, max/min distance in steps of 250 m; GPS required |
| LoRa details        | Region, ADR, transmit power and interval                                             |

RSSI is received power in dBm (less negative generally stronger). SNR is the relation of signal to noise, measured in dB; LoRa can operate at negative SNR, so a negative reading alone is not a failed link. DR is the LoRaWAN regional data-rate index, not internet throughput. Packet loss reflects missing frame sequence numbers in the recorded window. No metric alone guarantees application reliability. Compare consistent band, DR, power, antenna and position while retaining both uplink and downlink results.

### Network preparation: existing or temporary gateway

#### Existing installed RAK gateway

Confirm remotely that the gateway is powered, online and forwarding frames. Identify its LNS, RF plan and organization access. Provision the pad into the same LNS, prepare extension credentials and install the extension when authorized, preferably before the site visit. For private or isolated projects configure the built-in LNS locally and avoid a dependence on internet for testing.

#### New test site without RAK gateway

Bring a preconfigured compatible RAK gateway, stable DC/PoE power, region-matched antennas, safe temporary mounting equipment and a plan of the intended coverage. With internet available use the intended external LNS. If unavailable use the built-in LNS. Document gateway coordinates/height, antenna type, backhaul, RF configuration and test route. Do not compare sites with inconsistent gateway configurations.

First join and check a stable nearby test point, not in direct contact with the transmitting antenna. The vendor suggests illustrative close-range values of approximately −15 to −25 dBm RSSI and 15–20 dB SNR; do not use these as pass/fail requirements or overdrive the receiver. Move gradually away and confirm signal changes are plausible. Check real packet receipt in LNS, then extension and pad. Record a baseline before survey.

### Tablet LoRaWAN configuration

![RAK7590 LoRa settings and configuration screen](https://images.docs.rakwireless.com/wisgate/rak10701-pad/lora-overview.png)

_Figure — RAK7590 LoRa settings and configuration screen. Source: RAKwireless official documentation._

Open Configuration and enter or verify:

| Field             | Rule                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------- |
| DevEUI            | Unique 8-byte EUI assigned to the tablet                                                    |
| AppEUI / JoinEUI  | Matching 8-byte identifier on the LNS                                                       |
| AppKey            | Unique 16-byte OTAA root secret                                                             |
| Band              | Exact regional network plan and radio variant                                               |
| ADR               | Set per test objective; use identical fixed settings for repeat comparison when appropriate |
| Transmit Interval | Select regulatory- and network-policy-compliant interval                                    |
| Uplink DR         | Supported data rate for the actual region; ADR may override it                              |
| TX Power          | Only legally permitted power including antenna gain                                         |

Tap each editable field, use the screen keyboard, or use QR export to obtain identifiers. The QR code contains the AppKey, so treat it as a secret and do not publish screenshots. Apply and wait for confirmation; this stops an active test. Start the test again from Dashboard. Re-enter only the intended changes, and check actual configuration after reboot.

### Register on WisGateOS 2 built-in LNS (offline option)

1. Sign in to the gateway; select LoRa > Configuration > Built-in Network Server. Set the same regional band.
2. Go to LoRa > Applications > Add application. Give the application a meaningful name and optionally description. Prefer separate device keys; a unified key plus matching AppEUI/Auto Add Device is possible in a controlled test network.
3. Save. Open the application Configuration / End Devices. Select OTAA, device name, Class A, LoRaWAN 1.0.3 and the appropriate frame-counter settings.
4. Add the pad DevEUI and AppKey. Confirm device registration, then enter the matching identifiers on the tablet. Apply and start a test.
5. Verify Join Succeeded and packet activity. Initially expect LinkCheck, not full uplink metrics, if the extension is missing. Configure extension as explained below.

![WisGateOS 2 work-mode selection](https://images.docs.rakwireless.com/wisgate/rak10701-pad/lora-configuration-work-mode.png)

_Figure — WisGateOS 2 work-mode selection. Source: RAKwireless official documentation._ ![Built-in network server application registration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/new-application-fields.png)

_Figure — Built-in network server application registration. Source: RAKwireless official documentation._ ![Class A OTAA end device registration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/end-device-otaa-configuration.png)

_Figure — Class A OTAA end device registration. Source: RAKwireless official documentation._ ![Pad in basic LinkCheck mode](https://images.docs.rakwireless.com/wisgate/rak10701-pad/end-device-field-tester-added.png)

_Figure — Pad in basic LinkCheck mode. Source: RAKwireless official documentation._ ![Full Field Tester Mode after extension integration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/field-tester-mode.png)

_Figure — Full Field Tester Mode after extension integration. Source: RAKwireless official documentation._

### Register on The Things Network or The Things Industries

TTN community networks and TTI private tenant deployments use The Things Stack. Connected gateways should be registered first and forwarding to the correct cluster using the appropriate UDP or Basics Station transport. For TTN open [EU1 Console](https://eu1.cloud.thethings.network/) or your chosen regional cluster. For TTI use organization-specific endpoint, credentials and tenant.

1. Create an application, lowercase unique application ID, optional name and description.
2. Open application and choose Register end device, then manual device specifics. Set frequency plan, LoRaWAN 1.0.3 and the relevant regional parameters.
3. Obtain JoinEUI from pad Configuration; enter and confirm it. Input DevEUI and AppKey, choose device ID, register.
4. On the pad apply matching region, EUIs and key, choose permitted interval/DR and start test. Verify join and incoming uplink in Live Data.
5. In the application MQTT integration generate a minimally scoped credential for uplink reads and authorized downlink writes. Store it securely, then integrate the extension.

![Creating an application in The Things Network](https://images.docs.rakwireless.com/wisgate/rak10701-pad/the-things-network-add-application.png)

_Figure — Creating an application in The Things Network. Source: RAKwireless official documentation._ ![The Things Stack region and JoinEUI parameters](https://images.docs.rakwireless.com/wisgate/rak10701-pad/the-things-network-joineui-and-parameters.png)

_Figure — The Things Stack region and JoinEUI parameters. Source: RAKwireless official documentation._ ![TTI manual end device registration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/tti-register-end-device.png)

_Figure — TTI manual end device registration. Source: RAKwireless official documentation._ ![TTI OTAA provisioning information](https://images.docs.rakwireless.com/wisgate/rak10701-pad/tti-add-otaa-parameters.png)

_Figure — TTI OTAA provisioning information. Source: RAKwireless official documentation._

The network may throttle or limit test uplinks/downlinks, especially on community service. For long/high-load test sessions use a private network or service allowing this traffic rather than configuring an aggressive interval on public infrastructure. See official gateway-connect tutorials linked from the [RAK7590 network setup chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7590/lorawan-configuration/).

### Register on ChirpStack v3 (legacy) or v4

ChirpStack v3 and v4 have different administrative interfaces; prefer v4 for new projects. Prior to registration ensure the gateway bridge/backend forwards correctly using your chosen UDP, MQTT or Basics Station setup. Follow the gateway-specific tutorials in the [manufacturer network setup](https://docs.rakwireless.com/product-categories/wisgate/rak7590/lorawan-configuration/).

#### v3

In Device Profiles create a profile with Class A, LoRaWAN 1.0.3, regional parameters and OTAA support. Create an application, register a device with the pad's DevEUI and select that profile. Save, open Keys (OTAA) and provision the matching AppKey. Apply pad settings, start test and inspect successful join/event frames. Then connect the extension to the ChirpStack MQTT broker.

![ChirpStack v3 device profile OTAA support](https://images.docs.rakwireless.com/wisgate/rak10701-pad/46.png)

_Figure — ChirpStack v3 device profile OTAA support. Source: RAKwireless official documentation._ ![ChirpStack v3 end device parameters](https://images.docs.rakwireless.com/wisgate/rak10701-pad/51.png)

_Figure — ChirpStack v3 end device parameters. Source: RAKwireless official documentation._

#### v4

In the correct tenant create an Application. Under Device Profiles add a profile matching LoRaWAN 1.0.3, regional plan and OTAA capability; save. In the application add Device Name/Description, DevEUI, JoinEUI and profile. Submit and enter OTAA Application Key. After the pad successfully joins, check device events and gateway reception. Configure the extension for v4 explicitly rather than choosing v3 simply because both have MQTT.

![ChirpStack v4 profile matching RAK7590 specifications](https://images.docs.rakwireless.com/wisgate/rak10701-pad/chirpstack-match-device-specifications.png)

_Figure — ChirpStack v4 profile matching RAK7590 specifications. Source: RAKwireless official documentation._ ![ChirpStack v4 registration fields](https://images.docs.rakwireless.com/wisgate/rak10701-pad/chirpstack-fill-device-information.png)

_Figure — ChirpStack v4 registration fields. Source: RAKwireless official documentation._

### Register on AWS IoT Core for LoRaWAN

Use a provisioned AWS account and appropriate permissions; this may incur cloud charges. Gateway connection uses supported Basics Station LNS or CUPS methods with certificate-based configuration; follow the gateway-specific references in the [official setup chapter](https://docs.rakwireless.com/product-categories/wisgate/rak7590/lorawan-configuration/).

1. Create or verify an [AWS IoT Core for LoRaWAN destination role](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-destination-rules.html), with only the permissions necessary to publish to the intended topic.
2. In AWS IoT Console > LPWAN Devices > Profiles, create or select the correct Device Profile (LoRaWAN 1.0.3, region, Class A) and Service Profile.
3. Create a Destination, e.g., ProcessFieldTesterUplink; choose publication to the AWS IoT message broker and topic such as RecvFieldTesterUplink; select the destination role.
4. Under LPWAN Devices > Devices > Add wireless device select LoRaWAN OTAA version; input DevEUI, AppEUI/JoinEUI and AppKey; attach the two profiles and destination. Save.
5. Apply the matching pad configuration and start test. Inspect uplink delivery in AWS IoT; LinkCheck before extension integration is expected.
6. Set up secure AWS MQTT, certificates, an IoT rule and Lambda downlink path below.

![AWS device profile configuration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/aws-add-device-profile.png)

_Figure — AWS device profile configuration. Source: RAKwireless official documentation._ ![AWS IoT destination for Field Tester uplink](https://images.docs.rakwireless.com/wisgate/rak10701-pad/aws-add-destination.png)

_Figure — AWS IoT destination for Field Tester uplink. Source: RAKwireless official documentation._ ![AWS IoT Core wireless device registration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/aws-configure-lorawan-device.png)

_Figure — AWS IoT Core wireless device registration. Source: RAKwireless official documentation._

### Configure the Field Test Data Processor Extension

RAK documents this extension for compatible WisGateOS 2 firmware v2.2.x and later. Verify your gateway model and version; do not install a package for a different architecture or reconfigure a production gateway without permission. Open the [official extension manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/), locate the Field Test Data Processor, follow How to Add an Extension and download/install the matching package from that procedure. Launch the installed extension and enter Configuration, choose the LNS backend and working MQTT settings.

| Backend             | Broker / access                                                                     | Message template                                                                                                  |
| ------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Built-in            | localhost:1883; local broker authentication per gateway configuration               | application/{appName}/device/{devEui}/rx and /tx                                                                  |
| ChirpStack v3 or v4 | Actual broker host; local example 1883; authentication/TLS according to environment | application/{applicationId}/device/{devEui}/event/up and application/{applicationId}/device/{devEui}/command/down |
| TTN/TTI             | Actual cluster broker and MQTT application username / restricted API key            | Use extension's backend-specific default templates and verify actual MQTT topics in your console                  |
| AWS                 | Account's IoT Data-ATS endpoint, port 8883, TLS client certificate and key          | Uplink destination topic, downlink topic consumed by authorized IoT rule/Lambda                                   |

The RAK extension manual gives placeholders in braces for the application/device. Keep placeholders if processing the configured application's authorized devices; restrict test device if required. The TTN example in the source appears to give ChirpStack-style topics including command/up for downlink, differing from TTS's native topic convention; verify the extension's version-specific template/adapter and live broker rather than blindly writing those strings. For internet-facing connections use TLS where supported, not plaintext credentials. Configure the broker ACL to allow just the appropriate subscription and publication; avoid exposing a local MQTT broker externally. Never disable authentication on a shared/public broker to imitate a local example.

Save, check subscription and uplink flow, Device Overview heatmap and Show Data; verify a response arrives on the pad, which should now show Field Tester Mode. One extension should provide responses for a given pad at a time to avoid competing downlink routing. Before switching test gateways, disconnect the previous extension connection.

#### AWS extension: secure downlink path

1. AWS IoT > Connect > Domain configurations: copy the iot:Data-ATS domain for your account and region. In the extension select AWS IoT, specify the hostname and port 8883.
2. Create least-privilege IoT policy scoped to the exact client, receive topic and publish topic. Create and activate a certificate; attach policy, download key/cert and appropriate CA, upload the appropriate files to the extension. Secure originals.
3. Set incoming topic to the previously configured destination; verify received uplinks via the approved AWS MQTT test client without revealing secret payloads.
4. Create a Lambda function with execution role allowing iotwireless:SendDataToWirelessDevice only for the intended tester(s). Connect a narrowly scoped IoT rule for the downlink topic, granting invocation permission. Set the extension's downlink topic to that exact rule topic.
5. Example original Python handler adapting RAK's documented event fields (deviceID, data, fPort). Configure environment variable FIELD\_TESTER\_ID to the AWS wireless device ID, not DevEUI. IAM must independently restrict the device. Use actual extension output and validated payload; the snippet is not hardware-tested.

```python
import os
import base64
import boto3

wireless = boto3.client("iotwireless")
allowed_device = os.environ["FIELD_TESTER_ID"]

def lambda_handler(event, context):
    if event.get("deviceID") != allowed_device:
        raise ValueError("Unexpected wireless device")
    port = event.get("fPort")
    payload = event.get("data")
    if type(port) is not int or not 1 <= port <= 223:
        raise ValueError("Invalid application FPort")
    if not isinstance(payload, str) or not payload:
        raise ValueError("Missing payload")
    base64.b64decode(payload, validate=True)
    result = wireless.send_data_to_wireless_device(
        Id=allowed_device,
        TransmitMode=0,
        WirelessMetadata={"LoRaWAN": {"FPort": port}},
        PayloadData=payload,
    )
    return {"messageId": result.get("MessageId")}
```

This example does not generate the field-test payload, log keys or bypass access controls. Validate the exact payload encoding and limits from the extension and actual AWS region. Test on an authorized pad only, watch CloudWatch and LNS for message routing, and confirm it receives the response in the RX window. See the [extension manual AWS chapter](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/) for the detailed policy/certificate/rule screenshots.

### Field testing: survey versus fixed test point

#### Preparation and walk test (non-labeling)

Set accurate time, check map availability, note planned walk route and candidate endpoints; bring the site plan. Start Test on Dashboard and wait for join. Unlabeled tests begin periodic measurements and show green chart traces. Walk a repeatable route, observing RSSI, SNR, packet loss and gateways. Note coverage boundaries, abrupt drops and suspected sources of obstruction. Keep the tablet orientation and antenna consistent. Stop Test ends all ongoing measurements. Only labeled points appear on scatter/map summaries, while unlabeled raw measurements remain in the CSV.

![Start Test control on the dashboard](https://images.docs.rakwireless.com/wisgate/rak10701-pad/start-test.png)

_Figure — Start Test control on the dashboard. Source: RAKwireless official documentation._ ![Non-labeling walk-test chart](https://images.docs.rakwireless.com/wisgate/rak10701-pad/non-labeling-test-sucessful.png)

_Figure — Non-labeling walk-test chart. Source: RAKwireless official documentation._

#### Labeling test (stationary)

At a selected point, remain still with unobstructed radio antenna. Start the overall test if not already joined, then Start Labeling. Enter a short required label (maximum 6 characters in FAQ) and optional description (maximum 30 characters); choose a code such as B1A012, then keep additional notes externally. Optionally set Custom GPS by entering latitude/longitude or tapping a map location. Custom coordinates apply only to the current label; automatically revert to built-in GPS following test. Custom GPS does not calculate distance automatically. A label without coordinates remains visible in Signal View and may be positioned later.

![Enter a label and description](https://images.docs.rakwireless.com/wisgate/rak10701-pad/enter-labeling-info.png)

_Figure — Enter a label and description. Source: RAKwireless official documentation._ ![Manually setting coordinates for GPS-denied test point](https://images.docs.rakwireless.com/wisgate/rak10701-pad/custom-gps-enter.png)

_Figure — Manually setting coordinates for GPS-denied test point. Source: RAKwireless official documentation._

Confirm. The pad sends 50 uplink packets for the fixed point and charts them in orange. Do not rotate, walk or hold yourself between the antenna and gateway during measurements. Watch x/50 progress. End Labeling stops only the fixed test; normal testing resumes afterward. Stop Test stops both. Repeat at every location. If the test interval is ten seconds, 50 transmissions take approximately eight minutes plus join/response timing; the appropriate interval depends on regional/network policy. Never shorten blindly.

![Fixed-point labeled measurement in progress](https://images.docs.rakwireless.com/wisgate/rak10701-pad/labeling-test-sucessful.png)

_Figure — Fixed-point labeled measurement in progress. Source: RAKwireless official documentation._

#### Scenario 1: coverage planning and PoC

Define gateway location, elevation, antenna, route, points, RF configuration and acceptance criteria. Start a walk test through the whole installation region, then label fixed points near boundaries, corners, equipment, floor transitions and identified weak zones. Repeat under comparable conditions and measure different gateway placements if planning infrastructure. Generate local report and export both CSVs and gateway-side logs.

The manufacturer offers the following **heuristic**, not a LoRaWAN certification limit:

| Coverage category | Site evidence from RAK guidance                                                     | Next action                                                                       |
| ----------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Good              | ≥80% of measured points with RSSI greater than −80 dBm, SNR positive, loss below 5% | Candidate for acceptance if application-specific margin and reliability also pass |
| Marginal          | About 10–30% points show weak RSSI below −100 dBm, SNR below −5 dB or 5–15% loss    | Change antenna/placement, verify interference and retest                          |
| Poor              | ≥30% points show any of weak RSSI/SNR or loss over 15%                              | Redesign or extend gateway coverage, retest                                       |

Do not treat these overlapping heuristic bins as exact mathematical complements. Define formal project acceptance and required safety margin independently; a device with a different antenna, enclosure or TX power may perform differently.

#### Scenario 2: candidate endpoint placement

Choose two to five practical placements, e.g. shelf height, outside vs inside cabinet, or alternative wall. Use identical configuration, orientation and fixed labels; run 50-packet tests at each. Repeat at multiple times of day if interference varies. Compare loss and distribution of RSSI/SNR rather than maxima only. RAK suggests stable RSSI greater than −80 dBm, SNR above 0, loss below 5% as favorable; −80 to −100 dBm, −5 to 0 dB, 5–15% loss as conditional; worse readings/unstable trend merit relocation or coverage improvement. Confirm with the actual production end device and traffic pattern before acceptance.

#### Worked comparison (illustrative)

| Label | Mean UL RSSI | Mean UL SNR | UL loss | Interpretation              |
| ----- | ------------ | ----------- | ------- | --------------------------- |
| A01   | −74 dBm      | +8 dB       | 0%      | Favorable survey point      |
| A02   | −92 dBm      | −2 dB       | 8%      | Test alternative mounting   |
| A03   | −107 dBm     | −9 dB       | 22%     | Coverage remediation needed |

These are fictional examples, not measurements. Fifty expected packets with 46 received implies 4 missing or 8% loss; capture DL and actual sensor acceptance separately.

### Reports: on-device analysis and geolocation

Choose Report, confirm generation and set the time range containing completed labeling tests. Without labels in the selected time range, local visual reports cannot be generated. Confirm device clock and timezone first. Signal View plots mean uplink RSSI on the vertical axis and mean SNR horizontally; each dot summarizes a labeled point. Tap/hover to see values.

![Generate on-device report](https://images.docs.rakwireless.com/wisgate/rak10701-pad/generate-report.png)

_Figure — Generate on-device report. Source: RAKwireless official documentation._ ![Select test report time range](https://images.docs.rakwireless.com/wisgate/rak10701-pad/select-time.png)

_Figure — Select test report time range. Source: RAKwireless official documentation._ ![RSSI and SNR labeled-point scatter chart](https://images.docs.rakwireless.com/wisgate/rak10701-pad/signal-quality.png)

_Figure — RSSI and SNR labeled-point scatter chart. Source: RAKwireless official documentation._

Chart and map classifications are distinct from the deployment heuristics above. Source uses Strong if SNR ≥0 and RSSI ≥−95 dBm; Medium if SNR −7 to 0 or nonnegative SNR with RSSI ≥−110 after Strong is excluded; Weak for SNR below −7 or nonnegative SNR with RSSI below −110. Follow the actual report legend for edge cases.

Select Signal/Geolocation to see geographic markers. A single marker represents one labeled point; a cluster count is the number grouped at that zoom, not a gateway count. Open marker for label count, area-average RSSI/SNR and signal summary. Zoom to isolate individual points. The grouped summary changes with zoom level. Offline tiles must have been downloaded for the relevant area; missing tiles appear gray.

![Geolocation map with labeled test markers](https://images.docs.rakwireless.com/wisgate/rak10701-pad/geo-map.png)

_Figure — Geolocation map with labeled test markers. Source: RAKwireless official documentation._ ![Individual area signal summary](https://images.docs.rakwireless.com/wisgate/rak10701-pad/area-signal-summary.png)

_Figure — Individual area signal summary. Source: RAKwireless official documentation._ ![Nearby-label aggregate summary](https://images.docs.rakwireless.com/wisgate/rak10701-pad/nearby-labels-summary.png)

_Figure — Nearby-label aggregate summary. Source: RAKwireless official documentation._

#### Add or correct location and gateway marker

Use Quick Add Mode and tap desired geographic location. In Edit Label Information, open View All Labels, select the intended label and confirm coordinates. Adjust existing latitude/longitude as needed; Save and Close. This fixes missing GPS display but does not turn manually entered coordinates into measured GPS or auto-compute gateway distance.

![Editing label location in Quick Add Mode](https://images.docs.rakwireless.com/wisgate/rak10701-pad/edit-label.png)

_Figure — Editing label location in Quick Add Mode. Source: RAKwireless official documentation._ ![Assign label to manually placed coordinates](https://images.docs.rakwireless.com/wisgate/rak10701-pad/assign-gps.png)

_Figure — Assign label to manually placed coordinates. Source: RAKwireless official documentation._

To add gateway marker, tap its known position, choose Gateway, give a name/ID, choose indoor or outdoor icon and save. A map marker is a visual reference, not evidence of gateway reception.

![Adding a gateway marker and identifier](https://images.docs.rakwireless.com/wisgate/rak10701-pad/add-gateway.png)

_Figure — Adding a gateway marker and identifier. Source: RAKwireless official documentation._ ![Gateway marker on coverage map](https://images.docs.rakwireless.com/wisgate/rak10701-pad/gateway-location.png)

_Figure — Gateway marker on coverage map. Source: RAKwireless official documentation._

### Historical report generation, export and data integrity

Select Report and time range. Open Historical Report using the top-right icon; the tablet generates available files for that period. Insert a USB storage device in Type-A, tap Check USB Drive, Mount and confirm. Select desired files, download/copy, wait for completion and safely eject when prompted.

![Historical report file listing](https://images.docs.rakwireless.com/wisgate/rak10701-pad/historical-report.png)

_Figure — Historical report file listing. Source: RAKwireless official documentation._ ![Mounting a USB flash drive for report export](https://images.docs.rakwireless.com/wisgate/rak10701-pad/mount-usb-drive.png)

_Figure — Mounting a USB flash drive for report export. Source: RAKwireless official documentation._ ![Safely eject USB drive after export](https://images.docs.rakwireless.com/wisgate/rak10701-pad/eject-usb-drive.png)

_Figure — Safely eject USB drive after export. Source: RAKwireless official documentation._

| Format       | Inclusion                                                                                                   | Firmware               |
| ------------ | ----------------------------------------------------------------------------------------------------------- | ---------------------- |
| HTML         | Label summary, UL/DL results, static/interactive scatter chart and heatmap, selectable map layers and notes | v1.0.1 and later       |
| PDF          | Label summary, RSSI/SNR, loss, UL/DL stats, static scatter, optional geolocation map                        | v1.0.0 only            |
| Uplink CSV   | Recorded uplink entries (labels and NULL), parameters, gateway, location, distances, sent counts            | All supported firmware |
| Downlink CSV | Received downlinks, location, RSSI/SNR, rate, expected/received counts and notes                            | All supported firmware |

For an old v1.0.0 PDF including map, choose time range, open Geolocation view and adjust screenshot extent then return to Signal View before Open Historical Report. For current HTML, interactive charts show labels/metrics on hover; zoom map, change layers, show gateway/test markers and H3 signal areas. The exported HTML may reference map data unavailable offline depending on version. Check reports on another computer before leaving the test site.

**Critical interpretation:** The pad logs uplink results when matching downlinks arrive, so missing downlinks can create incomplete pad-side uplink records even though the gateway received those uplinks. Gateway extension Device Overview / Show Data offers a separate perspective; export its labeled data and obtain LNS/extension history for all relevant uplinks. The extension documentation specifies labeled-only CSV export; don't assume an unlabeled walk trace is fully exported there. Downlink CSV shows responses the pad received. Reconcile frame counters/time ranges, not just row counts.

#### Packet loss calculation

RAK documents a sliding window of up to 50 received sequence numbers, computing expected count = last sequence − first sequence + 1, received = number in window. For sequences 2, 4, 5, expected = 4, received = 3, loss = 25%. Each new label resets the sliding window; sequence numbers wrap. Use raw records and split at reset/wrap before calculating historic statistics. Treat a total absence of received packets as a separate outage signal, because no observed boundary exists for calculating a window from received counter numbers.

Original offline analysis example: after manually verifying the actual CSV columns and normalizing sequence number for a single test segment with no wraps, reset or duplicates, this function returns loss. Do not run it across labels or devices mixed together.

```python
def frame_loss(sequence_numbers):
    seq = sorted(set(sequence_numbers))
    if not seq:
        return None
    expected = seq[-1] - seq[0] + 1
    return {
        "received": len(seq),
        "expected_between_observed_bounds": expected,
        "loss_percent": 100 * (expected - len(seq)) / expected,
    }

print(frame_loss([2, 4, 5]))
# {'received': 3, 'expected_between_observed_bounds': 4, 'loss_percent': 25.0}
```

This is an offline example, not a replacement for the instrument's implementation and it cannot infer packets lost before the first or after the last observed sequence.

### System settings, maps and storage management

![System settings overview from Configuration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/settings-overview.png)

_Figure — System settings overview from Configuration. Source: RAKwireless official documentation._

**Time:** Configuration > Settings > Set System Time. For offline measurement choose timezone/date/time and Confirm. When NTP is available, automatic synchronization disables manual time editing. Record timezone in all exported survey reports.

![System time editor](https://images.docs.rakwireless.com/wisgate/rak10701-pad/time-sync.png)

_Figure — System time editor. Source: RAKwireless official documentation._

**Internet:** Settings > Manage Wi-Fi, choose available network, Connect, enter password, confirm. Tap the connection indicator for IP address; green can indicate both network and map-tile access. Alternatively plug RJ45 into ETH. LoRaWAN connectivity and IP map connectivity are different; a working LoRaWAN network does not imply internet access.

![Wi-Fi access-point list](https://images.docs.rakwireless.com/wisgate/rak10701-pad/wifi-list.png)

_Figure — Wi-Fi access-point list. Source: RAKwireless official documentation._

**Offline map download:** Connect via Wi-Fi or Ethernet, open Download Map, choose Download Now or Download more maps. Pan/pinch and tap to select an area, verify blue box, Clear if wrong. Download; configure map name and zoom range, create a new map or save to existing. Watch progress, confirm completion, test by disconnecting internet temporarily. Avoid excessive tile requests; obey the map provider's usage conditions and use suitable authorized offline map sources. See [OpenStreetMap tile policy](https://operations.osmfoundation.org/policies/tiles/). If download fails retry on stable connectivity; it may resume. The default map cannot be deleted, but saved tiles can be cleared. The Offline Map List allows viewing names, size, dates, renaming and deletion.

![Available offline map list before new download](https://images.docs.rakwireless.com/wisgate/rak10701-pad/download-map-status.png)

_Figure — Available offline map list before new download. Source: RAKwireless official documentation._ ![Select a finite area for offline map download](https://images.docs.rakwireless.com/wisgate/rak10701-pad/download-map-select-area.png)

_Figure — Select a finite area for offline map download. Source: RAKwireless official documentation._ ![Zoom range and named map download configuration](https://images.docs.rakwireless.com/wisgate/rak10701-pad/download-map-zoom-name.png)

_Figure — Zoom range and named map download configuration. Source: RAKwireless official documentation._ ![Offline map download completion](https://images.docs.rakwireless.com/wisgate/rak10701-pad/download-map-success1.png)

_Figure — Offline map download completion. Source: RAKwireless official documentation._ ![Stored offline maps management](https://images.docs.rakwireless.com/wisgate/rak10701-pad/offline-map-list.png)

_Figure — Stored offline maps management. Source: RAKwireless official documentation._

**Cache:** Settings > Manage Cache displays disk usage, saved test records, saved tiles and remembered networks. Export and verify logs first; category trash icons delete individual caches, Clear All Cache & Data is irreversible. Network-cache clearing disconnects Wi-Fi. Use targeted deletion; never clear test records before confirming backup.

![Cache categories and disk usage screen](https://images.docs.rakwireless.com/wisgate/rak10701-pad/manage-cache.png)

_Figure — Cache categories and disk usage screen. Source: RAKwireless official documentation._

**Reset onboarding:** Settings > Reset Onboarding, confirm, reboot. This restores the introductory steps; do not confuse with factory firmware flashing.

### Firmware update via microSD (balenaEtcher)

Use only the exact RAK7590 official [firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK7590/RAK7590_Latest_Firmware.zip) and [balenaEtcher](https://etcher.balena.io/). Verify version/release notes, required card capacity and downloaded file integrity if checksum published. Back up settings/secrets, saved maps and exported reports; image flashing overwrites the selected card. A spare matching card or full original-card backup gives a rollback route.

1. Stop testing. Shut down the OS and turn off the physical power switch; disconnect USB-C direct power and charger. Ensure completely off before removing microSD.
2. Insert card into reader on computer. Start Etcher, select Flash from file and choose the correct downloaded ZIP (do not extract unless manufacturer instructs).
3. Choose Select Target and verify card by capacity/identity; disconnect unrelated external drives first to prevent accidental overwrite.
4. Confirm selection and Flash. Wait through validation; do not remove card during writing.
5. Safely eject, reinstall into powered-off pad; power on. First boot may take time. Confirm device version, clock, map/credential settings and first successful joined uplink and extension response.
6. If boot fails, power down, check image/card selection and retry from known-good media or restore original backup. Contact manufacturer if persistent.

![balenaEtcher launch](https://images.docs.rakwireless.com/wisgate/rak10701-pad/launch-balenaetcher.png)

_Figure — balenaEtcher launch. Source: RAKwireless official documentation._ ![Selecting correct firmware ZIP](https://images.docs.rakwireless.com/wisgate/rak10701-pad/firmware-file.png)

_Figure — Selecting correct firmware ZIP. Source: RAKwireless official documentation._ ![Selecting microSD target](https://images.docs.rakwireless.com/wisgate/rak10701-pad/select-target-card.png)

_Figure — Selecting microSD target. Source: RAKwireless official documentation._ ![Writing the firmware image](https://images.docs.rakwireless.com/wisgate/rak10701-pad/flash.png)

_Figure — Writing the firmware image. Source: RAKwireless official documentation._ ![Etcher flash completion](https://images.docs.rakwireless.com/wisgate/rak10701-pad/flash-completed.png)

_Figure — Etcher flash completion. Source: RAKwireless official documentation._

The download link is the manufacturer-published latest file, not a fixed verified version. ZIP bytes were not downloaded/executed in this authoring session.

### Troubleshooting and frequently asked questions

| Symptom/question                   | Model-specific solution                                                                                                             |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Cannot join                        | Check RF variant, exact band/channel plan, gateway online, OTAA DevEUI/JoinEUI/AppKey and LNS logs. Avoid exposing QR.              |
| Joined but only LinkCheck          | Extension not installed/configured; check MQTT and selected LNS; expect full mode only with enhanced responses.                     |
| 100% DL loss despite strong signal | One active extension per pad; disconnect previous gateway extension before switching; verify downlink queue and RX timing.          |
| No extension logs                  | MQTT integration must be enabled; inspect broker path, credentials, subscribed topics, TLS; extension does not directly forward RF. |
| Low/no GPS                         | Test outdoors with open sky; for indoor tests label and set Custom GPS or later use Quick Add Mode.                                 |
| GPS custom location not retained   | Applied per-label only; set again for subsequent tests; gateway distance unavailable with custom GPS.                               |
| Label missing from map             | Verify valid coordinates and correct report period; unlabeled records only in CSV.                                                  |
| Gray tiles                         | Internet/map server inaccessible or outside stored area; download in advance with correct zoom limits.                              |
| Map download fails                 | Reconnect Wi-Fi/Ethernet, retry; reduce area and zoom range.                                                                        |
| Cannot edit time                   | NTP active; offline edit only; otherwise timezone and automatic sync.                                                               |
| Can't find IP                      | Manage Wi-Fi > tap network indicator; Ethernet also supported.                                                                      |
| Radio not detected                 | Shut down and remove direct power; switch off, wait, power on; persistent fault requires support.                                   |
| Battery low/shutdown countdown     | Use correct DC adapter promptly. Turn physical switch off for storage.                                                              |
| Tablet unresponsive after storage  | Correct DC charger for ≥30 min; if no response stop and contact support.                                                            |
| USB-C doesn't charge or enumerate  | USB 2 is direct power only; use DC charge port for pack, USB 1 for external peripherals.                                            |
| Report not generated               | Select period with completed Labeling Tests; check time settings and storage.                                                       |
| Missing PDF on new firmware        | v1.0.1+ HTML replaces PDF; use HTML and CSV.                                                                                        |
| UL count lower than gateway        | Pad records matched downlink responses; reconcile gateway/LNS logs and counters.                                                    |
| Test stops after Apply             | Configuration changes stop testing; restart from Dashboard.                                                                         |
| Need clear saved data              | Export/verify first, delete selected cache only; permanent.                                                                         |
| Need tutorial again                | Reset Onboarding in Settings and restart.                                                                                           |

### Repeatable engineering acceptance checklist

Before leaving site, verify frequency plan, firmware versions, antenna, gateway EUI/height, time, test mode, MQTT/downlink status, test settings, map coverage, full labels, expected/received counts and exported files. Preserve the actual raw CSVs with consistent timestamps, descriptions, limitations and environmental conditions. Keep a separate list of representative production endpoints tested under equivalent installations. Use both directions and repeated measurements instead of a single RSSI threshold. Report missing or unverified values explicitly. Secure test location data, API keys and wireless root keys; remove temporary provisioning after authorized test work.

### Official sources and downloads

| Official resource                                                                                                                                                                 | Coverage                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [RAK7590 overview](https://docs.rakwireless.com/product-categories/wisgate/rak7590/overview/)                                                                                     | Architecture, operating modes and applications                                        |
| [Hardware setup](https://docs.rakwireless.com/product-categories/wisgate/rak7590/installation-guide/)                                                                             | Contents, antenna, stand, power, onboarding                                           |
| [LoRaWAN network setup](https://docs.rakwireless.com/product-categories/wisgate/rak7590/lorawan-configuration/)                                                                   | Full illustrated guides for built-in/TTN/TTI/ChirpStack v3/v4/AWS and extension links |
| [Field test with pad](https://docs.rakwireless.com/product-categories/wisgate/rak7590/field-test/)                                                                                | Testing, coverage heuristics, labeled point reports, export                           |
| [System settings](https://docs.rakwireless.com/product-categories/wisgate/rak7590/system-settings/)                                                                               | Time, Wi-Fi, cache, maps and onboarding                                               |
| [Firmware update](https://docs.rakwireless.com/product-categories/wisgate/rak7590/firmware-update/)                                                                               | SD card, Etcher and verification                                                      |
| [Datasheet](https://docs.rakwireless.com/product-categories/wisgate/rak7590/datasheet/)                                                                                           | Connectors, metrics, RF/electrical/environment/mechanical                             |
| [Troubleshooting & FAQs](https://docs.rakwireless.com/product-categories/wisgate/rak7590/faq/)                                                                                    | Hardware, loss, GPS, maps, time and reports                                           |
| [WisGateOS 2 extension manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/) | Compatible extension packages and full MQTT/LNS backend procedures                    |
| [RAK7590 latest firmware ZIP](https://downloads.rakwireless.com/LoRa/RAK7590/RAK7590_Latest_Firmware.zip)                                                                         | Manufacturer direct download, verify exact release before flashing                    |
| [balenaEtcher](https://etcher.balena.io/)                                                                                                                                         | SD image writer                                                                       |
| [Manufacturer store](https://store.rakwireless.com/products/field-tester-pad-lorawan-field-tester)                                                                                | Regional hardware selection                                                           |
| [RAKwireless Forum](https://forum.rakwireless.com/)                                                                                                                               | Community support                                                                     |

### Validation and source coverage

Reviewed 24 December 2026. This guide summarizes all eight RAK7590 product documentation chapters plus the related Field Test Data Processor Extension material, with official selected figures and complete upstream figure/procedure references. Extra engineering examples and acceptance checks are illustrative. No physical tablet, RF measurement, network registration, AWS deployment, firmware flash, map export or ZIP verification was performed. Screens and firmware-dependent options may change; follow the linked manual for actual revision.

Related: [RAKwireless engineering guides](./) · [RAK7289V2 / CV2 gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 outdoor gateway](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md).
