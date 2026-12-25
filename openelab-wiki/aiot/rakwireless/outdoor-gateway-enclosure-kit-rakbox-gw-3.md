---
description: >-
  Outdoor Gateway Enclosure and RAKBox-GW-3 kit guide for RAK7244, RAK7244C and
  RAK7244P gateways: bundle contents, PoE splitter and injector ratings, antenna
  leads, step-by-step assembly, pole mounting
keywords:
  - outdoor gateway enclosure
  - RAKBox-GW-3
  - RAK Outdoor Enclosure Kit
  - RAK7244 outdoor case
  - RAK7244C enclosure
  - RAK7244P enclosure
  - 910092 enclosure
  - RAK gateway outdoor enclosure
  - PoE splitter 48V 5V
  - RG316 N-type antenna cable
  - N-type to RP-SMA cable
  - RAKBox-GW-3 assembly
  - outdoor LoRaWAN gateway enclosure
  - gateway pole mount
  - antenna connector weatherproofing
  - outdoor gateway installation
---

# Outdoor Gateway Enclosure Kit: RAKBox-GW-3 Assembly, Contents and Deployment

{% hint style="info" %}
**Exact product and bundle warning:** The workbook row cites an **IoT-Shop Outdoor Gateway Enclosure**, retailer SKU **RAK-910092**, at **€74.85 including VAT**. RAKwireless publishes the matching hardware family as the **Outdoor Enclosure Kit H D4/D4+/D4P**, built around the **RAKBox-GW-3** enclosure. The official assembly pages cover **RAK7244 (D4), RAK7244C (D4+) and RAK7244P (D4P)**, and explicitly state that the gateway itself is **not included**. Bundle contents differ by gateway version—for example, the RAK7244 kit lists two LTE antenna leads, the RAK7244C lists one LoRa, one GPS and two LTE leads, and the RAK7244P lists no PoE splitter and no LTE leads. Confirm the exact bundle and dimension before ordering. Enclosure dimensions, weight, material and ingress-protection rating are **not stated in reviewed source**.
{% endhint %}

### What the enclosure is — and what it is not

The Outdoor Enclosure Kit is a weather-protected mechanical and power-accessory package for turning an indoor RAK WisGate Developer board into a pole-mounted outdoor gateway. It provides the RAKBox-GW-3 housing, an internal mounting plate, cable glands, a PoE power path, antenna feed cables and the hardware needed to attach the box to a mast.

It is not a gateway, a LoRa antenna, an LTE antenna, a solar power system, a battery or a lightning-protection system. It does not make any gateway intrinsically waterproof by itself: the installer must seat the lid gasket, seal every gland and connector, create drip loops and inspect the result. It also does not convert a non-PoE gateway into a PoE gateway unless the kit includes the matching splitter and the gateway has the correct USB-C power input.

![RAK Outdoor Enclosure Kit components laid out around the RAKBox-GW-3](https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/outdoor-kit.png)

_RAK Outdoor Enclosure Kit for the D4/D4+/D4P family. The kit supplies the outdoor box, mounting plate, power accessories, antenna leads and pole hardware; the gateway is sold separately. Source: RAKwireless Outdoor Enclosure Kit documentation._

### Which kit matches which gateway

| Gateway version                | Outdoor kit basis | PoE hardware in documented kit                                                    | Antenna leads and GPS                                                              | Typical application                                                   |
| ------------------------------ | ----------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| RAK7244 WisGate Developer D4   | RAKBox-GW-3       | 48 V PoE splitter to 5 V / 2.4 A USB-C; 100–240 V AC to 48 V / 0.5 A PoE injector | RG316 N→RP-SMA for LoRa; two N→RP-SMA for LTE; N→SMA for GPS; GPS antenna included | Multi-radio developer gateway                                         |
| RAK7244C WisGate Developer D4+ | RAKBox-GW-3       | Same splitter and injector set                                                    | RG316 N→RP-SMA for LoRa; two N→RP-SMA for LTE; N→SMA for GPS; GPS antenna included | LTE-enabled developer gateway                                         |
| RAK7244P WisGate Developer D4P | RAKBox-GW-3       | 100–240 V AC to 48 V / 0.5 A PoE injector; **no PoE splitter listed**             | RG316 N→RP-SMA for LoRa; N→SMA for GPS; GPS antenna included; no LTE leads listed  | PoE-native developer gateway                                          |
| RAK Box / other gateway        | Not confirmed     | Not stated in reviewed source                                                     | Not stated in reviewed source                                                      | Confirm mounting holes, dimensions, power input and gland count first |
| Generic outdoor cabinet        | Different product | Separate                                                                          | Separate                                                                           | Do not assume the RAKBox-GW-3 fits larger gateways                    |

