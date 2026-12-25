---
description: >-
  PoE backup UPS for RAK Edge Gateways: procurement and deployment guide for the
  RAK7268V2, RAK7289V2 and RAK7240V2 family, store-listing claims, battery
  runtime limits, PoE budgeting, installation, fai
keywords:
  - PoE backup UPS RAK
  - RAK Edge Gateway UPS
  - PoE UPS RAK7268V2
  - PoE UPS RAK7289V2
  - PoE UPS RAK7240V2
  - 670-920419
  - RAK PoE injector UPS
  - gateway battery backup
  - 48V PoE UPS
  - UPS PoE-03
  - PoE power backup
  - LoRaWAN gateway UPS
  - power outage gateway
  - edge gateway power continuity
  - PoE budget calculation
  - outdoor gateway backup power
---

# PoE Backup UPS for RAK Edge Gateways: Compatibility, Sizing and Failover Testing

{% hint style="info" %}
**Exact listing and identity warning:** The workbook row identifies an **EXP-Tech PoE backup UPS for RAK Edge Gateways**, SKU **670-920419**, listed at **€39 excluding VAT**, not a RAKwireless part number. No dedicated RAKwireless datasheet or manual for that retailer SKU was located. A RAKwireless Store page titled **“PoE backup UPS for RAK Edge Gateway with PoE output”** lists compatibility with **RAK7268V2, RAK7289V2 and RAK7240V2**, but the body text calls the item **“POE-03 Mini UPS.”** That conflicts with the separate **UPS PoE-03** listing documented elsewhere. Confirm the manufacturer label, box contents, battery capacity, connector set and model number before treating this as a UPS PoE-03 variant or specifying it for a project. Values not stated in the reviewed sources are marked **not stated in reviewed source**.
{% endhint %}

### What this product is — and what it is not

This is a compact indoor backup-power accessory intended to sit between mains power and a RAK Edge gateway. In the intended topology, mains AC charges an internal battery while the gateway is powered from a 48 V PoE port or a lower-voltage DC barrel output. When mains fails, the battery supplies the gateway so the LoRaWAN gateway, its network connection and its power source can ride through a short outage.

It is **not** a solar charge controller, a 230 V AC inverter, a generator transfer switch, an outdoor enclosure, a gateway or a network server. It does not create a LoRaWAN backhaul, guarantee an internet connection during an outage, protect a PoE path from lightning by itself, or keep a cellular tower online when the mobile network also loses power. It is also not automatically identical to the UPS PoE-03 page, even where a store description uses similar language.

