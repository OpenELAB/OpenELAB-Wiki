---
description: >-
  Milesight WTS506 IoT Weather Station guide: all-in-one LoRaWAN weather
  monitoring with temperature, humidity, ultrasonic wind speed and direction,
  absolute pressure and piezoelectric rainfall, WTS Hub
keywords:
  - Milesight WTS506
  - WTS506 weather station
  - IoT weather station
  - LoRaWAN weather station
  - MIL-WTS506-868M
  - WTS506 datasheet
  - WTS506 user guide
  - WTS506 payload
  - WTS506 decoder
  - ultrasonic wind sensor
  - piezoelectric rain gauge
  - WTS Hub
  - weather station installation
  - solar weather station
  - IP65 weather station
  - WTS506 threshold alarm
  - weather station LoRaWAN
  - Milesight weather
  - OpenELAB wiki
---

# Milesight WTS506 IoT Weather Station: All-in-One LoRaWAN Weather Monitoring, Six Atmospheric Sensors

{% hint style="info" %}
**The Milesight WTS506 is an all-in-one LoRaWAN weather station made of three parts: a combined sensor unit, a WTS Hub and a 15 W solar panel. The sensor measures temperature, humidity, wind speed, wind direction, barometric pressure and rainfall using solid-state ultrasonic wind and piezoelectric rain sensing, with no moving cups, vane or tipping bucket. The WTS Hub is a fixed Class A LoRaWAN 1.0.2/1.0.3 device on FPort 85, supplied by the solar panel with two rechargeable 2550 mAh cells as backup, configured by NFC with the ToolBox app or by USB Type-C with the PC software, and able to store 19,000 records, retransmit lost data, answer historical-data queries and trigger threshold alarms. The sensor is rated IP65 and the hub IP67; the sensor is not a certified reference instrument.**
{% endhint %}

### What the WTS506 is — and what it is not

The WTS506 is Milesight's integrated outdoor weather station. It is not one box containing a radio and several probes: the guide describes three main parts — the **WTS506 sensor**, the **WTS Hub** and the **solar panel** — joined by M12 A-coded cables and mounted on a pole. The sensor head contains the six atmospheric instruments. The hub contains the LoRaWAN radio, internal antenna, batteries, power/reset button, USB Type-C service port, LED and the storage used for retransmission and historical retrieval. The panel is the normal power source; the batteries carry the station through darkness and poor charging weather.

That architecture separates the measurement problem from the radio and power problem, but it also sets the limits. The sensor and hub are one product, not a generic Modbus weather head and not a general-purpose logger with interchangeable probes. The guide defines one sensor cable, one power connector, one data model and one payload.

The six measurements are air temperature, relative humidity, horizontal wind speed and direction, absolute barometric pressure and accumulated rainfall. There is no solar-radiation, leaf-wetness, soil or lightning channel in the WTS506 documentation. Those quantities need separate LoRaWAN devices if a site requires them.

| Not this                                         | Consequence                                                                                                                                                                               |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A single self-contained radio-and-sensor unit    | The sensor head needs the WTS Hub for power, communication and storage; it is not a LoRaWAN transmitter by itself.                                                                        |
| A reference-grade meteorological instrument      | The safety instruction explicitly says the device is not intended to be a reference sensor. Its accuracy suits operational monitoring, not certified climatology without site validation. |
| A Class B or Class C actuator                    | The hub is **fixed Class A**. It is not suitable for continuous downlink control or low-latency alarming.                                                                                 |
| A cup anemometer and tipping-bucket rain gauge   | Wind is ultrasonic and rainfall piezoelectric. There are no bearings, cups, vane or bucket to service, but snow, ice, standing water and debris matter.                                   |
| A wired analogue sensor for a PLC                | Data leaves over LoRaWAN. Configuration uses NFC or USB Type-C, not 4–20 mA, RS485 or Modbus.                                                                                             |
| A device for a wall, roof edge or enclosed site  | The guide requires a clear horizon, radio separation and a 10× obstacle-height setback. A badly sited station records a microclimate, not the local weather.                              |
| A mains-powered instrument with unlimited energy | It is solar powered with battery backup. Charging stops above 45 °C, and the "at least a week without sunlight" claim is not an energy budget for every site.                             |

The WTS506 also differs from Milesight's single-purpose sensors. An EM300-TH measures temperature and humidity; an EM500-LGT measures light; an EM500-SMTC measures soil moisture, temperature and conductivity; an AM102 is an indoor temperature/humidity sensor. None combines wind speed, wind direction, pressure and rainfall, and none uses the 17-byte historical frame below.

### Order codes, packing list and the workbook row

The OpenELAB retailer comparison workbook, frozen on 18 December 2026, contains one WTS506 row:

| Workbook row | Listing                              | SKU               | Price in the snapshot |
| ------------ | ------------------------------------ | ----------------- | --------------------- |
| 129          | Milesight WTS506 IoT Weather Station | `MIL-WTS506-868M` | `€3.21288` as printed |

The price is recorded as it appears. **`€3.21288` is almost certainly a decimal-formatting error** — other rows use two decimal places and €3.21 is not a plausible station price. The SKU is URL-derived and the listing is "Single listing / match not confirmed", so confirm the band suffix and bundle with the supplier. Do not quote the station at €3.21.

The official packing list contains fourteen line items:

| Quantity | Item                           |
| -------- | ------------------------------ |
| 1        | WTS Sensor                     |
| 1        | WTS Hub                        |
| 1        | Solar Panel (With Bracket)     |
| 1        | Solar Panel Mounting Bracket   |
| 1        | Sensor Cable                   |
| 1        | WTS Hub Mounting Bracket       |
| 5        | Fixing Screws                  |
| 4        | Solar Panel Screws Kits        |
| 2        | Hose Clamps                    |
| 1        | Mounting Bracket               |
| 1        | Bent Pipe                      |
| 3        | Hex Socket Cap Mounting Screws |
| 1        | Quick Start Guide              |
| 1        | Warranty Card                  |

Check the list at goods-in: the pole is not supplied, the two hose clamps serve the panel and sensor assemblies, and the sensor cable is the only link between sensor and hub. The order record should capture the band variant, Device EUI, serial number, firmware version and whether random AppKeys were requested. Milesight says buyers needing random AppKeys should ask sales before purchase; that request belongs on the order, not in a commissioning email.

The datasheet lists "WTS506" under "WTS Sensors", while the product page calls the complete system "IoT Weather Station" and displays a **Professional Version / RECOMMENDED WTS506** label. Its assets use a `wts305-wts50x` path, implying other WTS models exist. No sibling datasheet or guide was reviewed here; ask Milesight for the full WTS matrix.

### Hardware: the WTS506 sensor, WTS Hub and solar panel

#### The WTS506 sensor

The sensor head is a white aluminium-alloy assembly, 2.15 kg, printed as `ф160 × 263 × ф73 mm`, rated IP65 and operating from −40 to +85 °C at 0–100 % RH non-condensing. It pole-mounts on a bent pipe and bracket, with the sensing surfaces exposed above the stem.