### Official kit contents by variant

The most reliable way to avoid a missing-part surprise is to compare the purchase order with the variant-specific official list.

| Item                                             | RAK7244                    | RAK7244C                   | RAK7244P                   | Notes                                                                   |
| ------------------------------------------------ | -------------------------- | -------------------------- | -------------------------- | ----------------------------------------------------------------------- |
| RAKBox-GW-3 outdoor enclosure                    | Yes                        | Yes                        | Yes                        | Lid gasket and mounting plate documented                                |
| Mounting plate                                   | Yes                        | Yes                        | Yes                        | Gateway fastens to it; PoE splitter is tie-mounted on applicable kits   |
| PoE splitter, 48 V in → 5 V / 2.4 A USB-C out    | Yes                        | Yes                        | Not listed                 | Not interchangeable with a generic splitter                             |
| PoE injector, 100–240 V AC in → 48 V / 0.5 A out | Yes                        | Yes                        | Yes                        | Installation requires protected indoor outlet or weatherproof enclosure |
| Power cord for PoE injector                      | Yes                        | Yes                        | Yes                        | Regional plug must be confirmed                                         |
| Zip tie, PVC tape, waterproof tape               | Yes                        | Yes                        | Yes                        | Consumables for cable management and weatherproofing                    |
| RG316 N-type to RP-SMA male, LoRa                | Yes                        | Yes                        | Yes                        | One lead                                                                |
| RG316 N-type to RP-SMA male, LTE                 | Two leads                  | Two leads                  | Not listed                 | RAK7244/RAK7244C variants only                                          |
| RG316 N-type to SMA male, GPS                    | Yes                        | Yes                        | Yes                        | One lead                                                                |
| GPS antenna with mounting bracket                | Yes                        | Yes                        | Yes                        | Antenna itself included                                                 |
| Pole cross-bracket, clamps and M6 hardware       | Assembly section documents | Assembly section documents | Assembly section documents | Confirm bag contents on receipt                                         |
| RAK7244 / RAK7244C / RAK7244P gateway            | **No**                     | **No**                     | **No**                     | Sold separately                                                         |
| External LoRa/LTE antenna                        | Not listed as included     | Not listed as included     | Not listed as included     | Order the correct regional antenna separately                           |

### Official specifications versus unavailable values

| Parameter                        | Documented value               | Status                                                                  |
| -------------------------------- | ------------------------------ | ----------------------------------------------------------------------- |
| Enclosure model                  | RAKBox-GW-3                    | Official documentation                                                  |
| Supported documented gateways    | RAK7244, RAK7244C, RAK7244P    | Official assembly guides                                                |
| PoE injector input               | 100–240 V AC                   | Official kit inclusion summary                                          |
| PoE injector output              | 48 V DC, 0.5 A                 | Official kit inclusion summary; 24 W nominal                            |
| PoE splitter input/output        | 48 V in, 5 V / 2.4 A USB-C out | Official kit inclusion summary; for documented RAK7244/RAK7244C bundles |
| LoRa/LTE lead                    | RG316, N-type to RP-SMA male   | Official kit inclusion summary                                          |
| GPS lead                         | RG316, N-type to SMA male      | Official kit inclusion summary                                          |
| Operating temperature            | Not stated in reviewed source  | Confirm for the final site                                              |
| Enclosure material               | Not stated in reviewed source  | Confirm UV, corrosion and fire requirements                             |
| External dimensions              | Not stated in reviewed source  | Confirm mast space and antenna clearance                                |
| Weight                           | Not stated in reviewed source  | Confirm pole/wall loading                                               |
| Ingress protection               | Not stated in reviewed source  | Do not advertise a rating without written confirmation                  |
| Grounding terminal specification | Not stated in reviewed source  | Follow local code and gateway installation manual                       |

### Sealing, materials and thermal management

The reviewed official pages describe the lid gasket, the cable glands and the mounting hardware but do not publish the enclosure material, the ingress-protection rating or any thermal data. Treat sealing and heat as installers' responsibilities to be verified on site.

