---
description: >-
  Milesight EM300-ZLD LoRaWAN zone water-leak sensor guide: 3 m sensing cable
  installation, trigger-condition conflicts, 5 mm versus 3 cm rules,
  non-extendable connector, 2,800-record history, payload,
keywords:
  - Milesight EM300-ZLD
  - EM300-ZLD datasheet
  - EM300-ZLD user guide
  - EM300-ZLD payload
  - zone leak sensor
  - LoRaWAN water leak cable
  - sensing cable leak detection
  - EM300-ZLD installation
  - EM300-ZLD downlink commands
  - EM300-ZLD battery life
  - EM300-ZLD history data
  - water leakage alarm
  - Milesight ToolBox NFC
  - FPort 85 payload decoder
  - basement flood detection
  - Milesight D2D
---

# Milesight EM300-ZLD Zone Leak Sensor: Cable Installation, Payload, Alarms and Extension Limits

{% hint style="info" %}
**The Milesight EM300-ZLD is a Class A LoRaWAN zone leak sensor built around a 3 m conductive sensing cable made of PE and steel wire. The cable detects liquid along a route or around a pipe but does not report where on the cable the leak occurred. Milesight’s datasheet states a 5 mm liquid level, while the user guide requires a soaking length of at least 3 cm and a depth of at least 1 mm; the manual also says the single-connector cable cannot be extended, despite retailer workbook listings for extension cables. This page flags those conflicts and reproduces the installation, payload, downlink and history rules.**
{% endhint %}

### What the EM300-ZLD is — and what it is not

The **Milesight EM300-ZLD** extends leak detection from a single point to a **zone**. The sensing element is a long, flexible cable containing two conductive paths in a polyethylene jacket with steel wire. When conductive liquid bridges the two sensing wires—Milesight’s user guide specifies **soaking length ≥ 3 cm and depth ≥ 1 mm**—the device reports `05 00 01` and can raise a LoRaWAN alarm or send a two-byte Milesight D2D command. The standard sensing cable is **3 m** and can be customized.

The ZLD transceiver is the same IP67 LoRaWAN housing used by the SLD, with temperature and humidity sensors, a 4000 mAh ER18505 Li-SOCl₂ battery, NFC, 2,800-record storage, retransmission, retrievability and D2D. It is the correct device for a pipe chase, a basement wall, a low perimeter, a plant-room floor or an equipment trench where water can appear anywhere along a route. It is not the right device when the exact leak location matters: the payload is a zone state, not a distance or cable position.

**What it is not.**

* **Not a locating cable.** It says “liquid is somewhere on this sensing route,” not “the leak is 1.7 m from the connector.” Use multiple shorter cables, mapped zones or separate point probes if location is required.
* **Not a point probe.** A 3 m cable covers a route, but a puddle away from the cable will not trigger it. The cable must pass through the likely water path.
* **Not a printed-area membrane.** MLD covers a flat area; ZLD covers a line/pipe/route. The sensing physics is conductive, but the geometry and installation are different.
* **Not a permanently immersible cable assembly.** The transceiver is IP67. The user guide emphasizes keeping the connectors away from water and drying the cable after a leak; do not treat the whole cable as a submersible permanent installation.
* **Not an extension-ready bus.** The standard cable has one connector, and the user guide says additional cables cannot be connected to extend the detection length. The workbook's extension-cable listings conflict with that statement and require written confirmation.
* **Not a chemical compatibility guarantee.** It detects conductive liquid, not every industrial fluid. Confirm the medium and clean the cable after exposure.

### Order codes, box contents and accessories

| Item                 | Documented detail                                                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model                | Milesight EM300-ZLD zone leak detection sensor with embedded temperature and humidity                                                                    |
| Retailer SKU         | `MIL-EM300-ZLD`; workbook price **€103.41 incl. VAT** (IoT-Shop snapshot, 18 December 2026)                                                              |
| Frequency variants   | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4; confirm the label                                                                 |
| Packing list         | 1 × EM300-ZLD device including sensing cable; 2 × wall mounting kits; 2 × screw caps; 1 × quick guide; 1 × warranty card                                 |
| Sensing cable        | Standard **3 m**, customizable; two black sensing wires with polyethylene and steel wire; yellow and black; one connector                                |
| Transceiver          | 105.6 × 85.3 × 27 mm; ABS + PC flame-retardant housing, white; IP67                                                                                      |
| Installation         | Transceiver: wall screw, 3M tape or cable ties. Sensing cable: cable clips/ties on floors, walls or pipes; 3M tape listed in the datasheet for the cable |
| Configuration        | NFC via Milesight ToolBox; FPort 85 downlinks                                                                                                            |
| Battery              | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh version optional                                                                                                 |
| Manufacturer page    | ZLD and SLD share the live `em300-sld-zld` product page; no standalone ZLD page was found                                                                |
| Workbook accessories | `EM300-ZLD-3m-extension-Cable` — €35.58; `MIL-EM300-ZLD-010m Leakage Cable` — €121.26; both are unverified workbook/catalog rows                         |

