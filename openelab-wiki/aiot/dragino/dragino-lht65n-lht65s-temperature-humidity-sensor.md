---
description: >-
  Dragino LHT65N and LHT65S LoRaWAN temperature and humidity sensor guide:
  built-in SHT and external E3, E31F, NE117, DC and DS probes, payload decoding,
  3,328-record datalog, alarms, battery life, AT c
keywords:
  - Dragino LHT65N
  - LHT65S temperature humidity sensor
  - LHT65N specifications
  - LHT65N payload decoder
  - LHT65N E3 probe
  - LHT65N E31F
  - LHT65N NE117
  - LHT65N datalog
  - LHT65N battery life
  - LHT65N AT commands
  - LHT65N downlink
  - LHT65S external antenna
  - LoRaWAN temperature humidity sensor
  - Dragino LHT65N troubleshooting
  - LHT65N DS door sensor
---

# Dragino LHT65N / LHT65S LoRaWAN Temperature and Humidity Sensor: Specs, Probes and Setup

{% hint style="info" %}
**Exact model and probe naming.** This page covers the **Dragino LHT65N** (internal spring antenna) and **LHT65S** (external SMA antenna) temperature-and-humidity sensor family, including the official E3, E31F, NE117, DC and DS external-sensor variants. Dragino's order format is **LHT65N/S-XX-YY**, where `XX` is the regional band (`EU868`, `US915`, `AU915`, `AS923`, `KR920`, `IN865`, `CN470` or `EU433`) and `YY` identifies an optional probe. Retailers use different strings for the same idea — for example `LHT65N-331F` is an IoT-Shop code for the E31F bundle, while `LHT65N-E31F-EU868` is used by Antratek and EXP-Tech. The workbook also lists LHT65N-E5, LHT65N-PIR, LHT65N-VIB and LHT65S-PIR, which Dragino documents as separate product pages; they are sibling products, not additional probe options on this page. Confirm the exact probe and band with the reseller before ordering.
{% endhint %}

### What the LHT65N/LHT65S is — and what it is not

The LHT65N/LHT65S is a battery-powered **LoRaWAN 1.0.3 Class A temperature and humidity end node**. It combines a built-in temperature/humidity sensing element, a tri-colour status LED, an ACT button, a removable 2400 mAh CR17450 lithium-manganese-dioxide cell and a Type-C service connector that accepts Dragino's external probes and the E2 breakout cable. In normal service it measures the surrounding air, optionally reads one external sensor, and transmits a compact payload to a LoRaWAN network server. The manufacturer positions it for irrigation, smart metering, smart-city, building-automation and similar long-life sensing applications.

The two radio-enclosure variants differ in how the signal leaves the box, not in the measurement core. The **LHT65N** uses an internal spring antenna and is intended for indoor sites with usable LoRaWAN coverage. The **LHT65S** places an SMA connector on the enclosure for an external antenna, which is the practical choice when the node is inside a metal cabinet, behind a concrete wall or at the edge of gateway coverage. Both variants use the same OTAA credentials model, the same 20-minute default uplink interval and the same FPort 2 payload layout.

It is **not** a LoRaWAN gateway, a cellular sensor, a mains-powered transmitter or a logger with a local display. It has no Wi-Fi backhaul and no Ethernet port. The AC-powered cellular and NB-IoT equivalents are different Dragino families. The LHT65N-E5 illuminance, LHT65N-PIR/LHT65S-PIR motion and LHT65N-VIB vibration products also have their own manuals and payload definitions; do not apply the LHT65N external-temperature decoder to those pages without checking the exact SKU.

### Variant and probe matrix

| Model or bundle             | Antenna and enclosure   | Measurement or external input               | Notes for ordering                                                                          |
| --------------------------- | ----------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `LHT65N`                    | Internal spring antenna | Built-in temperature and humidity           | Indoor or well-covered site; smallest packing size quoted as 110 × 45 × 35 mm / 80 g        |
| `LHT65S`                    | External SMA antenna    | Built-in temperature and humidity           | External antenna is included for the S variant; useful through cabinets and walls           |
| `LHT65N/S-E3`               | N or S base unit        | 2 m DS18B20 temperature probe               | Probe range and connector behaviour are covered below; `EXT` mode 1                         |
| `LHT65N/S-E31F`             | N or S base unit        | 2 m temperature-and-humidity probe          | Uses the SHT31-based E31F probe; check the minimum firmware for the `0x11` payload          |
| `LHT65N/S-NE117`            | N or S base unit        | TMP117 precision temperature probe          | High-accuracy option; firmware 1.5.6 adds the dedicated probe-ID uplink command             |
| `LHT65N/S-DC`               | N or S base unit        | Dry-contact input on a 1 m three-wire cable | Used with interrupt (`EXT=4`) or counting (`EXT=8`) mode; not a temperature probe           |
| `LHT65N/S-DS`               | N or S base unit        | Aluminium-alloy door contact on a 1 m cable | Ships configured for `AT+EXT=4,1` and a 12-hour uplink interval; detect distance about 3 cm |
| `E2` cable                  | Accessory               | 1 m breakout to all Type-C pins             | For UART/AT commands, firmware work, ADC and interrupt experiments                          |
| `LHT65N-E5`, `-PIR`, `-VIB` | Separate pages          | Illuminance, PIR or vibration sensing       | Different firmware and payloads; not interchangeable with the E3 temperature decoder        |