**Sealing principles.** The RAKBox-GW-3 relies on a compression gasket in the lid groove, not on sealant. A correctly seated gasket needs no silicone; adding sealant can prevent the gasket seating, trap water and make later service impossible. Keep the groove clean and free of grit, check the gasket for cuts and permanent set, and tighten lid screws evenly in a cross pattern so compression is uniform. Every cable entry must use the correct gland with its internal seal and grommet matched to the cable's outer diameter: a gland that is too large for the cable leaves an annular gap, and one that is too small will not compress. Leave unused entries sealed with their blind plugs.

Condensation is normal in any outdoor enclosure that sees day–night temperature swings. Warm, humid air inside an enclosure condenses when the outer wall cools. Practical countermeasures are to keep the external glands pointed downward, avoid opening the enclosure on damp days, avoid trapping wet cables inside, use drip loops on every cable and never mount the box with a gland facing upward. Avoid desiccant packs unless you plan to replace them; a saturated pack becomes a water reservoir.

**Thermal management.** A gateway inside a sealed box dissipates its operating power as heat (RAK lists around 3 W typical for several WisGate models). In still air with no sun, a small box can be several degrees hotter than ambient; in direct summer sun, surface temperature and internal air temperature can rise far above ambient. There is no published thermal rating for the RAKBox-GW-3, so design conservatively:

* Mount the box in shade where possible, or fit a stand-off sun shield that does not obstruct the gasket.
* Avoid mounting on dark metal surfaces that radiate heat into the box.
* Keep cables and the PoE splitter clear of the gateway's cooling plate.
* Prefer a light-coloured box; confirm the delivered colour and material rather than assuming.
* Add a temperature logger during commissioning in hot climates and check the gateway's own temperature telemetry if available.
* Never drill extra vents: that trades a thermal problem for a water-ingress problem.

If the site's summer ambient is high and the gateway has a documented maximum operating temperature, calculate the margin and consider a larger enclosure or a lower-power gateway instead of forcing the kit beyond its range.

### Cable glands, cable routing and strain relief

| Task              | Good practice                                                              | Fault to avoid                                                                   |
| ----------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Gland selection   | Match gland and grommet to the cable's outer diameter, in mm               | Forcing a cable into a gland too small for it; leaving a gap in an oversized one |
| Gland orientation | Point downward or sideways, never upward                                   | Water tracking into the box along the cable                                      |
| Tightening        | Hand-tight plus a small rotation; follow the gland's own instructions      | Crushing the jacket, cutting the seal or cross-threading                         |
| Drip loop         | Form a low point below the gland before the cable rises to its destination | Cable rising straight up into the gland, acting as a drain                       |
| Strain relief     | Fix the cable to the mast or bracket with clips below the gland            | Connector carrying cable weight                                                  |
| Service loop      | Leave enough slack inside to lift the plate without disconnecting          | Tight, taut looms that pull on the gateway                                       |
| Unused entries    | Keep blind plugs fitted and tightened                                      | Open gland hole left unsealed                                                    |
| Labeling          | Label each lead at both ends: LoRa, GPS, LTE-MAIN, LTE-AUX, PoE            | Swapping LTE and GPS leads during reassembly                                     |

### Tools and consumables checklist

| Item                                                | Use                                                        |
| --------------------------------------------------- | ---------------------------------------------------------- |
| Phillips and flat screwdrivers, small torque driver | Lid screws, gateway plate screws, terminal hardware        |
| Socket or spanner set for M6 nuts and bolts         | Pole bracket, clamps                                       |
| Cable knife and stripping tool                      | Preparing Cat5e/Cat6 and the cable jacket at gland entries |
| RJ45 crimp tool and continuity tester               | Terminating or repairing the data cable                    |
| Multimeter                                          | Confirming PoE voltage present and the absence of shorts   |
| Cable ties and flush cutters                        | Fixing the PoE splitter, loom dressing                     |
| Weatherproof tape or self-amalgamating tape         | Sealing external antenna connector joints                  |
| Ladder, harness and suitable PPE                    | Access to the mounting position                            |
| Camera or phone                                     | Recording the as-built configuration and labels            |
| Permanent marker and labels                         | Cable, antenna and port identification                     |
| Spare glands and grommets                           | Recovering from a damaged seal without a second site visit |

### Grounding, surge protection and lightning

