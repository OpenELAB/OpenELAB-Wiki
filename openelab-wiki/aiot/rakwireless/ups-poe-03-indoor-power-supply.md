---
description: >-
  UPS PoE-03 indoor power supply engineering guide for RAK7268 and RAK7289
  gateways and compatible low-voltage loads: official 48 V PoE, 9–12 V and 5 V
  outputs, AC input conflicts, Li-ion protection thr
keywords:
  - UPS PoE-03
  - RAK UPS PoE-03
  - UPS PoE-03 datasheet
  - indoor PoE UPS
  - 48 V PoE power supply
  - RAK7268 UPS
  - RAK7289 UPS
  - RAK gateway backup power
  - PoE injector UPS
  - Li-ion UPS protection
  - 12 V DC UPS output
  - 5 V DC UPS output
  - UPS PoE-03 quickstart
  - RAK Edge Gateway power
  - network gateway battery backup
  - PoE-03 indoor power supply
---

# UPS PoE-03 Indoor Power Supply: 48 V PoE, 12 V and 5 V Backup

{% hint style="info" %}
**Exact model and separation warning:** This page covers the official RAKwireless **UPS PoE-03**, described in the workbook as the **UPS PoE-03 indoor power supply**. Do not merge it with workbook row 5, the **“PoE backup UPS for RAK Edge Gateway,”** which is a separate store-only listing whose description calls the item **“POE-03 Mini UPS.”** The two rows have different identities, descriptions and evidence. Also note a source conflict inside the official UPS PoE-03 pages: the overview and feature list state **100–240 V AC, 50/60 Hz**, while the datasheet interface table and quickstart use **110–240 V AC**. Confirm the exact label and supplied AC cord for the destination market before installation. Battery capacity in Ah or Wh, battery runtime, the PoE standard and the simultaneous full-load rating are **not stated in the reviewed official documentation**.
{% endhint %}

### What the UPS PoE-03 is — and what it is not

The UPS PoE-03 is an indoor power supply and backup unit for PoE-powered equipment, with particular support stated for the RAK7268 indoor gateway and RAK7289 outdoor gateway. It accepts AC mains power, provides a 48 V PoE output on an RJ45 LAN OUT port, and also provides 9–12 V DC and 5 V DC outputs for compatible low-voltage devices. Its documented features include surge protection, voltage regulation, intelligent battery management, adapter capability detection, overcurrent buck regulation, a low-battery warning signal and lithium-ion battery protection.

The product is best understood as a compact inline power and backup accessory. In a normal installation, mains power enters the unit, the gateway connects to the 48 V LAN OUT port, and an upstream network connection enters LAN IN when the gateway's data path is being passed through the unit. If mains power fails, the internal lithium-ion battery is intended to maintain the output for a limited period. The reviewed documentation does not state the battery's capacity, the expected runtime, the exact PoE handshake or the maximum simultaneous power across all outputs, so those values must be obtained from the current label, manual or RAKwireless support before relying on the unit for a specific availability target.

It is **not** an outdoor power supply, a solar charge controller, a 230 V AC inverter, a generator transfer switch, a network router, a LoRaWAN gateway or a lightning protection system for an outdoor installation. The quickstart explicitly warns: **“Do not expose the UPS POE-03 to rain or snow.”** It also says not to use or leave the unit near a fire or heater, not to charge it with an unpaired power adapter, and to keep it out of children's reach.

The 48 V RJ45 port must not be connected to a non-PoE Ethernet port merely because the connector physically fits. The official documentation calls the port **48.0 V DC 0.23 A output (LAN OUT)** and tells the installer to connect the RAK7268 or RAK7289 to it. The reviewed pages do not state whether the port performs an IEEE 802.3af/at detection handshake or applies 48 V in a passive manner. Treat it as a dedicated powered port until RAKwireless or the unit label confirms the PoE standard and pinout. A non-PoE device belongs on a normal Ethernet port, not on this 48 V output.

