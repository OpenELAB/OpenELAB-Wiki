---
keywords:
  - RAK 3 dBi fiberglass antenna
  - RAKARG12 antenna
  - RAKARG12 datasheet
  - 860-930 MHz LoRa antenna
  - 3 dBi LoRaWAN antenna
  - fiberglass LoRa antenna
  - N-Type male antenna
  - antenna VSWR return loss
  - 868 MHz fiberglass antenna
  - 915 MHz fiberglass antenna
  - omnidirectional LoRa antenna
  - LoRaWAN antenna gain
  - antenna mismatch loss
  - antenna installation guide
  - 3 dBi antenna link budget
  - RAK915008 antenna
description: >-
  RAK 3 dBi Fiberglass Antenna 860–930 MHz N-Male technical guide: RAKARG12
  specifications, VSWR and mismatch-loss analysis, gain and efficiency tables,
  radiation patterns, mechanical dimensions, instal
---

# RAK 3 dBi Fiberglass Antenna 860–930 MHz N-Male: RAKARG12 Specs, VSWR and Installation

{% hint style="info" %}
**Exact model:** This OpenELAB page covers the **3 dBi Fiberglass Antenna, 860–930 MHz, N-Type male** option in the RAKwireless fiberglass-antenna family. The matching official technical document is the **RAKARG12** datasheet and product overview. RAKwireless also lists the 860–930 MHz 3 dBi antenna under store SKU **915008** and within the multi-gain fiberglass-antenna listing SKU **912001**, but it does not publish a SKU-to-model table. Treat RAKARG12 as the documented hardware reference, not as proof that every 915008 box contains the same revision.

Three source differences matter. The RAKARG12 datasheet gives **VSWR ≤2.5**, **Ø25 × 360 ±10 mm**, and **2.6–3.1 dBi** across the band, while the 915008 store page states **VSWR ≤1.8**, **IP67**, and **Ø28.0 × 360 mm**. The RAKARG12 datasheet also captions its VSWR figure “RAKARG13,” an evident copy-paste error. Confirm the exact variant, dimensions and warranty terms with the seller before specifying a mast or enclosure. The antenna is passive: it has no power supply, firmware, configuration software or network identity.
{% endhint %}

### Product overview

The RAK 3 dBi Fiberglass Antenna is a slim, vertically polarised omnidirectional antenna intended for sub-GHz LoRaWAN and LPWAN installations in the 860–930 MHz range. A radiating element is sealed inside a fiberglass radome with an N-Type male connector moulded into the base. RAKwireless positions the 3 dBi version as the lower-gain, broader-coverage member of its second-generation fiberglass family: it trades the longer horizontal reach of a 5.8 dBi or 8 dBi antenna for a fuller pattern closer to the site and a shorter, lower-wind-load radome.

The band covers the common 863–870 MHz European allocation and the 902–930 MHz allocations used in North America, Australia, New Zealand, parts of Asia and many private LoRaWAN networks. One physical antenna therefore spans multiple regional plans, but it is not a universal antenna: electrical performance varies across the band, and the operator must still comply with the channel plan and EIRP limit of the destination country.

