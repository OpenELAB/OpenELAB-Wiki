---
description: >-
  Engineering, safety and commissioning guide for the RAK Battery Plus Service
  Power Adapter: 100–240 V AC input, 19 V DC 9.47 A 180 W output, LP16-2
  connector polarity, in-house charging and revival wo
keywords:
  - Battery Plus Service Power Adapter
  - RAK Battery Plus Service Power Adapter
  - RAK9155 Battery Plus charger
  - Battery Plus service adapter
  - RAK9155 charging adapter
  - 19V 9.47A power adapter
  - 180W service power supply
  - LP16-2 connector
  - Battery Plus PV input
  - RAK9155 battery revival
  - in-house battery charging
  - 100-240V AC adapter
  - Battery Plus maintenance
  - RAK9155 accessory
  - battery service power supply
  - Battery Plus pre-deployment charging
  - 19V DC power adapter
  - RAK9155 technical guide
---

# Battery Plus Service Power Adapter: 180 W Charging for the RAK9155 Battery Plus

{% hint style="info" %}
**Exact model, scope and procurement caveat:** This guide covers the **RAK Battery Plus Service Power Adapter**, an indoor service accessory designed to pair with the **RAK9155 Battery Plus**. It is not the Battery Plus itself, not a solar charge controller and not a general-purpose 19 V power supply. The reviewed official overview and datasheet do **not** publish a SKU, a packing list or a standalone user manual; only the adapter overview and datasheet were available as product-level sources. Confirm the delivered mains cord, plug type, connector and documentation with the supplier before ordering or deployment.
{% endhint %}

### What the Battery Plus Service Power Adapter is — and what it is not

The RAK Battery Plus Service Power Adapter converts mains AC power into a high-current 19 V DC output through a dedicated LP16-2 connector that matches the RAK9155 Battery Plus PV input. RAKwireless describes its purpose as thorough in-house charging before deployment, quick and reliable charging, reviving batteries that have been in prolonged storage and simulating a full power cycle for maintenance or evaluation.

The important phrase is **in-house service**. This adapter is a bench or workshop accessory for preparing and maintaining a Battery Plus in a controlled indoor environment. It is not an outdoor solar replacement, a weatherproof power supply, a charge controller, a battery management system or a universal desktop adapter. The RAK9155 remains responsible for its own charging behaviour and battery protection; the adapter's overcurrent, short-circuit and overvoltage protections protect the adapter output, not every possible fault inside the battery system.

| Question                               | Short answer                                                     | Engineering consequence                                                                       |
| -------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| What is it?                            | An indoor 100–240 V AC to 19 V DC, 9.47 A, 180 W service adapter | Use it for in-house charging, revival and maintenance cycles                                  |
| What does it connect to?               | RAK9155 Battery Plus PV input through an LP16-2 connector        | Do not improvise a different connector or reverse polarity                                    |
| Is it permanently required in service? | No; it is a service/charging accessory                           | The Battery Plus is normally deployed with its intended solar/charging arrangement            |
| Is it a solar charge controller?       | No                                                               | Do not treat the adapter as an MPPT controller or outdoor DC source                           |
| Can it power other 19 V equipment?     | Not supported by the reviewed documentation                      | The connector and intended use are specific to the Battery Plus PV input                      |
| Is it outdoor rated?                   | No; official usage type is indoor                                | Keep it dry, ventilated and within 0–40 °C                                                    |
| Does it include a battery?             | No; it is an adapter accessory                                   | A RAK9155 Battery Plus must be sourced separately                                             |
| Does it fix a failed battery?          | Not necessarily                                                  | It supports charging/revival attempts; a damaged or deeply failed battery requires assessment |
| Does it report state of charge?        | Not stated in the reviewed documentation                         | Follow the Battery Plus's own indications and procedures                                      |
| Is a user manual published?            | No standalone manual was found in the reviewed official pages    | Retain the datasheet and confirm procedures with RAKwireless support                          |

### Official specifications

The tables below reproduce the values in the official overview and datasheet. Values described as not stated are genuinely absent from the reviewed adapter pages and should not be inferred from a typical 180 W supply.