The box does not include cable clips or pipe ties, even though the installation method requires them. Budget for clips suitable for the cable diameter, UV-resistant ties, a drip loop and a route that does not expose the connector to standing water. Do not substitute metal ties or wrap the cable in metal foil: the user guide warns that metal can interfere with detection.

### Specifications

| Parameter              | EM300-ZLD figure                                                                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wireless technology    | LoRaWAN 1.0.2 / 1.0.3 and Milesight D2D; internal antenna                                                                                                |
| LoRaWAN class          | Class A, OTAA or ABP; confirmed mode may retry once if no ACK                                                                                            |
| Frequency bands        | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                                                           |
| Tx power               | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz                                                                                                  |
| Receiver sensitivity   | −137 dBm at 300 bps                                                                                                                                      |
| Leakage detection      | Conductive liquid bridging two sensing wires in a sensing cable                                                                                          |
| Datasheet trigger      | **When liquid level reaches 5 mm**                                                                                                                       |
| User-guide trigger     | **Soaking water length ≥ 3 cm and depth ≥ 1 mm**                                                                                                         |
| Sensing cable          | **3 m** standard, customizable; PE + steel wire, yellow and black; one connector                                                                         |
| Cable extension        | User guide: **does not support connecting additional sensing cables to extend length**; purchase a custom length or a cable with connectors on both ends |
| Temperature            | −30…+70 °C; ±0.3 °C from 0…+70 °C, ±0.6 °C from −30…0 °C; 0.1 °C resolution                                                                              |
| Humidity               | 0–100 % RH; ±3 % RH from 10–90 %, ±5 % RH outside that span; 0.5 % RH resolution                                                                         |
| Local storage          | **2,800 history entries**; data retransmission and retrievability supported                                                                              |
| Alarms                 | Temperature threshold; water leakage; low battery; D2D controller                                                                                        |
| D2D                    | Controller; default key is the legacy Milesight ASCII key; temperature and leak events                                                                   |
| Power                  | 1 × 4000 mAh ER18505 Li-SOCl₂; 8000 mAh option listed                                                                                                    |
| Datasheet battery life | **>10 years at SF7**; **5.6 years at SF10 EU868**; **4.1 years at SF10 US915**, at 10-minute interval plus 24 triggers/day and 25 °C                     |
| Operating environment  | −30…+70 °C; 0–100 % RH non-condensing                                                                                                                    |
| Enclosure              | Transceiver IP67; ABS + PC flame-retardant housing; sensing cable PE + steel wire                                                                        |
| Approvals              | CE, FCC, ISED, RCM, Telec, ICASA; RoHS                                                                                                                   |
| Dimensions             | Transceiver 105.6 × 85.3 × 27 mm; cable drawing in the user guide                                                                                        |

The trigger conflict matters more than it first appears. A 3 m cable lying on a floor may have a 1 mm water depth yet fail to wet 3 cm of cable if it lies in a straight line across a puddle. On a pipe wrapped in a helix, a small leak can run along several centimetres of jacket. The correct test is the actual cable orientation and medium, not a single datasheet number.

![Milesight EM300-ZLD zone leak sensor with sensing cable](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-rope-type-front-small.png)

_The ZLD transceiver and its yellow/black sensing cable. The cable is a conductive zone element, not a locating cable or a point probe. Image: Milesight._

![EM300-ZLD cable and connector](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-rope-type.png)

_The standard cable has a connector at one end and a 3 m sensing route. The manual says it cannot be extended by daisy-chaining, so plan the route length before ordering. Image: Milesight._

![SLD probe versus ZLD cable comparison](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-types.jpg)

_The ZLD covers a zone along a cable, while the SLD detects only at its probe. Milesight does not claim that ZLD can identify the exact leak point along the cable. Image: Milesight._

![EM300-ZLD sensing cable installation on floor, wall or pipe](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-installation.png)

_Fix the cable with cable clips or ties, avoid glue and metal wrapping, and keep connectors out of water. On pipes, wrap without twining or piling the cable on itself. Image: Milesight._

![EM300-ZLD leak and temperature alarms](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-alarms.jpg)

_The ZLD reports leak state, temperature and humidity and can generate a threshold alarm. The cable detects presence in a zone, not the exact position. Image: Milesight._

![EM300-ZLD D2D alarming to a controller](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-d2d-alarming.jpg)

_In D2D mode the ZLD can send a two-byte command to a compatible Milesight device without a gateway. A leak event uses event byte `03`; a no-leak event uses `04`. Image: Milesight._

![EM300-ZLD stored leak history](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-historial-daa.jpg)

