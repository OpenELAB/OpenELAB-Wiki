---
description: >-
  Dragino PT100 probe guide for DR-SI, DR-LT, DR-HT, DR-UHT, DR-FSA and DR-FT:
  official ranges, dimensions, cable lengths, LTC1/LTC2 channels, two-wire and
  custom-probe wiring, FPort 2 error values, res
keywords:
  - Dragino DR-SI probe
  - Dragino DR-LT probe
  - Dragino DR-HT PT100
  - Dragino DR-UHT probe
  - Dragino DR-FSA probe
  - Dragino DR-FT flat PT100
  - LTC1 LTC2 PT100 probe
  - PT100 Class A sensor
  - PT100 two wire connection
  - LTC2 probe wiring
  - LTC1 3-wire PT100
  - PT100 probe temperature range
  - Dragino LTC datalog
  - PT100 probe troubleshooting
---

# Dragino DR-SI to DR-FT PT100 Probes: Ranges, Wiring and LTC1/LTC2 Integration

{% hint style="info" %}
**Six 3-wire PT100 probe choices for the LTC1-LB/LS and LTC2-LB/LS transmitters.** The probes are passive sensing elements, not LoRaWAN nodes, and the manual sells the LTC host separately. Match the probe range, cable length, diameter and mounting method to the process before choosing an order code.
{% endhint %}

### What Dragino DR-SI, DR-LT, DR-HT, DR-UHT, DR-FSA and DR-FT PT100 probes is — and what it is not

The Dragino DR-SI, DR-LT, DR-HT, DR-UHT, DR-FSA and DR-FT are **PT100 resistance-temperature probes offered as the sensing options for the LTC1-LB/LS and LTC2-LB/LS LoRaWAN temperature transmitters**. A PT100 is a platinum resistance thermometer whose nominal resistance is 100 Ω at 0 °C; the LTC host drives a **3-wire measurement** through a **24-bit ADC** and converts that resistance into temperature before uplinking. The probe is the part that touches the process. It contains no radio, battery, decoder, address or network identity.

That separation is the first purchase decision. The official page has one manual for the **LTC1/LTC2-LB/LS host** and its **§1.10 probe variants**. LTC1 has one measurement channel and one internal 24-bit ADC; LTC2 has two channels and two ADCs. On an LTC1 the second temperature field is always **0.0 °C**, not a valid second reading. §7 also states that the transmitter part number **does not include the temperature sensor** and that the probe is purchased separately as DR-SI, DR-LT, DR-HT, DR-FSA or DR-FT. DR-UHT appears in the §1.10 variant table and is sold by a retailer in the workbook, but is absent from that §7 sentence.

The six probes cover very different duties: general immersion (DR-SI), low temperature down to −196 °C (DR-LT), high temperature to 450 °C (DR-HT), ultra-high temperature to 600 °C (DR-UHT), food-safety insertion with a long narrow stem (DR-FSA), and surface attachment (DR-FT). Every entry is labelled **PT100 Class A, ±0.6 °C** by Dragino. This page treats that as the manufacturer's published claim, not an independently verified calibration result, and flags the places where the manual leaves an important engineering value unpublished.

The probes are **not** LoRaWAN end nodes, thermocouples, thermistors, 4–20 mA transmitters or standalone displays. Do not connect one to a generic voltage logger and expect the LTC wire colours, excitation or conversion to match. A compatible LTC1/LTC2 host — or an application-specific PT100 instrument whose excitation and lead compensation have been checked — is required. For the complete FPort 2, 3, 7 and 8 packets, AT commands, alarm logic and datalog workflow, see the dedicated [LTC1/LTC2 transmitter guide](dragino-ltc1-ltc2-pt100-transmitter.md).

### Variant, probe and order-code matrix

| Order code | Official description           | Mounting | Cable | Probe dimensions  | Temperature range | Published notes                                                                                 |
| ---------- | ------------------------------ | -------- | ----- | ----------------- | ----------------- | ----------------------------------------------------------------------------------------------- |
| **DR-SI**  | Standard IP68 Probe Version    | Insert   | 2 m   | φ5 × 30 mm        | −60 to 200 °C     | General-environment version; the only variant whose description explicitly claims IP68          |
| **DR-LT**  | Low Temperature Version        | Insert   | 2 m   | φ5 × 30 mm        | −196 to 150 °C    | The article names low-temperature and vaccine-transport measurement as the intended environment |
| **DR-HT**  | High Temperature Version       | Insert   | 3 m   | φ4.5 × 30 mm      | −70 to 450 °C     | High-temperature duty                                                                           |
| **DR-UHT** | Ultra High Temperature Version | Insert   | 3 m   | φ6 × 50 mm        | −40 to 600 °C     | Listed in §1.10, omitted from the §7 probe-option line                                          |
| **DR-FSA** | Food Safety Version            | Insert   | 2 m   | φ4 × 150 mm       | −40 to 260 °C     | Silicone cable and handle are rated to 200 °C; read that limit against the 260 °C probe range   |
| **DR-FT**  | Flat Type Version              | Attached | 2 m   | 3.6 × 7.5 × 20 mm | −60 to 200 °C     | Flat sensing face intended to be fixed to the measurement point                                 |

The manual's §1.10 rows describe each variant as an “LTC1/LTC2-LB/LS with 1 × … PT100 probe.” That wording describes a bundle or variant concept and sits beside §7's explicit statement that the base part number excludes the sensor. The workbook supports the reading that the probes are separate order lines: it prices DR-SI, DR-LT, DR-HT, DR-UHT, DR-FSA and DR-FT as probes, not as transmitter-plus-probe kits. Confirm the seller's contents before ordering, especially where a retailer title says only “for LTC2-LB.”

All six are listed as **Class A, ±0.6 °C**. The page does not print a separate accuracy-versus-temperature curve, tolerance band, self-heating coefficient, drift rate or calibration uncertainty. It also does not publish an IP rating for DR-LT, DR-HT, DR-UHT, DR-FSA or DR-FT even though DR-SI is explicitly called IP68. Those omissions matter when choosing a steam, autoclave, food-contact or washdown probe: obtain written confirmation from Dragino rather than extending DR-SI's IP68 label to the whole family.

### Official specifications

