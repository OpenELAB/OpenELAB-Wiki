---
description: >-
  Complete engineering and commissioning guide for the RAK10701-PLUS Field
  Tester Plus: official LoRaWAN specifications, regional variants, Field Tester
  versus LinkCheck modes, WisGateOS 2 extension set
keywords:
  - RAK10701-PLUS
  - RAK10701 Plus Field Tester
  - LoRaWAN field tester
  - Field Tester Plus
  - LoRaWAN coverage test
  - RAK10701-Plus datasheet
  - Field Test Data Processor Extension
  - LoRaWAN packet loss test
  - RSSI SNR field survey
  - WisGateOS 2 extension
  - LoRaWAN gateway survey
  - LoRaWAN site survey tool
  - RAK10701 Plus CSV export
  - LoRaWAN LinkCheck mode
  - RAK10701 Plus firmware update
  - LoRaWAN network coverage
  - GPS LoRaWAN field tester
  - RAK10701-Plus specifications
---

# RAK10701-PLUS Field Tester Plus: LoRaWAN Site Survey, Packet Loss and CSV Workflow

{% hint style="info" %}
**Exact model and product-family warning:** This guide covers the **RAK10701-PLUS Field Tester Plus**, described by RAKwireless as the **RAK10701-Plus Field Tester for LoRaWAN**. The workbook row uses “RAK10701-PLUS Field Tester Plus”. Do not substitute the older **RAK10700 GNSS LoRaWAN outdoor tracker** or the **RAK7590 Field Tester Pad**; they are separate products with different hardware, software and operating procedures. RAKwireless publishes 8xx MHz and 9xx MHz hardware versions and several regional band options, so confirm the exact frequency variant on the order and device label before procurement or field use. No independent SKU was stated in the official pages reviewed for this guide.
{% endhint %}

### What the RAK10701-Plus is — and what it is not

The RAK10701-Plus is a handheld LoRaWAN link tester for indoor and outdoor coverage surveys, gateway-placement studies, RF optimisation and acceptance reporting. It is a complete battery-powered LoRaWAN end device with a touchscreen, an external LoRa antenna, USB-C charging and configuration, BLE for WisToolBox, GPS for outdoor location and distance measurements, adjustable RF test settings, on-device labels and structured CSV export. It sends periodic uplinks and displays uplink and downlink signal quality, gateway information, packet-loss results, location data and test history.

It is **not** a spectrum analyser, a packet sniffer, a gateway, a network-server replacement or a certified calibration instrument. Its conclusions depend on the selected band, data rate, transmit power, antenna, physical mounting, gateway configuration, backhaul, network-server behaviour and whether the Field Test Data Processor Extension is installed. It measures the performance of a particular end device at a particular place and time; it does not prove that every sensor at that location will behave identically.

The most important architectural distinction is between **Field Tester Mode** and **LinkCheck Mode**. Field Tester Mode requires the Field Test Data Processor Extension on a compatible WisGateOS 2 gateway and a working MQTT integration. The extension computes uplink metrics, packet loss, distance-related information and report data, then feeds results back in a downlink. LinkCheck Mode works without the extension, but reports only basic downlink information derived from LinkCheck MAC responses. Treat a LinkCheck result as a useful connectivity check, not as a full report of the uplink path.

| Question              | Answer for the RAK10701-Plus                                                  | Planning consequence                                                          |
| --------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Primary purpose       | LoRaWAN coverage, gateway placement and link-quality validation               | Use it as an end-to-end survey tool, not as a look-only RF receiver           |
| Radio technology      | LoRaWAN 1.0.3, OTAA, Class A; regional 8xx or 9xx hardware                    | Order the correct band and antenna set for the destination country            |
| Full reporting        | Field Tester Mode with the WisGateOS 2 Field Test Data Processor Extension    | Budget time to install and validate the extension and MQTT path               |
| Basic connectivity    | LinkCheck Mode without the extension                                          | Useful for a quick link check, but not equivalent to full uplink reporting    |
| Location              | GPS outdoors; manual labels anywhere                                          | Plan label names and mapping conventions before the survey                    |
| Report output         | CSV export from the extension's Device Overview                               | Assign someone to retrieve and archive files after each session               |
| Network ecosystems    | WisGateOS 2 Built-in LNS, TTN/TTI, ChirpStack v3/v4, AWS IoT Core for LoRaWAN | Confirm the gateway, LNS and extension combination before mobilising          |
| Power                 | Internal 3200 mAh rechargeable battery, USB-C charging                        | Carry a USB power bank and allow recovery time for long sessions              |
| Firmware and identity | BLE via WisToolBox Mobile and USB via WisToolBox Desktop                      | Test the toolchain and record the installed firmware version before departure |

### Official specifications at a glance

The values below are taken from the RAKwireless overview, datasheet and quickstart pages. Where an official page lists a condition or qualification, it is retained rather than simplified into a marketing headline.

