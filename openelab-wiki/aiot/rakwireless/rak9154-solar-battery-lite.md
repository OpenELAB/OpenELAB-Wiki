---
description: >-
  RAK9154 Solar Battery Lite engineering and deployment guide for the RAK2560
  Sensor Hub ecosystem: official 5,200 mAh Li-ion specifications, 12 V and
  9–12.6 V outputs, 18 V solar PV input limits, BMS p
keywords:
  - RAK9154 Solar Battery
  - RAK9154 Solar Battery Lite
  - RAK Battery Lite Solar Power Solution
  - RAK2560 power supply
  - RAKwireless solar battery
  - 5200 mAh Li-ion battery
  - 56.16 Wh solar battery
  - 12 V Sensor Hub battery
  - solar battery for LoRaWAN
  - RAK9154 datasheet
  - RAK9154 installation guide
  - RAK9154 payload decoder
  - SP11 solar connector
  - 18 V solar panel input
  - battery BMS heater
  - outdoor IoT battery backup
---

# RAK9154 Solar Battery Lite: 12 V Power, Solar Charging and Sensor Hub Backup

{% hint style="info" %}
**Exact model and naming conflict:** The RAKwireless overview and datasheet call this product the **RAK9154 Solar Battery**. The payload-decoder page uses the heading **RAK9154 Solar Battery Lite**, while the workbook and some retailer listings describe a **RAK Battery Lite Solar Power Solution RAK9154**. Treat these names as referring to the same **RAK9154** hardware unless the seller can produce a distinct manufacturer datasheet for a separate “Lite” SKU. The reviewed documentation confirms one 5,200 mAh rechargeable lithium-ion battery, a 56.16 Wh rated energy, two DC outputs, an integrated solar charger, BMS and heater. A separate model number or a reduced-capacity variant is not established by the reviewed official sources.
{% endhint %}

### What the RAK9154 is — and what it is not

The RAK9154 is an outdoor-oriented solar battery unit built to keep a RAK2560 Sensor Hub or a compatible low-power device running where mains power is unavailable. It combines a rechargeable lithium-ion battery pack, a photovoltaic charge controller, a battery management system, a heater and a small mounting bracket in one integrated assembly. The solar panel is part of the pack's intended installation: the installation guide shows the battery mounted on the back of the panel, the panel lead connected to the circular PV input, and the finished panel hung on a pole bracket.

The two outputs serve different purposes. **Output 1** provides a constant 12 V for the RAK2560 Sensor Hub. **Output 2** follows the battery's operating voltage range of 9–12.6 V, making it suitable for loads that tolerate a wider DC input window rather than a regulated 12 V rail. The unit is therefore a power source and charger, not a complete sensor hub, a LoRaWAN gateway, a network server or a 230 V AC power supply.

It is also **not** a generic solar charge controller. The PV input, charger current, battery chemistry, BMS thresholds and enclosure are matched to the integrated pack. Do not connect an arbitrary 12 V or 24 V panel directly to the battery terminals, do not bypass the BMS, and do not treat the two outputs as unlimited current sources. The published continuous limits are 1.0 A charge and 2.0 A discharge; a load must be sized within those limits and with a conservative margin for cold weather, ageing, PV availability and connector losses.

| Question              | RAK9154 answer                                            | Engineering consequence                                                       |
| --------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Primary role          | Solar-charged battery and power supply for RAK Sensor Hub | Pair with a RAK2560 Hub or another load that matches the output window        |
| Battery chemistry     | Rechargeable lithium-ion                                  | Use the integrated charger and observe the stated temperature limits          |
| Nominal capacity      | 5,200 mAh / 5.2 Ah                                        | Energy depends on voltage and depth of discharge; do not size only from Ah    |
| Rated energy          | 56.16 Wh                                                  | Use as a nameplate starting point, then apply realistic usable-energy margins |
| Regulated output      | Output 1: constant 12 V for Sensor Hub                    | Use Output 1 for the Hub when the official matching instructions are followed |
| Variable output       | Output 2: 9–12.6 V                                        | Verify the load's input tolerance before connection                           |
| PV input              | 18 V / 1.0 A typical; 30 V maximum open-circuit           | Use a compatible panel and never exceed the open-circuit voltage limit        |
| Environmental rating  | Pole clamp 55–80 mm; working humidity 20–80% RH           | Plan weather protection, cable routing and a service loop                     |
| Integrated protection | BMS, heater, charge and discharge limits                  | Do not defeat or externally bypass the battery management system              |

### Identity, claim and source-conflict table

The name “Lite” needs to be handled carefully in procurement documents. The product overview, datasheet and installation guide all use **RAK9154 Solar Battery**. The decoder page title uses **RAK9154 Solar Battery Lite**. A workbook row may shorten the same item to **RAK Battery Lite Solar Power Solution RAK9154**. These are not four independent products in the reviewed sources; they are different descriptions applied to the RAK9154 family. The conservative purchasing rule is to require the invoice, label and packing list to state **RAK9154**, the 5,200 mAh capacity, the 10.8 V rated battery voltage and the two-output configuration.

| Source or claim               | Wording found                                      | What to do with it                                                                     |
| ----------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------- |
| RAKwireless overview          | RAK9154 Solar Battery                              | Use this as the canonical product name                                                 |
| RAKwireless datasheet         | RAK9154 Solar Battery Datasheet                    | Use the datasheet values for design calculations                                       |
| Payload-decoder page          | RAK9154 Solar Battery Lite                         | Treat “Lite” as a page-title descriptor unless a distinct datasheet appears            |
| Workbook / retailer           | RAK Battery Lite Solar Power Solution RAK9154      | Match the RAK9154 model and verify capacity and accessories on the invoice             |
| Official connector table      | Sensor Hub load SP1110/P5; PV input SP1110/P2      | Confirm the supplied cable ends match these five-pin and two-pin connectors            |
| Official catalog completeness | No complete box packing list in the reviewed pages | Ask the seller to confirm panel, bracket, fasteners and cable contents before ordering |