**Which one to buy.** Start with the LHT65N if the node will sit in open indoor space within reliable gateway coverage. Choose the LHT65S when the enclosure must be closed in a cabinet or mounted where an external antenna is needed. Add E3 for a general-purpose immersion or surface temperature point, E31F when a remote air temperature-and-humidity point is required, and NE117 when the stated high accuracy is worth the extra cost. Choose DC or DS only when the application is a contact, count or door state; those variants are not substitutes for a temperature probe.

### Official specifications

| Parameter                   | Official value from the reviewed Dragino manual                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN protocol            | LoRaWAN v1.0.3, Class A, OTAA by default                                                                                                                                              |
| Regional bands              | CN470, EU433, KR920, US915, EU868, AS923, AU915; the order list also states IN865                                                                                                     |
| LoRa output and sensitivity | Up to +22 dBm; receiver sensitivity down to −139 dBm                                                                                                                                  |
| Default uplink              | Every 20 minutes on FPort 2; one uplink per interval unless an alarm, interrupt or manual trigger adds traffic                                                                        |
| Built-in temperature        | Range −40 to 85 °C; resolution 0.01 °C; typical accuracy ±0.3 °C; long-term drift <0.02 °C/year                                                                                       |
| Built-in humidity           | Range 0 to 96 %RH; resolution 0.04 %RH; typical accuracy ±3 %RH; drift <0.25 %RH/year                                                                                                 |
| External temperature (E3)   | Resolution 0.0625 °C; ±0.5 °C from −10 to +85 °C, ±2 °C from −55 to +125 °C; the sensor section quotes an operating range of −55 to +125 °C while the probe table says −40 to +125 °C |
| E31F probe                  | 2 m cable; external temperature typical ±0.3 °C, external humidity typical ±3 %RH; the probe table uses different temperature ranges for the base and probe listings                  |
| NE117 probe                 | TMP117A, NIST-traceable sensor; maximum ±0.1 °C from −20 to 50 °C, ±0.2 °C from −40 to 100 °C and ±0.3 °C from −55 to 150 °C                                                          |
| Battery                     | 2400 mAh non-rechargeable CR17450 Li-MnO₂; minimum working voltage about 2.5 V; replace when below 2.6 V                                                                              |
| Datalog                     | Up to 3,328 records in flash; enabled and polled by documented commands; timestamps require time synchronisation                                                                      |
| Configuration               | BLE 5.1, AT commands over the Type-C/UART path, LoRaWAN downlinks and wireless OTA firmware update                                                                                    |
| Operating environment       | The manual gives the sensor ranges above but does not publish a separate IP rating or enclosure material for the LHT65N/S                                                             |
| Packing data                | LHT65N: 110 × 45 × 35 mm and 80 g per piece; the official packing list does not publish dimensions or weight for every probe bundle                                                   |

### Specifications the manual does not publish

| Item                                                  | Status in the reviewed Dragino documentation                                                                                                           |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Enclosure IP rating and material                      | Not stated for the LHT65N/S page; do not infer an outdoor rating from the temperature range                                                            |
| Battery-life table at each spreading factor           | Not printed on the product page; Dragino links a separate battery-life guide and a test-report folder                                                  |
| Exact solar/energy-harvesting performance             | Not applicable to the LB CR17450 version; no solar variant is described on this page                                                                   |
| Enclosure dimensions for the LHT65S                   | The comparison section shows enclosure drawings and dimensions, but the text does not provide a single clean metric table for every enclosure revision |
| Firmware version installed at shipment                | Not guaranteed by the manual; read it after commissioning                                                                                              |
| Static PDF datasheet URL                              | The Documentation Center has a per-page PDF print action; there is no stable static PDF link to cite                                                   |
| Long-term drift for the E31F/NE117 in every condition | The per-probe sections give accuracy figures but not a complete drift table for every temperature band                                                 |

### Retailer claims versus the official manual

The 18 December 2026 workbook contains 24 LHT65N/LHT65S rows across IoT-Shop, Antratek and EXP-Tech. The table below shows representative listings, not every regional SKU. Antratek publishes both included and excluded VAT; EXP-Tech and IoT-Shop each publish one price in the workbook. No currency conversion is applied.

