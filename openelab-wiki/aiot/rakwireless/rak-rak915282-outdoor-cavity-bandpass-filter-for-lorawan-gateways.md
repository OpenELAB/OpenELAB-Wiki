---
keywords:
  - RAK915282
  - RAK915282 outdoor cavity band-pass filter
  - RAK outdoor cavity band-pass filter
  - LoRaWAN gateway band-pass filter
  - cavity band-pass filter installation
  - RAK-BPF01 RAK-BPF03 RAK-BPF04
  - RAK-BPF05 RAK-BPF06 RAK-BPF07 RAK-BPF08
  - gateway LTE 5G interference filter
  - band-pass filter insertion loss
  - band-pass filter rejection 75 dB
  - N-Female RF filter
  - RAK7289V2 band-pass filter
  - RAK7240V2 band-pass filter
  - LoRaWAN gateway desensitization
  - band-pass filter weatherproofing
  - outdoor RF connector sealing
description: >-
  RAK915282 outdoor cavity band-pass filter guide for LoRaWAN gateways: BPF01 to
  BPF08 variant selection by region, insertion loss and rejection tables,
  N-Female port wiring, pole mounting, connector we
---

# RAK915282 Outdoor Cavity Band-Pass Filter for LoRaWAN Gateways: Variant Selection, Insertion Loss, I

{% hint style="info" %}
**Exact model:** OpenELAB catalogues this accessory as the **RAK915282 Outdoor Cavity Bandpass Filter for LoRaWAN Gateways**. RAKwireless publishes the same accessory as the **RAK Outdoor Cavity Band-Pass Filter** (store SKU **918001**, listed at USD 290 per unit when reviewed) in **seven regional versions — RAK-BPF01, BPF03, BPF04, BPF05, BPF06, BPF07 and BPF08**; no BPF02 is published. It is a **fully passive** part: there is no power connection, no firmware, no configuration tool and no LoRaWAN identity, and the seven versions share the same enclosure style and the same N-Female connectors. The only thing that distinguishes them is the frequency range printed on the lid, so **confirm the printed band against your gateway's regional plan before installing anything**.

The sources disagree in four places that matter here: the datasheet summary table gives BPF03 **>75 dB** rejection while the detailed BPF03 specification and the store list **>70 dB**; the store simplifies insertion loss to "less than 2.5 dB" although BPF04 is **<3.2 dB** and BPF08 **<2.85 dB**; the installation guide's lightning section only describes grounding, while the store FAQ states that a dedicated lightning arrestor is also required; and the store's claim that an 8-channel gateway needs one filter and a 16-channel gateway two does not appear in the datasheet. Each point is scoped where it is used below.
{% endhint %}

### Product overview

The RAK Outdoor Cavity Band-Pass Filter is an inline RF accessory for LoRaWAN gateways. It is installed on the gateway's antenna feed — between the gateway's RF port and the antenna — and passes only the LoRaWAN band it was manufactured for while attenuating everything outside that band by roughly 70–80 dB, depending on the version. RAKwireless states the purpose plainly: RF interference from LTE, 5G, radar and industrial sources degrades gateway sensitivity and increases packet loss in outdoor deployments, and the filter suppresses those out-of-band signals at the antenna input before they reach the receiver.

The mechanism is a **high-Q resonant cavity**. The aluminium housing contains coupled resonant cavities that produce a steep band-pass response. This is an analogue filter sitting in front of the gateway's RF front end, not a software or channel filter applied after demodulation. Its value is that it works on the blocker before the low-noise amplifier sees it: a strong out-of-band transmitter — an LTE base station a few tens of metres away, a radar, a broadcast FM or DVB site, a TETRA/P25 radio, heavy machinery — can drive the gateway's front end into compression and raise the effective noise floor. When the wanted LoRa signal is tens of dB weaker than that blocker, the receiver becomes effectively deaf. Attenuating the blocker by 70 dB or more before the amplifier restores the gateway's ability to hear weak packets.

![RAK Outdoor Cavity Band-Pass Filter with the band printed on the enclosure and two N-Female RF ports](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/cavity-band-pass-filter.png)

_RAK Outdoor Cavity Band-Pass Filter. The band (here 863–870 MHz) is printed on the lid together with the RAK logo; the two N-Female connectors and the grounding point are at opposite ends of the body. Source: RAKwireless official documentation._

| Parameter                     | Documented value                                                                | Practical meaning                                           |
| ----------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Filter type                   | Passive band-pass, high-Q resonant cavity                                       | No supply, no firmware, no configuration, no status LED     |
| RF ports                      | 2 × N-Female — Port 1 to the gateway, Port 2 to the antenna — plus a ground pad | Ground pad is "strongly recommended" for earth bonding      |
| Out-of-band rejection         | >70 dB to >80 dB, depending on variant and frequency                            | See the per-variant stop-band table below                   |
| Insertion loss                | 2.0–3.2 dB, depending on variant                                                | Paid in both directions: uplink and downlink                |
| VSWR                          | < 1.25                                                                          | About 19 dB return loss; worst-case mismatch loss ≈ 0.05 dB |
| Maximum input power           | < 100 W                                                                         | Far beyond any LoRaWAN transmitter                          |
| Intermodulation products      | < −150 dBm (3rd order, with 2 × 37 dBm carriers)                                | Linear at realistic gateway power levels                    |
| Operating temperature         | −40 to +65 °C                                                                   | Outdoor rated                                               |
| Ingress protection            | IP67                                                                            | Only when the RF connectors are correctly sealed            |
| Deployment environment        | Outdoor                                                                         | Aluminium alloy enclosure                                   |
| Connector                     | N-Female (both ports)                                                           | The band variants are not keyed or colour-coded             |
| Filter dimensions (H × W × D) | 228 × 164.6 × 51.5 mm to 280 × 170 × 75 mm, by variant                          | Excludes connectors and mounting brackets                   |
| Filter weight                 | 1.5 kg to 3.6 kg, by variant                                                    | Check the mast, strap and cable strain relief               |

The filter is used in four documented scenarios: urban rooftop deployments where dense LTE/5G infrastructure creates a high ambient RF noise floor; industrial sites near machinery, radar or high-power RF emitters; smart-city infrastructure where gateways serve large sensor networks and uptime is critical; and any high-density IoT network where maximising gateway sensitivity directly affects coverage and reliability. RAKwireless's store adds the field cases that motivate the product — co-location with other ISM devices, gateways sharing a mast, agriculture near radar or military installations and rural towers near FM/DVB broadcast — and two short customer anecdotes (a street-lighting deployment near a cellular tower and an energy plant with welding and motor loads) whose measured results are vendor-reported and not reproduced here.

