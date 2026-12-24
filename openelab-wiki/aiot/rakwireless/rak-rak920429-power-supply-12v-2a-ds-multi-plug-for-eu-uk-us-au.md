---
keywords:
  - RAK920429 power supply
  - RAK 920429 12V 2A
  - RAK920429 multi-plug adapter
  - RAK920429 EU UK US AU
  - 12V 2A power adapter RAKwireless
  - RAK-920429 power supply
  - RAK920429 datasheet
  - RAK920429 pinout
  - RAK920429 compatibility
  - 12V DC power budget
  - 12V DC voltage drop
  - interchangeable mains plugs
  - RAK9150 PSU difference
  - Sensor Hub external power
  - LoRaWAN power supply commissioning
  - 12V 2A adapter safety
description: >-
  RAK920429 12 V 2 A multi-plug power supply guide for EU, UK, US and AU
  installations: documented facts, source gaps, safe plug selection, connector
  and polarity checks, worked power-budget and voltage
---

# RAK920429 Power Supply 12 V 2 A Multi-Plug: EU, UK, US and AU Commissioning Guide

{% hint style="info" %}
**Exact retailer listing:** **RAKwireless RAK 920429 Power Supply 12V-2A/DS/Multi-Plug for EU/UK/US/AU**, shown at IoT-Shop under SKU **RAK-920429**.

**Critical source gap:** no RAKwireless store page, product manual or official datasheet specifically for **920429** was located during this review. The retailer establishes only the listed name, SKU, price, nominal **12 V / 2 A** rating and supplied **EU, UK, US and AU** plug families; it does not publish a connector drawing, polarity, AC input range, efficiency, protection set, cable length, enclosure rating or operating-temperature data. The letters **DS** in the listing title are not explained, and they are not treated here as proof that a separate datasheet exists.

Two official RAKwireless accessories are often mistaken for this part. The **Sensor Hub Accessories “External Power”** option (collection SKU **920298**) is a **12 V / 1 A** adapter with US, EU, UK, JP or AU plug choices; it is **not proven to be RAK920429**. The **RAK9150 PSU** (model document **PSU12015002**, store SKU **920514**) is a different **12 V / 1.5 A, 18 W, IP67** supply intended for gateways such as RAK7267 and RAK7240V2/CV2. Neither listing supplies specifications for the 920429. Confirm the physical label, DC connector, polarity, maximum continuous load and regional certification with the seller or RAKwireless support before connecting this supply to any device.
{% endhint %}

### Quick answer: what can be established about the RAK920429?

The RAK920429 is presented by its retailer as a compact-style mains-to-12 V DC power adapter for RAKwireless and other IoT equipment, packaged for international use through interchangeable EU, UK, US and AU mains plugs. The nominal arithmetic is straightforward: 12 V multiplied by 2 A is 24 W. That calculation describes the headline rating only. It does **not** establish continuous-power capability at every ambient temperature, the regulation tolerance, the maximum ripple, the DC connector type, its polarity, the AC voltage range, whether the output is floating, or which safety and EMC approvals apply.

This guide therefore separates four kinds of information:

| Evidence level                          | What it means                                                                  | Examples on this page                                                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Retailer-stated                         | Appears in the product listing and still needs a label or seller confirmation  | RAK-920429; 12 V / 2 A; EU, UK, US and AU plugs; €11.78 including VAT                                             |
| Official RAKwireless, different product | Reliable manufacturer documentation, but must not be transferred to the 920429 | Sensor Hub External Power 12 V / 1 A; RAK9150 PSU 12 V / 1.5 A and IP67                                           |
| Computed here                           | Physics or arithmetic based on explicit assumptions                            | 24 W nominal output; cable voltage drop; AC input current at assumed efficiency                                   |
| Must be confirmed                       | No reliable source was found for this exact part                               | DC barrel or terminal size; polarity; input voltage range; cable gauge; protections; IP rating; temperature range |