_Each `20 ce` history record carries a Unix timestamp, temperature, humidity and leak state. Storage holds 2,800 records and is queried with `fd 6b`/`fd 6c`. Image: Milesight._

![EM300-ZLD IP67 transceiver and cable maintenance](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-ip67.jpg)

_The transceiver is IP67, but the cable connector must be kept away from water. Clean the cable with alcohol or soapy water and hang it to dry after removal. Image: Milesight._

![EM300-ZLD long battery life and NFC setup](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/em300-sld-zld/leak-detection-sensor-long-battery-life.jpg)

_Battery life is quoted for a 10-minute interval and 24 triggers per day; a busy or poorly covered route will use more energy. Configure the sensor by NFC before sealing the enclosure. Image: Milesight._

### Retailer listing and procurement (18 December 2026)

The OpenELAB workbook lists **`MIL-EM300-ZLD` at €103.41 including VAT**. The listing is a single IoT-Shop row and the workbook marks the official page as shared with SLD. Confirm model, band, cable length, connector type and battery capacity. The standard product includes a 3 m sensing cable; a site needing 10 m should not assume the supplied unit can be extended with a loose connector.

The workbook also lists two cable accessories:

| Workbook row                   | Listed price | Procurement caveat                                                                                                                     |
| ------------------------------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `EM300-ZLD-3m-extension-Cable` | €35.58       | Retailer title says “extension cable”; the user guide says the device cable does not support extension with additional cables          |
| `MIL-EM300-ZLD-010`            | €121.26      | Described as a 10 m leakage cable; exact connector arrangement and whether it is a replacement cable are not confirmed by the workbook |

Ask the seller in writing whether either accessory attaches to the ZLD's one connector, whether it replaces the supplied cable, and whether the device firmware/hardware revision supports the change. Do not order an extension cable on the assumption that a second connector will simply chain; the official manual says the opposite.

### Cable routing, installation and maintenance

The sensing cable is a **zone detector**. It must run through the area where water will travel or collect: along a basement wall at floor level, around the base of a pump, across the low point of a plant room, around a pipe flange or under a valve. It does **not** pinpoint the location of the leak. If the alarm says `Leaked`, the operator knows the cable zone is wet and must inspect the whole route.

**Floors and walls.** Lay the cable in contact with the surface, without gaps, and fix it tightly with cable clips. Do not use glue, because glue can damage the cable jacket and change sensitivity. Do not wrap the cable with metal tape or metal conduit; the guide warns that metal objects interfere. Route away from foot traffic, sharp edges, heavy rolling loads and places where objects can drop on it. Keep it away from air-conditioning outlets and persistently damp places that could cause nuisance alarms.

**Pipes.** Wrap the cable around the pipe and secure it with cable ties. The manual says the cable must not be twined or accumulated on itself. A neat helix with turns separated is the intended form; a tangled bundle can trap water, creating a long alarm after the pipe has dried. If the pipe is hot, check that the cable's operating temperature and jacket are suitable; do not wrap a steam line whose surface exceeds the cable rating.

**Connector and transceiver.** Connect the cable to the ZLD, tighten the connector and route a drip loop so water cannot run down the cable into the electronics. Keep connectors away from water and above the likely flood line. Mount the transceiver on a wall with a clear LoRaWAN path; an IP67 housing inside a metal cabinet can lose the radio link even when the leak detection works. The transceiver can be fixed with wall screws, 3M tape or cable ties.

**Test before handover.** Set the report interval to one minute, wet a cloth and lay it across at least 3 cm of cable for more than one minute. Confirm the state changes to **Leaked**. Remove the cloth, dry the cable and confirm **No leak** after more than one minute. The user guide specifically recommends using enough water and waiting long enough. Test at the farthest end of the cable as well as near the connector; a break or a poor connection can make a remote section insensitive.

**Cleaning and reuse.** After a leak, disconnect the cable from the device, dry it, and inspect for cuts, crushed sections or contamination. The guide recommends cleaning with alcohol or soapy water and hanging the cable to dry. Do not scrape the jacket or use a high-pressure jet that forces water into the connector. The cable can be reused if the conductors are intact. Label each cable end and record which route it covers, especially when several ZLDs monitor adjacent zones.

**Do not extend without written confirmation.** The manual says the standard single-connector cable cannot be extended by connecting additional sensing cables. It suggests contacting Milesight for a custom length or purchasing a sensing cable with connectors on both ends to replace the default. That wording suggests a replacement cable, not a chain of extension pieces. If the seller supplies a 3 m extension accessory, confirm the connector count and whether the device supports it before installation. A mechanical fit alone is not proof that the electrical path is valid.

### Configuration decisions before you join

