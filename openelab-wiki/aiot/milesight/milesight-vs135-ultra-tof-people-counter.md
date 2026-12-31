---
description: >-
  Deploy and integrate the Milesight VS135 Ultra ToF people counter with
  installation planning, LoRaWAN payload examples, configuration and
  troubleshooting.
---

# Milesight VS135 Ultra ToF People Counter

**Source review date:** 31 December 2026.

The hardware specifications were checked against the manufacturer’s datasheet and the LoRaWAN user guide V1.4. No hardware testing was performed. Confirm the exact model, optical version and firmware before ordering or deploying.

## Overview

The VS135 uses second-generation time-of-flight (ToF) depth sensing and AI-based tracking for indoor pedestrian analytics. Rather than relying on conventional identifiable camera images for counting, it measures distance and tracks movement through configured lines and regions. Milesight specifies accuracy of up to 99.8%; this is a manufacturer claim, not a guaranteed result at every installation. Typical deployments include retail entrances, airport corridors, supermarkets and commercial buildings. Choose the optical version and communications interface independently before ordering.

## Model selection and technical specifications

| Parameter                     | Standard optics | High-ceiling optics |
| ----------------------------- | --------------- | ------------------- |
| Horizontal field of view      | 98°             | 60°                 |
| Vertical field of view        | 80°             | 45°                 |
| Distance measurement accuracy | ±3.5 cm         | ±6.5 cm             |
| Detection distance            | 0.5–3.5 m       | 2–6.5 m             |
| Maximum installation height   | 3.5 m           | 6.5 m               |
| Maximum tilt                  | 15°             | 10°                 |

| Connectivity   | Model                | Integration                                   |
| -------------- | -------------------- | --------------------------------------------- |
| Ethernet / PoE | VS135-P              | 10/100 Mbps, HTTP(S), MQTT(S), BACnet/IP, CGI |
| Cellular       | VS135-L08EU          | LTE Cat 4, nano SIM, HTTP(S), MQTT(S), CGI    |
| Wi-Fi HaLow    | VS135-HL-868M/915M   | IEEE 802.11ah STA, HTTP(S), MQTT(S), CGI      |
| LoRaWAN        | VS135-470M/868M/915M | OTAA or ABP, Class C                          |

The cellular model supports LTE bands B1/B3/B7/B8/B20/B28, WCDMA B1/B8 and GSM B3/B8. HaLow frequency ranges are 863.5–867.5 MHz and 902.5–927.5 MHz, depending on variant. The LoRaWAN regional plan must match the network server and local regulations; do not select a model solely from the nominal frequency in its name.

All models provide a 2.4 GHz Wi-Fi configuration access point. This is not equivalent to Wi-Fi HaLow backhaul. PoE is supported by VS135-P using 802.3at PoE+; DC 12 V/2 A is the listed alternative. The cellular, Wi-Fi HaLow and LoRaWAN versions use DC 12 V/2 A. Standard/high-ceiling maximum power respectively is 17/24 W for PoE, 17/22 W for cellular and 15/20 W for HaLow and LoRaWAN. The enclosure measures 200 × 35 × 85 mm, is rated IP40, and is specified for −20 to 50 °C and 0–95% non-condensing humidity. It is an indoor device.

The datasheet lists up to four bidirectional lines and four detection regions, with up to ten decagons per region. It also lists group counting, child/adult differentiation, staff detection, occlusion detection, motion and dwell heat maps, and local storage of up to one million records. Shopping-cart fill-level detection is listed for PoE, cellular and HaLow, not LoRaWAN. Stitching limits are eight devices for PoE and four for the other variants. Confirm firmware support before relying on any advanced feature.

## Hardware and installation planning

