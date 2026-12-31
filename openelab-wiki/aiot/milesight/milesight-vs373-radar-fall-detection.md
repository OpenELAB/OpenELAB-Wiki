---
description: >-
  Milesight VS373 60 GHz radar fall detection sensor installation, alarm
  configuration, LoRaWAN, MQTT, HTTP API and commissioning guide.
keywords:
  - Milesight VS373
  - radar fall detection
  - 60 GHz radar
  - mmWave
  - elderly care
  - occupancy
  - bed presence
  - breathing detection
  - LoRaWAN
  - MQTT
  - HTTP API
  - D2D
  - point cloud
  - smart healthcare
  - commissioning
---

# Milesight VS373 Radar Fall Detection Sensor

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview and limitations

The VS373 uses a 60 GHz millimeter-wave radar array to estimate human position and detect potential falls without capturing camera images. It supports local audible and visual alarms, digital output, LoRaWAN and Wi-Fi reporting. The device is an auxiliary monitoring tool, not a replacement for caregivers, emergency response arrangements or clinical monitoring. Its breathing-rate estimate is a reference measurement, not a diagnosis. A missing alarm must never be interpreted as proof of safety.

Milesight advertises a 99% fall capture rate and less than 1% false alarms under specified conditions: a single person, sufficient space, correct mounting, and absence of strongly reflective or moving interfering objects. These figures are not a guarantee for an individual room or patient. Multiple-person detection has important limitations described below.