![RAK9150 PSU overview from the official datasheet](https://images.docs.rakwireless.com/accessories/psu-12015002/psu-overview.png)

_For scale and document-family orientation only: this official image shows the **different RAK9150 PSU (PSU12015002, store SKU 920514), rated 12 V / 1.5 A, not RAK920429**. Its enclosure, strain relief, cables and connector must not be used to infer the appearance or specifications of the 920429. Source: RAKwireless RAK9150 PSU datasheet._

No verified photograph of the 920429 was available from a manufacturer-controlled source. A retailer thumbnail is not enough to determine connector bore diameter, centre-pin diameter, polarity or plug construction, so this guide deliberately does not present one as an engineering reference.

### Product identity and catalogue consistency

The same nominal part appears under slightly different descriptions. Those wording differences matter when ordering, receiving stock or opening a support case.

| Field                                        | What was found                                                    | Practical interpretation                                                                  |
| -------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| OpenELAB/catalogue title used for this guide | RAK920429 Power Supply 12 V 2 A / DS / Multi-Plug for EU/UK/US/AU | Search title for this page                                                                |
| Retailer product name                        | RAK 920429 Power Supply 12V-2A/DS/Multi-Plug for EU/UK/US/AU      | Treat “12V-2A” as 12 V, 2 A nominal                                                       |
| Retailer SKU                                 | RAK-920429                                                        | Keep the hyphen when corresponding with the retailer                                      |
| Brand                                        | RAKwireless                                                       | Brand name alone does not make every technical value manufacturer-verified                |
| Retail price captured                        | €11.78 including 19% VAT                                          | Price and tax display can vary by destination and date                                    |
| Manufacturer page or exact manual            | Not located                                                       | Ask the seller to supply the controlled datasheet and declaration documents               |
| “DS” suffix                                  | Present in the listing title but unexplained                      | Do not assume it means a dual supply, DC switch, datasheet revision or specific connector |
| Plug coverage named by retailer              | EU, UK, US and AU                                                 | A multi-region kit does not automatically prove wide-range AC input                       |

The absence of a public 920429 document is a procurement risk, not evidence that the product is unsuitable. It simply means the buyer should obtain the exact label artwork or datasheet from the seller before design sign-off. A photograph of the actual rear label and output face is more useful than a generic catalogue thumbnail because it can reveal the AC ratings, model suffix and connector construction.

### Regional plug options and mains compatibility

The retailer lists plugs for four major markets. The table below translates those regional labels into the common plug families a buyer may encounter. It is a recognition guide, **not** a declaration of the exact pins, grounding arrangement, fuse or certifications supplied with the 920429.

| Market named in listing | Common wall-plug family in that market                        | What must still be verified on the 920429 package                                                                                                 |
| ----------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| European Union          | Type C two-pin, with Type E/F earthed sockets also widespread | Exact plug family supplied; pin diameter; recess compatibility; output across 230 V nominal mains; CE-related documentation for the exact version |
| United Kingdom          | Type G, three rectangular pins                                | Whether the adapter is moulded or a clip-on; fuse arrangement and rating; retention; output at 230 V nominal mains                                |
| United States           | Type A two flat pins or Type B grounded three-pin             | Which US clip is included; 120 V nominal operation; whether a grounded version exists; applicable North American approvals                        |
| Australia               | Type I angled flat pins                                       | Pin insulation, socket fit, 230 V nominal operation and Australian/New Zealand electrical documentation                                           |

A plug may physically enter a socket while the adapter remains electrically inappropriate. Three checks must pass before use:

1. **Mechanical fit.** The chosen clip or plug must seat fully without forcing, leave no exposed live metal, and lock or latch as designed. Do not use a loose travel adapter in front of high-power or permanently installed equipment.
2. **Input label match.** The mains nameplate on the 920429 body must permit the local nominal voltage and frequency. A 230 V-only adapter is not made universal by changing the plug; a 120 V-only adapter is not safe on 230 V simply because a different clip fits.
3. **Regional safety documentation.** Confirm the marking and approval relevant to the region of installation. If the exact suffix has no evidence of that approval, escalate the question before permanent deployment.

Do not infer 100–240 V operation from the presence of several plugs. Many multi-plug kits contain a single wide-range adapter, but others have region-specific input versions. Likewise, the UK plug family normally incorporates a fuse, while the 920429’s actual fuse arrangement is not established by the retailer text. That distinction belongs on the pre-purchase checklist.

### What a 12 V / 2 A rating can and cannot tell you

The retailer’s **12 V 2 A** description supports a nominal output calculation:

`P_output(nominal) = V_output × I_output = 12 V × 2 A = 24 W`

This is the maximum DC arithmetic available from the headline values. It is not a measured test result, and it is not automatically a continuous-duty rating for an enclosed cabinet, a hot roof space or every regional plug variant. No 920429 derating curve was available, so the page cannot state a manufacturer-approved percentage of rated current at elevated temperature.

The relationship still provides a useful early screen. A load whose steady-state demand is close to 2 A leaves little room for start-up surge, tolerance or future sensors. A load that is visibly marked “12 V, 1 A” is not guaranteed to work from this adapter: its connector, polarity and brief inrush must also match, and the adapter must be approved for that load profile.

| Nominal DC load at 12 V | Arithmetic power | Share of the 24 W headline value | Interpretation                                                                   |
| ----------------------: | ---------------: | -------------------------------: | -------------------------------------------------------------------------------- |
|                  0.25 A |              3 W |                            12.5% | Light load; no conclusion about minimum-load stability is available              |
|                  0.50 A |              6 W |                              25% | Substantial arithmetic headroom, still subject to connector verification         |
|                  0.80 A |            9.6 W |                              40% | Common class of small gateway or hub load if the label agrees                    |
|                  1.00 A |             12 W |                              50% | Half the headline power; confirm actual continuous rating                        |
|                  1.20 A |           14.4 W |                              60% | Suitable for planning only, not approval                                         |
|                  1.50 A |             18 W |                              75% | Equal to the official RAK9150 rating, but that does not prove 920429 performance |
|                  1.80 A |           21.6 W |                              90% | Little margin for surge or derating; verify with the supplier                    |
|                  2.00 A |             24 W |                             100% | Headline maximum; do not assume it is guaranteed continuously at any ambient     |

The output voltage at the actual device matters as much as the current number. A supply called “12 V” can have a tolerance, regulation slope, ripple and cable loss. None of those parameters is established for the 920429 here. Measure the fitted system and compare it with the device’s own input window rather than treating 12.0 V as an exact, universal pass value.

### Compatibility: how to assess a device without guessing

The retailer claims compatibility with RAKwireless devices and other electronic systems. That is useful marketing context but not a compatibility matrix. Compatibility requires all of the following to agree: nominal voltage, permissible voltage range, current demand including surge, connector geometry, polarity, pin assignment, ripple and noise tolerance, isolation/grounding expectations, environmental location and regulatory approval.

| Device or product family                                                | Relevant documented fact                                                                                     | Status with RAK920429                                                                                                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAK9150 gateway supply family                                           | Official RAK9150 PSU is 12 V / 1.5 A, 18 W and intended for gateways such as RAK7267 and RAK7240V2/CV2       | Do not substitute by name alone: the official RAK9150 has a documented four-position DC connector and IP67 housing                                         |
| RAK Sensor Hub ecosystem                                                | Official Sensor Hub Accessories “External Power” is a separate 12 V / 1 A option with its own collection SKU | RAK920429 is not proven to be that option; confirm connector and exact compatibility with RAK support                                                      |
| RAK2470 and other 12 V-capable field devices                            | Device input range and connector are defined by the device datasheet, not by a generic 12 V adapter          | Check whether 12 V is in range, polarity matches, and the connector is compatible; many field devices use locking circular connectors rather than a barrel |
| Gateways, switches, modems and LED/power accessories from third parties | Requirements differ widely                                                                                   | Use the device’s certified power supply or obtain written confirmation that the 920429 meets all input limits                                              |

A “12 V” label on two devices is not enough. The most common mistakes are forcing an approximate barrel connector, assuming centre-positive polarity, and powering a device through a connector that combines data and power. In particular, do not adapt the 920429 into an M12, SP11, RJ45, USB or PoE port merely because voltages sound similar. Pin mapping and protection differ.

### 920429 versus the two official RAKwireless accessories

Because official documents for nearby accessories exist, it is tempting to copy their numbers onto the 920429. That would be unreliable. The comparison below shows why the distinction matters.

| Attribute             | RAK920429, retailer evidence                   | Sensor Hub Accessories “External Power”                                   | RAK9150 PSU                                                                                          |
| --------------------- | ---------------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Identity established  | Product title and retailer SKU RAK-920429      | Option within Sensor Hub Accessories collection, SKU 920298               | Product RAK9150; document family PSU12015002; store SKU 920514                                       |
| Output                | 12 V, 2 A stated by retailer                   | 12 V, 1 A stated by RAKwireless                                           | 12 V, 1.5 A; 18 W; 18 W is the rated power                                                           |
| Input                 | Not documented for 920429                      | 110/220 V AC stated                                                       | Universal AC input according to the RAK9150 official overview; exact ranges are in its own datasheet |
| Regional plugs        | EU, UK, US, AU named                           | US, EU, UK, JP, AU options                                                | Type A, C, G and I model options                                                                     |
| DC connector          | Unknown; must be confirmed                     | Sensor Hub-specific external-power connection described for the ecosystem | Four-position DC output documented: pin 1 positive, pin 2 negative, pins 3 and 4 not connected       |
| Environmental sealing | Unknown; no IP claim established               | Not transferred from the ecosystem listing                                | IP67-rated enclosure                                                                                 |
| Intended use          | Generic compatibility claimed by retailer      | Sensor Hub power option                                                   | Compatible RAK gateways such as RAK7267 and RAK7240V2/CV2                                            |
| Evidence limitation   | No official 920429 manual or datasheet located | Different product; cannot substitute its current rating on the 920429     | Different product; cannot substitute its enclosure or connector on the 920429                        |

**Decision rule:** use each accessory only for the exact function and device it is documented to support. If a project needs a weather-sealed gateway supply, the official IP67 RAK9150 is the separately documented route. If it needs Sensor Hub external power, use the Sensor Hub accessory or obtain direct confirmation from RAKwireless. The 920429 remains a 12 V / 2 A retailer-described adapter until its own controlled documents are supplied.

![RAK9150 PSU mechanical dimensions, shown only as a different official product for comparison](https://images.docs.rakwireless.com/accessories/psu-12015002/4.psu-mechanical.png)

_Comparison only: the official mechanical drawing of the **different RAK9150 PSU (PSU12015002, 12 V / 1.5 A, SKU 920514)**. These dimensions, cables and mounting points do not describe RAK920429 and must not be used for enclosure design or connector selection. Source: RAKwireless RAK9150 PSU datasheet._

### Understanding the DC side before connecting anything

The highest-risk detail on this page is the unknown DC interface. No source reviewed for this guide establishes whether the 920429 uses a barrel jack, a captive lead, screw terminals, a USB-shaped connector or an industrial locking plug. No bore diameter, centre-pin diameter, pinout or polarity is published in the evidence available. Those details must come from the physical label, the seller’s drawing or RAKwireless support.

Use this safe identification process with the adapter unplugged from mains and from the load:

1. **Read every marking on the adapter body.** Record model, input voltage/frequency, output voltage/current, polarity symbol, indoor/outdoor symbol, efficiency and certification marks. Photograph the complete label rather than a cropped close-up.
2. **Inspect the output mechanically without forcing anything.** Note whether the plug is a barrel, a moulded cable or a multipin connector. Measure only with a suitable connector gauge; never push metal objects into a socket. A retailer photo cannot reliably distinguish, for example, 5.5 × 2.1 mm from 5.5 × 2.5 mm connectors.
3. **Obtain the matching connector specification in writing.** Ask the seller for the manufacturer’s drawing or a response that names connector standard, dimensions, polarity and maximum current. Save that reply with the project records.
4. **Compare with the load’s input specification.** Confirm that the device expects the same voltage, can accept the adapter’s stated tolerance and current capability, and uses an identical connector and polarity. Check whether the device expects a regulated 12 V source and what its permissible range is.
5. **Verify polarity before the first connection if the connector permits safe probing.** With the adapter unplugged from the device, energise it on a protected outlet and measure the output with a correctly rated meter and insulated probes. Compare the result with the adapter marking and the device requirement. Do not proceed if polarity is reversed, unstable, above the device maximum or not clearly documented. A qualified person should perform mains-adjacent measurements.

If a polarity symbol is absent or ambiguous, stop. Reversed 12 V can destroy a device instantly even when the current rating is generous. The image of the RAK9150 elsewhere on this page does not tell you the 920429’s polarity: the official RAK9150 pinout applies only to that different model.

### Worked power-budget method

A power budget should be built from device documentation and measurements, not from adapter labels alone. Use the following method for a single 12 V rail. For devices that accept a wider DC range, use their worst-case current within the range the actual system will deliver.

1. List every load on the adapter: gateway or radio, modem, sensor hub, converters, indicators and any accessory powered from the same output.
2. For each load, record maximum steady-state current at the relevant voltage. Convert power ratings to current only when the device’s input voltage is known: `I = P ÷ V`.
3. Add surge or start-up current separately. A modem or radio may draw a brief transmit pulse above its average current.
4. Add a planning allowance for tolerance, aging, cable drop and future expansion. The allowance is a project decision until the supplier gives derating guidance.
5. Compare the result with the adapter’s **confirmed continuous** rating. Do not use the bare 2 A headline as proof of continuous capability.
6. Confirm that the chosen connector and any splitter are rated for the total current and that a single fault cannot back-feed another load.

Here is an arithmetic example, not a compatibility claim:

| Load in the example                                               | Standing current at 12 V | Transmit or start-up allowance | Planning figure |
| ----------------------------------------------------------------- | -----------------------: | -----------------------------: | --------------: |
| LoRaWAN gateway or radio with an external antenna                 |                   0.45 A |                         0.10 A |          0.55 A |
| Sensor interface or small controller                              |                   0.20 A |                         0.03 A |          0.23 A |
| Cellular modem or secondary communications device                 |                   0.30 A |       0.20 A for a short pulse |          0.50 A |
| Status indicators and converter losses inside the powered devices |                   0.05 A |                         0.00 A |          0.05 A |
| **Total**                                                         |               **1.00 A** |                     **0.33 A** |      **1.33 A** |

At 1.33 A, the arithmetic power is `12 V × 1.33 A = 15.96 W`, or `15.96 ÷ 24 = 66.5%` of the 24 W headline maximum. Even that apparently comfortable result is provisional until the actual supply’s continuous rating and the connector rating are confirmed. If the example is expanded with another 0.5 A load, the planning figure becomes 1.83 A (21.96 W, 91.5% of the headline value). At that point the correct engineering response is not to celebrate being under 2 A; it is to request derating data, measure under worst-case transmit activity and consider a higher-rated or officially matched supply.

A useful quick inequality is:

`Σ I_load(max, at actual voltage) + I_start/surge allowance ≤ I_supply(confirmed continuous, at site ambient)`

The right-hand side must come from the supplier’s confirmed documentation. Until then, the left-hand side can only be compared with the nominal 2 A label as a screening exercise.

### AC input and efficiency: illustrative calculations only

No 920429 efficiency, power factor or AC input-current figure was found. Efficiency is not needed to choose a 12 V output connector, but it matters for outlet loading, heat and battery-backed mains design. The following calculation is deliberately labelled an assumption.

Suppose a load draws the full headline 24 W from the DC output. If a hypothetical adapter is 85% efficient, the AC input power is approximately `24 W ÷ 0.85 = 28.24 W`. At 230 V that is about `28.24 W ÷ 230 V = 0.123 A`; at 115 V it is about `0.246 A`. A lower efficiency of 80% gives 30 W and roughly 0.130 A at 230 V or 0.261 A at 115 V. These are **illustrative** values: the real 920429 efficiency, power factor and current waveform are unknown, so its actual AC current could differ, especially at light load.

| Hypothetical efficiency | Input power at 24 W output | Approximate current at 115 V, unity-power-factor assumption | Approximate current at 230 V, unity-power-factor assumption |
| ----------------------: | -------------------------: | ----------------------------------------------------------: | ----------------------------------------------------------: |
|                     80% |                     30.0 W |                                                     0.261 A |                                                     0.130 A |
|                     85% |                     28.2 W |                                                     0.246 A |                                                     0.123 A |
|                     90% |                     26.7 W |                                                     0.232 A |                                                     0.116 A |

Real AC adapters can have a power factor below one, so current is not always simply watts divided by volts. The table is therefore suitable for understanding scale only. For branch-circuit, UPS or generator sizing, use the actual nameplate input current and local electrical design rules.

### Cable length, conductor size and voltage drop

The 920429 retailer text does not state a DC cable length, conductor cross-section or whether the DC output lead is captive. This matters because voltage lost in a long, thin lead never reaches the load. The supply might show 12.0 V at its own output while a distant radio sees noticeably less.

For a two-wire pair feeding a DC load, the approximate drop is:

`V_drop = I × R_loop = I × 2 × L × r`

where `L` is the one-way cable length in metres, `r` is conductor resistance in ohms per metre at the expected temperature, and the factor of two accounts for the outgoing and return conductors. At 20 °C, approximate copper resistances per metre are 0.0348 Ω/m for 0.5 mm², 0.0232 Ω/m for 0.75 mm², 0.0175 Ω/m for 1.0 mm² and 0.0116 Ω/m for 1.5 mm². These are generic copper figures used for the worked examples, not specs of the RAK920429 cable.

| Generic copper pair and one-way length | Loop resistance | Drop at 1.0 A | Drop at 1.5 A | Drop at 2.0 A | Output from 12.0 V source at 2.0 A, before supply tolerance |
| -------------------------------------- | --------------: | ------------: | ------------: | ------------: | ----------------------------------------------------------: |
| 0.5 mm², 5 m                           |         0.348 Ω |        0.35 V |        0.52 V |        0.70 V |                                                     11.30 V |
| 0.75 mm², 5 m                          |         0.232 Ω |        0.23 V |        0.35 V |        0.46 V |                                                     11.54 V |
| 1.0 mm², 5 m                           |         0.175 Ω |        0.18 V |        0.26 V |        0.35 V |                                                     11.65 V |
| 1.5 mm², 5 m                           |         0.116 Ω |        0.12 V |        0.17 V |        0.23 V |                                                     11.77 V |
| 1.0 mm², 10 m                          |         0.350 Ω |        0.35 V |        0.53 V |        0.70 V |                                                     11.30 V |

At 2 A, even the 0.5 mm² example loses about 5.8% of 12 V, while 1.0 mm² over 5 m loses about 2.9%. This is why a 24 W label cannot be read independently of cable length. The connected device may have a 12 V input with a tolerance, but that tolerance is device-specific and the supply itself may begin below or above 12.0 V. The only defensible check is to measure at the device’s terminals while it performs its highest-current function.

If the measured drop is excessive, the preferred remedies are a shorter output cable, a certified supply with an appropriately sized output cable, or a correctly rated higher-voltage distribution architecture recommended by the equipment manufacturer. Do not solve voltage drop by raising a supply above the device’s specified input voltage, paralleling unknown adapters, or using thin extension leads intended for low-current sensors.

### UPS, PoE, solar and battery distinctions

The 920429 is described as mains-to-12 V DC power supply. It is not documented as any of the following:

| Technology often confused with this adapter | Why it is not the same                                                                                                    | Correct approach                                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| UPS                                         | A UPS stores energy and supplies ride-through; the listing describes an AC/DC adapter, not battery backup                 | Use a UPS appropriate to the load and mains environment, then connect the adapter to its protected outlet  |
| PoE injector                                | PoE distributes power over Ethernet, generally using a much higher DC voltage and negotiated or passive pair arrangements | Use a compliant PoE injector/splitter that matches the powered device; never feed 12 V into Ethernet pairs |
| Solar charge controller or DC/DC converter  | A solar system needs a regulator suited to panel voltage and battery chemistry                                            | Use a certified solar controller and battery compatible with the device’s input range                      |
| Uninterruptible 12 V battery module         | Direct battery voltage varies with state of charge and needs charging, protection and fusing                              | Follow the device manufacturer’s battery and power architecture                                            |
| Power distribution block or fuse box        | An adapter supplies one output; splitting it creates shared fault and current risks                                       | Use a properly rated, fused distribution design for the required load currents                             |

If backup is required, place a suitable UPS upstream of the mains adapter and budget for UPS conversion and runtime. If the site has only 12 V or solar power, do not connect a mains-input adapter to a 12 V battery. Ask the seller for the exact 920429 input topology and approval information; generic retail copy is not sufficient for energy-system design.

### Priorities before procurement

Because controlled technical documents are missing, the purchase decision should be made on evidence rather than assumptions. Request the following items for the exact SKU and regional suffix you intend to order:

| Procurement question                                              | Why it is required                                                        | Acceptable evidence                                    |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------ |
| What are the complete model and regional suffix?                  | A multi-plug family can contain different input variants                  | Packing label or manufacturer quotation                |
| What is the mains input range and frequency?                      | Mechanical plug fit does not prove electrical compatibility               | Nameplate photograph and datasheet or declaration      |
| What is the exact DC connector?                                   | Prevents forcing an incompatible barrel or multi-pin plug                 | Manufacturer drawing with dimensions and pin numbering |
| What is the output polarity and pinout?                           | Reverse polarity can destroy the load                                     | Controlled label/drawing plus safe meter check         |
| What is the continuous output current at the site ambient?        | The 2 A label may be a maximum rather than a guaranteed continuous figure | Derating curve or written manufacturer confirmation    |
| What are voltage tolerance, ripple and noise?                     | Sensitive radios and sensors need clean, stable DC                        | Official electrical table or test report               |
| What protections are included?                                    | Short-circuit, overload and over-voltage behaviour affect fault design    | Official datasheet                                     |
| What are the AC and DC cable lengths and ratings?                 | Voltage drop and strain relief depend on them                             | Drawing or measured delivery inspection                |
| Is the enclosure suitable indoors, outdoors or only in a cabinet? | No 920429 IP rating was established here                                  | Manufacturer marking and installation instructions     |
| Which safety and EMC approvals apply to this regional variant?    | Import and site compliance depend on the exact version                    | Test certificate/declaration matching the label        |
| What is the package contents list?                                | Plug clips, output lead and mounting parts may be options                 | Packing list                                           |
| What warranty and RMA terms apply?                                | Provides recourse if label or performance differs                         | Seller confirmation                                    |

At delivery, keep the invoice, listing capture, nameplate photo and any seller statement. If the received item has a different connector, output rating, input voltage or certification mark from the confirmed requirement, do not energise it; raise a mismatch case first.

### Installation planning and electrical safety

The 920429 is a mains-powered product. The following rules apply regardless of whether the output is called “low voltage”: mains conductors remain hazardous, and an adapter can become hot or fail. Local electrical rules, the site risk assessment and the actual product instructions take precedence over this general guide.

#### Location

No official installer nor environmental rating for the 920429 was located. Until the seller supplies one, treat it as an indoor, dry-location accessory and design a protected installation accordingly. Do not place it where dripping water, condensation, irrigation, salt spray or dust can reach it. Do not wrap it in insulation, bury it in a sealed cable box or cover it with paper or fabric. Keep it off carpet and bedding and provide free air movement around the body and plugs.

If the equipment is outdoors, the correct solution is a separately certified outdoor-rated power supply approved for that device, or a properly engineered weatherproof cabinet that meets mains-enclosure, thermal and corrosion requirements. Do not assume that a consumer indoor adapter becomes outdoor-rated by placing it in the first plastic box that fits. Heat rejection inside an unvented enclosure may make conditions worse.

#### Mounting and strain relief

Place the adapter where the mains plug is fully inserted and can be disconnected without pulling the cable. Avoid a hanging mains cord that loads the socket or pulls the plug clip out of engagement. Support the DC cable near the load so that movement does not stress the connector. Do not bend a cable sharply at the plug, trap it under a door, run it across a walkway or secure it with staples through the jacket. Leave service access for inspection and replacement.

#### Protection and isolation

Never modify the mains plug, crack open the adapter, replace a moulded fuse with a larger value or tape a damaged lead. If a plug clip needs regional reassembly, follow the supplied instructions exactly and check that it latches. Use the electrical protection provided by the site, such as a correctly rated residual-current device where local rules require one. A surge protector or UPS may reduce some supply disturbances, but it does not make an unapproved or damaged adapter safe.

Keep children and pets away from cables and outlets. Do not touch a plug or adapter with wet hands. Before cleaning, moving, wiring or inspecting connectors, disconnect the mains plug and wait for the adapter to cool. Treat an unusual smell, buzzing, discolouration, crack, loose plug or repeated reset as a fault condition: disconnect power and replace the unit rather than continuing to test it.

### Selecting the regional plug safely

Only change a plug attachment with the adapter disconnected from the mains and from the load. Work on a dry surface and follow the product’s clip mechanism. Do not force a clip that does not click or latch. Confirm that no contact is bent and that the clip cannot be pulled out while the plug is in a socket.

For a permanent installation, choose the clip or model specified for the country of use and verify both the input marking and the relevant approval. A UK plug is not merely a different shape; it is part of a system with specific fuse and socket standards. A US three-pin plug may be required for a grounded installation while the supplied clip is two-pin. An EU installation may involve Type C, E or F sockets, with different recess depths. Australian sockets have their own pin angle and insulation rules. These are reasons to inspect the actual plug rather than treating “EU/UK/US/AU” as interchangeable.

When travelling temporarily with an adapter, check the adapter label before changing clips. If the label says a voltage range, compare the local supply with that range and frequency. If the label is unavailable, use a meter to confirm the supply or choose another certified supply; do not rely on a guest-room socket’s appearance.

### Step-by-step commissioning

The sequence below is for a single device with a documented 12 V DC input and a confirmed compatible connector. Stop at any check that cannot be completed.

1. **Freeze the configuration.** Record the exact RAK920429 label, regional clip, seller, invoice and the device it will power. Photograph the label and output connector before assembly.
2. **Check the mains input.** Confirm that the adapter’s marked AC voltage and frequency include the site supply and that the plug is approved for that region. If the label has no usable input range, stop and obtain a compliant supply.
3. **Check the DC requirement.** Read the load’s input label and datasheet. Confirm 12 V nominal is allowed, calculate steady-state and surge current, and compare them with the confirmed 920429 continuous rating rather than only the 2 A headline.
4. **Check the connector and polarity.** Compare the manufacturer’s connector drawing with both the adapter and the load. If the connector is not identical, do not use force or an unapproved travel adapter. Verify polarity with a qualified person and a suitable meter where required.
5. **Perform a dry fit.** With everything unplugged, inspect the connector for debris, bent contacts and water. Connect it without force and confirm it seats fully. Ensure the cable has strain relief and cannot pull the plug sideways.
6. **Position the adapter.** Place it on a dry, ventilated, non-combustible support or the manufacturer-approved mounting point. Keep the mains plug accessible and the body uncovered. Do not energise it inside a sealed cabinet.
7. **Connect in the documented order.** De-energise the AC outlet, make the DC connection to the device, then insert the regional mains plug fully. If the device manual specifies a different sequence, use that sequence.
8. **Power up and observe.** Switch on the outlet. Check that the device’s status indication matches its normal start-up. Do not touch exposed contacts or use a finger to check temperature.
9. **Measure under load.** With a correctly rated meter and insulated probes, record the DC voltage at the adapter output and, where accessible, at the device input. Record current during idle, receive and maximum transmit or other worst-case activity. Compare with the device and adapter documentation.
10. **Exercise the output.** Trigger the device’s highest-current function, such as a radio transmit burst, and watch for voltage sag, resets, LED flicker or unexpected reboots. Repeat a few times, then allow the system to run long enough to reach thermal equilibrium.
11. **Inspect for heat and mechanical stability.** Use an infrared thermometer or other safe method to compare adapter, plug, connector and device temperatures with their limits. Check that no plug clip is loose, no cable is pinched and no enclosure is unusually warm. Stop if there is a burning smell or deformation.
12. **Verify the application end to end.** Confirm that the gateway or node joins the intended network, sends valid data and survives a controlled mains interruption if that is a requirement. Power-cycle once only after confirming that doing so is safe for the device and network.
13. **Label and document.** Mark the adapter with its circuit/device name and region, file the commissioning measurements, polarity verification and seller confirmation, and add a replacement spare if downtime matters.

### Verification and acceptance record

A successful LED is not enough. The following record gives the next technician evidence that the installation was checked rather than merely plugged in.

| Check               | How to verify                                                                       | Pass condition for this project                                                 | Record                                |
| ------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------- |
| Identity            | Compare invoice, label and photographs                                              | Exact SKU and regional version match order                                      | Photo and date                        |
| Mains compatibility | Compare label with site voltage/frequency and plug approval                         | Input range includes site; plug is correct and undamaged                        | Label photo and site supply           |
| Mechanical fit      | Dry fit both ends; inspect latch and strain relief                                  | Fully seated, no force, no exposed conductor, cable supported                   | Installation photo                    |
| Polarity and pinout | Qualified measurement against controlled drawing                                    | Matches device requirement                                                      | Meter reading and drawing reference   |
| No-load output      | Measure on protected outlet before load if safe                                     | Within adapter label and device limits                                          | Voltage and meter range               |
| Loaded output       | Measure during idle and worst-case activity                                         | Device receives voltage within its input specification                          | Minimum and typical voltage           |
| Current and power   | Clamp or inline measurement by qualified person                                     | Confirmed supply continuous rating is not exceeded, including the agreed margin | Idle/max current and calculated watts |
| Ripple/sensitivity  | Check device behaviour; use oscilloscope only with qualified technique if specified | No resets, communication errors or out-of-limit ripple evidence                 | Test notes                            |
| Thermal behaviour   | Safe infrared measurement after soak                                                | No component exceeds supplier limit; no deformation or odour                    | Ambient and measured temperatures     |
| Functional test     | Join network, transmit/receive, observe for a defined period                        | Stable operation and valid application data                                     | Network and soak-test result          |
| Fault test          | Controlled mains interruption only if safe                                          | Device restarts according to design                                             | Observed recovery                     |

Do not insert a meter in series with an unknown load unless the meter, leads and fuse are rated for the expected current and the measurement point is safe. For mains-side measurements, use a qualified electrician. If no ripple limit or temperature limit is published for the 920429, record the measurement and escalate the result rather than inventing a pass threshold.

### Worked example: powering a gateway plus a small sensor interface

Assume, for illustration only, that a project has a 12 V gateway rated for 12 W peak, a 12 V sensor interface rated for 3 W and a short cable run. The arithmetic loads are `12 W ÷ 12 V = 1.0 A` and `3 W ÷ 12 V = 0.25 A`, giving a combined 1.25 A and 15 W. A 20% planning allowance for tolerances and future load would be `1.25 A × 1.20 = 1.50 A`, or 18 W.

This is below the 24 W headline value and equal to the rated power of the separate RAK9150, but it does not prove that the RAK920429 should be used. Confirm the 920429’s continuous current, connector, polarity and environmental rating; confirm that the gateway’s adapter input is a simple 12 V DC port rather than a combined Ethernet/PoE port; and measure the voltage at the gateway under transmit bursts. If the gateway’s manual calls for an IP67 supply, the indoor 920429 cannot be assumed to meet that requirement.

If the same example uses a 10 m, 0.5 mm² extension on one output, the loop resistance is about `2 × 10 × 0.0348 = 0.696 Ω`. At 1.25 A the calculated drop is `0.696 × 1.25 = 0.87 V`, about 7.3% of 12 V. Even if the source were exactly 12.0 V and perfectly regulated, the far end would be about 11.13 V before connector and ripple losses. That may or may not be acceptable to the gateway, so the correct answer is to measure the gateway input and use shorter or heavier cable, or a supply documented for the distance.

### Worked example: deciding whether a 2 A supply is large enough

Suppose the measured worst-case loads are 0.8 A for a radio, 0.35 A for a modem during transmit and 0.25 A for a controller, all at 12 V. The arithmetic sum is 1.40 A, or 16.8 W. A conservative 25% planning margin gives `1.40 × 1.25 = 1.75 A`, or 21 W. That is below 2 A on paper, but the margin is now only 0.25 A above the raw load and the result uses 87.5% of the headline current rating after margin.

The engineering decision is not “yes” until the supplier confirms that 2 A is the continuous rating at the site temperature, the connector is rated for 1.75 A, and the measured sag during modem bursts remains inside the devices’ limits. If the adapter body becomes warm in a closed cabinet or the supplier cannot provide a derating curve, select a documented higher-rated supply. The cost of an undersized supply is usually paid later as random reboots, corrupted transmissions and repeat truck rolls.

### Thermal management, enclosure and service life

An AC/DC adapter converts mains power to low-voltage DC; the difference between input and output power becomes heat. The 920429’s efficiency and allowable ambient temperature are unknown, so no numeric thermal limit can be stated. In general, an adapter placed in still air on an open shelf runs cooler than the same adapter inside a closed plastic enclosure, behind curtains or beneath insulation. A plug clip that is not fully seated can add contact resistance and heat; a damaged cable can overheat; dust can reduce cooling; and direct sun can raise surface temperature independently of the electrical load.

Mount the adapter where air can move around it, keep it away from heat-producing equipment and water sources, and inspect it periodically. Do not cool an indoor adapter with a wet cloth or spray. If a weatherproof cabinet is required, design the cabinet’s heat rejection for the combined DC load and solar gain, and use a certified outdoor-rated supply if the cabinet cannot maintain the adapter’s environment. A higher IP rating on the cabinet does not increase the adapter’s electrical ratings.

### Maintenance and inspection schedule

Maintenance should be practical and non-invasive. No periodic firmware update, configuration, LED interpretation or programmable setting is established for the RAK920429; it is a power accessory, not a network device with a command interface.

| Interval or trigger                        | Safe inspection                                                                                               | Action if abnormal                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| At commissioning                           | Record label, plug family, connector, polarity, loaded voltage, current, soak behaviour                       | Resolve any missing label or measurement before handover                                            |
| Monthly in accessible installations        | Look for loose mains plug, kinked cable, cracked clip, dust, moisture, discolouration and heat discolouration | Disconnect mains, replace damaged parts, and re-check the load                                      |
| Quarterly or at filter/cleaning visits     | Clean dry exterior where necessary; confirm ventilation and support                                           | Do not use liquids or solvents; replace corroded or heat-affected hardware                          |
| After a storm, move or cable change        | Check plug seating, enclosure, cable strain and device operation                                              | Repeat polarity and voltage checks before reconnecting an unknown lead                              |
| If a device reboots or drops radio packets | Measure DC voltage at the device during worst-case transmit; check shared loads and connector heat            | Reduce load, correct cable drop or replace the supply; do not ignore a repeating symptom            |
| At end of service life                     | Replace with a compatible, certified supply and update labels and records                                     | Do not open, repair or re-use a damaged mains adapter unless the manufacturer explicitly permits it |

## Troubleshooting table

Troubleshooting starts by separating three domains: mains input, the 12 V output and the powered device. Because the 920429’s exact protections are unknown, do not open it or bypass a plug, fuse or protection element.

| Symptom                                                   | Likely checks                                                                                            | Safe next action                                                                                             | Do not do                                                                     |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| No device power, adapter completely cold                  | Outlet switch, plug seating, regional clip, label input compatibility, known-good outlet                 | Disconnect and have a qualified person check mains; test a certified supply of the correct rating            | Do not wiggle a plug with wet hands or replace a fuse with a higher-rated one |
| Device restarts during radio transmit                     | Measure DC at the device under load; sum inrush and other loads; check cable drop and connector          | Shorten or thicken the DC path, reduce shared load, or use a supply with confirmed higher continuous current | Do not raise voltage above the device rating                                  |
| Adapter or plug is unusually hot                          | Check ventilation, enclosure, clip seating, cable damage and load current                                | Disconnect, allow cooling, correct the installation; replace if discoloured or deformed                      | Do not cover it, immerse it or continue testing a burning smell               |
| Volt output below 12 V                                    | Confirm meter range and probe placement; measure loaded versus unloaded; check drop and supply label     | Compare with device minimum; use a documented supply and cable sized for the current                         | Do not assume a nominal 12 V label means 12.0 V at all loads                  |
| Device does not start although voltage appears present    | Confirm connector pinout, polarity and that the supply can deliver surge current                         | Verify against device datasheet and use its approved supply                                                  | Do not force a barrel or multi-pin connector                                  |
| Radio range or data errors only when powered from adapter | Check noisy supply/grounding, cable routing, shared load and voltage sag                                 | Test with a known-good approved supply; separate power from RF/antenna cables                                | Do not treat a power problem as an antenna-only fault                         |
| Intermittent power when the cable moves                   | Check connector latch, strain relief, bends, jacket damage and terminal contact                          | De-energise and replace the cable or connector assembly                                                      | Do not pull on the cable to remove a plug                                     |
| Repeated RMA with several devices                         | Verify actual load, total current, temperature and output polarity; confirm regional input and approvals | Obtain the controlled 920429 datasheet and ask RAK/seller to approve the exact load                          | Do not keep swapping adapters without finding the load fault                  |
| Water or condensation visible                             | Treat the adapter as unsafe; isolate the circuit if safe to do so                                        | Replace it and correct the enclosure/placement with an outdoor-rated design                                  | Do not dry and re-use a water-contacted mains adapter                         |

### Frequently asked questions

**Is RAK920429 the same as RAK9150?** No. RAK9150 is documented under PSU12015002 with a 12 V / 1.5 A, 18 W rating, IP67 enclosure, specific four-position DC output and gateway use. The 920429 is a retailer-described 12 V / 2 A multi-plug product without a located official datasheet. Their appearance, connectors and approvals must not be interchanged.

**Is it the same as the Sensor Hub “External Power” option?** Not proven. RAKwireless’s Sensor Hub Accessories listing describes a separate 12 V / 1 A option, collection SKU 920298. Treat them as distinct until the seller or RAKwireless confirms the relationship in writing.

**Why does this guide use an image of another product?** Because no verified manufacturer image of the 920429 was available. The picture is explicitly labelled as the RAK9150 PSU for document-family orientation and must not be used to identify the 920429’s size, connector, weather rating or contents.

**Can a 12 V / 2 A adapter damage a 12 V / 0.5 A device?** Current rating is a capability, not a forced current; a correctly designed device draws what it needs when voltage and polarity match. The risks are wrong voltage, reversed polarity, excessive ripple, wrong connector and an unregulated supply whose voltage rises under light load. Those must be checked for the actual 920429.

**Does the multi-plug kit mean it works in every country?** No. It means the retailer lists EU, UK, US and AU plug options. The adapter label must still support the local voltage and frequency, and the exact plug and approval must match the destination. Japan is not named for the 920429 listing, although it appears in a different Sensor Hub accessory.

**Can it be used outdoors?** No outdoor or IP rating for the 920429 was located. Until the official manual says otherwise, use it only in a dry, ventilated indoor location or a properly engineered weatherproof enclosure. For an outdoor gateway, choose a supply specifically documented as suitable.

**Can I use it with a PoE splitter or power a PoE port?** Do not feed 12 V directly into an Ethernet/PoE port. If a device needs PoE, use a compliant PoE injector or a splitter explicitly rated for the device. The 920429 listing does not establish PoE compatibility or passive-PoE behaviour.

**Can I connect two devices with a Y-splitter?** Only with a properly rated splitter and a confirmed shared power budget, polarity and fault design. A cheap barrel splitter may not carry the current, may not latch, and can let one fault affect both loads. For permanent systems, use a fused distribution design or separate supplies.

**What does the “DS” in the title mean?** No definition was found. Do not interpret it as a connector style, dual-rail output, protection feature or documented datasheet. Ask the seller to explain the suffix on the label.

**Can I measure the output with a multimeter?** A competent person can check the voltage and polarity of an isolated low-voltage connector using a correctly rated meter and insulated probes. Mains-side measurements should be left to a qualified electrician. If measuring requires probing a live exposed connector that cannot be safely accessed, stop and use the manufacturer’s test points instead.

**What information should I request before buying in volume?** The exact model suffix, AC input range, DC connector drawing, polarity, continuous current at temperature, voltage tolerance, ripple, protection behaviour, cable dimensions, enclosure rating, safety/EMC approvals, package contents and warranty. The procurement table in this guide can be copied into a supplier enquiry.

### Downloads and technical documents

| Resource                                                                                                                                | What it provides                                                                  | Relevance to RAK920429                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [IoT-Shop RAK-920429 listing](https://iot-shop.de/en/shop/rak-920429-rak-920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au-6890) | Retailer title, SKU, price, 12 V / 2 A description and EU/UK/US/AU plug wording   | Primary located evidence for the exact part; not a controlled datasheet      |
| [RAK9150 PSU product overview](https://docs.rakwireless.com/product-categories/accessories/psu-12015002/overview/)                      | Official RAK9150 overview, model list and features                                | Different official product for comparison only                               |
| [RAK9150 PSU datasheet](https://docs.rakwireless.com/product-categories/accessories/psu-12015002/datasheet/)                            | Official electrical, connector, mechanical and environmental details for RAK9150  | Does not establish 920429 values                                             |
| [RAK9150 PSU quick start](https://docs.rakwireless.com/product-categories/accessories/psu-12015002/quickstart/)                         | Official connection and safety notes for the RAK9150                              | Illustrates why device-specific instructions matter                          |
| [RAK Sensor Hub Accessories](https://store.rakwireless.com/products/sensorhub-accessories)                                              | Official Sensor Hub accessory options, including a separate External Power option | Different accessory; not evidence of 920429 specifications                   |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                                                       | Current manufacturer documentation across RAK devices and accessories             | Check for a later 920429 publication                                         |
| [RAKwireless contact page](https://www.rakwireless.com/en-us/contact-us)                                                                | Route for manufacturer confirmation and regional sales support                    | Use to request exact datasheet, connector drawing and approved load guidance |

### Source conflicts and unresolved details

This page deliberately preserves uncertainty rather than filling it with plausible-sounding adapter specifications. The following points remain unresolved:

* No RAKwireless-controlled 920429 store page, manual, datasheet or connector drawing was located. The listing’s “DS” text is unexplained.
* The retail listing identifies a 12 V / 2 A output and EU/UK/US/AU multi-plug arrangement but does not publish the exact regional plug types, pin count, grounding, fuse arrangement or package contents.
* No 920429 AC input range, frequency, AC current, efficiency, power factor, no-load consumption, voltage tolerance, ripple, load regulation, protection, isolation or safety/EMC certification is stated in the available evidence.
* No 920429 DC connector type, dimensions, polarity, pinout, cable length, conductor gauge, enclosure rating, mounting method, dimensions, weight, operating temperature or warranty term was established.
* The official Sensor Hub Accessories listing is collection SKU 920298 and describes a separate 12 V / 1 A External Power option; it cannot be assumed to be the RAK920429.
* The official RAK9150 is a different product with documented 12 V / 1.5 A output, IP67 protection and a four-position connector. Its ratings are not evidence for the 920429.
* The 24 W output power in this guide is arithmetic from the retailer’s 12 V × 2 A statement. Efficiency, cable-drop and planning calculations are explicitly illustrative and use assumptions stated beside them.
* No physical 920429 unit was energised or measured for this review. The only product image used is clearly captioned as the different RAK9150 PSU.

### References and validation

This guide was assembled from the IoT-Shop listing for SKU RAK-920429, the official RAKwireless RAK9150 PSU product overview, datasheet and quick-start page, and the official RAKwireless Sensor Hub Accessories listing. These sources were compared to separate the retailer description of the 920429 from the specifications of two official but different accessories. No RAK920429 unit was handled, opened, energised, thermally soaked or load-tested for this review. The output-power, current-share, AC-input and voltage-drop figures were calculated locally from stated assumptions and are presented as educational checks, not measurements of the product.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK2470 WisNode Bridge Serial Prime](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK925049 5.8 dBi LoRaWAN antenna](rak-rak925049-lorawan-antenna-5-8-dbi.md)
