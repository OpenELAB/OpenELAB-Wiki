---
description: >-
  Dragino BCN02 BLE 5.1 iBeacon guide: iBeacon and normal advertisement frames,
  UUID/major/minor, SETUP values, EW SmartConfig setup, 100 ms to 10 s interval,
  ER14250 1200 mAh battery life, placement, t
keywords:
  - Dragino BCN02
  - BCN02 BLE iBeacon
  - BCN02 EW SmartConfig
  - BCN02 iBeacon frame format
  - BCN02 normal advertisement
  - BCN02 SETUP value 53 57 5B 5F
  - BCN02 UUID major minor
  - BCN02 ER14250 battery life
  - BCN02 500 ms broadcast interval
  - BCN02 Android configuration
  - BCN02 TrackerD indoor positioning
  - BCN02 BLE 5.1 beacon
  - BCN02 tamper password
  - BCN02 100 m range
  - BCN02 troubleshooting
---

# Dragino BCN02 BLE iBeacon: Advertisement Frames, EW SmartConfig, Battery Life and Placement

{% hint style="info" %}
**A coin-cell Bluetooth Low Energy 5.1 beacon that broadcasts an iBeacon or general advertisement on a fixed interval.** The BCN02 is not a wireless sensor node and has no gateway, network server, activation exchange or uplink port: the only radio is the 2.4 GHz Bluetooth advertiser. It ships with the battery connector disconnected, has no user switch, and is configured only through the Android **EW SmartConfig** application. Use it with a TrackerD or any BLE scanner that maps the UUID, major and minor to a physical location.
{% endhint %}

### What Dragino BCN02 Bluetooth Low Energy iBeacon is — and what it is not

The Dragino BCN02 is a **battery-powered Bluetooth Low Energy 5.1 iBeacon** for indoor positioning and proximity applications. It contains a Dialog BLE radio, a single 1200 mAh ER14250 Li-SOCl₂ cell, a plastic enclosure and an antenna. On a programmable interval it broadcasts a short advertisement containing either an iBeacon payload (UUID, major, minor, measured power and RSSI) or a simpler general payload (device MAC and power). A nearby BLE receiver — a Dragino TrackerD, a phone or a fixed scanner — receives that advertisement and reports the identifiers and signal strength to the positioning application.

**What it is not.** The BCN02 has no temperature, humidity, light or motion sensor and no LoRa radio. It does not join a network, does not have a payload port and cannot be polled from a server. It does not decide its own location: a receiver sees an advertisement and an RSSI value, and the application maps the beacon's UUID, major and minor to a stored location. The RSSI byte in the frame is the beacon's declared one-metre reference, not a distance measurement. Positioning accuracy depends on how the beacons are spaced, how the receiver is carried and how the site is calibrated.

**Why it is normally sold with TrackerD.** §1.1 describes the intended architecture: many BCN02 beacons are fixed in different rooms, each broadcasting a UUID; a TrackerD carried through the building scans for those advertisements and reports the strongest identifier. The server then knows which zone the TrackerD is in. A single BCN02 can also trigger a phone app or a fixed scanner, but the identifier scheme should be planned before any beacon is stuck to a ceiling.

**The one thing that surprises installers.** The BCN02 is shipped powered off, with its battery connector disconnected. Open the case by rotating the two halves, fit or confirm the ER14250 cell and plug the connector in. There is no switch and no button. Once connected, the beacon is normally on and begins advertising. Manual paragraphs that mention holding a button for five seconds, watching a blue light or turning a switch on belong to the BCN05L and do not describe this product.

### Variant, probe and order-code matrix

The BCN02 is one BLE beacon model, `EW-BCN02L`, with a fixed 1200 mAh ER14250 cell and no radio variants. The manual's feature table also shows a BCN05L column for the SETUP codes; that is a different product and its codes must not be written to a BCN02.

| Item            | BCN02 detail                                                                        | Notes for ordering                                                                   |
| --------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Model           | `EW-BCN02L`                                                                         | BLE 5.1 iBeacon, PC white housing, Ø55.8 × 23 mm, 35 g with cell                     |
| Battery         | 1× ER14250 lithium sub battery, 1200 mAh, replaceable                               | The cell is shipped disconnected; confirm the connector is plugged before deployment |
| Broadcast modes | iBeacon or general (normal) frame                                                   | Chosen by the SETUP value in EW SmartConfig                                          |
| Identifiers     | 16-byte UUID, 2-byte major, 2-byte minor                                            | UUID and major/minor can use rolling-code options; confirm with Dragino if required  |
| Configuration   | Android-only EW SmartConfig, distributed as an asset of the TrackerD v1.4.3 release | The page says iOS is supported in one table and Android-only in §3.1 — see conflicts |
| Mounting        | 3M adhesive or screw                                                                | Mount on a non-metallic surface where possible                                       |
| Accessories     | No separate probe, bracket or power supply                                          | Case, cell and adhesive/screw fixing are the installation kit                        |

**Ranges and region.** The BCN02 is a 2.4 GHz BLE device, so there is no regional sub-GHz order suffix. It is SRRC-certified and §1.2 calls it weather-proof and valid for outdoor use, while the operating temperature is −30…60 °C. The enclosure is PC (white), 55.8 mm diameter and 23 mm high, with a 35 g installed weight including the battery. The BCN02 does not have a solar version, an external antenna connector or a LoRaWAN variant; those belong to other Dragino families.

**BCN02 versus BCN05L.** The BCN05L has a switch and blue LED and uses SETUP values beginning `D3`, `D7`, `DB`, `DF`, `F3` and `F7`. The BCN02 is always on and uses `53`, `57`, `5B`, `5F`, `73` and `77`. The value table prints both columns side by side. Enter only the BCN02 column.

**Cell replacement.** The battery is replaceable, but the enclosure must be opened carefully so the seal and tamper state are not damaged. Use the same ER14250 chemistry and size; do not fit a rechargeable cell of a different voltage. Record the replacement date and re-check the broadcast interval and tamper state in EW SmartConfig after closing the case.

### Official specifications

