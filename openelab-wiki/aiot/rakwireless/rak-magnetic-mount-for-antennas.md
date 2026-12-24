---
keywords:
  - RAK magnetic mount for antennas
  - RAKA0C52
  - RAKA0C52 magnetic antenna base
  - SKU 920042
  - magnetic antenna base
  - indoor antenna mount
  - LMR200 antenna cable
  - N-Female to RP-SMA
  - LoRa antenna magnetic mount
  - 0-6 GHz antenna base
  - magnetic mount installation
  - antenna base VSWR
  - RAK antenna accessory
  - indoor LoRa antenna
  - magnetic antenna base dimensions
  - antenna cable loss
description: >-
  RAK Magnetic Mount for Antennas guide: RAKA0C52 magnetic antenna base
  specifications, SKU 920042, 2 m LMR200 cable, N-Female to RP-SMA male
  connectors, indoor-only limits, mounting surfaces, cable los
---

# RAK Magnetic Mount for Antennas: RAKA0C52 Base, Connectors and Indoor Installation

{% hint style="info" %}
**Exact model:** OpenELAB lists this accessory as the **RAK Magnetic Mount for Antennas**. The matching RAKwireless document is the **Magnetic Antenna Base**, model **RAKA0C52**, sold in the RAKwireless store under SKU **920042**. The package contains one magnetic base with an integrated 2 m LMR200 antenna cable and an **N-Type female to RP-SMA male** connection per the store listing. RAKwireless does not publish a SKU-to-model mapping.

Two source notes are important. The official datasheet’s “Maximum Input Power” row contains the corrupted value “5% \~ 95%”; the RAKA0C52 overview and store page both state **maximum input power ≥2 W**, and that is the value used here. More importantly, the store explicitly warns that the base is **not watertight and not suitable for outdoor mounting**. It is an indoor accessory; moisture will eventually damage it and make the installation inoperable. The base is passive and has no firmware, power supply or configuration interface.
{% endhint %}

### Product overview

The RAKA0C52 Magnetic Antenna Base is a weighted indoor mounting puck that holds a small antenna upright on a flat ferromagnetic surface. It is intended for desks, cabinets, test benches, vehicles, indoor hotspot installations and other dry locations where drilling or permanent mounting is undesirable. The magnetic base is connected by a 2 m LMR200 coaxial lead to an RP-SMA male connector, while the antenna side provides an N-Type female interface. The assembly operates over 0–6 GHz, although its practical use in the OpenELAB ecosystem is sub-GHz LoRaWAN and similar LPWAN antennas.