Another source nuance concerns storage temperature. The main datasheet specification table lists **−20 to 60 °C** and adds “longer than three months at 25 °C.” The later storage section is more restrictive: for less than three months it states **−20 to 55 °C at 40% SOC**, and for more than three months it states **0 to 25 °C at 40% SOC**. This guide preserves both statements and recommends using the more restrictive storage rule for long-term storage. The payload-decoder page also prints a sample battery-error value of `0x0040` with the words “no error,” even though its own bit table defines bit 6 as **over-voltage protection fault**. That inconsistency is flagged in the decoder section below rather than silently repeated.

### Choosing the RAK9154 for a project

| Project need                                                   | Is the RAK9154 suitable?                      | Reason and checks                                                                                                 |
| -------------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Remote RAK2560 Sensor Hub with occasional LoRaWAN uplinks      | Usually yes, subject to load and solar sizing | It was created to power the RAK Sensor Hub and provides a dedicated 12 V output                                   |
| Sensor Hub plus a Probe IO that needs continuous external 12 V | Potentially, but the load must be engineered  | Confirm the complete Sensor Hub load and whether the battery can sustain it through the site's worst solar period |
| Small 9–12.6 V DC logger with compatible connector             | Conditional                                   | Use Output 2 only after checking polarity, current and voltage tolerance                                          |
| Mains-powered indoor installation                              | Usually unnecessary                           | A solar battery does not replace a properly protected indoor DC supply                                            |
| High-current radio, heater, pump or motor                      | No without a dedicated power design           | The published continuous discharge limit is 2.0 A, far below most actuator loads                                  |
| 24 V DC equipment                                              | No                                            | The outputs are 12 V and 9–12.6 V; a separate DC-DC converter and load study would be required                    |
| AC-powered camera or gateway                                   | No                                            | There is no AC inverter in the reviewed specification                                                             |
| Long-term energy storage for a building                        | No                                            | This is a small integrated IoT battery, not a building energy-storage system                                      |

### Official specifications

The following table consolidates the RAKwireless overview and datasheet values. Values marked as typical or maximum must not be treated as guaranteed operating points for every unit and every temperature. Where the official text gives more than one temperature statement, both are shown.

| Parameter                       | Official value                                                       | Notes for design and commissioning                                                          |
| ------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Model                           | RAK9154                                                              | Also described as RAK9154 Solar Battery Lite in the decoder page title                      |
| Cell type                       | Rechargeable lithium-ion                                             | Integrated pack with BMS and heater                                                         |
| Nominal capacity                | 5,200 mAh (5.2 Ah)                                                   | Datasheet hardware description refers to two groups of 2,600 mAh cells in series            |
| Rated voltage                   | 10.8 V                                                               | Single-cell nominal voltage stated as 3.6 V                                                 |
| Operating voltage range         | 9–12.6 V                                                             | Output 2 follows this window                                                                |
| Rated energy                    | 56.16 Wh                                                             | Nameplate value; usable energy is lower after conversion, ageing and temperature margins    |
| Output 1                        | Constant 12 V for Sensor Hub                                         | Use the specified load connector and observe polarity                                       |
| Output 2                        | 9–12.6 V                                                             | Check the target device's full input range before use                                       |
| Maximum continuous charge       | 0.2 C / 1.0 A                                                        | Limited by the integrated solar charger                                                     |
| Maximum continuous discharge    | 0.4 C / 2.0 A                                                        | Shared load limit for the battery system, not a per-output guarantee                        |
| PV input                        | 18 V / 1.0 A typical                                                 | Match panel voltage and current to the charger                                              |
| Maximum PV open-circuit voltage | 30 V                                                                 | Never exceed this value, including at cold open-circuit conditions                          |
| Charging temperature            | 0–45 °C                                                              | Charging below 0 or above 45 °C is outside the published range                              |
| Discharge temperature           | −20 to 60 °C                                                         | Capacity and power delivery may degrade at the extremes                                     |
| Main-table storage temperature  | −20 to 60 °C; “longer than three months at 25 °C”                    | Use the more restrictive detailed storage table for long-term storage                       |
| Storage-section temperature     | <3 months: −20 to 55 °C at 40% SOC; >3 months: 0 to 25 °C at 40% SOC | Recommended long-term storage rule                                                          |
| Working humidity                | 20–80% RH                                                            | Protect connectors and cable entries from standing water                                    |
| Storage humidity                | 2–90% RH; recommended no more than 85% RH                            | Keep the pack clean, ventilated and dry                                                     |
| Dimensions                      | 180 × 130 × 60 mm (±3 mm)                                            | Allow mounting hardware, cable bend radius and panel clearance                              |
| Pole clamp                      | 55–80 mm                                                             | Larger steel strips are not included in the standard mounting kit                           |
| Integrated protection           | BMS and heater                                                       | Review error bits in telemetry and inspect the installation after extreme weather           |
| Transport state of charge       | Sea freight ≤40%; air freight ≤30%                                   | Follow dangerous-goods and carrier rules; do not ship a fully charged pack without approval |
| Certifications                  | CE, FCC, RoHS                                                        | Confirm the certificate revision and the exact model on the certificate                     |

The hardware description says the battery system consists of two groups of 2,600 mAh cells connected in series and one BMS board with an integrated 18 V-input solar charger. The exact series-parallel topology is not fully expanded in the reviewed text, so the 5,200 mAh capacity and 10.8 V nominal rating should be taken from the official specification table rather than reconstructed from an assumed cell arrangement. The functional point is clear: the charger, protection electronics and heater are integrated with the pack, and the installer should not add an uncontrolled second charger in parallel.

### Connectors, pins and interfaces

The RAK9154 uses two circular connectors. Their pin names must not be confused with the five-pin SP11 port on the RAK2560 Sensor Hub. The battery's Sensor Hub load connector is a five-contact SP1110/P5 family connector with a 2 A rating and IP67 sealing. The PV input is a two-contact SP1110/P2 family connector rated at 1 A and IP67.

