---
keywords:
  - RAK920299
  - RAK920299 extension cable
  - RAK-920299
  - RAK Sensor Hub extension cable
  - RAK2560 extension cable
  - RAK2560 Sensor Hub SP11
  - SP11 extension cable 2m
  - 5-core RVV AWG24
  - RAK Sensor Probe IO wiring
  - RAK2560 Probe IO power
  - Sensor Hub daisy chain cable
  - RAK Sensor Hub accessories
  - waterproof sensor extension cable
  - RAK2560 splitter cable
  - Probe IO external 12V power
  - SP11 one-wire UART pinout
description: >-
  RAK920299 Extension Cable 2 m guide for the RAK2560 Sensor Hub ecosystem: SKU
  reconciliation, SP11 pinout, 5-core RVV AWG24 construction, Probe IO power,
  direct and splitter topology, daisy-chain plan
---

# RAK920299 Extension Cable 2 m: RAK2560 Hub SP11 Wiring and Field Installation

{% hint style="info" %}
**Exact model and source reconciliation:** OpenELAB and the IoT-Shop listing identify this accessory as the **RAK920299** or **RAK-920299 Extension Cable 2 m**. The only primary RAKwireless listing located for this review is the **Sensor Hub Accessories** collection, store SKU **920298**, where the “Extension Cable / 2 Meters” variant is priced at USD 14.90. RAKwireless publishes **no standalone manual, datasheet or product page** for a part numbered 920299. The identification therefore rests on the matching 2 m length and matching description — a 5-core RVV AWG24 outdoor cable with waterproof industrial connectors for the RAK2560 Sensor Hub ecosystem — and not on a manufacturer-published 920299-to-920298 cross-reference. Confirm the SKU, length and quantity with the seller before procurement.

The market listing says several extensions may be connected to lengthen a cable, but RAKwireless publishes **no maximum number of extensions, no maximum total length, no current rating and no end-to-end voltage-drop specification** for the chain. This guide distinguishes official statements from engineering calculations. Any numerical resistance, drop or link example below is an explicit illustration, not a RAKwireless limit.
{% endhint %}

### Product overview

The RAK920299 is a two-metre passive extension lead for the wiring between a **RAK2560 WisNode Sensor Hub** and a compatible **Sensor Probe** or **Sensor Probe IO**. It does not sense anything, transmit radio signals, repeat a protocol or contain electronics. Its job is to carry the Hub's five SP11-listed conductors farther from the enclosure so that the sensing point can be placed where the measurement is representative and the Hub can remain where power, radio coverage and physical protection are available.

RAKwireless describes the Sensor Hub as a modular environmental-monitoring platform with pluggable probes and support for third-party sensors through Probe IO. The Hub itself has two SP11 ports, each with a five-pin interface, and is normally mounted above the measurement point. A stock Probe IO has a one-metre cable; the one-metre and two-metre extension variants give installers additional reach, while splitter and extension accessories allow the topology to grow. The two-metre RAK920299 is therefore a **placement accessory**, not a separate sensor or network device.

