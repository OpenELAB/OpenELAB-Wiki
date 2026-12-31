---
description: >-
  Milesight VS370 radar human presence sensor guide for meeting room occupancy,
  LoRaWAN integration, installation, configuration and troubleshooting.
keywords:
  - Milesight VS370
  - radar presence sensor
  - 24 GHz radar
  - PIR
  - LoRaWAN
  - occupancy detection
  - smart office
  - meeting room
  - HVAC
  - lighting control
  - NFC
  - Bluetooth
  - ToolBox
  - D2D
  - payload decoder
---

# Milesight VS370 Radar Human Presence Sensor

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

VS370 combines passive infrared (PIR) sensing with 24 GHz radar for room-level presence monitoring. PIR detects initial movement and activates radar to assess occupancy. The radar can detect smaller movements than conventional PIR alone, but cannot reliably identify a completely motionless person. The device reports occupied or vacant status rather than a numerical headcount. Its image-free design is useful for meeting rooms, lighting automation and building utilization analysis. Do not use it as a life-safety sensor or as proof that a room is empty.

[Manufacturer reference: Product overview](https://resource.milesight.com/milesight/iot/document/vs370-datasheet-en.pdf#page=1)

_Source: Milesight VS370 datasheet, p. 1._

## Technical specifications

| Parameter                   | Manufacturer specification                                     |
| --------------------------- | -------------------------------------------------------------- |
| Detection technology        | 24 GHz radar and PIR                                           |
| Recognition rate            | Up to 99%, not a guaranteed site result                        |
| Radar transmit power        | 5 dBm                                                          |
| Radar field of view         | 150°                                                           |
| Movement range              | 7.5 m                                                          |
| Slight movement range       | 4.8 m                                                          |
| PIR field of view and range | 110°, within 7 m                                               |
| Light measurement           | Bright or dim status                                           |
| Network                     | LoRaWAN Class A, OTAA or ABP; Milesight D2D                    |
| Bands                       | CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1/2/3/4 |
| LoRa transmit power         | 16 dBm at 868 MHz; 20 dBm at 915 MHz; 19 dBm at 470 MHz        |
| Receiver sensitivity        | −137 dBm at 300 bps                                            |
| Power                       | Two 2700 mAh ER14505 Li-SOCl2 cells                            |
| Operating temperature       | 0–30 °C                                                        |
| Humidity                    | 0–95%, non-condensing                                          |
| Protection                  | IP30                                                           |
| Dimensions                  | Ø70 × 48.5 mm                                                  |
| Weight                      | Body 89.6 g; bracket 38.2 g                                    |
| Housing                     | White ABS, UL94 V1                                             |
| Mounting                    | Wall, magnetic bracket                                         |
| Approvals listed            | CE, FCC                                                        |

Battery estimates at 25 °C and 50 triggers per day are 6.7 years at SF7 (EU868 and US915), 5.3 years at SF10 EU868 and 4.6 years at SF10 US915. These are laboratory estimates, not replacement schedules. Frequent triggering, weak radio coverage and additional reporting can increase consumption.

[Manufacturer reference: Battery specifications and slight movement range](https://resource.milesight.com/milesight/iot/document/vs370-datasheet-en.pdf#page=3)

_Source: Milesight VS370 datasheet, p. 3._ [Manufacturer reference: Movement range and dimensions](https://resource.milesight.com/milesight/iot/document/vs370-datasheet-en.pdf#page=4)

_Source: Milesight VS370 datasheet, p. 4._

## Hardware and power

The package includes the sensor, magnetic bracket, adhesive, quick start guide and warranty card. Check the housing and mounting accessories before installation. The internal reset button supports reboot (hold over three seconds) and factory reset (hold over ten seconds). Installing or removing batteries powers the unit on or off.

[Manufacturer reference: Hardware overview and package contents](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=7)

_Source: Milesight VS370 user guide, p. 7._ [Manufacturer reference: Mechanical drawing](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=8)

_Source: Milesight VS370 user guide, p. 8._ [Manufacturer reference: Battery access and activation](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=9)

_Source: Milesight VS370 user guide, p. 9._

Rotate the back cover counterclockwise to open it, remove the insulating battery sheet and secure the cover according to the illustrated lock marks. Use only the specified ER14505 lithium thionyl chloride batteries; alkaline cells are not supported. Replace both cells together with fresh matching cells, observing polarity. Remove cells for prolonged storage. Do not dismantle or modify the electronics.

## Quick start and local configuration

Install Milesight ToolBox on a compatible phone. For initial commissioning the guide recommends Bluetooth. Enable Bluetooth and location permissions, select Bluetooth mode, scan and connect to the matching device. Change the factory password immediately. Write settings and read them back to confirm. Bluetooth disconnects after three minutes without data exchange and supports only one phone connection at a time.

[Manufacturer reference: Bluetooth configuration interface](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=11)

_Source: Milesight VS370 user guide, p. 11._

For NFC, enable NFC on the phone, select NFC mode in ToolBox, place the phone antenna near the sensor and read the configuration. Adjust settings, write with the phone in position and read again. Remove a thick phone case if communication fails. Reposition the phone rather than repeatedly writing blindly.

[Manufacturer reference: NFC configuration interface](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=12)

_Source: Milesight VS370 user guide, p. 12._ [Manufacturer reference: Network setup](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=13)

_Source: Milesight VS370 user guide, p. 13._

## LoRaWAN integration

Register the device EUI and the correct regional frequency plan in the network server. OTAA is required for Milesight Development Platform. ABP is also supported. Use unique credentials where possible; the supplied guide distinguishes earlier default application keys from the repeated device EUI scheme introduced in Q4 2025. Confirm the actual key for the delivered unit and do not publish production keys in screenshots or configuration templates.

| Setting          | Guidance                                                                        |
| ---------------- | ------------------------------------------------------------------------------- |
| LoRaWAN version  | 1.0.2 or 1.0.3                                                                  |
| Class            | A, fixed                                                                        |
| Application port | 85 by default                                                                   |
| Join EUI         | 24E124C0002A0001 by default                                                     |
| US915/AU915      | Channels 8–15 for default Milesight gateway configuration; match actual gateway |
| Confirmed mode   | One retry when acknowledgement is absent                                        |
| ADR              | Allows network to adjust data rate and transmit power                           |
| Rejoin           | OTAA only; uses LinkCheckReq to validate connectivity                           |
| RX2              | Match network and D2D requirements                                              |

[Manufacturer reference: LoRaWAN configuration fields](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=15)

_Source: Milesight VS370 user guide, p. 15._

Class A devices receive ordinary downlinks after uplinks. Queue configuration changes and confirm the resulting behavior rather than assuming instant delivery. Rejoin checks depend on reporting interval: the guide describes checks at the interval or twice the interval for periods up to 35 minutes, and at the interval for longer periods. Use the network server logs to diagnose repeated joins.

### Clock and schedules

ToolBox can synchronize time and timezone from the phone. Network synchronization requires server support and LoRaWAN 1.0.3; the device uses DeviceTimeReq and repeats the request every five days after synchronization. Network time does not supply the timezone. Configure timezone and daylight saving separately before enabling hibernation schedules.

[Manufacturer reference: Time synchronization](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=18)

_Source: Milesight VS370 user guide, p. 18._

## Occupancy and illumination configuration

[Manufacturer reference: General settings interface](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=19)

_Source: Milesight VS370 user guide, p. 19._

| Parameter               | Function                                                                      |
| ----------------------- | ----------------------------------------------------------------------------- |
| Reporting interval      | 1–1440 minutes; default 10                                                    |
| Trigger sensitivity     | Low, middle or high; affects initial response                                 |
| Maintaining sensitivity | Low, middle or high; affects retention of occupied state                      |
| Vacancy reporting delay | 1–60 minutes; default 3                                                       |
| Illuminance             | Enable or disable; default bright threshold 700 lux and dim threshold 300 lux |
| Hibernate periods       | Stop detection and reporting during scheduled periods                         |

Start with the factory sensitivity settings and test entry, seated work and exit. If entry is missed, investigate positioning and trigger sensitivity. If the sensor reports vacant during quiet meetings, investigate the maintaining sensitivity and vacancy delay. Increasing sensitivity can also increase false alarms. Change one parameter at a time and record the result. A long vacancy delay may be appropriate for lighting but will bias room utilization estimates upward.

The illumination output is categorical, not a continuous lux measurement. Do not infer exact lux from the bright/dim state. The two thresholds provide a separation between switching points; verify actual behavior in the intermediate range on the installed firmware. Hibernation is not equivalent to vacancy. A dashboard should represent sleeping or stale devices as unknown rather than empty.

## Installation and detection geometry

[Manufacturer reference: Radar detection range diagrams](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=28)

_Source: Milesight VS370 user guide, p. 28._ [Manufacturer reference: Wall mounting height and angle](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=29)

_Source: Milesight VS370 user guide, p. 29._

The guide specifies wall installation at 2.5–3 m and recommends 60° or 75° tilt. Ceiling mounting is not supported. The illustrated radar range is measured at 2.7 m installation height and 75° tilt; it is not a universal rectangular coverage guarantee.

For a small room up to 4 × 4 m, use the manufacturer's starting geometry of 2.5 m and 60°. Position the device facing the usual seating area. If the room has a glass wall, mount on that side rather than facing it to reduce detection of people beyond the glass.

[Manufacturer reference: Small and medium meeting room layouts](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=30)

_Source: Milesight VS370 user guide, p. 30._

For a medium room between 4 × 4 and 6 × 6 m, start with 2.6 m and 75°. Avoid corners and positions behind seats. A location above a display can be appropriate. If a wall along a walking route must be used, the guide recommends 60°. For rooms at or above 6 × 6 m, request a site-specific solution assessment rather than assuming a single sensor will cover every seat.

[Manufacturer reference: Medium room positioning and adhesive preparation](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=31)

_Source: Milesight VS370 user guide, p. 31._ [Manufacturer reference: Magnetic bracket installation](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=32)

_Source: Milesight VS370 user guide, p. 32._

Choose a dry, smooth, stable surface. Clean dust and grease away. Apply the supplied adhesive to the bracket, then attach it to the wall and press firmly. Allow 24 hours for optimum adhesion. Attach the sensor with its logo facing upward and orient it toward the intended area. Avoid direct sunlight and obstructions. Fans, moving curtains and plants can generate false detections; close doors when testing adjacent corridor interference.

## Payload integration

The guide uses channel/type/data records. Each channel and type is one byte. Multi-byte numeric fields are little-endian. Basic information is sent on network join, periodic messages include battery and status, and alarm messages contain status fields.

| Channel/type | Bytes | Meaning                        |
| ------------ | ----: | ------------------------------ |
| 01 75        |     1 | Battery percentage             |
| 03 00        |     1 | 00 vacant; 01 occupied         |
| 04 00        |     1 | 00 dim; 01 bright; FE disabled |
| FF 0F        |     1 | Device class                   |
| FF 16        |     8 | Serial number                  |
| FF 09        |     2 | Hardware version               |
| FF 0A        |     2 | Firmware version               |
| FF 01        |     1 | Protocol version               |
| FF FF        |     2 | TSL version                    |
| FF 0B        |     1 | Power-on indication            |
| FF FE        |     1 | Factory reset indication       |

Official periodic example: `017564030001040000` means battery 100%, occupied, dim. Alarm example: `030001040000` means occupied and dim, with no battery field. Preserve the last known battery value separately when processing alarm packets.

### Illustrative JavaScript decoder

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {}, warnings = [];
  const sizes = {'ff0f':1,'ff16':8,'ff09':2,'ff0a':2,'ff01':1,'ffff':2,'ff0b':1,'fffe':1};
  const hex = a => a.map(v => v.toString(16).padStart(2,'0')).join('');
  for (let i=0; i<b.length;) {
    if(i+2>b.length){warnings.push('Truncated header');break;}
    const key=hex(b.slice(i,i+2)); i+=2;
    const n=['0175','0300','0400'].includes(key)?1:sizes[key];
    if(!n || i+n>b.length){warnings.push('Unknown or truncated field '+key);break;}
    const v=b.slice(i,i+n); i+=n;
    if(key==='0175') data.battery=v[0];
    else if(key==='0300') data.occupancy=({0:'vacant',1:'occupied'})[v[0]] || 'unknown';
    else if(key==='0400') data.illumination=({0:'dim',1:'bright',254:'disabled'})[v[0]] || 'unknown';
    else data[key==='ff16'?'serial_number':'metadata_'+key]=hex(v);
  }
  return {data,warnings};
}
```

This example preserves raw metadata rather than guessing version formatting. Test with the official examples and compare against the [manufacturer decoder repository](https://github.com/Milesight-IoT/SensorDecoders) before deployment.

### Downlink examples

Use application port 85 unless the device has been configured otherwise. Examples below are from the supplied guide or derived directly from its field definitions.

| Hex            | Operation                                        |
| -------------- | ------------------------------------------------ |
| FF10FF         | Reboot                                           |
| FF8E011400     | Reporting interval 20 minutes                    |
| F93E01         | Middle trigger sensitivity                       |
| F93F02         | High maintaining sensitivity                     |
| F94003         | Vacancy delay 3 minutes                          |
| F9410120039001 | Enable illumination; bright 800 lux, dim 400 lux |
| FFBD10FF       | UTC−4 timezone                                   |
| FF4AFF         | Time synchronization                             |
| FF8F01         | Enable Bluetooth                                 |
| FF8401         | Enable D2D                                       |

The illuminance command uses two unsigned 16-bit values after the enable byte. The hibernation example in the guide contains inconsistent period labels; configure it through ToolBox until verified. Avoid disabling Bluetooth remotely unless an alternative local access method is available.

## Milesight D2D automation

[Manufacturer reference: D2D configuration](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=21)

_Source: Milesight VS370 user guide, p. 21._ [Manufacturer reference: D2D rule example](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=22)

_Source: Milesight VS370 user guide, p. 22._

VS370 acts as a D2D controller. Configure compatible agents with matching D2D key, RX2 frequency and data rate. Rules can respond to occupied, vacant, bright, dim, occupied/bright or occupied/dim. Each rule has a two-byte control command, optional LoRaWAN uplink and optional control duration. The supplied guide warns that agent support for control duration is under development; verify agent firmware before relying on it.

Example `FF9604010104E0050001` selects occupied/bright, enables the rule and uplink, uses command E004, and sets a five-minute control duration. Match the command on the agent. If uplink is disabled, the corresponding alarm is not sent to the gateway. Retain periodic reporting and monitor stale state. For lighting or HVAC, provide manual override and a safe fallback independent of the sensor.

## Maintenance

[Manufacturer reference: Firmware upgrade](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=23)

_Source: Milesight VS370 user guide, p. 23._ [Manufacturer reference: Configuration template creation](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=24)

_Source: Milesight VS370 user guide, p. 24._ [Manufacturer reference: Template selection](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=25)

_Source: Milesight VS370 user guide, p. 25._ [Manufacturer reference: Template export and reset](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf#page=26)

_Source: Milesight VS370 user guide, p. 26._

Obtain firmware from Milesight and use ToolBox Upgrade. Do not operate the app during the update. Verify firmware version, network join and status reports afterwards. Back up configuration using Set Template; apply templates only to the same model and frequency band. Export JSON templates for controlled fleet provisioning and review credentials before sharing them. Factory reset via the internal button held over ten seconds or the ToolBox reset function; expect to recommission network and application settings.

## Troubleshooting and acceptance testing

| Symptom                           | Checks                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------- |
| No network join                   | Battery sheet, regional band, channel plan, EUI and key, gateway coverage       |
| NFC cannot read                   | Phone antenna position, case, NFC enabled                                       |
| Bluetooth disconnects             | Three-minute idle timeout, another connected phone                              |
| False occupied state              | Fans, plants, curtains, glass, open doors, excessive sensitivity                |
| False vacant state                | Blind spots, seating orientation, stationary occupants, maintaining sensitivity |
| No reports during scheduled hours | Hibernate schedule, timezone, clock synchronization                             |
| Downlink not applied              | Class A receive window, application port, payload length, server queue          |
| D2D agent not responding          | Key, RX2 settings, rule enablement, command mapping, agent compatibility        |
| Battery drains early              | Trigger frequency, radio coverage, SF, reporting interval, cell age             |

For commissioning, record room dimensions, sensor height, tilt, firmware, radio plan, trigger and maintaining sensitivity, vacancy delay and illumination thresholds. Test entry from each normal approach, seated activity at every intended seat, departure, empty-room behavior with HVAC operating and movement outside glass or doors. Record timestamps at both device and application level. Compare observed vacancy delay against configured behavior. Test hibernation and wake-up across a schedule boundary. Verify network recovery and automation fallback. Do not extrapolate a short acceptance test to the advertised battery life or recognition rate.

## FAQ

**Does VS370 count people?** No numerical count is documented in the periodic payload. It reports occupancy status.

**Can it detect breathing alone?** The guide explicitly excludes relatively stationary bodies showing only respiration and heartbeat without noticeable limb movement.

**Can it be ceiling mounted?** No. The guide specifies wall mounting.

**Can it be used in bathrooms?** The manufacturer discourages very small spaces because of the wide radar field of view.

**Does it need light to detect presence?** No; radar and PIR detection do not require visible lighting. Light status is a separate feature.

**Can it work without a gateway?** Compatible D2D agents can receive direct control commands; remote LoRaWAN monitoring still needs network infrastructure.

**Does hibernation mean the room is vacant?** No. Detection and reporting stop, so the actual state is unknown.

### Official downloads and reference conflicts

* [VS370 datasheet](https://resource.milesight.com/milesight/iot/document/vs370-datasheet-en.pdf)
* [VS370 user guide](https://resource.milesight.com/milesight/iot/document/vs370-user-guide-en.pdf)
* [Official product page](https://www.milesight.com/iot/product/lorawan-sensor/vs370)
* [Official resource center](https://www.milesight.com/iot/resources/download-center/)

The guide's basic-information example encodes serial `6443f17847780000` but the explanation lists `6791d19604050005`. Decode the actual bytes. The hibernation command table assigns 01 to period 1 and 00 to period 2, but the example labels 00 as period 1 and its explanation lists channel FF rather than F9. Confirm with firmware-specific documentation. The illumination command table lists one byte although its field breakdown and example require five. The general settings text refers to people counting, but the payload only documents binary occupancy. The official product page advertises up to five years of battery life while the datasheet lists conditional estimates of 4.6–6.7 years. Do not treat these as equivalent guarantees.

[Explore Milesight documentation](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
