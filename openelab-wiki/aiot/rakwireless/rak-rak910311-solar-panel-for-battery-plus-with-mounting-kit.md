---
keywords:
  - RAK910311
  - RAKwireless 910311
  - RAK solar panel kit 2024
  - 80 W solar panel
  - S-80 W
  - RAK9155 Battery Plus solar panel
  - off-grid LoRaWAN gateway
  - RAK solar panel installation
  - solar energy calculation
  - solar panel datasheet
description: >-
  RAKwireless 910311 80 W Solar Panel Kit for Battery Plus (2024): S-80W
  datasheet, bracket assembly, PV wiring, winter sizing, energy calculations and
  field troubleshooting.
---

# RAKwireless 910311 80 W Solar Panel Kit for Battery Plus with Mounting Kit

The **RAKwireless Solar Panel Kit for Battery Plus (2024)**, manufacturer order code **910311** (often listed as RAK910311), is an 80 W monocrystalline photovoltaic panel with mounting hardware for the RAK9155 Battery Plus solar-powered gateway system. It generates DC energy to charge Battery Plus, which supplies compatible WisGate gateways overnight and through periods without sunlight. It is not a complete battery system by itself.

| Identity                    | Verified value                                                                                                                                                                                                                                                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Manufacturer                | RAKwireless                                                                                                                                                                                                                                                                                                                              |
| Original kit SKU            | 910311                                                                                                                                                                                                                                                                                                                                   |
| Panel model                 | S-80 W                                                                                                                                                                                                                                                                                                                                   |
| Official 2024 documentation | [Overview](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/overview/) · [Installation](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/installation-guide/) · [Datasheet](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/datasheet/) |
| Manufacturer product        | [Solar Panel Kit for Battery Plus](https://store.rakwireless.com/products/solar-panel-kit-off-grid-gateway-power)                                                                                                                                                                                                                        |
| OpenELAB                    | [Battery Plus / battery-and-panel bundle](https://openelab.io/products/rakwireless-battery-plus-solar-battery) (separate variant/SKU; standalone 910311 not located in current catalog)                                                                                                                                                  |
| Required energy storage     | [RAK9155 Battery Plus engineering guide](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md), purchased separately unless bundled                                                                                                                                                                                                |

{% hint style="info" %}
This page covers the documented 2024 80 W kit. The current manufacturer store combines 80 W and newer 130 W panel options into one listing, still displaying code 910311. Confirm your selected wattage, panel label, actual dimensions and mounting kit before ordering or installing. The original 80 W kit is not interchangeable with the 40 W Battery Prime accessory or the tiny WisBlock solar panel.
{% endhint %}

![80 W Solar Panel Kit for Battery Plus (2024)](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/datasheet/solar-panel-kit-for-battery-plus-datasheet-new.png)

_80 W Solar Panel Kit for Battery Plus (2024). Source: RAKwireless official documentation._

## 1. System architecture and application compatibility

A remote gateway needs energy both during the day and at night. The solar kit supplies DC power to Battery Plus's integrated solar charge-management system; the battery stores surplus energy and supplies a compatible gateway through its documented power/data cable. Battery Plus also supports condition monitoring through compatible WisGateOS and WisDM. There is no independent USB/AC output, firmware, inverter, battery or charge controller within the solar panel kit itself.

```
Solar radiation
     |
S-80 W PV panel -- matched 2-pin PV cable --> Battery Plus PV Input 1
                                               [MPPT / BMS / LiFePO4]
Optional second S-80 W --> PV Input 2         [50 Ah, 640 Wh nominal]
                                                       |
                                      Matched 4-pin Output + RS485
                                                       |
                                      Compatible WisGate gateway
                                         |                  |
                                  LoRaWAN coverage    Battery monitoring
```

Primary reference: [Battery Plus RAK9155 datasheet](https://docs.rakwireless.com/product-categories/accessories/rak9155/datasheet/) and [Battery Plus quickstart](https://docs.rakwireless.com/product-categories/accessories/rak9155/quickstart/).

The original 2024 kit documentation names compatible WisGate Edge Pro and Edge Prime versions. The current store additionally mentions WisGate Connect Outdoor RAK7393, WisGate Soho Pro RAK7267 and WisGate Edge Ultra RAK7285, paired with Battery Plus. Gateway support depends on hardware and power/connector revisions: verify the exact gateway variant, Battery Plus support and cable before purchase. A gateway without the matched interface cannot be assumed compatible solely because it is a WisGate product.

Typical engineering deployments include agricultural gateway coverage, water infrastructure, environmental stations, rural industrial sites and locations where grid power is unavailable. Service availability depends on site irradiance, battery state of health, temperature, actual gateway/accessory draw and correct design. The manufacturer markets an expected panel lifetime of more than 25 years and a battery-backed system runtime of more than five days without sun; neither is a guaranteed system runtime or a warranty period for every installation.

## 2. Technical specifications (80 W, 2024)

### Electrical parameters

| Parameter                       | Official S-80 W value                                                     |
| ------------------------------- | ------------------------------------------------------------------------- |
| Rated maximum power Pm          | 80 W ±5%                                                                  |
| Open-circuit voltage Voc        | 24.4 V                                                                    |
| Voltage at max power Vmp        | 20.5 V                                                                    |
| Current at max power Imp        | 3.90 A                                                                    |
| Short-circuit current Isc       | 4.21 A                                                                    |
| Standard test conditions (STC)  | 1000 W/m² irradiance, 25 °C cell temperature, AM1.5 spectral distribution |
| Current temperature coefficient | +0.08%/°C                                                                 |
| Voltage temperature coefficient | −0.37%/°C                                                                 |
| Power temperature coefficient   | −0.43%/°C                                                                 |

The product datasheet defines peak values at laboratory STC, not at arbitrary outdoor temperature or sunlight. Voc is measured without a load and is higher than Vmp; Isc is the short-circuit test value, not the normal working current. Do not test by intentionally shorting the panel. The maximum-power nominal electrical relationship is 20.5 V × 3.90 A ≈ 79.95 W, consistent with 80 W rating.

### Mechanical and material construction

| Parameter                               | Specification                     |
| --------------------------------------- | --------------------------------- |
| Dimensions (length × width × thickness) | 795 × 580 × 30 mm                 |
| Cell type                               | Monocrystalline silicon           |
| Number of cells                         | 36                                |
| Front cover                             | 3.2 mm low-iron tempered glass    |
| Encapsulation                           | EVA (ethylene vinyl acetate)      |
| Frame                                   | Black anodized aluminum alloy     |
| Junction box protection degree          | IP67                              |
| Mounting method                         | Two-part bracket, pole attachment |
| Supported pole diameter (panel bracket) | 50–100 mm                         |

![Dimensioned S-80 W panel drawing for mechanical integration](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/datasheet/2-solar-panel-dimensions-new.png)

_Dimensioned S-80 W panel drawing for mechanical integration. Source: RAKwireless official documentation._

The projected panel area is approximately 0.461 m² (0.795 × 0.580). Use the dimension drawing for mounting holes/clearance, and measure the actual delivered revision. The IP67 specification applies to the junction box; it does not mean that an incorrectly mated connector, cut cable, battery or whole installation can be immersed. No panel weight is published in this datasheet; do not make structural calculations that assume a weight. Obtain the current manufacturer drawing/weight for the exact revision.

### Environmental ratings

| Parameter                                       | Value                           |
| ----------------------------------------------- | ------------------------------- |
| Front maximum static load (examples: snow/wind) | 2400 Pa                         |
| Back maximum static load (wind)                 | 2400 Pa                         |
| Hail test                                       | 25 mm diameter, 23 m/s velocity |
| Operating temperature                           | −40 to +85 °C                   |

These ratings describe the module under specified test conditions, not wind certification for the pole, brackets, fixings, installation height or supporting structure. For example, 2400 Pa multiplied by 0.461 m² is approximately 1.11 kN perpendicular force, only a mathematical pressure-area illustration. It is not a permitted pole design load, safety factor, torque or wind-speed rating. A qualified installer must design the complete mount for wind, gust, snow, ice, corrosion and local regulations.

## 3. Kit contents and installation planning

![2024 kit package illustration showing panel, brackets and three screw sets](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/1-package-inclusion-new.png)

_2024 kit package illustration showing panel, brackets and three screw sets. Source: RAKwireless official documentation._

| Part in manufacturer installation guide | Quantity/detail                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| Solar panel with charging cable         | 1                                                                               |
| Bracket-1                               | 1 panel/H-shaped bracket                                                        |
| Bracket-2                               | 1 two-half pole bracket                                                         |
| Screw set 1                             | Four M6 × 35 screws, corresponding spring washers, flat washers and M6 cap nuts |
| Screw set 2                             | Four M8 × 40 screws with M8 spring washers, flat washers and cap nuts           |
| Screw set 3                             | Four M8 × 90 screws with M8 spring washers, flat washers and nuts               |

Not included in the standalone kit: RAK9155 Battery Plus, gateway, supporting pole/foundation, site-specific grounding/surge hardware or other engineered site materials. The sales listing describes the H-shaped installation bracket and pole bracket assembly. Check physical package against official illustrated BOM before starting; do not replace incompatible fasteners just because they fit a hole.

Tools: suitable hand tools for supplied hardware, insulated meter rated for DC measurement, dust-free soft module-safe cleaning equipment, safe lifting/access gear and approved PPE as required by site. For rooftop/height work or outdoor electrical installation, use qualified professionals. Follow actual site safety requirements and isolation procedures; do not install in significant wind or electrical storms. PV generates voltage in daylight even with the battery switch off.

## 4. Site survey: orientation, tilt and mounting envelope

### Orientation and tilt

The official installation guide recommends aiming toward true south in the Northern Hemisphere and true north in the Southern Hemisphere. Use geographic rather than uncorrected magnetic direction; account for local magnetic declination if locating direction with a compass. A reasonable initial annual-energy tilt is the absolute site latitude, measured from horizontal. Near the equator this is relatively flat; higher latitudes generally require steeper equator-facing tilt.

Example: at northern latitude 50°, an initial year-round tilt of 50° from horizontal, facing geographic south, is reasonable. At southern latitude 35°, start around 35° toward geographic north. These are planning heuristics, not site-specific optimization; terrain, horizon, cloud conditions, shading, snow, mounting constraints and winter reliability all matter.

For sites with cold winters, the [RAK Winter Operation Guide](https://downloads.rakwireless.com/Accessories/RAK9155/RAK%20Winter%20Operational%20Guidance%20for%20Battery%20and%20Solar%20Systems.pdf) recommends adding approximately 5–10° above local latitude to improve winter harvesting, with an approximately +10° tilt adjustment in snowy locations to help snow slide. Follow constraints of the supplied bracket and structural engineer; the documentation does not publish a continuous supported tilt interval or exact torque. Optimize for the worst-season load, not simply best annual yield.

### Solar access survey

1. Identify a location exposed to sun for the needed daily hours, including the winter sun path and seasonal vegetation. A small shadow can disproportionately affect series-connected PV cells.
2. Consider future growth of trees and nearby structures, panel tilt, nearby buildings, clearance from gateway antennas and technician access.
3. Record horizon, geographic azimuth, tilt, local winter irradiance/peak-sun-hours and measured gateway average/peak power.
4. Check pole diameter, foundation, bracket clearance, wind/snow loading and grounding path. The panel bracket supports 50–100 mm; Battery Plus has a different standard mounting range of 50–75 mm. If both share a pole, check both before ordering and obtain approved larger mounting hardware if required.
5. Choose cable route that avoids abrasion, sharp bends, pinch points and water accumulation. Prevent cable weight pulling on the connector; add suitable UV-resistant support where specified.
6. Ensure accessible maintenance positions and safe lifting plan. Do not obstruct pedestrian or vehicle paths.

## 5. Install the 80 W solar kit on its pole

{% hint style="warning" %}
PV panels can generate voltage whenever light strikes them. Keep the panel disconnected from Battery Plus while mounting, protect connectors from contamination, and use the manufacturer's safe connection/shutdown sequence. Do not open the junction box or modify wiring. Use a qualified technician, stable support and safe fall protection where required.
{% endhint %}

### Step 1 — Attach Bracket-1 to the panel

Place panel on suitable protected nonabrasive support, taking care not to load or damage its glass. Identify Bracket-1 and its matching holes on the rear frame. Use screw set 1 (M6 × 35, spring washer, flat washer, cap nut) to fit it in the arrangement of the official illustration. Before tightening, verify the bracket faces the intended pole side. Do not drill new holes into the panel or cover cables/junction box.

### Step 2 — Fit one half of Bracket-2

Attach the first half of Bracket-2 to Bracket-1 with screw set 2 (M8 × 40 sets). Orient it for the needed tilt as shown by the actual bracket drawing and keep the hardware sufficiently accessible for mounting.

![Step 1 and 2: fit the first bracket to the panel and fit half of the pole bracket](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/3-fixing-the-long-angle-steel-pieces-new.png)

_Step 1 and 2: fit the first bracket to the panel and fit half of the pole bracket. Source: RAKwireless official documentation._

### Step 3 — Secure the assembly to the pole

With the assembly securely supported by an appropriate lifting method, bring the two halves of Bracket-2 around the pole. Connect and secure them using screw set 3 (M8 × 90 sets). Verify the pole is within 50–100 mm range and the bracket sits securely with consistent contact. The manufacturer mentions rubber padding as an option for smaller poles; use only approved, mechanically secured padding where the installer confirms load capacity. The kit does not include brackets for larger poles. Do not improvise an unsafe structural attachment.

![Step 3: join the two halves of the pole bracket around the support](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/4-fixing-the-bracket-new.png)

_Step 3: join the two halves of the pole bracket around the support. Source: RAKwireless official documentation._

### Step 4 — Inspect final arrangement

Check the intended orientation, stable panel tilt, correct bolt/washer/nut sequence, full bracket engagement, panel frame and clearance. Apply torque approved for the confirmed hardware; the official public guide does not specify values. Do not invent torque settings. Plan cable supports, strain relief and weather-resistant connector engagement, with all cables isolated until ready for connection.

![Completed 80 W solar panel pole installation](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/5-installing-the-panel-on-the-pole-new.png)

_Completed 80 W solar panel pole installation. Source: RAKwireless official documentation._

Confirm the final appearance matches the manufacturer's bracket arrangement, while adapting only site-specific approved details. Record all fasteners, pole/structure inspection and photographs before mounting the battery/gateway.

## 6. Connect Battery Plus and commission the PV system

The RAK9155 Battery Plus contains a 50 Ah, 12.8 V nominal LiFePO4 battery (640 Wh rated energy), solar charge controller and heating/monitoring system. Its documented battery operating voltage is 10–14.6 V, standard charge/discharge current 8 A, maximum continuous current 10 A. Do not confuse these _battery-side_ limits with panel PV open-circuit or current ratings. The quickstart specifies maximum battery charge/discharge power of 128 W and heater power 60 W. The PV port contact rating is 10 A; it does not independently establish permissible MPPT input power.

![Battery Plus rear connector view: PV Input 1, PV Input 2, Output, switch and grounding](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/05.png)

_Battery Plus rear connector view: PV Input 1, PV Input 2, Output, switch and grounding. Source: RAKwireless official documentation._

### Battery Plus connector definitions

| Connector    | Function / pin                                                 |
| ------------ | -------------------------------------------------------------- |
| PV Input 1   | Two-pin, primary panel; pin 1 PV+, pin 2 PV−                   |
| PV Input 2   | Two-pin, optional second supported panel; pin 1 PV+, pin 2 PV− |
| Output       | Four-pin: pin 1 P+, pin 2 P−, pin 3 RS485 A, pin 4 RS485 B     |
| Power switch | Enables/disables Battery Plus system per quickstart            |
| Valve        | Safety/pressure management; do not block or alter              |
| GND          | M4 grounding point                                             |

Datasheet socket model for PV: LP-16-J02SX-02-101 and plug LP-16-J02PE-02-001; for load: LP-16-J04SX-02-101 and plug LP-16-C04PE-02-001. The quickstart lists LP-16-C02PE-02-001 and LP-16-C04PE-02-001 for the associated interfaces. Verify plug/socket orientation, mating part, contact polarity and the actual supplied cable revision rather than ordering a connector from name alone. The manufacturer specifies IP67 and 10 A contact rating on the connectors.

### First-time battery setup and connection

1. Confirm the Battery Plus condition and state of charge. Batteries shipped by air may arrive at no more than 30% charge; prepare using the approved Service Power Adapter and manufacturer instructions before installing, rather than depending on weather on deployment day.
2. Ensure the panel is mechanically secured, cable unobstructed and PV safely isolated for the installation. Battery Plus power switch must be off before cable handling; follow the official safety section. Verify the actual PV cable pin definitions and polarity against the Battery Plus drawing. Do not use a generic MC4 adapter without an approved electrical/mechanical design.
3. Fit the Battery Plus mounting bracket at the location and keep the battery supported. Its quickstart uses three hose clamps, two M6 rear screws left with about 3 mm gap, and then fully secured screws after hanging; check separate battery installation guide.
4. Connect the matched four-pin gateway load cable to Output. Connect the matched two-pin primary panel cable to PV Input 1. If using a supported dual arrangement, connect a second matching 80 W panel to PV Input 2 only per manufacturer's instructions. The guide recommends connecting the cables before hanging the battery because access becomes difficult when mounted.

![Battery Plus cable installation before secured mounting](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/08.png)

_Battery Plus cable installation before secured mounting. Source: RAKwireless official documentation._

5. Ensure appropriate site grounding. Battery Plus has a marked ground point; grounding cable is not supplied. Have a qualified technician select grounding conductor, surge protection and bonding according to applicable site requirements. The PV and gateway mounting structures may also require bonding per system design.

![Battery Plus ground connection illustration](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/10.png)

_Battery Plus ground connection illustration. Source: RAKwireless official documentation._

6. Follow the Battery Plus power-on procedure: press the switch; green LED should blink. It can already blink when daylight supplies PV energy before the load output has been enabled — still turn on the switch as prescribed. If neither load nor PV is present, manufacturer says LED may go off after two minutes.
7. Verify the compatible gateway boots and its battery status/charging information appears in WisGateOS local UI or WisDM where supported. Check state of charge, charge current and load behaviour over a daylight and night cycle. A momentary LED blink does not verify positive daily energy balance.

### Safe shutdown/maintenance sequence

Follow Battery Plus quickstart: press the switch to turn off the system, verify state, then remove PV INPUT cables first, followed by the OUTPUT cable. An illuminated PV panel remains a source even after switching off the battery; use the required safe PV isolation procedure and protect the disconnected contacts. Do not hot-unplug DC under load, touch exposed conductors or service the battery enclosure. Longer storage must follow the RAK9155 manufacturer guidance (temperature, SOC and recharge schedule); consult the [full Battery Plus wiki](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md).

## 7. Choosing 80 W, two 80 W panels, or 130 W

The RAKwireless 130 W accessory is documented separately; the updated store groups it with the 80 W product.

| Parameter              | S-80 W (2024; SKU 910311 original)                | S-130 W-20.5 V (newer)                                    |
| ---------------------- | ------------------------------------------------- | --------------------------------------------------------- |
| Rated power            | 80 W ±5%                                          | 130 W ±5%                                                 |
| Voc                    | 24.4 V                                            | 24.4 V                                                    |
| Vmp                    | 20.5 V                                            | 20.5 V                                                    |
| Imp                    | 3.90 A                                            | 6.34 A                                                    |
| Isc                    | 4.21 A                                            | 6.85 A                                                    |
| Dimensions             | 795 × 580 × 30 mm                                 | 1160 × 580 × 30 mm                                        |
| Junction box rating    | IP67                                              | At least IP65 per separate datasheet                      |
| Cell type/#            | Monocrystalline silicon, 36                       | Monocrystalline silicon, 36                               |
| Operating temperature  | −40 to +85 °C                                     | −40 to +85 °C                                             |
| Static load front/back | 2400 Pa                                           | 2400 Pa                                                   |
| Hail test              | 25 mm at 23 m/s                                   | 25 mm at 23 m/s                                           |
| Use case               | Space-efficient baseline, adequate solar exposure | Higher single-panel capacity, constrained to one PV input |

![Separate 130 W panel variant reference, not the 80 W kit](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-2025/datasheet/overview.png)

_Separate 130 W panel variant reference, not the 80 W kit. Source: RAKwireless official documentation._

Source: [130 W panel overview](https://docs.rakwireless.com/product-categories/accessories/solar-panel-130w/overview/) and [130 W panel datasheet](https://docs.rakwireless.com/product-categories/accessories/solar-panel-130w/datasheet/).

{% hint style="warning" %}
For RAK9155 dual input, the manufacturer store recommends two 80 W panels. Mixed 80 W + 130 W or two 130 W panels can exceed controller input power in strong sunlight and trigger protection, per the 130 W datasheet. Do not use those combinations, series wiring, unapproved combiners or other larger modules without written manufacturer engineering approval for the actual revision and environmental conditions. The winter deployment PDF refers to an alternative 120 W single panel; do not interpret this as blanket approval for any 120 W module. Verify electrical compatibility and cold Voc, current and MPPT limits with RAKwireless.
{% endhint %}

The 80 W panel's 2024 drawing and bracket instructions are not a dimensioned mechanical approval of the larger version. Check the specific shipping kit and mount. If the device frequently runs short on winter power, consider reduced gateway/accessory consumption, less shading, altered tilt or the manufacturer-supported larger configuration.

## 8. Calculate expected energy and autonomy before deployment

### Peak-sun-hours method

Use site-specific worst-month solar data (not daylight hours). Estimate daily energy captured as panel STC watts × peak-sun-hours × net system factor. The factor accounts for imperfect orientation/temperature, wiring, charger performance and other losses; it must be measured or conservatively modeled. Also account for load-side power losses and heating energy. Actual battery charging may be clipped at the charger's power limit or reduced by battery SOC/temperature.

Example assumptions purely for planning: 0.70 net factor, no heater, measured gateway load averaging 5 W at the battery output. Daily load = 5 × 24 = 120 Wh/day.

| Daily equivalent peak sun | 80 W panel energy at 0.70 factor | Net versus 120 Wh load |
| ------------------------- | -------------------------------- | ---------------------- |
| 1 h                       | 56 Wh                            | −64 Wh                 |
| 2 h                       | 112 Wh                           | −8 Wh                  |
| 3 h                       | 168 Wh                           | +48 Wh                 |
| 4 h                       | 224 Wh                           | +104 Wh                |

Minimum break-even sun hours at these assumed losses: 120/(80 × 0.70) ≈ 2.14 h/day. A merely balanced daily average is not sufficient for prolonged weather: additional surplus is needed to recover depleted storage. For the same example at 3 h/day, recovery of a 300 Wh deficit ideally takes 300/48 ≈ 6.25 days. These are not performance guarantees or actual measured RAK9155 values.

### Compare a larger approved single panel

At 2 equivalent sun hours, a 130 W panel at 0.70 factor yields an estimated 182 Wh, an illustrative 62 Wh daily surplus over the 5 W load. A two-80 W system would start from nominal 160 W total STC, but input and charge power may be clipped by the MPPT; do not assume two panels always deliver twice the useful charging energy. Compare the complete battery system as well as pole size and shading.

### Days of no sun

Battery Plus energy is nominally 12.8 V × 50 Ah = 640 Wh. Assume a conservative 80% usable energy allowance for reserve, degradation and system losses: 512 Wh. At a 5 W continuous measured battery-side load that gives about 102.4 h (4.27 days), before other effects. If 4 W, about 128 h (5.33 days); if 8 W, about 64 h (2.67 days). Actual available energy varies with load, temperature, battery aging, protection and chosen SOC threshold. Manufacturer's >5-day claim cannot be generalized to every gateway configuration.

### Temperature effects

The panel voltage coefficient is −0.37% per °C. For illustration, at −10 °C _cell_ temperature (35 °C below STC), Voc estimate = 24.4 × (1 + 0.0037 × 35) ≈ 27.56 V. At −40 °C cell temperature, estimate ≈ 30.27 V. At +60 °C cell temperature, estimated STC-adjusted maximum power = 80 × (1 − 0.0043 × 35) ≈ 68.0 W at the same irradiance. This simplified linear estimate excludes manufacturing tolerance and actual irradiance; confirm worst-case Voc and the controller's PV input limit for the exact hardware with manufacturer before design freeze. Do not connect a cold panel or alternative module if input compatibility is uncertain. Panel temperature can differ substantially from ambient temperature.

## 9. Cold-weather operation and winter improvements

The solar panel itself is rated −40 to +85 °C, but the Battery Plus cells have a different operating envelope: 0 to +45 °C charging and −20 to +65 °C discharging (cell temperature, with narrower possible ambient limits). Its integrated heater enables managed operation in cold surroundings; do not bypass the battery temperature protection.

The [manufacturer Winter Operation Guide](https://downloads.rakwireless.com/Accessories/RAK9155/RAK%20Winter%20Operational%20Guidance%20for%20Battery%20and%20Solar%20Systems.pdf) explains that the heating film takes energy **directly from the solar panel**, rather than from battery storage, which can substantially reduce the available charging energy on cold days. A weak morning PV supply may be insufficient to heat cells to the appropriate charging temperature while sustaining net daily energy balance.

* Increase winter tilt within verified mounting limits, remove shading and safely remove snow/dust using the correct nonabrasive procedure.
* Monitor SOC, charge current and battery temperature. The winter PDF recommends monitoring falling SOC below 50%, low/decreasing charge current and battery temperature near lower operation threshold.
* Record daily SOC minima, maximum/average charge current and load hours. If SOC declines across successive days, intervene early: use an approved compatible supplemental source, the manufacturer service adapter for charging, or remove/store the battery per safe manufacturer handling guidance.
* Before winter, check bracket condition, wiring, seals and telemetry. If required, obtain manufacturer-supported calibrated firmware/temperature curve for the deployment; do not bypass thermal limits or substitute firmware.
* Shield the Battery Plus from direct sun when ambient could reach 55 °C or higher, as its quickstart recommends. Maintain cooling/ventilation and avoid obstructing the panel or grounding paths.

## 10. Monitoring, configuration and acceptance test

The photovoltaic panel requires no programming, driver, network server or firmware. Monitoring is provided by the Battery Plus/gateway system, not by the panel. Use your supported gateway's documented WisGateOS Web UI / remote WisDM Battery Plus status interface. Verify actual availability in the current firmware; follow [RAK9155's guide](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) for battery-specific configuration. Do not flash RAK9155 or gateway firmware merely to configure a passive solar panel.

| Stage                   | Test                                                                                                      | Evidence                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Incoming kit            | Match S-80 W label, 795×580×30 drawing, components and screw sets                                         | Label and package photos                       |
| Site design             | Winter solar access, load budget, pole strength/diameter, safety/grounding                                | Site plan and energy estimate                  |
| Mechanical installation | Correct bracket sequence, all fasteners, tilt/azimuth, strain relief                                      | Mount inspection/photos                        |
| PV compatibility        | Qualified technician verifies polarity and no visible damage; compare voltage under documented conditions | Actual PV readings and battery revision        |
| Battery and load        | Connect correct primary PV1 and Output following quickstart; correct switch state                         | Gateway operating and telemetry                |
| Charging                | Observe meaningful PV/charge status in sunlight; distinguish low SOC/cold protection                      | Time-stamped readings                          |
| Overnight               | Verify gateway uptime, observed SOC drop and battery temperature                                          | Overnight log                                  |
| Worst weather           | Evaluate actual energy recovery with low irradiation and temperature                                      | Week-long trend or modeled/winter verification |
| Remote monitoring       | Verify compatible WisGateOS/WisDM status, safe alerts and service plan                                    | Alert/telemetry test record                    |

## 11. Troubleshooting

| Symptom                                         | Likely approaches                                                                                                                                                                                                |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No charge during daylight                       | Verify support for exact panel and battery revision, safe cable connection and correct PV Input 1, polarity and daylight; inspect shading, cable damage and battery SOC/temperature or charger protection status |
| Green LED blinking, gateway off                 | PV can wake indicator before output is enabled. Follow Battery Plus switch-on procedure and check correct Output cable/gateway compatibility                                                                     |
| Normal PV voltage but low power                 | Voc is not load power. Inspect shade, dirt, snow, weather, cell temperature, input connector and charger state; have qualified technician measure under proper load                                              |
| Low morning winter charging                     | Heater uses available PV energy; inspect battery temperature, current and SOC trends; optimize winter tilt and approved panel capacity                                                                           |
| Persistent SOC decline despite some sunlight    | Daily harvest is below load plus losses/heating; measure energy across the full day, check irradiance, consumption and reserve                                                                                   |
| System stops when larger second panel connected | Possible MPPT protection from excessive input. Safely shut down following official sequence, return to approved panel combination and consult manufacturer                                                       |
| Battery full but charge current low             | Normal charge management may reduce current when approaching full SOC; check status rather than forcing charge                                                                                                   |
| Panel damaged or glass cracked                  | Do not energize or repair; isolate safely and obtain manufacturer-approved replacement                                                                                                                           |
| Loose pole mount or rattling                    | Take site out of service safely, inspect mount, pole and hardware with qualified installer; replace defective parts                                                                                              |
| Moisture in connector                           | Isolate safely; inspect mating seals, cable strain/drip path and damage. Do not open battery or panel junction box                                                                                               |
| Gateway drops at night                          | Examine battery SOC, true load, output connection and temperature. Confirm enough usable Wh; do not assume 5-day autonomy                                                                                        |
| No monitoring data but gateway works            | Verify compatible gateway firmware, cable RS485 pins and Battery Plus support; distinguish monitoring link failure from actual lack of charging                                                                  |

## 12. Maintenance plan and field documentation

Inspect at commissioning and at intervals based on local weather, remoteness and site risk. After severe weather, check visible glass and mounting without unsafe access. Ensure clean panel surface, no new shading, no corrosion, stable bracket, sound cable supports and dry undamaged mating connectors. Clean according to the manufacturer's approved methods; avoid pressure washing, abrasive tools, walking on the panel or scraping ice. Record trends in delivered energy, daily minimum SOC, battery and gateway temperature, service alerts and actual uptime. Unusual heat, odor, swelling, smoke or battery damage requires immediate safe isolation by a qualified technician and manufacturer assistance, not repeated power-cycling.

## 13. Manufacturer drawings, downloads and reference map

| Resource                                                                                                                                                                                                                                    | What it provides                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [80 W Solar Panel Kit (2024) overview](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/overview/)                                                                                                          | Product description, rated features                           |
| [2024 installation guide](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/installation-guide/)                                                                                                             | Package parts, orientation, all mechanical installation steps |
| [S-80W official datasheet](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/datasheet/)                                                                                                                     | Materials, electrical and environmental specs                 |
| [Direct 80 W panel dimension drawing](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/datasheet/2-solar-panel-dimensions-new.png)                                                                      | Manufacturer drawing                                          |
| [Direct package / mounting parts illustration](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/1-package-inclusion-new.png)                                                         | BOM verification                                              |
| [Direct bracket assembly illustration](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/3-fixing-the-long-angle-steel-pieces-new.png)                                                | Assembly                                                      |
| [Direct pole mount illustration](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/4-fixing-the-bracket-new.png)                                                                      | Pole fixation                                                 |
| [Direct completed installation illustration](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/5-installing-the-panel-on-the-pole-new.png)                                            | Final configuration                                           |
| [RAK9155 Battery Plus datasheet](https://docs.rakwireless.com/product-categories/accessories/rak9155/datasheet/)                                                                                                                            | Battery specs and PV connector mapping                        |
| [RAK9155 Battery Plus quickstart](https://docs.rakwireless.com/product-categories/accessories/rak9155/quickstart/)                                                                                                                          | Safety, connections, power-on/off                             |
| [RAK Winter Operation Guide (PDF)](https://downloads.rakwireless.com/Accessories/RAK9155/RAK%20Winter%20Operational%20Guidance%20for%20Battery%20and%20Solar%20Systems.pdf)                                                                 | Cold-weather deployment and monitoring                        |
| [130 W solar panel datasheet](https://docs.rakwireless.com/product-categories/accessories/solar-panel-130w/datasheet/)                                                                                                                      | Separate larger-panel specs and dual-input warning            |
| [Manufacturer Battery Plus change notification (PDF)](https://downloads.rakwireless.com/PCN/Accessories/RAK9155%20Battery%20Plus/Product%20Change%20Notification-PCN20240722901_Battery%20Plus%20RAK9155%20Color%20Update-202408131724.pdf) | July 2024 appearance update; track delivered battery revision |
| [Manufacturer product listing](https://store.rakwireless.com/products/solar-panel-kit-off-grid-gateway-power)                                                                                                                               | Ordering options and package                                  |

The documentation offers a document-selection export control for offline copies. The dimension drawing and installation illustrations are embedded above and directly linked. Standalone panel firmware and SDKs do not exist for this passive accessory; the manufacturer does not expose a separate STEP file or fixed 80 W datasheet PDF on the three reviewed chapters.

## 14. Frequently asked questions

**What is RAK910311?** Manufacturer code 910311 originally identifies the RAKwireless 80 W Solar Panel Kit for Battery Plus with mounting hardware. The latest product listing groups additional panel sizes; verify variant.

**Is the Battery Plus battery included?** Not with the standalone solar kit. Purchase the compatible RAK9155 separately or as a deliberate bundle.

**Can this panel directly power a LoRaWAN gateway?** The documented system connects it through Battery Plus; do not connect raw PV to gateway power inputs.

**What is the correct solar input?** On compatible RAK9155, use PV Input 1 for a single supported panel; optional second 80 W panel goes to PV Input 2.

**Does it produce 80 W all day?** No. 80 W is its rated STC peak. Clouds, shadow, cell temperature and charge-system operation affect output.

**How do I select panel angle?** Start with tilt from horizontal close to site latitude and face the true equator direction; winter deployments may use a steeper approved tilt.

**Can I attach it to a 120 mm pole?** The standard solar bracket is specified for 50–100 mm. Obtain an engineered, compatible mounting system rather than modifying it unsafely.

**Can I add two 130 W panels?** The 130 W datasheet warns of controller protection under high irradiance; the manufacturer recommends dual 80 W panels. Do not add larger combinations without manufacturer approval.

**Can the 80 W kit operate in snow?** The module's own temperature and load ratings are published, but snow shading and battery heating reduce energy capture. Design structural support and daily energy balance for winter conditions and follow manufacturer snow maintenance guidance.

**What does IP67 mean here?** The 80 W datasheet rates the panel junction box IP67; it does not establish that every other installation component is IP67 or suitable for immersion.

## 15. Coverage, verification and related OpenELAB resources

All three official 2024 80 W solar-panel chapters are covered: overview (§1), datasheet (§2) and the complete installation (package §3, orientation §4, mounting §5). Battery Plus connection/commissioning, winter guidance, 130 W variant differentiation, quantitative energy sizing, fault diagnosis and acceptance criteria are additional engineering content. Sources reviewed 24 December 2026. Calculations are illustrative, not hardware measurements or structural sign-off. Manufacturer figures retain provenance; confirm the exact delivered variant and local site requirements.

* [RAK9155 Battery Plus solar battery guide](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md)
* [RAKwireless engineering guides](./)