The kit supplies mechanical and power accessories; it does not include a lightning-protection system. An outdoor gateway is exposed to surge on two paths — the coax antenna ports and the Ethernet/PoE cable — and to direct or nearby strikes. Plan protection before the box goes on the mast.

1. **Bond the mast and bracket.** Connect the pole, cross-bracket and any metal enclosure to the site's earthing system with a conductor sized to local code; a common minimum for lightning bonding is 10 AWG (about 6 mm²). Use a proper bonding clamp, not a hose clip.
2. **Protect the coax.** Fit a 50 Ω coax surge arrestor on each antenna feed at the building entry with the lowest insertion loss available at 868 MHz, and bond its earth terminal with a short, straight lead.
3. **Protect the Ethernet/PoE run.** Use an Ethernet surge protector rated for the PoE voltage and current at the building entry, and bond it to the same earth reference. Check that it does not reduce the PoE voltage at the gateway below its minimum.
4. **Keep the entry neat.** Route the coax and Ethernet directly to the entry point, avoid loops that encourage surge pickup, and never use the gateway's connectors or the enclosure as the earthing conductor.
5. **Consider an air terminal.** If the assembly is the highest point on a roof, install a separate air terminal whose protected zone covers the enclosure and antennas, or document a risk assessment that accepts the exposure.

Verify the whole protection scheme against local electrical code and, where required, a qualified lightning-protection designer. Re-inspect earthing and arrestors after storms. The RAK7289V2 and other outdoor gateway guides in this wiki discuss the same protection principles; the enclosure does not change them.

### Wind loading and pole-mount structural checks

Dimensions and weight of the enclosure are not published in the reviewed sources, so a full structural calculation must wait for the delivered hardware. An illustrative order-of-magnitude check shows what to expect. Suppose the box presented a face of 0.30 m × 0.20 m = 0.06 m² with a drag coefficient near 1.2. At 40 m/s wind (144 km/h), dynamic pressure is `0.5 × 1.225 × 40² = 980 Pa`, giving a drag of `0.5 × 1.225 × 1.2 × 0.06 × 1600 ≈ 71 N` on the box alone. Add the antennas (a 1.3 m 8 dBi collinear is itself about 38 N at 40 m/s) and apply a safety factor.

| Check                   | What to confirm                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------- |
| Pole diameter           | Within the clamp's rated range; the crossing bracket must sit square on the pole   |
| Pole material and gauge | Calculated for the combined box + antenna moment, not just the box weight          |
| Fixings                 | M6 hardware installed with washers; confirm torque and thread locking              |
| Clamp position          | Box and antenna both clamped, neither free to rotate                               |
| Orientation             | Glands pointing down/sideways; solar exposure minimised; antenna clear of metal    |
| Service access          | Enough clearance to open the lid and reach connectors without dismantling the mast |
| Cable support           | All cables clipped, drip loops formed, no load on connectors                       |

### Power and RF architecture

The RAK7244 and RAK7244C variants receive 48 V over Ethernet from the PoE injector. Inside the enclosure, the PoE splitter separates power and data: the RJ45 side goes to the gateway's Ethernet connection, and the USB-C side provides 5 V / 2.4 A to the gateway. This keeps mains voltage outside the box. The RAK7244P is PoE-native and uses the injector directly; its documented kit does not include a USB-C splitter.

On the RF side, the kit's RG316 leads pass through glands and terminate at the enclosure's external connectors. The internal end connects to the gateway's RP-SMA or SMA ports. The external end is where the installer attaches the site antenna and weatherproofs the joint. Do not mix GPS and LTE leads: the connector types, impedance environment and antenna frequency are different. Label every lead at both ends before closing the lid.

![RAK7244C outdoor case with mounting plate and enclosure interior](https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244c/1.png)

_RAK7244C kit view with the RAKBox-GW-3 lid removed and the mounting plate exposed. The gateway and power accessories fasten to this plate before the plate is returned to the box. Source: RAKwireless RAK7244C Outdoor Case assembly guide._

### Step-by-step assembly

#### Step 1 — Inspect the delivered kit

Unpack on a clean, dry bench. Match every part against the variant table. Check the lid gasket for twists or cuts, inspect the gland threads and seals, verify the antenna leads with a continuity tester, and confirm the PoE injector's plug type and voltage label. Photograph the serial labels and any damage before assembly. Do not overtighten a gland on a bench before the cable is routed; that can crush the seal.