See the [datasheet’s coverage and dimensional drawings](https://resource.milesight.com/milesight/iot/document/vs135-datasheet-en.pdf#page=5) and the [LoRaWAN guide’s mounting instructions](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=15).

The LoRaWAN guide identifies the ToF sensor, RGB indicator, DC input and reset/Wi-Fi button. Holding the button for more than three seconds toggles configuration Wi-Fi; holding it for more than ten seconds initiates factory reset. Avoid an accidental reset during routine access-point activation. Blue indicates Wi-Fi enabled and green indicates disabled in normal operation.

### Coverage calculations

The monitored area is the full field of view; the usable detection area at pedestrian height is smaller. For a target height h, ceiling height H and field-of-view angles α and β, the guide gives the approximate dimensions:

```
length = 2 × tan(α/2) × (H − h + 0.05)
width  = 2 × tan(β/2) × (H − h + 0.05)
```

The 0.05 m term represents the mounting offset. Use degrees for the angles or convert to radians in software. For standard optics at 3 m and target height 1.75 m, the datasheet lists 6.90 × 5.03 m monitored area but only 2.99 × 2.18 m detection area. At 6.5 m with high-ceiling optics, the listed detection area is 5.54 × 3.98 m. Do not design a counting line using the larger floor footprint.

For a 6 × 3 m space, the guide illustrates a four-device arrangement at 3 m. Treat this as an initial layout, not a proof of full coverage: two nominal 2.99 m spans total 5.98 m before overlap. Verify edge coverage and stitching overlap on site.

### Site survey and mounting

Avoid reflective glass, mirrors, direct infrared sources at 940 nm, obstructions and swinging doors within the counting area. Keep a clear radius of 50 cm in front of the sensor. For normal imaging, the guide specifies wall clearances greater than 50 cm and 60 cm along the two illustrated axes, increasing the second clearance to 75 cm for dark floors. If a swinging door must remain closed, position the sensor on the opposite side at least 40 cm from its movement path. Use qualified installation personnel and suitable fixings for the ceiling material.

Remove side covers, mark the mounting holes, fit appropriate anchors, route the cables through the rubber sleeve, secure the device, replace covers and remove the protective lens film. Check the dashboard preview before accepting the installation. The guide's standard ceiling procedure specifies a flat ceiling thicker than 30 mm and four 4 mm holes; confirm suitability for the actual substrate.

## First-time configuration

These steps follow the LoRaWAN guide. See its [Web Configuration chapter](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=18) for screen references. Use the guide for your variant for other interfaces.

Connect to the access point named `People Counter_XXXXXX` (check the label) and browse to `192.168.1.1`. Activate the device with a unique 8–63 character password containing upper- and lowercase letters, numbers and special characters. Set recovery questions, log in as `admin`, and configure a separate strong WLAN password. Five failed logins trigger a ten-minute lockout. Disable the configuration access point when not needed, subject to your maintenance plan.

Set device time and timezone before collecting production data. Confirm installation height, preview quality and orientation. Use the live dashboard to verify that a pedestrian is tracked consistently from approach through departure.

## Counting rules and analytics

See the [LoRaWAN guide’s counting configuration screens](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=22) and [stitching instructions](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=48).

### Line crossing

Configure a line across the actual pedestrian route, within the usable detection region. Set its direction so entry and exit correspond to the building's operational definition. Test one person entering, one leaving, simultaneous movement, a person stopping on the boundary and a person turning back. U-turn filtering can suppress redundant crossing events; test this against the business definition of a visit. Do not treat line crossing counts as instantaneous occupancy without a defined initial occupancy and reconciliation process.

### Regional occupancy and dwell time

Use regions for queues, waiting areas and local occupancy rather than cumulative entrance traffic. Select boundaries that exclude nearby corridors when those pedestrians should not contribute. Dwell-time reporting supports distribution analysis; choose bins appropriate to the process being measured. For a checkout queue, evaluate whether the measured region includes the full queue when demand peaks.

### Attribute recognition and heat maps

Child/adult differentiation and staff detection change the meaning of reported counts. The guide notes that counter uplinks can exclude children and staff when the corresponding recognition functions are enabled. Group counting replaces individual accumulated and periodic counters with group counters. Document the selected mode in the downstream data model. Heat maps represent movement or dwell distribution; they are not a substitute for calibrated absolute occupancy measurements.

### Multi-device stitching

For wide entrances, use supported master/subordinate stitching instead of independently summing overlapping fields. Survey mounting positions and coordinate orientation, configure device positions in the common coordinate system, and validate crossings at the seam. Verify that reports originate from the intended master device and that a single pedestrian is not counted twice. The datasheet specifies different stitching limits by interface variant.

## Communications and integration

The supplied V1.4 guide describes LoRaWAN configuration and payloads in detail. It does not establish the complete HTTP, MQTT, CGI or BACnet object schema for the other models. Obtain the variant-specific integration documentation from Milesight before implementing those interfaces.

See the [LoRaWAN settings screens](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=59) and [packet definitions](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf#page=75). For LoRaWAN, register the device EUI and unique application key on the network server, select the correct regional frequency plan, choose OTAA where possible, and configure reporting interval and rejoin behavior. The guide requires OTAA for the Milesight Development Platform. Use unique keys rather than published defaults. For a Milesight gateway using the documented US915 channel arrangement, the guide gives channels 8–15 as an example; match the actual gateway configuration rather than applying this universally. Class C operation requires continuous power.

### Uplink example and decoder

The guide's periodic packet example begins with `03d205000000 04d203000000`. Each of these fields contains a channel, type and four-byte little-endian unsigned count. Channel `03`, type `d2`, represents line 1 accumulated entries (5); channel `04`, type `d2`, represents accumulated exits (3). The following JavaScript is an illustrative partial decoder for those two fields only, not a full production decoder. It deliberately rejects unknown fields rather than guessing their lengths.

```javascript
function decodeLine1(bytes) {
  const result = {};
  for (let i = 0; i < bytes.length;) {
    if (i + 6 > bytes.length) throw new Error('Truncated field');
    const channel = bytes[i++], type = bytes[i++];
    if (type !== 0xd2 || ![3, 4].includes(channel)) {
      throw new Error('Unsupported field');
    }
    const value = (bytes[i] | bytes[i+1]<<8 |
      bytes[i+2]<<16 | bytes[i+3]<<24) >>> 0;
    i += 4;
    result[channel === 3 ? 'line1In' : 'line1Out'] = value;
  }
  return result;
}
// decodeLine1([3,210,5,0,0,0,4,210,3,0,0,0])
// {line1In: 5, line1Out: 3}
```

The example output was checked in JavaScript using the documented bytes. Implement the remaining periodic, trigger, alarm and historical fields using chapter 5 of the official guide. Do not confuse accumulated counters with interval counters. Store device identity, line ID, timestamp, counting mode and payload type alongside the values. Deduplicate retransmitted records and handle resets explicitly.

### Downlink examples

| Purpose                         | Hex payload | Meaning                   |
| ------------------------------- | ----------- | ------------------------- |
| Enable periodic counting report | `ff4301`    | Enable                    |
| Enable trigger report           | `ff4401`    | Enable                    |
| Set reporting interval          | `ff47b004`  | 1200 seconds (20 minutes) |
| Enable retransmission           | `ff6901`    | Enable                    |
| Reboot                          | `ff10ff`    | Restart device            |

The guide documents reboot on p. 89 and the 20-minute interval on p. 90. The enable examples follow the command definitions on p. 89. Send commands only to the intended device, verify configuration afterward, and avoid rebooting during production reporting periods.

## Reports, maintenance and commissioning

Reports can include line crossings, regional counts, dwell time and heat maps. The guide describes CSV export of up to one million records per file; regional searches can retrieve up to 20,000 records at once. Reports are available in master and standalone modes. Verify device time before comparing reports to network-server data. Video validation is a separate feature from normal depth-based counting; review privacy and authorization requirements before enabling it.

For commissioning, record the model, firmware, mounting height, network settings, line direction and recognition modes. Compare observed entries and exits against device reports over representative traffic conditions. A useful engineering acceptance metric is absolute count error divided by manually observed count, separately for each direction; define a minimum sample size and acceptance threshold before testing. Revalidate after moving the sensor or changing counting rules.

## Troubleshooting

| Symptom                    | Checks and corrective action                                                        |
| -------------------------- | ----------------------------------------------------------------------------------- |
| Cannot access web GUI      | Check power, AP indicator, correct SSID and local IP; avoid holding reset too long. |
| No LoRaWAN join            | Check EUI, key, regional plan, gateway coverage and join mode.                      |
| Counts reversed            | Verify line orientation and test both directions.                                   |
| Missed tall pedestrians    | Check minimum sensing distance and actual mounting height.                          |
| Unstable depth preview     | Inspect obstructions, reflective surfaces, IR interference and noise filtering.     |
| Double counts at seam      | Review stitching positions and master configuration.                                |
| Unexpected low counts      | Check staff/child exclusion, group counting and U-turn filtering.                   |
| Missing historical records | Verify device clock, reporting settings, retransmission and server deduplication.   |
| PoE device restarts        | Verify PoE+ power budget, cabling and maximum consumption for the optical version.  |

## FAQ

**Can VS135 operate in darkness?** Yes, the manufacturer specifies active ToF sensing in low-light and dark environments. Avoid competing infrared sources.

**Is VS135 suitable outdoors?** No. The supplied guide specifies indoor use and the datasheet lists IP40.

**Does every model support BACnet/IP?** No. The datasheet lists native BACnet/IP for the PoE version.

**Does the high-ceiling version have wider optics?** No. Its field of view is narrower, with a longer specified sensing range.

### Official downloads and reference conflicts

* [VS135 official datasheet](https://resource.milesight.com/milesight/iot/document/vs135-datasheet-en.pdf)
* [VS135 official user guide V1.4](https://resource.milesight.com/milesight/iot/document/vs135-user-guide-en.pdf)
* [Milesight VS135 product page and variant downloads](https://www.milesight.com/iot/product/lorawan-sensor/vs135)

The datasheet specifies ±6.5 cm measurement accuracy for high-ceiling optics, while the guide's installation-height example uses a 0.035 m error term for both versions. Using the datasheet high-ceiling error gives a more conservative illustrative minimum of 1.8 + 2 + 0.065 = 3.865 m instead of the guide's 3.835 m. Confirm the appropriate installation margin with Milesight. The datasheet coverage table also lists a repeated 6.35 m monitored length at 5.5 and 5.7 m high-ceiling mounting heights; do not silently correct the published value. Verify the actual coverage with the manufacturer. The supplied guide's detailed communications scope is LoRaWAN; variant-specific protocol documentation is needed for other interfaces.

Related: [Milesight documentation hub](./) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
