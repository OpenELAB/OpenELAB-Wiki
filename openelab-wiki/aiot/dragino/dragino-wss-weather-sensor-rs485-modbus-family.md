---
description: >-
  Dragino WSS-08 to WSS-27 RS485/Modbus weather sensor guide: model comparison,
  WSS-08 pulse output, WSS-09 nine-in-one, WSS-22 wind, WSS-23 CO₂/PM, WSS-24
  rain/snow, WSS-25 old versus new, WSS-26 K-val
keywords:
  - Dragino WSS weather sensor
  - WSS-08 optical rain gauge
  - WSS-09 nine in one weather station
  - WSS-22 wind speed direction
  - WSS-23 CO2 PM2.5 PM10
  - WSS-24 rain snow detect
  - WSS-25 old new difference
  - WSS-26 total solar radiation
  - WSS-27 PAR sensor
  - Dragino WSC2-L Modbus
  - WSS RS485 4800 baud
  - WSS-26 K value 0x0053
  - Dragino weather station sensors
  - WSS-08 pulse output
  - Dragino WSS troubleshooting
---

# Dragino WSS Weather Sensors: WSS-08 to WSS-27 Modbus Family, Wiring, Calibration and Selection

{% hint style="info" %}
**An RS485/Modbus RTU weather and air-quality sensor family for a WSC2-L host or third-party Modbus master.** The models cover optical rain, nine-in-one weather, wind, CO₂/PM, rain/snow, temperature-humidity-illuminance-pressure, total solar radiation and PAR. Only the WSS-08 is different: it is a pulse rain gauge wired to the host Count input. None has a LoRa radio, battery or network identity of its own.
{% endhint %}

### What Dragino WSS RS485/Modbus weather sensor family (WSS-08 to WSS-27) is — and what it is not

The Dragino WSS family is a set of **powered RS485/Modbus RTU weather and air-quality sensors** for an external Modbus master. In a Dragino installation the master is normally the **WSC2-L**, which supplies power, polls the sensor and forwards readings over its own LoRaWAN link. The WSS product itself has no antenna, LoRa radio, battery, network server or uplink port. A third-party Modbus master can read it subject to the same electrical and protocol limits.

| Model  | What it measures                                                                       | Interface                                    |
| ------ | -------------------------------------------------------------------------------------- | -------------------------------------------- |
| WSS-08 | Optical rain gauge, 0.1 mm per pulse                                                   | **Pulse**, to the host Count pin — not RS485 |
| WSS-09 | Wind speed/direction, temperature, humidity, pressure, noise, PM2.5, PM10, illuminance | RS485                                        |
| WSS-22 | Ultrasonic wind speed and direction                                                    | RS485                                        |
| WSS-23 | CO₂ by NDIR, PM2.5 and PM10 by laser scattering                                        | RS485                                        |
| WSS-24 | Rain or snow presence, with automatic surface heating                                  | RS485                                        |
| WSS-25 | Temperature, humidity, pressure and illuminance; old and new versions                  | RS485                                        |
| WSS-26 | Total solar radiation, 300–3000 nm                                                     | RS485                                        |
| WSS-27 | Photosynthetically active radiation (PAR), 400–700 nm                                  | RS485                                        |

**What it is not.** These pages publish specifications, wiring and installation rules, not a register map: every RS485 model links the same **Weather\_Sensors\_Modbus\_Command\_List** folder. No page prints a Modbus slave address. The family also does not include a data logger, power supply, solar panel, mast or weather-proof junction box — the WSC2-L is a separate radio transmitter, and a WS-K2 bracket is a separate accessory.

**Three things that surprise installers.** The WSS-08 looks like the other weather sensors but is pulse-only. The WSS-22 must face north, whereas the WSS-09 has a built-in electronic compass and must simply be horizontal. And two products are both called **WSS-25**: their supply, power draw, measurement ranges and resolution differ, so the name alone is not a safe replacement specification.

### Variant, probe and order-code matrix

There are eight sensor model numbers, with WSS-25 split into old and new versions. None has a regional band suffix because none contains a radio; the radio band belongs to the WSC2-L host.

| Orderable model | Distinguishing version or contents                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| WSS-08          | Optical rain gauge; older and newer wiring drawings; pulse output                                            |
| WSS-09          | Complete nine-in-one weather station; older and newer wiring drawings                                        |
| WSS-22          | Integrated ultrasonic wind speed and direction sensor                                                        |
| WSS-23          | CO₂, PM2.5 and PM10 sensor in a weather-proof shield                                                         |
| WSS-24          | Rain/snow detector with an ENIG grid electrode and automatic heater                                          |
| WSS-25 (new)    | 4-in-1 temperature, humidity, pressure, illuminance; 10–30 VDC, 0.8 W maximum                                |
| WSS-25 (old)    | Same four quantities and same wiring, but 12–24 VDC, 4 mA at 12 V and different ranges                       |
| WSS-26          | Total solar radiation sensor with adjustable K-value                                                         |
| WSS-27          | PAR quantum sensor                                                                                           |
| WS-K2           | Pole-mounting bracket accessory listed in the retailer workbook; **no dedicated Dragino WSS page was found** |

**WSS-25 old versus new.** The new page says its wiring is the same as the previous version, but the new unit accepts 10–30 VDC and up to 0.8 W, while the old accepts 12–24 VDC at 4 mA/12 V. Temperature rises from −30…70 °C to −40…120 °C; humidity from 0–100 % to 0–99 %; pressure from 10–1100 hPa to 0–120 kPa; and illuminance from switchable 2/20/200 kLux at 10 lux to 0–200,000 lux at 1 lux. The retailer workbook has one WSS-25 row and cannot identify which version a seller holds.

**WS-K2 bracket.** The workbook lists WS-K2 at Antratek (€35.64 incl. VAT, €29.95 excl.) and describes it as pole-mounting hardware. No Dragino model page for WS-K2 was found in the WSS set; confirm that the bracket suits the exact sensor and pole before ordering. Other models show brackets or installation views in their dimensional drawings, but those are not listed as separate order codes.