| Quantity            | Principle               | Range           | Accuracy                               | Resolution |
| ------------------- | ----------------------- | --------------- | -------------------------------------- | ---------- |
| Temperature         | Thermistor              | −40 to +85 °C   | ±0.3 °C                                | 0.1 °C     |
| Relative humidity   | Capacitive              | 0 to 100 % RH   | ±3 % RH                                | 0.5 % RH   |
| Wind direction      | Ultrasonic              | 0 to 360°       | ±3°                                    | 0.1°       |
| Wind speed          | Ultrasonic              | 0 to 60 m/s     | ±0.3 m/s or ±3 %, whichever is greater | 0.1 m/s    |
| Barometric pressure | Piezoresistive absolute | 500 to 1100 hPa | ±0.5 hPa                               | 0.1 hPa    |
| Rainfall            | Piezoelectric           | 0 to 1000 mm    | ±0.5 mm below 10 mm; ±5 % above 10 mm  | 0.01 mm    |

Ultrasonic wind uses acoustic transit times rather than cups and a vane; piezoelectric rain detects drop impact rather than bucket tips. That removes seized bearings and sticking buckets but not environmental failure: snow, hail, ice, standing water, debris and bird droppings on the acoustic paths or rain plate can bias readings. The sensor needs a level, clear, accessible site and inspection after severe weather.

The pressure sensor is **absolute**, not relative. At altitude the reading is lower by the local atmospheric difference and the payload has no altitude field; a dashboard needing sea-level pressure must apply station altitude and a documented reduction. Wind direction is relative to the sensor's heading, so a misaligned arrow offsets every reading while leaving it plausible.

#### The WTS Hub

The WTS Hub is a 116 × 116 × 45.5 mm enclosure, excluding connectors, weighing not stated in the datasheet but rated IP67 and operating from −20 to +60 °C at 0–95 % relative humidity non-condensing. It has an internal antenna, a rated LoRaWAN sensitivity of −137 dBm at 300 bps, and a maximum transmit power of 16 dBm at 868 MHz, 22 dBm at 915 MHz and 19 dBm at 470 MHz. Its supported bands are CN470, RU864, IN865, EU868, US915, AU915, KR920 and AS923-1, AS923-2, AS923-3 and AS923-4.

The hub is the electrical and data centre. Its connectors are M12 A-coded male: one two-pin 15 V power input and one sensor-data connector. The panel's 50 cm cable ends in a matching two-pin connector. Inside are the power/reset button, LED and USB Type-C configuration/console port. Release the back panel only when USB access is required; otherwise keep the IP67 enclosure closed.

| Hub feature          | Documented detail                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------- |
| Radio                | LoRaWAN, internal antenna, OTAA or ABP, fixed Class A                                        |
| Bands                | CN470, RU864, IN865, EU868, US915, AU915, KR920, AS923-1/2/3/4                               |
| Transmit power       | 16 dBm at 868 MHz; 19 dBm at 470 MHz; 22 dBm at 915 MHz                                      |
| Sensitivity          | −137 dBm at 300 bps                                                                          |
| Connectors           | 1 × 2-pin power (15 V), 1 × WTS sensor data, M12 A-coded male                                |
| Service interfaces   | Internal USB Type-C for configuration and console; NFC for mobile app configuration          |
| Local indication     | Internal LED; internal power/reset button                                                    |
| Power                | 15 W external solar panel with 2 × 2550 mAh `ICR18650/26V` rechargeable batteries as printed |
| Storage and recovery | Data storage (19,000 entries), data retransmission, data retrievability, threshold alarm     |
| Protection           | IP67, −20 to +60 °C, 0–95 % RH non-condensing                                                |
| Mounting             | Screw mounting via the hub bracket                                                           |

The "2 × 2550 mAh ICR18650/26V" string is printed that way in the datasheet. The `/26V` suffix is not a conventional pack-voltage notation and the cells should not be assumed to form a 26 V pack. Ask Milesight for the pack voltage and replacement procedure before ordering spares. Charging is through the solar input; USB Type-C is not documented as a charging port.

The button and LED are inside the hub. Milesight's table gives four actions:

| Action        | Operation                                | Indication                         |
| ------------- | ---------------------------------------- | ---------------------------------- |
| Power on      | Set the internal switch from Off to On   | The station powers up              |
| Power off     | Hold the button for more than 3 seconds  | LED goes from on to off            |
| Check on/off  | Quick press for less than 3 seconds      | LED on means on; LED off means off |
| Factory reset | Hold the button for more than 10 seconds | LED blinks three times             |

Before a planned shutdown, retrieve any records not yet on the network server; the guide does not describe the hub as a UPS that can survive arbitrary power loss.

#### The solar panel

The solar panel is a 15 W monocrystalline assembly with an open-circuit voltage of 18 V (±0.3 V), rated voltage of 15 V (±0.3 V), rated current of 1 A (±5 %), maximum power of 15 W (±5 %) and a "minimal power" figure printed as 14.5 W (±5 %). That last row is an unusual wording for a minimum-power specification and should be read as a secondary limit, not as guaranteed output. The panel measures 343 × 283 × 16.5 mm, weighs 1 kg without the bracket and 2.2 kg with it, operates from −20 to +80 °C, and is pole-mounted with an adjustable bracket at 20°, 40° or 60°.

The practical sizing number is not the nominal 15 W but the **average daily charge**: the panel must replace energy used by uplinks, retransmissions, sensor electronics and receive windows, while surviving cloudy days and low winter sun. Shade, a growing tree, an incorrect angle or a panel facing away from midday sun matter more than small efficiency differences.

The guide says the device cannot charge above 45 °C and advises avoiding direct sunlight exposure. This is a battery-protection rule, not the operating limit: the sensor is rated to 85 °C and the hub to 60 °C, but charging stops above 45 °C. In hot climates, mount the panel for useful irradiance without baking the hub and expect reduced charging during peak afternoon heat.

### Uplink payloads: basic information, periodic data, alarms and history

Every WTS506 message uses the Milesight channel/type/data format: one-byte channel, one-byte type, then data bytes. Multi-byte integers are little-endian and the default application port is 85.

| Byte 1  | Byte 2 | Bytes 3…n |
| ------- | ------ | --------- |
| Channel | Type   | Data      |

The official decoder is in SensorDecoders under `wts-series/wts506`; the old top-level `WTS506` path is not the documented location.

#### Basic information packet

The device sends a basic-information packet whenever it joins the network.

| Item             | Channel | Type | Bytes | Decode                                                      |
| ---------------- | ------- | ---- | ----- | ----------------------------------------------------------- |
| Power on         | `ff`    | `0b` | 1     | Device is on (`ff`)                                         |
| Protocol version | `ff`    | `01` | 1     | `01` = version 1                                            |
| Serial number    | `ff`    | `16` | 8     | 16 hexadecimal digits                                       |
| Hardware version | `ff`    | `09` | 2     | Little-endian; example `03 10` = V3.1                       |
| Software version | `ff`    | `0a` | 2     | Little-endian; example `03 01` = V3.1                       |
| Device type      | `ff`    | `0f` | 1     | `00` Class A, `01` Class B, `02` Class C, `03` Class C to B |

