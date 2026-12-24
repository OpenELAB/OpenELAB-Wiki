---
keywords:
  - RAK915008 antenna
  - RAK 915008
  - 3 dBi fiberglass antenna
  - RAK915008 ordering guide
  - 860-930 MHz antenna
  - 470-510 MHz LoRa antenna
  - EU433 antenna
  - RAKARG12 antenna
  - N-Type male LoRa antenna
  - N-Type to RP-SMA antenna
  - N-Type to MHF antenna
  - RAK antenna deployment
  - fiberglass antenna installation
  - LoRaWAN antenna selection
  - outdoor LoRa antenna
  - RAK915008 package contents
description: >-
  RAK915008 Fiberglass Antenna 3 dBi ordering and deployment guide: 860–930,
  470–510 and EU433 MHz variants, N-Type male, RP-SMA and MHF options, package
  contents, regional selection, mast mounting, con
---

# RAK915008 Fiberglass Antenna 3 dBi: 860–930 MHz Ordering, RAKARG12 Specs and Deployment

{% hint style="info" %}
**Exact model and SKU:** RAKwireless sells this hardware family under store SKU **915008** as the **3 dBi Fiberglass Antenna**, with 860–930 MHz, 470–510 MHz and EU433 MHz band variants and three connector choices: N-Type male, N-Type to RP-SMA, or N-Type to MHF. The technical document matching the 860–930 MHz radiator is **RAKARG12**. No official RAK915008 datasheet, manual or SKU-to-model table was located, so RAKARG12 is used as the closest documented hardware reference rather than a guarantee for every boxed variant.

The 915008 listing claims VSWR ≤1.8, IP67 and Ø28 mm, while RAKARG12 specifies VSWR ≤2.5 and Ø25 × 360 ±10 mm and does not state an IP rating. The family store notice says the included RP-SMA-to-N converter is **for indoor use only**. Request written confirmation of the exact band, connector, ingress rating and included accessories before outdoor procurement.
{% endhint %}

### What the RAK915008 is — and what it is not

The RAK915008 is a passive 3 dBi fiberglass antenna for sub-GHz LPWAN installations. In the 860–930 MHz form it is a vertically polarised, omnidirectional dipole sealed in a slim fiberglass tube, with an RF connector at the base. It is installed on a gateway, concentrator or node to shape coverage and move the radiating element away from metal equipment and enclosure losses. It contains no radio, battery, indicator, processor or configuration interface.

RAKwireless positions the 3 dBi member as a short-range and nearby-coverage alternative to the 5.8 dBi and 8 dBi fiberglass antennas. The lower gain produces a broader vertical pattern and a shorter radome, which suits urban gateways, rooftop sites where nearby nodes matter, and installations limited by wind area or mast height. It is not automatically the best antenna for a long rural horizon link; that decision depends on range, terrain, node height and the permitted EIRP.