### Official specifications

Specifications below are quoted from each model’s §1. Values are sensor specifications; the accuracy of the complete station also includes the reference, mounting, contamination and any host scaling.

| Model      | Supply / power                                             | Measurement specification                                                                                                                                                                                                                                                                                                        | Environment                                              |
| ---------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| WSS-08     | 9–30 VDC; 0.24 W at 12 V (<20 mA); **pulse**, 0.1 mm/pulse | 6 cm sense diameter; ±5 %; maximum 24 mm/min                                                                                                                                                                                                                                                                                     | −40…60 °C; 0–99 %RH, no dew                              |
| WSS-09     | 10–30 VDC; 1.2 W maximum                                   | Wind 0–60 m/s, ±(0.2 + 0.02·v) m/s, ultrasonic and no start speed; direction 0–359, ±3°, electronic compass; temperature −40…80 °C, ±0.5 °C; RH 0–99 %, ±3 % typical; pressure 0–120 kPa, ±0.15 kPa at 25 °C/101 kPa; noise 30–120 dB, ±0.5 dB; PM2.5/PM10 0–1000 µg/m³, ±3 % FS, 1 µg/m³; illuminance 0–200k lux, ±7 % at 25 °C | Must be installed horizontally                           |
| WSS-22     | 5–24 VDC; 13 mA at 12 V; 2 m cable                         | Wind 0–60 m/s, start ≤0.3 m/s, ±(0.3 + 0.03V) m/s; direction 0–360°, ±1°                                                                                                                                                                                                                                                         | −30…70 °C; <100 %RH, no dew; PC housing                  |
| WSS-23     | 7–24 VDC; 50 mA at 12 V; 3 min pre-heat                    | CO₂ 0–5000 ppm, ±3 % FS at 25 °C, 1 ppm, NDIR with internal temperature compensation; PM2.5/PM10 0–1000 µg/m³, ±3 % FS, 1 µg/m³, laser scattering                                                                                                                                                                                | CO₂ 0–50 °C / 0–95 %RH; PM −30…50 °C / 15–80 %RH, no dew |
| WSS-24     | 12–24 VDC; 12 mA at 12 V idle, 94 mA heating               | Rain/snow presence; ENIG grid electrode; auto-heat below 15 °C, stops at 25 °C default                                                                                                                                                                                                                                           | −30…70 °C; 10–90 %RH; install at 15°                     |
| WSS-25 new | 10–30 VDC; 0.8 W maximum                                   | Temperature −40…120 °C, 0.1 °C, ±0.5 °C at 25 °C, ≤0.1 °C/year, τ≤25 s; RH 0–99 %, 0.1 %, ±3 % at 60 %RH/25 °C, ≤1 %/year, τ≤8 s; pressure 0–120 kPa, 0.1 kPa, ±0.15 kPa at 25 °C/101 kPa, “−0.1 kPa/year”, τ≤2 s; illuminance 0–200,000 lux, 1 lux, ±7 % at 25 °C, ≤5 %/year, τ≤2 s                                             | Radiation shield; Modbus RTU                             |
| WSS-25 old | 12–24 VDC; 4 mA at 12 V                                    | Temperature −30…70 °C, 0.1 °C, ±0.5 °C; RH 0–100 %, 0.1 %, ±3 %; pressure 10–1100 hPa, 0.1 hPa, ±0.1 hPa; illuminance 0–2/20/200 kLux, 10 lux, ±3 % FS                                                                                                                                                                           | −30…70 °C; 10–90 %RH                                     |
| WSS-26     | 5–24 VDC; 4 mA at 12 V                                     | Spectrum 0.3–3 µm (300–3000 nm); 0–2000 W/m², 0.1 W/m², ±3 %; yearly stability ≤±2 %; cosine ≤7 % at 10° sun angle; temperature effect ±2 % from −10…40 °C; can measure reflected radiation if the sensing face points down                                                                                                      | −40…70 °C; 10–90 %RH                                     |
| WSS-27     | 5–24 VDC; 5 mA at 12 V and 6 mA at 5 V                     | Spectrum 400–700 nm; 0–2500 µmol/m²·s, 1 µmol/m²·s, ±2 %; yearly stability ≤±2 %; stable time 5 s                                                                                                                                                                                                                                | −30…75 °C; 10–90 %RH                                     |

All RS485 models state **4800 baud with a WSC2-L host**. The WSS-22, WSS-23 and WSS-24 pages print an operating humidity limit, but no IP rating; protect the cable glands and connectors regardless. The WSS-25 new response-time constants are τ63 at 1 m/s internal airflow.

### Specifications the manual does not publish

The model pages leave several procurement details open. They do **not** reproduce the Modbus register map — every RS485 page links the shared command list instead — and none prints the sensor’s slave address, supported baud rates other than the 4800 used with WSC2-L, parity/stop settings, bus termination or maximum cable length. There is no IP rating, package weight or box dimension for the sensors, and no list of included cable, gland or mounting hardware; only WSS-22 states a 2 m cable. No order code separates WSS-25 old from new. The WSS-24 page gives 15 °C/25 °C heater thresholds without saying whether they are configurable. Field calibration is described only for WSS-26’s K-value. WSS-09/22 accuracy conditions and WSS-23 dust-size test conditions are sparse, and only WSS-25 new gives response times and long-term drift. Confirm these with Dragino or the distributor.

### Retailer claims versus the official manual

The 18 December 2026 Dragino retailer comparison workbook lists the sensors below. Prices are snapshots; IoT-Shop is incl. VAT, EXP-Tech excl. VAT, and Antratek carries no WSS sensor rows in this workbook apart from WS-K2.