Worked example:

```
ff0bff ff0101 ff166454c32424650043 ff090200 ff0a0101 ff0f00
```

| Field            | Bytes                           | Result             |
| ---------------- | ------------------------------- | ------------------ |
| Power on         | `ff 0b ff`                      | Device is on       |
| Protocol version | `ff 01 01`                      | Version 1          |
| Serial number    | `ff 16 64 54 c3 24 24 65 00 43` | `6454c32424650043` |
| Hardware version | `ff 09 02 00`                   | `0x0002` = V2.0    |
| Software version | `ff 0a 01 01`                   | `0x0101` = V1.1    |
| Device type      | `ff 0f 00`                      | Class A            |

The decoder README also lists `ff ff` TSL version (2 B) and `ff fe` reset event (1 B), neither in the guide's table. It prints the serial length as `2` while describing eight bytes; the guide and example confirm eight bytes.

#### Periodic report

The full periodic frame packs battery and all six atmospheric measurements into nine or ten channel/type pairs depending on the firmware's rainfall format. In the current guide (V1.1), the fields are:

| Item                | Channel | Type | Bytes | Format                                       |
| ------------------- | ------- | ---- | ----- | -------------------------------------------- |
| Battery level       | `01`    | `75` | 1     | UINT8, %                                     |
| Temperature         | `03`    | `67` | 2     | INT16 ÷ 10, °C                               |
| Humidity            | `04`    | `68` | 1     | UINT8 ÷ 2, % RH                              |
| Wind direction      | `05`    | `84` | 2     | INT16 ÷ 10, degrees                          |
| Barometric pressure | `06`    | `73` | 2     | UINT16 ÷ 10, hPa                             |
| Wind speed          | `07`    | `92` | 2     | UINT16 ÷ 10, m/s                             |
| Rainfall            | `08`    | `ec` | 5     | UINT32 ÷ 100 mm, then one-byte frame counter |

The rainfall field needs care. Bytes 1–4 are **accumulated** rainfall in hundredths of a millimetre, not rainfall since the previous report. Byte 5 is an uplink counter for the current accumulation phase: it starts at 0, resets when a new phase begins, and saturates at 255. A phase also ends when its configured time range expires or the total reaches 1000 mm.

Worked periodic example from the user guide:

```
017564 03671001 046871 05844605 0673aa27 07929201 08ecc413000025
```

| Field          | Bytes                  | Calculation                                    | Result              |
| -------------- | ---------------------- | ---------------------------------------------- | ------------------- |
| Battery        | `01 75 64`             | `0x64` = 100                                   | 100 %               |
| Temperature    | `03 67 10 01`          | `0x0110` = 272 ÷ 10                            | 27.2 °C             |
| Humidity       | `04 68 71`             | `0x71` = 113 ÷ 2                               | 56.5 % RH           |
| Wind direction | `05 84 46 05`          | `0x0546` = 1350 ÷ 10                           | 135.0°              |
| Pressure       | `06 73 aa 27`          | `0x27aa` = 10154 ÷ 10                          | 1015.4 hPa          |
| Wind speed     | `07 92 92 01`          | `0x0192` = 402 ÷ 10                            | 40.2 m/s            |
| Rainfall       | `08 ec c4 13 00 00 25` | `0x000013c4` = 5060 ÷ 100; counter `0x25` = 37 | 50.6 mm; counter 37 |

The guide's humidity prose says `73 => 113 / 2`, but the printed frame uses `71` (113 decimal). The field is still one byte divided by two; trust the byte in the frame.

#### Alarm reports

When a threshold is crossed, the device sends an alarm packet once and then collects data at the configured collecting interval. The alarm-channel values are:

| Alarm                     | Channel | Type | Bytes | Data                                                       |
| ------------------------- | ------- | ---- | ----- | ---------------------------------------------------------- |
| Temperature alarm         | `83`    | `67` | 3     | Temperature (2 B) + `01` threshold flag                    |
| Barometric-pressure alarm | `86`    | `73` | 3     | Pressure (2 B) + `01` threshold flag                       |
| Wind-speed alarm          | `87`    | `92` | 3     | Wind speed (2 B) + `01` threshold flag                     |
| Rainfall alarm            | `88`    | `ec` | 6     | Rainfall (4 B) + frame counter (1 B) + `01` threshold flag |
| Low-battery alarm         | `01`    | `75` | 1     | Battery level, e.g. `01` = 1 %                             |

The low-battery alarm is not a separate channel/type: it is a normal battery record whose value reaches 1 %. Alarm logic must therefore test the value, not only the record type.

The temperature alarm example is `83 67 00 01 01`. Its data is `00 01` (`0x0100` = 256, or 25.6 °C) plus `01`. The guide prints `01 00 = 255/10 = 25.5 °C`; that arithmetic contradicts the byte order and scale. Trust little-endian conversion and verify against the display.

#### Historical data

Historical records are sent after a successful historical-data query or as retransmitted data. In V1.1 firmware, the `21 ce` frame is 17 bytes:

| Part           | Bytes | Format                    |
| -------------- | ----- | ------------------------- |
| Timestamp      | 4     | UINT32 Unix time, seconds |
| Temperature    | 2     | INT16 ÷ 10, °C            |
| Humidity       | 1     | UINT8 ÷ 2, % RH           |
| Pressure       | 2     | UINT16 ÷ 10, hPa          |
| Wind direction | 2     | INT16 ÷ 10, degrees       |
| Wind speed     | 2     | UINT16 ÷ 10, m/s          |
| Rainfall       | 4     | UINT32 ÷ 100, mm          |

Worked example:

```
21ce 0d755b63 0e01 64 8c27 c706 0400 10000000
```

| Field          | Bytes         | Calculation                 | Result     |
| -------------- | ------------- | --------------------------- | ---------- |
| Timestamp      | `0d 75 5b 63` | `0x635b750d` = 1666938125 s | 1666938125 |
| Temperature    | `0e 01`       | `0x010e` = 270 ÷ 10         | 27.0 °C    |
| Humidity       | `64`          | 100 ÷ 2                     | 50.0 % RH  |
| Pressure       | `8c 27`       | `0x278c` = 10124 ÷ 10       | 1012.4 hPa |
| Wind direction | `c7 06`       | `0x06c7` = 1735 ÷ 10        | 173.5°     |
| Wind speed     | `04 00`       | `0x0004` = 4 ÷ 10           | 0.4 m/s    |
| Rainfall       | `10 00 00 00` | `0x00000010` = 16 ÷ 100     | 0.16 mm    |

#### The V1 vs V1.1 rainfall payload change

The V1.1 revision history of 5 September 2023 lists "Change rainfall related payload definition". The decoder README preserves both layouts:

| Data              | V1 channel/type | V1 length                                   | V1.1 channel/type | V1.1 length                                 |
| ----------------- | --------------- | ------------------------------------------- | ----------------- | ------------------------------------------- |
| Periodic rainfall | `08 77`         | 3 B: 2-byte total + 1-byte counter          | `08 ec`           | 5 B: 4-byte total + 1-byte counter          |
| Historical data   | `20 ce`         | 15 B: 2-byte rainfall in the history record | `21 ce`           | 17 B: 4-byte rainfall in the history record |

The V1.1 guide documents only `08 ec` and `21 ce`. If a station emits `08 77` or `20 ce`, select the V1 parser. Treating a 15-byte history record as 17 bytes misaligns every field after rainfall.

### Downlink commands, thresholds, time and historical-data retrieval

Downlinks use the same channel/type/data layout on application port 85. The guide separates general settings, time settings, thresholds, collecting intervals and historical-data retrieval.

#### General settings

| Function                     | Channel | Type | Data                                                        |
| ---------------------------- | ------- | ---- | ----------------------------------------------------------- |
| Reboot                       | `ff`    | `10` | `ff`                                                        |
| Report interval              | `ff`    | `03` | UINT16 seconds                                              |
| Restoration of power         | `ff`    | `67` | `00` off, `01` on, `02` return to previous state            |
| Rainfall accumulation phase  | `ff`    | `6e` | UINT16 minutes                                              |
| Data storage                 | `ff`    | `68` | `00` disable, `01` enable                                   |
| Data retransmission          | `ff`    | `69` | `00` disable, `01` enable                                   |
| Data retransmission interval | `ff`    | `6a` | Byte 1 `00`, bytes 2–3 UINT16 seconds, 30–1200, default 600 |
| Data retrievability interval | `ff`    | `6a` | Byte 1 `01`, bytes 2–3 UINT16 seconds, 30–1200, default 60  |

Examples:

```
ff10ff          Reboot
ff03b004        Report interval 0x04b0 = 1200 s = 20 minutes
ff6801          Enable data storage
ff6901          Enable retransmission
ff6a005802      Retransmission interval 0x0258 = 600 s (selector 00)
ff6a013c00      Retrievability interval 0x003c = 60 s (selector 01)
```

The `ff 6a` frame has **three bytes after the type**: selector (`00` or `01`) then a two-byte interval. The guide gives no worked example, so count the selector when building the frame.

#### Time settings

| Function      | Channel | Type | Data                                     |
| ------------- | ------- | ---- | ---------------------------------------- |
| UTC time zone | `ff`    | `17` | INT16 ÷ 10; e.g. `ec ff` = −20 ÷ 10 = −2 |
| Device time   | `ff`    | `11` | UINT32 Unix timestamp, seconds           |

Examples:

```
ff17ecff        UTC time zone −2
ff113d1cde5d    Device time 0x5dde1c3d = 1574837309 s
```

The zone is signed tenths of an hour, so `ec ff` is −2 hours, not −20. Set time before storage or history queries; the network-server route sets time but not zone.

#### Threshold alarms

The `ff 06` threshold frame is nine bytes after the type. Its field layout depends on the quantity:

| Quantity               | Nine-byte layout                                              |
| ---------------------- | ------------------------------------------------------------- |
| Wind speed or pressure | CTRL (1 B) + `0000` + maximum (2 B) + `00000000` (4 B)        |
| Rainfall               | CTRL (1 B) + `0000` + max-low (2 B) + `0000` + max-high (2 B) |
| Temperature            | CTRL (1 B) + minimum (2 B) + maximum (2 B) + `00000000` (4 B) |

The control byte is described as:

| Bits | Meaning                                                                     |
| ---- | --------------------------------------------------------------------------- |
| 0–2  | `001` below minimum; `010` over maximum; `011` within; `100` below or above |
| 3–5  | `001` temperature; `010` wind speed; `011` rainfall; `100` pressure         |
| 6    | `1` enable; `0` disable                                                     |
| 7    | Documented as `1`                                                           |

The guide's worked example is a rainfall alarm above 995.35 mm:

```
ff06 5a 0000 cf84 0000 0100
```

It decodes `5a` as `010` (above), `011` (rainfall), `1` (enable). But `0x5a` is `0101 1010`: bit 7 is 0 and bit 6 is 1. The table says bit 7 is 1, while the worked example has bit 7 = 0; the printed `01 011 010` also uses a different bit grouping. Confirm the CTRL byte against the installed firmware and a known threshold before enabling alarms.

The rainfall maximum is assembled from low and high words: `cf 84 01 00` becomes `0x000184cf` = 99535, or 995.35 mm. Other zero placeholders should stay zero.

The **data collecting interval** is set by `ff bb`, three bytes after the type:

| Byte 1 | Quantity    |
| ------ | ----------- |
| `01`   | Temperature |
| `02`   | Wind speed  |
| `03`   | Rainfall    |
| `04`   | Pressure    |

Bytes 2–3 are **seconds** in the downlink table, while the settings page says 1–1080 **minutes**. That is a factor-of-60 conflict. Field-test values against the installed firmware before changing alarm frequency.

#### Historical-data enquiry

The hub can answer a request for a single time point or a time range, provided its clock is correct and data storage is enabled.

| Function                | Channel | Type | Data                                   |
| ----------------------- | ------- | ---- | -------------------------------------- |
| Enquire at a time point | `fd`    | `6b` | UINT32 Unix timestamp, seconds         |
| Enquire in a time range | `fd`    | `6c` | Start UINT32, then end UINT32, seconds |
| Stop query output       | `fd`    | `6d` | `ff`                                   |

The reply is a one-byte result under `fc 6b` or `fc 6c`:

| Byte | Result                                                                            |
| ---- | --------------------------------------------------------------------------------- |
| `00` | Success; the device will report historical records at the retrievability interval |
| `01` | Time point or range invalid                                                       |
| `02` | No data in that point or range                                                    |

A range query returns **no more than 300 records**. A time-point query returns the nearest record within the reporting interval — with a 10-minute interval, a 17:00 request searches 16:50–17:10. Records arrive as `21 ce` at the retrievability interval (default 60 s, range 30–1200 s, selector `01` on `ff 6a`).

Worked range example from the guide:

```
Request:  fd6c 64735b63 7c885b63
Start:    0x635b7364 = 1666937700 s
End:      0x635b887c = 1666943100 s
Reply:    fc6c00
Record:   21ce 0d755b63 0e01 64 8c27 c706 0400 10000000
```

Start and end are little-endian 32-bit timestamps; the return is the 17-byte record above. Because this is Class A, the hub receives the query only after an uplink receive window. Correlate request, `fc6c` reply and returned records in the network-server log.

### LoRaWAN radio, provisioning and time synchronization

The WTS Hub is a conventional LoRaWAN end device with an unusually rich set of provisioning options for a weather station.