### What the filter fixes — and what it cannot fix

A gateway loses weak packets for several different reasons, and only some of them are solved by a cavity filter. Before buying one, match the symptom to the mechanism.

| Observed symptom                                                                                                                                     | Root cause                                                                  | Does the RAK cavity filter help?          | Why                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Packet loss rises when a new LTE/5G site, broadcast transmitter or radar goes on air nearby; gateway reports a raised noise floor or many CRC errors | Out-of-band blocker desensitising the receiver                              | **Yes — this is the designed use case**   | The blocker sits outside the LoRa pass band and is attenuated by 70–80 dB before the receiver                       |
| Noise or packet collisions that continue even with the gateway's antenna disconnected (or with a dummy load)                                         | Co-located LoRa transmitter, same-band device, or gateway self-interference | No                                        | The interferer is inside the pass band; a band-pass filter passes it                                                |
| Two LoRaWAN gateways on the same channels in the same building                                                                                       | Co-channel contention                                                       | No                                        | Protocol/planning problem, not an RF selectivity problem                                                            |
| Poor range with a clean noise floor                                                                                                                  | Antenna height, cable loss, obstruction, wrong antenna band                 | No — and the filter adds 2–3 dB more loss | Fix the antenna installation first; the filter would only reduce margin further                                     |
| A strong interferer just outside the pass band, inside the transition region (see below)                                                             | Blocker in an unspecified transition band                                   | Partly or not at all                      | Rejection is only specified from the stop-band edges outward                                                        |
| Lightning or mains-borne surge damage                                                                                                                | Surge event                                                                 | No                                        | Grounding helps reduce risk, but a dedicated lightning arrestor and building bonding are the protection (see below) |
| Water in the coaxial joint                                                                                                                           | Ingress                                                                     | No                                        | Correct weatherproofing prevents it; the filter itself is IP67 but the joints are not                               |

The important design point is that the filter is **not an amplifier**. It trades 2.0–3.2 dB of wanted signal for 70–80 dB of blocker rejection. When the site genuinely suffers from out-of-band interference, that trade is strongly positive: the receiver regains sensitivity it had lost. When the band is clean, the filter can only reduce the link budget by its insertion loss. Measure before and after (see "Commissioning and verification") rather than assuming an improvement.

### The seven filter variants and how to choose one

RAKwireless publishes a variant matrix, per-variant electrical and mechanical tables and a typical frequency-response curve for each version. The summary table from the datasheet is reproduced below; the detailed sections of the same datasheet add the stop-band ranges. Where the two differ, both are shown.

| Variant | Pass band (MHz) | Insertion loss | Rejection (summary table)                      | Dimensions (mm)    | Weight | LoRaWAN region                                                       |
| ------- | --------------- | -------------- | ---------------------------------------------- | ------------------ | ------ | -------------------------------------------------------------------- |
| BPF01   | 470–510         | < 2.5 dB       | > 75 dB                                        | 280 × 170 × 75     | 3.6 kg | CN470                                                                |
| BPF03   | 863–870         | < 2.5 dB       | > 75 dB (summary) / > 70 dB (detail and store) | 228 × 164.6 × 51.5 | 1.5 kg | EU868, RU864                                                         |
| BPF04   | 865–867         | < 3.2 dB       | > 80 dB                                        | 250 × 170 × 55     | 3 kg   | IN865                                                                |
| BPF05   | 902–928         | < 2.0 dB       | > 75 dB                                        | 270 × 170 × 55     | 3 kg   | US915                                                                |
| BPF06   | 915–921         | < 2.5 dB       | > 75 dB                                        | 250 × 170 × 55     | 3 kg   | AS923-3, AS923-4                                                     |
| BPF07   | 915–928         | < 2.6 dB       | > 75 dB                                        | 250 × 170 × 55     | 3 kg   | AU915, AS923-1                                                       |
| BPF08   | 920–925         | < 2.85 dB      | > 80 dB                                        | 228 × 164.6 × 51.5 | 1.5 kg | AS923-2, KR920 (Hong Kong, Macao, Taiwan, Singapore, Thailand, etc.) |

There is no BPF02 in the published matrix, so do not assume a missing middle variant exists. There is also no 433 MHz version of this filter in the matrix, even though RAK's 5.8 dBi fiberglass antenna is sold in a 433 MHz option; a 433 MHz LoRa link is not covered by any of the seven filters.

#### Stop-band detail and transition regions

A band-pass filter does not jump from "pass" to "stop" at a single frequency. The datasheet specifies attenuation separately for a lower and an upper stop band, and the region between the pass-band edge and the start of the stop band is a **transition region** with no guaranteed rejection figure. Those gaps are small but they matter when the blocker sits near a band edge — for example a cellular downlink just above the US915 band.

| Variant | Lower stop band    | Upper stop band                                     | Unspecified transition region |
| ------- | ------------------ | --------------------------------------------------- | ----------------------------- |
| BPF01   | > 75 dB: 0–465 MHz | 75 dB: 515–2000 MHz (note: specified only to 2 GHz) | 465–470 MHz and 510–515 MHz   |
| BPF03   | > 70 dB: 0–860 MHz | 70 dB: 873–4000 MHz                                 | 860–863 MHz and 870–873 MHz   |
| BPF04   | > 80 dB: 0–863 MHz | 80 dB: 870–4000 MHz                                 | 863–865 MHz and 867–870 MHz   |
| BPF05   | > 75 dB: 0–889 MHz | 75 dB: 931–4000 MHz                                 | 889–902 MHz and 928–931 MHz   |
| BPF06   | > 75 dB: 0–912 MHz | 75 dB: 924–4000 MHz                                 | 912–915 MHz and 921–924 MHz   |
| BPF07   | > 75 dB: 0–912 MHz | 75 dB: 931–4000 MHz                                 | 912–915 MHz and 928–931 MHz   |
| BPF08   | > 80 dB: 0–917 MHz | 80 dB: 928–4000 MHz                                 | 917–920 MHz and 925–928 MHz   |

Two consequences follow. First, the US915 variant has the widest lower transition (889–902 MHz, 13 MHz) because its pass band starts at 902 MHz; a blocker at 895 MHz is not covered by the >75 dB claim. Second, the CN470 variant's upper stop band is specified only to 2000 MHz, whereas every other variant is specified to 4000 MHz, so 2.4 GHz Wi-Fi and 5.8 GHz sources are not covered by a published figure for BPF01.