| Parameter                | Official value                                                                                                                              | Interpretation                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Product name             | RAK Battery Plus Service Power Adapter                                                                                                      | The page also uses the shorter heading “Battery Plus Service Power Adapter”                   |
| SKU                      | Not stated in the reviewed official documentation                                                                                           | Do not invent or assume a retailer SKU                                                        |
| Intended partner product | RAK9155 Battery Plus                                                                                                                        | Confirm the Battery Plus model and revision before connecting                                 |
| Purpose                  | In-house charging before deployment; revival after prolonged storage; maintenance/evaluation power cycle                                    | Workshop and commissioning use, not continuous outdoor operation                              |
| AC input                 | 100–240 V AC, 50–60 Hz                                                                                                                      | Wide-range mains input; local plug/cord requirements still apply                              |
| DC output                | 19.0 V DC, 9.47 A, with ±2% stated in the datasheet                                                                                         | Exact tolerance attribution is discussed below                                                |
| Rated power              | 180 W                                                                                                                                       | Approximately 19 × 9.47 = 179.93 W                                                            |
| Protections              | Overcurrent protection (OCP), short-circuit protection (SCP), overvoltage protection (OVP)                                                  | Protection thresholds and trip times are not published                                        |
| DC connector             | LP16-2, matching the Battery Plus PV input connector                                                                                        | Keyed connector; do not force or adapt                                                        |
| DC cable                 | 1.2 m, supplied as part of the adapter assembly                                                                                             | Length is short; plan bench layout accordingly                                                |
| Pin assignment           | Pin 1 positive; pin 2 negative                                                                                                              | Verify before connection; reverse polarity is not a supported operating mode                  |
| Usage type               | Indoor                                                                                                                                      | No outdoor or wet-location rating is published                                                |
| Operating temperature    | 0 °C to +40 °C                                                                                                                              | Avoid sealed hot enclosures and direct sunlight                                               |
| Storage temperature      | −40 °C to +70 °C                                                                                                                            | Allow the unit to reach operating temperature before applying mains power                     |
| Operating humidity       | 5%–95% RH, non-condensing                                                                                                                   | Condensation is outside the stated operating condition                                        |
| Storage humidity         | 5%–95% RH, non-condensing                                                                                                                   | Keep dry during storage and transport                                                         |
| Enclosure material       | Plastic                                                                                                                                     | Do not rely on the housing as a heat sink or protective barrier against water                 |
| Weight                   | 560 g ±5 g                                                                                                                                  | Adapter body/cable assembly as stated; packaging weight is not published                      |
| Dimensions               | 165 × 70 × 30 mm ±1 mm                                                                                                                      | Allow ventilation clearance around the unit                                                   |
| MTBF                     | At least 100,000 hours at 25 °C                                                                                                             | A reliability statistic, not a warranty period or guaranteed service life                     |
| EMC standards listed     | EN 55032, EN 55035, FCC Part 15, GB 9254, EN 61000-3-2, EN 61000-3-3, EN 61000-4-2, EN 61000-4-4, EN 61000-4-5, EN 61000-4-6, EN 61000-4-11 | The datasheet lists immunity/emissions standards; do not infer unlisted safety certifications |

![Battery Plus Service Power Adapter and its output cable](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/overview.png)

_Battery Plus Service Power Adapter. The product is an indoor AC-to-DC service accessory for charging and performing maintenance power cycles on the RAK9155 Battery Plus. Source: RAKwireless Battery Plus Service Power Adapter overview._

| Question raised by the specification                              | What the official text does not say                                                | Safe treatment in this guide                                                             |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| What are the OCP, SCP and OVP trip points?                        | Thresholds and timing are not published                                            | Do not design fuses, breakers or wiring from the protection names alone                  |
| Is the output voltage adjustable?                                 | No adjustment is described                                                         | Treat the output as a fixed 19 V service output                                          |
| What is the exact efficiency?                                     | Not published                                                                      | Use labelled assumptions in any input-current calculation                                |
| What is the insulation or isolation scheme?                       | Not published                                                                      | Keep the adapter and connected battery in a dry, controlled indoor area                  |
| What approvals/certification marks apply?                         | EMC standards are listed, but a complete safety-certification list is not provided | Confirm the required regional compliance with the supplier                               |
| What is the inrush current?                                       | Not published                                                                      | Avoid switching the adapter repeatedly on a loaded circuit; use suitable lab/bench power |
| What is the connector mating-cycle rating?                        | Not published                                                                      | Connect and disconnect only when necessary and without twisting                          |
| What is the supported Battery Plus firmware or hardware revision? | Not stated                                                                         | Confirm compatibility with the Battery Plus documentation in use                         |

### Connectors, polarity and physical identification

The adapter has one AC input and one DC output. The output connector is an LP16-2 matching the Battery Plus PV input. The datasheet defines pin 1 as positive and pin 2 as negative. That pin assignment is the most important installation fact in this document because a high-current 19 V source connected with reversed polarity or to the wrong port can damage the adapter, the Battery Plus or both.

![AC power input interface of the Battery Plus Service Power Adapter](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-input.png)

_AC power input interface. The adapter accepts 100–240 V AC at 50–60 Hz. Use a mains cord and plug appropriate for the country and installation; the reviewed pages do not publish a cord variants list. Source: RAKwireless Battery Plus Service Power Adapter datasheet._

![LP16-2 output connector used to match the Battery Plus PV input](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-output.png)

_LP16-2 output connector. Pin 1 is positive and pin 2 is negative, and the connector is intended to mate with the RAK9155 Battery Plus PV input. Inspect the keying and contacts before every connection. Source: RAKwireless Battery Plus Service Power Adapter datasheet._

The Battery Plus has a dedicated PV input because it is designed to receive solar input and manage charging internally. The service adapter is described as matching that input; it is not described as connecting to a separate “charger” socket, a USB port, an Ethernet port or an auxiliary output. Do not assume that every two-pin connector on a battery product is interchangeable. Confirm the port name in the Battery Plus documentation and, if there is any doubt, ask RAKwireless or the distributor for a photograph or confirmation before applying power.

Correct mating practice is straightforward: inspect both connector halves for debris, bent contacts, corrosion, moisture, heat discolouration or cracked plastic; align the keying; insert without twisting or using tools; and pull on the connector body rather than the cable when disconnecting. Never use a metal object to lever a connector loose while either end is energised. If the connector does not seat normally, stop and identify the mismatch.

