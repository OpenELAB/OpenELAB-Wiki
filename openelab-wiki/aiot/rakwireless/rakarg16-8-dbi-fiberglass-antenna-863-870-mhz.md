---
description: >-
  RAKARG16 8 dBi fiberglass antenna engineering guide for 863–870 MHz LoRaWAN
  gateways: official RF specifications, VSWR and gain data, N-type connector
  conflicts, mast mounting, cable loss, EIRP calcul
keywords:
  - RAKARG16
  - 8 dBi fiberglass antenna
  - 863-870 MHz antenna
  - LoRaWAN antenna 8 dBi
  - RAK 8 dBi antenna
  - N-type male antenna
  - RAKARG16 datasheet
  - 858-878 MHz antenna
  - RP-SMA N-type antenna
  - fiberglass LoRa antenna
  - LoRaWAN gateway antenna
  - antenna mast mounting
  - antenna VSWR
  - LoRa antenna gain
  - EIRP antenna calculation
  - outdoor LoRa antenna installation
---

# RAKARG16 8 dBi Fiberglass Antenna: 863–870 MHz Specs, Mounting and Deployment

{% hint style="info" %}
**Exact model and procurement conflict:** The manufacturer documentation identifies the **863–870 MHz 8 dBi Fiberglass Antenna** as **RAKARG16**, with an **N-type male** connector and an operating range of **863–870 MHz**. Retailer row 4 instead describes an **8 dBi 858–878 MHz** antenna with **N-type to RP-SMA** termination. Treat RP-SMA as an adapter or pigtail option that must be confirmed in the box, not as the native connector. Also verify the delivered frequency before ordering: the official datasheet publishes 858, 868 and 878 MHz measurements, but its warranted product range remains 863–870 MHz.
{% endhint %}

### What the RAKARG16 is — and what it is not

The RAKARG16 is a passive, vertically polarised 8 dBi fiberglass omnidirectional antenna for the European 863–870 MHz LPWAN band. It contains no radio, amplifier, GPS receiver, battery or configuration interface. It changes the radiation pattern and moves the radiating element above local clutter; it does not improve a weak gateway processor, add channels or replace a band-pass filter.

The antenna is physically long—nominally **Ø25 × 1300 mm**—so its main engineering issue is mechanical as well as electrical. RAKwireless explicitly prohibits mounting an 8 dBi fiberglass antenna directly to a gateway's N connector, even through a directly attached lightning arrestor. Wind movement can lever the connector, damage the gateway seal and compromise IP67 protection. The correct installation uses an independent pole and bracket, with a flexible coaxial jumper to the gateway.