#### Choosing a variant by region

The fastest way to select the right part is to read the LoRaWAN regional parameters for the country of deployment, then match the plan to the variant with the same pass band. The store's option labels add the region names that RAKwireless associates with each filter.

| LoRaWAN plan     | Frequencies used                      | Correct variant                                                     | Store option label                                                                                            |
| ---------------- | ------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| EU868            | 863–870 MHz                           | BPF03                                                               | 863–870 MHz (EU868 / RU864) for Europe / Russia                                                               |
| RU864            | 864–870 MHz                           | BPF03                                                               | same option as EU868                                                                                          |
| IN865            | 865–867 MHz                           | BPF04                                                               | 865–867 MHz (IN865) for India                                                                                 |
| US915            | 902–928 MHz                           | BPF05                                                               | 902–928 MHz (US915) for USA / Canada / Mexico                                                                 |
| AU915            | 915–928 MHz                           | BPF07                                                               | 915–928 MHz (AU915 / AS923-1) for Australia / New Zealand / Latin America                                     |
| AS923-1          | 915–928 MHz or 920–925 MHz by country | BPF07 per datasheet; the store also tags "partial AS923-1" on BPF08 | 915–928 MHz (AU915 / AS923-1)                                                                                 |
| AS923-2          | 920–925 MHz                           | BPF08                                                               | 920–925 MHz (AS923-2 / KR920 / partial AS923-1) for Korea / Taiwan / Hong Kong / Macao / Singapore / Thailand |
| AS923-3, AS923-4 | 915–921 MHz                           | BPF06                                                               | 915–921 MHz (AS923-3 / AS923-4) for Vietnam / Indonesia / Philippines / Brunei / Cambodia / Laos              |
| KR920            | 920–925 MHz                           | BPF08                                                               | same option as AS923-2                                                                                        |
| CN470            | 470–510 MHz                           | BPF01                                                               | 470–510 MHz (CN470) for China                                                                                 |

Two cautions on the AS923 family. The datasheet assigns AS923-1 to BPF07 and AS923-2/KR920 to BPF08, but the store's option label also claims "partial AS923-1" for BPF08 — because some AS923-1 countries operate at 920–925 MHz while others operate at 915–928 MHz. A plan name alone is therefore not enough: confirm the exact frequency plan used in that country, then confirm the frequency printed on the filter you received. If your deployment straddles two plans (for example a gateway serving both 915–921 MHz and 920–925 MHz devices), no single filter covers both, and the choice must follow the frequencies actually used by the end devices.

#### Typical frequency-response curves

RAKwireless publishes a typical response plot per variant. They are illustrative ("actual results may vary with component and environmental factors"), not guaranteed limits, so use the tabulated stop-band figures for design and the plots for orientation only.

| Variant | Band        | Typical response figure                                                                                                        |
| ------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| BPF01   | 470–510 MHz | [470–510 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/470-510-frequency-reponse.png)  |
| BPF03   | 863–870 MHz | [863–870 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/863-870-frequency-response.png) |
| BPF04   | 865–867 MHz | [865–867 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/865-867-frequency-response.png) |
| BPF05   | 902–928 MHz | [902–928 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/902-928-frequency-response.png) |
| BPF06   | 915–921 MHz | [915–921 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/915-921-frequency-response.png) |
| BPF07   | 915–928 MHz | [915–928 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/915-928-frequency-response.png) |
| BPF08   | 920–925 MHz | [920–925 MHz response](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/920-925-frequency-response.png) |

![Cavity band-pass filter interfaces: N-Female Port 1 with the ground pad, N-Female Port 2, and the label printed on the enclosure](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/band-pass-filter-interfaces.png)

_Port map from the datasheet (the drawing uses a 920–925 MHz unit). **Port 1** is the N-Female connector beside the ground pad and connects to the gateway; **Port 2** is the N-Female connector at the opposite end and connects to the antenna. The band is engraved or printed on the lid. Source: RAKwireless datasheet._

### Interfaces, enclosure and grounding point

The filter is mechanically simple and deliberately undifferentiated: two N-Female ports at opposite ends of a cast aluminium body, a grounding screw marked with the protective-earth symbol next to one port, and two slotted mounting brackets integrated into the top and bottom of the enclosure. The datasheet names the three interfaces and their roles:

| Interface  | Type                                  | Connects to                                         | Notes                                                     |
| ---------- | ------------------------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| Port 1     | N-Female                              | The LoRa gateway, via the supplied RF coaxial cable | Sits beside the ground pad                                |
| Port 2     | N-Female                              | The LoRa antenna                                    | Can take the antenna directly, or via a coaxial extension |
| Ground pad | Threaded stud/screw with earth symbol | Earth ground through 10 AWG or thicker wire         | "Strongly recommended"                                    |

Because both RF ports are N-Female and the gateway antenna ports on the compatible RAK gateways are also N-Female, the supplied coaxial cable is the N-male-to-N-male jumper that completes the path: gateway antenna port → cable → Port 1 → filter → Port 2 → antenna. The filter is electrically reciprocal, so it will "work" with the ports reversed, but there is no reason to deviate from the labelled direction: Port 1 is always documented as the gateway side, and the ground pad is placed beside it so the bond wire runs alongside the rack side rather than the antenna side.