### Dimensions, clearances, temperature and indoor location

The enclosure is approximately 165 × 70 × 30 mm and weighs about 560 g. These are compact dimensions, but a 180 W adapter still develops heat and must be placed where air can circulate. Do not bury it under packaging, place it on carpet, cover it with a cloth, seal it in a small closed box or install it inside an outdoor cabinet. The operating range is 0–40 °C; the storage range is wider, but a cold adapter should be allowed to warm and dry before mains power is applied.

![Dimension drawing of the Battery Plus Service Power Adapter](https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/dimensions.png)

_Outline dimensions of the Battery Plus Service Power Adapter. The official drawing gives 165 × 70 × 30 mm with a ±1 mm tolerance; allow ventilation and cable-bend clearance in addition to the body dimensions. Source: RAKwireless Battery Plus Service Power Adapter datasheet._

A suitable service location is a dry, stable, non-conductive work surface in a ventilated room, away from water, flammable materials, solvents, abrasive dust and strong heat sources. Use a mains outlet with the correct local plug and protective earthing arrangement, and do not daisy-chain extension leads or overload a power strip. If the adapter is used on a metal bench, ensure that the connector and battery terminals cannot accidentally touch the bench or other conductive objects. Keep children and animals away during charging and do not leave an unfamiliar or damaged battery charging unattended.

The adapter is marked **indoor use only**. No IP rating, UV rating, salt-fog resistance or outdoor temperature range is stated. It should not be mounted permanently to a pole, placed in a rain-exposed enclosure, left in a vehicle or used as the final power source for an outdoor Battery Plus installation. For field deployment, the Battery Plus's own solar and installation requirements govern; this adapter belongs in the pre-deployment or workshop phase.

### Compatibility and the RAK9155 Battery Plus boundary

The only compatibility explicitly stated in the reviewed documentation is the RAK9155 Battery Plus. The adapter's output connector matches that product's PV input and the rated output is described in the context of charging and reviving it. This guide does not claim compatibility with other batteries, other RAK products, lead-acid packs, portable power stations, laptops, routers or laboratory loads, even if a connector or voltage appears similar.

| Device or use                                                                | Status in the reviewed adapter documentation | What to do                                                        |
| ---------------------------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------- |
| RAK9155 Battery Plus, PV input                                               | Explicitly intended pairing                  | Confirm model/revision and Battery Plus charging guidance         |
| RAK9155 Battery Plus, other ports                                            | No compatible port is described              | Do not connect to ports not named as PV input                     |
| RAK9155 Battery Plus outdoors                                                | Not supported; adapter is indoor-only        | Use the Battery Plus's approved deployment arrangement            |
| Other RAK batteries or power supplies                                        | Not stated                                   | Ask the manufacturer before connecting                            |
| Generic 19 V laptop or monitor                                               | Not supported                                | Use the correct supply for that equipment                         |
| Solar panel input in parallel with the adapter                               | Not described                                | Do not wire two sources into the input without an approved design |
| Battery Plus with a visibly damaged case, wet connector or swollen enclosure | No safe procedure is provided here           | Isolate and obtain qualified battery-service advice               |

Do not conflate the adapter with the Battery Plus itself. The Battery Plus is the energy-storage and charging product; its installation, battery chemistry, energy capacity, load outputs, protection and deployment rules are described in the separate RAK9155 documentation and the related OpenELAB guide. The adapter is a temporary service input that lets a technician charge or power-cycle the Battery Plus in-house. It does not increase the Battery Plus's capacity, change its load limits, add MPPT tracking or make an outdoor installation weatherproof.

### Preparing the service bench

A repeatable service bench reduces connector damage and missed steps. At minimum, provide a dry and ventilated indoor table, a correctly rated mains outlet, a fire-resistant surface or battery-safe charging area, a clean tray for the Battery Plus, a multimeter if your procedure requires voltage checks, a log sheet, the Battery Plus documentation and a clearly labelled “charging in progress” area. Read the Battery Plus manual before connecting; this adapter page does not replace it.

Check the adapter before every use. Inspect the housing for cracks, heat marks, swelling or contamination; inspect the AC inlet and any detachable cord for damage; inspect the DC cable for cuts, crushed sections or exposed conductors; inspect the LP16-2 connector for bent pins, corrosion, water or burning smell. If anything is abnormal, do not plug it in. Check that the Battery Plus connector is clean and dry and that the battery is in a condition in which charging is permitted by its own manual. A battery that is frozen, wet, swollen, leaking, burned, physically crushed or giving off an unusual smell should not be brought onto the charging bench without specialist assessment.

| Pre-service check   | Pass condition                                               | Action if it fails                                              |
| ------------------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| Mains cord and plug | Correct local type, undamaged, rated for the circuit         | Replace with a suitable cord; do not tape damaged insulation    |
| Adapter housing     | No cracks, heat marks, deformation or liquid                 | Do not energise; isolate and seek service                       |
| DC cable            | No cuts, severe bends, pinch points or exposed wire          | Do not repair with tape for production use                      |
| LP16-2 connector    | Clean, dry, undamaged, keyed and free of debris              | Clean only as permitted; replace if damaged or corroded         |
| Battery condition   | No swelling, leakage, burn marks or moisture                 | Isolate the battery and follow battery safety guidance          |
| Work area           | Dry indoor surface with ventilation and no combustibles      | Move to a suitable area before connecting                       |
| Instructions        | Battery Plus manual and adapter datasheet available          | Stop until the correct procedure is available                   |
| Fire/emergency plan | Suitable battery-charging location and local fire provisions | Do not charge unattended without an appropriate risk assessment |