![RAKARG16 863–870 MHz 8 dBi fiberglass antenna](https://images.docs.rakwireless.com/accessories/905000-905001/antenna_view.png)

_RAKARG16 863–870 MHz 8 dBi Fiberglass Antenna. The white radome, base connector and slim collinear form factor are shown. Source: RAKwireless RAKARG16 datasheet._

| Requirement      | RAKARG16 answer                               | Procurement consequence                                             |
| ---------------- | --------------------------------------------- | ------------------------------------------------------------------- |
| Product class    | Passive LoRaWAN gateway or node antenna       | No power cable, firmware, serial number or cloud identity           |
| Nominal band     | 863–870 MHz                                   | Suitable for EU868 and compatible 863–870 MHz planning              |
| Peak gain        | 8.0 dBi ±1 dBi                                | Higher than the short 3 dBi model, with a narrower vertical pattern |
| Native connector | N-type male                                   | Confirm whether the retailer supplies an N-to-RP-SMA adapter        |
| Mounting         | Independent pole or mast per official warning | Do not hang the antenna from the gateway connector                  |
| Environment      | −30 to +65 °C, 5–95% humidity                 | Outdoor radome; connector sealing still requires field work         |
| Mechanical size  | Ø25 × 1300 mm                                 | Allow mast height, wind area, transport and service clearance       |

### Band, gain and connector decision table

| Decision                       | Choose this when                                                          | Check before purchase                                                           |
| ------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 863–870 MHz RAKARG16           | Site uses EU868/RU864-compatible 863–870 MHz radios                       | Gateway regional plan, antenna label and end-device band all match              |
| A different RAK antenna family | Site uses US915, AU915, AS923 or CN470                                    | Do not assume a software region change makes an EU antenna broadband            |
| N-type male directly           | Gateway or jumper has an N-type female port                               | Use a proper N-male to N-female coax assembly and weather seal                  |
| N-type to RP-SMA adapter       | Gateway has an RP-SMA female connector                                    | Confirm adapter gender, length and outdoor suitability; avoid a rigid lever arm |
| 3 dBi short antenna            | Nearby nodes dominate, mast is short or wind load is constrained          | Compare vertical coverage, not just the gain number                             |
| 5.8 dBi antenna                | A flatter distant horizon path is more important than high-angle coverage | Check EIRP, tilt, Fresnel clearance and near-mast coverage                      |
| 8 dBi RAKARG16                 | Flat or rolling terrain needs additional link margin and a clean horizon  | Verify local EIRP limit and cable loss; high gain compresses vertical coverage  |

### Official specifications and measured reference values

| Parameter             | RAKwireless published value      | What it means in practice                                                 |
| --------------------- | -------------------------------- | ------------------------------------------------------------------------- |
| Model                 | RAKARG16                         | Use this model name when matching the official datasheet                  |
| Frequency range       | 863–870 MHz                      | Order and configure the gateway for the matching regional band            |
| Peak gain             | 8.0 dBi ±1 dBi                   | Budget the tolerance; do not assume more than the warranted value         |
| VSWR                  | ≤2.0                             | Verify the installed feed line, not only the bare antenna                 |
| Feed impedance        | 50 Ω                             | Most LoRa gateways and standard coax are 50 Ω                             |
| Polarisation          | Vertical                         | Mount the radome upright; horizontal tilt depresses vertical response     |
| Efficiency            | Up to 69% in the published table | Efficiency is not the same as gain; enclosure and cable loss are separate |
| Connector             | N-type male                      | Confirm any retailer-supplied adapter before outdoor assembly             |
| Dimensions            | Ø25.0 × 1300.0 mm                | Plan clamp size and mast loading from the actual radome diameter          |
| Operating temperature | −30 to +65 °C                    | Validate the cable, sealant and mount for the same site range             |
| Humidity              | 5–95%                            | Condensation management and drip loops remain installer responsibilities  |

RAKwireless also publishes measured points across a wider sweep. They are useful for understanding behaviour but do not enlarge the product's stated operating band.

| Frequency | Measured VSWR |    Gain | Efficiency |
| --------- | ------------: | ------: | ---------: |
| 858 MHz   |          1.32 | 7.6 dBi |        69% |
| 863 MHz   |             — | 7.5 dBi |        69% |
| 868 MHz   |          1.19 | 7.4 dBi |        69% |
| 873 MHz   |             — | 7.4 dBi |        68% |
| 878 MHz   |          1.21 | 7.4 dBi |        68% |

![RAKARG16 VSWR plot from 858 to 878 MHz](https://images.docs.rakwireless.com/accessories/905000-905001/vswr.png)

_RAKARG16 VSWR reference plot. The low points at 858, 868 and 878 MHz do not change the official 863–870 MHz product range. Source: RAKwireless RAKARG16 datasheet._

![RAKARG16 868 MHz radiation pattern](https://images.docs.rakwireless.com/accessories/905000-905001/868.png)

_RAKARG16 vertical radiation pattern at 868 MHz. The plot illustrates the compressed elevation pattern that concentrates energy toward the horizon. Source: RAKwireless RAKARG16 datasheet._

### How gain, beamwidth and pattern shape coverage

Gain is not extra energy. An omnidirectional collinear radiates the same total power that the gateway feeds it; the 8 dBi figure describes how much more power reaches a distant point on the horizon compared with an isotropic radiator, and that concentration is bought by compressing the elevation pattern. Understanding this prevents the most common antenna mistake: assuming that a higher-gain omni is simply a better version of the 3 dBi model.

| Concept            | What it means for the RAKARG16                                    | Practical consequence                                                                                                                       |
| ------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| dBi                | Gain relative to an isotropic radiator                            | The datasheet's 8.0 dBi ±1 dBi is stated in dBi                                                                                             |
| dBd                | Gain relative to a half-wave dipole; dBd = dBi − 2.15             | 8 dBi is about 5.85 dBd, useful when comparing with dipole-referenced figures                                                               |
| Vertical beamwidth | Angular width of the main lobe where radiated power falls to half | Not published in the reviewed datasheet; expect a narrow lobe in the order of 15–20° by comparison with other 1.3 m collinears              |
| Horizontal pattern | Nominally omnidirectional                                         | Real installations are slightly directional because of the mast, brackets and nearby metal                                                  |
| Take-off angle     | Elevation angle of peak radiation                                 | Depends on pattern shape and tilt; a slight down-tilt can favour near ground level                                                          |
| Efficiency         | Radiated power divided by accepted power                          | The datasheet lists up to 69%, so a meaningful share of accepted power is lost in the structure and the stated gain already accounts for it |

The electrical length matters. At 868 MHz the free-space wavelength is about `300 ÷ 868 = 0.346 m`, so a 1.3 m radome is roughly `1.3 ÷ 0.346 ≈ 3.8 wavelengths` long. Multi-wavelength collinears produce the narrow elevation lobes that give the extra gain. As a sanity check on coverage, a half-power half-angle of 8° puts the −3 dB contour at about `1000 × tan(8°) ≈ 140 m` radius at 1 km distance, and about 280 m at 2 km. Nodes that sit well above or below that cone—for example a device on the same roof a few metres from the mast—may see less signal than they would with a short 3 dBi antenna. That is the trade-off the gain figure does not print.

The datasheet publishes radiation patterns at 858, 863, 868, 873 and 878 MHz. Study the 868 MHz plot before choosing mast height and tilt: the shape of the main lobe, the depth of the nulls and the back radiation all affect where the coverage actually lands. If the site depends on exact coverage planning, ask RAKwireless or the distributor for numerical pattern data rather than reading a small plot.

### VSWR, return loss and mismatch loss

VSWR describes how well the antenna input matches the 50 Ω feed line. A perfect match is 1.0:1; the datasheet guarantees ≤2.0 across the operating band and publishes better measured values at 858, 868 and 878 MHz. Three related numbers are used in reports:

* Reflection coefficient: `|Γ| = (VSWR − 1) ÷ (VSWR + 1)`.
* Return loss: `RL (dB) = −20 × log10(|Γ|)`.
* Mismatch loss: `ML (dB) = −10 × log10(1 − |Γ|²)`.

|                       VSWR | Reflection coefficient | Return loss | Reflected power | Mismatch loss |
| -------------------------: | ---------------------: | ----------: | --------------: | ------------: |
| 1.19 (measured at 868 MHz) |                  0.087 |     21.2 dB |           0.75% |       0.03 dB |
| 1.32 (measured at 858 MHz) |                  0.138 |     17.2 dB |           1.90% |       0.08 dB |
|                       1.50 |                  0.200 |     14.0 dB |            4.0% |       0.18 dB |
|     2.00 (datasheet limit) |                  0.333 |      9.5 dB |           11.1% |       0.51 dB |
|                       2.50 |                  0.429 |      7.4 dB |           18.4% |       0.88 dB |
|                       3.00 |                  0.500 |      6.0 dB |           25.0% |       1.25 dB |

The practical lesson is that a good antenna with a poor match is still workable: at VSWR 2.0 the mismatch costs only about half a decibel of radiated power, which is far less important than cable loss or antenna height. However, a rising VSWR is an early warning of water ingress, a damaged connector or a crushed coax. Record `|Γ|` or return loss at 863, 868 and 870 MHz during commissioning, and re-measure after storms. If the installed reading is much worse than the datasheet values, find the fault before blaming the radio.

### Coaxial cable and connector loss budget

At 868 MHz, cable loss dominates most short installations. The table below lists typical published attenuations for common 50 Ω cable families at about 900 MHz. It is a planning aid only: always use the attenuation figure from the datasheet of the cable actually supplied.

| Cable family               | Nominal diameter | Typical attenuation near 900 MHz | 5 m run | 10 m run |
| -------------------------- | ---------------- | -------------------------------: | ------: | -------: |
| RG174                      | 2.8 mm           |                        ≈1.1 dB/m | ≈5.5 dB |   ≈11 dB |
| RG58C/U                    | 5.0 mm           |                       ≈0.55 dB/m | ≈2.8 dB |  ≈5.5 dB |
| LMR-200 / H155 class       | 5.0 mm           |                       ≈0.44 dB/m | ≈2.2 dB |  ≈4.4 dB |
| RG213                      | 10.3 mm          |                       ≈0.23 dB/m | ≈1.2 dB |  ≈2.3 dB |
| LMR-400 class              | 10.3 mm          |                       ≈0.22 dB/m | ≈1.1 dB |  ≈2.2 dB |
| 1/2-inch foam Heliax class | 12.7 mm          |                       ≈0.12 dB/m | ≈0.6 dB |  ≈1.2 dB |

Add roughly 0.1–0.3 dB for each mated connector pair and 0.1–0.5 dB for each adapter. A 10 m LMR-400 run with four connector pairs therefore costs about `10 × 0.22 + 4 × 0.15 ≈ 2.8 dB`, while a 5 m RG174 jumper costs about `5 × 1.1 + 0.3 ≈ 5.8 dB`—more than the difference between a 3 dBi and an 8 dBi antenna. Choose the shortest practical thin jumper at the gateway, the largest practical cable for the long run, and avoid daisy-chaining adapters.

Worked comparison: suppose the gateway radio is set to 14 dBm. With the 10 m LMR-400 run (2.8 dB total loss) the radiated EIRP is `14 + 8 − 2.8 = 19.2 dBm`. With the 5 m RG174 jumper (5.8 dB loss) it falls to `14 + 8 − 5.8 = 16.2 dBm`, a 3 dB loss that halves the radiated power. The fix is almost always cable, not transmitter power.

### Regulatory EIRP planning for the 863–870 MHz band

Most European administrations implement the 863–870 MHz SRD band through ETSI EN 300 220 and split it into sub-bands with different power limits. The LoRaWAN EU868 plan commonly associates the default uplink channels with the 25 mW (14 dBm) ERP sub-band and RX2 (869.525 MHz) with the 500 mW (27 dBm) ERP sub-band. These limits are in **ERP**; convert with `EIRP (dBm) = ERP (dBm) + 2.15`.

| ERP limit           | Equivalent EIRP | With 8 dBi gain and 1.5 dB loss, max conducted power |
| ------------------- | --------------: | ---------------------------------------------------: |
| 25 mW = 14 dBm ERP  |       16.15 dBm |                                             ≈9.7 dBm |
| 100 mW = 20 dBm ERP |       22.15 dBm |                                            ≈15.7 dBm |
| 500 mW = 27 dBm ERP |       29.15 dBm |                                            ≈22.7 dBm |

The arithmetic is the crux of an 8 dBi installation: a gateway left at its typical 14 dBm conducted output would radiate about `14 + 8 − 1.5 = 20.5 dBm EIRP`, which is roughly 68 mW ERP—well above the 25 mW limit if the channel sits in the low-power sub-band. Reduce conducted power accordingly, change the antenna, or accept that the duty-cycle or listen-before-talk limits may allow a higher figure only if the national plan says so. Always confirm the applicable sub-bands, duty-cycle or LBT rules and the antenna gain ceiling with the national regulator before commissioning. Because the formula uses the _actual_ installed gain, the ±1 dBi tolerance and the cable loss matter: calculate with the worst-case gain and the measured cable loss.

### Package contents and what must be added

Official documentation states that an installation kit is included and gives the antenna's dimensions, but the reviewed online page does not publish a complete packing list. Before assuming a turnkey installation, confirm these items with the seller:

* One RAKARG16 863–870 MHz fiberglass antenna with the stated N-type male connector.
* A clamp sized for a 25 mm radome and the chosen mast diameter.
* Adequate mast or wall support designed for a 1.3 m antenna and local wind load.
* A 50 Ω coaxial jumper long enough to create a drip loop and service loop.
* Weatherproofing tape, self-amalgamating tape or a compatible sealing kit.
* Any N-to-RP-SMA adapter promised in the retailer description, plus its gender and ingress rating.
* Lightning protection, grounding hardware and site electrical bonding where required by local code.
* A band-pass filter only if the site has a measured interference problem; it is not part of the antenna.

### Installation sequence

#### Step 1 — Inspect and label before mounting

Photograph the box label, model marking, connector and any adapter. Check the centre pin, threads, radome and clamp. Confirm that the delivered band is 863–870 MHz and that the termination matches the gateway or jumper. A connector that has been cross-threaded or dropped on concrete should be rejected before installation.

#### Step 2 — Survey the site and choose height

Stand at the proposed mast location and identify nearby metal walls, roof edges, lift shafts, cooling towers, trees and high-power antennas. Record a GPS position, height above ground, height above roof, dominant node directions and the distance to the furthest important device. Keep the radome clear of large metallic objects by at least several wavelengths; 2 m is a practical starting clearance, then verify by measurement.

#### Step 3 — Build an independent mounting structure

Fix a rigid pole or bracket to the structure, keeping the RAKARG16 vertical. Use the manufacturer's clamp at the specified diameter and add a secondary restraint if vibration is expected. Route coax down the mast with a service loop, drip loop and cable glands. The gateway connector must carry cable weight only—not antenna wind load.

#### Step 4 — Prepare the RF path

Keep the jumper as short as practical and use low-loss 50 Ω cable. Budget its insertion loss at 868 MHz. A common planning assumption is 0.1–0.3 dB/m for larger coax and more for thin RG316; measure or use the cable datasheet rather than guessing. Connect the antenna to the mast-side jumper first, torque gently by hand and seal the joint before attaching the gateway end.

#### Step 5 — Weatherproof every external joint

Clean and degrease the connector, wrap self-amalgamating or butyl tape with overlap, then cover with UV-resistant PVC tape. Form a drip loop so water runs away from both connectors. Do not trap water inside a rigid adapter. If the retailer supplies an indoor-only adapter, move it inside the protected enclosure or replace it.

#### Step 6 — Bond, ground and route safely

Follow local electrical codes and site rules. Bond the mast and coax entry to the site's protective earth using an approved grounding kit. Do not disconnect protective earth to troubleshoot RF. Keep the antenna away from power lines and maintain safe working clearance during installation.

#### Step 7 — Power up and establish a baseline

Before attaching the final gateway, measure VSWR or return loss at the coax end if test equipment is available. Connect the gateway, enable only the regional channels assigned by the network plan and record RSSI, SNR, uplink success rate and downlink behaviour at several fixed test points. Keep a commissioning record with antenna height, bearing, cable length, connector stack and measured values.

![RAKARG16 mechanical dimensions](https://images.docs.rakwireless.com/accessories/905000-905001/8dbi_dimensions.png)

_RAKARG16 dimension drawing showing the long radome and connector end. Confirm clamp diameter and mast-loading assumptions from this drawing. Source: RAKwireless RAKARG16 datasheet._

### Deployment scenarios

#### Urban rooftop gateway

An 8 dBi antenna can lift the effective radiator above parapets and roof equipment. Use a short low-loss jumper and a solid mast. Check that high-angle coverage near the roof remains adequate; if most devices are below and close, a 3 dBi model may give a more useful pattern. Photograph the skyline from the proposed height before committing to the position.

#### Rural or agricultural site

The 8 dBi pattern is appropriate for long, flat paths where the horizon is clear. Increase height only where the Fresnel zone demands it, because extra mast height also increases wind loading and coaxial loss. If the furthest node is 5–10 km away, calculate the path budget with the real spreading factor and gateway sensitivity before ordering.

#### Industrial hall or campus

Steel structures create multipath and blockage. Mount the radome above the roofline rather than beside machinery. If LTE or a nearby cellular site causes receiver desensitisation, the antenna's gain will amplify both wanted and unwanted energy; pair it with a correctly selected band-pass filter only after measuring the interference.

#### Multi-gateway or hotspot deployment

Keep antenna spacing adequate to reduce correlation and avoid placing one radome inside another's near field. Coordinate channel plans across gateways. Do not attach long fiberglass antennas to gateway ports that are not mechanically supported for the wind load.

### Link-budget arithmetic

Use a consistent EIRP calculation:

`EIRP (dBm) = radio conducted power (dBm) + antenna gain (dBi) − cable and connector loss (dB)`.

At the gateway, suppose the radio delivers 27 dBm, the RAKARG16 is 8 dBi, and a 2 m jumper plus connectors loses 1.5 dB. The radiated EIRP is `27 + 8 − 1.5 = 33.5 dBm`. If a regional plan permits 30 dBm EIRP, the installer must reduce conducted power to 23.5 dBm or accept the result only if the plan explicitly allows it and the channel settings enforce the limit. Never assume that a regional "max power" setting automatically compensates for a higher-gain antenna.

For an example uplink, take a 14 dBm node with 2 dBi antenna gain and 0.5 dB loss, a gateway receiver sensitivity of −137 dBm at the tested spreading factor, and the gateway antenna/cable path above. The allowed path loss is approximately `14 + 2 − 0.5 + 8 − 1.5 + 137 = 159 dB`. Free-space loss at 1 km is about 91.7 dB at 868 MHz, leaving roughly 67 dB of theoretical margin before buildings, foliage, terrain and fade. At 5 km, free-space loss is about 105.7 dB and the margin falls to roughly 53 dB. Those figures are planning arithmetic, not a guarantee: walls, wet foliage, ground reflection and antenna tilt consume margin quickly.

### Wind load, mast loading and mechanical design

A 1.3 m radome is a sail. The drag force is approximately `F = 0.5 × ρ × Cd × A × v²`, where ρ is air density (about 1.225 kg/m³ at sea level), Cd is the drag coefficient (about 1.2 for a slender cylinder), A is the projected area (`0.025 m × 1.3 m = 0.0325 m²`) and v is wind speed.

|        Wind speed | Dynamic pressure | Drag force | Bending moment at the clamp (centre of pressure ≈0.65 m above clamp) |
| ----------------: | ---------------: | ---------: | -------------------------------------------------------------------: |
|  20 m/s (72 km/h) |           245 Pa |     ≈9.6 N |                                                             ≈6.2 N·m |
| 30 m/s (108 km/h) |           551 Pa |    ≈21.5 N |                                                              ≈14 N·m |
| 40 m/s (144 km/h) |           980 Pa |    ≈38.2 N |                                                              ≈25 N·m |
| 50 m/s (180 km/h) |          1531 Pa |    ≈59.7 N |                                                              ≈39 N·m |

Apply a safety factor for gusting and ageing—commonly 1.5 or more—and check the mast, clamp and building fixing against the resulting moment. That is why the official warning against mounting the radome on a gateway connector matters: an N connector is not a structural element and cannot react a 14–25 N·m bending moment. The reviewed datasheet does not publish the clamp diameter range; confirm it matches the actual mast before ordering, and use stainless fasteners in coastal or industrial atmospheres. Keep the radome base above the highest point of the mast fitting so that water runs away from the connector, and leave enough service loop to lower the antenna without disconnecting the radio.

### Grounding, lightning and surge protection

The RAKARG16 is a passive element with no ground connection of its own; the coaxial shield and the mast are the only paths to earth. A defensible installation separates three functions:

1. **Equipotential bonding.** Bond the mast, bracket and any metal enclosure to the building's earthing system with a conductor sized to local code (lightning conductors are frequently 10 AWG / 6 mm² or larger). Bond the coax shield at the point of entry through a grounding block or the arrestor body.
2. **Coaxial surge protection.** Fit a 50 Ω coax surge arrestor at the building entry, rated for the 868 MHz band with low insertion loss (typically <0.2 dB). Keep the lead from mast base to building entry as short and direct as practical, and bond the arrestor's earth terminal with a short, straight conductor.
3. **Air termination.** If the antenna is the highest object on the roof, it is also the likely strike point. Provide a nearby air terminal whose protected zone covers the radome, or accept the risk with a documented assessment. Do not rely on the gateway to dissipate a strike.

Check the installation against local electrical code and, where required, a qualified lightning-protection designer. A surge arrestor adds a small insertion loss; include it in the link budget just like any other component. Inspect the earth bond and arrestor after any nearby lightning activity or storm damage.

### Site survey checklist

| Item                      | What to record                                                          | Why it matters                                       |
| ------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------- |
| Coordinates and elevation | GPS latitude/longitude, ground and antenna height above ground and roof | Reproducible baseline for coverage comparisons       |
| Nearby obstructions       | Buildings, trees, tanks, roof edges, lift shafts, solar arrays          | Determines Fresnel clearance and take-off angle      |
| Metal work                | Distance to large metallic objects and antennas                         | Shadows and pattern distortion                       |
| Interference              | Nearby LTE/cellular sites, industrial transmitters, other LoRa gateways | Noise floor and possible need for a band-pass filter |
| Channel plan              | Enabled channels, spreading factors, radio power                        | EIRP compliance and co-channel coordination          |
| Cable route               | Path, length, bends, entry point, drip loop                             | Loss budget and mechanical protection                |
| Power                     | Mains/PoE availability, protection, earthing point                      | Safe and compliant installation                      |
| Access                    | Ladder, roof hatch, permits, site-owner consent                         | Maintenance and legal access                         |
| Mount                     | Mast type, clamp diameter, wind exposure                                | Structural adequacy for a 1.3 m radome               |
| Baseline readings         | VSWR/return loss, RSSI/SNR from fixed test nodes                        | Acceptance and fault localisation                    |

### Commissioning record and hand-over

Keep a short signed record with the installation. It is the difference between "the antenna works" and an auditable engineering deliverable.

| Field          | Example entry                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------- |
| Site and date  | Building name, coordinates, commissioning date                                                |
| Hardware       | Gateway model and serial, antenna model and serial, cable type and length, arrestor model     |
| RF readings    | VSWR or return loss at 863, 868 and 870 MHz; noise floor if measured                          |
| Radio settings | Channels, spreading factors, conducted power, computed EIRP                                   |
| Mechanical     | Mast height, clamp torque, tilt, cable tie positions, sealant used                            |
| Tests          | Uplink RSSI/SNR at fixed test points, downlink acknowledgements, 24 h packet-loss observation |
| Sign-off       | Installer name, reviewer, photographs attached, next inspection date                          |

### Acceptance testing and performance baseline

| Test                   | Method                                                                     | Pass criterion                                                      |
| ---------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Mechanical             | Hand-check mast, clamp, radome, coax strain relief and drip loop           | No movement or connector loading; radome vertical                   |
| Connector              | Visual inspection and torque check                                         | Correct gender, clean threads, centre pin intact, sealed            |
| RF continuity          | Measure VSWR or return loss at 863, 868 and 870 MHz                        | Reasonable match across the operating band; compare with datasheet  |
| Regional configuration | Read gateway channel plan and radio settings                               | Only permitted channels enabled; power and EIRP within local limits |
| Uplink                 | Send repeated packets from fixed test nodes                                | Stable RSSI/SNR and no unexplained packet loss                      |
| Downlink               | Trigger confirmed downlinks at several distances                           | Successful acknowledgements at expected spreading factors           |
| Interference           | Compare noise floor or packet success with and without nearby transmitters | No severe desensitisation or unexplained retries                    |

Record serial/model labels, survey photographs, cable type and length, VSWR readings, radio power, enabled channels and test-node coordinates. If a later fault occurs, this baseline separates radio configuration from mechanical or environmental damage.

### Maintenance and inspection

Inspect the radome and mount after storms, lightning activity or significant temperature swings. Check for cracks, water ingress, ultraviolet chalking, loose clamps, corroded hardware, stretched coax and degraded tape. Clean the radome with water and a mild non-abrasive cleaner; do not use solvents that attack fiberglass or printed markings. Re-measure VSWR if range or packet success changes. Keep spare weatherproofing tape and a spare jumper at the site so a small connector defect does not become a mast-climbing emergency.

### Troubleshooting

| Symptom                             | Likely cause                                                  | Check and remedy                                                              |
| ----------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| No packets at any distance          | Wrong regional band, disconnected RF path or disabled gateway | Verify 863–870 MHz hardware, all connectors, channel plan and gateway logs    |
| Very short range after antenna swap | Adapter gender or centre-pin problem                          | Inspect N-to-RP-SMA adapter, continuity and VSWR; replace damaged adapter     |
| Good VSWR but poor coverage         | Low height, obstruction, tilt or wrong antenna pattern        | Survey Fresnel clearance; adjust height/tilt; compare with 3 dBi model        |
| Intermittent packets in wind        | Radome motion, loose clamp or connector stress                | Tighten mount correctly; ensure antenna is not supported by gateway connector |
| Packet loss during rain             | Water in coax or connector                                    | Inspect drip loop, tape and gland; dry and reseal; replace corroded connector |
| High noise or many retries          | Nearby LTE/industrial transmitter or co-channel traffic       | Measure noise floor; select band-pass filter; coordinate channels             |
| EIRP audit failure                  | High antenna gain combined with unchanged radio power         | Reduce conducted power or select compliant antenna; recalculate EIRP          |
| Rust or corrosion at mast           | Uncoated fasteners and coastal exposure                       | Use stainless hardware rated for the environment; inspect and replace         |

### Frequently asked questions

**Is the RAKARG16 the same as an 858–878 MHz antenna?** The official document titles the product 863–870 MHz and publishes measurements at 858 and 878 MHz for reference. The retailer's wider range should be treated as a claim to confirm in writing, especially for certification and warranty.

**Does it come with an RP-SMA connector?** The manufacturer specifies N-type male. An RP-SMA connection requires an adapter or a different cable termination; confirm gender and outdoor sealing with the seller.

**Can I screw it directly to the gateway?** No. RAKwireless explicitly warns against direct mounting because the long radome creates excessive connector stress. Use an independent mast and a coax jumper.

**Does higher gain always mean longer range?** Not in every direction. Gain compresses the vertical pattern, so nearby high-angle or low-angle nodes may receive less signal than with a shorter 3 dBi antenna. The site geometry determines the best choice.

**Do I need a band-pass filter?** Only when measurements show out-of-band or co-channel interference. A filter adds insertion loss and should be selected for the actual interfering band.

**Can I use it for US915 or AS923?** No. Order an antenna designed for the destination band and match it to the gateway's certified regional configuration.

**What is the difference between dBi and dBd?** dBi references an isotropic radiator and dBd references a half-wave dipole. `dBd = dBi − 2.15`, so the 8 dBi RAKARG16 is about 5.85 dBd. Only compare figures stated in the same reference.

**How much range do I lose if the cable is poor?** Every 6 dB of extra loss halves the achievable distance in free space. A 5 m RG174 jumper can add roughly 5 dB compared with a 1 m thin jumper, which is nearly a factor of two in range.

**Should the antenna be tilted?** A slight down-tilt can favour ground-level nodes under a high mast, but tilt also reduces horizon gain. Measure before changing the mounting; a vertical radome is the documented default.

**Can I mount two RAKARG16 antennas on one mast?** Yes, but keep them apart vertically (at least one wavelength, and more in practice) and co-ordinate channel plans. Two omnidirectional antennas close together couple and distort each other's patterns.

**How do I confirm I received the 863–870 MHz version?** Check the label and the datasheet model name against the invoice, and confirm the connector is N-type male. Measure VSWR at 868 MHz if you have the equipment: a part intended for another band will normally show a poor match there.

**Does the radome need its own earth?** The radome is non-conductive; the mast and coax shield are what carry bonding and lightning current. Bond those, not the fiberglass.

**Can I shorten the supplied coaxial cable?** If a cable is terminated at the factory, cutting it destroys the connector and the match. Order the correct length or use a proper crimp tool and re-test VSWR.

**What maintenance interval is realistic?** Inspect after every storm and at least twice a year. Re-measure VSWR and the RSSI/SNR baseline annually, and replace weatherproofing tape when it is cracking or lifting.

### Downloads and technical documents

| Resource                  | Link                                                                               | Purpose                                                        |
| ------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| RAKARG16 product overview | https://docs.rakwireless.com/product-categories/accessories/rakarg16/overview/     | Official mounting warning and feature list                     |
| RAKARG16 datasheet        | https://docs.rakwireless.com/product-categories/accessories/rakarg16/datasheet/    | Electrical, VSWR, gain, efficiency, pattern and dimension data |
| Antenna image             | https://images.docs.rakwireless.com/accessories/905000-905001/antenna\_view.png    | Product appearance                                             |
| VSWR graph                | https://images.docs.rakwireless.com/accessories/905000-905001/vswr.png             | Reference impedance match                                      |
| 868 MHz pattern           | https://images.docs.rakwireless.com/accessories/905000-905001/868.png              | Elevation-pattern reference                                    |
| Dimension drawing         | https://images.docs.rakwireless.com/accessories/905000-905001/8dbi\_dimensions.png | Mast and clamp planning                                        |

### References and validation

This review used the official RAKwireless RAKARG16 overview and datasheet pages, the product images and plots published with those pages, and the retailer row supplied in the workbook. No RAKARG16 hardware was installed or tested. The official sources do not publish a complete packing list or a definitive retailer adapter specification. The range, connector and adapter conflict is therefore stated explicitly rather than resolved by assumption.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK 3 dBi Fiberglass Antenna 860–930 MHz](rak-3-dbi-fiberglass-antenna-860-930-mhz-n-male.md) · [RAK915008 Fiberglass Antenna 3 dBi](rak-rak915008-fiberglass-antenna-3-dbi.md) · [RAK925049 LoRaWAN Antenna 5.8 dBi](rak-rak925049-lorawan-antenna-5-8-dbi.md) · [RAK915282 Outdoor Cavity Band-Pass Filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK Magnetic Mount for Antennas](rak-magnetic-mount-for-antennas.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md)