![UPS PoE-03 indoor power supply product view](https://images.docs.rakwireless.com/accessories/ups-poe-03/1.ups-poe-03.png)

_UPS PoE-03 indoor power supply. The compact enclosure contains the AC input, DC outputs, status indicators and PoE LAN OUT port. Source: RAKwireless UPS PoE-03 overview and datasheet._

### Identity, row 35 versus row 5 and source conflicts

The workbook row for this page is **UPS PoE-03 indoor power supply**. The official RAKwireless product pages use the name **UPS PoE-03** and the download page label **UPSPOE03**. Separately, workbook row 5 describes a **“PoE backup UPS for RAK Edge Gateway”** and the corresponding store text calls it a **“POE-03 Mini UPS.”** Those names are close enough to cause purchasing mistakes, but the reviewed evidence does not establish that they are the same device. Do not use one row's specifications to fill gaps in the other.

| Source or claim                          | Wording                                                   | Procurement or design action                                                        |
| ---------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Workbook row 35                          | UPS PoE-03 indoor power supply                            | Use this as the scope of this page                                                  |
| Official overview and datasheet          | UPS PoE-03                                                | Use this model name when requesting documents and labels                            |
| Official download label                  | UPSPOE03                                                  | Match the download page and product family                                          |
| Workbook row 5                           | PoE backup UPS for RAK Edge Gateway                       | Keep separate; do not merge specifications                                          |
| Store description for row 5              | POE-03 Mini UPS                                           | Confirm whether this is a different SKU before ordering                             |
| Overview / feature list input            | 100–240 V AC, 50–60 Hz                                    | Verify the local label and AC cord                                                  |
| Datasheet interface and quickstart input | 110–240 V AC                                              | Confirm the lower mains limit for the destination market                            |
| Output no-load voltage row               | Appears incomplete or mis-extracted in the reviewed table | Do not rely on that row; use the clearly labelled output ratings and measure a unit |
| Battery capacity and runtime             | Not stated in reviewed official documentation             | Request the battery datasheet or perform a controlled site test                     |
| PoE standard and pairing                 | Not stated in reviewed official documentation             | Do not connect non-PoE equipment; confirm before using active/passive PoE equipment |

### Which power output should be used

The UPS PoE-03 has three families of DC output. They are not interchangeable, and the documentation does not establish that all three can be operated at maximum nameplate current simultaneously.

| Output      | Official rating | Intended role in this guide                                        | Checks before connection                                                                          |
| ----------- | --------------: | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| LAN OUT PoE | 48 V DC, 0.23 A | Powers a compatible PoE gateway such as a RAK7268 or RAK7289       | Confirm the gateway accepts the PoE port's voltage and pinout; do not connect a non-PoE RJ45 port |
| DC output 2 |  9–12 V DC, 3 A | Powers a compatible 12 V-class gateway accessory or other DC load  | Verify polarity, connector size, load current and minimum input voltage                           |
| DC output 3 |   5 V DC, 1.5 A | Powers a compatible 5 V single-board computer, sensor or accessory | Verify polarity, connector size and peak current                                                  |

The LAN IN port is an Ethernet input, not an AC input and not a second PoE output. The quickstart's connection diagrams show the gateway connected to the 48 V LAN OUT port. In a representative installation, the upstream network enters LAN IN and the gateway receives both the network link and the 48 V supply through LAN OUT. However, the reviewed text does not publish a full internal schematic for LAN IN/OUT, so confirm the data path and whether LAN IN is required for the gateway to obtain backhaul in the exact model.

![UPS PoE-03 parts and interface layout](https://images.docs.rakwireless.com/accessories/ups-poe-03/2.parts.png)

_UPS PoE-03 parts layout: status indicators and power switch, AC input, 5 V output, 9–12 V output, LAN IN and the 48 V LAN OUT PoE port. Source: RAKwireless UPS PoE-03 datasheet._

![UPS PoE-03 function diagram](https://images.docs.rakwireless.com/accessories/ups-poe-03/3.function-diagram.png)

_Functional block diagram of the UPS PoE-03 showing the relationship between AC input, battery management, voltage regulation and the DC/PoE outputs. Source: RAKwireless UPS PoE-03 datasheet._

### Official specifications

| Parameter                                    | Official value                                      | Design note                                                        |
| -------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------ |
| Model                                        | UPS PoE-03                                          | Also shown as UPSPOE03 on the download page                        |
| AC input, overview and features              | 100–240 V AC, 50–60 Hz                              | Preserve as the published overview value                           |
| AC input, datasheet interface and quickstart | 110–240 V AC                                        | Flagged conflict; confirm the unit label for 100–110 V regions     |
| AC inlet                                     | US/EU/UK 8 digit-character AC power port            | Quickstart says a power cord is included; confirm plug type        |
| 48 V output                                  | 48.0 V DC, 0.23 A, LAN OUT                          | Dedicated PoE output; standard not stated                          |
| 9–12 V output                                | 9–12 V DC, 3 A                                      | Confirm the load's full input range and connector                  |
| 5 V output                                   | 5 V DC, 1.5 A                                       | Confirm polarity and peak current                                  |
| Average output conversion efficiency         | ≥85%                                                | Use as a planning value, not a guaranteed efficiency at every load |
| LAN ports                                    | LAN IN and LAN OUT (RJ45)                           | LAN OUT is the stated PoE output                                   |
| Dimensions                                   | 105 × 105 × 27.5 mm                                 | Check ventilation and cable bend space                             |
| Net weight                                   | 265 g                                               | Excludes cables and any external lightning protector               |
| Operating position                           | Indoor only                                         | Quickstart warns against rain or snow                              |
| Surge protection                             | Stated feature                                      | Does not replace a site lightning protection system                |
| Voltage regulation                           | Stated feature                                      | Still verify the load's input tolerance                            |
| Battery management                           | Intelligent battery management; Li-ion protections  | Battery chemistry is lithium-ion; capacity is not stated           |
| Indicator LEDs                               | Green power, red charging                           | See LED and switch behaviour below                                 |
| Low-battery behaviour                        | Output shuts down when battery voltage falls to 9 V | No external input: shuts down at 9 V; green LED turns off          |
| Internal protection consumption              | ≤30 µA                                              | Datasheet condition for the protection circuit                     |
| Main-circuit resistance                      | ≤60 mΩ at 4.2 V                                     | Datasheet lithium-battery protection value                         |
| Charge/discharge temperature                 | 0–45 °C                                             | Both charging and discharging working environments                 |
| Storage at 40–60% capacity                   | 30 days at −20 to +45 °C; 90 days at −20 to +35 °C  | Store at partial charge, not fully depleted or fully charged       |

The overview and datasheet describe the unit as a specialist UPS for PoE applications. The feature list also says it supports “intelligent recognition of adapter power capability,” “overcurrent buck regulation,” adjustment of small-current charging based on voltage-drop switching, and a low-battery warning for lithium batteries, an external supply or a lithium-battery supply. These statements describe control behaviour rather than a full electrical schematic. In particular, they do not define the maximum combined output power, the battery capacity or a guaranteed backup time. Any system-level availability design must therefore use a conservative load budget and a controlled discharge test on the exact unit.

### AC input, output and protection calculations

The following worked examples are planning calculations with stated assumptions. They are not manufacturer performance claims. The reviewed documentation gives output ratings and a minimum average conversion efficiency of ≥85%, but it does not give the internal battery capacity, usable energy, chemistry-specific voltage or runtime curve.

#### Example 1 — Output power arithmetic

At the nameplate ratings:

* 48 V × 0.23 A = **11.04 W**.
* 5 V × 1.5 A = **7.5 W**.
* 9 V × 3 A = **27 W**; 12 V × 3 A = **36 W**.

If all three outputs were simultaneously loaded at their maximum nameplate voltages and currents, the arithmetic sum would be **45.54–54.54 W** before conversion losses. That sum is not a published simultaneous rating. The official pages state the outputs separately and do not confirm that the internal converter, battery or thermal design supports all maxima at once. Design one dominant load, such as a gateway, and keep auxiliary loads within a documented margin; confirm the combined-load limit with RAKwireless if the site needs more than one output at high current.

#### Example 2 — AC input current with an assumed efficiency

Suppose the actual combined DC load is 20 W and the converter operates at 85% efficiency. The approximate AC input power is `20 W ÷ 0.85 ≈ 23.5 W`. Ignoring power factor for a first-order estimate, the RMS input current is approximately:

* At 100 V AC: `23.5 W ÷ 100 V ≈ 0.235 A`.
* At 120 V AC: `23.5 W ÷ 120 V ≈ 0.196 A`.
* At 230 V AC: `23.5 W ÷ 230 V ≈ 0.102 A`.

The real current will be higher if the power factor is below 1 and will vary with load, temperature and the actual conversion efficiency. The calculation is useful for checking that the AC outlet and cord are adequate, not for sizing a protective device without the manufacturer's input-current specification and local electrical code. A 20 W DC load is only an example; the UPS PoE-03's own battery capacity and runtime are not stated.

#### Example 3 — PoE output and cable loss

The 48 V output is rated 0.23 A, which is 11.04 W at the port. Suppose a gateway draws 8 W from the PoE port and the Ethernet cable has a loop resistance of 2 Ω. The current is approximately `8 W ÷ 48 V ≈ 0.167 A`, and the resistive drop in the cable is `0.167 A × 2 Ω ≈ 0.33 V`. That is small relative to 48 V, but the powered device sees the cable loss as heat and reduced voltage. For a 20 Ω loop, the same current would drop about 3.3 V and dissipate about 0.56 W in the cable. Use the gateway's documented PoE input range and the cable's actual conductor size; do not assume that a long thin patch cord is lossless.

#### Example 4 — Why runtime cannot be calculated from these pages

Runtime is approximately `usable battery energy (Wh) × converter efficiency ÷ average load (W)`. The reviewed UPS PoE-03 pages state a lithium-ion battery and protection thresholds, but they do **not** publish battery capacity in Ah or Wh, nominal battery voltage, depth of discharge or the DC-DC conversion efficiency at backup operation. Any numerical runtime quoted from those values alone would be invented. If a project requires a specific hold-up time, ask for the battery specification and perform a documented discharge test with the intended gateway, traffic profile, ambient temperature and end-of-life margin.

### LED, switch and low-battery behaviour

| Indicator or control                     | Observed behaviour                                             | Interpretation                                                              |
| ---------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Green LED                                | Device is on                                                   | Normal output-enabled state when mains or battery is present                |
| Red LED                                  | Device is charging                                             | Turns on when charging and automatically turns off when fully charged       |
| Power switch                             | Short press toggles power on or off                            | Confirm the unit is switched on after connecting AC and load                |
| No AC input                              | Output shuts down when battery voltage falls to 9 V            | Backup is exhausted at the documented low-voltage threshold                 |
| Battery below 9 V without external input | Output shuts down; green LED turns off                         | Recharge before reuse and investigate why the battery was deeply discharged |
| Charging LED stays red for a long time   | Battery may be charging, warm or unable to reach full charge   | Check ambient temperature and load; disconnect and seek service if abnormal |
| No LEDs at all                           | No AC, switch off, deeply discharged battery or internal fault | Verify AC, cord, outlet and switch before opening anything                  |

The quickstart does not describe a detailed LED blink code or a user-accessible battery gauge. Treat the red charging LED as a charge-in-progress indication only, not as a state-of-charge percentage. The low-battery warning signal mentioned in the feature list is not expanded into a connector pinout or voltage threshold in the reviewed text; do not assume a relay contact or open-collector output without confirming the hardware revision.

### Lithium-ion protection characteristics

The datasheet publishes the following protection values. They describe the internal battery protection circuit and should not be treated as user-programmable settings.

| Protection                       | Parameter             | Published value | Release or recovery                                          |
| -------------------------------- | --------------------- | --------------- | ------------------------------------------------------------ |
| Overcharge                       | Detection voltage     | 4.25 ±0.05 V    | Release at 4.15 ±0.08 V                                      |
| Overcharge                       | Detection delay       | 700–1,300 ms    | Automatic after voltage falls below release threshold        |
| Over-discharge                   | Detection voltage     | 2.40 ±0.2 V     | Output is disabled at low battery; recharge in range         |
| Over-discharge                   | Detection delay       | 80–170 ms       | Automatic recovery after charging, subject to cell condition |
| Overcurrent                      | Detection voltage     | 0.20 ±0.025 V   | Disconnect the load to release protection                    |
| Overcurrent                      | Protection current    | 3–6 A           | Disconnect the load and remove the cause                     |
| Overcurrent                      | Detection delay       | 8–12 ms         | Fast enough to protect the battery and wiring                |
| Short circuit                    | Detection delay       | ≤12 µs          | Disconnect the short circuit to release                      |
| Main circuit on-state resistance | At 4.2 V cell voltage | ≤60 mΩ          | Low-loss path in the protection circuit                      |
| Internal consumption             | Operation             | ≤30 µA          | Quiescent draw of the protection circuit                     |

These values are consistent with a managed lithium-ion pack, but they do not replace an external fuse, surge protector or correctly rated wiring. The UPS is an indoor unit; protection against a lightning strike on an outdoor Ethernet or power run must be designed separately. The quickstart's RAK7289 instructions explicitly call for an outdoor-type lightning protection device on the gateway side.

### Package contents and what to confirm

The quickstart states that the device comes with a power cord. The reviewed online pages do not publish a complete packing list. Before ordering or scheduling an installation, confirm the following items with the seller.

| Item                                    | Why it matters                                     | Confirm with seller                                         |
| --------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| UPS PoE-03 unit                         | Core product                                       | Model, hardware revision and label                          |
| AC power cord                           | Required for mains input                           | Plug type for US, EU, UK or other destination; cord rating  |
| 9–12 V DC output cable                  | Needed for a 12 V load                             | Connector size, polarity and length                         |
| 5 V DC output cable                     | Needed for a 5 V load                              | Connector size, polarity and length                         |
| Ethernet patch lead                     | Connects LAN OUT to the gateway                    | Length, category and outdoor rating if routed outside       |
| Upstream LAN cable                      | Connects LAN IN if used                            | Whether the exact gateway needs LAN IN for backhaul         |
| Outdoor lightning protector for RAK7289 | Required by the quickstart for the outdoor gateway | Compatibility, mounting and grounding kit                   |
| Mounting hardware                       | Indoor placement and cable strain relief           | Whether any bracket is included                             |
| Battery documentation                   | Needed for runtime planning                        | Capacity, cell type, replacement policy and transport rules |
| Compliance documents                    | Required for many projects                         | Current CE, FCC, RoHS or local approvals for this revision  |

### Installation sequence

The quickstart is intentionally short. The sequence below follows its documented actions and adds safe installation checks. All work should be performed by a competent installer, with the AC circuit isolated before making the AC connection.

#### Step 1 — Plan the indoor location

Place the UPS PoE-03 on a dry, ventilated, stable surface or mount it according to the supplied hardware. Keep it away from rain, snow, sinks, sprinklers, heaters, open flame and children. Confirm that the AC outlet is within cord reach and that the LAN and DC cables can be routed without tension. Leave space around the unit for heat dissipation and for the AC plug to be removed quickly in an emergency.

#### Step 2 — Identify every port before connecting anything

Using the official parts image, identify the AC input, 5 V output, 9–12 V output, LAN IN and 48 V LAN OUT PoE port. Mark the LAN OUT port physically so that nobody later plugs a laptop or non-PoE switch into it. Decide which output the gateway will use. A RAK7268 or RAK7289 is connected to the **48 V DC 0.23 A LAN OUT** port according to the quickstart, not to the 5 V or 9–12 V barrels.

#### Step 3 — Connect the AC power cord with the unit switched off

Plug the 2-pin connector end of the supplied power cord into the UPS PoE-03 AC input port. Connect the plug end to the corresponding AC wall outlet. The quickstart labels this as a 110–240 V AC input; the overview says 100–240 V AC. Verify that the outlet voltage and plug type match the label on the unit before energising. Keep the power switch off while completing the low-voltage connections.

#### Step 4 — Connect the gateway to LAN OUT

Connect the RAK7268 or RAK7289 Ethernet port to the UPS PoE-03 **48 V DC 0.23 A output port (LAN OUT)** using a suitable Ethernet cable. Check that the cable is fully seated and that the gateway's PoE input is compatible with the port. If the gateway requires an upstream network connection, connect the upstream switch or router to **LAN IN** as well, following the site's network design. Do not connect the 48 V port to a non-PoE device.

![UPS PoE-03 connected to a RAK7268 gateway](https://images.docs.rakwireless.com/accessories/ups-poe-03/4.connection1.jpg)

_UPS PoE-03 connection example with a RAK7268 indoor gateway. The gateway connects to the 48 V LAN OUT port. Source: RAKwireless UPS PoE-03 quickstart._

#### Step 5 — Connect any approved 9–12 V or 5 V loads

If the installation uses the DC barrel outputs, verify the connector polarity, diameter and load voltage before mating. The 9–12 V output is rated 3 A and the 5 V output is rated 1.5 A. Do not connect a load that draws more than the rated current, and do not assume the two outputs can both run at maximum current without checking the combined-load limit. Secure the cables so that the plugs cannot be pulled sideways by gravity.

#### Step 6 — Add lightning protection for a RAK7289 outdoor gateway

The quickstart explicitly requires an outdoor-type lightning protection device when the UPS PoE-03 is used with a RAK7289. Mount and earth the protector according to its own instructions, keeping the grounding conductor as short and direct as practical. The UPS PoE-03's internal surge protection does not replace the external protector, a grounded surge arrestor or proper site bonding. Inspect the protector after nearby lightning activity.

![UPS PoE-03 grounding connection for an outdoor gateway installation](https://images.docs.rakwireless.com/accessories/ups-poe-03/6.grounding.jpg)

_Grounding and lightning-protection connection example. An outdoor RAK7289 installation requires an external outdoor-type lightning protection device in addition to the UPS. Source: RAKwireless UPS PoE-03 quickstart._

#### Step 7 — Power on and verify the outputs

Turn on the UPS PoE-03 using the short-press power switch. Confirm the green working indicator illuminates. If AC is connected, confirm the red charging indicator illuminates and observe whether it turns off when the battery reaches full charge. Verify that the gateway starts, obtains Ethernet connectivity and accepts PoE. Measure the 9–12 V and 5 V outputs only with a meter rated for the expected voltage and with the load connected or disconnected according to a safe test plan.

#### Step 8 — Label, photograph and record the installation

Label the LAN OUT cable, the AC circuit breaker or outlet and each DC output cable. Record the unit serial number, hardware revision, firmware if shown, AC voltage, gateway model, output measurements and the date. Photograph the cable routing and the RAK7289 lightning protector. A clear record prevents future technicians from confusing LAN OUT with a normal switch port.

### Commissioning and backup verification

A UPS should be tested before it is relied on. A safe test means controlling the load, protecting data and avoiding an uncontrolled power loss to the site. The reviewed documentation does not publish a formal test procedure, so the following acceptance sequence is an engineering recommendation.

| Test                        | Procedure                                                                            | Acceptance evidence                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| AC input check              | Measure the outlet voltage and confirm the plug and cord                             | Voltage within the unit label range and local supply limits                                     |
| Power-on test               | Switch on with the intended load connected                                           | Green LED on; gateway boots normally                                                            |
| Charging indication         | Confirm the red LED indicates charging                                               | Red LED present during charge and off when full                                                 |
| PoE check                   | Confirm the gateway receives power and network connectivity                          | Gateway boots, link establishes and management is reachable                                     |
| DC output check             | Measure the 9–12 V and 5 V outputs under known load                                  | Within the rated ranges; no excessive drop                                                      |
| Backup transfer             | Open the dedicated AC circuit in a controlled test window                            | Gateway remains powered from battery; no unexpected reboot if the UPS is intended to hold it up |
| Low-battery shutdown        | Where the site permits, observe behaviour as the battery discharges                  | Output drops out near the published 9 V threshold and the green LED turns off                   |
| Recovery                    | Restore AC and confirm charging and normal operation                                 | Red charging LED appears, then turns off at full charge; gateway recovers                       |
| Thermal check               | Operate at the expected ambient temperature and touch-free inspect for abnormal heat | No hotspot, odour, deformation or enclosure damage                                              |
| Grounding check for RAK7289 | Inspect the external lightning protector and earth connection                        | Protector installed, bonded and documented                                                      |

Do not disconnect a live production gateway solely to test the UPS unless the outage is scheduled and the network operator has approved it. Where remote management is available, use a maintenance window and confirm that the gateway reconnects to the LoRaWAN network server after the test. Record the actual hold-up time only if the test includes a measured load and a known battery condition; the reviewed specification does not provide a runtime figure to compare against.

### AC input and power-quality notes

The two AC input statements matter in regions with nominal 100 V or 110 V supplies. The overview and feature list say **100–240 V**, which would include 100 V nominal systems; the datasheet interface table and quickstart say **110–240 V**. Do not assume the lower 100 V boundary is supported unless the unit label or RAKwireless confirms it for the exact revision. In a 100 V region, measure the actual outlet voltage under load and ask the supplier before deployment. In a 230 V region, both statements cover the nominal supply.

The unit includes surge protection and voltage regulation, but these features are not a substitute for a properly sized branch circuit, a residual-current device where required, or a lightning-protection system for outdoor cabling. Keep the AC cord away from water and heat. Do not daisy-chain extension cords or power strips in a way that leaves the UPS cord strained or the outlet inaccessible. If the site experiences frequent mains sags, measure the input waveform and consult an electrical engineer rather than assuming the UPS can correct every power-quality problem.

### Grounding, Ethernet and outdoor gateway safety

The UPS PoE-03 itself is an indoor device. If it powers a RAK7289 outdoor gateway, the Ethernet and power path may leave the building and run to an outdoor enclosure. That path is exposed to lightning-induced surges even when the UPS is indoors. The quickstart's instruction to affix an outdoor-type lightning protection device is therefore essential. Use a protector designed for the Ethernet/PoE service, bond its earth terminal to the building earthing system and keep the grounding lead short and straight.

Do not run a standard indoor Ethernet cable through standing water or expose a non-weatherproof connector to rain. Use an outdoor-rated cable, drip loops and a weatherproof enclosure for any outdoor joint. The lantern-style RAK7289 may have its own grounding and surge requirements; follow the RAK7289 installation guide in addition to the UPS PoE-03 quickstart. If the site has an external antenna, the antenna mast and coaxial entry also need their own bonding and surge protection.

### Deployment scenarios

#### Scenario A — RAK7268 indoor gateway in a small office

A RAK7268 is mounted in an office ceiling void or equipment cupboard. The UPS PoE-03 sits on a shelf beside the upstream switch. The router connects to LAN IN, the gateway connects to LAN OUT, and the UPS AC cord plugs into a dedicated outlet. The design load is the gateway plus Ethernet loss. The installer confirms that the gateway accepts the 48 V PoE output and measures the actual power draw. The UPS provides a short hold-up for a mains interruption, but the router, fibre ONT and building switch must also be backed up if the LoRaWAN network server must remain reachable.

#### Scenario B — RAK7289 outdoor gateway with an indoor UPS and outdoor surge protection

A RAK7289 is mounted outdoors while the UPS PoE-03 remains indoors. The PoE cable passes through a wall gland to the gateway. An outdoor-type lightning protector is fitted and bonded at the building entry. The UPS is protected from rain and snow, the gateway is earthed according to its own installation guide, and the PoE cable has a drip loop. The installer tests the gateway after a simulated mains outage and inspects the protector after the first storm season.

#### Scenario C — Gateway plus a low-voltage auxiliary load

A gateway uses the 48 V PoE port. A small network accessory uses the 5 V, 1.5 A output. The total DC load is calculated with actual current measurements. Because the official pages do not state a simultaneous full-load rating, the installer keeps the combined load below the separate output maxima and requests confirmation from RAKwireless if the auxiliary load is significant. The 9–12 V output is left unused. This avoids assuming that the arithmetic sum of all three outputs is continuously available.

#### Scenario D — Temporary event or mobile cabinet

A temporary event network uses a RAK7268 in a dry cabinet. The UPS PoE-03 is placed on a ventilated shelf with the AC cord accessible. The operator labels the LAN OUT port, keeps drinks and rain away from the unit and checks the LEDs before each event day. Because the unit is indoor-only, it is not mounted on a pole or left in an open trailer. After the event, the battery is allowed to charge fully and the unit is stored cool and dry at 40–60% capacity.

#### Scenario E — Maintenance replacement without downtime confusion

An operator replaces a failed UPS PoE-03 but first verifies that the new unit has the same model, AC input label and port layout. The LAN OUT and LAN IN cables are labelled to prevent reversal. The gateway is placed in a maintenance window, the new unit is connected with the switch off, and the backup transfer test is repeated. The old battery is returned through the proper lithium-battery recycling stream rather than placed in general waste.

### Acceptance testing and performance baseline

| Baseline item        | Record                                                  | Why it matters                                              |
| -------------------- | ------------------------------------------------------- | ----------------------------------------------------------- |
| Site and date        | Building, room, rack or shelf, commissioning date       | Reproducible maintenance record                             |
| UPS identity         | Serial, model, hardware revision, label photo           | Distinguishes UPS PoE-03 from the separate Mini UPS listing |
| AC supply            | Outlet voltage, plug type, circuit breaker              | Verifies the 100–240 versus 110–240 question in practice    |
| Gateway load         | Model, PoE input rating, measured or estimated power    | Confirms the 48 V 0.23 A output is adequate                 |
| Auxiliary loads      | 5 V and 9–12 V device, measured current                 | Checks combined loading and thermal margin                  |
| Output readings      | 48 V PoE, 9–12 V, 5 V measured under load               | Detects a failing converter or bad cable                    |
| LED state            | Green power, red charging, charging complete            | Simple field diagnostic baseline                            |
| Backup test          | Date, load, duration and observed shutdown voltage      | Only real evidence of hold-up behaviour                     |
| Lightning protection | Outdoor protector model, earth bond and inspection date | Required for RAK7289 and critical for outdoor sites         |
| Network recovery     | Gateway reachable after AC restoration                  | Confirms the gateway reconnects and the backhaul is healthy |

### Maintenance and storage

The official note says that if the UPS PoE-03 is not used for an extended period, it should be fully charged and stored in a cool, dry place, and charged once every **3–5 months**. For storage at 40–60% capacity, the datasheet lists 30 days at −20 to +45 °C and 90 days at −20 to +35 °C. Low-temperature environments reduce discharge capacity. These statements are different from a deployment recommendation: a battery stored for months at 40–60% should be checked periodically, while a unit taken out of service should be charged before storage and topped up every few months.

| Interval                        | Task                                                                             | Record                                    |
| ------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------- |
| Monthly                         | Inspect LEDs, enclosure, cables and ventilation; note any abnormal heat or odour | Visual log and LED state                  |
| Quarterly                       | Confirm the gateway's power and network status after any mains disturbance       | Gateway event log and UPS LED observation |
| Every 3–5 months during storage | Recharge an unused unit and return it to a suitable storage state                | Storage log and charge date               |
| Every 6–12 months               | Inspect the AC cord, plugs, PoE cable and outdoor lightning protector            | Photographs and replacement notes         |
| After a storm                   | Check the protector, earthing and Ethernet cable entry                           | Incident record                           |
| At end of life                  | Recycle the lithium-ion battery through a professional service                   | Asset disposal record                     |

Do not open the enclosure, replace the battery with an unapproved pack or use an unpaired AC adapter. The quickstart specifically warns against charging with an unpaired power adapter. Keep the unit away from heat sources and children. If the enclosure is deformed, discoloured, hot, smoking or emitting an odour, stop using it, disconnect AC only if it is safe to do so, and contact a qualified service organisation.

### Troubleshooting

| Symptom                                     | Likely cause                                                                        | Fix                                                                                             |
| ------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| No green LED and no gateway power           | AC outlet dead, cord loose, switch off or battery deeply discharged                 | Check the outlet, cord, switch and AC label; connect a known-good supply and allow charging     |
| Green LED on but gateway does not boot      | LAN OUT not connected, PoE incompatibility or bad Ethernet cable                    | Reseat the cable, test with a known compatible gateway and verify the PoE port's documented use |
| Red LED never turns off                     | Battery still charging, warm ambient, load preventing full charge or ageing battery | Confirm charge time, improve ventilation, reduce load and seek service if it never completes    |
| Gateway drops immediately on AC loss        | Battery discharged, low-battery cutoff reached or converter overload                | Check for active red charging LED, reduce load and run a controlled backup test                 |
| Output shuts down at 9 V                    | Documented low-battery threshold                                                    | Restore AC, recharge, and investigate why the site lost mains for so long                       |
| 5 V or 9–12 V load does not power           | Wrong output selected, barrel polarity/size mismatch or overcurrent                 | Verify the output label, connector polarity and load current before reconnecting                |
| 12 V output sags under load                 | Cable loss, excessive load or converter current limit                               | Measure at the UPS output and at the load; shorten the cable or reduce load                     |
| LAN link fails but power works              | LAN IN/LAN OUT cabling, upstream switch or gateway configuration                    | Check the data path, cable category and link LEDs; keep LAN OUT and LAN IN clearly labelled     |
| Unit is hot or smells unusual               | Blocked ventilation, overload, high ambient or battery fault                        | Switch off if safe, disconnect AC, move to ventilation and seek service                         |
| RAK7289 fails after a storm                 | Missing or damaged external lightning protector or earth bond                       | Inspect and replace the protector; check gateway, Ethernet and grounding                        |
| UPS cannot be found in a procurement system | Name confusion with row 5 “POE-03 Mini UPS”                                         | Use the exact UPS PoE-03 official documentation and separate the two listings                   |
| A 100 V site is questionable                | Source conflict between 100–240 and 110–240 V                                       | Confirm the label and RAKwireless support before connecting                                     |

### Frequently asked questions

**Is UPS PoE-03 the same as the “POE-03 Mini UPS” in the store listing?** Not established by the reviewed sources. UPS PoE-03 is the official RAKwireless product documented here. The store-only PoE backup UPS row is a separate workbook item whose description uses the “POE-03 Mini UPS” name. Confirm the manufacturer label before treating them as equivalent.

**What is the AC input voltage?** The overview and feature list say 100–240 V AC, 50–60 Hz. The datasheet interface table and quickstart say 110–240 V AC. Use the unit label and confirm the lower limit for 100 V regions.

**What outputs does it provide?** 48 V DC at 0.23 A on LAN OUT, 9–12 V DC at 3 A, and 5 V DC at 1.5 A. The 48 V port is the one the quickstart uses for RAK7268 and RAK7289 gateways.

**Does it support the RAK7268 and RAK7289?** The overview and quickstart state support for both. For the RAK7289, the quickstart additionally requires an outdoor-type lightning protection device.

**Can I use it outdoors?** No. The quickstart says not to expose it to rain or snow. Keep it indoors or inside a suitably protected enclosure that maintains the unit's indoor environmental limits.

**How long will it run a gateway during an outage?** The reviewed official pages do not state battery capacity, usable energy or runtime. You cannot calculate a defensible runtime from the published data alone. Ask RAKwireless for the battery specification and perform a measured discharge test with the intended gateway.

**What is the PoE standard?** Not stated in the reviewed official documentation. The port is labelled 48 V DC 0.23 A LAN OUT. Do not connect a non-PoE RJ45 port, and confirm active versus passive behaviour before using it with third-party equipment.

**Can all three outputs run at maximum current simultaneously?** The pages list each output separately but do not confirm a simultaneous full-load rating. At the 9 V end the separate maxima sum to 27 W + 7.5 W + 11.04 W = 45.54 W; at 12 V they sum to 36 W + 7.5 W + 11.04 W = 54.54 W. That is not a published combined rating. Confirm combined loading with RAKwireless if the loads are significant.

**Can I connect a non-PoE laptop to LAN OUT?** No. The port is a 48 V powered output. A laptop or non-PoE switch should connect to a normal Ethernet port, not LAN OUT.

**What happens when the battery reaches 9 V?** With no external input, the output shuts down and the green LED turns off. Recharge before continuing to use the unit.

**What are the protection thresholds?** The datasheet lists overcharge 4.25 ±0.05 V, over-discharge 2.40 ±0.2 V, overcurrent 3–6 A and short-circuit delay ≤12 µs. These are internal protection characteristics, not adjustable settings.

**Can I use an unpaired power adapter?** The quickstart explicitly warns not to charge with an unpaired power adapter. Use the supplied or approved AC cord and input.

**How should I store it?** For extended storage, charge fully, store in a cool dry place and recharge every 3–5 months. For the datasheet storage test, 40–60% capacity is listed for 30 days at −20 to +45 °C or 90 days at −20 to +35 °C.

**Does internal surge protection remove the need for a lightning protector?** No. The quickstart still calls for an outdoor-type lightning protection device for the RAK7289. Internal surge protection is not a substitute for an external protector and earth bonding.

**Can I use the low-battery warning output with a PLC?** The reviewed pages mention a low-battery warning signal but do not publish its connector, polarity, voltage or current rating. Do not assume it is a dry contact until RAKwireless confirms the interface for the exact hardware revision.

**Is the unit suitable for a 12 V-only gateway?** Use the 9–12 V, 3 A output only if the gateway's input range covers the output and the barrel connector matches. The 48 V LAN OUT port is intended for PoE-powered gateways.

### Downloads and technical documents

| Resource                         | Link                                                                               | Purpose                                                                                     |
| -------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| UPS PoE-03 product overview      | https://docs.rakwireless.com/product-categories/accessories/ups-poe-03/overview/   | Features, outputs, dimensions and support statement                                         |
| UPS PoE-03 datasheet             | https://docs.rakwireless.com/product-categories/accessories/ups-poe-03/datasheet/  | Interface table, LEDs, protection thresholds and storage                                    |
| UPS PoE-03 quickstart            | https://docs.rakwireless.com/product-categories/accessories/ups-poe-03/quickstart/ | AC connection, RAK7268 and RAK7289 connection sequence and lightning-protection instruction |
| Product view                     | https://images.docs.rakwireless.com/accessories/ups-poe-03/1.ups-poe-03.png        | Product appearance                                                                          |
| Parts diagram                    | https://images.docs.rakwireless.com/accessories/ups-poe-03/2.parts.png             | Port and indicator identification                                                           |
| Function diagram                 | https://images.docs.rakwireless.com/accessories/ups-poe-03/3.function-diagram.png  | System relationship                                                                         |
| RAK7268 connection               | https://images.docs.rakwireless.com/accessories/ups-poe-03/4.connection1.jpg       | Indoor gateway wiring example                                                               |
| Grounding example                | https://images.docs.rakwireless.com/accessories/ups-poe-03/6.grounding.jpg         | Outdoor gateway lightning-protection context                                                |
| RAK7268CV2 product documentation | https://docs.rakwireless.com/product-categories/wisgate/rak7268/overview/          | Gateway-side power and installation context                                                 |
| RAK7289 product documentation    | https://docs.rakwireless.com/product-categories/wisgate/rak7289/overview/          | Outdoor gateway-side installation context                                                   |

### References and validation

This review used the official RAKwireless UPS PoE-03 overview, datasheet and quickstart pages, the accompanying part and connection images, and the workbook's row 35 identity. The separate row 5 PoE backup UPS and its store-only “POE-03 Mini UPS” wording were excluded from the technical specification of this page and called out as an identity conflict. No UPS PoE-03 hardware was powered, charged, discharged, opened or tested. The reviewed sources do not publish battery capacity, runtime, the exact PoE standard, a complete packing list or a simultaneous combined-load rating. The AC input conflict and the incomplete output no-load voltage table are preserved as caveats rather than resolved by assumption.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK7590 Field Tester Pad](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK2470 Outdoor RS485 Modbus to LoRaWAN Converter](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md)