| Parameter                     | Default or documented value                                             |
| ----------------------------- | ----------------------------------------------------------------------- |
| Device EUI                    | Printed on the device label; contact sales for a list for a large order |
| AppEUI / Join EUI             | `24E124C0002A0001`                                                      |
| Application port              | 85                                                                      |
| LoRaWAN version               | V1.0.2 or V1.0.3                                                        |
| Work mode                     | Fixed Class A                                                           |
| Confirmed mode                | If no ACK, resend once                                                  |
| Join type                     | OTAA or ABP; OTAA required for Milesight IoT Cloud                      |
| AppKey, devices since Q4 2025 | Device EUI concatenated with Device EUI                                 |
| AppKey, earlier devices       | `5572404C696E6B4C6F52613230313823`                                      |
| NwkSKey and AppSKey (ABP)     | `5572404C696E6B4C6F52613230313823`                                      |
| ABP DevAddr                   | 5th to 12th digits of the serial number                                 |
| Rejoin mode                   | OTAA only; LinkCheckReq probing and automatic rejoin                    |
| ADR                           | On or off; when off, the configured spreading factor and Tx power apply |
| RX2                           | Data rate and frequency are configurable                                |

The AppKey rule changed. Since Q4 2025 it is the Device EUI repeated twice, e.g. `24e1241234567890` + `24e1241234567890`; earlier devices use `5572404C696E6B4C6F52613230313823`, which is also the default ABP NwkSKey and AppSKey. These defaults are public. Prefer OTAA with a random AppKey and record the key source.

Rejoin mode is an OTAA-only watchdog. At intervals of 35 minutes or less it sends a configured number of LinkCheckReq MAC packets every reporting interval or every double interval; above 35 minutes it sends them every interval. No response triggers a rejoin; the actual number sent is the setting plus one. It is not a substitute for a site survey.

CN470, AU915 and US915 accept channel indices separated by commas: `1,40`, `1-40`, `1-40,60`, `All` or `Null`. Milesight specifically says to use channels 8–15 for US915/AU915 with default Milesight gateway settings. Otherwise select the band matching the gateway and local regulations. OTAA is required for Milesight IoT Cloud; ABP is possible on a private server but loses the rejoin watchdog, so provision explicit session keys rather than leaving the public defaults.

#### Time synchronization

There are three documented ways to set the hub clock:

1. **ToolBox PC software over USB Type-C.** The Sync button takes the device time and time zone from the PC.
2. **Milesight ToolBox app over NFC.** After reading the device, the app synchronizes the device time and time zone from the smartphone.
3. **The LoRaWAN network server.** Set the LoRaWAN version to V1.0.3, join the network, and the device sends a `DeviceTimeReq` MAC command after joining. This works only if the network server supports device time synchronization, such as a Milesight gateway embedded network server.

The network-server route sets **time only**, not time zone, and sends `DeviceTimeReq` every five days after the last sync. If timestamps jump after a gateway migration, check whether the server answers `DeviceTimeReq` and whether the zone survived.

### Solar power, battery reserve, storage, retransmission and rainfall accumulation

The panel supplies 15 V nominal at up to 1 A to the left hub interface; the internal pack takes over when solar cannot supply enough. Milesight publishes no energy budget for each interval, spreading factor, retransmission rate and temperature. The "up to seven days" / "at least a week without sunlight" statements are claims, not guaranteed reserves.

Charging stops above 45 °C, which can happen in afternoon sun while the radio is still within its operating range. The station then runs from battery; repeated hot days with a badly oriented panel can erode the reserve. A south-facing panel at a suitable tilt, ventilation behind the hub and no shade recover better.

The hub stores **19,000 entries**. Because a `21 ce` record is a full timed sample set, the buffer covers about 132 days at the 10-minute default and about 13 days at one minute. It is an outage archive, not a substitute for a network connection. Storage must be enabled, the clock set, and the app exports only the last 14 days; older data requires historical queries, capped at 300 records per range.

**Data retransmission** requires storage. When rejoin mode detects a network loss, the hub records a lost-data time point and retransmits after reconnection. The default interval is 600 s (`ff 6a 00 ...`). Retransmitted records use the timestamped historical format. Two documented edge cases matter:

* If the hub is rebooted or re-powered before retransmission finishes, it sends the whole retransmission backlog again after reconnecting. A power-cycle during a long outage recovery can multiply uplinks.
* If the network disconnects again during retransmission, the device sends only the latest disconnected data, not the entire earlier backlog again.

Retransmission shortens battery life. A long outage followed by a reboot on a marginal solar site can cost more energy than the outage itself; monitor battery and retransmission counts together.

**Rainfall accumulation phase** is configurable from 0 to 48 hours. The total clears when that time expires or reaches 1000 mm. The counter resets at a new phase and saturates at 255, so daily or event totals must be aggregated from resets, not from simple subtraction. Reporting is 1–1080 minutes, default 10; `When Power is Restored` selects on, off or previous state.

### Installation: position, orientation, solar angle and cabling

The installation chapter is short, but its siting rules decide whether the station measures local weather or the side of a building.

#### Site selection

* Stay within LoRaWAN gateway range.
* Keep high buildings and barriers such as trees and telegraph poles away. The guide asks for the distance to the nearest obstacle to be preferably **10 times the obstacle's height**.
* Stay away from radar, transmitters and other electrical-interference sources; keep more than **2 metres** between the sensor and a radar.
* Stay away from heat sources such as chimneys and vents.
* Keep fences and plants higher than 1 m at least **10 metres** from the station.

A 10 m obstacle within 100 m disturbs the wind field; a nearby chimney heats the readings; a fence or hedge changes wind and rain catch; a transmitter can couple into the transducers or radio. If the ideal position is unavailable, record the compromise and dominant obstruction.

#### Installing the solar panel and hub

1. Fix the hub mounting bracket to the solar-panel bracket with the four fixing screws. Put the WTS Hub on its bracket and fix the bottom of the hub with one screw.
2. Adjust the solar-panel bracket to one of the three fixed angles — **20°, 40° or 60°** — according to the site and season, then fix both sides with the screw kits.
3. Straighten the hose clamps, slide them through the rectangular rings in the solar-panel bracket, wrap them around the pole and tighten the locking mechanism clockwise with a screwdriver.
4. Connect the solar-panel cable to the **left** interface of the WTS Hub.

The three angles are a coarse seasonal choice, not a tracker. Steeper helps low winter sun and snow shedding; choose the best average exposure, keep the hub out of the panel's shadow and do not trap it against a wall.

#### Installing the WTS506 sensor

1. Connect the bent pipe to the sensor mounting bracket, tighten the two hex socket cap screws with a screwdriver, and tighten the insurance screw by hand.
2. Connect one side of the sensor cable to the WTS Sensor and tighten the cable gland or connector. Pass the cable through the bent pipe and bracket, connect the pipe to the bottom of the sensor and fix both parts with the three hex socket cap mounting screws.
3. Straighten the hose clamps, slide them through the rings in the bracket, wrap them around the pole and tighten clockwise with a screwdriver. **Ensure the arrow on the sensor faces north according to a compass.**
4. Connect the other side of the sensor cable to the **right** interface of the WTS Hub.

The guide says to use a compass, which commonly points to magnetic north, while meteorological wind direction is conventionally referenced to true north. Apply local magnetic declination when aligning the arrow, or use a GNSS/survey reference. A 10° alignment error offsets every direction, including alarm and history data, while still looking plausible. Level the pole and bracket: the ultrasonic paths and rain surface assume a horizontal reference. Use a drip loop and strain relief on the sensor cable, and photograph the arrow, level and routing before raising the station.