![RAKwireless Sensor Hub extension cable, two-metre variant](https://store.rakwireless.com/cdn/shop/products/ProbeExtensionCable_dadb2956-77d2-4989-8ce6-0b6bd5f1caa0_1200x1200.png?v=1666268866)

\_Official store image of the Sensor Hub Probe extension cable. The RAKwireless accessories collection lists this as the “Extension Cable / 2 Meters” variant under collection SKU 920298; the retailer using SKU RAK-920299 describes the same two-metre, five-core RVV AWG24 assembly. Source: RAKwireless Sensor Hub Accessories store listing. \_

The practical value of an extension is easy to underestimate. Moving a Hub does not move the water, soil, tank wall or machine it monitors. Moving only the Probe and its interface is usually cheaper and less disruptive: the Hub can stay on a pole near the top of a tank, inside a service cabinet, under a roof edge or in a radio-friendly position, while the Probe reaches the process connection. The trade-off is equally physical: every extra metre and every mated connector adds a possible fault point, carries supply current through more conductor, and has to survive water, ultraviolet light, vibration, animals and people.

### Specifications and construction

| Attribute               | Official or retailer-stated value                                                                    | Practical meaning                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Commercial identity     | RAK920299 / RAK-920299; RAKwireless collection variant “Extension Cable / 2 Meters” under SKU 920298 | Resolve the SKU conflict before ordering; inspect the delivered length and connectors           |
| Length                  | 2 m                                                                                                  | Nominal assembly length; no dimensional tolerance is published                                  |
| Cable construction      | 5-core RVV, AWG24, outdoor cable                                                                     | Five insulated conductors in an outdoor sheath; not a generic mains or Ethernet cable           |
| Connector system        | Waterproof industrial connectors that seal around the pins                                           | The extension uses the Sensor Hub ecosystem connector; SP11 at the Hub is separately rated IP67 |
| Ecosystem compatibility | RAK2560 Sensor Hub accessories; Probe/IO to Hub direct or with Splitter Cable                        | Designed for the five-pin sensor interface, not for arbitrary M12 or RJ45 equipment             |
| Chaining                | Multiple extensions can be attached according to the store description                               | No official maximum count, total length, current or voltage-drop limit is given                 |
| Environmental claim     | Outdoor cable and waterproof connectors; RoHS compliant                                              | Suitable for an outdoor route, subject to the unspecified installation limits discussed below   |
| Electronics             | None                                                                                                 | Forwards power and one-wire UART signals; no address, firmware, LED or configuration            |
| Package quantity        | Retail listings describe the cable as one item                                                       | Confirm pack quantity on the order because no manufacturer package list exists                  |

### SKU, ordering and source-conflict resolution

Three labels are encountered for this accessory:

| Source                             | Label used                                                                                    | What that source actually establishes                                                                            |
| ---------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| OpenELAB catalogue / product title | RAK920299 Extension Cable 2 m                                                                 | The catalogue name this guide is written to document                                                             |
| IoT-Shop listing                   | RAK 920299 Extension Cable 2m; SKU RAK-920299; EUR 16.54 including 19% VAT                    | A retailer identifies a 2 m, 5-core RVV AWG24 cable with the same functional description                         |
| RAKwireless store                  | Sensor Hub Accessories; collection SKU 920298; option “Extension Cable / 2 Meters”; USD 14.90 | The nearest primary-source variant, sold as part of an accessory collection rather than as a standalone SKU page |

There are two legitimate readings. The first SKU may be a collection-level identifier while RAK-920299 is a distributor or option identifier for the two-metre cable. The second is that catalogue, store and retailer identifiers belong to closely related regional or lifecycle listings that have not been cross-referenced in public documentation. Neither reading can be proven from the available pages. What can be verified is that the length, conductor construction, five-core count, connector environment and intended Probe/IO use match.

For procurement, request four confirmations in writing: the exact connector family and gender at each end, nominal length, pack quantity, and the seller's compatibility statement for the RAK2560 Sensor Hub and Probe IO. Check the delivered assembly against the order before installation. A two-metre non-keyed or M12 cable should not be forced onto an SP11 port even if the seller described it loosely as an “extension”.

Price is not validation. The EUR listing includes 19% VAT, while the RAKwireless USD price was shown before tax and shipping; exchange rate, regional duty and distributor margin also differ. Use price only as a clue, not as evidence that two SKUs are identical.

### What this cable is — and what it is not

The word “five-pin” often causes the wrong accessory to be ordered. The Sensor Hub interface is an **SP11** connector, with a specific pin assignment and keying. It is not a generic five-pin M12, a USB cable, an Ethernet cable or a PoE lead.

| Alternative people sometimes expect      | Why the RAK920299 is not that                                                                                                                           | Consequence                                                                                       |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Ethernet / RJ45                          | SP11 is a sealed sensor interface with power, ground, reserved, a probe supply and one-wire UART                                                        | It cannot make an Ethernet link; do not crimp RJ45 onto it                                        |
| PoE                                      | The system uses a 12 V Sensor Hub supply, not IEEE 802.3af/at PoE negotiated by Ethernet PHYs                                                           | Do not inject PoE; equipment damage is possible                                                   |
| Generic 5-pin M12                        | The task identifies SP11 keying and a Hub IP67 circular connector; M12 has its own coding, thread and pin conventions                                   | A physically close-fitting M12 part can have the wrong pinout and destroy the seal or electronics |
| RS-485 fieldbus lead                     | The Hub-to-Probe interface carries one-wire UART plus probe power and Vin/GND; RS-485 variants are handled inside Probe IO's separate sensor connectors | Do not assume A/B polarity or use it as an RS-485 trunk                                           |
| Dallas/Maxim “1-Wire”                    | RAKwireless calls pin 5 “One-wire UART”; that is a single-data-wire UART arrangement, not the timing and addressing scheme of Dallas 1-Wire             | Do not attach DS18B20-style parts directly or probe GPIO in that assumption                       |
| A complete Probe IO or sensor            | It has no transducer, ADC, radio or protocol conversion                                                                                                 | The Probe/Probe IO, Hub and power source are still required                                       |
| An active repeater or signal conditioner | It is a passive multi-conductor assembly                                                                                                                | Its only signal conditioning is the quality of its connection and routing                         |

The extension should be treated as part of the sealed wiring system. Every open end must mate with the intended counterpart. Do not cut, splice, solder or leave unused conductors exposed in the field. The store describes the connectors as industrial-grade and sealed around the pins, but there is no published field-repair procedure or replacement-contact kit.

### System architecture and where the extension belongs

The RAK2560 Hub has **two SP11 ports**. Both carry the same five-pin definition. Each port can serve the Sensor Hub ecosystem according to its configuration; splitters can branch a port to more than one Probe/Probe IO, and extension cables add distance. The extension never changes logical addressing or channel identity. It only increases the physical cable path.

![RAK2560 Sensor Hub connection schematics showing two SP11 ports](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/connection-schematics.png)

_RAK2560 Sensor Hub connection schematic from the official datasheet. The Hub provides two SP11 ports; the extension adds cable between the Hub, splitter, Probe or Probe IO without adding a logical device. Source: RAKwireless RAK2560 Hub datasheet._

Three valid topologies are commonly used:

1. **Direct hub-to-probe:** Hub SP11 → 2 m extension → stock Probe or Probe IO cable. This adds reach to one channel and adds one mated connection pair.
2. **Hub-to-splitter-to-probes:** Hub SP11 → extension → Splitter Cable → Probe/Probe IO branches. This moves the branch point away from the Hub. Each branch still returns to the same electrical port, so the splitter, not the extension, determines branching.
3. **Chained extensions:** Hub SP11 → extension → extension → Probe/Probe IO, optionally followed by a splitter. The store description permits attaching more extensions, but the installer owns the mechanical support and electrical verification of every added joint.

A daisy chain means the same five conductors and interfaces are carried through successive segments. A splitter means one physical segment carries the combined branch communications before branching. Neither arrangement creates extra Hub ports, isolates a short circuit, boosts power or regenerates UART. A damaged connector or wet joint in an upstream shared segment can therefore take out every probe behind it. Design for access to every joint rather than burying a chain where its condition cannot be inspected.

![RAK2560 Probe IO SP11 connector and strain relief](https://images.docs.rakwireless.com/wisnode/rak2560/io-datasheet/sensor-hub-connector.png)

_RAK2560 Sensor Probe IO connector on the Hub side. The Probe IO has a fixed 100 cm cable and is designed around the same five-pin SP11 arrangement, so the extension is inserted in the cable path rather than replacing the Probe IO's own lead. Source: RAKwireless Probe IO datasheet._

The Probe IO already has a fixed one-metre cable. A two-metre extension therefore produces a nominal **3 m** cable route from Hub connector to Probe IO, before accounting for bend allowances and service loops. With an additional two-metre extension it becomes a nominal **5 m** route. Those sums describe cable length, not a validated maximum system reach.

### SP11 connector construction, keying and pinout

The Hub's SP11 port is a circular, keyed, locking connector rated **IP67** in the official Hub datasheet. The store states that the extension's industrial connectors make a waterproof seal around the pins. Those are related but not interchangeable claims: IP67 is stated for the Hub connector, while the full ingress rating of an arbitrarily assembled chain of extension joints is not published.

The interface has visible **white alignment dots**, a keyed shell and a threaded locking nut. Correct mating is a three-part action: align the dots, key the shells so the connector seats straight, then tighten the locking nut by hand. Never rotate the cable body to force the plug, cross-thread the nut or pull the lead to check retention. Inspect the mating faces and seals in good light; a speck of grit, bent contact or damaged O-ring defeats the mechanical effort around it.

![RAK2560 Sensor Hub SP11 pin definition](https://images.docs.rakwireless.com/wisnode/rak2560/hub-datasheet/pin-definition.png)

_RAK2560 Sensor Hub SP11 pin definition. Pin 3 is reserved, pin 4 carries the probe supply and pin 5 carries one-wire UART. Source: RAKwireless RAK2560 Hub datasheet._

| Pin | Official name | Direction at the Hub            | Documented function                                  | Installation note                                                                                         |
| --: | ------------- | ------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
|   1 | Vin           | Power input / pass-through path | 12 VDC supply; input range 5–16 V                    | Used for Hub power and as the external supply path when a powered Probe IO configuration requires it      |
|   2 | GND           | Ground                          | Common return                                        | Must remain continuous through every extension and splitter                                               |
|   3 | Reserved      | I/O                             | Not defined; reserved for future use                 | Do not use it for a custom load, jumper or auxiliary signal                                               |
|   4 | Vcc\_Probe    | Power output from Hub           | Probe supply: 3.3 V support mode; 3.4 V battery mode | Probe IO is specified to receive 3.4–3.6 V from the Hub on this pin; never inject an external supply here |
|   5 | One-wire UART | Bidirectional I/O               | Communication with the Probe/Probe IO                | Sensitive to open joints and contamination; keep every mated pair clean and locked                        |

The Probe IO datasheet repeats the same connector-side pin table: pin 1 Vin with a 5–16 V range, pin 2 GND, pin 3 reserved, pin 4 Vcc\_Probe and pin 5 one-wire UART. Its power section adds an important qualification: the Probe IO must be supplied through **3.4–3.6 V on SP11 pin 4 from the Hub**. The Hub input is therefore powered from an external 12 V source through its own supply arrangement, and the Hub generates the probe rail. The Probe IO's sensor-side excitation outputs are separate from this Hub-to-Probe interface.

This creates a firm design rule: **whenever a Probe IO is part of the installation, provide the external 12 VDC supply required by the official Probe IO and water-level documentation. Do not plan to run that configuration from Hub batteries alone.** The extension is part of the cable path for pin 1 and pin 2 when that supply is distributed through the SP11 ecosystem, so connector continuity and voltage at the far end matter. It does not generate 3.4 V, regulate 12 V or protect against reverse polarity.

### Power path and an illustrative voltage-drop calculation

The conductors are stated as **AWG24**, which is a wire gauge, not a current rating for the complete assembly. RAKwireless publishes no conductor material, stranding, temperature derating, connector contact resistance or maximum current for this extension. Those unknowns prevent a manufacturer-compliant voltage-drop guarantee. They do not prevent a transparent estimate.

For the calculation below, assume:

* each conductor is solid-equivalent annealed copper with a nominal resistance near **84.2 mΩ per metre at 20 °C**, a standard AWG24 reference value used only for this example;
* the conductor resistance is the same on the positive and return paths, and connectors, splices and temperature rise are initially omitted;
* a load draws a steady current that returns on a second conductor in the same cable. The supply loop therefore has twice the one-way cable length;
* the DC source is 12.0 V at the Hub end and the allowable drop must be set by the actual far-end device specification, not by this guide;
* no claim is made that the chosen example currents are approved for the cable. They illustrate scaling only.

For one 2 m extension, the one-way resistance of one conductor is approximately `2 m × 0.0842 Ω/m = 0.1684 Ω`. Using supply and return in the same two-metre segment gives a loop resistance of approximately `2 × 0.1684 Ω = 0.3368 Ω`. Ohm's law then gives the following illustrative drops before connector and joint resistance:

| Example load current | Estimated drop per 2 m extension | Far-end voltage from a 12.00 V source | Fractional drop | Example power dissipated in the cable |
| -------------------: | -------------------------------: | ------------------------------------: | --------------: | ------------------------------------: |
|                10 mA |                           3.4 mV |                              11.997 V |          0.028% |                               0.03 mW |
|                50 mA |                          16.8 mV |                              11.983 V |          0.140% |                               0.84 mW |
|               100 mA |                          33.7 mV |                              11.966 V |          0.281% |                               3.37 mW |
|               250 mA |                          84.2 mV |                              11.916 V |          0.702% |                               21.1 mW |

The arithmetic is `Vdrop = I × Rloop` and `P = I² × Rloop`. It leads to a useful conclusion rather than a rating: at low probe currents a single extension is electrically small, but the allowed current is not established by this table. The Hub's probe rail and the sensors' power demands must come from the official device datasheets and configuration. The 12 V rail may be used for a powered Probe IO arrangement, but the Probe IO's own sensor output current limits remain controlling.

Now add three extensions in series. The one-way length is 6 m, so the conductor loop is 12 m and its estimated copper resistance is `12 × 0.0842 = 1.0104 Ω`. There are also four mated connector interfaces in a Hub → extension → extension → extension → Probe chain if both the stock lead and every unique joint are counted. Because contact resistance is unpublished, suppose — purely for sensitivity analysis — that each mated interface contributes **20 mΩ** across the two power contacts. Four interfaces add 0.08 Ω, giving a working estimate near **1.09 Ω**.

| Chain assumption     | One-way copper length | Copper loop estimate |   Assumed joint allowance | Working loop estimate |      Drop at 100 mA |
| -------------------- | --------------------: | -------------------: | ------------------------: | --------------------: | ------------------: |
| One 2 m extension    |                   2 m |              0.337 Ω |              Not included |               0.337 Ω |             33.7 mV |
| Two 2 m extensions   |                   4 m |              0.674 Ω |       Sensitive case only |   0.674 Ω plus joints | 67.4 mV plus joints |
| Three 2 m extensions |                   6 m |              1.010 Ω |  4 joints × 20 mΩ = 80 mΩ |               1.090 Ω |              109 mV |
| Six 2 m extensions   |                  12 m |              2.021 Ω | 7 joints × 20 mΩ = 140 mΩ |               2.161 Ω |              216 mV |

The joint allowance is an explicit assumption, not an official contact figure; real contacts can be far better when new and far worse when corroded. The same reasoning applies to 3.4 V probe power distributed over the chain, where even a few tenths of a volt can matter. Probe IO's specified 3.4–3.6 V window is narrow, so the installer must verify the rail under real load at the far end with a proper service breakout, or obtain an approved longer-cable solution from RAKwireless. Do not compensate for a large drop by raising the Hub input above 16 V or by injecting voltage into pin 4.

Three design consequences follow:

1. **Keep chains short unless RAKwireless approves the exact arrangement.** The store says multiple extensions can be attached; it does not say that an unlimited cascade remains within the Probe IO supply window or one-wire UART signal budget.
2. **Count every mated pair.** Each extension adds two connector ends. The number of separable interfaces grows one-for-one with the number of added extensions, plus the probe and splitter interfaces.
3. **Measure under load, not with an ohmmeter alone.** A continuity beep proves a path at tiny test current; it does not prove low contact resistance, adequate voltage or data integrity at operating current and in wet conditions.

### Site survey and cable-length planning

Before ordering extensions, walk the route with the actual Hub, mount and Probe position in mind. A rope or measuring tape is more reliable than estimating from a photograph. Work in the order below.

**1. Mark the two endpoints.** Identify where the Hub enclosure will be mounted and where the Probe or Probe IO must sit. For a tank or sump, include the probe insertion depth, the service position and the clearance needed to remove the probe later. For a machine or cabinet, include door swing and the need to isolate the sensor during maintenance.

**2. Measure the required cable path, not the straight-line distance.** Follow the intended route around guards, beams, walls and roof edges. Add the vertical rise and drop, a service loop at each end, and extra length for future movement or repositioning. RAKwireless does not publish a minimum bend radius or support spacing, so use gentle curves and do not make the cable act as a structural member.

**3. Count the stock cable already present.** A Probe IO contributes about 100 cm. A direct extension adds its nominal 2 m. For a route with bends and terminations, nominal length and usable reach differ: allow room for the cable to enter each connector straight and for a drip loop to form. A 3 m nominal Hub-to-Probe path is not a guarantee of three metres of installed horizontal span.

**4. Choose direct versus splitter.** Use a direct extension for one Probe/Probe IO. Use a splitter when two or more branches must share one Hub port and place the splitter where it is accessible. Combining an extension with a splitter is officially described; remember that the extension adds distance before the branch, while each branch has its own cable run after it.

**5. Decide where joints will live.** Every mated connector should be accessible for inspection. Avoid placing a joint at the bottom of a pit, inside insulation, under soil, in standing water or where a vehicle can strike it. If a route must pass through a wall or conduit, plan a connector-sized opening, protect the cable at the entry and keep both ends of the conduit drainable. The product is described as an outdoor cable; the documents do not state that it is rated for direct burial or continuous water immersion, so use a suitable conduit or enclosure where those conditions are intended.

**6. Plan strain relief independently of the seal.** The locking nut keeps the pair mated; it is not a load-bearing hanger. Support the cable with UV-resistant clips, ties or cable tray on both sides of each joint so that weight, wind and vibration do not hang on the contacts. Leave slack at the connector in a drip-loop shape, with the low point below the joint and away from the entry.

**7. Check electrical and radio coexistence.** Route sensor cable away from mains cables, variable-frequency drives, contactors and radio antennas. The cable is not advertised as shielded; the official construction statement is 5-core RVV AWG24. Separation reduces induced noise and accidental damage. Keep the Sensor Hub antenna unobstructed and keep coiled excess cable from forming a large loop around the antenna or sensitive electronics.

A simple planning table prevents the most common mistake of counting only “extra” metres:

| Route element                      |     Example quantity | Cumulative nominal length | Note                                                                                                      |
| ---------------------------------- | -------------------: | ------------------------: | --------------------------------------------------------------------------------------------------------- |
| Probe IO fixed lead                |                  1 m |                       1 m | Stated in the Probe IO datasheet                                                                          |
| RAK920299 extension                |                  2 m |                       3 m | One added extension and one extra mated interface                                                         |
| Route bend and service allowance   | Not a product length |       3 m nominal remains | Measure the installed path separately; the allowance consumes reach rather than adding a certified length |
| Second extension for repositioning |                  2 m |                       5 m | Store permits extension; not a validated system maximum                                                   |
| Splitter and branch leads          |             Variable |             Site-specific | Each branch is a separate run from the splitter                                                           |

### Step-by-step mechanical and electrical installation

The following procedure is an installer's method built from the official SP11 pinout, the Probe IO construction and the accessory descriptions. RAKwireless does not publish a separate installation manual for this extension. Where a practice is general electrical work rather than a vendor requirement, it is identified as such.

#### Step 1 — Isolate power and establish a clean workspace

Switch off and, where applicable, lock out the 12 V supply. Do not mate or unmate SP11 connectors while the Hub is powered if it can be avoided; the official water-level guidance recommends connecting the sensor system before applying power. Work on a clean, dry surface or use a clean bag around an open connector in windy conditions. Keep dirt, water, metal swarf and dielectric grease away from contacts unless RAKwireless or the seller specifically approves a product and procedure.

If the system has been outdoors, photograph the existing joints before opening them. Note any water, corrosion, cracked moulding, pulled strain relief or loose nut. That evidence prevents a pre-existing fault from being blamed on the new cable and tells you whether the old accessories should be replaced.

#### Step 2 — Inspect the extension before it goes on the route

Check the full sheath for cuts, flattening, kinks, abrasion, sun cracking and marks from rodent teeth. Examine both ends: the housing should be uncracked, the keying and alignment marks intact, the locking nut able to turn smoothly and the contacts straight and clean. Confirm the white-dot/key arrangement and connector type against the Probe/Probe IO and Hub. Do not use compressed air at close range if it can drive grit into the seal; a soft clean brush and lint-free cloth are safer. Do not scrape contacts with a metal tool.

Confirm the length by laying the cable gently beside a tape. Do not pull it hard to make the number. If the delivered assembly differs from the listing, stop and contact the seller before installation.

#### Step 3 — Establish the route and fit supports

Run the cable along the surveyed path without twisting or dragging the connector ends. If pulling through conduit, attach a pull cord to the sheath with a proper grip rather than tying a knot in the cable or pulling on a connector. Apply no more tension than needed to guide the cable; because no pulling strength is published, obtain guidance from the seller if a difficult pull is unavoidable. Do not allow the sheath to rub on a sharp conduit lip; use a smooth bush or grommet.

Fit supports at intervals that keep the cable straight and weight-free. Distances are site-dependent because RAKwireless publishes no span recommendation. Pay particular attention to vertical runs: a long hanging tail loads its top connector. Provide a clamp or tray below or beside the joint so the cable's weight is transferred to the structure. Form a drip loop before each upward entry and, where practical, orient the joint so water runs away from the sealing faces rather than collecting around the nut.

#### Step 4 — Make the first keyed connection

Dry and inspect both mating faces. Align the white dots, insert the shells straight without twisting the cable, and feel the key engage rather than forcing against it. Turn only the locking nut by hand until it is snug. The connector should not rock, the nut should not cross-thread and the cable should not rotate as the nut is tightened. Excessive force can crack the housing and pinch the seal; a tool is not required by any official instruction.

Give the joint a gentle tug by holding the connector bodies, not by pulling the cable. The goal is to confirm retention and seating, not to prove strength. If the key will not enter, stop: a different coding, a bent pin or debris is present. Never file, force or “convert” the keyway.

#### Step 5 — Complete the remaining joints and route

For a direct installation, connect the other end of the extension to the Probe/Probe IO lead. For a splitter installation, connect the extension between the Hub and the splitter, or between a splitter branch and the probe lead according to the topology chosen. Every mated interface must be treated equally: alignment, straight insertion, hand-tight locking nut and independent strain relief.

After the whole chain is assembled, check that no cable is trapped, that no run is tighter than its natural bend, that service loops can accommodate thermal movement and that every joint can be seen from a safe standing position. Label both ends of the extension with the circuit or probe name. A small UV-resistant label near the joint saves hours when several probes share a cabinet.

#### Step 6 — Perform a power-off continuity check where practical

The preferred check uses RAKwireless or seller-approved test fixtures that mate with SP11 without spreading or scratching the contacts. A general-purpose multimeter probe is usually too bulky and can damage a sealed circular contact. If no approved breakout is available, do not push probes into the connector; rely on a known-good substitution and the powered commissioning checks instead.

With all power removed, an approved fixture can check that each conductor is continuous from one end of the extension to the other and that no conductor is shorted to another. Because the assembly is a five-core passive lead, an undamaged unit should present end-to-end continuity on a one-to-one basis and no unintended cross-conduction. Treat that as a verification expectation for the accessory, not as permission to rewire or repurpose the connector. Check that a path does not intermittently open while the cable is gently flexed — but do not flex at the connector root or use insulation testers, which can stress electronics and seals.

Record the result as “end-to-end continuity on five conductors, no cross-shorts” only if all five were actually tested. “Continuity good” without a pin-by-pin record is not useful for later fault finding.

#### Step 7 — Secure and seal for outdoor service

Close every unused port with its proper sealing cap. Arrange each joint with a drip loop and mechanical support as planned. Do not apply tape, grease or sealant to an SP11 joint unless RAKwireless or the seller confirms the material and procedure; an incompatible grease can swell an O-ring, and a wrapped joint can hide water rather than exclude it. The connector system is described as waterproof when correctly mated, so the first requirement is a clean, undamaged, correctly keyed and locked pair.

Protect the cable in high-risk locations with conduit, a guard or clearance. Rodents, strimmers, livestock, ice movement and roof workers damage more field cables than electrical ageing does in the first year. The cable is not a handrail, tie-down or lifting sling.

#### Step 8 — Apply power and commission

Restore power only after the complete chain is closed and inspected. Follow the commissioning procedure below. If the Hub is battery-capable but the configuration includes a Probe IO, confirm the external 12 V supply is present and within the Hub's 5–16 V input range. Use the Probe/Probe IO and Hub documentation to verify supply voltage and data through approved tools; do not assume that a lit Hub means the far-end probe rail is correct.

### Daisy chains, splitters and practical topology limits

The market description says multiple extensions can be connected “to achieve the desired range”. That sentence establishes intent, not a design limit. A responsible daisy-chain design answers four separate questions:

| Question                             | Official position                                                   | Installer action                                                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| How many extensions may be attached? | No maximum is published                                             | Keep the chain as short as the measurement allows; obtain written RAKwireless approval for a long cascade                             |
| What total length is supported?      | No total-length limit is published                                  | Measure the installed route and verify the supply rail and telemetry at the far end                                                   |
| How much voltage drop is allowed?    | No end-to-end figure is published                                   | Compare loaded voltage with the official Probe/Probe IO and Hub requirements; remember the narrow 3.4–3.6 V Probe IO supply statement |
| What happens to one-wire UART?       | No cable-capacitance, rise-time or maximum-node figure is published | Use approved ecosystem accessories; do not add arbitrary splitters, terminators, custom cable or extra loads                          |

A splitter is more than a mechanical junction. It branches power and data, so it must have the correct ecosystem pinout, sealing and supported channel count. The RAKwireless Sensor Hub Accessories collection lists a Splitter Cable that connects multiple Sensor Probes and/or Probe IOs to a single Hub port and says additional splitters can branch sensors as a project requires. Combine it only with compatible ecosystem parts. Do not treat a generic RJ45 splitter, M12 tee or terminal block as equivalent.

For a multi-probe site, draw the topology before buying parts:

| Topology                                | Best use                                              | Weak point                                     | What to verify                                               |
| --------------------------------------- | ----------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| Hub → direct probe                      | One distant probe, simplest route                     | Single cable is the only path                  | Loaded far-end voltage and discovery                         |
| Hub → extension → splitter → two probes | Put the branch point closer to two measurement points | Shared extension and splitter power path       | Each branch responds and no branch back-feeds another        |
| Hub → splitter → extension → probe      | Extend one branch while another stays short           | Different lengths may have different drops     | Longest branch first; compare all readings                   |
| Hub → extension → extension → probe     | A single long move without a splitter                 | Multiple accessible joints and cumulative drop | Every joint clean, strain-relieved and individually recorded |

One-wire UART is a shared electrical interface, not a self-healing network. An intermittent contact can look like a missing probe, bad sensor value, address collision or random reset. The extension does not add an address, so do not insert it expecting to solve a device-ID conflict. Fix addressing at the splitter/Probe level and keep the physical path as electrically simple as the site permits.

### Commissioning and acceptance verification

Commissioning should prove four things: the mechanical route is sound, all five conductors are usable, the far-end Probe/Probe IO is powered, and measurements reach the Hub and network consistently. A probe that powers up but transfers no usable readings is not a successful installation.

#### Establish a baseline before adding extension

If practical, connect the Probe or Probe IO directly to the Hub with its stock lead and record a baseline in the same power and environmental conditions. Capture:

* the Hub identity, firmware and radio configuration shown in WisToolBox;
* the Probe/Probe IO identity and channel or measurement list;
* several raw readings and, where available, decoded values from the local tool and network server;
* the supply voltage and source type;
* the received signal quality at the gateway or network server;
* date, ambient conditions and who performed the check.

This baseline cannot separate every possible fault, but it is invaluable. If the probe later works only with the extension absent, the extension or a new joint is the first suspect. If it fails in both arrangements, the problem is more likely the probe, Hub configuration, power or network.

#### Verify discovery and data through WisToolBox

With the approved external supply connected, power the Hub and discover it in WisToolBox using the documented wireless workflow. Confirm that the expected Probe or Probe IO appears after the extension is installed. Do not accept a stale list as proof: refresh discovery, identify the exact physical device, and cause a known change or observe a changing measurement. For a water-level probe, for example, moving the probe through a small controlled change in immersion is more convincing than watching a constant value that the Hub may be repeating from cache. Follow the probe's safe handling and process limits; never test by touching electrical contacts.

Check all readings for plausibility and compare them with the direct-cable baseline. A pressure, temperature, level or analog value should be within the expected repeatability and process drift, not merely “present”. Inspect packet counters and timestamps at the network server if available. The extension does not alter LoRaWAN keys, payload format, reporting interval or calibration, so any sudden change in those settings points to configuration rather than cable loss.

#### Verify the far-end supply only with approved access

If the Probe IO supply is in doubt, a qualified technician should measure pin 4 to pin 2 at the Probe IO side using a matching test fixture and high-impedance meter. The documented target for Probe IO is **3.4–3.6 V from the Hub**, and the Hub pin table distinguishes 3.3 V support mode from 3.4 V battery mode. Because the documentation uses both 3.3 V and 3.4–3.6 V wording in different places, record the actual mode and confirm with RAKwireless whether a reading outside 3.4–3.6 V is acceptable for the exact firmware and probe. Do not short pin 4, apply an external bench supply to it, or use a meter probe that spreads the contact.

At the 12 V input, confirm the stable source is inside the Hub's documented **5–16 V** range, with 12 V nominal. A marginal supply that only fails under transmit bursts can look like a cable problem. Where available, compare voltage at rest and during a transmission. The extension's resistance is only one part of that path; the power source, cable gauge upstream, connectors and battery state contribute too.

#### Mechanical and environmental acceptance

With the system operating, watch the live readings while a second person gently moves the cable within its intended service range, not by flexing the connector root. A healthy assembly should not drop a probe during ordinary movement. Then inspect every joint, verify every drip loop, confirm there is no tension on a connector and check that all caps are fitted. Record which extension serial or label is at which location; the listing does not specify a factory serial format, so use a site label.

A useful acceptance record is:

| Check              | Pass criterion                                                                            | Record                        |
| ------------------ | ----------------------------------------------------------------------------------------- | ----------------------------- |
| Visual inspection  | No cuts, kinks, cracked housings, dirty contacts or damaged keys                          | Photo and date                |
| Connector assembly | White dots aligned; key fully seated; locking nut hand-tight; no cable load               | Joint numbers                 |
| Continuity         | All five conductors end to end and no pin-to-pin short, if approved fixture used          | “Pass” or measured resistance |
| Probe discovery    | Exact Probe/Probe IO appears in WisToolBox                                                | Device ID and channel list    |
| Measurement        | Values plausible and stable relative to baseline                                          | Several samples               |
| Supply             | Stable within Hub input range; Probe IO rail verified only if approved access exists      | Mode and voltage              |
| Network            | Uplinks arrive with current timestamps and unchanged payload configuration                | Packet count or screenshot    |
| Mechanical         | Drip loops formed; every joint supported and accessible                                   | Site sketch                   |
| Network quality    | RSSI/SNR consistent with the previous installation because the cable does not add RF gain | Baseline comparison           |

### Maintenance and inspection schedule

The extension is passive and has no consumable parts, but its joints are exposed to the weakest combination in any outdoor sensor system: small contacts, elastomer seals, sunlight, water and human activity. A scheduled visual check costs far less than an unplanned process outage.

**At commissioning:** photograph both ends and every intermediate joint, record the route, mark the cable, verify continuity and save the baseline readings. Keep a small site note showing the number of extensions and the topology.

**Monthly or at each site visit:** inspect each joint for looseness, water in a transparent housing (if present), corrosion, stretched strain relief, sheath abrasion, rodent damage and cable movement. Check that clips are intact and that drip loops still sit below their entries. Clean only with a soft cloth and a small amount of clean water where necessary; dry before remating. Do not open a working, dry connector merely to look at it unless there is a symptom, because every opening risks contamination or seal damage.

**Quarterly for critical processes:** repeat the live-reading stability check and confirm that all channels still update. A probe that has silently stopped reporting is a maintenance failure even if the Hub remains online. Where the network server supports last-seen alarms, enable them.

**Annually or after a storm, flood or excavation nearby:** inspect the full route, not only the connectors. Check sheath UV wear on exposed runs, support integrity, conduit entries and seal condition. If a connector has been wet, isolate power, dry it thoroughly, inspect for corrosion or pitting and replace the affected accessory rather than repeatedly reconnecting it. Because no field repair or contact-replacement procedure is published, replace damaged ecosystem cables and connectors with approved parts.

**Temperature and immersion:** RAKwireless gives no standalone operating-temperature, storage-temperature, UV-life or immersion-depth specification for the RAK920299 in the reviewed sources. The product is described as an outdoor RVV cable with waterproof industrial connectors, not as a submarine or continuously immersed cable. Keep joints above expected flood level, shield exposed sheath from long-term direct sun where practical and obtain a written rating from RAKwireless if the application requires freezing, high temperature, chemical exposure, direct burial or permanent immersion.

### Troubleshooting

Use a divide-and-conquer method: restore the simplest direct connection, confirm the known-good baseline, then add one extension and one joint at a time. Never swap parts while power is applied, and never push multimeter probes into an SP11 contact.

| Symptom                                                                | Likely cause                                                                                                                    | What to check and fix                                                                                                           |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| The Probe/Probe IO disappeared immediately after adding the extension  | Connector not fully seated, white dots misaligned, wrong key or bent contact                                                    | Isolate power; inspect both faces in good light; remate straight by hand; substitute a known-good extension                     |
| Probe works direct but not through the extension                       | Open conductor, damaged pin or incorrect accessory                                                                              | Perform continuity on all five pins with an approved fixture; check the seller's compatibility statement; replace the cable     |
| Values are intermittent or reset when the wind blows                   | Loose locking nut or cable load on the joint                                                                                    | Support both sides of the joint, reform the drip loop and tighten the nut by hand; inspect for stretched conductors             |
| Multiple probes behind a splitter fail together                        | Common upstream extension, splitter or 12 V supply problem                                                                      | Bypass the extension and splitter in turn; verify Hub supply and shared cable; inspect the shared joint first                   |
| One branch works and another does not                                  | Branch lead, individual splitter port or that probe                                                                             | Swap the branch to a known-good port; inspect the branch connector; do not assume the shared extension is at fault              |
| Probe power is present at first then collapses under load              | High joint resistance, excessive chain length, supply at limit or corroded contact                                              | Measure loaded rail only with approved access; shorten the chain; replace damaged joints; confirm supply current capability     |
| Analog readings noisy although probe is detected                       | Poor pin continuity, nearby electrical noise, moisture or a sensor-side issue                                                   | Re-seat and dry the joint, separate the route from drives and mains, compare with a direct connection and inspect sensor wiring |
| Water or green-blue deposits inside a connector                        | Seal damaged, joint left open, incompatible grease or trapped water                                                             | De-energise; dry and inspect; replace the affected accessory or mating connector; do not simply tape over corrosion             |
| Connector housing cracked or key broken                                | Overtightening, forced mating or mechanical impact                                                                              | Replace the assembly; do not glue or file it into service                                                                       |
| Cable sheath cut or flattened by a door or clamp                       | Routing or strain-relief fault                                                                                                  | Isolate; replace the cable; reroute through a grommet, guard or conduit; inspect conductors for hidden damage                   |
| Hub runs on battery but Probe IO does not start                        | Probe IO configuration requires external 12 V supply                                                                            | Provide the documented 12 V source; do not rely on Hub batteries for a Probe IO configuration                                   |
| Hub does not power on at all                                           | Supply outside 5–16 V, reversed/loose connection, depleted batteries or upstream adapter                                        | Verify stable supply at the Hub with the correct connector; check supply rating and polarity; inspect Hub documentation         |
| Long chain works at room temperature but fails in cold or damp weather | Marginal contact resistance, seal leakage or supply margin                                                                      | Replace suspect joints, dry and shorten the chain; verify the exact environmental ratings with RAKwireless                      |
| Network uplinks are fine but readings are frozen                       | Probe/channel configuration, sensor contact or stale cache, not necessarily the extension                                       | Refresh WisToolBox, vary the measured process safely and inspect the exact channel; compare with direct connection              |
| Continuity tester says “good” but the probe still fails                | A single-strand partial break can pass low-current continuity yet fail under load; contact resistance or data integrity is poor | Test pin by pin under realistic conditions with approved equipment; swap the cable; inspect for crush damage                    |
| Someone proposes using a 5-pin M12 or RJ45 adapter                     | Wrong connector family                                                                                                          | Stop; use only RAKwireless Sensor Hub ecosystem accessories and approved SP11 mating parts                                      |
| Probe serial number appears twice or readings conflict                 | Duplicate device or splitter/addressing issue, not caused by passive extension                                                  | Recheck device configuration and installed probe identities; consult the Probe IO/Sensor Hub documentation                      |

### Frequently asked questions

**Is this product SKU 920299 or 920298?** Both numbers appear in the supply chain. The retailer lists RAK-920299; the RAKwireless Sensor Hub Accessories collection is SKU 920298 and contains an “Extension Cable / 2 Meters” option. RAKwireless has not published a standalone 920299 page that reconciles them. Confirm the exact two-metre cable with the seller and check its construction and connectors on arrival.

**Is there an official RAK920299 datasheet or manual?** No standalone manual or datasheet was found in the reviewed RAKwireless documentation. The authoritative electrical information comes from the RAK2560 Hub and Probe IO datasheets, while length, gauge, core count and chaining intent come from the store and retailer descriptions.

**What is the difference between this cable and a generic five-pin cable?** The interface is SP11 with a defined pinout, keying and sealed locking connector. A generic M12, RJ45 or five-wire cable may fit nothing, fit wrongly, carry the wrong signals or destroy the seal. Use ecosystem accessories.

**Is the cable two metres long from tip to tip?** The listings call it an extension cable of 2 m and describe 2 m of added reach. No tolerance, connector-inclusive measurement method or minimum bend radius is published. Measure the delivered part and allow extra slack for connectors, bends and drip loops.

**Does it contain any electronics or signal boosting?** No. It is a passive five-core RVV AWG24 cable with industrial connectors. It cannot regenerate UART, amplify power, create a new Hub port or improve LoRaWAN radio coverage.

**Can I chain more than one extension?** RAKwireless's store description says multiple extensions can be attached to lengthen a sensor cable as the project requires. No maximum count or total length is published. Keep the chain as short as practical and verify far-end voltage and communication under load.

**What is the maximum total cable length?** RAKwireless does not state one in the reviewed documents. A numerical estimate should not be turned into an approved limit. Confirm long runs with RAKwireless and test the loaded probe supply and one-wire UART at the final installation.

**Can it be used with the Splitter Cable?** Yes. The store specifically says the extension can be attached directly between the Sensor Probe/IO and Hub or used in combination with a Splitter Cable.

**Does the extension power the Probe IO?** It carries conductors, including pin 4 Vcc\_Probe and pin 1 Vin, but it does not create power. The Probe IO is supplied through SP11 pin 4 from the Hub at the documented 3.4–3.6 V, and the official documentation requires an external 12 V supply whenever Probe IO is used. Do not rely on Hub batteries for a Probe IO configuration.

**Can I use it outdoors?** The product description calls it an outdoor RVV cable with waterproof industrial connectors, and the Hub SP11 connector is IP67. These statements support sheltered outdoor wiring with correctly mated joints. There is no published direct-burial, continuous-immersion or full-chain IP rating; use conduit and accessible enclosures where those conditions occur.

**Can I bury it directly?** Not on the basis of the reviewed documents. “Outdoor cable” does not automatically mean direct-burial rated. Route it in a suitable conduit or duct with drainable ends, or obtain a written burial specification from RAKwireless. Protect it from digging, rodents and future excavation.

**Can I shorten or repair it?** No approved repair procedure is published, and a field splice would not preserve the factory sealing or connector geometry. Replace a damaged assembly instead of cutting, soldering or potting it.

**Will it affect LoRaWAN range or RSSI?** No. The extension is on the wired Hub-to-Probe side; it does not alter the Hub antenna, transmit power, frequency plan or LoRaWAN payload. Keep excess cable clear of the antenna and route away from noise sources.

**Why is there a spare/reserved pin, and can I use it for a relay?** Pin 3 is marked “Reserved — not defined — reserved for future use”. It is not a general-purpose output or permission to add a load. An unapproved modification can damage the Hub and a Probe.

**Can I use the cable for a 12 V fan, relay or lamp?** No. The assembly is specified as a Sensor Hub accessory and no current rating is published for general loads. Relay coils and motors also generate switching noise that can disturb the one-wire UART and supply. Use an appropriately rated, separately protected power circuit.

### Downloads and technical documents

| Resource                                                                                                                      | Why it is useful                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [RAKwireless Sensor Hub Accessories store listing](https://store.rakwireless.com/products/sensorhub-accessories)              | Official collection page with the “Extension Cable / 2 Meters” option, 5-core RVV AWG24 description, chaining statement, Splitter Cable compatibility and RoHS note |
| [RAK2560 WisNode Sensor Hub datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2560/hub-datasheet/)        | SP11 pin definition, 5–16 V input range, 3.3 V/3.4 V probe supply wording, IP67 connector rating and power architecture                                             |
| [RAK2560 WisNode Sensor Hub overview](https://docs.rakwireless.com/product-categories/wisnode/rak2560/overview/)              | Ecosystem context, use cases and Hub documentation index                                                                                                            |
| [RAK2560 Sensor Probe IO datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2560/probe-io-datasheet/)      | Five-pin Hub-side pinout, fixed 100 cm lead, 3.4–3.6 V supply statement, IP67 Probe IO rating and sensor interfaces                                                 |
| [RAK2560 payload decoder](https://docs.rakwireless.com/product-categories/wisnode/rak2560/payload-decoder/)                   | Payload structure for checking that data reaches the network unchanged                                                                                              |
| [Water Level Monitoring datasheet](https://docs.rakwireless.com/product-categories/wisnode/water-level-monitoring/datasheet/) | Cross-check for Hubs and Probe IO in water-level applications                                                                                                       |
| [RAKwireless support contact](https://www.rakwireless.com/en-us/contact-us)                                                   | Ask for a 920299/920298 SKU reconciliation, maximum chain guidance, current rating, burial rating and approved long-cable options                                   |

### References and validation

This guide was assembled from the **RAKwireless Sensor Hub Accessories store listing**, the **RAK2560 WisNode Sensor Hub datasheet**, the **RAK2560 Sensor Probe IO datasheet**, the RAKwireless Water Level Monitoring documentation and the **IoT-Shop RAK 920299 listing**. The pin definitions, length and gauge statements, chaining statement, RoHS claim and Probe IO supply requirement were checked against those sources. The copper resistance, loop voltage drops, joint-resistance sensitivity case and power dissipation figures were recomputed from the assumptions shown; they are engineering illustrations, not manufacturer ratings. No RAK920299, RAK2560, Probe, Probe IO or splitter was electrically tested, pulled, submerged, thermally cycled or field-installed for this review.

Source reconciliation: the primary RAKwireless page uses collection SKU **920298** for the **Extension Cable / 2 Meters** variant while the retailer uses **RAK-920299** and no standalone manufacturer datasheet reconciles them; several extensions are said to be chainable but no maximum count, total length, current, end-to-end voltage-drop, bend radius, temperature or complete-chain ingress rating is published; the Hub pin table uses 3.3 V support and 3.4 V battery wording while the Probe IO power section specifies 3.4–3.6 V from the Hub and says external 12 V is required for a Probe IO configuration. The cable is described as outdoor-rated, which should not be read as direct-burial or continuous-immersion approval. Confirm every one of these points with RAKwireless or the seller where it affects safety, warranty or measurement validity.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK2470 WisNode Bridge Serial Prime](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK7431](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK925049 LoRaWAN antenna 5.8 dBi](rak-rak925049-lorawan-antenna-5-8-dbi.md)