| Connector       | Official plug / socket family | Contacts                              | Pin definition                                          | Practical check                                                    |
| --------------- | ----------------------------- | ------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------ |
| Sensor Hub load | SP1110/P5 / SP1110/P5-N       | 5 × 0.75 mm contacts; rated 2 A; IP67 | Pin 1 P+, pin 2 P−, pin 3 TXD, pin 4 3V3\_In, pin 5 RXD | Confirm the mating cable and pin orientation before applying power |
| PV input        | SP1110/P2 / SP1110/P2-N       | 2 × 1.0 mm contacts; rated 1 A; IP67  | Pin 1 PV+, pin 2 PV−                                    | Keep the connector dry and route the lead with a drip loop         |

The Sensor Hub load connector includes power and serial/telemetry contacts, so it is not simply a two-wire barrel connector. Use the supplied or officially compatible cable assembly. Do not probe the contacts with loose wires, do not reverse polarity and do not insert a connector that is not mechanically keyed for the SP1110/P5 interface. If a custom cable is required, confirm the contact diameter, sealing, pin numbering and current rating with RAKwireless or the seller. The PV input is also polarity-sensitive; verify PV+ and PV− with a multimeter before connecting the panel.

![RAK9154 Solar Battery product view](https://images.docs.rakwireless.com/accessories/rak9154/rak9154.webp)

_RAK9154 Solar Battery assembly. The integrated battery enclosure, solar mounting arrangement and external connectors are shown. Source: RAKwireless RAK9154 product overview and datasheet._

![RAK9154 dimensions and external interfaces](https://images.docs.rakwireless.com/accessories/rak9154/datasheet/2.dimensions-and-interfaces.png)

_RAK9154 dimensions and interface locations. The official drawing supports mechanical clearance and mounting checks; use the datasheet values for final design. Source: RAKwireless RAK9154 datasheet._

![RAK9154 electrical diagram](https://images.docs.rakwireless.com/accessories/rak9154/datasheet/3.electrical-diagram.png)

_RAK9154 electrical diagram. The diagram is for reference and does not supply a sampling wiring harness. Source: RAKwireless RAK9154 datasheet._

![RAK9154 wiring diagram](https://images.docs.rakwireless.com/accessories/rak9154/datasheet/4.wiring-diagram.png)

_RAK9154 wiring diagram showing the relationship between the solar input, battery system and outputs. Confirm the exact cable assembly before installation. Source: RAKwireless RAK9154 datasheet._

### Package contents and procurement verification

The reviewed official pages do not publish a complete box packing list. They do describe an integrated solar panel, mounting bracket and mounting hardware in the installation sequence, but the exact contents of a retailer shipment should be confirmed in writing. The safest interpretation is to check each physical item against the invoice before scheduling a site visit.

| Item to verify                           | Why it matters                              | What to ask the seller                                                |
| ---------------------------------------- | ------------------------------------------- | --------------------------------------------------------------------- |
| RAK9154 battery and solar panel assembly | Core product identity                       | Is the panel included, or is it a separate solar-panel kit?           |
| Pole mounting bracket and steel strips   | Required for the 55–80 mm pole range        | Are the strips included, and what is their maximum diameter?          |
| M3 mounting screws                       | Attach the mounting plate to the battery    | Are stainless-steel fasteners supplied?                               |
| Four panel fixing screws and nuts        | Secure the battery to the back of the panel | Are they captive or loose in the box?                                 |
| Two M6 adjustment screws                 | Hang and adjust the panel angle             | Confirm the thread and length                                         |
| Sensor Hub output cable                  | Connects the battery to the load            | Confirm SP1110/P5 pinout and cable length                             |
| PV panel lead                            | Connects the panel to the PV input          | Confirm the connector is the SP1110/P2 type                           |
| Safety and compliance documents          | Certification and handling reference        | Request the current CE, FCC and RoHS documents                        |
| Transport documentation                  | Battery shipping classification             | Confirm SOC and dangerous-goods paperwork for the chosen freight mode |

### Installation sequence

The official installation guide is written as a short sequence of mechanical and electrical steps. It assumes a professional installer, a suitable pole, safe access and a dry working period. The steps below expand the official actions without changing their order. Do not improvise a different order if it would leave the battery or panel unsupported, or if it would require working on live connectors in wet conditions.

#### Step 1 — Survey the site and plan the cable route

Choose a pole with a diameter in the published **55–80 mm** range. Check that the pole is structurally sound and that the panel will not be shaded by a building, tree, mast or adjacent equipment during the main charging hours. The official guide says the standard mounting kit does not include larger steel strips; if the pole is larger than 80 mm, source a proper band or bracket rather than forcing the supplied strips.

Decide where the RAK2560 Sensor Hub will be mounted and how the Sensor Hub load cable will travel. Keep the cable run as short as practical, avoid sharp bends, provide a drip loop below each connector and ensure that water cannot run along the cable into the connector shell. If the Hub is in a separate enclosure, leave a service loop so the battery can be inspected without disconnecting the load under tension. Follow the site's electrical safety rules and do not place the battery or mounting kit on a pedestrian walkway.

#### Step 2 — Fix the mounting bracket to the pole

Attach the mounting bracket to the pole using the two supplied steel strips. Check that the bracket is level, that both strips bear evenly on the pole and that no sharp edge is pressing into the battery or cable. The official illustration is shown below. If the pole is painted, galvanised or coastal, inspect the strips for corrosion and use compatible stainless hardware where the site requires it.

![Fixing the RAK9154 mounting bracket to a pole](https://images.docs.rakwireless.com/accessories/rak9154/installation/1.fixing.png)

_Attaching the RAK9154 mounting bracket to a pole with two steel strips. The supported pole range is 55–80 mm. Source: RAKwireless RAK9154 installation guide._

#### Step 3 — Attach the mounting plate to the battery

Fix the mounting plate to the RAK9154 with the two M3 screws. Check that the plate sits flat against the battery housing and that the screws are tight enough to prevent movement without over-compressing the enclosure. The mounting plate is the interface between the battery and the back of the solar panel, so a loose plate will allow the pack to rock and fatigue the fasteners.

#### Step 4 — Install the battery on the back of the solar panel

Place the RAK9154 on the back of the solar panel and secure it with the four screws and nuts shown in the official guide. Confirm that the battery does not obstruct the panel frame, junction box or any cable entry. Keep the battery connector faces accessible for inspection. If the panel is already mounted in a difficult location, do this work on a stable bench or safe platform before lifting the panel onto the pole.

#### Step 5 — Connect the solar panel lead to PV input

Connect the solar panel cable to the circular connector labelled **PV input** on the RAK9154. Before mating the connector, verify the panel's positive and negative leads with a multimeter and confirm that the panel's open-circuit voltage at the expected cold temperature will remain below the **30 V maximum** rating. Do not connect a panel whose open-circuit voltage is unknown. Check that the connector is fully seated, the locking mechanism is engaged and the joint is clean and dry.

![Connecting the solar panel to the RAK9154 PV input](https://images.docs.rakwireless.com/accessories/rak9154/installation/4.connecting-the-solar-panel.png)

_Connecting the solar panel lead to the RAK9154 circular PV input. The connector must be keyed, locked and protected from water ingress. Source: RAKwireless RAK9154 installation guide._

#### Step 6 — Prepare the panel hanger and hanging hardware

Install two M6 screws in the mounting plate and leave a gap of approximately **3 mm**. These screws form the hanging interface for the bracket. Then hang the solar panel on the mounting bracket, adjust the panel's angle and direction for the site's solar exposure, tighten the two screws and secure the assembly with the remaining two screws. Do not leave the panel hanging on a single screw or rely on the cable to support the assembly.

#### Step 7 — Connect the target device to the correct output

Connect the RAK2560 Sensor Hub or other approved device to the matching output. Use **Output 1** for the constant 12 V Sensor Hub supply. Use Output 2 only when the device's input range covers 9–12.6 V. Check polarity, connector keying and current demand before energising. The official guide says to consider the output voltage when choosing the connector; that instruction is important because the two outputs are not interchangeable in every installation. If the load is a Sensor Hub with a Probe IO attached, remember that the Probe IO requires external 12 V DC and cannot be treated as a battery-only accessory.

![Connecting a device to the RAK9154 output](https://images.docs.rakwireless.com/accessories/rak9154/installation/6.connecting-a-device.png)

_Connecting the target device to the RAK9154 output. Select the output voltage deliberately and verify the connector pinout. Source: RAKwireless RAK9154 installation guide._

#### Step 8 — Inspect, seal and record the installation

Confirm that every connector is fully seated and locked, the pole bracket is tight, the panel cannot rotate in wind, and the cables have drip loops and strain relief. Record the panel tilt, compass direction, cable route, serial or asset label, battery voltage, and the date of commissioning. Photograph the installed connectors and bracket before leaving site. Do not cover the BMS enclosure or block the heater path with tape, insulation or packaging.

### Commissioning and verification

Commissioning should establish a baseline before the site is handed over. The reviewed official documentation does not publish a formal commissioning procedure, so the following checks are good engineering practice rather than a quoted manufacturer test sequence. Record actual readings; do not write “normal” without a number.

| Check                   | Method                                                                        | Pass criterion / record                                                                  |
| ----------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Visual installation     | Inspect bracket, panel, screws, connectors and cable routing                  | No loose hardware, no sharp bends, no cable supporting the panel                         |
| PV polarity             | Measure DC voltage at the panel lead before connection                        | Positive and negative match the connector markings                                       |
| PV open-circuit voltage | Measure with the panel disconnected and compare with the label                | Below the 30 V maximum, including a cold-temperature margin                              |
| Battery output          | Measure Output 1 and Output 2 with a calibrated meter under the expected load | Output 1 near the published constant 12 V; Output 2 within the 9–12.6 V operating window |
| Connector engagement    | Pull-test the mated connectors gently and inspect the locking feature         | Fully seated, keyed and locked; no movement of contacts                                  |
| Load current            | Measure with a clamp meter or inline meter                                    | Within the 2.0 A maximum continuous discharge and with margin                            |
| Charging behaviour      | Compare battery voltage before and after a period of illumination             | Voltage rises when the panel has sufficient irradiance and temperature is in range       |
| Telemetry               | Confirm the Hub receives battery data over the configured LoRaWAN link        | Voltage, current, SOC, temperature, error and firmware fields are present                |
| Documentation           | Photograph and record the site baseline                                       | Asset ID, date, tilt, direction, readings and installer recorded                         |

Because the pack contains a heater and BMS, first power-up in cold weather can show a lower available voltage or a temperature-related charge restriction. Treat a cold reading as a diagnostic clue, not automatically as a faulty battery. Allow the pack to reach a safe temperature, confirm that the heater and BMS are operating as intended, and compare the reading with the error bit definitions.

### Worked calculations and sizing examples

All calculations below are illustrative worked examples, not manufacturer guarantees. They use the published nameplate values and clearly stated assumptions. Real runtime depends on load duty cycle, conversion efficiency, temperature, battery age, depth of discharge, self-consumption, solar irradiance and the exact load connected.

#### Example 1 — Nameplate energy and usable energy

The datasheet gives 5,200 mAh and 10.8 V nominal. The published rated energy is 56.16 Wh. The relationship is `5.2 Ah × 10.8 V = 56.16 Wh`. That confirms the nameplate arithmetic, but it does not mean all 56.16 Wh can be used without limit. Suppose a conservative design reserves 15% for ageing and end-of-life margin and uses only 80% of the remaining energy for a critical load. Then the planning energy is:

`56.16 Wh × 0.80 × 0.85 ≈ 38.2 Wh`.

If the load draws an average of 1.0 W, the first-order runtime is `38.2 Wh ÷ 1.0 W ≈ 38 hours`. At an average 2.0 W it is about 19 hours; at 3.0 W it is about 12.7 hours. These are planning estimates only. A 2.0 A discharge at the low end of the voltage window is also a current limit question, not just an energy question: confirm that the load's peak current stays below 2.0 A and that it does not coincide with a cold, low-SOC condition.

#### Example 2 — Charge current and solar time

The maximum continuous charge current is 1.0 A, and the PV input typical rating is 18 V at 1.0 A. The theoretical power at the typical input point is `18 V × 1.0 A = 18 W`. A real panel will rarely deliver its nameplate power for a whole day because irradiance, temperature, shading, panel angle and charge-controller efficiency vary. Suppose the average effective charging power over a useful solar day is 6 W and the charger conversion efficiency is assumed to be 85%. Then the energy delivered to the battery in 5 effective sun hours is approximately:

`6 W × 5 h × 0.85 ≈ 25.5 Wh`.

That is roughly 45% of the 56.16 Wh nameplate energy. If the load consumes 15 Wh per day and the site receives only 3 effective sun hours at 6 W, the energy delivered is about `6 × 3 × 0.85 ≈ 15.3 Wh`, leaving almost no margin for a cloudy day. This is why a load calculation must be based on a worst-case seasonal solar period, not on a bright-day measurement.

#### Example 3 — Load energy budget

Suppose a RAK2560 Sensor Hub with a small probe reports every 15 minutes. Assume an average complete-system load of 4 mA at 12 V. The average power is `12 V × 0.004 A = 0.048 W`. Over 24 hours the load consumes `0.048 W × 24 h ≈ 1.15 Wh`. A 10-day no-sun period would require about `11.5 Wh`, which is well inside the nameplate energy but still needs a margin for low temperature, ageing and converter losses. If the same installation adds a continuously powered third-party sensor that raises the average load to 60 mA at 12 V, the power becomes `12 × 0.060 = 0.72 W` and daily energy becomes about `17.3 Wh`; the 10-day no-sun requirement becomes about `173 Wh`, far beyond one RAK9154. This comparison shows why the battery must be sized from measured or calculated average power, not from the number of screws or probes.

#### Example 4 — Voltage-drop check for a long load cable

The reviewed RAK9154 documentation does not publish a maximum cable length or a voltage-drop figure. A voltage-drop calculation is still useful as an explicit design check. Suppose the load cable has two conductors of 0.75 mm² copper, a one-way length of 20 m, and carries 0.5 A. The resistance of copper at 20 °C is about 0.0175 Ω·mm²/m, so the loop resistance is approximately `2 × 20 m × 0.0175 / 0.75 ≈ 1.87 Ω`. The drop is `I × R = 0.5 A × 1.87 Ω ≈ 0.94 V`. At 12 V this is about 7.8%. On a 9–12.6 V output, that drop can push a load below its minimum input voltage. Use a shorter cable, a larger conductor, or a load with a wider input range, and measure the voltage at the load under realistic current rather than assuming the battery terminal voltage reaches the device.

### Payload decoding and telemetry

The RAK9154 data is carried as RAK IPSO-style sensor data units in a Sensor Hub uplink. Each unit has a one-byte identifier, a one-byte RAK IPSO data type and a variable-length value. The reviewed decoder page defines the following fields for the solar battery.

| Field               | RAK IPSO type | Data type             | Value range and scale                       | Engineering interpretation                                |
| ------------------- | ------------- | --------------------- | ------------------------------------------- | --------------------------------------------------------- |
| Battery voltage     | `0xBA`        | U16                   | 0–0x05DC, 0.01 V                            | Multiply the unsigned value by 0.01                       |
| Battery current     | `0xB9`        | S16                   | −150 to 150, 0.01 A                         | Signed value; follow the page's sign convention           |
| State of charge     | `0xB8`        | U16 / one-byte sample | 1–100, page states a 0.01 conversion factor | The official sample multiplies 69 by 0.01 and reports 69% |
| Average temperature | `0x67`        | S16                   | −30 to 105, 0.1 °C                          | Signed temperature in degrees Celsius                     |
| Battery errors      | `0xF3`        | U16                   | bit field                                   | See the error bit table below                             |
| BMS firmware        | `0xF3`        | U16                   | Vxx.xx                                      | The official sample maps `0x0002` to V00.02               |

The official example payload is:

`007e09480715ba046416b9004317b84518670d2e19f300001af30002`

The page decodes it as serial number `94807`, battery voltage `11.24 V`, current `0.67 A`, state of charge `69%`, average temperature `21.0 °C`, error `0x0000` (no error) and BMS firmware `V00.02`. The unit boundaries in the example are: serial number ID `00`, type `7e`, three-byte value `094807`; voltage ID `15`, type `ba`, value `0464`; current ID `16`, type `b9`, value `0043`; SOC ID `17`, type `b8`, value `45`; temperature ID `18`, type `67`, value `00d2`; error ID `19`, type `f3`, value `0000`; firmware ID `1a`, type `f3`, value `0002`.

| Error bit  | Official meaning                   | Action when set                                                                      |
| ---------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| Bits 0–5   | Reserved                           | Ignore for normal diagnostics; do not assign an undocumented meaning                 |
| Bit 6      | Over-voltage protection            | Check PV voltage and charger state; isolate the panel if voltage is excessive        |
| Bit 7      | Charge over-current protection     | Check panel current and wiring; do not parallel an uncontrolled charger              |
| Bit 8      | Charge low-temperature protection  | Allow the pack to warm; verify heater operation and ambient conditions               |
| Bit 9      | Charge high-temperature protection | Reduce solar exposure or improve ventilation; stop charging until cool               |
| Bit 10     | Charge short-circuit protection    | Inspect PV leads and connectors for damage or water ingress                          |
| Bit 11     | Charge over-current lock           | Remove the fault, inspect the installation and follow the official recovery guidance |
| Bits 12–15 | Reserved                           | Do not infer additional faults                                                       |

The decoder page's sample battery-error entry `0x0040` is labelled “no error,” but bit 6 of the same table is defined as over-voltage protection fault. The numerical conflict should be treated as a documentation issue to verify with the current RAKwireless decoder or firmware. Do not dismiss a real `0x0040` reading without checking the pack, panel voltage and firmware version. The following Python example is an explanatory decoder adapted from the official payload structure; it was not executed during this review and is not a substitute for the current official decoder.

```python
#Illustrative RAK9154 payload decoder (not executed in this review).
#Payload: 007e09480715ba046416b9004317b84518670d2e19f300001af30002

import struct

PAYLOAD = "007e09480715ba046416b9004317b84518670d2e19f300001af30002"
data = bytes.fromhex(PAYLOAD)

#The sample follows the official unit sequence:
#id, type, value_bytes for serial, voltage, current, SOC,
#temperature, error and firmware.
i = 0
serial_id, serial_type = data[i], data[i + 1]
serial = int.from_bytes(data[i + 3:i + 6], "big")
i += 6

voltage_id, voltage_type = data[i], data[i + 1]
voltage_raw = int.from_bytes(data[i + 2:i + 4], "big")
voltage_v = voltage_raw * 0.01
i += 4

current_id, current_type = data[i], data[i + 1]
current_raw = int.from_bytes(data[i + 2:i + 4], "big", signed=True)
current_a = current_raw * 0.01
i += 4

soc_id, soc_type, soc_raw = data[i], data[i + 1], data[i + 2]
soc_percent = soc_raw * 0.01 * 100
i += 3

temp_id, temp_type = data[i], data[i + 1]
temp_raw = int.from_bytes(data[i + 2:i + 4], "big", signed=True)
temp_c = temp_raw * 0.1
i += 4

err_id, err_type = data[i], data[i + 1]
error = int.from_bytes(data[i + 2:i + 4], "big")
i += 4

fw_id, fw_type = data[i], data[i + 1]
fw_raw = int.from_bytes(data[i + 2:i + 4], "big")
firmware = f"V{fw_raw // 100:02d}.{fw_raw % 100:02d}"

print({
    "serial": serial,
    "voltage_v": round(voltage_v, 2),
    "current_a": round(current_a, 2),
    "soc_percent": round(soc_percent, 1),
    "temperature_c": round(temp_c, 1),
    "error_hex": f"0x{error:04X}",
    "firmware": firmware,
})
```

The example deliberately prints a diagnostic dictionary rather than silently interpreting error bits. In a production decoder, decode each bit with the table above, reject an unknown payload length, validate the unit order and record the raw frame so that a disagreement between the firmware and the documentation can be investigated.

### Deployment scenarios

#### Scenario A — Remote weather station with a RAK2560 Hub

A RAK2560 Hub with a temperature/humidity probe is mounted on a pole in a field with no mains power. The RAK9154 is mounted on the back of a small panel at the same pole. Output 1 powers the Hub. The design calculates the average power from the reporting interval and the sensor duty cycle, adds a 30–50% margin for cloudy weather in the worst month, and checks that the full-system current remains below 2.0 A. Telemetry is configured to report battery voltage, SOC and error bits so that the operator can detect a failing panel or a declining battery before the site goes offline.

#### Scenario B — Solar-powered Sensor Hub with a Probe IO

A RAK2560 Hub is joined to a Probe IO that reads an RS-485 soil sensor. The Probe IO needs external 12 V DC, so the array and battery must be sized for the Probe IO plus Hub load, not for the Hub alone. The installer checks the Probe IO supply current, the sensor heater or excitation current and the total average load. If the load exceeds the battery's continuous discharge limit or the solar budget, a larger external supply or a different power architecture is required. The RAK9154 is a useful building block, but it is not an unlimited 12 V source.

#### Scenario C — Temporary monitoring after a storm

A temporary monitoring station needs a battery that can be carried to the site and charged from a portable solar panel. The pack is transported at a reduced SOC and charged in daylight before the logging campaign starts. The operator records the battery voltage and temperature at handover, confirms the panel connector is clean and dry, and keeps the unit out of standing water. If the site is cold, the heater and charge-temperature limits must be respected; a battery that is cold-soaked may not accept charge until it warms.

#### Scenario D — Coastal or high-humidity site

The RAK9154 is installed on a galvanised pole near a coastline. The installer uses a drip loop, applies compatible sealing where allowed, inspects the connector shells for corrosion and checks that the pole bracket is not creating a galvanic couple. Working humidity is specified as 20–80% RH, so condensation, salt spray and direct rain must be managed through mounting orientation and cable routing. After the first wet season, inspect the PV connector, live contacts and mounting hardware rather than waiting for a telemetry fault.

#### Scenario E — Indoor bench verification

A technician verifies a returned unit on a bench before shipping it to a remote site. The battery is not connected to a solar panel unless the bench has a current-limited solar simulator or a suitable panel. The technician measures both outputs with a dummy load, checks the SOC and error fields through a compatible Sensor Hub, and records the firmware version. Do not use a high-current bench supply to force charge into the pack; the integrated charger expects a photovoltaic source within its published limits.

### Acceptance testing and performance baseline

Acceptance testing should demonstrate that the installation is mechanically sound, electrically within specification and observable through telemetry. The table below is a practical checklist for a solar battery deployment.

| Test area               | Test method                                                   | Acceptance evidence                                               |
| ----------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------- |
| Mechanical security     | Hand-check bracket, panel, screws and pole strips             | No movement, no stripped threads, no cable tension                |
| Panel orientation       | Record compass direction and tilt; inspect shading at midday  | Documented orientation with no avoidable shading                  |
| PV open-circuit voltage | Measure at the panel connector under expected cold conditions | Below 30 V with margin                                            |
| PV polarity             | Verify positive and negative before mating                    | No reverse-polarity risk                                          |
| Output voltage          | Measure Output 1 and Output 2 under load                      | Within published ranges; stable during a load step                |
| Output current          | Measure peak and average load                                 | Peak below 2.0 A continuous limit; average fits the energy budget |
| Connector sealing       | Inspect keyed connection, locking nut and drip loop           | All mated and mechanically locked                                 |
| BMS telemetry           | Read voltage, current, SOC, temperature, error and firmware   | Plausible values and no unexplained active fault                  |
| Charge response         | Observe voltage and current over a daylight period            | Battery accepts charge when irradiance and temperature permit     |
| Label and documentation | Check model, serial, certificates and invoice                 | RAK9154 identity matches procurement record                       |

A useful baseline includes the date, time, panel voltage, battery voltage, battery current, SOC, temperature, Hub firmware and the weather. Repeat the same measurement at the same time of day after one week and one month. A declining SOC at the same load and similar weather is a warning that the panel is shaded, dirty, failing or undersized. A rising error count or a temperature that diverges from ambient is a reason to inspect the pack and its connectors.

### Maintenance and inspection

The reviewed official maintenance text is specific: in a dry and ventilated environment, recharge the battery once a month during storage; under normal-temperature storage conditions, charge and discharge once a month with the standard charger; and if the module will be stored for more than 30 days, adjust it to 40% SOC after charging. The detailed storage section gives the temperature limits and recommends 40% SOC. For a deployed unit, monthly telemetry review plus periodic physical inspection is a practical interpretation of those requirements.

| Interval               | Task                                                                        | Record                                     |
| ---------------------- | --------------------------------------------------------------------------- | ------------------------------------------ |
| Monthly                | Review SOC trend, battery voltage, current and BMS error bits               | Trend graph and any active bits            |
| Monthly during storage | Recharge and, if stored more than 30 days, return to 40% SOC                | Storage log and measured voltage           |
| Quarterly              | Inspect panel surface, bracket, strips, screws and cable glands             | Photographs and torque check               |
| After severe weather   | Inspect for water ingress, cable abrasion, loose fasteners and panel damage | Incident record and corrective action      |
| Annually               | Measure output under a known load and compare with baseline                 | Voltage/current reading and pass/fail note |
| Before redeployment    | Check firmware, error history and physical condition                        | Asset release record                       |

Keep the pack clean and ventilated. Do not store or use it at high temperature, near heat sources, in high static or high electromagnetic environments, or under heavy pressure. Do not let it become wet or immersed. If smoke, high heat, discolouration or deformation is observed, stop using the pack, isolate it if safe to do so and contact a professional service organisation. Waste batteries must be recycled by a professional agency; do not incinerate or discard them in ordinary waste.

### Troubleshooting

| Symptom                                                    | Likely cause                                                                                    | Fix                                                                                                                          |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| No voltage on either output                                | Battery deeply discharged, BMS protection active or connector not seated                        | Remove the load, check connector seating, measure at the official test points and allow charging in a safe temperature range |
| Output 1 is present but Output 2 is low                    | Output 2 follows the battery voltage; the pack may be near the low end of its operating window  | Charge the pack and verify the load's minimum input voltage                                                                  |
| Battery does not charge in cold weather                    | Charging below 0 °C is outside the published range; cold-temperature protection may be active   | Allow the pack to warm, check the heater and review bit 8 in telemetry                                                       |
| Battery does not charge in very hot weather                | High-temperature protection or excessive panel temperature                                      | Improve ventilation or shading without covering the panel, and review bit 9                                                  |
| Charging current is lower than expected                    | Panel irradiance, shading, angle, temperature or charger current limit                          | Measure panel open-circuit voltage and irradiance, clean the panel and adjust orientation                                    |
| SOC falls despite daylight                                 | Load exceeds daily solar input, panel is shaded, battery is aged or a connector is intermittent | Recalculate the energy budget, inspect the panel and cable, and compare voltage/current with baseline                        |
| Telemetry shows a plausible voltage but impossible current | Sign convention or decoder length error                                                         | Validate the frame against the official sample and confirm the signed 16-bit interpretation                                  |
| Error `0x0040` is labelled “no error” by a decoder         | Documentation conflict: bit 6 is defined as over-voltage protection in the bit table            | Do not assume the pack is healthy; verify decoder version, panel voltage and actual error handling                           |
| Water is visible in a connector                            | Damaged seal, incorrect mating, cable strain or missing drip loop                               | Isolate the connector, clean and dry it, replace damaged parts and re-route the cable                                        |
| Mounting bracket loosens                                   | Pole diameter outside 55–80 mm, strips not tight or fasteners not secured                       | Use a compatible bracket or larger steel strip and inspect the pole surface                                                  |
| Battery voltage recovers immediately after removing load   | Internal resistance, low SOC or cold temperature                                                | Charge the pack, warm it if permitted, and repeat the load test with a known load                                            |
| Firmware field looks wrong                                 | Decoder grouping or firmware format mismatch                                                    | Compare with the official sample and confirm the decoder page revision                                                       |

### Frequently asked questions

**Is the RAK9154 the same as the RAK9154 Solar Battery Lite?** The official overview and datasheet call it the RAK9154 Solar Battery, while the payload-decoder page heading adds “Lite.” The reviewed sources do not establish a separate reduced-capacity model. Ask the seller to confirm the model, capacity and datasheet.

**Does the RAK9154 include the solar panel?** The installation guide shows the battery mounted on the back of a solar panel and a panel lead connected to the PV input. The reviewed pages do not publish a complete packing list, so confirm whether the panel is included in the exact retailer shipment.

**Can I use the RAK9154 with a RAK2560 Sensor Hub?** Yes. The product description says it was created to power the RAK Sensor Hub, and Output 1 is a constant 12 V output for the Sensor Hub. Use the correct SP1110/P5 cable and observe the current limits.

**Can I add a Probe IO to the Sensor Hub?** The Sensor Hub ecosystem supports Probe IO, but Probe IO requires external 12 V DC and cannot run solely from Hub batteries. Size the RAK9154 for the combined load and confirm the current and solar budget.

**What solar panel should I connect?** The official PV input typical rating is 18 V at 1.0 A, and the maximum open-circuit voltage is 30 V. Choose a panel whose cold open-circuit voltage remains below 30 V and whose current does not exceed the charger's rating. The reviewed pages do not publish a panel model or a complete panel specification.

**Can I connect two solar panels in parallel?** The reviewed documentation does not establish a parallel-panel configuration or a higher input-current allowance. Do not assume that two panels are supported simply because the connector is rated for 1 A; check with RAKwireless and size the charger input.

**Can the outputs power a 24 V device?** No. Output 1 is constant 12 V and Output 2 is 9–12.6 V. A 24 V load requires a different power architecture.

**Can I use Output 2 for a device that expects 12 V?** Only if the device tolerates the full 9–12.6 V range and its minimum input voltage is safely below the lowest operating voltage. Output 1 is the documented constant 12 V output for the Sensor Hub.

**What is the maximum discharge current?** The datasheet states 2.0 A maximum continuous discharge, equivalent to 0.4 C. Do not size a load to run continuously at that limit without margin.

**How long will the battery last?** Runtime depends on load, temperature, usable depth of discharge, ageing and solar input. The nameplate energy is 56.16 Wh. Use the worked calculation method above and measure the real load rather than quoting a single runtime.

**How should I store the battery?** The detailed storage section specifies 40% SOC, below 3 months at −20 to 55 °C and above 3 months at 0 to 25 °C, with a clean, ventilated, cool environment. Recharge once a month during storage and adjust to 40% SOC if storing more than 30 days.

**Is the RAK9154 waterproof?** The connectors are described as IP67 and the battery is intended for outdoor solar installations, but the documentation warns against getting the product wet or soaking it. Use proper connector mating, drip loops, strain relief and a sound mounting location. Do not immerse the enclosure.

**Can I open the battery and replace cells?** The reviewed documentation treats the pack as an integrated battery system and says installation and maintenance must be performed by professional technicians. Do not open the enclosure or substitute cells unless an approved service procedure exists.

**What do the BMS error bits mean?** Bits 6–11 cover over-voltage, charge over-current, charge low-temperature, charge high-temperature, charge short-circuit and charge over-current lock. Confirm the bit mapping against the current official decoder because the reviewed page contains a sample-labelling conflict.

**Can I ship a fully charged unit?** The stated transport SOC ranges are ≤40% for sea freight and ≤30% for air freight. Follow carrier dangerous-goods rules and do not assume a fully charged pack is acceptable for transport.

**Does the pack need a heater in warm climates?** The heater is integrated. Its control is part of the battery system; do not assume it can be disabled or that it makes charging safe at every temperature. Follow the published charge and discharge temperature limits.

### Downloads and technical documents

| Resource                       | Link                                                                                                | Purpose                                                                     |
| ------------------------------ | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| RAK9154 product overview       | https://docs.rakwireless.com/product-categories/accessories/rak9154/overview/                       | Product description, features and resource links                            |
| RAK9154 datasheet              | https://docs.rakwireless.com/product-categories/accessories/rak9154/datasheet/                      | Electrical, mechanical, environmental, connector and storage specifications |
| RAK9154 installation guide     | https://docs.rakwireless.com/product-categories/accessories/rak9154/installation-guide/             | Bracket, panel, PV input and output connection sequence                     |
| RAK9154 payload decoder        | https://docs.rakwireless.com/product-categories/accessories/rak9154/payload-decoder/                | Sensor Hub data-unit definitions, example payload and BMS error table       |
| RAK9154 CE certification       | https://downloads.rakwireless.com/Accessories/RAK9154/Certification/RAK9154\_CE\_Certification.pdf  | CE compliance document                                                      |
| RAK9154 FCC certification      | https://downloads.rakwireless.com/Accessories/RAK9154/Certification/RAK9154\_FCC\_Certification.pdf | FCC compliance document                                                     |
| RAK9154 RoHS report            | https://downloads.rakwireless.com/Accessories/RAK9154/Certification/RAK9154\_RoHS\_Report.pdf       | RoHS compliance report                                                      |
| Product image                  | https://images.docs.rakwireless.com/accessories/rak9154/rak9154.webp                                | Product appearance                                                          |
| Dimension drawing              | https://images.docs.rakwireless.com/accessories/rak9154/datasheet/2.dimensions-and-interfaces.png   | Mechanical interface reference                                              |
| Electrical and wiring diagrams | https://images.docs.rakwireless.com/accessories/rak9154/datasheet/4.wiring-diagram.png              | Connector and wiring reference                                              |
| RAK2560 Sensor Hub ecosystem   | https://docs.rakwireless.com/product-categories/wisnode/rak2560/overview/                           | Target load and system context                                              |

### References and validation

This review used the official RAKwireless RAK9154 overview, datasheet, installation guide and payload-decoder pages, together with the product images and certification links published for the RAK9154. The workbook and retailer wording was compared with the official model name and the “Lite” decoder-page heading. No RAK9154 hardware was installed, charged, discharged or tested. The reviewed sources do not publish a complete packing list, a maximum external cable length, a formal voltage-drop limit or a single unambiguous storage-temperature table; those limitations are preserved above rather than filled with unverified values. The sample decoder in this page is an explanatory adaptation and was not executed, and the `0x0040` error-label conflict is flagged for verification against the current official decoder and firmware.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK2470 Outdoor RS485 Modbus to LoRaWAN Converter](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK7590 Field Tester Pad](rak-rak7590-lorawan-field-tester-tablet.md)
