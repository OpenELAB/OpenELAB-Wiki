---
keywords:
  - RAK925049
  - RAK925049 LoRaWAN antenna
  - RAK925049 5.8 dBi
  - 5.8 dBi fiberglass antenna
  - RAKARG13 antenna
  - RAKARG14 antenna
  - LoRaWAN antenna 868 MHz
  - LoRaWAN antenna 915 MHz
  - fiberglass omnidirectional antenna
  - antenna VSWR return loss
  - N-Type male antenna
  - RP-SMA pigtail LoRa antenna
  - LoRaWAN antenna gain EIRP
  - antenna mast mounting brackets
  - 5.8 dBi dipole antenna
description: >-
  RAK925049 LoRaWAN Antenna 5.8 dBi guide: RAKARG13 and RAKARG14 specifications,
  VSWR and gain tables, N-Type/RP-SMA/MHF ordering options, mounting, cable
  loss, EIRP compliance planning and troubleshoot
---

# RAK925049 LoRaWAN Antenna 5.8 dBi: RAKARG13 and RAKARG14 Specifications, Connector Options, Mounting

{% hint style="info" %}
**Exact model:** OpenELAB catalogues this part as the **RAK925049 LoRaWAN Antenna 5.8 dBi**. The matching RAKwireless product is the second-generation **5.8 dBi Fiberglass Antenna**, sold under store SKU **915037** in several band, colour and connector options, and RAKwireless's official documentation covers two region-specific models: **RAKARG13** (863–870 MHz) and **RAKARG14** (902–930 MHz). RAKwireless does not publish a SKU-to-model table linking "RAK925049" or "915037" to RAKARG13/RAKARG14, so the two datasheets below are used as the official documentation for the matching 5.8 dBi fiberglass antennas and **not** as a verified statement about the exact unit in the box. Read the frequency printed on the label before deploying.

Two source conflicts need attention before ordering. The store's option list offers "N-Type to RP-SMA", "N-Type to MHF" and "N-Type Male", while both the store's own specification table and the RAKARG13/RAKARG14 datasheets say the antenna connector is **N-Type male**; the store notice also still says "the included antenna connector is RP-SMA male" and that the included RP-SMA-to-N cable is **for indoor use only**. Confirm with the seller which connector is fitted to the exact option you order, and do not install the pigtail converter outdoors.
{% endhint %}

### Product overview

The RAK 5.8 dBi Fiberglass Antenna is a second-generation omnidirectional LoRa antenna: a vertically polarised dipole inside a white (or black) fiberglass radome, 800 mm long and about 30 mm in diameter, fitted with an N-Type male connector and supplied with two mounting brackets. RAKwireless describes the family as "a high-performance omnidirectional monopole" for outdoor use. The radome is fibreglass, the feed impedance is 50 Ω, and the antenna is designed to be clamped to a mast or pole and connected to a LoRaWAN gateway or an outdoor node.

