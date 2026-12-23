---
keywords:
  - RAK9155
  - RAKwireless Battery Plus
  - RAK9155 datasheet
  - RAK9155 LiFePO4 solar battery
  - 50 Ah LoRaWAN gateway battery
  - RAK9155 solar panel kit
  - RAK9155 installation pinout
  - RAK9155 winter operations
  - RAK9155 WisGateOS WisDM monitoring
  - RAK9155 service power adapter
  - RAK9155 troubleshooting
description: >-
  RAK9155 Battery Plus LiFePO4 solar power system for LoRaWAN gateways: 50 Ah
  12.8 V battery, dual PV ports, wiring, 80 W solar kit, installation, WisGateOS
  monitoring, winter sizing and troubleshooting
---

# RAK9155 Battery Plus: 50 Ah Solar Battery & Gateway Power Kit

{% hint style="info" %}
[**RAKwireless RAK9155 Battery Plus & Solar Panel Kit**](https://openelab.io/products/rakwireless-battery-plus-solar-battery?variant=45581374980294) — OpenELAB SKU **Rak-910364** (battery and solar panel bundle). Battery-only option: [**RAK9155 Battery Plus**](https://openelab.io/products/rakwireless-battery-plus-solar-battery?variant=45581374947526), SKU **Rak-920329**. Manufacturer model RAK9155; check selected panel, gateway compatibility, cable set and hardware revision before ordering or installation. The separate indoor service adapter may require an additional purchase.
{% endhint %}

{% hint style="danger" %}
This is a professionally installed DC energy-storage system. High fault current, solar-generated DC voltage, heavy equipment and work at height can cause serious injury, fire or property damage. RAK specifies installation and service by certified trained professionals. The diagrams and installation sequence below assist qualified technicians and planning; they do not replace the manufacturer's safety manual, site risk assessment, electrical code, isolation procedure or structural approval. Never open, modify, short or bypass the battery, BMS or solar charger.
{% endhint %}

### What is RAK9155 Battery Plus?

RAK9155 is an integrated 12.8 V, 50 Ah LiFePO4 energy-storage system with battery management, solar charging, low-temperature heating and monitoring. It is designed to power compatible RAK WisGate outdoor LoRaWAN gateways at locations without dependable mains or PoE power. A dedicated four-pin connector carries gateway power and RS485 battery telemetry, and the two PV input ports accept an approved primary solar panel and an optional second one.

![RAK9155 Battery Plus enclosed solar battery system](https://images.docs.rakwireless.com/accessories/rak9155/datasheet/rak-battery-plus-rak9155-overview.webp)

_Figure — RAK9155 Battery Plus enclosed solar battery system. Source: RAKwireless official documentation._

Typical applications include outdoor agricultural and environmental networks, remote infrastructure, mining/logistics yards, rural industrial sites, and off-grid LoRaWAN coverage. It is a gateway power accessory, not a LoRaWAN radio, general-purpose portable power bank, a mains-connected UPS or a standalone AC inverter.

RAK cites more than five days of gateway operation without sun under its reference conditions and a serviceable lifespan exceeding ten years under a once-daily cycle at 25 °C. These are conditional vendor expectations, not guarantees for every load or site. The actual autonomy and usable energy must be verified from measured gateway consumption, battery health, usable SOC window, ambient conditions and solar resource.

### System architecture and component compatibility

The energy and status paths are different: solar radiation → panel → PV1 (and approved optional PV2) → integrated solar charger and battery management → internal four-series LFP cells → load port → compatible gateway. The same load connector includes RS485 A/B conductors so the gateway can display battery status locally in WisGateOS and remotely in WisDM. The gateway's radio/backhaul and power load are separate from the battery electronics.

![RAK9155 internal electrical schematic for system reference, not disassembly or service instructions](https://images.docs.rakwireless.com/accessories/rak9155/datasheet/rak9155-schematic.png)

_Figure — RAK9155 internal electrical schematic for system reference, not disassembly or service instructions. Source: RAKwireless official documentation._ ![Manufacturer wiring schematic for the battery module; reference only](https://images.docs.rakwireless.com/accessories/rak9155/datasheet/rak9155-wiring.svg)

_Figure — Manufacturer wiring schematic for the battery module; reference only. Source: RAKwireless official documentation._

The datasheet notes that the schematic is illustrative and the module does not contain sampling wiring harness. Do not reconstruct internal wiring or use these figures for field repair.

| Part                    | Verify before selection                                                                                                                                                                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAK9155 Battery Plus    | Exact model and revision, connector labels, pack health and certification                                                                                                                                                                               |
| Compatible gateway      | WisGate Edge Pro V2 (RAK7289V2 family) or Edge Prime V2 (RAK7240V2 family) when the exact configuration supports Battery Plus; extension also lists supported RAK7267/RAK7285, but confirm electrical compatibility and model-specific cable before use |
| Primary solar panel     | Manufacturer-approved kit; included with selected 80 W bundle; PV1 connection                                                                                                                                                                           |
| Secondary solar panel   | Optional independent PV2 connection; only manufacturer-approved combination and total input limits                                                                                                                                                      |
| Service Power Adapter   | RAK HKA18019095-6C, indoor pre-deployment charging via PV input                                                                                                                                                                                         |
| Pole hardware and earth | Correct battery and solar brackets, rated clamps and structural support; ground conductor not included                                                                                                                                                  |
| Monitoring              | Compatible WisGateOS 2 and supported RAK Solar Battery extension; WisDM for remote tracking if backhaul available                                                                                                                                       |

Do not substitute Battery Prime RAK9156 or RAK9154 pinout, firmware or accessory configuration. The RAK9156's published Modbus register map is not evidence of a matching RAK9155 protocol. The RAK9155 source set does not publish a register map or command examples for independent BMS control. Use the supported gateway monitoring path; ask RAK for the exact protocol if a custom integration is required.

### Specifications — battery and enclosure

| Parameter                         | Published value                                                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Chemistry                         | Lithium iron phosphate cathode (LiFePO4), graphite anode                                                                       |
| Pack topology                     | 1P4S: four 50 Ah cells in series, nominal 3.2 V per cell                                                                       |
| Nominal pack voltage              | 12.8 V                                                                                                                         |
| Capacity                          | 50 Ah                                                                                                                          |
| Nominal rated energy              | 640 Wh per datasheet; quickstart lists rated and usable energy 600 Wh                                                          |
| Voltage envelope                  | 10–14.6 V DC                                                                                                                   |
| Published SOC envelope            | 0–100%; avoid designing for exhaustion                                                                                         |
| Standard charge/discharge current | 8 A (0.16 C) each                                                                                                              |
| Continuous maximum current        | 10 A (0.2 C) charge and discharge; charge limited by solar charger                                                             |
| Nominal rated DC power            | 102.4 W (12.8 V × 8 A); quickstart maximum charge/discharge power 128 W each at nominal voltage                                |
| Short-circuit current             | Quickstart lists 40 A; this is not a usable load limit and must never be tested by shorting                                    |
| Standard charge method            | Quickstart lists 0.1 C CC up to 14.6 V; use only approved integrated charger and supply, not a bench charger at pack terminals |
| Heating                           | 60 W, heater starts near 0 °C, stops near 3 °C                                                                                 |
| Charging cell temperature         | 0–45 °C                                                                                                                        |
| Discharging cell temperature      | −20 to +65 °C                                                                                                                  |
| Installation ambient              | Quickstart: −20 to +45 °C; keep cell conditions within limits                                                                  |
| Storage temperature               | General table −20 to +50 °C; long-duration storage stricter (see storage section)                                              |
| Working humidity                  | 20–80% RH                                                                                                                      |
| Cell difference                   | ≤20 mV at specified rest condition (60 min)                                                                                    |
| Self-discharge                    | Quickstart ≤5% at 25 °C, 50% SOC; interval not specified in table                                                              |
| End-of-production SOC             | Quickstart lists 50%; transport SOC lower                                                                                      |
| Enclosure                         | IP65, UL94 5VA material flammability rating                                                                                    |
| Connector protection              | IP67 for specified mated connectors                                                                                            |
| Weight                            | Approx. 8 kg                                                                                                                   |
| Dimensions                        | 499 × 280 × 75 mm, ±3 mm                                                                                                       |
| Reference test conditions         | 25 ±3 °C; RH 65 ±20% unless otherwise specified                                                                                |
| Transportation SOC                | Datasheet sea ≤40%, air ≤30%; actual carrier/regulatory requirements apply                                                     |

![RAK9155 overall dimensional and mounting drawing](https://images.docs.rakwireless.com/accessories/rak9155/datasheet/rak9155-dimensions.png)

_Figure — RAK9155 overall dimensional and mounting drawing. Source: RAKwireless official documentation._

#### Important reconciliations in the manufacturer documentation

* **Energy:** 12.8 V × 50 Ah = 640 Wh nominal. The quickstart lists 600 Wh rated/usable. Use the smaller 600 Wh value for conservative sizing until measured/revision evidence is available. Apply SOC reserve, age, temperature and conversion allowance on top; do not claim every pack provides 640 usable Wh to the load.
* **Temperature:** cell discharge range extends to +65 °C, but the quickstart gives stricter ambient operation limits −20 to +45 °C and asks for shielding from direct sun. Cell and ambient temperatures are different. The heater warms cells prior to charging; it does not permit charging frozen LFP cells outside their specified bounds.
* **Storage:** datasheet gives roughly 40% SOC; quickstart says 60% and the retail listing suggests full charge before long storage. Observe the controlled-storage guidance and obtain a revision-specific procedure from RAK for the exact SOC. Full charge is for ready-to-deploy use, not an assumption for long-term storage. Maintain monthly checks/service rather than leave the system unmanaged.
* **Dual panels:** the battery has two independent input connectors, not unlimited aggregate input power. RAK's 130 W panel overview warns that 130+130 W or 80+130 W can trip charger protection under high irradiance. Confirm approved panel pairing, cold-weather open-circuit voltage, aggregate power and current before adding a panel. Never wire panels in arbitrary series/parallel or defeat protection.
* **Certifications:** the official RAK9155 datasheet has a Certification heading but no listed certificate files or specific battery approvals there. UL94 enclosure flammability is not a battery-pack product certification. For procurement request the model/revision-specific regulatory declaration, UN38.3 test summary, transport documents and safety evidence from the supplier. No unsupported certification claims are made here.

### Glossary and units

| Term                       | Definition and use                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| Cell / module / pack       | Single electrochemical unit / grouped cells and control hardware / complete integrated system   |
| SOC                        | State of charge: estimate of present charge relative to capacity                                |
| SOH                        | State of health: capacity/condition relative to expected baseline                               |
| BMS / BMU / CMC            | Battery management system / management unit / cell manager circuit                              |
| BOL / EOL                  | Beginning / end of service life                                                                 |
| Bus bar                    | Conductive link between cell terminals; internal service only                                   |
| OCV                        | Open-circuit voltage                                                                            |
| PV                         | Photovoltaic generator (solar panel)                                                            |
| MPPT                       | Maximum power point tracking, panel operating-point optimization                                |
| CC                         | Constant current; charging stage                                                                |
| HV / LV                    | High / low voltage terminology; a low-voltage battery can still provide dangerous fault current |
| Ah / Wh                    | Charge / energy, not interchangeable; Wh ≈ voltage × Ah                                         |
| A / V / W / Ω              | Current, voltage, power, resistance                                                             |
| C-rate                     | Current relative to rated capacity, 0.16 C × 50 Ah = 8 A                                        |
| RH / mm / kg / Hz / s / °C | Relative humidity, length, mass, frequency, time and temperature                                |

### Safety symbols and installation restrictions

The manufacturer labels the energy system with these meanings. Read the actual manual/labels in full before commissioning.

| Symbol                 | Meaning                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| Refer to instructions  | Read applicable manual, connector definitions and installation limits                    |
| Electric hazard        | Treat energized components and DC cable as live; qualified isolation only                |
| Timed discharge        | Allow the specified five-minute de-energization discharge interval and verify safe state |
| Bidirectional terminal | Combined energy/communication interface as marked; use designated connector              |
| Protective earth       | Grounding point; connect per site electrical/lightning design                            |

![Manufacturer instruction-reference symbol](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/0i.png)

_Figure — Manufacturer instruction-reference symbol. Source: RAKwireless official documentation._ ![Manufacturer electric-shock hazard symbol](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/0e.png)

_Figure — Manufacturer electric-shock hazard symbol. Source: RAKwireless official documentation._ ![Manufacturer five-minute energy-storage discharge symbol](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/0d.png)

_Figure — Manufacturer five-minute energy-storage discharge symbol. Source: RAKwireless official documentation._ ![Manufacturer bidirectional terminal marking](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/0b.png)

_Figure — Manufacturer bidirectional terminal marking. Source: RAKwireless official documentation._ ![Manufacturer protective conductor terminal marking](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/0p.png)

_Figure — Manufacturer protective conductor terminal marking. Source: RAKwireless official documentation._

* Use trained installers, correct PPE (insulated gloves/protective eyewear as appropriate), safe lifting methods and approved work-at-height controls. Keep equipment and work zone clear of pedestrians and vehicles.
* Before installation/maintenance switch off battery, isolate PV and connected equipment, open any installed disconnects/breakers; maintain a verified de-energized state. Daylight PV can remain live even with battery switch off. Establish safe isolation with qualified personnel, not by relying on LED alone.
* Check intact housings and plugs, proper polarity and rated cables; don't connect mismatched accessories, damaged cables, loads beyond electrical limits, or utility mains directly. Do not unplug energized connectors, bridge terminals with tools, or expose unprotected connector ends.
* Keep cable strain, pinch, abrasion, trip and heat hazards under control; fully seat connectors and secure routing. A loose high-current connection can overheat. No wet hands or liquid immersion.
* Site must protect against flooding, spray beyond enclosure rating, heat, direct sun, corrosive vapor, oil smoke, condensation, heavy dust and high-static/high-EMI conditions. Keep vent and safety valve free. Mount upright and secure; never invert or place weight on enclosure.
* Do not pierce, crush, drop, open or tamper; no open flames, heaters or unauthorized repair. Only certified service may replace internal parts. Do not use for medical equipment or critical safety functions without a separate approved system.
* If deformation, abnormal heat, smoke, odor, noise, impact damage, leakage, moisture inside or insulation damage occurs, stop operation, isolate only if safe, evacuate as appropriate and contact qualified service/emergency responders. Do not handle leaking liquid; if exposed rinse with plentiful water, seek urgent medical assistance for eye/mouth exposure. Never continue using a damaged pack.
* Recover and recycle using professional battery recycling and local rules. Do not discard in general waste, burn, puncture or disassemble.

### External connectors and pinout

![RAK9155 rear-right panel with PV1, PV2, output, switch, valve and protective ground](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/05.png)

_Figure — RAK9155 rear-right panel with PV1, PV2, output, switch, valve and protective ground. Source: RAKwireless official documentation._

| Number | Connection   | Connector / notes                                                                         |
| ------ | ------------ | ----------------------------------------------------------------------------------------- |
| 1      | PV Input 1   | Primary solar panel, 2-pin LP16; pin 1 PV+, pin 2 PV−; nominal max connector current 10 A |
| 2      | PV Input 2   | Optional second approved panel; same pins; do not exceed overall charger limits           |
| 3      | Output/load  | Four-pin LP16; pins below, not general-purpose solar input                                |
| 4      | Power switch | MPB12-SL4P-FRG3-B7; green status indication                                               |
| 5      | Safety valve | GLS-VTB-M12; never block or modify                                                        |
| 6      | GND          | M4 earth connection per manual; ground wire user-procured                                 |

| Load connector pin | Function             | Cable colors in official quickstart |
| ------------------ | -------------------- | ----------------------------------- |
| 1                  | P+, battery positive | Red                                 |
| 2                  | P−, battery negative | Yellow-green                        |
| 3                  | RS485A               | Brown                               |
| 4                  | RS485B               | Blue                                |

{% hint style="warning" %}
The supplied load cable's pin-2 color is listed as yellow-green for battery negative; do not assume it is protective earth, and do not use color alone to identify conductors. Protective conductor is the separate chassis grounding connection. Verify keyed connector/pin identification and cable documents. The datasheet and quickstart use slightly different PV plug model suffixes (LP-16-J02PE-02-001 vs LP-16-C02PE-02-001); do not fabricate or purchase by partial part number. Confirm the complete mating system with RAK. Keep RS485 circuitry isolated from power pins.
{% endhint %}

Load socket LP-16-J04SX-02-101 pairs with LP-16-C04PE-02-001 per datasheet; PV socket LP-16-J02SX-02-101, plug listed as LP-16-J02PE-02-001. Both specified Linco interfaces have 1.5 mm contacts, IP67 and 10 A rating in datasheet. IP rating requires intact, correctly mated/capped components; it does not authorize immersion.

### Solar panel kit specifications (80 W 2024)

![RAK 80 W monocrystalline solar panel (2024 Battery Plus kit)](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/datasheet/solar-panel-kit-for-battery-plus-datasheet-new.png)

_Figure — RAK 80 W monocrystalline solar panel (2024 Battery Plus kit). Source: RAKwireless official documentation._

| Characteristic                  | Value                                                              |
| ------------------------------- | ------------------------------------------------------------------ |
| Model                           | S-80 W                                                             |
| Peak power                      | 80 W ±5% at standard test conditions                               |
| Vmp / Imp                       | 20.5 V / 3.90 A                                                    |
| Voc / Isc                       | 24.4 V / 4.21 A                                                    |
| Cells                           | 36 monocrystalline silicon                                         |
| Front                           | 3.2 mm low-iron tempered glass                                     |
| Encapsulant                     | EVA                                                                |
| Frame                           | Black anodized aluminum alloy                                      |
| Junction box                    | IP67                                                               |
| Dimensions                      | 795 × 580 × 30 mm                                                  |
| Standard test conditions        | 25 °C cell, 1000 W/m² irradiance, AM1.5 spectrum                   |
| Current temperature coefficient | +0.08% per °C                                                      |
| Voltage temperature coefficient | −0.37% per °C                                                      |
| Power temperature coefficient   | −0.43% per °C                                                      |
| Static load front/back (panel)  | 2400 Pa each                                                       |
| Hail test                       | 25 mm diameter at 23 m/s                                           |
| Panel operating temperature     | −40 to +85 °C; battery ambient limit still applies                 |
| Kit pole bracket diameter       | 50–100 mm, unlike the battery bracket                              |
| Expected lifetime               | Manufacturer indicates more than 25 years, dependent on conditions |

![Solar Panel Kit 2024 detailed mechanical dimensions](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/datasheet/2-solar-panel-dimensions-new.png)

_Figure — Solar Panel Kit 2024 detailed mechanical dimensions. Source: RAKwireless official documentation._

The 2024 product change replaced polycrystalline panel technology with monocrystalline. RAK's [solar panel change notice](https://downloads.rakwireless.com/PCN/Accessories/RAK9155%20Battery%20Plus/Product%20Change%20Notice%20\(PCN\)-PCN202403081153_RAK9155%20Solar%20Panel%20Update.pdf) lists cell efficiency above 23.5% and panel-related conformity statements; this is **not** overall panel system efficiency or battery certification. A separate [2024 Battery Plus color change notice](https://downloads.rakwireless.com/PCN/Accessories/RAK9155%20Battery%20Plus/Product%20Change%20Notification-PCN20240722901_Battery%20Plus%20RAK9155%20Color%20Update-202408131724.pdf) changes white/blue to gray, with no stated performance or certification change. Photographs may show either revision.

The separately available [130 W panel](https://docs.rakwireless.com/product-categories/accessories/solar-panel-130w/overview/) is 130 W, 24.4 V Voc, 20.5 V Vmp, 6.34 A Imp, 1160 × 580 × 30 mm, −40 to +85 °C. Do not assume two high-power panels are permitted: manufacturer specifically warns of charger protection from combined excessive input. The winter PDF mentions a single 120 W panel as an alternative; this and the later 130 W accessory are distinct references. Verify the approved combination with RAK, including revision-specific PV thresholds.

### Pre-deployment checklist and energy budget

Inspect pack and all cables while isolated. Confirm gateway model/supply limit, expected peak load including radio and modem, average daily consumption, power-cable compatibility, solar panel(s), sunlight, weather, wind/snow design, installer credentials, grounding, approved disconnects, safe access and connector covers.

#### Battery runtime and solar harvest calculation

For sizing only, estimate usable battery energy and average runtime:

Available Wh ≈ conservative nominal Wh × usable SOC fraction × combined age/temperature/conversion derating. Autonomy in days ≈ available Wh / (average load W × 24). Daily PV energy ≈ panel nameplate W × peak-sun-hours × system yield factor, subject to charger limits, shading, temperature and heater.

Use measured DC gateway demand, not the gateway supply adapter's maximum rating. As an illustrative design, take 600 Wh baseline, 80% planned usable SOC and 0.90 derating = 432 Wh conservative budget. Approximations with no PV:

| Measured average load (illustrative) | Energy/day | Estimated autonomy |
| ------------------------------------ | ---------- | ------------------ |
| 3 W                                  | 72 Wh      | 6.0 days           |
| 5 W                                  | 120 Wh     | 3.6 days           |
| 8 W                                  | 192 Wh     | 2.25 days          |
| 12 W                                 | 288 Wh     | 1.5 days           |

An 80 W panel × 4 peak-sun-hours × 0.70 example yield = 224 Wh/day before explicit additional winter-heater losses or charge-power clipping. At 5 W continuous gateway demand (120 Wh/day) that appears to leave 104 Wh/day for recharge, before any additional heater or energy losses. In a low-sun winter with 1.5 peak-sun-hours the same approximation gives just 84 Wh/day, insufficient for a 5 W load even without heating. The manufacturer 60 W heater can use much of the available PV energy, so real winter data matters. Do not treat simulated yield as a guaranteed daily amount.

Design for longest expected low-sun period, battery aging, reserve, actual irradiance, worst-case thermal state, peak modem transmission and recovery time after storms. Check site-specific historical sun data and measured daily energy balance. Consider alternative approved power/backup or a different site if deficit is expected.

#### Original planning calculator (offline Python)

```python
def estimate_energy(load_w, sun_hours, panel_w=80,
                    available_wh=600, usable_soc=0.8,
                    derating=0.9, pv_yield=0.7,
                    solar_heater_wh=0):
    if load_w <= 0 or sun_hours < 0 or solar_heater_wh < 0:
        raise ValueError("Check input assumptions")
    if not all(0 < x <= 1 for x in (usable_soc, derating, pv_yield)):
        raise ValueError("Fractions must be between 0 and 1")
    budget = available_wh * usable_soc * derating
    daily_load = 24 * load_w
    pv = panel_w * sun_hours * pv_yield
    # Heater is supplied from PV, not the stored battery.
    remaining_pv = max(0, pv - solar_heater_wh)
    return {
        "usable_wh_estimate": round(budget, 1),
        "autonomy_days_no_sun": round(budget / daily_load, 2),
        "daily_gateway_wh": round(daily_load, 1),
        "net_daily_wh_before_clipping": round(remaining_pv - daily_load, 1)
    }

print(estimate_energy(5, 4))
print(estimate_energy(5, 1.5, solar_heater_wh=30))
```

This planning example does not model the actual MPPT algorithm, charger clipping, BMS limits, nonlinear SOC/temperature or exact heater operation. Replace illustrative assumptions with measured site data; do not use it to override electrical limits.

### Indoor pre-charge with dedicated service adapter

RAK specifies the indoor HKA18019095-6C adapter for initial conditioning, controlled maintenance and pre-deployment charge without solar. Transport normally restricts SOC; do not assume a newly delivered pack is full. Inspect, bring to safe charging temperature and follow qualified installer procedure. Use only the adapter's dedicated PV input connection, never connect 19 V directly to the load port or battery terminals.

| Adapter property             | Specification                                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| AC input                     | 100–240 V AC, 50/60 Hz                                                                                   |
| Output                       | 19.0 V DC, 9.47 A ±2%, 180 W                                                                             |
| Plug                         | LP16-2, pin 1 positive, pin 2 negative; matches PV input                                                 |
| DC cable                     | 1.2 m                                                                                                    |
| Protection                   | Overcurrent, short circuit, overvoltage                                                                  |
| Usage                        | Indoor only, 0–40 °C, 5–95% RH non-condensing                                                            |
| Storage                      | −40 to +70 °C, 5–95% RH non-condensing                                                                   |
| Size / mass                  | 165 × 70 × 30 mm ±1 mm, 560 ±5 g                                                                         |
| Enclosure                    | Plastic                                                                                                  |
| MTBF manufacturer rating     | ≥100,000 h at 25 °C                                                                                      |
| Standards listed for adapter | EN 55032/55035, FCC Part 15, GB 9254, EN 61000-3-2/-3-3, 61000-4-2/-4/-5/-6/-11; not pack certifications |

![Service Power Adapter AC input](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-input.png)

_Figure — Service Power Adapter AC input. Source: RAKwireless official documentation._ ![Dedicated Service Power Adapter PV input-compatible connector](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-output.png)

_Figure — Dedicated Service Power Adapter PV input-compatible connector. Source: RAKwireless official documentation._ ![Adapter mechanical dimensions](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/dimensions.png)

_Figure — Adapter mechanical dimensions. Source: RAKwireless official documentation._

Qualified installer: with all sources isolated, connect approved adapter DC connector to primary PV input with correct mating and polarity, connect AC in accordance with adapter instructions and turn system on as specified. Keep charger indoors with ventilation; monitor SOC, current, temperature and events through compatible gateway. Disconnect using manufacturer isolation sequence. Do not use an adapter to revive a swollen, hot, wet or mechanically damaged pack. Verify charge/standby behavior before site deployment. Full-charge time depends on starting SOC, charger limit and losses; 50 Ah/8 A = 6.25 h theoretical from empty at constant 8 A, not the actual completion time.

### Mounting the 80 W solar panel

This section applies to the 2024 80 W kit, not to older panel hardware or different kits. Read the [official panel installation guide](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/installation-guide/) before work.

![80 W panel mounting kit package: brackets and bolt sets](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/1-package-inclusion-new.png)

_Figure — 80 W panel mounting kit package: brackets and bolt sets. Source: RAKwireless official documentation._

Kit contains panel, bracket-1, bracket-2 and screw sets: set 1 four M6×35 screws with M6 spring washers, washers and cap nuts; set 2 four M8×40 with M8 spring washers, washers and cap nuts; set 3 four M8×90 with M8 spring washers, washers and nuts.

* Orientation: prefer geographic south in northern hemisphere and geographic north in southern hemisphere. Correct compass readings for magnetic declination; choose unobstructed exposure. Latitude-degree tilt is a starting annual heuristic, not always site-optimal.
* Panel clamp diameter is 50–100 mm. RAK mentions rubber pads for narrower poles; use only an engineered, approved bracket solution; wider bracket not supplied. Battery hardware has a separate 50–75 mm range.
* Confirm pole, anchorage and support are rated for panel wind/snow, battery weight, cable weight and local loads. The panel's static-load test does not certify your pole.

Qualified installer assembly sequence (with safe PV isolation):

1. Fasten bracket-1 on rear of panel with set 1 and hardware per official figure.
2. Attach first half of bracket-2 to bracket-1 using set 2; verify fasteners and tilt.
3. Fix two bracket-2 halves around an approved pole using set 3. Check torque required by actual mounting/structural documentation, do not invent torque values.
4. Verify stable alignment, panel shading/daylight, cable routing, drip loops, connector protection, ground/bonding requirements and access for maintenance. Keep panel isolated until the battery connections are ready.

![Fixing bracket sections to rear of solar panel](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/3-fixing-the-long-angle-steel-pieces-new.png)

_Figure — Fixing bracket sections to rear of solar panel. Source: RAKwireless official documentation._ ![Installing bracket halves and panel on pole](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/4-fixing-the-bracket-new.png)

_Figure — Installing bracket halves and panel on pole. Source: RAKwireless official documentation._ ![Completed supported solar panel mounting](https://images.docs.rakwireless.com/accessories/solar-panel-kit-for-battery-plus-new/installation-guide/5-installing-the-panel-on-the-pole-new.png)

_Figure — Completed supported solar panel mounting. Source: RAKwireless official documentation._

### Battery installation, grounding and cabling

Follow the [RAK9155 quickstart](https://docs.rakwireless.com/product-categories/accessories/rak9155/quickstart/) and approved electrical isolation plan. Inspect exterior for cracks/dents, connector damage and obstruction. Store in packaging until installation. Use two-person assistance or controlled lifting where required, particularly at height. One-hand carrying uses the supplied handle fixed by two M6 screws; verify anchoring before lifting, remove handle before mount if required.

![Battery carry handle installed using M6 screws](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/06.png)

_Figure — Battery carry handle installed using M6 screws. Source: RAKwireless official documentation._

Battery bracket nominal pole diameter 50–75 mm. For larger poles manufacturer says larger hose clamps can be purchased separately; never improvise an unapproved support. The ground conductor is not included, so qualified installer designs and sources correct length/material/size according to site rules.

1. With mounting area controlled, fasten the battery mounting bracket on approved pole with three hose clamps as depicted by manufacturer.
2. Fit the two M6 rear screws leaving around 3 mm clearance for engagement.
3. Before hanging unit, confirm PV and load cables isolated, keyed plugs undamaged, pin definitions correct, and cable route ready. Use manufacturer four-pin load cable to Output, manufacturer two-pin panel lead to PV1, and an approved second panel only to PV2 if specified. Do not connect while powered or exposed to live PV. Follow required protective earthing sequence; keep ground connected before energization.
4. Hang battery on bracket, then tighten the original two screws and the remaining two securing screws. Check it cannot slip, rotate or invert.
5. At the lower-left chassis grounding indicator use provided screw to attach the separately procured ground conductor; qualified technician connects site earth according to approved design.
6. Inspect every connection, strain relief, seals, unused port covers, vent clearance, solar angle and clearances before energizing. The PV source remains capable of voltage generation in daylight; follow site commissioning procedure rather than relying on switch or indicator.

![Attaching battery mounting bracket to pole](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/07.png)

_Figure — Attaching battery mounting bracket to pole. Source: RAKwireless official documentation._ ![Rear mounting screws and designated power/PV cables](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/08.png)

_Figure — Rear mounting screws and designated power/PV cables. Source: RAKwireless official documentation._ ![Securing battery assembly to mounted bracket](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/09.png)

_Figure — Securing battery assembly to mounted bracket. Source: RAKwireless official documentation._ ![Battery grounding point and earth conductor](https://images.docs.rakwireless.com/accessories/rak9155/quickstart/10.png)

_Figure — Battery grounding point and earth conductor. Source: RAKwireless official documentation._

#### Power-up and shutdown

After qualified installation and pre-energization inspection, enable the approved PV and load system in the manufacturer's required sequence. Press the Battery Plus switch; green LED blinking is expected. In daylight with PV connected, the green LED can blink even before the switch is enabled; this is not proof that the battery storage output is active. Ensure power switch is actually on. With neither load nor solar panel connected the indicator can turn off after about two minutes. Check gateway boot, telemetry, SOC and power delivery rather than relying on LED alone.

For shutdown, have qualified technician stop dependent gateway services as appropriate, switch battery off and ensure safe isolation of PV and load. RAK specifies disconnecting PV input cables first, then output after verifying off. Observe five-minute timed discharge label and verify absence of hazardous energy; solar leads may still be live unless independently isolated. Do not disconnect under load. Never remove ground while equipment can remain energized.

### WisGateOS 2 local monitoring and WisDM

The load cable's RS485 conductors provide battery communication to a compatible gateway. In WisGateOS 2 the RAK Solar Battery extension exposes detailed status. The [official extension manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/) lists RAK7240V2, RAK7267, RAK7289V2 and RAK7285 for the extension; confirm exact gateway revision, connector and power compatibility independently.

1. Access gateway local Web UI with authorized account; verify installed WisGateOS and supported extension version. Use Extension Gallery/How to Add an Extension per official guide to install RAK Solar Battery.
2. Open Installed extensions and Launch the Solar Battery extension.
3. Toggle Monitor solar battery, confirm Enable monitoring, then inspect Details.
4. Log SOC, voltage, measured current trend, battery temperature, working mode, state of health, remaining/full-charge capacity, cycles and events. Confirm current sign using displayed charging/discharging mode rather than assuming undocumented convention.
5. Verify reported serial and firmware where available: source says battery firmware v1.0.4 or later and latest extension, WisGateOS ≥2.2.15 for both identifiers. Earlier versions may show only firmware and N/A serial.
6. Connect gateway to WisDM through the authorized organization if remote monitoring is needed. Verify it is reporting live rather than stale data, record site identifiers, use fleet alarm/maintenance workflow supported by actual WisDM version.

![WisGateOS 2 RAK Solar Battery extension launch](https://res.rakwireless.com/ext/images.docs.rakwireless.com/software-apis-and-library/wisgateos2-extensions/wisgateos-2-22x-or-later/solar-battery-v2.2.png?fm=webp)

_Figure — WisGateOS 2 RAK Solar Battery extension launch. Source: RAKwireless official documentation._ ![Enable solar battery monitoring](https://res.rakwireless.com/ext/images.docs.rakwireless.com/software-apis-and-library/wisgateos2-extensions/wisgateos-2-22x-or-later/enable-monitor-feature.png?fm=webp)

_Figure — Enable solar battery monitoring. Source: RAKwireless official documentation._ ![Solar battery details: SOC, temperature, status, voltage, current and health](https://res.rakwireless.com/ext/images.docs.rakwireless.com/software-apis-and-library/wisgateos2-extensions/wisgateos-2-22x-or-later/solar-battery-details.png?fm=webp)

_Figure — Solar battery details: SOC, temperature, status, voltage, current and health. Source: RAKwireless official documentation._

| Telemetry                               | What it tells you                                                                           |
| --------------------------------------- | ------------------------------------------------------------------------------------------- |
| SOC                                     | Estimated remaining reserve; falling trend through sunny periods indicates deficit or fault |
| Voltage                                 | Pack-level status, not a reliable standalone SOC gauge                                      |
| Current / mode                          | Direction and magnitude of charge/discharge                                                 |
| Temperature                             | Heater/thermal protection and charging conditions                                           |
| SOH, remaining and full-charge capacity | Degradation trend and useful runtime changes                                                |
| Cycle count                             | Usage history; not a sole replacement criterion                                             |
| FAULT                                   | Potential damaged battery; stop and arrange professional evaluation/replacement             |
| PROTECT                                 | Serious issue invoked protection; allow authorized diagnosis, do not bypass automatically   |
| No active events                        | No current reported fault; not proof of panel output or adequate energy margin              |

WisDM [v1.13.0 notes](https://docs.rakwireless.com/release-notes/wisdm/2026/v1.13.0/) add current gateway power source visibility for RAK9154/RAK9155/RAK9156 (battery vs DC/PoE; N/A if unavailable); PV voltage is explicitly listed for RAK9156, not RAK9155. Low battery warning appears before firmware updates below 10% SOC when solar monitoring enabled. Schedule gateway or extension updates only with ample stable energy, not on depleted solar power. The RAK9155 product docs do not include a standalone public battery firmware file; seek exact hardware/firmware and authorized method from RAK.

### Winter operations and power resilience

The official [RAK Winter Operational Guidance PDF](https://downloads.rakwireless.com/Accessories/RAK9155/RAK%20Winter%20Operational%20Guidance%20for%20Battery%20and%20Solar%20Systems.pdf) applies to solar-powered gateway systems, with practical RAK9155 dual-panel considerations. Use local measured sun and weather, then plan before deployment.

* For winter, vendor recommends tilting 5–10° steeper than latitude, or 10° steeper for snow shedding when appropriate; true geographic equator-facing orientation. Avoid shade and inspect snow/dust with safe maintenance procedures, especially after storms.
* The internal heater draws its energy directly from solar input, not battery reserve, and heater use reduces the energy available for charging. In a cold period solar production can be insufficient for both heating and replenishing the gateway load. Do not bypass BMS charging lockout.
* Watch SOC approaching/below 50%, persistent downward trend, low charge current, battery temperature approaching lower operating limit about −20 °C, or repeated gateway resets. Plan site intervention early instead of waiting for shutdown.
* Improve solar exposure or install only approved additional panel/compatible power source; low sunlight may require removing the battery for professionally supervised indoor charging using the service adapter before safe redeployment. Confirm limits for dual inputs and actual winter voltage; do not assume two panels solve every site.
* RAK may offer calibration firmware and site-specific temperature curve support; contact manufacturer with climate and deployment measurements. Do not install firmware for another model.
* Manufacturer describes pilot remote operations support for some WisDM customers, covering trends, power use and anomalies; availability and eligibility must be confirmed.

#### Practical winter example

An illustrative gateway averaging 5 W uses 120 Wh/day. At 1.5 peak-sun-hours and 70% estimated yield, an 80 W panel harvests about 84 Wh. If the 60 W heater draws solar for half an hour, approximately 30 Wh of that production is diverted (actual heater duty varies). Remaining PV energy \~54 Wh, so theoretical net deficit is \~66 Wh/day before extra losses. A battery can sustain the deficit temporarily, but the configuration is not energy-neutral. Monitor measured SOC and revise the deployment; only qualified approved power improvements should be used.

Cold temperatures increase panel Voc. The 80 W kit voltage coefficient is −0.37%/°C. Calculating an illustrative 25 °C to −10 °C change gives 24.4 × (1 + 0.0037 × 35) ≈ 27.6 V, if coefficient applies to Voc; consult official panel/charger limit and design at actual minimum cell temperature. This is not permission to exceed allowable PV input or connect arbitrary panels.

### Transport, long-term storage and disposal

Protection from shocks, rolling, crushing, tipping, rain and direct sun is required during transportation. Keep original approved packaging and upright orientation. Verify carrier/dangerous-goods requirements for the route and mode, including applicable certification paperwork; the datasheet lists sea SOC not over 40% and air not over 30%, but law/carrier can impose stricter conditions. Do not ship a damaged battery through standard transport.

For storage, reconcile the SOC discrepancy noted earlier with RAK. The datasheet permits some short-duration storage ranges but general safe storage and quickstart guidance are stricter. Conservative planning: clean, dry, shaded, ventilated, monitored storage around room temperature, without freezing or excess heat, below 35 °C and RH below 65% per quickstart; for greater than 3 months follow datasheet's 0–25 °C (general table specifies 25 °C). Some datasheet conditions mention altitude below 1500 m and pressure 86–106 kPa for storage. Do not generalize these to an operating altitude specification.

Use designated personnel to inspect monthly, perform the specified maintenance charge/discharge cycle and adjust SOC per the confirmed revision procedure. Record dates, SOC, health and anomaly checks. Do not stack/press heavy loads; isolate from strong electromagnetic fields, corrosion and ignition sources. For recycling and end-of-life collection, use qualified battery waste services, not general refuse. Do not puncture or dismantle the pack.

### Troubleshooting by symptom

| Symptom                                                | Model-specific checks and next action                                                                                                                                            |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No gateway power                                       | Have installer verify intended battery state, qualified safe connection/lead compatibility, SOC, approved load voltage/current and BMS events; don't short/probe live connectors |
| Green LED flashes before power-button operation        | PV can cause blinking before switch on. Verify actual switch state and gateway/telemetry operation                                                                               |
| Green LED extinguishes after \~2 min                   | With no PV or load attached this can be normal; verify system condition per quickstart                                                                                           |
| Battery low on arrival                                 | Transport SOC is restricted; inspect and professionally pre-charge with approved service adapter                                                                                 |
| Does not charge in sunlight                            | Inspect shading/snow, correct approved panel and PV1 connection, temperature/heater state and BMS protection; qualified technician measures according to approved procedure      |
| Battery cannot charge below freezing                   | Heater must warm cells; cold sun availability may be inadequate. Follow winter guide and safe thermal limits                                                                     |
| Trips at peak sun with two panels                      | Possible combined PV input overload; isolate safely and confirm approved pairing (80/130 W etc.) with RAK; never bypass protection                                               |
| SOC declines despite daytime charging                  | Daily load + heater energy exceed useful harvest; check logs, panel orientation, season, site shade and actual gateway load                                                      |
| Gateway reboots at night                               | Check declining SOC, load peaks/voltage compatibility, cable condition, cold temperature, protection history                                                                     |
| Battery data missing                                   | Verify supported gateway/extension, load cable RS485 mapping/connection, monitoring enabled; power may work without communication                                                |
| Firmware or serial N/A                                 | Battery firmware ≥1.0.4, latest extension, WisGateOS ≥2.2.15 for both values; check compatibility                                                                                |
| WisDM data not current                                 | Verify gateway backhaul, remote enrollment, timestamps and local data; don't assume stale SOC is real-time                                                                       |
| Fault/Protect event                                    | Stop if unsafe; record alarm, temperature and SOC; qualified technician follow RAK service instructions, no BMS overrides                                                        |
| Charge time unexpectedly long                          | Low sunlight, heater, current limit, charge stage and battery health; use monitored authorized adapter procedure                                                                 |
| Shortened runtime at normal temperature                | Assess SOH, actual load vs baseline, cycle history; arrange professional battery replacement if needed                                                                           |
| Wet, damaged, swollen, overheated or leaking enclosure | Stop operation immediately, isolate only if safe, keep away and obtain professional/emergency assistance; do not open or recharge                                                |

### Commissioning and recurring maintenance checklist

Have qualified installer document pack and panel model/revision, serial, gateway, bracket, PV arrangement, cable type, site voltage and load design, environmental and structural review, earthing and safe isolation procedure. Confirm no cracks/leaks, connector sealing, shade/ventilation, mechanical security, clear access and battery/PV ratings. Record battery SOC, local extension working status, gateway service/packet forwarding, remote WisDM timestamps and normal events. Log charge and discharge through day/night, assess reserve across expected low-sun weather, and retain photos and maintenance records.

Validate system under ordinary conditions before extended unattended use; do not intentionally create shorts, overvoltage, overloading, deep discharge or extreme temperatures. For production, define early low-SOC and stale-telemetry alerts, owner/contact, service visit plan and manufacturer-supported replacement. Periodic checks include panel cleanliness, shade changes, connector exterior condition, bracket/ground visual checks, SOC/temperature trend and capacity degradation. Only technicians should open, disconnect or replace power components.

### Official documents, diagrams, downloads and change notices

| Resource                                                                                                                                                                                                                | Contents                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [RAK9155 overview](https://docs.rakwireless.com/product-categories/accessories/rak9155/overview/)                                                                                                                       | Intended use, features and winter guidance                                                 |
| [Battery Plus quickstart](https://docs.rakwireless.com/product-categories/accessories/rak9155/quickstart/)                                                                                                              | Full safety symbols, precautions, interface, mounting, power-on/off, transport and storage |
| [Battery Plus datasheet](https://docs.rakwireless.com/product-categories/accessories/rak9155/datasheet/)                                                                                                                | Parameters, definitions, dimensions, schematics, connector ratings, storage                |
| [Winter operation PDF](https://downloads.rakwireless.com/Accessories/RAK9155/RAK%20Winter%20Operational%20Guidance%20for%20Battery%20and%20Solar%20Systems.pdf)                                                         | Cold-weather solar angle, heater behavior, monitoring and intervention                     |
| [80 W panel overview](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/overview/)                                                                                                       | Panel and compatibility                                                                    |
| [80 W solar kit installation](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/installation-guide/)                                                                                     | Complete illustrated bracket installation                                                  |
| [80 W panel datasheet](https://docs.rakwireless.com/product-categories/accessories/solar-panel-kit-2024/datasheet/)                                                                                                     | Electrical, materials, dimensions, environmental data                                      |
| [130 W panel overview](https://docs.rakwireless.com/product-categories/accessories/solar-panel-130w/overview/)                                                                                                          | Higher-power alternative and input-overload warning                                        |
| [Service Adapter overview](https://docs.rakwireless.com/product-categories/accessories/battery-plus-service-power-adapter/overview/)                                                                                    | Indoor charging purpose and model                                                          |
| [Service Adapter datasheet](https://docs.rakwireless.com/product-categories/accessories/battery-plus-service-power-adapter/datasheet/)                                                                                  | AC/DC, connectors, electrical and environmental data                                       |
| [RAK Solar Battery extension manual](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/wisgateos2-extensions/wisgateos-2-edge-soho/wisgateos-2-22x-or-later/)                                 | Compatible gateways, installation, local details and events                                |
| [WisDM v1.13.0 solar monitoring](https://docs.rakwireless.com/release-notes/wisdm/2026/v1.13.0/)                                                                                                                        | Current power source and warning scope                                                     |
| [2024 Solar Panel PCN PDF](https://downloads.rakwireless.com/PCN/Accessories/RAK9155%20Battery%20Plus/Product%20Change%20Notice%20\(PCN\)-PCN202403081153_RAK9155%20Solar%20Panel%20Update.pdf)                         | Transition to monocrystalline                                                              |
| [2024 Battery Plus color PCN PDF](https://downloads.rakwireless.com/PCN/Accessories/RAK9155%20Battery%20Plus/Product%20Change%20Notification-PCN20240722901_Battery%20Plus%20RAK9155%20Color%20Update-202408131724.pdf) | Color/logo change                                                                          |
| [Manufacturer product](https://store.rakwireless.com/products/rak-battery-plus-rak9155)                                                                                                                                 | Kit options and package                                                                    |
| [OpenELAB battery only](https://openelab.io/products/rakwireless-battery-plus-solar-battery?variant=45581374947526)                                                                                                     | Rak-920329                                                                                 |
| [OpenELAB battery and solar kit](https://openelab.io/products/rakwireless-battery-plus-solar-battery?variant=45581374980294)                                                                                            | Rak-910364                                                                                 |
| [RAKwireless Forum](https://forum.rakwireless.com/)                                                                                                                                                                     | Technical assistance                                                                       |

### Frequently asked questions

**How much energy is in a RAK9155?** 12.8 V × 50 Ah yields 640 Wh nominal, while quickstart lists 600 Wh. Design with conservative capacity and reserve rather than assuming full usable nominal energy.

**Can the gateway operate five days without sun?** RAK quotes over five days under its reference conditions. Actual runtime is usable Wh divided by measured load, with temperature, age and loss allowances. At 5 W in the illustrative 432 Wh budget it is about 3.6 days.

**Does the battery support two solar panels?** Yes, PV1 primary and PV2 optional, but confirm compatibility and total charger input; excess panel power can trigger protection. Do not wire them in arbitrary series or parallel.

**Does the panel keep the battery warm at night?** The manufacturer's winter guide says heater uses PV energy, not stored battery. Nighttime/heater behavior depends on temperature and available solar power.

**Can I charge with a normal 12 V adapter?** Use the manufacturer-approved 19 V service adapter on the designated PV input or approved solar charging. Never feed the load output or cells directly.

**Is the battery waterproof?** IP65 enclosure is suitable for protected outdoor installation, not immersion. Cables/connectors must remain correctly mated/sealed and within requirements.

**Can I inspect BMS values remotely?** Yes with a compatible gateway, supported Solar Battery extension and WisDM onboarding. Some telemetry depends on firmware; RAK9156-only fields should not be assumed on RAK9155.

**Is it safe to install by myself?** RAK requires certified trained installers. This battery's high available current, solar input and mechanical weight require approved isolation, grounding and mounting practices.

### Source coverage and validation

Reviewed 24 December 2026. This guide covers all three official RAK9155 chapters, winter operations, 80 W solar kit datasheet/installation, dedicated power adapter, extension monitoring and relevant manufacturer PCNs. Both OpenELAB variants were confirmed in the product catalog. OEM figures are referenced directly, and the diagrams/schematics are for engineering identification and trained installation, not repair. All calculations and scripts are original illustrative sizing examples, not physical validation. No battery, electrical installation, solar yard test, capacity measurement, firmware update or WisDM commissioning was undertaken in this authoring session. Resolve highlighted energy/SOC, electrical and combined-PV limits from the exact equipment revision with manufacturer before deployment.

Related: [RAKwireless engineering guides](./) · [RAK7289V2 / CV2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7590 field survey tablet](rak-rak7590-lorawan-field-tester-tablet.md).