| Product                     | IoT-Shop (EUR incl. VAT) | Antratek (EUR)        | EXP-Tech (EUR excl. VAT) |
| --------------------------- | ------------------------ | --------------------- | ------------------------ |
| WSS-08                      | €98.65                   | —                     | —                        |
| WSS-09                      | €767.43                  | —                     | €525.00                  |
| WSS-22                      | €106.98                  | —                     | €76.80                   |
| WSS-23                      | €154.58                  | —                     | €120.00                  |
| WSS-24                      | €59.38                   | —                     | €43.20                   |
| WSS-25 (version not stated) | €112.93                  | —                     | €83.20                   |
| WSS-26                      | €275.96                  | —                     | €229.00                  |
| WSS-27                      | €309.28                  | —                     | €232.00                  |
| WS-K2 bracket               | —                        | €35.64 (€29.95 excl.) | —                        |

A missing seller cell means no row in the workbook, not proof that the seller never stocks it. The WSS-25 row cannot tell old from new: ask the seller for the supply range (10–30 V new, 12–24 V old) and temperature range before ordering. Prices also exclude the host, power supply, mounting and cable unless a listing says otherwise.

### The official illustrations: what each figure shows

![WSS-08 older version wiring](https://wiki.dragino.com/assets/images/image-20241127091433-1-3d7673c94cd274e300636f882a49fe69.jpeg)

_WSS-08 older wiring: supply and pulse output to the host Count input, not RS485. Source: Dragino WSS-08 §2.1._

![WSS-08 new version wiring](https://wiki.dragino.com/assets/images/image-20250505193511-9-23e055910eafd273a363cb1584199133.png)

_WSS-08 new wiring: confirm the pulse and supply conductors against the unit received. Source: Dragino WSS-08 §2.2._

![WSS-08 mechanical drawing](https://wiki.dragino.com/assets/images/image-20240714164433-1-a30ad99411280e79c6bb15dba6b8e86e.png)

_WSS-08 device, bracket and sensing dimensions; the 6 cm sense area sits in the optical head. Source: Dragino WSS-08 §3._

![WSS-08 installed without bracket](https://wiki.dragino.com/assets/images/image-20240714164856-4-d99fd5a609329764c7b9d0e25b5842aa.png)

_WSS-08 mounting without the bracket; keep the optical window level and open to the sky. Source: Dragino WSS-08 §3._

![WSS-09 older version wiring](https://wiki.dragino.com/assets/images/image-20240714104450-1-b38874620971922a2d66d4654041bf84.png)

_WSS-09 older wiring: external supply and RS485 A/B to the host port. Source: Dragino WSS-09 §2.1._

![WSS-09 new version wiring](https://wiki.dragino.com/assets/images/image-20250507161616-1-50c9e82fb2b296d85a1755e80711f456.png)

_WSS-09 new wiring: check the connector version before applying power. Source: Dragino WSS-09 §2.2._

![WSS-09 mechanical and installation drawing](https://wiki.dragino.com/assets/images/image-20240714165651-5-2e29fc4ef9d678747dc67e20446fb723.png)

_WSS-09 dimensions and horizontal mounting arrangement for the nine-in-one station. Source: Dragino WSS-09 §3._

![WSS-22 wind sensor](https://wiki.dragino.com/assets/images/WSS-22-2c6548e224b31330005bf8aa06c06200.jpg)

_WSS-22 integrated ultrasonic wind-speed and direction sensor in its polycarbonate housing. Source: Dragino WSS-22 §1.1._

![WSS-22 wiring and 2 m cable](https://wiki.dragino.com/assets/images/image-20250505192929-2-6b624c473308a0618604a8727b619cad.png)

_WSS-22 wiring; the page specifies a 2 meter cable. Source: Dragino WSS-22 §1.3._

![WSS-22 angle mapping](https://wiki.dragino.com/assets/images/1656056303845-585-46cfe596bbc0d4e582045aeb58fcf88f.png)

_WSS-22 angle map used to relate the reported direction to the sensor’s north reference. Source: Dragino WSS-22 §1.5._

![WSS-22 north alignment](https://wiki.dragino.com/assets/images/1746441560175-162-6d23a4fdd0bb1ea085ea5b0cc417df59.png)

_WSS-22 installation notice: the sensor must face north; do not power it while connecting cables. Source: Dragino WSS-22 §1.6._

![WSS-23 wiring and power](https://wiki.dragino.com/assets/images/image-20250505193033-4-a763fa61fc51e4c0856a65ca2340a50f.png)

_WSS-23 wiring; the page prints 50 mA at 12 V for the CO₂ and particulate sensor. Source: Dragino WSS-23 §1.3._

![WSS-23 wiring safety notice](https://wiki.dragino.com/assets/images/1656056751153-304-fd16bc07c6ddb0567da346fcb0a9ff7f.png)

_WSS-23 notice: do not power on while connecting cables; double-check wiring before applying power. Source: Dragino WSS-23 §1.5._

![WSS-24 15 degree mounting](https://wiki.dragino.com/assets/images/1656056873783-780-6c122654ccb224a73d767b0afd31240e.png)

_WSS-24 installation notice: mount at 15° so water and snow leave the heated sensing grid. Source: Dragino WSS-24 §1.5._

![WSS-25 new version wiring](https://wiki.dragino.com/assets/images/image-20250505193252-6-c55e5d70e7c9821c05218a7f07befc85.png)

_WSS-25 new wiring: the page states that it is the same as the previous WSS-25 version. Source: Dragino WSS-25 new §1.3._

![WSS-25 old version wiring](https://wiki.dragino.com/assets/images/image-20250505193313-7-2a4b40d8b17f8a10114efaa45e57652f.png)

_WSS-25 old wiring; the old version is rated 4 mA at 12 V. Source: Dragino WSS-25 old §1.3._

![WSS-26 wiring safety notice](https://wiki.dragino.com/assets/images/1656057369259-804-50bce3cc04f83bd0508915ad57e1ace5.png)

_WSS-26 installation notice: do not power while wiring; level and unshade the radiation head. Source: Dragino WSS-26 §1.5._

![WSS-27 wiring and power](https://wiki.dragino.com/assets/images/image-20250505193330-8-cbb050438506e77da1cc532053f19104.png)

_WSS-27 wiring; the page prints 5 mA at 12 V and 6 mA at 5 V. Source: Dragino WSS-27 §1.2._

![WSS-27 wiring safety notice](https://wiki.dragino.com/assets/images/1656057557191-895-50bce3cc04f83bd0508915ad57e1ace5.png)

_WSS-27 installation notice: disconnect power before wiring and give the PAR sensor a clear sky view. Source: Dragino WSS-27 §1.4._

### Packing, accessories and physical installation

Dragino publishes no formal box list or package weight for these sensors. Treat the sensor itself, any captive cable shown in §1, and a separate power supply and Modbus host as the minimum installation bill of materials. WSS-22 is the only page that explicitly states a cable length (2 m); the others show wiring colours and connector illustrations but no length. No WSC2-L, 12 V supply, solar panel, mast, junction box or cable gland is included with a WSS sensor.

**RS485 models.** Use a common external DC rail within each model’s range; 12 V suits the family. Wire supply and RS485 A/B to the host port, with the screen earthed at one end only. Do not power the unit while wiring — WSS-23, WSS-26 and WSS-27 say so explicitly, and it is the safe rule for every model. Keep the bus away from mains and switched inductive loads. If a sensor is silent, swapping A and B once is the first test because the pair is differential.

**Model-specific installation.** WSS-09 must be horizontal. WSS-22 must point north according to §1.6 and uses the angle map in §1.5. WSS-24 must be installed at 15°, its heating face able to shed water. WSS-23 needs a clear optical path and 3 minutes of pre-heat. WSS-26 should be level, unshaded and with its sensing face upward for total radiation (downward for reflected radiation). WSS-27 must view the whole sky, unobstructed, and settle for 5 s.

**WSS-08 is the exception.** Its wiring is a power pair plus pulse output; connect the pulse wire to the WSC2-L **Count** input, not RS485. The newer and older wiring drawings differ, so match the unit received to §2.1 or §2.2. Mount it level and clear of overhanging foliage. Keep the sensing window clean and avoid parking a sprinkler or roof drip directly above it.

### Data path: Modbus registers, WSC2-L segments and MSP mode

There is no LoRaWAN port number in a WSS sensor. An RS485 model exposes Modbus RTU registers; the WSC2-L, or another master, sends a query and receives a binary reply, then the WSC2-L encodes the scaled readings into its own uplink. The WSS pages point to one shared **Weather\_Sensors\_Modbus\_Command\_List** folder for the register numbers, byte order, scaling and function codes. This guide does not invent a register map that the model pages do not print.

In the WSC2-L, an `AT+DYSENSOR` definition binds a host segment to the sensor query and scaling. Its Type\_Code is `A1`–`A4`; the host uplink segment starts with that code and a length byte, for example `A1 02 00 00`. The query command embedded in the definition must not exceed **10 bytes**. Up to four third-party RS485 sensors share the host, at 4800 baud; a WSS-09 uses one slot despite its nine measurements.

**MSP mode** (WSC2-L v1.1.1) applies to WSS-22 and WSS-09. `AT+MSP=1` appends four bytes containing maximum and average wind speed for the reporting period. If both models are connected, the WSS-09 wind reading wins. Enabling MSP changes the host segment length, so update the decoder before deployment.

**WSS-08** produces pulses rather than a register value: 0.1 mm of rain per pulse. The host counts pulses over its reporting interval; the host configuration must provide the conversion from count to millimetres. It does not appear on the RS485 bus and does not use the Modbus command list despite that link appearing on its page.

**WSS-26 K-value.** The only per-model calibration register described on the WSS pages is the WSS-26’s K-value at **`0x0053`**, default `0x03E8` (1000). Values below 1000 reduce the output and values above increase it. If a secondary sensor reads 2000 while the trusted reference reads 1500, the ratio is `1500/2000 = 0.75`; `0.75 × 1000 = 750 = 0x02EE`. The page prints the command `0B 06 00 53 02 EE F8 5D`; the final two bytes are the CRC for that example and must be recalculated if the address or value changes. Never modify the reference sensor’s K-value to match a suspect one.

### WSC2-L configuration, bus settings and WSS-26 calibration

Configuration is split between the Modbus master and the sensor. The WSS-08 has no serial configuration; its pulse wire goes to the host Count input. An RS485 model is addressed and polled by the master, with its register list in the shared command list. No configuration AT-command set is published for the sensors themselves.

**Bus settings.** Dragino states **4800 baud with a WSC2-L host** on every RS485 WSS page; use 8N1 as the documented family setting. The pages do not print the slave address. Load the sensor address and query from the shared command list into the WSC2-L definition rather than guessing an address.

**WSC2-L sensor definition.** The documented form is `AT+DYSENSOR=A1,8,A103000000019CAA,8,24,1,1500`. The fields give the Type\_Code (`A1`–`A4`), lengths, hexadecimal Modbus query and expected reply, and scaling divisors. Keep the query within **10 bytes**. Remove one segment with downlink `0xE5A1` for that code, or all with `0xE5FF`. The host accepts at most **four third-party RS485 sensors at 4800 baud**.

**Wind statistics.** For WSS-22 or WSS-09, `AT+MSP=1` adds four max/average wind bytes to the host segment. With both connected, WSS-09 supplies the wind value. Decode the longer segment and check it on the bench before enabling it site-wide.

**WSS-26 calibration.** Read the current value, compare the WSS-26 with a trusted reference under the same irradiance, then write `0x0053` with the default 1000 multiplied by desired/current. The page’s 1500/2000 example gives 750 (`0x02EE`) and command `0B 06 00 53 02 EE F8 5D`. A different slave address or value requires a new CRC. Record the old and new K-values and the comparison conditions; do not calibrate at night or through cloud.

**WSS-25 old/new.** The new page says wiring is the same as the previous WSS-25, but supply and register scaling are not guaranteed identical. Check the supply label/specification, choose the matching register definition and record the version. For WSS-24, the only published heater settings are start below 15 °C and stop at 25 °C default; no command for changing them is printed. Do not power any sensor while wiring it.

### Downloads and technical documents

| Resource                                    | Link                                                                                                                                         |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| WSS-08                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-08-optical-rain-guage                                    |
| WSS-09                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-09-9-in-1-weather-station-sensor                         |
| WSS-22                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-22-integrated-wind-speed-and-direction-sensor            |
| WSS-23                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-23-co2-pm2.5-pm10                                        |
| WSS-24                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-24-rain-snow-detect                                      |
| WSS-25 new                                  | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-25-temperature-humidity-illuminance-pressure-new-version |
| WSS-25 old                                  | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-25-temperature-humidity-illuminance-pressure-old-version |
| WSS-26                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-26-total-solar-radiation-sensor                          |
| WSS-27                                      | https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/wss-27-par-photosynthetically-available-radiation            |
| Shared Modbus command list (Dropbox folder) | https://www.dropbox.com/scl/fo/kph92nn3moitvioer29cv/AGDz5bNv-F3EUxIazJVx8eg?rlkey=ds6l75g0bwjlmjwcu3uyi7s0i\&st=j22xehlj\&dl=0              |
| Dragino host-payload decoders               | https://github.com/dragino/dragino-end-node-decoder/tree/main/                                                                               |

The model pages are the authority for supply, accuracy and installation; the Dropbox folder is the authority for Modbus registers. WS-K2 has no dedicated page in this set, so order it against the bracket description in the workbook and confirm compatibility with the seller.

### Frequently asked questions

**Do I need a LoRaWAN gateway for a WSS sensor?** Not directly. A WSS-08/09/22/23/24/25/26/27 is a wired sensor; the WSC2-L or another Modbus master reads it. A gateway is needed only for the master’s LoRaWAN uplink.

**Which models use RS485?** All except WSS-08. WSS-08 is a pulse rain gauge and connects to the WSC2-L Count pin, not A/B.

**Which WSS-25 do I have?** Check supply and ranges: new is 10–30 VDC, 0.8 W maximum, −40…120 °C and 0–200,000 lux at 1 lux; old is 12–24 VDC, 4 mA at 12 V, −30…70 °C and 2/20/200 kLux at 10 lux. The name and wiring are shared, so the retailer must identify which version it sells.

**What baud rate and address?** 4800 baud with WSC2-L. No slave address is printed on the WSS pages; load the address and query from the shared command list. The WSC2-L accepts at most four RS485 sensors at 4800 baud.

**Why is the WSS-09 and WSS-22 wind reading different?** The WSS-09 has a compass and must be horizontal; the WSS-22 must face north. In MSP mode with both connected, WSS-09 wind wins. Check alignment, obstruction and MSP configuration before judging accuracy.

**Can the WSS-24 heater be adjusted?** The page states heat starts below 15 °C and stops at a default 25 °C; it gives no configuration command. Confirm with Dragino if another threshold is required. The heater raises draw from 12 to 94 mA at 12 V.

**How do I calibrate WSS-26?** Change K-value register `0x0053` (default 1000) by desired/current against a trusted reference. The page’s 1500/2000 example gives 750 = `0x02EE` and command `0B 06 00 53 02 EE F8 5D`. Do not change the reference.

**Why is there no wind speed in the host payload?** Confirm the sensor is on the RS485 bus, the definition uses the correct address/query, and MSP was set if max/average bytes are expected. For WSS-22, check north alignment and clean the ultrasonic path.

**Is WS-K2 a sensor?** No. It is a pole-mounting bracket in the retailer workbook with no dedicated Dragino page in this set. Confirm it fits the chosen sensor before ordering.

### Step-by-step: wire the sensor to a Modbus host and read it

The WSS sensors are **RS485/Modbus RTU accessories, not radio end nodes**. They have no antenna, no battery and no network identity of their own: they are powered from an external supply and read by a Modbus master, in the Dragino line typically the **WSC2-L** weather-station host or a third-party Modbus master. One exception matters from the first step: the **WSS-08** rain gauge is a **pulse** device, not a Modbus device, and connects to the Count input instead of the RS485 bus.

#### Step 1 — Confirm which sensors are on the bus and how they are powered

List every sensor to be connected: model, order code, supply voltage range, current draw and interface (RS485 or pulse). The WSS supplies differ — WSS-08 9–30 VDC, WSS-09 10–30 VDC, WSS-22 5–24 VDC, WSS-23 7–24 VDC, WSS-24 12–24 VDC, WSS-25 new 10–30 VDC and old 12–24 VDC, WSS-26 and WSS-27 5–24 VDC. A shared 12 V rail is the common choice. The sensors are powered from the external supply, not from the data line; if the supply is off, the values reported on the bus are invalid even though the master still receives frames. Size the supply for the sum of the currents, including the WSS-24 heater (94 mA at 12 V when heating) and the WSS-23 pre-heat (50 mA at 12 V for 3 minutes).

#### Step 2 — Wire RS485 A and B to a WSC2-L port

The WSC2-L provides one to three 5-pin ports; each port carries **VCC, GND, RS485-A, RS485-B and Count**. Connect sensor power to VCC/GND (observing the sensor's own supply range), and connect A to A and B to B. If the bus reads nothing, swap A and B once and retry: RS485 is differential and a reversed pair is the most common wiring fault. The **Count** pin is used only by a pulse sensor such as the WSS-08; do not connect an RS485 sensor to it. Keep the cable screen to earth at one end only, keep the run short and avoid running the bus in parallel with mains or switched inductive loads. Do not wire any sensor while power is applied — the WSS-23 and WSS-26 manuals state this explicitly.

#### Step 3 — Set the bus to 4800 baud and check the protocol settings

The Dragino documentation gives **4800 baud, 8 data bits, no parity, 1 stop bit** as the default for these sensors with a WSC2-L host. No Modbus slave address is printed anywhere in the WSS pages: the host must be told how to frame the query, and the Dragino quick-start shows the sensor's address and command being loaded into the WSC2-L configuration rather than being typed into the sensor. Do not invent a slave address. A third-party Modbus master should be set to 4800 baud and the same framing; the shared command list in the documentation folder shows the register map for each model.

#### Step 4 — Configure the WSC2-L with the sensor definition string

The WSC2-L takes an `AT+DYSENSOR` definition of the form `AT+DYSENSOR=A1,8,A103000000019CAA,8,24,1,1500`. The first field, `A1` to `A4`, is the Type\_Code that identifies this sensor segment in the host's uplink payload; the following fields describe the length, the hexadecimal query and expected reply, the divisor and the measurement divisors the host applies. The query length and the command must not exceed **10 bytes**, as printed in the WSC2-L manual. A sensor can be removed from the host's list with a downlink of `0xE5A1` for the corresponding code, or all of them with `0xE5FF`. In the host payload the sensor's segment begins with its Type\_Code and a length byte, for example `A1 02 00 00`.

#### Step 5 — Up to four RS485 sensors, at 4800 baud only

The WSC2-L supports a maximum of **four third-party RS485 sensors**, and only at 4800 baud. Plan the bus accordingly: a WSS-09 is a complete nine-in-one weather station that occupies one slot, while a WSS-22 plus a WSS-23 plus a WSS-26 plus a WSS-27 already uses all four. For installations with more sensors, use a second WSC2-L or a second port group.

#### Step 6 — Enable MSP mode when a WSS-22 or WSS-09 is present

Firmware v1.1.1 of the WSC2-L adds a **MSP mode** for the WSS-22 and the WSS-09. The command `AT+MSP=1` appends four extra bytes to the sensor segment carrying the maximum and average wind speed over the reporting period. If both a WSS-09 and a WSS-22 are connected, the **WSS-09** reading wins. Enable MSP only when the application needs those statistics; the extra bytes change the payload layout the decoder must expect.

#### Step 7 — Let the sensor stabilise, then read one value

The sensors need their warm-up time before the reading is meaningful: **3 minutes** for the WSS-23 CO₂/PM sensor, **5 seconds** for the WSS-27 PAR sensor, and the WSS-25 temperature/humidity response time constants of 25 s and 8 s. The WSS-24 heater starts automatically below 15 °C. Read one value from the master's local console, compare it with a second reference if one is available, and only then enable the periodic reporting.

#### Step 8 — Keep the Modbus command list and decoder at hand

Dragino publishes a shared Modbus command list (a Dropbox folder) for the WSS family; every WSS page links to it. The decoders for the host's uplink payloads live in the dragino-end-node-decoder repository. The shared command list, not an invented register map, is the authoritative source for the register numbers each model exposes.

## Shared references for the whole WSS family

* Modbus command list (Dragino Dropbox folder): https://www.dropbox.com/scl/fo/kph92nn3moitvioer29cv/AGDz5bNv-F3EUxIazJVx8eg?rlkey=ds6l75g0bwjlmjwcu3uyi7s0i\&st=j22xehlj\&dl=0
* Decoder repository: https://github.com/dragino/dragino-end-node-decoder/tree/main/

### Power budget worked examples

Every WSS sensor is powered from an external DC supply; none contains a battery. In the usual Dragino layout the sensors are fed from a **12 V** rail, and a WSC2-L host with solar + MPPT and a **1000 mAh** backup cell draws about **18 mA at 12 V** itself. The sensor currents below are the manual's figures — use them to size the supply and, for a solar site, the panel and the backup cell.

| Sensor       | Supply    | Current / power (manual)                          | Notes                                                        |
| ------------ | --------- | ------------------------------------------------- | ------------------------------------------------------------ |
| WSS-08       | 9–30 VDC  | 0.24 W at 12 V (<20 mA)                           | Pulse output, 0.1 mm per pulse; 6 cm sensing diameter        |
| WSS-09       | 10–30 VDC | 1.2 W                                             | 9-in-1 station; ultrasonic wind, PM, noise, light            |
| WSS-22       | 5–24 VDC  | 13 mA at 12 V                                     | Ultrasonic wind speed and direction                          |
| WSS-23       | 7–24 VDC  | 50 mA at 12 V ("50ma" in the manual)              | NDIR CO₂ + laser PM; 3 min pre-heat                          |
| WSS-24       | 12–24 VDC | 12 mA at 12 V without heating, 94 mA with heating | Surface heater starts below 15 °C, stops at 25 °C by default |
| WSS-25 (new) | 10–30 VDC | 0.8 W max                                         | Temperature, humidity, pressure, illuminance                 |
| WSS-25 (old) | 12–24 VDC | 4 mA at 12 V                                      | Same name, different specification — see conflicts           |
| WSS-26       | 5–24 VDC  | 4 mA at 12 V                                      | Total solar radiation                                        |
| WSS-27       | 5–24 VDC  | 5 mA at 12 V, 6 mA at 5 V                         | PAR quantum sensor                                           |

#### Worked example 1 — summing a station

Take a typical station: WSC2-L host (18 mA) plus a WSS-22 (13 mA) plus a WSS-23 (50 mA) plus a WSS-26 (4 mA) plus a WSS-27 (5 mA) at 12 V. The total is `18 + 13 + 50 + 4 + 5 = 90 mA`, or `12 V × 0.090 A = 1.08 W`. Add the WSS-24 heater, which at 94 mA on top of its 12 mA quiescent is `106 mA`, and the total rises to `18 + 106 + 13 + 50 + 4 + 5 = 196 mA`, about 2.35 W while the heater is on. A 12 V, 1 A supply covers the first case with margin; the heated case needs more headroom and the solar panel must carry the heater on a winter day. The WSS-09 is the largest single consumer at 1.2 W; on its own with the host it is `18 mA + 100 mA = 118 mA` (1.2 W + 0.22 W) at 12 V.

#### Worked example 2 — the 1000 mAh backup cell

The WSC2-L backup cell is nominally 1000 mAh. If the whole station draws 90 mA at 12 V, the backup gives `1000 mAh / 90 mA ≈ 11 hours`; if it draws 196 mA, `1000 / 196 ≈ 5 hours`. Those are ideal arithmetic numbers: a real backup is sized to cover a night or a cloudy spell, after derating for depth of discharge and for the DC-DC conversion between the 12 V rail and the Li-ion cell. Do not read the 1000 mAh figure as a week of autonomy. For a solar site, size the panel for the sum of worked example 1 plus the heater duty cycle, and use the MPPT input range of the host.

#### Worked example 3 — the cost of the heater and of pre-heat

The WSS-24 heater at 94 mA more than both other sensors combined; in a cold climate it will dominate the site budget and should have its own supply headroom. The WSS-23 pre-heat at 50 mA for 3 minutes is only `50 mA × 3 / 60 = 2.5 mAh` per cycle, but it happens after every power-up, so a supply that browns out during pre-heat resets the sensor and never produces a reading. Check the supply's inrush capability, not just its continuous rating.

The WSS-24 heater dominates a cold-climate budget, and WSS-23’s 3-minute pre-heat at 50 mA adds 2.5 mAh per power-up and an inrush requirement. Size the supply voltage range for the lowest-voltage model on the shared rail — several stop at 7, 9 or 10 V minimum, while WSS-22/26/27 accept 5 V. Use a fuse suited to the short-circuit current of the 12 V supply and keep the heater’s return current separate from the RS485 reference so switching transients do not corrupt readings.

No WSS sensor contains a battery and no WSS page describes one. Power every model from a regulated external DC supply within its printed range; never back-feed a radio host’s battery terminal or connect a 5 V-only model to the 12 V rail. For a solar installation, the WSC2-L’s backup cell and MPPT charging are part of the **host**, not the sensor, and the host’s 1000 mAh cell cannot carry a heated station for a full night without calculation.

### Acceptance testing and performance baseline

The WSS family is accepted from the Modbus host side. There is no network server, no uplink port and no activation step in this family: work down the checklist and record the raw reply before trusting the scaled engineering value.

| Check             | How to verify                                                                                        | Pass criterion / record                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Wiring            | Inspect A/B, VCC and GND at each sensor; confirm the Count pin is used only for a WSS-08             | A to A, B to B, polarity correct, screen earthed at one end                    |
| Supply            | Measure the voltage and current at the sensor terminals                                              | Inside the model's range (see the power table) with the heater state noted     |
| Bus framing       | Confirm the host port is at 4800 baud, 8N1                                                           | Matches the sensor; only 4800 baud for third-party RS485 sensors on the WSC2-L |
| Warm-up           | WSS-23 wait 3 min; WSS-27 wait 5 s; WSS-25 τ 25 s (T) / 8 s (RH)                                     | Reading stable before it is recorded                                           |
| Pulse input       | WSS-08 only: confirm the Count pin receives pulses                                                   | Count increments with rainfall; 0.1 mm per pulse                               |
| Register read     | Poll one register through the WSC2-L segment and read the raw reply                                  | Raw reply logged in hex; scaled value within the manual's accuracy             |
| MSP mode          | If enabled for WSS-22 / WSS-09, confirm the 4 extra bytes are present                                | Max/average wind speed decoded and plausible                                   |
| Cross-check       | Compare with an independent reference (handheld thermo-hygrometer, reference radiation sensor, etc.) | Agreement within the quoted accuracy plus the reference's own uncertainty      |
| Log the raw reply | Store the raw Modbus frame with the timestamp                                                        | Required for later diagnosis — do not rely on the scaled value alone           |

Because these sensors do not transmit, the acceptance sheet must not contain join, port or payload fields — those belong to the radio families elsewhere in the Dragino range. A sensor that never replies usually has no supply, a reversed A/B pair, a wrong baud rate, or a definition string in the WSC2-L that does not match the model; a sensor that replies with an implausible value usually needs its warm-up time, a clean radiation or optical window, or a calibration check against a reference.

### Maintenance and inspection

| Interval                          | Task                                                                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| At installation                   | Record the model, order code, wiring, definition string, raw first reply and installation date                                                          |
| 1 month after install             | Confirm the reading tracks the reference; check the cable glands and the sensor cable for strain                                                        |
| 3–6 months                        | Clean the radiation shield, the rain gauge funnel, the optical windows (WSS-23, WSS-24, WSS-26, WSS-27) and the ultrasonic transducers (WSS-09, WSS-22) |
| Annually                          | Compare with a reference; check the calibration drift figures quoted by the manual; inspect the supply and the solar panel                              |
| After any supply or wiring change | Re-read one register and confirm the raw reply is unchanged in structure                                                                                |

Do not power the sensor while wiring it. Clean the optical and radiation surfaces with a soft cloth and water; do not use solvents on the PM lens or the PTFE radiation cover. Re-check the mounting after any storm: the WSS-22 must face north, the WSS-24 must be installed at 15°, and the WSS-09 must be horizontal.

### Deployment scenarios

#### Compact farm weather station

Combine a WSS-09 on a horizontal mast, a WSS-26 level and unshaded, and a WSS-08 pulse gauge on the Count input. Keep the WSC2-L in a dry enclosure and record the 4800-baud definitions. **Verify:** each register raw reply, wind direction against a compass, radiation against a reference and rain count against a measured pour.

#### Irrigated greenhouse and air-quality monitoring

Use WSS-25 new inside the growing area for temperature, RH and illuminance, plus WSS-23 near the air inlet for CO₂ and PM. Allow WSS-23’s 3-minute pre-heat and protect the optical window. **Verify:** temperature/RH against a handheld reference, CO₂ against a calibration gas or known reference, and PM before/after a controlled aerosol test.

#### Cold-climate road or roof station

Install WSS-24 at 15° where snow/rain can reach the electrode, with supply headroom for its 94 mA heater, plus WSS-22 facing north for wind. **Verify:** heater current rises below 15 °C, surface dries at the stop threshold and wind direction follows the north arrow.

#### Crop-light monitoring

Mount WSS-27 with a clear sky view beside the canopy and log PAR over the day; use WSS-26 for total radiation if a second reference is needed. **Verify:** PAR reaches zero at night, rises smoothly after dawn, and agrees with a reference in stable sunlight after the 5 s settling time.

### Troubleshooting

| Symptom                              | Likely cause                                           | Fix                                                                           |
| ------------------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| No reply from any sensor             | No 12 V supply, reversed A/B, wrong baud               | Check supply at the sensor; swap A/B; confirm 4800 baud                       |
| Some sensors reply, one does not     | Slave/definition mismatch, too many sensors on the bus | Re-check the `AT+DYSENSOR` code; maximum four RS485 sensors at 4800 baud      |
| CO₂ value frozen or zero             | WSS-23 still in pre-heat, or optical path blocked      | Wait 3 min; clean the optical window; check supply does not brown out         |
| Wind speed always zero               | WSS-22 MSP misconfig or blocked transducer             | Confirm MSP setting; clean the transducers; check the north alignment         |
| Rain count not incrementing          | WSS-08 wired to RS485 instead of Count, or no pulses   | Connect to the Count pin; confirm tipping with a drop of water                |
| Radiation reads zero at night        | WSS-26 is a total radiation sensor                     | Zero at night is normal; verify with daylight and a level, unshaded mount     |
| PAR reading low                      | WSS-27 still stabilising, shaded or dirty              | Wait 5 s; check the cosine view; clean the diffuser                           |
| Reading drifts over years            | Sensor ageing, dirty window, calibration               | Clean; compare with a reference; follow the quoted drift figure               |
| Heater never turns on                | WSS-24 supply below range, ambient warm                | Confirm 12–24 V; the heater starts below 15 °C by default                     |
| WSS-25 reads out of range or resets  | New sensor fed below 10 V, or old/new definition mixed | Use the model's supply and matching register definition; identify old vs new  |
| WSS-26 output consistently offset    | K-value changed or reference not comparable            | Restore/record K-value; compare under the same stable irradiance              |
| WSS-24 heater draws no extra current | Supply too low, ambient above 15 °C or heater disabled | Confirm 12–24 V and cold ambient; allow the 25 °C stop threshold              |
| WSS-22 direction offset              | Sensor not pointed north or angle map misread          | Face the marked direction north; check §1.5 mapping                           |
| WSS-09 wind direction wrong          | Sensor not horizontal or compass disturbed by steel    | Level the station and move it from nearby ferrous metal                       |
| Rain gauge wired to A/B              | WSS-08 is pulse-only                                   | Move the pulse wire to the Count pin; confirm 0.1 mm/pulse scaling            |
| WSS-23 PM spikes after power-up      | Pre-heat not finished or window contaminated           | Wait 3 min and clean the optical path                                         |
| Long bus or random CRC errors        | Wrong termination, reversed pair or cable beside mains | Shorten the run, swap A/B once, terminate correctly and separate power cables |
| WSS-25 response seems slow           | Normal τ: 25 s temperature, 8 s RH, 2 s pressure/light | Wait at least the response time before judging a step change                  |

### References and validation

This page was written from the Dragino Documentation Center Non-Wireless Sensors articles for the models listed in the family table (https://wiki.dragino.com/docs/Non-Wireless-Sensors/agriculture-weather-stations/), including each page's introduction, features, specification, wiring, installation-notice, Modbus and dimension sections, the shared Modbus command list folder linked from those pages, and the decoders in the dragino-end-node-decoder repository. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino WSS RS485/Modbus weather sensor family (WSS-08 to WSS-27) was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

**Documentation inconsistencies found while reviewing the WSS pages.** These are reproduced from the Dragino manuals; the safer reading is given where it affects use.

* **WSS-08 is pulse but shares the Modbus command-list link.** §1 says “Pulse Output, each pulse, 0.1mm” and §3 has no RS485 section, yet the page’s related link names the Modbus command list. Treat it as pulse-only.
* **WSS-09 versus WSS-22 mounting.** WSS-09 says it has an electronic compass and “no need to consider installation direction”, but its specification also says to install it horizontally; WSS-22 says it must face north. Level the WSS-09 and align the WSS-22.
* **4800 baud is always qualified “with WSC2-L host”.** No other baud rate, parity or stop-bit table and no slave address is printed. Use 4800 as documented and load the address from the shared command list.
* **WSS-25 old and new share a name and wiring statement.** Supply, power, temperature/humidity/pressure/illuminance ranges and resolution differ. The new page’s “same as the previous WSS-25 version” is a wiring statement, not proof of electrical or register equivalence. The workbook’s single WSS-25 row cannot identify the version.
* **WSS-26 text errors.** The radiation cover is called “PTTE” rather than PTFE, and pressure stability on WSS-25 new is printed “−0.1 kPa/year” with a negative sign; read the latter as a magnitude.
* **WSS-24 thresholds lack a configurability statement.** §1.6 gives 15 °C start and 25 °C default stop but no command or register. Do not assume they can be changed.
* **WSS-27 has no “Feature” list** while its siblings do, and its introduction describes a voltage signal although §1.1 specifies RS485 output.
* **WSS-09 direction has no degree symbol** (“0\~359”) and gives no resolution. Its accuracy ±3° is explicit, but the resolution is not.
* **Typos that matter mainly to search.** “Guage”, “Mechinical”, “llumination”, “Humidify”, “50ma” and “15°degree” appear on the pages. The instrument is a gauge, illuminance, humidity and 15°.
* **Stray CSS is printed on every page:** `.agri-interface-row{flex-wrap:nowrap;…}`. It is site formatting, not a sensor specification.

The pages also omit an IP rating, Modbus address, register map on-page, package mass and most cable lengths; these are gaps rather than contradictions.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