### Recommended in-house charging and revival workflow

The reviewed RAKwireless material describes what the adapter does but does not publish a step-by-step charging algorithm, a state-of-charge table, a charge-termination indication or a maximum charge duration. The sequence below is therefore a **safe commissioning workflow** built around the documented purpose and standard battery-service practice. It is not presented as a quoted manufacturer procedure. The Battery Plus's own manual and indicators remain authoritative.

#### Step 1 — Read the Battery Plus instructions and define the purpose

Record whether the task is pre-deployment charging, revival after prolonged storage, a maintenance cycle or an evaluation. The source explicitly mentions all four use cases. Do not use a high-current service adapter merely to “wake up” a battery that the Battery Plus manual says must not be charged. Note the Battery Plus model, revision, serial/asset identifier, storage duration, ambient temperature and the reason for service.

#### Step 2 — Inspect the battery and choose a safe location

Place the Battery Plus in the intended service position on a dry, stable and heat-resistant surface. Inspect it for swelling, leakage, corrosion, impact, moisture or damaged connectors. Keep it away from water and combustible material. If the Battery Plus has a heater, heating function or internal environmental limit, follow its manual; the adapter's 0–40 °C operating range is not a statement about the battery's permitted charging temperature.

#### Step 3 — Connect the DC side before energising mains

With the adapter disconnected from AC power, check the LP16-2 connector and the Battery Plus PV input. Align the keying and insert the connector fully without forcing it. Confirm that the adapter's DC cable is not strained and cannot be pulled by a trip hazard. This “connect DC first, apply AC second” order is recommended bench practice: it avoids energising an open connector and gives the technician a chance to verify the mating before mains is present.

#### Step 4 — Confirm polarity and port identity

The official pinout is pin 1 positive and pin 2 negative. If the connector or battery has visible pin markings, verify them against the Battery Plus documentation. Do not use a continuity test on an energised circuit, and do not assume that a similar-looking cable from another product has the same pinout. If the connector orientation or port name is ambiguous, stop and obtain confirmation. Never insert probes into a high-current connector in a way that can bridge the pins.

#### Step 5 — Apply AC and observe the initial response

Connect the adapter to a suitable mains outlet. Observe for unusual noise, smoke, arcing, swelling, a strong odour or rapid overheating. Do not touch the connector pins while powered. Check that the adapter has ventilation and that the cable is clear of heat sources. If the Battery Plus provides a documented charging indication, confirm the expected state. If anything appears abnormal, disconnect AC first, then DC, and isolate the equipment.

#### Step 6 — Monitor the charging period

Stay within sight where practical and monitor cable and connector temperature by observation only if this can be done safely—never touch hot connectors or wet hands to electrical parts. Do not cover the adapter. Keep the Battery Plus and adapter away from papers, solvents, clothing, packaging and other fuels. Monitor elapsed time and Battery Plus status in accordance with its manual. The adapter does not publish a state-of-charge display, a charge-complete signal or a recommended duration, so the Battery Plus's own status method and the task's planned release criteria must govern.

#### Step 7 — End the cycle, remove AC first, then disconnect DC

When the Battery Plus procedure says charging is complete, or when the task's safe time limit or supervisory period expires, switch off and unplug the AC side first. Allow the output to be de-energised, then remove the LP16-2 connector by pulling the connector body—not the cable. Inspect both connectors for heat discolouration, deformation, moisture or arcing marks. Store the adapter only after it has cooled and any surface condensation has cleared.

#### Step 8 — Record the service result and disposition

Log the asset, adapter identity if available, start and end time, ambient conditions, any Battery Plus status or measurement permitted by its manual, any interruptions and the final disposition: “ready for deployment”, “retain for further service”, “investigate” or “remove from service”. A revival attempt that does not result in normal Battery Plus behaviour should be escalated to RAKwireless support or a qualified battery technician, not repeated indefinitely.

### Worked power, input-current and energy calculations

The following calculations are illustrative. RAKwireless publishes the output rating, not the input current, efficiency, power factor, inrush current or exact current-tolerance assignment. Use measured values if you need to size an upstream circuit or estimate energy cost.

