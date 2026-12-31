---
description: >-
  Technical guide to the Milesight VS351 Mini AI Thermopile People Counter,
  covering installation, LoRaWAN configuration, payloads and troubleshooting.
keywords:
  - Milesight VS351
  - thermopile
  - people counter
  - LoRaWAN
  - radar
  - bidirectional counting
  - NFC
  - ToolBox
  - foot traffic
  - occupancy analytics
  - D2D
  - payload decoder
  - indoor entrance
  - USB Type-C
---

# Milesight VS351 Mini AI Thermopile People Counter

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS351 measures directional pedestrian traffic at indoor entrances using a thermopile. The battery model adds radar to wake the sensing system when a target is present. Unlike a camera-based counter, it does not capture conventional images. This makes it useful for meeting rooms, office entrances and other locations where aggregate traffic is more important than identification. Privacy compliance nevertheless depends on the entire deployed system, not merely the sensor.

[Manufacturer reference: Official VS351 product overview](https://resource.milesight.com/milesight/iot/document/vs351-datasheet-en.pdf#page=1)

_Source: Milesight VS351 datasheet, page 1._

## Model selection and specifications

| Parameter  | Type-C version       | Battery version                                             |
| ---------- | -------------------- | ----------------------------------------------------------- |
| Sensing    | Thermopile           | Radar and thermopile                                        |
| Power      | 5 V / 1 A USB Type-C | Four 9000 mAh ER26500 Li-SOCl2 cells; Type-C also supported |
| Dimensions | 70 × 68 × 32 mm      | 188 × 68 × 32 mm                                            |
| Weight     | 72.3 g               | 383 g                                                       |
| Mounting   | Ceiling or lintel    | Ceiling or lintel                                           |

Both versions support LoRaWAN Class A, OTAA or ABP, NFC configuration and Milesight D2D. The internal antenna supports regional variants CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1 through AS923-4. The specified operating environment is −20 to 60 °C, 0–95% non-condensing humidity and IP30. Optimal counting temperature is 15–30 °C. The temperature measurement range is −30 to 70 °C with ±2 °C accuracy; this is not the permitted operating range. The enclosure is flame-retardant white PC. The datasheet lists CE and FCC approvals.

Choose wired power when a suitable supply is available and frequent reporting is important. Choose the battery model when cabling is impractical. The manufacturer reports approximately 1.7 years at SF7 and 1.6 years at SF10, under a 30-minute reporting interval, 25 °C and 1,000 people per day. Actual endurance depends on radio conditions, traffic and configuration. The quoted 80–90% accuracy is based on testing at 2.7 m mounting height, 1.7 m average target height and 25 °C; it is not a guarantee for every doorway.

## Installation planning

| Mounting height (m) | Detection width (m) |
| ------------------: | ------------------: |
|                 2.0 |                 1.6 |
|                 2.2 |                 2.0 |
|                 2.4 |                2.57 |
|                 2.6 |                 2.9 |
|                 2.8 |                 3.2 |
|                 3.0 |                 3.6 |

The probe rotates through 0–90 degrees. Aim it vertically downward, within the guide's 15-degree tolerance. The thermopile detection angle is 90 degrees; the battery model's radar angle is 110 degrees. The guide gives wall offsets based on the height difference between mounting position H and target height h: battery X = tan(55°) × (H−h), Type-C Y = tan(45°) × (H−h). Use the official installation illustration to interpret these distances. The optimal head-to-device distance is 60–100 cm.

Avoid vents, heaters, windows, mirrors and glass, metal directly beneath the sensor, obstacles and other radar devices within 30 cm. Moving fans can interfere with the battery model. Do not install outdoors or where condensation occurs. Select a doorway that funnels pedestrians into the detection zone rather than allowing traffic to bypass it.

For the Type-C version, remove the decorative side plates, secure the mounting plate with appropriate anchors, orient the probe, connect the power cable, slide the device onto the plate and replace the decorative covers. For the battery version, join the two mounting plates, secure them, orient the probe, connect the battery compartment and slide both assemblies into their grooves. The optional VB01 bracket is documented for difficult mounting positions; consult its own instructions before using it.

## Power and maintenance

Use the supplied power adapter or a compatible 5 V / 1 A supply. For the battery version, connect the battery compartment plug to the sensor. Replace all four cells together using the specified ER26500 lithium thionyl chloride type, observing polarity. Do not substitute alkaline batteries. Remove cells for extended storage. Record installation date and battery changes in the maintenance log.

## NFC commissioning

Install Milesight ToolBox on an NFC-capable phone. Enable NFC, choose NFC mode in ToolBox and hold the phone's NFC antenna against the sensor. Read its current configuration, edit the required parameters, write them and read back to verify. Change the factory configuration password. If reading fails, remove the phone case and reposition the phone before retrying.

Register the device in the network server using its unique identifiers and keys. Match the gateway region and channel plan. OTAA is required for Milesight IoT Cloud or Development Platform. Keep provisioning secrets out of shared screenshots and logs. Confirm a join event and an actual decoded uplink before leaving the installation site. Class A downlinks are delivered in receive windows following uplinks; a queued command is not proof of application.

## Reporting and counting configuration

The default reporting interval is ten minutes. From Now On mode uses an interval relative to the start of reporting; On the Dot aligns reports to clock boundaries. On the Dot accepts 5, 10, 15, 30 minutes and 1, 4, 6, 8 or 12 hours. Enable accumulated counters and temperature only when the application requires them. Periodic counters represent the interval, while accumulated counters represent totals since reset. Automatic reset occurs at 65535 even when scheduled reset is disabled. The sensor reports totals before a scheduled reset.

Set installation height to the measured value (2000–3000 mm; default 2700). Choose No-Door Access for open entrances or Door-Controlled Access for opening and closing doors. Flip detection direction if observed entry and exit are reversed. Hibernation suspends counting and reporting, so never use it during periods whose traffic must be measured.

Synchronize time through ToolBox or a compatible network server using LoRaWAN 1.0.3 DeviceTimeReq. The guide describes resynchronization every five days. Network time does not supply the timezone; configure it separately. Enable local storage if missing intervals must be recovered. Capacity is 1,000 records; ToolBox exports at most the latest 14 days. Retransmission requires storage and rejoin detection; the default retransmission interval is 600 seconds. Reboots and repeated outages can produce duplicate or incomplete recovery, so deduplicate historical records by device and timestamp.

## Thresholds and D2D

Periodic count alarms trigger once per interval when the configured threshold is reached. Cumulative entry alarms trigger once after startup or reset when the cumulative threshold is reached. Temperature alarms report threshold crossing and recovery; the guide also describes a high-temperature alarm above 30 °C even with the configurable threshold disabled.

D2D lets the VS351 act as a controller for compatible Milesight agents without a gateway in the control path. Match RX2 frequency, data rate and D2D key, enable the relevant event and configure its two-byte command. Enable LoRa uplink if the server must also receive the alarm. The guide warns that agent control-time support is still under development; verify compatibility before relying on timed actions. Use D2D for convenience automation rather than safety-critical occupancy enforcement.

## LoRaWAN payload reference

Fields use a channel byte, type byte and a field-specific value. Multi-byte numeric examples below use little-endian encoding.

| Channel/type | Meaning            | Value                                             |
| ------------ | ------------------ | ------------------------------------------------- |
| 01 75        | Battery            | uint8 percent                                     |
| 03 67        | Temperature        | signed int16 / 10 °C                              |
| 04 cc        | Accumulated counts | two uint16, in then out                           |
| 05 cc        | Interval counts    | two uint16, in then out                           |
| 0a ef        | Timestamp          | uint32 Unix seconds                               |
| 20 ce        | Historical record  | timestamp, flag, interval counts, optional totals |
| ff cc        | Power source       | 00 battery, 01 Type-C                             |

The guide's periodic example `04cc20001700 03671a01 05cc01000000 017562` decodes to accumulated in 32, out 23, temperature 28.2 °C, interval in 1, out 0 and battery 98%. The printed interpretation of the accumulated counts differs from the actual bytes; see the conflicts section.

### Illustrative JavaScript decoder

This deliberately handles only the listed periodic fields. Unknown or truncated fields are rejected rather than guessed. For complete alarm, historical and device-information support, use the [official Milesight decoder repository](https://github.com/Milesight-IoT/SensorDecoders).

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {};
  let i = 0;
  const u16 = j => b[j] + 256*b[j+1];
  const u32 = j => u16(j) + 65536*u16(j+2);
  while (i < b.length) {
    if (i+2 > b.length) return {errors:['Truncated header']};
    const c=b[i++], t=b[i++];
    const n = c===1 && t===0x75 ? 1 : c===3 && t===0x67 ? 2 :
      (c===4 || c===5) && t===0xcc ? 4 : c===10 && t===0xef ? 4 : 0;
    if (!n || i+n>b.length) return {errors:['Unsupported or truncated field']};
    if(c===1) data.battery=b[i];
    if(c===3) {const v=u16(i); data.temperature=(v>=32768?v-65536:v)/10;}
    if(c===4 || c===5) {const k=c===4?'total':'period'; data[k+'_in']=u16(i); data[k+'_out']=u16(i+2);}
    if(c===10) data.timestamp=u32(i);
    i+=n;
  }
  return {data};
}
```

### Downlink examples

Default application port: 85. Use only with compatible firmware and verify the resulting configuration.

| Hex        | Action                                        |
| ---------- | --------------------------------------------- |
| ff10ff     | Reboot                                        |
| ff8e001400 | Set interval to 20 minutes (From Now On mode) |
| ff6801     | Enable storage                                |
| ff6901     | Enable retransmission                         |
| ffec01     | Flip direction                                |
| f9a200     | Select No-Door Access                         |
| f9a201     | Select Door-Controlled Access                 |
| fd6dff     | Stop historical query                         |

Historical query example from the guide: `fd6c64735b637c885b63`. A successful response is `fc6c00`. A historical record `20ce4a7c5b6301070003004a003800` contains timestamp 1666939978, flag 01, interval in 7/out 3 and totals in 74/out 56. A range query returns at most 300 records. The guide specifies a default query reporting interval of 60 seconds, distinct from the 600-second retransmission interval.

## Integration and acceptance testing

Store raw payloads alongside decoded values and device identifiers. For traffic analytics, sum interval entry and exit counts over matching time windows. Do not add accumulated values across reports. To estimate room occupancy, begin with a verified initial count and combine all entrances and exits; reconcile periodically because missed counts accumulate. Mark outages and hibernation as missing observations, not zero traffic. Keep alarm events separate from periodic aggregates to prevent double counting.

Before acceptance, record manual reference counts in both directions. Test isolated pedestrians, groups, closely spaced pedestrians, door movement and realistic clothing. Compare entry and exit errors separately and repeat at different temperatures. Test network recovery, clock alignment, counter resets and battery status. Agree acceptance thresholds with the site owner rather than assuming laboratory accuracy applies unchanged.

## Troubleshooting

| Symptom                  | Checks and corrective action                                                   |
| ------------------------ | ------------------------------------------------------------------------------ |
| No NFC response          | Enable NFC, remove phone case, locate antenna and retry read.                  |
| No uplink                | Check power, regional frequency, credentials, gateway coverage and join logs.  |
| Reversed counts          | Check probe orientation and flip direction setting.                            |
| Undercount               | Check head distance, temperature, close groups, fast walking and obstructions. |
| Overcount                | Check very tall targets, very short head distance and temperature transitions. |
| Missing intervals        | Check hibernation, storage, rejoin mode, time sync and retransmission.         |
| Unexpected battery drain | Review spreading factor, report interval, traffic and retransmissions.         |
| Incorrect totals         | Inspect reset events and distinguish interval from accumulated counters.       |

The guide identifies undercount risks at temperatures ≥30 °C, head distance ≥120 cm, spacing ≤50 cm, side-by-side spacing ≤30 cm, speed ≥2 m/s, heavy head coverings and bulky clothing. Very short head distance (≤10 cm) may cause overcounting. Validate in the actual environment.

Firmware upgrades are supported through Android ToolBox; use official firmware and do not interrupt the upgrade. Configuration templates can be exported and restored only between matching models and frequency bands. Recheck settings after maintenance.

## Official visual reference library

[Manufacturer reference: Milesight datasheet page 3](https://resource.milesight.com/milesight/iot/document/vs351-datasheet-en.pdf#page=3)

_Official Milesight datasheet, page 3. Refer to the original PDF for full context._

[Manufacturer reference: Milesight datasheet page 4](https://resource.milesight.com/milesight/iot/document/vs351-datasheet-en.pdf#page=4)

_Official Milesight datasheet, page 4. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 8](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=8)

_Official Milesight user-guide, page 8. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 9](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=9)

_Official Milesight user-guide, page 9. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 10](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=10)

_Official Milesight user-guide, page 10. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 11](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=11)

_Official Milesight user-guide, page 11. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 12](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=12)

_Official Milesight user-guide, page 12. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 16](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=16)

_Official Milesight user-guide, page 16. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 19](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=19)

_Official Milesight user-guide, page 19. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 21](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=21)

_Official Milesight user-guide, page 21. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 23](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=23)

_Official Milesight user-guide, page 23. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 24](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=24)

_Official Milesight user-guide, page 24. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 29](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=29)

_Official Milesight user-guide, page 29. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 30](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=30)

_Official Milesight user-guide, page 30. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 31](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=31)

_Official Milesight user-guide, page 31. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 32](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=32)

_Official Milesight user-guide, page 32. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 33](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=33)

_Official Milesight user-guide, page 33. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 34](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=34)

_Official Milesight user-guide, page 34. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 35](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=35)

_Official Milesight user-guide, page 35. Refer to the original PDF for full context._

[Manufacturer reference: Milesight user-guide page 36](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf#page=36)

_Official Milesight user-guide, page 36. Refer to the original PDF for full context._

### Official downloads and reference conflicts

* [VS351 datasheet](https://resource.milesight.com/milesight/iot/document/vs351-datasheet-en.pdf)
* [VS351 user guide V1.1](https://resource.milesight.com/milesight/iot/document/vs351-user-guide-en.pdf)
* [Official Milesight sensor decoders](https://github.com/Milesight-IoT/SensorDecoders)

The datasheet headline states up to 1.6 years of battery life, whereas its detailed table gives 1.7 years at SF7 and 1.6 at SF10. Preserve the test conditions when comparing these figures. The guide's periodic payload example contains `20001700`, which represents 32 and 23, but its explanation lists 12 and 7. The temperature alarm table specifies four value bytes while its example supplies three; validate against firmware and the official decoder before production use. The On the Dot example prints `oaef` with a letter o; the channel table identifies hexadecimal `0aef`. The guide's Type-C mounting step mentions a battery compartment even though the packing list assigns that compartment to the battery version; follow the model-specific hardware illustration.

## FAQ

**Does VS351 identify individuals?** No conventional images are captured; it reports aggregate directional counts.

**Can it measure absolute occupancy?** It measures crossings. Absolute occupancy requires a known initial value and coverage of all entrances, with reconciliation.

**Can the wired model use batteries?** The battery compartment is specific to the battery model; both versions support Type-C power.

**Can I use it outside?** It is IP30 and designed for indoor entrances.

**Can I recover missed reports?** Enable storage, time synchronization and retransmission before an outage; historical queries are also supported.

**Related documentation:** [Milesight hub](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