![RAKARG12 860–930 MHz 3 dBi fiberglass antenna overview](https://images.docs.rakwireless.com/accessories/rakarg12/antenna-overview.png)

_RAKARG12 overview from the official datasheet: a sealed fiberglass radome with an integrated N-Type male connector. Source: RAKwireless RAKARG12 datasheet._

![RAK 3 dBi Fiberglass Antenna product view](https://store.rakwireless.com/cdn/shop/files/3dBi-Fiberglass-Antenna-01_1_1200x1200.png?v=1789630398)

_RAK 3 dBi Fiberglass Antenna store image. The product is supplied as an antenna and, depending on the connector option ordered, a pigtail interface converter. Source: RAKwireless store._

| Design attribute      | Documented value                                                   | Practical consequence                                            |
| --------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Radiation type        | Vertically polarised dipole, omnidirectional                       | Mount upright; keep the radome clear of nearby metal             |
| Frequency range       | 860–930 MHz                                                        | Covers EU868, US915, AU915, AS923 and many private sub-GHz plans |
| Gain                  | 2.6–3.1 dBi across the band; 3 dBi nominal                         | Modest gain and a relatively broad elevation pattern             |
| Impedance             | 50 Ω                                                               | Directly compatible with standard LoRaWAN radios                 |
| VSWR                  | ≤2.5 per RAKARG12 datasheet; ≤1.8 claimed on 915008 store page     | Confirm the purchased variant; see the source-conflict analysis  |
| Polarisation          | Vertical, linear                                                   | Match the polarisation of the other end of the link              |
| Radome                | Fiberglass                                                         | Outdoor radome; inspect periodically for UV damage and cracks    |
| Connector             | N-Type male                                                        | Requires an N-Female gateway port or an N-Female jumper          |
| Dimensions            | Ø25 × 360 ±10 mm per datasheet; Ø28 × 360 mm on the 915008 listing | Verify mast hardware and clearance                               |
| Operating temperature | −20 to +65 °C                                                      | Check site extremes, especially inside unventilated enclosures   |
| Storage temperature   | −30 to +75 °C                                                      | Relevant to warehouse and transport conditions                   |
| Mounting hardware     | No brackets included in the 3 dBi family listing                   | Purchase clamps or a mount separately                            |
| Configuration         | None                                                               | Passive RF component; nothing to provision in the LNS            |

The antenna is not a radio and cannot be “configured” in WisToolBox, TTN, ChirpStack or another network server. All adjustable link parameters — region, channel plan, data rate, transmit power, ADR and gateway antenna gain — belong to the gateway or node. For that reason, the quality of an installation is judged by mechanical security, connector condition, band selection and measured RF performance rather than by a configuration file.

### Family position and intended use

RAKwireless’s fiberglass family includes 3 dBi, 5.8 dBi and 8 dBi versions in different regional bands. Gain is not a universal quality score. A higher-gain omnidirectional antenna compresses energy into a flatter horizontal pattern, which can improve distant coverage while reducing energy radiated at steep angles. The 3 dBi version is commonly selected when:

* nodes are distributed at short to medium range around the gateway, including sites below the antenna;
* a gateway serves an urban or suburban area where nearby reliability matters more than extreme horizon reach;
* the installation must minimise radome length, ice loading, wind area and visual impact;
* the RF budget does not need extra antenna gain, or EIRP limits make extra gain inconvenient;
* the antenna must cover both 868 MHz and 915 MHz engineering platforms during development or lab testing.

It is a poor choice when the gateway must reach a distant rural node on the horizon and the mast can safely carry a longer, higher-gain antenna. In that case, compare the 5.8 dBi and 8 dBi family members and verify their exact band coverage; some higher-gain variants do not span the full 860–930 MHz range.

The antenna is suitable for RAK gateways and concentrators with an N-Female antenna port, including outdoor WisGate Edge installations, and for any third-party LoRaWAN gateway whose regional band, impedance and connector match. It can also be used on a node, but a node’s antenna gain contributes to its transmit EIRP and must be included in the module’s configured power calculation.

### Exact specifications and source reconciliation

The following table reproduces the RAKARG12 datasheet values. Where the store listing differs, both values are shown rather than silently merging them.

| Parameter             | RAKARG12 datasheet                | RAK 915008 store listing / family table                   | Engineering interpretation                                                 |
| --------------------- | --------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------- |
| Model                 | RAKARG12                          | 915008; family SKU 912001                                 | No official SKU-to-model mapping published                                 |
| Frequency             | 860–930 MHz                       | 860–930 MHz                                               | Consistent                                                                 |
| Peak gain             | 2.6–3.1 dBi                       | 2.6–3.1 dBi in family table; “3 dBi” title                | Use the measured band table, not only the headline                         |
| VSWR                  | ≤2.5                              | ≤1.8 on 915008 page; 2.5 in family table                  | Ask the seller which limit applies to the revision supplied                |
| Efficiency            | 60% headline; 56.1–77.5% in table | “High efficiency”                                         | Headline is conservative; efficiency varies strongly by frequency          |
| Radiation             | 360° omnidirectional              | 360°                                                      | Consistent                                                                 |
| Impedance             | 50 Ω                              | 50 Ω                                                      | Consistent                                                                 |
| Polarisation          | Vertical                          | Vertical                                                  | Consistent                                                                 |
| Radome                | Fiberglass                        | Fiberglass                                                | Consistent                                                                 |
| Connector             | N-Type male                       | N-Type male, with converter options                       | Confirm whether the shipment includes an adapter pigtail                   |
| Dimensions            | Ø25 × 360 ±10 mm                  | Ø28.0 × 360 mm on 915008 page; 360 ±10 mm in family table | Confirm diameter before ordering clamps                                    |
| Operating temperature | −20 to +65 °C                     | −20 to +65 °C                                             | Consistent                                                                 |
| Storage temperature   | −30 to +75 °C                     | −30 to +75 °C                                             | Consistent                                                                 |
| Ingress rating        | Not stated in RAKARG12 table      | IP67 claimed on 915008 page                               | Do not assume an IP rating unless the supplied label or seller confirms it |
| Brackets              | Not included                      | “No brackets included” for 3 dBi                          | Budget for brackets and clamps                                             |
| Box contents          | Antenna                           | Antenna plus pigtail converter where selected             | Converter type depends on order option                                     |

Two numbers deserve emphasis. First, the datasheet’s gain range is **2.6–3.1 dBi**, so the antenna is never worse than 2.6 dBi in the tabulated data but is also not a uniform 3.1 dBi radiator. Second, VSWR is a pass/fail limit, not a flat response: the spot-frequency values vary from 1.2643 at 896 MHz to 1.7657 at 860 MHz. Both are comfortably inside ≤2.5, but the match is best near the centre of the band.

### VSWR, return loss and mismatch loss

VSWR describes how closely the antenna’s feed-point impedance matches 50 Ω. A value of 1.0 is a perfect match. Return loss is the proportion of incident power reflected, expressed in dB; a more negative value is better. Mismatch loss is the small additional loss caused by that reflection reaching the transmitter again. It can be computed from VSWR as:

`Γ = (VSWR − 1) / (VSWR + 1)` and `mismatch loss (dB) = −10 × log10(1 − Γ²)`.

| Frequency | Datasheet VSWR | Datasheet return loss | Computed reflection coefficient Γ | Computed mismatch loss |
| --------- | -------------- | --------------------- | --------------------------------- | ---------------------- |
| 860 MHz   | 1.7657         | −11.20 dB             | 0.2768                            | 0.35 dB                |
| 870 MHz   | 1.4305         | −15.04 dB             | 0.1771                            | 0.14 dB                |
| 896 MHz   | 1.2643         | −18.78 dB             | 0.1168                            | 0.06 dB                |
| 910 MHz   | 1.4393         | −15.04 dB             | 0.1801                            | 0.14 dB                |
| 920 MHz   | 1.6967         | −11.91 dB             | 0.2585                            | 0.30 dB                |
| 930 MHz   | 1.5974         | −12.73 dB             | 0.2300                            | 0.24 dB                |

The computed mismatch loss is between about 0.06 dB and 0.35 dB at the published spot frequencies. In a working link this is smaller than a metre of inexpensive coaxial cable or a poorly seated connector. A VSWR reading above the datasheet limit should therefore trigger inspection of the connector, jumper, water ingress and band — not an immediate assumption that the antenna is faulty.

![RAKARG12 VSWR graph from the official datasheet](https://images.docs.rakwireless.com/accessories/rakarg12/vswr.png)

_RAKARG12 VSWR graph: 1.7657 at 860 MHz, best match at 896 MHz (1.2643), and 1.5974 at 930 MHz. The source caption incorrectly says “RAKARG13.” Source: RAKwireless RAKARG12 datasheet._

A VSWR sweep is most useful as a comparative diagnostic. Record the antenna alone, then add the jumper, then the gateway port. If the antenna alone is within specification but the assembled path is poor, the added cable or connector is responsible. If the meter can only report VSWR at a single frequency, measure near the centre of the intended channel plan and again near the band edge.

### Gain and efficiency across 860–930 MHz

Gain and efficiency are not constant across a 70 MHz band. The datasheet publishes the following point-by-point values. Efficiency is the fraction of accepted RF power that the antenna actually radiates; gain already includes the effect of radiation pattern and efficiency relative to an isotropic radiator.

| Frequency | Efficiency | Gain    |
| --------- | ---------- | ------- |
| 860 MHz   | 56.1%      | 2.6 dBi |
| 865 MHz   | 59.2%      | 2.8 dBi |
| 870 MHz   | 60.6%      | 2.8 dBi |
| 875 MHz   | 66.4%      | 2.9 dBi |
| 880 MHz   | 63.8%      | 2.9 dBi |
| 885 MHz   | 65.2%      | 3.0 dBi |
| 890 MHz   | 66.7%      | 3.0 dBi |
| 895 MHz   | 69.2%      | 3.1 dBi |
| 900 MHz   | 70.1%      | 2.8 dBi |
| 905 MHz   | 77.5%      | 2.9 dBi |
| 910 MHz   | 70.4%      | 2.9 dBi |
| 915 MHz   | 69.6%      | 2.9 dBi |
| 920 MHz   | 66.0%      | 2.7 dBi |
| 925 MHz   | 64.9%      | 2.8 dBi |
| 930 MHz   | 60.4%      | 2.7 dBi |

The peak tabulated efficiency is 77.5% at 905 MHz and the peak gain is 3.1 dBi at 895 MHz. The headline “60%” in the specification table is a conservative summary rather than the value at every frequency. At 915 MHz the published values are 69.6% efficiency and 2.9 dBi gain. A 0.2 dBi difference between band edges is negligible in system planning, but the change in efficiency is worth remembering when interpreting coverage tests at the extreme ends of the band.

![RAKARG12 radiation pattern at 860 MHz](https://images.docs.rakwireless.com/accessories/rakarg12/radiation-patterns-860.png)

_RAKARG12 radiation pattern at 860 MHz, the lower edge of the band. Source: RAKwireless RAKARG12 datasheet._

![RAKARG12 radiation pattern at 900 MHz](https://images.docs.rakwireless.com/accessories/rakarg12/radiation-patterns-900.png)

_RAKARG12 radiation pattern at 900 MHz. The 360° azimuth pattern is broad, with elevation shaping typical of a vertical dipole. Source: RAKwireless RAKARG12 datasheet._

![RAKARG12 radiation pattern at 930 MHz](https://images.docs.rakwireless.com/accessories/rakarg12/radiation-patterns-930.png)

_RAKARG12 radiation pattern at 930 MHz. Source: RAKwireless RAKARG12 datasheet._

### Mechanical construction, connector and mounting constraints

The RAKARG12 is a sealed tube approximately 360 mm long and 25 mm in diameter per the datasheet. The family store table gives the same length as 360 ±10 mm, while the 915008 listing states Ø28 mm. The radome is fiberglass and the connector at the base is N-Type male. No bracket is included in the 3 dBi package. A mast clamp or pole mount must therefore be sourced separately, and its jaw size must suit the diameter of the exact unit received.

![RAKARG12 mechanical characteristics drawing](https://images.docs.rakwireless.com/accessories/rakarg12/mechanical-characteristics.png)

_RAKARG12 mechanical drawing. The datasheet dimension is Ø25 × 360 ±10 mm; the 915008 store page states Ø28 × 360 mm. Verify the delivered unit before ordering a clamp. Source: RAKwireless RAKARG12 datasheet._

The N-Type male interface is a weather-exposed RF connection. It is not enough to screw it finger-tight and leave it. Use the correct mating N-Female port, inspect for debris and bent centre pins, tighten to the connector manufacturer’s recommended torque, and seal the joint with self-amalgamating weatherproofing tape or a purpose-made sealing boot. Fit a drip loop so water runs away from the connector rather than tracking into it.

The bottom of the radome should sit above the mounting surface and any standing water. Do not drill into the fiberglass, glue metallic tape to it, paint it with metallic paint, or clamp it so tightly that the tube deforms. Keep the radiating element away from large metal sheets, gutters, air-conditioning units and parallel cables; these distort the omnidirectional pattern and can detune the antenna. A side-mounted pole with the radome at least a fraction of a wavelength clear of the pole is normal practice. At 915 MHz one wavelength is about 328 mm, so even 0.3–0.5 m of lateral spacing is worthwhile where the mast permits.

Because the antenna is an exposed outdoor structure, site-level lightning and surge protection is required where local rules or risk assessment demand it. The antenna itself contains no surge arrestor. Bond the mast, use a coaxial surge protector at the building entry, and keep the antenna inside the site’s lightning-protection zone.

### Band and connector ordering matrix

The 915008 store listing is broader than the RAKARG12 technical document. It offers 860–930 MHz, 470–510 MHz and EU433 MHz versions with N-Type male, N-Type to RP-SMA, or N-Type to MHF terminations. The product title on OpenELAB specifies the 860–930 MHz N-Type male version, but the table below records the choices so buyers do not assume that one datasheet covers every variant.

| Ordering choice  | What it means                            | Verification point                                                      |
| ---------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| 860–930 MHz      | The variant covered by RAKARG12          | Match the gateway or node regional plan                                 |
| 470–510 MHz      | Separate low-band variant                | No RAKARG12 datasheet applies; request the correct low-band data        |
| EU433 MHz        | Separate 433 MHz variant                 | Confirm official electrical data and connector before design            |
| N-Type male      | Direct N-Type male antenna connector     | Requires N-Female gateway port or N-Female jumper                       |
| N-Type to RP-SMA | Antenna with converter pigtail to RP-SMA | Store notice says the included converter is for indoor use only         |
| N-Type to MHF    | Antenna with converter pigtail to MHF    | Intended for compact radio boards; not an outdoor weatherproof solution |

RAKwireless’s family store notice states that the included RP-SMA-to-N converter cable is for indoor use only and that an external outdoor cable such as a Pulsar cable should be used for outdoor deployment. That notice is written beside the second-generation family listing; confirm whether it applies to the exact 915008 option shipped. In an outdoor installation, the safest purchasing decision is the N-Type male antenna plus a correctly rated outdoor N-Female jumper to the gateway, not a fragile indoor pigtail.

The 470–510 MHz and 433 MHz options do not have a separate RAKARG12 datasheet in the sources reviewed. Their dimensions, gain and VSWR must not be inferred from the 860–930 MHz document. Request the exact manufacturer specification from the seller before integrating one into a licensed or long-lived installation.

### Installation procedure

The antenna has no firmware. Installation therefore consists of mechanical, RF and safety work. The sequence below follows the datasheet constraints and the store’s package list; values that are not published by RAKwireless are identified as site checks rather than manufacturer limits.

#### Step 1 — Confirm the national frequency plan and EIRP limit

Identify the country and the exact LoRaWAN regional parameters that apply. A gateway configured for EU868 must not be fitted with a 470 MHz or 915 MHz antenna. On the transmit side, calculate:

`EIRP (dBm) = radio output (dBm) + antenna gain (dBi) − cable and connector loss (dB) + any other passive gain/loss`.

Use the band-specific gain from the table, not an optimistic 3.1 dBi if the link operates at 860 MHz. Compare the result with both the gateway’s configured power and the legal limit for each channel. A 27 dBm gateway radio with a 2.9 dBi antenna and 2.0 dB cable loss produces 27.9 dBm EIRP; a 14 dBm node with the same antenna and no cable loss produces 16.9 dBm EIRP.

#### Step 2 — Survey the mounting position

Choose a vertical mast or pole with a clear horizontal view toward the service area. Check for nearby metal that would shadow or distort the pattern. Keep the radome above roof clutter and standing water where possible. Inspect the route for the RF cable: sharp bends, doors, hot surfaces and long runs all add loss or risk damage. Remember that higher mounting height usually improves coverage more than a small change in antenna gain.

#### Step 3 — Inspect the delivered hardware

Measure the radome diameter, confirm the connector is N-Type male, read the band label, and inspect the centre pin and threads. Check that the accessory order actually contains any converter or pigtail promised by the listing. Record the serial number or label in the site log. If the diameter is 28 mm rather than 25 mm, do not force a 25 mm clamp over it.

#### Step 4 — Fit a suitable third-party mount

Because the 3 dBi family listing says no brackets are included, use a pole clamp or antenna mount rated for the radome diameter and local wind load. Tighten to hold the tube without crushing it. The radome must remain vertical. If the mast itself is not vertical, the antenna’s pattern tilts, which is especially relevant on a high-gain link.

#### Step 5 — Connect the RF path and seal it

Connect the antenna’s N-Type male port to an N-Female gateway port or jumper. Inspect and clean the threads, mate the connectors fully, and torque them correctly. Apply self-amalgamating tape in overlapping turns from the cable side onto the connector body, or use a matched sealing boot. Form a drip loop below the connection. Secure the cable with UV-rated ties or P-clips so the connector does not carry the cable weight.

#### Step 6 — Ground and protect the site

Bond the mast and any metal enclosure according to local electrical codes. If the site is exposed, install a coaxial surge arrestor at the building entry and bond it to the same earth system. Do not use the RF coaxial braid as the only lightning path. Verify that the antenna and its mount are clear of overhead power lines before climbing.

#### Step 7 — Record the as-built configuration

Record the antenna model and band, connector type, cable type and length, mounting height, polarisation, gateway port, measured VSWR if available, and the date. This baseline makes later changes interpretable.

### Cables, connectors and a worked link budget

The antenna is only one part of the RF path. At 900 MHz, thin or long coaxial cable can easily consume more signal than a 3 dBi antenna provides. The exact loss depends on cable model, length, connector quality and frequency, so use the cable manufacturer’s attenuation table rather than a rule of thumb for final design.

A transparent worked example shows the arithmetic. Assume a gateway with a 27 dBm conducted output, a 2.9 dBi RAKARG12 at 915 MHz, and 2.0 dB of measured combined cable and connector loss. The gateway EIRP is:

`27 dBm + 2.9 dBi − 2.0 dB = 27.9 dBm`.

Assume a node with a 14 dBm radio, a 0 dBi antenna and 0.5 dB of cable loss. Its EIRP is:

`14 dBm + 0 dBi − 0.5 dB = 13.5 dBm`.

Free-space path loss at 915 MHz for a 1 km path is:

`FSPL = 32.45 + 20 × log10(915) + 20 × log10(1) = 91.68 dB`.

Ignoring terrain and obstruction, the gateway’s received power from the node is approximately:

`13.5 dBm − 91.68 dB + 2.9 dBi = −75.28 dBm`.

At 2 km the free-space loss rises by 6.02 dB to 97.70 dB, reducing the received power to approximately −81.30 dBm. At 5 km the loss is 105.66 dB and the received power is about −89.26 dBm. Real sites add building penetration, foliage, diffraction and body loss, so these are best-case reference numbers, not coverage promises. Compare the result with the receiver sensitivity for the actual spreading factor and bandwidth, and keep a design margin for rain, vegetation growth and changing clutter.

If the gateway instead uses 10 m of a cable with 0.5 dB/m loss at 915 MHz, the cable alone costs 5 dB. The effective EIRP falls to 24.9 dBm and the receive path also loses 5 dB. Shortening the run, moving the gateway closer to the antenna, or using a lower-loss cable often improves the link more cheaply than buying a larger antenna.

### EIRP, polarisation and pattern interpretation

A 3 dBi antenna increases radiated power by roughly 2 dB compared with a 1 dBi reference and by roughly 3 dB compared with a 0 dBi isotropic reference. That is useful but modest. The most common planning mistakes are not about the last 0.2 dBi; they are:

* **Wrong band.** A 470 MHz antenna on a 915 MHz radio has a poor match and radiating efficiency. Check the label and order option.
* **Cross-polarisation.** A vertical antenna beside a horizontally mounted node antenna loses substantial signal. Keep both ends vertical unless the link has been specifically designed otherwise.
* **Metal obstruction.** Mounting the radome tight against a steel sheet, inside a metal cabinet or under a metallic roof changes the pattern and can make an omnidirectional antenna directional or nulled.
* **Ignoring cable loss.** A long thin jumper can erase the antenna gain.
* **Ignoring EIRP.** Gain on the transmit side counts toward regulatory limits and can cause nearby-node overload.
* **Expecting gain to fix terrain.** At 3 dBi the antenna is a coverage-shaping accessory, not a substitute for height and line of sight.

The RAKARG12 pattern figures are the correct reference for elevation behaviour. Because the antenna is only 360 mm long, its pattern is broader than a 5.8 dBi or 8 dBi collinear. That is an advantage for nodes at different heights near the site and a limitation for very long, flat horizon links.

### Commissioning and acceptance testing

Because there is no software configuration, commissioning is an RF and mechanical acceptance test. Use a baseline comparison rather than a single instantaneous RSSI reading.

1. **Before the swap**, record at least 24 hours of uplink counts, RSSI, SNR and gateway noise floor from a fixed set of nodes. Note the node positions, data rates and transmit powers.
2. **Inspect the assembled RF path** with a VSWR meter or vector network analyser if available. Measure the antenna alone and then with the installed jumper.
3. **Swap only the antenna** and repeat the same observation period with the same gateway settings and nodes.
4. **Compare like with like.** A move from a 2 dBi antenna to a 2.9 dBi antenna should produce at most about 1 dB improvement in ideal conditions. A much larger jump suggests the old antenna, cable or connector was faulty. No change suggests the new antenna is not in the active path or the gateway uses a different port.
5. **Check packet delivery, not just RSSI.** SNR, error rate and uplink completeness reveal interference that a single RSSI value hides.
6. **Record the result** and set a re-inspection date. If the antenna is mounted high or exposed, inspect after the first severe storm.

### Maintenance and inspection

The antenna has no serviceable electronics. Its lifetime is governed by the radome, connector, mount and cable.

| Interval              | Check                                                               | Why                                                 |
| --------------------- | ------------------------------------------------------------------- | --------------------------------------------------- |
| At installation       | Band label, connector type, thread condition, VSWR, mount security  | Establishes the baseline                            |
| Every 6–12 months     | Radome cracks, crazing, discoloration, water inside, loose clamps   | UV and weather aging can change RF performance      |
| Every 6–12 months     | Connector tape, drip loop, cable jacket, cable ties                 | Water ingress and strain are common failure causes  |
| After storms          | Mast alignment, radome security, cable stretch, connector condition | Wind and ice load can rotate or damage the assembly |
| When coverage changes | Compare RSSI/SNR against baseline, check new obstructions           | Trees, buildings and new metal can alter the path   |
| Before storage        | Clean, dry, cap connectors, avoid heavy loads                       | Protects the connector and radome                   |

Do not open the radome. If water is visible inside or the radome is cracked, replace the antenna and investigate the mounting and sealing practice. Do not paint the radome or attach metal objects to it.

### Troubleshooting

| Symptom                                    | Likely cause                                                                   | Diagnostic                                               | Corrective action                                                    |
| ------------------------------------------ | ------------------------------------------------------------------------------ | -------------------------------------------------------- | -------------------------------------------------------------------- |
| No improvement after fitting the antenna   | Wrong gateway port, loose connector, or antenna not connected                  | Inspect the active RF path and measure VSWR              | Re-seat the connector and confirm the radio port                     |
| RSSI worse than before                     | Wrong band, cross-polarised mounting, water in the joint, or metal obstruction | Check the label, orientation, connector and nearby metal | Fit the correct band, mount vertically and relocate away from metal  |
| VSWR above 2.5                             | Damaged connector, water, cable fault, or wrong band                           | Measure antenna alone, then with jumper                  | Dry and re-tape, replace the jumper, or replace a damaged antenna    |
| Link works nearby but fails at the horizon | 3 dBi pattern and insufficient height or gain                                  | Compare with a higher-gain antenna at the same height    | Raise the antenna or select a 5.8/8 dBi variant for the correct band |
| Intermittent uplinks during rain           | Water ingress or a marginal link                                               | Inspect connector and compare dry/wet logs               | Reseal the connector and add link margin                             |
| Good RSSI but poor SNR                     | Local interference or receiver overload                                        | Check noise floor and nearby transmitters                | Separate antennas, reduce gateway power if legal, or add filtering   |
| Antenna rotates on the mast                | Inadequate clamp torque or wind load                                           | Inspect the bracket and radome                           | Use a correctly sized mount and re-tighten                           |
| Connector impossible to mate               | Wrong gender, damaged thread, or debris                                        | Compare connector types and inspect the centre pin       | Do not force; obtain the correct N-Female part                       |
| Band label unreadable                      | Label lost or product repackaged                                               | Compare purchase order and physical dimensions           | Contact the seller before deploying                                  |

### Frequently asked questions

**Is the 3 dBi antenna 868 MHz or 915 MHz?** It is specified for 860–930 MHz and covers both regions, although gain and VSWR vary across the band. Confirm that the exact regional plan used by the gateway falls within 860–930 MHz and that local EIRP rules are met.

**Does it need a ground plane?** RAKwireless’s store Q\&A says a ground plane is not required; the antenna is a complete dipole-style assembly. A nearby metal surface can still distort the pattern, so mounting clear of metal is preferable.

**Does it include mounting brackets?** The 3 dBi family listing says no brackets are included. The 915008 store page also lists the antenna and, for some connector options, a pigtail converter. Order a suitable clamp separately.

**Does it need power?** No. It is a passive antenna. There is no LED, firmware, configuration tool or LoRaWAN identity.

**Can I use it indoors?** It is an outdoor fiberglass antenna and can physically be used indoors, but indoor metalwork, ceilings and nearby equipment will alter the pattern. For indoor installations, verify that the location is dry and that the connector and cable are protected. If the ordered option includes an RP-SMA or MHF converter, the store warns that the converter cable is for indoor use only.

**Can I cut or lengthen the antenna cable?** The antenna has an integrated N-Type male connector rather than a fixed pigtail in the RAKARG12 configuration. Use an external jumper of the correct gender and impedance; do not cut the radome or modify the antenna. Any added cable adds loss.

**Why does the datasheet say 2.6–3.1 dBi when the product is called 3 dBi?** “3 dBi” is a nominal marketing classification. The per-frequency measurements are more precise and should be used for link-budget work.

**Why does the VSWR graph caption say RAKARG13?** It is a copy-paste error in the RAKARG12 datasheet. The VSWR table and the page context identify the data as RAKARG12.

**Can I use the 470–510 MHz or 433 MHz version on my 868 MHz gateway?** No. Those are separate band variants with different electrical tuning. Do not rely on the RAKARG12 datasheet for them; request the correct manufacturer document.

**How much cable loss can I tolerate?** There is no single answer. Compute the total link budget and keep margin for real-world obstructions. As a practical check, if the cable and connectors lose more than the antenna gain, the antenna is providing little net benefit on transmit.

### Downloads and technical documents

| Resource                                                                                                                                                                               | What it provides                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [RAKARG12 product overview](https://docs.rakwireless.com/product-categories/accessories/rakarg12/overview/)                                                                            | Official feature summary and links to the datasheet                            |
| [RAKARG12 datasheet](https://docs.rakwireless.com/product-categories/accessories/rakarg12/datasheet/)                                                                                  | Gain, VSWR, return loss, efficiency, radiation patterns and mechanical drawing |
| [RAK 3 dBi Fiberglass Antenna specification PDF](https://downloads.rakwireless.com/en/Accessories/Antenna/Fiberglass-Antenna/RAK_860-930MHz_3dBi_Fiberglass_Antenna_Specification.pdf) | Downloadable family specification referenced by the store                      |
| [RAKwireless 3 dBi product page](https://store.rakwireless.com/products/3dbi-fiber-glass-antenna)                                                                                      | SKU 915008 band and connector options, pricing and source caveats              |
| [RAKwireless fiberglass antenna family](https://store.rakwireless.com/products/fiber-glass-antenna)                                                                                    | 3/5.8/8 dBi comparison, inclusions and bracket information                     |
| [LoRa Alliance developer resources](https://lora-alliance.org/lorawan-for-developers)                                                                                                  | Regional parameters and LoRaWAN background                                     |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                                                                                                      | Product documentation for gateways, nodes and accessories                      |
| [RAKwireless forum](https://forum.rakwireless.com/)                                                                                                                                    | Community installation and RF experience                                       |
| [RAKwireless support](https://www.rakwireless.com/en-us/contact-us)                                                                                                                    | Variant, connector and documentation confirmation                              |

### References and validation

This guide was assembled from the RAKwireless **RAKARG12 product overview and datasheet**, the **RAK 3 dBi Fiberglass Antenna store listing (SKU 915008)**, the **fiberglass antenna family listing (SKU 912001)**, and the linked **860–930 MHz 3 dBi specification PDF**. The VSWR-to-reflection-coefficient, mismatch-loss, free-space path-loss and EIRP calculations were performed locally and are shown with their assumptions. No antenna was mounted, weatherproofed, VSWR-tested or field-measured for this review.

Source comparison found the following differences: the 915008 store page claims VSWR ≤1.8, IP67 and Ø28 mm while RAKARG12 states VSWR ≤2.5, does not state an IP rating and gives Ø25 × 360 ±10 mm; the family table uses 2.6–3.1 dBi and no brackets included; the RAKARG12 VSWR figure caption says “RAKARG13”; and no official RAK915008 manual or SKU-to-model mapping was located. The 433 MHz and 470–510 MHz store variants have no RAKARG12 datasheet and require separate confirmation.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