| Calculation                        | Assumption                                              | Arithmetic                 | Result                             | Interpretation                                                                       |
| ---------------------------------- | ------------------------------------------------------- | -------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| Nominal output power               | Rated 19.0 V and 9.47 A                                 | 19.0 × 9.47                | 179.93 W                           | Rounds to the nominal 180 W rating                                                   |
| Current −2%                        | ±2% applied to current, as one reading of the datasheet | 9.47 × 0.98                | 9.281 A                            | Illustrative low current bound                                                       |
| Current +2%                        | ±2% applied to current                                  | 9.47 × 1.02                | 9.659 A                            | Illustrative high current bound                                                      |
| Power at those current bounds      | 19.0 V held fixed                                       | 19 × 9.281 to 19 × 9.659   | 176.3 to 183.5 W                   | Do not treat as guaranteed limits; the datasheet's tolerance wording is not detailed |
| Ideal AC current at 100 V          | 180 W, unity power factor, 100% efficiency              | 180 / 100                  | 1.80 A                             | Theoretical lower-bound current, not a design value                                  |
| Ideal AC current at 230 V          | 180 W, unity power factor, 100% efficiency              | 180 / 230                  | 0.78 A                             | Theoretical lower-bound current, not a design value                                  |
| More realistic 100 V case          | 180 W, assumed 90% efficiency and 0.9 power factor      | 180 / (0.9 × 0.9 × 100)    | 2.22 A                             | Labelled assumption showing why the ideal number is not enough                       |
| More realistic 230 V case          | Same assumptions                                        | 180 / (0.9 × 0.9 × 230)    | 0.97 A                             | Use a correctly rated local circuit, not this estimate, for design                   |
| Energy for one hour at full rating | 180 W for 1 h                                           | 0.18 kW × 1 h              | 0.18 kWh                           | Adapter output energy; input energy is higher by losses                              |
| Eight-hour full-power ceiling      | 180 W for 8 h                                           | 0.18 × 8                   | 1.44 kWh                           | Maximum output-energy illustration only; actual charging power may be lower          |
| Illustrative cost at $0.20/kWh     | 0.18 kWh × $0.20                                        | $0.036 per full-power hour | 3.6 cents per hour                 | Tariff and charge power vary; this is not a product specification                    |
| Illustrative heat load             | 90% efficiency assumed                                  | 180 / 0.9 − 180            | 20 W                               | About the level that makes ventilation important; efficiency is not published        |
| MTBF in years                      | 100,000 h at 25 °C                                      | 100,000 / 8,760            | 11.4 years of continuous operation | Reliability statistic at 25 °C, not a warranty                                       |

The AC input current depends on efficiency, power factor, input voltage and load. The datasheet's 100–240 V range means the same adapter can operate on different mains systems, but it does not mean that an arbitrary extension lead, inverter, UPS or generator is suitable. A qualified electrical person should specify the branch circuit and any protective device. Do not interpret the presence of OCP as a substitute for correctly rated premises wiring.

### Charging-time example: why the adapter rating does not determine battery time

The adapter can deliver up to a 180 W-class output, but the Battery Plus controls how much energy it accepts at the PV input and how its cells are charged. The adapter does not publish a charge curve, and the Battery Plus datasheet should be consulted for the real charge limit, battery capacity, voltage window, temperature limits and termination behaviour. A simple approximate relation is:

`charge time ≈ battery energy to be supplied ÷ (charge acceptance power × conversion efficiency)`

This is an energy-balance estimate. It ignores the constant-voltage taper, balancing, heater use, temperature derating, idle consumption and any charge power limit. For illustration only, suppose the Battery Plus's usable energy to be replaced were 640 Wh and the average charge power reaching the cells were 100 W. Then `640 / (100 × 0.9) ≈ 7.1 h`. If the average accepted power were 60 W, the estimate becomes about 11.9 h; at 150 W it becomes about 4.7 h. The point is not to predict a real product time but to show why the 180 W adapter rating is an upper output capability, not a promise that an empty battery will charge in a fixed number of hours. Confirm the actual capacity and charging limits from the current Battery Plus documentation before planning a shift.

| Illustrative accepted charge power | Assumed energy delivered to cells | Assumed conversion efficiency | Approximate time | Caveat                                                        |
| ---------------------------------- | --------------------------------- | ----------------------------- | ---------------- | ------------------------------------------------------------- |
| 60 W                               | 640 Wh                            | 90%                           | 11.9 h           | Slow acceptance, taper or temperature limit possible          |
| 100 W                              | 640 Wh                            | 90%                           | 7.1 h            | Mid-range example only                                        |
| 150 W                              | 640 Wh                            | 90%                           | 4.7 h            | Still below the adapter's 180 W nominal ceiling               |
| 180 W                              | 640 Wh                            | 90%                           | 4.0 h            | Theoretical ceiling; ignores Battery Plus limits and CV taper |

There is no published “minutes to full charge” figure for the service adapter, and no basis for assuming that the Battery Plus accepts the full 9.47 A continuously. If a service plan needs a guaranteed turnaround time, measure the actual input power and Battery Plus charge behaviour under supervised conditions, or obtain the figures from RAKwireless for the exact Battery Plus revision.

### Deployment and service scenarios

#### Pre-deployment preparation of a new Battery Plus

A new or warehoused Battery Plus may be partly charged or may need a top-up before it is taken to a remote site. Use the service adapter in the workshop to bring the Battery Plus to the state required by its deployment procedure, then disconnect the adapter, inspect the connector, record the service event and pack the Battery Plus for transport in accordance with battery-transport rules. Do not leave the service adapter connected as the permanent site power source.

#### Revival after prolonged storage

Prolonged storage can leave a battery below the voltage or state at which the Battery Plus normally wakes. The adapter overview explicitly describes reviving batteries after prolonged storage. Follow the Battery Plus's storage-recovery instructions first; do not apply repeated high-current cycles to a battery that shows low voltage, swelling, heater fault or protection trips. If one supervised revival attempt does not restore normal behaviour, escalate rather than cycling the adapter repeatedly. The reviewed source does not publish a revival time, a minimum recovery voltage or a success criterion.