| Parameter             | Official value or supported option                                                                 | Notes for field planning                                              |
| --------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Product name          | RAK10701-Plus Field Tester for LoRaWAN                                                             | Workbook title: RAK10701-PLUS Field Tester Plus                       |
| LoRaWAN specification | LoRaWAN 1.0.3                                                                                      | Confirm interoperability and regional parameters with the chosen LNS  |
| Activation and class  | OTAA, Class A                                                                                      | Class A uplinks create receive opportunities after transmission       |
| Supported bands       | RU864, IN865, EU868, US915, AU915, KR920, AS923-1/2/3/4                                            | Hardware is offered as 8xx MHz or 9xx MHz; select the correct version |
| Host interfaces       | Touchscreen LCD, side button, USB-C, BLE                                                           | Antenna port and GPS antenna are separate RF elements                 |
| LoRa antenna          | External RP-SMA antenna; supplied set includes 2.0 dBi and 2.3 dBi antennas                        | Match the antenna and radio variant to the regional band              |
| GPS antenna           | 1575.42 MHz                                                                                        | Outdoor sky view is needed for useful positioning and distance        |
| Battery               | 3200 mAh, 3.7 V rechargeable Li-ion                                                                | USB-C charging                                                        |
| Idle current          | 120 mA with LCD on; 60 mA with LCD off                                                             | These are idle figures, not a guaranteed mission-average current      |
| Dimensions            | 100 × 75 × 38 mm                                                                                   | Check enclosure clearance and carrying case dimensions                |
| Weight                | Approximately 244 g (8.6 oz) without battery                                                       | Battery weight is additional                                          |
| Operating temperature | −10 °C to +60 °C                                                                                   | Avoid leaving the unit in a closed vehicle outside this range         |
| Storage temperature   | −40 °C minimum, +25 °C typical, +80 °C maximum                                                     | Recharge at a safe temperature after cold or hot storage              |
| Configuration tools   | WisToolBox Desktop over USB; WisToolBox Mobile over BLE                                            | BLE is also used for mobile firmware update                           |
| Reporting             | RSSI, SNR, proprietary packet loss, gateway count and identity, GPS location, labels, history, CSV | Full Field Tester Mode requires the gateway extension                 |
| Supported networks    | RAK WisGateOS 2 Built-in Network Server, TTN/TTI, ChirpStack v3/v4, AWS IoT Core for LoRaWAN       | The extension and MQTT path must match the network server             |

### Interfaces, controls and display interpretation

The physical interface is deliberately simple: an RP-SMA LoRa antenna connector, a separate GPS antenna, a USB-C port, a side button and a colour touchscreen. The optical display and button do not alter the radio configuration by themselves; settings and labels are changed through the on-screen interface, while device identity and firmware can also be managed through WisToolBox.

