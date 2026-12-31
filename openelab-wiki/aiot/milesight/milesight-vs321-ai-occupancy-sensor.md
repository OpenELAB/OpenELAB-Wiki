---
description: >-
  Configure and integrate the Milesight VS321 wireless AI occupancy sensor with
  LoRaWAN, desk occupancy regions, people counting, ToolBox and environmental
  monitoring.
keywords:
  - Milesight VS321
  - LoRaWAN occupancy sensor
  - AI occupancy
  - desk occupancy
  - people counting
  - wireless sensor
  - smart office
  - meeting room
  - PIR
  - ToolBox
  - LoRaWAN decoder
  - Milesight D2D
  - indoor monitoring
  - battery sensor
---

# Milesight VS321 LoRaWAN AI Occupancy Sensor

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS321 is a ceiling-mounted, battery-powered sensor for estimating the number of people in an indoor area or determining whether individual desk regions are occupied. It combines AI recognition with PIR-triggered detection and measures temperature, relative humidity and ambient light status. It sends results through LoRaWAN and can act as a Milesight D2D controller. Unlike a doorway traffic counter, its people-counting mode measures current presence rather than cumulative entries and exits. The manufacturer specifies up to 95% accuracy under optimal conditions; this is not a guarantee for every room.

[Manufacturer reference: VS321 product overview](https://resource.milesight.com/milesight/iot/document/vs321-datasheet-en.pdf#page=1)

_Source: Milesight VS321 datasheet, p. 1._

## Specifications

| Parameter               | Manufacturer specification                                     |
| ----------------------- | -------------------------------------------------------------- |
| Field of view           | 129° horizontal, 93° vertical                                  |
| Mounting height         | 2.4–4 m                                                        |
| Required illumination   | 50 lux                                                         |
| PIR angle               | 115°                                                           |
| PIR radius              | 4 m at 15°C and 3 m mounting height                            |
| Temperature measurement | −40 to 125°C, ±1°C, 0.1°C resolution                           |
| Humidity measurement    | 0–100% RH, ±2.5% RH, 0.5% RH resolution                        |
| Light report            | Bright or Dim                                                  |
| Radio                   | LoRaWAN Class A, OTAA or ABP; Milesight D2D                    |
| Bands                   | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 |
| Storage                 | 2045 records                                                   |
| Batteries               | Four replaceable ER14505 2700 mAh Li-SOCl2 cells               |
| USB-C                   | Temporary power only                                           |
| Operating environment   | 0–30°C, 0–95% RH non-condensing, IP30                          |
| Dimensions              | 100 × 100 × 26 mm                                              |
| Weight                  | 145 g without batteries                                        |

The temperature measurement range is not the permitted operating temperature. Do not deploy outdoors or in condensation-prone spaces. The datasheet estimates 11.3 years at EU868 SF7, 10.8 years at US915 SF7 and 7.5 years at SF10 under laboratory assumptions of eight working hours daily, five-minute detection and reporting intervals, and 25°C. Actual battery life depends on traffic, signal quality, detection settings and temperature. USB-C is not specified for permanent power; prolonged use can cause overheating and impair detection.

[Manufacturer reference: Mechanical drawing](https://resource.milesight.com/milesight/iot/document/vs321-datasheet-en.pdf#page=5)

_Source: datasheet, p. 5._

## Selecting a deployment

Choose people counting for a meeting room where the current headcount matters. Choose desk occupancy when each desk needs a separate occupied/vacant state. The guide recommends meeting rooms, groups of four to eight desks, study rooms and libraries. Large meeting rooms, classrooms and open offices are less preferred; retail is not recommended. For larger areas use multiple devices, taking care not to double-count overlapping coverage. A room-level dashboard should mark missing or undetectable observations as unknown rather than vacant.

| Height | Effective area | Optimal area |
| ------ | -------------- | ------------ |
| 2.4 m  | 2.6 × 5.0 m    | 1.4 × 3.0 m  |
| 2.5 m  | 2.3 × 5.2 m    | 1.6 × 3.6 m  |
| 2.8 m  | 3.1 × 6.3 m    | 2.1 × 4.6 m  |
| 3.0 m  | 4.0 × 7.2 m    | 2.3 × 5.0 m  |
| 3.5 m  | 5.0 × 9.0 m    | 3.3 × 7.4 m  |
| 4.0 m  | 6.0 × 11.0 m   | 4.6 × 8.7 m  |

At 3 m the optimal rectangle is approximately 11.5 m², whereas the effective rectangle is 28.8 m². Do not treat those two figures as equivalent. Use the optimal footprint for accuracy-sensitive regions and verify actual seating positions. The published range depends on target height.

[Manufacturer reference: Coverage reference](https://resource.milesight.com/milesight/iot/document/vs321-datasheet-en.pdf#page=4)

_Source: datasheet, p. 4._

## Hardware and power preparation

Check the sensor, bracket, screw kit, positioning sticker, adhesive, quick guide and warranty card. Guide V1.1 notes that batteries are preinstalled. Open the battery cover using the access tab, release the retention latch and remove the insulating tab before operation. Follow the polarity markings and use the specified battery model. Do not mix old and new cells or attempt to recharge primary lithium cells. Confirm device power with the multifunction button. A long press exceeding ten seconds initiates factory reset; avoid doing this accidentally during commissioning.

[Manufacturer reference: Hardware overview](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=7)

_Source: user guide V1.1, p. 7._

[Manufacturer reference: Button and LED reference](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=8)

_Source: user guide, p. 8._

[Manufacturer reference: Battery access](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=10)

_Source: user guide, p. 10._

## Ceiling installation

Locate the lens centrally above the target region and align its long axis with the long side of the area. Keep the lens facing down, avoid doors, mirrors and direct bright lights, and maintain adequate illumination. Check ceiling strength and concealed services before drilling. The guide specifies ceiling thickness greater than 3 cm. For screw mounting, use the positioning sticker, initially secure the bracket through its oval holes, check orientation using ToolBox, then secure the remaining round holes. Fit the sensor to the bracket and rotate clockwise until it locks. Check retention and remove the protective lens film.

[Manufacturer reference: Mounting orientation](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=12)

_Source: user guide, p. 12._

[Manufacturer reference: Screw mounting](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=15)

_Source: user guide, p. 15._

Adhesive mounting is suitable only for a clean, dry, smooth, stable surface. Avoid wallpaper, damp or crumbling material. Press the adhesive firmly and allow 24 hours for optimal adhesion. Where surface suitability is uncertain, use appropriate mechanical fixing instead.

[Manufacturer reference: Adhesive mounting](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=17)

_Source: user guide, p. 17._

## ToolBox commissioning

Install Milesight ToolBox on a Bluetooth-capable smartphone. Enable Bluetooth and location permissions, select Bluetooth reading mode and identify the VS321 by its serial-derived name. Change the initial password during first configuration. Synchronize device time and check the device information. The Bluetooth session expires after three minutes without interaction and only one phone can connect at a time.

[Manufacturer reference: Bluetooth setup](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=19)

_Source: user guide, p. 19._

### People counting

Select People Counting as the detection function. Define up to ten polygonal regions with up to eight vertices each. Overlap is permitted in this mode; if no region is drawn the whole view is used. Save the regions, write the configuration and refresh the status after a detection interval. Redraw the regions whenever switching detection functions. Test empty, single-person and multiple-person cases against manual observations.

[Manufacturer reference: People counting regions](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=22)

_Source: user guide, p. 22._

### Desk occupancy

Select Desk Occupancy and draw at least one and at most ten regions. Each region can contain up to eight vertices; overlap is prohibited. Assign a stable desk identifier to each region in the downstream application. Write settings and refresh after the interval completes. Verify occupied and vacant states separately for every desk. A disabled region is not a vacant desk and should not be included in the utilization denominator.

[Manufacturer reference: Desk region setup](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=25)

_Source: user guide, p. 25._

## Detection and reporting settings

Detection interval is configurable from 2 to 60 minutes. Reporting interval is 2–1440 minutes, with a default of 10 minutes; the guide requires reporting to be longer than detection. Auto mode uses PIR activity to trigger recognition and conserves energy. Always On continually acquires images for recognition and scans the area. The manufacturer's privacy claim concerns image collection; do not interpret it as meaning that no optical image processing occurs. Evaluate local privacy obligations independently.

For an office pilot, a two-minute detection interval and ten-minute reporting interval are a reasonable starting configuration, not a manufacturer performance guarantee. On-the-dot reporting aligns reports to clock boundaries; From Now On schedules them relative to the configuration time. Hibernation suspends detection and reporting during configured periods. Ensure dashboards distinguish scheduled downtime from a network failure.

[Manufacturer reference: Reporting configuration](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=28)

_Source: user guide, p. 28._

[Manufacturer reference: Detection configuration](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=29)

_Source: user guide, p. 29._

## LoRaWAN integration

Register the device with a compatible gateway and network server. Match the device region and gateway channel plan, enter the device EUI and join EUI, provision the correct application key securely, and choose OTAA where possible. The default application port is 85; supported LoRaWAN versions are 1.0.2 and 1.0.3. The guide describes a change in default application key provisioning from Q4 2025. Confirm the actual key for each device and avoid retaining predictable defaults in production. Enable ADR where appropriate. Verify a successful join and periodic uplinks before mounting permanently. Class A downlinks are received in windows following uplinks, so a queued command may not execute immediately.

[Manufacturer reference: Network configuration](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=35)

_Source: user guide, p. 35._

## Payload integration

The manufacturer uses channel/type headers followed by field-specific little-endian values. The following table summarizes periodic fields from guide pp. 45–47.

| Channel/type | Bytes | Interpretation                                             |
| ------------ | ----: | ---------------------------------------------------------- |
| 01 75        |     1 | Battery percentage                                         |
| 03 67        |     2 | Signed temperature × 0.1°C                                 |
| 04 68        |     1 | Humidity × 0.5% RH                                         |
| 05 fd        |     2 | Current people count                                       |
| 06 fe        |     4 | Enabled region mask, occupied region mask (two bytes each) |
| 07 ff        |     1 | 0 Dim, 1 Bright                                            |
| 08 f4        |     2 | First byte 02; second byte 0 normal, 1 undetectable        |
| 0a ef        |     4 | Timestamp in seconds, on-the-dot mode                      |

Example derived from the guide: `0175640367110107ff0008f4020004686a06fe03000200` represents 100% battery, 27.3°C, dim illumination, normal detection, 53% RH, two enabled desks with desk 2 occupied and desk 1 vacant.

### Illustrative JavaScript periodic decoder

This example implements only the periodic fields above. It deliberately rejects unknown fields rather than guessing their lengths. Use the official decoder for complete support, including join metadata, alarms and historical packets.

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {};
  let i = 0;
  const u16 = j => b[j] + 256*b[j+1];
  const sizes = {'0175':1,'0367':2,'0468':1,'05fd':2,'06fe':4,'07ff':1,'08f4':2,'0aef':4};
  while (i < b.length) {
    if (i+2>b.length) return {data,errors:['Truncated header']};
    const k = b.slice(i,i+2).map(x=>x.toString(16).padStart(2,'0')).join(''); i+=2;
    const n = sizes[k];
    if (!n || i+n>b.length) return {data,errors:['Unsupported or truncated field '+k]};
    switch(k) {
      case '0175': data.battery=b[i]; break;
      case '0367': {let v=u16(i); data.temperature=(v>=32768?v-65536:v)/10; break;}
      case '0468': data.humidity=b[i]/2; break;
      case '05fd': data.people=u16(i); break;
      case '06fe': {const e=u16(i), o=u16(i+2); data.desks=Array.from({length:10},(_,j)=>({region:j+1,enabled:!!(e&(1<<j)),occupied:(e&(1<<j))?!!(o&(1<<j)):null})); break;}
      case '07ff': data.light=b[i]===1?'bright':'dim'; break;
      case '08f4': data.detection=b[i+1]===0?'normal':'undetectable'; break;
      case '0aef': data.timestamp=u16(i)+65536*u16(i+2); break;
    } i+=n;
  } return {data};
}
```

Official decoder repository: [Milesight SensorDecoders](https://github.com/Milesight-IoT/SensorDecoders).

### Downlink examples

| Command                              | Hex payload  |
| ------------------------------------ | ------------ |
| Set reporting interval to 20 minutes | `ff8e001400` |
| Set detection interval to 2 minutes  | `ff020200`   |
| Enable local storage                 | `ff6801`     |
| Enable retransmission                | `ff6901`     |
| Select automatic detection           | `f96b00`     |

Send on the configured application port (85 by default). Read back the settings in ToolBox and observe subsequent reports. Do not issue reset commands during routine network testing.

## Historical data and thresholds

Enable storage, synchronize time and enable OTAA rejoin mode before relying on retransmission. ToolBox exports up to the latest 14 days of stored data as CSV. Retransmission increases uplink traffic and battery consumption; its default interval is 600 seconds. Historical messages use header `20ce` and contain a timestamp, mode and mode-specific values. Preserve observation time separately from server receipt time and deduplicate replayed records. Temperature and humidity thresholds generate alarm packets when a threshold is triggered and again after release and retriggering. Alarm headers are `8367` and `8468` respectively.

[Manufacturer reference: Threshold configuration](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=34)

_Source: user guide, p. 34._

## Milesight D2D

Configure compatible agent devices with matching RX2 settings and a unique shared D2D key. Enable the controller feature and assign a two-byte hexadecimal command to the desired status. D2D bypasses the gateway but does not bypass the detection interval: the guide explicitly states that events are processed only after the current interval completes (at least two minutes). It is therefore unsuitable for immediate safety-critical responses. Enable LoRa uplink if the corresponding alarm also needs to reach the server. Verify agent firmware support before relying on timed actions.

[Manufacturer reference: D2D configuration](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=38)

_Source: user guide, p. 38._

## Maintenance and troubleshooting

| Symptom                  | Check and corrective action                                                   |
| ------------------------ | ----------------------------------------------------------------------------- |
| No power                 | Check insulating tab, polarity and specified cells.                           |
| Bluetooth unavailable    | Check permissions, distance and whether another phone is connected.           |
| Join fails               | Check band, channel mask, EUI, key and gateway reception.                     |
| Incorrect count          | Check lens orientation, illumination, occlusion and optimal footprint.        |
| False vacant desk        | Verify region geometry and PIR sensitivity; wait for interval completion.     |
| Missing historical data  | Check storage, time synchronization, OTAA rejoin and retransmission settings. |
| Unexpected battery drain | Review Always On mode, SF, reporting frequency and retransmissions.           |
| D2D delay                | Allow the detection interval to finish and verify agent configuration.        |

Download firmware only from Milesight and use ToolBox upgrade. Do not interrupt power during upgrade. Templates can be backed up and restored across units of the same model and frequency band. Export the template as JSON and keep a deployment record; verify unique network credentials separately. Factory reset should be a last resort because configuration must be restored afterward.

[Manufacturer reference: Template backup](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=40)

_Source: user guide, p. 40._

## Commissioning acceptance checklist

* Confirm mechanical retention and remove lens film.
* Verify lighting at each target location and check coverage with ToolBox.
* Record model, serial number, firmware, region and mounting height.
* Change default credentials and verify OTAA join.
* Test each desk or counting region with known occupancy.
* Verify periodic reports, timestamps and undetectable-state handling.
* Test network recovery and historical replay if enabled.
* Document hibernation, reporting and detection intervals and hand over the configuration template securely.

## FAQ

**Can VS321 count people entering a building?** It measures current presence in configured regions, not cumulative doorway crossings.

**Can it work in darkness?** The published illumination requirement is 50 lux; low light can impair recognition.

**Does it require a gateway?** LoRaWAN monitoring requires network coverage; compatible D2D agents can receive local commands without a gateway.

**How many desks can it monitor?** Up to ten configured regions, subject to physical coverage; the guide recommends groups of four to eight desks.

[Manufacturer reference: Additional official user-guide reference, page 11](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=11)

_Source: Milesight user-guide, p. 11._

[Manufacturer reference: Additional official user-guide reference, page 16](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=16)

_Source: Milesight user-guide, p. 16._

[Manufacturer reference: Additional official user-guide reference, page 23](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=23)

_Source: Milesight user-guide, p. 23._

[Manufacturer reference: Additional official user-guide reference, page 26](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=26)

_Source: Milesight user-guide, p. 26._

[Manufacturer reference: Additional official user-guide reference, page 30](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=30)

_Source: Milesight user-guide, p. 30._

[Manufacturer reference: Additional official user-guide reference, page 31](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=31)

_Source: Milesight user-guide, p. 31._

[Manufacturer reference: Additional official user-guide reference, page 36](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=36)

_Source: Milesight user-guide, p. 36._

[Manufacturer reference: Additional official user-guide reference, page 41](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf#page=41)

_Source: Milesight user-guide, p. 41._

### Official downloads and reference conflicts

* [VS321 datasheet (PDF)](https://resource.milesight.com/milesight/iot/document/vs321-datasheet-en.pdf)
* [VS321 user guide V1.1 (PDF)](https://resource.milesight.com/milesight/iot/document/vs321-user-guide-en.pdf)
* [Milesight official website](https://www.milesight.com)
* [Official sensor decoders](https://github.com/Milesight-IoT/SensorDecoders)

The guide recommends a height above 2.2 m for seated targets, while the datasheet recommends above 2.4 m and lists a 2.4–4 m installation range. Use the more conservative datasheet range and validate coverage. The battery-life test uses equal five-minute detection/reporting intervals, whereas the guide requires reporting to exceed detection; do not treat the laboratory profile as a configuration prescription. The guide's illuminance downlink example contains inconsistent hexadecimal representations for 200 lux (`0002` versus `c800`); confirm with the official decoder or manufacturer before sending. Its historical people-counting example also omits the two reserved trailing bytes described in the field table. Confirm actual firmware output rather than assuming the sample is exhaustive. The datasheet lists RoHS as planned; verify current certification for procurement.

Related: [Milesight hub](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