#### RF and weather exposure

The internal antenna needs a clear gateway view: metal poles, mesh fences, foil insulation, cellular antennas and the panel itself can shadow a 16–22 dBm Class A transmitter. The 15 km rural figure is line-of-sight best case; 2 km urban is a more realistic cluttered-site cue. Test join and several uplinks at final height. The sensor is IP65 and the hub IP67 when sealed; do not shock or disassemble them, and let snow or ice melt naturally rather than scraping the calibrated acoustic and rain surfaces.

### Commissioning, validation and troubleshooting

A repeatable commissioning script is more useful than a join indicator:

1. **Record identity before power.** Photograph the label; note Device EUI, serial number, band, hardware/software versions and sensor part number; check the packing list.
2. **Set password and time.** Use NFC or USB Type-C, change `123456`, and sync time plus zone. Network sync sets time only.
3. **Configure LoRaWAN.** Prefer OTAA with a random key, or verify the date-based default AppKey; set band and channels 8–15 for US915/AU915 on Milesight gateways; keep Class A and FPort 85.
4. **Join and decode the basic packet.** Confirm `ff 0b`, `ff 16`, `ff 09`, `ff 0a`, `ff 0f` and that the versions match the decoder branch.
5. **Decode a periodic packet.** Check battery and all six values against ToolBox; remember rainfall is accumulated.
6. **Exercise report interval, storage and retransmission.** Use a short test interval, confirm a stored record, then restore site values; test retransmission deliberately before relying on it.
7. **Exercise one alarm.** Confirm `83 67` and constant collecting, then restore the threshold. Verify `ff 06` against firmware.
8. **Install at final height.** Confirm arrow, level, cable, solar angle and panel orientation; re-check join and uplink in those positions.
9. **Record the asset.** Save coordinates, height, band, channel plan, network server, key source, time zone, intervals, rainfall phase, storage/retransmission settings and last good payload.

The most common service calls are usually configuration or siting, not sensor failure:

| Symptom                                  | First checks                                                                                                                                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No join                                  | Band and channel plan; gateway coverage at the installed height; AppKey rule for the manufacturing date; OTAA versus ABP; application port 85; antenna shadowing by the panel or metal pole.           |
| Join succeeds, values do not decode      | Firmware version; V1 versus V1.1 rainfall layout; whether the decoder is the `wts-series/wts506` branch; whether the frame is a periodic, alarm or historical record.                                  |
| Wind direction looks plausible but wrong | North-arrow alignment, magnetic versus true north, pole lean, nearby obstruction; check the angle against a known compass bearing over several readings.                                               |
| Wind speed reads zero or noisy           | Ice, snow, dirt or a bird dropping on the acoustic path; check the sensor is level and clear; do not probe the transducers with a tool.                                                                |
| Rainfall does not increase               | Rainfall accumulation phase interval; whether the event is below the rain sensor's practical sensitivity; debris or standing water on the surface; V1 versus V1.1 decoding; counter saturation at 255. |
| Pressure reads lower than expected       | The sensor reports absolute pressure, not sea-level pressure; apply altitude and a documented reduction method if relative pressure is needed.                                                         |
| Battery falls in summer                  | The 45 °C charging cut-off, panel shade, panel angle, hub ventilation; a long retransmission backlog after an outage.                                                                                  |
| Historical query returns `01` or `02`    | Time zone and device clock; storage enabled; timestamp range; whether the range exceeds 300 records; whether the query is being sent as a Class A downlink.                                            |
| No history appears after a query         | The reply `fc 6b`/`fc 6c` value; the retrievability interval; the network server log for the `21 ce` packets; storage was enabled before the event.                                                    |
| Data duplicate after a power cycle       | The documented reboot rule re-sends all retransmission data if the previous retransmission was incomplete. Deduplicate by timestamp in the network server.                                             |

Do not open the sensor head or scrape the transducers. The guide asks for a soft moistened cloth and mild detergent, natural melting of snow and ice, and no damage to the sensor or panel surfaces. Clean the solar panel on schedule because dust, sand and droppings reduce charging. If a fault remains, collect the Device EUI, firmware, band, gateway, network server, exact hex frames, timestamps, battery reading and installation photographs, then contact `iot.support@milesight.com` or the support portal.

### Maintenance, firmware and factory reset

Inspect seasonally and after severe weather: panel, rain surface, transducers, north arrow, pole clamps, bracket angle and both M12 connections. A loose clamp or cracked gland can admit water despite the IP67 hub. Judge battery by a week's trend, not one reading.

Firmware updates use the NFC ToolBox app or PC ToolBox over USB Type-C; only the Android app supports the app upgrade path, and ToolBox must not be used during the write. Do not power off the hub. After upgrading, re-read the basic packet and decode periodic and historical frames with the matching branch; re-check rainfall parsers because V1.1 changed the format.

Backup and restore work only between the **same model and frequency band**. App templates can be exported as JSON; PC templates are exported/imported from Maintenance. Treat templates as credentials if they contain keys.

Factory reset is available by holding the internal button for more than 10 seconds until quick blinking, by the app's Reset action, or via PC Maintenance > Backup and Reset. Reset restores `123456` and default keys, so keep provisioning ready. Record the password owner, key source, network registration, gateway owner, firmware and last key rotation. Weather data may be public, but an exposed AppKey or ToolBox password allows frame injection or reconfiguration.

### Frequently asked questions

**Is the WTS506 one device or three?** It is a three-part system: the WTS506 sensor, the WTS Hub and the solar panel. The sensor measures; the hub communicates, stores and powers the station.

**What does the WTS506 measure?** Temperature, relative humidity, wind speed, wind direction, absolute barometric pressure and accumulated rainfall.

**Does it have a tipping bucket or cups?** No. Wind is ultrasonic and rainfall is piezoelectric. That removes mechanical wear but makes the exposed sensing surfaces important for maintenance.

**What LoRaWAN class is it?** Fixed Class A. It opens receive windows after uplinks; it is not a Class C continuous receiver.

**Which LoRaWAN versions are supported?** V1.0.2 and V1.0.3. V1.0.3 is required for network-server time synchronization.

**What are the default keys?** The AppEUI is `24E124C0002A0001`. Since Q4 2025 the AppKey is the Device EUI repeated twice; earlier devices use `5572404C696E6B4C6F52613230313823`. The same fixed string is the default ABP NwkSKey and AppSKey. Change these for production.

**Can I power it from mains or USB?** No mains input is documented. It is solar powered, with internal batteries; the USB Type-C port is for configuration and console access.

**How long does it run without sunlight?** The product page claims up to seven days, or at least a week. The datasheet gives no universal runtime curve. Actual reserve depends on reporting interval, spreading factor, retransmission, temperature and battery condition.

**Why does charging stop on a hot day?** The guide says the device cannot be charged above 45 °C. This protects the lithium cells; it does not change the sensor's −40 to +85 °C or hub's −20 to +60 °C operating ranges.