#### Maintenance power-cycle and evaluation

The overview mentions simulating a full power cycle for maintenance and evaluation. A planned power cycle can be used to exercise the Battery Plus's startup, charger and output behaviour during a bench review. Record what “off” and “on” mean for the specific Battery Plus procedure, wait for the documented discharge or rest interval and do not assume that disconnecting the service adapter alone resets every internal state. The Battery Plus may have capacitors, a heater, a charger controller and a battery-management system whose behaviour must be verified from its own manual.

#### Bench root-cause investigation

When a field complaint says that a Battery Plus will not charge from solar, the service adapter can help separate a solar-source problem from a Battery Plus charging problem. Charge or power the Battery Plus from the adapter in a controlled indoor setting and observe the Battery Plus's documented indicators. If the Battery Plus charges normally from the adapter but not from the solar array, investigate the PV wiring, polarity, irradiance, shading, connector and charge-controller settings before condemning the battery. If it fails from both sources, follow the Battery Plus troubleshooting procedure and involve the manufacturer. This diagnostic value does not imply that the adapter is a solar simulator with programmable I–V curves; the source only describes a 19 V DC service output.

#### Workshop kiosk or repeatable service station

Organisations that prepare many Battery Plus units can set up a dedicated, ventilated service bench with a labelled inlet, a fixed adapter position, cable strain relief and a documented checkout sheet. Do not build an enclosed rack that traps heat or hides the connector. Keep the adapter accessible for inspection and never modify the output cable to create a permanent connector. If multiple adapters are used, label each one and verify that the mains lead and plug are correct for the country.

### Safety, EMC and regulatory considerations

The adapter operates from mains voltage. The output is high current for a small connector. Both facts demand respect. Use the adapter only in a dry indoor environment within 0–40 °C and 5%–95% non-condensing humidity. Do not operate it with wet hands, in rain, near a sink, in a bathroom, in a damp basement or in a dusty metalworking area. Do not open the enclosure: there are no user-serviceable parts described in the reviewed documentation and the primary-side circuit can retain hazardous voltage after disconnection.

Protect the DC connector from short circuits and mechanical damage. Although the adapter lists short-circuit, overcurrent and overvoltage protection, those functions are emergency protections rather than normal operating features. Never connect the output to a short, a reverse-polarity adapter, a different battery, an AC circuit or an unknown load to “test” whether it works. Do not connect a solar panel and the service adapter to the same PV input simultaneously; no parallel-source arrangement is described. Do not work on the mains cord while it is plugged in, and replace a damaged cord rather than repairing it with tape.

Battery charging carries risks that are not eliminated by a protected adapter. Follow the RAK9155 instructions for permitted charge temperature, ventilation, placement, transport, storage and emergency response. Do not charge a frozen, wet, physically damaged, swollen or leaking battery. Do not charge on a carpet, bed, paper stack or inside a closed plastic container. If the Battery Plus becomes hot to the touch, emits smoke or odour, swells, hisses or trips repeatedly, stop, isolate the AC supply if it is safe to do so and follow local battery-fire and emergency procedures. Never use water on an energised electrical fire or on a damaged lithium battery unless emergency guidance specifically permits it.

| Hazard                             | Why it matters                                                  | Control                                                                            |
| ---------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Mains electric shock               | AC primary side and plug/cord are present                       | Dry indoor use, undamaged cord and earthed outlet, no opening the enclosure        |
| High-current DC output             | 19 V at up to 9.47 A can produce heat and arcing                | Correct LP16-2 mating, no shorting, no improvised adapters, inspect connectors     |
| Reverse polarity or wrong port     | Could damage Battery Plus or adapter                            | Verify pin 1 positive, pin 2 negative, and the Battery Plus PV input               |
| Thermal stress                     | 180 W conversion creates heat; battery charging can create heat | Ventilation, no covering, 0–40 °C ambient and Battery Plus temperature limits      |
| Water and condensation             | Indoor-only unit has no published outdoor/ingress rating        | Keep dry, allow cold equipment to equalise, never use in rain or near liquids      |
| Battery fault                      | Swelling, leakage, over-temperature or internal short           | Visual inspection, supervised charging, stop on abnormality, specialist escalation |
| Parasitic load or parallel sources | No such configuration is documented                             | Use only the intended single adapter-to-Battery Plus PV-input connection           |
| Trip hazard and cable damage       | A 1.2 m cable can be pulled or crushed                          | Route away from walkways, use strain relief, disconnect by connector body          |
| EMC in a sensitive lab             | Listed standards describe EMC, but installation conditions vary | Keep away from precision measurement equipment and follow the site EMC plan        |

The EMC list in the datasheet spans EN 55032, EN 55035, FCC Part 15, GB 9254 and several EN 61000 immunity standards. That is useful evidence of conducted/radiated and immunity testing, but it is not a complete product-safety certification list. If the Battery Plus service bench is in a hospital, railway, industrial control room or other regulated environment, check the adapter's regional and sector compliance requirements with the supplier. The listed MTBF is a statistical estimate at 25 °C, not a guarantee that a specific unit will last 100,000 hours, and it does not replace routine inspection.