#### Step 2 — Open the enclosure and remove the mounting plate

Open the RAKBox-GW-3 lid, remove the top cover and lift out the mounting plate. Keep the lid screws and gasket in a clean container. Place the gasket where it cannot be stepped on or coated with dirt. Check that the internal threaded bosses and plate holes are free of debris.

#### Step 3 — Fasten the gateway to the plate

Unscrew the four screws from the bottom cooling plate of the gateway, **without removing the cooling plate itself**. Align the gateway with the matching holes in the mounting plate and refit those screws through the plate. Use the correct screw length so that it does not bottom out in the gateway chassis. The gateway should sit flat, with its connectors accessible and its cooling path unobstructed.

#### Step 4 — Mount and connect the PoE splitter

For RAK7244 and RAK7244C bundles, place the PoE splitter on the plate and secure it with the supplied cable tie. Connect the splitter's RJ45 lead and USB-C lead to the corresponding gateway ports. Route the cables so the lid cannot pinch them and so the USB-C connector is not supporting the splitter's weight.

#### Step 5 — Return the plate and connect the enclosure leads

Fix the mounted plate back inside the enclosure. Connect the RJ45 network cable from the cable gland to the splitter's RJ45 port—or directly to the PoE-native RAK7244P as applicable. Connect the internal RP-SMA LoRa lead, the GPS SMA lead and, on the LTE variants, both LTE RP-SMA leads. Hand-tighten until snug; do not use a long wrench. Check that each plug is fully seated before moving on.

#### Step 6 — Route and seal the glands

Route mains power and Ethernet so that no cable pulls on a connector. Tighten each gland according to its own design—usually hand-tight plus a small rotation—without cutting the jacket. Form a drip loop outside the box: the lowest point of the cable should be below the gland so water cannot run directly into the seal. Leave a service loop inside so the plate can be removed later without disconnecting everything.

#### Step 7 — Close the lid correctly

Seat the rubber gasket uniformly in its groove. It must not be twisted, pinched or contaminated by grit. Fit the lid and tighten screws in a cross pattern, not around the circumference in one direction. Confirm the lid sits flat all the way around. A visibly uneven lid seam is a leak path even if the screws feel tight.

#### Step 8 — Fit the pole cross-bracket and clamps

Fix the cross-bracket to the bottom of the enclosure with the four M6 × 12 bolts. Place two clamps around the chosen pole and tighten them with the M6 × 110 bolts, washers and nuts. Join the clamp assembly to the cross-bracket using the last bracket piece and the M6 × 30 bolts, washers and nuts. Check that the pole diameter is within the clamp's range and that the box cannot rotate or slide downward.

![RAK7244C enclosure with network and antenna leads connected](https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244c/6.png)

_Power, Ethernet and antenna leads connected inside the RAK7244C outdoor case before lid closure. Note the separate LoRa, GPS and LTE paths and the need for strain relief. Source: RAKwireless RAK7244C assembly guide._

### External antenna connections and weatherproofing

1. Confirm each external antenna is rated for the band and connector. The enclosure leads end in RP-SMA or SMA according to the official kit list, not N-type.
2. Clean the connector threads and inspect the centre pin. Mate the antenna to the correct port; do not force a reversed-polarity connector.
3. Wrap the joint first with PVC tape using approximately 50% overlap, starting below the connector and working upward.
4. Cut about 50 cm of waterproof tape, stretch it to roughly double length, and wrap three overlapping layers around the connector. Press it into place for several seconds.
5. Finish with three additional layers of PVC tape, again with 50% overlap, covering the head and tail of the connection.
6. Form a drip loop and secure the antenna cable to the mast below the connector. The connector should never carry the cable's weight.

Do not apply tape over a wet connector. If a joint must be redone, remove the old tape, dry the parts, inspect for corrosion and replace damaged seals. The kit's consumables are installation materials, not permanent maintenance-free protection; inspect them after the first winter and after any storm.

### Commissioning and acceptance testing