**How much history can it store?** 19,000 records. A full record contains six measurements and a timestamp, so at the 10-minute default that is about 132 days; at one minute it is about 13 days. The ToolBox app exports only the last 14 days.

**How do I download older history?** Use the historical-data enquiry `fd 6b` for a point or `fd 6c` for a range; the device returns `21 ce` records at the retrievability interval. A range returns no more than 300 records.

**What is the difference between `08 77` and `08 ec`?** The first is the V1 rainfall layout (two-byte total); the second is the V1.1 layout (four-byte total). Check the firmware and the decoder.

**Why does the rainfall counter freeze at 255?** The guide says it counts uplinks within an accumulation phase and does not wrap. Start a new phase or account for saturation in the dashboard.

**Is barometric pressure sea-level corrected?** No. It is an absolute pressure sensor. Apply altitude correction outside the device if relative pressure is required.

**Can I point the north arrow with a phone compass?** The guide says to use a compass, but meteorological direction is relative to true north. Apply magnetic declination or use a GNSS/survey reference.

**Can I configure it without opening the hub?** Yes, via NFC with the Milesight ToolBox app. USB Type-C is the alternative for PC ToolBox and console access.

**Can I use it with a non-Milesight network server?** The datasheet says it is compliant with standard LoRaWAN gateways and network servers. OTAA, the AppEUI, the band and FPort 85 are the usual provisioning points; Milesight IoT Cloud requires OTAA.

**Is the WTS506 a reference sensor?** No. Milesight's safety instruction explicitly says it is not intended to be used as a reference sensor. Use it for monitoring and operational decisions with appropriate calibration and site validation.

### Siting, exposure and the measurement envelope of an ultrasonic weather station

**Site the WTS506 as a weather station, not as a convenient box on a wall.** The official rules are specific: stay within gateway range; keep high buildings, trees and poles away, preferably at a distance of ten times their height; keep more than two metres from radar and away from transmitters, chimneys and vents; and keep fences or plants above one metre at least ten metres away. Put the sensor head where the wind and rain reach it before the building does, and keep the solar panel clear of the shadow of that same building. A pole on the shaded north side of a roof can be electrically healthy and still produce a microclimate rather than the weather around the site.

**Read the six quantities with their physical limits in mind.** Temperature and humidity are protected by the sensor housing, but radiant heat from a roof or air conditioning exhaust still changes them. Wind direction is relative to the arrow on the sensor; use true north and check the pole is level. Pressure is absolute, so a mountain dashboard must apply station altitude before calling it sea-level pressure. Rainfall is an accumulated total with a phase counter that saturates at 255 and clears at the configured phase or 1,000 mm, so aggregate resets rather than subtracting adjacent readings.

| Quantity            | Sensor principle        | Documented range | Accuracy                               | Resolution |
| ------------------- | ----------------------- | ---------------- | -------------------------------------- | ---------- |
| Temperature         | Thermistor              | −40 to +85 °C    | ±0.3 °C                                | 0.1 °C     |
| Humidity            | Capacitive              | 0 to 100 % RH    | ±3 % RH                                | 0.5 % RH   |
| Wind direction      | Ultrasonic              | 0 to 360°        | ±3°                                    | 0.1°       |
| Wind speed          | Ultrasonic              | 0 to 60 m/s      | ±0.3 m/s or ±3 %, whichever is greater | 0.1 m/s    |
| Barometric pressure | Piezoresistive absolute | 500 to 1100 hPa  | ±0.5 hPa                               | 0.1 hPa    |
| Rainfall            | Piezoelectric           | 0 to 1000 mm     | ±0.5 mm below 10 mm, ±5 % above 10 mm  | 0.01 mm    |

**Ultrasonic wind and piezoelectric rain are solid-state measurements, and that changes how they fail.** There is no spinning cup, no wind vane and no tipping bucket, so there is nothing to seize or to wear; the instrument derives wind from time-of-flight differences across its transducer paths and rainfall from the acoustic signature of drops striking the plate. The practical consequences are that snow, hail, standing water in the rain plate and dense spray are the conditions to design around rather than mechanical wear, and that a reading that looks frozen during a storm is more likely a blocked plate or a flooded path than a broken sensor. The aerodynamic body must be level and its reference arrow must point to true north — magnetic north differs from true north by the local declination, and the error is silent because the instrument still reports a plausible 0–360° value, just offset by a fixed number of degrees for the life of the installation.

**Interval, storage and power are one design decision.** The station reports on an interval and stores locally when the network cannot be reached; the two together decide how much of a storm you can recover. Each stored `21 ce` record contains all six measurements and a timestamp, so a 19,000-record buffer covers roughly 132 days at the 10-minute default and roughly 13 days at a one-minute interval. That is a long window for a network outage, but it is not a licence to leave the station offline: retransmission adds uplinks, consumes battery, and can replay the same backlog more than once if the hub is rebooted before recovery finishes. Raising the reporting interval and the retransmission window, and checking that the solar panel has a clear southern exposure with the bracket angle matched to the latitude, is what turns a good weather station into a reliable weather record.

![Milesight WTS506 IoT weather station with integrated sensor array and WTS Hub](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-wts506.png)

_The complete WTS506: the six-parameter sensor head mounted above its bracket, the solar-powered WTS Hub and the 15 W panel that keeps the station running through darkness and cloudy weather. Image: Milesight._ ![Milesight WTS506 weather station sensor array detail](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-panel-small.png)

_The exposed sensor body is where the ultrasonic wind paths and the piezoelectric rain plate sit. There are no cups, vane or tipping bucket; snow, ice, standing water and debris are the conditions to inspect after severe weather. Image: Milesight._ ![Milesight WTS Hub LoRaWAN data logger unit](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-hub-small.png)

_The WTS Hub carries the LoRaWAN radio, internal antenna, batteries, power/reset button, LED, USB Type-C service port and the 19,000-record store. Its two M12 A-coded male interfaces are for 15 V solar power and sensor data. Image: Milesight._ ![Milesight WTS506 LoRaWAN-based weather station data path](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-lorawan-based.png)

_The measurement path: six sensors in the head feed the Class A WTS Hub, which transmits on FPort 85 to a LoRaWAN gateway and network server. The station is not a standalone logger and needs a gateway for remote data. Image: Milesight._ ![Milesight WTS506 data storage and retransmission after network loss](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-retransmission.png)

_When storage and retransmission are enabled, a rejoin-mode network loss creates a lost-data point and the hub replays timestamped `21 ce` records after reconnection. The default retransmission interval is 600 seconds. Image: Milesight._ ![Milesight WTS506 weather station pole installation and solar panel mounting](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-installation.png)

_The panel bracket offers 20°, 40° and 60° positions and clamps to the pole with hose clamps; the hub fixes to its bracket, the solar cable goes to the left interface and the sensor cable to the right. Image: Milesight._ ![Milesight WTS506 weather station in a smart agriculture deployment](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-smart-agriculture.png)