[Manufacturer reference: VS373 overview](https://resource.milesight.com/milesight/iot/document/vs373-datasheet-en.pdf#page=1)

_Source: Milesight VS373 datasheet, page 1._

## Technical specifications

| Parameter             | Specification                                                  |
| --------------------- | -------------------------------------------------------------- |
| Radar frequency       | 60 GHz                                                         |
| Antenna array         | 24 transmitters, 22 receivers                                  |
| Radar transmit power  | Maximum 20 dBm                                                 |
| Field of view         | 70° horizontal, 140° vertical                                  |
| Installation height   | 2.3–3 m                                                        |
| Detection footprint   | 2 × 2 m to 4 × 5 m, subject to installation                    |
| LoRaWAN               | Class C, OTAA or ABP                                           |
| Regional bands        | CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1/2/3/4 |
| LoRa transmit power   | 16 dBm (868 MHz), 22 dBm (915 MHz), 19 dBm (470 MHz)           |
| Receiver sensitivity  | −137 dBm at 300 bps                                            |
| Wi-Fi                 | 2.4 GHz IEEE 802.11b/g/n, AP and client modes                  |
| Network reporting     | HTTP, MQTT                                                     |
| Digital output        | One DO, 60 V/1 A rating                                        |
| Power                 | USB Type-C, DC 5 V/3 A                                         |
| Maximum consumption   | 9.5 W                                                          |
| Operating temperature | 0–50 °C                                                        |
| Humidity              | 0–95% RH, non-condensing                                       |
| Dimensions            | 114 × 84 × 15 mm                                               |
| Weight                | 214.5 g                                                        |
| Housing               | White ABS, UL94 V1                                             |
| Ingress protection    | IP65                                                           |
| Mounting              | Ceiling                                                        |
| Local storage         | Up to 1,000 records                                            |
| Approvals listed      | CE, FCC                                                        |

[Manufacturer reference: Mechanical dimensions](https://resource.milesight.com/milesight/iot/document/vs373-datasheet-en.pdf#page=4)

_Source: datasheet, page 4._

## Hardware and power

The supplied kit includes the sensor, Type-C power adapter, ceiling mounting hardware, spring clips, silicone plugs, digital output wiring and a T-shaped spirit level. Check the actual shipment before installation. The device is mains-adapter powered rather than a battery-operated LoRaWAN sensor. Provide a supervised power supply where continuity matters. A gateway UPS alone will not keep the radar running during a sensor power outage.

[Manufacturer reference: Hardware overview](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=8)

_Source: user guide V1.1, page 8._

The DO is intended for external alarm integration. The guide describes a connected output during a confirmed alarm until release. Select which alarm types activate the output in hardware settings. Do not assume that the output supplies power to an external siren. Confirm the electrical interface and load compatibility with Milesight before connecting equipment; use a qualified installer for electrical work.

[Manufacturer reference: Digital output wiring](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=9)

_Source: user guide, page 9._

## Installation planning

Suitable applications include bedrooms, care rooms and accessible toilets where the radar has an unobstructed view of the activity area. The guide recommends bedrooms of 10–20 m² and residential toilets of 4–15 m², but the actual usable detection area depends on room geometry and obstructions. Avoid outdoor use, very narrow rooms below 2 × 2 m, large moving machinery and extensive reflective surfaces. Ceiling fans, pets, robot vacuums and mirrors can interfere with detection.

Measure the ceiling height and room boundaries before selecting a mounting location. Align the long sensor axis with the long room axis. Place the radar centrally when possible; if an offset is necessary, the guide recommends at least 1 m from a wall. Ensure the mounting surface is stable and level. A sloped installation can distort the configured coordinate system.

[Manufacturer reference: Installation orientation](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=13)

_Source: user guide, page 13._

### Surface mounting

Use the manufacturer's mounting template and suitable fixings for the ceiling material. The guide specifies two 6 mm holes for the supplied mounting method. Route the power and optional DO wiring without pinching it, secure the device and check both axes with the supplied spirit level. Fit the silicone plugs after installation. Do not drill until concealed services have been checked.

[Manufacturer reference: Cable routing and fixing](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=14)

_Source: user guide, page 14._

[Manufacturer reference: Leveling and plugs](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=15)

_Source: user guide, page 15._

### Cutout mounting

The alternative spring-clip method requires a ceiling opening of 76.3–80 mm. Attach the clips, route the wiring and insert the device according to the manufacturer's illustrations. Verify that the ceiling can support the assembly and that cables remain accessible for servicing.

[Manufacturer reference: Cutout mounting preparation](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=16)

_Source: user guide, page 16._

[Manufacturer reference: Cutout mounting completion](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=17)

_Source: user guide, page 17._

## Initial access and room configuration

Connect to the device access point `Fall Detection_xxxxxx` (suffix on the label), then open `192.168.1.1`. Set the initial administrator password and three recovery questions. The documented username is `admin`; the password must be 8–16 characters with at least two character categories. Use a unique password and keep management access on a restricted network.

[Manufacturer reference: Initial access](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=19)

_Source: user guide, page 19._

Under Rule → General Settings → Room, define the monitored cuboid relative to the radar center. The short axis x supports up to ±2,000 mm; the long axis y supports up to ±2,500 mm. The detection height zMax is 1,000–2,000 mm and must not exceed the installation height. Enter measured values rather than simply selecting the maximum bounds. Configure presence and absence confirmation times to suit the site and verify them against actual movement.

[Manufacturer reference: Room coordinates](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=21)

_Source: user guide, page 21._

## Alarm configuration

### Fall detection

The guide describes a sequence of suspected fall, confirmed local alarm and reported alarm. The first two stages may clear if the person stands up. The third stage is reported to the backend and requires attention. The documentation is inconsistent about whether standing alone resolves the final stage; validate the behavior on the installed firmware. Never delay helping someone in order to wait for an alarm.

| Setting                   | Default |     Range |
| ------------------------- | ------: | --------: |
| Fall confirmation time    |    50 s |   0–300 s |
| Fall delay reporting time |    40 s |   0–300 s |
| Fall alarm duration       |    30 s | 0–1,800 s |

The manufacturer recommends a confirmation time of 30–60 seconds. The first two default timers imply roughly 90 seconds before reporting after the relevant detection stages, excluding recognition and transport delays. This is an illustrative sum, not a guaranteed response time. Review the delay with the care team. AI fall filtering may reduce false alarms at the cost of missed detections; the guide recommends it only for complex environments with frequent false alarms.

[Manufacturer reference: Fall detection stages](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=24)

_Source: user guide, page 24._

[Manufacturer reference: Fall configuration](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=25)

_Source: user guide, page 25._

[Manufacturer reference: Advanced fall settings](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=26)

_Source: user guide, page 26._

### Lying, dwell, motionless and bed alarms

The lying alarm addresses a person falling within 20 seconds of initial detection and remaining on the floor for five minutes. The guide discourages using it in cluttered areas and bathrooms. Dwell alarms monitor excessive time in an area. Motionless alarms monitor sustained unchanged target coordinates. Both dwell and motionless functions require a door sub-region to infer entry and exit because static or departing targets may not be directly detected. Bed sub-regions support scheduled out-of-bed monitoring; configure bed geometry and schedule individually. The V1.1 guide supports up to six sub-regions, including custom, bed, door and ignore types. An ignore region must not cover a location where a fall should be detected.

[Manufacturer reference: Dwell configuration](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=30)

_Source: user guide, page 30._

[Manufacturer reference: Sub-region and operation reference](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=35)

_Source: user guide, page 35._

[Manufacturer reference: Detection configuration reference](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=40)

_Source: user guide, page 40._

[Manufacturer reference: Operation settings reference](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=45)

_Source: user guide, page 45._

Breathing detection estimates chest movement. A no-data or unable-to-detect state is not equivalent to zero respiration. Do not use these estimates to decide whether emergency assistance is necessary. The guide also restricts multi-person fall detection to special scenarios where other people are incapacitated; ordinary shared-room coverage should not be assumed.

## Connectivity and reporting

For LoRaWAN, select the correct regional frequency plan and register the device using OTAA or ABP as appropriate. Class C operation is consistent with continuous external power. Confirm network registration and actual uplink receipt before relying on remote reporting. Configure D2D only with compatible devices and matching regional settings. A direct D2D action is not evidence that a backend notification was delivered.

[Manufacturer reference: Communication settings reference](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=50)

_Source: user guide, page 50._

For Wi-Fi reporting, connect the device in client mode to a 2.4 GHz network. Configure HTTP or MQTT destination, credentials, and reporting interval. MQTT supports QoS 0, 1 and 2 and TLS with CA-signed or custom certificates. Use a unique client ID for every sensor. Restrict broker permissions and avoid exposing management endpoints publicly. Enable retransmission if needed; the documented storage limit is 1,000 records. Design the backend to handle duplicate and delayed events without losing the original event time.

[Manufacturer reference: Wi-Fi client configuration](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=55)

_Source: user guide, page 55._

[Manufacturer reference: MQTT and HTTP settings](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=57)

_Source: user guide, page 57._

## LoRaWAN payload examples

The V1.1 guide distinguishes legacy firmware V373.1.0.1 from newer reporting formats. The newer room status channel/type is `07 b0` with eight data bytes; legacy `03 f8` uses six. Newer respiratory status is `08 b1`, three bytes. Sub-region types use `09 b2` and occupancy bitmask uses `0a b3`. Do not interpret a legacy payload using the newer schema.

The manufacturer provides this periodic packet on page 68 (spaces added for readability):

```
07b00001e10101ac2600 08b102dc05 09b2000203ffffff 0ab30700000000
```

Room detection status is normal (0), target status is motionless (1), current usage is 66,017 seconds, and today's usage is 9,900 seconds. The respiratory status is normal (2) and rate is 15 breaths/minute. Region types are custom, door, ignore and three unset entries. The bitmask `07` marks the first three region bits occupied. An unset region should not be interpreted as a valid occupied region.

### Illustrative JavaScript decoder

This intentionally supports only the documented newer periodic fields. Unknown channels cause an error rather than silently shifting the byte offset. Alarm, historical and legacy frames need separate handlers.

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {};
  let i = 0;
  const u16 = j => b[j] + 256*b[j+1];
  const u24 = j => u16(j) + 65536*b[j+2];
  const sizes = { '7:176':8, '8:177':3, '9:178':6, '10:179':5 };
  while (i < b.length) {
    if (i+2 > b.length) return {errors:['Incomplete header']};
    const key = b[i++] + ':' + b[i++];
    const n = sizes[key];
    if (!n || i+n > b.length) return {errors:['Unsupported or truncated field '+key]};
    if (key === '7:176') data.room = {detectStatus:b[i], targetStatus:b[i+1], currentSeconds:u24(i+2), todaySeconds:u24(i+5)};
    if (key === '8:177') data.breath = {status:b[i], rate:u16(i+1)/100};
    if (key === '9:178') data.regionTypes = b.slice(i,i+6);
    if (key === '10:179') data.regionOccupied = Array.from({length:6}, (_,k)=>Boolean(b[i] & (1<<k)));
    i += n;
  }
  return {data};
}
```

The guide lists default downlink application port 85. Examples from its general settings table include `ff2f01` (LED enable), `ff3e01` (buzzer enable) and `ff10ff` (reboot). Do not issue reboot or alarm-release commands during active monitoring without an approved maintenance procedure.

## WLAN report integration

The user guide describes periodic JSON reports containing device information, room usage, breathing status and region records. Trigger reports distinguish event type from lifecycle status. Event 0 is fall, 1 motionless, 2 dwell, 3 out-of-bed, 4 occupancy, 5 vacant, 6 bradycardia, 7 tachypnea and 8 lying. Status 1 is alarm, 2 resolve, 3 ignore and 4 status report. These enumerations are not interchangeable with LoRaWAN or REST field values. The examples use inconsistent key spellings and nesting; capture real firmware messages before fixing a production schema.

## REST API integration

The supplied API specification lists firmware VS373\_1.0.1 and VS373\_1.0.2. Each API call requires Basic Authentication. Use an isolated management network, and confirm secure transport support before sending credentials. The examples below use placeholders for credentials and device address. They are based on the documented methods and response examples, not live requests.

[Manufacturer reference: API authentication reference](https://resource.milesight.com/milesight/iot/document/vs373-api-documentation-en.pdf#page=4)

_Source: VS373 API specification, page 4._

### Read room status

The documented endpoint is GET `/api/v1/system/getRoomStatus` (pages 71–73). Example request:

```bash
curl --user "$VS373_USER:$VS373_PASSWORD" \
  "$VS373_BASE_URL/api/v1/system/getRoomStatus"
```

The following is the newer response example from page 73, reformatted:

```json
{"message":"success","code":0,"data":{"detectStatus":0,"targetStatus":0,"useTimeNow":737,"motionlessTime":0,"useTimeToday":2497,"subRegionStatus":[{"index":0,"name":"Region1","status":0,"type":2},{"index":1,"name":"Region2","status":1,"type":0}],"respiratoryStatus":{"respStatus":1,"respRate":0}}}
```

Here respiratory status 1 means no detection data, not a measured zero breathing rate. The API region status uses 0 for occupied and 1 for vacant, unlike the newer LoRaWAN bitmask. Check both HTTP status and application code before consuming data.

### Reset configuration (maintenance only)

The API specification page 5 documents POST `/api/v1/system/resetConfig`, with JSON body `{"type":0}` for simple reset or type 1 for full reset. The documented success response is `{"message":"success","code":0}`. This is a destructive maintenance action; export configuration and arrange alternate monitoring before any reset. Do not automate it as a response to a transient network error.

Other documented API groups include device time, firmware upgrade, user management, configuration import/export, Wi-Fi, LoRaWAN, D2D, WLAN reporting, alarm rules, historical records and WebSocket point-cloud/live-view functions. Consult the bundled API PDF for exact request schemas and firmware applicability. Point-cloud data may reveal sensitive occupancy information even without images; restrict access and retention.

## Commissioning and troubleshooting

[Manufacturer reference: Maintenance reference](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf#page=62)

_Source: user guide, page 62._

| Symptom                          | Investigation                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------- |
| No power or intermittent restart | Verify 5 V/3 A supply, cable resistance and connections.                                                |
| Cannot access web interface      | Confirm AP enabled, correct SSID, local IP and network isolation.                                       |
| Missed detection                 | Check room boundaries, level mounting, blind areas, interference and firmware.                          |
| False alarms                     | Check mirrors, fans, pets and floor-level moving objects; review sensitivity with manufacturer.         |
| No backend alarm                 | Verify local alarm stage, reporting delay, network registration, broker credentials and event handling. |
| Incorrect region occupancy       | Check firmware schema, region index and status encoding.                                                |
| Missing respiratory data         | Check detection conditions and status; do not interpret missing data as a medical reading.              |
| Duplicate historical messages    | Deduplicate using device identity and available event identifiers and timestamps.                       |

Before deployment, record the firmware version, room dimensions, mounting orientation, region definitions, alarm timers, network configuration and responsible response team. Verify local and remote alarm paths independently using safe manufacturer-approved simulations, not by asking vulnerable people to fall. Test power and network interruptions, recovery, alarm acknowledgment and notification escalation. Record unresolved defects and do not approve deployment until an appropriate alternate monitoring arrangement exists. Repeat checks after furniture changes, firmware updates or relocation.

## FAQ

**Does VS373 capture video?** No camera images are captured; radar-derived position and occupancy data still require privacy controls.

**Can it replace a caregiver or emergency call system?** No. It is an auxiliary detection device with environmental and algorithmic limitations.

**Can it run on batteries?** The documented supply is 5 V/3 A Type-C external power.

**Can it be wall-mounted?** The supplied documentation specifies ceiling mounting.

**Can I use MQTT and LoRaWAN?** Both are supported; verify the desired reporting configuration and firmware behavior in the actual deployment.

**Is breathing detection a medical measurement?** The manufacturer describes a reference breathing rate; do not use it for clinical decisions.

### Official downloads and reference conflicts

* [VS373 datasheet](https://resource.milesight.com/milesight/iot/document/vs373-datasheet-en.pdf), 4 pages.
* [VS373 user guide V1.1](https://resource.milesight.com/milesight/iot/document/vs373-user-guide-en.pdf), installation, configuration and reporting protocols.
* [VS373 API documentation](https://resource.milesight.com/milesight/iot/document/vs373-api-documentation-en.pdf), firmware 1.0.1 and 1.0.2.
* [Milesight official website](https://www.milesight.com/), for current revisions and manufacturer support.

The guide page 25 describes a reported fall as not automatically canceled by standing, while page 28 describes resolution by standing or manual handling. Verify the actual firmware behavior. The API table on page 72 gives region indexes 0–3, while the V1.1 guide allows six regions. The API response examples also differ between firmware generations. WLAN examples use both `ipAddress` and `ip_address`, and the fall example uses space-separated keys and different nesting. Do not silently normalize these without capturing actual device messages. The guide's periodic example gives 66,017 seconds as 18h20min16s; arithmetic gives 18h20min17s. Preserve the raw value in integrations.

Related: [Milesight documentation](./) · [VS370 radar human presence sensor](milesight-vs370-radar-human-presence.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