1. **Set the reporting interval.** The user guide lists **10 minutes** as the default and allows **1–1,080 minutes**. A 10-minute report is sensible for a flood-prone route; a longer interval reduces battery use but delays non-alarm periodic state. `ff 03` accepts seconds.
2. **Enable leak alarms and repeats.** `ff 06 11…` enables alarm reporting; bytes 6–7 set the interval in seconds and bytes 8–9 the repeat count. The manual example is 60 s and 2 reports. A leak event is short (`05 00 01`), while periodic state is part of the sensor frame.
3. **Choose whether temperature alarms are useful.** The ZLD has temperature and humidity. Temperature threshold and alarm enable share `ff 06`, distinguished by byte 1; do not treat a configured threshold as a certified heat alarm.
4. **Enable storage and retransmission if the route is critical.** `ff 68 01` stores periodic data; `ff 69 01` retransmits after outage. Storage holds 2,800 records and increases battery consumption.
5. **Synchronise time.** History carries Unix timestamps. ToolBox can set time and time zone; LoRaWAN 1.0.3 `DeviceTimeReq` can get UTC but not the local time zone. Verify a stored record.
6. **Configure D2D only after the zone is mapped.** The leak event is `03`, no leak `04`; temperature trigger/release are `01`/`02`. Use a site-unique key and test the agent action.
7. **Map the cable zone in the asset record.** Record the start point, end point, length, loop/helix layout, connector position and nearest reference. Because the payload does not locate the leak, the response team needs the route drawing.

### Payload and worked decodes

The ZLD uses the same LoRaWAN application channels as the SLD. FPort 85 is used for uplinks and downlinks.

| Item              | Channel | Type | Bytes | Decode                                                                   |
| ----------------- | ------- | ---- | ----- | ------------------------------------------------------------------------ |
| Battery           | `01`    | `75` | 1     | UINT8 percent; `64` = 100 %                                              |
| Temperature       | `03`    | `67` | 2     | INT16 / 10 °C                                                            |
| Humidity          | `04`    | `68` | 1     | UINT8 / 2 %RH                                                            |
| Water leakage     | `05`    | `00` | 1     | `00` no leak; `01` leaked                                                |
| Temperature alarm | `03`    | `67` | 2     | Current temperature when threshold alarm is enabled                      |
| Low-battery alarm | `01`    | `75` | 1     | `01` = 1 %                                                               |
| History record    | `20`    | `ce` | 8     | Unix timestamp UINT32; temperature INT16/10; humidity UINT8/2; leak byte |

**Periodic dry frame.** `03671001046871050000` decodes as:

* `03 67 10 01` → `0x0110` = 272 → **27.2 °C**
* `04 68 71` → 113 / 2 = **56.5 %RH**
* `05 00 00` → **no leak**

**Leak alarm.** `050001` means the sensing cable is wet. It does not contain a cable position or a distance.

**Battery frames.** `017564` = 100 %; `017501` = low-battery alarm at 1 %. Battery is reported on join and approximately every six hours.

**Historical record.** `20ce0d755b6308015700` decodes as:

* timestamp `0d 75 5b 63` → **1666938125 s** (28 October 2022 06:22:05 UTC)
* temperature `08 01` → 264 / 10 = **26.4 °C**
* humidity `57` → 87 / 2 = **43.5 %RH**
* leak byte `00` = **no leak**

If the cable was wet, byte 8 is `01`. The ZLD's history includes T/RH, unlike MLD’s fixed `000000` placeholder. Because the leak could have occurred anywhere on the cable, history tells when the zone was wet but not where.

### Downlink command reference

All commands use FPort 85. General and history commands follow the EM300 family.

| Function                | Command / field                    | Notes                                                                    |
| ----------------------- | ---------------------------------- | ------------------------------------------------------------------------ |
| Reboot                  | `ff10ff`                           | Use during a maintenance window                                          |
| Collect interval        | `ff02b004`                         | UINT16 seconds; `b004` = 1200 s                                          |
| Report interval         | `ff03b004`                         | UINT16 seconds; ToolBox range 1–1080 min                                 |
| Data storage            | `ff6801`                           | `00` disable, `01` enable                                                |
| Data retransmission     | `ff6901`                           | Requires storage                                                         |
| Retransmission interval | `ff6a00e803`                       | Byte 1 `00`; 30–1200 s, default 600                                      |
| Retrievability interval | `ff6a013c00`                       | Byte 1 `01`; default 60 s                                                |
| Temperature calibration | `ff ea 80 fd ff`                   | Enable, −0.3 °C. Example in guide begins `ff ab`, conflicting with table |
| Temperature threshold   | `ff060c96002c0100000000`           | Mode `0c` below or over; min 15.0 °C, max 30.0 °C                        |
| Alarm setting           | `ff0611000000003c000200`           | Mode `11` enable; 60 s interval; 2 reports                               |
| D2D temperature         | `ff7901011001`                     | Event `01` threshold; mode `01` D2D only; command bytes `10 01`          |
| D2D leak                | `ff7901031001`                     | Event `03` leak; mode `01` only D2D; command bytes `10 01`               |
| D2D no leak             | `ff790104xxxx`                     | Event `04`; mode `00/01/03`; two-byte command                            |
| History at a time       | `fd6b` + 4-byte Unix time          | Reply `fc6b00/01/02`                                                     |
| History in a range      | `fd6c` + start UINT32 + end UINT32 | At most 300 records per range query                                      |
| Stop history query      | `fd6dff`                           | Stops the report stream                                                  |

