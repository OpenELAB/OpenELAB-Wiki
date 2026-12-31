---
description: >-
  Configure and deploy the Milesight VS350 dual PIR passage people counter with
  LoRaWAN, directional counting, NFC, calibration, payload decoding and
  historical data recovery.
keywords:
  - Milesight VS350
  - dual PIR
  - passage people counter
  - bidirectional counting
  - LoRaWAN
  - NFC ToolBox
  - smart building
  - footfall analytics
  - Class A
  - OTAA
  - D2D
  - temperature sensor
  - payload decoder
  - historical data
  - ceiling mount
  - wall mount
---

# Milesight VS350 LoRaWAN Dual PIR People Counter

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS350 is a battery-powered indoor passage counter that uses two passive infrared sensors to distinguish movement in opposite directions. It reports incoming and outgoing counts rather than images or personal identities. A temperature sensor provides additional environmental information and alarm conditions. Typical applications include retail entrances, office corridors and restroom passages. Unlike a desk occupancy sensor, it measures crossings, not whether an individual remains present. Unlike a camera-based counter, it does not produce imagery. Privacy compliance still depends on how the deployment and collected data are managed.

[Manufacturer reference: VS350 overview](https://resource.milesight.com/milesight/iot/document/vs350-datasheet-en.pdf#page=1)

_Official datasheet, page 1: product and operating concept._

## Specifications and procurement

| Parameter                       | Published specification                                        |
| ------------------------------- | -------------------------------------------------------------- |
| Detection                       | Dual PIR, bidirectional                                        |
| Ceiling mounting height         | 2–3 m                                                          |
| Wall mounting height            | 1.2–1.3 m                                                      |
| Maximum ceiling passage width   | 3.1 m at 3 m height, 20°C                                      |
| Wall passage width              | Less than 2.3 m (datasheet)                                    |
| Preferred ambient temperature   | 15–30°C                                                        |
| Temperature measurement         | −30 to 70°C, ±0.5°C                                            |
| Enclosure operating temperature | −20 to 60°C                                                    |
| Humidity                        | 0–95%, non-condensing                                          |
| Ingress protection              | IP30                                                           |
| Radio                           | LoRaWAN and Milesight D2D, internal antenna                    |
| Activation                      | OTAA or ABP, Class A                                           |
| Frequency options               | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 |
| Transmit power                  | 16 dBm at 868 MHz, 19 dBm at 470 MHz, 22 dBm at 915 MHz        |
| Published receiver sensitivity  | −137 dBm                                                       |
| Battery                         | Two replaceable ER14505 Li-SOCl2 cells, 2700 mAh each          |
| Dimensions                      | 100 × 70 × 21 mm                                               |
| Weight                          | 99 g including batteries                                       |
| Housing                         | White flame-retardant PC                                       |
| Local storage                   | 1,000 counting records                                         |
| Approvals listed                | CE, FCC, RoHS                                                  |

The datasheet's battery estimates assume a ten-minute interval, 25°C and 1,000 people per day. EU868 estimates are 9.7 years at SF7 and 5.2 years at SF10; US915 estimates are 8.7 and 4.6 years respectively. These are laboratory estimates, not guaranteed service intervals. The feature summary separately states up to four years. Confirm the hardware revision and battery assumptions with Milesight before budgeting replacements. Additional alarms, retransmission and radio airtime can reduce service life.

[Manufacturer reference: Battery and coverage specifications](https://resource.milesight.com/milesight/iot/document/vs350-datasheet-en.pdf#page=3)

_Official datasheet, page 3: physical characteristics and coverage table._

## Hardware and installation planning

[Manufacturer reference: Hardware overview](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=7)

_Official user guide V3.0, page 7: hardware and reset indicator._

[Manufacturer reference: Dimensions](https://resource.milesight.com/milesight/iot/document/vs350-datasheet-en.pdf#page=4)

_Official datasheet, page 4: mechanical dimensions._

The V3.0 guide describes a device with preinstalled batteries, two mounting kits, an installation guide and warranty card. Inspect the housing and mounting hardware before deployment. Choose a passage where people naturally cross in single file. A broad entrance with frequent simultaneous crossings is a poor candidate for dual PIR counting. The enclosure is intended for indoor use; avoid rain, condensation and locations exposed to cleaning sprays.

### Ceiling mounting

At 20°C, the guide gives the following reference widths:

| Height (m) | Width (m) |
| ---------: | --------: |
|        2.0 |      1.85 |
|        2.2 |       2.1 |
|        2.4 |       2.5 |
|        2.6 |       2.7 |
|        2.8 |       2.9 |
|        3.0 |       3.1 |

The guide also supplies piecewise equations: W = 1.625H − 1.40 for 2 ≤ H < 2.4; W = H + 0.10 for 2.4 ≤ H ≤ 3. The first equation gives 2.175 m at 2.2 m, while the table lists 2.1 m. Use the more conservative tabulated width and validate actual coverage. Do not extrapolate beyond the documented height range.

[Manufacturer reference: Ceiling installation constraints](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=30)

_Official user guide, page 30: placement restrictions and reference coverage._

Maintain at least 45 cm clearance from a wall, orient the device horizontally with the sensor facing downward, and avoid vents, windows and heat sources. Avoid doors that frequently swing through the sensing area. Remove the rear cover, mark the two mounting holes, install suitable plugs and screws, align the pedestrian direction arrow and refit the device. Check for concealed wiring and pipes before drilling.

[Manufacturer reference: Ceiling mounting sequence](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=31)

_Official user guide, page 31: ceiling mounting and wall placement considerations._

### Wall mounting

Install 1.2–1.3 m above the floor, using a passage narrower than 2.3 m. Avoid facing glass and locations with variable thermal conditions. Milesight recommends wall rather than ceiling mounting at ambient temperatures of 29–30°C. Secure the rear cover to the wall, observe its direction arrow, and attach the sensor. Verify the meaning of incoming and outgoing counts with a controlled walk test before connecting the dashboard.

[Manufacturer reference: Wall mounting](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=32)

_Official user guide, page 32: wall installation and accuracy limitations._

### Accuracy limitations

Side-by-side pedestrians may be counted as one. People separated by less than 50 cm can be merged or assigned the wrong direction. Very slow movement may be missed. Animals or other moving objects near the device may generate counts. Sudden temperature changes greater than 5°C can cause errors. These limitations make the VS350 unsuitable as the sole source of safety-critical occupancy or evacuation decisions. Use independent verification where an accurate absolute headcount matters.

## Quick start and NFC configuration

Remove the battery insulation sheet behind the rear cover to power the unit. Install Milesight ToolBox on an NFC-capable smartphone, enable NFC, select NFC mode and hold the phone's NFC antenna against the device. Read the configuration, make changes, write them and read again to confirm persistence. Remove thick phone cases if communication fails. Change the factory configuration password during commissioning.

[Manufacturer reference: NFC configuration](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=9)

_Official user guide, page 9: powering on and NFC access._

### LoRaWAN onboarding

Register the device EUI and matching credentials in the network server. Select OTAA for Milesight Development Platform; ABP is also supported for other compatible networks. Select the matching regional band and channel plan. For default Milesight US915/AU915 gateway settings the guide specifies channel indices 8–15. The default JoinEUI is `24E124C0002A0001`, application port 85, and supported LoRaWAN versions are 1.0.2 and 1.0.3. The device is fixed to Class A. Factory key conventions changed in Q4 2025; obtain the correct credentials for the actual unit and provision unique keys where possible. Do not expose keys in logs or screenshots.

[Manufacturer reference: Network setup](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=10)

_Official user guide, page 10: join mode and frequency configuration._

ADR allows the network to optimize radio parameters. If disabled, the configured spreading factor applies; higher SF increases airtime and energy use. Confirmed mode retries once if no acknowledgement arrives. OTAA rejoin mode uses LinkCheckReq to detect connectivity failure; its timing depends on whether the report interval exceeds 35 minutes. Avoid unnecessary confirmed messages and aggressive polling. Class A downlinks are normally delivered following an uplink, not at arbitrary times.

## Reporting and calibration

The default periodic interval is ten minutes. From Now On schedules reports relative to activation; On the Dot aligns them to clock boundaries and adds a timestamp. Periodic counts represent crossings during an interval; accumulated counts represent totals since reset. The accumulated values reset automatically at 65,535 even if scheduled reset is disabled. When scheduled reset is enabled the device sends the accumulated value before clearing it. Temperature reporting can be disabled independently of temperature alarms.

[Manufacturer reference: Reporting settings](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=15)

_Official user guide, page 15: report timing._

Hardware V3.x introduces mounting orientation, ceiling height and detection sensitivity settings. For wall mounting, the ceiling calibration parameters do not apply. For ceiling mounting enter the actual height, then test the initial sensitivity. Increase calibration tune for missed crossings and decrease it for repeated counts; the documented tune range is −2 to +2. Change one setting at a time and repeat the same walk test. Temperature calibration accepts one decimal place. Compare against a stable reference thermometer after allowing the device to acclimatize.

[Manufacturer reference: Calibration](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=20)

_Official user guide, page 20: mounting orientation and calibration interface._

### Thresholds and D2D

Periodic thresholds trigger once per reporting interval. Cumulative thresholds require accumulated reporting enabled; over-threshold mode triggers once, whereas multiple-trigger mode triggers at each multiple of the configured threshold. Temperature thresholds produce an alarm and release event; the guide also describes an automatic high-temperature alarm above 30°C even when the configurable threshold is disabled.

[Manufacturer reference: Threshold settings](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=22)

_Official user guide, page 22: counting thresholds._

The VS350 can act as a Milesight D2D controller. Match RX2 parameters and the D2D key with compatible agent devices. Configure a two-byte control command for entry, exit or counting threshold events. Enable LoRa uplink if the central system also needs the corresponding alarm. The guide notes that agent support for timed control is under development; verify compatibility before relying on it. D2D is not a replacement for independent safety controls.

[Manufacturer reference: D2D settings](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=24)

_Official user guide, page 24: D2D controller configuration._

## LoRaWAN payload integration

The protocol uses channel and type bytes followed by little-endian data. The default application port is 85. The following periodic fields are documented in guide pages 35–36.

| Channel/type (hex) |  Length | Meaning                                     |
| ------------------ | ------: | ------------------------------------------- |
| 01 75              |       1 | Battery percent                             |
| 03 67              |       2 | Signed temperature / 10 °C                  |
| 04 CC              |       4 | Accumulated in and out, two uint16 values   |
| 05 CC              |       4 | Periodic in and out, two uint16 values      |
| 0A EF              |       4 | Unix timestamp in seconds                   |
| 81 EE              |       1 | Detection sensitivity in dB                 |
| 84 CC              |       5 | Accumulated count alarm, counts plus status |
| 85 CC              |       5 | Periodic count alarm, counts plus status    |
| 20 CE              | 9 or 13 | Historical timestamp, format and counters   |

Official periodic example: `0175620367d00004cc0c00070005cc0100000081ee41` decodes to 98% battery, 20.8°C, accumulated in 12, accumulated out 7, periodic in 1, periodic out 0 and sensitivity 65 dB.

### Illustrative JavaScript decoder

The following original decoder covers the documented periodic and historical fields. It rejects unknown or truncated fields rather than silently interpreting them. Use Milesight's official decoder repository for full firmware-specific support, including startup and alarm packets.

```javascript
function decodeUplink(input) {
  const b = input.bytes;
  let i = 0;
  const data = {}, history = [];
  function need(n) { if (i+n>b.length) throw Error('Truncated field'); }
  function u8(){ need(1); return b[i++]; }
  function u16(){ return u8()+256*u8(); }
  function u32(){ return u16()+65536*u16(); }
  function s16(){ const n=u16(); return n>=32768?n-65536:n; }
  try {
    while(i<b.length){
      const c=u8(), t=u8();
      if(c===1 && t===0x75) data.battery=u8();
      else if(c===3 && t===0x67) data.temperature=s16()/10;
      else if(c===4 && t===0xcc){data.accumulated_in=u16();data.accumulated_out=u16();}
      else if(c===5 && t===0xcc){data.periodic_in=u16();data.periodic_out=u16();}
      else if(c===10 && t===0xef) data.timestamp=u32();
      else if(c===0x81 && t===0xee) data.sensitivity_db=u8();
      else if(c===0x20 && t===0xce){
        const h={timestamp:u32()}, mode=u8();
        if(mode!==0 && mode!==1) throw Error('Unknown historical format');
        h.periodic_in=u16(); h.periodic_out=u16();
        if(mode===1){h.accumulated_in=u16();h.accumulated_out=u16();}
        history.push(h);
      } else throw Error('Unsupported channel/type '+c+'/'+t);
    }
    if(history.length) data.history=history;
    return {data};
  } catch(e){return {errors:[e.message]};}
}
```

Do not add periodic and accumulated counts together. For a daily traffic report, sum distinct periodic records. An estimated net occupancy can be calculated from a known initial occupancy plus entries minus exits, but errors accumulate and multiple entrances must all be included. Preserve raw packets and timestamps for troubleshooting. Distinguish alarm packets from periodic records to avoid double-counting.

### Downlink examples

Send hex payloads on the configured application port. The following examples follow guide pages 39–45. Confirm the configuration through NFC or subsequent reporting before assuming success.

| Action                                           | Hex payload            |
| ------------------------------------------------ | ---------------------- |
| Reboot                                           | `ff10ff`               |
| Set reporting interval to 20 minutes             | `ff8e001400`           |
| Set accumulated reset interval to 5 minutes      | `ffa70500`             |
| Enable storage                                   | `ff6801`               |
| Enable retransmission                            | `ff6901`               |
| Enable temperature reporting                     | `ffaa01`               |
| Enable accumulated reporting                     | `ffa901`               |
| Temperature calibration −0.3°C                   | `ffab01fdff`           |
| Ceiling height 2 m, tune −1, sensitivity enabled | `ffac0114ff0100`       |
| Query documented historical time range           | `fd6c64735b637c885b63` |

The temperature alarm example in the guide uses three data bytes after `83 67`, although its table lists four. Do not assume the missing byte; confirm firmware behavior against the official decoder. The threshold configuration example uses `ff06dc96002c0100000000` for 15–30°C. Its numeric values are in tenths of a degree for this example. Test changes on a pilot device before fleet deployment.

## Historical data and time synchronization

Enable storage before relying on retransmission. The device stores counting data only, not a complete history of every sensor field. Synchronize the clock via ToolBox or a compatible network server using LoRaWAN 1.0.3 DeviceTimeReq. The network time mechanism does not configure the time zone. The guide describes resynchronization every five days. ToolBox can export at most the last 14 days, subject to the 1,000-record capacity. At ten-minute intervals, 1,000 records correspond to about 6.94 days of periodic samples, not a guaranteed 14-day history.

[Manufacturer reference: Storage settings](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=17)

_Official user guide, page 17: local storage and retransmission._

Retransmission depends on rejoin-mode connectivity detection and storage. Default retransmission spacing is 600 seconds; historical query spacing defaults to 60 seconds. Both are configurable within 30–1,200 seconds. Range enquiries return at most 300 records. A successful enquiry response is `fc6c00`; status 01 means invalid time range and 02 means no data. The guide's historical example `20ce4a7c5b6301070003004a003800` represents timestamp 1666939978, periodic in/out 7/3 and accumulated in/out 74/56. Deduplicate recovered records using device identity, sample timestamp and record type. A reboot during retransmission can cause records to be resent; another disconnect can change the recovery window. Do not assume storage provides lossless delivery.

## Maintenance and commissioning

Use ToolBox to save configuration templates for devices of the same model and frequency band. Export templates as JSON for controlled backup. Keep credentials out of shared templates. Obtain firmware from Milesight, select Upgrade in ToolBox and do not interrupt the process. Factory reset is available via ToolBox or by holding the internal reset button for more than ten seconds until the LED blinks quickly. Reset only after saving settings and planning re-enrollment.

[Manufacturer reference: Maintenance interface](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=26)

_Official user guide, page 26: upgrade and configuration backup._

Replace both batteries with fresh ER14505 Li-SOCl2 cells, observing polarity. Do not substitute alkaline cells. Remove batteries for extended storage and follow local disposal requirements.

[Manufacturer reference: Battery replacement](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf#page=33)

_Official user guide, page 33: battery access._

For commissioning, record device EUI, hardware and firmware versions, band, mounting orientation, height, passage width, temperature, report interval and sensitivity. Perform controlled entry and exit walks, then repeat with typical traffic and compare with independent manual counts. Calculate directional error separately as absolute count difference divided by observed crossings when the observed count is nonzero. Agree acceptance thresholds with the customer; the manufacturer does not provide a universal numeric accuracy guarantee in the supplied datasheet. Verify an actual uplink, a non-disruptive downlink, time synchronization and recovery from a planned network outage before handover.

## Troubleshooting

| Symptom                      | Checks and corrective action                                                |
| ---------------------------- | --------------------------------------------------------------------------- |
| NFC read fails               | Enable NFC, locate phone antenna, remove case, move phone away and retry    |
| No join                      | Verify band, channel mask, EUI, credentials and gateway coverage            |
| No downlink                  | Check port, Class A receive windows, server queue and RX2 settings          |
| Counts reversed              | Verify mounting arrow and controlled directional walk                       |
| Missed or duplicate counts   | Check pedestrian spacing, height, temperature and calibration tune          |
| Unexpected temperature alarm | Check ambient temperature above 30°C and threshold configuration            |
| Missing accumulated counts   | Enable accumulated reporting; inspect reset settings and rollover           |
| Historical gaps              | Verify storage, clock, rejoin mode and retention capacity                   |
| Excessive battery drain      | Inspect SF, reporting frequency, alarms, retransmissions and cell condition |
| D2D agent does not respond   | Check compatible agent, key, RX2 and command mapping                        |

## FAQ

**Does VS350 identify individual people?** No. It reports directional crossing counts, without image capture.

**Can it measure exact room occupancy?** Only indirectly through an externally maintained estimate; missed crossings and unmonitored entrances introduce drift.

**Can it be installed outdoors?** The IP30 enclosure and indoor application guidance do not support exposed outdoor installation.

**Does it require a gateway?** LoRaWAN reporting requires network coverage. Compatible D2D agents can receive direct commands without a gateway.

**Can the device report immediately?** Configured thresholds can generate alarm reports independently of periodic reporting. Ordinary periodic reports follow the configured interval.

**What is different in V3.x?** The V3.0 guide adds sensitivity reporting, multiple threshold triggers and mounting calibration, and revises the optimal temperature range to 15–30°C. Verify hardware revision before applying these settings.

### Official downloads and reference conflicts

* [VS350 official datasheet (PDF)](https://resource.milesight.com/milesight/iot/document/vs350-datasheet-en.pdf), pages 1–4.
* [VS350 official user guide V3.0 (PDF)](https://resource.milesight.com/milesight/iot/document/vs350-user-guide-en.pdf), pages 1–47.
* [Milesight official download center](https://www.milesight.com/iot/resources/download-center/).
* [Milesight official sensor decoders](https://github.com/Milesight-IoT/SensorDecoders).
* [Milesight support portal](https://support.milesight-iot.com).

The datasheet feature summary states up to four years of battery life, while its laboratory table gives 4.6–9.7 years under specified conditions. The ceiling coverage formula and table differ at 2.2 m. Wall width is expressed as less than 2.3 m in the datasheet and not exceeding 2.3 m in the guide; use the stricter limit. The temperature alarm field length conflicts with the example, as noted above. Earlier hardware revisions have different coverage and calibration behavior. Confirm these points with Milesight before procurement or deployment.

[Explore Milesight documentation](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