![RAK 5.8 dBi Fiberglass Antenna, 800 mm white radome with N-Type male connector at the base](https://store.rakwireless.com/cdn/shop/products/5.8dBiFiberglassantenna_V2_eab63217-f57c-4404-8df7-9f628337c993_1024x1024.png?v=1763460665)

_RAK 5.8 dBi Fiberglass Antenna (store product image): 800 mm fiberglass radome, N-Type male connector at the base, supplied with two mounting brackets. Source: RAKwireless store listing._

![RAKARG13 863–870 MHz 5.8 dBi fiberglass antenna overview drawing](https://images.docs.rakwireless.com/accessories/rakarg13/antenna-overview.png)

_RAKARG13 antenna overview from the official datasheet: a slim fiberglass tube with the RF connector at one end. Source: RAKwireless RAKARG13 datasheet._

| Item         | Documented value                                                             | Why it matters                                                                                       |
| ------------ | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Type         | Omnidirectional vertical dipole (monopole-style fiberglass collinear)        | 360° azimuth coverage; mount upright                                                                 |
| Gain         | 5.8 dBi nominal (datasheet table values 5.4–6.33 dBi depending on frequency) | Higher gain than a 2 dBi whip, but it has to be paid for in elevation pattern and in EIRP compliance |
| Impedance    | 50 Ω                                                                         | Matches LoRaWAN gateways and nodes directly                                                          |
| VSWR         | ≤ 2.0 specified; tabulated 1.11–1.47 at spot frequencies                     | Lower is better; see the return-loss table below                                                     |
| Polarisation | Vertical                                                                     | Both ends of the link should be vertical                                                             |
| Radome       | Fiberglass (white; a black option exists in the store)                       | Outdoor use; UV-stable enclosure                                                                     |
| Connector    | N-Type male per datasheet                                                    | Needs an N-Female jumper or a gateway with an N-Female antenna port                                  |
| Dimensions   | Ø 29.8 mm × 800.0 mm (store: 800 ± 10 mm)                                    | 0.8 m of mast length and wind area                                                                   |
| Mounting     | 2 brackets included                                                          | Clamp to a mast or pole                                                                              |
| Environment  | Outdoor                                                                      | Temperature ranges differ between the two models — see below                                         |
| Box contents | 1 antenna, 1 pigtail interface converter, 2 mounting brackets                | The pigtail type depends on the option ordered                                                       |

The antenna is passive and mechanical: there is no power connection, no firmware, no configuration software, no LED and nothing that appears in a LoRaWAN network server. Everything that can be configured — transmit power, frequency plan, data rate — is configured on the gateway or node radio, not on the antenna.

### Model, band and ordering matrix

RAKwireless sells this antenna family in several regional variants. The store lists the options as a grid of **band × colour × connector**; the two options with official RAKwireless documentation are the 863–870 MHz model (**RAKARG13**) and the 902–930 MHz model (**RAKARG14**). No separate official datasheet was found in this review for the 433 MHz or 470–510 MHz options, even though both are listed for sale.

| Band option in the store                                      | Region it targets                         | Official model documentation        | Notes                                                                  |
| ------------------------------------------------------------- | ----------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------- |
| 863–870 MHz                                                   | EU868, RU864, and other 863–870 MHz plans | **RAKARG13** (overview + datasheet) | The best-documented option                                             |
| 902–928 MHz (the store also lists a 902–930 MHz option label) | US915, AU915, AS923-1/2/3/4, KR920        | **RAKARG14** (overview + datasheet) | The datasheet gives 902–930 MHz; the overview heading says 902–928 MHz |
| 470–510 MHz                                                   | CN470                                     | No dedicated datasheet found        | Confirm the specification with the seller                              |
| 433 MHz                                                       | 433 MHz ISM plans                         | No dedicated datasheet found        | Confirm the specification with the seller                              |

| Colour / connector option | Notes from the store listing                                                                          |
| ------------------------- | ----------------------------------------------------------------------------------------------------- |
| White radome              | The variant documented in the store's specification table                                             |
| Black radome              | Offered for some bands; the black 863–870 MHz option was marked sold out when reviewed                |
| "N-Type Male"             | Antenna fitted with its N-Type male connector; no converter pigtail needed                            |
| "N-Type to RP-SMA"        | Antenna plus a converter pigtail to RP-SMA; the store notice says this pigtail is for indoor use only |
| "N-Type to MHF"           | Antenna plus a converter pigtail to MHF for board-level RF connectors; same indoor-only caveat        |

The band option is the one choice you cannot fix later. A 863–870 MHz antenna on a US915 gateway is not merely inefficient: it is a mismatched load, with high VSWR across the band the gateway is trying to use, and a correspondingly poor link. Check the printed label and the option code on the box against the gateway's regional plan — the same rule that applies to any LoRaWAN antenna.

### Specifications: RAKARG13 (863–870 MHz)

RAKwireless's RAKARG13 datasheet gives the following electrical, mechanical and environmental data. It is the reference document for the 863–870 MHz option.

| Parameter               | Value                                      |
| ----------------------- | ------------------------------------------ |
| Model                   | RAKARG13                                   |
| Frequency range         | 863–870 MHz                                |
| Peak gain               | 5.8 dBi                                    |
| VSWR                    | ≤ 2.0                                      |
| Efficiency              | ≤ 79% (the listed points are 75.61–78.80%) |
| Feed impedance          | 50 Ω                                       |
| Radiation pattern       | Omnidirectional                            |
| Polarisation            | Vertical                                   |
| Cover material (colour) | Fiberglass (white)                         |
| Connector type          | N-Type male                                |
| Dimensions              | Ø 29.8 mm × 800.0 mm                       |
| Operating temperature   | −30 to +65 °C                              |
| Operating humidity      | 5% to 95%                                  |
| Storage temperature     | −30 to +75 °C                              |
| Storage humidity        | 5% to 95%                                  |
| Environment             | Outdoor use                                |

#### RAKARG13 VSWR by frequency

| Frequency | VSWR | Return loss (computed) | Worst-case mismatch loss (computed) |
| --------- | ---- | ---------------------- | ----------------------------------- |
| 860 MHz   | 1.32 | 17.2 dB                | 0.08 dB                             |
| 863 MHz   | 1.22 | 20.1 dB                | 0.04 dB                             |
| 868 MHz   | 1.13 | 24.3 dB                | 0.02 dB                             |
| 870 MHz   | 1.11 | 25.7 dB                | 0.01 dB                             |

![RAKARG13 VSWR graph from the official datasheet](https://images.docs.rakwireless.com/accessories/rakarg13/vswr.png)

_RAKARG13 VSWR graph as published in the datasheet. Tabulated points: 1.32 at 860 MHz falling to 1.11 at 870 MHz, with the best match at 868–870 MHz. Source: RAKwireless RAKARG13 datasheet._

#### RAKARG13 peak gain and efficiency by frequency

| Frequency       | Gain (dBi) | Efficiency (%) |
| --------------- | ---------- | -------------- |
| 864 MHz         | 6.15       | 75.62          |
| 866 MHz         | 6.23       | 75.61          |
| 868 MHz         | 6.31       | 77.73          |
| 870 MHz         | 6.33       | 78.80          |
| Printed average | —          | 76.94          |

![RAKARG13 radiation patterns from the official datasheet](https://images.docs.rakwireless.com/accessories/rakarg13/radiation-patterns.png)

_RAKARG13 radiation patterns as published in the datasheet (the figure captions in the RAKARG13 datasheet are mislabelled "RAKARG14"; the images are served from the RAKARG13 document path). Source: RAKwireless RAKARG13 datasheet._

![RAKARG13 mechanical characteristics drawing](https://images.docs.rakwireless.com/accessories/rakarg13/mechanical-characteristics.png)

_RAKARG13 mechanical drawing (caption likewise mislabelled "RAKARG14" in the source datasheet). Source: RAKwireless RAKARG13 datasheet._

### Specifications: RAKARG14 (902–930 MHz)

RAKwireless's RAKARG14 datasheet is the reference for the 902–930 MHz option. It is the same physical antenna with a different internal radiator.

| Parameter               | Value                                                                               |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Model                   | RAKARG14                                                                            |
| Frequency range         | 902–930 MHz (overview heading: 902–928 MHz)                                         |
| Peak gain               | 5.8 dBi                                                                             |
| VSWR                    | ≤ 2.0                                                                               |
| Efficiency              | ≤ 79% (listed points 74.02–79.42%; printed average 71.73% does not match the table) |
| Feed impedance          | 50 Ω                                                                                |
| Radiation pattern       | Omnidirectional                                                                     |
| Polarisation            | Vertical                                                                            |
| Cover material (colour) | Fiberglass (white)                                                                  |
| Connector type          | N-Type male                                                                         |
| Dimensions              | Ø 29.8 mm × 800.0 mm                                                                |
| Operating temperature   | −20 to +65 °C                                                                       |
| Operating humidity      | 5% to 95%                                                                           |
| Storage temperature     | −30 to +75 °C                                                                       |
| Storage humidity        | 5% to 95%                                                                           |
| Environment             | Outdoor use                                                                         |

#### RAKARG14 VSWR by frequency

| Frequency | VSWR | Return loss (computed) | Worst-case mismatch loss (computed) |
| --------- | ---- | ---------------------- | ----------------------------------- |
| 900 MHz   | 1.32 | 17.2 dB                | 0.08 dB                             |
| 902 MHz   | 1.33 | 17.0 dB                | 0.09 dB                             |
| 930 MHz   | 1.47 | 14.4 dB                | 0.16 dB                             |

![RAKARG14 VSWR graph from the official datasheet](https://images.docs.rakwireless.com/accessories/rakarg14/vswr.png)

_RAKARG14 VSWR graph: 1.32 at 900 MHz, 1.33 at 902 MHz, 1.47 at 930 MHz. Source: RAKwireless RAKARG14 datasheet._

#### RAKARG14 peak gain and efficiency by frequency

| Frequency       | Gain (dBi) | Efficiency (%)                           |
| --------------- | ---------- | ---------------------------------------- |
| 902 MHz         | 5.4        | 74.02                                    |
| 904 MHz         | 5.6        | 76.58                                    |
| 906 MHz         | 5.6        | 76.34                                    |
| 908 MHz         | 5.6        | 74.85                                    |
| 910 MHz         | 5.5        | 74.11                                    |
| 912 MHz         | 5.6        | 74.09                                    |
| 914 MHz         | 5.7        | 76.16                                    |
| 916 MHz         | 6.0        | 78.27                                    |
| 918 MHz         | 6.1        | 79.42                                    |
| 920 MHz         | 6.0        | 79.10                                    |
| 922 MHz         | 5.9        | 77.99                                    |
| 924 MHz         | 5.8        | 76.85                                    |
| 926 MHz         | 5.8        | 76.56                                    |
| 928 MHz         | 5.7        | 77.45                                    |
| 930 MHz         | 5.7        | 78.16                                    |
| Printed average | —          | 71.73 (the listed points average 76.66%) |

![RAKARG14 radiation patterns from the official datasheet](https://images.docs.rakwireless.com/accessories/rakarg14/radiation-patterns.png)

_RAKARG14 radiation patterns. Source: RAKwireless RAKARG14 datasheet._

![RAKARG14 mechanical characteristics drawing](https://images.docs.rakwireless.com/accessories/rakarg14/mechanical-characteristics.png)

_RAKARG14 mechanical characteristics. Source: RAKwireless RAKARG14 datasheet._

### Store specification summary and source conflicts

The store's specification block for the white 863–870 MHz option adds a few numbers that are not in the datasheet, and uses slightly different wording. They are reproduced here so that nothing is lost, with the conflicts flagged.

| Store parameter       | Store value (white 863–870 MHz option) | Datasheet comparison                                                       |
| --------------------- | -------------------------------------- | -------------------------------------------------------------------------- |
| Frequency             | 863–870 MHz                            | Same (RAKARG13)                                                            |
| Gain                  | 5.1 \~ 5.8 dBi                         | Datasheet says peak gain 5.8 dBi; the per-frequency table reaches 6.33 dBi |
| "VSWP"                | 2                                      | Evidently VSWR; the datasheet states ≤ 2.0                                 |
| Beamwidth             | 360 degrees                            | Azimuth omnidirectional; the vertical beamwidth is not published           |
| Impedance             | 50 Ω                                   | Same                                                                       |
| Polarisation          | Vertical                               | Same                                                                       |
| Type                  | Dipole                                 | Datasheet: omnidirectional, vertical                                       |
| Radome body           | Fiberglass                             | Same                                                                       |
| Connector             | N-Type Male                            | Same as datasheet, but the store notice says "RP-SMA male" — see below     |
| Bracket inclusion     | 2 pcs brackets                         | Same                                                                       |
| Dimensions            | 800 ± 10 mm                            | Datasheet: Ø 29.8 mm × 800.0 mm                                            |
| Operating temperature | −40 to +60 °C                          | RAKARG13 says −30 to +65 °C, RAKARG14 says −20 to +65 °C                   |
| Storage temperature   | −30 to +75 °C                          | Same as both datasheets                                                    |

| Conflict                    | Source A                                                                                                 | Source B                                                                | How to treat it                                                                                                                                               |
| --------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Antenna connector           | Store notice: "the included antenna connector is RP-SMA male"; the option list offers "N-Type to RP-SMA" | Store spec table and both datasheets: N-Type male                       | The datasheets and the option names agree on N-Type male; the notice is legacy text from the hotspot-era listing. Confirm with the seller and inspect the box |
| Peak gain                   | Headline: 5.8 dBi                                                                                        | Per-frequency table: 6.15–6.33 dBi (RAKARG13), up to 6.1 dBi (RAKARG14) | Treat 5.8 dBi as the nominal figure; for EIRP compliance use the highest tabulated gain                                                                       |
| RAKARG14 band               | Datasheet and overview features: 902–930 MHz                                                             | Overview heading and store: 902–928 MHz                                 | The wider figure (902–930 MHz) is the one used in the electrical table; the antenna covers all 902–928 MHz plans either way                                   |
| RAKARG14 average efficiency | Printed "Average: 71.73"                                                                                 | The 15 listed efficiency points average about 76.66%                    | Use the per-frequency points; the printed average appears to be an error                                                                                      |
| RAKARG13 figure captions    | RAKARG13 datasheet captions for the pattern and mechanical figures read "RAKARG14 …"                     | The image URLs are on the RAKARG13 path and the document is RAKARG13    | Treat the captions as a copy-paste error                                                                                                                      |
| Operating temperature       | Store: −40 to +60 °C                                                                                     | RAKARG13: −30 to +65 °C; RAKARG14: −20 to +65 °C                        | Use the model datasheet; note the two models differ                                                                                                           |
| Pigtail cable use           | Store notice: included RP-SMA-to-N cable is "for indoor use only"                                        | Docs show the antenna as outdoor-use                                    | Run the pigtail indoors or not at all; use a proper outdoor N-Type jumper for outdoor runs                                                                    |
| Efficiency wording          | Datasheet: "Efficiency ≤ 79%"                                                                            | Listed points are all below 79%                                         | The symbol reads as a ceiling derived from the listed points, not a guaranteed minimum                                                                        |

### What 5.8 dBi means in practice: gain, pattern and polarisation

Antenna gain is not amplification. A passive antenna radiates the power it is given, redistributed in angle: 5.8 dBi means the strongest direction radiates about 3.8 dB more power density than an isotropic radiator (and about 3.65 dB more than a half-wave dipole, since dBd = dBi − 2.15). The gain comes from compressing the radiation pattern into a flatter "doughnut": wide in azimuth, narrow in elevation.

| Concept               | What the 5.8 dBi antenna does                                                             | Consequence for planning                                                                                                                                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Azimuth pattern       | Omnidirectional, 360° (store: "Beamwidth: 360 degrees")                                   | One antenna covers all around; no azimuth aiming needed                                                                                                                                                                                  |
| Elevation pattern     | Narrower than a low-gain whip; the vertical beamwidth is **not published**                | Best coverage is out toward the horizon; coverage directly overhead is reduced. For a high-gain collinear the elevation half-power beamwidth is typically in the 20–30° region, but confirm with the vendor if you need a precise figure |
| Polarisation          | Vertical                                                                                  | Mount the antenna upright and keep the node antenna vertical too; a sideways-mounted antenna crosses the polarisation and can lose many dB                                                                                               |
| Gain vs frequency     | 5.8 dBi nominal; the table peaks around 868–870 MHz (RAKARG13) and 918–920 MHz (RAKARG14) | Plan the link on the frequency you will actually use, not on the headline number                                                                                                                                                         |
| Efficiency            | About 74–79% → roughly 1.0–1.25 dB of resistive loss inside the antenna                   | Included in the gain figure; nothing to add                                                                                                                                                                                              |
| Directivity vs height | Gain does not replace height                                                              | Getting the antenna above roofs and foliage usually buys more than 3 dB                                                                                                                                                                  |

For a 5.8 dBi antenna versus a typical 2 dBi stock whip, the theoretical improvement is about 3.8 dB in the wanted direction — enough to matter, but smaller than the difference between a good and a bad mounting position. Mounting the antenna on a metal wall, inside a metal enclosure or below roof level will cost more than 3.8 dB in most real installations.

### Mounting, installation and weatherproofing

RAKwireless's own installation guidance for these antennas is short: the datasheet lists "Easy to mount with the included Installation kit" and "Outdoor use", and the store listing gives the package contents. There is no separate RAKARG13/RAKARG14 installation manual on docs.rakwireless.com. The procedure below is assembled from the datasheet mechanical data, the store's package list and the RF constraints the datasheet implies (vertical polarisation, 50 Ω feed, outdoor mounting). Where a figure is a rule of thumb rather than vendor data, it is labelled as such.

#### What is in the box and what you still need

| Item                        | In the box | Notes                                                                                                                                                        |
| --------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 5.8 dBi fiberglass antenna  | 1 pc       | 800 mm radome; N-Type male connector per the datasheet                                                                                                       |
| Pigtail interface converter | 1 pc       | The type follows the option ordered — "N-Type to RP-SMA" or "N-Type to MHF". The store notice says the included RP-SMA-to-N cable is **for indoor use only** |
| Mounting brackets           | 2 pcs      | Clamp the radome to a mast or pole                                                                                                                           |

| You need on site                                                        | Why                                                                                                                                    |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Mast or pole                                                            | The two brackets clamp to a vertical pole. RAKwireless does not publish the bracket's diameter range, so check it when the box arrives |
| N-Type male-to-male jumper (if the gateway port is N-Female)            | Outdoor gateways such as the WisGate Edge series use an N-Female antenna port                                                          |
| Self-amalgamating (weatherproofing) tape and/or butyl rubber            | To seal the N-Type joint                                                                                                               |
| Cable ties or P-clips                                                   | Strain relief and a drip loop                                                                                                          |
| Earth bonding for the mast and a lightning arrestor (site-dependent)    | Outdoor masts are exposed; see the grounding section below                                                                             |
| A measurement method — gateway RSSI/SNR logs, or a VSWR meter / NanoVNA | The acceptance test. The antenna has no LED, no firmware and no configuration                                                          |

#### Step 1 — Confirm the band and the connector before anything is unwrapped

The frequency band is the one thing you cannot change later: a 863–870 MHz antenna will not work on a 902–930 MHz gateway, and vice versa. Read the label on the radome and match it to the gateway's regional plan.

| Gateway frequency plan                                        | Antenna option to order | Documented model                                      |
| ------------------------------------------------------------- | ----------------------- | ----------------------------------------------------- |
| EU868 (863–870 MHz), including the 865–867 MHz sub-band       | 863–870 MHz             | RAKARG13                                              |
| US915 (902–928 MHz), AU915 (915–928 MHz), AS923 (915–928 MHz) | 902–930 MHz             | RAKARG14                                              |
| CN470 (470–510 MHz)                                           | 470–510 MHz             | No RAKARG13/RAKARG14 datasheet exists for this option |
| EU433 (433 MHz)                                               | 433 MHz                 | No RAKARG13/RAKARG14 datasheet exists for this option |

Then confirm the connector. The datasheet and the store's own specification table both say **N-Type male**; the store notice still carries legacy text saying "the included antenna connector is RP-SMA male". Look at the connector in the box: an N-Type male is a large threaded barrel roughly 2 cm across with a centre pin. If that is not what arrived, stop and contact the seller before mounting.

#### Step 2 — Choose the mounting position

The datasheet's only mounting requirement is "vertical polarisation" — the antenna must stand upright — but placement decides most of the real-world result:

* **Upright, connector at the bottom.** A vertical dipole radiates vertically polarised waves when it is vertical. Tilt it and you cross-polarise the link; a 45° tilt can cost several dB, and a horizontal mount is worse.
* **Above roofline and foliage.** LoRaWAN at 868/915 MHz is line-of-sight for practical purposes. Anything within the first Fresnel zone (the "football" around the straight line between antennas) blocks signal. Getting the radome above the roof ridge, or at least to the eaves, matters more than the 3.8 dB the antenna adds over a whip.
* **Clear of nearby metal.** A mast is fine — the brackets are designed for it — but do not strap the radome flat against a metal wall, inside a metal cabinet, or right beside a metal roof edge where the radome lies parallel to the metal surface within a wavelength (≈ 0.35 m at 868 MHz, ≈ 0.33 m at 915 MHz).
* **Away from other antennas.** Keep at least 1–2 m (rule of thumb) from other transmitting antennas to avoid blocking, coupling and receiver desensitisation.
* **Within the site's lightning protection zone.** Do not make the antenna the highest point on the building unless it is properly bonded and protected. If in doubt, mount it below the existing lightning rods.
* **Reachable for maintenance.** You will re-tape the connector annually; plan for that.

| Placement choice                 | Effect                                          | Rule of thumb                                    |
| -------------------------------- | ----------------------------------------------- | ------------------------------------------------ |
| Radome vertical, connector down  | Wanted polarisation, water runs off the joint   | Always                                           |
| Radome tilted or horizontal      | Cross-polarisation loss of several dB           | Never                                            |
| Radome flat against a metal wall | Detuning, pattern distortion, reflector effects | Leave ≥ 0.5 m clear (rule of thumb)              |
| Inside a metal enclosure         | Effectively shielded                            | Never — the datasheet says outdoor use           |
| Below roof ridge / among foliage | Tens of dB of obstruction loss                  | Mount above the obstruction if the link needs it |

#### Step 3 — Attach the antenna to the mast

1. Slide the two brackets over the lower half of the radome and fit them to the mast. Spreading the brackets apart shares the wind load and stops the radome pivoting.
2. Keep the connector (the bottom end) pointing down, so the cable leaves downwards and water cannot run into the joint.
3. Tighten the brackets so the antenna cannot rotate by hand. Do not crush the fiberglass tube.
4. Check that the radome is plumb — a spirit level, or just sight it against the mast — before you finalise the clamp.
5. Leave enough slack so the cable's weight is carried by the mast or a P-clip, not by the N-Type connector.

RAKwireless does not publish bracket dimensions, clamp torque or an antenna weight in the datasheet, so treat the bracket hardware as you find it and inspect it for corrosion at each annual check.

#### Step 4 — Connect the RF path

The antenna presents an N-Type male connector. What you need next depends on the gateway:

| Gateway antenna port                                 | What you need                                                               | Notes                                                                                                                       |
| ---------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| N-Female (outdoor gateways such as WisGate Edge)     | N-Type male-to-male jumper                                                  | One jumper from gateway to antenna; keep it as short as practical and check its loss in the cable datasheet                 |
| RP-SMA female (many developer gateways and hotspots) | The "N-Type to RP-SMA" pigtail option, or an N-Female-to-RP-SMA-male jumper | RP-SMA is reverse-polarity: the RP-SMA plug carries a socket instead of a pin and mates with the RP-SMA jack on the gateway |
| MHF / U.FL (WisNode-class boards)                    | The "N-Type to MHF" pigtail option                                          | Tiny snap-on connector; keep this assembly indoors                                                                          |

Three rules:

* **Every adapter costs something.** Each connector pair costs a few tenths of a dB (typical practice); a chain of three adapters can eat a dB before the cable does. Go straight from N-Type male to the gateway's native connector if you can.
* **Respect the pigtail.** Do not bend a thin pigtail tighter than its specification (a few centimetres) and never let it hang the antenna's weight.
* **Indoors or outdoors.** The store notice says the included RP-SMA-to-N cable is for indoor use only; if the gateway is indoors and the antenna is on the roof, use an outdoor-rated N-Type jumper and a bulkhead penetration, not the pigtail.

#### Step 5 — Weatherproof the connector

1. Wipe the connector dry and clean; make sure it is fully seated and tightened by hand (snug — no tools on the brass).
2. Wrap self-amalgamating tape tightly around the joint, starting at the cable and spiralling up over the connector barrel, overlapping each turn.
3. Cover with a layer of butyl rubber or electrical tape for UV protection.
4. Form a drip loop before the cable enters the building: a low point in the cable so water sheds there instead of running into the connector.
5. Re-check after a week — self-amalgamating tape shrinks as it cures and a loose first turn is the most common cause of water ingress.

#### Step 6 — Grounding and lightning

The antenna itself has no earth terminal and no surge-protection element: it is a passive dipole, not a lightning rod. That means the protection has to come from the design of the site around it:

* Bond the metal mast, brackets and any metal conduit to the building's earth electrode (a site/electrical-engineer task, not a plug-in accessory).
* Fit a coaxial lightning arrestor on the antenna feed where the cable enters the building, and bond the arrestor to the same earth point.
* Keep the antenna inside the protection angle of the site's — or a nearby building's — lightning rods where possible.
* Never work on the mast in wind, rain or when lightning is nearby.

If the site is a simple rooftop install on a short bracket, a common compromise is to mount the radome below the roof ridge beside the existing lightning rod and to accept the reduced height; if the site has no existing protection and the mast is the highest point, get the earthing designed before the antenna goes up.

### Wind load and mast selection

The radome is 0.0298 m × 0.8 m = **0.0238 m²** of frontal area. The datasheet gives no weight or wind rating, so the figures below are a standard calculation (dynamic pressure q = ½ ρ v², drag coefficient taken as 1.0 for a cylinder, force = q × A), shown so you can scale them to your own site:

| Wind speed        | Dynamic pressure | Force on the radome (Cd = 1.0) | Equivalent |
| ----------------- | ---------------- | ------------------------------ | ---------- |
| 20 m/s (72 km/h)  | 245 Pa           | 5.8 N                          | ≈ 0.6 kgf  |
| 30 m/s (108 km/h) | 551 Pa           | 13.1 N                         | ≈ 1.3 kgf  |
| 40 m/s (144 km/h) | 980 Pa           | 23.3 N                         | ≈ 2.4 kgf  |
| 50 m/s (180 km/h) | 1531 Pa          | 36.4 N                         | ≈ 3.7 kgf  |

Add the bending moment: a 0.8 m antenna with its centre of pressure about 0.4 m above the top bracket produces roughly 9 N·m at 40 m/s. A short, well-braced mast handles that easily; a long thin pole or a fence post may not. The two included brackets should both be used, spread along the lower part of the radome, and the mast should be rated for the load at your local wind speed.

### Cables, connectors and what they cost you in dB

The antenna is only one element of the RF chain; the cable between gateway and antenna is the element that most often cancels the antenna's gain. RAKwireless does not publish a loss figure for the included pigtail, so:

* **Ask for the dB/m figure of the cable you use at the frequency you use it.** Every coax datasheet has one — typically a fraction of a dB per metre for thick low-loss cable, several dB per metre for thin RG-174-style cable at 868/915 MHz.
* **Multiply by the length.** A 3 m run of a cable specified at 0.3 dB/m costs 0.9 dB; a 10 m run of a cable at 0.6 dB/m costs 6 dB.
* **Add the connectors.** Two connector pairs typically cost a few tenths of a dB in total (practice, not a datasheet figure).
* **Shorten the run.** Moving the gateway closer to the antenna, or using a remote radio unit, is usually cheaper than buying very low-loss cable.

| Cable loss in the gateway run (example) | Net gain over a 2 dBi whip after the cable loss |
| --------------------------------------- | ----------------------------------------------- |
| 0.5 dB                                  | 3.3 dB                                          |
| 1.0 dB                                  | 2.8 dB                                          |
| 1.5 dB                                  | 2.3 dB                                          |
| 2.0 dB                                  | 1.8 dB                                          |
| 2.5 dB                                  | 1.3 dB                                          |
| 3.0 dB                                  | 0.8 dB                                          |

The table is arithmetic: gross gain 5.8 − 2.0 = 3.8 dB, minus the cable loss. It shows why a 5.8 dBi antenna bolted to a 5 m length of thin cable is barely an upgrade: the gain is real, but it never reaches the radio.

### From antenna gain to link budget: a worked example

Antenna gain has to be spent in the link budget before it becomes range. Take a gateway antenna upgrade from a 2 dBi whip to the 5.8 dBi RAKARG13, with a node transmitting at 14 dBm onto a 2 dBi whip, 1 km away on 868 MHz:

| Link-budget line                      | Value      | Note                                                 |
| ------------------------------------- | ---------- | ---------------------------------------------------- |
| Node conducted power                  | 14 dBm     | Example: EU868 default                               |
| Node antenna gain                     | +2 dBi     | Example stock whip                                   |
| Node EIRP                             | 16 dBm     | 14 + 2                                               |
| Free-space path loss at 1 km, 868 MHz | −91.2 dB   | FSPL = 20 log₁₀(d) + 20 log₁₀(f) − 147.55            |
| Gateway antenna gain                  | +5.8 dBi   | RAKARG13 nominal                                     |
| Gateway jumper loss                   | −1.0 dB    | Assumed for this example — use your own cable figure |
| Received power at the gateway port    | −70.4 dBm  | 16 − 91.2 + 5.8 − 1.0                                |
| Same link with the 2 dBi whip         | −74.2 dBm  | 16 − 91.2 + 2 − 1.0                                  |
| **Improvement**                       | **3.8 dB** | 5.8 − 2                                              |

Scaling the same assumptions to other distances:

| Distance (868 MHz) | Free-space path loss | Received power at the gateway port (5.8 dBi antenna, 1 dB jumper loss) |
| ------------------ | -------------------- | ---------------------------------------------------------------------- |
| 1 km               | 91.2 dB              | −70.4 dBm                                                              |
| 5 km               | 105.2 dB             | −84.4 dBm                                                              |
| 10 km              | 111.2 dB             | −90.4 dBm                                                              |
| 20 km              | 117.2 dB             | −96.4 dBm                                                              |

These numbers are far above the sensitivity of a typical LoRaWAN gateway concentrator (roughly −137 dBm at SF12 — an assumed example figure, not a RAKwireless specification), which is exactly the point: at these distances the link is limited by terrain, clutter and the Fresnel zone, not by the antenna. The 3.8 dB gain translates into a free-space range factor of 10^(3.8/20) ≈ 1.55× — useful, but nothing like the 10× a bad mounting position can cost.

| Gain change | Free-space range factor | Example                  |
| ----------- | ----------------------- | ------------------------ |
| +1.8 dB     | 1.23×                   | 4 dBi → 5.8 dBi          |
| +2.8 dB     | 1.38×                   | 3 dBi → 5.8 dBi          |
| +3.8 dB     | 1.55×                   | 2 dBi → 5.8 dBi          |
| +6 dB       | 2.0×                    | Rule-of-thumb doubling   |
| +10 dB      | 3.16×                   | Rule-of-thumb "3× range" |

### EIRP, transmit power and legal limits

Gain is not free power: it comes with an EIRP obligation. The relationship is:

**EIRP = conducted radio power + antenna gain − cable (and filter) loss**

A gateway configured for 14 dBm conducted with a 5.8 dBi antenna and 1 dB of jumper loss is radiating 14 + 5.8 − 1 = 18.8 dBm EIRP. If the applicable limit is lower than that, you must reduce the radio's configured power until the total fits — the antenna does not "add range beyond the law".

| If the applicable EIRP limit is …                                     | Maximum conducted power with a 5.8 dBi antenna and 0 dB cable loss |
| --------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 16 dBm (LoRaWAN EU868 default maximum EIRP)                           | 10.2 dBm                                                           |
| 27 dBm                                                                | 21.2 dBm                                                           |
| 30 dBm (LoRaWAN US915 maximum EIRP)                                   | 24.2 dBm                                                           |
| 36 dBm (FCC Part 15.247: 1 W conducted with antenna gain up to 6 dBi) | 30.2 dBm                                                           |

The table is arithmetic (limit − 5.8). In practice:

* **Check the regional limit per band and per sub-band.** EU868 has different caps in the 868.0–868.6, 868.7–869.2 and 869.4–869.65 MHz windows, and the LoRaWAN regional parameters document is the authoritative summary; US915, AU915 and AS923 each have their own figures. The numbers above are only the common headline values.
* **Check the gateway setting.** Many gateways default to 14 dBm or 27 dBm conducted. After fitting a 5.8 dBi antenna, lower the configured transmit power if necessary so that (power + 5.8 − cable loss) stays inside the limit for the channels you use.
* **The node counts too.** A node with a 14 dBm radio and a 5.8 dBi antenna radiates 19.8 dBm EIRP. On EU868, where the default maximum is 16 dBm EIRP, that node would need its radio set to about 10.2 dBm — or a lower-gain antenna.
* **On receive, gain is a true improvement.** EIRP limits govern the transmit side; the antenna's gain on receive is unconstrained and is the main reason to use a 5.8 dBi radome on a gateway that mostly listens.

### VSWR and mismatch in the real world

The datasheet's worst-case VSWR is ≤ 2.0, which corresponds to a return loss of 9.5 dB and a worst-case mismatch loss of about 0.5 dB. The tabulated spot frequencies are much better: VSWR 1.11–1.47 gives a return loss of 14.4–25.7 dB and a mismatch loss of only 0.01–0.16 dB. In other words, a healthy RAKARG13/RAKARG14 is a good impedance match and adds essentially no loss. If you measure a VSWR above about 2:1, suspect water in the connector, a damaged cable, a wrongly-seated plug or the wrong band — not the antenna's design.

### Verifying the installation: an acceptance test you can actually run

The antenna has no power, no firmware, no LED and nothing that appears in a network server, so "configuration" does not apply. What you can do is measure the RF path before and after the swap. That comparison is the only acceptance test that means anything.

#### Step 1 — Capture a baseline before the swap

Pick a set of fixed nodes at different distances and record, over at least 24 hours and ideally over a full week of weather: uplink count per node, mean and minimum RSSI, mean and minimum SNR, and any gateway-reported noise floor. Keep the node positions and data rates unchanged for the comparison.

#### Step 2 — Swap the antenna and re-measure

Change only the antenna — same gateway, same channel plan, same transmit power setting, same nodes. Let the same period run again and compare like with like.

#### Step 3 — Interpret the result

| Observation after the swap                                     | Interpretation                                                                                                                          | Action                                                                             |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| RSSI improves by roughly 3–4 dB and SNR is unchanged or better | Exactly what a 2 dBi → 5.8 dBi upgrade should deliver                                                                                   | Record it and leave the installation alone                                         |
| RSSI improves by less than expected (say 1–2 dB)               | Cable or connector loss eating the gain, a pigtail in the chain, or the old antenna was already better than 2 dBi                       | Check the jumper loss and the old antenna's gain; shorten the run                  |
| RSSI is unchanged                                              | The gateway is not actually using the new antenna (second diversity port?), the connector is not seated, or you measured the wrong port | Check the physical path end to end                                                 |
| RSSI gets worse by 3 dB or more                                | Wrong band, cross-polarised mounting (antenna not upright), the radome is beside metal, water in the joint, or a damaged connector      | Work through the troubleshooting table below                                       |
| RSSI is similar but SNR and packet delivery are much worse     | A new in-band noise source, or the receiver is overloaded by a nearby transmitter                                                       | Check for new interferers and antenna separation                                   |
| Reception is good nearby but worse than before at long range   | The elevation pattern of a high-gain antenna is flatter: coverage near the horizon is stronger but there is less energy overhead        | Raise the antenna, or accept the trade — a 5.8 dBi antenna is for horizontal reach |
| A VSWR meter shows above 2:1                                   | Fault in the joint, the cable or the band, not in the design (the datasheet is ≤ 2.0)                                                   | Re-seat, dry, re-tape, swap the jumper, re-measure                                 |

#### Step 4 — Document

Write down the antenna model (RAKARG13 or RAKARG14), the band on the label, the connector type, the mounting height, the cable type and length, the measured VSWR if you have one, the before/after RSSI and SNR, and the date. Set a re-inspection date twelve months out.

### Maintenance and service life

The antenna is a sealed fiberglass radome with no serviceable parts. What needs attention is the mechanical and RF installation around it:

* **Annually:** inspect the radome for cracks, crazing (UV damage) and water inside; check the mast, brackets and bolts for corrosion; re-tape the N-Type connector; confirm the antenna is still vertical; check the drip loop and cable clips.
* **After any storm:** look for a rotated or bent antenna, stretched cable and water at the connector.
* **Temperature:** the documented operating range is −30 to +65 °C for RAKARG13 and −20 to +65 °C for RAKARG14, with storage −30 to +75 °C for both; 5–95% relative humidity. A sealed fiberglass radome is specified for outdoor use.
* **Do not paint the radome** (metallic paints detune the antenna), and do not drill or glue anything to it.

### Troubleshooting

| Symptom                                                               | Likely cause                                                                                                                 | What to check and fix                                                                                                                           |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Range is much shorter than expected after fitting                     | Wrong band variant for the gateway; antenna horizontal; radome against metal; long thin cable                                | Check the label; stand the antenna upright; clear metal; measure the jumper loss                                                                |
| Gateway sees a very high noise floor and poor SNR                     | In-band interference (another transmitter, a faulty power supply), not the antenna                                           | Look at the gateway spectrum; move the antenna; consider a cavity band-pass filter (see the RAK915282 guide)                                    |
| VSWR meter reads above 2:1                                            | Water in the connector, a damaged or crushed cable, a bent centre pin, wrong band, a bad adapter                             | Dry and re-seal the joint; swap the jumper; inspect the pin; confirm the band                                                                   |
| The connector will not mate                                           | RP-SMA vs N-Type confusion — the store notice says "RP-SMA male" while the datasheet says N-Type male                        | Measure the connector; an N-Type male is a \~2 cm threaded barrel with a centre pin; contact the seller if the box does not match the datasheet |
| Connector works loose over time                                       | No strain relief; cable weight hanging on the connector; heat cycling                                                        | Add a P-clip and drip loop; re-tape; re-tighten by hand                                                                                         |
| Signal fades after rain                                               | Water ingress in the joint or a cracked radome                                                                               | Re-tape; replace the antenna if water is inside the radome                                                                                      |
| Signal strength changes when the wind blows                           | Antenna rotating on the mast or cable flexing                                                                                | Re-clamp the brackets; re-route the cable                                                                                                       |
| Coverage close to the gateway is poor although distant nodes are fine | The vertical pattern of a high-gain antenna has less energy overhead; the antenna is below the nodes                         | Raise the antenna; for very close nodes use a lower-gain antenna                                                                                |
| Node works on a bench but not outdoors at range                       | The node's antenna is also vertical but the gateway antenna is not; or a Fresnel-zone obstruction                            | Check both ends are vertical; raise the gateway antenna above the obstruction                                                                   |
| Gateway hears nothing after the swap                                  | Cable not connected to the right port, or a pigtail that is not compatible with the gateway's connector (e.g. MHF vs RP-SMA) | Re-check the connector type against the gateway; re-seat                                                                                        |
| Pigtail gets warm or the gateway reports a fault                      | Short circuit in the pigtail or a crushed cable                                                                              | Power down; replace the pigtail; check the bend radius                                                                                          |
| Gain measures lower than 5.8 dBi on a VNA                             | Measurement setup (cable, reference), or the peak gain is at the band edge                                                   | Compare against the datasheet's per-frequency table for your exact frequency                                                                    |

### Frequently asked questions

**Is RAK925049 a RAKARG13 or a RAKARG14?** Both, depending on the band option. RAKwireless's own documentation covers the 5.8 dBi fiberglass antenna as two region-specific models: RAKARG13 for 863–870 MHz and RAKARG14 for 902–930 MHz. RAKwireless does not publish a table that maps the store SKU (915037) or the OpenELAB name (RAK925049) onto those model numbers, so read the frequency printed on the label: 863–870 MHz is the RAKARG13 design and 902–930 MHz is the RAKARG14 design.

**Which band option do I order for my country?** 863–870 MHz for EU868 (Europe, and much of Africa and the Middle East), 902–930 MHz for US915, AU915 and AS923 (Americas, Australia, much of Asia-Pacific), 470–510 MHz for CN470, and 433 MHz for EU433. Note that the 470–510 and 433 MHz options do not have RAKARG13/RAKARG14 datasheets.

**Do I need to power or configure the antenna?** No. It is a passive mechanical part: no power, no firmware, no configuration software, no LED and nothing that appears in a LoRaWAN network server. Everything you configure — transmit power, frequency plan, data rate — is configured on the gateway or node.

**Should I pick "N-Type Male" or one of the pigtail options?** Pick the connector that matches your gateway's antenna port. An outdoor gateway with an N-Female port needs the N-Type Male option plus an N-male-to-N-male jumper. A developer gateway or hotspot with an RP-SMA jack needs "N-Type to RP-SMA". A WisNode-class board with an MHF socket needs "N-Type to MHF". All three options ship the same antenna; the pigtail is the difference.

**The store notice says the connector is RP-SMA male. Which is right?** The store notice, the option list and the specification table disagree. The option list ("N-Type Male", "N-Type to RP-SMA", "N-Type to MHF"), the store's own specification table and both datasheets all say N-Type male. The "RP-SMA male" sentence reads as legacy text from an earlier hotspot-era listing. Confirm the connector with the seller for the exact option you order, and look at the unit when it arrives.

**Can the included pigtail be used outdoors?** The store notice says the included RP-SMA-to-N cable is for indoor use only. Use an outdoor-rated N-Type jumper for any outside run, and do not leave the pigtail exposed to weather.

**Can I mount it on a metal pole?** Yes — the two included brackets are designed to clamp the radome to a mast or pole. What hurts is metal beside the radiating element: do not strap the radome flat against a metal wall, and keep metal surfaces at least about 0.5 m clear (rule of thumb).

**Is it dual-band?** No. Each option is a single-band antenna, tuned for one range (863–870, 902–930, 470–510 or 433 MHz). Order the option that matches your gateway's band.

**Will 5.8 dBi always give more range than a 2 dBi whip?** In the wanted direction, on the horizon, with a good installation: about 3.8 dB, or a free-space range factor of roughly 1.55×. It will not help if the antenna is horizontal, behind metal, or if the link is blocked by terrain; and it has less coverage directly overhead than a low-gain whip.

**Does the gain help the downlink as well as the uplink?** Yes — an antenna is reciprocal. The gain applies to both directions, as long as the gateway's transmit power is set so that the total EIRP stays inside the legal limit.

**The datasheet says 5.8 dBi, but the tables show 6.1–6.33 dBi. Which is it?** 5.8 dBi is the nominal/headline figure; the per-frequency tables peak at 6.33 dBi (RAKARG13 at 870 MHz) and 6.1 dBi (RAKARG14 at 918 MHz). For EIRP compliance calculations, use the highest tabulated gain at the frequency you actually use.

**What is the vertical beamwidth?** RAKwireless does not publish it. The store says "Beamwidth: 360 degrees", which is the azimuth plane. The elevation beamwidth of a high-gain collinear is narrower than a whip's; if you need a precise figure, ask RAKwireless.

**How long can the cable run be?** As long as the loss budget allows: total cable loss should stay well below the antenna's gain. Check the cable's dB/m figure at your frequency and multiply by the length; keep the run short where you can.

**Can I use it with a RAK7289V2, RAK7268CV2 or RAK7393 gateway?** Yes, if the gateway's band matches the antenna's band. The WisGate Edge units have an N-Female antenna port, so you need an N-Type male-to-male jumper. Check the gateway's regional band before ordering.

**Can I put a cavity band-pass filter in front of it?** Yes. A filter such as the RAK915282 is a passive, band-matched component that sits between the gateway and the antenna and must match the antenna's band. Remember the filter's insertion loss (2–3 dB) eats into the antenna's 3.8 dB advantage; see the [RAK915282 guide](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) for the variant matrix and link-budget maths.

**How high should it be mounted?** As high as the site allows, with a clear line of sight: above the roof ridge and above local foliage. For a rooftop gateway, 3–10 m above roof level is typical practice; the antenna's own gain never substitutes for height.

**Does it need a lightning arrestor?** The antenna has no surge-protection element of its own, so protection must come from the site: bond the mast, fit a coaxial arrestor on the feed at the building entry, and keep the antenna inside the lightning protection zone.

**Is the antenna weatherproof?** Yes — the datasheet specifies outdoor use and a sealed fiberglass radome. Its temperature limits are −30 to +65 °C (RAKARG13) and −20 to +65 °C (RAKARG14).

**Does it work with Helium hotspots?** The store notice references "Hotspot V2" compatibility and the RP-SMA option is the usual connector for such devices — but confirm your hotspot's connector and band (US915 902–928 MHz or EU868 863–870 MHz) before ordering.

### Downloads and technical documents

| Resource                                                                                                    | What it is for                                                                                               |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [RAKARG13 product overview](https://docs.rakwireless.com/product-categories/accessories/rakarg13/overview/) | Features and document downloads for the 863–870 MHz model                                                    |
| [RAKARG13 datasheet](https://docs.rakwireless.com/product-categories/accessories/rakarg13/datasheet/)       | Full electrical, VSWR, gain, efficiency, pattern and mechanical data                                         |
| [RAKARG14 product overview](https://docs.rakwireless.com/product-categories/accessories/rakarg14/overview/) | Features and document downloads for the 902–930 MHz model                                                    |
| [RAKARG14 datasheet](https://docs.rakwireless.com/product-categories/accessories/rakarg14/datasheet/)       | Full electrical, VSWR, gain, efficiency, pattern and mechanical data                                         |
| [Manufacturer product page](https://store.rakwireless.com/products/5-8dbi-fiber-glass-antenna)              | Band, colour and connector options; package contents; store notice on connectors and the indoor-only pigtail |
| [LoRa Alliance: LoRaWAN for developers](https://lora-alliance.org/lorawan-for-developers)                   | Regional parameters — which band plan and EIRP limits apply in each country                                  |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                           | Gateways, accessories and further documentation                                                              |
| [RAKwireless forum](https://forum.rakwireless.com/)                                                         | Community support and installation experience                                                                |
| [RAKwireless contact](https://www.rakwireless.com/en-us/contact-us)                                         | Connector confirmation, band questions, custom enquiries                                                     |

### References and validation

This guide was assembled from RAKwireless's official **RAKARG13 product overview and datasheet**, **RAKARG14 product overview and datasheet** and the **store product listing** for the 5.8 dBi fiberglass antenna (three band/colour/connector captures), together with the LoRa Alliance developer page for regional-band naming. No RAK925049 / RAKARG13 / RAKARG14 antenna was handled, mounted, sealed, measured or VSWR-tested for this review; the return-loss, mismatch-loss, efficiency-to-dB, free-space path-loss, range-factor, EIRP and wind-load arithmetic was computed locally and is shown step by step so it can be re-checked.

Source comparison found the following inconsistencies, each scoped above rather than silently reconciled: the store notice says the connector is RP-SMA male (and that the included pigtail is for indoor use only) while the store specification table and both datasheets say N-Type male; the headline gain is 5.8 dBi while the per-frequency tables reach 6.33 dBi (RAKARG13) and 6.1 dBi (RAKARG14); the RAKARG14 range is given as 902–930 MHz in the datasheet and 902–928 MHz in the overview heading and store; the RAKARG14 "Average: 71.73" efficiency does not match the 15 listed points (about 76.66%); the RAKARG13 radiation-pattern and mechanical figures are captioned "RAKARG14"; the store's operating temperature is −40 to +60 °C while the datasheets give −30 to +65 °C (RAKARG13) and −20 to +65 °C (RAKARG14); "VSWP" in the store table is evidently VSWR; the datasheet's "Efficiency ≤ 79%" reads as a ceiling derived from the listed points; the store sells 470–510 MHz and 433 MHz options that have no RAKARG13/RAKARG14 datasheet; and RAKwireless publishes no SKU-to-model mapping for "RAK925049" or "915037". The gain, VSWR and efficiency figures are datasheet values, not measurements of a specific unit.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK915282 outdoor cavity band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