| Parameter                  | Official value                                          | Interpretation                                                           |
| -------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------ |
| Sensing element            | 3-wire PT100                                            | Platinum resistance thermometer, nominal 100 Ω at 0 °C                   |
| Declared tolerance         | Class A, ±0.6 °C on every variant                       | Manufacturer claim; no calibration certificate or drift curve is printed |
| Host channels              | LTC1: 1 channel; LTC2: 2 channels                       | Each LTC2 channel has its own 24-bit ADC                                 |
| Host radio                 | LoRaWAN 1.0.3 Class A                                   | OTAA keys preloaded; periodic uplink, downlink configuration             |
| Host default interval      | 20 min (`AT+TDC=1200000` ms)                            | Configurable by AT command or LoRaWAN downlink                           |
| Host configuration         | BLE 5.1, UART AT console at 9600 baud, LoRaWAN downlink | AT console is password-protected                                         |
| Datalog                    | Up to 3328 data packets                                 | Requires time synchronisation and non-ACK datalog operation              |
| Frequency range            | 862–1020 MHz                                            | Exact band is set by the ordered frequency-band variant                  |
| Maximum RF output          | +22 dBm                                                 | LoRa transmit current quoted at 125 mA for 20 dBm and 82 mA for 14 dBm   |
| Receiver sensitivity       | Down to −139 dBm                                        | Manufacturer specification                                               |
| Host operating temperature | −40 to 85 °C                                            | The probe's range governs the process, not this electronics range        |
| LB battery                 | 8500 mAh Li-SOCl₂ primary pack                          | Non-rechargeable; long-term duty cycle                                   |
| LS battery                 | Solar panel plus 3000 mAh rechargeable Li-ion cell      | Low-light exposure can bring on battery protection                       |
| Host sleep current         | 5 µA at 3.3 V                                           | Quoted host sleep figure, not total lifetime average                     |
| Battery maximum current    | 130 mA continuous, 2 A for 1 s boost                    | Quoted battery limits; not a probe excitation specification              |
| Enclosure and mechanical   | Dimensions and packing values are blank in §8           | Obtain current drawings and shipping data before enclosure design        |

A PT100 probe is passive, so the host's sampling circuit and cable resistance dominate the electrical model. Three-wire connection lets the LTC compensate for equal lead resistance in the two matched leads, but the manual publishes no acceptable lead-resistance window, excitation current, measurement duration, settling time or maximum cable extension. The supplied 2 m or 3 m cable is therefore the validated assembly. If a longer run is essential, get written confirmation from Dragino; do not assume that any three-core copper cable preserves the stated ±0.6 °C claim.

Temperature range and material temperature resistance are not synonyms. DR-FSA is the clearest example: its probe range is −40 to 260 °C while the silicone cable and handle are described as resistant to **200 °C**. At a 240 °C process the metal stem may tolerate the heat, but the cable/handle limit still applies. DR-UHT reaches 600 °C on paper; the manual does not state the sheath alloy, insulation material, pressure rating, minimum bend radius, immersion depth or allowable thermal cycling.

### Specifications the manual does not publish

The manual does not publish the LTC host's temperature accuracy separate from the probe, ADC resolution in temperature terms, effective resolution, conversion time, sample filtering, excitation current, lead-resistance cancellation range or maximum allowable cable resistance. It gives no probe tolerance table at temperature, no drift per year, no self-heating effect, no response time t90, no thermal time constant, no minimum immersion depth, no pressure rating, no chemical-compatibility list, no sheath or insulation material beyond DR-FSA's silicone note, no ingress rating for five of the six variants, no connector sealing class, no cable bend radius, no tensile or vibration rating, no EMC/CE declaration and no calibration certificate.

§1.9's mechanical drawing area does not provide usable dimension text in the reviewed copy; §8 leaves every device-size, weight, package-size and package-weight field blank. The FAQ has a heading asking how to fix the DR-FT flat probe but no visible instructions beneath it. §7 omits DR-UHT even though §1.10 lists it, and neither section explains whether a probe-only order includes a calibration certificate, mounting clip, heat-shrink sleeve, terminal tail or spare connector. The −983 disconnected-converter value is printed beside fields that otherwise decode as signed tenths of a degree; the page does not explain whether −983 is a literal decoded value or an abbreviated diagnostic code. Ask Dragino to confirm those points against the exact firmware and probe revision before designing a compliance test or a custom decoder.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook shows different coverage for each probe. VAT-inclusive and VAT-exclusive columns are not directly comparable, and a blank cell means no offer was captured rather than confirmed unavailability.

| Probe      | IoT-Shop                         | Antratek                                  | EXP-Tech                        | Workbook caution                                                               |
| ---------- | -------------------------------- | ----------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------ |
| **DR-SI**  | €15.35 incl. VAT; SKU `DG-DR-SI` | €14.28 incl. / €12 excl.; SKU `DR-SI`     | €12.68 excl.; SKU `DR-SI`       | Normalised SKU; IoT-Shop SKU is URL-derived                                    |
| **DR-LT**  | €17.73 incl.; SKU unavailable    | €16.66 incl. / €14 excl.; SKU `DR-LT`     | €13.84 excl.; SKU `R51371`      | Single listings and unconfirmed matches; separate IoT-Shop row also has no SKU |
| **DR-HT**  | €14.16 incl.; SKU `DG-DR-HT`     | €14.28 incl. / €12 excl.; SKU `DR-HT`     | €12.68 excl.; SKU `DR-HT`       | Normalised SKU; IoT-Shop SKU URL-derived                                       |
| **DR-UHT** | No row                           | €34.51 incl. / €29 excl.; SKU unavailable | No row                          | One unconfirmed listing; the highest-priced probe by a wide margin             |
| **DR-FSA** | €21.30 incl.; SKU `DG-DR-FSA`    | No row                                    | €15.76 excl.; SKU `EXP-R51-373` | Single listings and unconfirmed matches                                        |
| **DR-FT**  | €15.35 incl.; SKU `DG-DR-FT`     | No row                                    | €12.68 excl.; SKU `DR-FT`       | Normalised SKU; IoT-Shop SKU URL-derived                                       |