| Retailer | SKU in the workbook  | Price as collected              | Official reading                                     | Assessment                                                                 |
| -------- | -------------------- | ------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------- |
| EXP-Tech | `LHT65N-EU868`       | €29 excl. VAT                   | Base LHT65N, EU868                                   | Entry-level base unit; no probe in the name                                |
| EXP-Tech | `LHT65N-E3-EU868`    | €30.8 excl. VAT                 | LHT65N + E3 temperature probe                        | Consistent bundle; confirm whether the probe is fitted or boxed separately |
| Antratek | `LHT65N-EU868-E3`    | €41.59 incl. / €34.95 excl. VAT | LHT65N + E3                                          | Consistent; VAT-inclusive and exclusive figures are both shown             |
| IoT-Shop | `DG-LHT65N-E3-868`   | €41.53 incl. VAT                | LHT65N + E3                                          | Price is close to Antratek's inclusive figure; stock bundle may differ     |
| EXP-Tech | `LHT65N-E31F-EU868`  | €34.5 excl. VAT                 | LHT65N + E31F probe                                  | Consistent bundle                                                          |
| IoT-Shop | `DG-LHT65N-331F`     | €41.53 incl. VAT                | LHT65N with E31F probe, per the workbook description | The `331F` spelling is a retailer-only code; the official probe is E31F    |
| Antratek | `LHT65N-EU868-NE117` | €53.49 incl. / €44.95 excl. VAT | LHT65N + NE117 precision probe                       | Consistent; this is the high-accuracy TMP117 option                        |
| EXP-Tech | `LHT65N-DC-EU868`    | €29.8 excl. VAT                 | LHT65N + dry-contact cable                           | Dry contact is a contact input, not a temperature probe                    |
| EXP-Tech | `LHT65N-DS-EU868`    | €31.9 excl. VAT                 | LHT65N + door contact                                | Ships in interrupt mode with a 12-hour default interval per the manual     |
| EXP-Tech | `LHT65S-EU868`       | €31 excl. VAT                   | LHT65S with external SMA antenna                     | Consistent; antenna inclusion should be checked against the packing list   |
| Antratek | `LHT65S-EU868-NE117` | €57.06 incl. / €47.95 excl. VAT | LHT65S + NE117                                       | Consistent; S variant adds the SMA antenna                                 |
| IoT-Shop | `DG-LHT65N-E5`       | €41.53 incl. VAT                | LHT65N-E5 illuminance bundle                         | This is a separate official product; do not apply the E31F decoder         |
| EXP-Tech | `LHT65N-E5-EU868`    | €31.9 excl. VAT                 | LHT65N-E5                                            | Separate product page and payload                                          |
| Antratek | `LHT65N-VIB-EU868`   | €59.44 incl. / €49.95 excl. VAT | LHT65N-VIB vibration sensor                          | Separate product family                                                    |
| EXP-Tech | `LHT65N-PIR-EU868`   | €29.5 excl. VAT                 | LHT65N-PIR motion sensor                             | Separate product family                                                    |
| EXP-Tech | `AS01(E3)`           | €3 excl. VAT                    | Replacement E3 temperature probe                     | Accessory only; not a complete node                                        |
| EXP-Tech | `E31F`               | €8 excl. VAT                    | Replacement E31F temperature/humidity probe          | Accessory only; firmware must support the probe mode                       |
| EXP-Tech | `NE117`              | €16 excl. VAT                   | Replacement NE117 precision probe                    | Accessory only; confirm connector and firmware                             |

The workbook also shows IoT-Shop rows without a manufacturer SKU (for example the LHT65N wing-probe bundle at €46.29 incl. VAT and the LHT65N-VIB at €47.48) and an `LHT65S-DS` at €48.67. Treat those as retailer bundles until the reseller confirms the exact order code. The differences in price between the bare node and a probe bundle are often smaller than the cost of buying the probe separately, so compare the bundle contents rather than the headline model name.

### The official illustrations: what each figure shows