The **`ff ea` calibration example** in the printed manual starts `ff ab80fdff`, while the command table defines channel `ff`, type `ea` and bytes `80 fd ff`. The arithmetic (`fd ff` = −3/10 = −0.3 °C) is coherent; the type in the example is the likely typo. Read back calibration after writing.

The **D2D command** `ff7901031001` means event `03` (leak), mode `01` (only D2D), and command bytes `10 01`. The manual’s explanatory line calls that two-byte value `0110`; keep the literal bytes `10 01` in the register map and verify the agent device's command table. If LoRaWAN uplink mode `03` is selected, the alarm event is also sent to the gateway after the D2D command.

### History, retransmission and the 2,800-record envelope

The ZLD stores up to **2,800 records**. Each `20 ce` record is eight bytes: Unix timestamp, temperature, humidity and leak state. At a 10-minute report interval, the buffer covers about 19.4 days without event traffic. A 1,080-minute interval would cover far longer, but a leak that starts and dries between reports may not be reconstructed unless alarm reporting and storage are configured appropriately.

Data retransmission works with storage enabled. After the network returns, the device can replay stored frames with timestamps and a different format from the periodic `03 67` / `05 00` frame. The default retransmission interval is 600 s and can be set from 30 to 1200 s. A reboot during replay may restart the process; a second disconnection may leave only the latest disconnected data, according to the guide.

Retrievability uses `fd 6b` for the nearest record to a time point and `fd 6c` for a range. The response `fc 6b/6c` is `00` success, `01` invalid time/range or `02` no data. A range returns at most 300 records. Set the clock before enabling storage, and remember that the network time request gives UTC while the displayed time zone is separate.

### Battery, deployment scenarios and commissioning

The datasheet battery table is the same as SLD: **>10 years at SF7**, **about 5.6 years at SF10 EU868** and **about 4.1 years at SF10 US915**, with a 10-minute interval and 24 triggers per day at 25 °C. The user guide's feature list also says “more than 5 years” for the 4000 mAh cell. Use the explicit table for design and derate for high event counts, frequent alarms, D2D transmissions and poor RF.

Deployment patterns:

* **Basement or plant-room perimeter.** Run the cable along the floor-wall junction and around the sump or pump. Fix with clips, keep the connector above any expected water depth, and map the cable route on the wall or in the asset record.
* **Pipe gallery or valve manifold.** Helix the cable around the pipe or lay it in the drip tray under the valves. Do not coil it on itself; a pile of cable can hold water long after a small leak stops.
* **Equipment trench or raised-floor edge.** Run the cable along the low side of the trench where water will gather. If the room is large, use multiple ZLD routes rather than assuming one 3 m cable covers the whole room.
* **Outdoor or semi-outdoor enclosure base.** The transceiver is rated for −30…+70 °C and IP67, but the connector and cable route must be protected from continuous immersion, sharp gravel and UV degradation. Check the cable jacket and clips at inspection.

Commissioning acceptance should include: a dry baseline; a wet-cloth test near the connector and at the far end; a documented return to dry; a battery report; a leak alarm and repeat; one history query with a known time; and a quick review of the connector/route for pinches or metal contact. Record the cable length, loop arrangement, zone name, report interval, alarm interval, alarm count, storage state and D2D key owner.

### Troubleshooting