![RAK10701-Plus physical interface showing the touchscreen, side button, USB-C port and antenna connections](https://images.docs.rakwireless.com/wisnode/rak10701-plus/datasheet/rak10701-plus-physical-interface.png)

_RAK10701-Plus physical interface. Identify the touchscreen, side button, USB-C port, RP-SMA LoRa port and GPS antenna before connecting power or taking the unit into the field. Source: RAKwireless RAK10701-Plus datasheet._

The side button has three documented actions. Hold it for about five seconds to turn the device on or off. A short press sleeps or wakes the display. A double press forces an uplink. The last action is valuable when confirming immediate connectivity or testing whether a packet reaches the network, but forced uplinks should not be used indiscriminately because they alter the normal timing of a survey and can increase airtime.

The screen is organised into distinct groups: device status, battery level, uplink RF parameters, downlink RF parameters, gateway distance, gateway information, GPS location, label and settings or interval controls. Status may read Joining, Joined, Sending, Failed or Idle. Green text generally indicates a successful most-recent uplink and red text indicates a failure; the “Sent … ago” value helps distinguish stale readings from current measurements. Tapping a green RF metric opens a graph of the latest 15 historical values. That history is a trend aid, not a replacement for the full CSV export.

![RAK10701-Plus touchscreen showing status, battery, uplink and downlink RF metrics, gateway information, GPS location and label controls](https://images.docs.rakwireless.com/wisnode/rak10701-plus/datasheet/rak10701-plus-screen-interface.png)

_RAK10701-Plus screen interface. The layout separates uplink metrics, downlink metrics, gateway information, location, label and test controls so that a surveyor can distinguish link direction and data freshness. Source: RAKwireless RAK10701-Plus datasheet._

The **uplink** group describes the path from the tester to the gateway: RSSI, SNR and uplink packet loss. The **downlink** group describes the return path shown by the device and, in LinkCheck Mode, the LinkCheck MAC response. The gateway-distance field shows nearest and farthest gateway estimates with a minimum reported unit of 250 m, and only when GPS is available. Gateway information includes the count of gateways that received the uplink, part of the nearest gateway EUI for identification, and the time since the last successful processing refresh. GPS coordinates appear when the receiver has a usable outdoor fix; they remain empty when the signal is unavailable. The label names the test point and becomes part of the exported record. A test cycle, typically 50 packets, starts after a label is applied.

### Field Tester Mode versus LinkCheck Mode

Field Tester Mode is the full-feature architecture. The gateway runs the **Field Test Data Processor Extension**, subscribes to decoded uplinks through MQTT, computes quality metrics and publishes a result that comes back to the tester in a downlink. The reported result can include uplink and downlink RSSI and SNR, packet-loss information, distance where GPS is available, CSV export and gateway-side heatmap visualisation. This is the mode to use for formal coverage reports, before-and-after comparisons and acceptance evidence.

LinkCheck Mode is a fallback when the tester has joined an LNS but no suitable extension is installed or connected. It displays basic downlink RSSI, SNR and the number of receiving gateways based on LinkCheck MAC responses. That can still answer a narrow question—did the device join, and can the network reach it?—but it does not reproduce the extension's uplink packet-loss and reporting workflow. Do not label a LinkCheck result as a Field Tester Plus CSV survey.

| Capability                           | Field Tester Mode                               | LinkCheck Mode                                                |
| ------------------------------------ | ----------------------------------------------- | ------------------------------------------------------------- |
| Required gateway component           | Field Test Data Processor Extension             | None beyond the gateway and LNS                               |
| Required MQTT integration            | Yes, and it must be enabled and working         | No extension/MQTT dependency for the basic LinkCheck response |
| Uplink RSSI/SNR reporting            | Yes, computed through the extension             | No full extension-style uplink report                         |
| Downlink RSSI/SNR                    | Yes                                             | Yes, based on LinkCheck MAC responses                         |
| Gateway count                        | Yes                                             | Yes                                                           |
| Packet-loss and report workflow      | Yes                                             | Not the same workflow                                         |
| Gateway distance and heatmap context | Yes, where GPS and extension data are available | No                                                            |
| CSV export                           | Yes, from the extension                         | No                                                            |
| Best use                             | Formal site survey and acceptance               | Quick join/connectivity check or pre-extension validation     |

A practical commissioning check is to start in LinkCheck Mode before installing the extension. Confirm OTAA join, regional settings, antenna and basic gateway visibility. Then install and enable the extension, enable MQTT integration, verify that the extension is receiving uplinks and confirm that the tester moves to the full Field Tester experience. This separates radio problems from server-side integration problems instead of troubleshooting both at once.

### Package contents and optional components

The official quickstart package illustration lists one Field Tester Plus, two LoRa antennas, a USB cable and a hard case. The two antennas may differ by band and gain, so inspect their labels and do not assume both are interchangeable. The hard case is part of the supplied kit and should be used for transport, but it is not a waterproof operating enclosure.

![RAK10701-Plus package contents showing the tester, antennas, USB cable and hard carrying case](https://images.docs.rakwireless.com/wisgate/rak10701-plus/network-setup/packages_inclusions.png)

_RAK10701-Plus package contents. The official quickstart shows one tester, two LoRa antennas, a USB cable and a hard case. Check antenna labels, connector condition and the regional hardware variant on receipt. Source: RAKwireless RAK10701-Plus network setup page._

A Field Tester Plus Bundle is also referenced in the official material and includes a RAK7268V2 gateway pre-installed with the extension. That bundle is a separate commercial configuration; do not assume it is included with a tester-only purchase. Compatible gateway examples in the reviewed documentation include RAK7268V2, RAK7289V2 and RAK7240V2. The exact applicability of a particular gateway firmware build and extension version should be confirmed against the current RAKwireless release notes.

| Item                                             | Included with tester-only kit      | Additional consideration                            |
| ------------------------------------------------ | ---------------------------------- | --------------------------------------------------- |
| RAK10701-Plus tester                             | Yes, one                           | Confirm regional hardware and band                  |
| External LoRa antenna set                        | Yes, two antennas                  | Check band, gain and connector before mounting      |
| USB cable                                        | Yes                                | A USB power source is still required for charging   |
| Hard carrying case                               | Yes                                | Carry-on protection, not an outdoor enclosure       |
| Gateway with Field Test Data Processor Extension | No, unless buying a named bundle   | Required for full Field Tester Mode                 |
| Network-server account and credentials           | No                                 | Required for TTN/TTI, ChirpStack or AWS IoT Core    |
| Valid SIM/cellular or site Internet connectivity | No                                 | Required when the LNS is not the local Built-in LNS |
| Laptop or phone with WisToolBox                  | No                                 | Needed for identity, BLE and firmware operations    |
| GPS signal outdoors                              | Environmental, not a supplied item | Indoor surveys rely on manual labels                |

### Commissioning sequence

#### Step 1 — Record identity, variant and firmware before charging

Write down the model label, regional band, serial or device identifiers, antenna gain markings and any package accessories. Connect the supplied USB cable to a suitable USB charger and confirm that the tester charges. While connected to a computer, open WisToolBox Desktop and record the device type, firmware and LoRaWAN identity. This baseline prevents a later claim that a failure appeared only after a field update.

#### Step 2 — Fit the correct LoRa antenna and inspect the RF path

Fit an antenna whose band matches the tester hardware. Hand-tighten the RP-SMA connector without forcing it, and avoid using an adapter unless you have checked both connector gender and loss. Check the GPS antenna and its location on the top of the unit. Keep the antenna clear of metal objects, your body and the carrying case during measurement. A loose or wrong-band antenna can produce a plausible-looking but false low RSSI result.

#### Step 3 — Create or confirm the network-server registration

The docs state that the default LoRaWAN identity is pre-configured, but a device must be registered in the selected LNS before OTAA can succeed. Confirm the DevEUI, AppEUI/JoinEUI and AppKey values for the exact device and network. For a WisGateOS 2 Built-in LNS test, create the device in that local server. For TTN/TTI, ChirpStack v3/v4 or AWS IoT Core for LoRaWAN, follow the corresponding server's device registration and regional-frequency-plan procedure. Never paste production keys into a shared document or screenshot.

#### Step 4 — Set regional parameters on the tester

Use the touchscreen settings or WisToolBox to choose the band, data rate and transmit power appropriate to the network and country. TX power is displayed as a level whose lower index represents higher power; do not interpret the number as a positive dBm value. The documentation gives a default labelling/test cycle of about 50 uplinks and an adjustable transmit interval range of 6–3600 s. Confirm the choice with OK twice as prompted by the interface.

#### Step 5 — Establish a near-gateway baseline

Place the tester in clear line of sight at a short, safe distance from a known gateway and let it join. The official field-test guidance suggests starting with a high-quality link—typically around −15 to −25 dBm RSSI and 15–20 dB SNR close to the gateway—before moving away. Exact numbers depend on antenna gain, output power, distance and environment. A baseline that is already very low near the gateway points to an antenna, band, connector, power or network configuration fault rather than a coverage limit.

#### Step 6 — Install the Field Test Data Processor Extension

On a compatible WisGateOS 2 gateway, install the Field Test Data Processor Extension from the gateway's application/extension interface. For the Built-in LNS, the extension connects to the local MQTT broker using the documented local settings. For an external LNS, configure the correct MQTT topics and authentication for TTN/TTI, ChirpStack v3/v4 or AWS IoT Core. Enable MQTT integration on the gateway; RAKwireless notes that extension logs may not appear when MQTT is disabled.

| LNS                      | Documented uplink topic pattern                                         | Documented downlink topic pattern                               | Authentication note                                                                            |
| ------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| WisGateOS 2 Built-in LNS | `application/{appName}/device/{devEui}/rx`                              | `application/{appName}/device/{devEui}/tx`                      | Local broker, no authentication                                                                |
| TTN/TTI                  | `v3/{application id}@{tenant id}/devices/{device id}/up`                | `v3/{application id}@{tenant id}/devices/{device id}/down/sent` | API key used as password                                                                       |
| ChirpStack v3/v4         | `application/{applicationId}/device/{devEui}/event/up`                  | `application/{applicationId}/device/{devEui}/command/down`      | Confirm the broker credentials and topic format in the extension UI                            |
| AWS IoT Core for LoRaWAN | Destination `ProcessFieldTesterUplink` to topic `RecvFieldTesterUplink` | Rule on `SendFieldTesterDownlink`; Lambda `FieldTester`         | X.509 certificates and an AWS Lambda using `boto3` IoT Wireless `send_data_to_wireless_device` |

The extension topics are configuration-sensitive. A single character error in an application identifier, tenant identifier, device EUI or topic prefix will produce a silent absence of data rather than a radio fault. Save a screenshot of the working topic configuration, with secrets redacted, in the commissioning record.

#### Step 7 — Confirm the extension sees the tester's uplinks

After the tester has joined and the extension is enabled, watch the extension's device overview or logs. If the extension shows no messages, check MQTT enablement, broker address, credentials, topic names, gateway-to-LNS connectivity and that the tester is registered to the correct application. If the gateway log contains no extension entries, the official FAQ specifically points back to MQTT integration being disabled. Do not proceed to a full route survey while the processing path is unverified.

#### Step 8 — Define labels and survey points

For outdoor work, allow the GPS receiver time to acquire a fix and check that coordinates are present. For indoor or GPS-denied locations, decide a consistent label convention before starting, for example `B2-WEST-01` or `F3-AISLE-04`. On the tester, open the gear/settings area and the label field. The label defaults to `NULL`, and unlabelled points are **not exported**. The maximum label length is six characters, so design codes that fit that limit. An on-screen keyboard appears; entering a label starts a typical 50-packet test cycle. The device then resumes Non-Labeling Test mode after the cycle.

#### Step 9 — Run the control path and capture the export

Keep the tester still and at a representative height for the duration of a labelled test. Do not rotate the unit, cover the antenna, hold it against your body or stand directly between it and the gateway. In the extension's Device Overview, use the export control in the upper-right area to download the CSV. Store the file with the gateway configuration, firmware version, antenna type, date, operator, weather and any changes made during the session. The test record is incomplete if the CSV cannot be tied to those conditions.

#### Step 10 — Repeat the control point and close the record

Return to the control point or repeat the first labelled measurement at the end of the session. A repeat helps reveal battery droop, weather change, gateway restart, backhaul instability or a configuration change during the survey. Charge the tester, inspect the antenna connector and case, export a final copy of the data and record any failed or anomalous points that were manually excluded. Exclusions must be documented, not silently deleted.

### Non-Labeling Test, Labeling Test and exact workflow

After a successful join, the documentation says that **Non-Labeling Test** starts automatically. This is the roaming mode used while walking or moving between locations: the tester keeps sending uplinks and updating the live screen, and the pause icon can pause or resume automatic uplinks. Non-Labeling Test is useful for a route trace, but its points do not acquire the structured label workflow and are not exported as labelled test points.

**Labeling Test** is a stationary measurement. Tap the gear, select the label field, wait for the label `NULL` to blink, use the on-screen keyboard to enter a label of at most six characters and confirm. The device sends a cycle of 50 uplink packets, typically, and then automatically resumes Non-Labeling Test. A label identifies the test point, but the point is only usable in the report if the label was entered before the cycle and the export was retrieved from the extension. Changing the label resets or clears the packet-loss window and frame-number tracking described in the official FAQ; do not change labels mid-cycle unless you deliberately intend to start a new measurement.

The practical sequence is therefore: verify link, choose a point, stop moving, allow GPS or assign a manual label, enter the label, remain still for 50 uplinks, confirm the screen has completed the cycle and then move to the next point. For a long route, record a field log that maps each label to a time, place, floor, room or asset. Six characters are enough for a systematic code but not for a free-text description, so the cross-reference log is essential.

### Reading the metrics and CSV output

The extension's Device Overview exports structured data. The columns documented in the reviewed source are listed below. Exact column ordering or additional fields may change with an extension release, so verify the header row in the file actually downloaded.

| CSV field                | Meaning                                         | Survey use                                                               |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------ |
| `label`                  | Test-point label                                | Join the row to the field log and floor plan                             |
| `time`                   | Timestamp of the record                         | Check ordering and whether the 50-packet cycle completed                 |
| `rssi`                   | Received signal strength                        | Compare link strength and investigate sudden jumps                       |
| `snr`                    | Signal-to-noise ratio                           | Distinguish a strong signal in a noisy environment from a quiet link     |
| `signal_quality`         | Extension-derived quality indicator             | Use only with the extension's documented thresholds                      |
| `dr`                     | Data rate                                       | Record the data rate because sensitivity, airtime and range depend on it |
| `region`                 | Regional band                                   | Confirm the tester and server use the intended frequency plan            |
| `total receive`          | Total received count                            | Reconcile against sent packets and lost frames                           |
| `total send`             | Total sent count                                | Establishes the denominator for loss                                     |
| `packet loss rate`       | Calculated loss rate                            | Compare against the acceptance criteria and the 50-packet window         |
| `latitude`               | GPS latitude, if available                      | Plot on a map; blank indoors without a fix                               |
| `longitude`              | GPS longitude, if available                     | Plot on a map; blank indoors without a fix                               |
| `gwCount`                | Number of gateways receiving the uplink         | Detect redundancy and possible multiple-gateway effects                  |
| `num_1_gateway_eui`      | Identifier of the nearest or selected gateway   | Match a point to a gateway in the infrastructure inventory               |
| `num_1_gateway_distance` | Distance to that gateway                        | Interpret with the documented 250 m minimum unit and GPS requirement     |
| `Label Final PLR`        | Final packet-loss result for the labelled point | Use for the label-level acceptance decision                              |

![Example Field Tester Plus CSV data displayed in the field-test documentation](https://images.docs.rakwireless.com/wisnode/rak10701-plus/field-test/field-tester-csv-file.png)

_Example of the CSV data produced by the Field Tester Plus workflow. The exported record enables label-level comparison, timestamp checks and packet-loss analysis; the extension's Device Overview is the documented export point. Source: RAKwireless RAK10701-Plus field-test page._

### Packet-loss arithmetic and worked examples

The official FAQ explains that packet loss is calculated over a **sliding window of 50 packets**. The uplink frame sequence number is a two-byte field covering 1–65535, while the downlink sequence number is 12 bits and covers 1–4095. The arithmetic is based on the difference between expected and received frames in the active window. A worked example from the documentation is that if frames 2, 4 and 5 were received, the theoretical count from 2 through 5 is four frames (`5 − 2 + 1 = 4`), but only three were received, so the loss is `(4 − 3) / 4 = 25%`. The window is cleared and the frame number resets when the label is updated.

This is a proprietary, windowed measure, not a count of every packet since power-on. If 50 packets are sent at a 60-second interval, a full window spans approximately 50 minutes. At a 10-second interval it spans about 500 seconds, or 8.3 minutes. At the minimum 6-second interval it spans about 300 seconds, or 5 minutes. At a 6-second interval, a 50-packet labelling cycle takes about 5 minutes; at 60 seconds it takes about 50 minutes. These are timing illustrations, not guarantees, because join time, retries, network scheduling and any forced uplinks change the actual sequence.

| Worked calculation              | Assumption  | Result           | Interpretation                                                                                         |
| ------------------------------- | ----------- | ---------------- | ------------------------------------------------------------------------------------------------------ |
| Full 50-packet cycle at 6 s     | 50 × 6 s    | 300 s = 5 min    | Fastest documented interval is suitable for a dense walk route but may be restricted by airtime policy |
| Full 50-packet cycle at 60 s    | 50 × 60 s   | 3,000 s = 50 min | Slow point measurement; do not move during the cycle                                                   |
| Sliding-window duration at 10 s | 50 × 10 s   | 500 s ≈ 8.3 min  | Loss reflects the most recent window, not the whole day                                                |
| Uplinks per hour at 60 s        | 3,600 / 60  | 60 uplinks/h     | Useful for network-load and battery planning                                                           |
| Uplinks per hour at 6 s         | 3,600 / 6   | 600 uplinks/h    | Check regional duty cycle, LNS policy and gateway capacity                                             |
| Theoretical frames 2–5          | 5 − 2 + 1   | 4 frames         | Received 2, 4 and 5 means one missing frame                                                            |
| Loss for the example            | (4 − 3) / 4 | 25%              | Demonstrates why a short burst can look worse than a full-window average                               |

### Battery, airtime and test-session planning calculations

The datasheet gives battery capacity and idle current, not a guaranteed average current for a particular survey. The following calculations are transparent illustrations. They do not replace a bench measurement or a manufacturer's mission profile.

| Illustration                      | Formula                               | Result                                     | What it means                                                                                              |
| --------------------------------- | ------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Nominal energy                    | 3.7 V × 3.2 Ah                        | 11.84 Wh                                   | Useful for comparing with USB power-bank capacity, before conversion losses                                |
| Ideal runtime, LCD constantly on  | 3,200 mAh / 120 mA                    | 26.7 h                                     | Upper-bound-like illustration from idle LCD-on current                                                     |
| Ideal runtime, LCD constantly off | 3,200 mAh / 60 mA                     | 53.3 h                                     | Not a promise because radio transmissions and GPS add load                                                 |
| 80% usable capacity, LCD on       | 26.7 h × 0.8                          | 21.3 h                                     | Conservative planning allowance for ageing and cutoff voltage                                              |
| 80% usable capacity, LCD off      | 53.3 h × 0.8                          | 42.7 h                                     | Shows the value of display sleep during long walks                                                         |
| GPS-assisted day                  | Assume 8 h average 90 mA              | 720 mAh                                    | About 22.5% of nominal capacity, before charging losses                                                    |
| Heatmap walk at 10 s              | 600 uplinks/h × assumed 0.5 s airtime | 300 s airtime/h, before duty-cycle effects | Airtime is governed by data rate, payload and regional rules; do not treat 10 s as universally permissible |

The official FAQ also explains why two antennas are supplied: the 2.0 dBi and 2.3 dBi antennas let the surveyor simulate lower- and higher-gain end devices. The difference is small in dB terms but can change the observed margin at the edge of coverage. Record which antenna was fitted for each survey and never compare results collected with different antennas as if they were identical. The external antenna must also be kept away from the body and metallic surfaces because hand and body absorption can dominate a few tenths of a dB.

### Acceptance criteria and performance interpretation

RAKwireless provides guidance for interpreting a link at a candidate endpoint, and separate language for evaluating a set of survey points. The criteria below are the official guidance as summarised in the source material; they are not a substitute for the project's own RF acceptance plan.

| Condition at a candidate point | RSSI                 | SNR               | Packet loss      | Recommended action                                                                |
| ------------------------------ | -------------------- | ----------------- | ---------------- | --------------------------------------------------------------------------------- |
| Recommended                    | Greater than −80 dBm | Greater than 0 dB | Less than 5%     | Stable link; suitable for endpoint placement subject to application margin        |
| Conditional                    | −80 dBm to −100 dBm  | −5 dB to 0 dB     | 5%–15%           | Investigate antenna height, gateway location, interference, data rate and retries |
| Not recommended                | Less than −100 dBm   | Less than −5 dB   | Greater than 15% | Do not rely on this point without changing the RF design                          |

For a coverage review across many points, the documentation frames a good result as at least 80% of points meeting all three recommended thresholds, and a poor result as at least 30% showing the weak-link conditions. The middle band between those proportions is marginal. This point-level logic matters: a site can have many strong samples near a gateway and still be unsuitable if the intended endpoint positions repeatedly fall into the not-recommended set.

| Survey-level classification | Official-style criterion                                                                                        | Interpretation                                                                  |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Good                        | At least 80% of points meet RSSI > −80 dBm, SNR > 0 dB and loss < 5%                                            | Strong evidence that the surveyed area supports the tested device configuration |
| Marginal                    | A significant minority of points fall into weak-link conditions; the source describes the middle 10%–30% region | Needs improvement or a narrower service boundary                                |
| Poor                        | At least 30% of points show RSSI < −100 dBm, SNR < −5 dB or loss > 15%                                          | Fundamental coverage or placement problem                                       |

Packet loss is intentionally singled out because RSSI alone is not enough. A strong signal can still suffer loss from interference, gateway overload, backhaul congestion, network-server problems, duty-cycle limits or incorrect extension topics. Conversely, a weak but quiet link can deliver packets reliably at a low data rate. Use RSSI, SNR and loss together, then inspect the time series and gateway count. A large sudden rise in gateway count may mean the device is being heard by several gateways, which is useful for macro diversity but can also complicate downlink scheduling and the one-extension rule discussed below.

### Deployment scenarios

#### Urban street and campus survey

Walk a repeated route with the tester at a consistent height, using Non-Labeling Test for the trace and labelled stationary tests at building entrances, stair cores, basements and known dead spots. Keep a GPS fix outdoors and use manual labels indoors. Record the gateway EUI and nearest-gateway distance at each decision point. Compare morning and afternoon runs if traffic, foliage, people or temporary structures are expected to change the path. The Site Survey should distinguish a coverage hole from a gateway backhaul outage by checking the extension's own connectivity and the gateway log.

#### Single-building industrial site

In a factory or warehouse, metal racking, moving plant and high ceilings can create strong reflections and unpredictable nulls. Use short stationary tests at floor level, at working height and near the actual sensor mounting position. Label by zone and rack rather than by a long free-text description. Do not move the tester during a 50-packet cycle, because reflections change with position and a moving average can hide a local fade. Confirm whether the site has a WisGateOS 2 Built-in LNS; if it does, the survey can continue without Internet access, which is a major operational advantage during commissioning.

#### Remote agricultural or utility site

For a solar-powered gateway and scattered sensors, survey the full operating season where possible. Establish the near-gateway reference, then test the extreme endpoints and any planned relay or gateway relocation candidate. Note the antenna height, cable loss and gateway antenna pattern. A point that fails at the height of a fence post may pass at the intended pole height, so label and record the test height. Keep the tester and spare battery or USB power source warm in cold weather and avoid touching the antenna during the measurement.

#### Multi-gateway and redundancy verification

When several gateways cover an area, record gateway count and the nearest gateway identifier at each labelled point. This shows whether the second gateway is actually providing redundancy or whether most packets are heard by one site only. RAKwireless warns that multiple gateway extensions can produce 100% downlink loss; connect only one extension at a time when troubleshooting. The right response to redundancy is not to run duplicate processor extensions, but to ensure the LNS, downlink schedule and extension attachment are explicit and tested.

#### Indoor GPS-denied survey

Indoor testing is explicitly supported, but the device may not acquire GPS. Use labels such as floor and room codes, and never invent coordinates by copying a doorway fix into an indoor row. The CSV will show blank or stale location fields; the label and field log carry the spatial meaning. If manual labelling is used, check that each label is actually entered before the cycle and that the export contains the corresponding row. A GPS failure does not prevent LoRaWAN measurements, although distance and map-based heatmap features will be unavailable or less meaningful.

### Firmware update, AT commands and WisToolBox

Firmware can be upgraded through WisToolBox Desktop with a USB connection or WisToolBox Mobile over BLE. In Desktop, open the firmware area, select the appropriate RAK10701-Plus release and choose the upgrade action. In Mobile, open Device Info, inspect the device-firmware entry and select the upgrade action. The device reboots after an update; verify the version in Settings and repeat the basic join and extension check before returning to service. WisToolBox v1.4.5 is documented as having limited RAK10701-Plus support, so use a current tool version where possible and record the version used.

The reviewed documentation notes that RAK10701-L and RAK10701-P can be upgraded to RAK10701-Plus firmware because they share the relevant hardware platform, using the Desktop “Custom” firmware path. That conversion is one-way: downgrading back to the earlier firmware is not supported according to the source. Do not attempt the conversion on a device whose identity, band, antenna, bootloader state or intended support model is uncertain. Back up survey data and record the exact before-and-after versions.

WisToolBox can also be used for device identity. The documented AT commands are `AT+DEVEUI=` for the 64-bit/8-byte device EUI, `AT+APPEUI=` for the 8-byte application EUI and `AT+APPKEY=` for the 128-bit/16-byte application key. A practical example of the command form is `AT+DEVEUI=70B3D57ED0012345`; the value shown is illustrative and must be replaced with the key actually provisioned for your device. The command syntax, byte order and supported encoding should be confirmed in the installed WisToolBox manual for the current firmware. The defaults are said to be pre-configured, so changing them is optional and should only be done when the network-server record and the device are being updated together.

![WisToolBox connection screen for the RAK10701-Plus](https://images.docs.rakwireless.com/wisnode/rak10701-plus/firmware-update/wistoolbox-connection-rak10701.png)

_WisToolBox connection view for the RAK10701-Plus. The tool is documented for firmware upgrade and device identity work over USB or BLE; confirm firmware and regional variant before starting an upgrade. Source: RAKwireless RAK10701-Plus firmware-update page._

The on-device settings include band, data rate, TX power index, TX interval (6–3600 s), backlight (0–10), label (default `NULL`, maximum six characters) and ADR on/off. TX power is represented by an index where a lower value is higher power; it is not a direct dBm readout. Confirm changes with the interface's two-stage OK prompt. A change of band or identity invalidates the previous network registration and may require a new OTAA join; a change of interval changes airtime, duty-cycle compliance, battery consumption and the duration of a 50-packet cycle.

### Fault codes, troubleshooting and the multiple-extension trap

| Symptom                                              | Likely cause                                                                                | Fix                                                                                                                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GPS INIT FAILED`                                    | GPS receiver or antenna not initialising, poor sky view or hardware fault                   | Move outdoors with a clear sky view, inspect the GPS antenna area, power-cycle, update firmware and retest; treat a persistent code as a hardware concern |
| `TP INIT FAILED`                                     | Touch panel or display controller not initialising                                          | Power-cycle and check for moisture, impact or firmware state; record the code and escalate if persistent                                                  |
| `FLASH INIT FAILED`                                  | Flash memory initialisation failure; the FAQ notes this may relate to the RAK4631 hardware  | Power-cycle, reflash only through the documented WisToolBox procedure and escalate a persistent failure                                                   |
| `LORA INIT FAILED`                                   | LoRa radio/RAK4631 initialisation failure                                                   | Check power, firmware and antenna, repeat a controlled power-cycle and escalate if the code returns                                                       |
| `LOW VOLTAGE`                                        | Battery discharged or supply sag during transmission                                        | Charge over USB-C, use a suitable supply and allow the battery to recover before a long survey                                                            |
| No extension data in Gateway log                     | MQTT integration disabled, wrong broker/topic or credentials                                | Enable MQTT integration, verify local or cloud broker settings and re-check extension status                                                              |
| Downlink loss reported as 100%                       | Multiple gateway extensions active at the same time                                         | Connect the tester to one extension at a time and remove duplicate processing attachments                                                                 |
| Distance field empty or suspicious                   | No GPS fix, unknown gateway location or distance below the 250 m report unit                | Acquire a fix, verify gateway coordinates and interpret short distances with the documented resolution                                                    |
| CSV is missing a test point                          | Point was left unlabelled (`NULL`) or export was taken before the cycle completed           | Enter a label of no more than six characters, wait for the cycle and export again                                                                         |
| Cannot join                                          | Wrong band, wrong keys, gateway/LNS mismatch, antenna mismatch or server not accepting OTAA | Verify regional variant, server registration, antenna, gateway uplink and join logs                                                                       |
| RSSI is unexpectedly poor near the gateway           | Wrong-band antenna, loose connector, body/metal obstruction or incorrect TX power index     | Re-seat the correct antenna, move away from metal and body, verify settings and baseline                                                                  |
| Device appears asleep or does not advertise over BLE | Display sleeping, low battery or BLE not enabled in the expected state                      | Short-press to wake the display, charge over USB-C and use WisToolBox in the documented state                                                             |
| Firmware update stalls or rejects                    | Tool version, USB cable/driver, battery level, wrong release or interrupted BLE session     | Charge first, use a reliable cable, use current WisToolBox and repeat; do not interrupt a flash                                                           |

The official FAQ makes two points that are easy to miss in the field. First, the extension requires **MQTT Integration**; if MQTT is disabled, the gateway log may show no extension entries at all. Second, multiple gateway extensions can cause 100% downlink loss. When a survey suddenly reports total downlink failure after a second gateway or second extension is introduced, isolate the extension topology before blaming the radio. Also remember that distance is computed from GPS and a known gateway location, is outdoor-oriented, and uses a minimum reporting unit of 250 m; do not use it for centimetre-level ranging conclusions.

### Maintenance and inspection

Before every survey day, charge the battery, inspect the USB-C port and cable, check the RP-SMA and GPS antenna areas for damage, confirm the firmware and band, clean the screen and verify that the case closes without pinching the antenna. Carry a known-good spare USB cable and power bank. After each day, export the CSV, save the configuration record and charge the unit in a dry, ventilated place. Avoid leaving the tester in a vehicle, in direct sun or in a damp case. The operating range of −10 to +60 °C is not an invitation to leave the unit at its limit for hours.

Annually, or after a fall or water exposure, inspect the connector threads, battery swelling, button action, display response and charging behaviour. Run a near-gateway control test and compare it with the historical baseline. Review the extension and gateway firmware because a network-server or MQTT change can alter the test path without changing the tester. Retire or escalate a unit that shows repeatable `LORA INIT FAILED`, `FLASH INIT FAILED`, charging faults, unstable GPS or RF readings that cannot be reproduced with a second tester.

### Frequently asked questions

**Is RAK10701-Plus the same as the RAK10700?** No. The RAK10700 is a GNSS LoRaWAN outdoor tracker in the OpenELAB guide collection and must not be used as a substitute for the Field Tester Plus. The RAK10701-Plus is a dedicated handheld coverage tester with a touchscreen, survey modes, labels and extension-based reporting.

**Can I use the tester without a gateway extension?** Yes, in LinkCheck Mode. The device can join and show basic downlink RSSI, SNR and gateway count from LinkCheck MAC responses. Full uplink reporting, packet-loss workflow, CSV export and heatmap-style analysis need the Field Test Data Processor Extension.

**Does the tester require Internet access?** No. It can work with the WisGateOS 2 Built-in Network Server, which the documentation describes as usable without Internet. External networks such as TTN/TTI, ChirpStack and AWS IoT Core do require the relevant network path and account configuration.

**Why does the extension not appear in the gateway log?** Check that MQTT Integration is enabled. RAKwireless's FAQ states that extension logs may not be displayed when MQTT is disabled. Also verify that the extension is installed for the gateway model and firmware.

**Why is downlink loss 100%?** One documented cause is having multiple gateway extensions connected at once. Connect only one extension at a time, then recheck the downlink path. Also verify the downlink topic and MQTT credentials for an external LNS.

**Why is the distance field blank or showing 250 m?** Distance needs GPS and a known gateway location, and the reported minimum unit is 250 m. Indoor use may prevent a GPS fix. A blank field is not proof that the radio link failed.

**Why are some test points missing from the CSV?** Unlabelled points are not exported. Enter a label before the 50-packet cycle, wait for the cycle to finish and export from the extension's Device Overview. Keep a field log that maps short labels to locations.

**Which antenna should I use?** Use the antenna supplied for the regional band. The documentation mentions 2.0 dBi and 2.3 dBi antennas and explains that they let the user simulate lower- and higher-gain end devices. Record which one was used; never compare surveys that used different antennas without noting it.

**How is packet loss calculated?** It uses a sliding window of 50 packets and sequence-number accounting. The FAQ gives a worked example where receiving frames 2, 4 and 5 implies 3 of 4 frames received, or 25% loss. The window is cleared and the frame number resets on each label update.

**What are the acceptance thresholds?** The reviewed guidance treats RSSI greater than −80 dBm, SNR greater than 0 dB and packet loss below 5% as recommended. The conditional band is −80 to −100 dBm, SNR −5 to 0 dB and loss 5%–15%. Lower RSSI, lower SNR or higher loss is not recommended.

**Can I use it indoors?** Yes, but GPS may be unavailable. Manual labels are the documented method for indoor and GPS-denied areas. Indoor results are still useful for RF coverage, provided the survey height, obstructions and gateway configuration are recorded.

**Can I update an older RAK10701-L or RAK10701-P to Plus firmware?** The reviewed documentation says the shared hardware permits this through WisToolBox Desktop's custom-firmware path, but it also says the conversion cannot be reversed. Confirm the exact model, band and support position before attempting it.

### Downloads and technical documents

| Resource                            | Link                                                                                                                                              | Purpose                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| RAK10701-Plus overview              | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/overview/                                                                   | Features, system components, modes and supported networks                     |
| RAK10701-Plus datasheet             | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/datasheet/                                                                  | Physical, electrical, RF, environmental and mechanical specifications         |
| RAK10701-Plus quickstart            | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/quickstart/                                                                 | Package contents, first boot and basic operation                              |
| RAK10701-Plus installation guide    | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/installation-guide/                                                         | Hardware handling and setup guidance                                          |
| Network setup                       | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/network-setup/                                                              | Package, LNS, extension and integration preparation                           |
| Field test guide                    | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/field-test/                                                                 | Non-label and labelled test workflow, CSV and reporting                       |
| Firmware update                     | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/firmware-update/                                                            | WisToolBox Desktop and Mobile procedures                                      |
| FAQs and troubleshooting            | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/faqs-troubleshooting/                                                       | Fault codes, MQTT, multiple extensions, distance and packet-loss explanations |
| Glossary                            | https://docs.rakwireless.com/product-categories/wisgate/rak10701-plus/glossary/                                                                   | Terminology used in the product documentation                                 |
| Field Test Data Processor Extension | https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/ | Gateway-side processing, MQTT topics and report export context                |
| WisToolBox overview                 | https://docs.rakwireless.com/product-categories/software-tools/wistoolbox/overview/                                                               | Desktop and mobile tool family                                                |
| Physical interface image            | https://images.docs.rakwireless.com/wisnode/rak10701-plus/datasheet/rak10701-plus-physical-interface.png                                          | Connector and control identification                                          |
| Screen interface image              | https://images.docs.rakwireless.com/wisnode/rak10701-plus/datasheet/rak10701-plus-screen-interface.png                                            | Display zones and field interpretation                                        |

### References and validation

This guide was written from the official RAKwireless RAK10701-Plus overview, datasheet, quickstart, installation guide, network setup, field-test, firmware-update, FAQ/troubleshooting and glossary pages, together with the supplied workbook row and the image assets published with those pages. The RAK10701-Plus was not handled, configured or tested for this review. The product name and regional variants are stated explicitly because the workbook label differs from the manufacturer’s marketing name. Product limitations, the extension dependency and the one-way RAK10701-L/P-to-Plus firmware note are retained as documented caveats rather than resolved by assumption.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK10700 GNSS LoRaWAN Outdoor Tracker](rak-rak10700-lorawan-outdoor-tracker-with-solar-panel.md) · [RAK7590 Field Tester Pad](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md)