Specifications from §1.2–§1.3 and §3.1 of the BCN02 manual. Where a value is not published, the table says so rather than filling it from another beacon.

| Parameter             | Value                                                              | Source     |
| --------------------- | ------------------------------------------------------------------ | ---------- |
| Protocol              | Bluetooth Low Energy 5.1                                           | §1.2, §1.3 |
| Broadcast mode        | iBeacon or general (normal) frame                                  | §1.4       |
| Identifier fields     | UUID 16 B, major 2 B, minor 2 B, measured power 1 B, 1 m RSSI 1 B  | §1.4.1     |
| Broadcast interval    | 100 ms–10 s, default 500 ms                                        | §1.3, §3.1 |
| Transmit power        | −19.5…+2.5 dBm, default +2.5 dBm                                   | §1.2, §1.3 |
| Range                 | 100 m open area                                                    | §1.2, §1.3 |
| Battery               | 1× ER14250 Li-SOCl₂, 1200 mAh, replaceable                         | §1.3       |
| Battery life          | 4–5 years at default 500 ms interval                               | §1.1, §1.3 |
| Current               | 0.27 µA sleep; 16 µA broadcasting at 500 ms                        | §1.2, §1.3 |
| Operating temperature | −30…60 °C                                                          | §1.2, §1.3 |
| Storage temperature   | −40…60 °C                                                          | §1.3       |
| Dimensions / weight   | Ø55.8 × 23 mm; 35 g including battery                              | §1.3       |
| Housing               | PC, white; 3M adhesive or screw mounting                           | §1.3       |
| Configuration         | EW SmartConfig (Android)                                           | §3.1       |
| Security              | Password-protected link and tamper-proof mode                      | §1.3       |
| Upgrade               | OAD firmware upgrade supported                                     | §1.3       |
| Certification         | SRRC                                                               | §1.3       |
| Weather rating        | “Weather Proof” / suitable for outdoor use; no IP number published | §1.2, §1.3 |

**Range and interval trade-off.** The 100 m figure is an open-area line-of-sight number at the default +2.5 dBm. Interior walls, metal ceiling grids, shelving and the receiver's antenna all reduce it. The interval is adjustable from 100 ms to 10 s; the 4–5-year life is quoted at 500 ms, so shortening the interval multiplies the broadcast duty cycle and shortens life roughly in proportion. The sleep current of 0.27 µA is the floor when the beacon is not advertising.

**Temperature and enclosure.** The operating range is −30…60 °C and storage −40…60 °C. The table calls the product waterproof and weather-proof but does not publish an IP code, a condensation limit or a salt-spray rating; it is a sealed indoor/outdoor beacon, not a product to immerse or pressure-wash. The operating/storage rows are printed inconsistently in §1.3 (see conflicts), so keep installed beacons inside the narrower −30…60 °C window.

**Radio details.** BLE 5.1 and the iBeacon/general frame formats are documented, but the page does not publish an antenna gain, a receiver sensitivity, an advertising channel map or a conducted output tolerance. For a positioning design, the relevant in-field figure is the RSSI a chosen receiver reports at each installation point, not the headline range.

### Specifications the manual does not publish

The BCN02 page leaves several design quantities unstated. There is no IP rating, no condensation or salt-spray specification and no UV rating for the PC housing despite the weather-proof claim. The antenna gain, radiation pattern, conducted power tolerance and BLE channel map are not published. The manual does not say which BLE advertising channels are used, whether the advertisement is connectable in every mode, or how long a connection stays open before timing out.

On the battery side, the 4–5-year figure is quoted at 500 ms and +2.5 dBm, but there is no discharge curve at −30 °C, no self-discharge figure for the ER14250, no calculation showing what share of the 1200 mAh is reserve, and no low-battery flag in the advertised frame. The app's battery field is editable and is not a measured voltage. The tamper function is named but its exact behaviour, event reporting path and reset procedure are not described in the extracted page. Rolling-code support is mentioned for UUID, major and minor, but no algorithm, seed or key management procedure is given. The OAD upgrade is supported, yet the page does not list a current firmware version or a step-by-step recovery method. Confirm these with Dragino before a security or outdoor specification depends on them.

### Retailer claims versus the official manual

The 18 December 2026 retailer comparison workbook has one BCN02 row. Prices are snapshots and VAT treatment differs between columns; confirm the exact model, cell and mounting kit with the seller.

| Item  | IoT-Shop (EUR incl. VAT) | Antratek (EUR) | EXP-Tech (EUR excl. VAT) |
| ----- | ------------------------ | -------------- | ------------------------ |
| BCN02 | —                        | €17.79         | —                        |

Only Antratek lists the part in the workbook, at **€17.79**. The row does not say whether a spare ER14250, an adhesive pad or a screw kit is included beyond what §8 describes, and there is no separate row for a replacement cell or bracket. The BCN02 is a low-cost beacon, so the installation labour and the receiver coverage usually dominate the project cost; confirm the number of beacons needed per zone rather than comparing only the unit price. IoT-Shop and EXP-Tech have no BCN02 row on this date, which is a workbook coverage gap rather than proof they never stock it.

### The official illustrations: what each figure shows