| Symptom                                     | Likely cause                                                                                | Check and fix                                                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| No alarm when cable is wet                  | Water touches only one sensing wire; too little soaking length; cable cut; connector loose  | Wet at least 3 cm across the cable, wait one interval, inspect continuity and connector seating                         |
| Alarm stays on after dry                    | Water trapped in a coil or connector; cable wet inside a pipe wrap; contamination bridge    | Dry the cable, undo any piled turns, clean with alcohol/soapy water, keep connector above water                         |
| Alarm triggers without a leak               | Cable in a damp condensate path, against a cold pipe, near an AC outlet or shorted to metal | Move the route away from persistent moisture and metal, check for cuts or crushed cable                                 |
| Leak appears somewhere but location unknown | ZLD does not locate along the cable                                                         | Inspect the mapped route; use multiple zones or spot probes for locating                                                |
| Extension cable does not work               | Standard cable is single-connector and guide says extension is unsupported                  | Ask Milesight/seller about a replacement custom-length cable or two-ended sensing cable                                 |
| No history                                  | Storage disabled, time wrong or query invalid                                               | Enable `ff 68 01`, sync time, check `fd6b`/`fd6c` and `fc` result code                                                  |
| `ff 06` command does the wrong thing        | Threshold and alarm modes share the channel/type                                            | Use `08`–`0c` for temperature threshold and `10`/`11` for alarm enable                                                  |
| Calibration has no effect                   | Example starts `ff ab` while table defines `ff ea`                                          | Send `ff ea 80 fd ff` and read back                                                                                     |
| D2D agent does nothing                      | Key/RX2 mismatch, event mode disabled or byte order misread                                 | Match keys/RX2, enable event `03`/`04`, verify command bytes `10 01`                                                    |
| Radio path poor                             | Transceiver in a metal cabinet or below grade                                               | Move the transceiver above grade/outside metal; use a longer custom cable rather than extending the transceiver antenna |

### Frequently asked questions

**Does ZLD tell me where the leak is?** No. It reports that the sensing cable zone is wet, not the distance along the cable. The user guide states this limitation explicitly.

**How long is the standard cable?** **3 m**, customizable from Milesight.

**Can I add the 3 m extension cable sold by a retailer?** The official user guide says the standard one-connector cable does not support connecting additional sensing cables. Ask the seller to confirm the accessory is a replacement/custom-length cable and that the device revision supports it; do not chain cables without written confirmation.

**What liquid triggers it?** Conductive liquid. Water is the primary case; weak acids and bases are also mentioned in the family material. Confirm compatibility for a specific chemical.

**Why does the datasheet say 5 mm while the guide says ≥3 cm and ≥1 mm?** They describe the trigger differently. The user guide's 3 cm soaking length and 1 mm depth are the more detailed installation condition; test the actual route orientation and liquid depth.

**Does it report temperature and humidity?** Yes. `03 67` is temperature, `04 68` is humidity, and both appear in history.

**Can the cable be cleaned and reused?** Yes. Disconnect it, dry it, clean with alcohol or soapy water, hang it to dry, and inspect for damage. Re-use only if the sensing wires are intact.

**Can it control a pump via D2D?** It can send a two-byte command to a compatible Milesight D2D agent, not directly switch a pump. For a LoRaWAN action, route the alarm through the network application.

### Downloads and official references

1. Milesight **EM300-ZLD Datasheet** — cable dimensions, trigger condition, temperature/humidity, battery table, approvals and physical data.
2. Milesight **EM300-ZLD User Guide V2.3 (26 Dec 2024)** — cable installation, cleaning, quick leak test, NFC settings, uplink examples, downlink commands and history query.
3. Milesight shared product page: `milesight.com/iot/product/lorawan-sensor/em300-sld-zld` — SLD/ZLD images and document links; no standalone ZLD page was found.
4. Milesight decoder repository: `github.com/Milesight-IoT/SensorDecoders` — reference decoders to test against the frames here.
5. Milesight Download Center: `milesight.com/iot/resources/download-center/` — latest documents, firmware and release notes.
6. OpenELAB retailer workbook — IoT-Shop snapshot for `MIL-EM300-ZLD` and the two cable accessories; verify accessory compatibility.

### References, conflicts and gaps

1. **Trigger condition conflict.** Datasheet: liquid level reaches 5 mm. User guide: soaking water length ≥3 cm and depth ≥1 mm. The detailed guide condition should drive the wet test.
2. **Cable extension conflict.** User guide: standard cable has one connector and cannot be extended by connecting additional sensing cables; a custom-length or two-ended replacement cable is suggested. Workbook lists a 3 m extension cable and a 10 m leakage cable without confirming connector arrangement or support.
3. **No standalone ZLD product page.** ZLD and SLD share the `em300-sld-zld` page; use the separate ZLD datasheet and user guide.
4. **Battery wording conflict.** Datasheet: >10 years SF7, 5.6 years SF10 EU, 4.1 years SF10 US with 24 triggers/day. User guide: “more than 5 years.” Plan from the table and event assumptions.
5. **Calibration typo and `ff 06` dual use.** `ff ea` table versus `ff ab` example; `ff 06` serves both temperature threshold and alarm enable.
6. **No hardware test.** Verify cable continuity, wet trigger at both ends, connector sealing, alarm latency, history and D2D on the actual unit before handover.

### LoRaWAN network-server settings that matter

EM300-ZLD belongs to the current Milesight EM300 generation, so the network-server profile should be built once and reused across the batch. The radio settings below come from the EM300-ZLD user guide and datasheet; they are not assumptions from another manufacturer's device.