![PoE backup UPS for RAK Edge Gateways, EXP-Tech product view](https://exp-tech.de/cdn/shop/files/poe-edge-3.webp?v=1749031489)

_EXP-Tech retailer image for the PoE backup UPS for RAK Edge Gateway. The unit is an indoor inline power accessory; confirm the shipped connector set against your gateway's exact power input. Source: EXP-Tech listing._

![RAKwireless Store view of the PoE backup UPS for RAK Edge Gateways](https://store.rakwireless.com/cdn/shop/files/poeedge1_1200x1200.png?v=1689141418)

_RAKwireless Store product image. The listing title names the PoE backup UPS, while the page body uses the name “POE-03 Mini UPS.” Confirm the actual model printed on the unit before procurement. Source: RAKwireless Store listing._

### Which gateway and power path fit this UPS

| Gateway family                     | Typical input described in reviewed sources | UPS output path to verify                                                          | Key site question                                                               |
| ---------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| RAK7268V2 / RAK7268 series         | PoE 802.3af or 12 V DC depending on variant | 48 V PoE or 9–12 V DC barrel, subject to the exact model                           | Which input does your unit use, and does the UPS include the right plug?        |
| RAK7289V2 / RAK7289 series         | PoE or DC input depending on configuration  | 48 V PoE output from the UPS; store text mentions surge protection for this family | Is the gateway outdoors, and is the UPS installed indoors before the PoE run?   |
| RAK7240V2                          | PoE gateway                                 | 48 V PoE output                                                                    | Does the PoE standard and power budget match the gateway and any attached load? |
| Other RAK gateways                 | Not confirmed by the reviewed sources       | Not stated in reviewed source                                                      | Do not assume compatibility without a connector and voltage check               |
| RAK2560 Sensor Hub or small sensor | 12 V DC typically used for specific kits    | 9–12 V DC barrel may be physically similar                                         | Check polarity, plug dimensions, current demand and over-voltage tolerance      |

### Official specifications versus retailer-only claims

No official RAKwireless datasheet was located for the exact retailer SKU. The table therefore separates the workbook listing, the RAK Store page and values that cannot be verified.

| Parameter              | Reviewed source and claim                                                                          | Status / procurement note                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Retailer SKU           | 670-920419, EXP-Tech                                                                               | Retailer identifier only; not evidence of RAK model number               |
| Retailer price         | €39 excluding VAT                                                                                  | Snapshot from workbook row; confirm current price and VAT treatment      |
| RAK Store title        | PoE backup UPS for RAK Edge Gateway with PoE output                                                | Store-only descriptive title                                             |
| Store body name        | POE-03 Mini UPS                                                                                    | Conflicts with the separately documented UPS PoE-03; verify label        |
| Listed compatibility   | RAK7268V2, RAK7289V2, RAK7240V2                                                                    | Store claim; confirm exact variant and connector                         |
| PoE output             | 48 V DC, 0.23 A                                                                                    | Store-listing claim; equals about 11.04 W nominal                        |
| Barrel output 1        | 9–12 V DC, 3 A                                                                                     | Store-listing claim; nominal range, not a guaranteed regulated tolerance |
| Barrel output 2        | 5 V DC, 1.5 A                                                                                      | Store-listing claim                                                      |
| AC charging input      | 110–240 V AC                                                                                       | Store-listing claim; confirm plug and local approval                     |
| Battery capacity       | “Up to 2 hours during a power outage”                                                              | Store claim without load, battery age or temperature condition           |
| Battery chemistry / Wh | Not stated in reviewed source                                                                      | Ask for a datasheet and shipping declaration                             |
| Battery protection     | Over-charge, over-discharge, over-current, short circuit                                           | Store-listing claim                                                      |
| Dimensions / weight    | Not stated in reviewed source                                                                      | Confirm enclosure and mounting clearance                                 |
| Operating temperature  | Not stated in reviewed source                                                                      | Indoor use is implied by the class and store context; verify             |
| Ingress protection     | Not stated in reviewed source                                                                      | Do not install in rain, condensation or a flooded cabinet                |
| Surge protection       | Store text mentions a signal/lightning protection option for RAK7289V2 or RAK7240V2 configurations | Verify whether it is included, bundled or separate                       |

A 48 V × 0.23 A output is only **11.04 W** at nominal voltage. Many LoRaWAN gateways draw a few watts, so this can be plausible, but it cannot be assumed to power a gateway plus a high-power radio, heater, cellular modem at peak transmit or an attached PoE device. Check the gateway's actual input voltage, peak current and PoE class before sizing.

### Package contents and questions to ask the seller

The reviewed pages do not publish a complete packing list. Obtain written confirmation of every item below before ordering:

* Exact UPS model printed on the enclosure and the manufacturer's datasheet.
* Internal battery chemistry, nominal voltage, capacity in Ah or Wh and whether the battery is replaceable.
* AC inlet type and regional plug; confirm whether the price includes the plug for your country.
* 48 V PoE output connector and PoE pinout; confirm whether it is passive or 802.3af/at-compatible.
* 9–12 V DC barrel output plug sizes, polarity and whether the output voltage is fixed or selectable.
* 5 V output plug size and current limit.
* Cable lengths, mounting ears or brackets and any status LEDs or switches.
* Surge-protection module or grounding lead, especially for RAK7289V2 or RAK7240V2.
* Certification documents, battery transport documents and warranty terms.
* Whether the unit supports pass-through operation with mains present and seamless or interrupted failover.

### Power budgeting

Start from measured load rather than the label on the gateway box. A simple conservative calculation is:

`Runtime (hours) = usable battery energy (Wh) × inverter/converter efficiency ÷ average gateway load (W)`.

Because the UPS battery Wh and DC-DC efficiency are not published in the reviewed source, an exact runtime cannot be calculated. Work backwards instead. Suppose a gateway draws 4 W average and the required ride-through is 2 hours. Required usable energy is `4 × 2 = 8 Wh`. If a hypothetical battery provides 20 Wh and the converter is 85% efficient, the theoretical runtime is `20 × 0.85 ÷ 4 = 4.25 hours`; allowing 20% ageing margin gives about 3.4 hours. This is an example calculation, not a specification for this product.

For the nominal PoE port, `48 V × 0.23 A = 11.04 W` is the maximum advertised output power. If the gateway and its Ethernet link draw 5 W, the port has roughly 6 W of headroom in theory; cable loss and conversion losses reduce that. For the 12 V barrel output, `12 V × 3 A = 36 W` is the stated maximum; this is a port rating, not a promise that the battery can sustain 36 W for two hours. The 5 V port is rated 1.5 A, or 7.5 W. Never combine the maximum outputs and assume the battery can supply all three continuously; the shared battery limit is not stated.

### PoE fundamentals: standards, classes and what a “PoE output” means

Power over Ethernet is not one thing. Before connecting the backup UPS to a gateway it is worth knowing which of the following the UPS actually implements, because the review sources only say that the unit has a PoE output and “uses PoE for power.”

| Variant               | How power is carried                                       | Nominal range | Typical use                                      |
| --------------------- | ---------------------------------------------------------- | ------------- | ------------------------------------------------ |
| IEEE 802.3af (Type 1) | Negotiated PoE over the data pairs, PSE limited to ≈15.4 W | 44–57 V DC    | Small access points, LoRaWAN gateways, IP phones |
| IEEE 802.3at (Type 2) | Negotiated PoE, PSE limited to ≈30 W                       | 50–57 V DC    | Pan/tilt cameras, dual-radio access points       |
| IEEE 802.3bt          | Negotiated PoE, up to ≈60 W or ≈90 W                       | 50–57 V DC    | High-power access points and small servers       |
| Passive PoE (48 V)    | 48 V applied permanently, no negotiation                   | 48 V          | Older WISP equipment, simple converters          |
| Passive PoE (24 V)    | 24 V applied permanently, no negotiation                   | 24 V          | Some camera and small gateway products           |
| PoE “in” and “out”    | A PD (powered device) port feeding a further device        | Depends       | Cascaded gateways or daisy-chained devices       |

The store listing's stated output, “48 V / 0.23 A,” works out to `48 × 0.23 = 11.04 W`. That is numerically close to the 802.3af Type 1 powered-device ceiling of about 12.95 W, but the listing does not state whether the port performs the IEEE detection signature handshake or applies 48 V unconditionally. This matters:

* An **802.3af/at gateway** expects a brief detection and classification sequence before power is applied. A passive 48 V source will normally still work electrically (most such gateways tolerate it), but the PoE controller's negotiation and protection features are bypassed.
* A **passive-PoE gateway** that expects 48 V always present may not be happy behind an active PoE port that only powers it after successful detection.
* A **non-PoE gateway** that happens to have an RJ45 port must never be connected to a 48 V PoE output. Doing so can damage the Ethernet magnetics.

Check three facts before connecting: the gateway's accepted input voltage range, its PoE class or standard, and the PoE pinout of the UPS port. If the seller cannot state the standard, treat the port as passive 48 V and connect only equipment that explicitly accepts 48 V on the pairs shown in the documentation. The RAK7268V2 family, for example, is widely documented as accepting PoE on the IEEE 802.3af 36–57 V range in its Ethernet-powered variants, but confirm the exact model's datasheet. If your gateway is powered from a 12 V DC barrel rather than PoE, use the UPS's 9–12 V output and ignore the PoE port entirely.

### Battery chemistry, cycle life and the meaning of “two hours”

The reviewed listing claims “up to 2 hours during a power outage”, with no stated load, battery chemistry, temperature or end-of-life condition. To interpret such a claim, know the three variables that dominate any battery-backed runtime.

1. **Load power.** Runtime is approximately `usable energy (Wh) ÷ average load (W)`. A gateway drawing a constant 4 W is a very different duty from one that draws 1.5 W idle and 8 W whenever its LoRa radio or LTE modem transmits.
2. **Depth of discharge and converter efficiency.** Lithium cells are typically rated for a defined depth-of-discharge window and the DC-DC stage is perhaps 85–95% efficient. A common conservative planning rule is to use only 70–80% of nameplate energy and 85% conversion efficiency.
3. **Age and temperature.** A lithium-ion battery commonly loses 20% of capacity before it is considered at end of life, and cold reduces accessible capacity further. A UPS that runs for two hours when new may run for 90 minutes after two years.

A worked example with invented battery values makes the arithmetic explicit. Suppose the unit contained a 20 Wh (`5.4 Ah × 3.7 V`) lithium-ion cell, the DC-DC converter were 88% efficient and the gateway averaged 3 W. Then `Runtime = 20 × 0.88 ÷ 3 ≈ 5.9 hours` at full nameplate energy, or about `4.7 hours` after applying a 20% ageing margin. At a 6 W average load the same unit would last about 2.3 hours. That is why the manufacturer's two-hour figure can be simultaneously honest and useless: it depends entirely on what is plugged in. The reviewed sources do not state the Wh rating, so this example is illustrative only; ask the seller for the cell capacity before relying on any runtime number.

Battery chemistry also decides where the unit may live and how it must be disposed of. Sealed lead-acid designs are heavy and prefer partial discharge; lithium-ion designs are lighter but require charge-management and thermal protection; LiFePO4 is more stable but still needs a properly matched charger. The store description lists over-charge, over-discharge, over-current and short-circuit protection, which suggests a managed lithium chemistry, but the exact chemistry is not stated. Keep the unit out of sealed cabinets where venting or heat could accumulate, and return the battery to a hazardous-waste or battery-recycling stream at end of life.

### What actually happens during a mains outage

A backup UPS does not make an outage invisible. It changes which parts of the system stay up. Model the whole chain and decide which elements the UPS is expected to carry.

| Element                           | On this UPS?                    | What happens when mains fails                                            |
| --------------------------------- | ------------------------------- | ------------------------------------------------------------------------ |
| LoRaWAN gateway radio             | Yes, if powered through the UPS | Keeps receiving LoRaWAN frames while the battery lasts                   |
| Gateway CPU and Ethernet PHY      | Yes, same supply                | Continues to run and log                                                 |
| Ethernet switch / PoE injector    | Usually no                      | Unless separately backed up, the upstream link is lost immediately       |
| Router, fibre ONT, cellular modem | Usually no                      | Backhaul is lost even if the gateway is alive                            |
| Network server or cloud           | Remote                          | Not affected by the site outage, but unreachable through a dead backhaul |
| Cellular tower                    | Remote                          | May or may not have its own battery/gen-set                              |

So a gateway-only UPS gives you continuity of the _radio access network_, not of the _service_. In many LoRaWAN architectures this is still valuable: an end device's uplinks may be received and buffered, or the gateway may simply continue serving and resume forwarding once the backhaul returns. But do not promise “the network stays up” on the strength of a gateway UPS alone. Survey the site's whole power chain—switch, router, ONT, PoE injector—and either put the complete chain on an appropriately sized UPS or document clearly that only the gateway is protected.

There is a second nuance: failover quality. Some inline UPS units are always-on converters that simply switch their DC source between mains-derived power and the battery with no interruption. Others have a brief break while a relay swaps over. The reviewed listing does not state which architecture is used. A gateway typically boots in tens of seconds, so a short break means a restart and a brief loss of service; check the actual behaviour during the outage test described later.

### Installation sequence

#### Step 1 — Record the existing power path

Photograph the gateway power supply, PoE injector, Ethernet run, mains outlet and any surge protector. Note the gateway input voltage, PoE standard, plug type and average/peak current if measurable. Mark which cable is mains and which is low-voltage DC or PoE. Do not work on powered connectors.

#### Step 2 — Choose a dry, ventilated indoor location

Mount the UPS near the gateway's mains supply and upstream of the Ethernet/PoE run. Keep it away from water, steam, direct sun, heat sources and flammable material. Leave space for airflow and cable bends. Confirm that a battery fault or venting would not be blocked by a sealed cabinet. If the gateway is outdoors, the UPS should remain indoors or in a suitable protected equipment room, not inside the gateway's IP67 enclosure unless the manufacturer explicitly allows it.

#### Step 3 — Check voltage, polarity and connector compatibility

Use a multimeter to confirm the output voltage and polarity before connecting the gateway. Check the DC barrel plug diameter and centre polarity. Check the PoE pinout and whether the gateway expects active 802.3af or passive PoE. Do not connect a 48 V passive port to a device that expects 12 V. If a connector is loose or forced, stop and obtain the correct cable.

#### Step 4 — Connect in the correct order

With mains disconnected, connect the UPS output to the gateway and its Ethernet path as specified by the seller. Connect any included surge-protection module and protective earth exactly as described. Then plug the UPS into mains and confirm charging indication. Power on the gateway only after confirming the output voltage. Keep mains and low-voltage cables separated and strain-relieved.

#### Step 5 — Baseline with mains present

Record gateway boot time, link speed, LoRa channel activity, network-server connectivity and measured input voltage. Let the battery charge fully before the outage test. Confirm that the UPS does not overheat and that the gateway's power LED and Ethernet link remain stable.

#### Step 6 — Test the actual failover

If site policy permits, disconnect mains—not the low-voltage output—and measure:

* Time to gateway reboot, if any.
* Whether the network switch and backhaul remain powered; the UPS usually powers only the gateway, so the internet path may fail immediately.
* Gateway input voltage under load.
* Time until low-battery indication or shutdown.
* Whether the gateway reconnects automatically when mains returns.

Do not run a destructive outage test on a live production gateway without a maintenance window and a rollback plan. For a remote site, ensure the local network and backhaul are also protected if the purpose is continued LoRaWAN service through a mains outage.

#### Step 7 — Label and hand over

Label the UPS with its model, battery installation date, nominal runtime at the measured load, upstream breaker and earth point. Put the connector map inside the cabinet door. Record the outage-test result and the battery replacement date. A UPS that has never been tested is an assumption, not a validated backup.

### Protection, earthing and surge coordination

A UPS is a power-continuity device, not a surge protector for the whole site. Plan the protection layers separately and check they are not defeated by the way the UPS is wired.

| Risk                                   | Typical mitigation                                                          | Does this UPS provide it?                                                                                         |
| -------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Mains surge on the AC inlet            | Surge-protective power strip or the building's Type-2 SPD                   | Not stated in reviewed source                                                                                     |
| Surge on the Ethernet/PoE run          | Ethernet surge protector at the building entry, bonded to earth             | Store text mentions a signal/lightning protection option for some gateway configurations; verify whether included |
| Lightning strike to an outdoor antenna | Air termination, mast bonding, coax arrestor, equipotential bonding         | Not provided by a UPS                                                                                             |
| Earth fault                            | Protective earth continuity from gateway chassis and rack to building earth | Installer responsibility                                                                                          |
| Over-current                           | Upstream MCB/fuse sized for the mains adapter                               | Installer responsibility                                                                                          |
| Battery fault                          | Over-charge, over-discharge, over-current, short-circuit protection         | Claimed in store description                                                                                      |

For an outdoor gateway the UPS is normally installed indoors, immediately upstream of the PoE run. Keep the protective earth continuous and bond the shield/earth of any Ethernet surge protector to the same earth point so that a surge does not find a path through the gateway's Ethernet port. Do not use the UPS's 48 V output to “feed through” a surge protector that is not rated for the current or that introduces a significant series impedance. Physical separation matters too: route mains and low-voltage data cables apart, avoid sharp bends, and strain-relieve every connector so that a pull cannot extract a live PoE plug.

### Bill of materials and tools for a typical installation

The reviewed sources do not publish a packing list, so this is a planning list rather than a claim about the box contents.

| Item                                         | Purpose                                     | Notes                                                               |
| -------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------- |
| PoE backup UPS with its AC adapter           | Battery ride-through and PoE/DC output      | Confirm exact model and connector set on arrival                    |
| Gateway and its correct mains/PoE supply     | Normal-source power                         | Document existing topology first                                    |
| Cat5e/Cat6 patch leads, correctly terminated | Gateway ↔ UPS ↔ switch/PoE injector         | Test with a cable tester; use outdoor-rated cable for exterior runs |
| Ethernet surge protector (outdoor runs)      | Protect the data pair at the building entry | Rated for 1 GbE if the gateway negotiates 1000BASE-T                |
| Rack shelf, DIN rail or wall bracket         | Mechanical support for the UPS              | Keep air gaps; avoid hot cabinets                                   |
| Cable ties, labels, connector map            | Traceability during maintenance             | Label both ends of every cable                                      |
| Multimeter                                   | Verify output voltage, polarity and runtime | Verify before connection and under load                             |
| Insulation tape, small toolbox               | Safe termination and dressing               | Do not leave exposed conductors                                     |
| Battery label with installation date         | Track ageing                                | Replace proactively before the required runtime is lost             |

### Deployment scenarios

#### Small office or laboratory gateway

A PoE UPS keeps an indoor RAK7268V2 or similar gateway alive for a short outage. Its value is highest when the upstream router and fibre/DSL modem are on a separate UPS. Place all three on protected power or accept that the LoRa gateway will stay up while the network server becomes unreachable.

#### Outdoor gateway with indoor PoE

For a RAK7289V2 or RAK7240V2 mounted outdoors, the UPS can sit indoors at the PoE injector. The outdoor Ethernet run remains exposed to surge and moisture, so the UPS does not replace a data-line surge protector, grounding or drip loops. The gateway may continue receiving LoRaWAN packets during an outage while buffering or retrying backhaul, but exact behaviour depends on its firmware and network-server configuration.

#### Cellular-backhaul site

If the gateway uses LTE, the cellular modem's transmit bursts and the tower's own backup power determine usefulness. A small UPS with an unverified battery may not survive a long cellular outage or may reset when the modem draws a peak current. Measure peak current and test with the actual SIM attached.

#### Sensor-hub or non-gateway load

A 12 V output may look convenient for a sensor hub, but the reviewed source does not confirm compatibility. Check the hub's input voltage range, peak current, connector polarity and whether its power supply is expected to be isolated or regulated. Battery-backed sensor hubs often have their own lithium-cell architecture and should not be connected to a generic 12 V supply without approval.

### Acceptance testing and maintenance

| Check             | Test method                                                                      | Acceptance evidence                                               |
| ----------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Label identity    | Photograph model, serial, ratings and battery markings                           | Matches purchase order and seller confirmation                    |
| Output voltage    | Measure each used port with a meter under no load and with a representative load | Within gateway input range and correct polarity                   |
| PoE compatibility | Confirm standard, pinout and gateway negotiation                                 | Gateway powers normally without overheating or negotiation errors |
| Charging          | Connect mains and observe indicator/current                                      | No abnormal heat, smell or repeated cycling                       |
| Runtime           | Run a planned mains-off test at measured load                                    | Achieves required ride-through with margin                        |
| Failover          | Disconnect and restore mains                                                     | Gateway restarts or continues as expected; network recovers       |
| Safety            | Inspect enclosure, cables, earth and ventilation                                 | No exposed conductors, swelling, damage or blocked airflow        |
| Battery ageing    | Log installation date and repeat runtime annually                                | Replace before capacity falls below the operational requirement   |

Inspect the unit quarterly for swelling, discoloration, heat, odour, damaged cable insulation or loose connectors. Keep the intake/vent clear. Do not open the enclosure unless the manufacturer documents a replaceable battery procedure. Store spare units in a cool, dry place at the manufacturer's recommended state of charge; lithium batteries self-discharge and should not be left fully depleted for long periods. Dispose of batteries through the appropriate hazardous-waste route.

### Troubleshooting

| Symptom                               | Likely cause                                                                 | Check and remedy                                                                              |
| ------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Gateway does not power from PoE       | Wrong PoE standard/pinout, cable failure or insufficient power               | Verify gateway PoE class, UPS output and cable continuity; test with a known PoE injector     |
| Gateway boots only with mains present | Battery depleted, protection tripped or output not connected to battery rail | Charge fully, check indicators and output fuse/protection; test with a small known load       |
| Runtime far below two hours           | Load higher than test condition, aged battery or low temperature             | Measure load and battery condition; reduce load or replace battery; re-test                   |
| UPS becomes hot                       | Enclosed cabinet, excessive load or charger fault                            | Remove load, improve ventilation and isolate; do not cover the unit                           |
| Network disappears during mains test  | Switch, router or modem is not on UPS                                        | Put the complete backhaul path on a suitable UPS or scope the test to gateway-only continuity |
| Repeated gateway reboots              | DC barrel polarity/voltage marginal, loose connector or PoE negotiation      | Measure voltage under load; check polarity and plug fit; replace cable                        |
| No battery status indication          | Indicator fault or unsupported battery                                       | Stop relying on it; contact seller for wiring/status documentation                            |
| Corrosion or water inside             | Moisture ingress from nearby leak or condensation                            | Disconnect mains, dry and inspect; relocate to a dry cabinet; do not energise wet equipment   |

### Frequently asked questions

**Is SKU 670-920419 the same as RAK UPS PoE-03?** No reliable source confirms that. The RAK Store page uses “POE-03 Mini UPS” in its body text, but the workbook contains a separate UPS PoE-03 row. Verify the printed model and official datasheet before substitution.

**Can it power both the gateway and the optical modem?** Only if the modem's voltage and connector match an approved output and the combined load is within the UPS's battery and converter limits. Those shared limits are not stated in the reviewed sources.

**Does it provide 48 V at 0.23 A to any gateway?** That is the store-listing output claim. Passive PoE, active PoE and IEEE 802.3af are different methods; compatibility must be confirmed for the exact gateway input.

**Why is the two-hour claim not a design guarantee?** It has no stated load, battery age or temperature condition. Runtime falls as load increases and as the battery ages. Measure it at your site.

**Can it be mounted outdoors?** The reviewed sources do not state an ingress protection rating. Treat it as indoor equipment unless the manufacturer supplies an outdoor rating and installation instructions.

**Does a UPS solve lightning risk?** No. It provides battery ride-through. Lightning protection, grounding and surge protection are separate engineering measures.

**Can I chain this UPS to another UPS or to a solar system?** No documented cascade mode exists. Feeding a UPS from a modified sine-wave inverter, another UPS's output or a solar charge controller can confuse its charger. Keep the AC input on a compliant mains supply, or use a purpose-built DC supply for the gateway.

**Does the UPS pass mains power through when the battery is charging?** A pass-through topology is implied by an inline backup design, but the reviewed sources do not state it. Confirm with the seller, and verify during the baseline test that the gateway runs from mains with the battery inserted and charging.

**How do I know the battery is healthy?** Only by test. Log the runtime at a known load when new, repeat annually, and record the results. When the runtime drops below the required ride-through with margin, replace the unit or battery.

**Is a 48 V PoE output safe to leave plugged in?** IEEE 802.3af/at use low-voltage safe-extra-low-voltage (SELV) levels and detection safety. Passive 48 V presents voltage on the pairs continuously and requires care with non-PoE devices. Treat the connector as live whenever the unit is powered.

**What is the difference between this and a 12 V DC UPS module?** A DC UPS module typically takes 12 V in and delivers 12 V out and has no PoE port. This product is described as an inline PoE backup UPS with a 48 V PoE output plus 9–12 V and 5 V auxiliary outputs. Choose the topology that matches the gateway's real input, not the label “UPS.”

**Can the UPS power a camera, switch or sensor as well as the gateway?** Only within the shared battery and converter limits, which are not stated. Do not assume the sum of the three output ratings can be drawn simultaneously for the advertised runtime.

**What happens to the gateway when mains returns?** A standard inline unit will power the gateway from mains again and begin recharging. Whether the gateway reboots is topology-dependent; test it, and make sure the network server sees the gateway come back and resumes forwarding.

**Does it matter which way around the DC barrel plug is?** Yes, centre-positive versus centre-negative is a common cause of instant failure. Measure polarity before connecting and never force a plug that does not seat properly.

### Downloads and technical documents

| Resource                          | Link                                                                                       | Notes                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------- |
| EXP-Tech retailer listing         | https://exp-tech.de/en/products/poe-backup-ups-for-rak-edge-gateway                        | Retailer source; product image used above   |
| RAKwireless Store listing         | https://store.rakwireless.com/products/poe-backup-ups-for-rak-edge-gateway-with-poe-output | Store claims and compatibility list         |
| RAK7268V2 gateway guide           | https://docs.rakwireless.com/product-categories/wisgate/rak7268-v2/overview/               | Gateway platform context                    |
| RAK7289V2 gateway guide           | https://docs.rakwireless.com/product-categories/wisgate/rak7289-v2/overview/               | Outdoor gateway context                     |
| RAK7240V2 gateway guide           | https://docs.rakwireless.com/product-categories/wisgate/rak7240-v2/overview/               | PoE gateway context                         |
| UPS PoE-03 official documentation | https://docs.rakwireless.com/product-categories/accessories/ups-poe-03/overview/           | Separate product; do not assume equivalence |

### References and validation

This review used the workbook row, the EXP-Tech and RAKwireless Store pages that were reachable on the review date, and the official RAKwireless gateway documentation for compatibility context. No dedicated official datasheet was located for the retailer SKU. The page therefore treats nominal outputs and runtime as store claims and leaves unstated battery capacity, chemistry, dimensions, temperature and ingress ratings explicitly unresolved.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK7289V2 WisGate Edge Pro](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md) · [RAK915008 antenna guide](rak-rak915008-fiberglass-antenna-3-dbi.md) · [RAK915282 band-pass filter](rak-rak915282-outdoor-cavity-bandpass-filter-for-lorawan-gateways.md) · [RAK920429 12 V power supply](rak-rak920429-power-supply-12v-2a-ds-multi-plug-for-eu-uk-us-au.md) · [RAK7393 WisGate Connect](rak-rak7393-wisgate-mioty-outdoor-gateway-with-lora.md)