The workbook does not resolve the §7 omission of DR-UHT: the only visible DR-UHT offer is one Antratek row whose SKU is unavailable. Treat that as a lead, not proof of a stable catalogue part. DR-LT is especially fragmented: the workbook appears to hold multiple retailer descriptions or rows with differing SKU availability, so confirm the order code, cable length and connector on the quotation. The workbook does not include the LTC1/LTC2 transmitter in these probe rows; budget for the host separately unless a seller explicitly quotes a bundle.

### The official illustrations: what each figure shows

![Official LTC1 and LTC2 LoRaWAN PT100 transmitter family with probe assemblies](https://wiki.dragino.com/assets/images/1756447178653-126-b09efe2f4b9c81e0d30fd679bcb45bfb.png)

_The official family illustration groups the **LTC1** (one-channel) and **LTC2** (two-channel) hosts with the PT100 probe options. Use it to distinguish the radio/ADC enclosure from the passive sensing probe, which is the subject of this page. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

![LTC1 sampling module with labelled button and LED](https://wiki.dragino.com/assets/images/1756275155765-286-cf9bcb85556ea497fcaca45070cd3e96.png)

_Close view of the **LTC1 sampling module** in the official article. The red call-outs identify the module, the LED and the button; the table in §1.6.2 says one button press samples and uploads immediately, while §1.6.2 notes the green sample flash and blue ACK indication controlled by `AT+LTCLED`. Source: Dragino LTC1/LTC2-LB/LS article §1.6.2._

![LTC2-SI standard PT100 probe assembly](https://wiki.dragino.com/assets/images/image-20240905135914-8-855cf38500bf1ed99f9a17ea458fd4be.png)

_The coiled **LTC2-SI** assembly — the standard probe option shown in the official probe-variant table — with its stainless stem, reinforced cable and locking connector. The DR-SI range is −60 to 200 °C and the assembly is 2 m long. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

![LTC2-LT low-temperature PT100 probe assembly](https://wiki.dragino.com/assets/images/image-20240905140414-9-ce2d7bc95d9cbe143d589fd98cbbffcb.png)

_The **LTC2-LT** probe assembly shown in the official probe-variant table. This is the low-temperature option, rated −196 to 150 °C, with a 2 m cable and φ5 × 30 mm stem. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

![LTC2-HT high-temperature PT100 probe assembly](https://wiki.dragino.com/assets/images/image-20240905140957-12-6ab12d841d55122904af608af9cca351.png)

_The **LTC2-HT** assembly with a metal cable armour/braid and a longer 3 m lead. Its official range is −70 to 450 °C and its stem is φ4.5 × 30 mm. Compare the cable and connector temperature limits with the process temperature, because only the probe range is printed. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

![LTC2-UHT ultra-high-temperature PT100 probe assembly](https://wiki.dragino.com/assets/images/image-20240905140643-10-bb5e1091926e65f8f898f1c6ad0af7ff.png)

_The **LTC2-UHT** probe shown in the official variant table: −40 to 600 °C, 3 m cable and φ6 × 50 mm stem. The variant is present in §1.10 but omitted from the §7 probe-option sentence, so confirm the order code explicitly. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

![LTC2-FT flat-type PT100 probe assembly](https://wiki.dragino.com/assets/images/image-20240905140832-11-01d73a38624743856b4b6e96203bc898.png)

_The **LTC2-FT** flat sensing head and coiled lead. This is the only attached-type option in the family: −60 to 200 °C, 2 m cable and a 3.6 × 7.5 × 20 mm sensing head designed to be fixed to the measurement point. The manual has a fixing heading but no visible instructions beneath it. Source: Dragino LTC1/LTC2-LB/LS article §1.10._

### What ships with the probe, what ships with the host, and what is missing from the packing list

The official article gives two packing statements that must be read together. §7 says the LTC1/LTC2 transmitter part number **does not include the temperature sensor** and that the probe is purchased separately. §8's short packing list then says the package includes the LTC1/LTC2-LB or LTC1/LTC2-LS transmitter × 1 — and leaves every size and weight blank. There is no separate probe packing table in the reviewed copy.

For a normal build, therefore, expect two order lines: the **LTC1 or LTC2 radio/ADC host** and the **DR-… PT100 probe**. A retailer may quote them as a bundle, but the manual's base part number does not prove that a probe is in the box. Confirm three things on the dispatch note: the LTC1 versus LTC2 channel count, the exact DR- probe code, and the frequency-band suffix on the host. The workbook's probe rows show that the same probe can appear under several retailer labels, including DR-SI/“Standard Probe” and R51371 for DR-LT.

The manual does not print a probe-only packing list. It does not state whether a calibration certificate, terminal tail, connector dust cap, heat-shrink sleeve, mounting clip, adhesive for DR-FT, grounding lead or spare gland is included. No power supply, solar panel accessory, USB-TTL adapter, BLE dongle, enclosure, pole clamp or extension lead is listed as part of the host pack. The LS host adds a solar panel and rechargeable cell as described in the host specification, but that is a host variant, not a probe accessory.

Treat the probe cable and connector as the supplied assembly and protect them during installation. The article's earlier wire-colour/connector detail belongs to the LTC host interface, not to every probe. If a site needs a custom tail, order it with a known connector rather than cutting the supplied probe on the bench. Cutting voids the maker's assembly and creates a junction that the manual's testing does not cover.

### How PT100 data appears in LTC1/LTC2 payloads — and what the error codes mean

The probe has no payload of its own. Its resistance is sampled by the LTC1/LTC2 host, converted to temperature, and placed in the host's LoRaWAN frames. The important decoding facts for probe commissioning are below; the full command and packet reference is on the [LTC1/LTC2 transmitter page](dragino-ltc1-ltc2-pt100-transmitter.md).

### FPort 5 — device status (send `26 01` to request it)

The status frame carries **Sensor Model `0x3D`**, firmware version, frequency-band code, sub-band and battery voltage. Battery examples in the article are `0x0CFC` = 3324 mV and `0x0B49` = 2889 mV. A decoder that does not recognise model `0x3D` will often show no temperature field at all even when the probe and host are healthy.

### FPort 2 — general acquisition mode (default)

The normal frame is **battery (2 bytes) | interrupt/level/alarm flags (1) | channel 1 temperature (2) | channel 2 temperature (2) | Unix timestamp (4)**. Each temperature is a signed 16-bit integer in tenths of a degree Celsius. The manual's examples are:

| Raw field            | Calculation                                                              | Decoded temperature                            |
| -------------------- | ------------------------------------------------------------------------ | ---------------------------------------------- |
| `01 05`              | `0x0105 = 261`; `261 / 10`                                               | **26.1 °C**                                    |
| `FF 3F`              | `0xFF3F = 65,343`, interpreted signed as −193; `−193 / 10`               | **−19.3 °C**                                   |
| `F3 34`              | signed −3276; `−3276 / 10`                                               | **−327.6 °C — PT100 probe not connected**      |
| No raw field on LTC1 | LTC1 has a single 24-bit ADC, so channel 2 is fixed rather than measured | **0.0 °C is reported on channel 2 of an LTC1** |

The disconnected-probe sentinel is **−327.6** according to the article. The second diagnostic reads **−983** and is described as “PT100 converter is not connected.” That value is not a plausible process temperature and does not follow the normal tenths-of-a-degree arithmetic without explanation; the page does not say whether −983 is a literal decoded value or a shortcut for −98.3 °C. Store the raw two bytes and mask both sentinels before a dashboard or alarm rule sees them.

The one-byte flags field reports whether the uplink was interrupt-triggered, the interrupt-pin level, and the channel 1/2 high and low temperature-alarm flags. Alarm flags only move when alarm mode is enabled with `AT+WMOD=1`; the article's bit description has typographical overlaps and does not cleanly publish every bit position. Verify a flag's actual bit with Dragino before relying on it for a safety interlock.

### FPort 3 — datalog polling

A datalog record is **11 bytes**: reserved (2) | channel 2 temperature (2) | channel 1 temperature (2) | interrupt flags (1) | Unix timestamp (4). Channel 2 comes **before** channel 1 in FPort 3, the reverse of FPort 2. The article's example `0000 00F7 00FC 42 66DBFFD0` therefore decodes to channel 2 = 24.7 °C, channel 1 = 25.2 °C, timestamp 1725693904 = 2024-09-07 07:25:04 UTC. Up to 3328 records are stored; the page's US915 example sends one record at DR0, four at DR1, eleven at DR2 and twenty-two at DR3. An empty poll returns eleven zero bytes.

### FPort 7 and FPort 8 — continuous sampling

`AT+MOD=2,aa,bb` records at `aa` seconds and uplinks `bb` groups together. With `AT+MOD=2,60,5`, both channels are sampled five times at one-minute intervals and the 22-byte FPort 7 payload contains battery plus five 4-byte channel-1/channel-2 pairs. Since v1.3.0, `AT+MOD=2,60,5,1` or `…,2` selects one channel and sends 2-byte groups on **FPort 8**, giving 12 bytes in that example. The article warns that long payloads force a lower data rate and shorten range, and that continuous mode is high-consumption.

### Resistance in the payload decoder

From FAQ §6.7, the resistance in ohms is calculated **in the payload decoder**, not by a firmware change. Install the decoder matching the device firmware — the v1.0 or ChirpStack v4 decoder for v1.0, and the v1.2 decoder for v1.2 or above. The added fields are `Resistance_Channel1` and `Resistance_Channel2` on FPort 2, and `Resistance_DATALOG` on FPort 3 or FPort 7 (continuous mode, v1.2 decoder). Values are rounded to three decimals with trailing zeros removed: 0 °C is printed as `100`, not `100.000`. This is useful for checking a probe against an ice/water bath, but it does not replace a calibrated resistance bridge or provide an uncertainty budget.

### Wiring the PT100 probe, custom leads, alarms and installation decisions

### The probe is wired to the LTC host, not directly to LoRaWAN

The LTC1/LTC2 has a three-wire PT100 interface. The article does not publish a probe-cable colour table for the standard DR- probe, so use the supplied connector keying and do not swap conductors blindly. For a factory DR- probe, plug the sealed connector into the LTC host with the power off, strain-relieve the cable and keep the connector out of standing water. On an LTC1, only channel 1 is meaningful; leave channel 2 unpopulated and ignore its fixed 0.0 °C field.

### Custom PT100 probes

FAQ §6.2's instruction is deliberately brief: **cut off one end of the original probe**, peel back the wire core and connect the custom probe according to the corresponding positive and negative poles. That is a field modification of a supplied assembly, not a documented plug-in adapter. Record which original lead was cut, preserve the connector, and verify polarity before power-on. The manual gives no custom-probe acceptance test, shielding rule or maximum extension length.

### Two-wire PT100 probes

FAQ §6.3 gives the only explicit colour instruction:

* **Positive terminal ← black wire**
* **Negative terminal ← red wire**
* **Short-circuit the red and white wires**

Use that only with the stated LTC host wiring and only after confirming the probe is a genuine two-wire PT100. A two-wire probe cannot cancel lead resistance the way a three-wire probe can, and the article does not quantify the resulting error. Keep the added short as short and secure as possible; do not leave it floating or use a long jumper that adds resistance.

### Configuration and evidence trail

Select **BLE 5.1** from the Dragino app, or use a USB-to-TTL adapter at **9600 baud** on the UART console. The AT console is password-protected: enter the `AT+PIN` printed on the box label (the screenshot uses `123456`) and then `ATZ`. The console times out after five minutes of inactivity, and some terminals need an explicit carriage return/line feed because their Send button does not add ENTER.

Useful first checks are `AT+TDC=?` (default `1200000` ms = 20 min), a button-triggered uplink, the FPort 5 status frame, and one FPort 2 decode with a known room-temperature probe beside a reference thermometer. Do not begin by changing the interval or alarm thresholds; establish that the probe reports a stable, plausible channel first.

### Temperature alarms

`AT+WMOD=0` disables alarm mode (default); `AT+WMOD=1` enables it. `AT+CITEMP` sets the alarm check interval in minutes (default 1). `AT+ARTEMP=low1,high1,low2,high2` sets the four thresholds in °C. The article's example `AT+ARTEMP=-200,800,-200,800` maps to the downlink `A7 FF38 0320 FF38 0320`: −200 is `0xFF38` in two's-complement 16-bit form and 800 is `0x0320`. A second example, `A7 000A 0064 000A 0065`, sets channel 1 to 10–100 °C and channel 2 to 10–101 °C. The values must sit inside the probe's physical range; an alarm at 600 °C on a DR-SI will not make the DR-SI survive 600 °C.

### Installation by probe type

* **DR-SI / DR-LT / DR-HT / DR-UHT (insertion).** Immerse the stem to a depth confirmed by Dragino; the manual does not publish a minimum immersion depth. Use a thermowell or compression fitting rated for the process. Keep the cable and connector outside the hot or wet zone. For DR-HT and DR-UHT, check the cable/insulation temperature limit separately from the metal tip range.
* **DR-FSA (food safety).** The long φ4 × 150 mm stem is intended for food-temperature measurement. The silicone cable and handle are rated to 200 °C, below the 260 °C probe maximum. A 200–260 °C process therefore requires a different mounting or a written clarification. Clean according to the plant's food-safety procedure; the manual publishes no chemical list.
* **DR-FT (surface attachment).** The flat head is meant to be fixed to the measurement point. §6.6's heading asks how to fix it but gives no steps or adhesive. Use a mechanically secure, thermally conductive attachment approved for the surface temperature, and test the thermal lag before trusting a fast transient.

### Choosing a channel count and host

Choose **LTC1** for one point and **LTC2** for two points — for example, flow and return of a heat exchanger, or two zones of a fridge. Each LTC2 channel has its own 24-bit ADC, so the two probes are independent inputs. The host's two channels should not be paralleled onto one probe. For long-term logging, enable time synchronisation (`AT+SYNCMOD=1`, default) and `AT+PNACKMD=1`, then poll `0x31` for a time window; the detailed window frame is on the LTC1/LTC2 page.

For solar LS installations, a dead-looking host with no LED response may simply have its rechargeable cell in protection; FAQ §6.5 says to expose the solar panel to direct sunlight. For a primary LB install, plan for a non-rechargeable Li-SOCl₂ pack and do not wire a solar charger to it.

### Downloads and technical documents

| Document or resource                   | What it contains                                                                                                          | Where to get it                                                                                                                                                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Official LTC1/LTC2-LB/LS article       | Probe variants, host specifications, FPort formats, datalog, AT commands and FAQ §6.7 resistance decoding                 | [https://docs.dragino.com/docs/LoRaWAN-End-Node/Temperature-and-Humidity-Sensors/ltc1-ltc2-lb-ls](https://docs.dragino.com/docs/LoRaWAN-End-Node/Temperature-and-Humidity-Sensors/ltc1-ltc2-lb-ls)                                                                  |
| TTN/ChirpStack payload decoder folder  | v1.0 and v1.2 decoders, including resistance fields                                                                       | [https://github.com/dragino/dragino-end-node-decoder/tree/main/LTC1-LB%26LTC2-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/LTC1-LB%26LTC2-LB)                                                                                                  |
| LTC1/LTC2 firmware folder              | Firmware images and changelog                                                                                             | [https://www.dropbox.com/scl/fo/q3w10zxznqvf0bdtdflab/AP\_PngyY1vh2bCjn2nJl67M?rlkey=gxs04he1zbtv0cr37tt5bl2nr\&st=rqy2x03q\&dl=0](https://www.dropbox.com/scl/fo/q3w10zxznqvf0bdtdflab/AP_PngyY1vh2bCjn2nJl67M?rlkey=gxs04he1zbtv0cr37tt5bl2nr\&st=rqy2x03q\&dl=0) |
| OTA firmware update guide              | Wireless update procedure                                                                                                 | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/)                                                                                                  |
| UART TTL firmware update guide         | Cabled fallback procedure                                                                                                 | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/uart-ttl-upgrade-mode/)                                                                                                        |
| General AT commands and downlinks      | Shared DLWS-005 commands used with the LTC-specific set                                                                   | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/)                                                                                              |
| Battery and power-consumption analysis | Dragino's battery model for LB and LS nodes                                                                               | [https://wiki.dragino.com/docs/FAQs/battery-life-calculation/](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/)                                                                                                                                        |
| Dragino support                        | Ask for a corrected probe packing list, DR-UHT order confirmation, mechanical drawing and the −983 sentinel clarification | [support@dragino.com](mailto:support@dragino.com)                                                                                                                                                                                                                   |

Save the article revision, the exact probe order code, the host band suffix, the decoder version and a photograph of the connector label with the asset record. The manual's download links are live pointers rather than archived attachments; keep local copies of the firmware and decoder actually deployed so a later upstream edit cannot change a validated build.

### Frequently asked questions

**Which probe is the all-purpose choice?** DR-SI is the standard general-environment version, with the shortest 2 m lead and a claimed IP68 construction. It is the sensible default only when the process stays inside −60 to 200 °C and the seller confirms the exact bundle contents.

**Why does the manual say the transmitter excludes the sensor while the variant table says “with 1 × probe”?** §1.10 is a probe-variant description table; §7 is the order notice. Treat the probe as a separate line unless the quotation explicitly bundles it, and verify the box contents against both documents.

**Can I use the LTC2 with one probe and leave channel 2 empty?** Yes, but channel 2 will report the disconnected/error condition rather than a second measurement. One LTC1 may be cheaper if only one point is needed. On an LTC1, channel 2 is always 0.0 °C and must not be treated as a real reading.

**What does −327.6 °C mean?** The official page says it means the PT100 probe is not connected. Check the connector, the probe cable, a cut lead, and the custom/two-wire wiring. Mask the value in the decoder so it never reaches a dashboard as a measurement.

**What does −983 mean?** The page says it means the PT100 converter is not connected. It is a diagnostic, not a temperature. Ask Dragino to confirm whether −983 is literal or a shorthand for −98.3 °C, and preserve the raw bytes.

**Can I connect a two-wire PT100?** FAQ §6.3 explains how: cut the original lead, use black for the positive terminal, red for the negative terminal, and short red to white. The page gives no accuracy penalty for two-wire operation. Treat that as a bench-approved modification and verify the result against a reference.

**Can I connect a third-party PT100?** Only by following FAQ §6.2's cut-and-join method and confirming the lead configuration. Dragino publishes no electrical limits for custom probes, so a mismatch in excitation, insulation or maximum cable resistance is your risk.

**Can I calibrate the probe in the field?** The page publishes alarm thresholds and resistance reporting, not a probe-calibration procedure or a user calibration coefficient. Use the resistance fields to check a known ice-point or reference bath, but do not invent an offset unless the host documentation explicitly supports one.

**Does the page list a pressure rating for steam or autoclave use?** No. It gives temperature ranges and DR-SI's IP68 description, but no pressure, steam, chemical or cycling specification for any probe. Obtain a written rating before using one in a pressurised vessel.

**How do I tell whether the probe is reading or the host is simply asleep?** Press the host button for a 1–3 s uplink, connect BLE/LoRaWAN and read FPort 5 and FPort 2. A valid status with a disconnected temperature means the radio is healthy and the probe circuit is not; no uplink at all needs host power, join and console checks first.

### Step-by-step: bench the probe, wire the LTC host, join the network and decode a frame

The DR-SI, DR-LT, DR-HT, DR-UHT, DR-FSA and DR-FT probes are passive PT100 sensing elements. The battery, the radio, the LoRaWAN join, the datalog and the timestamps all live in the **LTC1-LB/LS or LTC2-LB/LS host**, not in the probe. That split fixes the order of work: prove the probe at the connector, fit it to the host with the power off, bring the host up over BLE or UART, join the network, and only then trust the temperature field in a payload. A wrong-range probe, a two-wire probe on three-wire wiring or a connector that is not fully seated can all produce a plausible-looking number — until the sentinel appears.

#### Step 1 — Match the probe to the process, the channel count and the host band

Write down the process temperature window, the immersion depth, the stem diameter, the cable length and the mounting style before choosing an order code. Use the variant table above: DR-SI for general immersion, DR-LT for cryogenic and vaccine work down to −196 °C, DR-HT to 450 °C, DR-UHT to 600 °C, DR-FSA for a long food-safety stem, and DR-FT for a flat surface head. Then confirm two limits the headline range hides: DR-FSA's silicone cable and handle are only rated to **200 °C**, and the cable and connector on the DR-HT/DR-UHT must also survive the process environment, not just the metal tip.

Choose **LTC1** for a single measuring point and **LTC2** for two, because LTC2 carries two independent 24-bit ADCs. On an LTC1 the channel-2 temperature field is fixed at 0.0 °C and is not a reading. Order the host in the right band suffix (`-XX`), because each frequency band ships with its own firmware; the host part number **excludes the probe**, so the probe is a separate order line (§7 of the LTC1/LTC2 manual).

#### Step 2 — Bench-check the probe before it is installed

With the host powered off, plug the sealed probe connector into the LTC host and confirm the connector is keyed and fully seated. Before committing the probe to a thermowell, read its resistance on the bench: the payload decoder's `Resistance_Channel1` and `Resistance_Channel2` fields (FAQ §6.7) report the PT100 in ohms, rounded to three decimals with trailing zeros removed — 0 °C prints as `100`, not `100.000`. Put the probe in an ice/water bath and check the reading approaches 100 Ω and 0 °C; warm it in your hand and watch the resistance rise. If the host reports **−327.6 °C** the PT100 probe is not connected; if it reports **−983** the PT100 converter is not connected. Neither value is a measurement. Mask both in the decoder before they can reach a dashboard.

#### Step 3 — Power the host, then wake BLE or the UART console

The LB host runs from a non-rechargeable **8500 mAh Li-SOCl₂** pack (2.5–3.6 V, sleep about 5 µA at 3.3 V); the LS host adds a solar panel and a rechargeable Li-ion cell. Press the ACT button for 1–3 s for an immediate sample and uplink, which also wakes the BLE 5.1 interface for 60 s; press and hold for more than 3 s to activate the device and start the OTAA join. On the LTC1 sampling module a single button press samples and uploads at once.

Configure over **BLE 5.1** in the Dragino app, or over a USB-to-TTL adapter on the UART console at **9600 baud**. Enter the six-digit `AT+PIN` from the box label, then `ATZ`. Five minutes of inactivity closes the console; some terminals need an explicit carriage return/line feed because their Send button does not add ENTER. Useful first reads are `AT+TDC=?` (default `1200000` ms, i.e. 20 minutes), `AT+MOD=?` (default 1, general acquisition), `AT+WMOD=?` (default 0, alarm off) and `AT+SYNCMOD=?` (default `1,0`).

#### Step 4 — Register the OTAA keys and join a LoRaWAN network

The host is **LoRaWAN 1.0.3 Class A, OTAA**. Copy the DevEUI and AppKey from the sticker into TTN v3, ChirpStack or another 1.0.3 server, add the decoder for the device's firmware version (v1.0 or v1.2 — see FAQ §6.7), then activate the host. After a successful join the green LED is solid for 5 s and the first uplink arrives. Request the FPort 5 device-status frame with the downlink `26 01`: it must show **Sensor Model `0x3D`**, the firmware version, the frequency-band code, sub-band and battery voltage. A decoder that does not recognise model `0x3D` will show no temperature even when the probe is healthy.

#### Step 5 — Read one FPort 2 frame and confirm the channel mapping

In the default general-acquisition mode the FPort 2 frame is **battery (2) | flags (1) | channel 1 temperature (2) | channel 2 temperature (2) | timestamp (4)**, each temperature a signed 16-bit integer in tenths of a degree Celsius. Decode a known temperature: `01 05` = 26.1 °C and `FF 3F` = −19.3 °C are the manual's own examples. On an LTC2 both channels should read; on an LTC1 channel 2 is always 0.0 °C. Compare both channels with a reference thermometer in the same bath before you mount anything.

#### Step 6 — Wire custom, two-wire or replacement probes exactly as the FAQ states

A factory DR- probe plugs into the LTC host's three-wire PT100 interface; the manual does not publish a wire-colour table for the standard cable, so use the supplied connector keying rather than swapping conductors. FAQ §6.2 describes a **custom probe** by cutting one end off the original probe, peeling back the wire core and connecting the new probe by polarity. FAQ §6.3 is the only explicit colour instruction: for a **two-wire** PT100, black to the positive terminal, red to the negative terminal, and short-circuit the red and white wires. The manual gives no accuracy penalty for the two-wire arrangement and no extension-length limit, so treat both as bench-approved modifications and re-run the ice-bath check afterwards.

#### Step 7 — Set the reporting interval, alarms and datalog

Leave the default 20-minute interval unless the duty cycle or battery budget demands otherwise; `AT+TDC=600000` sets 10 minutes. Enable alarms with `AT+WMOD=1`, set the check interval with `AT+CITEMP` (default 1 minute) and set four thresholds with `AT+ARTEMP=low1,high1,low2,high2` in °C — for example `AT+ARTEMP=10,100,10,101`, whose downlink is `A7 000A 0064 000A 0065`. Thresholds must sit inside the fitted probe's range. For datalogging, confirm `AT+SYNCMOD=1` (default) and set `AT+PNACKMD=1`, which lets the host store up to **3328** records and answer an FPort 3 poll. `AT+PDTA=259,260`, `AT+PLDTA=5` and `AT+CLRDTA` print, print the last entries and clear the flash from the console.

#### Step 8 — Install, then accept the reading in place

Fit the probe in its final mounting: insertion probes (DR-SI/LT/HT/UHT/FSA) into a thermowell or compression fitting of a depth Dragino confirms, with the cable and connector outside the hot or wet zone; the DR-FT flat head mechanically fixed to the surface with a thermally conductive attachment. Immerse the sensing end fully, wait for the reading to settle, then compare the host's FPort 2 value with a grab sample or independent meter. Record the probe code, host band, channel count, firmware and decoder version, the ice-bath raw value, the alarm thresholds and the first installed reading with the asset record.

### Power, battery budget and cable worked examples

The probe itself draws no supply: a PT100 is a resistor, and the LTC host's 24-bit ADC excites it. All of the power budget in this family belongs to the **host**. The LB host carries a non-rechargeable **8500 mAh Li-SOCl₂** cell rated 2.5–3.6 V with a sleep current of about 5 µA (at 3.3 V), a 125 mA transmit current at 20 dBm (82 mA at 14 dBm) and a 130 mA continuous / 2 A (1 s) boost ceiling; the LS host replaces the primary cell with a solar panel and a rechargeable Li-ion cell.

#### Worked example 1 — first-order battery life from the manual's own numbers

Take a 20-minute uplink interval: **72 uplinks per day**. If each Class A cycle (wake, sample, transmit, two short receive windows) costs an energy-equivalent of about 0.06 mAh at the 3.3 V rail, the daily drain is `72 × 0.06 = 4.3 mAh/day`. Against an 8500 mAh Li-SOCl₂ cell that is a ceiling of roughly `8500 / 4.3 ≈ 1975 days`, about five years, before self-discharge (<1 %/year), temperature and ageing. This is deliberately an order-of-magnitude calculation: the manual does not print a measured per-cycle mAh figure for the LTC host, so re-measure your own configuration. Shortening the interval to 5 minutes multiplies the transmit term by four and is the single largest lever on life.

#### Worked example 2 — LS solar recharge

The LS variant relies on its panel. A rule of thumb from Dragino's own solar-panel arithmetic for a comparable LS node is that the panel's usable charging power is the panel rating multiplied by its charging efficiency. If a panel feeds the battery through a charger at about 22 % overall efficiency, a 0.9 W panel delivers `0.9 × 0.22 = 0.198 W`; topping a 3.7 V, 3000 mAh cell (11.1 Wh) from empty then takes `11.1 / 0.198 ≈ 56 h` of direct midday sun. Treat the cell as a buffer that covers the night and a run of dull days, not as a primary battery. A dead-looking LS host with no LED response may simply have its cell in protection; FAQ §6.5 says to expose the solar panel to direct sunlight.

#### Worked example 3 — voltage drop on a long probe lead

The probe lead is the supplied 2 m or 3 m assembly. Extending a PT100 lead adds resistance in series with the sensor: a 3-wire probe cancels equal lead resistance in all three legs, but an unequal splice or a two-wire arrangement does not. With copper at roughly 0.0175 Ω·mm²/m and a 0.2 mm² conductor, one metre of a single leg is about 0.09 Ω; a 10 m two-wire extension therefore adds `2 × 10 × 0.09 ≈ 1.8 Ω`, which for a PT100 (about 0.385 Ω per °C near 0 °C) is roughly 4.7 °C of error. That is why the manual publishes no extension length, and why any extended or two-wire lead should be proved in an ice bath before use.

### Acceptance testing and performance baseline

A PT100 probe is accepted at the connector and then in the host's uplink. There is no join, activation or network-server step on the probe page; those belong to the LTC1/LTC2 host. Record the raw resistance and the reference value at every stage.

| Check              | How to verify                                                        | Pass criterion / record                                                          |
| ------------------ | -------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Probe connector    | Inspect the keyed connector, pins and cable gland with the power off | Fully seated, no bent pins, no water in the connector                            |
| Ice/water bath     | Read `Resistance_Channel1/2` and the temperature at 0 °C             | Resistance near 100 Ω and temperature near 0 °C within the probe tolerance       |
| Warm check         | Warm the stem by hand and watch the value                            | Resistance and temperature rise monotonically                                    |
| Disconnection test | Unplug the probe and read FPort 2                                    | Reports **−327.6** (probe not connected); **−983** means converter not connected |
| Channel mapping    | Compare LTC1 versus LTC2 frames                                      | LTC2 channels both read; LTC1 channel 2 is fixed 0.0 °C                          |
| Status frame       | Send downlink `26 01`, decode FPort 5                                | Sensor Model `0x3D`, correct band and firmware, battery voltage recorded         |
| Host uplink        | Read FPort 2 (real time) and, if enabled, FPort 3 (datalog poll)     | Temperature field decodes in tenths of °C; timestamp reasonable                  |
| Alarm thresholds   | Set `AT+ARTEMP` inside the probe range and force a crossing          | Alarm flag changes only with `AT+WMOD=1`; threshold inside range                 |
| Installation       | Inspect immersion, well contact, cable and connector protection      | Sensing end fully wetted; cable and connector outside the hot/wet zone           |

### Maintenance and inspection

A PT100 probe has no wear-out mechanism in the electronics sense, but its sheath, cable, connector and thermowell do. Inspect the stem for pitting or build-up, keep moisture out of the connector, and avoid bending the cable at the gland. Check the thermowell for a good thermal path (a dry well reads low and slow). Record the ice-point resistance and the installed reading at each inspection so a slow drift becomes visible; replace a probe whose reading no longer matches a reference after cleaning and re-seating.

| Interval                            | Task                                                                                                     |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- |
| At installation                     | Photograph the connector and wiring, record the probe code, host band, channel count and first raw frame |
| First week                          | Compare the reading with a reference thermometer in the same medium; watch for drift                     |
| Monthly                             | Inspect the probe stem, thermowell and cable for fouling, condensation or mechanical damage              |
| Quarterly (or per site risk)        | Re-check the ice-point resistance and the installed reading against a reference                          |
| After any re-wiring or probe change | Re-read one raw frame and repeat the disconnection test before returning the loop to service             |
| Annually                            | Review battery voltage from FPort 5, cable condition and spares holding                                  |

### Deployment scenarios

| Scenario                              | Probe and host choice                               | Why                                                                                                      |
| ------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Cold chain, vaccine fridge or freezer | DR-LT on LTC1 or LTC2                               | Rated −196 to 150 °C; the manual names low-temperature and vaccine transport as the intended environment |
| General HVAC, water or process pipe   | DR-SI on LTC1 (one point) or LTC2 (flow and return) | Standard IP68 insert probe, −60 to 200 °C, with the shortest 2 m lead                                    |
| Oven, flue or heat exchanger          | DR-HT (to 450 °C) or DR-UHT (to 600 °C)             | High-temperature insert probes; confirm the cable and connector limit separately                         |
| Food pasteurisation or cooking        | DR-FSA                                              | Long φ4 × 150 mm food-safety stem; note the silicone cable and handle limit of 200 °C                    |
| Flat surface, bearing or plate        | DR-FT                                               | Flat attached head, 3.6 × 7.5 × 20 mm, for surfaces that cannot be drilled for an insertion probe        |
| Two temperatures on one radio         | LTC2 with two identical or mixed probes             | Two independent 24-bit ADCs, one LoRaWAN join and one battery pack                                       |

### Troubleshooting

| Symptom                                 | Likely cause                                                         | Fix                                                                             |
| --------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Temperature reads −327.6 °C             | PT100 probe not connected                                            | Check the sealed connector seating, a cut lead and the custom/two-wire wiring   |
| Temperature reads −983                  | PT100 converter not connected                                        | Verify the probe is on the LTC host's PT100 port; check the internal connection |
| Channel 2 reads 0.0 °C on an LTC1       | LTC1 has only one ADC                                                | Expected — ignore channel 2 on an LTC1; use an LTC2 for a second channel        |
| Value is implausible but not a sentinel | Wrong probe type (two-wire on three-wire), bad splice, wrong scaling | Re-decode the raw two bytes; check wiring; re-run the ice-bath check            |
| Reading drifts slowly                   | Probe ageing, thermowell contact or moisture in the connector        | Clean and dry the connector; check the thermowell; re-check the ice point       |
| No uplink at all                        | Host in deep sleep, not joined, or battery flat                      | Press ACT 1–3 s for an uplink; confirm OTAA keys; check FPort 5 battery voltage |
| LS host gives no LED response           | Rechargeable cell in protection                                      | Expose the solar panel to direct sunlight (FAQ §6.5)                            |
| Alarm never changes                     | `AT+WMOD=0` (default) or threshold outside range                     | Set `AT+WMOD=1`; set `AT+ARTEMP` inside the probe's range                       |

### References and validation

This page was written from the Dragino Documentation Center article for LTC1/LTC2-LB/LS (PT100 Converter) at the URL below (the Documentation Center at docs.dragino.com, whose pages are also served from wiki.dragino.com), including its probe-variant (§1.10), payload, datalog, AT-command and FAQ sections, together with the LTC1/LTC2 transmitter guide on this wiki where the host payload is described. It was cross-checked against the 18 December 2026 Dragino retailer comparison workbook. No probe in this family was powered, wired or field-tested for this page; all values are quoted from the reviewed manuals and all calculations are labelled worked examples.

https://docs.dragino.com/docs/LoRaWAN-End-Node/Temperature-and-Humidity-Sensors/ltc1-ltc2-lb-ls

* **The order information contradicts the variant table.** §1.10 includes **DR-UHT** in the probe list, but §7's “Probe Options” line lists only DR-SI, DR-LT, DR-HT, DR-FSA and DR-FT. The 18 December 2026 workbook has one DR-UHT retailer row with no SKU, so confirm the order code in writing.
* **“Bundle” language versus “sensor not included.”** Each §1.10 row describes an LTC1/LTC2 “with 1 × probe,” while §7 says the transmitter part number excludes the temperature sensor. The workbook prices probes separately; treat the probe as a separate order line unless a seller contract says otherwise.
* **The ±0.6 °C claim is applied uniformly to extreme ranges.** The same Class A ±0.6 °C statement appears for probes spanning −196 to 150 °C and −40 to 600 °C, with no tolerance curve, drift rate, calibration certificate or uncertainty statement. It is a vendor claim, not a verified laboratory result.
* **The disconnected-converter value is not explained.** The page prints **−983** for “PT100 converter not connected” beside temperatures decoded as signed tenths of a degree. Confirm whether the decoder emits −983 or −98.3 °C and mask the sentinel either way.
* **DR-FSA's handle/cable limit is below its probe range.** The probe is rated to 260 °C, but the silicone cable and handle are stated as resistant only to 200 °C. A 200–260 °C application needs a different installation or a written exception.
* **Packing and mechanical data are incomplete.** §8 leaves every size and weight blank, there is no probe-only packing list, and FAQ §6.6's Flat Type fixing heading has no visible instructions. Ask support for the current drawing and fixing method before designing a mount.
* **The alarm-bit table is ambiguous.** The FPort 2 flag description contains overlapping names and no complete, unambiguous bit map for all four temperature-alarm flags. Validate the bit positions with Dragino before using an alarm flag as a safety interlock.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [LTC1/LTC2 transmitter guide](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino TC01 thermocouple](dragino-tc01-lb-lb-thermocouple-converter.md) · [WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [SE0X soil logger](dragino-se02-lb-se0x-lb-soil-moisture-ec-sensor.md) · [WQS-LB/LS water-quality logger](dragino-wqs-lb-water-quality-transmitter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