| Setting               | Value to use                                                   | Practical consequence                                                                                                                              |
| --------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN specification | 1.0.2 and 1.0.3                                                | Select the matching MAC version in the server if it offers a choice; keep the same version for the whole site                                      |
| Activation            | OTAA preferred; ABP supported                                  | OTAA is easier to rotate and audit. Use ABP only on a controlled test bench or legacy server, and replace the factory session keys                 |
| Device class          | Class A, fixed                                                 | The sensor opens receive windows only after an uplink. Queue configuration downlinks before a scheduled report or trigger a report with the button |
| AppEUI / JoinEUI      | `24E124C0002A0001`                                             | Shared by the family; it does not identify an individual sensor                                                                                    |
| Application port      | FPort 85                                                       | Both uplinks and downlinks use port 85. A decoder listening on another port will appear to receive nothing                                         |
| Default AppKey        | Device EUI repeated twice for units produced since Q4 2025     | Example: `24e1241234567890` + `24e1241234567890`. Older units use `5572404C696E6B4C6F52613230313823`                                               |
| ABP defaults          | NwkSKey and AppSKey use the legacy ASCII string above          | The default DevAddr is derived from the 5th–12th serial-number digits. Re-key before production                                                    |
| Frequency plans       | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4 | Order the exact band variant. The region cannot be changed reliably in the field by a downlink                                                     |
| Maximum Tx power      | 16 dBm at 868 MHz, 20 dBm at 915 MHz, 19 dBm at 470 MHz        | Regional duty-cycle and legal limits still apply; do not raise power to hide a poor installation                                                   |
| Receiver sensitivity  | −137 dBm at 300 bps                                            | A good link budget is not a substitute for antenna height and a clear Fresnel zone                                                                 |
| Antenna               | Internal                                                       | Do not wrap the housing in metal, mount it inside a metal cabinet, or place it directly on foil-faced insulation                                   |

Milesight documents the usual channel-mask rule for its gateways: on CN470, US915 and AU915 the end device should use the gateway's 8-channel block, commonly channel indices 8–15. Confirm that the gateway and the network-server channel plan agree before blaming the sensor for a join failure. A join request that reaches the gateway but receives no accept is usually a key, AppEUI/JoinEUI or channel-plan mismatch; a join request that never reaches the gateway is an RF, band or gateway problem first.

For EM300-ZLD the important channels are battery `01 75`, temperature `03 67`, humidity `04 68`, water leakage `05 00`, and history `20 ce` with timestamp, temperature, humidity and leak byte. The cable detects presence in a zone and does not report where along the cable the liquid touched. The application payload follows the Milesight channel/type grammar: one channel byte, one type byte and a little-endian value, repeated for each channel. Channel `ff` reports device identity, power-on, command replies and reset events. Keep those frames out of the measurement topic. A raw frame should always be stored with its timestamp and incoming metadata so that a future firmware change can be decoded retrospectively.

EM300-ZLD uses the same LoRaWAN application channels as EM300-SLD, but the physical sensing element is a long conductive cable rather than a point probe. The payload reports a zone leak, not a distance or a position along the cable. Decode the same way, but describe the alarm as “leak somewhere on the monitored route” and keep cable length/route in the asset record.

### Commissioning the EM300-ZLD without guesswork

The reliable sequence is local-first: set identity and radio parameters over NFC while the unit is on the bench, register the same DevEUI and key in the network server, install the decoder, then power-join with a known-good gateway and the live frame log open. Doing this in the opposite order creates a device that appears to join but publishes frames the server cannot decode. The exact ToolBox labels change slightly between app releases, but the underlying fields and order do not.

1. **Photograph the label and record the baseline.** Capture the DevEUI, model/order code, serial number, hardware version, firmware version and frequency band. Put all five in the asset record. The DevEUI is the network identity; the AppEUI is a family default.
2. **Prepare Milesight ToolBox on an NFC-capable phone.** Milesight's documented NFC writing path is Android; enable NFC, remove a thick case and hold the phone antenna over the marked enclosure area. Read the device before writing and confirm the displayed DevEUI matches the label. The factory password is `123456`; change it and store the new value in the site secret manager, not in a public spreadsheet.
3. **Set the LoRaWAN identity and band.** Select OTAA unless an existing server mandates ABP. Enter the AppEUI `24E124C0002A0001`, the correct regional plan and the channel mask approved for that plan. Use the Q4-2025-or-later AppKey rule first for a new unit; try the legacy key only as a documented fallback. Confirm FPort 85.
4. **Set the cadence as one coupled decision.** Collection interval, report interval, alarm reporting, storage and retransmission interact. A one-minute report interval gives fast feedback but destroys the battery-life estimate. Write the values, read them back, and record the chosen configuration in the site handover.
5. **Install and test the decoder before the first join.** Use a reviewed JavaScript decoder from Milesight's public repository and assert the worked examples on this page. Route `ff` diagnostics separately from telemetry, preserve raw hex and make unknown channels fail visibly rather than silently producing impossible numbers.
6. **Power-join in radio range of the gateway.** Watch the LED, ToolBox status, gateway live traffic and server join log together. A valid OTAA exchange is a JoinRequest followed by a JoinAccept within seconds. Record the first five uplinks, RSSI/SNR, spreading factor, battery percentage and the first decoded payload.
7. **Run the model-specific bench check.** EM300-ZLD
8. **Finish with a negative test and a sealed handover.** Block one report or place the device out of range for one interval, confirm storage/retransmission or alarm behaviour, restore the link and verify replay. Then close the enclosure, strain-relieve any cable, photograph the final mounting and attach the configuration record to the asset.