![RAK 3 dBi Fiberglass Antenna, second product image](https://store.rakwireless.com/cdn/shop/files/3dBi-Fiberglass-Antenna-02_2_1200x1200.png?v=1789636972)

_RAK 3 dBi Fiberglass Antenna store view showing the sealed fiberglass radome and base connector. Source: RAKwireless 915008 product listing._

![RAK 3 dBi Fiberglass Antenna, connector and packaging detail](https://store.rakwireless.com/cdn/shop/files/3dBi-Fiberglass-Antenna-03_2_1200x1200.png?v=1789636972)

_Store image of the 3 dBi fiberglass antenna and its connection detail. The selected variant determines whether a converter pigtail is included. Source: RAKwireless 915008 product listing._

![Second-generation RAK fiberglass antenna family](https://store.rakwireless.com/cdn/shop/products/1_3150e8c3-4186-4a9a-b85a-20eee5a72e6b_1200x1200.png?v=1619797885)

_RAK second-generation fiberglass antenna family. The 3 dBi variant is the shortest of the 3, 5.8 and 8 dBi models; its listed frequency range is 860–930 MHz. Source: RAKwireless family store listing._

### The most important decision is the band

The store offers three band families under one product page. Only the 860–930 MHz version is covered by the RAKARG12 datasheet reviewed here. Selecting by physical appearance or connector alone is the most common procurement error because all variants look similar.

| Store band option | Regional examples                                                     | Official documentation status                        | Procurement rule                                                      |
| ----------------- | --------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------- |
| 860–930 MHz       | EU868, US915, AU915, AS923, IN865, RU864 and compatible private plans | RAKARG12 overview and datasheet                      | Match the gateway’s full channel plan and the country’s EIRP rules    |
| 470–510 MHz       | China and some private/utility deployments                            | No separate datasheet located for this 915008 option | Request the correct band-specific datasheet from the seller           |
| EU433 MHz         | European 433 MHz installations where permitted                        | No separate datasheet located for this 915008 option | Confirm the exact band, gain, connector and legal use before ordering |

A 470 MHz antenna on an 868 MHz gateway is not a universal antenna with reduced performance; it is the wrong resonant structure. Its impedance match at 868 MHz is not guaranteed and the mismatch can be severe. The same applies to an EU433 unit used at 915 MHz. The product option code on the order, the printed label on the radome and the network plan in the gateway must all agree.

The 860–930 MHz option spans two major regulatory regions but does not eliminate regional compliance work. EU868 channels occupy roughly 863–870 MHz, while US915 and AU915 plans occupy roughly 902–928 MHz. The published RAKARG12 gain table varies from 2.6 dBi at 860 MHz to 2.9 dBi at 915 MHz and back to 2.7 dBi at 930 MHz. The VSWR table is best at 896 MHz and least favourable at the band edges, although all published points remain below 2.5.

### Connector options and the indoor-only pigtail warning

The 915008 listing offers three connector selections for each band. They solve different mechanical problems and are not interchangeable in an outdoor installation.

| Connector option | Best use                                                                         | Practical caveat                                                                     |
| ---------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| N-Type male      | Outdoor gateway or node with an N-Female antenna port or outdoor N-Female jumper | The antenna-side connector is exposed; seal the joint and provide strain relief      |
| N-Type to RP-SMA | Connecting to an RP-SMA device through the supplied converter pigtail            | The family store notice says the included RP-SMA-to-N cable is for indoor use only   |
| N-Type to MHF    | Connecting to a compact board with an MHF receptacle                             | The thin converter is a bench or enclosure solution, not a weatherproof outdoor feed |

The converter caveat is easy to miss because the antenna body is described as outdoor-capable. An outdoor antenna connected through an indoor-only pigtail creates a weak point at the exact place where water collects. For an outdoor deployment, the preferred configuration is the N-Type male antenna, a correctly rated outdoor N-Female jumper, and a sealed connector at the gateway or mast. If the gateway has an RP-SMA port, use a purpose-made outdoor RP-SMA-to-N jumper rather than assuming the included converter is weatherproof.

Confirm the connector gender before ordering. “N-Type male” on the antenna means the antenna has the male interface; it therefore needs an N-Female mating connector. RP-SMA and MHF options include a converter assembly, so the effective device-side connector differs from the antenna’s native N-Type interface. Never force a connector or use an adapter to resolve a gender mismatch without checking torque, sealing and impedance suitability.

### Package contents and what must be added

The 915008 product page and the family page give slightly different levels of detail. The 915008 listing describes an antenna with the chosen connector option and, where applicable, a pigtail interface converter. The family page’s 3 dBi inclusion list is “1× Antenna, 1× Pigtail interface converter,” and its bracket row explicitly says **“No brackets included.”**

| Item                                 | Included?                   | What to verify on arrival                                                              |
| ------------------------------------ | --------------------------- | -------------------------------------------------------------------------------------- |
| 3 dBi fiberglass antenna             | Yes                         | Band label, connector type, radome condition, dimensions                               |
| Pigtail interface converter          | Depends on connector option | Confirm it is present and matches the order; do not assume it is outdoor-rated         |
| Mounting bracket or pole clamp       | No                          | Source a clamp sized for the delivered diameter (25 mm datasheet or 28 mm store claim) |
| Outdoor N-Female jumper              | Usually no                  | Select cable loss and connector gender to match the gateway                            |
| Weatherproofing tape or sealing boot | No                          | Required for any exposed N-Type joint                                                  |
| Grounding and surge protection       | No                          | Site-dependent; follow local electrical rules                                          |
| Power supply                         | No — and not needed         | The antenna is passive                                                                 |

Because the bracket is not included, a project that orders only the antenna cannot complete a mast installation without another part. Add the bracket, weatherproofing and correct jumper to the bill of materials at the same time as the antenna. Confirm the bracket jaw range against the delivered radome diameter; the datasheet says Ø25 mm while the 915008 store page says Ø28 mm.

### RAKARG12 technical summary for the 860–930 MHz variant

The full point-by-point VSWR, gain and radiation-pattern analysis is in the companion RAKARG12 technical guide. The summary below is enough for ordering and deployment decisions.

| Parameter             | RAKARG12 datasheet value              | 915008 store claim                       | Deployment note                                                             |
| --------------------- | ------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------- |
| Frequency             | 860–930 MHz                           | 860–930 MHz                              | Match the gateway plan                                                      |
| Gain                  | 2.6–3.1 dBi                           | 3 dBi nominal / 2.6–3.1 dBi family table | Use the band-specific value in link calculations                            |
| VSWR                  | ≤2.5                                  | ≤1.8                                     | Confirm the revision supplied; both are workable if the assembly is healthy |
| Efficiency            | 60% headline; 56.1–77.5% by frequency | High efficiency                          | Peak tabulated value is 77.5% at 905 MHz                                    |
| Polarisation          | Vertical, linear                      | Vertical                                 | Mount the radome upright                                                    |
| Impedance             | 50 Ω                                  | 50 Ω                                     | Standard LoRaWAN RF impedance                                               |
| Connector             | N-Type male                           | N-Type male plus converter options       | Confirm effective device-side connector                                     |
| Dimensions            | Ø25 × 360 ±10 mm                      | Ø28.0 × 360 mm                           | Measure before clamping                                                     |
| Operating temperature | −20 to +65 °C                         | −20 to +65 °C                            | Check the actual site envelope                                              |
| Storage temperature   | −30 to +75 °C                         | −30 to +75 °C                            | Relevant to transport and warehousing                                       |
| Ingress protection    | Not stated in RAKARG12 table          | IP67                                     | Treat IP67 as seller-reported until confirmed on the supplied unit          |
| Brackets              | Not included                          | No brackets included                     | Add to procurement list                                                     |

The headline “3 dBi” should not be read as a flat 3.0 dBi across the band. The datasheet’s 2.6 dBi at 860 MHz is about 0.4 dB lower, and the gain at 915 MHz is 2.9 dBi. These differences are small compared with cable loss and mounting mistakes, but using the measured table makes a link budget defensible.

### Regional deployment planning

A RAK915008 is selected after the radio plan and site are known. The following checklist prevents a purchase that cannot be commissioned.

1. **Confirm the country and channel plan.** Record the exact LoRaWAN regional parameters and the gateway’s enabled channels.
2. **Confirm the permitted EIRP.** Add radio conducted power, antenna gain and subtract cable loss. Keep the result inside the limit for every channel used.
3. **Confirm the gateway antenna port.** Identify N-Female, RP-SMA or another connector and plan an outdoor-rated jumper of the correct gender.
4. **Confirm the mounting method.** Measure the mast diameter, required clamp size, wind exposure and available vertical clearance for a 360 mm radome.
5. **Confirm the coverage objective.** A 3 dBi antenna favours broad nearby coverage and modest range; a 5.8 dBi or 8 dBi model may suit a long horizon link better.
6. **Confirm cable route and loss.** Measure the proposed cable path. At 900 MHz, long thin cable can cost more than the antenna’s entire gain.
7. **Confirm spares and protection.** Order weatherproofing, a drip loop, cable clips and site-appropriate surge protection with the antenna.

### Installation sequence for a gateway or node

#### Step 1 — Inspect the unit before mounting

Read the band and connector labels, inspect the radome for cracks or contamination, and check that the centre pin is straight. Compare the package against the order option: N-Type male, N-Type to RP-SMA or N-Type to MHF. Confirm whether a converter is present and whether its jacket is suitable for the intended location. Record the label and purchase order in the site documentation.

#### Step 2 — Select a clear, vertical mounting point

Mount the radome upright on a mast or pole with a clear view of the service area. Keep it away from large metal surfaces, enclosures, gutters and parallel wiring. Higher mounting height generally improves coverage more than changing from a 3 dBi to a slightly higher-gain antenna. Avoid locations where standing water or roof runoff reaches the connector.

#### Step 3 — Fit a correctly sized mount

Use a pole clamp or bracket rated for the delivered radome diameter and local wind load. The antenna’s fiberglass tube should be held firmly without deformation. Verify that the mast is vertical; a leaning mast tilts the elevation pattern. Stainless-steel hardware is preferable in coastal or humid sites.

#### Step 4 — Build the RF path

Connect the antenna to an outdoor-rated N-Female jumper or directly to the gateway’s N-Female port. If an RP-SMA or MHF converter is used, keep that converter inside a dry enclosure and protect it from strain. Avoid sharp bends and tight cable ties that crush the dielectric. Secure the cable so the connector, not the cable weight, is not loaded in tension.

#### Step 5 — Seal the exposed joint

Inspect the threads and O-ring surfaces, mate the connectors fully and tighten to the manufacturer’s recommendation. Apply self-amalgamating weatherproofing tape from the cable side across the connector body, or fit a correct sealing boot. Form a drip loop below the joint. Do not trap water inside the tape; start the wrap above the lowest point so water runs off.

#### Step 6 — Bond and protect the site

Bond the mast and metal enclosure to the site earth system. Where the site risk assessment or local code requires lightning protection, fit a coaxial surge arrestor at the building entry and bond it to the same earth reference. Keep the antenna clear of overhead power lines and follow safe working-at-height procedures.

#### Step 7 — Measure and document

If a VSWR meter or vector network analyser is available, record the antenna alone and the complete installed path. Record the antenna band, connector, cable type and length, mounting height, gateway port and date. Capture a short baseline of node RSSI, SNR and uplink delivery before declaring the installation complete.

### Deployment scenarios

#### Urban or suburban gateway

The 3 dBi antenna is well suited to a gateway serving nodes in several directions at short to medium range. Its lower gain produces a fuller near-site pattern than a long collinear antenna. Mount the gateway and antenna above local clutter, keep metal away from the radome, and verify that nodes directly below the site still have adequate signal. If the site is dominated by a few very distant nodes on one horizon, compare a higher-gain antenna before committing.

#### Industrial or private LoRaWAN site

In a plant, farm or campus, the 3 dBi radome can be mounted on a roof or mast away from switchgear and metal tanks. Keep the antenna clear of large moving machinery and maintain a service loop. Because industrial sites often contain broadband noise, use SNR and packet error rate as acceptance metrics, not RSSI alone. A band-pass filter at the gateway may help if strong out-of-band transmitters are present.

#### Development and multi-band testing

An 860–930 MHz 3 dBi antenna is convenient for bench and field development because one unit can support 868 MHz and 915 MHz experiments. It is still a passive antenna: do not exceed the rated input power, and remember that the antenna does not make a 868-only radio transmit on 915 MHz. The regional radio configuration remains authoritative.

#### Hotspot and third-party gateway deployments

RAKwireless’s store text notes compatibility with suitable LoRa hotspots, including RAK Hotspot V2 and MNTD, when the band and connector match. Verify the hotspot’s regional band, antenna port gender and permitted transmit power. An RP-SMA converter can be convenient indoors, but outdoor enclosures need a weatherproof feed and proper grounding.

### EIRP and cable loss: procurement arithmetic

Antenna gain is an advantage on receive but contributes to EIRP on transmit. Use the formula:

`EIRP = conducted radio power + antenna gain − cable and connector loss`.

For example, a gateway configured to 27 dBm with a 2.9 dBi antenna at 915 MHz and 1.5 dB of cable loss produces:

`27 + 2.9 − 1.5 = 28.4 dBm EIRP`.

If the permitted limit is lower, reduce the radio’s conducted power or shorten the cable run; do not rely on the antenna being “only 3 dBi” as an exemption. A node with 14 dBm conducted power, the same 2.9 dBi antenna and 0.5 dB of cable loss produces `16.4 dBm EIRP`.

A 5 m cable with 0.6 dB/m loss at 915 MHz adds 3.0 dB of loss. The same gateway then produces `27 + 2.9 − 3.0 = 26.9 dBm` EIRP. The receive side also loses 3 dB. This is why short, low-loss jumpers and a sensible antenna location are often more valuable than a larger antenna.

### Acceptance testing and performance baseline

The antenna has no firmware, so acceptance testing is observational and electrical.

1. **Mechanical inspection:** radome vertical, clamp secure, no cable strain, drip loop present, connector sealed.
2. **Electrical inspection:** VSWR or return loss recorded at the centre and edges of the band; compare against the applicable ≤2.5 or seller-claimed ≤1.8 limit.
3. **Traffic baseline:** at least 24 hours of uplink count, RSSI, SNR and gateway noise floor from fixed nodes.
4. **Coverage check:** walk-test or use fixed test nodes at near, mid and far distances. Record where packets fail, not just the average RSSI.
5. **Weather check:** inspect after the first rain and after a high-wind event.
6. **As-built record:** photograph the mount, connector, cable route and gateway port; store the files with the band and connector details.

A 3 dBi antenna should not be expected to transform a marginal link. If the previous antenna was already 2 dBi and the cable is sound, the improvement may be only about 1 dB. If the previous installation used a damaged connector or a long thin cable, the apparent improvement may be much larger and should be attributed to the whole repaired path, not solely to gain.

### Maintenance and service life

| Interval             | Task                                                    | Acceptance criterion                          |
| -------------------- | ------------------------------------------------------- | --------------------------------------------- |
| Installation         | Record model, band, connector, VSWR and mount           | Complete as-built record                      |
| Every 6 months       | Inspect radome, clamp, bolts and cable jacket           | No cracks, rotation, corrosion or abrasion    |
| Every 6 months       | Inspect connector seal and drip loop                    | Dry, intact, no UV cracking or water tracking |
| After severe weather | Check alignment, mount security and cable tension       | Antenna vertical and mechanically secure      |
| Annually             | Compare node RSSI/SNR with baseline                     | No unexplained degradation                    |
| During storage       | Keep dry, cap connectors, avoid crushing or UV exposure | Connector clean and undamaged                 |

Replace the antenna if the radome is cracked, water is visible inside, the connector is corroded or the centre pin is damaged. Do not drill, paint with metallic paint, glue or bend the radome.

### Troubleshooting RAK915008 deployments

| Symptom                                                 | Most likely cause                                                | Check                                    | Resolution                                                             |
| ------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------- |
| Antenna arrives with the wrong connector                | Order option or pick-list error                                  | Compare invoice, box label and connector | Stop installation; exchange before applying weatherproofing            |
| No signal improvement                                   | Antenna not in the active RF path or old antenna already similar | Verify gateway port and cable continuity | Reconnect the active port and re-measure                               |
| Poor RSSI at one end of the band                        | Band-edge VSWR/gain and cable loss                               | Measure VSWR and compare frequency       | Shorten cable or accept the available margin; do not exceed legal EIRP |
| VSWR above specification                                | Water, damaged pin, wrong band or faulty jumper                  | Test antenna alone, then with jumper     | Dry and reseal; replace the faulty component                           |
| Moisture inside the radome                              | Cracked radome or pressure/thermal cycling                       | Inspect visually and by weight           | Replace the antenna; improve mounting protection                       |
| Connector loosens in wind                               | Missing strain relief or poor torque                             | Inspect cable support                    | Add P-clips, service loop and correct torque                           |
| Nearby nodes are weak but distant nodes are strong      | High-gain pattern or wrong model shipped                         | Confirm the actual variant and gain      | Use the 3 dBi variant or raise the antenna                             |
| Range is short despite a good VSWR                      | Obstruction, low height, cable loss or interference              | Compare noise floor and site view        | Raise the antenna, shorten cable or move away from metal               |
| RP-SMA connection works indoors but fails outdoors      | Indoor-only converter exposed to weather                         | Inspect converter and connector          | Replace with an outdoor-rated jumper                                   |
| Gateway reports a different band from the antenna label | Configuration or order mismatch                                  | Compare label with gateway channel plan  | Fit the correctly tuned antenna                                        |

### Frequently asked questions

**Is RAK915008 the same as RAKARG12?** RAKARG12 is the official model documented for the 860–930 MHz 3 dBi antenna. RAK915008 is the RAKwireless store SKU that offers this and other band/connector options. No official SKU-to-model table was found, so confirm the exact item supplied.

**Does the RAK915008 include brackets?** The family page says no brackets are included for the 3 dBi antenna. Add a correctly sized clamp and any mast hardware to the order.

**Which connector should I choose for an outdoor gateway?** Choose N-Type male and use an outdoor-rated N-Female jumper or direct N-Female gateway port. Treat the N-Type to RP-SMA and N-Type to MHF converters as indoor or enclosure solutions unless the seller explicitly confirms weatherproofing.

**Is the antenna IP67?** The 915008 page claims IP67, but the RAKARG12 datasheet reviewed does not list an ingress rating. Confirm with RAKwireless or the distributor before relying on IP67 in a design specification. Regardless of rating, seal the connector properly.

**Can it be used for both EU868 and US915?** The 860–930 MHz version covers both frequency ranges electrically, but the gateway, radio and legal limits must still be configured for the correct region. It does not convert a radio’s frequency.

**Does it need a ground plane?** RAKwireless’s store Q\&A says no. Nearby large metal objects can still distort the pattern, so mount clear of metal where practical.

**Can I extend the antenna cable?** Use a 50 Ω coaxial jumper of the correct gender and acceptable loss. Every added connector and metre adds attenuation. Do not cut or splice the radome.

**Can I use the 470–510 MHz or 433 MHz variant on 868 MHz?** No. Those are separate tuned variants with no RAKARG12 datasheet located. Obtain the correct band-specific documentation and match the radio plan.

**How much gain does the 3 dBi antenna provide over a 2 dBi whip?** Roughly 0.6–1.1 dB depending on frequency, before cable loss. It is not a dramatic range multiplier. Its main benefits are the sealed fiberglass radome, outdoor mounting and broader coverage shape.

**Can the antenna be painted?** Do not use metallic paint and avoid coatings that could alter the radome. If camouflage or protection is required, consult RAKwireless first.

### Site survey, Fresnel-zone clearance and mounting height

Antenna gain is only one term in a coverage plan. Before choosing a mast height, walk the proposed path or inspect it from a map and note buildings, trees, tanks, silos, embankments and other obstructions. LoRa works well with obstruction and diffraction at short range, but a site that is blocked at the first Fresnel zone will lose margin quickly as distance increases. The first Fresnel zone is the elliptical volume around the straight line between the two antennas that carries most of the RF energy. Keeping at least 60% of its radius clear is a practical planning target for a fixed outdoor link.

For a quick midpoint estimate at 915 MHz, use `r = 17.32 × √(d / (4 × f))`, where `r` is the first Fresnel radius in metres, `d` is path length in kilometres and `f` is frequency in gigahertz. At 915 MHz:

| Path length | First Fresnel radius at midpoint | 60% clearance target | Free-space path loss at 915 MHz |
| ----------: | -------------------------------: | -------------------: | ------------------------------: |
|      0.5 km |                            6.4 m |                3.8 m |                         85.7 dB |
|        1 km |                            9.1 m |                5.4 m |                         91.7 dB |
|        2 km |                           12.8 m |                7.7 m |                         97.7 dB |
|        5 km |                           20.2 m |               12.1 m |                        105.7 dB |
|       10 km |                           28.6 m |               17.2 m |                        111.7 dB |

The table is a planning aid, not a siting guarantee. Ground reflection, rooftops, foliage and terrain change the effective clearance, and the Fresnel zone is widest at the midpoint. If a tree line intrudes into roughly half the first zone, treat the link as obstructed and add margin or raise one end. Raising the gateway antenna by a few metres is often more valuable than increasing antenna gain, because it improves clearance on every path at once. At the gateway end, also keep the radome above roof metal, parapets, air-conditioning units and nearby masts. A 360 mm antenna mounted beside a large steel cabinet can have its pattern distorted even though the VSWR looks acceptable.

When surveying, record the proposed antenna height above ground and above nearby obstructions, the distance to the furthest important node, the direction of the main service area and the location of any strong transmitter. Take photographs from the proposed mount and from a test node. For rooftop sites, check safe access, wind loading, lightning risk and cable route before ordering hardware. A 3 dBi antenna is physically short, but it still needs a rigid mount that will not oscillate in wind.

### Worked uplink and downlink budget

The following example shows how the antenna fits into a complete link calculation. It uses a 14 dBm node, a 2.9 dBi antenna at the node, 0.5 dB of node cable loss, a 2.9 dBi antenna at the gateway, 1.5 dB of gateway cable loss and an illustrative receiver sensitivity of −137 dBm at the slowest data rate. Confirm the sensitivity figure in the actual radio datasheet; it is used here only to show the arithmetic.

`Maximum allowed path loss = 14 + 2.9 − 0.5 + 2.9 − 1.5 − (−137) = 154.8 dB`.

At 1 km, free-space path loss is about 91.7 dB, leaving `154.8 − 91.7 = 63.1 dB` of theoretical margin before obstructions, body loss, foliage, interference and fade. At 5 km, free-space loss is 105.7 dB and the theoretical margin falls to 49.1 dB. Those margins look generous at the slowest spreading factor, but every concrete wall, tree canopy, wet leaf, raised ground feature or competing transmitter consumes part of them. At faster spreading factors the receiver sensitivity is worse and the margin shrinks; test the data rate the application will actually use rather than assuming the most robust one.

For the downlink, the calculation is separate. A gateway transmitting 27 dBm through 2.9 dBi of antenna gain and 1.5 dB of cable loss radiates `27 + 2.9 − 1.5 = 28.4 dBm` EIRP. The node receives through its 2.9 dBi antenna and 0.5 dB cable loss. The path is the same, but the node receiver sensitivity, the gateway's permitted EIRP and any regional duty-cycle limits govern whether the return link closes. A site that works on uplink can still fail on confirmed downlinks if the gateway is transmitting at a lower power, the node is at the edge of its sensitivity or the downlink is scheduled at an unfavourable data rate. Log both directions during commissioning.

### Comparing the 3 dBi antenna with longer fiberglass models

The RAKwireless family page positions the 3 dBi antenna alongside 5.8 dBi and 8 dBi fiberglass models. Higher-gain collinear antennas compress the vertical pattern, sending more energy toward the horizon and less toward the sky and near ground. That can extend range over flat terrain, but it can also create a coverage hole close to the mast and make the link sensitive to tilt. The 3 dBi model has the broadest near-site pattern and the shortest radome, which makes it a sensible default for urban gateways, rooftop sites with nearby nodes, indoor-to-outdoor transitions and masts with limited wind capacity.

| Requirement                                     | 3 dBi choice             | When a higher-gain model deserves consideration           |
| ----------------------------------------------- | ------------------------ | --------------------------------------------------------- |
| Nodes spread in all directions near the gateway | Usually best             | Not required unless far nodes dominate                    |
| Long, flat line-of-sight link to one area       | Workable                 | Higher gain can add link margin if EIRP allows            |
| Rooftop with nearby ground-level devices        | Good                     | Check that the compressed pattern still covers near nodes |
| Short mast or high wind exposure                | Good                     | Larger radome increases wind area and weight              |
| Limited mounting space                          | Good                     | Check height and bracket requirements                     |
| Strict EIRP limit                               | Easier to keep compliant | May require reducing radio power                          |

Do not treat the gain numbers as universal multipliers. The difference between 3 dBi and 5.8 dBi is 2.8 dB in one direction, which can matter at the edge of a link, but it is lost if the higher-gain antenna is mounted lower, tilted, behind an obstruction or connected with a long lossy cable. Calculate the whole path.

### Installation quality gates and handover record

Use four short quality gates so that an installation cannot quietly pass from one stage to the next with a defect.

| Gate                          | Checks                                                                      | Pass condition                                             |
| ----------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Before dispatch               | Band, connector, box label, included converter, bracket and weatherproofing | All match the order and site plan                          |
| Before raising the mast       | Radome, centre pin, connector threads, cable continuity and mount fit       | No damage; clamp fits the measured radome                  |
| After mechanical installation | Vertical alignment, clamp torque, cable support, drip loop and earth bond   | Antenna rigid; connectors carry no cable weight            |
| After power-up                | VSWR or return loss, RSSI, SNR, uplink success and downlink confirmation    | Results meet the baseline and no connector is hot or loose |

The handover record should contain the purchase order and SKU, the label photographed on the antenna, the band and connector, antenna height and orientation, mount type, cable type and length, the measured VSWR or return loss at the band edges and centre, and the date of the test. Add a photograph of the sealed connector, a photograph looking down the cable route and a short table of test-node results. If the gateway is managed by a third party, give them the region, enabled channels, conducted power and antenna gain so that EIRP can be audited later.

### Mistakes that look like an antenna fault

Several common field errors are easy to blame on the antenna. A thin, long jumper can lose more signal than the antenna gains; an RP-SMA-to-N converter left outside can fill with water; a mast clamp tightened onto the radome can distort or crack the tube; and a gateway can be configured for a band that does not match the variant in the box. A missing centre pin or a cross-threaded N connector will produce a high VSWR and very little range. Before replacing the antenna, inspect the whole path, measure the antenna alone if possible and compare the box label with the radio configuration. Only then decide whether the antenna itself is faulty.

### Downloads and technical documents

| Resource                                                                                                                                                                    | Purpose                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [RAKwireless 3 dBi Fiberglass Antenna store page](https://store.rakwireless.com/products/3dbi-fiber-glass-antenna)                                                          | SKU 915008 variants, connector options and store claims  |
| [RAKwireless fiberglass antenna family page](https://store.rakwireless.com/products/fiber-glass-antenna)                                                                    | 3/5.8/8 dBi comparison, inclusions and bracket statement |
| [RAKARG12 product overview](https://docs.rakwireless.com/product-categories/accessories/rakarg12/overview/)                                                                 | Official 860–930 MHz 3 dBi feature summary               |
| [RAKARG12 datasheet](https://docs.rakwireless.com/product-categories/accessories/rakarg12/datasheet/)                                                                       | VSWR, gain, efficiency, patterns and dimensions          |
| [860–930 MHz 3 dBi specification PDF](https://downloads.rakwireless.com/en/Accessories/Antenna/Fiberglass-Antenna/RAK_860-930MHz_3dBi_Fiberglass_Antenna_Specification.pdf) | Downloadable family specification                        |
| [LoRa Alliance developer page](https://lora-alliance.org/lorawan-for-developers)                                                                                            | Regional parameters and LoRaWAN background               |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                                                                                           | Gateways, nodes and accessories                          |
| [RAKwireless forum](https://forum.rakwireless.com/)                                                                                                                         | Community deployment experience                          |
| [RAKwireless support](https://www.rakwireless.com/en-us/contact-us)                                                                                                         | Exact variant, connector and IP-rating confirmation      |

### References and validation

This guide uses the **RAKwireless 915008 3 dBi Fiberglass Antenna store listing**, the **fiberglass antenna family listing (SKU 912001)**, the **RAKARG12 overview and datasheet**, and the linked **860–930 MHz 3 dBi specification PDF**. EIRP and cable-loss examples were calculated locally from the stated assumptions. No RAK915008 unit was purchased, mounted, sealed or field-tested for this review.

The source set is not fully consistent: 915008 states VSWR ≤1.8, IP67 and Ø28 mm, while RAKARG12 states VSWR ≤2.5 and Ø25 × 360 ±10 mm and omits an ingress rating; the family listing says no brackets are included and gives gain as 2.6–3.1 dBi; the RAKARG12 VSWR figure is mislabelled “RAKARG13”; and no official RAK915008 manual or SKU-to-model mapping was found. The 470–510 MHz and EU433 MHz listings have no separate datasheet in the reviewed sources.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
