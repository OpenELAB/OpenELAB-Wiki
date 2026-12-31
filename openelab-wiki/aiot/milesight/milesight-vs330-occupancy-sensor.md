---
description: >-
  Configure, install and integrate the Milesight VS330 bathroom occupancy sensor
  with NFC ToolBox and LoRaWAN, including payload decoding and commissioning.
keywords:
  - Milesight VS330
  - bathroom occupancy
  - LoRaWAN
  - PIR
  - ToF
  - NFC
  - ToolBox
  - smart restroom
  - occupancy sensor
  - payload decoder
  - Class A
  - OTAA
  - smart building
  - ceiling mount
  - wall mount
---

# Milesight VS330 LoRaWAN Occupancy Sensor

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS330 is a battery-powered binary occupancy sensor designed for restroom cubicles and similar indoor spaces. It combines time-of-flight distance sensing with passive infrared motion detection. Unlike a doorway counter, it reports whether the monitored space is occupied rather than the number of people entering or leaving. The two sensing methods allow the device to address both movement and relatively stationary occupants without capturing conventional camera images. Milesight claims detection accuracy exceeding 99.5% under its stated conditions; this is not a guaranteed site acceptance result.

[Manufacturer reference: Official VS330 product overview](https://resource.milesight.com/milesight/iot/document/vs330-datasheet-en.pdf#page=1)

_Figure 1. Manufacturer datasheet, page 1: product overview._

## Specifications

| Parameter                 | Manufacturer specification                                     |
| ------------------------- | -------------------------------------------------------------- |
| Radio                     | LoRaWAN Class A, OTAA or ABP                                   |
| Regional bands            | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 |
| Transmit power            | 16 dBm at 868 MHz; 19 dBm at 470 MHz; 22 dBm at 915 MHz        |
| Sensitivity               | −137 dBm                                                       |
| ToF field of view         | 27°                                                            |
| ToF range                 | 40–3500 mm                                                     |
| ToF accuracy / resolution | ±20 mm / 1 mm                                                  |
| PIR coverage              | 80°, maximum 2.5 m                                             |
| Adjustable sensor angle   | 0°, 15°, 30°, 45°, 60°, 75°                                    |
| Batteries                 | 3 × replaceable ER18505 Li-SOCl2, 4000 mAh each                |
| Operating temperature     | −20 to 60 °C                                                   |
| Humidity                  | 0–95%, non-condensing                                          |
| Protection                | IP30                                                           |
| Dimensions                | Ø100 × 24 mm                                                   |
| Weight                    | 150 g including batteries                                      |
| Enclosure                 | White flame-retardant PC+ABS                                   |
| Mounting                  | Ceiling or wall, screws or adhesive tape                       |

The datasheet estimates 4.2 years at SF7 for EU868 and US915, 3.4 years at SF10 for EU868 and 3.3 years at SF10 for US915, under its laboratory usage assumptions (90 users within seven consecutive hours per day). Do not extrapolate these figures directly to a busy public facility. Radio conditions, traffic, reporting settings and environmental conditions influence replacement schedules.

[Manufacturer reference: Dimensions and environmental specifications](https://resource.milesight.com/milesight/iot/document/vs330-datasheet-en.pdf#page=3)

_Figure 2. Datasheet page 3: dimensions and operating limits._

## Hardware and installation planning

The supplied guide lists the sensor, two wall mounting kits, lens cleaning cloth, quick-start guide and warranty card. Check the package before installation. The device has a status indicator and power/reset button. A press exceeding three seconds toggles power; holding longer than ten seconds initiates reset. Avoid accidentally resetting an enrolled sensor when checking power.

[Manufacturer reference: Hardware and dimensions](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=5)

_Figure 3. User guide page 5: hardware and button operation._

### Ceiling installation

Choose a mounting height of 2.5–3 m. Position the sensor horizontally with its sensing section directed toward the front of the toilet, at a sensor angle of zero degrees. The guide specifies an offset of 10–20 cm between the device center and toilet center. Secure the mounting plate with appropriate fixings or the specified adhesive method and rotate the sensor into its locked position. Test door movement before finalizing placement.

[Manufacturer reference: Ceiling mounting](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=13)

_Figure 4. User guide page 13: ceiling installation geometry._

### Wall installation

Locate the sensor behind the toilet with the sensing section directed downward. Keep the unit above the raised toilet lid and adjust the sensor so that the door does not enter the monitored area. Validate with both open and closed doors. The mounting plate permits limited rotation; this is separate from the adjustable sensing angle.

[Manufacturer reference: Wall mounting](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=14)

_Figure 5. User guide page 14: wall placement and precautions._

### Environmental precautions

IP30 does not provide water ingress protection. The internal damp-resistant coating does not make the device waterproof. Avoid splashing, condensation, mirrors, glass, direct sunlight and strong infrared illumination. Remove the protective film after mounting, avoid fingerprints on the optics and clean with the supplied cloth. Do not use the sensor as a safety-critical interlock or as proof that a room is empty.

## NFC commissioning

Install Milesight ToolBox on an NFC-capable phone, enable NFC and place the phone's NFC antenna near the sensor. Read the configuration, change the initial device password (documented as 123456), then write and read back the settings. Remove thick phone cases if communication is unreliable. A dedicated Milesight NFC reader is another documented option.

[Manufacturer reference: NFC workflow](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=6)

_Figure 6. User guide page 6: NFC and test mode._

### General settings

| Setting                | Default                     | Documented range or behavior |
| ---------------------- | --------------------------- | ---------------------------- |
| Reporting interval     | 1080 minutes                | 1–1080 minutes               |
| People existing height | 12 cm                       | 10–50 cm                     |
| Test mode              | Enable during commissioning | Lasts up to 10 minutes       |

Occupancy changes trigger reports independently of the periodic interval. The height setting is a detection threshold, not a measurement of the occupant's full height. Begin with the default and adjust only after observing false positives or missed detections. Use the test indicator and calibration result to verify the installation.

[Manufacturer reference: General settings](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=10)

_Figure 7. User guide page 10: reporting, test mode and maintenance._

## LoRaWAN integration

A typical deployment consists of the sensor, a compatible gateway, a network server and an application that converts binary occupancy events into a dashboard or automation. Register the device using its unique DevEUI and the actual provisioning credentials. Match the regional band and channel plan to the gateway and server. The guide supports LoRaWAN 1.0.2 and 1.0.3 and specifies application port 85 by default. Class A is fixed.

Prefer OTAA for new installations. The supplied guide documents a change in default AppKey provisioning from Q4 2025; do not assume that older stock and newer units share the same default. Read or obtain the correct credentials and provision unique keys where supported. Never expose production keys in screenshots or public repositories.

[Manufacturer reference: LoRaWAN settings](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=7)

_Figure 8. User guide page 7: join settings._

[Manufacturer reference: Channel configuration](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=8)

_Figure 9. User guide page 8: RX2 and channel selection._

For US915, AU915 and CN470, configure the channel indexes appropriate to the network. Single-channel mode is documented for DS7610 integration. ADR permits the network to adjust data rate. Confirmed mode may retransmit once when an acknowledgement is absent; enable it only after considering airtime and battery consumption. OTAA rejoin mode uses periodic LinkCheckReq messages to detect connectivity problems.

[Manufacturer reference: Radio settings](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=9)

_Figure 10. User guide page 9: ADR, rejoin and confirmed mode._

## Payload decoding

The documented payload uses one-byte channel and type identifiers followed by field-specific data. Multi-byte numeric values use little-endian order.

| Channel/type (hex) | Meaning     | Encoding                  |
| ------------------ | ----------- | ------------------------- |
| 01 75              | Battery     | uint8, percent            |
| 02 82              | Distance    | signed int16, millimeters |
| 03 8e              | Occupancy   | 00 vacant, 01 occupied    |
| 04 8e              | Calibration | 00 failure, 01 success    |

Example from the user guide: `01756402820f00038e01` means battery 100%, distance 15 mm and occupied. The distance in this protocol example is below the specified physical ToF range; it should not be interpreted as a validated measurement.

The following original illustrative decoder handles the documented sensor and join-information fields. It stops at unknown fields rather than guessing their length. Adapt the return format to your network server.

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {}, warnings = [];
  let i = 0;
  const hex = a => a.map(x => x.toString(16).padStart(2, '0')).join('');
  while (i + 2 <= b.length) {
    const c = b[i++], t = b[i++];
    const key = hex([c,t]);
    const lengths = {'0175':1,'0282':2,'038e':1,'048e':1,
      'ff01':1,'ff09':2,'ff0a':2,'ff0b':1,'ff0f':1,'ff16':8};
    const n = lengths[key];
    if (!n || i+n > b.length) {
      warnings.push('Unknown or truncated field: '+key); break;
    }
    const v = b.slice(i,i+n); i += n;
    switch(key) {
      case '0175': data.battery_percent=v[0]; break;
      case '0282': { let x=v[0]+256*v[1]; data.distance_mm=x>=32768?x-65536:x; break; }
      case '038e': data.occupancy= v[0]===0?'vacant':v[0]===1?'occupied':'unknown'; break;
      case '048e': data.calibration= v[0]===0?'failure':v[0]===1?'success':'unknown'; break;
      default: data['info_'+key]=hex(v);
    }
  }
  return {data,warnings};
}
```

For production, consult the [official Milesight SensorDecoders repository](https://github.com/Milesight-IoT/SensorDecoders) and verify compatibility with the installed firmware. Join information can arrive separately from occupancy data; do not overwrite a valid occupancy state merely because a packet contains only metadata.

[Manufacturer reference: Join information](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=16)

_Figure 11. User guide page 16: payload framing and join metadata._

[Manufacturer reference: Sensor payload](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=17)

_Figure 12. User guide page 17: sensor data and commands._

## Downlink configuration

Send commands on the configured application port (85 by default). Class A devices receive downlinks in receive windows after uplinks; a queued command is not proof that the sensor has applied it.

| Command                | Hex example | Effect                    |
| ---------------------- | ----------- | ------------------------- |
| Reporting interval     | `ff03b004`  | 1200 seconds (20 minutes) |
| Reboot                 | `ff10ff`    | Restart                   |
| People existing height | `ff707800`  | 120 mm                    |
| Enable test mode       | `ff7101`    | Start test mode           |
| Disable test mode      | `ff7100`    | Stop test mode            |

The guide also lists `ff02` for collecting interval in seconds, but does not specify an allowed range. Do not deploy arbitrary values without confirmation. The reporting interval command uses a two-byte seconds field; its maximum representable value is 65535 seconds, while the ToolBox maximum is 64800 seconds. Keep values within documented limits.

[Manufacturer reference: Downlink examples](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=18)

_Figure 13. User guide page 18: reboot, threshold and test commands._

## Application design

For a restroom availability dashboard, maintain one record per cubicle with the device identifier, last occupancy state, last received timestamp and battery level. Distinguish unknown or stale data from vacant. The default periodic interval is 18 hours, so a short offline timeout would incorrectly mark healthy idle devices as offline. Choose the timeout with reference to the configured reporting interval and observed packet loss.

A cleaning workflow can count occupied-to-vacant transitions as an approximate usage indicator, but this is not a validated people count. Repeated packets, missed transitions and sensor misclassification can affect totals. Deduplicate network retransmissions and record state transitions only when the decoded state changes. Avoid collecting personally identifying information or associating restroom events with named individuals. Anonymous sensing does not automatically make the complete application compliant with privacy law.

## Milesight IoT Cloud

Ensure the Milesight gateway is online in the cloud platform, register the sensor serial number under the appropriate gateway and verify incoming data. The guide recommends OTAA for this integration. Create a dashboard showing occupancy, battery and communication status. Test the full path from physical occupancy change to dashboard update before relying on it.

[Manufacturer reference: Cloud management](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=15)

_Figure 14. User guide page 15: cloud enrollment._

## Maintenance and troubleshooting

| Symptom                  | Checks and corrective action                                                        |
| ------------------------ | ----------------------------------------------------------------------------------- |
| NFC read fails           | Enable NFC, locate phone antenna, remove case, reposition and retry.                |
| Device fails to join     | Check power, DevEUI, credentials, regional band, gateway coverage and channel plan. |
| Occupancy remains vacant | Verify mounting geometry, threshold, clean optics and test mode.                    |
| False occupied events    | Check door movement, reflections, sunlight, raised lid and nearby objects.          |
| Dashboard state is stale | Check network uplinks, decoder errors and periodic reporting interval.              |
| Downlink not applied     | Check port, queue status, Class A receive windows and read back configuration.      |
| Battery drains rapidly   | Review reporting interval, radio data rate, retries and battery condition.          |

Use fresh matching batteries during replacement. Follow manufacturer handling and disposal guidance for lithium primary cells; do not recharge them. Firmware upgrades are documented through Android ToolBox using an official firmware file. Do not interrupt an upgrade. Back up configuration before maintenance; templates are restricted to matching models and frequency bands. Factory reset requires rechecking provisioning and application settings.

[Manufacturer reference: Backup settings](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=11)

_Figure 15. User guide page 11: configuration templates._

[Manufacturer reference: Reset and installation](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf#page=12)

_Figure 16. User guide page 12: reset procedure._

## Commissioning checklist

1. Confirm model, regional frequency and battery condition.
2. Record device identifier and cubicle assignment securely.
3. Change the default configuration password and provision network credentials.
4. Confirm successful join and decode the first uplink.
5. Verify mounting height, sensor angle and door clearance.
6. Run test mode with an empty cubicle, seated occupant and door movement.
7. Confirm both occupied and vacant events at the application.
8. Verify calibration result, battery reading and reporting settings.
9. Test stale-state handling and document the final configuration.

## FAQ

**Does VS330 count people?** No. It reports binary occupancy and distance, not directional footfall.

**Does it require light?** The manufacturer describes operation in darkness; avoid strong interfering light sources.

**Can it be installed in a shower?** IP30 provides no water protection. Avoid exposure to water and condensation.

**Can it work with a third-party LoRaWAN network server?** Yes, provided the regional plan, credentials and payload integration are compatible.

**Why does a vacant cubicle not report continuously?** Reports occur on state changes and at the configured periodic interval.

### Official downloads and reference conflicts

* [VS330 datasheet](https://resource.milesight.com/milesight/iot/document/vs330-datasheet-en.pdf), pages 1–4.
* [VS330 user guide V1.0](https://resource.milesight.com/milesight/iot/document/vs330-user-guide-en.pdf), pages 1–18.
* [Official Milesight payload decoders](https://github.com/Milesight-IoT/SensorDecoders).

The datasheet uses both over 99% and exceeding 99.5% accuracy wording. Treat these as manufacturer claims, not a field guarantee. The guide's 15 mm payload example is outside the datasheet's nominal ToF range. The guide lists a collecting-interval command without a corresponding detailed range. Confirm these points with Milesight for deployments where they matter.

[Explore Milesight documentation](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