_An agricultural deployment needs the station above the crop canopy, away from irrigation sprays and heat sources, with the north arrow aligned and the solar panel clear of shade for as much of the day as possible. Image: Milesight._ ![Milesight WTS506 robust outdoor weather station construction](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-robust-rugged.png)

_The sensor is a white aluminium-alloy IP65 assembly and the hub is IP67 when its connectors and cover are correctly seated. The datasheet also describes waterproof, UV-proof and salt-spray-resistant construction. Image: Milesight._ ![Milesight WTS506 weather station large local data storage capacity](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/wts305-wts50x/iot-weather-station-store-capacity.png)

_The hub stores 19,000 entries. A full historical record contains six measurements and a timestamp, covering roughly 132 days at the 10-minute default or 13 days at a one-minute interval. Image: Milesight._

### Official downloads and reference conflicts

| Official source                            | Link                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------ |
| WTS506 product page                        | https://www.milesight.com/iot/product/lorawan-sensor/wts506                    |
| WTS506 datasheet                           | https://resource.milesight.com/milesight/iot/document/wts506-datasheet-en.pdf  |
| WTS506 user guide (V1.1)                   | https://resource.milesight.com/milesight/iot/document/wts506-user-guide-en.pdf |
| Official Milesight SensorDecoders (WTS506) | https://github.com/Milesight-IoT/SensorDecoders/tree/main/wts-series/wts506    |
| Milesight document centre                  | https://www.milesight.com/products/docs/en/                                    |
| Milesight download centre                  | https://www.milesight.com/iot/resources/download-center/                       |
| Milesight support portal                   | https://support.milesight-iot.com                                              |

**Documented conflicts and gaps.**

1. **The workbook price is a decimal error.** Row 129 prints `€3.21288` for `MIL-WTS506-868M`, while the other rows use two decimal places. The listing is also described as "Single listing / match not confirmed" and the SKU as URL-derived. Confirm price, band and bundle with the supplier; do not quote €3.21.
2. **The product has three official names for three scopes.** The guide and product page call the system "WTS506 IoT Weather Station"; the datasheet lists "WTS506" under "WTS Sensors" and describes "WTS Sensors, WTS Hub and solar panel"; the product page shows a "Professional Version / RECOMMENDED WTS506" label and uses `wts305-wts50x` asset paths. No sibling WTS datasheet or guide was reviewed, so buyers should ask for the full family matrix.
3. **Rainfall changed between V1.0 and V1.1.** The V1.1 revision history says the rainfall payload definition changed. The guide documents only `08 ec` (5 B) and `21 ce` (17 B); the decoder README also documents the older `08 77` (3 B) and `20 ce` (15 B). Confirm firmware before decoding.
4. **The threshold CTRL byte contradicts its own worked example.** The table says bit 7 is `1`, but the rainfall example uses `5a`, whose bit 7 is `0`, and the guide's `01 011 010` breakdown is not the same bit grouping as the table. Confirm the control byte against the installed firmware before enabling alarms.
5. **The collecting-interval unit disagrees.** The settings page gives 1–1080 minutes; the `ff bb` downlink table says bytes 2–3 are seconds. The two cannot both be right for the same field. Field-test the value before changing an alarm interval.
6. **The temperature alarm example arithmetic is wrong.** `00 01` renders as `0x0100` = 256, or 25.6 °C, but the guide prints `01 00 = 255/10 = 25.5 °C`. Use little-endian decoding and verify against a known reading.
7. **`ff 6a` has two meanings.** Selector byte `00` sets the retransmission interval (default 600 s); selector byte `01` sets the retrievability interval (default 60 s). An encoder that omits the selector will configure the wrong field.
8. **Rainfall frame counter saturates and resets.** The counter runs to 255 and stays there until a new accumulation phase; it resets at the new phase. The accumulation also clears at the configured time range or 1000 mm. A dashboard that assumes a free-running counter will mis-handle both the saturation and the reset.
9. **Default keys are public and changed by date.** Devices since Q4 2025 use the Device EUI repeated twice; earlier devices use `5572404C696E6B4C6F52613230313823`; the ABP session keys use the same fixed string. Provisioning tools must branch on manufacturing date and must not leave defaults in production.
10. **The decoder README contains extra and inconsistent fields.** It lists `ff ff` TSL version and `ff fe` reset event, neither in the guide's Basic Information table. It prints serial-number length `2` for an 8-byte field. Use the guide's length for the parser and allow the extra fields for forward compatibility.
11. **Battery wording is unusual.** The datasheet prints `2 × 2550 mAh ICR18650/26V chargeable batteries`. The `/26V` suffix is not a conventional pack-voltage notation. Confirm the battery pack specification and replacement path with Milesight before ordering or servicing cells.
12. **Runtime and range are marketing claims, not datasheet guarantees.** The product page claims "up to seven days" / "at least a week without sunlight" and 2 km urban / 15 km rural transmission; the datasheet gives 15 km line-of-sight rural and no universal runtime curve. Site geometry, reporting interval, spreading factor and retransmission decide the real result.
13. **Protective-feature wording is broader than the rating table.** The features section says "waterproof, UV-proof and salt spray resistant"; the specification table gives IP65 for the sensor and IP67 for the hub. It does not give a salt-spray test standard or a UV exposure rating. Treat the feature words as construction claims and the IP ratings as the documented ingress limits.
14. **The solar panel's "Minimal Power" row is ambiguous.** The datasheet prints 14.5 W (±5 %) after a 15 W maximum. "Minimal power" is not a conventional specification; use 15 W maximum and the panel's measured site yield for sizing rather than treating 14.5 W as a guaranteed minimum.
15. **The installation angle is coarse and the north instruction is ambiguous.** The bracket offers three fixed angles (20°, 40°, 60°), not a continuous latitude adjustment, and the guide says to face the arrow north "according to a compass" without mentioning true north versus magnetic north. Apply local declination and record the final angle and alignment.
16. **Mounting descriptions differ slightly.** The datasheet gives "Pole Mounting" for the sensor, "Screw Mounting" for the hub and "Pole Mounting" for the panel; the product page uses "Side-of-Pole Mounting". The physical sequence is the one in the guide's installation chapter: both brackets clamp to the pole with hose clamps and the hub is screwed to its bracket.
17. **The network time sync sets time only.** The guide explicitly says the network-server route gets the time but not the time zone. A station that relies only on `DeviceTimeReq` can have correct UTC and a wrong local timestamp or rainfall schedule.
18. **The guide does not publish a complete energy budget.** Reporting interval, spreading factor, Tx power, retransmission, temperature and panel orientation all affect battery life, but the guide gives no runtime table. Size the solar panel for the site's worst month and monitor battery trend before relying on a winter deployment.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [Milesight EM300-TH temperature and humidity sensor](milesight-em300-th-temperature-humidity-sensor.md) · [Milesight EM500-LGT light sensor](milesight-em500-lgt-light-sensor.md) · [Milesight EM500-SMTC soil sensor](milesight-em500-smtc-soil-moisture-sensor.md) · [Milesight AM102 indoor IAQ sensor](milesight-am102-am102l-indoor-iaq-sensor.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