![Dragino BCN02 BLE iBeacon](https://wiki.dragino.com/assets/images/image-20221202093824-1-c423c1aabd39730aa4c8cad58d12ab0b.png)

_The BCN02 enclosure: a white PC puck with an ER14250 cell, 3M adhesive or screw fixing and no external switch. Source: Dragino BCN02 §1.1._

![BCN02 iBeacon frame fields](https://wiki.dragino.com/assets/images/image-20221212173403-4-d0f7f08427ab71d96ab02243448ef69d.png)

_The iBeacon advertisement layout: type, manufacturer header, UUID, optional MAC and power, major, minor and 1 m RSSI. Source: Dragino BCN02 §1.4.1._

![BCN02 normal advertisement frame](https://wiki.dragino.com/assets/images/image-20221212173602-5-4746a500377fe2f0a3eef5cd02680801.png)

_The general frame layout: type and manufacturer header, manufacturer ID, MAC address and optional power byte. Source: Dragino BCN02 §1.4.2._

![Powering on the BCN02](https://wiki.dragino.com/assets/images/image-20221117153631-1-57b554761cf8d9de06c14a3776776b6a.png)

_Open the case and plug in the battery connector to power the beacon; there is no switch or button. Source: Dragino BCN02 §2._

![EW SmartConfig installer from the TrackerD release](https://wiki.dragino.com/assets/images/image-20240315140639-1-cfdb40db55f8e156039a0dc86fe752da.png)

_The configuration tool is distributed as an asset of the Dragino TrackerD v1.4.3 release on GitHub. Source: Dragino BCN02 §3.1._

![Turning on the UNKOWN filter in EW SmartConfig](https://wiki.dragino.com/assets/images/image-20221130084725-2-ea17e54a093fd9fcc0911bb6d7032969.png)

_Enable the UNKOWN filter so the app discovers the beacon advertising as EW plus the first four MAC bytes. Source: Dragino BCN02 §3.1._

![Selecting a BCN02 in EW SmartConfig](https://wiki.dragino.com/assets/images/image-20221130084725-3-dc6ac96e177a6ee553ced80c3ed12c57.png)

_Choose the named beacon in the scan list and start the BLE connection. Source: Dragino BCN02 §3.1._

![BCN02 configuration connection screen](https://wiki.dragino.com/assets/images/image-20221130084725-4-89b193224c129f6d516681443b1d3ddc.png)

_The read-back screen showing the SETUP value, identifiers, power, interval and security options. Source: Dragino BCN02 §3.1._

![Setting the BCN02 broadcast interval](https://wiki.dragino.com/assets/images/image-20221130084725-5-a1f74450ba1c901d4ddee69c6ff2baf4.png)

_Set the minimum and maximum broadcast intervals to the same value and press APPLY on the smallest side. Source: Dragino BCN02 §3.1._

![Applying BCN02 interval changes](https://wiki.dragino.com/assets/images/image-20221130084725-6-c40dcd8e3c5389b58a0cddac2deafc28.png)

_Change the minimum first when lowering the interval, or the maximum first when raising it, then APPLY. Source: Dragino BCN02 §3.1._

### Packing, power-on and physical installation

The reviewed manual does not print a formal box list, but §1.3 and §2 identify the installed product and its power-on procedure: the BCN02 enclosure with a 1200 mAh ER14250 cell, a 3M adhesive or screw fixing, and a battery connector that is **disconnected for shipment**. The package dimensions and gross weight are not published; the unit itself is Ø55.8 × 23 mm and 35 g including the cell.

**First power-on.** Rotate the two halves of the enclosure apart, confirm that the ER14250 cell is present and correctly oriented, and plug the onboard battery connector into the board. The beacon is then on and starts advertising; there is no switch or button. Close the case until the halves seat flush so the tamper state is meaningful, then scan with EW SmartConfig or a generic BLE scanner to confirm the advertised name and frame. If no advertisement appears, check the connector and cell voltage before opening a support case.

**Mounting height and spacing.** For indoor positioning, put beacons at a consistent height — typically ceiling level or above head height — and keep the spacing regular across a floor. The RSSI a receiver sees depends on distance, ceiling material, shelving and the human body; the 100 m open-area figure is not a room-size recommendation. Mount on a non-metallic surface, keep the beacon away from large steel beams and electrical cabinets, and avoid placing two beacons so close that their coverage areas cannot be distinguished. If the receiver is a TrackerD carried at chest height, test the actual geometry rather than relying on a floor plan.

**Adhesive versus screw.** The 3M adhesive is convenient on clean painted plaster or concrete but fails on dusty, damp or oily surfaces. A screw fixing is more reliable where the beacon will be serviced or where a tamper event matters. Whichever fixing is used, do not cover the seam with paint or sealant: the case must be reopened to replace the ER14250 cell or correct a UUID. Do not mount the beacon inside a metal enclosure, behind a metal ceiling tile or next to a 2.4 GHz access point.

**Outdoor and condensation limits.** The page calls the BCN02 weather-proof and valid for outdoor use and quotes −30…60 °C operating. It publishes no IP number, so treat it as a sheltered outdoor beacon: under an eave, inside a non-metallic equipment enclosure or on a wall protected from driven rain and direct spray. Do not immerse it, pressure-wash it or install it where condensation will sit on the seam. In freezing conditions, remember that a Li-SOCl₂ cell's available capacity falls sharply even though the radio itself may still start.

**Interval and battery record.** A 500 ms interval gives the quoted 4–5-year life; a 100 ms interval broadcasts five times as often. Write the chosen interval, SETUP value, UUID, major, minor, measured power, link password and battery date into the asset record before closing the case. The battery field in EW SmartConfig is manually editable and is not a coulomb counter: record the installation date and plan replacement from the operating interval, not from the app field alone.

### BLE advertisement frames: iBeacon and normal format

The BCN02 broadcasts one of two documented advertisement layouts. It has no network port numbering and no downlink command set: the frame itself is the product's data interface, and the receiving application parses it by Bluetooth manufacturer data, UUID and major/minor.

### iBeacon frame (§1.4.1)

The iBeacon advertisement is assembled in this order. Sizes and default values are from §1.4.1:

| Field                    | Bytes | Default / content                                                                                 |
| ------------------------ | ----- | ------------------------------------------------------------------------------------------------- |
| Broadcast type field     | 3     | `0x02106` by default                                                                              |
| Manufacturer data header | 2     | `0x1AFF` by default                                                                               |
| Manufacturer ID          | 2     | `0x004C` (Apple) by default                                                                       |
| Device type              | 1     | `0x02` by default                                                                                 |
| Valid data length        | 1     | `0x15` (21 bytes, normally fixed)                                                                 |
| UUID                     | 16    | Default printed as `0x011,223,344,566,778,899aabbccddeeff0`; programmable, rolling code supported |
| Device MAC               | 6     | Present when the MAC option is enabled in SETUP                                                   |
| Device power             | 1     | Present when the power option is enabled in SETUP                                                 |
| Major                    | 2     | Programmable; rolling code supported                                                              |
| Minor                    | 2     | Programmable; rolling code supported                                                              |
| Actual RSSI at 1 m       | 1     | Default `0xC3`; adjustable to the installed radio's real one-metre RSSI                           |

**Reading the fields.** The UUID is the site or building identifier; major is normally a floor or zone; minor is the individual beacon or room. The measured-power byte is the beacon's declared RSSI at one metre and belongs to the power option, while the final RSSI byte is the actual one-metre calibration value reported in the frame. A receiver measures its own RSSI for the packet it just received and uses the declared value as a reference for a rough distance calculation. The manual prints the UUID in a comma-separated shorthand that is not a valid 128-bit hexadecimal string; type the full UUID your application expects instead of copying that string.

**Rolling code and optional fields.** §1.3 says UUID, major and minor support rolling code, and §1.4.1 says the MAC and power bytes are effective only when the matching function is enabled. The SETUP value decides which optional bytes are appended: `53` = iBeacon only, `57` = iBeacon + measured power, `5B` = iBeacon + MAC, `5F` = iBeacon + MAC + power. A receiver that expects the same UUID every time will fail if rolling code is enabled; the asset record and receiver configuration must agree.

### Normal (general) frame (§1.4.2)

| Field                    | Bytes | Default / content                            |
| ------------------------ | ----- | -------------------------------------------- |
| Broadcast type field     | 3     | `0x02106` by default                         |
| Manufacturer data header | 2     | `0x1AFF` by default                          |
| Manufacturer ID          | 2     | `0x0001` by default                          |
| Device MAC               | 6     | Effective when the MAC function is enabled   |
| Device power             | 1     | Effective when the power function is enabled |

The normal frame is shorter and carries the MAC address instead of UUID, major and minor. It is useful when the receiving app only needs to identify a specific beacon and read its transmit power. SETUP `73` selects the general frame without power; `77` selects general frame + power. Do not mix iBeacon and normal parsers on the same receiver: the two frames share the type and manufacturer header but have different manufacturer IDs and field layouts.

### What the receiver should log

Store the raw manufacturer data, the parsed UUID/major/minor (or MAC), the receiver's RSSI, the scanner identity, the timestamp and the beacon's advertised interval or model. The advertisement does not contain a timestamp, a battery voltage or a location; those come from the receiver and the asset database. A missing advertisement is usually a dead cell or disconnected battery connector, while an advertisement with the wrong identifiers means the SETUP value or UUID/major/minor was not applied. Keep the raw bytes for at least one commissioning capture so a parser change can be checked against the original.

### EW SmartConfig and interval settings

The BCN02 has no button, switch, serial port or web interface. Configuration is made over its connectable BLE link with **EW SmartConfig**, an Android application distributed as an asset of the Dragino TrackerD v1.4.3 release. The README tells customers to contact Dragino support for the installer if the asset is not available; plan an Android phone for commissioning even if the receiving system is iOS.

**Finding the beacon.** Power the beacon by plugging in the ER14250 connector, then open EW SmartConfig and switch on the **UNKOWN** filter exactly as the manual spells it. The beacon advertises under a name made of `EW` plus the first four MAC bytes. In the manual's example, module MAC `80:EC:CA:CD:12:3D` appears as `EW80ECCACD`. Select that device and connect. If several beacons are on the bench, power them one at a time or use the MAC-derived name to pick the right one.

**SETUP values for the BCN02.** The table below is the BCN02 column of §1.5. The adjacent BCN05L column uses `D3…`/`F3…` codes and must not be entered.

| SETUP | Frame type       | Optional bytes appended                                     |
| ----- | ---------------- | ----------------------------------------------------------- |
| `53`  | iBeacon          | none (UUID, major, minor and iBeacon measured power remain) |
| `57`  | iBeacon          | device power                                                |
| `5B`  | iBeacon          | MAC address                                                 |
| `5F`  | iBeacon          | MAC address and device power                                |
| `73`  | General (normal) | none; MAC and power only when enabled                       |
| `77`  | General (normal) | device power                                                |

The manual prints the values with trailing zeros (`53000000`, `57000000`, etc.); the meaningful BCN02 code is the leading byte. Choose the shortest frame that carries what the receiver needs, because every appended byte lengthens the advertisement and costs energy.

**UUID, major, minor and power.** Enter the full UUID planned for the site, then major and minor as decimal numbers, then the measured power (the expected RSSI at one metre) and the 1 m RSSI value. The manual's UUID text is a formatting shorthand rather than a legal 128-bit value; use the UUID in the site plan. Keep a register mapping UUID to site/building, major to floor or zone and minor to the exact location. If rolling code is enabled, record the algorithm and seed wherever the receiver configuration is stored.

**Interval rules.** The broadcast interval is adjustable from 100 ms to 10 s and defaults to 500 ms. The minimum and maximum interval fields must be equal for a fixed interval. To **lower** the interval, change the **minimum** first and then the maximum; to **raise** it, change the **maximum** first and then the minimum. Press **APPLY** on the smallest side of the pair. The manual's example changes 3200 to 1600 (2000 ms to 1000 ms) in that order. The link interval uses the same rule. Values with and without units differ in the app, so confirm the displayed unit before applying.

**Password, tamper and battery field.** The BCN02 supports a password-protected link and a tamper-proof mode. Set a site password, store it in the asset record and apply it; if it is lost, the beacon may need to be recovered or replaced. The tamper option reports whether the enclosure has been opened, so close the case fully after configuration. The battery field in EW SmartConfig is an editable estimate for the receiving app, not a measured voltage; record the installation date and interval instead. After any change, reconnect and read the values back, then scan with a second receiver to confirm the advertisement is visible and carries the intended UUID/major/minor.

### Downloads and technical documents

| Resource                                                  | Link                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| BCN02 documentation                                       | https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/bcn02/    |
| EW SmartConfig installer (TrackerD v1.4.3 release assets) | https://github.com/dragino/TrackerD/releases                                      |
| TrackerD documentation                                    | https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/trackerd/ |
| Dragino downloads portal                                  | https://www.dragino.com/downloads/                                                |

The BCN02 page links the EW SmartConfig installer from the TrackerD GitHub release page rather than hosting it directly. The manual says the app is Android-only in §3.1 and refers customers to Dragino support for the installation package. Download the app from the official Dragino release, not from a mirror. The BCN02 supports OAD firmware upgrade but the page does not list a separate firmware file or a current version number; check the Dragino downloads portal and support before attempting an upgrade. Keep the product page and the release notes with the asset record so a future technician can identify the SETUP codes and frame format.

### Frequently asked questions

**Why is the BCN02 not visible after unboxing?** The battery connector is disconnected for shipment. Open the case by rotating the halves, confirm the ER14250 cell is fitted and plug the connector in. There is no switch or button; once connected the beacon is normally on.

**Which app configures it?** EW SmartConfig, distributed as an asset of the Dragino TrackerD v1.4.3 release. §3.1 says **Android only**, although the §1.3 table says both Android and iOS. Bring an Android phone to the site.

**What name does the beacon advertise?** `EW` followed by the first four MAC bytes. MAC `80:EC:CA:CD:12:3D` appears as `EW80ECCACD`. Turn on the app's **UNKOWN** filter to see it.

**Which SETUP value should I use?** `53` for a plain iBeacon, `57` for iBeacon + power, `5B` for iBeacon + MAC, `5F` for iBeacon + MAC + power, `73` for normal frame and `77` for normal frame + power. Do not use the BCN05L `D3…`/`F3…` codes.

**How do I change the broadcast interval?** The range is 100 ms to 10 s, default 500 ms. To lower it, change the minimum first, then the maximum; to raise it, change the maximum first, then the minimum. Keep minimum = maximum and press APPLY on the smallest side.

**Why is the battery life shorter than 4–5 years?** The claim assumes the default 500 ms interval and +2.5 dBm. A 100 ms interval broadcasts five times as often; frequent connections, tamper events and cold temperatures also shorten life. Use the stated interval and check the cell date.

**Can I read it on an iPhone?** A generic BLE scanner can receive the advertisement, but the manual's configuration app is Android-only. iOS support in the feature table refers to receiving/scanning, not to EW SmartConfig.

**Is the BCN02 waterproof?** The page says weather-proof and valid for outdoor use and gives −30…60 °C operating, but publishes no IP number. Treat it as sheltered outdoor equipment, not an immersible or pressure-washed beacon.

**Can it tell me its location or distance?** No. It broadcasts identifiers and a one-metre reference RSSI. The receiver measures RSSI and the application maps UUID/major/minor to a known location; any distance estimate needs site calibration.

**What is the default UUID?** The manual prints a shorthand `0x011,223,344,566,778,899aabbccddeeff0` that is not a valid 128-bit string. Program the full UUID your application expects and record it with the beacon minor number.

**Does it have a tamper alert?** The feature table supports password link and tamper-proof mode, but the page does not describe how the tamper event is reported. Confirm the receiver behaviour with Dragino before relying on it for security.

**Can I replace the battery?** Yes: one ER14250 Li-SOCl₂, 1200 mAh. Open the case carefully, fit the same chemistry and size, plug the connector in, close the seal and re-check the settings and tamper state.

### Step-by-step: configure a BCN02 with EW SmartConfig

Dragino BCN02 Bluetooth Low Energy iBeacon is a **Bluetooth Low Energy 5.1 iBeacon** and nothing else. There is no LoRa radio inside, so no gateway, no network server, no activation exchange and no uplink port are involved anywhere in this guide. The only radio the beacon owns is the 2.4 GHz BLE advertiser, and the only configuration path Dragino documents is the vendor's **Android-only EW SmartConfig** application, distributed as an asset of the TrackerD GitHub release (v1.4.3). Plan the complete configuration on a desk with an Android phone before the beacon is glued to a wall, a ceiling or a vehicle.

#### Step 1 — Decide what the beacon is for and which frame it must send

A BCN02 broadcasts a short, fixed advertisement on a programmable interval. In **iBeacon** format it carries a 16-byte UUID, a two-byte major number, a two-byte minor number, a measured-power byte (the expected RSSI at one metre) and a received-RSSI byte; in the **normal** (general) format it carries the device MAC address and the measured power instead. A TrackerD, or any generic BLE scanner, receives the advertisement and reports UUID, major, minor, measured power and RSSI. Decide before opening the app whether the site plan needs iBeacon zoning (UUID for a site or building, major for a floor, minor for a room) or the simpler general frame, and write the chosen UUID, major and minor into the asset record. Once a beacon is sealed into a ceiling void, changing them means retrieving it, so treat these values as a design decision rather than a field adjustment.

Keep the identifier scheme consistent across the fleet. A typical scheme gives every site one UUID, every floor or zone a major number and every beacon a unique minor number, then stores the mapping between minor number and physical location in the asset database. The RSSI byte in the advertisement is a snapshot taken by the beacon's own radio, not a distance measurement; positioning logic belongs in the receiving application and must be calibrated on site.

#### Step 2 — Open the enclosure and connect the battery

The BCN02 ships with its battery connector **disconnected** so that the cell does not drain in the box. Open the case by rotating the two halves apart, insert or confirm the single 1200 mAh ER14250 Li-SOCl2 cell, and plug the battery connector into the board. From that moment the beacon is **normally on** — the BCN02 has no user switch and no button to press, and §2 of the manual is titled "Power On BCN02" for exactly this reason. If a manual paragraph elsewhere describes holding a switch for five seconds and watching a blue light, it has been pasted from the BCN05L model and does not describe this product: neither the switch nor the blue light exists on a BCN02.

#### Step 3 — Install EW SmartConfig and turn on the unknown-device filter

EW SmartConfig is the BLE configuration tool distributed in the **TrackerD GitHub release** assets (the release that carries v1.4.3; the repository README tells customers to contact Dragino support for the app itself). It runs on **Android only**. The BCN02 feature list says "both Android and iOS", but the configuration chapter §3.1 states plainly that only Android is supported, so bring an Android phone to the commissioning site. Launch the app, switch on the **UNKOWN** filter exactly as the manual spells it, and the beacon appears in the scan list under a name made of the letters `EW` followed by the first four bytes of its MAC address. In the manual's example the module MAC is `80:EC:CA:CD:12:3D`, so the advertised name is `EW80ECCACD`. That derived name, not a printed label, is how a technician tells two beacons apart during set-up.

#### Step 4 — Connect and read the current settings

Select the beacon in the scan list and connect. The application reads back the current SETUP value, UUID, major, minor, measured power, advertising interval, link password/tamper setting and the editable battery field. Photograph or note the values before changing anything: a mis-typed UUID that has already been written can only be corrected by connecting to the same beacon again, and if the link password has also been changed the old password no longer opens it.

#### Step 5 — Choose the SETUP value

The SETUP value tells the firmware which advertisement layout to build. The manual's table gives these codes for the BCN02 column:

| SETUP value | Frame type             | Extra fields appended                             |
| ----------- | ---------------------- | ------------------------------------------------- |
| `53`        | iBeacon                | none — UUID, major, minor and measured power only |
| `57`        | iBeacon                | measured power                                    |
| `5B`        | iBeacon                | MAC address                                       |
| `5F`        | iBeacon                | MAC address and measured power                    |
| `73`        | general (normal) frame | none                                              |
| `77`        | general (normal) frame | measured power                                    |

Pick the smallest frame that carries what the receiving application needs: every appended byte lengthens the advertising packet and therefore adds energy to each broadcast. The neighbouring BCN05L column uses `D3…` / `F3…` codes; those belong to the other product and must not be written to a BCN02.

#### Step 6 — Set UUID, major, minor, measured power and interval

Enter the UUID from the site plan (the manual prints it in a shorthand, `0x011,223,344,566,778,899aabbccddeeff0`, which is a formatting shorthand rather than a valid 128-bit value — type the full hexadecimal UUID that your application expects), then the major and minor numbers in decimal, then the measured power, which is the RSSI the beacon reports it should produce at one metre. The advertising interval is programmable from **100 ms to 10 s** with a factory default of **500 ms**. Dragino's 4–5 year battery-life claim is quoted at that default, so shortening the interval trades run time directly for freshness.

Change the interval in the order §3.1 prescribes. To **raise** the interval, raise the **maximum** first and then the minimum; to **lower** it, lower the **minimum** first and then the maximum; press **APPLY** on the smallest side of the pair when you are done. Keep the minimum equal to the maximum for a fixed interval. The manual notes that units produced with and without a certain hardware option behave differently in this dialogue, so follow the screen rather than a memorised keystroke sequence. The link interval is changed by the same method.

#### Step 7 — Set the link password and tamper option, then APPLY

The link password protects the configuration connection; the tamper option in the same dialogue reports whether the enclosure has been opened. Set a site password, store it with the asset record, and press **APPLY** so the settings are written to flash. The battery field in the app is editable and is used by the receiving application to display the unit's remaining charge; it is an estimate, not a measurement, and does not change the cell.

#### Step 8 — Close, seal and record the asset

Re-fit the two housing halves, confirm the gasket is clean and seated, and close the case with the 3M adhesive ring or the screw fixing as the installation requires. Record the beacon's MAC, advertised name, UUID, major, minor, measured power, interval, link password and installation date. Re-scan with the phone or a TrackerD to confirm the new UUID and interval are visible before leaving the site.

### Battery, interval and range worked examples

Dragino BCN02 Bluetooth Low Energy iBeacon is powered by one **1200 mAh ER14250 Li-SOCl₂** cell, non-rechargeable. Dragino quotes a sleep current of **0.27 µA**, a broadcast current of **16 µA**, an adjustable advertising interval of **100 ms–10 s** with a **500 ms** default, and **4–5 years** of battery life at that default. The transmit power is programmable from **−19.5 dBm to +2.5 dBm** with a **+2.5 dBm** default, and the quoted open-field range is **100 m**. There is no solar input and no charging connector: the cell is the entire energy budget.

#### Worked example 1 — energy sanity check

The BCN02 publishes two current figures that can be used for a simple arithmetic check: **0.27 µA** in sleep and **16 µA** while broadcasting at the default 500 ms interval. At 500 ms there are two advertisements per second, or `2 × 86,400 = 172,800` per day. If the 16 µA figure is the average broadcast current quoted by Dragino, the daily charge is `16 µA × 24 h = 0.384 mAh/day`; a 1200 mAh ER14250 would then last `1200 / 0.384 ≈ 3,125 days`, about 8.6 years before self-discharge and end-of-life margin. Dragino's 4–5 years is more conservative, which is sensible because it allows for cell derating, connections, tamper checks and temperature. At a 100 ms interval the broadcast rate is five times higher, so the broadcast portion rises toward 80 µA and the same arithmetic falls to roughly two years or less. These are planning arithmetic on two headline numbers, not a measured discharge curve.

#### Worked example 2 — what the 4–5 year claim does and does not include

The datasheet's own current figures are the best way to understand the shape of the discharge. If the radio draws about 16 µA while broadcasting at the default 500 ms interval and about 0.27 µA while idle, then two broadcasts per second leave almost no idle time, so the average current is close to the broadcast figure, roughly `16 µA × 1 + 0.27 µA × 0 = 16 µA`. A 1200 mAh cell divided by 16 µA gives `1200 / 0.016 = 75,000 hours`, about **8.5 years** of continuous current draw; derating the usable capacity for the 1–2 %/year self-discharge of a Li-SOCl₂ cell, the passivation that builds up at low drain and the manufacturer's own margin brings the figure down to the quoted 4–5 years. That arithmetic is an illustration, not a guarantee: the datasheet gives no capacity-versus-temperature curve, no end-of-life voltage, and no statement about how often the advertiser wakes to sample the accelerometer used for tamper detection. Treat 4–5 years as the manufacturer's claim for a 500 ms interval at room temperature with no tamper events, and plan a battery-replacement round for the fleet rather than relying on the upper number.

#### Worked example 3 — interval versus run time

The interval is the dominant lever. Halving it doubles the number of advertisements per hour; lengthening it from 500 ms to 2 s cuts the advertisement count by a factor of four; shortening it to 100 ms multiplies it by five. A beacon whose battery must last years should stay at or above 500 ms; a beacon used for room-level presence detection that tolerates weeks between battery changes can go shorter. The same table applies to the link interval, which is changed with the same min/max rule described in §3.1. Whichever interval the site chooses, write it into the asset record — an interval set to 100 ms during a demonstration and never restored is the most common cause of a "firmware fault" report six months later.

The ER14250 is a primary lithium thionyl-chloride cell with a low self-discharge rate and a high energy density, which is why it suits a beacon that must run for years. Its available capacity falls at cold temperature, and its internal resistance rises near end of life, so the last months can show a shorter range before the beacon stops. Do not recharge an ER14250, do not fit a different voltage chemistry and do not short the cell. The interval is the main lever: 500 ms is the quoted baseline, 1 s roughly halves the broadcast duty, and 100 ms multiplies it by five. Links opened by EW SmartConfig also consume energy, so keep commissioning sessions short. The battery field in the app is manually editable and is not a voltage measurement; record the installation date and replace on schedule.

The BCN02 uses one **ER14250 Li-SOCl₂ primary cell (1200 mAh)**, replaceable by opening the enclosure and unplugging/plugging the onboard connector. Match the cell size and chemistry exactly, observe polarity, and do not fit a rechargeable cell or a higher-voltage battery. The cell is shipped disconnected; plug it in only when the beacon is ready to install, because it begins advertising immediately. Dispose of spent lithium cells at a battery-recycling point, do not puncture or incinerate them, and replace the cell in a dry, static-safe place so the board and seal are not damaged.

### Acceptance testing and performance baseline

A BCN02 is accepted with a phone and a BLE scanner, not a network server. Work through the checklist in order, record the values against the asset, and repeat the scan with a second receiver before signing the installation off.

| Check                  | How to verify                                                           | Pass criterion / record                                                                                        |
| ---------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Beacon is powered      | Scan with EW SmartConfig or a generic BLE scanner                       | The device is listed as `EW` + first four MAC bytes (example `EW80ECCACD`)                                     |
| Advertisement decodes  | Read the advertisement in nRF Connect or an equivalent scanner          | UUID, major and minor match the site plan; measured power and RSSI are present if the SETUP value appends them |
| Interval               | Observe advertisement timestamps or the "interval" field in the scanner | Matches the configured value; default 500 ms; acceptable 100 ms–10 s                                           |
| Measured power         | Compare the measured-power byte with the value written in the app       | Byte matches the entry in the asset record                                                                     |
| RSSI trend             | Walk away from the beacon in steps                                      | RSSI falls smoothly; the receiver loses the advertisement at a plausible distance for the +2.5 dBm setting     |
| Tamper / link password | Close the case and observe the tamper state in the app                  | Tamper clears only after the documented action; the link password opens the connection                         |
| Battery field          | Read the battery value in the app                                       | Consistent with a fresh ER14250; record the date                                                               |
| Second scanner         | Repeat the scan with a TrackerD or a second phone                       | Same UUID/major/minor and interval; RSSI within a few dB of the first reader at the same spot                  |

There is **no gateway, no network server, no uplink payload and no downlink command** to check on this product: any commissioning sheet that asks for a port number, a join log or a server-decoded payload belongs to a different device family. If a BLE scanner cannot see the beacon at all, check first that the battery connector is plugged in and the cell is not flat — the BCN02 has no switch that could be in the wrong position. If the beacon is visible but the identifiers are wrong, reconnect with EW SmartConfig from an Android phone and correct the SETUP value, UUID, major, minor or interval.

### Maintenance and inspection

| Interval                                   | Task                                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| At installation                            | Record MAC, name, UUID, major, minor, measured power, interval, password and battery date; photograph the label        |
| 1 month after install                      | Confirm the advertisement is present at the deployed location and the tamper state is clear                            |
| 6–12 months                                | Read the battery field; replace the ER14250 when the receiver reports a low voltage; re-check the interval             |
| After any firmware or configuration change | Re-scan, confirm UUID/major/minor and interval survived, and update the asset record                                   |
| Replacement                                | Re-use the same UUID scheme, restore the same interval, and re-write major/minor only if the beacon's location changes |

Use the 3M adhesive ring or the screw fixing to keep the housing closed and the tamper state meaningful. Do not open the case in a damp place; wipe the housing with a dry cloth rather than a wet sponge, because the seal is the only barrier between the cell and the environment. Dispose of the spent Li-SOCl₂ cell at a battery-recycling point.

### Deployment scenarios

#### Floor-level indoor positioning with TrackerD

Place BCN02 beacons at regular intervals on each floor, using one UUID for the site, the major number for the floor and a unique minor number for each zone. Mount them at a consistent height on non-metallic surfaces and record the minor-to-room map. A TrackerD carried through the area scans the advertisements and reports the strongest identifier. **Verify:** each zone is visible from the intended walking route, adjacent beacons can be distinguished at the boundary, and the receiver's RSSI map is recorded during a walk test.

#### Room-level asset or staff proximity

Use a shorter interval and a smaller zone plan where the receiver only needs to know whether it is in a room, not an exact position. Put one BCN02 near the doorway or centre of each room and set the measured-power and 1 m RSSI values to match the installed radio. **Verify:** a receiver left in the room reports the correct minor number, a receiver just outside reports the corridor beacon, and the app's UUID/major/minor match the asset register.

#### Fixed BLE scanner for a doorway or gate

Install a fixed BLE scanner at a doorway and a BCN02 on each side or on the asset that passes through. Use the normal frame (MAC + power) if the scanner only needs identity, or the iBeacon frame if the application needs a zone code. Keep the scanner antenna away from metal door frames. **Verify:** the scanner logs the expected MAC/UUID with a stable RSSI, and the beacon is still visible when the door is closed.

#### Battery and interval trial before a large rollout

On a bench, set one beacon to 500 ms and another to 100 ms with the same SETUP and power, record the start date and cell voltage, and scan both at intervals. Compare the observed battery decline against the 4–5-year claim and the manual's 16 µA broadcast figure. **Verify:** the 100 ms unit's event rate is five times higher, the app retains the minimum/maximum interval settings after a power cycle, and the selected interval is written into the asset record.

### Troubleshooting

The table below lists the failures described in the BCN02 manual and their standard fixes. A BLE beacon cannot be "joined" or "reset from the server", so every fix is local.

| Symptom                              | Likely cause                                                         | Fix                                                                                                    |
| ------------------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| No device in the EW SmartConfig list | Battery connector still disconnected, flat cell, filter off          | Plug the 1200 mAh ER14250 connector in; check the cell; switch the UNKOWN filter on                    |
| Device appears with no readable name | Very old firmware or the scanner hides anonymous advertisers         | Enable extended advertisement display in the scanner app; reconnect with EW SmartConfig                |
| Device not found on iOS              | EW SmartConfig is Android-only                                       | Use an Android phone for configuration; iOS can still receive the advertisement with a generic scanner |
| UUID / major / minor wrong           | SETUP value or identifiers not written                               | Reconnect, re-enter UUID, major, minor, measured power, press APPLY                                    |
| Interval has no effect               | Min/max changed in the wrong order                                   | Raise max first or lower min first; press APPLY on the smallest side; ensure min = max                 |
| Range much shorter than 100 m        | Tx power reduced, beacon inside a metal enclosure, phone in a pocket | Restore +2.5 dBm; mount outside metal; test with a second receiver                                     |
| Battery drains in weeks              | Interval set to 100 ms, tamper events, or old cell                   | Restore 500 ms; inspect tamper switch; replace the ER14250                                             |
| No beacon in EW SmartConfig          | Battery connector unplugged, cell flat, or UNKOWN filter off         | Open the case and plug in the ER14250 connector; check cell voltage; switch UNKOWN on                  |
| Beacon not found on iOS              | EW SmartConfig is Android-only                                       | Use an Android phone for configuration; a generic scanner can still receive the frame                  |
| Advertised name not recognised       | Name is `EW` + first four MAC bytes, not a printed label             | Read the MAC from the label or scanner and match the first four bytes                                  |
| UUID, major or minor wrong           | SETUP value or fields not applied, or wrong table column used        | Reconnect, choose the BCN02 SETUP code, enter the full UUID/major/minor, press APPLY                   |
| Interval change has no effect        | Minimum/maximum changed in the wrong order or unequal                | Lower minimum first or raise maximum first; make them equal; APPLY on the smallest side                |
| Range much shorter than 100 m        | Beacon behind metal, low power setting, phone in a pocket            | Restore +2.5 dBm, mount on non-metal, test with a second receiver                                      |
| Battery drains in weeks              | 100 ms interval, frequent connections, tamper events or old cell     | Restore 500 ms, check the cell date and tamper mode, replace the ER14250                               |
| Tamper state never clears            | Case not fully closed or tamper mode disabled                        | Re-seat the two halves until flush; enable tamper in EW SmartConfig                                    |
| Beacon stops after cell replacement  | Connector not seated or cell polarity reversed                       | Re-open and reseat the connector; check polarity and cell voltage                                      |
| Outdoor unit shows condensation      | No IP rating published; installed in driven rain                     | Move under cover or into a non-metallic enclosure; do not immerse or pressure-wash                     |
| Tamper never clears                  | Enclosure not fully closed or the tamper option disabled             | Re-seat the two halves until the lid closes flush; enable the tamper option in EW SmartConfig          |

### References and validation

This page was written from the Dragino Documentation Center article **BCN02** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/bcn02/), including its introduction, features, specification, working-mode, button and LED sections, the iBeacon and normal advertisement-format sections, the power-on procedure, the EW SmartConfig configuration chapter, the interval-change procedure, the FAQ and the order and packing information where present. The EW SmartConfig application is the asset of the TrackerD GitHub release referenced there. The page was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino BCN02 Bluetooth Low Energy iBeacon was powered, configured or range-tested for this page; all values are quoted from the reviewed manual and all calculations are labelled worked examples.

**Documentation conflicts found while reviewing the BCN02 manual.** These are reproduced inconsistencies; where a setting is affected, the safer reading is given.

* **Android versus iOS.** §1.2/§1.3 say both Android and iOS support parameter modification, while §3.1 says EW SmartConfig is **only Android**. Treat configuration as Android-only and iOS as receive-only.
* **BCN02 text pasted from BCN05L.** §1.5 tells the reader to long-press a button for 5 s, watch a blue light and later refers to a switch, but §1.5 itself then says the BCN02 has no switch and is normally on. The BCN05L is the switched product; the BCN02 is powered by plugging in the battery.
* **Model table mixes two products.** §1.3 is headed `EW-BCN02L` but §1.5's SETUP table has BCN02L and BCN05L columns with `D3…`/`F3…` codes for the latter. Use only the BCN02 column.
* **Temperature row.** §1.3's operating row says −30…+60 °C and the storage row prints −40…+60 °C; one extracted table row shows −40…+60 for both. Keep installed units within −30…60 °C.
* **UUID shorthand.** The default UUID is printed as `0x011,223,344,566,778,899aabbccddeeff0`, which is not a valid 128-bit hexadecimal representation. Program the full UUID from the site plan.
* **Reserved switch.** The feature table lists `switch: reserve` while §1.5 says the BCN02 has no switch. Do not plan on a user switch.
* **Weather proof without an IP code.** §1.2 calls the unit weather-proof and suitable for outdoor use, but no IP rating, condensation limit or UV rating is published. Confirm the installation environment with Dragino.
* **Rolling code and tamper details.** Both functions are listed, but the page gives no rolling-code algorithm or event path for tamper. Test them with the actual receiver before a security design relies on them.

The page also omits an antenna gain, receiver sensitivity, exact advertising channel map and a current firmware version for the OAD upgrade; these are procurement questions rather than contradictions.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino LWL02 leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT65N temperature sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino WSC2 weather transmitter](dragino-wsc2-weather-station-transmitter.md) · [Dragino SE01 soil sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino CS01 AC current converter](dragino-cs01-current-sensor-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