| Test              | Method                                                                   | Pass condition                                                           |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Mechanical fit    | Push, pull and rotate the enclosure gently by hand                       | No movement on pole; bolts and clamps tight; lid seated                  |
| Gasket and glands | Visual inspection around lid, glands and drip loops                      | Continuous gasket, no pinch, cables strain-relieved, drip loops present  |
| Continuity        | Test each antenna lead end-to-end and check centre-to-shield isolation   | Expected continuity and no unintended short                              |
| PoE voltage       | Measure injector output and gateway input with a meter                   | 48 V path present; gateway receives its specified 5 V USB-C or PoE input |
| Ethernet link     | Connect gateway to switch and inspect port LEDs                          | Negotiated link at expected speed; no intermittent drops                 |
| RF operation      | Power gateway and monitor channel activity and network-server connection | Gateway boots, joins network server, receives known node packets         |
| Thermal check     | Run for at least 30 minutes under normal load                            | No overheating, condensation or intermittent reboot                      |
| Weather test      | Inspect after rain or perform a controlled water-spray test from outside | No water inside; joints and glands dry                                   |

Do not perform a high-pressure spray test directly into a gland. If the manufacturer has not published an ingress-protection rating, say so in the handover record and schedule an inspection after the first rainfall. For a remote site, add a small internal desiccant pack only if it cannot contact terminals, and record when it must be replaced.

### Deployment scenarios

#### Rooftop or mast gateway

Mount the enclosure below the antenna with a short, supported coax run. Keep the PoE injector indoors or in a dry, protected equipment room; do not place a mains-powered injector loose inside the outdoor box. Ground the mast and use a surge protector appropriate to the site. Leave enough clearance to open the lid without hitting the antenna or roof.

#### Urban street cabinet or wall

Use the pole clamps or a wall bracket rated for the loaded weight. Keep the box above standing water and away from sprinkler spray. Verify that the external antennas do not create a trip hazard or obstruct pedestrian clearance. Check local rules for mounting height, visibility and electrical installation.

#### Developer evaluation outdoors

This kit is well suited to a temporary RAK7244-series test. Label the enclosure as a development unit, secure the power cord and use a residual-current device on the mains supply. After testing, inspect the gasket and dry the interior before storing the box; a temporary test setup should not become a permanent unlabelled installation.

#### LTE and GPS variant

Keep the LTE and GPS leads separated from the LoRa lead where practical, use the correct antenna for each service and verify GNSS reception after the lid is closed. LTE antennas need a ground plane or the antenna's documented mounting arrangement; a GPS antenna placed under metal will fail regardless of gateway configuration.

### Routine maintenance

* Quarterly: inspect lid gasket, gland tightness, cable chafe, drip loops and external tape.
* After storms: check mast alignment, antenna connectors, water ingress and enclosure fasteners.
* Annually: clean dust and debris from the box, inspect the gasket for compression or cracking, check the PoE injector and power cord, and re-test the gateway under load.
* Before battery or solar work: isolate mains and label the circuit.
* Keep a spare gasket, gland and weatherproofing tape in the maintenance kit. Replace consumables rather than reusing stretched tape.

### Troubleshooting

| Symptom                        | Likely cause                                                                | Check and remedy                                                                       |
| ------------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Gateway does not power         | Missing PoE splitter, wrong injector output or loose USB-C                  | Confirm bundle matches gateway; measure 48 V and 5 V paths; reseat connectors          |
| Gateway powers but no Ethernet | RJ45 not fully seated or cable gland damaged                                | Check link LEDs, swap patch lead, inspect gland and cable continuity                   |
| One antenna has no signal      | Wrong lead, cross-connected LTE/GPS/LoRa or damaged RP-SMA                  | Trace labelled leads, test continuity, verify antenna band and connector gender        |
| Water droplets inside lid      | Pinched gasket, loose gland, upward cable loop or condensation              | Isolate power, dry, inspect gasket/gland, re-seat lid, reform drip loop and retest     |
| Lid will not close flat        | Cable pinched in gasket, mounting plate misaligned or fastener wrong length | Remove plate, reroute cables, check screw length and boss alignment                    |
| Intermittent dropouts in wind  | Mast clamp loose or antenna cable pulling on connector                      | Tighten clamp hardware, add cable strain relief and inspect connector seating          |
| Overheating                    | Unit exposed to direct sun with inadequate airflow or wrong mounting        | Confirm maximum ambient, shade the box if allowed, check gateway thermal specification |
| PoE injector trips             | Wrong mains voltage, shorted cable or overloaded output                     | Isolate mains, inspect cable and glands, measure load; replace damaged injector        |

### Frequently asked questions

**Does the enclosure include a gateway?** No. Every official assembly page explicitly excludes the RAK7244, RAK7244C or RAK7244P gateway.