### Decoder implementation checklist

A decoder for this batch should be small, boring and testable. The subtle bugs are almost always in framing, scaling or treating diagnostics as measurements. Before a decoder reaches a dashboard, review each item below against the real frame stream.

* **Walk the buffer; do not index fixed offsets.** An uplink contains only the channels present in that report. A periodic frame, an alarm frame, a low-battery frame and a history record have different lengths. Read channel and type, look up the length for that pair and continue until the buffer is exhausted.
* **Use little-endian and signed types correctly.** Temperature is a signed INT16 divided by 10; humidity is an unsigned byte divided by 2 on the models that carry it. A negative temperature that appears as 6553.5 °C is an unsigned-conversion defect.
* **Handle the error sentinels.** Milesight uses values such as `ff`, `8001`, `8002`, `8003` and `ffff` for invalid, disconnected or over-range readings. Publish `null` with a reason instead of a plausible but false number.
* **Separate state from alarm.** A periodic leak/contact/level value is current state; an `83 ed`, `85 00`, `85 e1`, `05 00` or `06 00` alarm frame has its own event semantics. Do not turn every state byte into a new alarm.
* **Decode history as records, not as live telemetry.** History frames carry their own Unix timestamp and often omit or zero fields not fitted to that model. Keep the timestamp from the payload, not the arrival time.
* **Distinguish firmware-dependent channels.** Older pulse-counter firmware uses different uplink and history lengths. Inspect the firmware version in the basic-information packet and select the matching path; reject the wrong length rather than truncating it.
* **Keep the raw frame and version the decoder.** Store the original hex alongside decoded output and record the decoder commit in the network-server configuration. Milesight's `Milesight-IoT/SensorDecoders` repository is a reference to review and test, not an unreviewed dependency.
* **Unit-test the page examples.** Every worked decode below is a regression vector. Include normal, alarm, low-battery, history and malformed lengths. A decoder change that breaks one vector should never be promoted.

### Firmware, security, spares and end of life

Treat the sensor as a long-lived field asset rather than a disposable radio. Keep one spare of the exact model and band on the shelf, pre-configured except for its DevEUI and keys, so a water-damaged or failed unit can be replaced without an international order. Store join keys, ABP session keys and the ToolBox NFC password in a secret manager. Restrict who may read them, rotate them when a contractor leaves, and never paste them into a public work order.

Record the installed firmware and the user-guide revision with the asset. A later accuracy or command question is much easier to answer when the revision is known. If FUOTA is used, schedule the transfer outside critical reporting windows, verify battery condition, and run the full payload regression after reboot; a successful transfer does not prove every channel survived. If FUOTA is not used, record that decision at handover.

Retire a device deliberately: delete its identity and keys from the network server, remove it from dashboards and alarms, wipe the configuration before the hardware leaves the organisation, and keep the final firmware/configuration record for the retention period. For spares and accessories, match band, connector, membrane/cable length and mounting hardware exactly. A cable that fits mechanically can still be the wrong sensing element.

### Downloads, revisions and validation trail

The documents below are the primary sources for this page: the current product datasheet, the model-specific user guide, the product page from which the diagrams were taken, and Milesight's decoder repository. Check the revision date printed on the first page before quoting a specification, and check the installed firmware before assuming that a downlink or history format exists. The retailer workbook is a purchasing snapshot, not a technical specification: use it to find an order code and price, then confirm the exact band, revision and included accessories with the seller in writing.

OpenELAB writes these guides to make the official documentation usable, not to replace it. Where two official sources disagree, both are reproduced and the conflict is flagged in the relevant section. No hardware was tested for this page, so every value is documentary and every deployment should repeat the bench checks above.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [EM300-SLD spot leak](milesight-em300-sld-water-leak-sensor.md) · [EM300-MLD membrane leak](milesight-em300-mld-water-leak-sensor.md) · [EM300-MCS contact sensor](milesight-em300-mcs-door-window-contact-sensor.md) · [EM300-DI pulse counter](milesight-em300-di-lorawan-pulse-counter.md) · [EM300-TH temperature/humidity](milesight-em300-th-temperature-humidity-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
