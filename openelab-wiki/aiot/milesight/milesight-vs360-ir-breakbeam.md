---
description: >-
  Milesight VS360 IR breakbeam people counter technical guide with installation,
  LoRaWAN payload decoding, configuration and troubleshooting.
keywords:
  - Milesight VS360
  - IR breakbeam
  - people counter
  - LoRaWAN
  - bidirectional counting
  - foot traffic
  - NFC
  - ToolBox
  - D2D
  - payload decoder
  - battery powered
  - doorway sensor
  - historical data
  - occupancy analytics
---

# Milesight VS360 IR Breakbeam People Counter

**Source review date: 31 December 2026.**

No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

## Overview

The VS360 measures directional pedestrian traffic using an infrared beam between a master and a node mounted on opposite sides of a passage. Interruption of the optical path provides the counting signal. Unlike thermal sensors, this principle does not depend on the temperature of a pedestrian or clothing colour. It does not produce conventional camera images. It is suitable for controlled entrances, corridors and temporary retail locations where a simple battery-powered installation is desirable. It is not a substitute for a certified safety or emergency occupancy system.

[Manufacturer reference: Product overview](https://resource.milesight.com/milesight/iot/document/vs360-datasheet-en.pdf#page=1)

_Source: Milesight VS360 datasheet, p. 1._

## Specifications

| Parameter             | Specification                                                  |
| --------------------- | -------------------------------------------------------------- |
| Technology            | IR breakbeam, bidirectional                                    |
| Mounting height       | 0.7–1.2 m                                                      |
| Separation            | 1.2–3 m                                                        |
| Network               | LoRaWAN Class A, OTAA or ABP; Milesight D2D                    |
| Bands                 | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 |
| TX power              | 16 dBm at 868 MHz; 19 dBm at 470 MHz; 22 dBm at 915 MHz        |
| Sensitivity           | −137 dBm                                                       |
| Power                 | Two 2700 mAh ER14505 Li-SOCl2 cells per device                 |
| Master interface      | OLED, power button, internal reset button                      |
| Node interface        | LED, power button, range DIP switch                            |
| Dimensions            | 76 × 62 × 20 mm per unit                                       |
| Weight with cells     | Master 88.4 g; node 85 g                                       |
| Operating temperature | −20 to 50 °C                                                   |
| Humidity              | 0–95% non-condensing                                           |
| Protection            | IP30                                                           |
| Storage               | 1,000 entries                                                  |
| Mounting              | Adhesive or screws                                             |
| Approvals listed      | CE, FCC                                                        |

[Manufacturer reference: Dimensions](https://resource.milesight.com/milesight/iot/document/vs360-datasheet-en.pdf#page=4)

_Source: datasheet, p. 4._

The datasheet estimates master life at four years with SF7 and three years with SF10, using a ten-minute reporting interval, twelve working hours daily and 25 °C. The node is estimated at three years in high-traffic mode or four in low-traffic mode. These laboratory figures are not a service-life guarantee. Radio conditions, operating schedule and retransmissions affect consumption. Plan maintenance for both units, rather than assuming the master battery represents the whole installation.

## Hardware and preparation

The master handles configuration and displays counting, alignment and battery information. The node provides the opposing optical path and has a status LED. Check both units, back covers, adhesive and mounting hardware before travelling to the site. The V1.2 guide states that batteries are preinstalled. Remove the insulating sheets from both units before commissioning. Use only the specified lithium primary cells; do not substitute alkaline cells or recharge them. Replace cells together with fresh matching cells, observing polarity. Remove batteries for prolonged storage.

[Manufacturer reference: Hardware overview](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=6)

_Source: user guide, p. 6._

[Manufacturer reference: Buttons and dimensions](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=7)

_Source: user guide, p. 7._

[Manufacturer reference: Battery preparation](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=8)

_Source: user guide, p. 8._

## Installation and alignment

Choose a single-file passage where people normally cross the beam at a right angle. Avoid direct sunlight, glass reflections, nearby infrared transmitters and moving objects that could interrupt the beam. IP30 is not weatherproof. Measure the distance between the proposed mounting surfaces, not the nominal door width. Mount both units at the same height, between 0.7 and 1.2 m. The specified separation is 1.2–3 m. Set the node DIP to Short for distances up to 2 m, or Long above 2 m. Do not compensate for a poor site by exceeding the stated range.

For adhesive mounting, clean and dry a smooth, stable surface and allow 24 hours for adhesion. Use screws on unsuitable surfaces, checking for concealed services before drilling. Fix the node back cover first, attach the node and power it on. Temporarily position the master opposite it. Wake the screen and adjust the master until the alignment check mark appears. Mark the location, fix the back cover and attach the master. Verify alignment again after tightening or pressing the mount. Walk through in both directions and compare the display with the expected counts.

[Manufacturer reference: Site requirements](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=29)

_Source: user guide, p. 29._

[Manufacturer reference: Node mounting and range switch](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=30)

_Source: user guide, p. 30._

[Manufacturer reference: Master alignment](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=31)

_Source: user guide, p. 31._

### Counting limitations

Side-by-side pedestrians can register as one. Closely spaced people (under 20 cm apart) and walking speeds above 1.5 m/s may cause missed events. Raised objects and shopping carts can produce excess counts. Oblique crossings or crossings near the node can reverse the detected direction. These are documented limitations, not defects that a network decoder can correct. For a busy wide entrance, evaluate an overhead counter instead. A pilot should include representative traffic, not merely one person walking slowly through an empty doorway.

[Manufacturer reference: Removal and accuracy factors](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=32)

_Source: user guide, p. 32._

[Manufacturer reference: Additional accuracy factors](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=33)

_Source: user guide, p. 33._

## NFC configuration and LoRaWAN commissioning

Install Milesight ToolBox on an NFC-capable phone. Enable NFC, choose NFC mode and read the master. Remove a thick phone case if communication fails. Write the desired settings, then read them back. Change the factory password on first use. Keep credentials in a protected commissioning record rather than in the public Wiki.

[Manufacturer reference: NFC quick start](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=9)

_Source: user guide, p. 9._

Select the same regional band as the gateway. For the default Milesight US915/AU915 gateway setup the guide specifies channel indices 8–15; other networks may use another channel plan. Register the actual DevEUI and device-specific keys on the network server. OTAA is required for Milesight's cloud/platform connection. ABP is available but requires matching session parameters. The application port defaults to 85; the supported LoRaWAN versions are 1.0.2 and 1.0.3. Class A downlinks are received following uplinks, so configuration commands may not take effect immediately. Confirm the result by observing a subsequent report or reading the configuration locally.

[Manufacturer reference: Network configuration](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=10)

_Source: user guide, p. 10._

[Manufacturer reference: LoRaWAN settings](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=11)

_Source: user guide, p. 11._

Use ADR where appropriate for the installed radio environment. A high spreading factor increases airtime and energy consumption. OTAA rejoin mode uses network checks to detect disconnection; it is relevant to automatic historical retransmission. Confirmed reporting may add retries. Avoid enabling every reliability option without considering the network's airtime budget.

## Reporting, storage and schedules

The default reporting interval is ten minutes. From Now On mode schedules reports relative to configuration time; On the Dot mode aligns them with clock boundaries. For example, at 00:07 a ten-minute aligned schedule reports at 00:10, 00:20 and so on. Synchronize time before enabling historical storage. ToolBox can synchronize from the phone; a compatible network server can provide time using LoRaWAN 1.0.3 DeviceTimeReq. The guide specifies a five-day resynchronization cycle and notes that network synchronization does not configure the time zone.

[Manufacturer reference: General settings](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=14)

_Source: user guide, p. 14._

Periodic counters describe traffic during the reporting interval. Accumulated counters persist until reset and automatically reset at 65535 even when scheduled reset is disabled. A scheduled reset sends the accumulated value before clearing it. Do not sum accumulated readings as though each were a new interval. For occupancy estimates, use an independently established baseline plus directional differences, accounting for missing data, resets and other entrances. Never assume the estimated occupancy is exact.

Enable local storage if recovery is important. The device stores up to 1,000 records; at ten-minute intervals this is roughly 6.9 days of continuous reporting, assuming one record per interval. ToolBox export is limited to the most recent 14 days at most, and actual availability depends on stored records. Automatic retransmission requires storage and network-loss detection. The default retransmission interval is 600 seconds. Reboot during recovery can cause duplicate retransmissions; a second outage can change which records are recovered. Deduplicate by device and record timestamp, and retain original event time separately from receipt time.

Hibernate mode stops both counting and reporting during the configured period. Use it only when missing traffic is acceptable, such as a closed shop. It is not merely a display sleep mode. Choose high or low traffic counting mode according to the actual passage and verify accuracy after changes. Disable the OLED if not needed for routine operation.

[Manufacturer reference: Counting mode and threshold configuration](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=17)

_Source: user guide, p. 17._

## Thresholds and Milesight D2D

Periodic thresholds apply within the current interval; cumulative thresholds apply since the last reset. Configure the threshold and verify the event with controlled crossings. The VS360 can act as a D2D controller, sending a command directly to compatible Milesight agent devices without a gateway. Match the D2D key and RX2 parameters across participating devices. Configure a unique key and avoid default shared credentials. Entry, exit and threshold events can be assigned commands. If LoRa Uplink is disabled for an event, the server may not receive the corresponding alarm. The guide describes timed control but notes that agent support was still under development; verify compatibility before relying on it.

[Manufacturer reference: Threshold and D2D settings](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=18)

_Source: user guide, p. 18._

[Manufacturer reference: D2D event configuration](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=19)

_Source: user guide, p. 19._

[Manufacturer reference: Time synchronization](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=20)

_Source: user guide, p. 20._

## Uplink payload reference

The guide uses channel/type pairs followed by fixed-length data, with multibyte numeric values in little-endian order.

| Channel/type | Data bytes | Meaning                                           |
| ------------ | ---------: | ------------------------------------------------- |
| 01 75        |          1 | Master battery percent                            |
| 02 75        |          1 | Node battery percent, updated daily               |
| 04 cc        |          4 | Accumulated in/out, uint16 each                   |
| 05 cc        |          4 | Periodic in/out, uint16 each                      |
| 0a ef        |          4 | Unix timestamp, seconds                           |
| 84 cc        |          5 | Accumulated threshold alarm, final byte flag      |
| 85 cc        |          5 | Periodic threshold alarm, final byte flag         |
| 03 f4        |          2 | Abnormal condition code and alarm state           |
| 20 ce        |    9 or 13 | Historical record with timestamp and counter mode |

Abnormal condition codes: 0 counting anomaly, 1 node not responding, 2 misalignment. State 0 clears the alarm and 1 indicates an active alarm.

Example periodic packet from the guide: `01756202756205cc0900050004cc09000200`. Both batteries are 98%; periodic in/out are 9/5; accumulated in/out are 9/2. The numbers are decoded independently; the example does not establish that the interval and accumulated counts are logically consistent.

### Illustrative JavaScript decoder

This example handles periodic, alarm, historical and basic information fields. Unknown or truncated fields return an error rather than silently shifting the parsing offset. Adapt the return shape to your network server. For production, compare against the [official Milesight decoder repository](https://github.com/Milesight-IoT/SensorDecoders).

```javascript
function decodeUplink(input) {
  const b = input.bytes, data = {}, errors = [];
  let i = 0;
  const u16 = j => b[j] + 256*b[j+1];
  const u32 = j => u16(j) + 65536*u16(j+2);
  const hex = a => a.map(x=>x.toString(16).padStart(2,'0')).join('');
  const lengths = {'0175':1,'0275':1,'04cc':4,'05cc':4,'0aef':4,
    '84cc':5,'85cc':5,'03f4':2,'ff0b':1,'ff01':1,'ff16':8,
    'ff09':2,'ff0a':2,'ff0f':1,'fc6b':1,'fc6c':1};
  while(i < b.length) {
    if(i+2>b.length){errors.push('Truncated header');break;}
    const k=hex(b.slice(i,i+2)); i+=2;
    let n=lengths[k];
    if(k==='20ce') n=b[i+4]===0?9:b[i+4]===1?13:undefined;
    if(n===undefined || i+n>b.length){errors.push('Unknown or truncated '+k);break;}
    if(k==='0175') data.master_battery=b[i];
    else if(k==='0275') data.node_battery=b[i];
    else if(k==='0aef') data.timestamp=u32(i);
    else if(['04cc','05cc','84cc','85cc'].includes(k)) {
      const name=({'04cc':'accumulated','05cc':'periodic','84cc':'accumulated_alarm','85cc':'periodic_alarm'})[k];
      data[name]={in:u16(i),out:u16(i+2)};
      if(n===5) data[name].flag=b[i+4];
    } else if(k==='03f4') data.abnormal={code:b[i],active:b[i+1]===1};
    else if(k==='20ce') {
      const r={timestamp:u32(i),periodic_in:u16(i+5),periodic_out:u16(i+7)};
      if(n===13){r.accumulated_in=u16(i+9);r.accumulated_out=u16(i+11);}
      (data.history??=[]).push(r);
    } else data[k]=hex(b.slice(i,i+n));
    i+=n;
  }
  return errors.length?{data,errors}:{data};
}
```

Historical example `20ce4a7c5b6301070003004a003800` represents timestamp 1666939978, periodic 7/3 and accumulated 74/56. Threshold example `85cc0600000001` represents periodic in 6, out 0, alarm flag 1. Anomaly example `03f40001` indicates an active counting anomaly.

## Downlink commands

Use application port 85 unless changed. The following are guide-derived examples or direct encodings of its command table. Test on a spare device before bulk deployment.

| Hex              | Purpose                                        |
| ---------------- | ---------------------------------------------- |
| ff10ff           | Reboot                                         |
| ff28ff           | Request current information                    |
| ff8e001400       | Set reporting interval to 20 minutes           |
| f91000           | On the Dot mode                                |
| f91001           | From Now On mode                               |
| ffa601           | Enable scheduled accumulated reset             |
| ffed010c14       | Reset Sunday at 12:20                          |
| ffa801           | Clear accumulated in counter                   |
| ffa802           | Clear accumulated out counter                  |
| ff6801           | Enable storage                                 |
| ff6901           | Enable retransmission                          |
| ff6a005802       | Retransmission interval 600 s                  |
| ffa901           | Include accumulated values                     |
| fffd00           | Disable screen                                 |
| fffc02           | High traffic mode                              |
| fffc03           | Low traffic mode                               |
| ff75012805a4013f | Guide example: weekday hibernation 22:00–07:00 |
| fd6dff           | Stop historical query                          |

Historical range query `fd6c64735b637c885b63` requests timestamps 1666937700–1666943100. Reply `fc6c00` means success; result 01 means invalid time or range and 02 means no data. The guide limits a range request to 300 records. A point query can return the nearest record within one reporting interval. Historical retrieval interval defaults to 60 seconds; it differs from automatic retransmission.

## Maintenance and troubleshooting

Firmware upgrades are supported via Android ToolBox using official firmware. Maintain adequate battery power, avoid interrupting the process and verify the version afterwards. Save configuration templates for devices of the same model and frequency band only. Keep a record of site-specific settings and credentials. Factory reset is a last resort because network and application configuration may need restoration.

[Manufacturer reference: Firmware upgrade](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=24)

_Source: user guide, p. 24._

[Manufacturer reference: Configuration templates](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf#page=25)

_Source: user guide, p. 25._

| Symptom                         | Checks and corrective action                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------- |
| No display or LED               | Check insulating sheets, cell polarity, battery condition and power button procedure. |
| Misalignment alarm              | Confirm equal height, parallel orientation, range DIP and unobstructed optical path.  |
| Node unresponsive               | Check node power and alignment before investigating the gateway.                      |
| No network join                 | Verify region, channel plan, DevEUI, keys and gateway coverage.                       |
| No reports during certain hours | Inspect hibernate schedule and device time zone.                                      |
| Excess counts                   | Check carts, raised objects, reflections and traffic pattern.                         |
| Missed counts                   | Check close following, side-by-side traffic and walking speed.                        |
| Reversed counts                 | Test normal direction and oblique paths; check mounting orientation.                  |
| Historical duplicates           | Deduplicate recovered records by device and timestamp.                                |
| Downlink appears ineffective    | Wait for a Class A receive opportunity and read settings back.                        |

## Commissioning and acceptance

Record serial number, DevEUI, firmware, regional band, mounting height, separation, DIP position, alignment result and reporting schedule. Test at least a controlled series of entries and exits, then a representative busy period. Compare manual observations against both periodic and accumulated values. Define acceptable directional error with the customer before acceptance; the source does not supply a universal accuracy percentage. Test a blocked beam, verify alarm clearing after removing the obstruction, and confirm historical retrieval if enabled. Check the dashboard uses event timestamps and handles counter resets. Record both battery levels at handover. Recheck alignment after adhesive curing or maintenance.

## FAQ

**Can VS360 measure desk occupancy?** It counts passage events rather than detecting a stationary occupant. A desk sensor is more appropriate for individual workstation occupancy.

**Does it need a gateway?** LoRaWAN reporting needs a gateway and network server. Compatible D2D control can operate directly between devices.

**Can it count people outdoors?** The specified IP30 enclosure and direct-sunlight restriction make exposed outdoor installation unsuitable.

**Does hibernation preserve counts?** It stops counting and reporting while active; traffic during that period cannot be reconstructed from the device.

**Can two people walk through together?** Side-by-side passage may be counted as one, so assess the actual traffic pattern before deployment.

### Official downloads and reference conflicts

* [VS360 datasheet](https://resource.milesight.com/milesight/iot/document/vs360-datasheet-en.pdf)
* [VS360 user guide V1.2](https://resource.milesight.com/milesight/iot/document/vs360-user-guide-en.pdf)
* [Milesight official download centre](https://www.milesight.com/iot/resources/download-center/)
* [Official sensor decoders](https://github.com/Milesight-IoT/SensorDecoders)
* [Milesight technical support](https://support.milesight-iot.com)

The datasheet headline states up to three years of battery life, whereas its detailed laboratory table gives up to approximately four years in specific modes. The guide button table specifies five seconds for power switching, but its power preparation section says three seconds. Confirm the actual device response rather than assuming one timing applies to all revisions. The threshold example `ff06d496002c0100000000` encodes minimum 150 and maximum 300 as little-endian integers, while the accompanying text says 15 and 30; the guide does not explain a scaling factor. Do not use that example for production thresholds without manufacturer confirmation. The datasheet claims resistance to sunlight interference, but the installation guide explicitly requires avoiding direct sunlight; follow the installation restriction. The basic-information example includes hardware version channel `ff09` although the preceding table omits it. The factory-reset description refers to a blinking LED while the master button table describes screen frames; confirm the actual indication on your hardware.

Related: [Milesight hub](./) · [VS350 Dual PIR People Counter](https://wiki.openelab.io/aiot/milesight/milesight-vs350-dual-pir-people-counter) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