**Does it include a LoRa antenna?** The kit lists RG316 antenna leads and a GPS antenna, but not an external LoRa antenna. Order a band-matched antenna separately.

**What is the enclosure's IP rating?** It is not stated in the reviewed source. The gasket and glands are documented, but you should request written confirmation before claiming a specific IP rating.

**Why are bundle contents different?** The three gateway versions have different PoE and LTE requirements. The RAK7244P does not list a PoE splitter, and the RAK7244P list omits LTE leads. Match the kit to the gateway.

**Can I install the PoE injector inside the enclosure?** Only if the electrical installation and thermal design are approved for mains voltage in that enclosure. The standard documented assembly keeps the injector outside and brings 48 V PoE through the cable gland.

**Can I use a different PoE splitter?** The official bundle specifies a 48 V input to 5 V / 2.4 A USB-C output. A generic splitter may have the wrong voltage, current or pinout; verify before substitution.

**Is the enclosure waterproof?** The reviewed documentation does not publish an ingress-protection rating for the RAKBox-GW-3. It is designed for outdoor use with a gasket and glands, but you should request written confirmation of the rating before advertising it to a customer.

**What happens if the lid gasket is twisted?** It will not seal uniformly and water will find the path of least compression. Remove the lid, clean the groove, reseat the gasket without twists and re-tighten in a cross pattern.

**Can I add my own cable glands?** Only by cutting a new hole — which will affect the sealed volume and the rating — and only with a matching gland. Use the supplied entries first and keep any unused ones sealed with blind plugs.

**Can I use the kit with a different gateway?** The official assembly guides cover RAK7244, RAK7244C and RAK7244P. A different gateway needs matching mounting holes, power input and antenna connector types; the reviewed sources do not confirm compatibility, so check the dimensions and inputs first.

**Why does the RAK7244P kit lack a PoE splitter?** Because the RAK7244P is PoE-native and takes the injector's 48 V directly. Do not order a splitter for it just because the other kits include one.

**Can the PoE injector live inside the enclosure?** Only if the electrical installation and thermal design are approved for mains voltage in that enclosure. The documented assembly keeps the injector outside and brings 48 V PoE in through the gland.

**Is a 48 V injector the same as my PoE switch?** Not necessarily. The supplied injector is rated 48 V / 0.5 A; a PoE switch must supply a compatible standard (802.3af/at), voltage and pinout. Check the gateway's PoE class and the switch port's power budget.

**Do I need an external LoRa antenna?** Yes. The kit includes antenna leads and a GPS antenna, not a LoRa antenna. Order the band-matched antenna separately and connect it to the exposed enclosure connector.

**How often should I inspect the enclosure?** At least twice a year and after any storm or significant temperature swing: check the gasket, glands, drip loops, labels and the interior for condensation.

### Downloads and technical documents

| Resource                          | Link                                                                                        | Purpose                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Outdoor Enclosure Kit overview    | https://docs.rakwireless.com/product-categories/accessories/outdoor-enclosure-kit/overview/ | Official kit contents and assembly guide |
| RAKBox-GW-3 kit image             | https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/outdoor-kit.png       | Kit overview                             |
| RAK7244C mounting plate image     | https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244c/1.png        | Plate and enclosure interior             |
| RAK7244C antenna connection image | https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244c/6.png        | Internal RF and network connections      |
| RAK7244 assembly images           | https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244/1.png         | D4 variant reference                     |
| RAK7244P assembly images          | https://images.docs.rakwireless.com/accessories/outdoor-enclosure-kit/rak7244p/1.png        | PoE-native variant reference             |
| RAK7244 gateway documentation     | https://docs.rakwireless.com/product-categories/wisgate/rak7244/overview/                   | Gateway context                          |

### References and validation

This review used the official RAKwireless Outdoor Enclosure Kit overview and variant-specific assembly pages, plus the workbook's IoT-Shop SKU and price. No enclosure, injector, splitter or gateway was assembled or tested. The official pages do not publish enclosure dimensions, weight, material, operating temperature or an ingress-protection rating; those values are marked unavailable rather than inferred.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915008 antenna guide](rak-rak915008-fiberglass-antenna-3-dbi.md) · [RAK915282 band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK925049 5.8 dBi antenna](rak-rak925049-lorawan-antenna-5-8-dbi.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md)