![RAKA0C52 Magnetic Antenna Base with an antenna fitted, upright view](https://images.docs.rakwireless.com/accessories/raka0c52/1.antenna-up.png)

_RAKA0C52 Magnetic Antenna Base holding an antenna upright. The base is intended for a flat indoor metal surface. Source: RAKwireless RAKA0C52 overview._

![RAKA0C52 Magnetic Antenna Base front view](https://images.docs.rakwireless.com/accessories/raka0c52/2.antenna-front.png)

_RAKA0C52 front view from the official documentation. The cable exits the base and carries RF to the radio. Source: RAKwireless RAKA0C52 overview._

Although the base can physically support an antenna on a metal cabinet, it is not an RF ground plane and not a substitute for an outdoor surge-protected mast. Its performance depends on the antenna fitted, the magnetic surface, nearby metal, cable routing and the radio’s connector. The base itself contributes little gain; its useful functions are mechanical support, a stable vertical orientation and a ready-made 2 m coaxial connection.

### What is in the package

| Item                        | Quantity     | Notes                                                                |
| --------------------------- | ------------ | -------------------------------------------------------------------- |
| Magnetic antenna base       | 1            | Plastic black body, Ø88.0 × 27.5 mm                                  |
| Integrated antenna cable    | 1            | 2 m LMR200, permanently attached to the base                         |
| Antenna-side connector      | 1            | N-Type female                                                        |
| Radio-side connector        | 1            | RP-SMA male per the store listing                                    |
| Mounting screws or adhesive | None         | The base is held by its magnet on a suitable metal surface           |
| Antenna                     | Not included | The product is the mount and cable assembly, not a radiating antenna |

The listing’s title “Magnetic Mount for Antennas” describes the function, while the official model name is “Magnetic Antenna Base.” Do not confuse it with RAK’s “Unify Magnet Mounting Kit (Type G)” or gateway base kits; those are different accessories. If an antenna is needed, order one separately with an N-Type male connector or the matching interface for the RAKA0C52’s N-Type female antenna port.

### Specifications and source reconciliation

| Parameter             | RAKA0C52 documentation                      | Store listing                           | Engineering note                                                                |
| --------------------- | ------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------- |
| Model                 | RAKA0C52 / Antenna Magnetic Base            | Magnetic Mount for Antennas, SKU 920042 | Functional descriptions differ; hardware is the same accessory family           |
| Frequency range       | 0–6 GHz                                     | 0–6 GHz                                 | Broadband passive base and cable; performance is dominated by the antenna       |
| VSWR                  | ≤2.0                                        | ≤2.0                                    | A limit for the base/cable assembly, not a guarantee for every attached antenna |
| Impedance             | 50 Ω                                        | 50 Ω                                    | Standard RF system impedance                                                    |
| Maximum input power   | Datasheet row corrupted; overview says ≥2 W | ≥2 W                                    | Keep conducted RF power within the 2 W rating                                   |
| Polarisation          | Linear                                      | Not separately stated                   | Polarisation is set by the antenna and its orientation                          |
| Cable length          | 2 m                                         | 2 m                                     | Fixed length                                                                    |
| Cable type            | LMR200                                      | LMR200                                  | Low-loss coaxial cable; calculate actual loss from manufacturer data            |
| Connector A           | N-Type female                               | N-Type female                           | Antenna side                                                                    |
| Connector B           | N-Type female to RP-SMA                     | RP-SMA male                             | Store wording confirms male radio-side connector                                |
| Material and colour   | Plastic, black                              | Not stated                              | Indoor enclosure; not a sealed outdoor housing                                  |
| Body dimensions       | Ø88.0 × 27.5 mm                             | Not stated                              | Verify clearance and surface area                                               |
| Operating temperature | −40 to +65 °C                               | −40 to +65 °C                           | Indoor environment; magnets can weaken at high temperature                      |
| Storage temperature   | −40 to +80 °C                               | −40 to +80 °C                           | Avoid prolonged heat and sunlight                                               |
| Humidity range        | 5–95%                                       | Not stated                              | The range is not an outdoor waterproof rating                                   |
| Ingress protection    | Not stated                                  | Explicitly not watertight               | Indoor use only                                                                 |
| Configuration         | None                                        | None                                    | Passive accessory                                                               |

The apparent conflict in the maximum input power row is a datasheet editing error: “5% \~ 95%” is the humidity range and cannot be a power rating. The overview and store both state ≥2 W. At 2 W, the rating corresponds to about +33 dBm; a 27 dBm gateway delivers about 0.5 W, but higher-power radios, amplifiers and some test equipment can exceed the base’s limit. Check the conducted power before connecting.

The 0–6 GHz frequency rating is deliberately broad. It means the base and cable are not tuned to a single LoRa band; it does not mean the assembled system will perform equally at every frequency. The attached antenna determines the resonant band, gain and VSWR. The LMR200 cable’s loss increases with frequency, and the RP-SMA transition adds a small connector loss.

### Indoor-only limitation

RAKwireless’s store warning is unambiguous: the magnetic base is **not suitable for mounting outside** because it is not water-tight; high moisture will eventually damage it and leave the installation inoperable. RAKwireless recommends indoor conditions away from wet environments. This is a product limitation, not a conservative recommendation that can be ignored with extra tape.

Indoor-only means:

* do not mount it on an outdoor roof, mast, vehicle exterior, fence, pole or exposed wall;
* do not use it in a greenhouse, bathroom, walk-in cooler, wash-down area or any place where condensation, spray or dripping water reaches the base;
* do not place it on a surface that heats in direct sun or where rainwater pools;
* keep the cable entry and connector dry; a cover over the antenna does not seal the base;
* if the site is damp, choose a sealed outdoor antenna mount instead of wrapping this base in tape.

The magnet and plastic body are not engineered as a weatherproof enclosure. Condensation can enter from the cable exit, migrate through the connector and corrode the RF path. The result is not only a failed mount but also a high-VSWR load that can reduce coverage or stress a transmitter.

### Mechanical layout and connector chain

![RAKA0C52 base dimension drawing](https://images.docs.rakwireless.com/accessories/raka0c52/3.base-dimension.png)

_RAKA0C52 mechanical drawing: Ø88.0 × 27.5 mm base with a 2 m cable. Source: RAKwireless RAKA0C52 datasheet._

The base is approximately 88 mm across and 27.5 mm high. That footprint matters on a narrow metal shelf or cabinet: the full base must sit flat, not overhang an edge. The cable is 2 m long and permanently attached to the base, so the radio must be within reach of that lead, allowing for a service loop and avoiding sharp bends.

The RF chain is:

`antenna → N-Type male/female interface → 2 m LMR200 → RP-SMA male → radio RP-SMA female port`.

Some devices use a different RP-SMA gender or an SMA port. The store says an SMA male version can be requested from RAKwireless, but the standard SKU ships with RP-SMA male. Do not force an SMA connector onto an RP-SMA port; the centre contacts are reversed and the threads may mate while damaging the contacts. Use a correct adapter only if necessary and keep the total number of adapters small.

![RAKA0C52 side view of the magnetic base](https://store.rakwireless.com/cdn/shop/products/Antenna-Magnetic-Base_Side_View_2_1200x1200.png?v=1602139613)

_Magnetic base side view showing the low-profile body and cable exit. Source: RAKwireless store listing._

![RAKA0C52 top view](https://store.rakwireless.com/cdn/shop/products/Antenna-Magnetic-Base_Top_View_2_1200x1200.png?v=1602139613)

_Top view of the magnetic base and antenna socket. Source: RAKwireless store listing._

### Choosing a compatible antenna

The base has an N-Type female antenna connector, a 0–6 GHz broadband path and a ≥2 W rating. A compatible antenna must therefore have an N-Type male connector, cover the radio’s band and remain within the base’s power rating. For LoRaWAN, common choices include a short 868/915 MHz whip, a small fiberglass antenna or a compact indoor antenna covering the regional plan.

| Antenna choice                     | Suitability with RAKA0C52       | Notes                                                                              |
| ---------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------- |
| Sub-GHz LoRa whip with N-Type male | Good                            | Lightweight and easy to orient; check that the whip is not too tall for the magnet |
| 860–930 MHz fiberglass antenna     | Possible indoors                | Heavier and longer; verify stability and ceiling clearance                         |
| 2.4 GHz Wi-Fi/ISM antenna          | Electrically covered by 0–6 GHz | Base is broadband, but the radio and cable loss must suit 2.4 GHz                  |
| Antenna with RP-SMA male           | Not direct                      | Requires an adapter; avoid stacking adapters                                       |
| Antenna with SMA male              | Not direct                      | Different interface; use a correct, low-loss adapter                               |
| Outdoor antenna or mast            | Not recommended on this base    | The base is not weatherproof and not a structural mount                            |

The magnet is intended to hold the base and a reasonably sized indoor antenna. A tall, heavy antenna creates a longer lever arm and can slide or tip if the surface is struck. Check stability before walking away. Keep the antenna away from large metal objects that shadow the pattern, while accepting that the magnetic base itself must sit on ferromagnetic metal. A small steel plate can provide a stable mounting point while the antenna remains clear of the larger cabinet.

### Mounting surface selection

The magnet needs a flat, clean ferromagnetic surface. Steel and some iron alloys work; aluminium, stainless steel grades with low magnetic permeability, glass, wood, plastic and painted non-metallic surfaces do not. A magnet may stick weakly to thin painted steel, but vibration can let it slide.

Choose a surface that is:

* **flat and dry**, with no oil, dust, water or abrasive grit;
* **large enough** to support the entire 88 mm base;
* **ferromagnetic**, tested with the base before placing the radio;
* **horizontal or gently sloped**, so gravity assists rather than pulls the base off;
* **away from heat vents, motors, pumps and strong vibration**;
* **clear of sensitive equipment**, credit cards, mechanical watches and magnetic storage media.

Clean the surface with a dry or lightly damp cloth and dry it completely. Do not use solvent that attacks paint or the base. Test the holding force by attaching the base without the antenna, then fit the antenna and check stability again. If the base slides easily, use a larger steel plate or choose a different mounting method; do not rely on double-sided tape to make a non-magnetic surface work.

### Installation procedure

#### Step 1 — Confirm the radio connector and power limit

Identify the radio’s antenna port. The RAKA0C52 standard cable ends in RP-SMA male, so the radio must have an RP-SMA female port or a correct adapter. Verify the radio’s maximum conducted output and the antenna’s gain. The assembled system must keep EIRP within local limits and stay below the base’s ≥2 W input rating.

#### Step 2 — Choose an indoor location

Place the base where the antenna has a clear horizontal view of the devices it must serve. Avoid metal cabinets directly in front of the antenna, dense wiring, power supplies and large motors. For a desk or lab, elevate the base above the work surface if possible. For a room-scale LoRaWAN gateway, central placement and height usually matter more than a small gain change.

#### Step 3 — Prepare the surface and fit the base

Clean and dry the ferromagnetic surface. Place the base flat, with the cable exit oriented toward the radio so the lead is not forced into a tight bend. Fit the antenna hand-tight to the N-Type female connector. Check that the base cannot slide and that the antenna remains vertical. Do not overtighten the antenna or use pliers on the connector.

#### Step 4 — Route the 2 m cable safely

Keep the LMR200 cable away from sharp edges, hot surfaces and moving parts. Maintain a bend radius appropriate to the cable; do not kink it at the base exit. Leave a small service loop so moving the radio does not pull directly on the connector. If the cable must cross a walkway, secure it or route it overhead; a trip hazard is an installation failure even if the RF path works.

#### Step 5 — Connect the radio

Align the RP-SMA connector carefully, check the centre contact, and tighten by hand. Do not cross-thread the fine RP-SMA threads. If an adapter is required, fit it with the same care and support the joint so its weight is not carried by the radio’s small connector. Keep unused ports capped and dry.

#### Step 6 — Verify reception and stability

Power the radio and compare RSSI, SNR and packet delivery with the previous antenna or with a known reference. Check that the base holds under light vibration and that the antenna remains upright. Record the radio port, antenna model, cable route and measured baseline.

### VSWR, mismatch loss and cable loss

The RAKA0C52 is specified for VSWR ≤2.0. VSWR 2.0 corresponds to a reflection coefficient of `(2 − 1)/(2 + 1) = 0.333` and a worst-case mismatch loss of:

`−10 × log10(1 − 0.333²) = 0.51 dB`.

At VSWR 1.5, the mismatch loss is about 0.18 dB. A healthy base and antenna should therefore add only a fraction of a dB of mismatch loss. A reading significantly above the antenna-plus-base specification usually points to a damaged connector, an adapter, a missing centre pin, a wrong-band antenna or a faulty cable.

The fixed 2 m LMR200 lead also adds insertion loss. LMR200 is a low-loss coaxial cable, but its attenuation rises with frequency and depends on the cable manufacturer’s exact construction. Use the published dB/m figure at the operating frequency; do not assume the same loss at 868 MHz and 2.4 GHz. As an illustrative calculation only, if a cable datasheet gives 0.2 dB/m at 915 MHz, 2 m adds about 0.4 dB, before connector loss. If it gives 0.35 dB/m at 2.4 GHz, the same 2 m adds about 0.7 dB.

For EIRP, add antenna gain and subtract the base cable loss:

`EIRP = radio power + antenna gain − cable loss − connector loss`.

A 14 dBm node with a 2 dBi antenna and 0.4 dB of cable loss produces approximately `14 + 2 − 0.4 = 15.6 dBm` EIRP. A 27 dBm gateway with a 3 dBi antenna and the same 0.4 dB loss produces about `29.6 dBm` EIRP. Check both the legal limit and the base’s 2 W rating.

### Commissioning and acceptance testing

Because the base is passive, commissioning consists of confirming the mechanical installation, the connector chain and the RF result.

| Check           | Method                                            | Pass condition                                                             |
| --------------- | ------------------------------------------------- | -------------------------------------------------------------------------- |
| Magnetic hold   | Fit base, then antenna; apply light lateral force | No sliding or tipping                                                      |
| Orientation     | Visual check                                      | Antenna vertical and clear of large metal                                  |
| Connector type  | Inspect and compare                               | RP-SMA male to RP-SMA female or correct adapter                            |
| Cable condition | Visual and continuity check                       | No kinks, cuts, crushed sections or loose connector                        |
| VSWR            | Meter or radio diagnostics if available           | Consistent with antenna plus base specification, ideally near or below 2.0 |
| Radio link      | Compare RSSI/SNR/uplink success before and after  | Stable, repeatable improvement or acceptable baseline                      |
| Safety          | Cable route and surface                           | No trip hazard, heat source or water exposure                              |

Measuring before and after is more informative than a single RSSI number. Place the antenna in the same location with the old and new mount where possible; otherwise, compare fixed test nodes over at least several hours. An apparent 1–2 dB difference can be caused by hand position, laptop position, furniture or gateway orientation, so keep the setup unchanged during the test.

### Maintenance and replacement

The magnetic base has no user-serviceable parts. Inspect it periodically:

* **Monthly in a busy lab or office:** check that the base has not slid, the antenna is still vertical and the cable is not pinched.
* **Every 6–12 months:** inspect the RP-SMA connector, cable jacket and N-Type interface for corrosion, loose centre pins or cracking.
* **After moving furniture or equipment:** recheck orientation and cable routing; nearby metal changes the pattern.
* **Before storage:** disconnect the antenna, cap the connectors, coil the cable without sharp bends and keep the base dry.
* **If the base is dropped:** inspect the plastic body, magnet retention and cable exit. Replace it if cracked or if the connector feels loose.

Do not immerse the base, clean it with a hose, leave it in a damp vehicle overnight or expose it to direct rain. If an installation needs outdoor mounting, replace the RAKA0C52 with a sealed outdoor mount and weatherproof antenna.

### Troubleshooting

| Symptom                         | Likely cause                                                          | Diagnostic                                        | Resolution                                                               |
| ------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------ |
| Base will not stick             | Surface is aluminium, plastic, wood or non-magnetic stainless steel   | Test with the base on a known steel plate         | Move to a ferromagnetic surface or use a steel mounting plate            |
| Base slides under vibration     | Painted or thin steel, dirty surface, heavy antenna                   | Clean surface and test hold without antenna       | Use thicker steel plate or a different mount                             |
| RSSI lower than expected        | Antenna beside metal, poor placement, wrong band or cable loss        | Move antenna away from metal and compare readings | Reposition, use the correct band and shorten/avoid adapters              |
| No signal at all                | RP-SMA/SMA mismatch, loose connector or radio antenna port not active | Inspect connector and check radio diagnostics     | Use the correct gender and confirm the active port                       |
| Intermittent packets            | Cable kink, loose adapter, nearby interference                        | Wiggle-test cable while monitoring RSSI/VSWR      | Secure cable, remove adapter, relocate away from noise                   |
| VSWR above 2.0                  | Wrong antenna band, damaged pin or damaged cable                      | Test antenna alone and then with base             | Replace faulty component; confirm the antenna is tuned to the radio band |
| Base becomes warm or smells hot | Excessive RF power or nearby equipment                                | Check conducted power and base rating             | Reduce power below 2 W and keep away from heat sources                   |
| Moisture or corrosion           | Indoor-only base exposed to damp or water                             | Inspect cable exit and connectors                 | Remove from service; replace with an outdoor-rated mount                 |
| Magnet weakens over time        | Heat, mechanical shock or poor-quality surface                        | Compare hold on a clean steel plate               | Replace the base or relocate away from heat                              |
| Antenna tips over               | Tall/heavy antenna, small footprint or vibration                      | Check lever arm and surface                       | Use a lighter antenna, larger steel plate or alternative mount           |

### Frequently asked questions

**Is the RAK Magnetic Mount for Antennas waterproof?** No. RAKwireless explicitly says it is not watertight and not suitable for outdoor mounting. Use it only indoors, away from moisture.

**What antenna connector does it have?** The antenna side is N-Type female. The radio side is RP-SMA male per the store listing; the datasheet describes the cable as N-Type female to RP-SMA. Confirm the connector before ordering an antenna or adapter.

**Does the base include an antenna?** No. It includes the magnetic base and its 2 m LMR200 cable. The antenna is a separate item.

**Does it work with LoRaWAN?** Yes, if the attached antenna covers the LoRaWAN band and the radio has the matching connector. The base itself is specified from 0 to 6 GHz, so the antenna and radio determine the operating band.

**Can I use it on a car roof?** Only indoors or in a dry, protected enclosure. A car exterior is exposed to rain and road spray, so this base is not suitable.

**What is the maximum input power?** The overview and store state ≥2 W. Ignore the corrupted “5% \~ 95%” entry in the datasheet’s maximum input power row; it is the humidity range. Check your radio’s conducted power before use.

**Will it improve my signal?** It mainly provides mechanical support and a cable. Signal improvement depends on the antenna fitted and its placement. Moving the antenna away from metal and into a clearer position often helps more than the base itself.

**Can I use an SMA antenna with an adapter?** Only with the correct RP-SMA-to-SMA adapter and careful support. Too many adapters add loss and leverage on the radio connector. A direct-fit antenna is preferable.

**Is the base a ground plane?** No. It is a magnetic mounting base. A nearby metal surface affects the antenna pattern, but the base is not documented as a tuned ground plane.

**Can I use it with a fiberglass antenna?** A lightweight 3 dBi fiberglass antenna may be stable indoors if the base has enough holding force and ceiling clearance. Check the lever arm and keep it dry; for outdoor installation, use a proper mast and bracket.

### Planning indoor coverage around the base

A magnetic base is most useful when the radio would otherwise sit behind a metal enclosure, under a desk or beside a power supply. Once the antenna is raised onto a steel cabinet or shelf, give it as much clear space as the room allows. Aim for at least a quarter wavelength of clearance from large metal surfaces where practical; at 868–915 MHz a quarter wavelength is roughly 8 cm. That is a planning guide, not a specification, but it explains why an antenna touching a cabinet door behaves differently from one standing a few centimetres clear on the base.

| Indoor situation                           | Main risk                                                         | Practical placement                                                                                     |
| ------------------------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Office desk or laboratory bench            | Laptop, monitor and test equipment close to the antenna           | Put the base near the edge of the bench with the antenna above screen height and away from cables       |
| Steel equipment cabinet                    | Pattern distortion and multipath from the cabinet door            | Put the base on a clear part of the top surface, not in front of the door seam or beside a vent         |
| Control room or plant room                 | Electrical noise, drives, relays and variable-frequency equipment | Keep the base and lead away from drives, power supplies and motor housings; test with equipment running |
| Classroom, meeting room or hotspot         | People and furniture absorb signal and change the pattern         | Mount high enough to clear seated occupants and keep the antenna out of walkways                        |
| Warehouse office or mezzanine              | Metal racking creates fast-fading nulls                           | Try several positions a half-metre apart; small moves can change SNR by several dB                      |
| Dry vehicle cab or enclosed trailer office | Vibration and condensation risk                                   | Use only in a dry, climate-controlled space; this base is not a weatherproof vehicle mount              |

Do not place the base on top of a radio, power supply, UPS or amplifier. Exceeding the documented −40 to +65 °C operating range can degrade the magnet and plastic, while power supplies and amplifiers add electrical noise. Also keep the antenna away from large speakers, transformers and electric motors. If the room has a strong interfering source, move the receiver away from it and improve antenna height before adding an amplifier or a larger antenna. An amplifier raises both the wanted signal and the interference, and it can easily exceed the base's power rating.

### A repeatable A/B placement test

“It seems better” is not a commissioning result. Use a short, controlled comparison so that a placement decision can be repeated and reviewed. Fix the radio's region, spreading factor, transmit power and data rate for the test; change one thing at a time; and keep the gateway or peer node in the same position. If the radio is battery powered, note the battery voltage or use mains power so that a sagging supply does not masquerade as an RF change.

1. **Establish a baseline.** Fit the antenna to the base, place the base in the first position and log at least 20 uplinks or 30 minutes of traffic; for a production site, log 12–24 hours.
2. **Record the conditions.** Note the position, antenna height, orientation, nearby metal, distance to the radio and any equipment that was running.
3. **Move only the base.** Move the base to the second position while leaving the radio, antenna, data rate and test packets unchanged.
4. **Repeat the same measurement.** Collect the same number of packets or the same time window.
5. **Compare distributions, not single readings.** Look at median and worst-case RSSI and SNR, uplink delivery ratio, retransmissions and gateway noise floor.

| Metric                | Why it matters                           | What a useful improvement looks like                            |
| --------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| RSSI                  | Received signal strength                 | A consistent increase across the test set, not one lucky packet |
| SNR                   | Signal above the noise floor             | Stable or improved SNR, especially at the weakest packets       |
| Uplink delivery ratio | End-to-end success                       | More packets delivered with fewer retries                       |
| Worst-case RSSI/SNR   | Link reliability for edge devices        | Fewer deep fades and dropouts                                   |
| Gateway noise floor   | Local interference                       | Lower noise away from equipment                                 |
| Stability over time   | Mechanical and environmental reliability | No drift after the first hour or after equipment starts         |

A 2–3 dB median change is meaningful only if the test conditions were held constant. If the base is moved 20 cm and the antenna is also rotated, the result cannot be attributed to position. Test at the spreading factor and payload interval used in service; a slow, long-payload test can make a marginal link look healthy because it samples the channel at one time of day.

### Connectors, adapters and the loss budget

The base presents an N-Type female antenna socket and a 2 m LMR200 lead ending in RP-SMA male according to the store listing. A compatible antenna therefore needs an N-Type male connector, and the radio needs an RP-SMA female port or a correct adapter. RP-SMA and SMA look similar but have opposite centre contacts: an RP-SMA male has a socket in the centre, while an SMA male has a pin. Forcing the wrong pair together can bend the contact and destroy both connectors. Check gender by looking at the centre contact and the thread, not by guessing from the cable end.

Every adapter adds insertion loss, a possible undefined impedance transition, extra mechanical leverage and one more place for a loose connection. Use one correctly specified adapter only when the radio cannot be changed, support its weight with a tie or strain relief and keep the total connector count small. Do not stack RP-SMA-to-SMA, SMA-to-N and extension adapters in series. If a longer reach is needed, replace the adapter stack with a single correctly terminated coaxial jumper of the required length and keep the base lead out of tension.

As an illustrative loss budget only, if a vendor specifies 0.2 dB/m for the LMR200 cable at 915 MHz, the fixed 2 m lead contributes about 0.4 dB. Two additional adapters at roughly 0.1 dB each add 0.2 dB, so the path loss rises to about 0.6 dB before the antenna. At 2.4 GHz those numbers are higher. These values are examples, not RAKwireless specifications; use the actual cable and adapter data. The important conclusion is that the base lead is part of the RF path, and adding a long thin extension can consume more signal than changing the antenna gain supplies.

### Safe power, EIRP and radio settings

The base is rated for at least 2 W by the overview and store. Converting that to dBm gives `10 × log10(2000 mW) ≈ 33.0 dBm`. A 27 dBm gateway radiates about 0.5 W, a 30 dBm radio about 1 W and a 33 dBm source about 2 W before antenna gain. A low-power LoRa node at 14 dBm is far below the base limit, but external power amplifiers and some test transmitters can exceed it. Confirm the actual conducted power at the radio port before connecting an amplifier.

EIRP is what the regulator limits, not the base's input rating alone. With a 14 dBm node, a 2 dBi antenna and 0.4 dB of cable loss, EIRP is about `14 + 2 − 0.4 = 15.6 dBm`. With a 27 dBm gateway, a 3 dBi antenna and the same 0.4 dB loss, EIRP is about `27 + 3 − 0.4 = 29.6 dBm`; if the gateway is also set to a higher gain antenna or a shorter cable, EIRP rises further. Set the radio's region, data rate and transmit power to lawful values and record them. The base does not attenuate or regulate the transmitter.

### Procurement checklist and bill of materials

The magnetic base is not a complete antenna system. Before ordering, assemble the full bill of materials so that the installation does not stall for a missing connector or surface.

| Item                                       | Required?       | What to confirm                                                                     |
| ------------------------------------------ | --------------- | ----------------------------------------------------------------------------------- |
| RAK Magnetic Mount for Antennas / RAKA0C52 | Yes             | SKU 920042, 2 m LMR200 lead, N-Type female antenna socket and RP-SMA male radio end |
| Antenna                                    | Yes, separately | N-Type male, correct regional band and power rating; include its gain in EIRP       |
| Steel mounting plate                       | Sometimes       | Ferromagnetic, flat, larger than the 88 mm base, stable under vibration             |
| Adapter                                    | Only if needed  | Correct gender and impedance; one adapter rather than a stack                       |
| Cable clips or ties                        | Yes             | Hold the 2 m lead without crushing it and remove strain from the radio connector    |
| Connector caps                             | Recommended     | Keep unused ports clean and dry during storage                                      |
| Test equipment                             | Recommended     | Power meter or radio diagnostics for RSSI, SNR and VSWR where available             |
| Weatherproofing                            | Not applicable  | The base is indoor-only; use a sealed outdoor mount instead                         |

Record the surface material, base position, antenna model, connector chain, radio settings, measured EIRP, received signal metrics and date in the asset register. Photograph the base position before and after cable routing. If the installation is temporary, label the lead so that it is not mistaken for a permanent outdoor feed or disconnected during cleaning.

### Cleaning, storage and end-of-life checks

Disconnect power before cleaning or moving the radio. Wipe the plastic base, cable jacket and connectors with a dry or lightly damp cloth; dry immediately. Do not use solvents, abrasive cleaners or a pressure washer. Check that the magnet still holds firmly after cleaning and that no grit is trapped under the base. Coil the cable in a loose loop with a diameter well above the minimum bend radius, secure it with a soft tie and cap both connectors when the assembly is stored.

Retire the base if the plastic body is cracked, the magnet has lost hold, the cable jacket is cut, the centre contact is bent or the connector is corroded. A damaged RP-SMA contact can make intermittent contact as the cable moves, producing exactly the kind of fading that is otherwise blamed on the radio. Replacement is inexpensive compared with debugging a marginal link. Never attempt to splice the LMR200 lead or replace the magnet with a stronger aftermarket magnet without RAKwireless confirmation; the mechanical and RF design is not documented for field modification.

### Downloads and technical documents

| Resource                                                                                                    | Purpose                                                                              |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [RAKA0C52 product overview](https://docs.rakwireless.com/product-categories/accessories/raka0c52/overview/) | Official feature list and model name                                                 |
| [RAKA0C52 datasheet](https://docs.rakwireless.com/product-categories/accessories/raka0c52/datasheet/)       | Electrical, mechanical and environmental table; note the corrupted maximum-power row |
| [RAKwireless store: Antenna Magnetic Base](https://store.rakwireless.com/products/antenna-magnetic-base)    | SKU 920042, package contents, connector wording and indoor-only warning              |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                           | Related antenna and gateway documentation                                            |
| [RAKwireless forum](https://forum.rakwireless.com/)                                                         | Community installation experience                                                    |
| [RAKwireless support](https://www.rakwireless.com/en-us/contact-us)                                         | Connector variant and application confirmation                                       |

### References and validation

This guide was assembled from the **RAKA0C52 product overview**, the **RAKA0C52 datasheet**, and the **RAKwireless store listing for SKU 920042**. VSWR-to-mismatch and EIRP examples were calculated locally from the stated assumptions; the cable-loss example is explicitly illustrative because RAKwireless does not publish a dB/m figure for the lead in the reviewed documents. No base was mounted outdoors or tested for ingress, holding force or RF performance for this review.

Source issues noted and scoped above: the datasheet’s maximum input power row says “5% \~ 95%,” which is inconsistent with the overview and store value of ≥2 W; the store title “Magnetic Mount for Antennas” differs from the official model name “Magnetic Antenna Base”; the datasheet describes the radio connector simply as N-Type female to RP-SMA while the store specifies RP-SMA male; and no SKU-to-model table was found. The product’s indoor-only limitation is an explicit manufacturer/store warning, not an inference.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