![Dragino LHT65N and LHT65S temperature and humidity sensor comparison](https://wiki.dragino.com/assets/images/image-20250422095731-2-9a560ac6e120fe6d0e90c47b131c16f3.png)

_LHT65N versus LHT65S. The measurement core is shared; the antenna implementation and enclosure dimensions differ. The LHT65S uses an external SMA antenna for installations where the enclosure cannot expose the spring antenna directly. Source: Dragino Documentation Center, LHT65N/S §1.4._

![Dimension drawing for the LHT65N enclosure](https://wiki.dragino.com/assets/images/image-20250422165135-1-0ee53ee82d68c87ed8312dc4642eafef.png)

_Enclosure dimension drawing from the official comparison section. Use the drawing for mounting clearance, but do not infer an IP rating from the outline: the reviewed LHT65N/S page does not publish one. Source: Dragino Documentation Center, LHT65N/S §1.4._

![LHT65N ACT button and LED behaviour](https://wiki.dragino.com/assets/images/image-20230717144740-2-7e7aa804d8ccd44d799bd57bdc1a8880.png)

_The ACT button is both a mode switch and a link test. A 1–3 s press sends a test uplink when the device has joined; more than 3 s activates and starts OTAA; five presses deactivate the node. Source: Dragino Documentation Center, LHT65N/S §2.2._

![LHT65N external E3 temperature probe payload layout](https://wiki.dragino.com/assets/images/image-20220522235639-5-f4d589dd3fb58c2966e178d0bf67bff8.png)

_External-sensor payload example. The first six bytes are fixed (battery/status, built-in temperature and humidity), byte seven selects the probe type and the final four bytes carry the probe value or status. Source: Dragino Documentation Center, LHT65N/S §2.4.6.1._

![E31F external temperature and humidity probe payload layout](https://wiki.dragino.com/assets/images/image-20230717151245-7-60fbc8a620a98076ac8827445e9c403b.png)

_The E31F/SHT31 external sensor case uses the same 11-byte frame but interprets the last four bytes as an external temperature and humidity pair. The decoder must branch on the EXT code rather than assuming an E3 DS18B20 value. Source: Dragino Documentation Center, LHT65N/S §2.4.6.5._

### Package contents, packing and the ACT button

The official packing list is short: one LHT65N or LHT65S sensor, one external LoRa antenna for the LHT65S, and the ordered external probe where applicable. The page gives the LHT65N package size as 110 × 45 × 35 mm and the weight as 80 g per piece; it does not publish a complete dimension-and-weight table for every probe bundle. Check that the box includes the correct antenna for an S variant and that the probe cable is the length you ordered.

The button and LED behaviour is part of the commissioning contract:

| ACT action         | What the manual says happens  | What to expect                                                                                                                                           |
| ------------------ | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–3 s press        | Test uplink if already joined | Blue LED blinks once when an external sensor is connected; red LED blinks once without an external sensor. A joined node should appear in the server log |
| Hold more than 3 s | Activate                      | Green LED blinks rapidly five times, the node enters working mode and starts joining; after a successful join the green LED is solid for about 5 seconds |
| Five presses       | Deactivate                    | Red LED is solid for about 5 seconds and the node returns to deep sleep                                                                                  |

The shipping state is described as deep sleep in the activation section; the manual elsewhere also uses “working mode” language for the default behaviour. Treat the button table as the operational instruction: if a new device shows no join traffic, activate it before diagnosing the radio. Do not press the button five times during a join unless the intention is to put the node back into deep sleep.

### Uplink payload: FPort 2 and worked decoding

The normal payload is 11 bytes on FPort 2 when an external sensor is present. The first six bytes are fixed, the seventh byte is the EXT selector and the last four bytes depend on that selector. The manual also notes that when `EXT=0` the four external bytes are absent, so a base unit can produce a shorter frame; the decoder must not assume 11 bytes for every firmware and configuration.

| Offset | Length  | Field                | Decode                                                                                                                                                                         |
| ------ | ------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0–1    | 2 bytes | Battery and status   | Bits 15:14 are status (`00` ≤2.50 V, `01` 2.50–2.55 V, `10` 2.55–2.65 V, `11` ≥2.65 V); bits 13:0 are battery voltage in mV                                                    |
| 2–3    | 2 bytes | Built-in temperature | Signed 16-bit big-endian, divide by 100, in °C                                                                                                                                 |
| 4–5    | 2 bytes | Built-in humidity    | Unsigned 16-bit big-endian, divide by 10, in %RH                                                                                                                               |
| 6      | 1 byte  | EXT selector         | `0x01` E3, `0x09` E3 with Unix timestamp, `0x06` ADC, `0x02` TMP117, `0x11` SHT31/E31F, `0x04` interrupt, `0x08` counting, `0x10` TMP117 with timestamp                        |
| 7–10   | 4 bytes | External value       | Model-specific: E3 uses a signed temperature in the first two bytes and two unused bytes; E31F uses two signed temperatures; DC/interrupt and counting use status/count fields |

**Worked decode.** Take the manual's example frame `CB A4 0A BB 02 5C 01 0A DD 00 00`. The battery word `0xCBA4` has status bits `11` (good) and voltage `0x0BA4 = 2980 mV`. The built-in temperature `0x0ABB = 2747`, divided by 100, is 27.47 °C. The humidity word `0x025C = 604`, divided by 10, is 60.4 %RH. Byte seven is `0x01`, so the external sensor is E3; the first two external bytes `0x0ADD = 2781` give 27.81 °C. The last two bytes are documented as meaningless in this mode.

A missing E3 probe is represented by `0x7FFF` for the external temperature, which decodes to 327.67 °C if treated as a normal signed value. That is a sentinel, not a real reading. A negative temperature is a two's-complement number, so `0xF54F` becomes `(0xF54F − 65536) / 100 = −27.37 °C`. The E3-with-timestamp mode (`EXT=9`) is different again: it trades the battery-voltage field for a Unix timestamp, so the decoder must use the documented bit fields rather than the normal battery/humidity rule.

### Configuration, datalog and alarm features

The node is configured over BLE, with AT commands over the service connection, or by LoRaWAN downlink. The manual's general Dragino commands cover radio and system settings; the LHT65N-specific commands are the ones most often needed:

| Setting                       | AT command                                              | Downlink form                                     | Practical note                                                                                   |
| ----------------------------- | ------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Transmit interval             | `AT+TDC=...`                                            | Command `0x01` plus 3-byte seconds                | Default is 20 minutes; do not shorten it without checking airtime and battery                    |
| External sensor mode          | `AT+EXT=...`                                            | Command `0xA2`                                    | Must match the fitted probe; an E3 in TMP117 mode will decode nonsense                           |
| Probe ID / E31F ID / NE117 ID | `AT+E31FID`, `AT+NE117ID`, related query commands       | Documented probe-specific IDs                     | Use the firmware-version rules in the manual; these are not interchangeable with `AT+EXT`        |
| Password and AT mode          | `AT+PWORD`, `AT+DISAT`                                  | See the manual's general AT section               | Factory default password is `123456`; change it if the service port is accessible                |
| Sleep/deep sleep              | `AT+SLEEP`                                              | General command                                   | Useful for storage; remember the ACT table                                                       |
| Time and time-sync mode       | `AT+TIMESTAMP`, `AT+SYNCMOD`, `AT+SYNCTDC`              | `0x30`, `0x28`, `0x29`                            | Required for useful datalog timestamps; the server must actually answer the time request         |
| Datalog poll                  | `AT+GETSENSORVALUE`, `AT+PDTA`, `AT+PLDTA`, `AT+CLRDTA` | Poll command `0x31` with start, stop and interval | Datalog needs `SYNCMOD=1` and `PNACKMD=1` for reliable retrieval; clear test records afterwards  |
| None-ACK mode                 | `AT+PNACKMD`                                            | `0x34`                                            | Can reduce downlink dependence but changes retry behaviour; understand the trade-off             |
| Alarm work mode               | `AT+WMOD`, `AT+CITEMP`, `AT+ARTEMP`                     | Documented alarm fields                           | Sets the threshold, interval and temperature source for the “multi-sampling, one uplink” feature |
| LED alarm                     | `AT+LEDALARM`                                           | `0x36 01`                                         | Visual indication only; it does not replace a server-side alarm                                  |

The datalog feature can hold up to **3,328 records**. The manual's mechanism is to store samples while the node is not able to reach the server, then retrieve them with a poll downlink and a page/range of record indices. The timestamp is meaningful only after the time-sync path has worked. The manual includes a test sequence that enables datalog, sets `PNACKMD=1`, sends a time request, then polls and clears the archive. A poll reply is not a normal 11-byte sensor frame; it has its own layout and flags. If your decoder treats every FPort 2 packet as a normal reading, the poll reply will look invalid.

Alarm mode is a separate behaviour from datalog. The node can be configured to sample more than once and send one uplink when a threshold is met, with the alarm interval and settings kept in the device. The exact threshold fields differ by firmware generation (`v1.3.1` and later for the newer alarm sections, earlier behaviour before that). For a production alarm, use the device feature only as a change detector; keep the server-side threshold as the authoritative record and confirm that recovery from an alarm is reported rather than assuming the node is latched.

### Downloads and technical documents

| Resource                           | Link                                                                                                                                                                                                                       | Purpose                                                            |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Official LHT65N/S documentation    | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/lht65n/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/lht65n/)                                                 | The source manual for every specification and command on this page |
| Dragino payload decoder repository | [https://github.com/dragino/dragino-end-node-decoder/tree/main/LHT65N](https://github.com/dragino/dragino-end-node-decoder/tree/main/LHT65N)                                                                               | Reference JavaScript decoder for E3/E31F/interrupt/counting frames |
| Dragino end-node decoder index     | [https://github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                                                                                 | Compare LHT65N with sibling products before selecting a decoder    |
| Battery-life guide                 | [https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf](https://www.dragino.com/downloads/downloads/LoRa_End_Node/Battery_Analyze/DRAGINO_Battery_Life_Guide.pdf) | Dragino's own load model and battery assumptions                   |
| LHT65N test-report folder          | [https://www.dropbox.com/sh/r2i3zlhsyrpavla/AAB1sZw3mdT0K7XjpHCITt13a?dl=0](https://www.dropbox.com/sh/r2i3zlhsyrpavla/AAB1sZw3mdT0K7XjpHCITt13a?dl=0)                                                                     | Manufacturer's frequency and power test material                   |
| Dragino firmware/download area     | [https://www.dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                                                                                   | Current firmware and utilities; a browser User-Agent is required   |
| Dragino Documentation Center       | [https://wiki.dragino.com/](https://wiki.dragino.com/)                                                                                                                                                                     | Product index and related end-node manuals                         |

The Documentation Center exposes a **Download PDF** print action on the article, but it does not publish a permanent static PDF URL. The official article is the citation target in this page. Some links in the manual point to Dropbox folders or GitHub rather than a single file; download the folder as a package and record the retrieval date with the asset.

### Frequently asked questions

**Which LHT65 variant do I need for a metal cabinet?** The LHT65S. It has an external SMA antenna, so you can bring the radiator outside the cabinet with a coax pigtail. An LHT65N inside a closed metal enclosure will usually lose most of its link margin.

**What is the difference between E3, E31F and NE117?** All are external probes, but they are not interchangeable. E3 is a 2 m DS18B20 temperature probe; E31F is a 2 m temperature-and-humidity probe; NE117 uses a TMP117 precision temperature sensor. The payload EXT code and configuration must match the fitted probe.

**Can I use the E3 probe in water or soil?** The DS18B20 probe is specified for temperature measurement and has a 2 m cable, but the LHT65N/S page does not publish a probe IP rating or a chemical-compatibility table. For soil or immersion, confirm the probe's construction and sealing with Dragino, and protect the cable entry; do not assume the enclosure rating applies to the probe.

**Why does the external temperature read 327.67 °C?** That is `0x7FFF`, the sentinel the manual documents for a selected E3 mode with no external temperature sensor connected. Check the probe seating and `AT+EXT` setting; do not treat it as a process temperature.

**How long does the battery last?** Dragino specifies a 2400 mAh CR17450 Li-MnO₂ cell and states up to 8–10 years of use in the battery section, with a separate battery-life guide. The exact life depends on uplink interval, spreading factor, join retries, alarm sampling and temperature. Use the vendor guide rather than a single internet number.

**Can I power the node from a solar panel?** This page is the LB lithium primary-cell product. Dragino sells solar-powered LS variants in other families, but the LHT65N/S page reviewed here does not describe a solar input. Do not connect a charger to the CR17450 cell.

**Does datalog keep recording when the network is down?** It records samples to flash when datalog is enabled and the node is operating, but you must retrieve the records with a downlink poll and the device needs a valid time reference for timestamps. Read the manual's enable, sync, poll and clear sequence before relying on it.

**Why does the manual mention both 0 and 11-byte payloads?** The fixed header is six bytes; the EXT byte and four external bytes are present for the external-sensor modes, while the manual notes that with `EXT=0` the four external bytes are not present. Use the decoder for the exact firmware and configuration rather than assuming a fixed length.

**Can I change the interval without the BLE app?** Yes. The manual documents `AT+TDC` over the service connection and downlink command `0x01` followed by three bytes of seconds. Test with a read-back first and account for the Class A receive window.

**Is the LED an alarm output?** The tri-colour LED shows link and state behaviour, and firmware supports an LED alarm command, but it is a local diagnostic. Use the network-server alarm and a notification path for anything safety-related.

### Step-by-step: register and commission on a LoRaWAN network server

LHT65N/LHT65S is an OTAA Class A device. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a LHT65N/LHT65S the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `lht65n-field-a`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. Do not register a Class C profile for these products, because their documented radio behaviour is Class A: the receiver listens only after an uplink, so a downlink queued at an arbitrary time waits for the next uplink.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/LHT65N); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

The manual documents FPort **2** for normal sensor data, FPort **5** for device status, and FPort **3** for datalog records where the model supports datalog. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, device-status and datalog frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes (factory default). Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

Alarm thresholds and datalog settings are separate from the periodic interval. Set thresholds from the actual process requirement and the sensor accuracy, not from a round number. For example, a soil-moisture alarm set at 30 % should account for the probe's stated accuracy and for the difference between mineral soil and the calibration medium. Datalog is useful when coverage is intermittent, but it only records when the feature is enabled and synchronised; the device cannot recover samples from a period when it was asleep without a time reference. The manual's datalog section explains the `SYNCMOD`, `PNACKMD`, timestamp and poll commands for each model.

#### Step 6 — Queue one downlink and confirm the return path

Class A downlinks are delivered after an uplink. Queue a harmless read-only request first — for example a request for device status or the current transmit interval — and watch the next uplink in the server's gateway or device log. Do not begin with a factory-reset or calibration command. If the request is accepted, the device replies on the documented port with the configured format. This proves both the downlink path and the server-side scheduling before you change anything that affects measurements.

For a first write test, change the interval to a temporary bench value, wait for the response, then restore the intended value. Record the exact payload you sent. If nothing arrives, check that the network server is scheduling the downlink in a Class A receive window and that the device is actually uplinking; a queued downlink is not transmitted by the gateway until the node's receive window opens.

#### Step 7 — Move to the installation site and repeat the acceptance check

After the bench join, move the node to its service location with the antenna orientation and probe depth intended for production. Trigger a manual uplink if the model supports it or wait for the scheduled one. Compare RSSI and SNR with the bench values, confirm the join survives the move (or that the gateway sees the new uplink), and verify that the payload still decodes. If the node is outside coverage, fix the antenna height, gateway placement or external antenna before changing the sensor configuration. A calibration or alarm change cannot repair a weak RF link.

#### Step 8 — Archive the asset record

Record the model, order code, band, DevEUI, join mode, frequency plan, firmware version, install date, gateway, antenna type, probe serial or type, calibration date, uplink interval, alarm thresholds, datalog status and battery type. Attach the commissioning payload and the photos of the label and enclosure. This record is what makes a later replacement possible without rebuilding the network registration from memory.

### Power, airtime and link-budget worked examples

The figures in this section are **worked engineering examples**, not manufacturer measurements. They show how to use the published numbers and where a design decision depends on assumptions the manual does not supply. The official battery-life guide is linked under **Downloads and technical documents**; use it for the manufacturer's own load model.

#### Worked example 1 — a first-order battery-current estimate

Assume a 2400 mAh non-rechargeable CR17450 Li-MnO₂ cell, an uplink every 20 minutes (factory default), sleep current 5 µA, transmit current 125 mA at 20 dBm, and an allowance of 0.3 seconds of transmit airtime per cycle (roughly an 11-byte uplink in the middle of the data-rate range), with the receive windows ignored. At one uplink every 20 minutes there are 72 cycles per day. Sleep charge is:

`5 µA × 24 h = 0.12 mAh/day` (dividing by 1000 to convert µA·h to mA·h).

Active charge is:

`125 mA × 72 cycles × 0.3 s ÷ 3600 s/h = 0.75 mAh/day`.

The first-order total is `0.87 mAh/day`. Dividing the nominal capacity by that current gives `2,759 days`, or about `7.6 years`, before self-discharge, temperature and ageing. This arithmetic deliberately ignores the exact spreading factor, payload length, retransmissions, join attempts, downlink reception and the non-linear discharge curve. It explains why the headline battery life is a range: a node that joins repeatedly or runs alarm polling has a very different load from a node that sends one short Class A payload every 20 minutes. The manufacturer states a 2400 mAh CR17450 cell with up to 8–10 years of use, subject to the battery-life guide and the actual traffic profile; treat that statement as the reference and treat the calculation above as a sanity check.

For a solar-powered LS variant the arithmetic is different. The solar panel must first recharge the Li-ion cell, and the cell's available capacity is not the same as an infinite energy supply. The manual does not publish a site-specific energy yield; a solar design must account for winter insolation, panel soiling, shading, cable drop and days without sun. Measure the battery voltage after a week of operation, and do not deploy a solar node in permanent shade. A solar unit that has shut down for battery protection will not respond to a button press; expose the panel to light and allow the cell to recover before diagnosing a radio fault.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`+22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

If a 20 dBm setting is used instead of +22 dBm, subtract the 2 dB difference. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

For an agricultural or building installation, add the wall, roof, vegetation and cable losses to the 5 km example; a 20 dB extra loss reduces the remaining margin to about 35.8 dB and moves the practical cell-edge closer. Measure the received signal at the intended height before fixing the enclosure.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                             |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                                        |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                          |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode                |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, temperature, humidity/soil/CO₂ and status fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty               |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                          |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored               |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature           |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch                      |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry             |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                         |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe installed in soil, food or a duct, record the insertion depth and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the LHT65N/LHT65S; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. For an LB lithium-thionyl-chloride model, never attempt to recharge the cell; the manual specifies a non-rechargeable ER/CR-type battery. If the pack is swollen, leaking or has been immersed, isolate the unit and replace it rather than continuing to use the enclosure.

### Deployment scenarios

#### Cold-room and pharmacy ambient monitoring

Mount the LHT65N inside the room, away from the door, evaporator and direct lamp heat. Use the 20-minute default or a modestly shorter interval that still meets the site's audit requirement. Keep the probe or the whole node out of washdown jets unless the enclosure and probe protection have been confirmed for that exposure. Compare against a calibrated reference logger before releasing the room to service.

#### Greenhouse and polytunnel air measurement

A polytunnel combines high humidity, condensation and a weak indoor-to-outdoor RF path. Put the node under a rain shield but not inside a sealed box; the humidity sensing element needs representative air. Use the LHT65S with a small external antenna at the tunnel entrance if the gateway is outside, and log the daily temperature swing so the alarm thresholds account for the natural diurnal range.

#### Cabinet and switch-room retrofit

If a metal cabinet blocks the internal LHT65N antenna, either mount an LHT65S antenna outside the cabinet or move the node to the cabinet's exterior with a short probe run. Do not trap the sensor in the same pocket as a heat-producing inverter. Record the cabinet's normal internal temperature with the door closed, because a door-open commissioning reading is not a valid baseline.

#### Door or dry-contact interlock

The DS or DC bundle can report a door state or an external contact, but the manual ships DS in interrupt mode with a 12-hour interval. For a security or cold-room door alarm, confirm that the chosen firmware/alarm mode sends an event promptly and test both open and closed transitions. The door contact is a magnetic sensor, not a substitute for a certified life-safety alarm.

#### Cold-chain proof-of-concept with intermittent coverage

For a truck or remote room with patchy coverage, enable datalog, configure time synchronisation and queue a poll after the vehicle returns. The node can store thousands of records, but retrieval is still a Class A downlink and the timestamps depend on a successful server time exchange. Do not design a regulatory cold-chain record around a feature you have not validated end to end.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for LHT65N/LHT65S. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                                                       | Likely cause                                                                              | Fix                                                                                                                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| External temperature reads 327.67 °C                                          | E3 mode selected but no probe connected, or probe cable open                              | Check `AT+EXT`, reseat the probe, confirm the E3 connector; expect the manual's `0x7FFF` sentinel when no sensor is present             |
| External reading uses the wrong field or the decoder shows an absurd humidity | `EXT` code does not match the fitted probe (E3 vs E31F vs TMP117)                         | Set the matching `AT+EXT`/downlink code, restart the sample and use the decoder branch for that probe                                   |
| Datalog poll returns data but timestamps are missing or wrong                 | `SYNCMOD` not enabled, `PNACKMD` not set, or the server never answered the time request   | Follow the manual's datalog enable sequence; confirm a time sync success flag; check the poll payload start/stop/interval               |
| Door or dry-contact event never appears                                       | DS/DC is treated as a temperature probe, or the interrupt/counting mode is not configured | Set `EXT=4` for interrupt or `EXT=8` for counting as appropriate; for DS check the 12-hour default interval and the magnet gap (\~3 cm) |
| LHT65S still has poor range after fitting the antenna                         | Antenna not connected, wrong 868/915 antenna, or enclosure still shielding the radiator   | Fit the supplied band-correct antenna, check the SMA torque, and route the antenna outside the metal enclosure                          |
| No uplink and no gateway traffic                                              | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna             | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light     |
| Join Requests visible but no Join Accept                                      | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                  | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                    |
| Joined, but no sensor payload                                                 | Wrong FPort filter, decoder not attached, or device still in a configuration mode         | Allow the first scheduled uplink; check FPort 2; attach the product decoder; read device status on FPort 5                              |
| Payload decodes to zero or impossible values                                  | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode     | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                   |
| Battery reading falls quickly                                                 | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell  | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                      |
| Downlink never arrives                                                        | Server queued it outside a Class A window, wrong port or malformed payload                | Wait for the next uplink; confirm the port and command length; send one read-only command first                                         |
| Reading is plausible but drifts                                               | Probe contamination, wrong calibration medium, cable damage or sensor ageing              | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                |
| Configuration lost after reboot                                               | Command not saved, wrong downlink format, or firmware update reset defaults               | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                       |
| Water ingress or condensation                                                 | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve               | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                           |
| Device will not respond to ACT                                                | Battery protection (LS), depleted battery, or button gesture not held long enough         | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                      |

### References and validation

This page was written from the Dragino Documentation Center article **LHT65N/S LoRaWAN Temperature & Humidity Sensor** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/temperature-humidity-sensors/lht65n/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No LHT65N/LHT65S was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Two source details need to be handled deliberately. The E3 external-temperature specification appears as −55 to +125 °C in the specification block and −40 to +125 °C in the probe table; this page reports both rather than choosing one silently. The E31F section likewise carries separate base and probe temperature ranges. The manual also notes that the external four-byte field is absent when `EXT=0`, even though the introduction describes an 11-byte payload; the practical rule is to let the decoder branch on the EXT code. Finally, the LHT65N/S page's TTN screenshots contain a `DMT01` label in one registration comment — a documentation copy-over typo, not a different device identity. Retailer-only codes such as `LHT65N-331F` and the separate E5/PIR/VIB families are called out in the tables so they are not mistaken for official LHT65N probe codes.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [S31/S31B temperature and humidity sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [D20/D22/D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [LTC1/LTC2 PT100 transmitter](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino DLOS8N gateway](dragino-dlos8n-outdoor-gateway.md) · [LPS8v2 indoor gateway](dragino-lps8v2-indoor-gateway.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
