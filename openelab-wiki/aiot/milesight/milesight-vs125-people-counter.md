---
description: >-
  Technical selection, installation, commissioning and integration guide for
  Milesight VS125 AI stereo vision people counters, including VS125-LW variant
  differences.
keywords:
  - Milesight VS125
  - VS125-LW
  - stereo vision
  - people counter
  - occupancy analytics
  - PoE
  - LTE Cat 1
  - MQTT
  - HTTPS
  - BACnet/IP
  - footfall
  - dwell time
  - heat map
  - device stitching
  - privacy
  - building automation
---

# Milesight VS125 AI Stereo Vision People Counter

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS125 uses two image sensors and deep-learning-based stereo vision to measure pedestrian movement and occupancy. It is intended for indoor retail, commercial buildings and transportation facilities. Milesight specifies counting accuracy of up to 99.8%; this is a manufacturer maximum rather than a guaranteed result for every installation. Infrared illumination enables operation at zero lux. The device supports directional counting, regional occupancy, dwell time, heat maps, group counting and selected attribute recognition.

The VS125-LW is a separate wide-angle optical variant. Neither model is a LoRaWAN sensor. Select Ethernet/PoE or cellular connectivity according to the exact ordering code. Do not infer radio technology from the LW suffix.

[View vs125 product in the official datasheet (PDF page 1)](https://resource.milesight.com/milesight/iot/document/vs125-datasheet-en.pdf#page=1).

[View vs125 lw product in the official datasheet (PDF page 1)](https://resource.milesight.com/milesight/iot/document/vs125-lw-datasheet-en.pdf#page=1).

## Technical specifications and model selection

| Parameter                                  | VS125                 | VS125-LW              |
| ------------------------------------------ | --------------------- | --------------------- |
| PoE model                                  | VS125-P               | VS125-LW-P            |
| Cellular model                             | VS125-L0BEU           | VS125-LW-L0EGL        |
| Image sensors                              | Two 4 MP, 2688 × 1520 | Two 5 MP, 2592 × 1744 |
| Mounting height                            | 2.2–6 m               | 1.9–3.5 m             |
| Horizontal / vertical field of view        | 101° / 70°            | 130° / 117°           |
| Child/adult classification mounting height | 2.2–4 m               | 1.9–3.3 m             |
| PoE average / maximum consumption          | 5.9 / 11.1 W          | 6.9 / 12 W            |
| Cellular average / maximum consumption     | 5.1 / 10 W            | 6.5 / 12 W            |
| Housing                                    | 185 × 85 × 34 mm      | 185 × 85 × 34 mm      |
| PoE / cellular mass                        | 275 / 272 g           | 284.4 / 280.9 g       |
| Ingress protection                         | IP40                  | IP40                  |
| Temperature                                | −20 to 60 °C          | −20 to 60 °C          |
| Humidity                                   | 0–95%, non-condensing | 0–95%, non-condensing |

Both datasheets specify up to four directional counting lines, four regional counting areas, sixteen stitched devices, one million locally stored records and eight sets of 50,000 retransmission packets. These limits describe different functions and should not be combined into a single storage guarantee.

The PoE versions accept IEEE 802.3af or 12 V DC / 1 A. Cellular versions use 12 V DC / 1 A and LTE Cat 1 with a nano-SIM. Standard cellular bands are FDD B1/3/5/7/8/20/28; the LW cellular model additionally lists FDD B2/4/12/13/18/19/25/26/66 and TDD B34/38/39/40/41, but does not list B20 as an additional band because it is already shared. Check operator compatibility and regional approvals before ordering.

Both variants have 10/100 Mbps Ethernet, 2.4 GHz Wi-Fi for configuration, one digital input and two digital outputs. RS485 is marked under development in the supplied datasheets; do not promise a production-ready serial integration. UART is associated with the VA05 staff detection anchor; the standard VS125 documentation restricts this feature to hardware v2.x.

[View vs125 coverage dimensions in the official datasheet (PDF page 5)](https://resource.milesight.com/milesight/iot/document/vs125-datasheet-en.pdf#page=5).

[View vs125 lw coverage dimensions in the official datasheet (PDF page 5)](https://resource.milesight.com/milesight/iot/document/vs125-lw-datasheet-en.pdf#page=5).

[View coverage planning in the official user guide (PDF page 16)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=16).

## Coverage planning

| Mounting height (m) | VS125 coverage (m)      | VS125-LW coverage (m)   |
| ------------------: | ----------------------- | ----------------------- |
|                 1.9 | Outside specified range | 0.86 × 0.65             |
|                 2.0 | Outside specified range | 1.28 × 0.98             |
|                 2.2 | 1.21 × 0.70             | 2.14 × 1.63             |
|                 2.5 | 1.94 × 1.12             | 3.43 × 2.61             |
|                 3.0 | 3.16 × 1.82             | 5.57 × 4.24             |
|                 3.5 | 4.37 × 2.52             | 7.71 × 5.87             |
|                 4.0 | 5.58 × 3.22             | Outside specified range |
|                 4.5 | 6.80 × 3.92             | Outside specified range |
|                 5.0 | 8.01 × 4.62             | Outside specified range |
|                 5.5 | 9.23 × 5.32             | Outside specified range |
|                 6.0 | 10.44 × 6.02            | Outside specified range |

Use the manufacturer coverage table rather than deriving coverage from lens angle alone. The LW datasheet describes approximately 40 square metres at 3.5 m, while its tabulated dimensions multiply to approximately 45.26 square metres. Treat these as different stated coverage descriptions; validate the effective usable area with Milesight and a site test.

[View hardware overview in the official user guide (PDF page 10)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=10).

[View wiring dimensions in the official user guide (PDF page 12)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=12).

[View ceiling installation in the official user guide (PDF page 21)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=21).

[View installation check in the official user guide (PDF page 22)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=22).

## Installation and commissioning

Have a qualified installer check mounting stability, electrical compliance, cable routing and environmental conditions. IP40 is not a weatherproof rating. Avoid condensation, direct exposure to laser equipment, mechanical shocks and obstructed ventilation. Keep the lenses clean and avoid aggressive solvents.

Measure the actual mounting height and the width of the pedestrian path. Select the mounting position so that people remain visible on both sides of the intended counting line. Check the preview for obstruction, unusual tilt or a distorted view before finalising the mount. For multiple counters, plan the stitching configuration before enabling production reports.

### Initial web access

For standard VS125, connect to the device access point identified by the label (SSID format `People Counter_xxxxxx`) and browse to `192.168.1.1`. Alternatively use Ethernet. Firmware 1.0.5 and later defaults to DHCP; locate the address through the DHCP client list or Milesight VS tool. If no lease is obtained within 30 seconds, the guide specifies fallback address `192.168.5.220`. For direct static access, an example computer address is `192.168.5.61` with mask `255.255.255.0`; avoid address conflicts.

Activate the device with a password of 8–63 characters including uppercase, lowercase, digits and special characters. Configure the three security questions. Select a privacy preview mode: video, static image or no image. Monochrome and pseudo-colour are available image types. Restrict administrative access to authorised operators.

[View privacy settings in the official user guide (PDF page 28)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=28).

### Counting configuration

Configure directional lines to match the real entrance geometry and confirm direction with controlled walk-throughs. Use region counting for a defined zone rather than assuming that cumulative entrances equal current occupancy. Configure dwell time separately and test people who remain in the zone, leave and return. U-turn filtering can help suppress redundant counts from people wandering around a counting boundary. Attribute classification and staff exclusion should be validated independently of basic footfall.

For multi-device deployments, establish the physical relationship between cameras and configure stitching using the manufacturer workflow. Test movement across the joining area and ensure that the receiving system does not sum both stitched totals and individual totals for the same traffic.

[View counting line in the official user guide (PDF page 41)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=41).

[View u turn filtering in the official user guide (PDF page 44)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=44).

[View region monitoring in the official user guide (PDF page 48)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=48).

[View device stitching in the official user guide (PDF page 74)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=74).

## Network integration and data processing

The device sends JSON reports over HTTP(S) or MQTT(S). The PoE datasheet additionally lists BACnet/IP and 802.1X. Cellular connectivity is not a substitute for checking the supported application protocols and firmware features. Configure recipients, reporting strategy, time synchronisation and authentication before enabling live analytics.

Trigger reporting is intended for changes in measured data; periodic reporting supports interval-based collection. Alarm reports are a separate category. The standard guide describes MQTT API commands for cellular versions. Do not use a LoRaWAN binary decoder for these JSON messages.

[View http configuration in the official user guide (PDF page 86)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=86).

[View mqtt configuration in the official user guide (PDF page 87)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=87).

[View bacnet configuration in the official user guide (PDF page 92)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=92).

### JSON example

The following abbreviated illustrative JSON uses field names and example values from the standard VS125 guide (pages 116–121). It is not a complete device packet.

```json
{
  "device_info": {
    "device_name": "People Counter",
    "firmware_version": "V_125.1.0.5-a2",
    "hardware_version": "V1.1"
  },
  "isRetransmission": false,
  "time_info": {
    "time": "2024-05-30T20:11:32+08:00"
  }
}
```

In production, retain the original payload, associate it with the device and site, preserve the timestamp offset, and account for retransmissions. Do not interpret an absent field as zero. Validate actual firmware-specific schemas before building dashboards. Use separate metrics for directional events, regional occupancy and dwell time. Avoid storing network identifiers or preview images when they are unnecessary for the intended analytics.

## Acceptance testing and troubleshooting

| Symptom                      | Diagnostic action                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| Web interface unavailable    | Check power, Wi-Fi association, DHCP lease and fallback static address.                             |
| Incorrect counting direction | Inspect the configured line orientation and repeat controlled crossings.                            |
| Missing or duplicate counts  | Check mounting geometry, obstruction, U-turn settings and stitched-device aggregation.              |
| No reports at server         | Check recipient configuration, network routing, DNS, credentials and TLS settings.                  |
| Delayed reports              | Inspect connectivity and retransmission behaviour; preserve original event timestamps.              |
| Incorrect occupancy          | Compare region configuration with physical boundaries and independently observed occupancy.         |
| Staff exclusion fails        | Confirm hardware revision, supported recognition method and VA05 compatibility.                     |
| Abnormal preview             | Check mounting, lens condition, housing deformation and occlusion; contact Milesight if persistent. |

Record firmware and hardware revisions, mounting height, configured rules, network settings and test results before acceptance. Compare manual observations with sensor results under representative traffic conditions, including groups, opposing flows and low illumination. The manufacturer accuracy figure should not replace this validation.

[View validation in the official user guide (PDF page 104)](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf#page=104).

## Privacy and operational limitations

Milesight describes privacy-oriented design and GDPR compliance. This does not automatically establish compliance for a particular deployment. The operator must assess purpose, access, retention and applicable legal requirements. The manufacturer's gender recognition statement explains that classification relies on observable visual features, not a reliable determination of biological sex or personal gender identity. Avoid treating these outputs as verified personal attributes.

### Official downloads and reference conflicts

Use the [Milesight Resource Download Center](https://www.milesight.com/iot/resources/download-center/) to obtain current revisions of the following supplied references:

* [vs125-datasheet-en.pdf](https://resource.milesight.com/milesight/iot/document/vs125-datasheet-en.pdf) — standard VS125 specifications, coverage and dimensions (pages 3–5).
* [vs125-lw-datasheet-en.pdf](https://resource.milesight.com/milesight/iot/document/vs125-lw-datasheet-en.pdf) — wide-angle variant specifications, coverage and dimensions (pages 3–5).
* [vs125-user-guide-en.pdf](https://resource.milesight.com/milesight/iot/document/vs125-user-guide-en.pdf) — standard VS125 user guide, revision 1.6 dated 19 August 2026; installation (pages 14–24), web configuration (25–115), payloads and commands (116–148).

The guide revision history explicitly removes VS125-LW coverage from version 1.5 onward. Use the [model-specific VS125-LW user guide](https://resource.milesight.com/milesight/iot/document/vs125-lw-user-guide-en.pdf) before applying the standard configuration procedure to that variant. The supplied datasheets differ in optics, mounting limits, power, cellular bands and hardware compatibility; these differences must be preserved rather than merged into a single specification.

The figure references above link to the relevant pages in the manufacturer’s documents. Refer to those documents for the surrounding instructions and revision details.

[Official technical support](https://support.milesight-iot.com)

[Explore Milesight documentation](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