### Assembly, first use and routine inspection

#### First-use inspection

A first-use checkout should record the adapter identity, any serial or batch label, the AC cord supplied, the connector type, the absence of shipping damage and the date of first use. Confirm the Battery Plus's port marking and pinout. Do not assume that a connector that mechanically fits is the right electrical match. If the adapter is supplied without a mains lead, select a lead with the correct plug and rating for the location; the reviewed pages do not publish lead variants.

#### Recurring inspection schedule

Before each charging session, inspect the housing, AC inlet, cord and LP16-2 connector. After each session, disconnect mains first, inspect for heat marks and contamination, clean the exterior only with a dry cloth and allow the unit to cool before storage. In a busy service environment, inspect the cable for repeated flex damage near the strain relief. At intervals set by the organisation's electrical-safety programme, have a competent person check the mains lead and adapter. The datasheet gives no maintenance interval, so the schedule must be risk-based and at least as strict as the site's portable-appliance testing policy.

| Inspection point   | Method                                               | Reject or escalate if                                            |
| ------------------ | ---------------------------------------------------- | ---------------------------------------------------------------- |
| Housing            | Visual and smell check                               | Cracks, swelling, burning smell, discolouration or liquid        |
| AC inlet/cord      | Visual inspection and gentle tug at the plug         | Loose pins, exposed conductors, tape repairs, heat marks         |
| DC cable           | Visual inspection along its length                   | Cuts, crush damage, sharp kinks, exposed wire                    |
| LP16-2 connector   | Visual inspection only when unpowered                | Bent pins, corrosion, debris, moisture, cracked keyway           |
| Connector warmth   | Observation after a supervised run                   | Persistent excessive heat, deformation or arcing marks           |
| Mains outlet/bench | Check rating and condition                           | Overloaded strip, damaged socket, wet surface, flammable clutter |
| Storage            | Dry, cool, ventilated place                          | Condensation, crushing load, direct sun, water ingress           |
| Documentation      | Confirm manual and Battery Plus guide are accessible | Procedure unknown or revision mismatched                         |

Do not use solvents, compressed air or water inside the adapter. Do not open or repair the primary side. If the unit is dropped, has been wet, has a damaged cable or trips without an obvious load fault, remove it from service and tag it out. A fuse, breaker or protective device that trips during use should not be repeatedly reset without identifying the cause.

### Troubleshooting

| Symptom                                                       | Likely cause                                                                                               | Fix                                                                                                                               |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| No charging indication on the Battery Plus                    | AC not applied, wrong port, connector not fully seated or Battery Plus protection active                   | Disconnect AC first, inspect and reseat the LP16-2 connector, verify the Battery Plus PV input and follow its charging procedure  |
| Adapter does not power                                        | No mains, damaged cord, outlet fault or adapter fault                                                      | Try a known-good outlet, inspect the cord and plug, do not open the adapter; replace if the fault persists                        |
| Connector becomes hot                                         | Poor contact, contamination, damaged contacts, overload or wrong connector                                 | Stop use, unplug AC, allow cooling without touching the pins, inspect and replace damaged parts                                   |
| Battery Plus reports no progress after a long period          | Battery acceptance limit, protection, deep discharge, temperature, charge-complete or a Battery Plus fault | Follow the Battery Plus manual, record the duration and escalate if behaviour is outside its guidance                             |
| Battery Plus discharges while the adapter is connected        | Adapter unplugged or faulted, Battery Plus not accepting input, or a load on the Battery Plus output       | Check AC and connections; remove external loads only as allowed by the Battery Plus procedure                                     |
| Repeated OCP/SCP/OVP trip or adapter shuts down               | Output short, wrong load, connector fault or damaged battery                                               | Isolate, inspect unpowered, do not bypass protection, escalate                                                                    |
| Charging works from the adapter but not from solar            | PV connector, polarity, shading, irradiance, charge-controller setting or solar wiring                     | Check the solar source per the Battery Plus and solar-panel instructions; the adapter is not a solar-array diagnostic substitute  |
| Charging fails from both adapter and solar                    | Battery Plus charging system, protection or battery fault                                                  | Stop repeated attempts, record indicators, contact RAKwireless support or a qualified technician                                  |
| Adapter hot in a closed cabinet                               | Poor ventilation and 180 W-class heat load                                                                 | Move to an open, dry, ventilated indoor location; do not cover or seal it                                                         |
| Condensation on the adapter after moving it from a cold store | Unit below ambient dew point                                                                               | Allow it to dry and reach room temperature before applying AC                                                                     |
| Plug or connector cannot be inserted                          | Wrong connector, damaged keyway or foreign object                                                          | Do not force; inspect unpowered and confirm the Battery Plus port with the documentation                                          |
| Mains breaker trips when connecting                           | Branch-circuit overload, inrush, damaged lead or adapter fault                                             | Use a suitably rated circuit; involve a qualified electrician; take the adapter out of service if a known-good circuit also trips |

### Frequently asked questions

**Is the Battery Plus Service Power Adapter included with the RAK9155 Battery Plus?** The reviewed adapter pages do not publish a packing list, and they describe the adapter as a separate service accessory. Do not assume it is included with a Battery Plus purchase; confirm the contents with the seller or RAKwireless quotation.