The datasheet does not publish the length or the loss of the supplied coaxial cable, nor the exact connector torque, nor the pole diameter range of the brackets (the store's "What's in the box" lists "2 pc Steel straps (Diameter of 40–135 mm)" for the filter). Ask the vendor for the cable's attenuation figure if you need to budget it: at 868 MHz, one metre of thin RG-class coax can cost more than the filter's own insertion-loss difference between variants, so the cable is not a neutral item in the link budget.

The enclosure is sealed with a perimeter of screws and is rated **IP67** — dust-tight and protected against temporary immersion — but that rating applies to the housing, not to an unmade or badly made coaxial joint. The RF joints are the weak point in every outdoor install, which is why the installation guide devotes a whole section to sealing them.

### Package contents and what you need on site

| Included in the box                 | Quantity  | Notes                                                     |
| ----------------------------------- | --------- | --------------------------------------------------------- |
| RAK Outdoor Cavity Band-Pass Filter | 1         | The frequency variant you ordered; check the printed band |
| RF coaxial cable                    | 1         | Connects Port 1 to the gateway's antenna port             |
| Mounting clamps / steel straps      | 2         | Store states 40–135 mm pole diameter                      |
| Waterproof (self-amalgamating) tape | 1 roll(s) | Stretched to double length during application             |
| PVC insulating tape                 | 1 roll(s) | First and last layers of the sealing stack                |

| Take to site                                                         | Why                                                                        |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Screwdriver (flat or cross-head to match the strap screw)            | Loosen and tighten the worm-drive clamps                                   |
| Lint-free cloth and mild cleaner                                     | The connector surface must be free of dust, oil and moisture before taping |
| 10 AWG or thicker grounding wire, ring terminal and earth-bond clamp | Ground pad connection to a verified earth point                            |
| Anti-slip rubber pads or rust-proof washers                          | Recommended by the installation guide between clamp and bracket            |
| Cable ties and a drip-loop plan                                      | Route the coax so water runs off, not into the connector                   |
| Optional: an N-type lightning arrestor                               | Recommended by the store FAQ as part of the RF chain                       |
| Optional: a second N-male/N-male jumper or coax extension            | If the antenna cannot sit within reach of the supplied cable               |

![RAK Outdoor Cavity Band-Pass Filter package inclusions: filter, coaxial cable, mounting clamps, waterproof tape and PVC tape](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/packagelist.png)

_Package inclusions from the installation guide: filter, coaxial RF cable, two mounting clamps, waterproof tape and PVC insulating tape. Source: RAKwireless installation guide._

### Installation, step by step

The installation guide lists three main steps — connect the cable to Port 1, attach the antenna to Port 2, then mount the filter outdoors — followed by weatherproofing, grounding and a checklist. The order below keeps those steps and adds the reasoning and the checkpoints that the guide implies but does not spell out.

#### Step 1 — Inspect and confirm the band before anything is connected

Read the frequency range printed on the lid and the label on the box, and confirm it matches the LoRaWAN plan of the gateway. This is the single most consequential check in the whole procedure: all seven variants look identical, and a 863–870 MHz filter on a US915 gateway does not merely "work less well" — it blocks the frequencies the gateway transmits and receives, producing very high VSWR at the gateway's output and little or no received signal. Record the variant (BPF0x), the printed range and the serial or box label in the commissioning record.

#### Step 2 — Connect the coaxial RF cable to Port 1

Connect the supplied coaxial RF cable to **Port 1** of the filter and tighten the connector securely. Hand-tighten the coupling nut, then nip it up a further small amount with a spanner on the connector flats if you have the right size; do not use pliers on the knurled barrel and do not allow the cable to twist as the nut seats. A cross-threaded or loose N connector is the most common cause of a filter that "does nothing".

![Connecting the supplied coaxial RF cable to Port 1 of the cavity band-pass filter](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/conect-to-coaxial-rf-cable.png)

_Step 1 of the installation guide: the coaxial RF cable is attached to Port 1. Source: RAKwireless installation guide._

#### Step 3 — Attach the antenna to Port 2

Connect the LoRa antenna to **Port 2** of the filter. The store FAQ confirms that the antenna may be threaded directly onto Port 2 for a compact installation that reduces cable runs, or connected through a coaxial extension if the antenna has to be positioned away from the gateway. For the latter case, the guide's own routing is the one to copy: antenna on Port 2, the supplied cable from Port 1 to the gateway, and the filter clamped to the pole just below the antenna.

![Attaching the LoRa antenna to Port 2 of the cavity band-pass filter](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/conect-to-antenna.png)

_Step 2 of the installation guide: the LoRa antenna is attached to Port 2. Source: RAKwireless installation guide._

After both RF connections are made, apply weatherproof sealing to **every exposed RF connection** — Port 1, Port 2 and the gateway's antenna port — following the procedure in the next section. The guide repeats this requirement after the filter is mounted, when the free end of the cable is connected to the gateway, and that joint needs sealing too.

#### Step 4 — Mount the filter for outdoor use

RAKwireless's mounting advice is short: correct mounting protects RF performance, wind, vibration and moisture ingress; mount the filter **slightly higher than the gateway** to simplify cable routing; keep the clamps tight so the unit cannot move in wind or vibration; and mount the filter **vertically upright** so the enclosure's sealing is maintained (the glands and seams are designed for water to run off, not to pool on a horizontal face). The guide also recommends anti-slip rubber pads or rust-proof washers between the clamp and the mounting bracket.

| Step | What to do                                                                                   | Figure                                                                                                          |
| ---- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| 4a   | Loosen the clamp screw by turning it counter-clockwise with a screwdriver                    | —                                                                                                               |
| 4b   | Pass the clamp through the slots in the filter's mounting bracket                            | [Clamp through the bracket](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/step2.png)  |
| 4c   | Wrap the clamp around the mounting pole, set the height and position, then tighten clockwise | [Filter secured to the pole](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/step4.png) |
| 4d   | Connect the free end of the cable from Port 1 to the gateway's LoRa antenna port             | —                                                                                                               |
| 4e   | Apply weatherproof sealing to the Port 1 / gateway connection as well                        | See the weatherproofing section below                                                                           |

Two installation details deserve emphasis. First, the filter weighs 1.5–3.6 kg depending on variant and hangs on two steel straps; route the coaxial cable with a drip loop and a little slack so its weight is carried by the cable clips and not by the connector. Second, the guide's instruction to mount the unit above the gateway is about water and cable routing: the filter is the highest point of the RF run, so any water that gets into the cable runs down and away from the connector rather than collecting in it. Do not mount the filter where it becomes the top of the mast with an unsupported antenna cantilevered off Port 2 unless the antenna's own weight and wind load are within the connector's tolerance; in that case use the coaxial extension and mount the antenna on its own bracket.

#### Step 5 — Bond the enclosure to earth

Connect a 10 AWG or thicker grounding wire from the ground pad to a verified earth ground point. This is treated as strongly recommended, and the checklist below makes it a pass/fail item. The next sections explain what it does and does not protect against.

#### Step 6 — Run the pre-power checklist

The installation guide's checklist is reproduced verbatim in substance below. Do not power the gateway until every line is true.

| Check                                              | Pass condition                                                                |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| Filter securely mounted                            | Straps tight, no movement when the enclosure is rocked by hand, unit vertical |
| RF cables properly tightened                       | Both ports and the gateway port hand-tight plus a nip; no cable twist         |
| Antenna connected correctly                        | On Port 2, band-correct, vertical                                             |
| Weatherproof sealing applied to outdoor connectors | PVC + self-amalgamating + PVC stack complete on all three joints              |
| Grounding cable installed securely                 | 10 AWG or thicker from the ground pad to a verified earth point               |
| Cable routing avoids excessive bending or tension  | Bend radius respected, drip loop present, weight supported                    |

### Weatherproofing the RF connectors

This is the part of the installation most often done badly, and RAKwireless gives an explicit four-step procedure for it. The materials are the two tapes in the box: **PVC insulating tape** for the first and last layers, and **self-amalgamating (waterproof) tape** in the middle, which fuses into a solid rubber sleeve when stretched and wrapped.

1. **Clean the connector surface** to remove dust, oil or moisture. A contaminated surface traps water against the metal and defeats the purpose of the wrap.
2. **Wrap a layer of PVC insulating tape with 50% overlap**, extending about 10 mm beyond the connector end. This first layer protects the finish and gives the self-amalgamating tape something to grip.
3. **Stretch the waterproof self-amalgamating tape to double its length**, then wrap **three layers with 50% overlap**. Hold firmly for a few seconds so the layers fuse. Stretching to double length is what activates the self-amalgamating property; wrapping it loose or unstretched produces a sleeve that will unwrap in the sun.
4. **Apply three final layers of PVC tape with 50% overlap**, covering both ends of the connector. This outer jacket protects the rubber from UV and abrasion.

| Step | Material                                                       | Turns / overlap       | Coverage                                            |
| ---- | -------------------------------------------------------------- | --------------------- | --------------------------------------------------- |
| 1    | Cleaner and cloth                                              | —                     | Remove dust, oil and moisture                       |
| 2    | PVC insulating tape                                            | 50% overlap           | Extend about 10 mm past the connector end           |
| 3    | Self-amalgamating waterproof tape (stretched to double length) | 3 layers, 50% overlap | Full connector plus the lead-in to the cable jacket |
| 4    | PVC insulating tape                                            | 3 layers, 50% overlap | Cover both ends of the wrapped section              |

![First PVC tape layer wrapped with 50 percent overlap around the RF connector](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/wrap-pvc.png)

_Step 2: the first PVC tape layer, 50% overlap, extending about 10 mm beyond the connector end. Source: RAKwireless installation guide._

![Self-amalgamating waterproof tape stretched to double length and wrapped in three layers](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/stretch-waterproof.png)

_Step 3: self-amalgamating tape stretched to double its length and applied in three layers with 50% overlap, then held firmly for a few seconds. Source: RAKwireless installation guide._

![Final three layers of PVC tape covering both ends of the connector](https://images.docs.rakwireless.com/accessories/cavity-band-pass-filter/wrap-pvc-agian.png)

_Step 4: three final layers of PVC tape covering both ends of the connector. Source: RAKwireless installation guide._

Practical notes that follow from the procedure: wrap on a dry day and in dry conditions, since a layer applied over moisture seals the moisture in; wrap uphill so that each successive turn sheds water; do not leave the connector's coupling nut free to rotate under the tape; and remember that a connector that has been sealed once and then disturbed must be cleaned and re-sealed from step 1. The same procedure is used for the gateway's own antenna port, which is the joint people forget.

### Grounding, surge protection and lightning safety

The datasheet lists the ground pad as "provides connection to earth ground for ESD and surge protection. Strongly recommended." The installation guide's lightning section is equally direct: outdoor gateways and connected RF accessories are exposed to lightning-induced surges, and bonding the filter significantly reduces the risk of surge damage to the gateway and the infrastructure behind it. Connect a **10 AWG or thicker** grounding wire from the ground pad to a verified earth ground point. The guide also warns that lightning strikes generate powerful electrical surges and that the warranty does not cover damage caused by lightning strikes or other natural events.

The store FAQ goes one step further and draws the distinction that the installation guide leaves out: grounding reduces static build-up and improves ESD safety, but **grounding alone does not protect against lightning strikes**. For lightning protection, a dedicated lightning arrestor should be installed in the antenna and RF chain. Read together, the two sources give the correct picture:

| Protection layer                                           | What it does                                                                               | What it does not do                                                |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Ground pad + 10 AWG bond to earth                          | Bleeds static charge, gives ESD and induced-surge currents a defined path, improves safety | Will not survive a direct or near-direct strike on its own         |
| Dedicated RF lightning arrestor in the chain               | Shunts surge energy on the coax to earth                                                   | Does not replace building bonding or a lightning protection system |
| Mast/roof bonding and a proper lightning protection design | Diverts strike current around the structure                                                | Outside the scope of this accessory                                |
| Warranty                                                   | —                                                                                          | Explicitly excludes lightning and other natural-event damage       |

Engineering notes: keep the ground bond short, direct and down-hill where possible, and bond it to the same earth reference as the building's protective earth and the mast bond so that no potential difference exists between the coax shield, the filter body and the gateway chassis. Do not use the filter's ground stud as the only earth point for the mast or the antenna. In a domestic or commercial installation, the earth point and the wire sizing should follow the local electrical code; if a lightning protection system exists on the building, bond to it rather than to a separate rod. And if a storm is forecast, the safest step is still to disconnect the antenna lead indoors where that can be done safely.

### Insertion loss, cascaded filters and the link budget

The filter's cost is its insertion loss. Every number in the "Insertion loss" column is a _worst-case_ figure (the datasheet writes it as "< 2.5 dB", for example, meaning "no more than 2.5 dB in the pass band"), and it applies in both directions: the uplink from node to gateway and the downlink from gateway to node both pass through the filter at the gateway.

| Variant             | Worst-case insertion loss | Fraction of power that reaches the receiver | Free-space range factor (n = 2) | Urban range factor (n = 3) |
| ------------------- | ------------------------- | ------------------------------------------- | ------------------------------- | -------------------------- |
| BPF05               | < 2.0 dB                  | 63%                                         | × 0.79                          | × 0.86                     |
| BPF01, BPF03, BPF06 | < 2.5 dB                  | 56%                                         | × 0.75                          | × 0.83                     |
| BPF07               | < 2.6 dB                  | 55%                                         | × 0.74                          | × 0.82                     |
| BPF08               | < 2.85 dB                 | 52%                                         | × 0.72                          | × 0.80                     |
| BPF04               | < 3.2 dB                  | 48%                                         | × 0.69                          | × 0.78                     |

The range factors are the textbook consequence of the inverse-square (or log-distance) law and are shown to make the trade-off concrete, not as a promise: with path-loss exponent _n_, losing Δ dB reduces range by the factor 10^(−Δ/10n). In free space (n = 2) a 2.5 dB loss is 10^(−0.125) = 0.75, i.e. about 25% less radius; in a cluttered urban channel (n = 3) the same loss costs only about 18% of radius. The power column is simply 10^(−Δ/10): a 2.5 dB loss removes 44% of the received power.

#### A worked link-budget example

Take a European EU868 link with a node transmitting 14 dBm into a 2 dBi antenna, a gateway with a 5.8 dBi antenna, 3 m of coaxial cable with 0.5 dB of loss, and a BPF03 filter at its worst case of 2.5 dB. Use free-space loss at 868 MHz for a 1 km path: 32.44 + 20 log₁₀(868) + 20 log₁₀(1) = 32.44 + 58.77 = 91.2 dB.

| Term                          | Without filter            | With BPF03    |
| ----------------------------- | ------------------------- | ------------- |
| Node EIRP                     | 14 dBm + 2 dBi = 16.0 dBm | 16.0 dBm      |
| Path loss at 1 km, 868 MHz    | −91.2 dB                  | −91.2 dB      |
| Gateway antenna gain          | +5.8 dBi                  | +5.8 dBi      |
| Coaxial loss                  | −0.5 dB                   | −0.5 dB       |
| Band-pass filter              | 0 dB                      | −2.5 dB       |
| Received power at the gateway | **−69.9 dBm**             | **−72.4 dBm** |

The filter costs 2.5 dB of received signal. In exchange it attenuates an out-of-band blocker at 791–821 MHz (a European LTE 800 downlink, which lies inside BPF03's 0–860 MHz stop band) by at least 70 dB, and one at 1800 MHz (inside the 873–4000 MHz stop band) by at least 70 dB as well. A blocker that arrived at −40 dBm and was driving the front end into compression now arrives at −110 dBm, below the thermal noise floor of the receiver. Whether the trade pays is therefore a measurement question: if the site has an out-of-band problem, the recovered sensitivity is worth far more than 2.5 dB; if it does not, the 2.5 dB is a pure loss.

Two further consequences are worth stating because they are easy to miss. First, a passive loss in front of the receiver adds directly to the system noise figure: a gateway with a 3 dB noise figure becomes roughly a 5.5 dB noise figure with a 2.5 dB filter in front of it. That is the same 2.5 dB, seen from the sensitivity side. Second, the filter also reduces the gateway's _transmitted_ power: a gateway radio set to 14 dBm with 5.8 dBi of antenna gain and 0.5 dB of cable would radiate 19.3 dBm EIRP, and radiates 16.8 dBm EIRP with the filter. Regulatory EIRP planning must include the filter loss (and the antenna gain) on the downlink as well as the uplink.

#### Two filters in series

The store FAQ states that in extreme interference environments two filters may be used in series, with the warning that each adds a small insertion loss. Arithmetically, two BPF03 units in series would present about 5 dB of worst-case insertion loss and, if the rejection simply added, 140 dB — but real cascaded filters do not reach the arithmetic sum, because leakage across connectors, gaskets and cable shields sets a floor well above that. The datasheet publishes no cascaded figure, so treat two-in-series as a field expedient for a measured, stubborn blocker, not as a specified configuration: add the insertion losses to the link budget and verify the improvement on the network server before leaving it installed.

#### One filter per RF path: the 8-channel and 16-channel statement

The store listing adds a purchasing rule that the datasheet does not repeat: "the 8-channel gateway version requires one band-pass filter, and the 16-channel gateway version requires two band-pass filters." The logic is that a filter protects one RF path; a gateway with two independent antenna ports or two receive chains needs a filter on each. That is sound RF practice, but the statement is store-only — confirm the antenna port count of your specific gateway model and order accordingly, and budget the second filter's insertion loss on that path.

#### VSWR and mismatch

The filter's pass-band VSWR is specified as **< 1.25** at both ports. Converting: a VSWR of 1.25 corresponds to a reflection coefficient of 0.111, a return loss of about 19 dB and a worst-case mismatch loss of only 0.05 dB — negligible against a 2–3 dB insertion loss. In other words, the filter's impedance is well matched and does not itself create standing waves. If you measure a high VSWR (say above 2:1) at the gateway port with the filter installed, the cause is far more likely to be a wrong-band filter, a damaged cable, an unseated connector, water in a joint or an antenna fault than the filter's own match.

### Gateway compatibility and where the filter sits in the chain

RAKwireless publishes a compatibility list of gateways on which the filter is a direct fit, and adds that it also suits other gateways with N-Female RF connectors. The list in the overview and datasheet is the same in both places; the store version adds one status word that the documentation does not.

| Gateway                                    | Status in the official documentation | Status in the store listing | Notes                                                                                        |
| ------------------------------------------ | ------------------------------------ | --------------------------- | -------------------------------------------------------------------------------------------- |
| WisGate Edge Pro RAK7289V2 / RAK7289CV2    | Compatible                           | Compatible                  | 8- and 16-channel outdoor gateway; the store's one-filter-per-8-channel note applies here    |
| WisGate Edge Prime RAK7240V2 / RAK7240CV2  | Compatible                           | Compatible                  |                                                                                              |
| WisGate Connect RAK7393                    | Listed as compatible                 | Listed with "(coming soon)" | The status is inconsistent between the two sources; confirm the antenna port before ordering |
| Other gateways with N-Female RF connectors | Compatible                           | Compatible                  | Match the filter band to the gateway's regional plan                                         |

The filter is gateway-agnostic in the sense that it does not care about the gateway's firmware, packet forwarder or network server: it is an analogue component on the antenna feed. What it does care about is the **band**, the **connector type** and the **port count**. On an indoor gateway the same filter can be used, but the documented deployment environment is outdoor and the grounding advice assumes an outdoor installation.

Three topology notes:

* **Gateway with one antenna port.** Gateway → coax jumper (supplied) → Port 1 of the filter; Port 2 → antenna. That is the documented chain and the simplest way to think about it: the filter is simply the first thing the antenna sees.
* **Gateway with two antenna ports.** Treat each port as its own RF path. The store's one-filter-per-8-channel rule implies a filter per path; the second filter's insertion loss must be added to that path's budget.
* **Antenna mounted directly on the filter.** The store FAQ confirms this compact arrangement is allowed (antenna threading onto Port 2), which removes the need for the antenna cable. It is the best option for a short mast where the antenna can sit upright directly on the filter's Port 2, but remember the filter's weight then hangs from the antenna connector or vice versa, so the bracket must carry both.

### Commissioning and verification

There is nothing to flash, plug in or configure in the filter — the only way to verify it is to verify the RF path around it. Do the verification in this order; the before/after comparison is what tells you whether the filter is earning its 2–3 dB of insertion loss.

#### Step 1 — Record a baseline before the filter goes in

Log in to the network server (or the gateway's own statistics) and record, for a set of fixed nodes at different distances and a period of at least 24 hours: uplink count per node, packet loss or CRC-error rate, the distribution of RSSI and SNR per node, and the gateway's reported noise floor or "noise level" if its concentrator exposes one. If you have a spectrum analyser or a gateway that reports raw spectrum, capture the spectrum at the antenna port with the antenna disconnected; a high floor rising toward an LTE band is the signature that a filter will help.

#### Step 2 — Install and re-measure

After the filter is installed, let the same nodes run for a comparable period and repeat the measurements. Interpret them against the insertion loss:

| Observation after installation                                          | Interpretation                                                                                         | Action                                                              |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| RSSI lower by about 2–3 dB and SNR/packet delivery better               | Filter is working as designed: you paid the insertion loss and got blocker rejection back              | Leave it in place; record the result                                |
| RSSI lower by about 2–3 dB and packet delivery unchanged                | The site did not have an out-of-band problem                                                           | Optional: keep for future-proofing, or remove to recover the 2–3 dB |
| RSSI lower by much more than the variant's insertion loss (say 8–10 dB) | Something else is wrong: wrong-band filter, loose or cross-threaded connector, damaged cable, adapters | Check the label, reseat and inspect the joints, measure the chain   |
| Packet delivery unchanged and the noise floor unchanged                 | Interference is inside the pass band, or there was no interference                                     | A cavity filter cannot help; investigate co-channel sources         |
| Noise floor lower but packets still lost                                | Blocker in the transition region, or the problem is not RF (network server, gateway backhaul)          | Re-check the blocker frequency against the stop-band table          |

#### Step 3 — Optional bench or field measurement

With a vector analyser or a signal generator and a power meter, an installed filter can be characterised directly: measure S21 in the pass band and confirm it agrees with the variant's insertion-loss limit (for example < 2.5 dB for BPF03), then measure S21 at a stop-band frequency (for example 800 MHz or 1800 MHz for BPF03) and confirm the rejection claim. Note that a two-port measurement includes the test leads' own loss and any adapters: calibrate or de-embed them, because 2.5 dB is easily eaten by a pair of test jumpers.

#### Step 4 — Complete the record

A commissioning record for this accessory is short but worth keeping with the gateway documentation: date, site, gateway model, filter variant and printed band, cable type and length, measured before/after metrics, grounding point used, lightning arrestor fitted or not, and photographs of the sealed connectors before taping and after wrapping.

### Troubleshooting

| Symptom                                                    | Likely cause                                                                                                     | Check                                                                                                                         | Fix                                                                                                                              |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Gateway hears nothing at all after installing the filter   | Wrong-band filter (most likely), or a port connected to the wrong side, or a cable not seating                   | Compare the frequency printed on the lid with the regional plan; confirm Port 1 → gateway and Port 2 → antenna                | Fit the correct variant                                                                                                          |
| Received signal is 8–15 dB weaker than before              | Loose or cross-threaded N connector; damaged or wrong cable; extra adapters; water in a joint                    | Inspect each joint, count adapters (each adds loss), measure the cable, check for moisture                                    | Reseat or replace the jumper; remove unnecessary adapters; re-seal                                                               |
| No improvement in packet loss                              | The interference is in-band (another LoRa source on the same channels), or the blocker is in a transition region | Compare the blocker's frequency with the stop-band table; check whether the gateway is being hit by a co-located LoRa gateway | Address the in-band source; the filter cannot reject it                                                                          |
| Noise floor drops but the weakest nodes are still marginal | The 2–3 dB insertion loss consumed the margin the filter's benefit could not return                              | Compare before/after RSSI at the edge                                                                                         | Improve antenna height/gain or shorten the coax; consider a lower-loss variant (BPF05 has the lowest insertion loss at < 2.0 dB) |
| VSWR or return-loss alarm high at the gateway              | Wrong band, water ingress, damaged connector, antenna fault                                                      | Measure the chain with an analyser; inspect the joints                                                                        | Correct the fault; then re-check                                                                                                 |
| Water or corrosion inside a connector                      | Sealing skipped or applied over a wet joint; cable routed so water runs into the joint                           | Open, clean, dry, re-seal using the four-step procedure; add a drip loop                                                      | Re-do the weatherproofing                                                                                                        |
| Filter body loose or vibrating on the mast                 | Straps not tight or wrong pole diameter; wind load on the filter and antenna                                     | Check strap tightness; confirm the pole is within the 40–135 mm strap range                                                   | Tighten or re-mount; use anti-slip pads or rust-proof washers as recommended                                                     |
| Filter rusting at the ground screw or connector            | Galvanic corrosion with a dissimilar metal or a copper-only bond                                                 | Check the grounding wire and terminal material                                                                                | Use a compatible terminal, clean and re-seal                                                                                     |
| A second filter in series gave almost no extra rejection   | Cascaded filters do not add perfectly; the leakage floor limits practical rejection                              | Measure before and after                                                                                                      | Treat two-in-series as a field expedient only                                                                                    |
| Nothing improves for a 433 MHz link                        | No 433 MHz variant exists                                                                                        | —                                                                                                                             | The filter is not available for that band                                                                                        |

### Frequently asked questions

**Do I need to power, configure or update the RAK915282?** No. It is a passive analogue filter with no power input, no firmware, no configuration software and no LoRaWAN credentials. Nothing appears in the network server and there is no LED to watch.

**Which variant do I need for my region?** Match the filter's pass band to your country's LoRaWAN regional plan: BPF03 for EU868/RU864 (863–870 MHz), BPF04 for IN865 (865–867 MHz), BPF05 for US915 (902–928 MHz), BPF07 for AU915/AS923-1 (915–928 MHz), BPF06 for AS923-3/AS923-4 (915–921 MHz), BPF08 for AS923-2/KR920 (920–925 MHz) and BPF01 for CN470 (470–510 MHz). Then check the printed label on the unit you received.

**Will the filter reduce my LoRaWAN range?** It reduces the received signal by its insertion loss — 2.0 dB for BPF05, 2.5–2.6 dB for BPF01/BPF03/BPF06/BPF07, 2.85 dB for BPF08 and 3.2 dB for BPF04. In free space that is roughly a 20–30% reduction in radius; in cluttered urban channels the effect is smaller. Whether range improves in practice depends on whether out-of-band interference was limiting the link. Note that the store's blanket statement that insertion loss is "less than 2.5 dB" is only true for five of the seven variants.

**Can I use the filter with a RAK7289V2, RAK7240V2 or RAK7393?** Yes — those three are the gateways RAKwireless lists as compatible (the store still marks the RAK7393 as "coming soon", so confirm before ordering). Any other gateway with an N-Female antenna connector is also suitable if the band matches.

**Can I use two filters in series?** The store FAQ says yes, in extreme interference environments, with the caveat that each filter adds insertion loss. There is no published cascaded specification, so add the losses to your link budget and verify on the network server.

**Does an 8-channel gateway need one filter and a 16-channel gateway two?** That is the store's statement: one filter for the 8-channel version, two for the 16-channel version. It is not in the datasheet. In practice the rule is "one filter per RF path"; confirm the number of antenna ports or RF chains on your gateway.

**Do I have to ground the filter?** The datasheet says the ground pad connection is "strongly recommended" for ESD and surge protection, and the installation guide gives the practical step: a 10 AWG or thicker wire from the ground pad to a verified earth ground point. Follow local electrical code for the earth point.

**Does grounding protect the gateway from lightning?** No. The store FAQ is explicit that grounding alone does not protect against lightning strikes and that a dedicated lightning arrestor should be installed as part of the antenna and RF chain. The warranty excludes lightning and other natural-event damage.

**Can the antenna be mounted directly on the filter?** Yes, the store FAQ confirms it: threading the antenna directly onto Port 2 gives a compact arrangement with no antenna cable, and a coaxial extension can be used when the antenna needs to be further from the gateway.

**Which port goes to the gateway?** Port 1 (the connector next to the ground pad) goes to the gateway via the supplied coaxial cable; Port 2 goes to the antenna. The filter is reciprocal, but keeping to the documented direction keeps the ground bond on the gateway side.

**How do I know which band version I have?** The frequency range is printed on the enclosure (for example "863-870MHz") and the datasheet says the range is specified on the product label; check the sticker to confirm the model.

**Does the filter work indoors, or only outdoors?** It works anywhere as a passive part, but it is specified for outdoor deployment with an IP67 aluminium enclosure and −40 to +65 °C operating range. The installation guide's grounding and weatherproofing steps assume outdoor use.

**Is there a 433 MHz or 2.4 GHz version?** No 433 MHz filter is published in the variant matrix (even though RAK's 5.8 dBi antenna is sold in a 433 MHz option). The BPF01 upper stop band is specified only to 2000 MHz, so 2.4 GHz rejection is not covered by any published figure.

**Does the filter pass DC to an active antenna?** Nothing in the documentation describes a DC path or a bias-tee feed, so do not assume one: use it with a passive antenna, and seek written confirmation from RAKwireless before putting it in front of an active antenna or an inline amplifier.

**Will the filter improve SNR as well as RSSI?** It cannot improve the SNR of a clean signal, but it removes out-of-band noise that was raising the receiver's effective noise floor, which is exactly what shows up as improved SNR and packet delivery in an interference-limited site.

**Why can't I find a BPF02?** The published matrix starts at BPF01 and continues BPF03 to BPF08. No BPF02 appears in the datasheet or the store, and no 433 MHz variant is published. Treat the gap as real and do not order a "BPF02" by assumption.

**Can I get a custom band?** The store invites enquiries for custom frequency bands or special configurations at `inquiry@rakwireless.com`.

### Downloads and technical documents

| Resource                                                                                                                      | What it is for                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [Product overview](https://docs.rakwireless.com/product-categories/accessories/cavity-band-pass-filter/overview/)             | Features, use cases, gateway compatibility list                                              |
| [Datasheet](https://docs.rakwireless.com/product-categories/accessories/cavity-band-pass-filter/datasheet/)                   | Variant matrix, stop-band and electrical tables, mechanical data, frequency-response figures |
| [Installation guide](https://docs.rakwireless.com/product-categories/accessories/cavity-band-pass-filter/installation-guide/) | Package contents, mounting steps, weatherproofing, grounding, checklist                      |
| [Manufacturer product page](https://store.rakwireless.com/products/outdoor-cavity-band-pass-filter-lorawan)                   | Ordering the band option, store FAQ, pricing (bot-protected; no price is relied on here)     |
| [Frequency-response figures](https://docs.rakwireless.com/product-categories/accessories/cavity-band-pass-filter/datasheet/)  | Typical 470–510, 863–870, 865–867, 902–928, 915–921, 915–928 and 920–925 MHz curves          |
| [LoRa Alliance: LoRaWAN for developers](https://lora-alliance.org/lorawan-for-developers)                                     | Regional parameters — which band plan applies in each country                                |
| [RAKwireless documentation centre](https://docs.rakwireless.com/)                                                             | Gateway and accessory documentation                                                          |
| [RAKwireless forum](https://forum.rakwireless.com/)                                                                           | Community support, installation experience                                                   |
| [RAKwireless contact](https://www.rakwireless.com/en-us/contact-us)                                                           | Custom band enquiries, compatibility confirmation                                            |

### References and validation

This guide was assembled from RAKwireless's official **product overview**, **datasheet**, **installation guide** and **store product listing** for the RAK Outdoor Cavity Band-Pass Filter, together with the LoRa Alliance developer page for regional-band naming. No RAK915282 filter was handled, powered (there is no power), mounted, sealed, grounded or measured for this review; the link-budget, range-factor, power-fraction and VSWR-to-return-loss arithmetic was computed locally and is shown step by step so it can be re-checked.

Source comparison found the following inconsistencies, each scoped above rather than silently reconciled: the datasheet summary table gives BPF03 rejection as >75 dB while the detailed BPF03 table and the store table give >70 dB; the store's feature bullets say insertion loss is "less than 2.5 dB" although BPF04 is <3.2 dB and BPF08 <2.85 dB, and the overview's "2.0 to 3.2 dB" range is the accurate summary; the store headline says "70–80 dB OOB rejection" while the datasheet summary says ">75 dB"; the installation guide's lightning-protection section describes only grounding, whereas the store FAQ states that a dedicated lightning arrestor is required in addition; the store's one-filter-per-8-channel and two-per-16-channel rule is not in the datasheet; the store marks the RAK7393 as "coming soon" while the overview and datasheet list it as compatible; the store's option label adds "partial AS923-1" to the 920–925 MHz variant, which the datasheet does not mention; BPF02 is absent from the published matrix; the datasheet's packing dimension is marked "(double unit)" without explaining whether the carton holds one or two filters; and the BPF01 upper stop band is specified only to 2000 MHz while all other variants are specified to 4000 MHz. The insertion-loss figures are worst-case limits from the datasheet tables, not measured units.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK2470 WisNode Bridge Serial Prime](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md)
