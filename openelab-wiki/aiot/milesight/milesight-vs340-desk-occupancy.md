---
description: >-
  Configure and deploy the Milesight VS340 PIR LoRaWAN desk occupancy sensor,
  including mounting, NFC, vacancy timing, payload decoding and troubleshooting.
keywords:
  - Milesight VS340
  - desk occupancy sensor
  - PIR
  - LoRaWAN
  - smart office
  - workplace analytics
  - seat occupancy
  - NFC ToolBox
  - Class A
  - OTAA
  - D2D
  - occupancy payload
  - vacancy detection
  - smart building
---

# Milesight VS340 LoRaWAN Desk Occupancy Sensor

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS340 is the standard PIR-only member of Milesight's VS34x desk and seat occupancy family. It detects movement within a defined area beneath furniture and reports an occupied or vacant state over LoRaWAN. Its primary application is workplace utilization monitoring rather than identification or counting of individual people. The sensor does not provide a booking system or establish whether a particular employee is present. Its binary output can instead be integrated into a desk availability dashboard, space planning workflow or building automation system.

[Manufacturer reference: VS34x product overview](https://resource.milesight.com/milesight/iot/document/vs34x-datasheet-v1.0.pdf#page=1)

_Official VS34x datasheet, page 1: product family and detection technologies._

## Choosing VS340 rather than VS341

| Characteristic                      | VS340        | VS341                       |
| ----------------------------------- | ------------ | --------------------------- |
| Detection                           | PIR          | PIR plus thermopile         |
| Published recognition rate          | Up to 95%    | Up to 98%                   |
| Default vacancy delay               | 5 minutes    | 60 seconds                  |
| Adjustable vacancy delay            | 1–30 minutes | 15–600 seconds              |
| Recommended distance from desk edge | 0–50 cm      | 0–40 cm; preferred 20–40 cm |

VS340 is appropriate where a longer vacancy delay is acceptable and occupants typically move during use. PIR detects changes in infrared radiation rather than continuous stationary presence. A person who remains still may therefore be reported as vacant. Increasing the vacancy delay can mitigate this behavior at the expense of slower release of genuinely vacant desks. For applications requiring faster release or improved detection of stationary occupants, evaluate VS341 separately. Neither model's advertised recognition rate is a guarantee of performance in a particular installation.

## Specifications

| Parameter              | VS340                                                           |
| ---------------------- | --------------------------------------------------------------- |
| PIR field of view      | 107° horizontal × 107° vertical, before restriction by covers   |
| PIR detection distance | Within 1 m                                                      |
| Radio                  | LoRaWAN and Milesight D2D                                       |
| Regional bands         | CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923-1/2/3/4  |
| Transmit power         | 16 dBm at 868 MHz; 20 dBm at 915 MHz; 19 dBm at 470 MHz         |
| Published sensitivity  | −137 dBm                                                        |
| Activation             | OTAA or ABP, Class A                                            |
| Battery                | One 4000 mAh ER18505 lithium thionyl chloride cell              |
| Estimated battery life | Around 5 years, 100 triggers/day at 25°C, laboratory conditions |
| Operating temperature  | −20 to +60°C                                                    |
| Humidity               | 0–95% RH, non-condensing                                        |
| Dimensions             | 73 × 73 × 26 mm without PIR cover                               |
| Weight                 | 90 g                                                            |
| Protection             | IP30                                                            |
| Housing                | Flame-retardant PC + ABS                                        |
| Configuration          | NFC via Milesight ToolBox                                       |
| Mounting               | Adhesive tape or screws                                         |

The enclosure is not intended for wet or exposed outdoor environments. The battery-life estimate is conditional; frequent status transitions, retries, poor radio coverage and configuration changes can alter consumption. Select the regional radio variant before ordering.

## Hardware and commissioning

The documented package includes the sensor, four PIR covers, adhesive tape, two mounting kits, quick start guide and warranty card. Check the received items before installation. The internal power/reset button and status LED are shown below.

[Manufacturer reference: Hardware and LED](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=6)

_Official user guide, page 6: hardware layout and button behavior._

Hold the button for more than three seconds to toggle power. A short press checks the power state. The LED flashes twice when occupancy changes if the indicator is enabled. Holding the button for more than ten seconds initiates factory reset; do not confuse this with normal power-on operation.

[Manufacturer reference: Dimensions and NFC](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=7)

_Official user guide, page 7: mechanical drawing and NFC setup._

## Installation and PIR cover selection

The manufacturer's reference coverage assumes a 70 cm installation height. Choose the cover based on the intended seat area rather than automatically using the widest field of view.

| Field of view (H × V) | Reference footprint | Example            |
| --------------------- | ------------------- | ------------------ |
| 70° × 60°             | 1 × 0.9 m           | Single-person desk |
| 70° × 107°            | 1 × 1.8 m           | Face-to-face desks |
| 107° × 53.5°          | 1.8 × 0.9 m         | Bar table          |
| 107° × 107°           | 1.8 × 1.8 m         | Round table        |

These footprints describe reference geometry, not a guarantee that a person will be detected everywhere within the rectangle. For individual desk monitoring, minimize overlap with neighboring seats and walking routes. A broad cover may be suitable for a shared table but cannot distinguish which seat is occupied.

[Manufacturer reference: PIR cover selection](https://resource.milesight.com/milesight/iot/document/vs34x-datasheet-v1.0.pdf#page=3)

_Official datasheet, page 3: cover and footprint reference._

Remove the front cover and align the selected PIR cover with the grooves; the guide specifies 30° adjustment increments. Mount the VS340 beneath the desk within 0–50 cm of its edge. Check that drawers, modesty panels, curtains and other obstacles do not block the target area. For adhesive mounting, apply the supplied tape to the rear and attach to the desk underside. For screw mounting, remove the front cover, secure the mounting points and restore the cover. Verify furniture thickness before drilling.

[Manufacturer reference: Cover installation](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=14)

_Official user guide, page 14: PIR cover installation._

[Manufacturer reference: Placement and tape mounting](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=15)

_Official user guide, page 15: placement and adhesive mounting._

[Manufacturer reference: Screw mounting](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=16)

_Official user guide, page 16: mounting kit procedure._

Avoid direct sunlight, nearby heating or cooling sources, liquids, impacts and extreme temperature changes. Do not paint or clean the PIR lens. Follow the manufacturer's battery polarity and replacement instructions.

## NFC configuration

Install Milesight ToolBox on an NFC-capable smartphone. Enable NFC, open the application and position the phone's NFC antenna against the sensor. Read the device before making changes, then write the configuration and read it again to confirm persistence. Remove a thick phone case or reposition the phone if communication fails. Milesight also documents a dedicated NFC reader.

Change the factory configuration password during commissioning. Use unique network keys and restrict access to configuration templates. Do not copy factory credentials into public deployment records.

## LoRaWAN integration

[Manufacturer reference: LoRaWAN configuration](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=8)

_Official user guide, page 8: LoRaWAN settings._

Register the device EUI with a compatible network server and configure matching activation credentials. The documented application port is 85. LoRaWAN versions 1.0.2 and 1.0.3 are selectable, and the operating class is fixed to A. OTAA is required for the documented Milesight IoT Cloud workflow and supports rejoin mode. ABP is also available but requires correctly provisioned session keys and address.

Match the channel plan and RX2 settings to the gateway and network server. Standard-channel mode is normally appropriate for conventional gateways. The guide specifically calls for single-channel mode when connecting to DS7610. ADR allows the network server to adjust data rate; when disabled, the configured spreading factor is used. Confirmed mode permits one retransmission when acknowledgment is missing. Rejoin mode uses LinkCheckReq messages to assess connectivity; the guide describes different scheduling behavior above and below a 35-minute reporting interval.

Class A downlinks are received in windows following uplinks. A queued command is not proof that the device has applied it. Confirm changes through subsequent reports or NFC readback.

## Occupancy reporting and vacancy delay

| Setting             | Default      | Range            |
| ------------------- | ------------ | ---------------- |
| Periodic reporting  | 1440 minutes | 1–1440 minutes   |
| VS340 vacancy delay | 5 minutes    | 1–30 minutes     |
| Status LED          | Configurable | Enabled/disabled |

The device sends an occupied report when motion is detected and reports vacancy after the configured motion-free period. It also reports battery and occupancy periodically. The periodic interval is not the same as the vacancy delay.

For example, with a five-minute delay, if the last detected motion occurs at 10:00, a vacant report may follow around 10:05 if no further motion occurs. A person still seated at that time can cause a false release. A ten-minute delay may reduce false releases but also means that an actually empty desk can remain marked occupied longer. Test both quiet work and normal arrival/departure behavior before choosing a fleet-wide setting.

For analytics, retain timestamps, device identifiers and the latest valid state. Treat a device with stale telemetry as unknown rather than automatically vacant. Avoid interpreting the number of uplinks as the number of people using a desk.

## Payload decoding

The official protocol uses a channel byte, type byte and a data field. Multibyte numeric fields use little-endian order. Sensor data is reported on state changes and periodic intervals.

| Channel | Type | Data                                  |
| ------- | ---- | ------------------------------------- |
| 01      | 75   | One unsigned byte, battery percentage |
| 03      | 00   | One byte: 00 vacant, 01 occupied      |

The documented sample `017564030001` represents battery 100% and occupied. An illustrative vacant sample is `017550030000`, representing battery 80% and vacant.

The following original minimal decoder handles these two sensor fields and stops at an unsupported channel rather than guessing its length. It is not a full replacement for the manufacturer's decoder, particularly for join-time metadata.

```javascript
function decodeUplink(input) {
  const b = input.bytes;
  const data = {};
  const warnings = [];
  let i = 0;
  while (i + 2 <= b.length) {
    const ch = b[i++], type = b[i++];
    if (!((ch === 1 && type === 0x75) || (ch === 3 && type === 0))) {
      warnings.push('Unsupported channel/type; remaining payload not decoded');
      break;
    }
    if (i >= b.length) return {data, errors: ['Truncated field']};
    const v = b[i++];
    if (ch === 1) {
      if (v <= 100) data.battery = v;
      else warnings.push('Invalid battery percentage');
    } else if (v === 0 || v === 1) {
      data.occupied = v === 1;
    } else warnings.push('Unknown occupancy value');
  }
  if (i < b.length && b.length - i === 1) warnings.push('Trailing byte');
  return {data, warnings};
}
```

The guide also describes join-time metadata on channel `ff`, including protocol, hardware and software versions, power-on state, serial number and device class. Consult the official [Milesight SensorDecoders repository](https://github.com/Milesight-IoT/SensorDecoders) for the complete implementation.

## Downlink commands

Send hexadecimal bytes on the configured application port (85 by default). Do not send the ASCII representation of the hexadecimal string unless the server explicitly converts it to bytes.

| Operation                           | Hexadecimal payload | Interpretation                             |
| ----------------------------------- | ------------------- | ------------------------------------------ |
| Set reporting interval to 2 minutes | `ff8e000200`        | Reserved byte followed by 2, little-endian |
| Set vacancy delay to 120 seconds    | `ff957800`          | 0x0078 seconds                             |
| Set vacancy delay to 600 seconds    | `ff955802`          | 0x0258 seconds; within VS340 range         |
| Enable LED                          | `ff2f01`            | Enable flag                                |
| Disable LED                         | `ff2f00`            | Disable flag                               |
| Reboot                              | `ff10ff`            | Reboot command                             |
| Enable D2D                          | `ff8401`            | Enable flag                                |

The first, second, reboot and D2D examples are documented by Milesight; the other examples are derived from the documented field definitions. Test on a pilot device and confirm the actual firmware response before bulk deployment.

## Milesight D2D

[Manufacturer reference: D2D configuration](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=11)

_Official user guide, page 11: D2D settings._

VS340 can act as a D2D controller and send a two-byte control command to compatible Milesight agent devices without a gateway. Configure matching RX2 parameters and D2D credentials, select the occupied or vacant trigger, and choose whether a normal LoRaWAN uplink should also be sent. The guide describes an optional control duration from 1 to 1440 minutes, but notes that agent-side support was under development. Verify current firmware compatibility before relying on timed actions. D2D is a vendor-specific feature and should not be confused with standard LoRaWAN interoperability.

## Maintenance

[Manufacturer reference: Firmware and templates](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=12)

_Official user guide, page 12: firmware upgrade and backup._

The guide documents firmware upgrades using Android ToolBox and a downloaded manufacturer firmware file. Do not operate ToolBox during an upgrade. Templates can be saved and applied to devices of the same model and regional frequency band. Verify unique credentials and device identity after applying a template.

[Manufacturer reference: Reset procedure](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf#page=13)

_Official user guide, page 13: template management and factory reset._

Factory reset is available through the internal button or ToolBox maintenance menu. Record the existing configuration before resetting and be prepared to recommission network credentials.

## Troubleshooting

| Symptom                         | Checks and corrective action                                                                                |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Vacant while a person is seated | Test stationary work; increase vacancy delay within VS340 limits; check cover orientation and obstructions. |
| Occupied when nobody is seated  | Check passing traffic, cleaning activity and adjacent seats; narrow the field of view.                      |
| Vacancy takes too long          | Check configured vacancy delay and continued motion within the field of view.                               |
| NFC read fails                  | Enable NFC, remove phone case, align antenna and retry.                                                     |
| Network join fails              | Verify regional band, channel plan, activation mode, EUI and keys.                                          |
| Downlink remains queued         | Check Class A uplink opportunities, RX2 settings and application port.                                      |
| Dashboard shows wrong state     | Check decoder mapping, message timestamps and device-to-desk assignment.                                    |
| Battery life below estimate     | Review trigger frequency, retransmissions, radio coverage and temperature.                                  |

The manufacturer specifically identifies motionless sitting, subtle or vertical leg movements, close passers-by and floor cleaning as potential sources of VS340 detection errors. These are relevant to real office installations and should be included in acceptance tests.

## Deployment acceptance checklist

* Confirm model label and regional frequency band.
* Record device EUI and physical desk identifier separately.
* Confirm cover orientation and test the intended seat boundary.
* Verify occupied and vacant transitions, including quiet seated work.
* Test adjacent-seat activity and nearby walking traffic.
* Verify periodic battery reporting and stale-state handling.
* Confirm downlink changes by readback.
* Record firmware version, vacancy delay and installation position.

## FAQ

**Does VS340 detect a stationary person indefinitely?** No. It is PIR-based and may release occupancy after the configured motion-free period.

**Can one sensor count several people?** No. The documented output is binary occupancy, not a people count.

**Is a gateway required?** Normal LoRaWAN telemetry requires compatible network infrastructure. D2D can control compatible agents directly.

**Is VS340 waterproof?** No. The specified enclosure rating is IP30.

**Can VS341 settings be copied to VS340?** Do not assume so. The vacancy delay ranges differ, and the manufacturer restricts backup templates to the same model and frequency band.

### Official downloads and reference conflicts

* [VS34x datasheet V1.0](https://resource.milesight.com/milesight/iot/document/vs34x-datasheet-v1.0.pdf), pages 1–3.
* [VS34x user guide V1.0](https://resource.milesight.com/milesight/iot/document/vs34x-user-guide-v1.0.pdf), dated 20 July 2023, pages 1–20.
* [Milesight official sensor decoders](https://github.com/Milesight-IoT/SensorDecoders).

The shared documentation must be interpreted by model: the 98% recognition rate and thermopile operating guidance apply to VS341, not VS340. The user guide's D2D configuration table displays a 16-byte default key, while its downlink table and example specify an eight-byte key; confirm the expected representation with Milesight before remotely provisioning D2D keys. The join-time metadata example also contains a mismatch between the hardware-version bytes in the sample and its explanatory table. Use the raw bytes and current official decoder rather than relying on that table alone.

[Related Milesight documentation](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