**Does the adapter have a SKU?** No SKU is stated in the official overview or datasheet reviewed for this guide. The product is identified by the name “RAK Battery Plus Service Power Adapter” or “Battery Plus Service Power Adapter”. Retailer SKUs can differ, so verify the product name, connector and intended Battery Plus pairing on the invoice.

**Can I use it to charge the Battery Plus in the field from a generator?** The adapter is rated for 100–240 V AC and is intended for in-house charging, but it is not outdoor-rated and the source does not describe generator operation. Use it only in a dry, ventilated indoor environment; if a field generator is proposed, obtain a specific electrical design and confirm the adapter's input compatibility with RAKwireless.

**Can I leave the adapter connected permanently?** The reviewed documentation describes in-house charging, revival and maintenance/evaluation cycles, not continuous outdoor or permanent service. It is a service power adapter. Follow the Battery Plus deployment instructions for normal operation and disconnect the adapter after the service task unless RAKwireless gives a different written procedure.

**Can the adapter charge the Battery Plus faster than a solar panel?** It can provide a controlled high-current output on the bench, but the actual charge power is set by the Battery Plus's charge acceptance and limits. The reviewed datasheet does not publish a charge time or guarantee that the Battery Plus accepts the full 9.47 A. Do not promise a fixed charging duration without measured or manufacturer-supplied data.

**Why is the output 19 V when the Battery Plus is a 12 V-class battery system?** The adapter connects to the Battery Plus PV input, and the Battery Plus contains its own charging circuitry. The 19 V output is the service adapter's PV-input-compatible output, not a direct connection to the cells. Do not connect 19 V directly to a battery terminal or to any other port.

**Is the output polarity the same as a standard DC barrel jack?** The official pinout is pin 1 positive and pin 2 negative, using an LP16-2 connector. That is enough to identify the intended mate, but it is not a universal barrel-jack convention. Always check the Battery Plus port marking and connector keying.

**Does the adapter include a mains cord?** The overview and datasheet show an AC input but do not publish the cord variants or state a full packing list. Confirm with the supplier whether a local mains lead is included. If you supply one, use a correctly rated lead and plug for the destination.

**Can I use another 19 V adapter if the connector fits?** No. Mechanical fit does not establish current capacity, polarity, protection behaviour, voltage accuracy or Battery Plus compatibility. Use the RAK service adapter described by RAKwireless or obtain written confirmation for an alternative.

**What does “MTBF ≥ 100,000 hours at 25 °C” mean?** It is a mean-time-between-failures reliability estimate under a stated temperature. It is not a warranty, a guaranteed minimum lifetime or a prediction for every unit, and it does not cover misuse, moisture, thermal stress, cable damage or battery faults.

**Can I repair the cable or connector?** The reviewed documentation does not describe user-serviceable parts or a replacement connector. Do not cut, splice or tape the high-current output cable. Replace the adapter through the supplier if the cable or connector is damaged.

**Is an unsuccessful revival attempt proof that the Battery Plus is permanently dead?** No. The adapter can support a revival attempt, but success depends on the Battery Plus's condition and protection behaviour. A failed attempt is a reason to stop, record the symptoms and escalate to RAKwireless support or a qualified battery technician, not to repeat unsupervised charge cycles.

### Downloads and technical documents

| Resource                                     | Link                                                                                                      | Purpose                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Battery Plus Service Power Adapter overview  | https://docs.rakwireless.com/product-categories/accessories/battery-plus-service-power-adapter/overview/  | Purpose, features and intended RAK9155 pairing                |
| Battery Plus Service Power Adapter datasheet | https://docs.rakwireless.com/product-categories/accessories/battery-plus-service-power-adapter/datasheet/ | Electrical, environmental, mechanical, connector and EMC data |
| Adapter overview image                       | https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/overview.png       | Product identification                                        |
| AC input interface image                     | https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-input.png    | Mains inlet identification                                    |
| DC output connector image                    | https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/power-output.png   | LP16-2 connector and pinout context                           |
| Dimension drawing                            | https://images.docs.rakwireless.com/accessories/rak-battery-plus-service-power-adapter/dimensions.png     | Clearance and bench planning                                  |
| RAK9155 Battery Plus guide                   | /pages/MBWi78FsGj4nNCg3DzOJ                                                                               | Battery system context, installation and deployment reference |
| RAK 910311 80 W Solar Panel Kit              | /pages/KmegwRnZZIu3KK51mhqA                                                                               | Normal solar-charging context for comparison                  |

### References and validation

This guide is based on the official RAKwireless Battery Plus Service Power Adapter overview and datasheet, the associated product images, and the supplied workbook row. The adapter was not physically connected, charged or tested for this review. The official adapter pages do not publish a SKU, packing list, charge curve, output-voltage tolerance detail, protection trip points, efficiency, ingress rating or standalone user manual. Those omissions are stated explicitly instead of being filled with generic assumptions. All charge-time and input-current values in the worked examples are labelled illustrations and must not be used as guaranteed product performance.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK 910311 80 W Solar Panel Kit](rak-rak910311-solar-panel-for-battery-plus-with-mounting-kit.md) · [RAK920429 12 V 2 A Multi-Plug Power Supply](rak-rak920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md)
